What are APIs:
- These are architectural style not protocols, APis interact via a communication medium 

some core architectures are SOAP and REST

REST APIs:
communication medium is HTTP, 
it has these guidelines in it
![[Pasted image 20260520222638.png]]



FAST API usp is its Fast, it has ASGI(Asynchronous Server Gateway Interface) -> Any request does not need to wait for the completion of the previous one. Hence, making execution faster. The Flask, Bottle, and Django are some examples of WSGI-based frameworks. Fast API is an ASGI-based framework.

### Actor model 

The Actor Model is a conceptual model dealing with how programs communicate and it defines some general rules for how the system’s components should behave and interact with each other in a concurrent computational environment.

### CQRS
**CQRS (Command Query Responsibility Segregation):** This is a famous enterprise design pattern that your system uses perfectly.

- **Thread 1 & 2 handle Commands** (intent to change state, moving downward to the hardware).
    
- **Thread 3 handles Queries/State Updates** (reality coming upward from hardware into the UI).


## Concurency in python with asyncio
![[Pasted image 20260520232803.png]]

https://medium.com/@ark.iitkgp/concurrency-in-python-understanding-threading-multiprocessing-and-asyncio-03bd92ca298b

just read this 
### Processes

A process is an independent instance of a program in execution. Each process runs in its own memory space, with its own resources allocated by the operating system. Processes do not share memory with other processes unless explicitly designed to do so through inter-process communication (IPC).
#### Threads

A thread is the smallest unit of execution within a process. Multiple threads within the same process share the same memory space, allowing them to communicate more efficiently than separate processes. However, this shared memory can lead to synchronization issues.

Press enter or click to view image in full size

![[Pasted image 20260520232908.png]]


### Multithreading

Multithreading allows multiple threads to run concurrently within the same process. In Python, true parallelism in multithreading is limited by the Global Interpreter Lock (GIL), which allows only one thread to execute Python bytecode at a time. However, multithreading is still useful for I/O-bound tasks, where threads can wait for external resources (like file I/O or network operations) while others continue executing


### Multiprocessing

Multiprocessing involves running multiple processes, each with its own Python interpreter and memory space. This allows for true parallelism, making multiprocessing ideal for CPU-bound tasks.

multiprocessing avoids GIL 

### Asyncio
 writing concurrent code using the `async/await` syntax. It is designed for I/O-bound tasks and uses an event loop to manage and schedule tasks.

![[Pasted image 20260520234539.png]]

Asyncio is not well-suited for CPU-bound tasks because they can block the event loop. However, you can offload CPU-bound tasks to a separate thread or process using `asyncio.to_thread()` or `asyncio.run_in_executor()`.

- **ProcessPoolExecutor**: We create a `ProcessPoolExecutor` to offload the CPU-bound task to a separate process. This ensures that the main FastAPI event loop remains responsive. Its implementation is handled internally by Uvicorn.
- `**loop.run_in_executor()**`: This method offloads the `cpu_bound_task` to the executor (in this case, the `ProcessPoolExecutor`), allowing the FastAPI server to handle other requests while the CPU-bound task is processed in parallel.
- `**await**`: By using `await`, we ensure that the FastAPI handler waits for the CPU-bound task to complete before returning the result.

# what is uvicorn
1. Uvicorn is an ASGI web server implementation for Python.

we will create main.py which has fast api stuff

then we can run this file with uvicorn like this
uvicorn main:app 

##### daemon vs thread
![[Pasted image 20260521005819.png]]

https://medium.com/@mishareznik/daemon-threads-in-python-cf296c2705f5

The key point here is that our main thread needs to keep track of non-daemon threads, and tell them to exit, before our program can completely quit. But by setting the tread as daemon we can forget about monitoring it manually and let it run in the background until our main thread quits at witch point all daemon threads are killed.

## pydantic
https://medium.com/@marcnealer/a-practical-guide-to-using-pydantic-8aafa7feebf6


Pydantic is Python Dataclasses with validation, serialization and data transformation functions. So you can use Pydantic to check your data is valid. transform data into the shapes you need, and then serialize the results so they can be moved on to other applications.

a basic ex
```python
from pydantic import BaseModel  
  
class MyFirstModel(BaseModel):  
first_name: str  
last_name: str  
  
validating = MyFirstModel(first_name="marc", last_name="nealer")
```

just type cast the variable 

for optional parameters

```python
from pydantic import BaseModel  
from typing import Union, Optional  
  
class MySecondModel(BaseModel):  
first_name: str  
middle_name: Union[str, None] # This means the parameter doesn't have to be sent  
title: Optional[str] # this means the parameter should be sent, but can be None  
last_name: str
```


how to apply default values
-> **Field object**

```python
from pydantic import BaseModel, Field  
  
class DefaultsModel(BaseModel):  
first_name: str = "jane"  
middle_names: list = Field(default_factory=list)  
last_name: str = "doe"
```

we also nest datatypes with this way
p
![[Pasted image 20260521151938.png]]

