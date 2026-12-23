# Design Problems

### 1. Min Stack — 155

```text
Design a stack that supports push, pop, top and getMin in constant time.

Input:
["MinStack","push","push","push","getMin","push","top","pop","getMin","pop","getMin"]
[[],[8],[3],[5],[],[1],[],[],[],[],[]]
Output:
[null,null,null,null,3,null,1,null,3,null,3]
```

[LeetCode](https://leetcode.com/problems/min-stack/)

**Pattern:** Main stack + auxiliary minimum stack

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)

        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self):
        val = self.stack.pop()

        if val == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```

**Time Complexity:** O(1) amortized per operation

**Space Complexity:** O(n)

### 2. Implement Queue using Stacks — 232

```text
Implement a FIFO queue using two stacks. Support push, pop, peek and empty.

Input:
["MyQueue","push","push","push","peek","pop","push","pop","pop","empty","pop","empty"]
[[],[10],[20],[30],[],[],[40],[],[],[],[],[]]
Output:
[null,null,null,null,10,10,null,20,30,false,40,true]
```

[LeetCode](https://leetcode.com/problems/implement-queue-using-stacks/)

**Pattern:** Two stacks + transfer only when output stack is empty

```python
class MyQueue:
    def __init__(self):
        self.input_stack = []
        self.output_stack = []

    def push(self, x):
        self.input_stack.append(x)

    def transfer(self):
        if not self.output_stack:
            while self.input_stack:
                val = self.input_stack.pop()
                self.output_stack.append(val)

    def pop(self):
        self.transfer()
        return self.output_stack.pop()

    def peek(self):
        self.transfer()
        return self.output_stack[-1]

    def empty(self):
        if not self.input_stack and not self.output_stack:
            return True

        return False
```

**Time Complexity:** push, empty O(1); pop, peek O(1) amortized, O(n) worst case

**Space Complexity:** O(n)

### 3. Implement Stack using Queues — 225

```text
Implement a LIFO stack using queue operations. Support push, pop, top and empty.

Input:
["MyStack","push","push","push","top","pop","push","top","pop","pop","pop","empty"]
[[],[10],[20],[30],[],[],[40],[],[],[],[],[]]
Output:
[null,null,null,null,30,30,null,40,40,20,10,true]
```

[LeetCode](https://leetcode.com/problems/implement-stack-using-queues/)

**Pattern:** One queue + rotate older elements behind the newest element

```python
from collections import deque

class MyStack:
    def __init__(self):
        self.queue = deque()

    def push(self, x):
        self.queue.append(x)

        for i in range(len(self.queue) - 1):
            val = self.queue.popleft()
            self.queue.append(val)

    def pop(self):
        return self.queue.popleft()

    def top(self):
        return self.queue[0]

    def empty(self):
        if not self.queue:
            return True

        return False
```

**Time Complexity:** push O(n); pop, top, empty O(1)

**Space Complexity:** O(n)

### 4. Design Circular Queue — 622

```text
Design a fixed-capacity queue that reuses positions when elements are removed.
Support enQueue, deQueue, Front, Rear, isEmpty and isFull.

Input:
["MyCircularQueue","enQueue","enQueue","enQueue","enQueue","enQueue","deQueue","enQueue","Front","Rear","isFull","isEmpty"]
[[4],[10],[20],[30],[40],[50],[],[60],[],[],[],[]]
Output:
[null,true,true,true,true,false,true,true,20,60,true,false]
```

[LeetCode](https://leetcode.com/problems/design-circular-queue/)

**Pattern:** Fixed-size array + front/rear pointers + modulo

```python
class MyCircularQueue:
    def __init__(self, k):
        self.capacity = k
        self.queue = [0] * k
        self.front = 0
        self.rear = -1
        self.count = 0

    def enQueue(self, value):
        if self.isFull():
            return False

        self.rear = (self.rear + 1) % self.capacity
        self.queue[self.rear] = value
        self.count = self.count + 1

        return True

    def deQueue(self):
        if self.isEmpty():
            return False

        self.front = (self.front + 1) % self.capacity
        self.count = self.count - 1

        return True

    def Front(self):
        if self.isEmpty():
            return -1

        return self.queue[self.front]

    def Rear(self):
        if self.isEmpty():
            return -1

        return self.queue[self.rear]

    def isEmpty(self):
        return self.count == 0

    def isFull(self):
        return self.count == self.capacity
