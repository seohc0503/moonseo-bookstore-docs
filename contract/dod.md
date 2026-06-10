# DoD


## 0. Interpretation

- 이 문서는 슬라이스별 **구현 계약**을 정의한다.
- 기본적으로 현재 `now` 슬라이스 섹션만 읽는다.
- 현재 `now` 섹션이 다른 슬라이스를 전제로 하거나 판단이 모호하면 `Related`에 적힌 섹션만 추가로 읽는다.
- 모든 슬라이스는 아래 형식으로 해석한다.
  - `Goal`: 이번 슬라이스의 최종 목표
  - `Include`: 이번 슬라이스에서 반드시 닫을 범위
  - `Exclude`: 이번 슬라이스에서 구현하지 않을 범위
  - `Fixed Policy`: 이번 슬라이스에서 선택지 없이 고정할 정책
  - `Verify`: 최소 검증 기준
- 이 문서는 진행 상태를 기록하지 않는다.
- 현재 슬라이스가 `Foundation` 또는 `Core Implementation`에 속하면, 후속 라인 기능을 선구현하지 않는다.
- 완료된 과거 슬라이스 설명은 **해당 시점의 역사적 계약**이다. 현재 main branch는 이후 슬라이스 변경을 포함할 수 있으며, 현재 구현 판단은 항상 `now` 슬라이스와 `Contract Pack`을 우선한다.
- `Verify`는 최소 검증 기준이며, 각 bullet을 반드시 독립 테스트 메서드로 1:1 구현하라는 뜻은 아니다. 하나의 테스트가 여러 Verify 항목을 함께 닫을 수 있다.

---

## 1. Foundation Line

### S01 — 프로젝트 초기화 + Flyway V1~V4 + health

- Related
  - 없음

- Goal
  - 로컬에서 앱이 정상 기동되고, 최소 health endpoint와 Flyway 기반 초기 스키마가 안정적으로 올라오는 상태를 만든다.

- Include
  - 앱 기동 성공
  - `/api/health` 200
  - `resources/db/migration` 구성
  - Flyway V1~V4 적용
  - 최소 패키지 골격 생성
  - `ErrorCode`, `GlobalExceptionHandler`, `HealthController` 또는 동등 역할 클래스 준비
  - `./gradlew build` 1회 성공

- Exclude
  - 도메인 기능 구현
  - 추가 마이그레이션 최적화
  - 운영 인프라 설정

- Fixed Policy
  - 초기 스키마는 Flyway로 관리한다.
  - V1~V4는 append-only 원칙으로 다룬다.

- Verify
  - `/api/health` 200
  - `flyway_schema_history`에 V1~V4 존재
  - `./gradlew build` 성공

---

### S02 — 공통 에러 규약 고정

- Related
  - 없음

- Goal
  - 공통 에러 응답 규격과 예외 처리 진입점을 고정한다.

- Include
  - `ErrorCode` 정리
  - `GlobalExceptionHandler` 적용
  - 공통 응답 포맷 `{ code, message, details }`
  - 400 / 404 / 409 최소 케이스 처리

- Exclude
  - 도메인별 상세 에러 설계 확장
  - 과도한 에러 분류

- Fixed Policy
  - `details`는 특별한 이유가 없으면 비우지 않는다.
  - 소유 위반 / 상태 충돌 등 도메인 정책은 이후 슬라이스에서도 이 포맷을 재사용한다.

- Verify
  - 400 / 404 / 409 각각 1회 재현
  - 응답 필드 누락 없음

---

### S03 — Security 골격

- Related
  - S02

- Goal
  - JWT 기반 보호 구간과 권한 경계를 최소 수준으로 고정한다.

- Include
  - JWT 인증 필터 / provider 동작
  - 보호 API에서 토큰 없음 401
  - 권한 부족 403
  - `/api/admin/**` 보호
  - 타인 리소스 접근 403 정책 준비

- Exclude
  - 실제 auth 완주
  - 소셜 로그인
  - 복잡한 권한 체계

- Fixed Policy
  - 인증 실패는 401
  - 권한 부족 / 소유 위반은 403
  - `/api/admin/**`는 ADMIN 전용
  - local/dev ADMIN 검증이 필요하면 SQL 또는 seed를 사용한다

- Verify
  - 보호 API 401
  - USER → admin API 403
  - ADMIN → admin API 200 또는 동등 확인

---

### S04 — 이메일 인증 send / confirm

- Related
  - S02
  - S03

- Goal
  - signup 선행 흐름으로 사용할 이메일 인증 발송 / 확인 기능을 만든다.

- Include
  - 이메일 인증 send
  - 이메일 인증 confirm
  - 만료 / 잘못된 코드 실패 처리
  - used 처리
  - signup 선행 흐름으로 사용 가능

- Exclude
  - 실제 메일 서비스 고도화
  - 다중 채널 인증
  - 프로필 보완 단계

- Fixed Policy
  - confirm 성공 후 재confirm은 상태를 더 바꾸지 않는다.
  - confirm 없이 signup은 허용하지 않는다.
  - debug code를 API 응답으로 노출하지 않는다.

- Verify
  - send 1회
  - confirm 성공 1회
  - 잘못된 코드 또는 만료 실패 1회
  - 재confirm 시 상태 붕괴 없음

---

### S05 — Auth 완주

- Related
  - S03
  - S04

- Goal
  - signup / login / refresh / logout을 하나의 인증 흐름으로 완주한다.

- Include
  - signup
  - login
  - refresh
  - logout
  - RTR
  - revoke
  - `users.role` 저장 / JWT claim 반영

- Exclude
  - 소셜 로그인
  - profile completion flag
  - 관리자 기능

- Fixed Policy
  - signup은 이메일 인증 완료를 선행 조건으로 둔다.
  - 신규 유저 role은 `USER`
  - logout 이후 refresh는 실패해야 한다.

- Verify
  - confirm 없이 signup 실패 1회
  - login 성공 1회
  - refresh 재사용 2번째 실패 1회
  - logout 후 refresh 실패 1회

---

### S06 — Google OAuth2 Login

- Related
  - S03
  - S05

- Goal
  - Google 소셜 로그인으로 최초 가입 / 재로그인을 처리하고 우리 JWT를 발급한다.

- Include
  - Google OAuth2 로그인 성공
  - 최초 로그인 시 user + user_social 생성
  - 재로그인 시 중복 생성 없음
  - JWT 발급

- Exclude
  - 계정 연결(linking)
  - profile completion 단계
  - 다른 소셜 provider

- Fixed Policy
  - 소셜 가입 계정은 소셜 로그인으로만 진입한다.
  - 일반 가입 이메일과 충돌하면 409로 막는다.
  - callback 성공 시 즉시 회원 생성 + 매핑 생성 + JWT 발급으로 종료한다.
  - 소셜 가입 시 `users.phone`은 optional이다.

- Verify
  - 최초 로그인 성공 1회
  - 재로그인 성공 1회
  - 이메일 충돌 실패 1회

---

## 2. Core Implementation Line

### S07 — User / Profile

- Related
  - S03
  - S05

- Goal
  - 본인 프로필 조회 / 수정 기능을 최소 범위로 닫는다.

- Include
  - 내 정보 조회
  - 내 정보 수정
  - `users.phone` 선택 입력 / 수정
  - 소유 위반 차단

- Exclude
  - 관리자 조회
  - 추가 프로필 확장
  - 공개 프로필 기능

- Fixed Policy
  - 타인 리소스 접근은 403 고정
  - `users.phone`은 필수 가입 정보가 아니다

- Verify
  - 본인 조회 / 수정 성공
  - phone null 상태 조회 가능
  - 타인 접근 403

---

### S08 — Address

- Related
  - S07

- Goal
  - 주소 CRUD와 기본 배송지 1개 정책을 고정한다.

- Include
  - 주소 생성 / 조회 / 수정 / 삭제의 최소 세트
  - 기본 배송지 1개 유지
  - 주문 시 `addressId` 기준 주소 스냅샷 생성 준비

- Exclude
  - shipment 생성
  - 주소 버전 이력
  - 과도한 주소 검증 확장

- Fixed Policy
  - `recipient / phone / zip / addr1`는 필수
  - 주소는 최대 4개까지 허용한다
  - 기본배송지는 항상 정확히 1개만 유지한다
  - 마지막 주소 삭제는 금지한다
  - 현재 기본배송지를 삭제하려면 먼저 다른 주소를 기본배송지로 지정해야 한다
  - 기본배송지 자동 승격 로직은 사용하지 않는다
  - 주문 스냅샷은 클라이언트가 아니라 서버가 채운다

- Verify
  - 기본 배송지 변경 1회
  - 기본 배송지 2개 유지 불가 확인 1회
  - 마지막 주소 삭제 금지 확인 1회
  - 기본배송지 삭제 전 다른 기본배송지 지정 필요 확인 1회
  - 주문 스냅샷 반영 가능 상태 확인 1회

---

### S09 — Catalog + Private Catalog Bootstrap Importer

- Related
  - S01

- Goal
  - Catalog list / detail가 의미 있게 동작할 수 있도록 bulk catalog 데이터를 공급하고, 최소 조회 기능을 함께 닫는다.

- Include
  - category 조회 최소 세트
  - book list
  - book detail
  - public catalog endpoint
  - 최소 paging / sort
  - 비공개 bootstrap importer
  - CSV 기반 category / book 다건 적재
  - idempotent upsert

- Exclude
  - public API import
  - admin API import
  - multipart 업로드
  - S3 / files 연동
  - Google / Naver 외부 API import
  - category hierarchy 고도화
  - 통계 / 추천

