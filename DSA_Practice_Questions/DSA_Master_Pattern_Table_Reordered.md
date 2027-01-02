# DSA master pattern table — company priorities

Original roadmap rearranged into the finalized learning order, retaining its **Pattern | Existing Problems | Missing Problems** structure. New recommendations are inserted only into the applicable Missing Problems cells (plus one new queue pattern).

**Updated study targets (unique LeetCode problems):** Google 306; Amazon 233; Apple 196; OpenAI 196. Shared foundation: 149; combined total: 375. Additional GFG/implementation study remains as tagged. These are preparation recommendations, not verified company question frequencies. Prior count and priorities from the original transcript are historical; company tags govern active study. LC links use direct problem URLs where verified, otherwise a problem ID search; GFG links are site searches and not individually validated. 🔒 indicates a premium problem.

**[NEW]** = newly added company-oriented recommendation. For premium exercises, practice the concept independently if you do not have access.

**Why the six additions?** Log sorting and user-event aggregation for business data workflows; robot navigation for unknown-grid DFS; web crawling for graph/practical engineering; multithreaded crawling and a bounded blocking queue for concurrency practice. Concurrency additions are most relevant to roles testing concurrent software.

## Company priority tags
[CORE] = shared foundation for Google, Amazon, Apple, OpenAI (do once; already-completed problems only need revision).

[ADD: Google, Amazon, Apple, OpenAI] = additional practice only for the named company or companies; defer for all others.

[STUDY: ALL] / [STUDY: Google] = understand or implement the algorithm once, not another LeetCode problem.

[DEFER: ALL] = remove from active preparation for now, not a guarantee it will never be asked.

[REPEAT] = same extracted problem appears elsewhere in the master roadmap; do not count or solve it again merely because it is in another pattern.

