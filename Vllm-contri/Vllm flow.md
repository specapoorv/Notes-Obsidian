so first after server starts 
our request goes through API router, for whatever endpoint we want 

say we wanted openAI complettions endpoint the request goes there


in code `entrypoints/openai/completion/api_router.py`
URL ends in `/v1/completions`, FastAPI matches it to the `@router.post("/v1/completions", ...)` decorator in the code you shared.

- **Validation:** Before the function logic runs, the `Depends(validate_json_request)` ensures your JSON is well-formed.
    
- **The Entry Point:** The request enters the `async def create_completion` function.

inside create completion 
code calls `handler = completion(raw_request)`.

- This looks at `request.app.state.openai_serving_completion`.
    
- When vLLM starts up, it initializes an **`OpenAIServingCompletion`** object and stores it in the FastAPI "state." This object is the "brain" that knows how to talk to the actual AI model.

`generator = await handler.create_completion(request, raw_request)` is the critical handoff.

The `handler` does several things:

1. **Tokenization:** It converts your prompt `"San Francisco is a"` into a list of integers (tokens) that the model understands.
    
2. **Request ID Assignment:** It assigns a unique ID to your request so it can track it through the system.
    
3. **Engine Dispatch:** It sends these tokens to the **vLLM Engine** (specifically the `LLMEngine` or `AsyncLLMEngine`).

so now after the code of `entrypoints/openai/completion/api_router.py` we go into 
`handler.create_completion` note that our handler is request.app.state.openai_serving_completion

so essentially we are in open_ai_serving_completion object, we took this object from fast api states
and of that object we are inside its creating completion 

### serving
code in  `entrypoints/openai/completion/serving.py`
`async def create_completion(`

then some preprocessing happesn with 
result = await self.render_completion_request(request)

this just converts our request object into prompt type shit

then afterwards (read along)
indentity and metadata is added
parameter prepareation, dividing of tokens based on the limit

then most important we hand it off the **Engine Client**
~~~
generator = self.engine_client.generate(
    engine_input,
    sampling_params,
    request_id_item,
    ...
)
~~~

vLLM is asynchronous by nature. Even if you **didn't** ask for streaming in your `curl` command, the engine still generates tokens one by one.

- **The `result_generator`:** This is an `AsyncGenerator`. It yields data every time the engine finishes a "step" (generating a token).
    
- **The Wait:** Since your `curl` request was non-streaming, the code enters a `try...except` block with an `async for` loop. It sits there and collects _every single token_ until the model is finished.
    
- **The Final Assembly:** Once the loop finishes, it calls `request_output_to_completion_response`. This stitches all those individual tokens back into a single string ("San Francisco is a **beautiful city in Northern California...**") and sends it back to the router.

### The bridge asyncMP client before engine core
~~~
generator = self.engine_client.generate(
    engine_input,
    sampling_params,
    request_id_item,
    ...
)
~~~
when you call this
code goes here 
`vllm/v1/engine/async_llm.py`
It creates a little "mailbox" (a Queue) just for you. It then sends a message to the GPU process

In `core_client.py`, the `AsyncMPClient` is the architect. When vLLM starts up, it creates two main "pipes" using **ZeroMQ (ZMQ)**:

- **The Input Socket (`PUSH`):** This is a one-way street from the API to the GPU.
    
- **The Output Socket (`PULL` or `SUB`):** This is the return path for finished tokens.

- **:** The code takes your prompt and sampling params and "packs" them into a tiny, high-speed binary format (usually using a library called `msgspec`).
    
- **`self._send_input_message(msg)`:** This function (called inside `add_request`) takes that packed message and "pushes" it into the `input_socket`.
    
- **The "Yield" Loop:** The `while not finished:` loop in your code then simply waits on a local **AsyncIO Queue** (`q`).


so basically generator is just pushing data into a ZMQ socket

The `core.py` (the GPU process) runs a **Busy Loop**. Inside its `run_engine_core` function, it does the following:

- **Socket Polling:** It has its own `input_socket` (a `PULL` type). It sits in a loop saying: _"Do I have a message? Do I have a message?"_
    
- **The Pickup:** The moment ZMQ delivers your "letter" to the GPU process, the `EngineCore` wakes up.
    
