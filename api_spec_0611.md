# Moonseo Bookstore API Handoff — api_spec_final_0611

- 기준: `main` branch, PR #33 `data: update demo catalog thumbnail URLs` merge 이후
- 반영 범위: S22 API 완성본 이후 S30 CloudFront Demo Integration / Docker / Actuator / Query-Index Audit / demo data / thumbnail URL 변경까지
- 작성일: 2026-06-11

## 1. 이번 업데이트 요약

### 1.1 이번 문서에서 먼저 확인할 내용
- 기준일을 `2026-06-11`로 갱신했다.
- 최신 `main` 기준으로 PR #33 `data: update demo catalog thumbnail URLs`까지 반영된 상태를 기준으로 정리했다.
- S22 이후 신규 비즈니스 API path는 추가되지 않았다.
- S24~S30은 주로 CI / AWS 배포 / Docker 재현 / Actuator / Query-Index Audit / CloudFront Demo Integration 작업이다.
- 프론트 연동에서 가장 중요한 변경은 **CloudFront URL 기준 API 호출**, **Catalog `thumbnailUrl`의 CloudFront 정적 asset URL 반영**, **`/actuator/**` 미노출**, **frontend build output 업로드 방식**이다.

### 1.2 S22 이후 프론트 영향 요약
| 영역 | 요약 | 프론트 영향 |
|---|---|---|
| Base URL | CloudFront HTTPS demo entrypoint가 추가되었다. | 배포된 frontend에서는 API base URL을 `/api` 상대경로로 둔다. EC2 public DNS를 직접 hardcode하지 않는다. |
| 정적 entrypoint | CloudFront root `/`는 현재 placeholder `index.html`이다. | 실제 frontend UI demo 완료가 아니다. frontend build output 업로드 후 UI smoke를 이어가야 한다. |
| Catalog thumbnail | `catalog-books.csv`의 `thumbnail_url`이 CloudFront `/book-thumbnails/*.png` 경로로 변경되었다. | catalog/cart 응답의 `thumbnailUrl`은 실제 이미지 파일이 아니라 CloudFront image URL 문자열이다. `<img src={thumbnailUrl}>`로 브라우저가 별도 요청한다. |
| thumbnail 정책 | 360권 고유 표지가 아니라 category별 placeholder PNG를 사용한다. | 같은 category 도서는 같은 thumbnail URL을 사용할 수 있다. 실제 도서 표지 수집/관리 기능은 없다. |
| `/api/*` routing | CloudFront `/api/*`는 EC2 Spring Boot backend로 전달된다. | CloudFront URL에서도 catalog/auth/order/payment API 호출이 가능하다. |
| Authorization / query 전달 | CloudFront API behavior는 `Authorization` header와 query string을 origin으로 전달한다. | 보호 API token header와 catalog `page`, `size`, `sort`, `keyword` 조건이 유지된다. |
| API cache | CloudFront `/api/*`는 cache disabled 기준이다. | API 응답이 CDN cache에 고정되는 흐름을 전제로 짜지 않는다. |
| Actuator | `/actuator/**`는 public demo/API surface가 아니다. | frontend에서 호출하지 않는다. public URL에서 actuator health JSON 200이 나오면 안 된다. |
| Swagger | Swagger/OpenAPI는 local 또는 EC2 direct 확인용이다. | CloudFront demo URL 기준으로 Swagger UI 연동을 기대하지 않는다. |
| Docker local | Docker Compose로 app + MySQL local reproduction 가능하다. | local 확인 시 `http://localhost:8080`을 사용한다. |
| Query / Index Audit | catalog 가격 정렬과 내 주문 목록 대표 조회 인덱스가 보강되었다. | API request/response contract는 바뀌지 않았고, list/search/sort 호출 방식은 유지된다. |
| 이메일 인증 | `POST /api/auth/email-verifications/send` 응답에 `debugCode`가 조건부로 포함될 수 있다. | local/demo 환경에서만 인증코드를 응답으로 확인할 수 있다. 기본값은 미노출이다. |
| 주문/결제/환불 | S22 이후 정산 락, 재고 동시성, payment ready fix가 반영되어 있다. | API path/DTO는 유지되지만, 재고 부족/상태 충돌 시 서버가 409 계열로 차단할 수 있다. |
| KakaoPay callback | `/api/payments/kakaopay/{approve/cancel/fail}` callback은 JSON body가 아니라 `302 Found` redirect 기준이다. | 프론트는 callback JSON을 파싱하지 않고 redirect 도착 페이지 기준으로 처리한다. |

