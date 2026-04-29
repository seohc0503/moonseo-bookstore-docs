# Status / Code Specification (Current Active Scope)

---

## 1. 문서 범위

- 이 문서는 **current active scope** 기준의 status/code만 다룬다.
- 현재 문서에 포함하는 범위는 **사용자 / 도서 / 주문 / 결제수단 / 권한 / 소셜 provider / 결제 / 환불 / 재고 원장 / 공통 에러**다.

---

## 2. 저장 방식 구분

| 저장 방식 | 의미 |
| --- | --- |
| enum-lookup | DB lookup 테이블을 두고 FK로 참조한다. |
| enum-string | DB에는 문자열로 저장하고 애플리케이션 enum으로 통제한다. |
| code-only enum | DB lookup 없이 애플리케이션 코드에서만 통제한다. |
| response code | API 공통 에러 응답의 `code` 필드에 사용한다. |

---

## 3. 현재 active scope의 status / code

| 코드 그룹 | 사용 위치 | 코드 | 의미 | 저장 방식 | 비고 |
| --- | --- | --- | --- | --- | --- |
| UserStatusCode | `users.status_id` | `ACTIVE` | 활성 사용자 | enum-lookup |  |
| UserStatusCode | `users.status_id` | `WITHDRAWN` | 탈퇴 사용자 | enum-lookup |  |
| BookStatusCode | `books.status_id` | `ON_SALE` | 판매 중 | enum-lookup | public 목록/검색/상세의 기본 대상 |
| BookStatusCode | `books.status_id` | `OUT_OF_STOCK` | 품절 | enum-lookup | 주문 불가 |
| BookStatusCode | `books.status_id` | `HIDDEN` | 판매 중지 | enum-lookup | public 일반 목록에서 제외 |
| OrderStatusCode | `orders.status_id` | `PLACED` | 주문 생성 완료, 결제 승인 전 | enum-lookup | cart 기반 주문 생성 직후 상태 |
| OrderStatusCode | `orders.status_id` | `PAID` | 결제 성공 완료 | enum-lookup | settlement 성공 + 재고 차감 완료 |
| OrderStatusCode | `orders.status_id` | `CANCELED` | 결제 전 주문 취소 | enum-lookup | `PLACED`에서만 전이 허용 |
| PaymentMethod | `payment_methods.code` / `orders.payment_method_id` | `KAKAOPAY` | 현재 라인 고정 결제수단 | enum-lookup | 주문 생성 시 서버가 채운다 |
| UserRole | `users.role` | `USER` | 일반 사용자 | code-only enum | 일반 가입 기본 role |
| UserRole | `users.role` | `ADMIN` | 관리자 | code-only enum | `/api/admin/**` 접근 role |
| SocialProvider | `user_social.provider` | `GOOGLE` | Google OAuth2 provider | enum-string | 현재 active scope에서 소셜 로그인 provider는 `GOOGLE`만 사용 |
| PaymentStatus | `payments.status` | `READY` | 결제 준비 | enum-string | 최초 ready 성공 시 생성, 재요청 시 기존 `READY` 재사용 가능 |
| PaymentStatus | `payments.status` | `SUCCESS` | 결제 성공 | enum-string | settlement 완료 상태 |
| PaymentStatus | `payments.status` | `FAILED` | 결제 실패 | enum-string | ready/approve 실패 또는 결제 전 주문 취소로 `READY` 종료된 상태 |
| PaymentStatus | `payments.status` | `CANCELED` | 전액 환불 완료 | enum-string | 전액 환불 완료 시에만 사용 |
| RefundStatus | `refunds.status` | `REQUESTED` | 환불 요청 | enum-string |  |
| RefundStatus | `refunds.status` | `PROCESSING` | 환불 처리 중 | enum-string |  |
| RefundStatus | `refunds.status` | `COMPLETED` | 환불 완료 | enum-string | `processed_at` 기록 |
| RefundStatus | `refunds.status` | `FAILED` | 환불 실패 | enum-string |  |
| InventoryReasonCode | `inventory_ledger.reason_code` | `ORDER` | 주문 결제 성공에 따른 재고 차감(-) | enum-string | `Payment.SUCCESS` settlement 시 기록 |
| InventoryReasonCode | `inventory_ledger.reason_code` | `VOID` | 결제 성공 이후 무효화 / 환불 완료에 따른 재고 복구(+) | enum-string | 현재 라인의 재고 복구는 `VOID`만 사용 |
- 위 코드 집합은 current `requirements.csv`, `logical-schema-current.md`, `contract`, `lookup seed`를 기준으로 active scope만 남긴 결과다.
- `payment_methods` lookup seed에 다른 코드가 있어도 현재 문서 본문에는 `KAKAOPAY`만 유지한다.

