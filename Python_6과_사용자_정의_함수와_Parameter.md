# 6과. 사용자 정의 함수와 Parameter

## 목차
- [6과. 사용자 정의 함수와 Parameter](#6과-사용자-정의-함수와-parameter)
  - [목차](#목차)
  - [1. 함수의 정의와 호출](#1-함수의-정의와-호출)
    - [예제 1 : 함수의 정의](#예제-1--함수의-정의)
    - [함수의 리턴](#함수의-리턴)
    - [예제 2 : 함수는 함수 블록이 끝나거나 return 문을 만나면 종료된다](#예제-2--함수는-함수-블록이-끝나거나-return-문을-만나면-종료된다)
  - [2. 함수의 Parameter](#2-함수의-parameter)
    - [함수의 Parameter](#함수의-parameter)
    - [예제 3 : 함수는 호출 측의 argument를 전달 받는 parameter를 둘 수 있다.](#예제-3--함수는-호출-측의-argument를-전달-받는-parameter를-둘-수-있다)
    - [3. 함수의 Return](#3-함수의-return)
    - [예제 4 : 함수는 return 문에 의해 호출 측으로 값을 반환할 수 있다.](#예제-4--함수는-return-문에-의해-호출-측으로-값을-반환할-수-있다)
    - [예제 5 : 리턴 식이 여럿이면 결과 값들이 tuple로 pack되어 반환된다](#예제-5--리턴-식이-여럿이면-결과-값들이-tuple로-pack되어-반환된다)
  - [3. 함수의 호출과 복귀 시 name space의 변화](#3-함수의-호출과-복귀-시-name-space의-변화)
  - [4. Name의 Resolution 규정](#4-name의-resolution-규정)
    - [예제 7 : 다음 코드의 실행 결과를 예측하고 예측과 다르면 원인을 분석하라](#예제-7--다음-코드의-실행-결과를-예측하고-예측과-다르면-원인을-분석하라)
  - [5. Global Keyword](#5-global-keyword)
  - [6. 파이썬 함수의 argument와 변수 사용](#6-파이썬-함수의-argument와-변수-사용)
    - [예제 8 : 다음 코드의 결과를 예측하고 global의 역할을 이해하라](#예제-8--다음-코드의-결과를-예측하고-global의-역할을-이해하라)
    - [예제 9 : 함수의 parameter에 argument는 어떤 방법으로 전달 되는가?](#예제-9--함수의-parameter에-argument는-어떤-방법으로-전달-되는가)
  - [7. 전역, 지역 Namespace 확인](#7-전역-지역-namespace-확인)
    - [예제 10 : 다음 코드를 실행하여 결과를 확인하라](#예제-10--다음-코드를-실행하여-결과를-확인하라)
  - [8. 다양한 함수 Parameter](#8-다양한-함수-parameter)
    - [Position or Keyword Parameter(pPK)](#position-or-keyword-parameterppk)
    - [예제 11 : 다음 함수에서 pPK의 속성을 이해하고 오류를 찾으시오](#예제-11--다음-함수에서-ppk의-속성을-이해하고-오류를-찾으시오)
    - [예제 12 : 다음 함수에서 pPKd의 속성을 이해하여 보자](#예제-12--다음-함수에서-ppkd의-속성을-이해하여-보자)
    - [예제 13 : 다음 함수에서 pPKd의 속성을 이해하고 오류를 찾으시오](#예제-13--다음-함수에서-ppkd의-속성을-이해하고-오류를-찾으시오)
  - [9. Keyword Only Parameter](#9-keyword-only-parameter)
    - [예제 14 : 다음 함수에서 pk와 pKd의 속성을 이해하고 오류를 찾으시오](#예제-14--다음-함수에서-pk와-pkd의-속성을-이해하고-오류를-찾으시오)
    - [예제 15 : 다음 함수에서 pPK와 pK가 함께 사용된 경우의 동작을 이해하라](#예제-15--다음-함수에서-ppk와-pk가-함께-사용된-경우의-동작을-이해하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX6\] 1. 문자열 복제기](#실습ex6-1-문자열-복제기)


## 1. 함수의 정의와 호출
* 함수 작성법 :
  * 함수 **뒤**에 작성하거나 다음 줄부터 **들여쓰기** 후 작성
  * 여러 줄일 경우 들여쓰기를 유지하며 작성
  * ※들여쓰기가 해제될 경우(들여쓰기한 칸의 개수가 맞지 않을 경우) **함수 외부의 코드**로 인식
* 함수 선언문 : $\text{ def "Function_Name"() : }$
* 함수 사용 : **함수 정의 이후**엔 어디서든 사용할 수 있다.

### 예제 1 : 함수의 정의
> Source Code
```py
def func1() : print('func1') # func1 정의 : 호출 시 print

def func2() :
    print('func2') # func2 정의 : 호출 시 print

def func3() :
    print('func3-1') # func3 정의 : 호출시 print, print
    print('func3-2')

func1() # func1 실행

def func4() : # func4 정의 : print('func4-1'), return
    print('func4-1')
    return
    print('func4-2') # return되어 이 print는 실행되지 않음

func2()
func3()
func4()
```

> 코드 흐름 해설
* `func1` 함수를 정의합니다.
* `func2` 함수를 정의합니다.
* `print`로 결과를 출력합니다.
* `func3` 함수를 정의합니다.
* `func4` 함수를 정의합니다.

> 실행 결과
```
func1
func2
func3-1
func3-2
func4-1
```
### 함수의 리턴
* return 문은 함수 블록 어디에든 올 수 있으며 여러 번 있어도 무방하다.
  * 함수에서 return이 실행되면 이후 어떤 코드가 있던 실행되지 않고 즉시 함수가 종료된다
  * return은 식을 반환할 수 있으나 식이 없다면 None을 반환한다.

### 예제 2 : 함수는 함수 블록이 끝나거나 return 문을 만나면 종료된다
> Source Code
```py 
print('start')

def func1() : # 함수 func1 정의 : print('func1-1')실행, return
    print('func1-1')
    return
    print('func1-2')
    return None
    print('func1-3')

func1() # 함수 func1 호출
print(func1()) # 함수 func1 호출, 함수의 return값 출력(None)

print('stop') 
```
> 실행 결과
```
start
func1-1
func1-1 # <- print(func1())출력 시 func1()의 호출 결과
None # <- print(func1())출력 시 func1()이 return된 후 func1()의 반환 값 출력
stop
```

## 2. 함수의 Parameter

### 함수의 Parameter
* .Parameter는 function()에서 ()안에 기입하며 여러 개일 경우 ','로 열거 한다.
  * Parameter는 호출 시 전달된 값들로 초기화 되며 함수 내부에서 변수처럼 사용된다.
  * 단, Parameter 타입은 전달되는 argument에 의해 정해진다. -> 타입이 **동적으로 결정**된다
  * 원하지 않는 argument가 전달되면 문제가 발생할 수 있다.

### 예제 3 : 함수는 호출 측의 argument를 전달 받는 parameter를 둘 수 있다.

> Source Code
```py
def func1(a) :
    print('func1', a)

def func2(a, b) :
    c = a + b
    print('func2', a, b, c)

func1(10)
func1('kim')

func2(30, 40)
func2('kim', 'lew')
func2([1,2,3], [4,5,6])
func2('kim', 10) <- Error : 함수는 호출된다. | c = a + b에서 str과 int의 + 연산에서 Error가 발생한다.
```

> 코드 흐름 해설
* `func1` 함수를 정의합니다.
* `print`로 결과를 출력합니다.
* `func2` 함수를 정의합니다.
* `c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
func1 10
func1 kim
func2 30 40 70
func2 kim lew kimlew
func2 [1, 2, 3] [4, 5, 6] [1, 2, 3, 4, 5, 6]
#Error Code는 주석 처리함
```

### 3. 함수의 Return
* 형식 : return 식 -> 식의 계산 결과를 호출 츠긍로 반환
  * 호출 측은 호출한 자리에 반환 받은 값을 대체 시킨다


### 예제 4 : 함수는 return 문에 의해 호출 측으로 값을 반환할 수 있다.
> Source Code
```py
def func(a) :
    print(a)
    return a + 1 

func(10)
x = func(20)
print(x)
print(func(30))
```
> 코드 흐름 분석
* func(a) 정의 
  * name : func
  * parameter : a
    * 인자를 a로 받는 func라는 이름의 함수 정의
* func(10)
  * func 함수 호출
  * parameter는 10 | a = 10
  * a 값을 출력
  * a + 1 값을 리턴함
* x = func(20)
  * func 함수 호출
  * parameter는 20 | a = 20
  * a 값 출력
  * a + 1 (21)을 반환
  * x의 id가 obj인 '21'의 주소를 가리킴
* x의 값을 출력
* func(30)의 값을 출력
  * func 함수 호출
  * parameter는 30 | a = 30
  * a 값 출력
  * a + 1 (31)을 반환
  * 31값 출력

> 실행 결과
```
10
20
21
30
31
```

### 예제 5 : 리턴 식이 여럿이면 결과 값들이 tuple로 pack되어 반환된다
> Source Code
```py
def func(a, b) :
    return a + b, a - b, a *  b, a // b

print(func(10, 3))
```
> 코드 흐름 분석
* 

> 실행 결과
```
(13, 7, 30, 3)
```

## 3. 함수의 호출과 복귀 시 name space의 변화
* 함수를 호출하면 그 함수의  local name space가 생성된다. 

<table>
    <thead>
        <tr>
            <th>Name Space</th>
            <th>작동</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">Global name space</td>
            <td>코드 실행 순서대로 name이 생성되고 즉시 binding이 발생한다.</td>
        </tr>
        <tr>
            <td>함수를 정의하면 함수가 생성된 후 함수의 이름이 현재 name space에 binding 된다.</td>
        </tr>
        <tr>
            <td rowspan="5">Local namespace</td>
            <td>Local namespace는 함수 호출 시 <strong>local name들의 reference는 비운 상태</strong>로 생성된다.</td>
        </tr>
        <tr>
            <td>함수가 실행되면서 local namespace name들의 reference들이 object id들로 채워진다</td>
        </tr>
        <tr><td>함수의 parameter는 local name(변수)로 취급되며 argument로 binding된다</td></tr>
        <tr><td>함수의 return object의 id는 호출된 위치로 되돌려 진다 -> 호출 측에서 binding하여 사용</td></tr>
        <tr><td>함수 실행이 종료되면 local namespace가 제거 된다.</td></tr>
    </tbody>
</table>

## 4. Name의 Resolution 규정
* 일반적인 Name Resolution: name 검색 규정


### 예제 7 : 다음 코드의 실행 결과를 예측하고 예측과 다르면 원인을 분석하라
> Source Code
```py
cnt = 0

def func() :
    cnt += 1

func()
func()

print(cnt)
```
> 코드 분석
* def func()은 cnt += 1 수식을 해주는 함수
  * cnt는 전역 변수
  * 실행 시 인터프리터는 func의 local namespace에서 cnt 검색
  * local name space가 미리 생성되어 쓰기 동작을 하는 cnt 변수는 전역 변수가 아닌 local에서 탐색
  * local cnt 변수는 binding되지 않아 reference가 없으므로 오류 발생

> 실행 결과
```
UnboundLocalError: cannot access local variable 'cnt' where it is not associated with a value
```

## 5. Global Keyword
* 함수 내에서는 전역 변수에 대한 쓰기 동작이 불가능 하다.
  *  -> Global 선언

* global keyword를 사용하면 해당 변수의 name resolution 규정은 다음과 같다.

<table>
    <tr>
        <td rowspan="2">global</td>
        <td>읽기</td>
        <td>global -> built-in 순서로 검색, 없으면 NameError</td>
    </tr>
    <tr>
        <td>쓰기</td>
        <td>global만 검색 { 없으면 생성 | 있으면 갱신 }
    </tr>
</table>

## 6. 파이썬 함수의 argument와 변수 사용
* Argument로 전달되는 object의 id가 parameter name에 binding된다
  * immutable을 전달하면 원본 (caller측)의 값이 변경되지 않음
  * Mutable을 전달하면 원본의 (caller측)값이 변경될 수 있음
  * 함수 외부의 .b를 주소를 전달받아 내용을 수정하고 있으므로 global 선언은 불필요하다.


### 예제 8 : 다음 코드의 결과를 예측하고 global의 역할을 이해하라
> Source Code
```py 
def f2( ):
    global a
    global b
    a = 10
    b = 20
    c = 30 + d
    print(a, b, c)

a, c, d = 1, 3, 5
print(a)
f2()
print(a, b, c)
```
> 코드 분석
* f2
  * global a, b 선언 -> local namespace에 a, b는 생성되지 않음
  * b는 전역 변수가 아님 -> b를 global name space에 등록
  * c -> 함수 정의 시 local name space에 c 등록
  * d -> 전역 변수 d의 값 읽기

> 실행 결과
```
1
10 20 35
10 20 3
```

### 예제 9 : 함수의 parameter에 argument는 어떤 방법으로 전달 되는가?
$$section1$$
> Source Code
```py
def f1(a) :
    a = 100
    print(a)
    
a = 10

f1(a)
print(a)
```

> 코드 분석
* a는 전역 변수 - a = 10
* f1
  * def f1(a) - a를 argument로 받음
  * a에 100을 대입함
  * a의 값을 출력 <- local name space에 a를 등록한 후 전역변수 a의 id 값을 받아서 저장함
* a의 값을 출력 <- global name space의 a 

> 실행 결과
```
100
10
```
$$section 2$$
```py
def f2(x) :
    x[0] = 100
    x.append(200)
    print(x)

b = [1,2,3,4]

f2(b)
print(b)
```

> 코드 흐름 분석
* f2
  * x argument를 parameter로 받음 
  * x의 첫 번째 요소에 100 대입
  * list인 x에 list class의 append함수를 실행하여 200을 추가
  * x 값 출력
* list 'b' 선언 및 정의 [1, 2, 3, 4]
* f2()에 argument로 b를 주어 호출
* b의 값 출력

-> b는 list이므로 list인 b를 가리키는 id를 인자로 전달함<br>
--> 즉 b의 id를 받은 x와 b가 동일한 대상을 가리키므로 Multi binding이 발생함

> 실행 결과
```
[100, 2, 3, 4, 200]
[100, 2, 3, 4, 200]
```

## 7. 전역, 지역 Namespace 확인

<table>
    <thead>
        <tr>
            <th>함수</th>
            <th> 기능</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <td>pprint.pprint()</td>
            <td>dict를 보기 좋게 출력하기 위한 함수</td>
        </tr>
        <tr>
            <td>dir(__builtins__)</td>
            <td>built-in namespace의 내용을 보여주는 코드</td>
        </tr>
        <tr>
            <td>globals()</td>
            <td>global namespace의 내용 확인에 사용하는 built-in 함수</td>
        </tr>
        <tr>
            <td>locals()</td>
            <td>local namespace의 내용 확인에 사용하는 built-in 함수<br>단, global 영역에서 사용하면 global namespace를 반환함.</td>
        </tr>
    </tbody>
</table>

### 예제 10 : 다음 코드를 실행하여 결과를 확인하라
> Source Code
```py
import pprint as pp

msg = 'happy'

def func(a, b) :
    c = a + b
    pp.pprint(locals())
    return c

print(dir(__builtins__))
pp.pprint(globals())
print(func(10, 20))
```

> 코드 흐름 해설
* `func` 함수를 정의합니다.
* `print`로 결과를 출력합니다.
* 계산 결과를 호출 측으로 반환하고 함수를 종료합니다.
* `x`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
['ArithmeticError', 'AssertionError', 'AttributeError', 'BaseException', 'BaseExceptionGroup', 'BlockingIOError', 'BrokenPipeError', 'BufferError', 'BytesWarning', 'ChildProcessError', 'ConnectionAbortedError', 'ConnectionError', 'ConnectionRefusedError', 'ConnectionResetError', 'DeprecationWarning', 'EOFError', 'Ellipsis', 'EncodingWarning', 'EnvironmentError', 'Exception', 'ExceptionGroup', 'False', 'FileExistsError', 'FileNotFoundError', 'FloatingPointError', 'FutureWarning', 'GeneratorExit', 'IOError', 'ImportCycleError', 'ImportError', 'ImportWarning', 'IndentationError', 'IndexError', 'InterruptedError', 'IsADirectoryError', 'KeyError', 'KeyboardInterrupt', 'LookupError', 'MemoryError', 'ModuleNotFoundError', 'NameError', 'None', 'NotADirectoryError', 'NotImplemented', 'NotImplementedError', 'OSError', 'OverflowError', 'PendingDeprecationWarning', 'PermissionError', 'ProcessLookupError', 'PythonFinalizationError', 'RecursionError', 'ReferenceError', 'ResourceWarning', 'RuntimeError', 'RuntimeWarning', 'StopAsyncIteration', 'StopIteration', 'SyntaxError', 'SyntaxWarning', 'SystemError', 'SystemExit', 'TabError', 'TimeoutError', 'True', 'TypeError', 'UnboundLocalError', 'UnicodeDecodeError', 'UnicodeEncodeError', 'UnicodeError', 'UnicodeTranslateError', 'UnicodeWarning', 'UserWarning', 'ValueError', 'Warning', 'WindowsError', 'ZeroDivisionError', '_IncompleteInputError', '__build_class__', '__debug__', '__doc__', '__import__', '__lazy_import__', '__loader__', '__name__', '__package__', '__spec__', 'abs', 'aiter', 'all', 'anext', 'any', 'ascii', 'bin', 'bool', 'breakpoint', 'bytearray', 'bytes', 'callable', 'chr', 'classmethod', 'compile', 'complex', 'copyright', 'credits', 'delattr', 'dict', 'dir', 'divmod', 'enumerate', 'eval', 'exec', 'exit', 'filter', 'float', 'format', 'frozendict', 'frozenset', 'getattr', 'globals', 'hasattr', 'hash', 'help', 'hex', 'id', 'input', 'int', 'isinstance', 'issubclass', 'iter', 'len', 'license', 'list', 'locals', 'map', 'max', 'memoryview', 'min', 'next', 'object', 'oct', 'open', 'ord', 'pow', 'print', 'property', 'quit', 'range', 'repr', 'reversed', 'round', 'sentinel', 'set', 'setattr', 'slice', 'sorted', 'staticmethod', 'str', 'sum', 'super', 'tuple', 'type', 'vars', 'zip']
{'__builtins__': <module 'builtins' (built-in)>,
 '__doc__': None,
...
 'func': <function func at 0x0000028B1DBDF5E0>,
 'msg': 'happy',
...}
30
```

## 8. 다양한 함수 Parameter
* Argument 전달방식에 따라 다섯 가지 종류의 Parameter가 있다.

<table>
    <thead>
        <th>종류</th>
        <th>설명</th>
    </thead>
    <tbody>
        <tr>
            <td>위치-키워드(pPK, pPKd)<br>positional-or-ketyword</td>
            <td>위치나 키워드로 제ㄷ공될 수 있는 parameter 지정 <br> 예) def func(pPK, pPKd)</td>
        </tr>
        <tr>
</table>            

### Position or Keyword Parameter(pPK)
* pPK : 호출 시   "aP" 또는 "aK"로 전달 받을 수 있는 parameter
  * aP: 값만 전달하는 방식으로 해당 값과 동일한 위치에 놓은 parameter에 대응
  * aK: Keyword = value 형식으로 전달하며 해당 키워드의 parameter에 대응된다.
* aP, aK 규정
  * aK는 aP 뒤에만 위치 가능
  * aK들은 순서 무관 -> keyword가 있으므로 구분 가능

### 예제 11 : 다음 함수에서 pPK의 속성을 이해하고 오류를 찾으시오 
> Source Code
```py
def func(a, b): 			#pPK, pPK
    print('%d, %d' %(a, b))
    
func(10, 20)            		#aP, aP
func(a = 10, b = 20)    		#aK, aK
func(b = 10, a = 20)    		#aK, aK
func(10, b = 20)        		#aP, aK
func(a = 10, 20)       		#aK, aP <- 규정에 맞지 않음 : aK는 aP 뒤에 존재
func(20, a = 10)       		#aP, aK
```

> 코드 흐름 해설
* `func` 함수를 정의합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
...
    func(a = 10, 20)                    #aK, aP
                   ^
SyntaxError: positional argument follows keyword argument
```

### 예제 12 : 다음 함수에서 pPKd의 속성을 이해하여 보자
* pPKd: 호출 시 "aP", "aK", "aKd"로 전달 받을 수 있는 parameter
  * pPKd -> "Keyword = Value"로 정의, argument 전달이 없으면 기본 값을 사용한다.

```py
def func(a, b, c = 300, d = 400): 	    #pPK, pPK, pPKd, pPKd
    print('%d, %d, %d, %d' %(a, b, c, d))
    
func(10, 20)                              #aP, aP, (aKd), (aKd)
func(10, 20, 30)                          #aP, aP, aP, (aKd)
func(a = 10, b = 20)                      #aK, aK, (aKd), (aKd)
func(a = 10, b = 20, c = 30, d = 40)      #aK, aK, aK, aK
func(a = 10, b = 20, d = 40)              #aK, aK, (aKd), aK
func(10, 20, d = 40)                      #aP, aP, (aKd), aK
```

> 코드 흐름 해설
* `func` 함수를 정의합니다.
* `print`로 결과를 출력합니다.

```
10, 20, 300, 400
10, 20, 30, 400
10, 20, 300, 400
10, 20, 30, 40
10, 20, 300, 40
10, 20, 300, 40
```

### 예제 13 : 다음 함수에서 pPKd의 속성을 이해하고 오류를 찾으시오
> Source Code
```py
def func(a, b = 200, c): 		  #pPK, pPKd, pPK
    print('%d, %d, %d' %(a, b, c))

func(10, 20, 30)         		  #aP, aP, aP
```
> 코드 흐름 분석
* func(a, b = 200, c) <- pPKd(b = 200)는 pPK(a, c) 뒤에만 위치 가능

> 실행 결과
```
    def func(a, b = 200, c):              #pPK, pPKd, pPK
                         ^
SyntaxError: parameter without a default follows parameter with a default
```
## 9. Keyword Only Parameter
* pK, pKd: 호출 시 "aK" 또는 "aKd"로만 전달 받을 수 있는 parameter - *로 구분

### 예제 14 : 다음 함수에서 pk와 pKd의 속성을 이해하고 오류를 찾으시오
```py
def func(*, a, b = 200, c): 	    #pK, pKd, pK
    print('%d, %d, %d' %(a, b, c))
    
func(a = 10, b = 20, c = 30) 	    #aK, aK, aK
func(c = 30, b = 20, a = 10) 	    #aK, aK, aK
func(a = 10, c = 30)         	    #aK, aK
func(10, 20, 30)            	    #ap, ap, ap
```

> 코드 흐름 분석
* 함수 func 정의 param : *, a, b = 200, c
  * a, b, c 출력
* func 호출 : a = 10, b = 20, c = 30
* func 호출 : a = 30, b = 20, c = 10
* func 호출 : a = 10, c = 30
* func 호출 : 10, 20, 30 <- Error | pK, pKd로 정의되어 있어 ap 전달 시 Error


### 예제 15 : 다음 함수에서 pPK와 pK가 함께 사용된 경우의 동작을 이해하라
* pPK와 pK의 구분 : parameter list 중 "*"이후의 parameter는 모두 pK, pKd이다.

```py
def func(a, b = 200, *, c, d = 400, e): 	 #pPK, pPKd, pK, pKd, pK
    print('%d, %d, %d, %d, %d' %(a, b, c, d, e))
    
func(10, 20, c = 30, d = 40, e = 50)     	#aP, aP, aK, aK, aK
func(10, e = 50, c = 30)                	#aP, (aKd), aK, (aKd), aK
func(e = 50, c = 30, a = 10)            	#aK, (aKd), aK, (aKd), aK
```

> 코드 흐름 해설
* `func` 함수를 정의합니다.
* `print`로 결과를 출력합니다.

```
10, 20, 30, 40, 50
10, 200, 30, 400, 50
10, 200, 30, 400, 50
```

## 실습 모음

### 실습[EX6] 1. 문자열 복제기
> 다음 조건에 맞는 함수를 설계하라
* 함수 이름은 string_repeat
  * 문자열 s와 정수 n을 parameter로 받는다
  * 문자열 s를 n번 반복하여 생성한 문자열을 return한다
  * 함수 실행 결과를 절대 함수 안에서 인쇄하면 안된다
* 설계한 함수의 동작 검증은 반드시 주어진 템플릿을 이용

> Template Code
```py
def string_repeat(s, n) :

    # 코드 작성
    return x

y = string_repeat('kim', 2)
print(y)
print(string_repeat('hello', 3))
```

> Source Code
```py
def string_repeat(s, n) :

    # 코드 작성
    x = s * n
    return x

y = string_repeat('kim', 2)
print(y)
print(string_repeat('hello', 3))
```

> 코드 흐름 해설
* `string_repeat` 함수를 정의합니다.
* 계산 결과를 호출 측으로 반환하고 함수를 종료합니다.
* `y`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
kimkim
hellohellohello
```