### 1.3 CloudFront / frontend 연동 핵심
- CloudFront URL: `https://d1vitca2vy82q8.cloudfront.net`
- frontend build가 CloudFront/S3에 올라간 뒤에는 API base URL을 `/api`로 둔다.
- 예: `/api/catalog/books?page=0&size=10&sort=newest`
- EC2 direct URL은 backend smoke/debug 용도이며 frontend 코드에 hardcode하지 않는다.
- `book-thumbnails/` prefix는 catalog placeholder thumbnail asset 경로이므로 frontend upload 과정에서 삭제하거나 덮어쓰지 않는다.
- frontend production build output 업로드 시 `dist/` 또는 `build/` 폴더 자체가 아니라 그 안의 내용물을 S3 bucket root에 올린다.

### 1.4 email verification `debugCode` 요약
- `debugCode`는 local/demo 편의용 조건부 필드다.
- 설정값 `moonseo.email-verification.expose-code=true`일 때만 발송/재발송 응답에 포함될 수 있다.
- 기본값은 `false`이며, 운영 환경에서는 활성화하지 않는 전제다.
- 이미 인증 완료된 이메일에는 `debugCode`가 다시 노출되지 않는다.


## 2. 현재 붙을 수 있는 API 요약

### 2.1 프론트 실사용 가능 — Access Token Header 불필요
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

### 2.2 프론트 실사용 가능 — Access Token Header 필요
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
- `GET /api/users/{userId}/orders`
- `GET /api/users/{userId}/orders/{orderId}`
- `POST /api/users/{userId}/orders`
- `POST /api/users/{userId}/orders/{orderId}/cancel`
- `POST /api/users/{userId}/refunds`
- `POST /api/payments/ready`
- `POST /api/payments/approve`

### 2.3 외부 Provider / Callback용
- `GET /api/payments/kakaopay/approve`
- `GET /api/payments/kakaopay/cancel`
- `GET /api/payments/kakaopay/fail`
- `POST /api/payments/webhook`

### 2.4 인증/권한 확인용
- `GET /api/admin/auth-check`

### 2.5 프론트 실사용 대상이 아닌 확인용 경로
- Swagger UI: local / EC2 direct 확인용
- OpenAPI JSON: local / EC2 direct 확인용
- `/actuator/**`: local / dev / internal 확인용, public frontend API 아님
- CloudFront demo URL에서는 Swagger / Actuator를 frontend 연동 대상으로 보지 않는다.

---

## 3. 공통 규칙

### 3.1 Base URL

#### CloudFront demo 기준
```text
https://d1vitca2vy82q8.cloudfront.net
```

배포된 frontend가 같은 CloudFront domain에서 동작하면 API base URL은 아래처럼 둔다.

```text
/api
```

예시:
```http
GET /api/catalog/books?page=0&size=10&sort=newest
```

중요:
- frontend 코드에서 EC2 public DNS를 직접 hardcode하지 않는다.
- CloudFront `/api/*` behavior가 EC2 backend로 요청을 전달한다.
- CloudFront `/book-thumbnails/*`는 S3 정적 thumbnail asset을 제공한다.

#### local 개발 기준
```text
http://localhost:8080
```

#### EC2 direct smoke 기준
```text
http://ec2-43-200-44-251.ap-northeast-2.compute.amazonaws.com:8080
```

EC2 direct URL은 backend smoke/debug 용도다. frontend production code의 API base URL로 사용하지 않는다.

### 3.2 Swagger / OpenAPI
- local Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- local OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- EC2 direct Swagger UI: `http://ec2-43-200-44-251.ap-northeast-2.compute.amazonaws.com:8080/swagger-ui/index.html`
- EC2 direct OpenAPI JSON: `http://ec2-43-200-44-251.ap-northeast-2.compute.amazonaws.com:8080/v3/api-docs`

