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

