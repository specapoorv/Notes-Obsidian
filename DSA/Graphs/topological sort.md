only possible on DAGs (directed acyclic graph)
so if you have seen cycle detetion with DFS then its very easy

In DFS, when a node has completely finished exploring all of its neighbors, it is about to pop off the recursion stack. This means **every node that depends on it has already been visited**.

If we record nodes right at that moment (during **backtracking**), we get the topological order in reverse! So, if we just push the node to a list right before `path[u] = False`, and then reverse that list at the very end, we get our Topological Sort.


```python
def topological_sort_adj_list(graph):
    n = len(graph)
    visited = [False] * n
    path = [False] * n  # Tracks the current recursion stack
    topo_order = []

    def dfs(u):
        visited[u] = True
        path[u] = True  # Mark as "Visiting"
        
        # Look directly at u's neighbors in the adjacency list
        for v in graph[u]:
            # 1. Cycle Check: Is the neighbor already in the current stack?
            if path[v]:
                return True
            # 2. Recurse if the neighbor hasn't been visited yet
            if not visited[v]:
                if dfs(v):
                    return True
        
        # Backtracking: u is completely finished. Add it to our list.
        topo_order.append(u)
        path[u] = False 
        return False

    # Check every node to handle disconnected graph pieces
    for i in range(n):
        if not visited[i]:
            if dfs(i):
                print("Cycle detected! Topological sort impossible.")
                return []
                
    # Reverse the list to get the final correct ordering
    return topo_order[::-1]
```