```

**Time Complexity:** O(1) per operation

**Space Complexity:** O(k)

### 5. Design HashMap — 706

```text
Design a hash map without using a built-in hash table. Support put(key, value),
get(key) and remove(key). Return -1 when a key is missing.

Input:
["MyHashMap","put","put","put","put","get","put","get","remove","get","get"]
[[],[10,100],[1019,200],[25,300],[32,400],[1019],[10,500],[10],[1019],[1019],[25]]
Output:
[null,null,null,null,null,200,null,500,null,-1,300]
```

[LeetCode](https://leetcode.com/problems/design-hashmap/)

**Pattern:** Hash buckets + collision handling by separate chaining

```python
class MyHashMap:
    def __init__(self):
        self.size = 1009
        self.buckets = []

        for i in range(self.size):
            self.buckets.append([])

    def put(self, key, value):
        index = key % self.size
        bucket = self.buckets[index]

        for i in range(len(bucket)):
            if bucket[i][0] == key:
                bucket[i][1] = value
                return

        bucket.append([key, value])

    def get(self, key):
        index = key % self.size
        bucket = self.buckets[index]

        for pair in bucket:
            if pair[0] == key:
                return pair[1]

        return -1

    def remove(self, key):
        index = key % self.size
        bucket = self.buckets[index]

        for i in range(len(bucket)):
            if bucket[i][0] == key:
                bucket.pop(i)
                return
```

**Time Complexity:** O(1 + n/B) expected with evenly distributed keys; O(n) worst case

**Space Complexity:** O(n + B), where B = 1009 buckets

### 6. Design HashSet — 705

```text
Design a hash set without using a built-in hash table. Support add, remove and contains.

Input:
["MyHashSet","add","add","add","add","contains","contains","remove","contains","add","contains"]
[[],[10],[1019],[25],[32],[1019],[99],[1019],[1019],[10],[10]]
Output:
[null,null,null,null,null,true,false,null,false,null,true]
```

[LeetCode](https://leetcode.com/problems/design-hashset/)

**Pattern:** Hash buckets + collision handling by separate chaining

```python
class MyHashSet:
    def __init__(self):
        self.size = 1009
        self.buckets = []

        for i in range(self.size):
            self.buckets.append([])

    def add(self, key):
        index = key % self.size
        bucket = self.buckets[index]

        for val in bucket:
            if val == key:
                return

        bucket.append(key)

    def remove(self, key):
        index = key % self.size
        bucket = self.buckets[index]

        for i in range(len(bucket)):
            if bucket[i] == key:
                bucket.pop(i)
                return

    def contains(self, key):
        index = key % self.size
        bucket = self.buckets[index]

        for val in bucket:
            if val == key:
                return True

        return False
```

**Time Complexity:** O(1 + n/B) expected with evenly distributed keys; O(n) worst case

**Space Complexity:** O(n + B), where B = 1009 buckets

### 7. LRU Cache — 146

```text
Design a fixed-capacity cache supporting get and put in average O(1) time.
When full, remove the least recently used key. Both get and updating a key count as use.

Input:
["LRUCache","put","put","put","get","put","get","get","put","get","get"]
[[3],[1,10],[2,20],[3,30],[1],[4,40],[2],[3],[5,50],[1],[4]]
Output:
[null,null,null,null,10,null,-1,30,null,-1,40]
```

[LeetCode](https://leetcode.com/problems/lru-cache/)

**Pattern:** HashMap + doubly linked list (oldest at head, newest at tail)

#### Straightforward approach

```python
class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.order = []

    def get(self, key):
        if key not in self.cache:
            return -1

        self.order.remove(key)
        self.order.append(key)

        return self.cache[key]

    def put(self, key, value):
        if key in self.cache:
            self.order.remove(key)
        elif len(self.cache) == self.capacity:
            oldest = self.order.pop(0)
            del self.cache[oldest]

        self.cache[key] = value
        self.order.append(key)
