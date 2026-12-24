# Bit Manipulation

**Basic Bit Operations** (0-based bit positions from the right)

| Operation                     | Python                           |
| ----------------------------- | -------------------------------- |
| Check the ith bit             | `(n & (1 << i)) != 0`            |
| Set the ith bit               | `n \| (1 << i)`                  |
| Clear the ith bit             | `n & ~(1 << i)`                  |
| Toggle the ith bit            | `n ^ (1 << i)`                   |
| Check odd/even                | `n & 1`                          |
| Clear the rightmost set bit   | `n & (n - 1)`                    |
| Extract the rightmost set bit | `n & -n`                         |
| Left shift                    | `n << i`                         |
| Right shift                   | `n >> i`                         |
| NOT                           | `~n` (equals `-n - 1` in Python) |

**The most important pattern**

| Operator           | With 0            | With 1            |
| ------------------ | ----------------- | ----------------- |
| AND (&)            | Clears the bit    | Preserves the bit |
| OR `n \| (1 << i)` | Preserves the bit | Sets the bit      |
| XOR (^)            | Preserves the bit | Flips the bit     |

### 1. One's and Two's Complement

```text
Given a binary string s, return its one's complement and two's complement as binary strings of the same width. Discard any carry beyond that width.

Example 1:
Input: s = "00101101"
Output: ["11010010", "11010011"]

Example 2:
Input: s = "10110111"
Output: ["01001000", "01001001"]

Example 3:
Input: s = "00000000"
Output: ["11111111", "00000000"]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/1s-2s-complement-binary-number/)

**Pattern:** Fixed-width bit inversion

```python
class Solution:
    def complements(self, s):
        # Input: s = "0101"

        # Find the number of bits
        width = len(s)                  # 4

        # Convert binary string to decimal integer
        num = int(s, 2)                 # 5

        # Create a mask of 4 bits containing all 1s
        # (10000 - 1) = 1111
        mask = (1 << width) - 1          # 15

        # Flip all bits using NOT (~)
        # Use AND (&) with mask to keep only 4 bits
        # 0101 -> 1010
        ones = (~num) & mask             # 10

        # Add 1 to the 1's complement
        # 1010 + 1 = 1011
        # Use mask to remove any extra carry bit
        twos = (ones + 1) & mask         # 11

        # Convert decimal to binary and remove "0b"
        # "0b1010" -> "1010"
        first = bin(ones)[2:]

        # Add leading zeros if necessary
        # Maintain the original width of 4 bits
        first = first.zfill(width)       # "1010"

        # Convert decimal to binary and remove "0b"
        # "0b1011" -> "1011"
        second = bin(twos)[2:]

        # Add leading zeros if necessary
        second = second.zfill(width)    # "1011"

        # Store both complements in a list
        result = [first, second]

        # Return ["1010", "1011"]
        return result
```

**Time Complexity:** O(w)

**Space Complexity:** O(w) output; intermediate integers also use O(w) bits

### 2. Swap Two Numbers Without a Third Variable

```text
Given two integers a and b, exchange their values without using a temporary variable. Return the swapped values.

Example 1:
Input: a = 123456, b = 987654
Output: [987654, 123456]

Example 2:
Input: a = -98567, b = 246810
Output: [246810, -98567]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/swap-two-numbers/)

**Pattern:** XOR cancellation

```python
class Solution:
    def swap(self, a, b):

        # Initially: a = 12, b = 10

        a = a ^ b    # 12 ^ 10 = 6
                     # a = 6, b = 10

        b = a ^ b    # 6 ^ 10 = 12
                     # a = 6, b = 12

        a = a ^ b    # 6 ^ 12 = 10
                     # a = 10, b = 12

        return [a, b]
```

**Time Complexity:** O(1)

**Space Complexity:** O(1)

### 3. Minimum Bit Flips to Convert Number — 2220

```text
Given two non-negative integers start and goal, return the number of positions whose bits must change to convert start to goal.

Example 1:
Input: start = 183, goal = 108
Output: 6

Example 2:
Input: start = 123456789, goal = 987654321
Output: 15
```

[LeetCode](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/)

**Pattern:** XOR + remove rightmost set bit

#### Straightforward approach

