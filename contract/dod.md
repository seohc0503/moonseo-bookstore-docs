# DoD (Definition of Done) v2

## 🔸 Phase 3 — DoD (Day 28 ~ 54)

### S01 / Day 28 — Project Init

- 로컬에서 앱 기동 성공(에러 없이) + 간단 health/ping 1개 200 OK
- **루트 패키지 `com.moonseo` 아래 패키지 폴더만 최소 생성 완료**
    - `config/common/security/enums/dto/api/application/domain/infra`
- **`resources/db/migration` 폴더 생성 완료**
- **필수 클래스 최소 3개 생성**
    - `HealthController`(또는 동등), `ErrorCode`, `GlobalExceptionHandler`
- DB 연결 성공 로그 확인
- Flyway **V1~V4가 순서대로 1회 적용**(재기동 / 재실행 시 재적용 / 중복적용 안됨)
- 스키마 / 테이블이 문서 기준으로 생성됨
    - (핵심: orders / payments / refunds / refund_items / shipments / inventory_ledger / files 등 존재)
- **Gradle refresh 후 build 1회 성공(테스트 없이 build만이라도 OK)**

Verify

- `GET /api/health/ping` 200
- `flyway_schema_history`에 V1~V4 존재 + 중복 없음
- `./gradlew clean build` 1회 성공

### S02 / Day 29 — 공통 규약(에러 / 예외)

- `ErrorCode`(enum) + `GlobalExceptionHandler` 적용
- 공통 응답 포맷 `{ code, message, details }` 확정
- 대표 케이스 3개가 실제로 떨어짐
    - VALIDATION_ERROR(400) 1개
    - NOT_FOUND(404) 1개
    - CONFLICT 또는 STATE_INVALID(409) 1개
- Postman에서 응답 스키마가 항상 동일(필드 누락 없음)
- **Validation 실패 시 details에 “어떤 필드가 왜 실패했는지” 최소 힌트가 남음(완전 빈 details 금지)**

Verify

- 400/404/409 각각 1회 재현 + 응답 스키마 동일
- details 비는 케이스 0

### S03 / Day 30 — Security 골격(JWT + 권한 경계)

- JWT 인증 필터/Provider(혹은 동등 구현) 동작 확인
- 인증 필요 엔드포인트에서 토큰 없으면 401, 권한 부족이면 403 분리 확인
- `/api/admin/**` 경계가 확실히 걸림(일반 유저 토큰으로 접근 불가)
- 최소 2개 API로 확인(일반 API 1개, admin API 1개)
- **“타인 리소스 접근”은 403(FORBIDDEN)로 고정** (선택지 제거)

Verify

- 토큰 없음 → 401
- USER 토큰 → `/api/admin/**` 403
- ADMIN 토큰(로컬 준비) → `/api/admin/**` 200

### S04 / Day 31 — 이메일 인증(send / confirm) + 가입 선행

- DB: Flyway V5로 `email_verifications` 추가(V5__email_verifications.sql)
- `/auth/email-verifications/send`, `/auth/email-verifications/confirm` 동작
- 만료 토큰/코드 오류 시 실패 응답이 명확(VALIDATION/STATE_INVALID 중 1개로 통일)
- confirm 성공 후 used_at 남고, 상태 전이는 1회로 종료(재confirm은 idempotent 200으로 고정, 상태 변화 없음)
- confirm 없이 signup 시도하면 **막힘(필수 선행 흐름)**
- **이메일 인증 흐름에서 “동일 요청 반복(재발송/재확인)”이 와도 상태가 깨지지 않음(재발송은 허용/차단 중 1개로 정책 고정)**

Verify

- send 1회 → confirm 성공 1회 → 재confirm 성공 1회(used,  idempotent)
- 만료 토큰(또는 잘못된 코드) 실패 1회

---

### S05 / Day 32 — Auth(RTR + revoke 포함) + Role 저장(MVP)

