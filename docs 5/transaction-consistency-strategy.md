# 트랜잭션 정합성 전략

> Transaction Consistency Strategy

Moonseo Bookstore Backend의 주문, 결제, 환불, 재고 변경이 서로 불일치하지 않도록 적용한 트랜잭션 경계, 멱등 처리, 락 책임을 정리한다.

특히 결제 성공 settlement와 환불 완료 처리에서 Payment, Order, Book.stockQty, InventoryLedger가 어떤 단위로 함께 변경되어야 하는지를 설명한다.

---

## 1. 정합성 기준

### 1.1 상태 판단 기준

- 결제 성공 여부는 redirect 화면 상태가 아니라 저장된 `Payment.status`로 판단한다.
- 주문 결제 완료 여부는 `Order.status = PAID`로 판단한다.
- 재고 반영 여부는 `Book.stockQty` 변경과 `InventoryLedger` 기록이 함께 존재하는지로 판단한다.
- 환불 완료 여부는 `Refund.status = COMPLETED`, `processed_at`, `VOID` 원장, 재고 복구 결과를 함께 확인한다.

### 1.2 멱등 키

- 결제 settlement는 저장된 `Payment.transactionId`와 KakaoPay 응답/payload의 `transactionId`를 동일 거래 판별의 핵심 값으로 사용한다.
- 사용자 approve API, KakaoPay approve redirect callback, webhook은 진입 방식은 다르지만 같은 결제 성공 사실을 중복 전달할 수 있다.
- 동일 `transactionId`의 중복 성공 이벤트는 최초 성공 결과를 반환하되 상태, 재고, 원장을 다시 변경하지 않는다.
- `transactionId`, 금액, 주문, 상태 해석이 저장된 Payment와 충돌하면 settlement를 거부한다.

### 1.3 원자성 기준

하나의 거래 사실에서 함께 바뀌어야 하는 값은 같은 DB 트랜잭션으로 묶는다.

| 사건 | 함께 바뀌어야 하는 값 |
|---|---|
| 주문 생성 | `Order.status = PLACED`, `OrderItem` snapshot, `Order.itemsAmount / shippingFee / discountAmount` 저장, `Order.payAmount` 산출 기준, 주문 배송지 snapshot, 선택 장바구니 항목 삭제 |
| 결제 전 주문 취소 | `Order.status = CANCELED`, 기존 `READY` Payment가 있으면 `Payment.status = FAILED` |
| 결제 성공 | `Payment.status = SUCCESS`, `Order.status = PAID`, `Book.stockQty` 차감, `InventoryLedger ORDER` |
| 환불 요청 생성 | `Refund.status = REQUESTED`, `RefundItem`, 서버 기준 환불 금액 |
| 환불 완료 | `Refund.status = COMPLETED`, `Book.stockQty` 복구, `InventoryLedger VOID`, 필요 시 `Payment.status = CANCELED` |

부분 성공은 허용하지 않는다. 일부만 반영되면 결제는 성공했지만 주문은 미결제이거나, 주문은 결제 완료인데 재고가 줄지 않는 상태가 될 수 있다.

### 1.4 재고 반영 기준

- `PLACED` 주문 생성 단계에서는 재고를 차감하지 않는다.
- 결제 성공 settlement 시점에 재고를 차감한다.
- 환불 완료 시점에 재고를 복구한다.
- `InventoryLedger`는 실제 stock 변경과 함께 기록한다.
- 결제 성공 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.

---

## 2. Lock 책임 경계

결제 settlement에서는 Payment row와 Book row에 각각 pessimistic lock을 적용하되, 책임을 분리한다.

| Lock | 책임 |
|---|---|
| Payment row lock | 같은 Payment에 대한 중복 settlement를 직렬화한다 |
| Book row lock | 같은 Book 재고를 동시에 차감하는 경쟁에서 재고 검증과 차감을 보호한다 |

Payment row lock만으로 동일 Book의 재고 경쟁까지 보호한다고 보지 않는다. 같은 Book을 서로 다른 Payment가 동시에 차감할 수 있으므로, 재고 검증과 차감은 locked Book 기준으로 수행한다.

Book row lock은 재고 검증과 차감을 보호하기 위한 경계이며, 결제 중복 성공 이벤트의 멱등 처리는 Payment row lock, `transactionId` 검증, locked Payment 상태 확인이 담당한다.

---

## 3. 원자 단위

### 3.1 주문 생성

주문 생성은 하나의 트랜잭션으로 처리한다.

```text
Order.status = PLACED
OrderItem snapshot 생성
Order.itemsAmount / shippingFee / discountAmount 저장
Order.payAmount = itemsAmount + shippingFee - discountAmount 기준으로 산출
주문 배송지 snapshot 저장
선택 장바구니 항목 삭제
```

주문 금액은 장바구니 `price_snapshot`이 아니라 현재 `books.sale_price` 기준으로 서버가 다시 계산한다.

이 단계에서는 다음을 수행하지 않는다.

