# Moonseo Bookstore API Handoff

## 1. 현재 붙을 수 있는 API 요약

### 1.1 프론트 실사용 가능
- `POST /api/auth/email-verifications/send`
- `POST /api/auth/email-verifications/confirm`
- `POST /api/auth/signup`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `GET /oauth2/authorization/google`
- `GET /login/oauth2/code/google`
- `GET /api/health`
- `GET /api/users/{userId}/profile`
- `PATCH /api/users/{userId}/profile`

### 1.2 인증/권한 확인용
- `GET /api/admin/auth-check`

### 1.3 로컬 전용 테스트용
- 현재 `main` 기준 확인되지 않음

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

### 2.4 인증/토큰 표기 규칙
- Bearer JWT 사용
- access token은 헤더로 전달한다.
- refresh token은 request body로 전달한다.
- 이 문서에서 **Access Token Header 필요**는 `Authorization: Bearer {accessToken}` 헤더 필요 여부를 뜻한다.
- 이 문서에서 **Refresh Token Body 필요**는 request body에 `refreshToken` 필드가 필요한지를 뜻한다.
- 따라서 `/api/auth/refresh`, `/api/auth/logout`은 **Access Token Header는 불필요**하지만 **Refresh Token Body는 필요**하다.

```http
Authorization: Bearer {accessToken}
```

### 2.5 토큰 사용 규칙
- 보호 API 호출 시: `accessToken` 사용
- 토큰 재발급 시: `refreshToken` 사용
- 로그아웃 시: `refreshToken` 사용
- refresh 성공 시: **기존 refreshToken 폐기 + 새 refreshToken으로 교체**
- logout 성공/실패와 별개로 클라이언트는 저장 중인 access/refresh token을 둘 다 즉시 삭제하는 쪽이 안전하다.

---

## 3. 공통 에러 응답 형식

모든 에러는 아래 형식을 따른다.

```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/auth/login",
    "method": "POST",
    "timestamp": "2026-04-19T12:34:56Z",
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

### 3.1 기본 details 공통 필드
- `requestId`
- `path`
- `method`
- `timestamp`

### 3.2 details.reason / details.errors 규칙
- 비즈니스 에러는 보통 `details.reason`을 사용한다.
- validation 에러는 `details.errors` 배열을 사용한다.
- `details.errors[].reason`은 사용자/개발자가 바로 읽을 수 있는 문장으로 내려온다.
- `details.errors[].rejectedValue`는 상황에 따라 `null`일 수 있다.

### 3.3 validation 에러일 때 추가 필드
`VALIDATION_ERROR`에서는 `details.errors` 배열이 추가된다.

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-19T12:34:56Z",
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

### 3.4 잘못된 JSON 요청 본문 예시
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-19T12:34:56Z",
    "errors": [
      {
        "field": "requestBody",
        "rejectedValue": null,
        "reason": "요청 본문 JSON 형식이 올바르지 않습니다."
      }
    ]
  }
}
```

### 3.5 주요 에러 코드
| code | http status | 의미 |
|---|---:|---|
| `VALIDATION_ERROR` | 400 | 요청 형식/필드 검증 실패 |
| `AUTH_REQUIRED` | 401 | 인증 필요 / 로그인 실패 / 유효하지 않은 리프레시 토큰 |
| `FORBIDDEN` | 403 | 권한 부족 / 비활성 사용자 / 소유권 위반 |
| `NOT_FOUND` | 404 | 대상 없음 |
| `METHOD_NOT_ALLOWED` | 405 | 허용되지 않은 메서드 |
| `CONFLICT` | 409 | 중복 / 개수 제한 / 정책 충돌 |
| `STATE_INVALID` | 409 | 선행 상태 미충족 / 허용되지 않은 workflow 상태 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

- `CONFLICT`는 현재 상태는 정상인데 이번 요청을 허용할 수 없는 경우에 사용한다.
- `STATE_INVALID`는 요청 형식은 유효하지만, 요청을 처리하기 위한 선행 상태가 충족되지 않았거나 저장된 현재 상태가 workflow 불변식에 어긋나 있어 처리할 수 없는 경우에 사용한다.

---

## 4. 프론트 실사용 API

## 4.1 이메일 인증 코드 발송