- Fixed Policy
  - 기존 V3 demo seed는 smoke only로 보고, 실제 Catalog 검증 데이터는 S09 bootstrap으로 공급한다.
  - Catalog list / detail은 public endpoint로 연다.
  - bulk 공급 방식은 classpath CSV를 읽는 비공개 bootstrap importer로 고정한다.
  - 구현 방식은 `ApplicationRunner + @ConditionalOnProperty`로 고정한다.
  - bootstrap 활성 프로퍼티는 `moonseo.catalog.bootstrap.enabled=true`로 고정한다.
  - bootstrap CSV 경로는 `classpath:bootstrap/catalog-books.csv`로 고정한다.
  - bootstrap importer의 기본 사용처는 local/dev다.
  - 단, demo 배포 환경에서는 명시적 1회 실행을 허용한다.
  - bootstrap은 단일 트랜잭션 + fail-fast 방식이다.
  - CSV header는 아래로 고정한다.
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
  - 필수 컬럼은 `category_name`, `isbn13`, `title`, `author`, `publisher`, `price`, `sale_price`, `stock_qty`다.
  - 선택 컬럼은 `published_at`, `book_status`, `thumbnail_url`다.
  - `book_status`가 비어 있으면 `ON_SALE`로 본다.
  - 허용 status는 `ON_SALE`, `OUT_OF_STOCK`, `HIDDEN`만 사용한다.
  - `isbn13`은 하이픈 없는 13자리 숫자 문자열만 허용한다.
  - `published_at`은 `yyyy-MM-dd` 또는 빈 값만 허용한다.
  - `price > 0`, `sale_price > 0`, `stock_qty >= 0` 이어야 한다.
  - `sale_price <= price`를 강제한다.
  - category dedupe key는 exact `name`이다.
  - category name 비교 전 앞뒤 공백은 trim한다.
  - 같은 name category가 이미 있으면 재사용한다.
  - category rename / merge / hierarchy 고도화는 다루지 않는다.
  - category bootstrap은 flat category 기준으로 처리한다.
  - book 중복 기준은 `isbn13`이다.
  - 동일 ISBN이 이미 있으면 upsert로 처리한다.
  - update 대상 필드는 아래다.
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
  - `id`, `created_at`은 유지한다.
  - bootstrap 데이터의 currency는 `KRW` 단일 고정이다.
  - bootstrap으로 적재하는 book의 `ext_source`, `ext_payload`는 `NULL`로 둔다.
  - `thumbnail_url`은 NULL 또는 placeholder 허용이다.

- Verify
  - bootstrap 1회 실행 후 category 5개 이상 / book 30권 이상 확인
  - bootstrap 재실행 시 동일 ISBN이 중복 생성되지 않고 update되는지 확인
  - list paging에서 page 1 / page 2 결과 차이 확인
  - detail 200 / 404 확인
  - `HIDDEN` 도서가 일반 list에서 제외되는지 확인

---

### S10 — Search 최소

- Related
    - S09
- Goal
    - 검색 API 1개로 키워드 / 카테고리 조합 검색을 최소 수준으로 제공한다.
- Include
    - 키워드 검색
    - 카테고리 조건
    - 키워드 + 카테고리 조합
    - public search endpoint
- Exclude
    - QueryDSL
    - 고급 정렬
    - 검색 최적화
- Fixed Policy
    - 현재 라인에서 QueryDSL은 사용하지 않는다.
    - Search endpoint는 public으로 연다.
    - 단순 구현으로 끝낸다.
    - 검색 검증은 S09 bulk dataset을 기준으로 수행한다.
- Verify
    - 조건 1개 / 2개 조합 각각 결과 변화 확인
    - paging / category 조합이 실제로 다른 결과를 내는지 확인

---

### S11 — Cart

- Related
    - S09
    - S10
- Goal
    - 장바구니 기본 동작과 `price_snapshot` 저장을 고정한다.
- Include
    - add / update / delete
    - 동일 도서 중복 담기 정책
    - `price_snapshot` 저장
    - cart 조회
- Exclude
    - 쿠폰
    - 프로모션
    - 배송 계산
- Fixed Policy
    - 동일 도서를 새 row로 계속 쌓지 않는다.
    - 중복 정책은 수량 병합 등 한 가지로 고정한다.
    - `cart_items.price_snapshot`은 담는 시점의 `books.sale_price`다.
    - 현재 라인의 cart 금액 기준 통화는 `KRW` 단일 고정이다.
    - `price_snapshot`은 정보성 값이다.
    - 최종 주문 금액은 S12에서 현재 `books.sale_price` 기준으로 다시 계산한다.
    - cart add 대상 book은 public catalog에서 노출 가능한 도서만 허용한다.
    - `BookStatus=HIDDEN` 도서는 cart add/update 대상이 될 수 없다.
    - `OUT_OF_STOCK` 도서는 cart에 담을 수는 있지만, S12 주문 생성 시 재고 부족이면 차단한다.
    - cart item quantity는 1 이상으로 고정한다.
    - quantity=0은 update가 아니라 delete endpoint를 사용한다.
- Verify
    - 동일 도서 2회 add 시 quantity 병합 확인
    - 동일 도서 2회 add 시 `price_snapshot`이 마지막 add 시점의 `sale_price`로 갱신되는지 확인
    - `price_snapshot` 조회 확인
    - snapshot 값이 `sale_price` 기준인지 확인
    - HIDDEN 도서 add 실패 확인
    - quantity 0 이하 실패 확인
    -

---

### S12 — Order 생성 (cart 기반, PLACED)

- Related
    - S08
    - S09
    - S11
- Goal
    - 결제 전 주문 생성과 주문 스냅샷 저장을 원자적으로 닫는다.
- Include
    - cart 기반 주문 생성
    - `Order(PLACED)` 저장
    - `OrderItem` 저장
    - 금액 서버 계산
    - 주소 스냅샷 저장
    - 주문 생성 트랜잭션 원자성
    - `payment_method_id` 저장
    - `order_no` 생성
    - 주문 성공 후 선택 cart item 정리
- Exclude
    - direct buy
    - Payment row 생성
    - 재고 차감
    - shipment 생성
    - 환불 생성
- Fixed Policy
    - 현재 라인의 주문 진입 경로는 cart 기반만 허용한다.
    - direct buy는 구현하지 않는다.
    - 주문 요청은 선택된 `cart_item_ids` 목록을 받는다.
    - cart 전체 일괄 주문은 현재 라인에서 기본값으로 사용하지 않는다.
    - `cart_item_ids`는 비어 있을 수 없다.
    - 모든 `cart_item_ids`는 로그인 사용자의 cart 소속이어야 한다.
    - `PLACED` 단계에서 재고 차감 금지
    - 주문 금액은 서버 계산
    - 주소 스냅샷은 서버가 채움
    - 장바구니 snapshot과 현재 `sale_price`가 달라도, 주문은 현재 `sale_price` 기준으로 생성한다.
    - 가격 변동이 있어도 주문 생성을 차단하지 않는다.
    - 주문 생성 시 재고가 명백히 부족하면 409로 차단한다.
    - `orders.payment_method_id`는 서버가 `payment_methods.code='KAKAOPAY'`를 조회해 채운다.
    - `order_items.unit_price`와 `subtotal`은 주문 시점의 `books.sale_price` 기준이다.
    - `orders.currency`와 `order_items.currency`는 `KRW` 단일 고정이다.
    - `orders.order_no`는 서버가 생성하는 `UUID.randomUUID().toString()` 형식의 opaque unique string이다.
    - `order_no`는 외부 입력을 받지 않는다.
    - 주문 성공 시 선택된 cart_items만 삭제한다.
    - 선택되지 않은 cart_items는 유지한다.
    - 주문 실패 시 cart는 변경하지 않는다.
- Verify
    - `orders.pay_amount` 기대값 확인
    - `order_items` snapshot 저장 확인
    - `unit_price`가 `sale_price` 기준인지 확인
    - `payment_method_id`가 KAKAOPAY로 채워졌는지 확인
    - 생성된 `order_no`가 비어있지 않고 unique한지 확인
    - 선택된 cart_items만 삭제되는지 확인
    - `PLACED` 단계 ledger 없음 확인
    - 다른 사용자의 cart_item_id 포함 시 실패 확인
    - 빈 cart_item_ids 실패 확인
    - 재고 부족 시 409 확인
    - 주문 실패 시 선택 cart_items가 삭제되지 않는지 확인

---

### S13 — KakaoPay ready

- Related
    - S12
- Goal
    - KakaoPay ready 요청과 Payment row 생성을 연결한다.
- Include
    - ready 호출
    - PG `tid` 확보
    - `Payment(READY)` 생성 또는 재사용
    - redirect url 반환
    - 외부 실패 매핑
    - `KakaoPayReadyClient` provider boundary 고정
    - ready provider response contract 고정
      - `transactionId`
      - `redirectUrl`
      - `rawPayload`
    - 공식 KakaoPay ready API contract가 제공되지 않은 상태에서는 `KakaoPayReadyClient` boundary, internal ready response contract, local/test adapter로 ready 성공 / 실패 / 재사용 흐름을 검증한다.
- Exclude
    - approve 처리
    - 재고 차감
    - webhook 처리
    - 공식 KakaoPay ready API spec 없는 상태의 실제 HTTP adapter 구현
    - KakaoPay 요청 URL / 인증 header / request body field / response body field 추측
    - approve / webhook / settlement 성공 처리
    - 결제 성공 재고 차감
