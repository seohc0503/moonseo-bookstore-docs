# Moonseo Bookstore API Handoff

## 1. 현재 붙을 수 있는 API 요약

### 1.1 프론트 실사용 가능
- `POST /auth/email-verifications/send`
- `POST /auth/email-verifications/confirm`
- `POST /auth/signup`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`
- `GET /oauth2/authorization/google`
- `GET /login/oauth2/code/google`
- `GET /api/health`
- `GET /api/users/{userId}/profile`
- `PATCH /api/users/{userId}/profile`

### 1.2 인증/권한 확인용
- `GET /api/admin/ping`
- `GET /api/admin/auth-check`

### 1.3 로컬 전용 테스트용
- `GET /api/dev/token?userId={id}&role={USER|ADMIN}`
- `POST /api/dev/errors/validation`
- `GET /api/dev/errors/not-found/{id}`
- `POST /api/dev/errors/state-invalid?current=PAID`

---

## 2. 공통 규칙

### 2.1 Base URL
- local: `http://localhost:8080`

### 2.2 Swagger / OpenAPI
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

### 2.3 Content-Type
요청 body가 있는 API는 기본적으로 아래로 맞춘다.

```http
Content-Type: application/json
```

### 2.4 인증 방식
- Bearer JWT 사용
- access token은 헤더로 전달
- refresh token은 body로 전달

```http
Authorization: Bearer {accessToken}
```

### 2.5 토큰 사용 규칙
- 보호 API 호출 시: `accessToken` 사용
- 토큰 재발급 시: `refreshToken` 사용
- 로그아웃 시: `refreshToken` 사용
- refresh 성공 시: **기존 refreshToken 폐기 + 새 refreshToken으로 교체**
- logout 성공 시: 저장 중인 access/refresh token 둘 다 삭제 권장

---

## 3. 공통 에러 응답 형식

모든 에러는 아래 형식을 따른다.

```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/login",
    "method": "POST",
    "timestamp": "2026-04-15T12:34:56Z",
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

### 3.1 기본 details 공통 필드
- `requestId`
- `path`
- `method`
- `timestamp`

### 3.2 details.reason 규칙
- `details.reason`은 사용자/개발자가 바로 읽을 수 있는 설명문이다.
- `details.reason`에 enum/상수형 문자열을 넣지 않는다.
- 기계식 세부 식별이 필요하면 `details.reasonCode` 같은 별도 필드를 사용한다.
- `VALIDATION_ERROR`의 `details.errors[].reason`도 같은 원칙을 따른다.

### 3.3 validation 에러일 때 추가 필드
`VALIDATION_ERROR`에서는 `details.errors` 배열이 추가될 수 있다.

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-15T12:34:56Z",
    "errors": [
      {
        "field": "email",
        "rejectedValue": "abc",
        "reason": "이메일 형식이 올바르지 않습니다."
      }
    ]
  }
}
```

### 3.4 JSON 본문 파싱 실패
본문 JSON이 깨져 있으면 아래처럼 `VALIDATION_ERROR`가 내려올 수 있다.

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T12:34:56Z",
    "reason": "요청 본문 JSON 형식이 올바르지 않습니다."
  }
}
```

### 3.5 주요 에러 코드
| code | http status | 의미 |
|---|---:|---|
| `VALIDATION_ERROR` | 400 | 요청 형식/필드 검증 실패 |
| `AUTH_REQUIRED` | 401 | 인증 필요 / 로그인 실패 / 유효하지 않은 refresh |
| `FORBIDDEN` | 403 | 권한 부족 / 비활성 사용자 / 소유권 위반 |
| `NOT_FOUND` | 404 | 대상 없음 |
| `METHOD_NOT_ALLOWED` | 405 | 허용되지 않은 메서드 |
| `CONFLICT` | 409 | 중복/상태 충돌 |
| `STATE_INVALID` | 409 | 상태 전이 불가 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

---

## 4. 프론트 실사용 API

## 4.1 이메일 인증 코드 발송

- **Method**: `POST`
- **Path**: `/auth/email-verifications/send`
- **Auth**: 불필요

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `email` | string | Y | 이메일 형식 |

```json
{
  "email": "user@test.com"
}
```

### Success Response — 최초 발송
```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-04-15T12:10:00",
  "verifiedAt": null
}
```

### Success Response — 재발송
```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": true,
  "expiresAt": "2026-04-15T12:10:00",
  "verifiedAt": null
}
```

### Success Response — 이미 인증 완료된 이메일
```json
{
  "email": "user@test.com",
  "sent": false,
  "alreadyVerified": true,
  "resent": false,
  "expiresAt": "2026-04-15T12:10:00",
  "verifiedAt": "2026-04-15T12:05:00"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- 인증 코드는 응답으로 내려오지 않는다.
- 이미 인증된 이메일에 다시 send를 호출해도 **실패가 아니라 200 응답**이 올 수 있다.
- `resent=true`는 재발송 케이스다.
- `alreadyVerified=true`일 때도 `expiresAt`이 null이라고 가정하지 않는 쪽이 안전하다.

---

## 4.2 이메일 인증 확인

- **Method**: `POST`
- **Path**: `/auth/email-verifications/confirm`
- **Auth**: 불필요

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `email` | string | Y | 이메일 형식 |
| `code` | string | Y | 6자리 숫자 문자열 |

```json
{
  "email": "user@test.com",
  "code": "123456"
}
```

### Success Response — 최초 확인 성공
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": false,
  "confirmedAt": "2026-04-15T12:03:20"
}
```

### Success Response — 같은 코드 재확인
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-04-15T12:03:20"
}
```

