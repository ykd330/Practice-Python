# 5과. 주요 Built-in 함수

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 주요 Built-in 함수
| 함수 | 기능 |
| --- | --- |
| `abs(x)` | 절댓값 반환 |
| `pow(v, e[, m])` | `v**e` (선택적으로 `% m`) 반환 |
| `divmod(a, b)` | `(a // b, a % b)` 튜플 반환 |
| `max(...)`, `min(...)` | 최댓값/최솟값 반환 (`key`, `default` 지원) |
| `round(x[, d])` | 가장 가까운 값으로 반올림(동거리 시 짝수 선택, Banker's rounding) |
| `eval(expr)` | 문자열 수식을 평가해 결과 반환 |
| `len(con)` | container/range의 원소 개수 반환 |
| `sum(it[, start])` | 원소 합 반환 (`start` 기본값 `0`) |
| `sorted(it[, key, reverse])` | 정렬된 새 리스트 반환 |

### 1.2 Sequence Method
* `s.index(x[, m[, n]])`: `m`부터 `n` 직전 사이의 첫 번째 `x` 인덱스 반환 (없으면 `ValueError`).
* `s.count(x)`: `s` 내 `x`의 총 개수 반환.

### 1.3 Iterator 반환 Built-in 함수
* **`map(func, it, ...)`**: 각 요소에 `func` 적용.
* **`filter(func, it)`**: `func` 결과가 `True`인 요소만 추출.
* **`zip(*it[, strict])`**: 같은 인덱스의 요소들을 튜플로 묶음.
* **`enumerate(it[, start=0])`**: `(번호, 값)` 튜플 쌍 생성.
* **Iterator 특성**: 지연 평가(lazy evaluation), 인덱싱/슬라이싱/`len()` 불가, 한 번 소모하면 비워짐.

---

## 2. 예제

### 예제 1 : `abs`, `pow`, `divmod`, `max`, `min`
```py
print(abs(-3), abs(-3.8))
print(pow(20, 3), pow(4, 2, 3))
a, b = divmod(10, 3)
print(a, b, divmod(10, 3))
print(max(1, 3.4, 5.7), min(1, -3.4, -5.7))
```

### 예제 2 : `round` (Banker's Rounding)
```py
print(round(3.37), round(3.73), round(-3.37), round(-3.73))
print(round(3.5), round(4.5), round(-3.5), round(-4.5))
print(round(1236, -2), round(3.745, 1))
```

### 예제 3 : `eval`
```py
print(eval('1+2'))
print(eval("'good ' + 'morning'"))
s = '[10, 20, -5]'
print(min(eval(s)))
```

### 예제 4 : Iterable Built-in 함수
```py
t1 = (1,4,2,3)
t2 = ((1,2,3),(1,3),(0,))
print(sum(t2, ()))
print(sorted(t2, reverse=True))
```

### 예제 5 : `index`, `count`
```py
t = (1,2,3,4,5,1,2,3)
print(t.index(3), t.index(3, 3), t.count(3), t.count(9))
```

### 예제 8 : `map`
```py
f = (3.14, -5.625, 100.4, 25.8)
m = map(round, f)
print(*m)
```

### 예제 12 : `enumerate`
```py
t = ('kim', 'lee', 'park')
print(*enumerate(t))
print(*enumerate(t, 10))
```

### 예제 14 & 15 & 16 : Iterator 소진 확인
```py
t = map(int, input().split())
print(sum(t))
print(sum(t))  # 0 (이미 소진됨)

x = map(int, [3.14, -5.25, -128])
y = map(abs, x)
print('[1]', *x)
print('[2]', *y)  # x가 소진되어 비어 있음
```

---

## 3. 실습

### 실습 [EX6] 튜플로 과일 가격 조회
```py
f = ('apple', 'banana', 'mango', 'pineapple', 'orange')
p = (1000, 800, 2000, 5200, 400)
print(p[f.index(input())])
```

### 실습 [EX7] `dict`로 과일 가격 조회
```py
d = {'apple':1000, 'banana':800, 'mango':2000, 'pineapple':5200, 'orange':400}
print(d[input()])
```

### 실습 [EX9] `map(pow, v, e)`
```py
v = (10, 4, 2, -10)
e = (2, 3, 4, 2)
print(*map(pow, v, e))
```

### 실습 [EX10] 24bpp RGB 이미지 만들기
```py
r = (52, 255, 39, 132)
g = (19, 63, 227, 197)
b = (0, 68, 255, 187)
img = list(zip(r, g, b))
print(img)
```

### 실습 [EX11] 과일명·가격을 `dict`로 묶어 조회
```py
f = ('apple', 'orange', 'banana', 'mango')
p = (100, 80, 120, 90)
tag = dict(zip(f, p))
print(tag)
print(tag[input()])
```

### 실습 [EX13] 과일 품목별 일련번호 `dict` 생성
```py
f = ('apple', 'orange', 'banana', 'mango')
tag = dict(enumerate(f, 1))
print(tag)
```

### 실습 [EX17] 최댓값과 위치 번호(1-based) 출력
```py
l = list(map(int, input().split()))
max_val = max(l)
max_pos = l.index(max_val) + 1
print(max_val)
print(max_pos)
```

### 실습 [EX18] 최댓값을 리스트에 추가
```py
x = list(map(int, input().split()))
print(max(x))
x.append(max(x))
print(x)
```

### 실습 [EX19] 중복 이름 제거 후 인원수 출력
```py
print(len(set(input().split())))
```
