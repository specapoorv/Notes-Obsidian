the process is same in all DP Problems
i will take climbing stairs problem to explain

first define the state = dp array, here each dp[i] represents the number of distinct ways to reach the i-th step
- You are tracking _one_ variable (the step number), which is why it is called **1D** DP.

second, find the state transition, to go to step i we could reach from step i-1 or i-2 so the answer depends on the 2 previous state 

so the big problem of finding at 0th index to reach nth index depend on the next subproblems

![[Pasted image 20260620163510.png]]
and notice this when we reach a subproblem of number of ways to get to 5 from 2 we can solve once then replace the result if we ever need it again 

like here we went from 0 to 1 to 2 (calculated result)
now when i go to 0 to 2 i could just use the same result


ok but what is our base case

third, find the base case, it is when we stop 
for us here its 4th and 5th index, at 5th index theres only 1 way to reach 5 (or you can say 0 it doesnt matter honestly), at 4th index theres only 1 way go to 5

so yea we can go from top solving the subproblems 
or we can go from bottom

#### memoization vs tabulation

|**Feature**|**Top-Down (Memoization)**|**Bottom-Up (Tabulation)**|
|---|---|---|
|**Direction**|Starts at the target, breaks it down recursively.|Starts at base cases, builds up iteratively.|
|**Concept**|"Remember what you've already computed."|"Fill the table step-by-step."|
|**Tool**|Recursion + Hash Map / Array.|For-loop + Array.|
|**Pros/Cons**|Often more intuitive to write, but has overhead from recursion stack.|Highly efficient, easy to optimize for space.|

notice we can also go from our base case 
that is we calculate for n and n-1 then the n-2 here for 3rd index subproblem its just 4th index + 5th index sum 

and we can just come back to 0 like this 

0 1 2 3 4 5
8 5 3 2 1 1

and we need not even store the full array dp we can just store the variable 4th and 5th initially then slide them to 0 

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        one, two = 1, 1

        for _ in range(n-1):
            temp = one
            one = one + two
            two = temp
        
        return one
```


take the example of coin change

![[Pasted image 20260622113459.png]]

now you can do it with backtracking right 
![[Pasted image 20260622113524.png]]

but notices we can store the results of the values so we dont need to do full backtracking

![[Pasted image 20260622113608.png]]
we already know amount of coins needed if amount is 1, same with 2 and so on 

```python
class Solution:
    def coinChange(self, coins: List[int], amount: int) -> int:
        dp = [float('inf')]*(amount+1)
        dp[0] = 0

        for a in range(1, amount+1):
            for c in coins:
                if a-c >= 0:
                    dp[a] = min(dp[a], 1+dp[a-c])
                
        return dp[amount] if dp[amount] != float('inf') else -1

            
        
```

notice we have a dp array in which we store the values 

take this question now
![[Pasted image 20260622114250.png]]
in prev dp[a] meant if we can make amount a or not
in this we will form our dp such that dp[i] represent True if substring 0 to i can be perfectly segmented

size will be len(s) + 1

base case will be dp[0] = True

and the statre relation


so our subproblems in this case is checking a susbtring if it can be segmented 

``` python
class Solution:
    def wordBreak(self, s: str, wordDict: List[str]) -> bool:
        dp = [False] * (len(s) + 1)
        dp[0] = True

        for i in range(1, len(s)+1):
            temp = s[:i]
            if temp in wordDict:
                dp[i] = True
            else:
                for j in range(i):
                    if dp[j]:
                        temp2 = temp[j:i]
                        if temp2 in wordDict:
                            dp[i] = True
                            break
        
        return dp[len(s)]
```


![[Pasted image 20260622122441.png]]
```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        dp = [1]*(len(nums)+1)


        for i in range(1, len(nums)):
            print(nums[i])
            for j in range(i):
                if nums[j] < nums[i]:
                    dp[i] = max(dp[i], 1 + dp[j])
        print(dp) 
        return max(dp)

```

again the thing is our base case is 1 for all because ndividually 1 is fine right for each 

then we have an outer loop and an inner loop to check all the values and basically if the ith value is bigger we try to simply add into chain of the jth value and see if the current is better or the new chain is better

e