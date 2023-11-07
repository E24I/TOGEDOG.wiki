# 백엔드 코딩 규칙



# 1. 개발 툴

## ver.

1. JAVA 11버전
2. SpringBoot 2.7.17 
    1. Srping Data JPA
    2. SSE
    3. Spring Security (OAuth 2.0)
3. API 문서화 : Rest Docs

## DB

1. 로컬 및 테스트 : **H2**
2. 개발 및 운영 서버 : **MySQL (aws)**


## AWS 구조
![Untitled (1)](https://github.com/E24I/TOGEDOG/assets/129947275/41acff95-8263-4e13-a8a9-27a0a9f3107a)



# 2. 디렉토리 구조

📦server<br>
 ┣ 📂gradle<br>
 ┃ ┗ 📂wrapper<br>
 ┃ ┃ ┣ 📜gradle-wrapper.jar<br>
 ┃ ┃ ┗ 📜gradle-wrapper.properties<br>
 ┣ 📂src<br>
 ┃ ┣ 📂main<br>
 ┃ ┃ ┣ 📂java<br>
 ┃ ┃ ┃ ┗ 📂togedog<br>
 ┃ ┃ ┃ ┃ ┗ 📂server<br>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ServerApplication.java<br>
 ┃ ┃ ┗ 📂resources<br>
 ┃ ┃ ┃ ┣ 📂static<br>
 ┃ ┃ ┃ ┣ 📂templates<br>
 ┃ ┃ ┃ ┗ 📜application.properties<br>
 ┃ ┗ 📂test<br>
 ┃ ┃ ┗ 📂java<br>
 ┃ ┃ ┃ ┗ 📂togedog<br>
 ┃ ┃ ┃ ┃ ┗ 📂server<br>
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ServerApplicationTests.java<br>
 ┣ 📜.gitignore<br>
 ┣ 📜build.gradle<br>
 ┣ 📜gradlew<br>
 ┣ 📜gradlew.bat<br>
 ┣ 📜HELP.md<br>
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



## Lombok 사용 및 getter, setter

- `@Getter` 는 필요한 곳에 사용
- `@Setter` 는 사용 지양 → 필드 값 변경이 필요하면 비즈니스 로직을 생성
    - 변경하면 안되는 값도 변경을 시도하려고 할 수 있기 때문 → 캡슐화



## 주석 사용

- 주석은 **반드시 필요할 때만 사용**합니다.
- **주석을 사용하지 않고도 이해할 수 있도록 코드를 작성해야 함**
- 정말 주석이 필요할 경우





# 4. 테스트


- 모든 클래스, 메서드에 대한 단위 테스트 진행
- 예외 상황이 있다면 반드시 예외가 터지는지 테스트
- 테스트는 되도록 Edge case 로 테스트 → Edge case 란 경계선에 있는 값을 테스트
    - 예를 들어 Member 의 name 이 1~10글자라면
        - happy case 로 10글자로 테스트
        - 예외 케이스로 11글자 테스트 → 예외가 터지는지 확인
- 테스트도 **문서**다 → 읽기 편하고, 어떤 테스트인지 한 눈에 알 수 있어야 함
    - `@DisplayName` 을 활용하여 테스트의 조건, 결과를 서술
        - `@DisplayName("member 의 이름과 패스워드로 멤버를 생성한다.")`
        - `@DisplayName("member 의 이름이 중복되면 MemberNameDuplicateException 예외가 발생한다.")`
    - BDD 사용 → given, when, then



## Repository Test

- Jpa 의 기본 메서드는 테스트 x
    - ex) save(), findById()
- 직접 만든 메서드는 테스트
    - ex) findByEmail()
- `@DataJpaTest` 사용



## Service Test

- `@SpringBootTest` 사용
- 모든 public 메서드 테스트
- Repository 와 연계된 테스트 → mock 사용 x



## Controller

- `@WebMvcTest` 사용
- Service 는 mock 사용
- 해당 값이 정확히 오는지 테스트 → API 문서화 병행 (restDocs)
- Dto 의 validation 검증





# 5. 메서드, 필드 사용



## 캡슐화

- 클래스 내 생성자, 필드 등은 모두 기본 **Private**
- 정보 교환에 필요한 내용만 protected, public 으로 열어두기



## 객체 생성 시 정적 팩토리 메서드 사용

- 생성자 사용 x → 팩토리 메서드 사용
- 객체 생성의 유연함을 제공, 객체를 생성할 때 명확한 의미 전달