- signup/login/refresh/logout 흐름이 **시나리오로 완주**
- Refresh Token Rotation 동작: refresh 2번 재사용 시 **두 번째는 실패**
- logout 이후 refresh로 재발급 시도하면 실패(=revoke 적용)
- 토큰 발급/갱신/폐기 시 DB(예: refresh_tokens) 상태가 기대대로 변함
- **로컬 실행에서 시크릿/환경변수 누락 시 “조용히 통과”하지 않고 기동/동작이 명확히 실패(설정 누락을 숨기지 않음)**

**치명 누락 방지(필수)**

- Signup은 이메일 인증 완료(EmailVerification.used_at 존재) 선행
    - confirm(used_at) 없이 signup 시도하면 409(STATE_INVALID)로 차단(필수 선행 흐름 고정)

**Role 저장(단일 컬럼, MVP 고정)**

- DB: Flyway V6로 `users.role VARCHAR(20) NOT NULL DEFAULT 'USER'` 추가 (**V1~V4 수정 금지**)
- 앱: `UserRole { USER, ADMIN }` code-only enum으로만 제한(DB에는 문자열 저장)
- Signup: 신규 유저는 `role='USER'`로 저장
- Login/Refresh: AccessToken 발급 시 `roles=[user.role]` claim 포함
- DTO/응답: role을 공개 응답에 굳이 포함하지 않음(내부 권한 판정용)

**권한 경계/차단 재검증(필수)**

- 토큰 없음 → 보호 API 401(AUTH_REQUIRED)
- USER 토큰 → `/api/admin/**` 403(FORBIDDEN)
- ADMIN 토큰 → `/api/admin/**` 200
- 소유 위반(타인 접근) → 403 고정

로컬에서 ADMIN 유저 준비(택1)

- A: 로컬 DB에서 1회 SQL로 승격
    - `UPDATE users SET role='ADMIN' WHERE email='내메일';`

**[추가(가성비 리팩토링) — EmailSender 포트 분리]**

- 목표: 이메일 인증 “발송(I/O)”을 서비스에서 분리해서 교체 가능하게 만들기(실메일 구현은 안 함).
- 보안: 인증코드(debugCode)는 API 응답으로 절대 노출하지 않는다.
- 환경 분리(필수):
    - local 프로필에서만 코드 로그 출력(LogEmailSender)
    - local이 아닌 환경에서는 코드 로그 금지(NoopEmailSender 또는 code 미포함 로그)