```

**Time Complexity:** O(capacity) per operation in the worst case

**Space Complexity:** O(capacity)

#### Optimized approach

```python
class Node:
    def __init__(self, key, value):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}

        self.head = Node(0, 0)
        self.tail = Node(0, 0)
        self.head.next = self.tail
        self.tail.prev = self.head

    def remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def insert(self, node):
        previous = self.tail.prev

        previous.next = node
        node.prev = previous
        node.next = self.tail
        self.tail.prev = node

    def get(self, key):
        if key not in self.cache:
            return -1

        node = self.cache[key]
        self.remove(node)
        self.insert(node)

        return node.value

    def put(self, key, value):
        if key in self.cache:
            node = self.cache[key]
            node.value = value

            self.remove(node)
            self.insert(node)
            return

        if len(self.cache) == self.capacity:
            node = self.head.next
            self.remove(node)
            del self.cache[node.key]

        node = Node(key, value)
        self.cache[key] = node
        self.insert(node)
```

**Time Complexity:** O(1) average per operation

**Space Complexity:** O(capacity)

### 8. LFU Cache — 460

```text
Design a fixed-capacity cache supporting get and put in average O(1) time.
Evict the key with the lowest use frequency; if tied, evict the least recently used.
Each successful get or update increases the frequency by one. New keys start at frequency 1.

Input:
["LFUCache","put","put","put","get","get","get","put","get","put","get","get"]
[[3],[1,10],[2,20],[3,30],[1],[1],[2],[4,40],[3],[5,50],[4],[5]]
Output:
[null,null,null,null,10,10,20,null,-1,null,-1,50]
```

[LeetCode](https://leetcode.com/problems/lfu-cache/)

**Pattern:** HashMap + doubly linked list for each frequency + minimum frequency

#### Straightforward approach

```python
class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.time = 0

    def get(self, key):
        if key not in self.cache:
            return -1

        self.time = self.time + 1
        self.cache[key][1] = self.cache[key][1] + 1
        self.cache[key][2] = self.time

        return self.cache[key][0]

    def put(self, key, value):
        if self.capacity == 0:
            return

        if key in self.cache:
            self.cache[key][0] = value
            self.get(key)
            return

        if len(self.cache) == self.capacity:
            oldest = None

            for current in self.cache:
                if oldest is None:
                    oldest = current
                elif self.cache[current][1] < self.cache[oldest][1]:
                    oldest = current
                elif self.cache[current][1] == self.cache[oldest][1]:
                    if self.cache[current][2] < self.cache[oldest][2]:
                        oldest = current

            del self.cache[oldest]

        self.time = self.time + 1
        self.cache[key] = [value, 1, self.time]
```

**Time Complexity:** get O(1) average; put O(capacity) worst case

**Space Complexity:** O(capacity)

#### Optimized approach

OrderedDict keeps keys in insertion order and can remove the oldest key in O(1) average time.

```python
from collections import OrderedDict

class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.groups = {}
        self.min_freq = 0

    def update(self, key):
        value, freq = self.cache[key]
        del self.groups[freq][key]

        if not self.groups[freq]:
            del self.groups[freq]

            if self.min_freq == freq:
                self.min_freq = freq + 1

        freq = freq + 1
        self.cache[key] = [value, freq]

        if freq not in self.groups:
            self.groups[freq] = OrderedDict()

        self.groups[freq][key] = None

    def get(self, key):
        if key not in self.cache:
            return -1

        self.update(key)
        return self.cache[key][0]

    def put(self, key, value):
        if self.capacity == 0:
            return

        if key in self.cache:
            self.cache[key][0] = value
            self.update(key)
            return

        if len(self.cache) == self.capacity:
            group = self.groups[self.min_freq]
            oldest, unused = group.popitem(last=False)
            del self.cache[oldest]

            if not group:
                del self.groups[self.min_freq]

        self.cache[key] = [value, 1]

        if 1 not in self.groups:
            self.groups[1] = OrderedDict()

        self.groups[1][key] = None
        self.min_freq = 1
