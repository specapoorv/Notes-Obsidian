## Breadth First Search
![[Pasted image 20260418170134.png]]
https://medium.com/basecs/going-broad-in-a-graph-bfs-traversal-959bd1a09255

steps :
1. Add a node/vertex from the graph to a queue of nodes to be “visited”.
2. Visit the topmost node in the queue, and mark it as such.
3. If that node has any neighbors, check to see if they have been “visited” or not.
4. Add any neighboring nodes that still need to be “visited” to the queue.
5. Remove the node we’ve visited from the queue.

![[Pasted image 20260419164118.png]]

enqueing f and a we can do in any order it doesnt matter
then we go to f, mark it as visited and then add its neighbours vertices 

and this goes on 
![[Pasted image 20260419171902.png]]
![[Pasted image 20260419172312.png]]

![[Pasted image 20260419172417.png]]


### Complexities of BFS
![[Pasted image 20260419173715.png]]
![[Pasted image 20260419173743.png]]


![[Pasted image 20260419173926.png]]


alright now the theory is done lets look at implementations

## Implementation 
### Adjacency Matrix - BFS
create a queue, put start node
keep a boolean list to track which nodes we visited
while queue isnt empty:
	put the first node
	look at its row in adjacency matrix
	For every **column** where the value is `1`, if that node hasn't been visited, mark it visited and add it to the queue.

```python
from collections import deque

def bfs_adjacency_matrix(matrix, start_node):
    num_nodes = len(matrix)
    visited = [False] * num_nodes
    traversal_order = []
    
    # Initialize the queue with the starting node
    queue = deque([start_node])
    visited[start_node] = True
    
    while queue:
        # 1. Dequeue a node
        current_node = queue.popleft()
        traversal_order.append(current_node)
        
        # 2. Look at the row for current_node to find neighbors
        # row = matrix[current_node]
        for neighbor_idx, is_connected in enumerate(matrix[current_node]):
            # 3. If there is an edge and we haven't visited it yet
            if is_connected == 1 and not visited[neighbor_idx]:
                visited[neighbor_idx] = True
                queue.append(neighbor_idx)
                
    return traversal_order

# --- Testing ---
# Graph: 0-1, 0-2, 1-3
#   0
#  / \
# 1   2
# |
# 3
example_matrix = [
    [0, 1, 1, 0], # Node 0
    [1, 0, 0, 1], # Node 1
    [1, 0, 0, 0], # Node 2
    [0, 1, 0, 0]  # Node 3
]

print("BFS Traversal Order:", bfs_adjacency_matrix(example_matrix, 0))
# Output: [0, 1, 2, 3]

```

time complexity is O(V^2) 
#### The "Discovery" vs "Visit"
In BFS, you should mark a node as `visited = True` **the moment you add it to the queue**, not when you pop it. If you wait until you pop it, you might add the same node to the queue multiple times from different neighbors!

### Adjacency Matrix - DFS
```python
def dfs_recursive(matrix, node, visited=None):
    if visited is None:
        visited = [False] * len(matrix)
    
    # 1. Mark current node as visited
    visited[node] = True
    print(f"Visited: {node}")
    
    # 2. Look at the row for this node
    for neighbor, is_connected in enumerate(matrix[node]):
        # 3. If connected and NOT visited, dive deeper
        if is_connected == 1 and not visited[neighbor]:
            dfs_recursive(matrix, neighbor, visited)

# --- Example Graph ---
# 0 - 1 - 3
# 0 - 2
# (A path: 0 -> 1 -> 3, then backtrack to 0 to find 2)
example_matrix = [
    [0, 1, 1, 0], # Node 0
    [1, 0, 0, 1], # Node 1
    [1, 0, 0, 0], # Node 2
    [0, 1, 0, 0]  # Node 3
]

print("DFS Traversal:")
dfs_recursive(example_matrix, 0)
```

```python
def dfs_recursive_adj_list(graph, node, visited=None):
    if visited is None:
        visited = [False] * len(graph)
    
    # 1. Mark current node as visited
    visited[node] = True
    print(f"Visited: {node}")
    
    # 2. Directly loop through the neighbors of this node
    for neighbor in graph[node]:
        # 3. If the neighbor has NOT been visited, dive deeper
        if not visited[neighbor]:
            dfs_recursive_adj_list(graph, neighbor, visited)

# --- Example Graph (Same as your matrix example) ---
# 0 - 1 - 3
# 0 - 2
# Represented as an Adjacency List:
example_graph = [
    [1, 2],    # Node 0 is connected to 1 and 2
    [0, 3],    # Node 1 is connected to 0 and 3
    [0],       # Node 2 is connected to 0
    [1]        # Node 3 is connected to 1
]

print("DFS Traversal:")
dfs_recursive_adj_list(example_graph, 0)
```

### Adjacency List - BFS

```python
from collections import deque

def bfs_adjacency_list(graph, start_node):
    # Track visited nodes to avoid infinite loops
    visited = set()
    # Use deque for O(1) pops from the left
    queue = deque([start_node])
    
    # Mark the start node as visited immediately
    visited.add(start_node)
    traversal_order = []

    while queue:
        # Pop the oldest node added (First-In-First-Out)
        current = queue.popleft()
        traversal_order.append(current)
        
        # In a list, we just loop through the neighbors directly!
        # No 'if value == 1' check needed.
        for neighbor in graph.get(current, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
                
    return traversal_order

# --- Example Graph ---
# 0 -> 1, 2
# 1 -> 3
# 2 -> 4
# 3 -> 4
adj_list = {
    0: [1, 2],
    1: [3],
    2: [4],
    3: [4],
    4: []
}

print("BFS Order:", bfs_adjacency_list(adj_list, 0))
# Output: [0, 1, 2, 3, 4]

```

