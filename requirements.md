# 요구사항 요약

> Requirements Summary

이 문서는 Moonseo Bookstore Backend의 현재 공개 구현 범위에 해당하는 핵심 요구사항을 요약한다.

원본 `requirements.csv`의 전체 항목을 그대로 나열하지 않고, 현재 코드와 공개 README에서 설명하는 기능을 중심으로 정리한다. 초기 설계나 물리 schema에 남아 있어도 현재 구현 설명으로 오해될 수 있는 항목은 별도 구현 요구사항에서 제외하고 [확장 보류 범위](./reserved-scope.md)로 분리한다.

---

## 1. 현재 구현 요구사항 요약

| 영역 | 현재 요구사항 |
|---|---|
| 시스템 | `/api/health` public 확인, 공통 오류 응답, 인증 / 권한 경계 구분 |
| 인증 / 회원 | 이메일 인증, 일반 회원가입, 일반 로그인, JWT access / refresh token, refresh token 재발급과 revoke, Google OAuth2 backend login |
| 프로필 / 주소 | 본인 프로필 조회 / 수정, 주소 등록 / 조회 / 수정 / 삭제, 기본 배송지 정책 유지 |
| 카탈로그 | 카테고리 조회, 도서 목록 / 상세 조회, 도서 검색, pagination / sort, `HIDDEN` 도서 public 조회 제외 |
| 장바구니 | 본인 장바구니 조회, 담기, 수량 수정, 삭제, 동일 도서 수량 병합 |
| 주문 | 본인 장바구니 항목과 본인 주소를 기준으로 주문 생성, 주문 상품 snapshot 저장, 본인 주문 목록 / 상세 조회, 결제 전 주문 취소 |
| 결제 | KakaoPay ready, 사용자 approve API, redirect callback, webhook, 동일 거래 성공 이벤트의 `transaction_id` 기준 멱등 처리 |
| 환불 | 본인 결제의 환불 요청 생성, 환불 수량 / 금액 누적 검증, 환불 완료 / 실패 처리 |
| 재고 원장 | 결제 성공 시 `ORDER` 원장과 재고 차감, 환불 완료 시 `VOID` 원장과 재고 복구 |
| 조회 점검 | 대표 조회 3개에 대한 Query / Index Audit와 Flyway index migration |
| 실행 재현 | Docker Compose local reproduction, EC2 / RDS / CloudFront / S3 / nginx 기반 dev demo runtime |

---

## 2. 거래 흐름 핵심 요구사항

### 2.1 서버 기준 금액

클라이언트가 주문 / 결제 / 환불 금액을 결정하지 않는다.

```text
Cart price snapshot = 장바구니 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

주문 생성 시 `cart_items.price_snapshot`은 그대로 신뢰하지 않고, 서버가 현재 `books.sale_price` 기준으로 `orders.items_amount`, `orders.pay_amount`, `order_items.unit_price`, `order_items.subtotal`을 계산한다.

### 2.2 주문 생성

주문 생성은 로그인한 사용자의 선택 장바구니 항목과 주소를 기준으로 처리한다.

- 선택한 `cartItemIds`는 로그인한 본인의 장바구니 항목이어야 한다.
- `addressId`는 로그인한 본인의 주소여야 한다.
- 주문 가능한 도서는 `BookStatusCode.ON_SALE`인 도서다.
- 주문 생성 직후 `Order.status`는 `PLACED`다.
- 주문 상품은 주문 시점의 제목, 가격, 수량 snapshot을 가진다.
- 주문 생성 성공 시 선택한 장바구니 항목만 삭제한다.
- `PLACED` 단계에서는 재고를 차감하지 않고, `InventoryLedger ORDER`도 기록하지 않는다.

### 2.3 결제 ready / approve / callback / webhook

결제 ready는 로그인한 본인의 `PLACED` 주문에 대해서만 허용한다.

- 결제 금액은 `orders.pay_amount`를 사용한다.
- 최초 ready 성공 시 `Payment.status = READY`로 저장한다.
- 같은 주문에 기존 `READY` Payment가 있으면 새 결제 시도를 만들지 않고 기존 redirect URL을 재응답한다.
- 같은 주문에 `SUCCESS` Payment가 있으면 추가 ready를 허용하지 않는다.
- 직전 결제 시도가 `FAILED`인 경우에는 새 Payment row를 만들 수 있다.

사용자 approve API, KakaoPay redirect callback, webhook은 결제 성공 사실을 settlement로 연결한다.

- 같은 `transaction_id`의 중복 성공 이벤트는 기존 처리 결과를 반환한다.
- 중복 이벤트는 `Payment.status`, `Order.status`, `Book.stockQty`, `InventoryLedger`를 다시 변경하지 않는다.
- 같은 `transaction_id`라도 금액, 주문, 상태 해석이 충돌하면 settlement를 진행하지 않는다.

### 2.4 결제 성공 settlement

결제 성공 settlement는 하나의 DB 트랜잭션 안에서 다음 변경을 함께 처리한다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stockQty decrease
InventoryLedger(reason = ORDER, change_qty = -qty)
```

