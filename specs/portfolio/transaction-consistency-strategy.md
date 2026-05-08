# Transaction Consistency Strategy

---

## 1. 문서 범위

- 본 문서는 current active scope 기준의 **주문 / 결제 / 환불 / 재고 정합성 전략**만 다룬다.
- 포함 범위
    - 주문 생성
    - 결제 READY 생성 / READY 재사용
    - 결제 실패 확정
    - approve / webhook settlement 통합
    - `transaction_id` 기준 멱등 처리
    - 환불 요청 / 환불 완료
    - `VOID` 기반 재고 복구
- 제외 범위
    - Shipment
    - Admin 운영
    - QueryDSL
    - S3
    - Direct buy
    - Wishlist / Review
    - Notice / FAQ / Inquiry

---

## 2. 정합성 기준

### 2.1 상태의 진실과 멱등 키

- 결제 settlement의 진실은 DB의 `payments.status`다.
- redirect 결과나 화면 상태는 진실이 아니다.
- 멱등 키는 `payments.transaction_id`다.
- `payments.transaction_id`는 `NOT NULL + UNIQUE`다.
- `payments.success_flag`는 `SUCCESS` 결제에만 세팅된다.
- `UNIQUE(order_id, success_flag)`로 주문당 `SUCCESS` 결제는 최대 1건만 허용한다.

### 2.2 원자성 기준

- 하나의 금전 사실에서 함께 바뀌어야 하는 값은 같은 트랜잭션으로 묶는다.
- 부분 성공은 허용하지 않는다.
- 불가능 케이스는 DB 오류에 기대지 않고 Service가 먼저 검증 후 차단한다.

### 2.3 재고 반영 기준

- `PLACED` 단계에서는 재고를 차감하지 않는다.
- 결제 성공 시점에만 재고를 차감한다.
- 환불 완료 시점에만 재고를 복구한다.
- 현재 active scope의 `InventoryLedger.reason_code`는 `ORDER`, `VOID`만 사용한다.
- `InventoryLedger.ref_type`은 `OrderItem` 고정이다.
- 결제 성공 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.

### 2.4 Provider Boundary

- 결제 provider 연동은 서비스 로직과 실제 HTTP adapter를 분리한다.
- 결제 정합성 로직은 provider client boundary가 반환하는 normalized result를 기준으로 처리한다.
- ready normalized result는 최소 아래 값을 가진다.
    - `transactionId`
    - `redirectUrl`
    - `rawPayload`
- approve / webhook settlement input은 최소 아래 값을 가진다.
    - `transactionId`
    - `amount`
    - `rawPayload`
- provider 원문 payload는 `rawPayload`로 보존한다.
- 서비스 계층은 provider HTTP field name에 직접 의존하지 않는다.
- 실제 HTTP adapter는 provider 공식 API contract가 확인된 구현에서 연결한다.
- local / test 환경에서는 동일한 normalized contract를 만족하는 test adapter를 사용할 수 있다.

---

## 3. 원자 단위로 묶는 처리

### 3.1 주문 생성

**한 트랜잭션**

- `Order`를 생성한다.
    - `status = PLACED`
    - 주문 금액 확정
    - 주소 스냅샷 저장
- `OrderItem` 스냅샷을 생성한다.
    - `unit_price`
    - `subtotal`
    - 주문 금액은 현재 `books.sale_price` 기준으로 서버가 재계산한다.
- 선택된 `cart_items`만 삭제한다.

**이 단계에서 하지 않는 것**

- `Payment` row 생성
- 재고 차감
- 환불 생성

**이유**

- 주문 생성, 주문 항목 스냅샷, 장바구니 정리는 같이 성공하거나 같이 실패해야 한다.
- 주문 실패 시 cart가 바뀌면 안 된다.

### 3.2 결제 전 주문 취소

**한 트랜잭션**

- 선행조건
    - `Order.status = PLACED`
- `Order.status = CANCELED`
- `orders.canceled_at` 기록
- 해당 주문에 `READY` payment가 있으면 `Payment.status = FAILED`로 종료한다.

**이 단계에서 하지 않는 것**

- 재고 변화
- 환불 생성

**이유**

- 결제 전 취소와 주문 무효화는 같은 사건이다.
- `READY` payment가 살아 있으면 늦은 결제 이벤트 처리와 충돌한다.

### 3.3 결제 READY 생성과 READY 재사용

**READY 재사용 경로**

- `/payments/ready`는 `Order.status = PLACED`인 주문에만 허용한다.
- 같은 주문에 기존 `READY` payment가 있으면 새 provider ready 요청을 하지 않는다.
- 저장된 `raw_payload`에서 redirect URL을 복원해 그대로 재응답한다.

