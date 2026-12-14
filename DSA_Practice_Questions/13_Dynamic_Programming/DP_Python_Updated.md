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


## 1D DP — Previous States and Non-adjacent Choices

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
    def climbStairs(self, n):
        memo = {}

        def solve(step):
            if step <= 1:
                return 1

            if step in memo:
                return memo[step]

            memo[step] = solve(step - 1) + solve(step - 2)
            return memo[step]

        return solve(n)
```

```python
class Solution:
    def climbStairs(self, n):
        previous = 1
        current = 1

        for step in range(2, n + 1):
            previous, current = current, previous + current

        return current
```

**Time Space Complexity**

- **Time:** O(n)
- **Space:** O(1)

### 2. Frog Jump

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/geek-jump/1)

A frog starts at index 0 and can jump one or two indices forward. A jump from i to j costs abs(heights[i] - heights[j]). Return the minimum total cost to reach the last index.

Recursion to DP - Memo (look at the paramters changing) (Top down)

1. declare an array size + 1
2. before returning add it up
3. whenever you call recursion then check if it is previously computed

Tabulation - Bottom up

1. In memo we used size + 1 array, use the same here
2. Look at the base case from recursion
3. Recursive steps for which indexes ? Run the loop for those indexes and Replace them with dp.

Reduce Space - (wherever there is index-1, index-2 -> thumb rule, space optimization will happen)

**Input/Output**

```text
Input: heights = [10,20,30,10,40,20,10]
Output: 40
One optimal path uses indices 0 → 1 → 3 → 5 → 6:
```

**1. Memoization — recursion with stored answers**

```python
class Solution:
    def minCost(self, heights):
        n = len(heights)
        memo = [-1] * n

        def solve(i):
            if i == 0:
                return 0
            if memo[i] != -1:
                return memo[i]

            one_step = solve(i - 1) + abs(heights[i] - heights[i - 1])

            two_steps = float("inf")
            if i > 1:
                two_steps = solve(i - 2) + abs(heights[i] - heights[i - 2])

            memo[i] = min(one_step, two_steps)
            return memo[i]

        return solve(n - 1)
```

**Time:** `O(n)`  
**Space:** `O(n)`, including the recursion stack.

**2. Tabulation — fill the DP array forward**

```python
class Solution:
    def minCost(self, heights):
        n = len(heights)
        dp = [0] * n

        for i in range(1, n):
            one_step = dp[i - 1] + abs(heights[i] - heights[i - 1])

            two_steps = float("inf")
            if i > 1:
                two_steps = dp[i - 2] + abs(heights[i] - heights[i - 2])

            dp[i] = min(one_step, two_steps)

        return dp[n - 1]
```

**Time:** `O(n)`  
**Space:** `O(n)`

**3. Space Optimization — keep only the previous two answers**

Before each iteration, `previous` holds `dp[i - 1]`, and `previous_two` holds `dp[i - 2]` when `i > 1`.

```python
class Solution:
    def minCost(self, heights):
        n = len(heights)
        previous = 0
        previous_two = 0

        for i in range(1, n):
            one_step = previous + abs(heights[i] - heights[i - 1])

            two_steps = float("inf")
            if i > 1:
                two_steps = previous_two + abs(heights[i] - heights[i - 2])

            current = min(one_step, two_steps)
            previous_two = previous
            previous = current

        return previous
```

Update `previous_two` first so it keeps the old value of `previous` before `previous` is replaced with `current`.

**Time:** `O(n)`  
**Space:** `O(1)`

### 3. Frog Jump with K Distance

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

**1. Memoization**

`solve(i)` returns the minimum energy needed to reach stone `i`.

```python
class Solution:
    def minCost(self, heights, k):
        memo = [-1] * len(heights)

        def solve(i):
            if i == 0:
                return 0
            if memo[i] != -1:
                return memo[i]

            best = float("inf")
            for jump in range(1, min(k, i) + 1):  # min(k, i)
                cost = solve(i - jump) + abs(heights[i] - heights[i - jump])
                best = min(best, cost)

            memo[i] = best
            return memo[i]

        return solve(len(heights) - 1)
```

**Time:** `O(n × k)`  
**Space:** `O(n)`, including the recursion stack.

**2. Tabulation**

`dp[i]` stores the minimum energy needed to reach stone `i`.

```python
class Solution:
    def minCost(self, heights, k):
        n = len(heights)
        dp = [float("inf")] * n
        dp[0] = 0

        for i in range(1, n):
            for jump in range(1, min(k, i) + 1):
                cost = dp[i - jump] + abs(heights[i] - heights[i - jump])
                dp[i] = min(dp[i], cost)

        return dp[n - 1]
```

**Time:** `O(n × k)`  
**Space:** `O(n)`

**3. Space Optimization**

Each stone depends on at most the previous `k` answers. Keep those answers in a circular array, where the answer for index `i` is stored at `i % size`.

```python
class Solution:
    def frogJump(self, heights, k):
        n = len(heights)
        dp = [0] * k

        for i in range(1, n):
            curr = float('inf')

            for jump in range(1, min(k, i) + 1):
                cost = dp[(i-jump) % k] + abs(heights[i] - heights[i-jump]) # (i-j)%k
                curr = min(curr, cost)

            dp[i % k] = curr # overriding the old position

        return dp[(n-1) % k]
```

**Time:** `O(n × k)`  
**Space:** `O(min(n, k))`

### 4. Maximum Sum of Non-adjacent Elements

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/stickler-thief/1)

Given nonnegative values in a linear array, return the maximum sum obtainable without choosing adjacent elements.

**Input/Output**

```text
Input: nums = [2,1,4,9,3,6,5]
Output: 17
```

```python
class Solution:
    def findMaxSum(self, arr):
        memo = {}

        def solve(i):
            if i < 0:
                return 0

            if i in memo:
                return memo[i]

            pick = arr[i] + solve(i-2)
            skip = solve(i-1)

            memo[i] = max(pick, skip)
            return memo[i]

        return solve(len(arr)-1)
```

```python
class Solution:
    def findMaxSum(self, nums):
        n = len(nums)
        dp = [0] * n
        dp[0] = nums[0]

        for i in range(1, n):
            pick = nums[i]
            if i > 1:
                pick += dp[i - 2]
            skip = dp[i - 1]
            dp[i] = max(pick, skip)

        return dp[n - 1]
```

```python
class Solution:
    def findMaxSum(self, nums):
        previous = 0
        previous_two = 0

        for num in nums:
            pick = num + previous_two
            skip = previous
            current = max(pick, skip)

            previous_two = previous
            previous = current

        return previous
