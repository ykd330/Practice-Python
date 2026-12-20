# Object와 Name Binding

## 목차
- [Object와 Name Binding](#object와-name-binding)
  - [목차](#목차)
  - [1. Object, Class, Instance](#1-object-class-instance)
    - [Object](#object)
    - [예제 1 : 다음 코드 결과를 분석하고 Instance의 개념을 이해하라](#예제-1--다음-코드-결과를-분석하고-instance의-개념을-이해하라)
    - [Object의 요소와 관련된 built-in 함수](#object의-요소와-관련된-built-in-함수)
    - [예제 2 : Object확인을 위한 Built-in 함수들의 동작을 이해하라](#예제-2--object확인을-위한-built-in-함수들의-동작을-이해하라)
  - [2. Method와 Attribute의 Referencing](#2-method와-attribute의-referencing)
    - [Referencing](#referencing)
    - [예제 3 : Class와 Instatnce를 이용한 Method의 실행 코드의 동작을 분석하라](#예제-3--class와-instatnce를-이용한-method의-실행-코드의-동작을-분석하라)
  - [3. 변수의 실체와 Name](#3-변수의-실체와-name)
    - [Namespace 동작 이해 1](#namespace-동작-이해-1)
    - [예제 5 : 다음 코드 결과를 확인하고 Name binding 개념을 이해하라](#예제-5--다음-코드-결과를-확인하고-name-binding-개념을-이해하라)
    - [Namespace와 Name Resolution](#namespace와-name-resolution)
      - [Namespace의 종류](#namespace의-종류)
      - [Name binding이 발생하는 경우](#name-binding이-발생하는-경우)
      - [Name resolution](#name-resolution)
    - [Namespace 동작 이해 2](#namespace-동작-이해-2)
    - [예제 6 : 아래 코드의 namespace 변화를 기록해보고 결과를 분석하라](#예제-6--아래-코드의-namespace-변화를-기록해보고-결과를-분석하라)
  - [4. Assignment와 Name Binding](#4-assignment와-name-binding)
    - [예제 7 : 다음 코드의 동작 결과를 예측하라](#예제-7--다음-코드의-동작-결과를-예측하라)
  - [5. Name Resolution 동작 확인](#5-name-resolution-동작-확인)
    - [예제 8 : 다음 코드를 실행하고 셜과를 예측하라](#예제-8--다음-코드를-실행하고-셜과를-예측하라)
    - [예제 9 : keyword](#예제-9--keyword)
  - [6. Namespace에서 Name 제거](#6-namespace에서-name-제거)
    - [예제 10 : 다음 코드의 오류를 분석하라](#예제-10--다음-코드의-오류를-분석하라)
    - [예제 11 : 다음 코드의 동작을 분석하라](#예제-11--다음-코드의-동작을-분석하라)


---
## 1. Object, Class, Instance

### Object
> 현상이나 대상을 프로그램에서 처리하기 위하여 표현한 것
>> Object : Class & Instance로 구분된다
>> Class : Object를 정의하는 측징을 요약한 템플릿 - int, float, str 등
>> Instatnce : Class를 이용하여 만든 실체 - Value값 등

### 예제 1 : 다음 코드 결과를 분석하고 Instance의 개념을 이해하라
> Source Code
```py
print(int, type(int))

x = int(10)
print(x, type(x))

y = int('20')
print(y, type(y))

print(10, type(10))
```
> 코드 분석
* print : int와 int의 type을 출력
* x에 정수 10 대입
* print : x의 값과 x의 type을 출력
* y에 문자열 '20'을 정수화 해서 대입
* print : y의 값과 t의 type을 출력
* print : 정수 10과 10의 type을 출력

> 실행 결과
```run
<class 'int'> <class 'type'> # <- print(int, type(int)) : int는 <class int>로 정의 되고 <class : type>에 포함
10 <class 'int'>
20 <class 'int'>
10 <class 'int'>
```

### Object의 요소와 관련된 built-in 함수
> Class 구성 : attribute(상수, 변수) + method(함수)
> ※ Class로 부터 생성된 instance도 class와 동일한 attribute와 mothod로 구성

|built-in|설명|
|:-:|---|
|dir(obj)|obj가 사용할 수 있는 주요 속성과 method 등의 정보 반환|
|type(obj)|obj의 type을 반환 (해당 obj를 생성한 class를 보여준다)|
|id(obj)|obj의 identity를 반환 (obj가 저장된 메모리 주소)|
|instance(obj, class)|type(obj)와 class가 일치하면 True, 다르면 False가 된다|
|is, is not 연산자|두 obj의 id가 같은지 비교하는 연산자(True, False 반환)|

### 예제 2 : Object확인을 위한 Built-in 함수들의 동작을 이해하라
> Source Code
```py
print(dir(int), dir(3), sep = '\n')
print(id(int), id(3))
print(isinstance(3, int))
print(isinstance(int, int))
print(isinstance(int, type))
a = 3
print(a is 3, a is not 3)
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.
* `x`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `y`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```run
['__abs__', ... 'to_bytes']
['__abs__', ... 'to_bytes']
140719444976320 140719445874000 # <- <class:int>의 메모리 주소, <class:int>로 만들어진 instance의 메모리 주소
True
False
True
True False
```
* 파이선은 **C의 struct**와 다르게 ***Class가 메모리에 구조화*** 되어 있다.

## 2. Method와 Attribute의 Referencing

### Referencing
> Class와 Instance는 기본적으로 attribute와 method를 갖는다.

* Class : `int.__add___`
* Instance : `(3).__add__(4)` <- instance가 method에 자동으로 전달함

### 예제 3 : Class와 Instatnce를 이용한 Method의 실행 코드의 동작을 분석하라
> Source Code

```py
print(int.__add__(3,4))
x = int(3)
print(x.__add__(4))
print((3).__add__(4))

print(str.upper("Hello")) # <- upper : str 값을 대문자로 변환
x = str("Hello")
print(x.upper())
print("Hello".upper()) 
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.
* `x`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과

```run
7
7
7
HELLO
HELLO
HELLO
```

## 3. 변수의 실체와 Name
> a = 2020 -> 다음과 같이 실제 메모리에 생성, 관리된다
> * 우변의 2020이 int class로 메모리에 생성
>
> 좌변의 name을 namespace에 생성하고 우변의 instance를 blinding한다. 
> * namespace : name들을 저장하는 공간, *name*과 *reference* 공간으로 나뉜다.*＃namespace = 주소표*
> * Name: 함수명, 변수명, class명 등 이름
> * Name binding: name의 reference 영역에 객체의 id를 저장

### Namespace 동작 이해 1
> Namespace에 등록되어 있는 name만 사용 가능

* 'del name' 문장을 사용하여 namespace에서 name을 제거할 수 있다
* 다른 name을 가진 변수가 동일한 값을 저장한다면 두 변수는 동일한 instance의 id를 가리키고 있다.

### 예제 5 : 다음 코드 결과를 확인하고 Name binding 개념을 이해하라
* Assignment에 의해 생성되는 name은 변수처럼 사용된다

<table>
    <thead>
        <tr>
            <th align="center">Source Code</th>
            <th align="center">실행 결과</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>a = 2020<br>b = 2020<br>$$\text{print(id(2020), id(a), id(b))}$$</td>
            <td>2003966272112<br>2003966272112<br>2003966272112</td>
        </tr>
    </tbody>
</table>

### Namespace와 Name Resolution

#### Namespace의 종류
* built-in namespace : built-in 함수, built-in Method, build-in ClassMethod 등의 **Name**관리
* global namespace : 모듈(.py)별로 존재 - static 전역변수
* local namespace : 함수, Class, Method 별로 존재 - 지역변수

#### Name binding이 발생하는 경우
* Assignment, Augmented assignment, Class, Method, 함수 등 을 Define, Import 를 할 때

#### Name resolution
> identifier를 Namespace에서 탐색하기 위한 규정
* identifier : 식별자 (함수, 변수, class의 이름 등)
* identifier가 발견되면 인터프리터가 namespace에서 탐색
> 순서 :<br>
> 읽기 : 하위 Local > 상위 Local > global > built-in > NameError<br>
> 쓰기 : 현 scope의 namespace에서만 검색 - 없으면 생성, 있으면 갱신

### Namespace 동작 이해 2
> 존재하는 name에 다른 객체가 binding되면 reference가 변경된다.

### 예제 6 : 아래 코드의 namespace 변화를 기록해보고 결과를 분석하라
```py
a = 10
print(id(a))

a = a + 1
b = 10
print(a, b)
print(id(a))
print(id(b))

print(globals()) # <- Global namespace의 name, reference를 {name : reference} 형태로 반환
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
140719445874224 # <-reference값 = '10'의 instance id값
11 10 <- identifier 'a', 'b'가 가진 reference 주소의 값을 가져와 출력
140719445874256 <- (a => '11')의 instance id값
140719445874224 <- (b => '10')의 instance id값
{... 'a': 11, 'b': 10} <- global namespace의 reference(주소)에 있는 instance의 값을 가져옴
```

## 4. Assignment와 Name Binding
> Assignment와 augmented assignment의 종류는 다음과 같다

<table>
    <thead>
        <tr>
            <th align="center">분류</th>
            <th align="center">기호</th>
            <th align="center">예</th>
            <th align="center">설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">assignment</td>
            <td align="center">=</td>
            <td align="center">a = 10</td>
            <td align="center">a에 객체 10을 바인딩</td>
        </tr>
        <tr>
            <td>augmented</td>
            <td rowspan="2" align="center">**=, +=, -=, //=, /=, %=, <<=, >>-, %=, \|=, ^=</td>
            <td rowspan="2" align="center">a += 10</td>
            <td rowspan="2" align="center">a에 a + 10 결과 객체를 바인딩</td> 
        </tr>
        <tr>
            <td align="center">assignment</td>
        </tr>
    </tbody> 
</table>



> 식과 문은 문법적으로 사용 위치가 다르다<br>
> 식 : 한 개의 객체로 될 수 있는 것
> 문 : 수행 가능한 최소한의 코드

### 예제 7 : 다음 코드의 동작 결과를 예측하라
> Source Code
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

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.
* `a *`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```bash

```

## 5. Name Resolution 동작 확인
### 예제 8 : 다음 코드를 실행하고 셜과를 예측하라
```py
x = id(10)
print(x)
id, int = 10, 20
print(id, int)
print(id(10))
```
```py
x = id(10) # <- x에 객체 '10'의 id
print(x) # <- print 함수 실행
id, int = 10, 20 # <- id, int를 global namespace에 등록
print(id, int) # <- global-namespace에 등록된 id, int의 reference가 가리키는 id 값 출력
print(id(10)) # <- global-namespace에 등록된 'id'값이 우선이므로 id함수 실행x - 오류
```


> 질문 : Built-in 함수 sum과 같은이름으로 변수를 만들어 사용하면? <br> global namespace가 우선 순위가 높아서 변수로 사용하게 되고 함수를 사용하기 힘들어진다.

### 예제 9 : keyword
> keyword는 built-in 함수명과 달리 name으로 사용할 수 없다.

```py
import keyword
print(keyword.kwlist)
```
|Keywords|
|:-:|
|$\text{False   await   else    import  assert  if  pass}$|
|$\text{None    break   except  in  async   not raise}$|
|$\text{True    class   finally lambda  del   or  try}$|


## 6. Namespace에서 Name 제거
### 예제 10 : 다음 코드의 오류를 분석하라

```py
x = y # y는 namespace에 등록되지 않음
a += 1 # a += 1은 a = a + 1로 해석 - a가 namespace에 등록되지 않음
print(a, x)
```



### 예제 11 : 다음 코드의 동작을 분석하라

```py
x = id(10)
print(x)
id, int = 10, 20
print(id, int)
del id
del int
print(id(10))
del x
print(x)
del float
```

<details>
    <summary>$$\text{코드 실행 분석도}$$</summary>

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Code as Source Code
    participant Interp as Interpreter
    participant Global as globalNamespace
    participant Builtin as built-in
    participant Mem as Memory

    rect rgb(245, 247, 250)
        Note over Builtin, Mem: 0. 초기화
        Builtin ->> Mem: 내장 함수(print, id, int 등) 객체 생성 및 주소 등록
    end

    rect rgb(235, 245, 255)
        Note over User, Mem: 1. x = id(10) 및 print(x)
        User ->> Code: x = id(10)
        Code ->> Interp: 대입문 실행 요청
        Interp ->> Builtin: 'id' 조회
        Builtin -->> Interp: id 함수 객체 주소 반환
        Interp ->> Mem: 정수 10 객체 조회/생성 후 주소(id) 반환
        Interp ->> Mem: id(10) 실행 -> 10의 메모리 주소 반환
        Interp ->> Mem: 반환된 주소값 객체 생성/조회 후 주소 반환
        Interp ->> Global: 'x'에 결과 주소 바인딩

        User ->> Code: print(x)
        Code ->> Interp: 출력 요청
        Interp ->> Global: 'x' 조회 -> 주소 반환
        Interp ->> Mem: 'x'가 가리키는 값 조회
        Interp ->> Builtin: 'print' 조회 -> 주소 반환
        Interp ->> Mem: print() 함수 실행
        Interp -->> User: 'x'의 값 출력
    end

    rect rgb(255, 248, 235)
        Note over User, Mem: 2. 전역 이름 섀도잉 (id, int = 10, 20)
        User ->> Code: id, int = 10, 20
        Code ->> Interp: 다중 대입 요청
        Interp ->> Mem: 정수 10, 20 객체 조회/생성 후 각 주소 반환
        Interp ->> Global: 'id' -> 10 주소, 'int' -> 20 주소 바인딩

        User ->> Code: print(id, int)
        Code ->> Interp: 출력 요청
        Interp ->> Global: 'id', 'int' 조회 (built-in보다 먼저 탐색)
        Global -->> Interp: 각각 10, 20의 주소 반환
        Interp ->> Mem: 10, 20 값 조회
        Interp ->> Builtin: 'print' 조회 및 실행
        Interp -->> User: 10, 20 출력
    end

    rect rgb(255, 240, 240)
        Note over User, Mem: 3. del로 이름 삭제 및 print(id(10))
        User ->> Code: del id / del int
        Code ->> Interp: 이름 바인딩 삭제 요청
        Interp ->> Global: 'id', 'int' 항목 제거 (내장 id/int는 유지)

        User ->> Code: print(id(10))
        Code ->> Interp: 실행 요청
        Interp ->> Global: 'id' 검색 -> 없음
        Interp ->> Builtin: 'id' 검색 -> 내장 id() 함수 주소 반환
        Interp ->> Mem: 10의 주소 계산 후 print()로 출력
        Interp -->> User: 10의 메모리 주소 출력
    end

    rect rgb(240, 248, 245)
        Note over User, Mem: 4. del x 후 print(x) -> NameError
        User ->> Code: del x
        Code ->> Interp: 'x' 바인딩 삭제 요청
        Interp ->> Global: 'x' 항목 제거

        User ->> Code: print(x)
        Code ->> Interp: 'x' 조회 요청
        Interp ->> Global: 'x' 없음
        Interp ->> Builtin: 'x' 없음
        Interp -->> User: NameError: name 'x' is not defined 출력
    end

```
</details>
