Fastapi is a way to turn our python code into a server that other programs / browsers can talk to 

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello World"}
```
file name main.py
so we can run this
`uvicorn main:app --reload`
and we can see on http://127.0.0.1:8000/

@app.get("/") runs when request comes and returns a python dict, fast api converts it to json automatically

async hels fastapi handle many requests at once
we have to do async def root() for that 

the main methods you can use when developing an API are:

- **POST:** Create a new resource.
- **PUT:** Modify an existing resource.
- **GET:** Retrieve information about a resource.
- **DELETE:** Delete a resource.


@app.get('/') is a decorator used to define route for handling GET requests

its equivalent to
```python
def root():
    return {"message": "Hello"}
decorator = app.get("/")
root = decorator(root)
```

inside fastapi it basically does something like this
app.routes.append({
    "path": "/",
    "method": "GET",
    "handler": root
})

https://medium.com/@jordioltra2/basic-fastapi-good-practices-b44a923b4f89

see the other api methods in this blog

