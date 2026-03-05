# 2. Design Consistency Verification

---

## 1) 도메인 구조 고정 1:1 제약 (모델 구조 검증)

- `carts.user_id UNIQUE` (유저당 장바구니 1개)
- `shipments.order_id UNIQUE` (주문당 출고 1건)
- 주문당 결제 SUCCESS는 1건만 허용 (DB UNIQUE 제약 + Service 로직 이중 보장)

---

## 2) 핵심 비즈니스 UNIQUE 제약 (중복 방지 검증)

- `cart_items(cart_id, book_id)`
- `order_items(order_id, book_id)`
- `wishlists(user_id, book_id)`
- `reviews(user_id, book_id)`
- `user_social(provider, provider_user_id)`
- `user_social(user_id, provider)`
- `orders.order_no`
- `payments.transaction_id`
- `refund_items(refund_id, order_item_id)`
- `refresh_tokens.token_hash`

---

## 3) FK 방향성 검증 (참조 안정성)

- 모든 FK는 하위 → 상위
- 순환 참조 없음
- 삭제는 전부 `ON DELETE RESTRICT`

---

## 4) 기본 배송지 정책

- generated column: `is_default_shipping_flag`
- `UNIQUE(user_id, is_default_shipping_flag)`
- 새 기본 배송지 등록 시, 기존의 기본 배송지 자동 해제는 서비스 책임

---

## 5) 삭제 정책 간 정합성 검증 (충돌 없음)

| 엔티티 | 정책 |
| --- | --- |
| User | status=WITHDRAWN |
| Review | Hard delete |
| 주문/결제/환불 | 물리 삭제 금지 |
| AdminLog | entity_id는 FK 미구현 |
| File | Owner Entity 삭제 시 파일도 함께 물리 삭제 |

---

## 6) enum / lookup 분류 및 일치성 검증

### 1. lookup enum (DB lookup table + FK) (5)

- user_status (UserStatus)
- book_status (BookStatus)
- order_status (OrderStatus)
- shipment_status (ShipmentStatus)
- inquiry_status (InquiryStatus)

### 2. enum-string (VARCHAR column, application-managed) (6)

- payments.status (PaymentStatus)
- refunds.status (RefundStatus)
- inventory_ledger.reason_code (InventoryReasonCode)
- shipments.carrier (ShipmentCarrierCode)
- files.owner_type (FileOwnerType)
- books.ext_source (ExtSource)

### 3. code-only enum (DB 비관여) (1)

- admin (AdminAction)

※ ERD / Logical Schema / DTO / Code enum 간
enum 분류 및 값이 1:1로 일치하는지 기준으로 검증