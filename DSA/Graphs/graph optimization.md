## Vertex Cover 
A set of vertices such that every edge in the graph is touched by atleast one vertex in set 

A hotel wants to install security cameras, All corridors are straight lines 
Camera can monitor all corridors that meet at an intersection
Minimum number of cameras needed?

![[Pasted image 20260505163259.png]]
we can see we need 2 vertices, v1 and v2 to cover everything

its NP hard problem, theres no know perfect algorithm for this
but to solve it greedily we can just take any edge between u and v which is not covered, take both u and v in our vertex cover set, throw away all the edges touched by u or v, repeat until all edges are done.

By taking both, you're guaranteed to be within 2x of the best possible answer.

> A set of vertices $S$ is a **Vertex Cover** if and only if its complement ($V - S$) is an **Independent Set**.

or we can do backtracking right, each node, u we have a choice Camera or No Camera,
if we choose No camera then every single node connected with u must have to get camera

## Independent Set
instead of cctv now we want space for rover teams to practice (IRC SCENES), so now 
- If two teams are placed at intersections that are directly connected by a corridor, they will see each other and thats not good.
- **The Goal:** Find the **Maximum Independent Set (MIS)**—the largest number of teams you can add such that no two sees each other.

if S is an independent Set, V-S is a vertex cover
so now we can choose max 4 points such that they dont see each other


this is also NP hard
we can solve this also similar to backtracking

## Matching
A **Matching** is a subset of edges $M \subseteq E$ such that no two edges share a common vertex. In simpler terms, each vertex can be part of at most one "pair."

example:
Class project can be done by one or two people 
	If two people, they must be friends

![[Pasted image 20260505164843.png]]
lets say this is the graph of friendship
we need to form as many pairs as possible to minimize the number of people working alone

so if we choose an edge between say v0 and v2 then thats a pair
and obv no 2 edge can have a common vertex

![[Pasted image 20260505165024.png]]
this is the max matching we can do 

we can solve this with Edmonds Blossom Algorithm



