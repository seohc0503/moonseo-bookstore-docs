# 설계 결정 기록
> Design Decisions

이 디렉터리는 Moonseo Bookstore Backend의 공개 설계 결정 기록을 모아 둔 문서입니다.

전체 구현 흐름을 모두 반복하지 않고, 현재 공개 문서에서 설명하는 주문-결제-환불-재고 정합성, 인증, 주소, 조회 기준과 연결되는 주요 결정만 안내합니다.

---

## 1. 읽는 기준

먼저 [프로젝트 문서](../README.md)에서 전체 문서 흐름을 확인한 뒤, 필요한 결정 문서를 선택해서 읽으면 됩니다.

설계 결정 기록은 다음 문서들과 함께 보는 것을 기준으로 합니다.

- [요구사항 요약](../requirements.md)
- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [확장 보류 범위](../reserved-scope.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)

---

## 2. 먼저 볼 핵심 Design Decisions

처음 확인할 때는 아래 4개 문서를 먼저 보는 것을 권장합니다. 주문-결제-환불-재고 정합성, 외부 결제 callback 경계, 미결제 주문 재시도 정책, 대표 조회 인덱스 개선 흐름을 빠르게 파악할 수 있습니다.

| 문서 | 먼저 볼 이유 |
|---|---|
| [결제 정산 락 경계와 재고 동시성 전략](./decision-10-settlement-lock-boundary-and-stock-concurrency-strategy.md) | 동일 Payment 중복 settlement와 동일 Book 재고 차감 경쟁의 lock 책임 분리를 설명합니다. |
| [KakaoPay Callback / Local Payment Flow 경계 전략](./decision-09-kakaopay-callback-and-local-payment-flow-boundary.md) | 사용자 approve API, KakaoPay callback, webhook, local flow가 공통 settlement로 합류하는 경계를 설명합니다. |
| [미결제 주문 재시도 및 Cart 복구 제외 정책](./decision-08-unpaid-order-retry-and-cart-restore-exclusion-policy.md) | 주문 생성 이후 cart가 아니라 `PLACED` 주문을 기준으로 결제 재시도와 주문 취소를 처리하는 기준을 설명합니다. |
| [대표 조회 쿼리 인덱스 전략](./decision-11-representative-query-index-strategy.md) | 대표 조회 3개에 대해 Query / Index Audit를 수행하고 복합 인덱스를 반영한 기준을 설명합니다. |

---

## 3. 공개 Design Decisions 전체 목록

| 번호 | 문서 | 역할 |
|---:|---|---|
| 01 | [주문 상품 가격 스냅샷 저장](./decision-01-order-item-price-snapshot.md) | 주문 시점의 상품명과 금액을 `OrderItem` snapshot으로 보존하는 기준을 설명합니다. |
| 02 | [상태 코드 관리 전략 이원화](./decision-02-status-code-strategy.md) | lookup table code와 application enum string을 나누는 기준을 설명합니다. |
| 03 | [JPA OSIV OFF 및 조회 최적화 기준](./decision-03-osiv-off-query-optimization.md) | OSIV OFF와 Service transaction 내부 조회 준비 기준을 설명합니다. |
| 04 | [이메일 인증코드 발급과 전달 책임 분리](./decision-04-email-verification-delivery-separation.md) | 인증코드 발급 / 저장 / 검증과 전달 채널의 책임 경계를 설명합니다. |
| 05 | [로그인 실패 응답 은닉 전략](./decision-05-login-failure-concealment.md) | 일반 로그인 실패 시 계정 존재 여부를 응답으로 드러내지 않는 기준을 설명합니다. |
| 06 | [사용자 연락처 선택값 전환과 회원 생성 기준](./decision-06-user-contact-optional-signup-policy.md) | 일반 가입과 소셜 가입에서 `users.phone`을 선택값으로 다루는 기준을 설명합니다. |
| 07 | [기본 배송지 전환 정책](./decision-07-default-shipping-address-switch-policy.md) | 사용자별 기본 배송지를 정상 API 흐름에서 1개로 유지하는 주소 정책을 설명합니다. |
| 08 | [미결제 주문 재시도 및 Cart 복구 제외 정책](./decision-08-unpaid-order-retry-and-cart-restore-exclusion-policy.md) | 주문 생성 후 cart item을 자동 복구하지 않고 `PLACED` 주문 기준으로 결제 재시도를 처리하는 기준을 설명합니다. |
| 09 | [KakaoPay Callback / Local Payment Flow 경계 전략](./decision-09-kakaopay-callback-and-local-payment-flow-boundary.md) | 사용자 approve API, KakaoPay callback, webhook, local flow의 책임 경계를 설명합니다. |
| 10 | [결제 정산 락 경계와 재고 동시성 전략](./decision-10-settlement-lock-boundary-and-stock-concurrency-strategy.md) | Payment row lock과 Book row lock의 책임을 분리해 settlement 원자성을 유지하는 기준을 설명합니다. |
| 11 | [대표 조회 쿼리 인덱스 전략](./decision-11-representative-query-index-strategy.md) | 대표 조회 3개에 대해 Query / Index Audit를 수행하고 복합 인덱스를 추가한 기준을 설명합니다. |

---

## 4. 공개 문서에서 분리한 결정

일부 초기 결정은 독립 문서로 노출하지 않습니다. 현재 구현 설명에 필요한 내용만 다른 공개 문서에 흡수했습니다.

- 회원 / 소셜 로그인 관계는 [현재 논리 스키마](../logical-schema-current.md)와 인증 관련 결정에서 필요한 수준으로 다룹니다.
- 주문 / 결제 / 환불 상태 보존 기준은 [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)과 [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)에서 다룹니다.
- Role 값은 [상태 코드와 오류 응답 기준](../status-code-spec.md)과 schema 설명에서 필요한 수준으로 다룹니다.
- 현재 구현 범위에서 분리한 schema와 기능 후보는 [확장 보류 범위](../reserved-scope.md)에서 다룹니다.

---

## 5. 문서 범위

이 디렉터리는 공개용으로 선별한 11개 결정만 안내합니다.

배송 처리, 리뷰, 위시리스트, 고객센터, 파일 업로드, 관리자 운영 로그, 통계 view, 여러 결제수단 처리 흐름은 현재 결정 목록에서 구현 완료 항목처럼 설명하지 않습니다. 해당 항목은 필요한 경우 [확장 보류 범위](../reserved-scope.md)에서만 확인합니다.
