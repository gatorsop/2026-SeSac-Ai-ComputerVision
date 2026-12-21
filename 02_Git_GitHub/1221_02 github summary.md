VC (Visual Coding) Day 3 수업 정리

날짜: 2026년 12월 21일

과정: Day3 git-github-basics

강사: 윤희주 코치님

사용 도구: Claude 데스크톱 앱, Claude Code,  VS code, Git/GitHub, 



Git·GitHub 기초 및 협업





오늘 배운 내용

1 버전 관리의 필요성: 보고서\_최종\_진짜최종.docx처럼 파일 이름으로 버전을 관리하면 무엇이 언제, 왜 바뀌었는지 알 수 없다. 버전 관리는 파일의 변화를 시점별로 기록하고, 언제든 그 시점으로 돌아갈 수 있게 해 준다.

2\. Git과 GitHub의 차이: Git은 내 컴퓨터에 설치하는 기록 프로그램(카메라)이고, GitHub는 그 기록을 인터넷에 올려 공유하는 웹사이트(클라우드 앨범)다. GitHub를 쓰려면 먼저 Git을 알아야 한다.

개발 환경 준비: Git 설치, GitHub 가입과 2단계 인증, VS Code 설치, VS Code 터미널을 Git Bash로 설정했다.

3터미널 기초: pwd(현재 위치), ls -a(숨김 파일까지 보기), cd(이동), mkdir(폴더 만들기), clear, code .

4\. Git 초기 설정: git config --global user.name, user.email, init.defaultBranch main, pull.rebase false

5\. 내 컴퓨터에서 Git 쓰기: git init → git status → git add → git commit → git log --oneline → git diff

6\. 되돌리기: git restore, git restore --staged, git commit --amend, git reset --soft / 기본 / --hard HEAD\~1, git revert

7\. <.gitignore> : 올리면 안 되는 파일(비밀값, 민감한 데이터, 대용량 파일, 자동 생성 파일)을 Git이 무시하도록 설정한다.

8\. GitHub 연결: git remote add origin 주소 → git push origin main, git clone으로 포트폴리오 템플릿 내려받기, git fetch와 git pull로 GitHub의 변경 받아오기

핵심 개념

9\. 저장소(Repository): Git이 변경 이력을 기록하는 폴더. git init을 하면 숨김 폴더 .git이 생기고, 이 폴더가 모든 기록을 보관한다.

10\. Git의 3개 영역

작업 폴더(Working Directory): 파일을 고치는 책상

스테이징 영역(Staging Area): 이번에 기록할 변경만 골라 두는 곳

저장소(Repository): 커밋한 기록을 보관하는 곳

11\. 파일의 4가지 상태

Untracked: Git이 처음 보는 새 파일

Staged: git add로 다음 커밋에 넣기로 한 상태

Unmodified: 마지막 커밋과 똑같은 상태

Modified: 커밋 후 다시 고쳐서 기록과 달라진 상태

12\. 커밋(commit): 그 순간 저장소 전체의 스냅샷. 파일 내용, 작성자, 시간, 메시지, 이전 커밋, 고유 번호(해시)가 함께 담긴다.

13\. 좋은 커밋 습관: "한 문장으로 설명할 수 있는 변경" 하나마다 커밋한다. 메시지는 유형: 변경 내용 형식(feat, fix, docs, style, refactor, test, chore)으로 짧고 구체적으로 쓴다.

14\. 로컬 저장소와 원격 저장소: 로컬은 내 컴퓨터, 원격은 GitHub다. 둘이 주고받는 단위는 파일이 아니라 커밋이라서, 커밋하지 않은 변경은 push되지 않는다.

15\. origin: 긴 GitHub 주소에 붙이는 관례적인 별명. git remote는 주소만 기억할 뿐, 올리고 받는 것은 push와 pull로 직접 해야 한다.



실습 내용

1\. \~/sesac/git-practice 폴더를 만들고 git init으로 저장소로 만들었다.

ls -al로 .git 숨김 폴더가 생긴 것을 확인했다.

test.md, about-me.md를 만들며 git status로 Untracked → Staged → Unmodified → Modified 상태 변화를 관찰했다.

2\. about-me.md를 조금씩 고치며 커밋을 5개 이상 쌓고, git log --oneline과 git diff 커밋번호 커밋번호로 비교했다.

3\. VS Code 확장 Git Graph로 커밋 기록을 그래프로 확인했다.

4\. private-memo.txt, local.env, data/my-data.csv를 만들고 .gitignore로 제외한 뒤 커밋했다.

5\. GitHub에 git-practice 저장소를 만들어 git remote add origin으로 연결하고 git push origin main으로 올렸다.

6\. 포트폴리오 템플릿으로 portfolio 저장소를 만들고 git clone했다. README의 Growth Log Before를 작성해 push했다.

7\. GitHub 웹에서 README를 직접 고친 뒤 git pull origin main으로 내 컴퓨터에 반영했다.

새롭게 알게 된 점

8\. Git은 파일을 고치는 것과 기록하는 것을 나눈다. 고쳤다고 바로 기록되는 것이 아니라 add로 골라서 commit해야 한다.

9\. git add는 상황에 따라 하는 일이 다르다. 새 파일에는 "추적 시작 + 예약", 수정된 파일에는 "이번 수정분 예약"이다.

10\. add한 뒤에 파일을 또 고치면, 같은 파일이 Staged와 Modified에 동시에 나타난다. 커밋에는 add한 시점의 내용만 들어간다.

11\. .gitignore는 아직 Git이 모르는 파일에만 효과가 있다. 이미 커밋한 파일은 git rm --cached로 따로 빼야 하고, 과거 커밋에는 그대로 남는다.

12\. push 전에는 꼭 pull을 먼저 해야 한다. GitHub에 내가 받지 않은 커밋이 있으면 push가 거절된다.

13\. !!! 터미널에 >만 계속 나오면 따옴표가 닫히지 않은 것이다. Ctrl + C로 빠져나온다.



어려웠던 점

14\. 터미널 띄어쓰기를 틀려서 ls- al처럼 입력해 command not found 오류가 났다. 명령어와 옵션 사이에는 한 칸을 띄우고, -와 옵션 글자는 붙여 써야 한다.

15\. add commit -m "...처럼 git을 빼먹고 두 명령을 섞어 쓴 데다 따옴표까지 닫지 않아서, 터미널이 >만 보여 주며 멈춘 것처럼 보였다.



!!! 연습 연습 연습 반복되는 실수로 인해 뭐든 배운다. 

