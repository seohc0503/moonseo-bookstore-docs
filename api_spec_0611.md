# Moonseo Bookstore Frontend API Handoff — Final

- 기준 branch: `main`
- 기준 상태: CloudFront demo entrypoint / S3 static asset / EC2 API routing / catalog thumbnail URL 반영 완료
- 작성일: 2026-06-11
- 대상: frontend 연동자

---

## 0. 먼저 읽을 것

### 0.1 프론트에서 사용할 기본 URL

배포된 frontend build output은 CloudFront 같은 origin에서 동작하는 것을 기준으로 한다.

```text
CloudFront URL: https://d1vitca2vy82q8.cloudfront.net
Frontend API base path: /api
```

프론트 코드에서는 기본적으로 API base URL을 아래처럼 잡는 것이 맞다.

```text
/api
```

예시:

```ts
const API_BASE_URL = "/api";
```

이렇게 하면 배포 환경에서 브라우저 요청은 아래처럼 나간다.

```text
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books
```

### 0.2 프론트 코드에 직접 박지 말 것

아래 EC2 주소는 backend origin 확인용이다. frontend 코드에 직접 넣지 않는다.

```text
http://ec2-43-200-44-251.ap-northeast-2.compute.amazonaws.com:8080
```

이유:

- CloudFront가 `/api/*` 요청을 EC2 backend로 라우팅한다.
- frontend는 EC2 주소를 직접 알 필요가 없다.
- EC2 주소를 직접 쓰면 CloudFront routing, Authorization header forwarding, query string forwarding 기준과 어긋난다.

### 0.3 local frontend 개발 시

local frontend dev server에서 API를 붙일 때는 둘 중 하나를 사용한다.

권장 1 — dev server proxy 사용:

```text
frontend code: /api
proxy target: https://d1vitca2vy82q8.cloudfront.net
```

권장 2 — 임시 absolute URL 사용:

```text
https://d1vitca2vy82q8.cloudfront.net/api
```

단, browser에서 localhost → CloudFront로 직접 cross-origin 호출하면 CORS 문제가 날 수 있다. 최종 배포 구조는 CloudFront same-origin `/api` 기준이다.

### 0.4 Google OAuth2 / Swagger 주의

현재 CloudFront는 `/api/*`를 backend로 라우팅한다.

따라서 아래 backend path들은 CloudFront URL 기준으로 기본 동작 대상이 아니다.

```text
/oauth2/authorization/google
/login/oauth2/code/google
/swagger-ui/**
/v3/api-docs/**
```

정리:

- 기본 frontend demo login은 email/password login 기준으로 붙인다.
- Google OAuth2 backend 구현은 존재하지만, CloudFront frontend URL과 자연스럽게 연결하는 흐름은 별도 작업이 필요하다.
- Swagger / OpenAPI는 local 또는 EC2 direct URL로 확인한다.

---

## 1. 프론트 연동 추천 순서

1. `GET /api/health`로 API 연결 확인
2. `GET /api/catalog/categories`, `GET /api/catalog/books`, `GET /api/catalog/search` 연결
3. catalog image 표시 시 `thumbnailUrl` 그대로 `<img src>`에 사용
4. email verification send / confirm 연결
5. signup / login 연결
6. login 후 `accessToken`, `refreshToken` 저장
7. accessToken payload의 `sub` 값을 userId로 사용
8. 보호 API 공통 `Authorization: Bearer {accessToken}` 처리
9. profile / address 연결
10. cart 연결
11. order create / order list / order detail 연결
12. payment ready 후 `redirectUrl`로 이동 처리
13. payment approve / callback 결과 화면 처리
14. order cancel / refund request 연결
15. build output 업로드 후 CloudFront URL에서 최종 smoke

---

## 2. 최종 반영 요약

### 2.1 API path 자체

새로운 비즈니스 API path는 추가되지 않았다. 기존 API path는 유지된다.

### 2.2 프론트에 영향 있는 변경

- frontend 배포 기준 공개 URL이 CloudFront로 정리되었다.
- API base path는 `/api`로 사용한다.
- CloudFront가 `/api/*` 요청을 EC2 backend로 라우팅한다.
- CloudFront `/api/*`는 Authorization header와 query string을 backend로 전달한다.
- API cache는 disabled 기준이다.
- Catalog / Cart 응답의 `thumbnailUrl`은 CloudFront `/book-thumbnails/*.png` 정적 이미지 경로를 가리킨다.
- thumbnail 이미지는 category별 placeholder 이미지다.
- `/actuator/**`는 frontend가 호출할 API가 아니다.
- frontend build output은 S3 bucket root에 업로드한다.

---

## 3. Base URL / Static Asset / Upload

### 3.1 배포 환경 URL

```text
Frontend / static entrypoint:
https://d1vitca2vy82q8.cloudfront.net/

API base:
https://d1vitca2vy82q8.cloudfront.net/api

Frontend code API base:
/api
```

### 3.2 정적 thumbnail URL

Catalog와 Cart 응답의 `thumbnailUrl`은 아래 형태다.

```text
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/database.png
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/cloud.png
...
```

프론트에서는 이 값을 그대로 이미지 경로로 사용한다.

```tsx
<img src={book.thumbnailUrl} alt={book.title} />
```