- 구현 범위(최소):
    1. EmailSender 인터페이스 추가 (infra/email)
    2. LogEmailSender @Profile("local") (코드 포함 로그)
    3. NoopEmailSender @Profile("!local") (코드 미포함)
    4. EmailVerificationService: “직접 [log.info](http://log.info/)(code=…)” 제거하고 emailSender.send(...) 호출로 변경
- 검증:
    - S04 send/confirm 흐름은 동작 동일(기능 변경 없음)
    - 기존 테스트(S04) 전부 통과 + S05 auth 테스트/시나리오에 영향 없음
- Git: S05 첫 커밋 체크포인트에 반드시 포함 ("S05: email-sender port")

**Verify**

- confirm 없이 signup 실패 1회(409 STATE_INVALID)
- RTR: refresh 2회 재사용 2번째 실패
- logout 후 refresh 실패
- ADMIN 토큰 발급 후 admin API 200

---

### S06 / Day 33 — Google OAuth2 Login (소셜 전용 로그인, MVP)

- 구글 로그인 성공 → 우리 서비스 JWT(Access/Refresh) 발급까지 완주
- 소셜 전용 로그인 고정: 소셜 가입 계정은 email/password 로그인 불가(명확히 실패)
- 소셜 매핑 테이블(이미 설계된 social login 테이블)로 user 연결을 유지
- provider='GOOGLE'
- provider_user_id(google sub) UNIQUE
- user_id FK
- 최초 소셜 로그인: user 생성 + 소셜 매핑 row 생성 + JWT 발급
- 재로그인: 소셜 매핑으로 user 찾고 JWT 재발급(중복 생성 금지)
- 이메일 충돌 정책(MVP, 고정):
    - 동일 email의 일반 가입 계정이 이미 있으면 소셜 로그인은 409(STATE_INVALID)로 차단(계정 연결/링킹은 Out of Scope)
- 추가 profile completion 단계 없이 callback 성공 시 즉시 user 생성 + 소셜 매핑 row 생성 + JWT 발급

**Verify**

- 최초 소셜 로그인 1회 성공(user + 매핑 row + JWT)
- 재로그인 1회 성공(중복 생성 없음)
- 일반계정 email 충돌 케이스 1회 409 실패

### S07 / Day 34 — User/Profile

- 내 정보 조회(본인만) 200 OK
- 내 정보 수정 200 OK(업데이트 가능한 필드만)
- users.phone은 선택값(optional)으로 조회/수정 가능
- 타인 id로 수정 시도 시 403으로 차단(고정)

**Verify**

- 본인 조회/수정 각 1회 성공
- phone=null 상태 조회 1회 성공
- 타인 리소스 시도 1회 403

### S08 / Day 35 — Address(기본배송지 1개 + 스냅샷 원칙)

- 주소 CRUD(최소 create/list/delete 또는 create/list/update)
- 기본배송지 토글 시 **항상 1개만 기본** 유지(0개/2개 안됨)
- 주문에서 주소 스냅샷은 “서버가 addressId로 채운다” 원칙 유지(클라 스냅샷 무시)
- 대표 케이스 2개 검증: 기본배송지 변경, 주소 삭제 시 기본배송지 유지
- 주소 생성/수정 시 recipient / phone / zip / addr1 는 필수

**Verify**

- 기본배송지 2개 시도 시 제약/서비스 정책으로 1개만 유지
- 주문 생성 시 receiver/addr 스냅샷이 서버 채움으로 들어감
- phone 누락 주소 생성 실패 1회

### S09 / Day 36 — Catalog(list / detail + paging / sort)

- Book 리스트 API: 페이징 파라미터 적용(페이지/사이즈) + 응답 구조 정상
- Book 상세 API: 존재/미존재(404) 정상
- Category 최소 1개 조회 가능
- book_status(ON_SALE/HIDDEN 등) 반영 규칙이 최소 수준으로라도 적용(숨김 제외 등)

**Verify**

- list 200 + paging 동작 1회
- detail 200/404 각 1회

### S10 / Day 37 — Google Books Import (MVP)

- Google Books API 연동(실제 호출)로 import 1개 구현(ADMIN 전용)
- import API 입력은 1개로 고정(택1)
- ISBN(권장) 또는 Google volumeId
- 응답 매핑으로 Book 1건 생성 후 Catalog(list/detail)에서 확인 가능
- 중복 방지 기준 1개 고정(택1)
- isbn13 UNIQUE 또는 (ext_source, ext_id) UNIQUE
- 중복 import 정책 고정(택1)
- 409(STATE_INVALID/CONFLICT)로 차단 또는 기존 데이터 반환

**Verify**

- import 성공 1회 → Catalog에서 확인 1회
- 동일 식별자 재import 1회 → 중복 정책대로 동작 확인
- USER 토큰으로 import 호출 1회 → 403 실패

### S11 / Day 38 — Search 최소(키워드+카테고리)

- 검색 API 1개 동작(키워드 or 카테고리 조건)
- 조건 2개 조합 시도 시 동작(키워드+카테고리)
- QueryDSL 없이 if 조합이어도 OK(Phase4에서 개선)
- 테스트 데이터 최소 5권 기준으로 “검색 결과가 기대대로 달라짐” 확인

**Verify**

- 조건 1개/2개 조합 각각 결과 변화 확인

### S12 / Day 39 — Cart(+price_snapshot)

- cart add/update/delete 동작
- 동일 book add 시 “새 행 생성”이 아니라 정책대로 처리(수량 증가 등)
- cart_items 유니크 충돌이 나면 CONFLICT로 떨어짐(또는 서비스에서 흡수)
- price_snapshot이 저장되고 응답/조회로 확인 가능

**Verify**

- 동일 book 2회 add → 수량 정책대로 변화
- price_snapshot 조회로 확인

### S13 / Day 40 — Order 생성(PLACED) + 스냅샷

- 주문 생성 API 201/200 OK(PLACED)
- OrderItem에 **title/unit_price/subtotal 등 스냅샷 저장**
- 주문 금액 계산이 서버 계산으로 일관(클라 신뢰 X)
- 주문 생성 시 order_items가 같이 저장(연관관계/영속성 전이 문제 없음)
- **주문 생성 트랜잭션 경계가 명확**
    - “Order + OrderItems + 금액 확정 + 수령/주소 스냅샷”이 원자적으로 끝남
- **PLACED 단계에서 재고 차감(InventoryLedger ORDER) 금지**
- 단, “재고 부족 상태에서 주문 생성”은 409로 명시 차단

**Verify**

- `orders.pay_amount` 생성 컬럼 결과가 기대값(=items_amount+shipping_fee-discount_amount)
- `order_items` snapshot 필드가 books 변경과 무관하게 고정됨

### S14 / Day 41 — 재고 차감 모듈(ledger ORDER) + 음수 방지

- “결제 SUCCESS 처리 트랜잭션”에서 호출될 재고 차감 로직 구현
    - InventoryLedger(ORDER, -qty) 기록
- 재고 부족 시 실패 + ledger 롤백(중간 상태 없음)
- 최종 재고가 음수가 되지 않음(불변식)
- 실패 케이스에서 “고아 데이터(ledger 일부만 남음)” 없음

**Verify**

- 재고 부족 케이스 1회 실패(409) + ledger 변화 없음
- 성공 케이스 1회 + ledger ORDER 기록 확인

### S15 / Day 42 — KakaoPay ready

- ready 요청 성공(외부 통신 OK)
- ready 응답(redirect url, tid 등) 저장 + Payment row 생성
- 외부 실패 시 PAYMENT_ERROR로 매핑되어 일관된 에러 응답
- 로그/DB로 ready 시도 기록이 남음(추적 가능)

**Verify**

- `payments.transaction_id`(tid) 저장 확인
- 실패 시 PAYMENT_ERROR 응답 확인 1회

### S16 / Day 43 — KakaoPay approve + PAID 전이(재고 결속 포함)

- approve 성공 시 payments.status SUCCESS / paid_at 저장
- 주문 상태 PLACED → PAID 전이(문서 기준)
- **결제 SUCCESS 처리 트랜잭션 내에서 반드시 함께 수행**
    - Payment.status=SUCCESS
    - Order.status=PAID
    - InventoryLedger ORDER(-qty)
- approve 중복 호출(같은 거래) 시 데이터가 깨지지 않음(멱등/차단 중 1개로 정책 고정)
- “approve 성공 + 내부 상태 반영 실패” 같은 부분 성공 금지

**Verify**

- approve 성공 1회 후: Payment SUCCESS + Order PAID + ledger ORDER가 모두 존재
- approve 중복 1회 호출 시 데이터 불변

### S17 / Day 44 — Webhook 수신(raw_payload + 기본 검증)

- 웹훅 엔드포인트 수신 200 OK(기본 ack)
- raw_payload(JSON)가 DB에 저장됨(추적 목적)
- 웹훅이 approve보다 먼저/나중에 와도 “기록은 남는다”
- **SoT(진실)는 DB Payment.status로 고정**
    - approve/webhook 중 먼저 도착한 이벤트가 SUCCESS를 만들 수 있음
    - 이후 이벤트는 txid로 멱등 처리(중복 반영 금지)

**Verify**

- webhook 1회 수신 → raw_payload 저장 확인
- txid 중복 수신 시 멱등 동작 확인

### S18 / Day 45 — 멱등성 고정(transaction_id UNIQUE 등)

- 동일 transaction_id로 approve/webhook가 2번 와도 결과가 변하지 않음
- 충돌 시 IDEMPOTENCY_CONFLICT(또는 CONFLICT)로 일관 응답
- DB UNIQUE로도 방어(transaction_id UNIQUE)
- Postman으로 “같은 요청 2번” 테스트 통과(한 번은 성공, 한 번은 안전 실패/무시)
- 멱등 요청 응답 정책 고정(409 실패 or 200 동일 결과 중 1개 선택)

**Verify**

- 동일 txid 2회 요청: 상태/금액/ledger 불변 확인

### S19 / Day 46 — Mid 통합 점검(회귀)

- “가입→로그인→카트→주문→ready→approve→웹훅” 시나리오 1개 완주
- 실패 시나리오 1개 완주(재고부족/결제실패/중복approve 중 택1)
- 에러 응답 포맷이 시나리오 전체에서 일관
- Postman 시나리오가 순서대로 실행하면 재현되는 수준으로 정리

**Verify**

- 성공 1 / 실패 1 시나리오가 “다음날에도” 동일하게 재현됨

### S20 / Day 47 — S3 업로드 1개 + files 저장

- S3 버킷 생성 + 업로드 권한(IAM) 최소권한 구성
- 업로드 API 1개로 실제 S3에 객체 생성 확인
- files 테이블에 메타(경로/URL, checksum 등 최소) 저장
- 업로드 실패(권한/사이즈 등) 케이스 1개는 에러로 잘 떨어짐
- S3 키/버킷/리전 설정이 환경변수로 분리되어 있고, 키 누락 시 실패가 명확

**Verify**

- S3 업로드 성공 1회 + files row 생성 확인
- 키 누락/권한 실패 1회 재현

### S21 / Day 48 — Shipment 최소(READY + tracking 포함)

- 주문당 shipment 1개 생성(READY)
- DDL 기준: carrier/tracking_no NOT NULL → 생성 시점에 둘 다 입력
- 주문 조회에서 shipment가 연결되어 확인됨
- 주문당 shipment 2개 생성 시도 시 제약(UNIQUE order_id)로 막힘
- 불허 상태전이 1개는 실제로 차단 확인(STATE_INVALID)

**Verify**

- shipment 생성 시 carrier/tracking_no 저장 확인
- 동일 주문 2번째 생성 시 DB/서비스에서 차단 확인

### S22 / Day 49 — Admin 조회 최소(운영 관점)

- Admin 주문 리스트/상세 조회 1세트
- Admin 결제 조회(또는 주문 상세에 결제 포함) 확인
- Admin 배송 조회(또는 주문 상세에 배송 포함) 확인
- 권한 체크: 일반 유저 토큰으로 접근 불가(403)
- Admin API는 최소 1개 이상 “페이징” 또는 “기간 조건” 중 하나 적용

**Verify**

- USER 토큰 접근 403, ADMIN 토큰 200
- 페이징/기간 조건 1개 동작 확인

### S23 / Day 50 — 위시리스트 최소

- add/remove/list 동작
- (user_id, book_id) 유니크 유지
- 타인 위시리스트 조작 불가(권한)
- 응답/조회가 단순하고 안정적

**Verify**

- 동일 book 2회 add 시 유니크 정책 동작 확인

### S24 / Day 51 — 리뷰 최소(구매자 + 1인1회 + 삭제)

- 구매자만 작성 가능(구매 이력 검증)
- (user_id, book_id) 1인1회 유니크 유지
- list(책 기준) 최소 1개 가능
- delete 가능(하드삭제) — 작성자(본인) 삭제만 이번 슬라이스 범위로 고정
- 관리자 삭제는 가능하되 **AdminLog 필수**라서 S42(AdminLog AOP 마감)에서 같이 구현(이번 슬라이스에서는 Out of Scope)
- 리뷰 작성 권한 체크 기준(PAID 이상 등) 코드/문서에서 1개로 고정

**Verify**

- 미구매자 작성 실패 1회
- 구매자 작성 성공 1회
- 작성자 본인 리뷰 삭제 성공 1회

### S25 / Day 52 — AWS 인프라(RDS / EC2 기본)

- RDS 생성 + 보안그룹(EC2에서 접근 가능)
- EC2 생성 + SSH 접속 성공
- 애플리케이션이 RDS에 연결 가능한 환경변수/설정 준비
- IAM 권한 최소화
- EC2에서 DB 접속 테스트 1회로 통신 증명

**Verify**

- EC2 → RDS 접속 1회 성공

### S26 / Day 53 — 시나리오 테스트(+S3 포함)

- 외부에서 API 접근 가능한 상태에서 시나리오 1개 완주
- S3 업로드까지 포함한 시나리오 1개 완주
- 최소 실패 시나리오 1개도 외부 환경에서 재현
- prod 환경에서 “로컬 DB가 아니라 RDS로 붙어 있음” 증명

**Verify**

- baseUrl=배포 주소로 성공/실패 1개씩 재현

### S27 / Day 54 — 배포(v0.1)

- EC2에서 앱 기동 성공(재기동 후에도 유지)
- RDS 연결 성공(로컬 DB가 아님)
- S3 업로드가 배포 환경에서도 동작
- 배포 환경에서 에러 발생 시 추적 루틴 1개 고정

**Verify**

- 재기동 후에도 health 200
- RDS endpoint 사용 로그/설정 확인 1회

---

## 🔸 Phase 4 — DoD (Day 55 ~ 70)

### S28 / Day 55 — Refund 골격(REQUESTED + refund_items)

- 환불 요청 생성 API 동작(REQUESTED)
- refund_items가 order_item 단위로 연결됨(부분환불 구조)
- 환불 요청이 결제(payment)와 연결됨
- 입력값 검증(수량>0, 금액>=0) 최소 적용
- 환불은 반드시 “결제 SUCCESS 기준”으로만 생성 가능

**Verify**

- payment SUCCESS 주문에서만 refund 생성 성공
- payment READY/FAILED면 refund 생성 409

### S29 / Day 56 — Refund 검증(정합성)

- 누적 환불 qty ≤ 주문 qty
- refund.amount == sum(refund_items.amount)
- 총 환불 ≤ 결제 금액
- 중복 요청/중복 아이템 방어(UNIQUE(refund_id, order_item_id))
- “초과 환불 요청” 1개 명확히 실패(STATE_INVALID or CONFLICT)
- 검증 실패 시 어떤 규칙 위반인지 메시지/코드 일관

**Verify**

- 부분/전액/초과 3케이스 재현 가능

### S30 / Day 57 — Refund 확정(COMPLETED / FAILED + ledger)

- 환불 확정 API(또는 admin 확정)로 COMPLETED 전이
- processed_at 저장
- 환불 완료 시 inventory_ledger에 기록(사건에 따라):
    - 출고 전 무효화: VOID(+qty)
    - 출고 이후 반품: RETURN(+qty)
- 중복 확정 호출에도 데이터 깨짐 없음(멱등 또는 차단)
- 환불 확정 성공인데 ledger가 안 남는 “부분 성공” 금지

**Verify**

- COMPLETED 1회 → ledger(VOID 또는 RETURN) 1회 기록 확인
- 중복 확정 1회 요청 시 결과 불변

### S31 / Day 58 — 결제 후 취소 정책 고정

- CANCELED는 “결제 전 취소”에서만 사용
- 결제 SUCCESS 후 취소는 주문상태 PAID 유지 + Refund로 처리
- 잘못된 전이 요청은 STATE_INVALID로 차단
- 결제 전 취소(PLACED → CANCELED)에서는 재고 변화 없음(ORDER 차감 자체가 성공한 적이 없기 때문)
- 결제 SUCCESS 이후 출고 전 무효화는 Refund COMPLETED + ledger VOID(+qty)로 흔적 남김

**Verify**

- 결제 전 취소 1회: order CANCELED + ledger 변화 없음
- 결제 후 무효화 1회: order PAID 유지 + refund COMPLETED + ledger VOID 확인

### S32 / Day 59 — Shipment 상태전이 강화

- READY→SHIPPED→DELIVERED 전이 구현
- DELIVERED→RETURNED 전이 구현
- 허용되지 않은 전이는 STATE_INVALID
- 배송 상태 변경은 Admin만 가능(권한 고정)
- IN_TRANSIT 상태 금지(4상태 고정)

**Verify**

- 정상 전이 1회(READY→SHIPPED→DELIVERED)
- 불허 전이 1회(예: DELIVERED→READY) 차단

### S33 / Day 60 — Admin 최소 운영(금전 / 재고 / 환불 중심)

- Admin: 환불 조회 + 환불 확정 가능
- Admin: 재고 수기 조정(MANUAL) 1개 API 가능
- AdminLog가 최소 핵심 변경에 남음(환불/재고/배송 중 최소 2개)
- Admin 변경 API는 “요청자/대상/액션”이 추적 가능

**Verify**

- 환불 확정/재고 조정 수행 후 admin_logs 기록 확인

### S34 / Day 61 — 동시성 재현 테스트

- 동시 요청 테스트 코드 존재(ExecutorService 등)
- “재고 차감 구간”은 결제 SUCCESS 처리 트랜잭션(=SUCCESS+PAID+ORDER ledger 결속)으로 정의
- 테스트가 로컬에서 반복 실행 가능
- 테스트가 항상 같은 초기 데이터에서 시작하도록 세팅

**Verify**

- 5회 반복 재현 가능(초기 데이터 리셋 포함)

### S35 / Day 62 — 동시성 해결 적용

- 선택한 1개 방식 적용(비관락/낙관락/Redisson 중 택1)
- 재고 음수/초과판매 없음
- 락 범위 최소화(결제 SUCCESS 처리의 재고 차감 구간)
- 선택 이유 3줄 설명 가능

**Verify**

- 동시성 테스트 5회 연속 통과

### S36 / Day 63 — 동시성 안정화

- flaky 없이 통과(최소 5회)
- 경합/타임아웃 발생 시 로그로 원인 추적 가능
- 성능이 터무니없이 악화되지 않음(주관 OK)

**Verify**

- 5회 반복 안정 통과 + 로그 확인

### S37 / Day 64 — 성능 타겟 선정/측정(전)

- “느린 조회 1개”를 딱 1개 선정
- 측정 기준 고정(쿼리 수 or 응답 시간 중 1개)
- 개선 전 수치를 기록

**Verify**

- 동일 데이터/동일 요청으로 전 수치 기록

### S38 / Day 65 — 성능 개선/측정(후)

- fetch join/entity graph 등 1개로 개선
- 개선 후 수치 기록(전/후 비교 가능)
- 부작용 체크 1개 확인

**Verify**

- 개선 전/후 수치 비교 기록 보존

### S39 / Day 66 — QueryDSL 세팅 + 동적검색

- QueryDSL 빌드/생성 정상
- 동적검색 조건 2~3개 조합 동작
- 조건 늘리기 욕심 금지(DoD)

**Verify**

- 조건 2개 조합 1회 성공

### S40 / Day 67 — sales_stats API 1 (read-only)

- sales_stats VIEW 기반 조회 API 1개
- 결제 SUCCESS/paid_at 기준 합산, 환불 COMPLETED/processed_at 차감 반영(샘플 확인)
- 기간 필터(from/to) 존재
- read-only 보장

**Verify**

- from/to 범위 변경 시 값 변화 확인

### S41 / Day 68 — sales_stats API 2 (선택)

- Top N 또는 카테고리별 등 1개 추가(선택)
- 1~2개로 종료

**Verify**

- limit 적용 확인

### S42 / Day 69 — AdminLog(AOP) 마감

- @RequireRole / @AdminActionLog 흐름 동작
- 돈/재고/배송/환불 변경 중 최소 3개 엔드포인트에 로그 남음
- action enum 저장(name())하여 오타 방지
- entity_type/entity_id 비움 금지

**Verify**

- 3개 엔드포인트 실행 후 admin_logs 3건 이상 확인

### S43 / Day 70 — 회귀/릴리즈(v0.2)

- 결제/웹훅/멱등/환불/재고/배송/동시성/성능이 다 같이 깨지지 않음
- 시나리오 2개(성공 1, 실패 1) 재현 가능
- 배포 환경에서도 핵심 흐름 최소 2개 확인
- 릴리즈 노트에 R1 범위/Backlog 한 줄 포함

**Verify**

- 배포환경에서 성공/실패 1개씩 재현

---

## 🔸 Phase 5 — DoD (Day 71 ~ 79)

### S44 / Day 71 — Docker 재현

- docker-compose로 DB 기동 가능
- 로컬에서 “클론→환경설정→실행” 최소 절차 정리
- 외부 의존(S3/PG) 없이도 최소 기능이 돌아가게 폴백/스킵 정책 정리

**Verify**

- 새 환경에서 “clone → compose up → run” 재현 1회

### S45 / Day 72 — CI(build+test)

- GitHub Actions에서 PR/푸시 시 build+test 동작
- main 초록 유지

**Verify**

- PR 1회로 CI 통과/실패 로그 확인

### S46 / Day 73 — CD 시도 / 안되면 수동배포 절차 고정

- 자동 배포 되면 적용
- 안되면 수동배포 절차로 종료
- 하루 이상 CD 삽질 금지
- 롤백 1줄 포함

**Verify**

- 배포 절차를 “명령어로” 재현 가능

### S47 / Day 74 — 환경/시크릿/로그

- local/dev/prod 환경변수 분리
- 시크릿 레포/로그 노출 없음
- 결제/웹훅 민감정보 마스킹/저장 정책 일관

**Verify**

- prod 값이 로컬에 섞이지 않음 1회 점검

### S48 / Day 75 — HTTPS/도메인(옵션 1일 컷)

- 1일 안에 되면 적용
- 안되면 즉시 중단 + 중단 사유 기록

**Verify**

- 적용 or 중단 기록이 README/릴리즈노트에 남음

### S49 / Day 76 — 안정화

- 재기동/장애 복구 루틴 확보
- 운영 체크리스트 5~10줄 고정

**Verify**

- 프로세스 kill 후 복구 1회 성공

### S50 / Day 77 — 회귀 패키징(Postman)

- Postman 컬렉션 정리
- 성공 1 + 실패 1 재현
- 멱등성/중복 호출 시나리오 1개 포함

**Verify**

- 다음날 그대로 재현 가능

### S51 / Day 78 — README 마감(핵심 포인트 중심)

- “리스크→정책→구현→검증” 흐름이 보이게 작성
- 실행 방법(local + prod) 명시
- Release Scope/Backlog 포함

**Verify**

- README만 보고 최소 실행 가능

### S52 / Day 79 — Final Freeze

- v1.0 태그/릴리즈 노트
- 배포 상태 최종 확인
- 민감정보 노출 0 확인

**Verify**

- 레포/로그/README에 키/토큰 노출 0
