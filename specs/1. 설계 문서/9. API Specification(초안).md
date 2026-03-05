# 9. API Specification

## 0. 공통 규칙

### Base

- Base URL: `/api`
- Content-Type: `application/json`
- Auth: `Authorization: Bearer <accessToken>` (JWT)

### 인증/권한

- Public: 인증 불필요
- Member: 로그인 필요
- Admin: 관리자 권한 필요 (`/api/admin/**`)

### 응답 공통 형태

- Success: HTTP 2xx + 데이터
- Error: HTTP 4xx/5xx + `{ code, message, details }`

### 주요 에러 코드

- `AUTH_REQUIRED` 401
- `FORBIDDEN` 403
- `VALIDATION_ERROR` 400
- `NOT_FOUND` 404
- `CONFLICT` 409 (유니크 충돌 등)
- `STATE_INVALID` 409 (상태 전이 불가)
- `PAYMENT_ERROR` 502/409 (PG 처리 실패/검증 실패)
- `IDEMPOTENCY_CONFLICT` 409 (중복 처리)

---

## 1. Auth

> 정책: 이메일 인증 완료 후에만 계정 생성
> 

---

### 1.1 이메일 인증 코드 발송

**POST** `/auth/email-verifications` (Public)

Request

```json
{ "email": "user@example.com", "purpose": "SIGNUP|RESET_PASSWORD" }
```

Response 202

```json
{ "sent": true }
```

---

### 1.2 이메일 인증 코드 확인

**POST** `/auth/email-verifications/confirm` (Public)

Request

```json
{ "email": "user@example.com", "code": "123456", "purpose": "SIGNUP|RESET_PASSWORD" }
```

Response 200

```json
{ "verified": true }
```

Notes

- `purpose=SIGNUP` 인증 성공은 **회원가입 가능 상태**를 의미한다.
- `purpose=RESET_PASSWORD` 인증 성공은 **비밀번호 재설정 가능 상태**를 의미한다.

---

### 1.3 회원가입 (이메일)

**POST** `/auth/signup` (Public)

Request

```json
{
  "email": "user@example.com",
  "password": "string",
  "displayName": "string",
  "contact": "010-0000-0000"
}
```

Response 201

```json
{ "userId": 1 }
```

Notes

- **선행조건:** `purpose=SIGNUP`으로 이메일 인증이 완료된 상태여야 한다.
- 선행조건 미충족 시: 409(또는 400)로 처리한다.

---

### 1.4 로그인 (이메일/비밀번호)

**POST** `/auth/login` (Public)

Request

```json
{ "email": "user@example.com", "password": "string" }
```

Response 200

```json
{
  "tokenPair": { "accessToken": "jwt", "refreshToken": "jwt" },
  "user": { "id": 1, "email": "user@example.com", "displayName": "string", "status": "ACTIVE" }
}
```

### 1.5 로그아웃 (리프레시 토큰 revoke)

**POST** `/auth/logout` (Member)

Request

```json
{ "refreshToken": "jwt" }
```

Response 204

### 1.6 토큰 재발급 (rotation)

**POST** `/auth/refresh` (Public)

Request

```json
{ "refreshToken": "jwt" }
```

Response 200

```json
{ "tokenPair": { "accessToken": "jwt", "refreshToken": "jwt" } }
```

---

### 1.7 비밀번호 재설정 요청

**POST** `/auth/password-reset/request` (Public)

Request

```json
{ "email": "user@example.com" }
```

Response 202

```json
{ "requested": true }
```

Notes

- 존재/비존재 동일 응답 권장(Enumeration 방지)

### 1.8 비밀번호 재설정 확정

**POST** `/auth/password-reset/confirm` (Public)

Request

```json
{ "email": "user@example.com", "code": "123456", "newPassword": "string" }
```

Response 204

---

### 1.9 소셜 로그인 시작/콜백 (GOOGLE 등)

**GET** `/auth/oauth2/{provider}/redirect` (Public)

- provider: `google` 등
    
    Response 302 (provider authorization url)
    

**GET** `/auth/oauth2/{provider}/callback` (Public)