```

**Time Space Complexity**

- **Time:**
- **Space:**

### 5. House Robber II — 213

Houses are arranged in a **circle**, so the first and last houses are adjacent. Return the **maximum money** you can rob without robbing adjacent houses.

**Input/Output**

```plaintext
Input: nums = [2, 3, 2, 5, 1, 7, 4]
Output: 15

Rob indices: 1, 3, 5
Money: 3 + 5 + 7 = 15
```

**1. Memoization**

```python
class Solution:
    def rob(self, nums):
        n = len(nums)
        if n == 1:
            return nums[0]

        def rob_range(start, end):
            memo = {}

            def solve(i):
                if i < start:
                    return 0
                if i in memo:
                    return memo[i]

                pick = nums[i] + solve(i - 2)
                skip = solve(i - 1)
                memo[i] = max(pick, skip)

                return memo[i]

            return solve(end)

        return max(rob_range(0, n - 2), rob_range(1, n - 1))
```

**Time:** `O(n)`  
**Space:** `O(n)`, including the recursion stack.

**2. Tabulation**

```python
class Solution:
    def rob(self, nums):
        n = len(nums)
        if n == 1:
            return nums[0]

        def rob_range(start, end):
            length = end - start + 1
            dp = [0] * (length + 1)
            dp[1] = nums[start]

            for j in range(2, length + 1):
                i = start + j - 1
                pick = nums[i] + dp[j - 2]
                skip = dp[j - 1]
                dp[j] = max(pick, skip)

            return dp[length]

        return max(rob_range(0, n - 2), rob_range(1, n - 1))
```

**Time:** `O(n)`  
**Space:** `O(n)`

**3. Constant Space**

```python
class Solution:
    def rob(self, nums):
        n = len(nums)
        if n == 1:
            return nums[0]

        def rob_range(start, end):
            previous_two = 0
            previous = 0

            for i in range(start, end + 1):
                pick = nums[i] + previous_two
                skip = previous
                current = max(pick, skip)

                previous_two = previous
                previous = current

            return previous

        return max(rob_range(0, n - 2), rob_range(1, n - 1))
```

**Time:** `O(n)`  
**Space:** `O(1)`

## 2D DP

### 6. Ninja Training

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/geeks-training/1)

Choose one of three activities on each day. The same activity cannot be chosen on consecutive days. Return the maximum total points. Each row contains the three activity scores for one day.

**Input/Output**

```text
Input: points = [
    [10,40,70],
    [20,50,80],
    [30,60,90],
    [40,70,100]
]
Output: 280

Core Trick:- Memo matrix forming logic - if activity A,B,C is blocked on a given day then look for the max points on that day + prev day max points.
If none are blocked then still not selecting adjcent acticity rule exist.

Input Matrix              Memo Matrix (Blocked)
        A   B    C               A    B    C   None
Day 0 [10, 40,  70]      Day 0 [ 70,  70,  40,  70]
Day 1 [20, 50,  80]      Day 1 [120, 120, 120, 120]
Day 2 [30, 60,  90]      Day 2 [210, 210, 180, 210]
Day 3 [40, 70, 100]      Day 3 [280, 280, 280, 280]

solve(3, 3) fills memo[3][3] by recursively trying A, B, and C through solve(2, 0), solve(2, 1), and solve(2, 2), continuing until the base case.
first branch - solve(3,3) → solve(2,0) → solve(1,1) → solve(0,0) → solve(-1,1), which returns 0.
```

```python
class Solution:
    def maximumPoints(self, mat):
        n = len(mat)
        memo = [[-1]*4 for _ in range(n)]

        def solve(day, last):
            if memo[day][last] != -1:
                return memo[day][last]

            best = 0
            for act in range(3):
                if act == last:
                    continue

                score = mat[day][act]

                if day>0:
                    score += solve(day-1, act)

                best = max(best, score)

            memo[day][last] = best
            return best

        return solve(n-1, 3)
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
    def maximumPoints(self, mat):
        n = len(mat)
        dp = [[-1]*3 for _ in range(n)]
        dp[0] = mat[0][:] #first row copied as it is

        for day in range(1, n):
            for act in range(3):
                best = 0

                for prev_act in range(3):

                    if prev_act != act:
                        best = max(best, dp[day-1][prev_act])

                dp[day][act] = mat[day][act] + best

        return max(dp[n-1])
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
    def maximumPoints(self, mat):
        n = len(mat)
        prev = mat[0][:]

        for day in range(1, n):
            curr = [0] * 3

            for act in range(3):
                best = 0

                for prev_act in range(3):
                    if prev_act != act:
                        best = max(best, prev[prev_act])

                curr[act] = mat[day][act] + best

            prev = curr

        return max(prev)
```

**Time:** `O(n)`  
**Space:** `O(1)`

## Grid DP — Paths and Path Sums

1. Express everything in terms of (i, j) -> (row,col)
2. Do all stuffs/Explore all paths
3. Sum up all ways/ Max/Min

Start - (0,0), End - (n-1,m-1)

### 7. Grid Unique Paths — 62

[LeetCode/GFG Link](https://leetcode.com/problems/unique-paths/)

Count paths from the top-left to the bottom-right of an m × n grid when only right and down moves are allowed.

**Input/Output**

```text
Input: m = 4, n = 4
Output: 20
```

```python
class Solution:
    def uniquePaths(self, m, n):
        memo = [[-1] * n for _ in range(m)]

        def solve(r, c):
            if r < 0 or c < 0:
                return 0

            if r == 0 and c == 0:
                return 1

            if memo[r][c] != -1:
                return memo[r][c]

            up = solve(r - 1, c)
            left = solve(r, c - 1)
            memo[r][c] = up + left

            return memo[r][c]

        return solve(m - 1, n - 1)
```

Time: O(m × n)
Space: O(m × n) for memo, plus O(m + n) recursion.

```python
class Solution:
    def uniquePaths(self, m, n):
        dp = [[0] * n for _ in range(m)]
        dp[0][0] = 1

        for r in range(m):
            for c in range(n):
                if r == 0 and c == 0:
                    continue

                up = dp[r - 1][c] if r > 0 else 0
                left = dp[r][c - 1] if c > 0 else 0
                dp[r][c] = up + left

        return dp[m - 1][n - 1]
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
    def uniquePaths(self, m, n):
        dp = [1] * n

        for r in range(1, m):
            for c in range(1, n):
                dp[c] = dp[c] + dp[c - 1]

        return dp[n - 1]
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
        dp = [[0] * cols for _ in range(rows)]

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
        dp = [0] * cols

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
        dp = [[0] * cols for _ in range(rows)]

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
        dp = [[0] * cols for _ in range(rows)]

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
        dp = [[0] * len(row) for row in triangle]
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

