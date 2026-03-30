# 4. Logical Schema Specification

```java
User [users]
├─ id (PK)                    -- 사용자 PK
├─ email (UNIQUE)             -- 로그인 이메일(소셜 가입자는 연락용으로만 사용)
├─ status_id → user_status.id (FK)    -- 상태
├─ password_hash              -- 일반 가입자만 사용(소셜 은 NULL)
├─ name                       -- 이름
├─ phone                      -- 프로필 연락처 (NULL 허용, 가입 필수 아님)
├─ last_login_at              -- 마지막 로그인시각
├─ created_at                 -- 생성시각
└─ updated_at                 -- 수정시각
* users.phone은 프로필 연락처이며, 실제 배송 연락처는 user_address.phone에서 입력·검증되고, orders.receiver_phone에는 주문 시점 스냅샷으로 저장된다.

UserStatus (lookup) [user_status]
├─ id (PK)
└─ code                       -- 상태 코드(ACTIVE/WITHDRAWN)

UserSocial [user_social]
├─ id (PK)
├─ user_id → users.id (FK)    -- 소유 사용자
├─ provider                   -- 공급자(GOOGLE 등)
├─ provider_user_id           -- 공급자 내 사용자 ID
└─ linked_at                  -- 최초 연동시각
  ※ UNIQUE(provider, provider_user_id) -- 소셜 계정 고유쌍
  ※ UNIQUE(user_id, provider) -- 동일 provider 중복 연동 방지

UserAddress [user_address]
├─ id (PK)
├─ user_id → users.id (FK)    -- 소유 사용자
├─ label                      -- 라벨(집/회사 등)
├─ recipient                  -- 수령인 이름
├─ phone                      -- 연락처
├─ zip                        -- 우편번호
├─ addr1                      -- 주소1 기본주소(도로명/지번)
├─ addr2                      -- 주소2 상세주소(동/호수 등)
├─ is_default_shipping        -- 기본 배송지 여부
├─ created_at
└─ updated_at
  ※ 생성 컬럼 (is_default_shipping_flag) 사용
  ※ UNIQUE(user_id, is_default_shipping_flag) -- 사용자별 기본 배송지 1개 보장

Category [categories]
├─ id (PK)
├─ parent_id → categories.id (FK, self) -- 상위 카테고리
├─ name                                 -- 카테고리명
├─ display_order                        -- 정렬 순서
├─ created_at
└─ updated_at

Book [books]
├─ id (PK)
├─ category_id → categories.id (FK)  -- 소속 카테고리
├─ status_id → book_status.id (FK)   -- 판매 상태
├─ isbn13 (UNIQUE)          -- ISBN(13)
├─ title                    -- 제목
├─ subtitle                 -- 부제(옵션)
├─ author                   -- 저자
├─ publisher                -- 출판사
├─ published_at             -- 출간일(YYYY-MM-DD)
├─ price                    -- 정가
├─ sale_price               -- 판매가
├─ currency                 -- 통화(KRW 등)
├─ stock_qty                -- 재고 수량
├─ thumbnail_url            -- 썸네일 URL
├─ ext_source               -- 외부 연동 소스 출처(GOOGLE_BOOKS/...)
├─ ext_payload (JSON)       -- 외부 원본 응답(원문 JSON 백업)
├─ created_at
└─ updated_at

BookStatus (lookup) [book_status]
├─ id (PK)
└─ code                     -- 상태 코드(ON_SALE/...)

Cart [carts]
├─ id (PK)
├─ user_id → users.id (FK, UNIQUE)  -- 사용자별 1:1
├─ created_at
└─ updated_at

CartItem [cart_items]
├─ id (PK)
├─ cart_id → carts.id (FK)    -- 장바구니
├─ book_id → books.id (FK)    -- 도서
├─ qty                        -- 수량
├─ price_snapshot             -- 담을 당시 단가(이후 가격 변동 시 장바구니에서 표시)
├─ created_at
└─ updated_at
  ※ UNIQUE(cart_id, book_id)  -- 같은 도서 중복 방지

Order [orders]
├─ id (PK)
├─ user_id → users.id (FK)                     -- 주문자
├─ status_id → order_status.id (FK)            -- 주문 상태
├─ payment_method_id → payment_methods.id (FK) -- 결제수단
├─ order_no (UNIQUE)          -- 주문번호
├─ items_amount               -- 주문 상품 총액
├─ shipping_fee               -- 배송비
├─ discount_amount            -- 할인액
├─ pay_amount (generated)     -- 결제 합계(생성 컬럼)
├─ receiver_name              -- 수령인 이름 (스냅샷)
├─ receiver_phone             -- 수령인 연락처 (스냅샷)
├─ addr_zip                   -- 우편번호 (스냅샷)
├─ addr1                      -- 주소1 (스냅샷)
├─ addr2                      -- 주소2 (스냅샷)
├─ memo                       -- 배송 메모
├─ currency                   -- 통화
├─ canceled_at                -- 취소시각
├─ created_at
└─ updated_at
  * canceled_at : OrderStatus가 PLACED → CANCELED로 전이될 때만 기록
                  결제 SUCCESS 이후 무효화(VOID) 시에는 사용하지 않음

OrderItem [order_items]
├─ id (PK)
├─ order_id → orders.id (FK)  -- 주문
├─ book_id → books.id (FK)    -- 도서
├─ title_snapshot             -- 제목 (스냅샷)
├─ unit_price                 -- 단가 (스냅샷)
├─ qty                        -- 수량
├─ subtotal                   -- 소계
├─ currency                   -- 통화(주문과 동일해야 함)
├─ created_at
└─ updated_at
  ※ UNIQUE(order_id, book_id) -- 같은 도서 중복 방지

OrderStatus (lookup) [order_status]
├─ id (PK)
└─ code                       -- 상태 코드(PLACED/...)

PaymentMethod (lookup) [payment_methods]
├─ id (PK)
├─ code (UNIQUE)              -- 시스템 코드(KAKAOPAY 등)
├─ name                       -- 표시명
├─ active                     -- 사용 여부
├─ created_at
└─ updated_at

Payment [payments]            -- 거래 결과(영수증 성격)
├─ id (PK)
├─ order_id → orders.id (FK)  -- 대상 주문
├─ transaction_id (UNIQUE)    -- 거래 ID
├─ status                     -- READY/SUCCESS/... (enum-string)
├─ amount                     -- 결제 금액
├─ currency                   -- 통화
├─ raw_payload (JSON)         -- PG 원본 응답
├─ paid_at                    -- 결제 완료시각
├─ failed_at                  -- 결제 실패시각
├─ canceled_at                -- 결제 취소시각
├─ created_at
└─ updated_at
  ※ 생성 컬럼 (success_flag) 사용
  ※ UNIQUE(order_id, success_flag) -- 주문당 success 결제 1건 보장
  * UNIQUE(transaction_id)

Refund [refunds]
├─ id (PK)
├─ payment_id → payments.id (FK) -- 원 결제
├─ status                        -- REQUESTED/... (enum-string)
├─ amount                        -- 환불 금액
├─ reason                        -- 사유
├─ requested_at                  -- 요청시각
├─ processed_at                  -- 처리시각
└─ raw_payload (JSON)            -- PG 원본 응답

RefundItem [refund_items]
├─ id (PK)
├─ refund_id → refunds.id (FK)          -- 소속 환불
├─ order_item_id → order_items.id (FK)  -- 환불 대상 주문 아이템
├─ qty                                  -- 환불 수량
├─ amount                               -- 환불 금액
├─ created_at                           -- 생성시각
└─ updated_at                           -- 수정시각
  ※ UNIQUE(refund_id, order_item_id)    -- 같은 환불 내 동일 주문아이템 중복 방지

Shipment [shipments]
├─ id (PK)
├─ order_id → orders.id (FK)           -- 대상 주문
├─ status_id → shipment_status.id (FK) -- 배송 상태
├─ carrier                             -- CJ/LOGEN/... (enum-string)
├─ tracking_no                         -- 운송장 번호
├─ shipped_at                          -- 발송시각
├─ delivered_at                        -- 배송 완료시각
├─ created_at
└─ updated_at
  * UNIQUE(order_id) -- 주문당 출고 1건

ShipmentStatus (lookup) [shipment_status]
├─ id (PK)
└─ code              -- 상태 코드(READY/...)

InventoryLedger [inventory_ledger]
├─ id (PK)
├─ book_id → books.id (FK)    -- 도서
├─ change_qty                 -- 증감 수량(+/-)
├─ reason_code                -- ORDER/VOID/... (enum-string)
├─ ref_type                   -- 참조 타입(현재는 OrderItem 만)
├─ ref_id                     -- 참조 ID(해당 타입의 PK)
└─ occurred_at                -- 발생시각
  * ref_id는 FK 미구현, (ref_type, ref_id)로 식별

Wishlist [wishlists]
├─ id (PK)
├─ user_id → users.id (FK)    -- 사용자
├─ book_id → books.id (FK)    -- 도서
└─ created_at                 -- 추가시각
  ※ UNIQUE(user_id, book_id)  -- 동일 도서 중복 방지

Review [reviews]
├─ id (PK)
├─ user_id → users.id (FK)    -- 작성자
├─ book_id → books.id (FK)    -- 도서
├─ rating                     -- 평점(1~5)
├─ title                      -- 제목
├─ content                    -- 본문
├─ created_at
└─ updated_at
  ※ UNIQUE(user_id, book_id)  -- 사용자당 도서 1회

Notice [notices]
├─ id (PK)
├─ title                      -- 제목
├─ content                    -- 본문
├─ pinned                     -- 상단 고정 여부
├─ created_at
└─ updated_at

FAQ [faqs]
├─ id (PK)
├─ question                   -- 질문
├─ answer                     -- 답변
├─ display_order              -- 정렬 순서
├─ created_at
└─ updated_at

Inquiry [inquiries]
├─ id (PK)
├─ user_id → users.id (FK)            -- 작성자
├─ status_id → inquiry_status.id (FK) -- 상태
├─ subject                            -- 제목
├─ content                            -- 내용
└─ created_at

InquiryAnswer [inquiry_answers]
├─ id (PK)
├─ inquiry_id → inquiries.id (FK) -- 대상 문의
├─ admin_id → users.id (FK)       -- 답변 관리자
├─ content                        -- 답변
├─ created_at
└─ updated_at

InquiryStatus (lookup) [inquiry_status]
├─ id (PK)
└─ code                       -- 상태 코드(PENDING/ANSWERED)

File [files]
├─ id (PK)
├─ owner_type                 -- 소유 타입(Notice/Inquiry/Review) (enum-string)
├─ owner_id                   -- 소유 PK
├─ original_name              -- 원본 파일명(보여지는 파일명)
├─ stored_name                -- 저장 파일명(파일 관리에 사용)
├─ mime_type                  -- MIME(image/png, image/jpeg, application/pdf, ...)
├─ size                       -- 크기(byte)
├─ path_or_url                -- 경로 또는 URL(파일 실제 접근 경로)
├─ checksum                   -- 무결성 해시(SHA-256)
└─ created_at
  * owner_id는 FK 미구현, (owner_type, owner_id)로 식별

RefreshToken [refresh_tokens]
├─ id (PK)
├─ user_id → users.id (FK)    -- 토큰 소유자
├─ token_hash (UNIQUE)        -- 토큰 해시
├─ expires_at                 -- 만료시각
├─ revoked_at                 -- 폐기시각
└─ created_at

AdminLog [admin_logs]
├─ id (PK)
├─ admin_id → users.id (FK)   -- 관리자
├─ action                     -- 작업 종류 (enum-string)
├─ entity_type                -- 대상 타입(String: BOOK/ORDER/USER/REVIEW/…)
├─ entity_id                  -- 대상 PK
└─ created_at
  * entity_id는 FK 미구현, (entity_type, entity_id)로 식별

SalesStat (VIEW) [sales_stats]
├─ stat_date                  -- 집계 일자
├─ book_id                    -- 도서
├─ qty                        -- 판매 수량
└─ amount                     -- 판매 금액
```