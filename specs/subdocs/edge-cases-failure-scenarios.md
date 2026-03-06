# 1. Edge Case & Failure Scenarios (예외 및 실패 시나리오 정의)

### ☑️ 기준 전제

- Payment 생성 시점
    - `POST /orders`로 Order(PLACED) 생성 (Payment 없음)
    - `POST /payments/ready`에서 txid 확보 후 Payment(READY) 생성
    - approve/webhook에서 READY → SUCCESS/FAILED
- **OrderStatus는 단순하게 유지**
    - 주문의 금전·법적 상태만 표현
- **배송 상태는 Order가 아닌 Shipment의 책임**
- **OrderStatus 규칙**
    - `CANCELED` = 결제 전 취소 전용
    - 결제 SUCCESS 이후에는 OrderStatus를 절대 되돌리지 않음
- **결제 SUCCESS 이후 취소/반품**
    - OrderStatus 유지 (`PAID`)
    - Refund / Inventory / Shipment 흐름으로 처리
- **success_flag**
    - “이 주문이 **결제 성공을 한 번이라도 경험했는가**”를 나타내는 판별 기준
    - 결제 재시도 / 주문 재사용 판단의 기준값

---

### 🔸 CASE 1. 결제 전 취소 (PG 요청 전, 사용자 즉시 취소)

> 결제 버튼은 눌렀지만
> 
> 
> **PG 요청을 보내기 전에** 사용자가 취소
> 

### 타이밍 & 상태

```yaml
T0. POST /orders (Payment 없음)
    Order 생성         → PLACED

T1. 사용자 취소 클릭 (PG 요청 전)
    Order             → CANCELED
```

### 핵심 의미

- **PG 요청이 발생하지 않음**
- 외부 결제 실패 아님
- 결제 “실패”가 아니라 **결제 시도 이전 단계에서의 종료**
- Payment는 없음
    
    **→ transaction_id가 확보되어야 Payment 생성** (transaction_id UNIQUE, NOT NULL)
    
- Order를 **결제 전 무효 주문으로 명확히 종료**

---

### 🔸 CASE 2. 결제 시도 중 취소 (PG 화면 진입 후)

> PG 결제창까지 진입했으나
> 
> 
> 사용자가 닫기 / 취소 / 타임아웃
> 

### 타이밍 & 상태

```yaml
T0. POST /orders (Payment 없음)
    Order 생성         → PLACED

T1. POST /payments/ready (txid 확보)
    Order             → PLACED
    Payment 생성       → READY
    
T2. 사용자 취소 / 타임아웃
    Payment           → FAILED (PG 응답)
    Order             → CANCELED
```

### 핵심 의미

- **PG 요청이 실제로 발생**
- 결제 시도는 있었으나 **외부 시스템에서 실패**
- FAILED는 **“PG 요청 이후 실패”를 의미**
- 재고 차감 / 환불 등 후속 이벤트 없음

**CASE 1과 결과는 같지만, 의미는 완전히 다름**

- CASE 1: 결제 시도 철회 (PG 미도달)
- CASE 2: 결제 시도 후 실패 (PG 실패)

---

### 🔸 CASE 3. 결제 성공 → 정상 출고 → 배송 완료

### 타이밍 & 상태

```yaml
T0. POST /orders (Payment 없음)
    Order 생성         → PLACED

T1. /payments/ready
    Payment 생성       → READY

T2. PG 결제 승인
    Payment           → SUCCESS
    Order             → PAID
    InventoryLedger   → ORDER (-qty)

T3. 출고 처리 시작
    Shipment 생성     → READY

T4. 배송 진행
    Shipment          → SHIPPED → DELIVERED
```

### 핵심 의미

- OrderStatus는 PAID에서 멈춘다
- 출고·배송·완료는 ShipmentStatus만으로 표현
- ‘거래가 끝났는지’는
    
    → Payment + Shipment 조합으로 해석
    

Order는 돈의 사실, Shipment는 물류의 사실

---

### 🔸 CASE 4. 결제 성공 후 출고 전 취소 (전액 환불)

> 가장 중요한 케이스
> 
> 
> 출고(Shipment 생성) 이전 취소
> 

### 타이밍 & 상태

```yaml
T0. POST /orders (Payment 없음)
    Order 생성        → PLACED

T1. /payments/ready
    Payment 생성       → READY

T2. PG 결제 승인
    Payment           → SUCCESS
    Order             → PAID
    InventoryLedger   → ORDER (-qty)
    
T3. 관리자 취소 승인 (출고 전)
    Refund 생성        → REQUESTED → PROCESSING

T4. PG 환불 성공
    Refund             → COMPLETED
    InventoryLedger    → VOID (+qty)

T5. 환불 완료 판정
    Payment            → CANCELED
    Order              → PAID (유지)
```

### 핵심 의미

- **주문은 “결제된 사실”을 유지**
- 취소는 주문 상태가 아니라 **금전 이벤트**
- OrderStatus를 CANCELED로 돌리면 **이력 왜곡**
- “결제됐었다”는 사실은 지워지지 않음