```

**Time Complexity:** O(1) average per operation

**Space Complexity:** O(capacity)

### 9. Insert Delete GetRandom O(1) — 380

```text
Design a set supporting insert, remove and getRandom in average O(1) time.
getRandom must choose every existing value with equal probability.

Input:
["RandomizedSet","insert","insert","insert","insert","insert","remove","insert","getRandom","remove","getRandom"]
[[],[10],[20],[30],[40],[20],[30],[50],[],[10],[]]
Output (one possible result):
[null,true,true,true,true,false,true,true,50,true,20]
```

[LeetCode](https://leetcode.com/problems/insert-delete-getrandom-o1/)

**Pattern:** HashMap of indices + array + swap with last element

```python
import random

class RandomizedSet:
    def __init__(self):
        self.nums = []
        self.indices = {}

    def insert(self, val):
        if val in self.indices:
            return False

        self.indices[val] = len(self.nums)
        self.nums.append(val)

        return True

    def remove(self, val):
        if val not in self.indices:
            return False

        index = self.indices[val]
        last = self.nums[-1]

        self.nums[index] = last
        self.indices[last] = index

        self.nums.pop()
        del self.indices[val]

        return True

    def getRandom(self):
        index = random.randrange(len(self.nums))
        return self.nums[index]
```

**Time Complexity:** O(1) average per operation

**Space Complexity:** O(n)

### 10. Time Based Key-Value Store — 981

```text
Store multiple values for a key with increasing timestamps. get(key, timestamp)
returns the value with the largest stored timestamp that is <= the requested time.
Return an empty string if no such value exists.

Input:
["TimeMap","set","set","set","set","get","get","get","get","get"]
[[],["price","100",1],["price","120",5],["stock","yes",8],["price","90",12],["price",4],["price",9],["price",15],["stock",7],["stock",8]]
Output:
[null,null,null,null,null,"100","120","90","","yes"]
```

[LeetCode](https://leetcode.com/problems/time-based-key-value-store/)

**Pattern:** HashMap + sorted timestamp list + binary search

#### Straightforward approach

```python
class TimeMap:
    def __init__(self):
        self.cache = {}

    def set(self, key, value, timestamp):
        if key not in self.cache:
            self.cache[key] = []

        self.cache[key].append([timestamp, value])

    def get(self, key, timestamp):
        if key not in self.cache:
            return ""

        result = ""

        for time, value in self.cache[key]:
            if time > timestamp:
                break

            result = value

        return result
```

**Time Complexity:** set O(1) amortized; get O(m), where m is values for the requested key

**Space Complexity:** O(n) stored values

#### Optimized approach

```python
class TimeMap:
    def __init__(self):
        self.cache = {}

    def set(self, key, value, timestamp):
        if key not in self.cache:
            self.cache[key] = []

        self.cache[key].append([timestamp, value])

    def get(self, key, timestamp):
        if key not in self.cache:
            return ""

        values = self.cache[key]
        left = 0
        right = len(values) - 1
        result = ""

        while left <= right:
            mid = (left + right) // 2

            if values[mid][0] <= timestamp:
                result = values[mid][1]
                left = mid + 1
            else:
                right = mid - 1

        return result
```

**Time Complexity:** set O(1) amortized; get O(log m), where m is values for the requested key

**Space Complexity:** O(n), where n is all stored values

### 11. Find Median from Data Stream — 295

```text
Design a data structure supporting addNum and findMedian for a stream of integers.
For an even number of values, return the average of the two middle values.

