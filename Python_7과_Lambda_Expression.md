# 7과. Lambda Expression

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
* 다중 튜플을 t로 정의
* min_item에 t에서 가장 작은 tuple 선택 후 저장
* min_item 출력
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
* 다중 튜플로 t 정의
* 함수 func 정의 
  * param = x
  * print(x, x[1]) : x값, x의 두 번째 요소 출력
  * x의 두 번째 요소 반환
* min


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

> 코드 흐름 해설
* `sqr` 함수를 정의합니다.
* 계산 결과를 호출 측으로 반환하고 함수를 종료합니다.
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.
* `print`로 결과를 출력합니다.
* 익명 함수(`lambda`)를 정의하거나 인자로 전달합니다.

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

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `f1` 함수를 정의합니다.
* `f2` 함수를 정의합니다.
* `f3` 함수를 정의합니다.
* `f4` 함수를 정의합니다.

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

> 코드 흐름 해설
* 익명 함수(`lambda`)를 정의하거나 인자로 전달합니다.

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

> 실행 결과
```
(('x720', 2012, 6), ('x730', 2012, 8), ('y6200', 2013, 1), ('a210', 2012, 8))
(('x730', 2012, 8), ('a210', 2012, 8), ('x720', 2012, 6), ('y6200', 2013, 1))
```