- Payment 생성
- `Book.stockQty` 차감
- `InventoryLedger ORDER` 기록
- Refund 생성

주문 생성은 구매 의사를 저장하고 주문 snapshot을 확정하는 단계다. 금전 사실과 재고 차감은 결제 성공 settlement에서 확정한다.

---

### 3.2 Payment ready 생성과 READY 재사용

Payment ready는 로그인한 본인의 `PLACED` 주문에 대해서만 허용한다.

기존 `READY` Payment가 있는 경우:

```text
기존 Payment 재사용
저장된 raw_payload에서 redirect URL 복원
새 KakaoPay ready 요청 생성 안 함
새 transactionId 생성 안 함
```

기존 `READY` Payment가 없는 경우:

```text
SUCCESS Payment 존재 여부 확인
latest Payment 상태 확인
직전 시도가 FAILED인 경우에만 새 Payment 생성 가능
Order.payAmount 기준으로 KakaoPay ready 요청
KakaoPay ready 결과의 transactionId 확보
Payment.status = READY
Payment.amount = Order.payAmount
ready raw_payload 저장
```

`FAILED` Payment를 덮어쓰지 않고 새 Payment row를 생성하는 이유는, 이전 결제 시도의 `transactionId`와 이력을 보존하기 위해서다.

---

### 3.3 결제 실패와 결제 전 주문 취소

KakaoPay fail callback은 Payment만 종료하고 주문은 유지한다.

```text
Payment.status = FAILED
Payment 실패 시각 기록
Order.status = PLACED 유지
```

결제 실패는 주문 취소와 같은 사건이 아니다. 사용자는 같은 주문에 대해 다시 ready를 시도할 수 있다.

사용자 결제 전 주문 취소 또는 KakaoPay cancel callback은 하나의 트랜잭션으로 처리한다.

```text
Order.status = CANCELED
주문 취소 시각 기록
기존 READY Payment가 있으면 Payment.status = FAILED
```

주문 생성 직후 아직 Payment가 없을 수도 있으므로, `READY` Payment 종료는 해당 Payment가 존재할 때만 수행한다. 이 단계에서는 재고 차감이 없었기 때문에 재고 복구나 환불을 생성하지 않는다.

결제 전 취소 이후 늦게 도착한 approve callback이나 webhook은 `Payment.status` 또는 `Order.status` 검증에서 차단되어 settlement를 수행하지 않는다.

---

### 3.4 approve / callback / webhook settlement 성공 처리

사용자 approve API, KakaoPay approve redirect callback, webhook은 진입 방식은 다르지만 최종적으로 같은 결제 성공 settlement로 합류한다.

settlement는 하나의 트랜잭션 안에서 다음 순서로 처리한다.

```text
1. Payment row lock 획득
2. transactionId / amount / Payment.status / Order.status 검증
3. 주문 상품 조회
4. 차감 대상 Book row lock 획득
5. locked Book 기준 재고 검증
6. Payment.status = SUCCESS
7. Payment.paid_at 기록
8. Order.status = PAID
9. Book.stockQty decrease
10. InventoryLedger(reason = ORDER, change_qty = -qty) 기록
```

고정 규칙:

- settlement는 `Payment.status = READY`, `Order.status = PLACED`인 경우에만 신규 성공 처리한다.
- `Payment.status = SUCCESS`인 동일 거래는 현재 결과를 반환한다.
- `Payment.status = FAILED` 또는 `CANCELED`인 결제는 다시 `SUCCESS`로 처리하지 않는다.
- `Order.status = CANCELED`인 주문에 늦게 도착한 approve callback이나 webhook은 settlement를 수행하지 않는다.
- 재고 부족이 확인되면 `Payment`, `Order`, `Book`, `InventoryLedger` 변경을 반영하지 않는다.

외부 결제사 호출 자체는 DB 트랜잭션으로 묶지 않는다. DB 정합성은 결제사 응답 또는 webhook에서 추출한 `transactionId`와 `amount`를 저장된 Payment와 대조한 뒤 settlement 트랜잭션에서 확정한다.

---

### 3.5 결제 성공 settlement 멱등 처리

동일 `transactionId`의 성공 이벤트가 중복 도착하면 다음을 다시 수행하지 않는다.

```text
Payment.status 변경
Order.status 변경
Book.stockQty 차감
InventoryLedger ORDER 기록
```

중복 이벤트는 기존 settled result를 반환한다.

반대로 `transactionId`, 금액, 주문, 상태 해석이 충돌하면 settlement를 거부한다.

- 저장된 Payment amount와 요청 amount가 다름
- 요청의 결제 / 주문 식별 값이 locked Payment와 일치하지 않음
- Payment 상태가 신규 settlement 가능한 `READY`도, 중복 성공 이벤트로 반환 가능한 `SUCCESS`도 아님
- Order 상태가 신규 settlement 가능한 `PLACED`도, 이미 settlement된 `PAID`도 아님

멱등 처리는 중복 성공 이벤트를 안전하게 흡수하기 위한 것이지, 실패했거나 취소된 결제를 성공으로 되돌리는 규칙이 아니다.