Input:
["MedianFinder","addNum","addNum","addNum","findMedian","addNum","addNum","addNum","findMedian","addNum","addNum","findMedian"]
[[],[12],[3],[8],[],[20],[5],[15],[],[1],[30],[]]
Output:
[null,null,null,null,8,null,null,null,10.0,null,null,10.0]
```

[LeetCode](https://leetcode.com/problems/find-median-from-data-stream/)

**Pattern:** Max heap for smaller half + min heap for larger half

#### Straightforward approach

```python
class MedianFinder:
    def __init__(self):
        self.nums = []

    def addNum(self, num):
        self.nums.append(num)

    def findMedian(self):
        self.nums.sort()

        n = len(self.nums)
        mid = n // 2

        if n % 2 != 0:
            return self.nums[mid]

        first = self.nums[mid - 1]
        second = self.nums[mid]

        return (first + second) / 2
```

**Time Complexity:** addNum O(1) amortized; findMedian O(n log n) worst case

**Space Complexity:** O(n), including sorting workspace

#### Optimized approach

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []
        self.large = []

    def addNum(self, num):
        if not self.small or num <= -self.small[0]:
            heapq.heappush(self.small, -num)
        else:
            heapq.heappush(self.large, num)

        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

    def findMedian(self):
        if len(self.small) > len(self.large):
            return -self.small[0]

        first = -self.small[0]
        second = self.large[0]

        return (first + second) / 2
```

**Time Complexity:** addNum O(log n); findMedian O(1)

**Space Complexity:** O(n)

### 12. Kth Largest Element in a Stream — 703

```text
Design a class that maintains the kth largest element in a stream.
After each added value, return the kth largest element seen so far.

Input:
["KthLargest","add","add","add","add","add"]
[[4,[10,3,21,7,15,8,19,2]],[25],[4],[30],[16],[22]]
Output:
[null,15,15,19,19,21]
```

