we can segment strings as well like 
```python
s = 'hello'
s[i:j] #this will slice
```

strings are **immutable**, cant do s[2] = "p"
to change hello to help, do s = s[0:3] + "p"

slicing here behaves like range seq[start : stop : step]
s = "abcdefg"
s[::-2]  →  "geca"

also 
s[0] == s[0:1] = "a"

but in lists , l = [0,1,23,3]
then l[0] = 1 gives value but l[0:1] = [1] gives another list

lists are **mutable** and can contain heterogenous datatype unlike arrays 

when we do y = x, then internally it creates a copy of value inside x and allocates another memory location for that, not a pointer
so if we change x later then y wont change 

this will work for only immutable data types like str, int, float and so on 

but if the datatype is mutable like string it just copies the pointer and hence if we change x later it will change y 
so we do shallow copy or deep copy 

|Operation|New outer object|New inner objects|
|---|---|---|
|`b = a`|❌|❌|
|Shallow copy|✅|❌|
|Deep copy|✅|✅|

a = [1, 2, 3]
b = a.copy()

here shallow copy will work inside stuff is all immutable 
a = `[[1, 2], [3, 4]]
b = a.copy()
then if i do 
b[0].append[99]
it will change a as well like -> a = [[1,2,99], [3,4]]

thats why we do deep copy 
```python
import copy
a = [[1, 2], [3, 4]]
b = copy.deepcopy(a)

b[0].append(99)
print(a)  # `[[1, 2], [3, 4]]`
```


or we can use list2 = list1[:] this is shallow copy 

list1 = [1,3,5,7]
list2 = [1,3,5,7]

if we do list1 == list2 # True
if we do list1 is list2 # False

concatenation of lists creates a new list, list3 = list1 + list2 # list3 = [1,3,5,7,1,3,5,7]

we can also do list2 = list1 + [], this is also like copying a list but shallow copy
we can also do list2 = list1 * 1, this is also shallow copy


##### Conditionals
empty string, empty list, 0 all are considered False













