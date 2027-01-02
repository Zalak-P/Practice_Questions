# DSA master pattern table — company priorities

Original roadmap rearranged into the finalized learning order, retaining its **Pattern | Existing Problems | Missing Problems** structure. New recommendations are inserted only into the applicable Missing Problems cells (plus one new queue pattern).

**Updated study targets (unique LeetCode problems):** Google 306; Amazon 233; Apple 196; OpenAI 196. Shared foundation: 149; combined total: 375. Additional GFG/implementation study remains as tagged. These are preparation recommendations, not verified company question frequencies. Prior count and priorities in the original transcript are historical. Link audit (Dec 31, 2026): every LeetCode link points to its individual problem page, matched to its numeric ID; GFG links point to individually identified practice pages or clearly labeled tutorials. No platform-only search links remain. See the link audit at the end for exceptions and exercise variants. 🔒 indicates a premium problem.

**[NEW]** = newly added company-oriented recommendation. For premium exercises, practice the concept independently if you do not have access.

**Why the six additions?** Log sorting and user-event aggregation for business data workflows; robot navigation for unknown-grid DFS; web crawling for graph/practical engineering; multithreaded crawling and a bounded blocking queue for concurrency practice. Concurrency additions are most relevant to roles testing concurrent software.

## Company priority tags
[CORE] = shared foundation for Google, Amazon, Apple, OpenAI (do once; already-completed problems only need revision).

[ADD: Google, Amazon, Apple, OpenAI] = additional practice only for the named company or companies; defer for all others.

[STUDY: ALL] / [STUDY: Google] = understand or implement the algorithm once, not another LeetCode problem.

[DEFER: ALL] = remove from active preparation for now, not a guarantee it will never be asked.

[REPEAT] = same extracted problem appears elsewhere in the master roadmap; do not count or solve it again merely because it is in another pattern.

Existing/Missing headings, patterns, problem wording, positions within each topic and original progress marks are preserved. Only master pattern tables are tagged. Older priority lists are retained for reference; use the company tags instead. Historical conversation-order notes and counts retain their original numbering in the appendix.

Targets: 149 shared LC problems; Google 306, Amazon 233, Apple 196, OpenAI 196 (inclusive of shared foundation); 375 unique LC across all four. These are study recommendations, not official interview quotas. GFG/algorithm-study entries are additional; differently named equivalents may remain. Unidentified references are unchanged.

## Final learning order

| Phase | Sections | Topics |
| --- | --- | --- |
| 1. Fundamentals and Array Patterns | 1–10 | 1. Mathematics, 2. Sorting Algorithms, 3. Arrays, 4. Two Pointers, 5. Bit Manipulation, 6. Hashing — HashMap and HashSet, 7. Prefix and Suffix Sum, 8. Strings, 9. Sliding Window, 10. Binary Search |
| 2. Optimization Techniques | 11–12 | 11. Intervals, 12. Greedy Algorithms |
| 3. Linear Data Structures, Heap and Recursion | 13–18 | 13. Linked List, 14. Stack, 15. Queue and Deque, 16. Monotonic Stack and Queue, 17. Heap and Priority Queue, 18. Recursion |
| 4. Nonlinear Data Structures | 19–22 | 19. Matrix, 20. Binary Tree, 21. Binary Search Tree (BST), 22. Trie (Prefix Tree) |
| 5. Advanced Algorithms | 23–26 | 23. Backtracking, 24. Graphs, 25. Disjoint Set Union (DSU) — Union Find, 26. Dynamic Programming (DP) |
| 6. Advanced Data Structures and Design | 27–28 | 27. Advanced Data Structures, 28. Design Problems |

