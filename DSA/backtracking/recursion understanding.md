i am gonna take conditional sum example
```python

class Solution:
    def combinationSum(self, nums: List[int], target: int) -> List[List[int]]:
        res = []

        def dfs(i, cur, total):
            if total == target:
                res.append(cur.copy())
                return
            if i >= len(nums) or total > target:
                return

            cur.append(nums[i])
            dfs(i, cur, total + nums[i])
            cur.pop()
            dfs(i + 1, cur, total)

        dfs(0, [], 0)
        return res
```

this is binary decision style 
we could have done multiple branches style as well

```python
class Solution:
    def combinationSum(self, nums: List[int], target: int) -> List[List[int]]:
        result = []
        def backtrack(state, path, sum_of_path):
            if sum_of_path == target:
                result.append(path[:])
                return
            if sum_of_path > target:
                return
            
            for i in range(state, len(nums)):
                path.append(nums[i])
                sum_of_path += nums[i]
                backtrack(i, path, sum_of_path)
                to_remove = path[-1]
                path.pop()
                sum_of_path -= to_remove

            
        backtrack(0, [], 0)
        return result

```

