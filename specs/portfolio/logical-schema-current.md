# Logical Schema (Current Active Scope)

---

## 1. 현재 문서 범위

- 이메일 인증
- 회원 / 소셜 로그인 / RefreshToken
- 프로필 / 주소
- 카테고리 / 도서
- 장바구니
- 주문 / 결제 / 환불
- 재고 원장

---

## 2. 현재 범위의 lookup / code

### 2.1 Lookup Table

### UserStatus [user_status]

- `ACTIVE`
- `WITHDRAWN`

### BookStatus [book_status]

- `ON_SALE`
- `OUT_OF_STOCK`
- `HIDDEN`

### OrderStatus [order_status]

- `PLACED`
- `PAID`
- `CANCELED`

### PaymentMethod [payment_methods]

- 현재 active scope에서 주문 생성에 사용하는 결제수단은 `KAKAOPAY`다.

### 2.2 Application-managed Code

### UserRole

- `USER`
- `ADMIN`

### SocialProvider

- `GOOGLE`

### PaymentStatus

- `READY`
- `SUCCESS`
- `FAILED`
- `CANCELED`

### RefundStatus

- `REQUESTED`
- `PROCESSING`
- `COMPLETED`
- `FAILED`

### InventoryReasonCode

- `ORDER`
- `VOID`

---

## 3. 관계 요약

- `users` 1 : N `user_social`
- `users` 1 : N `user_address`
- `users` 1 : 1 `carts`
- `users` 1 : N `orders`
- `users` 1 : N `refresh_tokens`
- `categories` 1 : N `books`
- `book_status` 1 : N `books`
- `carts` 1 : N `cart_items`
- `books` 1 : N `cart_items`
- `order_status` 1 : N `orders`
- `payment_methods` 1 : N `orders`
- `orders` 1 : N `order_items`
- `books` 1 : N `order_items`
- `orders` 1 : N `payments`
- `payments` 1 : N `refunds`
- `refunds` 1 : N `refund_items`
- `order_items` 1 : N `refund_items`
- `books` 1 : N `inventory_ledger`

---

## 4. Logical Schema

### 4.1 이메일 인증 / 회원 / 인증

```java
EmailVerification [email_verifications]
├─ id (PK)
├─ email (UNIQUE)             -- 인증 대상 이메일
├─ code                       -- 인증 코드
├─ expires_at                 -- 만료 시각
├─ used_at                    -- 사용 완료 시각
├─ created_at
└─ updated_at
```

```java
UserStatus (lookup) [user_status]
├─ id (PK)
└─ code                       -- ACTIVE / WITHDRAWN
```

```java
User [users]
├─ id (PK)
├─ status_id → user_status.id (FK)
├─ email (UNIQUE)
├─ password_hash              -- 일반 가입자는 사용, 소셜 가입자는 NULL 허용
├─ name
├─ phone                      -- NULL 허용
├─ role                       -- USER / ADMIN
├─ last_login_at
├─ created_at
└─ updated_at
```

- `users.phone`은 프로필 연락처다.

```java
UserSocial [user_social]
├─ id (PK)
├─ user_id → users.id (FK)
├─ provider                   -- GOOGLE
├─ provider_user_id
└─ linked_at
  ※ UNIQUE(provider, provider_user_id)
  ※ UNIQUE(user_id, provider)
```

```java
RefreshToken [refresh_tokens]
├─ id (PK)
├─ user_id → users.id (FK)
├─ token_hash (UNIQUE)
├─ expires_at
├─ revoked_at
└─ created_at
```

---

### 4.2 주소

```java
UserAddress [user_address]
├─ id (PK)
├─ user_id → users.id (FK)
├─ label
├─ recipient
├─ phone
├─ zip
├─ addr1
├─ addr2
├─ is_default_shipping
├─ created_at
└─ updated_at
  ※ generated column: is_default_shipping_flag
  ※ UNIQUE(user_id, is_default_shipping_flag)
```

---

### 4.3 카탈로그

```java
Category [categories]
├─ id (PK)
├─ name
├─ display_order
├─ created_at
└─ updated_at
```

- 현재 범위에서는 flat category 기준으로 사용한다.

```java
BookStatus (lookup) [book_status]
├─ id (PK)
└─ code                       -- ON_SALE / OUT_OF_STOCK / HIDDEN
```

