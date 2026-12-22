# Mathematics and Number Theory — Python

- Read the straightforward approach first. If it is already efficient, there is only one solution; otherwise, compare the two code blocks line by line.
- `num` is the current number, `digit` is the extracted digit or numeric symbol value, `result` is the answer being built, and `count` is a running count.
- `digit = num % 10` extracts the last digit. `num = num // 10` removes it. `result = result * 10 + digit` builds a reversed number.
- `left`, `right`, and `mid` are used for binary search. `a`, `b`, and `remainder` are used in Euclid's GCD loop.
- Complexity uses the conventional interview model for arithmetic unless otherwise stated. `d` is the number of digits, symbols or characters being processed. Output space is distinguished from auxiliary space where useful.

## Part 1 — Striver's Mathematics Fundamentals (8)

### 1. Euclidean Algorithm (GCD / LCM) — GFG

```text
Given two positive integers a and b, find their greatest common divisor (the largest positive integer dividing both) and their least common multiple (the smallest positive integer divisible by both). Return the values as [LCM, GCD], in that order.

Example 1:
Input: a = 9996, b = 8316
Output: [989604, 84]

Example 2:
Input: a = 7919, b = 9973
Output: [78976187, 1]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/problems/lcm-and-gcd4516/1)

**Pattern:** Euclidean algorithm

**Approach:** Check possible common divisors one at a time. Once the GCD is known, LCM = original product / GCD. Euclid's algorithm replaces repeated divisibility tests with remainders.

#### Straightforward approach

```python
class Solution:
    def lcmAndGcd(self, a, b):
        gcd = 1
        limit = min(a, b)

        for num in range(1, limit + 1):
            if a % num == 0 and b % num == 0:
                gcd = num

        lcm = (a * b) // gcd
        result = [lcm, gcd]

        return result
```

**Time Complexity:** O(min(a, b))

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def lcmAndGcd(self, a, b):
        first = a
        second = b

        while b != 0:
            remainder = a % b
            a = b
            b = remainder

        gcd = a
        lcm = (first * second) // gcd
        result = [lcm, gcd]

        return result
```

**Time Complexity:** O(log(min(a, b) + 1)) for the original inputs

**Space Complexity:** O(1)

**Recognize the pattern:** Always save the original inputs before changing a and b. The remainder loop is reused in Max Points on a Line.

### 2. Print All Divisors of a Number — GFG

```text
Return all positive divisors of a positive integer n in ascending order.

Example 1:
Input: n = 180
Output: [1, 2, 3, 4, 5, 6, 9, 10, 12, 15, 18, 20, 30, 36, 45, 60, 90, 180]

Example 2:
Input: n = 144
Output: [1, 2, 3, 4, 6, 8, 9, 12, 16, 18, 24, 36, 48, 72, 144]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/problems/all-divisors-of-a-number/1)

**Pattern:** Square-root traversal

**Approach:** Test every candidate first. Because divisors arrive in pairs (divisor, n // divisor), you only need to test until the square root. The large partners are found in descending order; reverse them and append to the smaller partners. Avoid duplicating the square root of a perfect square.

#### Straightforward approach

```python
class Solution:
    def getDivisors(self, n):
        result = []

        for divisor in range(1, n + 1):
            if n % divisor == 0:
                result.append(divisor)

        return result
```

**Time Complexity:** O(n)
**Space Complexity:** O(1) auxiliary, excluding returned divisors

#### Optimized approach

```python
class Solution:
    def getDivisors(self, n):
        result = []
        larger = []
        divisor = 1

        while divisor * divisor <= n:
            if n % divisor == 0:
                result.append(divisor)
                partner = n // divisor

                if divisor != partner:
                    larger.append(partner)

            divisor = divisor + 1

        larger.reverse()
        result.extend(larger)

        return result
```

**Time Complexity:** O(sqrt(n))
**Space Complexity:** O(sqrt(n)) auxiliary upper bound

**Recognize the pattern:** The `divisor * divisor <= n` and `n % divisor == 0` lines are the key template. Check Prime and Prime Factorization reuse them.

### 3. Check if a Number Is Prime — GFG

```text
Given a non-negative integer n, return whether it is prime. A prime has exactly two positive divisors.

Example 1:
Input: n = 999983
Output: true

Example 2:
Input: n = 999999
Output: false

Example 3:
Input: n = 1
Output: false
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/check-for-prime-number/)

**Pattern:** Square-root traversal

**Approach:** Start by trying every possible proper divisor from 2 onward. If a composite number has a factor greater than its square root, the paired factor must be smaller. Only one factor is needed to reject it, so stop as soon as it is found.

#### Straightforward approach