**새 READY 생성 경로**

- `SUCCESS` payment가 이미 있으면 새 ready를 만들지 않는다.
- `CANCELED` 주문에는 ready를 만들지 않는다.
- 첫 결제 시도이거나, 직전 결제 시도가 `FAILED`인 경우에만 새 `Payment` row를 생성한다.
- FAILED 이후 재시도 시에는 기존 `Order`를 유지하고, 기존 `FAILED` payment는 그대로 둔 채 새 `Payment` row를 추가한다.
- provider ready 요청 금액은 서버가 `orders.pay_amount`로 결정한다.
- 최초 ready 성공 시 provider ready 응답 원문 전체를 `raw_payload`에 저장한다.
- provider가 반환한 `transaction_id`로 `Payment` row를 생성한다.
    - `status = READY`
    - `amount = orders.pay_amount`

**정합성 의미**

- 같은 주문에 중복 `READY` row가 쌓이면 재시도 규칙이 무너진다.
- READY 재요청 때마다 새 provider ready 요청을 만들면 같은 주문에 여러 `transaction_id`가 열려 정산 해석이 꼬인다.
- FAILED payment를 덮어써 재사용하면 기존 `transaction_id` 기준의 멱등 처리와 이력 보존이 무너진다.

### 3.4 결제 실패 확정

**한 트랜잭션**

- 선행조건
    - 대상 `Payment.status = READY`
- `Payment.status = FAILED`
- `payments.failed_at` 기록
- `Order.status`는 `PLACED`를 유지한다.

**이 단계에서 하지 않는 것**

- 재고 차감
- 재고 복구
- `Order.status = CANCELED`
- 환불 생성

**이유**

- 일반 결제 실패는 주문 무효화와 같은 사건이 아니다.
- 결제가 실패해도 주문은 다시 ready를 시도할 수 있어야 한다.

### 3.5 approve / webhook settlement 성공 처리

**한 트랜잭션**

- `transaction_id`로 settlement 대상 `Payment`를 찾는다.
- 현재 요청이 기존 거래와 충돌하지 않는지 검증한다.
    - `order`
    - `amount`
    - 현재 `status`
- 주문별 `OrderItem` 기준으로 재고 차감 가능 여부를 확인한다.
- 실제 재고 수량을 차감한다.
- `Payment.status = SUCCESS`
- `payments.paid_at` 기록
- `Order.status = PAID`
- 각 `OrderItem`마다 `InventoryLedger`를 기록한다.
    - `reason_code = ORDER`
    - `change_qty = -qty`
    - `ref_type = 'OrderItem'`
    - `ref_id = order_items.id`

**고정 규칙**

- approve와 webhook는 같은 settlement path로 합류한다.
- 먼저 도착한 이벤트가 settlement를 끝낼 수 있다.
- 아래 3개는 하나의 정합성 단위로 함께 반영한다.
    - `Payment.status = SUCCESS`
    - `Order.status = PAID`
    - `InventoryLedger(ORDER, -qty)`
- 하나라도 실패하면 전체 롤백한다.

**이유**

- `Payment.SUCCESS`인데 `Order`가 `PLACED`면 금전 상태와 주문 상태가 갈라진다.
- `Order.PAID`인데 재고가 안 줄어들면 판매 가능 수량이 틀어진다.
- 재고만 먼저 차감되거나 ledger만 남고 상태 반영이 누락되는 것도 안 된다.

### 3.6 `transaction_id` 멱등 처리

- 멱등 키는 `payments.transaction_id`다.
- 정확히 같은 거래의 중복 성공 요청이면 현재 settled result를 그대로 반환한다.
- 중복 성공 요청에서는 아래를 다시 반영하면 안 된다.
    - `Payment.status`
    - `Order.status`
    - 재고 수량
    - `InventoryLedger`
- 같은 `transaction_id`인데 `order / amount / status` 해석이 충돌하면 `IDEMPOTENCY_CONFLICT` 또는 `CONFLICT`로 실패시킨다.
- 이미 `FAILED`로 종료된 payment를 같은 `transaction_id`로 다시 `SUCCESS` 처리하면 안 된다.
- 이미 전액 환불 완료로 `CANCELED`가 된 payment를 같은 `transaction_id`로 다시 `SUCCESS` 처리하면 안 된다.
- 결제 전 취소로 이미 `Order.status = CANCELED`가 된 주문에 대해 늦게 도착한 approve / webhook는 settlement를 수행하지 않는다.

### 3.7 환불 요청 생성

**한 트랜잭션**

