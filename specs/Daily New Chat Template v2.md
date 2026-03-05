# [ MAIN | LOCKED ] v2

```yaml
```
======================================================================

# Moonseo Bookstore Contract Pack

## Tech / Tooling

1. Java 17, Spring Boot 3.x, Gradle(Wrapper).
2. MySQL 8.4 LTS (로컬 Docker), ORM = Spring Data JPA(Hibernate).
3. Flyway V1~V4 적용/재실행 검증(중복/순서 직접 확인).
4. REST(JSON), OpenAPI/Swagger(springdoc-openapi).
5. Test: JUnit5 / Spring Boot Test / MockMvc. Load: k6. CI: GitHub Actions.
6. Dev: IntelliJ / Docker.

## Persistence / Tx (고정)

7. OSIV: OFF 고정 (spring.jpa.open-in-view=false)
8. 조회는 Service Tx 안에서 필요한 데이터 로딩 + DTO 조립까지 끝낸다(컨트롤러에서 LAZY 탐색 금지).
9. 연관관계 기본값은 LAZY. 필요한 로딩은 서비스에서 fetch join/entity graph/batch 등으로 해결.

## Security / Auth

10. Spring Security 사용.
11. JWT Access/Refresh + Refresh Token Rotation(RTR) + logout 시 revoke.
12. 일반 로그인: 이메일/비밀번호. 소셜 로그인: Google OAuth2(소셜 전용 로그인).
13. `/api/admin/**`는 ADMIN만 접근.
14. 401(AUTH_REQUIRED) vs 403(FORBIDDEN) 분리.

    * 리소스 소유 위반(타인 접근) = 403(FORBIDDEN) 고정
    * 리소스 없음 = 404(NOT_FOUND)

## Status Codes (저장 방식 고정)

15. lookup(enum-lookup): UserStatusCode, BookStatusCode, OrderStatusCode, ShipmentStatusCode, InquiryStatusCode.
16. enum-string(app-managed): PaymentStatus, RefundStatus, InventoryReasonCode, ExtSource.
17. AdminAction은 code-only enum(저장은 문자열 action).

## Payment Row 생성 규칙(DDL 기반, 고정)

18. payments.transaction_id NOT NULL + UNIQUE.
19. 따라서 Payment row는 `/payments/ready`에서 PG tid(transaction_id) 확보 후 생성한다.
20. `/orders`는 Order(PLACED) + OrderItem snapshot까지만 담당한다(결제/재고 반영 금지).

## Order / Payment / Refund 핵심 정책

21. OrderStatusCode(lookup): PLACED / PAID / CANCELED

    * Allowed: PLACED→PAID, PLACED→CANCELED(결제 전 취소)
    * Forbidden: PAID→CANCELED, CANCELED→*
    * OrderStatus는 금전/법적 상태만. 물류는 ShipmentStatus로 분리.
    * OrderStatus=PAID & Shipment 없음은 정상(결제완료 대기).

22. PaymentStatus(enum-string): READY / SUCCESS / FAILED / CANCELED

    * Allowed: READY→SUCCESS, READY→FAILED
    * SUCCESS→CANCELED 조건: SUM(refunds.amount where status=COMPLETED) == payment.amount
      (마지막 Refund COMPLETED 트랜잭션 내에서 판정)
    * Forbidden: FAILED→SUCCESS, CANCELED→SUCCESS
    * 동일 transaction_id는 단방향 상태 머신.

23. 결제 재시도 정책

    * Payment FAILED 이후 재시도: Order 유지 + 새 Payment 레코드 생성, 기존 Payment는 FAILED 유지.
    * 주문당 결제 성공은 1건만 허용.
    * success_flag(또는 success_order_id)는 결제 SUCCESS일 때만 값이 세팅되고, READY/FAILED는 NULL.
      DB UNIQUE(order_id, success_flag)로 주문당 SUCCESS 1건만 강제(FAIL 재시도는 여러 Payment 허용).
    * Service는 사전 검증 + 명확한 409 응답 보조.

24. RefundStatus(enum-string): REQUESTED / PROCESSING / COMPLETED / FAILED

    * Allowed: REQUESTED→PROCESSING→COMPLETED, REQUESTED→FAILED, PROCESSING→FAILED
    * Forbidden: COMPLETED→*
    * refund_items.amount는 클라 입력 금지. 서버가 order_items.unit_price × qty로 계산/저장.