```python
class Solution:
    def isPrime(self, n):
        if n < 2:
            return False

        for divisor in range(2, n):
            if n % divisor == 0:
                return False

        return True
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def isPrime(self, n):
        if n < 2:
            return False

        divisor = 2

        while divisor * divisor <= n:
            if n % divisor == 0:
                return False

            divisor = divisor + 1

        return True
```

**Time Complexity:** O(sqrt(n))
**Space Complexity:** O(1)

**Recognize the pattern:** Exactly the same divisor loop as Print All Divisors, but start at 2 and return False rather than appending a divisor.

### 4. Print All Prime Factors — GFG

```text
Given an integer n greater than one, return its prime factors in ascending order with multiplicity. For example, each repeated factor appears separately.

Example 1:
Input: n = 180
Output: [2, 2, 3, 3, 5]

Example 2:
Input: n = 196
Output: [2, 2, 7, 7]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/problems/prime-factorization/1)

**Pattern:** Square-root traversal / trial division

**Approach:** Test candidate divisors in order, repeatedly removing each divisor that fits. Any composite divisor would already have had its smaller prime factors removed. After the square-root loop, a remaining number greater than one is prime.

#### Straightforward approach

```python
class Solution:
    def primeFac(self, n):
        num = n
        result = []

        for divisor in range(2, n + 1):
            while num % divisor == 0:
                result.append(divisor)
                num = num // divisor

            if num == 1:
                break

        return result
```

**Time Complexity:** O(n) worst case
**Space Complexity:** O(1) auxiliary, excluding output

#### Optimized approach

```python
class Solution:
    def primeFac(self, n):
        num = n
        result = []
        divisor = 2

        while divisor * divisor <= num:
            while num % divisor == 0:
                result.append(divisor)
                num = num // divisor

            divisor = divisor + 1

        if num > 1:
            result.append(num)

        return result
```

**Time Complexity:** O(sqrt(n)) worst case
**Space Complexity:** O(log n) returned factors; O(1) auxiliary

**Recognize the pattern:** Same square-root condition as Check Prime. Replace the single divisibility test with a loop that divides out each factor. For the earlier [unique-prime-factors variant](https://www.geeksforgeeks.org/problems/prime-factors5052/1), append once before removing all repetitions.

### 5. Power Exponentiation (Pow(x, n)) — 50

```text
Given a floating-point base x and an integer exponent n, calculate x raised to the power n. Handle zero and negative exponents as well as positive ones. Inputs do not require raising zero to a negative power.

Example 1:
Input: x = 1.5, n = 16
Output: 656.8408355712891

Example 2:
Input: x = -2.0, n = -9
Output: -0.001953125
```

[LeetCode](https://leetcode.com/problems/powx-n/)

**Pattern:** Binary exponentiation

**Approach:** Multiply the base abs(n) times. For a negative exponent, first replace the base with its reciprocal and make the exponent positive. Repeated squaring reduces the number of iterations from linear to logarithmic.

#### Straightforward approach

```python
class Solution:
    def myPow(self, x, n):
        if n < 0:
            x = 1 / x
            n = -n

        result = 1.0

        for i in range(n):
            result = result * x

        return result
```

**Time Complexity:** O(|n| + 1)

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def myPow(self, x, n):
        if n < 0:
            x = 1 / x
            n = -n

        result = 1.0

        while n > 0:
            if n % 2 == 1:
                result = result * x

            x = x * x
            n = n // 2

        return result
```

**Time Complexity:** O(log(|n| + 1)) for nonzero n; O(1) for n = 0

**Space Complexity:** O(1)

**Recognize the pattern:** The initialization is identical to repeated multiplication. Only the loop changes: consume one binary digit of the exponent, square the base, then divide the exponent by 2.

### 6. Sieve of Eratosthenes — GFG

```text
Given a positive integer n, use the Sieve of Eratosthenes to generate all prime numbers up to and including n. Return the primes in increasing order.

Example 1:
Input: n = 60
Output: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59]

Example 2:
Input: n = 101
Output: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1)

**Pattern:** Prime numbers

**Approach:** A basic solution checks each candidate for divisibility up to its square root. The sieve avoids repeating the same work: mark every multiple of each prime, then collect the remaining numbers.

#### Straightforward approach

```python
class Solution:
    def sieve(self, n):
        result = []

        for num in range(2, n + 1):
            is_prime = True
            divisor = 2

            while divisor * divisor <= num:
                if num % divisor == 0:
                    is_prime = False
                    break

                divisor = divisor + 1

            if is_prime:
                result.append(num)

        return result