```python
class Solution:
    def minBitFlips(self, start, goal):

        # start = 183 = 10110111
        # goal  = 108 = 01101100
        #             --------
        # XOR         = 11011011

        # Find all the different bits (XOR gives 1 wherever two bits are different.)
        diff = start ^ goal
        count = 0

        # Now we just need to count the three 1s.
        while diff > 0:

            # Check if the last bit is set
            if diff & 1:
                count = count + 1

            # Move to the next bit
            diff = diff >> 1

        return count
```

**Time Complexity:** O(b), where b is the maximum bit length
**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def minBitFlips(self, start, goal):
        num = start ^ goal
        count = 0

        while num > 0:
            num = num & (num - 1)
            count = count + 1

        return count
```

**Time Complexity:** O(k), where k is the number of differing bits (O(1) for fixed-width integers)

**Space Complexity:** O(1)

### 4. Power Set (Subsets) — 78

```text
Given an array of distinct integers nums, return every possible subset, including the empty subset. Subsets can appear in any order.

Input: nums = [10, 20, 30]

Output: [[], [10], [20], [10,20], [30],
         [10,30], [20,30], [10,20,30]]
```

[LeetCode](https://leetcode.com/problems/subsets/)

**Pattern:** Bitmask enumeration

```python
class Solution:
    def subsets(self, nums):

        # nums = [10, 20, 30]
        n = len(nums)              # 3
        result = []

        # Total possible subsets = 2^3 = 8
        total = 1 << n

        # Generate every mask from 0 to 7
        for mask in range(total):

            # Create a new empty subset
            subset = []

            # Visit each element of nums
            for i in range(n):

                # Check if the ith bit is set
                if mask & (1 << i):

                    # If set, include that element
                    subset.append(nums[i])

            # Store the completed subset
            result.append(subset)

        return result
```

**Time Complexity:** O(n × 2^n)

**Space Complexity:** O(n × 2^n) output; O(1) auxiliary excluding returned subsets

### 5. Single Number I — 136

```text
Every integer in nums appears twice except for one integer that appears once. Return the unique integer.

Example 1:
Input: nums = [12, 8, 7, 4, 12, 19, 8, 4, 7, 23, 19]
Output: 23

Example 2:
Input: nums = [14, -8, 33, 14, 6, 33, -19, 6, -8]
Output: -19
```

[LeetCode](https://leetcode.com/problems/single-number/)

**Pattern:** XOR cancellation

```python
class Solution:
    def singleNumber(self, nums):
        result = 0

        for num in nums:
            result = result ^ num

        return result
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

### \* 6. Single Number II — 137

```text
Every integer in nums appears three times except for one integer that appears once. Return that integer. Values are signed 32-bit integers.

Example 1:
Input: nums = [12, 5, 7, 12, 19, 5, 7, 19, 12, 5, 7, 19, 42]
Output: 42

Example 2:
Input: nums = [-8, 6, 4, -8, 6, 4, -8, 6, 4, -123456]
Output: -123456
```

