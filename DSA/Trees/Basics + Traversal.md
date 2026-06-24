all the previous data structures we saw were Linear Data strcture (arrays, hashmaps, linked list, stacks queues etc) 

Tree doesnt have any closed loop, they are hierarchical and non linear 
##### anatomy
every tree has a singular root node at top from which branches of interconnected nodes extend = children 
subtree = each node has potential to become parent 
leaf = a node that doesnt have any child nodes
siblings = 2 nodes having same parent
internal node =  node that has atleast one child 
height of node = distance from current node to the farthest leaf node within its subtree 
depth of node = distance between root and node

### Binary Tree
Each Parent node can have maximum of 2 children
each node has this -> Data, Left Child Pointer, Right Child Pointer

##### Types
- Full Binary Tree : every node has 2 children or 0 children 
- Complete Binary Tree : last level filled from left to right
- Perfect Binary Tree : each interior node has exactly 2 child nodes and each leaf is at the same level 

### Traversal
#### Breadth First Search, BFS
![[Pasted image 20260401181059.png]]

#### Depth First Search, DFS
![[Pasted image 20260401181133.png]]
depth first Traversal = traversing from root to left subtree and then right subtree while doing some computation
https://medium.com/basecs/demystifying-depth-first-search-a7c14cccf056


##### In Order Traversal
visit the left subtree then the node then right subtree
![[Pasted image 20260331160611.png]]
we went like this
F->B->A (end) put A come back, put B, go Right
B->D->C = put C put D
D->E and so on 

##### Pre-Order Traversal
node -> left subtree -> right subtree

![[Pasted image 20260331160856.png]]
F (put)->B(left subtree)
B(put) -> A(left subtree) (put) -> D(right subtree) (put)
D -> C, E

so on

##### Post Order traversal
Left Subtree -> Right subtree -> Node
![[Pasted image 20260331161051.png]]



## Implementation

### Tree class
```python
class TreeNode:  
	def __init__(self, data):  
		self.data = data  
		self.left = None  
		self.right = None
```

### in-order traversal
(left subtree -> Node -> right subtree)

**Recusrive version**

```python
class Solution:
    def inorderTraversal(self, root):
        res = []
        
        def dfs(node):
            if not node:
                return
            dfs(node.left)      # Left
            res.append(node.val)  # Root
            dfs(node.right)     # Right
        
        dfs(root)
        return res
```


## Breadth First Search
we go level by level now

"maintaining a queue of nodes that need to be visited. It starts by adding the initial node to the queue and marking it as visited. Then, it dequeues the node from the front of the queue and visits all its neighboring nodes that haven’t been visited yet"

![[Pasted image 20260404163000.png]]
first we will add 1 into the queue and mark as visited
then we dequeue node 1, from front of queue and add its children which are 2 and 3 nodes

then we dequeue node 2, and add its children which are 4, 5
`queue = [3, 4, 5]`

now we dequeue 3, add its children 
`queue = [4, 5, 6, 7]` 

see we traversed level by level 

```python
from collections import deque

# Definition for a binary tree node.
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def bfs(root: TreeNode):
    if not root:
        return []
    
    queue = deque([root])
    result = []
    
    while queue:
        node = queue.popleft()  # dequeue
        result.append(node.val)
        
        if node.left:
            queue.append(node.left)  # enqueue left child
        if node.right:
            queue.append(node.right)  # enqueue right child
            
    return result

# Example usage:
#       1
#      / \
#     2   3
#    / \
#   4   5
root = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
print(bfs(root))  # Output: [1, 2, 3, 4, 5]

```

## Depth vs Height
Depth = how far a node is from root
height = how far a node is from the deepest leaf in its subtree

![[Pasted image 20260404164645.png]]

height of node is number of edges on the longest path from the given node to some leaf 

Diameter is the longest path between any 2 leaf nodes

height of left subtree = height of node.left
diameter through a node = height of left subtree + height of right subtree

so we can say diameter of the tree = max diameter over all nodes

#### depth
```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def maxDepth(self, root: Optional[TreeNode]) -> int:
        count = 0
        max = 0
        def traverse(node):
            nonlocal count
            nonlocal max

            if not node: 
                return None
            count += 1

            if count > max:
                max = count
            traverse(node.left)
            traverse(node.right)
            count -= 1

        traverse(root)
        return max

```


this gives max depth, very important only in this order the solution works

#### height 

```python
def height(node):
    if not node:
        return 0
    left_h = height(node.left)
    right_h = height(node.right)
    return 1 + max(left_h, right_h)
```