재고 부족, 금액 불일치, 상태 불일치, 원장 기록 실패 중 하나라도 발생하면 전체 변경을 반영하지 않는다.

동일 Payment 중복 settlement는 Payment row lock으로 직렬화하고, 동일 Book 재고 차감 경쟁은 Book row lock으로 재고 검증과 차감을 보호한다.

### 2.5 결제 전 주문 취소

결제 전 주문 취소는 로그인한 본인의 `PLACED` 주문에 대해서만 허용한다.

- 주문 상태는 `PLACED → CANCELED`로 전이한다.
- 기존 `READY` Payment가 있으면 `FAILED`로 종료한다.
- 재고 차감 전 단계이므로 재고 복구와 환불 요청을 만들지 않는다.
- 취소 이후 늦게 도착한 approve callback이나 webhook은 settlement를 수행하지 않는다.

### 2.6 환불 요청과 환불 완료

환불 요청은 로그인한 본인의 `Payment.status = SUCCESS` 결제에 대해서만 생성한다.

환불 요청 생성 시 서버가 검증하는 조건은 다음과 같다.

- 환불 요청자가 결제 주문의 소유자인지
- 환불 대상 `orderItemId`가 해당 결제의 주문에 속하는지
- 환불 수량이 0보다 큰지
- 같은 요청 안에서 동일 주문 상품을 중복 지정하지 않았는지
- 주문 상품별 누적 환불 수량이 주문 수량을 초과하지 않는지
- 결제별 누적 환불 금액이 결제 금액을 초과하지 않는지
- `refund.amount == SUM(refund_items.amount)`인지

환불 금액은 클라이언트 입력을 받지 않고 서버가 계산한다.

```text
refund_items.amount = order_items.unit_price × refund quantity
refund.amount = SUM(refund_items.amount)
```

환불 완료는 다음 변경을 하나의 DB 트랜잭션 안에서 처리한다.

```text
Refund.status = COMPLETED
Book.stockQty restore
InventoryLedger(reason = VOID, change_qty = +qty)
```

부분 환불이면 `Payment.status = SUCCESS`를 유지한다. 전액 환불이면 `Payment.status = CANCELED`로 전이할 수 있다. 결제 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.

---

## 3. 접근 제어 / 오류 처리 요구사항

### 3.1 접근 경계

| 구분 | 요구사항 |
|---|---|
| Public | health, 이메일 인증, signup, login, refresh, logout, OAuth2 시작 / callback, catalog 조회, payment webhook, KakaoPay redirect callback |
| 로그인 필요 | Profile, Address, Cart, Order, Payment ready / approve, Refund |
| 본인 데이터 제한 | 사용자별 리소스는 로그인한 본인의 데이터만 조회하거나 변경할 수 있다. |
| 관리자 권한 | `/api/admin/**`는 `ADMIN` 권한이 필요하다. |
| Management endpoint | Actuator health / info / metrics는 사용자 API와 분리해서 다룬다. |

