# 10과. 주요 Container Method

## 목차

- [10과. 주요 Container Method](#10과-주요-container-method)
  - [목차](#목차)
  - [1. Mutable Sequence Type 연산 정리](#1-mutable-sequence-type-연산-정리)
  - [2. list Method의 이해](#2-list-method의-이해)
    - [예제 1 : 다음 코드 결과를 분석하고 list Method들의 동작을 이해하라](#예제-1--다음-코드-결과를-분석하고-list-method들의-동작을-이해하라)
  - [2. set 연산자와 Method](#2-set-연산자와-method)
  - [3. set 연산자 및 메서드 동작 이해](#3-set-연산자-및-메서드-동작-이해)
    - [예제 11 : 다음 set의 연산과 메서드의 동작을 분석하라](#예제-11--다음-set의-연산과-메서드의-동작을-분석하라)
  - [실습 모음](#실습-모음)
    - [실습\[EX2\] 1. 키 순서대로 자리에 배치한 학급에 전학생이 왔다 자리를 찾아주자](#실습ex2-1-키-순서대로-자리에-배치한-학급에-전학생이-왔다-자리를-찾아주자)
    - [실습\[EX12\] 2. 빵을 두 군데서 받은 학생은 모두 몇 명?](#실습ex12-2-빵을-두-군데서-받은-학생은-모두-몇-명)


## 1. Mutable Sequence Type 연산 정리

<table>
    <thead>
        <tr>
            <th>연산자, 메서드</th>
            <th>설명</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>s[m] = t</td>
            <td>s[m] 항목을 x로 변경</td>
        </tr>
        <tr>
            <td>s[m:n:k] = t</td>
            <td>s[m:n:k]가 t의 item들로 대체됨 -> step이 1이면 좌, 우변의 item수 무관</td>
        </tr>
        <tr>
            <td>s[:] = t</td>
            <td>교체할 iterable t의 길이와 상관 없이 전체 교체 -> slot의 축소 또는 확장</td>
        </tr>
        <tr>
            <td>del s[m]</td>
            <td>s[m] 항목을 제거함 -> slot 축소</td>
        </tr>
        <tr>
            <td>del s[m:n:k]</td>
            <td>s[m:n:k]의 항목을 제거함 -> slot 축소</td>
        </tr>
        <tr>
            <td>del s[:] 또는 s.clear()</td>
            <td>s의 모든 할목을 제거함 -> slot 수를 0으로 하여 빈 container로 만든다</td>
        </tr>
        <tr>
            <td>x = s[:] 또는 x = s.copy()</td>
            <td>s의 얕은 복사본(1레벨 container만 복사)을 생성한다 -> 새 instance 생성</td>
        </tr>
        <tr>
            <td>s += t 또는 s.extend(t)</td>
            <td>s에 iterable t를 연결하여 container의 slot을 확장</td>
        </tr>
        <tr>
            <td>s *= n</td>
            <td>s * n로 s의 container의 slot을 확장</td>
        </tr>
        <tr>
            <td>s.append(x)</td>
            <td>list의 끝에 x를 추가함</td>
        </tr>
        <tr>
            <td>s.insert(m,x)</td>
            <td>x를 s의 m 인덱스에 삽입함</td>
        </tr>
        <tr>
            <td>x = s[::-1]</td>
            <td>s의 item들의 순서를 뒤집은 새로운 객체를 생서앟여 x에 binding -> 원본 불변</td>
        </tr>
        <tr>
            <td>s.reverse()</td>
            <td>s의 item들을 순서를 모두 뒤집는다 -> 원본에 직접 조작</td>
        </tr>
        <tr>
            <td>s.pop(m)</td>
            <td>m번 인덱스(생략시 -1)에 있는 item 반환, s에서 제거, 없으면 IndexError 발생</td>
        </tr>
        <tr>
            <td>s.remove(x)</td>
            <td>s에서 x와 동일한 첫번째 item 제거, 리턴 없음, 없으면 ValueError 발생</td>
        </tr>
        <tr>
            <td>s.sort(*, reverse, key)</td>
            <td>s의 item들을 오름차순 정렬(reverse=True이면 내림차순), key는 비교함수</td>
        </tr>
    </tbody>
</table>

## 2. list Method의 이해

### 예제 1 : 다음 코드 결과를 분석하고 list Method들의 동작을 이해하라
> Source Code
```py
l = [1]
print(l)

l.append(4)
l.insert(1, 5)
l.append((3, 'KIM'))
l.extend((6, 'LEW'))
print(l)

l.remove(1)
print(l)

x = l.pop()
y = l.pop(2)
print(x, y)
print(l)

l= [1,8,10,4,5]
print(l)
l.reverse()
print(l)
l.sort()
print(l)
l.sort(reverse = True)
print(l)
```
> 코드 흐름 분석
1. 리스트 생성 및 요소 추가

* l = [1]: 원소 1 하나를 담은 리스트 l을 생성합니다. ([1])

* l.append(4): 리스트 끝에 4를 추가합니다. ([1, 4])

* l.insert(1, 5): 인덱스 1 위치에 5를 삽입합니다. ([1, 5, 4])

* l.append((3, 'KIM')): 튜플 (3, 'KIM')을 하나의 원소로 리스트 끝에 추가합니다. ([1, 5, 4, (3, 'KIM')])

* l.extend((6, 'LEW')): 튜플 (6, 'LEW')의 각 요소를 풀어서 리스트 끝에 확장합니다. ([1, 5, 4, (3, 'KIM'), 6, 'LEW'])

* print(l): [1, 5, 4, (3, 'KIM'), 6, 'LEW']를 출력합니다.

2. 요소 삭제 (remove, pop)

* l.remove(1): 값이 1인 첫 번째 요소를 찾아 삭제합니다. ([5, 4, (3, 'KIM'), 6, 'LEW'])

* print(l): [5, 4, (3, 'KIM'), 6, 'LEW']를 출력합니다.

* x = l.pop(): 인덱스를 생략했으므로 맨 마지막 요소('LEW')를 꺼내 삭제하고 x에 저장합니다. (l = [5, 4, (3, 'KIM'), 6])

* y = l.pop(2): 인덱스 2 요소((3, 'KIM'))를 꺼내 삭제하고 y에 저장합니다. (l = [5, 4, 6])

* print(x, y): LEW (3, 'KIM')을 출력합니다.

* print(l): [5, 4, 6]을 출력합니다.

3. 재할당 및 정렬 (reverse, sort)

* l = [1, 8, 10, 4, 5]: 새 리스트로 l을 덮어씌우고 출력합니다. ([1, 8, 10, 4, 5])

* l.reverse(): 현재 리스트의 순서를 그대로 뒤집습니다 (크기 정렬 아님). ([5, 4, 10, 8, 1])

* l.sort(): 리스트를 오름차순으로 정렬합니다. ([1, 4, 5, 8, 10])

* l.sort(reverse = True): 리스트를 내림차순으로 정렬합니다. ([10, 8, 5, 4, 1])

> 실행 결과
```
[1]
[1, 5, 4, (3, 'KIM'), 6, 'LEW']
[5, 4, (3, 'KIM'), 6, 'LEW']
LEW (3, 'KIM')
[5, 4, 6]
[1, 8, 10, 4, 5]
[5, 4, 10, 8, 1]
[1, 4, 5, 8, 10]
[10, 8, 5, 4, 1]
```

## 2. set 연산자와 Method

<table>
    <thead>
        <tr>
            <th colspan="3">s: set, t: 메서드일 경우는 iterable, 연산자일 경우는 반드시 set</th>
        </tr>
        <tr>
            <th>연산자, 메서드</th>
            <th>기능</th>
            <th>대응 연산자</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>x in s</td>
            <td>s의 item에 x가 있으면 True, 없으면 False</td>
            <td></td>
        </tr>
        <tr>
            <td>x not in s</td>
            <td>s의 item에 x가 없으면 True, 있으면 False</td>
            <td></td>
        </tr>
        <tr>
            <td>s.union(t, ...)</td>
            <td>합집합, 나열된 set의 모든 값</td>
            <td>s|t|...</td>
        </tr>
        <tr>
            <td>s.intersection(t, ...)</td>
            <td>교집합, 나열된 set의 중복 값</td>
            <td>s & t...</td>
        </tr>
        <tr>
            <td>s.differnece(t, ...)</td>
            <td>차집합, s에서 나열된 set에 속한 값을 뺀 값</td>
            <td>s - t...</td>
        </tr>
        <tr>
            <td>s.symmetric_difference(t)</td>
            <td>대칭 차집합, 두 개의 차집합을 합한 값</td>
            <td>s ^ t</td>
        </tr>
        <tr>
            <td>s.isdisjoint(t)</td>
            <td>s와 t의 원소가 완전히 중복 없으면 True 반환</td>
            <td></td>
        </tr>
        <tr>
            <td>s.issubset(t)</td>
            <td>s가 t의 부분 집합이지만 일치하지 않으면 true</td>
            <td>s < t</td>
        </tr>
        <tr>
            <td></td>
            <td>s가 t의 부분 집합이지만 일치하지 않으면 True</td>
            <td>s <= t</td>
        </tr>
        <tr>
            <td>s.issuperset(t)</td>
            <td>t가 s의 부분 집합이면 True 반환</td>
            <td>s >= t</td>
        </tr>
        <tr>
            <td></td>
            <td>t가 s의 부분 집합이지만 일치하지 않으면 True</td>
            <td>s > t</td>
        </tr>
    </tbody>
</table>

## 3. set 연산자 및 메서드 동작 이해

<table>
    <thead>
        <tr>
            <th>메서드</th>
            <th>기능</th>
        <tr>
    </thead>
    <tbody>
        <tr>
            <td>s.add(x)</td>
            <td>item 삽입, 중복 값이면 제외됨, 모든 x는 hashable 이어야 함</td>
        </tr>
        <tr>
            <td>s.remove(x)</td>
            <td>item 삭제, x가 s에 포함되어 있지 않으면 KeyError</td>
        </tr>
        <tr>
            <td>s.discard(x)</td>
            <td>item 삭제, x가 s에 포함되어 있지 않아도 에러가 발생하지 않음</td>
        </tr>
        <tr>
            <td>s.pop()</td>
            <td>집합에서 임의의 item을 제거하고 반환, item이 없으면 KeyError 발생</td>
        </tr>
        <tr>
            <td>s.clear()</td>
            <td>집합의 모든 item 제거</td>
        </tr>
        <tr>
            <td>s.copy()</td>
            <td>얕은 복사본을 반환</td>
        </tr>
    </tbody>
</table>

### 예제 11 : 다음 set의 연산과 메서드의 동작을 분석하라
> Source Code
```py
t = (1, 3, 5, 5, 7, 9)
l = [1, 3, 3, 8]
print(set(t), len(set(t)))
print(set(t) & set(l))
print(set(t) | set(l))
print(set(t) - set(l))
print(set(t) ^ set(l))
s = {1,2}
s.add(-1)
print(s)
```
> 코드 흐름 분석
* t = (1, 3, 5, 5, 7, 9) / l = [1, 3, 3, 8]: 중복된 숫자를 포함한 튜플 t와 리스트 l을 생성합니다.

* print(set(t), len(set(t))):

* set(t): 튜플 t를 집합(set)으로 변환하면서 중복된 5가 제거되어 {1, 3, 5, 7, 9}가 됩니다.

* len(set(t)): 중복 제거 후 남은 원소 개수인 5를 출력합니다.

* 집합 연산 (참고: set(l)은 중복된 3이 제거된 {1, 3, 8}):

* print(set(t) & set(l)) (교집합): 두 집합에 모두 들어 있는 원소만 출력합니다. → {1, 3}

* print(set(t) | set(l)) (합집합): 두 집합의 모든 원소를 중복 없이 합쳐 출력합니다. → {1, 3, 5, 7, 8, 9}

* print(set(t) - set(l)) (차집합): set(t)에는 있지만 set(l)에는 없는 원소만 출력합니다. → {5, 7, 9}

* print(set(t) ^ set(l)) (대칭차집합): 둘 중 한쪽 집합에만 들어 있는 원소(합집합 - 교집합)를 출력합니다. → {5, 7, 8, 9}

* s = {1, 2} → s.add(-1) → print(s):

* 집합 s에 -1을 추가합니다. 집합(set)은 순서가 없는(unordered) 자료형이므로 내부 해시 배치에 따라 {1, 2, -1} 또는 {-1, 1, 2} 등 환경에 맞는 순서로 출력됩니다.

> 실행 결과
```
{1, 3, 5, 7, 9} 5
{1, 3}
{1, 3, 5, 7, 8, 9}
{9, 5, 7}
{5, 7, 8, 9}
{1, 2, -1}
```

---
## 실습 모음

### 실습[EX2] 1. 키 순서대로 자리에 배치한 학급에 전학생이 왔다 자리를 찾아주자
> Template
```py
a = [1,4,7,10]

while True:
    m = int(input())
    # 코드 작성
    print(a)
```

> Source Code
```py
a = [1,4,7,10]

while True:
    m = int(input())
    # 코드 작성
    if m <= 0 : break
    for i in range(len(a)) :
        if a[i] > m : 
            a.insert(i, m)
            break
    else :
        a.append(m)
        
    print(a)
```

> 구현 의도


> 코드 흐름 분석
* a = [1, 4, 7, 10]: 오름차순으로 정렬된 초기 리스트 a를 생성합니다.

* while True:: 종료 조건(m <= 0)을 만날 때까지 계속 입력을 받아 처리하는 무한 루프를 시작합니다.

  * m = int(input()): 한 줄로 입력받은 값을 정수로 변환해 m에 저장합니다.

  * if m <= 0 : break: 입력값 m이 0 이하(음수 또는 0)이면 while문을 즉시 종료합니다.

  * for i in range(len(a)) :: 리스트 a의 인덱스 0부터 끝까지 차례대로 순회하며 m이 들어갈 위치를 찾습니다.

    * if a[i] > m :: 현재 요소 a[i]가 입력값 m보다 처음으로 커지는 위치 i를 발견하면,

    * a.insert(i, m): 그 자리(i)에 m을 삽입해 오름차순을 유지합니다.

    * break: 삽입이 끝났으므로 for문을 즉시 빠져나옵니다. (이때 아래의 else 블록은 실행되지 않습니다.)

  * else : a.append(m): 파이썬의 for ~ else 구문입니다. for문이 break를 만나지 않고 끝까지 돌았다는 뜻은 리스트 a의 모든 원소가 m 이하(즉, m이 가장 크거나 같은 값)라는 의미이므로, 리스트 맨 끝에 a.append(m)으로 추가합니다.

  * print(a): 삽입이 완료된 후의 리스트 a를 출력합니다.
> 실행 결과
```
11
[1, 4, 7, 10, 11]
9
[1, 4, 7, 9, 10, 11]
3
[1, 3, 4, 7, 9, 10, 11]
2
[1, 2, 3, 4, 7, 9, 10, 11]
1
[1, 1, 2, 3, 4, 7, 9, 10, 11]
```

### 실습[EX12] 2. 빵을 두 군데서 받은 학생은 모두 몇 명?
* 다음에 요구하는 코드를 설계하라
  * A학교는 시험 기간 중에 빵을 제공하기로 하고 교실과 경비실에서 나눠주었다.
    * 교실과 경비실에서 각각 빵을 지급받은 학생 명단을 기록하여 두기로 하였는데 양쪽에서 모두 받은 학생들 때문에 빵이 부족한 문제가 발생하였다
    * 각각의 명단은 tuple x, y에 각각 저장되어 있다. 양쪽에 모두 빵을 받은 학생 수를 구하라
    * 단, 학생들은 동명이인이 아무도 없이 다 다른 이름으로 구성되어 있는 것으로 가정하라.

> Template Code
```py

```

> Source Code
```py
x = ('kim', 'lee', 'park', 'song', 'moon', 'lew')
y = ('min', 'park', 'kong', 'mo', 'lew')

# 코드 작성
num = len(set(x) & set(y))

print( num )
```