API 응답에 이미지 파일이 포함되는 것이 아니다. API 응답에는 URL 문자열만 오고, 브라우저가 그 URL로 이미지를 다시 요청한다.

### 3.3 thumbnail mapping

```text
백엔드 -> backend.png
데이터베이스 -> database.png
클라우드 -> cloud.png
CS기초 -> cs.png
아키텍처 -> architecture.png
보안 -> security.png
테스트 -> test.png
운영 -> ops.png
기타/예외 -> default.png
```

주의:

- 실제 도서별 고유 표지가 아니다.
- category별 placeholder 이미지다.
- `book-thumbnails/` prefix는 frontend build upload 과정에서 삭제하거나 덮어쓰지 않는다.

### 3.4 frontend build output 업로드 규칙

S3에 올리는 것은 source code가 아니라 production build output의 내용물이다.

Vite 예시:

```text
dist/
  index.html
  assets/...
```

S3 bucket root에는 `dist/` 폴더 자체가 아니라 그 안의 내용물이 올라가야 한다.

```text
S3 bucket root
  index.html
  assets/...
  book-thumbnails/
```

업로드하면 안 되는 것:

```text
src/
node_modules/
.env
dist/ 폴더 자체
build/ 폴더 자체
frontend source project 전체
```

업로드 후 이전 화면이 계속 보이면 CloudFront invalidation을 수행한다.

권장 invalidation:

```text
/*
```

또는 범위를 줄이면:

```text
/index.html
/assets/*
```

---

## 4. 인증 / 토큰 규칙

### 4.1 Authorization header

보호 API는 아래 header가 필요하다.

```http
Authorization: Bearer {accessToken}
```

### 4.2 login 응답

로그인 성공 응답은 token pair만 반환한다.

```json
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token"
}
```

user profile 정보는 login 응답에 포함되지 않는다.

### 4.3 userId 확인 방식

현재 accessToken의 subject(`sub`)에 userId가 들어간다.

따라서 `/api/users/{userId}/...` 경로의 `{userId}`는 accessToken의 `sub` 값을 기준으로 맞춘다.

access token에는 다음 값들이 포함된다.

```text
sub: userId 문자열
tokenType: access
roles: 권한 목록
```

### 4.4 refresh token 규칙

- 보호 API 호출: `accessToken` 사용
- 토큰 재발급: `refreshToken` body 사용
- 로그아웃: `refreshToken` body 사용
- refresh 성공 시 기존 refreshToken은 폐기하고 새 refreshToken으로 교체한다.
- logout 성공/실패와 별개로 클라이언트는 저장 중인 access/refresh token을 즉시 삭제하는 쪽이 안전하다.

---

## 5. 공통 요청 / 응답 규칙

### 5.1 Content-Type

request body가 있는 API는 기본적으로 JSON이다.

```http
Content-Type: application/json
```

### 5.2 시간 값

- API 응답의 시간 문자열은 ISO 형태다.
- `GET /api/health`의 `timestamp`는 UTC `Z` 형태다.
- 일부 도메인 응답의 `LocalDateTime`은 timezone suffix 없이 내려올 수 있다.

### 5.3 상태 코드 주요 값

```text
OrderStatusCode: PLACED, PAID, CANCELED
PaymentStatus: READY, SUCCESS, FAILED, CANCELED
BookStatusCode: ON_SALE, OUT_OF_STOCK, HIDDEN
```

---

## 6. 공통 에러 응답

모든 에러는 아래 형식을 따른다.

```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/auth/login",
    "method": "POST",
    "timestamp": "2026-05-29T12:34:56Z",
    "reason": "이메일 또는 비밀번호가 올바르지 않습니다."
  }
}
```

### 6.1 details 공통 필드

```text
requestId
path
method
timestamp
```

### 6.2 validation 에러

`VALIDATION_ERROR`에서는 `details.errors` 배열이 추가된다.

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/auth/signup",
    "method": "POST",
    "timestamp": "2026-05-29T12:34:56Z",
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

### 6.3 주요 에러 코드

| code | http status | 의미 |
|---|---:|---|
| `VALIDATION_ERROR` | 400 | 요청 형식/필드 검증 실패 |
| `AUTH_REQUIRED` | 401 | 인증 필요 / 로그인 실패 / 유효하지 않은 토큰 |
| `FORBIDDEN` | 403 | 권한 부족 / 비활성 사용자 / 소유권 위반 |
| `NOT_FOUND` | 404 | 대상 없음 |
| `METHOD_NOT_ALLOWED` | 405 | 허용되지 않은 메서드 |
| `CONFLICT` | 409 | 중복/상태 충돌 |
| `STATE_INVALID` | 409 | 상태 전이 불가 |
| `IDEMPOTENCY_CONFLICT` | 409 | 멱등성/정산 충돌 |
| `PAYMENT_ERROR` | 502 | 결제 provider 연동 오류 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

---

## 7. API 빠른 목록

### 7.1 Access Token Header 불필요