- Fixed Policy
    - `payments.amount`는 항상 `orders.pay_amount`에서만 온다.
    - ready 요청에서 amount를 클라이언트 입력으로 받지 않는다.
    - PG 요청 금액도 서버가 `orders.pay_amount`로 결정한다.
    - `/payments/ready`는 `Order.status=PLACED`인 주문에만 허용한다.
    - 최초 ready 성공 시 PG ready 응답 원문 전체를 `payments.raw_payload`에 저장한다.
    - 기존 READY row 재사용 시 새 PG ready 호출 없이, 저장된 `raw_payload`에서 redirect url을 읽어 재응답한다.
    - 해당 주문에 Payment row가 없으면 최초 `READY` payment row를 생성한다.
    - 같은 주문에 `READY` payment가 이미 있으면 기존 `READY` row를 재사용한다.
    - 직전 결제 시도가 `FAILED`인 경우에만 새 `READY` payment row를 다시 생성할 수 있다.
    - 해당 주문에 SUCCESS payment가 있으면 추가 ready는 금지한다.
    - 해당 주문이 CANCELED면 ready는 금지한다.
    - 외부 실패는 `PAYMENT_ERROR` 계열로 일관 처리한다.
    - `payments.currency`는 `KRW` 단일 고정이다.

    - S13에서 실제 HTTP adapter는 공식 KakaoPay ready API spec이 투입된 경우에만 구현할 수 있다.
    - 공식 KakaoPay ready API contract가 제공되지 않은 상태에서는 실제 `KakaoPayReadyHttpClient`를 구현하지 않는다.
    - Service는 `KakaoPayReadyClient` interface에만 의존한다.
    - internal ready response contract는 `transactionId`, `redirectUrl`, `rawPayload`를 기준으로 한다.
    - 기존 READY row 재사용 시에는 provider를 다시 호출하지 않고, 저장된 `rawPayload`에서 redirect URL을 복원한다.
    - S13의 `payments` active field는 아래로 제한한다.
      - `id`
      - `order_id`
      - `transaction_id`
      - `amount`
      - `currency`
      - `status`
      - `raw_payload`
      - `success_flag`
      - `created_at`
      - `updated_at`
    - `paid_at`은 S14 SUCCESS 처리 전까지 S13 active field로 열지 않는다.
    - `canceled_at`은 환불 / 전액 취소 정책 전까지 S13 active field로 열지 않는다.
    - `failed_at`은 S13에서 READY → FAILED 전이를 코드와 테스트로 닫는 경우에만 active field로 포함한다.
  
- Verify
    - `payments.transaction_id` 저장 확인
    - `payments.amount == orders.pay_amount` 확인
    - 최초 ready 성공 시 raw_payload 저장 확인
    - READY 재호출 시 같은 READY row 재사용 확인
    - READY 재호출 시 저장된 raw_payload 기반 redirect url 재응답 확인
    - 실패 후 재호출 시 새 Payment row 생성 확인
    - ready 실패 1회 에러 매핑 확인
    - 최초 ready 성공 시 provider가 1회 호출되는지 확인
    - 같은 주문의 READY 재호출 시 provider가 다시 호출되지 않는지 확인
    - READY 재호출 응답 redirect URL이 저장된 `rawPayload`에서 복원되는지 확인
    - 공식 KakaoPay ready API contract가 제공되지 않은 상태에서 실제 `KakaoPayReadyHttpClient`가 생성되지 않았는지 확인
    - S13 active field에 `paid_at`, `canceled_at`이 포함되지 않았는지 확인
---

### S14 — KakaoPay approve + Inventory 차감

- Related
    - S12
    - S13
- Goal
    - approve 성공 시 결제 성공 / 주문 상태 전이 / 재고 차감을 하나의 트랜잭션으로 묶는다.
- Include
    - approve 성공 처리
    - `Payment.status=SUCCESS`
    - `Order.status=PAID`
    - `InventoryLedger(ORDER, -qty)` 기록
    - 중복 approve 안전 처리
    - `books.stock_qty` 차감
    - approve 시점 재고 부족 검증
    - `KakaoPayApproveClient` provider boundary 고정
    - approve provider response contract 고정
      - `transactionId`
      - `amount`
      - `rawPayload`
    - 공식 KakaoPay approve API contract가 제공되지 않은 상태에서는 `KakaoPayApproveClient` boundary, internal approve response contract, local/test adapter로 approve 성공 흐름을 검증한다.
- Exclude
    - refund 처리
    - shipment 생성
    - admin 후처리
    - 공식 KakaoPay approve API spec 없는 상태의 실제 HTTP adapter 구현
    - KakaoPay approve 요청 URL / 인증 header / request body field / response body field 추측
    - webhook 수신 처리
    - 멱등성 고도화
- Fixed Policy
    - `SUCCESS + PAID + ORDER ledger`는 한 트랜잭션에서 함께 처리한다
    - 부분 성공 금지
    - 하나라도 실패하면 전체 롤백
    - approve는 settlement path의 한 진입점이다
    - 이미 settled된 거래에 대한 중복 approve는 추가 반영 없이 안전하게 처리한다
    - approve 시점에도 재고를 다시 확인한다.
    - approve 시점 재고가 부족하면 `SUCCESS / PAID / ORDER ledger / stock_qty 차감`을 모두 수행하지 않는다.
    - `books.stock_qty`와 `InventoryLedger(ORDER, -qty)`는 같은 트랜잭션에서 함께 반영한다.
    - stock_qty는 음수가 될 수 없다.
    - S14에서 실제 approve HTTP adapter는 공식 KakaoPay approve API spec이 투입된 경우에만 구현할 수 있다.
    - 공식 KakaoPay approve API contract가 제공되지 않은 상태에서는 실제 `KakaoPayApproveHttpClient`를 구현하지 않는다.
    - approve 성공 결과는 settlement input으로 변환한 뒤 기존 settlement path로 진입한다.
    - settlement 성공 시 `Payment.status = SUCCESS`, `Order.status = PAID`, `InventoryLedger(ORDER, -qty)`는 하나의 트랜잭션으로 반영한다.
- Verify
    - approve 성공 후 `SUCCESS + PAID + ORDER ledger` 동시 확인
    - 중복 approve 1회 시 데이터 불변 확인
    - approve 성공 후 books.stock_qty 감소 확인
    - approve 시점 재고 부족 시 SUCCESS/PAID/ledger/stock 변화 없음 확인

---

### S15 — Webhook 수신

- Related
    - S13
    - S14
- Goal
    - PG webhook을 수신하고 raw payload 저장 및 txid 기준 settlement 연결을 고정한다.
- Include
    - webhook endpoint
    - `raw_payload` 저장
    - txid 기준 식별
    - 필요 시 same settlement path 호출
    - approve보다 먼저/나중에 와도 처리 가능
- Exclude
    - webhook만으로 별도 화면 진실 판단
    - shipment / admin 후처리
- Fixed Policy
    - 진실(SoT)은 DB `Payment.status`
    - webhook endpoint는 public이다
    - 현재 라인에서는 provider 서명 검증을 구현하지 않는다
    - webhook은 raw payload를 저장한다
    
    - webhook raw payload는 ready redirect 재응답에 필요한 `payments.raw_payload`를 깨뜨리면 안 된다.
    - 현재 schema에 webhook 전용 저장 컬럼/테이블이 없으면, `payments.raw_payload` 덮어쓰기는 하지 않는다.
    - 알 수 없는 txid의 webhook은 settlement를 수행하지 않고 `NOT_FOUND` 또는 `PAYMENT_ERROR`로 종료한다.
    - webhook payload 저장 방식이 schema와 충돌하면 코드 출력 전에 Decision Checkpoint로 올린다.
    - webhook은 필요 시 approve와 동일한 settlement path로 합류할 수 있다
    - 먼저 도착한 이벤트가 settlement를 완료할 수 있다
    - 나중 이벤트는 txid 기준 멱등 처리한다
  
    - S15 webhook은 public endpoint로 수신한다.
    - 현재 라인에서는 provider signature verification을 구현하지 않는다.
    - 현재 라인에서는 provider signature verification을 구현하지 않고, webhook 검증은 필수 식별 필드 존재 확인 + `transaction_id` 기준 settlement 연결로 제한한다.
    - webhook과 approve는 같은 settlement path로 합류한다.
- Verify
    - webhook 수신 후 payload 저장 확인
    - webhook 선도착 / approve 후도착 각각 중복 반영 없음 확인

---

### S16 — 멱등성 고정

- Related
    - S13
    - S14
    - S15
- Goal
    - approve / webhook 중복 호출에도 상태 / 금액 / 재고가 한 번만 반영되도록 고정한다.
- Include
    - `transaction_id UNIQUE` 활용
    - 중복 approve 방어
    - 중복 webhook 방어
    - txid 충돌 검증
    - 중복 요청 응답 정책 고정
- Exclude
    - 새로운 결제 플로우 추가
    - retry UI 확장
- Fixed Policy
    - 정확히 같은 거래의 중복 성공 요청은 현재 settled result를 반환하고 추가 반영하지 않는다
    - 충돌하는 txid 재사용은 `IDEMPOTENCY_CONFLICT` 또는 `CONFLICT`
    - 상태 / 금액 / ledger 재반영 금지
- Verify
    - 동일 txid 2회 요청 시 데이터 불변 확인
    - 충돌 txid 1회 실패 확인

---

### S17 — 결제 플로우 회귀

- Related
    - S12
    - S13
    - S14
    - S15
    - S16
- Goal
    - 주문부터 결제 완료까지 핵심 흐름을 시나리오 단위로 다시 닫는다.
- Include
    - 가입 / 로그인 / 카트 / 주문 / ready / approve / webhook happy path
    - 실패 시나리오 1개
    - 에러 응답 포맷 일관성 확인
    - 공식 KakaoPay ready API contract 기준 실제 `KakaoPayReadyHttpClient` 연결
    - 공식 KakaoPay approve API contract 기준 실제 `KakaoPayApproveHttpClient` 연결
    - 실제 provider HTTP adapter용 request / response DTO
    - local/dev profile 기준 KakaoPay 설정 연결
    - 기존 S13~S16 payment boundary / settlement path를 유지한 실제 provider smoke
