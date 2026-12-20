# 5과. 주요 Built-in 함수

## 목차
- [5과. 주요 Built-in 함수](#5과-주요-built-in-함수)
  - [1. 주요 Built-in 함수 1](#1-주요-built-in-함수-1)
    - [예제 1. iterable이 아닌 object에 사용하는 대표적인 built-in 함수](#예제-1-iterable이-아닌-object에-사용하는-대표적인-built-in-함수)
    - [예제 2 : 가까운 값으로 rounding하는 round 함수의 기능을 이해하라](#예제-2--가까운-값으로-rounding하는-round-함수의-기능을-이해하라)
    - [예제 3 : eval](#예제-3--eval)
  - [2. Iterable 관련 Built-in 함수](#2-iterable-관련-built-in-함수)
    - [예제 4 : 다음 코드 오류를 제거하고 실행결과를 예측하라](#예제-4--다음-코드-오류를-제거하고-실행결과를-예측하라)
  - [3. Sequence Type Method](#3-sequence-type-method)
      - [$$\\text{Sequence type(str, tuple, list, range)용 Method}$$](#textsequence-typestr-tuple-list-range용-method)
    - [예제 5 : 다음 코드의 오류를 제거하고 실행 결과를 분석하라](#예제-5--다음-코드의-오류를-제거하고-실행-결과를-분석하라)
  - [4. iterator를 반환하는 주요 Built-In 함수](#4-iterator를-반환하는-주요-built-in-함수)
    - [예제 8 : map함수 활용](#예제-8--map함수-활용)
    - [예제 12 : enumerate 함수 활용](#예제-12--enumerate-함수-활용)
  - [5. 개수가 지정되지 않은 정수들의 합](#5-개수가-지정되지-않은-정수들의-합)
    - [예제 14 : 공백으로 분리된 정수 n개를 입력 받아 합을 인쇄하는 코드 분석](#예제-14--공백으로-분리된-정수-n개를-입력-받아-합을-인쇄하는-코드-분석)
    - [예제 15 : 다음 코드의 결과를 예측하라](#예제-15--다음-코드의-결과를-예측하라)
  - [6. Iterator의 개념](#6-iterator의-개념)
    - [예제 16 : 다음 코드의 실행 결과를 예측하라](#예제-16--다음-코드의-실행-결과를-예측하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX6\] 1. 과일 이름을 입력하면 가격을 알려주는 코드를 구현하라](#실습ex6-1-과일-이름을-입력하면-가격을-알려주는-코드를-구현하라)
    - [실습\[EX7\] 2. dict를 이용한 과일 가격을 알려주세요](#실습ex7-2-dict를-이용한-과일-가격을-알려주세요)
    - [실습\[EX9\] 3. 전달 인자가 2개인 함수를 map을 이용하여 일괄 실행하기](#실습ex9-3-전달-인자가-2개인-함수를-map을-이용하여-일괄-실행하기)
    - [실습\[EX10\] 4. 이미지의 색상별 데이터를 묶어서 24bpp RGB 이미지 만들기](#실습ex10-4-이미지의-색상별-데이터를-묶어서-24bpp-rgb-이미지-만들기)
    - [실습\[EX11\] 5. 과일명, 가격을 묶어서 dict로 생성하고 과일 가격 알려주기](#실습ex11-5-과일명-가격을-묶어서-dict로-생성하고-과일-가격-알려주기)
    - [실습\[EX13\] 6. 과일 품목별 일련번호 부여하기 dict로 생성하기](#실습ex13-6-과일-품목별-일련번호-부여하기-dict로-생성하기)
    - [실습 \[EX17\] 7. 입력된 정수 중 최대 값의 값과 위치 번호를 인쇄하라](#실습-ex17-7-입력된-정수-중-최대-값의-값과-위치-번호를-인쇄하라)
    - [실습\[EX18\] 8. 공백으로 분리된 n개의 정수를 리스트에 저장 후 최대 값을 구하라](#실습ex18-8-공백으로-분리된-n개의-정수를-리스트에-저장-후-최대-값을-구하라)
    - [실습\[EX19\] 9. N명 이름을 입력받아 중복을 제거하고 인원 수를 인쇄하라](#실습ex19-9-n명-이름을-입력받아-중복을-제거하고-인원-수를-인쇄하라)


## 1. 주요 Built-in 함수 1

<table>
    <thead>
        <tr>
            <th>함수</th>
            <th>기능</th>
        </tr>
    </thead>
    <tbody>
        <tr>    
            <td>abs()</td>
            <td>절대값 반환</td>
        </tr>
        <tr>
            <td>pow(v, e [,m])</td>
            <td>v의 e 지수승 값을 반한, m이 있으면 결과를 % m 한 결과 반환
        </tr>
        <tr>
            <td>divmod(a,b)</td>
            <td>a // b, a %  b 결과를 튜플로 반환</td>
        </tr>
        <tr>
            <td>max(... [, key])<br>min(...[, key])</td>
            <td>여러 값들 중 가장 크거나 작은 값 반환<br>iterable을 전달하면 item중 가장 크거나 작은 값을 반환한다. </td>
        </tr>
        <tr>
            <td>round(x [, d])</td>
            <td>d가 음수 또는 0 : 정수부 d 자리 만큼 0으로 만들고 윗자리는 round<br>d가 양수 : 소수부 d 자리에서 round 처리 (반올림 함수가 아님에 주의)</td>
        </tr>
    </tbody>
</table>

### 예제 1. iterable이 아닌 object에 사용하는 대표적인 built-in 함수
> Source Code
```py
print(abs(-3), abs(-3.8))
print(pow(20, 3), pow(4, 2, 3))

a, b = divmod(10,3)
print(a, b)
print(divmod(10,3))

print(max(1,  3.4,  5.7), min(1, -3.4, -5.7))
print(max([10, 20, -2]),  min('kim', 'kang'))
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.
* `a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
3 3.8
8000 1
3 1
(3, 1)
5.7 -5.7
20 kang
```

### 예제 2 : 가까운 값으로 rounding하는 round 함수의 기능을 이해하라
> 정수로 rounding될 때 거리가 동일하면 짝수 값이 되도록 rounding 시킴
> Source Code
```py
print(round(3.37), round(3.73), round(-3.37), round(-3.73))
print(round(3.5),  round(4.5),  round(-3.5),  round(-4.5))
print(round(1236, -2), round(3.745, 1))
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
3 4 -3 -4
4 4 -4 -4
1200 3.7
```

### 예제 3 : eval
> 문자열화 되어 있는 수식을 계산하여 결과를 반환

> Source Code
```py
print(eval('1+2'))
print(eval("'good ' + 'morning'"))
print(eval('max(1,2,3)'))

s = '[10, 20, -5]'
l = eval(s)
print(min(l))
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
3
good morning
3
-5
```

## 2. Iterable 관련 Built-in 함수
> Iterable 타입에 자주 사용되는 대표적인 built-in 함수들은 다음과 같다

<table>
    <thead>
        <tr>
            <th colspan="2">it: iterable 타입, con: container 또는 range 타입, obj: 객체, x: 정수</th>
        </tr>
        <tr>
            <th>함수</th>
            <th>기능</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>len(con)</td>
            <td>전달된 con item들의 개수 반환<tr>iterator 타입은 전달 받을 수 없다</td>
        </tr>
        <tr>
            <td>sum(it [, start])</td>
            <td>전달된 it item들의 합 반환<br>start: 초기값, 생략시 0</td>
        </tr>
        <tr>
            <td>sorted(it [, key, reverse])</td>
            <td>item들을 오름차순으로 정렬한 결과를 list로 반환한다.<br>전달된 원본은 변경하지 않으며 원본을 복사한 후 정렬하여 반환한다<br>reverse: reverse = True(내림차순) -> default는 오름차순
        </tr>
        <tr>
            <td>max(... [, key, default])<br>min(... [, key, default])</td>
            <td>여러 값들 또는 iterable item들 중 가장 크거나 작은 값 반환<br> 대소비교 기준 판별을 위한 함수<br>default: 빈 iterable일 경우 ValueError 발생 대신 반환할 값 지정
        </tr>
    </tbody>
</table>

### 예제 4 : 다음 코드 오류를 제거하고 실행결과를 예측하라
> 다중 container의 len, max, min의 출력

> Source Code
```py
t1 = (1,4,2,3)
t2 = ((1,2,3),(1,3),(0,))
l1 = [1,4,2,3]
l2 = ('kim','ko','han')

print(len(t1),len(t2),len(t2[0]),len(l1),len(l2),len(l2[0]))
print(min(t1),max(t2),max(t2[0]),min(l1),max(l2),max(l2[0]))

print(sum(t1),sum(t1, 10),sum(t2[0]),sum(l1))
#print(sum(t2),sum(l2)) <- sum함수의 default 시작인 0에 tuple과 문자열을 + 연산 시도 - Error

s1 = sum(t2, ())
print(s1)

x1 = sorted(t1)
print(type(x1), x1)
print(sorted(t2, reverse = True), sorted(l2))
```

> 코드 흐름 해설
* `t1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
4 3 3 4 3 3
1 (1, 3) 3 1 ko m
10 20 6 10
(1, 2, 3, 1, 3, 0)
<class 'list'> [1, 2, 3, 4]
[(1, 3), (1, 2, 3), (0,)] ['han', 'kim', 'ko']
```

## 3. Sequence Type Method

#### $$\text{Sequence type(str, tuple, list, range)용 Method}$$
<table>
    <thead>
        <tr>
            <th colspan="2">s: sequence type iterable, x: 임의 객체, m. n: 정수</th>
        </tr>
        <tr>
            <th>built-in Method</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>s.index(x p, [,n])</td>
            <td>m부터 n 직전 사이의 첫 번째 x의 인덱스 번호 반환, 없으면 ValueError</td>
        </tr>
        <tr>
            <td>s.count(x)</td>
            <td>s에 등장하는 x의 총 개수 반환, 없으면 0 반환</td>
        </tr>
    </tbody>
</table>

### 예제 5 : 다음 코드의 오류를 제거하고 실행 결과를 분석하라
> Source Code
```py
t = (1,2,3,4,5,1,2,3)

print(t.index(3))
print(t.index(3,2))
print(t.index(3,3))
print(t.index(3,2,4))
#print(t.index(3,3,5)) <- 3 ~ 4번 째 index엔 3이 없어 Error
print(t.index(3,3,100))
print(t.count(3))
print(t.count(9))
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
2
2
7
2
7
2
0
```

## 4. iterator를 반환하는 주요 Built-In 함수
> map, filter, zip, enumerate는 iterable을 처리하는 built-in 함수
* return 타입은 iterator 타입
  * iterable이지만 indexing이 불가하고 item들을 사용하면 소진된다. -> len 사용 불가
  * iterable이므로 *로 unpack도 가능하며 tuple, list 등으로 변환도 가능

<table>
    <thead>
        <tr>
            <th>함수</th>
            <th>기능</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="3">map(funcion, it[, ...])</td>
            <td>function에 iterable의 item들을 인자로 전달하여 실행</td>
        </tr>
        <tr>
            <td>function의 parameter 수 만큼 iterable이 전달되어야 한다.</td>
        </tr>
        <tr>
            <td>결과는 map 타입, iterable의 item수가 다르면 적은 수에 맞춰진다</td>
        </tr>
        <tr>
            <td rowspan="3">filter(function, it)</td>
            <td>function에 iterable의 item들을 인자로 전달하여 실행</td>
        </tr>
        <tr>
            <td>결과가 True인 item 목록을 filter 타입으로 반환한다</td>
        </tr>
        <tr>
            <td>function에 None 전달 시 item 자체가 True인 것만을 모은다
        </tr>
        <tr>
            <td rowspan="3">zip(*it[, strict])</td>
            <td>각 iterable의 동일 인덱스의 item들을 튜플 쌍으로 반환</td>
        </tr>
        <tr>
            <td>각 결과는 zip타입이며 iterable들의 길이는 달라도 무방하다</td> 
        </tr>
        <tr>
            <td>strict(default는 False)를 True로 하면 개수가 다르면 ValueError</td>
        </tr>
        <tr>
            <td rowspan="2">enumerate(it, [, start = 0])</td>
            <td>start는 시작 번호(생략 시 0)이며 결과는 enumerate 타입</td>
        </tr>
        <tr>
            <td>item들의 번호를 부여하여 (idx, value)의 튜플 쌍을 생성</td>
        </tr>
    </tbody>  
</table>

### 예제 8 : map함수 활용
> Source Code
```py
f = (3.14, -5.625, 100.4, 25.8)
m = map(round, f)
print(type(m), m, sep = '\n')
print(*m)
```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
<class 'map'>
<map object at 0x000001564D5AB8C0>
3 -6 100 26
```

### 예제 12 : enumerate 함수 활용
> enumerate 함수는 iterable item에 순서 번호를 부여한다.

> Source Code
```py
t = ('kim', 'lee', 'park')
x1 = zip(range(len(t)), t) # <- range(len(t)) => 0부터 t의 slot의 개수 - 1 까지인 range type sequence 생성

x2 = enumerate(t) # <- t의 각 item을 0으로 시작하는 수와 묶어 튜플로 만들어줌 
x3 = enumerate(t, 10) # 시작 수가 10

print(*x1)
print(*x2)
print(*x3)
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `zip`으로 여러 시퀀스의 동일 위치 요소를 튜플로 묶습니다.
* `enumerate`로 요소와 순서 번호를 쌍으로 생성합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
(0, 'kim') (1, 'lee') (2, 'park')
(0, 'kim') (1, 'lee') (2, 'park')
(10, 'kim') (11, 'lee') (12, 'park')
```

## 5. 개수가 지정되지 않은 정수들의 합

### 예제 14 : 공백으로 분리된 정수 n개를 입력 받아 합을 인쇄하는 코드 분석
* map은 주어진 iterable의 모든 item에 대하여 일괄 작업하므로 개수는 무관하다.
* int함수는 'sum'함수가 실행될 때 호출된다.
  * 그 이전에는 map의 실행 규칙으로써 map타입으로 저장되어 있다.

```py
print(sum(map(int, input().split())))
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.

```
1 3 2 5 3 6 7 2
29
```

### 예제 15 : 다음 코드의 결과를 예측하라
> Source Code
```py
t = map(int, input().split())
print(sum(t))
print(sum(t))
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
1 0 32 441 2
476
0 # -> iterator 타입은 item을 사용하면 소모된다. 따라서 두 번째 sum(t)가 호출될 때 t에는 값이 없다.
```

## 6. Iterator의 개념
> Iterator는 값을 생성해주는 장치의 개념
* Iterator는 item을 생성하는 규칙을 가지고 있는 장치
  * 미리 item들을 생성하지 않고 요청이 있을 때 item으 ㄹ규칙에 의하여  생성
* Iterator는 아래의 경우 item을 꺼내어 전달
  * next(iterator) ㅎ마수 실행 : 전달된 iterator에서 순차적으로 item을 꺼내어 리턴
  * unpack, container로 변화, 함수에 전달 등 : 남은 item 모두를 꺼내어 전달
* iterator의 속성 
  * item을 next 등에 의하여 요구할 때 꺼내어 주고 item은 소진
  * [] 연산을 사용하지 못한다. -> **Slicing 불가능**
  * Iterator는 iterable의 한 종류

### 예제 16 : 다음 코드의 실행 결과를 예측하라
```py
x = map(int, [3.14, -5.25, -128]) # list 정수화
y = map(abs, x) # 정수화된 3, -5, -128를 (3*(-5))/(-128)하는 규칙

print('[1]', *x) # map 타입인 x의 item을 사용
print('[2]', *y) # x의 item이 없으므로 y는 빈 리스트 ( [] )
```

> 코드 흐름 해설
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.
* `print`로 결과를 출력합니다.

```
[1] 3 -5 -128
[2]
```

## 실습 모음

### 실습[EX6] 1. 과일 이름을 입력하면 가격을 알려주는 코드를 구현하라
* 과일은 5종류(apple, banana, mango, pineapple, orange)만 취급한다
* 과일 종류는 tuple f에 저장되어 있고 가격은 tuple p에 저장 되어있다
* 키보드로 과일 이름을 입력 받되 위 5개의 종류 이외 입력은 들어 오지 않는 것으로 한다.
> Template Code
```py
f = ('apple', 'banana', 'mango', 'pineapple', 'orange')
p = (1000, 800, 2000, 5200, 400)

# 코드 작성
```

> Source Code
```py
f = ('apple', 'banana', 'mango', 'pineapple', 'orange')
p = (1000, 800, 2000, 5200, 400)

print(p[f.index(input())])
```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `p`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
apple
1000
```

### 실습[EX7] 2. dict를 이용한 과일 가격을 알려주세요
> Template Code
```py
d = {'apple':1000, 'banana':800, 'mango':2000, 'pineapple':5200, 'orange':400}

# 코드 작성
```

> Source Code
```py
d = {'apple':1000, 'banana':800, 'mango':2000, 'pineapple':5200, 'orange':400}

print(d[input()])
```

> 코드 흐름 해설
* `d`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
apple
1000
```

### 실습[EX9] 3. 전달 인자가 2개인 함수를 map을 이용하여 일괄 실행하기
* pow 함수를 이용하여 두 튜플의 값들을 이용하여 ab 값들을구하여 인쇄하라

> Template Code
```py
v = (10, 4, 2, -10)
e = (2,  3, 4,  2)

```

> Source Code
```py
v = (10, 4, 2, -10)
e = (2,  3, 4,  2)

print(*map(pow, v, e))
```

> 코드 흐름 해설
* `v`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `e`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 출력 결과
```
100 64 16 100
```

### 실습[EX10] 4. 이미지의 색상별 데이터를 묶어서 24bpp RGB 이미지 만들기
* red, green, blue 픽셀 값이 각각의 튜플 r, g, b에 저장되어 있다
* 이 세 개의 튜플에서 같은 인덱스의 값들을 모아 튜플로 (r[0], g[0], b[0])로 구성한다
* 최종적으로 모아진 결과는 zip 타입이 아니라 list 타입으로 만들어져야 한다

> Template Code
```py
r = (52, 255, 39, 132)
g = (19, 63, 227, 197)
b = (0, 68, 255, 187)


print(img)
```

> Source Code
```py
r = (52, 255, 39, 132)
g = (19, 63, 227, 197)
b = (0, 68, 255, 187)

# 코드 작성
z = zip(r, g, b)
img = list(z)

print(img)
```

> 코드 흐름 해설
* `r`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `g`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
[(52, 19, 0), (255, 63, 68), (39, 227, 255), (132, 197, 187)]
```

### 실습[EX11] 5. 과일명, 가격을 묶어서 dict로 생성하고 과일 가격 알려주기
* 중복되지 않는 과일 이름이 튜플 f에 저장되어있고 가격은 튜플 p에 저장되어 있다.
* 과일 이름을 key, 가격을 value로 하는 dict 타입의 tag를 생성
* tag 인쇄
* 과일 이름을 입력 받아 가격을 인쇄
> Template Code
```py
f = ('apple', 'orange', 'banana', 'mango')
p = (100, 80, 120, 90)

# 코드 작성

print(tag)
print(price)
```

> Source Code
```py
f = ('apple', 'orange', 'banana', 'mango')
p = (100, 80, 120, 90)

# 코드 작성
tag = dict(zip(f, p))
print(tag)
price = tag[input()]
print(price)

```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `p`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
{'apple': 100, 'orange': 80, 'banana': 120, 'mango': 90}
apple
100
```

### 실습[EX13] 6. 과일 품목별 일련번호 부여하기 dict로 생성하기
* 튜플 f에 있는 과일들을 value로 하고 1번부터 key를 부여하는 dict를 설계하라

> Template Cote
```py 
f = ('apple', 'orange', 'banana', 'mango')

print(tag)
```

> Source Code
```py
f = ('apple', 'orange', 'banana', 'mango')

tag = dict(enumerate(f, 1)) # 방법 1
tag = dict(zip(range(1, len(f) + 1), f)) # 방법 2

print(tag)
```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `enumerate`로 요소와 순서 번호를 쌍으로 생성합니다.
* `zip`으로 여러 시퀀스의 동일 위치 요소를 튜플로 묶습니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```py
{1: 'apple', 2: 'orange', 3: 'banana', 4: 'mango'}
```

### 실습 [EX17] 7. 입력된 정수 중 최대 값의 값과 위치 번호를 인쇄하라
* n개의 값 중 최대 값을 찾고 그 값이 몇 번째 수이닞 구하여 출력하라
  * (예) 3, 29, 38, 12, 57, 74, 40, 8,5, 61
  * (주의) container의 인덱스는 0부터 시작하고 인쇄할 위치 번호는 몇 번째인지를 의미한다
  * 첫째 줄에 최대 값을 출력하고, 둘째 줄에 최대 값이 몇 번째 수인지를 출력

> Template Code
```py 
x = map(int, input().split())

# 코드 작성

print(max_val)
print(max_pos)
```
> Source Code
```py
x = map(int, input().split())

# 코드 작성
l = list(x) # <- iterator map 타입인 x를 list함수로 꺼내어 l에 저장 - container list이므로 max, index등 함수 사용 가능
max_val = max(l)
max_pos = l.index(max_val) + 1
print(max_val)
print(max_pos)
```

> 코드 흐름 해설
* 코드를 순차적으로 실행하고 결과를 계산합니다.

> 실행 결과
```
1 0 3 82 13 4 2 5 1 # input data
82 # max
4 # index + 1
```

### 실습[EX18] 8. 공백으로 분리된 n개의 정수를 리스트에 저장 후 최대 값을 구하라
* (hint) list 요소 중 최대 값을 max()로 찾고 그 값을 list에 추가(append Method)

> Template 없음

> Source Code
```py
x = list(map(int, input().split()))
print(max(x))
x.append(max(x))
print(x)
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.
* `print`로 결과를 출력합니다.
* 가변 컨테이너에 요소를 추가하거나 확장합니다.

> 실행 결과
```
1 0 3 82 13 4 2 5 1
82
[1, 0, 3, 82, 13, 4, 2, 5, 1, 82]
```

### 실습[EX19] 9. N명 이름을 입력받아 중복을 제거하고 인원 수를 인쇄하라
* 어떤 container를 사용하든지 상관없으나 중복된 이름은 제거 되어야 한다.
  * 입력되는 이름의 개수는 정해지지 않으며 공백으로 분리되어 입력된다.
  * input().split()의 결과는 그 자체가 문자열을 저장한 list 타입이다.

> Source Code
```py
print(len(set(input().split())))
```
* input().split()으로 데이터를 입력 받은 후 공백을 기준으로 나눈 문자열을 저장한 list 생성 
* list를 set으로 변환 -> set의 특징으로 인해 **중복 데이터가 제거**된다.
* len으로 set의 slot 수를 구한다
* print로 이 수를 출력한다. (len함수는 개수를 출력하므로 index와 다르게 +1 할 필요 없다)

```
kang kang lee kim song lee
4
```
