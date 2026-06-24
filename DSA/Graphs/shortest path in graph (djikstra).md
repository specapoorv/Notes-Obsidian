## non weighted graph
simply BFS, first time we encounter target node and we store a parent array to store which node led to which one

assuming adjacency list
```python
from collections import deque

def shortest_path_bfs(matrix, start_node, target_node):
    n = len(matrix)
    # distance[i] stores shortest distance from start_node to i
    distance = [-1] * n 
    # parent[i] helps us reconstruct the actual path
    parent = [-1] * n
    
    queue = deque([start_node])
    distance[start_node] = 0
    
    while queue:
        u = queue.popleft()
        
        # If we reached the target, we can stop early!
        if u == target_node:
            return reconstruct_path(parent, target_node), distance[target_node]
        
        # Look at Row u for neighbors
        for v in range(n):
            if matrix[u][v] == 1 and distance[v] == -1: # Edge exists and v is unvisited
                distance[v] = distance[u] + 1
                parent[v] = u
                queue.append(v)
                
    return None, float('inf') # No path found

def reconstruct_path(parent, target):
    path = []
    curr = target
    while curr != -1:
        path.append(curr)
        curr = parent[curr]
    return path[::-1] # Reverse it to get start -> target
```

Let's use your graph again:
0 → 1,
1 → 4,
0 → 2,
2 → 3,
3 → 0,
4 → 5
![[Pasted image 20260505012558.png]]
(assume 5 is 6 bro)
Find the shortest path from **0 to 5**.

1. **Queue:** `[0]`, **Dist:** `{0:0}`
2. **Pop 0:** Neighbors are 1, 2.
    - Queue: `[1, 2]`, **Dist:** `{1:1, 2:1}`, **Parent:** `{1:0, 2:0}`
3. **Pop 1:** Neighbor is 4.
    - Queue: `[2, 4]`, **Dist:** `{4:2}`, **Parent:** `{4:1}`
4. **Pop 2:** Neighbor is 3.
    - Queue: `[4, 3]`, **Dist:** `{3:2}`, **Parent:** `{3:2}`
5. **Pop 4:** Neighbor is 5.
    - Queue: `[3, 5]`, **Dist:** `{5:3}`, **Parent:** `{5:4}`
6. **Pop 3:** Neighbor is 0.
    - already visited skip
7. **Pop 5:** target Found, recontruct graph
    so we have a list of parent which we will pass


## Weighted Graph
### Dijkstra's Algorithm 
here we use priority queue (Min-heap)

for adjacency matrix
```python
import heapq

def dijkstra(matrix, start_node):
    n = len(matrix)
    # 1. Initialize distances as infinity
    distances = [float('inf')] * n
    distances[start_node] = 0
    
    # 2. Priority Queue stores (distance_to_node, node_index)
    # Using a heap allows us to always get the minimum distance node in O(log V)
    pq = [(0, start_node)]
    
    while pq:
        current_dist, u = heapq.heappop(pq)
        
        # If we found a longer path than we already have, skip it
        if current_dist > distances[u]:
            continue
            
        # 3. Look at neighbors (Row u)
        for v in range(n):
            weight = matrix[u][v]
            if weight > 0:  # If an edge exists
                new_dist = current_dist + weight
                
                # 4. RELAXATION: If we found a shorter way to v, update it
                if new_dist < distances[v]:
                    distances[v] = new_dist
                    heapq.heappush(pq, (new_dist, v))
                    
    return distances
```

```python
import heapq

def dijkstra_adj_list(graph, start_node):
    """
    Dijkstra's algorithm using an Adjacency List.
    
    :param graph: A dictionary or list of lists where graph[u] contains tuples of (v, weight)
    :param start_node: The starting node index
    :return: List of shortest distances from start_node to all other nodes
    """
    n = len(graph)
    # 1. Initialize distances as infinity
    distances = [float('inf')] * n
    distances[start_node] = 0
    
    # 2. Priority Queue stores (distance_to_node, node_index)
    pq = [(0, start_node)]
    
    while pq:
        current_dist, u = heapq.heappop(pq)
        
        # If we found a longer path than we already have, skip it
        if current_dist > distances[u]:
            continue
            
        # 3. Look at neighbors directly from the adjacency list
        # item format: (neighbor_node, weight_of_edge)
        for v, weight in graph[u]:
            new_dist = current_dist + weight
            
            # 4. RELAXATION: If we found a shorter way to v, update it
            if new_dist < distances[v]:
                distances[v] = new_dist
                heapq.heappush(pq, (new_dist, v))
                
    return distances
```