```java
Book [books]
├─ id (PK)
├─ category_id → categories.id (FK)
├─ status_id → book_status.id (FK)
├─ isbn13 (UNIQUE)
├─ title
├─ author
├─ publisher
├─ published_at
├─ price
├─ sale_price
├─ currency                   -- KRW
├─ stock_qty
├─ thumbnail_url
├─ created_at
└─ updated_at
```

---

### 4.4 장바구니

```java
Cart [carts]
├─ id (PK)
├─ user_id → users.id (FK, UNIQUE)
├─ created_at
└─ updated_at
```

```java
CartItem [cart_items]
├─ id (PK)
├─ cart_id → carts.id (FK)
├─ book_id → books.id (FK)
├─ qty
├─ price_snapshot
├─ created_at
└─ updated_at
  ※ UNIQUE(cart_id, book_id)
```

---

### 4.5 주문 / 결제 / 환불

```java
OrderStatus (lookup) [order_status]
├─ id (PK)
└─ code                       -- PLACED / PAID / CANCELED
```

```java
PaymentMethod (lookup) [payment_methods]
├─ id (PK)
├─ code (UNIQUE)
├─ name
├─ active
├─ created_at
└─ updated_at
```

```java
Order [orders]
├─ id (PK)
├─ user_id → users.id (FK)
├─ status_id → order_status.id (FK)
├─ payment_method_id → payment_methods.id (FK)
├─ order_no (UNIQUE)
├─ items_amount
├─ shipping_fee
├─ discount_amount
├─ pay_amount (generated)     -- items_amount + shipping_fee - discount_amount
├─ receiver_name
├─ receiver_phone
├─ addr_zip
├─ addr1
├─ addr2
├─ memo
├─ currency                   -- KRW
├─ canceled_at
├─ created_at
└─ updated_at
```

```java
OrderItem [order_items]
├─ id (PK)
├─ order_id → orders.id (FK)
├─ book_id → books.id (FK)
├─ title_snapshot
├─ unit_price
├─ qty
├─ subtotal
├─ currency                   -- KRW
├─ created_at
└─ updated_at
  ※ UNIQUE(order_id, book_id)
```

```java
Payment [payments]
├─ id (PK)
├─ order_id → orders.id (FK)
├─ transaction_id (UNIQUE)
├─ amount
├─ currency                   -- KRW
├─ status                     -- READY / SUCCESS / FAILED / CANCELED
├─ created_at
├─ updated_at
├─ paid_at
├─ failed_at
├─ canceled_at
├─ raw_payload (JSON)         -- PG 원문 payload
└─ success_flag (generated)   -- status='SUCCESS'일 때만 1
  ※ UNIQUE(order_id, success_flag)
```

```java
Refund [refunds]
├─ id (PK)
├─ payment_id → payments.id (FK)
├─ amount
├─ reason
├─ status                     -- REQUESTED / PROCESSING / COMPLETED / FAILED
├─ requested_at
├─ processed_at
└─ raw_payload (JSON)
```

```java
RefundItem [refund_items]
├─ id (PK)
├─ refund_id → refunds.id (FK)
├─ order_item_id → order_items.id (FK)
├─ qty
├─ amount
├─ created_at
└─ updated_at
  ※ UNIQUE(refund_id, order_item_id)
```

---

### 4.6 재고 원장

```java
InventoryLedger [inventory_ledger]
├─ id (PK)
├─ book_id → books.id (FK)
├─ change_qty
├─ reason_code                -- ORDER / VOID
├─ ref_type                   -- 현재 범위에서는 'OrderItem'
├─ ref_id
└─ occurred_at
```

---

## 5. 현재 범위에서 고정되는 핵심 해석

### 5.1 주소

- `recipient / phone / zip / addr1`는 필수다.
- 주소는 사용자당 최대 4개까지 허용한다.
- 활성 주소는 최소 1개 이상 유지한다.
- 기본배송지는 항상 정확히 1개여야 한다.
- 마지막 주소 삭제는 금지한다.
- 현재 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 지정해야 한다.
- 주문 시 주소 관련 컬럼은 `user_address` 기준 스냅샷이다.

### 5.2 가격 / 통화

- 통화는 전 구간 `KRW` 단일 고정이다.
- `books.price`는 정가다.
- `books.sale_price`는 실제 판매가다.
- `cart_items.price_snapshot`은 cart item이 마지막으로 add 흐름을 탄 시점의 `books.sale_price`다.
- 동일 도서를 다시 담으면 기존 cart item의 `qty`를 증가시키고, `price_snapshot`은 해당 시점의 현재 `books.sale_price`로 갱신한다.
- 주문 생성 시 `order_items.unit_price`, `order_items.subtotal`, `orders.items_amount`, `orders.pay_amount`는 서버가 현재 `books.sale_price` 기준으로 계산한다.
- `payments.amount`는 항상 `orders.pay_amount`다.
- `refund_items.amount`는 서버가 `order_items.unit_price × qty`로 계산한다.

