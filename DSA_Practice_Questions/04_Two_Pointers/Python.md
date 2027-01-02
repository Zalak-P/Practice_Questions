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
            for digit in str(count):    # If count = 12, writing chars[j] = str(count) would store "12" at a single index, which LeetCode does not allow. This stores each digit separately. ["A", "1", "2"]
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
- After counting A, we have current = "A", count = 3, i = 3, j = 0.
- j writes the compressed characters into the original array.

---

## 6. Next Permutation

[LeetCode 31](https://leetcode.com/problems/next-permutation/)

![Next Permutation dry run](images/NextPermutation.png)

```python
class Solution:
    def nextPermutation(self, nums):
        n = len(nums)
        pivot = -1

        # Step 1: Find the pivot from right to left
        # Start from n-2 because we compare i with i+1
        for i in range(n - 2, -1, -1):
            if nums[i] < nums[i + 1]:
                pivot = i
                break

        # Step 2: Find the smallest element greater than pivot
        if pivot != -1:
            for i in range(n - 1, pivot, -1):
                if nums[i] > nums[pivot]:

                    # Step 3: Swap pivot and successor
                    nums[i], nums[pivot] = nums[pivot], nums[i]
                    break

        # Step 4: Reverse everything after the pivot
        # If pivot is -1, reverse the entire array
        left = pivot + 1
        right = n - 1

        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
```

**Time:** `O(n)`  
**Space:** `O(1)`
