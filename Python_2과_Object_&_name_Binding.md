# Object와 Name Binding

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
|$\text{None    break   except  in  async   not raise}|
|$\text{True    class   finally lambda  del   or  try}|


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

    participant Source code
    participant InterPriter
    participant globalNamespace as globalNamespace
    participant built-in as built-in
    participant Memory as Memory
    participant User 

    built-in ->> Memory: built-in함수 저장

    User ->> Source code: x = id(10)
    Source code ->> InterPriter: 변수 'x' 등록
    InterPriter ->> globalNamespace: 변수 'x' 검색 
    InterPriter ->> Memory: '10' 값을 가진 Object 검색, 없으면 생성
    Memory ->> InterPriter: '10' 값을 가진 Object의 id 반환  
    InterPriter ->> globalNamespace: 변수 'x'의 reference에 id 등록
    
    User ->> Source code: print(x)
    Source code ->> InterPriter: print()
    InterPriter ->> built-in: 'x' 검색
    InterPriter ->> built-in: 'x' id 요청
    built-in ->> InterPriter: 'x' id 반환
    InterPriter ->> Memory: 'x'의 주소 접근
    Memory ->> InterPriter: 'x' 정보 읽어옴
    InterPriter ->> built-in: print() 검색
    InterPriter ->> built-in: print() id 요청
    built-in ->> InterPriter: print() id 반환
    InterPriter ->> Memory: print()의 주소 접근
    Memory ->> InterPriter: print() 정보 읽어옴
    InterPriter ->> User: print() 실행, 인자는 'x'값 : 'x'값 출력

    User ->> Source code: id, int = 10, 20
    Source code ->> InterPriter: 변수 id, int 등록 및 갱신
    InterPriter ->> globalNamespace: 변수 'id', 'int' 검색, 없으면 등록
    InterPriter ->> Memory: Object'10', Object'20' 검색, 생성 및 id 요청
    Memory ->> InterPriter: id 반환
    InterPriter ->> globalNamespace: 변수 'id', 'int'에 반환된 id 등록

    User ->> Source code: print(id, int)
    Source code ->> InterPriter: print(id, int)
    InterPriter ->> globalNamespace: 변수 'id', 'int' 검색 및 id 요청
    globalNamespace ->> InterPriter: 변수 'id', 'int' id 반환
    InterPriter ->> Memory: 반환된 'id', 'int'의 주소 접근
    Memory ->> InterPriter: 'id', 'int' 정보 읽어옴
    InterPriter ->> built-in: print() 검색
    InterPriter ->> built-in: print() id 요청
    built-in ->> InterPriter: print() id 반환
    InterPriter ->> Memory: print()의 주소 접근
    Memory ->> InterPriter: print() 정보 읽어옴
    InterPriter ->> User: print() 실행, 인자는 'id', 'int'값 :'id', 'int'값 출력
    
    User ->> Source code: del id
    Source code ->> InterPriter: del id
    InterPriter ->> globalNamespace: 변수 'id' 검색 및 id 요청
    globalNamespace ->> InterPriter: 변수 'id' id 반환
    Memory ->> InterPriter: 'id' 정보 읽어옴
    InterPriter ->> built-in: del 검색
    InterPriter ->> built-in: del id 요청
    built-in ->> InterPriter: del id 반환
    InterPriter ->> Memory: del의 주소 접근
    Memory ->> InterPriter: del 정보 읽어옴
    InterPriter ->> globalNamespace: 변수 'id' 검색 및 삭제

    User ->> Source code: del int
    Source code ->> InterPriter: del int
    InterPriter ->> globalNamespace: 변수 'int' 검색 및 id 요청
    globalNamespace ->> InterPriter: 변수 'int' id 반환
    Memory ->> InterPriter: 'int' 정보 읽어옴
    InterPriter ->> built-in: del 검색
    InterPriter ->> built-in: del int 요청
    built-in ->> InterPriter: del int 반환
    InterPriter ->> Memory: del의 주소 접근
    Memory ->> InterPriter: del 정보 읽어옴
    InterPriter ->> globalNamespace: 변수 'int' 검색 및 삭제

    User ->> Source code: print(id(10))
    InterPriter ->> built-in: Object '10' 검색
    InterPriter ->> Memory: Object '10'의 주소 검색 및 요청
    Memory ->> InterPriter: Object '10'의 주소 반환
    Source code ->> InterPriter: print() 호출
    InterPriter ->> built-in: print() 검색
    InterPriter ->> built-in: print() id 요청
    built-in ->> InterPriter: print() id 반환
    InterPriter ->> Memory: print()의 주소 접근
    Memory ->> InterPriter: print() 정보 읽어옴
    InterPriter ->> User: print() 실행, 인자는 Object '10'의 주소 값 : Object '10'의 주소 값 출력 

    User ->> Source code: del x
    Source code ->> InterPriter: del x
    InterPriter ->> globalNamespace: 변수 'x' 검색 및 id 요청
    globalNamespace ->> InterPriter: 변수 'x' id 반환
    Memory ->> InterPriter: 'x' 정보 읽어옴
    built-in ->> InterPriter: del id 반환
    InterPriter ->> Memory: del의 주소 접근
    Memory ->> InterPriter: del 정보 읽어옴
    InterPriter ->> globalNamespace: del 실행 : 변수 'x' 검색 및 삭제

    User ->> Source code: print(x)
    Source code ->> InterPriter: print(x)
    InterPriter ->> globalNamespace: 변수 'x' 검색 및 id 요청
    globalNamespace ->> InterPriter: 변수 'x' 없음
    InterPriter ->> built-in: 변수 'x' 검색 및 id 요청
    InterPriter ->> built-in: 변수 'x' 없음
    InterPriter ->> User: Error 출력
```
</details>
