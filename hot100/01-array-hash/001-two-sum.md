# 1. 两数之和（Two Sum）

**难度**：简单 · **标签**：数组、哈希表 · **LeetCode**：[题号 1](https://leetcode.cn/problems/two-sum/)

## 题目描述

给定一个整数数组 `nums` 和一个目标值 `target`，请在数组中找出 **和为目标值** 的那两个整数，并返回它们的数组下标。

- 假设每种输入只对应**唯一答案**。
- 同一元素**不能使用两次**。
- 答案顺序不限。

### 示例

```
输入：nums = [2, 7, 11, 15], target = 9
输出：[0, 1]
解释：nums[0] + nums[1] == 9，返回 [0, 1]。
```

## 思路图解

### 暴力解（先想到，再优化）

两层循环枚举所有 `(i, j)` 组合，时间复杂度 O(n²)。

### 优化：哈希表一次遍历

核心思想：**边遍历边记录**。对当前元素 `x`，我们要找的是 `target - x`（称为 complement）。如果它已经出现在哈希表里，说明配对成功。

#### 数组遍历过程示意（target = 9）

```
索引:    0     1     2     3
值:    [ 2,    7,   11,   15 ]

i=0  x=2   complement=7   表里没有 7 → 把 (2→0) 存入表
            seen = {2:0}

i=1  x=7   complement=2   表里有 2 (索引 0) → 返回 [0, 1] ✓
```

#### 流程图

```mermaid
flowchart TD
    A[开始遍历 nums] --> B{读取 nums[i]}
    B --> C[complement = target - nums[i]]
    C --> D{complement 在 seen 中?}
    D -- 是 --> E[返回 [seen complement, i]]
    D -- 否 --> F[把 nums[i] → i 存入 seen]
    F --> G{i 是最后一个?}
    G -- 否 --> B
    G -- 是 --> H[返回空 / 抛异常]
```

**为什么"先查再存"是对的？**
若先存再查，遇到 `nums = [3, 3], target = 6` 时，第一次循环就会把 `3:0` 存入，然后 `complement=3` 在表里找到的还是自己，会错误返回 `[0, 0]`。**先查再存保证了不会用同一个元素两次**。

## Python 代码

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen: dict[int, int] = {}  # value -> index
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
        return []  # 题目保证有解，此处仅为类型完备
```

## 复杂度分析

| 维度 | 复杂度 | 说明 |
|------|--------|------|
| 时间 | O(n)   | 数组只遍历一次，哈希查询均摊 O(1) |
| 空间 | O(n)   | 最坏情况哈希表存全部元素 |

## 易错点

1. **返回值是下标，不是值本身**。
2. **不能用 `nums.index(complement)`** 代替哈希查找：一是 O(n) 拖慢复杂度，二是当 complement == num 时会找到自己。
3. **题目保证有解**，但工程代码里建议保留兜底 `return []` 或抛异常。

## 相似题

- [15. 三数之和](https://leetcode.cn/problems/3sum/)：排序 + 双指针
- [167. 两数之和 II（有序数组）](https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/)：双指针，O(1) 空间
- [653. 两数之和 IV（BST）](https://leetcode.cn/problems/two-sum-iv-input-is-a-bst/)：中序 + 双指针 / 哈希