| method | path | 비고 |
|---|---|---|
| POST | `/api/auth/email-verifications/send` | 이메일 인증 코드 발송 |
| POST | `/api/auth/email-verifications/confirm` | 이메일 인증 확인 |
| POST | `/api/auth/signup` | 회원가입 |
| POST | `/api/auth/login` | email/password 로그인 |
| POST | `/api/auth/refresh` | body에 refreshToken 필요 |
| POST | `/api/auth/logout` | body에 refreshToken 필요 |
| GET | `/api/health` | 공개 health |
| GET | `/api/catalog/categories` | 카테고리 목록 |
| GET | `/api/catalog/books` | 도서 목록 |
| GET | `/api/catalog/books/{bookId}` | 도서 상세 |
| GET | `/api/catalog/search` | 도서 검색 |
| GET | `/api/payments/kakaopay/approve` | KakaoPay callback, 302 redirect |
| GET | `/api/payments/kakaopay/cancel` | KakaoPay callback, 302 redirect |
| GET | `/api/payments/kakaopay/fail` | KakaoPay callback, 302 redirect |
| POST | `/api/payments/webhook` | provider/server-to-server webhook |

### 7.2 Access Token Header 필요

| method | path | 비고 |
|---|---|---|
| GET | `/api/users/{userId}/profile` | 본인 프로필 조회 |
| PATCH | `/api/users/{userId}/profile` | 본인 프로필 수정 |
| POST | `/api/users/{userId}/addresses` | 배송지 생성 |
| GET | `/api/users/{userId}/addresses` | 배송지 목록 |
| GET | `/api/users/{userId}/addresses/{addressId}` | 배송지 단건 |
| PATCH | `/api/users/{userId}/addresses/{addressId}` | 배송지 수정 |
| DELETE | `/api/users/{userId}/addresses/{addressId}` | 배송지 삭제 |
| GET | `/api/users/{userId}/cart` | 장바구니 조회 |
| POST | `/api/users/{userId}/cart/items` | 장바구니 항목 추가 |
| PATCH | `/api/users/{userId}/cart/items/{cartItemId}` | 장바구니 수량 수정 |
| DELETE | `/api/users/{userId}/cart/items/{cartItemId}` | 장바구니 항목 삭제 |
| GET | `/api/users/{userId}/orders` | 내 주문 목록 |
| GET | `/api/users/{userId}/orders/{orderId}` | 주문 상세 |
| POST | `/api/users/{userId}/orders` | 장바구니 기반 주문 생성 |
| POST | `/api/users/{userId}/orders/{orderId}/cancel` | 주문 취소 |
| POST | `/api/payments/ready` | 결제 준비 |
| POST | `/api/payments/approve` | 결제 승인 |
| POST | `/api/users/{userId}/refunds` | 환불 요청 생성 |
| GET | `/api/admin/auth-check` | 관리자 권한 확인 |

### 7.3 CloudFront current routing 대상 아님

아래 path는 backend에는 존재하지만, 현재 CloudFront `/api/*` routing 대상이 아니다.

| method | path | 비고 |
|---|---|---|
| GET | `/oauth2/authorization/google` | Google OAuth 시작점, CloudFront 기본 연동 대상 아님 |
| GET | `/login/oauth2/code/google` | Google OAuth callback, CloudFront 기본 연동 대상 아님 |
| GET | `/swagger-ui/**` | local / EC2 direct 확인용 |
| GET | `/v3/api-docs/**` | local / EC2 direct 확인용 |

---

## 8. 인증 API

### 8.1 이메일 인증 코드 발송

```text
POST /api/auth/email-verifications/send
Access Token Header: 불필요
Refresh Token Body: 불필요
```

Request:

```json
{
  "email": "user@test.com"
}
```

Success — 최초 발송:

```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-05-29T12:10:00",
  "verifiedAt": null
}
```

Success — 재발송:

```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": true,
  "expiresAt": "2026-05-29T12:10:00",
  "verifiedAt": null
}
```

Success — 이미 인증 완료:

```json
{
  "email": "user@test.com",
  "sent": false,
  "alreadyVerified": true,
  "resent": false,
  "expiresAt": "2026-05-29T12:10:00",
  "verifiedAt": "2026-05-29T12:05:00"
}
```

local/demo 편의 설정이 켜져 있으면 `debugCode`가 조건부로 포함될 수 있다.

```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-05-29T12:10:00",
  "verifiedAt": null,
  "debugCode": "123456"
}
```

주의:

- `debugCode`는 설정이 켜진 환경에서만 내려온다.
- 기본값은 미노출이다.
- 이미 인증 완료된 이메일에는 `debugCode`가 다시 노출되지 않는다.

실패:

```text
400 VALIDATION_ERROR
```

### 8.2 이메일 인증 확인

```text
POST /api/auth/email-verifications/confirm
Access Token Header: 불필요
Refresh Token Body: 불필요
```

Request:

```json
{
  "email": "user@test.com",
  "code": "123456"
}
```

Success:

```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": false,
  "confirmedAt": "2026-05-29T12:03:20"
}
```

같은 코드 재확인:

```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-05-29T12:03:20"
}
```

실패:

```text
400 VALIDATION_ERROR
409 STATE_INVALID
```

### 8.3 회원가입

```text
POST /api/auth/signup
Access Token Header: 불필요
Refresh Token Body: 불필요
```

Request:

```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

`phone`은 선택값이다.

Success:

```http
201 Created
```

```json
{
  "userId": 1
}
```

주의:

- signup 전에 email verification confirm이 완료되어 있어야 한다.
- signup 응답에는 token pair가 없다.
- signup 후 login을 별도로 호출한다.

실패:

```text
400 VALIDATION_ERROR
409 STATE_INVALID
409 CONFLICT
```

### 8.4 로그인

```text
POST /api/auth/login
Access Token Header: 불필요
Refresh Token Body: 불필요
```

Request:

```json
{
  "email": "user@test.com",
  "password": "Password123!"
}
```

Success:

```json
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token"
}
```

주의:

- login 응답에는 userId가 직접 포함되지 않는다.
- accessToken의 `sub` claim이 userId다.
- 보호 API의 `{userId}` path variable은 accessToken의 `sub`와 맞아야 한다.
- 소셜 가입 계정은 email/password login으로 로그인되지 않는다.

실패:

```text
400 VALIDATION_ERROR
401 AUTH_REQUIRED
403 FORBIDDEN
```

### 8.5 토큰 재발급

```text
POST /api/auth/refresh
Access Token Header: 불필요
Refresh Token Body: 필요
```

Request:

```json
{
  "refreshToken": "jwt-refresh-token"
}
```

Success:

```json
{
  "accessToken": "new-jwt-access-token",
  "refreshToken": "new-jwt-refresh-token"
}
```

주의:

- refresh 성공 시 새 refreshToken으로 반드시 교체한다.
- 이전 refreshToken 재사용은 실패한다.

실패:

```text
400 VALIDATION_ERROR
401 AUTH_REQUIRED
403 FORBIDDEN
```

### 8.6 로그아웃

```text
POST /api/auth/logout
Access Token Header: 불필요
Refresh Token Body: 필요
```

Request:

```json
{
  "refreshToken": "jwt-refresh-token"
}
```

Success:

```http
204 No Content
```

주의:

- 요청 성공 후 refreshToken은 재사용 불가다.
- 요청 실패와 무관하게 client 저장 token은 지우는 편이 안전하다.

실패:

```text
400 VALIDATION_ERROR
401 AUTH_REQUIRED
```

### 8.7 Google OAuth2

현재 backend 구현은 존재한다. 하지만 CloudFront frontend URL 기준 기본 연동 대상은 아니다.

Backend direct path:

```text
GET /oauth2/authorization/google
GET /login/oauth2/code/google
```

주의:

- 현재 CloudFront는 `/api/*`만 backend로 라우팅한다.
- `/oauth2/**`, `/login/oauth2/**`를 CloudFront로 사용하려면 별도 CloudFront behavior가 필요하다.
- 성공 handler는 token pair JSON을 응답한다.
- SPA에서 자연스럽게 token을 받는 redirect bridge는 별도 정리가 필요하다.
- 기본 연동은 email/password login 기준으로 진행한다.

---

## 9. Health / Catalog API

### 9.1 공개 health

```text
GET /api/health
Access Token Header: 불필요
```

Success:

```json
{
  "status": "OK",
  "timestamp": "2026-05-29T12:40:00Z"
}
```

### 9.2 카테고리 목록

```text
GET /api/catalog/categories
Access Token Header: 불필요
```

Success:

```json
[
  {
    "categoryId": 1,
    "categoryName": "백엔드",
    "displayOrder": 10
  }
]
```

주의:

- `displayOrder` 오름차순, 같은 값이면 id 오름차순 기준이다.

### 9.3 도서 목록

```text
GET /api/catalog/books
Access Token Header: 불필요
```

Query:

| field | type | required | default | rule |
|---|---|---|---|---|
| `page` | number | N | `0` | 0 이상 |
| `size` | number | N | `20` | 1~50 |
| `sort` | string | N | `newest` | `newest`, `priceAsc`, `priceDesc` |

예시:

```http
GET /api/catalog/books?page=0&size=20&sort=newest
```

Success:

```json
{
  "content": [
    {
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "백엔드",
      "title": "백엔드 실전 도서 001",
      "author": "문서저자001",
      "price": 25000,
      "salePrice": 23000,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png"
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

주의:

- 공개 목록에는 `ON_SALE`, `OUT_OF_STOCK` 도서만 노출된다.
- `HIDDEN` 도서는 목록/검색/상세에서 노출되지 않는다.
- `sort` 허용값이 아니면 `400 VALIDATION_ERROR`다.
- `thumbnailUrl`은 이미지 파일이 아니라 이미지 URL이다.

### 9.4 도서 상세

```text
GET /api/catalog/books/{bookId}
Access Token Header: 불필요
```

Success:

```json
{
  "bookId": 1,
  "categoryId": 1,
  "categoryName": "백엔드",
  "isbn13": "9791190000001",
  "title": "백엔드 실전 도서 001",
  "author": "문서저자001",
  "publisher": "문서출판",
  "publishedAt": "2024-01-01",
  "price": 25000,
  "salePrice": 23000,
  "currency": "KRW",
  "stockQty": 7,
  "bookStatus": "ON_SALE",
  "thumbnailUrl": "https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png"
}
```

실패:

```text
404 NOT_FOUND
```

### 9.5 도서 검색

```text
GET /api/catalog/search
Access Token Header: 불필요
```

Query:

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

Success:

도서 목록과 같은 page response 형식이다.

주의:

- `keyword`가 생략되거나 blank면 keyword 필터 없이 검색한다.
- `categoryId`가 있으면 해당 카테고리로 필터링한다.
- 검색 정렬은 현재 `newest` 기준이다.

---

## 10. User / Address API

### 10.1 본인 프로필 조회

```text
GET /api/users/{userId}/profile
Access Token Header: 필요
```

Success:

```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "홍길동",
  "phone": "010-1111-2222"
}
```

주의:

- path의 `userId`와 token의 userId가 다르면 `403 FORBIDDEN`이다.
- 소셜 가입 계정은 `phone`이 `null`일 수 있다.

### 10.2 본인 프로필 수정

```text
PATCH /api/users/{userId}/profile
Access Token Header: 필요
```

Request:

```json
{
  "name": "수정 이름",
  "phone": null
}
```

Success:

```json
{
  "userId": 1,
  "email": "user@test.com",
  "name": "수정 이름",
  "phone": null
}
```

주의:

- `name`, `phone` 둘 다 PATCH semantics다.
- 필드를 생략하면 기존 값 유지다.
- `phone: null`은 삭제(clear)다.
- `name: null`은 허용되지 않는다.
- 빈 body나 `{}`는 `400 VALIDATION_ERROR`다.

### 10.3 배송지 생성

```text
POST /api/users/{userId}/addresses
Access Token Header: 필요
```

Request:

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

Success:

```http
201 Created
```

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

주의:

- 첫 주소는 자동으로 기본 배송지가 된다.
- 주소는 최대 4개까지 등록 가능하다.
- 문자열 필드는 서버에서 trim 처리된다.

### 10.4 배송지 목록 / 단건

```text
GET /api/users/{userId}/addresses
GET /api/users/{userId}/addresses/{addressId}
Access Token Header: 필요
```

목록 응답:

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

주의:

- 목록은 `addressId` 오름차순으로 반환된다.

### 10.5 배송지 수정

```text
PATCH /api/users/{userId}/addresses/{addressId}
Access Token Header: 필요
```

Request 예시:

```json
{
  "label": "자택",
  "recipient": "대리 수령인",
  "addr2": null
}
```

기본 배송지 전환:

```json
{
  "isDefaultShipping": true
}
```

주의:

- 생략한 필드는 기존 값 유지다.
- `addr2: null`은 상세 주소 삭제다.
- `label`, `recipient`, `phone`, `zip`, `addr1`은 `null` 불가다.
- `isDefaultShipping`은 `true`만 의미 있는 요청이다.
- `isDefaultShipping: false` 또는 `null`은 `400 VALIDATION_ERROR`다.

### 10.6 배송지 삭제

```text
DELETE /api/users/{userId}/addresses/{addressId}
Access Token Header: 필요
```

Success:

```http
204 No Content
```

주의:

- 마지막 주소는 삭제할 수 없다.
- 현재 기본배송지는 삭제할 수 없다.
- 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 전환한다.

---

## 11. Cart API

### 11.1 장바구니 조회

```text
GET /api/users/{userId}/cart
Access Token Header: 필요
```

장바구니 없음:

```json
{
  "userId": 1,
  "cartId": null,
  "cartItems": [],
  "totalQuantity": 0,
  "totalPriceSnapshot": 0
}
```

장바구니 있음:

```json
{
  "userId": 1,
  "cartId": 10,
  "cartItems": [
    {
      "cartItemId": 100,
      "bookId": 1,
      "categoryId": 1,
      "categoryName": "백엔드",
      "bookTitle": "백엔드 실전 도서 001",
      "bookAuthor": "문서저자001",
      "quantity": 2,
      "unitPriceSnapshot": 23000,
      "linePriceSnapshot": 46000,
      "currency": "KRW",
      "bookStatus": "ON_SALE",
      "thumbnailUrl": "https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png"
    }
  ],
  "totalQuantity": 2,
  "totalPriceSnapshot": 46000
}
```

주의:

- 빈 장바구니 조회만으로 cart row를 만들지는 않는다.
- 금액은 장바구니 항목의 price snapshot 기준이다.

### 11.2 장바구니 항목 추가

```text
POST /api/users/{userId}/cart/items
Access Token Header: 필요
```

Request:

```json
{
  "bookId": 1,
  "quantity": 2
}
```

Success:

`CartResponse` 형식으로 현재 장바구니 전체를 반환한다.

주의:

- 같은 도서를 다시 담으면 기존 항목 수량에 더한다.
- 동일 도서 추가 시 `unitPriceSnapshot`은 현재 도서 판매가로 갱신된다.
- 장바구니에 담을 수 있는 도서 상태는 `ON_SALE`, `OUT_OF_STOCK`이다.
- `HIDDEN` 도서는 `404 NOT_FOUND`로 처리된다.

### 11.3 장바구니 항목 수량 수정

```text
PATCH /api/users/{userId}/cart/items/{cartItemId}
Access Token Header: 필요
```

Request:

```json
{
  "quantity": 3
}
```

Success:

`CartResponse` 형식으로 현재 장바구니 전체를 반환한다.

주의:

- `quantity`는 1 이상이다.
- 이미 담긴 항목이라도 도서 상태가 `HIDDEN`이면 수량 수정은 `409 CONFLICT`다.
- 수량 수정 시 snapshot은 도서의 현재 판매가 기준으로 갱신된다.

### 11.4 장바구니 항목 삭제

```text
DELETE /api/users/{userId}/cart/items/{cartItemId}
Access Token Header: 필요
```

Success:

```http
204 No Content
```

주의:

- `HIDDEN` 도서가 담긴 항목도 삭제는 허용된다.

---

## 12. Order API

### 12.1 주문 목록 조회

```text
GET /api/users/{userId}/orders
Access Token Header: 필요
```

Query:

| field | type | required | default | rule |
|---|---|---|---|---|
| `page` | number | N | `0` | 0 이상 |
| `size` | number | N | `20` | 1~50 권장 |

Success:

```json
{
  "content": [
    {
      "orderId": 1,
      "orderNo": "ORDER-001",
      "orderStatus": "PAID",
      "payAmount": 46000,
      "currency": "KRW",
      "itemCount": 2,
      "createdAt": "2026-05-29T12:00:00"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 1,
  "totalPages": 1,
  "first": true,
  "last": true,
  "sort": "createdAtDesc"
}
```

주의:

- 본인 주문만 조회할 수 있다.
- 목록은 최신 주문 우선 정렬이다.
- 상세 상품/결제/환불 정보는 단건 상세 API에서 조회한다.

### 12.2 주문 상세 조회

```text
GET /api/users/{userId}/orders/{orderId}
Access Token Header: 필요
```

Success:

```json
{
  "orderId": 1,
  "orderNo": "ORDER-001",
  "orderStatus": "PAID",
  "itemsAmount": 46000,
  "shippingFee": 0,
  "discountAmount": 0,
  "payAmount": 46000,
  "currency": "KRW",
  "canceledAt": null,
  "createdAt": "2026-05-29T12:00:00",
  "items": [
    {
      "orderItemId": 10,
      "bookId": 1,
      "titleSnapshot": "백엔드 실전 도서 001",
      "unitPrice": 23000,
      "quantity": 2,
      "subtotal": 46000,
      "currency": "KRW"
    }
  ],
  "paymentSummary": {
    "paymentId": 100,
    "amount": 46000,
    "currency": "KRW",
    "paymentStatus": "SUCCESS",
    "paidAt": "2026-05-29T12:05:00",
    "failedAt": null,
    "canceledAt": null,
    "createdAt": "2026-05-29T12:01:00",
    "updatedAt": "2026-05-29T12:05:00"
  },
  "refunds": []
}
```

주의:

- 본인 주문만 조회할 수 있다.
- 주문 상품은 주문 시점 snapshot 기준이다.
- `items[].orderItemId`는 환불 요청 시 사용한다.
- 결제 정보가 아직 없으면 `paymentSummary`가 `null`일 수 있다.
- 환불 이력이 없으면 `refunds`는 빈 배열이다.

### 12.3 장바구니 기반 주문 생성

```text
POST /api/users/{userId}/orders
Access Token Header: 필요
```

Request:

```json
{
  "addressId": 1,
  "cartItemIds": [100, 101],
  "memo": "문 앞에 놔주세요"
}
```

Success:

```http
201 Created
```

```json
{
  "orderId": 1,
  "orderNo": "550e8400-e29b-41d4-a716-446655440000",
  "orderStatus": "PLACED",
  "itemsAmount": 46000,
  "shippingFee": 0,
  "discountAmount": 0,
  "payAmount": 46000,
  "currency": "KRW",
  "items": [
    {
      "bookId": 1,
      "titleSnapshot": "백엔드 실전 도서 001",
      "unitPrice": 23000,
      "quantity": 2,
      "subtotal": 46000,
      "currency": "KRW"
    }
  ]
}
```

주의:

- 본인 장바구니 항목만 주문할 수 있다.
- `cartItemIds`에 중복 값이 있으면 `400 VALIDATION_ERROR`다.
- 선택한 cart item이 모두 존재해야 한다.
- 주문 가능한 도서 상태는 `ON_SALE`만 허용된다.
- 주문 생성 시 금액은 cart item snapshot이 아니라 현재 book.salePrice 기준으로 다시 계산한다.
- 주문 생성 성공 시 선택된 cart item은 삭제된다.
- 주문 생성 직후 주문 상태는 `PLACED`, 결제수단은 현재 `KAKAOPAY` 기준이다.

### 12.4 주문 취소

```text
POST /api/users/{userId}/orders/{orderId}/cancel
Access Token Header: 필요
```

Request:

```json
{
  "reason": "단순 변심"
}
```

Success — 결제 전 취소:

```json
{
  "orderId": 1,
  "orderNo": "ORDER-001",
  "orderStatus": "CANCELED",
  "canceledAt": "2026-05-29T12:10:00",
  "paymentId": 100,
  "paymentStatus": "FAILED",
  "refundId": null,
  "refundAmount": null,
  "currency": null,
  "refundStatus": null
}
```

Success — 결제 후 취소/full refund:

```json
{
  "orderId": 1,
  "orderNo": "ORDER-001",
  "orderStatus": "CANCELED",
  "canceledAt": "2026-05-29T12:10:00",
  "paymentId": 100,
  "paymentStatus": "CANCELED",
  "refundId": 200,
  "refundAmount": 46000,
  "currency": "KRW",
  "refundStatus": "COMPLETED"
}
```

주의:

- `PLACED` 주문은 결제 전 취소로 처리된다.
- `PAID` 주문은 full refund를 생성하고 즉시 완료 처리한다.
- 이미 부분 환불 이력이 있는 주문은 전체 취소가 막힐 수 있다.
- 현재 취소 가능 상태는 `PLACED`, `PAID`다.

---

## 13. Payment / Callback / Refund API

### 13.1 결제 준비

```text
POST /api/payments/ready
Access Token Header: 필요
```

Request:

```json
{
  "orderId": 1
}
```

Success:

```json
{
  "paymentId": 1,
  "orderId": 1,
  "paymentStatus": "READY",
  "redirectUrl": "https://mockup-pg-web.kakao.com/v1/xxxxxxxx"
}
```

주의:

- 본인 주문만 결제 준비할 수 있다.
- 결제 준비는 `PLACED` 상태 주문에만 가능하다.
- 이미 `SUCCESS` 결제가 있는 주문은 다시 결제 준비할 수 없다.
- 기존 `READY` 결제가 하나 있으면 새 결제를 만들지 않고 기존 `paymentId`와 redirect URL을 반환한다.
- 최신 결제 상태가 `FAILED`인 경우에만 새 결제 준비 재시도가 가능하다.
- 성공 응답의 `redirectUrl`로 사용자를 이동시킨다.
- `approvalUrl`, `cancelUrl`, `failUrl`은 프론트가 request/response에서 다루는 필드가 아니다.

### 13.2 결제 승인

```text
POST /api/payments/approve
Access Token Header: 필요
```

Request:

```json
{
  "paymentId": 1
}
```

Success:

```json
{
  "paymentId": 1,
  "orderId": 1,
  "paymentStatus": "SUCCESS",
  "orderStatus": "PAID",
  "amount": 46000,
  "currency": "KRW"
}
```

주의:

- 본인 주문의 결제만 승인할 수 있다.
- 결제 승인은 `READY` 상태 결제에만 가능하다.
- 주문은 `PLACED` 상태여야 한다.
- 이미 `SUCCESS` 처리된 결제는 결제/주문 정합성을 검증한 뒤 같은 성공 응답을 반환할 수 있다.
- 승인 성공 시 payment는 `SUCCESS`, order는 `PAID`가 된다.
- 승인 성공 시 주문 상품 재고가 차감되고 inventory ledger가 기록된다.
- provider 거래 ID 또는 금액이 저장된 결제 정보와 다르면 `IDEMPOTENCY_CONFLICT`가 발생할 수 있다.

### 13.3 KakaoPay approve callback

```text
GET /api/payments/kakaopay/approve
Access Token Header: 불필요
```

Query:

| field | required | 설명 |
|---|---|---|
| `orderNo` | Y | 주문 번호 |
| `pg_token` | Y | KakaoPay 승인 토큰 |

Success:

```http
302 Found
Location: {frontendSuccessRedirectUri}?orderNo=ORDER-001
```

주의:

- 프론트가 일반 API처럼 fetch로 호출하는 경로가 아니다.
- KakaoPay redirect/callback용 경로다.
- JSON 응답이 아니라 `302 redirect`다.

### 13.4 KakaoPay cancel callback

```text
GET /api/payments/kakaopay/cancel
Access Token Header: 불필요
```

Query:

| field | required | 설명 |
|---|---|---|
| `orderNo` | Y | 주문 번호 |

Success:

```http
302 Found
Location: {frontendCancelRedirectUri}?orderNo=ORDER-001
```

주의:

- KakaoPay 결제창에서 사용자가 취소했을 때 provider가 호출하는 경로다.
- 현재 READY 결제를 `FAILED`로 표시하고, PLACED 주문은 `CANCELED`로 전환한다.
- JSON 응답이 아니라 `302 redirect`다.

### 13.5 KakaoPay fail callback

```text
GET /api/payments/kakaopay/fail
Access Token Header: 불필요
```

Query:

| field | required | 설명 |
|---|---|---|
| `orderNo` | Y | 주문 번호 |

Success:

```http
302 Found
Location: {frontendFailRedirectUri}?orderNo=ORDER-001
```

주의:

- KakaoPay 결제 실패 시 provider가 호출하는 경로다.
- READY 결제는 `FAILED`로 표시된다.
- JSON 응답이 아니라 `302 redirect`다.

### 13.6 결제 webhook

```text
POST /api/payments/webhook
Access Token Header: 불필요
```

Request:

```json
{
  "transactionId": "T1234567890",
  "amount": 46000
}
```

Success:

```json
{
  "paymentId": 1,
  "orderId": 1,
  "paymentStatus": "SUCCESS",
  "orderStatus": "PAID",
  "amount": 46000,
  "currency": "KRW"
}
```

주의:

- 프론트 직접 호출용 API가 아니다.
- provider/server-to-server webhook 수신용이다.
- `transactionId`로 결제 row를 찾고, `amount`가 저장된 결제 금액과 일치해야 정산된다.
- 성공 처리 시 payment는 `SUCCESS`, order는 `PAID`가 되고 재고 차감 및 inventory ledger가 기록된다.
- 이미 `SUCCESS` 처리된 결제는 settled 상태 검증 후 같은 결과를 반환할 수 있다.

### 13.7 환불 요청 생성

```text
POST /api/users/{userId}/refunds
Access Token Header: 필요
```

Request:

```json
{
  "paymentId": 100,
  "reason": "상품 파손",
  "items": [
    {
      "orderItemId": 10,
      "quantity": 1
    }
  ]
}
```

Success:

```http
201 Created
```

```json
{
  "refundId": 200,
  "paymentId": 100,
  "refundAmount": 23000,
  "currency": "KRW",
  "refundStatus": "REQUESTED",
  "items": [
    {
      "orderItemId": 10,
      "quantity": 1,
      "refundItemAmount": 23000
    }
  ]
}
```

주의:

- `SUCCESS` 결제만 환불 요청할 수 있다.
- 금액과 통화는 서버 원장 기준으로 계산된다.
- `REQUESTED`, `PROCESSING`, `COMPLETED` 상태 환불은 누적 환불 계산에 포함된다.
- `FAILED` 환불은 누적 계산에서 제외된다.
- 같은 주문 상품을 중복으로 요청할 수 없다.
- 누적 환불 수량은 주문 수량을 초과할 수 없다.
- 누적 환불 금액은 결제 금액을 초과할 수 없다.

---

## 14. Admin / Internal / Not for frontend

### 14.1 관리자 auth-check

```text
GET /api/admin/auth-check
Access Token Header: 필요
Role: ADMIN
```

Success:

```json
{
  "ok": true,
  "scope": "admin"
}
```

일반 USER token이면 `403 FORBIDDEN`이다.

### 14.2 Actuator

아래는 frontend 연동 API가 아니다.

```text
/actuator/**
```

public demo URL에서 actuator health JSON이 200으로 노출되면 안 된다.

가능한 정상 결과:

```text
401 AUTH_REQUIRED
403 FORBIDDEN
404 NOT_FOUND
connection failure / timeout
```

중요한 기준:

```text
200 actuator health JSON이 public으로 열리면 안 됨
```

### 14.3 Swagger / OpenAPI

CloudFront URL 기준으로는 기본 사용 대상이 아니다.

local 또는 EC2 direct로 확인한다.

```text
http://localhost:8080/swagger-ui/index.html
http://localhost:8080/v3/api-docs
```

---

## 15. 프론트 구현 체크리스트

### 15.1 API client

- API base path는 `/api`로 둔다.
- request body가 있으면 `Content-Type: application/json`을 붙인다.
- accessToken이 필요한 API에는 `Authorization: Bearer {accessToken}`을 붙인다.
- 401이면 refresh 시도 또는 로그인 화면 이동 정책을 적용한다.
- refresh 성공 시 accessToken과 refreshToken을 둘 다 교체한다.
- refresh 실패 시 저장 token을 지우고 로그인 화면으로 보낸다.

### 15.2 화면 연결 우선순위

1. health 확인
2. catalog list / detail / search
3. email verification
4. signup / login
5. profile / address
6. cart
7. order create / list / detail
8. payment ready / approve
9. order cancel
10. refund request

### 15.3 Catalog / Thumbnail

- `thumbnailUrl`을 그대로 `<img src>`에 사용한다.
- 이미지 로딩 실패 시 fallback UI를 준비한다.
- category별 placeholder이므로 같은 category 도서는 같은 이미지를 사용할 수 있다.

### 15.4 Payment

- `payment ready` 성공 후 `redirectUrl`로 이동한다.
- KakaoPay callback path는 JSON API처럼 fetch하지 않는다.
- callback 결과는 redirect destination page에서 처리한다.

### 15.5 Frontend build upload

- build output contents만 S3 bucket root에 업로드한다.
- `book-thumbnails/`는 건드리지 않는다.
- API base URL은 `/api`를 유지한다.
- 업로드 후 CloudFront URL에서 화면과 API를 확인한다.
- 이전 화면이 계속 보이면 invalidation을 수행한다.

---

## 16. 빠른 smoke URL

CloudFront 기준:

```text
https://d1vitca2vy82q8.cloudfront.net/
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png
https://d1vitca2vy82q8.cloudfront.net/api/health
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books?page=0&size=10&sort=newest
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books?page=0&size=10&sort=priceAsc
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books?page=0&size=10&sort=priceDesc
https://d1vitca2vy82q8.cloudfront.net/api/catalog/search?keyword=도서&page=0&size=50
```

local backend 기준:

```text
http://localhost:8080/api/health
http://localhost:8080/api/catalog/books?page=0&size=10&sort=newest
```

---

## 17. 최종 주의사항

- CloudFront root page는 현재 placeholder일 수 있다.
- 실제 frontend UI는 production build output 업로드 후 확인한다.
- CloudFront URL 아래에서 API는 `/api` 상대경로로 호출한다.
- EC2 public DNS는 frontend code에 직접 사용하지 않는다.
- Google OAuth2는 현재 CloudFront 기본 routing 대상이 아니므로 email/password login부터 붙인다.
- `/actuator/**`, DB, backend env, secret은 frontend 연동 대상이 아니다.