Query: `code`, `state`

Response 200

```json
{
  "tokenPair": { "accessToken": "jwt", "refreshToken": "jwt" },
  "user": { "id": 1, "email": "user@example.com", "displayName": "string" },
  "profileCompleted": false
}
```

### 1.10 소셜 추가정보 입력(프로필 완료)

**POST** `/users/me/profile-completion` (Member)

Request

```json
{
  "displayName": "string",
  "contact": "010-0000-0000",
  "birthDate": "1997-01-01",
  "gender": "M|F|OTHER|UNKNOWN"
}
```

Response 200

```json
{ "profileCompleted": true }
```

---

## 2. Users & Addresses

### 2.1 내 정보 조회

**GET** `/users/me` (Member)

Response 200

```json
{
  "id": 1,
  "email": "user@example.com",
  "displayName": "string",
  "contact": "010-0000-0000",
  "status": "ACTIVE",
  "birthDate": "1997-01-01",
  "gender": "M"
}
```

### 2.2 내 정보 수정

**PATCH** `/users/me` (Member)

Request

```json
{ "displayName": "string", "contact": "010-0000-0000", "birthDate": "1997-01-01", "gender": "M|F|OTHER|UNKNOWN" }
```

Response 200 (updated user)

### 2.3 비밀번호 변경

**POST** `/users/me/change-password` (Member)

Request

```json
{ "currentPassword": "string", "newPassword": "string" }
```

Response 204

### 2.4 회원 탈퇴(상태 WITHDRAWN)

**POST** `/users/me/withdraw` (Member)

Response 204

---

### 2.5 배송지 목록

**GET** `/users/me/addresses` (Member)

Response 200

```json
{ "items": [ { "id": 1, "recipient": "string", "phone": "010...", "zip": "string", "addr1": "string", "addr2": "string", "isDefaultShipping": true } ] }
```

### 2.6 배송지 추가 (기본 배송지 1개 포함 총 4개 정책)

**POST** `/users/me/addresses` (Member)

Request

```json
{
  "recipient": "string",
  "phone": "010-0000-0000",
  "zip": "string",
  "addr1": "string",
  "addr2": "string",
  "isDefaultShipping": true
}
```

Response 201

```json
{ "id": 1 }
```

### 2.7 배송지 수정

**PATCH** `/users/me/addresses/{addressId}` (Member)

Request (부분 수정)

```json
{ "recipient": "string", "phone": "010...", "addr1": "string", "addr2": "string", "isDefaultShipping": false }
```

Response 200

### 2.8 배송지 삭제

**DELETE** `/users/me/addresses/{addressId}` (Member)

Response 204

---

## 3. Categories & Books

### 3.1 카테고리 트리 조회

**GET** `/categories` (Public)

Response 200

```json
{ "items": [ { "id": 1, "name": "문학", "parentId": null }, { "id": 2, "name": "소설", "parentId": 1 } ] }
```

### 3.2 도서 검색/목록

**GET** `/books` (Public)

Query

- `q` (keyword)
- `categoryId`
- `sort` = `RELEVANCE|PUBLISHED_AT|PRICE_ASC|PRICE_DESC|TITLE`
- `page`, `size`
    
    Response 200
    

```json
{
  "items": [
    { "id": 10, "title": "string", "author": "string", "publisher": "string", "isbn13": "978...", "price": 15000, "salePrice": 12000, "status": "ON_SALE", "stockQty": 12, "publishedAt": "2024-01-01" }
  ],
  "page": 0, "size": 20, "total": 123
}
```

### 3.3 도서 상세

**GET** `/books/{bookId}` (Public)

Response 200 (상세 + 설명/이미지 등)

---

## 4. Cart

### 4.1 내 장바구니 조회

**GET** `/cart` (Member)

Response 200

```json
{
  "id": 1,
  "items": [
    { "bookId": 10, "qty": 2, "priceSnapshot": 12000, "currentSalePrice": 13000, "diff": 1000 }
  ]
}
```

### 4.2 장바구니 담기

**POST** `/cart/items` (Member)

Request