25. 부분 환불 정합성(필수 검증, 전부 만족)

    * refund.amount == SUM(refund_items.amount)
    * 각 item: qty>0, order_item_id는 payment.order_id의 order_items 소속
    * 누적 qty: SUM(기존 환불 qty + 신규 qty) ≤ order_item.qty
    * 누적 금액: SUM(완료 환불 금액 + 신규 refund.amount) ≤ payment.amount

## Shipment 정책

26. ShipmentStatusCode(lookup): READY / SHIPPED / DELIVERED / RETURNED

    * Allowed: READY→SHIPPED→DELIVERED, DELIVERED→RETURNED
    * Shipment 최초 생성은 OrderStatus=PAID인 주문만 가능.
    * IN_TRANSIT 사용 안 함(상태 테이블/enum 불일치 방지).

27. DDL 기준(현재): shipments.carrier / shipments.tracking_no NOT NULL

    * 따라서 Shipment 생성 시 carrier+tracking_no 입력을 필수로 한다.
    * “나중에 입력”이 필요하면 별도 migration으로 NULL 허용으로 변경(결정 로그 필요).

28. RETURNED(물류)와 Refund COMPLETED(금전)는 독립.

    * RETURNED는 반품 입고 처리 트랜잭션 내에서 수행.
    * Refund COMPLETED는 이후 별도 금전 이벤트로 처리 가능.

## InventoryLedger 정책

29. InventoryLedger는 MVP에서 항상 OrderItem 기준

    * ref_type='OrderItem' 고정
    * ref_id=order_items.id(존재 필수)

30. InventoryReasonCode(enum-string): ORDER / VOID / RETURN / MANUAL

    * ORDER: 결제 SUCCESS 차감(-)
    * VOID: 결제 SUCCESS 이후, Shipment 생성 이전 주문 무효화 복구(+)
    * RETURN: 반품/환불 완료 복구(+)
    * MANUAL: 관리자 수동 조정(+/-)

31. 재고 반영 타이밍 + 트랜잭션 결속(분리 금지)

    * 결제 SUCCESS 처리 트랜잭션 내에서 반드시 함께:
      Payment.status=SUCCESS + Order.status=PAID + InventoryLedger(ORDER, -qty)
    * 하나라도 실패 시 전체 롤백
    * Forbidden: PLACED 단계 재고 차감, 재고 반영 전 shipment 진행

## Review / AdminLog

32. Review는 작성자/관리자 삭제 가능. Hard delete(복구 불가).
33. 관리자 삭제 시 AdminLog 필수.
34. Hard delete 이후 동일 (user, book) 재작성 허용(UNIQUE는 row 삭제로 해소).

## Integrations

35. KakaoPay(Sandbox) + Webhook, raw_payload 저장.
36. Google Books API 연동(Import).

## Error Policy / 409(STATE/CONSISTENCY)

37. 공통 에러 응답: {code, message, details} (details 비는 케이스 금지).
38. 주요 코드: AUTH_REQUIRED, FORBIDDEN, VALIDATION_ERROR, NOT_FOUND, CONFLICT, STATE_INVALID, PAYMENT_ERROR, IDEMPOTENCY_CONFLICT.
39. 불가능 케이스는 Service에서 명시 검증 후 409:

    * payment SUCCESS인데 order PLACED 유지
    * refund COMPLETED인데 payment READY/FAILED
    * refund.amount ≠ refund_items 합
    * 누적 환불 qty 초과 / 총 환불 금액 > 결제 금액
    * 재고 부족 상태에서 주문 생성
    * 결제 전 출고 진행

## Webhook / SoT(확정 기준, 고정)

40. 진실(SoT)은 DB의 Payment.status.

    * approve/webhook 중 먼저 도착한 이벤트가 SUCCESS를 만들 수 있음.
    * 이후 이벤트는 transaction_id 멱등키로 “상태 재갱신/중복 반영” 금지.
    * 화면/리다이렉트 실패는 진실이 아님(진실은 DB).

## Lombok Style Policy

41. Lombok 사용 OK(기본값=ON). DTO/응답모델/단순 VO는 Lombok으로 보일러플레이트 최소화.
42. getter는 JavaBeans 규칙(getXxx) 형태 선호.
43. record 사용이 권장되는 상황에는 record 활용.
44. 생성자는 가능하면 @RequiredArgsConstructor / @NoArgsConstructor / @AllArgsConstructor로 처리(예외/특수 케이스만 수동).
45. Entity는 @Setter 남용 금지(세터는 정말 필요한 곳에만 제한적으로).