- **Scheduling:** It decodes your message, sees your request for `facebook/opt-125m`, and adds it to the **Scheduler's** waiting list.

note:
If `api_router.py` is the **Waiter** and `core.py` is the **Chef**, then `core_client.py` is the **Building's Infrastructure**. It's the wiring, the plumbing, the pneumatic tubes, and the security cameras that make sure the Waiter and Chef can talk to each other safely and quickly.
`async_llm.py` is the **Orchestrator**. It’s the brain that sits between the "Translator" (`serving_completion.py`) and the "Post Office" (`core_client.py`).



in the end code is passed to 
`self.engine_core.add_request_async(request)`

  
EngineCore (starts the engine in background process).
`self.engine_core = EngineCoreClient.make_async_mp_client`


### engine core_client
make_async_mp_client
Here we decide if we go on GPU XPU CPU whatever bullshit
we are creating our factory now

it reads our vllm config based on that decides

When you are on a CPU, the `executor_class` passed into `make_async_mp_client` will be a CPU-specific executor (often using **OpenVINO** or **Intel's optimized CPU kernels**).

- Instead of sending data to a GPU's VRAM, the `EngineCore` will be using your **System RAM**.
- Instead of CUDA kernels, it will be using **AVX-512** or **AMX** instructions on your processor to do the matrix multiplication. 

##### 2. The Multi-Process Split still exists

Even without a GPU, vLLM V1 still splits into two processes:

1. **Process A (FastAPI):** Handles your `curl`, tokenizes text, and manages the ZMQ sockets.
    
2. **Process B (EngineCore):** Loads `OPT-125m` into your RAM and runs the CPU math.


finally
we now have an `AsyncMPClient` object sitting in your API process. It is essentially a **"Remote Control"** for a completely separate process.

now code doesnt shift anywhere it just sits there waiting for our chef to send something on the socket

When `make_async_mp_client` was called, it used `launch_core_engines` to spawn a **child process**.

basically 

###### 1. The "Baby" Process: `CoreEngineProcManager`

its implementation in engine/utils.py 

This is the most important part for your CPU setup. When this line runs:
```
local_engine_manager = CoreEngineProcManager(...)
```

vLLM uses Python's `multiprocessing` to **clone** the current process. It creates a brand new PID (Process ID) on your Linux/Mac/Windows system.

- This new process is the **EngineCore**.
    
- It will immediately start loading the `OPT-125m` weights into your RAM.
    
- **CPU Focus:** Because you have no GPU, this manager ensures the new process is ready to use your CPU threads for math.
    

######  2. The "Handshake" (The ZMQ Bridge)

Look at the `with zmq_socket_ctx(...)` block. This is like building a **temporary phone line** just for the setup phase.

- **The Socket:** It creates a `zmq.ROUTER` socket called `handshake_socket`.
    
- **The Signal:** The API process sits and waits. The brand-new EngineCore process "calls" this socket and says: _"Hey, I'm alive, I've loaded the model, and here is where you can send me real work."_
    

###### 3. The "Yield" (The Hand-off)

The `yield` keyword is very clever here.

- It pauses this function and hands the `local_engine_manager` back to the `AsyncMPClient` we looked at before. This allows the `AsyncMPClient` to start setting up its own sockets while the engines are still "warming up" in the background.
###### Understanding the "Coordinator"

You see a lot of logic about a `DPCoordinator`.

- **For your setup:** Since you are likely running a single model on your CPU, `run_coordinator` will probably be `False`.
    
- **What it is:** If you had 8 GPUs, the Coordinator would act like a **Traffic Cop**, watching all 8 GPUs and telling the API server which one is the least busy. Since you’re on a single CPU, you don't need a cop for a one-way street!
    

######  Wait... Why the "Yield" and then more code?

Notice there is code _after_ the `yield`:

Python

```
yield local_engine_manager, ...
# Now wait for engines to start.
wait_for_engine_startup(...)
```

This is a "Context Manager."

1. The API server gets the manager (via `yield`).
    
2. It tries to do its own setup.
    
3. Then, it hits `wait_for_engine_startup`.
    
4. **The Block:** This is where your terminal hangs for a few seconds when you start vLLM. It is literally stuck in a `while` loop waiting for the CPU process to finish loading the model weights.


in the end we have 

**The Engine Process** (the one spawned by `CoreEngineProcManager`) enters a file called **`v1/engine/core.py`**.

now all the talking is being done through sockets but we have spawned a process with `CoreEngineProcManager`

this does `from vllm.v1.engine.core import EngineCoreProc`

and spawns the process in core.py

#### EngineCoreProc class

this is a """ZMQ-wrapper for running EngineCore in background process.""" and inherits from EngineCore class

self.input_queue = queue.Queue[...]
self.output_queue = queue.Queue[...]

this class communicates with the API via ZMQ sockets and our engine core never directly touches the socket

Look at the `input_thread` and `output_thread` near the bottom. Your single "Engine Process" has just split into **three internal threads**:

1. **The Input Thread (`process_input_sockets`)**:
    - It listens to the ZMQ socket (from the API).  
    - When a request arrives, it deserializes it and drops it into `self.input_queue`.
2. **The Output Thread (`process_output_sockets`)**:
    - It watches `self.output_queue`.
    - Assoon as a token is ready, it grabs it and blasts it back to the API over ZMQ.
3. **The Main Thread (`core_busy_loop`)**
    - This is the thread that runs the actual `OPT-125m` math.
    - It only ever looks at the `input_queue` and `output_queue`.

#### Engine Core class 
it initialises bunch of stuff
- it's initializing the hardware backend. For a CPU, this often involves setting up the **OpenVINO** runtime or specialized **AVX/AMX** kernels.
- ```
kv_cache_config = self._initialize_kv_caches(vllm_config)
```

On a GPU, this would carve out space in VRAM. On your **CPU setup**:

- It allocates a large chunk of your **System RAM** to store the "keys" and "values" of past tokens.
- This prevents the model from re-calculating the entire prompt every time it generates a new word.
- Because CPUs have much slower memory bandwidth than GPUs, how this cache is structured is vital for the performance you see in your terminal.

```
self.scheduler: SchedulerInterface = Scheduler(...)
```

The Scheduler is the "Dispatcher."

- It looks at the incoming requests and decides which ones are ready to be "computed" by the CPU.
    
- It handles **Preemption** (deciding if a request needs to be paused to let a new one start) and **Block Mapping** (deciding exactly where in your RAM those KV caches live).

```
self.step_fn = (
    self.step if self.batch_queue is None else self.step_with_batch_queue
)
```

This is a very important design choice in V1.

- `step()` is the function that does a single "pass" of the model (input -> math -> output token).
    
- The engine chooses between a simple step and a `batch_queue` step. Since you are likely running a simpler setup, it will default to `self.step`.

###### step fn in detail 
The Decision (`self.scheduler.schedule()`)

The code first asks the Scheduler: _"What can we work on right now?"_

- **What happens:** The scheduler looks at the "San Francisco" prompt you sent. It checks if there is enough space in your System RAM (the KV Cache) to process it.
- **The Result:** It returns a `scheduler_output`. This is essentially a "Work Order" telling the model which tokens to look at.

2: The Action (`self.model_executor.execute_model`)

This is the line where the **CPU actually starts sweating**.
- **The Call:** `future = self.model_executor.execute_model(..., non_block=True)`
- **The Reality:** This hands the work order to your `CPUExecutor`. It uses optimized math libraries (like OpenVINO or oneDNN) to perform the matrix multiplications of the Transformer layers.
- **The "Future":** Because it’s `non_block=True`, the CPU starts the math in the background, allowing the Python code to quickly prepare things like "Grammar Bitmasks" (which tell the model which words are grammatically valid next) while the heavy lifting is happening.

3. The Result (`model_output = future.result()`)
The code now pauses and waits for the CPU to finish its math.

- **Sampling:** Once the raw numbers (logits) come back, the system "samples" them—it picks the most likely next word (e.g., "is").
- **The Update:** `self.scheduler.update_from_output(...)`
    - The engine tells the scheduler, "Hey, we just generated the word 'is'. Save its data in the KV cache so we don't have to re-calculate it for the next word."


## executor
`self.model_executor = executor_class(vllm_config)

this is a line in init of EngineCore, with vs code run and debug for cpu 

i went inside this and it first goes into 
vllm/tracing/otel.py class instrument otel 
function sync_wrapper()

otel = OpenTelemetry tracing for observaility

we are just gonna ignore it for the time and move to actual executor
but we have a uniprocexecutor as args for this 
<vllm.v1.executor.uniproc_executor.UniProcExecutor object at 0x7f6e5fe73d40>

after that it goes in abstract init of executor folder and in 
self._init_executor()

it finally goes in our 

### UniProc Executor.py

class UniProcExecutor is called basically (note that this is being used by self.model_executor in EngineCore)

first thing it does is create a worker class names WorkerWrapperBase from worker_base.py 
This is the "shell" that holds our actual **CPU Worker**.

in `_init_executor`:

1. **`init_worker`**: This actually creates the `CPUWorker` object.
2. **`init_device`**: This prepares the CPU (setting thread pools, checking for AVX/AMX support).
3. **`load_model`**: This is the big one. This is when your `facebook/opt-125m` weights are read from your disk and mapped into your system memory.

after initiliasation of this class, our EngineCore calls execute_model function of UniProcExecutor class

which is just this
Notice the line: `result = run_method(self.driver_worker, method, args, kwargs)`

In a `UniProcExecutor`, `run_method` is a simplified utility. It doesn't send a network packet; it uses Python's `getattr` to find the method on the `driver_worker` and call it directly.

our method was get_kv_cache_spec
and run method gives us a result 
this specific result is the blueprint for how your system RAM will be carved up to store the **KV Cache**.

example

|**Parameter**|**Value**|**Meaning for your CPU**|
|---|---|---|
|**`block_size`**|**128**|vLLM will allocate RAM in "chunks" of 128 tokens. This is the **PagedAttention** granularity.|
|**`num_kv_heads`**|**12**|Your model has 12 attention heads. Each head needs its own memory slot.|
|**`head_size`**|**64**|Each head is a vector of 64 numbers.|
|**`dtype`**|**float32**|Since you are on CPU, it's using standard 32-bit floats (4 bytes per number).|

after getting this spec
EngineCore does this
```python
def _initialize_kv_caches(self, vllm_config: VllmConfig) -> KVCacheConfig:

start = time.time()

  

# Get all kv cache needed by the model

kv_cache_specs = self.model_executor.get_kv_cache_specs()

  

has_kv_cache = any(kv_cache_spec for kv_cache_spec in kv_cache_specs)

if has_kv_cache:

if envs.VLLM_ELASTIC_EP_SCALE_UP_LAUNCH:

# NOTE(yongji): should already be set

# during _eep_scale_up_before_kv_init

assert self.available_gpu_memory_for_kv_cache > 0

available_gpu_memory = [self.available_gpu_memory_for_kv_cache] * len(

kv_cache_specs

)

else:

# Profiles the peak memory usage of the model to determine how

# much memory can be allocated for kv cache.

available_gpu_memory = self.model_executor.determine_available_memory()

self.available_gpu_memory_for_kv_cache = available_gpu_memory[0]
```



later here `available_gpu_memory = self.model_executor.determine_available_memory()`

this is again done by run_method

basically the collective RPC is called in executor which calls run_method which determines avaialble memory and return 

Note: Scheduler code in 
Scheduler = vllm_config.scheduler_config.get_scheduler_cls()
this points to <class 'vllm.v1.core.sched.scheduler.Scheduler'>

later formed with 
![[Pasted image 20260419115534.png]]



what is KV Connetor in core and scheduler? 
"Prefill" (processing the prompt) and "Decode" (generating tokens) have very different hardware needs.
- A dedicated "Prefill Node" calculates the KV cache once and then uses a **KV Connector** to stream those tensors over the network to a "Decode Node."
- **The Benefit:** This prevents long prompts from "clogging" the generation of tokens for other users, leading to much lower latency (Time to First Token).

###### KV Cache Offloading (The "Overflow Tank")
When your primary memory (GPU VRAM or the CPU RAM blocks you just initialized) gets full, the engine faces a choice: crash or delete old memories.

- **The Solution:** A connector like can move inactive KV blocks to a "cheaper" storage tier, such as **NVMe SSDs** or even **Amazon S3**.
- **The Benefit:** You can handle much longer conversations or more concurrent users without needing $10,000 extra in hardware.

