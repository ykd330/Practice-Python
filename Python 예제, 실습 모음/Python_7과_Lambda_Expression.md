# 7과. Lambda Expression

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

* **Lambda 식 문법**: `lambda parameters: expression`
* 이름 없는 간단한 함수를 한 줄의 **식(expression)**으로 작성합니다.
* 문장(`global`, 대입문, `return` 등)은 사용할 수 없습니다.
* 여러 값을 반환하려면 `(a, b)`나 `[a, b]`처럼 컨테이너로 묶어 반환합니다.
* `min()`, `max()`, `sorted()`의 **`key` parameter**에 `lambda`를 전달하면 비교/정렬 기준을 간편하게 지정할 수 있습니다.

---

## 2. 예제

### 예제 2 : `map`과 `lambda`
```py
z = map(lambda x: x ** 2, [1, 3, 4, 7])
print(*z)  # 1 9 16 49
```

### 예제 3 : 컨테이너를 반환하는 `lambda`
```py
f1 = lambda a, b: (a+b, a-b, a*b, a/b)
f2 = lambda a, b: [a+b, a-b, a*b, a/b]
print(f1(3, 4))
print(f2(3, 4))
```

### 예제 4 & 5 : `min()`, `max()`의 `key`
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))
print(min(t, key=lambda x: x[0]), max(t, key=lambda x: x[0]))
print(min(t, key=lambda x: x[1]), max(t, key=lambda x: x[1]))
print(min(t, key=lambda x: (x[1], x[2])), max(t, key=lambda x: (x[1], x[2])))
```

### 예제 7 : `sorted()`의 `key`와 `reverse`
```py
x = [('apple','red',500),('kiwi','brown',300),('banana','yellow',300)]
y1 = sorted(x, key=lambda a: a[0], reverse=True)
y4 = sorted(x, key=lambda a: (a[2], a[0]))
print(y1, y4, sep='\n')
```

---

## 3. 실습

### 실습 [EX1] `f1~f4`를 `lambda`로 설계
```py
a = 10
l1 = lambda: print(1)
l2 = lambda: print(a + 1)
l3 = lambda x, y: print(max(x, y))
l4 = lambda x, y: (x + y)
```

### 실습 [EX6] `comp1~comp3`를 `lambda`로 구현
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))
print(min(t, key=lambda x: x[0]))
print(min(t, key=lambda x: x[1]))
print(min(t, key=lambda x: (x[1], x[2])))
```

### 실습 [EX8] 실수 반올림 후 제곱 (`map` 1회 사용)
```py
print(*map(lambda x: round(float(x)) ** 2, input().split()))
```

### 실습 [EX9] 가장 오래된 와인 제조코드 찾기
```py
code = sorted(input().split(), key=lambda x: (x[1:7], x[0], x[7]))
print(code[0])
```

### 실습 [EX10] 제품 창고 정렬 (제조연도 오름차순, 생산월 내림차순)
```py
x = tuple(sorted(eval(input()), key=lambda y: (y[1], -y[2])))
print(x)
```
