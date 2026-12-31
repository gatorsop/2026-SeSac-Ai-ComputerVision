# Python Day 6 요약: 함수

2026-12-30 · 데코레이터는 다음 수업으로 연기

## 1\. 함수의 기본

함수는 입력값을 정해진 규칙으로 처리해 출력값을 만든다. `print`, `max`도 내장 함수다.

```python
def add(a, b):       # 정의: a, b는 매개변수
    return a + b

result = add(3, 5)   # 호출: 3, 5는 인수
```

* 정의와 호출은 다르다. **호출해야 실행된다.**
* 이름은 하는 일을 알 수 있게 짓고, 매개변수는 없어도 된다.

## 2\. return과 print

* `return`: 값을 함수 밖으로 돌려줌 → 변수에 저장 가능
* `print`: 화면에 보여 주기만 함 → 저장하면 `None`
* `return`을 만나면 함수가 끝난다.
* `return a, b`는 튜플이다. `x, y = f()`로 언패킹한다.
* 비교 연산은 True/False이므로 바로 `return`할 수 있다.

## 3\. 인수 넣는 방법

* 위치 인수: 순서대로 들어감
* 키워드 인수: 순서 자유, 위치 인수보다 뒤에
* 기본값 대신 고유인수를 넣어주면 기본값 대신해서 들어감 
* 기본값(`ml=200`), 키워드인수는: 기본값 없는 매개변수보다 뒤에
* `\*args`: 여러 인수를 튜플로 받음
* `\*\*kwargs`: `이름=값`을 딕셔너리로 받음

## 4\. 타입 힌트 \& Docstring

`타입힌트는 강제성은 없고 reader-friendly ..

VC 에서는 잘 안내해 줌 

``python
def bmi(weight: float, height: float) -> float:
    """BMI 계산. weight: kg, height: m"""
    return weight / height \*\* 2
```

* 예: `list\[int]`, `dict\[str, float]`, `tuple\[int, int]`
* 설명일 뿐 강제하지 않는다. docstring에는 단위를 적는다.

## 5\. 변수의 범위: LEGB

지역(L) → 감싸는 함수(E) → 전역(G) → 내장(B) 순서로 찾는다.
함수 안에서 `waiting = 2`처럼 대입하면 **지역 변수**가 되고, 전역 변수는 바뀌지 않는다.

\-여러 내장함수( 예약어ㅡㄹ ) 이름을 변수로 쓰면 안됨 -> 내장함수는 덮어 씌엊ㅕ서 working 하지 않는다. ( max = 100 )  -->  del max 로 복구함 

UnboundLocalError - 함수 안에서 전역변수를 바꾸려면 안됩니다. 



## 6\. lambda

한 줄로 쓰는 간단한 함수. 정렬 기준을 정할 때 가장 유용하다.

복잡합 함수는 사용하지 않아요 . 



```python
by\_age = sorted(patients, key=lambda p: p\["age"]) 

```

* `map`은 모두 변환, `filter`는 조건에 맞는 것만 고른다. list(map(lambda n: n\*2, numbers))
* 결과는 `list()`로 감싸서 본다. 보통 컴프리헨션을 더 많이 쓴다.

## 7\. 내가 틀린 부분

* "19세 미만"은 `age < 19`, "5점 이상"은 `pain >= 5`
* f-string 안의 키는 작은따옴표: `f"{p\['name']}"`

## 다음 할 일

* \[ ] 프로그래머스: 숫자 비교하기, 배열 두 배 만들기, 중앙값 구하기

