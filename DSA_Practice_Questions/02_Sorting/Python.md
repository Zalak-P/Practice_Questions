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
Input: nums = [2, 4, 9, 7, 1, 4, 0, -2]
Output: [-2, 0, 1, 2, 4, 4, 7, 9]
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

![Merge Sort](merge_sort_diagram.png)

```python
def mergeSort(nums, low, high):
    if low >= high:
        return          # Base case.

    mid = (low + high) // 2     # no special mid condition
    mergeSort(nums, low, mid)   # first divide the left array
    mergeSort(nums, mid + 1, high)  # divide right array

    merge(nums, low, mid, high)     # merge

def merge(nums, low, mid, high):
    temp_result = []
    left = low
    right = mid + 1

    while left <= mid and right <= high:
        if nums[left] <= nums[right]:
            temp_result.append(nums[left])
            left += 1       # direction
        else:
            temp_result.append(nums[right])
            right += 1      # direction

    # append the remaining left array
    while left <= mid:
        temp_result.append(nums[left])
        left += 1

    # append the remaining right array
    while right <= high:
        temp_result.append(nums[right])
        right += 1


    for i in range(low, high + 1):
        nums[i] = temp_result[i - low]       # think why, just remember as it is

mergeSort(nums, 0, len(nums) - 1)
```

- Time complexity: O(n log n) — best, average, and worst case.
- Space complexity: O(n)
- notice the direction
- recursion order is: mergeSort(nums, 2, 7), mergeSort(nums, 2, 4), mergeSort(nums, 2, 2) -> base case hit, merge(nums, 0, 0, 1)

## Count Inversions

```python
def mergeSort(nums, low, high):
    if low >= high:
        return 0

    mid = (low + high) // 2

    count = 0
    count += mergeSort(nums, low, mid)
    count += mergeSort(nums, mid + 1, high)
    count += merge(nums, low, mid, high)

    return count

def merge(nums, low, mid, high):
    temp = []
    left = low
    right = mid + 1
    count = 0

    while left <= mid and right <= high:
        if nums[left] <= nums[right]:
            temp.append(nums[left])
            left += 1
        else:
            count += mid - left + 1
            # If nums[left] > nums[right], all remaining elements
            # in the sorted left half are greater than nums[right].
            # Count all these inversions together.
            temp.append(nums[right])
            right += 1

    while left <= mid:
        temp.append(nums[left])
        left += 1

    while right <= high:
        temp.append(nums[right])
        right += 1

    for i in range(low, high + 1):
        nums[i] = temp[i - low]

    return count
```

- Time complexity: O(n log n)
- Space complexity: O(n)
- notice the direction i merge and divide problems
- order is: same as above but we will increase the count using formula.

## Reverse Pairs

```python
def mergeSort(nums, low, high):
    if low >= high:
        return 0

    mid = (low + high) // 2
    count = 0
    count += mergeSort(nums, low, mid)
    count += mergeSort(nums, mid + 1, high)
    count += countPairs(nums, low, mid, high)
    merge(nums, low, mid, high)

    return count


def countPairs(nums, low, mid, high):
    count = 0
    right = mid + 1

    for left in range(low, mid + 1):
        while right <= high and nums[left] > 2 * nums[right]:   # right += 1 moves to the next element to check for another valid pair, and right - (mid + 1) counts how many right elements satisfied the condition.
            # And right <= high ensures we don't move outside the current right half.
            right += 1
        count += right - (mid + 1)

    return count

def merge(nums, low, mid, high):
    temp = []
    left = low
    right = mid + 1

    while left <= mid and right <= high:
        if nums[left] <= nums[right]:
            temp.append(nums[left])
            left += 1
        else:
            temp.append(nums[right])
            right += 1

    while left <= mid:
        temp.append(nums[left])
        left += 1

    while right <= high:
        temp.append(nums[right])
        right += 1

    for i in range(low, high + 1):
        nums[i] = temp[i - low]

ans = mergeSort(nums, 0, len(nums) - 1)
```

**Input:** nums = [2, 4, 9, 7, 1, 4, 0, -2]

## ★ Quick Sort - Video Watch for revision - [video link pending]

```python
def quickSort(nums, low, high):
    if low >= high:
        return

    pivotIndex = partition(nums, low, high)
    quickSort(nums, low, pivotIndex - 1)
    quickSort(nums, pivotIndex + 1, high)

def partition(nums, low, high):
    pivot = nums[low]
    left = low
    right = high

    while left < right:
        while left < high and nums[left] <= pivot:
            left += 1

        while right > low and nums[right] > pivot:
            right -= 1

        if left < right and nums[left] > nums[right]:
            nums[left], nums[right] = nums[right], nums[left]     # Swap the misplaced elements

    # Move the pivot from low to its correct position, right
    nums[low], nums[right] = nums[right], nums[low]

    return right  # Return the pivot's final index

quickSort(nums, 0, len(nums) - 1)
```

- Best-case time: O(n log n)
- Space: O(n)

**Remember THESE:**

- low and high are fixed boundaries of the current section.
- left and right are moving pointers that search for misplaced elements.
- The entire purpose of the pivot is to put smaller or equal elements on its left and larger elements on its right. We are not sorting the entire array during partitioning.
- There are only four main conditions/steps in partitioning:
  Condition Purpose
  while left < right Continue until the pointers meet or cross.
  while left < high and arr[left] <= pivot Find a larger element on the left.
  while right > low and arr[right] > pivot Find a smaller or equal element on the right.
  if left < right Swap the two misplaced elements.
  Finally, swap arr[low] with arr[right].

## Quickselect — Kth Largest Element (without sorting)

```python
def quickSelect(nums, low, high, target):
    pivotIndex = partition(nums, low, high)

    if pivotIndex == target:
        return nums[pivotIndex]

    elif pivotIndex > target:
        return quickSelect(nums, low, pivotIndex - 1, target)

    else:
        return quickSelect(nums, pivotIndex + 1, high, target)


def partition(nums, low, high):
    pivot = nums[low]
    left = low
    right = high

    while left < right:
        while left < high and nums[left] <= pivot:
            left += 1

        while right > low and nums[right] > pivot:
            right -= 1

        if left < right and nums[left] > nums[right]:
            nums[left], nums[right] = nums[right], nums[left]

    nums[low], nums[right] = nums[right], nums[low]

    return right


# nums = [2, 4, 9, 7, 1, 4, 0, -2]
# k = 2

target = len(nums) - k      # formula to find the kth largest position index in a SORTED array
ans = quickSelect(nums, 0, len(nums) - 1, target)
```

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

- conditions are based on 0 (swap, low, mid +=1), 1 (mid+=1), 2 (swap, high -=1)