```json
{ "bookId": 10, "qty": 2 }
```

Response 201

### 4.3 장바구니 수량 변경

**PATCH** `/cart/items/{bookId}` (Member)

Request

```json
{ "qty": 3 }
```

Response 200

### 4.4 장바구니 아이템 삭제

**DELETE** `/cart/items/{bookId}` (Member)

Response 204

### 4.5 장바구니 비우기

**DELETE** `/cart/items` (Member)

Response 204

---

## 5. Orders

### 5.1 주문 생성 (장바구니/바로구매 공통)

**POST** `/orders` (Member)

Request

```json
{
  "addressId": 1,
  "paymentMethodId": 1,
  "memo": "문 앞에 두세요",
  "currency": "KRW",
  "items": [ { "bookId": 10, "qty": 2 } ]
}
```

Response 201

```json
{ "orderId": 1001, "orderNo": "20260125-000001", "status": "PLACED", "payAmount": 24000 }
```

Notes

- 주소 스냅샷은 server-filled(클라이언트 snapshot 무시)
- 주문 아이템은 `title_snapshot`, `unit_price/sale_price_snapshot` 저장(반정규화)

### 5.2 내 주문 목록

**GET** `/orders` (Member)

Query: `status`, `from`, `to`, `page`, `size`

Response 200 (summary list)

### 5.3 내 주문 상세

**GET** `/orders/{orderId}` (Member)

Response 200

```json
{
  "id": 1001,
  "orderNo": "20260125-000001",
  "status": "PAID",
  "currency": "KRW",
  "itemsAmount": 24000,
  "shippingFee": 0,
  "taxAmount": 0,
  "discountAmount": 0,
  "payAmount": 24000,
  "items": [ { "orderItemId": 5001, "bookId": 10, "titleSnapshot": "string", "qty": 2, "salePriceSnapshot": 12000, "subtotal": 24000 } ],
  "payment": { "status": "SUCCESS", "transactionId": "pg-...", "paidAt": "2026-01-25T10:00:00Z", "amount": 24000, "currency": "KRW" },
  "shipment": { "status": "READY", "carrier": "CJ", "trackingNo": "123", "trackingLink": "..." },
  "refunds": [ { "status": "REQUESTED", "amount": 12000 } ]
}
```

### 5.4 주문 취소(결제 전) — CANCELED

**POST** `/orders/{orderId}/cancel` (Member)

Response 200

```json
{ "status": "CANCELED" }
```

Notes

- 정책: `CANCELED`는 결제 전 취소만 의미

---

## 6. Payments (KakaoPay Sandbox)

### 6.1 결제 준비(결제 요청 생성/리다이렉트 URL 반환)

**POST** `/payments/ready` (Member)

Request

```json
{ "orderId": 1001 }
```

Response 200

```json
{ "redirectUrl": "https://...", "tid": "T123...", "paymentId": 9001 }
```

### 6.2 결제 승인(리다이렉트 후 pg_token 처리)

**POST** `/payments/approve` (Member)

Request

```json
{ "orderId": 1001, "pgToken": "string" }
```

Response 200

```json
{ "paymentId": 9001, "status": "SUCCESS", "paidAt": "2026-01-25T10:00:00Z" }
```

### 6.3 결제 웹훅(서버-서버 검증)

**POST** `/payments/webhook/kakao` (Public, but signature/secret 검증 필수)

Request: PG payload(JSON)

Response 200

```json
{ "received": true }
```

Notes

- idempotency 핵심: `transaction_id` unique 기반 중복 처리 방지
- webhook-first / redirect-first 케이스 모두 안전하게

---

## 7. Refunds (부분 환불 포함)

### 7.1 환불 요청(결제 SUCCESS 이후, 출고 전 취소/부분환불/반품 등)

**POST** `/refunds` (Member)

Request

```json
{
  "paymentId": 9001,
  "reason": "string",
  "amount": 12000,
  "items": [ { "orderItemId": 5001, "qty": 1, "amount": 12000 } ]
}
```

Response 201

```json
{ "refundId": 7001, "status": "REQUESTED" }
```

Validation (정책)

