# 도메인 정책과 상태 전이 규칙

> Domain Policy & State Rules

Moonseo Bookstore Backend에서 주문, 결제, 환불, 재고 흐름에 적용한 도메인 정책과 상태 전이 규칙을 정리한다.

인증 없이 접근 가능한 API, 로그인 사용자 본인 데이터에 한정되는 API, 관리자 권한이 필요한 API를 구분하고, 거래 흐름에서 허용되는 상태와 차단해야 하는 상태를 명확히 한다.

---

## 1. API 접근 경계

| 구분 | 경로 / 리소스 | 규칙 |
|---|---|---|
| Public | `GET /api/health` | 인증 없이 상태 확인 가능 |
| Public | `/api/auth/email-verifications/**`, `/api/auth/signup`, `/api/auth/login`, `/api/auth/refresh`, `/api/auth/logout` | 인증 시작 전 필요한 인증 관련 API |
| Public | `GET /api/catalog/**` | 카탈로그 목록, 상세, 검색 조회 가능 |
| Public | `POST /api/payments/webhook` | 외부 결제 결과 수신을 위해 인증 없이 접근 가능 |
| Public | `GET /api/payments/kakaopay/approve`, `GET /api/payments/kakaopay/cancel`, `GET /api/payments/kakaopay/fail` | KakaoPay redirect callback 수신 경로 |
| Public | `/oauth2/**`, `/login/oauth2/**` | OAuth2 인증 시작 및 callback 경로 |
| Public | `/swagger-ui/**`, `/v3/api-docs/**` | local backend runtime 기준 API 문서 확인 경로 |
| Authenticated | Profile, Address, Cart, Order, Payment ready / approve, Refund | 로그인 필요 |
| Authenticated | 사용자별 리소스 | 로그인한 본인의 데이터만 조회하거나 변경 가능 |
| Admin only | `/api/admin/**` | `ADMIN` 권한 필요 |
| Management | Actuator `health`, `info`, `metrics` | 사용자용 API가 아니라 management endpoint로 분리 |
| Management | 기타 Actuator endpoint | 차단 |

- 인증되지 않은 요청은 `401`로 처리한다.
- 인증은 되었지만 권한이 부족하거나 본인 데이터가 아닌 경우 `403`으로 처리한다.
- 존재하지 않는 리소스는 `404`로 처리한다.
- 결제 webhook은 인증 없이 열려 있지만, 요청의 `transactionId`와 `amount`를 저장된 Payment와 대조한 뒤 settlement로 연결한다.
- `/api/payments/ready`와 `/api/payments/approve`는 로그인 사용자의 본인 주문 / 결제에 대해서만 허용한다.

---

## 2. 상태 코드와 허용 전이

### 2.1 BookStatusCode

| 코드 | 의미 | 고정 규칙 |
|---|---|---|
| `ON_SALE` | 판매 중 | public 목록 / 상세 / 검색에 노출되며 주문 생성 가능 |
| `OUT_OF_STOCK` | 품절 | public 목록 / 상세 / 검색에는 노출될 수 있지만 주문 생성 불가 |
| `HIDDEN` | 판매 중지 | public 목록 / 상세 / 검색에서 제외되며 주문 생성 불가 |

---

### 2.2 OrderStatusCode

상태는 `PLACED`, `PAID`, `CANCELED`를 사용한다.

| 전이 | 의미 |
|---|---|
| `PLACED → PAID` | 결제 성공 settlement 완료 |
| `PLACED → CANCELED` | 결제 전 주문 취소 |

고정 규칙:

- 주문 생성 직후 상태는 `PLACED`다.
- 결제 성공 시 주문 상태는 `PAID`가 된다.
- `CANCELED`는 결제 전 주문 취소에만 사용한다.
- 결제 이후의 취소 요청, 환불, 전액 환불은 주문 상태를 `CANCELED`로 되돌리지 않고 `RefundStatus`와 `PaymentStatus`로 표현한다.
- `PAID → CANCELED`, `CANCELED → *` 전이는 허용하지 않는다.

