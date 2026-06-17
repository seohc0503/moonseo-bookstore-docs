# 상태 코드와 오류 응답 기준

> Status Code & Error Response Spec

이 문서는 Moonseo Bookstore Backend의 현재 구현 범위에서 사용하는 도메인 상태값, 공통 오류 응답 형식, HTTP 상태와 `ErrorCode` 사용 기준을 정리한다.

상태 전이 자체의 상세한 도메인 정책은 [도메인 정책과 상태 전이 규칙](./domain-policy-state-rules.md)에서 다루고, 이 문서는 API 응답과 오류 분류 기준을 중심으로 정리한다.

---

## 1. 대상 범위

이 문서에서 다루는 범위는 다음과 같다.

- 회원 / 권한 / 소셜 provider code
- 도서 / 주문 / 결제수단 lookup code
- 결제 / 환불 / 재고 원장 enum code
- 공통 오류 응답 형식
- 인증 실패, 권한 부족, 리소스 없음, 요청 검증 실패, 상태 충돌, 결제 연동 오류의 응답 기준

배송, 리뷰, 위시리스트, 고객센터, 파일 관리, 관리자 운영 로그, 통계 view와 관련된 상태값은 현재 범위에서 제외한다. 해당 항목은 [확장 보류 범위](./reserved-scope.md)에서 별도로 다룬다.

---

## 2. 저장 방식 구분

| 저장 방식 | 의미 |
|---|---|
| lookup code | DB lookup table을 두고 FK로 참조하는 code |
| enum string | 별도 lookup 없이 문자열 column에 저장하고 application enum으로 허용값을 통제하는 code |
| response code | API 오류 응답의 `code` 필드에 사용하는 값 |

---

## 3. 현재 사용하는 도메인 상태 / 코드

| 코드 그룹 | 저장 위치 | 코드 | 의미 | 저장 방식 |
|---|---|---|---|---|
| `UserStatusCode` | `users.status_id` | `ACTIVE` | 활성 사용자 | lookup code |
| `UserStatusCode` | `users.status_id` | `WITHDRAWN` | 탈퇴 사용자 | lookup code |
| `BookStatusCode` | `books.status_id` | `ON_SALE` | 판매 가능 | lookup code |
| `BookStatusCode` | `books.status_id` | `OUT_OF_STOCK` | 품절 | lookup code |
| `BookStatusCode` | `books.status_id` | `HIDDEN` | 숨김 | lookup code |
| `OrderStatusCode` | `orders.status_id` | `PLACED` | 주문 생성 완료, 결제 전 | lookup code |
| `OrderStatusCode` | `orders.status_id` | `PAID` | 결제 성공 완료 | lookup code |
| `OrderStatusCode` | `orders.status_id` | `CANCELED` | 결제 전 주문 취소 | lookup code |
| `PaymentMethodCode` | `payment_methods.code` | `KAKAOPAY` | 현재 주문 결제 흐름에서 사용하는 결제수단 | lookup code |
| `UserRole` | `users.role` | `USER` | 일반 사용자 | enum string |
| `UserRole` | `users.role` | `ADMIN` | 관리자 | enum string |
| `SocialProvider` | `user_social.provider` | `GOOGLE` | Google OAuth2 provider | enum string |
| `PaymentStatus` | `payments.status` | `READY` | 결제 준비 | enum string |
| `PaymentStatus` | `payments.status` | `SUCCESS` | 결제 성공 settlement 완료 | enum string |
| `PaymentStatus` | `payments.status` | `FAILED` | 결제 실패 또는 결제 전 취소로 결제 시도 종료 | enum string |
| `PaymentStatus` | `payments.status` | `CANCELED` | 전액 환불 완료로 결제 금액 무효화 | enum string |
| `RefundStatus` | `refunds.status` | `REQUESTED` | 환불 요청 | enum string |
| `RefundStatus` | `refunds.status` | `PROCESSING` | 환불 처리 중 | enum string |
| `RefundStatus` | `refunds.status` | `COMPLETED` | 환불 완료 | enum string |
| `RefundStatus` | `refunds.status` | `FAILED` | 환불 실패 | enum string |
| `InventoryReasonCode` | `inventory_ledger.reason_code` | `ORDER` | 결제 성공에 따른 재고 차감 | enum string |
| `InventoryReasonCode` | `inventory_ledger.reason_code` | `VOID` | 환불 완료에 따른 재고 복구 | enum string |

