# 5. 最长回文子串（Longest Palindromic Substring）

**难度**：中等 · **标签**：字符串、动态规划、双指针 · **LeetCode**：[题号 5](https://leetcode.cn/problems/longest-palindromic-substring/)

## 题目描述

给你一个字符串 `s`，找到 `s` 中**最长的回文子串**。

> 回文：正读和反读都一样，比如 `"aba"`、`"abba"`。

### 示例

```
输入：s = "babad"
输出："bab"   或   "aba"   （都对）

输入：s = "cbbd"
输出："bb"
```

## 思路图解

### 为什么不能贪心？

直觉上想"从最长子串往下试"，但这没有可剪枝的结构。回文有两个核心特性可以利用：

1. **对称性**：回文以某个"中心"为轴对称。
2. **最优子结构**：`s[i..j]` 是回文 ⟺ `s[i]==s[j]` 且 `s[i+1..j-1]` 是回文。

由此衍生两种主流解法：**中心扩展法**（直观、O(1) 空间）和 **DP 法**（系统、易扩展）。本文用中心扩展法（更省内存）。

### 中心扩展：枚举每个"中心"

回文中心有两种：

- **单字符中心**（奇数长度回文）：以 `s[i]` 为中心，向两侧扩展
- **双字符中心**（偶数长度回文）：以 `s[i], s[i+1]` 之间为中心

长度为 n 的字符串共有 `n + (n-1) = 2n-1` 个可能的中心。对每个中心向两边扩展，取最长。

### 扩展过程示意（s = "babad"，i = 2，奇数中心）

```
索引:    0   1   2   3   4
字符:    b   a   b   a   d
                 ↑
              中心 i=2

step1  left=2, right=2     s[2]=='b'           ✓ → 扩展
                           当前回文: "b" (len=1)

step2  left=1, right=3     s[1]=='a', s[3]=='a' ✓ → 扩展
                           当前回文: "aba" (len=3)

step3  left=0, right=4     s[0]=='b', s[4]=='d' ✗ → 停止

返回长度 right - left - 1 = 4 - 0 - 1 = 3
```

> 注：扩展失败时 `left` 和 `right` 已经各多走了一步，所以真实长度是 `right - left - 1` 而不是 `right - left + 1`。

### 偶数中心示意（s = "cbbd"，i = 1）

```
索引:    0   1   2   3
字符:    c   b   b   d
             ↑   ↑
           中心 (i=1, i+1=2)

step1  left=1, right=2     s[1]=='b', s[2]=='b' ✓ → 扩展
step2  left=0, right=3     s[0]=='c', s[3]=='d' ✗ → 停止

长度 = 3 - 0 - 1 = 2 → "bb"
```

### 主循环逻辑

```mermaid
flowchart TD
    A[i = 0 ... n-1] --> B[odd_len = expand i, i]
    A --> C[even_len = expand i, i+1]
    B --> D[max_len = max odd_len, even_len]
    C --> D
    D --> E{max_len > 已知最长?}
    E -- 是 --> F[更新 start, end]
    E -- 否 --> G[继续]
    F --> G
    G --> H{i 是最后一个?}
    H -- 否 --> A
    H -- 是 --> Z[返回 s start..end]
```

### 从长度回推 start / end

已知中心 `i` 和最大长度 `L`：

- `start = i - (L - 1) // 2`
- `end   = i + L // 2`

这两条公式对奇偶都成立。例如 `"aba"`（i=1, L=3）→ start=0, end=2；`"bb"`（i=0, L=2，偶数中心从 i 算）→ start=0, end=1。

## Python 代码

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        if not s:
            return ""

        start, end = 0, 0
        for i in range(len(s)):
            len_odd = self._expand(s, i, i)        # 奇数中心
            len_even = self._expand(s, i, i + 1)   # 偶数中心
            max_len = max(len_odd, len_even)

            if max_len > end - start + 1:
                start = i - (max_len - 1) // 2
                end = i + max_len // 2

        return s[start : end + 1]

    def _expand(self, s: str, left: int, right: int) -> int:
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        # 跳出时 s[left] != s[right]，回文真实范围是 [left+1, right-1]
        return right - left - 1
```

## 复杂度分析

| 维度 | 复杂度 | 说明 |
|------|--------|------|
| 时间 | O(n²)  | 2n-1 个中心，每个最多扩展 n/2 步 |
| 空间 | O(1)   | 只用了几个指针变量 |

> 进阶：**Manacher 算法**可以做到 O(n)，但代码较复杂，面试很少要求。

## 易错点

1. **`s[i+1]` 不要越界**：当 `i = n-1` 时 `expand(s, n-1, n)` 调用，循环里的 `right < len(s)` 会立刻退出，返回 0，安全。
2. **更新条件用 `max_len > end - start + 1`**（当前最长长度），不是 `> end - start`。
3. **返回是 `s[start:end+1]`**，Python 切片右开。

## 相似题

- [647. 回文子串](https://leetcode.cn/problems/palindromic-substrings/)：计数所有回文子串（中心扩展同样适用）
- [516. 最长回文子序列](https://leetcode.cn/problems/longest-palindromic-subsequence/)：子序列版（要 DP）
- [9. 回文数](https://leetcode.cn/problems/palindrome-number/)：整数版
- [131. 分割回文串](https://leetcode.cn/problems/palindrome-partitioning/)：回文 + 回溯