---

### 2.3 PaymentStatus

상태는 `READY`, `SUCCESS`, `FAILED`, `CANCELED`를 사용한다.

| 전이 | 의미 |
|---|---|
| `READY → SUCCESS` | 결제 성공 settlement 완료 |
| `READY → FAILED` | 결제 실패 또는 결제 전 취소로 결제 시도 종료 |
| `SUCCESS → CANCELED` | 전액 환불 완료로 결제 금액이 완전히 무효화됨 |

고정 규칙:

- Payment는 `/api/payments/ready` 요청에서 KakaoPay ready 결과의 `transactionId`를 받은 뒤 `READY` 상태로 생성한다.
- `payments.transaction_id`는 결제 settlement의 멱등 키다.
- `Payment.amount`는 항상 `Order.payAmount`를 사용한다.
- 같은 주문에 `READY` Payment가 이미 있으면 새 Payment를 만들지 않고 기존 `READY`를 재사용한다.
- 같은 주문에 `SUCCESS` Payment가 이미 있으면 추가 ready를 허용하지 않는다.
- 새 Payment 시도는 직전 시도가 `FAILED`인 경우에만 생성할 수 있다.
- 전액 환불 완료 후 `CANCELED`가 된 Payment를 다시 `SUCCESS`로 되돌리지 않는다.
- `FAILED → SUCCESS`, `CANCELED → SUCCESS` 전이는 허용하지 않는다.

---

### 2.4 RefundStatus

상태는 `REQUESTED`, `PROCESSING`, `COMPLETED`, `FAILED`를 사용한다.

| 전이 | 의미 |
|---|---|
| `REQUESTED → PROCESSING → COMPLETED` | 환불 요청이 완료 처리됨 |
| `REQUESTED → FAILED` | 환불 요청이 실패 처리됨 |
| `PROCESSING → FAILED` | 처리 중 환불이 실패 처리됨 |

고정 규칙:

- 환불 요청 생성은 `Payment.status = SUCCESS`인 결제에 대해서만 허용한다.
- 신규 환불 완료 처리는 `Payment.status = SUCCESS` 결제와 `Order.status = PAID` 주문에 대해서만 허용한다.
- 이미 `COMPLETED`인 환불 완료 재호출은 재고 복구, `VOID` 원장 기록, Payment 상태 변경을 다시 수행하지 않고 현재 결과를 반환한다.
- `FAILED` 환불은 누적 환불 수량 / 금액 계산에서 제외한다.
- `COMPLETED → *` 전이는 허용하지 않는다.

---

### 2.5 InventoryReasonCode

현재 재고 원장은 `ORDER`, `VOID`를 사용한다.

| 코드 | 의미 | 반영 시점 |
|---|---|---|
| `ORDER` | 결제 성공에 따른 재고 차감 | settlement 성공 시 |
| `VOID` | 환불 완료에 따른 재고 복구 | 환불 완료 처리 시 |

고정 규칙:

- `InventoryLedger`는 `OrderItem` 기준으로 기록한다.
- `ref_type = 'OrderItem'`, `ref_id = order_items.id`를 사용한다.
- `PLACED` 단계에서는 재고를 차감하지 않는다.
- 결제 성공 settlement에서만 `Book.stockQty`를 차감하고 `ORDER` 원장을 기록한다.
- 환불 완료 처리에서만 `Book.stockQty`를 복구하고 `VOID` 원장을 기록한다.

---

## 3. 주문 정책

### 3.1 주문 생성

- 주문은 장바구니 기반으로 생성한다.
- 주문 생성 요청은 선택한 `cartItemIds`와 `addressId`를 받는다.
- 선택한 장바구니 항목과 배송지는 로그인한 본인의 데이터여야 한다.
- 주문 가능한 도서는 `BookStatusCode.ON_SALE`인 도서다.
- 주문 생성 시점에 재고 부족 여부를 검증하지만 실제 재고 차감은 하지 않는다.
- 주문 금액은 장바구니의 `price_snapshot`이 아니라 현재 `books.sale_price` 기준으로 서버가 다시 계산한다.
- 주문 생성은 다음 변경을 하나의 트랜잭션으로 처리한다.

