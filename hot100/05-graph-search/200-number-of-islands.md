# 200. 岛屿数量（Number of Islands）

**难度**：中等 · **标签**：图、DFS、BFS、并查集 · **LeetCode**：[题号 200](https://leetcode.cn/problems/number-of-islands/)

## 题目描述

给你一个由 `'1'`（陆地）和 `'0'`（水）组成的二维网格 `grid`，请你计算网格中**岛屿**的数量。

> 岛屿：由相邻（**水平 / 垂直**，不算对角线）的陆地连接而成。网格四周可视为被水包围。

### 示例

```
输入：
grid = [
  ['1', '1', '0', '0', '0'],
  ['1', '1', '0', '0', '0'],
  ['0', '0', '1', '0', '0'],
  ['0', '0', '0', '1', '1'],
]
输出：3
```

可视化（X = 陆地，. = 水）：

```
X X . . .   ← 岛屿 A
X X . . .
. . X . .   ← 岛屿 B
. . . X X   ← 岛屿 C
```

## 思路图解

### 核心：DFS 染色 + 计数

遍历每个格子，碰到一个 `'1'`：

1. **岛屿数 +1**
2. 从这里出发做 DFS，把整片连通的 `'1'` 全部**改成 `'0'`**（相当于"沉岛 / 染色"），避免下次再数到同一片。

> 这样保证每片陆地只被计数一次。

### 沉岛过程示意

```
初始 grid（X=1, .=0）       count = 0
X X . . .
X X . . .
. . X . .
. . . X X

(0,0) 是 X → count=1，DFS 从 (0,0) 把 A 整片染成 .
. . . . .
. . . . .
. . X . .
. . . X X
                            count = 1

(2,2) 是 X → count=2，DFS 染掉 B
. . . . .
. . . . .
. . . . .
. . . X X
                            count = 2

(3,3) 是 X → count=3，DFS 染掉 C
. . . . .
. . . . .
. . . . .
. . . . .
                            count = 3 ✓
```

### DFS 递归结构

从 `(r, c)` 出发，向**上下左右**四个方向递归。终止条件有两类：

- **出界**：`r < 0 or r >= rows or c < 0 or c >= cols`
- **不是陆地**：`grid[r][c] != '1'`（包括水 `'0'` 和已经访问过的格子）

```mermaid
flowchart TD
    A[dfs r, c] --> B{出界 or grid r,c != '1'?}
    B -- 是 --> Z[返回]
    B -- 否 --> C[grid r,c = '0' 染色]
    C --> D[dfs r+1, c]
    D --> E[dfs r-1, c]
    E --> F[dfs r, c+1]
    F --> G[dfs r, c-1]
```

### 为什么直接修改 grid 而不用 visited 集合？

两种都对。**改 grid**省一个 O(m*n) 的额外空间，代价是**破坏了输入**。面试时如果面试官要求保留输入，再换成 visited 集合即可。

## Python 代码

```python
class Solution:
    def numIslands(self, grid: list[list[str]]) -> int:
        if not grid or not grid[0]:
            return 0

        rows, cols = len(grid), len(grid[0])
        count = 0

        def dfs(r: int, c: int) -> None:
            if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != "1":
                return
            grid[r][c] = "0"          # 染色：标记已访问
            dfs(r + 1, c)
            dfs(r - 1, c)
            dfs(r, c + 1)
            dfs(r, c - 1)

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1":
                    count += 1
                    dfs(r, c)

        return count
```

### BFS 版本（避免递归栈过深）

当 grid 很大（例如 1000×1000 且全是 `'1'`），DFS 递归栈可能爆。改用 BFS + 队列更稳：

```python
from collections import deque


class SolutionBFS:
    def numIslands(self, grid: list[list[str]]) -> int:
        if not grid or not grid[0]:
            return 0

        rows, cols = len(grid), len(grid[0])
        count = 0
        directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] != "1":
                    continue
                count += 1
                queue = deque([(r, c)])
                grid[r][c] = "0"
                while queue:
                    cr, cc = queue.popleft()
                    for dr, dc in directions:
                        nr, nc = cr + dr, cc + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                            grid[nr][nc] = "0"
                            queue.append((nr, nc))
        return count
```

## 复杂度分析

| 维度 | 复杂度 | 说明 |
|------|--------|------|
| 时间 | O(m·n) | 每个格子最多被访问一次 |
| 空间 | O(m·n) | 最坏情况整片陆地连通，DFS 栈 / BFS 队列存全部点 |

## 易错点

1. **入队时立刻标记 `'0'`**（BFS 版本），不要等出队再标记，否则同一个点可能被多次入队。
2. **方向数组只有 4 个**（上下左右），不是 8 个（题目说不算对角线）。
3. **grid 元素是字符 `'1' / '0'`**，不是整数 `1 / 0`。
4. 递归终止条件别忘了"已访问"，否则会无限来回。

## 相似题

- [695. 岛屿的最大面积](https://leetcode.cn/problems/max-area-of-island/)：DFS 返回连通块大小，取 max
- [463. 岛屿的周长](https://leetcode.cn/problems/island-perimeter/)：统计陆地与水 / 边界的邻接数
- [827. 最大人工岛](https://leetcode.cn/problems/making-a-large-island/)：每个 0 尝试改 1
- [130. 被围绕的区域](https://leetcode.cn/problems/surrounded-regions/)：从边界反向 DFS
- [547. 省份数量](https://leetcode.cn/problems/number-of-provinces/)：并查集 / DFS 经典
