# LeetCode solutions

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

| File | Problem | Idea | Time | Extra space |
|---|---|---|---|---|
| [`Daily1.py`](Daily1.py) | [452. Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Greedy: sort by start, keep the end of the current overlap, shoot a new arrow when a balloon starts after it | O(n log n) | O(n) for sorting |
| [`Daily2.py`](Daily2.py) | [9. Palindrome Number](https://leetcode.com/problems/palindrome-number/) | Reverse the digits with arithmetic, without converting to a string | O(log n) | O(1) |

`Daily2.py` is written for Python 2, where `/` on integers rounds down. For Python 3, change `temp/=10` to `temp//=10`.
