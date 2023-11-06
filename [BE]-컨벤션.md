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

##  메서드가 한 번에 두 개 이상의 동작을 하면 기능을 분리
-` public Member createMember(String name, String password, Boolean isAdmin){`

	`if(password < 8) throws new MemberPasswordException(); //password validation`

	`Member member = new Member(name, password);`
	`member.changeAuthority(ROLE.ADMIN); //member create`

	`memberRepository.save(member); //member save`
`}`

`---------------------------------------------------------------`
`public Member createMember(String name, String password, Boolean isAdmin){`

	`validatePassword(password);`

	`Member member = createMember(name, password, isAdmin);`

	`memberRepository.save(member); //member save`
`}`

`private void validatePassword(String password){`
	`if(password < 8) throws new MemberPasswordException();`
`}`


`private Member createMember(String name, String password, Boolean isAdmin){`

	`Member member = new Member(name, password);`
	`member.changeAuthority(ROLE.ADMIN); //member create`
`}`

<br>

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