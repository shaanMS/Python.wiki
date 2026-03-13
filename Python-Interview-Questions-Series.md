# 🐍 Top 130 Python Interview Questions (2026 Edition)  
**Any Level: Beginner → Intermediate → Advanced → FAANG-style**  
Basics से लेकर GIL, decorators, async, memory, OOP, libraries (NumPy/Pandas/FastAPI), RAG तक – सब cover!

<p align="center">
  <img src="https://img.shields.io/badge/Python-Interview-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/130+ Questions-2026-FF6F61?style=for-the-badge" alt="130 Questions">
  <img src="https://img.shields.io/badge/FAANG-Ready-4CAF50?style=for-the-badge" alt="FAANG Ready">
</p>

> Practice on LeetCode, HackerRank, GeeksforGeeks. Explain concepts + code + complexity हर question में!

---

## 1. Python Basics & Fundamentals  
<details>
<summary>📌 Click to expand (1–30)</summary>

1. What is Python, and what are its key features?  
2. Is Python an interpreted or compiled language?  
3. What is the difference between Python 2 and Python 3?  
4. What are the differences between lists and tuples?  
5. Explain mutable vs immutable objects in Python with examples.  
6. What is the difference between == and is operators?  
7. How does Python handle memory management and garbage collection?  
8. What is PEP 8, and why is it important?  
9. What are Python namespaces and scopes (LEGB rule)?  
10. Explain *args and **kwargs with examples.  
11. What is a lambda function? When to use it?  
12. What are list comprehensions, dict comprehensions, and set comprehensions?  
13. What is the difference between shallow copy and deep copy?  
14. How do you create a shallow copy and deep copy of a list?  
15. What is slicing in Python? Explain negative indexing.  
16. What is the Global Interpreter Lock (GIL) in Python?  
17. Why is Python slow compared to C/C++? How to make it faster?  
18. What are generators in Python? How are they different from functions?  
19. Explain yield vs return.  
20. What are iterators and iterables? How to create a custom iterator?  
21. What is a decorator? How to write a simple decorator?  
22. What are @staticmethod, @classmethod, and @property decorators?  
23. Explain __init__, __new__, __str__, __repr__ dunder methods.  
24. What is __slots__ and when to use it?  
25. What are metaclasses in Python?  
26. Explain multiple inheritance and Method Resolution Order (MRO).  
27. What is the diamond problem in multiple inheritance?  
28. How does super() work in Python?  
29. What is monkey patching in Python?  
30. Explain context managers and with statement.

</details>

---

## 2. Advanced Python & OOP  
<details>
<summary>🔧 Click to expand (31–60)</summary>

31. How to create a custom context manager using class and generator?  
32. What are closures in Python?  
33. What is a first-class function?  
34. Explain function scope and nonlocal keyword.  
35. What is recursion? Write a recursive factorial function.  
36. What are modules and packages in Python?  
37. What is __name__ == "__main__" used for?  
38. How to handle exceptions in Python? Explain try-except-else-finally.  
39. What is the difference between raise and assert?  
40. Explain custom exceptions.  
41. What are sets? When to use set over list?  
42. Explain frozenset.  
43. What is a defaultdict? Give an example.  
44. What is Counter in collections module?  
45. Explain namedtuple.  
46. What is deque? When is it better than list?  
47. How to implement a stack using list or deque?  
48. How to implement a queue?  
49. What is heapq module? How to create min-heap and max-heap?  
50. Explain bisect module for sorted lists.  
51. What is zip() function? How to unzip?  
52. Explain map(), filter(), reduce().  
53. What is enumerate()?  
54. How to reverse a string or list efficiently?  
55. Find duplicates in a list.  
56. Remove duplicates from a list while preserving order.  
57. Check if two strings are anagrams.  
58. Find the longest palindrome substring.  
59. Reverse words in a string.  
60. Check if a string is palindrome (ignore case/spaces).

</details>

---

