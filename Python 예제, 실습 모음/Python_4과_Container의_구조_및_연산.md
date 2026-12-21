# 4과. Container의 구조 및 연산

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 Container의 slot 구조
* Container는 값 자체를 저장하지 않고, **객체의 주소(`id`)를 slot에 저장**합니다.
* `len(container)`는 slot의 개수와 같습니다.

### 1.2 Multiple Binding & Sequence 연산 (`+`, `*`)
* Mutable 컨테이너를 `c = a`처럼 대입하면 같은 객체를 공유(Multiple Binding)합니다.
* `s + t`: 두 시퀀스를 연결해 새 컨테이너 생성.
* `s * n`: `n`번 반복해 새 컨테이너 생성 (**다차원 mutable 리스트에 `*` 사용 시 내부 객체가 공유되는 문제 발생**).

### 1.3 Slicing & Copy
* `s[m:n:k]`: `m`부터 `n` 직전까지 `k` 간격으로 복사해 새 시퀀스를 생성합니다.
* **얕은 복사(Shallow Copy)**: `l.copy()`, `copy.copy(l)` — 최상위 slot만 복사.
* **깊은 복사(Deep Copy)**: `copy.deepcopy(l)` — 중첩된 내부 객체까지 독립적으로 복제.

### 1.4 멤버십 연산 (`in`, `not in`)
* `x in it`: `it` 안에 `x`가 존재하면 `True`.
* `x not in it`: `it` 안에 `x`가 없으면 `True`.

---

## 2. 예제

### 예제 1 : Container의 slot 구조
```py
l = [1, 2, 3, 1]
print(id(1), id(2), id(3), '', sep = '\n')
print(id(l), id(l[0]), id(l[1]), id(l[2]), id(l[3]), sep = '\n')
```

### 예제 2 : `str`의 구조
```py
s = 'AB0A'
print(*map(id, 'AB0'), '', sep = '\n')
print(*map(id, (s, *s)), sep = '\n')
```

### 예제 3 : 다중 Container의 구조
```py
l = [[1,2,3,1],{1,2},1]
print(*map(id, (l, *l)), sep = '\n')
print(*map(len, (l, l[0], l[1])))
```

### 예제 4 & 5 : Mutable Container의 slot 변경 및 추가
```py
l = [(1,2,3,4),{5,6},[7,8,9]]
l[1] = 10
l[2][1] = 20
print(*l)

l = [(1,2,3,4),{5,6},[7,8,9]]
l.insert(1,10)
l[2].add(20)
print(*l)
```

### 예제 6 : Multiple Binding
```py
a = [1,2,3,4]
b = [1,2,3,4]
c = a
a[0] = 10
print(a[0], b[0], c[0])
print(a == b, a == c, a is b, a is c)
```

### 예제 7 & 8 : Sequence `+`, `*` 연산과 다중 참조
```py
s1 = [[1,2],[3,4]]
s2 = [[5,6],[7,8]]
s3 = s1 + s2
s4 = s1 * 2
s1[0][0] = 9
print(s1, s2, s3, s4, sep = '\n')
```

### 예제 9 : `*` 연산으로 다차원 리스트 초기화 시 문제점
```py
a = [0] * 3
b = [[0]] * 3
c = [[0] * 3] * 3

a[0] = 2
b[0][0] = 3
c[0][0] = 4

print(a, b, c, sep = '\n')
```
**실행 결과**
```text
[2, 0, 0]
[[3], [3], [3]]
[[4, 0, 0], [4, 0, 0], [4, 0, 0]]
```

### 예제 10 : Slicing
```py
a = [0, 1, 2, 3, 4, 5, 6]
print(a[:], a[2:], a[:5], sep ='\n')
print(a[1:-2], a[::2], a[::-1], sep ='\n')
```

### 예제 11 : Mutable Sequence Method
```py
l = [1,2]
l.append((-1,'lee'))
l += (5,'kim')
l.extend([7,8])
l.reverse()
x = l.copy()
l.clear()
print(x, l)
```

### 예제 12 : 얕은 복사와 깊은 복사 비교
```py
import copy
l1 = [[1,2],[3,4]]
l2 = l1.copy()
l3 = copy.copy(l1)
l4 = copy.deepcopy(l1)
l1[0][0] = 10

print(l1, l2, l3, l4, sep='\n')
```
**실행 결과**
```text
[[10, 2], [3, 4]]
[[10, 2], [3, 4]]
[[10, 2], [3, 4]]
[[1, 2], [3, 4]]
```

### 예제 13 : `in`, `not in`
```py
t = ([1,2,3,1], {1,2}, (1,2,3))
l = [[1,2,3,1], {1,2}, (1,2,3)]
s = {1, 3, 5}
d = {'a':1, 'b':2, 'c':3}
r = range(1, 5)

print({1,2} in t, (1,3) in l, 3 not in s, 'a' in d, 3 in r)
print(('a',1) in d.items(), 2 in d.values(), 'c' in d.keys())
```
**실행 결과**
```text
True False False True True
True True True
```

---

## 3. 실습
> 이 단원에는 별도의 실습 문제가 없습니다.
