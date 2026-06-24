Graph is a flow structure that represent pairwise relationships between objects
- Nodes : entities whose relationships are expressed using edges
- Edges : components used to represent the relationship between nodes

Root Node : ancestor of all other nodes in a graph, each graph has exactly one root node 
Leaf Nodes : nodes that have no outgoing edges

undirected graph: all edges are bidirectional 
![[Pasted image 20260418163351.png]]
directed graph : all edges are unidirectional
![[Pasted image 20260418163402.png]]

weighted graph, each edge is assigned a weight or cost

cyclic: a graph is cyclic if the graph has a path that starts from a vertex and ends at same vertex
tree : undirected and acyclic graph 

A path is a sequence of vertices connected by edges
Degree of vertex i, Number of edges incident on 

- [[Representations]]
	[[finding neighbours]]
- [[Traversal]]
	[[checking reachability]]

- [[Basic Problems]]
- [[Intermediate Concepts]]
- [[Shortest Paths]]
- [[Advanced Graphs]]

#### 1. Representation (very important, don’t skip)

- Adjacency list
- Adjacency matrix (just know it)
- Directed vs undirected

If this is shaky → everything else breaks.

---

#### 2. Traversals (core foundation)

- **DFS (Depth First Search)**
- **BFS (Breadth First Search)**

You should deeply understand:

- recursion vs stack (DFS)
- queue mechanics (BFS)
- visited array logic (VERY important—you just struggled with this in backtracking)

---

#### 3. Basic problems (must grind)

- Number of islands
- Connected components
- Flood fill
- Cycle detection (undirected first)

These are where you _internalize traversal_.

---

#### 4. Intermediate concepts

- Topological sort (DAG thinking)
- Cycle detection in directed graphs
- Bipartite graphs

This is where graphs start becoming abstract.

---

#### 5. Shortest paths

- BFS (for unweighted)
- Dijkstra (weighted)
- Bellman-Ford (just conceptually at first)

---

#### 6. Advanced (later, not now)

- Union-Find (DSU)
- Minimum Spanning Tree (Kruskal/Prim)
- Strongly Connected Components