- Exclude
    - refund
    - shipment
    - admin
    - production-grade PG 장애 대응
    - provider signature verification 고도화
    - 운영 결제 대시보드 / 알림 / APM / tracing
    - HTTPS / 도메인 / CD
    - refund provider HTTP adapter
    - S13~S16 정합성 로직 재설계
- Fixed Policy
    - 성공 1 / 실패 1 시나리오로 고정한다.
    - 이 슬라이스는 기능 확장이 아니라 회귀 검증 슬라이스다.
    - S17에서 실제 KakaoPay HTTP adapter를 추가하되, S13~S16에서 고정한 provider boundary와 settlement path를 변경하지 않는다.
    - 실제 HTTP adapter는 KakaoPay 요청 / 응답 변환만 담당한다.
    - `orderId`, `userId`, `amount`, `currency`, `status`의 source of truth는 서버의 order / payment / authenticated user / server policy에 있다.
    - provider response는 `transactionId`와 provider raw payload를 제공할 수 있지만, 서버 소유 금액 / 통화 / 주문 소유권 / 상태 전이를 덮어쓰지 않는다.
    - local/dev smoke는 실제 운영 결제 완성 증명이 아니라 adapter 연결과 기존 결제 흐름 회귀 확인으로 제한한다.
- Verify
    - 성공 시나리오 1개 재현
    - 실패 시나리오 1개 재현
    - 실제 KakaoPay ready adapter가 provider 응답에서 `transactionId`, redirect URL, raw payload를 정상 변환하는지 확인
    - 실제 KakaoPay approve adapter가 provider 응답을 settlement input으로 정상 변환하는지 확인
    - ready → approve → settlement 흐름에서 기존 `Payment.status = SUCCESS`, `Order.status = PAID`, `InventoryLedger(ORDER, -qty)` 정합성이 유지되는지 확인
    - provider response가 서버 계산 `amount`, `currency`, order ownership을 덮어쓰지 않는지 확인
    - 기존 fake/local adapter 기반 회귀 테스트가 깨지지 않는지 확인

---

### S18 — Refund 골격

- Related
    - S14
    - S16
- Goal
    - 환불 요청 생성의 최소 골격을 만든다.
- Include
    - `refunds` / `refund_items` 저장
    - `REQUESTED` 상태 생성
    - payment 연결
    - 부분 환불 구조 유지
    - reason 입력
- Exclude
    - 환불 확정
    - shipment 연계
    - post-shipment return 처리
- Fixed Policy
    - 환불은 `Payment.status=SUCCESS` 건에만 생성 가능하다.
    - 환불 요청 시 client가 `reason`을 필수 입력한다.
    - `reason`은 blank 금지다.
    - 현재 라인에서는 reason code enum을 만들지 않는다.
    - `refund_items.amount`는 클라이언트 입력을 받지 않는다.
    - 환불 금액 계산 기준은 주문 시점 `order_items.unit_price`다.
    - 환불 요청은 `order_item_id + quantity` 목록을 받는다.
    - 모든 refund item은 해당 payment의 주문에 속한 order_item이어야 한다.
    - refund quantity는 1 이상이어야 한다.
- Verify
    - SUCCESS payment 환불 요청 성공
    - READY / FAILED payment 환불 요청 차단
    - blank reason 실패 확인

---

### S19 — Refund 검증

- Related
    - S18
- Goal
    - 부분 / 전액 / 초과 환불 검증 규칙을 서버에서 고정한다.
- Include
    - qty > 0 검증
    - `refund.amount == sum(refund_items.amount)` 검증
    - 누적 환불 qty 검증
    - 누적 환불 금액 검증
    - 초과 환불 차단
- Exclude
    - 환불 확정
    - shipment 상태 연동
    - post-shipment return 처리
- Fixed Policy
    - 금액은 서버 계산
    - 초과 환불은 명시적 충돌 처리
    - 부분 환불과 전액 환불 모두 같은 검증 규칙을 따른다
    - 누적 환불 qty/amount 계산에는 `REQUESTED`, `PROCESSING`, `COMPLETED` 환불을 포함한다.
    - `FAILED` 환불은 누적 환불 계산에서 제외한다.
- Verify
    - 부분 환불 성공 1회
    - 전액 환불 성공 1회
    - 초과 환불 실패 1회

---

### S20 — Refund 확정

- Related
    - S18
    - S19
- Goal
    - 환불 상태 전이와 inventory ledger 복구를 함께 닫는다.
- Include
    - `REQUESTED → PROCESSING → COMPLETED/FAILED`
    - `processed_at` 저장
    - 환불 완료 시 ledger 기록
    - 전액 환불 시 payment canceled 처리
    - 중복 확정 안전 처리
- Exclude
    - shipment 기반 분기
    - `RETURN` reason 사용
    - admin 운영 기능 확장
- Fixed Policy
    - 현재 라인에서는 shipment가 없으므로 환불 재고 복구는 `VOID`만 사용한다
    - `RETURN`은 현재 라인에서 사용하지 않는다
    - 전액 환불 완료 시에만 `Payment.status=CANCELED`
    - 환불 확정과 ledger 복구는 분리하지 않는다
    - 환불 완료 후에도 `Order.status=PAID`는 유지한다.
    - 결제 성공 후 취소/환불은 Order를 CANCELED로 되돌리지 않는다.
    - 환불 FAILED 시 ledger와 Payment 상태는 변경하지 않는다.
- Verify
    - COMPLETED 후 `VOID` ledger 기록 확인
    - 전액 환불 시 Payment CANCELED 확인
    - 중복 확정 시 데이터 불변 확인

---

### S21 — 결제 후 취소 정책

- Related
    - S13
    - S14
    - S18
    - S19
    - S20
- Goal
    - 결제 전 취소와 결제 후 무효화 / 환불의 용어와 상태 전이를 고정한다.
- Include
    - 결제 전 취소 처리
    - READY payment가 있는 상태의 선결제 취소 처리
    - 결제 후 취소는 Refund 흐름으로 연결
    - 결제 후 취소 요청은 S20 환불 확정 흐름까지 연결
    - 잘못된 전이 차단
- Exclude
    - shipment 상태 연동 확장
    - post-shipment return 처리
    - admin 환불 운영 UI
- Fixed Policy
    - `Order.status=CANCELED`는 결제 전 취소 전용이다.
    - 결제 성공 후 취소는 `Order.status=PAID` 유지
    - 결제 전 취소에는 재고 변화 없음
    - READY payment가 있는 상태에서 결제 전 취소하면 해당 READY payment는 `FAILED`로 종료한다
    - 결제 전 취소 후 동일 txid의 늦은 approve/webhook는 settlement를 수행하지 않는다
    - 결제 후 무효화는 `VOID(+qty)`로만 남긴다
    - 결제 후 취소 요청은 사용자의 취소 의사만 입력받고, refund amount / currency / status는 입력받지 않는다.
    - 결제 후 취소는 서버 내부에서 S20 환불 확정 흐름을 호출해 `Refund.status=COMPLETED`, `InventoryLedger(VOID, +qty)`, 재고 복구까지 완료한다.
    - 결제 후 전액 취소가 완료되면 `Payment.status=CANCELED`가 되며, `Order.status=PAID`는 유지한다.
    - KakaoPay approve / cancel / fail callback은 provider에서 사용자 브라우저가 되돌아오는 public callback 진입점이다.
    - KakaoPay approve callback은 기존 approve / settlement 경로를 유지하며, S21에서 새로운 결제 성공 비즈니스 로직을 추가하지 않는다.
    - KakaoPay approve callback 처리 성공 후 사용자-facing 응답은 JSON 본문이 아니라 서버 설정 기반 frontend success URL로 302 redirect한다.
    - KakaoPay cancel callback은 결제창에서 사용자가 결제를 취소한 결제 중 취소로 본다.
    - KakaoPay cancel callback 처리 시 `Order.status=PLACED` 주문은 `CANCELED`로 전이하고, 연결된 `READY` payment는 `FAILED`로 종료한다.
    - KakaoPay cancel callback 처리 후 사용자-facing 응답은 서버 설정 기반 frontend cancel URL로 302 redirect한다.
    - KakaoPay fail callback은 결제 실패 이벤트로 본다.
    - KakaoPay fail callback 처리 시 연결된 `READY` payment는 `FAILED`로 종료하고, `Order.status=PLACED`는 유지한다.
    - KakaoPay fail callback 처리 후 사용자-facing 응답은 서버 설정 기반 frontend fail URL로 302 redirect한다.
    - frontend redirect URL은 클라이언트 요청값으로 받지 않고 서버 설정값으로 고정한다.
    - 결제 후 주문 취소는 KakaoPay callback 흐름이 아니라 authenticated user의 주문 취소 API에서 처리한다.
    - 결제 후 주문 취소 API는 302 redirect가 아니라 JSON 응답을 반환하고, frontend는 주문 상세를 재조회하거나 화면을 갱신한다.
    - local payment flow는 별도 cancel / fail 비즈니스 로직을 만들지 않는다.
    - local payment flow의 성공 / 취소 / 실패 재현은 local fake payment page 또는 테스트에서 기존 approve / cancel / fail callback endpoint를 직접 호출해 처리한다.
    - `UserPaymentApprove` 계열 직접 approve 경로는 외부 redirect 없이 settlement를 검증하기 위한 dev / test 편의 경로로 본다.
    - cancel / fail에 대해서는 `UserPaymentCancel`, `UserPaymentFail` 같은 별도 직접 API를 추가하지 않는다.
