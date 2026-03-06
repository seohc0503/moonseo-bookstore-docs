# 1. Domain Policy & State Rules

## 1) 상태 전이 규칙 (Allowed / Forbidden)

### 🔸 OrderStatusCode (lookup)

**( PLACED / PAID / CANCELED )**

**Allowed**

```yaml
PLACED → PAID
PLACED → CANCELED        (결제 전 취소)
```

**Forbidden**

- PAID → CANCELED (결제 승인 이후 주문 상태 취소 금지)
- CANCELED → (모든 상태 전이 금지)

**정책 의도**

- OrderStatus는 **주문의 금전·법적 상태만**을 표현한다.
- 결제 승인 이후의 물류 진행 상태는 **ShipmentStatus로 완전히 분리**하여 관리한다.
- 결제 SUCCESS 이후 출고 전 주문 무효화는 OrderStatus를 변경하지 않으며,
    
    **PAID 상태를 유지한 채 Refund 및 Inventory(VOID) 흐름으로 처리한다.**
    
- **OrderStatus = PAID 이면서 Shipment가 없는 상태는 정상적인 결제 완료 대기 상태이다.**

---

### 🔸 PaymentStatus (enum-string, application-managed)

**( READY / SUCCESS / FAILED / CANCELED )**

**Allowed**

```yaml
READY → SUCCESS
READY → FAILED

SUCCESS → CANCELED
조건:
  - SUM(refunds.amount where status=COMPLETED) == payment.amount
  - 해당 판정은 마지막 Refund가 COMPLETED 처리되는 트랜잭션 내에서 수행
```

Forbidden

- FAILED → SUCCESS
- CANCELED → SUCCESS

정책 의도

- 동일 `transaction_id`는 단방향 상태 머신이다.
- FAILED 상태의 Payment는 되돌릴 수 없다.
- 결제 재시도 정책
    - Payment FAILED 이후 사용자가 재시도할 경우:
        - 기존 Order는 유지한다.
        - 새로운 Payment 레코드를 생성한다.
        - 기존 Payment는 FAILED 상태로 유지한다.
    - 이로 인해 Order : Payment 관계는
        - 논리적으로는 1:N 이 가능하지만
        - 결제 성공(SUCCESS)은 주문당 1건만 존재하도록 제어한다.
    - 주문당 결제 성공은 Payment.status가 아니라 Payment.success_flag 기준으로 판정한다.
        
        DB는 UNIQUE(order_id, success_flag) 제약을 통해,
        
        success_flag = true 인 Payment가 주문당 1건만 존재하도록 강제한다.
        
        Service 로직은 사전 검증 및 명확한 에러 응답을 위한 보조 수단으로 사용한다.
        

---

### 🔸 RefundStatus (enum-string, application-managed)

**( REQUESTED / PROCESSING / COMPLETED / FAILED )**

**Allowed**

```yaml
REQUESTED  → PROCESSING → COMPLETED
REQUESTED  → FAILED
PROCESSING → FAILED
```

**Forbidden**

- COMPLETED → (모든 상태 전이 금지)

**정책 의도**

- 환불은 요청 / 처리 / 완료 / 실패의 명확한 단계로 관리한다.
- 환불 완료(COMPLETED)는 종착 상태로, 이후 변경할 수 없다.
- `refund_items.amount`는 클라이언트로부터 입력받지 않는다.
- 서버는 각 refund_item에 대해
    
    `order_items.unit_price × refund_items.qty`로 서버가 계산하여 amount를 저장한다.
    

---

### 🔸 ShipmentStatusCode (lookup)

**( READY / SHIPPED / DELIVERED / RETURNED )**

**Allowed**

```yaml
READY → SHIPPED → DELIVERED
DELIVERED → RETURNED
```

**정책 의도**

- 배송 상태는 주문 상태와 독립적으로 관리한다.
- Shipment 엔티티는 OrderStatus = PAID 인 주문에 한해 최초 생성 가능하다.
- Shipment 생성 시점부터 ShipmentStatus
    
    `(READY → SHIPPED → DELIVERED / RETURNED)` 의 상태 전이를 관리한다.
    
