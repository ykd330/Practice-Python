# 11과. Exception, Module, Package

## 목차

- [11과. Exception, Module, Package](#11과-exception-module-package)
  - [목차](#목차)
  - [1. 예외 처리를 위한 try ~ except문](#1-예외-처리를-위한-try--except문)
    - [예제 1 :다음 결과를 보고 try ~ except 문의 동작을 분석하라](#예제-1-다음-결과를-보고-try--except-문의-동작을-분석하라)
  - [2. 오류 확인과 오류 내용 인쇄](#2-오류-확인과-오류-내용-인쇄)
    - [예제 2 : 다음 코드의 문제점은? 오류 이름을 정확히 모르면 오류 처리 불가](#예제-2--다음-코드의-문제점은-오류-이름을-정확히-모르면-오류-처리-불가)
    - [예제 3 : Error Object와 오류 내용의 인쇄](#예제-3--error-object와-오류-내용의-인쇄)
  - [3. else, finally](#3-else-finally)
    - [예제 4 : except에 추가적으로 else, finally 사용이 가능하다](#예제-4--except에-추가적으로-else-finally-사용이-가능하다)
    - [예제 5 : 다양한 오류 대응 및 오류 무시](#예제-5--다양한-오류-대응-및-오류-무시)


## 1. 예외 처리를 위한 try ~ except문
* Exception: run time때 발생하는 모든 오류
  * try 코드를 수행하고 오류 발생하면 except로 이동하여 코드 실행, 안 하면 except문 skip
  * 단, except의 오류 이름과 동일한 경우 예외 코드 실행, 이름이 맞지 않으면 실행되지 않음


### 예제 1 :다음 결과를 보고 try ~ except 문의 동작을 분석하라
> Source Code
```py
try :
    a = 200
except NameError :
   print('NameError 1')

try :
    a = b
except NameError :
    print('NameError 2')
    b = 50
    a = b

print(a, b)
```
> 코드 흐름 분석
* 첫 번째 try ~ except 블록

* a = 200: 변수 a에 정수 200을 정상적으로 대입합니다. 예외가 발생하지 않습니다.

* except NameError : print('NameError 1'): try 블록에서 예외가 발생하지 않았으므로 건너뜁니다.

* 두 번째 try ~ except 블록

* a = b: 정의되지 않은 변수 b를 참조하려고 하므로 NameError 예외가 발생합니다.

* except NameError :: 발생한 예외가 NameError와 일치하므로 이 블록으로 즉시 이동합니다.

* print('NameError 2'): 'NameError 2'를 출력합니다.

* b = 50: 변수 b에 정수 50을 새로 정의(바인딩)합니다.

* a = b: 방금 정의한 b의 값(50)을 a에 덮어씌웁니다.

* print(a, b): 예외 처리 블록에서 변경·생성된 최종 값 a(50)와 b(50)를 공백으로 구분해 출력합니다.

> 실행 결과
```
NameError 2
50 50
```

## 2. 오류 확인과 오류 내용 인쇄

### 예제 2 : 다음 코드의 문제점은? 오류 이름을 정확히 모르면 오류 처리 불가
> Source Code
```py
try :
    a = b
except TypeError : 
    print('TypeError')
    b = 50
```

> 실행 결과
```
    a = b
        ^
NameError: name 'b' is not defined
```

> 오류 분석 
* NameError인데 TypeError로 지정하여 except문이 작동하지 않음

### 예제 3 : Error Object와 오류 내용의 인쇄
> SOurce Code
```py
try :
    a = int('3.14')
except Exception as e :
    print(type(e))
    print(type(e).__name__, e)
    a = int(3.14)

print(a)
```
> 코드 흐름 분석
* try :

  * a = int('3.14'): 문자열 '3.14'를 int로 직접 변환하려고 시도합니다. 파이썬에서 int()는 정수 형태의 문자열만 허용하고 소수점이 포함된 문자열은 변환하지 못하므로 ValueError 예외가 발생합니다.

* except Exception as e ::

  * Exception은 거의 모든 일반 예외의 최상위(부모) 클래스이므로 ValueError를 포착할 수 있으며, 발생한 예외 객체가 변수 e에 바인딩됩니다.

  * print(type(e)): 예외 객체 e의 클래스 타입 전체를 출력합니다. → <class 'ValueError'>

  * print(type(e).__name__, e):

    * type(e).__name__: 클래스 객체에서 이름 문자열만 꺼내 ValueError를 출력합니다.

    * e: 예외 객체에 담긴 에러 메시지를 함께 출력합니다. → invalid literal for int() with base 10: '3.14'

  * a = int(3.14): 문자열이 아닌 실수(float) 3.14를 int()에 전달하면 소수점 이하가 버림 처리되어 정수 3이 a에 저장됩니다.

* print(a): 예외 처리 블록에서 정상적으로 할당된 최종 값 3을 출력합니다.

> 실행 결과

```
<class 'ValueError'>
ValueError invalid literal for int() with base 10: '3.14'
3
```

## 3. else, finally
* else는 오류가 발생하지 않을 경우 수행되며 except의 else로 사용된다
* finally는 오류가 발생과 무관하게 항상 수행되며 else 없이도 사용 가능하다
  * finally는 except나 else에서 리턴하더라도 finally code는 실행한 후 리턴되게 된다

### 예제 4 : except에 추가적으로 else, finally 사용이 가능하다
> Source Code
```py
try :
    a = 10
except NameError :
    print('NameError')
    a += 20
else :
    a += 30
    
print(a)

# code 4 - 2
# try :
#     a = 10
#     a = b
# except NameError :
#     print('NameError')
#     a = 0
# else :
#     a += 30
# finally :
#     a += 40

# print(a)
```
> 코드 흐름 분석
1. 첫 번째 코드 (try ~ except ~ else)

* try : a = 10: 변수 a에 정수 10을 정상적으로 대입합니다. 예외가 발생하지 않습니다.

* except NameError :: try 블록에서 예외가 발생하지 않았으므로 건너뜁니다. (print('NameError'), a += 20 미실행)

* else : a += 30: try 블록이 예외 없이 정상 완료되었을 때만 실행됩니다. a에 30을 더해 40이 됩니다.

* print(a): 40을 출력합니다.

2. 두 번째 코드 (# code 4 - 2, try ~ except ~ else ~ finally)

* try :

* a = 10: a에 10을 대입합니다.

* a = b: 정의되지 않은 변수 b를 참조하려고 하므로 NameError 예외가 발생합니다.

* except NameError :: 발생한 예외가 NameError와 일치하므로 이 블록으로 즉시 이동합니다.

* print('NameError'): 'NameError'를 출력합니다.

* a = 0: a에 0을 대입합니다.

* else : a += 30: try 블록에서 예외가 발생했으므로 건너뜁니다.

* finally : a += 40: 예외 발생 여부와 상관없이 무조건 마지막에 실행됩니다. 방금 0이 된 a에 40을 더해 40이 됩니다.

* print(a): 40을 출력합니다.

> 실행 결과 
```
40

# code 4-2
NameError
40
```

### 예제 5 : 다양한 오류 대응 및 오류 무시
> Source Code
```py
n = int(input())
t = (1, 'kim', 2)

try :
    if n == 2 :
        a = b
    else :
        a = t[n] + 1
except TypeError as e : # 1
    print(type(e).__name__, e)
    a = 10
except NameError as e : # 2
    print(type(e).__name__, e)    
    a = 20
except IndexError as e : # 3
    print(type(e).__name__, e)    
    a = 30
finally :
    print(a)
```
> 코드 흐름 분석
* n = int(input()) / t = (1, 'kim', 2): 정수를 입력받아 n에 저장하고, 정수·문자열·정수가 섞인 길이 3짜리 튜플 t를 생성합니다.

* try : 블록

  * if n == 2 : a = b: n이 2이면 정의되지 않은 변수 b를 참조하므로 NameError가 발생합니다.

  * else : a = t[n] + 1: n이 2가 아니면 t[n]에 1을 더하려 합니다.

    * n이 0이면 t[0]\(1) + 1 = 2로 예외 없이 정상 완료됩니다.

    * n이 1이면 t[1]\('kim') + 1을 시도하므로 문자열과 정수를 더할 수 없어 TypeError가 발생합니다.

    * n이 3 이상이거나 -4 이하이면 튜플 범위를 벗어나 IndexError가 발생합니다.

    * (참고: n이 -1이면 t\[-1]은 2이므로 2 + 1 = 3으로 정상 완료, -2이면 'kim' + 1로 TypeError, -3이면 1 + 1 = 2로 정상 완료됩니다.)

except 블록 (발생한 예외에 맞는 하나만 실행)

  * \# 1 TypeError: 예외 이름과 메시지를 출력하고 a = 10을 대입합니다.

  * \# 2 NameError: 예외 이름과 메시지를 출력하고 a = 20을 대입합니다.

  * \# 3 IndexError: 예외 이름과 메시지를 출력하고 a = 30을 대입합니다.

* finally : print(a): 예외 발생 여부와 관계없이 항상 마지막에 실행되어 최종 a 값을 출력합니다.

> 실행 결과
```
# 0
0
2

# 1
TypeError can only concatenate str (not "int") to str
10

# 2 
NameError name 'b' is not defined
20

# 3
IndexError tuple index out of range
30
```
