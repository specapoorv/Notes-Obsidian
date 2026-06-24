##### Edge Lists
![[Pasted image 20260419174226.png]]

and the space complexity will be also O(E) because we only store 2 nodes and the weight of the end between them, we dont store if theres no edge

##### Adjacency Matrix
its a binary matrix and for each $A_{i,j}$ if its 1 then theres an edge from vertex i to j 

for weighted graph instead of 1 it will be the weight

in an undirected graph if $A_{i,j}$ = 1 then $A_{j, i}$ = 1
in directed graph if $A_{i,j}$ = 1 then  $A_{j, i}$ may or may not be 1

adjacency matrix gives constant time access O(1) and space complexity is O(V^2)

![[Pasted image 20260418163917.png]]

##### Adjacency List
array A of seperate lists, each element of the array A_i is a list which contains all the vertices that are connected to A_i

for weighted graph, we store weight along with the vertex 

![[Pasted image 20260419174509.png]]
https://medium.com/basecs/from-theory-to-practice-representing-graphs-cfd782c5be38

so here retrieveing one vertex's neighbours is O(1) since we only need vertex's index and we get full list of neighbours (linked list)

to find a specific edge between x and y , we need to find vertex x's adjacency list = o(1) and then find if y is there or not which might take in worst case O(d) where d is the degree of the vertex x


what about space complexity:
first it will need an array V for sure to represent each node
and the highest degree any node can have is V-1 

now the linked list space depends if the graph is undirected or directed

|Representation|Space Complexity|
|---|---|
|Adjacency List|**O(V + E)**|
|Adjacency Matrix|**O(V²)**|

in undirected we have to store 2E entries, in directed its only E
but still its O(E)

## Implementation
- Add a node to the graph.
- Create an edge between any two nodes.
- Check if a node exists in the graph.
- Given a node, return it’s neighbors.
- Return a list of all the nodes in the graph.
- Return a list of all edges in the graph.


### Edge List

now instead of storing edge like this
edge = ("A", "B", 5)
we can have `namedtuple`
```python
from collections import namedtuple

Edge = namedtuple("Edge", ["from_name", "to_name", "weight"])

edge = Edge("A", "B", 5)

print(edge.from_name)  # A
print(edge.weight)     # 5
```


now implementing this

```python
from collections import namedtuple

Edge = namedtuple("Edge", ["from_name", "to_name", "weight"])

class UndirectedGraph:
    '''
    An undirected graph.
    '''
    def __init__(self):
        self._nodes = set()
        self._edges = []

    def add_node(self, name):
        if name in self._nodes:
            return False
        self._nodes.add(name)
        return True

    def add_edge(self, a_name, b_name, weight=1):
        # ensure nodes exist
        self._nodes.add(a_name)
        self._nodes.add(b_name)

        # add edge (only once for undirected)
        self._edges.append(Edge(a_name, b_name, weight))

    def neighbors(self, from_name):
        for edge in self._edges:
            if edge.from_name == from_name:
                yield (edge.to_name, edge.weight)
            elif edge.to_name == from_name:
                yield (edge.from_name, edge.weight)

    def contains(self, name):
        return name in self._nodes

    def nodes(self):
        return iter(self._nodes)

    def edges(self):
        return iter(self._edges)
```

we used yield here
basically what yield does is it returns one value and when you do next() it returns the next value

so in our neighbours case it will return one by one -> since this is a generator we could do this

for n in g.neighbors("A"):
    print(n)

without yield we will have to make a list, here we have o(1) memory and it only computes on demand = **lazy**

what is iter() = give me an iterator over this set
its same as 
`for x in self._nodes:

but we explicitely saying it 

### Adjacency Matrix



`

