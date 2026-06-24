Both **Bellman-Ford** and **Floyd-Warshall** are classic dynamic programming algorithms used to find the shortest paths in a graph

Bellman ford can handle Negative weights unlike Djikstra, its  also a single source shortest path algorithm (SSSP)

while floyd-warshall can tell for each node shortest distance for other node Multi source shortest path (MSSP)

if we need to find for multiple nodes shortest path we can technically run djisktra N times for N nodes so time complexity would be O(N^2)* N = O(N^3)

### Bellman Ford
peak thing is 
**After the i-th iteration, Bellman-Ford has correctly found the shortest paths that use at most i edges.**



core is relaxation step, we do relaxation for n-1 times

flow is like this-
- we initialise a distance array as infinite except source node (source is 0)
- now we have a loop running n-1 times
- in the loop we iterate through all the nodes and if the node is reachable that is the distance is not infinity we go inside it or we skip it
- inside the node we get the neighbours v and the weight
- now comes the _relaxation step_ we check if going through u to v is shorter or the current distance of v is shorter

we do full loop n-1 times


``` python
def bellman_ford(n, adj, source):
    """
    n      : number of vertices (0 to n-1)
    adj    : adjacency list
             adj[u] = [(v, weight), ...]
    source : source vertex

    Returns:
        dist -> shortest distances from source
        None -> if a negative weight cycle exists
    """

    INF = float('inf')
    dist = [INF] * n
    dist[source] = 0

    # Relax all edges n-1 times
    for _ in range(n - 1):
        updated = False

        for u in range(n):
            if dist[u] == INF:
                continue

            for v, wt in adj[u]:
                if dist[u] + wt < dist[v]:
                    dist[v] = dist[u] + wt
                    updated = True

        # Early stopping if no updates
        if not updated:
            break

    # Check for negative weight cycles
    for u in range(n):
        if dist[u] == INF:
            continue

        for v, wt in adj[u]:
            if dist[u] + wt < dist[v]:
                print("Negative weight cycle detected")
                return None

    return dist
```

the updated flag is a lil optimization trick

so after n-1 times we should have a final distance list but if the distance list updates in nth times as well = negative weight cycle found!

#### Negative weight cycle
A **negative weight cycle** is a cycle in a graph whose total edge weights add up to a negative number.

For example:
```
A --(2)--> B
B --(-5)--> C
C --(1)--> A
```

The cycle is:
```
A → B → C → A
```

Total weight:
```
2 + (-5) + 1 = -2
```
Since the sum is negative, this is a **negative weight cycle**.

Why is this a problem?
Suppose you want the shortest distance from `A` to `C`.
One path is:
```
A → B → CCost = 2 + (-5) = -3
```
But because there's a negative cycle, you can keep looping around it:
```
A → B → C → A → B → C
```
Cost:
```
-2 + (-3) = -5
```
Loop again:
```
A → B → C → A → B → C → A → B → C
```
Cost:
```
-7
```
You can keep going forever:


#### why relaxation n-1 times
assume this skewed graph
A->B->C
in first iteration we will skip B and C because they are not reachable (dist = infinity)
we will take only A neighbour and update B distance, we havent relaxed C 

so we have to relax all the edges and total number of edge = n-1 without cycle
and so if we just do it n-1 time we can acheive 


A shortest path in a graph without negative cycles is always a simple path and therefore contains at most `n-1` edges. 

Bellman-Ford guarantees that after the `i`-th relaxation pass, all shortest paths using at most `i` edges have been found. Hence after `n-1` passes, all shortest paths have been computed.

NOTE : the above implementation wont make it happen

chatgpt says it perfectly

###### Why do we relax edges `n-1` times in Bellman-Ford?

A shortest path in a graph without negative cycles is always a **simple path** (no repeated vertices). Therefore, a shortest path can contain at most `n-1` edges.

The key invariant of Bellman-Ford is:

> After the `i`-th relaxation pass, all shortest paths using at most `i` edges have been found.

Consider a skewed graph:

```text
A → B → C → D
```

Initially:

```python
dist[A] = 0
dist[B] = inf
dist[C] = inf
dist[D] = inf
```

- Before any iteration, we only know paths using `0` edges (the source itself).
    
