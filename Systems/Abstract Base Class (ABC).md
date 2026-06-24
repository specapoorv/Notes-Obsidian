this is not a real class implementation its a contract

it basically says
If you want to be an EngineClient, you MUST implement these methods
why do this?

well in vllm 
they have a fast api 

engine = engine_client(request)
await engine.pause_generation(...)

here engine.pause_generation is a method which the API doesnt care where it comes from

we can have multiple implementations

```python
class DistributedEngineClient(EngineClient): ...
class RemoteEngineClient(EngineClient): ...
class LocalEngineClient(EngineClient): ...

```


we can just change this 
app.state.engine_client = LocalEngineClient()
internally to change class

why ABC instead of normal class, because ABC enforces structure and gives type error if it doesnt follow the protocol

```python

model = load_model()

@app.post("/predict")
def predict(x):
    return model(x)
    
    
# a better way is 
class ModelInterface(ABC):
    def predict(self, x): ...

class MyModel(ModelInterface):
    def predict(self, x): ...

app.state.model = MyModel()

```

