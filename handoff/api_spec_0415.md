
# Moonseo Bookstore API 명세
프론트엔드 handoff용 / 현재 구현 기준 / S07 반영 최신판

---

## 공통 규칙

### 1) Content-Type
- JSON 요청 본문이 있는 API는 `Content-Type: application/json`

### 2) 인증 방식
보호 API는 access token을 Bearer로 보낸다.

```http
Authorization: Bearer {accessToken}
```

### 3) 토큰 전달 방식
현재 구현은 **쿠키 기반이 아니라 JSON body로 token pair를 반환**한다.

```json
{
  "accessToken": "....",
  "refreshToken": "...."
}
```

### 4) 공통 에러 응답 형식

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T11:22:33Z",
    "reason": "수정할 프로필 정보를 입력해 주세요."
  }
}
```

`details`는 상황에 따라 아래가 추가될 수 있다.

- `field`
- `errors`
- `email`
- `userId`
- `principalUserId`
- `pathUserId`
- `allowedFields`
- `oauth2ErrorCode`
- `oauth2Message`

### 5) 자주 나오는 에러 코드
- `VALIDATION_ERROR` → 400
- `AUTH_REQUIRED` → 401
- `FORBIDDEN` → 403
- `NOT_FOUND` → 404
- `METHOD_NOT_ALLOWED` → 405
- `CONFLICT` → 409
- `STATE_INVALID` → 409
- `INTERNAL_ERROR` → 500

---

## 엔드포인트 요약

| 구분 | Method | Path | 인증 |
|---|---|---|---|
| 이메일 인증코드 발송 | POST | `/auth/email-verifications/send` | 불필요 |
| 이메일 인증코드 확인 | POST | `/auth/email-verifications/confirm` | 불필요 |
| 일반 회원가입 | POST | `/auth/signup` | 불필요 |
| 일반 로그인 | POST | `/auth/login` | 불필요 |
| 토큰 재발급 | POST | `/auth/refresh` | 불필요 |
| 로그아웃 | POST | `/auth/logout` | 불필요 |
| Google OAuth2 시작 | GET | `/oauth2/authorization/google` | 불필요 |
| 내 프로필 조회 | GET | `/api/users/{userId}/profile` | 필요 |
| 내 프로필 수정 | PATCH | `/api/users/{userId}/profile` | 필요 |

---

# 1. 이메일 인증

## 1-1. 인증코드 발송
`POST /auth/email-verifications/send`

### Request
```json
{
  "email": "user@test.com"
}
```

### Request field
| field | type | required | note |
|---|---|---|---|
| email | string | Y | 이메일 형식 필요 |

### Success 200
```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-04-15T20:10:00",
  "verifiedAt": null
}
```

### 응답 의미
| 상황 | sent | alreadyVerified | resent | note |
|---|---:|---:|---:|---|
| 최초 발송 | true | false | false | 새 코드 발급 |
| 만료 전 재발송 | true | false | true | **동일 코드 유지** |
| 만료 후 재발송 | true | false | true | 새 코드 재발급 |
| 이미 인증 완료 | false | true | false | 메일 재발송 안 함 |

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - 이메일 누락
  - 이메일 형식 아님

---

## 1-2. 인증코드 확인
`POST /auth/email-verifications/confirm`

### Request
```json
{
  "email": "user@test.com",
  "code": "123456"
}
```

### Request field
| field | type | required | note |
|---|---|---|---|
| email | string | Y | 이메일 형식 필요 |
| code | string | Y | 6자리 숫자 문자열 |

### Success 200
정상 확인:

```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": false,
  "confirmedAt": "2026-04-15T20:03:00"
}
```

이미 같은 코드로 인증 완료된 상태에서 다시 호출:

```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-04-15T20:03:00"
}
```

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - email/code 누락
  - code가 6자리 숫자 아님
- 409 `STATE_INVALID`
  - 인증 요청 내역 없음
  - 인증 유효시간 만료
  - 인증 번호 불일치
  - 이미 인증 완료된 내역인데 다른 코드로 재시도

---

# 2. 일반 회원가입 / 로그인 / 토큰

## 2-1. 회원가입
`POST /auth/signup`

### 선행 조건
**이메일 인증 confirm이 끝난 상태여야 한다.**
confirm 없이 바로 signup 하면 409로 막힌다.

### Request
```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

### Request field
| field | type | required | note |
|---|---|---|---|
| email | string | Y | 이메일 형식, max 255 |
| password | string | Y | 8~100 |
| name | string | Y | max 100 |
| phone | string | N | max 20, 생략 가능 |