### 실패 예시
```json
{
  "code": "STATE_INVALID",
  "message": "상태 전이가 불가능합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/email-verifications/confirm",
    "method": "POST",
    "timestamp": "2026-04-15T12:04:00Z",
    "reason": "인증 번호가 일치하지 않습니다."
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `409 STATE_INVALID`

### 프론트 주의사항
- 같은 코드로 다시 confirm하면 **실패가 아니라 성공 + `alreadyConfirmed=true`** 가 올 수 있다.
- 잘못된 코드 / 만료 / 인증 요청 없음은 현재 `409 STATE_INVALID`로 처리될 수 있다.

---

## 4.3 회원가입

- **Method**: `POST`
- **Path**: `/auth/signup`
- **Auth**: 불필요

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `email` | string | Y | 이메일 형식, max 255 |
| `password` | string | Y | 8~100자 |
| `name` | string | Y | max 100 |
| `phone` | string | N | max 20 |

```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

### 최소 요청 예시
```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동"
}
```

### Success Response
- HTTP `201 Created`

```json
{
  "userId": 1
}
```

### 실패 예시 — 이메일 인증 미완료
```json
{
  "code": "STATE_INVALID",
  "message": "상태 전이가 불가능합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-15T12:08:00Z",
    "reason": "인증이 완료되지 않았습니다.",
    "email": "user@test.com"
  }
}
```

