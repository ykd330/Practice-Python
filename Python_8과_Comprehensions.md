# 8과 Comprehensions

## 목차
- [8과 Comprehensions](#8과-comprehensions)
  - [목차](#목차)
  - [1. 연산 우선 순위](#1-연산-우선-순위)
  - [2. 비교(Comparison) 연산자와 조건식](#2-비교comparison-연산자와-조건식)
    - [예제 1 : 비교 연산자(상등, 대소, 객체, item비교) 결과는 True 또는 False 이다](#예제-1--비교-연산자상등-대소-객체-item비교-결과는-true-또는-false-이다)
  - [3. 논리 연산자](#3-논리-연산자)
  - [4. all 함수와 any 함수](#4-all-함수와-any-함수)
    - [예제 3 : 다음 코드의 실행 결과를 예측하라](#예제-3--다음-코드의-실행-결과를-예측하라)
  - [5. Generator Expression](#5-generator-expression)
    - [예제 4 : 다음 코드의 결과를 예측하고 generator 식의 동작을 이해하라](#예제-4--다음-코드의-결과를-예측하고-generator-식의-동작을-이해하라)
  - [6. Generator 식에 filter 기능 추가](#6-generator-식에-filter-기능-추가)
    - [예제 5 : 다음 필터 기능이 추가된 generator 식의 동작을 이해하라](#예제-5--다음-필터-기능이-추가된-generator-식의-동작을-이해하라)
    - [예제 6 : Generator로 여러 정수 한 줄에 입력 받기](#예제-6--generator로-여러-정수-한-줄에-입력-받기)
  - [7. 다수의 생성식이 사용된 Generator 식](#7-다수의-생성식이-사용된-generator-식)
    - [예제 9 : 2개의 생성식을 이용한 다음 코드의 동작을 이해하라](#예제-9--2개의-생성식을-이용한-다음-코드의-동작을-이해하라)
    - [예제 10 : 2차원 튜플을 1차원 튜플로 만드는 다음 코드를 분석하라](#예제-10--2차원-튜플을-1차원-튜플로-만드는-다음-코드를-분석하라)
  - [8. Comprehensions](#8-comprehensions)
    - [예제 11 : 다음 Comprehension으로 설계한 container들을 분석하라](#예제-11--다음-comprehension으로-설계한-container들을-분석하라)
  - [9. Comprehension을 이용한 다차원 List 생성](#9-comprehension을-이용한-다차원-list-생성)
    - [예제 14 : \* 연산으로 다차원 List를 생성한 다음 코드의 문제점을 분석하라](#예제-14---연산으로-다차원-list를-생성한-다음-코드의-문제점을-분석하라)
    - [예제 15 : Comprehension으로 다차원 List를 생성한 다음 코드를 분석하라](#예제-15--comprehension으로-다차원-list를-생성한-다음-코드를-분석하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX2\] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라](#실습ex2-1-입력-받은-수가-3-또는-7의-배수인지-판별하는-코드를-설계하라)
    - [실습\[EX7\] 2. tuple에 저장된 각 item을 제곱하여 리스트로 저장하는 코드 설계](#실습ex7-2-tuple에-저장된-각-item을-제곱하여-리스트로-저장하는-코드-설계)
    - [실습\[EX8\] 3. 'a'로 시작하는 단어의 앞 글자 'a'를 '\*'로 변환하는 코드를 설계하라](#실습ex8-3-a로-시작하는-단어의-앞-글자-a를-로-변환하는-코드를-설계하라)
    - [실습\[EX12\] 4. 최대 10개의 귤 중에서 크기가 큰 귤만 판매하고자 한다.](#실습ex12-4-최대-10개의-귤-중에서-크기가-큰-귤만-판매하고자-한다)
    - [실습\[EX13\] 5. 위 예제\[EX12\]에서 선별된 귤의 값을 모두 2배로 하는 코드를 설계하라](#실습ex13-5-위-예제ex12에서-선별된-귤의-값을-모두-2배로-하는-코드를-설계하라)


## 1. 연산 우선 순위
[1과. 연산 우선 순위 정리 참고](https://github.com/ykd330/Practice-Python/blob/main/Python_1%EA%B3%BC_%EA%B8%B0%EB%B3%B8_%EC%83%81%EC%88%98%2C%EB%B3%80%EC%88%98%2C%EC%97%B0%EC%82%B0%EC%9E%90%EC%99%80_%EC%9E%85%EC%B6%9C%EB%A0%A5.md#6-%EC%97%B0%EC%82%B0-%EC%A2%85%EB%A5%98-%EB%B0%8F-%EC%9A%B0%EC%84%A0-%EC%88%9C%EC%9C%84)

## 2. 비교(Comparison) 연산자와 조건식

### 예제 1 : 비교 연산자(상등, 대소, 객체, item비교) 결과는 True 또는 False 이다
> Source Code
```py
a, b = 10, 10
print(a == b, a != b, a < b, a > b, a <= b, a >= b)
print(0 <= a <10, 0 <= b <= 10)

a, b, c = 'kim', 'kim', 'kj'
print(a == b, a != b, a < c, a > c, a <= b, a >= b)

x, y = 'YES' if a == b else 'NO', 1 if a > c else -1
print(x, y)

a = [1,2,3]
print(3 in a, 2 not in a)

a, b = [1,2,3], [1,2,3]
c = a
print(a is b, a is not c, a[1] is b[1], a[1] is c[1])
```
> 코드 흐름 분석
* `a, b`에 `10`을 할당한 뒤 상등/대소 비교와 연쇄 비교(`0 <= a < 10`, `0 <= b <= 10`)를 수행해 `a == 10`이므로 첫 연쇄 비교는 `False`, 두 번째는 `True`가 출력됩니다.
* 문자열 `'kim'`, `'kim'`, `'kj'`를 비교한 뒤 조건식(`값1 if 조건 else 값2`)으로 `x`는 `'YES'`, `y`는 `-1`을 계산해 출력합니다.
* 리스트 `a = [1, 2, 3]`에서 `3 in a`(`True`), `2 not in a`(`False`)로 멤버십을 검사합니다.
* 새로 생성된 두 리스트 `a`, `b`는 서로 다른 객체이므로 `a is b`는 `False`, 동일 참조 `c = a`이므로 `a is not c`는 `False`가 되며, 내부 정수 요소(`2`)는 객체 재사용으로 `is`가 `True`입니다.

> 실행 결과
```
True False False False True True
False True
True False True False True True
YES -1
True False
False False True True
```

## 3. 논리 연산자
* 논리 연산자는 참과 거짓을 판단하는 연산자이다.

<table>
    <thead>
        <tr align="center">
            <th>연산</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">not x</td>
            <td>x가 거짓이면 True, 참이면 False를 결과로 취한다</td>
        </tr>
        <tr>
            <td align="center">x and y</td>
            <td>x가 거짓이면 x 계산값, 참이면 y 계산값을 결과로 취한다.<br>모두 참이면 참</td>
        </tr>
        <tr>
            <td align="center">x or y</td>
            <td>x가 참이면 x 계산값, 거짓이면 y 계산값을 결과로 취한다.<br>모두 거짓이면 거짓</td>
        </tr>
    </tbody>
</table>

* 참, 거짓 판단 : 0, 0.0, False, None, 빈 container들( (), [], '', "" 등 )은 거짓


## 4. all 함수와 any 함수
* built-in 함수인 all과 any 함수는 피연산자로 iterable type을 받는다.

<table>
    <thead>
        <tr>
            <th>함수</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>all(it)</td>
            <td>
                iterable it의 모든 item들이 다 True이면 True 아니면 False 반환
                <br>Item들을 순서대로 탐색하면서 처음 False가 나오면 바로 False를 반환
                <br>Item이 0개 일 경우 True를 반환 -> False로 인식할 item이 없으므로 True
            </td>
        </tr>
        <tr>
            <td>any(it)</td>
            <td>
                iterable it의 item 중 하나라도 참이면 True, 모두 거짓이면 False 반환<br>
                Item들을 순서대로 탐색하면서 처음 True가 나오면 바로 True를 반환<br>
                Item이 0개 일 경우 False를 반환 -> True로 인식할 item이 없으므로 False
            </td>
        </tr>
    </tbody>
</table>

### 예제 3 : 다음 코드의 실행 결과를 예측하라
> Source Code
```py
print(all([True, 1, -1, 1.0, 'str']))
print(all({True, None, -1, 1.0, 'str'}))
print(any([None, True, 0, 0.0, '']))
print(any((False, None, 0, 0.0, '')))
```
> 코드 흐름 분석
* 첫 번째 `all`: 리스트의 모든 원소가 Truthy하므로 `True`를 반환합니다.
* 두 번째 `all`: 집합에 `None`(Falsy)이 포함되어 있으므로 `False`를 반환합니다.
* 첫 번째 `any`: 리스트에 `True`가 존재하므로 단락 평가로 `True`를 반환합니다.
* 두 번째 `any`: 튜플의 모든 원소가 Falsy(`False`, `None`, `0`, `0.0`, `''`)하므로 `False`를 반환합니다.

> 실행 결과
```
True
False
True
False
```

## 5. Generator Expression
* range보다 더 규칙이 복잡한 자료들을 뽑아내기 위한 함수
  * Generator 식 : (expression for target in iterable)
  * expression : 활용식 - 규칙적인 결과를 내기 위한 식
  * target : iterable item을 순서대로 전달받아 저장
* map의 기능을 모두 구현 가능하다
* 편리한 기능이 많다.
* Generator Expression은 **연산의 결과**가 생성되므로 Expression 자리에선 연산의 결과물이 나와야 한다.

### 예제 4 : 다음 코드의 결과를 예측하고 generator 식의 동작을 이해하라
> Source Code
```py
t = (1,-3,7,-2,8)

a = (x for x in t)
print(type(a))
print(*a)
print(*a) # <- a의 item은 소진되었으므로 출력 x

b = (x * x for x in t)
print(*b)

c = (abs(x) for x in t)
print(*c)

d = (print(x) for x in t) # 함수의 return 값이 d에 저장
print(*d) # <- d의 값 출력됨
```
> 코드 흐름 분석
* 튜플 `t`로부터 제너레이터 객체 `a`를 생성하고 타입(`<class 'generator'>`)을 출력합니다.
* 첫 번째 `print(*a)`에서 이터레이터가 끝까지 소모되므로, 두 번째 `print(*a)`는 빈 줄만 출력됩니다.
* `b`와 `c`는 각각 제곱과 절댓값을 지연 평가(lazy evaluation)로 생성하며 언패킹 시점에 출력됩니다.
* `d`는 각 요소마다 `print(x)`를 실행하고 그 반환값 `None`을 생성하므로, `t`의 값이 먼저 출력된 뒤 `None` 5개가 한 줄에 출력됩니다.

> 실행 결과
```
<class 'generator'>
1 -3 7 -2 8

1 9 49 4 64
1 3 7 2 8
1
-3
7
-2
8
None None None None None
```

## 6. Generator 식에 filter 기능 추가
 * Generator 식의 filter 기능으로 조건에 맞는 item들을 추출할 수 있다.
   * generator식 : expression for target in iterable if expression if ...


### 예제 5 : 다음 필터 기능이 추가된 generator 식의 동작을 이해하라
> Source Code
```py
t = (1,-3,7,-2,8,9)

a = (x for x in t if x > 0)
print(*a)

b = (x * x for x in t if x > 0 and x % 3)
print(*b)

c = (x * x for x in t if x > 0 if x % 3)
print(*c)
```
> 코드 흐름 분석
* `a`: `t`에서 `x > 0` 조건을 만족하는 `1, 7, 8, 9`만 추출해 출력합니다.
* `b`: 양수이면서 `x % 3 != 0`(3의 배수가 아닌) 값인 `1, 7, 8`의 제곱 `1, 49, 64`를 생성합니다.
* `c`: 연속된 `if` 절은 논리 `and`와 동일하게 동작하므로 `b`와 같은 결과를 출력합니다.

> 실행 결과
```
1 7 8 9
1 49 64
1 49 64
```

### 예제 6 : Generator로 여러 정수 한 줄에 입력 받기
> Source Code
```py
x = (int(n) for n in input().split())
print(sum(x))
```
> 코드 흐름 분석
* `input().split()`으로 한 줄 입력을 공백 기준 문자열 리스트로 분리합니다.
* 제너레이터 `x`가 각 토큰을 `int(n)`으로 변환해 내보내고, `sum(x)`가 이를 모두 더해 `35`를 출력합니다.

> 실행 결과
```
13 5 7 10
35
```

## 7. 다수의 생성식이 사용된 Generator 식
### 예제 9 : 2개의 생성식을 이용한 다음 코드의 동작을 이해하라
> Source Code
```py
s1, s2 = 'abc', '1234'

r = (x + y for x in s1 for y in s2)

print(*r)
```
> 코드 흐름 분석
* 바깥 루프 `x`가 `'a', 'b', 'c'`를 순회하는 동안 안쪽 루프 `y`가 `'1', '2', '3', '4'`를 전부 순회합니다.
* 두 문자를 이어 붙인 `x + y` 조합 12개가 순서대로 생성되어 출력됩니다.

> 실행 결과
```
a1 a2 a3 a4 b1 b2 b3 b4 c1 c2 c3 c4
```

### 예제 10 : 2차원 튜플을 1차원 튜플로 만드는 다음 코드를 분석하라
> Source Code
```py
m = ((11,2,33,4),(5,6),(90,10,11,12))
r = tuple(y for x in m for y in x)

print(r)
print(min(r), max(r), sum(r))
```
> 코드 흐름 분석
* 중첩 제너레이터가 2차원 튜플 `m`의 각 행 `x`를 펼치고 내부 원소 `y`를 순서대로 꺼낸 뒤 `tuple()`로 평탄화(flatten)해 `r`에 저장합니다.
* `r`을 출력하고, `min`, `max`, `sum`으로 최솟값(`2`), 최댓값(`90`), 합계(`184`)를 계산해 출력합니다.

> 실행 결과
```
(11, 2, 33, 4, 5, 6, 90, 10, 11, 12)
2 90 184
```
## 8. Comprehensions
* () 대신 [], {} 사용 -> list, set, dict comprehension -> mutable만 사용 가능

<table>
    <thead>
        <tr>
            <th colspan="2">Comprehensions - Mutable Sequence</th>
        </tr>
        <tr>
            <th>Sequence</th>
            <th>expression</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>List comprehension</td>
            <td>[ expression for target in iterable if expression if ... ]</td>
        </tr>
        <tr>
            <td>Set comprehension</td>
            <td>{ expression for target in iterable if expression if ... }</td>
        </tr>
        <tr>
            <td>Dict comprehension</td>
            <td>{ key : value for target( tuple(key, value) ) in iterable if expression if ... }</td>
        </tr>
    </tbody>
</table>


### 예제 11 : 다음 Comprehension으로 설계한 container들을 분석하라
> Source Code
```py
l = [x for x in range(5)]
print(type(l), l)

s = {x * x for x in [1, 2, 3, 3, 4]}
print(type(s), s)

t = (('a', 90), ('b', 80), ('c', 95))

d1 = { x[0] : x[1] for x in t if x[1] > 85 }
print(type(d1), d1)

d2 = { k : v for k, v in t if v > 85 }
print(d2)
```
> 코드 흐름 분석
* l = [x for x in range(5)]: 리스트 컴프리헨션으로 0부터 4까지의 정수를 생성해 리스트 l에 저장한 뒤, 타입(<class 'list'>)과 값([0, 1, 2, 3, 4])을 출력합니다.

* s = {x * x for x in [1, 2, 3, 3, 4]}: 셋 컴프리헨션으로 리스트의 각 원소를 제곱해 집합 s에 저장합니다. 중복된 3의 제곱(9)은 하나로 합쳐지며, 타입(<class 'set'>)과 값({16, 1, 4, 9} 등 순서 무관)을 출력합니다.

* t = (('a', 90), ('b', 80), ('c', 95)): (키, 값) 형태의 튜플 3개를 담은 2차원 튜플 t를 정의합니다.

* d1 = { x[0] : x[1] for x in t if x[1] > 85 }: 딕셔너리 컴프리헨션으로 t의 각 튜플 x를 순회하며 두 번째 요소(x[1])가 85보다 큰 항목만 골라 x[0]: x[1] 쌍으로 저장하고, 타입(<class 'dict'>)과 값({'a': 90, 'c': 95})을 출력합니다.

* d2 = { k : v for k, v in t if v > 85 }: d1과 동일한 동작을 하지만, 순회 시 k, v로 **tuple unpack**을 사용해 가독성을 높인 형태입니다. 결과는 {'a': 90, 'c': 95}로 동일합니다.

> 실행 결과
```
<class 'list'> [0, 1, 2, 3, 4]
<class 'set'> {16, 1, 4, 9}
<class 'dict'> {'a': 90, 'c': 95}
{'a': 90, 'c': 95}
```

## 9. Comprehension을 이용한 다차원 List 생성

### 예제 14 : * 연산으로 다차원 List를 생성한 다음 코드의 문제점을 분석하라
> Source Code
```py
x = [ [] ] * 4
print(x)
x[0].extend((1,2))
print(x)

y = [ [0] * 3 ] * 4
print(y)
y[0][0] = 1
print(y)
```
> 코드 흐름 분석
* x = [ [] ] * 4: 빈 리스트 [] 하나를 생성하고, 그 리스트를 가리키는 참조(주소)를 4번 복사해 바깥 리스트 x를 만듭니다. 출력 시 \[ [], [], [], [] ]로 보입니다.

* x[0].extend((1, 2)): x[0]이 가리키는 내부 리스트에 1, 2를 추가합니다. 그런데 x[0], x[1], x[2], x[3]이 모두 같은 리스트 객체를 가리키고 있으므로, 출력 시 \[[1, 2], [1, 2], [1, 2], [1, 2]]가 됩니다.

* y = [ [0] * 3 ] * 4: [0, 0, 0] 리스트 하나를 생성하고, 그 참조를 4번 복사해 y를 만듭니다. 출력 시 \[[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]로 보입니다.

> 문제점
* y[0][0] = 1: y[0](즉, 공유되는 단일 리스트)의 첫 번째 원소를 1로 변경합니다. 4개의 행이 모두 같은 객체를 참조하므로 출력 시 모든 행의 첫 번째 값이 1로 바뀝니다.

> 실행 결과
```
[[], [], [], []]
[[1, 2], [1, 2], [1, 2], [1, 2]]
[[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
[[1, 0, 0], [1, 0, 0], [1, 0, 0], [1, 0, 0]]
```

### 예제 15 : Comprehension으로 다차원 List를 생성한 다음 코드를 분석하라
> Source Code
```py
x = [ [] for i in range(4) ]
print(x)
x[0].extend((1,2))
print(x)

y = [ [0 for j in range(3) ] for i in range(4) ]
print(y)
y[0][0] = 1
print(y)
```
> 코드 흐름 분석
* x = [ [] for i in range(4) ]: 리스트 컴프리헨션이 range(4)를 순회하며 매 반복마다 서로 다른 새 빈 리스트 []를 생성해 x에 담습니다. 겉보기에는 [[], [], [], []]로 * 4 방식과 같지만, 내부 4개의 리스트는 모두 독립된 객체(서로 다른 메모리 주소)입니다.

* x[0].extend((1, 2)): x[0]이 가리키는 리스트에만 1, 2가 추가됩니다. x[1], x[2], x[3]은 별개의 객체이므로 영향을 받지 않습니다.

* y = [ [0 for j in range(3) ] for i in range(4) ]: 중첩 리스트 컴프리헨션으로 바깥 루프(i)가 4번 도는 동안 매번 안쪽 컴프리헨션([0 for j in range(3)])이 새로 실행되어, 독립된 [0, 0, 0] 리스트 4개가 생성됩니다.

* y[0][0] = 1: y[0] 행의 첫 번째 원소만 1로 변경되며, 나머지 행(y[1], y[2], y[3])은 그대로 [0, 0, 0]으로 유지됩니다.

> 실행 결과
```
[[], [], [], []]
[[1, 2], [], [], []]
[[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
[[1, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
```
-> 예제 14에서 발생하던 Multiple Binding이 예제 15에선 발생하지 않음<br>
-> Comprehension을 이용하면 Multiple Binding으로부터 안전하다



## 실습 모음

### 실습[EX2] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라
> Template Code X

> Source Code
```py
a = int(input())

print( 'True' if (((a % 3) == 0) or ((a % 7) == 0)) else 'False' )
# print(((a % 3) == 0) or ((a % 7) == 0))
```
> 코드 흐름 분석
* 입력 문자열을 정수로 변환해 `a`에 저장합니다.
* `a % 3 == 0` 또는 `a % 7 == 0`이 참이면 문자열 `'True'`, 아니면 `'False'`를 조건식으로 선택해 출력합니다(주석 처리된 형태는 불리언 값 자체를 출력).

> 실행 결과
```
6
True
```

### 실습[EX7] 2. tuple에 저장된 각 item을 제곱하여 리스트로 저장하는 코드 설계
* 다음 2가지 방법을 이용하여 각각 코드를 구현하라, 결과는 반드시 list여야 한다.


$\text{Lambda와 map 이용}$
> Template Code
```
t = (1, 3, 7, 2, 6, 8)

l = # 코드 작성

print(l)
```
> Source Code
```py
t = (1, 3, 7, 2, 6, 8)
l = list(map(lambda x: x ** 2, t))
print(l)
```
> 코드 흐름 분석
* `map`에 `lambda x: x ** 2`와 튜플 `t`를 전달해 각 원소의 제곱을 계산하는 이터레이터를 만듭니다.
* `list()`로 리스트 변환해 `l`에 담고 출력합니다.

> 실행 결과
```
[1, 9, 49, 4, 36, 64]
```

$\text{Generator expression 이용}$
> Template Code
```py
t = (1, 3, 7, 2, 6, 8)

l = # 코드 작성

print(l)
```
> Source Code
```py
t = (1, 3, 7, 2, 6, 8)

l = list(x ** 2 for x in t) 

print(l)
```
> 코드 흐름 분석
* 제너레이터 표현식 `x ** 2 for x in t`로 `t`의 각 원소를 제곱한 값들을 순차 생성합니다.
* `list()`로 감싸 리스트 `l`로 변환한 뒤 출력합니다.

> 실행 결과
```
[1, 9, 49, 4, 36, 64]
```

### 실습[EX8] 3. 'a'로 시작하는 단어의 앞 글자 'a'를 '*'로 변환하는 코드를 설계하라
> Template Code
```py
print(*y)
```

> Source Code
```py
v = input().split()
y = (('*' + x[1:]) for x in v if x[0] == 'a')
print(*y)
```
> 구현 의도

* Generator의 표현식에선 연산의 결과물이 나와야하므로 return되는 값 자체를 만들어주면 된다( 연산의 결과물 : '*' + $a$ )
* v는 **str들을 담고 있는 list**이므로 list의 item 하나를 꺼내면 입력한 단어가 하나 나오므로 이 단어의 첫번째 요소( == x[0] )가 'a'인지 검사해주면 된다( if x[0] == 'a' )
* 'a'로 시작하는 단어의 첫번째요소인 a를 제거하기 위해 slicing을 사용한다( x[1:] )
* 표현식의 $a$에 x[1:]를 대입하면 표현식 `'*' + x[1:]`이 완성된다.

> 코드 흐름 분석
* `input().split()`으로 입력 문장을 공백 기준 단어 리스트 `v`로 분리합니다.
* `v`에서 첫 글자가 `'a'`인 단어만 필터링하고, `'*' + x[1:]`로 앞글자를 치환하는 제너레이터 `y`를 구성합니다(단, 빈 문자열이 포함될 경우 `x[0]`에서 `IndexError`가 날 수 있음).
* `print(*y)`로 변환된 결과들을 공백으로 구분해 출력합니다.

> 실행 결과
```
apple  and love a will aaa a! xxx
*pple *nd * *aa *!
```

### 실습[EX12] 4. 최대 10개의 귤 중에서 크기가 큰 귤만 판매하고자 한다.
* 입력 n을 받고 다음 줄에 공백으로 분리된 n개의 정수를 받는다
  * n은 반드시 양수이며 $1 <= n <= 10$

> Template Code
```py
n = int(input())

# 여기서 n은 이후 사용되지 않음
# 두 번째줄의 값 들만 입력 받아서 사용하면 됨

# 코드 작성
```

> Source Code
```py
n = int(input())

l = [x for x in map(int, input().split()) if x >= 10]
# l = [x for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```
> 구현 의도

* list인 'l'에 List Generator를 이용하여 규칙을 생성한다
* 입력은 input().split()으로 받고 이를 map 함수를 이용해 모두 정수화 한다
* `map(int, input().split())`을 list라고 생각하고(실제 : map type) x에 item을 하나씩 대입한다(x in map)
* 10 이상의 값만을 l에 저장하기 위해 if로 저장할 조건을 설정한다. (if >= 10)
* print로 l의 슬롯 개수를 출력한다 (print(len( l )) -> 3 출력)
* print( \*l )로 ' l '이 가진 각 아이템을 따로 출력한다(print( \*l ) -> 10 25 30 출력)

> 코드 흐름 분석
* n = int(input()): 첫 번째 줄에서 입력받을 정수의 개수를 정수로 변환해 n에 저장합니다(실제 이후 코드에서 n은 사용되지 않고 입력 소비 용도로만 쓰입니다).

* l = [x for x in map(int, input().split()) if x >= 10]: 두 번째 줄 입력을 공백 기준으로 나눈 뒤 map(int, ...)로 각 토큰을 **정수로 변환**합니다. 이어서 `List comprehension`으로 10 이상(x >= 10)인 값만 필터링해 리스트 l에 저장합니다.

* print(len(l)): 조건을 만족해 l에 저장된 원소의 개수를 출력합니다.

* print(*l): 리스트 l을 언패킹(*)하여 10 이상인 값들을 공백으로 구분해 한 줄로 출력합니다(만족하는 값이 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
5
8 10 25 4 30
3
10 25 30
```

### 실습[EX13] 5. 위 예제[EX12]에서 선별된 귤의 값을 모두 2배로 하는 코드를 설계하라
> EX12 Code
```py
n = int(input())

l = [x for x in map(int, input().split()) if x >= 10]
# l = [x for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```

> Source Code
```py
n = int(input())

l = [x * 2 for x in map(int, input().split()) if x >= 10]
# l = [x * 2 for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```

