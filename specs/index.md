# Specs Index (Moonseo Bookstore)

> 목적: 매 슬라이스마다 /specs 전체를 읽지 않고, 필요한 문서만 빠르게 찾기 위한 인덱스

---

## Source of Truth (SoT) 우선순위

1. `contract/contract-pack.md` (정책/불변식 SoT)  
2. `contract/slice-index.md` (슬라이스 진행 SoT)
3. `specs/decision/*` (단, “정책 변경”이 명시된 경우에만 Contract Pack보다 우선)
4. `specs/verification/*`
5. 그 외 `specs/**`

충돌 시 기본 규칙:
- **Contract Pack 우선**
- Contract Pack과 `specs/**`가 충돌하면 Contract Pack을 따른다.
- 단, `specs/decision/*`에 정책 변경이 명시되어 있고 Contract Pack이 아직 갱신되지 않았다면, **Decision Log 우선 + Contract Pack 갱신 필요**

---

## Entry Points (자주 여는 문서)

- Contract Pack: `contract/contract-pack.md`
- Slice Index: `contract/slice-index.md`
- DoD: `contract/dod.md`
- Release Scope(범위/우선순위): `specs/subdocs/release-scope.md`

---

## On-demand 사용 규칙

- 매 답변 시작 시 **항상** `contract/contract-pack.md` + `contract/slice-index.md`만 먼저 읽는다.
- 추가 설계 근거가 필요할 때만 `/specs`에서 검색한다.
- `/specs` 검색 시:
  1. 키워드 검색
  2. 상위 1~3개 파일만 읽기
  3. 답변 첫 줄에 `Specs used:`로 실제 참고한 파일 경로 명시
- 충돌 가능성이 보이면 `decision/*` 먼저 확인한다.

---

## Topic Map

### Auth / Security / Error
- 권한 / 401 / 403 / 소유 검증 / 에러 정책  
  → `specs/verification/api-authorization-error-policy.md`
- Auth API 초안  
  → `specs/design/api-spec-draft.md`
- 소셜 로그인 분리 결정  
  → `specs/decision/decision-02-separate-user-social.md`

### Money / Payment / Refund / Webhook / Idempotency
- 상태전이 / 부분환불 검증 / 금전 정책 / 재고 결속 (핵심)  
  → `specs/verification/domain-policy-state-rules.md`
- 트랜잭션 정합성  
  → `specs/subdocs/transaction-consistency-strategy.md`
- 실패 시나리오 / 엣지 케이스 (참고)
  → `specs/subdocs/edge-cases-failure-scenarios.md`

주의(충돌 가능 포인트):
- Payment row 생성 시점은 **Contract Pack 기준(`/payments/ready`에서 tid 확보 후 생성)** 이 최종이다.

### Inventory / Stock / Concurrency
- 재고 원장 도입 결정  
  → `specs/decision/decision-03-inventory-ledger.md`
- InventoryLedger reason / 결속 규칙  
  → `specs/verification/domain-policy-state-rules.md`

### Shipment
- 배송 상태 / 상태 전이  
  → `specs/verification/domain-policy-state-rules.md`

주의:
- 배송 상태는 **READY / SHIPPED / DELIVERED / RETURNED**
- `IN_TRANSIT`는 사용하지 않는다.

### DB / ERD / Flyway / Constraints
- 논리 스키마 (엔티티 / 관계 전체)  
  → `specs/design/logical-schema-spec.md`
- 물리 ERD (PDF)
  → `specs/design/physical-erd-mysql.pdf`
- Flyway 문서  
  → `specs/design/V1__init.sql.md`  
  → `specs/design/V2__seed_lookups.sql.md`  
  → `specs/design/V3__seed_demo_data.sql.md`  
  → `specs/design/V4__extra_indexes.sql.md`
- DDL 사전 검증  
  → `specs/verification/ddl-pre-validation-report-v1-v2.md`

### API / DTO / Enum
- 상태 코드 표  
  → `specs/design/status-code-spec.md`
- DTO / Enum  
  → `specs/design/dto-enum.md`