### 3.2 오류 응답 기준

공통 오류 응답은 다음 필드를 사용한다.

```text
{ code, message, details }
```

- 인증되지 않은 요청은 `401 AUTH_REQUIRED`로 처리한다.
- 인증은 되었지만 권한이 부족하거나 본인 데이터가 아닌 경우 `403 FORBIDDEN`으로 처리한다.
- 존재하지 않는 리소스는 `404 NOT_FOUND`로 처리한다.
- 요청 필드 / 형식 오류는 `400 VALIDATION_ERROR`로 처리한다.
- 현재 저장 상태와 요청이 충돌하면 `409 CONFLICT` 또는 `409 STATE_INVALID`로 처리한다.
- 동일 `transaction_id`에 대한 금액 / 주문 / 상태 해석이 충돌하면 `409 IDEMPOTENCY_CONFLICT`로 처리한다.

세부 기준은 [상태 코드와 오류 응답 기준](./status-code-spec.md)에서 정리한다.

---

## 4. 조회 / 성능 점검 요구사항

카탈로그와 주문 조회는 현재 구현된 대표 조회 흐름을 기준으로 설명한다.

| 조회 | 요구사항 |
|---|---|
| 카탈로그 목록 | public 조회, pagination / sort 지원, `HIDDEN` 도서 제외 |
| 카탈로그 상세 | public 조회, 판매가 / 상태 / thumbnail / 기본 메타데이터 제공 |
| 검색 | keyword와 category 조건 조합, pagination 지원 |
| 내 주문 목록 | 로그인한 본인의 주문만 최신순으로 조회 |
| 내 주문 상세 | 본인 주문만 조회하고, 주문 상품은 `order_items` snapshot 기준으로 응답 |

대표 조회 API 실행계획 점검 범위는 다음 3개로 제한한다.

- Catalog price ascending
- Catalog price descending
- My order list

Query / Index Audit는 local Docker Compose / MySQL / synthetic data 기준의 점검 결과이며, 전체 검색 기능 개선이나 별도 검색 엔진 도입을 의미하지 않는다.

---

## 5. 현재 구현 설명에서 제외한 요구사항

아래 항목은 현재 구현 완료 요구사항으로 설명하지 않는다.

| 항목 | 처리 방식 |
|---|---|
| 배송 처리 | 주문 상태 전이에 섞지 않고 [확장 보류 범위](./reserved-scope.md)로 분리 |
| 리뷰 / 위시리스트 | 현재 카탈로그 / 장바구니 / 주문 흐름의 구현 요구사항에서 제외 |
| 공지 / FAQ / 문의 | 현재 고객센터 처리 흐름으로 설명하지 않음 |
| 파일 관리 / 이미지 업로드 | 현재 thumbnail은 정적 asset URL이며 업로드 / 관리 API로 설명하지 않음 |
| 관리자 운영 로그 / 통계 view | 현재 공개 구현 요구사항에서 제외 |
| 여러 결제수단 처리 | 현재 주문 결제 흐름은 `KAKAOPAY` 기준으로 설명 |
| 실제 도서별 고유 표지 관리 | category 기반 placeholder thumbnail 기준으로 설명 |
| 프론트엔드 애플리케이션 소스 | 이 repository의 백엔드 구현 범위로 설명하지 않음 |

---

## 6. 관련 문서

- [도메인 정책과 상태 전이 규칙](./domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](./transaction-consistency-strategy.md)
- [현재 논리 스키마](./logical-schema-current.md)
- [확장 보류 범위](./reserved-scope.md)
- [상태 코드와 오류 응답 기준](./status-code-spec.md)