- 선행 검증
    - `Payment.status = SUCCESS`
    - 각 `refund_item.qty > 0`
    - 각 `refund_item.order_item_id`는 해당 payment의 order에 속해야 한다.
    - 누적 환불 수량은 각 `order_item.qty`를 초과할 수 없다.
    - 누적 환불 금액은 `payment.amount`를 초과할 수 없다.
- `Refund`를 생성한다.
    - `status = REQUESTED`
- `RefundItem`을 생성한다.
    - `amount = order_items.unit_price × qty`
- `refund.amount = SUM(refund_items.amount)`로 확정 저장한다.

**이유**

- `refund.amount`와 `refund_items` 합이 어긋나면 이후 완료 판정이 틀어진다.
- 주문 소속이 다른 `order_item_id`가 섞이면 환불 / 재고 복구 기준이 무너진다.
- 누적 한도를 넘기면 결제 금액보다 많이 환불하는 상태가 된다.

### 3.8 환불 완료와 VOID 재고 복구

**한 트랜잭션**

- 대상 refund를 `COMPLETED`로 전이한다.
- `refund.processed_at` 기록
- 각 `RefundItem` 수량만큼 실제 재고 수량을 복구한다.
- 각 `RefundItem`마다 `InventoryLedger`를 기록한다.
    - `reason_code = VOID`
    - `change_qty = +qty`
    - `ref_type = 'OrderItem'`
    - `ref_id = order_items.id`
- `COMPLETED` 상태 환불 누적 금액이 `payment.amount`와 같아졌다면 `Payment.status = CANCELED`로 전이한다.
- `Order.status`는 `PAID`를 유지한다.

**고정 규칙**

- 현재 active scope의 재고 복구 reason은 `VOID`만 사용한다.
- `Payment.status = CANCELED`는 전액 환불 완료 시에만 사용한다.
- 부분 환불에서는 `Payment.status`를 `SUCCESS`로 유지한다.

**이유**

- 환불 완료인데 재고가 복구되지 않으면 재고 수량이 틀어진다.
- 전액 환불이 끝났는데 `Payment.status`가 `SUCCESS`로 남으면 결제 사실 해석이 틀어진다.

---

## 4. 일부러 묶지 않는 처리

- 실제 provider HTTP adapter 호출은 외부 I/O라 DB 한 트랜잭션으로 묶지 않는다.
- 정합성 검증은 provider client boundary의 normalized result를 기준으로 수행한다.
- local / test adapter는 실제 HTTP 호출 없이도 동일한 상태 전이와 멱등 조건을 검증할 수 있어야 한다.
- `RefundStatus.REQUESTED → PROCESSING` 전이는 단독으로 처리해도 영구 불일치를 만들지 않는다.
- redirect 결과 표시, 화면 상태 갱신, 조회 응답 구성은 정합성 원자 단위가 아니다.
- 현재 문서는 이벤트 발행, 알림, 배치 보정 같은 후속 처리까지 묶지 않는다.

---

## 5. 명시적으로 막아야 하는 불가능 케이스

- `PLACED` 단계에서 재고 차감
- 재고 차감 없이 `Order.status = PAID`
- 재고 부족 / 음수 재고 상태에서 결제 성공 처리
- `Order.status != PLACED`인 주문에 대한 `/payments/ready`
- `SUCCESS` payment가 이미 있는 주문에 대한 추가 ready
- `CANCELED` 주문에 대한 ready
- `READY` 재요청에서 새 PG ready를 다시 호출해 다른 `transaction_id`를 여는 처리
- FAILED 재시도에서 기존 `FAILED` payment row를 덮어써 새 `transaction_id`로 재사용하는 처리
- 동일 `transaction_id`의 중복 성공 요청에서 상태 / 금액 / 재고 / ledger를 다시 반영하는 처리
- 동일 `transaction_id`인데 `order / amount / status` 해석이 충돌하는 처리
- `FAILED → SUCCESS`
- `CANCELED → SUCCESS`
- 결제 전 취소된 주문에 늦게 도착한 approve / webhook로 settlement를 수행하는 처리
- 일반 결제 실패를 주문 취소와 동일 처리해 `Order.status`를 `CANCELED`로 바꾸는 처리
- `refund.amount`와 `refund_items.amount` 합 불일치
- 누적 환불 수량 초과
- 누적 환불 금액이 `payment.amount` 초과
- `Refund.status = COMPLETED`인데 `Payment.status`가 `READY` 또는 `FAILED`인 상태
- 현재 active scope에서 `VOID` 대신 다른 reason으로 재고 복구를 처리하는 구현