주의:
- CloudFront는 `/api/*`를 backend로 routing하고, root/static은 S3로 routing한다.
- 따라서 CloudFront demo URL 기준으로 `/swagger-ui/**`, `/v3/api-docs/**` 노출을 기대하지 않는다.

### 3.3 Content-Type
요청 body가 있는 API는 기본적으로 아래로 맞춘다.

```http
Content-Type: application/json
```

### 3.4 인증/토큰 표기 기준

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

### 3.5 토큰 사용 규칙
- 보호 API 호출 시: `accessToken` 사용
- 토큰 재발급 시: `refreshToken` 사용
- 로그아웃 시: `refreshToken` 사용
- refresh 성공 시: **기존 refreshToken 폐기 + 새 refreshToken으로 교체**
- logout 성공/실패와 별개로 클라이언트는 저장 중인 access/refresh token을 둘 다 즉시 삭제하는 쪽이 안전하다.

### 3.6 주문/결제 상태 코드

현재 API 응답에서 노출될 수 있는 주요 상태값은 아래와 같다.

| 구분 | 값 |
|---|---|
| `OrderStatusCode` | `PLACED`, `PAID`, `CANCELED` |
| `PaymentStatus` | `READY`, `SUCCESS`, `FAILED`, `CANCELED` |

---

## 4. 공통 에러 응답 형식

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

### 4.1 기본 details 공통 필드
- `requestId`
- `path`
- `method`
- `timestamp`

### 4.2 details.reason / details.errors 규칙
- 비즈니스 에러는 보통 `details.reason`을 사용한다.
- validation 에러는 `details.errors` 배열을 사용한다.
- `details.errors[].reason`은 사용자/개발자가 바로 읽을 수 있는 문장으로 내려온다.
- `details.errors[].rejectedValue`는 상황에 따라 `null`일 수 있다.

### 4.3 validation 에러일 때 추가 필드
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

### 4.4 잘못된 JSON 요청 본문 예시
```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다.",
  "details": {
    "requestId": "uuid",
    "path": "/api/users/1/profile",
    "method": "PATCH",
    "timestamp": "2026-05-29T12:34:56Z",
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

### 4.5 주요 에러 코드
| code | http status | 의미 |
|---|---:|---|
| `VALIDATION_ERROR` | 400 | 요청 형식/필드 검증 실패 |
| `AUTH_REQUIRED` | 401 | 인증 필요 / 로그인 실패 / 유효하지 않은 리프레시 토큰 |
| `FORBIDDEN` | 403 | 권한 부족 / 비활성 사용자 / 소유권 위반 |
| `NOT_FOUND` | 404 | 대상 없음 |
| `METHOD_NOT_ALLOWED` | 405 | 허용되지 않은 메서드 |
| `CONFLICT` | 409 | 중복/상태 충돌 |
| `STATE_INVALID` | 409 | 상태 전이 불가 |
| `PAYMENT_ERROR` | 502 | 결제 provider 연동 오류 |
| `IDEMPOTENCY_CONFLICT` | 409 | 멱등성/정산 충돌 |
| `INTERNAL_ERROR` | 500 | 서버 내부 오류 |

---

## 5. Access Token Header 불필요 API

## 5.1 이메일 인증 코드 발송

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
  "expiresAt": "2026-05-29T12:10:00",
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
  "expiresAt": "2026-05-29T12:10:00",
  "verifiedAt": null
}
```

### Success Response — local/demo에서 `debugCode` 노출 설정이 켜진 경우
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

### Success Response — 이미 인증 완료된 이메일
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

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- 인증 코드는 기본적으로 응답으로 내려오지 않는다. 단, local/demo 편의 설정이 켜진 경우 `debugCode`가 조건부로 포함될 수 있다.
- 이미 인증된 이메일에 다시 send를 호출해도 **실패가 아니라 200 응답**이 올 수 있다.
- `resent=true`는 재발송 케이스다.

---