```

**Time Complexity:** O(n sqrt(n)) worst-case upper bound
**Space Complexity:** O(1) auxiliary; O(n) output upper bound

#### Optimized approach

```python
class Solution:
    def sieve(self, n):
        limit = n

        if limit < 2:
            return []

        prime = [True] * (limit + 1)
        prime[0] = False
        prime[1] = False

        num = 2

        while num * num <= limit:
            if prime[num]:
                for multiple in range(num * num, limit + 1, num):
                    prime[multiple] = False

            num = num + 1

        result = []
        for num in range(2, limit + 1):
            if prime[num]:
                result.append(num)

        return result
```

**Time Complexity:** O(n log log n) for n >= 3
**Space Complexity:** O(n)

**Recognize the pattern:** This is the main sieve template. Count Primes uses exactly the same marking loop, with a different limit and final result.

### 7. Count Primes in Range [L, R] — GFG

```text
Given an array queries of inclusive positive ranges [left, right], return the number of primes in each range in the original query order.

Example 1:
Input: queries = [[1, 20], [21, 50], [51, 100], [100, 200], [201, 300], [1, 1000]]
Output: [8, 7, 10, 21, 16, 168]

Example 2:
Input: queries = [[2, 2], [4, 10], [50, 80], [101, 150], [200, 250], [400, 500]]
Output: [1, 2, 7, 10, 7, 17]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/count-primes-ranges/)

**Pattern:** Sieve + Prefix Sum

**Approach:** The direct approach checks every number in every query. To handle repeated queries, precompute primes once using the same sieve as the previous problem. A prefix array counts primes up to each endpoint, so each later query is a subtraction.

#### Straightforward approach

```python
class Solution:
    def countPrimesInRanges(self, queries):
        result = []

        for query in queries:
            left = query[0]
            right = query[1]
            count = 0

            for num in range(left, right + 1):
                if num < 2:
                    continue

                is_prime = True
                divisor = 2

                while divisor * divisor <= num:
                    if num % divisor == 0:
                        is_prime = False
                        break

                    divisor = divisor + 1

                if is_prime:
                    count = count + 1

            result.append(count)

        return result
```

**Time Complexity:** O(q _ limit _ sqrt(limit)) worst-case upper bound

**Space Complexity:** O(1) auxiliary, excluding results

#### Optimized approach

```python
class Solution:
    def countPrimesInRanges(self, queries):
        limit = 1

        for query in queries:
            right = query[1]

            if right > limit:
                limit = right

        prime = [True] * (limit + 1)
        prime[0] = False
        prime[1] = False

        num = 2

        while num * num <= limit:
            if prime[num]:
                for multiple in range(num * num, limit + 1, num):
                    prime[multiple] = False

            num = num + 1

        prefix = [0] * (limit + 1)

        for num in range(1, limit + 1):
            prefix[num] = prefix[num - 1]

            if prime[num]:
                prefix[num] = prefix[num] + 1

        result = []

        for query in queries:
            left = query[0]
            right = query[1]
            count = prefix[right] - prefix[left - 1]
            result.append(count)

        return result
```

**Time Complexity:** O(limit log log limit + q) for limit >= 3

**Space Complexity:** O(limit) auxiliary, O(q) output

**Recognize the pattern:** Sieve marking is unchanged. Add a prefix-count loop, then subtract prefix[left - 1] from prefix[right]. Here q is number of queries and limit is the maximum right endpoint.

### 8. Smallest Prime Factor (SPF) — GFG

```text
Build an array spf for integers from 0 through n, where spf[num] is the smallest prime factor of num. Use spf[0] = 0 and spf[1] = 1 as sentinel values. The returned array is zero-indexed by the number itself.

Example 1:
Input: n = 20
Output: [0, 1, 2, 3, 2, 5, 2, 7, 2, 3, 2, 11, 2, 13, 2, 3, 2, 17, 2, 19, 2]

Example 2:
Input: n = 30
Output: [0, 1, 2, 3, 2, 5, 2, 7, 2, 3, 2, 11, 2, 13, 2, 3, 2, 17, 2, 19, 2, 3, 2, 23, 2, 5, 2, 3, 2, 29, 2]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/least-prime-factor-of-numbers-till-n/)

**Pattern:** Modified sieve

**Approach:** Trial division finds the first divisor of each number, but repeats work. Initialize spf[num] to num; whenever we reach a prime, update its multiples only if no smaller prime has already marked them.

#### Straightforward approach

```python
class Solution:
    def smallestPrimeFactors(self, n):
        spf = [0] * (n + 1)

        for num in range(1, n + 1):
            spf[num] = num
            divisor = 2

            while divisor * divisor <= num:
                if num % divisor == 0:
                    spf[num] = divisor
                    break

                divisor = divisor + 1

        return spf
