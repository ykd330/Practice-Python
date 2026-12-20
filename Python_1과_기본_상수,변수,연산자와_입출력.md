# 1과. 기본 상수, 변수, 연산자와 입출력

## 목차
- [1과. 기본 상수, 변수, 연산자와 입출력](#1과-기본-상수-변수-연산자와-입출력)
  - [목차](#목차)
  - [1. print함수, 주석](#1-print함수-주석)
    - [예제 1 : 다음 코드의 인쇄 결과를 예측하라](#예제-1--다음-코드의-인쇄-결과를-예측하라)
    - [예제 2 : 주석, 다음 코드의 인쇄 결과를 예측하라](#예제-2--주석-다음-코드의-인쇄-결과를-예측하라)
    - [예제 3 : 들여쓰기, 다음 코드의 인쇄 결과를 예측하라](#예제-3--들여쓰기-다음-코드의-인쇄-결과를-예측하라)
  - [2. print 함수의 옵션](#2-print-함수의-옵션)
    - [예제 4 : 출력할 내용의 연결과 분리](#예제-4--출력할-내용의-연결과-분리)
  - [3. 수치형 상수](#3-수치형-상수)
    - [예제 5 : 다음 코드를 실행하고 결과를 확인하라](#예제-5--다음-코드를-실행하고-결과를-확인하라)
    - [에제 6 : 다음 코드를 실행하여 실수 표현하는 방법을 이해하라](#에제-6--다음-코드를-실행하여-실수-표현하는-방법을-이해하라)
  - [4. 변수](#4-변수)
    - [예제 7 : 변수 사용 예](#예제-7--변수-사용-예)
  - [5. 변수의 동적 타입 결정](#5-변수의-동적-타입-결정)
    - [예제 8 : 파이썬은 변수의 타입을 명시적으로 지정하지 않는다](#예제-8--파이썬은-변수의-타입을-명시적으로-지정하지-않는다)
  - [6. 연산 종류 및 우선 순위](#6-연산-종류-및-우선-순위)
  - [7. 기본 산술 연산자의 이해](#7-기본-산술-연산자의-이해)
    - [예제 9 : 다음 기본 연산자가 사용된 코드의 실행 결과를 예측하라](#예제-9--다음-기본-연산자가-사용된-코드의-실행-결과를-예측하라)
  - [8. 특수 기능 문자(Escape Sequence)](#8-특수-기능-문자escape-sequence)
    - [예제 11 : 다음 코드의 인쇄 결과를 분석하고 Escape Sequence를 이해하라](#예제-11--다음-코드의-인쇄-결과를-분석하고-escape-sequence를-이해하라)
  - [9. 데이터 타입 변환](#9-데이터-타입-변환)
    - [에제 13 : 모든 type 이름은 class 이름이면서 변환함수(생성자)의 이름이다](#에제-13--모든-type-이름은-class-이름이면서-변환함수생성자의-이름이다)
    - [예제 14 : 기본 타입인 int, float, str에 대한 변환함수 동작은 다음과 같다](#예제-14--기본-타입인-int-float-str에-대한-변환함수-동작은-다음과-같다)
  - [10. 데이터 타입 변환 함수 연습](#10-데이터-타입-변환-함수-연습)
    - [예제 15 : 다음 코드의 인쇄 결과를 예측하고 코드를 수정하라](#예제-15--다음-코드의-인쇄-결과를-예측하고-코드를-수정하라)
  - [11. 키보드 입력 및 타입 변환](#11-키보드-입력-및-타입-변환)
    - [예제 17 : input() 함수](#예제-17--input-함수)
  - [12. 키보드로 여러 값 입력 받기](#12-키보드로-여러-값-입력-받기)
    - [에제 19 : 한 줄에 여러 값을 입력 받을 때는 split 메서드를 사용한다](#에제-19--한-줄에-여러-값을-입력-받을-때는-split-메서드를-사용한다)
    - [예제 20 : ,로 분리된 2개의 정수 입력 받기](#예제-20--로-분리된-2개의-정수-입력-받기)
  - [13. format 메서드를 이용한 다양한 인쇄](#13-format-메서드를-이용한-다양한-인쇄)
    - [예제 22 : format() 메서드로 형식 문자열을 생성하는 코드를 분석하라](#예제-22--format-메서드로-형식-문자열을-생성하는-코드를-분석하라)
    - [예제 23 : format 메서드의 다양한 인쇄 옵션을 이해하라](#예제-23--format-메서드의-다양한-인쇄-옵션을-이해하라)
  - [14. f-prefix를 이용한 다양한 인쇄](#14-f-prefix를-이용한-다양한-인쇄)
    - [예제 24 : f-prefix를 이용한 formatted string을 이해하라](#예제-24--f-prefix를-이용한-formatted-string을-이해하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX10\] 1. 4자리 수n의 각 자리 값을 d1, d2, d3, d4에 저장하라](#실습ex10-1-4자리-수n의-각-자리-값을-d1-d2-d3-d4에-저장하라)
    - [실습\[EX12\] 2. 다음 코드를 다음과 같이 디렉터리 정보가 인쇄되도록 코드를 수정하라](#실습ex12-2-다음-코드를-다음과-같이-디렉터리-정보가-인쇄되도록-코드를-수정하라)
    - [실습\[EX16\] 3. 다음에 설명하는 코드를 설계하라](#실습ex16-3-다음에-설명하는-코드를-설계하라)
    - [실습\[EX18\] 4. 두 수를 입력 받아 합을 인쇄하는 다음 코드를 구현하라](#실습ex18-4-두-수를-입력-받아-합을-인쇄하는-다음-코드를-구현하라)
    - [실습\[EX21\] 5. 공백으로 분리된 3개의 정수를 입력 받아 합을 인쇄하라](#실습ex21-5-공백으로-분리된-3개의-정수를-입력-받아-합을-인쇄하라)


## 1. print함수, 주석

### 예제 1 : 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
print('Hello')
print("Python")
print('홍길동', '나이 =', 20, "세")
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
Hello
Python
홍길동 나이 = 20 세
```

### 예제 2 : 주석, 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
print( "Hello" ) #Hello 인쇄합니다 print( "Python" )
print( "World" )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
Hello
World
```

### 예제 3 : 들여쓰기, 다음 코드의 인쇄 결과를 예측하라
> Source Code
```py
print('Hello')
  print("Python")
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
    print("Python")
IndentationError: unexpected indent
```
* Python은 들여쓰기 규정이 엄격하다.

## 2. print 함수의 옵션
* 출력할 내용들을 콤마로 열거하면 화면에 공백으로 구분하여 인쇄
* `sep` : 구분자 지정
  * 인쇄내용 사이에 출력될 내용 설정
  * default : 공백
* 함수 자체에서 줄바꿈함
  * `end` : 줄 끝에 넣을 문자 지정
  * default : `\n`

### 예제 4 : 출력할 내용의 연결과 분리
> Source Code
```py
print( "Hi", "Python" )

print( "Good", "Python", sep = "***" )

print( "Hello" )
print( )
print( "Python" )

print( "Welcome", "Python", sep = " ::: ", end = " ")
print( "World!" )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
Hi Python
Good***Python
Hello

Python
Welcome ::: Python World!
```

## 3. 수치형 상수
* 정수형(int) : 무제한의 수 표현 범위, 2/8/16/10 진수 표기 가능
* 논리형(bool) : True, False로 구성
* 실수형(float) : 10진수로만 표현, 소수부 16자리 유효 
### 예제 5 : 다음 코드를 실행하고 결과를 확인하라
> Source Code
```py
print( 12346578901234567890 )
print( 15, 0b1111, 0o17, 0xf )

print( True == 1, 5 > 10)
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
12346578901234567890
15 15 15 15
True False
```

### 에제 6 : 다음 코드를 실행하여 실수 표현하는 방법을 이해하라
> Source Code
```py
print( 3.14, -3.14 )
print( 1e-3, 1e3 )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
3.14 -3.14
0.001 1000.0
```

## 4. 변수
* 변수 작명 규칙
  * 가능 : 문자, 숫자, _ 
  * 불가 : 파이썬 키워드, 숫자 시작
  * 대 소문자 엄격히 구분

* 변수 이름 그 자체는 변수에 저장된 값을 의미
  * **변수가 좌변**에 있으면 우변식의 계산 결과 값을 변수에 저장
  * **변수가 우변**에 있으면 그 변수가 가지고 있는 값을 의미
  * **함수에 변수 이름을 전달**하면 그 변수가 가지고 있는 값을 전달
  * 같은 변수에 **다른 값을 대입**하면 이전 값 대신 새로 변경한 값 전달

### 예제 7 : 변수 사용 예
> Source Code
```py
abc1 = 10
Abc1 = abc1 + 1
my_name = 'KIM'
print('abc1', abc1, 'Abc1', Abc1, 'my_name', my_name)
abc1 = 20
print(abc1)
```

> 코드 흐름 해설
* `abc1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `Abc1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `my_name`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
abc1 10 Abc1 11 my_name KIM
20
```

## 5. 변수의 동적 타입 결정
* 변수의 타임은 대입된 ***우변의 타입***에 따라 결정된다.
  * a, b, c = 1, 2, 3 -> 각각의 좌변에 우변의 값을 대입 가능
    * 동일 타입일 필요 없음
* 대상의 데이터 타입을 알려주는 built-in 함수인 type()을 이용하여 타입을 확인
* type 함수는 print 함수와 달리 type(a, b) 처럼 여러 개를 받을 수 없다
* 한번 생성된 변수에 새로운 타입의 값이 대입되면 그 변수의 타입은 동적으로 변경

### 예제 8 : 파이썬은 변수의 타입을 명시적으로 지정하지 않는다
> Source Code
```py
a, b, c = 10, 3.14, 'hello'
print( type(a), type(b), type(c) )

a, b, c = b, c, 100
print( type(a), type(b), type(c) )
```

> 코드 흐름 해설
* `a, b, c`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
<class 'int'> <class 'float'> <class 'str'>
<class 'float'> <class 'str'> <class 'int'>
```

## 6. 연산 종류 및 우선 순위

<table>
    <thead>
        <tr>
            <th>순위</th>
            <th>종류</th>
            <th>연산</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td align="center">1</td>
            <td>괄호, display</td>
            <td>(), [], {}, {:}</td>
            <td>parenthesized expression<br>{list, dictionary, set} display</td>
        </tr>
        <tr>
            <td align="center">2</td>
            <td>Primary</td>
            <td>[], (),.</td>
            <td>Subscription, Slicing, Function Call,<br>Attribute reference</td>
        </tr>
        <tr>
            <td align="center">3</td>
            <td>거듭 제곱</td>
            <td>**</td>
            <td>Exponetiation</td>
        </tr>
        <tr>
            <td align="center">4</td>
            <td>부호, 비트 반전</td>
            <td>+, -, ~</td>
            <td>Positive, Negative, Bitwise not</td>
        </tr>
        <tr>
            <td align="center">5</td>
            <td>산술</td>
            <td>*, /, //, %, @</td>
            <td>Multiplication, Division, Remainder</td>
        </tr>
        <tr>
            <td align="center">6</td>
            <td>산술</td>
            <td>+, -</td>
            <td>Addition, Subtraction</td>
        </tr>
        <tr>
            <td align="center">7</td>
            <td>비트 시프트</td>
            <td><<, >></td>
            <td>Bitwise shifts</td>
        </tr>
        <tr>
            <td align="center">8</td>
            <td>비트</td>
            <td>&</td>
            <td>Bitwise AND</td>
        </tr>
        <tr>
            <td align="center">9</td>
            <td>비트</td>
            <td>^</td>
            <td>Bitwise XOR</td>
        </tr>
        <tr>
            <td align="center">10</td>
            <td>비트</td>
            <td>|</td>
            <td>Bitwise OR</td>
        </tr>
        <tr>
            <td align="center">11</td>
            <td>관계</td>
            <td>in, not in, is, is not, <, <=, >, >=, !=, ==</td>
            <td>Comparisons(item, id, object)</td>
        </tr>
        <tr>
            <td align="center">12</td>
            <td>논리</td>
            <td>not x</td>
            <td>booliean NOT
        </tr>
        <tr>
            <td align="center">13</td>
            <td>논리</td>
            <td>and</td>
            <td>Boolean AND</td>
        </tr>
        <tr>
            <td align="center">14</td>
            <td>논리</td>
            <td>or</td>
            <td>Boolean</td>
        </tr>
        <tr>
            <td align="center">15</td>
            <td>조건식</td>
            <td>x if C else y</td>
            <td>Ternary operator</td>
        </tr>
        <tr>
            <td align="center">16</td>
            <td>람다식</td>
            <td>lambda</td>
            <td>Lambda exptession</td>
        </tr>
        <tr>
            <td align="center">17</td>
            <td>대입식</td>
            <td>:=</td>
            <td>Assignment expression (version 3.8)</td>
        </tr>
    </body>
</table>

## 7. 기본 산술 연산자의 이해
* 문자열끼리 더하면 연결, 문자열과 정수를 곱하면 반복

### 예제 9 : 다음 기본 연산자가 사용된 코드의 실행 결과를 예측하라
> Source Code
```py
a, b = 10, 3
print( a**2, (-3)**2 )
print( a+b, a-b, a*b, a/b )
print( 10//3, 10%3, 2.5//2, 2.5%2 )
print( 10+20/2, (10+20)/2 )

print('Hello' + ' ' + 'Python')
print('Hello' * 2)
```

> 코드 흐름 해설
* `a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 코드 실행
```
100 9
13 7 30 3.3333333333333335
3 1 1.0 0.5
20.0 15.0
Hello Python
HelloHello
```

## 8. 특수 기능 문자(Escape Sequence)
* Back Slash()와 일반 문자를 조합하여 특수한 기능 문자를 나타낸다.
  * `\n` : 줄바꾸기
  * `\t` : TAB
  * 문자열 앞에 **r-prefix**를 쓰면 문자열 내부를 모두 순수 문자열로 취급

### 예제 11 : 다음 코드의 인쇄 결과를 분석하고 Escape Sequence를 이해하라
> Source Code
```py
print( "Hi\nPyth\ton" )
print( 'It\'s nice' )
print( "Back Slash => \\" )
print( r"Hi\nPyth\ton" )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
Hi
Pyth    on
It's nice
Back Slash => \
Hi\nPyth\ton
```

## 9. 데이터 타입 변환
* int는 **type의 이름**이며 **class의 이름**이다.
  * int는 함수가 아니라 int class를 이용하려 int type instance를 생성하는 생성자

* str은 어떤 대상을 전달하든지 양쪽에 문자열을 붙여서 문자열화 한다.
* 변환 함수와 동일한 타입이 전달되면 변환되지 않고 원본이 그대로 출력된다
  * 변환되지 않는 것이 아니라 전달 받은 값을 해당 타입의 instance를 생성하는 것

### 에제 13 : 모든 type 이름은 class 이름이면서 변환함수(생성자)의 이름이다
> Source Code
```py
print( type(int) )
print( type(10) )
a, b = int(3.14), int('10')
print( a, type(a), b, type(b) )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.
* `a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
<class 'type'>
<class 'int'>
3 <class 'int'> 10 <class 'int'>
```

### 예제 14 : 기본 타입인 int, float, str에 대한 변환함수 동작은 다음과 같다
> Source Code
```py
print(str(10), str(3.14), str('apple'))
print(int(4.89), int('13'), int(-10))
print(float(5), float('3.14'), float(1.78))
print(bool(1.5), bool(0.0), bool(True))
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
10 3.14 apple
4 13 -10
5.0 3.14 1.78
True False True
```

## 10. 데이터 타입 변환 함수 연습
### 예제 15 : 다음 코드의 인쇄 결과를 예측하고 코드를 수정하라
> Source Code
```py
a, b = '10', '20'
r = a + b
print(r)
```

> 코드 흐름 해설
* `a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `r`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
1020
```

## 11. 키보드 입력 및 타입 변환
* input() 함수 : Enter가 입력될 때까지 한 줄을 문자열로 받는다.
  * 필요하면 input() 결과를 int, float, str 등으로 변환하여 사용한다.
### 예제 17 : input() 함수
> Source Code
```py
x = input()
y = int(input())
z = float(input())

print(x, type(x))
print(y, type(y))
print(z, type(z))
```

> 코드 흐름 해설
* 표준 입력으로 한 줄을 읽어옵니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
hello python
123
1.14
hello python <class 'str'>
123 <class 'int'>
1.14 <class 'float'>
```

## 12. 키보드로 여러 값 입력 받기
* split 메서드 : 하나의 문자열에서 공백을 기준으로 단어를 분리한다.

* 분리 기준을 달리할 경우는 분리 문자열을 sep을 지정할 수 있다.
  * split 메서드는 문장에서 단어를 분리하므로 분리된 단어들으니 타입은 str이다.
  * 따라서 필요시 다시 int 등의 변환 함수를 이용하여 타입을 변환 하여야 한다.

### 에제 19 : 한 줄에 여러 값을 입력 받을 때는 split 메서드를 사용한다
> Source Code
```py
a, b, c = input().split()
print( a, b, c )
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
kim lee park
kim lee park
```

### 예제 20 : ,로 분리된 2개의 정수 입력 받기
> Source Code
```py
a, b = input().split( sep = ',')
a, b = int(a), int(b)
print( a + b )
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.
* `a, b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```py
10,20
30
```
## 13. format 메서드를 이용한 다양한 인쇄
* 형식 : "포맷 문자열".format() -> 형식화된 문자열을 생성

### 예제 22 : format() 메서드로 형식 문자열을 생성하는 코드를 분석하라
> Source Code
```py
s1 = '{}, {}'.format(10, 20)
s2 = '{0} + {0} = {2}'.format(2, 3, 2 + 2)
s3 = 'a = {a}, b = {b}'.format(a = 10, b = 20)

print(s1, s2, s3, sep = '\n')
```

> 코드 흐름 해설
* 코드를 순차적으로 실행하고 결과를 계산합니다.

> 실행 결과
```
10, 20
2 + 2 = 4
a = 10, b = 20
```

### 예제 23 : format 메서드의 다양한 인쇄 옵션을 이해하라
> Source Code
```py
print('{0:d} 0x{0:x} {0:f}'.format(100))
print('|{0:5s}|{0:5}|{1:2}|'.format('Hi','Good'))
print('|{0:5.1f}|{0:05.1f}|'.format(1.23))
print('|{0:<5}|{0:_^5}|{0:*>5}|'.format('Hi'))
print('{:,} {:.2%}'.format(1234, 0.245))
print('{{{}}}'.format(123) )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
100 0x64 100.000000 # d : 정수, x : 16진수, f : 실수
|Hi   |Hi   |Good| 
|  1.2|001.2|
|Hi   |_Hi__|***Hi|
1,234 24.50%
{123}
```

## 14. f-prefix를 이용한 다양한 인쇄
* f'...' 문자열로 -> {대상 : 형식}으로 인쇄 형식을 지정한다
  * 간단히 형식화된 문자열을 만들거나 인쇄할 경우는 f-prefix가 간편하다.
> Source Code
```py
name = 'mono'
age = 20
f1 = 11.3456

s = f'{name }, {age-10}'
print(s)

print(f'{f1:10.5f}')
print(f'name = {name}')
print(f'{age:>5}-{age:0>5}')
print(f'{age:<5}-{age:0^5}')
print(f'{123456789:,}')
print(f'{0.125:.2%}')
```

> 코드 흐름 해설
* `name`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `age`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `f1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `s`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
mono, 10
  11.34560
name = mono
   20-00020
20   -02000
123,456,789
12.50%
```

### 예제 24 : f-prefix를 이용한 formatted string을 이해하라


## 실습 모음
### 실습[EX10] 1. 4자리 수n의 각 자리 값을 d1, d2, d3, d4에 저장하라

> Template Code
```py
n = 1234
d1 = 
d2 =
d3 =
d4 = 
print( d1, d2, d3, d4 )
```

> Source Code
```py
n = 1234
d1 = n // 1000
d2 = (n // 100) % 10
d3 = (n // 10) % 10
d4 = n % 10
print( d1, d2, d3, d4 )
```

> 코드 흐름 해설
* `n`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d1`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d2`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d3`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `d4`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
1 2 3 4
```

### 실습[EX12] 2. 다음 코드를 다음과 같이 디렉터리 정보가 인쇄되도록 코드를 수정하라

$$\text{[ C:\\temp ]}$$

> Template Code
```py
print( 'C:\temp' )
```

> Source Code
```py
print( 'C:\\temp' )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
C:\temp
```

### 실습[EX16] 3. 다음에 설명하는 코드를 설계하라
* 변수 p에 제품 가격이 t에 세율이 문자열 형식으로 저장되어 있다
  * 변수 total에 판매 가격이 저장되도록 코드를 작성하라
  * 단, 제품 가격은 특판 기간이라 1,000원 미만을 절사하며 최종 결과는 정수로 출력한다.

> Template Code
```py
p, t = '123456', '12.5'

# 코드 작성

print( total )
```

> Source Code
```py
p, t = '123456', '12.5'
p, t = int(p), float(t)

total = int(((p + p * t / 100) // 1000) * 1000)

print( total )
```

> 코드 흐름 해설
* `p, t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
138000
```

### 실습[EX18] 4. 두 수를 입력 받아 합을 인쇄하는 다음 코드를 구현하라
* 정수는 입력 예시와 같이 두 줄에 걸쳐서 입력된다.
10<br>20

> Template Code
```py

print( a + b)
```

> Source Code
```py
a = input()
b = input()
a, b = int(a), int(b)

print( a + b)
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
10
20
30
```

### 실습[EX21] 5. 공백으로 분리된 3개의 정수를 입력 받아 합을 인쇄하라
> Template Code
```py
# 코드 작성

print( s )
```

> Source Code
```py
a, b, c = input().split()
a, b, c = int(a), int(b), int(c)

s = a + b + c

print( s )
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
10 20 30
60
```