[LeetCode](https://leetcode.com/problems/single-number-ii/)

**Pattern:** Count set bits modulo 3

```python
class Solution:
    def singleNumber(self, nums):
        result = 0

        # Visit each of the 32 bit positions, the input allows 32 bit signed integers
        for i in range(32):
            count = 0

            # Visit every number
            for num in nums:

                # Check if the ith bit is set
                if num & (1 << i):
                    count += 1

            # Remove the contribution of repeated numbers
            if count % 3 != 0:

                # Set the ith bit in result
                result = result | (1 << i)

        # Handle negative numbers in Python
        if result >= (1 << 31):
            result = result - (1 << 32)

        return result
```

**Time Complexity:** O(32 × n) = O(n)
**Space Complexity:** O(1)

**Frequency of Buckets**

```python
class Solution:
    def singleNumber(self, nums):
        ones = 0
        twos = 0

        for num in nums:

            # Add to ones only if not present in twos
            ones = (ones ^ num) & ~twos

            # Add to twos only if not present in ones
            twos = (twos ^ num) & ~ones

        return ones
```

### 7. Single Number III — 260

```text
Exactly two distinct integers in nums appear once, while all others appear twice. Return the two unique integers in either order.

Example 1:
Input: nums = [12, 8, 5, 12, 19, 5, 8, 27, 19, 46]
Output: [27, 46]

Example 2:
Input: nums = [-12, 7, 6, -12, -19, 7, 6, 52, 3, 52]
Output: [-19, 3]
```

[LeetCode](https://leetcode.com/problems/single-number-iii/)

**Pattern:** XOR + rightmost set bit (after xor, there will be minimum of one bit (in this case two bits) which are diff bcoz they are appearing only once, that's the xor of two diff numbers), now concept of buckets.

Take the rightmost set bit ->

#### Straightforward approach

```python
class Solution:
    def singleNumber(self, nums):

        # Step 1: Initialize XOR
        xor = 0

        # Step 2: XOR all numbers
        # All duplicate numbers cancel each other
        # Only XOR of the two unique numbers remains
        for num in nums:
            xor = xor ^ num

        # Step 3: Extract the rightmost set bit
        # This identifies a position where the two
        # unique numbers have different bits
        mask = xor & -xor

        # Step 4: Create two buckets
        # bucket1: selected bit is set
        # bucket2: selected bit is not set
        bucket1 = 0
        bucket2 = 0

        # Step 5: Visit every number again
        for num in nums:

            # Check if the selected bit is set
            if num & mask:

                # XOR numbers belonging to bucket1
                bucket1 = bucket1 ^ num

            else:

                # XOR numbers belonging to bucket2
                bucket2 = bucket2 ^ num

            # Duplicate numbers enter the same bucket
            # and cancel each other through XOR

        # Step 6: Each bucket contains one unique number, unique will go in diff buckets
        return [bucket1, bucket2]
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

#### Optimized approach

```python
class Solution:
    def singleNumber(self, nums):
        xor_result = 0

        # Step 1: XOR all numbers
        # Duplicate numbers cancel because x ^ x = 0
        # xor_result contains XOR of the two unique numbers
        for num in nums:
            xor_result = xor_result ^ num

        # Step 2: Extract the rightmost set bit
        # This identifies a bit position where the
        # two unique numbers are different
        bit = xor_result & -xor_result

        # Step 3: Initialize two buckets
        # first: numbers having the selected bit as 1
        # second: numbers having the selected bit as 0
        first = 0
        second = 0

        # Step 4: Visit every number again
        for num in nums:

            # Check if the selected bit is set
            if num & bit:

                # XOR into the first bucket
                first = first ^ num

            else:

                # XOR into the second bucket
                second = second ^ num

        # Duplicate numbers enter the same bucket
        # because they have identical bits
        # XOR cancels those duplicates within each bucket

        # Step 5: Both buckets now contain
        # one unique number each
        result = [first, second]

        return result
```

**Time Complexity:** O(n)

**Space Complexity:** O(1)

### 8. XOR of Numbers in a Given Range

```text
Given inclusive non-negative endpoints left and right, calculate the XOR of every integer in that interval.

Example 1:
Input: left = 12345, right = 12456
Output: 144

Example 2:
Input: left = 0, right = 1024
Output: 1024
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/xor-of-all-the-elements-in-the-given-range-l-r/)

**Pattern:** Prefix XOR (cycle of 4)

#### Straightforward approach

```python
class Solution:
    def rangeXor(self, left, right):
        result = 0

        for num in range(left, right + 1):
            result = result ^ num

        return result
```

**Time Complexity:** O(right - left + 1)

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def prefixXOR(self, n):

        # Find XOR from 0 to n using the repeating pattern
        if n % 4 == 0:
            return n

        if n % 4 == 1:
            return 1

        if n % 4 == 2:
            return n + 1

        return 0

    def findXOR(self, L, R):

        # Step 1: Find XOR from 0 to R
        right = self.prefixXOR(R)

        # Step 2: Find XOR from 0 to L-1
        left = self.prefixXOR(L - 1)

        # Step 3: Cancel overlapping numbers
        # Only numbers from L to R remain
        result = right ^ left

        return result
```

**Time Complexity:** O(1)
**Space Complexity:** O(1)

### 9. Divide Two Integers — 29

```text
Given signed 32-bit integers dividend and divisor (nonzero), return their quotient truncated toward zero. Do not use multiplication, division, or modulo operators. Clamp the result to the signed 32-bit range. Python integers allow the magnitude of -2147483648 during calculation.

Example 1:
Input: dividend = 22, divisor = 3
Output: 1

Example 2:
Input: dividend = -987654, divisor = 321
Output: -3076
```

[LeetCode](https://leetcode.com/problems/divide-two-integers/)

**Pattern:** Handle sign → Convert to positive → Bit shifting → Subtract → Restore sign.

```python
class Solution:
    def divide(self, dividend, divisor):

        # Step 1: Handle 32-bit integer overflow
        if dividend == -2147483648 and divisor == -1:
            return 2147483647

        # Step 2: Check if the signs are different
        # Different signs = negative result
        negative = (dividend < 0) != (divisor < 0)

        # Step 3: Convert both numbers to positive
        num = abs(dividend)
        divisor = abs(divisor)
        result = 0

        # Step 4: Check every bit from largest to smallest
        for i in range(31, -1, -1):

            # Calculate divisor multiplied by 2^i
            value = divisor << i

            # Check if this value can be subtracted
            if num >= value:

                # Step 5: Subtract the largest fitting value
                num = num - value

                # Step 6: Add 2^i to the quotient
                result = result | (1 << i)

        # Step 7: Restore the negative sign if necessary
        if negative:
            result = -result

        return result
```

**Time Complexity:** O(32) = O(1)
**Space Complexity:** O(1)

### 10. Number of 1 Bits — 191

```text
Given a positive integer n, return the number of 1 bits in its binary representation.

Example 1:
Input: n = 123456789
Output: 16

Example 2:
Input: n = 987654321
Output: 17
```

[LeetCode](https://leetcode.com/problems/number-of-1-bits/)

**Pattern:** Check the last bit / remove the rightmost set bit

#### Straightforward approach

```python
class Solution:
    def hammingWeight(self, n):
        count = 0

        while n > 0:
            if n & 1:
                count = count + 1

            n = n >> 1

        return count
```

**Time Complexity:** O(b), where b is the number of bits
**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def hammingWeight(self, n):
        count = 0

        while n > 0:
            n = n & (n - 1)
            count = count + 1

        return count
```

**Time Complexity:** O(k), where k is the number of set bits

**Space Complexity:** O(1)

### 11. Power of Two — 231

```text
Given an integer n, return True if n is a power of two. Otherwise, return False.

Example 1:
Input: n = 1048576
Output: True

Example 2:
Input: n = 1048578
Output: False
```

[LeetCode](https://leetcode.com/problems/power-of-two/)

**Pattern:** A positive power of two has exactly one set bit

#### Straightforward approach

```python
class Solution:
    def isPowerOfTwo(self, n):
        if n <= 0:
            return False

        while n > 1:
            if n % 2 != 0:
                return False

            n = n // 2

        return True
```

**Time Complexity:** O(log n) for positive n

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def isPowerOfTwo(self, n):
        if n <= 0:
            return False

        if (n & (n - 1)) == 0:
            return True

        return False
```

**Time Complexity:** O(1)

**Space Complexity:** O(1)

### 12. Counting Bits — 338

```text
Given a non-negative integer n, return an array of length n + 1. At each index num, store the number of 1 bits in the binary representation of num.

Example:
Input: n = 16
Output: [0, 1, 1, 2, 1, 2, 2, 3, 1, 2, 2, 3, 2, 3, 3, 4, 1]
```

[LeetCode](https://leetcode.com/problems/counting-bits/)

**Pattern:** Reuse the bit count of the number after a right shift

#### Straightforward approach

```python
class Solution:
    def countBits(self, n):
        result = []

        for num in range(n + 1):
            count = 0
            value = num

            while value > 0:
                value = value & (value - 1)
                count = count + 1

            result.append(count)

        return result
```

**Time Complexity:** O(n log n) for n >= 2

**Space Complexity:** O(n) output, O(1) auxiliary

#### Optimized approach

```python
class Solution:
    def countBits(self, n):
        result = [0] * (n + 1)

        for num in range(1, n + 1):
            previous = num >> 1
            bit = num & 1

            result[num] = result[previous] + bit

        return result
```

**Time Complexity:** O(n)
**Space Complexity:** O(n) output, O(1) auxiliary

### 13. Reverse Bits — 190

```text
Given a non-negative integer n represented using 32 bits, return the integer obtained by reversing the order of its 32 bits, including leading zeros.

Example 1:
Input: n = 43261596
Output: 964176192

Example 2:
Input: n = 305419896
Output: 510274632
```

[LeetCode](https://leetcode.com/problems/reverse-bits/)

**Pattern:** Extract the last bit and append it to the result using left shift

```python
class Solution:
    def reverseBits(self, n):
        result = 0

        for i in range(32):
            bit = n & 1

            result = result << 1
            result = result | bit

            n = n >> 1

        return result
```

**Time Complexity:** O(32) = O(1)
**Space Complexity:** O(1)

### 14. Bitwise AND of Numbers Range — 201

```text
Given two non-negative integers left and right, return the bitwise AND of every integer in the inclusive range.

Example 1:
Input: left = 123456, right = 123789
Output: 123392

Example 2:
Input: left = 1024, right = 4095
Output: 0
```

[LeetCode](https://leetcode.com/problems/bitwise-and-of-numbers-range/)

**Pattern:** Find the common binary prefix

#### Straightforward approach

```python
class Solution:
    def rangeBitwiseAnd(self, left, right):
        result = left

        for num in range(left + 1, right + 1):
            result = result & num

            if result == 0:
                break

        return result
```

**Time Complexity:** O(right - left + 1)
**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def rangeBitwiseAnd(self, left, right):
        count = 0

        while left != right:
            left = left >> 1
            right = right >> 1
            count = count + 1

        result = left << count

        return result
```

**Time Complexity:** O(b), where b is the bit width
**Space Complexity:** O(1)

### 15. Sum of Two Integers — 371

```text
Given two integers a and b, return their sum without using addition or subtraction operators.

Example 1:
Input: a = 765, b = -432
Output: 333

Example 2:
Input: a = -875, b = -125
Output: -1000
```

[LeetCode](https://leetcode.com/problems/sum-of-two-integers/)

**Pattern:** XOR for sum without carry + AND and left shift for carry

```python
class Solution:
    def getSum(self, a, b):
        mask = 0xFFFFFFFF
        sign_bit = 1 << 31

        a = a & mask
        b = b & mask

        while b != 0:
            carry = (a & b) << 1

            a = (a ^ b) & mask
            b = carry & mask

        if a & sign_bit:
            a = ~(a ^ mask)

        return a
```

**Time Complexity:** O(32) = O(1)
**Space Complexity:** O(1)

## Additional Practice

### 16. Missing Number — 268

```text
Given an array nums of n distinct integers from 0 to n, return the only missing integer.

Example:
Input: nums = [9, 2, 4, 0, 7, 1, 8, 3, 5]
Output: 6
```

[LeetCode](https://leetcode.com/problems/missing-number/)

**Pattern:** XOR cancellation

```python

```

**Time Complexity:**

**Space Complexity:**

### 17. Power of Four — 342

```text
Given an integer n, return True if n is a power of four. Otherwise, return False.

Example 1:
Input: n = 65536
Output: True

Example 2:
Input: n = 65538
Output: False
```

[LeetCode](https://leetcode.com/problems/power-of-four/)

**Pattern:** Exactly one set bit at an even bit position

```python

```

**Time Complexity:**

**Space Complexity:**

### 18. Maximum XOR of Two Numbers in an Array — 421

```text
Given an integer array nums, return the maximum XOR value obtainable by choosing two elements.

Example:
Input: nums = [3, 10, 5, 25, 2, 8, 16, 30]
Output: 29
```

[LeetCode](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)

**Pattern:** Bitwise trie / greedy bit selection

```python

```

**Time Complexity:**

**Space Complexity:**

### 19. XOR Queries of a Subarray — 1310

```text
Given an array arr and queries [L, R], return the XOR of the elements from index L to index R, inclusive, for each query.

Example:
Input: arr = [4, 8, 2, 10, 6, 3, 12, 7]
queries = [[0, 3], [1, 6], [2, 7], [4, 4], [0, 7]]
Output: [4, 9, 6, 6, 10]
```

[LeetCode](https://leetcode.com/problems/xor-queries-of-a-subarray/)

**Pattern:** Prefix XOR + XOR cancellation

```python

```

**Time Complexity:**

**Space Complexity:**

### 20. Bitwise ORs of Subarrays — 898

```text
Given an integer array arr, return the number of distinct bitwise OR values of all non-empty contiguous subarrays.

Example:
Input: arr = [1, 2, 4, 3, 8, 6, 2, 5]
Output: 11
```

[LeetCode](https://leetcode.com/problems/bitwise-ors-of-subarrays/)

**Pattern:** Maintain distinct OR values of subarrays ending at each index

```python

```

**Time Complexity:**

**Space Complexity:**