- Verify
    - 결제 전 취소 1회: `PLACED → CANCELED`, ledger 변화 없음
    - READY payment 동반 취소 시 READY → FAILED 확인
    - 결제 후 무효화 1회: `Order.status=PAID` 유지 + `Refund.status=COMPLETED` + `Payment.status=CANCELED` + `VOID ledger` + 재고 복구 확인
    - 결제 후 취소 1회가 S20 환불 확정 흐름을 통해 `Refund.status=COMPLETED`, `Payment.status=CANCELED`, `VOID ledger`, 재고 복구까지 반영되는지 확인
    - approve callback 성공 시 기존 settlement 결과가 유지되고 frontend success URL로 302 redirect되는지 확인
    - cancel callback 시 `PLACED → CANCELED`, `READY → FAILED`가 반영되고 frontend cancel URL로 302 redirect되는지 확인
    - fail callback 시 `READY → FAILED`, `Order.status=PLACED` 유지가 반영되고 frontend fail URL로 302 redirect되는지 확인
    - 결제 후 주문 취소 API가 302 redirect가 아니라 JSON 응답을 반환하고 S20 환불 확정 흐름을 통해 처리되는지 확인
    - local 성공 / 취소 / 실패 재현이 별도 local 비즈니스 로직이 아니라 기존 callback endpoint 직접 호출로 처리되는지 확인
---

### S21.5 — My Commerce Read API

- Related
    - S12
    - S13
    - S14
    - S18
    - S19
    - S20
    - S21

- Goal
    - 사용자가 본인의 주문 목록과 주문 상세를 조회할 수 있게 하고, 주문 상세 안에서 결제 / 환불 요약을 확인할 수 있게 한다.

- Include
    - 내 주문 목록 조회
    - 내 주문 상세 조회
    - authenticated + owner-only
    - 주문 목록 페이지네이션
    - 주문 목록 최신순 정렬
    - 주문 / 주문상품은 주문 시점 snapshot 기준 응답
    - 주문 상세에 paymentSummary 포함
    - 주문 상세에 refunds 최소 목록 포함

- Exclude
    - 별도 결제내역 목록 API
    - 별도 환불내역 목록 API
    - 마이페이지 홈 요약 API
    - 배송조회
    - 관리자 주문조회
    - 위시리스트
    - 리뷰
    - 문의 / FAQ
    - QueryDSL
    - Shipment 연계
    - 상태 변경 / 취소 / 환불 생성 / 환불 확정

- Fixed Policy
    - 본인 주문만 조회할 수 있다.
    - path의 `userId`와 authenticated user가 다르면 403으로 차단한다.
    - 주문 목록은 최신순으로 정렬한다.
    - 주문 목록은 페이지네이션을 사용한다.
    - 주문상품 정보는 현재 `books` 정보가 아니라 `order_items` snapshot 기준으로 응답한다.
    - read API에서는 주문 / 결제 / 환불 상태를 변경하지 않는다.
    - 주문 상세의 `paymentSummary`는 주문에 연결된 payment 상태 요약만 제공한다.
    - 사용자 응답에 provider `transaction_id`는 노출하지 않는다.
    - 주문 상세의 `refunds`는 해당 주문 / payment에 연결된 환불의 최소 목록만 제공한다.
    - 별도 결제내역 / 환불내역 목록 API는 이번 슬라이스에서 만들지 않는다.

- Verify
    - 본인 주문 목록 조회 성공
    - 타인 주문 목록 조회 403
    - 주문 목록 페이지네이션 확인
    - 주문 목록 최신순 정렬 확인
    - 본인 주문 상세 조회 성공
    - 타인 주문 상세 조회 403
    - 주문 상세가 `order_items` snapshot 기준으로 응답되는지 확인
    - 주문 상세에 `paymentSummary`가 포함되는지 확인
    - 환불이 있는 주문 상세에 `refunds`가 포함되는지 확인
    - read API 호출로 주문 / 결제 / 환불 상태가 변경되지 않는지 확인

---

### S22 — Settlement Lock Boundary + Stock Concurrency

- Goal
    - 결제 성공 처리에서 settlement lock 책임과 stock lock 책임을 분리하고, 동일 도서 동시 결제 시 재고/ledger/payment/order 정합성을 보장한다.

- Include
    - 기존 실패한 S22 재현 테스트 폐기
    - Payment settlement lock query 범위 정리
    - Payment lock은 동일 payment 중복 settlement 방지 책임으로 제한
    - 재고 차감 대상 Book row에 명시적 pessimistic lock 적용
    - 결제 성공 처리의 stock 검증 / 차감 / ORDER ledger 기록 정합성 검증
    - 동시 settlement 검증 테스트

- Exclude
    - 초과판매 재현만을 위한 test-only lock 우회
    - RaceGate / timeout 조정으로 기존 실패 테스트 살리기
    - Redis / 분산락
    - 낙관락 / 비관락 비교 구현
    - retry 정책
    - 성능 측정 / 부하 테스트
    - 재고 예약 / hold 정책
    - 결제 timeout 기반 재고 복구 정책

- Fixed Policy
    - 기존 S22의 “현재 코드에서 Book stock race를 재현한다”는 목표는 폐기한다.
    - 현재 settlement 초입의 payment lock query는 join fetch 범위 때문에 Book stock race 지점 이전에 흐름을 직렬화할 수 있다.
    - 이 넓은 lock에 의해 race가 가려지는 상태를 의도한 재고 동시성 전략으로 보지 않는다.
    - Payment lock은 동일 payment에 대한 approve / webhook / retry 중복 settlement 방지 책임을 가진다.
    - 서로 다른 payment가 같은 user/status를 공유한다는 이유로 불필요하게 직렬화되지 않게 한다.
    - Book stock 동시성은 차감 대상 Book row의 명시적 lock으로 처리한다.
    - 락 범위는 결제 SUCCESS 처리의 재고 확인 / 재고 차감 / ORDER ledger 기록에 필요한 구간으로 제한한다.
    - 새 구조에서도 `Payment SUCCESS`, `Order PAID`, `InventoryLedger(ORDER)`, `books.stock_qty` 변경은 하나의 트랜잭션 안에서 함께 처리한다.

- Verify
    - 같은 Book에 대해 서로 다른 Order/Payment 2건이 동시에 settlement를 시도해도 성공 결제 수가 초기 재고를 초과하지 않는다.
    - ORDER ledger 수가 초기 재고를 초과하지 않는다.
    - stock_qty가 음수가 되지 않는다.
    - 실패한 payment/order가 SUCCESS/PAID로 부분 반영되지 않는다.
    - 동일 payment 중복 settlement는 기존처럼 추가 반영 없이 방어된다.

---

### S23 — S22에 흡수됨

- Goal
    - 별도 구현 없음. 동시성 해결 범위는 S22 통합 슬라이스에서 완료한다.

- Fixed Policy
    - S23 번호는 유지하지만 별도 CP를 생성하지 않는다.
    - S24 이후 번호는 변경하지 않는다.

---

### S24 — CI 최소

- Related
    - 없음
- Goal
    - build / test 자동 검증 파이프라인의 최소 형태를 닫는다.
- Include
    - GitHub Actions build
    - 최소 test 실행
    - 실패 로그 가시성
- Exclude
    - CD
    - 복잡한 matrix build
- Fixed Policy
    - current line에서 CI는 필수다.
    - 실패 시 원인 로그를 바로 볼 수 있어야 한다.
    - CI는 real secret을 사용하지 않는다.
    - CI에서는 test profile / dummy JWT secret / dummy OAuth client 값을 사용한다.
    - DB 검증은 기존 테스트 방식(Testcontainers 또는 CI service mysql) 중 하나로 고정한다.
    - CI에서 외부 PG/KakaoPay 실연동은 수행하지 않는다.
- Verify
    - CI 성공 1회
    - 실패 로그 확인 1회
    - CI에서 dummy env로 context load 성공 확인

---

### S25 — AWS 인프라

- Related
    - 없음
- Goal
    - EC2 / RDS 기반 최소 인프라를 준비한다.
- Include
    - EC2 생성
    - RDS 생성
    - 보안그룹 설정
    - EC2 → RDS 연결
    - 환경변수 기반 접속정보 분리
- Exclude
    - CD
    - HTTPS / 도메인
    - 관측 고도화
- Fixed Policy
    - 인프라는 최소 범위만 다룬다.
    - EC2 + RDS 연결 증명이 핵심이다.
- Verify
    - EC2에서 RDS 접속 성공 1회

---

### S26 — 배포 v0.1

- Related
    - S09
    - S25
- Goal
    - 배포 환경에서 앱이 기동되고 핵심 흐름 최소 1개가 재현되는 상태를 만든다.
- Include
    - EC2에서 앱 기동
    - RDS 연결
    - 외부 API 접근 가능
    - 배포 환경에서 핵심 시나리오 1회
    - 필요 시 demo 배포 환경에서 bootstrap importer 명시적 1회 실행
- Exclude
    - CD
    - HTTPS / 도메인
    - 관측 루틴 고도화
- Fixed Policy
    - 배포 목표는 “동작 증명”이다.
    - production-hardening 과투자 금지
    - demo 배포 환경에서도 의미 있는 catalog 검증이 가능해야 한다.
    - bootstrap importer는 상시 동작이 아니라 명시적 1회 실행만 허용한다.
- Verify
    - 배포 주소에서 health 200
    - 배포 환경에서 핵심 시나리오 1회 성공
    - 필요 시 bootstrap 1회 실행 후 catalog paging/search 확인 가능

---

### S27 — docker-compose 최소 재현

- Related
    - 없음
- Goal
    - 새 환경에서 최소한의 로컬 재현 경로를 고정한다.