- **Method**: `POST`
- **Path**: `/api/auth/email-verifications/send`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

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
  "expiresAt": "2026-04-19T12:10:00",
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
  "expiresAt": "2026-04-19T12:10:00",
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
  "expiresAt": "2026-04-19T12:10:00",
  "verifiedAt": "2026-04-19T12:05:00"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- 인증 코드는 응답으로 내려오지 않는다.
- 이미 인증된 이메일에 다시 send를 호출해도 **실패가 아니라 200 응답**이 올 수 있다.
- `resent=true`는 재발송 케이스다.

---

## 4.2 이메일 인증 확인

- **Method**: `POST`
- **Path**: `/api/auth/email-verifications/confirm`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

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
  "confirmedAt": "2026-04-19T12:03:20"
}
```

### Success Response — 같은 코드 재확인
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-04-19T12:03:20"
}
```

### 실패 예시
```json
{
  "code": "STATE_INVALID",
  "message": "상태 전이가 불가능합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/auth/email-verifications/confirm",
    "method": "POST",
    "timestamp": "2026-04-19T12:04:00Z",
    "reason": "인증 번호가 일치하지 않습니다."
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `409 STATE_INVALID`

### 프론트 주의사항
- 같은 코드로 다시 confirm하면 **실패가 아니라 성공 + `alreadyConfirmed=true`** 가 올 수 있다.
- 잘못된 코드 / 만료 / 인증 요청 없음은 현재 `409 STATE_INVALID`로 처리된다.

---

## 4.3 회원가입

- **Method**: `POST`
- **Path**: `/api/auth/signup`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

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
    "path": "/api/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-19T12:08:00Z",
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
    "path": "/api/auth/signup",
    "method": "POST",
    "timestamp": "2026-04-19T12:08:30Z",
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

---

## 4.4 로그인

- **Method**: `POST`
- **Path**: `/api/auth/login`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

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
    "path": "/api/auth/login",
    "method": "POST",
    "timestamp": "2026-04-19T12:12:00Z",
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
    "path": "/api/auth/login",
    "method": "POST",
    "timestamp": "2026-04-19T12:12:30Z",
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
- **소셜 가입 계정은 `/api/auth/login`으로 로그인되지 않는다.**

---

## 4.5 토큰 재발급

- **Method**: `POST`
- **Path**: `/api/auth/refresh`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 필요
- **설명**: body에 리프레시 토큰을 넣어 새 token pair를 받는다.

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
    "path": "/api/auth/refresh",
    "method": "POST",
    "timestamp": "2026-04-19T12:20:00Z",
    "reason": "유효하지 않거나 만료된 리프레시 토큰입니다."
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
- **Path**: `/api/auth/logout`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 필요
- **설명**: body에 리프레시 토큰을 넣어 해당 refresh를 revoke한다.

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
- `401 AUTH_REQUIRED`

### 프론트 주의사항
- 로그아웃 후 기존 refresh token은 재사용 불가
- 로그아웃 요청이 실패해도 클라이언트는 저장된 access/refresh token을 바로 지우는 쪽이 안전하다.

---

## 4.7 Google OAuth2 로그인

현재 Google 소셜 로그인은 **backend 기준으로 구현됨**.  
다만 **프론트 SPA 친화적인 마무리 리다이렉트 구조는 아직 아니다.**

### 4.7.1 OAuth2 시작점
- **Method**: `GET`
- **Path**: `/oauth2/authorization/google`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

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
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요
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
    "timestamp": "2026-04-19T12:30:00Z",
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
    "timestamp": "2026-04-19T12:31:00Z",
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
- 소셜 가입 계정은 `/api/auth/login(email/password)`로 로그인되지 않는다.

---

## 4.8 공개 헬스체크

- **Method**: `GET`
- **Path**: `/api/health`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Success Response
```json
{
  "status": "OK",
  "timestamp": "2026-04-19T12:40:00Z"
}
```

---

## 5. Access Token Header 필요 API

## 5.1 본인 프로필 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/profile`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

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

### 실패 가능성
- 토큰 없음 / 유효하지 않은 토큰 → `401 AUTH_REQUIRED`
- path의 `userId`와 토큰 userId가 다름 → `403 FORBIDDEN`
- user row 없음 → `404 NOT_FOUND`

### 프론트 주의사항
- **이제 단순 owner guard 테스트용이 아니라 실제 프로필 조회 응답을 내려준다.**
- 소셜 가입 계정은 `phone`이 `null`일 수 있다.

---

## 5.2 본인 프로필 수정

