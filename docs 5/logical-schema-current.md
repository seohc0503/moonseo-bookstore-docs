# 현재 논리 스키마

> Logical Schema Current

이 문서는 Moonseo Bookstore Backend의 현재 구현 범위에 포함되는 주요 DB schema와 관계를 정리한다.

물리 table과 column 전체를 그대로 나열하기보다, 주문-결제-환불-재고 흐름을 이해하는 데 필요한 table, column, relation, code 값을 중심으로 정리한다. 현재 구현 흐름에 연결하지 않은 schema 잔존 요소와 확장 후보는 [확장 보류 범위](./reserved-scope.md)에서 따로 다룬다.

---

## 1. 대상 범위

현재 논리 스키마는 다음 범위를 대상으로 한다.

- 이메일 인증
- 회원 / 소셜 로그인 / RefreshToken
- 프로필 / 주소
- 카테고리 / 도서
- 장바구니
- 주문 / 결제 / 환불
- 재고 원장
- 대표 조회 인덱스

배송, 리뷰, 위시리스트, 고객센터, 파일 관리, 관리자 운영 로그, 통계 view는 현재 구현 범위에 포함하지 않는다.

---

## 2. ERD

![Moonseo Bookstore Backend ERD](./assets/moonseo-erd-current.png)

> 현재 공개 구현 범위의 주요 테이블과 관계를 요약한 ERD입니다. 상세 컬럼 설명과 범위 제외 항목은 아래 스키마 설명과 [확장 보류 범위](./reserved-scope.md)를 기준으로 합니다.

---

## 3. 현재 사용하는 코드 값

### 3.1 Lookup table 기반 코드

| Table | Code | 현재 해석 |
|---|---|---|
| `user_status` | `ACTIVE`, `WITHDRAWN` | 회원 활성 / 탈퇴 상태 |
| `book_status` | `ON_SALE`, `OUT_OF_STOCK`, `HIDDEN` | 판매 가능 / 품절 / 숨김 |
| `order_status` | `PLACED`, `PAID`, `CANCELED` | 주문 생성 / 결제 완료 / 결제 전 취소 |
| `payment_methods` | `KAKAOPAY` | 현재 주문 결제 흐름에서 사용하는 결제수단 |

`payment_methods`에는 확장 대비 seed 값이 일부 존재하지만, 현재 결제 흐름은 `KAKAOPAY` 기준으로 설명한다.

### 3.2 애플리케이션 관리 enum

| Enum | Code |
|---|---|
| `UserRole` | `USER`, `ADMIN` |
| `SocialProvider` | `GOOGLE` |
| `PaymentStatus` | `READY`, `SUCCESS`, `FAILED`, `CANCELED` |
| `RefundStatus` | `REQUESTED`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `InventoryReasonCode` | `ORDER`, `VOID` |

`InventoryLedger`는 현재 `ORDER`와 `VOID`만 사용한다. `ORDER`는 결제 성공에 따른 재고 차감, `VOID`는 환불 완료에 따른 재고 복구를 의미한다.

---

## 4. 주요 관계 요약

| 관계 | 의미 |
|---|---|
| `users` 1 : N `user_social` | 하나의 회원은 소셜 로그인 연결 정보를 여러 개 가질 수 있다. |
| `users` 1 : N `user_address` | 하나의 회원은 배송지 여러 개를 가질 수 있다. |
| `users` 1 : 1 `carts` | 회원별 장바구니는 하나다. |
| `users` 1 : N `orders` | 주문은 회원 기준으로 생성된다. |
| `users` 1 : N `refresh_tokens` | refresh token은 회원 기준으로 발급된다. |
| `categories` 1 : N `books` | 현재 카테고리는 flat category 기준으로 도서를 묶는다. |
| `book_status` 1 : N `books` | 도서 노출 / 주문 가능 여부를 상태 코드로 구분한다. |
| `carts` 1 : N `cart_items` | 장바구니는 여러 장바구니 상품을 가진다. |
| `books` 1 : N `cart_items` | 장바구니 상품은 도서를 참조한다. |
| `orders` 1 : N `order_items` | 주문은 주문 상품 snapshot을 가진다. |
| `books` 1 : N `order_items` | 주문 상품은 도서와 연결되며 주문 시점의 제목 / 가격 snapshot을 가진다. |
| `orders` 1 : N `payments` | 같은 주문에 결제 시도 이력이 여러 건 생길 수 있다. |
| `payments` 1 : N `refunds` | 결제 기준으로 환불 요청이 생성된다. |
| `refunds` 1 : N `refund_items` | 환불 요청은 여러 환불 상품을 가진다. |
| `order_items` 1 : N `refund_items` | 환불 상품은 주문 상품 기준으로 수량과 금액을 계산한다. |
| `books` 1 : N `inventory_ledger` | 재고 원장은 도서 기준으로 재고 증감을 기록한다. |
| `order_items` → `inventory_ledger` | 원장은 `ref_type = 'OrderItem'`, `ref_id = order_items.id`로 주문 상품을 참조한다. DB FK가 아니라 application-level reference다. |

