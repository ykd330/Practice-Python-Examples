# 5과. 주요 Built-in 함수 - 실습 정리

## 실습 모음

### 실습[EX6] 1. 과일 이름을 입력하면 가격을 알려주는 코드를 구현하라
* 과일은 5종류(apple, banana, mango, pineapple, orange)만 취급한다
* 과일 종류는 tuple f에 저장되어 있고 가격은 tuple p에 저장 되어있다
* 키보드로 과일 이름을 입력 받되 위 5개의 종류 이외 입력은 들어 오지 않는 것으로 한다.
> Template Code
```py
f = ('apple', 'banana', 'mango', 'pineapple', 'orange')
p = (1000, 800, 2000, 5200, 400)

# 코드 작성
```

> Source Code
```py
f = ('apple', 'banana', 'mango', 'pineapple', 'orange')
p = (1000, 800, 2000, 5200, 400)

print(p[f.index(input())])
```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `p`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
apple
1000
```

### 실습[EX7] 2. dict를 이용한 과일 가격을 알려주세요
> Template Code
```py
d = {'apple':1000, 'banana':800, 'mango':2000, 'pineapple':5200, 'orange':400}

# 코드 작성
```

> Source Code
```py
d = {'apple':1000, 'banana':800, 'mango':2000, 'pineapple':5200, 'orange':400}

print(d[input()])
```

> 코드 흐름 해설
* `d`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 실행 결과
```
apple
1000
```

### 실습[EX9] 3. 전달 인자가 2개인 함수를 map을 이용하여 일괄 실행하기
* pow 함수를 이용하여 두 튜플의 값들을 이용하여 ab 값들을구하여 인쇄하라

> Template Code
```py
v = (10, 4, 2, -10)
e = (2,  3, 4,  2)

```

> Source Code
```py
v = (10, 4, 2, -10)
e = (2,  3, 4,  2)

print(*map(pow, v, e))
```

> 코드 흐름 해설
* `v`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `e`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.

> 출력 결과
```
100 64 16 100
```

### 실습[EX10] 4. 이미지의 색상별 데이터를 묶어서 24bpp RGB 이미지 만들기
* red, green, blue 픽셀 값이 각각의 튜플 r, g, b에 저장되어 있다
* 이 세 개의 튜플에서 같은 인덱스의 값들을 모아 튜플로 (r[0], g[0], b[0])로 구성한다
* 최종적으로 모아진 결과는 zip 타입이 아니라 list 타입으로 만들어져야 한다

> Template Code
```py
r = (52, 255, 39, 132)
g = (19, 63, 227, 197)
b = (0, 68, 255, 187)


print(img)
```

> Source Code
```py
r = (52, 255, 39, 132)
g = (19, 63, 227, 197)
b = (0, 68, 255, 187)

# 코드 작성
z = zip(r, g, b)
img = list(z)

print(img)
```

> 코드 흐름 해설
* `r`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `g`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
[(52, 19, 0), (255, 63, 68), (39, 227, 255), (132, 197, 187)]
```

### 실습[EX11] 5. 과일명, 가격을 묶어서 dict로 생성하고 과일 가격 알려주기
* 중복되지 않는 과일 이름이 튜플 f에 저장되어있고 가격은 튜플 p에 저장되어 있다.
* 과일 이름을 key, 가격을 value로 하는 dict 타입의 tag를 생성
* tag 인쇄
* 과일 이름을 입력 받아 가격을 인쇄
> Template Code
```py
f = ('apple', 'orange', 'banana', 'mango')
p = (100, 80, 120, 90)

# 코드 작성

print(tag)
print(price)
```

> Source Code
```py
f = ('apple', 'orange', 'banana', 'mango')
p = (100, 80, 120, 90)

# 코드 작성
tag = dict(zip(f, p))
print(tag)
price = tag[input()]
print(price)

```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `p`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
{'apple': 100, 'orange': 80, 'banana': 120, 'mango': 90}
apple
100
```

### 실습[EX13] 6. 과일 품목별 일련번호 부여하기 dict로 생성하기
* 튜플 f에 있는 과일들을 value로 하고 1번부터 key를 부여하는 dict를 설계하라

> Template Cote
```py 
f = ('apple', 'orange', 'banana', 'mango')

print(tag)
```

> Source Code
```py
f = ('apple', 'orange', 'banana', 'mango')

tag = dict(enumerate(f, 1)) # 방법 1
tag = dict(zip(range(1, len(f) + 1), f)) # 방법 2

print(tag)
```

> 코드 흐름 해설
* `f`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `enumerate`로 요소와 순서 번호를 쌍으로 생성합니다.
* `zip`으로 여러 시퀀스의 동일 위치 요소를 튜플로 묶습니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```py
{1: 'apple', 2: 'orange', 3: 'banana', 4: 'mango'}
```

### 실습 [EX17] 7. 입력된 정수 중 최대 값의 값과 위치 번호를 인쇄하라
* n개의 값 중 최대 값을 찾고 그 값이 몇 번째 수이닞 구하여 출력하라
  * (예) 3, 29, 38, 12, 57, 74, 40, 8,5, 61
  * (주의) container의 인덱스는 0부터 시작하고 인쇄할 위치 번호는 몇 번째인지를 의미한다
  * 첫째 줄에 최대 값을 출력하고, 둘째 줄에 최대 값이 몇 번째 수인지를 출력

> Template Code
```py 
x = map(int, input().split())

# 코드 작성

print(max_val)
print(max_pos)
```
> Source Code
```py
x = map(int, input().split())

# 코드 작성
l = list(x) # <- iterator map 타입인 x를 list함수로 꺼내어 l에 저장 - container list이므로 max, index등 함수 사용 가능
max_val = max(l)
max_pos = l.index(max_val) + 1
print(max_val)
print(max_pos)
```

> 코드 흐름 해설
* 코드를 순차적으로 실행하고 결과를 계산합니다.

> 실행 결과
```
1 0 3 82 13 4 2 5 1 # input data
82 # max
4 # index + 1
```

### 실습[EX18] 8. 공백으로 분리된 n개의 정수를 리스트에 저장 후 최대 값을 구하라
* (hint) list 요소 중 최대 값을 max()로 찾고 그 값을 list에 추가(append Method)

> Template 없음

> Source Code
```py
x = list(map(int, input().split()))
print(max(x))
x.append(max(x))
print(x)
```

> 코드 흐름 해설
* 표준 입력을 공백/구분자 기준으로 나누어 분리합니다.
* `print`로 결과를 출력합니다.
* 가변 컨테이너에 요소를 추가하거나 확장합니다.

> 실행 결과
```
1 0 3 82 13 4 2 5 1
82
[1, 0, 3, 82, 13, 4, 2, 5, 1, 82]
```

### 실습[EX19] 9. N명 이름을 입력받아 중복을 제거하고 인원 수를 인쇄하라
* 어떤 container를 사용하든지 상관없으나 중복된 이름은 제거 되어야 한다.
  * 입력되는 이름의 개수는 정해지지 않으며 공백으로 분리되어 입력된다.
  * input().split()의 결과는 그 자체가 문자열을 저장한 list 타입이다.

> Source Code
```py
print(len(set(input().split())))
```
* input().split()으로 데이터를 입력 받은 후 공백을 기준으로 나눈 문자열을 저장한 list 생성 
* list를 set으로 변환 -> set의 특징으로 인해 **중복 데이터가 제거**된다.
* len으로 set의 slot 수를 구한다
* print로 이 수를 출력한다. (len함수는 개수를 출력하므로 index와 다르게 +1 할 필요 없다)

```
kang kang lee kim song lee
4
```
