![[Pasted image 20260504211907.png]]
basically if we squish SCC into a single node we will get a DAG (directed acyclic graph)

- If an SCC has an edge pointing out, it’s a **Source**.
- If an SCC only has edges pointing in, it’s a **Sink**.

so in this algorithm first we will do standard DFS with numbering [[cycle detection]] (see this for numbering)

as the nodes complete their post step, we add them into a stack
so at the top of stack we will have node with highest post number and lowest will be obviously lowest post number

now we reverse all the edges in the graph $A \rightarrow B$ becomes $B \rightarrow A$
basically we transpose the matrix

now we do second DFS
we pop from our stack

actually lets do till this step to understand it better
![[Pasted image 20260504214835.png]]
so this is what we numbered
(btw 4 to 6  is also connected i didnt see and wasted some 15 minutes lol)

so now we have stack 
[7, 5, 6, 4, 1, 3, 2, 0]

now we transpose and our graph looks like this now
![[Pasted image 20260504215441.png]]

now we pop from our stack
we get 0, start DFS from 0, we go 0 -> 3 -> 2 -> 0 = one SCC spotted (0, 2, 3)

pop 2 alread visited skip, pop 3 already visited skip

pop 1, start DFS from 1, 0 is visited skip, visit 5, visit 0 skip, visit 4 , visit 1 -> another SCC spotted (1, 5, 4)

pop 4 -> skip
pop 6 -> another SCC
pop 5 -> skip
pop 7 -> another SCC

![[Pasted image 20260505011229.png]]

but whats the use of them??
If you treat each SCC as a single "super-node," the resulting graph is always a **DAG (Directed Acyclic Graph)**. This is called a **Condensation Graph**.

allowing us to use algorithms that work only on DAGs like topological Sort

In logic and software engineering, you often have "if-then" constraints. For example: _"If I use library A, I must use library B. If I use library B, I cannot use library A."_
- **The Use:** We can model these as a directed graph. If a variable $X$ and its opposite $\neg X$ end up in the **same SCC**, it means your logic is impossible (a contradiction). This is how modern compilers and package managers (like `npm` or `pip`) check for circular dependencies.



