# 9과. 제어문, 반복문

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

* **`if` 문**: 조건식이 참이면 들여쓰기 블록을 수행합니다. (들여쓰기는 C언어의 `{}` 역할)
* **`if ~ else`**: 참이면 `if` 블록, 거짓이면 `else` 블록 수행.
* **`if ~ elif ~ else`**: 위에서부터 차례대로 검사하며 **가장 먼저 참이 되는 블록 하나만** 수행하고 빠져나옵니다.
* **`pass` 문**: 문법적으로 문장이 필요한 자리(빈 `if`, 함수, 클래스 등)를 비워둘 때 오류를 방지하는 자리 표시자입니다.

---

## 2. 예제

### 예제 1 : `if` 문 기본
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
**실행 결과**
```text
[1]
[2]
[3]
[4]
[7]
```

### 예제 2 : `if ~ else`
```py
a, b = 10, 20
if a > b: print('[1]')
else: print('[2]')
print('[3]')
```
**실행 결과**
```text
[2]
[3]
```

### 예제 3 : `if` vs `elif`
```py
a, b = 10, 20

# code 1 (조건이 참인 것 모두 실행)
if a > b: print('[1]')
if a < b: print('[2]')
if a != b: print('[3]')

# code 2 (처음 참인 하나만 실행)
if a > b: print('[1]')
elif a < b: print('[2]')
elif a != b: print('[3]')
else: print('[4]')
```
**실행 결과**
```text
# code 1
[2]
[3]
# code 2
[2]
```

### 예제 4 : 빈 블록 오류와 `pass`
```py
if True:
    print('[1]')
else:
    pass
print('[2]')
```

---

## 3. 실습

### 실습 [EX6] 2, 3, 5의 배수 판별 함수
```py
def compare(num):
    if num % 2 == 0: return 2
    if num % 3 == 0: return 3
    if num % 5 == 0: return 5
    return 0

print('3 =>', compare(3))
print('62 =>', compare(62))
print('25 =>', compare(25))
print('157 =>', compare(157))
```

### 실습 [EX7] 점수별 학점 반환 함수
```py
def func(n):
    d = {100: 'A', 90: 'A', 80: 'B', 70: 'C', 60: 'D'}
    if (n > 100) or (n < 0): return "ERROR"
    if n < 60: return 'F'
    return d[(n // 10) * 10]

print(func(int(input())))
```

### 실습 [EX8] 주차장 요금 계산
```py
time = int(input())

def fee(time):
    if time < 10: return 0
    elif time <= 30: return 500
    f = (((time - 1) // 10)) - 2
    f = 500 + (300 * f)
    return 50000 if f > 50000 else f

print(fee(time))
```