### 실패 예시 — 중복 이메일
```json
{
  "code": "CONFLICT",
  "message": "요청이 현재 상태와 충돌합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-15T12:08:30Z",
    "reason": "이미 가입된 이메일입니다.",
    "email": "user@test.com"
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `409 STATE_INVALID`
- `409 CONFLICT`

### 프론트 주의사항
- signup 전에 email verification confirm이 완료돼 있어야 한다.
- `phone`은 선택값이다.
- signup 응답에는 user profile이나 role 정보가 없다.
- signup 성공만으로 access/refresh token이 발급되지는 않는다.

---

## 4.4 로그인

- **Method**: `POST`
- **Path**: `/auth/login`
- **Auth**: 불필요

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `email` | string | Y | 이메일 형식, max 255 |
| `password` | string | Y | 8~100자 |

```json
{
  "email": "user@test.com",
  "password": "Password123!"
}
```

### Success Response
```json
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token"
}
```

### 실패 예시 — 이메일/비밀번호 불일치
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/login",
    "method": "POST",
    "timestamp": "2026-04-15T12:12:00Z",
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

### 실패 예시 — 비활성/탈퇴 사용자
```json
{
  "code": "FORBIDDEN",
  "message": "권한이 없습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/login",
    "method": "POST",
    "timestamp": "2026-04-15T12:12:30Z",
    "reason": "탈퇴 또는 비활성 상태의 사용자입니다.",
    "email": "user@test.com"
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`

### 프론트 주의사항
- 로그인 성공 시 `accessToken`, `refreshToken` 둘 다 저장해야 한다.
- 보호 API 호출은 `Authorization: Bearer {accessToken}` 헤더 사용.
- 응답에 사용자 상세 정보는 포함되지 않는다.
- **소셜 가입 계정은 `/auth/login`으로 로그인되지 않는다.**

---

## 4.5 토큰 재발급

- **Method**: `POST`
- **Path**: `/auth/refresh`
- **Auth**: 불필요
- **설명**: body에 refresh token을 넣어 새 token pair를 받는다.

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `refreshToken` | string | Y | 빈 문자열 불가 |

```json
{
  "refreshToken": "jwt-refresh-token"
}
```

### Success Response
```json
{
  "accessToken": "new-jwt-access-token",
  "refreshToken": "new-jwt-refresh-token"
}
```

### 실패 예시
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/refresh",
    "method": "POST",
    "timestamp": "2026-04-15T12:20:00Z",
    "reason": "유효하지 않거나 만료된 refresh token입니다."
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`

### 프론트 주의사항
- refresh 성공 시 **반드시 새 refreshToken으로 교체**해야 한다.
- 이전 refreshToken 재사용은 실패한다.
- accessToken만 교체하고 refreshToken을 그대로 두면 다음 흐름에서 깨질 수 있다.

---

## 4.6 로그아웃

- **Method**: `POST`
- **Path**: `/auth/logout`
- **Auth**: 불필요
- **설명**: body에 refresh token을 넣어 해당 refresh를 revoke한다.

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `refreshToken` | string | Y | 빈 문자열 불가 |

```json
{
  "refreshToken": "jwt-refresh-token"
}
```

### Success Response
- HTTP `204 No Content`
- body 없음

### 실패 가능성
- `400 VALIDATION_ERROR`
- 내부 정책에 따라 유효하지 않은 토큰은 비정상 종료될 수 있으므로, 프론트는 **로그아웃 성공/실패와 별개로 로컬 토큰은 즉시 제거**하는 쪽이 안전하다.

### 프론트 주의사항
- 로그아웃 후 기존 refresh token은 재사용 불가
- access token 즉시 blacklist 방식은 아니다
- 클라이언트에서 저장된 access/refresh token 둘 다 제거 권장

---

## 4.7 Google OAuth2 로그인

현재 Google 소셜 로그인은 **backend 기준으로는 구현됨**.  
다만 **프론트 SPA 친화적인 마무리 리다이렉트 구조는 아직 아니다.**

### 4.7.1 OAuth2 시작점
- **Method**: `GET`
- **Path**: `/oauth2/authorization/google`
- **Auth**: 불필요

### 동작
브라우저가 이 URL로 이동하면 Google consent 화면으로 redirect 된다.

### 응답
- HTTP `302` redirect

### 프론트 사용 방식
- axios/fetch보다 **브라우저 redirect**로 여는 쪽이 맞다.
- 예: 로그인 버튼 클릭 시 `window.location.href = "{BASE_URL}/oauth2/authorization/google"`

---

### 4.7.2 Google callback
- **Method**: `GET`
- **Path**: `/login/oauth2/code/google`
- **Auth**: 불필요
- **설명**: Google 인증이 끝난 뒤 provider가 호출하는 backend callback

### Success Response
```json
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token"
}
```

### 실패 예시 — provider 인증 실패
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/login/oauth2/code/google",
    "method": "GET",
    "timestamp": "2026-04-15T12:30:00Z",
    "reason": "Google OAuth2 인증에 실패했습니다.",
    "oauth2ErrorCode": "access_denied",
    "oauth2Message": "access denied by provider"
  }
}
```

### 실패 예시 — 같은 이메일의 일반 가입 계정 존재
```json
{
  "code": "CONFLICT",
  "message": "요청이 현재 상태와 충돌합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/login/oauth2/code/google",
    "method": "GET",
    "timestamp": "2026-04-15T12:31:00Z",
    "reason": "이미 가입된 이메일입니다.",
    "email": "user@test.com"
  }
}
```

### 프론트 주의사항
- callback URL은 **프론트가 직접 호출하는 API가 아니라 provider가 호출하는 경로**다.
- 현재 구현은 callback 성공 시 **프론트 페이지로 다시 redirect하지 않고, token pair JSON을 바로 응답 본문으로 반환**한다.
- 즉, backend social auth는 구현됐지만, **SPA에서 자연스럽게 토큰을 넘겨받는 UX 브리지(postMessage / 프론트 redirect / httpOnly cookie 등)는 아직 미완성**이다.
- 같은 Google 계정으로 재로그인하면 기존 user를 재사용하고 새 token pair를 발급한다.
- 소셜 가입 계정은 `/auth/login(email/password)`로 로그인되지 않는다.

---

## 5. 보호 API / 인증·권한 확인용 API

이 섹션은 실제 화면 기능 API와, JWT / 권한 처리 확인용 API를 같이 적는다.

## 5.1 공개 헬스체크

- **Method**: `GET`
- **Path**: `/api/health`
- **Auth**: 불필요

### Success Response
```json
{
  "status": "OK",
  "timestamp": "2026-04-15T12:40:00Z"
}
```

---

## 5.2 내 프로필 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/profile`
- **Auth**: 필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