```text
Order.status = PLACED
OrderItem snapshot 생성
Order.itemsAmount / shippingFee / discountAmount 저장
Order.payAmount = itemsAmount + shippingFee - discountAmount 기준으로 산출
주문 배송지 snapshot 저장
선택 장바구니 항목 삭제
```

주문 생성 단계에서는 Payment 생성, 재고 차감, 환불 생성을 하지 않는다.

### 3.2 결제 전 주문 취소

- 결제 전 주문 취소는 본인 `PLACED` 주문에 대해서만 허용한다.
- 주문 상태는 `PLACED → CANCELED`로 전이한다.
- 해당 주문에 `READY` Payment가 있으면 `FAILED`로 종료한다.
- 재고 차감이 아직 발생하지 않았으므로 재고 복구와 환불은 생성하지 않는다.
- 결제 전 취소된 주문에 대해 늦게 도착한 approve callback이나 webhook은 settlement를 수행하지 않는다.

### 3.3 결제 이후 취소 요청

- 결제 성공 이후에는 주문 상태를 `CANCELED`로 바꾸지 않는다.
- 결제 이후 취소 요청은 전액 환불 요청과 환불 완료 처리로 연결한다.
- 전액 환불이 완료되면 `Payment.status`는 `CANCELED`가 될 수 있지만, `Order.status`는 `PAID`를 유지한다.

---

## 4. 결제 정책

### 4.1 Payment ready

- `/api/payments/ready`는 로그인한 본인의 `PLACED` 주문에 대해서만 허용한다.
- ready 요청 금액은 클라이언트 입력이 아니라 `orders.pay_amount`로 결정한다.
- 같은 주문에 기존 `READY` Payment가 있으면 새 KakaoPay ready 요청을 만들지 않고 저장된 redirect URL을 재응답한다.
- 같은 주문에 `SUCCESS` Payment가 이미 있으면 ready를 허용하지 않는다.
- 직전 결제 시도가 `FAILED`인 경우에는 기존 Payment를 덮어쓰지 않고 새 Payment를 생성한다.

### 4.2 approve / callback / webhook settlement

- 사용자 approve API, KakaoPay approve redirect callback, webhook은 진입 방식은 다르지만 최종적으로 같은 결제 성공 settlement로 합류한다.
- settlement 대상은 `paymentId` 또는 `transactionId`로 찾고, 실제 settlement는 locked Payment 기준으로 처리한다.
- webhook은 `transactionId`와 `amount`를 필수로 요구한다.
- 저장된 Payment의 `transactionId`, `amount`, 현재 상태, 주문 상태가 요청과 충돌하면 settlement를 진행하지 않는다.
- 동일 거래의 중복 성공 이벤트는 현재 처리 결과를 반환하고 상태, 재고, 원장을 다시 변경하지 않는다.

---

## 5. 결제 성공 정합성 규칙

결제 성공 settlement는 다음 변경을 하나의 트랜잭션 안에서 처리한다.

```text
Payment.status = SUCCESS
Payment.paid_at 기록
Order.status = PAID
Book.stockQty decrease
InventoryLedger(reason = ORDER, change_qty = -qty)
```

이 중 일부만 반영되면 결제, 주문, 재고 상태가 서로 어긋난다. 따라서 재고 부족, 상태 불일치, 금액 불일치, 원장 기록 실패 중 하나라도 발생하면 전체 변경을 반영하지 않는다.

락 책임은 다음처럼 분리한다.

| Lock | 책임 |
|---|---|
| Payment row lock | 같은 Payment에 대한 중복 settlement를 직렬화한다 |
| Book row lock | 같은 Book 재고를 동시에 차감하는 경쟁에서 재고 검증과 차감을 보호한다 |

