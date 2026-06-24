![[Pasted image 20260322130222.png]]
![[Pasted image 20260322130234.png]]

dict is bad dont

we can do this directly also paired = sorted(zip(position, speed))


![[Pasted image 20260322232415.png]]

from math import ceil

h = sum(ceil(pile / k) for pile in piles)

if not want to import

h = sum((pile + k - 1) // k for pile in piles)

`Optional[ClassName]` means:

> **“This value can either be an instance of `ClassName` OR `None`.”**

### ternary operator

value_if_true if condition else value_if_false

```python
x = 10
result = "positive" if x > 0 else "non-positive"
print(result)
```

### Set
seen = set() # {} will create dict, {1, 2, 3} will create set
seen.add() # adds element

| Operation          | Syntax               | Description                          | Time Complexity |
| ------------------ | -------------------- | ------------------------------------ | --------------- |
| Create empty set   | `s = set()`          | Creates an empty set                 | O(1)            |
| Create with values | `s = {1,2,3}`        | Initialize with elements             | O(n)            |
| Add element        | `s.add(x)`           | Adds one element                     | O(1)            |
| Add multiple       | `s.update(iterable)` | Adds multiple elements               | O(k)            |
| Remove element     | `s.remove(x)`        | Removes element (error if not found) | O(1)            |
| Remove safely      | `s.discard(x)`       | Removes if present (no error)        | O(1)            |
| Pop random         | `s.pop()`            | Removes & returns random element     | O(1)            |
| Clear set          | `s.clear()`          | Removes all elements                 | O(n)            |
| Check membership   | `x in s`             | Check if element exists              | O(1)            |
| Size of set        | `len(s)`             | Number of elements                   | O(1)            |

## Arrays
```python
# to sum 
arr = [1, 2, 3, 4, 5]
total = sum(arr)
print(total)
```

### Linkedlist
linkedlist.val is always pointer right? so if i am storing it in set am i storing memory address or value

![[Pasted image 20260327151627.png]]
![[Pasted image 20260327151639.png]]

#### how to pop 2 indexes from list at same time
![[Pasted image 20260330121345.png]]

![[Pasted image 20260330121418.png]]



python doesnt have bulti in pop multiple indices so we have to do like this only

#### if i do some list A = listB will my full list A will be overwritten by list B data

![[Pasted image 20260330121920.png]]

so copy it or slice it 
``
# generators in recursion functions
def traverse(node):
    if node is None:
        yield None
        return # this return is very important we are saying to stop recursion here
    
    yield node.val
    yield from traverse(node.left)
    yield from traverse(node.right)
this is a simple generator that yields next node in a tree according to a dfs traversal 

yield from is very nice thing
![[Pasted image 20260404221209.png]]


how to pull out values from this generator now

for x in traverse(root):
    print(x)

simple

if we want to compare 2 generator values

use `zip`
zip pairs elements from 2 or more lists or generators
a = [1, 2, 3]
b = [4, 5, 6]

for x, y in zip(a, b):
    print(x, y)

1 4
2 5
3 6

for x, y in zip(traverse(p), traverse(q)):
    print(x, y)

will give us nodes

## heap & priority queue
[[Heaps - data structure]], [[priority queue]]
```python
import heapq

#create heap
arr = [5, 3, 8, 1]
heapq.heapify(arr) #by default min heap
print(arr)  # heap structure

heapq.heappush(arr, 2) #adds element
smallest = heapq.heappop(arr) #pop

#peek
arr[0]

#push and pop, optimised
smallest = heapq.heappushpop(arr, 4)

# or we can do unoptimised
heapq.heapreplace(arr, 4)

#Max heap, use negattive values
arr = [5, 3, 8, 1]
max_heap = [-x for x in arr]
heapq.heapify(max_heap)

print(-heapq.heappop(max_heap))  # largest

```

priority queue 
```python
pq = []
heapq.heappush(pq, (priority, value))

heapq.heappop(pq)

heapq.heappush(pq, (1, "task1"))
heapq.heappush(pq, (3, "task3"))
heapq.heappush(pq, (2, "task2"))

print(heapq.heappop(pq))  # (1, 'task1')

#for custom priority
heapq.heappush(pq, (priority, name))

```

[10, 20, 15, 25, 5, 30] = sum is 105, we need atleast < 52.5

### comparing 2 dictionaries how does it work under hood in python

first it checks if both dicts are same objects - o(1)

then it checks the size - o(1)

then it checks the keys of dict1 and looks them up in dict2 
- **Key Presence:** It checks if the key from `dict1` exists in `dict2`. Because Python dictionaries use hash tables, this lookup is incredibly fast—averaging **$O(1)$**.
- **Value Identity:** If the key exists, it checks if `dict1[key] is dict2[key]`. If the values point to the exact same memory address, it skips the expensive equality check for that value and moves to the next key.
- **Value Equality:** If they aren't the same object, it finally falls back to comparing the actual values using `dict1[key] == dict2[key]`.


making it o(N)

A **hash collision** happens when two completely different keys happen to generate the exact same hash value, pointing them to the exact same drawer.

### how to sort a dictionry in python based on values
```

sorted_data = dict(sorted(data.items(), key=lambda item: item[1]))
```


