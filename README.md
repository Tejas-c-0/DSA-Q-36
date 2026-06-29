# 🌡️ LeetCode 739 — Daily Temperatures

<p align="center">

<img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white">

<img src="https://img.shields.io/badge/Difficulty-Medium-orange?style=for-the-badge">

<img src="https://img.shields.io/badge/Pattern-Monotonic%20Stack-success?style=for-the-badge">

<img src="https://img.shields.io/badge/Status-Solved-brightgreen?style=for-the-badge">

</p>

---

# 📖 Problem Statement

Given an array of daily temperatures, return an array where each element represents the number of days until a warmer temperature.

If no warmer day exists, return **0** for that day.

---

# 🧠 Pattern Used

- ✅ Stack
- ✅ Monotonic Stack
- ✅ Array

---

# 💡 Intuition

A brute-force solution compares every day with all future days.

```
Time Complexity = O(n²)
```

Instead, use a **Monotonic Stack** to remember the indices of days whose next warmer temperature has not yet been found.

Whenever the current temperature is warmer than the temperature at the top index of the stack, we have found the answer for that previous day.

---

# 🎯 Visual Dry Run

Input

```text
[73,74,75,71,69,72,76,73]
```

---

### Day 0 → 73

```
Stack

┌───┐
│ 0 │
└───┘
```

---

### Day 1 → 74

```
74 > 73 ✅

Pop index 0

Answer

result[0] = 1
```

Stack

```
┌───┐
│ 1 │
└───┘
```

---

### Day 2 → 75

```
75 > 74 ✅

Pop index 1

result[1] = 1
```

Stack

```
┌───┐
│ 2 │
└───┘
```

---

### Day 5 → 72

```
72 > 69 ✅

result[4] = 1

72 > 71 ✅

result[3] = 2
```

---

### Final Output

```python
[1,1,4,2,1,1,0,0]
```

---

# ⚙️ Algorithm

```
Create result array filled with zeros

Create empty stack

Traverse temperatures

    While stack is not empty
    and current temperature is warmer

        Pop previous index

        Store waiting days

    Push current index

Return result
```

---

# 💻 Python Solution

```python
class Solution(object):
    def dailyTemperatures(self, temperatures):

        result = [0] * len(temperatures)
        stack = []

        for i in range(len(temperatures)):

            while stack and temperatures[i] > temperatures[stack[-1]]:

                index = stack.pop()

                result[index] = i - index

            stack.append(i)

        return result
```

---

# 📊 Complexity Analysis

| Operation | Complexity |
|------------|-----------:|
| Traversal | O(n) |
| Push | O(1) |
| Pop | O(1) |
| Overall Time | **O(n)** |
| Space | **O(n)** |

---

# 🔥 Why Monotonic Stack?

Instead of storing temperatures,

we store **indices**.

Example

```
Temperature

73 74 75

Index

0 1 2
```

When a warmer day is found:

```
Waiting Days

Current Index - Previous Index
```

Example

```
2 - 0 = 2
```

This is why indices are stored instead of temperatures.

---

# 📚 Key Learning

- ✅ Learned the **Monotonic Stack** pattern.
- ✅ Stored **indices** instead of values.
- ✅ Solved the problem in **O(n)** instead of **O(n²)**.
- ✅ Used a stack to find the **next greater element** efficiently.
- ✅ Understood how stack-based patterns optimize array traversal.

---

# 🚀 Related Problems

- ✅ Valid Parentheses
- ✅ Min Stack
- ✅ Evaluate Reverse Polish Notation
- ✅ Next Greater Element I
- ✅ Next Greater Element II
- ✅ Online Stock Span
- ✅ Largest Rectangle in Histogram
- ✅ Trapping Rain Water

---

# ⭐ Conclusion

This problem introduced the **Monotonic Stack**, one of the most powerful interview patterns.

Instead of comparing every element with future elements, the stack efficiently tracks unresolved indices, reducing the time complexity from **O(n²)** to **O(n)**.

---

<p align="center">

⭐ If you found this solution helpful, consider giving this repository a star!

</p>