## 3. Coding & Algorithm Problems  
<details>
<summary>💻 Click to expand (61–100)</summary>

61. Implement fizzbuzz.  
62. Find missing number in array 1 to n.  
63. Find pair with given sum (two sum).  
64. Find all pairs with given sum.  
65. Rotate array by k positions.  
66. Merge two sorted arrays.  
67. Find intersection of two lists.  
68. Sort a list of 0s, 1s, 2s (Dutch National Flag).  
69. Find majority element (Boyer-Moore).  
70. Kadane's algorithm for maximum subarray sum.  
71. Find longest increasing subsequence.  
72. Implement binary search.  
73. Implement bubble sort, selection sort, insertion sort.  
74. Implement merge sort, quick sort.  
75. What is time and space complexity of sorting algorithms?  
76. Explain Big O notation with Python examples.  
77. What is dynamic programming? Give example (fibonacci).  
78. Implement memoization in Python.  
79. What are *args in function definition vs unpacking * in calls?  
80. Explain walrus operator (:=).  
81. What are f-strings? Differences from .format().  
82. What is type hinting? Explain typing module.  
83. What is mypy? How to use static type checking?  
84. Explain async/await in Python.  
85. What is asyncio? How to run coroutines?  
86. Difference between threading and multiprocessing.  
87. What is multiprocessing module?  
88. Explain GIL impact on multithreading.  
89. How to achieve parallelism in Python?  
90. What is pickle and json? When to use which?  
91. Explain virtual environments (venv, virtualenv).  
92. What is pip? How to create requirements.txt?  
93. Explain __pycache__ and .pyc files.  
94. What are magic methods / dunder methods? List 10 common ones.  
95. How to make a class iterable?  
96. Explain operator overloading.  
97. What is @dataclass decorator?  
98. Difference between list comprehension and generator expression.  
99. How to profile Python code (timeit, cProfile)?  
100. What is pytest? How to write unit tests?

</details>

---

## 4. Libraries, Frameworks & Modern Topics  
<details>
<summary>🛠️ Click to expand (101–130)</summary>

101. Explain mock in unittest.  
102. What are pandas Series and DataFrame?  
103. Difference between loc and iloc in pandas.  
104. How to handle missing data in pandas?  
105. What is numpy array vs Python list?  
106. Explain broadcasting in numpy.  
107. How to vectorize operations in numpy?  
108. What is FastAPI? Key features.  
109. Difference between Flask and FastAPI.  
110. Explain dependency injection in FastAPI.  
111. What is Pydantic? Why use it?  
112. How to handle query parameters in FastAPI?  
113. What is SQLAlchemy? ORM vs Core.  
114. Explain async SQLAlchemy.  
115. What is pgvector? How to use for embeddings?  
116. Explain RAG pipeline in Python.  
117. What is LangChain or LlamaIndex?  
118. How to implement LRU Cache in Python?  
119. Implement Trie data structure.  
120. Implement LRU Cache using OrderedDict.  
121. Find kth largest element in unsorted array.  
122. Merge k sorted lists.  
123. Word break problem (DP).  
124. Longest common subsequence.  
125. Implement Dijkstra's algorithm.  
126. Explain Bellman-Ford.  
127. What is A* search?  
128. Implement graph BFS/DFS.  
129. Detect cycle in directed graph.  
130. Topological sort in DAG.

</details>

---

<p align="center">
  <img src="https://img.shields.io/badge/Practice%20Daily-LeetCode%20%2B%20GFG-2196F3?style=for-the-badge" alt="Practice">
  <img src="https://img.shields.io/badge/All%20The%20Best-Lucknow%20to%20FAANG-FF9800?style=for-the-badge" alt="Best Wishes">
</p>

**Pro Tip**: हर question के साथ code example + time/space complexity + edge cases discuss करो – interviewers impress होते हैं!  
किसी section में solutions, more questions, या specific topic (e.g., FastAPI या RAG) चाहिए? बताओ 😎🚀