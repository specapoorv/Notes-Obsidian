we want to go from start pose to goal pose
the start pose node's cost = 0 from here we can move in random direction
and form another node with its value being how much distance we traveled to get there say = 2
do it again this time traveled 1 so node value = 2+1 = 3
now if we reach a node which we have already explored 
then lower node value is taken and bigger value connecting node is removed

we can do this infinitely to get the shortest path, obv its ineficient

## search based method
![[Pasted image 20250306200623.png]]
like the method discussed above here also we are going randomly, but in a more methodical way,
but due to calculating each node, its expensive computationaly

### A*
A* does the same but it prioritizes some nodes to search first which will give goal pose by measuring some other heuristic 
(like straight line distance from start to goal + cost of node = absolute minimum cost of path)

![[Pasted image 20250306201011.png]]
like here although going down (10) was less expensive but it decreased not so much the heuristic, so 14 is better 

##### advantages and disadvantages
efficient for high dimensional spaces, find near optimal paths, works well for complex environment
but slower than RRT* 

good for static maps with good heursitic
can be adapted for dyanmic obstacles but requires frequent recalculation


### Dijkstra's Algorithm
![[Pasted image 20250308190125.png]]
like A* we will create a tentative distance list (A = 0 all other = infinity distance)
then update the distances, so  B, D = 2, 8 and choose smallest distance in that (node = B) 
now do the same from B, D = 2+5 and E = 2+5, update both since both are less than earlier values
put B in visited node now
now from D check unvisited nodes = E and F and do same

gives a decent optimal path but very slow 
and explores unnecessary paths

suitable for known weighted graph but since it recalculates path from scratch very inefficient for dynamic obstacles

### BFS
utilizes a queue data (FIFO)
![[Pasted image 20250308232647.png]]
here also enqueue node, mark it visited
then dequeue process it
after 3 we go to 1 first then 5th (or 5th then 1st)
then neighbours of 1 = 7, then neighbours of 5 = 2, 4

idea is to have the node whose immediate neighbours have to be traversed to be at top of queue
so after 3 qe enqueue 1 then 5, then pop so 1 comes out now queue 7 and so on

(bfs is good to find a "shortest path", dfs tell us if a path exists or not)

simple to implement
but very slow in large maps, high memory usage

suitable for small static maps but since this also expands all nodes, inefficient for dyanamic
## Sampling based Methods
we can see as grid cells inc, more computation
for this problem this method

in most maps, we can pass through in a certain direction until a corner or something comes from where we have to turn
![[Pasted image 20250306201935.png]]
with A* we have to calculate every grid cell to yellow circle
but if we only checked the yellow circle node and calcualated straight line cost
it would have reduced computation

so how do we pick this nodes
- randomly select them = sampling
### Rapidly exploring Random Trees (RRT)
![[Pasted image 20250306202252.png]]
we dont just pick random nodes as if distance is large then it can be very much away from optimal path
so we put a max distance in which we can pick a random node and if there's an obstacle in between we just ignore it
also whatever random node we pick we connect it to the nearest node in the tree
and we will continue to do this until we have a node that is within some threshold distance of goal pose

now why its called exploring is because so many nodes explores in various places and one part goes toward goal
![[Pasted image 20250306202742.png]]
probably not optimal, but we got it using fewer nodes 

#### RRT*
node selection process is same
but this time when we decide a random node we will not necessarily connect it to the closed node, but see other nodes in a search radius and try to connect them to maintain tree structure and see if they have less path length
![[Pasted image 20250308174829.png]]
--- https://www.sciencedirect.com/science/article/abs/pii/S1877750322002964 (read this introducing greedy in rrt*)

finds near optimal path over time but not optimal initially
can be slow in cluttered environment

decent for static map but good for obstacle avoidance hence good in dyanmic environment


## Time and Space Complexity

| algorithm | Time Complexity                        | Space Complexity | Efficiency                                                                                                                  |
| --------- | -------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| RRT*      | $O(n\log n)$                           | $O(n)$           | efficient for large space, grows logartihmically with nodes, efficient memory usage                                         |
| A*        | $O(b^d)$ in worst case, average = O(E) | $O(b^d)$         | exponential growth, inefficient for deep search in some cases (depends on heuristic), generally efficient, high space usage |
| BFS       | $O(b^d)$                               | $O(b^d)$         | memory intensive and inefficient                                                                                            |
| Dijkastra | O(V + ElogV), in worst case O(V^2)     | O(V+E)           | more memory and time efficient than BFS but still not good enough                                                           |


so finally best is RRT* since it has dynamic obstacle avoidance too
but if we already have a global map(usign SLAM or other methods) and a good heuristic then we can use A* to get optimal path
further if we have a map we can create submap in it to find optimal path to do some fucntion of rover

many algorithms like D*, Hybrid A*, DRL based path planning, fast Marching method , graph neural networks, artifical potential field algorithm can be also used as alternatives 
https://github.com/ZYunfeii/UAV_Obstacle_Avoiding_DRL (this is a good repo, exploring rl based methods for both static and dynamic map)


