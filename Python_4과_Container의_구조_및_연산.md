# 4과. Container의 구조 및 연산

## 목차
- [4과. Container의 구조 및 연산](#4과-container의-구조-및-연산)
  - [1. Container의 구조](#1-container의-구조)
    - [Container의 slot 구조 이해](#container의-slot-구조-이해)
    - [예제 1 : 다음 예제의 인쇄 결과를 분석하고 container의 slot을 이해하라](#예제-1--다음-예제의-인쇄-결과를-분석하고-container의-slot을-이해하라)
    - [str Container의 구조](#str-container의-구조)
    - [예제 2 : str의 구조](#예제-2--str의-구조)
  - [2. 다중 Container의 구조](#2-다중-container의-구조)
    - [예제 3 : 다중 Container의 구조 이해](#예제-3--다중-container의-구조-이해)
  - [3. Mutable Container의 아이템](#3-mutable-container의-아이템)
    - [예제 4 : Mutable Container(list, dict)의 slot 변경](#예제-4--mutable-containerlist-dict의-slot-변경)
    - [예제 5 : Mutable Container(list, set, dict)의 slot 추가](#예제-5--mutable-containerlist-set-dict의-slot-추가)
  - [4. Container의 Multiple Binding](#4-container의-multiple-binding)
    - [예제 6 : 동일한 item들을 갖는 container를 여러 name에 대입한 경우](#예제-6--동일한-item들을-갖는-container를-여러-name에-대입한-경우)
  - [5. Sequence 타입의 {"\*", "+"} 연산](#5-sequence-타입의---연산)
    - [예제 7 : 다음 코드의 결과를 확인하고 생성된 container의 구조를 이해하라](#예제-7--다음-코드의-결과를-확인하고-생성된-container의-구조를-이해하라)
    - [다중 Container의 +, \* 연산](#다중-container의---연산)
    - [예제 8 : 다음 코드의 연산 결과 새로 생성되는 container의 구조를 이해하라](#예제-8--다음-코드의-연산-결과-새로-생성되는-container의-구조를-이해하라)
  - [6. 다중 Container의 \* 연산에 의한 다중 참조](#6-다중-container의--연산에-의한-다중-참조)
    - [예제 9 : 0으로 초기화한 다차원 list를 생성하는 다음 코드의 문제점은?](#예제-9--0으로-초기화한-다차원-list를-생성하는-다음-코드의-문제점은)
  - [7. Sequence 타입의 Slicing 연산](#7-sequence-타입의-slicing-연산)
    - [예제 10 : 다음 예제의 결과를 분석하고 sicing 연산을 이해하라](#예제-10--다음-예제의-결과를-분석하고-sicing-연산을-이해하라)
  - [8. Mutable Sequence 타입 연산 및 Method](#8-mutable-sequence-타입-연산-및-method)
    - [예제 11 : list 연산 및 Method 이해](#예제-11--list-연산-및-method-이해)
  - [9. list copy Method와 copy 모듈의 copy 함수](#9-list-copy-method와-copy-모듈의-copy-함수)
    - [예제 12 : 이중 list를 다양한 방법으로 copy한 다음 코드의 결과를 분석하라](#예제-12--이중-list를-다양한-방법으로-copy한-다음-코드의-결과를-분석하라)
  - [10. Iterable의 item 존재 여부 판단 연산](#10-iterable의-item-존재-여부-판단-연산)
    - [예제 13 : 다음 코드의 동작을 예측하고 in, not in 연산을 이해하라](#예제-13--다음-코드의-동작을-예측하고-in-not-in-연산을-이해하라)



## 1. Container의 구조 

### Container의 slot 구조 이해
> Container는 객체를 저장하는 것이 아니라 객체의 id를 저장
>> 데이터는 slot에 저장한다
>> 값(0, 10, -1, 3.14과 같은 숫자나 문자열 등)을 직접 저장하는 것이 아닌 값을 저장하고 있는 **Object의 주소**를 가리킨다.

### 예제 1 : 다음 예제의 인쇄 결과를 분석하고 container의 slot을 이해하라
> Source code
```py
l = [1, 2, 3, 1]

print(id(1), id(2), id(3, '', sep = '\n'))
print(id, (l, l[0], l[1], l[2], l[3], sep = '\n'))
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과

```
140719237010704 # <- id(1)
140719237010736 # <- id(2)
140719237010768 # <- id(3)

1702041418880 # <- id(l)
140719237010704 # <- id(1) = l[0]
140719237010736 # <- id(2) = l[1]
140719237010768 # <- id(3) = l[2]
140719237010704 # <- id(1) = l[0]
```
* Container l은 list instance[1, 2, 3, 1]의 주소를 가리킨다.
* list instance[1, 2, 3, 1]의 각 값의 자리에는 실제 값이 아닌 값의 주소를 가지고 있다.
* list instance의 각 **slot**에 주소를 저장한다.

### str Container의 구조
> str은 container이므로 slot이 생성되며 개별 글자 객체의 주소(identity)를 갖는다.

### 예제 2 : str의 구조
> Source Code
```py
s = 'AB0A'

print(*map(id, 'AB0'), '', sep = '\n')
print(*map(id, (s, *s)), sep = '\n')
```

> 코드 흐름 해설
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.

> 실행 결과
```
140719237105272 # <- 'A' obj의 주소
140719237105320 # <- 'B' obj의 주소
140719237104456 # <- 'O' obj의 주소

2264924306336 # <- str인 s 의 주소
140719237105272 # <- 'A' obj의 주소
140719237105320 # <- 'B' obj의 주소
140719237104456 # <- 'O' obj의 주소
140719237105272 # <- 'A' obj의 주소
```

## 2. 다중 Container의 구조

### 예제 3 : 다중 Container의 구조 이해

```py
l = [[1,2,3,1],{1,2},1]
print(*map(id, (l, *l)), sep = '\n')
print(*map(len, (l, l[0], l[1])))
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.

```
2206934943040 # <- list인 l의 주소
2206933318784 # <- list인 1[0]의 주소
2206935090560 # <- list인 l[1]의 주소
140719237010704 <- int형 값 '1'의 obj 주소
3 4 2 <- list인 l의 슬롯 개수 | <- list인 l[0]의 슬롯 개수 | <- list인 l[1]의 슬롯 개수
```
※ Container의 길이는 Slot의 수와 같다.

## 3. Mutable Container의 아이템 

### 예제 4 : Mutable Container(list, dict)의 slot 변경
> Source Code

```py
l = [(1,2,3,4),{5,6},[7,8,9]]

print(len(l))
print(*l)
print(id(l[1]), id(l[2][1]))

l[1] = 10
l[2][1] = 20

print(*l)
print(id(l[1]), id(l[2][1]))
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
``` 
3 # <- list 'l'의 슬롯 개수
(1, 2, 3, 4) {5, 6} [7, 8, 9] # <- list 'l'의 각 슬롯의 주소가 가리키는 값 = 'l'의 값
2053314250112 140719237010928 # <- list 'l[1]'인 set의 주소를 가리키는 값 | list 'l[2]'인 list[7,8,9]의 idx 1번 값인 int형 '8'의 값을 가진 obj의 주소
(1, 2, 3, 4) 10 [7, 20, 9] # <- list 'l'의 idx 1(2번째 요소)의 주소를 '10'의 값을 가진 obj 주소로 변경
140719237010992 140719237011312 # <- list 'l[1]'이 가리키는 주소 값 | list 'l[2]'이 가리키는 주소 값
```

### 예제 5 : Mutable Container(list, set, dict)의 slot 추가
> item 추가 -> slot을 증가시키고 객체를 연결

> Source Code
```py
l = [(1,2,3,4),{5,6},[7,8,9]]

print(len(l))
print(*l)

l.insert(1,10)
l[2].add(20)

print(*l)
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* 가변 컨테이너에 요소를 추가하거나 확장합니다.

> 실행 결과
```
3 # <- list 'l'이 가진 슬롯의 개수
(1, 2, 3, 4) {5, 6} [7, 8, 9] # <- list 'l'의 슬롯의 주소가 가리키는 container들
(1, 2, 3, 4) 10 {20, 5, 6} [7, 8, 9] # <- list 'l'의 idx 2(3번 째 요소)가 가리키는 container에 .add(20)하여 슬롯을 증가시킨 후 '20'의 값을 가진 obj의 주소 추가
```

## 4. Container의 Multiple Binding
> Mutable - item이 동일해도 각각 생성한다면 namespace엔 각각 등록된다
> Immutable - Interpriter 의존적이다.


### 예제 6 : 동일한 item들을 갖는 container를 여러 name에 대입한 경우

```py
a = [1,2,3,4]
b = [1,2,3,4]
c = a
print(*map(id, (a,b,c)), sep = '\n')
print(a == b, a == c, a is b, a is c)

a[0] = 10
print(a[0], b[0], c[0])    
print(a == b, a == c, a is b, a is c)

d = (1,2,3,4)
e = (1,2,3,4)
f = d
print(*map(id, (d,e,f)), sep = '\n')
print(d[0], e[0], f[0], d is e, d is f)
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `map`을 이용해 반복 가능 객체의 요소에 함수를 일괄 적용합니다.
* `print`로 결과를 출력합니다.

```
# 각 Container a, b, c의 주소(id)
1919569362048
1919570527552
1919569362048

# a와 b와 c의 내용은 같지만 a와 b는 다른 객체 취급한다.
True True False True
10 1 10

# a와 c가 동일한 객체(id 값)을 공유하므로 a나 c가 바뀌면 나머지 하나도 같이 바뀌는 문제 발생 -> multiple bind
False True False True

# d, e, f가 모두 동일한 객체를 공유 - Immutable Container는 인터프리터 의존적이므로 다를 수 있음
1919571138320
1919571138320
1919571138320
1 1 1 True True
```

## 5. Sequence 타입의 {"*", "+"} 연산
> Sequence 타입은 동일한 두 Container 사이에 "**+**" 연산이 가능하다.
> Sequence 타입은 Container와 정수 사이에서 "**\***" 연산이 가능하다.
> 연산 시 새로운 Container 객체가 만들어진다

<table>
    <thead>
        <tr>
            <th>연산</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>s + t</td>
            <td>s와 t의 container를 연결하여 새로운 객체를 생성</td>
        </tr>
        <tr>
            <td>s * n 또는 n * s</td>
            <td>s를 n번 반복하여 container를 연결하여 새로운 객체를 생성</td>
        </tr>
    </tbody>
</table>

### 예제 7 : 다음 코드의 결과를 확인하고 생성된 container의 구조를 이해하라
> Source Code
```py
s1 = (1,2)
s2 = (3,4)

print(s1 + s2, s1 * 3)
print('ab' + 'cd', 3 * 'ab')
```

> 코드 흐름 해설
* `s1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
(1, 2, 3, 4) (1, 2, 1, 2, 1, 2)
abcd ababab
```

### 다중 Container의 +, * 연산
> 2레벨 이하의 Container가 mutable이면 multiple binding 문제가 발생할 수 있다.

### 예제 8 : 다음 코드의 연산 결과 새로 생성되는 container의 구조를 이해하라
> Source Code
```py
s1 = [[1,2],[3,4]]
s2 = [[5,6],[7,8]]

s3 = s1 + s2
s4 = s1 * 2

s1[0][0] = 9

print(s1, s2, s3, s4, sep = '\n')
print(*map(id,(*s1,*s2,*s3,*s4)), sep = '\n')
```

> 코드 흐름 해설
* `s1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s4`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
[[9, 2], [3, 4]] # <- s1 출력
[[5, 6], [7, 8]]
[[9, 2], [3, 4], [5, 6], [7, 8]] # <- s3 값 출력 - s1을 따라 변화함
[[9, 2], [3, 4], [9, 2], [3, 4]]
2183830895744
2183832520000
2183832714176
2183833166912
2183830895744
2183832520000
2183832714176
2183833166912
2183830895744
2183832520000
2183830895744
2183832520000
```
* 연산으로 생성된 새로운 Container는 연산에 사용된 Container의 객체를 그대로 가져오므로 값 변경 시 Multi Binding이 발생한다.

## 6. 다중 Container의 * 연산에 의한 다중 참조

### 예제 9 : 0으로 초기화한 다차원 list를 생성하는 다음 코드의 문제점은?
> Source Code
```py
a = [0] * 3
b = [[0]] * 3
c = [[0] * 3] * 3

print(a,b,c, sep = '\n')

a[0] = 2
b[0][0] = 3
c[0][0] = 4

print(a,b,c , sep = '\n')
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
[0, 0, 0]
[[0], [0], [0]]
[[0, 0, 0], [0, 0, 0], [0, 0, 0]]
[2, 0, 0]
[[3], [3], [3]]
[[4, 0, 0], [4, 0, 0], [4, 0, 0]]
```

## 7. Sequence 타입의 Slicing 연산
> Slicing은 일부분을 복사하여 원본과 동일한 타입의 Instance를 생성한다.

### 예제 10 : 다음 예제의 결과를 분석하고 sicing 연산을 이해하라

<table>
    <thead>
        <tr>
            <th colspan="2">s: sequence type iterable, m, n, k : 정수</th>
        </tr>
        <tr> 
            <th>연산</th>
            <th>설명</th>
        </th>
    </thead>
    <tbody>
        <tr>
            <td align="center">s[m:n]</td>
            <td>m번 item부터 1씩 증가하면서 n보다 같거나 커지면 slicing을 종료한다<br>m 생략 -> 0번 item부터, n 생략 -> 끝까지</td>
        </tr>
        <tr>
            <td align="center">s[m:n:k]</td>
            <td>k(step)가 양수 : m부터 k씩 증가하면서 n보다 같건 커지면 slicing 종료<br>m 생략 ->0번 item부터, n 생략 -> 끝까지<br>k(step)가 음수 : m부터 k씩 감소하면서 n보다 같거나 작아지면 slicing 종료<br>m생략 -> 끝 item부터,n 생략 -> 0번item까지</td>
        </tr>
    </tbody>
</table>

> Source Code
```py
a = [0, 1, 2, 3, 4, 5, 6]
b = a[1:3]

print(a[:], a[2:], a[:5], sep ='\n')
print(a[1:-2], a[::2], sep ='\n')
print(a[::-1], a[:3:-2], sep ='\n')
print(a[3::-1], a[-4:-1], sep ='\n')      
print(a[:-4:-1], b, b[1:4], sep ='\n')
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
[0, 1, 2, 3, 4, 5, 6] # <- list 'a' 출력
[2, 3, 4, 5, 6] # <- list 'a'의 3번 째 요소부터 출력
[0, 1, 2, 3, 4] # <- list 'a'의 5번 째 요소까지 출력
[1, 2, 3, 4] # <- list 'a'의 2번 째 요소부터 5번 째 요소까지 출력
[0, 2, 4, 6] # <- list 'a'의 요소를 한 칸씩 뛰어서 출력
[6, 5, 4, 3, 2, 1, 0] # <- list 'a'의 마지막 요소부터 출력
[6, 4] # <- list 'a'의 마지막 요소부터 한 칸씩 뛰어서 3번 째 요소까지 출력
[3, 2, 1, 0]
[3, 4, 5]
[6, 5, 4]
[1, 2]
[2]
```

## 8. Mutable Sequence 타입 연산 및 Method
> Mutable Sequence - list

<table>
    <thead>
        <tr>
            <th colspan="2">s: sequence type iterable | m, n, k : 정수</th>
        </tr>
        <tr>
            <th>연산 및 함수</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>s += t<br>s.extend(t)</td>
            <td>s에 iterable t를 연결하여 container의 slot을 확장<br>s는 mutable sequence이어야 하지만 t는 iterable이면 모두 가능하다</td>
        </tr>
        <tr>
            <td>s *= n</td>
            <td>s * n로 s의 container의 slot을 확장</td>
        </tr>
        <tr>
            <td></td>
        </tr>
    </tbody>
</table>

<------>

### 예제 11 : list 연산 및 Method 이해
> Source Code
```py
l = [1,2]
print(id(l), l, sep = '\n')

l.append((-1,'lee'))
l += (5,'kim')
l.extend([7,8])
print(id(l), l, sep = '\n')

l[:] = [1,2,3,4]
print(id(l), l, sep = '\n')                

l[1:3:] = [20,30,40]
print(id(l), l, sep = '\n')

l[::2] = ('a','bc','def')
print(id(l), l, sep = '\n')

del l[1:3]
print(id(l), l, sep = '\n')

del l[:]
print(id(l), l, sep = '\n')

l.append('lee')
l.extend('kim')
print(id(l), l, sep = '\n')

l.reverse()
print(id(l), l, sep = '\n')

x = l.copy()
y = l[::-1]
print(x, y, sep = '\n')

l.clear()
print(id(l), l, sep = '\n')
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* 가변 컨테이너에 요소를 추가하거나 확장합니다.
* `del`로 대상 요소나 이름 바인딩을 제거합니다.
* 얕은 복사로 최상위 슬롯만 복사합니다.

> 실행 결과
```
2355240631424
[1, 2]
2355240631424
[1, 2, (-1, 'lee'), 5, 'kim', 7, 8]
2355240631424
[1, 2, 3, 4]
2355240631424
[1, 20, 30, 40, 4]
2355240631424
['a', 20, 'bc', 40, 'def']
2355240631424
['a', 40, 'def']
2355240631424
[]
2355240631424
['lee', 'k', 'i', 'm']
2355240631424
['m', 'i', 'k', 'lee']
['m', 'i', 'k', 'lee']
['lee', 'k', 'i', 'm']
2355240631424
[]
```

## 9. list copy Method와 copy 모듈의 copy 함수
> copy method : 얕은 복사본을 생성 - 1레벨 slot만 복사
> copy module의 함수 : object의 복사본 생성
* copy.copy(obj) - 얕은 복사
* copy.deepcopy(obj) - 깊은 복사(완전 독립적인 copy)
  
※복사의 대상이 완전 immutable하면 복사 하지 않는다.

### 예제 12 : 이중 list를 다양한 방법으로 copy한 다음 코드의 결과를 분석하라
```py
import copy

l1 = [[1,2],[3,4]]
l2 = l1.copy()
l3 = copy.copy(l1)
l4 = copy.deepcopy(l1)

l1[0][0] = 10

print(id(l1[0]),l1,sep='\n')
print(id(l2[0]),l2,sep='\n')
print(id(l3[0]),l3,sep='\n')
print(id(l4[0]),l4,sep='\n')
```

> 코드 흐름 해설
* `copy` 모듈을 불러옵니다.
* `l1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* 얕은 복사로 최상위 슬롯만 복사합니다.
* `copy.deepcopy`로 중첩 구조까지 독립적으로 깊은 복사합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
1822601626944
[[10, 2], [3, 4]]
1822601626944
[[10, 2], [3, 4]]
1822601626944
[[10, 2], [3, 4]]
1822602408128
[[1, 2], [3, 4]]
```


## 10. Iterable의 item 존재 여부 판단 연산
> 다음 연산자들은 특정 값이 item으로 존재하는지 판단하는데 사용

> it : iterable 타입, x : 임의 객체
|연산|설명|
|---|---|
|x in it|it의 item 중 하나가 x와 같으면 True, 그렇지 않으면 False|
|x not in it|it의 item 중 하나가 x과 같으면 False, 그렇지 않으면 True|

### 예제 13 : 다음 코드의 동작을 예측하고 in, not in 연산을 이해하라
> Source Code
```py
t = ([1,2,3,1], {1,2}, (1,2,3))
l = [[1,2,3,1], {1,2}, (1,2,3)]
s = {1, 3, 5}
d = {'a':1, 'b':2, 'c':3}
r = range(1, 5)

print({1,2} in t, (1,3) in l, 3 not in s, 'a' in d, 3 in r)
print(('a',1) in d.items(), 2 in d.values(), 'c' in d.keys())
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `r`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
True False False True True
True True True
```


