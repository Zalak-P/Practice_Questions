# Mathematics and Number Theory — Python

- Read the straightforward approach first. If it is already efficient, there is only one solution; otherwise, compare the two code blocks line by line.
- `num` is the current number, `digit` is the extracted digit or numeric symbol value, `result` is the answer being built, and `count` is a running count.
- `digit = num % 10` extracts the last digit. `num = num // 10` removes it. `result = result * 10 + digit` builds a reversed number.
- `left`, `right`, and `mid` are used for binary search. `a`, `b`, and `remainder` are used in Euclid's GCD loop.
- The solutions use ordinary Python loops, conditionals, and explicit assignments. Each code block is an independent `Solution` class; submit only the intended version for that question.
- Complexity uses the conventional interview model for arithmetic unless otherwise stated. `d` is the number of digits, symbols or characters being processed. Output space is distinguished from auxiliary space where useful.

### 1. Fizz Buzz — 412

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

**Approach:** Check the combined condition before checking the individual conditions. The direct loop is already optimal because all n answers must be returned.

#### Direct solution

```python
class Solution:
    def fizzBuzz(self, n):
        result = []

        for num in range(1, n + 1):
            if num % 3 == 0 and num % 5 == 0:
                result.append("FizzBuzz")
            elif num % 3 == 0:
                result.append("Fizz")
            elif num % 5 == 0:
                result.append("Buzz")
            else:
                result.append(str(num))

        return result
```

**Time Complexity:** O(n) output items

**Space Complexity:** O(1) auxiliary; O(n) output

**Recognize the pattern:** Check the most specific condition first. The modulo test will also appear in GCD and factor counting.

### 2. Plus One — 66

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
        num = 0

        for digit in digits:
            num = num * 10 + digit

        num = num + 1
        result = []

        while num > 0:
            digit = num % 10
            result.append(digit)
            num = num // 10

        result.reverse()
        return result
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

### 3. Reverse Integer — 7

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
        if x == -2147483648:
            return 0

        sign = 1
        num = x

        if num < 0:
            sign = -1
            num = -num

        result = 0
        limit = 2147483647

        while num > 0:
            digit = num % 10

            if result > (limit - digit) // 10:
                return 0

            result = result * 10 + digit
            num = num // 10

        return sign * result
```

**Time Complexity:** O(d)

**Space Complexity:** O(1)

**Recognize the pattern:** The three core lines are extract digit, update result, remove digit. The only special lines handle sign and overflow. A reversed magnitude of 2147483648 cannot come from a valid 32-bit input, so the positive limit is safe for both signs; INT_MIN itself reverses out of range.

### 4. Palindrome Number — 9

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
        if x < 0:
            return False

        num = x
        result = 0

        while num > 0:
            digit = num % 10
            result = result * 10 + digit
            num = num // 10

        if result == x:
            return True

        return False
```

**Time Complexity:** O(d)

**Space Complexity:** O(1) auxiliary under the usual fixed-width interview model

**Recognize the pattern:** Same three lines as Reverse Integer. Only the final action changes: compare rather than return the reversed number. Python can hold the full reversed number.

### 5. Happy Number — 202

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
        seen = set()
        num = n

        while num != 1:
            if num in seen:
                return False

            seen.add(num)
            result = 0

            while num > 0:
                digit = num % 10
                result = result + digit * digit
                num = num // 10

            num = result

        return True
```

**Time Complexity:** O(sum of digit counts across visited numbers); O(log n) for the usual bounded digit process

**Space Complexity:** O(k) for k distinct visited values

**Recognize the pattern:** Digit extraction is identical to Reverse Integer. Only result = result + digit * digit replaces result = result * 10 + digit. The outer loop repeats the operation and the set detects cycles.

### 6. Excel Sheet Column Number — 171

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

**Approach:** One pass builds a number using base 26. This is already the direct optimal approach; the letters have values 1 through 26 rather than 0 through 25.

#### Direct solution

```python
class Solution:
    def titleToNumber(self, columnTitle):
        result = 0

        for char in columnTitle:
            digit = ord(char) - ord("A") + 1
            result = result * 26 + digit

        return result
```

**Time Complexity:** O(d)

**Space Complexity:** O(1) auxiliary under the usual fixed-width interview model

**Recognize the pattern:** Same number-building line as Reverse Integer, but multiply by 26 rather than 10. ord returns a character's numeric code; subtracting ord('A') and adding 1 maps A to 1.

### 7. Integer to Roman — 12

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

**Approach:** Start with the largest Roman value that fits. Include subtractive pairs as their own symbols so there is no need for separate cases. Repeated subtraction is bounded because standard Roman numerals have a small fixed range.

#### Direct solution

```python
class Solution:
    def intToRoman(self, num):
        values = [1000, 900, 500, 400, 100, 90, 50, 40,
                  10, 9, 5, 4, 1]
        symbols = ["M", "CM", "D", "CD", "C", "XC", "L", "XL",
                   "X", "IX", "V", "IV", "I"]

        result = ""

        for i in range(len(values)):
            value = values[i]
            symbol = symbols[i]

            while num >= value:
                result = result + symbol
                num = num - value

        return result
