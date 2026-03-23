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
    * 일반 가입 최소 요건은 email/password/name 이다. users.phone은 가입 필수값이 아니다.
    * Google OAuth2 소셜 가입 최소 요건은 provider/provider_user_id/email/name 이다.
    * 소셜 최초 로그인은 추가 profile completion 단계 없이 callback 성공 시 즉시 회원 생성 + user_social 매핑 생성 + JWT 발급으로 완료한다.
    * users.phone은 프로필 연락처로만 사용하며 NULL 허용이다.
    * users.phone은 프로필 연락처로만 사용한다.
    * 실제 배송 필수 연락처는 배송지의 user_address.phone에서 입력·검증하고, 주문 시점에는 그 값을 orders.receiver_phone으로 스냅샷 저장한다.
    * profile_completed 같은 persisted flag는 사용하지 않는다. 프로필/주문 준비 상태는 실제 필드와 요청 검증으로 판단한다.
13. `/api/admin/**`는 ADMIN만 접근.
14. 401(AUTH_REQUIRED) vs 403(FORBIDDEN) 분리.

    * 리소스 소유 위반(타인 접근) = 403(FORBIDDEN) 고정
    * 리소스 없음 = 404(NOT_FOUND)

## Status Codes (저장 방식 고정)

15. lookup(enum-lookup): UserStatusCode, BookStatusCode, OrderStatusCode, ShipmentStatusCode, InquiryStatusCode.
16. enum-string(app-managed): PaymentStatus, RefundStatus, InventoryReasonCode, ExtSource, SocialProvider.
17. code-only enumd(DB X) : UserRole, AdminAction.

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
39. 에러 메시지는 기존에 정의되어 있는 에러 메시지들과 최대한 결을 맞춰 일관성 있게 설정.
40. 불가능 케이스는 Service에서 명시 검증 후 409:

    * payment SUCCESS인데 order PLACED 유지
    * refund COMPLETED인데 payment READY/FAILED
    * refund.amount ≠ refund_items 합
    * 누적 환불 qty 초과 / 총 환불 금액 > 결제 금액
    * 재고 부족 상태에서 주문 생성
    * 결제 전 출고 진행

## Webhook / SoT(확정 기준, 고정)

41. 진실(SoT)은 DB의 Payment.status.

    * approve/webhook 중 먼저 도착한 이벤트가 SUCCESS를 만들 수 있음.
    * 이후 이벤트는 transaction_id 멱등키로 “상태 재갱신/중복 반영” 금지.
    * 화면/리다이렉트 실패는 진실이 아님(진실은 DB).

## Lombok Style Policy

42. Lombok 사용 OK(기본값=ON). DTO/응답모델/단순 VO는 Lombok으로 보일러플레이트 최소화.
43. getter는 JavaBeans 규칙(getXxx) 형태 선호.
44. record 사용이 권장되는 상황에는 record 활용.
45. 생성자는 가능하면 @RequiredArgsConstructor / @NoArgsConstructor / @AllArgsConstructor로 처리(예외/특수 케이스만 수동).
46. Entity는 @Setter 남용 금지(세터는 정말 필요한 곳에만 제한적으로).

## Test Code Policy

47. Test 코드 작성: BDD 스타일 메서드명(should_기대결과_When_조건) + @DisplayName("상세 설명") + (Given-When-Then)구성

======================================================================
