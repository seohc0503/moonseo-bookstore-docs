# 결제 정산 락 경계와 재고 동시성 전략
> Settlement Lock Boundary & Stock Concurrency Strategy

Moonseo Bookstore Backend는 결제 성공 settlement에서 같은 Payment의 중복 settlement와 같은 Book의 재고 차감 경쟁을 서로 다른 lock 책임으로 분리한다.

이 결정은 동시성 처리를 과장하기 위한 것이 아니라, 결제 성공 시 함께 변경되어야 하는 값의 원자성과 재고 차감 기준을 명확히 하기 위한 것이다.

---

## 1. 결정 배경

결제 성공 settlement는 다음 변경을 하나의 DB transaction 안에서 처리한다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stockQty decrease
InventoryLedger(reason = ORDER, change_qty = -qty)
```

이 중 일부만 반영되면 결제, 주문, 재고, 원장이 서로 불일치한다. 예를 들어 Payment만 `SUCCESS`가 되고 재고가 차감되지 않거나, Order만 `PAID`가 되고 `InventoryLedger ORDER`가 누락되면 거래 흐름을 신뢰할 수 없다.

또한 동시성 경합은 두 종류로 나뉜다.

| 경합 | 설명 |
|---|---|
| 같은 Payment 중복 settlement | approve callback과 webhook이 같은 결제 성공 사실을 중복 전달하는 경우 |
| 같은 Book 재고 차감 경쟁 | 서로 다른 Payment가 같은 Book 재고를 동시에 차감하려는 경우 |

두 경합의 책임을 하나의 lock으로 섞으면 어떤 문제가 어떤 lock으로 보호되는지 설명하기 어렵다.

---

## 2. 선택한 결정

Payment row lock과 Book row lock의 책임을 분리한다.

| Lock | 책임 |
|---|---|
| Payment row lock | 같은 Payment에 대한 중복 settlement를 직렬화한다 |
| Book row lock | 같은 Book 재고를 동시에 차감하는 경쟁에서 재고 검증과 차감을 보호한다 |

Payment row lock은 `paymentId` 또는 `transactionId`로 settlement 대상 Payment를 찾을 때 사용한다.

```text
findSettlementTargetByIdForUpdate()
findSettlementTargetByTransactionIdForUpdate()
```

Book row lock은 settlement 대상 `OrderItem`에서 book id를 수집한 뒤, 차감 대상 Book row를 `id ASC` 순서로 조회할 때 사용한다.

```text
findAllByIdInForUpdateOrderByIdAsc()
```

재고 부족 검증과 `decreaseStock()` 호출은 locked Book instance 기준으로 수행한다.

---

## 3. 대안과 제외 이유

### 3.1 Payment lock만으로 재고 경쟁까지 보호한다고 설명

Payment row lock은 같은 Payment 중복 settlement를 막는 데 적합하다. 하지만 서로 다른 Payment가 같은 Book을 동시에 차감하는 경우에는 Payment row가 서로 다르다.

따라서 Payment row lock만으로 같은 Book 재고 경쟁을 보호한다고 설명할 수 없다.

### 3.2 OrderItem 기준으로만 재고 검증

`OrderItem`은 어떤 도서를 몇 개 주문했는지에 대한 snapshot이다. 실제 재고 값은 `books.stock_qty`에 있다.

재고 부족 검증과 차감은 현재 재고 row를 lock으로 잡은 뒤 수행해야 하므로, OrderItem만 기준으로 재고 동시성을 설명하는 방식은 제외했다.

### 3.3 재고 부족 시 가능한 값만 일부 반영

재고 부족이 발생했을 때 Payment 또는 Order 상태만 먼저 바꾸면 부분 성공 상태가 생긴다.

현재 settlement는 결제, 주문, 재고, 원장 변경을 하나의 transaction으로 묶고, 재고 부족이나 상태 불일치가 있으면 전체 변경을 반영하지 않는다.

---

## 4. 구현 기준

settlement는 다음 순서로 처리한다.

```text
1. Payment row lock 획득
2. transactionId / amount / Payment.status / Order.status 검증
3. 주문 상품 조회
4. 차감 대상 Book id 수집
5. Book id ASC 순서로 Book row lock 획득
6. locked Book 기준 재고 검증
7. Payment.status = SUCCESS
8. Payment.paidAt 기록
9. Order.status = PAID
10. locked Book 기준 Book.stockQty decrease
11. InventoryLedger(reason = ORDER, change_qty = -qty) 기록
```

고정 규칙은 다음과 같다.

- 신규 settlement는 `Payment.status = READY`, `Order.status = PLACED`인 경우에만 수행한다.
- 이미 `Payment.status = SUCCESS`인 동일 거래는 현재 결과를 반환한다.
- `FAILED` 또는 `CANCELED` Payment는 다시 `SUCCESS`로 되돌리지 않는다.
- `Order.status = CANCELED`인 주문에 늦게 도착한 approve callback이나 webhook은 settlement를 수행하지 않는다.
- 재고 부족이 확인되면 `Payment`, `Order`, `Book`, `InventoryLedger` 변경을 반영하지 않는다.
- `InventoryLedger ORDER`는 `OrderItem` 기준으로 기록하고, `ref_type = 'OrderItem'`, `ref_id = order_items.id`를 사용한다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- 같은 Payment에 대한 approve callback / webhook 중복 성공 이벤트를 Payment row lock, `transactionId` 검증, locked Payment 상태 확인으로 직렬화한다.
- 서로 다른 Payment가 같은 Book을 동시에 차감하는 경쟁은 Book row lock으로 보호한다.
- 재고 검증과 재고 차감 기준이 locked Book instance로 고정된다.
- settlement의 원자 단위가 `Payment SUCCESS`, `Order PAID`, `Book.stockQty decrease`, `InventoryLedger ORDER`로 유지된다.
- 재고 부족이나 상태 충돌 시 부분 반영을 남기지 않는다.

검증할 때는 다음을 확인한다.

- 같은 `transactionId`의 approve callback / webhook 중복 성공 이벤트가 재고 차감과 `ORDER` 원장을 반복하지 않는지
- 서로 다른 Payment가 같은 Book 재고를 동시에 차감할 때 성공 건수가 초기 재고를 초과하지 않는지
- 실패한 settlement에 `Payment SUCCESS`, `Order PAID`, `InventoryLedger ORDER` 일부만 남지 않는지
- settlement 이후 `Book.stockQty`가 음수가 되지 않는지
- `ORDER` 원장 수량 합계가 실제 재고 차감과 일치하는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
