# 2. Transaction Consistency Strategy (트랜잭션 정합성 전략)

### 묶음 1) 결제 승인 성공 처리 (핵심 원자 단위)

한 트랜잭션

- `Payment.status = SUCCESS`
    - `Payment.paid_at` 세팅
- `Order.status = PAID`
- `InventoryLedger` INSERT
    - `reason_code = ORDER`
    - `change_qty = -qty`
    - `ref_type = OrderItem`
    - `ref_id = order_item_id`

이유

- 결제 성공, 주문 확정, 재고 차감은 동일한 금전 사실
- 하나라도 누락되면:
    - 결제는 됐는데 주문은 미결
    - 주문은 PAID인데 재고는 그대로
        
        → 회복 불가능한 불일치
        

---

### 묶음 2) 결제 전 취소 (주문 무효화)

한 트랜잭션

- `Payment.status = FAILED`
- `Order.status = CANCELED`
- `orders.canceled_at` 세팅

이유

- 결제 실패/취소와 주문 무효화는 동일 사건
- 이 단계에서는:
    - 재고 변화 ❌
    - 환불 ❌

---

### 묶음 3) 출고 생성 (출고 시작의 원자 단위)

한 트랜잭션

- 선행조건 검증
    - `Order.status = PAID`
    - 해당 주문에 기존 `Shipment` 없음
- `Shipment` 생성
    - `status = READY`

이유

- PAID가 아닌 주문에 Shipment가 생기면 상태 머신 붕괴
- “검증 + 생성”이 분리되면 중복 출고 가능성 발생

---

### 묶음 4) 환불 완료 확정 (부분/전액 공통)

한 트랜잭션

- `Refund.status = COMPLETED`
- `Refund.processed_at` 세팅
- `InventoryLedger` INSERT
    - 출고 전 무효화:
        - `reason_code = VOID`, `+qty`
    - 출고 이후 반품:
        - `reason_code = RETURN`, `+qty`
- 전액 환불인 경우에만
    - `Payment.status = CANCELED`
        - 판정 기준:
            
            `SUM(refunds.amount where status=COMPLETED) == payment.amount`
            

이유

- 환불 완료인데 재고가 안 돌아오면 재고 불일치
- 전액 환불인데 Payment가 SUCCESS로 남으면 회계 불일치
- ‘완료 판정’과 ‘후속 상태 반영’은 반드시 함께 가야 함

---

### 묶음 5) 환불 생성 (요청 접수의 원자 단위)

**한 트랜잭션**

- `refund_items` 생성
    - `qty`만 클라이언트 입력
    - `amount = order_items.unit_price × qty` (서버 계산)
- `refunds` 생성
    - `status = REQUESTED`
- `refund.amount = SUM(refund_items.amount)` 확정 저장

**이유**

- `refund.amount ≠ refund_items 합` 은 불가능 케이스
- 생성 시점에서 원자적으로 확정하지 않으면, 이후 상태 전이에서 **검증 불가능**

---

## 묶음 6) 결제 재시도 시작 (새 Payment 발급)

**한 트랜잭션**

- 선행조건 검증
    - `Order.status = PLACED`
    - 해당 주문에 `success_flag = true` 인 Payment 없음
- 새로운 `Payment` 생성
    - `status = READY`

**이유**

- `UNIQUE(order_id, success_flag)` 제약을 **경쟁 상태 없이 안전하게 만족**시키려면
    - 검증 + 생성이 분리되면 안 됨

---

## 묶음 7) 반품 입고 완료 처리 (Shipment RETURNED)

**한 트랜잭션**

- `Shipment.status = RETURNED`

**이유**

- RETURNED는 **물류 사실**
- 환불과 독립 이벤트
- 반품 입고 기록 자체는 원자적으로 남아야 함

(이후 환불은 **별도 트랜잭션**)

---

## ❌ 일부러 묶지 않은 것들

- `Shipment SHIPPED → DELIVERED`
- `Refund REQUESTED → PROCESSING`
- 조회용 상태 동기화
- 알림/이벤트 발행
- AdminLog 기록

> 이들은 실패해도 영구 불일치가 발생하지 않기 때문
> 

---