- qty>0, amount>=0
- 누적 환불 수량 ≤ 주문 수량
- sum(items.amount) == refund.amount
- total refunded ≤ payment.amount

### 7.2 환불 상세

**GET** `/refunds/{refundId}` (Member)

Response 200 (refund + items)

### 7.3 환불 목록(내 환불)

**GET** `/refunds` (Member)

Query: `status`, `page`, `size`

Response 200

---

## 8. Shipment (Member 조회 중심)

### 8.1 배송 조회(주문 기준)

**GET** `/orders/{orderId}/shipment` (Member)

Response 200

```json
{ "status": "READY", "carrier": "CJ", "trackingNo": "123", "trackingLink": "..." }
```

---

## 9. Wishlist

### 9.1 위시리스트 조회

**GET** `/wishlist` (Member)

Response 200

```json
{ "items": [ { "bookId": 10, "title": "string", "salePrice": 12000 } ] }
```

### 9.2 위시리스트 추가

**POST** `/wishlist` (Member)

Request

```json
{ "bookId": 10 }
```

Response 201

### 9.3 위시리스트 삭제

**DELETE** `/wishlist/{bookId}` (Member)

Response 204

---

## 10. Reviews

### 10.1 리뷰 작성(구매자만)

**POST** `/books/{bookId}/reviews` (Member)

Request

```json
{ "rating": 5, "content": "string" }
```

Response 201

```json
{ "reviewId": 8001 }
```

### 10.2 리뷰 수정(작성자만)

**PATCH** `/reviews/{reviewId}` (Member)

Request

```json
{ "rating": 4, "content": "string" }
```

Response 200

### 10.3 리뷰 삭제(하드 삭제)

**DELETE** `/reviews/{reviewId}` (Member)

Response 204

### 10.4 도서 리뷰 목록

**GET** `/books/{bookId}/reviews` (Public)

Query: `page`, `size`, `sort`

Response 200

---

## 11. Notice / FAQ

### 11.1 공지 목록/검색/핀

**GET** `/notices` (Public)

Query: `q`, `pinned`, `page`, `size`

Response 200

### 11.2 공지 상세

**GET** `/notices/{noticeId}` (Public)

### 11.3 FAQ 목록/검색

**GET** `/faqs` (Public)

Query: `q`, `page`, `size`

### 11.4 FAQ 상세

**GET** `/faqs/{faqId}` (Public)

---

## 12. Inquiry (1:1 문의 + 첨부)

### 12.1 문의 목록(내 문의)

**GET** `/inquiries` (Member)

Query: `status`, `page`, `size`

Response 200

### 12.2 문의 생성

**POST** `/inquiries` (Member)

Request

```json
{ "title": "string", "content": "string", "fileIds": [1,2] }
```

Response 201

```json
{ "inquiryId": 6001, "status": "PENDING" }
```

### 12.3 문의 상세

**GET** `/inquiries/{inquiryId}` (Member)

Response 200 (inquiry + answer if exists)

---

## 13. Files (첨부 업로드)

### 13.1 파일 업로드(메타 반환)

**POST** `/files` (Member)

- multipart/form-data (권장) 또는 presigned URL 방식(선택)
    
    Response 201
    

```json
{ "fileId": 1, "checksum": "sha256...", "url": "https://..." }
```

Notes

- owner_type/owner_id 연결은 각 도메인 생성 시 연동(Notice/Inquiry 등)

---

# ADMIN API

## A0. Admin 공통

- Base: `/api/admin`
- Auth: Admin only
- 원칙:
    - **Payment는 관리자 직접 상태 변경/삭제 불가**
    - **OrderStatus는 관리자 임의 변경 금지**
        - `PAID`는 **결제 SUCCESS 처리 트랜잭션에서만** 전이
        - `CANCELED`는 **결제 전 취소**에서만 전이
    - 상태 변경이 필요한 구간은 **Shipment(물류)** / **Refund(금전 취소)**의 전이 요청(처리 API)로 처리한다.

---

## A1. Admin: Books & Categories

### A1.1 카테고리 생성/수정/삭제

