# 3과. Iterable Type

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 필수 Iterable 타입 종류
| 수정 가능성 | 타입 | 분류 | 설명 |
| :---: | :---: | :---: | --- |
| Immutable | `str`, `range`, `tuple` | Sequence | 순서 있음, 인덱스로 개별 접근 (`0 ~ n-1`) |
| Mutable | `list` | Sequence | 순서 있음, 인덱스로 개별 접근 및 수정/추가/삭제 가능 |
| Mutable | `set` | Set | 순서 없음, 중복 불가, 개별 요소 접근 불가 |
| Mutable | `dict` | Mapping | `key: value` 쌍 구성, key로 개별 요소 접근 |

### 1.2 Container 생성 요약
| 타입 | display 기호 | 변환 함수 | 빈 container | item 한 개 | 특징 |
| --- | --- | --- | --- | --- | --- |
| `str` | `""`, `''` | `str()` | `""`, `''` | `'a'` | 수정/추가/삭제 불가 |
| `tuple` | `()` | `tuple()` | `()` | `(10,)` | 수정/추가/삭제 불가 |
| `list` | `[]` | `list()` | `[]` | `[1]` | 가장 보편적, mutable |
| `set` | `{}` | `set()` | `set()` | `{100}` | 중복 제거, 순서 없음 |
| `dict` | `{k:v}` | `dict()` | `{}` | `{1:2}` | key: value 쌍 |

### 1.3 Pack / Unpack 및 `dict` 변환
* **Pack**: 콤마(`,`)로 구분된 여러 값을 튜플로 묶는 것.
* **Unpack**: 묶음(iterable)의 요소를 분리해 여러 변수에 대입하는 것 (`*`로 부분 unpack 가능).
* `dict()` 변환 함수는 `(key, value)` 쌍을 순서대로 받아 생성하며, 중복 key는 나중 값으로 덮어씌워집니다.
* `range(start, stop, step)`: 메모리를 거의 차지하지 않는 불변 연속 시퀀스 생성기.

---

## 2. 예제

### 예제 1 : Container 생성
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
**실행 결과**
```text
<class 'tuple'> (10, 20, 30, 20) 4 30 80
<class 'list'> [10, 20, 30, 20] 4 10 80
<class 'set'> {10, 20, 30} 3 10 60
<class 'dict'> {1: 2, 'a': 10, 'Hello': 'Kim'} 3
() [] set() {}
(10,) [1] {2} {1: 2}
```

### 예제 3 : Mutable Container Item 수정
```py
c = 'Hello'
t = (1, 3.14, 'name')
l = [1, 3.14, 'name']
k = {'id':1, 1:3.14, 'tag':'name'}

# c[0] = 'K'   # str은 변경 불가
# t[1] = 5.125 # tuple은 변경 불가
l[2] = 'score'
k['id'] = 100
print(c, t, l, k, sep = '\n')
```

### 예제 4 : Mutable Container Item 추가
```py
l = [1, 3.14, 'name']
k = {'id':1, 'rate':3.14, 'tag':'name'}
s = {1, 3, 5, 2}

l.append("song")
l.insert(1,"lew")
k['num'] = 200
s.add(10)

print(l, k, s, sep = '\n')
```
**실행 결과**
```text
[1, 'lew', 3.14, 'name', 'song']
{'id': 1, 'rate': 3.14, 'tag': 'name', 'num': 200}
{1, 2, 3, 5, 10}
```

### 예제 6 : 다중 Container 구조
```py
t1 = ((1, 3.14, 'name'), (10,),  ('kim', 30, 5.12))
t2 = ([1, 3.14, 'name'], 'Yoon', {'a':1, 'b':3.14})
l1 = [[1, 3.14, 'name'], [10],   ['kim', 30, 5.12]]
l2 = [(1, 3.14, 'name'), 'Yoon', {'a':1, 'b':3.14}]

print(t1[0][0], t1[-1][-1])
print(t2[0][2][3], t2[2]['b'])
print(l1[0][0], l1[-1][-1])
print(l2[0][2][3], l2[2]['b'])
```
**실행 결과**
```text
1 5.12
e 3.14
1 5.12
e 3.14
```