## 5.2 이메일 인증 확인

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
  "confirmedAt": "2026-05-29T12:03:20"
}
```

### Success Response — 같은 코드 재확인
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": true,
  "confirmedAt": "2026-05-29T12:03:20"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `409 STATE_INVALID`

### 프론트 주의사항
- 같은 코드로 다시 confirm하면 **실패가 아니라 성공 + `alreadyConfirmed=true`** 가 올 수 있다.
- 잘못된 코드 / 만료 / 인증 요청 없음은 현재 `409 STATE_INVALID`로 처리된다.

---

## 5.3 회원가입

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

## 5.4 로그인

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

## 5.5 토큰 재발급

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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`

### 프론트 주의사항
- refresh 성공 시 **반드시 새 refreshToken으로 교체**해야 한다.
- 이전 refreshToken 재사용은 실패한다.
- accessToken만 교체하고 refreshToken을 그대로 두면 다음 흐름에서 깨질 수 있다.

---

## 5.6 로그아웃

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

## 5.7 Google OAuth2 로그인

현재 Google 소셜 로그인은 **backend 기준으로 구현됨**.  
다만 **프론트 SPA 친화적인 마무리 리다이렉트 구조는 아직 아니다.**

### 5.7.1 OAuth2 시작점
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

### 5.7.2 Google callback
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

## 5.8 공개 헬스체크

- **Method**: `GET`
- **Path**: `/api/health`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Success Response
```json
{
  "status": "OK",
  "timestamp": "2026-05-29T12:40:00Z"
}
```

### 확인 URL
- CloudFront: `https://d1vitca2vy82q8.cloudfront.net/api/health`
- local: `http://localhost:8080/api/health`
- EC2 direct: `http://ec2-43-200-44-251.ap-northeast-2.compute.amazonaws.com:8080/api/health`

---

## 5.9 카테고리 목록 조회

- **Method**: `GET`
- **Path**: `/api/catalog/categories`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요

### Success Response
```json
[
  {
    "categoryId": 1,
    "categoryName": "백엔드",
    "displayOrder": 10
  }
]
```

### 프론트 주의사항
- `displayOrder` 오름차순, 같은 값이면 id 오름차순 기준이다.

---

## 5.10 도서 목록 조회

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

### 실패 가능성
- `400 VALIDATION_ERROR`

### 프론트 주의사항
- 공개 목록에는 `ON_SALE`, `OUT_OF_STOCK` 도서만 노출된다.
- `HIDDEN` 도서는 목록/검색/상세에서 노출되지 않는다.
- `sort`가 허용값이 아니면 `400 VALIDATION_ERROR`가 발생한다.
- `thumbnailUrl`은 이미지 파일 본문이 아니라 CloudFront 정적 asset URL 문자열이다.
- 현재 demo catalog thumbnail은 category별 placeholder 이미지이며, 실제 도서별 고유 표지가 아니다.

---

## 5.11 도서 상세 조회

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

### 실패 가능성
- `404 NOT_FOUND`

### 프론트 주의사항
- `ON_SALE`, `OUT_OF_STOCK` 도서만 조회된다.
- `HIDDEN` 도서 또는 존재하지 않는 도서는 `404 NOT_FOUND`로 처리된다.
- `thumbnailUrl`은 CloudFront `/book-thumbnails/*.png` 경로를 가리킨다.

---

## 5.12 도서 검색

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

## 5.13 KakaoPay approve callback

- **Method**: `GET`
- **Path**: `/api/payments/kakaopay/approve`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요
- **용도**: KakaoPay redirect/callback 처리용

### Query Parameter
| field | type | required | rule |
|---|---|---|---|
| `orderNo` | string | Y | 주문 번호 |
| `pg_token` | string | Y | KakaoPay가 전달하는 승인 토큰 |

예시:
```http
GET /api/payments/kakaopay/approve?orderNo=ORDER-001&pg_token=token
```

### Success Response
- HTTP `302 Found`
- body 없음
- `Location` header로 프론트 성공 페이지 redirect

