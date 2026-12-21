# 8과. Comprehensions

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 비교/논리 연산과 `all()`, `any()`
* `0`, `0.0`, `False`, `None`, 빈 컨테이너는 거짓(Falsy), 그 외는 참(Truthy).
* `all(it)`: 모든 원소가 참이면 `True` (빈 iterable은 `True`).
* `any(it)`: 하나라도 참이면 `True` (빈 iterable은 `False`).

### 1.2 Generator Expression & Comprehensions
| 종류 | 문법 |
| --- | --- |
| Generator Expression | `(expr for target in iterable if cond)` |
| List Comprehension | `[expr for target in iterable if cond]` |
| Set Comprehension | `{expr for target in iterable if cond}` |
| Dict Comprehension | `{k: v for k, v in iterable if cond}` |

* `*` 연산으로 다차원 리스트를 생성하면 내부 객체 참조가 공유되지만, **Comprehension**으로 생성하면 각 행이 독립된 객체로 생성되어 안전합니다.

---

## 2. 예제

### 예제 1 : 비교 연산자와 조건식
```py
a, b = 10, 10
print(0 <= a < 10, 0 <= b <= 10)
a, b, c = 'kim', 'kim', 'kj'
print('YES' if a == b else 'NO', 1 if a > c else -1)
```

### 예제 3 : `all()`과 `any()`
```py
print(all([True, 1, -1, 1.0, 'str']))       # True
print(all({True, None, -1, 1.0, 'str'}))    # False
print(any([None, True, 0, 0.0, '']))        # True
print(any((False, None, 0, 0.0, '')))       # False
```

### 예제 4 & 5 & 6 : Generator Expression & 필터
```py
t = (1, -3, 7, -2, 8, 9)
a = (x for x in t if x > 0)
b = (x * x for x in t if x > 0 and x % 3)
print(*a)  # 1 7 8 9
print(*b)  # 1 49 64
```

### 예제 9 & 10 : 중첩 Generator와 2차원 평탄화
```py
m = ((11,2,33,4),(5,6),(90,10,11,12))
r = tuple(y for x in m for y in x)
print(r)
print(min(r), max(r), sum(r))
```

### 예제 11 : List, Set, Dict Comprehension
```py
l = [x for x in range(5)]
s = {x * x for x in [1, 2, 3, 3, 4]}
t = (('a', 90), ('b', 80), ('c', 95))
d = {k: v for k, v in t if v > 85}
print(l, s, d, sep='\n')
```

### 예제 14 vs 15 : 다차원 리스트 생성 (`*` vs Comprehension)
```py
# 문제: 참조 공유
x = [[]] * 4
x[0].extend((1, 2))
print(x)  # [[1, 2], [1, 2], [1, 2], [1, 2]]

# 해결: Comprehension (독립 객체)
x = [[] for _ in range(4)]
x[0].extend((1, 2))
print(x)  # [[1, 2], [], [], []]
```

---

## 3. 실습

### 실습 [EX2] 3 또는 7의 배수 판별
```py
a = int(input())
print('True' if (a % 3 == 0 or a % 7 == 0) else 'False')
```

### 실습 [EX7] 튜플 각 원소를 제곱해 리스트로 저장
```py
t = (1, 3, 7, 2, 6, 8)
l1 = list(map(lambda x: x ** 2, t))
l2 = [x ** 2 for x in t]
print(l1, l2)
```

### 실습 [EX8] `'a'`로 시작하는 단어의 첫 글자를 `'*'`로 치환
```py
v = input().split()
y = ('*' + x[1:] for x in v if x[0] == 'a')
print(*y)
```

### 실습 [EX12] 크기가 10 이상인 귤 선별
```py
n = int(input())
l = [x for x in map(int, input().split()) if x >= 10]
print(len(l))
print(*l)
```

### 실습 [EX13] 선별된 귤의 값을 모두 2배로 변환
```py
n = int(input())
l = [x * 2 for x in map(int, input().split()) if x >= 10]
print(len(l))
print(*l)
```
