## Fenwick Tree

A Fenwick Tree, also called a Binary Indexed Tree (BIT), is a data structure used to efficiently calculate prefix sums, range sums and update individual elements in an array.

| Data structure   |   Update | Range sum | Space |
| ---------------- | -------: | --------: | ----: |
| Normal Array     |     O(1) |      O(n) |  O(n) |
| Prefix Sum Array |     O(n) |      O(1) |  O(n) |
| Fenwick Tree     | O(log n) |  O(log n) |  O(n) |
| Segment Tree     | O(log n) |  O(log n) |  O(n) |

Unlike a prefix sum array, a Fenwick Tree stores sums of specific blocks of elements.

[/Users/zalakpatel/Practice/Practice_Questions/DSA_Practice_Questions/17_Adv_DSA/img.png]

It extracts the rightmost set bit (LSB).

```text
arr = [2, 4, 3, 5, 7, 1, 6, 8]

There are just two formulas to remember:
- Update: i = i + (i & -i)
- Query: i = i - (i & -i)

i = 7
sum += BIT[7]    # 6
i = 7 - 1       # 6

sum += BIT[6]    # 8
i = 6 - 2       # 4

sum += BIT[4]    # 14
i = 4 - 4       # 0


Result = 6 + 8 + 14 = 28

Instead of visiting 7 elements, we visited only 3.
```

```python
arr = [2, 4, 3, 5, 7, 1, 6, 8]

tree = FenwickTree(len(arr))

# Build Fenwick Tree
for i in range(len(arr)):
    tree.update(i + 1, arr[i])

# Prefix sum from index 1 to 7
print(tree.prefixSum(7))    # 28

# Range sum from index 3 to 6
print(tree.rangeSum(3, 6))  # 16

# Increase the value at index 3 by 2
tree.update(3, 2)
```

| Operation           | Complexity |
| ------------------- | ---------: |
| Build using updates | O(n log n) |
| Optimized build     |       O(n) |
| Point update        |   O(log n) |
| Prefix sum          |   O(log n) |
| Range sum           |   O(log n) |
| Space               |       O(n) |

## 1. Range Sum Query – Mutable

[Leetcode](https://leetcode.com/problems/range-sum-query-mutable/description/?utm_source=chatgpt.com)

```text
["NumArray", "sumRange", "update", "sumRange"]
[[[1, 3, 5]], [0, 2], [1, 2], [0, 2]]
```

```python
class NumArray:

    def __init__(self, nums):
        self.nums = nums[:]
        self.n = len(nums)
        self.bit = [0] * (self.n + 1)

        # Build Fenwick Tree using 1-based indexing
        for i in range(self.n):
            self.add(i + 1, nums[i])

    def add(self, i, delta):

        # Update all blocks containing index i
        while i <= self.n:
            self.bit[i] += delta

            # Move to the next responsible block
            i = i + (i & -i)

    def update(self, index: int, val: int) -> None:

        # Calculate the difference between new and old value
        delta = val - self.nums[index]

        # Update original array
        self.nums[index] = val

        # Update Fenwick Tree
        self.add(index + 1, delta)

    def prefixSum(self, i):
        result = 0

        # Collect sums of all required blocks
        while i > 0:
            result += self.bit[i]

            # Move to the previous responsible block
            i = i - (i & -i)

        return result

    def sumRange(self, left: int, right: int) -> int:

        # Range sum = right prefix - preceding left prefix
        return self.prefixSum(right + 1) - self.prefixSum(left)
```

