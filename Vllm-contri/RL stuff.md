/init_weight_transfer_engine 
/update_weights 
/pause 
/resume

these are the 4 endpoints used internally in `vllm/entrypoints/serve/rlhf/api_router.py`

now the core flow (taken from example) is like this
1. initialise 2 worlds
	A) Trainer

- PyTorch / Hugging Face model
- Does updates (SGD, PPO, etc.

	B) Inference Engine 
- vLLM (`AsyncLLMEngine`)
- Generates tokens efficiently

now theres the core weight transfer logic (NCCL for GPU -> GPU) 


2. so what happens is you start rollout from the inference engine
3. after N tokens or by some threshold
4. Pause the inference engine (The engine must be in a consistent state before weight swap.)
5. then we update the weights
6. Resume generation 


functions
weight transfer related 
TrainModel.init_weight_transfer_group()
NCCLWeightTransferEngine.trainer_init(...)
TrainModel.broadcast_weights()
NCCLWeightTransferEngine.trainer_send_weights(...)

engine creation
engine_args = vllm.AsyncEngineArgs(...)
vllm_config = engine_args.create_engine_config()
executor_class = Executor.get_class(vllm_config)

super().__init__(...)


