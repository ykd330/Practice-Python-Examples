# 9과. 제어문, 반복문 - 실습 정리

## 실습 모음

### 실습[EX6] 1. 2, 3, 5 배수면 각각 2, 3, 5를 그 외는 0을 리턴하는 함수를 설계하라

> Template Code
```py
def compare(num):
    #코드 작성

print('3 =>', compare(3))
print('62 =>', compare(62))
print('25 =>', compare(25))
print('157 =>', compare(157))
```

> Source Code
```py
def compare(num):
    if (num % 2) == 0 : return 2
    if (num % 3) == 0 : return 3
    if (num % 5) == 0 : return 5
    return 0

# def compare(num):
#     if not num % 2 : return 2
#     if not num % 3 : return 3
#     if not num % 5 : return 5
#     return 0

print('3 =>', compare(3))
print('62 =>', compare(62))
print('25 =>', compare(25))
print('157 =>', compare(157))
```
> 구현 의도
* 각 if문에 num % n을 넣어 n의 배수일 경우 0이 나오도록 함
  * num % n이 0일 경우만 각 if문이 실행되도록 함
  * 각 if문에 return을 사용하여 즉시 함수를 종료하도록 함 - 프로세스 최적화

> 코드 흐름 분석
* def compare(num):: 전달받은 정수 num을 위에서부터 순서대로 2, 3, 5로 나누어떨어지는지 검사하는 함수를 정의합니다. 조건이 하나라도 참이면 해당 숫자를 즉시 반환(return)하고 함수를 종료합니다(모두 해당 없으면 0 반환).

* 주석 처리된 버전의 if not num % 2는 나머지(num % 2)가 0(거짓)일 때 not으로 인해 참(True)이 되므로, (num % 2) == 0과 완전히 동일한 동작을 합니다.

* print('3 =>', compare(3)): 3 % 2 == 1(거짓) → 3 % 3 == 0(참)이므로 3을 반환해 3 => 3을 출력합니다.

* print('62 =>', compare(62)): 62 % 2 == 0(참)이므로 바로 2를 반환해 62 => 2를 출력합니다.

* print('25 =>', compare(25)): 25 % 2 == 1(거짓) → 25 % 3 == 1(거짓) → 25 % 5 == 0(참)이므로 5를 반환해 25 => 5를 출력합니다.

* print('157 =>', compare(157)): 2, 3, 5로 모두 나누어떨어지지 않으므로 마지막 return 0이 실행되어 157 => 0을 출력합니다.

> 실행 결과
```
3 => 3
62 => 2
25 => 5
157 => 0
PS C:\Users\
```

