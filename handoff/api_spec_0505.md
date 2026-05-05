# Moonseo Bookstore API Handoff

- 기준: `main` branch
- 반영 범위: S11까지 (`cart CRUD + price snapshot`)
- 작성 기준: 2026-05-05

## 1. 현재 붙을 수 있는 API 요약

### 1.1 프론트 실사용 가능 — Access Token Header 불필요
- `POST /api/auth/email-verifications/send`
- `POST /api/auth/email-verifications/confirm`
- `POST /api/auth/signup`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `GET /oauth2/authorization/google`
- `GET /login/oauth2/code/google`
- `GET /api/health`
- `GET /api/catalog/categories`
- `GET /api/catalog/books`
- `GET /api/catalog/books/{bookId}`
- `GET /api/catalog/search`

### 1.2 프론트 실사용 가능 — Access Token Header 필요
- `GET /api/users/{userId}/profile`
- `PATCH /api/users/{userId}/profile`
- `POST /api/users/{userId}/addresses`
- `GET /api/users/{userId}/addresses`
- `GET /api/users/{userId}/addresses/{addressId}`
- `PATCH /api/users/{userId}/addresses/{addressId}`
- `DELETE /api/users/{userId}/addresses/{addressId}`
- `GET /api/users/{userId}/cart`
- `POST /api/users/{userId}/cart/items`
- `PATCH /api/users/{userId}/cart/items/{cartItemId}`
- `DELETE /api/users/{userId}/cart/items/{cartItemId}`

### 1.3 인증/권한 확인용
- `GET /api/admin/auth-check`

### 1.4 로컬 전용 테스트용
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

### 2.4 인증/토큰 표기 기준

이 문서에서는 `Auth 필요/불필요`처럼 뭉뚱그려 쓰지 않고, 아래 두 항목을 분리해서 표기한다.

| 표기 | 의미 |
|---|---|
| `Access Token Header` | `Authorization: Bearer {accessToken}` 헤더 필요 여부 |
| `Refresh Token Body` | request body에 `refreshToken` 필드 필요 여부 |

```http
Authorization: Bearer {accessToken}
```

중요:
- `Access Token Header: 불필요`는 **아무 토큰도 필요 없다는 뜻이 아니다.**
- `/api/auth/refresh`, `/api/auth/logout`은 `Access Token Header`는 불필요하지만, `Refresh Token Body`는 필요하다.
- 보호 API 호출에는 `accessToken`을 헤더로 보낸다.
- 토큰 재발급/로그아웃에는 `refreshToken`을 body로 보낸다.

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
    "timestamp": "2026-05-05T12:34:56Z",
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
    "timestamp": "2026-05-05T12:34:56Z",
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
    "timestamp": "2026-05-05T12:34:56Z",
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
| `CONFLICT` | 409 | 중복/상태 충돌 |
| `STATE_INVALID` | 409 | 상태 전이 불가 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

---

## 4. Access Token Header 불필요 API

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
  "expiresAt": "2026-05-05T12:10:00",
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
  "expiresAt": "2026-05-05T12:10:00",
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
  "expiresAt": "2026-05-05T12:10:00",
  "verifiedAt": "2026-05-05T12:05:00"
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
  "confirmedAt": "2026-05-05T12:03:20"
}
```

### Success Response — 같은 코드 재확인
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-05-05T12:03:20"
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
    "timestamp": "2026-05-05T12:04:00Z",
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
    "timestamp": "2026-05-05T12:20:00Z",
    "reason": "유효하지 않거나 만료된 리프레시 토큰입니다."
  }
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`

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