**POST** `/admin/categories`

**PATCH** `/admin/categories/{categoryId}`

**DELETE** `/admin/categories/{categoryId}`

### A1.2 도서 생성/수정/상태 변경

**POST** `/admin/books`

**PATCH** `/admin/books/{bookId}`

**POST** `/admin/books/{bookId}/status` (status: `ON_SALE|OUT_OF_STOCK|HIDDEN`)

### A1.3 CSV Import

**POST** `/admin/books/import`

- multipart CSV

### A1.4 외부 API(google books) 검색/가져오기

**GET** `/admin/books/external/google` (query)

**POST** `/admin/books/external/google/import` (externalId 등)

---

## A2. Admin: Orders / Shipments / Payments / Refunds

### A2.1 주문 목록 / 상세

**GET** `/admin/orders`

Query: `status(PLACED|PAID|CANCELED)`, `userId`, `from`, `to`, `page`, `size`

**GET** `/admin/orders/{orderId}`

> Note
> 
> - Admin은 **OrderStatus를 “임의 전이”시키지 않는다.**
> - `PAID`는 결제 성공에 의해, `CANCELED`는 결제 전 취소에 의해 결정된다.

---

### A2.2 주문 취소(결제 전) — CANCELED

**POST** `/admin/orders/{orderId}/cancel`

Response 200

```json
{ "status": "CANCELED", "canceledAt": "2026-01-25T10:00:00Z" }
```

Notes

- **허용 조건**
    - `Order.status == PLACED`
    - 해당 주문에 `success_flag = true` 인 Payment 없음(= 결제 성공 이력 없음)
- **금지**
    - `PAID` 주문 취소(이 경우는 Refund로만 처리)

---

### A2.3 결제(Payment) 조회 전용

**GET** `/admin/payments`

Query: `orderId`, `status(READY|SUCCESS|FAILED|CANCELED)`, `from`, `to`, `page`, `size`

**GET** `/admin/payments/{paymentId}`

Notes

- **Payment.status는 관리자 직접 변경/삭제 불가**
- `CANCELED`는 **전액 환불 완료 조건**이 충족될 때 서비스가 자동 판정하여 전이됨
    - `SUM(refunds.amount where status=COMPLETED) == payment.amount`

---

### A2.4 출고(배송) 생성/수정/상태 전이

### A2.4.1 Shipment 생성(주문당 1건)

**POST** `/admin/orders/{orderId}/shipment`

Request

```json
{ "carrier": "CJ|LOGEN|POST|HANJIN", "trackingNo": "123", "status": "READY" }
```

Response 201

```json
{ "shipmentId": 1, "status": "READY" }
```

Notes

- **허용 조건**
    - `Order.status == PAID`
    - 해당 주문에 기존 `Shipment` 없음(주문당 1건)
- 생성 시 status는 **READY 고정 권장**(처음부터 SHIPPED로 만들지 않음)

### A2.4.2 Shipment 수정(운송장/택배사 등)

**PATCH** `/admin/shipments/{shipmentId}`

Request

```json
{ "carrier": "CJ|LOGEN|POST|HANJIN", "trackingNo": "123" }
```

Response 200

### A2.4.3 Shipment 상태 전이

**POST** `/admin/shipments/{shipmentId}/status`

Request

```json
{ "status": "READY|SHIPPED|DELIVERED|RETURNED" }
```

Response 200

```json
{ "status": "SHIPPED" }
```

Allowed(정책)

- `READY → SHIPPED → DELIVERED`
- `DELIVERED → RETURNED`

---

## A2.5 환불(Refund) 목록/상세/처리

### A2.5.1 환불 목록/상세

**GET** `/admin/refunds`

Query: `status(REQUESTED|PROCESSING|COMPLETED|FAILED)`, `from`, `to`, `page`, `size`

**GET** `/admin/refunds/{refundId}`

---

### A2.5.2 환불 처리(처리 API 기반)

**POST** `/admin/refunds/{refundId}/process`

Request

```json
{ "refundAction": "APPROVE|COMPLETE|FAIL" }
```

Response 200

```json
{ "status": "PROCESSING" }
```