[LeetCode](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

**Pattern:** Min heap of size k

```python
import heapq

class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.heap = []

        for num in nums:
            self.add(num)

    def add(self, val):
        heapq.heappush(self.heap, val)

        if len(self.heap) > self.k:
            heapq.heappop(self.heap)

        return self.heap[0]
```

**Time Complexity:** initialization O(n log(k + 1)); add O(log(k + 1))

**Space Complexity:** O(k)

### 13. Stock Price Fluctuation — 2034

```text
Record stock prices by timestamp. Updates can arrive out of order or correct
previous records. Support current (latest timestamp), maximum and minimum.

Input:
["StockPrice","update","update","update","current","maximum","minimum","update","maximum","update","minimum","current"]
[[],[5,100],[2,80],[9,120],[],[],[],[9,90],[],[2,110],[],[]]
Output:
[null,null,null,null,120,120,80,null,100,null,90,90]
```

[LeetCode](https://leetcode.com/problems/stock-price-fluctuation/)

**Pattern:** HashMap + min/max heaps + lazy deletion of outdated entries

#### Straightforward approach

```python
class StockPrice:
    def __init__(self):
        self.prices = {}
        self.latest = 0

    def update(self, timestamp, price):
        self.prices[timestamp] = price

        if timestamp > self.latest:
            self.latest = timestamp

    def current(self):
        return self.prices[self.latest]

    def maximum(self):
        result = float("-inf")

        for price in self.prices.values():
            if price > result:
                result = price

        return result

    def minimum(self):
        result = float("inf")

        for price in self.prices.values():
            if price < result:
                result = price

        return result
```

**Time Complexity:** update, current O(1) average; maximum, minimum O(n)

**Space Complexity:** O(n), where n is distinct timestamps

#### Optimized approach

```python
import heapq

class StockPrice:
    def __init__(self):
        self.prices = {}
        self.latest = 0
        self.small = []
        self.large = []

    def update(self, timestamp, price):
        self.prices[timestamp] = price

        if timestamp > self.latest:
            self.latest = timestamp

        heapq.heappush(self.small, (price, timestamp))
        heapq.heappush(self.large, (-price, timestamp))

    def current(self):
        return self.prices[self.latest]

    def maximum(self):
        while self.large:
            price, timestamp = self.large[0]
            price = -price

            if self.prices[timestamp] == price:
                return price

            heapq.heappop(self.large)

    def minimum(self):
        while self.small:
            price, timestamp = self.small[0]

            if self.prices[timestamp] == price:
                return price

            heapq.heappop(self.small)
```

**Time Complexity:** update O(log u); current O(1); maximum/minimum O(1) if valid top, O(u log u) worst case for stale entries; total cleanup O(u log u) over u updates

**Space Complexity:** O(u), where u is total updates

### 14. Design Twitter — 355

```text
Design a basic Twitter service. Support posting tweets, following/unfollowing
users, and retrieving up to 10 most recent tweet IDs from the user and followed users.

Input:
["Twitter","postTweet","postTweet","postTweet","follow","postTweet","getNewsFeed","follow","getNewsFeed","unfollow","getNewsFeed"]
[[],[1,101],[2,201],[1,102],[1,2],[2,202],[1],[1,3],[1],[1,2],[1]]
Output:
[null,null,null,null,null,null,[202,102,201,101],null,[202,102,201,101],null,[102,101]]
```

[LeetCode](https://leetcode.com/problems/design-twitter/)

**Pattern:** HashMap + max heap + merge most recent tweets

```python
import heapq

class Twitter:
    def __init__(self):
        self.tweets = {}
        self.following = {}
        self.time = 0

    def postTweet(self, userId, tweetId):
        if userId not in self.tweets:
            self.tweets[userId] = []

        self.time = self.time + 1
        self.tweets[userId].append([self.time, tweetId])

    def getNewsFeed(self, userId):
        result = []
        heap = []

        users = set()
        users.add(userId)

        if userId in self.following:
            users.update(self.following[userId])

        for user in users:
            if user in self.tweets:
                index = len(self.tweets[user]) - 1
                time, tweet = self.tweets[user][index]
                heap.append((-time, tweet, user, index))

        heapq.heapify(heap)

        while heap and len(result) < 10:
            time, tweet, user, index = heapq.heappop(heap)
            result.append(tweet)

            index = index - 1

            if index >= 0:
                time, tweet = self.tweets[user][index]
                heapq.heappush(heap, (-time, tweet, user, index))

        return result

    def follow(self, followerId, followeeId):
        if followerId == followeeId:
            return

        if followerId not in self.following:
            self.following[followerId] = set()

        self.following[followerId].add(followeeId)

    def unfollow(self, followerId, followeeId):
        if followerId in self.following:
            self.following[followerId].discard(followeeId)
```

**Time Complexity:** postTweet, follow, unfollow O(1) average/amortized; getNewsFeed O(f + 10 log(f + 1)), where f is user plus followees

**Space Complexity:** O(t + r + v) for tweets, follow relationships and users; O(f) auxiliary for feed

### 15. Design Hit Counter — 362

```text
Design a hit counter that records hits at non-decreasing timestamps in seconds.
getHits(timestamp) returns the number of hits during the previous 300 seconds,
including timestamp but excluding timestamp - 300.

Input:
["HitCounter","hit","hit","hit","hit","getHits","hit","getHits","getHits","getHits"]
[[],[1],[50],[50],[200],[250],[301],[301],[350],[601]]
Output:
[null,null,null,null,null,4,null,4,2,0]
```

[LeetCode](https://leetcode.com/problems/design-hit-counter/)

**Pattern:** Queue + sliding time window + count hits per second

```python
from collections import deque

class HitCounter:
    def __init__(self):
        self.queue = deque()
        self.count = 0

    def removeOld(self, timestamp):
        while self.queue:
            time, hits = self.queue[0]

            if time > timestamp - 300:
                break

            self.queue.popleft()
            self.count = self.count - hits

    def hit(self, timestamp):
        self.removeOld(timestamp)

        if self.queue and self.queue[-1][0] == timestamp:
            self.queue[-1][1] = self.queue[-1][1] + 1
        else:
            self.queue.append([timestamp, 1])

        self.count = self.count + 1

    def getHits(self, timestamp):
        self.removeOld(timestamp)
        return self.count
```

**Time Complexity:** O(1) amortized; O(300) worst case per operation

**Space Complexity:** O(300) = O(1), at most one entry per second in the window

## Additional Practice

### 16. Maximum Frequency Stack — 895

```text
Design a stack that supports push and pop. Pop the most frequent element;
if multiple elements have the same frequency, pop the most recently pushed one.

Input:
["FreqStack","push","push","push","push","push","push","push","push","pop","pop","pop","pop"]
[[],[5],[7],[5],[7],[4],[5],[9],[7],[],[],[],[]]
Output:
[null,null,null,null,null,null,null,null,null,7,5,7,5]
```

[LeetCode](https://leetcode.com/problems/maximum-frequency-stack/)

**Pattern:** HashMap of frequencies + stack for each frequency

```python

```

**Time Complexity:**

**Space Complexity:**

### 17. Insert Delete GetRandom O(1) – Duplicates Allowed — 381

```text
Design a collection allowing duplicates. insert returns whether the value was absent
before insertion. remove removes one occurrence and returns whether it existed.
getRandom selects each occurrence with equal probability.

Input:
["RandomizedCollection","insert","insert","insert","insert","insert","remove","getRandom","remove","remove","getRandom"]
[[],[10],[20],[10],[30],[20],[10],[],[40],[20],[]]
Output (one possible result):
[null,true,true,false,true,false,true,20,false,true,30]
```

[LeetCode](https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed/)

**Pattern:** HashMap of index sets + array + swap with last element

```python

```

**Time Complexity:**

**Space Complexity:**

### 18. Snapshot Array — 1146

```text
Design an array initialized to zeros. set changes an index, snap saves the current
state and returns its snapshot ID, and get retrieves an index at a given snapshot ID.

Input:
["SnapshotArray","set","set","snap","set","set","snap","set","get","get","get","snap","get"]
[[8],[2,10],[5,40],[],[2,25],[7,60],[],[5,90],[2,0],[2,1],[5,1],[],[5,2]]
Output:
[null,null,null,0,null,null,1,null,10,25,40,2,90]
```

[LeetCode](https://leetcode.com/problems/snapshot-array/)

**Pattern:** Per-index version history + binary search

```python

```

**Time Complexity:**

**Space Complexity:**

### 19. Design Underground System — 1396

```text
Track passenger check-ins and check-outs. Return the average travel time between
two stations for all completed trips on that route.

Input:
["UndergroundSystem","checkIn","checkIn","checkOut","checkOut","checkIn","checkOut","getAverageTime","checkIn","checkOut","getAverageTime"]
[[],[1,"A",10],[2,"A",12],[1,"B",30],[2,"B",42],[3,"A",50],[3,"B",90],["A","B"],[4,"A",100],[4,"B",110],["A","B"]]
Output:
[null,null,null,null,null,null,null,30.0,null,null,25.0]
```

[LeetCode](https://leetcode.com/problems/design-underground-system/)

**Pattern:** HashMap of active trips + route totals and counts

```python

```

**Time Complexity:**

**Space Complexity:**

### 20. All O(1) Data Structure — 432

```text
Design a structure supporting inc(key), dec(key), getMaxKey and getMinKey
in average O(1) time. Remove keys when their counts reach zero.
If counts tie, return any key with the required count.

Input:
["AllOne","inc","inc","inc","inc","inc","inc","inc","getMaxKey","getMinKey","dec","dec","getMaxKey","getMinKey"]
[[],["apple"],["apple"],["apple"],["banana"],["banana"],["cherry"],["date"],[],[],["apple"],["cherry"],[],[]]
Output (one possible result):
[null,null,null,null,null,null,null,null,"apple","date",null,null,"banana","date"]
```

[LeetCode](https://leetcode.com/problems/all-oone-data-structure/)

**Pattern:** HashMap + doubly linked list of frequency buckets + sets

```python

```

**Time Complexity:**

**Space Complexity:**
