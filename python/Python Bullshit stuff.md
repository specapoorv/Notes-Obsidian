- Python follows PEMDAS (not BODMAS)
- you cant name a variable starting with number, 21pilots = 3 is invalid _pilots = 3 is valid_
because python reads code using lexer/tokenizer, every piece of text goes into tokens 
like in 21pilots = 3 -> Number(21), Identifier(pilots), operator(=), number(3)
but structure for assigning variable should be identifier - operator - number

*rule = Identifier → letter or underscore first*
```
_var      → internal use (convention)
__var     → name mangling in classes
__var__   → special builtins (dunder methods)
```


---

- ![[Pasted image 20260308140551.png]]
![[Pasted image 20260308141309.png]]
when we call print(obj) it internally does str(obj) which goes to `obj.__str__()`

theres another `__repr__` for developers and debugging 
in REPL when we do the same thing it doesnt go to str method but goes to repr method
this seperation was done so that in repr we can return somethhing that can recreate the object, something which is a valid python code

when we do f"{obj}" or str(obj) it internally calls `obj.__str__()`
obviously string concatenation will also work, "Hello " + str(obj)
but `__str__` method should always return string data type

---


- `filter()` is a built in function 
![[Pasted image 20260308142047.png]]
note that result is an iterator object not list object, python does that for memory optimisation, so instead of storing all of them in memory it processes them one at a time

(we can also use list comprehension)

![[Pasted image 20260308142300.png]]

---
==> **bin() function returns the binary representation of an integer**
==> nested tuple 
t = (1)      # ❌ just an int
t = (1,)     # ✅ tuple


---

```python
class A:
    def __init__(self):
        print('A')

class B(A):
    def __init__(self):
        print('B')

class C(B):
    def __init__(self):
        B.__init__(self) 
        print('c')

c = C()
```
![[Pasted image 20260308143115.png]]
so it will print 
B
c
![[Pasted image 20260308143255.png]]

best practice is to use super() if we want all constructors
```python
class A:
    def __init__(self):
        print("A initialized")

class B(A):
    def __init__(self):
        super().__init__()  # call parent constructor
        print("B initialized")

class C(B):
    def __init__(self):
        super().__init__()  # calls B, which calls A
        print("C initialized")

c = C()

output :
A initialized
B initialized
C initialized
```

---
![[Pasted image 20260308143456.png]]

---

### **`isinstance()` in Python**

The `isinstance()` function is used to **check if an object is an instance of a specific class or a subclass thereof**.

![[Pasted image 20260308155741.png]]

![[Pasted image 20260308160050.png]]

---
## **What is `exec()`?**

- `exec()` is a **built-in Python function** that executes **Python code dynamically**.
    
- The code can be a **string** or a **code object**.
    
- It can execute **statements, loops, function definitions**, basically anything Python can run.

example
code = """
x = 5
y = 10
print(x + y)
"""
exec(code) # outputs 15

but if we do exec(print(42)) -> type error
because print returns a none type object
but exec('print(42)') -> outputs 42

---

sorted(list) returns a sorted list
list.sort() is a method in list class that sorts in place

---
an iterator is an object that can be iterated upon

---
to implement a stack with singly linked list 
we have to add and remove element from the beginning 

![[Pasted image 20260308161026.png]]

---

to create dictionary with default values

![[Pasted image 20260308161144.png]]

![[Pasted image 20260308161254.png]]

![[Pasted image 20260308173947.png]]
![[Pasted image 20260308174015.png]]

### Some dict basics
delete items 
del my_dict['b']        # remove key
value = my_dict.pop('c')  # remove and return value

some methods

|Method|Description|
|---|---|
|`keys()`|Returns all keys|
|`values()`|Returns all values|
|`items()`|Returns all (key, value) pairs|
|`clear()`|Removes all items|
|`copy()`|Returns a shallow copy|
|`update(other_dict)`|Updates with key-value pairs from another dict|

value = my_dict.get(key, default=None)
returns default value if key doesnt exist

safer than my_dict[key] if key doesnt exist this will raise KeyError

my_dict = {'a': 1, 'b': 2}
val = my_dict.setdefault('a', 100)
print(val)       # 1  (existing value)
print(my_dict)   # {'a': 1, 'b': 2}  (no change)

my_dict = {'a': 1, 'b': 2}
val = my_dict.setdefault('c', 100)
print(val)       # 100
print(my_dict)   # {'a': 1, 'b': 2, 'c': 100}  (key added)


### Some lambda basics
lambda arguments: expression

add = lambda x, y: x + y
print(add(3, 5))  # 8

max_num = lambda a, b: a if a > b else b
print(max_num(10, 20))  # 20

IIFE style
print((lambda x, y: x + y)(3, 5))
output = 8

f = lambda x, y: (x + y, x * y)
print(f(3, 5))  # (8, 15)

people = [("Alice", 25), ("Bob", 20), ("Charlie", 30)]

sorted_people = sorted(people, key=lambda x: x[1])
print(sorted_people) # [('Bob', 20), ('Alice', 25), ('Charlie', 30)]