### 12. Cherry Pickup II — 1463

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
        dp = [[[0] * cols for _ in range(cols)] for _ in range(rows)]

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
        next_row = [[0] * cols for _ in range(cols)]

        for r in range(rows - 1, -1, -1):
            current = [[0] * cols for _ in range(cols)]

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

## Subsequence DP — Subset Sum and 0/1 Knapsack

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
    def isSubsetSum(self, nums, target):
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return True
            if i < 0:
                return False
            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = False
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick or skip
            return memo[(i, remaining)]

        return solve(len(nums) - 1, target)
```

```python
class Solution:
    def isSubsetSum(self, nums, target):
        n = len(nums)
        dp = [[False] * (target + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = True

        for i in range(1, n + 1):
            for total in range(1, target + 1):
                skip = dp[i - 1][total]
                pick = False
                if nums[i - 1] <= total:
                    pick = dp[i - 1][total - nums[i - 1]]
                dp[i][total] = pick or skip

        return dp[n][target]
```

```python
class Solution:
    def isSubsetSum(self, nums, target):
        dp = [False] * (target + 1)
        dp[0] = True

        for num in nums:
            for total in range(target, num - 1, -1):
                dp[total] = dp[total] or dp[total - num]

        return dp[target]
```

We iterate totals backward so the current element is used at most once.

Time: O(n × target)
Space: O(target)

### 14. Partition Equal Subset Sum — 416

[LeetCode/GFG Link](https://leetcode.com/problems/partition-equal-subset-sum/)

Given an array of positive integers, return True if you can divide it into two subsets with equal sums. Every element must belong to one subset.

**Input/Output**

```text
Input: nums = [1, 5, 11, 5, 2, 4, 4]
Output: True

Subset 1: [11, 5]          → sum = 16
Subset 2: [1, 5, 2, 4, 4] → sum = 16
```

```python
class Solution:
    def canPartition(self, nums):
        total_sum = sum(nums)
        if total_sum % 2 != 0:
            return False

        target = total_sum // 2
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return True
            if i < 0:
                return False
            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = False
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick or skip
            return memo[(i, remaining)]

        return solve(len(nums) - 1, target)
```

```python
class Solution:
    def canPartition(self, nums):
        total_sum = sum(nums)
        if total_sum % 2 != 0:
            return False

        target = total_sum // 2
        n = len(nums)
        dp = [[False] * (target + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = True

        for i in range(1, n + 1):
            for total in range(1, target + 1):
                skip = dp[i - 1][total]
                pick = False
                if nums[i - 1] <= total:
                    pick = dp[i - 1][total - nums[i - 1]]
                dp[i][total] = pick or skip

        return dp[n][target]
```

```python
class Solution:
    def canPartition(self, nums):
        total_sum = sum(nums)
        if total_sum % 2 != 0:
            return False

        target = total_sum // 2
        dp = [False] * (target + 1)
        dp[0] = True

        for num in nums:
            for total in range(target, num - 1, -1):
                dp[total] = dp[total] or dp[total - num]

        return dp[target]
```

Iterating totals backward ensures each element is used at most once.

Time: O(n × target)
Space: O(target)

Here, n = len(nums) and target = sum(nums) // 2.

### 15. Partition a Set into Two Subsets with Minimum Absolute Sum Difference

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

We find the largest achievable subset sum at most total_sum // 2. This makes the two sums as close as possible.

```python
solve(i, remaining) checks whether the first i + 1 elements can form remaining.

class Solution:
    def minDifference(self, nums):
        total_sum = sum(nums)
        half = total_sum // 2
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return True
            if i < 0:
                return False
            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = False
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick or skip
            return memo[(i, remaining)]

        for s in range(half, -1, -1):
            if solve(len(nums) - 1, s):
                return total_sum - 2 * s
```

We check sums from half downward and return at the first achievable sum.

Time: O(n × (half + 1))
Space: O(n × (half + 1) + n)

```python
dp[i][s] tells us whether we can form sum s using the first i elements.
class Solution:
    def minDifference(self, nums):
        total_sum = sum(nums)
        half = total_sum // 2
        n = len(nums)
        dp = [[False] * (half + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = True

        for i in range(1, n + 1):
            for s in range(1, half + 1):
                skip = dp[i - 1][s]
                pick = False
                if nums[i - 1] <= s:
                    pick = dp[i - 1][s - nums[i - 1]]
                dp[i][s] = pick or skip

        for s in range(half, -1, -1):
            if dp[n][s]:
                return total_sum - 2 * s
```

Time: O(n × (half + 1))
Space: O(n × (half + 1))

```python
class Solution:
    def minDifference(self, nums):
        total_sum = sum(nums)
        half = total_sum // 2
        dp = [False] * (half + 1)
        dp[0] = True

        for num in nums:
            for s in range(half, num - 1, -1):
                dp[s] = dp[s] or dp[s - num]

        for s in range(half, -1, -1):
            if dp[s]:
                return total_sum - 2 * s
```

Iterate sums backward so each element is used at most once.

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

**Subsets**

```plaintext
[1, 6]
[2, 5]       ← first 2
[2, 5]       ← second 2
[3, 4]
[1, 2, 4]    ← first 2
[1, 2, 4]    ← second 2
[2, 2, 3]
```

In Subset Sum, `pick or skip` checks whether a subset exists. Here, **`pick + skip` counts all ways**.

**1. Memoization**

`solve(i, remaining)` counts the subsets using indices `0` through `i` that sum to `remaining`.

```python
class Solution:
    def countSubsets(self, nums, k):
        memo = {}

        def solve(i, remaining):
            if i < 0:
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick + skip
            return memo[(i, remaining)]

        return solve(len(nums) - 1, k)
```

We wait until `i < 0` for the base case so **zeros are counted correctly**. For example, `[0, 1]` has two subsets that sum to `1`, namely `[1]` and `[0, 1]`.

**Time:** O(n × (k + 1))  
**Space:** O(n × (k + 1) + n)

**2. Tabulation**

`dp[i][total]` counts the subsets using the first `i` elements that sum to `total`.

```python
class Solution:
    def countSubsets(self, nums, k):
        n = len(nums)
        dp = [[0] * (k + 1) for _ in range(n + 1)]
        dp[0][0] = 1

        for i in range(1, n + 1):
            for total in range(k + 1):
                skip = dp[i - 1][total]
                pick = 0
                if nums[i - 1] <= total:
                    pick = dp[i - 1][total - nums[i - 1]]

                dp[i][total] = pick + skip

        return dp[n][k]
```

`dp[0][0] = 1` because the **empty subset** is one way to form sum `0` using no elements.

**Time:** O(n × (k + 1))  
**Space:** O(n × (k + 1))

**3. Space Optimization**

`dp[total]` counts the subsets that sum to `total` using the elements processed so far.

```python
class Solution:
    def countSubsets(self, nums, k):
        dp = [0] * (k + 1)
        dp[0] = 1

        for num in nums:
            for total in range(k, num - 1, -1):
                dp[total] += dp[total - num]

        return dp[k]
```

Iterating totals **backward** ensures each element is used at most once. When `num = 0`, each count doubles because every existing subset can either include or skip that zero.

**Time:** O(n × (k + 1))  
**Space:** O(k + 1)

### 17. Count Partitions with Given Difference

Given an array of **nonnegative integers** and a difference `d`, count the ways to divide all elements into two subsets such that:

```plaintext
sum(S1) - sum(S2) = d
```

Each element belongs to exactly one subset. Elements at different indices count as separate choices, even if their values are equal.

**Input/Output**

```plaintext
Input: nums = [1, 2, 2, 3, 4, 5, 6], d = 9
Output: 7
```

**One valid partition**

```plaintext
S1 = [1, 4, 5, 6] → sum = 16
S2 = [2, 2, 3]    → sum = 7

Difference = 16 - 7 = 9
```

**Reduce to Count Subsets with Sum K**

```plaintext
sum(S1) + sum(S2) = total_sum
sum(S1) - sum(S2) = d

2 × sum(S2) = total_sum - d
```

Once we choose the elements for `S2`, every remaining element goes into `S1`. So we count subsets with sum **`target = (total_sum - d) // 2`**.

Here, `total_sum = 23`, so `target = (23 - 9) // 2 = 7`. This is the same subset count as in **Problem 16**, giving `7` valid partitions.

Return `0` if `abs(d) > total_sum` or if `total_sum - d` is odd.

**1. Memoization**

`solve(i, remaining)` counts the subsets using indices `0` through `i` that sum to `remaining`.

```python
class Solution:
    def countPartitions(self, nums, d):
        total_sum = sum(nums)
        difference = total_sum - d
        if abs(d) > total_sum or difference % 2 != 0:
            return 0

        target = difference // 2
        memo = {}

        def solve(i, remaining):
            if i < 0:
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick + skip
            return memo[(i, remaining)]

        return solve(len(nums) - 1, target)
```

The recursion continues until `i < 0` so any remaining zeros still get both a pick and a skip choice.

**Time:** O(n × (target + 1))  
**Space:** O(n × (target + 1) + n)

**2. Tabulation**

`dp[i][total]` counts the subsets using the first `i` elements that sum to `total`.

```python
class Solution:
    def countPartitions(self, nums, d):
        total_sum = sum(nums)
        difference = total_sum - d
        if abs(d) > total_sum or difference % 2 != 0:
            return 0

        target = difference // 2
        n = len(nums)
        dp = [[0] * (target + 1) for _ in range(n + 1)]
        dp[0][0] = 1

        for i in range(1, n + 1):
            for total in range(target + 1):
                skip = dp[i - 1][total]
                pick = 0
                if nums[i - 1] <= total:
                    pick = dp[i - 1][total - nums[i - 1]]

                dp[i][total] = pick + skip

        return dp[n][target]
```

`dp[0][0] = 1` because the empty subset is one way to make sum `0` using no elements.

**Time:** O(n × (target + 1))  
**Space:** O(n × (target + 1))

**3. Space Optimization**

`dp[total]` counts the subsets that sum to `total` using the elements processed so far.

```python
class Solution:
    def countPartitions(self, nums, d):
        total_sum = sum(nums)
        difference = total_sum - d
        if abs(d) > total_sum or difference % 2 != 0:
            return 0

        target = difference // 2
        dp = [0] * (target + 1)
        dp[0] = 1

        for num in nums:
            for total in range(target, num - 1, -1):
                dp[total] += dp[total - num]

        return dp[target]
```

Iterating totals **backward** ensures each element is used at most once. When `num = 0`, each count doubles because that zero can go into either `S1` or `S2`.

**Time:** O(n × (target + 1))  
**Space:** O(target + 1)

### 18. 0/1 Knapsack

Given item weights, item values, and a bag capacity, return the **maximum total value** you can carry without exceeding the capacity.

Each item can be picked **once or skipped**. You cannot take part of an item.

**Input/Output**

```text
Input:
weights = [1, 2, 4, 5, 3, 6, 7]
values  = [5, 4, 8, 6, 7, 12, 14]
capacity = 12

Output: 28
```

**One optimal selection**

```text
Selected weights: [1, 2, 3, 6]  → total weight = 12
Selected values:  [5, 4, 7, 12] → total value = 28
```

For each item, we have two choices.

- **Skip.** Move to the previous item with the same remaining capacity.
- **Pick.** If the item fits, add its value and move to the previous item with the remaining capacity reduced by its weight.

Take **`max(pick, skip)`** to get the best total value.

**1. Memoization**

`solve(i, remaining)` returns the maximum value using items `0` through `i` with `remaining` capacity.

```python
class Solution:
    def knapsack(self, weights, values, capacity):
        memo = {}

        def solve(i, remaining):
            if i < 0:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if weights[i] <= remaining:
                pick = values[i] + solve(i - 1, remaining - weights[i])

            memo[(i, remaining)] = max(pick, skip)
            return memo[(i, remaining)]

        return solve(len(weights) - 1, capacity)
```

Both choices move to `i - 1`, so each item is considered at most once per selection.

**Time:** O(n × (capacity + 1))  
**Space:** O(n × (capacity + 1) + n)

**2. Tabulation**

`dp[i][cap]` stores the maximum value using the first `i` items with capacity `cap`. With zero items, the maximum value is `0` at every capacity.

```python
class Solution:
    def knapsack(self, weights, values, capacity):
        n = len(weights)
        dp = [[0] * (capacity + 1) for _ in range(n + 1)]

        for i in range(1, n + 1):
            weight = weights[i - 1]
            value = values[i - 1]

            for cap in range(capacity + 1):
                skip = dp[i - 1][cap]
                pick = 0
                if weight <= cap:
                    pick = value + dp[i - 1][cap - weight]

                dp[i][cap] = max(pick, skip)

        return dp[n][capacity]
```

**Time:** O(n × (capacity + 1))  
**Space:** O(n × (capacity + 1))

**3. Space Optimization**

`dp[cap]` stores the maximum value for capacity `cap` using the items processed so far.

```python
class Solution:
    def knapsack(self, weights, values, capacity):
        dp = [0] * (capacity + 1)

        for i in range(len(weights)):
            weight = weights[i]
            value = values[i]

            for cap in range(capacity, weight - 1, -1):
                skip = dp[cap]
                pick = value + dp[cap - weight]
                dp[cap] = max(pick, skip)

        return dp[capacity]
```

Iterate capacity **backward** so `dp[cap - weight]` still holds the value from before the current item was processed. This prevents the same item from being picked twice.

**Time:** O(n × (capacity + 1))  
**Space:** O(capacity + 1)

## Subsequence DP — Coin Change, Target Sum, and Unbounded Choices

### 19. Minimum Coins — 322

Given positive coin denominations and an `amount`, return the **minimum number of coins** needed to make that amount.

You can use each denomination **unlimited times**. Return `-1` if the amount cannot be formed. An amount of `0` requires `0` coins.

**Input/Output**

```plaintext
Input: coins = [1, 2, 5, 7, 10, 12, 15], amount = 29
Output: 3
```

**One optimal selection**

```plaintext
Coins used: [15, 12, 2]
Total: 29
```

For each denomination, we have two choices.

- **Skip.** Move to the previous denomination with the same remaining amount.
- **Pick.** Use one coin, subtract its value from the remaining amount, and **stay at the same index** so that denomination can be used again.

Take **`min(pick, skip)`**. Use infinity to represent an amount that cannot be formed.

**1. Memoization**

`solve(i, remaining)` returns the minimum number of coins needed to form `remaining` using denominations at indices `0` through `i`.

```python
class Solution:
    def coinChange(self, coins, amount):
        memo = {}
        impossible = float("inf")

        def solve(i, remaining):
            if remaining == 0:
                return 0
            if i < 0:
                return impossible

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = impossible
            if coins[i] <= remaining:
                pick = 1 + solve(i, remaining - coins[i])

            memo[(i, remaining)] = min(pick, skip)
            return memo[(i, remaining)]

        answer = solve(len(coins) - 1, amount)
        return -1 if answer == impossible else answer
```

In `1 + solve(i, remaining - coins[i])`, the `1` counts the coin just used. Keeping `i` lets the next call use the same denomination again.

**Time:** O(n × (amount + 1))  
**Space:** O(n × (amount + 1) + n + amount)

**2. Tabulation**

`dp[i][total]` stores the minimum number of coins needed to form `total` using the first `i` denominations.

```python
class Solution:
    def coinChange(self, coins, amount):
        n = len(coins)
        impossible = float("inf")
        dp = [[impossible] * (amount + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = 0

        for i in range(1, n + 1):
            coin = coins[i - 1]

            for total in range(1, amount + 1):
                skip = dp[i - 1][total]
                pick = impossible
                if coin <= total:
                    pick = 1 + dp[i][total - coin]

                dp[i][total] = min(pick, skip)

        answer = dp[n][amount]
        return -1 if answer == impossible else answer
```

Picking reads from the **current row**, `dp[i]`. Because `total - coin` is smaller than `total`, that entry has already been computed and can include the current denomination.

**Time:** O(n × (amount + 1))  
**Space:** O(n × (amount + 1))

**3. Space Optimization**

`dp[total]` stores the minimum number of coins needed to form `total` using the denominations processed so far.

```python
class Solution:
    def coinChange(self, coins, amount):
        impossible = float("inf")
        dp = [impossible] * (amount + 1)
        dp[0] = 0

        for coin in coins:
            for total in range(coin, amount + 1):
                skip = dp[total]
                pick = 1 + dp[total - coin]
                dp[total] = min(pick, skip)

        return -1 if dp[amount] == impossible else dp[amount]
```

Iterate totals **forward** so `dp[total - coin]` can already include the current coin. For example, when processing coin `5`, the update for `10` can use the updated `dp[5]` to form `10` with two `5` coins.

**Time:** O(n × (amount + 1))  
**Space:** O(amount + 1)

### 20. Target Sum — 494

Given an array of **nonnegative integers**, place either `+` or `-` before **every element**. Return the number of expressions that evaluate to `target`.

Elements at different indices count as separate choices, even if their values are equal.

**Input/Output**

```plaintext
Input: nums = [1, 2, 2, 3, 4, 5, 6], target = 9
Output: 7
```

**One valid expression**

```plaintext
+1 -2 -2 -3 +4 +5 +6 = 9
```

**Reduce to Count Subsets with Sum K**

Let `positive` be the sum of the elements assigned `+` and `negative` be the sum of the original values of the elements assigned `-`.

```plaintext
positive + negative = total_sum
positive - negative = target

2 × negative = total_sum - target
```

Count subsets with sum **`subset_target = (total_sum - target) // 2`**. Every element in the chosen subset receives `-`, and every remaining element receives `+`.

Here, `total_sum = 23`, so `subset_target = (23 - 9) // 2 = 7`. As in **Problem 16**, there are seven subsets with that sum.

Return `0` if `abs(target) > total_sum` or if `total_sum - target` is odd.

**1. Memoization**

`solve(i, remaining)` counts subsets using indices `0` through `i` that sum to `remaining`.

```python
class Solution:
    def findTargetSumWays(self, nums, target):
        total_sum = sum(nums)
        difference = total_sum - target
        if abs(target) > total_sum or difference % 2 != 0:
            return 0

        subset_target = difference // 2
        memo = {}

        def solve(i, remaining):
            if i < 0:
                return 1 if remaining == 0 else 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if nums[i] <= remaining:
                pick = solve(i - 1, remaining - nums[i])

            memo[(i, remaining)] = pick + skip
            return memo[(i, remaining)]

        return solve(len(nums) - 1, subset_target)
```

The base case waits until `i < 0`. Even when `remaining` reaches `0`, any unprocessed zeros still contribute two sign choices.

**Time:** O(n × (subset_target + 1))  
**Space:** O(n × (subset_target + 1) + n)

**2. Tabulation**

`dp[i][total]` counts subsets using the first `i` elements that sum to `total`.

```python
class Solution:
    def findTargetSumWays(self, nums, target):
        total_sum = sum(nums)
        difference = total_sum - target
        if abs(target) > total_sum or difference % 2 != 0:
            return 0

        subset_target = difference // 2
        n = len(nums)
        dp = [[0] * (subset_target + 1) for _ in range(n + 1)]
        dp[0][0] = 1

        for i in range(1, n + 1):
            num = nums[i - 1]

            for total in range(subset_target + 1):
                skip = dp[i - 1][total]
                pick = 0
                if num <= total:
                    pick = dp[i - 1][total - num]

                dp[i][total] = pick + skip

        return dp[n][subset_target]
```

`dp[0][0] = 1` counts the empty subset. Starting the inner loop at `0` lets zeros contribute to the count for sum `0`.

**Time:** O(n × (subset_target + 1))  
**Space:** O(n × (subset_target + 1))

**3. Space Optimization**

`dp[total]` counts subsets that sum to `total` using the elements processed so far.

```python
class Solution:
    def findTargetSumWays(self, nums, target):
        total_sum = sum(nums)
        difference = total_sum - target
        if abs(target) > total_sum or difference % 2 != 0:
            return 0

        subset_target = difference // 2
        dp = [0] * (subset_target + 1)
        dp[0] = 1

        for num in nums:
            for total in range(subset_target, num - 1, -1):
                dp[total] += dp[total - num]

        return dp[subset_target]
```

Iterate totals **backward** so each element is used at most once. When `num = 0`, each count doubles because `+0` and `-0` produce distinct expressions.

**Time:** O(n × (subset_target + 1))  
**Space:** O(subset_target + 1)

### 21. Coin Change II — 518

Given distinct positive coin denominations and an `amount`, return the **number of combinations** that make that amount.

Each denomination can be used **unlimited times**. `[2, 5]` and `[5, 2]` count as the same combination. There is one way to make amount `0`, using no coins.

**Input/Output**

```plaintext
Input: coins = [1, 2, 3, 5, 7, 8, 10], amount = 12
Output: 41
```

**Some valid combinations**

```plaintext
[10, 2]
[10, 1, 1]
[8, 3, 1]
[7, 5]
[5, 5, 2]
```

For each denomination, we have two choices.

- **Skip.** Move to the previous denomination with the same remaining amount.
- **Pick.** Use one coin, subtract its value from the remaining amount, and stay at the same index so it can be used again.

Add the counts with **`pick + skip`**.

**1. Memoization**

`solve(i, remaining)` counts combinations that form `remaining` using denominations at indices `0` through `i`.

```python
class Solution:
    def change(self, amount, coins):
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return 1
            if i < 0:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if coins[i] <= remaining:
                pick = solve(i, remaining - coins[i])

            memo[(i, remaining)] = pick + skip
            return memo[(i, remaining)]

        return solve(len(coins) - 1, amount)
```

When `remaining == 0`, the coins picked so far form **one valid combination**. Once we skip a denomination, that branch can only use denominations at lower indices. This fixed order counts each combination once.

**Time:** O(n × (amount + 1))  
**Space:** O(n × (amount + 1) + n + amount)

**2. Tabulation**

`dp[i][total]` counts combinations that form `total` using the first `i` denominations.

```python
class Solution:
    def change(self, amount, coins):
        n = len(coins)
        dp = [[0] * (amount + 1) for _ in range(n + 1)]

        for i in range(n + 1):
            dp[i][0] = 1

        for i in range(1, n + 1):
            coin = coins[i - 1]

            for total in range(1, amount + 1):
                skip = dp[i - 1][total]
                pick = 0
                if coin <= total:
                    pick = dp[i][total - coin]

                dp[i][total] = pick + skip

        return dp[n][amount]
```

Picking reads from the **current row** because `dp[i][total - coin]` can already include the current denomination.

**Time:** O(n × (amount + 1))  
**Space:** O(n × (amount + 1))

**3. Space Optimization**

`dp[total]` counts combinations that form `total` using the denominations processed so far.

```python
class Solution:
    def change(self, amount, coins):
        dp = [0] * (amount + 1)
        dp[0] = 1

        for coin in coins:
            for total in range(coin, amount + 1):
                dp[total] += dp[total - coin]

        return dp[amount]
```

Keep **coins in the outer loop** so each combination is counted in a fixed denomination order. Iterate totals **forward** so `dp[total - coin]` can already include the current coin, allowing repeated use.

**Time:** O(n × (amount + 1))  
**Space:** O(amount + 1)

### 22. Unbounded Knapsack

Given item weights, item values, and a bag capacity, return the **maximum total value** you can carry without exceeding the capacity.

Each item has a positive weight, and each item type can be picked **unlimited times**.

**Input/Output**

```plaintext
Input:
weights = [2, 4, 6, 3, 5, 7, 8]
values  = [5, 11, 13, 8, 14, 20, 21]
capacity = 15

Output: 42
```

**One optimal selection**

```plaintext
Selected weights: [5, 5, 5]    → total weight = 15
Selected values:  [14, 14, 14] → total value = 42
```

For each item type, we have two choices.

- **Skip.** Move to the previous item type with the same remaining capacity.
- **Pick.** If the item fits, add its value, subtract its weight from the remaining capacity, and **stay at the same index** so it can be picked again.

Take **`max(pick, skip)`** to get the best total value.

**1. Memoization**

`solve(i, remaining)` returns the maximum value using item types at indices `0` through `i` with `remaining` capacity.

```python
class Solution:
    def unboundedKnapsack(self, weights, values, capacity):
        memo = {}

        def solve(i, remaining):
            if i < 0 or remaining == 0:
                return 0

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = 0
            if weights[i] <= remaining:
                pick = values[i] + solve(i, remaining - weights[i])

            memo[(i, remaining)] = max(pick, skip)
            return memo[(i, remaining)]

        return solve(len(weights) - 1, capacity)
```

The pick call keeps `i`, so the next call can pick another copy of the same item.

**Time:** O(n × (capacity + 1))  
**Space:** O(n × (capacity + 1) + n + capacity)

**2. Tabulation**

`dp[i][cap]` stores the maximum value using the first `i` item types with capacity `cap`.

```python
class Solution:
    def unboundedKnapsack(self, weights, values, capacity):
        n = len(weights)
        dp = [[0] * (capacity + 1) for _ in range(n + 1)]

        for i in range(1, n + 1):
            weight = weights[i - 1]
            value = values[i - 1]

            for cap in range(capacity + 1):
                skip = dp[i - 1][cap]
                pick = 0
                if weight <= cap:
                    pick = value + dp[i][cap - weight]

                dp[i][cap] = max(pick, skip)

        return dp[n][capacity]
```

Picking reads from the **current row**, `dp[i]`, because the best value at `cap - weight` can already include the current item type.

**Time:** O(n × (capacity + 1))  
**Space:** O(n × (capacity + 1))

**3. Space Optimization**

`dp[cap]` stores the maximum value for capacity `cap` using the item types processed so far.

```python
class Solution:
    def unboundedKnapsack(self, weights, values, capacity):
        dp = [0] * (capacity + 1)

        for i in range(len(weights)):
            weight = weights[i]
            value = values[i]

            for cap in range(weight, capacity + 1):
                skip = dp[cap]
                pick = value + dp[cap - weight]
                dp[cap] = max(pick, skip)

        return dp[capacity]
```

Iterate capacity **forward** so the current item can build on an earlier update from the same pass. For the item with weight `5` and value `14`, the update at capacity `10` can use `dp[5]` to get `28`, and the update at capacity `15` can use `dp[10]` to get `42`.

**Time:** O(n × (capacity + 1))  
**Space:** O(capacity + 1)

### 23. Rod Cutting Problem

Given a rod of length `n` and an array `price`, where `price[i]` is the selling price of a piece of length `i + 1`, return the **maximum revenue**.

You can use the same piece length **unlimited times**. The chosen pieces must use the **entire rod**. You can also sell the rod whole.

**Input/Output**

```plaintext
Input: price = [2, 5, 7, 8, 10, 13, 17], n = 7
Output: 17
```

**One optimal cutting**

```plaintext
Piece lengths: [2, 2, 3] → total length = 7
Piece prices:  [5, 5, 7] → total revenue = 17
```

Selling the uncut rod also earns `17`.

| Unbounded Knapsack | Rod Cutting                                |
| ------------------ | ------------------------------------------ |
| Item weight        | Piece length `i + 1`                       |
| Item value         | Piece price `price[i]`                     |
| Capacity           | Rod length `n`, which must be used in full |
| Reuse an item      | Cut another piece of the same length       |

For each piece length, **skip** it and consider the next shorter length, or **pick** it, add its price, and keep that length available for the rest of the rod. Take **`max(pick, skip)`**.

**1. Memoization**

`solve(i, remaining)` returns the maximum revenue for exactly `remaining` units of rod using piece lengths `1` through `i + 1`.

```python
class Solution:
    def cutRod(self, price):
        n = len(price)
        memo = {}

        def solve(i, remaining):
            if remaining == 0:
                return 0
            if i == 0:
                return remaining * price[0]

            if (i, remaining) in memo:
                return memo[(i, remaining)]

            skip = solve(i - 1, remaining)
            pick = float("-inf")
            length = i + 1
            if length <= remaining:
                pick = price[i] + solve(i, remaining - length)

            memo[(i, remaining)] = max(pick, skip)
            return memo[(i, remaining)]

        return solve(n - 1, n)
```

When `i == 0`, only pieces of length `1` are available. Using the entire remaining rod requires exactly `remaining` such pieces, for a revenue of `remaining * price[0]`.

**Time:** O(n²)  
**Space:** O(n²)

**2. Tabulation**

`dp[i][remaining]` stores the maximum revenue for exactly `remaining` units using piece lengths `1` through `i + 1`.

```python
class Solution:
    def cutRod(self, price):
        n = len(price)
        if n == 0:
            return 0

        dp = [[0] * (n + 1) for _ in range(n)]

        for remaining in range(n + 1):
            dp[0][remaining] = remaining * price[0]

        for i in range(1, n):
            length = i + 1

            for remaining in range(n + 1):
                skip = dp[i - 1][remaining]
                pick = float("-inf")
                if length <= remaining:
                    pick = price[i] + dp[i][remaining - length]

                dp[i][remaining] = max(pick, skip)

        return dp[n - 1][n]
```

Picking reads from the **current row** because the best cut for `remaining - length` can already include the current piece length.

**Time:** O(n²)  
**Space:** O(n²)

**3. Space Optimization**

`dp[remaining]` stores the maximum revenue for exactly `remaining` units using the piece lengths processed so far.

```python
class Solution:
    def cutRod(self, price):
        n = len(price)
        if n == 0:
            return 0

        dp = [remaining * price[0] for remaining in range(n + 1)]

        for i in range(1, n):
            length = i + 1

            for remaining in range(length, n + 1):
                skip = dp[remaining]
                pick = price[i] + dp[remaining - length]
                dp[remaining] = max(pick, skip)

        return dp[n]
```

Iterate lengths **forward** so `dp[remaining - length]` can already include the current piece length. For example, while processing length `2`, the update for a rod of length `4` can use `dp[2]` to sell two pieces of length `2` for `10`.

**Time:** O(n²)  
**Space:** O(n)

## String DP — Common Subsequences and Substrings

### 24. Longest Common Subsequence — 1143

Given two strings, return the **length of their longest common subsequence (LCS)**.

A subsequence keeps the characters in their original order. You can skip characters between them.

**Input/Output**

```plaintext
Input: text1 = "abcdefghij", text2 = "axbyczef"
Output: 5

Longest common subsequence: "abcef"
```

Compare the last characters of the two prefixes.

- **Match.** Count the matching character and move back one position in both strings.
- **Mismatch.** Try skipping the last character of `text1` or the last character of `text2`. Keep the larger result.

In the complexities below, `m = len(text1)` and `n = len(text2)`.

**1. Memoization**

`solve(i, j)` returns the LCS length for `text1[0..i]` and `text2[0..j]`, with both endpoints included.

```python
class Solution:
    def longestCommonSubsequence(self, text1, text2):
        memo = {}

        def solve(i, j):
            if i < 0 or j < 0:
                return 0

            if (i, j) in memo:
                return memo[(i, j)]

            if text1[i] == text2[j]:
                memo[(i, j)] = 1 + solve(i - 1, j - 1)
            else:
                skip_first = solve(i - 1, j)
                skip_second = solve(i, j - 1)
                memo[(i, j)] = max(skip_first, skip_second)

            return memo[(i, j)]

        return solve(len(text1) - 1, len(text2) - 1)
```

The recursion starts at the last index of each string. If either index goes below `0`, one prefix is empty and its LCS length is `0`.

**Time:** O(m × n)  
**Space:** O(m × n + m + n)

**2. Tabulation**

`dp[i][j]` stores the LCS length using the **first `i` characters** of `text1` and the **first `j` characters** of `text2`.

Row `0` and column `0` represent empty prefixes, so they start at `0`. Since `i` and `j` are prefix lengths, the characters being compared are `text1[i - 1]` and `text2[j - 1]`.

```python
class Solution:
    def longestCommonSubsequence(self, text1, text2):
        m, n = len(text1), len(text2)
        dp = [[0] * (n + 1) for _ in range(m + 1)]

        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = 1 + dp[i - 1][j - 1]
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

        return dp[m][n]
```

**Time:** O(m × n)  
**Space:** O(m × n)

**3. Space Optimization**

Each cell needs at most three values. `previous[j - 1]` is the diagonal cell, `previous[j]` is the cell above, and `current[j - 1]` is the cell to the left. Two rows are enough to keep all three available.

```python
class Solution:
    def longestCommonSubsequence(self, text1, text2):
        m, n = len(text1), len(text2)
        previous = [0] * (n + 1)

        for i in range(1, m + 1):
            current = [0] * (n + 1)

            for j in range(1, n + 1):
                if text1[i - 1] == text2[j - 1]:
                    current[j] = 1 + previous[j - 1]
                else:
                    current[j] = max(previous[j], current[j - 1])

            previous = current

        return previous[n]
```

Process each row **left to right** so `current[j - 1]` is ready when computing `current[j]`. After finishing the row, it becomes the previous row for the next iteration.

**Time:** O(m × n)  
**Space:** O(n)

### 25. Print Longest Common Subsequence

Given two strings, return **one longest common subsequence (LCS)**. The characters must appear in the same order in both strings and can have gaps between them.

**Input/Output**

```plaintext
Input: text1 = "abcdefghij", text2 = "axbyczef"
Output: "abcef"
Length: 5
```

**Approach: DP Tabulation + Backtracking**

1. **Tabulation.** Build the full LCS length table from Problem 24. `dp[i][j]` stores the LCS length for the first `i` characters of `text1` and the first `j` characters of `text2`.
2. **Backtracking.** Start at `dp[m][n]`. If the characters match, collect the character and move diagonally. If they differ, move up or left toward the larger LCS length. A tie allows either move. This code chooses up.
3. **Reverse.** Backtracking collects the characters from last to first, so reverse them before returning the result.

```python
class Solution:
    def printLCS(self, text1, text2):
        m, n = len(text1), len(text2)
        dp = [[0] * (n + 1) for _ in range(m + 1)]

        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = 1 + dp[i - 1][j - 1]
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

        result = []
        i, j = m, n

        while i > 0 and j > 0:
            if text1[i - 1] == text2[j - 1]:
                result.append(text1[i - 1])
                i -= 1
                j -= 1
            elif dp[i - 1][j] >= dp[i][j - 1]:
                i -= 1
            else:
                j -= 1

        return "".join(reversed(result))
```

**Time:** O(m × n)  
**Space:** O(m × n)

### 26. Longest Common Substring

## String DP — Palindromes and Insertions / Deletions

### 27. Longest Palindromic Subsequence — 516

### 28. Minimum Insertions to Make a String Palindrome — 1312

### 29. Minimum Insertions or Deletions to Convert String A to String B

### 30. Shortest Common Supersequence — 1092

## String DP — Counting, Editing, and Matching

### 31. Distinct Subsequences — 115

### 32. Edit Distance — 72

### 33. Wildcard Matching — 44

## Stock DP — Buy / Sell States and Transaction Limits

### 34. Best Time to Buy and Sell Stock I — 121

### 35. Best Time to Buy and Sell Stock II — 122

### 36. Best Time to Buy and Sell Stock III — 123

### 37. Best Time to Buy and Sell Stock IV — 188

### 38. Buy and Sell Stocks with Cooldown — 309

### 39. Buy and Sell Stocks with Transaction Fee — 714

## Sequence DP — Increasing Subsequences and Reconstruction

### 40. Longest Increasing Subsequence — 300

### 41. Printing Longest Increasing Subsequence

### 42. Longest Increasing Subsequence — Binary Search Approach — 300

[LeetCode/GFG Link](https://leetcode.com/problems/longest-increasing-subsequence/)

Solve the same LIS length problem using the binary-search approach. This is the repeated LIS entry from the question list.

**Input/Output**

```text
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 43. Largest Divisible Subset — 368

[LeetCode/GFG Link](https://leetcode.com/problems/largest-divisible-subset/)

Given distinct positive integers, return a largest subset such that every pair has one value divisible by the other. Any maximum-size answer is accepted.

**Input/Output**

```text
Input: nums = [1,2,3,4,8,9,16,18]
Output: [1,2,4,8,16]
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 44. Longest String Chain — 1048

[LeetCode/GFG Link](https://leetcode.com/problems/longest-string-chain/)

A word is a predecessor of another if inserting exactly one character produces the other word without changing the order of existing characters. Return the longest chain length.

**Input/Output**

```text
Input: words = ["abcdefgh","abcdefghi","abcdefghij","abcdefghijk","abcdefghijkl","abcdefghijklm","abcdefghijklmn","mnopqrst"]
Output: 7
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 45. Longest Bitonic Subsequence

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1)

Return the maximum subsequence length that strictly increases and then strictly decreases. Require at least one increase and one decrease; return 0 if no such subsequence exists.

**Input/Output**

```text
Input: nums = [1,11,2,10,4,5,2,1]
Output: 6
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 46. Number of Longest Increasing Subsequences — 673

[LeetCode/GFG Link](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)

Count the strictly increasing subsequences whose length equals the maximum possible length. Different selections of indices count separately.

**Input/Output**

```text
Input: nums = [1,3,5,4,7,6,8]
Output: 4
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

## Interval DP — Splits, Cuts, and Parenthesization

### 47. Matrix Chain Multiplication

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)

For dimensions arr, matrix i has dimensions arr[i - 1] × arr[i]. Find the minimum scalar multiplication count for the whole chain without changing matrix order. Practice recursion with memoization.

**Input/Output**

```text
Input: arr = [10,20,30,40,30,20,10]
Output: 38000
```

```python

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

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 49. Minimum Cost to Cut a Stick — 1547

[LeetCode/GFG Link](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)

Cut a stick of length n at every requested position. Each cut costs the length of the current piece being cut. Choose the cut order minimizing total cost.

**Input/Output**

```text
Input: n = 12, cuts = [1,2,3,5,7,8,10]
Output: 36
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 50. Burst Balloons — 312

[LeetCode/GFG Link](https://leetcode.com/problems/burst-balloons/)

Burst every balloon in an order maximizing collected coins. Bursting i earns left × nums[i] × right using its current remaining neighbors; missing boundary neighbors have value 1.

**Input/Output**

```text
Input: nums = [3,1,5,8,2,4,6]
Output: 625
```

```python

```

**Time Space Complexity**

- **Time:**
- **Space:**

### 51. Evaluate Boolean Expression to True

[LeetCode/GFG Link](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1)

Given T/F operands and &, |, ^ operators, count full parenthesizations that evaluate to true. Keep operand and operator order unchanged.

**Input/Output**

```text
Input: expression = "T|T&F^T|F"
Output: 12
```

```python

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

```

**Time Space Complexity**

- **Time:**
- **Space:**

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

```

**Time Space Complexity**

- **Time:**
- **Space:**
