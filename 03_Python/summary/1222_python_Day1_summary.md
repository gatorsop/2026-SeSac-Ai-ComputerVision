# Python Day 01. Python과 첫 만남 요약

## 1. Python이란
- 프로그래밍은 컴퓨터가 할 일을 순서대로 적는 것이다. 글자 하나만 틀려도 동작하지 않는다.
- Python은 1991년 귀도 반 로섬이 만들었고, 지금은 Python 3을 쓴다.
- 문법이 쉽고, AI·의료 영상 라이브러리(NumPy, Pandas, OpenCV, PyTorch)가 풍부하다.
- 인터프리터 언어라 한 줄씩 바로 실행되어 실험하기 좋다.

## 2. 개발 도구
- VS Code·PyCharm은 내 컴퓨터, Colab·Kaggle은 브라우저와 클라우드에서 실행한다.
- `.py`는 전체를 한 번에 실행하고, `.ipynb`는 셀 단위로 실행한다.
- Colab은 `Shift + Enter`로 실행하고, 셀 순서가 꼬이면 **런타임 → 모두 실행**으로 확인한다.

## 3. print()와 주석
- 글자는 따옴표로 감싸고 숫자는 그대로 쓴다.
- `sep`은 값 사이 글자(기본 공백), `end`는 끝 글자(기본 `\n`)다.
- `\n` 줄바꿈, `\t` 탭. `#` 뒤는 주석이다.

## 4. 에러 읽기
- 맨 아래 줄부터 읽는다.
- `SyntaxError` 문법 오류, `NameError` 없는 이름, `IndentationError` 들여쓰기 오류.

## 5. 변수
- `이름 = 값`. `=`는 오른쪽 값을 왼쪽에 넣는 할당이다.
- 영문·숫자·밑줄만 쓴다. 숫자로 시작할 수 없고 밑줄로는 시작할 수 있다(`_step`). 예약어는 쓸 수 없다.
- 변수는 `snake_case`, 상수는 `UPPER_SNAKE_CASE`, 클래스는 `PascalCase`로 쓴다.
- 새 값을 넣으면 이전 값은 사라진다(재할당). `age = age + 1`도 가능하다.
- `a, b = b, a`로 두 값을 바꿀 수 있다.
- PEP 8 권장: 들여쓰기 4칸, 연산자 양옆 공백, 의미가 드러나는 이름(`weight_kg`).

---

## 학습 보조

### 1. WikiDocs
- 수업 안내 도서: [https://wikidocs.net/book/7014](https://wikidocs.net/7014)
- 오늘 배운 부분(print, 주석, 변수)을 찾아 예제를 Colab에 직접 쳐서 실행한다.

### 2. 프로그래머스
- 코딩테스트 연습:
- https://school.programmers.co.kr/learn/courses/30/lessons/120826?language=python3
- https://school.programmers.co.kr/learn/challenges
- **Lv.0(입문)** 문제를 하루 1~2개 푼다. 푼 뒤 다른 사람 풀이를 읽고 변수 이름과 PEP 8 스타일을 비교한다.

### 3. Reading: 1일 1장 연습

**매일 하는 순서**
1. 오늘 읽을 장의 제목과 소제목을 먼저 훑어본다.
2. 본문을 읽으며 예제 코드를 **복사하지 않고 직접 쳐서** 실행한다.
3. 예제 하나를 일부러 틀려서 어떤 에러가 나는지 확인한다.
4. 아래 질문에 답하며 핵심 내용, 만난 에러, 남은 질문을 짧게 정리한다.
5. `git add` → `git commit -m "docs: Reading N장 정리"` → `git push origin main`

**읽을 때 스스로 답해 볼 질문**
- 이 장의 핵심을 한 문장으로 말하면?
- 오늘 수업 내용과 연결되는 부분은?
- 예제를 바꾸면 결과가 어떻게 달라지나?
- 처음 보는 에러는 무엇이었고, 원인은 무엇이었나?
- 내일 수업 전에 다시 볼 부분은?
