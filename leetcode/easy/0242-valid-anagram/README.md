# Valid Anagram

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

 

Original
Python3
 **Example 1:** 

 **Input:** s = "anagram", t = "nagaram"

 **Output:** true

 **Example 2:** 

 **Input:** s = "rat", t = "car"

 **Output:** false

 

 **Constraints:** 

- `1 <= s.length, t.length <= 5 * 104`
- `s` and `t` consist of lowercase English letters.

 

 **Follow up:** What if the inputs contain Unicode characters? How would you adapt your solution to such a case?

## Solution

**Language:** Python  
**Runtime:** 18 ms (beats 21.23%)  
**Memory:** 20.4 MB (beats 8.98%)  
**Submitted:** 2027-01-01T18:14:04.339Z  

```py
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        result1=sorted(s)
        result2=sorted(t)
        if(result1==result2):
            return True
        else:
            return False
```

---

[View on LeetCode](https://leetcode.com/problems/valid-anagram/)