## 1. Mathematics ✅


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Digit Extraction | — | Count Digits ([GFG](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1)) [DEFER: ALL]<br>Reverse Integer ([LC 7](https://leetcode.com/problems/reverse-integer/)) [ADD: Apple]<br>Palindrome Number ([LC 9](https://leetcode.com/problems/palindrome-number/)) [ADD: Apple]<br>Armstrong Number ([GFG](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1) — 3-digit version) [DEFER: ALL] |
| GCD and LCM | Euclidean Algorithm ([GFG](https://www.geeksforgeeks.org/problems/gcd-of-two-numbers3459/1) — GCD exercise; apply Euclid's algorithm) [STUDY: ALL] | Find GCD of Array ([LC 1979](https://leetcode.com/problems/find-greatest-common-divisor-of-array/)) [DEFER: ALL] |
| Divisor Enumeration | Print All Divisors ([GFG](https://www.geeksforgeeks.org/problems/all-divisors-of-a-number/1)) [DEFER: ALL] | Perfect Number ([LC 507](https://leetcode.com/problems/perfect-number/)) [DEFER: ALL] |
| Prime Numbers | Check Prime ([GFG](https://www.geeksforgeeks.org/problems/prime-number2314/1)) [DEFER: ALL]<br>Print All Prime Factors ([GFG](https://www.geeksforgeeks.org/problems/prime-factorization/1)) [DEFER: ALL] | — |
| Sieve of Eratosthenes | Sieve ([GFG](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1)) [DEFER: ALL]<br>Count Primes in Range ([GFG tutorial](https://www.geeksforgeeks.org/dsa/count-primes-ranges/) — no standalone practice link verified) [DEFER: ALL]<br>Smallest Prime Factor ([GFG](https://www.geeksforgeeks.org/problems/least-prime-factor5216/1)) [DEFER: ALL] | Count Primes ([LC 204](https://leetcode.com/problems/count-primes/)) [DEFER: ALL] |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problems/powx-n/)) [CORE] | Modular Exponentiation ([GFG](https://www.geeksforgeeks.org/problems/modular-exponentiation-for-large-numbers5537/1)) [DEFER: ALL] |
| Mathematical Equations | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1)) [DEFER: ALL] | Missing Number ([LC 268](https://leetcode.com/problems/missing-number/)) [CORE] |
| Combinatorics | — | Pascal's Triangle I — Find Element ([GFG nCr](https://www.geeksforgeeks.org/problems/ncr1019/1) — equivalent nCr calculation) [DEFER: ALL]<br>Pascal's Triangle II — Generate Row ([LC 119](https://leetcode.com/problems/pascals-triangle-ii/)) [DEFER: ALL]<br>Pascal's Triangle III — Generate Triangle ([LC 118](https://leetcode.com/problems/pascals-triangle/)) [DEFER: ALL] |
| Factorials | — | Factorial Trailing Zeroes ([LC 172](https://leetcode.com/problems/factorial-trailing-zeroes/)) [DEFER: ALL] |
| Integer Division | Divide Two Integers ([LC 29](https://leetcode.com/problems/divide-two-integers/)) [DEFER: ALL] | — |
| Mathematical Roots | Sqrt(x) ([LC 69](https://leetcode.com/problems/sqrtx/)) [CORE]<br>Nth Root ([GFG](https://www.geeksforgeeks.org/problems/find-nth-root-of-m5843/1)) [DEFER: ALL] | — |
| Cycle Detection | — | Happy Number ([LC 202](https://leetcode.com/problems/happy-number/)) [DEFER: ALL] |
| Digital Root | — | Add Digits ([LC 258](https://leetcode.com/problems/add-digits/)) [DEFER: ALL] |
| Mathematical Geometry | — | Max Points on a Line ([LC 149](https://leetcode.com/problems/max-points-on-a-line/)) [ADD: Google] |

## 2. Sorting Algorithms


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Selection-based Sorting | Selection Sort ([GFG](https://www.geeksforgeeks.org/problems/selection-sort/1)) [DEFER: ALL] | — |
| Adjacent Swapping | — | Bubble Sort ([GFG](https://www.geeksforgeeks.org/problems/bubble-sort/1)) [DEFER: ALL] |
| Insertion-based Sorting | Insertion Sort ([GFG](https://www.geeksforgeeks.org/problems/insertion-sort/1)) [STUDY: ALL] | — |
| Divide and Conquer | Merge Sort ([GFG](https://www.geeksforgeeks.org/problems/merge-sort/1)) [STUDY: ALL] | Count Inversions ([GFG](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)) [STUDY: Google]<br>Reverse Pairs ([LC 493](https://leetcode.com/problems/reverse-pairs/)) [ADD: Google] |
| Partition-based Sorting | Quick Sort ([GFG](https://www.geeksforgeeks.org/problems/quick-sort/1)) [STUDY: ALL] | Quickselect — Kth Largest Element ([LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/)) [CORE] |
| Three-way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problems/sort-colors/)) [CORE] | — |
| Heap-based Sorting | Min Heap ([GFG](https://www.geeksforgeeks.org/problems/min-heap-implementation/1)) [STUDY: ALL]<br>Max Heap ([GFG](https://www.geeksforgeeks.org/problems/max-heap-implementation/1)) [DEFER: ALL] | Heap Sort ([GFG](https://www.geeksforgeeks.org/problems/heap-sort/1)) [DEFER: ALL] |
| Frequency-based Sorting | — | Counting Sort ([GFG](https://www.geeksforgeeks.org/problems/counting-sort/1)) [DEFER: ALL]<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problems/sort-characters-by-frequency/)) [DEFER: ALL] |
| Digit-based Sorting | — | Radix Sort ([GFG tutorial](https://www.geeksforgeeks.org/dsa/radix-sort/) — no standalone practice link verified) [DEFER: ALL] |
| Bucket-based Sorting | Top K Frequent Elements ([LC 347](https://leetcode.com/problems/top-k-frequent-elements/)) [CORE] | Bucket Sort ([GFG tutorial](https://www.geeksforgeeks.org/dsa/bucket-sort-in-python/) — no standalone practice link verified) [DEFER: ALL]<br>Maximum Gap ([LC 164](https://leetcode.com/problems/maximum-gap/)) [DEFER: ALL] |
| Cyclic Sort / Index Placement | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1)) [DEFER: ALL] [REPEAT] | Missing Number ([LC 268](https://leetcode.com/problems/missing-number/)) [CORE] [REPEAT]<br>Find All Disappeared Numbers ([LC 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/)) [DEFER: ALL]<br>Find All Duplicates ([LC 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/)) [DEFER: ALL]<br>First Missing Positive ([LC 41](https://leetcode.com/problems/first-missing-positive/)) [CORE] |
| Merging Sorted Collections | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problems/merge-two-sorted-lists/)) [CORE]<br>Merge K Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1)) [DEFER: ALL] | Merge Sorted Array ([LC 88](https://leetcode.com/problems/merge-sorted-array/)) [CORE]<br>Merge Without Extra Space ([GFG](https://www.geeksforgeeks.org/problems/merge-two-sorted-arrays-1587115620/1)) [DEFER: ALL] |
| Custom Comparator | — | Largest Number ([LC 179](https://leetcode.com/problems/largest-number/)) [DEFER: ALL]<br>Reorder Data in Log Files ([LC 937](https://leetcode.com/problems/reorder-data-in-log-files/)) [NEW] [ADD: Amazon, Apple] |

Sorting — Recommended Priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Count Inversions ([GFG](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1))<br>Reverse Pairs ([LC 493](https://leetcode.com/problems/reverse-pairs/))<br>Quickselect ([LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/))<br>Merge Sorted Array ([LC 88](https://leetcode.com/problems/merge-sorted-array/))<br>Merge Without Extra Space ([GFG](https://www.geeksforgeeks.org/problems/merge-two-sorted-arrays-1587115620/1))<br>First Missing Positive ([LC 41](https://leetcode.com/problems/first-missing-positive/)) |
| 🟡 Recommended | Bubble Sort ([GFG](https://www.geeksforgeeks.org/problems/bubble-sort/1))<br>Heap Sort ([GFG](https://www.geeksforgeeks.org/problems/heap-sort/1))<br>Counting Sort ([GFG](https://www.geeksforgeeks.org/problems/counting-sort/1))<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problems/sort-characters-by-frequency/))<br>Find All Disappeared Numbers ([LC 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/))<br>Find All Duplicates ([LC 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/))<br>Largest Number ([LC 179](https://leetcode.com/problems/largest-number/)) |
| 🟢 Optional | Radix Sort ([GFG tutorial](https://www.geeksforgeeks.org/dsa/radix-sort/) — no standalone practice link verified)<br>Bucket Sort ([GFG tutorial](https://www.geeksforgeeks.org/dsa/bucket-sort-in-python/) — no standalone practice link verified)<br>Maximum Gap ([LC 164](https://leetcode.com/problems/maximum-gap/)) |

GFG tutorials are labeled explicitly when a dedicated practice page could not be verified.

## 3. Arrays


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Linear Traversal | — | Linear Search ([GFG](https://www.geeksforgeeks.org/problems/search-an-element-in-an-array-1587115621/1)) [DEFER: ALL] |
| Maximum Tracking | — | Largest Element ([GFG](https://www.geeksforgeeks.org/problems/largest-element-in-array4009/1)) [DEFER: ALL]<br>Second Largest Element ([GFG](https://www.geeksforgeeks.org/problems/second-largest3735/1)) [DEFER: ALL]<br>Third Maximum Number ([LC 414](https://leetcode.com/problems/third-maximum-number/)) [DEFER: ALL] |
| Consecutive Tracking | — | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problems/max-consecutive-ones/)) [DEFER: ALL] |
| Array Validation | — | Check if Array Is Sorted and Rotated ([LC 1752](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/)) [DEFER: ALL] |
| Reverse Traversal | — | Leaders in an Array ([GFG](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1)) [DEFER: ALL]<br>Replace Elements With Greatest Element on Right Side ([LC 1299](https://leetcode.com/problems/replace-elements-with-greatest-element-on-right-side/)) [DEFER: ALL] |
| Array Rotation | — | Left Rotate by One ([GFG, d=1](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1) — use d = 1) [DEFER: ALL]<br>Left Rotate by K ([GFG](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1)) [DEFER: ALL]<br>Right Rotate by K ([LC 189](https://leetcode.com/problems/rotate-array/)) [DEFER: ALL] |
| In-place Modification | — | Remove Element ([LC 27](https://leetcode.com/problems/remove-element/)) [DEFER: ALL]<br>Move Zeroes ([LC 283](https://leetcode.com/problems/move-zeroes/)) [CORE] |
| Duplicate Removal | — | Remove Duplicates I ([LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)) [ADD: Apple, OpenAI]<br>Remove Duplicates II ([LC 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)) [DEFER: ALL] |
| Sorted Array Operations | — | Union of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-with-distinct-elements/1)) [DEFER: ALL]<br>Intersection of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/intersection-of-two-sorted-array-1587115620/1)) [DEFER: ALL] |
| Missing and Repeating | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1)) [DEFER: ALL] [REPEAT] | Missing Number ([LC 268](https://leetcode.com/problems/missing-number/)) [CORE] [REPEAT]<br>Find the Duplicate Number ([LC 287](https://leetcode.com/problems/find-the-duplicate-number/)) [ADD: Google, Amazon] |
| Majority Voting | Majority Element I ([LC 169](https://leetcode.com/problems/majority-element/)) [ADD: Amazon] | Majority Element II ([LC 229](https://leetcode.com/problems/majority-element-ii/)) [DEFER: ALL] |
| Sign-based Rearrangement | — | Rearrange Array Elements by Sign ([LC 2149](https://leetcode.com/problems/rearrange-array-elements-by-sign/)) [DEFER: ALL] |
| K-Sum | Two Sum ([LC 1](https://leetcode.com/problems/two-sum/)) [CORE]<br>3Sum ([LC 15](https://leetcode.com/problems/3sum/)) [CORE] | Two Sum II ([LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)) [DEFER: ALL]<br>3Sum Closest ([LC 16](https://leetcode.com/problems/3sum-closest/)) [DEFER: ALL]<br>4Sum ([LC 18](https://leetcode.com/problems/4sum/)) [DEFER: ALL] |
| Three-way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problems/sort-colors/)) [CORE] [REPEAT] | Partition Array According to Given Pivot ([LC 2161](https://leetcode.com/problems/partition-array-according-to-given-pivot/)) [DEFER: ALL] |
| Kadane's Algorithm | Maximum Subarray ([LC 53](https://leetcode.com/problems/maximum-subarray/)) [CORE] | Maximum Product Subarray ([LC 152](https://leetcode.com/problems/maximum-product-subarray/)) [ADD: Google]<br>Maximum Sum Circular Subarray ([LC 918](https://leetcode.com/problems/maximum-sum-circular-subarray/)) [ADD: Google] |
| Minimum Tracking | Best Time to Buy and Sell Stock ([LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)) [CORE] | Maximum Difference Between Increasing Elements ([LC 2016](https://leetcode.com/problems/maximum-difference-between-increasing-elements/)) [DEFER: ALL] |
| Lexicographical Arrangement | Next Permutation ([LC 31](https://leetcode.com/problems/next-permutation/)) [CORE] | Previous Permutation With One Swap ([LC 1053](https://leetcode.com/problems/previous-permutation-with-one-swap/)) [DEFER: ALL] |
| Prefix and Suffix | Product of Array Except Self ([LC 238](https://leetcode.com/problems/product-of-array-except-self/)) [CORE] | Find Pivot Index ([LC 724](https://leetcode.com/problems/find-pivot-index/)) [DEFER: ALL] |
| Opposite Two Pointers | Container With Most Water ([LC 11](https://leetcode.com/problems/container-with-most-water/)) [CORE]<br>Trapping Rain Water ([LC 42](https://leetcode.com/problems/trapping-rain-water/)) [CORE] | — |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Rotate Array ([LC 189](https://leetcode.com/problems/rotate-array/))<br>Move Zeroes ([LC 283](https://leetcode.com/problems/move-zeroes/))<br>Remove Duplicates I ([LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/))<br>Remove Duplicates II ([LC 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/))<br>Find Duplicate Number ([LC 287](https://leetcode.com/problems/find-the-duplicate-number/))<br>Majority Element II ([LC 229](https://leetcode.com/problems/majority-element-ii/))<br>Two Sum II ([LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/))<br>3Sum Closest ([LC 16](https://leetcode.com/problems/3sum-closest/))<br>4Sum ([LC 18](https://leetcode.com/problems/4sum/))<br>Maximum Product Subarray ([LC 152](https://leetcode.com/problems/maximum-product-subarray/))<br>Maximum Sum Circular Subarray ([LC 918](https://leetcode.com/problems/maximum-sum-circular-subarray/)) |
| 🟡 Recommended | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problems/max-consecutive-ones/))<br>Leaders in Array ([GFG](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1))<br>Rearrange by Sign ([LC 2149](https://leetcode.com/problems/rearrange-array-elements-by-sign/))<br>Find Pivot Index ([LC 724](https://leetcode.com/problems/find-pivot-index/))<br>Check Sorted and Rotated ([LC 1752](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/))<br>Union ([GFG](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-with-distinct-elements/1))<br>Intersection ([GFG](https://www.geeksforgeeks.org/problems/intersection-of-two-sorted-array-1587115620/1)) |
| 🟢 Optional | Remaining foundational and repetitive variations, if you can already derive their solutions independently. |

Note: Problems already completed under Mathematics and Sorting can be skipped. We'll cover hashing, sliding window and prefix sum variations separately.

## 4. Two Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Opposite Direction — Reversal | Reverse String ([LC 344](https://leetcode.com/problems/reverse-string/)) [DEFER: ALL] [REPEAT]<br>Rotate Array ([LC 189](https://leetcode.com/problems/rotate-array/)) [DEFER: ALL] [REPEAT] | Reverse Vowels of a String ([LC 345](https://leetcode.com/problems/reverse-vowels-of-a-string/)) [DEFER: ALL]<br>Reverse Only Letters ([LC 917](https://leetcode.com/problems/reverse-only-letters/)) [DEFER: ALL] |
| Opposite Direction — Palindrome | Valid Palindrome ([LC 125](https://leetcode.com/problems/valid-palindrome/)) [CORE] [REPEAT]<br>Valid Palindrome II ([LC 680](https://leetcode.com/problems/valid-palindrome-ii/)) [ADD: Google, Apple] [REPEAT] | — |
| Opposite Direction — Target Sum | Two Sum II ([LC 167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)) [DEFER: ALL] [REPEAT] | Sum of Square Numbers ([LC 633](https://leetcode.com/problems/sum-of-square-numbers/)) [DEFER: ALL] |
| Fixed Element + Two Pointers | 3Sum ([LC 15](https://leetcode.com/problems/3sum/)) [CORE] [REPEAT]<br>3Sum Closest ([LC 16](https://leetcode.com/problems/3sum-closest/)) [DEFER: ALL] [REPEAT]<br>4Sum ([LC 18](https://leetcode.com/problems/4sum/)) [DEFER: ALL] [REPEAT] | 3Sum Smaller ([LC 259](https://leetcode.com/problems/3sum-smaller/)) 🔒 [DEFER: ALL]<br>Valid Triangle Number ([LC 611](https://leetcode.com/problems/valid-triangle-number/)) [DEFER: ALL] |
| Greedy Elimination | Container With Most Water ([LC 11](https://leetcode.com/problems/container-with-most-water/)) [CORE] [REPEAT] | Boats to Save People ([LC 881](https://leetcode.com/problems/boats-to-save-people/)) [ADD: Google, Amazon] |
| Boundary Tracking | Trapping Rain Water ([LC 42](https://leetcode.com/problems/trapping-rain-water/)) [CORE] [REPEAT] | — |
| Same Direction — Read and Write | Remove Element ([LC 27](https://leetcode.com/problems/remove-element/)) [DEFER: ALL] [REPEAT]<br>Move Zeroes ([LC 283](https://leetcode.com/problems/move-zeroes/)) [CORE] [REPEAT]<br>String Compression ([LC 443](https://leetcode.com/problems/string-compression/)) [ADD: Amazon, Apple, OpenAI] [REPEAT] | Duplicate Zeros ([LC 1089](https://leetcode.com/problems/duplicate-zeros/)) [DEFER: ALL] |
| Same Direction — Duplicate Removal | Remove Duplicates I ([LC 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)) [ADD: Apple, OpenAI] [REPEAT]<br>Remove Duplicates II ([LC 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)) [DEFER: ALL] [REPEAT] | — |
| Two Sorted Arrays | Merge Sorted Array ([LC 88](https://leetcode.com/problems/merge-sorted-array/)) [CORE] [REPEAT]<br>Union ([GFG](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-with-distinct-elements/1)) [DEFER: ALL] [REPEAT]<br>Intersection ([LC 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/)) [DEFER: ALL] [REPEAT] | Minimum Common Value ([LC 2540](https://leetcode.com/problems/minimum-common-value/)) [DEFER: ALL]<br>Interval List Intersections ([LC 986](https://leetcode.com/problems/interval-list-intersections/)) [ADD: Amazon] |
| Two Pointers + Sorting | — | Squares of a Sorted Array ([LC 977](https://leetcode.com/problems/squares-of-a-sorted-array/)) [ADD: Amazon, Apple]<br>Assign Cookies ([LC 455](https://leetcode.com/problems/assign-cookies/)) [DEFER: ALL] |
| Two Pointers — Subsequence | Is Subsequence ([LC 392](https://leetcode.com/problems/is-subsequence/)) [DEFER: ALL] [REPEAT] | Append Characters to String to Make Subsequence ([LC 2486](https://leetcode.com/problems/append-characters-to-string-to-make-subsequence/)) [DEFER: ALL] |
| Partitioning | Sort Colors ([LC 75](https://leetcode.com/problems/sort-colors/)) [CORE] [REPEAT]<br>Rearrange Array Elements by Sign ([LC 2149](https://leetcode.com/problems/rearrange-array-elements-by-sign/)) [DEFER: ALL] [REPEAT] | Sort Array by Parity ([LC 905](https://leetcode.com/problems/sort-array-by-parity/)) [DEFER: ALL]<br>Sort Array by Parity II ([LC 922](https://leetcode.com/problems/sort-array-by-parity-ii/)) [DEFER: ALL] |
| Backward Traversal | — | Backspace String Compare ([LC 844](https://leetcode.com/problems/backspace-string-compare/)) [ADD: Apple, OpenAI] |
| Fast and Slow Pointers — Floyd's Algorithm | Find Duplicate Number ([LC 287](https://leetcode.com/problems/find-the-duplicate-number/)) [ADD: Google, Amazon] [REPEAT]<br>Happy Number ([LC 202](https://leetcode.com/problems/happy-number/)) [DEFER: ALL] [REPEAT]<br>Linked List Cycle ([LC 141](https://leetcode.com/problems/linked-list-cycle/)) [CORE]<br>Linked List Cycle II ([LC 142](https://leetcode.com/problems/linked-list-cycle-ii/)) [ADD: Google, Amazon] | Middle of Linked List ([LC 876](https://leetcode.com/problems/middle-of-the-linked-list/)) [ADD: Apple]<br>Palindrome Linked List ([LC 234](https://leetcode.com/problems/palindrome-linked-list/)) [ADD: Google, Amazon, Apple] |
| Fixed Gap Pointers | Remove Nth Node From End ([LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)) [CORE] | Swapping Nodes in a Linked List ([LC 1721](https://leetcode.com/problems/swapping-nodes-in-a-linked-list/)) [DEFER: ALL] |
| Pointer Synchronization | Intersection of Two Linked Lists ([LC 160](https://leetcode.com/problems/intersection-of-two-linked-lists/)) [ADD: Amazon, Apple, OpenAI] | — |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Squares of a Sorted Array ([LC 977](https://leetcode.com/problems/squares-of-a-sorted-array/))<br>Valid Triangle Number ([LC 611](https://leetcode.com/problems/valid-triangle-number/))<br>Boats to Save People ([LC 881](https://leetcode.com/problems/boats-to-save-people/))<br>Interval List Intersections ([LC 986](https://leetcode.com/problems/interval-list-intersections/))<br>Backspace String Compare ([LC 844](https://leetcode.com/problems/backspace-string-compare/))<br>Middle of Linked List ([LC 876](https://leetcode.com/problems/middle-of-the-linked-list/))<br>Palindrome Linked List ([LC 234](https://leetcode.com/problems/palindrome-linked-list/)) |
| 🟡 Recommended | Reverse Vowels ([LC 345](https://leetcode.com/problems/reverse-vowels-of-a-string/))<br>Sum of Square Numbers ([LC 633](https://leetcode.com/problems/sum-of-square-numbers/))<br>Duplicate Zeros ([LC 1089](https://leetcode.com/problems/duplicate-zeros/))<br>Assign Cookies ([LC 455](https://leetcode.com/problems/assign-cookies/))<br>Sort Array by Parity II ([LC 922](https://leetcode.com/problems/sort-array-by-parity-ii/))<br>Append Characters to Make Subsequence ([LC 2486](https://leetcode.com/problems/append-characters-to-string-to-make-subsequence/)) |

Existing problems include those covered in our previous topic lists. You can skip repeating them if you've already mastered the two-pointer approach.

## 5. Bit Manipulation

### A. Bitwise Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Representation | One's and Two's Complement ([GFG tutorial](https://www.geeksforgeeks.org/dsa/1s-2s-complement-binary-number/) — no standalone practice link verified) [DEFER: ALL] | Convert a Number to Hexadecimal ([LC 405](https://leetcode.com/problems/convert-a-number-to-hexadecimal/)) [DEFER: ALL] |
| Check, Set and Clear Bits | — | Bit Manipulation ([GFG tutorial](https://www.geeksforgeeks.org/dsa/all-about-bit-manipulation/) — no standalone practice link verified) [DEFER: ALL] |
| Check Kth Bit | — | Check Whether Kth Bit Is Set ([GFG](https://www.geeksforgeeks.org/problems/check-whether-k-th-bit-is-set-or-not-1587115620/1)) [DEFER: ALL] |
| XOR Swapping | Swap Two Numbers Without Third Variable ([GFG](https://www.geeksforgeeks.org/problems/swap-the-numbers/1)) [DEFER: ALL] | — |
| Bit Reversal | Reverse Bits ([LC 190](https://leetcode.com/problems/reverse-bits/)) [ADD: Apple] | Binary Number With Alternating Bits ([LC 693](https://leetcode.com/problems/binary-number-with-alternating-bits/)) [DEFER: ALL] |
| Bit Complement | One's Complement ([GFG](https://www.geeksforgeeks.org/problems/ones-complement5928/1)) [DEFER: ALL] | Number Complement ([LC 476](https://leetcode.com/problems/number-complement/)) [DEFER: ALL]<br>Complement of Base 10 Integer ([LC 1009](https://leetcode.com/problems/complement-of-base-10-integer/)) [DEFER: ALL] |

### B. Set Bit Counting — Brian Kernighan's Algorithm


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Set Bits | Number of 1 Bits ([LC 191](https://leetcode.com/problems/number-of-1-bits/)) [CORE] | — |
| Check Single Set Bit | Power of Two ([LC 231](https://leetcode.com/problems/power-of-two/)) [CORE] | Power of Four ([LC 342](https://leetcode.com/problems/power-of-four/)) [DEFER: ALL] |
| Count Set Bits From 0 to N | Counting Bits ([LC 338](https://leetcode.com/problems/counting-bits/)) [CORE] | Count Total Set Bits ([GFG](https://www.geeksforgeeks.org/problems/count-total-set-bits-1587115620/1)) [DEFER: ALL] |
| XOR + Set Bit Count | Minimum Bit Flips to Convert Number ([LC 2220](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/)) [DEFER: ALL] | Hamming Distance ([LC 461](https://leetcode.com/problems/hamming-distance/)) — equivalent [ADD: Apple] |
| Pairwise Bit Contribution | — | Total Hamming Distance ([LC 477](https://leetcode.com/problems/total-hamming-distance/)) [DEFER: ALL] |
| Sorting by Set Bits | — | Sort Integers by Number of 1 Bits ([LC 1356](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits/)) [DEFER: ALL] |
| Prime Set Bit Count | — | Prime Number of Set Bits ([LC 762](https://leetcode.com/problems/prime-number-of-set-bits-in-binary-representation/)) [DEFER: ALL] |

### C. XOR Cancellation and Partitioning


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| XOR Cancellation | Single Number I ([LC 136](https://leetcode.com/problems/single-number/)) [CORE] [REPEAT] | — |
| XOR With Expected Sequence | Missing Number ([LC 268](https://leetcode.com/problems/missing-number/)) — Topic 1 [CORE] [REPEAT] | Find the Difference ([LC 389](https://leetcode.com/problems/find-the-difference/)) — Topic 8 [DEFER: ALL] [REPEAT] |
| Bit Counting Modulo Three | Single Number II ([LC 137](https://leetcode.com/problems/single-number-ii/)) [ADD: Google, OpenAI] | — |
| Rightmost Set Bit + Two Buckets | Single Number III ([LC 260](https://leetcode.com/problems/single-number-iii/)) [ADD: Google]<br>Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1)) [DEFER: ALL] [REPEAT] | — |
| XOR Decoding | — | Decode XORed Array ([LC 1720](https://leetcode.com/problems/decode-xored-array/)) [DEFER: ALL]<br>Decode XORed Permutation ([LC 1734](https://leetcode.com/problems/decode-xored-permutation/)) [DEFER: ALL] |
| XOR of All Pairings | — | Bitwise XOR of All Pairings ([LC 2425](https://leetcode.com/problems/bitwise-xor-of-all-pairings/)) [DEFER: ALL] |
| Circular XOR | — | Neighboring Bitwise XOR ([LC 2683](https://leetcode.com/problems/neighboring-bitwise-xor/)) [DEFER: ALL] |

### D. Range-Based Bit Manipulation


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| XOR Pattern — N Modulo 4 | XOR of Numbers in a Given Range ([GFG tutorial](https://www.geeksforgeeks.org/dsa/xor-of-all-the-elements-in-the-given-range-l-r/) — no standalone practice link verified) [DEFER: ALL] [REPEAT] | XOR Operation in an Array ([LC 1486](https://leetcode.com/problems/xor-operation-in-an-array/)) [DEFER: ALL] |
| Common Binary Prefix | Bitwise AND of Numbers Range ([LC 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/)) [ADD: Google] | — |
| Prefix XOR Queries | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problems/xor-queries-of-a-subarray/)) — Topic 7 [ADD: Google] [REPEAT] | — |
| Prefix XOR Reconstruction | Find Original Array of Prefix XOR ([LC 2433](https://leetcode.com/problems/find-the-original-array-of-prefix-xor/)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| Prefix XOR + HashMap | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| Equal Prefix XOR | Count Triplets of Equal XOR ([LC 1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/)) — Topic 7 [DEFER: ALL] [REPEAT] | — |

### E. Bitwise Arithmetic


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| XOR + Carry | Sum of Two Integers ([LC 371](https://leetcode.com/problems/sum-of-two-integers/)) [ADD: Google, Apple] | — |
| Bit Shifting + Subtraction | Divide Two Integers ([LC 29](https://leetcode.com/problems/divide-two-integers/)) [DEFER: ALL] [REPEAT] | — |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problems/powx-n/)) [CORE] [REPEAT] | — |
| Binary Addition | Add Binary ([LC 67](https://leetcode.com/problems/add-binary/)) — Topic 8 [ADD: Amazon, Apple, OpenAI] [REPEAT] | — |
| Greedy Bit Reduction | — | Number of Steps to Reduce a Number to Zero ([LC 1342](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-to-zero/)) [DEFER: ALL]<br>Integer Replacement ([LC 397](https://leetcode.com/problems/integer-replacement/)) [DEFER: ALL] |
| Bitwise OR Transformation | — | Minimum Flips to Make A OR B Equal to C ([LC 1318](https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/)) [DEFER: ALL] |

### F. Bitmasking and Subset Enumeration


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Bitmask Enumeration | Power Set / Subsets ([LC 78](https://leetcode.com/problems/subsets/)) [CORE] | — |
| Subset XOR | — | Sum of All Subset XOR Totals ([LC 1863](https://leetcode.com/problems/sum-of-all-subset-xor-totals/)) [DEFER: ALL] |
| Subset OR | — | Count Maximum Bitwise OR Subsets ([LC 2044](https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/)) [DEFER: ALL] |
| Character Bitmask | — | Maximum Product of Word Lengths ([LC 318](https://leetcode.com/problems/maximum-product-of-word-lengths/)) [DEFER: ALL] |
| Unique Character Bitmask | — | Maximum Length of Concatenated String With Unique Characters ([LC 1239](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/)) [DEFER: ALL] |
| Bitmask + Parity | — | Find the Longest Substring Containing Vowels in Even Counts ([LC 1371](https://leetcode.com/problems/find-the-longest-substring-containing-vowels-in-even-counts/)) [DEFER: ALL] |
| Bitmask + HashMap | — | Number of Wonderful Substrings ([LC 1915](https://leetcode.com/problems/number-of-wonderful-substrings/)) [DEFER: ALL] |
| Gray Code | — | Gray Code ([LC 89](https://leetcode.com/problems/gray-code/)) [DEFER: ALL] |

### G. Greedy Bit Manipulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimize XOR | — | Minimize XOR ([LC 2429](https://leetcode.com/problems/minimize-xor/)) [DEFER: ALL] |
| Maximize OR | — | Maximum OR ([LC 2680](https://leetcode.com/problems/maximum-or/)) [DEFER: ALL] |
| Bitwise AND + Frequency | — | Largest Combination With Bitwise AND Greater Than Zero ([LC 2275](https://leetcode.com/problems/largest-combination-with-bitwise-and-greater-than-zero/)) [DEFER: ALL] |
| Bitwise AND + Sliding Window | — | Longest Nice Subarray ([LC 2401](https://leetcode.com/problems/longest-nice-subarray/)) [DEFER: ALL] |
| Bitwise OR + Sliding Window | — | Shortest Subarray With OR at Least K II ([LC 3097](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/)) [DEFER: ALL] |
| Bitwise OR + Distinct States | — | Bitwise ORs of Subarrays ([LC 898](https://leetcode.com/problems/bitwise-ors-of-subarrays/)) [DEFER: ALL] |

### H. Advanced Bitmask DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Bitmask + Memoization | — | Can I Win ([LC 464](https://leetcode.com/problems/can-i-win/)) [DEFER: ALL] |
| Assignment DP | — | Beautiful Arrangement ([LC 526](https://leetcode.com/problems/beautiful-arrangement/)) [DEFER: ALL] |
| Subset Partitioning | — | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)) [ADD: Google]<br>Matchsticks to Square ([LC 473](https://leetcode.com/problems/matchsticks-to-square/)) [DEFER: ALL] |
| Bitmask + BFS | — | Shortest Path Visiting All Nodes ([LC 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)) [ADD: Google] |
| Minimum Team Selection | — | Smallest Sufficient Team ([LC 1125](https://leetcode.com/problems/smallest-sufficient-team/)) [DEFER: ALL] |
| Bitmask + Assignment Cost | — | Minimum XOR Sum of Two Arrays ([LC 1879](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Check, Set and Clear Bits ([GFG tutorial](https://www.geeksforgeeks.org/dsa/set-clear-and-toggle-a-given-bit-of-a-number-in-c/) — no standalone practice link verified)<br>Power of Four ([LC 342](https://leetcode.com/problems/power-of-four/))<br>Count Total Set Bits ([GFG](https://www.geeksforgeeks.org/problems/count-total-set-bits-1587115620/1))<br>Total Hamming Distance ([LC 477](https://leetcode.com/problems/total-hamming-distance/))<br>Minimum Flips to Make A OR B Equal to C ([LC 1318](https://leetcode.com/problems/minimum-flips-to-make-a-or-b-equal-to-c/))<br>Sum of All Subset XOR Totals ([LC 1863](https://leetcode.com/problems/sum-of-all-subset-xor-totals/))<br>Maximum Product of Word Lengths ([LC 318](https://leetcode.com/problems/maximum-product-of-word-lengths/))<br>Longest Nice Subarray ([LC 2401](https://leetcode.com/problems/longest-nice-subarray/)) |
| 🟡 Recommended | Decode XORed Array ([LC 1720](https://leetcode.com/problems/decode-xored-array/))<br>Number Complement ([LC 476](https://leetcode.com/problems/number-complement/))<br>Integer Replacement ([LC 397](https://leetcode.com/problems/integer-replacement/))<br>Gray Code ([LC 89](https://leetcode.com/problems/gray-code/))<br>Minimize XOR ([LC 2429](https://leetcode.com/problems/minimize-xor/))<br>Longest Substring With Even Vowels ([LC 1371](https://leetcode.com/problems/find-the-longest-substring-containing-vowels-in-even-counts/)) |
| 🟢 Advanced | Number of Wonderful Substrings ([LC 1915](https://leetcode.com/problems/number-of-wonderful-substrings/))<br>Bitwise ORs of Subarrays ([LC 898](https://leetcode.com/problems/bitwise-ors-of-subarrays/))<br>Shortest Subarray With OR at Least K II ([LC 3097](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/)) |
| 🔵 Cover under DP | All six Bitmask DP patterns from Section H. |

Your existing 15 bit manipulation problems already cover most fundamental techniques. Binary Trie problems have also been covered under Topic 22.

## 6. Hashing — HashMap and HashSet


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Hashing | — | Contains Duplicate ([LC 217](https://leetcode.com/problems/contains-duplicate/)) [CORE]<br>Contains Duplicate II ([LC 219](https://leetcode.com/problems/contains-duplicate-ii/)) [DEFER: ALL] |
| Frequency Counting | First Non-Repeating Character ([LC 387](https://leetcode.com/problems/first-unique-character-in-a-string/)) [ADD: OpenAI] | Valid Anagram ([LC 242](https://leetcode.com/problems/valid-anagram/)) [CORE]<br>Ransom Note ([LC 383](https://leetcode.com/problems/ransom-note/)) [DEFER: ALL]<br>Unique Number of Occurrences ([LC 1207](https://leetcode.com/problems/unique-number-of-occurrences/)) [DEFER: ALL] |
| Frequency Sorting | Top K Frequent Elements ([LC 347](https://leetcode.com/problems/top-k-frequent-elements/)) [CORE] [REPEAT]<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problems/sort-characters-by-frequency/)) [DEFER: ALL] [REPEAT] | Top K Frequent Words ([LC 692](https://leetcode.com/problems/top-k-frequent-words/)) [ADD: Amazon] |
| Complement Lookup | Two Sum ([LC 1](https://leetcode.com/problems/two-sum/)) [CORE] [REPEAT] | 4Sum II ([LC 454](https://leetcode.com/problems/4sum-ii/)) [ADD: Google, Amazon]<br>Count Good Meals ([LC 1711](https://leetcode.com/problems/count-good-meals/)) [DEFER: ALL] |
| HashSet Lookup | — | Longest Consecutive Sequence ([LC 128](https://leetcode.com/problems/longest-consecutive-sequence/)) [CORE] |
| Set Operations | — | Intersection of Two Arrays ([LC 349](https://leetcode.com/problems/intersection-of-two-arrays/)) [DEFER: ALL]<br>Intersection of Two Arrays II ([LC 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/)) [DEFER: ALL]<br>Find the Difference of Two Arrays ([LC 2215](https://leetcode.com/problems/find-the-difference-of-two-arrays/)) [DEFER: ALL] |
| Bidirectional Mapping | — | Isomorphic Strings ([LC 205](https://leetcode.com/problems/isomorphic-strings/)) [DEFER: ALL]<br>Word Pattern ([LC 290](https://leetcode.com/problems/word-pattern/)) [DEFER: ALL] |
| Grouping by Common Key | — | Group Anagrams ([LC 49](https://leetcode.com/problems/group-anagrams/)) [CORE]<br>Group Shifted Strings ([LC 249](https://leetcode.com/problems/group-shifted-strings/)) [DEFER: ALL]<br>Analyze User Website Visit Pattern ([LC 1152](https://leetcode.com/problems/analyze-user-website-visit-pattern/)) 🔒 [NEW] [ADD: Amazon, OpenAI] |
| Index Mapping | — | Two Sum ([LC 1](https://leetcode.com/problems/two-sum/)) — already covered above [CORE] [REPEAT]<br>Minimum Index Sum of Two Lists ([LC 599](https://leetcode.com/problems/minimum-index-sum-of-two-lists/)) [DEFER: ALL] |
| Prefix Sum + HashMap | Path Sum III ([LC 437](https://leetcode.com/problems/path-sum-iii/)) [ADD: Google] | Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1)) [STUDY: ALL]<br>Subarray Sum Equals K ([LC 560](https://leetcode.com/problems/subarray-sum-equals-k/)) [CORE]<br>Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1)) [DEFER: ALL] |
| Prefix XOR + HashMap | — | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1)) [DEFER: ALL] |
| Prefix Sum + Modulo | — | Continuous Subarray Sum ([LC 523](https://leetcode.com/problems/continuous-subarray-sum/)) [ADD: Google]<br>Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/)) [ADD: Google] |
| Balanced Frequency | — | Contiguous Array ([LC 525](https://leetcode.com/problems/contiguous-array/)) [CORE] |
| Composite Key Hashing | Max Points on a Line ([LC 149](https://leetcode.com/problems/max-points-on-a-line/)) [ADD: Google] [REPEAT] | Valid Sudoku ([LC 36](https://leetcode.com/problems/valid-sudoku/)) [DEFER: ALL]<br>Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problems/equal-row-and-column-pairs/)) [DEFER: ALL] |
| Hashing + Cycle Detection | Happy Number ([LC 202](https://leetcode.com/problems/happy-number/)) [DEFER: ALL] [REPEAT] | — |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Contains Duplicate ([LC 217](https://leetcode.com/problems/contains-duplicate/))<br>Contains Duplicate II ([LC 219](https://leetcode.com/problems/contains-duplicate-ii/))<br>Valid Anagram ([LC 242](https://leetcode.com/problems/valid-anagram/))<br>Group Anagrams ([LC 49](https://leetcode.com/problems/group-anagrams/))<br>Longest Consecutive Sequence ([LC 128](https://leetcode.com/problems/longest-consecutive-sequence/))<br>Isomorphic Strings ([LC 205](https://leetcode.com/problems/isomorphic-strings/))<br>4Sum II ([LC 454](https://leetcode.com/problems/4sum-ii/))<br>Valid Sudoku ([LC 36](https://leetcode.com/problems/valid-sudoku/)) |
| 🟡 Recommended | Ransom Note ([LC 383](https://leetcode.com/problems/ransom-note/))<br>Word Pattern ([LC 290](https://leetcode.com/problems/word-pattern/))<br>Top K Frequent Words ([LC 692](https://leetcode.com/problems/top-k-frequent-words/))<br>Intersection of Two Arrays II ([LC 350](https://leetcode.com/problems/intersection-of-two-arrays-ii/))<br>Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problems/equal-row-and-column-pairs/)) |
| 🔵 Cover under Topic 7 | All Prefix Sum, Prefix XOR, Modulo and Balanced Frequency problems listed above. |

## 7. Prefix and Suffix Sum

### A. Basic Prefix and Suffix


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Cumulative Sum | — | Running Sum of 1D Array ([LC 1480](https://leetcode.com/problems/running-sum-of-1d-array/)) [DEFER: ALL]<br>Find the Highest Altitude ([LC 1732](https://leetcode.com/problems/find-the-highest-altitude/)) [DEFER: ALL] |
| Range Sum Queries | — | Range Sum Query – Immutable ([LC 303](https://leetcode.com/problems/range-sum-query-immutable/)) [CORE] |
| Left and Right Sum | Find Pivot Index ([LC 724](https://leetcode.com/problems/find-pivot-index/)) [DEFER: ALL] [REPEAT] | Left and Right Sum Differences ([LC 2574](https://leetcode.com/problems/left-and-right-sum-differences/)) [DEFER: ALL]<br>Find the Middle Index in Array ([LC 1991](https://leetcode.com/problems/find-the-middle-index-in-array/)) [DEFER: ALL] |
| Prefix and Suffix Product | Product of Array Except Self ([LC 238](https://leetcode.com/problems/product-of-array-except-self/)) [CORE] [REPEAT] | — |
| Prefix and Suffix Maximum | Trapping Rain Water ([LC 42](https://leetcode.com/problems/trapping-rain-water/)) [CORE] [REPEAT] | Partition Array Into Disjoint Intervals ([LC 915](https://leetcode.com/problems/partition-array-into-disjoint-intervals/)) [DEFER: ALL] |
| Prefix Sum + Minimum | Maximum Subarray ([LC 53](https://leetcode.com/problems/maximum-subarray/)) [CORE] [REPEAT] | Maximum Absolute Sum of Any Subarray ([LC 1749](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/)) [DEFER: ALL] |

### B. Prefix Sum + HashMap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Longest Subarray — Store First Index | — | Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1)) [DEFER: ALL] [REPEAT]<br>Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1)) [STUDY: ALL] [REPEAT] |
| Count Subarrays — Store Frequency | — | Subarray Sum Equals K ([LC 560](https://leetcode.com/problems/subarray-sum-equals-k/)) [CORE] [REPEAT]<br>Zero Sum Subarrays ([GFG](https://www.geeksforgeeks.org/problems/zero-sum-subarrays1825/1)) [DEFER: ALL] |
| Balanced Elements | — | Contiguous Array ([LC 525](https://leetcode.com/problems/contiguous-array/)) [CORE] [REPEAT] |
| Binary Transformation | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problems/binary-subarrays-with-sum/)) [ADD: Google] [REPEAT]<br>Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problems/count-number-of-nice-subarrays/)) [DEFER: ALL] [REPEAT] | — |
| Prefix Sum + Backtracking | Path Sum III ([LC 437](https://leetcode.com/problems/path-sum-iii/)) [ADD: Google] [REPEAT] | — |
| Prefix Sum + Complement | Maximum Points From Cards ([LC 1423](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)) [ADD: Amazon] [REPEAT] | Minimum Operations to Reduce X to Zero ([LC 1658](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/)) [DEFER: ALL] |

### C. Prefix Sum + Modulo


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Check Divisibility — Store First Index | — | Continuous Subarray Sum ([LC 523](https://leetcode.com/problems/continuous-subarray-sum/)) [ADD: Google] [REPEAT] |
| Count Divisible Subarrays — Store Frequency | — | Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/)) [ADD: Google] [REPEAT] |
| Minimum Removal — Store Latest Index | — | Make Sum Divisible by P ([LC 1590](https://leetcode.com/problems/make-sum-divisible-by-p/)) [ADD: Google] |
| Odd and Even Prefix Sum | — | Number of Subarrays With Odd Sum ([LC 1524](https://leetcode.com/problems/number-of-sub-arrays-with-odd-sum/)) [DEFER: ALL] |

### D. Prefix XOR


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Prefix XOR | XOR of Numbers in a Given Range ([GFG tutorial](https://www.geeksforgeeks.org/dsa/xor-of-all-the-elements-in-the-given-range-l-r/) — no standalone practice link verified) [DEFER: ALL] | Find the Original Array of Prefix XOR ([LC 2433](https://leetcode.com/problems/find-the-original-array-of-prefix-xor/)) [DEFER: ALL] |
| Range XOR Queries | — | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problems/xor-queries-of-a-subarray/)) [ADD: Google] |
| Prefix XOR + HashMap | — | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1)) [DEFER: ALL] [REPEAT] |
| Equal Prefix XOR | — | Count Triplets That Can Form Two Arrays of Equal XOR ([LC 1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/)) [DEFER: ALL] |

### E. Difference Array


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Range Addition | — | Range Addition ([LC 370](https://leetcode.com/problems/range-addition/)) 🔒 [DEFER: ALL] |
| Multiple Range Updates | — | Corporate Flight Bookings ([LC 1109](https://leetcode.com/problems/corporate-flight-bookings/)) [DEFER: ALL] |
| Capacity Tracking | — | Car Pooling ([LC 1094](https://leetcode.com/problems/car-pooling/)) [ADD: Google, Amazon] |
| Range Updates on Strings | — | Shifting Letters II ([LC 2381](https://leetcode.com/problems/shifting-letters-ii/)) [DEFER: ALL] |
| Overlapping Ranges | — | Maximum Population Year ([LC 1854](https://leetcode.com/problems/maximum-population-year/)) [DEFER: ALL] |

### F. Advanced Prefix Sum


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| 2D Prefix Sum | — | Range Sum Query 2D – Immutable ([LC 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)) [ADD: Google, OpenAI] |
| 2D Range Queries | — | Matrix Block Sum ([LC 1314](https://leetcode.com/problems/matrix-block-sum/)) [DEFER: ALL] |
| 2D Prefix Sum + HashMap | — | Number of Submatrices That Sum to Target ([LC 1074](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/)) [ADD: Google] |
| Prefix Sum + Binary Search | — | Random Pick With Weight ([LC 528](https://leetcode.com/problems/random-pick-with-weight/)) [DEFER: ALL] |
| Prefix Sum + Monotonic Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)) — Topic 9 [ADD: Google] [REPEAT] | — |

Recommended priority — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Running Sum ([LC 1480](https://leetcode.com/problems/running-sum-of-1d-array/)) | Basic prefix sum |
| 2 | Range Sum Query ([LC 303](https://leetcode.com/problems/range-sum-query-immutable/)) | Range subtraction |
| 3 | Find Pivot Index ([LC 724](https://leetcode.com/problems/find-pivot-index/)) | Left and right sum |
| 4 | Product of Array Except Self ([LC 238](https://leetcode.com/problems/product-of-array-except-self/)) | Prefix and suffix |
| 5 | Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1)) | First index |
| 6 | Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1)) | First index |
| 7 | Subarray Sum Equals K ([LC 560](https://leetcode.com/problems/subarray-sum-equals-k/)) | Frequency |
| 8 | Contiguous Array ([LC 525](https://leetcode.com/problems/contiguous-array/)) | Convert 0 to −1 |
| 9 | Continuous Subarray Sum ([LC 523](https://leetcode.com/problems/continuous-subarray-sum/)) | Modulo + first index |
| 10 | Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problems/subarray-sums-divisible-by-k/)) | Modulo + frequency |
| 11 | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problems/xor-queries-of-a-subarray/)) | Prefix XOR |
| 12 | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1)) | XOR + frequency |
| 13 | Corporate Flight Bookings ([LC 1109](https://leetcode.com/problems/corporate-flight-bookings/)) | Difference array |
| 14 | Car Pooling ([LC 1094](https://leetcode.com/problems/car-pooling/)) | Difference array |
| 15 | Range Sum Query 2D ([LC 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)) | 2D prefix sum |

## 8. Strings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| String Reversal | — | Reverse String ([LC 344](https://leetcode.com/problems/reverse-string/)) [DEFER: ALL]<br>Reverse String II ([LC 541](https://leetcode.com/problems/reverse-string-ii/)) [DEFER: ALL] |
| Word Reversal | — | Reverse Words in a String ([LC 151](https://leetcode.com/problems/reverse-words-in-a-string/)) [ADD: Amazon, Apple, OpenAI]<br>Reverse Words in a String III ([LC 557](https://leetcode.com/problems/reverse-words-in-a-string-iii/)) [DEFER: ALL] |
| Palindrome Checking | — | Valid Palindrome ([LC 125](https://leetcode.com/problems/valid-palindrome/)) [CORE]<br>Valid Palindrome II ([LC 680](https://leetcode.com/problems/valid-palindrome-ii/)) [ADD: Google, Apple] |
| Expand Around Center | — | Longest Palindromic Substring ([LC 5](https://leetcode.com/problems/longest-palindromic-substring/)) [CORE]<br>Palindromic Substrings ([LC 647](https://leetcode.com/problems/palindromic-substrings/)) [ADD: Google] |
| Prefix Matching | — | Longest Common Prefix ([LC 14](https://leetcode.com/problems/longest-common-prefix/)) [CORE] |
| Reverse Traversal | — | Largest Odd Number in String ([LC 1903](https://leetcode.com/problems/largest-odd-number-in-string/)) [DEFER: ALL]<br>Length of Last Word ([LC 58](https://leetcode.com/problems/length-of-last-word/)) [DEFER: ALL] |
| Frequency Counting | First Unique Character ([LC 387](https://leetcode.com/problems/first-unique-character-in-a-string/)) [ADD: OpenAI] [REPEAT]<br>Valid Anagram ([LC 242](https://leetcode.com/problems/valid-anagram/)) [CORE] [REPEAT] | Find the Difference ([LC 389](https://leetcode.com/problems/find-the-difference/)) [DEFER: ALL] |
| Frequency Sorting | Sort Characters by Frequency ([LC 451](https://leetcode.com/problems/sort-characters-by-frequency/)) [DEFER: ALL] [REPEAT] | Custom Sort String ([LC 791](https://leetcode.com/problems/custom-sort-string/)) [ADD: Amazon] |
| Character Mapping | Isomorphic Strings ([LC 205](https://leetcode.com/problems/isomorphic-strings/)) [DEFER: ALL] [REPEAT]<br>Word Pattern ([LC 290](https://leetcode.com/problems/word-pattern/)) [DEFER: ALL] [REPEAT] | — |
| Anagram Grouping | Group Anagrams ([LC 49](https://leetcode.com/problems/group-anagrams/)) [CORE] [REPEAT] | — |
| String Rotation | — | Rotate String ([LC 796](https://leetcode.com/problems/rotate-string/)) [DEFER: ALL]<br>Repeated Substring Pattern ([LC 459](https://leetcode.com/problems/repeated-substring-pattern/)) [DEFER: ALL] |
| Run-Length Encoding | Count and Say ([LC 38](https://leetcode.com/problems/count-and-say/)) [DEFER: ALL]<br>String Compression ([LC 443](https://leetcode.com/problems/string-compression/)) [ADD: Amazon, Apple, OpenAI] | String Compression III ([LC 3163](https://leetcode.com/problems/string-compression-iii/)) [DEFER: ALL] |
| String Parsing | — | String to Integer (atoi) ([LC 8](https://leetcode.com/problems/string-to-integer-atoi/)) [ADD: OpenAI]<br>Compare Version Numbers ([LC 165](https://leetcode.com/problems/compare-version-numbers/)) [ADD: Google, Amazon, Apple, OpenAI] |
| Roman Numerals | — | Roman to Integer ([LC 13](https://leetcode.com/problems/roman-to-integer/)) [ADD: Apple]<br>Integer to Roman ([LC 12](https://leetcode.com/problems/integer-to-roman/)) [DEFER: ALL] |
| String Arithmetic | — | Add Strings ([LC 415](https://leetcode.com/problems/add-strings/)) [ADD: Apple, OpenAI]<br>Add Binary ([LC 67](https://leetcode.com/problems/add-binary/)) [ADD: Amazon, Apple, OpenAI]<br>Multiply Strings ([LC 43](https://leetcode.com/problems/multiply-strings/)) [ADD: OpenAI] |
| Subsequence Matching | — | Is Subsequence ([LC 392](https://leetcode.com/problems/is-subsequence/)) [DEFER: ALL]<br>Number of Matching Subsequences ([LC 792](https://leetcode.com/problems/number-of-matching-subsequences/)) [DEFER: ALL] |
| Stack-Based Strings | Decode String ([LC 394](https://leetcode.com/problems/decode-string/)) [CORE]<br>Valid Parentheses ([LC 20](https://leetcode.com/problems/valid-parentheses/)) [CORE] | Remove All Adjacent Duplicates ([LC 1047](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/)) [DEFER: ALL]<br>Remove All Adjacent Duplicates II ([LC 1209](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/)) [DEFER: ALL]<br>Simplify Path ([LC 71](https://leetcode.com/problems/simplify-path/)) [CORE] |
| Parentheses Manipulation | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/)) [DEFER: ALL] | Remove Outermost Parentheses ([LC 1021](https://leetcode.com/problems/remove-outermost-parentheses/)) [DEFER: ALL]<br>Maximum Nesting Depth ([LC 1614](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/)) [DEFER: ALL]<br>Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)) [ADD: Google, Amazon, OpenAI] |
| Pattern Matching — KMP | — | Find First Occurrence in a String ([LC 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)) [ADD: Google, Apple, OpenAI]<br>Longest Happy Prefix ([LC 1392](https://leetcode.com/problems/longest-happy-prefix/)) [DEFER: ALL]<br>Shortest Palindrome ([LC 214](https://leetcode.com/problems/shortest-palindrome/)) [ADD: Google] |
| Rolling Hash — Rabin-Karp | — | Repeated String Match ([LC 686](https://leetcode.com/problems/repeated-string-match/)) [DEFER: ALL]<br>Longest Duplicate Substring ([LC 1044](https://leetcode.com/problems/longest-duplicate-substring/)) [DEFER: ALL] |
| String Encoding and Decoding | — | Encode and Decode Strings ([LC 271](https://leetcode.com/problems/encode-and-decode-strings/)) 🔒 [ADD: Google, OpenAI] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Reverse Words in a String ([LC 151](https://leetcode.com/problems/reverse-words-in-a-string/))<br>Valid Palindrome ([LC 125](https://leetcode.com/problems/valid-palindrome/))<br>Valid Palindrome II ([LC 680](https://leetcode.com/problems/valid-palindrome-ii/))<br>Longest Palindromic Substring ([LC 5](https://leetcode.com/problems/longest-palindromic-substring/))<br>Palindromic Substrings ([LC 647](https://leetcode.com/problems/palindromic-substrings/))<br>Longest Common Prefix ([LC 14](https://leetcode.com/problems/longest-common-prefix/))<br>Rotate String ([LC 796](https://leetcode.com/problems/rotate-string/))<br>String to Integer ([LC 8](https://leetcode.com/problems/string-to-integer-atoi/))<br>Is Subsequence ([LC 392](https://leetcode.com/problems/is-subsequence/))<br>Find First Occurrence — KMP ([LC 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/))<br>Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)) |
| 🟡 Recommended | Roman to Integer ([LC 13](https://leetcode.com/problems/roman-to-integer/))<br>Compare Version Numbers ([LC 165](https://leetcode.com/problems/compare-version-numbers/))<br>Add Strings ([LC 415](https://leetcode.com/problems/add-strings/))<br>Multiply Strings ([LC 43](https://leetcode.com/problems/multiply-strings/))<br>Simplify Path ([LC 71](https://leetcode.com/problems/simplify-path/))<br>Remove Adjacent Duplicates II ([LC 1209](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/))<br>Repeated Substring Pattern ([LC 459](https://leetcode.com/problems/repeated-substring-pattern/))<br>Encode and Decode Strings ([LC 271](https://leetcode.com/problems/encode-and-decode-strings/)) 🔒 |
| 🟢 Advanced / Optional | Longest Happy Prefix ([LC 1392](https://leetcode.com/problems/longest-happy-prefix/))<br>Shortest Palindrome ([LC 214](https://leetcode.com/problems/shortest-palindrome/))<br>Longest Duplicate Substring ([LC 1044](https://leetcode.com/problems/longest-duplicate-substring/))<br>Repeated String Match ([LC 686](https://leetcode.com/problems/repeated-string-match/)) |

String problems involving sliding windows will be covered under Topic 9.

## 9. Sliding Window

This is one of the major gaps in your original problem collection. Follow the patterns in the order below.

### A. Fixed-Size Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fixed Window — Sum | — | Maximum Sum Subarray of Size K ([GFG](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)) [STUDY: ALL]<br>Maximum Average Subarray I ([LC 643](https://leetcode.com/problems/maximum-average-subarray-i/)) [DEFER: ALL] |
| Fixed Window — Counting | — | Maximum Number of Vowels in a Substring ([LC 1456](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)) [DEFER: ALL]<br>Number of Subarrays of Size K and Average ≥ Threshold ([LC 1343](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/)) [DEFER: ALL] |
| Fixed Window — HashSet | Contains Duplicate II ([LC 219](https://leetcode.com/problems/contains-duplicate-ii/)) [DEFER: ALL] [REPEAT] | Maximum Sum of Distinct Subarrays With Length K ([LC 2461](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/)) [ADD: Amazon] |
| Fixed Window — Frequency Map | Valid Anagram ([LC 242](https://leetcode.com/problems/valid-anagram/)) — prerequisite [CORE] [REPEAT] | Permutation in String ([LC 567](https://leetcode.com/problems/permutation-in-string/)) [CORE]<br>Find All Anagrams in a String ([LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/)) [ADD: Google, Amazon, OpenAI] |
| Fixed Window — Complement | — | Maximum Points You Can Obtain From Cards ([LC 1423](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)) [ADD: Amazon] |
| Fixed Window — Distinct Elements | — | Count Distinct Elements in Every Window ([GFG](https://www.geeksforgeeks.org/problems/count-distinct-elements-in-every-window/1)) [DEFER: ALL] |

### B. Variable-Size Sliding Window — Longest


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| No Repeating Characters | — | Longest Substring Without Repeating Characters ([LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/)) [CORE] |
| At Most K Distinct Characters | — | Fruit Into Baskets ([LC 904](https://leetcode.com/problems/fruit-into-baskets/)) [ADD: Google, Amazon]<br>Longest Substring With At Most K Distinct Characters ([LC 340](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/)) 🔒 [ADD: Google, Amazon] |
| At Most K Replacements | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problems/max-consecutive-ones/)) — prerequisite [DEFER: ALL] [REPEAT] | Max Consecutive Ones III ([LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/)) [ADD: Amazon]<br>Longest Subarray of 1's After Deleting One Element ([LC 1493](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/)) [DEFER: ALL] |
| Character Replacement | — | Longest Repeating Character Replacement ([LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/)) [CORE] |
| Cost-Based Window | — | Get Equal Substrings Within Budget ([LC 1208](https://leetcode.com/problems/get-equal-substrings-within-budget/)) [DEFER: ALL] |
| Sorting + Sliding Window | — | Frequency of the Most Frequent Element ([LC 1838](https://leetcode.com/problems/frequency-of-the-most-frequent-element/)) [DEFER: ALL] |
| Frequency Limit | — | Length of Longest Subarray With At Most K Frequency ([LC 2958](https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/)) [DEFER: ALL] |

### C. Variable-Size Sliding Window — Shortest


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Length With Target Sum | — | Minimum Size Subarray Sum ([LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/)) [CORE] |
| Minimum Window With Required Characters | — | Minimum Window Substring ([LC 76](https://leetcode.com/problems/minimum-window-substring/)) [CORE] |
| Minimum Window With Required Frequency | — | Replace the Substring for Balanced String ([LC 1234](https://leetcode.com/problems/replace-the-substring-for-balanced-string/)) [DEFER: ALL] |

### D. Counting Subarrays and Substrings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Valid Windows | — | Subarray Product Less Than K ([LC 713](https://leetcode.com/problems/subarray-product-less-than-k/)) [ADD: Google, Amazon, OpenAI] |
| Count Windows With Required Characters | — | Number of Substrings Containing All Three Characters ([LC 1358](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)) [DEFER: ALL] |
| Exactly K — Binary Sum | — | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problems/binary-subarrays-with-sum/)) [ADD: Google] |
| Exactly K — Odd Numbers | — | Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problems/count-number-of-nice-subarrays/)) [DEFER: ALL] |
| Exactly K — Distinct Elements | — | Subarrays With K Different Integers ([LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/)) [ADD: Google] |

The last three share the same technique:


exactly(k) = atMost(k) - atMost(k - 1)

### E. Advanced Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Sliding Window + Monotonic Deque | — | Sliding Window Maximum ([LC 239](https://leetcode.com/problems/sliding-window-maximum/)) [CORE] |
| Sliding Window + Two Deques | — | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)) [ADD: Google] |
| Sliding Window + Two Heaps | Median From Data Stream ([LC 295](https://leetcode.com/problems/find-median-from-data-stream/)) — prerequisite [CORE] | Sliding Window Median ([LC 480](https://leetcode.com/problems/sliding-window-median/)) [ADD: Google] |
| Prefix Sum + Monotonic Deque | — | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)) [ADD: Google] |

Recommended priority

🔴 Must do — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Maximum Sum Subarray of Size K ([GFG](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)) | Fixed sum |
| 2 | Maximum Number of Vowels ([LC 1456](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)) | Fixed count |
| 3 | Permutation in String ([LC 567](https://leetcode.com/problems/permutation-in-string/)) | Frequency matching |
| 4 | Find All Anagrams ([LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/)) | Frequency matching |
| 5 | Longest Substring Without Repeating Characters ([LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/)) | Unique elements |
| 6 | Max Consecutive Ones III ([LC 1004](https://leetcode.com/problems/max-consecutive-ones-iii/)) | At most K zeros |
| 7 | Fruit Into Baskets ([LC 904](https://leetcode.com/problems/fruit-into-baskets/)) | At most K distinct |
| 8 | Longest Repeating Character Replacement ([LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/)) | Replacement budget |
| 9 | Minimum Size Subarray Sum ([LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/)) | Minimum length |
| 10 | Minimum Window Substring ([LC 76](https://leetcode.com/problems/minimum-window-substring/)) | Minimum valid window |
| 11 | Subarray Product Less Than K ([LC 713](https://leetcode.com/problems/subarray-product-less-than-k/)) | Counting valid windows |
| 12 | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problems/binary-subarrays-with-sum/)) | Exactly K |
| 13 | Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problems/count-number-of-nice-subarrays/)) | Exactly K |
| 14 | Subarrays With K Different Integers ([LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/)) | Exactly K |
| 15 | Sliding Window Maximum ([LC 239](https://leetcode.com/problems/sliding-window-maximum/)) | Monotonic deque |

## 10. Binary Search

### A. Basic Binary Search and Boundaries


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Standard Binary Search | — | Binary Search ([LC 704](https://leetcode.com/problems/binary-search/)) [CORE] |
| Lower Bound | Lower Bound ([GFG](https://www.geeksforgeeks.org/problems/implement-lower-bound/1)) [STUDY: ALL] | Search Insert Position ([LC 35](https://leetcode.com/problems/search-insert-position/)) [ADD: Google, Apple] |
| Upper Bound | Upper Bound ([GFG](https://www.geeksforgeeks.org/problems/implement-upper-bound/1)) [STUDY: ALL] | Find Smallest Letter Greater Than Target ([LC 744](https://leetcode.com/problems/find-smallest-letter-greater-than-target/)) [DEFER: ALL] |
| First and Last Occurrence | Find First and Last Position ([LC 34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)) [CORE] | Count Occurrences ([GFG](https://www.geeksforgeeks.org/problems/number-of-occurrence2259/1)) [DEFER: ALL] |
| Floor and Ceiling | — | Floor in Sorted Array ([GFG](https://www.geeksforgeeks.org/problems/floor-in-a-sorted-array-1587115620/1)) [DEFER: ALL]<br>Ceil in Sorted Array ([GFG](https://www.geeksforgeeks.org/problems/ceil-in-a-sorted-array/1)) [DEFER: ALL] |
| Exponential Search | Search in Infinitely Long Sorted Array ([LC 702](https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size/)) 🔒 [DEFER: ALL] | — |
| First Valid Position | — | First Bad Version ([LC 278](https://leetcode.com/problems/first-bad-version/)) [DEFER: ALL] |
| Interactive Binary Search | — | Guess Number Higher or Lower ([LC 374](https://leetcode.com/problems/guess-number-higher-or-lower/)) [DEFER: ALL] |

### B. Binary Search on Rotated Sorted Arrays


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Search Without Duplicates | Search in Rotated Sorted Array I ([LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/)) [CORE] | — |
| Search With Duplicates | — | Search in Rotated Sorted Array II ([LC 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/)) [DEFER: ALL] |
| Minimum Without Duplicates | Find Minimum in Rotated Sorted Array I ([LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)) [CORE] | — |
| Minimum With Duplicates | — | Find Minimum in Rotated Sorted Array II ([LC 154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/)) [DEFER: ALL] |
| Rotation Count | — | Find Number of Rotations ([GFG](https://www.geeksforgeeks.org/problems/rotation4723/1)) [DEFER: ALL] |

### C. Binary Search on Array Properties


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Peak Finding | Find Peak Element ([LC 162](https://leetcode.com/problems/find-peak-element/)) [ADD: Google, Amazon, Apple] [REPEAT] | Peak Index in Mountain Array ([LC 852](https://leetcode.com/problems/peak-index-in-a-mountain-array/)) [DEFER: ALL] |
| Mountain Array Search | — | Find in Mountain Array ([LC 1095](https://leetcode.com/problems/find-in-mountain-array/)) [DEFER: ALL] |
| Index Parity | — | Single Element in a Sorted Array ([LC 540](https://leetcode.com/problems/single-element-in-a-sorted-array/)) [ADD: Google] |
| Missing Element Count | — | Kth Missing Positive Number ([LC 1539](https://leetcode.com/problems/kth-missing-positive-number/)) [DEFER: ALL] |
| Binary Search on Value Range | Find Duplicate Number ([LC 287](https://leetcode.com/problems/find-the-duplicate-number/)) — Topic 3 [ADD: Google, Amazon] [REPEAT] | — |
| Closest Range Selection | Find K Closest Elements ([LC 658](https://leetcode.com/problems/find-k-closest-elements/)) — Topic 17 [DEFER: ALL] [REPEAT] | — |
| Sorted Pairs | — | Successful Pairs of Spells and Potions ([LC 2300](https://leetcode.com/problems/successful-pairs-of-spells-and-potions/)) [ADD: Amazon] |

### D. Binary Search on Answers — Mathematical Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Integer Square Root | Sqrt(x) ([LC 69](https://leetcode.com/problems/sqrtx/)) [CORE] [REPEAT] | Valid Perfect Square ([LC 367](https://leetcode.com/problems/valid-perfect-square/)) [DEFER: ALL] |
| Integer Nth Root | Nth Root of an Integer ([GFG](https://www.geeksforgeeks.org/problems/find-nth-root-of-m5843/1)) [DEFER: ALL] | — |
| Maximum Valid Integer | — | Arranging Coins ([LC 441](https://leetcode.com/problems/arranging-coins/)) [DEFER: ALL] |
| Floating-Point Binary Search | — | Minimize Maximum Distance to Gas Station ([GFG](https://www.geeksforgeeks.org/problems/minimize-max-distance-to-gas-station/1)) [DEFER: ALL] |

### E. Binary Search on Answers — Minimize the Feasible Answer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Processing Speed | Koko Eating Bananas ([LC 875](https://leetcode.com/problems/koko-eating-bananas/)) [CORE] | Find the Smallest Divisor Given a Threshold ([LC 1283](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/)) [DEFER: ALL] |
| Minimum Capacity | — | Capacity to Ship Packages Within D Days ([LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)) [CORE] |
| Minimum Days | — | Minimum Number of Days to Make M Bouquets ([LC 1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/)) [ADD: Amazon] |
| Minimum Time | — | Minimum Time to Complete Trips ([LC 2187](https://leetcode.com/problems/minimum-time-to-complete-trips/)) [DEFER: ALL]<br>Minimum Time to Repair Cars ([LC 2594](https://leetcode.com/problems/minimum-time-to-repair-cars/)) [DEFER: ALL] |
| Minimum Speed With Deadline | — | Minimum Speed to Arrive on Time ([LC 1870](https://leetcode.com/problems/minimum-speed-to-arrive-on-time/)) [DEFER: ALL] |
| Minimum Maximum Allocation | Book Allocation ([GFG](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)) [DEFER: ALL]<br>Painter's Partition ([GFG](https://www.geeksforgeeks.org/problems/the-painters-partition-problem1535/1)) [DEFER: ALL] | Split Array Largest Sum ([LC 410](https://leetcode.com/problems/split-array-largest-sum/)) [ADD: Google] |
| Minimum Maximum Distribution | — | Minimized Maximum of Products Distributed to Any Store ([LC 2064](https://leetcode.com/problems/minimized-maximum-of-products-distributed-to-any-store/)) [DEFER: ALL] |
| Minimum Maximum Bag Size | — | Minimum Limit of Balls in a Bag ([LC 1760](https://leetcode.com/problems/minimum-limit-of-balls-in-a-bag/)) [DEFER: ALL] |
| Minimum Maximum Pair Difference | — | Minimize the Maximum Difference of Pairs ([LC 2616](https://leetcode.com/problems/minimize-the-maximum-difference-of-pairs/)) [DEFER: ALL] |

### F. Binary Search on Answers — Maximize the Feasible Answer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Minimum Distance | Aggressive Cows ([GFG](https://www.geeksforgeeks.org/problems/aggressive-cows/1)) [DEFER: ALL] | Magnetic Force Between Two Balls ([LC 1552](https://leetcode.com/problems/magnetic-force-between-two-balls/)) — equivalent [DEFER: ALL] |
| Maximum Minimum Difference | — | Maximum Tastiness of Candy Basket ([LC 2517](https://leetcode.com/problems/maximum-tastiness-of-candy-basket/)) [DEFER: ALL] |
| Maximum Equal Distribution | — | Maximum Candies Allocated to K Children ([LC 2226](https://leetcode.com/problems/maximum-candies-allocated-to-k-children/)) [DEFER: ALL] |
| Maximum Running Time | — | Maximum Running Time of N Computers ([LC 2141](https://leetcode.com/problems/maximum-running-time-of-n-computers/)) [DEFER: ALL] |
| Maximum Value Under Constraints | — | Maximum Value at a Given Index in a Bounded Array ([LC 1802](https://leetcode.com/problems/maximum-value-at-a-given-index-in-a-bounded-array/)) [DEFER: ALL] |
| Maximum Minimum Allocation | — | Divide Chocolate ([LC 1231](https://leetcode.com/problems/divide-chocolate/)) 🔒 [DEFER: ALL] |

### G. Binary Search on Partitions and Rankings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Partition Two Sorted Arrays | Median of Two Sorted Arrays ([LC 4](https://leetcode.com/problems/median-of-two-sorted-arrays/)) [ADD: Google] | Kth Element of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/k-th-element-of-two-sorted-array1317/1)) [DEFER: ALL] |
| Kth Smallest Pair Distance | — | Find Kth Smallest Pair Distance ([LC 719](https://leetcode.com/problems/find-k-th-smallest-pair-distance/)) [ADD: Google] |
| Kth Smallest Product | — | Kth Smallest Product of Two Sorted Arrays ([LC 2040](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/)) [DEFER: ALL] |
| Multiplication Table Search | — | Kth Smallest Number in Multiplication Table ([LC 668](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/)) [DEFER: ALL] |

### H. Binary Search on Matrices


| Pattern | Existing Problems | Previously Listed Under Topic 19 |
| --- | --- | --- |
| Flattened Binary Search | Search a 2D Matrix ([LC 74](https://leetcode.com/problems/search-a-2d-matrix/)) [CORE] [REPEAT] | — |
| Staircase Search | Search a 2D Matrix II ([LC 240](https://leetcode.com/problems/search-a-2d-matrix-ii/)) [ADD: Google, Amazon] [REPEAT] | Count Negative Numbers ([LC 1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/)) [DEFER: ALL] [REPEAT] |
| Row-wise Boundary Search | — | Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/problems/row-with-max-1s0023/1)) [DEFER: ALL] [REPEAT] |
| Binary Search on Value Range | — | Matrix Median ([GFG](https://www.geeksforgeeks.org/problems/median-in-a-row-wise-sorted-matrix1527/1)) [DEFER: ALL] [REPEAT]<br>Kth Smallest Element in Sorted Matrix ([LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)) [ADD: Google] [REPEAT] |
| 2D Peak Finding | — | Find a Peak Element II ([LC 1901](https://leetcode.com/problems/find-a-peak-element-ii/)) [DEFER: ALL] [REPEAT] |

### I. Binary Search + Design and Dynamic Programming


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| HashMap + Binary Search | — | Time Based Key-Value Store ([LC 981](https://leetcode.com/problems/time-based-key-value-store/)) [CORE] |
| Version-Based Search | — | Snapshot Array ([LC 1146](https://leetcode.com/problems/snapshot-array/)) [ADD: Google, Amazon, OpenAI] |
| Prefix Sum + Binary Search | Random Pick With Weight ([LC 528](https://leetcode.com/problems/random-pick-with-weight/)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| LIS + Lower Bound | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problems/longest-increasing-subsequence/)) — DP collection [CORE] | Russian Doll Envelopes ([LC 354](https://leetcode.com/problems/russian-doll-envelopes/)) [ADD: Google] |
| Weighted Interval Scheduling | — | Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Search Insert Position ([LC 35](https://leetcode.com/problems/search-insert-position/))<br>First Bad Version ([LC 278](https://leetcode.com/problems/first-bad-version/))<br>Search in Rotated Sorted Array II ([LC 81](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/))<br>Find Minimum in Rotated Sorted Array II ([LC 154](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/))<br>Single Element in Sorted Array ([LC 540](https://leetcode.com/problems/single-element-in-a-sorted-array/))<br>Kth Missing Positive Number ([LC 1539](https://leetcode.com/problems/kth-missing-positive-number/))<br>Smallest Divisor ([LC 1283](https://leetcode.com/problems/find-the-smallest-divisor-given-a-threshold/))<br>Ship Packages Within D Days ([LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/))<br>Minimum Days to Make Bouquets ([LC 1482](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/))<br>Split Array Largest Sum ([LC 410](https://leetcode.com/problems/split-array-largest-sum/))<br>Kth Element of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/k-th-element-of-two-sorted-array1317/1))<br>Time Based Key-Value Store ([LC 981](https://leetcode.com/problems/time-based-key-value-store/)) |
| 🟡 Recommended | Find in Mountain Array ([LC 1095](https://leetcode.com/problems/find-in-mountain-array/))<br>Minimum Time to Complete Trips ([LC 2187](https://leetcode.com/problems/minimum-time-to-complete-trips/))<br>Maximum Candies Allocated to K Children ([LC 2226](https://leetcode.com/problems/maximum-candies-allocated-to-k-children/))<br>Minimum Limit of Balls in a Bag ([LC 1760](https://leetcode.com/problems/minimum-limit-of-balls-in-a-bag/))<br>Snapshot Array ([LC 1146](https://leetcode.com/problems/snapshot-array/))<br>Gas Station Distance ([GFG](https://www.geeksforgeeks.org/problems/minimize-max-distance-to-gas-station/1)) |
| 🟢 Advanced | Kth Smallest Pair Distance ([LC 719](https://leetcode.com/problems/find-k-th-smallest-pair-distance/))<br>Kth Smallest Product ([LC 2040](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/))<br>Maximum Running Time of N Computers ([LC 2141](https://leetcode.com/problems/maximum-running-time-of-n-computers/))<br>Russian Doll Envelopes ([LC 354](https://leetcode.com/problems/russian-doll-envelopes/))<br>Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/)) |

Closely related problems — avoid unnecessary repetition:

- Book Allocation → Painter's Partition → Split Array Largest Sum

- Aggressive Cows → Magnetic Force Between Two Balls → Maximum Tastiness

- Koko Eating Bananas → Smallest Divisor

- Lower Bound → Search Insert Position

- Median of Two Sorted Arrays → Kth Element of Two Sorted Arrays

## 11. Intervals

### A. Merging and Overlapping Intervals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge Overlapping Intervals | Merge Intervals ([LC 56](https://leetcode.com/problems/merge-intervals/)) [CORE] | — |
| Insert and Merge | Insert Interval ([LC 57](https://leetcode.com/problems/insert-interval/)) [CORE] | — |
| Interval Intersection | Interval List Intersections ([LC 986](https://leetcode.com/problems/interval-list-intersections/)) — Topic 4 [ADD: Amazon] [REPEAT] | — |
| Overlap Detection | Meeting Rooms I ([LC 252](https://leetcode.com/problems/meeting-rooms/)) 🔒 [ADD: Amazon] | Determine if Two Events Have Conflict ([LC 2446](https://leetcode.com/problems/determine-if-two-events-have-conflict/)) [DEFER: ALL] |
| Contained Intervals | — | Remove Covered Intervals ([LC 1288](https://leetcode.com/problems/remove-covered-intervals/)) [DEFER: ALL] |
| Free Time Detection | — | Employee Free Time ([LC 759](https://leetcode.com/problems/employee-free-time/)) 🔒 [ADD: Google, Amazon]<br>Count Days Without Meetings ([LC 3169](https://leetcode.com/problems/count-days-without-meetings/)) [DEFER: ALL] |
| Interval Removal | — | Remove Interval ([LC 1272](https://leetcode.com/problems/remove-interval/)) 🔒 [DEFER: ALL] |

### B. Greedy Interval Scheduling


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Non-Overlapping Intervals | — | Activity Selection ([GFG](https://www.geeksforgeeks.org/problems/activity-selection-1587115620/1)) [DEFER: ALL] |
| Minimum Removals | — | Non-overlapping Intervals ([LC 435](https://leetcode.com/problems/non-overlapping-intervals/)) [CORE] |
| Minimum Points to Cover Intervals | — | Minimum Number of Arrows to Burst Balloons ([LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)) [ADD: Amazon] |
| Maximum Chain Length | — | Maximum Length of Pair Chain ([LC 646](https://leetcode.com/problems/maximum-length-of-pair-chain/)) [DEFER: ALL] |
| Minimum Intervals to Cover a Range | — | Video Stitching ([LC 1024](https://leetcode.com/problems/video-stitching/)) [DEFER: ALL]<br>Minimum Number of Taps to Water a Garden ([LC 1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/)) [DEFER: ALL] |

### C. Sweep Line and Concurrent Intervals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Resources Required | Meeting Rooms II ([LC 253](https://leetcode.com/problems/meeting-rooms-ii/)) 🔒 [CORE]<br>Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1)) [DEFER: ALL] | Divide Intervals Into Minimum Number of Groups ([LC 2406](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/)) [DEFER: ALL] |
| Capacity Tracking | Car Pooling ([LC 1094](https://leetcode.com/problems/car-pooling/)) — Topic 7 [ADD: Google, Amazon] [REPEAT] | — |
| Maximum Concurrent Events | Maximum Population Year ([LC 1854](https://leetcode.com/problems/maximum-population-year/)) — Topic 7 [DEFER: ALL] [REPEAT] | Maximum Beauty of an Array After Applying Operation ([LC 2779](https://leetcode.com/problems/maximum-beauty-of-an-array-after-applying-operation/)) [DEFER: ALL] |
| Range Coverage | — | Check if All the Integers in a Range Are Covered ([LC 1893](https://leetcode.com/problems/check-if-all-the-integers-in-a-range-are-covered/)) [DEFER: ALL] |
| Interval Queries | — | Number of Flowers in Full Bloom ([LC 2251](https://leetcode.com/problems/number-of-flowers-in-full-bloom/)) [DEFER: ALL] |

### D. Intervals + Heap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Resource Allocation | Meeting Rooms II ([LC 253](https://leetcode.com/problems/meeting-rooms-ii/)) 🔒 [CORE] [REPEAT] | Meeting Rooms III ([LC 2402](https://leetcode.com/problems/meeting-rooms-iii/)) [ADD: Amazon] |
| Event Scheduling | — | Maximum Number of Events That Can Be Attended ([LC 1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/)) [DEFER: ALL] |
| Minimum Interval Queries | — | Minimum Interval to Include Each Query ([LC 1851](https://leetcode.com/problems/minimum-interval-to-include-each-query/)) [ADD: Google] |
| Sweep Line + Max Heap | — | The Skyline Problem ([LC 218](https://leetcode.com/problems/the-skyline-problem/)) [ADD: Google] |

### E. Interval Design Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Prevent Double Booking | — | My Calendar I ([LC 729](https://leetcode.com/problems/my-calendar-i/)) [ADD: Google, Amazon, OpenAI] |
| Prevent Triple Booking | — | My Calendar II ([LC 731](https://leetcode.com/problems/my-calendar-ii/)) [DEFER: ALL] |
| Maximum Simultaneous Booking | — | My Calendar III ([LC 732](https://leetcode.com/problems/my-calendar-iii/)) [DEFER: ALL] |
| Dynamic Range Tracking | — | Range Module ([LC 715](https://leetcode.com/problems/range-module/)) [DEFER: ALL] |
| Dynamic Interval Merging | — | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/)) [DEFER: ALL] |

Recommended priority — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Merge Intervals ([LC 56](https://leetcode.com/problems/merge-intervals/)) | Merge overlaps |
| 2 | Insert Interval ([LC 57](https://leetcode.com/problems/insert-interval/)) | Insert and merge |
| 3 | Interval List Intersections ([LC 986](https://leetcode.com/problems/interval-list-intersections/)) | Two pointers |
| 4 | Remove Covered Intervals ([LC 1288](https://leetcode.com/problems/remove-covered-intervals/)) | Containment |
| 5 | Activity Selection ([GFG](https://www.geeksforgeeks.org/problems/activity-selection-1587115620/1)) | Maximum selection |
| 6 | Non-overlapping Intervals ([LC 435](https://leetcode.com/problems/non-overlapping-intervals/)) | Minimum removal |
| 7 | Minimum Arrows to Burst Balloons ([LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)) | Minimum covering points |
| 8 | Meeting Rooms I ([LC 252](https://leetcode.com/problems/meeting-rooms/)) 🔒 | Conflict detection |
| 9 | Meeting Rooms II ([LC 253](https://leetcode.com/problems/meeting-rooms-ii/)) 🔒 | Minimum resources |
| 10 | Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1)) | Sweep line |
| 11 | Divide Intervals Into Minimum Groups ([LC 2406](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/)) | Maximum overlap |
| 12 | Count Days Without Meetings ([LC 3169](https://leetcode.com/problems/count-days-without-meetings/)) | Gap calculation |
| 13 | My Calendar I ([LC 729](https://leetcode.com/problems/my-calendar-i/)) | Dynamic booking |
| 14 | My Calendar II ([LC 731](https://leetcode.com/problems/my-calendar-ii/)) | Double booking |
| 15 | Meeting Rooms III ([LC 2402](https://leetcode.com/problems/meeting-rooms-iii/)) | Two heaps |

🔒 = LeetCode Premium

## 12. Greedy Algorithms

### A. Basic Greedy and Local Decisions


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Price Tracking | Best Time to Buy and Sell Stock ([LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)) [CORE] [REPEAT] | — |
| Accumulate Positive Differences | Best Time to Buy and Sell Stock II ([LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)) [ADD: Amazon, Apple] | — |
| Resource Distribution | Assign Cookies ([LC 455](https://leetcode.com/problems/assign-cookies/)) — Topic 4 [DEFER: ALL] [REPEAT] | Lemonade Change ([LC 860](https://leetcode.com/problems/lemonade-change/)) [ADD: Amazon] |
| Local Placement | — | Can Place Flowers ([LC 605](https://leetcode.com/problems/can-place-flowers/)) [DEFER: ALL] |
| Minimum Operations | — | Minimum Moves to Equal Array Elements ([LC 453](https://leetcode.com/problems/minimum-moves-to-equal-array-elements/)) [DEFER: ALL]<br>Minimum Moves to Equal Array Elements II ([LC 462](https://leetcode.com/problems/minimum-moves-to-equal-array-elements-ii/)) [DEFER: ALL] |
| Greedy Sequence Selection | — | Wiggle Subsequence ([LC 376](https://leetcode.com/problems/wiggle-subsequence/)) [DEFER: ALL]<br>Increasing Triplet Subsequence ([LC 334](https://leetcode.com/problems/increasing-triplet-subsequence/)) [DEFER: ALL] |

### B. Reachability and Jump Game


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Reachability | Jump Game I ([LC 55](https://leetcode.com/problems/jump-game/)) [CORE] | — |
| Minimum Jumps | Jump Game II ([LC 45](https://leetcode.com/problems/jump-game-ii/)) [CORE] | — |
| Minimum Range Coverage | — | Video Stitching ([LC 1024](https://leetcode.com/problems/video-stitching/)) [DEFER: ALL] [REPEAT]<br>Minimum Number of Taps ([LC 1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/)) [DEFER: ALL] [REPEAT] |
| Circular Reachability | Gas Station ([LC 134](https://leetcode.com/problems/gas-station/)) [CORE] | — |
| Maximum Reach With Resources | — | Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problems/furthest-building-you-can-reach/)) — Topic 17 [ADD: Amazon] [REPEAT] |

### C. Greedy + Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Value-to-Weight Ratio | — | Fractional Knapsack ([GFG](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1)) [DEFER: ALL] |
| Maximum Value Selection | — | Maximum Units on a Truck ([LC 1710](https://leetcode.com/problems/maximum-units-on-a-truck/)) [DEFER: ALL] |
| Pairing Smallest and Largest | Boats to Save People ([LC 881](https://leetcode.com/problems/boats-to-save-people/)) — Topic 4 [ADD: Google, Amazon] [REPEAT] | Minimize Maximum Pair Sum ([LC 1877](https://leetcode.com/problems/minimize-maximum-pair-sum-in-array/)) [DEFER: ALL] |
| Custom Comparator | Largest Number ([LC 179](https://leetcode.com/problems/largest-number/)) — Topic 2 [DEFER: ALL] [REPEAT] | — |
| Cost Difference Sorting | — | Two City Scheduling ([LC 1029](https://leetcode.com/problems/two-city-scheduling/)) [ADD: Amazon] |
| Sorting + Counting | — | Hand of Straights ([LC 846](https://leetcode.com/problems/hand-of-straights/)) [ADD: Amazon]<br>Divide Array in Sets of K Consecutive Numbers ([LC 1296](https://leetcode.com/problems/divide-array-in-sets-of-k-consecutive-numbers/)) [DEFER: ALL] |
| Sorting + Reconstruction | — | Queue Reconstruction by Height ([LC 406](https://leetcode.com/problems/queue-reconstruction-by-height/)) [ADD: Amazon] |
| Sorting + Optimal Pairing | — | Array Partition ([LC 561](https://leetcode.com/problems/array-partition/)) [DEFER: ALL] |

### D. Greedy + Intervals


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Maximum Non-Overlapping Intervals | Activity Selection ([GFG](https://www.geeksforgeeks.org/problems/activity-selection-1587115620/1)) [DEFER: ALL] [REPEAT] | N Meetings in One Room ([GFG](https://www.geeksforgeeks.org/problems/maximum-meetings-in-one-room/1)) — closely related [DEFER: ALL] |
| Minimum Interval Removal | Non-overlapping Intervals ([LC 435](https://leetcode.com/problems/non-overlapping-intervals/)) [CORE] [REPEAT] | — |
| Minimum Covering Points | Minimum Arrows to Burst Balloons ([LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)) [ADD: Amazon] [REPEAT] | — |
| Maximum Chain | Maximum Length of Pair Chain ([LC 646](https://leetcode.com/problems/maximum-length-of-pair-chain/)) [DEFER: ALL] [REPEAT] | — |
| Deadline and Profit | — | Job Sequencing Problem ([GFG](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1)) [DEFER: ALL] |
| Minimum Resources | Meeting Rooms II ([LC 253](https://leetcode.com/problems/meeting-rooms-ii/)) 🔒 [CORE] [REPEAT]<br>Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1)) [DEFER: ALL] [REPEAT] | — |

### E. Greedy + Strings and Parentheses


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Parentheses Balance | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/)) [DEFER: ALL] [REPEAT] | Valid Parenthesis String ([LC 678](https://leetcode.com/problems/valid-parenthesis-string/)) [ADD: Google] |
| Minimum Parentheses Removal | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | Minimum Number of Swaps to Make String Balanced ([LC 1963](https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/)) [DEFER: ALL] |
| Last Occurrence Tracking | — | Partition Labels ([LC 763](https://leetcode.com/problems/partition-labels/)) [CORE] |
| Greedy String Construction | — | Break a Palindrome ([LC 1328](https://leetcode.com/problems/break-a-palindrome/)) [DEFER: ALL]<br>Smallest String With a Given Numeric Value ([LC 1663](https://leetcode.com/problems/smallest-string-with-a-given-numeric-value/)) [DEFER: ALL] |
| Lexicographical Removal | Remove K Digits ([LC 402](https://leetcode.com/problems/remove-k-digits/)) [CORE] [REPEAT]<br>Remove Duplicate Letters ([LC 316](https://leetcode.com/problems/remove-duplicate-letters/)) — Topic 16 [ADD: Google] [REPEAT] | — |
| Frequency-Based Rearrangement | Reorganize String ([LC 767](https://leetcode.com/problems/reorganize-string/)) — Topic 17 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Greedy Partitioning | — | Optimal Partition of String ([LC 2405](https://leetcode.com/problems/optimal-partition-of-string/)) [DEFER: ALL] |

### F. Greedy + Heap


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Minimum Merge Cost | Connect N Ropes ([GFG](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1)) [DEFER: ALL] [REPEAT] | Huffman Encoding ([GFG](https://www.geeksforgeeks.org/problems/huffman-encoding3345/1)) [DEFER: ALL] |
| Cooldown Scheduling | Task Scheduler ([LC 621](https://leetcode.com/problems/task-scheduler/)) [CORE] [REPEAT] | — |
| Capital Maximization | IPO ([LC 502](https://leetcode.com/problems/ipo/)) [ADD: Google] [REPEAT] | — |
| Minimum Refueling | Minimum Refueling Stops ([LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/)) [ADD: Google] [REPEAT] | — |
| Deadline Scheduling | Course Schedule III ([LC 630](https://leetcode.com/problems/course-schedule-iii/)) [DEFER: ALL] [REPEAT] | — |
| Event Scheduling | Maximum Events That Can Be Attended ([LC 1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/)) [DEFER: ALL] [REPEAT] | — |

### G. Advanced Greedy Patterns


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Two-Pass Distribution | — | Candy ([LC 135](https://leetcode.com/problems/candy/)) [ADD: Google, Amazon] |
| Greedy Array Partitioning | — | Split Array Into Consecutive Subsequences ([LC 659](https://leetcode.com/problems/split-array-into-consecutive-subsequences/)) [ADD: Google] |
| Greedy Replacement | — | Minimum Replacements to Sort the Array ([LC 2366](https://leetcode.com/problems/minimum-replacements-to-sort-the-array/)) [DEFER: ALL] |
| Greedy Bit Flipping | Score After Flipping Matrix ([LC 861](https://leetcode.com/problems/score-after-flipping-matrix/)) — Topic 19 [DEFER: ALL] [REPEAT] | Minimum Number of K Consecutive Bit Flips ([LC 995](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/)) [DEFER: ALL] |
| Greedy Coverage | — | Patching Array ([LC 330](https://leetcode.com/problems/patching-array/)) [DEFER: ALL] |
| Greedy + Stack | — | Create Maximum Number ([LC 321](https://leetcode.com/problems/create-maximum-number/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Lemonade Change ([LC 860](https://leetcode.com/problems/lemonade-change/))<br>Fractional Knapsack ([GFG](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1))<br>Job Sequencing ([GFG](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1))<br>Increasing Triplet Subsequence ([LC 334](https://leetcode.com/problems/increasing-triplet-subsequence/))<br>Hand of Straights ([LC 846](https://leetcode.com/problems/hand-of-straights/))<br>Partition Labels ([LC 763](https://leetcode.com/problems/partition-labels/))<br>Valid Parenthesis String ([LC 678](https://leetcode.com/problems/valid-parenthesis-string/))<br>Candy ([LC 135](https://leetcode.com/problems/candy/))<br>Queue Reconstruction by Height ([LC 406](https://leetcode.com/problems/queue-reconstruction-by-height/)) |
| 🟡 Recommended | Can Place Flowers ([LC 605](https://leetcode.com/problems/can-place-flowers/))<br>Wiggle Subsequence ([LC 376](https://leetcode.com/problems/wiggle-subsequence/))<br>Two City Scheduling ([LC 1029](https://leetcode.com/problems/two-city-scheduling/))<br>Video Stitching ([LC 1024](https://leetcode.com/problems/video-stitching/))<br>Maximum Units on a Truck ([LC 1710](https://leetcode.com/problems/maximum-units-on-a-truck/))<br>Minimum Taps ([LC 1326](https://leetcode.com/problems/minimum-number-of-taps-to-open-to-water-a-garden/)) |
| 🟢 Advanced | Patching Array ([LC 330](https://leetcode.com/problems/patching-array/))<br>Split Array Into Consecutive Subsequences ([LC 659](https://leetcode.com/problems/split-array-into-consecutive-subsequences/))<br>Minimum K Consecutive Bit Flips ([LC 995](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/))<br>Create Maximum Number ([LC 321](https://leetcode.com/problems/create-maximum-number/)) |

All 14 initial topics have now been mapped. Problems listed in previous topics are cross-references, so you don't need to solve them twice.

## 13. Linked List

### A. Singly Linked List Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Traversal | — | Linked List Traversal ([GFG](https://www.geeksforgeeks.org/problems/print-linked-list-elements/1)) [DEFER: ALL] |
| Insertion — Head, Tail and Kth Position | — | Insert at a Given Position ([GFG](https://www.geeksforgeeks.org/problems/insertion-at-a-given-position-in-a-linked-list/1)) [DEFER: ALL] |
| Deletion — Head, Tail and Kth Position | — | Delete a Node by Position ([GFG](https://www.geeksforgeeks.org/problems/delete-a-node-in-single-linked-list/1)) [DEFER: ALL] |
| Deletion by Value | — | Remove Linked List Elements ([LC 203](https://leetcode.com/problems/remove-linked-list-elements/)) — Topic 18 [DEFER: ALL] [REPEAT] |
| Deletion Without Head Pointer | — | Delete Node in a Linked List ([LC 237](https://leetcode.com/problems/delete-node-in-a-linked-list/)) [DEFER: ALL] |
| Complete Implementation | — | Design Linked List ([LC 707](https://leetcode.com/problems/design-linked-list/)) [DEFER: ALL] |

### B. Fast and Slow Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Find Middle | — | Middle of Linked List ([LC 876](https://leetcode.com/problems/middle-of-the-linked-list/)) — Topic 4 [ADD: Apple] [REPEAT] |
| Delete Middle | — | Delete the Middle Node ([LC 2095](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/)) [DEFER: ALL] |
| Cycle Detection | Linked List Cycle I ([LC 141](https://leetcode.com/problems/linked-list-cycle/)) [CORE] [REPEAT] | — |
| Cycle Starting Point | Linked List Cycle II ([LC 142](https://leetcode.com/problems/linked-list-cycle-ii/)) [ADD: Google, Amazon] [REPEAT] | — |
| Cycle Length | Length of Loop ([GFG](https://www.geeksforgeeks.org/problems/find-length-of-loop/1)) [DEFER: ALL] | — |
| Cycle Removal | — | Remove Loop in Linked List ([GFG](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1)) [DEFER: ALL] |
| Middle + Reversal | — | Palindrome Linked List ([LC 234](https://leetcode.com/problems/palindrome-linked-list/)) — Topic 4 [ADD: Google, Amazon, Apple] [REPEAT] |
| Middle + Reversal + Comparison | — | Maximum Twin Sum of Linked List ([LC 2130](https://leetcode.com/problems/maximum-twin-sum-of-a-linked-list/)) [DEFER: ALL] |

### C. Two Pointers and Fixed Gap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fixed Gap | Remove Nth Node From End ([LC 19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)) [CORE] [REPEAT] | Swapping Nodes in Linked List ([LC 1721](https://leetcode.com/problems/swapping-nodes-in-a-linked-list/)) — Topic 4 [DEFER: ALL] [REPEAT] |
| Pointer Synchronization | Intersection of Two Linked Lists ([LC 160](https://leetcode.com/problems/intersection-of-two-linked-lists/)) [ADD: Amazon, Apple, OpenAI] [REPEAT] | — |
| Length and Reconnection | Rotate List by K ([LC 61](https://leetcode.com/problems/rotate-list/)) [ADD: Amazon, Apple] | Split Linked List in Parts ([LC 725](https://leetcode.com/problems/split-linked-list-in-parts/)) [DEFER: ALL] |
| Window Boundaries | — | Find Minimum and Maximum Number of Nodes Between Critical Points ([LC 2058](https://leetcode.com/problems/find-the-minimum-and-maximum-number-of-nodes-between-critical-points/)) [DEFER: ALL] |

### D. Linked List Reversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Complete Reversal | Reverse Linked List — Iterative and Recursive ([LC 206](https://leetcode.com/problems/reverse-linked-list/)) [CORE] [REPEAT] | — |
| Partial Reversal | — | Reverse Linked List II ([LC 92](https://leetcode.com/problems/reverse-linked-list-ii/)) — Topic 18 [CORE] [REPEAT] |
| Fixed Group Reversal | Reverse Nodes in K-Group ([LC 25](https://leetcode.com/problems/reverse-nodes-in-k-group/)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | Swap Nodes in Pairs ([LC 24](https://leetcode.com/problems/swap-nodes-in-pairs/)) — Topic 18 [ADD: Amazon, Apple, OpenAI] [REPEAT] |
| Conditional Group Reversal | — | Reverse Nodes in Even Length Groups ([LC 2074](https://leetcode.com/problems/reverse-nodes-in-even-length-groups/)) [DEFER: ALL] |
| Split + Reverse + Merge | — | Reorder List ([LC 143](https://leetcode.com/problems/reorder-list/)) [CORE] |

### E. Merging and Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge Two Sorted Lists | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problems/merge-two-sorted-lists/)) [CORE] [REPEAT] | — |
| Merge K Sorted Lists | Merge K Sorted Lists ([LC 23](https://leetcode.com/problems/merge-k-sorted-lists/)) [CORE] [REPEAT] | — |
| Merge Sort on Linked List | Merge Sort ([GFG](https://www.geeksforgeeks.org/problems/merge-sort/1)) — prerequisite [STUDY: ALL] [REPEAT] | Sort List ([LC 148](https://leetcode.com/problems/sort-list/)) [CORE] |
| Insertion Sort on Linked List | Insertion Sort ([GFG](https://www.geeksforgeeks.org/problems/insertion-sort/1)) — prerequisite [STUDY: ALL] [REPEAT] | Insertion Sort List ([LC 147](https://leetcode.com/problems/insertion-sort-list/)) [DEFER: ALL] |
| Merge Between Positions | — | Merge In Between Linked Lists ([LC 1669](https://leetcode.com/problems/merge-in-between-linked-lists/)) [DEFER: ALL] |
| Duplicate Removal — Keep One | — | Remove Duplicates From Sorted List I ([LC 83](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)) [ADD: Apple] |
| Duplicate Removal — Remove All | — | Remove Duplicates From Sorted List II ([LC 82](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/)) [ADD: Amazon] |

### F. Partitioning and Rearrangement


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Odd and Even Positions | — | Odd Even Linked List ([LC 328](https://leetcode.com/problems/odd-even-linked-list/)) [DEFER: ALL] |
| Partition Around Pivot | — | Partition List ([LC 86](https://leetcode.com/problems/partition-list/)) [DEFER: ALL] |
| Three-Way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problems/sort-colors/)) — prerequisite [CORE] [REPEAT] | Sort Linked List of 0s, 1s and 2s ([GFG](https://www.geeksforgeeks.org/problems/given-a-linked-list-of-0s-1s-and-2s-sort-it/1)) [DEFER: ALL] |
| Conditional Node Removal | — | Remove Nodes From Linked List ([LC 2487](https://leetcode.com/problems/remove-nodes-from-linked-list/)) [DEFER: ALL] |
| Delete Using HashSet | — | Delete Nodes Present in Array ([LC 3217](https://leetcode.com/problems/delete-nodes-from-linked-list-present-in-array/)) [DEFER: ALL] |

### G. Arithmetic on Linked Lists


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Addition — Reverse Order | Add Two Numbers I ([LC 2](https://leetcode.com/problems/add-two-numbers/)) [CORE] | — |
| Addition — Forward Order | — | Add Two Numbers II ([LC 445](https://leetcode.com/problems/add-two-numbers-ii/)) [DEFER: ALL] |
| Addition With Carry | — | Add One to a Number Represented by Linked List ([GFG](https://www.geeksforgeeks.org/problems/add-1-to-a-number-represented-as-linked-list/1)) [DEFER: ALL] |
| Multiplication With Carry | — | Double a Number Represented as Linked List ([LC 2816](https://leetcode.com/problems/double-a-number-represented-as-a-linked-list/)) [DEFER: ALL] |
| Binary Conversion | — | Convert Binary Number in Linked List to Integer ([LC 1290](https://leetcode.com/problems/convert-binary-number-in-a-linked-list-to-integer/)) [DEFER: ALL] |
| Segment Aggregation | — | Merge Nodes in Between Zeros ([LC 2181](https://leetcode.com/problems/merge-nodes-in-between-zeros/)) [DEFER: ALL] |
| GCD + Node Insertion | — | Insert Greatest Common Divisors in Linked List ([LC 2807](https://leetcode.com/problems/insert-greatest-common-divisors-in-linked-list/)) [DEFER: ALL] |

### H. Doubly Linked List


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| DLL Insertion | — | Insert Node in Doubly Linked List ([GFG](https://www.geeksforgeeks.org/problems/insert-a-node-in-doubly-linked-list/1)) [DEFER: ALL] |
| DLL Deletion | — | Delete Node in Doubly Linked List ([GFG](https://www.geeksforgeeks.org/problems/delete-node-in-doubly-linked-list/1)) [DEFER: ALL] |
| DLL Reversal | — | Reverse Doubly Linked List ([GFG](https://www.geeksforgeeks.org/problems/reverse-a-doubly-linked-list/1)) [DEFER: ALL] |
| DLL + Two Pointers | — | Find Pairs With Given Sum in Sorted DLL ([GFG](https://www.geeksforgeeks.org/problems/find-pairs-with-given-sum-in-doubly-linked-list/1)) [DEFER: ALL] |
| DLL + HashMap | LRU Cache ([LC 146](https://leetcode.com/problems/lru-cache/)) [CORE] | LFU Cache ([LC 460](https://leetcode.com/problems/lfu-cache/)) [ADD: Google, Amazon, OpenAI] |
| DLL + Navigation | Design Browser History ([LC 1472](https://leetcode.com/problems/design-browser-history/)) [DEFER: ALL] | — |

### I. Advanced Linked List Patterns


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Deep Copy | Copy List With Random Pointer ([LC 138](https://leetcode.com/problems/copy-list-with-random-pointer/)) [CORE] | — |
| Flatten Sorted Linked Lists | Flatten Linked List ([GFG](https://www.geeksforgeeks.org/problems/flattening-a-linked-list/1)) [DEFER: ALL] | — |
| Multilevel Flattening | Flatten Multilevel Doubly Linked List ([LC 430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/)) [DEFER: ALL] [REPEAT] | — |
| Linked List + Monotonic Stack | — | Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problems/next-greater-node-in-linked-list/)) — Topic 16 [DEFER: ALL] [REPEAT] |
| Linked List + Prefix Sum | — | Remove Zero Sum Consecutive Nodes ([LC 1171](https://leetcode.com/problems/remove-zero-sum-consecutive-nodes-from-linked-list/)) [DEFER: ALL] |
| Linked List + Reservoir Sampling | — | Linked List Random Node ([LC 382](https://leetcode.com/problems/linked-list-random-node/)) [DEFER: ALL] |
| Linked List + BST | — | Convert Sorted List to BST ([LC 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/)) — Topic 21 [DEFER: ALL] [REPEAT] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Design Linked List ([LC 707](https://leetcode.com/problems/design-linked-list/))<br>Middle of Linked List ([LC 876](https://leetcode.com/problems/middle-of-the-linked-list/))<br>Delete Middle Node ([LC 2095](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/))<br>Palindrome Linked List ([LC 234](https://leetcode.com/problems/palindrome-linked-list/))<br>Reverse Linked List II ([LC 92](https://leetcode.com/problems/reverse-linked-list-ii/))<br>Swap Nodes in Pairs ([LC 24](https://leetcode.com/problems/swap-nodes-in-pairs/))<br>Reorder List ([LC 143](https://leetcode.com/problems/reorder-list/))<br>Sort List ([LC 148](https://leetcode.com/problems/sort-list/))<br>Remove Duplicates I ([LC 83](https://leetcode.com/problems/remove-duplicates-from-sorted-list/))<br>Remove Duplicates II ([LC 82](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/))<br>Odd Even Linked List ([LC 328](https://leetcode.com/problems/odd-even-linked-list/))<br>Partition List ([LC 86](https://leetcode.com/problems/partition-list/))<br>Add Two Numbers II ([LC 445](https://leetcode.com/problems/add-two-numbers-ii/)) |
| 🟡 Recommended | Remove Loop ([GFG](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1))<br>Maximum Twin Sum ([LC 2130](https://leetcode.com/problems/maximum-twin-sum-of-a-linked-list/))<br>Split Linked List in Parts ([LC 725](https://leetcode.com/problems/split-linked-list-in-parts/))<br>Reverse Doubly Linked List ([GFG](https://www.geeksforgeeks.org/problems/reverse-a-doubly-linked-list/1))<br>Find Pairs in Sorted DLL ([GFG](https://www.geeksforgeeks.org/problems/find-pairs-with-given-sum-in-doubly-linked-list/1))<br>Remove Nodes From Linked List ([LC 2487](https://leetcode.com/problems/remove-nodes-from-linked-list/)) |
| 🟢 Advanced | LFU Cache ([LC 460](https://leetcode.com/problems/lfu-cache/))<br>Remove Zero Sum Consecutive Nodes ([LC 1171](https://leetcode.com/problems/remove-zero-sum-consecutive-nodes-from-linked-list/))<br>Linked List Random Node ([LC 382](https://leetcode.com/problems/linked-list-random-node/))<br>Reverse Nodes in Even Length Groups ([LC 2074](https://leetcode.com/problems/reverse-nodes-in-even-length-groups/)) |

## 14. Stack

Monotonic Stack is already covered under Topic 16.

### A. Stack Implementation and Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Array-Based Stack | — | Implement Stack Using Array ([GFG](https://www.geeksforgeeks.org/problems/implement-stack-using-array/1)) [DEFER: ALL] |
| Linked List-Based Stack | — | Implement Stack Using Linked List ([GFG](https://www.geeksforgeeks.org/problems/implement-stack-using-linked-list/1)) [DEFER: ALL] |
| Stack Using Queues | Implement Stack Using Queues ([LC 225](https://leetcode.com/problems/implement-stack-using-queues/)) — Topic 15 [DEFER: ALL] [REPEAT] | — |
| Queue Using Stacks | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problems/implement-queue-using-stacks/)) — Topic 15 [CORE] [REPEAT] | — |
| Auxiliary Stack | Min Stack ([LC 155](https://leetcode.com/problems/min-stack/)) [CORE] | Max Stack ([LC 716](https://leetcode.com/problems/max-stack/)) 🔒 [DEFER: ALL] |
| Stack + Lazy Updates | — | Design a Stack With Increment Operation ([LC 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation/)) [DEFER: ALL] |
| Stack + Frequency Map | — | Maximum Frequency Stack ([LC 895](https://leetcode.com/problems/maximum-frequency-stack/)) [DEFER: ALL] |
| Multiple Stacks | — | Dinner Plate Stacks ([LC 1172](https://leetcode.com/problems/dinner-plate-stacks/)) [DEFER: ALL] |

### B. Parentheses and Bracket Matching


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Bracket Matching | Valid Parentheses ([LC 20](https://leetcode.com/problems/valid-parentheses/)) [CORE] [REPEAT] | — |
| Parentheses Depth | Maximum Nesting Depth ([LC 1614](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Remove Outer Parentheses | Remove Outermost Parentheses ([LC 1021](https://leetcode.com/problems/remove-outermost-parentheses/)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Minimum Additions | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/)) [DEFER: ALL] [REPEAT] | Minimum Insertions to Balance Parentheses ([LC 1541](https://leetcode.com/problems/minimum-insertions-to-balance-a-parentheses-string/)) [DEFER: ALL] |
| Minimum Removals | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Longest Valid Sequence | — | Longest Valid Parentheses ([LC 32](https://leetcode.com/problems/longest-valid-parentheses/)) [ADD: Google] |
| Parentheses Scoring | — | Score of Parentheses ([LC 856](https://leetcode.com/problems/score-of-parentheses/)) [DEFER: ALL] |
| Parentheses Reversal | — | Reverse Substrings Between Each Pair of Parentheses ([LC 1190](https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/)) [DEFER: ALL] |
| Wildcard Parentheses | Valid Parenthesis String ([LC 678](https://leetcode.com/problems/valid-parenthesis-string/)) — Topic 12 [ADD: Google] [REPEAT] | Check if a Parentheses String Can Be Valid ([LC 2116](https://leetcode.com/problems/check-if-a-parentheses-string-can-be-valid/)) [DEFER: ALL] |

### C. Expression Conversion and Evaluation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Infix to Postfix | — | Infix to Postfix ([GFG](https://www.geeksforgeeks.org/problems/infix-to-postfix-1587115620/1)) [DEFER: ALL] |
| Infix to Prefix | — | Infix to Prefix ([GFG](https://www.geeksforgeeks.org/problems/infix-to-prefix-notation/1)) [DEFER: ALL] |
| Postfix to Infix | — | Postfix to Infix ([GFG](https://www.geeksforgeeks.org/problems/postfix-to-infix-conversion/1)) [DEFER: ALL] |
| Prefix to Infix | — | Prefix to Infix ([GFG](https://www.geeksforgeeks.org/problems/prefix-to-infix-conversion/1)) [DEFER: ALL] |
| Prefix to Postfix | — | Prefix to Postfix ([GFG](https://www.geeksforgeeks.org/problems/prefix-to-postfix-conversion/1)) [DEFER: ALL] |
| Postfix to Prefix | — | Postfix to Prefix ([GFG](https://www.geeksforgeeks.org/problems/postfix-to-prefix-conversion/1)) [DEFER: ALL] |
| Postfix Evaluation | Evaluate Reverse Polish Notation ([LC 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/)) [CORE] | — |
| Basic Arithmetic + Parentheses | — | Basic Calculator I ([LC 224](https://leetcode.com/problems/basic-calculator/)) [ADD: Google, Amazon, Apple, OpenAI] |
| Operator Precedence | — | Basic Calculator II ([LC 227](https://leetcode.com/problems/basic-calculator-ii/)) [CORE] |
| Precedence + Parentheses | — | Basic Calculator III ([LC 772](https://leetcode.com/problems/basic-calculator-iii/)) 🔒 [DEFER: ALL] |
| Boolean Expression Evaluation | — | Parsing a Boolean Expression ([LC 1106](https://leetcode.com/problems/parsing-a-boolean-expression/)) [DEFER: ALL] |
| Nested Expression Parsing | Decode String ([LC 394](https://leetcode.com/problems/decode-string/)) [CORE] [REPEAT] | Number of Atoms ([LC 726](https://leetcode.com/problems/number-of-atoms/)) [DEFER: ALL] |

### D. String Processing Using Stack


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Adjacent Duplicate Removal | Remove Adjacent Duplicates I ([LC 1047](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| K Adjacent Duplicate Removal | Remove Adjacent Duplicates II ([LC 1209](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Conditional Character Removal | — | Make the String Great ([LC 1544](https://leetcode.com/problems/make-the-string-great/)) [DEFER: ALL] |
| Backspace Simulation | Backspace String Compare ([LC 844](https://leetcode.com/problems/backspace-string-compare/)) — Topic 4 [ADD: Apple, OpenAI] [REPEAT] | Removing Stars From a String ([LC 2390](https://leetcode.com/problems/removing-stars-from-a-string/)) [DEFER: ALL] |
| Substring Removal | — | Remove All Occurrences of a Substring ([LC 1910](https://leetcode.com/problems/remove-all-occurrences-of-a-substring/)) [DEFER: ALL] |
| Directory Navigation | Simplify Path ([LC 71](https://leetcode.com/problems/simplify-path/)) — Topic 8 [CORE] [REPEAT] | Crawler Log Folder ([LC 1598](https://leetcode.com/problems/crawler-log-folder/)) [DEFER: ALL] |
| Greedy Character Removal | — | Maximum Score From Removing Substrings ([LC 1717](https://leetcode.com/problems/maximum-score-from-removing-substrings/)) [DEFER: ALL] |

### E. Stack Simulation and Collision


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Collision Simulation | — | Asteroid Collision ([LC 735](https://leetcode.com/problems/asteroid-collision/)) [CORE] |
| Collision + Sorting | — | Robot Collisions ([LC 2751](https://leetcode.com/problems/robot-collisions/)) [DEFER: ALL] |
| Push and Pop Validation | — | Validate Stack Sequences ([LC 946](https://leetcode.com/problems/validate-stack-sequences/)) [CORE] |
| Operation Simulation | — | Baseball Game ([LC 682](https://leetcode.com/problems/baseball-game/)) [DEFER: ALL] |
| Stack Construction | — | Build an Array With Stack Operations ([LC 1441](https://leetcode.com/problems/build-an-array-with-stack-operations/)) [DEFER: ALL] |
| Function Call Simulation | — | Exclusive Time of Functions ([LC 636](https://leetcode.com/problems/exclusive-time-of-functions/)) [ADD: Google, Amazon, OpenAI] |
| History Navigation | Design Browser History ([LC 1472](https://leetcode.com/problems/design-browser-history/)) [DEFER: ALL] [REPEAT] | — |

### F. Stack + Recursion


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Recursive Reversal | Reverse a Stack ([GFG](https://www.geeksforgeeks.org/problems/reverse-a-stack/1)) [DEFER: ALL] [REPEAT] | — |
| Recursive Insertion | Insert at Bottom ([GFG](https://www.geeksforgeeks.org/problems/insert-an-element-at-the-bottom-of-a-stack/1)) — Topic 18 [DEFER: ALL] | — |
| Recursive Sorting | Sort a Stack ([GFG](https://www.geeksforgeeks.org/problems/sort-a-stack/1)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Recursive Deletion | Delete Middle Element ([GFG](https://www.geeksforgeeks.org/problems/delete-middle-element-of-a-stack/1)) — Topic 18 [DEFER: ALL] | — |

### G. Stack + Trees and Graphs


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Iterative Inorder | Inorder Traversal ([LC 94](https://leetcode.com/problems/binary-tree-inorder-traversal/)) — Topic 20 [CORE] [REPEAT] | — |
| Iterative Preorder | Preorder Traversal ([LC 144](https://leetcode.com/problems/binary-tree-preorder-traversal/)) — Topic 20 [CORE] [REPEAT] | — |
| Iterative Postorder | Postorder Traversal ([LC 145](https://leetcode.com/problems/binary-tree-postorder-traversal/)) — Topic 20 [CORE] [REPEAT] | — |
| Lazy Traversal | BST Iterator ([LC 173](https://leetcode.com/problems/binary-search-tree-iterator/)) — Topic 21 [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | Flatten Nested List Iterator ([LC 341](https://leetcode.com/problems/flatten-nested-list-iterator/)) [ADD: Google, Amazon, Apple, OpenAI] |
| Depth-First Search | DFS Traversal ([GFG](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1)) [STUDY: ALL] | — |
| Stack-Based Ordering | Topological Sort ([GFG](https://www.geeksforgeeks.org/problems/topological-sort/1)) [STUDY: ALL] | — |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Infix to Postfix ([GFG](https://www.geeksforgeeks.org/problems/infix-to-postfix-1587115620/1))<br>Basic Calculator I ([LC 224](https://leetcode.com/problems/basic-calculator/))<br>Basic Calculator II ([LC 227](https://leetcode.com/problems/basic-calculator-ii/))<br>Longest Valid Parentheses ([LC 32](https://leetcode.com/problems/longest-valid-parentheses/))<br>Score of Parentheses ([LC 856](https://leetcode.com/problems/score-of-parentheses/))<br>Asteroid Collision ([LC 735](https://leetcode.com/problems/asteroid-collision/))<br>Validate Stack Sequences ([LC 946](https://leetcode.com/problems/validate-stack-sequences/))<br>Exclusive Time of Functions ([LC 636](https://leetcode.com/problems/exclusive-time-of-functions/))<br>Maximum Frequency Stack ([LC 895](https://leetcode.com/problems/maximum-frequency-stack/)) |
| 🟡 Recommended | Design Stack With Increment Operation ([LC 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation/))<br>Reverse Substrings Between Parentheses ([LC 1190](https://leetcode.com/problems/reverse-substrings-between-each-pair-of-parentheses/))<br>Removing Stars From String ([LC 2390](https://leetcode.com/problems/removing-stars-from-a-string/))<br>Remove All Occurrences of a Substring ([LC 1910](https://leetcode.com/problems/remove-all-occurrences-of-a-substring/))<br>Flatten Nested List Iterator ([LC 341](https://leetcode.com/problems/flatten-nested-list-iterator/))<br>Parsing a Boolean Expression ([LC 1106](https://leetcode.com/problems/parsing-a-boolean-expression/)) |
| 🟢 Advanced | Basic Calculator III ([LC 772](https://leetcode.com/problems/basic-calculator-iii/)) 🔒<br>Number of Atoms ([LC 726](https://leetcode.com/problems/number-of-atoms/))<br>Robot Collisions ([LC 2751](https://leetcode.com/problems/robot-collisions/))<br>Dinner Plate Stacks ([LC 1172](https://leetcode.com/problems/dinner-plate-stacks/)) |

## 15. Queue and Deque

### A. Queue Implementation and Design


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Queue | — | Implement Queue Using Array ([GFG](https://www.geeksforgeeks.org/problems/implement-queue-using-array/1)) [DEFER: ALL]<br>Implement Queue Using Linked List ([GFG](https://www.geeksforgeeks.org/problems/implement-queue-using-linked-list/1)) [DEFER: ALL] |
| Queue Using Stacks | — | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problems/implement-queue-using-stacks/)) [CORE] |
| Stack Using Queues | — | Implement Stack Using Queues ([LC 225](https://leetcode.com/problems/implement-stack-using-queues/)) [DEFER: ALL] |
| Circular Queue | — | Design Circular Queue ([LC 622](https://leetcode.com/problems/design-circular-queue/)) [ADD: Google, Amazon, Apple, OpenAI] |
| Bounded Queue + Producer/Consumer Synchronization | — | Design Bounded Blocking Queue ([LC 1188](https://leetcode.com/problems/design-bounded-blocking-queue/)) 🔒 [NEW] [ADD: Amazon, Apple, OpenAI] |
| Circular Deque | — | Design Circular Deque ([LC 641](https://leetcode.com/problems/design-circular-deque/)) [DEFER: ALL] |
| Two Deques | — | Design Front Middle Back Queue ([LC 1670](https://leetcode.com/problems/design-front-middle-back-queue/)) [DEFER: ALL] |

### B. Queue Manipulation and Simulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Queue Reversal | Reverse a Stack — prerequisite ([GFG](https://www.geeksforgeeks.org/problems/reverse-a-stack/1)) [DEFER: ALL] | Queue Reversal ([GFG](https://www.geeksforgeeks.org/problems/queue-reversal/1)) [DEFER: ALL]<br>Reverse First K Elements of Queue ([GFG](https://www.geeksforgeeks.org/problems/reverse-first-k-elements-of-queue/1)) [DEFER: ALL] |
| Queue Interleaving | — | Interleave the First Half of Queue With Second Half ([GFG](https://www.geeksforgeeks.org/problems/interleave-the-first-half-of-the-queue-with-second-half/1)) [DEFER: ALL] |
| Circular Simulation | — | Time Needed to Buy Tickets ([LC 2073](https://leetcode.com/problems/time-needed-to-buy-tickets/)) [DEFER: ALL]<br>Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game/)) [DEFER: ALL] |
| Queue + Stack Simulation | — | Number of Students Unable to Eat Lunch ([LC 1700](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/)) [DEFER: ALL] |
| Multiple Queues | — | Dota2 Senate ([LC 649](https://leetcode.com/problems/dota2-senate/)) [DEFER: ALL] |
| Queue + Sorting | — | Reveal Cards in Increasing Order ([LC 950](https://leetcode.com/problems/reveal-cards-in-increasing-order/)) [DEFER: ALL] |

### C. Queue + Data Streams


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Time-Based Window | — | Number of Recent Calls ([LC 933](https://leetcode.com/problems/number-of-recent-calls/)) [CORE] |
| Fixed-Size Stream | — | Moving Average From Data Stream ([LC 346](https://leetcode.com/problems/moving-average-from-data-stream/)) 🔒 [ADD: Apple, OpenAI] |
| Queue + Frequency Map | First Unique Character ([LC 387](https://leetcode.com/problems/first-unique-character-in-a-string/)) — prerequisite [ADD: OpenAI] [REPEAT] | First Non-Repeating Character in a Stream ([GFG](https://www.geeksforgeeks.org/problems/first-non-repeating-character-in-a-stream1216/1)) [DEFER: ALL] |
| Time-Based Counting | — | Design Hit Counter ([LC 362](https://leetcode.com/problems/design-hit-counter/)) 🔒 [ADD: Amazon, OpenAI] |
| Stream Matching | — | Find Consecutive Integers From a Data Stream ([LC 2526](https://leetcode.com/problems/find-consecutive-integers-from-a-data-stream/)) [DEFER: ALL] |

### D. Deque + Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| First Qualifying Element | — | First Negative Integer in Every Window of Size K ([GFG](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1)) [DEFER: ALL] |
| Maximum in Window | Sliding Window Maximum ([LC 239](https://leetcode.com/problems/sliding-window-maximum/)) — Topic 9 [CORE] [REPEAT] | — |
| Minimum and Maximum Tracking | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)) — Topic 9 [ADD: Google] [REPEAT] | Continuous Subarrays ([LC 2762](https://leetcode.com/problems/continuous-subarrays/)) [DEFER: ALL] |
| Prefix Sum + Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)) — Topic 7 [ADD: Google] [REPEAT] | — |

### E. Queue + BFS

These are already present in your Tree and Graph collections.


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Level-Order Traversal | Binary Tree Level Order Traversal ([LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/)) [CORE] | — |
| Zigzag BFS | Binary Tree Zigzag Level Order Traversal ([LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)) [ADD: Google] | — |
| Multi-Source BFS | Rotting Oranges ([LC 994](https://leetcode.com/problems/rotting-oranges/)) [CORE]<br>01 Matrix ([LC 542](https://leetcode.com/problems/01-matrix/)) [CORE] | — |
| Shortest Path BFS | Word Ladder ([LC 127](https://leetcode.com/problems/word-ladder/)) [CORE]<br>Shortest Path in Binary Matrix ([LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/)) [CORE] | — |
| Topological BFS | Course Schedule I ([LC 207](https://leetcode.com/problems/course-schedule/)) [CORE]<br>Course Schedule II ([LC 210](https://leetcode.com/problems/course-schedule-ii/)) [CORE] | — |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problems/implement-queue-using-stacks/))<br>Implement Stack Using Queues ([LC 225](https://leetcode.com/problems/implement-stack-using-queues/))<br>Design Circular Queue ([LC 622](https://leetcode.com/problems/design-circular-queue/))<br>Design Circular Deque ([LC 641](https://leetcode.com/problems/design-circular-deque/))<br>Number of Recent Calls ([LC 933](https://leetcode.com/problems/number-of-recent-calls/))<br>First Non-Repeating Character in a Stream ([GFG](https://www.geeksforgeeks.org/problems/first-non-repeating-character-in-a-stream1216/1))<br>First Negative Integer in Every Window ([GFG](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1)) |
| 🟡 Recommended | Reverse First K Elements ([GFG](https://www.geeksforgeeks.org/problems/reverse-first-k-elements-of-queue/1))<br>Design Front Middle Back Queue ([LC 1670](https://leetcode.com/problems/design-front-middle-back-queue/))<br>Dota2 Senate ([LC 649](https://leetcode.com/problems/dota2-senate/))<br>Reveal Cards in Increasing Order ([LC 950](https://leetcode.com/problems/reveal-cards-in-increasing-order/))<br>Continuous Subarrays ([LC 2762](https://leetcode.com/problems/continuous-subarrays/)) |
| 🟢 Optional | Time Needed to Buy Tickets ([LC 2073](https://leetcode.com/problems/time-needed-to-buy-tickets/))<br>Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game/))<br>Number of Students Unable to Eat Lunch ([LC 1700](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/)) |

## 16. Monotonic Stack and Queue

### A. Monotonic Stack — Nearest Greater and Smaller


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Next Greater Element | Next Greater Element I ([LC 496](https://leetcode.com/problems/next-greater-element-i/)) [DEFER: ALL] | Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problems/next-greater-node-in-linked-list/)) [DEFER: ALL] |
| Next Smaller Element | Next Smaller Element ([GFG](https://www.geeksforgeeks.org/problems/immediate-smaller-element1142/1)) [DEFER: ALL] | Final Prices With a Special Discount ([LC 1475](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/)) [DEFER: ALL] |
| Previous Greater Element | — | Previous Greater Element ([GFG](https://www.geeksforgeeks.org/problems/previous-greater-element/1)) [DEFER: ALL] |
| Previous Smaller Element | — | Smaller on Left ([GFG](https://www.geeksforgeeks.org/problems/previous-smaller-element/1)) [DEFER: ALL] |
| Circular Traversal | Next Greater Element II ([LC 503](https://leetcode.com/problems/next-greater-element-ii/)) [ADD: Amazon, Apple] | — |
| Distance to Next Greater | Daily Temperatures ([LC 739](https://leetcode.com/problems/daily-temperatures/)) [CORE] | — |
| Distance to Previous Greater | — | Stock Span Problem ([GFG](https://www.geeksforgeeks.org/problems/stock-span-problem-1587115621/1)) [DEFER: ALL]<br>Online Stock Span ([LC 901](https://leetcode.com/problems/online-stock-span/)) [ADD: Google] |
| Second Greater Element | — | Next Greater Element IV ([LC 2454](https://leetcode.com/problems/next-greater-element-iv/)) [DEFER: ALL] |

### B. Monotonic Stack — Boundary and Contribution


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Previous and Next Smaller Boundaries | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/)) [CORE] [REPEAT] | Maximum Subarray Min-Product ([LC 1856](https://leetcode.com/problems/maximum-subarray-min-product/)) [DEFER: ALL] |
| Histogram Conversion | Maximal Rectangle ([LC 85](https://leetcode.com/problems/maximal-rectangle/)) [ADD: Google] [REPEAT] | Count Submatrices With All Ones ([LC 1504](https://leetcode.com/problems/count-submatrices-with-all-ones/)) [DEFER: ALL] |
| Boundary-Based Water Calculation | Trapping Rain Water ([LC 42](https://leetcode.com/problems/trapping-rain-water/)) [CORE] [REPEAT] | — |
| Minimum Contribution | — | Sum of Subarray Minimums ([LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/)) [ADD: Google, Amazon] |
| Maximum and Minimum Contribution | — | Sum of Subarray Ranges ([LC 2104](https://leetcode.com/problems/sum-of-subarray-ranges/)) [DEFER: ALL] |
| Visibility Counting | — | Number of Visible People in a Queue ([LC 1944](https://leetcode.com/problems/number-of-visible-people-in-a-queue/)) [DEFER: ALL] |

### C. Monotonic Stack — Greedy Removal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Remove K Elements | Remove K Digits ([LC 402](https://leetcode.com/problems/remove-k-digits/)) [CORE] | Find the Most Competitive Subsequence ([LC 1673](https://leetcode.com/problems/find-the-most-competitive-subsequence/)) [DEFER: ALL] |
| Lexicographically Smallest Unique String | — | Remove Duplicate Letters ([LC 316](https://leetcode.com/problems/remove-duplicate-letters/)) [ADD: Google]<br>Smallest Subsequence of Distinct Characters ([LC 1081](https://leetcode.com/problems/smallest-subsequence-of-distinct-characters/)) [DEFER: ALL] |
| Pattern Detection | — | 132 Pattern ([LC 456](https://leetcode.com/problems/132-pattern/)) [ADD: Google] |
| Maximum Width | — | Maximum Width Ramp ([LC 962](https://leetcode.com/problems/maximum-width-ramp/)) [DEFER: ALL] |

### D. Monotonic Queue — Deque


| Pattern | Already Listed in Earlier Topics | Missing Problems |
| --- | --- | --- |
| Decreasing Deque — Window Maximum | Sliding Window Maximum ([LC 239](https://leetcode.com/problems/sliding-window-maximum/)) [CORE] [REPEAT] | — |
| Increasing Deque — Window Minimum | — | Minimum of Every Window of Size K (GFG — no exact practice link verified) — related exercise [DEFER: ALL] |
| Two Deques — Minimum and Maximum | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)) [ADD: Google] [REPEAT]<br>Continuous Subarrays ([LC 2762](https://leetcode.com/problems/continuous-subarrays/)) [DEFER: ALL] [REPEAT] | — |
| Prefix Sum + Increasing Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)) [ADD: Google] [REPEAT] | — |
| Dynamic Programming + Deque | — | Jump Game VI ([LC 1696](https://leetcode.com/problems/jump-game-vi/)) [ADD: Google]<br>Constrained Subsequence Sum ([LC 1425](https://leetcode.com/problems/constrained-subsequence-sum/)) [DEFER: ALL] |
| Equation Optimization | — | Max Value of Equation ([LC 1499](https://leetcode.com/problems/max-value-of-equation/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Previous Greater Element ([GFG](https://www.geeksforgeeks.org/problems/previous-greater-element/1))<br>Previous Smaller Element ([GFG](https://www.geeksforgeeks.org/problems/previous-smaller-element/1))<br>Online Stock Span ([LC 901](https://leetcode.com/problems/online-stock-span/))<br>Sum of Subarray Minimums ([LC 907](https://leetcode.com/problems/sum-of-subarray-minimums/))<br>Sum of Subarray Ranges ([LC 2104](https://leetcode.com/problems/sum-of-subarray-ranges/))<br>Remove Duplicate Letters ([LC 316](https://leetcode.com/problems/remove-duplicate-letters/))<br>132 Pattern ([LC 456](https://leetcode.com/problems/132-pattern/)) |
| 🟡 Recommended | Final Prices With Discount ([LC 1475](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/))<br>Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problems/next-greater-node-in-linked-list/))<br>Most Competitive Subsequence ([LC 1673](https://leetcode.com/problems/find-the-most-competitive-subsequence/))<br>Maximum Width Ramp ([LC 962](https://leetcode.com/problems/maximum-width-ramp/))<br>Jump Game VI ([LC 1696](https://leetcode.com/problems/jump-game-vi/)) |
| 🟢 Advanced | Second Greater Element ([LC 2454](https://leetcode.com/problems/next-greater-element-iv/))<br>Maximum Subarray Min-Product ([LC 1856](https://leetcode.com/problems/maximum-subarray-min-product/))<br>Constrained Subsequence Sum ([LC 1425](https://leetcode.com/problems/constrained-subsequence-sum/))<br>Max Value of Equation ([LC 1499](https://leetcode.com/problems/max-value-of-equation/)) |

Note: LC 316 and LC 1081 are equivalent problems. Solving either one is sufficient.

## 17. Heap and Priority Queue

### A. Heap Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Min Heap | Min Heap Implementation ([GFG](https://www.geeksforgeeks.org/problems/min-heap-implementation/1)) [STUDY: ALL] [REPEAT] | — |
| Max Heap | Max Heap Implementation ([GFG](https://www.geeksforgeeks.org/problems/max-heap-implementation/1)) [DEFER: ALL] [REPEAT] | — |
| Heap Construction | — | Convert Min Heap to Max Heap ([GFG](https://www.geeksforgeeks.org/problems/convert-min-heap-to-max-heap-1666385109/0)) [DEFER: ALL] |
| Heap Sorting | Heap Sort ([GFG](https://www.geeksforgeeks.org/problems/heap-sort/1)) — Topic 2 [DEFER: ALL] [REPEAT] | — |
| Heap Validation | — | Is Binary Tree Heap ([GFG](https://www.geeksforgeeks.org/problems/is-binary-tree-heap/1)) [DEFER: ALL] |

### B. Top K Elements


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Kth Largest — Min Heap | Kth Largest Element ([LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/)) [CORE] [REPEAT] | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/)) [DEFER: ALL] |
| Kth Smallest — Max Heap | Kth Smallest Element ([GFG](https://www.geeksforgeeks.org/problems/kth-smallest-element5635/1)) [DEFER: ALL] | Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)) — Topic 19 [ADD: Google] [REPEAT] |
| Top K Frequency | Top K Frequent Elements ([LC 347](https://leetcode.com/problems/top-k-frequent-elements/)) [CORE] [REPEAT] | Top K Frequent Words ([LC 692](https://leetcode.com/problems/top-k-frequent-words/)) — Topic 6 [ADD: Amazon] [REPEAT] |
| K Closest Elements | — | K Closest Points to Origin ([LC 973](https://leetcode.com/problems/k-closest-points-to-origin/)) [CORE]<br>Find K Closest Elements ([LC 658](https://leetcode.com/problems/find-k-closest-elements/)) [DEFER: ALL] |
| Kth Largest Numeric String | — | Find the Kth Largest Integer in the Array ([LC 1985](https://leetcode.com/problems/find-the-kth-largest-integer-in-the-array/)) [DEFER: ALL] |
| Nearly Sorted Array | — | Nearly Sorted ([GFG](https://www.geeksforgeeks.org/problems/nearly-sorted-1587115620/1)) [DEFER: ALL] |

### C. K-Way Merge


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge K Sorted Arrays | Merge K Sorted Arrays ([GFG](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1)) [DEFER: ALL] [REPEAT] | — |
| Merge K Sorted Lists | Merge K Sorted Lists ([LC 23](https://leetcode.com/problems/merge-k-sorted-lists/)) [CORE] | — |
| K Smallest Combinations | — | Find K Pairs With Smallest Sums ([LC 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)) [ADD: Google] |
| Range Covering K Lists | — | Smallest Range Covering Elements From K Lists ([LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/)) [ADD: Google] |
| Multiple Sorted Sequences | — | Ugly Number II ([LC 264](https://leetcode.com/problems/ugly-number-ii/)) [DEFER: ALL]<br>Super Ugly Number ([LC 313](https://leetcode.com/problems/super-ugly-number/)) [DEFER: ALL] |

### D. Two Heaps


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Running Median | Find Median From Data Stream ([LC 295](https://leetcode.com/problems/find-median-from-data-stream/)) [CORE] [REPEAT] | — |
| Sliding Median | — | Sliding Window Median ([LC 480](https://leetcode.com/problems/sliding-window-median/)) — Topic 9 [ADD: Google] [REPEAT] |
| Capital Maximization | — | IPO ([LC 502](https://leetcode.com/problems/ipo/)) [ADD: Google] |
| Resource Allocation | Meeting Rooms II ([LC 253](https://leetcode.com/problems/meeting-rooms-ii/)) 🔒 [CORE] [REPEAT] | Meeting Rooms III ([LC 2402](https://leetcode.com/problems/meeting-rooms-iii/)) — Topic 11 [ADD: Amazon] [REPEAT] |
| Worker Selection | — | Total Cost to Hire K Workers ([LC 2462](https://leetcode.com/problems/total-cost-to-hire-k-workers/)) [DEFER: ALL] |

### E. Greedy + Heap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Merge Cost | Connect N Ropes ([GFG](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1)) [DEFER: ALL] | Minimum Cost to Connect Sticks ([LC 1167](https://leetcode.com/problems/minimum-cost-to-connect-sticks/)) 🔒 — equivalent [ADD: Amazon] |
| Repeated Maximum Extraction | — | Last Stone Weight ([LC 1046](https://leetcode.com/problems/last-stone-weight/)) [ADD: Amazon]<br>Take Gifts From the Richest Pile ([LC 2558](https://leetcode.com/problems/take-gifts-from-the-richest-pile/)) [DEFER: ALL] |
| Repeated Value Optimization | — | Remove Stones to Minimize the Total ([LC 1962](https://leetcode.com/problems/remove-stones-to-minimize-the-total/)) [DEFER: ALL]<br>Maximum Average Pass Ratio ([LC 1792](https://leetcode.com/problems/maximum-average-pass-ratio/)) [DEFER: ALL] |
| Minimum Refueling | — | Minimum Number of Refueling Stops ([LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/)) [ADD: Google] |
| Limited Resources | — | Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problems/furthest-building-you-can-reach/)) [ADD: Amazon] |
| Maximum Subsequence Score | — | Maximum Subsequence Score ([LC 2542](https://leetcode.com/problems/maximum-subsequence-score/)) [DEFER: ALL]<br>Maximum Performance of a Team ([LC 1383](https://leetcode.com/problems/maximum-performance-of-a-team/)) [DEFER: ALL] |

### F. Frequency + Heap + Scheduling


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Frequency-Based Rearrangement | Sort Characters by Frequency ([LC 451](https://leetcode.com/problems/sort-characters-by-frequency/)) — Topic 2 [DEFER: ALL] [REPEAT] | Reorganize String ([LC 767](https://leetcode.com/problems/reorganize-string/)) [ADD: Google, Amazon, OpenAI] |
| Character Frequency Constraints | — | Longest Happy String ([LC 1405](https://leetcode.com/problems/longest-happy-string/)) [DEFER: ALL] |
| Cooldown Scheduling | — | Task Scheduler ([LC 621](https://leetcode.com/problems/task-scheduler/)) [CORE]<br>Rearrange String K Distance Apart ([LC 358](https://leetcode.com/problems/rearrange-string-k-distance-apart/)) 🔒 [DEFER: ALL] |
| CPU Scheduling | — | Single-Threaded CPU ([LC 1834](https://leetcode.com/problems/single-threaded-cpu/)) [ADD: Amazon, OpenAI] |
| Deadline Scheduling | — | Course Schedule III ([LC 630](https://leetcode.com/problems/course-schedule-iii/)) [DEFER: ALL] |
| Event Scheduling | — | Maximum Number of Events That Can Be Attended ([LC 1353](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/)) — Topic 11 [DEFER: ALL] [REPEAT] |

### G. Heap + Graphs


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Dijkstra's Algorithm | Dijkstra ([GFG](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)) [STUDY: ALL]<br>Network Delay Time ([LC 743](https://leetcode.com/problems/network-delay-time/)) [CORE] | — |
| Minimum Effort Path | Path With Minimum Effort ([LC 1631](https://leetcode.com/problems/path-with-minimum-effort/)) [ADD: Google] | Swim in Rising Water ([LC 778](https://leetcode.com/problems/swim-in-rising-water/)) [ADD: Google] |
| Minimum Spanning Tree | Prim's Algorithm ([GFG](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)) [STUDY: Google] | — |
| Multi-Source Priority BFS | — | Trapping Rain Water II ([LC 407](https://leetcode.com/problems/trapping-rain-water-ii/)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/))<br>K Closest Points to Origin ([LC 973](https://leetcode.com/problems/k-closest-points-to-origin/))<br>Find K Pairs With Smallest Sums ([LC 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/))<br>Last Stone Weight ([LC 1046](https://leetcode.com/problems/last-stone-weight/))<br>Reorganize String ([LC 767](https://leetcode.com/problems/reorganize-string/))<br>Task Scheduler ([LC 621](https://leetcode.com/problems/task-scheduler/))<br>Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problems/furthest-building-you-can-reach/))<br>IPO ([LC 502](https://leetcode.com/problems/ipo/)) |
| 🟡 Recommended | Find K Closest Elements ([LC 658](https://leetcode.com/problems/find-k-closest-elements/))<br>Nearly Sorted Array ([GFG](https://www.geeksforgeeks.org/problems/nearly-sorted-1587115620/1))<br>Longest Happy String ([LC 1405](https://leetcode.com/problems/longest-happy-string/))<br>Single-Threaded CPU ([LC 1834](https://leetcode.com/problems/single-threaded-cpu/))<br>Course Schedule III ([LC 630](https://leetcode.com/problems/course-schedule-iii/))<br>Minimum Refueling Stops ([LC 871](https://leetcode.com/problems/minimum-number-of-refueling-stops/)) |
| 🟢 Advanced | Smallest Range Covering K Lists ([LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/))<br>Sliding Window Median ([LC 480](https://leetcode.com/problems/sliding-window-median/))<br>Maximum Performance of a Team ([LC 1383](https://leetcode.com/problems/maximum-performance-of-a-team/))<br>Trapping Rain Water II ([LC 407](https://leetcode.com/problems/trapping-rain-water-ii/)) |

## 18. Recursion

### A. Recursion Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Recursion | — | Print 1 to N ([GFG](https://www.geeksforgeeks.org/problems/print-1-to-n-without-using-loops3621/1)) [DEFER: ALL] |
| Reverse Recursion | — | Print N to 1 ([GFG](https://www.geeksforgeeks.org/problems/print-n-to-1-without-loop/1)) [DEFER: ALL] |
| Parameterized Recursion | — | Sum of First N Numbers ([GFG](https://www.geeksforgeeks.org/problems/reverse-coding2452/1)) [DEFER: ALL] |
| Functional Recursion | — | Factorial of a Number ([GFG](https://www.geeksforgeeks.org/problems/factorial5739/1)) [DEFER: ALL] |
| Multiple Recursive Calls | — | Fibonacci Number ([LC 509](https://leetcode.com/problems/fibonacci-number/)) [DEFER: ALL]<br>Nth Tribonacci Number ([LC 1137](https://leetcode.com/problems/n-th-tribonacci-number/)) [DEFER: ALL] |
| Recursion on Digits | — | Sum of Digits ([GFG](https://www.geeksforgeeks.org/problems/sum-of-digits1742/1)) [DEFER: ALL]<br>Power of Three ([LC 326](https://leetcode.com/problems/power-of-three/)) [DEFER: ALL] |

### B. Recursion on Arrays and Strings


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Inward Recursion | Reverse String ([LC 344](https://leetcode.com/problems/reverse-string/)) — Topic 8 [DEFER: ALL] [REPEAT] | Reverse an Array Using Recursion ([GFG](https://www.geeksforgeeks.org/problems/reverse-an-array/1)) [DEFER: ALL] |
| Palindrome Recursion | Valid Palindrome ([LC 125](https://leetcode.com/problems/valid-palindrome/)) — Topic 8 [CORE] [REPEAT] | — |
| Recursive String Construction | Count and Say ([LC 38](https://leetcode.com/problems/count-and-say/)) [DEFER: ALL] [REPEAT] | — |
| Nested Recursion | Decode String ([LC 394](https://leetcode.com/problems/decode-string/)) [CORE] [REPEAT] | — |
| Recursive String Transformation | — | Kth Symbol in Grammar ([LC 779](https://leetcode.com/problems/k-th-symbol-in-grammar/)) [DEFER: ALL] |
| Recursive Elimination | — | Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game/)) — Topic 15 [DEFER: ALL] [REPEAT] |

### C. Divide and Conquer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problems/powx-n/)) [CORE] [REPEAT] | Count Good Numbers ([LC 1922](https://leetcode.com/problems/count-good-numbers/)) [DEFER: ALL] |
| Recursive Binary Search | Binary Search ([LC 704](https://leetcode.com/problems/binary-search/)) — Topic 10 [CORE] [REPEAT] | — |
| Divide and Merge | Merge Sort ([GFG](https://www.geeksforgeeks.org/problems/merge-sort/1)) [STUDY: ALL] [REPEAT] | — |
| Divide and Partition | Quick Sort ([GFG](https://www.geeksforgeeks.org/problems/quick-sort/1)) [STUDY: ALL] [REPEAT] | — |
| Divide and Count | Count Inversions ([GFG](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)) [STUDY: Google] [REPEAT]<br>Reverse Pairs ([LC 493](https://leetcode.com/problems/reverse-pairs/)) — Topic 2 [ADD: Google] [REPEAT] | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)) [ADD: Google] |
| Divide and Evaluate | — | Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problems/different-ways-to-add-parentheses/)) [DEFER: ALL] |
| Divide and Conquer on Matrix | — | Construct Quad Tree ([LC 427](https://leetcode.com/problems/construct-quad-tree/)) [DEFER: ALL] |

### D. Pick and Not Pick — Subsequences


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate All Subsequences | Subsets ([LC 78](https://leetcode.com/problems/subsets/)) [CORE] [REPEAT] | — |
| Generate Unique Subsequences | Subsets II ([LC 90](https://leetcode.com/problems/subsets-ii/)) [ADD: Google] | — |
| Generate All Subset Sums | — | Subset Sums ([GFG](https://www.geeksforgeeks.org/problems/subset-sums2234/1)) [DEFER: ALL] |
| Check Existence of Target Sum | Subset Sum Problem ([GFG](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)) — DP collection [DEFER: ALL] | — |
| Count Subsequences With Sum K | Perfect Sum Problem ([GFG](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1)) — DP collection [DEFER: ALL] | — |
| Generate Combinations With Sum K | Combination Sum ([LC 39](https://leetcode.com/problems/combination-sum/)) [CORE] | — |
| Single-Use Elements | Combination Sum II ([LC 40](https://leetcode.com/problems/combination-sum-ii/)) [CORE] | — |
| Fixed Number of Elements | Combination Sum III ([LC 216](https://leetcode.com/problems/combination-sum-iii/)) [DEFER: ALL] | Combinations ([LC 77](https://leetcode.com/problems/combinations/)) [DEFER: ALL] |
| Positive and Negative Choices | Target Sum ([LC 494](https://leetcode.com/problems/target-sum/)) — DP collection [ADD: Google] | — |
| Character-Based Choices | — | Letter Case Permutation ([LC 784](https://leetcode.com/problems/letter-case-permutation/)) [DEFER: ALL] |

### E. Recursion on Stack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Remove and Reinsert | Reverse a Stack ([GFG](https://www.geeksforgeeks.org/problems/reverse-a-stack/1)) [DEFER: ALL] | Insert an Element at the Bottom of Stack ([GFG](https://www.geeksforgeeks.org/problems/insert-an-element-at-the-bottom-of-a-stack/1)) [DEFER: ALL] |
| Recursive Sorted Insertion | — | Sort a Stack ([GFG](https://www.geeksforgeeks.org/problems/sort-a-stack/1)) [DEFER: ALL] |
| Recursive Deletion | — | Delete Middle Element of Stack ([GFG](https://www.geeksforgeeks.org/problems/delete-middle-element-of-a-stack/1)) [DEFER: ALL] |
| Recursive Transfer | Tower of Hanoi ([GFG](https://www.geeksforgeeks.org/problems/tower-of-hanoi-1587115621/1)) [DEFER: ALL] | — |

### F. Recursion on Linked Lists


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Recursive Reversal | Reverse Linked List ([LC 206](https://leetcode.com/problems/reverse-linked-list/)) [CORE] | Reverse Linked List II ([LC 92](https://leetcode.com/problems/reverse-linked-list-ii/)) [CORE] |
| Recursive Merging | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problems/merge-two-sorted-lists/)) [CORE] [REPEAT] | — |
| Recursive Pair Manipulation | — | Swap Nodes in Pairs ([LC 24](https://leetcode.com/problems/swap-nodes-in-pairs/)) [ADD: Amazon, Apple, OpenAI] |
| Recursive Group Manipulation | Reverse Nodes in K-Group ([LC 25](https://leetcode.com/problems/reverse-nodes-in-k-group/)) [ADD: Google, Amazon, Apple, OpenAI] | — |
| Recursive Flattening | Flatten Multilevel Doubly Linked List ([LC 430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/)) [DEFER: ALL] | — |
| Recursive Filtering | — | Remove Linked List Elements ([LC 203](https://leetcode.com/problems/remove-linked-list-elements/)) [DEFER: ALL] |

### G. Recursion to Memoization


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Single or Double Step | Frog Jump ([GFG](https://www.geeksforgeeks.org/problems/geek-jump/1)) [DEFER: ALL] | Climbing Stairs ([LC 70](https://leetcode.com/problems/climbing-stairs/)) [CORE] |
| Pick or Skip | House Robber I ([LC 198](https://leetcode.com/problems/house-robber/)) [CORE] | — |
| Multiple Choices | Coin Change ([LC 322](https://leetcode.com/problems/coin-change/)) [CORE] | — |
| Grid Recursion | Unique Paths I ([LC 62](https://leetcode.com/problems/unique-paths/)) [CORE] [REPEAT]<br>Unique Paths II ([LC 63](https://leetcode.com/problems/unique-paths-ii/)) [DEFER: ALL] [REPEAT] | — |
| String Recursion | Decode Ways ([LC 91](https://leetcode.com/problems/decode-ways/)) [CORE]<br>Regular Expression Matching ([LC 10](https://leetcode.com/problems/regular-expression-matching/)) [ADD: Google] | Wildcard Matching ([LC 44](https://leetcode.com/problems/wildcard-matching/)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Fibonacci Number ([LC 509](https://leetcode.com/problems/fibonacci-number/))<br>Count Good Numbers ([LC 1922](https://leetcode.com/problems/count-good-numbers/))<br>Subset Sums ([GFG](https://www.geeksforgeeks.org/problems/subset-sums2234/1))<br>Combinations ([LC 77](https://leetcode.com/problems/combinations/))<br>Sort a Stack ([GFG](https://www.geeksforgeeks.org/problems/sort-a-stack/1))<br>Delete Middle Element of Stack ([GFG](https://www.geeksforgeeks.org/problems/delete-middle-element-of-a-stack/1))<br>Swap Nodes in Pairs ([LC 24](https://leetcode.com/problems/swap-nodes-in-pairs/))<br>Climbing Stairs ([LC 70](https://leetcode.com/problems/climbing-stairs/)) |
| 🟡 Recommended | Kth Symbol in Grammar ([LC 779](https://leetcode.com/problems/k-th-symbol-in-grammar/))<br>Letter Case Permutation ([LC 784](https://leetcode.com/problems/letter-case-permutation/))<br>Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problems/different-ways-to-add-parentheses/))<br>Reverse Linked List II ([LC 92](https://leetcode.com/problems/reverse-linked-list-ii/)) |
| 🟢 Advanced | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/))<br>Construct Quad Tree ([LC 427](https://leetcode.com/problems/construct-quad-tree/))<br>Wildcard Matching ([LC 44](https://leetcode.com/problems/wildcard-matching/)) |

## 19. Matrix

### A. Matrix Traversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row-wise Traversal | Row-wise Zigzag Traversal ([GFG](https://www.geeksforgeeks.org/problems/print-matrix-in-snake-pattern-1587115621/1)) [DEFER: ALL] | — |
| Diagonal Traversal | JPEG-Style Zigzag Traversal ([LC 498](https://leetcode.com/problems/diagonal-traverse/)) [DEFER: ALL] | Diagonal Traverse II ([LC 1424](https://leetcode.com/problems/diagonal-traverse-ii/)) [DEFER: ALL] |
| Spiral Traversal | Spiral Matrix ([LC 54](https://leetcode.com/problems/spiral-matrix/)) [CORE] | Spiral Matrix II ([LC 59](https://leetcode.com/problems/spiral-matrix-ii/)) [ADD: Apple]<br>Spiral Matrix III ([LC 885](https://leetcode.com/problems/spiral-matrix-iii/)) [DEFER: ALL]<br>Spiral Matrix IV ([LC 2326](https://leetcode.com/problems/spiral-matrix-iv/)) [DEFER: ALL] |
| Diagonal Properties | — | Matrix Diagonal Sum ([LC 1572](https://leetcode.com/problems/matrix-diagonal-sum/)) [DEFER: ALL]<br>Toeplitz Matrix ([LC 766](https://leetcode.com/problems/toeplitz-matrix/)) [DEFER: ALL] |
| Layer-by-Layer Traversal | — | Rotate Array Layers ([LC 1914](https://leetcode.com/problems/cyclically-rotating-a-grid/)) [DEFER: ALL] |

### B. Matrix Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Transpose | — | Transpose Matrix ([LC 867](https://leetcode.com/problems/transpose-matrix/)) [DEFER: ALL] |
| Matrix Rotation | Rotate 90° Clockwise ([LC 48](https://leetcode.com/problems/rotate-image/)) [CORE]<br>Rotate 90° Counterclockwise ([GFG](https://www.geeksforgeeks.org/problems/rotate-by-90-degree-1587115621/1)) [DEFER: ALL]<br>Rotate 180° ([GFG tutorial](https://www.geeksforgeeks.org/dsa/rotate-matrix-180-degree/) — no standalone practice link verified) [DEFER: ALL] | Determine Whether Matrix Can Be Obtained by Rotation ([LC 1886](https://leetcode.com/problems/determine-whether-matrix-can-be-obtained-by-rotation/)) [DEFER: ALL] |
| Matrix Reshaping | — | Reshape the Matrix ([LC 566](https://leetcode.com/problems/reshape-the-matrix/)) [DEFER: ALL] |
| In-place Marking | Set Matrix Zeroes ([LC 73](https://leetcode.com/problems/set-matrix-zeroes/)) [CORE] | Game of Life ([LC 289](https://leetcode.com/problems/game-of-life/)) [ADD: Google, Apple] |
| Matrix Flipping | — | Flipping an Image ([LC 832](https://leetcode.com/problems/flipping-an-image/)) [DEFER: ALL]<br>Score After Flipping Matrix ([LC 861](https://leetcode.com/problems/score-after-flipping-matrix/)) [DEFER: ALL] |
| Matrix Multiplication | — | Sparse Matrix Multiplication ([LC 311](https://leetcode.com/problems/sparse-matrix-multiplication/)) 🔒 [DEFER: ALL] |

### C. Matrix Searching


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Flattened Binary Search | Search a 2D Matrix ([LC 74](https://leetcode.com/problems/search-a-2d-matrix/)) [CORE] | — |
| Staircase Search | Search a 2D Matrix II ([LC 240](https://leetcode.com/problems/search-a-2d-matrix-ii/)) [ADD: Google, Amazon] | Count Negative Numbers in a Sorted Matrix ([LC 1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/)) [DEFER: ALL] |
| Row-wise Binary Search | — | Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/problems/row-with-max-1s0023/1)) [DEFER: ALL] |
| Binary Search on Answers | — | Matrix Median ([GFG](https://www.geeksforgeeks.org/problems/median-in-a-row-wise-sorted-matrix1527/1)) [DEFER: ALL]<br>Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)) [ADD: Google] |
| Peak Finding | Find Peak Element ([LC 162](https://leetcode.com/problems/find-peak-element/)) — prerequisite [ADD: Google, Amazon, Apple] | Find a Peak Element II ([LC 1901](https://leetcode.com/problems/find-a-peak-element-ii/)) [DEFER: ALL] |

### D. Matrix + Hashing


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row and Column Validation | Valid Sudoku ([LC 36](https://leetcode.com/problems/valid-sudoku/)) — Topic 6 [DEFER: ALL] [REPEAT] | Check if Every Row and Column Contains All Numbers ([LC 2133](https://leetcode.com/problems/check-if-every-row-and-column-contains-all-numbers/)) [DEFER: ALL] |
| Row and Column Matching | Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problems/equal-row-and-column-pairs/)) — Topic 6 [DEFER: ALL] [REPEAT] | — |
| Row and Column Frequency | — | Special Positions in a Binary Matrix ([LC 1582](https://leetcode.com/problems/special-positions-in-a-binary-matrix/)) [DEFER: ALL] |

### E. Matrix + Prefix Sum


| Pattern | Existing Problems (Topic 7) | Missing Problems |
| --- | --- | --- |
| 2D Prefix Sum | Range Sum Query 2D ([LC 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)) [ADD: Google, OpenAI] [REPEAT] | — |
| Matrix Range Sum | Matrix Block Sum ([LC 1314](https://leetcode.com/problems/matrix-block-sum/)) [DEFER: ALL] [REPEAT] | — |
| 2D Prefix Sum + HashMap | Number of Submatrices That Sum to Target ([LC 1074](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/)) [ADD: Google] [REPEAT] | — |
| 2D Difference Array | — | Increment Submatrices by One ([LC 2536](https://leetcode.com/problems/increment-submatrices-by-one/)) [DEFER: ALL] |

### F. Matrix + Dynamic Programming and Stack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Grid Path Counting | Unique Paths I ([LC 62](https://leetcode.com/problems/unique-paths/)) [CORE]<br>Unique Paths II ([LC 63](https://leetcode.com/problems/unique-paths-ii/)) [DEFER: ALL] | Minimum Path Sum ([LC 64](https://leetcode.com/problems/minimum-path-sum/)) [CORE] |
| Square Formation | Count Square Submatrices With All Ones ([LC 1277](https://leetcode.com/problems/count-square-submatrices-with-all-ones/)) [DEFER: ALL] | Maximal Square ([LC 221](https://leetcode.com/problems/maximal-square/)) [ADD: Google] |
| Histogram Conversion | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/)) [CORE]<br>Maximal Rectangle ([LC 85](https://leetcode.com/problems/maximal-rectangle/)) [ADD: Google] | — |
| Grid Path Optimization | — | Minimum Falling Path Sum ([LC 931](https://leetcode.com/problems/minimum-falling-path-sum/)) [DEFER: ALL]<br>Triangle ([LC 120](https://leetcode.com/problems/triangle/)) [DEFER: ALL] |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Transpose Matrix ([LC 867](https://leetcode.com/problems/transpose-matrix/))<br>Spiral Matrix II ([LC 59](https://leetcode.com/problems/spiral-matrix-ii/))<br>Game of Life ([LC 289](https://leetcode.com/problems/game-of-life/))<br>Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/problems/row-with-max-1s0023/1))<br>Matrix Median ([GFG](https://www.geeksforgeeks.org/problems/median-in-a-row-wise-sorted-matrix1527/1))<br>Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/))<br>Find a Peak Element II ([LC 1901](https://leetcode.com/problems/find-a-peak-element-ii/)) |
| 🟡 Recommended | Toeplitz Matrix ([LC 766](https://leetcode.com/problems/toeplitz-matrix/))<br>Diagonal Traverse II ([LC 1424](https://leetcode.com/problems/diagonal-traverse-ii/))<br>Count Negative Numbers ([LC 1351](https://leetcode.com/problems/count-negative-numbers-in-a-sorted-matrix/))<br>Determine Matrix Rotation ([LC 1886](https://leetcode.com/problems/determine-whether-matrix-can-be-obtained-by-rotation/))<br>Increment Submatrices by One ([LC 2536](https://leetcode.com/problems/increment-submatrices-by-one/)) |
| 🔵 Cover under DP | Minimum Path Sum ([LC 64](https://leetcode.com/problems/minimum-path-sum/))<br>Maximal Square ([LC 221](https://leetcode.com/problems/maximal-square/))<br>Minimum Falling Path Sum ([LC 931](https://leetcode.com/problems/minimum-falling-path-sum/))<br>Triangle ([LC 120](https://leetcode.com/problems/triangle/)) |

Matrix problems involving BFS, DFS, islands and shortest paths will be covered under Graphs.

## 20. Binary Tree

### A. Tree Traversals — DFS and BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Inorder DFS | Morris Inorder Traversal ([LC 94](https://leetcode.com/problems/binary-tree-inorder-traversal/)) [CORE] | Recursive and Iterative Inorder ([LC 94](https://leetcode.com/problems/binary-tree-inorder-traversal/)) [CORE] [REPEAT] |
| Preorder DFS | — | Preorder Traversal ([LC 144](https://leetcode.com/problems/binary-tree-preorder-traversal/)) [CORE] |
| Postorder DFS | — | Postorder Traversal ([LC 145](https://leetcode.com/problems/binary-tree-postorder-traversal/)) [CORE] |
| Level Order BFS | Level Order Traversal ([LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/)) [CORE] [REPEAT] | Level Order Traversal II ([LC 107](https://leetcode.com/problems/binary-tree-level-order-traversal-ii/)) [DEFER: ALL] |
| Alternating BFS | Zigzag Level Order ([LC 103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)) [ADD: Google] [REPEAT] | — |
| Level Aggregation | — | Average of Levels ([LC 637](https://leetcode.com/problems/average-of-levels-in-binary-tree/)) [DEFER: ALL]<br>Largest Value in Each Tree Row ([LC 515](https://leetcode.com/problems/find-largest-value-in-each-tree-row/)) [DEFER: ALL]<br>Maximum Level Sum ([LC 1161](https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/)) [DEFER: ALL] |
| Level Connection | Connect Nodes at Same Level ([LC 117](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/)) [ADD: Amazon] | Connect Nodes in Perfect Binary Tree ([LC 116](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/)) [DEFER: ALL] |

### B. Tree Views and Coordinate Tracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| First Node at Each Level | Left View ([GFG](https://www.geeksforgeeks.org/problems/left-view-of-binary-tree/1)) [DEFER: ALL] | Find Bottom Left Tree Value ([LC 513](https://leetcode.com/problems/find-bottom-left-tree-value/)) [DEFER: ALL] |
| Last Node at Each Level | Right View ([LC 199](https://leetcode.com/problems/binary-tree-right-side-view/)) [ADD: Google, Amazon, Apple] | — |
| Horizontal Distance — First Occurrence | Top View ([GFG](https://www.geeksforgeeks.org/problems/top-view-of-binary-tree/1)) [DEFER: ALL] | — |
| Horizontal Distance — Last Occurrence | Bottom View ([GFG](https://www.geeksforgeeks.org/problems/bottom-view-of-binary-tree/1)) [DEFER: ALL] | — |
| Vertical Ordering | Vertical Order Traversal ([LC 987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/)) [ADD: Google] | Binary Tree Vertical Order Traversal ([LC 314](https://leetcode.com/problems/binary-tree-vertical-order-traversal/)) 🔒 [DEFER: ALL] |
| Boundary Traversal | Boundary Traversal ([GFG](https://www.geeksforgeeks.org/problems/boundary-traversal-of-binary-tree/1)) [DEFER: ALL] | — |
| Diagonal Traversal | — | Diagonal Traversal ([GFG](https://www.geeksforgeeks.org/problems/diagonal-traversal-of-binary-tree/1)) [DEFER: ALL] |
| Positional Indexing | — | Maximum Width of Binary Tree ([LC 662](https://leetcode.com/problems/maximum-width-of-binary-tree/)) [ADD: Google] |

### C. Bottom-Up DFS — Height and Tree DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Height Calculation | Maximum Depth ([LC 104](https://leetcode.com/problems/maximum-depth-of-binary-tree/)) [CORE] | Minimum Depth ([LC 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/)) [ADD: Amazon] |
| Height Difference | — | Balanced Binary Tree ([LC 110](https://leetcode.com/problems/balanced-binary-tree/)) [CORE] |
| Combine Left and Right Heights | Diameter of Binary Tree ([LC 543](https://leetcode.com/problems/diameter-of-binary-tree/)) [CORE] | Longest Univalue Path ([LC 687](https://leetcode.com/problems/longest-univalue-path/)) [DEFER: ALL] |
| Maximum Path Contribution | Binary Tree Maximum Path Sum ([LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/)) [CORE] | — |
| Subtree Sum | — | Binary Tree Tilt ([LC 563](https://leetcode.com/problems/binary-tree-tilt/)) [DEFER: ALL]<br>Most Frequent Subtree Sum ([LC 508](https://leetcode.com/problems/most-frequent-subtree-sum/)) [DEFER: ALL] |
| Subtree Aggregation | — | Count Nodes Equal to Average of Subtree ([LC 2265](https://leetcode.com/problems/count-nodes-equal-to-average-of-subtree/)) [DEFER: ALL] |
| Tree DP — Pick or Skip | — | House Robber III ([LC 337](https://leetcode.com/problems/house-robber-iii/)) [ADD: Google] |
| Tree DP — State Management | — | Binary Tree Cameras ([LC 968](https://leetcode.com/problems/binary-tree-cameras/)) [ADD: Google] |
| Subtree Redistribution | — | Distribute Coins in Binary Tree ([LC 979](https://leetcode.com/problems/distribute-coins-in-binary-tree/)) [DEFER: ALL] |

### D. Tree Comparison and Structural Validation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Identical Structure | Same Tree ([LC 100](https://leetcode.com/problems/same-tree/)) [DEFER: ALL] | Subtree of Another Tree ([LC 572](https://leetcode.com/problems/subtree-of-another-tree/)) [ADD: Google, Amazon] |
| Mirror Comparison | Symmetric Tree ([LC 101](https://leetcode.com/problems/symmetric-tree/)) [ADD: Amazon, Apple] | Flip Equivalent Binary Trees ([LC 951](https://leetcode.com/problems/flip-equivalent-binary-trees/)) [DEFER: ALL] |
| Leaf Comparison | — | Leaf-Similar Trees ([LC 872](https://leetcode.com/problems/leaf-similar-trees/)) [DEFER: ALL] |
| Tree Inversion | Invert Binary Tree ([LC 226](https://leetcode.com/problems/invert-binary-tree/)) [CORE] | Merge Two Binary Trees ([LC 617](https://leetcode.com/problems/merge-two-binary-trees/)) [DEFER: ALL] |
| Complete Tree Validation | — | Check Completeness of Binary Tree ([LC 958](https://leetcode.com/problems/check-completeness-of-a-binary-tree/)) [DEFER: ALL] |
| Complete Tree Counting | — | Count Complete Tree Nodes ([LC 222](https://leetcode.com/problems/count-complete-tree-nodes/)) [DEFER: ALL] |
| Duplicate Subtree Detection | — | Find Duplicate Subtrees ([LC 652](https://leetcode.com/problems/find-duplicate-subtrees/)) [ADD: Google] |
| Tree Validation | — | Validate Binary Tree Nodes ([LC 1361](https://leetcode.com/problems/validate-binary-tree-nodes/)) [DEFER: ALL] |

### E. Root-to-Leaf Paths and Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate All Paths | Binary Tree Paths ([LC 257](https://leetcode.com/problems/binary-tree-paths/)) [DEFER: ALL] | — |
| Path Sum — Existence | Path Sum I ([LC 112](https://leetcode.com/problems/path-sum/)) [CORE] | — |
| Path Sum — Generate Paths | Path Sum II ([LC 113](https://leetcode.com/problems/path-sum-ii/)) [ADD: Google, Amazon] | — |
| Path Sum — Count Paths | Path Sum III ([LC 437](https://leetcode.com/problems/path-sum-iii/)) [ADD: Google] [REPEAT] | — |
| Path Number Construction | — | Sum Root to Leaf Numbers ([LC 129](https://leetcode.com/problems/sum-root-to-leaf-numbers/)) [ADD: Amazon]<br>Sum of Root to Leaf Binary Numbers ([LC 1022](https://leetcode.com/problems/sum-of-root-to-leaf-binary-numbers/)) [DEFER: ALL] |
| Running Maximum | — | Count Good Nodes in Binary Tree ([LC 1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/)) [DEFER: ALL] |
| Running Minimum and Maximum | — | Maximum Difference Between Node and Ancestor ([LC 1026](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/)) [DEFER: ALL] |
| Path + Bitmask | — | Pseudo-Palindromic Paths ([LC 1457](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/)) [DEFER: ALL] |
| Alternating Path | — | Longest ZigZag Path in Binary Tree ([LC 1372](https://leetcode.com/problems/longest-zigzag-path-in-a-binary-tree/)) [DEFER: ALL] |

### F. Lowest Common Ancestor and Relationships


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lowest Common Ancestor | LCA of Binary Tree ([LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)) [CORE] | LCA of Deepest Leaves ([LC 1123](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/)) [DEFER: ALL] |
| Distance Between Nodes | — | Find Distance in Binary Tree ([LC 1740](https://leetcode.com/problems/find-distance-in-a-binary-tree/)) 🔒 [DEFER: ALL] |
| Path Between Nodes | — | Step-by-Step Directions Between Two Nodes ([LC 2096](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/)) [ADD: Google] |
| Parent and Depth Tracking | — | Cousins in Binary Tree ([LC 993](https://leetcode.com/problems/cousins-in-binary-tree/)) [DEFER: ALL]<br>Cousins in Binary Tree II ([LC 2641](https://leetcode.com/problems/cousins-in-binary-tree-ii/)) [DEFER: ALL] |

### G. Binary Tree as an Undirected Graph


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Parent Mapping + BFS | All Nodes Distance K ([LC 863](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/)) [ADD: Google, Amazon] | — |
| Infection Propagation | Burning Tree ([GFG](https://www.geeksforgeeks.org/problems/burning-tree/1)) [DEFER: ALL] | Amount of Time for Binary Tree to Be Infected ([LC 2385](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/)) — equivalent [DEFER: ALL] |
| Nearest Target BFS | — | Closest Leaf in Binary Tree ([LC 742](https://leetcode.com/problems/closest-leaf-in-a-binary-tree/)) 🔒 [DEFER: ALL] |

### H. Tree Construction and Serialization


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Preorder + Inorder | Construct Binary Tree ([LC 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)) [CORE] | — |
| Inorder + Postorder | Construct Binary Tree ([LC 106](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/)) [ADD: Google] | — |
| Preorder + Postorder | — | Construct Binary Tree ([LC 889](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/)) [DEFER: ALL] |
| Depth-Based Construction | — | Recover Tree From Preorder Traversal ([LC 1028](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/)) [DEFER: ALL] |
| Parent-Child Mapping | — | Create Binary Tree From Descriptions ([LC 2196](https://leetcode.com/problems/create-binary-tree-from-descriptions/)) [DEFER: ALL] |
| Serialization | Serialize and Deserialize Binary Tree ([LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)) [CORE] | Verify Preorder Serialization ([LC 331](https://leetcode.com/problems/verify-preorder-serialization-of-a-binary-tree/)) [DEFER: ALL] |

### I. Tree Transformation and Modification


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Preorder Flattening | Flatten Binary Tree to Linked List ([LC 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)) [ADD: Google, Amazon, Apple] | — |
| Inorder Flattening | Binary Tree to Doubly Linked List ([GFG](https://www.geeksforgeeks.org/problems/binary-tree-to-dll/1)) [DEFER: ALL] | — |
| Subtree Pruning | — | Binary Tree Pruning ([LC 814](https://leetcode.com/problems/binary-tree-pruning/)) [DEFER: ALL] |
| Leaf Deletion | — | Delete Leaves With a Given Value ([LC 1325](https://leetcode.com/problems/delete-leaves-with-a-given-value/)) [DEFER: ALL] |
| Node Deletion | — | Delete Nodes and Return Forest ([LC 1110](https://leetcode.com/problems/delete-nodes-and-return-forest/)) [DEFER: ALL] |
| Row Modification | — | Add One Row to Tree ([LC 623](https://leetcode.com/problems/add-one-row-to-tree/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Preorder Traversal ([LC 144](https://leetcode.com/problems/binary-tree-preorder-traversal/))<br>Postorder Traversal ([LC 145](https://leetcode.com/problems/binary-tree-postorder-traversal/))<br>Balanced Binary Tree ([LC 110](https://leetcode.com/problems/balanced-binary-tree/))<br>Maximum Width of Binary Tree ([LC 662](https://leetcode.com/problems/maximum-width-of-binary-tree/))<br>Subtree of Another Tree ([LC 572](https://leetcode.com/problems/subtree-of-another-tree/))<br>Count Complete Tree Nodes ([LC 222](https://leetcode.com/problems/count-complete-tree-nodes/))<br>Count Good Nodes ([LC 1448](https://leetcode.com/problems/count-good-nodes-in-binary-tree/))<br>Sum Root to Leaf Numbers ([LC 129](https://leetcode.com/problems/sum-root-to-leaf-numbers/))<br>House Robber III ([LC 337](https://leetcode.com/problems/house-robber-iii/))<br>Delete Nodes and Return Forest ([LC 1110](https://leetcode.com/problems/delete-nodes-and-return-forest/)) |
| 🟡 Recommended | Minimum Depth ([LC 111](https://leetcode.com/problems/minimum-depth-of-binary-tree/))<br>Longest Univalue Path ([LC 687](https://leetcode.com/problems/longest-univalue-path/))<br>Check Completeness ([LC 958](https://leetcode.com/problems/check-completeness-of-a-binary-tree/))<br>Find Duplicate Subtrees ([LC 652](https://leetcode.com/problems/find-duplicate-subtrees/))<br>Maximum Ancestor Difference ([LC 1026](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/))<br>LCA of Deepest Leaves ([LC 1123](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/))<br>Binary Tree Pruning ([LC 814](https://leetcode.com/problems/binary-tree-pruning/))<br>Step-by-Step Directions ([LC 2096](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/)) |
| 🟢 Advanced | Binary Tree Cameras ([LC 968](https://leetcode.com/problems/binary-tree-cameras/))<br>Distribute Coins ([LC 979](https://leetcode.com/problems/distribute-coins-in-binary-tree/))<br>Recover Tree From Preorder ([LC 1028](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/))<br>Pseudo-Palindromic Paths ([LC 1457](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/)) |

Your existing Binary Tree collection already has strong coverage. Focus primarily on the 10 must-do additions and revise their related existing problems together.

## 21. Binary Search Tree (BST)

### A. Basic BST Operations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| BST Search | — | Search in a BST ([LC 700](https://leetcode.com/problems/search-in-a-binary-search-tree/)) [ADD: Apple] |
| Minimum and Maximum | — | Minimum Element in BST ([GFG](https://www.geeksforgeeks.org/problems/minimum-element-in-bst/1)) [DEFER: ALL] |
| BST Insertion | — | Insert Into a BST ([LC 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/)) [ADD: Apple] |
| BST Deletion | — | Delete Node in a BST ([LC 450](https://leetcode.com/problems/delete-node-in-a-bst/)) [ADD: Google, Apple] |
| Range-Based Deletion | — | Trim a BST ([LC 669](https://leetcode.com/problems/trim-a-binary-search-tree/)) [DEFER: ALL] |
| Range-Based Traversal | — | Range Sum of BST ([LC 938](https://leetcode.com/problems/range-sum-of-bst/)) [ADD: Apple] |

### B. Floor, Ceil, Predecessor and Successor


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Floor — Largest ≤ Target | — | Floor in BST ([GFG](https://www.geeksforgeeks.org/problems/closest-neighbor-in-bst/1)) [DEFER: ALL] |
| Ceil — Smallest ≥ Target | — | Ceil in BST ([GFG](https://www.geeksforgeeks.org/problems/implementing-ceil-in-bst/1)) [DEFER: ALL] |
| Predecessor and Successor | Inorder Predecessor and Successor ([GFG](https://www.geeksforgeeks.org/problems/predecessor-and-successor/1)) [STUDY: Google] | — |
| Closest Value | — | Closest BST Value ([LC 270](https://leetcode.com/problems/closest-binary-search-tree-value/)) 🔒 [DEFER: ALL] |
| Multiple Floor and Ceil Queries | — | Closest Nodes Queries in BST ([LC 2476](https://leetcode.com/problems/closest-nodes-queries-in-a-binary-search-tree/)) [DEFER: ALL] |

### C. Inorder Traversal — Sorted Property


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Kth Smallest — Inorder | Kth Smallest Element in BST ([LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)) [CORE] | — |
| Kth Largest — Reverse Inorder | — | Kth Largest Element in BST ([GFG](https://www.geeksforgeeks.org/problems/kth-largest-element-in-bst/1)) [DEFER: ALL] |
| Adjacent Element Difference | — | Minimum Absolute Difference in BST ([LC 530](https://leetcode.com/problems/minimum-absolute-difference-in-bst/)) [DEFER: ALL]<br>Minimum Distance Between BST Nodes ([LC 783](https://leetcode.com/problems/minimum-distance-between-bst-nodes/)) [DEFER: ALL] |
| Frequency Tracking | — | Find Mode in BST ([LC 501](https://leetcode.com/problems/find-mode-in-binary-search-tree/)) [DEFER: ALL] |
| Reverse Inorder + Running Sum | — | Convert BST to Greater Tree ([LC 538](https://leetcode.com/problems/convert-bst-to-greater-tree/)) [DEFER: ALL]<br>BST to Greater Sum Tree ([LC 1038](https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/)) [DEFER: ALL] |
| Two Sorted Traversals | — | All Elements in Two BSTs ([LC 1305](https://leetcode.com/problems/all-elements-in-two-binary-search-trees/)) [DEFER: ALL] |

### D. BST Validation and Recovery


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum and Maximum Bounds | Validate BST ([LC 98](https://leetcode.com/problems/validate-binary-search-tree/)) [CORE] | — |
| Inorder Violation Detection | — | Recover BST ([LC 99](https://leetcode.com/problems/recover-binary-search-tree/)) [ADD: Google] |
| Preorder Validation | — | Verify Preorder Sequence in BST ([LC 255](https://leetcode.com/problems/verify-preorder-sequence-in-binary-search-tree/)) 🔒 [DEFER: ALL] |
| Bottom-Up BST Validation | — | Largest BST in Binary Tree ([GFG](https://www.geeksforgeeks.org/problems/largest-bst/1)) [DEFER: ALL] |
| Bottom-Up BST Validation + Sum | — | Maximum Sum BST in Binary Tree ([LC 1373](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree/)) [DEFER: ALL] |

### E. BST Construction and Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Sorted Array to BST | Convert Sorted Array to BST ([LC 108](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/)) [ADD: Apple] | Convert Sorted List to BST ([LC 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/)) [DEFER: ALL] |
| Preorder Construction | — | Construct BST From Preorder Traversal ([LC 1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/)) [ADD: Google] |
| Balanced BST Construction | — | Balance a BST ([LC 1382](https://leetcode.com/problems/balance-a-binary-search-tree/)) [DEFER: ALL] |
| BST Flattening | Flatten BST to Sorted List ([GFG](https://www.geeksforgeeks.org/problems/flatten-bst-to-sorted-list--111950/1)) [DEFER: ALL] | — |
| Circular Doubly Linked List | Binary Tree to DLL ([GFG](https://www.geeksforgeeks.org/problems/binary-tree-to-dll/1)) — prerequisite [DEFER: ALL] [REPEAT] | Convert BST to Sorted Circular DLL ([LC 426](https://leetcode.com/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/)) 🔒 [DEFER: ALL] |
| Serialization | Serialize and Deserialize Binary Tree ([LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)) — prerequisite [CORE] [REPEAT] | Serialize and Deserialize BST ([LC 449](https://leetcode.com/problems/serialize-and-deserialize-bst/)) [DEFER: ALL] |

### F. BST Iterator and Two Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lazy Inorder Traversal | — | BST Iterator ([LC 173](https://leetcode.com/problems/binary-search-tree-iterator/)) [ADD: Google, Amazon, Apple, OpenAI] |
| Bidirectional Iterator | — | BST Iterator II ([LC 1586](https://leetcode.com/problems/binary-search-tree-iterator-ii/)) 🔒 [DEFER: ALL] |
| Two Pointers Using Two Iterators | Two Sum ([LC 1](https://leetcode.com/problems/two-sum/)) — prerequisite [CORE] [REPEAT] | Two Sum IV — Input Is a BST ([LC 653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/)) [DEFER: ALL] |
| Two Separate BSTs | — | Two Sum BSTs ([LC 1214](https://leetcode.com/problems/two-sum-bsts/)) 🔒 [DEFER: ALL] |

### G. BST Relationships and Dynamic Programming


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lowest Common Ancestor | LCA of BST ([LC 235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)) [DEFER: ALL] | — |
| Counting Unique Structures | — | Unique BSTs ([LC 96](https://leetcode.com/problems/unique-binary-search-trees/)) [ADD: Google] |
| Generating Unique Structures | — | Unique BSTs II ([LC 95](https://leetcode.com/problems/unique-binary-search-trees-ii/)) [DEFER: ALL] |
| BST Combinatorics | — | Number of Ways to Reorder Array to Get Same BST ([LC 1569](https://leetcode.com/problems/number-of-ways-to-reorder-array-to-get-same-bst/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Search in BST ([LC 700](https://leetcode.com/problems/search-in-a-binary-search-tree/))<br>Insert Into BST ([LC 701](https://leetcode.com/problems/insert-into-a-binary-search-tree/))<br>Delete Node in BST ([LC 450](https://leetcode.com/problems/delete-node-in-a-bst/))<br>Floor in BST ([GFG](https://www.geeksforgeeks.org/problems/closest-neighbor-in-bst/1))<br>Ceil in BST ([GFG](https://www.geeksforgeeks.org/problems/implementing-ceil-in-bst/1))<br>Kth Largest in BST ([GFG](https://www.geeksforgeeks.org/problems/kth-largest-element-in-bst/1))<br>Recover BST ([LC 99](https://leetcode.com/problems/recover-binary-search-tree/))<br>Construct BST From Preorder ([LC 1008](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/))<br>BST Iterator ([LC 173](https://leetcode.com/problems/binary-search-tree-iterator/))<br>Two Sum IV ([LC 653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/))<br>Largest BST in Binary Tree ([GFG](https://www.geeksforgeeks.org/problems/largest-bst/1)) |
| 🟡 Recommended | Trim BST ([LC 669](https://leetcode.com/problems/trim-a-binary-search-tree/))<br>Range Sum of BST ([LC 938](https://leetcode.com/problems/range-sum-of-bst/))<br>Minimum Absolute Difference ([LC 530](https://leetcode.com/problems/minimum-absolute-difference-in-bst/))<br>Convert BST to Greater Tree ([LC 538](https://leetcode.com/problems/convert-bst-to-greater-tree/))<br>Balance BST ([LC 1382](https://leetcode.com/problems/balance-a-binary-search-tree/))<br>Convert Sorted List to BST ([LC 109](https://leetcode.com/problems/convert-sorted-list-to-binary-search-tree/))<br>Serialize and Deserialize BST ([LC 449](https://leetcode.com/problems/serialize-and-deserialize-bst/)) |
| 🟢 Advanced | Maximum Sum BST ([LC 1373](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree/))<br>Unique BSTs ([LC 96](https://leetcode.com/problems/unique-binary-search-trees/))<br>Unique BSTs II ([LC 95](https://leetcode.com/problems/unique-binary-search-trees-ii/))<br>Reorder Array to Get Same BST ([LC 1569](https://leetcode.com/problems/number-of-ways-to-reorder-array-to-get-same-bst/)) |

Equivalent problems — solve only one from each pair:

- LC 530 and LC 783

- LC 538 and LC 1038

## 22. Trie (Prefix Tree)

Your existing collection doesn't have a dedicated Trie section, so we'll start with the fundamentals.

### A. Basic Trie Operations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Trie Implementation | — | Implement Trie — Insert, Search, StartsWith ([LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/)) [CORE] |
| Trie with Frequency Counting | — | Implement Trie II — Count Words, Count Prefixes, Erase ([LC 1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/)) 🔒 [DEFER: ALL] |
| Wildcard Search | — | Design Add and Search Words Data Structure ([LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/)) [CORE] |
| Prefix Value Aggregation | — | Map Sum Pairs ([LC 677](https://leetcode.com/problems/map-sum-pairs/)) [DEFER: ALL] |
| Prefix Counting | — | Counting Words With a Given Prefix ([LC 2185](https://leetcode.com/problems/counting-words-with-a-given-prefix/)) [DEFER: ALL] |

### B. Trie + Prefix Matching


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Common Prefix | Longest Common Prefix ([LC 14](https://leetcode.com/problems/longest-common-prefix/)) — Topic 8 [CORE] [REPEAT] | — |
| Shortest Matching Prefix | — | Replace Words ([LC 648](https://leetcode.com/problems/replace-words/)) [DEFER: ALL] |
| All Prefixes Exist | — | Longest Word in Dictionary ([LC 720](https://leetcode.com/problems/longest-word-in-dictionary/)) [DEFER: ALL] |
| Autocomplete Suggestions | — | Search Suggestions System ([LC 1268](https://leetcode.com/problems/search-suggestions-system/)) [ADD: Google, Amazon] |
| Prefix Score Calculation | — | Sum of Prefix Scores of Strings ([LC 2416](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/)) [DEFER: ALL] |
| Folder Prefix Matching | — | Remove Sub-Folders From the Filesystem ([LC 1233](https://leetcode.com/problems/remove-sub-folders-from-the-filesystem/)) [DEFER: ALL] |
| Numeric Prefix Matching | — | Find the Length of the Longest Common Prefix ([LC 3043](https://leetcode.com/problems/find-the-length-of-the-longest-common-prefix/)) [DEFER: ALL] |

### C. Trie + DFS and Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Grid Backtracking | — | Word Search I ([LC 79](https://leetcode.com/problems/word-search/)) — prerequisite [CORE] |
| Trie + Grid Backtracking | — | Word Search II ([LC 212](https://leetcode.com/problems/word-search-ii/)) [CORE] |
| Trie + Recursive Segmentation | — | Word Break ([LC 139](https://leetcode.com/problems/word-break/)) [CORE] |
| Trie + Generate All Sentences | — | Word Break II ([LC 140](https://leetcode.com/problems/word-break-ii/)) [ADD: Google] |
| Trie + Memoization | — | Concatenated Words ([LC 472](https://leetcode.com/problems/concatenated-words/)) [ADD: Google] |
| Trie + Prefix Backtracking | — | Word Squares ([LC 425](https://leetcode.com/problems/word-squares/)) 🔒 [DEFER: ALL] |

### D. Trie + Suffix and String Matching


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Reverse Trie | — | Short Encoding of Words ([LC 820](https://leetcode.com/problems/short-encoding-of-words/)) [DEFER: ALL] |
| Reverse Trie + Stream | — | Stream of Characters ([LC 1032](https://leetcode.com/problems/stream-of-characters/)) [DEFER: ALL] |
| Prefix and Suffix Search | — | Prefix and Suffix Search ([LC 745](https://leetcode.com/problems/prefix-and-suffix-search/)) [DEFER: ALL] |
| Longest Common Suffix | — | Longest Common Suffix Queries ([LC 3093](https://leetcode.com/problems/longest-common-suffix-queries/)) [DEFER: ALL] |
| Trie + Palindrome | — | Palindrome Pairs ([LC 336](https://leetcode.com/problems/palindrome-pairs/)) [DEFER: ALL] |
| Distinct Substring Counting | — | Count Different Substrings ([GFG](https://www.geeksforgeeks.org/problems/count-of-distinct-substrings/1)) [DEFER: ALL] |

### E. Binary Trie — Bit Manipulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum XOR Pair | Single Number I ([LC 136](https://leetcode.com/problems/single-number/)) — XOR prerequisite [CORE] | Maximum XOR of Two Numbers in an Array ([LC 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)) [ADD: Google] |
| Maximum XOR With Constraint | — | Maximum XOR With an Element From Array ([LC 1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/)) [DEFER: ALL] |
| XOR Range Counting | — | Count Pairs With XOR in a Range ([LC 1803](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/)) [DEFER: ALL] |
| Prefix XOR + Binary Trie | — | Maximum XOR Subarray ([GFG tutorial](https://www.geeksforgeeks.org/dsa/find-the-maximum-subarray-xor-in-a-given-array/) — no standalone practice link verified) [DEFER: ALL] |
| Binary Trie + Sliding Window | — | Maximum Strong Pair XOR II ([LC 2935](https://leetcode.com/problems/maximum-strong-pair-xor-ii/)) [DEFER: ALL] |
| Binary Trie + Tree DFS | — | Maximum Genetic Difference Query ([LC 1938](https://leetcode.com/problems/maximum-genetic-difference-query/)) [DEFER: ALL] |

### F. Trie-Based Design Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Autocomplete + Frequency Ranking | — | Design Search Autocomplete System ([LC 642](https://leetcode.com/problems/design-search-autocomplete-system/)) 🔒 [ADD: Google] |
| File System Hierarchy | — | Design File System ([LC 1166](https://leetcode.com/problems/design-file-system/)) 🔒 [DEFER: ALL] |
| In-Memory Directory Structure | — | Design In-Memory File System ([LC 588](https://leetcode.com/problems/design-in-memory-file-system/)) 🔒 [ADD: Google] |
| Dictionary With One Modification | — | Implement Magic Dictionary ([LC 676](https://leetcode.com/problems/implement-magic-dictionary/)) [DEFER: ALL] |

Recommended priority — In this order


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Implement Trie ([LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/)) | 🔴 Must do |
| 2 | Implement Trie II ([LC 1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/)) 🔒 | 🔴 Must do |
| 3 | Longest Common Prefix ([LC 14](https://leetcode.com/problems/longest-common-prefix/)) | 🔴 Must do |
| 4 | Design Add and Search Words ([LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/)) | 🔴 Must do |
| 5 | Replace Words ([LC 648](https://leetcode.com/problems/replace-words/)) | 🔴 Must do |
| 6 | Longest Word in Dictionary ([LC 720](https://leetcode.com/problems/longest-word-in-dictionary/)) | 🔴 Must do |
| 7 | Search Suggestions System ([LC 1268](https://leetcode.com/problems/search-suggestions-system/)) | 🔴 Must do |
| 8 | Word Search I ([LC 79](https://leetcode.com/problems/word-search/)) | 🔴 Must do |
| 9 | Word Search II ([LC 212](https://leetcode.com/problems/word-search-ii/)) | 🔴 Must do |
| 10 | Maximum XOR of Two Numbers ([LC 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)) | 🔴 Must do |
| 11 | Maximum XOR With an Element From Array ([LC 1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/)) | 🔴 Must do |
| 12 | Map Sum Pairs ([LC 677](https://leetcode.com/problems/map-sum-pairs/)) | 🟡 Recommended |
| 13 | Sum of Prefix Scores ([LC 2416](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/)) | 🟡 Recommended |
| 14 | Count Distinct Substrings ([GFG](https://www.geeksforgeeks.org/problems/count-of-distinct-substrings/1)) | 🟡 Recommended |
| 15 | Word Break ([LC 139](https://leetcode.com/problems/word-break/)) | 🟡 Recommended |
| 16 | Short Encoding of Words ([LC 820](https://leetcode.com/problems/short-encoding-of-words/)) | 🟡 Recommended |
| 17 | Stream of Characters ([LC 1032](https://leetcode.com/problems/stream-of-characters/)) | 🟢 Advanced |
| 18 | Palindrome Pairs ([LC 336](https://leetcode.com/problems/palindrome-pairs/)) | 🟢 Advanced |
| 19 | Count Pairs With XOR in a Range ([LC 1803](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/)) | 🟢 Advanced |
| 20 | Design Search Autocomplete System ([LC 642](https://leetcode.com/problems/design-search-autocomplete-system/)) 🔒 | 🟢 Advanced |

🔒 = LeetCode Premium

## 23. Backtracking

### A. Subsets and Subsequences


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Pick and Not Pick | Subsets ([LC 78](https://leetcode.com/problems/subsets/)) [CORE] [REPEAT] | — |
| Duplicate Handling | Subsets II ([LC 90](https://leetcode.com/problems/subsets-ii/)) [ADD: Google] [REPEAT] | — |
| Fixed-Size Selection | Combinations ([LC 77](https://leetcode.com/problems/combinations/)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Non-Decreasing Selection | — | Non-Decreasing Subsequences ([LC 491](https://leetcode.com/problems/non-decreasing-subsequences/)) [DEFER: ALL] |
| Character-Based Selection | Letter Case Permutation ([LC 784](https://leetcode.com/problems/letter-case-permutation/)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Unique Character Selection | Maximum Length of Concatenated String With Unique Characters ([LC 1239](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/)) — Topic 5 [DEFER: ALL] [REPEAT] | — |

### B. Combination Sum


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Unlimited Element Reuse | Combination Sum I ([LC 39](https://leetcode.com/problems/combination-sum/)) [CORE] [REPEAT] | — |
| Single Use + Duplicate Handling | Combination Sum II ([LC 40](https://leetcode.com/problems/combination-sum-ii/)) [CORE] [REPEAT] | — |
| Fixed Count + Target Sum | Combination Sum III ([LC 216](https://leetcode.com/problems/combination-sum-iii/)) [DEFER: ALL] [REPEAT] | — |
| Ordered Combination Counting | — | Combination Sum IV ([LC 377](https://leetcode.com/problems/combination-sum-iv/)) — DP preferred [DEFER: ALL] |
| Multiple Choice Generation | Letter Combinations of Phone Number ([LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)) [CORE] | Binary Watch ([LC 401](https://leetcode.com/problems/binary-watch/)) [DEFER: ALL] |

### C. Permutations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Swap-Based Permutations | String Permutations ([GFG](https://www.geeksforgeeks.org/problems/permutations-of-a-given-string2041/1)) [DEFER: ALL] | Permutations I ([LC 46](https://leetcode.com/problems/permutations/)) [CORE] |
| Duplicate Handling | Permutations II ([LC 47](https://leetcode.com/problems/permutations-ii/)) [CORE] | — |
| Partial Permutations | — | Letter Tile Possibilities ([LC 1079](https://leetcode.com/problems/letter-tile-possibilities/)) [DEFER: ALL] |
| Constraint-Based Permutations | Beautiful Arrangement ([LC 526](https://leetcode.com/problems/beautiful-arrangement/)) — Topic 5 [DEFER: ALL] [REPEAT] | — |
| Mathematical Permutation Selection | Next Permutation ([LC 31](https://leetcode.com/problems/next-permutation/)) — related prerequisite [CORE] [REPEAT] | Permutation Sequence ([LC 60](https://leetcode.com/problems/permutation-sequence/)) — factorial approach preferred [DEFER: ALL] |

### D. String Partitioning


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Palindrome Partitioning | — | Palindrome Partitioning ([LC 131](https://leetcode.com/problems/palindrome-partitioning/)) [CORE] |
| Fixed Number of Partitions | — | Restore IP Addresses ([LC 93](https://leetcode.com/problems/restore-ip-addresses/)) [ADD: Google] |
| Dictionary-Based Partitioning | Word Break I ([LC 139](https://leetcode.com/problems/word-break/)) — Topic 22 [CORE] [REPEAT] | — |
| Generate All Valid Partitions | Word Break II ([LC 140](https://leetcode.com/problems/word-break-ii/)) — Topic 22 [ADD: Google] [REPEAT] | — |
| Unique Substring Partitioning | — | Split a String Into Maximum Number of Unique Substrings ([LC 1593](https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/)) [DEFER: ALL] |
| Numerical Sequence Partitioning | — | Split Array Into Fibonacci Sequence ([LC 842](https://leetcode.com/problems/split-array-into-fibonacci-sequence/)) [DEFER: ALL]<br>Additive Number ([LC 306](https://leetcode.com/problems/additive-number/)) [DEFER: ALL] |

### E. Grid and Matrix Backtracking


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Four-Direction Path Exploration | Rat in a Maze ([GFG](https://www.geeksforgeeks.org/problems/rat-in-a-maze-problem/1)) [DEFER: ALL] | — |
| Grid + Character Matching | Word Search I ([LC 79](https://leetcode.com/problems/word-search/)) — Topic 22 [CORE] [REPEAT] | Robot Room Cleaner ([LC 489](https://leetcode.com/problems/robot-room-cleaner/)) 🔒 [NEW] [ADD: Google] |
| Grid + Trie | Word Search II ([LC 212](https://leetcode.com/problems/word-search-ii/)) — Topic 22 [CORE] [REPEAT] | — |
| Visit Every Non-Obstacle Cell | — | Unique Paths III ([LC 980](https://leetcode.com/problems/unique-paths-iii/)) [DEFER: ALL] |
| Maximum Path Collection | — | Path With Maximum Gold ([LC 1219](https://leetcode.com/problems/path-with-maximum-gold/)) [DEFER: ALL] |
| Grid Word Placement | — | Crossword Puzzle ([GFG tutorial](https://www.geeksforgeeks.org/dsa/solve-crossword-puzzle/) — no standalone practice link verified) [DEFER: ALL] |
| Knight Movement | — | Knight's Tour ([GFG tutorial](https://www.geeksforgeeks.org/dsa/the-knights-tour-problem/) — no standalone practice link verified) [DEFER: ALL] |

### F. Constraint Satisfaction


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row, Column and Diagonal Constraints | N-Queens I ([LC 51](https://leetcode.com/problems/n-queens/)) [ADD: Google] | N-Queens II ([LC 52](https://leetcode.com/problems/n-queens-ii/)) [DEFER: ALL] |
| Row, Column and Subgrid Constraints | Sudoku Solver ([LC 37](https://leetcode.com/problems/sudoku-solver/)) [ADD: Google] | Valid Sudoku ([LC 36](https://leetcode.com/problems/valid-sudoku/)) — Topic 6 prerequisite [DEFER: ALL] [REPEAT] |
| Graph Coloring | — | M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)) [DEFER: ALL] |
| Hamiltonian Path | — | Hamiltonian Cycle ([GFG tutorial](https://www.geeksforgeeks.org/dsa/hamiltonian-path-cycle-in-python/) — no standalone practice link verified) [DEFER: ALL] |
| Character-to-Digit Assignment | — | Verbal Arithmetic Puzzle ([LC 1307](https://leetcode.com/problems/verbal-arithmetic-puzzle/)) [DEFER: ALL] |

### G. Parentheses and Expression Generation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Balanced Generation | Generate Parentheses ([LC 22](https://leetcode.com/problems/generate-parentheses/)) [CORE] | — |
| Remove Invalid Characters | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | Remove Invalid Parentheses ([LC 301](https://leetcode.com/problems/remove-invalid-parentheses/)) [ADD: Google] |
| Operator Placement | — | Expression Add Operators ([LC 282](https://leetcode.com/problems/expression-add-operators/)) [DEFER: ALL] |
| Expression Partitioning | Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problems/different-ways-to-add-parentheses/)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Arithmetic Search | — | 24 Game ([LC 679](https://leetcode.com/problems/24-game/)) [DEFER: ALL] |

### H. Bucket-Based Backtracking


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Equal Sum Partitioning | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)) — Topic 5 [ADD: Google] [REPEAT] | — |
| Fixed Number of Buckets | Matchsticks to Square ([LC 473](https://leetcode.com/problems/matchsticks-to-square/)) — Topic 5 [DEFER: ALL] [REPEAT] | — |
| Minimize Maximum Allocation | — | Fair Distribution of Cookies ([LC 2305](https://leetcode.com/problems/fair-distribution-of-cookies/)) [DEFER: ALL] |
| Worker Assignment | — | Find Minimum Time to Finish All Jobs ([LC 1723](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/)) [DEFER: ALL] |

### I. Graph and Tree Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate Root-to-Leaf Paths | Binary Tree Paths ([LC 257](https://leetcode.com/problems/binary-tree-paths/)) [DEFER: ALL] [REPEAT] | — |
| Target-Based Path Generation | Path Sum II ([LC 113](https://leetcode.com/problems/path-sum-ii/)) [ADD: Google, Amazon] [REPEAT] | — |
| Generate All Graph Paths | — | All Paths From Source to Target ([LC 797](https://leetcode.com/problems/all-paths-from-source-to-target/)) [DEFER: ALL] |
| Shortest Path Reconstruction | Word Ladder II ([LC 126](https://leetcode.com/problems/word-ladder-ii/)) [ADD: Google] | — |
| Edge-Based Traversal | — | Reconstruct Itinerary ([LC 332](https://leetcode.com/problems/reconstruct-itinerary/)) — Eulerian path preferred [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Permutations I ([LC 46](https://leetcode.com/problems/permutations/))<br>Palindrome Partitioning ([LC 131](https://leetcode.com/problems/palindrome-partitioning/))<br>Restore IP Addresses ([LC 93](https://leetcode.com/problems/restore-ip-addresses/))<br>N-Queens II ([LC 52](https://leetcode.com/problems/n-queens-ii/))<br>M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1))<br>Unique Paths III ([LC 980](https://leetcode.com/problems/unique-paths-iii/))<br>Path With Maximum Gold ([LC 1219](https://leetcode.com/problems/path-with-maximum-gold/))<br>All Paths From Source to Target ([LC 797](https://leetcode.com/problems/all-paths-from-source-to-target/)) |
| 🟡 Recommended | Non-Decreasing Subsequences ([LC 491](https://leetcode.com/problems/non-decreasing-subsequences/))<br>Letter Tile Possibilities ([LC 1079](https://leetcode.com/problems/letter-tile-possibilities/))<br>Split String Into Unique Substrings ([LC 1593](https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/))<br>Fair Distribution of Cookies ([LC 2305](https://leetcode.com/problems/fair-distribution-of-cookies/))<br>Remove Invalid Parentheses ([LC 301](https://leetcode.com/problems/remove-invalid-parentheses/)) |
| 🟢 Advanced | Expression Add Operators ([LC 282](https://leetcode.com/problems/expression-add-operators/))<br>24 Game ([LC 679](https://leetcode.com/problems/24-game/))<br>Minimum Time to Finish All Jobs ([LC 1723](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/))<br>Verbal Arithmetic Puzzle ([LC 1307](https://leetcode.com/problems/verbal-arithmetic-puzzle/)) |

## 24. Graphs

I reviewed your latest Graph notes. You have 67 problem entries, including repeated problems with different approaches and 20 additional practice problems.

- ✅ Existing problem with Python code

- 🟡 Already listed, but Python solution is empty or incomplete

- ➕ Missing from your collection

### A. BFS and DFS — Graph Traversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Traversal | ✅ BFS ([GFG](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1)) [STUDY: ALL]<br>✅ DFS ([GFG](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1)) [STUDY: ALL] [REPEAT] | — |
| Graph Reachability | 🟡 Find if Path Exists ([LC 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/)) [CORE]<br>🟡 Keys and Rooms ([LC 841](https://leetcode.com/problems/keys-and-rooms/)) [DEFER: ALL] | Web Crawler ([LC 1236](https://leetcode.com/problems/web-crawler/)) 🔒 [NEW] [ADD: Google, OpenAI]<br>Web Crawler Multithreaded ([LC 1242](https://leetcode.com/problems/web-crawler-multithreaded/)) 🔒 [NEW] [ADD: OpenAI] |
| Connected Components | ✅ Number of Provinces ([LC 547](https://leetcode.com/problems/number-of-provinces/)) [CORE]<br>🟡 Count Connected Components ([LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/)) 🔒 [DEFER: ALL] | — |
| Deep Copy | 🟡 Clone Graph ([LC 133](https://leetcode.com/problems/clone-graph/)) [CORE] | — |
| Path Generation | 🟡 All Paths From Source to Target ([LC 797](https://leetcode.com/problems/all-paths-from-source-to-target/)) [DEFER: ALL] [REPEAT] | — |
| Weighted Relationship Traversal | 🟡 Evaluate Division ([LC 399](https://leetcode.com/problems/evaluate-division/)) [ADD: Google] | — |

### B. Grid-Based BFS and DFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Connected Land | ✅ Number of Islands ([LC 200](https://leetcode.com/problems/number-of-islands/)) [CORE]<br>✅ Flood Fill ([LC 733](https://leetcode.com/problems/flood-fill/)) [ADD: Apple] | — |
| Component Size | 🟡 Max Area of Island ([LC 695](https://leetcode.com/problems/max-area-of-island/)) [CORE] | Count Sub Islands ([LC 1905](https://leetcode.com/problems/count-sub-islands/)) [DEFER: ALL] |
| Component Shape | 🟡 Number of Distinct Islands ([LC 694](https://leetcode.com/problems/number-of-distinct-islands/)) 🔒 [DEFER: ALL] | Number of Distinct Islands II ([LC 711](https://leetcode.com/problems/number-of-distinct-islands-ii/)) 🔒 [DEFER: ALL] |
| Boundary Traversal | ✅ Surrounded Regions ([LC 130](https://leetcode.com/problems/surrounded-regions/)) [CORE]<br>🟡 Number of Enclaves ([LC 1020](https://leetcode.com/problems/number-of-enclaves/)) [DEFER: ALL] | Number of Closed Islands ([LC 1254](https://leetcode.com/problems/number-of-closed-islands/)) [DEFER: ALL] |
| Reverse Traversal | 🟡 Pacific Atlantic Water Flow ([LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/)) [CORE] | — |
| Perimeter Calculation | — | Island Perimeter ([LC 463](https://leetcode.com/problems/island-perimeter/)) [DEFER: ALL] |
| DFS + Memoization | 🟡 Longest Increasing Path in Matrix ([LC 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)) [ADD: Google] | — |

### C. Multi-Source BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Infection Propagation | ✅ Rotting Oranges ([LC 994](https://leetcode.com/problems/rotting-oranges/)) [CORE] [REPEAT] | — |
| Nearest Source Distance | ✅ 01 Matrix ([LC 542](https://leetcode.com/problems/01-matrix/)) [CORE] [REPEAT] | Walls and Gates ([LC 286](https://leetcode.com/problems/walls-and-gates/)) 🔒 [ADD: Amazon] |
| Farthest Source Distance | — | As Far From Land as Possible ([LC 1162](https://leetcode.com/problems/as-far-from-land-as-possible/)) [DEFER: ALL] |
| DFS + Multi-Source BFS | 🟡 Shortest Bridge ([LC 934](https://leetcode.com/problems/shortest-bridge/)) [ADD: Google] | — |
| Multiple Spreading Sources | — | Escape the Spreading Fire ([LC 2258](https://leetcode.com/problems/escape-the-spreading-fire/)) [DEFER: ALL] |

### D. Cycle Detection and Bipartite Graphs


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Undirected Cycle — Parent Tracking | ✅ Detect Cycle Using BFS and DFS ([GFG](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)) [STUDY: ALL] | Graph Valid Tree ([LC 261](https://leetcode.com/problems/graph-valid-tree/)) 🔒 [CORE] |
| Directed Cycle — Recursion Path | ✅ Directed Cycle Detection ([GFG](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)) [STUDY: ALL] | — |
| Directed Cycle — Kahn's Algorithm | ✅ Course Schedule I ([LC 207](https://leetcode.com/problems/course-schedule/)) [CORE] [REPEAT] | — |
| Safe Nodes | ✅ Find Eventual Safe States ([LC 802](https://leetcode.com/problems/find-eventual-safe-states/)) [ADD: Google] | — |
| Bipartite — Two Coloring | ✅ Is Graph Bipartite ([LC 785](https://leetcode.com/problems/is-graph-bipartite/)) [CORE]<br>🟡 Possible Bipartition ([LC 886](https://leetcode.com/problems/possible-bipartition/)) [DEFER: ALL] | — |
| Functional Graph | — | Longest Cycle in a Graph ([LC 2360](https://leetcode.com/problems/longest-cycle-in-a-graph/)) [DEFER: ALL]<br>Find Closest Node to Given Two Nodes ([LC 2359](https://leetcode.com/problems/find-closest-node-to-given-two-nodes/)) [DEFER: ALL] |

### E. Topological Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| BFS — Kahn's Algorithm | ✅ Topological Sort ([GFG](https://www.geeksforgeeks.org/problems/topological-sort/1)) [STUDY: ALL] [REPEAT] | — |
| DFS — Finishing Order | 🟡 Topological Sort DFS ([GFG](https://www.geeksforgeeks.org/problems/topological-sort/1)) [DEFER: ALL] | — |
| Dependency Validation | ✅ Course Schedule I ([LC 207](https://leetcode.com/problems/course-schedule/)) [CORE] [REPEAT] | — |
| Dependency Ordering | ✅ Course Schedule II ([LC 210](https://leetcode.com/problems/course-schedule-ii/)) [CORE] [REPEAT] | — |
| Character Ordering | ✅ Alien Dictionary ([LC 269](https://leetcode.com/problems/alien-dictionary/)) 🔒 [ADD: Google] | — |
| Supply Dependencies | 🟡 Find All Possible Recipes ([LC 2115](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/)) [ADD: Google, Amazon] | — |
| Prerequisite Queries | — | Course Schedule IV ([LC 1462](https://leetcode.com/problems/course-schedule-iv/)) [DEFER: ALL] |
| Parallel Task Scheduling | — | Parallel Courses ([LC 1136](https://leetcode.com/problems/parallel-courses/)) 🔒 [DEFER: ALL]<br>Parallel Courses III ([LC 2050](https://leetcode.com/problems/parallel-courses-iii/)) [DEFER: ALL] |
| Topological Sort + DP | — | Largest Color Value in Directed Graph ([LC 1857](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/)) [DEFER: ALL] |

### F. Unweighted Shortest Path — BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Unit Weight Graph | ✅ Shortest Path in Undirected Graph ([GFG](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph-having-unit-distance/1)) [DEFER: ALL] | — |
| Grid Shortest Path | 🟡 Shortest Distance in Binary Maze ([GFG](https://www.geeksforgeeks.org/problems/shortest-path-in-a-binary-maze-1655453161/1)) [DEFER: ALL]<br>🟡 Shortest Path in Binary Matrix ([LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/)) [CORE] [REPEAT] | Nearest Exit From Entrance in Maze ([LC 1926](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/)) [DEFER: ALL] |
| Generate Next States | ✅ Word Ladder I ([LC 127](https://leetcode.com/problems/word-ladder/)) [CORE] [REPEAT]<br>🟡 Minimum Multiplications ([GFG](https://www.geeksforgeeks.org/problems/minimum-multiplications-to-reach-end/1)) [DEFER: ALL] | Minimum Genetic Mutation ([LC 433](https://leetcode.com/problems/minimum-genetic-mutation/)) [DEFER: ALL] |
| BFS + Backtracking | 🟡 Word Ladder II ([LC 126](https://leetcode.com/problems/word-ladder-ii/)) [ADD: Google] [REPEAT] | — |
| State Space BFS | 🟡 Open the Lock ([LC 752](https://leetcode.com/problems/open-the-lock/)) [ADD: Google, Amazon]<br>🟡 Snakes and Ladders ([LC 909](https://leetcode.com/problems/snakes-and-ladders/)) [DEFER: ALL] | Sliding Puzzle ([LC 773](https://leetcode.com/problems/sliding-puzzle/)) [DEFER: ALL] |
| BFS + Additional State | — | Shortest Path With Alternating Colors ([LC 1129](https://leetcode.com/problems/shortest-path-with-alternating-colors/)) [DEFER: ALL] |
| BFS + Remaining Resources | — | Shortest Path in Grid With Obstacles Elimination ([LC 1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/)) [ADD: Google] |
| BFS + Bitmask | — | Shortest Path Visiting All Nodes ([LC 847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)) — Topic 5 [ADD: Google] [REPEAT]<br>Shortest Path to Get All Keys ([LC 864](https://leetcode.com/problems/shortest-path-to-get-all-keys/)) [DEFER: ALL] |
| Route-Based BFS | — | Bus Routes ([LC 815](https://leetcode.com/problems/bus-routes/)) [ADD: Google] |

### G. Dijkstra's Algorithm


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Standard Dijkstra | ✅ Dijkstra's Algorithm ([GFG](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)) [STUDY: ALL] [REPEAT] | — |
| Path Reconstruction | ✅ Print Shortest Path ([GFG](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1)) [DEFER: ALL] | — |
| Maximum Shortest Distance | 🟡 Network Delay Time ([LC 743](https://leetcode.com/problems/network-delay-time/)) [CORE] [REPEAT] | — |
| Minimize Maximum Edge | ✅ Path With Minimum Effort ([LC 1631](https://leetcode.com/problems/path-with-minimum-effort/)) [ADD: Google] [REPEAT] | Swim in Rising Water ([LC 778](https://leetcode.com/problems/swim-in-rising-water/)) — Topic 17 [ADD: Google] [REPEAT] |
| Count Shortest Paths | ✅ Number of Ways to Arrive at Destination ([LC 1976](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/)) [ADD: Google] | — |
| Maximum Probability | — | Path With Maximum Probability ([LC 1514](https://leetcode.com/problems/path-with-maximum-probability/)) [DEFER: ALL] |
| Time-Constrained Grid | — | Minimum Time to Visit a Cell in a Grid ([LC 2577](https://leetcode.com/problems/minimum-time-to-visit-a-cell-in-a-grid/)) [DEFER: ALL] |
| Priority BFS + Boundaries | — | Trapping Rain Water II ([LC 407](https://leetcode.com/problems/trapping-rain-water-ii/)) — Topic 17 [ADD: Google] [REPEAT] |

### H. 0–1 BFS — Deque

This is a missing pattern in your current Graph collection.


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Edge Weights | — | 0–1 BFS ([GFG tutorial](https://www.geeksforgeeks.org/dsa/0-1-bfs-algorithm-for-competitive-programming/) — no standalone practice link verified) [STUDY: Google] |
| Minimum Obstacles | — | Minimum Obstacle Removal to Reach Corner ([LC 2290](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/)) [ADD: Google] |
| Minimum Direction Changes | — | Minimum Cost to Make at Least One Valid Path in a Grid ([LC 1368](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)) [DEFER: ALL] |

### I. DAG, Bellman–Ford and Floyd–Warshall


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| DAG Shortest Path | ✅ Shortest Path in DAG ([GFG](https://www.geeksforgeeks.org/problems/shortest-path-in-directed-acyclic-graph/1)) [STUDY: Google] | — |
| Negative Edge Weights | ✅ Bellman–Ford Algorithm ([GFG](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1)) [STUDY: Google] | — |
| Negative Cycle Detection | 🟡 Negative Weight Cycle ([GFG](https://www.geeksforgeeks.org/problems/negative-weight-cycle3504/1)) [DEFER: ALL] | — |
| Limited Edge Relaxations | ✅ Cheapest Flights Within K Stops ([LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/)) [ADD: Google, Amazon] | — |
| All-Pairs Shortest Path | ✅ Floyd–Warshall ([GFG](https://www.geeksforgeeks.org/problems/implementing-floyd-warshall2042/1)) [STUDY: Google] | — |
| Distance Threshold | ✅ Find the City With Smallest Number of Neighbors ([LC 1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/)) [DEFER: ALL] | — |
| Character Conversion Costs | — | Minimum Cost to Convert String I ([LC 2976](https://leetcode.com/problems/minimum-cost-to-convert-string-i/)) [DEFER: ALL] |

### J. Minimum Spanning Tree


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Prim's Algorithm | ✅ Minimum Spanning Tree ([GFG](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)) [STUDY: Google] | — |
| Kruskal's Algorithm | ✅ MST Using DSU ([GFG](https://www.geeksforgeeks.org/problems/minimum-spanning-tree-kruskals-algorithm/1)) [DEFER: ALL] | — |
| Manhattan Distance MST | 🟡 Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)) [CORE] | — |
| Critical MST Edges | — | Find Critical and Pseudo-Critical Edges ([LC 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/)) [DEFER: ALL] |
| Virtual Node MST | — | Optimize Water Distribution in a Village ([LC 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/)) 🔒 [DEFER: ALL] |

### K. Advanced Graph Algorithms


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Strongly Connected Components | ✅ Kosaraju's Algorithm ([GFG](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)) [STUDY: Google] | Tarjan's SCC Algorithm ([GFG](https://www.geeksforgeeks.org/problems/strongly-connected-component-tarjanss-algo-1587115621/1)) [DEFER: ALL] |
| Bridges — Low-Link Values | ✅ Critical Connections in a Network ([LC 1192](https://leetcode.com/problems/critical-connections-in-a-network/)) [ADD: Google] | — |
| Articulation Points | ✅ Articulation Points ([GFG](https://www.geeksforgeeks.org/problems/articulation-point2616/1)) [DEFER: ALL] | — |
| Eulerian Path — Hierholzer's Algorithm | — | Reconstruct Itinerary ([LC 332](https://leetcode.com/problems/reconstruct-itinerary/)) — Topic 23 [ADD: Google] [REPEAT]<br>Valid Arrangement of Pairs ([LC 2097](https://leetcode.com/problems/valid-arrangement-of-pairs/)) [DEFER: ALL] |
| Tree as Graph — Leaf Removal | — | Minimum Height Trees ([LC 310](https://leetcode.com/problems/minimum-height-trees/)) [ADD: Google] |
| Graph + Rerooting DP | — | Sum of Distances in Tree ([LC 834](https://leetcode.com/problems/sum-of-distances-in-tree/)) [DEFER: ALL] |
| Edge Direction Reversal | — | Reorder Routes to Make All Paths Lead to City Zero ([LC 1466](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/)) [DEFER: ALL] |
| Graph Coloring | — | M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)) — Topic 23 [DEFER: ALL] [REPEAT] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Complete your existing unfinished problems first | Number of Enclaves ([LC 1020](https://leetcode.com/problems/number-of-enclaves/))<br>Clone Graph ([LC 133](https://leetcode.com/problems/clone-graph/))<br>Pacific Atlantic Water Flow ([LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/))<br>Shortest Bridge ([LC 934](https://leetcode.com/problems/shortest-bridge/))<br>Word Ladder II ([LC 126](https://leetcode.com/problems/word-ladder-ii/))<br>Open the Lock ([LC 752](https://leetcode.com/problems/open-the-lock/))<br>Network Delay Time ([LC 743](https://leetcode.com/problems/network-delay-time/))<br>Evaluate Division ([LC 399](https://leetcode.com/problems/evaluate-division/))<br>Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/))<br>Longest Increasing Path ([LC 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)) |
| 🔴 Must-do additions | Count Sub Islands ([LC 1905](https://leetcode.com/problems/count-sub-islands/))<br>Graph Valid Tree ([LC 261](https://leetcode.com/problems/graph-valid-tree/)) 🔒<br>Minimum Height Trees ([LC 310](https://leetcode.com/problems/minimum-height-trees/))<br>Bus Routes ([LC 815](https://leetcode.com/problems/bus-routes/))<br>Path With Maximum Probability ([LC 1514](https://leetcode.com/problems/path-with-maximum-probability/))<br>Minimum Obstacle Removal ([LC 2290](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/))<br>Shortest Path With Obstacle Elimination ([LC 1293](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/))<br>Reorder Routes ([LC 1466](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/)) |
| 🟡 Recommended | Longest Cycle ([LC 2360](https://leetcode.com/problems/longest-cycle-in-a-graph/))<br>Course Schedule IV ([LC 1462](https://leetcode.com/problems/course-schedule-iv/))<br>Parallel Courses III ([LC 2050](https://leetcode.com/problems/parallel-courses-iii/))<br>Minimum Genetic Mutation ([LC 433](https://leetcode.com/problems/minimum-genetic-mutation/))<br>Shortest Path With Alternating Colors ([LC 1129](https://leetcode.com/problems/shortest-path-with-alternating-colors/)) |
| 🟢 Advanced | Shortest Path to Get All Keys ([LC 864](https://leetcode.com/problems/shortest-path-to-get-all-keys/))<br>Largest Color Value ([LC 1857](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/))<br>Sum of Distances in Tree ([LC 834](https://leetcode.com/problems/sum-of-distances-in-tree/))<br>Valid Arrangement of Pairs ([LC 2097](https://leetcode.com/problems/valid-arrangement-of-pairs/)) |

Your biggest missing Graph patterns:

- 0–1 BFS

- BFS with additional state

- Functional graphs

- Eulerian paths

- Graph rerooting DP

- Topological sorting combined with DP

DSU-specific problems will be covered separately under Topic 25.

## 25. Disjoint Set Union (DSU) — Union Find

Your Graph notes already cover most fundamental DSU patterns.

### A. DSU Fundamentals and Connectivity


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Union by Rank | DSU Implementation ([GFG](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1)) [STUDY: ALL] | — |
| Union by Size | DSU Implementation ([GFG](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1)) [STUDY: ALL] [REPEAT] | — |
| Path Compression | DSU Implementation ([GFG](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1)) [STUDY: ALL] [REPEAT] | — |
| Connected Components | Number of Provinces ([LC 547](https://leetcode.com/problems/number-of-provinces/)) [CORE] [REPEAT] | Count Unreachable Pairs of Nodes ([LC 2316](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/)) [DEFER: ALL] |
| Connectivity Check | Find if Path Exists ([LC 1971](https://leetcode.com/problems/find-if-path-exists-in-graph/)) — Topic 24 [CORE] [REPEAT] | — |
| Minimum Operations | Number of Operations to Make Network Connected ([LC 1319](https://leetcode.com/problems/number-of-operations-to-make-network-connected/)) [ADD: Google, Amazon] | — |
| Dynamic Connectivity | — | The Earliest Moment When Everyone Become Friends ([LC 1101](https://leetcode.com/problems/the-earliest-moment-when-everyone-become-friends/)) 🔒 [DEFER: ALL] |

### B. Cycle Detection and Redundant Edges


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Undirected Cycle Detection | Redundant Connection ([LC 684](https://leetcode.com/problems/redundant-connection/)) — unfinished in Graph notes [CORE] | — |
| Directed Redundant Edge | — | Redundant Connection II ([LC 685](https://leetcode.com/problems/redundant-connection-ii/)) [DEFER: ALL] |
| Tree Validation | Graph Valid Tree ([LC 261](https://leetcode.com/problems/graph-valid-tree/)) 🔒 — Topic 24 [CORE] [REPEAT] | — |
| Multiple Users and Shared Edges | — | Remove Max Number of Edges to Keep Graph Fully Traversable ([LC 1579](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/)) [DEFER: ALL] |

### C. DSU on Grids


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Static Islands | Number of Islands ([LC 200](https://leetcode.com/problems/number-of-islands/)) — BFS/DFS approach [CORE] [REPEAT] | DSU approach for the same problem |
| Dynamic Islands | Number of Islands II ([LC 305](https://leetcode.com/problems/number-of-islands-ii/)) 🔒 [ADD: Google] | — |
| Merge Neighboring Components | Making a Large Island ([LC 827](https://leetcode.com/problems/making-a-large-island/)) [ADD: Google] | — |
| Row and Column Mapping | Most Stones Removed With Same Row or Column ([LC 947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)) [ADD: Google, Amazon] | — |
| Grid Partitioning | — | Regions Cut by Slashes ([LC 959](https://leetcode.com/problems/regions-cut-by-slashes/)) [DEFER: ALL] |
| Reverse Processing | — | Bricks Falling When Hit ([LC 803](https://leetcode.com/problems/bricks-falling-when-hit/)) [DEFER: ALL] |
| Threshold-Based Connectivity | Swim in Rising Water ([LC 778](https://leetcode.com/problems/swim-in-rising-water/)) — Topic 17 [ADD: Google] [REPEAT] | Last Day Where You Can Still Cross ([LC 1970](https://leetcode.com/problems/last-day-where-you-can-still-cross/)) [DEFER: ALL] |

### D. DSU + HashMap and String Grouping


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge Shared Identifiers | Accounts Merge ([LC 721](https://leetcode.com/problems/accounts-merge/)) [CORE] | — |
| Character Equivalence | — | Lexicographically Smallest Equivalent String ([LC 1061](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/)) [DEFER: ALL] |
| Equality and Inequality Constraints | — | Satisfiability of Equality Equations ([LC 990](https://leetcode.com/problems/satisfiability-of-equality-equations/)) [ADD: Google] |
| Group Similar Strings | — | Similar String Groups ([LC 839](https://leetcode.com/problems/similar-string-groups/)) [DEFER: ALL] |
| Group Swappable Indices | — | Smallest String With Swaps ([LC 1202](https://leetcode.com/problems/smallest-string-with-swaps/)) [ADD: Google] |
| Minimize Mismatches | — | Minimize Hamming Distance After Swap Operations ([LC 1722](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/)) [DEFER: ALL] |
| Sentence Similarity | — | Sentence Similarity II ([LC 737](https://leetcode.com/problems/sentence-similarity-ii/)) 🔒 [DEFER: ALL] |

### E. DSU + Minimum Spanning Tree


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Kruskal's Algorithm | Minimum Spanning Tree ([GFG](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)) [STUDY: Google] [REPEAT] | — |
| Manhattan Distance MST | Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)) — unfinished in Graph notes [CORE] [REPEAT] | — |
| Virtual Node MST | Optimize Water Distribution ([LC 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/)) 🔒 — Topic 24 [DEFER: ALL] [REPEAT] | — |
| Critical MST Edges | Critical and Pseudo-Critical Edges ([LC 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/)) — Topic 24 [DEFER: ALL] [REPEAT] | — |
| Minimum Effort Connectivity | Path With Minimum Effort ([LC 1631](https://leetcode.com/problems/path-with-minimum-effort/)) — Dijkstra approach [ADD: Google] [REPEAT] | Kruskal's approach for the same problem |

### F. DSU + Mathematics


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Common Prime Factors | Prime Factorization ([GFG](https://www.geeksforgeeks.org/problems/prime-factorization/1)) — prerequisite [DEFER: ALL] | Largest Component Size by Common Factor ([LC 952](https://leetcode.com/problems/largest-component-size-by-common-factor/)) [DEFER: ALL] |
| GCD-Based Connectivity | — | Graph Connectivity With Threshold ([LC 1627](https://leetcode.com/problems/graph-connectivity-with-threshold/)) [DEFER: ALL] |
| GCD-Based Sorting | — | GCD Sort of an Array ([LC 1998](https://leetcode.com/problems/gcd-sort-of-an-array/)) [DEFER: ALL] |
| GCD Traversal | — | Greatest Common Divisor Traversal ([LC 2709](https://leetcode.com/problems/greatest-common-divisor-traversal/)) [DEFER: ALL] |

### G. Advanced DSU


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Weighted Union Find | Evaluate Division ([LC 399](https://leetcode.com/problems/evaluate-division/)) — Topic 24 [ADD: Google] [REPEAT] | Weighted DSU implementation [DEFER: ALL] |
| Offline Queries + Sorting | — | Checking Existence of Edge Length Limited Paths ([LC 1697](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/)) [DEFER: ALL] |
| Reverse Queries + Component Sum | — | Maximum Segment Sum After Removals ([LC 2382](https://leetcode.com/problems/maximum-segment-sum-after-removals/)) [DEFER: ALL] |
| Component Aggregation | — | Minimum Cost Walk in Weighted Graph ([LC 3108](https://leetcode.com/problems/minimum-cost-walk-in-weighted-graph/)) [DEFER: ALL] |
| Sorted Activation + DSU | — | Number of Good Paths ([LC 2421](https://leetcode.com/problems/number-of-good-paths/)) [DEFER: ALL] |
| Time-Based Connectivity | — | Find All People With Secret ([LC 2092](https://leetcode.com/problems/find-all-people-with-secret/)) [DEFER: ALL] |
| Component Infection | — | Minimize Malware Spread I ([LC 924](https://leetcode.com/problems/minimize-malware-spread/)) [DEFER: ALL]<br>Minimize Malware Spread II ([LC 928](https://leetcode.com/problems/minimize-malware-spread-ii/)) [DEFER: ALL] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Redundant Connection ([LC 684](https://leetcode.com/problems/redundant-connection/))<br>Count Unreachable Pairs ([LC 2316](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/))<br>Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/))<br>Satisfiability of Equality Equations ([LC 990](https://leetcode.com/problems/satisfiability-of-equality-equations/))<br>Lexicographically Smallest Equivalent String ([LC 1061](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/))<br>Smallest String With Swaps ([LC 1202](https://leetcode.com/problems/smallest-string-with-swaps/))<br>Evaluate Division — Weighted DSU ([LC 399](https://leetcode.com/problems/evaluate-division/))<br>Remove Maximum Edges ([LC 1579](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/)) |
| 🟡 Recommended | Regions Cut by Slashes ([LC 959](https://leetcode.com/problems/regions-cut-by-slashes/))<br>Similar String Groups ([LC 839](https://leetcode.com/problems/similar-string-groups/))<br>Minimize Hamming Distance ([LC 1722](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/))<br>Largest Component by Common Factor ([LC 952](https://leetcode.com/problems/largest-component-size-by-common-factor/))<br>Last Day to Cross ([LC 1970](https://leetcode.com/problems/last-day-where-you-can-still-cross/)) |
| 🟢 Advanced | Redundant Connection II ([LC 685](https://leetcode.com/problems/redundant-connection-ii/))<br>Edge Length Limited Paths ([LC 1697](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/))<br>Number of Good Paths ([LC 2421](https://leetcode.com/problems/number-of-good-paths/))<br>Bricks Falling When Hit ([LC 803](https://leetcode.com/problems/bricks-falling-when-hit/))<br>Maximum Segment Sum After Removals ([LC 2382](https://leetcode.com/problems/maximum-segment-sum-after-removals/)) |

## 26. Dynamic Programming (DP)

I reviewed your latest DP file. You have 55 entries covering 53 distinct problem statements, including alternative implementations of LIS and Matrix Chain Multiplication.


Your existing DP coverage is strong. The following comparison focuses on missing variations.

### A. 1D DP — Fibonacci and Non-Adjacent Choices


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fibonacci Pattern | Climbing Stairs ([LC 70](https://leetcode.com/problems/climbing-stairs/)) [CORE] [REPEAT] | Min Cost Climbing Stairs ([LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/)) [CORE] |
| Minimum Jump Cost | Frog Jump ([GFG](https://www.geeksforgeeks.org/problems/geek-jump/1)) [DEFER: ALL] [REPEAT]<br>Frog Jump with K Distance ([GFG](https://www.geeksforgeeks.org/problems/minimal-cost/1)) [DEFER: ALL] | — |
| Non-Adjacent Selection | House Robber I ([LC 198](https://leetcode.com/problems/house-robber/)) [CORE] [REPEAT] | Delete and Earn ([LC 740](https://leetcode.com/problems/delete-and-earn/)) [ADD: Google] |
| Circular Selection | House Robber II ([LC 213](https://leetcode.com/problems/house-robber-ii/)) [CORE] | Pizza With 3n Slices ([LC 1388](https://leetcode.com/problems/pizza-with-3n-slices/)) [DEFER: ALL] |
| Multiple Choices With Restrictions | Geek's Training ([GFG](https://www.geeksforgeeks.org/problems/geeks-training/1)) [DEFER: ALL] | Paint House ([LC 256](https://leetcode.com/problems/paint-house/)) 🔒 [DEFER: ALL]<br>Paint House II ([LC 265](https://leetcode.com/problems/paint-house-ii/)) 🔒 [DEFER: ALL] |
| String Decoding | Decode Ways ([LC 91](https://leetcode.com/problems/decode-ways/)) — earlier Java notes [CORE] [REPEAT] | Decode Ways II ([LC 639](https://leetcode.com/problems/decode-ways-ii/)) [DEFER: ALL] |
| Minimum Cost Coverage | — | Minimum Cost for Tickets ([LC 983](https://leetcode.com/problems/minimum-cost-for-tickets/)) [ADD: Google, Amazon] |
| Counting Combinations | — | Domino and Tromino Tiling ([LC 790](https://leetcode.com/problems/domino-and-tromino-tiling/)) [DEFER: ALL] |

### B. Grid DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Paths | Unique Paths I ([LC 62](https://leetcode.com/problems/unique-paths/)) [CORE] [REPEAT] | — |
| Paths With Obstacles | Unique Paths II ([LC 63](https://leetcode.com/problems/unique-paths-ii/)) [DEFER: ALL] [REPEAT] | — |
| Minimum Path Cost | Minimum Path Sum ([LC 64](https://leetcode.com/problems/minimum-path-sum/)) [CORE] [REPEAT] | — |
| Variable Row Length | Triangle ([LC 120](https://leetcode.com/problems/triangle/)) [DEFER: ALL] [REPEAT] | — |
| Variable Starting Position | Minimum Falling Path Sum ([LC 931](https://leetcode.com/problems/minimum-falling-path-sum/)) [DEFER: ALL] [REPEAT] | Minimum Falling Path Sum II ([LC 1289](https://leetcode.com/problems/minimum-falling-path-sum-ii/)) [DEFER: ALL] |
| Two Moving Agents — 3D DP | Cherry Pickup II ([LC 1463](https://leetcode.com/problems/cherry-pickup-ii/)) [DEFER: ALL] | Cherry Pickup I ([LC 741](https://leetcode.com/problems/cherry-pickup/)) [DEFER: ALL] |
| Reverse Grid DP | — | Dungeon Game ([LC 174](https://leetcode.com/problems/dungeon-game/)) [ADD: Google] |
| Grid + Modulo State | — | Paths in Matrix Whose Sum Is Divisible by K ([LC 2435](https://leetcode.com/problems/paths-in-matrix-whose-sum-is-divisible-by-k/)) [DEFER: ALL] |
| Grid + DFS Memoization | Longest Increasing Path in Matrix ([LC 329](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)) — Topic 24 [ADD: Google] [REPEAT] | Number of Increasing Paths in Grid ([LC 2328](https://leetcode.com/problems/number-of-increasing-paths-in-a-grid/)) [DEFER: ALL] |

### C. Subset Sum and 0/1 Knapsack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Subset Existence | Subset Sum Equals Target ([GFG](https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1)) [DEFER: ALL] | — |
| Equal Partition | Partition Equal Subset Sum ([LC 416](https://leetcode.com/problems/partition-equal-subset-sum/)) [CORE] | — |
| Minimum Partition Difference | Minimum Subset Sum Difference ([GFG](https://www.geeksforgeeks.org/problems/minimum-sum-partition3317/1)) [DEFER: ALL] | Last Stone Weight II ([LC 1049](https://leetcode.com/problems/last-stone-weight-ii/)) [DEFER: ALL] |
| Count Subsets | Perfect Sum Problem ([GFG](https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1)) [DEFER: ALL] [REPEAT] | — |
| Count Partitions | Partitions With Given Difference ([GFG](https://www.geeksforgeeks.org/problems/partitions-with-given-difference/1)) [DEFER: ALL] | — |
| Positive and Negative Assignment | Target Sum ([LC 494](https://leetcode.com/problems/target-sum/)) [ADD: Google] [REPEAT] | — |
| 0/1 Knapsack | 0/1 Knapsack ([GFG](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1)) [STUDY: ALL] | — |
| Two-Capacity Knapsack | — | Ones and Zeroes ([LC 474](https://leetcode.com/problems/ones-and-zeroes/)) [ADD: Google] |
| Capacity + Profit Constraints | — | Profitable Schemes ([LC 879](https://leetcode.com/problems/profitable-schemes/)) [DEFER: ALL] |

### D. Unbounded Knapsack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Number of Items | Coin Change I ([LC 322](https://leetcode.com/problems/coin-change/)) [CORE] [REPEAT] | Perfect Squares ([LC 279](https://leetcode.com/problems/perfect-squares/)) [ADD: Amazon] |
| Count Unordered Combinations | Coin Change II ([LC 518](https://leetcode.com/problems/coin-change-ii/)) [CORE] | — |
| Count Ordered Combinations | — | Combination Sum IV ([LC 377](https://leetcode.com/problems/combination-sum-iv/)) [DEFER: ALL] [REPEAT] |
| Unlimited Item Selection | Unbounded Knapsack ([GFG](https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1)) [STUDY: Google] | — |
| Maximum Profit From Cutting | Rod Cutting ([GFG](https://www.geeksforgeeks.org/problems/rod-cutting0840/1)) [DEFER: ALL] | Integer Break ([LC 343](https://leetcode.com/problems/integer-break/)) [DEFER: ALL] |
| Fixed Number of Selections | — | Number of Dice Rolls With Target Sum ([LC 1155](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/)) [DEFER: ALL] |

### E. String DP — Longest Common Subsequence


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LCS Length | Longest Common Subsequence ([LC 1143](https://leetcode.com/problems/longest-common-subsequence/)) [CORE] | Uncrossed Lines ([LC 1035](https://leetcode.com/problems/uncrossed-lines/)) — equivalent pattern [DEFER: ALL] |
| LCS Reconstruction | Print LCS ([GFG](https://www.geeksforgeeks.org/problems/print-all-lcs-sequences3413/1) — variant: returns all LCS strings) — related variation [DEFER: ALL] | — |
| Contiguous Matching | Longest Common Substring ([GFG](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)) [DEFER: ALL] | Maximum Length of Repeated Subarray ([LC 718](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)) [DEFER: ALL] |
| Shortest Common Supersequence | Shortest Common Supersequence ([LC 1092](https://leetcode.com/problems/shortest-common-supersequence/)) [DEFER: ALL] | — |
| Minimum Insertions and Deletions | Minimum Insertions and Deletions ([GFG](https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1)) [DEFER: ALL] | Delete Operation for Two Strings ([LC 583](https://leetcode.com/problems/delete-operation-for-two-strings/)) [DEFER: ALL] |
| Weighted Deletion | — | Minimum ASCII Delete Sum for Two Strings ([LC 712](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/)) [DEFER: ALL] |

### F. String DP — Palindromes


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LCS With Reversed String | Longest Palindromic Subsequence ([LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/)) [ADD: Google] | — |
| Minimum Insertions | Minimum Insertions to Make Palindrome ([LC 1312](https://leetcode.com/problems/minimum-insertion-steps-to-make-a-string-palindrome/)) [DEFER: ALL] | — |
| Palindromic Substring | Longest Palindromic Substring ([LC 5](https://leetcode.com/problems/longest-palindromic-substring/)) — Topic 8 [CORE] [REPEAT] | — |
| Count Palindromic Substrings | Palindromic Substrings ([LC 647](https://leetcode.com/problems/palindromic-substrings/)) — Topic 8 [ADD: Google] [REPEAT] | — |
| Minimum Palindrome Cuts | Palindrome Partitioning II ([LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/)) [ADD: Google] | Palindrome Partitioning III ([LC 1278](https://leetcode.com/problems/palindrome-partitioning-iii/)) [DEFER: ALL] |
| Count Distinct Palindromic Subsequences | — | Count Different Palindromic Subsequences ([LC 730](https://leetcode.com/problems/count-different-palindromic-subsequences/)) [DEFER: ALL] |

### G. String DP — Matching and Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Subsequences | Distinct Subsequences ([LC 115](https://leetcode.com/problems/distinct-subsequences/)) [ADD: Google] | Distinct Subsequences II ([LC 940](https://leetcode.com/problems/distinct-subsequences-ii/)) [DEFER: ALL] |
| Insert, Delete and Replace | Edit Distance ([LC 72](https://leetcode.com/problems/edit-distance/)) [CORE] | — |
| Wildcard Matching | Wildcard Matching ([LC 44](https://leetcode.com/problems/wildcard-matching/)) [ADD: Google] [REPEAT] | — |
| Regular Expression Matching | Regular Expression Matching ([LC 10](https://leetcode.com/problems/regular-expression-matching/)) — original recursion collection [ADD: Google] [REPEAT] | — |
| Interleaving Two Strings | — | Interleaving String ([LC 97](https://leetcode.com/problems/interleaving-string/)) [ADD: Google] |
| Dictionary Segmentation | Word Break I ([LC 139](https://leetcode.com/problems/word-break/)) — Topic 22 [CORE] [REPEAT] | Extra Characters in a String ([LC 2707](https://leetcode.com/problems/extra-characters-in-a-string/)) [DEFER: ALL] |
| Recursive String Partitioning | — | Scramble String ([LC 87](https://leetcode.com/problems/scramble-string/)) [DEFER: ALL] |

### H. Stock DP — State Machine


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| One Transaction | Stock I ([LC 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)) [CORE] [REPEAT] | — |
| Unlimited Transactions | Stock II ([LC 122](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)) [ADD: Amazon, Apple] [REPEAT] | — |
| Maximum Two Transactions | Stock III ([LC 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/)) [DEFER: ALL] | — |
| Maximum K Transactions | Stock IV ([LC 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/)) [DEFER: ALL] | — |
| Cooldown Restriction | Stock With Cooldown ([LC 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/)) [CORE] | — |
| Transaction Fee | Stock With Transaction Fee ([LC 714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/)) [ADD: Amazon] | — |

Coverage complete for the six classic stock DP variations.

### I. Longest Increasing Subsequence — LIS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LIS Length | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problems/longest-increasing-subsequence/)) [CORE] [REPEAT] | — |
| LIS Reconstruction | Print LIS ([GFG](https://www.geeksforgeeks.org/problems/printing-longest-increasing-subsequence/1)) [DEFER: ALL] | — |
| LIS + Binary Search | LIS ([LC 300](https://leetcode.com/problems/longest-increasing-subsequence/)) — empty implementation in your file [CORE] [REPEAT] | Russian Doll Envelopes ([LC 354](https://leetcode.com/problems/russian-doll-envelopes/)) [ADD: Google] [REPEAT] |
| Divisibility Condition | Largest Divisible Subset ([LC 368](https://leetcode.com/problems/largest-divisible-subset/)) [DEFER: ALL] | — |
| String-Based LIS | Longest String Chain ([LC 1048](https://leetcode.com/problems/longest-string-chain/)) [DEFER: ALL] | — |
| Increasing + Decreasing | Longest Bitonic Subsequence ([GFG](https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1)) [DEFER: ALL] | Minimum Removals to Make Mountain Array ([LC 1671](https://leetcode.com/problems/minimum-number-of-removals-to-make-mountain-array/)) [DEFER: ALL] |
| Count LIS | Number of LIS ([LC 673](https://leetcode.com/problems/number-of-longest-increasing-subsequence/)) [ADD: Google] | — |
| Arithmetic Subsequence | — | Longest Arithmetic Subsequence ([LC 1027](https://leetcode.com/problems/longest-arithmetic-subsequence/)) [DEFER: ALL]<br>Longest Arithmetic Subsequence of Given Difference ([LC 1218](https://leetcode.com/problems/longest-arithmetic-subsequence-of-given-difference/)) [DEFER: ALL] |
| Maximum Sum LIS | — | Maximum Sum Increasing Subsequence ([GFG](https://www.geeksforgeeks.org/problems/maximum-sum-increasing-subsequence4749/1)) [DEFER: ALL] |
| Two-Dimensional LIS | — | Best Team With No Conflicts ([LC 1626](https://leetcode.com/problems/best-team-with-no-conflicts/)) [DEFER: ALL] |

### J. Interval DP and Partition DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Matrix Chain Multiplication | Matrix Chain Multiplication ([GFG](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1)) [STUDY: Google] | Minimum Score Triangulation of Polygon ([LC 1039](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/)) [DEFER: ALL] |
| Minimum Cutting Cost | Minimum Cost to Cut a Stick ([LC 1547](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/)) [ADD: Google] | — |
| Choose Last Operation | Burst Balloons ([LC 312](https://leetcode.com/problems/burst-balloons/)) [ADD: Google] | — |
| Boolean Parenthesization | Evaluate Boolean Expression to True ([GFG](https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1)) [DEFER: ALL] | — |
| Minimum Partition Cuts | Palindrome Partitioning II ([LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/)) [ADD: Google] [REPEAT] | — |
| Maximum Partition Score | Partition Array for Maximum Sum ([LC 1043](https://leetcode.com/problems/partition-array-for-maximum-sum/)) [DEFER: ALL] | — |
| Merge Adjacent Groups | — | Minimum Cost to Merge Stones ([LC 1000](https://leetcode.com/problems/minimum-cost-to-merge-stones/)) [DEFER: ALL] |
| Interval State Compression | — | Strange Printer ([LC 664](https://leetcode.com/problems/strange-printer/)) [DEFER: ALL]<br>Remove Boxes ([LC 546](https://leetcode.com/problems/remove-boxes/)) [DEFER: ALL] |

### K. Matrix DP — Rectangles and Squares


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Histogram Conversion | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/)) [CORE] [REPEAT] | — |
| Maximum Rectangle | Maximal Rectangle ([LC 85](https://leetcode.com/problems/maximal-rectangle/)) [ADD: Google] [REPEAT] | Count Submatrices With All Ones ([LC 1504](https://leetcode.com/problems/count-submatrices-with-all-ones/)) [DEFER: ALL] [REPEAT] |
| Count Squares | Count Square Submatrices With All Ones ([LC 1277](https://leetcode.com/problems/count-square-submatrices-with-all-ones/)) [DEFER: ALL] [REPEAT] | Maximal Square ([LC 221](https://leetcode.com/problems/maximal-square/)) [ADD: Google] [REPEAT] |
| Directional Matrix DP | — | Largest Plus Sign ([LC 764](https://leetcode.com/problems/largest-plus-sign/)) [DEFER: ALL] |

### L. Tree DP


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Take or Skip | House Robber III ([LC 337](https://leetcode.com/problems/house-robber-iii/)) [ADD: Google] [REPEAT] | — |
| Maximum Path Contribution | Binary Tree Maximum Path Sum ([LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/)) [CORE] [REPEAT] | — |
| Multiple Node States | Binary Tree Cameras ([LC 968](https://leetcode.com/problems/binary-tree-cameras/)) [ADD: Google] [REPEAT] | — |
| Rerooting DP | Sum of Distances in Tree ([LC 834](https://leetcode.com/problems/sum-of-distances-in-tree/)) [DEFER: ALL] [REPEAT] | — |
| Tree DP + Character Constraints | — | Longest Path With Different Adjacent Characters ([LC 2246](https://leetcode.com/problems/longest-path-with-different-adjacent-characters/)) [DEFER: ALL] |

### M. Advanced DP — Missing Patterns


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Bitmask DP | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)) — Topic 5 [ADD: Google] [REPEAT] | — |
| DP + Monotonic Deque | Jump Game VI ([LC 1696](https://leetcode.com/problems/jump-game-vi/)) — Topic 16 [ADD: Google] [REPEAT] | — |
| DP + Binary Search | Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problems/maximum-profit-in-job-scheduling/)) — Topic 10 [ADD: Google] [REPEAT] | — |
| Digit DP | — | Number of Digit One ([LC 233](https://leetcode.com/problems/number-of-digit-one/)) [DEFER: ALL]<br>Numbers With Repeated Digits ([LC 1012](https://leetcode.com/problems/numbers-with-repeated-digits/)) [DEFER: ALL] |
| Probability DP | — | Knight Probability in Chessboard ([LC 688](https://leetcode.com/problems/knight-probability-in-chessboard/)) [DEFER: ALL]<br>New 21 Game ([LC 837](https://leetcode.com/problems/new-21-game/)) [DEFER: ALL] |
| Game Theory DP | — | Predict the Winner ([LC 486](https://leetcode.com/problems/predict-the-winner/)) [DEFER: ALL]<br>Stone Game I ([LC 877](https://leetcode.com/problems/stone-game/)) [DEFER: ALL]<br>Stone Game II ([LC 1140](https://leetcode.com/problems/stone-game-ii/)) [DEFER: ALL]<br>Stone Game III ([LC 1406](https://leetcode.com/problems/stone-game-iii/)) [DEFER: ALL] |
| Catalan Number DP | Unique BSTs ([LC 96](https://leetcode.com/problems/unique-binary-search-trees/)) — Topic 21 [ADD: Google] [REPEAT] | — |
| DP + HashMap | — | Arithmetic Slices II ([LC 446](https://leetcode.com/problems/arithmetic-slices-ii-subsequence/)) [DEFER: ALL] |
| DP + Prefix Sum | — | K Inverse Pairs Array ([LC 629](https://leetcode.com/problems/k-inverse-pairs-array/)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Min Cost Climbing Stairs ([LC 746](https://leetcode.com/problems/min-cost-climbing-stairs/))<br>Delete and Earn ([LC 740](https://leetcode.com/problems/delete-and-earn/))<br>Minimum Cost for Tickets ([LC 983](https://leetcode.com/problems/minimum-cost-for-tickets/))<br>Perfect Squares ([LC 279](https://leetcode.com/problems/perfect-squares/))<br>Combination Sum IV ([LC 377](https://leetcode.com/problems/combination-sum-iv/))<br>Ones and Zeroes ([LC 474](https://leetcode.com/problems/ones-and-zeroes/))<br>Last Stone Weight II ([LC 1049](https://leetcode.com/problems/last-stone-weight-ii/))<br>Interleaving String ([LC 97](https://leetcode.com/problems/interleaving-string/))<br>Maximal Square ([LC 221](https://leetcode.com/problems/maximal-square/))<br>LIS Binary Search Approach ([LC 300](https://leetcode.com/problems/longest-increasing-subsequence/))<br>Russian Doll Envelopes ([LC 354](https://leetcode.com/problems/russian-doll-envelopes/))<br>Longest Arithmetic Subsequence ([LC 1027](https://leetcode.com/problems/longest-arithmetic-subsequence/))<br>Predict the Winner ([LC 486](https://leetcode.com/problems/predict-the-winner/)) |
| 🟡 Recommended | Dungeon Game ([LC 174](https://leetcode.com/problems/dungeon-game/))<br>Cherry Pickup I ([LC 741](https://leetcode.com/problems/cherry-pickup/))<br>Minimum Falling Path Sum II ([LC 1289](https://leetcode.com/problems/minimum-falling-path-sum-ii/))<br>Dice Rolls With Target Sum ([LC 1155](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/))<br>Minimum ASCII Delete Sum ([LC 712](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/))<br>Minimum Score Triangulation ([LC 1039](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/))<br>Stone Game II ([LC 1140](https://leetcode.com/problems/stone-game-ii/))<br>Knight Probability ([LC 688](https://leetcode.com/problems/knight-probability-in-chessboard/)) |
| 🟢 Advanced | Digit One ([LC 233](https://leetcode.com/problems/number-of-digit-one/))<br>New 21 Game ([LC 837](https://leetcode.com/problems/new-21-game/))<br>Remove Boxes ([LC 546](https://leetcode.com/problems/remove-boxes/))<br>Strange Printer ([LC 664](https://leetcode.com/problems/strange-printer/))<br>Minimum Cost to Merge Stones ([LC 1000](https://leetcode.com/problems/minimum-cost-to-merge-stones/)) |

Biggest gaps in your existing DP collection

- Digit DP

- Probability DP

- Game Theory DP

- Bitmask DP

- Tree DP

- DP combined with binary search and monotonic deque

I also found empty implementation blocks in your latest notes for entries 24, 25, 26, 36, 42 and 54. Entry 42, LIS using binary search, is entirely empty.

## 27. Advanced Data Structures

You don't have a dedicated problem collection for this topic yet. You have previously studied Fenwick Tree and Segment Tree fundamentals.

### A. Fenwick Tree (Binary Indexed Tree)


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Implementation | Fenwick Tree fundamentals [STUDY: Google] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) [ADD: Google] |
| Point Update + Range Sum | Range Sum Query – Immutable ([LC 303](https://leetcode.com/problems/range-sum-query-immutable/)) — prerequisite [CORE] [REPEAT] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) [ADD: Google] [REPEAT] |
| Frequency Counting | Count Inversions ([GFG](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)) — Merge Sort approach [STUDY: Google] [REPEAT] | Fenwick Tree approach |
| Coordinate Compression + BIT | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)) — Topic 18 [ADD: Google] [REPEAT] | Create Sorted Array Through Instructions ([LC 1649](https://leetcode.com/problems/create-sorted-array-through-instructions/)) [DEFER: ALL] |
| Range Frequency Counting | Reverse Pairs ([LC 493](https://leetcode.com/problems/reverse-pairs/)) — Topic 2 [ADD: Google] [REPEAT] | Count of Range Sum ([LC 327](https://leetcode.com/problems/count-of-range-sum/)) [ADD: Google] |
| Two-Dimensional BIT | Range Sum Query 2D – Immutable ([LC 304](https://leetcode.com/problems/range-sum-query-2d-immutable/)) [ADD: Google, OpenAI] [REPEAT] | Range Sum Query 2D – Mutable ([LC 308](https://leetcode.com/problems/range-sum-query-2d-mutable/)) 🔒 [DEFER: ALL] |
| Dynamic Ranking | — | Queries on a Permutation With Key ([LC 1409](https://leetcode.com/problems/queries-on-a-permutation-with-key/)) [DEFER: ALL] |
| BIT + Team Counting | — | Count Number of Teams ([LC 1395](https://leetcode.com/problems/count-number-of-teams/)) [DEFER: ALL] |

### B. Segment Tree


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Build, Query and Update | Segment Tree fundamentals [STUDY: Google] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) [ADD: Google] [REPEAT] |
| Range Minimum Query | — | Range Minimum Query ([GFG](https://www.geeksforgeeks.org/problems/range-minimum-query/1)) [DEFER: ALL] |
| Range Maximum Query | — | Range Maximum Query ([GFG tutorial](https://www.geeksforgeeks.org/dsa/segment-tree-set-2-range-maximum-query-node-update/) — no standalone practice link verified) [DEFER: ALL] |
| Range GCD | — | GCD of a Given Range ([GFG](https://www.geeksforgeeks.org/problems/range-gcd-queries3654/1)) [DEFER: ALL] |
| Maximum Subarray Sum | Maximum Subarray ([LC 53](https://leetcode.com/problems/maximum-subarray/)) — Kadane's approach [CORE] [REPEAT] | Maximum Subarray Sum in Given Range ([GFG](https://www.geeksforgeeks.org/problems/largest-sum-contiguous-subarray-in-range-1587115620/1)) [DEFER: ALL] |
| Frequency-Based Queries | — | Range Frequency Queries ([LC 2080](https://leetcode.com/problems/range-frequency-queries/)) [DEFER: ALL] |
| Segment Tree + LIS | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problems/longest-increasing-subsequence/)) [CORE] [REPEAT] | Longest Increasing Subsequence II ([LC 2407](https://leetcode.com/problems/longest-increasing-subsequence-ii/)) [DEFER: ALL] |
| Custom Node Information | — | Longest Substring of One Repeating Character ([LC 2213](https://leetcode.com/problems/longest-substring-of-one-repeating-character/)) [DEFER: ALL] |
| Segment Tree + DP | — | Maximum Sum of Subsequence With Non-Adjacent Elements ([LC 3165](https://leetcode.com/problems/maximum-sum-of-subsequence-with-non-adjacent-elements/)) [DEFER: ALL] |

### C. Lazy Propagation


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Range Update + Range Query | Difference Array — Topic 7 | Lazy Propagation in Segment Tree ([GFG tutorial](https://www.geeksforgeeks.org/dsa/lazy-propagation-in-segment-tree/) — no standalone practice link verified) [DEFER: ALL] |
| Range Assignment | — | Falling Squares ([LC 699](https://leetcode.com/problems/falling-squares/)) [DEFER: ALL] |
| Range Bit Flipping | — | Handling Sum Queries After Update ([LC 2569](https://leetcode.com/problems/handling-sum-queries-after-update/)) [DEFER: ALL] |
| Dynamic Range Coverage | Range Module ([LC 715](https://leetcode.com/problems/range-module/)) — Topic 11 [DEFER: ALL] [REPEAT] | Count Integers in Intervals ([LC 2276](https://leetcode.com/problems/count-integers-in-intervals/)) [DEFER: ALL] |
| Range Maximum Overlap | My Calendar III ([LC 732](https://leetcode.com/problems/my-calendar-iii/)) — Topic 11 [DEFER: ALL] [REPEAT] | — |
| Range Coverage + Sweep Line | — | Rectangle Area II ([LC 850](https://leetcode.com/problems/rectangle-area-ii/)) [DEFER: ALL] |

### D. Sparse Table


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Static Range Minimum Query | — | Sparse Table Implementation ([GFG tutorial](https://www.geeksforgeeks.org/dsa/sparse-table/) — no standalone practice link verified) [DEFER: ALL] |
| Static Range Maximum Query | — | Range Maximum Using Sparse Table ([GFG tutorial](https://www.geeksforgeeks.org/dsa/sparse-table/) — no standalone practice link verified) [DEFER: ALL] |
| Static Range GCD | — | Range GCD Queries ([GFG](https://www.geeksforgeeks.org/problems/range-gcd-queries3654/1)) [DEFER: ALL] |
| Binary Lifting | — | Kth Ancestor of a Tree Node ([LC 1483](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/)) [ADD: Google] |
| Repeated Function Application | — | Maximize Value of Function in a Ball Passing Game ([LC 2836](https://leetcode.com/problems/maximize-value-of-function-in-a-ball-passing-game/)) [DEFER: ALL] |

### E. Ordered Set and Ordered Map

For Python, learn bisect, SortedList, SortedSet and SortedDict. The last three come from the sortedcontainers package.


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Ordered Window | Contains Duplicate II ([LC 219](https://leetcode.com/problems/contains-duplicate-ii/)) [DEFER: ALL] [REPEAT] | Contains Duplicate III ([LC 220](https://leetcode.com/problems/contains-duplicate-iii/)) [ADD: Google] |
| Dynamic Median | Sliding Window Median ([LC 480](https://leetcode.com/problems/sliding-window-median/)) — Topic 9 [ADD: Google] [REPEAT] | — |
| Dynamic Interval Insertion | My Calendar I ([LC 729](https://leetcode.com/problems/my-calendar-i/)) — Topic 11 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Dynamic Interval Merging | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/)) — Topic 11 [DEFER: ALL] [REPEAT] | — |
| Floor and Ceiling Lookup | — | Minimum Absolute Difference Between Elements With Constraint ([LC 2817](https://leetcode.com/problems/minimum-absolute-difference-between-elements-with-constraint/)) [DEFER: ALL] |
| Ordered Prefix Sum | — | Max Sum of Rectangle No Larger Than K ([LC 363](https://leetcode.com/problems/max-sum-of-rectangle-no-larger-than-k/)) [DEFER: ALL] |
| Dynamic Sorted Ranking | — | Design a Food Rating System ([LC 2353](https://leetcode.com/problems/design-a-food-rating-system/)) [DEFER: ALL] |
| Multiple Ordered Sets | — | Design a Number Container System ([LC 2349](https://leetcode.com/problems/design-a-number-container-system/)) [DEFER: ALL] |
| Dynamic Stock Prices | — | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problems/stock-price-fluctuation/)) [DEFER: ALL] |
| Nearest Available Position | — | Exam Room ([LC 855](https://leetcode.com/problems/exam-room/)) [DEFER: ALL] |

### F. Coordinate Compression


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Rank Conversion | — | Rank Transform of an Array ([LC 1331](https://leetcode.com/problems/rank-transform-of-an-array/)) [ADD: Google] |
| Rank + Frequency | — | How Many Numbers Are Smaller Than the Current Number ([LC 1365](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/)) [DEFER: ALL] |
| Index Compression + Fenwick Tree | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)) [ADD: Google] [REPEAT] | — |
| Coordinate Compression + Segment Tree | Falling Squares ([LC 699](https://leetcode.com/problems/falling-squares/)) [DEFER: ALL] [REPEAT] | — |
| Matrix Ranking + DSU | — | Rank Transform of a Matrix ([LC 1632](https://leetcode.com/problems/rank-transform-of-a-matrix/)) [DEFER: ALL] |

### G. Square Root Decomposition and Offline Queries


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Square Root Decomposition | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) [ADD: Google] [REPEAT] | Square Root Decomposition ([GFG tutorial](https://www.geeksforgeeks.org/dsa/square-root-sqrt-decomposition-algorithm/) — no standalone practice link verified) [DEFER: ALL] |
| Offline Range Queries | — | Mo's Algorithm ([GFG tutorial](https://www.geeksforgeeks.org/dsa/mos-algo-with-update-and-without-update/) — no standalone practice link verified) [DEFER: ALL] |
| Offline Queries + Sorting | Edge Length Limited Paths ([LC 1697](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/)) — Topic 25 [DEFER: ALL] [REPEAT] | Maximum Sum Queries ([LC 2736](https://leetcode.com/problems/maximum-sum-queries/)) [DEFER: ALL] |

### H. Advanced Data Structure Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Skip List | — | Design Skiplist ([LC 1206](https://leetcode.com/problems/design-skiplist/)) [DEFER: ALL] |
| Randomized Set | — | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/)) [CORE] |
| Randomized Multiset | — | Insert Delete GetRandom O(1) — Duplicates Allowed ([LC 381](https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed/)) [ADD: Google, OpenAI] |
| Frequency Buckets + DLL | LFU Cache ([LC 460](https://leetcode.com/problems/lfu-cache/)) — Topic 13 [ADD: Google, Amazon, OpenAI] [REPEAT] | All O(1) Data Structure ([LC 432](https://leetcode.com/problems/all-oone-data-structure/)) [DEFER: ALL] |
| Persistent Versioning | Snapshot Array ([LC 1146](https://leetcode.com/problems/snapshot-array/)) — Topic 10 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |

Recommended priority — In this order


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Range Sum Query – Mutable, Fenwick Tree ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) | 🔴 Must do |
| 2 | Range Sum Query – Mutable, Segment Tree ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) | 🔴 Must do |
| 3 | Range Minimum Query ([GFG](https://www.geeksforgeeks.org/problems/range-minimum-query/1)) | 🔴 Must do |
| 4 | Rank Transform of an Array ([LC 1331](https://leetcode.com/problems/rank-transform-of-an-array/)) | 🔴 Must do |
| 5 | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)) | 🔴 Must do |
| 6 | Count of Range Sum ([LC 327](https://leetcode.com/problems/count-of-range-sum/)) | 🔴 Must do |
| 7 | Contains Duplicate III ([LC 220](https://leetcode.com/problems/contains-duplicate-iii/)) | 🔴 Must do |
| 8 | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/)) | 🔴 Must do |
| 9 | Lazy Propagation ([GFG tutorial](https://www.geeksforgeeks.org/dsa/lazy-propagation-in-segment-tree/) — no standalone practice link verified) | 🟡 Recommended |
| 10 | Falling Squares ([LC 699](https://leetcode.com/problems/falling-squares/)) | 🟡 Recommended |
| 11 | Kth Ancestor of Tree Node ([LC 1483](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/)) | 🟡 Recommended |
| 12 | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problems/stock-price-fluctuation/)) | 🟡 Recommended |
| 13 | Longest Increasing Subsequence II ([LC 2407](https://leetcode.com/problems/longest-increasing-subsequence-ii/)) | 🟡 Recommended |
| 14 | Range Module ([LC 715](https://leetcode.com/problems/range-module/)) | 🟢 Advanced |
| 15 | All O(1) Data Structure ([LC 432](https://leetcode.com/problems/all-oone-data-structure/)) | 🟢 Advanced |
| 16 | Design Skiplist ([LC 1206](https://leetcode.com/problems/design-skiplist/)) | 🟢 Advanced |
| 17 | Mo's Algorithm ([GFG tutorial](https://www.geeksforgeeks.org/dsa/mos-algo-with-update-and-without-update/) — no standalone practice link verified) | 🟢 Advanced |

## 28. Design Problems

These are coding interview data structure design problems, separate from high-level system design and object-oriented design.

### A. HashMap and HashSet Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Custom HashSet | — | Design HashSet ([LC 705](https://leetcode.com/problems/design-hashset/)) [CORE] |
| Custom HashMap | — | Design HashMap ([LC 706](https://leetcode.com/problems/design-hashmap/)) [CORE] |
| HashMap + Array | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/)) — Topic 27 [CORE] [REPEAT] | — |
| HashMap + Index Set | Randomized Collection ([LC 381](https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed/)) — Topic 27 [ADD: Google, OpenAI] [REPEAT] | — |
| HashMap + Multiple Collections | Number Container System ([LC 2349](https://leetcode.com/problems/design-a-number-container-system/)) — Topic 27 [DEFER: ALL] [REPEAT] | — |
| Bidirectional Mapping | — | Encode and Decode TinyURL ([LC 535](https://leetcode.com/problems/encode-and-decode-tinyurl/)) [DEFER: ALL] |
| HashMap + Aggregation | — | Design Underground System ([LC 1396](https://leetcode.com/problems/design-underground-system/)) [ADD: Google, Amazon, OpenAI] |
| HashMap + Frequency | — | Frequency Tracker ([LC 2671](https://leetcode.com/problems/frequency-tracker/)) [ADD: OpenAI] |

### B. Cache Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| HashMap + Doubly Linked List | LRU Cache ([LC 146](https://leetcode.com/problems/lru-cache/)) [CORE] [REPEAT] | — |
| HashMap + Frequency Buckets + DLL | LFU Cache ([LC 460](https://leetcode.com/problems/lfu-cache/)) — Topic 13 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Constant-Time Frequency Tracking | All O(1) Data Structure ([LC 432](https://leetcode.com/problems/all-oone-data-structure/)) — Topic 27 [DEFER: ALL] [REPEAT] | — |
| Time-Based Expiration | — | Cache With Time Limit ([LC 2622](https://leetcode.com/problems/cache-with-time-limit/)) — JavaScript-specific [ADD: OpenAI] |
| Token Expiration | — | Design Authentication Manager ([LC 1797](https://leetcode.com/problems/design-authentication-manager/)) [ADD: OpenAI] |

### C. Stack, Queue and Deque Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Minimum Tracking | Min Stack ([LC 155](https://leetcode.com/problems/min-stack/)) [CORE] [REPEAT] | — |
| Maximum Tracking | Max Stack ([LC 716](https://leetcode.com/problems/max-stack/)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Frequency Tracking | Maximum Frequency Stack ([LC 895](https://leetcode.com/problems/maximum-frequency-stack/)) [DEFER: ALL] [REPEAT] | — |
| Lazy Increment | Stack With Increment Operation ([LC 1381](https://leetcode.com/problems/design-a-stack-with-increment-operation/)) [DEFER: ALL] [REPEAT] | — |
| Queue Using Stacks | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problems/implement-queue-using-stacks/)) [CORE] [REPEAT] | — |
| Stack Using Queues | Implement Stack Using Queues ([LC 225](https://leetcode.com/problems/implement-stack-using-queues/)) [DEFER: ALL] [REPEAT] | — |
| Circular Buffer | Design Circular Queue ([LC 622](https://leetcode.com/problems/design-circular-queue/)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT]<br>Design Circular Deque ([LC 641](https://leetcode.com/problems/design-circular-deque/)) [DEFER: ALL] [REPEAT] | — |
| Two Deques | Front Middle Back Queue ([LC 1670](https://leetcode.com/problems/design-front-middle-back-queue/)) [DEFER: ALL] [REPEAT] | — |
| Multiple Stacks | Dinner Plate Stacks ([LC 1172](https://leetcode.com/problems/dinner-plate-stacks/)) [DEFER: ALL] [REPEAT] | — |
| Multiple Queues | — | Design a Router ([LC 3508](https://leetcode.com/problems/implement-router/)) [ADD: OpenAI] |

### D. Data Stream Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Running Median | Find Median From Data Stream ([LC 295](https://leetcode.com/problems/find-median-from-data-stream/)) [CORE] [REPEAT] | — |
| Running Kth Largest | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problems/kth-largest-element-in-a-stream/)) [DEFER: ALL] [REPEAT] | — |
| Moving Average | Moving Average From Data Stream ([LC 346](https://leetcode.com/problems/moving-average-from-data-stream/)) 🔒 [ADD: Apple, OpenAI] [REPEAT] | — |
| Sliding Time Window | Number of Recent Calls ([LC 933](https://leetcode.com/problems/number-of-recent-calls/)) [CORE] [REPEAT] | — |
| Hit Counter | Design Hit Counter ([LC 362](https://leetcode.com/problems/design-hit-counter/)) 🔒 [ADD: Amazon, OpenAI] [REPEAT] | — |
| First Unique Element | First Non-Repeating Character in Stream ([GFG](https://www.geeksforgeeks.org/problems/first-non-repeating-character-in-a-stream1216/1)) [DEFER: ALL] [REPEAT] | First Unique Number ([LC 1429](https://leetcode.com/problems/first-unique-number/)) 🔒 [DEFER: ALL] |
| Prefix Product | — | Product of the Last K Numbers ([LC 1352](https://leetcode.com/problems/product-of-the-last-k-numbers/)) [ADD: Google, Amazon, OpenAI] |
| Ordered Data Stream | — | Design an Ordered Stream ([LC 1656](https://leetcode.com/problems/design-an-ordered-stream/)) [DEFER: ALL] |
| Rate Limiting | — | Logger Rate Limiter ([LC 359](https://leetcode.com/problems/logger-rate-limiter/)) 🔒 [CORE] |
| Stream Statistics | — | Finding MK Average ([LC 1825](https://leetcode.com/problems/finding-mk-average/)) [DEFER: ALL] |
| Dynamic Interval Stream | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problems/data-stream-as-disjoint-intervals/)) [DEFER: ALL] [REPEAT] | — |

### E. Time-Based and Version-Based Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Timestamp + Binary Search | Time Based Key-Value Store ([LC 981](https://leetcode.com/problems/time-based-key-value-store/)) [CORE] [REPEAT] | — |
| Snapshot Versioning | Snapshot Array ([LC 1146](https://leetcode.com/problems/snapshot-array/)) [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Dynamic Price Tracking | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problems/stock-price-fluctuation/)) [DEFER: ALL] [REPEAT] | — |
| Time-Based Aggregation | — | Tweet Counts Per Frequency ([LC 1348](https://leetcode.com/problems/tweet-counts-per-frequency/)) [DEFER: ALL] |
| Log Storage | — | Design Log Storage System ([LC 635](https://leetcode.com/problems/design-log-storage-system/)) 🔒 [DEFER: ALL] |
| Versioned Text Editing | — | Design a Text Editor ([LC 2296](https://leetcode.com/problems/design-a-text-editor/)) [ADD: Apple, OpenAI] |

### F. Iterator Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Lazy Inorder Traversal | BST Iterator ([LC 173](https://leetcode.com/problems/binary-search-tree-iterator/)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | — |
| Bidirectional Traversal | BST Iterator II ([LC 1586](https://leetcode.com/problems/binary-search-tree-iterator-ii/)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Nested Traversal | Flatten Nested List Iterator ([LC 341](https://leetcode.com/problems/flatten-nested-list-iterator/)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | — |
| Lookahead Iterator | — | Peeking Iterator ([LC 284](https://leetcode.com/problems/peeking-iterator/)) [CORE] |
| Combination Generation | — | Iterator for Combination ([LC 1286](https://leetcode.com/problems/iterator-for-combination/)) [DEFER: ALL] |
| Compressed Data Iterator | — | RLE Iterator ([LC 900](https://leetcode.com/problems/rle-iterator/)) [ADD: Apple, OpenAI] |
| Multiple Iterators | — | Zigzag Iterator ([LC 281](https://leetcode.com/problems/zigzag-iterator/)) 🔒 [DEFER: ALL] |
| Matrix Iterator | — | Flatten 2D Vector ([LC 251](https://leetcode.com/problems/flatten-2d-vector/)) 🔒 [DEFER: ALL] |

### G. Trie and File System Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Trie | Implement Trie ([LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/)) [CORE] [REPEAT] | — |
| Frequency Trie | Implement Trie II ([LC 1804](https://leetcode.com/problems/implement-trie-ii-prefix-tree/)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Wildcard Search | Design Add and Search Words ([LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/)) [CORE] [REPEAT] | — |
| Autocomplete | Design Search Autocomplete System ([LC 642](https://leetcode.com/problems/design-search-autocomplete-system/)) 🔒 [ADD: Google] [REPEAT] | — |
| Hierarchical Storage | Design File System ([LC 1166](https://leetcode.com/problems/design-file-system/)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Directory and File Management | Design In-Memory File System ([LC 588](https://leetcode.com/problems/design-in-memory-file-system/)) 🔒 [ADD: Google] [REPEAT] | — |
| Dictionary Matching | Implement Magic Dictionary ([LC 676](https://leetcode.com/problems/implement-magic-dictionary/)) [DEFER: ALL] [REPEAT] | — |
| Hierarchical Folder Filtering | — | Remove Duplicate Folders in System ([LC 1948](https://leetcode.com/problems/delete-duplicate-folders-in-system/)) [DEFER: ALL] |

### H. Heap, Ranking and Scheduling Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Social Feed + K-Way Merge | — | Design Twitter ([LC 355](https://leetcode.com/problems/design-twitter/)) [ADD: Google, Amazon, OpenAI] |
| Dynamic Ranking | Design Food Rating System ([LC 2353](https://leetcode.com/problems/design-a-food-rating-system/)) [DEFER: ALL] [REPEAT] | Design a Leaderboard ([LC 1244](https://leetcode.com/problems/design-a-leaderboard/)) 🔒 [DEFER: ALL] |
| Sequential Ranking | — | Sequentially Ordinal Rank Tracker ([LC 2102](https://leetcode.com/problems/sequentially-ordinal-rank-tracker/)) [DEFER: ALL] |
| Minimum Available Resource | — | Seat Reservation Manager ([LC 1845](https://leetcode.com/problems/seat-reservation-manager/)) [ADD: Amazon, OpenAI] |
| Resource Assignment | — | Design Phone Directory ([LC 379](https://leetcode.com/problems/design-phone-directory/)) 🔒 [DEFER: ALL] |
| Task Priority Management | — | Design Task Manager ([LC 3408](https://leetcode.com/problems/design-task-manager/)) [DEFER: ALL] |
| Rental Management | — | Design Movie Rental System ([LC 1912](https://leetcode.com/problems/design-movie-rental-system/)) [DEFER: ALL] |
| Infinite Set | — | Smallest Number in Infinite Set ([LC 2336](https://leetcode.com/problems/smallest-number-in-infinite-set/)) [DEFER: ALL] |

### I. Calendar and Range Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Single Booking | My Calendar I ([LC 729](https://leetcode.com/problems/my-calendar-i/)) [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Double Booking | My Calendar II ([LC 731](https://leetcode.com/problems/my-calendar-ii/)) [DEFER: ALL] [REPEAT] | — |
| Maximum Concurrent Bookings | My Calendar III ([LC 732](https://leetcode.com/problems/my-calendar-iii/)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Range Tracking | Range Module ([LC 715](https://leetcode.com/problems/range-module/)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Range Sum | Range Sum Query Mutable ([LC 307](https://leetcode.com/problems/range-sum-query-mutable/)) [ADD: Google] [REPEAT] | — |
| Range Frequency | Range Frequency Queries ([LC 2080](https://leetcode.com/problems/range-frequency-queries/)) [DEFER: ALL] [REPEAT] | — |
| Interval Counting | Count Integers in Intervals ([LC 2276](https://leetcode.com/problems/count-integers-in-intervals/)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Seat Selection | Exam Room ([LC 855](https://leetcode.com/problems/exam-room/)) [DEFER: ALL] [REPEAT] | — |

### J. Object-Oriented Simulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Navigation History | Design Browser History ([LC 1472](https://leetcode.com/problems/design-browser-history/)) [DEFER: ALL] [REPEAT] | — |
| Parking Management | — | Design Parking System ([LC 1603](https://leetcode.com/problems/design-parking-system/)) [DEFER: ALL] |
| Banking Transactions | — | Simple Bank System ([LC 2043](https://leetcode.com/problems/simple-bank-system/)) [DEFER: ALL] |
| Board State Tracking | — | Design Tic-Tac-Toe ([LC 348](https://leetcode.com/problems/design-tic-tac-toe/)) 🔒 [DEFER: ALL] |
| Grid Movement + Collision | — | Design Snake Game ([LC 353](https://leetcode.com/problems/design-snake-game/)) 🔒 [DEFER: ALL] |
| Board Validation | — | Design Valid Tic-Tac-Toe State ([LC 794](https://leetcode.com/problems/valid-tic-tac-toe-state/)) [DEFER: ALL] |
| Transportation Tracking | — | Design Underground System ([LC 1396](https://leetcode.com/problems/design-underground-system/)) [ADD: Google, Amazon, OpenAI] [REPEAT] |
| Spreadsheet Operations | — | Design Spreadsheet ([LC 3484](https://leetcode.com/problems/design-spreadsheet/)) [DEFER: ALL] |
| Memory Allocation | — | Design Memory Allocator ([LC 2502](https://leetcode.com/problems/design-memory-allocator/)) [DEFER: ALL] |
| Discount Management | — | Apply Discount Every N Orders ([LC 1357](https://leetcode.com/problems/apply-discount-every-n-orders/)) [DEFER: ALL] |

Recommended priority — Overall Design Problems


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Design HashMap ([LC 706](https://leetcode.com/problems/design-hashmap/)) | 🔴 Must do |
| 2 | Min Stack ([LC 155](https://leetcode.com/problems/min-stack/)) | 🔴 Must do |
| 3 | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problems/implement-queue-using-stacks/)) | 🔴 Must do |
| 4 | Design Circular Queue ([LC 622](https://leetcode.com/problems/design-circular-queue/)) | 🔴 Must do |
| 5 | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/)) | 🔴 Must do |
| 6 | LRU Cache ([LC 146](https://leetcode.com/problems/lru-cache/)) | 🔴 Must do |
| 7 | LFU Cache ([LC 460](https://leetcode.com/problems/lfu-cache/)) | 🔴 Must do |
| 8 | Time Based Key-Value Store ([LC 981](https://leetcode.com/problems/time-based-key-value-store/)) | 🔴 Must do |
| 9 | Snapshot Array ([LC 1146](https://leetcode.com/problems/snapshot-array/)) | 🔴 Must do |
| 10 | Find Median From Data Stream ([LC 295](https://leetcode.com/problems/find-median-from-data-stream/)) | 🔴 Must do |
| 11 | Design Twitter ([LC 355](https://leetcode.com/problems/design-twitter/)) | 🔴 Must do |
| 12 | Implement Trie ([LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/)) | 🔴 Must do |
| 13 | Design Add and Search Words ([LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/)) | 🔴 Must do |
| 14 | BST Iterator ([LC 173](https://leetcode.com/problems/binary-search-tree-iterator/)) | 🔴 Must do |
| 15 | Design Underground System ([LC 1396](https://leetcode.com/problems/design-underground-system/)) | 🔴 Must do |
| 16 | Design Browser History ([LC 1472](https://leetcode.com/problems/design-browser-history/)) | 🟡 Recommended |
| 17 | Design Authentication Manager ([LC 1797](https://leetcode.com/problems/design-authentication-manager/)) | 🟡 Recommended |
| 18 | Product of Last K Numbers ([LC 1352](https://leetcode.com/problems/product-of-the-last-k-numbers/)) | 🟡 Recommended |
| 19 | Peeking Iterator ([LC 284](https://leetcode.com/problems/peeking-iterator/)) | 🟡 Recommended |
| 20 | Design Text Editor ([LC 2296](https://leetcode.com/problems/design-a-text-editor/)) | 🟡 Recommended |
| 21 | Design Food Rating System ([LC 2353](https://leetcode.com/problems/design-a-food-rating-system/)) | 🟡 Recommended |
| 22 | Seat Reservation Manager ([LC 1845](https://leetcode.com/problems/seat-reservation-manager/)) | 🟡 Recommended |
| 23 | All O(1) Data Structure ([LC 432](https://leetcode.com/problems/all-oone-data-structure/)) | 🟢 Advanced |
| 24 | Design Movie Rental System ([LC 1912](https://leetcode.com/problems/design-movie-rental-system/)) | 🟢 Advanced |
| 25 | Finding MK Average ([LC 1825](https://leetcode.com/problems/finding-mk-average/)) | 🟢 Advanced |

## Historical roadmap notes (original numbering)

These notes retain the original conversation navigation, progress updates, and historical topic counts. They do not describe the new learning order.

### Original topic 2: Sorting Algorithms

Next topic — 3. Arrays


i am done with sorting too now next topic

Worked for 8s

✅ 1. Mathematics — Completed

✅ 2. Sorting Algorithms — Completed

### Original topic 3: Arrays

Next topic — 4. Hashing


next topic

✅ 1. Mathematics

✅ 2. Sorting Algorithms

✅ 3. Arrays

### Original topic 4: Hashing — HashMap and HashSet

Next topic — 5. Strings


next topic please

✅ 1. Mathematics

✅ 2. Sorting Algorithms

✅ 3. Arrays

✅ 4. Hashing

### Original topic 5: Strings

Next topic — 6. Two Pointers


next

✅ 1–5. Mathematics, Sorting, Arrays, Hashing and Strings

### Original topic 6: Two Pointers

Next topic — 7. Sliding Window


next

✅ 1–6. Mathematics, Sorting, Arrays, Hashing, Strings and Two Pointers

### Original topic 7: Sliding Window

Next topic — 8. Prefix and Suffix Sum


next topic

✅ 1–7. Mathematics, Sorting, Arrays, Hashing, Strings, Two Pointers and Sliding Window

### Original topic 8: Prefix and Suffix Sum

Next topic — 9. Matrix


next topic

✅ 1–8. Mathematics, Sorting, Arrays, Hashing, Strings, Two Pointers, Sliding Window and Prefix/Suffix Sum

### Original topic 9: Matrix

Next topic — 10. Intervals


next

✅ 1–9. Mathematics through Matrix

### Original topic 10: Intervals

Next topic — 11. Queue and Deque


next

✅ 1–10. Mathematics through Intervals

### Original topic 11: Queue and Deque

Next topic — 12. Monotonic Stack and Queue


next topic

✅ 1–11. Mathematics through Queue and Deque

### Original topic 12: Monotonic Stack and Queue

Next topic — 13. Heap and Priority Queue


next

✅ 1–12. Mathematics through Monotonic Stack and Queue

### Original topic 13: Heap and Priority Queue

Next topic — 14. Greedy Algorithms


next

✅ 1–13. Mathematics through Heap and Priority Queue

### Original topic 14: Greedy Algorithms

Remaining topics in our agreed order:

- 15. Binary Tree

- 16. Binary Search Tree

- 17. Trie

- Remaining DSA topics thereafter.


What is the total count until now ? unique not the duplicated probelms ?

Worked for 32s

Total unique problems across Topics 1–14: 430


| # | Topic | Unique problems added |
| --- | --- | --- |
| 1 | Mathematics | 28 |
| 2 | Sorting Algorithms | 26 |
| 3 | Arrays | 37 |
| 4 | Hashing | 28 |
| 5 | Strings | 42 |
| 6 | Two Pointers | 22 |
| 7 | Sliding Window | 31 |
| 8 | Prefix and Suffix Sum | 23 |
| 9 | Matrix | 41 |
| 10 | Intervals | 29 |
| 11 | Queue and Deque | 31 |
| 12 | Monotonic Stack and Queue | 25 |
| 13 | Heap and Priority Queue | 36 |
| 14 | Greedy Algorithms | 31 |
|  | Total | 430 |

This includes existing, missing, recommended and optional problems. Cross-topic repetitions, equivalent problems and repeated priority lists are excluded.


next topic

Worked for 6s

✅ Topics 1–14 mapped — 430 unique problems

### Original topic 15: Binary Tree

Next topic — 16. Binary Search Tree (BST)


next

Worked for 9s

✅ Topics 1–15 mapped

### Original topic 16: Binary Search Tree (BST)

Next topic — 17. Trie


next topic please

✅ Topics 1–16 mapped

### Original topic 17: Trie (Prefix Tree)

Next topic — 18. Binary Search


next

Worked for 6s

✅ Topics 1–17 mapped

### Original topic 18: Binary Search

Next topic — 19. Bit Manipulation


next topic

✅ Topics 1–18 mapped

### Original topic 19: Bit Manipulation

Next topic — 20. Recursion


next

✅ Topics 1–19 mapped

### Original topic 20: Recursion

Next topic — 21. Backtracking


next

✅ Topics 1–20 mapped

### Original topic 21: Backtracking

Next topic — 22. Linked List


next

Worked for 11s

✅ Topics 1–21 mapped

### Original topic 22: Linked List

Next topic — 23. Stack (excluding Monotonic Stack already covered under Topic 12)


next topic

✅ Topics 1–22 mapped

### Original topic 23: Stack

Remaining topics


| # | Topic |
| --- | --- |
| 24 | Graphs |
| 25 | Dynamic Programming |
| 26 | Disjoint Set Union (DSU) |
| 27 | Advanced Data Structures |
| 28 | Design Problems |

Next topic — 24. Graphs


Pasted text(20261231-201800).txtDocument

next -

Worked for 16s

### Original topic 24: Graphs

Next topic — 25. Dynamic Programming


Pasted text(20261231-202004).txtDocument

next -

Worked for 12s

### Original topic 25: Dynamic Programming (DP)

Remaining topics


| # | Topic |
| --- | --- |
| 26 | Disjoint Set Union (DSU) |
| 27 | Advanced Data Structures |
| 28 | Design Problems |

Next topic — 26. Disjoint Set Union (DSU)


next

✅ Topics 1–25 mapped

### Original topic 26: Disjoint Set Union (DSU) — Union Find

Next topic — 27. Advanced Data Structures

- Fenwick Tree (Binary Indexed Tree)

- Segment Tree

- Lazy Propagation

- Sparse Table

- Ordered Set and Ordered Map

- Coordinate Compression

- Other advanced range-query patterns


next

✅ Topics 1–26 mapped

### Original topic 27: Advanced Data Structures

Next topic — 28. Design Problems (final topic)


next

✅ Topics 1–27 mapped

### Original topic 28: Design Problems

Final DSA Roadmap — All 28 Topics Mapped


| # | Topic | # | Topic |
| --- | --- | --- | --- |
| 1 | Mathematics | 15 | Binary Tree |
| 2 | Sorting Algorithms | 16 | Binary Search Tree |
| 3 | Arrays | 17 | Trie |
| 4 | Hashing | 18 | Binary Search |
| 5 | Strings | 19 | Bit Manipulation |
| 6 | Two Pointers | 20 | Recursion |
| 7 | Sliding Window | 21 | Backtracking |
| 8 | Prefix and Suffix Sum | 22 | Linked List |
| 9 | Matrix | 23 | Stack |
| 10 | Intervals | 24 | Graphs |
| 11 | Queue and Deque | 25 | Dynamic Programming |
| 12 | Monotonic Stack and Queue | 26 | Disjoint Set Union |
| 13 | Heap and Priority Queue | 27 | Advanced Data Structures |
| 14 | Greedy Algorithms | 28 | Design Problems |

All 28 DSA topics are now mapped pattern-wise, including your existing problems, missing variations, interview priorities and practice links.


total unqique number ?

Worked for 48s

Total unique problems across all 28 topics: 1,100


| # | Topic | Unique problems added |
| --- | --- | --- |
| 1 | Mathematics | 28 |
| 2 | Sorting Algorithms | 26 |
| 3 | Arrays | 37 |
| 4 | Hashing | 28 |
| 5 | Strings | 42 |
| 6 | Two Pointers | 22 |
| 7 | Sliding Window | 31 |
| 8 | Prefix and Suffix Sum | 23 |
| 9 | Matrix | 41 |
| 10 | Intervals | 29 |
| 11 | Queue and Deque | 31 |
| 12 | Monotonic Stack and Queue | 25 |
| 13 | Heap and Priority Queue | 36 |
| 14 | Greedy Algorithms | 31 |
|  | Subtotal (1–14) | 430 |
| 15 | Binary Tree | 73 |
| 16 | Binary Search Tree | 37 |
| 17 | Trie | 34 |
| 18 | Binary Search | 54 |
| 19 | Bit Manipulation | 51 |
| 20 | Recursion | 41 |
| 21 | Backtracking | 34 |
| 22 | Linked List | 42 |
| 23 | Stack | 38 |
| 24 | Graphs | 73 |
| 25 | Dynamic Programming | 85 |
| 26 | Disjoint Set Union | 31 |
| 27 | Advanced Data Structures | 39 |
| 28 | Design Problems | 38 |
|  | Subtotal (15–28) | 670 |
|  | Grand Total | 1,100 |

This includes existing, missing, recommended, advanced and optional problems, along with implementation exercises. Cross-topic duplicates and identified equivalent problems have been excluded.


---

## Link audit — December 31, 2026

This audit covers every link in the uploaded file, including historical priority lists and repeated entries. The original topic order, patterns, problems, company tags, and counts are retained.

| Check | Result |
| --- | --- |
| LeetCode IDs verified against individual problem-page headings | 932 |
| GFG search entries resolved to individual practice pages (including named variants) | 199 |
| GFG search entries resolved to relevant tutorials rather than standalone judge problems | 20 |
| GFG search entries without a verified exact matching link | 1 |
| Platform-only search URLs remaining | 0 |

GFG counts are distinct original search phrases, not unique underlying practice problems. Some phrases refer to the same exercise. Premium LeetCode problems retain their direct URLs; access may require a subscription.

### GFG entries without a verified standalone practice page

A tutorial is linked where a matching instructional article was verified. Absence of a verified practice link does not prove that the platform has never hosted one.

| Original problem or pattern | Result |
| --- | --- |
| Count Primes in Range | [GFG tutorial](https://www.geeksforgeeks.org/dsa/count-primes-ranges/) — standalone practice page not verified |
| Bucket Sort | [GFG tutorial](https://www.geeksforgeeks.org/dsa/bucket-sort-in-python/) — standalone practice page not verified |
| Radix Sort | [GFG tutorial](https://www.geeksforgeeks.org/dsa/radix-sort/) — standalone practice page not verified |
| Rotate 180° | [GFG tutorial](https://www.geeksforgeeks.org/dsa/rotate-matrix-180-degree/) — standalone practice page not verified |
| XOR of Numbers in a Given Range | [GFG tutorial](https://www.geeksforgeeks.org/dsa/xor-of-all-the-elements-in-the-given-range-l-r/) — standalone practice page not verified |
| Minimum of Every Window of Size K | No exact individual GFG practice page or matching tutorial verified |
| Maximum XOR Subarray | [GFG tutorial](https://www.geeksforgeeks.org/dsa/find-the-maximum-subarray-xor-in-a-given-array/) — standalone practice page not verified |
| Check, Set and Clear Bits | [GFG tutorial](https://www.geeksforgeeks.org/dsa/set-clear-and-toggle-a-given-bit-of-a-number-in-c/) — standalone practice page not verified |
| Bit Manipulation | [GFG tutorial](https://www.geeksforgeeks.org/dsa/all-about-bit-manipulation/) — standalone practice page not verified |
| One's and Two's Complement | [GFG tutorial](https://www.geeksforgeeks.org/dsa/1s-2s-complement-binary-number/) — standalone practice page not verified |
| Hamiltonian Cycle | [GFG tutorial](https://www.geeksforgeeks.org/dsa/hamiltonian-path-cycle-in-python/) — standalone practice page not verified |
| Crossword Puzzle | [GFG tutorial](https://www.geeksforgeeks.org/dsa/solve-crossword-puzzle/) — standalone practice page not verified |
| Knight's Tour | [GFG tutorial](https://www.geeksforgeeks.org/dsa/the-knights-tour-problem/) — standalone practice page not verified |
| 0–1 BFS | [GFG tutorial](https://www.geeksforgeeks.org/dsa/0-1-bfs-algorithm-for-competitive-programming/) — standalone practice page not verified |
| Range Maximum Query | [GFG tutorial](https://www.geeksforgeeks.org/dsa/segment-tree-set-2-range-maximum-query-node-update/) — standalone practice page not verified |
| Sparse Table Implementation | [GFG tutorial](https://www.geeksforgeeks.org/dsa/sparse-table/) — standalone practice page not verified |
| Lazy Propagation | [GFG tutorial](https://www.geeksforgeeks.org/dsa/lazy-propagation-in-segment-tree/) — standalone practice page not verified |
| Range Maximum Using Sparse Table | [GFG tutorial](https://www.geeksforgeeks.org/dsa/sparse-table/) — standalone practice page not verified |
| Lazy Propagation in Segment Tree | [GFG tutorial](https://www.geeksforgeeks.org/dsa/lazy-propagation-in-segment-tree/) — standalone practice page not verified |
| Square Root Decomposition | [GFG tutorial](https://www.geeksforgeeks.org/dsa/square-root-sqrt-decomposition-algorithm/) — standalone practice page not verified |
| Mo's Algorithm | [GFG tutorial](https://www.geeksforgeeks.org/dsa/mos-algo-with-update-and-without-update/) — standalone practice page not verified |

### Named practice variants

| Original entry | Practice match / qualification |
| --- | --- |
| Pascal's Triangle I — Find Element | [GFG practice](https://www.geeksforgeeks.org/problems/ncr1019/1) — equivalent nCr calculation |
| Armstrong Number | [GFG practice](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1) — 3-digit version |
| Euclidean Algorithm | [GFG practice](https://www.geeksforgeeks.org/problems/gcd-of-two-numbers3459/1) — GCD exercise; apply Euclid's algorithm |
| Left Rotate by One | [GFG practice](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1) — use d = 1 |
| Print LCS | [GFG practice](https://www.geeksforgeeks.org/problems/print-all-lcs-sequences3413/1) — variant: returns all LCS strings |
