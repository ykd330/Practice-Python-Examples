# 8과. Comprehensions - 실습 정리

## 실습 모음

### 실습[EX2] 1. 입력 받은 수가 3 또는 7의 배수인지 판별하는 코드를 설계하라
> Template Code X

> Source Code
```py
a = int(input())

print( 'True' if (((a % 3) == 0) or ((a % 7) == 0)) else 'False' )
# print(((a % 3) == 0) or ((a % 7) == 0))
```
> 코드 흐름 분석
* 입력 문자열을 정수로 변환해 `a`에 저장합니다.
* `a % 3 == 0` 또는 `a % 7 == 0`이 참이면 문자열 `'True'`, 아니면 `'False'`를 조건식으로 선택해 출력합니다(주석 처리된 형태는 불리언 값 자체를 출력).

> 실행 결과
```
6
True
```

### 실습[EX7] 2. tuple에 저장된 각 item을 제곱하여 리스트로 저장하는 코드 설계
* 다음 2가지 방법을 이용하여 각각 코드를 구현하라, 결과는 반드시 list여야 한다.


$\text{Lambda와 map 이용}$
> Template Code
```
t = (1, 3, 7, 2, 6, 8)

l = # 코드 작성

print(l)
```
> Source Code
```py
t = (1, 3, 7, 2, 6, 8)
l = list(map(lambda x: x ** 2, t))
print(l)
```
> 코드 흐름 분석
* `map`에 `lambda x: x ** 2`와 튜플 `t`를 전달해 각 원소의 제곱을 계산하는 이터레이터를 만듭니다.
* `list()`로 리스트 변환해 `l`에 담고 출력합니다.

> 실행 결과
```
[1, 9, 49, 4, 36, 64]
```

$\text{Generator expression 이용}$
> Template Code
```py
t = (1, 3, 7, 2, 6, 8)

l = # 코드 작성

print(l)
```
> Source Code
```py
t = (1, 3, 7, 2, 6, 8)

l = list(x ** 2 for x in t) 

print(l)
```
> 코드 흐름 분석
* 제너레이터 표현식 `x ** 2 for x in t`로 `t`의 각 원소를 제곱한 값들을 순차 생성합니다.
* `list()`로 감싸 리스트 `l`로 변환한 뒤 출력합니다.

> 실행 결과
```
[1, 9, 49, 4, 36, 64]
```

### 실습[EX8] 3. 'a'로 시작하는 단어의 앞 글자 'a'를 '*'로 변환하는 코드를 설계하라
> Template Code
```py
print(*y)
```

> Source Code
```py
v = input().split()
y = (('*' + x[1:]) for x in v if x[0] == 'a')
print(*y)
```
> 구현 의도

* Generator의 표현식에선 연산의 결과물이 나와야하므로 return되는 값 자체를 만들어주면 된다( 연산의 결과물 : '*' + $a$ )
* v는 **str들을 담고 있는 list**이므로 list의 item 하나를 꺼내면 입력한 단어가 하나 나오므로 이 단어의 첫번째 요소( == x[0] )가 'a'인지 검사해주면 된다( if x[0] == 'a' )
* 'a'로 시작하는 단어의 첫번째요소인 a를 제거하기 위해 slicing을 사용한다( x[1:] )
* 표현식의 $a$에 x[1:]를 대입하면 표현식 `'*' + x[1:]`이 완성된다.

> 코드 흐름 분석
* `input().split()`으로 입력 문장을 공백 기준 단어 리스트 `v`로 분리합니다.
* `v`에서 첫 글자가 `'a'`인 단어만 필터링하고, `'*' + x[1:]`로 앞글자를 치환하는 제너레이터 `y`를 구성합니다(단, 빈 문자열이 포함될 경우 `x[0]`에서 `IndexError`가 날 수 있음).
* `print(*y)`로 변환된 결과들을 공백으로 구분해 출력합니다.

> 실행 결과
```
apple  and love a will aaa a! xxx
*pple *nd * *aa *!
```

### 실습[EX12] 4. 최대 10개의 귤 중에서 크기가 큰 귤만 판매하고자 한다.
* 입력 n을 받고 다음 줄에 공백으로 분리된 n개의 정수를 받는다
  * n은 반드시 양수이며 $1 <= n <= 10$

> Template Code
```py
n = int(input())

# 여기서 n은 이후 사용되지 않음
# 두 번째줄의 값 들만 입력 받아서 사용하면 됨

# 코드 작성
```

> Source Code
```py
n = int(input())

l = [x for x in map(int, input().split()) if x >= 10]
# l = [x for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```
> 구현 의도

* list인 'l'에 List Generator를 이용하여 규칙을 생성한다
* 입력은 input().split()으로 받고 이를 map 함수를 이용해 모두 정수화 한다
* `map(int, input().split())`을 list라고 생각하고(실제 : map type) x에 item을 하나씩 대입한다(x in map)
* 10 이상의 값만을 l에 저장하기 위해 if로 저장할 조건을 설정한다. (if >= 10)
* print로 l의 슬롯 개수를 출력한다 (print(len( l )) -> 3 출력)
* print( \*l )로 ' l '이 가진 각 아이템을 따로 출력한다(print( \*l ) -> 10 25 30 출력)

> 코드 흐름 분석
* n = int(input()): 첫 번째 줄에서 입력받을 정수의 개수를 정수로 변환해 n에 저장합니다(실제 이후 코드에서 n은 사용되지 않고 입력 소비 용도로만 쓰입니다).

* l = [x for x in map(int, input().split()) if x >= 10]: 두 번째 줄 입력을 공백 기준으로 나눈 뒤 map(int, ...)로 각 토큰을 **정수로 변환**합니다. 이어서 `List comprehension`으로 10 이상(x >= 10)인 값만 필터링해 리스트 l에 저장합니다.

* print(len(l)): 조건을 만족해 l에 저장된 원소의 개수를 출력합니다.

* print(*l): 리스트 l을 언패킹(*)하여 10 이상인 값들을 공백으로 구분해 한 줄로 출력합니다(만족하는 값이 없으면 빈 줄이 출력됩니다).

> 실행 결과
```
5
8 10 25 4 30
3
10 25 30
```

### 실습[EX13] 5. 위 예제[EX12]에서 선별된 귤의 값을 모두 2배로 하는 코드를 설계하라
> EX12 Code
```py
n = int(input())

l = [x for x in map(int, input().split()) if x >= 10]
# l = [x for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```

> Source Code
```py
n = int(input())

l = [x * 2 for x in map(int, input().split()) if x >= 10]
# l = [x * 2 for x in input().split() if int(x) >= 10] <- map함수 사용 x 예시
print(len(l))
print(*l)
```
