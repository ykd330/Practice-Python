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
  - [실습 모음](#실습-모음)
    - [실습\[EX2\] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라](#실습ex2-1-입력-받은-수가-3-또는-7의-배수인지-판별하는-코드를-설계하라)
    - [실습\[EX7\] 2. tuple에 저장된 각 item을 제곱하여 리스트로 저장하는 코드 설계](#실습ex7-2-tuple에-저장된-각-item을-제곱하여-리스트로-저장하는-코드-설계)
    - [실습\[EX8\] 3. 'a'로 시작하는 단어의 앞 글자 'a'를 '\*'로 변환하는 코드를 설계하라](#실습ex8-3-a로-시작하는-단어의-앞-글자-a를-로-변환하는-코드를-설계하라)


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
                iterable it의 모든 item들이 다 True이면 True 아니면 WFalse 반환
                <br>Item들을 순서대로 탐색하면서 처음 False가 나오면 바로 False를 반환
                <br>Item이 0개 일 경우 True를 반환 -> False로 인식할 item이 없으므로 True
            </td>
        </tr>
        <tr>
            <td>any(it)</td>
            <td>
                Iterable it의 모든 item들 중 하나라도 True면 True 아니면 False 반환<br>
                Item들을 순서대로 탐색하면서 처음 True가 나오면 바로 True를 반환한다<br>
                Item이 0개일 경우 False를 반환 -> True로 인식할 item이 없으므로 False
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
* Generator Expression은 **연산의 결과**가 생성되므로 Expresstion 자리에서 **연산할 수 없다**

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

> 실행 결과
```
13 5 7 10
35
```

## 실습 모음

### 실습[EX2] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라
> Template Code X

> Source Code
```py
a = int(input())

print( 'True' if (((a % 3) == 0) or ((a % 7) == 0)) else 'False' )
# print(((a % 3) == 0) or ((a % 7) == 0))
```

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

Generator의 표현 식에는 대입연산자가 불가능하므로 return되는 값 자체를 만들어주면 된다( '*' + $a$ )<br>
v는 **str들을 담고 있는 list**이므로 list의 item 하나를 꺼내면 입력한 단어가 하나 나오므로 이 단어의 첫번째 요소( == x[0] )가 'a'인지 검사해주면 된다( if x[0] == 'a' )<br>
'a'로 시작하는 단어의 첫번째요소인 a를 제거하기 위해 slicing을 사용한다( x[1:] )<br>
표현식의 $a$에 x[1:]를 대입하면 표현식 `'*' + x[1:]`이 완성된다.

> 실행 결과
```
apple  and love a will aaa a! xxx
*pple *nd * *aa *!
```
