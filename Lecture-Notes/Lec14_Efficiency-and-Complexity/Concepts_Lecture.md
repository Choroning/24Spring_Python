# Lecture 14 — Efficiency and Complexity

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Measure running time with `time.perf_counter()` and `timeit`, and explain the limits of timing and the method of counting operations
> 2. Explain the definitions of big-O and big-Theta notation, and find the time complexity of code from the structure of its loops
> 3. Fix code with hidden costs based on the costs of the main operations of lists, dictionaries, and sets
> 4. Find and compare the numbers of comparisons of sequential search and binary search, and of selection sort and merge sort
> 5. Confirm complexity with experiments that double the input, and choose among solutions to the same problem by comparing their complexity

---

## Table of Contents

- [1. Measuring Efficiency](#1-measuring-efficiency)
  - [1.1 Timing a Program](#11-timing-a-program)
  - [1.2 timeit](#12-timeit)
  - [1.3 Counting Operations](#13-counting-operations)
- [2. Growth Rates and Asymptotic Notation](#2-growth-rates-and-asymptotic-notation)
  - [2.1 Input Size and the Worst Case](#21-input-size-and-the-worst-case)
  - [2.2 Big-O Notation](#22-big-o-notation)
  - [2.3 Big-Theta Notation](#23-big-theta-notation)
  - [2.4 Complexity Classes](#24-complexity-classes)
  - [2.5 Rules for Finding Complexity](#25-rules-for-finding-complexity)
- [3. Costs of Built-in Type Operations](#3-costs-of-built-in-type-operations)
  - [3.1 Lists](#31-lists)
  - [3.2 Dictionaries and Sets](#32-dictionaries-and-sets)
  - [3.3 Hidden Costs](#33-hidden-costs)
- [4. Searching](#4-searching)
  - [4.1 Sequential Search](#41-sequential-search)
  - [4.2 Binary Search](#42-binary-search)
  - [4.3 The bisect Module](#43-the-bisect-module)
- [5. Sorting](#5-sorting)
  - [5.1 Selection Sort](#51-selection-sort)
  - [5.2 Merge Sort and the Built-in Sort](#52-merge-sort-and-the-built-in-sort)
- [6. Choosing Solutions by Complexity](#6-choosing-solutions-by-complexity)
  - [6.1 Three Solutions for Duplicate Detection](#61-three-solutions-for-duplicate-detection)
  - [6.2 The Doubling Experiment](#62-the-doubling-experiment)
  - [6.3 Exponential Time](#63-exponential-time)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Measuring Efficiency

### 1.1 Timing a Program

When several programs do the same job, the one that finishes sooner and uses less memory is better. The difference is invisible for small inputs, but for large inputs it can be the difference between seconds and hours. This unit deals mainly with time. The most direct method is to read the clock before and after running. `time.perf_counter()` returns, in seconds as a float, the value of the clock with the highest available resolution, suited to measuring short durations. The reference point of this value is undefined, so only the **difference** between the results of two calls is meaningful [1].

```python
import time

def total(n):
    s = 0
    for i in range(n):
        s += i
    return s

for n in [10**5, 10**6, 10**7]:
    start = time.perf_counter()
    total(n)
    elapsed = time.perf_counter() - start
    print(f"n = {n:>10,}: {elapsed:.4f} s")
```

```text
n =    100,000: 0.0016 s
n =  1,000,000: 0.0171 s
n = 10,000,000: 0.1690 s
```

Each time `n` grows 10 times, the time also grows about 10 times. These figures, however, like every timing output in this unit, were measured on one computer when this unit was written, and they vary slightly even when rerun on the same computer. This is because running time depends not only on the program but also on the computer's performance, the Python version, and other programs running at the same time.

### 1.2 timeit

Timing short code only once gives large errors. The standard module `timeit` measures time by running the code many times, and it is designed to avoid common traps in measuring execution time [2]. For example, it temporarily turns off garbage collection during the timing and uses `time.perf_counter()` as its default clock [2].

```pycon
>>> import timeit
>>> timeit.timeit("sum(range(1000))", number=10000)
0.048130542010767385
>>> times = timeit.repeat("sum(range(1000))", number=10000)
>>> [round(t, 4) for t in times]
[0.0487, 0.0477, 0.0472, 0.0473, 0.0474]
>>> min(times)
0.04719791698153131
```

`timeit.timeit(statement, number=count)` returns the total time in seconds for running the statement `number` times, so one run takes about 0.048 / 10000 = 4.8 microseconds. If `number` is not given, the default of 1,000,000 runs is used [2]. `timeit.repeat()` repeats this measurement `repeat` times (5 by default) and returns a list of the results, shown above rounded to 4 decimal places. The Python documentation advises looking at the **minimum** rather than the mean or standard deviation of the results, because the lowest value is close to a lower bound on how fast the computer can run the code, and higher values are usually caused by other processes interfering [2].

From a command window, run it as in `python -m timeit "sum(range(1000))"`. If the number of loops is not given, it chooses by itself the first count among 1, 2, 5, 10, 20, 50, ... for which the total time is at least 0.2 seconds, and it shows the best of five measurements [2].

```text
50000 loops, best of 5: 5.58 usec per loop
```

### 1.3 Counting Operations

Timing has its limits. The results differ from computer to computer, timing large inputs takes long, and above all, a program can be timed only after it is written. So a way to judge efficiency from the code alone is needed. Operations such as addition, comparison, assignment, and indexing, which take a constant time regardless of the input size, are treated as **basic operations**, and the number of basic operations a program executes is counted as a function of the input size $n$.

`total(n)` of Section 1.1 performs one operation for `s = 0`, two per iteration for assigning the next value to `i` and computing `s += i`, and one for `return`, for $2n + 2$ in all. Depending on how the details are counted, it may come to $3n + 2$, but either way it is **proportional to $n$**. This agrees with the measurement in Section 1.1, where the time grew about 10 times when $n$ grew 10 times. What matters when comparing efficiency is this proportionality, and Section 2 covers the notation that expresses it.

---

<br>

## 2. Growth Rates and Asymptotic Notation

### 2.1 Input Size and the Worst Case

The number of operations depends on the **size** of the input. It is usual to take the number of elements for a list, the length for a string, and the value of the number for a function that takes one integer as the size $n$. Even for the same size, the number of operations can differ with the input. A sequential search for a value in a list ([Lecture 7, Section 4.1](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#41-searching-for-elements)) makes one comparison if the value is at the front, and $n$ comparisons if it is at the end or absent.

> **Definition:** The **worst case** is the cost on the input that requires the most operations among inputs of the same size.

Efficiency is usually discussed in terms of the worst case, because the worst case guarantees that no input takes longer. The case with the fewest operations (the best case) gives no guarantee, and the average case can be determined only if the distribution of inputs is known.

### 2.2 Big-O Notation

Asymptotic notation drops the constants and smaller terms that change with the counting method, as in $2n + 2$ and $3n + 2$, and keeps only **how fast** the number of operations grows as $n$ grows.

> **Definition:** If, for a number of operations $f(n)$, there are positive constants $c$ and $n_0$ such that $f(n) \le c \cdot g(n)$ for all $n \ge n_0$, we write $f(n) = O(g(n))$ and read it "$f(n)$ is big-O of $g(n)$." This notation is called **big-O notation**.

$O(g(n))$ is an **upper bound** stating that $f(n)$ does not exceed a constant multiple of $g(n)$ once $n$ is large enough. For example, if $f(n) = 2n + 2$, then $2n + 2 \le 3n$ for $n \ge 2$, so the definition holds with $c = 3$ and $n_0 = 2$, and $2n + 2 = O(n)$. If $f(n) = 3n^2 + 5n + 7$, then $5n \le 5n^2$ and $7 \le 7n^2$ for $n \ge 1$, so $f(n) \le 15n^2$ and $f(n) = O(n^2)$.

> **Caution:** Since it is an upper bound, $2n + 2 = O(n^2)$ is also true by the definition. But writing it that way amounts to calling the code slower than it is, which is not useful. When stating complexity, use the smallest upper bound that holds.

### 2.3 Big-Theta Notation

When the growth can be bounded by the same function from below as well as from above, the growth rate can be stated exactly.

> **Definition:** If there are positive constants $c_1$, $c_2$, and $n_0$ such that $c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n)$ for all $n \ge n_0$, we write $f(n) = \Theta(g(n))$ and read it "$f(n)$ is big-Theta of $g(n)$." This notation is called **big-Theta notation**.

$2n + 2$ is $\Theta(n)$, since $2n \le 2n + 2 \le 3n$ for $n \ge 2$. On the other hand, $2n + 2 = O(n^2)$ is true, but it is not $\Theta(n^2)$, because as $n$ grows, $2n + 2$ becomes smaller than any positive constant multiple of $n^2$. In everyday use, $O$ is often used in the sense of $\Theta$, so "this function is $O(n)$" usually means the smallest upper bound, that is, $\Theta(n)$.

### 2.4 Complexity Classes

Frequently encountered growth rates fall into a few classes. The following table computes the value of each growth rate at $n$ = 10, 100, and 1000 ($\log$ is the base-2 logarithm).

| Class | Name | Example | $n = 10$ | $n = 100$ | $n = 1000$ |
|:-----|:-----|:-----|:-----|:-----|:-----|
| $O(1)$ | Constant | Indexing a list | 1 | 1 | 1 |
| $O(\log n)$ | Logarithmic | Binary search | 3.3 | 6.6 | 10.0 |
| $O(n)$ | Linear | Sequential search | 10 | 100 | 1,000 |
| $O(n \log n)$ | Log-linear | Merge sort | 33 | 664 | 9,966 |
| $O(n^2)$ | Quadratic | Selection sort | 100 | 10,000 | 1,000,000 |
| $O(2^n)$ | Exponential | Fibonacci by simple recursion | 1,024 | about $1.27 \times 10^{30}$ | about $1.07 \times 10^{301}$ |

*Table 1. Main complexity classes and their values by input size*

Growth gets faster further down the table. When $n$ is 1000, $O(\log n)$ is about 10 operations, but $O(n^2)$ is a million, and $O(2^n)$ is a number no computer could ever finish. So for problems whose inputs can grow, an algorithm of a lower class makes a far bigger difference than a faster computer. The simple recursion for Fibonacci numbers grows not exactly as $2^n$ but at a rate of about $1.618^n$ ([Lecture 12, Section 4.2](../Lec12_Recursion/Concepts_Lecture.md#42-the-growth-of-the-number-of-calls)), but it is exponential time all the same (Section 6.3).

### 2.5 Rules for Finding Complexity

The complexity of code is found with the following rules.

- **Drop constants and smaller terms:** $3n^2 + 5n + 7$ is $O(n^2)$, and $100n$ is $O(n)$.
- **Add sequential parts:** An $O(n)$ loop followed by an $O(n^2)$ loop is $O(n + n^2) = O(n^2)$. The largest term determines the whole.
- **Multiply nested parts:** A loop that runs $n$ times inside a loop that runs $n$ times is $O(n \cdot n) = O(n^2)$.
- **Halving gives a logarithm:** If the remaining size halves with each iteration, the number of iterations is about $\log_2 n$.
- **A function call adds the cost of that function:** Calling an $O(n)$ function or operation inside a loop multiplies its cost by the number of iterations (Section 3.3).

The following function counts all pairs of two different positions $i < j$.

```python
def count_pairs(n):
    steps = 0
    for i in range(n):
        for j in range(i + 1, n):
            steps += 1
    return steps

for n in [10, 100, 1000]:
    print(n, count_pairs(n), n * (n - 1) // 2)
```

```text
10 45 45
100 4950 4950
1000 499500 499500
```

The inner loop runs $n - 1$ times when $i = 0$, $n - 2$ times when $i = 1$, ..., and 0 times at the end, for $(n - 1) + (n - 2) + \cdots + 1 + 0 = n(n - 1)/2$ times in all. The two equal columns of the output confirm this. Since $n(n - 1)/2 = n^2/2 - n/2$, this function is $O(n^2)$. Even though the inner loop gets shorter and shorter, the nested loops are still quadratic. The next function counts how many times `n` is halved until it becomes 1.

```python
def halvings(n):
    steps = 0
    while n > 1:
        n = n // 2
        steps += 1
    return steps

for n in [8, 1000, 1_000_000]:
    print(n, halvings(n))
```

```text
8 3
1000 9
1000000 19
```

8 becomes 1 in three steps, through 4, 2, and 1, and even a million takes only 19 steps. The number of iterations is $\lfloor \log_2 n \rfloor$, so this function is $O(\log n)$. Even when the input grows 1,000 times, the iterations increase by only about 10. This is why the binary search of Section 4.2 is fast.

> **[Algorithms]** Asymptotic notation also includes big-Omega ($\Omega$), which expresses a lower bound, and rigorous methods of analyzing the efficiency of algorithms, including finding the complexity of recursive algorithms by setting up recurrences, the average case, and amortized analysis (Section 3.1), are covered in an algorithms course.

---

<br>

## 3. Costs of Built-in Type Operations

### 3.1 Lists

To find the complexity of code, one must also know the cost of each operation such as `in`, `append()`, and `pop()`, because a single operation may look like one line yet scan every element inside. The following table is part of the list operation costs that the Python documentation summarizes for CPython, the standard implementation. $n$ is the number of elements in the list, and $k$ is an index [3].

| Operation | Cost |
|:-----|:-----|
| Indexing `a[k]`, assignment `a[k] = x`, length `len(a)` | $O(1)$ |
| Appending at the end `a.append(x)`, popping from the end `a.pop()` | $O(1)$ (amortized) |
| Popping at position $k$ `a.pop(k)`, inserting `a.insert(k, x)`, deleting `del a[k]` | $O(n - k)$ |
| Membership test `x in a`, `min(a)`, `max(a)`, iteration | $O(n)$ |
| Slicing `a[i:j]` | $O(j - i)$ |
| Copying `a.copy()` | $O(n)$ |
| Sorting `a.sort()` | $O(n \log n)$ |

*Table 2. Costs of list operations in CPython*

Popping or inserting at position $k$ requires moving every element after it by one place, so the front ($k = 0$) is the most expensive, and the end, where nothing moves, is $O(1)$ [3]. `len()` answers immediately without counting because the number of elements is stored in the object [3].

> **[Data Structures]** A list stores its elements in contiguous storage (an array) and reserves spare slots in advance. `append()` usually puts the element straight into a free slot, so it is $O(1)$, but when the slots run out, all elements are moved to a larger space, so that one operation becomes $O(n)$. When this cost is spread over many operations so that the average is $O(1)$, it is called an **amortized** cost [3]. The implementation of dynamic arrays and amortized analysis are covered in a data structures course.

### 3.2 Dictionaries and Sets

Dictionaries and sets are implemented as hash tables ([Lecture 7, Section 10.1](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#101-properties-of-sets)) and go straight to a key or element by its hash value. So the following operations are $O(1)$ on average [3].

| Operation | Dictionary | Set |
|:-----|:-----|:-----|
| Membership test | `key in d`: $O(1)$ | `x in s`: $O(1)$ |
| Lookup, insertion, deletion | `d[key]`, `d[key] = v`, `del d[key]`: $O(1)$ | `s.add(x)`, `s.discard(x)`: $O(1)$ |
| Iteration, copying | $O(n)$ | $O(n)$ |
| Union `s1 \| s2` | Not applicable | $O(\mathrm{len}(s_1) + \mathrm{len}(s_2))$ |
| Intersection `s1 & s2` | Not applicable | $O(\min(\mathrm{len}(s_1), \mathrm{len}(s_2)))$ |

*Table 3. Average costs of dictionary and set operations in CPython*

These costs are averages that assume hash values are spread out well enough that collisions are rare. In the worst case, where every key has the same hash value, the $O(1)$ operations become $O(n)$ [3]. For keys of built-in types such as integers and strings, the average can be assumed to hold.

### 3.3 Hidden Costs

If a one-line operation is $O(n)$, then the moment that line is placed inside a loop that runs $n$ times, the code becomes $O(n^2)$. The following are two functions that find the values present in both of two lists.

```python
import time

def common_list(a, b):
    return [x for x in a if x in b]

def common_set(a, b):
    b_set = set(b)
    return [x for x in a if x in b_set]

for n in [5_000, 10_000, 20_000]:
    a = list(range(0, 2 * n, 2))
    b = list(range(0, 3 * n, 3))
    for f in (common_list, common_set):
        start = time.perf_counter()
        result = f(a, b)
        t = time.perf_counter() - start
        print(f"{f.__name__:11} n={n:>6,}: {t:.4f} s")
```

```text
common_list n= 5,000: 0.0462 s
common_set  n= 5,000: 0.0001 s
common_list n=10,000: 0.1690 s
common_set  n=10,000: 0.0002 s
common_list n=20,000: 0.7041 s
common_set  n=20,000: 0.0004 s
```

In `common_list`, `x in b` is a membership test on a list and so $O(n)$, and it is done for every element of `a`, so the whole is $O(n^2)$. Each time $n$ doubles, the time grows about four times. `common_set` spends $O(n)$ converting `b` to a set once, and each membership test is $O(1)$ on average, so the whole is $O(n)$, and the time roughly doubles. The two functions give the same result, but when $n$ is 20,000, their times differ by more than a thousand times. When the same list must be searched many times, converting it once to a set or dictionary is the standard remedy in this situation.

`pop(0)`, which takes an element from the front of a list, is also a hidden cost. As seen in Section 3.1, it moves all remaining elements and so is $O(n)$. When elements must be added and removed at both ends, as in a queue where the first in is the first out, use `collections.deque` [3]. A `deque` adds and pops at either end in about $O(1)$, and `popleft()` removes and returns the element at its left end [4].

```python
import time
from collections import deque

def drain_list(n):
    q = list(range(n))
    while q:
        q.pop(0)

def drain_deque(n):
    q = deque(range(n))
    while q:
        q.popleft()

for n in [50_000, 100_000, 200_000]:
    for f in (drain_list, drain_deque):
        start = time.perf_counter()
        f(n)
        t = time.perf_counter() - start
        print(f"{f.__name__:11} n={n:>7,}: {t:.4f} s")
```

```text
drain_list  n= 50,000: 0.1448 s
drain_deque n= 50,000: 0.0009 s
drain_list  n=100,000: 0.6582 s
drain_deque n=100,000: 0.0019 s
drain_list  n=200,000: 2.5028 s
drain_deque n=200,000: 0.0037 s
```

Taking out every element one at a time does $n$ calls of the $O(n)$ `pop(0)` for a list, which is $O(n^2)$, while it is $O(n)$ for a `deque`. In the output, when `n` doubles, the time for the list grows about four times and the time for the `deque` about twice.

Joining strings with `+` in a loop also calls for care. The Python documentation explains that concatenating immutable sequences always creates a new object, so building a sequence by repeated concatenation costs time proportional to the square of the total length. It recommends that for strings the pieces be collected in a list and joined once at the end with `str.join()` [5].

```python
words = ["apple", "banana", "cherry"]
parts = []
for w in words:
    parts.append(w.upper())
print(", ".join(parts))
```

```text
APPLE, BANANA, CHERRY
```

---

<br>

## 4. Searching

### 4.1 Sequential Search

**Sequential search** compares the elements of a list one by one from the front and stops when the target value appears, and it is what `in` and `index()` of lists do ([Lecture 7, Section 4.1](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#41-searching-for-elements)). It works on unsorted lists, but it makes $n$ comparisons in the worst case and so is $O(n)$. The following applies a sequential search that also returns the number of comparisons, and the binary search of Section 4.2, to a sorted list of a million elements.

```python
def linear_search(a, target):
    steps = 0
    for i in range(len(a)):
        steps += 1
        if a[i] == target:
            return i, steps
    return -1, steps

def binary_search(a, target):
    lo, hi = 0, len(a) - 1
    steps = 0
    while lo <= hi:
        steps += 1
        mid = (lo + hi) // 2
        if a[mid] == target:
            return mid, steps
        elif a[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1, steps

data = list(range(0, 2_000_000, 2))
for target in [0, 999_998, 1_999_998, 7]:
    print(target, linear_search(data, target),
          binary_search(data, target))
```

```text
0 (0, 1) (0, 19)
999998 (499999, 500000) (499999, 1)
1999998 (999999, 1000000) (999999, 20)
7 (-1, 1000000) (-1, 20)
```

`data` holds the million even numbers from 0 to 1,999,998. Each pair in the result is (index found, number of comparisons), with index -1 if the value is absent. Sequential search finds 0 at the front in one comparison, but it makes a million comparisons for the value at the end and for the absent value 7.

### 4.2 Binary Search

**Binary search** repeatedly compares with the middle element of the range in a sorted list and keeps only the right half if the target is larger or only the left half if it is smaller. [Lecture 12, Section 5.1](../Lec12_Recursion/Concepts_Lecture.md#51-binary-search) wrote the same method recursively, and `binary_search` of Section 4.1 writes it with a loop.

- **`lo`, `hi`:** The first and last indices of the remaining range. While `lo <= hi`, the range is not empty.
- **`mid`:** The middle index of the range. If `a[mid]` is smaller than the target, the target can be only to the right of `mid`, so `lo = mid + 1` discards the left half.

Each comparison halves the range, so for $n$ elements, the range becomes empty after about $\log_2 n + 1$ comparisons even in the worst case. Since $\log_2 1{,}000{,}000 \approx 19.9$, binary search made at most 20 comparisons in the output of Section 4.1. 999,998, which is in the middle, was found on the first comparison. The worst cases of sequential search and binary search are a million and 20 comparisons, which shows the difference between $O(n)$ and $O(\log n)$ directly.

> **Caution:** Binary search gives the right answer **only when the list is sorted**. On an unsorted list, it may report a value that is present as absent. Also, sorting itself costs $O(n \log n)$, so for a single search, one sequential search ($O(n)$) is better than sorting and then searching. For $k$ searches in the same list, sequential search costs $O(kn)$, while sorting once and using binary search costs $O(n \log n + k \log n)$, so the larger $k$ is, the more sorting pays off.

### 4.3 The bisect Module

The standard module `bisect` provides binary search functions that help keep a list in sorted order [6]. `bisect_left(a, x)` returns the position at which `x` would be inserted while keeping `a` sorted, and if values equal to `x` are already present, it returns the position to their left. `bisect_right(a, x)` returns the position to the right of the equal values [6].

```pycon
>>> from bisect import bisect_left, bisect_right, insort
>>> a = [10, 20, 20, 30]
>>> bisect_left(a, 20), bisect_right(a, 20)
(1, 3)
>>> bisect_left(a, 25), bisect_left(a, 5), bisect_left(a, 99)
(3, 0, 4)
>>> insort(a, 25)
>>> a
[10, 20, 20, 25, 30]
```

`insort(a, x)` inserts `x` at the place that fits the sorted order. Finding the place is $O(\log n)$, but moving the following elements during insertion costs $O(n)$, so the insertion determines the overall cost [6]. To find whether a value is present and where, check the value at the position returned by `bisect_left()`, as in the following function from the Python documentation [6].

```python
from bisect import bisect_left

def index(a, x):
    i = bisect_left(a, x)
    if i != len(a) and a[i] == x:
        return i
    raise ValueError
```

For `[10, 20, 20, 25, 30]`, `index(a, 30)` returns 4, and for the absent value 15, the value at position 1 returned by `bisect_left()` is 20, so `ValueError` is raised.

---

<br>

## 5. Sorting

### 5.1 Selection Sort

**Selection sort** repeatedly selects the smallest of the remaining elements and swaps it with the element at the front. The sorted part grows one position at a time from the front.

```python
def selection_sort(a):
    a = a.copy()
    comparisons = 0
    for i in range(len(a) - 1):
        smallest = i
        for j in range(i + 1, len(a)):
            comparisons += 1
            if a[j] < a[smallest]:
                smallest = j
        a[i], a[smallest] = a[smallest], a[i]
    return a, comparisons

print(selection_sort([5, 2, 9, 1, 7]))
for n in [10, 100, 1000]:
    _, c = selection_sort(list(range(n, 0, -1)))
    print(n, c, n * (n - 1) // 2)
```

```text
([1, 2, 5, 7, 9], 10)
10 45 45
100 4950 4950
1000 499500 499500
```

- **Lines 4-9:** To find the value for position `i`, the elements from `i + 1` to the end are compared with the smallest so far. The outer loop fixes the first position of the unsorted part.
- **Line 10:** Swaps the smallest value found with position `i` (tuple unpacking of [Lecture 7, Section 7.4](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#74-tuple-unpacking)).

The number of comparisons is $n(n - 1)/2$, with the same structure as `count_pairs` of Section 2.5, and it does not decrease even if the input is already sorted. So selection sort is always $\Theta(n^2)$. The bubble sort of [Lecture 8, Section 1.2](../Lec08_Classes-and-Objects/Concepts_Lecture.md#12-writing-a-sort-function) also makes $O(n^2)$ comparisons through repeated passes comparing neighboring elements.

### 5.2 Merge Sort and the Built-in Sort

The **merge sort** of [Lecture 12, Section 5.4](../Lec12_Recursion/Concepts_Lecture.md#54-merge-sort) splits a list in half, sorts each half recursively, and merges the two sorted lists. There are about $\log_2 n$ levels of halving, and merging at each level takes about $n$ comparisons in total, so the number of comparisons is about $n \log_2 n$, that is, $O(n \log n)$. When $n$ is a million, selection sort makes about $5 \times 10^{11}$ comparisons and merge sort about $2 \times 10^7$, a difference of more than 20,000 times.

In practice, sorting is not written by hand; the built-in `sorted()` and `list.sort()` ([Lecture 7, Section 4.3](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#43-sorting)) are used. In CPython, this sort is $O(n \log n)$ in the worst case, and it is adaptive: input that is already sorted or reverse-sorted takes only $O(n)$ comparisons [3]. Unlike selection sort, it takes advantage of the state of the input.

> **[Algorithms]** It is known that a sort that determines order only by comparing two elements cannot make fewer comparisons than a number proportional to $n \log n$ in the worst case. So merge sort is asymptotically optimal as a comparison sort. The proof of this lower bound and other sorts such as quicksort and heapsort are covered in an algorithms course.

---

<br>

## 6. Choosing Solutions by Complexity

### 6.1 Three Solutions for Duplicate Detection

The same problem can have different complexities depending on the solution. The following runs three functions that check whether a list contains any value more than once on a list of 5,000 distinct integers. There are no duplicates, so this is the worst case, in which all three functions must check to the end.

```python
import random
import time

def has_dup_pairs(a):
    for i in range(len(a)):
        for j in range(i + 1, len(a)):
            if a[i] == a[j]:
                return True
    return False

def has_dup_sort(a):
    s = sorted(a)
    for i in range(len(s) - 1):
        if s[i] == s[i + 1]:
            return True
    return False

def has_dup_set(a):
    return len(set(a)) != len(a)

random.seed(2)
data = random.sample(range(10**9), 5000)
for f in (has_dup_pairs, has_dup_sort, has_dup_set):
    start = time.perf_counter()
    result = f(data)
    t = time.perf_counter() - start
    print(f"{f.__name__:13} {result}  {t:.5f} s")
```

```text
has_dup_pairs False  0.25600 s
has_dup_sort  False  0.00041 s
has_dup_set   False  0.00012 s
```

- **`has_dup_pairs`:** Compares every pair, so it is $O(n^2)$, as in Section 2.5.
- **`has_dup_sort`:** After sorting, equal values are adjacent, so only neighboring pairs need comparing. Sorting $O(n \log n)$ plus comparing $O(n)$ gives $O(n \log n)$.
- **`has_dup_set`:** A set holds equal values only once ([Lecture 7, Section 10.1](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#101-properties-of-sets)), so if the size shrinks, there was a duplicate. Building the set costs $O(n)$ on average.

`random.sample(range(10**9), 5000)` chooses 5,000 distinct integers from those at least 0 and less than $10^9$. The three functions give the same answer, but even with only 5,000 elements, the first, quadratic solution is hundreds to thousands of times slower than the other two. However, `has_dup_set` can be used only when the elements are hashable ([Lecture 7, Section 7.5](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#75-hashable-tuples-and-dictionary-keys)), and `has_dup_sort` only when the elements can be compared by size. Even the solution with the lowest complexity is chosen only after checking its conditions of use.

### 6.2 The Doubling Experiment

When the complexity of code is hard to analyze or the result of an analysis should be confirmed, measure the time while doubling the input size and look at the ratios. For $O(n)$, the time grows about 2 times; for $O(n^2)$, about 4 times; and for $O(n \log n)$, slightly more than 2 times. The following compares the times of selection sort and the built-in `sorted()`.

```python
import random
import time

def selection_sort(a):
    a = a.copy()
    for i in range(len(a) - 1):
        smallest = i
        for j in range(i + 1, len(a)):
            if a[j] < a[smallest]:
                smallest = j
        a[i], a[smallest] = a[smallest], a[i]
    return a

def seconds(f, data):
    start = time.perf_counter()
    f(data)
    return time.perf_counter() - start

random.seed(1)
for n in [1000, 2000, 4000, 8000]:
    data = [random.random() for _ in range(n)]
    t1 = seconds(selection_sort, data)
    t2 = seconds(sorted, data)
    print(f"n={n:>5}: selection {t1:.4f} s, sorted {t2:.6f} s")
```

```text
n= 1000: selection 0.0081 s, sorted 0.000048 s
n= 2000: selection 0.0321 s, sorted 0.000103 s
n= 4000: selection 0.1249 s, sorted 0.000233 s
n= 8000: selection 0.5480 s, sorted 0.000493 s
```

The times of selection sort, 0.0081, 0.0321, 0.1249, and 0.5480 seconds, grow about 4 times each step, which agrees with $O(n^2)$, and `sorted()` grows about 2.1 times each step, which agrees with $O(n \log n)$. The measured values differ from computer to computer, but the **ratios** stay nearly the same across computers. Looking at ratios instead of absolute times is the way to avoid the limits of measurement seen in Section 1.1. On the other hand, when $n$ is small, fixed costs take a large share of the time and blur the ratios, so measure at sizes where the times are not too short.

### 6.3 Exponential Time

In [Lecture 12, Section 4.2](../Lec12_Recursion/Concepts_Lecture.md#42-the-growth-of-the-number-of-calls), the simple recursion for Fibonacci numbers `fib(n)` is called $2F_{n+1} - 1$ times, and memoization in Section 4.3 reduced this to $2n - 1$ calls. Computing the two numbers of calls for various $n$ gives the following.

| $n$ | Simple Recursion $2F_{n+1} - 1$ | Memoization $2n - 1$ |
|:-----|:-----|:-----|
| 10 | 177 | 19 |
| 20 | 21,891 | 39 |
| 30 | 2,692,537 | 59 |
| 40 | 331,160,281 | 79 |

*Table 4. Numbers of calls for computing Fibonacci numbers*

The simple recursion is exponential time, with the calls growing about 120 times ($1.618^{10} \approx 123$) each time $n$ grows by 10, while memoization is linear time, proportional to $n$. An exponential-time algorithm becomes unusable as soon as $n$ grows a little, so it is changed into a method that finds the structure of solving the same subproblems repeatedly and stores the answers ([Lecture 12, Section 4.3](../Lec12_Recursion/Concepts_Lecture.md#43-memoization)) or into iteration that builds up from small answers ([Lecture 12, Section 4.5](../Lec12_Recursion/Concepts_Lecture.md#45-computing-by-iteration)).

---

<br>

## Concept Applications

Efficiency problems usually appear in the following situations, and complexity is used to judge their causes and remedies.

| Situation | Judgment and Remedy |
|:-----|:-----|
| `in` is used on a list inside a loop | An $O(n)$ operation repeated $n$ times gives $O(n^2)$. Converting the list once to a set gives $O(n)$ (Section 3.3). |
| A list is used as a queue, taking elements with `pop(0)` | `pop(0)` is $O(n)$, so switch to `popleft()` of `collections.deque` (Section 3.3). |
| A long string is built with `+` in a loop | Collect the pieces in a list and join them once with `str.join()` (Section 3.3). |
| A value is searched for many times in an unchanging sorted list | Use binary search or `bisect` to find it in $O(\log n)$ each time (Sections 4.2 and 4.3). |
| A value is searched for only once in an unsorted list | Sorting costs $O(n \log n)$, so a sequential search, $O(n)$, is better (Section 4.2). |
| One is about to write a sort function by hand | Selection sort is $\Theta(n^2)$, so use `sorted()` or `list.sort()`, which is $O(n \log n)$ (Sections 5.1 and 5.2). |
| Doubling the input made the time four times longer | There is a quadratic part. Look for nested loops or $O(n)$ operations inside loops (Section 6.2). |

*Table 5. Situations where efficiency problems appear, and remedies*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| The running time of the same code is the same on any computer. | **F.** It depends on the computer's performance, the Python version, and other programs running at the same time, so efficiency is compared by the growth rate of the number of operations (Sections 1.1 and 1.3). |
| $3n^2 + 5n + 7 = O(n^2)$. | **T.** Since $3n^2 + 5n + 7 \le 15n^2$ for $n \ge 1$, the definition holds with $c = 15$ and $n_0 = 1$ (Section 2.2). |
| $2n + 2 = \Theta(n^2)$. | **F.** $2n + 2 = O(n^2)$ is true, but as $n$ grows it becomes smaller than any positive constant multiple of $n^2$, so the lower bound fails (Section 2.3). |
| If the inner loop runs fewer times on each outer iteration, the nested loops are not quadratic. | **F.** $(n - 1) + (n - 2) + \cdots + 0 = n(n - 1)/2$, so they are still $O(n^2)$ (Section 2.5). |
| `append()` and `pop(0)` of a list are both $O(1)$. | **F.** `append()` is amortized $O(1)$, but `pop(0)` moves all remaining elements and is $O(n)$ (Section 3.1). |
| On a sorted list of a million elements, binary search makes at most 20 comparisons. | **T.** Each comparison halves the range, and $\log_2 1{,}000{,}000 \approx 19.9$, so the range becomes empty within 20 comparisons (Section 4.2). |
| Selection sort makes $n(n - 1)/2$ comparisons regardless of the state of the input. | **T.** The comparisons that find the smallest remaining element always run to the end, so the count does not decrease even on input that is already sorted (Section 5.1). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Measuring running time | Measure the difference between two readings of `time.perf_counter()`, and run short code many times with `timeit` and look at the minimum, though the results vary with the computer and the circumstances. |
| Number of operations | Counts executions of basic operations, which take constant time, as a function of the input size $n$ to judge efficiency from the code alone. |
| Worst case | The cost on the input with the most operations among inputs of the same size, guaranteeing that no input takes longer. |
| Big-O notation | $f(n) = O(g(n))$ if $f(n) \le c \cdot g(n)$ for $n \ge n_0$, expressing an upper bound with constants and smaller terms dropped. |
| Big-Theta notation | $f(n) = \Theta(g(n))$ if $c_1 \cdot g(n) \le f(n) \le c_2 \cdot g(n)$, bounding the growth rate from above and below to state it exactly. |
| Complexity classes | Growth gets faster in the order $O(1)$, $O(\log n)$, $O(n)$, $O(n \log n)$, $O(n^2)$, $O(2^n)$, and for large inputs the difference between classes outweighs differences in computer performance. |
| Rules for finding complexity | Add sequential parts and multiply nested parts; halving gives a logarithm, and the cost of an operation inside a loop is multiplied by the number of iterations. |
| Costs of list operations | Indexing and `append()` and `pop()` at the end are $O(1)$, `pop()` and `insert()` at position $k$ are $O(n - k)$, `in` is $O(n)$, and sorting is $O(n \log n)$. |
| Costs of dictionaries and sets | As hash tables, membership tests, lookups, insertions, and deletions are $O(1)$ on average and $O(n)$ in the worst case. |
| Hidden costs | A list `in` inside a loop, `pop(0)` on a list used as a queue, and repeated `+` on strings create quadratic time, which sets, `deque`, and `str.join()` avoid. |
| Sequential and binary search | Sequential search is $O(n)$, and binary search, used only on sorted lists, halves the range each time for $O(\log n)$; the `bisect` module provides it. |
| Selection sort and merge sort | Selection sort always makes $n(n - 1)/2$ comparisons and is $\Theta(n^2)$, while merge sort and the built-in sort are $O(n \log n)$. |
| Doubling experiment | When the input doubles, a time ratio of about 2 indicates linear time and about 4 quadratic time, and the ratios stay nearly the same across computers. |
| Exponential time | As in the simple recursive Fibonacci, the time multiplies each time $n$ grows a little, and memoization or iteration turns it into linear time. |

---

<br>

## Self-Check Questions

1. **Definition of big-O:** Show that $f(n) = 4n + 10$ is $O(n)$ by choosing $c$ and $n_0$ in the definition. Also explain why $f(n)$ is not $O(1)$.

   <details>
   <summary>Answer</summary>

   For $n \ge 10$, $10 \le n$, so $4n + 10 \le 5n$. Therefore the definition holds with $c = 5$ and $n_0 = 10$ ($c = 14$ and $n_0 = 1$ also work). To be $O(1)$, $4n + 10 \le c$ would have to hold for all sufficiently large $n$ for some constant $c$, but $4n + 10 > c$ whenever $n > c/4$, so no such constant exists.

   </details>

2. **Complexity of code:** Find the time complexity of the following three functions in terms of $n$ = `len(a)`.

   ```python
   def f1(a):
       total = 0
       for x in a:
           total += x
       for x in a:
           total -= x
       return total

   def f2(a):
       count = 0
       for x in a:
           for y in a:
               if x < y:
                   count += 1
       return count

   def f3(a):
       count = 0
       i = len(a)
       while i > 0:
           count += 1
           i = i // 2
       return count
   ```

   <details>
   <summary>Answer</summary>

   `f1` has two loops of $n$ iterations in sequence, so it is $O(n + n) = O(n)$. `f2` has nested loops of $n$ iterations, so it is $O(n^2)$. In `f3`, `i` halves with each iteration, so it runs about $\log_2 n$ times and is $O(\log n)$.

   </details>

3. **Hidden costs:** The following function builds a list from `words` with duplicates removed, in order of first appearance. Find its complexity, and fix it to give the same result in $O(n)$.

   ```python
   def unique(words):
       result = []
       for w in words:
           if w not in result:
               result.append(w)
       return result
   ```

   <details>
   <summary>Answer</summary>

   `w not in result` is a membership test on a list, $O(n)$ in the worst case, and it is done $n$ times, so the whole is $O(n^2)$. Keeping the words already seen in a separate set makes each membership test $O(1)$ on average, giving $O(n)$ while keeping the order.

   ```python
   def unique(words):
       seen = set()
       result = []
       for w in words:
           if w not in seen:
               seen.add(w)
               result.append(w)
       return result
   ```

   </details>

4. **Tracing binary search:** Write `lo`, `hi`, and `mid` at each step when `binary_search` of Section 4.1 searches for 42 in the sorted list `[3, 8, 15, 21, 30, 42, 57]`, and find the number of comparisons.

   <details>
   <summary>Answer</summary>

   The first step has `lo = 0`, `hi = 6`, and `mid = 3`, and since `a[3] = 21 < 42`, `lo` becomes 4. The second step has `lo = 4`, `hi = 6`, and `mid = 5`, and since `a[5] = 42`, index 5 is returned. The number of comparisons (`steps`) is 2. With 7 elements, even the worst case ends within $\lfloor \log_2 7 \rfloor + 1 = 3$ comparisons.

   </details>

5. **Doubling experiment:** The running time of a function measured 0.02, 0.08, and 0.32 seconds at $n$ = 1000, 2000, and 4000. Estimate its complexity, and predict the time at $n$ = 16000.

   <details>
   <summary>Answer</summary>

   The time grows 4 times each time $n$ doubles, so the complexity is estimated as $O(n^2)$. 16000 is 4 times 4000, so the time is predicted to be $4^2 = 16$ times as long, about 0.32 × 16 = 5.12 seconds.

   </details>

6. **Choosing a solution:** It must be checked whether each of 1,000 student IDs is in a list of the IDs of 100,000 students. Roughly compare the numbers of comparisons of using `in` on the list 1,000 times, sorting the list and searching with `bisect`, and converting it to a set and using `in`.

   <details>
   <summary>Answer</summary>

   $n = 10^5$ and $k = 10^3$. Using `in` on the list makes $kn = 10^8$ comparisons in the worst case. Sorting and binary search take about $n \log_2 n \approx 1.7 \times 10^6$ comparisons for sorting and about $k \log_2 n \approx 1.7 \times 10^4$ for searching. A set costs $O(n)$ to build and $O(1)$ on average per lookup, so about $n + k \approx 10^5$ operations. Since the IDs are hashable, the set is best, and repeating `in` on the list is worst.

   </details>

<br>

## References

1. Python Software Foundation, "time - Time access and conversions," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/time.html
2. Python Software Foundation, "timeit - Measure execution time of small code snippets," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/timeit.html
3. Python Software Foundation, "Time complexity of operations on built-in types," *Python 3.15 Documentation*. https://docs.python.org/3.15/builtins/time-complexity.html
4. Python Software Foundation, "collections - Container datatypes," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/collections.html
5. Python Software Foundation, "Built-in Types," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/stdtypes.html
6. Python Software Foundation, "bisect - Array bisection algorithm," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/bisect.html