```http
HTTP/1.1 302 Found
Location: {frontendSuccessRedirectUri}?orderNo=ORDER-001
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `404 NOT_FOUND`
- `409 STATE_INVALID`
- `502 PAYMENT_ERROR`

### 프론트 주의사항
- 프론트가 일반 API처럼 호출하는 경로가 아니라 KakaoPay redirect/callback용 경로다.
- callback 내부에서 KakaoPay approve와 결제 정산까지 처리한다.
- 성공 시 payment는 `SUCCESS`, order는 `PAID`가 된다.
- 이미 성공 처리된 결제는 settled 상태를 검증한 뒤 성공 redirect로 수렴할 수 있다.
- 이 엔드포인트는 JSON 응답이 아니라 **302 redirect**다.

---

## 5.14 KakaoPay cancel callback

- **Method**: `GET`
- **Path**: `/api/payments/kakaopay/cancel`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요
- **용도**: KakaoPay 결제 취소 redirect/callback 수신

### Query Parameter
| field | type | required | rule |
|---|---|---|---|
| `orderNo` | string | Y | 주문 번호 |

### Success Response
- HTTP `302 Found`
- body 없음
- `Location` header로 프론트 취소 페이지 redirect

```http
HTTP/1.1 302 Found
Location: {frontendCancelRedirectUri}?orderNo=ORDER-001
```

### 프론트 주의사항
- KakaoPay 결제창에서 사용자가 취소했을 때 provider가 호출하는 경로다.
- 현재 READY 결제를 `FAILED`로 표시하고, PLACED 주문은 `CANCELED`로 전환한다.
- 이 엔드포인트는 JSON 응답이 아니라 **302 redirect**다.

---

## 5.15 KakaoPay fail callback

- **Method**: `GET`
- **Path**: `/api/payments/kakaopay/fail`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요
- **용도**: KakaoPay 결제 실패 redirect/callback 수신

### Query Parameter
| field | type | required | rule |
|---|---|---|---|
| `orderNo` | string | Y | 주문 번호 |

### Success Response
- HTTP `302 Found`
- body 없음
- `Location` header로 프론트 실패 페이지 redirect

```http
HTTP/1.1 302 Found
Location: {frontendFailRedirectUri}?orderNo=ORDER-001
```

### 프론트 주의사항
- KakaoPay 결제 실패 시 provider가 호출하는 경로다.
- READY 결제는 `FAILED`로 표시된다.
- 이 엔드포인트는 JSON 응답이 아니라 **302 redirect**다.

---

## 5.16 결제 webhook 수신

- **Method**: `POST`
- **Path**: `/api/payments/webhook`
- **Access Token Header**: 불필요
- **Refresh Token Body**: 불필요
- **용도**: 결제 provider/server-to-server webhook 수신

### Request Body
현재 구현은 raw JSON string을 그대로 받아 파싱한다.

| field | type | required | rule |
|---|---|---|---|
| `transactionId` | string | Y | 결제 준비 시 저장된 provider 거래 ID |
| `amount` | number | Y | 1 이상 정수, 저장된 결제 금액과 일치해야 함 |

```json
{
  "transactionId": "T1234567890",
  "amount": 46000
}
```

### Success Response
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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `404 NOT_FOUND`
- `409 STATE_INVALID`
- `409 IDEMPOTENCY_CONFLICT`
- `409 CONFLICT`

### 프론트 주의사항
- 프론트 직접 호출용 API가 아니다.
- `transactionId`로 결제 row를 찾고, `amount`가 저장된 결제 금액과 일치해야 정산된다.
- 성공 처리 시 payment는 `SUCCESS`, order는 `PAID`가 되고 재고 차감 및 inventory ledger가 기록된다.
- 이미 `SUCCESS` 처리된 결제는 settled 상태 검증 후 같은 결과를 반환할 수 있다.

---

## 6. Access Token Header 필요 API

## 6.1 본인 프로필 조회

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

## 6.2 본인 프로필 수정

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

## 6.3 배송지 생성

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

## 6.4 배송지 목록 조회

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

## 6.5 배송지 단건 조회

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

## 6.6 배송지 수정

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

## 6.7 배송지 삭제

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

## 6.8 장바구니 조회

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

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- 장바구니가 아직 없으면 `cartId: null`, `cartItems: []`로 반환된다.
- 빈 장바구니 조회만으로 cart row를 만들지는 않는다.
- 금액은 현재 계산 기준이 아니라 **장바구니 항목의 price snapshot 기준**이다.

---

## 6.9 장바구니 항목 추가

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

## 6.10 장바구니 항목 수량 수정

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

## 6.11 장바구니 항목 삭제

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

## 6.12 주문 목록 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/orders`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Query Parameter
| field | type | required | default | rule |
|---|---|---|---|---|
| `page` | number | N | `0` | 0 이상 |
| `size` | number | N | `20` | 1~50 권장 |