`payment_methods`에는 확장 대비 seed 값이 일부 존재하지만, 현재 결제 API / Service 흐름은 `KAKAOPAY` 기준으로 설명한다.

`InventoryLedger`는 현재 `ORDER`와 `VOID`만 사용한다. 초기 schema comment에 남아 있는 다른 후보 값은 현재 구현된 원장 사유로 설명하지 않는다.

---

## 4. 상태 전이 오류 기준

### 4.1 OrderStatusCode

허용 전이는 다음 두 가지다.

```text
PLACED → PAID
PLACED → CANCELED
```

고정 규칙은 다음과 같다.

- 주문 생성 직후 상태는 `PLACED`다.
- 결제 성공 settlement가 완료되면 `Order.status = PAID`가 된다.
- `CANCELED`는 결제 전 주문 취소에만 사용한다.
- 결제 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.
- `PAID → CANCELED`, `CANCELED → *` 전이는 허용하지 않는다.

### 4.2 PaymentStatus

허용 전이는 다음과 같다.

```text
READY → SUCCESS
READY → FAILED
SUCCESS → CANCELED
```

고정 규칙은 다음과 같다.

- `READY → SUCCESS`는 결제 성공 settlement에서만 처리한다.
- `READY → FAILED`는 결제 실패 또는 결제 전 주문 취소로 결제 시도를 종료할 때 사용한다.
- `SUCCESS → CANCELED`는 전액 환불 완료 시에만 사용한다.
- `FAILED → SUCCESS`, `CANCELED → SUCCESS` 전이는 허용하지 않는다.
- 같은 주문에 `READY` Payment가 있으면 기존 `READY`를 재사용한다.
- 같은 주문에 `SUCCESS` Payment가 있으면 추가 ready를 허용하지 않는다.
- 같은 `transactionId`의 중복 성공 이벤트는 기존 처리 결과를 반환하고 상태, 재고, 원장을 다시 변경하지 않는다.

### 4.3 RefundStatus

허용 전이는 다음과 같다.

```text
REQUESTED → PROCESSING → COMPLETED
REQUESTED → FAILED
PROCESSING → FAILED
```

고정 규칙은 다음과 같다.

- 환불 요청 생성은 `Payment.status = SUCCESS`인 결제에 대해서만 허용한다.
- 신규 환불 완료 처리는 `Payment.status = SUCCESS`, `Order.status = PAID`인 경우에만 허용한다.
- 이미 `COMPLETED`인 환불 완료 재호출은 재고 복구, `VOID` 원장, Payment 상태 변경을 다시 수행하지 않고 현재 결과를 반환한다.
- `FAILED` 환불은 누적 환불 수량 / 금액 계산에서 제외한다.
- `COMPLETED → *` 전이는 허용하지 않는다.

### 4.4 InventoryReasonCode

| 코드 | 반영 시점 | 오류 기준 |
|---|---|---|
| `ORDER` | 결제 성공 settlement | `Payment.status = SUCCESS`, `Order.status = PAID`, `Book.stockQty` 차감과 같은 트랜잭션에서 기록되어야 한다. |
| `VOID` | 환불 완료 처리 | `Refund.status = COMPLETED`, `Book.stockQty` 복구와 같은 트랜잭션에서 기록되어야 한다. |

---

## 5. 공통 오류 응답 형식

공통 오류 응답은 다음 구조를 사용한다.

```text
{
  code,
  message,
  details
}
```

| 필드 | 의미 |
|---|---|
| `code` | 클라이언트가 오류 종류를 식별하기 위한 문자열 code |
| `message` | 기본 오류 메시지 |
| `details` | 요청 경로, 상세 사유, field 오류, 현재 상태 등 추가 정보 |

Bean Validation 실패, query parameter 타입 오류, JSON body 누락 / 파싱 오류는 `VALIDATION_ERROR`로 응답한다. Field 단위 검증 오류는 `details.errors`에 담는다.

---

## 6. ErrorCode와 HTTP 상태 기준