- Include
    - `app + mysql` compose
    - clone → compose up → app 실행 흐름 정리
    - 외부 의존 폴백 / 스킵 정책 명시
- Exclude
    - 운영 전체 재현
    - 외부 서비스 완전 에뮬레이션
- Fixed Policy
    - Docker 목적은 최소 실행 재현이다.
    - 운영 전체 재현을 목표로 하지 않는다.
- Verify
    - 새 환경에서 1회 재현 가능

---

### S28 — 환경 / 시크릿 / 로그 / 최소 모니터링 기본

- Related
    - S25
    - S26
- Goal
    - local / dev / prod 분리와 기본 로그 정책, 그리고 최소 모니터링 기준을 고정한다.
- Include
    - 프로필 분리
    - 시크릿 하드코딩 금지
    - 민감정보 로그 노출 금지
    - 결제 / 웹훅 / 환불 / 동시성 핵심 로그 추적 가능
    - Spring Boot Actuator 도입
    - `/actuator/health`, `/actuator/info`, `/actuator/metrics` 최소 확인 가능
    - 핵심 거래 흐름용 counter/timer 2~5개
- Exclude
    - Prometheus / Grafana / ELK / OpenSearch
    - APM / distributed tracing / alerting / dashboard
    - 고급 보안 설정
- Fixed Policy
    - public health endpoint 는 계속 `/api/health` 를 사용한다.
    - `/actuator/**` 는 public endpoint 로 열지 않는다.
    - `/actuator/**` 확인은 local/dev 또는 인증/내부 접근 가능한 환경에서만 수행한다.
    - 최소 모니터링은 local/dev 또는 제한된 내부 노출 전제로만 사용한다.
    - 메트릭 대상은 결제 / 웹훅 / 환불 / 동시성 같은 핵심 거래 흐름으로 제한한다.
    - 프레임워크 debug 로그는 상시 기본값으로 켜두지 않는다.
- Verify
    - 프로필 분리 확인 1회
    - 로그 민감정보 노출 없음 확인
    - local/dev 또는 내부 접근 조건에서 `/actuator/health`, `/actuator/info`, `/actuator/metrics` 확인 1회
    - 외부 public 접근에서 `/actuator/**`가 열려 있지 않은지 확인 1회
    - 핵심 메트릭 1~2개 증가 확인 1회

---

### S29 — Query / Index Audit + Demo Data Scale

- Related
    - S09
    - S10
    - S21.5
    - S24
    - S27
    - S28

- Goal
    - 최종 active query 기준으로 기존 인덱스와 실제 조회 쿼리를 점검한다.
    - 프론트 데모와 검색 / 정렬 / 페이지네이션 확인이 가능한 catalog demo data 규모를 보강한다.
    - 대표 조회 API의 응답 시간과 MySQL 실행계획을 확인하고, 필요한 경우에만 신규 Flyway migration으로 인덱스를 조정한다.
    - README / 포트폴리오에 반영할 수 있는 성능 / 인덱스 근거를 확보한다.

- Include
    - active 조회 API inventory 작성
        - catalog 목록
        - catalog 검색
        - catalog 상세
        - 내 주문 목록
        - 내 주문 상세
        - 필요한 경우 payment / refund 조회 경로
    - 기존 V4 인덱스와 실제 active query 매핑
    - demo catalog data를 수백 권 규모로 확장
    - 성능 측정용 synthetic data generator 또는 seed script 작성
    - 대표 조회 API 2~3개 before 측정
    - 대표 조회 SQL의 EXPLAIN 확인
    - 필요한 경우에만 신규 Flyway migration으로 인덱스 추가 / 조정
    - 인덱스 변경이 있는 경우 after 측정
    - README / 포트폴리오에 반영할 수 있는 성능 / 인덱스 근거 문장 정리
  
    - staged 진행 순서 고정
        - Stage 1. 대표 측정 대상 확정
        - Stage 2. demo data / performance data 준비
        - Stage 3. before 측정 + EXPLAIN 실행
        - Stage 4. 인덱스 반영 여부 결정 + after 측정 + 결과 정리

    - S29 최종 산출물 정리
        - demo data 확장 파일
        - performance synthetic data generator 또는 seed script
        - 성능 측정 스크립트
        - 필요한 경우 신규 Flyway index migration
        - README에 반영할 최종 성능 / 인덱스 요약
        - S29 PR description에 남길 측정 조건 / before-after / EXPLAIN 요약

- Exclude
    - 검색 엔진 도입
    - FULLTEXT 검색 도입
    - QueryDSL 도입
    - 모든 API 성능 측정
    - 운영급 부하 테스트
    - 운영 DB에 성능 측정용 대량 데이터 투입
    - 기존 V1~V4 migration 직접 수정
    - 성능 수치 생성을 위한 억지 튜닝
    - S29 범위를 넘어서는 새 비즈니스 기능
    - stage별 중간 결과를 위한 별도 audit md 파일 기본 생성
    - `docs/ops/query-index-audit.md` 같은 중간 산출 문서의 기본 생성
    - stage별 PR 분리
    - stage별 branch 분리
    - 측정 전 추정값을 README / 이력서용 성능 수치로 사용

- Fixed Policy
    - 기존 적용 완료 가능성이 있는 Flyway V1~V4는 직접 수정하지 않는다.
    - 인덱스 변경이 필요하면 신규 migration으로만 반영한다.
    - 성능 측정용 synthetic data는 demo bootstrap data와 분리한다.
    - demo bootstrap data는 프론트 시연에 필요한 수백 권 수준으로 제한한다.
    - 성능 측정용 데이터는 local 또는 dev 측정 전용으로 사용하고, 기본 데모 실행에 포함하지 않는다.
    - 인덱스 추가 / 삭제는 EXPLAIN과 측정 결과를 근거로 판단한다.
    - catalog LIKE contains 검색의 한계는 인정하되, FULLTEXT / 검색 엔진은 current scope에서 제외한다.
    - 성능 수치는 실제 측정한 값만 README / 포트폴리오에 사용한다.
    - 인덱스 변경이 없더라도 대표 조회 경로의 실행계획과 기존 인덱스 사용 여부를 확인하면 S29의 핵심 목적을 충족할 수 있다.
    - S29는 staged mode로 진행한다.
    - assistant는 S29 전체 구현을 한 번에 확정 출력하지 않는다.
    - 각 stage는 사용자의 실행 결과, 측정 결과, EXPLAIN 결과를 확인한 뒤 다음 stage로 넘어간다.
    - stage별 결과를 확인하기 전에는 인덱스 추가 / 삭제 / migration 내용을 확정하지 않는다.
    - demo data와 performance synthetic data는 분리한다.
    - 성능 수치는 실제 측정한 값만 사용한다.
    - S29는 단일 branch `s29`에서 진행한다.
    - S29 stage별 branch 이름을 따로 만들지 않는다.
    - S29 stage별 commit은 가능하지만, PR은 S29 전체 완료 후 1개로 만든다.
    - S29 PR title / merge commit message는 기존 커밋 관성에 맞춰 `perf: audit query indexes and scale demo data`를 기본 후보로 둔다.
    - stage별 중간 결과는 채팅 또는 개인 메모로 관리하고, repo에는 기본적으로 별도 audit md 파일을 만들지 않는다.
    - 측정 조건 / before-after 결과 / EXPLAIN 요약은 S29 PR description에 공식 근거로 남긴다.
    - raw 측정 로그와 EXPLAIN 전체 출력은 필요한 경우 개인 메모에 보관한다.
    - README에는 최종 요약만 반영한다.
    - S29는 전체 active query / index inventory 문서화가 아니라, README / 이력서에 사용할 수 있는 대표 조회 성능 근거 확보가 목적이다.
    - Stage 1은 전체 API inventory를 만들지 않고, 대표 측정 후보 2~3개를 확정하는 단계로 제한한다.
    - Stage 1에서 category / cart / payment / refund 보조 조회까지 모두 inventory하지 않는다.
    - Stage 1에서 SHOW INDEX는 전체 테이블이 아니라 측정 후보에 직접 필요한 테이블 중심으로 제한한다.
    - 우선 측정 후보는 catalog list priceAsc, catalog list priceDesc, catalog list newest, my order list 중에서 고른다.
    - catalog search는 LIKE contains 구조의 한계를 확인하는 보조 대상으로 두고, B-tree 인덱스 개선 대상으로 무리하게 확정하지 않는다.
    - S29는 학습용 DB 튜닝 슬라이스가 아니며, 성능 근거 확보에 필요한 만큼만 EXPLAIN / 인덱스 개념을 다룬다.

- Verify
    - demo catalog data가 수백 권 규모로 확장되어 catalog list / search / sort / pagination 확인이 가능하다.
    - 성능 측정용 synthetic data 생성 경로가 존재한다.
    - 대표 조회 API 2~3개에 대해 before 측정 결과가 있다.
    - 대표 조회 SQL에 대해 EXPLAIN 결과를 확인했다.
    - 인덱스 변경이 있는 경우 신규 Flyway migration으로만 반영했다.
    - 인덱스 변경이 있는 경우 after 측정 결과가 있다.
    - README / 포트폴리오에 사용할 수 있는 성능 / 인덱스 근거 문장이 정리되어 있다.
    - 각 stage는 사용자의 실행 결과를 확인한 뒤 다음 stage로 진행했다.
    - before 측정 / EXPLAIN 결과 확인 전에는 인덱스 migration을 확정하지 않았다.
    - 인덱스 변경이 있는 경우 after 측정까지 완료했다.
    - 최종 결과 문장은 실제 측정값과 실행계획 근거를 기준으로 작성했다.
    - S29 branch는 `s29`를 사용했다.
    - S29 전체 PR은 1개로 정리했다.
    - S29 PR description에 측정 환경, 데이터 규모, 측정 대상, before-after 결과, EXPLAIN 요약이 기록되어 있다.
    - 별도 audit md 파일을 기본 산출물로 만들지 않았다.
    - README에는 raw 측정 로그가 아니라 최종 요약만 반영했다.
    - Stage 1에서 대표 측정 후보 2~3개가 확정되어 있다.
    - Stage 1에서 전체 active API inventory를 장문으로 만들지 않았다.
    - Stage 1에서 전체 테이블 SHOW INDEX를 요구하지 않았다.
    - Stage 1에서 인덱스 변경 결론을 내리지 않았다.
    - S29 최종 결과는 S29 PR description과 S31 README에 요약 반영할 수 있는 형태로 정리되어 있다.

