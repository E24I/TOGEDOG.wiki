# 백엔드 코딩 규칙



# 1. 개발 툴

## ver.

1. JAVA 11버전
2. SpringBoot 2.7.14 
    1. Srping Data JPA
    2. Querydsl (필요 시)
    3. Spring Security (OAuth 2.0)
3. API 문서화 : Rest Docs

## DB

1. 로컬 및 테스트 : **H2**
2. 개발 및 운영 서버 : **MySQL (aws)**

## AWS 구조


# 2. 디렉토리 구조

📦server
 ┣ 📂gradle
 ┃ ┗ 📂wrapper
 ┃ ┃ ┣ 📜gradle-wrapper.jar
 ┃ ┃ ┗ 📜gradle-wrapper.properties
 ┣ 📂src
 ┃ ┣ 📂main
 ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┗ 📂togedog
 ┃ ┃ ┃ ┃ ┗ 📂server
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ServerApplication.java
 ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┣ 📂static
 ┃ ┃ ┃ ┣ 📂templates
 ┃ ┃ ┃ ┗ 📜application.properties
 ┃ ┗ 📂test
 ┃ ┃ ┗ 📂java
 ┃ ┃ ┃ ┗ 📂togedog
 ┃ ┃ ┃ ┃ ┗ 📂server
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ServerApplicationTests.java
 ┣ 📜.gitignore
 ┣ 📜build.gradle
 ┣ 📜gradlew
 ┣ 📜gradlew.bat
 ┣ 📜HELP.md
 ┗ 📜settings.gradle

# 3. 코드 작성 규칙

## 필드 및 메서드

| 종류 | 표시 | 예시 |
|:---:|:---:|:---:|
| 변수 | camelCase | nickname,  memberId |
| 상수 | UPPER_CASE | AGE_LIMIT |
| 함수 | camelCase | isCancel, hasBook |
| 클래스 | camelCase | 
| 패키지 | lowercase | 

<br>

## 메서드 명명 시 주요 단어

- CRUD : create, get, update, delete
    - *멤버 생성 : createMember()*
    - *멤버 조회 : getMember()*
    - *멤버 리스트 조회 : getMembers()*
- *boolean 값 체크 : is, has*
    - *성인인지 체크 : isAdult()*
    - *책을 20권 이상 가지고 있는지 : hasBookMoreThan()*
- *비즈니스 유효성 검사 : validate + 유효성 검사 값*
    - *유효한 member : validateMember()*
- *그 밖의 메서드 네이밍은 “**네이밍으로만 메서드의 기능을 알 수 있게 작성”**합니다.*
    - *단어 선택도 통일되어야 읽기 편하니 메서드 네이밍이 고민된다면 논의*
    - *ex) 기존 값에 새로운 값을 추가하는 메서드 → add? append?*

## 주석 사용

- 주석은 **반드시 필요할 때만 사용**합니다.
- **주석을 사용하지 않고도 이해할 수 있도록 코드를 작성해야 함**
- 정말 주석이 필요할 경우

private void validatePassword(String password){
	if(password < 8) throws new MemberPasswordException();
}


private Member createMember(String name, String password, Boolean isAdmin){

	Member member = new Member(name, password);
	member.changeAuthority(ROLE.ADMIN); //member create
}


## 3. 주석 작성
- 주석으로 변수를 설명합니다.
- 타인이 알아볼 수 있도록 코드를 정리합니다. (항상 가독성을 생각합니다.)
- 직관적으로 이해하기 어려운 코드라고 판단되면 주석을 작성합니다.
```
// 유저의 페이지 정보를 가지고 있음.
const memberData = useSelector(state => state.member.memberInfo)
```

<br>

## 4. 컴포넌트 구성
```
const Main = () => {
  return (
    <div>이러한 형태의 컴포넌트로 작성하기!</div>
  );
};

export default Main;
```

<br>

## 5. import 순서
- 순서 : **내장** (ex. 'react') => **외부** (ex. 서드파티 노트 모듈) => **내부**
```
예시) <br>
import React, { useState, useEffect, useCallback } from "react";
import { useSelector, useDispatch } from "react-redux";
import axios from 'axios';

import Typography from "@material-ui/core/Typography";
import Grid from "@material-ui/core/Grid";
import { DatePicker } from "@material-ui/pickers";

import { getServiceURL } from '../../utils/getServiceURL";
import { sectionTitleEnum } from "../../constants";
import CustomButton from "../components/CustomButton";
import Title from "../components/Title";
```
<br>

## 그 외 규칙
**1. children이 불필요할 때 셀프 클로징 태그 사용하기**
```
// 틀린 예시
<input></input>
```
```
// 올바른 예시
<input />
```

<br>

**2. div가 불필요할 때는 fragment 사용하기**
```
// 틀린 예시
const InfoText = () => {
  return (
    <h1>Welcome!</h1>
    <p>This our new page, we're glad you're are here!</p>
  )
}
```
```
// 올바른 예시
const InfoText = () => {
  return (
    <>
      <h1>Welcome!</h1>
      <p>This our new page, we're glad you're are here!</p>
    </>
  )
}
```