---

## 5. 핵심 논리 스키마

### 5.1 이메일 인증 / 회원 / 인증

```text
EmailVerification [email_verifications]
├─ id (PK)
├─ email (UNIQUE)
├─ code
├─ expires_at
├─ used_at
├─ created_at
└─ updated_at
```

```text
UserStatus [user_status]
├─ id (PK)
└─ code (UNIQUE)              -- ACTIVE / WITHDRAWN
```

```text
User [users]
├─ id (PK)
├─ status_id → user_status.id
├─ email (UNIQUE)
├─ password_hash              -- 일반 가입자는 사용, 소셜 가입자는 NULL 허용
├─ name
├─ phone                      -- NULL 허용
├─ role                       -- USER / ADMIN
├─ last_login_at
├─ created_at
└─ updated_at
```

```text
UserSocial [user_social]
├─ id (PK)
├─ user_id → users.id
├─ provider                   -- GOOGLE
├─ provider_user_id
└─ linked_at
   ※ UNIQUE(provider, provider_user_id)
   ※ UNIQUE(user_id, provider)
```

```text
RefreshToken [refresh_tokens]
├─ id (PK)
├─ user_id → users.id
├─ token_hash (UNIQUE)
├─ expires_at
├─ revoked_at
└─ created_at
```

### 5.2 주소

```text
UserAddress [user_address]
├─ id (PK)
├─ user_id → users.id
├─ label
├─ recipient
├─ phone
├─ zip
├─ addr1
├─ addr2
├─ is_default_shipping
├─ is_default_shipping_flag   -- generated column
├─ created_at
└─ updated_at
   ※ UNIQUE(user_id, is_default_shipping_flag)
```

주소는 로그인한 본인의 데이터만 조회하거나 변경할 수 있다. 주문 생성 시 수령인, 연락처, 우편번호, 주소는 `orders`에 snapshot으로 저장한다.

`is_default_shipping_flag`는 사용자별 기본배송지를 하나로 제한하기 위한 generated column이다.

### 5.3 카탈로그

```text
Category [categories]
├─ id (PK)
├─ name
├─ display_order
├─ created_at
└─ updated_at
```

현재 카탈로그 API는 flat category 기준으로 설명한다.

```text
BookStatus [book_status]
├─ id (PK)
└─ code (UNIQUE)              -- ON_SALE / OUT_OF_STOCK / HIDDEN
```

```text
Book [books]
├─ id (PK)
├─ category_id → categories.id
├─ status_id → book_status.id
├─ isbn13 (UNIQUE)
├─ title
├─ author
├─ publisher
├─ published_at
├─ price                      -- 정가
├─ sale_price                 -- 판매가
├─ currency                   -- KRW
├─ stock_qty
├─ thumbnail_url
├─ created_at
└─ updated_at
```

`ON_SALE` 도서만 주문 생성 대상이 된다. `OUT_OF_STOCK` 도서는 카탈로그 조회에는 노출될 수 있지만 주문 생성은 허용하지 않는다. `HIDDEN` 도서는 카탈로그 목록 / 상세 / 검색에서 제외한다.

`thumbnail_url`은 현재 CloudFront 정적 asset 경로를 가리키는 값이며, 도서별 고유 표지 업로드 / 관리 기능은 현재 범위에 포함하지 않는다.

### 5.4 장바구니

```text
Cart [carts]
├─ id (PK)
├─ user_id → users.id (UNIQUE)
├─ created_at
└─ updated_at
```

