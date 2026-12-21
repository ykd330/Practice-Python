# 8과 Comprehensions

## 목차
- [8과 Comprehensions](#8과-comprehensions)
  - [목차](#목차)
  - [1. 연산 우선 순위](#1-연산-우선-순위)
  - [2. 비교(Comparison) 연산자와 조건식](#2-비교comparison-연산자와-조건식)
    - [예제 1 : 비교 연산자(상등, 대소, 객체, item비교) 결과는 True 또는 False 이다](#예제-1--비교-연산자상등-대소-객체-item비교-결과는-true-또는-false-이다)
  - [3. 논리 연산자](#3-논리-연산자)
  - [4. all 함수와 any 함ㅅ](#4-all-함수와-any-함ㅅ)
    - [예제 3 : 다음 코드의 실행 결과를 예측하라](#예제-3--다음-코드의-실행-결과를-예측하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX2\] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라](#실습ex2-1-입력-받은-수가-3-또는-7의-배수인지-판별하는-코드를-설계하라)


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


## 4. all 함수와 any 함ㅅ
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
            </td>
        </tr>
    </tbody>
</table>

### 예제 3 : 다음 코드의 실행 결과를 예측하라
```py
print(all([True, 1, -1, 1.0, 'str']))
print(all({True, None, -1, 1.0, 'str'}))
print(any([None, True, 0, 0.0, '']))
print(any((False, None, 0, 0.0, '')))
```

```
True
False
True
False
```

## 실습 모음

### 실습[EX2] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라
> Template Code X

> Source Code
```py
a = int(input())

print( 'True' if (((a % 3) == 0) or ((a % 7) == 0)) else 'False' )
```

> 실행 결과
```
6
True
```