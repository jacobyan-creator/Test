# 102. 二叉树的层序遍历（Binary Tree Level Order Traversal）

**难度**：中等 · **标签**：二叉树、BFS、队列 · **LeetCode**：[题号 102](https://leetcode.cn/problems/binary-tree-level-order-traversal/)

## 题目描述

给你二叉树的根节点 `root`，返回其节点值的**层序遍历**结果（即逐层地，从左到右访问所有节点）。

### 示例

```
输入：     3
         /   \
        9    20
            /  \
           15   7

输出：[[3], [9, 20], [15, 7]]
```

## 思路图解

### 核心：BFS + 队列 + "本层人数计数"

朴素 BFS 把所有节点一锅端出来后，**不知道层的边界在哪**。解决办法：**进入每一轮循环前，先记录当前队列长度**，这个长度就是当前层的节点数，只 pop 这么多次。

### 队列状态变化

```
初始: queue = [3]                    result = []

──── 第 1 层 ────
size = 1
pop 3 → level=[3]，push 9, 20
queue = [9, 20]                       result = [[3]]

──── 第 2 层 ────
size = 2
pop 9 → level=[9]，无子节点
pop 20 → level=[9,20]，push 15, 7
queue = [15, 7]                       result = [[3], [9,20]]

──── 第 3 层 ────
size = 2
pop 15 → level=[15]，无子节点
pop 7 → level=[15,7]，无子节点
queue = []                            result = [[3], [9,20], [15,7]]

queue 空 → 退出循环
```

### 树形结构与遍历顺序

```mermaid
graph TD
    A((3)) --> B((9))
    A --> C((20))
    C --> D((15))
    C --> E((7))

    style A fill:#ffcccc
    style B fill:#ccffcc
    style C fill:#ccffcc
    style D fill:#ccccff
    style E fill:#ccccff
```

颜色代表层级：红=第1层，绿=第2层，蓝=第3层。

### 流程图

```mermaid
flowchart TD
    A[root 为空?] -- 是 --> Z[返回 空列表]
    A -- 否 --> B[queue = [root], result = []]
    B --> C{queue 为空?}
    C -- 是 --> Y[返回 result]
    C -- 否 --> D[size = len queue<br/>level = []]
    D --> E[循环 size 次]
    E --> F[node = queue.popleft]
    F --> G[level.append node.val]
    G --> H[若有左孩子, 入队]
    H --> I[若有右孩子, 入队]
    I --> J{已循环 size 次?}
    J -- 否 --> F
    J -- 是 --> K[result.append level]
    K --> C
```

## Python 代码

```python
from collections import deque
from typing import Optional


class TreeNode:
    def __init__(
        self,
        val: int = 0,
        left: Optional["TreeNode"] = None,
        right: Optional["TreeNode"] = None,
    ):
        self.val = val
        self.left = left
        self.right = right


class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> list[list[int]]:
        if root is None:
            return []

        result: list[list[int]] = []
        queue: deque[TreeNode] = deque([root])

        while queue:
            size = len(queue)
            level: list[int] = []
            for _ in range(size):
                node = queue.popleft()
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            result.append(level)

        return result
```

## 复杂度分析

| 维度 | 复杂度 | 说明 |
|------|--------|------|
| 时间 | O(n)   | 每个节点入队、出队各一次 |
| 空间 | O(w)   | w 为最大层宽度，最坏完全二叉树下 ≈ n/2 |

## 易错点

1. **必须在循环开始时就固定 `size`**，不能写成 `while len(queue) > 0` 一锅出，会丢失层信息。
2. **用 `collections.deque`**，不要用 `list.pop(0)`（O(n) 操作，整体退化到 O(n²)）。
3. `root is None` 要单独判断，否则 `deque([None])` 会让循环试图访问 `None.val` 崩溃。

## 相似题

- [107. 二叉树的层序遍历 II](https://leetcode.cn/problems/binary-tree-level-order-traversal-ii/)：自底向上（最后 `result[::-1]`）
- [199. 二叉树的右视图](https://leetcode.cn/problems/binary-tree-right-side-view/)：每层只取最后一个
- [103. 锯齿形层序遍历](https://leetcode.cn/problems/binary-tree-zigzag-level-order-traversal/)：奇数层反向
- [515. 在每个树行中找最大值](https://leetcode.cn/problems/find-largest-value-in-each-tree-row/)：每层取 max