- 반품(Shipment = RETURNED)과 환불(Refund = COMPLETED)의 관계
    - ShipmentStatus = RETURNED 는
    반품 물류가 창고에 입고 완료되었음을 의미한다.
    - RETURNED 전이는 환불 상태와 독립적으로 수행될 수 있으며,
    환불 완료(Refund = COMPLETED)는 RETURNED 이후의 별도 금전 이벤트로 관리한다.
    - RETURNED 전이는 반품 입고 처리 트랜잭션 내에서 수행한다.
    (환불 COMPLETED는 별도 금전 이벤트로 이후 처리한다.)

---

## 2) 부분 환불 정합성 규칙 (필수 검증)

RefundCreate 요청은 **아래 모든 조건을 만족해야 한다.**

### A. 금액/수량 검증

- `refund.amount == SUM(refund_items.amount)`
- 각 refund_item:
    - `qty > 0`
    - `order_item_id`는 `payment.order_id`의 order_items 소속
- `refund_items.amount`는 서버가
    
    `order_items.unit_price × refund_items.qty`**로 계산하여 저장**한다.
    

### B. 누적 제한

- `SUM(기존 환불 qty + 신규 qty) ≤ order_item.qty`
- `SUM(완료 환불 금액 + 신규 refund.amount) ≤ payment.amount`

### C. 처리 결과

- refund_items 생성
- refunds.status 전이
- InventoryLedger 기록
    - `reason = RETURN`
    - `change_qty = +qty`
    - `ref_type = OrderItem`
    - `ref_id = order_item_id`

---

## 3) InventoryLedger 생성 규칙

- 현재 MVP 범위에서는 모든 InventoryLedger는 OrderItem 기준으로 기록한다.
- `ref_type`은 `'OrderItem'` 고정이며,
- `ref_id`는 반드시 존재하는 `order_items.id` 여야 한다.
- `reason_code`는 재고 변동의 성격을 구분하기 위한 용도이다.
- VOID는 결제 SUCCESS 이후, Shipment 생성 이전 상태에서만 허용된다.

| reason_code | 의미 |
| --- | --- |
| ORDER | 결제 SUCCESS에 따른 재고 차감 |
| VOID | 결제 SUCCESS 이후, 출고 전 주문 무효화에 따른 재고 복구 |
| RETURN | 출고 이후 반품/환불 완료에 따른 재고 복구 |
| MANUAL | 관리자 수동 재고 조정 |
- 향후 확장을 고려해 `ref_type` 컬럼은 유지한다.

---

## 4) 재고 반영 타이밍 및 트랜잭션 결속 규칙

| 이벤트 | 재고 |
| --- | --- |
| 결제 SUCCESS | ORDER (-) |
| 결제 SUCCESS 이후, 출고 전 주문 무효화 | VOID (+) |
| 환불/반품 완료 | RETURN (+) |

트랜잭션 결속 규칙

- 결제 승인(SUCCESS) 처리 트랜잭션 내에서 반드시 함께 수행한다:
    - `Payment.status = SUCCESS`
    - `Order.status = PAID`
    - `InventoryLedger` 기록 (`reason = ORDER`, `change_qty = -qty`)
- 위 세 작업은 분리될 수 없으며,
    
    하나라도 실패 시 전체 트랜잭션을 롤백한다.
    

Forbidden

- PLACED 단계에서 재고 차감
- 재고 반영 전 shipment 진행

---

## 5) Review 삭제 정책

- Review는 작성자 또는 관리자에 의해 삭제될 수 있다.
- 삭제는 물리 삭제(Hard delete) 이며 복구되지 않는다.
- 관리자에 의한 삭제의 경우:
    - 반드시 AdminLog를 기록한다.
- Review 삭제 이후:
    - 해당 주문, 결제, 환불 이력에는 영향을 주지 않는다.
    - Review는 Hard delete 되므로,
        
        동일 사용자-도서 조합에 대한 기존 row가 제거된 이후 재작성은 허용된다.
        
        (UNIQUE(user_id, book_id) 제약은 그대로 유지된다.)
        

---

## 6) 불가능 케이스 (409)

- payment SUCCESS & order PLACED 상태 유지
- refund COMPLETED & payment READY / FAILED
- refund.amount ≠ refund_items 합
- 누적 환불 qty 초과
- 총 환불 금액 > 결제 금액
- 재고 부족 상태에서 주문 생성
- 결제 전 출고 진행

※ 모든 불가능 케이스는 DB 오류가 아닌, Service 단에서 명시적으로 검증 후 409를 반환한다.