Payment row lock은 사용자 approve API, KakaoPay approve redirect callback, webhook이 같은 Payment를 중복 settlement하는 문제를 막기 위한 경계다. Book row lock은 서로 다른 Payment가 같은 Book 재고를 동시에 차감할 때 초과 차감을 막기 위한 경계다.

---

## 6. 환불 정책

### 6.1 환불 요청 생성

환불 요청은 다음 조건을 만족해야 한다.

- 환불 대상 Payment가 `SUCCESS` 상태다.
- 환불 요청자는 해당 Payment의 주문 소유자다.
- 환불 대상 `orderItemId`는 해당 Payment의 주문에 속한다.
- 환불 수량은 0보다 크다.
- 같은 요청 안에서 동일 `orderItemId`를 중복 지정할 수 없다.
- 주문 상품별 누적 환불 수량은 주문 수량을 초과할 수 없다.
- 결제별 누적 환불 금액은 결제 금액을 초과할 수 없다.
- `refund.amount`는 `refund_items.amount` 합계와 일치해야 한다.

환불 금액은 클라이언트 입력을 받지 않고 서버가 계산한다.

```text
refund_items.amount = order_items.unit_price × refund quantity
refund.amount = SUM(refund_items.amount)
```

누적 환불 계산에는 `REQUESTED`, `PROCESSING`, `COMPLETED` 환불을 포함하고, `FAILED` 환불은 제외한다.

### 6.2 환불 완료 처리

환불 완료는 다음 변경을 하나의 트랜잭션 안에서 처리한다.

```text
Refund.status = COMPLETED
Refund.processed_at 기록
Book.stockQty restore
InventoryLedger(reason = VOID, change_qty = +qty)
```

- 부분 환불이면 `Payment.status = SUCCESS`를 유지한다.
- 전액 환불이면 `Payment.status = CANCELED`로 전이한다.
- 부분 환불과 전액 환불 모두 `Order.status = PAID`를 유지한다.
- 환불 실패 처리는 `Refund.status = FAILED`만 기록하고 재고, 원장, Payment 상태를 변경하지 않는다.
- 이미 완료된 환불 완료 재호출은 현재 결과를 반환하고 `VOID` 원장과 재고 복구를 다시 수행하지 않는다.

---

## 7. 명시적으로 막아야 하는 상태

- `PLACED` 단계에서 재고를 차감하는 상태
- 재고 차감 없이 `Order.status = PAID`가 되는 상태
- `Payment.status = SUCCESS`인데 `Order.status = PLACED`가 유지되는 상태
- `Order.status = PAID` 이후 `Order.status = CANCELED`로 되돌리는 상태
- `Order.status = CANCELED` 주문에 ready 또는 settlement를 수행하는 상태
- 같은 주문에 `SUCCESS` Payment가 2건 이상 생기는 상태
- 같은 `transactionId`의 중복 성공 이벤트가 재고 차감이나 `ORDER` 원장을 다시 반영하는 상태
- 같은 `transactionId`인데 금액, 주문, 상태 해석이 충돌하는 요청을 성공 처리하는 상태
- 재고 부족 또는 음수 재고 상태에서 결제 성공 처리하는 상태
- `FAILED → SUCCESS`, `CANCELED → SUCCESS` Payment 전이
- `Payment.status = READY` 또는 `FAILED`인 결제에 환불을 생성하거나 완료하는 상태
- 환불 대상 `orderItemId`가 결제 주문에 속하지 않는 상태
- 같은 요청 안에서 동일 주문 상품을 중복 환불하는 상태
- 주문 상품별 누적 환불 수량이 주문 수량을 초과하는 상태
- 결제별 누적 환불 금액이 결제 금액을 초과하는 상태
- `refund.amount`와 `refund_items.amount` 합계가 다른 상태
- `Refund.status = COMPLETED`인데 재고 복구 또는 `VOID` 원장이 누락된 상태