- API 스펙 초안  
  → `specs/design/api-spec-draft.md`

### Package / Architecture
- 패키지 구조  
  → `specs/design/package-structure.md`

### Quality / Consistency
- 설계 정합성 검증 (제약 / 유니크 / FK) 
  → `specs/verification/design-consistency-verification.md`
- 설계 방어 로그 (Q&A)
  → `specs/subdocs/design-defense-log.md`

### Scope / Prioritization
- 구현 범위 / 릴리즈 범위 / 우선순위
  → `specs/subdocs/release-scope.md`

### Tech Stack
- 기술 스택  
  → `specs/tech/tech-stack.md`

---

## Decision Log Index

- `specs/decision/decision-01-no-id-lookup.md`
- `specs/decision/decision-02-separate-user-social.md`
- `specs/decision/decision-03-inventory-ledger.md`
- `specs/decision/decision-04-order-item-price-snapshot.md`
- `specs/decision/decision-05-status-code-strategy.md`
- `specs/decision/decision-06-no-order-delete.md`
- `specs/decision/decision-07-api-spec-as-functional-spec.md`
- `specs/decision/decision-08-osiv-off-optimization.md`
- `specs/decision/decision-09-role-storage-strategy-wip.md`

---

## File Inventory

### contract
- `contract/contract-pack.md`
- `contract/slice-index.md`
- `contract/dod.md`

### specs/design
- `specs/design/requirements.csv`
- `specs/design/wireframe-main-flow.pdf`
- `specs/design/status-code-spec.md`
- `specs/design/logical-schema-spec.md`
- `specs/design/physical-erd-mysql.pdf`
- `specs/design/V1__init.sql.md`
- `specs/design/V2__seed_lookups.sql.md`
- `specs/design/V3__seed_demo_data.sql.md`
- `specs/design/V4__extra_indexes.sql.md`
- `specs/design/package-structure.md`
- `specs/design/dto-enum.md`
- `specs/design/api-spec-draft.md`

### specs/verification
- `specs/verification/domain-policy-state-rules.md`
- `specs/verification/design-consistency-verification.md`
- `specs/verification/api-authorization-error-policy.md`
- `specs/verification/ddl-pre-validation-report-v1-v2.md`

### specs/tech
- `specs/tech/tech-stack.md`

### specs/decision
- `specs/decision/decision-01-no-id-lookup.md`
- `specs/decision/decision-02-separate-user-social.md`
- `specs/decision/decision-03-inventory-ledger.md`
- `specs/decision/decision-04-order-item-price-snapshot.md`
- `specs/decision/decision-05-status-code-strategy.md`
- `specs/decision/decision-06-no-order-delete.md`
- `specs/decision/decision-07-api-spec-as-functional-spec.md`
- `specs/decision/decision-08-osiv-off-optimization.md`
- `specs/decision/decision-09-role-storage-strategy-wip.md`
- `specs/decision/decision-10-email-verification-delivery-separation.md`

### specs/subdocs
- `specs/subdocs/edge-cases-failure-scenarios.md`
- `specs/subdocs/transaction-consistency-strategy.md`
- `specs/subdocs/design-defense-log.md`
- `specs/subdocs/release-scope.md`

---

## Search Keywords Guide

- auth / security / role / jwt / refresh / revoke
- payment / refund / webhook / idempotency / kakao
- shipment / delivery / returned
- inventory / stock / ledger / concurrency
- ddl / migration / schema / erd / enum / dto
- package / architecture / performance / osiv
- slice id: `S05`, `S16`, `S30` 등

---

## Maintenance Rules

- 새 정책이 Contract Pack에 반영되면, 관련 `decision/*` 또는 `specs/*`도 같이 갱신한다.
- 더 이상 믿으면 안 되는 문서는:
  - 삭제하지 못하면 제목 맨 위에 `[DEPRECATED]` 표시
  - 또는 별도 `_archive/` / `_deprecated/`로 이동
- 새 파일 추가 시 이 인덱스에도 경로를 즉시 반영한다.
