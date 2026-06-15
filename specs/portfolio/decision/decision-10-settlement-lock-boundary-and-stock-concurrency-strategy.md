# Decision 10 - 결제 정산 락 경계와 재고 동시성 전략

> **Payment lock은 동일 Payment의 중복 settlement 방지 책임으로 제한하고, 재고 동시성은 차감 대상 Book row의 명시적 pessimistic lock으로 처리한다.**
> 

### Context

- 결제 성공 settlement는 `Payment.status = SUCCESS`, `Order.status = PAID`, `InventoryLedger(ORDER, -qty)`, `Book.stockQty` 차감을 하나의 transaction 안에서 처리한다.
- 기존 settlement 흐름은 Payment를 `PESSIMISTIC_WRITE`로 조회한 뒤, OrderItem과 Book을 조회해 재고를 검증하고 차감했다.
- 기존 동시성 검증 시도에서는 같은 Book의 재고 race를 직접 재현하려 했지만, 실제 코드에서는 settlement 초입의 Payment lock query가 `Order / User / OrderStatus`까지 `join fetch` 하고 있었다.
- 이 구조에서는 Book 재고 차감 지점에 도달하기 전에 transaction이 직렬화될 수 있다.
- 따라서 기존 `join fetch` 기반 Payment lock이 재고 동시성을 의도적으로 해결한다고 보기 어렵고, Payment 중복 settlement 방지와 Book 재고 차감 보호의 책임을 명확히 분리할 필요가 생겼다.

---

### Considerations

- **Payment lock의 책임**
    - Payment lock은 동일 Payment에 대해 approve / webhook이 중복 호출되어 settlement가 중복 반영되는 것을 막기 위한 장치다.
    - 같은 Payment row에 대한 중복 settlement는 반드시 직렬화되어야 한다.
    - 반면 서로 다른 Payment가 같은 User나 OrderStatus row를 공유한다는 이유만으로 불필요하게 직렬화되는 것은 Payment lock의 본래 책임을 넘어선다.
- **기존 join fetch lock의 문제**
    - settlement용 Payment lock query가 `Order / User / OrderStatus`까지 함께 fetch하면, lock 영향 범위가 실제 의도보다 넓어질 수 있다.
    - 이 구조는 Book 재고 race를 명시적으로 해결한 것이 아니라, 넓은 settlement 초입 lock으로 race 지점 도달을 가리는 형태가 될 수 있다.
    - 이후 query 구조가 바뀌면 가려져 있던 재고 race가 다시 드러날 수 있다.
- **Book row lock의 책임**
    - 재고 동시성의 실제 경합 지점은 `books.stock_qty`이다.
    - 같은 Book을 서로 다른 Order / Payment가 동시에 정산하려 할 때는 Book row 기준으로 직렬화되는 것이 자연스럽다.
    - 따라서 재고 부족 검증과 재고 차감은 locked Book instance 기준으로 수행해야 한다.
    - OrderItem은 어떤 Book을 몇 개 주문했는지에 대한 기준이며, 실제 재고값의 기준은 lock을 획득한 Book row여야 한다.

---

### Decision

- **settlement용 Payment lock query는 동일 payment의 중복 settlement 방지 책임으로 제한한다.**
    - `findSettlementTargetByIdForUpdate()`
    - `findSettlementTargetByTransactionIdForUpdate()`
    - 위 query는 Payment row lock 중심으로 정리한다.
    - Order / User / Order status 검증은 유지하되, 해당 row들이 Payment lock query의 `join fetch` lock 영향권에 들어가 불필요하게 직렬화되는 구조는 제거한다.
- **Book stock의 동시성은 차감 대상 Book row의 명시적 pessimistic lock으로 처리한다.**
    - settlement 대상 OrderItem에서 book id를 수집한다.
    - 차감 대상 Book row를 `books.id asc` 순서로 `PESSIMISTIC_WRITE` lock을 걸어 조회한다.
    - 재고 부족 검증은 locked Book instance의 `stockQty`를 기준으로 수행한다.
    - 재고 차감은 locked Book instance에 `decreaseStock()`을 호출하여 수행한다.
- **기존 OrderItem 기반 ledger 정책은 유지한다.**
    - `InventoryLedger(ORDER)`는 기존처럼 OrderItem을 기준으로 기록하고, `ref_type`, `ref_id`, `book_id` 정책을 바꾸지 않는다.
- **settlement transaction의 원자성은 유지한다.**
    - `Payment.status = SUCCESS`
    - `Order.status = PAID`
    - `InventoryLedger(ORDER, -qty)`
    - `Book.stockQty` 차감
    - 위 변경은 하나의 transaction 안에서 함께 반영한다.
    - 재고 부족 또는 상태 검증 실패 시 부분 반영을 남기지 않는다.
- **동시성 검증은 핵심 경합 시나리오와 불변조건 검증으로 고정한다.**
    - 같은 Book에 대해 서로 다른 Order / Payment 2건이 동시에 settlement를 시도하는 상황을 검증한다.
    - 검증 기준은 성공 Payment 수, PAID Order 수, ORDER ledger 수가 초기 재고를 초과하지 않고, `books.stock_qty`가 음수가 되지 않으며, 실패 건에 부분 반영이 남지 않는 것이다.

---

### Outcome

- settlement lock 책임이 Payment 중복 처리와 Book 재고 차감 보호로 분리된다.
- 동일 Payment에 대한 중복 approve / webhook 호출은 Payment lock으로 방어된다.
- 서로 다른 Payment가 같은 user / status row를 공유한다는 이유로 settlement 초입에서 불필요하게 직렬화될 가능성을 줄인다.
- 같은 Book에 대한 동시 settlement는 Book row lock 기준으로 직렬화되고, 재고 부족 검증과 차감 기준은 locked Book instance로 명확해진다.
- 재고 동시성 제어의 책임이 넓은 Payment lock에 묻히지 않고, Book row lock으로 명확해진다.
- 동시 결제 상황에서도 성공 Payment 수, PAID Order 수, ORDER edger 수가 초기 재고를 초과하지 않는지 검증할 수 있다.