- **Method**: `PATCH`
- **Path**: `/api/users/{userId}/profile`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `name` | string | N | 생략 시 유지, `null` 불가, 공백만 입력 불가, max 100 |
| `phone` | string or null | N | 생략 시 유지, `null`이면 clear, 공백만 입력 불가, max 20 |

### 요청 예시 — 이름만 수정
```json
{
  "name": "수정 이름"
}
```

### 요청 예시 — 전화번호 제거
```json
{
  "phone": null
}
```

### Success Response
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "수정 이름",
  "phone": null
}
```

### 실패 예시 — 빈 body
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-19T12:50:00Z",
    "errors": [
      {
        "field": "request",
        "rejectedValue": null,
        "reason": "수정할 필드(name, phone) 중 하나 이상이 필요합니다."
      }
    ]
  }
}
```

### 실패 예시 — 전화번호 공백 입력
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-19T12:51:00Z",
    "errors": [
      {
        "field": "phone",
        "rejectedValue": "   ",
        "reason": "전화번호는 공백을 입력할 수 없습니다."
      }
    ]
  }
}
```

### 실패 가능성
- body 없음 / `{}` / 필드 검증 실패 / 잘못된 JSON → `400 VALIDATION_ERROR`
- 토큰 없음 / 유효하지 않은 토큰 → `401 AUTH_REQUIRED`
- path의 `userId`와 토큰 userId가 다름 → `403 FORBIDDEN`
- user row 없음 → `404 NOT_FOUND`

### 프론트 주의사항
- `name`, `phone` 둘 다 **PATCH semantics**다.
- 필드를 아예 보내지 않으면 기존 값 유지다.
- `phone: null`은 삭제(clear)로 처리된다.
- `name: null`은 허용되지 않는다.
- `name`, `phone` 모두 trim 처리된다.

---

## 5.3 관리자 auth-check

- **Method**: `GET`
- **Path**: `/api/admin/auth-check`
- **Access Token Header**: 필요 (`ADMIN` 권한)
- **Refresh Token Body**: 불필요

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

## 6. 프론트 전달용 핵심 메모

### 6.1 지금 바로 붙을 핵심
- 이메일 인증 발송
- 이메일 인증 확인
- 회원가입
- 로그인
- refresh
- 로그아웃
- Google OAuth2 시작점
- 공개 health
- 본인 프로필 조회/수정

### 6.2 프론트에서 바로 기억할 것
1. signup 전 email verification confirm이 먼저다.
2. login / social login 성공 시 access + refresh 둘 다 받는다.
3. refresh 성공 시 refresh token도 반드시 교체해야 한다.
4. logout은 body에 refresh token을 넣고, 응답과 무관하게 로컬 토큰은 즉시 제거한다.
5. social login callback은 지금 JSON 반환형이라 SPA 연결 마무리가 덜 됐다.
6. profile PATCH는 생략=유지, `phone:null`=삭제, `name:null`=오류다.
7. catalog / cart / order / payment / refund는 이 문서 범위 밖이다.

---

## 7. 빠른 요약 표

| method | path | access token header | refresh token body | 비고 |
|---|---|---|---|---|
| POST | `/api/auth/email-verifications/send` | 불필요 | 불필요 | 이메일 인증 코드 발송 |
| POST | `/api/auth/email-verifications/confirm` | 불필요 | 불필요 | 같은 코드 재확인 성공 가능 |
| POST | `/api/auth/signup` | 불필요 | 불필요 | email confirm 선행 필요 |
| POST | `/api/auth/login` | 불필요 | 불필요 | token pair 반환 |
| POST | `/api/auth/refresh` | 불필요 | 필요 | RTR, 새 refresh로 교체 필요 |
| POST | `/api/auth/logout` | 불필요 | 필요 | 204 No Content |
| GET | `/oauth2/authorization/google` | 불필요 | 불필요 | Google consent로 redirect |
| GET | `/login/oauth2/code/google` | 불필요 | 불필요 | callback, 성공 시 token pair JSON |
| GET | `/api/health` | 불필요 | 불필요 | 공개 health |
| GET | `/api/users/{userId}/profile` | 필요 | 불필요 | 본인 프로필 조회 |
| PATCH | `/api/users/{userId}/profile` | 필요 | 불필요 | 본인 프로필 수정 |
| GET | `/api/admin/auth-check` | 필요 (`ADMIN`) | 불필요 | 관리자 권한 확인 |

---
