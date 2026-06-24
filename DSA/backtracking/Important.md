read after overview
the template is just a way to build map of how things proceed but dont try to do exactly that 

example
```python
from typing import List

class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        result = [[]]
        def backtrack(state, path):
            # state equivalent to index here, iterating in nums
            print("current path", path)
			#base case
            result.append(path[:])

            choices = nums[state:]
            print("current choices", choices)

            for choice in choices:
                path.append(choice)
                backtrack(state + 1, path)
                path.pop()

        backtrack(0, [])
        return result
```

i followed proper template but failed miserably 
because the selection of choices is giving pain

correct solution is this

```python

class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        result = []

        def backtrack(state, path):
            print("current path", path)

            result.append(path[:])

            for i in range(state, len(nums)):
                path.append(nums[i])
                backtrack(i + 1, path)
                path.pop()

        backtrack(0, [])
        return result
```

**very important to add path[:] or else it will just create a reference and we will store only 1 thing**

