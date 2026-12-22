# Dynamic Programming

**RULES**

- Recursion starts from - return solve(0, 0) -> memo
- DP Table -> for loop starts from (n-1, m-1) and then return dp[0][0]
- Space optimized -> two previous states, 1D DP array - for loop starts from (n-1), grid - for loop (n-1, m-1), and then return dp[0]

In some cases the Recursion starts from - return solve(n-1), grids - solve(rows-1, cols-1)

Notes:

1. Express the problem in index-> 1D array - solve(i), grid - solve(r, c), sometimes - solve(r,c1,c2)
2. Do all stuffs on that index
3. Take the minimum/max/add/subtract on of all stuffs

## 1D DP — Non-adjacent Choices (Take OR Skip)

### 1. Climbing Stairs — 70

[LeetCode/GFG Link](https://leetcode.com/problems/climbing-stairs/)

You are climbing a staircase with n steps. Each time, you can climb 1 or 2 steps. Return the number of distinct ways to reach the top.

**Input/Output**

```text
Input: n = 5
Output: 8
```

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        memo = {}

        def solve(i):
            if i == n:
                return 1    #i == n → 1 because landing exactly on the (end of an array) completes one way.
            if i > n:
                return 0

            if i in memo:
                return memo[i]

            memo[i] = solve(i + 1) + solve(i + 2)
            return memo[i]

        return solve(0)
```

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        next = curr = 1

        for i in range(n-2, -1, -1):
            curr, next = curr, curr + next
        return next
```

- **Time:** O(n)
- **Space:** O(1)

### 2. Frog Jump

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/geek-jump/1)

A frog starts at index 0 and can jump one or two indices forward. A jump from i to j costs abs(heights[i] - heights[j]). Return the minimum total cost to reach the last index.

**Input/Output**

```text
Input: heights = [10,20,30,10,40,20,10]
Output: 40
One optimal path uses indices 0 → 1 → 3 → 5 → 6:
```

```python
class Solution:
    def minCost(self, heights: list[int]) -> int:
        n = len(heights)
        memo = {}

        def solve(i):
            if i >= n - 1:
                return 0

            if i in memo:
                return memo[i]

            jump_one = solve(i + 1) + abs(heights[i] - heights[i + 1])
            jump_two = float("inf")
            if i + 2 < n:  # Check whether the stone two positions ahead exists.
                jump_two = solve(i + 2) + abs(heights[i] - heights[i + 2])

            memo[i] = min(jump_one, jump_two)
            return memo[i]

        return solve(0)
```

**Time:** `O(n)`  
**Space:** `O(n)`, including the recursion stack.

```python
class Solution:
    def minCost(self, heights: list[int]) -> int:
        n = len(heights)
        dp = [None] * n
        dp[n-1] = 0

        for i in range(n - 2, -1, -1):
            jump_one =  dp[i + 1] + abs(heights[i] - heights[i + 1])
            jump_two = float("inf")

            if i + 2 < n:
                jump_two =  dp[i + 2] + abs(heights[i] - heights[i + 2])

            dp[i] = min(jump_one, jump_two)

        return dp[0]
```

**Time:** `O(n)`  
**Space:** `O(n)`

```python
class Solution:
    def minCost(self, height: list[int]) -> int:
        n = len(heights)
        next_one = 0   # Cost from the last stone
        next_two = None

        for i in range(n-1, -1, -1):
            current = next_one + abs(heights[i] - heights[i + 1])

            if i+2 < n:
            jump_two = abs(heights[i] - heights[i + 2]) + next_two
            current = min(current, jump_two)

        next_two = next_one
        next_one = current

    return next_one
```

**Time:** `O(n)`  
**Space:** `O(1)`

### ★ 3. Frog Jump with K Distance

A frog starts at index `0` and can jump **1 to `k` indices forward**, where `k >= 1`. A jump from index `i` to index `j` costs `abs(heights[i] - heights[j])`.

Return the **minimum energy** needed to reach the last index.

**Input/Output**

```plaintext
Input: heights = [10, 30, 40, 50, 20, 60, 30], k = 3
Output: 40

One optimal path: 0 → 1 → 4 → 6
Jump distances:   1, 3, 2
Energy: |10 - 30| + |30 - 20| + |20 - 30| = 40
```

```python
class Solution:
    def minCost(self, heights, k):
        n = len(heights)
        memo = {}

        def solve(i):
            if i >= n:
                return 0
            if i in memo:
                return memo[i]

            best = float("inf")
            for j in range(i+1, min(n, i+k+1)):   # This loop tries every valid landing index j from your current stone i. You can jump 1 through k positions forward. i + k + 1 lets Python include i + k.
                cost = solve(j) + abs(heights[i] - heights[i - jump])
                best = min(best, cost)

            memo[i] = best
            return memo[i]

        return solve(0)
```

**Time:** `O(n × k)`  
**Space:** `O(n)`, including the recursion stack.

```python
class Solution:
    def minimizeCost(self, k: int, heights: list[int]) -> int:
        n = len(heights)
        dp = [None] *  n
        dp[n-1] = 0

        for i in range(n - 2, -1, -1):
            if i == n - 1:
                dp[i] = 0
                continue

            best = float("inf")
            for j in range(i + 1, min(n, i + k + 1)):
                jump_cost = abs(heights[i] - heights[j])
                best = min(best, jump_cost + dp[j])

            dp[i] = best

        return dp[0]
```

**Time:** `O(n × k)`  
**Space:** `O(n)`

```python
class Solution:
    def minimizeCost(self, k: int, heights: list[int]) -> int:
        n = len(heights)
        size = min(k, n)
        dp = [None] *  size

        for i in range(n - 1, -1, -1):
            if i == n - 1:
                dp[i % size] = 0
                continue

            best = float("inf")
            for j in range(i + 1, min(n, i + k + 1)):
                jump_cost = abs(heights[i] - heights[j])
                best = min(best, jump_cost + dp[j % size])

            dp[i % size] = best

        return dp[0]
```

**Time:** `O(n × k)`  
**Space:** `O(min(n, k))`

### 4. House Robber (Max sum of nonadj elements)