## Test Code Policy

46. Test 코드 작성: BDD 스타일 메서드명(should_기대결과_When_조건) + @DisplayName("상세 설명") + (Given-When-Then)구성

======================================================================

[Slice Index - Moonseo]  *(Plan-based, Phase3~5)*

## Phase 3 — Core 구현 + AWS 최소 도입

S01 프로젝트 초기화 + Flyway V1~V4 + 패키지 골격 + health/ping
S02 공통 에러 규약 고정 (ErrorCode/예외핸들러/응답 {code,message,details})
S03 Security 골격 (JWT + /api/admin/** + 401/403 + 소유위반=403 고정)
S04 이메일 인증 send/confirm (만료/used/재요청 정책)

S05 Auth 완주 (signup/login/refresh/logout + RTR + revoke)
S06 Google OAuth2 Login (소셜 전용 로그인: 구글 로그인 성공 → 우리 JWT 발급 + 매핑 고정)

S07 User/Profile (내 정보 조회/수정 + profile_completed + 소유위반=403 재사용)
S08 Address (CRUD + 기본배송지 정확히 1개 + 주문 주소 스냅샷 원칙)
S09 Catalog (Category/Book list/detail + paging/sort 최소 + 상태/숨김 반영)
S10 Google Books Import (ADMIN import 1개 + 중복방지 기준 1개 고정 + Catalog로 확인)

S11 Search 최소 (키워드 + 카테고리, QueryDSL은 Phase4)
S12 Cart (add/update/delete + 중복담기 정책 + price_snapshot)
S13 Order 생성(PLACED) (Order/OrderItem 저장 + 금액 서버 계산 + 재고 반영 금지)
S14 Inventory 차감 모듈 (ORDER 음수방지 + 성공처리 결속은 S16에서)

S15 KakaoPay ready (연동 + Payment row 생성(tid) + 외부에러→PAYMENT_ERROR)
S16 KakaoPay approve (SUCCESS/paid_at + 주문 PAID + ORDER ledger 결속 + 중복승인 대비)
S17 Webhook 수신 (raw_payload 저장 + 기본검증 + txid 멱등 + SoT=DB Payment.status)
S18 멱등성 고정 (transaction_id UNIQUE + 중복 approve/webhook 방어 + 중복응답 정책)
S19 결제 플로우 회귀/시나리오 완주 (성공1 + 실패1~2 고정)

S20 S3 업로드 최소 1개 (upload API 1개 + files 저장 + IAM 최소권한/키관리)

S21 Shipment 최소 (주문당 1개 READY 생성 + 생성 시 carrier/tracking_no 입력 필수(DDL NOT NULL) + 불허 전이 1개 차단)
S22 Admin 조회 최소 (주문/결제/배송 리스트+상세 + 운영 조건 1개)
S23 Wishlist 최소 (add/remove/list + 유니크 + 권한)
S24 Review 최소 (create/list/delete(작성자 삭제만) + 구매자만 + 1인1회 정책 / 관리자 삭제+AdminLog는 S42에서)

S25 AWS 인프라 (RDS+EC2+IAM + EC2→RDS 통신 증명)
S26 배포 시나리오 (결제+S3 포함 흐름 완주 + RDS 사용 증명)
S27 배포 v0.1 (EC2 기동 유지 + RDS 연결 + S3 env + 장애 추적 루틴 고정)

## Phase 4 — Money/Stock/State 증명

S28 Refund 골격 (refunds/refund_items + REQUESTED, SUCCESS 결제만 허용)
S29 Refund 검증 고정 (qty/금액/총환불≤결제금액/중복방어 + 테스트 3케이스)
S30 Refund 확정 (COMPLETED/FAILED + processed_at + ledger(VOID/RETURN) 반영 + 중복확정 안전)
S31 결제 후 취소 정책 반영 (PAID 유지 + Refund / CANCELED는 결제 전만, CANCEL 용어 금지)
S32 Shipment 상태전이 강화 (READY→SHIPPED→DELIVERED/RETURNED + Admin만 변경, IN_TRANSIT 금지)
S33 Admin 운영 최소 (환불 처리 + 재고 수기조정(MANUAL) + AdminLog 핵심)
S34 동시성 재현 테스트 (결제 SUCCESS 처리의 재고 차감 구간 기준)
S35 동시성 해결 (비관락/낙관락/Redisson 중 1개 선택 적용 + 이유 3줄)
S36 동시성 안정화 (flaky 제거 + 경합 로그/원인 추적)
S37 성능 측정(전) (느린 조회 1개 고정 + 수치 기록)
S38 성능 개선(후) (기법 1개 적용 + 전/후 비교 + 부작용 체크)
S39 QueryDSL 세팅 + 동적검색(조건 2~3개)
S40 sales_stats API 1 (VIEW read-only + 기간 필터)
S41 sales_stats API 2 (Top N 등 1개 선택)
S42 AdminLog(AOP) 마감 (핵심 변경 엔드포인트만, entity_type/entity_id 비움 금지)
S43 회귀/릴리즈 v0.2 (재검증 + 릴리즈노트)

## Phase 5 — 운영 마감

S44 Docker 재현 (docker-compose MySQL + 클론→실행 + 외부의존 폴백/스킵)
S45 CI 필수 (GitHub Actions build(+최소 테스트), 실패 로그 가시성)
S46 CD 시도 (자동배포 or 수동배포+롤백 1줄)
S47 환경/시크릿/로그 (local/dev/prod 분리 + 키 주입 + 마스킹 + 섞임 방지 검증)
S48 HTTPS/도메인(옵션, 1일 컷)
S49 안정화/관측 루틴 (체크리스트 고정)
S50 회귀 패키징 (Postman: 성공1/실패1 + 멱등 1 + 배포 env 포함)
S51 README 마감 (정책/리스크/검증 중심 + Release Scope/Backlog)
S52 Final Freeze (태그/릴리즈노트 + 최종 배포 확인 + 키/토큰 점검)

======================================================================

[Moonseo Build]
Progress: mode=__ | done=__ | now=__ | next=__
오늘 목표:
현재 상태:
질문:
요청: 아래 DoD를 “기본 베이스”로 해서, s__를 어떤 순서/방식으로 진행할지 step-by-step 가이드해줘. DoD는 무조건 지켜야하는 강제성을 띄진 않음. 기본 베이스로 최대한 참고하되, 프로젝트 전체 흐름을 볼 때 DoD의 조건에서 벗어나야하거나 추가/수정/삭제 해야하는 부분이 있다면 반영해도 됨.
---------- DoD ----------

---------- DoD ----------

Git: include=Y | branch=s__
Git 요청: (1) 오늘 branch 확정 (2) 커밋 체크포인트 3~6개+메시지 (3) 각 커밋 체크포인트에 대해, 정확히 어떤 수행을 완료한 직후 커밋하면 되는지 구체적이고 확실하게 설명 (4) 오늘 merge 목표 Y/N

======================================================================

[Mode Guide]
100: Assistant가 완전 동작 슬라이스 제공(최소 코드+흐름 완성)
90 : Assistant가 대부분 제공 + User TODO 1~2개
80 : Assistant가 핵심 제공 + User TODO 3~5개(검증/DTO/Repo 일부)
70 : Assistant가 골격/핵심만 제공 + User가 나머지 상당 부분 작성(난이도 높은 건 가이드)

======================================================================

[Git Plan | 초보 고정 규칙]

* main은 항상 실행 가능 상태 유지(직접 작업 금지)
* 오늘 작업은 Git: branch 값(예: s03)에서만
* 커밋 기준:

  1. “돌아가는 지점” (빌드/기동/health200/Postman1개) 때
  2. 큰 변경 전
  3. 하루 마무리 전(필수)
* 기본 목표: 하루 3커밋(오전/오후/마무리)
* 커밋 메시지: "<now>: step" (예: "S03: jwt", "S03: end")
* 기본: branch는 s{now번호} (now=S03 → s03)
* 절대 커밋 금지: API 키/토큰/비번/시크릿(.env, prod 실값)

======================================================================

[Repo]
GitHub: seohc0503/moonseo-bookstore
Base: main
Work: s__
Scan: full

======================================================================
```
```

### Git PR message 요청

```yaml
```
PR 요청: 오늘 PR Title/Description을 작성해줘. 
아래에 내가 붙여넣는 S01/S02 예시와 톤/길이/구성 맞춰서.

아래는 Git PR 예시(S01, S02)
---------------------------------------------------------

S01: health ping + error base

- GET /api/health/ping 추가 (기동/연결 확인용)
- ErrorCode + GlobalExceptionHandler 최소 골격 추가
- 검증: GET /api/health/ping 200, Flyway validate 로그 확인

---------------------------------------------------------
S02: common error policy + global handler

- ErrorCode enum 확정(HTTP status/code/defaultMessage)
- ApiException 도입 + ErrorCode.exception(...) 팩토리로 throw 통일
- GlobalExceptionHandler 적용: 응답 포맷 {code, message, details} 고정
- Validation details.errors에 field/rejectedValue/reason 포함
- 데모 엔드포인트 추가: /api/_dev/errors/** (400/404/409 검증용)

검증:
- 400: POST /api/_dev/errors/validation
- 404: GET /api/_dev/errors/not-found/999
- 409: POST /api/_dev/errors/state-invalid?current=PAID
---------------------------------------------------------
```
```

### Velog 글 요청

```yaml
```
velog 글 요청: 오늘 velog에 포스트할 글을 작성해줘.
아래에 내가 붙여넣는 Day28/Day29 예시와 톤/길이/구성 맞춰서.
예외적으로 필요한 항목/메뉴가 있으면 넣어도 됨.
verify에 첨부하기 좋은 캡쳐나 자료 있으면 같이 추천해줘.

아래는 Day28/Day29 velog 포스트 예시
---------------------------------------------------------

[Moonseo Bookstore] Day 28: 로컬 실행환경 기준 세팅

### Done

- Docker Compose로 MySQL 8.4 컨테이너 실행(3307 매핑)
- Spring Boot 로컬 실행 + DB 연결 확인
- Flyway V1~V4 적용 상태 확인(`flyway_schema_history` / validate 로그)
- `GET /api/health/ping` 200 확인
- `./gradlew clean build` 성공 확인

### Decision

- 3306 포트 충돌을 피하기 위해 Docker 포트 포워딩으로 `3307:3306`(호스트:컨테이너) 매핑을 고정했고, 접속은 `127.0.0.1:3307`로 통일했다.
- 스키마 변경의 단일 기준은 Flyway 마이그레이션 파일이며, 상태 확인은 앱 시작 시 Flyway 로그 + `flyway_schema_history` 버전으로 한다.

### Lesson

- `3307:3306`은 호스트 3307 포트를 컨테이너 내부의 3306(MySQL 기본 포트)에 매핑한 것이므로, 접속은 `127.0.0.1:3307`로 한다.
- Workbench/IDE는 조회 도구이고, 스키마의 기준은 Flyway 로그 + `flyway_schema_history`(버전)이다.
- Docker로 MySQL 실행환경을 격리해두면 `compose up → 앱 실행`만으로 동일한 DB 환경을 쉽게 재현할 수 있다.

### Verify
(사진1,2장)

---------------------------------------------------------

[Moonseo Bookstore] Day 29: 공통 에러/예외 규약 고정

### Done
- `ErrorCode(enum)` 정의 + `ApiException` 베이스 예외 추가
- `@RestControllerAdvice` 기반 `GlobalExceptionHandler`로 에러 응답 포맷을 `{code, message, details}`로 고정
- Validation 실패(400) / Not Found(404) / 상태 충돌(409) 3가지 케이스를 Postman으로 실제 확인
- 기본값(`path/method/timestamp` 등)을 강제하여, `details`가 비어있는 케이스 제거

### Decision
- 에러 응답의 단일 포맷을 `{code, message, details}`로 고정하고, `details`가 비어있는 케이스를 방지하기 위해 핸들러에서 강제한다.
- Validation, Not Found, State Invalid 같은 대표 케이스는 도메인 기능 구현 전에 개발용 엔드포인트로 먼저 검증해 공통 규약을 확정한다.

### Lesson
- Spring 기본 에러 응답(ProblemDetail 등)과 섞이면 응답 스키마가 흔들릴 수 있어, 초반에 `GlobalExceptionHandler`로 형식을 강제해두는 것이 안정적이다.
- `@Valid` 검증이 실패하면 `MethodArgumentNotValidException`이 발생한다. 여기서 필드별 에러를 모아 `details.errors`로 내려주면, 어떤 필드가 왜 실패했는지를 클라이언트가 바로 확인할 수 있다.

### Verify
(사진1,2장)
---------------------------------------------------------
```
```