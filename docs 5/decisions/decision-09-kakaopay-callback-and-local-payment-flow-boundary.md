# KakaoPay Callback / Local Payment Flow 경계 전략
> KakaoPay Callback & Local Payment Flow Boundary

Moonseo Bookstore Backend는 KakaoPay ready, 사용자 approve API, redirect callback, webhook을 구분하되, 결제 성공 처리는 공통 settlement 경로로 모은다.

이 결정은 외부 결제 redirect 수신 경로와 local backend runtime에서의 검증 경로를 혼동하지 않기 위한 경계 정리다. 결제사 요청 위변조 검증 같은 별도 보안 확장까지 구현했다는 의미는 아니다.

---

## 1. 결정 배경

결제 흐름에는 여러 진입점이 있다.

| 진입점 | 성격 |
|---|---|
| `POST /api/payments/ready` | 로그인 사용자가 본인 `PLACED` 주문에 대해 결제 준비를 시작하는 API |
| `POST /api/payments/approve` | 로그인 사용자가 ready 이후 approve를 요청하는 API |
| `GET /api/payments/kakaopay/approve` | KakaoPay redirect 이후 결제 성공 callback을 수신하는 public endpoint |
| `GET /api/payments/kakaopay/cancel` | KakaoPay redirect 이후 결제 중 취소 callback을 수신하는 public endpoint |
| `GET /api/payments/kakaopay/fail` | KakaoPay redirect 이후 결제 실패 callback을 수신하는 public endpoint |
| `POST /api/payments/webhook` | 외부 결제 결과 이벤트를 수신하는 public endpoint |

각 진입점이 서로 다른 상태 변경 정책을 가지면 결제 성공, 결제 실패, 결제 전 주문 취소, webhook 중복 이벤트의 해석이 갈라진다.

따라서 provider callback, 사용자 API, webhook은 진입점은 다르더라도 저장된 Payment와 Order 상태를 기준으로 같은 애플리케이션 정책에 합류해야 한다.

---

## 2. 선택한 결정

결제 성공 처리는 공통 settlement 경로로 모은다.

- 사용자 approve API는 `PaymentSettlementService.settleApprove()`로 합류한다.
- KakaoPay approve callback은 provider approve 호출 후 `PaymentSettlementService.settleProviderApprove()`로 합류한다.
- webhook은 `transactionId`와 `amount`를 추출한 뒤 `PaymentSettlementService.settleWebhook()`으로 합류한다.

KakaoPay callback endpoint는 public redirect 수신 경로로 둔다.

```text
GET /api/payments/kakaopay/approve
GET /api/payments/kakaopay/cancel
GET /api/payments/kakaopay/fail
```

callback 처리 후에는 JSON 응답이 아니라 설정된 결과 URL로 `302` redirect한다.

```text
approve callback → success URL
cancel callback  → cancel URL
fail callback    → fail URL
```

local backend runtime에서는 별도 결제 정책을 만들지 않는다. local adapter는 KakaoPay 응답을 대체하는 역할로 제한하고, 주문 / 결제 / 재고 상태 변경은 공통 Service 흐름에서 처리한다.

---

## 3. 대안과 제외 이유

### 3.1 callback과 사용자 approve API에 서로 다른 settlement 정책 적용

진입점마다 상태 변경 정책이 달라지면 같은 결제 성공 사실을 서로 다르게 처리할 수 있다. 특히 approve callback과 webhook이 같은 성공 이벤트를 중복 전달할 때 멱등 처리 기준이 흔들릴 수 있다.

따라서 결제 성공 처리는 공통 settlement로 모은다.

### 3.2 local 전용 결제 성공 / 취소 / 실패 정책 추가

local 환경에서 별도 정책을 만들면 실제 provider callback과 다른 상태 전이 흐름이 생긴다.

local flow의 목적은 별도 도메인 정책을 추가하는 것이 아니라, 같은 애플리케이션 흐름을 외부 provider 없이 재현하는 것이다. 따라서 local 전용 결제 정책은 제외한다.

### 3.3 fail callback을 주문 취소로 처리

결제 실패는 결제 시도 실패이지 주문 취소가 아니다. fail callback에서 `Order.status = CANCELED`로 전이하면 미결제 주문 재시도 정책과 충돌한다.

따라서 fail callback은 `READY` Payment를 `FAILED`로 종료하고, 주문은 `PLACED`로 유지한다.

---

## 4. 구현 기준

### 4.1 approve callback

approve callback은 다음 기준으로 처리한다.

1. `orderNo`와 `pg_token`을 확인한다.
2. 이미 `SUCCESS` Payment가 있으면 settled state를 확인하고 success URL로 redirect한다.
3. `READY` Payment가 있으면 provider approve를 호출한다.
4. KakaoPay 응답의 `transactionId`와 amount를 저장된 Payment와 대조한다.
5. 공통 settlement에서 `Payment.status = SUCCESS`, `Order.status = PAID`, 재고 차감, `InventoryLedger ORDER`를 처리한다.
6. 처리 후 success URL로 redirect한다.

### 4.2 cancel callback

cancel callback은 결제 진행 중 사용자가 중단한 흐름으로 처리한다.

```text
Order.status = PLACED → CANCELED
READY Payment.status = FAILED
Book.stockQty 변경 없음
InventoryLedger 기록 없음
```

처리 후 cancel URL로 redirect한다.

### 4.3 fail callback

fail callback은 결제 시도 실패로 처리한다.

```text
READY Payment.status = FAILED
Order.status = PLACED 유지
Book.stockQty 변경 없음
InventoryLedger 기록 없음
```

처리 후 fail URL로 redirect한다.

### 4.4 webhook

webhook은 `transactionId`와 `amount`를 필수 값으로 요구한다.

```text
transactionId
amount
```

저장된 Payment의 `transactionId`, `amount`, 현재 상태, 주문 상태가 요청과 충돌하면 settlement를 진행하지 않는다. 동일 `transactionId`의 중복 성공 이벤트는 현재 처리 결과를 반환하고 상태, 재고, 원장을 다시 변경하지 않는다.

### 4.5 local backend runtime

local backend runtime에서는 다음 기준을 따른다.

- local ready adapter는 `transactionId`, redirect URL, raw payload를 만들어준다.
- authenticated approve API는 외부 redirect 없이 settlement를 검증하기 위한 편의 진입점으로 사용할 수 있다.
- callback 흐름 자체를 확인할 때는 기존 KakaoPay callback endpoint를 호출한다.
- local 전용 주문 / 결제 / 재고 상태 전이 정책은 만들지 않는다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- 사용자 approve API, KakaoPay approve callback, webhook의 결제 성공 처리가 같은 settlement 기준으로 합류한다.
- `transactionId`와 amount 검증 기준이 하나로 유지된다.
- 같은 `transactionId`의 중복 성공 이벤트가 상태, 재고, 원장을 다시 변경하지 않는다.
- cancel callback과 fail callback의 의미가 분리된다.
- 결제 실패가 주문 취소로 처리되지 않는다.
- local backend runtime이 별도 도메인 정책을 갖지 않는다.

검증할 때는 다음을 확인한다.

- approve callback이 success URL로 `302` redirect하는지
- cancel callback이 `Order.status = CANCELED`, `Payment.status = FAILED`로 처리되는지
- fail callback이 `Payment.status = FAILED`만 처리하고 `Order.status = PLACED`를 유지하는지
- webhook이 `transactionId`와 amount를 필수로 검증하는지
- approve callback과 webhook 중복 성공 이벤트가 멱등 처리되는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
