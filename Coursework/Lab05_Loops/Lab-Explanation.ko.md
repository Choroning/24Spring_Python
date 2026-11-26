# 실습 5 해설 — 반복문

[레포지토리 안내](../../README.ko.md) | [English](Lab-Explanation.md) | [한국어](Lab-Explanation.ko.md)

> **최종 수정일:** 2026-11-27

> **학습 목표:**
> 1. `for`문으로 리스트와 `range()`가 만드는 정수열을 차례로 순회할 수 있다
> 2. `range()`의 시작값, 종료값, 증가값으로 원하는 정수열을 만들 수 있다
> 3. 반복문 안에서 변수에 값을 누적하여 합을 구할 수 있다
> 4. 조건이 거짓이 될 때까지 반복하는 `while`문을 작성하고 `for`문과 서로 바꾸어 쓸 수 있다
> 5. `break`와 `continue`로 반복의 흐름을 바꿀 수 있다

---

## 목차

- [1. 실습 구성과 실행 방법](#1-실습-구성과-실행-방법)
- [2. for문과 range()](#2-for문과-range)
  - [2.1 리스트를 순회하는 for문](#21-리스트를-순회하는-for문)
  - [2.2 range()와 인덱스](#22-range와-인덱스)
  - [2.3 시작값, 종료값, 증가값](#23-시작값-종료값-증가값)
  - [2.4 거꾸로 세기](#24-거꾸로-세기)
  - [2.5 range()와 리스트의 비교](#25-range와-리스트의-비교)
- [3. 반복을 이용한 누적과 반복 그리기](#3-반복을-이용한-누적과-반복-그리기)
  - [3.1 1부터 n까지의 합](#31-1부터-n까지의-합)
  - [3.2 각 자리 숫자의 합](#32-각-자리-숫자의-합)
  - [3.3 터틀 그래픽으로 원 반복하기](#33-터틀-그래픽으로-원-반복하기)
- [4. while문](#4-while문)
  - [4.1 암호 확인](#41-암호-확인)
  - [4.2 while문으로 구하는 누적 합](#42-while문으로-구하는-누적-합)
  - [4.3 for문을 while문으로 바꾸기](#43-for문을-while문으로-바꾸기)
- [5. break와 continue](#5-break와-continue)
  - [5.1 break](#51-break)
  - [5.2 continue](#52-continue)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 실습 구성과 실행 방법

[5강 반복문](../../Lecture-Notes/Lec05_Loops/Concepts_Lecture.ko.md)을 따라 작성한 코드이다. 2절은 `for`문과 `range()`를, 3절은 반복으로 합을 누적하는 프로그램과 터틀 그래픽을, 4절은 `while`문을, 5절은 `break`와 `continue`를 다룬다.

```text
Coursework/Lab05_Loops/
├── Lab-Explanation.ko.md          # This document (Korean)
├── Lab-Explanation.md             # This document (English)
├── Lab_ForList.py                 # 2.1 A for statement over a list
├── Lab_ForRangeIndex.py           # 2.2 range() and indices
├── Lab_RangeStep.py               # 2.3 Start, stop, and step
├── Lab_RangeCountdown.py          # 2.4 Counting down
├── Lab_RangeAndListIteration.py   # 2.5 Comparing range() and a list
├── Lab_SumToN.py                  # 3.1 The sum from 1 to n
├── Lab_DigitSum.py                # 3.2 The sum of the digits
├── Lab_TurtleCircles.py           # 3.3 Repeating circles with turtle graphics
├── Lab_PasswordCheck.py           # 4.1 Password check
├── Lab_WhileSumToN.py             # 4.2 A running sum with a while statement
├── Lab_ForToWhile.py              # 4.3 Converting a for statement to a while statement
├── Lab_Break.py                   # 5.1 break
└── Lab_Continue.py                # 5.2 continue
```

*그림 1. 실습 5의 디렉토리 구성*

모든 프로그램은 표준 라이브러리만 쓰므로 파이썬 3에서 그대로 실행된다. `Lab_TurtleCircles.py`는 표준 라이브러리의 `turtle` 모듈로 그래픽 창을 연다. 각 파일의 맨 위에는 파일 이름, 한 줄 설명, 작성자, 작성일을 적은 문서화 문자열(docstring)이 있으며, 이 문서의 코드 블록에서는 그 부분을 생략한다.

```bash
cd Coursework/Lab05_Loops
python3 Lab_ForList.py
```

---

<br>

## 2. for문과 range()

### 2.1 리스트를 순회하는 for문

**코드:** [Lab_ForList.py](Lab_ForList.py)

```python
for i in [1, 2, 3, 4, 5]:
    print("i =", i)
```

- **`for`문의 형태:** `for 변수 in 반복 대상:` 다음 줄에 들여 쓴 블록을 둔다. 반복 대상에서 요소를 하나씩 꺼내 루프 변수 `i`에 대입하고 블록을 한 번 실행하는 일을 요소가 없을 때까지 되풀이한다.
- **반복 횟수:** 리스트의 요소가 5개이므로 블록은 5번 실행되며, `i`는 차례로 1, 2, 3, 4, 5가 된다.
- **출력:** `print()`에 여러 값을 쉼표로 주면 사이에 공백 하나를 넣어 출력하므로 `i = 1`처럼 보인다.

**실행 결과:**

```text
i = 1
i = 2
i = 3
i = 4
i = 5
```

### 2.2 range()와 인덱스

**코드:** [Lab_ForRangeIndex.py](Lab_ForRangeIndex.py)

```python
a = [1, 2, 3, 4, 5]

for i in range(5):
    print("i =", i+1)
    print("i =", a[i])
```

- **`range(5)`:** 0 이상 5 미만의 정수 0, 1, 2, 3, 4를 차례로 만든다. 종료값 5는 포함하지 않으므로 개수가 정확히 5개이다.
- **인덱스로 접근:** 리스트의 인덱스는 0부터 시작하므로 `a[0]`이 1, `a[4]`가 5이다. `i`가 0\~4로 바뀌는 동안 `a[i]`는 리스트의 요소를 처음부터 끝까지 가리킨다.
- **두 출력의 비교:** `i+1`은 인덱스에 1을 더한 값이고 `a[i]`는 그 위치의 요소이다. 리스트가 1부터 5까지의 정수이므로 두 값이 같아 같은 줄이 두 번씩 출력된다.

**실행 결과:**

```text
i = 1
i = 1
i = 2
i = 2
i = 3
i = 3
i = 4
i = 4
i = 5
i = 5
```

### 2.3 시작값, 종료값, 증가값

**코드:** [Lab_RangeStep.py](Lab_RangeStep.py)

```python
for i in range(4):
    print(i)
a="*"*5
print(a)
for j in range(0,4,1): #start at 0, up to 3, step 1
    print(j)
```

- **`range()`의 세 인수:** `range(시작, 끝, 증가)`는 시작값부터 증가값만큼 더해 가며 종료값 직전까지의 정수를 만든다. 인수가 하나이면 시작 0, 증가 1로 보므로 `range(4)`와 `range(0, 4, 1)`은 같은 정수열 0, 1, 2, 3을 만든다.
- **문자열의 반복:** `"*" * 5`는 문자열 `"*"`를 5번 이어 붙인 `"*****"`이다. 곱셈 기호 `*`는 수에서는 곱셈, 문자열과 정수 사이에서는 반복을 뜻한다.

**실행 결과:**

```text
0
1
2
3
*****
0
1
2
3
```

### 2.4 거꾸로 세기

**코드:** [Lab_RangeCountdown.py](Lab_RangeCountdown.py)

```python
for i in range(10, 1, -1):
    print(i)
```

- **음수 증가값:** 증가값이 -1이면 시작값 10에서 1씩 줄여 가며, 종료값 1에 닿기 직전인 2까지 만든다. 종료값은 증가 방향과 관계없이 포함되지 않는다.
- **결과:** 10, 9, 8, 7, 6, 5, 4, 3, 2의 9개가 한 줄에 하나씩 출력된다. 1까지 출력하려면 `range(10, 0, -1)`로 써야 한다.

**실행 결과:**

```text
10
9
8
7
6
5
4
3
2
```

### 2.5 range()와 리스트의 비교

**코드:** [Lab_RangeAndListIteration.py](Lab_RangeAndListIteration.py)

```python
#for i in _____: => _____; range(s, stop, increase), list
#review of what we learned

for i in range(0,10,1):
    print(i)

for j in [0,1,2,3,4,5,6,7,8,9]:
    print(j)

a_list=[]
for i in range(0,10,1):
    a_list.append(i)
```

- **주석:** 첫 줄의 주석은 `for` 다음의 반복 대상 자리에 `range(시작, 끝, 증가)`나 리스트가 올 수 있다는 복습 메모이다.
- **같은 반복의 두 표현:** 첫 번째 `for`문은 `range(0, 10, 1)`로, 두 번째는 0\~9를 직접 적은 리스트로 반복한다. 두 반복 대상이 같은 정수를 같은 순서로 내놓으므로 출력도 같다. 요소가 많거나 규칙적이면 `range()`가 짧고 오류가 적다.
- **`append()`로 리스트 채우기:** 빈 리스트 `a_list`를 만든 뒤 반복마다 `append(i)`로 끝에 요소를 하나씩 더한다. 반복이 끝나면 `a_list`는 `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`가 된다. 이 부분은 출력하지 않으므로 화면에 보이지 않는다.

**실행 결과:** 0부터 9까지의 정수가 한 줄에 하나씩, 두 번 이어서 출력된다(모두 20줄).

---

<br>

## 3. 반복을 이용한 누적과 반복 그리기

### 3.1 1부터 n까지의 합

**코드:** [Lab_SumToN.py](Lab_SumToN.py)

```python wide-ok
n = int(input("정수를 입력하시오: "))

plus = 0
for i in range(1, n+1):
    plus = plus + i  #sum up to the entered value (n)

print(n, "까지의 양의 정수를 모두 더하면", plus, "이다.")
```

- **누적 변수:** 합을 담을 `plus`를 반복 전에 0으로 초기화한다. 0은 덧셈의 항등원이므로 첫 반복 뒤의 `plus`가 정확히 첫 항이 된다.
- **반복 범위:** `range(1, n+1)`은 1부터 `n`까지이다. 종료값을 `n`으로 쓰면 `n`이 빠지므로 1을 더해 준다.
- **누적:** `plus = plus + i`는 지금까지의 합에 이번 `i`를 더해 다시 `plus`에 저장한다. `n`이 4이면 `plus`는 0, 1, 3, 6, 10으로 바뀐다.
- **확인:** 1부터 $n$까지의 합은 $n(n+1)/2$이므로 $n = 10$이면 $10 \times 11 / 2 = 55$이다.

**실행 결과:** 10을 입력한 경우이다.

```text wide-ok
정수를 입력하시오: 10
10 까지의 양의 정수를 모두 더하면 55 이다.
```

> **참고:** `n`에 0이나 음수를 입력하면 `range(1, n+1)`이 빈 범위가 되어 블록이 한 번도 실행되지 않으므로 합은 0으로 출력된다.

### 3.2 각 자리 숫자의 합

**코드:** [Lab_DigitSum.py](Lab_DigitSum.py)

```python wide-ok
num = int(input("네 자리 숫자를 입력하세요: "))

#S1 = num // 1000
#R = num - (1000*S1)
#S2 = R // 100
#R = R - (100*S2)
#S3 = R // 10
#R = R - (10 * S3)
#S4 = R
#nums = S1 + S2 + S3 + S4

nums = 0
for i in [3, 2, 1, 0]:
    S1 = num // (10 ** i)  # digit at the 10^i place
    num -= S1 * (10 ** i)  # subtract that digit so only the lower places remain
    nums += S1

print("각 자리 숫자의 합:", nums)
```

- **문제:** 네 자리 정수를 입력받아 각 자리 숫자의 합을 구한다.
- **자리 숫자 꺼내기:** `//`는 몫만 남기는 정수 나눗셈이다. 네 자리 수를 1000으로 나눈 몫이 천의 자리 숫자이고, 그 자리의 값(숫자 × 1000)을 빼면 아래 세 자리만 남는다. 같은 일을 100, 10, 1에 대해 되풀이한다.
- **주석 처리된 부분:** 위의 주석은 이 과정을 자리마다 한 줄씩 풀어 쓴 형태이다. 반복문은 나누는 수를 `10 ** i`로 바꾸어 가며 같은 두 줄을 네 번 실행하므로 코드가 짧다.
- **복합 대입 연산자:** `num -= x`는 `num = num - x`, `nums += S1`은 `nums = nums + S1`과 같다.

1234를 입력했을 때 반복마다 변수의 값은 다음과 같다.

| `i` | `10 ** i` | `S1 = num // 10**i` | 뺀 뒤의 `num` | `nums` |
|:-----|:-----|:-----|:-----|:-----|
| 3 | 1000 | 1 | 234 | 1 |
| 2 | 100 | 2 | 34 | 3 |
| 1 | 10 | 3 | 4 | 6 |
| 0 | 1 | 4 | 0 | 10 |

*표 1. 1234를 입력했을 때 반복마다의 변수 값*

**실행 결과:** 1234와 9075를 입력한 두 번의 실행이다. $9 + 0 + 7 + 5 = 21$이다.

```text wide-ok
네 자리 숫자를 입력하세요: 1234
각 자리 숫자의 합: 10
```

```text wide-ok
네 자리 숫자를 입력하세요: 9075
각 자리 숫자의 합: 21
```

> **주의:** 이 방법은 입력이 0 이상 9999 이하라고 가정한다. 다섯 자리 수를 입력하면 첫 반복의 몫이 10 이상이 되어 한 자리 숫자가 아닌 값이 더해진다. 자릿수와 관계없이 구하려면 `num % 10`으로 일의 자리를 꺼내고 `num //= 10`으로 지우는 일을 `num`이 0이 될 때까지 되풀이하는 `while`문을 쓴다.

### 3.3 터틀 그래픽으로 원 반복하기

**코드:** [Lab_TurtleCircles.py](Lab_TurtleCircles.py)

```python
import turtle
t = turtle.Turtle()

for count in range(12):
    t.circle(100)
    t.left(360/12)
```

- **터틀 그래픽:** `turtle` 모듈은 화면의 거북이(커서)를 움직여 지나간 자리에 선을 긋는 그래픽 도구이다. `turtle.Turtle()`이 거북이 객체를 만들어 `t`에 저장한다.
- **반복 내용:** `t.circle(100)`은 거북이의 왼쪽에 중심이 있는 반지름 100의 원을 그리고 제자리로 돌아온다. `t.left(360/12)`는 거북이를 왼쪽으로 30도 돌린다. `360/12`는 `/` 연산이므로 실수 30.0이다.
- **결과 그림:** 원 12개가 출발점을 공유하면서 30도씩 돌아간 방향으로 그려지므로, 한 바퀴(12 × 30 = 360도)를 돌아 꽃 모양의 무늬가 완성된다. 루프 변수 `count`는 블록 안에서 쓰지 않고 횟수를 세는 데만 쓰인다.

> **참고:** IDLE에서 실행하면 그리기가 끝난 뒤에도 그래픽 창이 남지만, 터미널에서 `python3`로 실행하면 프로그램이 끝나는 순간 창이 닫힐 수 있다. 창을 유지하려면 마지막 줄에 `turtle.done()`을 둔다.

---

<br>

## 4. while문

### 4.1 암호 확인

**코드:** [Lab_PasswordCheck.py](Lab_PasswordCheck.py)

```python wide-ok
password = ""
while password != "pythonisfun":
    password = input("암호를 입력하시오: ")
print("로그인 성공")
```

- **`while`문:** `while 조건:` 아래의 블록을 조건이 참인 동안 되풀이한다. 블록을 실행하기 전마다 조건을 다시 검사하므로, 반복 횟수를 미리 알 수 없을 때 쓴다.
- **초기값:** `password`를 빈 문자열로 시작하면 첫 검사에서 `"" != "pythonisfun"`이 참이므로 블록이 적어도 한 번 실행되어 입력을 받는다.
- **종료 조건:** 입력이 `pythonisfun`과 같아지는 순간 조건이 거짓이 되어 반복이 끝나고, 블록 밖의 `print()`가 실행된다. 비교는 대소문자를 구분하므로 `PythonIsFun`은 다른 문자열이다.

**실행 결과:** 틀린 암호 세 개를 입력한 뒤 올바른 암호를 입력한 경우이다.

```text wide-ok
암호를 입력하시오: idontknow
암호를 입력하시오: 12345678
암호를 입력하시오: password
암호를 입력하시오: pythonisfun
로그인 성공
```

### 4.2 while문으로 구하는 누적 합

**코드:** [Lab_WhileSumToN.py](Lab_WhileSumToN.py)

```python wide-ok
n = int(input("정수를 입력하시오: "))
Sum = 0

#for i in range(n+1):
#    print(i)
#    Sum += i

i = 0
while (i <= n):
    print(i)
    Sum += i
    print(Sum)
    i += 1
```

- **`for`문과의 대응:** 주석 처리된 `for`문은 0부터 `n`까지 더하는 반복이다. `while`문으로 같은 일을 하려면 루프 변수의 초기화(`i = 0`), 조건(`i <= n`), 변화(`i += 1`)를 직접 써야 한다.
- **출력:** 반복마다 이번에 더할 `i`와 더한 뒤의 누적 합 `Sum`을 차례로 출력하므로 합이 쌓이는 과정을 볼 수 있다. 마지막에 출력된 `Sum`이 0부터 `n`까지의 합이다.
- **변수 이름:** `Sum`은 대문자로 시작하므로 내장 함수 `sum()`과 다른 이름이다. 소문자 `sum`에 값을 대입하면 그 프로그램에서 내장 함수 `sum()`을 쓸 수 없게 된다.

**실행 결과:** 5를 입력한 경우이다. 두 줄씩 `i`와 누적 합이며, 마지막 합 15는 $5 \times 6 / 2$와 같다.

```text wide-ok
정수를 입력하시오: 5
0
0
1
1
2
3
3
6
4
10
5
15
```

> **주의:** 블록에서 `i += 1`을 빠뜨리면 `i`가 계속 0이어서 조건 `i <= n`이 영원히 참이 된다. 이렇게 끝나지 않는 반복을 **무한 루프(infinite loop)** 라고 하며, 실행 중인 프로그램은 Ctrl+C로 멈출 수 있다.

### 4.3 for문을 while문으로 바꾸기

**코드:** [Lab_ForToWhile.py](Lab_ForToWhile.py)

```python
#sum = 0
#for i in range(1,11,1):  <- from 1 while less than 11, step 1 (1~10)
#   sum = sum + i

#rewrite with a while statement

Sum = 0
i = 1
while (i < 11):
    Sum += i
    i+=1
print(Sum)
```

- **바꾸는 방법:** `range(1, 11, 1)`의 시작값 1은 반복 전의 `i = 1`로, 종료값 11은 조건 `i < 11`로, 증가값 1은 블록 끝의 `i += 1`로 옮긴다. 이 대응은 증가값이 양수인 `range()`에 모두 적용된다.
- **결과:** `i`가 1\~10일 때 블록이 실행되어 $1 + 2 + \cdots + 10 = 55$가 출력된다. `i`가 11이 되면 조건이 거짓이 되어 반복이 끝난다.

**실행 결과:**

```text
55
```

---

<br>

## 5. break와 continue

### 5.1 break

**코드:** [Lab_Break.py](Lab_Break.py)

```python
for i in range(10):
    if i == 5: break
    print(i)
print("End of Program")
```

- **`break`:** 실행되는 즉시 자신을 감싼 가장 안쪽 반복문을 끝내고 반복문 다음 문장으로 간다. 남은 반복은 실행하지 않는다.
- **흐름:** `i`가 0\~4일 때는 조건이 거짓이므로 `print(i)`가 실행된다. `i`가 5가 되면 `break`가 실행되어 반복이 끝나므로 5\~9는 출력되지 않고 `End of Program`이 출력된다.
- **한 줄 `if`문:** 블록이 문장 하나뿐이면 `if i == 5: break`처럼 콜론 뒤에 이어 쓸 수 있다.

**실행 결과:**

```text
0
1
2
3
4
End of Program
```

### 5.2 continue

**코드:** [Lab_Continue.py](Lab_Continue.py)

```python
for i in range(10):
    if i == 5: continue  # when i is 5, skip the rest of the body and move on
    print(i)
print("End of Program")
```

- **`continue`:** 실행되는 즉시 블록의 나머지 문장을 건너뛰고 다음 반복으로 간다. 반복 자체는 끝나지 않는다.
- **흐름:** `i`가 5일 때만 `print(i)`를 건너뛰므로 5를 뺀 0\~9가 출력된다. `for`문에서는 `continue` 뒤에도 루프 변수가 다음 값으로 넘어가므로 무한 루프가 생기지 않는다.

**실행 결과:**

```text
0
1
2
3
4
6
7
8
9
End of Program
```

> **주의:** `while`문에서 루프 변수를 늘리는 문장보다 앞에서 `continue`를 실행하면, 변수가 바뀌지 않은 채 조건을 다시 검사하므로 무한 루프가 될 수 있다. `while`문에서는 `continue` 전에 루프 변수를 바꾸어야 한다.

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| `for`문 | 반복 대상에서 요소를 하나씩 꺼내 루프 변수에 대입하고 블록을 실행하는 일을 요소가 없을 때까지 되풀이한다. |
| `range(시작, 끝, 증가)` | 시작값부터 증가값씩 바뀌며 종료값 직전까지의 정수를 만들고, 인수가 하나이면 시작 0, 증가 1이다. |
| 음수 증가값 | 증가값이 음수이면 큰 수에서 작은 수로 세며, 이때도 종료값은 포함하지 않는다. |
| 누적 | 누적 변수를 반복 전에 0으로 초기화하고 블록에서 `+=`로 값을 더한다. |
| 자리 숫자 분리 | `//`로 그 자리의 숫자를 얻고 그 자리의 값을 빼거나 `%`로 나머지를 남겨 다음 자리로 간다. |
| `while`문 | 조건이 참인 동안 블록을 되풀이하며, 루프 변수를 바꾸지 않으면 무한 루프가 된다. |
| `for`문의 `while`문 변환 | 시작값은 반복 전 초기화로, 종료값은 조건으로, 증가값은 블록 끝의 변화로 옮긴다. |
| `break`와 `continue` | `break`는 반복을 끝내고, `continue`는 이번 반복의 나머지를 건너뛰고 다음 반복으로 간다. |

---

<br>

## 점검 문제

1. **range()의 요소:** `range(2, 11, 3)`과 `range(5, 0, -2)`가 만드는 정수를 모두 쓰라.

   <details>
   <summary>정답</summary>

   `range(2, 11, 3)`은 2, 5, 8이다. 다음 값 11은 종료값이므로 포함되지 않는다. `range(5, 0, -2)`는 5, 3, 1이며, 다음 값 -1은 종료값 0을 지나므로 포함되지 않는다.

   </details>

2. **누적 합의 추적:** `Lab_SumToN.py`에 4를 입력하면 반복마다 `plus`의 값은 어떻게 바뀌는가?

   <details>
   <summary>정답</summary>

   `i`가 1, 2, 3, 4일 때 `plus`는 차례로 1, 3, 6, 10이 되며, 마지막에 `4 까지의 양의 정수를 모두 더하면 10 이다.`가 출력된다. $4 \times 5 / 2 = 10$과 같다.

   </details>

3. **자리 숫자의 합:** `Lab_DigitSum.py`에 2024를 입력했을 때 반복마다의 `S1`과 마지막 출력을 쓰라.

   <details>
   <summary>정답</summary>

   `S1`은 2024 // 1000 = 2, 24 // 100 = 0, 24 // 10 = 2, 4 // 1 = 4이고, 합은 $2 + 0 + 2 + 4 = 8$이므로 `각 자리 숫자의 합: 8`이 출력된다.

   </details>

4. **while문으로 바꾸기:** 다음 `for`문과 같은 일을 하는 `while`문을 쓰라.

   ```python
   for k in range(10, 0, -2):
       print(k)
   ```

   <details>
   <summary>정답</summary>

   `k = 10`으로 초기화하고 `while k > 0:` 아래에 `print(k)`와 `k -= 2`를 둔다. 증가값이 음수이므로 조건은 `k > 0`이며, 10, 8, 6, 4, 2가 출력된다.

   </details>

5. **break와 continue:** `Lab_Break.py`의 `break`를 `continue`로 바꾸면 출력은 어떻게 바뀌는가?

   <details>
   <summary>정답</summary>

   `continue`는 반복을 끝내지 않고 `i`가 5일 때의 `print(i)`만 건너뛰므로 0, 1, 2, 3, 4, 6, 7, 8, 9와 `End of Program`이 출력된다. `Lab_Continue.py`의 출력과 같다.

   </details>
