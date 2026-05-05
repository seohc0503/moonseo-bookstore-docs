# Domain Policy & State Rules (Current Active Scope)

---

## 1. 문서 범위

- 본 문서는 current active scope 기준의 **상태 전이 / 정책 / 제약**만 다룬다.
- 포함 범위
    - 프로필 / 주소
    - 카탈로그
    - 장바구니
    - 주문 / 결제 / 환불
    - 재고 원장
    - 공개 / 보호 경계
- 제외 범위
    - Shipment
    - Wishlist / Review
    - Inquiry / Notice / FAQ
    - Admin 운영
    - Direct buy

---

## 2. 공개 / 보호 경계

| 구분 | 범위 | 규칙 |
| --- | --- | --- |
| Public | `/api/health`, `/auth/email-verifications/**`, `/auth/signup`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/oauth2/**`, `/login/oauth2/**`, Swagger / API docs, Catalog list / detail / search, Payment webhook | 인증 없이 접근 가능 |
| Authenticated + owner-only | Profile, Address, Cart, Order, Refund | 로그인 사용자 본인 리소스만 접근 가능 |
| Admin only | `/api/admin/**` | `ADMIN` role만 접근 가능 |
- 인증 실패는 `401`이다.
- 권한 부족 / 소유 위반은 `403`이다.
- 리소스 없음은 `404`다.
- user-scoped resource는 항상 owner-only다.
- payment webhook endpoint는 public이다.
- 현재 라인에서는 provider signature verification을 구현하지 않는다.
- 현재 라인에서 webhook 검증은 **필수 식별 필드(txid 등) 존재 확인 + 이를 `transaction_id` 기준 settlement에 연결**하는 수준으로 제한한다.

---

## 3. 상태 코드와 허용 전이

### 3.1 BookStatusCode

| 코드 | 의미 | 고정 규칙 |
| --- | --- | --- |
| `ON_SALE` | 판매 중 | public 목록 / 검색 / 상세의 기본 대상 |
| `OUT_OF_STOCK` | 품절 | 주문 불가 |
| `HIDDEN` | 판매 중지 | public 일반 목록에서 제외 |

---

### 3.2 OrderStatusCode

- 상태: `PLACED / PAID / CANCELED`

**허용 전이**

- `PLACED → PAID`
- `PLACED → CANCELED`

**금지 전이**

- `PAID → CANCELED`
- `CANCELED → *`

**고정 규칙**

- `OrderStatus`는 **금전 / 법적 상태만** 표현한다.
- 물류 상태는 `OrderStatus`에 섞지 않는다.
- 결제 성공 이후 취소 / 무효화 / 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.
- `OrderStatus.CANCELED`는 **결제 전 주문 취소**에만 사용한다.
- `orders.canceled_at`은 `PLACED → CANCELED` 시점에만 기록한다.

---

### 3.3 PaymentStatus

- 상태: `READY / SUCCESS / FAILED / CANCELED`

**허용 전이**

- `READY → SUCCESS`
- `READY → FAILED`
- `SUCCESS → CANCELED` (`전액 환불 완료` 시만)

**금지 전이**

- `FAILED → SUCCESS`
- `CANCELED → SUCCESS`

**고정 규칙**

- `payments.transaction_id`는 `NOT NULL + UNIQUE`다.
- `payments` row는 `/payments/ready`에서 PG `transaction_id` 확보 후 생성한다.
- `payments.amount`는 항상 `orders.pay_amount`다.
- ready 요청에서 amount는 클라이언트가 입력하지 않는다.
- `/payments/ready`는 `Order.status = PLACED`인 주문에만 허용한다.
- 같은 주문에 `READY` payment가 이미 있으면 기존 `READY` row를 재사용한다.
- 최초 ready 성공 시 PG ready 응답 원문 전체를 `payments.raw_payload`에 저장한다.
- READY 재요청 시에는 새 PG ready 호출 없이 저장된 `raw_payload`에서 redirect URL을 읽어 재응답한다.
- 새 `payments` row는 **직전 결제 시도가 `FAILED`인 경우에만** 추가 생성할 수 있다.
- 같은 주문에 `SUCCESS` payment가 이미 있으면 추가 ready는 허용하지 않는다.
- `CANCELED` 주문에는 ready를 생성하지 않는다.
- 결제 전 주문 취소로 `READY` payment를 종료할 때는 `FAILED`를 사용한다.
- `PaymentStatus.CANCELED`는 **전액 환불 완료**에만 사용한다.
- `success_flag`는 `SUCCESS` 결제에만 세팅하고, `READY / FAILED`는 `NULL`로 둔다.
- `UNIQUE(order_id, success_flag)`로 주문당 `SUCCESS` 결제는 최대 1건만 허용한다.

---

### 3.4 RefundStatus

- 상태: `REQUESTED / PROCESSING / COMPLETED / FAILED`

**허용 전이**

- `REQUESTED → PROCESSING → COMPLETED`
- `REQUESTED → FAILED`
- `PROCESSING → FAILED`

**금지 전이**

- `COMPLETED → *`

**고정 규칙**

- 환불은 `Payment.status = SUCCESS`인 결제에만 생성할 수 있다.
- `COMPLETED`는 종착 상태다.
- 환불 완료 시 `processed_at`을 기록한다.
- 전액 환불 완료 시에만 `Payment.status = CANCELED`로 전이한다.

---

### 3.5 InventoryReasonCode

- 현재 active scope에서 사용하는 reason은 `ORDER`, `VOID`만이다.

| 코드 | 의미 | 반영 시점 |
| --- | --- | --- |
| `ORDER` | 결제 성공에 따른 재고 차감(-) | settlement 성공 시 |
| `VOID` | 결제 성공 이후 무효화 / 환불 완료에 따른 재고 복구(+) | 환불 완료 처리 시 |

**고정 규칙**

- 현재 라인의 `InventoryLedger`는 항상 `OrderItem` 기준으로 기록한다.
- `ref_type = 'OrderItem'` 고정이다.
- `ref_id = order_items.id`를 사용한다.
- `PLACED` 단계에서는 재고를 차감하지 않는다.
- 현재 active line의 재고 복구 reason은 `VOID`만 사용한다.

---

## 4. 주소 / 연락처 정책

- `recipient / phone / zip / addr1`는 필수다.
- 주소는 사용자당 최대 4개까지 허용한다.
- 사용자는 활성 주소를 최소 1개 이상 유지해야 한다.
- 기본배송지는 항상 정확히 1개여야 한다.
- 마지막 주소 삭제는 금지한다.
- 현재 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 지정해야 한다.
- 기본배송지 자동 승격 로직은 사용하지 않는다.
- `users.phone`은 가입 필수값이 아니다.
- `users.phone`은 프로필 연락처로만 사용한다.
- 실제 배송 연락처는 `user_address.phone`에서 입력 / 검증한다.
- 주문 시 주소 스냅샷은 서버가 `addressId` 기준으로 채운다.
- 주문 시 배송 연락처는 `orders.receiver_phone`으로 스냅샷 저장한다.
- 타인 주소 접근은 허용하지 않는다.

---

## 5. 카탈로그 / 장바구니 정책

### 5.1 카탈로그

- Catalog list / detail / search는 public이다.
- public 일반 목록에서는 `HIDDEN` 도서를 제외한다.
- 도서 상세는 판매가, 상태, 썸네일, 기본 메타데이터를 반환한다.
- 현재 가격 기준은 `books.sale_price`다.

### 5.2 장바구니

- 사용자는 장바구니 1개를 가진다.
- 같은 도서는 장바구니 안에서 1개 row만 유지한다. (`UNIQUE(cart_id, book_id)`)
- 동일 도서를 다시 담을 때 새 row를 누적 생성하지 않고 기존 row의 `qty`를 증가시킨다.
- 동일 도서를 다시 담으면 `cart_items.price_snapshot`은 마지막 add 시점의 현재 `books.sale_price`로 갱신한다.
- `cart_items.price_snapshot`은 장바구니 표시용 정보성 값이며, 주문 금액 확정 기준이 아니다.
- 장바구니 조회 / 수정 / 삭제는 본인 장바구니 항목에만 허용한다.

---

## 6. 가격 / 통화 / 서버 권한 필드

### 6.1 가격 / 통화 정책

- 통화는 `KRW` 단일 고정이다.
- 클라이언트 입력으로 currency를 받지 않는다.
- `books.price`는 정가(reference)다.
- `books.sale_price`는 실제 판매가(payable price)다.
- 장바구니 표시 금액은 `cart_items.price_snapshot` 기준이며, `price_snapshot`은 마지막 add 시점의 현재 `books.sale_price`로 저장한다.
- 주문 / 결제 / 환불 금액 계산은 현재 라인에서 모두 `sale_price` 기준이다.
- 장바구니 snapshot과 현재 `sale_price`가 달라도 주문 생성 시 서버가 **항상 현재 `sale_price` 기준으로 재계산**한다.
- 현재 라인에서는 가격 변동이 있어도 주문 생성을 차단하지 않는다.
- 현재 라인에서는 별도 가격 변동 안내 응답을 구현하지 않는다.

### 6.2 서버 권한 필드

| 항목 | 고정 규칙 |
| --- | --- |
| `orders.payment_method_id` | 서버가 `payment_methods.code='KAKAOPAY'`를 조회해 채운다 |
| `orders.order_no` | 서버가 생성한다 |
| `orders.order_no` 형식 | `UUID.randomUUID().toString()` |
| `payments.amount` | 항상 `orders.pay_amount`를 사용한다 |
| `refund_items.amount` | 서버가 `order_items.unit_price × qty`로 계산한다 |
- 현재 라인에서 결제수단 선택 UI / API는 구현하지 않는다.
- `order_no`는 외부 입력을 받지 않는다.
- 사람이 읽기 쉬운 의미보다 고유성 보장을 우선한다.

---

## 7. 주문 / 결제 정책

### 7.1 주문 생성

- 현재 주문 진입 경로는 **장바구니 기반만 허용**한다.
- 주문 생성 요청은 **선택된 `cart_item_ids` 목록**과 `addressId`를 받는다.
- `cart_item_ids`와 `addressId`는 로그인 사용자 본인 리소스여야 한다.
- 주문 생성은 아래까지만 수행한다.
    - `Order(PLACED)` 생성
    - `OrderItem` 스냅샷 생성
    - 주문 금액 확정
    - 주소 스냅샷 저장
- `PLACED` 단계에서는 결제 반영 / 재고 차감을 하지 않는다.
- 주문 성공 시 선택된 cart item만 삭제한다.
- 선택되지 않은 cart item은 유지한다.
- 주문 실패 시 cart는 변경하지 않는다.

### 7.2 결제 전 주문 취소

- 결제 전 주문 취소는 본인 `PLACED` 주문에만 허용한다.
- 결제 전 주문 취소는 `PLACED → CANCELED`로만 처리한다.
- 이 단계에서는 재고 변화가 없다.
- 해당 주문에 `READY` payment가 있으면 그 payment는 `FAILED`로 종료한다.
- 결제 전 취소 후 동일 `transaction_id`의 늦은 approve / webhook는 settlement를 수행하지 않는다.

### 7.3 결제 ready / settlement

- `/payments/ready`는 본인 `Order.status = PLACED`인 주문에만 허용한다.
- PG 요청 금액도 서버가 `orders.pay_amount`로 결정한다.
- ready 재요청 시 기존 `READY`를 재사용한다.
- 새 payment 시도는 직전 시도가 `FAILED`일 때만 만든다.
- approve와 webhook는 **같은 settlement path**로 합류한다.
- 먼저 도착한 이벤트가 settlement를 완료할 수 있다.
- webhook raw payload는 저장한다.
- 진실(SoT)은 DB의 `Payment.status`다.
- redirect 결과나 화면 상태는 진실이 아니다.

### 7.4 settlement 정합성

결제 성공 처리 시 아래 3개는 **하나의 정합성 단위**로 함께 반영한다.

- `Payment.status = SUCCESS`
- `Order.status = PAID`
- `InventoryLedger(ORDER, -qty)`

고정 규칙:

- 위 3개는 분리할 수 없다.
- 부분 성공은 허용하지 않는다.
- 하나라도 실패하면 전체 트랜잭션을 롤백한다.
- 동일 `transaction_id`의 **정확히 같은 중복 성공 요청**은 현재 settled result를 반환하고 상태 / 금액 / ledger를 다시 반영하지 않는다.
- 같은 `transaction_id`인데 `order / amount / status` 해석이 충돌하면 명시적 충돌로 처리한다.
- 결제 성공 처리의 재고 차감 구간에서는 초과판매와 음수 재고를 방지해야 한다.

---

## 8. 환불 / 재고 복구 정책

### 8.1 환불 생성

- 환불은 본인 주문의 `Payment.status = SUCCESS` 건에만 생성할 수 있다.
- `refunds.reason`은 client free-text 사유다.
- `reason`은 필수이며 blank를 허용하지 않는다.
- 현재 라인에서는 별도 reason code enum을 만들지 않는다.
- `refund_items.amount`는 클라이언트 입력을 받지 않는다.
- 부분 환불 구조를 유지한다.

### 8.2 필수 검증

환불 생성 / 처리 시 아래를 모두 만족해야 한다.

- `refund.amount == SUM(refund_items.amount)`
- 각 `refund_item.qty > 0`
- 각 `refund_item.order_item_id`는 해당 payment의 order에 속해야 한다
- 누적 환불 수량은 각 `order_item.qty`를 초과할 수 없다
- 누적 환불 금액은 `payment.amount`를 초과할 수 없다
- 검증 실패는 명시적 충돌로 처리한다.

### 8.3 환불 완료와 재고 복구

- 환불 완료 시 `Refund.status = COMPLETED`로 전이한다.
- 환불 완료 시 `processed_at`을 기록한다.
- 환불 완료 시 해당 환불 수량만큼 `InventoryLedger(VOID, +qty)`를 기록한다.
- 현재 active line의 재고 복구 reason은 `VOID`만 사용한다.
- 전액 환불 완료 시에만 `Payment.status = CANCELED`로 전이한다.
- 결제 성공 이후 취소 / 무효화 / 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.

---

## 9. 명시적으로 막아야 하는 불가능 케이스

- `PAID → CANCELED`
- `CANCELED → *`
- `FAILED → SUCCESS`
- `CANCELED → SUCCESS`
- `COMPLETED → *`
- 본인 소유가 아닌 `addressId`, `cart_item_ids`, 주문, 환불 리소스 접근
- `Order.status != PLACED`인 주문에 대한 `/payments/ready`
- `SUCCESS` payment가 이미 있는 주문에 대한 추가 ready
- `CANCELED` 주문에 대한 ready
- `payment SUCCESS`인데 `order PLACED`가 유지되는 상태
- `refund COMPLETED`인데 `payment READY / FAILED`인 상태
- `refund.amount`와 `refund_items.amount` 합 불일치
- 누적 환불 수량 초과
- 누적 환불 금액 초과
- 동일 `transaction_id`에 대해 `order / amount / status` 해석이 충돌하는 요청
- 동일 `transaction_id`의 중복 성공 요청에서 상태 / 금액 / ledger를 다시 반영하는 처리
- 재고 부족 상태에서 결제 성공 처리
- 음수 재고가 발생하는 결제 성공 처리
- `PLACED` 단계에서 재고 차감
- 재고 차감 없이 `Order.status = PAID`를 만드는 처리
- 결제 전 취소된 주문에 대해 늦게 도착한 approve / webhook로 settlement를 다시 수행하는 처리
