# Lecture 13 — Testing and Debugging

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Build black-box test cases from a function's specification by partitioning its inputs and choosing boundary values, and add glass-box test cases by following the paths of the code
> 2. Check the behavior of a function automatically with test functions that use `assert` and with `doctest`
> 3. Write and run test classes with `unittest`, and read the results while distinguishing failures from errors
> 4. Carry out the process of reproducing a bug and narrowing down its cause with print tracing, input reduction, and `pdb`
> 5. Verify code written by other people or by tools with a specification and tests

---

## Table of Contents

- [1. The Purpose of Testing and Debugging](#1-the-purpose-of-testing-and-debugging)
  - [1.1 Bugs, Testing, and Debugging](#11-bugs-testing-and-debugging)
  - [1.2 Specifications and Expected Results](#12-specifications-and-expected-results)
  - [1.3 What Testing Shows](#13-what-testing-shows)
- [2. Choosing Test Cases](#2-choosing-test-cases)
  - [2.1 Black-Box Testing and Input Partitioning](#21-black-box-testing-and-input-partitioning)
  - [2.2 Boundary Values](#22-boundary-values)
  - [2.3 Glass-Box Testing and Paths](#23-glass-box-testing-and-paths)
  - [2.4 Testing Loops](#24-testing-loops)
- [3. Test Functions with assert](#3-test-functions-with-assert)
  - [3.1 Test Functions](#31-test-functions)
  - [3.2 Comparing Floats](#32-comparing-floats)
  - [3.3 Regression Tests](#33-regression-tests)
- [4. doctest](#4-doctest)
  - [4.1 Usage Examples in Docstrings](#41-usage-examples-in-docstrings)
  - [4.2 Failure Reports](#42-failure-reports)
  - [4.3 Examples Whose Output Can Vary](#43-examples-whose-output-can-vary)
- [5. unittest](#5-unittest)
  - [5.1 TestCase and Test Methods](#51-testcase-and-test-methods)
  - [5.2 assert Methods](#52-assert-methods)
  - [5.3 Failures and Errors](#53-failures-and-errors)
  - [5.4 setUp and Test Independence](#54-setup-and-test-independence)
  - [5.5 Discovering and Running Tests](#55-discovering-and-running-tests)
- [6. Debugging](#6-debugging)
  - [6.1 The Debugging Process](#61-the-debugging-process)
  - [6.2 Tracing with Output](#62-tracing-with-output)
  - [6.3 Halving the Input](#63-halving-the-input)
  - [6.4 The pdb Debugger](#64-the-pdb-debugger)
  - [6.5 Common Kinds of Bugs](#65-common-kinds-of-bugs)
- [7. Verifying Code Written by Others or by Tools](#7-verifying-code-written-by-others-or-by-tools)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. The Purpose of Testing and Debugging

### 1.1 Bugs, Testing, and Debugging

A program is not finished just because it runs. Python reports syntax errors ([Lecture 11, Section 1.1](../Lec11_Exception-Handling/Concepts_Lecture.md#11-syntax-errors)) before running, and exceptions ([Lecture 11, Section 1.2](../Lec11_Exception-Handling/Concepts_Lecture.md#12-exceptions)) appear as tracebacks while running, but nothing reports a program that ends without an error and gives a wrong answer. Such mistakes show up only when they are looked for on purpose.

> **Definition:** A **bug** is a mistake in code that makes a program behave differently from its specification.

> **Definition:** A **test** is running a program on chosen inputs and checking whether the actual results equal the expected results.

> **Definition:** A **test case** is a pair of an input used in a test and the expected result for that input.

> **Definition:** **Debugging** is starting from wrong behavior revealed by a test or in use, finding the bug that causes it, and fixing it.

Testing reveals that a bug exists, and debugging finds where it is and fixes it. The two alternate. When a test fails, debugging fixes the code, and after the fix, testing again checks that the fix is right and that nothing else was broken.

### 1.2 Specifications and Expected Results

To test, what counts as a correct result must be decided first. A statement of what a function takes and what it must return is its **specification**, and in Python it is usually written in the function's docstring ([Lecture 6, Section 2.5](../Lec06_Functions/Concepts_Lecture.md#25-docstrings)). This unit uses the following function, which converts a score to a letter grade, as an example. The function is in the file `grades.py`.

```python
def grade(score):
    """Return the letter grade of an integer score.

    90-100 is A, 80-89 is B, 70-79 is C, 60-69 is D,
    and 0-59 is F. Raise ValueError outside 0-100.
    """
    if score < 0 or score > 100:
        raise ValueError("score must be in 0-100")
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    return "F"
```

The specification states not only the results for normal inputs but also what happens for inputs it does not allow (`ValueError`). So test cases such as "input 95, expected result `"A"`" and "input 101, expected result `ValueError`" can be decided from the specification alone, without reading the code. If a specification is vague, expected results cannot be decided, so writing tests sometimes exposes gaps in the specification. For example, this specification does not say what should happen when the score is a float such as 89.5.

### 1.3 What Testing Shows

The values that can be inputs are usually too many to count, so not every input can be tried. Therefore testing can show that bugs **exist**, but it cannot prove that there are **no** bugs. A passed test means only that the code was right on the inputs tried. Good tests reveal many kinds of mistakes with few cases, and Section 2 covers two ways of choosing such cases.

---

<br>

## 2. Choosing Test Cases

### 2.1 Black-Box Testing and Input Partitioning

> **Definition:** **Black-box testing** is a way of choosing test cases from the specification alone, without looking at the code.

Because the cases come from the specification alone, they can be made before the code is written and by someone other than its author, and the same cases can be reused when the code is rewritten. The basic method is to divide all inputs into **groups that the specification treats in the same way** (partitioning) and to choose at least one representative value from each group. Values in the same group are likely to pass through the same code, so if one representative is right, the others are likely to be right too.

The specification of `grade()` divides the inputs into the following seven groups. That the groups leave nothing out and do not overlap is the same criterion used for writing conditions in [Lecture 4, Section 5.3](../Lec04_Conditional-Statements/Concepts_Lecture.md#53-conditions-that-are-complete-and-nonoverlapping).

| Group | Range | Representative Input | Expected Result |
|:-----|:-----|:-----|:-----|
| Below the range | Less than 0 | -20 | `ValueError` |
| F | 0-59 | 30 | `"F"` |
| D | 60-69 | 65 | `"D"` |
| C | 70-79 | 75 | `"C"` |
| B | 80-89 | 85 | `"B"` |
| A | 90-100 | 95 | `"A"` |
| Above the range | Greater than 100 | 120 | `ValueError` |

*Table 1. Input partition and representative inputs of grade()*

Partitioning also applies to the kinds of input. For a function that takes a list, a common starting point is to divide the inputs into an empty list, a list with one element, and a list with several elements, and for a function that takes a number, into positive numbers, 0, and negative numbers. As `largest()` in Section 2.4 shows, leaving out a group whose results may differ (lists of all negative numbers) misses the bugs found only in that group, even if the specification does not mention the group separately.

### 2.2 Boundary Values

Bugs are more common at the **boundaries** where groups meet than in the middle of a group. This is because mistakes such as writing `>` for `>=` or getting the stop value of `range()` wrong by one ([Lecture 5, Section 3.2](../Lec05_Loops/Concepts_Lecture.md#32-start-stop-and-step)) change the result only for values at a boundary. So along with the representative values of the groups, the values on both sides of each boundary are tested.

The boundaries of `grade()` are 0, 60, 70, 80, 90, and 100, so -1 and 0, 59 and 60, 69 and 70, 79 and 80, 89 and 90, and 100 and 101 are chosen. For example, if `if score >= 90:` is mistakenly written as `if score > 90:`, representative values such as 95 and 85 all pass, but 90 gives `"B"` instead of `"A"`, so this bug shows up only in the boundary tests.

> **Note:** Boundaries are not found only in ranges of numbers. The empty string and strings of length 1, the first and last elements of a list, and a loop that runs zero times (Section 2.4) are also boundaries.

### 2.3 Glass-Box Testing and Paths

> **Definition:** **Glass-box testing** is a way of choosing test cases by reading the code so that all of its paths are executed, and it is also called white-box testing.

A **path** of code is a route that execution takes through conditional statements and loops. If some path is not taken by any black-box case, the code on that path is left without ever being executed. The following is a function that decides leap years.

```python
def is_leap(year):
    if year % 400 == 0:
        return True
    if year % 100 == 0:
        return False
    return year % 4 == 0

for y in [2000, 1900, 2024, 2023]:
    print(y, is_leap(y))
```

```text
2000 True
1900 False
2024 True
2023 False
```

This function has `return` in three places, so there are three paths. A year divisible by 400 (2000) takes the first path, a year divisible by 100 but not by 400 (1900) takes the second, and every other year takes the third, where the result depends on whether the year is divisible by 4. So on the third path both 2024, whose result is `True`, and 2023, whose result is `False`, are tried. Thinking only of leap and non-leap years and trying just 2024 and 2023 leaves the first two paths never executed. A set of test cases that takes every path at least once is called **path-complete**.

Being path-complete does not guarantee that there are no bugs. Glass-box testing follows only the paths that **exist** in the code, so it cannot find cases the code left out. For example, a function missing the first `if` is right on 1900, 2024, and 2023, which take its remaining two paths, but it judges 2000 to be a common year. The case of years divisible by 400 comes from the specification, so glass-box cases add to black-box cases rather than replace them.

### 2.4 Testing Loops

A loop takes different paths depending on how many times it runs, so the cases where the loop runs **zero times, once, and many times** are all tried. The following function finds the largest value in a list.

```python
def largest(nums):
    """Return the largest item in a nonempty list."""
    best = 0
    for x in nums:
        if x > best:
            best = x
    return best

print(largest([3, 7, 2]))
print(largest([5]))
print(largest([-4, -2, -9]))
```

```text
7
5
0
```

The third result should be -2 but is 0. Because `best` starts at 0, it never changes when every element is less than 0. The case `[3, 7, 2]`, which loops many times, and the case `[5]`, which loops once, both pass, so this bug shows up only when the group of lists of all negative numbers is considered separately in the partitioning of Section 2.1. The fix is to start from the first element with `best = nums[0]`. The empty list, on which the loop runs zero times, is an input the specification does not allow, and the fixed function raises `IndexError` on it because of `nums[0]`. Only when the docstring states that such inputs are not allowed can one judge whether that error is a bug.

---

<br>

## 3. Test Functions with assert

### 3.1 Test Functions

Once cases are chosen, they must be run and their results compared. Calling by hand and comparing by eye each time invites mistakes and is hard to repeat whenever the code changes. So a **test function** is made that writes the cases as code and runs them at once. The `assert` statement of [Lecture 11, Section 5.5](../Lec11_Exception-Handling/Concepts_Lecture.md#55-the-assert-statement) raises `AssertionError` when its condition is false, so when comparisons with expected results are written with `assert`, the test function stops as soon as any one of them is wrong.

```python
from grades import grade

def test_grade():
    assert grade(95) == "A"
    assert grade(85) == "B"
    assert grade(75) == "C"
    assert grade(65) == "D"
    assert grade(30) == "F"
    assert grade(100) == "A"
    assert grade(90) == "A"
    assert grade(89) == "B"
    assert grade(60) == "D"
    assert grade(59) == "F"
    assert grade(0) == "F"
    for bad in [-1, 101]:
        try:
            grade(bad)
        except ValueError:
            pass
        else:
            raise AssertionError(f"no error for {bad}")
    print("test_grade passed")

test_grade()
```

```text
test_grade passed
```

- **Line 1:** Imports `grade()` of Section 1.2 from `grades.py` ([Lecture 6, Section 8](../Lec06_Functions/Concepts_Lecture.md#8-modules)).
- **Lines 4-8:** The representative inputs of the five groups of Table 1 within 0-100.
- **Lines 9-14:** Some of the boundary values of Section 2.2.
- **Lines 15-21:** Inputs outside the range pass only if `ValueError` is raised. The `else` clause of the `try` statement ([Lecture 11, Section 3.1](../Lec11_Exception-Handling/Concepts_Lecture.md#31-the-else-clause)) runs when no exception occurred, so if no error is raised, `AssertionError` is raised directly.
- **Line 22:** This line is reached only when every check passes.

### 3.2 Comparing Floats

When the result is a float, a test that compares with `==` can fail even for correct code because of rounding error ([Lecture 3, Section 1.4](../Lec03_Data-Types/Concepts_Lecture.md#14-properties-of-integers-and-floats)). `math.isclose(a, b)` returns `True` if the difference between the two values is within a tolerance. The default relative tolerance `rel_tol` is `1e-09`, which checks whether the two values agree to about 9 significant digits [1].

```pycon
>>> 0.1 + 0.2 == 0.3
False
>>> import math
>>> math.isclose(0.1 + 0.2, 0.3)
True
>>> math.isclose(1e-12, 0.0)
False
>>> math.isclose(1e-12, 0.0, abs_tol=1e-9)
True
```

The relative tolerance is proportional to the larger absolute value of the two, so when comparing with 0, no nonzero value is judged close. So when the expected result is 0, an absolute tolerance `abs_tol` is given as well, as on the last line [1].

### 3.3 Regression Tests

It is common for a fixed bug to come back later, because the same mistake is repeated while changing other code or because a fixed line is reverted by someone else's change. So when a bug is found, a case that reveals it is added to the tests **before** fixing it. This case must fail before the fix and pass after it, and it stays afterward to watch for the same bug returning.

> **Definition:** A **regression test** is a test that reruns previously passing tests after the code changes, to check that the change has not broken behavior that used to work.

```python
def largest(nums):
    """Return the largest item in a nonempty list."""
    best = 0
    for x in nums:
        if x > best:
            best = x
    return best

def test_largest():
    assert largest([3, 7, 2]) == 7
    assert largest([5]) == 5
    assert largest([-4, -2, -9]) == -2
    print("test_largest passed")

test_largest()
```

```text
Traceback (most recent call last):
  File "test_largest_assert.py", line 15, in <module>
    test_largest()
    ~~~~~~~~~~~~^^
  File "test_largest_assert.py", line 12, in test_largest
    assert largest([-4, -2, -9]) == -2
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
```

Line 12, which reveals the bug found in Section 2.4, fails, so the test function cannot reach its end before `largest()` is fixed. After line 3 is changed to `best = nums[0]`, all three checks pass and `test_largest passed` is printed.

---

<br>

## 4. doctest

### 4.1 Usage Examples in Docstrings

**doctest** is a standard module that searches for text that looks like a record of an interactive session, runs it, and checks that it works as recorded [2]. When a call is written after `>>>` in a docstring and its result on the next line, that usage example becomes a test case.

```python
def average(nums):
    """Return the average of a nonempty list of numbers.

    >>> average([2, 4, 9])
    5.0
    >>> average([10])
    10.0
    >>> average([])
    Traceback (most recent call last):
        ...
    ZeroDivisionError: division by zero
    """
    return sum(nums) / len(nums)

if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

- **Lines 4-7:** Two usage examples. The results are written exactly as they appear when run in the shell.
- **Lines 8-11:** An example whose expected result is an exception. The first line is `Traceback (most recent call last):`, the call record in the middle is shortened to `...`, and the last line gives the exception type and message. doctest ignores the record in the middle and compares the first line and the exception line [2].
- **Lines 15-17:** Only when the file is run directly ([Lecture 6, Section 8.4](../Lec06_Functions/Concepts_Lecture.md#84-running-directly-versus-being-imported)) does `doctest.testmod()` run all the usage examples in the docstrings of the module.

Running this file prints nothing. doctest prints nothing when all examples pass [2]. To see what was tried, run it with `-v`, as in `python average.py -v`.

```text
Trying:
    average([2, 4, 9])
Expecting:
    5.0
ok
Trying:
    average([10])
Expecting:
    10.0
ok
Trying:
    average([])
Expecting:
    Traceback (most recent call last):
        ...
    ZeroDivisionError: division by zero
ok
1 item had no tests:
    __main__
1 item passed all tests:
   3 tests in __main__.average
3 tests in 2 items.
3 passed.
Test passed.
```

The module itself (`__main__`) has no usage examples in its docstring, so it is reported as having nothing to try, and the three examples of `average` all passed. A file without the `if __name__ == "__main__":` part can also be tested from a command window with `python -m doctest -v average.py` [2].

### 4.2 Failure Reports

If a mistake that turns the average into an integer is introduced by changing line 13 to `return int(sum(nums) / len(nums))`, the following is reported.

```text
**********************************************************************
File "average_bug.py", line 4, in __main__.average
Failed example:
    average([2, 4, 9])
Expected:
    5.0
Got:
    5
**********************************************************************
File "average_bug.py", line 6, in __main__.average
Failed example:
    average([10])
Expected:
    10.0
Got:
    10
**********************************************************************
1 item had failures:
   2 of   3 in __main__.average
***Test Failed*** 2 failures.
```

For each failed example, the file and line number, the expression run (Failed example), the expected result (Expected), and the actual result (Got) are shown. `5.0` and `5` are equal as values (`5.0 == 5` is `True`), but the printed text differs, so it is a failure. doctest compares **printed text**, not values. The example with the empty list still raises the same `ZeroDivisionError` and passes, so two of the three examples failed.

### 4.3 Examples Whose Output Can Vary

Because text is compared, examples whose output can differ from run to run or from computer to computer fail even for correct code. The Python documentation gives the following cases and remedies [2].

| Case | Problem | Remedy |
|:-----|:-----|:-----|
| Printing a set | The order in which elements are printed is not fixed | Print a list sorted with `sorted()`, or use the result `True` of `== {...}` as the expected result |
| Printing a float | The output can vary slightly with the platform's C library | Print fewer digits with `round()` or a format specification ([Lecture 3, Section 4.3](../Lec03_Data-Types/Concepts_Lecture.md#43-string-formatting-and-f-strings)) |
| Object addresses | The address in `<... object at 0x...>` differs from run to run | Do not use output containing an address as an expected result |
| Blank lines | A blank line is taken as the end of the expected result | Write `<BLANKLINE>` in place of the blank line |

*Table 2. Cases in doctest where output can vary, and their remedies*

The advantage of doctest is that usage examples serve as both documentation and tests. When an example in a docstring disagrees with the code, the test fails, so outdated examples do not stay in the documentation. On the other hand, many cases make the docstring long, so tests with many cases or with preparation steps are written with unittest in Section 5.

---

<br>

## 5. unittest

### 5.1 TestCase and Test Methods

**unittest** is a standard module that groups tests into classes, runs them, and reports the results together [3]. A class that inherits from `unittest.TestCase` ([Lecture 9, Section 1](../Lec09_Inheritance-and-Polymorphism/Concepts_Lecture.md#1-the-concept-of-inheritance)) is made, and each method whose name starts with `test` holds one test. The test runner uses this naming rule to know which methods are tests [3].

```python
import unittest
from grades import grade

class TestGrade(unittest.TestCase):
    def test_each_letter(self):
        self.assertEqual(grade(95), "A")
        self.assertEqual(grade(85), "B")
        self.assertEqual(grade(75), "C")
        self.assertEqual(grade(65), "D")
        self.assertEqual(grade(30), "F")

    def test_boundaries(self):
        self.assertEqual(grade(90), "A")
        self.assertEqual(grade(89), "B")
        self.assertEqual(grade(60), "D")
        self.assertEqual(grade(59), "F")

    def test_out_of_range(self):
        with self.assertRaises(ValueError):
            grade(101)
        with self.assertRaises(ValueError):
            grade(-1)

if __name__ == "__main__":
    unittest.main()
```

- **Line 4:** The test class, which inherits from `TestCase`. Test methods are methods, so their first parameter is `self` ([Lecture 8, Section 4.3](../Lec08_Classes-and-Objects/Concepts_Lecture.md#43-the-meaning-of-self)).
- **Lines 5-16:** The representative values and boundary values are split into two methods. `self.assertEqual(a, b)` fails the test unless `a == b`.
- **Lines 18-22:** The test passes only if the statement under `with self.assertRaises(ValueError):` raises `ValueError`. It shortens the `try`-`except`-`else` of Section 3.1 to two lines.
- **Lines 24-25:** When the file is run directly, `unittest.main()` finds and runs all the tests in this file.

The results of running this file, and of running it with `-v`, are as follows.

```text
...
----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
```

```text
test_boundaries (__main__.TestGrade.test_boundaries) ... ok
test_each_letter (__main__.TestGrade.test_each_letter) ... ok
test_out_of_range (__main__.TestGrade.test_out_of_range) ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
```

Each dot in the first output is one passed test. With `-v`, each test is shown on its own line with its name and result [3]. As the second output shows, the methods run in alphabetical order of their names, not in the order they were defined, so tests are written not to depend on the order of execution (Section 5.4).

> **[Software Engineering]** Testing a small unit such as one function or class on its own is called a unit test, testing whether units work together when combined is called an integration test, and testing the whole finished program against its requirements is called a system test. The tests in this section are unit tests. Where testing fits in the development process, as in test-driven development, which writes tests before code, is covered in software engineering.

### 5.2 assert Methods

`TestCase` provides many checking methods besides `assertEqual()`. Using these methods instead of the `assert` statement lets the test runner collect the results of all tests and report them [3]. On failure they show the two compared values, which also makes the cause easier to find.

| Method | Passes When |
|:-----|:-----|
| `assertEqual(a, b)` | `a == b` |
| `assertNotEqual(a, b)` | `a != b` |
| `assertTrue(x)` | `bool(x)` is `True` |
| `assertFalse(x)` | `bool(x)` is `False` |
| `assertIs(a, b)` | `a is b` |
| `assertIsNone(x)` | `x is None` |
| `assertIn(a, b)` | `a in b` |
| `assertAlmostEqual(a, b)` | `round(a - b, 7) == 0` |
| `assertRaises(E)` | Exception `E` is raised inside the `with` block |

*Table 3. Frequently used assert methods*

`assertAlmostEqual()` rounds the difference between the two values to 7 decimal places and compares it with 0. Unlike `math.isclose()` of Section 3.2, it counts decimal places rather than significant digits, so for very large or very small values the criterion is changed with the `places` or `delta` argument [3].

### 5.3 Failures and Errors

unittest divides tests that do not pass into two kinds. If the check of an assert method is false, it is a **failure**, and if any other exception occurs during the test, it is an **error** [3]. Testing `largest()` of Section 2.4 before it is fixed shows both.

```python
import unittest

def largest(nums):
    """Return the largest item in a nonempty list."""
    best = 0
    for x in nums:
        if x > best:
            best = x
    return best

class TestLargest(unittest.TestCase):
    def test_positive(self):
        self.assertEqual(largest([3, 7, 2]), 7)

    def test_negative(self):
        self.assertEqual(largest([-4, -2, -9]), -2)

    def test_strings(self):
        self.assertEqual(largest(["pear", "fig"]), "pear")

if __name__ == "__main__":
    unittest.main()
```

```text
F.E
======================================================================
ERROR: test_strings (__main__.TestLargest.test_strings)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_largest.py", line 19, in test_strings
    self.assertEqual(largest(["pear", "fig"]), "pear")
                     ~~~~~~~^^^^^^^^^^^^^^^^^
  File "test_largest.py", line 7, in largest
    if x > best:
       ^^^^^^^^
TypeError: '>' not supported between instances of 'str' and 'int'

======================================================================
FAIL: test_negative (__main__.TestLargest.test_negative)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_largest.py", line 16, in test_negative
    self.assertEqual(largest([-4, -2, -9]), -2)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 0 != -2

----------------------------------------------------------------------
Ran 3 tests in 0.001s

FAILED (failures=1, errors=1)
```

`F.E` on the first line is the result of the three tests, run in alphabetical order of their names. `test_negative` is a failure (F) in which `assertEqual()` caught `0 != -2`, `test_positive` passed (.), and `test_strings` is an error (E) in which `TypeError` occurred while comparing a string with the integer 0 inside `largest()`. A failure means the code gave an answer different from the expected one, and an error means the code or the test stopped with an exception before giving an answer. The traceback of an error is read from the bottom up, as in [Lecture 11, Section 1.3](../Lec11_Exception-Handling/Concepts_Lecture.md#13-reading-a-traceback). `if x > best:` at the bottom is the line at fault, and both problems come from the same bug of starting `best` at 0.

### 5.4 setUp and Test Independence

When several tests need the same preparation, it is written in the `setUp()` method. `setUp()` is called **right before each** test method runs, and its counterpart `tearDown()` is called after each test method finishes [3].

```python
import unittest

class TestScores(unittest.TestCase):
    def setUp(self):
        self.scores = [70, 95, 80]

    def test_sort(self):
        self.scores.sort()
        self.assertEqual(self.scores, [70, 80, 95])

    def test_append(self):
        self.scores.append(60)
        self.assertEqual(len(self.scores), 4)

    def test_mean(self):
        mean = sum(self.scores) / len(self.scores)
        self.assertAlmostEqual(mean, 81.6666667)

if __name__ == "__main__":
    unittest.main()
```

```text
test_append (__main__.TestScores.test_append) ... ok
test_mean (__main__.TestScores.test_mean) ... ok
test_sort (__main__.TestScores.test_sort) ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
```

`test_append` runs first and appends 60 to `self.scores`, but `test_mean` and `test_sort`, which run later, compute with the original three scores. This is because `setUp()` makes a new list for each test. If the list were made only once as a class variable ([Lecture 8, Section 3.4](../Lec08_Classes-and-Objects/Concepts_Lecture.md#34-class-variables-and-instance-variables)), changes made by an earlier test would remain for later tests, and the results would depend on the order of execution. Only when tests are independent of each other can the cause of a failed test be found within that test. The mean in `test_mean`, 245/3 = 81.666..., cannot be written as a finite decimal, so `assertAlmostEqual()` compares it only to 7 decimal places.

### 5.5 Discovering and Running Tests

When there are several test files, instead of running them one by one, `python -m unittest` is run in their folder. It then finds the files whose names match `test*.py` and runs all the tests in them [3]. The result of running `python -m unittest -v` in a folder containing `grades.py`, `test_grades.py` (Section 5.1), and `test_setup.py` (Section 5.4) is as follows.

```text
test_boundaries (test_grades.TestGrade.test_boundaries) ... ok
test_each_letter (test_grades.TestGrade.test_each_letter) ... ok
test_out_of_range (test_grades.TestGrade.test_out_of_range) ... ok
test_append (test_setup.TestScores.test_append) ... ok
test_mean (test_setup.TestScores.test_mean) ... ok
test_sort (test_setup.TestScores.test_sort) ... ok

----------------------------------------------------------------------
Ran 6 tests in 0.000s

OK
```

The parentheses after each test name show the module that contains the test, as in `test_grades.`. Rerunning all tests with this one command whenever the code changes carries out the regression testing of Section 3.3 as a matter of course.

---

<br>

## 6. Debugging

### 6.1 The Debugging Process

When a test fails or a program behaves strangely, the following order is followed rather than changing the code here and there by guesswork.

1. **Reproduce:** Find an input that always causes the wrong behavior. A bug that cannot be reproduced cannot even be confirmed as fixed. Record the input found as a test case right away (Section 3.3).
2. **Narrow down:** Narrow down where the mistake arises. If the program ended with an exception, start from the bottom line of the traceback ([Lecture 11, Section 1.3](../Lec11_Exception-Handling/Concepts_Lecture.md#13-reading-a-traceback)) and the call lines above it. If it gave a wrong answer, check intermediate values (Sections 6.2 and 6.4) to find where a value first goes wrong. If the input is large, reduce it (Section 6.3).
3. **Hypothesize and check:** Form a hypothesis about the cause, such as "this variable is already wrong here", and check with output or a debugger what should be seen if the hypothesis is right. Do not change code based on an unchecked hypothesis.
4. **Fix and retest:** After fixing the cause, rerun the failing test and all existing tests.

Steps 2 and 3 have the same structure as observation, hypothesis, and experiment in science. The key is to decide in advance what to look at so that each output seen narrows the range of possible causes.

### 6.2 Tracing with Output

The simplest tool is to put `print()` in a suspicious place and print the values of variables. The following function should remove the negative numbers from a list, but `-3` remains.

```python
def remove_negatives(nums):
    for x in nums:
        if x < 0:
            nums.remove(x)
    return nums

print(remove_negatives([1, -2, -3, 4]))
```

```text
[1, -3, 4]
```

Print `x` and `nums` inside the loop. When `=` is placed after the expression in a replacement field of an f-string ([Lecture 3, Section 4.3](../Lec03_Data-Types/Concepts_Lecture.md#43-string-formatting-and-f-strings)), the text of the expression, `=`, and the value are printed together, so there is no confusion about which variable a value belongs to [4].

```python
def remove_negatives(nums):
    for x in nums:
        print(f"{x=} {nums=}")
        if x < 0:
            nums.remove(x)
    return nums

print(remove_negatives([1, -2, -3, 4]))
```

```text
x=1 nums=[1, -2, -3, 4]
x=-2 nums=[1, -2, -3, 4]
x=4 nums=[1, -3, 4]
[1, -3, 4]
```

After 1 and -2, `x` becomes 4, not -3. The moment -2 is removed, the elements after it move one place forward and -3 comes to index 1, but the `for` statement takes the element at index 2 next, so -3 is skipped. The cause is changing the list being iterated over inside its own loop, so the fix is to return a new list without changing the original, as in `return [x for x in nums if x >= 0]` ([Lecture 7, Section 5.2](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#52-list-comprehensions-with-a-condition)). Once the cause is found, the tracing `print()` is removed.

### 6.3 Halving the Input

When a large input fails, it is hard to tell which part is the problem. In that case, the input is split in half and the half on which the failure remains is kept, over and over. As in the binary search of [Lecture 12, Section 5.1](../Lec12_Recursion/Concepts_Lecture.md#51-binary-search), each step halves the range, so even an input of 1,000 elements reaches a small failing case in about 10 steps. The following applies this method to `remove_negatives()` of Section 6.2 before the fix.

```python
def remove_negatives(nums):
    for x in nums:
        if x < 0:
            nums.remove(x)
    return nums

def fails(data):
    result = remove_negatives(data.copy())
    return any(x < 0 for x in result)

def shrink(data):
    """Halve data while the failure remains."""
    while len(data) > 1:
        half = len(data) // 2
        if fails(data[:half]):
            data = data[:half]
        elif fails(data[half:]):
            data = data[half:]
        else:
            break
        print(data)
    return data

data = [4, 7, 3, 8, -2, -5, 6, 1]
print(fails(data))
print(shrink(data))
```

```text
True
[-2, -5, 6, 1]
[-2, -5]
[-2, -5]
```

- **Lines 7-9:** `fails()` returns `True` if a negative number remains in the result. A copy is passed so that the original list is not changed ([Lecture 7, Section 9.3](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#93-shallow-copy)). `any()` is `True` if at least one item is true.
- **Lines 13-21:** If the failure remains in the first or second half, the input is reduced to that half and printed, and if neither half fails, the loop stops.

The 8 elements were reduced to 2, and the remaining `[-2, -5]` is not reduced further because neither half fails. This reveals that the function fails not with a single negative number but **when two negative numbers are adjacent**, which makes the cause in Section 6.2 (the element right after a removed element is skipped) easy to guess. The same idea applies to code: check the intermediate result in the middle of a multistep computation and narrow the range to the half where things went wrong.

### 6.4 The pdb Debugger

Instead of repeatedly adding and removing `print()`, a **debugger** is a tool that stops execution at a chosen line and lets one examine the variables at that moment. Python's standard debugger is the `pdb` module, which can set breakpoints, execute line by line, inspect stack frames, and evaluate arbitrary expressions on the spot [5]. The following function should compute the mean of the even numbers, but for `[1, 2, 3, 4]` it gives 1.5 instead of 3.0.

```python
def mean_of_evens(nums):
    total = 0
    count = 0
    for x in nums:
        if x % 2 == 0:
            total += x
        count += 1
    return total / count

print(mean_of_evens([1, 2, 3, 4]))
```

```text
1.5
```

Running it from a command window with `python -m pdb evens.py` stops at the first line, and the `(Pdb)` prompt waits for commands. The following is a record of setting a breakpoint at line 8, running to it, and printing two variables, and the text after `(Pdb)` is the command entered.

```text
> evens.py(1)<module>()
-> def mean_of_evens(nums):
(Pdb) b 8
Breakpoint 1 at evens.py:8
(Pdb) c
> evens.py(8)mean_of_evens()
-> return total / count
(Pdb) p total, count
(6, 4)
(Pdb) q
```

`total` is 2 + 4 = 6, which is right, but `count` is 4, not 2, the number of even numbers. This is because `count += 1` on line 7 is in the block of the loop, not of the `if` statement, so it increased by 1 for every element ([Lecture 4, Section 4](../Lec04_Conditional-Statements/Concepts_Lecture.md#4-blocks-and-indentation)). Indenting this line four more spaces to put it in the same block as `total += x` gives 3.0.

If `breakpoint()` is placed in the source code and the program is run as usual, the same debugger starts when that line is reached [5]. The frequently used commands are as follows, with the unabbreviated names in parentheses [5].

| Command | What It Does |
|:-----|:-----|
| `b lineno` (break) | Sets a breakpoint at that line |
| `c` (continue) | Runs until the next breakpoint is reached |
| `n` (next) | Runs to the next line in the current function, without stopping inside functions it calls |
| `s` (step) | Runs the current line, but stops at the first line inside a function it calls |
| `r` (return) | Runs until the current function returns |
| `p expression` | Evaluates the expression and prints its value |
| `l` (list) | Shows 11 lines of source code around the current line |
| `w` (where) | Shows the call stack, with the most recent frame at the bottom |
| `q` (quit) | Quits the debugger and aborts the program |

*Table 4. Frequently used pdb commands*

> **Note:** If a program run with `python -m pdb` ends with an exception, pdb enters post-mortem debugging, so the variables at the moment the exception occurred can be examined with `p` [5].

### 6.5 Common Kinds of Bugs

The mistakes seen in earlier units that come up often are collected by symptom below. Rereading the related unit after seeing a symptom narrows down the cause quickly.

| Symptom | Common Cause | Related Unit |
|:-----|:-----|:-----|
| A loop runs one time too few or too many | The stop value of `range()` is not included, or `<` and `<=` are confused | [Lecture 5, Section 3](../Lec05_Loops/Concepts_Lecture.md#3-the-range-function) |
| A statement that should belong to a condition or loop runs every time or never | Wrong indentation level | Section 6.4; [Lecture 4, Section 4](../Lec04_Conditional-Statements/Concepts_Lecture.md#4-blocks-and-indentation) |
| A list outside the function changes too | Another name referring to the same list (an alias) | [Lecture 7, Sections 9.2 and 9.5](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.md#92-aliasing) |
| Values pile up in a default list with every call | A mutable object used as a default value | [Lecture 6, Section 6.3](../Lec06_Functions/Concepts_Lecture.md#63-the-problem-of-using-a-mutable-object-as-a-default-value) |
| The computation looks right, but `==` is `False` | Rounding error of floats | Section 3.2; [Lecture 3, Section 1.4](../Lec03_Data-Types/Concepts_Lecture.md#14-properties-of-integers-and-floats) |
| Some elements of an iterated list are not processed | The list being iterated over is changed | Section 6.2 |
| Nothing happens where an error should have occurred | An `except` that catches and ignores every exception | [Lecture 11, Section 4.3](../Lec11_Exception-Handling/Concepts_Lecture.md#43-the-danger-of-catching-every-exception) |
| The result of a function is `None` | A missing `return` | [Lecture 6, Section 4.1](../Lec06_Functions/Concepts_Lecture.md#41-the-return-statement) |

*Table 5. Common bugs looked up by symptom*

---

<br>

## 7. Verifying Code Written by Others or by Tools

Programs are not built only from code one writes oneself. Code taken from books or the web, code written by colleagues, and code produced by generative AI tools are also used. Such code may look plausible yet be wrong in some cases of the specification, and the person using it cannot know which cases it was written with in mind. So code taken from elsewhere is verified in the same way as one's own code: by fixing a specification and choosing cases to test.

For example, suppose the following code was obtained as a function that computes the median of a list.

```python
def median(nums):
    nums = sorted(nums)
    return nums[len(nums) // 2]

print(median([5, 1, 3]))
print(median([4, 1, 3, 2]))
print(median([]))
```

```text
3
3
Traceback (most recent call last):
  File "median.py", line 7, in <module>
    print(median([]))
          ~~~~~~^^^^
  File "median.py", line 3, in median
    return nums[len(nums) // 2]
           ~~~~^^^^^^^^^^^^^^^^
IndexError: list index out of range
```

For `[5, 1, 3]`, with three elements, it gives the right answer 3, so it looks plausible after one or two tries. But when the inputs are partitioned by length (Section 2.1) and the even-length `[4, 1, 3, 2]` is given, it returns 3 instead of 2.5, the mean of the middle two values 2 and 3, and the boundary case of the empty list (Section 2.2) raises an `IndexError` that the specification does not mention. Writing the definition of the median (the mean of the middle two values when the number of elements is even) and the handling of the empty list as the specification, and fixing the code accordingly, gives the following.

```python
def median(nums):
    """Return the median of a nonempty list of numbers."""
    if not nums:
        raise ValueError("median of an empty list")
    s = sorted(nums)
    mid = len(s) // 2
    if len(s) % 2 == 1:
        return s[mid]
    return (s[mid - 1] + s[mid]) / 2

print(median([5, 1, 3]))
print(median([4, 1, 3, 2]))
print(median([7]))
```

```text
3
2.5
7
```

When verifying code taken from elsewhere, check the following.

- **Specification:** Write down in one sentence what the code does, and see whether it matches what is needed. Without a specification, the expected results of tests cannot be decided (Section 1.2).
- **Cases:** Try representative values, boundary values, empty inputs, and disallowed inputs (Section 2). If tests came with the code, first check that their expected results match the specification. If the code and the tests came from the same misunderstanding, they pass each other.
- **Reading:** Read until the reason for each line can be explained. A line that cannot be explained cannot be fixed when it is wrong.
- **Currency:** Code from old sources may depend on behavior that has changed in today's Python. For example, code that opens a text file without `encoding` uses different encodings depending on the Python version and the operating system ([Lecture 10, Section 1.4](../Lec10_File-Input-and-Output/Concepts_Lecture.md#14-when-encodings-do-not-match)).

---

<br>

## Concept Applications

Methods of testing and debugging are chosen according to the situation.

| Situation | Method to Choose and Reason |
|:-----|:-----|
| Test cases for a function are wanted before the code is written | Choose black-box cases from the specification alone by partitioning the inputs and adding boundary values (Sections 2.1 and 2.2). |
| All tests pass, but one branch of an `if` has never been executed | Add a glass-box case that takes that branch (Section 2.3). |
| A function containing a loop is tested | Include cases where the loop runs zero times, once, and many times (Section 2.4). |
| Usage examples of a function should be shown in its documentation and tested at the same time | Write doctest examples in the docstring (Section 4.1). |
| A float result must be compared with an expected result | Use `math.isclose()` or `assertAlmostEqual()` (Sections 3.2 and 5.2). |
| Several tests need the same preparation | Gather the preparation in unittest's `setUp()` (Section 5.4). |
| A fixed bug should not appear again | Add a case revealing the bug to the tests before fixing it, and keep it (Section 3.3). |
| A wrong answer comes out, but where it goes wrong is unknown | Check intermediate values with `print(f"{x=}")` or pdb (Sections 6.2 and 6.4). |
| It fails only on a large input | Halve the input repeatedly to find a small failing case (Section 6.3). |

*Table 6. Testing and debugging methods by situation*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| A function that passes all its tests has no bugs. | **F.** Tests show only that the function was right on the inputs tried and cannot prove that there are no bugs (Section 1.3). |
| Black-box test cases can be made even before the code is written. | **T.** They are chosen from the specification alone, without looking at the code (Section 2.1). |
| A path-complete set of test cases also finds bugs in cases the code left out. | **F.** Glass-box testing follows only the paths that exist in the code, so it cannot find cases missing from the code (Section 2.3). |
| doctest passes an example if the expected and actual results are equal as values. | **F.** It compares printed text, so `5` and `5.0` are different results (Section 4.2). |
| In unittest, a `TypeError` during a test is reported as a failure. | **F.** An exception other than a failed check of an assert method is reported as an error (Section 5.3). |
| `setUp()` is called once per test class. | **F.** It is called right before each test method runs (Section 5.4). |
| When debugging, code is changed after a hypothesis about the cause has been checked. | **T.** Changing code based on an unchecked hypothesis may leave the cause in place or introduce a new bug (Section 6.1). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Bugs, testing, and debugging | A bug is a mistake that makes a program behave differently from its specification, testing compares actual results with expected results on chosen inputs, and debugging finds and fixes the cause of a revealed mistake. |
| Specification | A statement of what a function takes and returns, and the basis for deciding the expected results of tests. |
| Limit of testing | Testing can show that bugs exist but cannot prove that there are none. |
| Black-box testing | From the specification alone, divides the inputs into groups treated the same way, chooses representative values, and adds the values on both sides of each boundary. |
| Glass-box testing | Adds cases that take every path of the code and run loops zero times, once, and many times, but cannot find cases the code left out. |
| Test function | Writes cases with `assert` and runs them at once, comparing floats with `math.isclose()`. |
| Regression test | A case revealing a found bug is added to the tests before the fix and kept to watch for the same bug returning. |
| doctest | Runs the `>>>` examples in docstrings and compares the printed text with the expected results, printing nothing when all examples pass. |
| unittest | Runs the methods whose names start with `test` in a class inheriting from `TestCase`, and reports the results of the assert methods together. |
| Failures and errors | A false check of an assert method is a failure, and any other exception is an error. |
| setUp | Called right before each test method, keeping the tests independent of each other. |
| Debugging process | Reproduce, narrow down, check a hypothesis, then fix and rerun all tests. |
| Print tracing and input reduction | Examine intermediate values with `print(f"{x=}")`, and halve a large input repeatedly to find a small failing case. |
| pdb | Stops execution with `python -m pdb` or `breakpoint()` and examines the state with commands such as `b`, `c`, `n`, `s`, and `p`. |
| Verifying code from elsewhere | Code written by others or by tools is also tested with cases against a specification, and tests that came with it are checked first for their expected results. |

---

<br>

## Self-Check Questions

1. **Black-box cases:** The specification of the function `ticket_price(age)` is "return 0 for ages 0-5, 5000 for 6-18, 10000 for 19-64, and 3000 for 65 or older, and raise `ValueError` for negative ages." Write the groups of inputs, their representative values, and the boundary values.

   <details>
   <summary>Answer</summary>

   The groups are the five ranges: negative, 0-5, 6-18, 19-64, and 65 or older, and representative values are, for example, -3, 3, 12, 30, and 70. The boundary values are -1 and 0, 5 and 6, 18 and 19, and 64 and 65. The group of 65 or older has no upper end, so it has no upper boundary. The expected result of each case follows directly from the specification (-1 gives `ValueError`, 0 gives 0, 5 gives 0, 6 gives 5000, 18 gives 5000, 19 gives 10000, 64 gives 10000, and 65 gives 3000).

   </details>

2. **Glass-box cases:** Choose as few cases as possible that cover all the cases of the loop and the `if` in the following function, and write the expected result of each.

   ```python
   def count_vowels(s):
       n = 0
       for ch in s:
           if ch in "aeiou":
               n += 1
       return n
   ```

   <details>
   <summary>Answer</summary>

   The cases must make the loop run zero times, once, and many times and must take both the true and false branches of the `if`, and three cases suffice: `""`, on which the loop runs zero times (expected result 0); `"a"`, on which it runs once with the `if` true (1); and `"banana"`, on which it runs many times and takes both branches (3). The `b` and `n` of `"banana"` take the false branch, so a separate case `"b"` (0), on which the loop runs once with the `if` false, is not needed.

   </details>

3. **doctest report:** Write what doctest reports when the following file is run, and fix the function to match the expected results.

   ```python
   def half(n):
       """Return half of n.

       >>> half(8)
       4.0
       >>> half(5)
       2.5
       """
       return n // 2

   if __name__ == "__main__":
       import doctest
       doctest.testmod()
   ```

   <details>
   <summary>Answer</summary>

   Both examples fail. `half(8)` gives `4` instead of the expected `4.0`, and `half(5)` gives `2` instead of `2.5`, so `Failed example`, `Expected`, and `Got` are printed for each example, followed at the end by `***Test Failed*** 2 failures.`. `//` is integer division that keeps only the quotient ([Lecture 2, Section 8.2](../Lec02_Getting-Started-with-Python/Concepts_Lecture.md#82-arithmetic-operators)), so changing it to `return n / 2` makes both examples pass, and nothing is printed.

   </details>

4. **Failures and errors:** Write what is printed on the first line when the following tests are run, and state whether each test passes, fails, or has an error, with reasons.

   ```python
   import unittest

   def first_word(s):
       return s.split()[0]

   class TestFirstWord(unittest.TestCase):
       def test_basic(self):
           self.assertEqual(first_word("hi there"), "hi")

       def test_spaces(self):
           self.assertEqual(first_word("  hi"), "hi")

       def test_punct(self):
           self.assertEqual(first_word("hi, there"), "hi")

       def test_empty(self):
           self.assertEqual(first_word(""), "")

   if __name__ == "__main__":
       unittest.main()
   ```

   <details>
   <summary>Answer</summary>

   The tests run in alphabetical order of their names (`test_basic`, `test_empty`, `test_punct`, `test_spaces`), so the first line is `.EF.`. `test_basic` passes. `test_empty` is an error, because `"".split()` is an empty list and `[0]` raises `IndexError`. `test_punct` is a failure, a false check of `assertEqual()`, because `split()` divides only at whitespace and returns `'hi,'`. `test_spaces` passes, because `split()` ignores the leading whitespace.

   </details>

5. **Test independence:** Write the result of running the following test class, and fix it so that both tests pass regardless of order.

   ```python
   import unittest

   class TestBox(unittest.TestCase):
       items = []

       def test_add(self):
           self.items.append(1)
           self.assertEqual(len(self.items), 1)

       def test_empty(self):
           self.assertEqual(self.items, [])
   ```

   <details>
   <summary>Answer</summary>

   `test_add` runs first, appends 1 to the class variable `items`, and passes. Then `test_empty` sees the same list `[1]` and fails with `[1] != []` (result `.F`). This is because all tests share a class variable. If `self.items = []` is created in `setUp()` instead of `items = []`, each test receives a new list, and both tests pass.

   </details>

6. **Debugging:** The following function should return the list of the maximum values up to each position. The expected result is `[3, 3, 4, 4, 5]`, but `[4, 5]` is printed. Write what to print and where to find the cause, and fix the function.

   ```python
   def running_max(nums):
       result = []
       best = nums[0]
       for x in nums:
           if x > best:
               best = x
               result.append(best)
       return result

   print(running_max([3, 1, 4, 1, 5]))
   ```

   <details>
   <summary>Answer</summary>

   Putting `print(f"{x=} {best=} {result=}")` before the `if` inside the loop shows that `result` does not grow when `x` is 3, 1, or 1. This is because `result.append(best)` is inside the block of the `if`, so it appends only when the maximum changes ([Lecture 4, Section 4](../Lec04_Conditional-Statements/Concepts_Lecture.md#4-blocks-and-indentation)). Reducing the indentation of this line by four spaces to put it in the block of the `for` appends the maximum so far for every element, giving `[3, 3, 4, 4, 5]`.

   </details>

7. **Verifying code from elsewhere:** The following code was obtained as a function that decides whether a number is prime. With the specification "`True` for an integer of 2 or more that is divisible only by 1 and itself", find cases at the boundary that reveal a bug, and fix it.

   ```python
   def is_prime(n):
       for d in range(2, n):
           if n % d == 0:
               return False
       return True
   ```

   <details>
   <summary>Answer</summary>

   Test around the boundary 2 and below it. `is_prime(2)` and `is_prime(3)` are correctly `True`, but `is_prime(1)` and `is_prime(0)` also give `True`. This is because `range(2, n)` is empty, so the loop never runs and the final `return True` is reached (the zero-iteration loop of Section 2.4). Adding `if n < 2: return False` as the first line of the function makes every integer below 2 `False`.

   </details>

<br>

## References

1. Python Software Foundation, "math - Mathematical functions," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/math.html
2. Python Software Foundation, "doctest - Test interactive Python examples," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/doctest.html
3. Python Software Foundation, "unittest - Unit testing framework," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/unittest.html
4. Python Software Foundation, "Lexical analysis," *The Python Language Reference*, Python 3.13. https://docs.python.org/3.13/reference/lexical_analysis.html
5. Python Software Foundation, "pdb - The Python Debugger," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/pdb.html
