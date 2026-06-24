Suppose there are two treasures (`T`):

```
T . . .
. . . .
. . . T
```

You could:

- Run BFS from every empty cell to the nearest `T`  (slow)
- **Or start BFS from both treasures at the same time** 

so basically this was the single source code
https://neetcode.io/problems/islands-and-treasure/history?list=neetcode150&submissionIndex=1

```python
class Solution:
    def islandsAndTreasure(self, grid: List[List[int]]) -> None:
        rows = len(grid)
        cols = len(grid[0])

        for row in range(rows):
            for col in range(cols):
                if grid[row][col] != 0 and grid[row][col] != -1:
                    grid[row][col] = self.bfs(grid, row, col) 


    def bfs(self, grid, row, col):
        INF = 2147483647
        directions = [(-1,0), (0,1), (1,0), (0,-1)]
        rows = len(grid)
        cols = len(grid[0])
        queue = deque([(row,col,0)])
        visited = set([(row, col)])

        while queue:
            prow, pcol, dist = queue.popleft()
            if grid[prow][pcol] == 0:
                return dist
        
            for dir in directions:
                r, c = dir
                nr, nc = prow + r, pcol + c
                if nr >=0 and nr < rows and nc >=0 and nc < cols and grid[nr][nc] != -1:
                    if (nr, nc) not in visited:
                        visited.add((nr,nc))
                        queue.append((nr, nc, dist+1))

        return INF

```

we will do this now

```python
from collections import deque

class Solution:
    def islandsAndTreasure(self, grid: List[List[int]]) -> None:
        INF = 2147483647
        rows = len(grid)
        cols = len(grid[0])

        queue = deque()

        # Put all treasure cells into the queue
        for row in range(rows):
            for col in range(cols):
                if grid[row][col] == 0:
                    queue.append((row, col))

        directions = [(-1, 0), (0, 1), (1, 0), (0, -1)]

        while queue:
            row, col = queue.popleft()

            for dr, dc in directions:
                nr, nc = row + dr, col + dc

                if (
                    0 <= nr < rows
                    and 0 <= nc < cols
                    and grid[nr][nc] == INF
                ):
                    # First time reaching this land cell:
                    # its shortest distance is current + 1
                    grid[nr][nc] = grid[row][col] + 1
                    queue.append((nr, nc))
```