### 예제 7 : Tuple Pack & Iterable Unpack
```py
t1 = (1, 2, 3)
t2 = 1, 2, 3
t3 = "kim", "lee", "lew"
a, b, c = t2
print(a, b, c)
a, b, c = "kim"
print(a, b, c)
```
**실행 결과**
```text
1 2 3
k i m
```

### 예제 9 : 모든 Iterable 타입 Unpack
```py
t1, t2, t3 = (1,2,3)
l1, l2, l3 = [1,2,3]
s1, s2, s3 = {1,2,3}
d1, d2, d3 = {'a':1, 'b':2, 'c':3}
c1, c2, c3 = 'str'
print(t1,t2,t3,l1,l2,l3,s1,s2,s3,d1,d2,d3,c1,c2,c3)
```
**실행 결과**
```text
1 2 3 1 2 3 1 2 3 a b c s t r
```

### 예제 10 : `dict`의 `keys()`, `values()`, `items()`
```py
d = {'a':1, 'b':2}
print(type(d.keys()), d.keys(), *d.keys())
print(type(d.values()), d.values(), *d.values())
print(type(d.items()), d.items(), *d.items())
```
**실행 결과**
```text
<class 'dict_keys'> dict_keys(['a', 'b']) a b
<class 'dict_values'> dict_values([1, 2]) 1 2
<class 'dict_items'> dict_items([('a', 1), ('b', 2)]) ('a', 1) ('b', 2)
```

### 예제 11 : 부분 Unpack (`*`)
```py
t = (10, 20, 30, 40, 50)
a, *b = t; print(a, b)
*a, b = t; print(a, b)
a, b, *c, d, e = t; print(a, b, c, d, e)
a, b, c, *d, e, f = t; print(a, b, c, d, e, f)
```
**실행 결과**
```text
10 [20, 30, 40, 50]
[10, 20, 30, 40] 50
10 20 [30] 40 50
10 20 30 [] 40 50
```

### 예제 13 & 15 : Container 변환 함수 & `dict()`
```py
l1 = [['a',1],['b',2],['c',3]]
t1 = (('a',10),(1,5),(3.14,'A'))
print(dict(l1), dict(t1), sep='\n')

d = dict(a = 10, b = 3.5, xy = 'kim')
print(d)
```

### 예제 16 : Lookup Table 활용
```py
n = 10
t = ('LOW', 'HIGH')
print(t[n >= 0])

d = {False : 'LOW', True : 'HIGH'}
print(d[n >= 0])
```
**실행 결과**
```text
HIGH
HIGH
```

### 예제 18 & 19 : `range` 함수와 속성
```py
import sys
print(sys.getsizeof(range(100)), sys.getsizeof(range(100000000)))
print(*range(5))
print(*range(2,5))
print(*range(0,6,2))
print(*range(4,-1,-1))
```
**실행 결과**
```text
48 48
0 1 2 3 4
2 3 4
0 2 4
4 3 2 1 0
```

---

## 3. 실습

### 실습 [EX5] 야구장 입장표 대기줄
```py
l = ['kim', 'lee', 'moon', 'lew', 'kang', 'song']
index, name = input().split()
l.insert(int(index) - 1, name)
print(l)
```

### 실습 [EX8] pack, unpack으로 swap 구현
```py
a, b = 10, 20
a, b = (b, a)
print(a, b)
```

### 실습 [EX12] 여러 이름 중 처음과 마지막 이름 출력
```py
first, *middle, last = input().split()
print(first, last)
```

### 실습 [EX14] tuple insert
```py
t = ('kim', 'lee', 'moon', 'lew', 'kang', 'song')
t = list(t)
idx, name = input().split()
t.insert(int(idx) - 1, name)
t = tuple(t)
print(t)
```

### 실습 [EX17] Lookup Table (과일 코드)
```py
s = input()
d = {'apple' : 10, 'mango' : 12, 'orange' : 17}
print(d[s])
```