```

**Time Complexity:** O(n sqrt(n)) worst case

**Space Complexity:** O(n) returned array, O(1) auxiliary

#### Optimized approach

```python
class Solution:
    def smallestPrimeFactors(self, n):
        limit = n
        spf = [0] * (limit + 1)

        for num in range(1, limit + 1):
            spf[num] = num

        num = 2

        while num * num <= limit:
            if spf[num] == num:
                for multiple in range(num * num, limit + 1, num):
                    if spf[multiple] == multiple:
                        spf[multiple] = num

            num = num + 1

        return spf
```

**Time Complexity:** O(n log log n) for n >= 3

**Space Complexity:** O(n) returned array, O(1) auxiliary

**Recognize the pattern:** Same outer loop and multiple-marking loop as Sieve. Instead of setting prime[multiple] to False, store the first divisor. Repeatedly divide num by spf[num] to factorize later queries in O(log num) divisions.

## Additional Problems

### 9. Plus One — 66

```text
An array of digits represents a non-negative integer, with the most significant digit first and no unnecessary leading zeros. Add one to the integer and return its updated digits in the same order.

Example 1:
Input: digits = [3, 4, 1, 5, 9, 2, 6, 5, 3, 5, 9, 9]
Output: [3, 4, 1, 5, 9, 2, 6, 5, 3, 6, 0, 0]

