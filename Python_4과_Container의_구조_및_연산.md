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