### Success Response — phone이 없는 경우
```json
{
  "userId": 2,
  "email": "social-user@test.com",
  "name": "소셜 유저",
  "phone": null
}
```

### 실패 예시 — 토큰 없음/무효
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "GET",
    "timestamp": "2026-04-15T12:41:00Z",
    "reason": "인증 정보가 없거나 유효하지 않습니다."
  }
}
```

### 실패 예시 — 타인 프로필 접근
```json
{
  "code": "FORBIDDEN",
  "message": "권한이 없습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/2/profile",
    "method": "GET",
    "timestamp": "2026-04-15T12:41:30Z",
    "reason": "본인 프로필만 조회하거나 수정할 수 있습니다.",
    "principalUserId": 1,
    "pathUserId": 2
  }
}
```

### 실패 가능성
- 토큰 없음 / 만료 → `401 AUTH_REQUIRED`
- path의 `userId`와 토큰 userId가 다름 → `403 FORBIDDEN`
- 본인 토큰이지만 user row가 사라짐 → `404 NOT_FOUND`

### 프론트 주의사항
- 이 API는 더 이상 owner guard 테스트용 stub이 아니라 **실제 프로필 조회 API**다.
- `phone`은 null일 수 있다.
- path의 `userId`는 access token의 userId와 같아야 한다.

---

## 5.3 내 프로필 수정

- **Method**: `PATCH`
- **Path**: `/api/users/{userId}/profile`
- **Auth**: 필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `name` | string | N | 문자열, trim 후 공백 불가, max 100 |
| `phone` | string \| null | N | 문자열 또는 null, 문자열이면 trim 후 공백 불가, max 20 |

### 요청 예시 — 이름만 수정
```json
{
  "name": "수정 이름"
}
```

### 요청 예시 — 전화번호 clear
```json
{
  "phone": null
}
```

### 요청 예시 — 이름 + 전화번호 동시 수정
```json
{
  "name": "수정 이름",
  "phone": "010-2222-3333"
}
```

### Success Response
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "수정 이름",
  "phone": "010-1111-2222"
}
```

### Success Response — 전화번호 clear 후
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "연락처 보유 유저",
  "phone": null
}
```

### 실패 예시 — 빈 body 또는 수정 필드 없음
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T12:45:00Z",
    "reason": "수정할 프로필 정보를 입력해 주세요.",
    "allowedFields": ["name", "phone"]
  }
}
```

