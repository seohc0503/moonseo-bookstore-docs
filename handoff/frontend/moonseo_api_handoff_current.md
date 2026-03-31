# Moonseo Bookstore API Handoff (current implementation)


## 1. 공통 규칙

### Base URL
- local: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

### Auth
- Bearer JWT 사용
- 헤더:
  - `Authorization: Bearer {accessToken}`

### 공통 에러 응답 형식
모든 에러는 아래 구조를 따른다.

```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/auth/login",
    "method": "POST",
    "timestamp": "2026-03-17T12:34:56Z",
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

### 주요 에러 코드
- `VALIDATION_ERROR` → 400
- `AUTH_REQUIRED` → 401
- `FORBIDDEN` → 403
- `NOT_FOUND` → 404
- `METHOD_NOT_ALLOWED` → 405
- `CONFLICT` → 409
- `STATE_INVALID` → 409
- `INTERNAL_ERROR` → 500

---

## 2. 프론트 실사용 API

## 2.1 이메일 인증 코드 발송
- **POST** `/auth/email-verifications/send`
- auth: 불필요

### Request
```json
{
  "email": "user@test.com"
}
```

### Success Response
```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-03-17T21:10:00",
  "verifiedAt": null
}
```

### 의미
- `sent=true, resent=false` → 최초 발송
- `sent=true, resent=true` → 재발송
- `sent=false, alreadyVerified=true` → 이미 인증 완료된 이메일

### 프론트 주의사항
- `debugCode` 같은 인증 코드는 응답으로 내려오지 않는다.
- 인증 완료된 이메일에 다시 send 해도 200으로 응답할 수 있다.

---

## 2.2 이메일 인증 확인
- **POST** `/auth/email-verifications/confirm`
- auth: 불필요

### Request
```json
{
  "email": "user@test.com",
  "code": "123456"
}
```

### Success Response
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": false,
  "confirmedAt": "2026-03-17T21:03:20"
}
```

### 재확인(idempotent) 성공 Response 예시
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-03-17T21:03:20"
}
```

### 실패 예시
```json
{
  "code": "STATE_INVALID",
  "message": "상태 전이가 불가능합니다.",
  "details": {
    "reason": "인증 번호가 일치하지 않습니다."
  }
}
```

### 프론트 주의사항
- 같은 코드로 재확인하면 성공 응답이 올 수 있다.
- 잘못된 코드 / 만료 / 인증 요청 없음은 409(`STATE_INVALID`)로 내려올 수 있다.

---

## 2.3 회원가입
- **POST** `/auth/signup`
- auth: 불필요

### Request
```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동"
}
```
- `phone`은 선택값이다. 보내지 않아도 signup 가능하다.
- 배송 연락처는 주소 생성/주문 시점에 별도로 입력한다.

### Success Response
- HTTP 201
```json
{
  "userId": 1
}
```

### 실패 예시
```json
{
  "code": "STATE_INVALID",
  "message": "상태 전이가 불가능합니다.",
  "details": {
    "reason": "인증이 완료되지 않았습니다.",
    "email": "user@test.com"
  }
}
```

또는

```json
{
  "code": "CONFLICT",
  "message": "요청이 현재 상태와 충돌합니다.",
  "details": {
    "reason": "이미 가입된 이메일입니다.",
    "email": "user@test.com"
  }
}
```

### 프론트 주의사항
- 회원가입 전에 이메일 인증이 완료되어 있어야 한다.
- 중복 이메일은 409이다.

---

## 2.4 로그인
- **POST** `/auth/login`
- auth: 불필요

### Request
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

### 실패 예시
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

또는

```json
{
  "code": "FORBIDDEN",
  "message": "권한이 없습니다.",
  "details": {
    "reason": "탈퇴 또는 비활성 상태의 사용자입니다."
  }
}
```

### 프론트 주의사항
- 로그인 성공 시 `accessToken`, `refreshToken`을 모두 받는다.
- 보호 API는 `Authorization: Bearer {accessToken}` 헤더 필요.
- 현재 응답에 user profile 정보는 포함되지 않는다.

---

## 2.5 토큰 재발급
- **POST** `/auth/refresh`
- auth: 불필요
- body 안에 refresh token 전달

### Request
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
    "reason": "유효하지 않거나 만료된 refresh token입니다."
  }
}
```

### 프론트 주의사항
- refresh 성공 시 **새 refreshToken으로 교체**해야 한다.
- 이전 refreshToken을 다시 쓰면 실패한다(RTR).

---

## 2.6 로그아웃
- **POST** `/auth/logout`
- auth: 불필요
- body 안에 refresh token 전달

