# 4과. Container의 구조 및 연산

## 1. Container의 구조 

### Container의 slot 구조 이해
> Container는 객체를 저장하는 것이 아니라 객체의 id를 저장
>> 데이터는 slot에 저장한다
>> 값(0, 10, -1, 3.14과 같은 숫자나 문자열 등)을 직접 저장하는 것이 아닌 값을 저장하고 있는 **Object의 주소**를 가리킨다.

### 예제 1 : 다음 예제의 인쇄 결과를 분석하고 container의 slot을 이해하라
> Source code
```py
l = [1, 2, 3, 1]

print(id(1), id(2), id(3, '', sep = '\n'))
print(id, (l, l[0], l[1], l[2], l[3], sep = '\n'))
```
> 실행 결과

```
140719237010704 # <- id(1)
140719237010736 # <- id(2)
140719237010768 # <- id(3)

1702041418880 # <- id(l)
140719237010704 # <- id(1) = l[0]
140719237010736 # <- id(2) = l[1]
140719237010768 # <- id(3) = l[2]
140719237010704 # <- id(1) = l[0]
```
* Container l은 list instance[1, 2, 3, 1]의 주소를 가리킨다.
* list instance[1, 2, 3, 1]의 각 값의 자리에는 실제 값이 아닌 값의 주소를 가지고 있다.
* list instance의 각 **slot**에 주소를 저장한다.

### str Container의 구조
> str은 container이므로 slot이 생성되며 개별 글자 객체의 주소(identity)를 갖는다.

### 예제 2 : str의 구조
> Source Code
```py
s = 'AB0A'

print(*map(id, 'AB0'), '', sep = '\n')
print(*map(id, (s, *s)), sep = '\n')
```
> 실행 결과
```
140719237105272 # <- 'A' obj의 주소
140719237105320 # <- 'B' obj의 주소
140719237104456 # <- 'O' obj의 주소

2264924306336 # <- str인 s 의 주소
140719237105272 # <- 'A' obj의 주소
140719237105320 # <- 'B' obj의 주소
140719237104456 # <- 'O' obj의 주소
140719237105272 # <- 'A' obj의 주소
```

## 2. 다중 Container의 구조

### 예제 3 : 다중 Container의 구조 이해

```py
l = [[1,2,3,1],{1,2},1]
print(*map(id, (l, *l)), sep = '\n')
print(*map(len, (l, l[0], l[1])))
```

```
2206934943040 # <- list인 l의 주소
2206933318784 # <- list인 1[0]의 주소
2206935090560 # <- list인 l[1]의 주소
140719237010704 <- int형 값 '1'의 obj 주소
3 4 2 <- list인 l의 슬롯 개수 | <- list인 l[0]의 슬롯 개수 | <- list인 l[1]의 슬롯 개수
```
※ Container의 길이는 Slot의 수와 같다.

## 3. Mutable Container의 아이템 

### 예제 4 : Mutable Container(list, dict)의 slot 변경
> Source Code

```py
l = [(1,2,3,4),{5,6},[7,8,9]]

print(len(l))
print(*l)
print(id(l[1]), id(l[2][1]))

l[1] = 10
l[2][1] = 20

print(*l)
print(id(l[1]), id(l[2][1]))
```
> 실행 결과
``` 
3 # <- list 'l'의 슬롯 개수
(1, 2, 3, 4) {5, 6} [7, 8, 9] # <- list 'l'의 각 슬롯의 주소가 가리키는 값 = 'l'의 값
2053314250112 140719237010928 # <- list 'l[1]'인 set의 주소를 가리키는 값 | list 'l[2]'인 list[7,8,9]의 idx 1번 값인 int형 '8'의 값을 가진 obj의 주소
(1, 2, 3, 4) 10 [7, 20, 9] # <- list 'l'의 idx 1(2번째 요소)의 주소를 '10'의 값을 가진 obj 주소로 변경
140719237010992 140719237011312 # <- list 'l[1]'이 가리키는 주소 값 | list 'l[2]'이 가리키는 주소 값
```

### 예제 5 : Mutable Container(list, set, dict)의 slot 추가
> item 추가 -> slot을 증가시키고 객체를 연결

> Source Code
```py
l = [(1,2,3,4),{5,6},[7,8,9]]

print(len(l))
print(*l)

l.insert(1,10)
l[2].add(20)

print(*l)
```

> 실행 결과
```
3 # <- list 'l'이 가진 슬롯의 개수
(1, 2, 3, 4) {5, 6} [7, 8, 9] # <- list 'l'의 슬롯의 주소가 가리키는 container들
(1, 2, 3, 4) 10 {20, 5, 6} [7, 8, 9] # <- list 'l'의 idx 2(3번 째 요소)가 가리키는 container에 .add(20)하여 슬롯을 증가시킨 후 '20'의 값을 가진 obj의 주소 추가
```

