# 6과. 사용자 정의 함수와 Parameter

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 함수 정의와 `return`
* `def 함수명(매개변수):` 형태로 정의하며, 들여쓰기 블록으로 본문을 구분합니다.
* `return`을 만나면 즉시 함수를 종료하고 값을 반환합니다(식이 없으면 `None`).
* 여러 값을 `return a, b`로 반환하면 **튜플로 pack**되어 반환됩니다.

### 1.2 함수 호출 시 Namespace & `global`
* 함수 호출 시 독립된 local namespace가 생성되며, 함수 종료 시 제거됩니다.
* 함수 내부에서 전역 변수에 **쓰기**를 하려면 `global 변수명` 선언이 필요합니다.
* Argument는 객체의 `id` 참조가 전달됩니다(Immutable은 원본 유지, Mutable은 내부 수정 시 원본 변경).

### 1.3 Parameter 종류
* **pPK (Positional-or-Keyword)**: 위치 또는 키워드로 전달 가능.
* **pPKd (기본값 있는 pPK)**: `c=300`처럼 기본값 지정. 반드시 pPK 뒤에 위치.
* **pK / pKd (Keyword-Only)**: `*` 뒤에 위치하며 반드시 키워드로만 전달 가능.

---

## 2. 예제

### 예제 1 & 2 : 함수 정의와 `return`
```py
def func1():
    print('func1-1')
    return
    print('func1-2')  # 실행 안 됨

print(func1())  # func1-1 출력 후 반환값 None 출력
```

### 예제 3 & 4 & 5 : Parameter와 다중 Return
```py
def func(a, b):
    return a + b, a - b, a * b, a // b

print(func(10, 3))  # (13, 7, 30, 3)
```

### 예제 7 : `UnboundLocalError`
```py
cnt = 0
def func():
    cnt += 1  # global 선언 없이 쓰기 시도 -> UnboundLocalError
```

### 예제 8 : `global` 키워드
```py
def f2():
    global a, b
    a = 10
    b = 20
    c = 30 + d
    print(a, b, c)

a, c, d = 1, 3, 5
f2()
print(a, b, c)  # 10 20 3
```

### 예제 9 : Immutable vs Mutable Argument 전달
```py
def f1(a):
    a = 100
a = 10
f1(a)
print(a)  # 10

def f2(x):
    x[0] = 100
    x.append(200)
b = [1, 2, 3, 4]
f2(b)
print(b)  # [100, 2, 3, 4, 200]
```

### 예제 11~15 : pPK, pPKd, pK, pKd 규칙
```py
def func(a, b=200, *, c, d=400, e):
    print(a, b, c, d, e)

func(10, e=50, c=30)        # 10 200 30 400 50
func(e=50, c=30, a=10)      # 10 200 30 400 50
```

---

## 3. 실습

### 실습 [EX6] 문자열 복제기
```py
def string_repeat(s, n):
    x = s * n
    return x

print(string_repeat('kim', 2))    # kimkim
print(string_repeat('hello', 3))  # hellohellohello
```