### 5.3 주문 / 결제 상태 해석

- 현재 주문 진입은 cart 기반만 허용한다.
- 주문 생성 요청은 로그인 사용자의 `cart_item_ids`와 `addressId`를 사용한다.
- 주문 성공 시 선택된 cart item만 삭제한다.
- 주문 실패 시 cart는 변경하지 않는다.
- `orders.payment_method_id`는 현재 범위에서 `KAKAOPAY`로 고정한다.
- `orders.order_no`는 서버가 UUID 문자열로 생성한다.
- `OrderStatus`는 금전 / 법적 상태만 표현한다.
- 주문 상태 전이는 `PLACED → PAID`, `PLACED → CANCELED`만 허용한다.
- 결제 성공 이후 취소 / 무효화 / 환불은 `Order.status`를 되돌리지 않으며 `PAID`를 유지한다.
- `orders.canceled_at`은 `PLACED → CANCELED` 시점에만 기록한다.
- `PLACED` 단계에서는 재고를 차감하지 않는다.
- `/payments/ready`는 `Order.status = PLACED`인 주문에만 허용한다.
- `payments` row는 `/payments/ready`에서 PG `transaction_id` 확보 후 생성한다.
- `orders : payments`는 1 : N 구조다.
- `Payment.status` 전이는 `READY → SUCCESS`, `READY → FAILED`, `SUCCESS → CANCELED`만 사용한다.
- 같은 주문에 `READY` payment가 이미 있으면 기존 `READY` row를 재사용한다.
- 최초 ready 성공 시 PG ready 응답 원문은 `payments.raw_payload`에 저장한다.
- READY 재요청 시 redirect URL은 저장된 `payments.raw_payload` 기준으로 재응답한다.
- 새 Payment row는 직전 시도가 `FAILED`인 경우에만 추가 생성한다.
- `SUCCESS` payment가 이미 있으면 추가 ready는 허용하지 않는다.
- `CANCELED` 주문에는 ready를 생성하지 않는다.
- 주문당 `SUCCESS` 결제는 최대 1건이다.
- `payments.transaction_id`는 거래 식별자이며 unique다.
- approve와 webhook는 같은 settlement path로 합류한다.
- 먼저 도착한 이벤트가 settlement를 완료할 수 있다.
- 정확히 같은 `transaction_id`의 중복 성공 요청은 현재 settled result를 반환하고 상태 / 금액 / ledger를 다시 반영하지 않는다.
- 같은 `transaction_id`인데 order / amount / 상태 해석이 충돌하면 충돌로 처리한다.
- 결제 전 취소 시 해당 주문에 `READY` payment가 있으면 그 payment는 `FAILED`로 종료한다.
- 결제 전 취소 후 동일 `transaction_id`의 늦은 approve / webhook는 settlement를 수행하지 않는다.

### 5.4 환불 / 재고 원장

- 환불은 `Payment.status = SUCCESS`인 결제에만 연결된다.
- `refunds.reason`은 client free-text 사유이며 필수이고 blank를 허용하지 않는다.
- `RefundStatus`는 `REQUESTED → PROCESSING → COMPLETED` 또는 `REQUESTED / PROCESSING → FAILED` 흐름을 따른다.
- `COMPLETED` 이후에는 다른 상태로 전이하지 않는다.
- `refund.amount == SUM(refund_items.amount)`를 만족해야 한다.
- 각 `refund_items.qty`는 0보다 커야 한다.
- 각 `refund_items.order_item_id`는 해당 결제의 주문에 속해야 한다.
- 누적 환불 수량은 주문 수량을 초과할 수 없다.
- 누적 환불 금액은 결제 금액을 초과할 수 없다.
- 전액 환불 완료 시에만 `Payment.status = CANCELED`로 전이한다.
- 현재 범위에서 `inventory_ledger.reason_code`는 `ORDER`, `VOID`만 사용한다.
- 현재 범위에서 `inventory_ledger.ref_type`은 `OrderItem` 기준으로 사용한다.
- 결제 성공 처리 시 `Payment.status = SUCCESS`, `Order.status = PAID`, `InventoryLedger(ORDER)`는 같은 정합성 단위로 반영한다.