### some string basics
```python
# default is always whitespace

s = "a,b,c,d"
print(s.split(","))  # ['a', 'b', 'c', 'd']

s = "one two three four"
print(s.split(None, 2))  # ['one', 'two', 'three four']

s = "a,b,c,d"
print(s.rsplit(",", 1))  # ['a,b,c', 'd']


s = "apple-banana-cherry"
print(s.partition("-"))  # ('apple', '-', 'banana-cherry')
print(s.rpartition("-")) # ('apple-banana', '-', 'cherry')

s = "   hello   "
print(s.strip())  # "hello"

s = "xxhelloxx"
print(s.strip("x"))  # "hello"
```

| Operation                 | Example                  | Output / Effect   |
| ------------------------- | ------------------------ | ----------------- |
| `split(sep, maxsplit)`    | `"a,b,c".split(",")`     | `['a','b','c']`   |
| `rsplit(sep, maxsplit)`   | `"a,b,c".rsplit(",",1)`  | `['a,b','c']`     |
| `partition(sep)`          | `"a-b-c".partition("-")` | `('a','-','b-c')` |
| `strip(chars)`            | `" xx ".strip()`         | `"xx"`            |
| `lstrip()` / `rstrip()`   | `" xx ".lstrip()`        | `"xx "` / `" xx"` |
| `join(iterable)`          | `",".join(["a","b"])`    | `"a,b"`           |
| `replace(old,new)`        | `"aa".replace("a","b")`  | `"bb"`            |
| `find()/rfind()`          | `"abc".find("b")`        | `1`               |
| `startswith()/endswith()` | `"abc".startswith("a")`  | `True`            |
| `isalpha()/isdigit()`     | `"abc".isalpha()`        | `True`            |
| `count(sub)`              | `"aaa".count("a")`       | `3`               |
| `splitlines()`            | `"a\nb".splitlines()`    | `['a','b']`       |
| `zfill(width)`            | `"42".zfill(5)`          | `"00042"`         |
|                           |                          |                   |
|                           |                          |                   |

imp note partition outputs tuple, split outputs list

string.isupper() checks if all characters are in uppercase
string.upper() converts all char to uppercase

same with lower

.capitalize() capitalize the first char and lowers all the other 

![[Pasted image 20260308185948.png]]


find() returns the index of the first char 
to check if a string has substring do 
'substring' in string


to format string with % operator
```python
name = "Alice"
print("Hello %s" % name)
# Output: Hello Alice

"format string with % placeholders" % values




```

|Placeholder|Meaning / Type|Example|
|---|---|---|
|`%s`|String (or any object via `str()`)|`"Hello %s" % "Alice"` → `"Hello Alice"`|
|`%d` / `%i`|Integer|`"Number: %d" % 10` → `"Number: 10"`|
|`%f`|Float (default 6 decimal places)|`"Float: %f" % 3.14` → `"Float: 3.140000"`|
|`%.<n>f`|Float with `n` decimal places|`"%.2f" % 3.14159` → `"3.14"`|
|`%x` / `%X`|Hexadecimal|`"Hex: %x" % 255` → `"ff"`|
|`%o`|Octal|`"Oct: %o" % 8` → `"10"`|
|`%%`|Literal percent sign|`"%% complete" %` → `"% complete"`|

fast way to replace multiple characters in string with translate()

```python
# Define the original string
s = "hello world!"

# Create a translation table
# Replace 'h' → 'H', 'e' → '3', 'l' → '1', 'o' → '0'
table = str.maketrans({'h': 'H', 'e': '3', 'l': '1', 'o': '0'})

# Apply translation
new_s = s.translate(table)
print(new_s)

```


---

![[Pasted image 20260308182645.png]]

---
### Some iterator basics
![[Pasted image 20260308182917.png]]

next() is a built in python function
it retrieves the next item from iterator

next(iterator, default)
```python
lst = [10, 20, 30]
it = iter(lst)  # convert list to iterator

print(next(it))  # 10
print(next(it))  # 20
print(next(it))  # 30
# print(next(it))  # Raises StopIteration if no default is given
print(next(it, 'end'))  # 'end' → avoids exception
```

---
### some attributes basics
```python
class MyClass:
    class_attr = 100  # class attribute
    
    def __init__(self, val):
        self.instance_attr = val  # instance attribute

obj = MyClass(10)
print(obj.instance_attr)  # 10
print(MyClass.class_attr) # 100

class Example:
    def __init__(self):
        self.__secret = 42  # private

obj = Example()
# print(obj.__secret)  # ❌ AttributeError
print(obj._Example__secret)  # 42 (name mangling)

```
**Key point:** Single underscore `_var` → conventionally “protected” (internal use), but still accessible.

to access and modify private attributes 
a) getter and setter methods 
```python
class Example:
    def __init__(self):
        self.__value = 10
    
    def get_value(self):
        return self.__value
    
    def set_value(self, val):
        self.__value = val

obj = Example()
print(obj.get_value())  # 10
obj.set_value(50)
print(obj.get_value())  # 50
```

