# 13강 — 테스트와 디버깅

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-12-20

> **학습 목표:**
> 1. 함수의 명세로부터 입력을 나누고 경계값을 골라 블랙박스 테스트 사례를 만들고, 코드의 경로를 따라 글래스박스 테스트 사례를 더할 수 있다
> 2. `assert`를 쓴 테스트 함수와 `doctest`로 함수의 동작을 자동으로 확인할 수 있다
> 3. `unittest`로 테스트 클래스를 작성하여 실행하고, 실패와 오류를 구분하여 결과를 읽을 수 있다
> 4. 버그를 재현하고 범위를 좁혀 원인을 찾는 과정을 출력 추적, 입력 줄이기, `pdb`로 수행할 수 있다
> 5. 다른 사람이나 도구가 작성한 코드를 명세와 테스트로 검증할 수 있다

---

## 목차

- [1. 테스트와 디버깅의 목적](#1-테스트와-디버깅의-목적)
  - [1.1 버그, 테스트, 디버깅](#11-버그-테스트-디버깅)
  - [1.2 명세와 기대 결과](#12-명세와-기대-결과)
  - [1.3 테스트가 보여 주는 것](#13-테스트가-보여-주는-것)
- [2. 테스트 사례 고르기](#2-테스트-사례-고르기)
  - [2.1 블랙박스 테스트와 입력의 분할](#21-블랙박스-테스트와-입력의-분할)
  - [2.2 경계값](#22-경계값)
  - [2.3 글래스박스 테스트와 경로](#23-글래스박스-테스트와-경로)
  - [2.4 반복문의 테스트](#24-반복문의-테스트)
- [3. assert로 쓰는 테스트 함수](#3-assert로-쓰는-테스트-함수)
  - [3.1 테스트 함수](#31-테스트-함수)
  - [3.2 실수의 비교](#32-실수의-비교)
  - [3.3 회귀 테스트](#33-회귀-테스트)
- [4. doctest](#4-doctest)
  - [4.1 독스트링 속의 사용 예](#41-독스트링-속의-사용-예)
  - [4.2 실패의 보고](#42-실패의-보고)
  - [4.3 출력이 달라질 수 있는 예](#43-출력이-달라질-수-있는-예)
- [5. unittest](#5-unittest)
  - [5.1 TestCase와 테스트 메서드](#51-testcase와-테스트-메서드)
  - [5.2 assert 메서드](#52-assert-메서드)
  - [5.3 실패와 오류](#53-실패와-오류)
  - [5.4 setUp과 테스트의 독립성](#54-setup과-테스트의-독립성)
  - [5.5 테스트의 발견과 실행](#55-테스트의-발견과-실행)
- [6. 디버깅](#6-디버깅)
  - [6.1 디버깅의 절차](#61-디버깅의-절차)
  - [6.2 출력으로 추적하기](#62-출력으로-추적하기)
  - [6.3 입력을 반으로 줄이기](#63-입력을-반으로-줄이기)
  - [6.4 pdb 디버거](#64-pdb-디버거)
  - [6.5 흔한 버그의 유형](#65-흔한-버그의-유형)
- [7. 다른 사람이나 도구가 쓴 코드의 검증](#7-다른-사람이나-도구가-쓴-코드의-검증)
- [개념 적용](#개념-적용)
- [요약](#요약)
- [점검 문제](#점검-문제)
- [참고 문헌](#참고-문헌)

---

<br>

## 1. 테스트와 디버깅의 목적

### 1.1 버그, 테스트, 디버깅

프로그램은 실행되기만 하면 끝난 것이 아니다. 구문 오류([11강 1.1절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#11-구문-오류))는 파이썬이 실행하기 전에 알려 주고 예외([11강 1.2절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#12-예외))는 실행 중에 트레이스백으로 드러나지만, 오류 없이 끝나면서 틀린 답을 내는 프로그램은 아무도 알려 주지 않는다. 그런 잘못은 일부러 찾아야 드러난다.

> **용어 정의:** **버그(bug)** 는 프로그램이 명세와 다르게 동작하게 만드는 코드의 잘못이다.

> **용어 정의:** **테스트(test)** 는 정해 둔 입력으로 프로그램을 실행하여 실제 결과가 기대 결과와 같은지 확인하는 일이다.

> **용어 정의:** **테스트 사례(test case)** 는 테스트에 쓰는 입력과 그 입력에 대한 기대 결과의 한 쌍이다.

> **용어 정의:** **디버깅(debugging)** 은 테스트나 사용 중에 드러난 잘못된 동작에서 출발하여 그 원인인 버그를 찾아 고치는 일이다.

테스트는 버그가 있다는 사실을 드러내고, 디버깅은 그 버그가 어디에 있는지 찾아 고친다. 두 일은 번갈아 일어난다. 테스트가 실패하면 디버깅으로 고치고, 고친 뒤에는 다시 테스트하여 고친 것이 맞는지와 다른 곳이 망가지지 않았는지를 확인한다.

### 1.2 명세와 기대 결과

테스트하려면 먼저 무엇이 올바른 결과인지 정해져 있어야 한다. 함수가 무엇을 받아 무엇을 돌려주어야 하는지를 적은 것이 **명세(specification)** 이며, 파이썬에서는 보통 함수의 독스트링([6강 2.5절](../Lec06_Functions/Concepts_Lecture.ko.md#25-독스트링))에 적는다. 이 단원은 점수를 학점으로 바꾸는 다음 함수를 예로 든다. 이 함수는 `grades.py` 파일에 있다.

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

명세에는 정상적인 입력에 대한 결과뿐 아니라 허용하지 않는 입력에서 일어날 일(`ValueError`)도 적혀 있다. 그래서 "입력 95, 기대 결과 `"A"`", "입력 101, 기대 결과 `ValueError`" 같은 테스트 사례를 코드를 읽지 않고 명세만 보고 정할 수 있다. 명세가 모호하면 기대 결과를 정할 수 없으므로, 테스트를 쓰다가 명세의 빈틈이 드러나기도 한다. 예를 들어 점수가 89.5 같은 실수일 때 어떻게 되어야 하는지는 이 명세에 적혀 있지 않다.

### 1.3 테스트가 보여 주는 것

입력이 될 수 있는 값은 대개 셀 수 없이 많으므로 모든 입력을 시험할 수는 없다. 그래서 테스트는 버그가 **있음**을 보여 줄 수는 있어도 버그가 **없음**을 증명하지는 못한다. 통과한 테스트는 시험한 입력에서는 맞았다는 뜻일 뿐이다. 좋은 테스트는 적은 수의 사례로 많은 종류의 잘못을 드러내며, 2절은 그런 사례를 고르는 두 가지 방법을 다룬다.

---

<br>

## 2. 테스트 사례 고르기

### 2.1 블랙박스 테스트와 입력의 분할

> **용어 정의:** **블랙박스 테스트(black-box testing)** 는 코드를 보지 않고 명세만으로 테스트 사례를 고르는 방법이다.

명세만 보고 고르므로 코드를 쓰기 전에도, 코드를 쓴 사람이 아닌 사람도 사례를 만들 수 있고, 코드를 고쳐 써도 같은 사례를 다시 쓸 수 있다. 기본 방법은 입력 전체를 **명세가 같은 방식으로 다루는 묶음**으로 나누고(분할), 묶음마다 대표 값을 하나 이상 고르는 것이다. 같은 묶음 안의 값들은 같은 코드를 지날 가능성이 크므로, 대표 하나가 맞으면 나머지도 맞을 가능성이 크다.

`grade()`의 명세는 입력을 다음 일곱 묶음으로 나눈다. 묶음들이 빠짐없고 서로 겹치지 않는다는 점은 [4강 5.3절](../Lec04_Conditional-Statements/Concepts_Lecture.ko.md#53-빠짐없고-겹치지-않는-조건)에서 조건을 세울 때의 기준과 같다.

| 묶음 | 범위 | 대표 입력 | 기대 결과 |
|:-----|:-----|:-----|:-----|
| 범위 아래 | 0 미만 | -20 | `ValueError` |
| F | 0\~59 | 30 | `"F"` |
| D | 60\~69 | 65 | `"D"` |
| C | 70\~79 | 75 | `"C"` |
| B | 80\~89 | 85 | `"B"` |
| A | 90\~100 | 95 | `"A"` |
| 범위 위 | 100 초과 | 120 | `ValueError` |

*표 1. grade()의 입력 분할과 대표 입력*

분할은 입력의 종류에도 적용한다. 리스트를 받는 함수라면 빈 리스트, 요소가 하나인 리스트, 여러 개인 리스트로 나누고, 수를 받는 함수라면 양수, 0, 음수로 나누는 것이 흔한 출발점이다. 2.4절의 `largest()`가 보이듯, 명세가 따로 다루지 않더라도 결과가 달라질 만한 묶음(모두 음수인 리스트)을 빠뜨리면 그 묶음에만 있는 버그를 놓친다.

### 2.2 경계값

버그는 묶음의 한가운데보다 묶음과 묶음이 만나는 **경계**에 많다. `>=`를 `>`로 잘못 쓰거나 `range()`의 종료값을 하나 틀리는 실수([5강 3.2절](../Lec05_Loops/Concepts_Lecture.ko.md#32-시작값-종료값-증가값))는 경계에 있는 값에서만 결과를 바꾸기 때문이다. 그래서 묶음의 대표 값과 함께 각 경계의 양쪽 값을 테스트한다.

`grade()`의 경계는 0, 60, 70, 80, 90, 100이므로 -1과 0, 59와 60, 69와 70, 79와 80, 89와 90, 100과 101을 고른다. 예를 들어 `if score >= 90:`을 `if score > 90:`으로 잘못 쓰면 95, 85 같은 대표 값은 모두 통과하지만 90에서는 `"A"` 대신 `"B"`가 나오므로, 이 버그는 경계값 테스트에서만 드러난다.

> **참고:** 경계는 수의 범위에만 있는 것이 아니다. 빈 문자열과 길이 1인 문자열, 리스트의 첫 요소와 마지막 요소, 반복이 0번 도는 경우(2.4절)도 경계이다.

### 2.3 글래스박스 테스트와 경로

> **용어 정의:** **글래스박스 테스트(glass-box testing)** 는 코드를 읽고 그 안의 경로가 모두 실행되도록 테스트 사례를 고르는 방법이며, 화이트박스 테스트라고도 한다.

코드의 **경로(path)** 는 실행이 조건문과 반복문을 거쳐 지나가는 길이다. 블랙박스 사례가 미처 지나지 않은 경로가 있으면 그 경로의 코드는 한 번도 실행되지 않은 채 남는다. 다음은 윤년을 판정하는 함수이다.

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

이 함수에는 `return`이 세 군데 있으므로 경로는 세 가지이다. 400으로 나누어떨어지는 해(2000)는 첫 번째 경로를, 100으로는 나누어떨어지지만 400으로는 아닌 해(1900)는 두 번째 경로를 지나고, 그 밖의 해는 세 번째 경로를 지나며 4로 나누어떨어지는지에 따라 결과가 갈린다. 그래서 세 번째 경로에서는 결과가 `True`인 2024와 `False`인 2023을 모두 시험한다. 윤년인 해와 아닌 해만 생각하여 2024와 2023만 시험하면 앞의 두 경로는 한 번도 실행되지 않는다. 모든 경로를 적어도 한 번 지나게 하는 테스트 사례의 집합을 **경로 완전(path-complete)** 하다고 한다.

경로 완전해도 버그가 없다는 보장은 없다. 글래스박스 테스트는 코드에 **있는** 경로만 따르므로, 코드가 빠뜨린 경우는 찾지 못한다. 예를 들어 첫 번째 `if`를 빠뜨린 함수는 남은 두 경로를 지나는 1900, 2024, 2023에서 모두 맞지만 2000을 평년으로 판정한다. 400으로 나누어떨어지는 해라는 경우는 명세에서 나오므로, 글래스박스 사례는 블랙박스 사례를 대신하지 않고 보탠다.

### 2.4 반복문의 테스트

반복문은 도는 횟수에 따라 다른 경로가 되므로, 반복이 **한 번도 돌지 않는 경우, 한 번 도는 경우, 여러 번 도는 경우**를 모두 시험한다. 다음 함수는 리스트에서 가장 큰 값을 찾는다.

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

세 번째 결과는 -2여야 하지만 0이다. `best`를 0에서 시작했으므로, 모든 요소가 0보다 작으면 `best`가 한 번도 바뀌지 않는다. 여러 번 도는 사례 `[3, 7, 2]`와 한 번 도는 사례 `[5]`는 모두 통과하므로, 2.1절의 분할에서 모두 음수인 리스트라는 묶음을 따로 생각해야 드러나는 버그이다. 첫 요소에서 시작하도록 `best = nums[0]`으로 고치면 된다. 반복이 0번 도는 빈 리스트는 명세가 허용하지 않는 입력이며, 고친 함수에서는 `nums[0]` 때문에 `IndexError`가 난다. 이런 입력을 허용하지 않는다는 점을 독스트링에 밝혀 두어야 그 오류가 버그인지 아닌지를 판단할 수 있다.

---

<br>

## 3. assert로 쓰는 테스트 함수

### 3.1 테스트 함수

사례를 골랐으면 실행하여 결과를 비교해야 한다. 매번 손으로 호출하고 눈으로 비교하면 실수하기 쉽고, 코드를 고칠 때마다 되풀이하기도 어렵다. 그래서 사례를 코드로 적어 한 번에 실행하는 **테스트 함수(test function)** 를 만든다. [11강 5.5절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#55-assert문)의 `assert`문은 조건이 거짓이면 `AssertionError`를 일으키므로, 기대 결과와의 비교를 `assert`로 쓰면 하나라도 틀릴 때 테스트 함수가 멈춘다.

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

- **1행:** 1.2절의 `grade()`를 `grades.py`에서 불러온다([6강 8절](../Lec06_Functions/Concepts_Lecture.ko.md#8-모듈)).
- **4\~8행:** 표 1에서 0\~100 안의 다섯 묶음의 대표 입력이다.
- **9\~14행:** 2.2절의 경계값 가운데 일부이다.
- **15\~21행:** 범위 밖의 입력은 `ValueError`가 나야 통과한다. `try`문의 `else`절([11강 3.1절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#31-else절))은 예외가 일어나지 않았을 때 실행되므로, 오류가 나지 않으면 직접 `AssertionError`를 일으킨다.
- **22행:** 모든 검사를 통과해야 이 줄에 닿는다.

### 3.2 실수의 비교

결과가 실수이면 `==`로 비교하는 테스트는 반올림 오차([3강 1.4절](../Lec03_Data-Types/Concepts_Lecture.ko.md#14-정수와-실수의-성질)) 때문에 맞는 코드에서도 실패할 수 있다. `math.isclose(a, b)`는 두 값의 차이가 허용 오차 안이면 `True`를 돌려준다. 기본 상대 허용 오차 `rel_tol`은 `1e-09`이며, 두 값이 유효 숫자 약 9자리까지 같은지를 본다 [1].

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

상대 허용 오차는 두 값 가운데 큰 절댓값에 비례하므로, 0과 비교하면 0이 아닌 어떤 값도 가깝다고 판정되지 않는다. 그래서 기대 결과가 0이면 마지막 줄처럼 절대 허용 오차 `abs_tol`을 함께 준다 [1].

### 3.3 회귀 테스트

고친 버그가 나중에 다시 생기는 일은 흔하다. 다른 곳을 고치다가 같은 실수를 되풀이하거나, 고친 줄이 다른 사람의 수정으로 원래대로 돌아가기 때문이다. 그래서 버그를 찾으면 고치기 **전에** 그 버그를 드러내는 사례를 먼저 테스트에 넣는다. 이 사례는 고치기 전에는 실패하고 고친 뒤에는 통과해야 하며, 그 뒤로도 계속 남아 같은 버그가 돌아오는지 감시한다.

> **용어 정의:** **회귀 테스트(regression test)** 는 코드를 바꾼 뒤 전에 통과하던 테스트를 다시 실행하여, 바꾼 것 때문에 전에 되던 동작이 망가지지 않았는지 확인하는 테스트이다.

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

2.4절에서 찾은 버그를 드러내는 12행이 실패하므로, `largest()`를 고치기 전에는 테스트 함수가 끝까지 가지 못한다. 3행을 `best = nums[0]`으로 고친 뒤에는 세 검사를 모두 통과하여 `test_largest passed`가 출력된다.

---

<br>

## 4. doctest

### 4.1 독스트링 속의 사용 예

**doctest**는 대화형 셸의 기록처럼 보이는 글을 찾아 실행하고, 기록된 대로 동작하는지 확인하는 표준 모듈이다 [2]. 독스트링 안에 `>>>` 뒤에 호출을 쓰고 다음 줄에 그 결과를 쓰면, 그 사용 예가 곧 테스트 사례가 된다.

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

- **4\~7행:** 사용 예 두 개이다. 셸에서 실행했을 때 보이는 결과를 그대로 적는다.
- **8\~11행:** 예외가 기대 결과인 예이다. 첫 줄에 `Traceback (most recent call last):`를 쓰고, 중간의 호출 기록은 `...`로 줄이며, 마지막 줄에 예외의 종류와 메시지를 쓴다. doctest는 중간의 기록을 무시하고 첫 줄과 예외의 줄을 비교한다 [2].
- **15\~17행:** 파일을 직접 실행할 때만([6강 8.4절](../Lec06_Functions/Concepts_Lecture.ko.md#84-직접-실행할-때와-import될-때)) `doctest.testmod()`가 그 모듈의 독스트링에 있는 사용 예를 모두 실행한다.

이 파일을 실행하면 아무것도 출력되지 않는다. doctest는 모든 예가 통과하면 아무것도 출력하지 않는다 [2]. 무엇을 시험했는지 보려면 `python average.py -v`처럼 `-v`를 붙여 실행한다.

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

모듈 자체(`__main__`)의 독스트링에는 사용 예가 없으므로 시험할 것이 없다고 보고되고, `average`의 예 세 개는 모두 통과했다. `if __name__ == "__main__":` 부분이 없는 파일도 명령 창에서 `python -m doctest -v average.py`로 시험할 수 있다 [2].

### 4.2 실패의 보고

평균을 정수로 바꾸어 버리는 실수를 넣어 13행을 `return int(sum(nums) / len(nums))`로 바꾸면 다음과 같이 보고된다.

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

실패한 예마다 파일과 줄 번호, 실행한 식(Failed example), 기대 결과(Expected), 실제 결과(Got)가 나온다. `5.0`과 `5`는 값으로는 같지만(`5.0 == 5`는 `True`) 출력된 글자가 다르므로 실패이다. doctest는 값이 아니라 **출력된 글자**를 비교한다. 빈 리스트의 예는 여전히 같은 `ZeroDivisionError`를 내므로 통과하여, 세 예 가운데 두 개가 실패했다.

### 4.3 출력이 달라질 수 있는 예

글자를 비교하므로, 실행할 때마다 또는 컴퓨터마다 출력이 달라질 수 있는 예는 맞는 코드에서도 실패한다. 파이썬 문서는 다음 경우와 해결 방법을 든다 [2].

| 경우 | 문제 | 해결 |
|:-----|:-----|:-----|
| 세트의 출력 | 요소가 출력되는 순서가 정해져 있지 않다 | `sorted()`로 정렬한 리스트를 출력하거나, `== {...}`의 결과 `True`를 기대 결과로 쓴다 |
| 실수의 출력 | 플랫폼의 C 라이브러리에 따라 출력이 조금씩 달라질 수 있다 | `round()`나 형식 명세([3강 4.3절](../Lec03_Data-Types/Concepts_Lecture.ko.md#43-문자열-형식화와-f-문자열))로 자릿수를 줄여 출력한다 |
| 객체의 주소 | `<... object at 0x...>`의 주소가 실행마다 다르다 | 주소가 들어간 출력을 기대 결과로 쓰지 않는다 |
| 빈 줄 | 빈 줄은 기대 결과의 끝으로 해석된다 | 빈 줄의 자리에 `<BLANKLINE>`을 쓴다 |

*표 2. doctest에서 출력이 달라질 수 있는 경우와 해결 방법*

doctest의 장점은 사용 예가 문서와 테스트를 겸한다는 것이다. 독스트링의 예가 코드와 어긋나면 테스트가 실패하므로, 낡은 사용 예가 문서에 남지 않는다. 대신 사례가 많아지면 독스트링이 길어지므로, 사례가 많거나 준비 과정이 필요한 테스트는 5절의 unittest로 쓴다.

---

<br>

## 5. unittest

### 5.1 TestCase와 테스트 메서드

**unittest**는 테스트를 클래스로 묶어 실행하고 결과를 모아 보고하는 표준 모듈이다 [3]. `unittest.TestCase`를 상속하는 클래스([9강 1절](../Lec09_Inheritance-and-Polymorphism/Concepts_Lecture.ko.md#1-상속의-개념))를 만들고, 이름이 `test`로 시작하는 메서드마다 테스트를 하나씩 쓴다. 테스트 실행기는 이 이름 규칙으로 어떤 메서드가 테스트인지 안다 [3].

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

- **4행:** `TestCase`를 상속한 테스트 클래스이다. 테스트 메서드도 메서드이므로 첫 매개변수는 `self`이다([8강 4.3절](../Lec08_Classes-and-Objects/Concepts_Lecture.ko.md#43-self의-의미)).
- **5\~16행:** 대표 값과 경계값을 두 메서드로 나누었다. `self.assertEqual(a, b)`는 `a == b`가 아니면 테스트를 실패시킨다.
- **18\~22행:** `with self.assertRaises(ValueError):` 아래의 문장이 `ValueError`를 일으켜야 통과한다. 3.1절의 `try`-`except`-`else`를 두 줄로 줄인 셈이다.
- **24\~25행:** 파일을 직접 실행하면 `unittest.main()`이 이 파일의 테스트를 모두 찾아 실행한다.

이 파일을 실행한 결과와 `-v`를 붙여 실행한 결과는 다음과 같다.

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

첫 출력의 점 하나가 통과한 테스트 하나이다. `-v`를 붙이면 테스트마다 이름과 결과를 한 줄씩 보여 준다 [3]. 두 번째 출력에서 보듯 메서드는 정의한 순서가 아니라 이름의 사전순으로 실행되므로, 테스트는 실행 순서에 기대지 않게 쓴다(5.4절).

> **[소프트웨어공학]** 함수나 클래스 하나처럼 작은 단위를 따로 시험하는 것을 단위 테스트(unit test), 단위들을 합쳐 함께 동작하는지 시험하는 것을 통합 테스트(integration test), 완성된 프로그램 전체를 요구사항에 비추어 시험하는 것을 시스템 테스트(system test)라고 한다. 이 절의 테스트는 단위 테스트이다. 테스트를 코드보다 먼저 쓰는 테스트 주도 개발처럼 테스트를 개발 과정의 어디에 두는지는 소프트웨어공학에서 다룬다.

### 5.2 assert 메서드

`TestCase`는 `assertEqual()` 말고도 여러 검사 메서드를 제공한다. `assert`문 대신 이 메서드들을 쓰면 테스트 실행기가 모든 테스트의 결과를 모아 보고할 수 있다 [3]. 실패하면 비교한 두 값을 함께 보여 주므로 원인을 찾기도 쉽다.

| 메서드 | 통과 조건 |
|:-----|:-----|
| `assertEqual(a, b)` | `a == b` |
| `assertNotEqual(a, b)` | `a != b` |
| `assertTrue(x)` | `bool(x)`가 `True` |
| `assertFalse(x)` | `bool(x)`가 `False` |
| `assertIs(a, b)` | `a is b` |
| `assertIsNone(x)` | `x is None` |
| `assertIn(a, b)` | `a in b` |
| `assertAlmostEqual(a, b)` | `round(a - b, 7) == 0` |
| `assertRaises(E)` | `with` 블록 안에서 예외 `E`가 일어남 |

*표 3. 자주 쓰는 assert 메서드*

`assertAlmostEqual()`은 두 값의 차이를 소수점 아래 7자리로 반올림하여 0과 비교한다. 3.2절의 `math.isclose()`와 달리 유효 숫자가 아니라 소수점 아래의 자릿수를 기준으로 하므로, 값이 아주 크거나 작으면 `places`나 `delta` 인수로 기준을 바꾼다 [3].

### 5.3 실패와 오류

unittest는 통과하지 못한 테스트를 둘로 나눈다. assert 메서드의 검사가 거짓이면 **실패(failure)** 이고, 그 밖의 예외가 테스트 도중에 일어나면 **오류(error)** 이다 [3]. 2.4절의 `largest()`를 고치기 전에 시험하면 둘을 함께 볼 수 있다.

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

첫 줄의 `F.E`는 이름의 사전순으로 실행된 세 테스트의 결과이다. `test_negative`는 `assertEqual()`이 `0 != -2`를 잡아낸 실패(F)이고, `test_positive`는 통과(.)이며, `test_strings`는 `largest()` 안에서 문자열과 정수 0을 비교하다가 `TypeError`가 난 오류(E)이다. 실패는 코드가 기대와 다른 답을 냈다는 뜻이고, 오류는 답을 내기 전에 코드나 테스트가 예외로 멈추었다는 뜻이다. 오류의 트레이스백은 [11강 1.3절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#13-트레이스백-읽기)처럼 아래에서 위로 읽는다. 맨 아래의 `if x > best:`가 문제의 줄이며, 두 문제 모두 `best`를 0에서 시작한 같은 버그에서 나온다.

### 5.4 setUp과 테스트의 독립성

여러 테스트가 같은 준비 과정을 필요로 하면 그 과정을 `setUp()` 메서드에 쓴다. `setUp()`은 각 테스트 메서드를 실행하기 **직전마다** 호출되고, 짝이 되는 `tearDown()`은 각 테스트 메서드가 끝난 뒤마다 호출된다 [3].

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

`test_append`가 먼저 실행되어 `self.scores`에 60을 붙였지만, 뒤에 실행된 `test_mean`과 `test_sort`는 원래의 세 점수로 계산한다. 테스트마다 `setUp()`이 새 리스트를 만들어 주기 때문이다. 리스트를 클래스 변수([8강 3.4절](../Lec08_Classes-and-Objects/Concepts_Lecture.ko.md#34-클래스-변수와-인스턴스-변수))로 한 번만 만들어 두면 앞 테스트의 변경이 뒤 테스트에 남아, 실행 순서에 따라 결과가 달라진다. 테스트가 서로 독립이어야 어느 테스트가 실패했을 때 원인을 그 테스트 안에서 찾을 수 있다. `test_mean`의 평균 245/3 = 81.666...은 유한한 소수로 적을 수 없으므로 `assertAlmostEqual()`로 소수점 아래 7자리까지만 비교한다.

### 5.5 테스트의 발견과 실행

테스트 파일이 여럿이면 하나씩 실행하지 않고, 그 폴더에서 `python -m unittest`를 실행한다. 그러면 이름이 `test*.py` 형식인 파일을 찾아 그 안의 테스트를 모두 실행한다 [3]. `grades.py`, `test_grades.py`(5.1절), `test_setup.py`(5.4절)가 있는 폴더에서 `python -m unittest -v`를 실행한 결과는 다음과 같다.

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

테스트 이름 뒤의 괄호에 `test_grades.`처럼 각 테스트가 들어 있는 모듈이 표시된다. 코드를 고칠 때마다 이 명령 하나로 모든 테스트를 다시 실행하면 3.3절의 회귀 테스트가 저절로 이루어진다.

---

<br>

## 6. 디버깅

### 6.1 디버깅의 절차

테스트가 실패하거나 프로그램이 이상하게 동작하면, 짐작으로 코드를 이리저리 고쳐 보기보다 다음 순서를 따른다.

1. **재현:** 잘못된 동작을 언제나 일으키는 입력을 찾는다. 재현되지 않는 버그는 고쳤는지도 확인할 수 없다. 찾은 입력은 바로 테스트 사례로 적어 둔다(3.3절).
2. **범위 좁히기:** 잘못이 생기는 곳을 좁힌다. 예외로 끝났다면 트레이스백([11강 1.3절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#13-트레이스백-읽기))의 맨 아래 줄과 그 위의 호출 줄에서 출발한다. 틀린 답이 나왔다면 중간값을 확인하여(6.2절, 6.4절) 값이 처음 틀어지는 곳을 찾는다. 입력이 크면 입력을 줄인다(6.3절).
3. **가설과 확인:** "이 변수가 여기서 이미 틀렸다"처럼 원인에 대한 가설을 세우고, 가설이 맞다면 보여야 할 것을 출력이나 디버거로 확인한다. 확인되지 않은 가설로 코드를 고치지 않는다.
4. **고치고 다시 테스트:** 원인을 고친 뒤, 실패하던 테스트와 기존의 모든 테스트를 다시 실행한다.

2단계와 3단계는 과학의 관찰, 가설, 실험과 같은 구조이다. 출력 하나를 볼 때마다 가능한 원인의 범위가 줄어들도록 무엇을 볼지 미리 정하는 것이 요령이다.

### 6.2 출력으로 추적하기

가장 간단한 도구는 의심 가는 곳에 `print()`를 넣어 변수의 값을 찍어 보는 것이다. 다음 함수는 리스트에서 음수를 지워야 하지만 `-3`이 남는다.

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

반복문 안에서 `x`와 `nums`를 출력해 본다. f-문자열([3강 4.3절](../Lec03_Data-Types/Concepts_Lecture.ko.md#43-문자열-형식화와-f-문자열))의 치환 필드에서 식 뒤에 `=`를 붙이면 식의 글자, `=`, 값이 함께 출력되므로, 어느 변수의 값인지 헷갈리지 않는다 [4].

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

`x`가 1, -2 다음에 -3이 아니라 4가 된다. -2를 지우는 순간 뒤의 요소들이 한 칸씩 앞으로 당겨져 -3이 인덱스 1로 오는데, `for`문은 다음 차례로 인덱스 2의 요소를 꺼내므로 -3을 건너뛴 것이다. 순회하는 리스트를 그 반복문 안에서 바꾼 것이 원인이므로, 원래 리스트를 바꾸지 않고 새 리스트를 돌려주도록 `return [x for x in nums if x >= 0]`([7강 5.2절](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.ko.md#52-조건이-있는-리스트-컴프리헨션))으로 고친다. 원인을 찾았으면 추적용 `print()`는 지운다.

### 6.3 입력을 반으로 줄이기

큰 입력에서 실패하면 어느 부분이 문제인지 알기 어렵다. 이때는 입력을 반으로 나누어 실패가 남는 쪽을 고르는 일을 되풀이한다. [12강 5.1절](../Lec12_Recursion/Concepts_Lecture.ko.md#51-이진-탐색)의 이진 탐색처럼 한 번에 범위가 절반으로 줄므로, 요소가 1,000개인 입력도 10번 남짓이면 작은 실패 사례에 닿는다. 다음은 6.2절의 고치기 전 `remove_negatives()`에 이 방법을 적용한 것이다.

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

- **7\~9행:** `fails()`는 결과에 음수가 남으면 `True`를 돌려준다. 원래 리스트가 바뀌지 않도록 복사본을 넘긴다([7강 9.3절](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.ko.md#93-얕은-복사)). `any()`는 하나라도 참이면 `True`이다.
- **13\~21행:** 앞쪽 절반이나 뒤쪽 절반에서 실패가 남으면 그 절반으로 줄이고 줄인 입력을 출력하며, 어느 쪽에서도 실패하지 않으면 멈춘다.

8개의 요소가 2개로 줄었고, 남은 `[-2, -5]`는 어느 반쪽도 실패하지 않으므로 더 줄지 않는다. 음수가 하나만 있으면 실패하지 않고 **음수 두 개가 이어질 때** 실패한다는 사실이 드러나므로, 6.2절의 원인(지운 요소 바로 뒤의 요소를 건너뜀)을 짐작하기 쉬워진다. 같은 생각을 코드에 적용하여, 여러 단계로 된 계산의 가운데에서 중간 결과를 확인하고 틀어진 쪽 절반으로 범위를 줄일 수도 있다.

### 6.4 pdb 디버거

`print()`를 넣고 지우기를 되풀이하는 대신, 실행을 원하는 줄에서 멈추고 그때의 변수를 살펴보는 도구가 **디버거(debugger)** 이다. 파이썬의 표준 디버거는 `pdb` 모듈이며, 중단점을 두고 한 줄씩 실행하며 스택 프레임을 살피고 그 자리에서 임의의 식을 계산할 수 있다 [5]. 다음 함수는 짝수의 평균을 구해야 하지만 `[1, 2, 3, 4]`에서 3.0이 아니라 1.5를 낸다.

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

명령 창에서 `python -m pdb evens.py`로 실행하면 첫 줄에서 멈추고 `(Pdb)` 프롬프트가 명령을 기다린다. 다음은 8행에 중단점을 두고 그곳까지 실행한 뒤 두 변수를 출력한 기록이며, `(Pdb)` 뒤의 글자가 입력한 명령이다.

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

`total`은 2 + 4 = 6으로 맞지만 `count`는 짝수의 개수 2가 아니라 4이다. 7행의 `count += 1`이 `if`문이 아니라 반복문의 블록에 들어 있어 모든 요소에서 1씩 늘었기 때문이다([4강 4절](../Lec04_Conditional-Statements/Concepts_Lecture.ko.md#4-블록과-들여쓰기)). 이 줄을 네 칸 더 들여 써서 `total += x`와 같은 블록에 넣으면 3.0이 나온다.

소스 코드 안에 `breakpoint()`를 넣어 두고 평소처럼 실행해도, 그 줄에 닿았을 때 같은 디버거가 시작된다 [5]. 자주 쓰는 명령은 다음과 같으며, 괄호 안은 줄이지 않은 이름이다 [5].

| 명령 | 하는 일 |
|:-----|:-----|
| `b 줄번호` (break) | 그 줄에 중단점을 둔다 |
| `c` (continue) | 다음 중단점을 만날 때까지 실행한다 |
| `n` (next) | 현재 함수의 다음 줄까지 실행하며, 호출한 함수 안에서는 멈추지 않는다 |
| `s` (step) | 현재 줄을 실행하되, 함수를 호출하면 그 함수 안의 첫 줄에서 멈춘다 |
| `r` (return) | 현재 함수가 반환할 때까지 실행한다 |
| `p 식` | 식의 값을 계산하여 출력한다 |
| `l` (list) | 현재 줄 주변의 소스 코드 11줄을 보여 준다 |
| `w` (where) | 호출 스택을 보여 주며, 가장 최근의 프레임이 맨 아래에 온다 |
| `q` (quit) | 디버거를 끝내고 프로그램을 중단한다 |

*표 4. 자주 쓰는 pdb 명령*

> **참고:** `python -m pdb`로 실행한 프로그램이 예외로 끝나면 pdb는 사후 분석(post-mortem) 상태로 들어가므로, 예외가 일어난 순간의 변수를 `p`로 살펴볼 수 있다 [5].

### 6.5 흔한 버그의 유형

앞의 단원들에서 본 실수 가운데 자주 만나는 것을 증상별로 모으면 다음과 같다. 증상을 보고 관련 단원을 다시 읽으면 원인을 빨리 좁힐 수 있다.

| 증상 | 흔한 원인 | 관련 단원 |
|:-----|:-----|:-----|
| 반복이 한 번 덜 돌거나 더 돈다 | `range()`의 종료값이 포함되지 않음, `<`와 `<=`의 혼동 | [5강 3절](../Lec05_Loops/Concepts_Lecture.ko.md#3-range-함수) |
| 조건이나 반복에 속해야 할 문장이 매번 실행되거나 한 번도 실행되지 않는다 | 들여쓰기 수준의 잘못 | 6.4절, [4강 4절](../Lec04_Conditional-Statements/Concepts_Lecture.ko.md#4-블록과-들여쓰기) |
| 함수 밖의 리스트가 함께 바뀐다 | 같은 리스트를 가리키는 다른 이름(별칭) | [7강 9.2절, 9.5절](../Lec07_Lists-and-Dictionaries/Concepts_Lecture.ko.md#92-별칭) |
| 호출할 때마다 기본값 리스트에 값이 쌓인다 | 가변 객체를 기본값으로 씀 | [6강 6.3절](../Lec06_Functions/Concepts_Lecture.ko.md#63-가변-객체를-기본값으로-쓸-때의-문제) |
| 계산이 맞아 보이는데 `==`가 `False`이다 | 실수의 반올림 오차 | 3.2절, [3강 1.4절](../Lec03_Data-Types/Concepts_Lecture.ko.md#14-정수와-실수의-성질) |
| 순회한 리스트에서 처리되지 않은 요소가 있다 | 순회 중인 리스트를 바꿈 | 6.2절 |
| 오류가 났을 텐데 아무 일도 일어나지 않는다 | 모든 예외를 잡아 무시하는 `except` | [11강 4.3절](../Lec11_Exception-Handling/Concepts_Lecture.ko.md#43-모든-예외를-잡을-때의-위험) |
| 함수의 결과가 `None`이다 | `return`을 빠뜨림 | [6강 4.1절](../Lec06_Functions/Concepts_Lecture.ko.md#41-return문) |

*표 5. 증상으로 찾는 흔한 버그*

---

<br>

## 7. 다른 사람이나 도구가 쓴 코드의 검증

프로그램을 만들 때는 직접 쓴 코드만 쓰지 않는다. 책이나 웹에서 가져온 코드, 동료가 쓴 코드, 생성형 AI 도구가 만들어 준 코드도 쓴다. 이런 코드는 그럴듯해 보여도 명세의 일부 경우에서 틀릴 수 있고, 받아 쓰는 사람은 그 코드가 어떤 경우를 생각하고 쓰였는지 알 수 없다. 그래서 받아 쓴 코드도 직접 쓴 코드와 같은 방법, 곧 명세를 정하고 사례를 골라 테스트하는 방법으로 검증한다.

예를 들어 리스트의 중앙값을 구하는 함수로 다음 코드를 얻었다.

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

요소가 세 개인 `[5, 1, 3]`에서는 맞는 답 3을 내므로 한두 번 시험해서는 그럴듯해 보인다. 그러나 입력을 길이로 분할(2.1절)하여 짝수 길이의 `[4, 1, 3, 2]`를 넣으면 가운데 두 값 2와 3의 평균 2.5가 아니라 3이 나오고, 경계인 빈 리스트(2.2절)에서는 명세에 없는 `IndexError`가 난다. 중앙값의 정의(요소가 짝수 개이면 가운데 두 값의 평균)와 빈 리스트의 처리를 명세로 적고 그에 맞게 고치면 다음과 같다.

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

받아 쓴 코드를 검증할 때는 다음을 확인한다.

- **명세:** 코드가 하는 일을 한 문장으로 적고, 필요한 일과 같은지 본다. 명세가 없으면 테스트의 기대 결과를 정할 수 없다(1.2절).
- **사례:** 대표 값, 경계값, 빈 입력, 허용하지 않는 입력을 넣어 본다(2절). 코드와 함께 받은 테스트가 있으면 그 기대 결과가 명세에 맞는지부터 확인한다. 코드와 테스트가 같은 오해에서 나왔다면 둘은 서로를 통과시킨다.
- **읽기:** 각 줄이 왜 필요한지 설명할 수 있을 때까지 읽는다. 설명할 수 없는 줄은 틀려도 고칠 수 없다.
- **현재성:** 오래된 자료에서 온 코드는 지금의 파이썬에서 바뀐 동작에 기대고 있을 수 있다. 예를 들어 `encoding` 없이 텍스트 파일을 여는 코드는 파이썬 버전과 운영체제에 따라 다른 인코딩을 쓴다([10강 1.4절](../Lec10_File-Input-and-Output/Concepts_Lecture.ko.md#14-인코딩이-맞지-않을-때)).

---

<br>

## 개념 적용

테스트와 디버깅의 방법은 상황에 따라 고른다.

| 상황 | 고를 방법과 이유 |
|:-----|:-----|
| 코드를 쓰기 전에 함수의 테스트 사례를 정하고 싶다 | 명세만 보고 입력을 분할하고 경계값을 더하는 블랙박스 사례를 고른다(2.1절, 2.2절). |
| 테스트가 모두 통과했지만 한 번도 실행되지 않은 `if`의 갈래가 있다 | 그 갈래를 지나는 글래스박스 사례를 더한다(2.3절). |
| 반복문이 들어 있는 함수를 시험한다 | 반복이 0번, 1번, 여러 번 도는 사례를 모두 넣는다(2.4절). |
| 함수의 사용 예를 문서에 보이면서 함께 시험하고 싶다 | 독스트링에 doctest의 예를 쓴다(4.1절). |
| 실수 결과를 기대 결과와 비교해야 한다 | `math.isclose()`나 `assertAlmostEqual()`을 쓴다(3.2절, 5.2절). |
| 여러 테스트에 같은 준비 과정이 필요하다 | unittest의 `setUp()`에 준비를 모은다(5.4절). |
| 고친 버그가 다시 나타나지 않게 하고 싶다 | 버그를 드러내는 사례를 고치기 전에 테스트에 넣고 남겨 둔다(3.3절). |
| 틀린 답이 나오지만 어디서 틀어지는지 모른다 | 중간값을 `print(f"{x=}")`나 pdb로 확인한다(6.2절, 6.4절). |
| 큰 입력에서만 실패한다 | 입력을 반씩 줄여 작은 실패 사례를 찾는다(6.3절). |

*표 6. 상황에 따른 테스트와 디버깅 방법*

**T/F 점검:**

| 문장 | 판단과 근거 |
|:-----|:-----|
| 테스트를 모두 통과한 함수에는 버그가 없다. | **F.** 테스트는 시험한 입력에서 맞았다는 것만 보여 주며, 버그가 없음을 증명하지 못한다(1.3절). |
| 블랙박스 테스트의 사례는 코드를 쓰기 전에도 만들 수 있다. | **T.** 코드를 보지 않고 명세만으로 고르기 때문이다(2.1절). |
| 경로 완전한 테스트 사례의 집합은 코드가 빠뜨린 경우의 버그도 찾아낸다. | **F.** 글래스박스 테스트는 코드에 있는 경로만 따르므로 코드에 없는 경우는 찾지 못한다(2.3절). |
| doctest는 기대 결과와 실제 결과의 값이 같으면 통과시킨다. | **F.** 출력된 글자를 비교하므로 `5`와 `5.0`은 다른 결과이다(4.2절). |
| unittest에서 테스트 도중 `TypeError`가 나면 실패(failure)로 보고된다. | **F.** assert 메서드의 검사가 아닌 다른 예외는 오류(error)로 보고된다(5.3절). |
| `setUp()`은 테스트 클래스마다 한 번 호출된다. | **F.** 각 테스트 메서드를 실행하기 직전마다 호출된다(5.4절). |
| 디버깅할 때는 원인에 대한 가설을 확인한 뒤에 코드를 고친다. | **T.** 확인되지 않은 가설로 고치면 원인이 그대로 남거나 새 버그가 생길 수 있다(6.1절). |

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| 버그, 테스트, 디버깅 | 버그는 프로그램이 명세와 다르게 동작하게 만드는 잘못이고, 테스트는 정해 둔 입력에서 실제 결과를 기대 결과와 비교하며, 디버깅은 드러난 잘못의 원인을 찾아 고친다. |
| 명세 | 함수가 무엇을 받아 무엇을 돌려주는지 적은 것으로, 테스트의 기대 결과를 정하는 근거이다. |
| 테스트의 한계 | 테스트는 버그가 있음을 보여 줄 수 있지만 없음을 증명하지는 못한다. |
| 블랙박스 테스트 | 명세만 보고 입력을 같은 방식으로 다루는 묶음으로 나누어 대표 값을 고르고, 묶음의 경계 양쪽 값을 더한다. |
| 글래스박스 테스트 | 코드의 모든 경로와 반복의 0번, 1번, 여러 번을 지나는 사례를 더하지만, 코드가 빠뜨린 경우는 찾지 못한다. |
| 테스트 함수 | 사례를 `assert`로 적어 한 번에 실행하며, 실수는 `math.isclose()`로 비교한다. |
| 회귀 테스트 | 찾은 버그를 드러내는 사례를 고치기 전에 테스트에 넣고 계속 남겨, 같은 버그가 돌아오는지 감시한다. |
| doctest | 독스트링의 `>>>` 예를 실행하여 출력된 글자를 기대 결과와 비교하며, 모든 예가 통과하면 아무것도 출력하지 않는다. |
| unittest | `TestCase`를 상속한 클래스에서 이름이 `test`로 시작하는 메서드를 실행하고, assert 메서드의 결과를 모아 보고한다. |
| 실패와 오류 | assert 메서드의 검사가 거짓이면 실패, 그 밖의 예외가 일어나면 오류이다. |
| setUp | 각 테스트 메서드의 직전마다 호출되어, 테스트들이 서로 독립이 되게 한다. |
| 디버깅의 절차 | 재현하고, 범위를 좁히고, 가설을 확인한 뒤 고치고, 모든 테스트를 다시 실행한다. |
| 출력 추적과 입력 줄이기 | `print(f"{x=}")`로 중간값을 보고, 큰 입력은 반씩 줄여 작은 실패 사례를 찾는다. |
| pdb | `python -m pdb`나 `breakpoint()`로 실행을 멈추고 `b`, `c`, `n`, `s`, `p` 같은 명령으로 상태를 살핀다. |
| 받아 쓴 코드의 검증 | 다른 사람이나 도구가 쓴 코드도 명세를 정하고 사례로 테스트하며, 함께 받은 테스트는 기대 결과부터 확인한다. |

---

<br>

## 점검 문제

1. **블랙박스 사례:** 함수 `ticket_price(age)`의 명세는 "나이가 0\~5이면 0, 6\~18이면 5000, 19\~64이면 10000, 65 이상이면 3000을 돌려주고, 음수이면 `ValueError`를 일으킨다"이다. 입력의 묶음과 대표 값, 경계값을 쓰라.

   <details>
   <summary>정답</summary>

   묶음은 음수, 0\~5, 6\~18, 19\~64, 65 이상의 다섯 개이고, 대표 값은 예를 들어 -3, 3, 12, 30, 70이다. 경계값은 -1과 0, 5와 6, 18과 19, 64와 65이다. 65 이상은 위쪽 끝이 없으므로 위쪽 경계가 없다. 각 사례의 기대 결과는 명세에서 바로 정해진다(-1은 `ValueError`, 0은 0, 5는 0, 6은 5000, 18은 5000, 19는 10000, 64는 10000, 65는 3000).

   </details>

2. **글래스박스 사례:** 다음 함수의 반복과 `if`의 모든 경우를 지나는 사례를 최소한으로 고르고, 각 사례의 기대 결과를 쓰라.

   ```python
   def count_vowels(s):
       n = 0
       for ch in s:
           if ch in "aeiou":
               n += 1
       return n
   ```

   <details>
   <summary>정답</summary>

   반복이 0번, 1번, 여러 번 도는 경우와 `if`의 참과 거짓 갈래를 모두 지나야 하며, 세 사례면 된다. 반복이 0번 도는 `""`(기대 결과 0), 한 번 돌며 `if`가 참인 `"a"`(1), 여러 번 돌며 두 갈래를 모두 지나는 `"banana"`(3)이다. 거짓 갈래는 `"banana"`의 `b`와 `n`이 지나므로, 한 번 돌며 `if`가 거짓인 `"b"`(0)를 따로 둘 필요는 없다.

   </details>

3. **doctest의 보고:** 다음 파일을 실행하면 doctest가 무엇을 보고하는지 쓰고, 기대 결과에 맞게 함수를 고치라.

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
   <summary>정답</summary>

   두 예가 모두 실패한다. `half(8)`은 기대 결과 `4.0` 대신 `4`를, `half(5)`는 `2.5` 대신 `2`를 내므로, 각 예에 대해 `Failed example`, `Expected`, `Got`이 출력되고 마지막에 `***Test Failed*** 2 failures.`가 나온다. `//`는 몫만 구하는 정수 나눗셈이므로([2강 8.2절](../Lec02_Getting-Started-with-Python/Concepts_Lecture.ko.md#82-산술-연산자)) `return n / 2`로 고치면 두 예가 모두 통과하고 아무것도 출력되지 않는다.

   </details>

4. **실패와 오류:** 다음 테스트를 실행하면 첫 줄에 무엇이 출력되는지 쓰고, 각 테스트가 통과, 실패, 오류 가운데 무엇인지 이유와 함께 쓰라.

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
   <summary>정답</summary>

   테스트는 이름의 사전순(`test_basic`, `test_empty`, `test_punct`, `test_spaces`)으로 실행되므로 첫 줄은 `.EF.`이다. `test_basic`은 통과한다. `test_empty`는 `"".split()`이 빈 리스트여서 `[0]`에서 `IndexError`가 나므로 오류이다. `test_punct`는 `split()`이 공백으로만 나누어 `'hi,'`를 돌려주므로 `assertEqual()`의 검사가 거짓인 실패이다. `test_spaces`는 `split()`이 앞의 공백을 무시하므로 통과한다.

   </details>

5. **테스트의 독립성:** 다음 테스트 클래스를 실행하면 어떤 결과가 나오는지 쓰고, 두 테스트가 순서와 관계없이 통과하도록 고치라.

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
   <summary>정답</summary>

   `test_add`가 먼저 실행되어 클래스 변수 `items`에 1을 붙이고 통과한다. 이어서 `test_empty`가 같은 리스트 `[1]`을 보게 되어 `[1] != []`로 실패한다(결과 `.F`). 클래스 변수는 모든 테스트가 함께 쓰기 때문이다. `items = []` 대신 `setUp()`에서 `self.items = []`를 만들면 테스트마다 새 리스트를 받으므로 두 테스트가 모두 통과한다.

   </details>

6. **디버깅:** 다음 함수는 각 위치까지의 최댓값을 모은 리스트를 돌려주어야 한다. 기대 결과는 `[3, 3, 4, 4, 5]`이지만 `[4, 5]`가 출력된다. 어디에 무엇을 출력해 보면 원인을 찾을 수 있는지 쓰고, 함수를 고치라.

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
   <summary>정답</summary>

   반복문 안 `if`의 앞에 `print(f"{x=} {best=} {result=}")`를 넣으면, `x`가 3, 1, 1일 때 `result`가 늘지 않는 것이 보인다. `result.append(best)`가 `if`의 블록 안에 있어 최댓값이 바뀔 때만 붙기 때문이다([4강 4절](../Lec04_Conditional-Statements/Concepts_Lecture.ko.md#4-블록과-들여쓰기)). 이 줄의 들여쓰기를 네 칸 줄여 `for`의 블록에 넣으면 모든 요소마다 그때까지의 최댓값이 붙어 `[3, 3, 4, 4, 5]`가 된다.

   </details>

7. **받아 쓴 코드의 검증:** 소수인지 판정하는 함수로 다음 코드를 얻었다. 명세가 "2 이상의 정수 가운데 1과 자기 자신으로만 나누어떨어지는 수이면 `True`"일 때, 버그를 드러내는 사례를 경계값에서 찾고 고치라.

   ```python
   def is_prime(n):
       for d in range(2, n):
           if n % d == 0:
               return False
       return True
   ```

   <details>
   <summary>정답</summary>

   경계인 2 근처와 그 아래를 시험한다. `is_prime(2)`와 `is_prime(3)`은 `True`로 맞지만, `is_prime(1)`과 `is_prime(0)`도 `True`를 낸다. `range(2, n)`이 비어 있어 반복이 한 번도 돌지 않고 마지막 `return True`에 닿기 때문이다(2.4절의 0번 도는 반복). 함수의 첫 줄에 `if n < 2: return False`를 넣으면 2 미만의 정수가 모두 `False`가 된다.

   </details>

<br>

## 참고 문헌

1. Python Software Foundation, "math - Mathematical functions," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/math.html
2. Python Software Foundation, "doctest - Test interactive Python examples," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/doctest.html
3. Python Software Foundation, "unittest - Unit testing framework," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/unittest.html
4. Python Software Foundation, "Lexical analysis," *The Python Language Reference*, Python 3.13. https://docs.python.org/3.13/reference/lexical_analysis.html
5. Python Software Foundation, "pdb - The Python Debugger," *The Python Standard Library*, Python 3.13. https://docs.python.org/3.13/library/pdb.html