### Request
```json
{
  "refreshToken": "jwt-refresh-token"
}
```

### Success Response
- HTTP 204 No Content
- body 없음

### 프론트 주의사항
- 로그아웃 후 기존 refresh token은 재사용 불가
- access token 즉시 blacklist 방식은 아님
- 클라이언트에서는 저장된 access/refresh token을 같이 제거하는 쪽이 안전하다

---

## 3. 보호 API / 권한 테스트용 API

이 섹션은 **프론트 일반 화면 개발용 핵심 API는 아니지만**, 인증/권한 체크 확인에 쓸 수 있다.

## 3.1 공개 헬스체크
- **GET** `/api/health`
- auth: 불필요

### Success Response
```json
{
  "status": "OK",
  "timestamp": "2026-03-17T21:00:00Z"
}
```

---

## 3.2 공개 ping
- **GET** `/api/ping`
- auth: 불필요

### Success Response
```text
pong
```

---

## 3.3 인증 필요 ping
- **GET** `/api/ping-auth`
- auth: 필요

### Success Response
```text
pong-auth
```

### 실패
- 토큰 없으면 401

---

## 3.4 본인 프로필 가드 테스트
- **GET** `/api/users/{userId}/profile`
- auth: 필요

### Success Response
```json
{
  "userId": 1,
  "ok": true
}
```

### 실패
- 토큰의 userId와 path userId가 다르면 403

### 프론트 주의사항
- 현재는 실제 프로필 조회 API라기보다 **권한 가드 테스트용 엔드포인트**에 가깝다.

---

## 3.5 관리자 ping
- **GET** `/api/admin/ping`
- auth: ADMIN 필요

### Success Response
```text
admin-pong
```

### 실패
- USER 토큰 → 403
- 토큰 없음 → 401

---

## 3.6 관리자 auth-check
- **GET** `/api/admin/auth-check`
- auth: ADMIN 필요

### Success Response
```json
{
  "ok": true,
  "scope": "admin"
}
```

### 실패
- USER 토큰 → 403
- 토큰 없음 → 401

---

## 4. 개발/로컬 전용 API (프론트 실사용 비권장)

## 4.1 로컬 전용 dev 토큰 발급
- **GET** `/api/dev/token?userId=1&role=USER`
- auth: 불필요
- local profile 전용

### Success Response
```text
jwt-access-token
```

### 용도
- 로컬에서 빠르게 토큰 만들기

### 주의사항
- 프론트 팀 실사용 API로 쓰지 않는 것을 권장

---

## 4.2 에러 재현용 API
- **POST** `/api/dev/errors/validation`
- **GET** `/api/dev/errors/not-found/{id}`
- **POST** `/api/dev/errors/state-invalid`

### 용도
- 공통 에러 응답 포맷 확인
- 프론트 에러 처리 UI 테스트

### 주의사항
- 실제 비즈니스 API가 아니라 데모/테스트용

---

## 5. 프론트 팀원에게 전달할 때 핵심 주의사항

1. 지금 실제로 프론트가 바로 붙을 핵심은 아래 5개다.
   - `POST /auth/email-verifications/send`
   - `POST /auth/email-verifications/confirm`
   - `POST /auth/signup`
   - `POST /auth/login`
   - `POST /auth/refresh`
   - `POST /auth/logout`

2. 보호 API 테스트할 때는 access token을 Bearer 헤더로 넣으면 된다.

3. 공통 에러 응답은 항상 `{ code, message, details }` 형식이다.

4. `refresh` 성공 시 refresh token도 교체해야 한다.
   - 이전 refresh token 재사용은 실패한다.

5. `/api/dev/**`, `/api/users/{userId}/profile`, `/api/admin/**` 일부는 현재 실서비스 화면 API라기보다 테스트/권한 검증 성격이 강하다.

## 6. 프론트 전달용 짧은 메모 버전

- 이메일 인증 발송: `POST /auth/email-verifications/send`
- 이메일 인증 확인: `POST /auth/email-verifications/confirm`
- 회원가입: `POST /auth/signup`
- 로그인: `POST /auth/login`
- 토큰 재발급: `POST /auth/refresh`
- 로그아웃: `POST /auth/logout`

공통 규칙:
- baseUrl: `http://localhost:8080`
- auth: `Authorization: Bearer {accessToken}`
- 공통 에러 형식:
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {}
}
```

주의사항:
- signup 전 email verification confirm 완료 필요
- refresh 성공 시 새 refreshToken으로 교체 필요
- `/api/dev/**` 는 로컬 테스트용
- `/api/admin/**` 는 관리자 권한 확인용
