# LeetCode Hot 100 题解（Python · 图解版）

按分类整理 LeetCode 高频 100 题。每道题包含：**题目描述** → **思路图解** → **Python 代码** → **复杂度分析** → **易错点 / 相似题**。

> 当前为样板阶段，已完成 5 道经典题覆盖 5 大类别。确认风格后再按分类批量补全。

## 目录结构

```
hot100/
├── 01-array-hash/       数组 / 哈希
├── 02-linked-list/      链表
├── 03-tree/             二叉树
├── 04-string-dp/        字符串 / 动态规划
└── 05-graph-search/     图 / 搜索（DFS / BFS）
```

## 已完成题目

| # | 题号 | 题目 | 分类 | 难度 | 核心思路 |
|---|------|------|------|------|---------|
| 1 | 1   | [两数之和](./hot100/01-array-hash/001-two-sum.md) | 数组 / 哈希 | 简单 | 哈希表一次遍历 |
| 2 | 206 | [反转链表](./hot100/02-linked-list/206-reverse-linked-list.md) | 链表 | 简单 | 三指针迭代 |
| 3 | 102 | [二叉树层序遍历](./hot100/03-tree/102-binary-tree-level-order.md) | 二叉树 | 中等 | BFS + 队列 |
| 4 | 5   | [最长回文子串](./hot100/04-string-dp/005-longest-palindrome.md) | 字符串 | 中等 | 中心扩展 |
| 5 | 200 | [岛屿数量](./hot100/05-graph-search/200-number-of-islands.md) | 图 / DFS | 中等 | DFS 染色 |

## 阅读建议

- 每道题先看 **题目 + 示例**，自己思考 5 分钟再看图解。
- 图解部分使用 **Mermaid**（GitHub 原生渲染）+ **ASCII 示意图**，看不到图的话切换到 GitHub 网页端查看。
- 代码全部用 Python 3.9+，类型注解使用 `list[int]` / `Optional[ListNode]` 等现代写法。

## 待补充分类

- [ ] 双指针 / 滑动窗口
- [ ] 栈 / 队列 / 单调栈
- [ ] 堆 / 优先队列
- [ ] 回溯
- [ ] 贪心
- [ ] 二分查找
- [ ] 位运算
- [ ] 设计类（LRU、Trie 等）
