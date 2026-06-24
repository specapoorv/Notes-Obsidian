**problem-solving technique where you try all possible options, but abandon (“backtrack”) a path as soon as you know it won’t work**.

like in a maze go until you find a dead end then come back (backtrack)

Template goes like this ->

```python
def backtrack(state, choices):
    if is_solution(state):
        record(state)
        return

    for choice in choices:
        if not valid(choice, state):
            continue

        # 1. choose
        make_move(state, choice)

        # 2. explore
        backtrack(state, updated_choices)

        # 3. un-choose (BACKTRACK)
        undo_move(state, choice)
```

see an example

'''Given a string containing digits from `2-9` inclusive, return all possible letter combinations that the number could represent. Return the answer in **any order**.

A mapping of digits to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.  
**Example 1:  
**Input: digits = “23”  
Output: [“ad”,”ae”,”af”,”bd”,”be”,”bf”,”cd”,”ce”,”cf”]

![[Pasted image 20260417175939.png]]

so its like 
Start ""
 ├── a
 │    ├── ad
 │    ├── ae
 │    └── af
 ├── b
 │    ├── bd
 │    ├── be
 │    └── bf
 └── c
      ├── cd
      ├── ce
      └── cf


now lets build our template from this:
state = current string we are building, it could be "a", "ad" so on
choices = letters corresponding to current digit
path = trajectory we have chosen so far
base case = when len(path) == len(digits)

solution
```python
def letterCombinations(digits):
    if not digits:
        return []

    phone = {
        "2": "abc",
        "3": "def",
        "4": "ghi",
        "5": "jkl",
        "6": "mno",
        "7": "pqrs",
        "8": "tuv",
        "9": "wxyz"
    }

    result = []

    def backtrack(index, path):
	    #our state is index, path is trajectory
		#base case, comparing with state because state holds the info for len(path)
        if index == len(digits):
            result.append(path)
            return

        # get letters for current digit = getting choices for the state
        letters = phone[digits[index]]

        for ch in letters: #for choice in choices
            # choose
            path += ch #update trajectory

            # explore = move state ahead
            backtrack(index + 1, path)

            # undo (important!)
            path = path[:-1]

    backtrack(0, "")
    return result
```