### 실패 가능성
- `401 AUTH_REQUIRED`
- `409 CONFLICT`
- `500 INTERNAL_ERROR`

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
  "timestamp": "2026-05-05T12:40:00Z"
}
```

---

## 4.9 카테고리 목록 조회

- **Method**: `GET`
- **Path**: `/api/catalog/categories`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Success Response
```json
[
  {
    "categoryId": 1,
    "categoryName": "소설",
    "displayOrder": 10
  }
]
```

### 프론트 주의사항
- `displayOrder` 오름차순, 같은 값이면 id 오름차순 기준이다.

---

## 4.10 도서 목록 조회

- **Method**: `GET`
- **Path**: `/api/catalog/books`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Query Parameter
| field | type | required | default | rule |
|---|---|---|---|---|
| `page` | number | N | `0` | 0 이상 |
| `size` | number | N | `20` | 1~50 |
| `sort` | string | N | `newest` | `newest`, `priceAsc`, `priceDesc` |

예시:
```http
GET /api/catalog/books?page=0&size=20&sort=newest
```

### Success Response
```json
{
  "content": [
    {
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "소설",
      "title": "테스트 도서",
      "author": "홍길동",
      "price": 18000,
      "salePrice": 16200,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://example.com/book.jpg"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1,
  "first": true,
  "last": true,
  "sort": "newest"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- 공개 목록에는 `ON_SALE`, `OUT_OF_STOCK` 도서만 노출된다.
- `HIDDEN` 도서는 목록/검색/상세에서 노출되지 않는다.
- `sort`가 허용값이 아니면 `400 VALIDATION_ERROR`가 발생한다.

---

## 4.11 도서 상세 조회

- **Method**: `GET`
- **Path**: `/api/catalog/books/{bookId}`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Path Variable
| field | type | required | rule |
|---|---|---|---|
| `bookId` | number | Y | 도서 ID |

### Success Response
```json
{
  "bookId": 1,
  "categoryId": 1,
  "categoryName": "소설",
  "isbn13": "9790000000001",
  "title": "테스트 도서",
  "author": "홍길동",
  "publisher": "문서출판",
  "publishedAt": "2026-05-01",
  "price": 18000,
  "salePrice": 16200,
  "currency": "KRW",
  "stockQty": 10,
  "bookStatus": "ON_SALE",
  "thumbnailUrl": "https://example.com/book.jpg"
}
```

### 실패 가능성
- `404 NOT_FOUND`

### 프론트 주의사항
- `ON_SALE`, `OUT_OF_STOCK` 도서만 조회된다.
- `HIDDEN` 도서 또는 존재하지 않는 도서는 `404 NOT_FOUND`로 처리된다.

---

## 4.12 도서 검색

- **Method**: `GET`
- **Path**: `/api/catalog/search`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Query Parameter
| field | type | required | default | rule |
|---|---|---|---|---|
| `keyword` | string | N | 없음 | 생략/blank 가능 |
| `categoryId` | number | N | 없음 | 값이 있으면 1 이상 |
| `page` | number | N | `0` | 0 이상 |
| `size` | number | N | `20` | 1~50 |

예시:
```http
GET /api/catalog/search?keyword=spring&categoryId=1&page=0&size=20
```

### Success Response
도서 목록 조회와 같은 `CatalogBookPageResponse` 형식이다.

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0,
  "first": true,
  "last": true,
  "sort": "newest"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- `keyword`가 생략되거나 blank면 keyword 필터 없이 검색한다.
- `categoryId`가 있으면 해당 카테고리로 필터링한다.
- 검색 정렬은 현재 `newest` 기준이다.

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
- 실제 프로필 조회 응답을 내려준다.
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

## 5.3 배송지 생성

- **Method**: `POST`
- **Path**: `/api/users/{userId}/addresses`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `label` | string | Y | max 50 |
| `recipient` | string | Y | max 100 |
| `phone` | string | Y | max 20 |
| `zip` | string | Y | max 10 |
| `addr1` | string | Y | max 255 |
| `addr2` | string | N | max 255 |

```json
{
  "label": "집",
  "recipient": "홍길동",
  "phone": "010-1111-2222",
  "zip": "12345",
  "addr1": "부산시 해운대구",
  "addr2": "101동 202호"
}
```

### Success Response
- HTTP `201 Created`

```json
{
  "addressId": 1,
  "label": "집",
  "recipient": "홍길동",
  "phone": "010-1111-2222",
  "zip": "12345",
  "addr1": "부산시 해운대구",
  "addr2": "101동 202호",
  "isDefaultShipping": true
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`

### 프론트 주의사항
- 첫 주소는 자동으로 기본 배송지가 된다.
- 두 번째 주소부터는 일반 배송지로 생성된다.
- 주소는 최대 4개까지 등록 가능하다.
- 문자열 필드는 서버에서 trim 처리된다.

---

## 5.4 배송지 목록 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/addresses`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
```json
[
  {
    "addressId": 1,
    "label": "집",
    "recipient": "홍길동",
    "phone": "010-1111-2222",
    "zip": "12345",
    "addr1": "부산시 해운대구",
    "addr2": "101동 202호",
    "isDefaultShipping": true
  }
]
```

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- `addressId` 오름차순으로 반환된다.

---

## 5.5 배송지 단건 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/addresses/{addressId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
```json
{
  "addressId": 1,
  "label": "집",
  "recipient": "홍길동",
  "phone": "010-1111-2222",
  "zip": "12345",
  "addr1": "부산시 해운대구",
  "addr2": "101동 202호",
  "isDefaultShipping": true
}
```

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

---

## 5.6 배송지 수정

- **Method**: `PATCH`
- **Path**: `/api/users/{userId}/addresses/{addressId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `label` | string | N | 생략 시 유지, `null` 불가, max 50 |
| `recipient` | string | N | 생략 시 유지, `null` 불가, max 100 |
| `phone` | string | N | 생략 시 유지, `null` 불가, max 20 |
| `zip` | string | N | 생략 시 유지, `null` 불가, max 10 |
| `addr1` | string | N | 생략 시 유지, `null` 불가, max 255 |
| `addr2` | string or null | N | 생략 시 유지, `null`이면 clear, 공백만 입력 불가, max 255 |
| `isDefaultShipping` | boolean | N | 기본배송지 전환은 `true`만 허용 |

### 요청 예시 — 라벨/수령인 수정
```json
{
  "label": "자택",
  "recipient": "대리 수령인"
}
```

### 요청 예시 — 상세 주소 제거
```json
{
  "addr2": null
}
```

### 요청 예시 — 기본배송지 전환
```json
{
  "isDefaultShipping": true
}
```

### Success Response
```json
{
  "addressId": 2,
  "label": "회사",
  "recipient": "홍길동",
  "phone": "010-1111-2222",
  "zip": "12345",
  "addr1": "부산시 동래구",
  "addr2": null,
  "isDefaultShipping": true
}
```

### 실패 가능성
- `{}` / 필드 검증 실패 / 잘못된 JSON → `400 VALIDATION_ERROR`
- 토큰 없음 / 유효하지 않은 토큰 → `401 AUTH_REQUIRED`
- path의 `userId`와 토큰 userId가 다름 → `403 FORBIDDEN`
- user 또는 address 없음 → `404 NOT_FOUND`
- 기본배송지 전환 상태 이상 → `409 STATE_INVALID`

### 프론트 주의사항
- 필드를 아예 보내지 않으면 기존 값 유지다.
- `addr2: null`은 상세 주소 삭제(clear)다.
- `label`, `recipient`, `phone`, `zip`, `addr1`은 `null` 불가다.
- `isDefaultShipping`은 `true`만 의미 있는 요청이다.
- `isDefaultShipping: false` 또는 `null`은 `400 VALIDATION_ERROR`다.
- 일반 배송지에 `isDefaultShipping: true`를 보내면 기존 기본 배송지는 해제되고 해당 주소가 기본 배송지가 된다.

---

## 5.7 배송지 삭제

- **Method**: `DELETE`
- **Path**: `/api/users/{userId}/addresses/{addressId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
- HTTP `204 No Content`
- body 없음

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`

### 프론트 주의사항
- 마지막 주소는 삭제할 수 없다.
- 현재 기본배송지는 삭제할 수 없다.
- 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 전환해야 한다.

---

## 5.8 장바구니 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/cart`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response — 장바구니 없음
```json
{
  "userId": 1,
  "cartId": null,
  "cartItems": [],
  "totalQuantity": 0,
  "totalPriceSnapshot": 0
}
```

### Success Response — 장바구니 있음
```json
{
  "userId": 1,
  "cartId": 10,
  "cartItems": [
    {
      "cartItemId": 100,
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "소설",
      "bookTitle": "테스트 도서",
      "bookAuthor": "홍길동",
      "quantity": 2,
      "unitPriceSnapshot": 16200,
      "linePriceSnapshot": 32400,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://example.com/book.jpg"
    }
  ],
  "totalQuantity": 2,
  "totalPriceSnapshot": 32400
}
```

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- 장바구니가 아직 없으면 `cartId: null`, `cartItems: []`로 반환된다.
- 빈 장바구니 조회만으로 cart row를 만들지는 않는다.
- 금액은 현재 계산 기준이 아니라 **장바구니 항목의 price snapshot 기준**이다.

---

## 5.9 장바구니 항목 추가

- **Method**: `POST`
- **Path**: `/api/users/{userId}/cart/items`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `bookId` | number | Y | 도서 ID |
| `quantity` | number | Y | 1 이상 |

```json
{
  "bookId": 1,
  "quantity": 2
}
```

### Success Response
`CartResponse` 형식으로 현재 장바구니 전체를 반환한다.

```json
{
  "userId": 1,
  "cartId": 10,
  "cartItems": [
    {
      "cartItemId": 100,
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "소설",
      "bookTitle": "테스트 도서",
      "bookAuthor": "홍길동",
      "quantity": 2,
      "unitPriceSnapshot": 16200,
      "linePriceSnapshot": 32400,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://example.com/book.jpg"
    }
  ],
  "totalQuantity": 2,
  "totalPriceSnapshot": 32400
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- 같은 도서를 다시 담으면 새 row를 만들지 않고 기존 항목 수량에 더한다.
- 동일 도서 추가 시에도 `unitPriceSnapshot`은 현재 도서 판매가로 갱신된다.
- 장바구니에 담을 수 있는 도서 상태는 `ON_SALE`, `OUT_OF_STOCK`이다.
- `HIDDEN` 도서는 담을 수 없고 `404 NOT_FOUND`로 처리된다.

---

## 5.10 장바구니 항목 수량 수정

- **Method**: `PATCH`
- **Path**: `/api/users/{userId}/cart/items/{cartItemId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `quantity` | number | Y | 1 이상 |

```json
{
  "quantity": 3
}
```

### Success Response
`CartResponse` 형식으로 현재 장바구니 전체를 반환한다.

```json
{
  "userId": 1,
  "cartId": 10,
  "cartItems": [
    {
      "cartItemId": 100,
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "소설",
      "bookTitle": "테스트 도서",
      "bookAuthor": "홍길동",
      "quantity": 3,
      "unitPriceSnapshot": 16200,
      "linePriceSnapshot": 48600,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://example.com/book.jpg"
    }
  ],
  "totalQuantity": 3,
  "totalPriceSnapshot": 48600
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`

### 프론트 주의사항
- `quantity`는 1 이상만 허용된다.
- 존재하지 않는 cart/cartItem이면 `404 NOT_FOUND`다.
- 이미 담긴 항목이라도 도서 상태가 `HIDDEN`이면 수량 수정은 `409 CONFLICT`다.
- 수량 수정 시에도 snapshot은 도서의 현재 판매가 기준으로 갱신된다.

---

## 5.11 장바구니 항목 삭제

- **Method**: `DELETE`
- **Path**: `/api/users/{userId}/cart/items/{cartItemId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
- HTTP `204 No Content`
- body 없음

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- `HIDDEN` 도서가 담긴 항목도 삭제는 허용된다.
- 삭제 후 장바구니를 다시 조회하면 해당 항목이 빠진 상태로 반환된다.

---

## 5.12 관리자 auth-check

- **Method**: `GET`
- **Path**: `/api/admin/auth-check`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요
- **Role**: `ADMIN` 필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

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
- 카탈로그 카테고리/도서 목록/상세/검색
- 본인 프로필 조회/수정
- 배송지 CRUD
- 장바구니 조회/추가/수정/삭제

### 6.2 프론트에서 바로 기억할 것
1. signup 전 email verification confirm이 먼저다.
2. login / social login 성공 시 access + refresh 둘 다 받는다.
3. refresh 성공 시 refresh token도 반드시 교체해야 한다.
4. logout은 body에 refresh token을 넣고, 응답과 무관하게 로컬 토큰은 즉시 제거한다.
5. social login callback은 지금 JSON 반환형이라 SPA 연결 마무리가 덜 됐다.
6. profile PATCH는 생략=유지, `phone:null`=삭제, `name:null`=오류다.
7. address PATCH는 생략=유지, `addr2:null`=삭제, 필수 주소 필드 null=오류다.
8. 기본배송지 전환은 `isDefaultShipping:true`로만 요청한다.
9. cart add는 동일 도서 수량을 병합하고 price snapshot을 갱신한다.
10. cart 금액은 현재 도서 가격이 아니라 cart item snapshot 기준이다.
11. order / payment / refund는 이 문서 범위 밖이다.

---

## 7. 빠른 요약 표

| method | path | Access Token Header | Refresh Token Body | 비고 |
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
| GET | `/api/catalog/categories` | 불필요 | 불필요 | 카테고리 목록 |
| GET | `/api/catalog/books` | 불필요 | 불필요 | 도서 목록 |
| GET | `/api/catalog/books/{bookId}` | 불필요 | 불필요 | 도서 상세 |
| GET | `/api/catalog/search` | 불필요 | 불필요 | 도서 검색 |
| GET | `/api/users/{userId}/profile` | 필요 | 불필요 | 본인 프로필 조회 |
| PATCH | `/api/users/{userId}/profile` | 필요 | 불필요 | 본인 프로필 수정 |
| POST | `/api/users/{userId}/addresses` | 필요 | 불필요 | 배송지 생성 |
| GET | `/api/users/{userId}/addresses` | 필요 | 불필요 | 배송지 목록 |
| GET | `/api/users/{userId}/addresses/{addressId}` | 필요 | 불필요 | 배송지 단건 |
| PATCH | `/api/users/{userId}/addresses/{addressId}` | 필요 | 불필요 | 배송지 수정 |
| DELETE | `/api/users/{userId}/addresses/{addressId}` | 필요 | 불필요 | 배송지 삭제 |
| GET | `/api/users/{userId}/cart` | 필요 | 불필요 | 장바구니 조회 |
| POST | `/api/users/{userId}/cart/items` | 필요 | 불필요 | 장바구니 항목 추가 |
| PATCH | `/api/users/{userId}/cart/items/{cartItemId}` | 필요 | 불필요 | 장바구니 항목 수량 수정 |
| DELETE | `/api/users/{userId}/cart/items/{cartItemId}` | 필요 | 불필요 | 장바구니 항목 삭제 |
| GET | `/api/admin/auth-check` | 필요 | 불필요 | 관리자 권한 확인 |

---