```text
CartItem [cart_items]
├─ id (PK)
├─ cart_id → carts.id
├─ book_id → books.id
├─ qty
├─ price_snapshot
├─ created_at
└─ updated_at
   ※ UNIQUE(cart_id, book_id)
```

`cart_items.price_snapshot`은 장바구니 표시용 값이다. 주문 생성 시 결제 금액은 이 값을 그대로 신뢰하지 않고, 서버가 현재 `books.sale_price` 기준으로 다시 계산한다.

### 5.5 주문 / 결제 / 환불

```text
OrderStatus [order_status]
├─ id (PK)
└─ code (UNIQUE)              -- PLACED / PAID / CANCELED
```

```text
PaymentMethod [payment_methods]
├─ id (PK)
├─ code (UNIQUE)
├─ name
├─ active
├─ created_at
└─ updated_at
```

현재 주문 결제 흐름은 `KAKAOPAY` 결제수단을 사용한다.

```text
Order [orders]
├─ id (PK)
├─ user_id → users.id
├─ status_id → order_status.id
├─ payment_method_id → payment_methods.id
├─ order_no (UNIQUE)
├─ items_amount
├─ shipping_fee
├─ discount_amount
├─ pay_amount                 -- generated: items_amount + shipping_fee - discount_amount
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

```text
OrderItem [order_items]
├─ id (PK)
├─ order_id → orders.id
├─ book_id → books.id
├─ title_snapshot
├─ unit_price
├─ qty
├─ subtotal
├─ currency                   -- KRW
├─ created_at
└─ updated_at
   ※ UNIQUE(order_id, book_id)
```

```text
Payment [payments]
├─ id (PK)
├─ order_id → orders.id
├─ transaction_id (UNIQUE)
├─ amount
├─ currency                   -- KRW
├─ status                     -- READY / SUCCESS / FAILED / CANCELED
├─ created_at
├─ updated_at
├─ paid_at
├─ failed_at
├─ canceled_at
├─ raw_payload                -- 결제사 응답 payload
└─ success_flag               -- generated: status = 'SUCCESS'일 때만 1
   ※ UNIQUE(order_id, success_flag)
```

`payments.transaction_id`는 KakaoPay 거래 식별과 중복 성공 이벤트 판별에 사용하는 핵심 값이다. webhook은 이 값으로 settlement 대상 Payment를 찾고, approve / callback 흐름은 KakaoPay 응답의 `transactionId`가 저장된 `Payment.transactionId`와 일치하는지 검증한다. 동일 거래 성공 이벤트는 상태 변경, 재고 차감, 원장 기록을 다시 수행하지 않고, `transactionId`, 금액, 주문, 상태 해석이 충돌하면 settlement를 진행하지 않는다.

`success_flag`는 주문당 `SUCCESS` 결제를 최대 1건으로 제한하기 위한 generated column이다. `FAILED` 이후 재시도 Payment는 별도 row로 남길 수 있다.

```text
Refund [refunds]
├─ id (PK)
├─ payment_id → payments.id
├─ amount
├─ reason
├─ status                     -- REQUESTED / PROCESSING / COMPLETED / FAILED
├─ requested_at
└─ processed_at
```

```text
RefundItem [refund_items]
├─ id (PK)
├─ refund_id → refunds.id
├─ order_item_id → order_items.id
├─ qty
├─ amount
├─ created_at
└─ updated_at
   ※ UNIQUE(refund_id, order_item_id)
```

환불 금액은 클라이언트 입력으로 결정하지 않는다. `refund_items.amount`는 `order_items.unit_price × refund quantity`로 계산하고, `refund.amount`는 환불 상품 금액 합계와 일치해야 한다.

### 5.6 재고 원장

```text
InventoryLedger [inventory_ledger]
├─ id (PK)
├─ book_id → books.id
├─ change_qty
├─ reason_code                -- ORDER / VOID
├─ ref_type                   -- 현재는 'OrderItem'
├─ ref_id                     -- order_items.id
└─ occurred_at
```

재고 원장은 실제 `Book.stockQty` 변경과 함께 기록한다.

| reason_code | change_qty | 기록 시점 |
|---|---:|---|
| `ORDER` | 음수 | 결제 성공 settlement에서 재고 차감 시 |
| `VOID` | 양수 | 환불 완료 처리에서 재고 복구 시 |

---

## 6. 주문 / 결제 / 환불 정합성 연결

### 6.1 서버 기준 금액

금액 기준은 다음처럼 연결된다.

```text
Cart price snapshot = 장바구니 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