예시:
```http
GET /api/users/1/orders?page=0&size=20
```

### Success Response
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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`

### 프론트 주의사항
- 본인 주문만 조회할 수 있다.
- 목록은 최신 주문 우선 정렬이다.
- 상세 상품/결제/환불 정보는 단건 상세 API에서 조회한다.

---

## 6.13 주문 상세 조회

- **Method**: `GET`
- **Path**: `/api/users/{userId}/orders/{orderId}`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Success Response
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
      "titleSnapshot": "테스트 도서",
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

### 실패 가능성
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`

### 프론트 주의사항
- 본인 주문만 조회할 수 있다.
- 주문 상품은 주문 시점 snapshot 기준이다.
- `items[].orderItemId`는 환불 요청 시 사용한다.
- 결제 정보가 아직 없으면 `paymentSummary`가 `null`일 수 있다.
- 환불 이력이 없으면 `refunds`는 빈 배열이다.

---

## 6.14 장바구니 기반 주문 생성

- **Method**: `POST`
- **Path**: `/api/users/{userId}/orders`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `addressId` | number | Y | 양수 |
| `cartItemIds` | number[] | Y | 1개 이상, 각 값 양수, 중복 불가 |
| `memo` | string | N | max 255, trim 후 empty면 null 처리 |

```json
{
  "addressId": 1,
  "cartItemIds": [100, 101],
  "memo": "문 앞에 놔주세요"
}
```

### Success Response
- HTTP `201 Created`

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
      "titleSnapshot": "테스트 도서",
      "unitPrice": 23000,
      "quantity": 2,
      "subtotal": 46000,
      "currency": "KRW"
    }
  ]
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`
- `409 STATE_INVALID`

### 프론트 주의사항
- 본인 장바구니 항목만 주문할 수 있다.
- `cartItemIds`에 중복 값이 있으면 `400 VALIDATION_ERROR`다.
- 선택한 cart item이 모두 존재해야 한다.
- 주문 가능한 도서 상태는 `ON_SALE`만 허용된다.
- 주문 생성 시 금액은 cart item snapshot이 아니라 **현재 book.salePrice 기준으로 다시 계산**한다.
- 주문 생성이 성공하면 선택된 cart item은 삭제된다.
- 주문 생성 직후 주문 상태는 `PLACED`, 결제수단은 현재 `KAKAOPAY` 기준이다.

---

## 6.15 주문 취소

- **Method**: `POST`
- **Path**: `/api/users/{userId}/orders/{orderId}/cancel`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `reason` | string | N | max 255, 결제 후 취소에서는 실질적으로 환불 사유로 필요 |

```json
{
  "reason": "단순 변심"
}
```

### Success Response — 결제 전 취소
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

### Success Response — 결제 후 취소/full refund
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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`
- `409 STATE_INVALID`

### 프론트 주의사항
- `PLACED` 주문은 결제 전 취소로 처리된다.
- `PAID` 주문은 full refund를 생성하고 즉시 완료 처리한다.
- 이미 부분 환불 이력이 있는 주문은 전체 취소가 막힐 수 있다.
- 현재 취소 가능 상태는 `PLACED`, `PAID`다.

---

## 6.16 결제 준비

- **Method**: `POST`
- **Path**: `/api/payments/ready`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `orderId` | number | Y | 양수 |

```json
{
  "orderId": 1
}
```

