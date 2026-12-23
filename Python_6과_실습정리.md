# 6과. 사용자 정의 함수와 Parameter - 실습 정리

## 실습 모음

### 실습[EX6] 1. 문자열 복제기
> 다음 조건에 맞는 함수를 설계하라
* 함수 이름은 string_repeat
  * 문자열 s와 정수 n을 parameter로 받는다
  * 문자열 s를 n번 반복하여 생성한 문자열을 return한다
  * 함수 실행 결과를 절대 함수 안에서 인쇄하면 안된다
* 설계한 함수의 동작 검증은 반드시 주어진 템플릿을 이용

> Template Code
```py
def string_repeat(s, n) :

    # 코드 작성
    return x

y = string_repeat('kim', 2)
print(y)
print(string_repeat('hello', 3))
```

> Source Code
```py
def string_repeat(s, n) :

    # 코드 작성
    x = s * n
    return x

y = string_repeat('kim', 2)
print(y)
print(string_repeat('hello', 3))
```

> 코드 흐름 해설
* `string_repeat` 함수를 정의합니다.
* 계산 결과를 호출 측으로 반환하고 함수를 종료합니다.
* `y`에 우변 연산 결과(또는 객체 참조)를 바인딩합니다.
* `print`로 결과를 출력합니다.

> 실행 결과
```
kimkim
hellohellohello
```
