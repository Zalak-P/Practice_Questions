## Sorting

| Algorithm      | Interview priority | What to prepare                        |
| -------------- | ------------------ | -------------------------------------- |
| Merge Sort     | Very high          | Implementation, divide and conquer     |
| Quick Sort     | Very high          | Partitioning, pivot selection          |
| Counting Sort  | High               | Frequency-based sorting                |
| Heap Sort      | High               | Heaps, priority queues, Top K problems |
| Insertion Sort | Medium             | Implementation, nearly sorted arrays   |
| Bucket Sort    | Medium             | Frequency grouping                     |

## Insertion Sort

```text
Input: nums = [8, 4, 6, 2, 7, 1, 5]
Output: [1, 2, 4, 5, 6, 7, 8]
```

```python
class Solution:
    def insertionSort(self, nums):
        n = len(nums)

        for i in range(1, n):

            # Step 1: Pick the current element
            key = nums[i]
            j = i - 1

            while j >= 0 and nums[j] > key:
                nums[j + 1] = nums[j]   # Shift element right to make space
                j -= 1      # The while loop traverses backwards using j -= 1 to find the correct position of the current element (key).

            nums[j + 1] = key   #once the position found, put curr here

        return nums
```

- Time complexity: O(n xn)
- Space complexity: O(1)

## Merge Sort

[img](/Users/zalakpatel/Practice/Practice_Questions/DSA_Practice_Questions/02_Sorting/mergesort.png)

```python
def mergeSort(nums, low, high):
    if low >= high:
        return          # Because when low == high, we have only one element.

    mid = (low + high) // 2     # no special mid condition
    mergeSort(nums, low, mid)   # first divide and sort the left array
    mergeSort(nums, mid + 1, high)  # divide and sort the right array

    merge(nums, low, mid, high)     # merge

def merge(nums, low, mid, high):
    result = []
    left = low
    right = mid + 1

    while left <= mid and right <= high:
        if nums[left] <= nums[right]:
            result.append(nums[left])
            left += 1
        else:
            result.append(nums[right])
            right += 1

    # append the remaining left array
    while left <= mid:
        result.append(nums[left])
        left += 1

    # append the remaining right array
    while right <= high:
        result.append(nums[right])
        right += 1


    for i in range(low, high + 1):
        nums[i] = result[i - low]       # think why


nums = [7, 4, 1, 5, 3]
mergeSort(nums, 0, len(nums) - 1)
```

- Time complexity: O(n log n) — best, average, and worst case.
- Space complexity: O(n)
- Not all recursive calls finish before merging starts. The left half is completely divided and merged first, then the right half, then the entire array.
- the order is:
