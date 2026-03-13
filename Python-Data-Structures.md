# Python Data Structures – Complete Overview (2026)

Python में data structures को मुख्य रूप से चार categories में बाँटा जा सकता है:

1. **Built-in** (कोई import नहीं चाहिए – core language का हिस्सा)
2. **Standard Library** से (collections, queue आदि modules से – import जरूरी)
3. **Custom / User-defined** (खुद class बनाकर implement करते हैं)
4. **Third-party Libraries** से (pip install करके advanced/specialized DS)

नीचे हर category की पूरी लिस्ट है – कोई भी skip नहीं किया गया।

## 1. Built-in Data Structures
ये core Python में सीधे उपलब्ध हैं – सबसे ज्यादा इस्तेमाल होने वाले।

| Data Structure   | Syntax Example               | Mutable? | Ordered? | Duplicates? | Main Use Case                              | Common Time Complexity          |
|------------------|------------------------------|----------|----------|-------------|--------------------------------------------|---------------------------------|
| **list**        | `[1, 2, 'a']`               | Yes     | Yes     | Yes        | Dynamic array, general-purpose             | append O(1), insert O(n)       |
| **tuple**       | `(1, 2, 'a')`               | No      | Yes     | Yes        | Immutable sequence, hashable keys          | Access O(1)                    |
| **dict**        | `{'a': 1, 'b': 2}`          | Yes     | Yes (3.7+) | Keys: No   | Key-value mapping, hash table              | Get/Set O(1) average           |
| **set**         | `{1, 2, 3}`                 | Yes     | No      | No         | Unique elements, membership testing        | Add/Remove/Lookup O(1) avg     |
| **frozenset**   | `frozenset([1, 2])`         | No      | No      | No         | Immutable set (hashable)                   | Same as set                    |
| **str**         | `'hello'`                   | No      | Yes     | Yes        | Immutable character sequence               | Access O(1)                    |
| **bytes**       | `b'hello'`                  | No      | Yes     | Yes        | Immutable byte sequence                    | —                              |
| **bytearray**   | `bytearray(b'hello')`       | Yes     | Yes     | Yes        | Mutable byte sequence                      | —                              |
| **memoryview**  | `memoryview(b'abc')`        | —       | Yes     | —          | Buffer protocol access (zero-copy)         | —                              |
| **range**       | `range(10)`                 | No      | Yes     | No         | Lazy sequence of numbers                   | Access O(1)                    |

> **Note**: `array.array` (from `import array`) specialized है (same-type elements), लेकिन strictly built-in नहीं माना जाता।

## 2. Standard Library से Ready-made Data Structures

### collections Module (सबसे महत्वपूर्ण)

| Data Structure    | Import Example                              | Description / Special Feature                          | Best Use Case                              |
|-------------------|---------------------------------------------|--------------------------------------------------------|--------------------------------------------|
| **namedtuple**   | `from collections import namedtuple`       | Tuple with named fields (dot notation)                 | Lightweight records (C struct जैसा)       |
| **deque**        | `from collections import deque`            | Double-ended queue (O(1) append/pop both sides)        | Queue, stack, sliding window              |
| **defaultdict**  | `from collections import defaultdict`      | Missing key पर default value return                    | Grouping, counters (no KeyError)          |
| **Counter**      | `from collections import Counter`          | Hashable objects की counting                           | Frequency count, most common elements     |
| **OrderedDict**  | `from collections import OrderedDict`      | Insertion order preserve (3.7+ में dict भी करता है)    | Legacy code (अब कम यूज़)                  |
| **ChainMap**     | `from collections import ChainMap`         | Multiple dicts को एक view में combine                  | Configuration layers, scoping             |

### अन्य Standard Library Modules से

- `queue.Queue` → Thread-safe FIFO queue (multithreading)
- `queue.LifoQueue` → Stack (LIFO)
- `queue.PriorityQueue` → Heap-based priority queue
- `heapq` module → Min-heap operations (list पर heap बनाता है)
- `bisect` module → Sorted list में binary search + insert
- `enum.Enum` → Structured/enumerated constants
- `dataclasses.dataclass` (Python 3.7+) → Modern, mutable named records (namedtuple का बेहतर replacement)

## 3. Custom / User-defined Data Structures
ये scratch से class बनाकर implement करते हैं – interviews, LeetCode, system design में common:

- **Stack** (LIFO) – list/deque से आसानी से
- **Queue** (FIFO) – deque से preferred
- **Priority Queue / Min-Heap / Max-Heap** – heapq या custom binary heap
- **Linked List** – Singly, Doubly, Circular
- **Binary Search Tree (BST)**
- **AVL Tree** (self-balancing BST)
- **Red-Black Tree** (complex, rarely scratch से)
- **Trie** (Prefix tree – autocomplete, spell-check)
- **Suffix Tree / Suffix Array**
- **Graph** – Adjacency list (dict of lists) या matrix
  - Directed / Undirected
  - Weighted / Unweighted
- **Hash Table** (custom – लेकिन dict already optimized)
- **Bloom Filter**
- **LRU Cache** (OrderedDict + doubly linked list या custom)
- **Disjoint Set / Union-Find** (with path compression & union by rank)
- **Segment Tree**
- **Fenwick Tree / Binary Indexed Tree**
- **Skip List**
- **B-Tree / B+ Tree** (database indexing)
- **Graph variants** – DAG, Weighted Graph, etc.

## 4. Third-party Libraries से Advanced / Specialized Data Structures
pip install करके यूज़ होते हैं (2026 तक popular):

- `numpy.ndarray` → Multi-dimensional arrays (scientific computing)
- `pandas.Series` / `DataFrame` → Tabular data, time-series
- `scipy.sparse` → Sparse matrices (CSR, CSC, COO आदि)
- `sortedcontainers` → SortedList, SortedDict, SortedSet (O(log n) ops)
- `treelib` → Tree structure visualization + operations
- `networkx` → Graphs + algorithms (shortest path, centrality आदि)
- `redis` (py-redis) → Distributed lists, sets, hashes, sorted sets
- `cachetools` → LRU, LFU, TTL, TTLCache आदि caching structures
- `pymongo` / `motor` → MongoDB document-based structures
- `polars.DataFrame` → Rust-based, blazing-fast pandas alternative

## सबसे ज्यादा Daily Use में आने वाले (Summary)

- **Built-in**: list, dict, set, tuple
- **collections**: deque, Counter, defaultdict, namedtuple / dataclass
- **heapq** → Priority queue / heap operations
- **queue** → Thread-safe queues

बाकी custom या third-party तब यूज़ होते हैं जब specific performance या functionality चाहिए (जैसे LeetCode hard, large-scale systems, scientific computing)।

**क्या चाहिए?**  
- किसी particular data structure का **code example** (Trie, LRU Cache, Union-Find आदि)?  
- किसी की **time/space complexity** table?  
- Interview-style implementation guide?

बताओ! 😊  