| HTTP status | `ErrorCode` | 사용 기준 |
|---:|---|---|
| 400 | `VALIDATION_ERROR` | 요청 필드, request body, query parameter 형식이 올바르지 않은 경우 |
| 401 | `AUTH_REQUIRED` | 인증 정보가 없거나 유효하지 않은 경우 |
| 403 | `FORBIDDEN` | 인증은 되었지만 권한이 부족하거나 로그인한 본인의 데이터가 아닌 경우 |
| 404 | `NOT_FOUND` | 요청한 리소스 또는 경로를 찾을 수 없는 경우 |
| 405 | `METHOD_NOT_ALLOWED` | 지원하지 않는 HTTP method로 요청한 경우 |
| 409 | `CONFLICT` | 요청 형식은 유효하지만 현재 정상 상태와 충돌해 처리할 수 없는 경우 |
| 409 | `STATE_INVALID` | 선행 상태가 맞지 않거나 저장된 현재 상태가 불변식에 어긋나 workflow를 진행할 수 없는 경우 |
| 409 | `IDEMPOTENCY_CONFLICT` | `transactionId`, 금액, 주문, 상태 해석이 충돌하는 경우 |
| 502 | `PAYMENT_ERROR` | KakaoPay ready / approve 등 외부 결제 연동 처리 중 오류가 발생한 경우 |
| 500 | `INTERNAL_ERROR` | 별도 처리하지 못한 서버 내부 오류 |

---

## 7. 409 오류 분류 기준

### 7.1 `CONFLICT`

현재 저장 상태는 정상인데, 이번 요청이 그 상태와 충돌하는 경우에 사용한다.

예시는 다음과 같다.

- 중복 이메일 가입
- 주소 개수 제한 초과
- 마지막 주소 삭제 시도
- 현재 기본 배송지 삭제 시도
- 주문 가능 재고 부족
- 이미 결제 성공 처리된 주문에 대한 추가 ready 요청
- 누적 환불 수량이 주문 수량을 초과하는 환불 요청
- 누적 환불 금액이 결제 금액을 초과하는 환불 요청

### 7.2 `STATE_INVALID`

요청 전에 선행 상태가 맞지 않거나 저장된 상태가 workflow 진행 기준과 맞지 않는 경우에 사용한다.

예시는 다음과 같다.

- 이메일 인증 row 없음 / 만료 / 코드 불일치 / 인증 미완료
- 결제 준비 대상 주문이 `PLACED`가 아닌 경우
- settlement 대상 Payment가 `READY`가 아닌 경우
- settlement 대상 Order가 `PLACED`가 아닌 경우
- 환불 완료 대상 Payment가 `SUCCESS`가 아닌 경우
- 환불 완료 대상 Order가 `PAID`가 아닌 경우
- `Refund.status = COMPLETED`인데 `processedAt`이 없는 경우
- 환불 상품 금액 합계와 환불 총액이 일치하지 않는 경우

### 7.3 `IDEMPOTENCY_CONFLICT`

동일 거래로 해석해야 하는 요청이 저장된 Payment와 충돌하는 경우에 사용한다.

예시는 다음과 같다.

- approve 응답의 `transactionId`가 저장된 `payments.transaction_id`와 다른 경우
- webhook 또는 approve의 provider amount가 저장된 `Payment.amount`와 다른 경우
- `transactionId`는 같지만 주문이나 상태 해석이 기존 Payment와 맞지 않는 경우

---

## 8. 거래 흐름별 오류 기준 요약

| 흐름 | 대표 오류 기준 |
|---|---|
| 주문 생성 | 본인 장바구니가 아니면 `403`, 주문 불가 도서나 재고 부족은 `409 CONFLICT` |
| 결제 ready | 본인 주문이 아니면 `403`, 주문 상태가 `PLACED`가 아니면 `409 STATE_INVALID`, 이미 `SUCCESS` Payment가 있으면 `409 CONFLICT` |
| 결제 settlement | 결제 / 주문 상태 불일치는 `409 STATE_INVALID`, KakaoPay 응답/payload의 금액 / `transactionId` 충돌은 `409 IDEMPOTENCY_CONFLICT`, settlement 시점 재고 부족은 `409 CONFLICT` |
| 환불 요청 | 본인 결제가 아니면 `403`, `SUCCESS` 결제가 아니면 `409 CONFLICT`, 누적 수량 / 금액 초과는 `409 CONFLICT` |
| 환불 완료 | 본인 환불이 아니면 `403`, 결제 / 주문 / 환불 상태 불일치는 `409 STATE_INVALID`, 금액 합계 불일치는 `409 STATE_INVALID` |
| 리소스 조회 | 존재하지 않는 리소스는 `404`, 존재하지만 본인 데이터가 아니면 `403` |

---

## 9. 관련 문서

- [도메인 정책과 상태 전이 규칙](./domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](./transaction-consistency-strategy.md)
- [현재 논리 스키마](./logical-schema-current.md)
- [확장 보류 범위](./reserved-scope.md)
