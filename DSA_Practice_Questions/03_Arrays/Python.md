## Move Zeroes

```python
def moveZeroes(nums):
    j = 0

    for i in range(len(nums)):
        if nums[i] != 0:    # non-zero elements are brought in the front
            nums[i], nums[j] = nums[j], nums[i]
            j += 1


nums = [2, 4, 9, 7, 1, 4, 0, -2]
moveZeroes(nums)
print(nums)
```

Output: [2, 4, 9, 7, 1, 4, -2, 0]

- Time complexity: O(n)
- Space complexity: O(1)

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

## Missing Number
Here the range is 0 to n, not 1 to n. Negative marking is tricky because zero cannot be marked as negative.

```python
class Solution:
    def missingNumber(self, nums):
        n = len(nums)
        total = n * (n + 1) // 2
        return total - sum(nums)
```

## Find the Duplicate Number (Floyd's Cycle Detection — Slow and Fast Pointers) (input array is in 1 to n format)

```python
def findDuplicate(nums):
    slow = nums[0]
    fast = nums[0]

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]

        if slow == fast:    # The first meeting of slow and fast only confirms that a cycle exists; it is not necessarily the duplicate number.
            break

    slow = nums[0]  # slow = nums[0] resets the slow pointer to the starting position, while fast stays at the first meeting point. Moving both pointers one step at a time from these positions guarantees they meet at the cycle's entrance, which is the duplicate number.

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
- Floyd technique we run the loop twice to check that duplicate exists. First we break, second we gurantee that yes we got answer.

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



## Find Missing and Repeating Number (input array is in 1 to n format)

![Find Missing and Repeating Number dry run](images/FindMissingRepeating.png)

```python
def findMissingRepeating(nums):
    n = len(nums)
    repeating = -1
    missing = -1

    for i in range(n):
        num = abs(nums[i])

        # Calculate the corresponding index of the current number.
        # If num = 2, its corresponding index is 1.
        index = num - 1

        # If the value at that index is already negative,
        # the number has been visited before.
        if nums[index] < 0:
            repeating = num

        # Otherwise, mark the value as negative to indicate visited.
        else:
            nums[index] *= -1

    for i in range(n):

        # If the value is still positive, its corresponding
        # number was never visited, so it is missing.
        if nums[i] > 0:
            missing = i + 1
            break

    return [repeating, missing]
```

**Time:** `O(n)`  
**Space:** `O(1)`

## Maximum Sum Subarray (Kadane's Algorithm)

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
        # Normal Kadane
        currMax = max(nums[i], currMax + nums[i])
        maxSum = max(maxSum, currMax)

        # Reverse Kadane
        currMin = min(nums[i], currMin + nums[i])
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
- We need reverse Kadane to find the portion of the array we should exclude to get the maximum circular sum.

```text
nums = [6, -3, 5, -2]
            ↑
       Remove minimum

Remaining circular subarray = [5, -2, 6]
```
- Instead of directly finding the circular subarray, we find the minimum subarray and subtract it from the total.

Circular maximum sum = Total sum − Minimum subarray sum.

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

## Product of Array Except Self

[LeetCode 238](https://leetcode.com/problems/product-of-array-except-self/)

```python
class Solution:
    def productExceptSelf(self, nums):
        answer = [1] * len(nums)

        prefix = 1

        for i in range(len(nums)):
            answer[i] = prefix      # prefix and suffix exclude the current element
            prefix *= nums[i]       

        suffix = 1

        for i in range(len(nums) - 1, -1, -1):
            answer[i] *= suffix
            suffix *= nums[i]

        return answer
```

**Time:** `O(n)`  
**Space:** `O(1)` excluding the output array
- Formula: ans[i] = left side product × right side product