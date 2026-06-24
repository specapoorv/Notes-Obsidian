both algorithm are used to find MST of weighted graph

# Min Spanning Tree
A **Minimum Spanning Tree** is a subset of the edges that connects all the vertices together, without any cycles, and with the minimum possible total edge weight.
![[Pasted image 20260618000322.png]]

# Kruskal
Kruskal’s is a **greedy algorithm**. It is incredibly straightforward:
1. **Sort** all the edges in the graph from cheapest (lowest weight) to most expensive.
2. **Look** at the cheapest edge.
3. **Ask:** _"If I add this edge to my cable network, will it create a loop?"_
    - **No loop?** Add it to your network.
    - **Loop?** Skip it and throw it away.
4. **Repeat** until all nodes are connected.

so step 3 is hard how do we know if its adding cycle thats when we use [[DSA/Graphs/union find|union find]] to solve it

overall time complexity = O(ElogE) because sorting edges take more time then union find

#### Implementation
we will solve a problem in which we have to connect n points on a graph with min cost, that is the manhattan distance should be small

```python
from typing import List

class UnionFind:
    def __init__(self, size: int):
        # Initially, every node is its own parent
        self.parent = {i: i for i in range(size)}
        # Rank is used to keep the tree balanced (Union by Rank)
        self.rank = {i: 0 for i in range(size)}

    def find(self, i: int) -> int:
        # Path compression: flattens the structure dynamically
        if self.parent[i] == i:
            return i
        self.parent[i] = self.find(self.parent[i])
        return self.parent[i]

    def union(self, i: int, j: int) -> bool:
        root_i = self.find(i)
        root_j = self.find(j)
        
        if root_i == root_j:
            return False  # They are already in the same set (cycle detected!)
        
        # Union by Rank: attach the smaller tree under the taller tree
        if self.rank[root_i] < self.rank[root_j]:
            self.parent[root_i] = root_j
        elif self.rank[root_i] > self.rank[root_j]:
            self.parent[root_j] = root_i
        else:
            self.parent[root_i] = root_j
            self.rank[root_j] += 1
            
        return True  # Successfully merged two disjoint sets
```
![[Pasted image 20260618144604.png]]
```python
class Solution:
    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        n = len(points)
        edges = []
        
        # Step 1: Generate all possible edges and calculate their weights (Manhattan Distance)
	for i in range(n):
		for j in range(i + 1, n):
		x1, y1 = points[i]
		x2, y2 = points[j]
		dist = abs(x1 - x2) + abs(y1 - y2)
		edges.append((dist, i, j)) # Keep weight first for easy sorting, this is important to do, because points list is not sorted so we cant just find the edge between 2 consecutive points in points list
        
        # Step 2: Sort all edges by weight in ascending order
        edges.sort()
        
        # Step 3: Initialize Union-Find and variables to track the MST
        uf = UnionFind(n)
        mst_weight = 0
        edges_used = 0
        
        # Step 4: Iterate through the sorted edges
        for weight, u, v in edges:
            # If union succeeds, it means u and v were not connected; grab the edge!
            if uf.union(u, v):
                mst_weight += weight
                edges_used += 1
                
                # Optimization: A tree with n nodes only needs exactly n - 1 edges
                if edges_used == n - 1:
                    break
        return mst_weight
```

# Prims
Imagine a map of cities. Instead of looking at all roads across the world at once (like Kruskal's), you pick **one starting city** and set up your headquarters there.

1. Look at all the roads leading out of your current headquarters to _unconnected_ cities.
2. Pick the **absolute cheapest** road.
3. Drive down that road, conquer the new city, and add it to your headquarters network.
4. Now, look at all roads leading out from _both_ of your conquered cities to any remaining unconnected cities.
5. Repeat this process until every city is part of your network.


so now we dont need unionfind because no need of cycle detection, but we need a min heap to constantly give us the cheapest avaialable edge, we cant just sort the edges list and take out the next cheapest
we need the cheapest **available**


basically what we will do is maintain a visited set() and a min heap that has neighbours with their cost 


```python
import heapq
from typing import List

class Solution:
    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        n = len(points)
        if n == 0:
            return 0
            
        # mst_weight tracks total cost, visited tracks nodes already in our tree
        mst_weight = 0
        visited = set()
        
        # Min-Heap stores tuples of: (cost, next_node)
        # We start arbitrarily at node 0 with a deployment cost of 0
        min_heap = [(0, 0)]
        
        # Keep going until our tree contains all N nodes
        while len(visited) < n:
            cost, u = heapq.heappop(min_heap)
            
            # If the node is already in our network, skip it to avoid loops
            if u in visited:
                continue
                
            # Bring this node into our network
            visited.add(u)
            mst_weight += cost
            
            # Look at all other nodes to see what it costs to expand from 'u'
            for v in range(n):
                if v not in visited:
                    x1, y1 = points[u]
                    x2, y2 = points[v]
                    dist = abs(x1 - x2) + abs(y1 - y2)
                    
                    # Push this potential expansion option into our heap
                    heapq.heappush(min_heap, (dist, v))
                    
        return mst_weight
```
