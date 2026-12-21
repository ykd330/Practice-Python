# 1과. 기본 상수, 변수, 연산자와 입출력

## 목차
- [1. 개념 정리](#1-개념-정리)
- [2. 예제](#2-예제)
- [3. 실습](#3-실습)

---

## 1. 개념 정리

### 1.1 `print()` 함수와 주석, 들여쓰기
* `print()`는 출력할 내용을 콤마(`,`)로 열거하면 공백으로 구분하여 출력하며, 기본적으로 줄바꿈(`\n`)을 수행합니다.
* `sep` 옵션: 출력 값 사이에 들어갈 구분자 (기본값: `' '`)
* `end` 옵션: 줄 끝에 들어갈 문자 (기본값: `'\n'`)
* 주석은 `#` 기호 뒤에 작성하며 실행 시 무시됩니다.
* 파이썬은 **들여쓰기(Indentation)** 규정이 엄격합니다.

### 1.2 수치형 상수와 변수
* **정수형(`int`)**: 무제한 크기 표현 가능, 2/8/16/10진수 표기 지원 (`0b`, `0o`, `0x`).
* **논리형(`bool`)**: `True`(1), `False`(0)로 구성.
* **실수형(`float`)**: 10진수 및 지수 표기(`1e-3`, `1e3`), 소수부 약 16자리 유효.
* **변수 작명 규칙**: 문자, 숫자, `_` 사용 가능 (숫자 시작·키워드 불가, 대소문자 구분).
* **동적 타입 결정**: 변수의 타입은 대입된 우변의 타입에 따라 결정되며, 재대입 시 동적으로 변경됩니다.

### 1.3 연산 종류 및 우선 순위
| 순위 | 종류 | 연산 | 설명 |
| :---: | --- | --- | --- |
| 1 | 괄호, display | `()`, `[]`, `{}`, `{:}` | 괄호식, 리스트·딕셔너리·셋 리터럴 |
| 2 | Primary | `[]`, `()`, `.` | 인덱싱, 슬라이싱, 함수 호출, 속성 참조 |
| 3 | 거듭제곱 | `**` | Exponentiation |
| 4 | 부호, 비트 반전 | `+`, `-`, `~` | 양수, 음수, 비트 NOT |
| 5 | 산술 | `*`, `/`, `//`, `%`, `@` | 곱셈, 나눗셈, 몫, 나머지 |
| 6 | 산술 | `+`, `-` | 덧셈, 뺄셈 |
| 7 | 비트 시프트 | `<<`, `>>` | 비트 이동 |
| 8 | 비트 | `&` | Bitwise AND |
| 9 | 비트 | `^` | Bitwise XOR |
| 10 | 비트 | `|` | Bitwise OR |
| 11 | 관계 | `in`, `not in`, `is`, `is not`, `<`, `<=`, `>`, `>=`, `!=`, `==` | 비교 연산 |
| 12 | 논리 | `not x` | Boolean NOT |
| 13 | 논리 | `and` | Boolean AND |
| 14 | 논리 | `or` | Boolean OR |
| 15 | 조건식 | `x if C else y` | 삼항 조건 연산자 |
| 16 | 람다식 | `lambda` | 익명 함수식 |
| 17 | 대입식 | `:=` | Assignment expression |

### 1.4 특수 기능 문자(Escape Sequence) & 문자열 연산
* 문자열끼리 `+` 하면 연결, 문자열과 정수를 `*` 하면 반복됩니다.
* `\n`(줄바꿈), `\t`(탭), `\\`(역슬래시), `\'`(작은따옴표).
* 문자열 앞에 `r` 접두사(raw string)를 붙이면 이스케이프 시퀀스를 일반 문자로 취급합니다.

### 1.5 데이터 타입 변환과 입출력
* 모든 타입 이름(`int`, `float`, `str`, `bool`)은 **class 이름이자 생성자(변환 함수)**입니다.
* `input()`: Enter 입력 전까지 한 줄을 **문자열(`str`)**로 반환합니다.
* `split(sep=...)`: 하나의 문자열을 구분자(기본 공백) 기준으로 분리해 문자열 리스트를 반환합니다.
* `format()` 메서드 / `f-string`(`f'{대상:형식}'`)으로 형식화된 문자열을 생성합니다.

---

## 2. 예제

### 예제 1 : `print()` 기본 출력
```py
print('Hello')
print("Python")
print('홍길동', '나이 =', 20, "세")
```
**실행 결과**
```text
Hello
Python
홍길동 나이 = 20 세
```

### 예제 2 : 주석
```py
print( "Hello" ) #Hello 인쇄합니다 print( "Python" )
print( "World" )
```
**실행 결과**
```text
Hello
World
```

### 예제 3 : 들여쓰기 오류
```py
print('Hello')
  print("Python")
```
**실행 결과**
```text
    print("Python")
IndentationError: unexpected indent
```

### 예제 4 : `print()` 옵션 (`sep`, `end`)
```py
print( "Hi", "Python" )
print( "Good", "Python", sep = "***" )
print( "Hello" )
print( )
print( "Python" )
print( "Welcome", "Python", sep = " ::: ", end = " ")
print( "World!" )
```
**실행 결과**
```text
Hi Python
Good***Python
Hello

Python
Welcome ::: Python World!
```

### 예제 5 : 정수형 및 논리형 상수
```py
print( 12346578901234567890 )
print( 15, 0b1111, 0o17, 0xf )
print( True == 1, 5 > 10)
```
**실행 결과**
```text
12346578901234567890
15 15 15 15
True False
```

### 예제 6 : 실수형 상수
```py
print( 3.14, -3.14 )
print( 1e-3, 1e3 )
```
**실행 결과**
```text
3.14 -3.14
0.001 1000.0
```

### 예제 7 : 변수 사용
```py
abc1 = 10
Abc1 = abc1 + 1
my_name = 'KIM'
print('abc1', abc1, 'Abc1', Abc1, 'my_name', my_name)
abc1 = 20
print(abc1)
```
**실행 결과**
```text
abc1 10 Abc1 11 my_name KIM
20
```

### 예제 8 : 동적 타입 결정
```py
a, b, c = 10, 3.14, 'hello'
print( type(a), type(b), type(c) )

a, b, c = b, c, 100
print( type(a), type(b), type(c) )
```
**실행 결과**
```text
<class 'int'> <class 'float'> <class 'str'>
<class 'float'> <class 'str'> <class 'int'>
```

### 예제 9 : 기본 산술 및 문자열 연산
```py
a, b = 10, 3
print( a**2, (-3)**2 )
print( a+b, a-b, a*b, a/b )
print( 10//3, 10%3, 2.5//2, 2.5%2 )
print( 10+20/2, (10+20)/2 )
print('Hello' + ' ' + 'Python')
print('Hello' * 2)
```
**실행 결과**
```text
100 9
13 7 30 3.3333333333333335
3 1 1.0 0.5
20.0 15.0
Hello Python
HelloHello
```

### 예제 11 : Escape Sequence & raw string
```py
print( "Hi\nPyth\ton" )
print( 'It\'s nice' )
print( "Back Slash => \\" )
print( r"Hi\nPyth\ton" )
```
**실행 결과**
```text
Hi
Pyth    on
It's nice
Back Slash => \
Hi\nPyth\ton
```

### 예제 13 : 타입 이름 = 클래스 / 생성자
```py
print( type(int) )
print( type(10) )
a, b = int(3.14), int('10')
print( a, type(a), b, type(b) )
```
**실행 결과**
```text
<class 'type'>
<class 'int'>
3 <class 'int'> 10 <class 'int'>
```

### 예제 14 : 기본 타입 변환 함수
```py
print(str(10), str(3.14), str('apple'))
print(int(4.89), int('13'), int(-10))
print(float(5), float('3.14'), float(1.78))
print(bool(1.5), bool(0.0), bool(True))
```
**실행 결과**
```text
10 3.14 apple
4 13 -10
5.0 3.14 1.78
True False True
```

### 예제 15 : 문자열 덧셈 주의
```py
a, b = '10', '20'
r = a + b
print(r)
```
**실행 결과**
```text
1020
```

### 예제 17 : `input()`과 타입 변환
```py
x = input()
y = int(input())
z = float(input())

print(x, type(x))
print(y, type(y))
print(z, type(z))
```
**실행 결과**
```text
# 입력: hello python / 123 / 1.14
hello python <class 'str'>
123 <class 'int'>
1.14 <class 'float'>
```

### 예제 19 : `split()`으로 여러 값 입력
```py
a, b, c = input().split()
print( a, b, c )
```
**실행 결과**
```text
# 입력: kim lee park
kim lee park
```

### 예제 20 : `,`로 분리된 2개의 정수 입력
```py
a, b = input().split( sep = ',')
a, b = int(a), int(b)
print( a + b )
```
**실행 결과**
```text
# 입력: 10,20
30
```

### 예제 22 : `format()` 메서드 기본
```py
s1 = '{}, {}'.format(10, 20)
s2 = '{0} + {0} = {2}'.format(2, 3, 2 + 2)
s3 = 'a = {a}, b = {b}'.format(a = 10, b = 20)

print(s1, s2, s3, sep = '\n')
```
**실행 결과**
```text
10, 20
2 + 2 = 4
a = 10, b = 20
```

### 예제 23 : `format()` 다양한 출력 옵션
```py
print('{0:d} 0x{0:x} {0:f}'.format(100))
print('|{0:5s}|{0:5}|{1:2}|'.format('Hi','Good'))
print('|{0:5.1f}|{0:05.1f}|'.format(1.23))
print('|{0:<5}|{0:_^5}|{0:*>5}|'.format('Hi'))
print('{:,} {:.2%}'.format(1234, 0.245))
print('{{{}}}'.format(123) )
```
**실행 결과**
```text
100 0x64 100.000000
|Hi   |Hi   |Good|
|  1.2|001.2|
|Hi   |_Hi__|***Hi|
1,234 24.50%
{123}
```

### 예제 24 : `f-string` 출력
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
**실행 결과**
```text
mono, 10
  11.34560
name = mono
   20-00020
20   -02000
123,456,789
12.50%
```

---

## 3. 실습

### 실습 [EX10] 4자리 수 `n`의 각 자리 값을 `d1, d2, d3, d4`에 저장하라
```py
n = 1234
d1 = n // 1000
d2 = (n // 100) % 10
d3 = (n // 10) % 10
d4 = n % 10
print( d1, d2, d3, d4 )
```
**실행 결과**
```text
1 2 3 4
```

### 실습 [EX12] 디렉터리 정보 `C:\temp` 인쇄
```py
print( 'C:\\temp' )
```
**실행 결과**
```text
C:\temp
```

### 실습 [EX16] 세율 적용 후 1,000원 미만 절사
* `p`(제품 가격), `t`(세율)이 문자열로 저장되어 있으며, 최종 결과는 정수로 출력.
```py
p, t = '123456', '12.5'
p, t = int(p), float(t)

total = int(((p + p * t / 100) // 1000) * 1000)
print( total )
```
**실행 결과**
```text
138000
```

### 실습 [EX18] 두 줄로 입력된 두 정수의 합
```py
a = input()
b = input()
a, b = int(a), int(b)
print( a + b )
```
**실행 결과**
```text
# 입력: 10 / 20
30
```

### 실습 [EX21] 공백으로 분리된 3개 정수의 합
```py
a, b, c = input().split()
a, b, c = int(a), int(b), int(c)
s = a + b + c
print( s )
```
**실행 결과**
```text
# 입력: 10 20 30
60
```
