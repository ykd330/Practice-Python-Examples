# 7과. Lambda Expression - 실습 정리

## 실습 모음

### 실습[EX1] 1. f1 ~ f4 함수와 동일한 동작이 되도록 l1 ~ l4를 lambda로 설계하라

> Source Code

f1 ~ f4
```py
a = 10

def f1() : print(1)
def f2() : print(a + 1)
def f3(x, y) : print(max(x, y))
def f4(x, y) : return x + y

f1()
f2()
f3(5, 10)
print(f4(5, 10))
```

l1 ~ l4
```py
a = 10
l1 = lambda : print(1)
l2 = lambda : print(a + 1)
l3 = lambda x, y : print(max(x, y))
l4 = lambda x, y : (x + y)

l1()
l2()
l3(5, 10)
print(l4(5, 10))
```
> 코드 흐름 분석
* 전역 변수 `a = 10`을 두고, 인자 없음/외부 변수 참조/두 인자 최댓값 출력/두 인자 합 반환 기능을 각각 일반 함수(`f1`~`f4`)와 람다(`l1`~`l4`)로 구현합니다.
* `l1`, `l2`, `l3`는 내부에서 `print`를 호출하므로 반환값이 `None`이고, `l4`는 `x + y`를 반환하므로 `print(l4(5, 10))`으로 `15`를 출력합니다.

> 함수 - 식 비교
* f1() : print(1) - lambda : print(1)
* f2() : print(a + 1) - lambda : print(a + 1)
* f3(x, y) : print(max(x, y)) - lambda x, y : print(max(x, y))
* f4(x, y) : return x + y - lambda x, y : (x + y)


> 실행 결과
```
1
11
10
15
```

### 실습[EX6] 2. 다음 코드의 함수 comp1, comp2, comp3를 lambda로 구현하라
* 박스 부분에 comp1 ~ comp3에 해당하는 역할의 함수를 변경하면 된다

> Template Code
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

print( min(t, key =                              ) ) # key = comp1 기능 
print( min(t, key =                              ) ) # key = comp2 기능
print( min(t, key =                              ) ) # key = comp3 기능
```

> Source Code
```py
t = (('banana', 500, 'yellow'), ('apple', 600, 'red'), ('kiwi', 500, 'brown'))

print( min(t, key = lambda x : x[0] ) ) # key = comp1 기능 
print( min(t, key = lambda x : x[1] ) ) # key = comp2 기능
print( min(t, key = lambda x : (x[1], x[2]) ) ) # key = comp3 기능
```

> 코드 흐름 분석
* 튜플 `t`의 각 요소 `x`에 대해 `key`를 `lambda` 식으로 직접 지정해 `min()`을 세 번 호출합니다.
* 첫 번째는 이름(`x[0]`), 두 번째는 가격(`x[1]`), 세 번째는 `(가격, 색상)` 튜플을 기준으로 최솟값을 뽑아 출력합니다.

> 실행 결과
```
('apple', 600, 'red')
('banana', 500, 'yellow')
('kiwi', 500, 'brown')
```

### 실습[EX8] 3. 입력된 모든 실수 값들을 정수화(round) 후 제곱한 값을 구하라
* map함수는 한번만 사용
> Template Code X

> Source Code
```py
print(*map(lambda x: round(float(x)) ** 2, input().split()))
```

> 코드 흐름 분석
* `input().split()`으로 입력 문자열을 공백 기준 토큰 리스트로 분리합니다.
* `map`이 각 토큰 `x`를 `float(x)`로 실수 변환 → `round()`로 반올림 → `** 2`로 제곱한 값을 순차 생성합니다.
* `*` 언패킹으로 결과를 공백 구분해 한 줄로 출력합니다.

> 실행 결과
```
12.3 3.4 -5.18 4 -20.1
144 9 25 16 400
```


### 실습[EX9] 4. 와인 제조코드를 보고 오래된 와인을 찾는 코드를 구현하라
* N개의 와인 제조코드가 한 줄로 공백으로 분리되어 입력된다.
  * 제조코드 : lot[1] + date[6] + num[1]
    * 제조일이 빠를 수록 오래된 와인이며 제조일이 같으면 lot, num 순으로 빠른 것을 택한다
  * min 또는 max 함수와 lambda를 이용하여 구현하라

> Template Code X

> Source Code
```py
code = sorted(input().split(), key = lambda x : (x[1:7], x[0], x[7]))
print(code[0])
```
> 코드 흐름 분석
* 입력된 제조코드 문자열들을 공백 단위로 나눈 뒤 `sorted()`로 정렬해 `code`에 저장합니다.
* 정렬 키 `(x[1:7], x[0], x[7])`는 제조일(`1:7`)을 최우선으로, 같으면 맨 앞 문자(`x[0]`), 마지막 문자(`x[7]`) 순으로 오름차순 정렬합니다.
* 정렬된 리스트의 첫 번째 요소 `code[0]`를 출력해 가장 오래된 코드를 반환합니다.

> 실행 결과
```
a201811x b201810t s190909n t190908y a190910z a190908y # 입력
a190908y # 출력
```

* 비교 시 숫자 부분의 타입에 따라 결과가 달라진다. - int는 숫자의 크기, str은 앞자리 수 부터

### 실습[EX10] 5. 조건에 맞게 제품 창고를 정리하는 프로그램을 설계하라
* 제품의 목록은 튜플 형식의 문자열로 입력된다. (eval 이용)
  * 튜플의 데이터는 모델명, 제조년도, 생산월 순서로 되어 있다
  * 창고에 정렬하여 저장한 뒤 결과를 튜플로 인쇄
* 기준 : 제조연도 빠른순 - 생산월 늦은순 - 입력 순서순

> Template Code
```py
x = eval(input())
```

> Source Code
```py
x = tuple(sorted(eval(input()), key=lambda y: (y[1], -y[2])))

print(x)
```

> 코드 흐름 분석
* `eval(input())`으로 입력 문자열을 중첩 튜플 구조로 평가해 가져옵니다.
* `sorted()`에 `key=lambda y: (y[1], -y[2])`를 넘겨 제조년도(`y[1]`) 오름차순, 동률 시 생산월(`y[2]`) 내림차순으로 정렬합니다(파이썬 정렬의 안정성 덕분에 동률 시 입력 순서 유지).
* `tuple()`로 변환해 `x`에 저장한 뒤 출력합니다.

> 실행 결과
```
(('x720', 2012, 6), ('x730', 2012, 8), ('y6200', 2013, 1), ('a210', 2012, 8))
(('x730', 2012, 8), ('a210', 2012, 8), ('x720', 2012, 6), ('y6200', 2013, 1))
```