---

## 4. 상태 해석 고정 규칙

### 4.1 OrderStatusCode

- 허용 전이
    - `PLACED → PAID`
    - `PLACED → CANCELED`
- 금지 전이
    - `PAID → CANCELED`
    - `CANCELED → *`
- `OrderStatus`는 **금전 / 법적 상태만 표현**한다.
- 결제 성공 이후 취소 / 무효화 / 환불이 있어도 `Order.status`는 `PAID`를 유지한다.

### 4.2 PaymentStatus

- 허용 전이
    - `READY → SUCCESS`
    - `READY → FAILED`
    - `SUCCESS → CANCELED` (`전액 환불 완료` 시만)
- 금지 전이
    - `FAILED → SUCCESS`
    - `CANCELED → SUCCESS`
- `/payments/ready`는 `Order.status = PLACED`인 주문에만 허용한다.
- 같은 주문에 `READY` payment가 이미 있으면 기존 `READY`를 재사용한다.
- `SUCCESS` payment가 이미 있으면 추가 ready는 허용하지 않는다.
- approve와 webhook는 같은 settlement path로 합류하고, 먼저 도착한 이벤트가 settlement를 완료할 수 있다.
- 정확히 같은 `transaction_id`의 중복 성공 요청은 현재 settled result를 반환하고 상태 / 금액 / ledger를 다시 반영하지 않는다.

### 4.3 RefundStatus

- 허용 전이
    - `REQUESTED → PROCESSING → COMPLETED`
    - `REQUESTED → FAILED`
    - `PROCESSING → FAILED`
- 금지 전이
    - `COMPLETED → *`
- 환불은 `Payment.status = SUCCESS`인 결제에만 생성할 수 있다.
- 전액 환불 완료 시에만 `Payment.status = CANCELED`로 전이한다.

### 4.4 InventoryReasonCode

- `ORDER`
    - 결제 성공 처리 시 재고 차감(-)
    - `Payment.status = SUCCESS`, `Order.status = PAID`, `InventoryLedger(ORDER)`는 하나의 정합성 단위로 반영한다.
- `VOID`
    - 결제 성공 이후 무효화 / 환불 완료 시 재고 복구(+)
    - 현재 active line의 재고 복구 reason은 `VOID`만 사용한다.

---

## 5. 공통 에러 code

- 공통 에러 응답 형식은 `{ code, message, details }`다.
- `details`는 특별한 이유가 없으면 비우지 않는다.
- 인증 실패는 `401`, 권한 부족/소유 위반은 `403`, 리소스 없음은 `404`로 분리한다.

| code | 의미 | 비고 |
| --- | --- | --- |
| `AUTH_REQUIRED` | 인증 필요 또는 인증 실패 | 인증 실패 응답 code |
| `FORBIDDEN` | 권한 부족 또는 owner 위반 | 타인 리소스 접근 포함 |
| `VALIDATION_ERROR` | 요청 필드 / 형식 / 기본 검증 실패 |  |
| `NOT_FOUND` | 리소스 없음 |  |
| `CONFLICT` | 요청 형식은 유효하지만, 중복 / 개수 제한 / 유니크 제약 / 정책과 충돌해 처리할 수 없음 |  |
| `STATE_INVALID` | 요청 형식은 유효하지만, 선행 상태가 충족되지 않았거나 저장된 현재 상태가 불변식에 어긋나 있어 workflow / 상태 전이를 진행할 수 없음 |  |
| `PAYMENT_ERROR` | PG ready / approve / refund 처리 실패 | 결제 처리 실패 계열 |
| `IDEMPOTENCY_CONFLICT` | 동일 `transaction_id`에 대한 `order / amount / status` 해석 충돌 | settlement 멱등 충돌 |

### 5.1 409 code 분류 메모

- `CONFLICT`
  - 현재 저장 상태는 정상인데, 이번 요청이 그 상태와 충돌하는 경우다.
  - 예: 중복 이메일 가입, 주소 최대 개수 초과, 마지막 주소 삭제 시도, 현재 기본배송지 삭제 시도

- `STATE_INVALID`
  - 요청 전에 이미 선행 상태가 안 맞거나 저장 상태가 비정상이라, 현재 흐름을 진행할 수 없는 경우다.
  - 예: 이메일 인증 row 없음 / 만료 / 코드 불일치 / 인증 미완료, 기본배송지 전환 시 현재 기본배송지 부재

---

## 6. 제외 원칙

- 현재 active scope 밖 코드군은 이 문서에서 다루지 않는다.
