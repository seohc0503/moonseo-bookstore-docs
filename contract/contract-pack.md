# contract-pack

```rust
# Moonseo Bookstore Contract Pack

## 0. Document Role

- 어떤 문서들보다도 moonseo-bookstore repository의 실제 코드가 최우선 기준이다.
- 이 문서는 프로젝트 전역의 **고정 규칙**을 정의한다.
- 이 문서는 진행 상태를 기록하지 않는다.
- 슬라이스별 완료 조건은 `contract/dod.md`를 따른다.
- 슬라이스 순서와 구현 라인 경계는 `contract/slice-index.md`를 따른다.
- 문서 충돌 시 우선순위는 아래와 같다.
  - `Contract Pack > Slice Index > DoD > specs`
- 물리 DB 스키마가 현재 활성 범위보다 넓을 수 있다.
- 물리 DB에 reserved 테이블/컬럼이 남아 있어도, 현재 코드/문서/설명은 **active scope** 기준으로 작성한다.
- reserved 흔적을 숨기기 위한 삭제 migration은 만들지 않는다.

---

## 1. Build Optimization Context

- 이 프로젝트는 **좁고 설명 가능한 핵심 거래 흐름**을 먼저 완성하는 것을 우선한다.
- breadth 확장보다 완주 가능성, 시간 효율, 설명 가능성을 우선한다.
- 깊게 투자하는 영역은 주문 / 결제 / 환불 / 재고 / 동시성 / 배포다.
- 그 외 기능은 현재 라인에서 최소 범위로 제한한다.

---

## 2. Line Guard

- `Foundation Line = S01 ~ S06`
- `Core Implementation Line = S07 ~ S30`
- `Post-Core Extension Line = S31 ~ S34`
- `Reserved`와 `Dropped`는 현재 구현 대상이 아니다.
- 현재 슬라이스가 `Foundation` 또는 `Core Implementation`에 속하면, 후속 라인 기능을 선구현하지 않는다.
- `Core Implementation Line`에서 구현하지 않는 범위:
  - Shipment
  - Admin 조회/운영 기능
  - sales_stats API
  - QueryDSL
  - S3 업로드
  - Wishlist / Review
  - Notice / FAQ / Inquiry
  - Direct buy
  - 외부 Book Import API
  - CD / HTTPS / 관측 플랫폼 / 대시보드 / 알림 / APM / tracing / Postman 패키징
- `Post-Core Extension Line`에서 새로 열리는 범위는 아래로 제한한다.
  - S31: 동시성 안정화
  - S32: Shipment 최소
  - S33: Admin 조회 최소
  - S34: 회귀 / 릴리즈 v0.2

---

## 3. Public / Protected API Boundary

- Public
  - `/api/health`
  - `/api/auth/email-verifications/**`
  - `/api/auth/signup`
  - `/api/auth/login`
  - `/api/auth/refresh`
  - `/api/auth/logout`
  - `/oauth2/**`
  - `/login/oauth2/**`
  - Swagger / API docs
  - Catalog list / detail / search endpoints
  - Payment webhook endpoint
- Authenticated
  - Profile
  - Address
  - Cart
  - Order
  - Refund
- Admin
  - `/api/admin/**`

- 현재 라인의 public health endpoint 는 `/api/health`다.
- Spring Boot Actuator endpoint 는 current line 에서 public endpoint 로 열지 않는다.
- 최소 모니터링용 `/actuator/health`, `/actuator/info`, `/actuator/metrics` 는 local/dev 또는 제한된 내부 노출 전제로만 사용한다.
- Catalog / Search / Book Detail은 현재 라인에서 **public**으로 연다.
- Cart / Order / Refund / Address / Profile은 authenticated로 유지한다.
- Payment webhook endpoint는 public으로 열고, 현재 라인에서는 provider 서명 검증을 구현하지 않는다.
- 현재 라인에서 webhook 검증은 **필수 필드(txid 등) 존재 확인 + txid 기준 settlement 연결** 수준으로 제한한다.

---

## 4. Address Policy

- 주소는 사용자당 **최대 4개**까지 허용한다.
- 사용자는 활성 주소를 **최소 1개 이상** 가져야 한다.
- 활성 주소 중 기본배송지는 항상 **정확히 1개**여야 한다.
- 마지막 주소 삭제는 금지한다.
- 현재 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 지정해야 한다.
- 기본배송지 자동 승격 로직은 사용하지 않는다.
- `recipient / phone / zip / addr1`는 필수다.
- 주문 시 주소 스냅샷은 서버가 `addressId` 기준으로 채운다.

---

## 5. Catalog Data Provision Policy

- 기존 `V3__seed_demo_data.sql`의 소량 데이터는 **smoke test / 기초 확인용**으로만 본다.
- 실제 Catalog / Search / Paging 검증용 bulk 데이터는 **S09의 비공개 bootstrap importer**로 공급한다.
- 현재 라인의 bulk catalog 공급 방식은 아래로 고정한다.
  - public API 아님
  - admin API 아님
  - multipart 업로드 아님
  - S3 / files 테이블 연동 아님
  - classpath CSV를 읽는 비공개 bootstrap importer
- bootstrap importer 구현 방식은 **`ApplicationRunner + @ConditionalOnProperty`**로 고정한다.
- bootstrap 활성 프로퍼티는 **`moonseo.catalog.bootstrap.enabled=true`** 로 고정한다.
- bootstrap CSV 경로는 **`classpath:bootstrap/catalog-books.csv`** 로 고정한다.
- bootstrap importer의 기본 사용처는 local/dev다.
- 단, **demo 배포 환경에서는 명시적 1회 실행을 허용**한다.
- bootstrap은 **단일 트랜잭션 + fail-fast** 방식으로 처리한다.
- CSV 1행이라도 유효성 실패가 나면 전체 실행을 실패로 본다.
- bootstrap CSV는 아래 header를 고정한다.
  - `category_name`
  - `isbn13`
  - `title`
  - `author`
  - `publisher`
  - `published_at`
  - `price`
  - `sale_price`
  - `stock_qty`
  - `book_status`
  - `thumbnail_url`
- 필수 컬럼
  - `category_name`
  - `isbn13`
  - `title`
  - `author`
  - `publisher`
  - `price`
  - `sale_price`
  - `stock_qty`
- 선택 컬럼
  - `published_at`
  - `book_status`
  - `thumbnail_url`
- `book_status`가 비어 있으면 `ON_SALE`로 본다.
- 허용 book status는 `ON_SALE`, `OUT_OF_STOCK`, `HIDDEN`만 사용한다.
- `isbn13`은 **하이픈 없는 13자리 숫자 문자열**만 허용한다.
- `published_at`은 `yyyy-MM-dd` 형식 또는 빈 값만 허용한다.
- `price > 0`, `sale_price > 0`, `stock_qty >= 0` 이어야 한다.
- `sale_price <= price`를 강제한다.
- 검증 최소 기준은 아래다.
  - 카테고리 5개 이상
  - 도서 30권 이상
  - `ON_SALE` 위주 + 일부 `HIDDEN`, `OUT_OF_STOCK` 포함
- bootstrap은 `books.isbn13` 기준으로 **idempotent upsert**로 동작한다.
- 같은 `isbn13`의 row가 이미 있으면 아래 필드를 update한다.
  - `category_id`
  - `status_id`
  - `title`
  - `author`
  - `publisher`
  - `published_at`
  - `price`
  - `sale_price`
  - `stock_qty`
  - `thumbnail_url`
- 기존 row의 `id`, `created_at`은 유지한다.
- category dedupe key는 **exact `name`**이다.
- 같은 `name`의 category가 이미 있으면 재사용한다.
- category name 비교 전 앞뒤 공백은 trim한다.
- category rename / merge / hierarchy 고도화는 다루지 않는다.
- category bootstrap은 flat category 기준으로 처리한다.
- bootstrap 데이터의 currency는 `KRW` 단일 고정이다.
- bootstrap으로 적재하는 book의 `ext_source`, `ext_payload`는 `NULL`로 둔다.
- `thumbnail_url`은 NULL 또는 단순 placeholder를 허용한다.
- 외부 Book Import API는 dropped다.
- 운영용 admin CSV 업로드 API는 reserved다.

---

## 6. Test / Fixture Data Policy

- runtime bulk CSV dataset은 **Catalog / Search / Paging / 수동 검증용**이다.
- Order / Payment / Refund / Concurrency 테스트는 bulk CSV dataset에 의존하지 않는다.
- 핵심 도메인 테스트는 테스트 코드에서 직접 fixture를 만든다.
- 동시성 테스트도 테스트 전용 book / stock / order / payment fixture를 별도로 준비한다.
- local/dev에서 ADMIN 검증이 필요하면 SQL 또는 seed로 role을 승격한다.
- “관리자 생성 기능”이나 “권한 승격 기능”은 현재 프로젝트 라인에서 구현하지 않는다.

---

## 7. Tech / Tooling

- Java 17
- Spring Boot 3.x
- Gradle Wrapper
- MySQL 8.4 LTS
- Spring Data JPA(Hibernate)
- Flyway
- REST(JSON)
- JUnit5 / Spring Boot Test / MockMvc
- GitHub Actions
- Spring Boot Actuator (S28 최소 모니터링 범위)
- Micrometer (Actuator 기본 metrics)
- AWS 최소 범위: EC2 + RDS
- 로컬 최소 재현 범위: `app + mysql docker-compose`

---

## 8. Persistence / Transaction

- OSIV는 OFF 고정 (`spring.jpa.open-in-view=false`)
- 조회는 Service 트랜잭션 범위 안에서 필요한 로딩 + DTO 조립까지 끝낸다.
- Controller / 응답 처리 구간에서 지연 로딩을 유발하지 않는다.
- 연관관계 기본값은 LAZY다.
- 필요한 로딩은 서비스 내부에서 fetch join / batch loading 등으로 해결한다.
- 현재 Foundation / Core / Post-Core 라인에서는 QueryDSL을 사용하지 않는다.
- 단순 조회 / 검색은 JPA / Repository / 명시적 쿼리로 처리한다.

---

## 9. Security / Auth

- Spring Security를 사용한다.
- 인증은 JWT Access / Refresh + RTR + logout revoke를 사용한다.
- 일반 로그인은 이메일 / 비밀번호를 사용한다.
- 소셜 로그인은 Google OAuth2만 사용한다.
- 일반 가입 최소 필드는 `email / password / name`이다.
- `users.phone`은 가입 필수값이 아니다.
- `users.phone`은 프로필 연락처로만 사용한다.
- 실제 배송 연락처는 `user_address.phone`에서 입력 / 검증하고, 주문 시점에는 `orders.receiver_phone`으로 스냅샷 저장한다.
- 소셜 최초 로그인은 callback 성공 시 즉시 회원 생성 + `user_social` 생성 + JWT 발급으로 완료한다.
- 별도의 `profile_completed` 같은 persisted flag는 사용하지 않는다.
- `/api/admin/**`는 ADMIN만 접근한다.
- 인증 실패는 401, 권한 / 소유 위반은 403으로 분리한다.
- 타인 리소스 접근은 403(FORBIDDEN) 고정이다.
- 리소스 없음은 404(NOT_FOUND) 고정이다.
- user-scoped resource(Profile / Address / Cart / Order / Refund)는 항상 owner-only다.

---

## 10. Current Active Status / Enum

- lookup(enum-lookup)
  - `UserStatusCode`
  - `BookStatusCode`
  - `OrderStatusCode`
- enum-string(app-managed)
  - `PaymentStatus`
  - `RefundStatus`
  - `InventoryReasonCode`
  - `SocialProvider`
- code-only enum
  - `UserRole`
- 현재 `SocialProvider`는 `GOOGLE`만 사용한다.
- 현재 핵심 결제수단은 `KAKAOPAY` 1개로 고정한다.
- `ShipmentStatusCode`, `AdminAction`, `ExtSource`, `InquiryStatusCode` 등은 현재 Core Line의 메인 설명 대상이 아니다.
- 단, `ShipmentStatusCode`는 S32 이후 Post-Core Extension Line에서만 다룬다.

---

## 11. Pricing / Currency Policy

- 현재 라인의 통화는 `KRW` 단일 고정이다.
- 클라이언트 입력으로 currency를 받지 않는다.
- `books.price`는 정가(reference)다.
- `books.sale_price`는 현재 실제 판매가(payable price)다.
- Cart / Order / Payment / Refund 금액 계산은 현재 라인에서 모두 `sale_price` 기준이다.
- `cart_items.price_snapshot`은 담는 시점의 `books.sale_price`다.
- `order_items.unit_price`와 `subtotal`은 주문 시점의 `books.sale_price` 기준이다.
- 장바구니 snapshot과 현재 `sale_price`가 달라도, 주문 생성은 **항상 현재 `sale_price` 기준으로 서버 재계산**한다.
- 현재 라인에서는 가격 변동이 있어도 주문 생성을 차단하지 않는다.
- 현재 라인에서는 별도 “가격 변동 안내 응답”을 구현하지 않는다.
- 멀티통화 / 환율 / 통화 변환은 out of scope다.

---

## 12. Order / Payment 핵심 정책

- `OrderStatusCode = PLACED / PAID / CANCELED`
- 허용 전이
  - `PLACED → PAID`
  - `PLACED → CANCELED` (결제 전 취소)
- 금지 전이
  - `PAID → CANCELED`
  - `CANCELED → *`
- `OrderStatus`는 금전 / 법적 상태만 표현한다.
- 물류 상태는 OrderStatus에 섞지 않는다.
- 결제 성공 이후의 취소 / 무효화 / 환불은 OrderStatus를 되돌리지 않는다.
- 현재 라인의 주문 진입 경로는 **cart 기반 주문만 허용**한다.
- direct buy는 reserved다.
- 주문 생성 요청은 **선택된 `cart_item_ids` 목록**을 받는다.
- cart 전체 일괄 주문은 현재 라인에서 기본값으로 사용하지 않는다.
- 주문 생성(`POST /orders`)은 `Order(PLACED) + OrderItem snapshot + 금액 확정 + 주소 스냅샷`까지만 담당한다.
- `PLACED` 단계에서는 결제 반영 / 재고 차감 / shipment 생성이 금지다.
- 주문 성공 시에는 **선택된 cart_items만 삭제**한다.
- 선택되지 않은 cart_items는 유지한다.
- 주문 실패 시 cart는 변경하지 않는다.
- `orders.payment_method_id`는 schema상 필수이므로, 현재 라인에서는 서버가 `payment_methods.code='KAKAOPAY'`를 조회해 채운다.
- 현재 라인에서는 다중 결제수단 선택 UI / API를 구현하지 않는다.
- `orders.order_no`는 서버가 생성한다.
- `order_no`는 외부 입력을 받지 않는다.
- `order_no`는 `UUID.randomUUID().toString()` 형식으로 생성한다.
- `order_no`는 사람이 해석 가능한 의미보다 **고유성 보장**을 우선한다.

---

## 13. Payment Row / READY Retry / success_flag

### Provider Boundary / Official Spec Gate

- Payment service는 KakaoPay provider를 직접 HTTP 구현체로 의존하지 않고, provider client boundary에 의존한다.
- 현재 라인의 provider boundary는 아래처럼 분리한다.
  - `KakaoPayReadyClient`
  - `KakaoPayApproveClient`
  - webhook settlement input mapper
- 공식 KakaoPay API spec이 투입되지 않은 상태에서는 실제 HTTP adapter를 구현하지 않는다.
- `Specs=none` 상태에서 허용되는 구현은 provider boundary + fake/stub provider + 내부 response contract까지다.
- 공식 KakaoPay API spec이 투입된 경우에만 동일 provider boundary의 구현체로 실제 HTTP adapter를 추가할 수 있다.
- 실제 HTTP adapter를 구현할 때만 KakaoPay 요청 URL / 인증 header / request body field / response body field / 실패 응답 형식을 확정한다.
- Service / domain / settlement 로직은 KakaoPay의 실제 HTTP field name에 직접 의존하지 않는다.
- S13 ready의 provider response contract는 최소 아래 필드만 애플리케이션 내부 계약으로 사용한다.
  - `transactionId`
  - `redirectUrl`
  - `rawPayload`
- S14 approve의 provider response contract는 최소 아래 필드만 애플리케이션 내부 계약으로 사용한다.
  - `transactionId`
  - `amount`
  - `rawPayload`
- `rawPayload`는 provider 원문 보존용이며, `Specs=none` 상태에서는 fake/stub provider가 만든 raw payload만 해석한다.

- `payments.transaction_id`는 NOT NULL + UNIQUE다.
- Payment row는 **`/payments/ready`에서 PG transaction_id(tid) 확보 후 생성**한다.
- `payments.amount`는 항상 `orders.pay_amount`에서 온다.
- ready 요청에서 amount를 클라이언트 입력으로 받지 않는다.
- PG 요청 금액도 서버가 `orders.pay_amount`로 결정한다.
- `PaymentStatus = READY / SUCCESS / FAILED / CANCELED`
- 허용 전이
  - `READY → SUCCESS`
  - `READY → FAILED`
  - `SUCCESS → CANCELED` (전액 환불 완료 시)
- 금지 전이
  - `FAILED → SUCCESS`
  - `CANCELED → SUCCESS`
- `/payments/ready`는 `Order.status = PLACED`인 주문에만 허용한다.
- 같은 주문에 `READY` payment가 이미 있으면, `/payments/ready` 재호출 시 **기존 READY row를 재사용**한다.
- 최초 ready 성공 시에는 PG ready 응답 원문 전체를 `payments.raw_payload`에 저장한다.
- 기존 READY row 재사용 시에는 **새 PG ready 호출 없이**, 저장된 `raw_payload`에서 redirect url을 읽어 재응답한다.
- redirect url 재응답에 필요한 최소 필드는 `raw_payload`에서 복원 가능해야 한다.
- 새 Payment row 생성은 **직전 결제 시도가 FAILED인 경우에만** 허용한다.
- 해당 주문에 SUCCESS payment가 있으면 추가 ready는 금지한다.
- 해당 주문이 CANCELED면 ready는 금지한다.
- `success_flag`는 SUCCESS 결제에만 세팅하고, READY / FAILED는 NULL로 둔다.
- DB `UNIQUE(order_id, success_flag)`로 주문당 SUCCESS 결제 1건만 허용한다.
- FAILED 이후 재시도 시:
  - 기존 Order는 유지한다.
  - 새 Payment row를 생성한다.
  - 기존 FAILED Payment는 그대로 유지한다.
- Service는 사전 검증 + 명확한 충돌 응답을 담당한다.

---

## 14. Webhook / Idempotency / SoT

- 진실(SoT)은 DB의 `Payment.status`다.
- approve / webhook는 **같은 settlement path**로 합류한다.
- 먼저 도착한 이벤트가 settlement를 완료할 수 있다.
- 나중 이벤트는 `transaction_id` 기준으로 멱등 처리한다.
- 멱등 처리 시 상태 / 금액 / ledger가 다시 반영되면 안 된다.
- 화면 / redirect 결과는 진실이 아니다. 진실은 DB 상태다.
- webhook `raw_payload`는 저장한다.
- 멱등 응답 정책은 아래로 고정한다.
  - **정확히 같은 거래의 중복 성공 요청**: 현재 settled result를 그대로 반환하고 추가 반영은 하지 않는다.
  - **같은 `transaction_id`인데 order / amount / 상태 해석이 충돌하는 요청**: `IDEMPOTENCY_CONFLICT` 또는 `CONFLICT`로 실패시킨다.
- 중복 성공 요청을 새 성공 처리로 다시 반영하는 것은 금지다.

---

## 15. Refund / Cancellation 정책

- `RefundStatus = REQUESTED / PROCESSING / COMPLETED / FAILED`
- 허용 전이
  - `REQUESTED → PROCESSING → COMPLETED`
  - `REQUESTED → FAILED`
  - `PROCESSING → FAILED`
- 금지 전이
  - `COMPLETED → *`
- 환불은 `Payment.status = SUCCESS` 건에만 생성 가능하다.
- 환불 요청 시 client가 `reason`을 **필수 입력**한다.
- `reason`은 blank 금지다.
- 현재 라인에서는 별도 reason code enum을 만들지 않는다.
- `refunds.reason`에는 client가 입력한 free-text 사유를 그대로 저장한다.
- `refund_items.amount`는 클라이언트 입력을 받지 않는다.
- 서버가 `order_items.unit_price × qty`로 계산 / 저장한다.
- 필수 검증
  - `refund.amount == SUM(refund_items.amount)`
  - 각 item `qty > 0`
  - 각 `order_item_id`는 해당 payment.order의 소속이어야 한다.
  - 누적 환불 qty ≤ 주문 qty
  - 누적 환불 금액 ≤ 결제 금액
- 검증 실패는 Service에서 명시적으로 충돌 처리한다.
- 전액 환불 완료 시에만 `Payment.status = CANCELED`로 바꾼다.
- `CANCELED`는 **결제 전 취소** 전용 용어다.
- 결제 성공 후 취소 / 무효화는 `Order.status = PAID`를 유지하고 Refund 흐름으로 처리한다.
- 결제 전 취소 시 해당 주문에 READY payment가 존재하면, 그 READY payment는 `FAILED`로 종료시킨다.
- 결제 전 취소 후 동일 `transaction_id`로 들어오는 늦은 approve/webhook는 settlement를 수행하지 않는다.

---

## 16. InventoryLedger 정책

- `InventoryReasonCode = ORDER / VOID / RETURN`
- 현재 active line에서 실제로 사용하는 reason은 `ORDER`, `VOID`다.
- `RETURN`은 schema에는 존재하지만 현재 라인에서는 사용하지 않는다.
- `RETURN`은 향후 shipment / return 물류 확장 시에만 열린다.
- 현재 라인의 InventoryLedger는 항상 `OrderItem` 기준으로 기록한다.
- `ref_type = 'OrderItem'` 고정
- `ref_id = order_items.id` 사용
- 의미
  - `ORDER`: 결제 SUCCESS 시 재고 차감(-)
  - `VOID`: 결제 SUCCESS 이후 무효화 / 환불 완료에 따른 복구(+)
- 결제 SUCCESS 처리 트랜잭션 안에서 반드시 함께 수행한다.
  - `Payment.status = SUCCESS`
  - `Order.status = PAID`
  - `InventoryLedger(ORDER, -qty)`
- 위 3개는 분리 금지다.
- 하나라도 실패하면 전체 롤백한다.
- 금지
  - `PLACED` 단계 재고 차감
  - 재고 차감 없이 `PAID` 만들기

---

## 17. Shipment / Admin / Stats / Files 처리 원칙

- Shipment는 Core Implementation Line의 active scope가 아니다.
- 따라서 Core Line 문서 / API / 로직은 Shipment 존재를 전제로 설계하지 않는다.
- Shipment 최소 구현은 S32에서만 다룬다.
- S32 Shipment 최소 구현 시 고정 정책
  - 주문당 shipment 1건
  - `Order.status = PAID`인 주문만 생성 가능
  - `carrier / tracking_no` 필수
  - 상태는 `READY / SHIPPED / DELIVERED / RETURNED`
  - `IN_TRANSIT`는 사용하지 않는다
- Admin 기능은 Core Line 메인 증명 범위가 아니다.
- `/api/admin/**` 경계 자체는 유지한다.
- Admin 조회 최소 구현은 S33에서만 다룬다.
- sales_stats VIEW가 물리 DB에 있어도 현재 라인에서는 API로 노출하지 않는다.
- Review / Wishlist / Notice / FAQ / Inquiry는 현재 라인에서 구현하지 않는다.
- `files` 테이블이 있어도 현재 라인에서는 사용하지 않는다.
- 운영용 admin CSV 업로드 API와 S3 / files 연동은 reserved다.
- 외부 Book Import API는 dropped다.

---

## 18. Infra / Deploy / Repro 범위

- 현재 인프라 최소 범위는 `EC2 + RDS`다.
- S3는 현재 라인에서 구현하지 않는다.
- 로컬 재현은 `app + mysql docker-compose` 최소 범위로 끝낸다.
- Docker는 “운영 전체 재현”이 아니라 “최소 실행 재현” 목적이다.
- CI는 현재 라인 필수다.
- CD는 현재 라인 대상이 아니다.
- HTTPS / 도메인은 현재 라인 대상이 아니다.
- 고도화된 관측 플랫폼(대시보드 / 알림 / APM / tracing)은 현재 라인 대상이 아니다.

## 18.1 Minimal Monitoring Scope

- 현재 라인에서 다루는 monitoring 은 S28의 최소 모니터링만 뜻한다.
- 최소 범위는 Spring Boot Actuator + 기본 log level 정리 + 핵심 흐름용 counter/timer 2~5개다.
- 기본 확인 endpoint 는 `/actuator/health`, `/actuator/info`, `/actuator/metrics` 로 제한한다.
- 외부 public health check 는 계속 `/api/health` 를 사용한다.
- metric 대상은 결제 / 웹훅 / 환불 / 동시성 같은 핵심 거래 흐름으로 제한한다.
- Prometheus / Grafana / ELK / OpenSearch / APM / distributed tracing / alerting / dashboard 구축은 current line 범위에서 제외한다.

---

## 19. Error Policy

- 공통 에러 응답은 `{ code, message, details }`다.
- `details`는 특별한 이유가 없으면 완전 비우지 않는다.
- 현재 핵심 코드
  - `AUTH_REQUIRED`
  - `FORBIDDEN`
  - `VALIDATION_ERROR`
  - `NOT_FOUND`
  - `CONFLICT`
  - `STATE_INVALID`
  - `PAYMENT_ERROR`
  - `IDEMPOTENCY_CONFLICT`

### 19.0 409 code 분류 원칙

- `CONFLICT`
  - 요청 형식은 유효하지만, 중복 / 개수 제한 / 유니크 제약 / 정책과 충돌해 처리할 수 없는 경우에 사용한다.
  - 현재 저장 상태 자체가 깨진 경우가 아니라, 현재 상태는 정상인데 이번 요청을 허용할 수 없는 경우다.

- `STATE_INVALID`
  - 요청 형식은 유효하지만, 선행 상태가 충족되지 않았거나 저장된 현재 상태가 불변식에 어긋나 있어 현재 workflow / 상태 전이를 진행할 수 없는 경우에 사용한다.
  - 단순 정책 거절이 아니라, 요청 전에 이미 상태 / 선행조건이 맞지 않는 경우다.

- 예시
  - `CONFLICT`
    - 중복 이메일 가입
    - 주소 최대 개수 초과
    - 마지막 주소 삭제 시도
    - 현재 기본배송지 삭제 시도
    - DB 무결성 제약 위반 fallback
  - `STATE_INVALID`
    - 이메일 인증 요청 내역 없음
    - 이메일 인증 만료 / 코드 불일치 / 인증 미완료
    - 기본배송지 전환 시 현재 기본배송지 부재
    - `payment SUCCESS`인데 `order`가 `PLACED`
    - `refund COMPLETED`인데 `payment`가 `READY / FAILED`

- 불가능 케이스는 DB 오류에 기대지 말고 Service에서 먼저 검증 후 처리한다.
- 대표 불가능 케이스
  - payment SUCCESS인데 order가 PLACED로 남아 있음
  - refund COMPLETED인데 payment가 READY / FAILED
  - refund.amount와 refund_items 합 불일치
  - 누적 환불 qty 초과
  - 총 환불 금액 > 결제 금액
  - 재고 부족 상태에서 결제 성공 처리
  - Core Line에서 shipment / post-shipment 로직 기대

### 19.1 details 세부 규칙

- `code`는 machine-readable 전역 식별자다. (`AUTH_REQUIRED`, `FORBIDDEN`, `NOT_FOUND` 등)
- `message`는 `ErrorCode`의 기본 메시지다.
- `details.reason`은 **client / 개발자가 바로 읽을 수 있는 human-readable 설명문**으로 사용한다.
- `details.reason`은 enum / 상수 / localization key / 내부 분기 코드로 사용하지 않는다.
- 특별한 사유가 없으면 `details.reason`은 한국어 한 줄 문장으로 작성한다.
- machine-readable 추가 식별자가 정말 필요하면 `details.reason`에 억지로 넣지 말고,
  별도 필드(`reasonCode`, `oauth2ErrorCode`, `currentStatus`, `targetStatus` 등)를 명시적으로 추가한다.
- 기본 원칙:
  - `code` = 기계식 전역 분류
  - `details.reason` = 사람용 구체 설명
  - 기타 details 필드 = 디버깅/맥락용 scalar 값
- validation 에러에서는 `details.errors[].reason`도 같은 원칙으로 human-readable 문장을 사용한다.

---

## 20. Test Code Policy

- 테스트 메서드명은 BDD 스타일을 사용한다.
- `@DisplayName`을 사용한다.
- Given / When / Then 구조를 유지한다.
- 과도한 테스트 확대보다 현재 슬라이스의 핵심 정합성 검증을 우선한다.
```
