## Edge List
## Adjcency Matrix
### Undirected Graph
go to row i in the matrix, iterate through all the column j in that row and if the value is 1, count ++ 
**note** : in undirected graph the degree of the vertex is simply sum of its row
```python
def get_neighbors(matrix, vertex):
    neighbors = []
    # Loop through the row of the given vertex
    for j in range(len(matrix[vertex])):
        if matrix[vertex][j] == 1:
            neighbors.append(j)
    return neighbors
```
### Directed Graph
in neighbours : node that points to vertex i, check the column
out neighbours : node that vertex i points to , check the row

```python
# Example Matrix (4x4)
# 1 means node i -> node j
adj_matrix = [
    [0, 1, 0, 0], # Node 0 points to 1
    [0, 0, 1, 1], # Node 1 points to 2 and 3
    [1, 0, 0, 0], # Node 2 points to 0
    [0, 0, 0, 0]  # Node 3 points to nothing
]

def get_out_neighbors(matrix, node):
    # We look at the row of the node
    return [j for j, value in enumerate(matrix[node]) if value == 1]

def get_in_neighbors(matrix, node):
    # We look at the column across all rows
    return [i for i, row in enumerate(matrix) if row[node] == 1]

# Testing for Node 1
print(f"Node 1 points to: {get_out_neighbors(adj_matrix, 1)}") # [2, 3]
print(f"Nodes pointing to 1: {get_in_neighbors(adj_matrix, 1)}") # [0]
```

in numpy 
```python
import numpy as np

matrix = np.array([
    [0, 1, 0, 0],
    [0, 0, 1, 1],
    [1, 0, 0, 0],
    [0, 0, 0, 0]
])

node = 1

# Find indices where value is non-zero
out_neighbors = np.where(matrix[node, :] == 1)[0]
in_neighbors = np.where(matrix[:, node] == 1)[0]

print(f"Out: {out_neighbors}, In: {in_neighbors}")
```
## Adjacency List
### undirected graph
```python
# Undirected Graph Adjacency List
adj_list = {
    0: [1, 2],
    1: [0, 2],
    2: [0, 1],
    3: []  # Node 3 has no neighbors
}
#instead of list inside we can store in set to make more efficient

node = 1
neighbors = adj_list[node]
print(f"Neighbors of {node}: {neighbors}") 
# Output: [0, 2]
```
### Directed graph
```python
# Directed Graph Adjacency List (Out-neighbors)
adj_list = {
    0: [1],       # 0 -> 1
    1: [2, 3],    # 1 -> 2, 1 -> 3
    2: [0],       # 2 -> 0
    3: []         # 3 points to nothing
}

node = 1
out_neighbors = adj_list.get(node, []) #if key is missing it will return [], thats why after node, []
# Result: [2, 3]

def get_in_neighbors(graph, target):
    in_neighbors = []
    for node in graph:
        if target in graph[node]:
            in_neighbors.append(node)
    return in_neighbors

# Testing for Node 1
print(get_in_neighbors(adj_list, 1)) # Result: [0]

```