주문 생성 시 `orders.items_amount`, `orders.pay_amount`, `order_items.unit_price`, `order_items.subtotal`은 서버가 현재 `books.sale_price` 기준으로 계산한다.

### 6.2 결제 성공 settlement

주문 생성 시점에는 `PLACED` 주문과 `OrderItem` snapshot을 만들고, 재고는 차감하지 않는다.

결제 성공 settlement는 다음 변경을 하나의 DB 트랜잭션 안에서 처리한다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stock_qty decrease
InventoryLedger(reason_code = ORDER, change_qty = -qty)
```

이 흐름에서 `Payment` row lock은 같은 결제의 중복 settlement를 직렬화하고, `Book` row lock은 같은 도서 재고 차감 경쟁에서 재고 검증과 차감을 보호한다.

### 6.3 환불 요청과 환불 완료

환불 요청은 `Payment.status = SUCCESS`인 결제에 대해서만 생성된다.

환불 요청 시 검증하는 핵심 조건은 다음이다.

- 환불 요청자가 결제 주문의 소유자인지
- 환불 대상 `order_item_id`가 해당 결제의 주문에 속하는지
- 같은 요청 안에서 동일 `order_item_id`를 중복 지정하지 않았는지
- 주문 상품별 누적 환불 수량이 주문 수량을 초과하지 않는지
- 결제별 누적 환불 금액이 결제 금액을 초과하지 않는지
- `refund.amount == SUM(refund_items.amount)`인지

환불 완료는 다음 변경을 하나의 DB 트랜잭션 안에서 처리한다.

```text
Refund.status = COMPLETED
Book.stock_qty restore
InventoryLedger(reason_code = VOID, change_qty = +qty)
```

전액 환불이면 `Payment.status = CANCELED`로 변경될 수 있고, 부분 환불이면 `Payment.status = SUCCESS`를 유지한다. 결제 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다.

### 6.4 접근 경계

Profile, Address, Cart, Order, Payment ready / approve, Refund는 로그인한 사용자 기준으로 처리한다. 사용자별 데이터는 로그인한 본인의 데이터만 조회하거나 변경할 수 있다.

DB schema의 `user_id`, `order_id`, `payment_id` 관계는 이 접근 경계를 설명하는 기반이지만, 접근 제어 자체는 Security와 Service 검증에서 처리한다.

---

## 7. 대표 조회 인덱스

대표 조회 API 실행계획 점검 결과를 반영해 다음 인덱스를 migration으로 추가했다.

```text
idx_books_sale_price_asc_id_desc
idx_books_sale_price_desc_id_desc
idx_orders_user_created_id
```

| Index | 대상 조회 |
|---|---|
| `idx_books_sale_price_asc_id_desc` | 카탈로그 가격 오름차순 정렬 |
| `idx_books_sale_price_desc_id_desc` | 카탈로그 가격 내림차순 정렬 |
| `idx_orders_user_created_id` | 사용자 주문 목록 조회 |

이 인덱스는 대표 조회 3개를 대상으로 한 schema 변경이며, 전체 검색 기능 개선이나 별도 검색 엔진 도입은 현재 범위에 포함하지 않는다.

---

## 8. 현재 구현 범위에서 분리한 항목

다음 항목은 물리 schema 또는 초기 설계 흔적으로 남아 있더라도 현재 구현 흐름에는 포함하지 않는다. 세부 내용은 [확장 보류 범위](./reserved-scope.md)에서 정리한다.

- 배송 관련 table / code
- 위시리스트 / 리뷰 관련 table
- 공지 / FAQ / 문의 관련 table / code
- 파일 관리 / 관리자 운영 로그 관련 table
- 매출 통계 view
- 계층형 카테고리용 `categories.parent_id`
- 외부 도서 연동을 전제로 한 `books.ext_source`, `books.ext_payload`
- 현재 API 응답 / Entity에서 사용하지 않는 도서 부제 `books.subtitle`
- 현재 결제 흐름에서 사용하지 않는 결제수단 seed 값
- 현재 application enum에서 사용하지 않는 재고 원장 확장 값