### Success Response
```json
{
  "paymentId": 1,
  "orderId": 1,
  "paymentStatus": "READY",
  "redirectUrl": "https://mockup-pg-web.kakao.com/v1/xxxxxxxx"
}
```

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`
- `409 STATE_INVALID`
- `502 PAYMENT_ERROR`

### 프론트 주의사항
- 본인 주문만 결제 준비할 수 있다.
- 결제 준비는 `PLACED` 상태 주문에만 가능하다.
- 이미 `SUCCESS` 결제가 있는 주문은 다시 결제 준비할 수 없다.
- 기존 `READY` 결제가 하나 있으면 새 결제를 만들지 않고 기존 `paymentId`와 redirect URL을 반환한다.
- 최신 결제 상태가 `FAILED`인 경우에만 새 결제 준비 재시도가 가능하다.
- 성공 응답의 `redirectUrl`로 사용자를 이동시킨다.
- `approvalUrl`, `cancelUrl`, `failUrl`은 프론트가 request/response에서 다루는 필드가 아니다.
- local/mock payment ready raw payload에도 callback URL 필드는 저장되지 않는다. callback URL은 실제 KakaoPay provider ready 요청을 만들 때 서버 설정 기준으로 조립된다.

---

## 6.17 결제 승인

- **Method**: `POST`
- **Path**: `/api/payments/approve`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `paymentId` | number | Y | 양수 |

```json
{
  "paymentId": 1
}
```

### Success Response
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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`
- `409 STATE_INVALID`
- `409 IDEMPOTENCY_CONFLICT`
- `502 PAYMENT_ERROR`

### 프론트 주의사항
- 본인 주문의 결제만 승인할 수 있다.
- 결제 승인은 `READY` 상태 결제에만 가능하다.
- 주문은 `PLACED` 상태여야 한다.
- 이미 `SUCCESS` 처리된 결제는 결제/주문 정합성을 검증한 뒤 같은 성공 응답을 반환할 수 있다.
- 승인 성공 시 payment는 `SUCCESS`, order는 `PAID`가 된다.
- 승인 성공 시 주문 상품 재고가 차감되고 inventory ledger가 기록된다.
- provider 거래 ID 또는 금액이 저장된 결제 정보와 다르면 `IDEMPOTENCY_CONFLICT`가 발생할 수 있다.

---

## 6.18 환불 요청 생성

- **Method**: `POST`
- **Path**: `/api/users/{userId}/refunds`
- **Access Token Header**: 필요
- **Refresh Token Body**: 불필요

### Request Header
```http
Authorization: Bearer {accessToken}
```

### Request Body
| field | type | required | rule |
|---|---|---|---|
| `paymentId` | number | Y | 양수 |
| `reason` | string | Y | blank 불가, max 255 |
| `items` | array | Y | 1개 이상 |
| `items[].orderItemId` | number | Y | 양수, 중복 불가 |
| `items[].quantity` | number | Y | 1 이상, 주문 수량/누적 환불 수량 초과 불가 |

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

### Success Response
- HTTP `201 Created`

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

### 실패 가능성
- `400 VALIDATION_ERROR`
- `401 AUTH_REQUIRED`
- `403 FORBIDDEN`
- `404 NOT_FOUND`
- `409 CONFLICT`

### 프론트 주의사항
- `SUCCESS` 결제만 환불 요청할 수 있다.
- 금액과 통화는 서버 원장 기준으로 계산된다.
- `REQUESTED`, `PROCESSING`, `COMPLETED` 상태 환불은 누적 환불 계산에 포함된다.
- `FAILED` 환불은 누적 계산에서 제외된다.
- 같은 주문 상품을 중복으로 요청할 수 없다.
- 누적 환불 수량은 주문 수량을 초과할 수 없다.
- 누적 환불 금액은 결제 금액을 초과할 수 없다.

---

## 6.19 관리자 auth-check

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

## 7. 프론트 전달용 핵심 메모

### 7.1 지금 바로 붙을 핵심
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
- 장바구니 기반 주문 생성
- 내 주문 목록/상세 조회
- 주문 취소
- KakaoPay 결제 준비/승인
- KakaoPay approve/cancel/fail callback 수신
- 결제 webhook 수신
- 환불 요청 생성

