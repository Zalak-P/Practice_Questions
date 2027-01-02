## 1. Two Sum

[LeetCode 1](https://leetcode.com/problems/two-sum/)

![Two Sum dry run](images/TwoSum.png)

```python
class Solution:
    def twoSum(self, nums, target):
        hashmap = {}

        for i in range(len(nums)):
            num = nums[i]
            diff = target - num

            if diff in hashmap:
                return [hashmap[diff], i]

            hashmap[num] = i

        return []
```

**Time:** `O(n)`  
**Space:** `O(n)`

---

## 2. 3Sum

[LeetCode 15](https://leetcode.com/problems/3sum/)

![3Sum dry run](images/ThreeSum.png)

We need unique triplets. No repeating answers. Repeating elements are okay.

In the 3Sum problem, we have three separate duplicate-handling conditions, each serving a different purpose.

```python
class Solution:
    def threeSum(self, nums):
        nums.sort()
        result = []

        for i in range(len(nums) - 2):
            if nums[i] > 0:
                break

            if i > 0 and nums[i] == nums[i - 1]:    #1. Avoid duplicate fixed elements (i)
                continue

            left = i + 1
            right = len(nums) - 1

            while left < right:
                total = nums[i] + nums[left] + nums[right]

                if total == 0:
                    result.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1

                    while left < right and nums[left] == nums[left - 1]:    #2.
                        left += 1

                    while left < right and nums[right] == nums[right + 1]:      #3.
                        right -= 1

                elif total < 0:
                    left += 1

                else:
                    right -= 1

        return result
```

**Time:** `O(n²)`  
**Space:** `O(1)` excluding the output and sorting space

---

## 3. Container With Most Water

[LeetCode 11](https://leetcode.com/problems/container-with-most-water/)

![Container With Most Water dry run](images/ContainerWithMostWater.png)

```python
class Solution:
    def maxArea(self, height):
        left = 0
        right = len(height) - 1
        maxArea = 0

        while left < right:
            width = right - left
            currentArea = min(height[left], height[right]) * width

            maxArea = max(maxArea, currentArea)

            if height[left] < height[right]:
                left += 1

            else:
                right -= 1

        return maxArea
```

**Time:** `O(n)`  
**Space:** `O(1)`

## Boats to Save People (Sorting + Two Pointers)

```python

def numRescueBoats(people, limit):
    people.sort()

    left = 0
    right = len(people) - 1
    ans = 0

    while left <= right:
        if people[left] + people[right] <= limit:
            left += 1

        right -= 1
        ans += 1

    return ans
```

people = [2, 4, 9, 7, 1, 4, 3, 2]
limit = 9
ans = numRescueBoats(people, limit)
print(ans)
Output: 5

- Time complexity: O(n log n)
- Space complexity: O(n) worst case for Python sorting.
  Logic: Pair the lightest person with the heaviest person if their combined weight is within the limit. Otherwise, send the heaviest person alone.

## Trapping Rain Water

```python
def trap(height):
left = 0
right = len(height) - 1

    leftMax = 0
    rightMax = 0
    ans = 0

    while left < right:
        if height[left] <= height[right]:
            leftMax = max(leftMax, height[left])
            ans += leftMax - height[left]
            left += 1

        else:
            rightMax = max(rightMax, height[right])
            ans += rightMax - height[right]
            right -= 1

    return ans
```

height = [2, 4, 9, 7, 1, 4, 0, 2]
ans = trap(height)
print(ans)

Output: 5

- Time complexity: O(n)
- Space complexity: O(1)

---

## String Compression 

```python
def compress(chars):
    n = len(chars)
    i = 0
    j = 0

    while i < n:
        curr = chars[i]
        count = 0

        while i < n and chars[i] == curr:
            count += 1
            i += 1

        chars[j] = curr
        j += 1

        if count > 1:
            for digit in str(count):
                chars[j] = digit
                j += 1

    return j
```

chars = ["a", "a", "b", "b", "b", "c"]
k = compress(chars)
print(chars[:k])
Output: ["a", "2", "b", "3", "c"]

k = 5
- Time complexity: O(n)
- Space complexity: O(1) under the problem's bounded input size.
i reads and counts consecutive characters, while j writes the compressed characters into the original array.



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

---

## 6. Next Permutation

[LeetCode 31](https://leetcode.com/problems/next-permutation/)

![Next Permutation dry run](images/NextPermutation.png)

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

---

## 7. Majority Element

[LeetCode 169](https://leetcode.com/problems/majority-element/)

![Majority Element dry run](images/MajorityElement.png)

```python
class Solution:
    def majorityElement(self, nums):
        candidate = 0
        count = 0

        for num in nums:
            if count == 0:
                candidate = num

            if num == candidate:
                count += 1

            else:
                count -= 1

        return candidate
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

## 8. Find Missing and Repeating Number

![Find Missing and Repeating Number dry run](images/FindMissingRepeating.png)

```python
class Solution:
    def findMissingRepeating(self, nums):
        repeating = -1
        missing = -1

        for num in nums:
            index = abs(num) - 1

            if nums[index] < 0:
                repeating = abs(num)

            else:
                nums[index] *= -1

        for i in range(len(nums)):
            if nums[i] > 0:
                missing = i + 1
                break

        return [repeating, missing]
```

**Time:** `O(n)`  
**Space:** `O(1)`

> This solution modifies the input array.

---

## 9. Pow(x, n)

[LeetCode 50](https://leetcode.com/problems/powx-n/)

![Pow(x, n) dry run](images/PowXN.png)

```python
class Solution:
    def myPow(self, x, n):

        # Step 1: Handle negative exponent
        if n < 0:
            x = 1 / x
            n = -n

        # Step 2: Initialize the result
        result = 1.0

        # Step 3: Perform binary exponentiation
        while n > 0:

            # If exponent is odd, multiply result by x
            if n % 2 == 1:
                result *= x

            # Square the base
            x *= x

            # Reduce the exponent by half
            n //= 2

        # Step 4: Return the result
        return result
```

**Time:** `O(log |n|)`  
**Space:** `O(1)`

---

## 10. Sqrt(x)

[LeetCode 69](https://leetcode.com/problems/sqrtx/)

![Sqrt(x) dry run](images/SqrtX.png)

```python
class Solution:
    def mySqrt(self, x):
        if x < 2:
            return x

        left = 1
        right = x
        answer = 0

        while left <= right:
            mid = left + (right - left) // 2
            square = mid * mid

            if square == x:
                return mid

            if square < x:
                answer = mid
                left = mid + 1

            else:
                right = mid - 1

        return answer
```

**Time:** `O(log x)`  
**Space:** `O(1)`

---

## 11. Maximum Subarray

[LeetCode 53](https://leetcode.com/problems/maximum-subarray/)

![Maximum Subarray dry run](images/MaximumSubarray.png)

```python
class Solution:
    def maxSubArray(self, nums):
        currentSum = nums[0]
        maxSum = nums[0]

        for i in range(1, len(nums)):
            currentSum = max(nums[i], currentSum + nums[i])
            maxSum = max(maxSum, currentSum)

        return maxSum
```

**Time:** `O(n)`  
**Space:** `O(1)`