---

### 🔸 CASE 5. 배송 완료 후 부분 환불 / 반품

### 타이밍 & 상태

```yaml
T0. 결제 성공 & 배송 완료
    Order              → PAID
    Payment            → SUCCESS
    Shipment           → DELIVERED
    InventoryLedger    → 이미 차감됨

T1. 반품 요청 승인
    Refund              → REQUESTED
    (반품 회수 지시)

T2. 반품 입고 완료
    Shipment            → RETURNED
    
T3. PG 환불 요청    
    Refund              → PROCESSING

T4. PG 환불 성공
    Refund              → COMPLETED
    InventoryLedger     → RETURN (+qty)
    Payment             → SUCCESS 유지 (부분 환불)
```

※ **전액 환불인 경우**

```yaml
Payment → CANCELED
Order   → PAID (유지)
```

### 핵심 의미

- **Order는 과거 사실의 기록**
- 배송 완료 이후에도 OrderStatus는 롤백되지 않음
- 반품/환불은 **사후 이벤트**

---

### 🔸 CASE 6. PG 결제 실패 후 재시도 성공

> 사용자가 결제 실패 → 다시 결제 버튼 클릭
> 

### 타이밍 & 상태

```yaml
T0. 최초 결제 시도
    Order      → PLACED
    Payment(1) → READY → FAILED

T1. 사용자 재시도
    Payment(2) → READY

T2. PG 결제 승인
    Payment(2)      → SUCCESS
    Order           → PAID
    success_flag    → TRUE
    InventoryLedger → ORDER (-qty)
```

### 핵심 의미

- **Order는 1개**
- Payment는 **여러 개 가능**
- 성공 여부 판단은 **SUCCESS Payment 기준**
- OrderStatus는 성공 시점에만 PAID

---

### 🔸 CASE 7. PG 승인 성공 후 Webhook 지연 / 중복 수신

> 실무에서 반드시 발생
> 

### 타이밍 & 상태

```yaml
T1. PG 승인 (동기 응답)
    Payment → SUCCESS
    Order   → PAID
    success_flag → TRUE

T2. Webhook 지연 도착
    동일 transaction_id 수신
    
**처리 규칙**
IF transaction_id 이미 SUCCESS 처리됨: 무시 (멱등성:idempotent)
```

### 핵심 의미

- transaction_id는 **절대 기준(멱등키)**
- Webhook은 **보조 수단**
- 상태 판단은 **DB Payment 레코드**

---

### 🔸 CASE 8. Webhook 먼저 도착, 프론트 리다이렉트 실패

> 사용자는 “결제 실패” 화면을 봤지만 실제로는 결제됨
> 

※ 이 케이스에서는 동기 응답을 판단 기준에서 제외한다

### 타이밍 & 상태

```yaml
T1. PG 승인  → Webhook SUCCESS
    Payment → SUCCESS
    Order   → PAID
    success_flag → TRUE

T2. 프론트 리다이렉트 실패
    사용자 화면은 실패 표시
```

### 핵심 의미

- **화면 ≠ 진실**
- 진실은 **DB 상태**
- Order는 이미 PAID → 재결제 차단

---

### 🔸 CASE 9. 환불 요청 후 환불 실패

### 타이밍 & 상태

```yaml
T1. 환불 요청
    Refund → REQUESTED → PROCESSING

T2. PG 환불 실패
    Refund → FAILED
    Payment → SUCCESS 유지
```

### 핵심 의미

- 환불 실패는 **결제 취소 아님**
- 금전 상태는 여전히 결제 완료
- Order / Payment 상태 변경 금지

---

### 🔸 CASE 10. 이중 결제 시도 (더블 클릭 / 새로고침)

### 타이밍 & 처리 규칙

```yaml
T0. 결제 버튼 연속 클릭

IF success_flag == FALSE:
    → 최초 SUCCESS만 인정

IF success_flag == TRUE:
    → 추가 결제 시도용 Payment 생성 차단
```

### 핵심 의미

- success_flag는 **이중 결제 방어 장치**
- “결제 성공을 경험한 주문”은 **닫힌 주문**
- 재결제는 반드시 **새 Order**

---

### ☑️ 최종 정리

### OrderStatus의 역할

| 상태 | 의미 |
| --- | --- |
| PLACED | 주문 의사 발생 |
| PAID | 결제 승인 사실 존재 |
| CANCELED | 결제 전 주문 무효 |

> 배송 완료 / 반품 완료 같은 개념은 Order에 존재하지 않는다
> 

---

### 책임 분리

| 책임 | 담당 |
| --- | --- |
| 주문의 법적·금전 상태 | Order |
| 결제 성공/실패 | Payment |
| 환불 상태 | Refund |
| 재고 증감 | InventoryLedger |
| 배송 진행 | Shipment |

### 절대 규칙 (설계 핵심)

- Order는 **되돌아가지 않는다**
- 결제/환불/배송은 **사건(Event)** 이다
- 재시도는 **Payment**, 재구매는 **Order**
- “성공한 적 있는 주문”은 **다시 쓰지 않는다**