### Success 201
```json
{
  "userId": 1
}
```

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - 형식/길이 검증 실패
- 409 `STATE_INVALID`
  - 이메일 인증 confirm 선행 안 됨
- 409 `CONFLICT`
  - 이미 가입된 이메일

### 비고
- 가입 성공 시 사용자 상태는 `ACTIVE`
- 역할은 `USER`
- phone 생략 시 `null`

---

## 2-2. 로그인
`POST /auth/login`

### Request
```json
{
  "email": "user@test.com",
  "password": "Password123!"
}
```

### Success 200
```json
{
  "accessToken": "....",
  "refreshToken": "...."
}
```

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - 필드 누락 / 형식 오류
- 401 `AUTH_REQUIRED`
  - 이메일 또는 비밀번호 불일치
  - **소셜 전용 계정으로 일반 로그인 시도**
- 403 `FORBIDDEN`
  - 탈퇴/비활성 사용자

---

## 2-3. 토큰 재발급
`POST /auth/refresh`

### Request
```json
{
  "refreshToken": "...."
}
```

### Success 200
```json
{
  "accessToken": "....",
  "refreshToken": "...."
}
```

### 동작 규칙
- refresh 성공 시 **기존 refresh token은 revoke**
- 새 token pair 발급
- 이전 refresh token 재사용 시 401

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - refreshToken 누락
- 401 `AUTH_REQUIRED`
  - 유효하지 않거나 만료된 refresh token
- 403 `FORBIDDEN`
  - 탈퇴/비활성 사용자

---

## 2-4. 로그아웃
`POST /auth/logout`

### Request
```json
{
  "refreshToken": "...."
}
```

### Success 204
응답 본문 없음.

### 비고
- 전달한 refresh token 기준으로 revoke 처리

### 주요 실패 케이스
- 400 `VALIDATION_ERROR`
  - refreshToken 누락
- 401 `AUTH_REQUIRED`
  - refresh token이 아예 유효하지 않거나 만료됨

---

# 3. Google 소셜 로그인

## 3-1. OAuth2 시작
`GET /oauth2/authorization/google`

### 동작
- Google consent 화면으로 redirect 된다.
- 이 API는 JSON API가 아니라 **브라우저 리다이렉트 시작점**이다.

### Success
- 302/3xx redirect

---

## 3-2. Google callback
`GET /login/oauth2/code/google`

이 경로는 백엔드가 Google callback으로 직접 처리한다.
프론트가 보통 직접 때리는 API라기보다 **OAuth2 완료 후 도착하는 콜백 경로**다.

### 성공 시 응답
백엔드는 success 후 **프론트 redirect를 하지 않고 JSON token pair를 바로 응답**한다.

```json
{
  "accessToken": "....",
  "refreshToken": "...."
}
```

### 현재 구현 기준 중요 포인트
- 최초 Google 로그인 시
  - social user 생성
  - 상태 `ACTIVE`
  - 역할 `USER`
  - `phone = null`
- 같은 Google 계정으로 재로그인하면
  - 기존 user 재사용
  - user/user_social row 중복 생성 안 함
  - active refresh token 1개만 유지
- **이미 같은 이메일의 일반 가입 계정이 있으면 409 `CONFLICT`**
- OAuth2 자체 실패 시 401 `AUTH_REQUIRED`

