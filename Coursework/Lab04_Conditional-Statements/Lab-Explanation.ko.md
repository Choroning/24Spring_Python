# 실습 4 해설 — 조건문

[레포지토리 안내](../../README.ko.md) | [English](Lab-Explanation.md) | [한국어](Lab-Explanation.ko.md)

> **최종 수정일:** 2026-11-27

> **학습 목표:**
> 1. `if-else`문으로 조건식의 참과 거짓에 따라 두 블록 중 하나를 실행할 수 있다
> 2. `and`, `or` 논리 연산자로 여러 조건을 하나의 조건식으로 묶을 수 있다
> 3. 논리 연산자로 묶은 조건을 같은 동작의 중첩 `if`문으로 바꾸어 쓸 수 있다
> 4. `if-elif-else`문으로 세 가지 이상의 경우를 나눌 수 있다
> 5. `random` 모듈로 만든 난수를 조건식의 비교 대상으로 쓸 수 있다

---

## 목차

- [1. 실습 구성과 실행 방법](#1-실습-구성과-실행-방법)
- [2. if-else문](#2-if-else문)
  - [2.1 합격 판별](#21-합격-판별)
  - [2.2 블록 안의 여러 문장](#22-블록-안의-여러-문장)
- [3. 여러 조건의 결합](#3-여러-조건의-결합)
  - [3.1 and로 묶은 두 조건](#31-and로-묶은-두-조건)
  - [3.2 기준값 변수와 중첩 if문](#32-기준값-변수와-중첩-if문)
  - [3.3 과락 판별](#33-과락-판별)
- [4. 난수와 조건문](#4-난수와-조건문)
  - [4.1 동전 던지기 게임](#41-동전-던지기-게임)
  - [4.2 숫자 맞히기](#42-숫자-맞히기)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 실습 구성과 실행 방법

[4강 조건문](../../Lecture-Notes/Lec04_Conditional-Statements/Concepts_Lecture.ko.md)을 따라 작성한 코드이다. 2절은 `if-else`문의 기본 형태를, 3절은 `and`, `or`로 여러 조건을 묶는 방법과 중첩 `if`문을, 4절은 `random` 모듈의 난수와 비교하는 조건문을 다룬다.

```text
Coursework/Lab04_Conditional-Statements/
├── Lab-Explanation.ko.md     # This document (Korean)
├── Lab-Explanation.md        # This document (English)
├── Lab_PassFail.py           # 2.1 Pass or fail
├── Lab_Scholarship.py        # 2.2 Several statements in a block
├── Lab_AgeHeightCheck.py     # 3.1 Two conditions joined by and
├── Lab_NestedCondition.py    # 3.2 Threshold variables and nested if
├── Lab_SubjectCutoff.py      # 3.3 Subject cutoff check
├── Lab_CoinToss.py           # 4.1 Coin toss game
└── Lab_NumberGuess.py        # 4.2 Number guessing
```

*그림 1. 실습 4의 디렉토리 구성*

모든 프로그램은 표준 라이브러리만 쓰므로 파이썬 3에서 그대로 실행된다. 각 파일의 맨 위에는 파일 이름, 한 줄 설명, 작성자, 작성일을 적은 문서화 문자열(docstring)이 있으며, 이 문서의 코드 블록에서는 그 부분을 생략한다.

```bash
cd Coursework/Lab04_Conditional-Statements
python3 Lab_PassFail.py
```

---

<br>

## 2. if-else문

### 2.1 합격 판별

**코드:** [Lab_PassFail.py](Lab_PassFail.py)

```python wide-ok
score = float(input("점수를 입력하세요: "))

if score >= 60 :
    print("합격입니다.")

# if (score >= 60) :
# parentheses may be added

else :
    print("불합격입니다.")
```

- **입력:** `input()`은 사용자가 입력한 내용을 항상 문자열로 돌려준다. 점수를 크기로 비교하려면 수로 바꾸어야 하므로 `float()`로 실수로 변환하여 `score`에 저장한다. `75.5`처럼 소수점이 있는 점수도 받을 수 있다.
- **조건식:** `score >= 60`은 비교 연산자 `>=`의 결과로 `True` 또는 `False`가 되는 조건식이다. 참이면 `if` 아래의 블록이, 거짓이면 `else` 아래의 블록이 실행된다.
- **블록:** 콜론(`:`) 다음 줄부터 같은 깊이로 들여 쓴 문장들이 하나의 블록이다. 파이썬은 중괄호 대신 들여쓰기로 블록을 구분한다.
- **주석의 위치:** `if` 블록과 `else` 사이의 빈 줄과 주석은 실행에 영향을 주지 않으므로 `else`는 여전히 앞의 `if`와 짝을 이룬다. 주석은 조건식을 `(score >= 60)`처럼 괄호로 감싸도 된다는 사실을 적어 둔 것이다.

**실행 결과:** 75와 45를 입력한 두 번의 실행이다. 60을 입력하면 `>=`이므로 합격으로 판별된다.

```text wide-ok
점수를 입력하세요: 75
합격입니다.
```

```text wide-ok
점수를 입력하세요: 45
불합격입니다.
```

> **주의:** `abc`처럼 수로 바꿀 수 없는 문자열을 입력하면 `float()`가 `ValueError`를 일으키고 프로그램이 멈춘다. 입력 오류를 처리하는 예외 처리는 이 실습의 범위 밖이다.

### 2.2 블록 안의 여러 문장

**코드:** [Lab_Scholarship.py](Lab_Scholarship.py)

```python wide-ok
score = float(input("점수를 입력하세요."))

if score > 90 :
    print("합격입니다.")
    print("장학금도 받을 수 있습니다.")

else :
    print("에휴")
```

- **여러 문장의 블록:** `if` 블록에 들여쓰기가 같은 `print()` 두 개가 있으므로 조건이 참이면 두 문장이 차례로 실행된다. 들여쓰기가 다른 문장은 블록에 속하지 않는다.
- **경계값:** 조건이 `score > 90`이므로 90점은 거짓이 되어 `else` 블록으로 간다. 90점부터 장학금 대상으로 하려면 `>=`를 써야 한다.
- **프롬프트:** 프롬프트 문자열이 마침표로 끝나고 공백이 없으므로 입력한 값이 마침표 바로 뒤에 붙어 보인다.

**실행 결과:** 95와 80을 입력한 두 번의 실행이다.

```text wide-ok
점수를 입력하세요.95
합격입니다.
장학금도 받을 수 있습니다.
```

```text wide-ok
점수를 입력하세요.80
에휴
```

---

<br>

## 3. 여러 조건의 결합

### 3.1 and로 묶은 두 조건

**코드:** [Lab_AgeHeightCheck.py](Lab_AgeHeightCheck.py)

```python
a = int(input("a: "))
h = float(input("h: "))

if a  >= 10 and h >= 165 :
    print("ok")

else :
    print("no")

# put 10 and 165 in variables and substitute them in the if statement
# an if statement can be nested inside another if statement
#   -> structure: if( if( ~ ) else( ~ ) ) else ( ~ )
```

- **입력:** 나이 `a`는 `int()`로 정수로, 키 `h`는 `float()`로 실수로 바꾼다.
- **`and` 연산자:** `a >= 10 and h >= 165`는 두 비교가 모두 참일 때만 참이다. 비교 연산자가 논리 연산자보다 먼저 계산되므로 괄호 없이 `(a >= 10) and (h >= 165)`와 같은 뜻이 된다.
- **단락 평가(short-circuit evaluation):** `and`는 왼쪽이 거짓이면 결과가 이미 거짓으로 정해지므로 오른쪽 비교를 계산하지 않는다.
- **주석:** 끝의 주석은 기준값 10과 165를 변수에 담는 방법과 `if`문 안에 다시 `if`문을 두는 중첩 구조를 적어 둔 것이며, 3.2절의 프로그램이 이 두 가지를 구현한다.

**실행 결과:** 나이 12와 키 170을 입력하면 두 조건이 모두 참이고, 나이 9를 입력하면 첫 조건이 거짓이다.

```text
a: 12
h: 170
ok
```

```text
a: 9
h: 170
no
```

### 3.2 기준값 변수와 중첩 if문

**코드:** [Lab_NestedCondition.py](Lab_NestedCondition.py)

```python
a=int(input("a:"))
a_th=10
h=float(input("h"))
h_th=165

if ((a>=a_th) and (h>=h_th)) :
    print("ok")
else :
    print("no")

if (a>=a_th) :
    if (h>=h_th) :
        print("ok")
    else :
        print("no")
else :
    print("no")
```

- **기준값 변수:** 기준값을 `a_th`, `h_th`에 담아 두면 기준이 바뀔 때 대입문 한 곳만 고치면 된다. 이름의 `th`는 문턱값(threshold)을 뜻한다.
- **첫 번째 `if`:** 3.1절과 같은 `and` 조건이며, 각 비교를 괄호로 감싸 계산 순서를 드러냈다.
- **두 번째 `if`(중첩 `if`문):** 바깥 `if`가 나이를, 안쪽 `if`가 키를 검사한다. 안쪽 `if`는 바깥 조건이 참일 때만 실행되므로 `ok`는 두 조건이 모두 참일 때만 출력된다. 바깥 조건이 거짓이면 바깥 `else`가, 바깥은 참이고 안쪽이 거짓이면 안쪽 `else`가 `no`를 출력한다.
- **두 구조의 관계:** 두 `if`문은 모든 입력에서 같은 결과를 내므로 실행할 때마다 같은 단어가 두 번 출력된다. `and` 한 줄은 간결하고, 중첩 구조는 어느 조건에서 탈락했는지에 따라 다른 처리를 넣기 쉽다.

**실행 결과:** 나이 12와 키 170, 나이 12와 키 150을 입력한 두 번의 실행이다. 두 번째 프롬프트 `h`에는 콜론과 공백이 없으므로 입력값이 바로 뒤에 붙는다.

```text
a:12
h170
ok
ok
```

```text
a:12
h150
no
no
```

### 3.3 과락 판별

**코드:** [Lab_SubjectCutoff.py](Lab_SubjectCutoff.py)

```python wide-ok
kor = int(input("국어 점수: "))
eng = int(input("영어 점수: "))
his = int(input("한국사 점수: "))
se1 = int(input("선택과목1 점수: "))
se2 = int(input("선택과목2 점수: "))
ave = (kor + eng + his + se1 + se2) / 5

if (kor < 40 or eng < 40 or his < 40 or se1 < 40 or se2 < 40):  #the condition can be inverted and written with and instead
   print("과락")
else:
   print("과락 아님")
print("평균 점수: %f" %ave)

#or each int(input(~)) can be checked with its own if statement

#if (kor < 40):
#    print("과락")
#else:
#    if (eng < 40):
#        print("과락")
#    else:
#        if (his < 40):
#            print("과락")
#        else:
#            if (se1 < 40):
#                print("과락")
#            else:
#                if (se2 < 40):
#                    print("과락")
#                else:
#                    print("과락 아님")
#print("평균 점수: %f" %ave)
```

- **문제:** 다섯 과목의 점수를 입력받아 한 과목이라도 40점 미만이면 과락, 그렇지 않으면 과락이 아니라고 판별하고, 다섯 과목의 평균을 출력한다.
- **`or` 연산자:** `or`로 이은 다섯 비교 중 하나라도 참이면 전체가 참이다. 왼쪽부터 계산하다가 참인 비교를 만나면 나머지는 계산하지 않는다.
- **`and`로 바꾸기:** 주석의 말처럼 조건을 뒤집어 `kor >= 40 and eng >= 40 and his >= 40 and se1 >= 40 and se2 >= 40`이 참이면 과락 아님으로 판별해도 된다. 드모르간의 법칙에 따라 `not (A or B)`는 `(not A) and (not B)`와 같고, `x < 40`의 부정은 `x >= 40`이기 때문이다.
- **평균:** `/`는 정수끼리 나누어도 실수를 돌려주므로 `ave`는 실수이다. 형식 지정자 `%f`는 소수점 아래 여섯 자리까지 출력한다.
- **주석 처리된 중첩 구조:** 아래의 주석은 같은 판별을 과목마다 중첩 `if`문으로 쓴 형태이다. 결과는 같지만 과목이 늘어날수록 들여쓰기가 깊어지므로 `or` 한 줄이 읽기 쉽다.

**실행 결과:** 첫 실행은 모든 과목이 40점 이상인 경우이고, 둘째 실행은 영어가 35점인 경우이다.

```text wide-ok
국어 점수: 50
영어 점수: 60
한국사 점수: 70
선택과목1 점수: 58
선택과목2 점수: 63
과락 아님
평균 점수: 60.200000
```

```text wide-ok
국어 점수: 50
영어 점수: 35
한국사 점수: 70
선택과목1 점수: 58
선택과목2 점수: 63
과락
평균 점수: 55.200000
```

첫 실행의 평균은 $(50 + 60 + 70 + 58 + 63) / 5 = 301 / 5 = 60.2$이고, 둘째 실행은 $(50 + 35 + 70 + 58 + 63) / 5 = 276 / 5 = 55.2$이다.

---

<br>

## 4. 난수와 조건문

### 4.1 동전 던지기 게임

**코드:** [Lab_CoinToss.py](Lab_CoinToss.py)

```python wide-ok
import random

print("동전 던지기 게임을 시작합니다.")
coin = random.randrange(2)

answer = int(input("나온 숫자는 0과 1 중 무엇일까요?"))

if answer == coin :
             print("맞았습니다.")
else :
    print("틀렸습니다.")

print("게임이 종료되었습니다.")
```

- **`random` 모듈:** `import random`으로 난수 함수를 담은 표준 모듈을 불러온다. `random.randrange(2)`는 0 이상 2 미만의 정수, 곧 0과 1 중 하나를 같은 확률로 돌려준다. 0과 1을 동전의 두 면으로 본다.
- **비교:** 입력을 `int()`로 정수로 바꾼 뒤 `==`로 `coin`과 비교한다. 문자열 `"1"`과 정수 `1`은 같지 않으므로 변환하지 않으면 항상 틀렸다고 판별된다.
- **들여쓰기의 깊이:** `if` 블록의 `print()`는 13칸, `else` 블록의 `print()`는 4칸 들여 썼다. 한 블록 안의 문장끼리만 들여쓰기가 같으면 되므로 두 블록의 깊이가 달라도 문법 오류가 아니다. 다만 읽기 쉽도록 한 단계의 들여쓰기를 4칸으로 통일하는 것이 일반적이다.
- **마지막 `print()`:** 들여 쓰지 않았으므로 `if-else`문 밖의 문장이며, 판별 결과와 관계없이 실행된다.

**실행 결과:** 1을 입력했을 때의 예이다. `coin`이 1이었으면 첫 번째 결과가, 0이었으면 두 번째 결과가 나온다.

```text wide-ok
동전 던지기 게임을 시작합니다.
나온 숫자는 0과 1 중 무엇일까요?1
맞았습니다.
게임이 종료되었습니다.
```

```text wide-ok
동전 던지기 게임을 시작합니다.
나온 숫자는 0과 1 중 무엇일까요?1
틀렸습니다.
게임이 종료되었습니다.
```

### 4.2 숫자 맞히기

**코드:** [Lab_NumberGuess.py](Lab_NumberGuess.py)

```python wide-ok
import random
val = random.randint(1,10)
guess = int(input("정수를 입력하시오(0~10): "))

if guess > val:  #parentheses around the condition are optional
    print("입력한 값보다 작습니다.")
elif guess < val:
    print("입력한 값보다 큽니다.")
else:
    print("정답입니다.")
#print("답은" + str(val) + "입니다.")
#print("답은 %s입니다." %val)
print("답은 %d입니다." %val)
```

- **`random.randint(a, b)`:** `a` 이상 `b` 이하의 정수를 돌려준다. `randrange()`와 달리 끝값 `b`를 포함하므로 `val`은 1\~10 중 하나이다. 프롬프트에는 0\~10이라고 적혀 있지만 0은 정답이 될 수 없다.
- **`if-elif-else`:** 조건을 위에서부터 차례로 검사하여 처음으로 참인 블록 하나만 실행한다. 입력이 정답보다 크면 정답이 입력값보다 작다는 뜻의 `입력한 값보다 작습니다.`를, 작으면 `입력한 값보다 큽니다.`를 출력하며, 두 조건이 모두 거짓이면 `guess == val`이므로 `else`에서 정답으로 판별한다.
- **정답 출력:** 마지막 줄은 판별과 관계없이 정답을 알려 준다. 주석 처리된 두 줄은 같은 문장을 문자열 접합(`+`와 `str()`)과 `%s` 형식 지정자로 만드는 방법이며, `%d`는 정수를 10진수로 넣는 형식 지정자이다.

**실행 결과:** 5를 입력하고 `val`이 7이었을 때의 예이다.

```text wide-ok
정수를 입력하시오(0~10): 5
입력한 값보다 큽니다.
답은 7입니다.
```

> **참고:** 이 프로그램은 한 번만 비교하고 끝난다. 정답을 맞힐 때까지 다시 묻게 하려면 5강의 `while`문으로 입력과 비교를 감싸야 한다.

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| `if-else`문 | 조건식이 참이면 `if` 블록을, 거짓이면 `else` 블록을 실행하며, 블록은 콜론 다음 줄부터 같은 깊이로 들여 쓴 문장들이다. |
| 입력의 형 변환 | `input()`은 문자열을 돌려주므로 수로 비교하려면 `int()`나 `float()`로 변환한다. |
| 경계값 | `>`와 `>=`는 경계값 자체를 포함하는지가 다르므로 기준값을 넣어 결과를 확인한다. |
| `and`와 `or` | `and`는 모든 조건이 참일 때, `or`는 하나라도 참일 때 참이며, 결과가 정해지면 나머지 조건을 계산하지 않는다. |
| 중첩 `if`문 | `and`로 묶은 조건은 바깥 `if`와 안쪽 `if`로 나누어 쓸 수 있으며, 탈락한 조건마다 다른 처리를 넣기 쉽다. |
| `if-elif-else`문 | 조건을 위에서부터 검사하여 처음으로 참인 블록 하나만 실행하고, 모두 거짓이면 `else` 블록을 실행한다. |
| 난수 | `random.randrange(n)`은 0\~n-1, `random.randint(a, b)`는 a\~b의 정수를 돌려준다. |

---

<br>

## 점검 문제

1. **경계값:** `Lab_Scholarship.py`에 90을 입력하면 어떤 결과가 출력되는가? 90점도 장학금 대상으로 하려면 무엇을 바꾸어야 하는가?

   <details>
   <summary>정답</summary>

   조건 `score > 90`에서 90은 거짓이므로 `else` 블록이 실행되어 `에휴`가 출력된다. 조건을 `score >= 90`으로 바꾸면 90점에서도 `합격입니다.`와 `장학금도 받을 수 있습니다.`가 출력된다.

   </details>

2. **중첩 if문 바꾸기:** 다음 조건문을 `and`를 쓴 `if-else`문 하나로 바꾸어 쓰라.

   ```python wide-ok
   if x > 0:
       if y > 0:
           print("1사분면")
       else:
           print("아님")
   else:
       print("아님")
   ```

   <details>
   <summary>정답</summary>

   `if x > 0 and y > 0:` 아래에 `print("1사분면")`을, `else:` 아래에 `print("아님")`을 둔다. 바깥과 안쪽 조건이 모두 참일 때만 `1사분면`이 출력되고 나머지 경우는 모두 `아님`이므로 두 조건을 `and`로 묶은 것과 같다.

   </details>

3. **드모르간의 법칙:** `Lab_SubjectCutoff.py`의 조건을 `and`로 바꾸어 "과락 아님"을 판별하는 조건식을 쓰라.

   <details>
   <summary>정답</summary>

   `kor >= 40 and eng >= 40 and his >= 40 and se1 >= 40 and se2 >= 40`이다. 이 식이 참이면 `과락 아님`을, 거짓이면 `과락`을 출력한다. 각 비교를 부정하고 `or`를 `and`로 바꾼 것이다.

   </details>

4. **난수의 범위:** `random.randrange(2)`와 `random.randint(1, 10)`이 돌려줄 수 있는 값을 모두 쓰라.

   <details>
   <summary>정답</summary>

   `random.randrange(2)`는 끝값 2를 포함하지 않으므로 0과 1이다. `random.randint(1, 10)`은 끝값을 포함하므로 1, 2, 3, 4, 5, 6, 7, 8, 9, 10이다.

   </details>

5. **elif의 순서:** `Lab_NumberGuess.py`에서 `val`이 3이고 4를 입력하면 어느 블록이 실행되는가? `elif`를 `if`로 바꾸면 결과가 달라지는가?

   <details>
   <summary>정답</summary>

   `4 > 3`이 참이므로 첫 블록이 실행되어 `입력한 값보다 작습니다.`가 출력되고 나머지 조건은 검사하지 않는다. `elif`를 `if`로 바꾸면 `if`문과 `if-else`문이 따로 검사되므로, 둘째 `if`의 조건 `4 < 3`이 거짓이 되어 그 `else` 블록의 `정답입니다.`도 함께 출력된다.

   </details>
