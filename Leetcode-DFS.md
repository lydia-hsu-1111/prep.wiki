1. Number of Islands
```python
class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        count = 0
        m = len(grid)
        n = len(grid[0])
        def dfs(x,y):
            directions = [(1,0),(-1,0),(0,1),(0,-1)]
            for dx, dy in directions:
                if (0<=x+dx<m) and (0<=y+dy<n) and (grid[x+dx][y+dy] == '1'):
                    grid[x+dx][y+dy] = '*'
                    dfs(x+dx,y+dy)

        for i in range(m):
            for j in range(n):
                if grid[i][j] == '1':
                    count += 1
                    grid[i][j] = '*'
                    dfs(i,j)
        return count
```
2. Word Search
```python
```