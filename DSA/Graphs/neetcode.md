# valid tree

In graph theory, a valid tree with $n$ nodes _must_ have exactly $n - 1$ edges.

- If it has fewer than $n - 1$ edges, it is **physically impossible** for it to be fully connected.
    
- If it has more than $n - 1$ edges, it is **physically guaranteed** to contain a cycle.
    

This means you can add a massive shortcut at the very top of your function:

if len(edges) != n - 1:
    return False


see this problem
https://neetcode.io/problems/valid-tree/history?list=neetcode150&submissionIndex=0


oh 