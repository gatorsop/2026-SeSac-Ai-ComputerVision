# 📘 1229_Python_Day5_Summary

> **자료**: Python Day 5 · Python 반복문 교재
>
> **핵심**: 반복할 대상이나 횟수가 정해져 있으면 **`for`**, 조건을 만족할 때까지 반복하면 **`while`** 을 쓴다.

---

## 1. while문

조건이 참인 동안 반복한다. **시작값 · 조건 · 변화** 세 가지를 꼭 챙긴다.

```python
count = 1                 # ① 시작값
while count <= 3:         # ② 조건
    print(f"스쿼트 {count}세트 완료")
    count += 1            # ③ 변화 (빠뜨리면 무한 루프)
```

| 키워드 | 동작 |
|:---|:---|
| `break` | 반복문을 **즉시 끝냄** |
| `continue` | 아래 코드를 건너뛰고 **다음 반복으로** |

> 📌 **무한 루프 정지**: Colab은 ■ 버튼, 터미널은 `Ctrl + C`

### 올바른 값이 들어올 때까지 묻기

`while True`와 `break`를 함께 쓴다. `input()`의 결과는 항상 문자열이므로 숫자로 변환한다.

```python
while True:
    temp = float(input("체온을 입력하세요 (30~45): "))
    if 30 <= temp <= 45:
        break
    print("범위를 벗어났습니다. 다시 입력하세요.")
```

> 💡 횟수를 제한하려면 `while tries < 3:`처럼 시도 횟수를 세고, 성공 여부는 `success` 변수에 기억한다.

---

## 2. for문

목록에서 값을 하나씩 꺼내 변수에 담고, 다 꺼내면 끝난다.

```python
temps = [36.5, 38.2, 37.0, 38.9]
count = 0
for temp in temps:
    if temp >= 38.0:
        count += 1
print("발열 환자 수:", count)   # 발열 환자 수: 2
```

**이터러블**: `for ... in` 뒤에 올 수 있는, 값을 하나씩 꺼낼 수 있는 객체

| 대상 | 꺼내지는 것 |
|:---|:---|
| 리스트, 튜플, 집합 | 요소 하나씩 (집합은 순서 없음) |
| 문자열 | 글자 하나씩 |
| 딕셔너리 | **키** 하나씩, 키와 값을 함께 꺼내려면 `.items()` |
| 숫자, 불리언 | ❌ `TypeError` → 횟수 반복은 `range()` 사용 |

---

## 3. 반복을 돕는 함수

| 함수 | 역할 | 예시 |
|:---|:---|:---|
| `range(시작, 끝, 간격)` | 연속된 숫자 만들기 | `range(6, 24, 6)` → 6, 12, 18 |
| `enumerate()` | 번호와 값을 함께 | `for i, name in enumerate(names, start=1):` |
| `zip()` | 여러 목록을 짝짓기 | `for name, temp in zip(names, temps):` |

> 📌 `range()`의 **끝 값은 포함되지 않는다**. `range(5)`는 0~4, `range(10, 0, -2)`는 10, 8, 6, 4, 2이다.

---

## 4. 누적 패턴 4가지

| 목적 | 시작값 (for문 위) | 반복할 코드 |
|:---|:---|:---|
| 합계 | `total = 0` | `total += v` |
| 개수 | `count = 0` | `if v > 100: count += 1` |
| 최댓값 | `highest = values[0]` | `if v > highest: highest = v` |
| 리스트에 모으기 | `result = []` | `result.append(v * 200)` |

> 💡 합계와 최댓값은 `sum()`, `max()`로도 구할 수 있지만, 원리를 알아야 응용할 수 있다.

---

## 5. 중첩 for문

바깥 for가 **한 번** 도는 동안 안쪽 for는 **처음부터 끝까지** 돈다. (전체 횟수 = 바깥 × 안쪽)

```python
image = [[10, 20, 30], [40, 200, 50], [60, 70, 80]]
total = 0
for row in image:          # 행을 하나씩
    for pixel in row:      # 픽셀을 하나씩
        total += pixel
print("밝기 합계:", total)   # 밝기 합계: 560 (3 × 3 = 9번 반복)
```

> 🎯 흑백 영상은 중첩 리스트이므로, 같은 방식으로 모든 픽셀을 꺼낼 수 있다.

---

## 6. 컴프리헨션

for문으로 자료를 만드는 과정을 한 줄로 쓴다.

| 하고 싶은 일 | 코드 |
|:---|:---|
| 모든 값 변환 | `[x * 2 for x in a]` |
| 조건에 맞는 값만 | `[x for x in a if x > 0]` |
| 조건에 따라 다르게 변환 | `[x if x > 0 else 0 for x in a]` |
| 집합 (중복 제거) | `{s for s in symptoms}` |
| 딕셔너리 | `{name: temp for name, temp in zip(names, temps)}` |

```python
files = ["image001.dcm", "notes.txt", "image002.dcm", "label.csv"]
dicom_files = [f for f in files if f.endswith(".dcm")]
# ['image001.dcm', 'image002.dcm']
```

- **if의 위치**: 골라내기는 `for` **뒤**, `if ~ else` 변환은 `for` **앞**에 쓴다.
- **소괄호 `( )`** 로 감싸면 튜플이 아니라 **제너레이터**가 된다. 값을 필요할 때 하나씩 만들고, 한 번 꺼내면 다시 쓸 수 없다.
- **Pythonic**의 핵심은 "짧게"가 아니라 **"읽기 쉽게"** 이다. 복잡해지면 일반 for문을 쓴다.

---

## 7. for와 while 비교

| | `for` | `while` |
|:---|:---|:---|
| 언제 쓰나 | 횟수나 대상이 정해져 있을 때 | 언제 끝날지 모를 때 |
| 예 | 환자 명단 전체, 영상의 모든 픽셀 | 올바른 값이 입력될 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 |

---

## 8. ⚠️ 자주 하는 실수

| 실수 | 바르게 알기 |
|:---|:---|
| while문에서 `i += 1`을 빠뜨림 | 조건이 계속 참이라 **무한 루프**가 된다 |
| while문에서 `i += 1`을 `continue` 아래에 씀 | 건너뛰어져 무한 루프가 된다 → **`continue`보다 위**에 쓴다 |
| `result = []`를 for문 안에 씀 | 매번 비워져 마지막 값만 남는다 → **for문 위**에 쓴다 |
| `for i in 5:` | 정수는 반복할 수 없다 → `for i in range(5):` |
| `range(1, 5)`에 5가 포함된다고 생각 | 1~4까지다. 5까지는 `range(1, 6)` |
| `print(zip(a, b))`로 내용 확인 | 내용이 안 보인다 → `print(list(zip(a, b)))` |
