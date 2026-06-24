APIRouter acts as a “blueprint” to group API routes based on their functionality.

```python
from fastapi import FastAPI, APIRouter  
  
app = FastAPI()  
router = APIRouter()  
  
@router.get("/")  
async def read_root():  
return {"message": "Hello, World!"}  
  
app.include_router(router, prefix="/api/v1")
```

without apirouter we would do this

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users")
def get_users():
    return ["A", "B"]

@app.get("/items")
def get_items():
    return ["item1"]
```

with apirouter now we create 2 files 
users.py
```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def get_users():
    return ["A", "B"]
```

and items.py
```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/")
def get_items():
    return ["item1"]
```

in main.py we just define like this then
```python
from fastapi import FastAPI
from users import router as users_router
from items import router as items_router

app = FastAPI()

app.include_router(users_router, prefix="/users")
app.include_router(items_router, prefix="/items")
```

internally same thing happens, this just makes the code modular

`APIRouter` = “mini app whose routes get plugged into the main app”