```

**Time Complexity:** O(1) for 1–3999

**Space Complexity:** O(1) for 1–3999

**Recognize the pattern:** Look up a value and a symbol, update result, then decrease the remaining number. Roman to Integer uses the inverse mapping.

### 8. Roman to Integer — 13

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

**Approach:** Walk through the symbols from left to right. Add the current symbol unless its value is smaller than the next symbol's value, in which case subtract it. This handles every valid subtractive pair in one pass.

#### Direct solution

```python
class Solution:
    def romanToInt(self, s):
        values = {
            "I": 1, "V": 5, "X": 10, "L": 50,
            "C": 100, "D": 500, "M": 1000
        }

        result = 0

        for i in range(len(s)):
            symbol = s[i]
            value = values[symbol]

            if i + 1 < len(s):
                next_symbol = s[i + 1]
                next_value = values[next_symbol]

                if value < next_value:
                    result = result - value
                else:
                    result = result + value
            else:
                result = result + value

        return result
```

**Time Complexity:** O(d) for d symbols (bounded by the Roman numeral range)

**Space Complexity:** O(1)

**Recognize the pattern:** Both Roman conversions use value, symbol and result. Here result accumulates a number instead of a string.

### 9. Sqrt(x) — 69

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
        num = 0
        result = 0

        while num * num <= x:
            result = num
            num = num + 1

        return result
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

### 10. Pow(x, n) — 50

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

### 11. Sieve of Eratosthenes — GFG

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

### 12. Count Primes — 204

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
        count = 0

        for num in range(2, n):
            is_prime = True
            divisor = 2

            while divisor * divisor <= num:
                if num % divisor == 0:
                    is_prime = False
                    break

                divisor = divisor + 1

            if is_prime:
                count = count + 1

        return count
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

### 13. GCD / LCM Basics — GFG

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

### 14. Factorial Trailing Zeroes — 172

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
        num = 1

        for i in range(2, n + 1):
            num = num * i

        count = 0

        while num % 10 == 0:
            count = count + 1
            num = num // 10

        return count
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

### 15. Max Points on a Line — 149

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

**Pattern:** Slope and GCD

**Approach:** For every pair, count the points on that line using cross multiplication (no floating-point slopes). This takes cubic time. Instead, choose one fixed point, normalize each slope with GCD, and count identical slopes in a dictionary. All points in the problem are distinct.

#### Straightforward approach

```python
class Solution:
    def maxPoints(self, points):
        n = len(points)

        if n <= 2:
            return n

        result = 2

        for i in range(n):
            x1 = points[i][0]
            y1 = points[i][1]

            for j in range(i + 1, n):
                x2 = points[j][0]
                y2 = points[j][1]
                dx = x2 - x1
                dy = y2 - y1
                count = 0

                for k in range(n):
                    x3 = points[k][0]
                    y3 = points[k][1]

                    if (y3 - y1) * dx == (x3 - x1) * dy:
                        count = count + 1

                if count > result:
                    result = count

        return result
```

**Time Complexity:** O(n³)

**Space Complexity:** O(1) auxiliary

#### Optimized approach

```python
class Solution:
    def maxPoints(self, points):
        n = len(points)

        if n <= 2:
            return n

        result = 1

        for i in range(n):
            x1 = points[i][0]
            y1 = points[i][1]
            counts = {}

            for j in range(i + 1, n):
                x2 = points[j][0]
                y2 = points[j][1]
                dx = x2 - x1
                dy = y2 - y1

                a = abs(dx)
                b = abs(dy)

                # Same Euclidean algorithm as GCD / LCM.
                while b != 0:
                    remainder = a % b
                    a = b
                    b = remainder

                gcd = a
                dx = dx // gcd
                dy = dy // gcd

                # Give opposite directions the same slope key.
                if dx < 0:
                    dx = -dx
                    dy = -dy
                elif dx == 0:
                    dy = 1

                slope = (dy, dx)

                if slope not in counts:
                    counts[slope] = 0

                counts[slope] = counts[slope] + 1
                count = counts[slope] + 1

                if count > result:
                    result = count

        return result
```

**Time Complexity:** O(n² log C), where C bounds coordinate differences; O(n²) for fixed-size coordinates

**Space Complexity:** O(n)

**Recognize the pattern:** The remainder loop is exactly the same as GCD / LCM. The new logic is just slope normalization and counting with a dictionary.

