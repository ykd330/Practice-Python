# 2과. Object와 Name Binding

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 Object, Class, Instance
* **Object**: 현상이나 대상을 프로그램에서 처리하기 위해 표현한 것 (Class & Instance로 구분).
* **Class**: Object를 정의하는 특징을 요약한 템플릿 (`int`, `float`, `str` 등).
* **Instance**: Class를 이용해 메모리에 생성한 실체 (값 등).

### 1.2 Object 확인용 built-in 함수
| built-in | 설명 |
| :---: | --- |
| `dir(obj)` | `obj`가 사용할 수 있는 주요 속성과 method 정보 반환 |
| `type(obj)` | `obj`의 타입(생성한 class) 반환 |
| `id(obj)` | `obj`의 identity(메모리 주소) 반환 |
| `isinstance(obj, class)` | `obj`가 `class`의 인스턴스이면 `True`, 아니면 `False` |
| `is`, `is not` | 두 객체의 `id`가 같은지 비교 (`True`/`False`) |

### 1.3 Method와 Attribute Referencing
* Class와 Instance는 attribute와 method를 가집니다.
* Class 호출: `int.__add__(3, 4)`
* Instance 호출: `(3).__add__(4)` (인스턴스가 첫 번째 인자로 자동 전달)

### 1.4 Namespace와 Name Binding / Resolution
* **Namespace**: name과 reference(객체 주소)를 저장하는 공간.
  * **built-in namespace**: 내장 함수·클래스 이름 관리
  * **global namespace**: 모듈(`.py`)별 존재
  * **local namespace**: 함수, 클래스, 메서드별 존재
* **Name Resolution 탐색 순서**
  * 읽기: 하위 Local → 상위 Local → Global → Built-in → `NameError`
  * 쓰기: 현재 scope의 namespace에서만 검색 (없으면 생성, 있으면 갱신)
* `del name`으로 namespace에서 name을 제거할 수 있습니다.
* 파이썬 키워드(`False`, `None`, `True`, `if`, `def`, `lambda` 등)는 변수명으로 사용할 수 없습니다.

### 1.5 Assignment와 Augmented Assignment
| 분류 | 기호 | 예 | 설명 |
| :---: | :---: | :---: | --- |
| assignment | `=` | `a = 10` | `a`에 객체 `10`을 바인딩 |
| augmented assignment | `**=`, `+=`, `-=`, `//=`, `/=`, `%=`, `<<=`, `>>=`, `|=`, `^=` | `a += 10` | `a`에 `a + 10` 결과 객체를 바인딩 |

---

## 2. 예제

### 예제 1 : Instance 개념
```py
print(int, type(int))
x = int(10)
print(x, type(x))
y = int('20')
print(y, type(y))
print(10, type(10))
```
**실행 결과**
```text
<class 'int'> <class 'type'>
10 <class 'int'>
20 <class 'int'>
10 <class 'int'>
```

### 예제 2 : Object 확인용 built-in 함수
```py
print(dir(int), dir(3), sep = '\n')
print(id(int), id(3))
print(isinstance(3, int))
print(isinstance(int, int))
print(isinstance(int, type))
a = 3
print(a is 3, a is not 3)
```
**실행 결과**
```text
['__abs__', ... 'to_bytes']
['__abs__', ... 'to_bytes']
140719444976320 140719445874000
True
False
True
True False
```

### 예제 3 : Class와 Instance를 이용한 Method 호출
```py
print(int.__add__(3,4))
x = int(3)
print(x.__add__(4))
print((3).__add__(4))

print(str.upper("Hello"))
x = str("Hello")
print(x.upper())
print("Hello".upper())
```
**실행 결과**
```text
7
7
7
HELLO
HELLO
HELLO
```

### 예제 5 : Name Binding 개념
```py
a = 2020
b = 2020
print(id(2020), id(a), id(b))
```
**실행 결과**
```text
2003966272112
2003966272112
2003966272112
```

### 예제 6 : Namespace 변화 확인
```py
a = 10
print(id(a))

a = a + 1
b = 10
print(a, b)
print(id(a))
print(id(b))
print(globals())
```
**실행 결과**
```text
140719445874224
11 10
140719445874256
140719445874224
{... 'a': 11, 'b': 10}
```

### 예제 7 : Assignment와 Augmented Assignment
```py
a = 20
b = 4

print(id(a), a)
a += 1
print(id(a), a)
a -= b
print(id(a), a)
a *= b + 2
print(id(a), a)
```

### 예제 8 : Name Resolution 섀도잉
```py
x = id(10)
print(x)
id, int = 10, 20
print(id, int)
print(id(10))  # global namespace의 'id'(정수 10)가 built-in 함수 id()를 가려 TypeError 발생
```

### 예제 9 : 키워드 목록 확인
```py
import keyword
print(keyword.kwlist)
```

### 예제 10 : 미등록 Name 오류
```py
x = y    # NameError: y가 namespace에 없음
a += 1   # NameError: a = a + 1에서 우변의 a가 namespace에 없음
print(a, x)
```

### 예제 11 : `del`로 Namespace에서 Name 제거
```py
x = id(10)
print(x)
id, int = 10, 20
print(id, int)
del id
del int
print(id(10))  # 전역 이름 삭제 후 다시 built-in id() 사용 가능
del x
print(x)       # NameError 발생
del float      # global에 없어 NameError 발생
```

---

## 3. 실습
> 이 단원에는 별도의 실습 문제가 없습니다.
