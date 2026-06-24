also see [[DSA/Graphs/union find|union find]]
and [[topological sort]]
## Cycle detection in  Undirected graph
In an undirected graph, a cycle exists if you reach a node that has already been **visited**, and that node is **not the parent** (the node you just came from).


```python
def has_cycle_undirected(matrix, node, visited, parent):
    visited[node] = True
    
    for neighbor, is_connected in enumerate(matrix[node]):
        if is_connected == 1:
            # If neighbor is not visited, recurse
            if not visited[neighbor]:
                if has_cycle_undirected(matrix, neighbor, visited, node):
                    return True
            # If neighbor is visited and NOT the parent, cycle found!
            elif neighbor != parent:
                return True
    return False

# Usage
num_nodes = len(example_matrix)
visited = [False] * num_nodes
# We start with parent -1
print("Cycle exists:", has_cycle_undirected(example_matrix, 0, visited, -1))
```


```python
def has_cycle_undirected_adj_list(graph, node, visited, parent=-1):
    # 1. Mark the current node as visited
    visited[node] = True
    
    # 2. Directly loop through the neighbors of this node
    for neighbor in graph[node]:
        # If the neighbor has NOT been visited, recurse into it
        if not visited[neighbor]:
            if has_cycle_undirected_adj_list(graph, neighbor, visited, node):
                return True
        
        # If neighbor IS visited, check if it's the parent.
        # If it's NOT the parent, we just found a cycle!
        elif neighbor != parent:
            return True
            
    return False

# --- Example Graph (Undirected Cycle: 0 - 1 - 2 - 0) ---
example_graph = [
    [1, 2],    # Node 0 is connected to 1 and 2
    [0, 2],    # Node 1 is connected to 0 and 2
    [0, 1]     # Node 2 is connected to 0 and 1
]

num_nodes = len(example_graph)
visited = [False] * num_nodes

# Start DFS from node 0 with a dummy parent of -1
print("Cycle exists:", has_cycle_undirected_adj_list(example_graph, 0, visited, -1))
```
## Cycle detection in directed graph
logic is like 
you maintain a boolean list of all the vertices
when you visit them you turn it true, when you backtrack you turn it false and come back

so take an example for this graph
0->4, 1
1->2
2->3
3->1
4-> None

you visit 0, turn it True, visit all its children,
we first visit 4 turn it True, then 4's children is None so we backtrack to 0 , but we have turned 4 as False
so now we visit 1, turn it True
then we visit 2 turn it True
until we come at 3, now we go to 3's child 1, we go and turn it True but its already True so we know cycle is there

```python
def has_cycle_directed(matrix):
    n = len(matrix)
    visited = [False] * n
    path = [False] * n  # This tracks the current recursion stack

    def dfs(u):
        visited[u] = True
        path[u] = True  # Mark as "Visiting" (Gray)

        # Scan Row u for neighbors
        for v in range(n):
            if matrix[u][v] == 1:
                # 1. If neighbor is on current path, it's a cycle!
                if path[v]:
                    return True
                # 2. If neighbor is unvisited, recurse into it
                if not visited[v]:
                    if dfs(v):
                        return True
        
        # BACKTRACKING: Mark as False before the function ends
        path[u] = False 
        return False

    # Check every node in case the graph is disconnected
    for i in range(n):
        if not visited[i]:
            if dfs(i):
                return True
    return False
```

```python
def has_cycle_directed_adj_list(graph):
    """
    Detects a cycle in a directed graph represented as an adjacency list.
    graph: A dictionary or list of lists where graph[u] contains all neighbors of u.
    """
    n = len(graph)
    visited = [False] * n
    path = [False] * n  # Tracks the current recursion stack (Gray vertices)

    def dfs(u):
        visited[u] = True
        path[u] = True  # Move node to the current recursion stack

        # Directly loop through the neighbors of u
        for v in graph[u]:
            # 1. If neighbor is on the current path, we found a back-edge (cycle)!
            if path[v]:
                return True
            # 2. If neighbor is unvisited, recurse into it
            if not visited[v]:
                if dfs(v):
                    return True
        
        # BACKTRACKING: Remove the node from the recursion stack
        path[u] = False
        return False

    # Check every node to handle disconnected graphs
    # Assuming nodes are 0-indexed integers from 0 to n-1
    for i in range(n):
        if not visited[i]:
            if dfs(i):
                return True
                
    return False
```

### Using Discovery/Finish Time method
- **$pre(u)$**: The time you first stepped into node $u$.
- **$post(u)$**: The time you finally walked out of node $u$ after checking all its children.

The interval $[pre(u), post(u)]$ represents the **lifespan** of node $u$ on the recursion stack.
![[Pasted image 20260504210238.png]]
u is the node pointing towards v
v is the node being pointed to
so you find what edge is in (0,5) or (3,0)
finding what type of edge is in (0,3) doesnt make sense because it doesnt exist in the graph it self
###### 1. Tree/Forward Edges: "The Nested Box"
**Rule:** $[pre(v), post(v)]$ is inside $[pre(u), post(u)]$.

- **What it means:** You entered $u$, and _while you were still inside $u$_, you entered and finished $v$.
- **The logic:** This proves $v$ is a descendant of $u$.
    - If you discovered $v$ directly from $u$, it's a **Tree Edge*. 
    - If you discovered $v$ much later through a long path but $u$ was still open, it's a **Forward Edge**.
###### 2. Back Edges: "The Reverse Nest"
**Rule:** $[pre(u), post(u)]$ is inside $[pre(v), post(v)]$.

- **What it means:** You were already inside $v$ (it was open), and now you've found an edge from $u$ _back_ to it.
- **The logic:** This is your **Cycle**. You are at $u$, and you see $v$, but $v$ is an "ancestor" who hasn't finished yet. You're pointing back up the family tree.
###### 3. Cross Edges: "The Disjoint Intervals"
**Rule:** The times don't overlap at all.

- **What it means:** You finished $v$ completely ($post(v)$ happened) before you even stepped foot into $u$ ($pre(u)$).
- **The logic:** $v$ is not an ancestor, and it’s not a descendant. It’s just some other node in a different branch that you already finished exploring. **This is why cross edges don't form cycles.**


#### whats the use of this?
- **Ancestry Test:** If I want to know if node 500 is a descendant of node 2, I just check if $pre(2) < pre(500)$ and $post(2) > post(500)$. It’s an $O(1)$ calculation!
- **Topological Sort:** In a Directed Acyclic Graph (DAG), if you sort nodes by their $post$ times in descending order, you get a perfect valid ordering of tasks.

