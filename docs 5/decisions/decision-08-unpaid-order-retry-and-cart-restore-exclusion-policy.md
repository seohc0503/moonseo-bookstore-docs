# 미결제 주문 재시도 및 Cart 복구 제외 정책
> Unpaid Order Retry & Cart Restore Exclusion Policy

Moonseo Bookstore Backend는 주문 생성에 성공한 장바구니 항목을 `Order`와 `OrderItem`으로 전환한 뒤, 결제 실패나 결제창 이탈이 발생해도 장바구니로 자동 복구하지 않는다.

이 결정은 주문 생성 이후의 기준 상태를 Cart가 아니라 `PLACED` 주문으로 고정하고, 결제 재시도와 주문 취소를 주문 기준으로 처리하기 위한 정책이다.

---

## 1. 결정 배경

주문 생성은 사용자가 장바구니 상품 중 일부를 선택해 구매 의사를 확정하는 단계다. 이때 서버는 선택한 `cartItemIds`와 `addressId`가 로그인한 사용자의 데이터인지 확인하고, `Order.status = PLACED` 주문과 `OrderItem` snapshot을 생성한다.

주문 생성이 성공하면 선택한 cart item은 삭제된다. 이후 결제 준비, 결제 승인, callback, webhook으로 이어질 수 있지만, 결제 실패나 결제창 이탈도 발생할 수 있다.

이때 삭제된 cart item을 자동 복구하면 다음 문제가 생긴다.

- 주문 당시 가격과 현재 `books.sale_price`가 다를 수 있다.
- 현재 재고 또는 도서 상태가 주문 당시와 다를 수 있다.
- 같은 도서를 사용자가 이미 다시 장바구니에 담았을 수 있다.
- 결제 실패와 주문 취소의 의미가 섞일 수 있다.

---

## 2. 선택한 결정

주문 생성 이후에는 Cart가 아니라 Order를 기준으로 후속 흐름을 처리한다.

선택한 결정은 다음과 같다.

1. 주문 생성 성공 시 선택한 cart item은 삭제한다.
2. 주문 생성 직후 상태는 `Order.status = PLACED`다.
3. 주문 생성 단계에서는 재고를 차감하지 않고 `InventoryLedger ORDER`도 기록하지 않는다.
4. 결제 실패 시 `Payment.status = FAILED`로 기록하고 `Order.status = PLACED`를 유지한다.
5. 사용자는 같은 `PLACED` 주문에 대해 결제를 다시 시도할 수 있다.
6. 기존 `READY` Payment가 있으면 새 ready 요청을 만들지 않고 기존 ready 결과를 재사용한다.
7. 직전 결제 시도가 `FAILED`인 경우에만 새 Payment row를 만들 수 있다.
8. 사용자가 명시적으로 결제 전 주문 취소를 요청하면 `Order.status = CANCELED`로 전이하고, 기존 `READY` Payment가 있으면 `FAILED`로 종료한다.
9. 주문 취소나 결제 실패가 발생해도 삭제된 cart item은 자동 복구하지 않는다.

---

## 3. 대안과 제외 이유

### 3.1 결제 실패 시 cart item 자동 복구

사용자 입장에서는 다시 장바구니에서 결제를 시작할 수 있어 단순해 보인다. 하지만 복구 시점의 가격, 재고, 도서 상태, 기존 장바구니 항목과의 수량 병합 정책을 모두 다시 정의해야 한다.

주문이 이미 생성된 뒤에는 주문 상품 snapshot이 후속 거래의 기준이 되므로, 자동 복구는 제외했다.

### 3.2 결제 실패 시 주문 자동 취소

결제 실패는 결제 시도 하나가 실패한 사건이다. 사용자가 주문 자체를 취소했다는 뜻은 아니다.

결제 실패를 주문 취소로 처리하면 같은 `PLACED` 주문에 대한 결제 재시도 정책과 충돌한다. 따라서 결제 실패는 `Payment.status = FAILED`로 기록하고 주문은 `PLACED`로 유지한다.

### 3.3 주문 생성 시점에 재고 차감

주문 생성 시 재고를 차감하면 결제 실패, 결제 이탈, 주문 취소 시 재고 복구를 추가로 처리해야 한다.

현재 거래 흐름에서는 결제 성공 settlement에서만 재고를 차감하고 `InventoryLedger ORDER`를 기록한다. 따라서 주문 생성 단계의 재고 차감은 제외했다.

---

## 4. 구현 기준

### 4.1 주문 생성

주문 생성은 다음 변경을 하나의 transaction으로 처리한다.

```text
Order.status = PLACED
OrderItem snapshot 생성
Order.itemsAmount / shippingFee / discountAmount 저장
Order.payAmount = itemsAmount + shippingFee - discountAmount 기준으로 산출
주문 배송지 snapshot 저장
선택 장바구니 항목 삭제
```

이 단계에서는 다음을 수행하지 않는다.

- Payment 생성
- `Book.stockQty` 차감
- `InventoryLedger ORDER` 기록
- Refund 생성
- cart item 자동 복구 예약

### 4.2 Payment ready 재시도

`/api/payments/ready`는 로그인한 본인의 `PLACED` 주문에 대해서만 허용한다.

ready 요청은 다음 기준을 따른다.

| 상태 | 처리 |
|---|---|
| 같은 주문에 `READY` Payment 존재 | 기존 `READY` Payment와 redirect URL 재사용 |
| 같은 주문에 `SUCCESS` Payment 존재 | 새 ready 요청 거부 |
| 직전 Payment가 `FAILED` | 새 Payment row 생성 가능 |
| 직전 Payment가 `READY`, `SUCCESS`, `CANCELED` | 새 Payment row 생성 거부 |

Payment 금액은 `orders.pay_amount`를 사용한다.

### 4.3 결제 실패와 결제 전 주문 취소

결제 실패는 다음처럼 처리한다.

```text
Payment.status = FAILED
Order.status = PLACED 유지
Book.stockQty 변경 없음
InventoryLedger 기록 없음
```

결제 전 주문 취소는 다음처럼 처리한다.

```text
Order.status = CANCELED
기존 READY Payment가 있으면 Payment.status = FAILED
Book.stockQty 변경 없음
InventoryLedger 기록 없음
```

결제 실패와 결제 전 주문 취소는 같은 사건으로 보지 않는다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- Cart는 구매 후보 목록, Order는 주문 생성 이후 거래 후보로 책임이 분리된다.
- 주문 생성 이후 기준 상태가 `PLACED` 주문으로 고정된다.
- 결제 실패가 주문 취소로 해석되지 않는다.
- 같은 미결제 주문에 대해 결제 재시도를 제공할 수 있다.
- cart item 자동 복구로 인한 가격, 재고, 수량 병합 문제를 만들지 않는다.
- 재고 차감은 결제 성공 settlement에서만 수행된다.

검증할 때는 다음을 확인한다.

- 주문 생성 성공 후 선택 cart item이 삭제되는지
- 주문 생성 직후 `Order.status = PLACED`인지
- 결제 실패 후 `Payment.status = FAILED`, `Order.status = PLACED`가 유지되는지
- 기존 `READY` Payment가 있으면 ready 요청이 재사용되는지
- `FAILED` 이후 새 Payment row를 만들 수 있는지
- 주문 취소 후 `Order.status = CANCELED`가 되고 이후 ready가 거부되는지
- 결제 실패나 주문 취소 시 cart item이 자동 복구되지 않는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
