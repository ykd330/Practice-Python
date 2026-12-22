# 9과. 제어문, 반복문

## 목차

- [9과. 제어문, 반복문](#9과-제어문-반복문)
  - [목차](#목차)
  - [1. if문의 구성](#1-if문의-구성)
    - [예제 1 : 다음 if 문으로 작성된 코드의 인쇄 결과를 예측하라](#예제-1--다음-if-문으로-작성된-코드의-인쇄-결과를-예측하라)
  - [2. ( if ~ else ), ( if ~ elif ~ else )](#2--if--else---if--elif--else-)
    - [예제 2 : 다음 else 문이 사용된 코드의 인쇄 결과를 예측하라](#예제-2--다음-else-문이-사용된-코드의-인쇄-결과를-예측하라)
    - [예제 3 : 다음 두 코드의 결과를 비교하고 elif의 동작을 이해하라](#예제-3--다음-두-코드의-결과를-비교하고-elif의-동작을-이해하라)
  - [3. Pass문](#3-pass문)
    - [예제 4: 다음 코드의 오류 원인을 분석하라](#예제-4-다음-코드의-오류-원인을-분석하라)
  - [4. for문](#4-for문)
    - [예제 9 : 다음 코드의 인쇄 결과를 예측하라](#예제-9--다음-코드의-인쇄-결과를-예측하라)
  - [5. Target List Unpack](#5-target-list-unpack)
    - [예제 10 : 다음 코드의 인쇄 결과를 예측하라](#예제-10--다음-코드의-인쇄-결과를-예측하라)
  - [6. 이중 for문](#6-이중-for문)
    - [예제 14 : 다음 이중 for문을 이용한 코드를 분석하라](#예제-14--다음-이중-for문을-이용한-코드를-분석하라)
  - [7. 이차원 튜플의 item 인쇄](#7-이차원-튜플의-item-인쇄)
    - [예제 16 : 다음 이차원 튜플의 내용을 인쇄하는 코드를 분석하라](#예제-16--다음-이차원-튜플의-내용을-인쇄하는-코드를-분석하라)
  - [8. break, continue 동작](#8-break-continue-동작)
    - [예제 18 : 다음 코드의 인쇄 결과를 예측하라](#예제-18--다음-코드의-인쇄-결과를-예측하라)
  - [9. for ~ else문](#9-for--else문)
    - [예제 21 : 소수를 판별하는 prime 함수의 동작을 이해하라](#예제-21--소수를-판별하는-prime-함수의-동작을-이해하라)
  - [10. for문 안의 변수 유의사항](#10-for문-안의-변수-유의사항)
    - [예제 22 :다음 코드의 실행 결과를 예측하라](#예제-22-다음-코드의-실행-결과를-예측하라)
  - [11. While 문의 구성](#11-while-문의-구성)
    - [예제 23 : 다음 코드에 동작을 분석하라](#예제-23--다음-코드에-동작을-분석하라)
  - [12. While 문의 활용](#12-while-문의-활용)
    - [예제 24 : while문에 의한 무한 루프 형성](#예제-24--while문에-의한-무한-루프-형성)
  - [실습 모음](#실습-모음)
    - [실습\[EX6\] 1. 2, 3, 5 배수면 각각 2, 3, 5를 그 외는 0을 리턴하는 함수를 설계하라](#실습ex6-1-2-3-5-배수면-각각-2-3-5를-그-외는-0을-리턴하는-함수를-설계하라)
    - [실습\[EX7\] 2. 성적 기준에 따라 점수를 넣으면 학점을 리턴하는 함수를 설계하라](#실습ex7-2-성적-기준에-따라-점수를-넣으면-학점을-리턴하는-함수를-설계하라)
    - [실습\[EX8\] 3. 다음 조건에 맞는 주차장 요금 계산하는 코드를 설계하라](#실습ex8-3-다음-조건에-맞는-주차장-요금-계산하는-코드를-설계하라)
    - [실습\[EX11\] 4. 전달 받은 iterable의 item들의 합계를 return하는 함수를 설계하라](#실습ex11-4-전달-받은-iterable의-item들의-합계를-return하는-함수를-설계하라)
    - [실습\[EX12\] 5. 입력 받은 이름이 있는 위치를 모두 인쇄하는 코드를 설계하라](#실습ex12-5-입력-받은-이름이-있는-위치를-모두-인쇄하는-코드를-설계하라)
    - [실습 \[EX13\] 6. 다음 코드의 동작을 분석하고 순수한 for loop로 재설계하라](#실습-ex13-6-다음-코드의-동작을-분석하고-순수한-for-loop로-재설계하라)
    - [실습\[EX15\] 7. print 한번에 \*은 하나만 인쇄하여 다음과 같이 인쇄하도록 하라](#실습ex15-7-print-한번에-은-하나만-인쇄하여-다음과-같이-인쇄하도록-하라)
    - [실습\[EX17\] 8. 행과 열을 바꿔 다음과 같이 인쇄되도록 이중 for loop로 구현하라](#실습ex17-8-행과-열을-바꿔-다음과-같이-인쇄되도록-이중-for-loop로-구현하라)
    - [실습\[EX19\] 9. 최대 10개를 담을 수 있는 알밤 바구니에 알밤들을 담으려 한다](#실습ex19-9-최대-10개를-담을-수-있는-알밤-바구니에-알밤들을-담으려-한다)
    - [실습\[EX20\] 10. 알밤을 종류별로 구분하여 각각의 바구니에 담고자 한다](#실습ex20-10-알밤을-종류별로-구분하여-각각의-바구니에-담고자-한다)
    - [실습\[EX25\] 11. 조건에 맞는 입력이 들어올 때 까지 입력 받기](#실습ex25-11-조건에-맞는-입력이-들어올-때-까지-입력-받기)



## 1. if문의 구성
* if문 조건식 :
  * if 조건식 : 수행문
  * C언어의 if(조건식) { 수행문 }과 동일
  * **들여쓰기가 중요 : C언어의 { }와 동일한 역할**

### 예제 1 : 다음 if 문으로 작성된 코드의 인쇄 결과를 예측하라
> Source Code
```py
a, b = 10, 20

if a: print('[1]')

print('[2]')

if a != b:
    print('[3]')
    
print('[4]')

if a > b:
    print('[5]')
    print('[6]')
    
print('[7]')
```
> 코드 흐름 분석
* a, b = 10, 20: 변수 a에 10, b에 20을 저장합니다.

* if a: print('[1]'): a는 10(0이 아닌 값)이므로 참(Truthy)으로 평가되어 '[1]'을 출력합니다. 한 줄짜리 if문으로 정상 동작합니다.

* print('[2]'): 조건문과 무관하게 항상 실행되어 '[2]'를 출력합니다.

* if a != b:: 10 != 20이 True이므로 들여쓰기된 블록의 print('[3]')이 실행됩니다.

* print('[4]'): 들여쓰기가 없으므로 조건문 바깥 코드이며, 항상 실행되어 '[4]'를 출력합니다.

* if a > b:: 10 > 20이 False이므로 들여쓰기된 두 줄(print('[5]'), print('[6]'))은 모두 건너뜁니다.

* print('[7]'): 조건문 바깥 코드이므로 항상 실행되어 '[7]'을 출력합니다.
> 실행 결과
```
[1]
[2]
[3]
[4]
[7]
```

## 2. ( if ~ else ), ( if ~ elif ~ else )
* if else :
  * if 조건식 : 수행문1<br>else : 수행문2
    * -> 조건식이 참이면 수행문 1 수행, 거짓이면 수행문 2 수행
* if는 참인 경우 모두 수행, elif는 제일 먼저 참인 경우 하나만 수행
### 예제 2 : 다음 else 문이 사용된 코드의 인쇄 결과를 예측하라
> Source Code
```py
a, b = 10, 20

if a > b: print('[1]')
else: print('[2]')

print('[3]')
```
> 코드 흐름 분석
* a, b = 10, 20: 변수 a에 10, b에 20을 저장합니다.

* if a > b: print('[1]'): 10 > 20이 False이므로 if 블록의 print('[1]')은 건너뜁니다.

* else: print('[2]'): 앞선 if 조건이 거짓이므로 else 블록이 실행되어 '[2]'를 출력합니다.

* print('[3]'): 조건문 바깥 코드이므로 항상 실행되어 '[3]'을 출력합니다.
> 실행 결과
```
[2]
[3]
```
### 예제 3 : 다음 두 코드의 결과를 비교하고 elif의 동작을 이해하라
> Source Code
```py
# code 1
a, b = 10, 20

if a > b: print('[1]')
if a < b : print('[2]')
if a != b : print('[3]')
# code 2
a, b = 10, 20

if a > b: print('[1]')
elif a < b : print('[2]')
elif a != b : print('[3]')
else: print('[4]')
```
> 코드 흐름 분석
* code 1
  * a, b = 10, 20: 변수 a에 10, b에 20을 저장합니다.
  * if a > b: print('[1]'): 10 > 20이 False이므로 if 블록의 print('[1]')은 건너뜁니다.
  * else: print('[2]'): 앞선 if 조건이 거짓이므로 else 블록이 실행되어 '[2]'를 출력합니다.
  * print('[3]'): 조건문 바깥 코드이므로 항상 실행되어 '[3]'을 출력합니다.
* code 2
  * a, b = 10, 20: 변수 a에 10, b에 20을 저장합니다.
  * if a > b: print('[1]'): 10 > 20이 False이므로 건너뜁니다.
  * elif a < b : print('[2]'): 10 < 20이 True이므로 '[2]'를 출력하고, 전체 if-elif-else 블록을 즉시 빠져나갑니다.
  * elif a != b : print('[3]'): 10 != 20 자체는 참이지만, 앞선 elif a < b 조건이 이미 참으로 실행되었기 때문에 평가조차 하지 않고 건너뜁니다.
  * else: print('[4]'): 앞선 조건 중 하나가 실행되었으므로 건너뜁니다.

> 실행 결과
```
# code 1
[2]
[3]
# code 2
[2]
```

## 3. Pass문
* 고의로 문장이 들어갈 부분을 비어놓음을 표시하여 실행 시 문법적 오류가 발생하는 것을 방지
  * class, 함수, if, for 등 상관 없이 들여쓰기 후 문장이 필요한 곳을 비워둘 때 주로 사용
  * pass는 프로그램 어디에든 올 수 있으며 코드 실행 시 무시된다
### 예제 4: 다음 코드의 오류 원인을 분석하라
> Source Code
```py
if True :
    print('[1]')
else:

print('[2]')
```
> 실행 결과
```
SyntaxError: invalid syntax. Perhaps you forgot a comma?
```
> 오류 발생 원인
* 문장이 필요한 부분에 문장이 없을 경우 오류 출력

## 4. for문
* for 문은 특정 문을 반복적으로 수행할 경우 사용된다.
  * for문 : for target in iterable : 수행문
  * iterable에서 item을 순차적으로 target에 전달 후 수행문 수행
### 예제 9 : 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
for i in range(10) :
    print(i)

print('end')

t = ("kim", "lee", "park", "lew")
for i in range(len(t)) : print(t[i])
for x in t : print(x)

l = [(1,2), (3,4), (5,6), (7,8)]

for x in l :
    print(x)
```
> 코드 흐름 분석

* for i in range(10) : print(i): range(10)이 생성하는 0부터 9까지의 정수를 i에 차례대로 대입하며 한 줄에 하나씩 출력합니다.

* print('end'): 첫 번째 반복문이 완전히 끝난 뒤, 들여쓰기 바깥에 있는 코드이므로 'end'를 한 번 출력합니다.

* t = ("kim", "lee", "park", "lew"): 문자열 4개를 담은 튜플 t를 생성합니다.

* for i in range(len(t)) : print(t[i]): len(t)는 4이므로 range(4)(0, 1, 2, 3)를 순회하며 인덱스 t[i]로 튜플의 각 요소에 접근해 출력합니다.

* for x in t : print(x): 인덱스를 거치지 않고 튜플 t의 요소 자체를 x에 하나씩 직접 꺼내어 출력합니다(위 반복문과 결과는 동일).

* l = [(1,2), (3,4), (5,6), (7,8)]: 2개의 정수로 이루어진 튜플 4개를 원소로 갖는 리스트 l을 생성합니다.

* for x in l : print(x): 리스트 l을 순회하며 각 원소(튜플 자체)를 x에 담아 (1, 2)부터 (7, 8)까지 한 줄에 하나씩 출력합니다.

> 실행 결과
```
0
1
2
3
4
5
6
7
8
9
end
kim
lee
park
lew
kim
lee
park
lew
(1, 2)
(3, 4)
(5, 6)
(7, 8)
```

## 5. Target List Unpack
* for문의 target list는 iterable의 item으로 binding되는 변수이다.
  * target list는 unpack, 부분 unpack 등이 모두 가능

### 예제 10 : 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
t1 = ((1,2),'AB', ['hello', 100], (3.14, 'pi'))
t2 = ([1,2,3,4],('kim','lee','park'),(-1, -2))

for a, b in t1 :
    print(a, b)

for a, b, *c in t2 :
    print(a, b, c)

for a, *b, c in t2 :
    print(a, b, c)

for i, x in enumerate('ABCD') :
    print(i, x)
```
> 코드 흐름 분석
* t1 = ((1,2),'AB', ['hello', 100], (3.14, 'pi')): 각각 길이가 2인 이터러블 객체 4개(튜플, 문자열, 리스트, 튜플)를 원소로 갖는 튜플 t1을 생성합니다.

* t2 = ([1,2,3,4],('kim','lee','park'),(-1, -2)): 길이가 각각 4, 3, 2인 이터러블 객체 3개를 원소로 갖는 튜플 t2를 생성합니다.

* for a, b in t1 : print(a, b): t1의 각 원소를 꺼내면서 언패킹(Unpacking)하여 첫 번째 요소는 a, 두 번째 요소는 b에 대입한 뒤 출력합니다. 문자열 'AB'도 시퀀스이므로 'A', 'B'로 분리됩니다.

* for a, b, *c in t2 : print(a, b, c): 앞의 두 요소를 각각 a, b에 넣고, 나머지 요소를 모두 리스트로 묶어 c에 담습니다. 마지막 원소 (-1, -2)처럼 남는 요소가 없으면 c는 빈 리스트([])가 됩니다.

* for a, *b, c in t2 : print(a, b, c): 첫 번째 요소는 a, 마지막 요소는 c에 넣고, 중간에 남는 모든 요소를 리스트로 묶어 b에 담습니다. 마지막 원소 (-1, -2)는 중간에 남는 요소가 없으므로 b는 빈 리스트([])가 됩니다.

* for i, x in enumerate('ABCD') : print(i, x): enumerate('ABCD')가 (0, 'A'), (1, 'B'), (2, 'C'), (3, 'D') 형태의 튜플 쌍을 순차 생성하며, 이를 i(인덱스)와 x(문자)로 언패킹해 출력합니다.


> 실행 결과
```
1 2
A B
hello 100
3.14 pi
1 2 [3, 4]
kim lee ['park']
-1 -2 []
1 [2, 3] 4
kim ['lee'] park
-1 [] -2
0 A
1 B
2 C
3 D
```

## 6. 이중 for문

### 예제 14 : 다음 이중 for문을 이용한 코드를 분석하라
> Source Code
```py
for i in range(5) :
    for j in range(5) :
        print('*', end = '')
    print()
```

> 실행 결과
```
*****
*****
*****
*****
*****
```

## 7. 이차원 튜플의 item 인쇄

### 예제 16 : 다음 이차원 튜플의 내용을 인쇄하는 코드를 분석하라
* 인쇄는 item 한 번 찍을 때마다 공백을 넣어서 인쇄되게 end=''을 이용한다.
> Source Code - index
```py
t = ((1,2,3),(4,5),(6,7,8,9))

for i in range(len(t)) :
    for j in range(len(t[i])) :
        print(t[i][j], end = ' ')
```
> 코드 흐름 분석

* t = ((1,2,3),(4,5),(6,7,8,9)): 길이가 서로 다른(3, 2, 4) 튜플 3개를 담은 2차원 튜플 t를 생성합니다.

* for i in range(len(t)) :: len(t)는 3이므로 바깥 루프 변수 i가 행 인덱스 0, 1, 2를 순회합니다.

* for j in range(len(t[i])) :: 각 행 t[i]의 길이에 맞춰 안쪽 루프 변수 j가 열 인덱스를 순회합니다.

* i = 0 → range(3) (j = 0, 1, 2)

* i = 1 → range(2) (j = 0, 1)

* i = 2 → range(4) (j = 0, 1, 2, 3)

* print(t[i][j], end = ' '): t[i][j]로 해당 위치의 값을 꺼내 공백으로 구분하여 출력합니다. (행이 바뀔 때 별도의 print()가 없으므로 모든 값이 한 줄에 이어집니다.)

>Source Code - item
```py
t = ((1,2,3),(4,5),(6,7,8,9))

for y in t :
    for x in y :
        print(x, end = ' ')
```
> 코드 흐름 분석

* t = ((1,2,3),(4,5),(6,7,8,9)): 동일한 2차원 튜플 t를 생성합니다.

* for y in t :: 인덱스를 거치지 않고 t의 각 행(내부 튜플)을 y에 직접 담아 순회합니다.

* 1회차: y = (1, 2, 3)

* 2회차: y = (4, 5)

* 3회차: y = (6, 7, 8, 9)

* for x in y :: 현재 행 y의 개별 원소를 x에 직접 하나씩 꺼내 순회합니다.

* print(x, end = ' '): 꺼낸 값 x를 공백으로 구분하여 한 줄에 출력합니다.

> 실행 결과
```
1 2 3 4 5 6 7 8 9 
```

## 8. break, continue 동작
* break 문 : 반복을 중지하고 loop를 탈출한다
* continue 문 : 나머지 코드 수행을 그만 두고 다시 for로 되돌아 간다.

* 일반적으로 comprehension, map, filter보다 for가 유리한 경우
  * 반복할 내용에 문장이 있거나 큰 코드를 여러 번 반복할 때
  * 반복 중에 어떤 조건이 발생하면 반복을 종료할 때 -> break, continue 등 사용
  * 반복하면서 조건에 따라 분류 또는 다른 동작을 수행할 때

### 예제 18 : 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
for i in range(10) :
    if i > 7 : break
    if not i % 3 : continue
    print(i)
print('end => ', i)
```
> 코드 흐름 분석
* for i in range(10) :: 변수 i에 0부터 9까지의 정수를 차례대로 대입하며 반복합니다.

* if i > 7 : break: i가 8이 되면 조건이 True가 되어 break가 실행되고 반복문을 즉시 종료합니다. (단, 종료 시점에 i는 8인 상태로 남습니다.)

* if not i % 3 : continue: i를 3으로 나눈 나머지가 0(즉, 0 또는 3의 배수)이면 not 0이 True가 되어 continue가 실행됩니다. 아래의 print(i)를 건너뛰고 다음 반복으로 바로 이동합니다.

* print(i): 위 두 조건에 걸리지 않은 값(1, 2, 4, 5, 7)만 출력합니다.

* print('end => ', i): 반복문이 break로 빠져나온 직후 실행되며, 마지막으로 i에 저장되어 있던 값 8이 함께 출력됩니다.

> 실행 결과
```
1
2
4
5
7
end =>  8
```

## 9. for ~ else문
* for의 반복이 break로 인한 중단 없이 정상 종료되면 else가 실행된다.
  * break로 인해 중단되면 실행되지 않는다.

### 예제 21 : 소수를 판별하는 prime 함수의 동작을 이해하라
> Source Code
```py
def prime(n):
    for i in range(2, n):
        if not n%i:
            print('no prime', n)
            break
    else : print('prime', n)    

prime(2)
prime(7)
prime(15)	
```
> 코드 흐름 분석
* def prime(n):: 정수 n이 소수인지 판별하는 함수를 정의합니다.

* for i in range(2, n):: 2부터 n - 1까지의 수로 n을 차례대로 나누어 봅니다.

* if not n % i:: n을 i로 나눈 나머지가 0(나누어떨어짐)이면 약수가 존재하므로 소수가 아닙니다. 'no prime', n을 출력하고 break로 반복문을 즉시 종료합니다.

* else : print('prime', n): 파이썬의 for ~ else 구문입니다. 이 else 블록은 for문이 break를 만나지 않고 끝까지 정상 완료되었을 때만 실행됩니다(중간에 break로 빠져나오면 실행되지 않습니다).

> 실행 결과
```
prime 2
prime 7
no prime 15
```

## 10. for문 안의 변수 유의사항
* for, if 등의 들여쓰기 블록은 별도의 namespace를 생성하지 않는다
* 따라서 들여쓰기 블록에서 사용한 변수와 for의 변수는 동일한 name으로 인식된다.
  * Name resolution 규정에 의하여 쓰기가 발생하면 기존에 있는 name이 갱신된다.

### 예제 22 :다음 코드의 실행 결과를 예측하라
> Source Code
```py
i = 2000
print('[1]', i)

for i in [1,2]:
    print('  [2]', i)
    i = 200
    print('  [3]', i)
print('[4]', i)
```
> 코드 흐름 분석
* i = 2000: 변수 i에 2000을 바인딩합니다.

* print('[1]', i): 현재 i의 값인 2000을 출력합니다 ([1] 2000).

* for i in [1, 2]:: 파이썬의 for문은 별도의 지역 스코프(block scope)를 만들지 않으므로, 기존 전역(또는 현재) 변수 i를 그대로 덮어씌우며 반복합니다.

$1회차$

* i에 리스트의 첫 번째 원소 1이 대입됩니다.

* print('  [2]', i) →   [2] 1 출력

* i = 200: 반복문 내부에서 i에 200을 재대입 합니다.

* print('  [3]', i) →   [3] 200 출력

$2회차$

* for문이 다음 원소 2를 i에 새로 대입합니다(앞선 i = 200은 반복 순회에는 아무 영향을 주지 못합니다).

* print('  [2]', i) →   [2] 2 출력

* i = 200: 다시 i에 200을 재대입합니다.

* print('  [3]', i) →   [3] 200 출력

* print('[4]', i): 반복문이 끝난 뒤에도 i는 사라지지 않고, 마지막으로 대입된 값 200이 그대로 남아 출력됩니다 ([4] 200).

> 실행 결과
```
[1] 2000
  [2] 1
  [3] 200
  [2] 2
  [3] 200
[4] 200
```

## 11. While 문의 구성
* while문 : 조건이 참인 동안 실행이 반복된다
  * while 문 : while 조건식 : 수행문
    * while 조건 : 조건이 참인 동안 실행할 문장, 줄을 바꾸는 경우 들여쓰기를 해야함
* while 문에서도 break, continue, else 문의 사용이 가능

### 예제 23 : 다음 코드에 동작을 분석하라
> Source Code
```py
a = 0

while a < 5 :
    print('[1]', a)
    a += 1
print('[2]', a)

# 22 - 2 Code 
# a = 0

# while a < 5 :
#     if a > 4 : <- while문의 조건 a < 5에 의해 if문의 조건은 만족될 수 없음
#         break
#     print('[1]', a)
#     a += 1
# else :
#     print('[2]', a) <- a = 5가 된 순간 while문이 종료되므로 else문이 실행
# print('[3]', a)
```
> 코드 흐름 분석
* a = 0: 반복 조건에 사용할 변수 a를 0으로 초기화합니다.

* while a < 5 :: 매 회차가 시작될 때마다 조건식 a < 5를 검사합니다.

* 참(True)이면 들여쓰기 블록(print와 a += 1)을 실행합니다.

* 거짓(False)이면 반복문을 즉시 종료합니다.

* print('[1]', a): 현재 a의 값을 출력합니다.

* a += 1: a의 값을 1 증가시켜 다음 회차의 조건 검사로 넘어갑니다.

* print('[2]', a): a가 5가 되어 조건 5 < 5가 거짓(False)으로 판정된 뒤, 반복문을 빠져나와 최종 값 5
> 실행 결과
```
[1] 0
[1] 1
[1] 2
[1] 3
[1] 4
[2] 5
```
## 12. While 문의 활용

### 예제 24 : while문에 의한 무한 루프 형성
```py 
i = 0

while True :
    print(i)
    i += 1
print('EXIT')
```
* CTRL + C를 눌러서 종료

---
## 실습 모음

### 실습[EX6] 1. 2, 3, 5 배수면 각각 2, 3, 5를 그 외는 0을 리턴하는 함수를 설계하라

> Template Code
```py
def compare(num):
    #코드 작성

print('3 =>', compare(3))
print('62 =>', compare(62))
print('25 =>', compare(25))
print('157 =>', compare(157))
```

> Source Code
```py
def compare(num):
    if (num % 2) == 0 : return 2
    if (num % 3) == 0 : return 3
    if (num % 5) == 0 : return 5
    return 0

# def compare(num):
#     if not num % 2 : return 2
#     if not num % 3 : return 3
#     if not num % 5 : return 5
#     return 0

print('3 =>', compare(3))
print('62 =>', compare(62))
print('25 =>', compare(25))
print('157 =>', compare(157))
```
> 구현 의도
* 각 if문에 num % n을 넣어 n의 배수일 경우 0이 나오도록 함
  * num % n이 0일 경우만 각 if문이 실행되도록 함
  * 각 if문에 return을 사용하여 즉시 함수를 종료하도록 함 - 프로세스 최적화

> 코드 흐름 분석
* def compare(num):: 전달받은 정수 num을 위에서부터 순서대로 2, 3, 5로 나누어떨어지는지 검사하는 함수를 정의합니다. 조건이 하나라도 참이면 해당 숫자를 즉시 반환(return)하고 함수를 종료합니다(모두 해당 없으면 0 반환).

* 주석 처리된 버전의 if not num % 2는 나머지(num % 2)가 0(거짓)일 때 not으로 인해 참(True)이 되므로, (num % 2) == 0과 완전히 동일한 동작을 합니다.

* print('3 =>', compare(3)): 3 % 2 == 1(거짓) → 3 % 3 == 0(참)이므로 3을 반환해 3 => 3을 출력합니다.

* print('62 =>', compare(62)): 62 % 2 == 0(참)이므로 바로 2를 반환해 62 => 2를 출력합니다.

* print('25 =>', compare(25)): 25 % 2 == 1(거짓) → 25 % 3 == 1(거짓) → 25 % 5 == 0(참)이므로 5를 반환해 25 => 5를 출력합니다.

* print('157 =>', compare(157)): 2, 3, 5로 모두 나누어떨어지지 않으므로 마지막 return 0이 실행되어 157 => 0을 출력합니다.

> 실행 결과
```
3 => 3
62 => 2
25 => 5
157 => 0
PS C:\Users\
```

### 실습[EX7] 2. 성적 기준에 따라 점수를 넣으면 학점을 리턴하는 함수를 설계하라
* 조건 : { 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D', 60미만 : F}
* 100 초과 또는 0 미만일 경우 "ERROR" 반환
> Template Code
```py
def func(n) :
    

print(func(int(input())))
```
> Source Code
```py
def func(n) :
    d = {  100 : 'A', 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D' }
    if (n > 100) or (n < 0) : return "ERROR"
    if (n < 60) : return 'F'
    n = (n // 10) * 10
    return d[n]

print(func(int(input())))
```

> 구현 의도
* 먼저 조건에 맞게 dictionary를 생성한다 ( d = {...} )
* n이 100이 넘거나 0보다 작을 경우를 검사한다 (if (n > 100) or (n < 0>))
* n이 60보다 작다면 'F'를 return한다 (if (n < 60))
* n의 10의 자리를 추출한다 n = (n // 10) * 10
* d[n]에서 알맞는 학점이 추출된다

> 코드 흐름 분석
* def func(n) :: 정수 점수 n을 받아 학점 문자열(또는 "ERROR")을 반환하는 함수를 정의합니다.

* d = { 100 : 'A', 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D' }: 십의 자리 기준 점수대를 키로, 해당 학점을 값으로 가지는 딕셔너리 d를 생성합니다.

* if (n > 100) or (n < 0) : return "ERROR": 입력값이 유효 범위(0 ~ 100)를 벗어나면 "ERROR"를 즉시 반환하고 함수를 종료합니다.

* if (n < 60) : return 'F': 0 이상 60 미만인 점수는 딕셔너리에 키가 없으므로 'F'를 바로 반환하고 종료합니다.

* n = (n // 10) * 10: 정수 나눗셈(//)으로 일의 자리를 버린 뒤 다시 10을 곱해 60, 70, 80, 90, 100 중 하나의 값으로 내림 변환합니다. (예: 87 → 8 * 10 → 80)

* return d[n]: 변환된 키로 딕셔너리 d에서 대응하는 학점을 찾아 반환합니다.

* print(func(int(input()))): 표준 입력으로 받은 문자열을 정수로 변환해 func()에 넘기고, 반환된 결과를 출력합니다.

> 실행 결과
```
90
A
```

### 실습[EX8] 3. 다음 조건에 맞는 주차장 요금 계산하는 코드를 설계하라
> Template Cide
```py
time = int(input())

print(fee)
```

> Source Code
```py
time = int(input())
def fee(time) : 
    f = 0
    if time < 10 : return 0
    elif time <= 30 : return 500
    elif 30 < time : 
        f = (((time - 1) // 10 )) - 2
        f = 500 + (300 * f)
        if f > 50000 : return 50000
        else : return f 

    
print(fee(time))
# solution Code
# time = int(input())

# if time < 10 :
#     fee = 0
# elif time <= 30 :
#     fee = 500
# else :
#     time -= 30
#     fee = 500 + (time // 10) * 300
    
#     if time % 10 > 0 :
#         fee += 300
#     if fee > 50000 :
#         fee = 50000

# print(fee)
```
> 구현 의도
* fee라는 함수를 설계
  * time이라는 변수를 함수 fee로 전달
  * 10분 미만 조건 검사
  * 10 ~ 30분 사이 조건 검사
  * 30분 이상일 경우 500 + $a$
  * $a$는 1분 이상 지났을 경우 300원을 추가, 각 분의 1 ~ 10 범위는 동일한 가격이므로 time에 - 1
  * 10으로 나눈 값에 - 2를 하여 기본적으로 10분이 추가된 채 계산
* 함수 fee의 리턴 값을 출력 

> 코드 흐름 분석
* time = int(input()): 표준 입력으로 받은 이용 시간(분)을 정수로 변환해 전역 변수 time에 저장합니다.

* def fee(time) :: 이용 시간 time을 받아 주차 요금(또는 이용 요금)을 계산해 반환하는 함수를 정의합니다.

* f = 0: 요금 계산에 사용할 지역 변수 f를 초기화합니다.

* if time < 10 : return 0: 10분 미만이면 무료(0)를 즉시 반환하고 함수를 종료합니다.

* elif time <= 30 : return 500: 10분 이상 30분 이하이면 기본요금 500을 반환합니다.

* elif 30 < time :: 30분을 초과한 경우 추가 요금을 계산합니다.

* f = (((time - 1) // 10 )) - 2: 30분 초과 시 10분 단위로 올림하기 위해 (time - 1) // 10을 계산한 뒤, 기본 30분 구간에 해당하는 2를 빼서 추가 10분 구간 개수를 구합니다.

* 예: 31분 → (30 // 10) - 2 = 3 - 2 = 1 (추가 1구간)

* 예: 40분 → (39 // 10) - 2 = 3 - 2 = 1 (추가 1구간)

* 예: 41분 → (40 // 10) - 2 = 4 - 2 = 2 (추가 2구간)

* f = 500 + (300 * f): 기본요금 500원에 추가 구간당 300원을 곱해 더합니다.

* if f > 50000 : return 50000 / else : return f: 계산된 요금이 최대 한도 50000원을 초과하면 50000을 반환하고, 이하이면 계산된 f를 그대로 반환합니다.

* print(fee(time)): 입력받은 time으로 fee() 함수를 호출해 반환된 요금을 출력합니다.

> 실행 결과
```
601
17900
```

### 실습[EX11] 4. 전달 받은 iterable의 item들의 합계를 return하는 함수를 설계하라
* for loop로 합계를 구해야 하며 Built-in함수인 sum, len을 사용하면 안됨
> Template Code
```py
def my_sum(y) :
 

x = map(int, input().split())
print(my_sum(x))
```

> Source Code
```py
def my_sum(y) :
    s = 0 
    for i in y :
        s += i
    return s

x = map(int, input().split())
print(my_sum(x))
```

> 구현 의도
* x에 정수를 입력 받음 - input으로 받은 숫자형 문자열을 정수형으로 변환 ( map(...) )
* my_sum함수 정의 : parameter는 y
  * 합을 저장할 s 선언 ( s = 0 )
  * y에 저장된 값을 하나씩 i로 꺼내 s에 더함( for i in y : ...)
  * s를 return함
* my_sum함수의 return 값을 출력

> 코드 흐름 분석
* def my_sum(y) :: 이터러블 객체 y를 매개변수로 받아 내부 원소들의 합을 계산해 반환하는 함수를 정의합니다.

  * s = 0: 누적 합을 저장할 지역 변수 s를 0으로 초기화합니다.

  * for i in y : s += i: y에서 원소를 하나씩 꺼내 s에 차례대로 더합니다.

  * return s: 반복문이 끝나면 최종 누적 합 s를 호출 측으로 반환하고 함수를 종료합니다.

* x = map(int, input().split()): 한 줄 입력을 공백 기준으로 나눈 뒤, 각 문자열을 int로 변환하는 규칙을 가진 map 이터레이터 객체를 생성해 x에 바인딩합니다. (이 시점에는 아직 int() 변환이 실행되지 않습니다.)

* print(my_sum(x)):

  * my_sum(x)가 호출되면 for i in y가 실행되는 동안 이터레이터 x에서 정수가 하나씩 지연 평가(lazy evaluation)되어 꺼내지고 s에 더해집니다.

  * 반환된 총합을 print()로 출력합니다. (참고: x는 이터레이터이므로 이 과정에서 모두 소모되어, 이후 x를 다시 순회하면 값이 남아 있지 않습니다.)

> 실행 결과
```
8 10 25 4 30 -7
70
```

### 실습[EX12] 5. 입력 받은 이름이 있는 위치를 모두 인쇄하는 코드를 설계하라
* 튜플 t에 여러 개의 문자열들이 저장되어 있고 찾을 문자열 's'를 입력 받는다
* t에서 문자열 s가 들어있는 인덱스 번호를 모두 인쇄하라
  * 찾고자 하는 문자열 s는 없을 수도 있고, 여러 개일 수도 있으며 모두 찾아야 한다
> Template Code
```py
t = ('kim','lee','park','kim','song','lee')

# 코드 작성
```

> Source Code
```py
t = ('kim','lee','park','kim','song','lee')

# 코드 작성
n = input()
for i, name in enumerate(t) :
    if(name == n) : print(i)

# print(*[i for i, x in enumerate(t) if x == n], sep="\n") <- Generator와 filter를 이용한 식

# p = 0
# for i in range(0, t.count(n)) :
#     f = t.index(s, p)
#     print(f)
#     p = f + 1
```
> 구현의도
* n으로 찾을 이름을 입력받음 ( n = input() )
* enumerate 함수로 list 't'의 각 item에 index를 입력 ( for i, name in  enumerate(t) )
* i, name으로 각각 unpack하여 name == n인 조건을 검사( if(name == n) )
* if문 만족 시 i를 print ( : print(i) )


> 코드 흐름 분석
* t = ('kim','lee','park','kim','song','lee'): 문자열 6개(일부 중복 포함)를 담은 튜플 t를 생성합니다.

* n = input(): 표준 입력으로 찾을 이름 문자열을 한 줄 받아 n에 저장합니다.

* for i, name in enumerate(t) :: enumerate(t)가 (0, 'kim'), (1, 'lee'), (2, 'park'), (3, 'kim'), (4, 'song'), (5, 'lee') 형태의 (인덱스, 이름) 튜플을 순차 생성하며, 이를 i와 name으로 언패킹해 반복합니다.

* if(name == n) : print(i): 현재 순회 중인 name이 입력받은 n과 같으면 해당 인덱스 i를 출력합니다. t.index(n)과 달리 끝까지 순회하므로 중복된 이름이 모두 몇 번 인덱스에 있는지 전부 출력됩니다.


> 실행 결과
```
kim
0
3
```
### 실습 [EX13] 6. 다음 코드의 동작을 분석하고 순수한 for loop로 재설계하라
* 입력 n을 받고 다음 줄에 공백으로 분리된 n개의 정수를 받는다
* 정수 중에서 값이 10 이상인 것을 선별하여 list로 저장한 후 개수와 값들을 인쇄한다
> List comprehension - 기존 코드
```py
l = [x for x in map(int, input().split()) if x >= 10]
```

> Template Code
```py
n = int(input())
x = map(int, input().split())
box = []

# 코드 작성

print(len(box))
print(*box) 
```

> Source Code
```py
n = int(input())
x = map(int, input().split())
box = []

# 코드 작성
for i in x :
    if ( i >= 10) : 
        box.append(i)

print(len(box))
print(*box) 
```

> 구현 의도
* x에 입력된 item들을 하나씩 꺼냄(for i in x)
  * if문으로 i 가 10 이상인 값들을 찾음 ( if( i >= 10) )
    * 10 이상인 i값을 list 'box'에 추가 (box.append(i))

> 코드 흐름 분석
* n = int(input()): 첫 번째 줄에서 입력받을 정수의 개수를 정수로 변환해 n에 저장합니다(이후 코드에서는 사용되지 않고 첫 줄 입력을 소비하는 역할만 합니다).

* x = map(int, input().split()): 두 번째 줄 입력을 공백 기준으로 나눈 뒤, 각 문자열을 int로 변환하는 규칙을 가진 map 이터레이터 객체를 생성해 x에 바인딩합니다.

* box = []: 조건을 만족하는 값들을 모아둘 빈 리스트 box를 생성합니다.

* for i in x :: 이터레이터 x에서 정수를 하나씩 지연 평가(lazy evaluation)로 꺼내 i에 대입하며 반복합니다.

  * if ( i >= 10) :: 현재 값 i가 10 이상인지 검사합니다.

  * box.append(i): 조건이 참이면 box 리스트의 끝에 i를 추가합니다.

* print(len(box)): box에 저장된(10 이상인) 원소의 개수를 출력합니다.

* print(*box): box 리스트를 언패킹(*)하여 저장된 값들을 공백으로 구분해 한 줄로 출력합니다(만족하는 값이 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
5
8 10 25 4 30
3
10 25 30
```

### 실습[EX15] 7. print 한번에 *은 하나만 인쇄하여 다음과 같이 인쇄하도록 하라

<table>
  <thead>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
  </thead>
  <tbody>
    <td><pre><code>
*
**
***
****
*****
    <code></pre></td>
    <td><pre><code>
*****
****
***
**
*
    <code></pre></td>
    <td><pre><code>
    *
   **
  ***
 ****
*****
    <code></pre></td>
    <td><pre><code>
*****
 ****
  ***
   **
    *
    <code></pre></td>
    <td><pre><code>
    *
   ***
  *****
 *******
*********
    <code></pre></td>
  </tbody>
</table>

> 1번 Source Code
```py
for i in range(5) :
    for j in range(i + 1) :
        print('*', end = '')
    print()
```

> 2번 Source Code
```py
for i in range(5) :
    for j in range(5 - i) :
        print('*', end = '')
    print()
```

> 3번 Source Code
```py
for i in range(5) :
    for j in range(5 - (i + 1)) :
        print(' ', end = '')
    for j in range(i + 1) :
        print('*', end = '')
    print()
```

> 4번 Source Code
```py
for i in range(5) :
    for j in range(i) :
        print(' ', end = '')
    for j in range(5 - i) :
        print('*', end = '')
    print()
```

> 5번 Source Code
```py
for i in range(5) :
    for j in range(5 - (i + 1)) :
        print(' ', end = '')
    for j in range(1 + (2 * i)) :
        print('*', end = '')
    print()
```

> 각 코드 흐름도


### 실습[EX17] 8. 행과 열을 바꿔 다음과 같이 인쇄되도록 이중 for loop로 구현하라
> Template Code
```py
t = ((1,2,3,4),(5,6,7,8),(9,10,11,12))

# 코드 작성
```

> Source Code
```py
num = [ len(x) for x in t ]
for k in range(len(num)) :
    for i in range(num[k]) :
        for j in range(len(t)) :
            print(t[j][i], end=" ")
    break
```

### 실습[EX19] 9. 최대 10개를 담을 수 있는 알밤 바구니에 알밤들을 담으려 한다
* 공백으로 분리된 정수 m, n을 입력 받는다
  * m이 n보다 크거나 m이 음수거나 n이 음수일 경우는 "Error"를 출력하고 종료한다
* m ~ n범위의 수 중에서 다음 조건의 알밤을 저장 한다. n도 포함된다
  * 알밤은 3과 5의 공통 배수이고 그 외는 다 쭉정이로 판단한다
  * 바구니는 빈 list로 설계하고 알밤을 발견할 떄마다 추가한다
  * 단, 알밤은 최대 10개 까지만 담을 수 있으며 10개를 담으면 바구니에 저장을 종료해야 한다
* 바구니에 담긴 알밤 수를 인쇄하고 다음 줄에 공백으로 분리하여 값들을 인쇄한다.

> Template Code
```py
m, n = map(int, input().split())
l = []

# 코드 작성
```

> Source Code
```py
m, n = map(int, input().split())
l = []

# 코드 작성
if not m > 0 or not n > 0  or not m < n : # == if m < 0 or n < 0 or m > n
    print("Error")
else :
    for i in range(m, n + 1) :
        if not (i % 3 or i % 5) :
            l.append(i) 
        if len(l) >= 10 :
            break
    print(len(l))
    print(*l)
```

> 구현 의도
* 

> 코드 흐름 분석
* m, n = map(int, input().split()): 한 줄로 입력받은 두 값을 공백 기준으로 나눈 뒤 int로 변환해 각각 m과 n에 저장합니다.

* l = []: 조건을 만족하는 수(15의 배수)를 담을 빈 리스트 l을 생성합니다.

* if not m > 0 or not n > 0 or not m < n ::

* m이 양수가 아니거나(m <= 0), n이 양수가 아니거나(n <= 0), m이 n보다 작지 않으면(m >= n) "Error"를 출력하고 종료합니다.

* else :: 유효한 범위(0 < m < n)일 때 실행됩니다.

* for i in range(m, n + 1) :: m부터 n까지(양 끝 포함) 1씩 증가하며 순회합니다.

* if not (i % 3 or i % 5) ::

  * i % 3 or i % 5는 둘 중 하나라도 나머지가 있으면(0이 아니면) 참(Truthy)이 됩니다.

  * 따라서 앞에 not을 붙이면 i % 3 == 0이고 동시에 i % 5 == 0인 경우(즉, 15의 배수)에만 True가 됩니다.

  * 조건을 만족하면 l.append(i)로 리스트 l에 추가합니다.

  * if len(l) >= 10 : break: 리스트에 모인 15의 배수가 10개에 도달하면 나머지 구간은 더 이상 확인하지 않고 반복문을 즉시 종료합니다.

* print(len(l)): 찾아낸 15의 배수의 개수(최대 10)를 출력합니다.

* print(*l): 리스트 l을 언패킹(*)해 각 값을 공백으로 구분하여 한 줄로 출력합니다(해당하는 수가 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
1 50
3
15 30 45
```

### 실습[EX20] 10. 알밤을 종류별로 구분하여 각각의 바구니에 담고자 한다
* 공백으로 분리된 정수 m, n을 입력 받는다
  * m이 n보다 크거나 m이 음수거나 n이 음수일 경우는 "Error"를 출력하고 종료한다
* m ~ n범위의 수 중에서 다음 조건의 알밤을 저장 한다. n도 포함된다
  * 공주 알밤 : 3의 배수, 수원 알밤 : 5의 배수, 그 이외엔 쭉정이로 취급한다
  * 3과 5의 공통 배수일 경우엔 공주 알밤으로 취급한다
  * 바구니는 빈 list로 설계하고 알밤을 발견할 떄마다 추가한다
* 바구니에 담긴 알밤 수를 인쇄하고 다음 줄에 공백으로 분리하여 값들을 인쇄한다.

> Source Code
```py 
gongju_albam = []
suwon = []

m, n = map(int, input().split())

# 코드 작성
if not m > 0 or not n > 0  or not m < n :
    print("Error")
else :
    for i in range(m, n + 1) :
        if not i % 3:
            gongju_albam.append(i)
            continue 
        if not i % 5:
            suwon.append(i)
            continue 
    print(len(gongju_albam))
    print(*gongju_albam)
    print(len(suwon))
    print(*suwon)
```

> 코드 흐름 분석
* gongju_albam = [] / suwon = []: 3의 배수를 담을 리스트 gongju_albam과 5의 배수(단, 3의 배수 제외)를 담을 리스트 suwon을 각각 빈 리스트로 초기화합니다.

* m, n = map(int, input().split()): 한 줄로 입력받은 두 값을 공백 기준으로 나눈 뒤 int로 변환해 각각 m과 n에 저장합니다.

* if not m > 0 or not n > 0 or not m < n : print("Error"):

* m <= 0이거나 n <= 0이거나 m >= n이면 "Error"를 출력하고 종료합니다.

* else :: 유효한 범위(0 < m < n)일 때 실행됩니다.

* for i in range(m, n + 1) :: m부터 n까지(양 끝 포함) 1씩 증가하며 순회합니다.

* if not i % 3:: i가 3의 배수(i % 3 == 0)이면 gongju_albam.append(i)로 추가한 뒤 continue를 실행합니다.

* continue 때문에 아래의 if not i % 5: 검사는 건너뛰고 다음 반복으로 이동합니다.

* 따라서 15, 30 같은 공배수(15의 배수)는 gongju_albam에만 들어가고 suwon에는 들어가지 않습니다.

* if not i % 5:: 앞선 조건(3의 배수)에 걸리지 않은 수 중에서 5의 배수(i % 5 == 0)이면 suwon.append(i)로 추가한 뒤 continue를 실행합니다.

* print(len(gongju_albam)) / print(*gongju_albam): gongju_albam에 저장된 개수와 원소들을 공백으로 구분해 출력합니다.

* print(len(suwon)) / print(*suwon): suwon에 저장된 개수와 원소들을 공백으로 구분해 출력합니다.

> 실행 결과
```
1 20
6
3 6 9 12 15 18
3
5 10 20
```

### 실습[EX25] 11. 조건에 맞는 입력이 들어올 때 까지 입력 받기
* 글자를 입력 받아서 대문자 "x"가 들어오면 while을 탈출한 후 "EXIT"을 인쇄하라
  * while 문에서도 break, continue, else 문의 사용이 가능하다
* 단, 다른 글자가 입력되면 "ERROR"를 인쇄하고 다시 입력을 받아야 한다.
> Template Code X

> Source Code
```py
while(input() != 'X') :
  print("ERROR")
else :
  print("EXIT")
```

> 코드 흐름 분석
* while(input() != X) :: 매 반복 회차마다 input()으로 문자열을 한 줄 입력받아 변수 X의 값과 다른지(!=) 비교합니다.

* (참고: 현재 코드 그대로 실행하면 X가 따옴표 없는 변수로 취급되므로, 사전에 X = 'exit'처럼 정의되어 있지 않으면 NameError가 발생합니다. 문자 'X' 자체와 비교하려면 'X'로 감싸야 합니다.)

* 조건이 참(True)일 때 (입력값 ≠ X): 들여쓰기 블록의 print("ERROR")를 실행한 뒤, 다시 while 조건식으로 돌아가 다음 입력을 받습니다.

* 조건이 거짓(False)일 때 (입력값 == X): 반복문을 정상적으로 빠져나갑니다.

* else : print("EXIT"): 파이썬의 while ~ else 구문입니다. while문이 중간에 break를 만나지 않고 조건식이 False가 되어 정상 종료되었을 때 실행되며, "EXIT"을 출력합니다.

> 실행 결과
```
a
ERROR
x
ERROR
X
EXIT
```
