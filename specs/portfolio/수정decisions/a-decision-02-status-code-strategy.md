# 상태 코드 관리 전략 이원화
> Status Code Management Strategy

Moonseo Bookstore Backend는 모든 상태값을 같은 방식으로 저장하지 않는다. DB lookup table로 관리해야 하는 코드와 application enum string으로 충분한 코드를 구분한다.

이 결정은 상태값을 한쪽 방식으로 일괄 처리하지 않고, 데이터 무결성, 변경 가능성, 조회 책임에 맞춰 저장 방식을 나눈 기준을 정리한다.

---

## 1. 결정 배경

상태값은 여러 도메인에 걸쳐 사용된다. 예를 들어 회원, 도서, 주문 상태는 주요 table의 FK 관계와 함께 해석되어야 하고, 결제, 환불, 재고 원장 사유는 application flow 안에서 고정된 상태 전이로 통제된다.

모든 상태를 lookup table로 만들면 단순한 application 상태까지 join과 seed 관리가 필요해진다. 반대로 모든 상태를 enum string으로만 저장하면 도서나 주문처럼 DB 관계로 설명해야 하는 비즈니스 상태의 무결성 기준이 약해진다.

---

## 2. 선택한 결정

상태와 코드의 성격에 따라 두 가지 방식으로 나눈다.

### 2.1 Lookup table + FK

DB lookup table로 관리하고, 주요 table에서 FK로 참조한다.

| Table | Code | 현재 해석 |
|---|---|---|
| `user_status` | `ACTIVE`, `WITHDRAWN` | 회원 활성 / 탈퇴 상태 |
| `book_status` | `ON_SALE`, `OUT_OF_STOCK`, `HIDDEN` | 판매 가능 / 품절 / 숨김 |
| `order_status` | `PLACED`, `PAID`, `CANCELED` | 주문 생성 / 결제 완료 / 결제 전 취소 |
| `payment_methods` | `KAKAOPAY` | 현재 주문 결제 흐름에서 사용하는 결제수단 |

`payment_methods`에는 확장 대비 비활성 seed 값이 남아 있을 수 있지만, 현재 주문 결제 흐름은 `KAKAOPAY` 기준으로 설명한다.

### 2.2 Application enum string

별도 lookup table 없이 문자열 column에 저장하고 application enum으로 허용 값을 통제한다.

| Enum | Code |
|---|---|
| `UserRole` | `USER`, `ADMIN` |
| `SocialProvider` | `GOOGLE` |
| `PaymentStatus` | `READY`, `SUCCESS`, `FAILED`, `CANCELED` |
| `RefundStatus` | `REQUESTED`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `InventoryReasonCode` | `ORDER`, `VOID` |

`InventoryLedger`는 현재 `ORDER`와 `VOID`만 사용한다. `ORDER`는 결제 성공에 따른 재고 차감, `VOID`는 환불 완료에 따른 재고 복구를 의미한다.

---

## 3. 대안과 제외 이유

### 3.1 모든 코드를 lookup table로 관리

DB 기준 무결성은 강해지지만, 결제 상태나 환불 상태처럼 application 상태 전이로 통제되는 값까지 lookup join과 seed 관리가 필요해진다. 현재 구현 규모에서는 과도하므로 제외했다.

### 3.2 모든 코드를 enum string으로 관리

구현은 단순하지만, `book_status`, `order_status`처럼 DB 관계와 조회 기준으로 반복 사용되는 비즈니스 상태까지 application code에만 의존하게 된다. FK 기반 무결성 설명이 약해지므로 제외했다.

### 3.3 물리 schema에 있는 모든 seed 값을 현재 구현으로 설명

초기 schema와 seed에는 확장 후보 값이 남아 있다. 하지만 현재 API / Service 흐름에서 사용하지 않는 배송, 문의, 여러 결제수단, 재고 원장 확장 후보를 현재 구현처럼 설명하면 문서와 코드 해석이 어긋난다. 따라서 현재 흐름에서 사용하는 값만 공개 문서의 기준으로 삼는다.

---

## 4. 구현 기준

상태값을 문서화할 때는 다음 기준을 적용한다.

1. 주요 도메인 table의 FK로 연결되는 값은 lookup table 기준으로 설명한다.
2. application flow 안에서 상태 전이로 통제되는 값은 enum string 기준으로 설명한다.
3. 비활성 seed 값이나 초기 schema comment에만 남은 후보 값은 현재 구현된 흐름으로 설명하지 않는다.
4. 주문 상태와 결제 / 환불 상태를 섞지 않는다.
5. 배송, 문의, 파일, 통계, 여러 결제수단 확장은 현재 구현 설명에서 분리한다.

현재 상태 전이의 핵심은 다음이다.

```text
OrderStatus:   PLACED → PAID, PLACED → CANCELED
PaymentStatus: READY → SUCCESS, READY → FAILED, SUCCESS → CANCELED
RefundStatus:  REQUESTED → PROCESSING → COMPLETED, REQUESTED → FAILED, PROCESSING → FAILED
```

결제 이후 환불이 발생해도 `Order.status`는 `PAID`를 유지한다. 전액 환불은 `Payment.status = CANCELED`로 표현할 수 있으며, 부분 환불은 `Payment.status = SUCCESS`를 유지한다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- 도서 / 주문처럼 DB 관계로 설명해야 하는 상태는 lookup table과 FK로 관리된다.
- 결제 / 환불 / 재고 원장 사유처럼 application flow 안에서 통제되는 값은 enum string으로 단순하게 관리된다.
- 현재 구현에서 사용하지 않는 seed 값이 공개 문서에서 구현 완료 범위처럼 보이지 않는다.
- 상태 전이 문서, 논리 스키마, 오류 응답 기준에서 같은 코드 값을 사용한다.

검증할 때는 다음을 확인한다.

- `user_status`, `book_status`, `order_status`, `payment_methods`는 lookup table 기준으로 설명되는지
- `PaymentStatus`, `RefundStatus`, `InventoryReasonCode`는 현재 enum 값과 일치하는지
- `payment_methods`의 현재 결제 흐름이 `KAKAOPAY`로 제한되어 설명되는지
- `InventoryLedger`의 현재 사유가 `ORDER`, `VOID`로 제한되어 설명되는지

---

## 6. 관련 문서

- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [확장 보류 범위](../reserved-scope.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
