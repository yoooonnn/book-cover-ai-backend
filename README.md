# 북커버 AI · Backend

> 창작자가 도서를 등록·관리하고, 책 내용에 어울리는 표지를 AI로 만드는 서비스의 REST API 서버

KT AIVLE School 미니프로젝트 5차 · 6인 팀
프론트엔드: [book-cover-ai-frontend](https://github.com/yoooonnn/book-cover-ai-frontend)

## 프로젝트 소개

미니프로젝트 4차에서 만든 React 화면은 json-server를 임시 서버로 사용했습니다.
비밀번호를 평문으로 저장했고, 권한 확인도 화면에서만 했습니다.
5차에서는 이 서버를 Spring Boot로 교체해 인증·권한 검사를 서버로 옮기고,
회원 기능과 외부 도서 데이터 연동을 추가했습니다.

## 주요 기능

### 도서 관리
- 등록·조회·수정·삭제
- 작성자, 장르, 등록일, 제목·작가 검색어 필터와 정렬
- 임시저장: 작성 중(DRAFT)은 제목만 필수, 완료(PUBLISHED)는 소개·장르까지 필수
- AI 표지 이미지(Data URL) 저장

### 회원
- 회원가입: 아이디 중복 확인, 관심 장르 3개 선택
- JWT 로그인 (유효시간 1시간)
- 이메일 인증코드로 비밀번호 재설정
- 마이페이지: 내 정보 수정, OpenAI API Key 등록·삭제

### 표지 키워드 탐색
- YES24 종합 베스트셀러 10권
- 도서관 정보나루의 월별 키워드 (2020년 1월 ~ 직전월)
- 외부 응답은 5~10분 캐시

## 시스템 구조

```mermaid
flowchart LR
    F[React 프론트엔드] -->|REST + JWT| B[Spring Boot API]
    F -->|표지 생성| O[OpenAI API]
    B --> D[(H2)]
    B --> Y[YES24 API]
    B --> N[도서관 정보나루 API]
    B --> M[Gmail SMTP]
```

## 내 담당 (정서윤)

**도서 API**
- 도서 CRUD와 작성자·장르·등록일·검색어 필터
- 여러 조건을 하나의 JPQL 쿼리로 통합
- 부분 수정 시 빈 값이 기존 데이터를 덮어쓰지 않도록 처리

**인증·권한**
- JWT 발급(로그인)과 필터 검증
- 권한을 DB의 role 값으로 지정
- 수정은 작성자만, 삭제는 작성자와 관리자만 가능하도록 서버에서 검사
- 작성자 위조를 막기 위해 요청 본문 대신 토큰의 ID로 저장

**테스트**
- BookService, UserService, JwtProvider, LoginFilter 등 단위 테스트
- JaCoCo 커버리지 측정 도입

## 인증·권한 설계

`POST /login`으로 아이디와 role이 담긴 토큰을 받고, 이후 요청의 `Authorization: Bearer {token}` 헤더에 담아 보냅니다. 조회는 로그인 없이 가능합니다.

```mermaid
flowchart TD
    A[요청] --> B{등록·수정·삭제·마이페이지?}
    B -->|아니오| C[Controller]
    B -->|예| D{JWT 유효?}
    D -->|아니오| E[401 SESSION_EXPIRED]
    D -->|예| C
    C --> F{수정·삭제 권한 있음?}
    F -->|아니오| G[403 ACCESS_DENIED]
    F -->|예 또는 해당 없음| H[처리 후 응답]
```

| 상황 | 응답 |
| --- | --- |
| 토큰 없음·위조·만료 | 401 `SESSION_EXPIRED` |
| 남의 도서 수정·삭제 | 403 `ACCESS_DENIED` |

## 보안 처리

- 비밀번호: PBKDF2-SHA256 (21만 회 반복, 사용자별 salt)
- 기존 평문 계정: 로그인 시 해시로 전환
- OpenAI API Key: AES-GCM 암호문과 IV만 저장
- 재설정 코드: 해시로 저장, 10분 유효, 5회 제한, 60초 재발송 제한
- 오류 응답에 스택트레이스와 외부 API 키 미노출

## 데이터

| 테이블 | 주요 항목 |
| --- | --- |
| `books` | 제목(100자), 작가명, 작성자 ID, 소개(1000자), 장르, 표지, 상태, 등록·수정일 |
| `users` | 아이디, 이름, 비밀번호 해시, 권한, 이메일, 암호화된 API Key |
| `user_genres` | 사용자의 관심 장르 |
| `genres` | 장르명 |

## API

| 메서드 | 경로 | 설명 | 로그인 |
| --- | --- | --- | --- |
| POST | `/login` | 토큰 발급 | - |
| GET | `/users/exists` | 아이디 중복 확인 | - |
| POST | `/users` | 회원가입 | - |
| POST | `/password-reset/request` | 인증코드 발송 | - |
| POST | `/password-reset/confirm` | 새 비밀번호 저장 | - |
| GET | `/books` | 목록 | - |
| GET | `/books/{id}` | 상세 | - |
| POST | `/books` | 등록 | 필요 |
| PATCH | `/books/{id}` | 수정 (작성자) | 필요 |
| DELETE | `/books/{id}` | 삭제 (작성자·관리자) | 필요 |
| GET | `/genre` | 장르 목록 | - |
| GET, PATCH | `/users/me` | 내 정보 | 필요 |
| GET, PUT, DELETE | `/users/me/api-key` | API Key 관리 | 필요 |
| GET | `/api/insights/bestsellers` | 베스트셀러 | - |
| GET | `/api/insights/keywords?month=YYYY-MM` | 월별 키워드 | - |

목록 필터: `AUTHOR_ID`, `GENRE`, `CREATED_AT_gte`, `keyword`, `STATUS`, `_sort`, `_order`

오류 응답 형식:

```json
{ "status": 400, "code": "VALIDATION_ERROR", "message": "입력값이 올바르지 않습니다.", "details": { "title": "제목은 필수입니다." } }
```

## 기술 스택

Java 17, Spring Boot 4, Spring Data JPA, H2, JJWT, Spring Mail, JUnit, JaCoCo, Gradle

## 실행 방법

JDK 17이 필요합니다.

| 환경변수 | 필수 | 용도 |
| --- | --- | --- |
| `APP_CRYPTO_KEY` | 필수 | API Key 암호화 키 (`openssl rand -base64 32`) |
| `JWT_SECRET` | 선택 | 토큰 서명 키 (없으면 개발용 기본값) |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | 선택 | 재설정 메일 (Gmail 앱 비밀번호) |

키워드 탐색을 쓰려면 `config/api-keys.properties.example`을
`config/api-keys.properties`로 복사해 키를 입력합니다.

```powershell
$env:APP_CRYPTO_KEY="생성한 키"
./gradlew.bat bootRun
```

- 서버: `http://localhost:8080`
- DB: H2 파일 DB (`data/`에 저장되어 재시작해도 유지)

## 테스트

```powershell
./gradlew.bat test
```

커버리지 리포트: `build/reports/jacoco/test/html/index.html`
