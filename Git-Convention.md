## Git Branch Convention
프로젝트의 팀원들은 아래와 같은 Git 브랜치명 규칙을 따라 브랜치를 관리합니다. <br>
이 규칙은 팀원들이 브랜치를 일관성 있게 생성하고 관리하여 협업을 원할하게 하도록 도와줍니다.

### 기본 브랜치 
- 메인 브랜치 : 'main' <br>
- 개발 브랜치 : 'dev'

### 개발 브랜치 
- FE 개발 브랜치 : 'feDev' <br>
- BE 개발 브랜치 : 'beDev'

### 기능 브랜치
- FE 기능 브랜치 : 'fe/[타입]/[기능 이름]/[#이슈번호]' <br>
(예시) : fe/feat/login/#1
- BE 기능 브랜치 : 'be/[타입]/[기능 이름]/[#이슈번호]' <br>
(예시) : be/feat/login/#1

<br>

## Git Issues Convention
제목
```
[FE/BE] `자신이 수행할 기능/부분`
```
내용
```
만들고자 하는 기능이 무엇인가요?
- ex) Todo List Create 기능

해당 기능을 구현하기 위해 할 일이 무엇인가요?
- [ ] Job1
- [ ] Job2
- [ ] Job3

예상 작업 시간
- ex) 3h
```
## Git PullRequest Convention
제목
```
[FE/BE] `자신이 수행한 기능/부분`
```
```
구현한 기능이 무엇인가요?
- ex) Todo List Create 기능

해당 기능의 세부사항에는 무엇이 있나요?
- Job1
- Job2
- Job3

추후 작업할 내용
- job1
```