---

### S30 — CloudFront Demo Integration

- Related
    - S26
    - S28
    - S29

- Goal
    - frontend production build output이 아직 준비되지 않은 상태를 전제로 한다.
    - CloudFront HTTPS 공개 데모 진입점을 구성한다.
    - minimal placeholder `index.html`을 S3 bucket root에 업로드해 CloudFront / S3 static entrypoint를 검증한다.
    - S3 정적 demo thumbnail asset을 CloudFront로 제공해 catalog 목록 / 상세 응답의 `thumbnail_url`이 실제 접근 가능한 URL을 가리키게 한다.
    - `/api/**` 요청을 EC2 Spring Boot backend origin으로 라우팅한다.
    - `/api/**` behavior에서 Authorization header 전달, query string 전달, API cache disabled를 확인한다.
    - S30은 실제 frontend UI full smoke를 완료 조건으로 두지 않는다.
    - S30은 frontend 팀원이 이후 production build output을 업로드해 placeholder를 실제 화면으로 교체할 수 있는 handoff 기준을 정리한다.
    - 이 슬라이스는 새로운 비즈니스 로직 추가가 아니라, 기존 백엔드 API를 공개 CloudFront demo path에서 접근 가능하게 만드는 인프라 연결 구간이다.

- Include
    - CloudFront HTTPS demo entrypoint 구성
    - S3 bucket 기반 frontend static origin 연결
    - CloudFront / S3 entrypoint 검증용 minimal placeholder `index.html` 업로드
    - S3 또는 동일 CloudFront static origin에 demo book thumbnail placeholder PNG 업로드
    - `book-thumbnails/` prefix 기준 thumbnail asset 공개 경로 구성
    - catalog demo data의 `thumbnail_url`을 CloudFront thumbnail URL로 연결
    - category별 placeholder thumbnail 매핑 적용
        - 백엔드 -> `backend.png`
        - 데이터베이스 -> `database.png`
        - 클라우드 -> `cloud.png`
        - CS기초 -> `cs.png`
        - 아키텍처 -> `architecture.png`
        - 보안 -> `security.png`
        - 테스트 -> `test.png`
        - 운영 -> `ops.png`
        - 기타 / 예외 -> `default.png`
    - `/api/**` 요청을 EC2 Spring Boot backend origin으로 라우팅
    - `/api/**` behavior에서 API cache disabled 적용
    - `/api/**` behavior에서 `Authorization`, `Content-Type` header 전달 확인
    - `/api/**` behavior에서 query string 전달 확인
    - `/api/**` behavior에서 GET / POST / PATCH / DELETE / OPTIONS 요청 가능 여부 확인
    - CloudFront URL 기준 API smoke 확인
        - `/api/health`
        - catalog 목록
        - catalog 검색
        - catalog 정렬
        - 필요한 경우 인증 API 최소 smoke
    - EC2 origin 접근을 위해 필요한 CloudFront origin-facing 접근 경로 확인
    - `/actuator/**` public demo endpoint 미노출 확인
    - frontend 팀원 upload handoff guide 작성
        - S3에 올릴 것은 source code가 아니라 production build output의 내용물이다.
        - `dist/` 또는 `build/` 폴더 자체를 중첩 업로드하지 않는다.
        - `index.html`은 S3 bucket root에 위치해야 한다.
        - `assets/` 등 정적 리소스 경로가 깨지지 않아야 한다.
        - `src/`, `node_modules/`, `.env`는 S3에 올리지 않는다.
        - frontend API base URL은 `/api` 상대경로를 사용한다.
        - `book-thumbnails/` prefix는 삭제하거나 덮어쓰지 않는다.
        - frontend build 교체 후 이전 화면이 보이면 CloudFront invalidation을 수행할 수 있다.
    - frontend 팀원에게 S3 upload / CloudFront invalidation 권한을 넘기는 방법 안내
    - frontend 팀원에게 전달할 현재 상태 / 업로드 방식 / 확인 URL 안내 문구 작성
    - README Demo 섹션에 반영할 값 정리
        - CloudFront Demo URL
        - S3 bucket
        - thumbnail URL example
        - API route policy
        - frontend placeholder limitation
        - frontend handoff policy

- Exclude
    - 새로운 비즈니스 로직 추가
    - 프론트 전체 UI 고도화
    - Google OAuth2를 기본 데모 로그인 흐름으로 포함
    - 관리자 화면 데모
    - 환불 승인 / 거절 / 처리 화면
    - 운영 PG 환불 검증
    - 운영 PG 정산 / 운영 결제 취소 / 운영 환불 검증
    - 동시성 데모 화면
    - 실제 금전 거래가 발생하는 KakaoPay 운영 결제
    - 운영급 WAF / CloudFront Function / Lambda@Edge
    - 고급 캐시 최적화
    - 무중단 배포
    - 운영 모니터링 고도화
    - EC2 origin 완전 비공개화
    - `/actuator/**` public demo endpoint 노출
    - S3 파일 업로드 API
    - presigned URL 기반 업로드
    - 이미지 관리 API
    - 이미지 리사이징 / 썸네일 변환 서버 구현
    - 360권 각각의 고유 표지 이미지 제작
    - 실제 도서 표지 이미지 수집 / 외부 이미지 크롤링
    - 운영급 이미지 CDN 최적화
    - frontend production build output을 기다리는 것
    - 실제 frontend UI full smoke를 S30 완료 조건으로 삼는 것
    - frontend 전체 UI 구현
    - frontend source code 전체를 S3에 업로드
    - `src/`, `node_modules/`, `.env`, 개발용 설정 파일을 S3에 업로드
    - frontend CI/CD 자동 배포
    - frontend build pipeline 고도화
    - 실제 frontend 화면 미완성을 이유로 CloudFront / S3 / API routing 검증을 미루는 것

- Fixed Policy
    - 공개 데모 기본 인증 흐름은 이메일 회원가입 / 이메일 인증 / 이메일 로그인으로 둔다.
    - Google OAuth2는 구현된 보조 인증 기능으로 유지하되, S30 기본 smoke에는 포함하지 않는다.
    - 이메일 인증코드 표시 기능은 demo/dev convenience로만 사용하며, 운영 인증 정책으로 설명하지 않는다.
    - 프론트는 EC2 public URL을 직접 호출하지 않고 `/api/**` 상대경로로 백엔드 API를 호출한다.
    - CloudFront는 `/` 요청을 프론트 정적 파일로, `/api/**` 요청을 EC2 backend로 라우팅한다.
    - S3 사용은 S30에서 demo static asset 제공으로만 제한한다.
    - S30에서는 애플리케이션의 파일 업로드 / files 도메인 기능을 열지 않는다.
    - book thumbnail은 준비된 placeholder PNG를 사용한다.
    - 360권 전체에 고유 이미지를 만들지 않고, 같은 카테고리 도서는 같은 thumbnail을 사용한다.
    - thumbnail asset은 CloudFront URL 기준으로 접근 가능해야 한다.
    - catalog response의 `thumbnail_url`은 CloudFront를 통해 접근 가능한 URL을 가리켜야 한다.
    - `/api/**` 응답은 정적 리소스처럼 캐시하지 않는다.
    - `Authorization: Bearer {accessToken}` header가 EC2 backend까지 전달되어야 한다.
    - Refresh token은 현재 백엔드 방식에 맞춰 request body 기반으로 유지한다.
    - Cookie credential 기반 CORS로 전환하지 않는다.
    - Public health check는 `/api/health`를 기준으로 한다.
    - `/actuator/**`는 public demo endpoint로 열지 않는다.
    - 공개 데모에서는 실제 금전 거래가 발생하지 않아야 한다.
    - KakaoPay test 결제 ready / approve / callback 흐름은 S30 demo smoke의 우선 목표로 둔다.
    - KakaoPay test/dev credential은 demo 환경에 주입할 수 있지만, 운영 결제용 KakaoPay secret은 공개 데모 환경에 주입하지 않는다.
    - KakaoPay test 결제 환경이 불안정하거나 외부 provider 상태에 의존해 데모가 깨질 경우, local/mock payment flow를 fallback으로 사용할 수 있다.
    - 주문 취소는 사용자가 직접 수행하는 메인 데모 흐름으로 포함한다.
    - 환불은 사용자 환불 요청 생성까지만 공개 데모에 포함한다.
    - 환불 승인 / 거절 / 처리 및 운영 PG 환불 검증은 관리자/운영 영역으로 제외한다.
    - S30은 CloudFront 데모 연동과 기존 사용자-facing 흐름 공개만 다루며, 기존 S26~S29의 배포 / 재현 / 환경 / 성능 근거를 대체하지 않는다.
    - S30의 frontend entrypoint는 실제 frontend production build output이 아니라 placeholder `index.html`을 기준으로 진행한다.
    - placeholder `index.html`은 CloudFront / S3 entrypoint 검증용 정적 안내 페이지이며, frontend 기능 구현 완료로 간주하지 않는다.
    - S30 결과를 “실제 frontend UI demo 완료”로 표현하지 않는다.
    - S30의 최소 완료 기준은 CloudFront HTTPS entrypoint, S3 static origin, thumbnail static asset, `/api/**` EC2 routing, Authorization / query string / cache policy, API smoke 확인이다.
    - frontend 팀원은 S30 이후 production build output의 내용물을 같은 S3 bucket root에 업로드해 placeholder를 실제 frontend 화면으로 교체한다.
    - frontend upload는 source code 업로드가 아니라 production build output 업로드를 의미한다.
    - frontend 팀원에게 넘길 권한 안내는 S3 static object upload와 CloudFront invalidation에 한정한다.
    - frontend 팀원은 EC2, RDS, backend env, actuator, DB, backend secret을 다루지 않는다.