### 실습[EX7] 2. 성적 기준에 따라 점수를 넣으면 학점을 리턴하는 함수를 설계하라
* 조건 : { 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D', 60미만 : F}
* 100 초과 또는 0 미만일 경우 "ERROR" 반환
> Template Code
```py
def func(n) :
    

print(func(int(input())))
```
> Source Code
```py
def func(n) :
    d = {  100 : 'A', 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D' }
    if (n > 100) or (n < 0) : return "ERROR"
    if (n < 60) : return 'F'
    n = (n // 10) * 10
    return d[n]

print(func(int(input())))
```

> 구현 의도
* 먼저 조건에 맞게 dictionary를 생성한다 ( d = {...} )
* n이 100이 넘거나 0보다 작을 경우를 검사한다 (if (n > 100) or (n < 0>))
* n이 60보다 작다면 'F'를 return한다 (if (n < 60))
* n의 10의 자리를 추출한다 n = (n // 10) * 10
* d[n]에서 알맞는 학점이 추출된다

> 코드 흐름 분석
* def func(n) :: 정수 점수 n을 받아 학점 문자열(또는 "ERROR")을 반환하는 함수를 정의합니다.

* d = { 100 : 'A', 90 : 'A', 80 : 'B', 70 : 'C', 60 : 'D' }: 십의 자리 기준 점수대를 키로, 해당 학점을 값으로 가지는 딕셔너리 d를 생성합니다.

* if (n > 100) or (n < 0) : return "ERROR": 입력값이 유효 범위(0 ~ 100)를 벗어나면 "ERROR"를 즉시 반환하고 함수를 종료합니다.

* if (n < 60) : return 'F': 0 이상 60 미만인 점수는 딕셔너리에 키가 없으므로 'F'를 바로 반환하고 종료합니다.

* n = (n // 10) * 10: 정수 나눗셈(//)으로 일의 자리를 버린 뒤 다시 10을 곱해 60, 70, 80, 90, 100 중 하나의 값으로 내림 변환합니다. (예: 87 → 8 * 10 → 80)

* return d[n]: 변환된 키로 딕셔너리 d에서 대응하는 학점을 찾아 반환합니다.

* print(func(int(input()))): 표준 입력으로 받은 문자열을 정수로 변환해 func()에 넘기고, 반환된 결과를 출력합니다.

> 실행 결과
```
90
A
```

### 실습[EX8] 3. 다음 조건에 맞는 주차장 요금 계산하는 코드를 설계하라
> Template Cide
```py
time = int(input())

print(fee)
```

> Source Code
```py
time = int(input())
def fee(time) : 
    f = 0
    if time < 10 : return 0
    elif time <= 30 : return 500
    elif 30 < time : 
        f = (((time - 1) // 10 )) - 2
        f = 500 + (300 * f)
        if f > 50000 : return 50000
        else : return f 

    
print(fee(time))
# solution Code
# time = int(input())

# if time < 10 :
#     fee = 0
# elif time <= 30 :
#     fee = 500
# else :
#     time -= 30
#     fee = 500 + (time // 10) * 300
    
#     if time % 10 > 0 :
#         fee += 300
#     if fee > 50000 :
#         fee = 50000

# print(fee)
```
> 구현 의도
* fee라는 함수를 설계
  * time이라는 변수를 함수 fee로 전달
  * 10분 미만 조건 검사
  * 10 ~ 30분 사이 조건 검사
  * 30분 이상일 경우 500 + $a$
  * $a$는 1분 이상 지났을 경우 300원을 추가, 각 분의 1 ~ 10 범위는 동일한 가격이므로 time에 - 1
  * 10으로 나눈 값에 - 2를 하여 기본적으로 10분이 추가된 채 계산
* 함수 fee의 리턴 값을 출력 

> 코드 흐름 분석
* time = int(input()): 표준 입력으로 받은 이용 시간(분)을 정수로 변환해 전역 변수 time에 저장합니다.

* def fee(time) :: 이용 시간 time을 받아 주차 요금(또는 이용 요금)을 계산해 반환하는 함수를 정의합니다.

* f = 0: 요금 계산에 사용할 지역 변수 f를 초기화합니다.

* if time < 10 : return 0: 10분 미만이면 무료(0)를 즉시 반환하고 함수를 종료합니다.

* elif time <= 30 : return 500: 10분 이상 30분 이하이면 기본요금 500을 반환합니다.

* elif 30 < time :: 30분을 초과한 경우 추가 요금을 계산합니다.

* f = (((time - 1) // 10 )) - 2: 30분 초과 시 10분 단위로 올림하기 위해 (time - 1) // 10을 계산한 뒤, 기본 30분 구간에 해당하는 2를 빼서 추가 10분 구간 개수를 구합니다.

* 예: 31분 → (30 // 10) - 2 = 3 - 2 = 1 (추가 1구간)

* 예: 40분 → (39 // 10) - 2 = 3 - 2 = 1 (추가 1구간)

* 예: 41분 → (40 // 10) - 2 = 4 - 2 = 2 (추가 2구간)

* f = 500 + (300 * f): 기본요금 500원에 추가 구간당 300원을 곱해 더합니다.

* if f > 50000 : return 50000 / else : return f: 계산된 요금이 최대 한도 50000원을 초과하면 50000을 반환하고, 이하이면 계산된 f를 그대로 반환합니다.

* print(fee(time)): 입력받은 time으로 fee() 함수를 호출해 반환된 요금을 출력합니다.

> 실행 결과
```
601
17900
```

### 실습[EX11] 4. 전달 받은 iterable의 item들의 합계를 return하는 함수를 설계하라
* for loop로 합계를 구해야 하며 Built-in함수인 sum, len을 사용하면 안됨
> Template Code
```py
def my_sum(y) :
 

x = map(int, input().split())
print(my_sum(x))
```

> Source Code
```py
def my_sum(y) :
    s = 0 
    for i in y :
        s += i
    return s

x = map(int, input().split())
print(my_sum(x))
```

> 구현 의도
* x에 정수를 입력 받음 - input으로 받은 숫자형 문자열을 정수형으로 변환 ( map(...) )
* my_sum함수 정의 : parameter는 y
  * 합을 저장할 s 선언 ( s = 0 )
  * y에 저장된 값을 하나씩 i로 꺼내 s에 더함( for i in y : ...)
  * s를 return함
* my_sum함수의 return 값을 출력

> 코드 흐름 분석
* def my_sum(y) :: 이터러블 객체 y를 매개변수로 받아 내부 원소들의 합을 계산해 반환하는 함수를 정의합니다.

  * s = 0: 누적 합을 저장할 지역 변수 s를 0으로 초기화합니다.

  * for i in y : s += i: y에서 원소를 하나씩 꺼내 s에 차례대로 더합니다.

  * return s: 반복문이 끝나면 최종 누적 합 s를 호출 측으로 반환하고 함수를 종료합니다.

* x = map(int, input().split()): 한 줄 입력을 공백 기준으로 나눈 뒤, 각 문자열을 int로 변환하는 규칙을 가진 map 이터레이터 객체를 생성해 x에 바인딩합니다. (이 시점에는 아직 int() 변환이 실행되지 않습니다.)

* print(my_sum(x)):

  * my_sum(x)가 호출되면 for i in y가 실행되는 동안 이터레이터 x에서 정수가 하나씩 지연 평가(lazy evaluation)되어 꺼내지고 s에 더해집니다.

  * 반환된 총합을 print()로 출력합니다. (참고: x는 이터레이터이므로 이 과정에서 모두 소모되어, 이후 x를 다시 순회하면 값이 남아 있지 않습니다.)

> 실행 결과
```
8 10 25 4 30 -7
70
```

### 실습[EX12] 5. 입력 받은 이름이 있는 위치를 모두 인쇄하는 코드를 설계하라
* 튜플 t에 여러 개의 문자열들이 저장되어 있고 찾을 문자열 's'를 입력 받는다
* t에서 문자열 s가 들어있는 인덱스 번호를 모두 인쇄하라
  * 찾고자 하는 문자열 s는 없을 수도 있고, 여러 개일 수도 있으며 모두 찾아야 한다
> Template Code
```py
t = ('kim','lee','park','kim','song','lee')

# 코드 작성
```

> Source Code
```py
t = ('kim','lee','park','kim','song','lee')

# 코드 작성
n = input()
for i, name in enumerate(t) :
    if(name == n) : print(i)

# print(*[i for i, x in enumerate(t) if x == n], sep="\n") <- Generator와 filter를 이용한 식

# p = 0
# for i in range(0, t.count(n)) :
#     f = t.index(s, p)
#     print(f)
#     p = f + 1
```
> 구현의도
* n으로 찾을 이름을 입력받음 ( n = input() )
* enumerate 함수로 list 't'의 각 item에 index를 입력 ( for i, name in  enumerate(t) )
* i, name으로 각각 unpack하여 name == n인 조건을 검사( if(name == n) )
* if문 만족 시 i를 print ( : print(i) )


> 코드 흐름 분석
* t = ('kim','lee','park','kim','song','lee'): 문자열 6개(일부 중복 포함)를 담은 튜플 t를 생성합니다.

* n = input(): 표준 입력으로 찾을 이름 문자열을 한 줄 받아 n에 저장합니다.

* for i, name in enumerate(t) :: enumerate(t)가 (0, 'kim'), (1, 'lee'), (2, 'park'), (3, 'kim'), (4, 'song'), (5, 'lee') 형태의 (인덱스, 이름) 튜플을 순차 생성하며, 이를 i와 name으로 언패킹해 반복합니다.

* if(name == n) : print(i): 현재 순회 중인 name이 입력받은 n과 같으면 해당 인덱스 i를 출력합니다. t.index(n)과 달리 끝까지 순회하므로 중복된 이름이 모두 몇 번 인덱스에 있는지 전부 출력됩니다.


> 실행 결과
```
kim
0
3
```
### 실습 [EX13] 6. 다음 코드의 동작을 분석하고 순수한 for loop로 재설계하라
* 입력 n을 받고 다음 줄에 공백으로 분리된 n개의 정수를 받는다
* 정수 중에서 값이 10 이상인 것을 선별하여 list로 저장한 후 개수와 값들을 인쇄한다
> List comprehension - 기존 코드
```py
l = [x for x in map(int, input().split()) if x >= 10]
```

> Template Code
```py
n = int(input())
x = map(int, input().split())
box = []

# 코드 작성

print(len(box))
print(*box) 
```

> Source Code
```py
n = int(input())
x = map(int, input().split())
box = []

# 코드 작성
for i in x :
    if ( i >= 10) : 
        box.append(i)

print(len(box))
print(*box) 
```

> 구현 의도
* x에 입력된 item들을 하나씩 꺼냄(for i in x)
  * if문으로 i 가 10 이상인 값들을 찾음 ( if( i >= 10) )
    * 10 이상인 i값을 list 'box'에 추가 (box.append(i))

> 코드 흐름 분석
* n = int(input()): 첫 번째 줄에서 입력받을 정수의 개수를 정수로 변환해 n에 저장합니다(이후 코드에서는 사용되지 않고 첫 줄 입력을 소비하는 역할만 합니다).

* x = map(int, input().split()): 두 번째 줄 입력을 공백 기준으로 나눈 뒤, 각 문자열을 int로 변환하는 규칙을 가진 map 이터레이터 객체를 생성해 x에 바인딩합니다.

* box = []: 조건을 만족하는 값들을 모아둘 빈 리스트 box를 생성합니다.

* for i in x :: 이터레이터 x에서 정수를 하나씩 지연 평가(lazy evaluation)로 꺼내 i에 대입하며 반복합니다.

  * if ( i >= 10) :: 현재 값 i가 10 이상인지 검사합니다.

  * box.append(i): 조건이 참이면 box 리스트의 끝에 i를 추가합니다.

* print(len(box)): box에 저장된(10 이상인) 원소의 개수를 출력합니다.

* print(*box): box 리스트를 언패킹(*)하여 저장된 값들을 공백으로 구분해 한 줄로 출력합니다(만족하는 값이 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
5
8 10 25 4 30
3
10 25 30
```

### 실습[EX15] 7. print 한번에 *은 하나만 인쇄하여 다음과 같이 인쇄하도록 하라

<table>
  <thead>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
  </thead>
  <tbody>
    <td><pre><code>
*
**
***
****
*****
    <code></pre></td>
    <td><pre><code>
*****
****
***
**
*
    <code></pre></td>
    <td><pre><code>
    *
   **
  ***
 ****
*****
    <code></pre></td>
    <td><pre><code>
*****
 ****
  ***
   **
    *
    <code></pre></td>
    <td><pre><code>
    *
   ***
  *****
 *******
*********
    <code></pre></td>
  </tbody>
</table>

> 1번 Source Code
```py
for i in range(5) :
    for j in range(i + 1) :
        print('*', end = '')
    print()
```

> 2번 Source Code
```py
for i in range(5) :
    for j in range(5 - i) :
        print('*', end = '')
    print()
```

> 3번 Source Code
```py
for i in range(5) :
    for j in range(5 - (i + 1)) :
        print(' ', end = '')
    for j in range(i + 1) :
        print('*', end = '')
    print()
```

> 4번 Source Code
```py
for i in range(5) :
    for j in range(i) :
        print(' ', end = '')
    for j in range(5 - i) :
        print('*', end = '')
    print()
```

> 5번 Source Code
```py
for i in range(5) :
    for j in range(5 - (i + 1)) :
        print(' ', end = '')
    for j in range(1 + (2 * i)) :
        print('*', end = '')
    print()
```

> 각 코드 흐름도


### 실습[EX17] 8. 행과 열을 바꿔 다음과 같이 인쇄되도록 이중 for loop로 구현하라
> Template Code
```py
t = ((1,2,3,4),(5,6,7,8),(9,10,11,12))

# 코드 작성
```

> Source Code
```py
num = [ len(x) for x in t ]
for k in range(len(num)) :
    for i in range(num[k]) :
        for j in range(len(t)) :
            print(t[j][i], end=" ")
    break
```

### 실습[EX19] 9. 최대 10개를 담을 수 있는 알밤 바구니에 알밤들을 담으려 한다
* 공백으로 분리된 정수 m, n을 입력 받는다
  * m이 n보다 크거나 m이 음수거나 n이 음수일 경우는 "Error"를 출력하고 종료한다
* m ~ n범위의 수 중에서 다음 조건의 알밤을 저장 한다. n도 포함된다
  * 알밤은 3과 5의 공통 배수이고 그 외는 다 쭉정이로 판단한다
  * 바구니는 빈 list로 설계하고 알밤을 발견할 떄마다 추가한다
  * 단, 알밤은 최대 10개 까지만 담을 수 있으며 10개를 담으면 바구니에 저장을 종료해야 한다
* 바구니에 담긴 알밤 수를 인쇄하고 다음 줄에 공백으로 분리하여 값들을 인쇄한다.

> Template Code
```py
m, n = map(int, input().split())
l = []

# 코드 작성
```

> Source Code
```py
m, n = map(int, input().split())
l = []

# 코드 작성
if not m > 0 or not n > 0  or not m < n : # == if m < 0 or n < 0 or m > n
    print("Error")
else :
    for i in range(m, n + 1) :
        if not (i % 3 or i % 5) :
            l.append(i) 
        if len(l) >= 10 :
            break
    print(len(l))
    print(*l)
```

> 구현 의도
* 

> 코드 흐름 분석
* m, n = map(int, input().split()): 한 줄로 입력받은 두 값을 공백 기준으로 나눈 뒤 int로 변환해 각각 m과 n에 저장합니다.

* l = []: 조건을 만족하는 수(15의 배수)를 담을 빈 리스트 l을 생성합니다.

* if not m > 0 or not n > 0 or not m < n ::

* m이 양수가 아니거나(m <= 0), n이 양수가 아니거나(n <= 0), m이 n보다 작지 않으면(m >= n) "Error"를 출력하고 종료합니다.

* else :: 유효한 범위(0 < m < n)일 때 실행됩니다.

* for i in range(m, n + 1) :: m부터 n까지(양 끝 포함) 1씩 증가하며 순회합니다.

* if not (i % 3 or i % 5) ::

  * i % 3 or i % 5는 둘 중 하나라도 나머지가 있으면(0이 아니면) 참(Truthy)이 됩니다.

  * 따라서 앞에 not을 붙이면 i % 3 == 0이고 동시에 i % 5 == 0인 경우(즉, 15의 배수)에만 True가 됩니다.

  * 조건을 만족하면 l.append(i)로 리스트 l에 추가합니다.

  * if len(l) >= 10 : break: 리스트에 모인 15의 배수가 10개에 도달하면 나머지 구간은 더 이상 확인하지 않고 반복문을 즉시 종료합니다.

* print(len(l)): 찾아낸 15의 배수의 개수(최대 10)를 출력합니다.

* print(*l): 리스트 l을 언패킹(*)해 각 값을 공백으로 구분하여 한 줄로 출력합니다(해당하는 수가 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
1 50
3
15 30 45
```

### 실습[EX20] 10. 알밤을 종류별로 구분하여 각각의 바구니에 담고자 한다
* 공백으로 분리된 정수 m, n을 입력 받는다
  * m이 n보다 크거나 m이 음수거나 n이 음수일 경우는 "Error"를 출력하고 종료한다
* m ~ n범위의 수 중에서 다음 조건의 알밤을 저장 한다. n도 포함된다
  * 공주 알밤 : 3의 배수, 수원 알밤 : 5의 배수, 그 이외엔 쭉정이로 취급한다
  * 3과 5의 공통 배수일 경우엔 공주 알밤으로 취급한다
  * 바구니는 빈 list로 설계하고 알밤을 발견할 떄마다 추가한다
* 바구니에 담긴 알밤 수를 인쇄하고 다음 줄에 공백으로 분리하여 값들을 인쇄한다.

> Source Code
```py 
gongju_albam = []
suwon = []

m, n = map(int, input().split())

# 코드 작성
if not m > 0 or not n > 0  or not m < n :
    print("Error")
else :
    for i in range(m, n + 1) :
        if not i % 3:
            gongju_albam.append(i)
            continue 
        if not i % 5:
            suwon.append(i)
            continue 
    print(len(gongju_albam))
    print(*gongju_albam)
    print(len(suwon))
    print(*suwon)
```

> 코드 흐름 분석
* gongju_albam = [] / suwon = []: 3의 배수를 담을 리스트 gongju_albam과 5의 배수(단, 3의 배수 제외)를 담을 리스트 suwon을 각각 빈 리스트로 초기화합니다.

* m, n = map(int, input().split()): 한 줄로 입력받은 두 값을 공백 기준으로 나눈 뒤 int로 변환해 각각 m과 n에 저장합니다.

* if not m > 0 or not n > 0 or not m < n : print("Error"):

* m <= 0이거나 n <= 0이거나 m >= n이면 "Error"를 출력하고 종료합니다.

* else :: 유효한 범위(0 < m < n)일 때 실행됩니다.

* for i in range(m, n + 1) :: m부터 n까지(양 끝 포함) 1씩 증가하며 순회합니다.

* if not i % 3:: i가 3의 배수(i % 3 == 0)이면 gongju_albam.append(i)로 추가한 뒤 continue를 실행합니다.

* continue 때문에 아래의 if not i % 5: 검사는 건너뛰고 다음 반복으로 이동합니다.

* 따라서 15, 30 같은 공배수(15의 배수)는 gongju_albam에만 들어가고 suwon에는 들어가지 않습니다.

* if not i % 5:: 앞선 조건(3의 배수)에 걸리지 않은 수 중에서 5의 배수(i % 5 == 0)이면 suwon.append(i)로 추가한 뒤 continue를 실행합니다.

* print(len(gongju_albam)) / print(*gongju_albam): gongju_albam에 저장된 개수와 원소들을 공백으로 구분해 출력합니다.

* print(len(suwon)) / print(*suwon): suwon에 저장된 개수와 원소들을 공백으로 구분해 출력합니다.

> 실행 결과
```
1 20
6
3 6 9 12 15 18
3
5 10 20
```

### 실습[EX25] 11. 조건에 맞는 입력이 들어올 때 까지 입력 받기
* 글자를 입력 받아서 대문자 "x"가 들어오면 while을 탈출한 후 "EXIT"을 인쇄하라
  * while 문에서도 break, continue, else 문의 사용이 가능하다
* 단, 다른 글자가 입력되면 "ERROR"를 인쇄하고 다시 입력을 받아야 한다.
> Template Code X

> Source Code
```py
while(input() != 'X') :
  print("ERROR")
else :
  print("EXIT")
```

> 코드 흐름 분석
* while(input() != X) :: 매 반복 회차마다 input()으로 문자열을 한 줄 입력받아 변수 X의 값과 다른지(!=) 비교합니다.

* (참고: 현재 코드 그대로 실행하면 X가 따옴표 없는 변수로 취급되므로, 사전에 X = 'exit'처럼 정의되어 있지 않으면 NameError가 발생합니다. 문자 'X' 자체와 비교하려면 'X'로 감싸야 합니다.)

* 조건이 참(True)일 때 (입력값 ≠ X): 들여쓰기 블록의 print("ERROR")를 실행한 뒤, 다시 while 조건식으로 돌아가 다음 입력을 받습니다.

* 조건이 거짓(False)일 때 (입력값 == X): 반복문을 정상적으로 빠져나갑니다.

* else : print("EXIT"): 파이썬의 while ~ else 구문입니다. while문이 중간에 break를 만나지 않고 조건식이 False가 되어 정상 종료되었을 때 실행되며, "EXIT"을 출력합니다.

> 실행 결과
```
a
ERROR
x
ERROR
X
EXIT
```