b) decorator (pythonic way)
```python
class Example:
    def __init__(self):
        self.__value = 10

    @property
    def value(self):
        return self.__value

    @value.setter
    def value(self, val):
        self.__value = val

obj = Example()
print(obj.value)  # 10
obj.value = 99
print(obj.value)  # 99
```

python supports dynamic attributes that we can add and delete at runtime 

obj = MyClass(5)
obj.new_attr = "hello"
print(obj.new_attr)  # hello

---
### some operator basics
0.1 + 0.2           # 0.30000000000000004
0.3 - 0.1 - 0.2     # -5.551115123125783e-17

0.1 + 0.2 == 0.3    # False
0.1 * 3 != 0.3

|Gotcha|Example|Why / Reason|
|---|---|---|
|`/` always float|`5/2` → 2.5|Python 3 `/` returns float even if divisible|
|`//` floor|`5//2` → 2|Returns **floor integer** (or floor float)|
|Negative floor|`-5//2` → -3|Floor goes **toward minus infinity**|

x = (1, 2, 3)
y = x # y points to the same tuple
y += (4,) # this does nothing but it also doesnt give error

instead python does some bs
y = y + (4,)  # creates a new tuple (1, 2, 3, 4)

- For **immutable types** (tuple, str, int): `+=` creates a **new object**.
- For **mutable types** (list, dict, set): `+=` modifies **in-place**.


![[Pasted image 20260309144533.png]]
because += is not y = y + .. for list its y.extend(..)

![[Pasted image 20260309144722.png]]

![[Pasted image 20260309145038.png]]
![[Pasted image 20260309145109.png]]
![[Pasted image 20260309145301.png]]
![[Pasted image 20260309145744.png]]
full precedence table 
1  () [] . function_call
2  **
3  +x -x ~x
4  * / // %
5  + -
6  << >>
7  &
8  ^
9  |
10 comparisons (< > == != is in)
11 not
12 and
13 or
14 if else
15 lambda

## Stack
can be implemented with list simple
![[Pasted image 20260311033549.png]]
another better data structure is :
dequeue = data structure that allows insertion and deletion from both ends, enqueue -> [ 1 2 3 ] -> dequeue

|Operation|Meaning|
|---|---|
|append(x)|insert at right|
|appendleft(x)|insert at left|
|pop()|remove from right|
|popleft()|remove from left|
![[Pasted image 20260311033734.png]]

this we use for large stack size, because 
![[Pasted image 20260311035110.png]]




another method is with LifoQueue
```python
import queue

stack = queue.LifoQueue()

stack.put(10)
stack.put(20)
stack.put(30)

top = s.queue[-1] #peek
print(s.qsize()) #size

print(stack.get())  # 30
```
![[Pasted image 20260311034717.png]]
internaly lifoqueue is a self.queue which is a dequeu

`maxsize` sets the **maximum number of elements the queue can hold**.
- If `maxsize > 0` → the queue has a **fixed capacity**.
- If `maxsize = 0` (default) → the queue size is **infinite**.

we can do self.queue = queue.LifoQueue(maxsize=10)


#### Name mangling
```python
class A:
    def __init__(self):
        self.__x = 10
        
# but internally python renames it to -> _A__x (instance._ClassName__attribute)
# it works for methods too

class A:
    def __secret(self):
        print("hidden")
    
a = A()
a._A__secret()

```

python does this to prevent accidental overrides in inheritance
```python
class Parent:
    def __init__(self):
        self.value = 10

class Child(Parent):
    def __init__(self):
        super().__init__()
        self.value = 20 #this gets overwritten if no name mangling
```

The designers wanted:
1. **Protection from accidental override**
2. **Encapsultion hint**
3. **Cleaner inheritance behavior**

## Queue
Queue is FIFO

|Operation|Meaning|
|---|---|
|Enqueue|Insert element at rear|
|Dequeue|Remove element from front|
|Peek / Front|See front element|
|isEmpty|Check if queue empty|
|Size|Number of elements|

plementation using list
```python
class Queue:
    def __init__(self):
        self.queue = []

    def enqueue(self, item):
        self.queue.append(item)   # add to rear

    def dequeue(self):
        if len(self.queue) == 0:
            return "Queue Empty"
        return self.queue.pop(0)  # remove from front

    def peek(self):
        if len(self.queue) == 0:
            return "Queue Empty"
        return self.queue[0]

    def size(self):
        return len(self.queue)

    def is_empty(self):
        return len(self.queue) == 0
```

enqueue is ok o(1), but dequeue will be o(n), becaue python lists are arrays, we remove index 0 then we have to shift all the elements left

better implementation is 
collections.deque = double ended queue = doubly linked list

from collections import deque

q = deque()

q.append(10)
q.append(20)

q.popleft()

but randomly accesing elements in middle of queue will be o(n) in list it will be o(1)

![[Pasted image 20260311075412.png]]
![[Pasted image 20260311075443.png]]
![[Pasted image 20260311075606.png]]

![[Pasted image 20260311085209.png]]
