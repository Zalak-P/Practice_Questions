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

## ★ Min Heap (parent node is smaller than children)

```python
class MinHeap:
    def __init__(self):
        self.heap = []

    def push(self, x):
        self.heap.append(x)
        i = len(self.heap) - 1

        while i > 0:
            parentIndex = (i - 1) // 2   # formula to calculate parentIndex index.

            if self.heap[parentIndex] > self.heap[i]:
                self.heap[parentIndex], self.heap[i] = self.heap[i], self.heap[parentIndex]
                i = parentIndex
            else:
                break

    def pop(self):
        if not self.heap:
            return

        self.heap[0] = self.heap[-1]
        self.heap.pop()
        self.heapify(0)

    def peek(self):
        if not self.heap:
            return -1

        return self.heap[0]

    def size(self):
        return len(self.heap)

    def heapify(self, i):
        n = len(self.heap)
        smallest = i

        leftIndex = 2 * i + 1    # formula for left child
        rightIndex = 2 * i + 2   # formula for right child

        if leftIndex < n and self.heap[leftIndex] < self.heap[smallest]:
            smallest = leftIndex

        if rightIndex < n and self.heap[rightIndex] < self.heap[smallest]:
            smallest = rightIndex

        if smallest != i:
            self.heap[i], self.heap[smallest] = self.heap[smallest], self.heap[i]
            self.heapify(smallest)
```

**Just Remember:**
In Heap-

- self.heap[0] → Root node (minimum element).
- self.heap[-1] → Last leaf node.

1. push(x) — Append the element at the end of the heap. Compare the value with value at parentIndex index. Swap both values until the valuea at parentIndex index is <= to the x.
2. pop() — self.heap.pop() removes the last leaf node, not the root. We want to remove the root. So, we first replace the root with that last leaf, then pop it from the list.
3. heapify(i) — We find the index of the smallest value among the parent, left child, and right child. If smallestIndex == parentIndex, no swap is needed. Otherwise, we swap the values and continue heapifying downward.
4. peek() — Return the root element heap[0], which is always the minimum. Return -1 if empty.
5. size() — Return the total number of elements using len(self.heap).

## Print Top K elements

```python
import heapq

def topKFrequent(nums, k):
    hashmap = {}
    heap = []
    ans = []

    for num in nums:       # build a frequency hashmap
        if num in hashmap:
            hashmap[num] += 1
        else:
            hashmap[num] = 1

    for num, count in hashmap.items():     # push the (count, num) - reverse order
        heapq.heappush(heap, (count, num))

        if len(heap) > k:   # pop when length exceeds k
            heapq.heappop(heap)

    for count, num in heap:
        ans.append(num)

    return ans
```

- Time complexity: O(n log k) for k ≥ 2; O(n) for k = 1.
- Space complexity: O(n).
- build hashmap for count
- for every (count, item) in hashmap append in heap, if heaplen >k then pop(heap)
- build ans array from heap

## Missing Number - LC - 268

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:
        nums.sort()
        n = len(nums)
        i = 0

        while i < n:
            if nums[i] != i:
                return i
            i += 1
        return n
```

## ★ First missing positive number

```python
def firstMissingPositive(nums):
    n = len(nums)

    for i in range(n):
        while 1 <= nums[i] <= n and nums[i] != nums[nums[i] - 1]:   # 1 <= nums[i] <= n prevents invalid swaps involving negative numbers, zero, and numbers greater than the array length. We don't need a separate array to remove them.
        # nums[i] != nums[nums[i] - 1] checks whether the current number's correct position already contains the same number. If both values are equal, we don't swap
            j = nums[i] - 1
            nums[i], nums[j] = nums[j], nums[i]

    for i in range(n):
        if nums[i] != i + 1:
            return i + 1

    return n + 1


nums = [2, 4, 9, 7, 1, 4, 0, -2]   # can have -ve and duplicates
ans = firstMissingPositive(nums)
```

**JUST REMEMBER FORMULA: to put the element at its correct index**
j = nums[i] # Numbers starting from 0
j = nums[i] - 1 # Numbers starting from 1

- we will put everything in its correct position using Cyclic Sort
- then check if any element is out of the order
- NOTE: Because Missing Number starts from 0, whereas First Missing Positive starts from 1. That's why we check nums[i] != i in the first problem and nums[i] != i + 1 in the second.

## Merge sorted lists

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        l1 = list1
        l2 = list2
        dummy = ListNode(0)
        temp = dummy

        while l1 and l2:
            if l1.val <= l2.val:
                temp.next = l1
                l1 = l1.next
            else:
                temp.next = l2
                l2 = l2.next
            temp = temp.next

        # attach remaining
        temp.next = l1 if l1 else l2

        return dummy.next
```

## ★ Merge Sorted Arrays

```python
def merge(nums1, m, nums2, n):
    i = m - 1
    j = n - 1
    k = m + n - 1

    while i >= 0 and j >= 0:
        if nums1[i] > nums2[j]:
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1

        k -= 1

    while j >= 0:       # If nums1 is exhausted but nums2 still has elements remaining, this loop copies those elements into nums1.
        nums1[k] = nums2[j]
        j -= 1
        k -= 1


nums1 = [2, 4, 7, 9, 0, 0, 0, 0]
nums2 = [-2, 0, 1, 4]

merge(nums1, 4, nums2, 4)
print(nums1)
```

- Time complexity: O(m + n)
- Space complexity: O(1)

## Reorder Data in Log Files (LC 937) [NEW] [ADD: Amazon, Apple]

```python
def reorderLogFiles(logs):
    letters = []
    digits = []

    for log in logs:
        identifier, content = log.split(" ", 1)     # string method

        if content[0].isdigit():
            digits.append(log)
        else:
            letters.append((content, identifier))      # We store (content, identifier) so Python sorts by content first and uses the identifier.

    letters.sort()

    ans = []

    for content, identifier in letters:
        ans.append(identifier + " " + content)

    ans.extend(digits)      # append remaining digits as it is(question requirement)

    return ans


logs = [
    "dig1 2 4 9",
    "let1 good morning",
    "dig2 7 1 4",
    "let2 apple banana",
    "let3 good morning"
]

ans = reorderLogFiles(logs)
print(ans)
[
    "let2 apple banana",
    "let1 good morning",
    "let3 good morning",
    "dig1 2 4 9",
    "dig2 7 1 4"
]
```

- Time complexity: O(n × l × log n)
- Space complexity: O(n × l)
- The letter-logs come before all digit-logs.
- The letter-logs are sorted lexicographically by their contents. If their contents are the same, then sort them lexicographically by their identifiers.
- The digit-logs maintain their relative ordering.