[LeetCode/GFG Link](https://leetcode.com/problems/house-robber/)

Given nonnegative values in a linear array, return the maximum sum obtainable without choosing adjacent elements.

**Input/Output**

```text
Input: nums = [2,1,4,9,3,6,5]
Output: 17
```

```python
class Solution:
    def findMaxSum(self, arr):
        n = len(arr)
        memo = {}

        def solve(i):
            if i >= n:
                return 0

            if i in memo:
                return memo[i]

            pick = solve(i+2) + arr[i]
            skip = solve(i+1)

            memo[i] = max(pick, skip)
            return memo[i]

        return solve(0)
```

```python
class Solution:
    def findMaxSum(self, nums):
        n = len(nums)
        dp = [None] *  n
        dp[0] = nums[0]

        for i in range(n-1, -1, -1):
            take = dp[i+2] + nums[i]
            skip = dp[i+1]
            dp[i] = max(pick, skip)

        return dp[0]
```

```python
class Solution:
    def findMaxSum(self, nums: list[int]) -> int:
        next_one = 0
        next_two = 0

        for i in range(len(nums) - 1, -1, -1):
            take = next_two + nums[i]
            skip = next_one
            current = max(take, skip)
            next_two = next_one
            next_one = current

        return next_one
```

- **Time:**
- **Space:**

### ★ 5. House Robber II — 213

[LeetCode/GFG Link](https://leetcode.com/problems/house-robber-ii/description/)

Houses are arranged in a **circle**, so the first and last houses are adjacent. Return the **maximum money** you can rob without robbing adjacent houses.

**Input/Output**

```plaintext
Input: nums = [2, 3, 2, 5, 1, 7, 4]
Output: 15

Rob indices: 1, 3, 5
Money: 3 + 5 + 7 = 15
```

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        n = len(nums)

        def rob_range(start, end):
            memo = {}

            def solve(i):
                if i > end:
                    return 0

                if i in memo:
                    return memo[i]
                take = solve(i+2) + nums[i]
                skip = solve(i+1)
                memo[i] = max(take, skip)
                return memo[i]

            return solve(start)

        return max(rob_range(0, n-2), rob_range(1, n-1))
```

**Time:** `O(n)`  
**Space:** `O(n)`, including the recursion stack.

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        n = len(nums)
        if n == 1:
            return nums[0]

        def rob_range(start, end):
            dp = [None] *  (n+2)
            for i in range(end, start - 1, -1):
                take = dp[i+2] + nums[i]
                skip = dp[i+1]
                dp[i] = max(take, skip)

            return dp[start]     # Return dp[start]. In rob_range(1, n - 1), the loop fills down to index 1, so dp[0] is still 0.

        return max(rob_range(0, n - 2), rob_range(1, n - 1))
```

**Time:** `O(n)`  
**Space:** `O(n)`

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        n = len(nums)
        if n == 1:
            return nums[0]

        def rob_range(start, end):
            next_one = 0
            next_two = 0

            for i in range(end, start - 1, -1):
                take = next_two + nums[i]     # If you take house i, you skip its neighbor and add next_two.
                skip = next_one     # If you skip house i, you use next_one.
                current = max(take, skip)
                next_two = next_one   # The old dp[i + 1] is now two positions ahead
                next_one = current    # The just-computed dp[i] is now one position ahead
            return next_one

        return max(rob_range(0, n - 2), rob_range(1, n - 1))
```

**Time:** `O(n)`  
**Space:** `O(1)`

## 2D DP

### ★ 6. Geek's Training

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/geeks-training/1)

Each day, choose one of three activities to earn points. You can’t choose the same activity on consecutive days. Return the maximum total points.

**Input/Output**

```text
Input: points = [
    [10,40,70],
    [20,50,80],
    [30,60,90],
    [40,70,100]
]
Output: 280
```

```python
class Solution:
    def maximumPoints(self, mat: list[list[int]]) -> int:
        rows = len(mat)
        cols = len(mat[0])
        memo = {}

        def solve(r, prev_c):
            if r == rows:
                return 0

            if (r, prev_c) in memo:
                return memo[(r, prev_c)]

            best = float("-inf")
            for c in range(cols):
                if c != prev_c: # to avoid selecting the same activity, for loop is on cols(looping through all cols)
                    total = mat[r][c] + solve(r + 1, c)
                    best = max(best, total)

            memo[(r, prev_c)] = best
            return best

        return solve(0, cols)
```

**Time:** `O(n)`  
**Space:** `O(n)`

```plainText
Input Matrix              DP Table (Selected)
        A   B    C               A    B    C
Day 0 [10, 40,  70]      Day 0 [ 10,  40,  70]
Day 1 [20, 50,  80]      Day 1 [ 90, 120, 120]
Day 2 [30, 60,  90]      Day 2 [150, 180, 210]
Day 3 [40, 70, 100]      Day 3 [250, 280, 280]

Core Trick: dp[day][activity] stores the maximum accumulated points if we select that activity on that day. Day 0 will remain the same in DP table.
```

```python
class Solution:
    def maximumPoints(self, mat: list[list[int]]) -> int:
        rows = len(mat)
        cols = len(mat[0])
        dp = [[None] *  (cols + 1) for _ in range(rows + 1)]

        for r in range(rows - 1, -1, -1):
            for prev_c in range(cols + 1):
                best = float("-inf")
                for c in range(cols):
                    if c != prev_c:
                        total = mat[r][c] + dp[r + 1][c]
                        best = max(best, total)

                dp[r][prev_c] = best

        return dp[0][cols]
```

**Time:** `O(n)`  
**Space:** `O(n)`

```plainText
              Day 0          Day 1           Day 2           Day 3
              A  B  C        A   B   C       A   B   C       A   B   C
Input       [10,40,70]     [20, 50, 80]    [30, 60, 90]    [40, 70,100]

Iteration 1 [10,40,70] ──→ [90,120,120]
               prev            curr

Iteration 2                [90,120,120] ──→ [150,180,210]
                               prev             curr

Iteration 3                                 [150,180,210] ──→ [250,280,280]
                                                prev              curr
```

```python
class Solution:
    def maximumPoints(self, mat: list[list[int]]) -> int:
        rows = len(mat)
        cols = len(mat[0])
        next_row = [None] *  (cols + 1)

        for r in range(rows - 1, -1, -1):
            current = [None] *  (cols + 1)

            for prev_c in range(cols + 1):
                best = float("-inf")
                for c in range(cols):
                    if c != prev_c:
                        total = mat[r][c] + next_row[c]
                        best = max(best, total)

                current[prev_c] = best

            next_row = current

        return next_row[cols]
```

**Time:** `O(n)`
**Space:** `O(1)`

## Grid DP — Paths and Path Sums

1. Express everything in terms of (i, j) -> (row,col)
2. Do all stuffs/Explore all paths
3. Sum up all ways/ Max/Min + grid[r][c]

Grid DP either starts from -> Start - (0,0), End - (n-1,m-1)

### 7. Unique Paths — 62

[LeetCode/GFG Link](https://leetcode.com/problems/unique-paths/)

Count paths from the top-left to the bottom-right of an m × n grid when only right and down moves are allowed.

**Input/Output**

```text
Input: m = 4, n = 4
Output: 20
```

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        memo = {}

        def solve(r, c):
            if r >= m or c >= n:
                return 0

            if r == m - 1 and c == n - 1:
                return 1

            if (r, c) in memo:
                return memo[(r, c)]

            down = solve(r + 1, c)
            right = solve(r, c + 1)
            memo[(r, c)] = down + right
            return memo[(r, c)]

        return solve(0, 0)
```

Time: O(m × n)
Space: O(m × n) for memo, plus O(m + n) recursion.

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [[None] * n for _ in range(m)]
        dp[m-1][n-1] = 1

        for r in range(m - 2, -1, -1):
            for c in range(n - 2, -1, -1):
                down = dp[r + 1][c]
                right = dp[r][c + 1]
                dp[r][c] = down + right

        return dp[0][0]
```

**Time:** O(nxm)
**Space:** O(nxm)

```plainText
DP array 1 D: [1, 4, 10, 20]

dp[c] = dp[c] + dp[c-1] means current cell = prev ans(i.e. up) + left.
- dp[c] → Previous row, same column (above).
- dp[c-1] → Current row, previous column (left).
```

```python
class Solution:
    def uniquePaths(self, m: int, n: int) -> int:
        dp = [None] * n
        dp[n-1] = 1

        for r in range(m - 2, -1, -1):
            for c in range(n - 2, -1, -1):
                down = dp[c]
                right = dp[c + 1]
                dp[c] = down + right

        return dp[0]
```

**Time:** O(nxm)
**Space:** O(n)

### 8. Unique Paths II — 63

[LeetCode/GFG Link](https://leetcode.com/problems/unique-paths-ii/)

Count paths from the top-left to the bottom-right, moving only right or down. 1 is an obstacle and a 0 is an open cell.

**Input/Output**

```text
Input: obstacleGrid = [
    [0,0,0,0],
    [0,1,0,0],
    [0,0,0,0],
    [0,0,0,0]
]
Output: 8
```

```python
class Solution:
    def uniquePathsWithObstacles(self, obstacleGrid: list[list[int]]) -> int:
        rows = len(obstacleGrid)
        cols = len(obstacleGrid[0])
        memo = {}

        def solve(r, c):
            if r >= rows or c >= cols or obstacleGrid[r][c] == 1:
                return 0
            if r == rows - 1 and c == cols - 1:
                return 1

            if (r, c) in memo:
                return memo[(r, c)]

            down = solve(r + 1, c)
            right = solve(r, c + 1)
            memo[(r, c)] = down + right
            return memo[(r, c)]

        return solve(0, 0)
```

**Time:**
**Space:**

```python
class Solution:
    def uniquePathsWithObstacles(self, obstacleGrid: list[list[int]]) -> int:
        rows = len(obstacleGrid)
        cols = len(obstacleGrid[0])
        dp = [[None] *  cols for _ in range(rows)]

        for r in range(rows - 1, -1, -1):
            for c in range(cols - 1, -1, -1):
                if obstacleGrid[r][c] == 1:
                    continue

                if r == rows - 1 and c == cols - 1:
                    dp[r][c] = 1
                    continue

                down = dp[r + 1][c] if r + 1 < rows else 0  #r+1 bcoz of python range in for loop
                right = dp[r][c + 1] if c + 1 < cols else 0
                dp[r][c] = down + right

        return dp[0][0]
```

**Time:**
**Space:**

```python
class Solution:
    def uniquePathsWithObstacles(self, obstacleGrid: list[list[int]]) -> int:
        rows = len(obstacleGrid)
        cols = len(obstacleGrid[0])
        dp = [None] *  cols

        for r in range(rows - 1, -1, -1):
            for c in range(cols - 1, -1, -1):
                if obstacleGrid[r][c] == 1:
                    dp[c] = 0
                elif r == rows - 1 and c == cols - 1:
                    dp[c] = 1
                else:
                    right = dp[c + 1] if c + 1 < cols else 0
                    dp[c] = dp[c] + right

        return dp[0]
```

- **Time:**
- **Space:**

### 9. Minimum Path Sum in a Grid — 64

[LeetCode/GFG Link](https://leetcode.com/problems/minimum-path-sum/)

Return the minimum sum along a path from the top-left to the bottom-right. Move only right or down, including both endpoint values.

**Input/Output**

```text
Input: grid = [
    [1,1,1,1],
    [2,2,2,1],
    [3,3,3,1],
    [4,4,4,1]
]
Output: 7
```

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        rows = len(grid)
        cols = len(grid[0])
        memo = {}

        def solve(r, c):
            if r >= rows or c >= cols:
                return float("inf")

            if r == rows - 1 and c == cols - 1:
                return grid[r][c]

            if (r,c) in memo:
                return memo[(r,c)]

            down = solve(r+1,c)
            right = solve(r, c+1)
            memo[(r,c)] = min(down, right) + grid[r][c]
            return memo[(r,c)]

        return solve(0,0)
```

**Time:** O(nxm)
**Space:** O(nxm) of memo dictionary

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        rows = len(grid)
        cols = len(grid[0])
        dp = [[None] *  cols for _ in range(rows)]

        for r in range(rows - 1, -1, -1):
            for c in range(cols - 1, -1, -1):
                if r == rows - 1 and c == cols - 1:
                    dp[r][c] = grid[r][c]
                    continue

                right = dp[r][c + 1] if c + 1 < cols else float("inf")
                down = dp[r + 1][c] if r + 1 < rows else float("inf")
                dp[r][c] = grid[r][c] + min(right, down)

        return dp[0][0]
```

**Time:** O(nxm)
**Space:** O(nxm)

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        rows = len(grid)
        cols = len(grid[0])
        dp = [[None] *  cols for _ in range(rows)]

        for r in range(rows - 1, -1, -1):
            for c in range(cols - 1, -1, -1):
                if r == rows - 1 and c == cols - 1:
                    dp[r][c] = grid[r][c]
                    continue

                right = dp[r][c + 1] if c + 1 < cols else float("inf")
                down = dp[r + 1][c] if r + 1 < rows else float("inf")
                dp[r][c] = grid[r][c] + min(right, down)

        return dp[0][0]
```

- **Time:**
- **Space:**

### 10. Triangle — 120

[LeetCode/GFG Link](https://leetcode.com/problems/triangle/)

Return the minimum sum from the top to the bottom of the triangle. From position j in one row, move to j or j + 1 in the next row.
Given a triangle, find the minimum path sum from the top to the bottom.

From position (r, c), you can move to either:

- Directly below: (r + 1, c)
- Diagonally below: (r + 1, c + 1)

**Input/Output**

```text
Input: triangle = [
    [2],
    [3,4],
    [6,5,7],
    [4,1,8,3]
]
Negative values are allowed.

Output: 11

Core Trick: We start from (0, 0)
```

```python
class Solution:
    def minimumTotal(self, triangle):
        n = len(triangle)
        memo = [[None] * len(row) for row in triangle]

        def solve(r, c):
            if r == n - 1:
                return triangle[r][c]

            if memo[r][c] is not None:
                return memo[r][c]

            down = solve(r + 1, c)
            diagonal = solve(r + 1, c + 1)
            memo[r][c] = triangle[r][c] + min(down, diagonal)

            return memo[r][c]

        return solve(0, 0)
```

```python
# we start from the last row.
class Solution:
    def minimumTotal(self, triangle):
        n = len(triangle)
        memo = [[None] * (r+1) for r in range(n)]

        def solve(r, c):
            if c < 0 or c > r:
                return float('inf')

            if r == 0 and c == 0:
                return triangle[0][0]

            if memo[r][c] is not None:
                return memo[r][c]

            up = solve(r-1, c)
            diagonal = solve(r-1, c-1)

            memo[r][c] = triangle[r][c] + min(up, diagonal)
            return memo[r][c]

        return min(solve(n-1, c) for c in range(n))
```

**Time:**
**Space:**

```python
class Solution:
    def minimumTotal(self, triangle):
        n = len(triangle)
        dp = [[None] *  len(row) for row in triangle]
        dp[n - 1] = triangle[n - 1][:]

        for r in range(n - 2, -1, -1):
            for c in range(r + 1):
                down = dp[r + 1][c]
                diagonal = dp[r + 1][c + 1]
                dp[r][c] = triangle[r][c] + min(down, diagonal)

        return dp[0][0]
```

**Time:**
**Space:**

```python
class Solution:
    def minimumTotal(self, triangle):
        n = len(triangle)
        dp = triangle[n - 1][:]

        for r in range(n - 2, -1, -1):
            for c in range(r + 1):
                down = dp[c]
                diagonal = dp[c + 1]
                dp[c] = triangle[r][c] + min(down, diagonal)

        return dp[0]
```

- **Time:**
- **Space:**

### 11. Minimum or Maximum Falling Path Sum

[LeetCode/GFG Link](https://leetcode.com/problems/minimum-falling-path-sum/)

Start at any cell in the first row. Each move goes to the next row in the same column, one column left, or one column right. Find the minimum and maximum possible sums. The linked problem asks for the minimum; the maximum is the corresponding practice variant.

**Input/Output**

```text
Input: matrix = [[1, 2, 3, 4],
                 [5, 6, 7, 8],
                 [9, 10, 11, 12],
                 [13, 14, 15, 16]]

Minimum output: 28
Path: 1 → 5 → 9 → 13

Maximum output: 40
Path: 4 → 8 → 12 → 16
```

```python
class Solution:
    def minFallingPathSum(self, matrix: list[list[int]]) -> int:
        n = len(matrix)
        memo = [[None]*n for _ in range(n)]

        def solve(r, c):
            if c<0 or c >= n:
                return float("inf")
            if r == n-1:
                return matrix[r][c]

            if memo[r][c] is not None:
                return memo[r][c]

            down = solve(r+1, c)
            diag_l = solve(r+1, c+1)
            diag_r = solve(r+1, c-1)
            memo[r][c] = min(down, diag_l, diag_r) + matrix[r][c]
            return memo[r][c]

        return min(solve(0, c) for c in range(n)) # recursion starts for all elements in first row
```

**Time:** O(nxn)
**Space:** O(nxn)

```python
class Solution:
    def minFallingPathSum(self, matrix: list[list[int]]) -> int:
        n = len(matrix)
        dp = [[None]*n for i in range(n)]
        dp[n-1] = matrix[n-1][:] # copy the last row

        for r in range(n-2, -1, -1):
            for c in range(n):
                down = dp[r+1][c]
                diag_l = dp[r+1][c-1] if c > 0 else float("inf") #inf for min to ignore it
                diag_r = dp[r+1][c+1] if c + 1 < n else float("inf")

                dp[r][c] = min(down, diag_l, diag_r) + matrix[r][c]

        return min(dp[0])
```

**Time:** O(nxn)
**Space:** O(nxn)

```python
class Solution:
    def minFallingPathSum(self, matrix: list[list[int]]) -> int:
        n = len(matrix)
        dp = [[None]*n]
        dp = matrix[n-1][:] # 1D Array

        for r in range(n-2, -1, -1):
            curr = [None]*n  # curr array to avoid overwriting previous values.
            for c in range(n):
                down = dp[c]
                diag_l = dp[c-1] if c > 0 else float("inf")
                diag_r = dp[c+1] if c + 1 < n else float("inf")
                curr[c] = min(down, diag_l, diag_r) + matrix[r][c]

            dp = curr # now we overwrite
        return min(dp)
```

- **Time:** O(nxn)
- **Space:** O(n)

## Grid DP — Two Moving Agents

### ★ 12. Cherry Pickup II — 1463

[LeetCode/GFG Link](https://leetcode.com/problems/cherry-pickup-ii/)

Two robots collect cherries in a grid:

- Robot 1 starts at the top-left cell: (0, 0).
- Robot 2 starts at the top-right cell: (0, cols - 1).
- Both robots can move: down-left, down, or down-right.
- If both visit the same cell, its cherries are counted once.
  Return the maximum total cherries collected by both robots by the last row.

**Input/Output**

```text
Input: grid = [[3, 1, 1, 2],
               [2, 5, 1, 3],
               [1, 5, 5, 1],
               [2, 1, 1, 2]]

Output: 29
```

```python
class Solution:
    def cherryPickup(self, grid: list[list[int]]) -> int:
        rows = len(grid)
        cols = len(grid[0])
        memo = {}

        def solve(r, c1, c2):
            if c1 < 0 or c2 < 0 or c1 >= cols or c2 >= cols:
                return float("-inf")

            if (r, c1, c2) in memo:
                return memo[(r, c1, c2)]

            cherries = grid[r][c1]
            if c1!=c2:
                cherries += grid[r][c2]

            if r == rows-1:
                return cherries

            # recursion
            best = float("-inf")
            for robot1 in (-1, 0, 1):
                for robot2 in (-1,0, 1):
                    best = max(best, solve(r+1, c1+robot1, c2+robot2))
            memo[(r, c1, c2)] = cherries + best
            return memo[(r, c1, c2)]

        return solve(0, 0, cols-1)
```

**Time:** O(n x m2)
**Space:** O(n x m2)

```python
class Solution:
    def cherryPickup(self, grid):
        rows, cols = len(grid), len(grid[0])
        dp = [[[None] *  cols for _ in range(cols)] for _ in range(rows)]

        for c1 in range(cols):
            for c2 in range(cols):
                dp[-1][c1][c2] = grid[-1][c1]
                if c1 != c2:
                    dp[-1][c1][c2] += grid[-1][c2]

        for r in range(rows - 2, -1, -1):
            for c1 in range(cols):
                for c2 in range(cols):
                    cherries = grid[r][c1]
                    if c1 != c2:
                        cherries += grid[r][c2]

                    best = float("-inf")
                    for move1 in (-1, 0, 1):
                        for move2 in (-1, 0, 1):
                            nc1, nc2 = c1 + move1, c2 + move2
                            if 0 <= nc1 < cols and 0 <= nc2 < cols:
                                best = max(best, dp[r + 1][nc1][nc2])

                    dp[r][c1][c2] = cherries + best

        return dp[0][0][cols - 1]
```

**Time:**
**Space:**

```python
class Solution:
    def cherryPickup(self, grid):
        rows, cols = len(grid), len(grid[0])
        next_row = [[None] *  cols for _ in range(cols)]

        for r in range(rows - 1, -1, -1):
            current = [[None] *  cols for _ in range(cols)]

            for c1 in range(cols):
                for c2 in range(cols):
                    cherries = grid[r][c1]
                    if c1 != c2:
                        cherries += grid[r][c2]

                    best = 0
                    for n1 in range(max(0, c1 - 1), min(cols, c1 + 2)):
                        for n2 in range(max(0, c2 - 1), min(cols, c2 + 2)):
                            best = max(best, next_row[n1][n2])

                    current[c1][c2] = cherries + best

            next_row = current

        return next_row[0][cols - 1]
```

- **Time:**
- **Space:**

## Take-Skip Problems: Subset Sum, 0/1 Knapsack

**RULE:**

Take or Skip

1. Base Case Rule:-
   In Knapsack, reaching the end means there’s 0 extra value to gain.
   if i == n:
   return 0

In Count Subsets, reaching the end means you’ve finished building one candidate subset.
Return 1 if it hits the target, or 0 if it misses.  
if i == n:
return 1 if remaining == 0 else 0

2. If count all ways problem -> take + skip
   If anything else max, min then max(take, skip), min(take, skip), return take or skip

3. DP Table Rule:-
   dp = [[None] \* (target + 1) for \_ in range(n + 1)]

for i in range()
for remaining in range()

### 13. Subset Sum Equals Target

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)

Given nonnegative integers, determine whether some subset sums to target. Each index can be selected at most once.

**Input/Output**

```text
Input: nums = [1,2,3,4,5,6,7], target = 18
Output: true
```

```python
class Solution:
    def isSubsetSum(self, arr: list[int], sum: int) -> bool:
        memo = {}
        n = len(arr)

        def solve(i, remaining):
            if i == n:
                if remaining == 0:
                    return True
                else:
                    return False

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = False
            if arr[i] <= remaining:
                take = solve(i + 1, remaining - arr[i])
            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = take or skip
            return memo[(i, remaining)]

        return solve(0, sum)
```

Time and Space: O(nx(sum+1)), O(nx(sum+1))

```python
class Solution:
    def isSubsetSum(self, arr: list[int], sum: int) -> bool:
        n = len(arr)
        dp = [[None] * (sum + 1) for _ in range(n + 1)]

        dp[n][0] = True
        for remaining in range(1, sum + 1):
            dp[n][remaining] = False

        for i in range(n - 1, -1, -1):
            for remaining in range(sum + 1):
                take = False
                if arr[i] <= remaining:
                    take = dp[i + 1][remaining - arr[i]]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = take or skip

        return dp[0][sum]
```

Time and extra space O(n × (sum + 1)).

```python
class Solution:
    def isSubsetSum(self, arr: list[int], sum: int) -> bool:
        dp = [None] * (sum + 1)

        dp[0] = True
        for remaining in range(1, sum + 1):
            dp[remaining] = False

        for i in range(len(arr) - 1, -1, -1):
            for remaining in range(sum, arr[i] - 1, -1):
                take = dp[remaining - arr[i]]
                skip = dp[remaining]

                dp[remaining] = take or skip

        return dp[sum]
```

Time: O(n × (sum + 1)), Space: O(sum+1)

### 14. Partition Equal Subset Sum — 416

[LeetCode/GFG Link](https://leetcode.com/problems/partition-equal-subset-sum/)

Given an array of positive integers, return **True** if you can divide it into two subsets with equal sums. Every element must belong to one subset.

**Input/Output**

```text
Input: nums = [1, 5, 11, 5, 2, 4, 4]
Output: True
```

```python
class Solution:
    def canPartition(self, nums: list[int]) -> bool:
        memo = {}
        n = len(nums)

        total = sum(nums)
        target = total // 2
        if total % 2 != 0:    # Formula: If total is odd, return False
            return False

        def solve(i, remaining):
            if i == n:
                return remaining == 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = False   # take or skip
            if nums[i] <= remaining:
                take = solve(i + 1, remaining - nums[i])
            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = take or skip    # storing TRUE or FALSE
            return memo[(i, remaining)]

        return solve(0, target)
```

```python
class Solution:
    def canPartition(self, nums: list[int]) -> bool:
        n = len(nums)

        total = sum(nums)
        if total % 2 != 0:
            return False
        target = total // 2

        dp = [[None] * (target + 1) for _ in range(n + 1)]   # only need half DP

        dp[n][0] = True
        for remaining in range(1, target + 1):
            dp[n][remaining] = False

        for i in range(n - 1, -1, -1):
            for remaining in range(target + 1):
                take = False
                if nums[i] <= remaining:
                    take = dp[i + 1][remaining - nums[i]]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = take or skip

        return dp[0][target]
```

```python
class Solution:
    def canPartition(self, nums: list[int]) -> bool:
        n = len(nums)
        dp[0] = True

        total = sum(nums)
        target = total // 2
        if total % 2 != 0:
            return False

        dp = [None] * (target + 1)   # only need half DP

        for remaining in range(1, target + 1):
            dp[remaining] = False

        for i in range(n - 1, -1, -1):
            for remaining in range(target, nums[i] - 1, -1):
                take = dp[remaining - nums[i]]
                skip = dp[remaining]

                dp[remaining] = take or skip

        return dp[target]
```

Iterating totals backward ensures each element is used at most once.

Time: O(n × target)
Space: O(target)

Here, n = len(nums) and target = sum(nums) // 2.

### ★ 15. Partition a Set into Two Subsets with Minimum Absolute Sum Difference

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1)

Given an array of nonnegative integers, divide all elements into two subsets so that the absolute difference between their sums is minimum. The subsets can have different sizes.

**Input/Output**

```text
Input: nums = [1, 6, 11, 5, 3, 8, 7]
Output: 1

Subset 1: [11, 8, 1]  → sum = 20
Subset 2: [6, 5, 3, 7] → sum = 21

Difference: |20 - 21| = 1
```

Formula: target = sum//2.
If the smaller subset sums to s, the other sums to total - s, so the difference is total - 2 \* s. To minimize it, find the largest subset sum that fits within total // 2.

```python
class Solution:
    def minDifference(self, arr: list[int]) -> int:
        memo = {}
        n = len(arr)

        total = sum(arr)  #Formula
        target = sum(arr)//2

        def solve(i, remaining):
            if i == n:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = float("-inf")
            if arr[i] <= remaining:
                take = solve(i + 1, remaining - arr[i]) + arr[i]
            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = max(take, skip)
            return memo[(i, remaining)]

        smaller_sum = solve(0, target)    # Formula to solve this problem
        return total - 2 * smaller_sum

```

Time: O(n × (half + 1))
Space: O(n × (half + 1) + n)

```python
class Solution:
    def minDifference(self, arr: list[int]) -> int:
        n = len(arr)
        total = sum(arr)
        target = total // 2
        dp = [[None] * (target + 1) for _ in range(n + 1)]

        for remaining in range(target + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target + 1):
                take = float("-inf")
                if arr[i] <= remaining:
                    take = dp[i + 1][remaining - arr[i]] + arr[i]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = max(take, skip)

        smaller_sum = dp[0][target]
        return total - 2 * smaller_sum
```

Time: O(n × (half + 1))
Space: O(n × (half + 1))

```python
class Solution:
    def minDifference(self, arr: list[int]) -> int:
        n = len(arr)
        total = sum(arr)
        target = total // 2
        dp = [None] * (target + 1)

        for remaining in range(target + 1):
            dp[remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target, arr[i] - 1, -1):
                take = dp[remaining - arr[i]] + arr[i]
                skip = dp[remaining]

                dp[remaining] = max(take, skip)

        smaller_sum = dp[target]
        return total - 2 * smaller_sum
```

Time: O(n × (half + 1))
Space: O(half + 1)

### 16. Count Subsets with Sum K

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1)

Given an array of **nonnegative integers**, count the subsets whose sum equals `k`. Each element can be used **once**.

Elements at different indices count as separate choices, even if their values are equal. Include the empty subset when `k = 0`.

**Input/Output**

```plaintext
Input: nums = [1, 2, 2, 3, 4, 5, 6], k = 7
Output: 7
```

```python
class Solution:
    def perfectSum(self, arr: list[int], target: int) -> int:
        n = len(arr)
        memo = {}

        def solve(i, remaining):
            if i == n:
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = 0
            if arr[i] <= remaining:
                take = solve(i + 1, remaining - arr[i])

            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = take + skip
            return memo[(i, remaining)]

        return solve(0, target)
```

```python
class Solution:
    def perfectSum(self, arr: list[int], target: int) -> int:
        n = len(arr)
        dp = [[None] * (target + 1) for _ in range(n + 1)]
        dp[n][0] = 1

        for remaining in range(1, target + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target + 1):
                take = 0
                if arr[i] <= remaining:
                    take = dp[i + 1][remaining - arr[i]]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = take + skip

        return dp[0][target]
```

Time and extra space O(n × (target + 1)).

```python
class Solution:
    def perfectSum(self, arr: list[int], target: int) -> int:
        n = len(arr)
        dp = [None] * (target + 1)

        dp[0] = 1
        for remaining in range(1, target + 1):
            dp[remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target, arr[i] - 1, -1):
                take = dp[remaining - arr[i]]
                skip = dp[remaining]

                dp[remaining] = take + skip

        return dp[target]
```

### ★ 17. Count Partitions with Given Difference

Count all ways you can divide the array in two subsets such that sum(group1) - sum(group2) = d. Each element belongs to exactly one group. Array has non-negative integers.

[Leetcode/GFG](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1)

**Input/Output**

```plaintext
Input: nums = [1, 2, 2, 3, 4, 5, 6], d = 9
Output: 7

S1 = [1, 4, 5, 6] → sum = 16
S2 = [2, 2, 3]    → sum = 7

Difference = 16 - 7 = 9
```

**Core Trick**

1. The formula is target = (sum(arr) - d) // 2.
   If s1 + s2 = total and s1 - s2 = d, subtracting the second equation from the first gives 2 \* s2 = total - d. So we count subsets that sum to s2.

2. if difference < 0 or difference % 2 != 0: # For a valid partition, difference % 2 must equal 0

```python
class Solution:
    def countPartitions(self, arr: list[int], d: int) -> int:

        difference = sum(arr) - d
        if difference < 0 or difference % 2 != 0: # For a valid partition, difference % 2 must equal 0
            return 0
        target = difference // 2   # formula

        memo = {}

        def solve(i, remaining):
            if i == len(arr):
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = 0
            if arr[i] <= remaining:
                take = solve(i + 1, remaining - arr[i])
            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = take + skip
            return memo[(i, remaining)]

        return solve(0, target)
```

**Time:** O(n × (target + 1))  
**Space:** O(n × (target + 1) + n)

```python
class Solution:
    def countPartitions(self, arr: list[int], d: int) -> int:
        n = len(arr)

        difference = sum(arr) - d
        if difference < 0 or difference % 2 != 0:
            return 0
        target = difference // 2
        dp = [[None] * (target + 1) for _ in range(n + 1)]

        dp[n][0] = 1

        for remaining in range(1, target + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target + 1):
                take = 0
                if arr[i] <= remaining:
                    take = dp[i + 1][remaining - arr[i]]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = take + skip

        return dp[0][target]
```

**Time:** O(n × (target + 1))  
**Space:** O(n × (target + 1))

```python
class Solution:
    def countPartitions(self, arr: list[int], d: int) -> int:
        n = len(arr)

        difference = sum(arr) - d
        if difference < 0 or difference % 2 != 0:
            return 0
        target = difference // 2
        dp = [None] * (target + 1)

        dp[0] = 1
        for remaining in range(1, target + 1):
            dp[remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(target, arr[i] - 1, -1):
                take = dp[remaining - arr[i]]
                skip = dp[remaining]

                dp[remaining] = take + skip

        return dp[target]
```

**Time:** O(n × (target + 1))  
**Space:** O(target + 1)

### 18. 0/1 Knapsack

Given item weights, item values, and a bag capacity, return the **maximum total value** you can carry without exceeding the capacity.

Each item can be picked **once or skipped**. You cannot take part of an item.

[Leetcode/GFG](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1)

**Input/Output**

```text
Input:
weights = [1, 2, 4, 5, 3, 6, 7]
values  = [5, 4, 8, 6, 7, 12, 14]
capacity = 12

Output: 28

One Optimal solution:
Selected weights: [1, 2, 3, 6]  → total weight = 12
Selected values:  [5, 4, 7, 12] → total value = 28
```

```python
class Solution:
    def knapsack(self, W: int, val: list[int], wt: list[int]) -> int:
        n = len(val)
        memo = {}

        def solve(i, remaining):
            if i == n:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = float("-inf")
            if wt[i] <= remaining:
                take = solve(i+1, remaining - wt[i]) + val[i]
            skip = solve(i+1, remaining)

            best = max(take, skip)

            memo[(i, remaining)] = best
            return memo[(i, remaining)]

        return solve(0, W)
```

**Time:** O(n × (W + 1))  
**Space:** O(n × (W + 1)) for the memo + O(n) for recursion stack

```python
class Solution:
    def knapsack(self, W: int, val: list[int], wt: list[int]) -> int:
        n = len(val)
        dp = [[None] * (W + 1) for _ in range(n + 1)]     # DP table is diff: W is col, arr is row (W x n)
        dp[n] = [0] * (W + 1)

        for i in range(n - 1, -1, -1):
            for remaining in range(W + 1):
                take = float("-inf")
                if wt[i] <= remaining:
                    take = dp[i + 1][remaining - wt[i]] + val[i]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = max(take, skip)

        return dp[0][W]
```

**Time:** O(n × (W + 1))  
**Space:** O(n × (W + 1))

```python
class Solution:
    def knapsack(self, W: int, val: list[int], wt: list[int]) -> int:
        n = len(val)
        dp = [0] * (W + 1)  # same here, (W+1)

        for i in range(n - 1, -1, -1):
            for remaining in range(W, wt[i] - 1, -1):
                take = dp[remaining - wt[i]] + val[i]
                skip = dp[remaining]

                dp[remaining] = max(take, skip)

        return dp[W]
```

**Time:** O(n × (W + 1))  
**Space:** O(W + 1)

## Subsequence DP — Coin Change, Target Sum, and Unbounded Choices

**RULE**

1. take(i, remaining) for duplicated choices allowed
   skip(i+1, remaining)
2. if you are counting min/max (take, skip), then the base case will be +inf/-inf accordingly:
   if i==n:
   return float("inf")
   OR
   if i==n:
   return float("-inf")

### 19. Minimum Coins — 322

Given positive coin denominations and an `amount`, return the **minimum number of coins** needed to make that amount. You can use each denomination **unlimited times**. Return `-1` if the amount cannot be formed. An amount of `0` requires `0` coins.

**Input/Output**

```plaintext
Input: coins = [1, 2, 5, 7, 10, 12, 15], amount = 29
Output: 3
```

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        n = len(coins)
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return 0
            if i == n:
                return float("inf")    # if you reached n with r>0, that means this branch can't finish, also instead of 0 we use +inf bcoz min() is being used in bottom

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = float("inf")
            if coins[i] <= remaining:
                take = solve(i, remaining - coins[i]) + 1   # +1
            skip = solve(i + 1, remaining)
            memo[(i, remaining)] = min(take, skip)
            return memo[(i, remaining)]

        answer = solve(0, amount)
        return -1 if answer == float("inf") else answer
```

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        n = len(coins)
        dp = [[None] * (amount + 1) for _ in range(n + 1)]

        for i in range(n + 1):  #base case
            dp[i][0] = 0

        for remaining in range(1, amount + 1):  #base case
            dp[n][remaining] = float("inf")

        for i in range(n - 1, -1, -1):
            for remaining in range(1, amount + 1):

                take = float("inf")
                if coins[i] <= remaining:
                    take = dp[i][remaining - coins[i]] + 1
                skip = dp[i + 1][remaining]
                dp[i][remaining] = min(take, skip)

        answer = dp[0][amount]
        return -1 if answer == float("inf") else answer
```

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        dp = [None] * (amount + 1)

        dp[0] = 0
        for remaining in range(1, amount + 1):
            dp[remaining] = float("inf")

        for i in range(len(coins) - 1, -1, -1):
            for remaining in range(coins[i], amount + 1):
                take = dp[remaining - coins[i]] + 1
                skip = dp[remaining]
                dp[remaining] = min(take, skip)

        answer = dp[amount]
        return -1 if answer == float("inf") else answer
```

### ★ 20. Target Sum — 494

Given an array of **nonnegative integers**, place either `+` or `-` before **every element**. Return the number of expressions that evaluate to `target`. Elements at different indices count as separate choices, even if their values are equal. You cannot repeat any same index.

**Formula**
total = sum(nums)
difference = total - target
if abs(target) > total or difference % 2 != 0:
return 0
subset_sum = difference // 2

subset_sum = difference // 2 tells you how much the numbers you give a - sign must sum up to.

**Input/Output**

```plaintext
Input: nums = [1, 2, 2, 3, 4, 5, 6], target = 9
Output: 7
```

```python
class Solution:
    def findTargetSumWays(self, nums: list[int], target: int) -> int:
        n = len(nums)

        # Formula
        total = sum(nums)
        difference = total - target
        if abs(target) > total or difference % 2 != 0:
            return 0
        subset_sum = difference // 2

        memo = {}

        def solve(i, remaining):
            if i == n:
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = 0
            if nums[i] <= remaining:
                take = solve(i + 1, remaining - nums[i])
            skip = solve(i + 1, remaining)
            memo[(i, remaining)] = take + skip
            return memo[(i, remaining)]

        return solve(0, subset_sum)
```

Time and Space: O(n × (subset_sum + 1))

```python
class Solution:
    def findTargetSumWays(self, nums: list[int], target: int) -> int:
        n = len(nums)
        total = sum(nums)
        difference = total - target
        if abs(target) > total or difference % 2 != 0:
            return 0
        subset_sum = difference // 2

        dp = [[None] * (subset_sum + 1) for _ in range(n + 1)]
        dp[n][0] = 1

        for remaining in range(1, subset_sum + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(subset_sum + 1):

                take = 0
                if nums[i] <= remaining:
                    take = dp[i + 1][remaining - nums[i]]
                skip = dp[i + 1][remaining]
                dp[i][remaining] = take + skip

        return dp[0][subset_sum]
```

```python
class Solution:
    def findTargetSumWays(self, nums: list[int], target: int) -> int:
        total = sum(nums)
        difference = total - target
        if abs(target) > total or difference % 2 != 0:
            return 0
        subset_sum = difference // 2

        dp = [None] * (subset_sum + 1)
        dp[0] = 1

        for remaining in range(1, subset_sum + 1):
            dp[remaining] = 0

        for i in range(len(nums) - 1, -1, -1):
            for remaining in range(subset_sum, nums[i] - 1, -1):

                take = dp[remaining - nums[i]]
                skip = dp[remaining]
                dp[remaining] = take + skip

        return dp[subset_sum]
```

### 21. Coin Change II — 518

Given distinct positive coin denominations and an `amount`, return the **number of combinations** that make that amount.

Each denomination can be used **unlimited times**. `[2, 5]` and `[5, 2]` count as the same combination. There is one way to make amount `0`, using no coins.

[Leetcode](https://leetcode.com/problems/coin-change-ii/)
**Input/Output**

```plaintext
Input: coins = [1, 2, 3, 5, 7, 8, 10], amount = 12
Output: 41
```

```python
class Solution:
    def change(self, amount: int, coins: list[int]) -> int:
        n = len(coins)
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return 1

            if i == n:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = 0
            if coins[i] <= remaining:
                take = solve(i, remaining - coins[i])
            skip = solve(i + 1, remaining)
            memo[(i, remaining)] = take + skip
            return memo[(i, remaining)]

        return solve(0, amount)
```

```python
class Solution:
    def change(self, amount: int, coins: list[int]) -> int:
        n = len(coins)
        dp = [[None] * (amount + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = 1

        for remaining in range(1, amount + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(1, amount + 1):
                take = 0
                if coins[i] <= remaining:
                    take = dp[i][remaining - coins[i]]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = take + skip

        return dp[0][amount]
```

```python
class Solution:
    def change(self, amount: int, coins: list[int]) -> int:
        n = len(coins)
        dp = [None] * (amount + 1)

        dp[0] = 1
        for remaining in range(1, amount + 1):
            dp[remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(coins[i], amount + 1):
                take = dp[remaining - coins[i]]
                skip = dp[remaining]

                dp[remaining] = take + skip

        return dp[amount]
```

### 22. Knapsack With Duplicates/ Unbounded Knapsack

Given item weights, item values, and a bag capacity, return the **maximum total value** you can carry without exceeding the capacity. Each item has a positive weight, and each item type can be picked **unlimited times**.

[GFG](https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1)

**Input/Output**

```plaintext
Input:
weights = [2, 4, 6, 3, 5, 7, 8]
values  = [5, 11, 13, 8, 14, 20, 21]
capacity = 15

Output: 42
```

```python
class Solution:
    def knapSack(self, val: list[int], wt: list[int], capacity: int) -> int:
        n = len(val)
        memo = {}

        def solve(i, remaining):
            if i == n:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            take = float("-inf")
            if wt[i] <= remaining:
                take = solve(i, remaining - wt[i]) + val[i]
            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = max(take, skip)
            return memo[(i, remaining)]

        return solve(0, capacity)
```

```python
class Solution:
    def knapSack(self, val: list[int], wt: list[int], capacity: int) -> int:
        n = len(val)
        dp = [[None] * (capacity + 1) for _ in range(n + 1)]    # DP table - capacity will be col0

        for remaining in range(capacity + 1):
            dp[n][remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(capacity + 1):
                take = float("-inf")
                if wt[i] <= remaining:
                    take = dp[i][remaining - wt[i]] + val[i]

                skip = dp[i + 1][remaining]

                dp[i][remaining] = max(take, skip)

        return dp[0][capacity]
```

```python
class Solution:
    def knapSack(self, val: list[int], wt: list[int], capacity: int) -> int:
        n = len(val)
        dp = [None] * (capacity + 1)

        for remaining in range(capacity + 1):
            dp[remaining] = 0

        for i in range(n - 1, -1, -1):
            for remaining in range(wt[i], capacity + 1):
                take = dp[remaining - wt[i]] + val[i]
                skip = dp[remaining]

                dp[remaining] = max(take, skip)

        return dp[capacity]
```

### ★ 23. Rod Cutting Problem

Given a rod of length n inches and an array price[], where price[i] denotes the value of a piece of length i (1-based Index). Determine the maximum value obtainable by cutting up the rod and selling the pieces.

[GFG](https://www.geeksforgeeks.org/problems/rod-cutting0840/1)

**Input/Output**

```plaintext
Input: price = [2, 5, 7, 8, 10, 13, 17], n = 7
Output: 17
```

```text
Temp Note to understand both base cases.
- solve(0, 0) returns 0. You used up the rod, so there’s no extra money to earn. The earlier calls already add the prices of the pieces you cut.
- solve(5, 4) returns -inf. You still have 4 units of rod, but i == n means you’ve run out of piece lengths to try. This branch can’t finish the rod, so max() discards it.
```

```python
class Solution:
    def cutRod(self, price: list[int]) -> int:
        n = len(price)
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return 0

            if i == n:
                return float("-inf")

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            length = i + 1  # i + 1 gives you the piece length because i is a zero-based index.

            take = float("-inf")
            if length <= remaining:
                take = solve(i, remaining - length) + price[i]

            skip = solve(i + 1, remaining)

            memo[(i, remaining)] = max(take, skip)
            return memo[(i, remaining)]

        return solve(0, n)
```

**Time:** O(n²)
**Space:** O(n²)

```python
class Solution:
    def cutRod(self, price: list[int]) -> int:
        n = len(price)
        dp = [[None] * (n + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = 0

        for remaining in range(1, n + 1):
            dp[n][remaining] = float("-inf")

        for i in range(n - 1, -1, -1):
            length = i + 1

            for remaining in range(1, n + 1):
                take = float("-inf")
                if length <= remaining:
                    take = dp[i][remaining - length] + price[i]
                skip = dp[i + 1][remaining]

                dp[i][remaining] = max(take, skip)

        return dp[0][n]
```

```python
class Solution:
    def cutRod(self, price: list[int]) -> int:
        n = len(price)
        dp = [[None] * (n + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = 0

        for remaining in range(1, n + 1):
            dp[n][remaining] = float("-inf")

        for i in range(n - 1, -1, -1):
            length = i + 1

            for remaining in range(1, n + 1):
                take = float("-inf")
                if length <= remaining:
                    take = dp[i][remaining - length] + price[i]
                skip = dp[i + 1][remaining]

                dp[i][remaining] = max(take, skip)

        return dp[0][n]
```

**Time:** O(n²)  
**Space:** O(n)

## String DP — Common Subsequences and Substrings

### 24. Longest Common Subsequence — 1143

Given two strings, return the **length** of their longest common subsequence (LCS). A subsequence keeps the characters in their original order. You can skip characters between them.

[LC](https://leetcode.com/problems/longest-common-subsequence/description/?utm_source=chatgpt.com)

**Input/Output**

```plaintext
Input: text1 = "abcdefghij", text2 = "axbyczef"
Output: 5

Longest common subsequence: "abcef"
```

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        n = len(text1)
        m = len(text2)
        memo = {}

        def solve(i, j):
            if i == n or j == m:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if text1[i] == text2[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_text1 = solve(i + 1, j)
                skip_text2 = solve(i, j + 1)
                memo[(i, j)] = max(skip_text1, skip_text2)
            return memo[(i, j)]

        return solve(0, 0)
```

**Time:** O(m × n)  
**Space:** O(m × n + m + n)

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        n = len(text1)
        m = len(text2)
        dp = [[None] * (m + 1) for _ in range(n + 1)]    # dp table size (mxn)

        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
                if text1[i] == text2[j]:
                    dp[i][j] = dp[i + 1][j + 1] + 1
                else:
                    skip_text1 = dp[i + 1][j]
                    skip_text2 = dp[i][j + 1]
                    dp[i][j] = max(skip_text1, skip_text2)

        return dp[0][0]
```

**Time:** O(m × n)  
**Space:** O(m × n)

```python

```

**Time:** O(m × n)  
**Space:** O(n)

### ★ 25. Print Longest Common Subsequence

Given two strings, return **one longest common subsequence (LCS)**. The characters must appear in the same order in both strings and can have gaps between them.

**Input/Output**

```plaintext
Input: text1 = "abcdefghij", text2 = "axbyczef"
Output: "abcef"
Length: 5
```

```python
class Solution:
    def printLCS(self, s1: str, s2: str) -> str:
        n, m = len(s1), len(s2)
        memo = {}

        def solve(i, j):
            if i == n or j == m:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if s1[i] == s2[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_s1 = solve(i + 1, j)
                skip_s2 = solve(i, j + 1)
                memo[(i, j)] = max(skip_s1, skip_s2)
            return memo[(i, j)]

        result = []
        i, j = 0, 0
        while i < n and j < m:
            if s1[i] == s2[j]:
                result.append(s1[i])
                i += 1
                j += 1
            elif solve(i + 1, j) >= solve(i, j + 1):    # When the characters differ, this line compares which character is better to skip.
                i += 1
            else:
                j += 1

        return "".join(result)
```

```python
class Solution:
    def printLCS(self, s1: str, s2: str) -> str:
        n = len(s1)
        m = len(s2)
        dp = [[None]*(m+1) for _ in range(n+1)]

        for i in range(n+1):
            dp[i][m] = 0
        for i in range(m+1):
            dp[n][i] = 0

        for i in range(n-1, -1, -1):
            for j in range(m-1, -1, -1):
                if s1[i] == s2[j]:
                    dp[i][j] = dp[i+1][j+1] + 1
                else:
                    skip_text1 = dp[i + 1][j]
                    skip_text2 = dp[i][j + 1]
                    dp[i][j] = max(skip_text1, skip_text2)

        # Start at dp[0][0] and collect the matching characters.
        result = []
        i, j = 0, 0

        while i < n and j < m:
            if text1[i] == text2[j]:
                result.append(text1[i])
                i += 1
                j += 1
            elif dp[i + 1][j] >= dp[i][j + 1]:
                i += 1
            else:
                j += 1
        return "".join(result)

print(Solution().printLCS("abcde", "ace"))
```

```python

```

**Time:** O(m × n)
**Space:** O(m × n)

### 26. Longest Common Substring

Find the longest run of consecutive characters shared by two strings. For s1 = "abc" and s2 = "xbc", the answer is 2 because both contain "bc".

[GFG](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

```text
Input:
s1 = "abcdxyzp"
s2 = "zzbcdxqr"

Output: 4

The longest common substring is "bcdx". It appears consecutively in both strings.
```

```python
class Solution:
    def longestCommonSubstr(self, s1: str, s2: str) -> int:
        n, m = len(s1), len(s2)
        memo = {}

        def solve(i, j):
            if i == n or j == m:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if s1[i] == s2[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                memo[(i, j)] = 0       # you cannot do skipA,skipB because we want continous string
            return memo[(i, j)]

        best = 0
        for i in range(n):   # we run solve(i,j) on every pair
            for j in range(m):
                best = max(best, solve(i, j))

        return best
```

Time O(n × m) · Extra space O(n × m)

```python
class Solution:
    def longestCommonSubstr(self, A: str, B: str) -> int:
        n, m = len(A), len(B)
        dp = [[None] * (m + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        best = 0
        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
                if A[i] == B[j]:
                    dp[i][j] = dp[i + 1][j + 1] + 1
                else:
                    dp[i][j] = 0

                best = max(best, dp[i][j])
        return best
```

```python

```

## String DP — Palindromes and Insertions / Deletions

[Leetcode](https://leetcode.com/problems/longest-palindromic-subsequence/)

### 27. Longest Palindromic Subsequence — 516

```python
class Solution:
    def longestPalindromeSubseq(self, s: str) -> int:
        n = len(s)
        memo = {}

        def solve(i, j):
            if i == n or j == n:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if s[i] == reversed_s[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_A = solve(i + 1, j)
                skip_B = solve(i, j + 1)
                memo[(i, j)] = max(skip_A, skip_B)
            return memo[(i, j)]

        return solve(0,0)

```

```python
class Solution:
    def longestPalindromeSubseq(self, s: str) -> int:
        n, m = len(A), len(B)
        dp = [[None] * (m + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
                if A[i] == B[j]:
                    dp[i][j] = dp[i + 1][j + 1] + 1
                else:
                    skip_A = dp[i + 1][j]
                    skip_B = dp[i][j + 1]
                    dp[i][j] = max(skip_A, skip_B)

        return dp[0][0]
```

### 28. Minimum Insertions to Make a String Palindrome — 1312

[Leetcode/GFG](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/)

**Formula:**
For minimum insertions, you used len(s) - solve(0, 0) because that problem asks how many insertions are needed.
n = len(str)
lcs = solve(0,0)
insertions = n-lcs

```python
class Solution:
    def minInsertions(self, s: str) -> int:
        n = len(s)
        memo = {}

        def solve(i, j):
            if i == n or j == n:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if s[i] == reversed_s[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_A = solve(i + 1, j)
                skip_B = solve(i, j + 1)
                memo[(i, j)] = max(skip_A, skip_B)
            return memo[(i, j)]

        reversed_s = s[::-1]
        lcs_length = solve(0, 0)
        return n - lcs_length
```

```python
class Solution:
    def minOperations(self, A: str, B: str) -> int:
        n, m = len(A), len(B)
        dp = [[None] * (m + 1) for _ in range(n + 1)]

        # Base case: an empty string has an LCS length of 0 with any string.
        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
                if A[i] == B[j]:
                    dp[i][j] = dp[i + 1][j + 1] + 1
                else:
                    skip_A = dp[i + 1][j]
                    skip_B = dp[i][j + 1]
                    dp[i][j] = max(skip_A, skip_B)

        lcs_length = dp[0][0]
        insertions = n - lcs_length
        return insertions
```

### ★ 29. Minimum Insertions or Deletions to Convert String A to String B

[GFG](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1)

```python
class Solution:
    def minOperations(self, A: str, B: str) -> int:
        n, m = len(A), len(B)
        memo = {}

        def solve(i, j):
            if i == n or j == m:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if A[i] == B[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_A = solve(i + 1, j)
                skip_B = solve(i, j + 1)
                memo[(i, j)] = max(skip_A, skip_B)

            return memo[(i, j)]

        lcs_length = solve(0, 0)
        deletions = n - lcs_length
        insertions = m - lcs_length
        return deletions + insertions
```

```python
class Solution:
	def minOperations(self, s1, s2):
	    n, m = len(s1), len(s2)
	    dp = [[None]*(m+1) for _ in range(n+1)]

        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
        	    if s1[i] == s2[j]:
        	        dp[i][j] = dp[i+1][j+1] + 1
        	    else:
        	        skipA = dp[i+1][j]
        	        skipB = dp[i][j+1]
        	        dp[i][j] = max(skipA, skipB)

        lcs_length = dp[0][0]
        deletions = n - lcs_length
        insertions = m - lcs_length
        return deletions + insertions
```

### ★ 30. Print Shortest Common Supersequence — 1092

```text
Input: str1 = "abac", str2 = "cab"
Output: "cabac"
```

[Leetcode/gfg](https://leetcode.com/problems/shortest-common-supersequence/)

```python
class Solution:
    def printLCS(self, s1: str, s2: str) -> str:
        n, m = len(s1), len(s2)
        memo = {}

        def solve(i, j):
            if i == n or j == m:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if s1[i] == s2[j]:
                memo[(i, j)] = solve(i + 1, j + 1) + 1
            else:
                skip_s1 = solve(i + 1, j)
                skip_s2 = solve(i, j + 1)
                memo[(i, j)] = max(skip_s1, skip_s2)
            return memo[(i, j)]

        result = []
        i, j = 0, 0
        while i < n and j < m:
            if s1[i] == s2[j]:
                result.append(s1[i])
                i += 1
                j += 1
            elif solve(i + 1, j) >= solve(i, j + 1):    # When the characters differ, this line compares which character is better to skip.
                result.append(str1[i])
                i += 1
            else:
                result.append(str1[j])
                j += 1

        result.append(str1[i:])     # append the remaining str1 if left
        result.append(str2[j:])     # append the remaining str2 if left

        return "".join(result)
```

```python
class Solution:
    def shortestCommonSupersequence(self, str1: str, str2: str) -> str:
        n, m = len(str1), len(str2)
        dp = [[None] * (m + 1) for _ in range(n + 1)]

        # If either string is exhausted, the LCS length is 0.
        for i in range(n + 1):
            dp[i][m] = 0

        for j in range(m + 1):
            dp[n][j] = 0

        for i in range(n - 1, -1, -1):
            for j in range(m - 1, -1, -1):
                if str1[i] == str2[j]:
                    dp[i][j] = dp[i + 1][j + 1] + 1
                else:
                    skip_A = dp[i + 1][j]
                    skip_B = dp[i][j + 1]
                    dp[i][j] = max(skip_A, skip_B)

        result = []
        i, j = 0, 0

        while i < n and j < m:
            if str1[i] == str2[j]:
                result.append(str1[i])
                i += 1
                j += 1
            elif dp[i + 1][j] > dp[i][j + 1]:
                result.append(str1[i])
                i += 1
            else:
                result.append(str2[j])
                j += 1

        result.append(str1[i:])
        result.append(str2[j:])

        return "".join(result)
```

## String DP — Counting, Editing, and Matching

### 31. Distinct Subsequences — 115

Count how many ways you can pick characters from s to form t while keeping their original order.

[Leetcode](https://leetcode.com/problems/distinct-subsequences/description/)

```python
class Solution:
    def numDistinct(self, s: str, t: str) -> int:
        n, m = len(s), len(t)
        memo = {}

        def solve(i, j):
            if j == m:
                return 1  # We formed all of t.

            if i == n:
                return 0  # We ran out of s before forming t.

            if (i, j) in memo:
                return memo[(i, j)]

            take = 0
            if s[i] == t[j]:
                take = solve(i + 1, j + 1)
            skip = solve(i + 1, j)
            memo[(i, j)] = take + skip
            return memo[(i, j)]

        return solve(0, 0)
```

### 32. Edit Distance — 72

Given two strings word1 and word2, return the minimum number of operations required to convert word1 to word2.
You have the following three operations permitted on a word:
Insert a character,
Delete a character,
Replace a character.

[Leetcode](https://leetcode.com/problems/edit-distance/description/)

```text
Input: word1 = "xabcde", word2 = "abydez"
Output: 3
```

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        n, m = len(word1), len(word2)
        memo = {}

        def solve(i, j):
            if i == n:
                return m - j  # Insert the remaining characters of word2.

            if j == m:
                return n - i  # Delete the remaining characters of word1.

            if (i, j) in memo:
                return memo[(i, j)]

            if word1[i] == word2[j]:
                memo[(i, j)] = solve(i + 1, j + 1)
            else:
                replace = solve(i + 1, j + 1) + 1
                delete = solve(i + 1, j) + 1
                insert = solve(i, j + 1) + 1
                memo[(i, j)] = min(replace, delete, insert)

            return memo[(i, j)]

        return solve(0, 0)
```

### 33. Wildcard Matching — 44

```text
Input: s = "ab", p = "a*b"
Output: true

Input: s = "ab", p = "a*c"
Output: false
```

[Leetcode](https://leetcode.com/problems/wildcard-matching/)

```python
class Solution:
    def isMatch(self, s: str, p: str) -> bool:
        n, m = len(s), len(p)
        memo = {}

        def solve(i, j):
            if j == m:
                return i == n

            if (i, j) in memo:
                return memo[(i, j)]

            if p[j] == "*":
                skip_star = solve(i, j + 1)

                take_star = False
                if i < n:
                    take_star = solve(i + 1, j)

                matches = skip_star or take_star
            elif i == n:
                matches = False
            elif p[j] == "?" or p[j] == s[i]:
                matches = solve(i + 1, j + 1)
            else:
                matches = False

            memo[(i, j)] = matches
            return memo[(i, j)]

        return solve(0, 0)
```

## Stock DP — Buy / Sell States and Transaction Limits

### 34. Best Time to Buy and Sell Stock I — 121

One transaction. Selling completes the transaction, so that branch ends at sell = prices[i].

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        memo = {}

        def solve(i, can_buy):
            if i >= n:
                return 0 if can_buy else float("-inf")

            if (i, can_buy) in memo:
                return memo[(i, can_buy)]

            skip = solve(i + 1, can_buy)

            if can_buy:
                buy = solve(i + 1, False) - prices[i]
                memo[(i, can_buy)] = max(buy, skip)
            else:
                sell = prices[i]
                memo[(i, can_buy)] = max(sell, skip)

            return memo[(i, can_buy)]

        return solve(0, True)
```

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        dp = [[None]*(2) for _ in range (n+1)]

        dp[n][True] = 0
        dp[n][False] = 0

        for i in range(n-1, -1, -1):
            skip = dp[i+1][True]
            buy = dp[i+1][False] - prices[i]
            dp[i][True] = max(skip, buy)

            skip = dp[i+1][False]
            sell = prices[i]
            dp[i][False] = max(skip, sell)

        return dp[0][True]
```

### 35. Best Time to Buy and Sell Stock II — 122

Unlimited transactions.

On each day, you may decide to buy and/or sell the stock. You can only hold at most one share of the stock at any time. However, you can sell and buy the stock multiple times on the same day, ensuring you never hold more than one share of the stock.

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/description/)

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        memo = {}

        def solve(i, can_buy):
            if i >= n:
                return 0 if can_buy else float("-inf")

            if (i, can_buy) in memo:
                return memo[(i, can_buy)]

            skip = solve(i + 1, can_buy)

            if can_buy:
                buy = solve(i + 1, False) - prices[i]
                memo[(i, can_buy)] = max(buy, skip)
            else:
                sell = solve(i + 1, True) + prices[i]
                memo[(i, can_buy)] = max(sell, skip)

            return memo[(i, can_buy)]

        return solve(0, True)
```

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        dp = [[None]*(2) for _ in range (n+1)]

        dp[n][True] = 0
        dp[n][False] = 0

        for i in range(n-1, -1, -1):
            skip = dp[i+1][True]
            buy = dp[i+1][False] - prices[i]
            dp[i][True] = max(skip, buy)

            skip = dp[i+1][False]
            sell = dp[i+1][True] + prices[i]
            dp[i][False] = max(skip, sell)

        return dp[0][True]
```

### ★ 36. Best Time to Buy and Sell Stock III — 123

At most two transactions. Start with remaining = 2. Decrease it when you sell, because that completes one transaction.

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/)

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        memo = {}

        def solve(i, can_buy, remaining):
            if i >= n or remaining == 0:
                return 0 if can_buy else float("-inf")

            if (i, can_buy, remaining) in memo:
                return memo[(i, can_buy, remaining)]

            skip = solve(i + 1, can_buy, remaining)

            if can_buy:
                buy = solve(i + 1, False, remaining) - prices[i]
                memo[(i, can_buy, remaining)] = max(buy, skip)
            else:
                sell = solve(i + 1, True, remaining - 1) + prices[i]
                memo[(i, can_buy, remaining)]

        return solve(0, True, k)
```

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        dp = [[[None]*(3) for _ in range (n+1)] for _ in range(n+1)]

        # no days/transaction left
        dp[n][True] = [0, 0, 0]
        dp[n][False] = [0, 0, 0]

        for i in range(n):
            dp[i][True][0] = 0
            dp[i][False][0] = 0

        for i in range(n-1, -1, -1):
            for remaining in range(1, 3):
                skip = dp[i+1][True][remaining]
                buy = dp[i+1][False][remaining] - prices[i]
                dp[i][True][remaining] = max(skip, buy)

                skip = dp[i+1][False][remaining]
                sell = dp[i+1][True][remaining - 1] + prices[i]
                dp[i][False][remaining] = max(skip, sell)

        return dp[0][True][2]
```

```python

```

### ★ 37. Best Time to Buy and Sell Stock IV — 188

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/description/)

```python
class Solution:
    def maxProfit(self, k: int, prices: list[int]) -> int:
        n = len(prices)
        k = min(k, n // 2)     #One transaction uses two days in our code.
        memo = {}

        def solve(i, can_buy, remaining):
            if i == n or remaining == 0:
                return 0

            if (i, can_buy, remaining) in memo:
                return memo[(i, can_buy, remaining)]

            skip = solve(i + 1, can_buy, remaining)

            if can_buy:
                buy = solve(i + 1, False, remaining) - prices[i]
                profit = max(buy, skip)
            else:
                sell = solve(i + 1, True, remaining - 1) + prices[i]
                profit = max(sell, skip)

            memo[(i, can_buy, remaining)] = profit
            return profit

        return solve(0, True, k)
```

```python
class Solution:
    def maxProfit(self, k: int, prices: list[int]) -> int:
        n = len(prices)
        k = min(k, n//2)
        dp = [[[None]*(k+1) for _ in range (2)] for _ in range(n+1)]

        # no days left
        dp[n][True] = [0]*(k+1)
        dp[n][False] = [0]*(k+1)

        # no transaction left
        for i in range(n):
            dp[i][True][0] = 0
            dp[i][False][0] = 0

        for i in range(n-1, -1, -1):
            for remaining in range(1, k+1):
                skip = dp[i+1][True][remaining]
                buy = dp[i+1][False][remaining] - prices[i]
                dp[i][True][remaining] = max(skip, buy)

                skip = dp[i+1][False][remaining]
                sell = dp[i+1][True][remaining - 1] + prices[i]
                dp[i][False][remaining] = max(skip, sell)

        return dp[0][True][k]
```

### 38. Buy and Sell Stocks with Cooldown — 309

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/description/)

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        memo = {}

        def solve(i, can_buy):
            if i >= n:
                return 0

            if (i, can_buy) in memo:
                return memo[(i, can_buy)]

            skip = solve(i + 1, can_buy)

            if can_buy:
                buy = solve(i + 1, False) - prices[i]
                profit = max(buy, skip)
            else:
                sell = solve(i + 2, True) + prices[i]
                profit = max(sell, skip)

            memo[(i, can_buy)] = profit
            return profit

        return solve(0, True)
```

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        dp = [[None]*2 for _ in range (n+2)]

        dp[n] =[0, 0]
        dp[n+1] = [0, 0]

        for i in range(n-1, -1, -1):
            skip = dp[i+1][True]
            buy = dp[i+1][False] - prices[i]
            dp[i][True] = max(skip, buy)

            skip = dp[i+1][False]
            sell = dp[i+2][True] + prices[i]
            dp[i][False] = max(skip, sell)

        return dp[0][True]
```

### 39. Buy and Sell Stocks with Transaction Fee — 714

```text
Input: prices = [1, 3, 2, 8, 4, 9], fee = 2
Output: 8
```

[Leetcode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/description/)

```python
class Solution:
    def maxProfit(self, prices: list[int], fee: int) -> int:
        n = len(prices)
        memo = {}

        def solve(i, can_buy):
            if i == n:
                return 0

            if (i, can_buy) in memo:
                return memo[(i, can_buy)]

            skip = solve(i + 1, can_buy)

            if can_buy:
                buy = solve(i + 1, False) - prices[i]
                profit = max(buy, skip)
            else:
                sell = solve(i + 1, True) + prices[i] - fee
                profit = max(sell, skip)

            memo[(i, can_buy)] = profit
            return profit

        return solve(0, True)
```

## Sequence DP — Increasing Subsequences and Reconstruction

### 40. (Length) Longest Increasing Subsequence — 300

```text
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: The longest increasing subsequence is [2,3,7,101], therefore the length is 4.
```

[Leetcode](https://leetcode.com/problems/longest-increasing-subsequence/)

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        n = len(nums)
        memo = {}

        def solve(i, prev):
            if i == n:
                return 0

            if (i, prev) in memo:
                return memo[(i, prev)]

            take = 0
            if prev == -1 or nums[i] > nums[prev]:
                take = solve(i+1, i) + 1
            skip = solve(i+1, prev)

            memo[(i, prev)] = max(take, skip)
            return memo[(i, prev)]

        return solve(0, -1)
```

### 41. Printing Longest Increasing Subsequence

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
        n = len(nums)
        memo = {}

        def solve(i, prev):
            if i == n:
                return 0

            if (i, prev) in memo:
                return memo[(i, prev)]

            take = 0
            if prev == -1 or nums[i] > nums[prev]:
                take = solve(i+1, i) + 1
            skip = solve(i+1, prev)
            memo[(i, prev)] = max(take, skip)
            return memo[(i, prev)]

    result = []
    prev = -1
    for i in range(n):
        if prev == -1 or nums[i] > nums[prev]:
            take = solve(i+1, i) + 1

            if take == solve(i, prev):
                result.append(nums[i])
                prev = i

        return result   #numbered list
```

### ★ 42. (Length) Longest Increasing Subsequence — Binary Search Approach — 300

[LeetCode/GFG Link](https://leetcode.com/problems/longest-increasing-subsequence/)

Solve the same LIS length problem using the binary-search approach. This is the repeated LIS entry from the question list.

**Input/Output**

```text
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
```

```python

```

Time O(n log n) · Extra space O(n)

### 43. Print Largest Divisible Subset — 368

[LeetCode/GFG Link](https://leetcode.com/problems/largest-divisible-subset/)

Given distinct positive integers, return a largest subset such that every pair has one value divisible by the other. Any maximum-size answer is accepted.

**Input/Output**

```text
Input: nums = [1,2,3,4,8,9,16,18]
Output: [1,2,4,8,16]
```

```python
class Solution:
    def largestDivisibleSubset(self, nums: list[int]) -> list[int]:
        nums = sorted(nums)
        n = len(nums)
        memo = {}

        def solve(i, prev):
            if i == n:
                return 0

            if (i, prev) in memo:
                return memo[(i, prev)]

            take = 0
            if prev == -1 or nums[i] % nums[prev] == 0:
                take = solve(i + 1, i) + 1

            skip = solve(i + 1, prev)

            memo[(i, prev)] = max(take, skip)
            return memo[(i, prev)]

        result = []
        prev = -1

        for i in range(n):
            if prev == -1 or nums[i] % nums[prev] == 0:
                take = solve(i + 1, i) + 1

                if take == solve(i, prev):
                    result.append(nums[i])
                    prev = i

        return result
```

Time and extra space for both O(n²). The memoized version can hit Python’s default recursion limit on long inputs.

### 44. (Length) Longest String Chain — 1048

[LeetCode/GFG Link](https://leetcode.com/problems/longest-string-chain/)

A word is a predecessor of another if inserting exactly one character produces the other word without changing the order of existing characters. Return the longest chain length.

**Input/Output**

```text
Input: words = ["abcdefgh","abcdefghi","abcdefghij","abcdefghijk","abcdefghijkl","abcdefghijklm","abcdefghijklmn","mnopqrst"]
Output: 7

Input: words = ["abc", "a", "abdc", "ac"]
Output: 4
```

```python
class Solution:
    def longestStrChain(self, words: list[str]) -> int:
        words = sorted(words, key=len)
        n = len(words)
        memo = {}

        def can_extend(shorter, longer):
            if len(longer) != len(shorter) + 1:
                return False
            index = 0
            for char in longer:
                if index < len(shorter) and char == shorter[index]:
                    index += 1
            return index == len(shorter)

        def solve(i, prev):
            if i == n:
                return 0

            if (i, prev) in memo:
                return memo[(i, prev)]

            take = 0
            if prev == -1 or can_extend(words[prev], words[i]):
                take = solve(i + 1, i) + 1

            skip = solve(i + 1, prev)

            memo[(i, prev)] = max(take, skip)
            return memo[(i, prev)]

        return solve(0, -1)
```

**Time Space Complexity**

- **Time:**
- **Space:**

### ★ 45. (Length) Longest Bitonic Subsequence

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1)

Return the maximum subsequence length that strictly increases and then strictly decreases. Require at least one increase and one decrease; return 0 if no such subsequence exists.

**Input/Output**

```text
Input: nums = [1,11,2,10,4,5,2,1]
Output: 6
```

```python
class Solution:
    def LongestBitonicSequence(self, n: int, nums: list[int]) -> int:
        memo = {}

        def solve(i, prev, phase):
            if i == n:
                return 0 if phase == 2 else float("-inf")

            if (i, prev, phase) in memo:
                return memo[(i, prev, phase)]

            take = float("-inf")
            if prev == -1:
                take = solve(i + 1, i, 0) + 1
            elif nums[i] > nums[prev] and phase < 2:
                take = solve(i + 1, i, 1) + 1
            elif nums[i] < nums[prev] and phase >= 1:
                take = solve(i + 1, i, 2) + 1

            skip = solve(i + 1, prev, phase)

            memo[(i, prev, phase)] = max(take, skip)
            return memo[(i, prev, phase)]

        return max(0, solve(0, -1, 0))
```

### 46. (Number) of Longest Increasing Subsequences — 673

[LeetCode/GFG Link](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)

Given an integer array nums, return the number of longest increasing subsequences.

**Input/Output**

```text
Input: nums = [1,3,5,4,7,6,8]
Output: 4
```

```python
class Solution:
    def findNumberOfLIS(self, nums: list[int]) -> int:
        n = len(nums)
        memo = {}

        def solve(i, prev):
            if i == n:
                return (0, 1)

            if (i, prev) in memo:
                return memo[(i, prev)]

            take_length, take_count = 0, 0
            if prev == -1 or nums[i] > nums[prev]:
                take_length, take_count = solve(i + 1, i)
                take_length += 1

            skip_length, skip_count = solve(i + 1, prev)

            if take_length > skip_length:
                memo[(i, prev)] = (take_length, take_count)
            elif skip_length > take_length:
                memo[(i, prev)] = (skip_length, skip_count)
            else:
                memo[(i, prev)] = (take_length, take_count + skip_count)

            return memo[(i, prev)]

        longest_length, count = solve(0, -1)  # longest_length = 3, count = 2
        return count
```

Time and extra space O(n²)

## ★ Interval DP — Splits, Cuts, and Parenthesization

### 47. Matrix Chain Multiplication

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)

Given an array arr[] which represents the dimensions of a sequence of matrices where the ith matrix has the dimensions (arr[i-1] x arr[i]) for i>=1, find the most efficient way to multiply these matrices together. The efficient way is the one that involves the least number of multiplications.

**Input/Output**

```text
Input: arr = [10,20,30,40,30,20,10]
Output: 38000
```

```python
class Solution:
    def matrixMultiplication(self, arr: list[int]) -> int:
        n = len(arr) - 1
        memo = {}

        def solve(i, j):
            if i >= j:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            best = float("inf")

            for k in range(i, j):
                left = solve(i, k)
                right = solve(k + 1, j)
                merge = arr[i] * arr[k + 1] * arr[j + 1]

                best = min(best, left + right + merge)

            memo[(i, j)] = best
            return memo[(i, j)]

        return solve(0, n - 1)
```

**Time Space Complexity**

- **Time:**
- **Space:**

### 48. Matrix Chain Multiplication — Bottom Up

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)

Find the minimum scalar multiplication count for the same matrix-chain problem using bottom-up tabulation.

**Input/Output**

```text
Input: arr = [10,20,30,40,30,20,10]
Output: 38000
```

```python
class Solution:
    def matrixMultiplication(self, arr: list[int]) -> int:
        n = len(arr) - 1
        if n <= 1:
            return 0

        dp = [[None] * n for _ in range(n)]

        for i in range(n):
            dp[i][i] = 0

        for length in range(2, n + 1):
            for i in range(n - length + 1):
                j = i + length - 1
                best = float("inf")

                for k in range(i, j):
                    left = dp[i][k]
                    right = dp[k + 1][j]
                    merge = arr[i] * arr[k + 1] * arr[j + 1]

                    best = min(best, left + right + merge)

                dp[i][j] = best

        return dp[0][n - 1]
```

**Time Space Complexity**

- **Time:**
- **Space:**

### 49. Minimum Cost to Cut a Stick — 1547

[LeetCode/GFG Link](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)

Cut a stick of length n at every requested position. Each cut costs the length of the current piece being cut. Choose the cut order minimizing total cost.

Sort the cuts and add the stick’s endpoints: positions = [0] + sorted(cuts) + [n].
**Input/Output**

```text
Input: n = 12, cuts = [1,2,3,5,7,8,10]
Output: 36
```

```python
class Solution:
    def minCost(self, n: int, cuts: list[int]) -> int:
        positions = [0] + sorted(cuts) + [n]
        memo = {}

        def solve(i, j):
            if j == i + 1:
                return 0  # No cuts between these endpoints.

            if (i, j) in memo:
                return memo[(i, j)]

            best = float("inf")
            cut_cost = positions[j] - positions[i]

            for k in range(i + 1, j):
                left = solve(i, k)
                right = solve(k, j)
                best = min(best, left + right + cut_cost)

            memo[(i, j)] = best
            return memo[(i, j)]

        return solve(0, len(positions) - 1)
```

### 50. Burst Balloons — 312

[LeetCode/GFG Link](https://leetcode.com/problems/burst-balloons/)

Burst every balloon in an order maximizing collected coins. Bursting i earns left × nums[i] × right using its current remaining neighbors; missing boundary neighbors have value 1.

**Input/Output**

```text
Input: nums = [3,1,5,8,2,4,6]
Output: 625
```

```python
class Solution:
    def maxCoins(self, nums: list[int]) -> int:
        values = [1] + nums + [1]
        memo = {}

        def solve(i, j):
            if j == i + 1:
                return 0  # No balloons between the boundaries.

            if (i, j) in memo:
                return memo[(i, j)]

            best = 0

            for k in range(i + 1, j):
                left = solve(i, k)
                right = solve(k, j)
                coins = values[i] * values[k] * values[j]

                best = max(best, left + right + coins)

            memo[(i, j)] = best
            return memo[(i, j)]

        return solve(0, len(values) - 1)
```

### 51. Evaluate Boolean Expression to True

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1)

Given T/F operands and &, |, ^ operators, count full parenthesizations that evaluate to true. Keep operand and operator order unchanged.

**Input/Output**

```text
Input: expression = "T|T&F^T|F"
Output: 12
```

```python
class Solution:
    def countWays(self, s: str) -> int:
        memo = {}

        def solve(i, j):
            if i == j:
                return (1, 0) if s[i] == "T" else (0, 1)

            if (i, j) in memo:
                return memo[(i, j)]

            true_count = 0
            false_count = 0

            for k in range(i + 1, j, 2):
                left_true, left_false = solve(i, k - 1)
                right_true, right_false = solve(k + 1, j)
                total = (left_true + left_false) * (right_true + right_false)

                if s[k] == "&":
                    true_ways = left_true * right_true
                elif s[k] == "|":
                    true_ways = total - left_false * right_false
                else:  # XOR
                    true_ways = left_true * right_false + left_false * right_true

                true_count += true_ways
                false_count += total - true_ways

            memo[(i, j)] = (true_count, false_count)
            return memo[(i, j)]

        true_count, _ = solve(0, len(s) - 1)
        return true_count
```

**Time Space Complexity**

- **Time:**
- **Space:**

## Partition DP — Choose the Next Segment

### 52. Palindrome Partitioning II — 132

[LeetCode/GFG Link](https://leetcode.com/problems/palindrome-partitioning-ii/)

Return the minimum cuts needed to split the string into contiguous palindromic substrings.

**Input/Output**

```text
Input: s = "aabcbddc"
Output: 3
```

```python
class Solution:
    def minCut(self, s: str) -> int:
        n = len(s)
        memo = {}
        palindrome_memo = {}

        def is_palindrome(i, j):
            if i >= j:
                return True

            if (i, j) not in palindrome_memo:
                palindrome_memo[(i, j)] = (s[i] == s[j] and is_palindrome(i + 1, j - 1))
            return palindrome_memo[(i, j)]

        def solve(i):
            if i == n:
                return 0

            if i in memo:
                return memo[i]

            best = n - i  # Each remaining character can be its own piece.

            for j in range(i, n):
                if is_palindrome(i, j):
                    pieces = solve(j + 1) + 1
                    best = min(best, pieces)

            memo[i] = best
            return memo[i]

        return solve(0) - 1
```

**Time Space Complexity**

- **Time:**
- **Space:**

### 53. Partition Array for Maximum Sum — 1043

[LeetCode/GFG Link](https://leetcode.com/problems/partition-array-for-maximum-sum/)

Partition the array into contiguous blocks of length at most k. Replace every value in a block by that block’s maximum. Return the maximum possible total sum.

**Input/Output**

```text
Input: arr = [1,15,7,9,2,5,10], k = 3
Output: 84
```

```python
class Solution:
    def maxSumAfterPartitioning(self, arr: list[int], k: int) -> int:
        n = len(arr)
        memo = {}

        def solve(i):
            if i == n:
                return 0

            if i in memo:
                return memo[i]

            best = 0
            block_max = 0

            for j in range(i, min(i + k, n)):
                block_max = max(block_max, arr[j])
                block_sum = block_max * (j - i + 1)

                total = solve(j + 1) + block_sum
                best = max(best, total)

            memo[i] = best
            return memo[i]

        return solve(0)
```

**Time Space Complexity**

- **Time:**
- **Space:**

## Matrix DP — Rectangles and Squares

### 54. Maximum Rectangle Area with All Ones — 85

[LeetCode/GFG Link](https://leetcode.com/problems/maximal-rectangle/)

Return the largest rectangular area containing only 1s in a binary matrix. A common approach builds row-wise histogram heights and uses a monotonic stack.

**Input/Output**

```text
Input: matrix = [
    ["1","0","1","0"],
    ["1","1","1","1"],
    ["1","1","1","1"],
    ["1","0","0","1"]
]
Output: 8
```

```python
class Solution:
    def maximalRectangle(self, matrix: list[list[str]]) -> int:
        if not matrix or not matrix[0]:
            return 0

        rows, cols = len(matrix), len(matrix[0])
        memo = {}

        def height(r, c):
            if r < 0 or matrix[r][c] == "0":
                return 0

            if (r, c) not in memo:
                memo[(r, c)] = height(r - 1, c) + 1

            return memo[(r, c)]

        def largest_area(heights):
            stack = []
            best = 0

            for i, current_height in enumerate(heights + [0]):
                while stack and heights[stack[-1]] > current_height:
                    bar_height = heights[stack.pop()]
                    left = stack[-1] if stack else -1
                    width = i - left - 1
                    best = max(best, bar_height * width)

                stack.append(i)

            return best

        answer = 0
        for r in range(rows):
            heights = [height(r, c) for c in range(cols)]
            answer = max(answer, largest_area(heights))

        return answer
```

```python

```

### 55. Count Square Submatrices with All Ones — 1277

[LeetCode/GFG Link](https://leetcode.com/problems/count-square-submatrices-with-all-ones/)

Count every square submatrix containing only 1s, including 1 × 1 squares. Squares with different positions or side lengths count separately.

**Input/Output**

```text
Input: matrix = [
    [1,1,1,1],
    [1,1,1,1],
    [1,1,1,1],
    [1,1,1,1]
]
Output: 30
```

```python
class Solution:
    def countSquares(self, matrix: list[list[int]]) -> int:
        rows, cols = len(matrix), len(matrix[0])
        memo = {}

        def solve(r, c):
            if r == rows or c == cols or matrix[r][c] == 0:
                return 0

            if (r, c) in memo:
                return memo[(r, c)]

            down = solve(r + 1, c)
            right = solve(r, c + 1)
            diagonal = solve(r + 1, c + 1)
            memo[(r, c)] = min(down, right, diagonal) + 1
            return memo[(r, c)]

        total = 0
        for r in range(rows):
            for c in range(cols):
                total += solve(r, c)

        return total
```

```python
class Solution:
    def countSquares(self, matrix: list[list[int]]) -> int:
        rows, cols = len(matrix), len(matrix[0])
        dp = [[None]*(cols+1) for _ in range(rows+1)]

        dp[rows] = [0] * (cols + 1)
        for r in range(rows):
            dp[r][cols] = 0

        total = 0
        for i in range(rows - 1, -1, -1):
            for j in range(cols - 1, -1, -1):
                if matrix[i][j] == 0:
                    dp[i][j] = 0
                else:
                    down = dp[r + 1][c]
                    right = dp[r][c + 1]
                    diagonal = dp[r + 1][c + 1]
                    dp[r][c] = min(down, right, diagonal) + 1
                total += dp[r][c]

        return total
```

Time and extra space O(rows × cols) for both.