## 4. Container의 Multiple Binding
> Mutable - item이 동일해도 각각 생성한다면 namespace엔 각각 등록된다
> Immutable - Interpriter 의존적이다.


### 예제 6 : 동일한 item들을 갖는 container를 여러 name에 대입한 경우

```py
a = [1,2,3,4]
b = [1,2,3,4]
c = a
print(*map(id, (a,b,c)), sep = '\n')
print(a == b, a == c, a is b, a is c)

a[0] = 10
print(a[0], b[0], c[0])    
print(a == b, a == c, a is b, a is c)

d = (1,2,3,4)
e = (1,2,3,4)
f = d
print(*map(id, (d,e,f)), sep = '\n')
print(d[0], e[0], f[0], d is e, d is f)
```

```
# 각 Container a, b, c의 주소(id)
1919569362048
1919570527552
1919569362048

# a와 b와 c의 내용은 같지만 a와 b는 다른 객체 취급한다.
True True False True
10 1 10

# a와 c가 동일한 객체(id 값)을 공유하므로 a나 c가 바뀌면 나머지 하나도 같이 바뀌는 문제 발생 -> multiple bind
False True False True

# d, e, f가 모두 동일한 객체를 공유 - Immutable Container는 인터프리터 의존적이므로 다를 수 있음
1919571138320
1919571138320
1919571138320
1 1 1 True True
```

## 5. Sequence 타입의 {"*", "+"} 연산
> Sequence 타입은 동일한 두 Container 사이에 "**+**" 연산이 가능하다.
> Sequence 타입은 Container와 정수 사이에서 "**\***" 연산이 가능하다.
> 연산 시 새로운 Container 객체가 만들어진다

<table>
    <thead>
        <tr>
            <th>연산</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>s + t</td>
            <td>s와 t의 container를 연결하여 새로운 객체를 생성</td>
        </tr>
        <tr>
            <td>s * n 또는 n * s</td>
            <td>s를 n번 반복하여 container를 연결하여 새로운 객체를 생성</td>
        </tr>
    </tbody>
</table>

### 예제 7 : 다음 코드의 결과를 확인하고 생성된 container의 구조를 이해하라
> Source Code
```py
s1 = (1,2)
s2 = (3,4)

print(s1 + s2, s1 * 3)
print('ab' + 'cd', 3 * 'ab')
```
> 실행 결과
```
(1, 2, 3, 4) (1, 2, 1, 2, 1, 2)
abcd ababab
```

### 다중 Container의 +, * 연산
> 2레벨 이하의 Container가 mutable이면 multiple binding 문제가 발생할 수 있다.

### 예제 8 : 다음 코드의 연산 결과 새로 생성되는 container의 구조를 이해하라
> Source Code
```py
s1 = [[1,2],[3,4]]
s2 = [[5,6],[7,8]]

s3 = s1 + s2
s4 = s1 * 2

s1[0][0] = 9

print(s1, s2, s3, s4, sep = '\n')
print(*map(id,(*s1,*s2,*s3,*s4)), sep = '\n')
```
> 실행 결과
```
[[9, 2], [3, 4]] # <- s1 출력
[[5, 6], [7, 8]]
[[9, 2], [3, 4], [5, 6], [7, 8]] # <- s3 값 출력 - s1을 따라 변화함
[[9, 2], [3, 4], [9, 2], [3, 4]]
2183830895744
2183832520000
2183832714176
2183833166912
2183830895744
2183832520000
2183832714176
2183833166912
2183830895744
2183832520000
2183830895744
2183832520000
```
* 연산으로 생성된 새로운 Container는 연산에 사용된 Container의 객체를 그대로 가져오므로 값 변경 시 Multi Binding이 발생한다.

## 6. 다중 Container의 * 연산에 의한 다중 참조

### 예제 9 : 0으로 초기화한 다차원 list를 생성하는 다음 코드의 문제점은?
> Source Code
```py
a = [0] * 3
b = [[0]] * 3
c = [[0] * 3] * 3

print(a,b,c, sep = '\n')

a[0] = 2
b[0][0] = 3
c[0][0] = 4

print(a,b,c , sep = '\n')
```
> 실행 결과
```
[0, 0, 0]
[[0], [0], [0]]
[[0, 0, 0], [0, 0, 0], [0, 0, 0]]
[2, 0, 0]
[[3], [3], [3]]
[[4, 0, 0], [4, 0, 0], [4, 0, 0]]
```