### 실패 예시 — 잘못된 필드 값
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T12:45:30Z",
    "field": "phone",
    "reason": "전화번호는 빈칸만 입력할 수 없습니다."
  }
}
```

### 실패 가능성
- 본문 없음 / 수정 가능한 필드 없음 → `400 VALIDATION_ERROR`
- `name: null` / `name: ""` / `name` 길이 초과 → `400 VALIDATION_ERROR`
- `phone: ""` / `phone` 길이 초과 / 문자열 아님 → `400 VALIDATION_ERROR`
- 토큰 없음 / 만료 → `401 AUTH_REQUIRED`
- path의 `userId`와 토큰 userId가 다름 → `403 FORBIDDEN`
- 본인 토큰이지만 user row가 사라짐 → `404 NOT_FOUND`

### 프론트 주의사항
- **필드 생략과 null이 다르다.**
- `name` 생략 → 기존값 유지
- `phone` 생략 → 기존값 유지
- `phone: null` → 전화번호 clear
- `name: null`은 허용하지 않는다.
- `name`, `phone`에 빈 문자열만 보내는 것도 허용하지 않는다.
- 성공 응답은 수정 후 최신 프로필 전체 스냅샷이다.

---

## 5.4 관리자 ping

- **Method**: `GET`
- **Path**: `/api/admin/ping`
- **Auth**: `ADMIN` 필요

### Success Response
```text
admin-pong
```

### 실패 가능성
- 토큰 없음 → `401 AUTH_REQUIRED`
- USER 토큰 → `403 FORBIDDEN`

---

## 5.5 관리자 auth-check

- **Method**: `GET`
- **Path**: `/api/admin/auth-check`
- **Auth**: `ADMIN` 필요

### Success Response
```json
{
  "ok": true,
  "scope": "admin"
}
```

### 실패 가능성
- 토큰 없음 → `401 AUTH_REQUIRED`
- USER 토큰 → `403 FORBIDDEN`

---

## 6. 로컬 전용 API

이 섹션은 **로컬 개발/테스트용**이다.  
프론트 실사용 API로 쓰지 않는 쪽이 맞다.

또한 이 API들은 controller에 `local` profile 제한이 걸려 있으므로,  
local이 아니면 security에서 permitAll이어도 실제로는 **404**가 날 수 있다.

## 6.1 로컬 전용 dev 토큰 발급

- **Method**: `GET`
- **Path**: `/api/dev/token?userId=1&role=USER`
- **Auth**: 불필요
- **Profile**: local 전용

### Query Parameter
| field | type | required | example |
|---|---|---|---|
| `userId` | number | Y | `1` |
| `role` | string | Y | `USER`, `ADMIN` |

### Success Response
```text
jwt-access-token
```

### 용도
- 로컬에서 빠르게 access token 생성

### 주의사항
- refresh token은 발급하지 않는다.
- 프론트 실서비스 흐름 검증용이 아니라 테스트 편의용이다.

---

## 6.2 validation 에러 재현용 API

- **Method**: `POST`
- **Path**: `/api/dev/errors/validation`
- **Auth**: 불필요
- **Profile**: local 전용

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `email` | string | Y | 이메일 형식 |
| `name` | string | Y | 빈 값 불가 |

```json
{
  "email": "user@test.com",
  "name": "테스트"
}
```

### Success Response
```json
{
  "ok": true
}
```

### 용도
- 공통 validation 에러 포맷 확인
- 프론트 form 에러 처리 확인

---

## 6.3 404 에러 재현용 API

- **Method**: `GET`
- **Path**: `/api/dev/errors/not-found/{id}`
- **Auth**: 불필요
- **Profile**: local 전용

### 용도
- 공통 `NOT_FOUND` 응답 포맷 확인

---

## 6.4 409 STATE_INVALID 재현용 API

- **Method**: `POST`
- **Path**: `/api/dev/errors/state-invalid`
- **Auth**: 불필요
- **Profile**: local 전용

### Query Parameter
| field | type | required | default |
|---|---|---|---|
| `current` | string | N | `PAID` |

예시:
```http
POST /api/dev/errors/state-invalid?current=PAID
```

### 용도
- 공통 `STATE_INVALID` 응답 포맷 확인

---

## 7. 프론트 전달용 핵심 메모

### 8.1 지금 바로 붙을 핵심
- 이메일 인증 발송
- 이메일 인증 확인
- 회원가입
- 로그인
- refresh
- 로그아웃
- Google OAuth2 시작점
- health
- 내 프로필 조회
- 내 프로필 수정

### 7.2 프론트에서 바로 기억할 것
1. signup 전 email verification confirm이 먼저다.
2. login / social login 성공 시 access + refresh 둘 다 받는다.
3. refresh 성공 시 refresh token도 반드시 교체해야 한다.
4. logout은 body에 refresh token을 넣는다.
5. social login callback은 지금 JSON 반환형이라 SPA 연결 마무리가 덜 됐다.
6. profile patch는 생략과 null이 다르다.
7. `PATCH /api/users/{userId}/profile`에서 `phone: null`은 clear고, `name: null`은 에러다.
8. profile path의 `userId`는 token userId와 같아야 한다.
9. catalog / cart / order / payment / refund는 이 문서 범위 밖이다.

---

## 8. 빠른 요약 표

| method | path | auth | 비고 |
|---|---|---|---|
| POST | `/auth/email-verifications/send` | 없음 | 이메일 인증 코드 발송 |
| POST | `/auth/email-verifications/confirm` | 없음 | 같은 코드 재확인 성공 가능 |
| POST | `/auth/signup` | 없음 | email confirm 선행 필요 |
| POST | `/auth/login` | 없음 | token pair 반환 |
| POST | `/auth/refresh` | 없음 | RTR, 새 refresh로 교체 필요 |
| POST | `/auth/logout` | 없음 | 204 No Content |
| GET | `/oauth2/authorization/google` | 없음 | Google consent로 redirect |
| GET | `/login/oauth2/code/google` | 없음 | callback, 성공 시 token pair JSON |
| GET | `/api/health` | 없음 | 공개 health |
| GET | `/api/users/{userId}/profile` | accessToken | 실제 내 프로필 조회 |
| PATCH | `/api/users/{userId}/profile` | accessToken | `name/phone` 수정, `phone:null` clear |
| GET | `/api/admin/ping` | ADMIN | 관리자 권한 테스트 |
| GET | `/api/admin/auth-check` | ADMIN | 관리자 권한 테스트 |
| GET | `/api/dev/token` | 없음 | local 전용 |
| POST | `/api/dev/errors/validation` | 없음 | local 전용 |
| GET | `/api/dev/errors/not-found/{id}` | 없음 | local 전용 |
| POST | `/api/dev/errors/state-invalid` | 없음 | local 전용 |

---
