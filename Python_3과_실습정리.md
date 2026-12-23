# 3과. Iterable Type - 실습 정리

## 실습[EX5] 1 : 야구장 입장표 대기줄
> 야구장 입장표 대기줄에 친구를 내 앞에 새치기 시켜 주려 한다
* 줄을 서 있는 사람들의 명단이 list container에 저장되어 있다
  * 내 자리 번호와 친구의 이름이 공백으로 구분되어 한 줄에 입력
  * 단, 자리 번호는 0번 부터가 아닌 1번 부터 시작함에 주의해야 한다
  * 친구를 n번째에 추가한 list를 인쇄한다
> Templete Code
```py
l = ['kim', 'lee', 'moon', 'lew', 'kang', 'song']

# 코드 작성

print(l)
```
> Source Code
```py
l = ['kim', 'lee', 'moon', 'lew', 'kang', 'song']

# 코드 작성
index, name = input().split()
index = int(index)
l.insert(index - 1, name)

print(l)
```

> 코드 흐름 해설
* `l`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
1 park
['park', 'kim', 'lee', 'moon', 'lew', 'kang', 'song']

3 kim
['kim', 'lee', 'kim', 'moon', 'lew', 'kang', 'song']
```

## 실습[EX8] 2 : pack, unpack으로 swap 기능 구현
> Templete Code
```py
a = 10
b = 20
print(a, b)

# swap 코드를 1줄로 작성한다

print(a, b)
```

> Source Code
```py
a = 10
b = 20
print(a, b)

# swap 코드를 1줄로 작성한다
**a, b = (b, a)**

print(a, b)
```

> 코드 흐름 해설
* `a`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `b`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```bash
10 20
20 10
```

## 실습[EX12] 3 : 여러 이름 받아서 처음과 마지막 이름만 인쇄하라
* 지정되지 않은 수의 이름이 공백으로 분리되어 입력된다
  * input().split()의 결과는 list가 된다
* 입력 받은 이름들 중 첫 번째와 제일 마지막 이름만 인쇄하라.
> Templete Code
```py
#
print(first, last) 
```

> Source Code
```py
# Pack Unpack
first, *middle, last = input().split()

# Indexing
a = input().split()
first, last = a[0], a[-1]

print(first, last) 
```

> 코드 흐름 해설
* `print`로 결과를 출력합니다.

> 실행 결과
```
park kim lee moon lew kang song
park song
```

## 실습[EX14] 4 : tuple insert
* 자리 번호와 이름이 공백으로 구분되어 한줄로 입력된다
* 자리번호에 이름이 추가된다
* 해당 tuple이 출력된다

> Templete Code
```py
t = ('kim', 'lee', 'moon', 'lew', 'kang', 'song')

# 코드 작성
print(t)
```
> Source Code
```py
t = ('kim', 'lee', 'moon', 'lew', 'kang', 'song')

# 코드 작성
t = list(t)
idx, name = input().split()
idx = int(idx) - 1
t.insert(idx, name)
t = tuple(t)
print(t)
```

> 코드 흐름 해설
* `t`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```py
1 park
('park', 'kim', 'lee', 'moon', 'lew', 'kang', 'song')
```

## 실습[EX17] 5 : LookUp Table
* 과일별 코드 값은 apple : 10, mango : 12, orange : 17
  * 규칙적인 숫자 값이 아닌 경우 dict로 lookup table을 생성
> Templete Code
```py
s = input()
# 코드 작성
```
> Source Code
```py
d = {'apple' : 10, 'mango' : 12, 'orange' : 17}
print(d[s])
```

> 코드 흐름 해설
* 코드를 순차적으로 실행하고 결과를 계산합니다.

> 실행 결과
```
apple
10

mango
12
```
