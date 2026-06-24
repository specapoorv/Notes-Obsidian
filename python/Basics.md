For lists, a single position returns a value, a slice returns a list factors = [1,2,5,10] factors[0] == 1, factors[0:1] == [1]

lists are mutable 
assignment (=) for mutable **does not** make a fresh copy 
x = 5 
y = x
x = 7

print(y) # output 5 not 7

but
x = [5]
y = x
x[0] = 7

print(y) # output [7]

**Shallow Copy** : creates a new list object at top level but the nested list inside it still refer to same memory

methods : 
slicing : `list_copy = original_list[:]
.copy() method : `list_copy = original_list.copy()
list() constructor : `list_copy = list(original_list)
copy.copy() function : `new_list = copy.copy(original_list)

**deep copy** : recursively creates copy of nested lists as well

methods :
copy.deepcopy() function : `new_list = copy.deepcopy(original_list)`


**in a dict to get keys do `dict.keys()` for values do `dict.values()` for key, value pairs do `dict.items()`**


```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        seen = {}
        for num in nums:
            if num in seen:
                seen[num] += 1
            else:
                seen[num] = 1
        return any(count > 1 for count in seen.values())
```

see the return part very nice and elegant 

how do you check if a key exists in dict>



count[ord(char) - ord('a')] += 1
count_str_list = [str(item) for item in count]
count_str = ''.join(count_str_list)

although now its hashable but better we can just make 
tuple(count) and thats hashable

`sorted()` can be used with a custom key as well
def custom_sort_key(item):
	return sum(int(digit) for digit in str(item))

we can use this as `sorted(my_list, key = custom_sort_key)




