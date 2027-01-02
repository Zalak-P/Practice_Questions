## Move Zeroes

```python
def moveZeroes(nums):
    j = 0

    for i in range(len(nums)):
        if nums[i] != 0:
            nums[i], nums[j] = nums[j], nums[i]
            j += 1


nums = [2, 4, 9, 7, 1, 4, 0, -2]
moveZeroes(nums)
print(nums)
```

Output: [2, 4, 9, 7, 1, 4, -2, 0]

- Time complexity: O(n)
- Space complexity: O(1)
  Pattern: Two Pointers — i scans the array, and j tracks the next position for a non-zero element.

## Remove Duplicates from Sorted Array

```python
def removeDuplicates(nums):
    j = 0

    for i in range(1, len(nums)):
        if nums[i] != nums[j]:
            j += 1
            nums[j] = nums[i]

    return j + 1


nums = [-2, 0, 1, 2, 4, 4, 7, 9]

k = removeDuplicates(nums)
print(nums[:k])
```

Output: [-2, 0, 1, 2, 4, 7, 9]

k = 7

- Time complexity: O(n)
- Space complexity: O(1)
- Pattern: Two Pointers

## Find the Duplicate Number (Floyd's Cycle Detection — Slow and Fast Pointers)

```python
def findDuplicate(nums):
    slow = nums[0]
    fast = nums[0]

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]

        if slow == fast:
            break

    slow = nums[0]

    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow


nums = [2, 4, 3, 7, 1, 4, 6, 5]
ans = findDuplicate(nums)
print(ans)
```

Output: 4

- Time complexity: O(n)
- Space complexity: O(1)

## Majority Element I (Boyer–Moore Voting Algorithm)

```python
def majorityElement(nums):
    count = 0
    ans = None

    for num in nums:
        if count == 0:
            ans = num

        if num == ans:
            count += 1
        else:
            count -= 1

    return ans


nums = [2, 4, 4, 7, 4, 4, 0, 4]
ans = majorityElement(nums)
print(ans)
```

- Time complexity: O(n)
- Space complexity: O(1)

## Sort Colors

```python
def sortColors(nums):
    low = 0
    mid = 0
    high = len(nums) - 1

    while mid <= high:      # diff condition
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1

        elif nums[mid] == 1:
            mid += 1

        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1


nums = [2, 0, 2, 1, 1, 0]
sortColors(nums)
```

## Maximum Subarray (Kadane's Algorithm)

```python
def maxSubArray(nums):
    curr = nums[0]
    ans = nums[0]

    for i in range(1, len(nums)):
        curr = max(nums[i], curr + nums[i])
        ans = max(ans, curr)

    return ans


nums = [2, 4, 9, 7, 1, 4, 0, -2]
ans = maxSubArray(nums)
print(ans)
```

- At every element, Kadane's algorithm decides whether to start a new subarray or extend the existing subarray, whichever gives a larger sum.

## Maximum Product Subarray (Modified Kadane's Algorithm)

```python
def maxProduct(nums):
    currMax = nums[0]
    currMin = nums[0]
    ans = nums[0]

    for i in range(1, len(nums)):
        if nums[i] < 0:
            currMax, currMin = currMin, currMax

        currMax = max(nums[i], currMax * nums[i])
        currMin = min(nums[i], currMin * nums[i])

        ans = max(ans, currMax)

    return ans

nums = [2, 4, 9, 7, 1, 4, 0, -2]
ans = maxProduct(nums)
print(ans)
```

Output: 2016

- Time complexity: O(n)
- Space complexity: O(1)
- We maintain both currMax and currMin because multiplying a negative minimum product by another negative number can produce the maximum product.

## Maximum Sum Circular Subarray (Modified Kadane's Algorithm)

```python
def maxSubarraySumCircular(nums):
    currMax = nums[0]
    currMin = nums[0]
    maxSum = nums[0]
    minSum = nums[0]
    total = sum(nums)

    for i in range(1, len(nums)):
        currMax = max(nums[i], currMax + nums[i])
        currMin = min(nums[i], currMin + nums[i])

        maxSum = max(maxSum, currMax)
        minSum = min(minSum, currMin)

    if maxSum < 0:
        return maxSum

    return max(maxSum, total - minSum)


nums = [2, 4, 9, 7, 1, 4, 0, -2]
ans = maxSubarraySumCircular(nums)
print(ans)
Output: 27
```

- Time complexity: O(n)
- Space complexity: O(1)
  Logic:
- maxSum — maximum normal subarray sum.
- total - minSum — maximum circular subarray sum.
- maxSum < 0 — handles the case where all elements are negative.

## Best Time to Buy and Sell Stock

```python
def maxProfit(prices):
    minPrice = prices[0]
    ans = 0

    for i in range(1, len(prices)):
        minPrice = min(minPrice, prices[i])
        profit = prices[i] - minPrice
        ans = max(ans, profit)

    return ans


prices = [2, 4, 9, 7, 1, 4, 0, 2]
ans = maxProfit(prices)
print(ans)
```

Output: 7 (Buy at 2, sell at 9)

- Time complexity: O(n)
- Space complexity: O(1)

## 6. Next Permutation

[LeetCode 31](https://leetcode.com/problems/next-permutation/)

```python
class Solution:
    def nextPermutation(self, nums):
        pivot = len(nums) - 2

        while pivot >= 0 and nums[pivot] >= nums[pivot + 1]:
            pivot -= 1

        if pivot >= 0:
            successor = len(nums) - 1

            while nums[successor] <= nums[pivot]:
                successor -= 1

            nums[pivot], nums[successor] = nums[successor], nums[pivot]

        left = pivot + 1
        right = len(nums) - 1

        while left < right:
            nums[left], nums[right] = nums[right], nums[left]

            left += 1
            right -= 1
```

**Time:** `O(n)`  
**Space:** `O(1)`

## 5. Product of Array Except Self

[LeetCode 238](https://leetcode.com/problems/product-of-array-except-self/)

![Product of Array Except Self dry run](images/ProductOfArrayExceptSelf.png)

```python
class Solution:
    def productExceptSelf(self, nums):
        answer = [1] * len(nums)

        prefix = 1

        for i in range(len(nums)):
            answer[i] = prefix
            prefix *= nums[i]

        suffix = 1

        for i in range(len(nums) - 1, -1, -1):
            answer[i] *= suffix
            suffix *= nums[i]

        return answer
```

**Time:** `O(n)`  
**Space:** `O(1)` excluding the output array