### 실패 예시
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/login/oauth2/code/google",
    "method": "GET",
    "timestamp": "2026-04-15T11:22:33Z",
    "reason": "Google OAuth2 인증에 실패했습니다.",
    "oauth2ErrorCode": "access_denied",
    "oauth2Message": "access denied by provider"
  }
}
```

### 프론트 참고
현재 구현은 callback 성공 시 FE용 별도 redirect URL로 넘기지 않는다.
즉, **브라우저를 바로 `/oauth2/authorization/google`로 보내면 최종 callback 응답이 JSON으로 끝난다.**
이 점은 프론트 UX 설계 시 반드시 감안해야 한다.

---

# 4. 사용자 프로필 (S07)

## 4-1. 내 프로필 조회
`GET /api/users/{userId}/profile`

### 인증
필수

```http
Authorization: Bearer {accessToken}
```

### 권한 규칙
- **path의 `{userId}` 와 토큰의 userId가 같아야 한다.**
- 본인 프로필만 조회 가능

### Success 200
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

### 응답 field
| field | type | note |
|---|---|---|
| userId | number | 사용자 ID |
| email | string | 이메일 |
| name | string | 이름 |
| phone | string \| null | 전화번호. 소셜 가입 유저는 null 가능 |

### 주요 실패 케이스
- 401 `AUTH_REQUIRED`
  - 토큰 없음
  - 토큰 무효
- 403 `FORBIDDEN`
  - 다른 userId 접근
- 404 `NOT_FOUND`
  - 토큰 user는 맞지만 DB row 없음

### 403 예시
```json
{
  "code": "FORBIDDEN",
  "message": "권한이 없습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/2/profile",
    "method": "GET",
    "timestamp": "2026-04-15T11:22:33Z",
    "reason": "본인 프로필만 조회하거나 수정할 수 있습니다.",
    "principalUserId": 1,
    "pathUserId": 2
  }
}
```

---

## 4-2. 내 프로필 수정
`PATCH /api/users/{userId}/profile`

### 인증
필수

```http
Authorization: Bearer {accessToken}
```

### 권한 규칙
- **path의 `{userId}` 와 토큰의 userId가 같아야 한다.**
- 본인 프로필만 수정 가능

### Request
수정 가능한 필드는 `name`, `phone`만 있다.

```json
{
  "name": "수정 이름",
  "phone": "010-2222-3333"
}
```

### Request field
| field | type | required | note |
|---|---|---|---|
| name | string | N | 보내면 수정, 생략하면 유지 |
| phone | string \| null | N | 보내면 수정, 생략하면 유지, `null`이면 clear |

### 성공 200
```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "수정 이름",
  "phone": "010-2222-3333"
}
```

### PATCH 규칙
| 케이스 | 결과 |
|---|---|
| `{ "name": "새 이름" }` | name만 변경, phone 유지 |
| `{ "phone": "010-2222-3333" }` | phone만 변경, name 유지 |
| `{ "phone": null }` | phone을 null로 clear |
| `{}` | 400 |
| body 없음 | 400 |
| `{ "name": null }` | 400 |
| `{ "name": 123 }` | 400 |
| `{ "phone": 123 }` | 400 |
| `{ "name": "   " }` | 400 |
| `{ "phone": "   " }` | 400 |

### 입력 검증 상세
#### name
- 문자열이어야 함
- `null` 불가
- trim 후 공백만 있으면 불가
- 최대 100자

#### phone
- 문자열 또는 `null`
- `null`이면 clear
- trim 후 공백만 있으면 불가
- 최대 20자

### 대표 실패 케이스

#### 1) 빈 body / 수정 필드 없음
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T11:22:33Z",
    "reason": "수정할 프로필 정보를 입력해 주세요.",
    "allowedFields": ["name", "phone"]
  }
}
```

#### 2) name 검증 실패
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T11:22:33Z",
    "field": "name",
    "reason": "이름을 입력해 주세요."
  }
}
```

#### 3) phone 검증 실패
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T11:22:33Z",
    "field": "phone",
    "reason": "전화번호는 빈칸만 입력할 수 없습니다."
  }
}
```

#### 4) 잘못된 JSON 본문
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-04-15T11:22:33Z",
    "reason": "요청 본문 JSON 형식이 올바르지 않습니다."
  }
}
```

---

# 5. 프론트 구현 시 바로 필요한 정리

## 5-1. 로그인 흐름
### 일반 로그인
1. 이메일 인증 send
2. 이메일 인증 confirm
3. signup
4. login
5. access/refresh 저장
6. 보호 API 호출 시 access token Bearer 사용

### Google 로그인
1. 브라우저를 `/oauth2/authorization/google`로 이동
2. Google 인증 완료
3. 백엔드 callback `/login/oauth2/code/google`에서 JSON token pair 응답
4. **현재 구현상 별도 프론트 redirect 없음**

---

## 5-2. 프로필 화면 연동 규칙
- 조회: `GET /api/users/{userId}/profile`
- 수정: `PATCH /api/users/{userId}/profile`
- path userId는 **반드시 로그인 사용자 본인 id**
- 부분 수정 가능
- 전화번호 삭제는 `phone: null`
- name은 null 불가

---

## 5-3. 현재 프론트 입장에서 특히 조심할 점
1. auth 관련 path prefix가 전부 같지 않다.
   - 일반 auth: `/auth/...`
   - profile: `/api/users/...`
   - social auth 시작: `/oauth2/authorization/google`

2. social login callback이 FE redirect가 아니라 JSON 응답이다.
   - 일반적인 SPA 소셜 로그인 UX와 다를 수 있다.

3. refresh/logout은 쿠키가 아니라 request body에 `refreshToken`을 보낸다.

4. profile PATCH는 DTO가 일반 문자열이 아니라 내부적으로 `JsonNode` 기반이라
   - 숫자/객체를 보내면 validation 에러
   - phone은 null 허용
   - name은 null 불가

---