refundAction 의미(정책)

- `APPROVE`
    - `REQUESTED → PROCESSING`
    - (PG 환불 요청 트리거/검증 시작)
- `COMPLETE`
    - `PROCESSING → COMPLETED`
    - `Refund.processed_at` 세팅
    - `InventoryLedger` 기록
    - 전액 환불이면 서비스가 **Payment.status = CANCELED 자동 전이**
        - 판정 기준: `SUM(refunds.amount where status=COMPLETED) == payment.amount`
- `FAIL`
    - `REQUESTED → FAILED` 또는 `PROCESSING → FAILED`

InventoryLedger 규칙(정정 반영)

- 출고 전 무효화 환불: `reason_code = VOID`, `+qty`
- 출고 이후 반품 환불: `reason_code = RETURN`, `+qty`

409 (Conflict)

- 허용되지 않은 전이 요청은 409로 차단한다.
    - 예) `REQUESTED` 상태에서 `COMPLETE` 요청
    - 예) `COMPLETED` 상태에서 `APPROVE/FAIL` 요청

Notes

- Admin은 **Payment를 직접 변경/취소 처리하지 않는다.**
- “결제 SUCCESS 이후 출고 전 취소”도
    - `OrderStatus = PAID` 유지
    - `Refund + InventoryLedger(VOID)`로만 처리한다.

---

## A3. Admin: Inventory

### A3.1 재고 원장 조회

**GET** `/admin/inventory/ledger`

Query: `bookId`, `reasonCode(ORDER|VOID|RETURN|MANUAL)`, `from`, `to`, `page`, `size`

### A3.2 재고 수동 조정(원장 기록)

**POST** `/admin/inventory/adjust`

Request

```json
{ "bookId": 10, "changeQty": 5, "reasonCode": "MANUAL", "memo": "string" }
```

Response 201

---

## A4. Admin: Users / Roles

### A4.1 회원 목록/상세

**GET** `/admin/users`

**GET** `/admin/users/{userId}`

### A4.2 역할 부여/회수(ADMIN)

**POST** `/admin/users/{userId}/roles`

Request

```json
{ "role": "ADMIN" }
```

---

## A5. Admin: Notices / FAQs / Inquiries

### A5.1 공지 CRUD

**POST** `/admin/notices`

**PATCH** `/admin/notices/{noticeId}`

**DELETE** `/admin/notices/{noticeId}`

**POST** `/admin/notices/{noticeId}/pin`

### A5.2 FAQ CRUD

**POST** `/admin/faqs`

**PATCH** `/admin/faqs/{faqId}`

**DELETE** `/admin/faqs/{faqId}`

### A5.3 문의 답변

**GET** `/admin/inquiries`

**GET** `/admin/inquiries/{inquiryId}`

**POST** `/admin/inquiries/{inquiryId}/answer`

Request

```json
{ "content": "string" }
```

Response 201

```json
{ "status": "ANSWERED" }
```

---

## A6. Admin: Stats

### A6.1 매출 통계(뷰 기반)

**GET** `/admin/stats/sales`

Query: `from`, `to`, `groupBy=DAY|MONTH|CATEGORY|BOOK`

Response 200 (`sales_stats` 기반)

---

## A7. AdminLog

### A7.1 감사 로그 조회

**GET** `/admin/logs`

Query: `action`, `entityType`, `from`, `to`, `page`, `size`

---

# 부록: Status Codes

- OrderStatusCode (lookup): `PLACED | PAID | CANCELED`
- ShipmentStatusCode (lookup): `READY | SHIPPED | DELIVERED | RETURNED`
- PaymentStatus (enum-string): `READY | SUCCESS | FAILED | CANCELED`
- RefundStatus (enum-string): `REQUESTED | PROCESSING | COMPLETED | FAILED`
- InventoryReasonCode (enum-string): `ORDER | VOID | RETURN | MANUAL`
- ShipmentCarrierCode (enum-string): `CJ | LOGEN | POST | HANJIN`
- AdminAction (code-only): `CREATE | UPDATE | DELETE | APPROVE`

---