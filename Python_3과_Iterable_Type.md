# 3과 Iterable Type

## 목차
- [3과 Iterable Type](#3과-iterable-type)
  - [1. 필수 iterable 타입의 종류](#1-필수-iterable-타입의-종류)
  - [2. container 생성](#2-container-생성)
    - [예제 1 : 다음 예제를 통하여 Container의 생성을 이해하라](#예제-1--다음-예제를-통하여-container의-생성을-이해하라)
  - [3. Container의 접근](#3-container의-접근)
  - [4. Mutable Container의 Item 수정](#4-mutable-container의-item-수정)
    - [예제 3 : 다음 코드에서 오류 코드를 제거하고 오류 원인을 분석하라](#예제-3--다음-코드에서-오류-코드를-제거하고-오류-원인을-분석하라)
  - [Mutable Container의 Item 추가](#mutable-container의-item-추가)
    - [예제 4 : 다음 코드를 실행하고 결과를 분석하라](#예제-4--다음-코드를-실행하고-결과를-분석하라)
  - [6. 다중 Container 생성과 Item 접근](#6-다중-container-생성과-item-접근)
    - [예제 6 : tuple, list의 다중 container 구조](#예제-6--tuple-list의-다중-container-구조)
  - [7. Tuple Pack과 Iterable Unpack](#7-tuple-pack과-iterable-unpack)
    - [예제 7 : 다음 코드를 실행한 후 pack, unpack 개념을 이해하라](#예제-7--다음-코드를-실행한-후-pack-unpack-개념을-이해하라)
    - [예제 9 : iterable 타입은 모두 unpack이 가능하다](#예제-9--iterable-타입은-모두-unpack이-가능하다)
    - [예제 10 dict의 경우 key와 valus가 튜블 쌍으로 구성되어 있는 구조](#예제-10-dict의-경우-key와-valus가-튜블-쌍으로-구성되어-있는-구조)
  - [8. 부분 Unpack 옵션 : \*](#8-부분-unpack-옵션--)
    - [예제 11 : unpack 옵션으로 사용된 \*](#예제-11--unpack-옵션으로-사용된-)
  - [9. Container 변환 함수](#9-container-변환-함수)
    - [예제 13 : str, tuple, list, set, dict](#예제-13--str-tuple-list-set-dict)
  - [10. dict 변환 함수 이해](#10-dict-변환-함수-이해)
    - [예제 15 : dict 변환 함수](#예제-15--dict-변환-함수)
  - [11. Lookup Table 활용](#11-lookup-table-활용)
    - [예제 16 : 0 or 양수이면 HIGH, 음수이면 LOW를 인쇄하는 코드 분석](#예제-16--0-or-양수이면-high-음수이면-low를-인쇄하는-코드-분석)
  - [12. range 함수](#12-range-함수)
    - [예제 18 : range 함수](#예제-18--range-함수)
    - [19 : range 함수의 속성](#19--range-함수의-속성)
  - [실습\[EX5\] 1 : 야구장 입장표 대기줄](#실습ex5-1--야구장-입장표-대기줄)
  - [실습\[EX8\] 2 : pack, unpack으로 swap 기능 구현](#실습ex8-2--pack-unpack으로-swap-기능-구현)
  - [실습\[EX12\] 3 : 여러 이름 받아서 처음과 마지막 이름만 인쇄하라](#실습ex12-3--여러-이름-받아서-처음과-마지막-이름만-인쇄하라)
  - [실습\[EX14\] 4 : tuple insert](#실습ex14-4--tuple-insert)
  - [실습\[EX17\] 5 : LookUp Table](#실습ex17-5--lookup-table)


## 1. 필수 iterable 타입의 종류
> Iterable은 자료를 집합으로 관리하며 container, range, iterator가 있다.
 
<table> 
  <thead>
    <th colspan="4" col="" style="background-color: #c6c9c9; color: #000000;">$$\text{Container Table}$$</th>
    <tr>
      <th>수정 가능성</th>
      <th>타입</th>
      <th>분류</th>
      <th>설명</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2" align="center">Immutable</td>
      <td align="center">str</td>
      <td rowspan="3" align="center">sequence 타입</td>
      <td rowspan="3">Item이 저장되는 순서가 정해져 있음<br>index를 상ㅇ하여 개별 item 접근 가능<br>index : 0 ~ (n-1)까지 n개 item의 개별 번호</td>
    </tr>
    <tr>
      <td align="center">tuple</td>
    </tr>
    <tr>
      <td rowspan="3" align="center">Mutable</td>
      <td align="center">list</td>
    </tr>
    <tr>
      <td align="center">set</td>
      <td align="center">Set 타입</td>
      <td>순서 없음, 개별 요소 접근 불가, 동일 item 불가</td>
    </tr>
    <tr>
      <td align="center">dict</td>
      <td align="center">Mapping 타입</td>
      <td>순서 없음, key를 사용하여 개별 요소 접근</td>
    </tr>
  </tbody>
</table>

## 2. container 생성
|타입|display기호|변환함수|빈 container|item한 개|특징|
|---|---|---|---|---|---|
|str|"",''|str()|"",''|'a'|Item 수정, 추가, 삭제 불가|
|tuple|()|tuple()|()|(10,)|Item 수정, 추가, 삭제 불가|
|list|[]|list[]|[]|[1]|가장 보편적 사용, mutable|
|set|{}|set()|set()|{100}|중복 제거, 순서 지정 불가|
|dict|{k:v}|dict()|{}|{1:2}|key : value 쌍 구성|

### 예제 1 : 다음 예제를 통하여 Container의 생성을 이해하라
> Source Code
```py
t = (10, 20, 30, 20)
l = [10, 20, 30, 20]
s = {10, 20, 30, 20}
d = {1:2, 'a':10, 'Hello':'Kim'}

print(type(t), t, len(t), max(t), sum(t))
print(type(l), l, len(l), min(l), sum(t))
print(type(s), s, len(s), min(s), sum(s))
print(type(d), d, len(d))

t, l, s, d = (), [], set(), {}
print(t, l, s, d)

t, l, s, d = (10,), [1], {2}, {1:2}
print(t, l, s, d)
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
<class 'tuple'> (10, 20, 30, 20) 4 30 80
<class 'list'> [10, 20, 30, 20] 4 10 80
<class 'set'> {10, 20, 30} 3 10 60
<class 'dict'> {1: 2, 'a': 10, 'Hello': 'Kim'} 3
() [] set() {}
(10,) [1] {2} {1: 2}
```

## 3. Container의 접근
> container는 []를 사용하여 각 item에 접근이 가능하다

```py
c = 'Hello'
t = (1, 3.14, 'name')
l = [1, 3.14, 'name']
k = {'id':1, 2:3.14, 'tag':'name'}
s = {1, 3.14, 'name', 1, 3.14}

print(c[0], c[1], c[-1], c[-2])
print(t[0], t[1], t[-1], t[-2])
print(l[0], l[1], l[-1], l[-2])
print(k['id'], k[2], k['tag'])
print(s)
```
> 인덱스는 순서를 나타내는 정수로 허용 범위가 아닌 경우 IndexError가 발생
* 인덱스는 0번부터 시작하여 1씩 증가하며, (item 개수 -1)까지만 사용가능 하다
* 음수 인덱스의 경우 -1이 마지막 item의 위치를 뜻한다.

## 4. Mutable Container의 Item 수정

### 예제 3 : 다음 코드에서 오류 코드를 제거하고 오류 원인을 분석하라
```py
c = 'Hello'
t = (1, 3.14, 'name')
l = [1, 3.14, 'name']
k = {'id':1, 1:3.14, 'tag':'name'}

print(c, t, l, k, sep = '\n')

# c[0] = 'K' -> str은 변경 불가
# t[1] = 5.125 -> tuple은 변경 불가
l[2] = 'score'
k['id'] = 100

print(c, t, l, k, sep = '\n')
```

## Mutable Container의 Item 추가
> list, dict, set은 Mutable이므로 추가, 삭제가 가능하다.

### 예제 4 : 다음 코드를 실행하고 결과를 분석하라
> Source Code
```py
l = [1, 3.14, 'name']
k = {'id':1, 'rate':3.14, 'tag':'name'}
s = {1, 3, 5, 2}

print(l, k, s, sep = '\n')

l.append("song")
l.insert(1,"lew")
k['num'] = 200
s.add(10)

print(l, k, s, sep = '\n')
```

> 코드 흐름 해설
* `c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `k`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```bash
[1, 3.14, 'name']
{'id': 1, 'rate': 3.14, 'tag': 'name'}
{1, 2, 3, 5}
[1, 'lew', 3.14, 'name', 'song']
{'id': 1, 'rate': 3.14, 'tag': 'name', 'num': 200}
{1, 2, 3, 5, 10}
```
* list
  * append(data) : list 끝, item추가 
  * insert(idx, data) : list의 idx번 째에 data 추가
* dict 
  * key가 있으면 item 갱신, 없으면 추가
* set
  * add : item만 추가, 위치 무작위

## 6. 다중 Container 생성과 Item 접근
> Container 안에 Container가 배치될 수 있다.

### 예제 6 : tuple, list의 다중 container 구조
tuple, list의 item: container item으로 container 저장 가능
> Source Code
```py
t1 = ((1, 3.14, 'name'), (10,),  ('kim', 30, 5.12))
t2 = ([1, 3.14, 'name'], 'Yoon', {'a':1, 'b':3.14})
l1 = [[1, 3.14, 'name'], [10],   ['kim', 30, 5.12]]
l2 = [(1, 3.14, 'name'), 'Yoon', {'a':1, 'b':3.14}]

print(t1, t2, sep = '\n')
print(t1[0][0],     t1[-1][-1])
print(t2[0][2][3],  t2[2]['b'])

print(l1, l2, sep = '\n')
print(l1[0][0],     l1[-1][-1])
print(l2[0][2][3],  l2[2]['b'])
```

> 코드 흐름 해설
* `t1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
((1, 3.14, 'name'), (10,), ('kim', 30, 5.12))
([1, 3.14, 'name'], 'Yoon', {'a': 1, 'b': 3.14})
1 5.12
e 3.14
[[1, 3.14, 'name'], [10], ['kim', 30, 5.12]]
[(1, 3.14, 'name'), 'Yoon', {'a': 1, 'b': 3.14}]
1 5.12
e 3.14
```
> 단, set의 item과 dict의 key는 unique해야 하며 mutable은 허용하지 않는다.

## 7. Tuple Pack과 Iterable Unpack
### 예제 7 : 다음 코드를 실행한 후 pack, unpack 개념을 이해하라
* pack은 콤마(,)로 구분한 여러 개의 값을 tuple로 만든다
* unpack은 1개의 묶음에 이는 값을 분리하여 여러 변수에 대입한다.
```py
t1 = (1, 2, 3)
print( type(t1), t1 )

t2 = 1, 2, 3
print( type(t2), t2 )

t3 = "kim", "lee", "lew"
print( type(t3), t3 )

t4 = 1, 2, 3
a, b, c = t4
print(a, b, c)

a, b, c = "kim"
print(a, b, c)
```

> 코드 흐름 해설
* `t1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* `t2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t4`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

```bash
<class 'tuple'> (1, 2, 3)
<class 'tuple'> (1, 2, 3)
<class 'tuple'> ('kim', 'lee', 'lew')
1 2 3
k i m
```

### 예제 9 : iterable 타입은 모두 unpack이 가능하다
* set 순서는 보장 X
* dict를 unpack하면 key 값만 unpack 된다
```py
t1, t2, t3 = (1,2,3)
l1, l2, l3 = [1,2,3]
s1, s2, s3 = {1,2,3}
d1, d2, d3 = {'a':1, 'b':2, 'c':3}
c1, c2, c3 = 'str'
print(t1,t2,t3,l1,l2,l3,s1,s2,s3,d1,d2,d3,c1,c2,c3)
```
```bash
1 2 3 1 2 3 1 2 3 a b c s t r
```

### 예제 10 dict의 경우 key와 valus가 튜블 쌍으로 구성되어 있는 구조
  * keys()
  * valuse()
  * items()
```py
d = {'a':1, 'b':2}

k = d.keys()
v = d.values()
i = d.items()

print(type(k), k, *k)
print(type(v), v, *v)
print(type(i), i, *i)

a1, a2 = d.keys()
b1, b2 = d.values()
c1, c2 = d.items()

print(a1, a2, b1, b2, c1, c2)
```

> 코드 흐름 해설
* `t1, t2, t3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `l1, l2, l3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s1, s2, s3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d1, d2, d3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `c1, c2, c3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

```bash
<class 'dict_keys'> dict_keys(['a', 'b']) a b
<class 'dict_values'> dict_values([1, 2]) 1 2
<class 'dict_items'> dict_items([('a', 1), ('b', 2)]) ('a', 1) ('b', 2)
a b 1 2 ('a', 1) ('b', 2)
```

## 8. 부분 Unpack 옵션 : *

### 예제 11 : unpack 옵션으로 사용된 *
```py
t = (10, 20, 30, 40, 50)
a, *b = t
print(a, b)     
*a, b = t
print(a, b)     
a, b, *c, d, e = t
print(a, b, c, d, e)  
a, b, c, *d, e, f = t
print(a, b, c, d, e, f)
```
```run
10 [20, 30, 40, 50]
[10, 20, 30, 40] 50
10 20 [30] 40 50
10 20 30 [] 40 50
```

## 9. Container 변환 함수
* 다른 iterable 타입을 원하는 container 타입으로 변환이 가능
  * str의 경우 object를 전달하면 그 값을 문자열 자체로 변환
* 다중 Container를 변환하면 item은 그대로 두고 제일 외부 Container만 변경


### 예제 13 : str, tuple, list, set, dict
> Source Code
```py
t1 = (1,2,3,4)
t2 = ((1,2,3),(4,8),(1,2,3),(6,))
l1 = [1,2,3,4,4,4,5]
l2 = [[1,2,3],[4,8],[6],[4,8]]

a, b, c = str(3.14), str(t1), str(t2)
d, e    = str(l1),   str(l2)
print(a, b, c, d, e, sep='\n')
print()

t3, t4 = tuple(l1), tuple(l2)
l3, l4 = list(t1),  list(t2)
print(t3, t4, l3, l4, sep='\n')
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `a, *b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* `*a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `a, b, *c, d, e`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
3.14
(1, 2, 3, 4)
((1, 2, 3), (4, 8), (1, 2, 3), (6,))
[1, 2, 3, 4, 4, 4, 5]
[[1, 2, 3], [4, 8], [6], [4, 8]]

(1, 2, 3, 4, 4, 4, 5)
([1, 2, 3], [4, 8], [6], [4, 8])
[1, 2, 3, 4, 4, 4, 5]
[[1, 2, 3], [4, 8], [6], [4, 8]]
```

## 10. dict 변환 함수 이해
* dict 변환함수는 key, value 쌍을 받아야 dict로 생성
  * 순서대로 item으로 생성하며 새로 들어온 key가 없으면 생성, 있으면 value 갱신
  * key-value는 list[a, b], tuple(a, b) 등 에서 'a' 값이 key, 'b' 값이 value

### 예제 15 : dict 변환 함수
> Source Code
```py
l1 = [['a',1],['b',2],['c',3]]
t1 = (('a',10),(1,5),(3.14,'A'))

x = dict(l1), dict(t1)
print(*x, sep='\n') # dict(l1), dict(t1) 두 개의 dict가 저장된 tuple을 unpack - dict(l1)과 dict(t1)을 따로 print함

l2 = [['a',10],('c',20),['c',40]]
t2 = (['a',10],('a',5),('c',40))

x = dict(l2), dict(t2)
print(*x, sep='\n')

t3 = (((1,2), 'abc'), ((3,4,5), 10))
print(dict(t3))

d = dict(a = 10, b = 3.5, xy = 'kim') # 변수 - 문자열(key), 값 - 값(value) 
print(d)
```

> 코드 흐름 해설
* `l1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `x`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* `l2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
{'a': 1, 'b': 2, 'c': 3}
{'a': 10, 1: 5, 3.14: 'A'}
{'a': 10, 'c': 40}
{'a': 5, 'c': 40}
{(1, 2): 'abc', (3, 4, 5): 10}
{'a': 10, 'b': 3.5, 'xy': 'kim'}
```

## 11. Lookup Table 활용

### 예제 16 : 0 or 양수이면 HIGH, 음수이면 LOW를 인쇄하는 코드 분석
* True : 1, False : 0 값과 동일
  * tuple로 LookupTable 구성
  * dict로 LookupTable 구성
    * key는 mutable만 아니면 상관 없다
> Source Code
```py
#tuple
n = 10
t = ('LOW', 'HIGH')
print(t[n >= 0])
```

> 코드 흐름 해설
* `n`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
HIGH
```
> Source Code
```py
#tuple
n = 10
d = {False : 'LOW', True : 'HIGH'}
print(d[n >= 0])
```

> 코드 흐름 해설
* `n`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
HIGH
```

## 12. range 함수
> 연속형 / 수정 불가능한 sequence

### 예제 18 : range 함수
> range 함수 -> iterable(immutable sequence) 생성

<table>
  <thead>
    <tr background-color="#000000">
      <th>함수</th>
      <th>예</th>
      <th>기능</th>
    <tr>
  </thead>
  <tbody>
    <tr>
      <td>range(stop)</td>
      <td>range(10)</td>
      <td>0 ~ 9 까지의 연속된 값이 생성</td>
    </tr>
    <tr>
      <td>range(start, stop)</td>
      <td>range(5, 10)</td>
      <td>5 ~ 9 까지의 연속된 값이 생성</td>
    </tr>
    <tr>
      <td rowspan="2">range(start, stop, step)</td>
      <td>range(0, 10, 2)</td>
      <td>0 ~ 9 사이의 2씩 증가한 값 생성</td>
    </tr>
    <tr>
      <td>range(10, 1,-2)</td>
      <td>10 ~ 2 사이의 2씩 감소한 값 생성</td>
    </tr>
  </tbody>
</table>

* range는 생성 규칙이므로 자체를 인쇄하면 item들이 아닌 range 자체가 인쇄된다.
  * 생성 규칙을 갖고 있으므로 범위 및 아이템 수와 무관하게 크기는 동일하다.
<table>
  <thead>
    <tr>
      <th>Source Code</th>
      <th>실행 결과</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>import sys<br><br>print(range(5))<br>print(sys.getsizeof(range(100)))<br>print(sys.getsizeof(range(100000000)))</td>
      <td>range(0, 5)<br>48<br>48</td>
    </tr>
  </tbody>
</table>

### 19 : range 함수의 속성
> range는 range 타입을 리턴하며 range는 iterable type이다.

* 다른 container(list, tuple, str, set, dict 등) 과 마찬가지로 활용 가능
  * step이 양수 : start부터 stop까지 step씩 증가하면서 stop과 같거나 커지면 종료
    * range(0, 5, 2) : -> [0, 2, 4]
  * step이 음수 : start부터 stop까지 step씩 감소하면서 stop과 같거나 작아지면 종료
    * range(5, 0, 2) : -> [5, 3, 1]
* ※실수는 지원하지 않는다

> Source Code
```py
a = range(1,5)
b, c = range(2)
d, *e, f = a

print(a[1], b, c)
print(d, e, f)
print(a)
print(*a)

print(*range(5))
print(*range(2,5))
print(*range(0,6,2))
print(*range(4,-1,-1))
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b, c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d, *e, f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
2 0 1
1 [2, 3] 4
range(1, 5)
1 2 3 4
0 1 2 3 4
2 3 4
0 2 4
4 3 2 1 0
```

---

## 실습[EX5] 1 : 야구장 입장표 대기줄
> 야구장 입장표 대기줄에 친구를 내 앞에 새치기 시켜 주려 한다
* 줄을 서 있는 사람들의 명단이 list container에 저장되어 있다
  * 내 자리 번호와 친구의 이름이 공백으로 구분되어 한 줄에 입력
  * 단, 자리 번호는 0번 부터가 아닌 1번 부터 시작함에 주의해야 한다
  * 친구를 n번째에 추가한 list를 인쇄한다
> Templete Code
```py
l = ['kim', 'lee', 'moon', 'lew', 'kang', 'song']

# 코드 작성

print(l)
```
> Source Code
```py
l = ['kim', 'lee', 'moon', 'lew', 'kang', 'song']

# 코드 작성
index, name = input().split()
index = int(index)
l.insert(index - 1, name)

print(l)
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
1 park
['park', 'kim', 'lee', 'moon', 'lew', 'kang', 'song']

3 kim
['kim', 'lee', 'kim', 'moon', 'lew', 'kang', 'song']
```

## 실습[EX8] 2 : pack, unpack으로 swap 기능 구현
> Templete Code
```py
a = 10
b = 20
print(a, b)

# swap 코드를 1줄로 작성한다

print(a, b)
```

> Source Code
```py
a = 10
b = 20
print(a, b)

# swap 코드를 1줄로 작성한다
**a, b = (b, a)**

print(a, b)
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
10 20
20 10
```

## 실습[EX12] 3 : 여러 이름 받아서 처음과 마지막 이름만 인쇄하라
* 지정되지 않은 수의 이름이 공백으로 분리되어 입력된다
  * input().split()의 결과는 list가 된다
* 입력 받은 이름들 중 첫 번째와 제일 마지막 이름만 인쇄하라.
> Templete Code
```py
#
print(first, last) 
```

> Source Code
```py
# Pack Unpack
first, *middle, last = input().split()

# Indexing
a = input().split()
first, last = a[0], a[-1]

print(first, last) 
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
park kim lee moon lew kang song
park song
```

## 실습[EX14] 4 : tuple insert
* 자리 번호와 이름이 공백으로 구분되어 한줄로 입력된다
* 자리번호에 이름이 추가된다
* 해당 tuple이 출력된다

> Templete Code
```py
t = ('kim', 'lee', 'moon', 'lew', 'kang', 'song')

# 코드 작성
print(t)
```
> Source Code
```py
t = ('kim', 'lee', 'moon', 'lew', 'kang', 'song')

# 코드 작성
t = list(t)
idx, name = input().split()
idx = int(idx) - 1
t.insert(idx, name)
t = tuple(t)
print(t)
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```py
1 park
('park', 'kim', 'lee', 'moon', 'lew', 'kang', 'song')
```

## 실습[EX17] 5 : LookUp Table
* 과일별 코드 값은 apple : 10, mango : 12, orange : 17
  * 규칙적인 숫자 값이 아닌 경우 dict로 lookup table을 생성
> Templete Code
```py
s = input()
# 코드 작성
```
> Source Code
```py
d = {'apple' : 10, 'mango' : 12, 'orange' : 17}
print(d[s])
```

> 코드 흐름 해설
* 코드를 순차적으로 실행하고 결과를 계산합니다.

> 실행 결과
```
apple
10

mango
12
```