- After the 1st iteration, we know all shortest paths using at most `1` edge.
    
- After the 2nd iteration, we know all shortest paths using at most `2` edges.
    
- After the 3rd iteration, we know all shortest paths using at most `3` edges.
    

This works because during each iteration, we use the distances computed in the **previous iteration** and extend them by exactly one edge.

Hence:

```text
0 iterations → paths with ≤ 0 edges
1 iteration  → paths with ≤ 1 edge
2 iterations → paths with ≤ 2 edges
...
n-1 iterations → paths with ≤ n-1 edges
```

Since every shortest path contains at most `n-1` edges, after `n-1` passes all shortest paths must have been computed.

To preserve this property, Bellman-Ford should conceptually read from the previous iteration and write to a temporary array. Otherwise, a single iteration may propagate information through multiple edges.

so the correct implementation is 

```python
def bellman_ford(n, flights, src):
    INF = float('inf')

    dist = [INF] * n
    dist[src] = 0

    for _ in range(n - 1):
        temp = dist[:]      # distances from previous iteration
        updated = False

        for u, v, w in flights:
            if dist[u] == INF:
                continue

            if temp[v] > dist[u] + w:
                temp[v] = dist[u] + w
                updated = True

        dist = temp

        if not updated:
            break

    return dist
```

we make a temp array and change that only in the next iteration we update distances



#### How to store the path along with shortest distance
Whenever you relax an edge `u -> v`, record that `u` is the predecessor of `v`.

```python
distance = [float('inf')] * n
parent = [-1] * n

distance[src] = 0

for _ in range(n - 1):
    updated = False

    for u in range(n):
        if distance[u] == float('inf'):
            continue

        for v, weight in adj_list[u]:
            if distance[v] > distance[u] + weight:
                distance[v] = distance[u] + weight
                parent[v] = u          # store predecessor
                updated = True

    if not updated:
        break
```

#### question : 

##### Cheapest Flights Within K Stops

There are `n` airports, labeled from `0` to `n - 1`, which are connected by some flights. You are given an array `flights` where `flights[i] = [from_i, to_i, price_i]` represents a one-way flight from airport `from_i` to airport `to_i` with cost `price_i`. You may assume there are no duplicate flights and no flights from an airport to itself.

You are also given three integers `src`, `dst`, and `k` where:

- `src` is the starting airport
- `dst` is the destination airport
- `src != dst`
- `k` is the maximum number of stops you can make (not including `src` and `dst`)

Return **the cheapest price** from `src` to `dst` with at most `k` stops, or return `-1` if it is impossible.


### Floyd Warshall
> Shortest paths from **every node** → every other node

also it can work with negative edges and detect negative cycles

That is, after running the algorithm, you can answer:
```
distance(A, B)
distance(A, C)
distance(B, D)
distance(C, A)...
```
in O(1) time.

so we use matrix we have A0 the adj_matrix
| |0|1|2|
|0|0|3|10|
|1|∞|0|2|
|2|∞|∞|0|

0->2 is 10

so the core algo is we ask 
is the shortest path from i to j improved if we go through k
`dist[i][j] =min(dist[i][j], dist[i][k] + dist[k][j]))`

```python
def floyd_warshall(n, edges):
    INF = float('inf')

    dist = [[INF] * n for _ in range(n)]

    # Distance to self is 0
    for i in range(n):
        dist[i][i] = 0

    # Fill direct edges
    for u, v, w in edges:
        dist[u][v] = w

    # Floyd-Warshall
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] == INF or dist[k][j] == INF:
                    continue

                dist[i][j] = min(
                    dist[i][j],
                    dist[i][k] + dist[k][j]
                )

    return dist
```

#### Complexity
- Time: **O(V³)**
- Space: **O(V²)**

#### How does it detect negative cycles
so we know `dist[i][i] will remain 0` but if somewhere like 
A --2--> B
B --(-5)--> C
C --1--> A

eventually it will discover that 
`dist[A][A] > dist[A][B] + dist[B][C] + dist[C][A]`
and it updates 0 to something negative

after running floyd warshall we can do this simply
```python
for i in range(n):
    if dist[i][i] < 0:
        print("Negative cycle exists")
```

