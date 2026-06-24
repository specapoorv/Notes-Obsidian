obv the answer is bfs
but what if you want to know level of each node

```python
from collections import deque

def levelOrder(root):
    if not root:
        return []

    q = deque([root])
    res = []

    while q:
        level_size = len(q)
        level = []

        for _ in range(level_size):
            node = q.popleft()
            level.append(node.val)

            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)

        res.append(level)

    return res
```

# DFS + level tracking

```python
def dfs(node, level):
    if not node:
        return
    # do something with node and level
    dfs(node.left, level + 1)
    dfs(node.right, level + 1)
```