---

### 3.6 환불 요청 생성

환불 요청 생성은 하나의 트랜잭션으로 처리한다.

```text
Payment row lock 획득
Payment.status = SUCCESS 검증
요청자와 주문 소유자 일치 검증
환불 대상 orderItem이 결제 주문에 속하는지 검증
동일 요청 내 orderItem 중복 검증
환불 수량 검증
누적 환불 수량 검증
누적 환불 금액 검증
Refund.status = REQUESTED
RefundItem 생성
refund.amount 확정
```

환불 금액은 클라이언트 입력을 받지 않고 서버가 계산한다.

```text
refund_items.amount = order_items.unit_price × refund quantity
refund.amount = SUM(refund_items.amount)
```

누적 수량과 누적 금액 계산에는 `REQUESTED`, `PROCESSING`, `COMPLETED` 환불을 포함한다. `FAILED` 환불은 누적 계산에서 제외한다.

환불 요청 생성 단계에서는 재고를 복구하지 않고 `VOID` 원장을 기록하지 않는다.

---

### 3.7 환불 완료와 VOID 재고 복구

신규 환불 완료 처리는 `Payment.status = SUCCESS`, `Order.status = PAID`인 경우에만 허용한다.

환불 완료는 하나의 트랜잭션으로 처리한다.

```text
1. Refund row lock 획득
2. Payment row lock 획득
3. 요청자와 주문 소유자 일치 검증
4. Refund.status = REQUESTED이면 PROCESSING으로 전이
5. RefundItem과 OrderItem 정합성 검증
6. refund.amount와 refund_items.amount 합계 검증
7. Book.stockQty restore
8. InventoryLedger(reason = VOID, change_qty = +qty) 기록
9. Refund.status = COMPLETED
10. Refund.processed_at 기록
11. 완료된 누적 환불 금액이 Payment.amount와 같으면 Payment.status = CANCELED
```

부분 환불이면 다음 상태를 유지한다.

```text
Payment.status = SUCCESS
Order.status = PAID
```

전액 환불이면 다음 상태가 된다.

```text
Payment.status = CANCELED
Order.status = PAID
```

이미 `COMPLETED`인 환불 완료 재호출은 다음을 다시 수행하지 않는다.

```text
Book.stockQty restore
InventoryLedger VOID 기록
Payment.status 변경
```

환불 실패 처리는 다음만 수행한다.

```text
Refund.status = FAILED
Refund.processed_at 기록
```

환불 실패에서는 재고 복구, `VOID` 원장, Payment 상태 변경을 수행하지 않는다.

---

## 4. 명시적으로 막아야 하는 상태

이 문서의 트랜잭션 경계와 멱등 처리는 아래 상태를 만들지 않는 것을 목표로 한다.

- 결제 성공 일부만 반영되어 `Payment.status = SUCCESS`, `Order.status = PAID`, `Book.stockQty` 차감, `InventoryLedger ORDER` 중 일부가 누락되는 상태
- 같은 `transactionId`의 중복 성공 이벤트가 재고 차감이나 `ORDER` 원장을 다시 반영하는 상태
- `transactionId`, 금액, 주문, Payment 상태, Order 상태 해석이 충돌하는 요청을 성공 처리하는 상태
- Payment row lock만으로 같은 Book 재고 차감 경쟁까지 보호한다고 해석하는 상태
- `FAILED` 또는 `CANCELED` Payment를 다시 `SUCCESS`로 되돌리는 상태
- 환불 요청 또는 환불 완료가 Payment 소유자, 주문 상품, 누적 수량, 누적 금액 검증 없이 처리되는 상태
- 환불 완료 일부만 반영되어 `Refund.status = COMPLETED`, `Book.stockQty` 복구, `InventoryLedger VOID` 중 일부가 누락되는 상태
- 환불 이후 `Order.status = CANCELED`로 되돌리는 상태

---

## 5. 테스트 검증 포인터

아래 테스트는 이 문서의 핵심 정합성 규칙을 확인하는 주요 포인터다.

Base path: `src/test/java/com/moonseo`

| Test file | 검증 범위 |
|---|---|
| `api/payment/PaymentWebhookControllerTest.java` | webhook public 접근, settlement 성공 시 Payment / Order / stock / ORDER ledger 반영, 중복 webhook 멱등 처리, approve와 webhook 교차 중복 처리, amount mismatch 차단 |
| `application/payment/PaymentSettlementConcurrencyTest.java` | 서로 다른 Payment가 같은 Book 재고를 동시에 차감할 때 초기 재고를 초과해 성공하지 않는지 검증 |
| `api/refund/UserRefundControllerTest.java` | 환불 요청 생성, 서버 기준 환불 금액 계산, 누적 환불 수량 / 금액 검증, Payment 상태와 본인 결제 검증 |
| `api/refund/UserRefundProcessingServiceTest.java` | 부분 환불 완료, 전액 환불 완료, 완료 재호출 멱등성, 환불 실패 시 side effect 차단 |