- Verify
    - CloudFront HTTPS Demo URL 접속 시 placeholder `index.html`이 열린다.
    - CloudFront URL로 `book-thumbnails/backend.png` 같은 thumbnail asset에 접근 가능하다.
    - CloudFront URL의 `/api/health` 접근이 성공한다.
    - CloudFront URL의 catalog 목록 API 접근이 성공한다.
    - CloudFront URL의 catalog 검색 API 접근이 성공한다.
    - CloudFront URL의 catalog 정렬 query string이 backend까지 전달된다.
    - catalog 목록 / 상세 응답의 `thumbnail_url`이 실제 접근 가능한 CloudFront thumbnail URL을 가리킨다.
    - `/api/**` behavior에서 `Authorization` header 전달 설정이 확인되어 있다.
    - `/api/**` behavior에서 query string 전달 설정이 확인되어 있다.
    - `/api/**` behavior에서 API cache disabled 설정이 확인되어 있다.
    - `/api/**` 요청이 CloudFront cache에 의해 잘못 재사용되지 않는다.
    - `/actuator/**`가 public demo 경로로 노출되지 않는다.
    - frontend 팀원에게 전달할 upload handoff guide가 정리되어 있다.
    - frontend 팀원에게 S3 upload / CloudFront invalidation 권한을 넘기는 방법이 정리되어 있다.
    - frontend 팀원에게 전달할 현재 상태 / 업로드 방식 / 확인 URL 안내 문구가 정리되어 있다.
    - S31 README에 반영할 CloudFront Demo URL, thumbnail static asset, API routing policy, frontend placeholder limitation, frontend handoff policy 값이 정리되어 있다.

---

### S31 — README / Portfolio Finalization

- Related
    - S24
    - S26
    - S27
    - S28
    - S29
    - S30

- Goal
    - 프로젝트 실행 / 정책 / 검증 포인트 / 데모 접근 방법 / 성능 근거를 README와 지원용 포트폴리오 문구로 최종 정리한다.

- Include
    - 프로젝트 개요
    - 로컬 실행 방법
    - Docker Compose 실행 방법
    - AWS 배포 확인 방법
    - CloudFront Demo URL / Demo Account / Demo flows / Demo limitations
    - CI 상태
    - profile / env 설정 방법
    - catalog data provision policy
    - Query / Index Audit 결과 요약
    - 대표 조회 API 성능 / EXPLAIN 근거 요약
    - 핵심 비즈니스 흐름
    - 주요 설계 결정 요약
    - 트레이드오프 / 리스크
    - Core / Post-Core / Reserved 범위
    - health / logging / metrics 확인 방법
    - 지원용 프로젝트 요약 문구

- Exclude
    - 초안 API spec 복붙
    - 모든 Decision Log 전문 나열
    - 장황한 설계 원문 복붙
    - 과한 자기소개식 포장
    - 실제 secret 값
    - 새로운 기능 구현
    - README 작성을 이유로 한 코드 범위 확장

- Fixed Policy
    - README는 포장 문서가 아니라 실행 / 방어 문서다.
    - 현재 active scope 기준으로만 작성한다.
    - 실제 실행 가능한 경로와 확인 가능한 검증 방법만 적는다.
    - 성능 수치는 실제 측정한 값만 적는다.
    - CloudFront Demo 정보는 S30에서 확인한 실제 값 기준으로 적는다.
    - Decision Log는 핵심 결정만 요약하고 전문을 나열하지 않는다.
    - Demo limitation에는 Google OAuth2 기본 데모 제외, 관리자 화면 제외, 환불 승인/거절/처리 제외, 운영 PG 환불/정산 제외, 동시성 테스트 화면 제외, actuator 공개 화면 제외를 명시한다.

- Verify
    - README만 보고 local 실행 또는 Docker 실행이 가능하다.
    - README만 보고 health / logging / metrics 확인 방법을 이해할 수 있다.
    - README에 Demo URL / Demo Account / Demo flows / Demo limitations가 반영되어 있다.
    - README에 Query / Index Audit 결과와 성능 근거가 과장 없이 반영되어 있다.
    - README와 실제 실행 방법이 충돌하지 않는다.
    - 지원용 프로젝트 요약 문구가 정리되어 있다.

---

### S32 — Final Freeze

- Related
    - S24
    - S26
    - S27
    - S28
    - S29
    - S30
    - S31

- Goal
    - 현재 구현 라인을 최종 점검하고 범위를 고정한다.
    - 새 기능 추가 없이 CI / 배포 / Docker / 데모 / README / secret / docs-code 일치 여부를 확인한다.
    - Core Implementation Line을 동결한다.

- Include
    - CI green 확인
    - local 또는 Docker 실행 경로 확인
    - EC2 배포 health 확인
    - CloudFront demo smoke 확인
    - README와 실제 실행 방법 일치 확인
    - 민감정보 노출 점검
    - `.env`, pem, secret 파일 미커밋 확인
    - docs / code 범위 일치 확인
    - Core Implementation Line 동결

- Exclude
    - 새 기능 추가
    - 미세 polish 반복
    - 성능 튜닝 추가 작업
    - Post-Core 확장 선구현
    - README 재작성
    - CloudFront 구조 고도화
    - 운영급 도메인 / HTTPS 고도화
    - CD
    - APM / tracing / dashboard

- Fixed Policy
    - S32 이후 Core Line 범위는 더 넓히지 않는다.
    - 이후 변경은 Post-Core 또는 Reserved 재편 여부를 먼저 판단한다.
    - S32는 기능 구현이 아니라 최종 동결 구간이다.
    - blocker가 아닌 polish는 열지 않는다.

- Verify
    - CI green
    - `/api/health` 200
    - Docker 또는 local 재현 경로 확인
    - CloudFront demo smoke 성공
    - README와 실제 실행 방법 일치
    - key / token / `.env` / pem 노출 0
    - docs와 code의 큰 불일치 없음
    - 현재 범위와 Reserved / Post-Core 범위가 충돌하지 않음

---

## 3. Post-Core Extension Line

### S33 — 동시성 안정화

- Related
    - S22
    - S23
- Goal
    - 동시성 테스트의 flaky 요소를 줄이고 반복 안정성을 높인다.
- Include
    - 반복 실행 안정화
    - 경합 / 타임아웃 추적 로그
    - 원인 확인 가능성 확보
- Exclude
    - 새로운 도메인 기능
    - 성능 최적화 욕심
- Fixed Policy
    - 이 슬라이스는 기능 추가가 아니라 안정화 슬라이스다.
- Verify
    - 동시성 테스트 5회 이상 안정 통과

---

### S34 — Shipment 최소

- Related
    - S14
    - S21
- Goal
    - 주문당 shipment 1건 생성과 최소 배송 상태 조회만 붙인다.
- Include
    - shipment 생성
    - 주문당 1건
    - `carrier / tracking_no` 필수
    - 최소 조회
    - 최소 상태 관리
- Exclude
    - 환불 / return 물류 연계
    - shipment 상태전이 강화
    - 운영 UI 확장
- Fixed Policy
    - `Order.status=PAID`인 주문만 shipment 생성 가능
    - 동일 주문 2건 생성 금지
    - 상태는 `READY / SHIPPED / DELIVERED / RETURNED` 테이블을 쓰되, 현재 슬라이스에서는 최소 흐름만 다룬다.
    - `RETURN` inventory reason과 자동 연동하지 않는다.
- Verify
    - shipment 생성 1회
    - 동일 주문 2건 생성 차단 1회
    - 최소 조회 1회

---

### S35 — Admin 조회 최소

- Related
    - S03
    - S14
    - S18
    - S20
    - S34
- Goal
    - 최소한의 관리자 조회 기능만 붙인다.
- Include
    - Admin 주문 조회
    - Admin 결제 조회
    - Admin 환불 조회 또는 동등 최소 세트
    - 권한 차단
- Exclude
    - Admin 운영 변경 기능
    - AdminLog
    - 광범위한 백오피스
- Fixed Policy
    - USER 접근은 403
    - ADMIN 전용 최소 조회 세트로 끝낸다.
    - local/dev ADMIN은 SQL / seed로 준비한다.
- Verify
    - USER 403
    - ADMIN 200
    - 최소 리스트 / 상세 1회 확인

---

### S36 — 회귀 / 릴리즈 v0.2

- Related
    - S33
    - S34
    - S35
- Goal
    - Post-Core까지 포함한 최소 회귀와 릴리즈 점검을 한다.
- Include
    - 핵심 성공 / 실패 시나리오 재검증
    - 릴리즈 노트 작성
    - Post-Core 반영 상태 확인
- Exclude
    - 새로운 기능 추가
    - Reserved 기능 선구현
- Fixed Policy
    - 이 슬라이스는 검증 / 릴리즈 마감 슬라이스다.
- Verify
    - 배포 환경에서 성공 1 / 실패 1 재현
    - 릴리즈 노트 작성 완료
