# 206. 反转链表（Reverse Linked List）

**难度**：简单 · **标签**：链表、递归 · **LeetCode**：[题号 206](https://leetcode.cn/problems/reverse-linked-list/)

## 题目描述

给你单链表的头节点 `head`，请你反转链表，并返回反转后的链表头。

### 示例

```
输入：1 -> 2 -> 3 -> 4 -> 5 -> null
输出：5 -> 4 -> 3 -> 2 -> 1 -> null
```

## 思路图解

### 方法一：迭代（三指针）

维护三个指针：

- `prev`：已反转部分的头（初始为 `None`，因为反转后尾巴指向 null）
- `curr`：当前正在处理的节点
- `next_node`：暂存 `curr.next`，避免改向后链表断掉

每一步做四件事：**存 → 改 → 移 → 移**。

#### 单步分解（处理节点 2）

```
反转前：  prev=1   curr=2   后续: 3 -> 4 -> 5
         (1 已指向 null)

step1  next_node = curr.next         → 暂存节点 3
       prev: 1->null    curr: 2->3   next_node: 3

step2  curr.next = prev              → 把 2 指向 1
       prev: 1->null    curr: 2->1   next_node: 3

step3  prev = curr                   → prev 前进
       prev: 2->1->null              next_node: 3

step4  curr = next_node              → curr 前进
       prev: 2->1->null    curr: 3
```

#### 完整过程（5 个节点）

```
初始:   prev = null
        curr = 1 -> 2 -> 3 -> 4 -> 5 -> null

第1轮:  prev = 1 -> null
        curr =      2 -> 3 -> 4 -> 5 -> null

第2轮:  prev = 2 -> 1 -> null
        curr =           3 -> 4 -> 5 -> null

第3轮:  prev = 3 -> 2 -> 1 -> null
        curr =                4 -> 5 -> null

第4轮:  prev = 4 -> 3 -> 2 -> 1 -> null
        curr =                     5 -> null

第5轮:  prev = 5 -> 4 -> 3 -> 2 -> 1 -> null
        curr = null   ← 循环退出

返回 prev = 5 -> 4 -> 3 -> 2 -> 1 -> null ✓
```

#### 流程图

```mermaid
flowchart TD
    A[prev = None, curr = head] --> B{curr 是否为 None?}
    B -- 是 --> Z[返回 prev]
    B -- 否 --> C[next_node = curr.next]
    C --> D[curr.next = prev]
    D --> E[prev = curr]
    E --> F[curr = next_node]
    F --> B
```

### 方法二：递归

把"反转 head 开始的链表"拆成"先反转 head.next 开始的子链表，再让 head 接到末尾"。

```
reverseList(1 -> 2 -> 3 -> 4 -> 5)
  └─ reverseList(2 -> 3 -> 4 -> 5)  返回新头 5
       └─ ... 一路到底
       └─ 回溯时：让 2.next.next = 2，再 2.next = None
回溯到 1：让 1.next.next = 1，再 1.next = None
最终返回最深处返回的新头 5
```

关键两行：

```python
head.next.next = head   # 让下一个节点反指回来
head.next = None        # 切断原方向，避免成环
```

## Python 代码

```python
from typing import Optional


class ListNode:
    def __init__(self, val: int = 0, next: Optional["ListNode"] = None):
        self.val = val
        self.next = next


class Solution:
    # 方法一：迭代 O(1) 空间
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev, curr = None, head
        while curr:
            next_node = curr.next
            curr.next = prev
            prev = curr
            curr = next_node
        return prev

    # 方法二：递归 O(n) 栈空间
    def reverseList_recursive(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if head is None or head.next is None:
            return head
        new_head = self.reverseList_recursive(head.next)
        head.next.next = head
        head.next = None
        return new_head
```

## 复杂度分析

| 方法 | 时间 | 空间 |
|------|------|------|
| 迭代 | O(n) | O(1) |
| 递归 | O(n) | O(n)（栈深） |

## 易错点

1. **忘记暂存 `next_node`** 就直接 `curr.next = prev`，会丢失后续链表。
2. **递归版本忘记 `head.next = None`**，反转后链表会形成环。
3. 返回值是 `prev` 而不是 `curr`（循环结束时 `curr` 已经是 `None`）。

## 相似题

- [92. 反转链表 II](https://leetcode.cn/problems/reverse-linked-list-ii/)：反转 [left, right] 区间
- [25. K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/)：分组反转
- [234. 回文链表](https://leetcode.cn/problems/palindrome-linked-list/)：反转后半段对比
