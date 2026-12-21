# 7과. Lambda Expression

## 목차
- [7과. Lambda Expression](#7과-lambda-expression)
  - [목차](#목차)
  - [1. Lambda 식으로 이름 없는 함수 만들기](#1-lambda-식으로-이름-없는-함수-만들기)
  - [2. Lambda 함수의 사용 예](#2-lambda-함수의-사용-예)
    - [예제 2 : 임시로 함수 기능을 만들고 싶을 경우 lambda를 사용하면 편하다](#예제-2--임시로-함수-기능을-만들고-싶을-경우-lambda를-사용하면-편하다)
    - [예제 3 : tuple을 리턴하는 lambda 함수를 구현한 다음 코드를 분석하라](#예제-3--tuple을-리턴하는-lambda-함수를-구현한-다음-코드를-분석하라)
  - [3. min 함수의 비교 대상 지정](#3-min-함수의-비교-대상-지정)
    - [예제 4 : 다음 코드의 동작을 분석하라](#예제-4--다음-코드의-동작을-분석하라)
  - [4. min, max 함수의 key Parameter](#4-min-max-함수의-key-parameter)
    - [예제 5 : 튜플들의 두 번째 item(가격)을 기준으로 최대, 최소 값을](#예제-5--튜플들의-두-번째-item가격을-기준으로-최대-최소-값을)
  - [5. sorted 함수의 정렬 기준 전달](#5-sorted-함수의-정렬-기준-전달)
    - [예제 7 : 다음 코드를 실행하여 sorted 함수의 key parameter를 이해하라](#예제-7--다음-코드를-실행하여-sorted-함수의-key-parameter를-이해하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX1\] 1. f1 ~ f4 함수와 동일한 동작이 되도록 l1 ~ l4를 lambda로 설계하라](#실습ex1-1-f1--f4-함수와-동일한-동작이-되도록-l1--l4를-lambda로-설계하라)
    - [실습\[EX6\] 2. 다음 코드의 함수 comp1, comp2, comp3를 lambda로 구현하라](#실습ex6-2-다음-코드의-함수-comp1-comp2-comp3를-lambda로-구현하라)
    - [실습\[EX8\] 3. 입력된 모든 실수 값들을 정수화(round) 후 제곱한 값을 구하라](#실습ex8-3-입력된-모든-실수-값들을-정수화round-후-제곱한-값을-구하라)
    - [실습\[EX9\] 4. 와인 제조코드를 보고 오래된 와인을 찾는 코드를 구현하라](#실습ex9-4-와인-제조코드를-보고-오래된-와인을-찾는-코드를-구현하라)
    - [실습\[EX10\] 5. 조건에 맞게 제품 창고를 정리하는 프로그램을 설계하라](#실습ex10-5-조건에-맞게-제품-창고를-정리하는-프로그램을-설계하라)


## 1. Lambda 식으로 이름 없는 함수 만들기
* Lambda 식 작성법 : Lambda parameters: (return expressions)
  * parameters : 받을 인자
  * return expressions : 반환 수식 | 식이 여러 개면 tuple로 생성

## 2. Lambda 함수의 사용 예

### 예제 2 : 임시로 함수 기능을 만들고 싶을 경우 lambda를 사용하면 편하다
* map에 전달하는 간단한 역할을 수행하는 함수를 lambda로 설계
  * 단, lambda는 식이므로 **global 지시자, 변수 생성, return문 등 문장 사용은 불가**하다.
> Source Code
```py
def sqr(x) :
    return x ** 2

y = map(sqr, [1,3,4,7])
print(*y)

z = map(lambda x : x ** 2, [1,3,4,7])
print(*z)
```

> 코드 흐름 분석
* `sqr(x)` 함수를 정의해 전달받은 값의 제곱을 반환하도록 합니다.
* `map(sqr, [1, 3, 4, 7])`으로 이터레이터 `y`를 만들고, `*y`로 언패킹해 `1 9 16 49`를 출력합니다.
* 별도 함수 선언 없이 `lambda x : x ** 2`를 `map`에 바로 전달해 `z`를 만들고, 동일하게 언패킹해 출력합니다.

> 핵심 내용
* lambda식을 사용하면 함수를 정의하는 것 보다 Memory를 절약할 수 있고, 속도가 빨라진다.
* lambda식은 간단한 함수만 대체 가능하다.

> 실행 결과
```
1 9 16 49
1 9 16 49
```

### 예제 3 : tuple을 리턴하는 lambda 함수를 구현한 다음 코드를 분석하라
> Source Code
```py
def func(a, b) : return a+b, a-b, a*b, a/b

print( func(3,4) )

f1 = lambda a, b : (a+b, a-b, a*b, a/b)
f2 = lambda a, b : [a+b, a-b, a*b, a/b]
print( f1(3, 4) )
print( f2(3, 4) )
```

> 코드 흐름 분석
* `func(a, b)`는 사칙연산 결과를 쉼표로 구분해 반환하므로 자동으로 튜플이 생성되고, `func(3, 4)`의 결과가 출력됩니다.
* `f1`은 괄호로 감싼 튜플을 반환하는 람다 식이며, `f2`는 대괄호로 감싼 리스트를 반환하는 람다 식입니다.
* 각각 `(3, 4)`를 인자로 호출해 튜플과 리스트 형태의 사칙연산 결과를 출력합니다.

> 핵심 내용
* tuple, list등 Container도 lambda 식의 return 값이 될 수 있다. ( tuple시 (), list시 [], set시 {} )

> 실행 결과
```
(7, -1, 12, 0.75)
(7, -1, 12, 0.75)
[7, -1, 12, 0.75]
```

## 3. min 함수의 비교 대상 지정

### 예제 4 : 다음 코드의 동작을 분석하라

> Source Code

$$\text{4 - 1}$$
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

min_item = min(t)
print('min =', min_item)
```
> 코드 흐름 분석
* 다중 튜플을 `t`로 정의합니다.
* `key` 없이 `min(t)`를 호출하면 각 튜플의 첫 번째 요소(문자열 이름)를 사전순으로 비교해 `('apple', 600, 'red')`를 선택합니다.
* `min_item`을 출력합니다.
> 실행 결과
```
min = ('apple', 600, 'red')
```

$$\text{4 - 2}$$
```py
def func(x) :
    print(x, x[1])
    return x[1]
    
t = ((10, 'kim'),(21, 'choi'),(8, 'song'))

print('min #1 =', min(t))
print('min #2 =', min(t, key = func))
```
> 코드 흐름 분석
* `func(x)`는 전달받은 튜플 `x`와 두 번째 요소 `x[1]`을 출력한 뒤 `x[1]`을 반환합니다.
* `t`를 정의한 뒤 `min(t)`로 첫 번째 요소 기준 최솟값 `(8, 'song')`을 출력합니다.
* `min(t, key = func)`는 각 요소를 `func`에 통과시켜 반환된 문자열(`'kim'`, `'choi'`, `'song'`) 기준으로 최솟값을 찾습니다. *(참고: 실제 실행 시 키 기준 최솟값은 `'choi'`인 `(21, 'choi')`가 되어야 하나, 원본 출력 예시에는 오타가 반영되어 있습니다.)*

> 실행 결과
```
min #1 = (8, 'song')
(10, 'kim') kim
(21, 'choi') choi
(8, 'song') song
min #2 = (21, 'choi')
```

## 4. min, max 함수의 key Parameter
* min, max 함수는 대소 비교를 위하여 key parameter에 함수를 전달 할 수 있다.
* key로 전달된 함수 리턴 값이 동일한 경우 순서상 앞의 item을 선정한다.
  * 따라서 comp2 함수가 x[1]을 리턴하므로 리턴 값은 각각 500, 600, 500이 된다
    * 이 중 0번, 2번 item이 500으로 최소 값이지만 순서상 앞에 있는 ('banana', 500, 'yellow')를 택한다

### 예제 5 : 튜플들의 두 번째 item(가격)을 기준으로 최대, 최소 값을 
> Source Code
```py
def comp1(x) : return x[0]
def comp2(x) : return x[1]
def comp3(x) : return x[1], x[2]
    
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

print( min(t, key = comp1), max(t, key = comp1) )
print( min(t, key = comp2), max(t, key = comp2) )
print( min(t, key = comp3), max(t, key = comp3) )
```
> 코드 흐름 분석
* `comp1`, `comp2`, `comp3`는 각각 튜플의 첫 번째 값, 두 번째 값, `(두 번째 값, 세 번째 값)` 튜플을 비교 키로 반환합니다.
* `comp1` 기준으로는 이름 사전순으로 `apple` 최소, `kiwi` 최대가 선택됩니다.
* `comp2` 기준으로는 가격(`500`, `600`, `500`)으로 비교하며, 동점인 `500` 중 앞선 `banana`가 최소, `apple`이 최대가 됩니다.
* `comp3` 기준으로는 `(가격, 색상)` 튜플로 비교해 `(500, 'brown')`인 `kiwi`가 최소, `(600, 'red')`인 `apple`이 최대가 됩니다.

> 핵심 내용
* min, max 함수는 key parameter로 비교 대상을 지정할 수 있다
  * key 대상은 함수, lambda 등 return

> 실행 결과
```
('apple', 600, 'red') ('kiwi', 500, 'brown')
('banana', 500, 'yellow') ('apple', 600, 'red')
('kiwi', 500, 'brown') ('apple', 600, 'red')
```

## 5. sorted 함수의 정렬 기준 전달
* sorted 함수도 reverse 이외에도 ket parameter가 있다.
  * reverse = True면 역순 정렬, key는 정렬하기 위한 대소비교 함수를 제공

### 예제 7 : 다음 코드를 실행하여 sorted 함수의 key parameter를 이해하라
> Source Code
```py
x = [('apple','red',500),('kiwi','brown',300),('banana','yellow',300)]

y1 = sorted(x, key = lambda a : a[0], reverse = True)
y2 = sorted(x, key = lambda a : a[1])
y3 = sorted(x, key = lambda a : a[2])
y4 = sorted(x, key = lambda a : (a[2], a[0]))

print(x, y1, y2, y3, y4, sep = '\n')
```

> 코드 흐름 분석
* 원본 리스트 `x`는 변경하지 않고 `sorted()`로 새 정렬 리스트 `y1`~`y4`를 생성합니다.
* `y1`: 첫 번째 요소(이름) 기준 내림차순 정렬(`kiwi` → `banana` → `apple`).
* `y2`: 두 번째 요소(색상) 기준 오름차순 정렬(`brown` → `red` → `yellow`).
* `y3`: 세 번째 요소(가격) 기준 오름차순 정렬(동점 `300`은 입력 순서 유지).
* `y4`: `(가격, 이름)` 복합 키로 정렬해 `300`인 항목 중 `banana`가 `kiwi`보다 앞에 오도록 정렬합니다.

> 실행 결과
```
[('apple', 'red', 500), ('kiwi', 'brown', 300), ('banana', 'yellow', 300)]
[('kiwi', 'brown', 300), ('banana', 'yellow', 300), ('apple', 'red', 500)]
[('kiwi', 'brown', 300), ('apple', 'red', 500), ('banana', 'yellow', 300)]
[('kiwi', 'brown', 300), ('banana', 'yellow', 300), ('apple', 'red', 500)]
[('banana', 'yellow', 300), ('kiwi', 'brown', 300), ('apple', 'red', 500)]
```


## 실습 모음

### 실습[EX1] 1. f1 ~ f4 함수와 동일한 동작이 되도록 l1 ~ l4를 lambda로 설계하라

> Source Code

f1 ~ f4
```py
a = 10

def f1() : print(1)
def f2() : print(a + 1)
def f3(x, y) : print(max(x, y))
def f4(x, y) : return x + y

f1()
f2()
f3(5, 10)
print(f4(5, 10))
```

l1 ~ l4
```py
a = 10
l1 = lambda : print(1)
l2 = lambda : print(a + 1)
l3 = lambda x, y : print(max(x, y))
l4 = lambda x, y : (x + y)

l1()
l2()
l3(5, 10)
print(l4(5, 10))
```
> 코드 흐름 분석
* 전역 변수 `a = 10`을 두고, 인자 없음/외부 변수 참조/두 인자 최댓값 출력/두 인자 합 반환 기능을 각각 일반 함수(`f1`~`f4`)와 람다(`l1`~`l4`)로 구현합니다.
* `l1`, `l2`, `l3`는 내부에서 `print`를 호출하므로 반환값이 `None`이고, `l4`는 `x + y`를 반환하므로 `print(l4(5, 10))`으로 `15`를 출력합니다.

> 함수 - 식 비교
* f1() : print(1) - lambda : print(1)
* f2() : print(a + 1) - lambda : print(a + 1)
* f3(x, y) : print(max(x, y)) - lambda x, y : print(max(x, y))
* f4(x, y) : return x + y - lambda x, y : (x + y)


> 실행 결과
```
1
11
10
15
```

### 실습[EX6] 2. 다음 코드의 함수 comp1, comp2, comp3를 lambda로 구현하라
* 박스 부분에 comp1 ~ comp3에 해당하는 역할의 함수를 변경하면 된다

> Template Code
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

print( min(t, key =                              ) ) # key = comp1 기능 
print( min(t, key =                              ) ) # key = comp2 기능
print( min(t, key =                              ) ) # key = comp3 기능
```

> Source Code
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

print( min(t, key = lambda x : x[0] ) ) # key = comp1 기능 
print( min(t, key = lambda x : x[1] ) ) # key = comp2 기능
print( min(t, key = lambda x : (x[1], x[2]) ) ) # key = comp3 기능
```

> 코드 흐름 분석
* 튜플 `t`의 각 요소 `x`에 대해 `key`를 `lambda` 식으로 직접 지정해 `min()`을 세 번 호출합니다.
* 첫 번째는 이름(`x[0]`), 두 번째는 가격(`x[1]`), 세 번째는 `(가격, 색상)` 튜플을 기준으로 최솟값을 뽑아 출력합니다.

> 실행 결과
```
('apple', 600, 'red')
('banana', 500, 'yellow')
('kiwi', 500, 'brown')
```

### 실습[EX8] 3. 입력된 모든 실수 값들을 정수화(round) 후 제곱한 값을 구하라
* map함수는 한번만 사용
> Template Code X

> Source Code
```py
print(*map(lambda x: round(float(x)) ** 2, input().split()))
```

> 코드 흐름 분석
* `input().split()`으로 입력 문자열을 공백 기준 토큰 리스트로 분리합니다.
* `map`이 각 토큰 `x`를 `float(x)`로 실수 변환 → `round()`로 반올림 → `** 2`로 제곱한 값을 순차 생성합니다.
* `*` 언패킹으로 결과를 공백 구분해 한 줄로 출력합니다.

> 실행 결과
```
12.3 3.4 -5.18 4 -20.1
144 9 25 16 400
```


### 실습[EX9] 4. 와인 제조코드를 보고 오래된 와인을 찾는 코드를 구현하라
* N개의 와인 제조코드가 한 줄로 공백으로 분리되어 입력된다.
  * 제조코드 : lot[1] + date[6] + num[1]
    * 제조일이 빠를 수록 오래된 와인이며 제조일이 같으면 lot, num 순으로 빠른 것을 택한다
  * min 또는 max 함수와 lambda를 이용하여 구현하라

> Template Code X

> Source Code
```py
code = sorted(input().split(), key = lambda x : (x[1:7], x[0], x[7]))
print(code[0])
```
> 코드 흐름 분석
* 입력된 제조코드 문자열들을 공백 단위로 나눈 뒤 `sorted()`로 정렬해 `code`에 저장합니다.
* 정렬 키 `(x[1:7], x[0], x[7])`는 제조일(`1:7`)을 최우선으로, 같으면 맨 앞 문자(`x[0]`), 마지막 문자(`x[7]`) 순으로 오름차순 정렬합니다.
* 정렬된 리스트의 첫 번째 요소 `code[0]`를 출력해 가장 오래된 코드를 반환합니다.

> 실행 결과
```
a201811x b201810t s190909n t190908y a190910z a190908y # 입력
a190908y # 출력
```

* 비교 시 숫자 부분의 타입에 따라 결과가 달라진다. - int는 숫자의 크기, str은 앞자리 수 부터

### 실습[EX10] 5. 조건에 맞게 제품 창고를 정리하는 프로그램을 설계하라
* 제품의 목록은 튜플 형식의 문자열로 입력된다. (eval 이용)
  * 튜플의 데이터는 모델명, 제조년도, 생산월 순서로 되어 있다
  * 창고에 정렬하여 저장한 뒤 결과를 튜플로 인쇄
* 기준 : 제조연도 빠른순 - 생산월 늦은순 - 입력 순서순

> Template Code
```py
x = eval(input())
```

> Source Code
```py
x = tuple(sorted(eval(input()), key=lambda y: (y[1], -y[2])))

print(x)
```

> 코드 흐름 분석
* `eval(input())`으로 입력 문자열을 중첩 튜플 구조로 평가해 가져옵니다.
* `sorted()`에 `key=lambda y: (y[1], -y[2])`를 넘겨 제조년도(`y[1]`) 오름차순, 동률 시 생산월(`y[2]`) 내림차순으로 정렬합니다(파이썬 정렬의 안정성 덕분에 동률 시 입력 순서 유지).
* `tuple()`로 변환해 `x`에 저장한 뒤 출력합니다.

> 실행 결과
```
(('x720', 2012, 6), ('x730', 2012, 8), ('y6200', 2013, 1), ('a210', 2012, 8))
(('x730', 2012, 8), ('a210', 2012, 8), ('x720', 2012, 6), ('y6200', 2013, 1))
```