Example 2:
Input: digits = [9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9]
Output: [1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

[LeetCode](https://leetcode.com/problems/plus-one/)

**Pattern:** Digit manipulation

**Approach:** A straightforward idea is to reconstruct the entire number, add one, then extract its digits again. That requires large integers and a new array; instead, add the carry directly to the existing digit array.

#### Straightforward approach

```python
class Solution:
    def plusOne(self, digits):

```

**Time Complexity:** O(d) digit operations, not counting arbitrary-size integer arithmetic

**Space Complexity:** O(d) for the reconstructed integer / digit array

#### Optimized approach

```python
class Solution:
    def plusOne(self, digits):
        carry = 1

        for i in range(len(digits) - 1, -1, -1):
            num = digits[i] + carry
            digit = num % 10
            carry = num // 10
            digits[i] = digit

            if carry == 0:
                return digits

        result = [1]
        result.extend(digits)

        return result
```

**Time Complexity:** O(d) worst case

**Space Complexity:** O(1) auxiliary, excluding the returned array; O(d) if a new array is needed

**Recognize the pattern:** % 10 keeps the last digit; // 10 gives the carry. Reverse Integer extracts digits with the same operations.

### 10. Reverse Integer — 7

```text
Reverse the decimal digits of a signed 32-bit integer, keeping its sign. If the reversed result falls outside the signed 32-bit range [-2147483648, 2147483647], return 0. Assume the environment cannot store 64-bit integers.

Example 1:
Input: x = 123456789
Output: 987654321

Example 2:
Input: x = -123456780
Output: -87654321

Example 3:
Input: x = 1534236469
Output: 0
```

[LeetCode](https://leetcode.com/problems/reverse-integer/)

**Pattern:** Digit manipulation

**Approach:** The direct arithmetic approach reads the digits from right to left and builds the reversed number. A string-based approach is possible, but the arithmetic loop is more reusable and avoids a string allocation. Check overflow before multiplying.

#### Direct solution

```python
class Solution:
    def reverse(self, x):

```

**Time Complexity:** O(d)
**Space Complexity:** O(1)

**Recognize the pattern:** The three core lines are extract digit, update result, remove digit. The only special lines handle sign and overflow. A reversed magnitude of 2147483648 cannot come from a valid 32-bit input, so the positive limit is safe for both signs; INT_MIN itself reverses out of range.

### 11. Palindrome Number — 9

```text
Determine whether an integer reads the same in decimal from left to right and from right to left. Return true if it does or false otherwise. Negative integers are not palindromes.

Example 1:
Input: x = 123454321
Output: true

Example 2:
Input: x = 123456789
Output: false
```

[LeetCode](https://leetcode.com/problems/palindrome-number/)

**Pattern:** Digit manipulation

**Approach:** Reverse the entire number and compare it with the original. A string comparison also works but needs additional storage. The arithmetic approach takes the same asymptotic time as reversing only half the digits, and deliberately mirrors Reverse Integer.

#### Direct solution

```python
class Solution:
    def isPalindrome(self, x):

```

**Time Complexity:** O(d)

**Space Complexity:** O(1) auxiliary under the usual fixed-width interview model

**Recognize the pattern:** Same three lines as Reverse Integer. Only the final action changes: compare rather than return the reversed number. Python can hold the full reversed number.

### 12. Happy Number — 202

```text
Starting with a positive integer n, replace it with the sum of the squares of its decimal digits. Repeat until the value is 1 or a previous value repeats. Return whether the process reaches 1.

Example 1:
Input: n = 1900000000
Output: true

Example 2:
Input: n = 1000000001
Output: false
```

[LeetCode](https://leetcode.com/problems/happy-number/)

**Pattern:** Digit manipulation

**Approach:** Repeatedly sum the squared digits. A loop that only stops at 1 can run forever, so track previously visited values in a set. This is the simplest efficient cycle detection method.

#### Direct solution

```python
class Solution:
    def isHappy(self, n):

```

**Time Complexity:** O(sum of digit counts across visited numbers); O(log n) for the usual bounded digit process

**Space Complexity:** O(k) for k distinct visited values

**Recognize the pattern:** Digit extraction is identical to Reverse Integer. Only result = result + digit _ digit replaces result = result _ 10 + digit. The outer loop repeats the operation and the set detects cycles.

### 13. Sqrt(x) — 69

```text
Given a non-negative integer x, compute the integer part of its square root (round down). Do not use built-in exponentiation or square-root functions.

Example 1:
Input: x = 123456789
Output: 11111

Example 2:
Input: x = 2147483647
Output: 46340
```

[LeetCode](https://leetcode.com/problems/sqrtx/)

**Pattern:** Binary search

**Approach:** Try consecutive numbers until their squares exceed x. The candidate values are ordered, so binary search can eliminate half of the remaining range instead.

#### Straightforward approach

```python
class Solution:
    def mySqrt(self, x):

```

**Time Complexity:** O(sqrt(x) + 1)

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def mySqrt(self, x):
        left = 0
        right = x
        result = 0

        while left <= right:
            mid = left + (right - left) // 2
            value = mid * mid

            if value <= x:
                result = mid
                left = mid + 1
            else:
                right = mid - 1

        return result
```

**Time Complexity:** O(log(x + 1)) for x >= 1; O(1) for x = 0

**Space Complexity:** O(1)

**Recognize the pattern:** Standard binary search: maintain left, right, mid and the last valid result. Unlike exact search, keep the best valid answer even when mid squared is less than x.

### 14. Count Primes — 204

```text
Given a non-negative integer n, return how many prime numbers are strictly smaller than n. A prime is an integer greater than one with exactly two positive divisors.

Example 1:
Input: n = 101
Output: 25

Example 2:
Input: n = 1000
Output: 168
```

[LeetCode](https://leetcode.com/problems/count-primes/)

**Pattern:** Prime numbers

**Approach:** Check every number below n for divisibility, then count the primes. Replace individual checks with the sieve. Let limit = n - 1 so the sieve itself stays exactly the same as in the previous problem.

#### Straightforward approach

```python
class Solution:
    def countPrimes(self, n):

```

**Time Complexity:** O(n sqrt(n)) worst-case upper bound

**Space Complexity:** O(1)

#### Optimized approach

```python
class Solution:
    def countPrimes(self, n):
        limit = n - 1

        if limit < 2:
            return 0

        prime = [True] * (limit + 1)
        prime[0] = False
        prime[1] = False

        num = 2

        while num * num <= limit:
            if prime[num]:
                for multiple in range(num * num, limit + 1, num):
                    prime[multiple] = False

            num = num + 1

        count = 0

        for num in range(2, limit + 1):
            if prime[num]:
                count = count + 1

        return count
```

**Time Complexity:** O(n log log n) for n >= 3

**Space Complexity:** O(n)

**Recognize the pattern:** The marking loop and initialization are identical to Sieve. Only the limit and output operation change: count = count + 1 instead of append.

### 15. Factorial Trailing Zeroes — 172

```text
For a non-negative integer n, determine how many zero digits appear consecutively at the end of n factorial (n!). The factorial of zero is 1.

Example 1:
Input: n = 125
Output: 31

Example 2:
Input: n = 1000
Output: 249
```

[LeetCode](https://leetcode.com/problems/factorial-trailing-zeroes/)

**Pattern:** Factor counting

**Approach:** The literal approach calculates n! and counts zero digits at the end, but n! becomes enormous. Each trailing zero comes from a factor of 10, made of 2 and 5. There are more factors of 2, so count every factor of 5, including extra factors in multiples of 25, 125, and so on.

#### Straightforward approach

```python
class Solution:
    def trailingZeroes(self, n):

```

**Time Complexity:** O(n) multiplication operations, but arithmetic on a factorial is not constant time

**Space Complexity:** O(n log n) bits for the factorial

#### Optimized approach

```python
class Solution:
    def trailingZeroes(self, n):
        num = n
        count = 0

        while num >= 5:
            num = num // 5
            count = count + num

        return count
```

**Time Complexity:** O(log(n + 1))

**Space Complexity:** O(1)

**Recognize the pattern:** Like binary exponentiation, repeatedly divide the remaining number. Here divide by 5 and accumulate the quotient, rather than inspecting an exponent bit.

### 16. Pascal's Triangle — 118

```text
Return the first numRows rows of Pascal's triangle. The boundaries of each row are 1; each interior entry is the sum of the two entries above it.

Example 1:
Input: numRows = 8
Output: [[1], [1, 1], [1, 2, 1], [1, 3, 3, 1], [1, 4, 6, 4, 1], [1, 5, 10, 10, 5, 1], [1, 6, 15, 20, 15, 6, 1], [1, 7, 21, 35, 35, 21, 7, 1]]

Example 2:
Input: numRows = 6
Output: [[1], [1, 1], [1, 2, 1], [1, 3, 3, 1], [1, 4, 6, 4, 1], [1, 5, 10, 10, 5, 1]]
```

[LeetCode](https://leetcode.com/problems/pascals-triangle/)

**Pattern:** Combinatorics / row construction

**Approach:** Build one row at a time using the immediately previous row. Every row begins and ends with 1. The interior values are sums of adjacent entries from the previous row. Generating all requested entries is already optimal.

#### Direct solution

```python
class Solution:
    def generate(self, numRows):

```

**Time Complexity:** O(numRows²)
**Space Complexity:** O(numRows²) output; O(1) auxiliary excluding the output

**Recognize the pattern:** Build result row by row. Pascal's Triangle II asks for just one row, so the same rule can be used without saving all preceding rows.

### 17. Fizz Buzz — 412

```text
For each integer from 1 through n, return "FizzBuzz" for multiples of both 3 and 5, "Fizz" for multiples of 3, "Buzz" for multiples of 5, and the integer as a string otherwise. Preserve the original order.

Example 1:
Input: n = 30
Output: ["1", "2", "Fizz", "4", "Buzz", "Fizz", "7", "8", "Fizz", "Buzz", "11", "Fizz", "13", "14", "FizzBuzz", "16", "17", "Fizz", "19", "Buzz", "Fizz", "22", "23", "Fizz", "Buzz", "26", "Fizz", "28", "29", "FizzBuzz"]

Example 2:
Input: n = 16
Output: ["1", "2", "Fizz", "4", "Buzz", "Fizz", "7", "8", "Fizz", "Buzz", "11", "Fizz", "13", "14", "FizzBuzz", "16"]
```

[LeetCode](https://leetcode.com/problems/fizz-buzz/)

**Pattern:** Divisibility

```python

```

**Time Complexity:**
**Space Complexity:**

### 18. Add Digits — 258

```text
For a non-negative decimal integer num, repeatedly sum its digits until the result is a single digit. Return that digit.

Example 1:
Input: num = 987654321
Output: 9

Example 2:
Input: num = 2147483647
Output: 1
```

[LeetCode](https://leetcode.com/problems/add-digits/)

**Pattern:** Digit manipulation

```python

```

**Time Complexity:**

**Space Complexity:**

### 19. Excel Sheet Column Number — 171

```text
An Excel column heading uses uppercase letters in the sequence A through Z, AA through AZ, BA, and so on. Convert the given heading columnTitle to its one-based column number.

Example 1:
Input: columnTitle = "ABCDEF"
Output: 12850896

Example 2:
Input: columnTitle = "FXSHRXW"
Output: 2147483647
```

[LeetCode](https://leetcode.com/problems/excel-sheet-column-number/)

**Pattern:** Number conversion

```python

```

**Time Complexity:**

**Space Complexity:**

### 20. Excel Sheet Column Title — 168

```text
Convert a positive one-based column number to its corresponding Excel column letters, where 1 is A, 26 is Z, 27 is AA, and so on.

Example 1:
Input: columnNumber = 123456789
Output: "JJDDJA"

Example 2:
Input: columnNumber = 2147483647
Output: "FXSHRXW"
```

[LeetCode](https://leetcode.com/problems/excel-sheet-column-title/)

**Pattern:** Number system conversion

```python

```

**Time Complexity:**

**Space Complexity:**

### 21. Integer to Roman — 12

```text
Convert an integer from 1 through 3999 into its standard Roman numeral form. Use the symbols I=1, V=5, X=10, L=50, C=100, D=500, M=1000 and standard subtractive pairs IV, IX, XL, XC, CD, CM.

Example 1:
Input: num = 3888
Output: "MMMDCCCLXXXVIII"

Example 2:
Input: num = 2949
Output: "MMCMXLIX"
```

[LeetCode](https://leetcode.com/problems/integer-to-roman/)

**Pattern:** Symbol conversion

```python

```

**Time Complexity:**

**Space Complexity:**

### 22. Roman to Integer — 13

```text
Convert a valid Roman numeral string s into its integer value. The symbols I, V, X, L, C, D and M have respective values 1, 5, 10, 50, 100, 500 and 1000. Account for standard subtractive pairs IV, IX, XL, XC, CD and CM.

Example 1:
Input: s = "MMMDCCCLXXXVIII"
Output: 3888

Example 2:
Input: s = "MMCMXLIX"
Output: 2949
```

[LeetCode](https://leetcode.com/problems/roman-to-integer/)

**Pattern:** Symbol conversion

```python

```

**Time Complexity:**

**Space Complexity:**

### 23. Find Greatest Common Divisor of Array — 1979

```text
Given a nonempty array of positive integers nums, return the greatest common divisor of its smallest and largest values.

Example 1:
Input: nums = [84, 96, 126, 140, 168, 196, 210, 252, 294, 420]
Output: 84

Example 2:
Input: nums = [35, 48, 72, 81, 101, 125, 144, 216, 350, 999]
Output: 1
```

[LeetCode](https://leetcode.com/problems/find-greatest-common-divisor-of-array/)

**Pattern:** Euclidean algorithm

```python

```

**Time Complexity:**

**Space Complexity:**

### 24. Four Divisors — 1390

```text
For every positive integer in nums, find its positive divisors. If it has exactly four, include their sum in the total. Return the combined sum.

Example 1:
Input: nums = [21, 10, 8, 27, 16, 35, 49, 22]
Output: 189

Example 2:
Input: nums = [6, 14, 15, 25, 36, 81, 125, 121]
Output: 216
```

[LeetCode](https://leetcode.com/problems/four-divisors/)

**Pattern:** Prime factorization

```python

```

**Time Complexity:**

**Space Complexity:**

### 25. Segmented Sieve — GFG

```text
Given inclusive bounds low and high, return all primes in that interval in increasing order without allocating a sieve from 0 to high when the interval is narrow.

Example 1:
Input: low = 100, high = 160
Output: [101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157]

Example 2:
Input: low = 1000, high = 1050
Output: [1009, 1013, 1019, 1021, 1031, 1033, 1039, 1049]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/segmented-sieve-print-primes-in-a-range/)

**Pattern:** Advanced sieve

```python

```

**Time Complexity:**

**Space Complexity:**

### 26. Super Pow — 372

```text
Given an integer a and an array b of decimal digits representing a non-negative exponent, compute a raised to that exponent modulo 1337.

Example 1:
Input: a = 12345, b = [1, 2, 3, 4, 5, 6, 7, 8]
Output: 1135

Example 2:
Input: a = 2147483647, b = [9, 8, 7, 6, 5, 4, 3, 2, 1]
Output: 1086
```

[LeetCode](https://leetcode.com/problems/super-pow/)

**Pattern:** Modular exponentiation

```python

```

**Time Complexity:**

**Space Complexity:**

### 27. Matrix Exponentiation — GFG

```text
Return the nth Fibonacci number modulo 1000000007 using 2 by 2 matrix exponentiation. Use F(0) = 0 and F(1) = 1.

Example 1:
Input: n = 50
Output: 586268941

Example 2:
Input: n = 100
Output: 687995182
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/matrix-exponentiation/)

**Pattern:** Binary exponentiation (matrix)

```python

```

**Time Complexity:**

**Space Complexity:**

### 28. Extended Euclidean Algorithm — GFG

```text
For positive integers a and b, return [gcd, x, y] such that a*x + b*y = gcd(a,b). Multiple valid coefficient pairs may exist; the outputs below are examples.

Example 1:
Input: a = 240, b = 46
Output: [2, -9, 47]

Example 2:
Input: a = 840, b = 360
Output: [120, 1, -2]
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/euclidean-algorithms-basic-and-extended/)

**Pattern:** Extended Euclidean algorithm

```python

```

**Time Complexity:**

**Space Complexity:**

### 29. Modular Inverse — GFG

```text
Given positive integers a and m, with m greater than one, return the smallest non-negative integer x satisfying (a * x) % m = 1. Return -1 if no inverse exists.

Example 1:
Input: a = 123, m = 1009
Output: 484

Example 2:
Input: a = 84, m = 126
Output: -1
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/multiplicative-inverse-under-modulo-m/)

**Pattern:** Extended Euclidean algorithm

```python

```

**Time Complexity:**

**Space Complexity:**

### 30. Pascal's Triangle II — 119

```text
Return only the zero-indexed row rowIndex of Pascal's triangle, preferably without storing the entire triangle.

Example 1:
Input: rowIndex = 10
Output: [1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1]

Example 2:
Input: rowIndex = 12
Output: [1, 12, 66, 220, 495, 792, 924, 792, 495, 220, 66, 12, 1]
```

[LeetCode](https://leetcode.com/problems/pascals-triangle-ii/)

**Pattern:** Combinatorics / row construction

```python

```

**Time Complexity:**

**Space Complexity:**

### 31. Permutation Sequence — 60

```text
The permutations of numbers 1 through n are sorted lexicographically. Return the kth permutation as a string, using one-based k. Here 1 <= n <= 9 and 1 <= k <= n!.

Example 1:
Input: n = 8, k = 12345
Output: "35184627"

Example 2:
Input: n = 9, k = 100000
Output: "358926471"
```

[LeetCode](https://leetcode.com/problems/permutation-sequence/)

**Pattern:** Combinatorics / factorial counting

```python

```

**Time Complexity:**

**Space Complexity:**

### 32. Catalan Numbers — GFG

```text
Find the nth Catalan number C(n), where C(0) is 1. Return the exact integer, without applying a modulus.

Example 1:
Input: n = 10
Output: 16796

Example 2:
Input: n = 15
Output: 9694845
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/program-nth-catalan-number/)

**Pattern:** Combinatorics

```python

```

**Time Complexity:**

**Space Complexity:**

### 33. Inclusion-Exclusion Principle — GFG

```text
Given a list arr of distinct primes and a positive integer m, count integers from 1 through m that are divisible by at least one of the primes. Count each qualifying integer once.

Example 1:
Input: arr = [2, 3, 5, 7, 11, 13], m = 1000
Output: 810

Example 2:
Input: arr = [3, 5, 7, 11, 17], m = 5000
Output: 3045
```

[GeeksforGeeks](https://www.geeksforgeeks.org/dsa/inclusion-exclusion-principle-and-programming-applications/)

**Pattern:** Set counting

```python

```

**Time Complexity:**

**Space Complexity:**

### 34. Linked List Random Node (Reservoir Sampling) — 382

```text
Given a nonempty singly linked list, initialize a Solution instance that returns a node value uniformly at random on each getRandom() call. Each example represents repeated calls after initialization. Outputs are illustrative, not fixed.

Example 1:
Input: head = [11, 24, 37, 42, 55, 68, 79, 83, 96, 101]; calls = 3
Output: One possible result: [37, 101, 24]

Example 2:
Input: head = [6, 12, 18, 24, 30, 36, 42, 48]; calls = 3
Output: One possible result: [48, 6, 48]
```

[LeetCode](https://leetcode.com/problems/linked-list-random-node/)

**Pattern:** Reservoir sampling

```python

```

**Time Complexity:**

**Space Complexity:**

### 35. Shuffle an Array (Fisher-Yates Shuffle) — 384

```text
Design a Solution class with reset() to restore the original ordering and shuffle() to return a uniformly random permutation. The example results are possible outputs; other permutations are valid.

Example 1:
Input: nums = [11, 22, 33, 44, 55, 66, 77, 88, 99, 100]; calls = ["shuffle", "reset"]
Output: One possible result: [[44, 11, 99, 66, 22, 100, 88, 33, 55, 77], [11, 22, 33, 44, 55, 66, 77, 88, 99, 100]]

Example 2:
Input: nums = [9, 8, 7, 6, 5, 4, 3, 2]; calls = ["shuffle", "reset"]
Output: One possible result: [[4, 8, 2, 5, 6, 9, 3, 7], [9, 8, 7, 6, 5, 4, 3, 2]]
```

[LeetCode](https://leetcode.com/problems/shuffle-an-array/)

**Pattern:** Fisher-Yates shuffle

```python

```

**Time Complexity:**

**Space Complexity:**

### 36. Max Points on a Line — 149

```text
Given a nonempty array of distinct points [x, y] on a two-dimensional plane, return the largest number that can lie on one straight line.

Example 1:
Input: points = [[-4, -7], [-3, -5], [-2, -3], [-1, -1], [0, 1], [1, 3], [2, 5], [3, 7], [4, 9], [5, 11], [2, 0], [4, 0], [5, 0], [6, 0]]
Output: 10

Example 2:
Input: points = [[7, -5], [7, -3], [7, -1], [7, 0], [7, 2], [7, 4], [7, 6], [7, 9], [-1, 1], [0, 0], [1, -1], [2, -2], [3, -3]]
Output: 8
```

[LeetCode](https://leetcode.com/problems/max-points-on-a-line/)

**Pattern:** Geometry and GCD / HashMap

```python

```

**Time Complexity:**

**Space Complexity:**
