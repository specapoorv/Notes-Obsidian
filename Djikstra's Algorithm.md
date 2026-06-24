two step
at each step, 
- update estimates
- explore the least dist one from unexplored

```python
def dijkstra(graph, src):
	num_vertices = len(graph)
	dist = [float('inf')]*num_vertices
	dist[src]=0
	explored=[False]*num_vertices
	
	for _ in range(num_vertices): 
		u = -1 
		min_dist = sys.maxsize 
		
		for i in range(num_vertices): 
			if not visited[i] and dist[i] < min_dist: 
				min_dist = dist[i] 
				u = i 
	
			if u == -1: 
				break
```