Existing/Missing headings, patterns, problem wording, positions within each topic and original progress marks are preserved. Only master pattern tables are tagged. The older priority lists are retained for reference; use the company tags instead. Conversation-order notes and old topic counts are preserved in a historical appendix with their original numbering.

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
| Digit Extraction | — | Count Digits ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Digits)) [DEFER: ALL]<br>Reverse Integer ([LC 7](https://leetcode.com/problemset/?search=7)) [ADD: Apple]<br>Palindrome Number ([LC 9](https://leetcode.com/problemset/?search=9)) [ADD: Apple]<br>Armstrong Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Armstrong+Number)) [DEFER: ALL] |
| GCD and LCM | Euclidean Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Euclidean+Algorithm)) [STUDY: ALL] | Find GCD of Array ([LC 1979](https://leetcode.com/problemset/?search=1979)) [DEFER: ALL] |
| Divisor Enumeration | Print All Divisors ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+All+Divisors)) [DEFER: ALL] | Perfect Number ([LC 507](https://leetcode.com/problemset/?search=507)) [DEFER: ALL] |
| Prime Numbers | Check Prime ([GFG](https://www.geeksforgeeks.org/search/?gq=Check+Prime)) [DEFER: ALL]<br>Print All Prime Factors ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+All+Prime+Factors)) [DEFER: ALL] | — |
| Sieve of Eratosthenes | Sieve ([GFG](https://www.geeksforgeeks.org/search/?gq=Sieve)) [DEFER: ALL]<br>Count Primes in Range ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Primes+in+Range)) [DEFER: ALL]<br>Smallest Prime Factor ([GFG](https://www.geeksforgeeks.org/search/?gq=Smallest+Prime+Factor)) [DEFER: ALL] | Count Primes ([LC 204](https://leetcode.com/problemset/?search=204)) [DEFER: ALL] |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problemset/?search=50)) [CORE] | Modular Exponentiation ([GFG](https://www.geeksforgeeks.org/search/?gq=Modular+Exponentiation)) [DEFER: ALL] |
| Mathematical Equations | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Missing+and+Repeating+Number)) [DEFER: ALL] | Missing Number ([LC 268](https://leetcode.com/problemset/?search=268)) [CORE] |
| Combinatorics | — | Pascal's Triangle I — Find Element ([GFG nCr](https://www.geeksforgeeks.org/search/?gq=Pascal%27s+Triangle+I+%E2%80%94+Find+Element)) [DEFER: ALL]<br>Pascal's Triangle II — Generate Row ([LC 119](https://leetcode.com/problemset/?search=119)) [DEFER: ALL]<br>Pascal's Triangle III — Generate Triangle ([LC 118](https://leetcode.com/problemset/?search=118)) [DEFER: ALL] |
| Factorials | — | Factorial Trailing Zeroes ([LC 172](https://leetcode.com/problemset/?search=172)) [DEFER: ALL] |
| Integer Division | Divide Two Integers ([LC 29](https://leetcode.com/problemset/?search=29)) [DEFER: ALL] | — |
| Mathematical Roots | Sqrt(x) ([LC 69](https://leetcode.com/problemset/?search=69)) [CORE]<br>Nth Root ([GFG](https://www.geeksforgeeks.org/search/?gq=Nth+Root)) [DEFER: ALL] | — |
| Cycle Detection | — | Happy Number ([LC 202](https://leetcode.com/problemset/?search=202)) [DEFER: ALL] |
| Digital Root | — | Add Digits ([LC 258](https://leetcode.com/problemset/?search=258)) [DEFER: ALL] |
| Mathematical Geometry | — | Max Points on a Line ([LC 149](https://leetcode.com/problemset/?search=149)) [ADD: Google] |

## 2. Sorting Algorithms


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Selection-based Sorting | Selection Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Selection+Sort)) [DEFER: ALL] | — |
| Adjacent Swapping | — | Bubble Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Bubble+Sort)) [DEFER: ALL] |
| Insertion-based Sorting | Insertion Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Insertion+Sort)) [STUDY: ALL] | — |
| Divide and Conquer | Merge Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+Sort)) [STUDY: ALL] | Count Inversions ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Inversions)) [STUDY: Google]<br>Reverse Pairs ([LC 493](https://leetcode.com/problemset/?search=493)) [ADD: Google] |
| Partition-based Sorting | Quick Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Quick+Sort)) [STUDY: ALL] | Quickselect — Kth Largest Element ([LC 215](https://leetcode.com/problemset/?search=215)) [CORE] |
| Three-way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problemset/?search=75)) [CORE] | — |
| Heap-based Sorting | Min Heap ([GFG](https://www.geeksforgeeks.org/search/?gq=Min+Heap)) [STUDY: ALL]<br>Max Heap ([GFG](https://www.geeksforgeeks.org/search/?gq=Max+Heap)) [DEFER: ALL] | Heap Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Heap+Sort)) [DEFER: ALL] |
| Frequency-based Sorting | — | Counting Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Counting+Sort)) [DEFER: ALL]<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problemset/?search=451)) [DEFER: ALL] |
| Digit-based Sorting | — | Radix Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Radix+Sort)) [DEFER: ALL] |
| Bucket-based Sorting | Top K Frequent Elements ([LC 347](https://leetcode.com/problemset/?search=347)) [CORE] | Bucket Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Bucket+Sort)) [DEFER: ALL]<br>Maximum Gap ([LC 164](https://leetcode.com/problemset/?search=164)) [DEFER: ALL] |
| Cyclic Sort / Index Placement | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Missing+and+Repeating+Number)) [DEFER: ALL] [REPEAT] | Missing Number ([LC 268](https://leetcode.com/problemset/?search=268)) [CORE] [REPEAT]<br>Find All Disappeared Numbers ([LC 448](https://leetcode.com/problemset/?search=448)) [DEFER: ALL]<br>Find All Duplicates ([LC 442](https://leetcode.com/problemset/?search=442)) [DEFER: ALL]<br>First Missing Positive ([LC 41](https://leetcode.com/problemset/?search=41)) [CORE] |
| Merging Sorted Collections | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problemset/?search=21)) [CORE]<br>Merge K Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+K+Sorted+Arrays)) [DEFER: ALL] | Merge Sorted Array ([LC 88](https://leetcode.com/problemset/?search=88)) [CORE]<br>Merge Without Extra Space ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+Without+Extra+Space)) [DEFER: ALL] |
| Custom Comparator | — | Largest Number ([LC 179](https://leetcode.com/problemset/?search=179)) [DEFER: ALL]<br>Reorder Data in Log Files ([LC 937](https://leetcode.com/problems/reorder-data-in-log-files/)) [NEW] [ADD: Amazon, Apple] |

Sorting — Recommended Priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Count Inversions ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Inversions))<br>Reverse Pairs ([LC 493](https://leetcode.com/problemset/?search=493))<br>Quickselect ([LC 215](https://leetcode.com/problemset/?search=215))<br>Merge Sorted Array ([LC 88](https://leetcode.com/problemset/?search=88))<br>Merge Without Extra Space ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+Without+Extra+Space))<br>First Missing Positive ([LC 41](https://leetcode.com/problemset/?search=41)) |
| 🟡 Recommended | Bubble Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Bubble+Sort))<br>Heap Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Heap+Sort))<br>Counting Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Counting+Sort))<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problemset/?search=451))<br>Find All Disappeared Numbers ([LC 448](https://leetcode.com/problemset/?search=448))<br>Find All Duplicates ([LC 442](https://leetcode.com/problemset/?search=442))<br>Largest Number ([LC 179](https://leetcode.com/problemset/?search=179)) |
| 🟢 Optional | Radix Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Radix+Sort))<br>Bucket Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Bucket+Sort))<br>Maximum Gap ([LC 164](https://leetcode.com/problemset/?search=164)) |

Some GFG links lead to algorithm tutorials where a dedicated practice problem wasn't available.

## 3. Arrays


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Linear Traversal | — | Linear Search ([GFG](https://www.geeksforgeeks.org/search/?gq=Linear+Search)) [DEFER: ALL] |
| Maximum Tracking | — | Largest Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+Element)) [DEFER: ALL]<br>Second Largest Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Second+Largest+Element)) [DEFER: ALL]<br>Third Maximum Number ([LC 414](https://leetcode.com/problemset/?search=414)) [DEFER: ALL] |
| Consecutive Tracking | — | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problemset/?search=485)) [DEFER: ALL] |
| Array Validation | — | Check if Array Is Sorted and Rotated ([LC 1752](https://leetcode.com/problemset/?search=1752)) [DEFER: ALL] |
| Reverse Traversal | — | Leaders in an Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Leaders+in+an+Array)) [DEFER: ALL]<br>Replace Elements With Greatest Element on Right Side ([LC 1299](https://leetcode.com/problemset/?search=1299)) [DEFER: ALL] |
| Array Rotation | — | Left Rotate by One ([GFG, d=1](https://www.geeksforgeeks.org/search/?gq=Left+Rotate+by+One)) [DEFER: ALL]<br>Left Rotate by K ([GFG](https://www.geeksforgeeks.org/search/?gq=Left+Rotate+by+K)) [DEFER: ALL]<br>Right Rotate by K ([LC 189](https://leetcode.com/problemset/?search=189)) [DEFER: ALL] |
| In-place Modification | — | Remove Element ([LC 27](https://leetcode.com/problemset/?search=27)) [DEFER: ALL]<br>Move Zeroes ([LC 283](https://leetcode.com/problemset/?search=283)) [CORE] |
| Duplicate Removal | — | Remove Duplicates I ([LC 26](https://leetcode.com/problemset/?search=26)) [ADD: Apple, OpenAI]<br>Remove Duplicates II ([LC 80](https://leetcode.com/problemset/?search=80)) [DEFER: ALL] |
| Sorted Array Operations | — | Union of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Union+of+Two+Sorted+Arrays)) [DEFER: ALL]<br>Intersection of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Intersection+of+Two+Sorted+Arrays)) [DEFER: ALL] |
| Missing and Repeating | Find Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Missing+and+Repeating+Number)) [DEFER: ALL] [REPEAT] | Missing Number ([LC 268](https://leetcode.com/problemset/?search=268)) [CORE] [REPEAT]<br>Find the Duplicate Number ([LC 287](https://leetcode.com/problemset/?search=287)) [ADD: Google, Amazon] |
| Majority Voting | Majority Element I ([LC 169](https://leetcode.com/problemset/?search=169)) [ADD: Amazon] | Majority Element II ([LC 229](https://leetcode.com/problemset/?search=229)) [DEFER: ALL] |
| Sign-based Rearrangement | — | Rearrange Array Elements by Sign ([LC 2149](https://leetcode.com/problemset/?search=2149)) [DEFER: ALL] |
| K-Sum | Two Sum ([LC 1](https://leetcode.com/problemset/?search=1)) [CORE]<br>3Sum ([LC 15](https://leetcode.com/problemset/?search=15)) [CORE] | Two Sum II ([LC 167](https://leetcode.com/problemset/?search=167)) [DEFER: ALL]<br>3Sum Closest ([LC 16](https://leetcode.com/problemset/?search=16)) [DEFER: ALL]<br>4Sum ([LC 18](https://leetcode.com/problemset/?search=18)) [DEFER: ALL] |
| Three-way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problemset/?search=75)) [CORE] [REPEAT] | Partition Array According to Given Pivot ([LC 2161](https://leetcode.com/problemset/?search=2161)) [DEFER: ALL] |
| Kadane's Algorithm | Maximum Subarray ([LC 53](https://leetcode.com/problemset/?search=53)) [CORE] | Maximum Product Subarray ([LC 152](https://leetcode.com/problemset/?search=152)) [ADD: Google]<br>Maximum Sum Circular Subarray ([LC 918](https://leetcode.com/problemset/?search=918)) [ADD: Google] |
| Minimum Tracking | Best Time to Buy and Sell Stock ([LC 121](https://leetcode.com/problemset/?search=121)) [CORE] | Maximum Difference Between Increasing Elements ([LC 2016](https://leetcode.com/problemset/?search=2016)) [DEFER: ALL] |
| Lexicographical Arrangement | Next Permutation ([LC 31](https://leetcode.com/problemset/?search=31)) [CORE] | Previous Permutation With One Swap ([LC 1053](https://leetcode.com/problemset/?search=1053)) [DEFER: ALL] |
| Prefix and Suffix | Product of Array Except Self ([LC 238](https://leetcode.com/problemset/?search=238)) [CORE] | Find Pivot Index ([LC 724](https://leetcode.com/problemset/?search=724)) [DEFER: ALL] |
| Opposite Two Pointers | Container With Most Water ([LC 11](https://leetcode.com/problemset/?search=11)) [CORE]<br>Trapping Rain Water ([LC 42](https://leetcode.com/problemset/?search=42)) [CORE] | — |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Rotate Array ([LC 189](https://leetcode.com/problemset/?search=189))<br>Move Zeroes ([LC 283](https://leetcode.com/problemset/?search=283))<br>Remove Duplicates I ([LC 26](https://leetcode.com/problemset/?search=26))<br>Remove Duplicates II ([LC 80](https://leetcode.com/problemset/?search=80))<br>Find Duplicate Number ([LC 287](https://leetcode.com/problemset/?search=287))<br>Majority Element II ([LC 229](https://leetcode.com/problemset/?search=229))<br>Two Sum II ([LC 167](https://leetcode.com/problemset/?search=167))<br>3Sum Closest ([LC 16](https://leetcode.com/problemset/?search=16))<br>4Sum ([LC 18](https://leetcode.com/problemset/?search=18))<br>Maximum Product Subarray ([LC 152](https://leetcode.com/problemset/?search=152))<br>Maximum Sum Circular Subarray ([LC 918](https://leetcode.com/problemset/?search=918)) |
| 🟡 Recommended | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problemset/?search=485))<br>Leaders in Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Leaders+in+Array))<br>Rearrange by Sign ([LC 2149](https://leetcode.com/problemset/?search=2149))<br>Find Pivot Index ([LC 724](https://leetcode.com/problemset/?search=724))<br>Check Sorted and Rotated ([LC 1752](https://leetcode.com/problemset/?search=1752))<br>Union ([GFG](https://www.geeksforgeeks.org/search/?gq=Union))<br>Intersection ([GFG](https://www.geeksforgeeks.org/search/?gq=Intersection)) |
| 🟢 Optional | Remaining foundational and repetitive variations, if you can already derive their solutions independently. |

Note: Problems already completed under Mathematics and Sorting can be skipped. We'll cover hashing, sliding window and prefix sum variations separately.

## 4. Two Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Opposite Direction — Reversal | Reverse String ([LC 344](https://leetcode.com/problemset/?search=344)) [DEFER: ALL] [REPEAT]<br>Rotate Array ([LC 189](https://leetcode.com/problemset/?search=189)) [DEFER: ALL] [REPEAT] | Reverse Vowels of a String ([LC 345](https://leetcode.com/problemset/?search=345)) [DEFER: ALL]<br>Reverse Only Letters ([LC 917](https://leetcode.com/problemset/?search=917)) [DEFER: ALL] |
| Opposite Direction — Palindrome | Valid Palindrome ([LC 125](https://leetcode.com/problemset/?search=125)) [CORE] [REPEAT]<br>Valid Palindrome II ([LC 680](https://leetcode.com/problemset/?search=680)) [ADD: Google, Apple] [REPEAT] | — |
| Opposite Direction — Target Sum | Two Sum II ([LC 167](https://leetcode.com/problemset/?search=167)) [DEFER: ALL] [REPEAT] | Sum of Square Numbers ([LC 633](https://leetcode.com/problemset/?search=633)) [DEFER: ALL] |
| Fixed Element + Two Pointers | 3Sum ([LC 15](https://leetcode.com/problemset/?search=15)) [CORE] [REPEAT]<br>3Sum Closest ([LC 16](https://leetcode.com/problemset/?search=16)) [DEFER: ALL] [REPEAT]<br>4Sum ([LC 18](https://leetcode.com/problemset/?search=18)) [DEFER: ALL] [REPEAT] | 3Sum Smaller ([LC 259](https://leetcode.com/problemset/?search=259)) 🔒 [DEFER: ALL]<br>Valid Triangle Number ([LC 611](https://leetcode.com/problemset/?search=611)) [DEFER: ALL] |
| Greedy Elimination | Container With Most Water ([LC 11](https://leetcode.com/problemset/?search=11)) [CORE] [REPEAT] | Boats to Save People ([LC 881](https://leetcode.com/problemset/?search=881)) [ADD: Google, Amazon] |
| Boundary Tracking | Trapping Rain Water ([LC 42](https://leetcode.com/problemset/?search=42)) [CORE] [REPEAT] | — |
| Same Direction — Read and Write | Remove Element ([LC 27](https://leetcode.com/problemset/?search=27)) [DEFER: ALL] [REPEAT]<br>Move Zeroes ([LC 283](https://leetcode.com/problemset/?search=283)) [CORE] [REPEAT]<br>String Compression ([LC 443](https://leetcode.com/problemset/?search=443)) [ADD: Amazon, Apple, OpenAI] [REPEAT] | Duplicate Zeros ([LC 1089](https://leetcode.com/problemset/?search=1089)) [DEFER: ALL] |
| Same Direction — Duplicate Removal | Remove Duplicates I ([LC 26](https://leetcode.com/problemset/?search=26)) [ADD: Apple, OpenAI] [REPEAT]<br>Remove Duplicates II ([LC 80](https://leetcode.com/problemset/?search=80)) [DEFER: ALL] [REPEAT] | — |
| Two Sorted Arrays | Merge Sorted Array ([LC 88](https://leetcode.com/problemset/?search=88)) [CORE] [REPEAT]<br>Union ([GFG](https://www.geeksforgeeks.org/search/?gq=Union)) [DEFER: ALL] [REPEAT]<br>Intersection ([LC 350](https://leetcode.com/problemset/?search=350)) [DEFER: ALL] [REPEAT] | Minimum Common Value ([LC 2540](https://leetcode.com/problemset/?search=2540)) [DEFER: ALL]<br>Interval List Intersections ([LC 986](https://leetcode.com/problemset/?search=986)) [ADD: Amazon] |
| Two Pointers + Sorting | — | Squares of a Sorted Array ([LC 977](https://leetcode.com/problemset/?search=977)) [ADD: Amazon, Apple]<br>Assign Cookies ([LC 455](https://leetcode.com/problemset/?search=455)) [DEFER: ALL] |
| Two Pointers — Subsequence | Is Subsequence ([LC 392](https://leetcode.com/problemset/?search=392)) [DEFER: ALL] [REPEAT] | Append Characters to String to Make Subsequence ([LC 2486](https://leetcode.com/problemset/?search=2486)) [DEFER: ALL] |
| Partitioning | Sort Colors ([LC 75](https://leetcode.com/problemset/?search=75)) [CORE] [REPEAT]<br>Rearrange Array Elements by Sign ([LC 2149](https://leetcode.com/problemset/?search=2149)) [DEFER: ALL] [REPEAT] | Sort Array by Parity ([LC 905](https://leetcode.com/problemset/?search=905)) [DEFER: ALL]<br>Sort Array by Parity II ([LC 922](https://leetcode.com/problemset/?search=922)) [DEFER: ALL] |
| Backward Traversal | — | Backspace String Compare ([LC 844](https://leetcode.com/problemset/?search=844)) [ADD: Apple, OpenAI] |
| Fast and Slow Pointers — Floyd's Algorithm | Find Duplicate Number ([LC 287](https://leetcode.com/problemset/?search=287)) [ADD: Google, Amazon] [REPEAT]<br>Happy Number ([LC 202](https://leetcode.com/problemset/?search=202)) [DEFER: ALL] [REPEAT]<br>Linked List Cycle ([LC 141](https://leetcode.com/problemset/?search=141)) [CORE]<br>Linked List Cycle II ([LC 142](https://leetcode.com/problemset/?search=142)) [ADD: Google, Amazon] | Middle of Linked List ([LC 876](https://leetcode.com/problemset/?search=876)) [ADD: Apple]<br>Palindrome Linked List ([LC 234](https://leetcode.com/problemset/?search=234)) [ADD: Google, Amazon, Apple] |
| Fixed Gap Pointers | Remove Nth Node From End ([LC 19](https://leetcode.com/problemset/?search=19)) [CORE] | Swapping Nodes in a Linked List ([LC 1721](https://leetcode.com/problemset/?search=1721)) [DEFER: ALL] |
| Pointer Synchronization | Intersection of Two Linked Lists ([LC 160](https://leetcode.com/problemset/?search=160)) [ADD: Amazon, Apple, OpenAI] | — |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Squares of a Sorted Array ([LC 977](https://leetcode.com/problemset/?search=977))<br>Valid Triangle Number ([LC 611](https://leetcode.com/problemset/?search=611))<br>Boats to Save People ([LC 881](https://leetcode.com/problemset/?search=881))<br>Interval List Intersections ([LC 986](https://leetcode.com/problemset/?search=986))<br>Backspace String Compare ([LC 844](https://leetcode.com/problemset/?search=844))<br>Middle of Linked List ([LC 876](https://leetcode.com/problemset/?search=876))<br>Palindrome Linked List ([LC 234](https://leetcode.com/problemset/?search=234)) |
| 🟡 Recommended | Reverse Vowels ([LC 345](https://leetcode.com/problemset/?search=345))<br>Sum of Square Numbers ([LC 633](https://leetcode.com/problemset/?search=633))<br>Duplicate Zeros ([LC 1089](https://leetcode.com/problemset/?search=1089))<br>Assign Cookies ([LC 455](https://leetcode.com/problemset/?search=455))<br>Sort Array by Parity II ([LC 922](https://leetcode.com/problemset/?search=922))<br>Append Characters to Make Subsequence ([LC 2486](https://leetcode.com/problemset/?search=2486)) |

Existing problems include those covered in our previous topic lists. You can skip repeating them if you've already mastered the two-pointer approach.

## 5. Bit Manipulation

### A. Bitwise Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Representation | One's and Two's Complement ([GFG](https://www.geeksforgeeks.org/search/?gq=One%27s+and+Two%27s+Complement)) [DEFER: ALL] | Convert a Number to Hexadecimal ([LC 405](https://leetcode.com/problemset/?search=405)) [DEFER: ALL] |
| Check, Set and Clear Bits | — | Bit Manipulation ([GFG](https://www.geeksforgeeks.org/search/?gq=Bit+Manipulation)) [DEFER: ALL] |
| Check Kth Bit | — | Check Whether Kth Bit Is Set ([GFG](https://www.geeksforgeeks.org/search/?gq=Check+Whether+Kth+Bit+Is+Set)) [DEFER: ALL] |
| XOR Swapping | Swap Two Numbers Without Third Variable ([GFG](https://www.geeksforgeeks.org/search/?gq=Swap+Two+Numbers+Without+Third+Variable)) [DEFER: ALL] | — |
| Bit Reversal | Reverse Bits ([LC 190](https://leetcode.com/problemset/?search=190)) [ADD: Apple] | Binary Number With Alternating Bits ([LC 693](https://leetcode.com/problemset/?search=693)) [DEFER: ALL] |
| Bit Complement | One's Complement ([GFG](https://www.geeksforgeeks.org/search/?gq=One%27s+Complement)) [DEFER: ALL] | Number Complement ([LC 476](https://leetcode.com/problemset/?search=476)) [DEFER: ALL]<br>Complement of Base 10 Integer ([LC 1009](https://leetcode.com/problemset/?search=1009)) [DEFER: ALL] |

### B. Set Bit Counting — Brian Kernighan's Algorithm


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Set Bits | Number of 1 Bits ([LC 191](https://leetcode.com/problemset/?search=191)) [CORE] | — |
| Check Single Set Bit | Power of Two ([LC 231](https://leetcode.com/problemset/?search=231)) [CORE] | Power of Four ([LC 342](https://leetcode.com/problemset/?search=342)) [DEFER: ALL] |
| Count Set Bits From 0 to N | Counting Bits ([LC 338](https://leetcode.com/problemset/?search=338)) [CORE] | Count Total Set Bits ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Total+Set+Bits)) [DEFER: ALL] |
| XOR + Set Bit Count | Minimum Bit Flips to Convert Number ([LC 2220](https://leetcode.com/problemset/?search=2220)) [DEFER: ALL] | Hamming Distance ([LC 461](https://leetcode.com/problemset/?search=461)) — equivalent [ADD: Apple] |
| Pairwise Bit Contribution | — | Total Hamming Distance ([LC 477](https://leetcode.com/problemset/?search=477)) [DEFER: ALL] |
| Sorting by Set Bits | — | Sort Integers by Number of 1 Bits ([LC 1356](https://leetcode.com/problemset/?search=1356)) [DEFER: ALL] |
| Prime Set Bit Count | — | Prime Number of Set Bits ([LC 762](https://leetcode.com/problemset/?search=762)) [DEFER: ALL] |

### C. XOR Cancellation and Partitioning


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| XOR Cancellation | Single Number I ([LC 136](https://leetcode.com/problemset/?search=136)) [CORE] [REPEAT] | — |
| XOR With Expected Sequence | Missing Number ([LC 268](https://leetcode.com/problemset/?search=268)) — Topic 1 [CORE] [REPEAT] | Find the Difference ([LC 389](https://leetcode.com/problemset/?search=389)) — Topic 8 [DEFER: ALL] [REPEAT] |
| Bit Counting Modulo Three | Single Number II ([LC 137](https://leetcode.com/problemset/?search=137)) [ADD: Google, OpenAI] | — |
| Rightmost Set Bit + Two Buckets | Single Number III ([LC 260](https://leetcode.com/problemset/?search=260)) [ADD: Google]<br>Missing and Repeating Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Missing+and+Repeating+Number)) [DEFER: ALL] [REPEAT] | — |
| XOR Decoding | — | Decode XORed Array ([LC 1720](https://leetcode.com/problemset/?search=1720)) [DEFER: ALL]<br>Decode XORed Permutation ([LC 1734](https://leetcode.com/problemset/?search=1734)) [DEFER: ALL] |
| XOR of All Pairings | — | Bitwise XOR of All Pairings ([LC 2425](https://leetcode.com/problemset/?search=2425)) [DEFER: ALL] |
| Circular XOR | — | Neighboring Bitwise XOR ([LC 2683](https://leetcode.com/problemset/?search=2683)) [DEFER: ALL] |

### D. Range-Based Bit Manipulation


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| XOR Pattern — N Modulo 4 | XOR of Numbers in a Given Range ([GFG](https://www.geeksforgeeks.org/search/?gq=XOR+of+Numbers+in+a+Given+Range)) [DEFER: ALL] [REPEAT] | XOR Operation in an Array ([LC 1486](https://leetcode.com/problemset/?search=1486)) [DEFER: ALL] |
| Common Binary Prefix | Bitwise AND of Numbers Range ([LC 201](https://leetcode.com/problemset/?search=201)) [ADD: Google] | — |
| Prefix XOR Queries | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problemset/?search=1310)) — Topic 7 [ADD: Google] [REPEAT] | — |
| Prefix XOR Reconstruction | Find Original Array of Prefix XOR ([LC 2433](https://leetcode.com/problemset/?search=2433)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| Prefix XOR + HashMap | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Subarrays+With+XOR+K)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| Equal Prefix XOR | Count Triplets of Equal XOR ([LC 1442](https://leetcode.com/problemset/?search=1442)) — Topic 7 [DEFER: ALL] [REPEAT] | — |

### E. Bitwise Arithmetic


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| XOR + Carry | Sum of Two Integers ([LC 371](https://leetcode.com/problemset/?search=371)) [ADD: Google, Apple] | — |
| Bit Shifting + Subtraction | Divide Two Integers ([LC 29](https://leetcode.com/problemset/?search=29)) [DEFER: ALL] [REPEAT] | — |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problemset/?search=50)) [CORE] [REPEAT] | — |
| Binary Addition | Add Binary ([LC 67](https://leetcode.com/problemset/?search=67)) — Topic 8 [ADD: Amazon, Apple, OpenAI] [REPEAT] | — |
| Greedy Bit Reduction | — | Number of Steps to Reduce a Number to Zero ([LC 1342](https://leetcode.com/problemset/?search=1342)) [DEFER: ALL]<br>Integer Replacement ([LC 397](https://leetcode.com/problemset/?search=397)) [DEFER: ALL] |
| Bitwise OR Transformation | — | Minimum Flips to Make A OR B Equal to C ([LC 1318](https://leetcode.com/problemset/?search=1318)) [DEFER: ALL] |

### F. Bitmasking and Subset Enumeration


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Bitmask Enumeration | Power Set / Subsets ([LC 78](https://leetcode.com/problemset/?search=78)) [CORE] | — |
| Subset XOR | — | Sum of All Subset XOR Totals ([LC 1863](https://leetcode.com/problemset/?search=1863)) [DEFER: ALL] |
| Subset OR | — | Count Maximum Bitwise OR Subsets ([LC 2044](https://leetcode.com/problemset/?search=2044)) [DEFER: ALL] |
| Character Bitmask | — | Maximum Product of Word Lengths ([LC 318](https://leetcode.com/problemset/?search=318)) [DEFER: ALL] |
| Unique Character Bitmask | — | Maximum Length of Concatenated String With Unique Characters ([LC 1239](https://leetcode.com/problemset/?search=1239)) [DEFER: ALL] |
| Bitmask + Parity | — | Find the Longest Substring Containing Vowels in Even Counts ([LC 1371](https://leetcode.com/problemset/?search=1371)) [DEFER: ALL] |
| Bitmask + HashMap | — | Number of Wonderful Substrings ([LC 1915](https://leetcode.com/problemset/?search=1915)) [DEFER: ALL] |
| Gray Code | — | Gray Code ([LC 89](https://leetcode.com/problemset/?search=89)) [DEFER: ALL] |

### G. Greedy Bit Manipulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimize XOR | — | Minimize XOR ([LC 2429](https://leetcode.com/problemset/?search=2429)) [DEFER: ALL] |
| Maximize OR | — | Maximum OR ([LC 2680](https://leetcode.com/problemset/?search=2680)) [DEFER: ALL] |
| Bitwise AND + Frequency | — | Largest Combination With Bitwise AND Greater Than Zero ([LC 2275](https://leetcode.com/problemset/?search=2275)) [DEFER: ALL] |
| Bitwise AND + Sliding Window | — | Longest Nice Subarray ([LC 2401](https://leetcode.com/problemset/?search=2401)) [DEFER: ALL] |
| Bitwise OR + Sliding Window | — | Shortest Subarray With OR at Least K II ([LC 3097](https://leetcode.com/problemset/?search=3097)) [DEFER: ALL] |
| Bitwise OR + Distinct States | — | Bitwise ORs of Subarrays ([LC 898](https://leetcode.com/problemset/?search=898)) [DEFER: ALL] |

### H. Advanced Bitmask DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Bitmask + Memoization | — | Can I Win ([LC 464](https://leetcode.com/problemset/?search=464)) [DEFER: ALL] |
| Assignment DP | — | Beautiful Arrangement ([LC 526](https://leetcode.com/problemset/?search=526)) [DEFER: ALL] |
| Subset Partitioning | — | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problemset/?search=698)) [ADD: Google]<br>Matchsticks to Square ([LC 473](https://leetcode.com/problemset/?search=473)) [DEFER: ALL] |
| Bitmask + BFS | — | Shortest Path Visiting All Nodes ([LC 847](https://leetcode.com/problemset/?search=847)) [ADD: Google] |
| Minimum Team Selection | — | Smallest Sufficient Team ([LC 1125](https://leetcode.com/problemset/?search=1125)) [DEFER: ALL] |
| Bitmask + Assignment Cost | — | Minimum XOR Sum of Two Arrays ([LC 1879](https://leetcode.com/problemset/?search=1879)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Check, Set and Clear Bits ([GFG](https://www.geeksforgeeks.org/search/?gq=Check%2C+Set+and+Clear+Bits))<br>Power of Four ([LC 342](https://leetcode.com/problemset/?search=342))<br>Count Total Set Bits ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Total+Set+Bits))<br>Total Hamming Distance ([LC 477](https://leetcode.com/problemset/?search=477))<br>Minimum Flips to Make A OR B Equal to C ([LC 1318](https://leetcode.com/problemset/?search=1318))<br>Sum of All Subset XOR Totals ([LC 1863](https://leetcode.com/problemset/?search=1863))<br>Maximum Product of Word Lengths ([LC 318](https://leetcode.com/problemset/?search=318))<br>Longest Nice Subarray ([LC 2401](https://leetcode.com/problemset/?search=2401)) |
| 🟡 Recommended | Decode XORed Array ([LC 1720](https://leetcode.com/problemset/?search=1720))<br>Number Complement ([LC 476](https://leetcode.com/problemset/?search=476))<br>Integer Replacement ([LC 397](https://leetcode.com/problemset/?search=397))<br>Gray Code ([LC 89](https://leetcode.com/problemset/?search=89))<br>Minimize XOR ([LC 2429](https://leetcode.com/problemset/?search=2429))<br>Longest Substring With Even Vowels ([LC 1371](https://leetcode.com/problemset/?search=1371)) |
| 🟢 Advanced | Number of Wonderful Substrings ([LC 1915](https://leetcode.com/problemset/?search=1915))<br>Bitwise ORs of Subarrays ([LC 898](https://leetcode.com/problemset/?search=898))<br>Shortest Subarray With OR at Least K II ([LC 3097](https://leetcode.com/problemset/?search=3097)) |
| 🔵 Cover under DP | All six Bitmask DP patterns from Section H. |

Your existing 15 bit manipulation problems already cover most fundamental techniques. Binary Trie problems have also been covered under Topic 22.

## 6. Hashing — HashMap and HashSet


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Hashing | — | Contains Duplicate ([LC 217](https://leetcode.com/problemset/?search=217)) [CORE]<br>Contains Duplicate II ([LC 219](https://leetcode.com/problemset/?search=219)) [DEFER: ALL] |
| Frequency Counting | First Non-Repeating Character ([LC 387](https://leetcode.com/problemset/?search=387)) [ADD: OpenAI] | Valid Anagram ([LC 242](https://leetcode.com/problemset/?search=242)) [CORE]<br>Ransom Note ([LC 383](https://leetcode.com/problemset/?search=383)) [DEFER: ALL]<br>Unique Number of Occurrences ([LC 1207](https://leetcode.com/problemset/?search=1207)) [DEFER: ALL] |
| Frequency Sorting | Top K Frequent Elements ([LC 347](https://leetcode.com/problemset/?search=347)) [CORE] [REPEAT]<br>Sort Characters by Frequency ([LC 451](https://leetcode.com/problemset/?search=451)) [DEFER: ALL] [REPEAT] | Top K Frequent Words ([LC 692](https://leetcode.com/problemset/?search=692)) [ADD: Amazon] |
| Complement Lookup | Two Sum ([LC 1](https://leetcode.com/problemset/?search=1)) [CORE] [REPEAT] | 4Sum II ([LC 454](https://leetcode.com/problemset/?search=454)) [ADD: Google, Amazon]<br>Count Good Meals ([LC 1711](https://leetcode.com/problemset/?search=1711)) [DEFER: ALL] |
| HashSet Lookup | — | Longest Consecutive Sequence ([LC 128](https://leetcode.com/problemset/?search=128)) [CORE] |
| Set Operations | — | Intersection of Two Arrays ([LC 349](https://leetcode.com/problemset/?search=349)) [DEFER: ALL]<br>Intersection of Two Arrays II ([LC 350](https://leetcode.com/problemset/?search=350)) [DEFER: ALL]<br>Find the Difference of Two Arrays ([LC 2215](https://leetcode.com/problemset/?search=2215)) [DEFER: ALL] |
| Bidirectional Mapping | — | Isomorphic Strings ([LC 205](https://leetcode.com/problemset/?search=205)) [DEFER: ALL]<br>Word Pattern ([LC 290](https://leetcode.com/problemset/?search=290)) [DEFER: ALL] |
| Grouping by Common Key | — | Group Anagrams ([LC 49](https://leetcode.com/problemset/?search=49)) [CORE]<br>Group Shifted Strings ([LC 249](https://leetcode.com/problemset/?search=249)) [DEFER: ALL]<br>Analyze User Website Visit Pattern ([LC 1152](https://leetcode.com/problemset/?search=1152)) 🔒 [NEW] [ADD: Amazon, OpenAI] |
| Index Mapping | — | Two Sum ([LC 1](https://leetcode.com/problemset/?search=1)) — already covered above [CORE] [REPEAT]<br>Minimum Index Sum of Two Lists ([LC 599](https://leetcode.com/problemset/?search=599)) [DEFER: ALL] |
| Prefix Sum + HashMap | Path Sum III ([LC 437](https://leetcode.com/problemset/?search=437)) [ADD: Google] | Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/search/?gq=Longest+Subarray+With+Sum+K)) [STUDY: ALL]<br>Subarray Sum Equals K ([LC 560](https://leetcode.com/problemset/?search=560)) [CORE]<br>Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+Subarray+With+Zero+Sum)) [DEFER: ALL] |
| Prefix XOR + HashMap | — | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Subarrays+With+XOR+K)) [DEFER: ALL] |
| Prefix Sum + Modulo | — | Continuous Subarray Sum ([LC 523](https://leetcode.com/problemset/?search=523)) [ADD: Google]<br>Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problemset/?search=974)) [ADD: Google] |
| Balanced Frequency | — | Contiguous Array ([LC 525](https://leetcode.com/problemset/?search=525)) [CORE] |
| Composite Key Hashing | Max Points on a Line ([LC 149](https://leetcode.com/problemset/?search=149)) [ADD: Google] [REPEAT] | Valid Sudoku ([LC 36](https://leetcode.com/problemset/?search=36)) [DEFER: ALL]<br>Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problemset/?search=2352)) [DEFER: ALL] |
| Hashing + Cycle Detection | Happy Number ([LC 202](https://leetcode.com/problemset/?search=202)) [DEFER: ALL] [REPEAT] | — |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Contains Duplicate ([LC 217](https://leetcode.com/problemset/?search=217))<br>Contains Duplicate II ([LC 219](https://leetcode.com/problemset/?search=219))<br>Valid Anagram ([LC 242](https://leetcode.com/problemset/?search=242))<br>Group Anagrams ([LC 49](https://leetcode.com/problemset/?search=49))<br>Longest Consecutive Sequence ([LC 128](https://leetcode.com/problemset/?search=128))<br>Isomorphic Strings ([LC 205](https://leetcode.com/problemset/?search=205))<br>4Sum II ([LC 454](https://leetcode.com/problemset/?search=454))<br>Valid Sudoku ([LC 36](https://leetcode.com/problemset/?search=36)) |
| 🟡 Recommended | Ransom Note ([LC 383](https://leetcode.com/problemset/?search=383))<br>Word Pattern ([LC 290](https://leetcode.com/problemset/?search=290))<br>Top K Frequent Words ([LC 692](https://leetcode.com/problemset/?search=692))<br>Intersection of Two Arrays II ([LC 350](https://leetcode.com/problemset/?search=350))<br>Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problemset/?search=2352)) |
| 🔵 Cover under Topic 7 | All Prefix Sum, Prefix XOR, Modulo and Balanced Frequency problems listed above. |

## 7. Prefix and Suffix Sum

### A. Basic Prefix and Suffix


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Cumulative Sum | — | Running Sum of 1D Array ([LC 1480](https://leetcode.com/problemset/?search=1480)) [DEFER: ALL]<br>Find the Highest Altitude ([LC 1732](https://leetcode.com/problemset/?search=1732)) [DEFER: ALL] |
| Range Sum Queries | — | Range Sum Query – Immutable ([LC 303](https://leetcode.com/problemset/?search=303)) [CORE] |
| Left and Right Sum | Find Pivot Index ([LC 724](https://leetcode.com/problemset/?search=724)) [DEFER: ALL] [REPEAT] | Left and Right Sum Differences ([LC 2574](https://leetcode.com/problemset/?search=2574)) [DEFER: ALL]<br>Find the Middle Index in Array ([LC 1991](https://leetcode.com/problemset/?search=1991)) [DEFER: ALL] |
| Prefix and Suffix Product | Product of Array Except Self ([LC 238](https://leetcode.com/problemset/?search=238)) [CORE] [REPEAT] | — |
| Prefix and Suffix Maximum | Trapping Rain Water ([LC 42](https://leetcode.com/problemset/?search=42)) [CORE] [REPEAT] | Partition Array Into Disjoint Intervals ([LC 915](https://leetcode.com/problemset/?search=915)) [DEFER: ALL] |
| Prefix Sum + Minimum | Maximum Subarray ([LC 53](https://leetcode.com/problemset/?search=53)) [CORE] [REPEAT] | Maximum Absolute Sum of Any Subarray ([LC 1749](https://leetcode.com/problemset/?search=1749)) [DEFER: ALL] |

### B. Prefix Sum + HashMap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Longest Subarray — Store First Index | — | Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+Subarray+With+Zero+Sum)) [DEFER: ALL] [REPEAT]<br>Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/search/?gq=Longest+Subarray+With+Sum+K)) [STUDY: ALL] [REPEAT] |
| Count Subarrays — Store Frequency | — | Subarray Sum Equals K ([LC 560](https://leetcode.com/problemset/?search=560)) [CORE] [REPEAT]<br>Zero Sum Subarrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Zero+Sum+Subarrays)) [DEFER: ALL] |
| Balanced Elements | — | Contiguous Array ([LC 525](https://leetcode.com/problemset/?search=525)) [CORE] [REPEAT] |
| Binary Transformation | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problemset/?search=930)) [ADD: Google] [REPEAT]<br>Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problemset/?search=1248)) [DEFER: ALL] [REPEAT] | — |
| Prefix Sum + Backtracking | Path Sum III ([LC 437](https://leetcode.com/problemset/?search=437)) [ADD: Google] [REPEAT] | — |
| Prefix Sum + Complement | Maximum Points From Cards ([LC 1423](https://leetcode.com/problemset/?search=1423)) [ADD: Amazon] [REPEAT] | Minimum Operations to Reduce X to Zero ([LC 1658](https://leetcode.com/problemset/?search=1658)) [DEFER: ALL] |

### C. Prefix Sum + Modulo


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Check Divisibility — Store First Index | — | Continuous Subarray Sum ([LC 523](https://leetcode.com/problemset/?search=523)) [ADD: Google] [REPEAT] |
| Count Divisible Subarrays — Store Frequency | — | Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problemset/?search=974)) [ADD: Google] [REPEAT] |
| Minimum Removal — Store Latest Index | — | Make Sum Divisible by P ([LC 1590](https://leetcode.com/problemset/?search=1590)) [ADD: Google] |
| Odd and Even Prefix Sum | — | Number of Subarrays With Odd Sum ([LC 1524](https://leetcode.com/problemset/?search=1524)) [DEFER: ALL] |

### D. Prefix XOR


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Prefix XOR | XOR of Numbers in a Given Range ([GFG](https://www.geeksforgeeks.org/search/?gq=XOR+of+Numbers+in+a+Given+Range)) [DEFER: ALL] | Find the Original Array of Prefix XOR ([LC 2433](https://leetcode.com/problemset/?search=2433)) [DEFER: ALL] |
| Range XOR Queries | — | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problemset/?search=1310)) [ADD: Google] |
| Prefix XOR + HashMap | — | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Subarrays+With+XOR+K)) [DEFER: ALL] [REPEAT] |
| Equal Prefix XOR | — | Count Triplets That Can Form Two Arrays of Equal XOR ([LC 1442](https://leetcode.com/problemset/?search=1442)) [DEFER: ALL] |

### E. Difference Array


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Range Addition | — | Range Addition ([LC 370](https://leetcode.com/problemset/?search=370)) 🔒 [DEFER: ALL] |
| Multiple Range Updates | — | Corporate Flight Bookings ([LC 1109](https://leetcode.com/problemset/?search=1109)) [DEFER: ALL] |
| Capacity Tracking | — | Car Pooling ([LC 1094](https://leetcode.com/problemset/?search=1094)) [ADD: Google, Amazon] |
| Range Updates on Strings | — | Shifting Letters II ([LC 2381](https://leetcode.com/problemset/?search=2381)) [DEFER: ALL] |
| Overlapping Ranges | — | Maximum Population Year ([LC 1854](https://leetcode.com/problemset/?search=1854)) [DEFER: ALL] |

### F. Advanced Prefix Sum


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| 2D Prefix Sum | — | Range Sum Query 2D – Immutable ([LC 304](https://leetcode.com/problemset/?search=304)) [ADD: Google, OpenAI] |
| 2D Range Queries | — | Matrix Block Sum ([LC 1314](https://leetcode.com/problemset/?search=1314)) [DEFER: ALL] |
| 2D Prefix Sum + HashMap | — | Number of Submatrices That Sum to Target ([LC 1074](https://leetcode.com/problemset/?search=1074)) [ADD: Google] |
| Prefix Sum + Binary Search | — | Random Pick With Weight ([LC 528](https://leetcode.com/problemset/?search=528)) [DEFER: ALL] |
| Prefix Sum + Monotonic Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problemset/?search=862)) — Topic 9 [ADD: Google] [REPEAT] | — |

Recommended priority — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Running Sum ([LC 1480](https://leetcode.com/problemset/?search=1480)) | Basic prefix sum |
| 2 | Range Sum Query ([LC 303](https://leetcode.com/problemset/?search=303)) | Range subtraction |
| 3 | Find Pivot Index ([LC 724](https://leetcode.com/problemset/?search=724)) | Left and right sum |
| 4 | Product of Array Except Self ([LC 238](https://leetcode.com/problemset/?search=238)) | Prefix and suffix |
| 5 | Largest Subarray With Zero Sum ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+Subarray+With+Zero+Sum)) | First index |
| 6 | Longest Subarray With Sum K ([GFG](https://www.geeksforgeeks.org/search/?gq=Longest+Subarray+With+Sum+K)) | First index |
| 7 | Subarray Sum Equals K ([LC 560](https://leetcode.com/problemset/?search=560)) | Frequency |
| 8 | Contiguous Array ([LC 525](https://leetcode.com/problemset/?search=525)) | Convert 0 to −1 |
| 9 | Continuous Subarray Sum ([LC 523](https://leetcode.com/problemset/?search=523)) | Modulo + first index |
| 10 | Subarray Sums Divisible by K ([LC 974](https://leetcode.com/problemset/?search=974)) | Modulo + frequency |
| 11 | XOR Queries of a Subarray ([LC 1310](https://leetcode.com/problemset/?search=1310)) | Prefix XOR |
| 12 | Count Subarrays With XOR K ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Subarrays+With+XOR+K)) | XOR + frequency |
| 13 | Corporate Flight Bookings ([LC 1109](https://leetcode.com/problemset/?search=1109)) | Difference array |
| 14 | Car Pooling ([LC 1094](https://leetcode.com/problemset/?search=1094)) | Difference array |
| 15 | Range Sum Query 2D ([LC 304](https://leetcode.com/problemset/?search=304)) | 2D prefix sum |

## 8. Strings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| String Reversal | — | Reverse String ([LC 344](https://leetcode.com/problemset/?search=344)) [DEFER: ALL]<br>Reverse String II ([LC 541](https://leetcode.com/problemset/?search=541)) [DEFER: ALL] |
| Word Reversal | — | Reverse Words in a String ([LC 151](https://leetcode.com/problemset/?search=151)) [ADD: Amazon, Apple, OpenAI]<br>Reverse Words in a String III ([LC 557](https://leetcode.com/problemset/?search=557)) [DEFER: ALL] |
| Palindrome Checking | — | Valid Palindrome ([LC 125](https://leetcode.com/problemset/?search=125)) [CORE]<br>Valid Palindrome II ([LC 680](https://leetcode.com/problemset/?search=680)) [ADD: Google, Apple] |
| Expand Around Center | — | Longest Palindromic Substring ([LC 5](https://leetcode.com/problemset/?search=5)) [CORE]<br>Palindromic Substrings ([LC 647](https://leetcode.com/problemset/?search=647)) [ADD: Google] |
| Prefix Matching | — | Longest Common Prefix ([LC 14](https://leetcode.com/problemset/?search=14)) [CORE] |
| Reverse Traversal | — | Largest Odd Number in String ([LC 1903](https://leetcode.com/problemset/?search=1903)) [DEFER: ALL]<br>Length of Last Word ([LC 58](https://leetcode.com/problemset/?search=58)) [DEFER: ALL] |
| Frequency Counting | First Unique Character ([LC 387](https://leetcode.com/problemset/?search=387)) [ADD: OpenAI] [REPEAT]<br>Valid Anagram ([LC 242](https://leetcode.com/problemset/?search=242)) [CORE] [REPEAT] | Find the Difference ([LC 389](https://leetcode.com/problemset/?search=389)) [DEFER: ALL] |
| Frequency Sorting | Sort Characters by Frequency ([LC 451](https://leetcode.com/problemset/?search=451)) [DEFER: ALL] [REPEAT] | Custom Sort String ([LC 791](https://leetcode.com/problemset/?search=791)) [ADD: Amazon] |
| Character Mapping | Isomorphic Strings ([LC 205](https://leetcode.com/problemset/?search=205)) [DEFER: ALL] [REPEAT]<br>Word Pattern ([LC 290](https://leetcode.com/problemset/?search=290)) [DEFER: ALL] [REPEAT] | — |
| Anagram Grouping | Group Anagrams ([LC 49](https://leetcode.com/problemset/?search=49)) [CORE] [REPEAT] | — |
| String Rotation | — | Rotate String ([LC 796](https://leetcode.com/problemset/?search=796)) [DEFER: ALL]<br>Repeated Substring Pattern ([LC 459](https://leetcode.com/problemset/?search=459)) [DEFER: ALL] |
| Run-Length Encoding | Count and Say ([LC 38](https://leetcode.com/problemset/?search=38)) [DEFER: ALL]<br>String Compression ([LC 443](https://leetcode.com/problemset/?search=443)) [ADD: Amazon, Apple, OpenAI] | String Compression III ([LC 3163](https://leetcode.com/problemset/?search=3163)) [DEFER: ALL] |
| String Parsing | — | String to Integer (atoi) ([LC 8](https://leetcode.com/problemset/?search=8)) [ADD: OpenAI]<br>Compare Version Numbers ([LC 165](https://leetcode.com/problemset/?search=165)) [ADD: Google, Amazon, Apple, OpenAI] |
| Roman Numerals | — | Roman to Integer ([LC 13](https://leetcode.com/problemset/?search=13)) [ADD: Apple]<br>Integer to Roman ([LC 12](https://leetcode.com/problemset/?search=12)) [DEFER: ALL] |
| String Arithmetic | — | Add Strings ([LC 415](https://leetcode.com/problemset/?search=415)) [ADD: Apple, OpenAI]<br>Add Binary ([LC 67](https://leetcode.com/problemset/?search=67)) [ADD: Amazon, Apple, OpenAI]<br>Multiply Strings ([LC 43](https://leetcode.com/problemset/?search=43)) [ADD: OpenAI] |
| Subsequence Matching | — | Is Subsequence ([LC 392](https://leetcode.com/problemset/?search=392)) [DEFER: ALL]<br>Number of Matching Subsequences ([LC 792](https://leetcode.com/problemset/?search=792)) [DEFER: ALL] |
| Stack-Based Strings | Decode String ([LC 394](https://leetcode.com/problemset/?search=394)) [CORE]<br>Valid Parentheses ([LC 20](https://leetcode.com/problemset/?search=20)) [CORE] | Remove All Adjacent Duplicates ([LC 1047](https://leetcode.com/problemset/?search=1047)) [DEFER: ALL]<br>Remove All Adjacent Duplicates II ([LC 1209](https://leetcode.com/problemset/?search=1209)) [DEFER: ALL]<br>Simplify Path ([LC 71](https://leetcode.com/problemset/?search=71)) [CORE] |
| Parentheses Manipulation | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problemset/?search=921)) [DEFER: ALL] | Remove Outermost Parentheses ([LC 1021](https://leetcode.com/problemset/?search=1021)) [DEFER: ALL]<br>Maximum Nesting Depth ([LC 1614](https://leetcode.com/problemset/?search=1614)) [DEFER: ALL]<br>Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problemset/?search=1249)) [ADD: Google, Amazon, OpenAI] |
| Pattern Matching — KMP | — | Find First Occurrence in a String ([LC 28](https://leetcode.com/problemset/?search=28)) [ADD: Google, Apple, OpenAI]<br>Longest Happy Prefix ([LC 1392](https://leetcode.com/problemset/?search=1392)) [DEFER: ALL]<br>Shortest Palindrome ([LC 214](https://leetcode.com/problemset/?search=214)) [ADD: Google] |
| Rolling Hash — Rabin-Karp | — | Repeated String Match ([LC 686](https://leetcode.com/problemset/?search=686)) [DEFER: ALL]<br>Longest Duplicate Substring ([LC 1044](https://leetcode.com/problemset/?search=1044)) [DEFER: ALL] |
| String Encoding and Decoding | — | Encode and Decode Strings ([LC 271](https://leetcode.com/problemset/?search=271)) 🔒 [ADD: Google, OpenAI] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Reverse Words in a String ([LC 151](https://leetcode.com/problemset/?search=151))<br>Valid Palindrome ([LC 125](https://leetcode.com/problemset/?search=125))<br>Valid Palindrome II ([LC 680](https://leetcode.com/problemset/?search=680))<br>Longest Palindromic Substring ([LC 5](https://leetcode.com/problemset/?search=5))<br>Palindromic Substrings ([LC 647](https://leetcode.com/problemset/?search=647))<br>Longest Common Prefix ([LC 14](https://leetcode.com/problemset/?search=14))<br>Rotate String ([LC 796](https://leetcode.com/problemset/?search=796))<br>String to Integer ([LC 8](https://leetcode.com/problemset/?search=8))<br>Is Subsequence ([LC 392](https://leetcode.com/problemset/?search=392))<br>Find First Occurrence — KMP ([LC 28](https://leetcode.com/problemset/?search=28))<br>Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problemset/?search=1249)) |
| 🟡 Recommended | Roman to Integer ([LC 13](https://leetcode.com/problemset/?search=13))<br>Compare Version Numbers ([LC 165](https://leetcode.com/problemset/?search=165))<br>Add Strings ([LC 415](https://leetcode.com/problemset/?search=415))<br>Multiply Strings ([LC 43](https://leetcode.com/problemset/?search=43))<br>Simplify Path ([LC 71](https://leetcode.com/problemset/?search=71))<br>Remove Adjacent Duplicates II ([LC 1209](https://leetcode.com/problemset/?search=1209))<br>Repeated Substring Pattern ([LC 459](https://leetcode.com/problemset/?search=459))<br>Encode and Decode Strings ([LC 271](https://leetcode.com/problemset/?search=271)) 🔒 |
| 🟢 Advanced / Optional | Longest Happy Prefix ([LC 1392](https://leetcode.com/problemset/?search=1392))<br>Shortest Palindrome ([LC 214](https://leetcode.com/problemset/?search=214))<br>Longest Duplicate Substring ([LC 1044](https://leetcode.com/problemset/?search=1044))<br>Repeated String Match ([LC 686](https://leetcode.com/problemset/?search=686)) |

String problems involving sliding windows will be covered under Topic 9.

## 9. Sliding Window

This is one of the major gaps in your original problem collection. Follow the patterns in the order below.

### A. Fixed-Size Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fixed Window — Sum | — | Maximum Sum Subarray of Size K ([GFG](https://www.geeksforgeeks.org/search/?gq=Maximum+Sum+Subarray+of+Size+K)) [STUDY: ALL]<br>Maximum Average Subarray I ([LC 643](https://leetcode.com/problemset/?search=643)) [DEFER: ALL] |
| Fixed Window — Counting | — | Maximum Number of Vowels in a Substring ([LC 1456](https://leetcode.com/problemset/?search=1456)) [DEFER: ALL]<br>Number of Subarrays of Size K and Average ≥ Threshold ([LC 1343](https://leetcode.com/problemset/?search=1343)) [DEFER: ALL] |
| Fixed Window — HashSet | Contains Duplicate II ([LC 219](https://leetcode.com/problemset/?search=219)) [DEFER: ALL] [REPEAT] | Maximum Sum of Distinct Subarrays With Length K ([LC 2461](https://leetcode.com/problemset/?search=2461)) [ADD: Amazon] |
| Fixed Window — Frequency Map | Valid Anagram ([LC 242](https://leetcode.com/problemset/?search=242)) — prerequisite [CORE] [REPEAT] | Permutation in String ([LC 567](https://leetcode.com/problemset/?search=567)) [CORE]<br>Find All Anagrams in a String ([LC 438](https://leetcode.com/problemset/?search=438)) [ADD: Google, Amazon, OpenAI] |
| Fixed Window — Complement | — | Maximum Points You Can Obtain From Cards ([LC 1423](https://leetcode.com/problemset/?search=1423)) [ADD: Amazon] |
| Fixed Window — Distinct Elements | — | Count Distinct Elements in Every Window ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Distinct+Elements+in+Every+Window)) [DEFER: ALL] |

### B. Variable-Size Sliding Window — Longest


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| No Repeating Characters | — | Longest Substring Without Repeating Characters ([LC 3](https://leetcode.com/problemset/?search=3)) [CORE] |
| At Most K Distinct Characters | — | Fruit Into Baskets ([LC 904](https://leetcode.com/problemset/?search=904)) [ADD: Google, Amazon]<br>Longest Substring With At Most K Distinct Characters ([LC 340](https://leetcode.com/problemset/?search=340)) 🔒 [ADD: Google, Amazon] |
| At Most K Replacements | Maximum Consecutive Ones ([LC 485](https://leetcode.com/problemset/?search=485)) — prerequisite [DEFER: ALL] [REPEAT] | Max Consecutive Ones III ([LC 1004](https://leetcode.com/problemset/?search=1004)) [ADD: Amazon]<br>Longest Subarray of 1's After Deleting One Element ([LC 1493](https://leetcode.com/problemset/?search=1493)) [DEFER: ALL] |
| Character Replacement | — | Longest Repeating Character Replacement ([LC 424](https://leetcode.com/problemset/?search=424)) [CORE] |
| Cost-Based Window | — | Get Equal Substrings Within Budget ([LC 1208](https://leetcode.com/problemset/?search=1208)) [DEFER: ALL] |
| Sorting + Sliding Window | — | Frequency of the Most Frequent Element ([LC 1838](https://leetcode.com/problemset/?search=1838)) [DEFER: ALL] |
| Frequency Limit | — | Length of Longest Subarray With At Most K Frequency ([LC 2958](https://leetcode.com/problemset/?search=2958)) [DEFER: ALL] |

### C. Variable-Size Sliding Window — Shortest


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Length With Target Sum | — | Minimum Size Subarray Sum ([LC 209](https://leetcode.com/problemset/?search=209)) [CORE] |
| Minimum Window With Required Characters | — | Minimum Window Substring ([LC 76](https://leetcode.com/problemset/?search=76)) [CORE] |
| Minimum Window With Required Frequency | — | Replace the Substring for Balanced String ([LC 1234](https://leetcode.com/problemset/?search=1234)) [DEFER: ALL] |

### D. Counting Subarrays and Substrings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Valid Windows | — | Subarray Product Less Than K ([LC 713](https://leetcode.com/problemset/?search=713)) [ADD: Google, Amazon, OpenAI] |
| Count Windows With Required Characters | — | Number of Substrings Containing All Three Characters ([LC 1358](https://leetcode.com/problemset/?search=1358)) [DEFER: ALL] |
| Exactly K — Binary Sum | — | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problemset/?search=930)) [ADD: Google] |
| Exactly K — Odd Numbers | — | Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problemset/?search=1248)) [DEFER: ALL] |
| Exactly K — Distinct Elements | — | Subarrays With K Different Integers ([LC 992](https://leetcode.com/problemset/?search=992)) [ADD: Google] |

The last three share the same technique:


exactly(k) = atMost(k) - atMost(k - 1)

### E. Advanced Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Sliding Window + Monotonic Deque | — | Sliding Window Maximum ([LC 239](https://leetcode.com/problemset/?search=239)) [CORE] |
| Sliding Window + Two Deques | — | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problemset/?search=1438)) [ADD: Google] |
| Sliding Window + Two Heaps | Median From Data Stream ([LC 295](https://leetcode.com/problemset/?search=295)) — prerequisite [CORE] | Sliding Window Median ([LC 480](https://leetcode.com/problemset/?search=480)) [ADD: Google] |
| Prefix Sum + Monotonic Deque | — | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problemset/?search=862)) [ADD: Google] |

Recommended priority

🔴 Must do — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Maximum Sum Subarray of Size K ([GFG](https://www.geeksforgeeks.org/search/?gq=Maximum+Sum+Subarray+of+Size+K)) | Fixed sum |
| 2 | Maximum Number of Vowels ([LC 1456](https://leetcode.com/problemset/?search=1456)) | Fixed count |
| 3 | Permutation in String ([LC 567](https://leetcode.com/problemset/?search=567)) | Frequency matching |
| 4 | Find All Anagrams ([LC 438](https://leetcode.com/problemset/?search=438)) | Frequency matching |
| 5 | Longest Substring Without Repeating Characters ([LC 3](https://leetcode.com/problemset/?search=3)) | Unique elements |
| 6 | Max Consecutive Ones III ([LC 1004](https://leetcode.com/problemset/?search=1004)) | At most K zeros |
| 7 | Fruit Into Baskets ([LC 904](https://leetcode.com/problemset/?search=904)) | At most K distinct |
| 8 | Longest Repeating Character Replacement ([LC 424](https://leetcode.com/problemset/?search=424)) | Replacement budget |
| 9 | Minimum Size Subarray Sum ([LC 209](https://leetcode.com/problemset/?search=209)) | Minimum length |
| 10 | Minimum Window Substring ([LC 76](https://leetcode.com/problemset/?search=76)) | Minimum valid window |
| 11 | Subarray Product Less Than K ([LC 713](https://leetcode.com/problemset/?search=713)) | Counting valid windows |
| 12 | Binary Subarrays With Sum ([LC 930](https://leetcode.com/problemset/?search=930)) | Exactly K |
| 13 | Count Number of Nice Subarrays ([LC 1248](https://leetcode.com/problemset/?search=1248)) | Exactly K |
| 14 | Subarrays With K Different Integers ([LC 992](https://leetcode.com/problemset/?search=992)) | Exactly K |
| 15 | Sliding Window Maximum ([LC 239](https://leetcode.com/problemset/?search=239)) | Monotonic deque |

## 10. Binary Search

### A. Basic Binary Search and Boundaries


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Standard Binary Search | — | Binary Search ([LC 704](https://leetcode.com/problemset/?search=704)) [CORE] |
| Lower Bound | Lower Bound ([GFG](https://www.geeksforgeeks.org/search/?gq=Lower+Bound)) [STUDY: ALL] | Search Insert Position ([LC 35](https://leetcode.com/problemset/?search=35)) [ADD: Google, Apple] |
| Upper Bound | Upper Bound ([GFG](https://www.geeksforgeeks.org/search/?gq=Upper+Bound)) [STUDY: ALL] | Find Smallest Letter Greater Than Target ([LC 744](https://leetcode.com/problemset/?search=744)) [DEFER: ALL] |
| First and Last Occurrence | Find First and Last Position ([LC 34](https://leetcode.com/problemset/?search=34)) [CORE] | Count Occurrences ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Occurrences)) [DEFER: ALL] |
| Floor and Ceiling | — | Floor in Sorted Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Floor+in+Sorted+Array)) [DEFER: ALL]<br>Ceil in Sorted Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Ceil+in+Sorted+Array)) [DEFER: ALL] |
| Exponential Search | Search in Infinitely Long Sorted Array ([LC 702](https://leetcode.com/problemset/?search=702)) 🔒 [DEFER: ALL] | — |
| First Valid Position | — | First Bad Version ([LC 278](https://leetcode.com/problemset/?search=278)) [DEFER: ALL] |
| Interactive Binary Search | — | Guess Number Higher or Lower ([LC 374](https://leetcode.com/problemset/?search=374)) [DEFER: ALL] |

### B. Binary Search on Rotated Sorted Arrays


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Search Without Duplicates | Search in Rotated Sorted Array I ([LC 33](https://leetcode.com/problemset/?search=33)) [CORE] | — |
| Search With Duplicates | — | Search in Rotated Sorted Array II ([LC 81](https://leetcode.com/problemset/?search=81)) [DEFER: ALL] |
| Minimum Without Duplicates | Find Minimum in Rotated Sorted Array I ([LC 153](https://leetcode.com/problemset/?search=153)) [CORE] | — |
| Minimum With Duplicates | — | Find Minimum in Rotated Sorted Array II ([LC 154](https://leetcode.com/problemset/?search=154)) [DEFER: ALL] |
| Rotation Count | — | Find Number of Rotations ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Number+of+Rotations)) [DEFER: ALL] |

### C. Binary Search on Array Properties


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Peak Finding | Find Peak Element ([LC 162](https://leetcode.com/problemset/?search=162)) [ADD: Google, Amazon, Apple] [REPEAT] | Peak Index in Mountain Array ([LC 852](https://leetcode.com/problemset/?search=852)) [DEFER: ALL] |
| Mountain Array Search | — | Find in Mountain Array ([LC 1095](https://leetcode.com/problemset/?search=1095)) [DEFER: ALL] |
| Index Parity | — | Single Element in a Sorted Array ([LC 540](https://leetcode.com/problemset/?search=540)) [ADD: Google] |
| Missing Element Count | — | Kth Missing Positive Number ([LC 1539](https://leetcode.com/problemset/?search=1539)) [DEFER: ALL] |
| Binary Search on Value Range | Find Duplicate Number ([LC 287](https://leetcode.com/problemset/?search=287)) — Topic 3 [ADD: Google, Amazon] [REPEAT] | — |
| Closest Range Selection | Find K Closest Elements ([LC 658](https://leetcode.com/problemset/?search=658)) — Topic 17 [DEFER: ALL] [REPEAT] | — |
| Sorted Pairs | — | Successful Pairs of Spells and Potions ([LC 2300](https://leetcode.com/problemset/?search=2300)) [ADD: Amazon] |

### D. Binary Search on Answers — Mathematical Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Integer Square Root | Sqrt(x) ([LC 69](https://leetcode.com/problemset/?search=69)) [CORE] [REPEAT] | Valid Perfect Square ([LC 367](https://leetcode.com/problemset/?search=367)) [DEFER: ALL] |
| Integer Nth Root | Nth Root of an Integer ([GFG](https://www.geeksforgeeks.org/search/?gq=Nth+Root+of+an+Integer)) [DEFER: ALL] | — |
| Maximum Valid Integer | — | Arranging Coins ([LC 441](https://leetcode.com/problemset/?search=441)) [DEFER: ALL] |
| Floating-Point Binary Search | — | Minimize Maximum Distance to Gas Station ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimize+Maximum+Distance+to+Gas+Station)) [DEFER: ALL] |

### E. Binary Search on Answers — Minimize the Feasible Answer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Processing Speed | Koko Eating Bananas ([LC 875](https://leetcode.com/problemset/?search=875)) [CORE] | Find the Smallest Divisor Given a Threshold ([LC 1283](https://leetcode.com/problemset/?search=1283)) [DEFER: ALL] |
| Minimum Capacity | — | Capacity to Ship Packages Within D Days ([LC 1011](https://leetcode.com/problemset/?search=1011)) [CORE] |
| Minimum Days | — | Minimum Number of Days to Make M Bouquets ([LC 1482](https://leetcode.com/problemset/?search=1482)) [ADD: Amazon] |
| Minimum Time | — | Minimum Time to Complete Trips ([LC 2187](https://leetcode.com/problemset/?search=2187)) [DEFER: ALL]<br>Minimum Time to Repair Cars ([LC 2594](https://leetcode.com/problemset/?search=2594)) [DEFER: ALL] |
| Minimum Speed With Deadline | — | Minimum Speed to Arrive on Time ([LC 1870](https://leetcode.com/problemset/?search=1870)) [DEFER: ALL] |
| Minimum Maximum Allocation | Book Allocation ([GFG](https://www.geeksforgeeks.org/search/?gq=Book+Allocation)) [DEFER: ALL]<br>Painter's Partition ([GFG](https://www.geeksforgeeks.org/search/?gq=Painter%27s+Partition)) [DEFER: ALL] | Split Array Largest Sum ([LC 410](https://leetcode.com/problemset/?search=410)) [ADD: Google] |
| Minimum Maximum Distribution | — | Minimized Maximum of Products Distributed to Any Store ([LC 2064](https://leetcode.com/problemset/?search=2064)) [DEFER: ALL] |
| Minimum Maximum Bag Size | — | Minimum Limit of Balls in a Bag ([LC 1760](https://leetcode.com/problemset/?search=1760)) [DEFER: ALL] |
| Minimum Maximum Pair Difference | — | Minimize the Maximum Difference of Pairs ([LC 2616](https://leetcode.com/problemset/?search=2616)) [DEFER: ALL] |

### F. Binary Search on Answers — Maximize the Feasible Answer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Minimum Distance | Aggressive Cows ([GFG](https://www.geeksforgeeks.org/search/?gq=Aggressive+Cows)) [DEFER: ALL] | Magnetic Force Between Two Balls ([LC 1552](https://leetcode.com/problemset/?search=1552)) — equivalent [DEFER: ALL] |
| Maximum Minimum Difference | — | Maximum Tastiness of Candy Basket ([LC 2517](https://leetcode.com/problemset/?search=2517)) [DEFER: ALL] |
| Maximum Equal Distribution | — | Maximum Candies Allocated to K Children ([LC 2226](https://leetcode.com/problemset/?search=2226)) [DEFER: ALL] |
| Maximum Running Time | — | Maximum Running Time of N Computers ([LC 2141](https://leetcode.com/problemset/?search=2141)) [DEFER: ALL] |
| Maximum Value Under Constraints | — | Maximum Value at a Given Index in a Bounded Array ([LC 1802](https://leetcode.com/problemset/?search=1802)) [DEFER: ALL] |
| Maximum Minimum Allocation | — | Divide Chocolate ([LC 1231](https://leetcode.com/problemset/?search=1231)) 🔒 [DEFER: ALL] |

### G. Binary Search on Partitions and Rankings


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Partition Two Sorted Arrays | Median of Two Sorted Arrays ([LC 4](https://leetcode.com/problemset/?search=4)) [ADD: Google] | Kth Element of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Kth+Element+of+Two+Sorted+Arrays)) [DEFER: ALL] |
| Kth Smallest Pair Distance | — | Find Kth Smallest Pair Distance ([LC 719](https://leetcode.com/problemset/?search=719)) [ADD: Google] |
| Kth Smallest Product | — | Kth Smallest Product of Two Sorted Arrays ([LC 2040](https://leetcode.com/problemset/?search=2040)) [DEFER: ALL] |
| Multiplication Table Search | — | Kth Smallest Number in Multiplication Table ([LC 668](https://leetcode.com/problemset/?search=668)) [DEFER: ALL] |

### H. Binary Search on Matrices


| Pattern | Existing Problems | Previously Listed Under Topic 19 |
| --- | --- | --- |
| Flattened Binary Search | Search a 2D Matrix ([LC 74](https://leetcode.com/problemset/?search=74)) [CORE] [REPEAT] | — |
| Staircase Search | Search a 2D Matrix II ([LC 240](https://leetcode.com/problemset/?search=240)) [ADD: Google, Amazon] [REPEAT] | Count Negative Numbers ([LC 1351](https://leetcode.com/problemset/?search=1351)) [DEFER: ALL] [REPEAT] |
| Row-wise Boundary Search | — | Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/search/?gq=Row+With+Maximum+1s)) [DEFER: ALL] [REPEAT] |
| Binary Search on Value Range | — | Matrix Median ([GFG](https://www.geeksforgeeks.org/search/?gq=Matrix+Median)) [DEFER: ALL] [REPEAT]<br>Kth Smallest Element in Sorted Matrix ([LC 378](https://leetcode.com/problemset/?search=378)) [ADD: Google] [REPEAT] |
| 2D Peak Finding | — | Find a Peak Element II ([LC 1901](https://leetcode.com/problemset/?search=1901)) [DEFER: ALL] [REPEAT] |

### I. Binary Search + Design and Dynamic Programming


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| HashMap + Binary Search | — | Time Based Key-Value Store ([LC 981](https://leetcode.com/problemset/?search=981)) [CORE] |
| Version-Based Search | — | Snapshot Array ([LC 1146](https://leetcode.com/problemset/?search=1146)) [ADD: Google, Amazon, OpenAI] |
| Prefix Sum + Binary Search | Random Pick With Weight ([LC 528](https://leetcode.com/problemset/?search=528)) — Topic 7 [DEFER: ALL] [REPEAT] | — |
| LIS + Lower Bound | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problemset/?search=300)) — DP collection [CORE] | Russian Doll Envelopes ([LC 354](https://leetcode.com/problemset/?search=354)) [ADD: Google] |
| Weighted Interval Scheduling | — | Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problemset/?search=1235)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Search Insert Position ([LC 35](https://leetcode.com/problemset/?search=35))<br>First Bad Version ([LC 278](https://leetcode.com/problemset/?search=278))<br>Search in Rotated Sorted Array II ([LC 81](https://leetcode.com/problemset/?search=81))<br>Find Minimum in Rotated Sorted Array II ([LC 154](https://leetcode.com/problemset/?search=154))<br>Single Element in Sorted Array ([LC 540](https://leetcode.com/problemset/?search=540))<br>Kth Missing Positive Number ([LC 1539](https://leetcode.com/problemset/?search=1539))<br>Smallest Divisor ([LC 1283](https://leetcode.com/problemset/?search=1283))<br>Ship Packages Within D Days ([LC 1011](https://leetcode.com/problemset/?search=1011))<br>Minimum Days to Make Bouquets ([LC 1482](https://leetcode.com/problemset/?search=1482))<br>Split Array Largest Sum ([LC 410](https://leetcode.com/problemset/?search=410))<br>Kth Element of Two Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Kth+Element+of+Two+Sorted+Arrays))<br>Time Based Key-Value Store ([LC 981](https://leetcode.com/problemset/?search=981)) |
| 🟡 Recommended | Find in Mountain Array ([LC 1095](https://leetcode.com/problemset/?search=1095))<br>Minimum Time to Complete Trips ([LC 2187](https://leetcode.com/problemset/?search=2187))<br>Maximum Candies Allocated to K Children ([LC 2226](https://leetcode.com/problemset/?search=2226))<br>Minimum Limit of Balls in a Bag ([LC 1760](https://leetcode.com/problemset/?search=1760))<br>Snapshot Array ([LC 1146](https://leetcode.com/problemset/?search=1146))<br>Gas Station Distance ([GFG](https://www.geeksforgeeks.org/search/?gq=Gas+Station+Distance)) |
| 🟢 Advanced | Kth Smallest Pair Distance ([LC 719](https://leetcode.com/problemset/?search=719))<br>Kth Smallest Product ([LC 2040](https://leetcode.com/problemset/?search=2040))<br>Maximum Running Time of N Computers ([LC 2141](https://leetcode.com/problemset/?search=2141))<br>Russian Doll Envelopes ([LC 354](https://leetcode.com/problemset/?search=354))<br>Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problemset/?search=1235)) |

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
| Merge Overlapping Intervals | Merge Intervals ([LC 56](https://leetcode.com/problemset/?search=56)) [CORE] | — |
| Insert and Merge | Insert Interval ([LC 57](https://leetcode.com/problemset/?search=57)) [CORE] | — |
| Interval Intersection | Interval List Intersections ([LC 986](https://leetcode.com/problemset/?search=986)) — Topic 4 [ADD: Amazon] [REPEAT] | — |
| Overlap Detection | Meeting Rooms I ([LC 252](https://leetcode.com/problemset/?search=252)) 🔒 [ADD: Amazon] | Determine if Two Events Have Conflict ([LC 2446](https://leetcode.com/problemset/?search=2446)) [DEFER: ALL] |
| Contained Intervals | — | Remove Covered Intervals ([LC 1288](https://leetcode.com/problemset/?search=1288)) [DEFER: ALL] |
| Free Time Detection | — | Employee Free Time ([LC 759](https://leetcode.com/problemset/?search=759)) 🔒 [ADD: Google, Amazon]<br>Count Days Without Meetings ([LC 3169](https://leetcode.com/problemset/?search=3169)) [DEFER: ALL] |
| Interval Removal | — | Remove Interval ([LC 1272](https://leetcode.com/problemset/?search=1272)) 🔒 [DEFER: ALL] |

### B. Greedy Interval Scheduling


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Non-Overlapping Intervals | — | Activity Selection ([GFG](https://www.geeksforgeeks.org/search/?gq=Activity+Selection)) [DEFER: ALL] |
| Minimum Removals | — | Non-overlapping Intervals ([LC 435](https://leetcode.com/problemset/?search=435)) [CORE] |
| Minimum Points to Cover Intervals | — | Minimum Number of Arrows to Burst Balloons ([LC 452](https://leetcode.com/problemset/?search=452)) [ADD: Amazon] |
| Maximum Chain Length | — | Maximum Length of Pair Chain ([LC 646](https://leetcode.com/problemset/?search=646)) [DEFER: ALL] |
| Minimum Intervals to Cover a Range | — | Video Stitching ([LC 1024](https://leetcode.com/problemset/?search=1024)) [DEFER: ALL]<br>Minimum Number of Taps to Water a Garden ([LC 1326](https://leetcode.com/problemset/?search=1326)) [DEFER: ALL] |

### C. Sweep Line and Concurrent Intervals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Resources Required | Meeting Rooms II ([LC 253](https://leetcode.com/problemset/?search=253)) 🔒 [CORE]<br>Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Railway+Platforms)) [DEFER: ALL] | Divide Intervals Into Minimum Number of Groups ([LC 2406](https://leetcode.com/problemset/?search=2406)) [DEFER: ALL] |
| Capacity Tracking | Car Pooling ([LC 1094](https://leetcode.com/problemset/?search=1094)) — Topic 7 [ADD: Google, Amazon] [REPEAT] | — |
| Maximum Concurrent Events | Maximum Population Year ([LC 1854](https://leetcode.com/problemset/?search=1854)) — Topic 7 [DEFER: ALL] [REPEAT] | Maximum Beauty of an Array After Applying Operation ([LC 2779](https://leetcode.com/problemset/?search=2779)) [DEFER: ALL] |
| Range Coverage | — | Check if All the Integers in a Range Are Covered ([LC 1893](https://leetcode.com/problemset/?search=1893)) [DEFER: ALL] |
| Interval Queries | — | Number of Flowers in Full Bloom ([LC 2251](https://leetcode.com/problemset/?search=2251)) [DEFER: ALL] |

### D. Intervals + Heap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Resource Allocation | Meeting Rooms II ([LC 253](https://leetcode.com/problemset/?search=253)) 🔒 [CORE] [REPEAT] | Meeting Rooms III ([LC 2402](https://leetcode.com/problemset/?search=2402)) [ADD: Amazon] |
| Event Scheduling | — | Maximum Number of Events That Can Be Attended ([LC 1353](https://leetcode.com/problemset/?search=1353)) [DEFER: ALL] |
| Minimum Interval Queries | — | Minimum Interval to Include Each Query ([LC 1851](https://leetcode.com/problemset/?search=1851)) [ADD: Google] |
| Sweep Line + Max Heap | — | The Skyline Problem ([LC 218](https://leetcode.com/problemset/?search=218)) [ADD: Google] |

### E. Interval Design Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Prevent Double Booking | — | My Calendar I ([LC 729](https://leetcode.com/problemset/?search=729)) [ADD: Google, Amazon, OpenAI] |
| Prevent Triple Booking | — | My Calendar II ([LC 731](https://leetcode.com/problemset/?search=731)) [DEFER: ALL] |
| Maximum Simultaneous Booking | — | My Calendar III ([LC 732](https://leetcode.com/problemset/?search=732)) [DEFER: ALL] |
| Dynamic Range Tracking | — | Range Module ([LC 715](https://leetcode.com/problemset/?search=715)) [DEFER: ALL] |
| Dynamic Interval Merging | — | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problemset/?search=352)) [DEFER: ALL] |

Recommended priority — In this order


| # | Problem | Pattern |
| --- | --- | --- |
| 1 | Merge Intervals ([LC 56](https://leetcode.com/problemset/?search=56)) | Merge overlaps |
| 2 | Insert Interval ([LC 57](https://leetcode.com/problemset/?search=57)) | Insert and merge |
| 3 | Interval List Intersections ([LC 986](https://leetcode.com/problemset/?search=986)) | Two pointers |
| 4 | Remove Covered Intervals ([LC 1288](https://leetcode.com/problemset/?search=1288)) | Containment |
| 5 | Activity Selection ([GFG](https://www.geeksforgeeks.org/search/?gq=Activity+Selection)) | Maximum selection |
| 6 | Non-overlapping Intervals ([LC 435](https://leetcode.com/problemset/?search=435)) | Minimum removal |
| 7 | Minimum Arrows to Burst Balloons ([LC 452](https://leetcode.com/problemset/?search=452)) | Minimum covering points |
| 8 | Meeting Rooms I ([LC 252](https://leetcode.com/problemset/?search=252)) 🔒 | Conflict detection |
| 9 | Meeting Rooms II ([LC 253](https://leetcode.com/problemset/?search=253)) 🔒 | Minimum resources |
| 10 | Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Railway+Platforms)) | Sweep line |
| 11 | Divide Intervals Into Minimum Groups ([LC 2406](https://leetcode.com/problemset/?search=2406)) | Maximum overlap |
| 12 | Count Days Without Meetings ([LC 3169](https://leetcode.com/problemset/?search=3169)) | Gap calculation |
| 13 | My Calendar I ([LC 729](https://leetcode.com/problemset/?search=729)) | Dynamic booking |
| 14 | My Calendar II ([LC 731](https://leetcode.com/problemset/?search=731)) | Double booking |
| 15 | Meeting Rooms III ([LC 2402](https://leetcode.com/problemset/?search=2402)) | Two heaps |

🔒 = LeetCode Premium

## 12. Greedy Algorithms

### A. Basic Greedy and Local Decisions


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Price Tracking | Best Time to Buy and Sell Stock ([LC 121](https://leetcode.com/problemset/?search=121)) [CORE] [REPEAT] | — |
| Accumulate Positive Differences | Best Time to Buy and Sell Stock II ([LC 122](https://leetcode.com/problemset/?search=122)) [ADD: Amazon, Apple] | — |
| Resource Distribution | Assign Cookies ([LC 455](https://leetcode.com/problemset/?search=455)) — Topic 4 [DEFER: ALL] [REPEAT] | Lemonade Change ([LC 860](https://leetcode.com/problemset/?search=860)) [ADD: Amazon] |
| Local Placement | — | Can Place Flowers ([LC 605](https://leetcode.com/problemset/?search=605)) [DEFER: ALL] |
| Minimum Operations | — | Minimum Moves to Equal Array Elements ([LC 453](https://leetcode.com/problemset/?search=453)) [DEFER: ALL]<br>Minimum Moves to Equal Array Elements II ([LC 462](https://leetcode.com/problemset/?search=462)) [DEFER: ALL] |
| Greedy Sequence Selection | — | Wiggle Subsequence ([LC 376](https://leetcode.com/problemset/?search=376)) [DEFER: ALL]<br>Increasing Triplet Subsequence ([LC 334](https://leetcode.com/problemset/?search=334)) [DEFER: ALL] |

### B. Reachability and Jump Game


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum Reachability | Jump Game I ([LC 55](https://leetcode.com/problemset/?search=55)) [CORE] | — |
| Minimum Jumps | Jump Game II ([LC 45](https://leetcode.com/problemset/?search=45)) [CORE] | — |
| Minimum Range Coverage | — | Video Stitching ([LC 1024](https://leetcode.com/problemset/?search=1024)) [DEFER: ALL] [REPEAT]<br>Minimum Number of Taps ([LC 1326](https://leetcode.com/problemset/?search=1326)) [DEFER: ALL] [REPEAT] |
| Circular Reachability | Gas Station ([LC 134](https://leetcode.com/problemset/?search=134)) [CORE] | — |
| Maximum Reach With Resources | — | Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problemset/?search=1642)) — Topic 17 [ADD: Amazon] [REPEAT] |

### C. Greedy + Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Value-to-Weight Ratio | — | Fractional Knapsack ([GFG](https://www.geeksforgeeks.org/search/?gq=Fractional+Knapsack)) [DEFER: ALL] |
| Maximum Value Selection | — | Maximum Units on a Truck ([LC 1710](https://leetcode.com/problemset/?search=1710)) [DEFER: ALL] |
| Pairing Smallest and Largest | Boats to Save People ([LC 881](https://leetcode.com/problemset/?search=881)) — Topic 4 [ADD: Google, Amazon] [REPEAT] | Minimize Maximum Pair Sum ([LC 1877](https://leetcode.com/problemset/?search=1877)) [DEFER: ALL] |
| Custom Comparator | Largest Number ([LC 179](https://leetcode.com/problemset/?search=179)) — Topic 2 [DEFER: ALL] [REPEAT] | — |
| Cost Difference Sorting | — | Two City Scheduling ([LC 1029](https://leetcode.com/problemset/?search=1029)) [ADD: Amazon] |
| Sorting + Counting | — | Hand of Straights ([LC 846](https://leetcode.com/problemset/?search=846)) [ADD: Amazon]<br>Divide Array in Sets of K Consecutive Numbers ([LC 1296](https://leetcode.com/problemset/?search=1296)) [DEFER: ALL] |
| Sorting + Reconstruction | — | Queue Reconstruction by Height ([LC 406](https://leetcode.com/problemset/?search=406)) [ADD: Amazon] |
| Sorting + Optimal Pairing | — | Array Partition ([LC 561](https://leetcode.com/problemset/?search=561)) [DEFER: ALL] |

### D. Greedy + Intervals


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Maximum Non-Overlapping Intervals | Activity Selection ([GFG](https://www.geeksforgeeks.org/search/?gq=Activity+Selection)) [DEFER: ALL] [REPEAT] | N Meetings in One Room ([GFG](https://www.geeksforgeeks.org/search/?gq=N+Meetings+in+One+Room)) — closely related [DEFER: ALL] |
| Minimum Interval Removal | Non-overlapping Intervals ([LC 435](https://leetcode.com/problemset/?search=435)) [CORE] [REPEAT] | — |
| Minimum Covering Points | Minimum Arrows to Burst Balloons ([LC 452](https://leetcode.com/problemset/?search=452)) [ADD: Amazon] [REPEAT] | — |
| Maximum Chain | Maximum Length of Pair Chain ([LC 646](https://leetcode.com/problemset/?search=646)) [DEFER: ALL] [REPEAT] | — |
| Deadline and Profit | — | Job Sequencing Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=Job+Sequencing+Problem)) [DEFER: ALL] |
| Minimum Resources | Meeting Rooms II ([LC 253](https://leetcode.com/problemset/?search=253)) 🔒 [CORE] [REPEAT]<br>Minimum Railway Platforms ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Railway+Platforms)) [DEFER: ALL] [REPEAT] | — |

### E. Greedy + Strings and Parentheses


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Parentheses Balance | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problemset/?search=921)) [DEFER: ALL] [REPEAT] | Valid Parenthesis String ([LC 678](https://leetcode.com/problemset/?search=678)) [ADD: Google] |
| Minimum Parentheses Removal | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problemset/?search=1249)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | Minimum Number of Swaps to Make String Balanced ([LC 1963](https://leetcode.com/problemset/?search=1963)) [DEFER: ALL] |
| Last Occurrence Tracking | — | Partition Labels ([LC 763](https://leetcode.com/problemset/?search=763)) [CORE] |
| Greedy String Construction | — | Break a Palindrome ([LC 1328](https://leetcode.com/problemset/?search=1328)) [DEFER: ALL]<br>Smallest String With a Given Numeric Value ([LC 1663](https://leetcode.com/problemset/?search=1663)) [DEFER: ALL] |
| Lexicographical Removal | Remove K Digits ([LC 402](https://leetcode.com/problemset/?search=402)) [CORE] [REPEAT]<br>Remove Duplicate Letters ([LC 316](https://leetcode.com/problemset/?search=316)) — Topic 16 [ADD: Google] [REPEAT] | — |
| Frequency-Based Rearrangement | Reorganize String ([LC 767](https://leetcode.com/problemset/?search=767)) — Topic 17 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Greedy Partitioning | — | Optimal Partition of String ([LC 2405](https://leetcode.com/problemset/?search=2405)) [DEFER: ALL] |

### F. Greedy + Heap


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Minimum Merge Cost | Connect N Ropes ([GFG](https://www.geeksforgeeks.org/search/?gq=Connect+N+Ropes)) [DEFER: ALL] [REPEAT] | Huffman Encoding ([GFG](https://www.geeksforgeeks.org/search/?gq=Huffman+Encoding)) [DEFER: ALL] |
| Cooldown Scheduling | Task Scheduler ([LC 621](https://leetcode.com/problemset/?search=621)) [CORE] [REPEAT] | — |
| Capital Maximization | IPO ([LC 502](https://leetcode.com/problemset/?search=502)) [ADD: Google] [REPEAT] | — |
| Minimum Refueling | Minimum Refueling Stops ([LC 871](https://leetcode.com/problemset/?search=871)) [ADD: Google] [REPEAT] | — |
| Deadline Scheduling | Course Schedule III ([LC 630](https://leetcode.com/problemset/?search=630)) [DEFER: ALL] [REPEAT] | — |
| Event Scheduling | Maximum Events That Can Be Attended ([LC 1353](https://leetcode.com/problemset/?search=1353)) [DEFER: ALL] [REPEAT] | — |

### G. Advanced Greedy Patterns


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Two-Pass Distribution | — | Candy ([LC 135](https://leetcode.com/problemset/?search=135)) [ADD: Google, Amazon] |
| Greedy Array Partitioning | — | Split Array Into Consecutive Subsequences ([LC 659](https://leetcode.com/problemset/?search=659)) [ADD: Google] |
| Greedy Replacement | — | Minimum Replacements to Sort the Array ([LC 2366](https://leetcode.com/problemset/?search=2366)) [DEFER: ALL] |
| Greedy Bit Flipping | Score After Flipping Matrix ([LC 861](https://leetcode.com/problemset/?search=861)) — Topic 19 [DEFER: ALL] [REPEAT] | Minimum Number of K Consecutive Bit Flips ([LC 995](https://leetcode.com/problemset/?search=995)) [DEFER: ALL] |
| Greedy Coverage | — | Patching Array ([LC 330](https://leetcode.com/problemset/?search=330)) [DEFER: ALL] |
| Greedy + Stack | — | Create Maximum Number ([LC 321](https://leetcode.com/problemset/?search=321)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Lemonade Change ([LC 860](https://leetcode.com/problemset/?search=860))<br>Fractional Knapsack ([GFG](https://www.geeksforgeeks.org/search/?gq=Fractional+Knapsack))<br>Job Sequencing ([GFG](https://www.geeksforgeeks.org/search/?gq=Job+Sequencing))<br>Increasing Triplet Subsequence ([LC 334](https://leetcode.com/problemset/?search=334))<br>Hand of Straights ([LC 846](https://leetcode.com/problemset/?search=846))<br>Partition Labels ([LC 763](https://leetcode.com/problemset/?search=763))<br>Valid Parenthesis String ([LC 678](https://leetcode.com/problemset/?search=678))<br>Candy ([LC 135](https://leetcode.com/problemset/?search=135))<br>Queue Reconstruction by Height ([LC 406](https://leetcode.com/problemset/?search=406)) |
| 🟡 Recommended | Can Place Flowers ([LC 605](https://leetcode.com/problemset/?search=605))<br>Wiggle Subsequence ([LC 376](https://leetcode.com/problemset/?search=376))<br>Two City Scheduling ([LC 1029](https://leetcode.com/problemset/?search=1029))<br>Video Stitching ([LC 1024](https://leetcode.com/problemset/?search=1024))<br>Maximum Units on a Truck ([LC 1710](https://leetcode.com/problemset/?search=1710))<br>Minimum Taps ([LC 1326](https://leetcode.com/problemset/?search=1326)) |
| 🟢 Advanced | Patching Array ([LC 330](https://leetcode.com/problemset/?search=330))<br>Split Array Into Consecutive Subsequences ([LC 659](https://leetcode.com/problemset/?search=659))<br>Minimum K Consecutive Bit Flips ([LC 995](https://leetcode.com/problemset/?search=995))<br>Create Maximum Number ([LC 321](https://leetcode.com/problemset/?search=321)) |

All 14 initial topics have now been mapped. Problems listed in previous topics are cross-references, so you don't need to solve them twice.

## 13. Linked List

### A. Singly Linked List Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Traversal | — | Linked List Traversal ([GFG](https://www.geeksforgeeks.org/search/?gq=Linked+List+Traversal)) [DEFER: ALL] |
| Insertion — Head, Tail and Kth Position | — | Insert at a Given Position ([GFG](https://www.geeksforgeeks.org/search/?gq=Insert+at+a+Given+Position)) [DEFER: ALL] |
| Deletion — Head, Tail and Kth Position | — | Delete a Node by Position ([GFG](https://www.geeksforgeeks.org/search/?gq=Delete+a+Node+by+Position)) [DEFER: ALL] |
| Deletion by Value | — | Remove Linked List Elements ([LC 203](https://leetcode.com/problemset/?search=203)) — Topic 18 [DEFER: ALL] [REPEAT] |
| Deletion Without Head Pointer | — | Delete Node in a Linked List ([LC 237](https://leetcode.com/problemset/?search=237)) [DEFER: ALL] |
| Complete Implementation | — | Design Linked List ([LC 707](https://leetcode.com/problemset/?search=707)) [DEFER: ALL] |

### B. Fast and Slow Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Find Middle | — | Middle of Linked List ([LC 876](https://leetcode.com/problemset/?search=876)) — Topic 4 [ADD: Apple] [REPEAT] |
| Delete Middle | — | Delete the Middle Node ([LC 2095](https://leetcode.com/problemset/?search=2095)) [DEFER: ALL] |
| Cycle Detection | Linked List Cycle I ([LC 141](https://leetcode.com/problemset/?search=141)) [CORE] [REPEAT] | — |
| Cycle Starting Point | Linked List Cycle II ([LC 142](https://leetcode.com/problemset/?search=142)) [ADD: Google, Amazon] [REPEAT] | — |
| Cycle Length | Length of Loop ([GFG](https://www.geeksforgeeks.org/search/?gq=Length+of+Loop)) [DEFER: ALL] | — |
| Cycle Removal | — | Remove Loop in Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Remove+Loop+in+Linked+List)) [DEFER: ALL] |
| Middle + Reversal | — | Palindrome Linked List ([LC 234](https://leetcode.com/problemset/?search=234)) — Topic 4 [ADD: Google, Amazon, Apple] [REPEAT] |
| Middle + Reversal + Comparison | — | Maximum Twin Sum of Linked List ([LC 2130](https://leetcode.com/problemset/?search=2130)) [DEFER: ALL] |

### C. Two Pointers and Fixed Gap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fixed Gap | Remove Nth Node From End ([LC 19](https://leetcode.com/problemset/?search=19)) [CORE] [REPEAT] | Swapping Nodes in Linked List ([LC 1721](https://leetcode.com/problemset/?search=1721)) — Topic 4 [DEFER: ALL] [REPEAT] |
| Pointer Synchronization | Intersection of Two Linked Lists ([LC 160](https://leetcode.com/problemset/?search=160)) [ADD: Amazon, Apple, OpenAI] [REPEAT] | — |
| Length and Reconnection | Rotate List by K ([LC 61](https://leetcode.com/problemset/?search=61)) [ADD: Amazon, Apple] | Split Linked List in Parts ([LC 725](https://leetcode.com/problemset/?search=725)) [DEFER: ALL] |
| Window Boundaries | — | Find Minimum and Maximum Number of Nodes Between Critical Points ([LC 2058](https://leetcode.com/problemset/?search=2058)) [DEFER: ALL] |

### D. Linked List Reversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Complete Reversal | Reverse Linked List — Iterative and Recursive ([LC 206](https://leetcode.com/problemset/?search=206)) [CORE] [REPEAT] | — |
| Partial Reversal | — | Reverse Linked List II ([LC 92](https://leetcode.com/problemset/?search=92)) — Topic 18 [CORE] [REPEAT] |
| Fixed Group Reversal | Reverse Nodes in K-Group ([LC 25](https://leetcode.com/problemset/?search=25)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | Swap Nodes in Pairs ([LC 24](https://leetcode.com/problemset/?search=24)) — Topic 18 [ADD: Amazon, Apple, OpenAI] [REPEAT] |
| Conditional Group Reversal | — | Reverse Nodes in Even Length Groups ([LC 2074](https://leetcode.com/problemset/?search=2074)) [DEFER: ALL] |
| Split + Reverse + Merge | — | Reorder List ([LC 143](https://leetcode.com/problemset/?search=143)) [CORE] |

### E. Merging and Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge Two Sorted Lists | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problemset/?search=21)) [CORE] [REPEAT] | — |
| Merge K Sorted Lists | Merge K Sorted Lists ([LC 23](https://leetcode.com/problemset/?search=23)) [CORE] [REPEAT] | — |
| Merge Sort on Linked List | Merge Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+Sort)) — prerequisite [STUDY: ALL] [REPEAT] | Sort List ([LC 148](https://leetcode.com/problemset/?search=148)) [CORE] |
| Insertion Sort on Linked List | Insertion Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Insertion+Sort)) — prerequisite [STUDY: ALL] [REPEAT] | Insertion Sort List ([LC 147](https://leetcode.com/problemset/?search=147)) [DEFER: ALL] |
| Merge Between Positions | — | Merge In Between Linked Lists ([LC 1669](https://leetcode.com/problemset/?search=1669)) [DEFER: ALL] |
| Duplicate Removal — Keep One | — | Remove Duplicates From Sorted List I ([LC 83](https://leetcode.com/problemset/?search=83)) [ADD: Apple] |
| Duplicate Removal — Remove All | — | Remove Duplicates From Sorted List II ([LC 82](https://leetcode.com/problemset/?search=82)) [ADD: Amazon] |

### F. Partitioning and Rearrangement


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Odd and Even Positions | — | Odd Even Linked List ([LC 328](https://leetcode.com/problemset/?search=328)) [DEFER: ALL] |
| Partition Around Pivot | — | Partition List ([LC 86](https://leetcode.com/problemset/?search=86)) [DEFER: ALL] |
| Three-Way Partitioning | Sort Colors ([LC 75](https://leetcode.com/problemset/?search=75)) — prerequisite [CORE] [REPEAT] | Sort Linked List of 0s, 1s and 2s ([GFG](https://www.geeksforgeeks.org/search/?gq=Sort+Linked+List+of+0s%2C+1s+and+2s)) [DEFER: ALL] |
| Conditional Node Removal | — | Remove Nodes From Linked List ([LC 2487](https://leetcode.com/problemset/?search=2487)) [DEFER: ALL] |
| Delete Using HashSet | — | Delete Nodes Present in Array ([LC 3217](https://leetcode.com/problemset/?search=3217)) [DEFER: ALL] |

### G. Arithmetic on Linked Lists


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Addition — Reverse Order | Add Two Numbers I ([LC 2](https://leetcode.com/problemset/?search=2)) [CORE] | — |
| Addition — Forward Order | — | Add Two Numbers II ([LC 445](https://leetcode.com/problemset/?search=445)) [DEFER: ALL] |
| Addition With Carry | — | Add One to a Number Represented by Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Add+One+to+a+Number+Represented+by+Linked+List)) [DEFER: ALL] |
| Multiplication With Carry | — | Double a Number Represented as Linked List ([LC 2816](https://leetcode.com/problemset/?search=2816)) [DEFER: ALL] |
| Binary Conversion | — | Convert Binary Number in Linked List to Integer ([LC 1290](https://leetcode.com/problemset/?search=1290)) [DEFER: ALL] |
| Segment Aggregation | — | Merge Nodes in Between Zeros ([LC 2181](https://leetcode.com/problemset/?search=2181)) [DEFER: ALL] |
| GCD + Node Insertion | — | Insert Greatest Common Divisors in Linked List ([LC 2807](https://leetcode.com/problemset/?search=2807)) [DEFER: ALL] |

### H. Doubly Linked List


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| DLL Insertion | — | Insert Node in Doubly Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Insert+Node+in+Doubly+Linked+List)) [DEFER: ALL] |
| DLL Deletion | — | Delete Node in Doubly Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Delete+Node+in+Doubly+Linked+List)) [DEFER: ALL] |
| DLL Reversal | — | Reverse Doubly Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+Doubly+Linked+List)) [DEFER: ALL] |
| DLL + Two Pointers | — | Find Pairs With Given Sum in Sorted DLL ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Pairs+With+Given+Sum+in+Sorted+DLL)) [DEFER: ALL] |
| DLL + HashMap | LRU Cache ([LC 146](https://leetcode.com/problemset/?search=146)) [CORE] | LFU Cache ([LC 460](https://leetcode.com/problemset/?search=460)) [ADD: Google, Amazon, OpenAI] |
| DLL + Navigation | Design Browser History ([LC 1472](https://leetcode.com/problemset/?search=1472)) [DEFER: ALL] | — |

### I. Advanced Linked List Patterns


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Deep Copy | Copy List With Random Pointer ([LC 138](https://leetcode.com/problemset/?search=138)) [CORE] | — |
| Flatten Sorted Linked Lists | Flatten Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Flatten+Linked+List)) [DEFER: ALL] | — |
| Multilevel Flattening | Flatten Multilevel Doubly Linked List ([LC 430](https://leetcode.com/problemset/?search=430)) [DEFER: ALL] [REPEAT] | — |
| Linked List + Monotonic Stack | — | Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problemset/?search=1019)) — Topic 16 [DEFER: ALL] [REPEAT] |
| Linked List + Prefix Sum | — | Remove Zero Sum Consecutive Nodes ([LC 1171](https://leetcode.com/problemset/?search=1171)) [DEFER: ALL] |
| Linked List + Reservoir Sampling | — | Linked List Random Node ([LC 382](https://leetcode.com/problemset/?search=382)) [DEFER: ALL] |
| Linked List + BST | — | Convert Sorted List to BST ([LC 109](https://leetcode.com/problemset/?search=109)) — Topic 21 [DEFER: ALL] [REPEAT] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Design Linked List ([LC 707](https://leetcode.com/problemset/?search=707))<br>Middle of Linked List ([LC 876](https://leetcode.com/problemset/?search=876))<br>Delete Middle Node ([LC 2095](https://leetcode.com/problemset/?search=2095))<br>Palindrome Linked List ([LC 234](https://leetcode.com/problemset/?search=234))<br>Reverse Linked List II ([LC 92](https://leetcode.com/problemset/?search=92))<br>Swap Nodes in Pairs ([LC 24](https://leetcode.com/problemset/?search=24))<br>Reorder List ([LC 143](https://leetcode.com/problemset/?search=143))<br>Sort List ([LC 148](https://leetcode.com/problemset/?search=148))<br>Remove Duplicates I ([LC 83](https://leetcode.com/problemset/?search=83))<br>Remove Duplicates II ([LC 82](https://leetcode.com/problemset/?search=82))<br>Odd Even Linked List ([LC 328](https://leetcode.com/problemset/?search=328))<br>Partition List ([LC 86](https://leetcode.com/problemset/?search=86))<br>Add Two Numbers II ([LC 445](https://leetcode.com/problemset/?search=445)) |
| 🟡 Recommended | Remove Loop ([GFG](https://www.geeksforgeeks.org/search/?gq=Remove+Loop))<br>Maximum Twin Sum ([LC 2130](https://leetcode.com/problemset/?search=2130))<br>Split Linked List in Parts ([LC 725](https://leetcode.com/problemset/?search=725))<br>Reverse Doubly Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+Doubly+Linked+List))<br>Find Pairs in Sorted DLL ([GFG](https://www.geeksforgeeks.org/search/?gq=Find+Pairs+in+Sorted+DLL))<br>Remove Nodes From Linked List ([LC 2487](https://leetcode.com/problemset/?search=2487)) |
| 🟢 Advanced | LFU Cache ([LC 460](https://leetcode.com/problemset/?search=460))<br>Remove Zero Sum Consecutive Nodes ([LC 1171](https://leetcode.com/problemset/?search=1171))<br>Linked List Random Node ([LC 382](https://leetcode.com/problemset/?search=382))<br>Reverse Nodes in Even Length Groups ([LC 2074](https://leetcode.com/problemset/?search=2074)) |

## 14. Stack

Monotonic Stack is already covered under Topic 16.

### A. Stack Implementation and Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Array-Based Stack | — | Implement Stack Using Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Implement+Stack+Using+Array)) [DEFER: ALL] |
| Linked List-Based Stack | — | Implement Stack Using Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Implement+Stack+Using+Linked+List)) [DEFER: ALL] |
| Stack Using Queues | Implement Stack Using Queues ([LC 225](https://leetcode.com/problemset/?search=225)) — Topic 15 [DEFER: ALL] [REPEAT] | — |
| Queue Using Stacks | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problemset/?search=232)) — Topic 15 [CORE] [REPEAT] | — |
| Auxiliary Stack | Min Stack ([LC 155](https://leetcode.com/problemset/?search=155)) [CORE] | Max Stack ([LC 716](https://leetcode.com/problemset/?search=716)) 🔒 [DEFER: ALL] |
| Stack + Lazy Updates | — | Design a Stack With Increment Operation ([LC 1381](https://leetcode.com/problemset/?search=1381)) [DEFER: ALL] |
| Stack + Frequency Map | — | Maximum Frequency Stack ([LC 895](https://leetcode.com/problemset/?search=895)) [DEFER: ALL] |
| Multiple Stacks | — | Dinner Plate Stacks ([LC 1172](https://leetcode.com/problemset/?search=1172)) [DEFER: ALL] |

### B. Parentheses and Bracket Matching


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Bracket Matching | Valid Parentheses ([LC 20](https://leetcode.com/problemset/?search=20)) [CORE] [REPEAT] | — |
| Parentheses Depth | Maximum Nesting Depth ([LC 1614](https://leetcode.com/problemset/?search=1614)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Remove Outer Parentheses | Remove Outermost Parentheses ([LC 1021](https://leetcode.com/problemset/?search=1021)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Minimum Additions | Minimum Add to Make Parentheses Valid ([LC 921](https://leetcode.com/problemset/?search=921)) [DEFER: ALL] [REPEAT] | Minimum Insertions to Balance Parentheses ([LC 1541](https://leetcode.com/problemset/?search=1541)) [DEFER: ALL] |
| Minimum Removals | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problemset/?search=1249)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Longest Valid Sequence | — | Longest Valid Parentheses ([LC 32](https://leetcode.com/problemset/?search=32)) [ADD: Google] |
| Parentheses Scoring | — | Score of Parentheses ([LC 856](https://leetcode.com/problemset/?search=856)) [DEFER: ALL] |
| Parentheses Reversal | — | Reverse Substrings Between Each Pair of Parentheses ([LC 1190](https://leetcode.com/problemset/?search=1190)) [DEFER: ALL] |
| Wildcard Parentheses | Valid Parenthesis String ([LC 678](https://leetcode.com/problemset/?search=678)) — Topic 12 [ADD: Google] [REPEAT] | Check if a Parentheses String Can Be Valid ([LC 2116](https://leetcode.com/problemset/?search=2116)) [DEFER: ALL] |

### C. Expression Conversion and Evaluation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Infix to Postfix | — | Infix to Postfix ([GFG](https://www.geeksforgeeks.org/search/?gq=Infix+to+Postfix)) [DEFER: ALL] |
| Infix to Prefix | — | Infix to Prefix ([GFG](https://www.geeksforgeeks.org/search/?gq=Infix+to+Prefix)) [DEFER: ALL] |
| Postfix to Infix | — | Postfix to Infix ([GFG](https://www.geeksforgeeks.org/search/?gq=Postfix+to+Infix)) [DEFER: ALL] |
| Prefix to Infix | — | Prefix to Infix ([GFG](https://www.geeksforgeeks.org/search/?gq=Prefix+to+Infix)) [DEFER: ALL] |
| Prefix to Postfix | — | Prefix to Postfix ([GFG](https://www.geeksforgeeks.org/search/?gq=Prefix+to+Postfix)) [DEFER: ALL] |
| Postfix to Prefix | — | Postfix to Prefix ([GFG](https://www.geeksforgeeks.org/search/?gq=Postfix+to+Prefix)) [DEFER: ALL] |
| Postfix Evaluation | Evaluate Reverse Polish Notation ([LC 150](https://leetcode.com/problemset/?search=150)) [CORE] | — |
| Basic Arithmetic + Parentheses | — | Basic Calculator I ([LC 224](https://leetcode.com/problemset/?search=224)) [ADD: Google, Amazon, Apple, OpenAI] |
| Operator Precedence | — | Basic Calculator II ([LC 227](https://leetcode.com/problemset/?search=227)) [CORE] |
| Precedence + Parentheses | — | Basic Calculator III ([LC 772](https://leetcode.com/problemset/?search=772)) 🔒 [DEFER: ALL] |
| Boolean Expression Evaluation | — | Parsing a Boolean Expression ([LC 1106](https://leetcode.com/problemset/?search=1106)) [DEFER: ALL] |
| Nested Expression Parsing | Decode String ([LC 394](https://leetcode.com/problemset/?search=394)) [CORE] [REPEAT] | Number of Atoms ([LC 726](https://leetcode.com/problemset/?search=726)) [DEFER: ALL] |

### D. String Processing Using Stack


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Adjacent Duplicate Removal | Remove Adjacent Duplicates I ([LC 1047](https://leetcode.com/problemset/?search=1047)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| K Adjacent Duplicate Removal | Remove Adjacent Duplicates II ([LC 1209](https://leetcode.com/problemset/?search=1209)) — Topic 8 [DEFER: ALL] [REPEAT] | — |
| Conditional Character Removal | — | Make the String Great ([LC 1544](https://leetcode.com/problemset/?search=1544)) [DEFER: ALL] |
| Backspace Simulation | Backspace String Compare ([LC 844](https://leetcode.com/problemset/?search=844)) — Topic 4 [ADD: Apple, OpenAI] [REPEAT] | Removing Stars From a String ([LC 2390](https://leetcode.com/problemset/?search=2390)) [DEFER: ALL] |
| Substring Removal | — | Remove All Occurrences of a Substring ([LC 1910](https://leetcode.com/problemset/?search=1910)) [DEFER: ALL] |
| Directory Navigation | Simplify Path ([LC 71](https://leetcode.com/problemset/?search=71)) — Topic 8 [CORE] [REPEAT] | Crawler Log Folder ([LC 1598](https://leetcode.com/problemset/?search=1598)) [DEFER: ALL] |
| Greedy Character Removal | — | Maximum Score From Removing Substrings ([LC 1717](https://leetcode.com/problemset/?search=1717)) [DEFER: ALL] |

### E. Stack Simulation and Collision


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Collision Simulation | — | Asteroid Collision ([LC 735](https://leetcode.com/problemset/?search=735)) [CORE] |
| Collision + Sorting | — | Robot Collisions ([LC 2751](https://leetcode.com/problemset/?search=2751)) [DEFER: ALL] |
| Push and Pop Validation | — | Validate Stack Sequences ([LC 946](https://leetcode.com/problemset/?search=946)) [CORE] |
| Operation Simulation | — | Baseball Game ([LC 682](https://leetcode.com/problemset/?search=682)) [DEFER: ALL] |
| Stack Construction | — | Build an Array With Stack Operations ([LC 1441](https://leetcode.com/problemset/?search=1441)) [DEFER: ALL] |
| Function Call Simulation | — | Exclusive Time of Functions ([LC 636](https://leetcode.com/problemset/?search=636)) [ADD: Google, Amazon, OpenAI] |
| History Navigation | Design Browser History ([LC 1472](https://leetcode.com/problemset/?search=1472)) [DEFER: ALL] [REPEAT] | — |

### F. Stack + Recursion


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Recursive Reversal | Reverse a Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+a+Stack)) [DEFER: ALL] [REPEAT] | — |
| Recursive Insertion | Insert at Bottom ([GFG](https://www.geeksforgeeks.org/search/?gq=Insert+at+Bottom)) — Topic 18 [DEFER: ALL] | — |
| Recursive Sorting | Sort a Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Sort+a+Stack)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Recursive Deletion | Delete Middle Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Delete+Middle+Element)) — Topic 18 [DEFER: ALL] | — |

### G. Stack + Trees and Graphs


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Iterative Inorder | Inorder Traversal ([LC 94](https://leetcode.com/problemset/?search=94)) — Topic 20 [CORE] [REPEAT] | — |
| Iterative Preorder | Preorder Traversal ([LC 144](https://leetcode.com/problemset/?search=144)) — Topic 20 [CORE] [REPEAT] | — |
| Iterative Postorder | Postorder Traversal ([LC 145](https://leetcode.com/problemset/?search=145)) — Topic 20 [CORE] [REPEAT] | — |
| Lazy Traversal | BST Iterator ([LC 173](https://leetcode.com/problemset/?search=173)) — Topic 21 [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | Flatten Nested List Iterator ([LC 341](https://leetcode.com/problemset/?search=341)) [ADD: Google, Amazon, Apple, OpenAI] |
| Depth-First Search | DFS Traversal ([GFG](https://www.geeksforgeeks.org/search/?gq=DFS+Traversal)) [STUDY: ALL] | — |
| Stack-Based Ordering | Topological Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Topological+Sort)) [STUDY: ALL] | — |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Infix to Postfix ([GFG](https://www.geeksforgeeks.org/search/?gq=Infix+to+Postfix))<br>Basic Calculator I ([LC 224](https://leetcode.com/problemset/?search=224))<br>Basic Calculator II ([LC 227](https://leetcode.com/problemset/?search=227))<br>Longest Valid Parentheses ([LC 32](https://leetcode.com/problemset/?search=32))<br>Score of Parentheses ([LC 856](https://leetcode.com/problemset/?search=856))<br>Asteroid Collision ([LC 735](https://leetcode.com/problemset/?search=735))<br>Validate Stack Sequences ([LC 946](https://leetcode.com/problemset/?search=946))<br>Exclusive Time of Functions ([LC 636](https://leetcode.com/problemset/?search=636))<br>Maximum Frequency Stack ([LC 895](https://leetcode.com/problemset/?search=895)) |
| 🟡 Recommended | Design Stack With Increment Operation ([LC 1381](https://leetcode.com/problemset/?search=1381))<br>Reverse Substrings Between Parentheses ([LC 1190](https://leetcode.com/problemset/?search=1190))<br>Removing Stars From String ([LC 2390](https://leetcode.com/problemset/?search=2390))<br>Remove All Occurrences of a Substring ([LC 1910](https://leetcode.com/problemset/?search=1910))<br>Flatten Nested List Iterator ([LC 341](https://leetcode.com/problemset/?search=341))<br>Parsing a Boolean Expression ([LC 1106](https://leetcode.com/problemset/?search=1106)) |
| 🟢 Advanced | Basic Calculator III ([LC 772](https://leetcode.com/problemset/?search=772)) 🔒<br>Number of Atoms ([LC 726](https://leetcode.com/problemset/?search=726))<br>Robot Collisions ([LC 2751](https://leetcode.com/problemset/?search=2751))<br>Dinner Plate Stacks ([LC 1172](https://leetcode.com/problemset/?search=1172)) |

## 15. Queue and Deque

### A. Queue Implementation and Design


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Queue | — | Implement Queue Using Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Implement+Queue+Using+Array)) [DEFER: ALL]<br>Implement Queue Using Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Implement+Queue+Using+Linked+List)) [DEFER: ALL] |
| Queue Using Stacks | — | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problemset/?search=232)) [CORE] |
| Stack Using Queues | — | Implement Stack Using Queues ([LC 225](https://leetcode.com/problemset/?search=225)) [DEFER: ALL] |
| Circular Queue | — | Design Circular Queue ([LC 622](https://leetcode.com/problemset/?search=622)) [ADD: Google, Amazon, Apple, OpenAI] |
| Bounded Queue + Producer/Consumer Synchronization | — | Design Bounded Blocking Queue ([LC 1188](https://leetcode.com/problemset/?search=1188)) 🔒 [NEW] [ADD: Amazon, Apple, OpenAI] |
| Circular Deque | — | Design Circular Deque ([LC 641](https://leetcode.com/problemset/?search=641)) [DEFER: ALL] |
| Two Deques | — | Design Front Middle Back Queue ([LC 1670](https://leetcode.com/problemset/?search=1670)) [DEFER: ALL] |

### B. Queue Manipulation and Simulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Queue Reversal | Reverse a Stack — prerequisite ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+a+Stack+%E2%80%94+prerequisite)) [DEFER: ALL] | Queue Reversal ([GFG](https://www.geeksforgeeks.org/search/?gq=Queue+Reversal)) [DEFER: ALL]<br>Reverse First K Elements of Queue ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+First+K+Elements+of+Queue)) [DEFER: ALL] |
| Queue Interleaving | — | Interleave the First Half of Queue With Second Half ([GFG](https://www.geeksforgeeks.org/search/?gq=Interleave+the+First+Half+of+Queue+With+Second+Half)) [DEFER: ALL] |
| Circular Simulation | — | Time Needed to Buy Tickets ([LC 2073](https://leetcode.com/problemset/?search=2073)) [DEFER: ALL]<br>Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problemset/?search=1823)) [DEFER: ALL] |
| Queue + Stack Simulation | — | Number of Students Unable to Eat Lunch ([LC 1700](https://leetcode.com/problemset/?search=1700)) [DEFER: ALL] |
| Multiple Queues | — | Dota2 Senate ([LC 649](https://leetcode.com/problemset/?search=649)) [DEFER: ALL] |
| Queue + Sorting | — | Reveal Cards in Increasing Order ([LC 950](https://leetcode.com/problemset/?search=950)) [DEFER: ALL] |

### C. Queue + Data Streams


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Time-Based Window | — | Number of Recent Calls ([LC 933](https://leetcode.com/problemset/?search=933)) [CORE] |
| Fixed-Size Stream | — | Moving Average From Data Stream ([LC 346](https://leetcode.com/problemset/?search=346)) 🔒 [ADD: Apple, OpenAI] |
| Queue + Frequency Map | First Unique Character ([LC 387](https://leetcode.com/problemset/?search=387)) — prerequisite [ADD: OpenAI] [REPEAT] | First Non-Repeating Character in a Stream ([GFG](https://www.geeksforgeeks.org/search/?gq=First+Non-Repeating+Character+in+a+Stream)) [DEFER: ALL] |
| Time-Based Counting | — | Design Hit Counter ([LC 362](https://leetcode.com/problemset/?search=362)) 🔒 [ADD: Amazon, OpenAI] |
| Stream Matching | — | Find Consecutive Integers From a Data Stream ([LC 2526](https://leetcode.com/problemset/?search=2526)) [DEFER: ALL] |

### D. Deque + Sliding Window


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| First Qualifying Element | — | First Negative Integer in Every Window of Size K ([GFG](https://www.geeksforgeeks.org/search/?gq=First+Negative+Integer+in+Every+Window+of+Size+K)) [DEFER: ALL] |
| Maximum in Window | Sliding Window Maximum ([LC 239](https://leetcode.com/problemset/?search=239)) — Topic 9 [CORE] [REPEAT] | — |
| Minimum and Maximum Tracking | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problemset/?search=1438)) — Topic 9 [ADD: Google] [REPEAT] | Continuous Subarrays ([LC 2762](https://leetcode.com/problemset/?search=2762)) [DEFER: ALL] |
| Prefix Sum + Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problemset/?search=862)) — Topic 7 [ADD: Google] [REPEAT] | — |

### E. Queue + BFS

These are already present in your Tree and Graph collections.


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Level-Order Traversal | Binary Tree Level Order Traversal ([LC 102](https://leetcode.com/problemset/?search=102)) [CORE] | — |
| Zigzag BFS | Binary Tree Zigzag Level Order Traversal ([LC 103](https://leetcode.com/problemset/?search=103)) [ADD: Google] | — |
| Multi-Source BFS | Rotting Oranges ([LC 994](https://leetcode.com/problemset/?search=994)) [CORE]<br>01 Matrix ([LC 542](https://leetcode.com/problemset/?search=542)) [CORE] | — |
| Shortest Path BFS | Word Ladder ([LC 127](https://leetcode.com/problemset/?search=127)) [CORE]<br>Shortest Path in Binary Matrix ([LC 1091](https://leetcode.com/problemset/?search=1091)) [CORE] | — |
| Topological BFS | Course Schedule I ([LC 207](https://leetcode.com/problemset/?search=207)) [CORE]<br>Course Schedule II ([LC 210](https://leetcode.com/problemset/?search=210)) [CORE] | — |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problemset/?search=232))<br>Implement Stack Using Queues ([LC 225](https://leetcode.com/problemset/?search=225))<br>Design Circular Queue ([LC 622](https://leetcode.com/problemset/?search=622))<br>Design Circular Deque ([LC 641](https://leetcode.com/problemset/?search=641))<br>Number of Recent Calls ([LC 933](https://leetcode.com/problemset/?search=933))<br>First Non-Repeating Character in a Stream ([GFG](https://www.geeksforgeeks.org/search/?gq=First+Non-Repeating+Character+in+a+Stream))<br>First Negative Integer in Every Window ([GFG](https://www.geeksforgeeks.org/search/?gq=First+Negative+Integer+in+Every+Window)) |
| 🟡 Recommended | Reverse First K Elements ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+First+K+Elements))<br>Design Front Middle Back Queue ([LC 1670](https://leetcode.com/problemset/?search=1670))<br>Dota2 Senate ([LC 649](https://leetcode.com/problemset/?search=649))<br>Reveal Cards in Increasing Order ([LC 950](https://leetcode.com/problemset/?search=950))<br>Continuous Subarrays ([LC 2762](https://leetcode.com/problemset/?search=2762)) |
| 🟢 Optional | Time Needed to Buy Tickets ([LC 2073](https://leetcode.com/problemset/?search=2073))<br>Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problemset/?search=1823))<br>Number of Students Unable to Eat Lunch ([LC 1700](https://leetcode.com/problemset/?search=1700)) |

## 16. Monotonic Stack and Queue

### A. Monotonic Stack — Nearest Greater and Smaller


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Next Greater Element | Next Greater Element I ([LC 496](https://leetcode.com/problemset/?search=496)) [DEFER: ALL] | Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problemset/?search=1019)) [DEFER: ALL] |
| Next Smaller Element | Next Smaller Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Next+Smaller+Element)) [DEFER: ALL] | Final Prices With a Special Discount ([LC 1475](https://leetcode.com/problemset/?search=1475)) [DEFER: ALL] |
| Previous Greater Element | — | Previous Greater Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Previous+Greater+Element)) [DEFER: ALL] |
| Previous Smaller Element | — | Smaller on Left ([GFG](https://www.geeksforgeeks.org/search/?gq=Smaller+on+Left)) [DEFER: ALL] |
| Circular Traversal | Next Greater Element II ([LC 503](https://leetcode.com/problemset/?search=503)) [ADD: Amazon, Apple] | — |
| Distance to Next Greater | Daily Temperatures ([LC 739](https://leetcode.com/problemset/?search=739)) [CORE] | — |
| Distance to Previous Greater | — | Stock Span Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=Stock+Span+Problem)) [DEFER: ALL]<br>Online Stock Span ([LC 901](https://leetcode.com/problemset/?search=901)) [ADD: Google] |
| Second Greater Element | — | Next Greater Element IV ([LC 2454](https://leetcode.com/problemset/?search=2454)) [DEFER: ALL] |

### B. Monotonic Stack — Boundary and Contribution


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Previous and Next Smaller Boundaries | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problemset/?search=84)) [CORE] [REPEAT] | Maximum Subarray Min-Product ([LC 1856](https://leetcode.com/problemset/?search=1856)) [DEFER: ALL] |
| Histogram Conversion | Maximal Rectangle ([LC 85](https://leetcode.com/problemset/?search=85)) [ADD: Google] [REPEAT] | Count Submatrices With All Ones ([LC 1504](https://leetcode.com/problemset/?search=1504)) [DEFER: ALL] |
| Boundary-Based Water Calculation | Trapping Rain Water ([LC 42](https://leetcode.com/problemset/?search=42)) [CORE] [REPEAT] | — |
| Minimum Contribution | — | Sum of Subarray Minimums ([LC 907](https://leetcode.com/problemset/?search=907)) [ADD: Google, Amazon] |
| Maximum and Minimum Contribution | — | Sum of Subarray Ranges ([LC 2104](https://leetcode.com/problemset/?search=2104)) [DEFER: ALL] |
| Visibility Counting | — | Number of Visible People in a Queue ([LC 1944](https://leetcode.com/problemset/?search=1944)) [DEFER: ALL] |

### C. Monotonic Stack — Greedy Removal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Remove K Elements | Remove K Digits ([LC 402](https://leetcode.com/problemset/?search=402)) [CORE] | Find the Most Competitive Subsequence ([LC 1673](https://leetcode.com/problemset/?search=1673)) [DEFER: ALL] |
| Lexicographically Smallest Unique String | — | Remove Duplicate Letters ([LC 316](https://leetcode.com/problemset/?search=316)) [ADD: Google]<br>Smallest Subsequence of Distinct Characters ([LC 1081](https://leetcode.com/problemset/?search=1081)) [DEFER: ALL] |
| Pattern Detection | — | 132 Pattern ([LC 456](https://leetcode.com/problemset/?search=456)) [ADD: Google] |
| Maximum Width | — | Maximum Width Ramp ([LC 962](https://leetcode.com/problemset/?search=962)) [DEFER: ALL] |

### D. Monotonic Queue — Deque


| Pattern | Already Listed in Earlier Topics | Missing Problems |
| --- | --- | --- |
| Decreasing Deque — Window Maximum | Sliding Window Maximum ([LC 239](https://leetcode.com/problemset/?search=239)) [CORE] [REPEAT] | — |
| Increasing Deque — Window Minimum | — | Minimum of Every Window of Size K ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+of+Every+Window+of+Size+K)) — related exercise [DEFER: ALL] |
| Two Deques — Minimum and Maximum | Longest Continuous Subarray With Absolute Difference ≤ Limit ([LC 1438](https://leetcode.com/problemset/?search=1438)) [ADD: Google] [REPEAT]<br>Continuous Subarrays ([LC 2762](https://leetcode.com/problemset/?search=2762)) [DEFER: ALL] [REPEAT] | — |
| Prefix Sum + Increasing Deque | Shortest Subarray With Sum at Least K ([LC 862](https://leetcode.com/problemset/?search=862)) [ADD: Google] [REPEAT] | — |
| Dynamic Programming + Deque | — | Jump Game VI ([LC 1696](https://leetcode.com/problemset/?search=1696)) [ADD: Google]<br>Constrained Subsequence Sum ([LC 1425](https://leetcode.com/problemset/?search=1425)) [DEFER: ALL] |
| Equation Optimization | — | Max Value of Equation ([LC 1499](https://leetcode.com/problemset/?search=1499)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Previous Greater Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Previous+Greater+Element))<br>Previous Smaller Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Previous+Smaller+Element))<br>Online Stock Span ([LC 901](https://leetcode.com/problemset/?search=901))<br>Sum of Subarray Minimums ([LC 907](https://leetcode.com/problemset/?search=907))<br>Sum of Subarray Ranges ([LC 2104](https://leetcode.com/problemset/?search=2104))<br>Remove Duplicate Letters ([LC 316](https://leetcode.com/problemset/?search=316))<br>132 Pattern ([LC 456](https://leetcode.com/problemset/?search=456)) |
| 🟡 Recommended | Final Prices With Discount ([LC 1475](https://leetcode.com/problemset/?search=1475))<br>Next Greater Node in Linked List ([LC 1019](https://leetcode.com/problemset/?search=1019))<br>Most Competitive Subsequence ([LC 1673](https://leetcode.com/problemset/?search=1673))<br>Maximum Width Ramp ([LC 962](https://leetcode.com/problemset/?search=962))<br>Jump Game VI ([LC 1696](https://leetcode.com/problemset/?search=1696)) |
| 🟢 Advanced | Second Greater Element ([LC 2454](https://leetcode.com/problemset/?search=2454))<br>Maximum Subarray Min-Product ([LC 1856](https://leetcode.com/problemset/?search=1856))<br>Constrained Subsequence Sum ([LC 1425](https://leetcode.com/problemset/?search=1425))<br>Max Value of Equation ([LC 1499](https://leetcode.com/problemset/?search=1499)) |

Note: LC 316 and LC 1081 are equivalent problems. Solving either one is sufficient.

## 17. Heap and Priority Queue

### A. Heap Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Min Heap | Min Heap Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=Min+Heap+Implementation)) [STUDY: ALL] [REPEAT] | — |
| Max Heap | Max Heap Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=Max+Heap+Implementation)) [DEFER: ALL] [REPEAT] | — |
| Heap Construction | — | Convert Min Heap to Max Heap ([GFG](https://www.geeksforgeeks.org/search/?gq=Convert+Min+Heap+to+Max+Heap)) [DEFER: ALL] |
| Heap Sorting | Heap Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Heap+Sort)) — Topic 2 [DEFER: ALL] [REPEAT] | — |
| Heap Validation | — | Is Binary Tree Heap ([GFG](https://www.geeksforgeeks.org/search/?gq=Is+Binary+Tree+Heap)) [DEFER: ALL] |

### B. Top K Elements


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Kth Largest — Min Heap | Kth Largest Element ([LC 215](https://leetcode.com/problemset/?search=215)) [CORE] [REPEAT] | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problemset/?search=703)) [DEFER: ALL] |
| Kth Smallest — Max Heap | Kth Smallest Element ([GFG](https://www.geeksforgeeks.org/search/?gq=Kth+Smallest+Element)) [DEFER: ALL] | Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problemset/?search=378)) — Topic 19 [ADD: Google] [REPEAT] |
| Top K Frequency | Top K Frequent Elements ([LC 347](https://leetcode.com/problemset/?search=347)) [CORE] [REPEAT] | Top K Frequent Words ([LC 692](https://leetcode.com/problemset/?search=692)) — Topic 6 [ADD: Amazon] [REPEAT] |
| K Closest Elements | — | K Closest Points to Origin ([LC 973](https://leetcode.com/problemset/?search=973)) [CORE]<br>Find K Closest Elements ([LC 658](https://leetcode.com/problemset/?search=658)) [DEFER: ALL] |
| Kth Largest Numeric String | — | Find the Kth Largest Integer in the Array ([LC 1985](https://leetcode.com/problemset/?search=1985)) [DEFER: ALL] |
| Nearly Sorted Array | — | Nearly Sorted ([GFG](https://www.geeksforgeeks.org/search/?gq=Nearly+Sorted)) [DEFER: ALL] |

### C. K-Way Merge


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge K Sorted Arrays | Merge K Sorted Arrays ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+K+Sorted+Arrays)) [DEFER: ALL] [REPEAT] | — |
| Merge K Sorted Lists | Merge K Sorted Lists ([LC 23](https://leetcode.com/problemset/?search=23)) [CORE] | — |
| K Smallest Combinations | — | Find K Pairs With Smallest Sums ([LC 373](https://leetcode.com/problemset/?search=373)) [ADD: Google] |
| Range Covering K Lists | — | Smallest Range Covering Elements From K Lists ([LC 632](https://leetcode.com/problemset/?search=632)) [ADD: Google] |
| Multiple Sorted Sequences | — | Ugly Number II ([LC 264](https://leetcode.com/problemset/?search=264)) [DEFER: ALL]<br>Super Ugly Number ([LC 313](https://leetcode.com/problemset/?search=313)) [DEFER: ALL] |

### D. Two Heaps


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Running Median | Find Median From Data Stream ([LC 295](https://leetcode.com/problemset/?search=295)) [CORE] [REPEAT] | — |
| Sliding Median | — | Sliding Window Median ([LC 480](https://leetcode.com/problemset/?search=480)) — Topic 9 [ADD: Google] [REPEAT] |
| Capital Maximization | — | IPO ([LC 502](https://leetcode.com/problemset/?search=502)) [ADD: Google] |
| Resource Allocation | Meeting Rooms II ([LC 253](https://leetcode.com/problemset/?search=253)) 🔒 [CORE] [REPEAT] | Meeting Rooms III ([LC 2402](https://leetcode.com/problemset/?search=2402)) — Topic 11 [ADD: Amazon] [REPEAT] |
| Worker Selection | — | Total Cost to Hire K Workers ([LC 2462](https://leetcode.com/problemset/?search=2462)) [DEFER: ALL] |

### E. Greedy + Heap


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Merge Cost | Connect N Ropes ([GFG](https://www.geeksforgeeks.org/search/?gq=Connect+N+Ropes)) [DEFER: ALL] | Minimum Cost to Connect Sticks ([LC 1167](https://leetcode.com/problemset/?search=1167)) 🔒 — equivalent [ADD: Amazon] |
| Repeated Maximum Extraction | — | Last Stone Weight ([LC 1046](https://leetcode.com/problemset/?search=1046)) [ADD: Amazon]<br>Take Gifts From the Richest Pile ([LC 2558](https://leetcode.com/problemset/?search=2558)) [DEFER: ALL] |
| Repeated Value Optimization | — | Remove Stones to Minimize the Total ([LC 1962](https://leetcode.com/problemset/?search=1962)) [DEFER: ALL]<br>Maximum Average Pass Ratio ([LC 1792](https://leetcode.com/problemset/?search=1792)) [DEFER: ALL] |
| Minimum Refueling | — | Minimum Number of Refueling Stops ([LC 871](https://leetcode.com/problemset/?search=871)) [ADD: Google] |
| Limited Resources | — | Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problemset/?search=1642)) [ADD: Amazon] |
| Maximum Subsequence Score | — | Maximum Subsequence Score ([LC 2542](https://leetcode.com/problemset/?search=2542)) [DEFER: ALL]<br>Maximum Performance of a Team ([LC 1383](https://leetcode.com/problemset/?search=1383)) [DEFER: ALL] |

### F. Frequency + Heap + Scheduling


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Frequency-Based Rearrangement | Sort Characters by Frequency ([LC 451](https://leetcode.com/problemset/?search=451)) — Topic 2 [DEFER: ALL] [REPEAT] | Reorganize String ([LC 767](https://leetcode.com/problemset/?search=767)) [ADD: Google, Amazon, OpenAI] |
| Character Frequency Constraints | — | Longest Happy String ([LC 1405](https://leetcode.com/problemset/?search=1405)) [DEFER: ALL] |
| Cooldown Scheduling | — | Task Scheduler ([LC 621](https://leetcode.com/problemset/?search=621)) [CORE]<br>Rearrange String K Distance Apart ([LC 358](https://leetcode.com/problemset/?search=358)) 🔒 [DEFER: ALL] |
| CPU Scheduling | — | Single-Threaded CPU ([LC 1834](https://leetcode.com/problemset/?search=1834)) [ADD: Amazon, OpenAI] |
| Deadline Scheduling | — | Course Schedule III ([LC 630](https://leetcode.com/problemset/?search=630)) [DEFER: ALL] |
| Event Scheduling | — | Maximum Number of Events That Can Be Attended ([LC 1353](https://leetcode.com/problemset/?search=1353)) — Topic 11 [DEFER: ALL] [REPEAT] |

### G. Heap + Graphs


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Dijkstra's Algorithm | Dijkstra ([GFG](https://www.geeksforgeeks.org/search/?gq=Dijkstra)) [STUDY: ALL]<br>Network Delay Time ([LC 743](https://leetcode.com/problemset/?search=743)) [CORE] | — |
| Minimum Effort Path | Path With Minimum Effort ([LC 1631](https://leetcode.com/problemset/?search=1631)) [ADD: Google] | Swim in Rising Water ([LC 778](https://leetcode.com/problemset/?search=778)) [ADD: Google] |
| Minimum Spanning Tree | Prim's Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Prim%27s+Algorithm)) [STUDY: Google] | — |
| Multi-Source Priority BFS | — | Trapping Rain Water II ([LC 407](https://leetcode.com/problemset/?search=407)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problemset/?search=703))<br>K Closest Points to Origin ([LC 973](https://leetcode.com/problemset/?search=973))<br>Find K Pairs With Smallest Sums ([LC 373](https://leetcode.com/problemset/?search=373))<br>Last Stone Weight ([LC 1046](https://leetcode.com/problemset/?search=1046))<br>Reorganize String ([LC 767](https://leetcode.com/problemset/?search=767))<br>Task Scheduler ([LC 621](https://leetcode.com/problemset/?search=621))<br>Furthest Building You Can Reach ([LC 1642](https://leetcode.com/problemset/?search=1642))<br>IPO ([LC 502](https://leetcode.com/problemset/?search=502)) |
| 🟡 Recommended | Find K Closest Elements ([LC 658](https://leetcode.com/problemset/?search=658))<br>Nearly Sorted Array ([GFG](https://www.geeksforgeeks.org/search/?gq=Nearly+Sorted+Array))<br>Longest Happy String ([LC 1405](https://leetcode.com/problemset/?search=1405))<br>Single-Threaded CPU ([LC 1834](https://leetcode.com/problemset/?search=1834))<br>Course Schedule III ([LC 630](https://leetcode.com/problemset/?search=630))<br>Minimum Refueling Stops ([LC 871](https://leetcode.com/problemset/?search=871)) |
| 🟢 Advanced | Smallest Range Covering K Lists ([LC 632](https://leetcode.com/problemset/?search=632))<br>Sliding Window Median ([LC 480](https://leetcode.com/problemset/?search=480))<br>Maximum Performance of a Team ([LC 1383](https://leetcode.com/problemset/?search=1383))<br>Trapping Rain Water II ([LC 407](https://leetcode.com/problemset/?search=407)) |

## 18. Recursion

### A. Recursion Fundamentals


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Recursion | — | Print 1 to N ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+1+to+N)) [DEFER: ALL] |
| Reverse Recursion | — | Print N to 1 ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+N+to+1)) [DEFER: ALL] |
| Parameterized Recursion | — | Sum of First N Numbers ([GFG](https://www.geeksforgeeks.org/search/?gq=Sum+of+First+N+Numbers)) [DEFER: ALL] |
| Functional Recursion | — | Factorial of a Number ([GFG](https://www.geeksforgeeks.org/search/?gq=Factorial+of+a+Number)) [DEFER: ALL] |
| Multiple Recursive Calls | — | Fibonacci Number ([LC 509](https://leetcode.com/problemset/?search=509)) [DEFER: ALL]<br>Nth Tribonacci Number ([LC 1137](https://leetcode.com/problemset/?search=1137)) [DEFER: ALL] |
| Recursion on Digits | — | Sum of Digits ([GFG](https://www.geeksforgeeks.org/search/?gq=Sum+of+Digits)) [DEFER: ALL]<br>Power of Three ([LC 326](https://leetcode.com/problemset/?search=326)) [DEFER: ALL] |

### B. Recursion on Arrays and Strings


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Inward Recursion | Reverse String ([LC 344](https://leetcode.com/problemset/?search=344)) — Topic 8 [DEFER: ALL] [REPEAT] | Reverse an Array Using Recursion ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+an+Array+Using+Recursion)) [DEFER: ALL] |
| Palindrome Recursion | Valid Palindrome ([LC 125](https://leetcode.com/problemset/?search=125)) — Topic 8 [CORE] [REPEAT] | — |
| Recursive String Construction | Count and Say ([LC 38](https://leetcode.com/problemset/?search=38)) [DEFER: ALL] [REPEAT] | — |
| Nested Recursion | Decode String ([LC 394](https://leetcode.com/problemset/?search=394)) [CORE] [REPEAT] | — |
| Recursive String Transformation | — | Kth Symbol in Grammar ([LC 779](https://leetcode.com/problemset/?search=779)) [DEFER: ALL] |
| Recursive Elimination | — | Find the Winner of the Circular Game ([LC 1823](https://leetcode.com/problemset/?search=1823)) — Topic 15 [DEFER: ALL] [REPEAT] |

### C. Divide and Conquer


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Exponentiation | Pow(x, n) ([LC 50](https://leetcode.com/problemset/?search=50)) [CORE] [REPEAT] | Count Good Numbers ([LC 1922](https://leetcode.com/problemset/?search=1922)) [DEFER: ALL] |
| Recursive Binary Search | Binary Search ([LC 704](https://leetcode.com/problemset/?search=704)) — Topic 10 [CORE] [REPEAT] | — |
| Divide and Merge | Merge Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Merge+Sort)) [STUDY: ALL] [REPEAT] | — |
| Divide and Partition | Quick Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Quick+Sort)) [STUDY: ALL] [REPEAT] | — |
| Divide and Count | Count Inversions ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Inversions)) [STUDY: Google] [REPEAT]<br>Reverse Pairs ([LC 493](https://leetcode.com/problemset/?search=493)) — Topic 2 [ADD: Google] [REPEAT] | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problemset/?search=315)) [ADD: Google] |
| Divide and Evaluate | — | Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problemset/?search=241)) [DEFER: ALL] |
| Divide and Conquer on Matrix | — | Construct Quad Tree ([LC 427](https://leetcode.com/problemset/?search=427)) [DEFER: ALL] |

### D. Pick and Not Pick — Subsequences


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate All Subsequences | Subsets ([LC 78](https://leetcode.com/problemset/?search=78)) [CORE] [REPEAT] | — |
| Generate Unique Subsequences | Subsets II ([LC 90](https://leetcode.com/problemset/?search=90)) [ADD: Google] | — |
| Generate All Subset Sums | — | Subset Sums ([GFG](https://www.geeksforgeeks.org/search/?gq=Subset+Sums)) [DEFER: ALL] |
| Check Existence of Target Sum | Subset Sum Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=Subset+Sum+Problem)) — DP collection [DEFER: ALL] | — |
| Count Subsequences With Sum K | Perfect Sum Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=Perfect+Sum+Problem)) — DP collection [DEFER: ALL] | — |
| Generate Combinations With Sum K | Combination Sum ([LC 39](https://leetcode.com/problemset/?search=39)) [CORE] | — |
| Single-Use Elements | Combination Sum II ([LC 40](https://leetcode.com/problemset/?search=40)) [CORE] | — |
| Fixed Number of Elements | Combination Sum III ([LC 216](https://leetcode.com/problemset/?search=216)) [DEFER: ALL] | Combinations ([LC 77](https://leetcode.com/problemset/?search=77)) [DEFER: ALL] |
| Positive and Negative Choices | Target Sum ([LC 494](https://leetcode.com/problemset/?search=494)) — DP collection [ADD: Google] | — |
| Character-Based Choices | — | Letter Case Permutation ([LC 784](https://leetcode.com/problemset/?search=784)) [DEFER: ALL] |

### E. Recursion on Stack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Remove and Reinsert | Reverse a Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Reverse+a+Stack)) [DEFER: ALL] | Insert an Element at the Bottom of Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Insert+an+Element+at+the+Bottom+of+Stack)) [DEFER: ALL] |
| Recursive Sorted Insertion | — | Sort a Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Sort+a+Stack)) [DEFER: ALL] |
| Recursive Deletion | — | Delete Middle Element of Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Delete+Middle+Element+of+Stack)) [DEFER: ALL] |
| Recursive Transfer | Tower of Hanoi ([GFG](https://www.geeksforgeeks.org/search/?gq=Tower+of+Hanoi)) [DEFER: ALL] | — |

### F. Recursion on Linked Lists


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Recursive Reversal | Reverse Linked List ([LC 206](https://leetcode.com/problemset/?search=206)) [CORE] | Reverse Linked List II ([LC 92](https://leetcode.com/problemset/?search=92)) [CORE] |
| Recursive Merging | Merge Two Sorted Lists ([LC 21](https://leetcode.com/problemset/?search=21)) [CORE] [REPEAT] | — |
| Recursive Pair Manipulation | — | Swap Nodes in Pairs ([LC 24](https://leetcode.com/problemset/?search=24)) [ADD: Amazon, Apple, OpenAI] |
| Recursive Group Manipulation | Reverse Nodes in K-Group ([LC 25](https://leetcode.com/problemset/?search=25)) [ADD: Google, Amazon, Apple, OpenAI] | — |
| Recursive Flattening | Flatten Multilevel Doubly Linked List ([LC 430](https://leetcode.com/problemset/?search=430)) [DEFER: ALL] | — |
| Recursive Filtering | — | Remove Linked List Elements ([LC 203](https://leetcode.com/problemset/?search=203)) [DEFER: ALL] |

### G. Recursion to Memoization


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Single or Double Step | Frog Jump ([GFG](https://www.geeksforgeeks.org/search/?gq=Frog+Jump)) [DEFER: ALL] | Climbing Stairs ([LC 70](https://leetcode.com/problemset/?search=70)) [CORE] |
| Pick or Skip | House Robber I ([LC 198](https://leetcode.com/problemset/?search=198)) [CORE] | — |
| Multiple Choices | Coin Change ([LC 322](https://leetcode.com/problemset/?search=322)) [CORE] | — |
| Grid Recursion | Unique Paths I ([LC 62](https://leetcode.com/problemset/?search=62)) [CORE] [REPEAT]<br>Unique Paths II ([LC 63](https://leetcode.com/problemset/?search=63)) [DEFER: ALL] [REPEAT] | — |
| String Recursion | Decode Ways ([LC 91](https://leetcode.com/problemset/?search=91)) [CORE]<br>Regular Expression Matching ([LC 10](https://leetcode.com/problemset/?search=10)) [ADD: Google] | Wildcard Matching ([LC 44](https://leetcode.com/problemset/?search=44)) [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Fibonacci Number ([LC 509](https://leetcode.com/problemset/?search=509))<br>Count Good Numbers ([LC 1922](https://leetcode.com/problemset/?search=1922))<br>Subset Sums ([GFG](https://www.geeksforgeeks.org/search/?gq=Subset+Sums))<br>Combinations ([LC 77](https://leetcode.com/problemset/?search=77))<br>Sort a Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Sort+a+Stack))<br>Delete Middle Element of Stack ([GFG](https://www.geeksforgeeks.org/search/?gq=Delete+Middle+Element+of+Stack))<br>Swap Nodes in Pairs ([LC 24](https://leetcode.com/problemset/?search=24))<br>Climbing Stairs ([LC 70](https://leetcode.com/problemset/?search=70)) |
| 🟡 Recommended | Kth Symbol in Grammar ([LC 779](https://leetcode.com/problemset/?search=779))<br>Letter Case Permutation ([LC 784](https://leetcode.com/problemset/?search=784))<br>Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problemset/?search=241))<br>Reverse Linked List II ([LC 92](https://leetcode.com/problemset/?search=92)) |
| 🟢 Advanced | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problemset/?search=315))<br>Construct Quad Tree ([LC 427](https://leetcode.com/problemset/?search=427))<br>Wildcard Matching ([LC 44](https://leetcode.com/problemset/?search=44)) |

## 19. Matrix

### A. Matrix Traversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row-wise Traversal | Row-wise Zigzag Traversal ([GFG](https://www.geeksforgeeks.org/search/?gq=Row-wise+Zigzag+Traversal)) [DEFER: ALL] | — |
| Diagonal Traversal | JPEG-Style Zigzag Traversal ([LC 498](https://leetcode.com/problemset/?search=498)) [DEFER: ALL] | Diagonal Traverse II ([LC 1424](https://leetcode.com/problemset/?search=1424)) [DEFER: ALL] |
| Spiral Traversal | Spiral Matrix ([LC 54](https://leetcode.com/problemset/?search=54)) [CORE] | Spiral Matrix II ([LC 59](https://leetcode.com/problemset/?search=59)) [ADD: Apple]<br>Spiral Matrix III ([LC 885](https://leetcode.com/problemset/?search=885)) [DEFER: ALL]<br>Spiral Matrix IV ([LC 2326](https://leetcode.com/problemset/?search=2326)) [DEFER: ALL] |
| Diagonal Properties | — | Matrix Diagonal Sum ([LC 1572](https://leetcode.com/problemset/?search=1572)) [DEFER: ALL]<br>Toeplitz Matrix ([LC 766](https://leetcode.com/problemset/?search=766)) [DEFER: ALL] |
| Layer-by-Layer Traversal | — | Rotate Array Layers ([LC 1914](https://leetcode.com/problemset/?search=1914)) [DEFER: ALL] |

### B. Matrix Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Transpose | — | Transpose Matrix ([LC 867](https://leetcode.com/problemset/?search=867)) [DEFER: ALL] |
| Matrix Rotation | Rotate 90° Clockwise ([LC 48](https://leetcode.com/problemset/?search=48)) [CORE]<br>Rotate 90° Counterclockwise ([GFG](https://www.geeksforgeeks.org/search/?gq=Rotate+90%C2%B0+Counterclockwise)) [DEFER: ALL]<br>Rotate 180° ([GFG](https://www.geeksforgeeks.org/search/?gq=Rotate+180%C2%B0)) [DEFER: ALL] | Determine Whether Matrix Can Be Obtained by Rotation ([LC 1886](https://leetcode.com/problemset/?search=1886)) [DEFER: ALL] |
| Matrix Reshaping | — | Reshape the Matrix ([LC 566](https://leetcode.com/problemset/?search=566)) [DEFER: ALL] |
| In-place Marking | Set Matrix Zeroes ([LC 73](https://leetcode.com/problemset/?search=73)) [CORE] | Game of Life ([LC 289](https://leetcode.com/problemset/?search=289)) [ADD: Google, Apple] |
| Matrix Flipping | — | Flipping an Image ([LC 832](https://leetcode.com/problemset/?search=832)) [DEFER: ALL]<br>Score After Flipping Matrix ([LC 861](https://leetcode.com/problemset/?search=861)) [DEFER: ALL] |
| Matrix Multiplication | — | Sparse Matrix Multiplication ([LC 311](https://leetcode.com/problemset/?search=311)) 🔒 [DEFER: ALL] |

### C. Matrix Searching


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Flattened Binary Search | Search a 2D Matrix ([LC 74](https://leetcode.com/problemset/?search=74)) [CORE] | — |
| Staircase Search | Search a 2D Matrix II ([LC 240](https://leetcode.com/problemset/?search=240)) [ADD: Google, Amazon] | Count Negative Numbers in a Sorted Matrix ([LC 1351](https://leetcode.com/problemset/?search=1351)) [DEFER: ALL] |
| Row-wise Binary Search | — | Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/search/?gq=Row+With+Maximum+1s)) [DEFER: ALL] |
| Binary Search on Answers | — | Matrix Median ([GFG](https://www.geeksforgeeks.org/search/?gq=Matrix+Median)) [DEFER: ALL]<br>Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problemset/?search=378)) [ADD: Google] |
| Peak Finding | Find Peak Element ([LC 162](https://leetcode.com/problemset/?search=162)) — prerequisite [ADD: Google, Amazon, Apple] | Find a Peak Element II ([LC 1901](https://leetcode.com/problemset/?search=1901)) [DEFER: ALL] |

### D. Matrix + Hashing


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row and Column Validation | Valid Sudoku ([LC 36](https://leetcode.com/problemset/?search=36)) — Topic 6 [DEFER: ALL] [REPEAT] | Check if Every Row and Column Contains All Numbers ([LC 2133](https://leetcode.com/problemset/?search=2133)) [DEFER: ALL] |
| Row and Column Matching | Equal Row and Column Pairs ([LC 2352](https://leetcode.com/problemset/?search=2352)) — Topic 6 [DEFER: ALL] [REPEAT] | — |
| Row and Column Frequency | — | Special Positions in a Binary Matrix ([LC 1582](https://leetcode.com/problemset/?search=1582)) [DEFER: ALL] |

### E. Matrix + Prefix Sum


| Pattern | Existing Problems (Topic 7) | Missing Problems |
| --- | --- | --- |
| 2D Prefix Sum | Range Sum Query 2D ([LC 304](https://leetcode.com/problemset/?search=304)) [ADD: Google, OpenAI] [REPEAT] | — |
| Matrix Range Sum | Matrix Block Sum ([LC 1314](https://leetcode.com/problemset/?search=1314)) [DEFER: ALL] [REPEAT] | — |
| 2D Prefix Sum + HashMap | Number of Submatrices That Sum to Target ([LC 1074](https://leetcode.com/problemset/?search=1074)) [ADD: Google] [REPEAT] | — |
| 2D Difference Array | — | Increment Submatrices by One ([LC 2536](https://leetcode.com/problemset/?search=2536)) [DEFER: ALL] |

### F. Matrix + Dynamic Programming and Stack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Grid Path Counting | Unique Paths I ([LC 62](https://leetcode.com/problemset/?search=62)) [CORE]<br>Unique Paths II ([LC 63](https://leetcode.com/problemset/?search=63)) [DEFER: ALL] | Minimum Path Sum ([LC 64](https://leetcode.com/problemset/?search=64)) [CORE] |
| Square Formation | Count Square Submatrices With All Ones ([LC 1277](https://leetcode.com/problemset/?search=1277)) [DEFER: ALL] | Maximal Square ([LC 221](https://leetcode.com/problemset/?search=221)) [ADD: Google] |
| Histogram Conversion | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problemset/?search=84)) [CORE]<br>Maximal Rectangle ([LC 85](https://leetcode.com/problemset/?search=85)) [ADD: Google] | — |
| Grid Path Optimization | — | Minimum Falling Path Sum ([LC 931](https://leetcode.com/problemset/?search=931)) [DEFER: ALL]<br>Triangle ([LC 120](https://leetcode.com/problemset/?search=120)) [DEFER: ALL] |

Recommended priority


| Priority | Missing Problems |
| --- | --- |
| 🔴 Must do | Transpose Matrix ([LC 867](https://leetcode.com/problemset/?search=867))<br>Spiral Matrix II ([LC 59](https://leetcode.com/problemset/?search=59))<br>Game of Life ([LC 289](https://leetcode.com/problemset/?search=289))<br>Row With Maximum 1s ([GFG](https://www.geeksforgeeks.org/search/?gq=Row+With+Maximum+1s))<br>Matrix Median ([GFG](https://www.geeksforgeeks.org/search/?gq=Matrix+Median))<br>Kth Smallest Element in a Sorted Matrix ([LC 378](https://leetcode.com/problemset/?search=378))<br>Find a Peak Element II ([LC 1901](https://leetcode.com/problemset/?search=1901)) |
| 🟡 Recommended | Toeplitz Matrix ([LC 766](https://leetcode.com/problemset/?search=766))<br>Diagonal Traverse II ([LC 1424](https://leetcode.com/problemset/?search=1424))<br>Count Negative Numbers ([LC 1351](https://leetcode.com/problemset/?search=1351))<br>Determine Matrix Rotation ([LC 1886](https://leetcode.com/problemset/?search=1886))<br>Increment Submatrices by One ([LC 2536](https://leetcode.com/problemset/?search=2536)) |
| 🔵 Cover under DP | Minimum Path Sum ([LC 64](https://leetcode.com/problemset/?search=64))<br>Maximal Square ([LC 221](https://leetcode.com/problemset/?search=221))<br>Minimum Falling Path Sum ([LC 931](https://leetcode.com/problemset/?search=931))<br>Triangle ([LC 120](https://leetcode.com/problemset/?search=120)) |

Matrix problems involving BFS, DFS, islands and shortest paths will be covered under Graphs.

## 20. Binary Tree

### A. Tree Traversals — DFS and BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Inorder DFS | Morris Inorder Traversal ([LC 94](https://leetcode.com/problemset/?search=94)) [CORE] | Recursive and Iterative Inorder ([LC 94](https://leetcode.com/problemset/?search=94)) [CORE] [REPEAT] |
| Preorder DFS | — | Preorder Traversal ([LC 144](https://leetcode.com/problemset/?search=144)) [CORE] |
| Postorder DFS | — | Postorder Traversal ([LC 145](https://leetcode.com/problemset/?search=145)) [CORE] |
| Level Order BFS | Level Order Traversal ([LC 102](https://leetcode.com/problemset/?search=102)) [CORE] [REPEAT] | Level Order Traversal II ([LC 107](https://leetcode.com/problemset/?search=107)) [DEFER: ALL] |
| Alternating BFS | Zigzag Level Order ([LC 103](https://leetcode.com/problemset/?search=103)) [ADD: Google] [REPEAT] | — |
| Level Aggregation | — | Average of Levels ([LC 637](https://leetcode.com/problemset/?search=637)) [DEFER: ALL]<br>Largest Value in Each Tree Row ([LC 515](https://leetcode.com/problemset/?search=515)) [DEFER: ALL]<br>Maximum Level Sum ([LC 1161](https://leetcode.com/problemset/?search=1161)) [DEFER: ALL] |
| Level Connection | Connect Nodes at Same Level ([LC 117](https://leetcode.com/problemset/?search=117)) [ADD: Amazon] | Connect Nodes in Perfect Binary Tree ([LC 116](https://leetcode.com/problemset/?search=116)) [DEFER: ALL] |

### B. Tree Views and Coordinate Tracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| First Node at Each Level | Left View ([GFG](https://www.geeksforgeeks.org/search/?gq=Left+View)) [DEFER: ALL] | Find Bottom Left Tree Value ([LC 513](https://leetcode.com/problemset/?search=513)) [DEFER: ALL] |
| Last Node at Each Level | Right View ([LC 199](https://leetcode.com/problemset/?search=199)) [ADD: Google, Amazon, Apple] | — |
| Horizontal Distance — First Occurrence | Top View ([GFG](https://www.geeksforgeeks.org/search/?gq=Top+View)) [DEFER: ALL] | — |
| Horizontal Distance — Last Occurrence | Bottom View ([GFG](https://www.geeksforgeeks.org/search/?gq=Bottom+View)) [DEFER: ALL] | — |
| Vertical Ordering | Vertical Order Traversal ([LC 987](https://leetcode.com/problemset/?search=987)) [ADD: Google] | Binary Tree Vertical Order Traversal ([LC 314](https://leetcode.com/problemset/?search=314)) 🔒 [DEFER: ALL] |
| Boundary Traversal | Boundary Traversal ([GFG](https://www.geeksforgeeks.org/search/?gq=Boundary+Traversal)) [DEFER: ALL] | — |
| Diagonal Traversal | — | Diagonal Traversal ([GFG](https://www.geeksforgeeks.org/search/?gq=Diagonal+Traversal)) [DEFER: ALL] |
| Positional Indexing | — | Maximum Width of Binary Tree ([LC 662](https://leetcode.com/problemset/?search=662)) [ADD: Google] |

### C. Bottom-Up DFS — Height and Tree DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Height Calculation | Maximum Depth ([LC 104](https://leetcode.com/problemset/?search=104)) [CORE] | Minimum Depth ([LC 111](https://leetcode.com/problemset/?search=111)) [ADD: Amazon] |
| Height Difference | — | Balanced Binary Tree ([LC 110](https://leetcode.com/problemset/?search=110)) [CORE] |
| Combine Left and Right Heights | Diameter of Binary Tree ([LC 543](https://leetcode.com/problemset/?search=543)) [CORE] | Longest Univalue Path ([LC 687](https://leetcode.com/problemset/?search=687)) [DEFER: ALL] |
| Maximum Path Contribution | Binary Tree Maximum Path Sum ([LC 124](https://leetcode.com/problemset/?search=124)) [CORE] | — |
| Subtree Sum | — | Binary Tree Tilt ([LC 563](https://leetcode.com/problemset/?search=563)) [DEFER: ALL]<br>Most Frequent Subtree Sum ([LC 508](https://leetcode.com/problemset/?search=508)) [DEFER: ALL] |
| Subtree Aggregation | — | Count Nodes Equal to Average of Subtree ([LC 2265](https://leetcode.com/problemset/?search=2265)) [DEFER: ALL] |
| Tree DP — Pick or Skip | — | House Robber III ([LC 337](https://leetcode.com/problemset/?search=337)) [ADD: Google] |
| Tree DP — State Management | — | Binary Tree Cameras ([LC 968](https://leetcode.com/problemset/?search=968)) [ADD: Google] |
| Subtree Redistribution | — | Distribute Coins in Binary Tree ([LC 979](https://leetcode.com/problemset/?search=979)) [DEFER: ALL] |

### D. Tree Comparison and Structural Validation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Identical Structure | Same Tree ([LC 100](https://leetcode.com/problemset/?search=100)) [DEFER: ALL] | Subtree of Another Tree ([LC 572](https://leetcode.com/problemset/?search=572)) [ADD: Google, Amazon] |
| Mirror Comparison | Symmetric Tree ([LC 101](https://leetcode.com/problemset/?search=101)) [ADD: Amazon, Apple] | Flip Equivalent Binary Trees ([LC 951](https://leetcode.com/problemset/?search=951)) [DEFER: ALL] |
| Leaf Comparison | — | Leaf-Similar Trees ([LC 872](https://leetcode.com/problemset/?search=872)) [DEFER: ALL] |
| Tree Inversion | Invert Binary Tree ([LC 226](https://leetcode.com/problemset/?search=226)) [CORE] | Merge Two Binary Trees ([LC 617](https://leetcode.com/problemset/?search=617)) [DEFER: ALL] |
| Complete Tree Validation | — | Check Completeness of Binary Tree ([LC 958](https://leetcode.com/problemset/?search=958)) [DEFER: ALL] |
| Complete Tree Counting | — | Count Complete Tree Nodes ([LC 222](https://leetcode.com/problemset/?search=222)) [DEFER: ALL] |
| Duplicate Subtree Detection | — | Find Duplicate Subtrees ([LC 652](https://leetcode.com/problemset/?search=652)) [ADD: Google] |
| Tree Validation | — | Validate Binary Tree Nodes ([LC 1361](https://leetcode.com/problemset/?search=1361)) [DEFER: ALL] |

### E. Root-to-Leaf Paths and Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate All Paths | Binary Tree Paths ([LC 257](https://leetcode.com/problemset/?search=257)) [DEFER: ALL] | — |
| Path Sum — Existence | Path Sum I ([LC 112](https://leetcode.com/problemset/?search=112)) [CORE] | — |
| Path Sum — Generate Paths | Path Sum II ([LC 113](https://leetcode.com/problemset/?search=113)) [ADD: Google, Amazon] | — |
| Path Sum — Count Paths | Path Sum III ([LC 437](https://leetcode.com/problemset/?search=437)) [ADD: Google] [REPEAT] | — |
| Path Number Construction | — | Sum Root to Leaf Numbers ([LC 129](https://leetcode.com/problemset/?search=129)) [ADD: Amazon]<br>Sum of Root to Leaf Binary Numbers ([LC 1022](https://leetcode.com/problemset/?search=1022)) [DEFER: ALL] |
| Running Maximum | — | Count Good Nodes in Binary Tree ([LC 1448](https://leetcode.com/problemset/?search=1448)) [DEFER: ALL] |
| Running Minimum and Maximum | — | Maximum Difference Between Node and Ancestor ([LC 1026](https://leetcode.com/problemset/?search=1026)) [DEFER: ALL] |
| Path + Bitmask | — | Pseudo-Palindromic Paths ([LC 1457](https://leetcode.com/problemset/?search=1457)) [DEFER: ALL] |
| Alternating Path | — | Longest ZigZag Path in Binary Tree ([LC 1372](https://leetcode.com/problemset/?search=1372)) [DEFER: ALL] |

### F. Lowest Common Ancestor and Relationships


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lowest Common Ancestor | LCA of Binary Tree ([LC 236](https://leetcode.com/problemset/?search=236)) [CORE] | LCA of Deepest Leaves ([LC 1123](https://leetcode.com/problemset/?search=1123)) [DEFER: ALL] |
| Distance Between Nodes | — | Find Distance in Binary Tree ([LC 1740](https://leetcode.com/problemset/?search=1740)) 🔒 [DEFER: ALL] |
| Path Between Nodes | — | Step-by-Step Directions Between Two Nodes ([LC 2096](https://leetcode.com/problemset/?search=2096)) [ADD: Google] |
| Parent and Depth Tracking | — | Cousins in Binary Tree ([LC 993](https://leetcode.com/problemset/?search=993)) [DEFER: ALL]<br>Cousins in Binary Tree II ([LC 2641](https://leetcode.com/problemset/?search=2641)) [DEFER: ALL] |

### G. Binary Tree as an Undirected Graph


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Parent Mapping + BFS | All Nodes Distance K ([LC 863](https://leetcode.com/problemset/?search=863)) [ADD: Google, Amazon] | — |
| Infection Propagation | Burning Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Burning+Tree)) [DEFER: ALL] | Amount of Time for Binary Tree to Be Infected ([LC 2385](https://leetcode.com/problemset/?search=2385)) — equivalent [DEFER: ALL] |
| Nearest Target BFS | — | Closest Leaf in Binary Tree ([LC 742](https://leetcode.com/problemset/?search=742)) 🔒 [DEFER: ALL] |

### H. Tree Construction and Serialization


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Preorder + Inorder | Construct Binary Tree ([LC 105](https://leetcode.com/problemset/?search=105)) [CORE] | — |
| Inorder + Postorder | Construct Binary Tree ([LC 106](https://leetcode.com/problemset/?search=106)) [ADD: Google] | — |
| Preorder + Postorder | — | Construct Binary Tree ([LC 889](https://leetcode.com/problemset/?search=889)) [DEFER: ALL] |
| Depth-Based Construction | — | Recover Tree From Preorder Traversal ([LC 1028](https://leetcode.com/problemset/?search=1028)) [DEFER: ALL] |
| Parent-Child Mapping | — | Create Binary Tree From Descriptions ([LC 2196](https://leetcode.com/problemset/?search=2196)) [DEFER: ALL] |
| Serialization | Serialize and Deserialize Binary Tree ([LC 297](https://leetcode.com/problemset/?search=297)) [CORE] | Verify Preorder Serialization ([LC 331](https://leetcode.com/problemset/?search=331)) [DEFER: ALL] |

### I. Tree Transformation and Modification


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Preorder Flattening | Flatten Binary Tree to Linked List ([LC 114](https://leetcode.com/problemset/?search=114)) [ADD: Google, Amazon, Apple] | — |
| Inorder Flattening | Binary Tree to Doubly Linked List ([GFG](https://www.geeksforgeeks.org/search/?gq=Binary+Tree+to+Doubly+Linked+List)) [DEFER: ALL] | — |
| Subtree Pruning | — | Binary Tree Pruning ([LC 814](https://leetcode.com/problemset/?search=814)) [DEFER: ALL] |
| Leaf Deletion | — | Delete Leaves With a Given Value ([LC 1325](https://leetcode.com/problemset/?search=1325)) [DEFER: ALL] |
| Node Deletion | — | Delete Nodes and Return Forest ([LC 1110](https://leetcode.com/problemset/?search=1110)) [DEFER: ALL] |
| Row Modification | — | Add One Row to Tree ([LC 623](https://leetcode.com/problemset/?search=623)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Preorder Traversal ([LC 144](https://leetcode.com/problemset/?search=144))<br>Postorder Traversal ([LC 145](https://leetcode.com/problemset/?search=145))<br>Balanced Binary Tree ([LC 110](https://leetcode.com/problemset/?search=110))<br>Maximum Width of Binary Tree ([LC 662](https://leetcode.com/problemset/?search=662))<br>Subtree of Another Tree ([LC 572](https://leetcode.com/problemset/?search=572))<br>Count Complete Tree Nodes ([LC 222](https://leetcode.com/problemset/?search=222))<br>Count Good Nodes ([LC 1448](https://leetcode.com/problemset/?search=1448))<br>Sum Root to Leaf Numbers ([LC 129](https://leetcode.com/problemset/?search=129))<br>House Robber III ([LC 337](https://leetcode.com/problemset/?search=337))<br>Delete Nodes and Return Forest ([LC 1110](https://leetcode.com/problemset/?search=1110)) |
| 🟡 Recommended | Minimum Depth ([LC 111](https://leetcode.com/problemset/?search=111))<br>Longest Univalue Path ([LC 687](https://leetcode.com/problemset/?search=687))<br>Check Completeness ([LC 958](https://leetcode.com/problemset/?search=958))<br>Find Duplicate Subtrees ([LC 652](https://leetcode.com/problemset/?search=652))<br>Maximum Ancestor Difference ([LC 1026](https://leetcode.com/problemset/?search=1026))<br>LCA of Deepest Leaves ([LC 1123](https://leetcode.com/problemset/?search=1123))<br>Binary Tree Pruning ([LC 814](https://leetcode.com/problemset/?search=814))<br>Step-by-Step Directions ([LC 2096](https://leetcode.com/problemset/?search=2096)) |
| 🟢 Advanced | Binary Tree Cameras ([LC 968](https://leetcode.com/problemset/?search=968))<br>Distribute Coins ([LC 979](https://leetcode.com/problemset/?search=979))<br>Recover Tree From Preorder ([LC 1028](https://leetcode.com/problemset/?search=1028))<br>Pseudo-Palindromic Paths ([LC 1457](https://leetcode.com/problemset/?search=1457)) |

Your existing Binary Tree collection already has strong coverage. Focus primarily on the 10 must-do additions and revise their related existing problems together.

## 21. Binary Search Tree (BST)

### A. Basic BST Operations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| BST Search | — | Search in a BST ([LC 700](https://leetcode.com/problemset/?search=700)) [ADD: Apple] |
| Minimum and Maximum | — | Minimum Element in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Element+in+BST)) [DEFER: ALL] |
| BST Insertion | — | Insert Into a BST ([LC 701](https://leetcode.com/problemset/?search=701)) [ADD: Apple] |
| BST Deletion | — | Delete Node in a BST ([LC 450](https://leetcode.com/problemset/?search=450)) [ADD: Google, Apple] |
| Range-Based Deletion | — | Trim a BST ([LC 669](https://leetcode.com/problemset/?search=669)) [DEFER: ALL] |
| Range-Based Traversal | — | Range Sum of BST ([LC 938](https://leetcode.com/problemset/?search=938)) [ADD: Apple] |

### B. Floor, Ceil, Predecessor and Successor


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Floor — Largest ≤ Target | — | Floor in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Floor+in+BST)) [DEFER: ALL] |
| Ceil — Smallest ≥ Target | — | Ceil in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Ceil+in+BST)) [DEFER: ALL] |
| Predecessor and Successor | Inorder Predecessor and Successor ([GFG](https://www.geeksforgeeks.org/search/?gq=Inorder+Predecessor+and+Successor)) [STUDY: Google] | — |
| Closest Value | — | Closest BST Value ([LC 270](https://leetcode.com/problemset/?search=270)) 🔒 [DEFER: ALL] |
| Multiple Floor and Ceil Queries | — | Closest Nodes Queries in BST ([LC 2476](https://leetcode.com/problemset/?search=2476)) [DEFER: ALL] |

### C. Inorder Traversal — Sorted Property


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Kth Smallest — Inorder | Kth Smallest Element in BST ([LC 230](https://leetcode.com/problemset/?search=230)) [CORE] | — |
| Kth Largest — Reverse Inorder | — | Kth Largest Element in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Kth+Largest+Element+in+BST)) [DEFER: ALL] |
| Adjacent Element Difference | — | Minimum Absolute Difference in BST ([LC 530](https://leetcode.com/problemset/?search=530)) [DEFER: ALL]<br>Minimum Distance Between BST Nodes ([LC 783](https://leetcode.com/problemset/?search=783)) [DEFER: ALL] |
| Frequency Tracking | — | Find Mode in BST ([LC 501](https://leetcode.com/problemset/?search=501)) [DEFER: ALL] |
| Reverse Inorder + Running Sum | — | Convert BST to Greater Tree ([LC 538](https://leetcode.com/problemset/?search=538)) [DEFER: ALL]<br>BST to Greater Sum Tree ([LC 1038](https://leetcode.com/problemset/?search=1038)) [DEFER: ALL] |
| Two Sorted Traversals | — | All Elements in Two BSTs ([LC 1305](https://leetcode.com/problemset/?search=1305)) [DEFER: ALL] |

### D. BST Validation and Recovery


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum and Maximum Bounds | Validate BST ([LC 98](https://leetcode.com/problemset/?search=98)) [CORE] | — |
| Inorder Violation Detection | — | Recover BST ([LC 99](https://leetcode.com/problemset/?search=99)) [ADD: Google] |
| Preorder Validation | — | Verify Preorder Sequence in BST ([LC 255](https://leetcode.com/problemset/?search=255)) 🔒 [DEFER: ALL] |
| Bottom-Up BST Validation | — | Largest BST in Binary Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+BST+in+Binary+Tree)) [DEFER: ALL] |
| Bottom-Up BST Validation + Sum | — | Maximum Sum BST in Binary Tree ([LC 1373](https://leetcode.com/problemset/?search=1373)) [DEFER: ALL] |

### E. BST Construction and Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Sorted Array to BST | Convert Sorted Array to BST ([LC 108](https://leetcode.com/problemset/?search=108)) [ADD: Apple] | Convert Sorted List to BST ([LC 109](https://leetcode.com/problemset/?search=109)) [DEFER: ALL] |
| Preorder Construction | — | Construct BST From Preorder Traversal ([LC 1008](https://leetcode.com/problemset/?search=1008)) [ADD: Google] |
| Balanced BST Construction | — | Balance a BST ([LC 1382](https://leetcode.com/problemset/?search=1382)) [DEFER: ALL] |
| BST Flattening | Flatten BST to Sorted List ([GFG](https://www.geeksforgeeks.org/search/?gq=Flatten+BST+to+Sorted+List)) [DEFER: ALL] | — |
| Circular Doubly Linked List | Binary Tree to DLL ([GFG](https://www.geeksforgeeks.org/search/?gq=Binary+Tree+to+DLL)) — prerequisite [DEFER: ALL] [REPEAT] | Convert BST to Sorted Circular DLL ([LC 426](https://leetcode.com/problemset/?search=426)) 🔒 [DEFER: ALL] |
| Serialization | Serialize and Deserialize Binary Tree ([LC 297](https://leetcode.com/problemset/?search=297)) — prerequisite [CORE] [REPEAT] | Serialize and Deserialize BST ([LC 449](https://leetcode.com/problemset/?search=449)) [DEFER: ALL] |

### F. BST Iterator and Two Pointers


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lazy Inorder Traversal | — | BST Iterator ([LC 173](https://leetcode.com/problemset/?search=173)) [ADD: Google, Amazon, Apple, OpenAI] |
| Bidirectional Iterator | — | BST Iterator II ([LC 1586](https://leetcode.com/problemset/?search=1586)) 🔒 [DEFER: ALL] |
| Two Pointers Using Two Iterators | Two Sum ([LC 1](https://leetcode.com/problemset/?search=1)) — prerequisite [CORE] [REPEAT] | Two Sum IV — Input Is a BST ([LC 653](https://leetcode.com/problemset/?search=653)) [DEFER: ALL] |
| Two Separate BSTs | — | Two Sum BSTs ([LC 1214](https://leetcode.com/problemset/?search=1214)) 🔒 [DEFER: ALL] |

### G. BST Relationships and Dynamic Programming


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Lowest Common Ancestor | LCA of BST ([LC 235](https://leetcode.com/problemset/?search=235)) [DEFER: ALL] | — |
| Counting Unique Structures | — | Unique BSTs ([LC 96](https://leetcode.com/problemset/?search=96)) [ADD: Google] |
| Generating Unique Structures | — | Unique BSTs II ([LC 95](https://leetcode.com/problemset/?search=95)) [DEFER: ALL] |
| BST Combinatorics | — | Number of Ways to Reorder Array to Get Same BST ([LC 1569](https://leetcode.com/problemset/?search=1569)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Search in BST ([LC 700](https://leetcode.com/problemset/?search=700))<br>Insert Into BST ([LC 701](https://leetcode.com/problemset/?search=701))<br>Delete Node in BST ([LC 450](https://leetcode.com/problemset/?search=450))<br>Floor in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Floor+in+BST))<br>Ceil in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Ceil+in+BST))<br>Kth Largest in BST ([GFG](https://www.geeksforgeeks.org/search/?gq=Kth+Largest+in+BST))<br>Recover BST ([LC 99](https://leetcode.com/problemset/?search=99))<br>Construct BST From Preorder ([LC 1008](https://leetcode.com/problemset/?search=1008))<br>BST Iterator ([LC 173](https://leetcode.com/problemset/?search=173))<br>Two Sum IV ([LC 653](https://leetcode.com/problemset/?search=653))<br>Largest BST in Binary Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Largest+BST+in+Binary+Tree)) |
| 🟡 Recommended | Trim BST ([LC 669](https://leetcode.com/problemset/?search=669))<br>Range Sum of BST ([LC 938](https://leetcode.com/problemset/?search=938))<br>Minimum Absolute Difference ([LC 530](https://leetcode.com/problemset/?search=530))<br>Convert BST to Greater Tree ([LC 538](https://leetcode.com/problemset/?search=538))<br>Balance BST ([LC 1382](https://leetcode.com/problemset/?search=1382))<br>Convert Sorted List to BST ([LC 109](https://leetcode.com/problemset/?search=109))<br>Serialize and Deserialize BST ([LC 449](https://leetcode.com/problemset/?search=449)) |
| 🟢 Advanced | Maximum Sum BST ([LC 1373](https://leetcode.com/problemset/?search=1373))<br>Unique BSTs ([LC 96](https://leetcode.com/problemset/?search=96))<br>Unique BSTs II ([LC 95](https://leetcode.com/problemset/?search=95))<br>Reorder Array to Get Same BST ([LC 1569](https://leetcode.com/problemset/?search=1569)) |

Equivalent problems — solve only one from each pair:

- LC 530 and LC 783

- LC 538 and LC 1038

## 22. Trie (Prefix Tree)

Your existing collection doesn't have a dedicated Trie section, so we'll start with the fundamentals.

### A. Basic Trie Operations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Trie Implementation | — | Implement Trie — Insert, Search, StartsWith ([LC 208](https://leetcode.com/problemset/?search=208)) [CORE] |
| Trie with Frequency Counting | — | Implement Trie II — Count Words, Count Prefixes, Erase ([LC 1804](https://leetcode.com/problemset/?search=1804)) 🔒 [DEFER: ALL] |
| Wildcard Search | — | Design Add and Search Words Data Structure ([LC 211](https://leetcode.com/problemset/?search=211)) [CORE] |
| Prefix Value Aggregation | — | Map Sum Pairs ([LC 677](https://leetcode.com/problemset/?search=677)) [DEFER: ALL] |
| Prefix Counting | — | Counting Words With a Given Prefix ([LC 2185](https://leetcode.com/problemset/?search=2185)) [DEFER: ALL] |

### B. Trie + Prefix Matching


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Common Prefix | Longest Common Prefix ([LC 14](https://leetcode.com/problemset/?search=14)) — Topic 8 [CORE] [REPEAT] | — |
| Shortest Matching Prefix | — | Replace Words ([LC 648](https://leetcode.com/problemset/?search=648)) [DEFER: ALL] |
| All Prefixes Exist | — | Longest Word in Dictionary ([LC 720](https://leetcode.com/problemset/?search=720)) [DEFER: ALL] |
| Autocomplete Suggestions | — | Search Suggestions System ([LC 1268](https://leetcode.com/problemset/?search=1268)) [ADD: Google, Amazon] |
| Prefix Score Calculation | — | Sum of Prefix Scores of Strings ([LC 2416](https://leetcode.com/problemset/?search=2416)) [DEFER: ALL] |
| Folder Prefix Matching | — | Remove Sub-Folders From the Filesystem ([LC 1233](https://leetcode.com/problemset/?search=1233)) [DEFER: ALL] |
| Numeric Prefix Matching | — | Find the Length of the Longest Common Prefix ([LC 3043](https://leetcode.com/problemset/?search=3043)) [DEFER: ALL] |

### C. Trie + DFS and Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Grid Backtracking | — | Word Search I ([LC 79](https://leetcode.com/problemset/?search=79)) — prerequisite [CORE] |
| Trie + Grid Backtracking | — | Word Search II ([LC 212](https://leetcode.com/problemset/?search=212)) [CORE] |
| Trie + Recursive Segmentation | — | Word Break ([LC 139](https://leetcode.com/problemset/?search=139)) [CORE] |
| Trie + Generate All Sentences | — | Word Break II ([LC 140](https://leetcode.com/problemset/?search=140)) [ADD: Google] |
| Trie + Memoization | — | Concatenated Words ([LC 472](https://leetcode.com/problemset/?search=472)) [ADD: Google] |
| Trie + Prefix Backtracking | — | Word Squares ([LC 425](https://leetcode.com/problemset/?search=425)) 🔒 [DEFER: ALL] |

### D. Trie + Suffix and String Matching


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Reverse Trie | — | Short Encoding of Words ([LC 820](https://leetcode.com/problemset/?search=820)) [DEFER: ALL] |
| Reverse Trie + Stream | — | Stream of Characters ([LC 1032](https://leetcode.com/problemset/?search=1032)) [DEFER: ALL] |
| Prefix and Suffix Search | — | Prefix and Suffix Search ([LC 745](https://leetcode.com/problemset/?search=745)) [DEFER: ALL] |
| Longest Common Suffix | — | Longest Common Suffix Queries ([LC 3093](https://leetcode.com/problemset/?search=3093)) [DEFER: ALL] |
| Trie + Palindrome | — | Palindrome Pairs ([LC 336](https://leetcode.com/problemset/?search=336)) [DEFER: ALL] |
| Distinct Substring Counting | — | Count Different Substrings ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Different+Substrings)) [DEFER: ALL] |

### E. Binary Trie — Bit Manipulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Maximum XOR Pair | Single Number I ([LC 136](https://leetcode.com/problemset/?search=136)) — XOR prerequisite [CORE] | Maximum XOR of Two Numbers in an Array ([LC 421](https://leetcode.com/problemset/?search=421)) [ADD: Google] |
| Maximum XOR With Constraint | — | Maximum XOR With an Element From Array ([LC 1707](https://leetcode.com/problemset/?search=1707)) [DEFER: ALL] |
| XOR Range Counting | — | Count Pairs With XOR in a Range ([LC 1803](https://leetcode.com/problemset/?search=1803)) [DEFER: ALL] |
| Prefix XOR + Binary Trie | — | Maximum XOR Subarray ([GFG](https://www.geeksforgeeks.org/search/?gq=Maximum+XOR+Subarray)) [DEFER: ALL] |
| Binary Trie + Sliding Window | — | Maximum Strong Pair XOR II ([LC 2935](https://leetcode.com/problemset/?search=2935)) [DEFER: ALL] |
| Binary Trie + Tree DFS | — | Maximum Genetic Difference Query ([LC 1938](https://leetcode.com/problemset/?search=1938)) [DEFER: ALL] |

### F. Trie-Based Design Problems


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Autocomplete + Frequency Ranking | — | Design Search Autocomplete System ([LC 642](https://leetcode.com/problemset/?search=642)) 🔒 [ADD: Google] |
| File System Hierarchy | — | Design File System ([LC 1166](https://leetcode.com/problemset/?search=1166)) 🔒 [DEFER: ALL] |
| In-Memory Directory Structure | — | Design In-Memory File System ([LC 588](https://leetcode.com/problemset/?search=588)) 🔒 [ADD: Google] |
| Dictionary With One Modification | — | Implement Magic Dictionary ([LC 676](https://leetcode.com/problemset/?search=676)) [DEFER: ALL] |

Recommended priority — In this order


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Implement Trie ([LC 208](https://leetcode.com/problemset/?search=208)) | 🔴 Must do |
| 2 | Implement Trie II ([LC 1804](https://leetcode.com/problemset/?search=1804)) 🔒 | 🔴 Must do |
| 3 | Longest Common Prefix ([LC 14](https://leetcode.com/problemset/?search=14)) | 🔴 Must do |
| 4 | Design Add and Search Words ([LC 211](https://leetcode.com/problemset/?search=211)) | 🔴 Must do |
| 5 | Replace Words ([LC 648](https://leetcode.com/problemset/?search=648)) | 🔴 Must do |
| 6 | Longest Word in Dictionary ([LC 720](https://leetcode.com/problemset/?search=720)) | 🔴 Must do |
| 7 | Search Suggestions System ([LC 1268](https://leetcode.com/problemset/?search=1268)) | 🔴 Must do |
| 8 | Word Search I ([LC 79](https://leetcode.com/problemset/?search=79)) | 🔴 Must do |
| 9 | Word Search II ([LC 212](https://leetcode.com/problemset/?search=212)) | 🔴 Must do |
| 10 | Maximum XOR of Two Numbers ([LC 421](https://leetcode.com/problemset/?search=421)) | 🔴 Must do |
| 11 | Maximum XOR With an Element From Array ([LC 1707](https://leetcode.com/problemset/?search=1707)) | 🔴 Must do |
| 12 | Map Sum Pairs ([LC 677](https://leetcode.com/problemset/?search=677)) | 🟡 Recommended |
| 13 | Sum of Prefix Scores ([LC 2416](https://leetcode.com/problemset/?search=2416)) | 🟡 Recommended |
| 14 | Count Distinct Substrings ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Distinct+Substrings)) | 🟡 Recommended |
| 15 | Word Break ([LC 139](https://leetcode.com/problemset/?search=139)) | 🟡 Recommended |
| 16 | Short Encoding of Words ([LC 820](https://leetcode.com/problemset/?search=820)) | 🟡 Recommended |
| 17 | Stream of Characters ([LC 1032](https://leetcode.com/problemset/?search=1032)) | 🟢 Advanced |
| 18 | Palindrome Pairs ([LC 336](https://leetcode.com/problemset/?search=336)) | 🟢 Advanced |
| 19 | Count Pairs With XOR in a Range ([LC 1803](https://leetcode.com/problemset/?search=1803)) | 🟢 Advanced |
| 20 | Design Search Autocomplete System ([LC 642](https://leetcode.com/problemset/?search=642)) 🔒 | 🟢 Advanced |

🔒 = LeetCode Premium

## 23. Backtracking

### A. Subsets and Subsequences


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Pick and Not Pick | Subsets ([LC 78](https://leetcode.com/problemset/?search=78)) [CORE] [REPEAT] | — |
| Duplicate Handling | Subsets II ([LC 90](https://leetcode.com/problemset/?search=90)) [ADD: Google] [REPEAT] | — |
| Fixed-Size Selection | Combinations ([LC 77](https://leetcode.com/problemset/?search=77)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Non-Decreasing Selection | — | Non-Decreasing Subsequences ([LC 491](https://leetcode.com/problemset/?search=491)) [DEFER: ALL] |
| Character-Based Selection | Letter Case Permutation ([LC 784](https://leetcode.com/problemset/?search=784)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Unique Character Selection | Maximum Length of Concatenated String With Unique Characters ([LC 1239](https://leetcode.com/problemset/?search=1239)) — Topic 5 [DEFER: ALL] [REPEAT] | — |

### B. Combination Sum


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Unlimited Element Reuse | Combination Sum I ([LC 39](https://leetcode.com/problemset/?search=39)) [CORE] [REPEAT] | — |
| Single Use + Duplicate Handling | Combination Sum II ([LC 40](https://leetcode.com/problemset/?search=40)) [CORE] [REPEAT] | — |
| Fixed Count + Target Sum | Combination Sum III ([LC 216](https://leetcode.com/problemset/?search=216)) [DEFER: ALL] [REPEAT] | — |
| Ordered Combination Counting | — | Combination Sum IV ([LC 377](https://leetcode.com/problemset/?search=377)) — DP preferred [DEFER: ALL] |
| Multiple Choice Generation | Letter Combinations of Phone Number ([LC 17](https://leetcode.com/problemset/?search=17)) [CORE] | Binary Watch ([LC 401](https://leetcode.com/problemset/?search=401)) [DEFER: ALL] |

### C. Permutations


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Swap-Based Permutations | String Permutations ([GFG](https://www.geeksforgeeks.org/search/?gq=String+Permutations)) [DEFER: ALL] | Permutations I ([LC 46](https://leetcode.com/problemset/?search=46)) [CORE] |
| Duplicate Handling | Permutations II ([LC 47](https://leetcode.com/problemset/?search=47)) [CORE] | — |
| Partial Permutations | — | Letter Tile Possibilities ([LC 1079](https://leetcode.com/problemset/?search=1079)) [DEFER: ALL] |
| Constraint-Based Permutations | Beautiful Arrangement ([LC 526](https://leetcode.com/problemset/?search=526)) — Topic 5 [DEFER: ALL] [REPEAT] | — |
| Mathematical Permutation Selection | Next Permutation ([LC 31](https://leetcode.com/problemset/?search=31)) — related prerequisite [CORE] [REPEAT] | Permutation Sequence ([LC 60](https://leetcode.com/problemset/?search=60)) — factorial approach preferred [DEFER: ALL] |

### D. String Partitioning


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Palindrome Partitioning | — | Palindrome Partitioning ([LC 131](https://leetcode.com/problemset/?search=131)) [CORE] |
| Fixed Number of Partitions | — | Restore IP Addresses ([LC 93](https://leetcode.com/problemset/?search=93)) [ADD: Google] |
| Dictionary-Based Partitioning | Word Break I ([LC 139](https://leetcode.com/problemset/?search=139)) — Topic 22 [CORE] [REPEAT] | — |
| Generate All Valid Partitions | Word Break II ([LC 140](https://leetcode.com/problemset/?search=140)) — Topic 22 [ADD: Google] [REPEAT] | — |
| Unique Substring Partitioning | — | Split a String Into Maximum Number of Unique Substrings ([LC 1593](https://leetcode.com/problemset/?search=1593)) [DEFER: ALL] |
| Numerical Sequence Partitioning | — | Split Array Into Fibonacci Sequence ([LC 842](https://leetcode.com/problemset/?search=842)) [DEFER: ALL]<br>Additive Number ([LC 306](https://leetcode.com/problemset/?search=306)) [DEFER: ALL] |

### E. Grid and Matrix Backtracking


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Four-Direction Path Exploration | Rat in a Maze ([GFG](https://www.geeksforgeeks.org/search/?gq=Rat+in+a+Maze)) [DEFER: ALL] | — |
| Grid + Character Matching | Word Search I ([LC 79](https://leetcode.com/problemset/?search=79)) — Topic 22 [CORE] [REPEAT] | Robot Room Cleaner ([LC 489](https://leetcode.com/problemset/?search=489)) 🔒 [NEW] [ADD: Google] |
| Grid + Trie | Word Search II ([LC 212](https://leetcode.com/problemset/?search=212)) — Topic 22 [CORE] [REPEAT] | — |
| Visit Every Non-Obstacle Cell | — | Unique Paths III ([LC 980](https://leetcode.com/problemset/?search=980)) [DEFER: ALL] |
| Maximum Path Collection | — | Path With Maximum Gold ([LC 1219](https://leetcode.com/problemset/?search=1219)) [DEFER: ALL] |
| Grid Word Placement | — | Crossword Puzzle ([GFG](https://www.geeksforgeeks.org/search/?gq=Crossword+Puzzle)) [DEFER: ALL] |
| Knight Movement | — | Knight's Tour ([GFG](https://www.geeksforgeeks.org/search/?gq=Knight%27s+Tour)) [DEFER: ALL] |

### F. Constraint Satisfaction


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Row, Column and Diagonal Constraints | N-Queens I ([LC 51](https://leetcode.com/problemset/?search=51)) [ADD: Google] | N-Queens II ([LC 52](https://leetcode.com/problemset/?search=52)) [DEFER: ALL] |
| Row, Column and Subgrid Constraints | Sudoku Solver ([LC 37](https://leetcode.com/problemset/?search=37)) [ADD: Google] | Valid Sudoku ([LC 36](https://leetcode.com/problemset/?search=36)) — Topic 6 prerequisite [DEFER: ALL] [REPEAT] |
| Graph Coloring | — | M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=M-Coloring+Problem)) [DEFER: ALL] |
| Hamiltonian Path | — | Hamiltonian Cycle ([GFG](https://www.geeksforgeeks.org/search/?gq=Hamiltonian+Cycle)) [DEFER: ALL] |
| Character-to-Digit Assignment | — | Verbal Arithmetic Puzzle ([LC 1307](https://leetcode.com/problemset/?search=1307)) [DEFER: ALL] |

### G. Parentheses and Expression Generation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Balanced Generation | Generate Parentheses ([LC 22](https://leetcode.com/problemset/?search=22)) [CORE] | — |
| Remove Invalid Characters | Minimum Remove to Make Valid Parentheses ([LC 1249](https://leetcode.com/problemset/?search=1249)) — Topic 8 [ADD: Google, Amazon, OpenAI] [REPEAT] | Remove Invalid Parentheses ([LC 301](https://leetcode.com/problemset/?search=301)) [ADD: Google] |
| Operator Placement | — | Expression Add Operators ([LC 282](https://leetcode.com/problemset/?search=282)) [DEFER: ALL] |
| Expression Partitioning | Different Ways to Add Parentheses ([LC 241](https://leetcode.com/problemset/?search=241)) — Topic 18 [DEFER: ALL] [REPEAT] | — |
| Arithmetic Search | — | 24 Game ([LC 679](https://leetcode.com/problemset/?search=679)) [DEFER: ALL] |

### H. Bucket-Based Backtracking


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Equal Sum Partitioning | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problemset/?search=698)) — Topic 5 [ADD: Google] [REPEAT] | — |
| Fixed Number of Buckets | Matchsticks to Square ([LC 473](https://leetcode.com/problemset/?search=473)) — Topic 5 [DEFER: ALL] [REPEAT] | — |
| Minimize Maximum Allocation | — | Fair Distribution of Cookies ([LC 2305](https://leetcode.com/problemset/?search=2305)) [DEFER: ALL] |
| Worker Assignment | — | Find Minimum Time to Finish All Jobs ([LC 1723](https://leetcode.com/problemset/?search=1723)) [DEFER: ALL] |

### I. Graph and Tree Backtracking


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Generate Root-to-Leaf Paths | Binary Tree Paths ([LC 257](https://leetcode.com/problemset/?search=257)) [DEFER: ALL] [REPEAT] | — |
| Target-Based Path Generation | Path Sum II ([LC 113](https://leetcode.com/problemset/?search=113)) [ADD: Google, Amazon] [REPEAT] | — |
| Generate All Graph Paths | — | All Paths From Source to Target ([LC 797](https://leetcode.com/problemset/?search=797)) [DEFER: ALL] |
| Shortest Path Reconstruction | Word Ladder II ([LC 126](https://leetcode.com/problemset/?search=126)) [ADD: Google] | — |
| Edge-Based Traversal | — | Reconstruct Itinerary ([LC 332](https://leetcode.com/problemset/?search=332)) — Eulerian path preferred [ADD: Google] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Permutations I ([LC 46](https://leetcode.com/problemset/?search=46))<br>Palindrome Partitioning ([LC 131](https://leetcode.com/problemset/?search=131))<br>Restore IP Addresses ([LC 93](https://leetcode.com/problemset/?search=93))<br>N-Queens II ([LC 52](https://leetcode.com/problemset/?search=52))<br>M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=M-Coloring+Problem))<br>Unique Paths III ([LC 980](https://leetcode.com/problemset/?search=980))<br>Path With Maximum Gold ([LC 1219](https://leetcode.com/problemset/?search=1219))<br>All Paths From Source to Target ([LC 797](https://leetcode.com/problemset/?search=797)) |
| 🟡 Recommended | Non-Decreasing Subsequences ([LC 491](https://leetcode.com/problemset/?search=491))<br>Letter Tile Possibilities ([LC 1079](https://leetcode.com/problemset/?search=1079))<br>Split String Into Unique Substrings ([LC 1593](https://leetcode.com/problemset/?search=1593))<br>Fair Distribution of Cookies ([LC 2305](https://leetcode.com/problemset/?search=2305))<br>Remove Invalid Parentheses ([LC 301](https://leetcode.com/problemset/?search=301)) |
| 🟢 Advanced | Expression Add Operators ([LC 282](https://leetcode.com/problemset/?search=282))<br>24 Game ([LC 679](https://leetcode.com/problemset/?search=679))<br>Minimum Time to Finish All Jobs ([LC 1723](https://leetcode.com/problemset/?search=1723))<br>Verbal Arithmetic Puzzle ([LC 1307](https://leetcode.com/problemset/?search=1307)) |

## 24. Graphs

I reviewed your latest Graph notes. You have 67 problem entries, including repeated problems with different approaches and 20 additional practice problems.

- ✅ Existing problem with Python code

- 🟡 Already listed, but Python solution is empty or incomplete

- ➕ Missing from your collection

### A. BFS and DFS — Graph Traversal


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Basic Traversal | ✅ BFS ([GFG](https://www.geeksforgeeks.org/search/?gq=BFS)) [STUDY: ALL]<br>✅ DFS ([GFG](https://www.geeksforgeeks.org/search/?gq=DFS)) [STUDY: ALL] [REPEAT] | — |
| Graph Reachability | 🟡 Find if Path Exists ([LC 1971](https://leetcode.com/problemset/?search=1971)) [CORE]<br>🟡 Keys and Rooms ([LC 841](https://leetcode.com/problemset/?search=841)) [DEFER: ALL] | Web Crawler ([LC 1236](https://leetcode.com/problemset/?search=1236)) 🔒 [NEW] [ADD: Google, OpenAI]<br>Web Crawler Multithreaded ([LC 1242](https://leetcode.com/problemset/?search=1242)) 🔒 [NEW] [ADD: OpenAI] |
| Connected Components | ✅ Number of Provinces ([LC 547](https://leetcode.com/problemset/?search=547)) [CORE]<br>🟡 Count Connected Components ([LC 323](https://leetcode.com/problemset/?search=323)) 🔒 [DEFER: ALL] | — |
| Deep Copy | 🟡 Clone Graph ([LC 133](https://leetcode.com/problemset/?search=133)) [CORE] | — |
| Path Generation | 🟡 All Paths From Source to Target ([LC 797](https://leetcode.com/problemset/?search=797)) [DEFER: ALL] [REPEAT] | — |
| Weighted Relationship Traversal | 🟡 Evaluate Division ([LC 399](https://leetcode.com/problemset/?search=399)) [ADD: Google] | — |

### B. Grid-Based BFS and DFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Connected Land | ✅ Number of Islands ([LC 200](https://leetcode.com/problemset/?search=200)) [CORE]<br>✅ Flood Fill ([LC 733](https://leetcode.com/problemset/?search=733)) [ADD: Apple] | — |
| Component Size | 🟡 Max Area of Island ([LC 695](https://leetcode.com/problemset/?search=695)) [CORE] | Count Sub Islands ([LC 1905](https://leetcode.com/problemset/?search=1905)) [DEFER: ALL] |
| Component Shape | 🟡 Number of Distinct Islands ([LC 694](https://leetcode.com/problemset/?search=694)) 🔒 [DEFER: ALL] | Number of Distinct Islands II ([LC 711](https://leetcode.com/problemset/?search=711)) 🔒 [DEFER: ALL] |
| Boundary Traversal | ✅ Surrounded Regions ([LC 130](https://leetcode.com/problemset/?search=130)) [CORE]<br>🟡 Number of Enclaves ([LC 1020](https://leetcode.com/problemset/?search=1020)) [DEFER: ALL] | Number of Closed Islands ([LC 1254](https://leetcode.com/problemset/?search=1254)) [DEFER: ALL] |
| Reverse Traversal | 🟡 Pacific Atlantic Water Flow ([LC 417](https://leetcode.com/problemset/?search=417)) [CORE] | — |
| Perimeter Calculation | — | Island Perimeter ([LC 463](https://leetcode.com/problemset/?search=463)) [DEFER: ALL] |
| DFS + Memoization | 🟡 Longest Increasing Path in Matrix ([LC 329](https://leetcode.com/problemset/?search=329)) [ADD: Google] | — |

### C. Multi-Source BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Infection Propagation | ✅ Rotting Oranges ([LC 994](https://leetcode.com/problemset/?search=994)) [CORE] [REPEAT] | — |
| Nearest Source Distance | ✅ 01 Matrix ([LC 542](https://leetcode.com/problemset/?search=542)) [CORE] [REPEAT] | Walls and Gates ([LC 286](https://leetcode.com/problemset/?search=286)) 🔒 [ADD: Amazon] |
| Farthest Source Distance | — | As Far From Land as Possible ([LC 1162](https://leetcode.com/problemset/?search=1162)) [DEFER: ALL] |
| DFS + Multi-Source BFS | 🟡 Shortest Bridge ([LC 934](https://leetcode.com/problemset/?search=934)) [ADD: Google] | — |
| Multiple Spreading Sources | — | Escape the Spreading Fire ([LC 2258](https://leetcode.com/problemset/?search=2258)) [DEFER: ALL] |

### D. Cycle Detection and Bipartite Graphs


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Undirected Cycle — Parent Tracking | ✅ Detect Cycle Using BFS and DFS ([GFG](https://www.geeksforgeeks.org/search/?gq=Detect+Cycle+Using+BFS+and+DFS)) [STUDY: ALL] | Graph Valid Tree ([LC 261](https://leetcode.com/problemset/?search=261)) 🔒 [CORE] |
| Directed Cycle — Recursion Path | ✅ Directed Cycle Detection ([GFG](https://www.geeksforgeeks.org/search/?gq=Directed+Cycle+Detection)) [STUDY: ALL] | — |
| Directed Cycle — Kahn's Algorithm | ✅ Course Schedule I ([LC 207](https://leetcode.com/problemset/?search=207)) [CORE] [REPEAT] | — |
| Safe Nodes | ✅ Find Eventual Safe States ([LC 802](https://leetcode.com/problemset/?search=802)) [ADD: Google] | — |
| Bipartite — Two Coloring | ✅ Is Graph Bipartite ([LC 785](https://leetcode.com/problemset/?search=785)) [CORE]<br>🟡 Possible Bipartition ([LC 886](https://leetcode.com/problemset/?search=886)) [DEFER: ALL] | — |
| Functional Graph | — | Longest Cycle in a Graph ([LC 2360](https://leetcode.com/problemset/?search=2360)) [DEFER: ALL]<br>Find Closest Node to Given Two Nodes ([LC 2359](https://leetcode.com/problemset/?search=2359)) [DEFER: ALL] |

### E. Topological Sorting


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| BFS — Kahn's Algorithm | ✅ Topological Sort ([GFG](https://www.geeksforgeeks.org/search/?gq=Topological+Sort)) [STUDY: ALL] [REPEAT] | — |
| DFS — Finishing Order | 🟡 Topological Sort DFS ([GFG](https://www.geeksforgeeks.org/search/?gq=Topological+Sort+DFS)) [DEFER: ALL] | — |
| Dependency Validation | ✅ Course Schedule I ([LC 207](https://leetcode.com/problemset/?search=207)) [CORE] [REPEAT] | — |
| Dependency Ordering | ✅ Course Schedule II ([LC 210](https://leetcode.com/problemset/?search=210)) [CORE] [REPEAT] | — |
| Character Ordering | ✅ Alien Dictionary ([LC 269](https://leetcode.com/problemset/?search=269)) 🔒 [ADD: Google] | — |
| Supply Dependencies | 🟡 Find All Possible Recipes ([LC 2115](https://leetcode.com/problemset/?search=2115)) [ADD: Google, Amazon] | — |
| Prerequisite Queries | — | Course Schedule IV ([LC 1462](https://leetcode.com/problemset/?search=1462)) [DEFER: ALL] |
| Parallel Task Scheduling | — | Parallel Courses ([LC 1136](https://leetcode.com/problemset/?search=1136)) 🔒 [DEFER: ALL]<br>Parallel Courses III ([LC 2050](https://leetcode.com/problemset/?search=2050)) [DEFER: ALL] |
| Topological Sort + DP | — | Largest Color Value in Directed Graph ([LC 1857](https://leetcode.com/problemset/?search=1857)) [DEFER: ALL] |

### F. Unweighted Shortest Path — BFS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Unit Weight Graph | ✅ Shortest Path in Undirected Graph ([GFG](https://www.geeksforgeeks.org/search/?gq=Shortest+Path+in+Undirected+Graph)) [DEFER: ALL] | — |
| Grid Shortest Path | 🟡 Shortest Distance in Binary Maze ([GFG](https://www.geeksforgeeks.org/search/?gq=Shortest+Distance+in+Binary+Maze)) [DEFER: ALL]<br>🟡 Shortest Path in Binary Matrix ([LC 1091](https://leetcode.com/problemset/?search=1091)) [CORE] [REPEAT] | Nearest Exit From Entrance in Maze ([LC 1926](https://leetcode.com/problemset/?search=1926)) [DEFER: ALL] |
| Generate Next States | ✅ Word Ladder I ([LC 127](https://leetcode.com/problemset/?search=127)) [CORE] [REPEAT]<br>🟡 Minimum Multiplications ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Multiplications)) [DEFER: ALL] | Minimum Genetic Mutation ([LC 433](https://leetcode.com/problemset/?search=433)) [DEFER: ALL] |
| BFS + Backtracking | 🟡 Word Ladder II ([LC 126](https://leetcode.com/problemset/?search=126)) [ADD: Google] [REPEAT] | — |
| State Space BFS | 🟡 Open the Lock ([LC 752](https://leetcode.com/problemset/?search=752)) [ADD: Google, Amazon]<br>🟡 Snakes and Ladders ([LC 909](https://leetcode.com/problemset/?search=909)) [DEFER: ALL] | Sliding Puzzle ([LC 773](https://leetcode.com/problemset/?search=773)) [DEFER: ALL] |
| BFS + Additional State | — | Shortest Path With Alternating Colors ([LC 1129](https://leetcode.com/problemset/?search=1129)) [DEFER: ALL] |
| BFS + Remaining Resources | — | Shortest Path in Grid With Obstacles Elimination ([LC 1293](https://leetcode.com/problemset/?search=1293)) [ADD: Google] |
| BFS + Bitmask | — | Shortest Path Visiting All Nodes ([LC 847](https://leetcode.com/problemset/?search=847)) — Topic 5 [ADD: Google] [REPEAT]<br>Shortest Path to Get All Keys ([LC 864](https://leetcode.com/problemset/?search=864)) [DEFER: ALL] |
| Route-Based BFS | — | Bus Routes ([LC 815](https://leetcode.com/problemset/?search=815)) [ADD: Google] |

### G. Dijkstra's Algorithm


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Standard Dijkstra | ✅ Dijkstra's Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Dijkstra%27s+Algorithm)) [STUDY: ALL] [REPEAT] | — |
| Path Reconstruction | ✅ Print Shortest Path ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+Shortest+Path)) [DEFER: ALL] | — |
| Maximum Shortest Distance | 🟡 Network Delay Time ([LC 743](https://leetcode.com/problemset/?search=743)) [CORE] [REPEAT] | — |
| Minimize Maximum Edge | ✅ Path With Minimum Effort ([LC 1631](https://leetcode.com/problemset/?search=1631)) [ADD: Google] [REPEAT] | Swim in Rising Water ([LC 778](https://leetcode.com/problemset/?search=778)) — Topic 17 [ADD: Google] [REPEAT] |
| Count Shortest Paths | ✅ Number of Ways to Arrive at Destination ([LC 1976](https://leetcode.com/problemset/?search=1976)) [ADD: Google] | — |
| Maximum Probability | — | Path With Maximum Probability ([LC 1514](https://leetcode.com/problemset/?search=1514)) [DEFER: ALL] |
| Time-Constrained Grid | — | Minimum Time to Visit a Cell in a Grid ([LC 2577](https://leetcode.com/problemset/?search=2577)) [DEFER: ALL] |
| Priority BFS + Boundaries | — | Trapping Rain Water II ([LC 407](https://leetcode.com/problemset/?search=407)) — Topic 17 [ADD: Google] [REPEAT] |

### H. 0–1 BFS — Deque

This is a missing pattern in your current Graph collection.


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Binary Edge Weights | — | 0–1 BFS ([GFG](https://www.geeksforgeeks.org/search/?gq=0%E2%80%931+BFS)) [STUDY: Google] |
| Minimum Obstacles | — | Minimum Obstacle Removal to Reach Corner ([LC 2290](https://leetcode.com/problemset/?search=2290)) [ADD: Google] |
| Minimum Direction Changes | — | Minimum Cost to Make at Least One Valid Path in a Grid ([LC 1368](https://leetcode.com/problemset/?search=1368)) [DEFER: ALL] |

### I. DAG, Bellman–Ford and Floyd–Warshall


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| DAG Shortest Path | ✅ Shortest Path in DAG ([GFG](https://www.geeksforgeeks.org/search/?gq=Shortest+Path+in+DAG)) [STUDY: Google] | — |
| Negative Edge Weights | ✅ Bellman–Ford Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Bellman%E2%80%93Ford+Algorithm)) [STUDY: Google] | — |
| Negative Cycle Detection | 🟡 Negative Weight Cycle ([GFG](https://www.geeksforgeeks.org/search/?gq=Negative+Weight+Cycle)) [DEFER: ALL] | — |
| Limited Edge Relaxations | ✅ Cheapest Flights Within K Stops ([LC 787](https://leetcode.com/problemset/?search=787)) [ADD: Google, Amazon] | — |
| All-Pairs Shortest Path | ✅ Floyd–Warshall ([GFG](https://www.geeksforgeeks.org/search/?gq=Floyd%E2%80%93Warshall)) [STUDY: Google] | — |
| Distance Threshold | ✅ Find the City With Smallest Number of Neighbors ([LC 1334](https://leetcode.com/problemset/?search=1334)) [DEFER: ALL] | — |
| Character Conversion Costs | — | Minimum Cost to Convert String I ([LC 2976](https://leetcode.com/problemset/?search=2976)) [DEFER: ALL] |

### J. Minimum Spanning Tree


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Prim's Algorithm | ✅ Minimum Spanning Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Spanning+Tree)) [STUDY: Google] | — |
| Kruskal's Algorithm | ✅ MST Using DSU ([GFG](https://www.geeksforgeeks.org/search/?gq=MST+Using+DSU)) [DEFER: ALL] | — |
| Manhattan Distance MST | 🟡 Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problemset/?search=1584)) [CORE] | — |
| Critical MST Edges | — | Find Critical and Pseudo-Critical Edges ([LC 1489](https://leetcode.com/problemset/?search=1489)) [DEFER: ALL] |
| Virtual Node MST | — | Optimize Water Distribution in a Village ([LC 1168](https://leetcode.com/problemset/?search=1168)) 🔒 [DEFER: ALL] |

### K. Advanced Graph Algorithms


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Strongly Connected Components | ✅ Kosaraju's Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Kosaraju%27s+Algorithm)) [STUDY: Google] | Tarjan's SCC Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Tarjan%27s+SCC+Algorithm)) [DEFER: ALL] |
| Bridges — Low-Link Values | ✅ Critical Connections in a Network ([LC 1192](https://leetcode.com/problemset/?search=1192)) [ADD: Google] | — |
| Articulation Points | ✅ Articulation Points ([GFG](https://www.geeksforgeeks.org/search/?gq=Articulation+Points)) [DEFER: ALL] | — |
| Eulerian Path — Hierholzer's Algorithm | — | Reconstruct Itinerary ([LC 332](https://leetcode.com/problemset/?search=332)) — Topic 23 [ADD: Google] [REPEAT]<br>Valid Arrangement of Pairs ([LC 2097](https://leetcode.com/problemset/?search=2097)) [DEFER: ALL] |
| Tree as Graph — Leaf Removal | — | Minimum Height Trees ([LC 310](https://leetcode.com/problemset/?search=310)) [ADD: Google] |
| Graph + Rerooting DP | — | Sum of Distances in Tree ([LC 834](https://leetcode.com/problemset/?search=834)) [DEFER: ALL] |
| Edge Direction Reversal | — | Reorder Routes to Make All Paths Lead to City Zero ([LC 1466](https://leetcode.com/problemset/?search=1466)) [DEFER: ALL] |
| Graph Coloring | — | M-Coloring Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=M-Coloring+Problem)) — Topic 23 [DEFER: ALL] [REPEAT] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Complete your existing unfinished problems first | Number of Enclaves ([LC 1020](https://leetcode.com/problemset/?search=1020))<br>Clone Graph ([LC 133](https://leetcode.com/problemset/?search=133))<br>Pacific Atlantic Water Flow ([LC 417](https://leetcode.com/problemset/?search=417))<br>Shortest Bridge ([LC 934](https://leetcode.com/problemset/?search=934))<br>Word Ladder II ([LC 126](https://leetcode.com/problemset/?search=126))<br>Open the Lock ([LC 752](https://leetcode.com/problemset/?search=752))<br>Network Delay Time ([LC 743](https://leetcode.com/problemset/?search=743))<br>Evaluate Division ([LC 399](https://leetcode.com/problemset/?search=399))<br>Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problemset/?search=1584))<br>Longest Increasing Path ([LC 329](https://leetcode.com/problemset/?search=329)) |
| 🔴 Must-do additions | Count Sub Islands ([LC 1905](https://leetcode.com/problemset/?search=1905))<br>Graph Valid Tree ([LC 261](https://leetcode.com/problemset/?search=261)) 🔒<br>Minimum Height Trees ([LC 310](https://leetcode.com/problemset/?search=310))<br>Bus Routes ([LC 815](https://leetcode.com/problemset/?search=815))<br>Path With Maximum Probability ([LC 1514](https://leetcode.com/problemset/?search=1514))<br>Minimum Obstacle Removal ([LC 2290](https://leetcode.com/problemset/?search=2290))<br>Shortest Path With Obstacle Elimination ([LC 1293](https://leetcode.com/problemset/?search=1293))<br>Reorder Routes ([LC 1466](https://leetcode.com/problemset/?search=1466)) |
| 🟡 Recommended | Longest Cycle ([LC 2360](https://leetcode.com/problemset/?search=2360))<br>Course Schedule IV ([LC 1462](https://leetcode.com/problemset/?search=1462))<br>Parallel Courses III ([LC 2050](https://leetcode.com/problemset/?search=2050))<br>Minimum Genetic Mutation ([LC 433](https://leetcode.com/problemset/?search=433))<br>Shortest Path With Alternating Colors ([LC 1129](https://leetcode.com/problemset/?search=1129)) |
| 🟢 Advanced | Shortest Path to Get All Keys ([LC 864](https://leetcode.com/problemset/?search=864))<br>Largest Color Value ([LC 1857](https://leetcode.com/problemset/?search=1857))<br>Sum of Distances in Tree ([LC 834](https://leetcode.com/problemset/?search=834))<br>Valid Arrangement of Pairs ([LC 2097](https://leetcode.com/problemset/?search=2097)) |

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
| Union by Rank | DSU Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=DSU+Implementation)) [STUDY: ALL] | — |
| Union by Size | DSU Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=DSU+Implementation)) [STUDY: ALL] [REPEAT] | — |
| Path Compression | DSU Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=DSU+Implementation)) [STUDY: ALL] [REPEAT] | — |
| Connected Components | Number of Provinces ([LC 547](https://leetcode.com/problemset/?search=547)) [CORE] [REPEAT] | Count Unreachable Pairs of Nodes ([LC 2316](https://leetcode.com/problemset/?search=2316)) [DEFER: ALL] |
| Connectivity Check | Find if Path Exists ([LC 1971](https://leetcode.com/problemset/?search=1971)) — Topic 24 [CORE] [REPEAT] | — |
| Minimum Operations | Number of Operations to Make Network Connected ([LC 1319](https://leetcode.com/problemset/?search=1319)) [ADD: Google, Amazon] | — |
| Dynamic Connectivity | — | The Earliest Moment When Everyone Become Friends ([LC 1101](https://leetcode.com/problemset/?search=1101)) 🔒 [DEFER: ALL] |

### B. Cycle Detection and Redundant Edges


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Undirected Cycle Detection | Redundant Connection ([LC 684](https://leetcode.com/problemset/?search=684)) — unfinished in Graph notes [CORE] | — |
| Directed Redundant Edge | — | Redundant Connection II ([LC 685](https://leetcode.com/problemset/?search=685)) [DEFER: ALL] |
| Tree Validation | Graph Valid Tree ([LC 261](https://leetcode.com/problemset/?search=261)) 🔒 — Topic 24 [CORE] [REPEAT] | — |
| Multiple Users and Shared Edges | — | Remove Max Number of Edges to Keep Graph Fully Traversable ([LC 1579](https://leetcode.com/problemset/?search=1579)) [DEFER: ALL] |

### C. DSU on Grids


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Static Islands | Number of Islands ([LC 200](https://leetcode.com/problemset/?search=200)) — BFS/DFS approach [CORE] [REPEAT] | DSU approach for the same problem |
| Dynamic Islands | Number of Islands II ([LC 305](https://leetcode.com/problemset/?search=305)) 🔒 [ADD: Google] | — |
| Merge Neighboring Components | Making a Large Island ([LC 827](https://leetcode.com/problemset/?search=827)) [ADD: Google] | — |
| Row and Column Mapping | Most Stones Removed With Same Row or Column ([LC 947](https://leetcode.com/problemset/?search=947)) [ADD: Google, Amazon] | — |
| Grid Partitioning | — | Regions Cut by Slashes ([LC 959](https://leetcode.com/problemset/?search=959)) [DEFER: ALL] |
| Reverse Processing | — | Bricks Falling When Hit ([LC 803](https://leetcode.com/problemset/?search=803)) [DEFER: ALL] |
| Threshold-Based Connectivity | Swim in Rising Water ([LC 778](https://leetcode.com/problemset/?search=778)) — Topic 17 [ADD: Google] [REPEAT] | Last Day Where You Can Still Cross ([LC 1970](https://leetcode.com/problemset/?search=1970)) [DEFER: ALL] |

### D. DSU + HashMap and String Grouping


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Merge Shared Identifiers | Accounts Merge ([LC 721](https://leetcode.com/problemset/?search=721)) [CORE] | — |
| Character Equivalence | — | Lexicographically Smallest Equivalent String ([LC 1061](https://leetcode.com/problemset/?search=1061)) [DEFER: ALL] |
| Equality and Inequality Constraints | — | Satisfiability of Equality Equations ([LC 990](https://leetcode.com/problemset/?search=990)) [ADD: Google] |
| Group Similar Strings | — | Similar String Groups ([LC 839](https://leetcode.com/problemset/?search=839)) [DEFER: ALL] |
| Group Swappable Indices | — | Smallest String With Swaps ([LC 1202](https://leetcode.com/problemset/?search=1202)) [ADD: Google] |
| Minimize Mismatches | — | Minimize Hamming Distance After Swap Operations ([LC 1722](https://leetcode.com/problemset/?search=1722)) [DEFER: ALL] |
| Sentence Similarity | — | Sentence Similarity II ([LC 737](https://leetcode.com/problemset/?search=737)) 🔒 [DEFER: ALL] |

### E. DSU + Minimum Spanning Tree


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Kruskal's Algorithm | Minimum Spanning Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Spanning+Tree)) [STUDY: Google] [REPEAT] | — |
| Manhattan Distance MST | Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problemset/?search=1584)) — unfinished in Graph notes [CORE] [REPEAT] | — |
| Virtual Node MST | Optimize Water Distribution ([LC 1168](https://leetcode.com/problemset/?search=1168)) 🔒 — Topic 24 [DEFER: ALL] [REPEAT] | — |
| Critical MST Edges | Critical and Pseudo-Critical Edges ([LC 1489](https://leetcode.com/problemset/?search=1489)) — Topic 24 [DEFER: ALL] [REPEAT] | — |
| Minimum Effort Connectivity | Path With Minimum Effort ([LC 1631](https://leetcode.com/problemset/?search=1631)) — Dijkstra approach [ADD: Google] [REPEAT] | Kruskal's approach for the same problem |

### F. DSU + Mathematics


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Common Prime Factors | Prime Factorization ([GFG](https://www.geeksforgeeks.org/search/?gq=Prime+Factorization)) — prerequisite [DEFER: ALL] | Largest Component Size by Common Factor ([LC 952](https://leetcode.com/problemset/?search=952)) [DEFER: ALL] |
| GCD-Based Connectivity | — | Graph Connectivity With Threshold ([LC 1627](https://leetcode.com/problemset/?search=1627)) [DEFER: ALL] |
| GCD-Based Sorting | — | GCD Sort of an Array ([LC 1998](https://leetcode.com/problemset/?search=1998)) [DEFER: ALL] |
| GCD Traversal | — | Greatest Common Divisor Traversal ([LC 2709](https://leetcode.com/problemset/?search=2709)) [DEFER: ALL] |

### G. Advanced DSU


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Weighted Union Find | Evaluate Division ([LC 399](https://leetcode.com/problemset/?search=399)) — Topic 24 [ADD: Google] [REPEAT] | Weighted DSU implementation [DEFER: ALL] |
| Offline Queries + Sorting | — | Checking Existence of Edge Length Limited Paths ([LC 1697](https://leetcode.com/problemset/?search=1697)) [DEFER: ALL] |
| Reverse Queries + Component Sum | — | Maximum Segment Sum After Removals ([LC 2382](https://leetcode.com/problemset/?search=2382)) [DEFER: ALL] |
| Component Aggregation | — | Minimum Cost Walk in Weighted Graph ([LC 3108](https://leetcode.com/problemset/?search=3108)) [DEFER: ALL] |
| Sorted Activation + DSU | — | Number of Good Paths ([LC 2421](https://leetcode.com/problemset/?search=2421)) [DEFER: ALL] |
| Time-Based Connectivity | — | Find All People With Secret ([LC 2092](https://leetcode.com/problemset/?search=2092)) [DEFER: ALL] |
| Component Infection | — | Minimize Malware Spread I ([LC 924](https://leetcode.com/problemset/?search=924)) [DEFER: ALL]<br>Minimize Malware Spread II ([LC 928](https://leetcode.com/problemset/?search=928)) [DEFER: ALL] |

Recommended priority


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Redundant Connection ([LC 684](https://leetcode.com/problemset/?search=684))<br>Count Unreachable Pairs ([LC 2316](https://leetcode.com/problemset/?search=2316))<br>Min Cost to Connect All Points ([LC 1584](https://leetcode.com/problemset/?search=1584))<br>Satisfiability of Equality Equations ([LC 990](https://leetcode.com/problemset/?search=990))<br>Lexicographically Smallest Equivalent String ([LC 1061](https://leetcode.com/problemset/?search=1061))<br>Smallest String With Swaps ([LC 1202](https://leetcode.com/problemset/?search=1202))<br>Evaluate Division — Weighted DSU ([LC 399](https://leetcode.com/problemset/?search=399))<br>Remove Maximum Edges ([LC 1579](https://leetcode.com/problemset/?search=1579)) |
| 🟡 Recommended | Regions Cut by Slashes ([LC 959](https://leetcode.com/problemset/?search=959))<br>Similar String Groups ([LC 839](https://leetcode.com/problemset/?search=839))<br>Minimize Hamming Distance ([LC 1722](https://leetcode.com/problemset/?search=1722))<br>Largest Component by Common Factor ([LC 952](https://leetcode.com/problemset/?search=952))<br>Last Day to Cross ([LC 1970](https://leetcode.com/problemset/?search=1970)) |
| 🟢 Advanced | Redundant Connection II ([LC 685](https://leetcode.com/problemset/?search=685))<br>Edge Length Limited Paths ([LC 1697](https://leetcode.com/problemset/?search=1697))<br>Number of Good Paths ([LC 2421](https://leetcode.com/problemset/?search=2421))<br>Bricks Falling When Hit ([LC 803](https://leetcode.com/problemset/?search=803))<br>Maximum Segment Sum After Removals ([LC 2382](https://leetcode.com/problemset/?search=2382)) |

## 26. Dynamic Programming (DP)

I reviewed your latest DP file. You have 55 entries covering 53 distinct problem statements, including alternative implementations of LIS and Matrix Chain Multiplication.


Your existing DP coverage is strong. The following comparison focuses on missing variations.

### A. 1D DP — Fibonacci and Non-Adjacent Choices


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Fibonacci Pattern | Climbing Stairs ([LC 70](https://leetcode.com/problemset/?search=70)) [CORE] [REPEAT] | Min Cost Climbing Stairs ([LC 746](https://leetcode.com/problemset/?search=746)) [CORE] |
| Minimum Jump Cost | Frog Jump ([GFG](https://www.geeksforgeeks.org/search/?gq=Frog+Jump)) [DEFER: ALL] [REPEAT]<br>Frog Jump with K Distance ([GFG](https://www.geeksforgeeks.org/search/?gq=Frog+Jump+with+K+Distance)) [DEFER: ALL] | — |
| Non-Adjacent Selection | House Robber I ([LC 198](https://leetcode.com/problemset/?search=198)) [CORE] [REPEAT] | Delete and Earn ([LC 740](https://leetcode.com/problemset/?search=740)) [ADD: Google] |
| Circular Selection | House Robber II ([LC 213](https://leetcode.com/problemset/?search=213)) [CORE] | Pizza With 3n Slices ([LC 1388](https://leetcode.com/problemset/?search=1388)) [DEFER: ALL] |
| Multiple Choices With Restrictions | Geek's Training ([GFG](https://www.geeksforgeeks.org/search/?gq=Geek%27s+Training)) [DEFER: ALL] | Paint House ([LC 256](https://leetcode.com/problemset/?search=256)) 🔒 [DEFER: ALL]<br>Paint House II ([LC 265](https://leetcode.com/problemset/?search=265)) 🔒 [DEFER: ALL] |
| String Decoding | Decode Ways ([LC 91](https://leetcode.com/problemset/?search=91)) — earlier Java notes [CORE] [REPEAT] | Decode Ways II ([LC 639](https://leetcode.com/problemset/?search=639)) [DEFER: ALL] |
| Minimum Cost Coverage | — | Minimum Cost for Tickets ([LC 983](https://leetcode.com/problemset/?search=983)) [ADD: Google, Amazon] |
| Counting Combinations | — | Domino and Tromino Tiling ([LC 790](https://leetcode.com/problemset/?search=790)) [DEFER: ALL] |

### B. Grid DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Paths | Unique Paths I ([LC 62](https://leetcode.com/problemset/?search=62)) [CORE] [REPEAT] | — |
| Paths With Obstacles | Unique Paths II ([LC 63](https://leetcode.com/problemset/?search=63)) [DEFER: ALL] [REPEAT] | — |
| Minimum Path Cost | Minimum Path Sum ([LC 64](https://leetcode.com/problemset/?search=64)) [CORE] [REPEAT] | — |
| Variable Row Length | Triangle ([LC 120](https://leetcode.com/problemset/?search=120)) [DEFER: ALL] [REPEAT] | — |
| Variable Starting Position | Minimum Falling Path Sum ([LC 931](https://leetcode.com/problemset/?search=931)) [DEFER: ALL] [REPEAT] | Minimum Falling Path Sum II ([LC 1289](https://leetcode.com/problemset/?search=1289)) [DEFER: ALL] |
| Two Moving Agents — 3D DP | Cherry Pickup II ([LC 1463](https://leetcode.com/problemset/?search=1463)) [DEFER: ALL] | Cherry Pickup I ([LC 741](https://leetcode.com/problemset/?search=741)) [DEFER: ALL] |
| Reverse Grid DP | — | Dungeon Game ([LC 174](https://leetcode.com/problemset/?search=174)) [ADD: Google] |
| Grid + Modulo State | — | Paths in Matrix Whose Sum Is Divisible by K ([LC 2435](https://leetcode.com/problemset/?search=2435)) [DEFER: ALL] |
| Grid + DFS Memoization | Longest Increasing Path in Matrix ([LC 329](https://leetcode.com/problemset/?search=329)) — Topic 24 [ADD: Google] [REPEAT] | Number of Increasing Paths in Grid ([LC 2328](https://leetcode.com/problemset/?search=2328)) [DEFER: ALL] |

### C. Subset Sum and 0/1 Knapsack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Subset Existence | Subset Sum Equals Target ([GFG](https://www.geeksforgeeks.org/search/?gq=Subset+Sum+Equals+Target)) [DEFER: ALL] | — |
| Equal Partition | Partition Equal Subset Sum ([LC 416](https://leetcode.com/problemset/?search=416)) [CORE] | — |
| Minimum Partition Difference | Minimum Subset Sum Difference ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Subset+Sum+Difference)) [DEFER: ALL] | Last Stone Weight II ([LC 1049](https://leetcode.com/problemset/?search=1049)) [DEFER: ALL] |
| Count Subsets | Perfect Sum Problem ([GFG](https://www.geeksforgeeks.org/search/?gq=Perfect+Sum+Problem)) [DEFER: ALL] [REPEAT] | — |
| Count Partitions | Partitions With Given Difference ([GFG](https://www.geeksforgeeks.org/search/?gq=Partitions+With+Given+Difference)) [DEFER: ALL] | — |
| Positive and Negative Assignment | Target Sum ([LC 494](https://leetcode.com/problemset/?search=494)) [ADD: Google] [REPEAT] | — |
| 0/1 Knapsack | 0/1 Knapsack ([GFG](https://www.geeksforgeeks.org/search/?gq=0%2F1+Knapsack)) [STUDY: ALL] | — |
| Two-Capacity Knapsack | — | Ones and Zeroes ([LC 474](https://leetcode.com/problemset/?search=474)) [ADD: Google] |
| Capacity + Profit Constraints | — | Profitable Schemes ([LC 879](https://leetcode.com/problemset/?search=879)) [DEFER: ALL] |

### D. Unbounded Knapsack


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Minimum Number of Items | Coin Change I ([LC 322](https://leetcode.com/problemset/?search=322)) [CORE] [REPEAT] | Perfect Squares ([LC 279](https://leetcode.com/problemset/?search=279)) [ADD: Amazon] |
| Count Unordered Combinations | Coin Change II ([LC 518](https://leetcode.com/problemset/?search=518)) [CORE] | — |
| Count Ordered Combinations | — | Combination Sum IV ([LC 377](https://leetcode.com/problemset/?search=377)) [DEFER: ALL] [REPEAT] |
| Unlimited Item Selection | Unbounded Knapsack ([GFG](https://www.geeksforgeeks.org/search/?gq=Unbounded+Knapsack)) [STUDY: Google] | — |
| Maximum Profit From Cutting | Rod Cutting ([GFG](https://www.geeksforgeeks.org/search/?gq=Rod+Cutting)) [DEFER: ALL] | Integer Break ([LC 343](https://leetcode.com/problemset/?search=343)) [DEFER: ALL] |
| Fixed Number of Selections | — | Number of Dice Rolls With Target Sum ([LC 1155](https://leetcode.com/problemset/?search=1155)) [DEFER: ALL] |

### E. String DP — Longest Common Subsequence


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LCS Length | Longest Common Subsequence ([LC 1143](https://leetcode.com/problemset/?search=1143)) [CORE] | Uncrossed Lines ([LC 1035](https://leetcode.com/problemset/?search=1035)) — equivalent pattern [DEFER: ALL] |
| LCS Reconstruction | Print LCS ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+LCS)) — related variation [DEFER: ALL] | — |
| Contiguous Matching | Longest Common Substring ([GFG](https://www.geeksforgeeks.org/search/?gq=Longest+Common+Substring)) [DEFER: ALL] | Maximum Length of Repeated Subarray ([LC 718](https://leetcode.com/problemset/?search=718)) [DEFER: ALL] |
| Shortest Common Supersequence | Shortest Common Supersequence ([LC 1092](https://leetcode.com/problemset/?search=1092)) [DEFER: ALL] | — |
| Minimum Insertions and Deletions | Minimum Insertions and Deletions ([GFG](https://www.geeksforgeeks.org/search/?gq=Minimum+Insertions+and+Deletions)) [DEFER: ALL] | Delete Operation for Two Strings ([LC 583](https://leetcode.com/problemset/?search=583)) [DEFER: ALL] |
| Weighted Deletion | — | Minimum ASCII Delete Sum for Two Strings ([LC 712](https://leetcode.com/problemset/?search=712)) [DEFER: ALL] |

### F. String DP — Palindromes


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LCS With Reversed String | Longest Palindromic Subsequence ([LC 516](https://leetcode.com/problemset/?search=516)) [ADD: Google] | — |
| Minimum Insertions | Minimum Insertions to Make Palindrome ([LC 1312](https://leetcode.com/problemset/?search=1312)) [DEFER: ALL] | — |
| Palindromic Substring | Longest Palindromic Substring ([LC 5](https://leetcode.com/problemset/?search=5)) — Topic 8 [CORE] [REPEAT] | — |
| Count Palindromic Substrings | Palindromic Substrings ([LC 647](https://leetcode.com/problemset/?search=647)) — Topic 8 [ADD: Google] [REPEAT] | — |
| Minimum Palindrome Cuts | Palindrome Partitioning II ([LC 132](https://leetcode.com/problemset/?search=132)) [ADD: Google] | Palindrome Partitioning III ([LC 1278](https://leetcode.com/problemset/?search=1278)) [DEFER: ALL] |
| Count Distinct Palindromic Subsequences | — | Count Different Palindromic Subsequences ([LC 730](https://leetcode.com/problemset/?search=730)) [DEFER: ALL] |

### G. String DP — Matching and Transformation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Count Subsequences | Distinct Subsequences ([LC 115](https://leetcode.com/problemset/?search=115)) [ADD: Google] | Distinct Subsequences II ([LC 940](https://leetcode.com/problemset/?search=940)) [DEFER: ALL] |
| Insert, Delete and Replace | Edit Distance ([LC 72](https://leetcode.com/problemset/?search=72)) [CORE] | — |
| Wildcard Matching | Wildcard Matching ([LC 44](https://leetcode.com/problemset/?search=44)) [ADD: Google] [REPEAT] | — |
| Regular Expression Matching | Regular Expression Matching ([LC 10](https://leetcode.com/problemset/?search=10)) — original recursion collection [ADD: Google] [REPEAT] | — |
| Interleaving Two Strings | — | Interleaving String ([LC 97](https://leetcode.com/problemset/?search=97)) [ADD: Google] |
| Dictionary Segmentation | Word Break I ([LC 139](https://leetcode.com/problemset/?search=139)) — Topic 22 [CORE] [REPEAT] | Extra Characters in a String ([LC 2707](https://leetcode.com/problemset/?search=2707)) [DEFER: ALL] |
| Recursive String Partitioning | — | Scramble String ([LC 87](https://leetcode.com/problemset/?search=87)) [DEFER: ALL] |

### H. Stock DP — State Machine


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| One Transaction | Stock I ([LC 121](https://leetcode.com/problemset/?search=121)) [CORE] [REPEAT] | — |
| Unlimited Transactions | Stock II ([LC 122](https://leetcode.com/problemset/?search=122)) [ADD: Amazon, Apple] [REPEAT] | — |
| Maximum Two Transactions | Stock III ([LC 123](https://leetcode.com/problemset/?search=123)) [DEFER: ALL] | — |
| Maximum K Transactions | Stock IV ([LC 188](https://leetcode.com/problemset/?search=188)) [DEFER: ALL] | — |
| Cooldown Restriction | Stock With Cooldown ([LC 309](https://leetcode.com/problemset/?search=309)) [CORE] | — |
| Transaction Fee | Stock With Transaction Fee ([LC 714](https://leetcode.com/problemset/?search=714)) [ADD: Amazon] | — |

Coverage complete for the six classic stock DP variations.

### I. Longest Increasing Subsequence — LIS


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| LIS Length | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problemset/?search=300)) [CORE] [REPEAT] | — |
| LIS Reconstruction | Print LIS ([GFG](https://www.geeksforgeeks.org/search/?gq=Print+LIS)) [DEFER: ALL] | — |
| LIS + Binary Search | LIS ([LC 300](https://leetcode.com/problemset/?search=300)) — empty implementation in your file [CORE] [REPEAT] | Russian Doll Envelopes ([LC 354](https://leetcode.com/problemset/?search=354)) [ADD: Google] [REPEAT] |
| Divisibility Condition | Largest Divisible Subset ([LC 368](https://leetcode.com/problemset/?search=368)) [DEFER: ALL] | — |
| String-Based LIS | Longest String Chain ([LC 1048](https://leetcode.com/problemset/?search=1048)) [DEFER: ALL] | — |
| Increasing + Decreasing | Longest Bitonic Subsequence ([GFG](https://www.geeksforgeeks.org/search/?gq=Longest+Bitonic+Subsequence)) [DEFER: ALL] | Minimum Removals to Make Mountain Array ([LC 1671](https://leetcode.com/problemset/?search=1671)) [DEFER: ALL] |
| Count LIS | Number of LIS ([LC 673](https://leetcode.com/problemset/?search=673)) [ADD: Google] | — |
| Arithmetic Subsequence | — | Longest Arithmetic Subsequence ([LC 1027](https://leetcode.com/problemset/?search=1027)) [DEFER: ALL]<br>Longest Arithmetic Subsequence of Given Difference ([LC 1218](https://leetcode.com/problemset/?search=1218)) [DEFER: ALL] |
| Maximum Sum LIS | — | Maximum Sum Increasing Subsequence ([GFG](https://www.geeksforgeeks.org/search/?gq=Maximum+Sum+Increasing+Subsequence)) [DEFER: ALL] |
| Two-Dimensional LIS | — | Best Team With No Conflicts ([LC 1626](https://leetcode.com/problemset/?search=1626)) [DEFER: ALL] |

### J. Interval DP and Partition DP


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Matrix Chain Multiplication | Matrix Chain Multiplication ([GFG](https://www.geeksforgeeks.org/search/?gq=Matrix+Chain+Multiplication)) [STUDY: Google] | Minimum Score Triangulation of Polygon ([LC 1039](https://leetcode.com/problemset/?search=1039)) [DEFER: ALL] |
| Minimum Cutting Cost | Minimum Cost to Cut a Stick ([LC 1547](https://leetcode.com/problemset/?search=1547)) [ADD: Google] | — |
| Choose Last Operation | Burst Balloons ([LC 312](https://leetcode.com/problemset/?search=312)) [ADD: Google] | — |
| Boolean Parenthesization | Evaluate Boolean Expression to True ([GFG](https://www.geeksforgeeks.org/search/?gq=Evaluate+Boolean+Expression+to+True)) [DEFER: ALL] | — |
| Minimum Partition Cuts | Palindrome Partitioning II ([LC 132](https://leetcode.com/problemset/?search=132)) [ADD: Google] [REPEAT] | — |
| Maximum Partition Score | Partition Array for Maximum Sum ([LC 1043](https://leetcode.com/problemset/?search=1043)) [DEFER: ALL] | — |
| Merge Adjacent Groups | — | Minimum Cost to Merge Stones ([LC 1000](https://leetcode.com/problemset/?search=1000)) [DEFER: ALL] |
| Interval State Compression | — | Strange Printer ([LC 664](https://leetcode.com/problemset/?search=664)) [DEFER: ALL]<br>Remove Boxes ([LC 546](https://leetcode.com/problemset/?search=546)) [DEFER: ALL] |

### K. Matrix DP — Rectangles and Squares


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Histogram Conversion | Largest Rectangle in Histogram ([LC 84](https://leetcode.com/problemset/?search=84)) [CORE] [REPEAT] | — |
| Maximum Rectangle | Maximal Rectangle ([LC 85](https://leetcode.com/problemset/?search=85)) [ADD: Google] [REPEAT] | Count Submatrices With All Ones ([LC 1504](https://leetcode.com/problemset/?search=1504)) [DEFER: ALL] [REPEAT] |
| Count Squares | Count Square Submatrices With All Ones ([LC 1277](https://leetcode.com/problemset/?search=1277)) [DEFER: ALL] [REPEAT] | Maximal Square ([LC 221](https://leetcode.com/problemset/?search=221)) [ADD: Google] [REPEAT] |
| Directional Matrix DP | — | Largest Plus Sign ([LC 764](https://leetcode.com/problemset/?search=764)) [DEFER: ALL] |

### L. Tree DP


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Take or Skip | House Robber III ([LC 337](https://leetcode.com/problemset/?search=337)) [ADD: Google] [REPEAT] | — |
| Maximum Path Contribution | Binary Tree Maximum Path Sum ([LC 124](https://leetcode.com/problemset/?search=124)) [CORE] [REPEAT] | — |
| Multiple Node States | Binary Tree Cameras ([LC 968](https://leetcode.com/problemset/?search=968)) [ADD: Google] [REPEAT] | — |
| Rerooting DP | Sum of Distances in Tree ([LC 834](https://leetcode.com/problemset/?search=834)) [DEFER: ALL] [REPEAT] | — |
| Tree DP + Character Constraints | — | Longest Path With Different Adjacent Characters ([LC 2246](https://leetcode.com/problemset/?search=2246)) [DEFER: ALL] |

### M. Advanced DP — Missing Patterns


| Pattern | Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Bitmask DP | Partition to K Equal Sum Subsets ([LC 698](https://leetcode.com/problemset/?search=698)) — Topic 5 [ADD: Google] [REPEAT] | — |
| DP + Monotonic Deque | Jump Game VI ([LC 1696](https://leetcode.com/problemset/?search=1696)) — Topic 16 [ADD: Google] [REPEAT] | — |
| DP + Binary Search | Maximum Profit in Job Scheduling ([LC 1235](https://leetcode.com/problemset/?search=1235)) — Topic 10 [ADD: Google] [REPEAT] | — |
| Digit DP | — | Number of Digit One ([LC 233](https://leetcode.com/problemset/?search=233)) [DEFER: ALL]<br>Numbers With Repeated Digits ([LC 1012](https://leetcode.com/problemset/?search=1012)) [DEFER: ALL] |
| Probability DP | — | Knight Probability in Chessboard ([LC 688](https://leetcode.com/problemset/?search=688)) [DEFER: ALL]<br>New 21 Game ([LC 837](https://leetcode.com/problemset/?search=837)) [DEFER: ALL] |
| Game Theory DP | — | Predict the Winner ([LC 486](https://leetcode.com/problemset/?search=486)) [DEFER: ALL]<br>Stone Game I ([LC 877](https://leetcode.com/problemset/?search=877)) [DEFER: ALL]<br>Stone Game II ([LC 1140](https://leetcode.com/problemset/?search=1140)) [DEFER: ALL]<br>Stone Game III ([LC 1406](https://leetcode.com/problemset/?search=1406)) [DEFER: ALL] |
| Catalan Number DP | Unique BSTs ([LC 96](https://leetcode.com/problemset/?search=96)) — Topic 21 [ADD: Google] [REPEAT] | — |
| DP + HashMap | — | Arithmetic Slices II ([LC 446](https://leetcode.com/problemset/?search=446)) [DEFER: ALL] |
| DP + Prefix Sum | — | K Inverse Pairs Array ([LC 629](https://leetcode.com/problemset/?search=629)) [DEFER: ALL] |

Recommended priority — Missing problems


| Priority | Problems |
| --- | --- |
| 🔴 Must do | Min Cost Climbing Stairs ([LC 746](https://leetcode.com/problemset/?search=746))<br>Delete and Earn ([LC 740](https://leetcode.com/problemset/?search=740))<br>Minimum Cost for Tickets ([LC 983](https://leetcode.com/problemset/?search=983))<br>Perfect Squares ([LC 279](https://leetcode.com/problemset/?search=279))<br>Combination Sum IV ([LC 377](https://leetcode.com/problemset/?search=377))<br>Ones and Zeroes ([LC 474](https://leetcode.com/problemset/?search=474))<br>Last Stone Weight II ([LC 1049](https://leetcode.com/problemset/?search=1049))<br>Interleaving String ([LC 97](https://leetcode.com/problemset/?search=97))<br>Maximal Square ([LC 221](https://leetcode.com/problemset/?search=221))<br>LIS Binary Search Approach ([LC 300](https://leetcode.com/problemset/?search=300))<br>Russian Doll Envelopes ([LC 354](https://leetcode.com/problemset/?search=354))<br>Longest Arithmetic Subsequence ([LC 1027](https://leetcode.com/problemset/?search=1027))<br>Predict the Winner ([LC 486](https://leetcode.com/problemset/?search=486)) |
| 🟡 Recommended | Dungeon Game ([LC 174](https://leetcode.com/problemset/?search=174))<br>Cherry Pickup I ([LC 741](https://leetcode.com/problemset/?search=741))<br>Minimum Falling Path Sum II ([LC 1289](https://leetcode.com/problemset/?search=1289))<br>Dice Rolls With Target Sum ([LC 1155](https://leetcode.com/problemset/?search=1155))<br>Minimum ASCII Delete Sum ([LC 712](https://leetcode.com/problemset/?search=712))<br>Minimum Score Triangulation ([LC 1039](https://leetcode.com/problemset/?search=1039))<br>Stone Game II ([LC 1140](https://leetcode.com/problemset/?search=1140))<br>Knight Probability ([LC 688](https://leetcode.com/problemset/?search=688)) |
| 🟢 Advanced | Digit One ([LC 233](https://leetcode.com/problemset/?search=233))<br>New 21 Game ([LC 837](https://leetcode.com/problemset/?search=837))<br>Remove Boxes ([LC 546](https://leetcode.com/problemset/?search=546))<br>Strange Printer ([LC 664](https://leetcode.com/problemset/?search=664))<br>Minimum Cost to Merge Stones ([LC 1000](https://leetcode.com/problemset/?search=1000)) |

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
| Basic Implementation | Fenwick Tree fundamentals [STUDY: Google] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problemset/?search=307)) [ADD: Google] |
| Point Update + Range Sum | Range Sum Query – Immutable ([LC 303](https://leetcode.com/problemset/?search=303)) — prerequisite [CORE] [REPEAT] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problemset/?search=307)) [ADD: Google] [REPEAT] |
| Frequency Counting | Count Inversions ([GFG](https://www.geeksforgeeks.org/search/?gq=Count+Inversions)) — Merge Sort approach [STUDY: Google] [REPEAT] | Fenwick Tree approach |
| Coordinate Compression + BIT | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problemset/?search=315)) — Topic 18 [ADD: Google] [REPEAT] | Create Sorted Array Through Instructions ([LC 1649](https://leetcode.com/problemset/?search=1649)) [DEFER: ALL] |
| Range Frequency Counting | Reverse Pairs ([LC 493](https://leetcode.com/problemset/?search=493)) — Topic 2 [ADD: Google] [REPEAT] | Count of Range Sum ([LC 327](https://leetcode.com/problemset/?search=327)) [ADD: Google] |
| Two-Dimensional BIT | Range Sum Query 2D – Immutable ([LC 304](https://leetcode.com/problemset/?search=304)) [ADD: Google, OpenAI] [REPEAT] | Range Sum Query 2D – Mutable ([LC 308](https://leetcode.com/problemset/?search=308)) 🔒 [DEFER: ALL] |
| Dynamic Ranking | — | Queries on a Permutation With Key ([LC 1409](https://leetcode.com/problemset/?search=1409)) [DEFER: ALL] |
| BIT + Team Counting | — | Count Number of Teams ([LC 1395](https://leetcode.com/problemset/?search=1395)) [DEFER: ALL] |

### B. Segment Tree


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Build, Query and Update | Segment Tree fundamentals [STUDY: Google] | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problemset/?search=307)) [ADD: Google] [REPEAT] |
| Range Minimum Query | — | Range Minimum Query ([GFG](https://www.geeksforgeeks.org/search/?gq=Range+Minimum+Query)) [DEFER: ALL] |
| Range Maximum Query | — | Range Maximum Query ([GFG](https://www.geeksforgeeks.org/search/?gq=Range+Maximum+Query)) [DEFER: ALL] |
| Range GCD | — | GCD of a Given Range ([GFG](https://www.geeksforgeeks.org/search/?gq=GCD+of+a+Given+Range)) [DEFER: ALL] |
| Maximum Subarray Sum | Maximum Subarray ([LC 53](https://leetcode.com/problemset/?search=53)) — Kadane's approach [CORE] [REPEAT] | Maximum Subarray Sum in Given Range ([GFG](https://www.geeksforgeeks.org/search/?gq=Maximum+Subarray+Sum+in+Given+Range)) [DEFER: ALL] |
| Frequency-Based Queries | — | Range Frequency Queries ([LC 2080](https://leetcode.com/problemset/?search=2080)) [DEFER: ALL] |
| Segment Tree + LIS | Longest Increasing Subsequence ([LC 300](https://leetcode.com/problemset/?search=300)) [CORE] [REPEAT] | Longest Increasing Subsequence II ([LC 2407](https://leetcode.com/problemset/?search=2407)) [DEFER: ALL] |
| Custom Node Information | — | Longest Substring of One Repeating Character ([LC 2213](https://leetcode.com/problemset/?search=2213)) [DEFER: ALL] |
| Segment Tree + DP | — | Maximum Sum of Subsequence With Non-Adjacent Elements ([LC 3165](https://leetcode.com/problemset/?search=3165)) [DEFER: ALL] |

### C. Lazy Propagation


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Range Update + Range Query | Difference Array — Topic 7 | Lazy Propagation in Segment Tree ([GFG](https://www.geeksforgeeks.org/search/?gq=Lazy+Propagation+in+Segment+Tree)) [DEFER: ALL] |
| Range Assignment | — | Falling Squares ([LC 699](https://leetcode.com/problemset/?search=699)) [DEFER: ALL] |
| Range Bit Flipping | — | Handling Sum Queries After Update ([LC 2569](https://leetcode.com/problemset/?search=2569)) [DEFER: ALL] |
| Dynamic Range Coverage | Range Module ([LC 715](https://leetcode.com/problemset/?search=715)) — Topic 11 [DEFER: ALL] [REPEAT] | Count Integers in Intervals ([LC 2276](https://leetcode.com/problemset/?search=2276)) [DEFER: ALL] |
| Range Maximum Overlap | My Calendar III ([LC 732](https://leetcode.com/problemset/?search=732)) — Topic 11 [DEFER: ALL] [REPEAT] | — |
| Range Coverage + Sweep Line | — | Rectangle Area II ([LC 850](https://leetcode.com/problemset/?search=850)) [DEFER: ALL] |

### D. Sparse Table


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Static Range Minimum Query | — | Sparse Table Implementation ([GFG](https://www.geeksforgeeks.org/search/?gq=Sparse+Table+Implementation)) [DEFER: ALL] |
| Static Range Maximum Query | — | Range Maximum Using Sparse Table ([GFG](https://www.geeksforgeeks.org/search/?gq=Range+Maximum+Using+Sparse+Table)) [DEFER: ALL] |
| Static Range GCD | — | Range GCD Queries ([GFG](https://www.geeksforgeeks.org/search/?gq=Range+GCD+Queries)) [DEFER: ALL] |
| Binary Lifting | — | Kth Ancestor of a Tree Node ([LC 1483](https://leetcode.com/problemset/?search=1483)) [ADD: Google] |
| Repeated Function Application | — | Maximize Value of Function in a Ball Passing Game ([LC 2836](https://leetcode.com/problemset/?search=2836)) [DEFER: ALL] |

### E. Ordered Set and Ordered Map

For Python, learn bisect, SortedList, SortedSet and SortedDict. The last three come from the sortedcontainers package.


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Ordered Window | Contains Duplicate II ([LC 219](https://leetcode.com/problemset/?search=219)) [DEFER: ALL] [REPEAT] | Contains Duplicate III ([LC 220](https://leetcode.com/problemset/?search=220)) [ADD: Google] |
| Dynamic Median | Sliding Window Median ([LC 480](https://leetcode.com/problemset/?search=480)) — Topic 9 [ADD: Google] [REPEAT] | — |
| Dynamic Interval Insertion | My Calendar I ([LC 729](https://leetcode.com/problemset/?search=729)) — Topic 11 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Dynamic Interval Merging | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problemset/?search=352)) — Topic 11 [DEFER: ALL] [REPEAT] | — |
| Floor and Ceiling Lookup | — | Minimum Absolute Difference Between Elements With Constraint ([LC 2817](https://leetcode.com/problemset/?search=2817)) [DEFER: ALL] |
| Ordered Prefix Sum | — | Max Sum of Rectangle No Larger Than K ([LC 363](https://leetcode.com/problemset/?search=363)) [DEFER: ALL] |
| Dynamic Sorted Ranking | — | Design a Food Rating System ([LC 2353](https://leetcode.com/problemset/?search=2353)) [DEFER: ALL] |
| Multiple Ordered Sets | — | Design a Number Container System ([LC 2349](https://leetcode.com/problemset/?search=2349)) [DEFER: ALL] |
| Dynamic Stock Prices | — | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problemset/?search=2034)) [DEFER: ALL] |
| Nearest Available Position | — | Exam Room ([LC 855](https://leetcode.com/problemset/?search=855)) [DEFER: ALL] |

### F. Coordinate Compression


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Rank Conversion | — | Rank Transform of an Array ([LC 1331](https://leetcode.com/problemset/?search=1331)) [ADD: Google] |
| Rank + Frequency | — | How Many Numbers Are Smaller Than the Current Number ([LC 1365](https://leetcode.com/problemset/?search=1365)) [DEFER: ALL] |
| Index Compression + Fenwick Tree | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problemset/?search=315)) [ADD: Google] [REPEAT] | — |
| Coordinate Compression + Segment Tree | Falling Squares ([LC 699](https://leetcode.com/problemset/?search=699)) [DEFER: ALL] [REPEAT] | — |
| Matrix Ranking + DSU | — | Rank Transform of a Matrix ([LC 1632](https://leetcode.com/problemset/?search=1632)) [DEFER: ALL] |

### G. Square Root Decomposition and Offline Queries


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Square Root Decomposition | Range Sum Query – Mutable ([LC 307](https://leetcode.com/problemset/?search=307)) [ADD: Google] [REPEAT] | Square Root Decomposition ([GFG](https://www.geeksforgeeks.org/search/?gq=Square+Root+Decomposition)) [DEFER: ALL] |
| Offline Range Queries | — | Mo's Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Mo%27s+Algorithm)) [DEFER: ALL] |
| Offline Queries + Sorting | Edge Length Limited Paths ([LC 1697](https://leetcode.com/problemset/?search=1697)) — Topic 25 [DEFER: ALL] [REPEAT] | Maximum Sum Queries ([LC 2736](https://leetcode.com/problemset/?search=2736)) [DEFER: ALL] |

### H. Advanced Data Structure Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Skip List | — | Design Skiplist ([LC 1206](https://leetcode.com/problemset/?search=1206)) [DEFER: ALL] |
| Randomized Set | — | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problemset/?search=380)) [CORE] |
| Randomized Multiset | — | Insert Delete GetRandom O(1) — Duplicates Allowed ([LC 381](https://leetcode.com/problemset/?search=381)) [ADD: Google, OpenAI] |
| Frequency Buckets + DLL | LFU Cache ([LC 460](https://leetcode.com/problemset/?search=460)) — Topic 13 [ADD: Google, Amazon, OpenAI] [REPEAT] | All O(1) Data Structure ([LC 432](https://leetcode.com/problemset/?search=432)) [DEFER: ALL] |
| Persistent Versioning | Snapshot Array ([LC 1146](https://leetcode.com/problemset/?search=1146)) — Topic 10 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |

Recommended priority — In this order


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Range Sum Query – Mutable, Fenwick Tree ([LC 307](https://leetcode.com/problemset/?search=307)) | 🔴 Must do |
| 2 | Range Sum Query – Mutable, Segment Tree ([LC 307](https://leetcode.com/problemset/?search=307)) | 🔴 Must do |
| 3 | Range Minimum Query ([GFG](https://www.geeksforgeeks.org/search/?gq=Range+Minimum+Query)) | 🔴 Must do |
| 4 | Rank Transform of an Array ([LC 1331](https://leetcode.com/problemset/?search=1331)) | 🔴 Must do |
| 5 | Count of Smaller Numbers After Self ([LC 315](https://leetcode.com/problemset/?search=315)) | 🔴 Must do |
| 6 | Count of Range Sum ([LC 327](https://leetcode.com/problemset/?search=327)) | 🔴 Must do |
| 7 | Contains Duplicate III ([LC 220](https://leetcode.com/problemset/?search=220)) | 🔴 Must do |
| 8 | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problemset/?search=380)) | 🔴 Must do |
| 9 | Lazy Propagation ([GFG](https://www.geeksforgeeks.org/search/?gq=Lazy+Propagation)) | 🟡 Recommended |
| 10 | Falling Squares ([LC 699](https://leetcode.com/problemset/?search=699)) | 🟡 Recommended |
| 11 | Kth Ancestor of Tree Node ([LC 1483](https://leetcode.com/problemset/?search=1483)) | 🟡 Recommended |
| 12 | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problemset/?search=2034)) | 🟡 Recommended |
| 13 | Longest Increasing Subsequence II ([LC 2407](https://leetcode.com/problemset/?search=2407)) | 🟡 Recommended |
| 14 | Range Module ([LC 715](https://leetcode.com/problemset/?search=715)) | 🟢 Advanced |
| 15 | All O(1) Data Structure ([LC 432](https://leetcode.com/problemset/?search=432)) | 🟢 Advanced |
| 16 | Design Skiplist ([LC 1206](https://leetcode.com/problemset/?search=1206)) | 🟢 Advanced |
| 17 | Mo's Algorithm ([GFG](https://www.geeksforgeeks.org/search/?gq=Mo%27s+Algorithm)) | 🟢 Advanced |

## 28. Design Problems

These are coding interview data structure design problems, separate from high-level system design and object-oriented design.

### A. HashMap and HashSet Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Custom HashSet | — | Design HashSet ([LC 705](https://leetcode.com/problemset/?search=705)) [CORE] |
| Custom HashMap | — | Design HashMap ([LC 706](https://leetcode.com/problemset/?search=706)) [CORE] |
| HashMap + Array | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problemset/?search=380)) — Topic 27 [CORE] [REPEAT] | — |
| HashMap + Index Set | Randomized Collection ([LC 381](https://leetcode.com/problemset/?search=381)) — Topic 27 [ADD: Google, OpenAI] [REPEAT] | — |
| HashMap + Multiple Collections | Number Container System ([LC 2349](https://leetcode.com/problemset/?search=2349)) — Topic 27 [DEFER: ALL] [REPEAT] | — |
| Bidirectional Mapping | — | Encode and Decode TinyURL ([LC 535](https://leetcode.com/problemset/?search=535)) [DEFER: ALL] |
| HashMap + Aggregation | — | Design Underground System ([LC 1396](https://leetcode.com/problemset/?search=1396)) [ADD: Google, Amazon, OpenAI] |
| HashMap + Frequency | — | Frequency Tracker ([LC 2671](https://leetcode.com/problemset/?search=2671)) [ADD: OpenAI] |

### B. Cache Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| HashMap + Doubly Linked List | LRU Cache ([LC 146](https://leetcode.com/problemset/?search=146)) [CORE] [REPEAT] | — |
| HashMap + Frequency Buckets + DLL | LFU Cache ([LC 460](https://leetcode.com/problemset/?search=460)) — Topic 13 [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Constant-Time Frequency Tracking | All O(1) Data Structure ([LC 432](https://leetcode.com/problemset/?search=432)) — Topic 27 [DEFER: ALL] [REPEAT] | — |
| Time-Based Expiration | — | Cache With Time Limit ([LC 2622](https://leetcode.com/problemset/?search=2622)) — JavaScript-specific [ADD: OpenAI] |
| Token Expiration | — | Design Authentication Manager ([LC 1797](https://leetcode.com/problemset/?search=1797)) [ADD: OpenAI] |

### C. Stack, Queue and Deque Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Minimum Tracking | Min Stack ([LC 155](https://leetcode.com/problemset/?search=155)) [CORE] [REPEAT] | — |
| Maximum Tracking | Max Stack ([LC 716](https://leetcode.com/problemset/?search=716)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Frequency Tracking | Maximum Frequency Stack ([LC 895](https://leetcode.com/problemset/?search=895)) [DEFER: ALL] [REPEAT] | — |
| Lazy Increment | Stack With Increment Operation ([LC 1381](https://leetcode.com/problemset/?search=1381)) [DEFER: ALL] [REPEAT] | — |
| Queue Using Stacks | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problemset/?search=232)) [CORE] [REPEAT] | — |
| Stack Using Queues | Implement Stack Using Queues ([LC 225](https://leetcode.com/problemset/?search=225)) [DEFER: ALL] [REPEAT] | — |
| Circular Buffer | Design Circular Queue ([LC 622](https://leetcode.com/problemset/?search=622)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT]<br>Design Circular Deque ([LC 641](https://leetcode.com/problemset/?search=641)) [DEFER: ALL] [REPEAT] | — |
| Two Deques | Front Middle Back Queue ([LC 1670](https://leetcode.com/problemset/?search=1670)) [DEFER: ALL] [REPEAT] | — |
| Multiple Stacks | Dinner Plate Stacks ([LC 1172](https://leetcode.com/problemset/?search=1172)) [DEFER: ALL] [REPEAT] | — |
| Multiple Queues | — | Design a Router ([LC 3508](https://leetcode.com/problemset/?search=3508)) [ADD: OpenAI] |

### D. Data Stream Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Running Median | Find Median From Data Stream ([LC 295](https://leetcode.com/problemset/?search=295)) [CORE] [REPEAT] | — |
| Running Kth Largest | Kth Largest Element in a Stream ([LC 703](https://leetcode.com/problemset/?search=703)) [DEFER: ALL] [REPEAT] | — |
| Moving Average | Moving Average From Data Stream ([LC 346](https://leetcode.com/problemset/?search=346)) 🔒 [ADD: Apple, OpenAI] [REPEAT] | — |
| Sliding Time Window | Number of Recent Calls ([LC 933](https://leetcode.com/problemset/?search=933)) [CORE] [REPEAT] | — |
| Hit Counter | Design Hit Counter ([LC 362](https://leetcode.com/problemset/?search=362)) 🔒 [ADD: Amazon, OpenAI] [REPEAT] | — |
| First Unique Element | First Non-Repeating Character in Stream ([GFG](https://www.geeksforgeeks.org/search/?gq=First+Non-Repeating+Character+in+Stream)) [DEFER: ALL] [REPEAT] | First Unique Number ([LC 1429](https://leetcode.com/problemset/?search=1429)) 🔒 [DEFER: ALL] |
| Prefix Product | — | Product of the Last K Numbers ([LC 1352](https://leetcode.com/problemset/?search=1352)) [ADD: Google, Amazon, OpenAI] |
| Ordered Data Stream | — | Design an Ordered Stream ([LC 1656](https://leetcode.com/problemset/?search=1656)) [DEFER: ALL] |
| Rate Limiting | — | Logger Rate Limiter ([LC 359](https://leetcode.com/problemset/?search=359)) 🔒 [CORE] |
| Stream Statistics | — | Finding MK Average ([LC 1825](https://leetcode.com/problemset/?search=1825)) [DEFER: ALL] |
| Dynamic Interval Stream | Data Stream as Disjoint Intervals ([LC 352](https://leetcode.com/problemset/?search=352)) [DEFER: ALL] [REPEAT] | — |

### E. Time-Based and Version-Based Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Timestamp + Binary Search | Time Based Key-Value Store ([LC 981](https://leetcode.com/problemset/?search=981)) [CORE] [REPEAT] | — |
| Snapshot Versioning | Snapshot Array ([LC 1146](https://leetcode.com/problemset/?search=1146)) [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Dynamic Price Tracking | Stock Price Fluctuation ([LC 2034](https://leetcode.com/problemset/?search=2034)) [DEFER: ALL] [REPEAT] | — |
| Time-Based Aggregation | — | Tweet Counts Per Frequency ([LC 1348](https://leetcode.com/problemset/?search=1348)) [DEFER: ALL] |
| Log Storage | — | Design Log Storage System ([LC 635](https://leetcode.com/problemset/?search=635)) 🔒 [DEFER: ALL] |
| Versioned Text Editing | — | Design a Text Editor ([LC 2296](https://leetcode.com/problemset/?search=2296)) [ADD: Apple, OpenAI] |

### F. Iterator Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Lazy Inorder Traversal | BST Iterator ([LC 173](https://leetcode.com/problemset/?search=173)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | — |
| Bidirectional Traversal | BST Iterator II ([LC 1586](https://leetcode.com/problemset/?search=1586)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Nested Traversal | Flatten Nested List Iterator ([LC 341](https://leetcode.com/problemset/?search=341)) [ADD: Google, Amazon, Apple, OpenAI] [REPEAT] | — |
| Lookahead Iterator | — | Peeking Iterator ([LC 284](https://leetcode.com/problemset/?search=284)) [CORE] |
| Combination Generation | — | Iterator for Combination ([LC 1286](https://leetcode.com/problemset/?search=1286)) [DEFER: ALL] |
| Compressed Data Iterator | — | RLE Iterator ([LC 900](https://leetcode.com/problemset/?search=900)) [ADD: Apple, OpenAI] |
| Multiple Iterators | — | Zigzag Iterator ([LC 281](https://leetcode.com/problemset/?search=281)) 🔒 [DEFER: ALL] |
| Matrix Iterator | — | Flatten 2D Vector ([LC 251](https://leetcode.com/problemset/?search=251)) 🔒 [DEFER: ALL] |

### G. Trie and File System Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Basic Trie | Implement Trie ([LC 208](https://leetcode.com/problemset/?search=208)) [CORE] [REPEAT] | — |
| Frequency Trie | Implement Trie II ([LC 1804](https://leetcode.com/problemset/?search=1804)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Wildcard Search | Design Add and Search Words ([LC 211](https://leetcode.com/problemset/?search=211)) [CORE] [REPEAT] | — |
| Autocomplete | Design Search Autocomplete System ([LC 642](https://leetcode.com/problemset/?search=642)) 🔒 [ADD: Google] [REPEAT] | — |
| Hierarchical Storage | Design File System ([LC 1166](https://leetcode.com/problemset/?search=1166)) 🔒 [DEFER: ALL] [REPEAT] | — |
| Directory and File Management | Design In-Memory File System ([LC 588](https://leetcode.com/problemset/?search=588)) 🔒 [ADD: Google] [REPEAT] | — |
| Dictionary Matching | Implement Magic Dictionary ([LC 676](https://leetcode.com/problemset/?search=676)) [DEFER: ALL] [REPEAT] | — |
| Hierarchical Folder Filtering | — | Remove Duplicate Folders in System ([LC 1948](https://leetcode.com/problemset/?search=1948)) [DEFER: ALL] |

### H. Heap, Ranking and Scheduling Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Social Feed + K-Way Merge | — | Design Twitter ([LC 355](https://leetcode.com/problemset/?search=355)) [ADD: Google, Amazon, OpenAI] |
| Dynamic Ranking | Design Food Rating System ([LC 2353](https://leetcode.com/problemset/?search=2353)) [DEFER: ALL] [REPEAT] | Design a Leaderboard ([LC 1244](https://leetcode.com/problemset/?search=1244)) 🔒 [DEFER: ALL] |
| Sequential Ranking | — | Sequentially Ordinal Rank Tracker ([LC 2102](https://leetcode.com/problemset/?search=2102)) [DEFER: ALL] |
| Minimum Available Resource | — | Seat Reservation Manager ([LC 1845](https://leetcode.com/problemset/?search=1845)) [ADD: Amazon, OpenAI] |
| Resource Assignment | — | Design Phone Directory ([LC 379](https://leetcode.com/problemset/?search=379)) 🔒 [DEFER: ALL] |
| Task Priority Management | — | Design Task Manager ([LC 3408](https://leetcode.com/problemset/?search=3408)) [DEFER: ALL] |
| Rental Management | — | Design Movie Rental System ([LC 1912](https://leetcode.com/problemset/?search=1912)) [DEFER: ALL] |
| Infinite Set | — | Smallest Number in Infinite Set ([LC 2336](https://leetcode.com/problemset/?search=2336)) [DEFER: ALL] |

### I. Calendar and Range Design


| Pattern | Existing or Previously Listed Problems | Missing Problems |
| --- | --- | --- |
| Single Booking | My Calendar I ([LC 729](https://leetcode.com/problemset/?search=729)) [ADD: Google, Amazon, OpenAI] [REPEAT] | — |
| Double Booking | My Calendar II ([LC 731](https://leetcode.com/problemset/?search=731)) [DEFER: ALL] [REPEAT] | — |
| Maximum Concurrent Bookings | My Calendar III ([LC 732](https://leetcode.com/problemset/?search=732)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Range Tracking | Range Module ([LC 715](https://leetcode.com/problemset/?search=715)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Range Sum | Range Sum Query Mutable ([LC 307](https://leetcode.com/problemset/?search=307)) [ADD: Google] [REPEAT] | — |
| Range Frequency | Range Frequency Queries ([LC 2080](https://leetcode.com/problemset/?search=2080)) [DEFER: ALL] [REPEAT] | — |
| Interval Counting | Count Integers in Intervals ([LC 2276](https://leetcode.com/problemset/?search=2276)) [DEFER: ALL] [REPEAT] | — |
| Dynamic Seat Selection | Exam Room ([LC 855](https://leetcode.com/problemset/?search=855)) [DEFER: ALL] [REPEAT] | — |

### J. Object-Oriented Simulation


| Pattern | Existing Problems | Missing Problems |
| --- | --- | --- |
| Navigation History | Design Browser History ([LC 1472](https://leetcode.com/problemset/?search=1472)) [DEFER: ALL] [REPEAT] | — |
| Parking Management | — | Design Parking System ([LC 1603](https://leetcode.com/problemset/?search=1603)) [DEFER: ALL] |
| Banking Transactions | — | Simple Bank System ([LC 2043](https://leetcode.com/problemset/?search=2043)) [DEFER: ALL] |
| Board State Tracking | — | Design Tic-Tac-Toe ([LC 348](https://leetcode.com/problemset/?search=348)) 🔒 [DEFER: ALL] |
| Grid Movement + Collision | — | Design Snake Game ([LC 353](https://leetcode.com/problemset/?search=353)) 🔒 [DEFER: ALL] |
| Board Validation | — | Design Valid Tic-Tac-Toe State ([LC 794](https://leetcode.com/problemset/?search=794)) [DEFER: ALL] |
| Transportation Tracking | — | Design Underground System ([LC 1396](https://leetcode.com/problemset/?search=1396)) [ADD: Google, Amazon, OpenAI] [REPEAT] |
| Spreadsheet Operations | — | Design Spreadsheet ([LC 3484](https://leetcode.com/problemset/?search=3484)) [DEFER: ALL] |
| Memory Allocation | — | Design Memory Allocator ([LC 2502](https://leetcode.com/problemset/?search=2502)) [DEFER: ALL] |
| Discount Management | — | Apply Discount Every N Orders ([LC 1357](https://leetcode.com/problemset/?search=1357)) [DEFER: ALL] |

Recommended priority — Overall Design Problems


| # | Problem | Priority |
| --- | --- | --- |
| 1 | Design HashMap ([LC 706](https://leetcode.com/problemset/?search=706)) | 🔴 Must do |
| 2 | Min Stack ([LC 155](https://leetcode.com/problemset/?search=155)) | 🔴 Must do |
| 3 | Implement Queue Using Stacks ([LC 232](https://leetcode.com/problemset/?search=232)) | 🔴 Must do |
| 4 | Design Circular Queue ([LC 622](https://leetcode.com/problemset/?search=622)) | 🔴 Must do |
| 5 | Insert Delete GetRandom O(1) ([LC 380](https://leetcode.com/problemset/?search=380)) | 🔴 Must do |
| 6 | LRU Cache ([LC 146](https://leetcode.com/problemset/?search=146)) | 🔴 Must do |
| 7 | LFU Cache ([LC 460](https://leetcode.com/problemset/?search=460)) | 🔴 Must do |
| 8 | Time Based Key-Value Store ([LC 981](https://leetcode.com/problemset/?search=981)) | 🔴 Must do |
| 9 | Snapshot Array ([LC 1146](https://leetcode.com/problemset/?search=1146)) | 🔴 Must do |
| 10 | Find Median From Data Stream ([LC 295](https://leetcode.com/problemset/?search=295)) | 🔴 Must do |
| 11 | Design Twitter ([LC 355](https://leetcode.com/problemset/?search=355)) | 🔴 Must do |
| 12 | Implement Trie ([LC 208](https://leetcode.com/problemset/?search=208)) | 🔴 Must do |
| 13 | Design Add and Search Words ([LC 211](https://leetcode.com/problemset/?search=211)) | 🔴 Must do |
| 14 | BST Iterator ([LC 173](https://leetcode.com/problemset/?search=173)) | 🔴 Must do |
| 15 | Design Underground System ([LC 1396](https://leetcode.com/problemset/?search=1396)) | 🔴 Must do |
| 16 | Design Browser History ([LC 1472](https://leetcode.com/problemset/?search=1472)) | 🟡 Recommended |
| 17 | Design Authentication Manager ([LC 1797](https://leetcode.com/problemset/?search=1797)) | 🟡 Recommended |
| 18 | Product of Last K Numbers ([LC 1352](https://leetcode.com/problemset/?search=1352)) | 🟡 Recommended |
| 19 | Peeking Iterator ([LC 284](https://leetcode.com/problemset/?search=284)) | 🟡 Recommended |
| 20 | Design Text Editor ([LC 2296](https://leetcode.com/problemset/?search=2296)) | 🟡 Recommended |
| 21 | Design Food Rating System ([LC 2353](https://leetcode.com/problemset/?search=2353)) | 🟡 Recommended |
| 22 | Seat Reservation Manager ([LC 1845](https://leetcode.com/problemset/?search=1845)) | 🟡 Recommended |
| 23 | All O(1) Data Structure ([LC 432](https://leetcode.com/problemset/?search=432)) | 🟢 Advanced |
| 24 | Design Movie Rental System ([LC 1912](https://leetcode.com/problemset/?search=1912)) | 🟢 Advanced |
| 25 | Finding MK Average ([LC 1825](https://leetcode.com/problemset/?search=1825)) | 🟢 Advanced |

## Historical roadmap notes (original numbering)

These notes preserve the original navigation, conversation progress, and historical counts. They do not describe the new learning order, and the old totals should not be used as the active company-specific target.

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