### 7.2 프론트에서 바로 기억할 것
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
11. order 생성 금액은 cart item snapshot이 아니라 현재 book.salePrice 기준으로 다시 계산된다.
12. order 생성 성공 시 선택된 cart item은 삭제된다.
13. order 상세의 `orderItemId`는 환불 요청에 사용한다.
14. payment ready 성공 후 `redirectUrl`로 이동한다.
15. payment approve 성공 시 order는 `PAID`, payment는 `SUCCESS`가 된다.
16. KakaoPay approve/cancel/fail callback은 JSON 응답이 아니라 `302 redirect`다.
17. 주문 취소는 `PLACED`면 결제 전 취소, `PAID`면 full refund 흐름으로 처리된다.
18. 환불 금액/통화는 서버 원장 기준이며, 누적 환불 수량/금액 초과는 차단된다.
19. CloudFront 배포 기준 frontend API base URL은 `/api`다.
20. EC2 public DNS는 frontend code에 직접 hardcode하지 않는다.
21. Catalog `thumbnailUrl`은 CloudFront 정적 asset URL이며, 이미지 파일은 브라우저가 별도로 요청한다.
22. 현재 thumbnail은 category별 placeholder 이미지이며, 실제 도서별 고유 표지가 아니다.
23. `/actuator/**`는 frontend에서 호출하지 않는다.

---

## 8. CloudFront / S3 프론트 배포 메모

### 8.1 CloudFront 기준 frontend API base URL
- CloudFront URL: `https://d1vitca2vy82q8.cloudfront.net`
- 배포된 frontend code에서는 API base URL을 `/api`로 둔다.
- EC2 public DNS를 frontend code에 직접 넣지 않는다.
- `/api/*` 요청은 CloudFront에서 EC2 backend로 전달된다.
- `/book-thumbnails/*` 요청은 CloudFront에서 S3 정적 asset으로 처리된다.

### 8.2 frontend build output 업로드 규칙
- S3에 올리는 것은 source code가 아니라 production build output의 내용물이다.
- Vite면 보통 `dist/`, CRA면 보통 `build/` 폴더가 생긴다.
- S3 bucket에는 `dist/` 또는 `build/` 폴더 자체를 중첩해서 올리지 않는다.
- 그 폴더 안의 내용물을 bucket root에 업로드한다.
- `index.html`은 bucket root에 있어야 한다.
- `src/`, `node_modules/`, `.env`, 개발용 source/config 파일은 업로드하지 않는다.
- `book-thumbnails/` prefix는 삭제하거나 덮어쓰지 않는다.
- 이전 화면이 계속 보이면 CloudFront invalidation을 수행할 수 있다.

### 8.3 CloudFront에서 기대하지 않는 경로
- `/actuator/**`는 public frontend/API 경로가 아니다.
- `/swagger-ui/**`, `/v3/api-docs/**`는 CloudFront demo URL 기준 frontend 연동 대상이 아니다.
- Swagger/OpenAPI 확인은 local 또는 EC2 direct URL 기준으로 한다.

### 8.4 thumbnail 표시 흐름
- Catalog API는 image binary를 반환하지 않는다.
- API 응답의 `thumbnailUrl`은 CloudFront image URL 문자열이다.
- frontend는 이 값을 `<img src={thumbnailUrl}>` 형태로 사용한다.
- 브라우저가 해당 URL로 다시 요청해 S3/CloudFront 정적 이미지를 받아 표시한다.

---

## 9. 빠른 요약 표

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
| GET | `/api/payments/kakaopay/approve` | 불필요 | 불필요 | KakaoPay approve callback, 302 redirect |
| GET | `/api/payments/kakaopay/cancel` | 불필요 | 불필요 | KakaoPay cancel callback, 302 redirect |
| GET | `/api/payments/kakaopay/fail` | 불필요 | 불필요 | KakaoPay fail callback, 302 redirect |
| POST | `/api/payments/webhook` | 불필요 | 불필요 | provider webhook |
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
| GET | `/api/users/{userId}/orders` | 필요 | 불필요 | 내 주문 목록 |
| GET | `/api/users/{userId}/orders/{orderId}` | 필요 | 불필요 | 주문 상세 |
| POST | `/api/users/{userId}/orders` | 필요 | 불필요 | 장바구니 기반 주문 생성 |
| POST | `/api/users/{userId}/orders/{orderId}/cancel` | 필요 | 불필요 | 주문 취소 |
| POST | `/api/payments/ready` | 필요 | 불필요 | KakaoPay 결제 준비 |
| POST | `/api/payments/approve` | 필요 | 불필요 | KakaoPay 결제 승인 |
| POST | `/api/users/{userId}/refunds` | 필요 | 불필요 | 환불 요청 생성 |
| GET | `/api/admin/auth-check` | 필요 | 불필요 | 관리자 권한 확인 |

---
