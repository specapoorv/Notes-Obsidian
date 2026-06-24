If a problem asks you to **group things together**, **count independent groups**, or **check if two things are connected while building a network**, Union-Find should immediately cross your mind.

initially everyone is their own parent

Union-Find relies on two core operations:

1. **Find:** You pick a person and ask, _"Who is your ultimate boss?"_ If two people have the same ultimate boss, they are in the same group.
    
2. **Union:** If two people from _different_ groups want to connect, their ultimate bosses meet, and one boss agrees to answer to the other. Now, the two groups are merged into one.

### path compression
basically if chain is like A->B->C->D, then as we find parent of A we will update B and C as well

`parent[i] = find(parent[i])`


## Find Function

```python
def find(i):
    if parent[i] == i:
        return i
    parent[i] = find(parent[i]) # Path compression shortcut
    return parent[i]
```

how do we update parent? -> Union Function

```python
def union(i, j):
    root_i = find(i)
    root_j = find(j)
    if root_i == root_j:
        return False # They are already connected! A cycle is born.
    parent[root_i] = root_j
    return True
```


# examples
![[Pasted image 20260617235536.png]]

![[Pasted image 20260617235602.png]]

![[Pasted image 20260617235633.png]]

![[Pasted image 20260617235701.png]]

Let’s break down Pattern 3 (Grid Merging) and Pattern 4 (Equations) completely. These two are a bit trickier because the data isn't handed to you as a nice list of pairs, but once you see the trick, they become incredibly satisfying to solve.

## Pattern 3: Grid Merging (The Island Counter)

In this problem, you are given a 2D grid of `'1'`s (land) and `'0'`s (water). Your goal is to count how many distinct islands there are.

Plaintext

```
Grid:
[
  ["1", "1", "0"],
  ["1", "0", "0"],
  ["0", "0", "1"]
]
```

Visually, you can see there are **2 islands**: a big L-shaped one in the top-left, and a single isolated cell in the bottom-right.

### The Trick: Converting 2D to 1D

Union-Find usually works with a 1D array or dictionary where each node has a simple number ID (like `0, 1, 2, 3...`). To use Union-Find here, we map every 2D coordinate `(row, col)` to a **unique 1D number** using this standard formula:

$$\text{ID} = (\text{row} \times \text{total\_columns}) + \text{col}$$

For a grid with `total_columns = 3`:

- Cell `(0, 0)` becomes ID: $(0 \times 3) + 0 = \mathbf{0}$
    
- Cell `(0, 1)` becomes ID: $(0 \times 3) + 1 = \mathbf{1}$
    
- Cell `(1, 0)` becomes ID: $(1 \times 3) + 0 = \mathbf{3}$
    
- Cell `(2, 2)` becomes ID: $(2 \times 3) + 2 = \mathbf{8}$
    

### How Union-Find Solves It:

1. **Count the Land:** Look at the grid and count how many `"1"`s exist. In our example, there are **4** land cells. Let's assume `islands = 4`.
    
2. **Scan and Merge:** We loop through the grid. Whenever we find a `"1"`, we check its neighbors (specifically **Right** and **Down** to avoid double-checking).
    
3. If a neighbor is also a `"1"`, we `union` them!
    
    - Scan `(0,0)` [ID 0] $\rightarrow$ Right neighbor `(0,1)` [ID 1] is land. `union(0, 1)` succeeds! `islands` drops to **3**.
        
    - Scan `(0,0)` [ID 0] $\rightarrow$ Down neighbor `(1,0)` [ID 3] is land. `union(0, 3)` succeeds! `islands` drops to **2**.
        
4. The remaining land cells don't touch any new land, so the code finishes.
    
5. **Final Output:** `2`.
    

## Pattern 4: Evaluating Equations (The Logic Test)

You are given an array of strings like: `["a==b", "b==c", "a!=c"]`. You need to say if this math is possible (`True`) or impossible (`False`).

### The Trick: Two-Pass Validation

With Union-Find, we can think of `==` as a "bridge" connecting two letters into the same family. We process this problem in **two separate passes**.

### Step 1: The "Equality" Pass

We ignore the `!=` equations for a moment and _only_ look at the `==` statements. We `union` the variables on both sides.

- **Equation 1:** `"a==b"` $\rightarrow$ `union('a', 'b')`. Now `'a'` and `'b'` are in the same group.
    
- **Equation 2:** `"b==c"` $\rightarrow$ `union('b', 'c')`. Because `'b'` was connected to `'a'`, now `'a'`, `'b'`, and `'c'` all share the exact same ultimate boss (let's say it's `'c'`).
    

### Step 2: The "Reality Check" Pass

Now we loop through _only_ the `!=` equations to see if any of them contradict our groups.

- **Equation 3:** `"a!=c"`
    
- We ask our Union-Find system: _"Are 'a' and 'c' in the same group?"_ by running `find('a')` and `find('c')`.
    
- Both return `'c'`. They are in the same group!
    
- The system catches the lie: _"Wait, you told me earlier that a equals b, and b equals c, which means a MUST equal c. But this equation says `a != c`. That's impossible!"_
    
- **Final Output:** `False`
    

### To wrap it up:

- In the **Grid problem**, Union-Find physically glues neighboring land pieces together.
    
- In the **Equation problem**, Union-Find builds conceptual "trust circles" of equal variables, making it easy to spot a contradiction.
    

Which of these two makes more sense now? We can look at the actual code for either one to make it fully concrete!