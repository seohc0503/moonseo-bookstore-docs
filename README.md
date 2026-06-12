<!--
README draft v3-final-candidate.

Final diagram policy for this draft:
- Dev Demo Architecture: keep simple, show CloudFront / S3 / EC2 / RDS / Actuator boundary.
- Core Transaction Flow: show refund completion and full/partial refund PaymentStatus branch.
- Payment Settlement Sequence:
  - omit Client / payment-ready UX to keep the diagram focused
  - include KakaoPay as the source of approve / webhook events
  - do not use Mermaid rect/color blocks due to dark-mode readability issues
  - merge Book stock and InventoryLedger into Book / Ledger participant to reduce width
  - express transaction consistency with Note only

Before replacing README.md, verify:
- local run commands and env file names
- Swagger/OpenAPI paths
- demo URL exposure policy
- public docs paths under /docs
-->

# Moonseo Bookstore Backend

Java / Spring Boot 기반 온라인 서점 백엔드 프로젝트입니다.

이 repository는 회원, 카탈로그, 장바구니, 주문, 결제, 환불, 재고 흐름을 제공하는 백엔드 API를 다룹니다.  
핵심 구현 범위는 주문 생성 이후 결제 승인, 재고 차감, 환불 확정, 재고 복구로 이어지는 커머스 거래 흐름의 상태 전이와 데이터 정합성입니다.

---

## 1. Overview

Moonseo Bookstore는 온라인 서점 도메인을 대상으로 한 백엔드 프로젝트입니다.

주요 흐름은 다음과 같습니다.

```text
회원가입 / 로그인
→ 카탈로그 조회 / 검색
→ 장바구니
→ 주문 생성
→ 결제 준비 / 승인 / callback / webhook
→ 재고 차감
→ 주문 조회
→ 환불 요청 / 환불 확정
→ 재고 복구
```

이 프로젝트에서 중점적으로 구현한 내용은 다음입니다.

- cart 기반 주문 생성과 주문 상품 snapshot
- 서버 기준 주문/결제/환불 금액 계산
- KakaoPay ready / approve / callback / webhook 흐름
- `transaction_id` 기반 결제 settlement 멱등 처리
- 결제 성공 시 주문 상태 변경, 재고 차감, 재고 원장 기록의 트랜잭션 처리
- 결제 중복 settlement 방지와 도서 재고 차감 동시성 책임 분리
- 부분/전액 환불 검증과 환불 완료 시 재고 복구
- 대표 조회 API의 Query / Index Audit
- Docker Compose 기반 local reproduction
- EC2 / RDS / CloudFront / S3 기반 dev demo entrypoint

---

## 2. Tech Stack

| Category | Stack |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3 |
| Web | Spring MVC, REST JSON API |
| Security | Spring Security, JWT, OAuth2 Client |
| Persistence | Spring Data JPA, Hibernate |
| Database | MySQL 8 |
| Migration | Flyway |
| API Docs | springdoc-openapi, Swagger UI |
| Test | JUnit 5, Spring Boot Test, MockMvc, Testcontainers |
| Build | Gradle |
| Runtime / Infra | Docker, Docker Compose, EC2, RDS, S3, CloudFront, systemd |
| CI | GitHub Actions |

---

## 3. Architecture

### 3.1 Dev Demo Architecture

CloudFront를 dev demo entrypoint로 두고, 정적 자산과 API 요청을 분리해 라우팅합니다.

```mermaid
flowchart TD
    User["User / Browser"] --> CF["CloudFront"]

    CF -->|default behavior| S3["S3 Private Bucket<br/>Static / Thumbnail Assets"]
    CF -->|/api/* behavior| EC2["EC2<br/>Spring Boot API"]

    EC2 --> RDS[("RDS MySQL")]

    EC2 -. local/internal .-> Actuator["Actuator<br/>health / info / metrics"]
```

구성 요약:

- CloudFront default behavior: S3 static origin
- CloudFront `/api/*` behavior: EC2 Spring Boot API origin
- EC2 Spring Boot API: RDS MySQL 연결
- S3 bucket: CloudFront OAC 뒤에 배치
- `/api/health`: public health endpoint
- `/actuator/**`: public API surface에서 제외

이 구성은 dev demo entrypoint 목적입니다.  
custom domain, WAF, ALB, CD, production monitoring은 현재 범위에 포함하지 않습니다.

---

## 4. Core Transaction Flow

주문 생성 시점에는 `PLACED` 주문과 주문 상품 snapshot을 만들고, 실제 재고 차감은 결제 성공 settlement 시점에 처리합니다.

```mermaid
flowchart LR
    Cart["Cart<br/>장바구니"] --> OrderPlaced["Order.status = PLACED<br/>주문 생성"]
    OrderPlaced --> PaymentReady["Payment.status = READY<br/>결제 준비"]
    PaymentReady --> Settlement["Settlement<br/>결제 성공 처리"]

    Settlement --> PaymentSuccess["Payment.status = SUCCESS<br/>결제 성공"]
    Settlement --> OrderPaid["Order.status = PAID<br/>주문 결제 완료"]
    Settlement --> StockDecrease["Book.stockQty 감소<br/>재고 차감"]
    Settlement --> OrderLedger["InventoryLedger<br/>ORDER (-qty)"]

    OrderPaid --> RefundRequested["Refund.status = REQUESTED<br/>환불 요청"]
    RefundRequested --> RefundCompleted["Refund.status = COMPLETED<br/>환불 완료"]

    RefundCompleted --> StockRestore["Book.stockQty 증가<br/>재고 복구"]
    RefundCompleted --> VoidLedger["InventoryLedger<br/>VOID (+qty)"]
    RefundCompleted --> FullRefund{"Full refund?<br/>전액 환불?"}

    FullRefund -->|Yes| PaymentCanceled["Payment.status = CANCELED<br/>전액 환불"]
    FullRefund -->|No| PaymentRetained["Payment.status = SUCCESS<br/>부분 환불 후 유지"]
```

### OrderStatus

```text
PLACED → PAID
PLACED → CANCELED
```

- `PLACED`: 주문 생성 완료, 결제 전 상태
- `PAID`: 결제 성공 상태
- `CANCELED`: 결제 전 주문 취소

결제 성공 이후의 환불은 `OrderStatus`를 다시 `CANCELED`로 되돌리지 않고, `RefundStatus`와 `PaymentStatus`로 표현합니다.

---

## 5. Key Implementation Points

### 5.1 Server-owned Amount

클라이언트가 주문/결제/환불 금액을 결정하지 않도록 처리했습니다.

```text
Cart price snapshot = 장바구니 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

장바구니의 `price_snapshot`은 표시용 값이며, 주문 생성 시 서버가 현재 판매가 기준으로 주문 금액을 다시 계산합니다.

---

### 5.2 Payment Ready Reuse

같은 주문에 기존 `READY` payment가 있으면 새 PG ready를 호출하지 않고 기존 `READY` payment를 재사용합니다.

이를 통해 같은 주문에 여러 `READY` 결제 시도가 불필요하게 쌓이는 상황을 줄였습니다.

---

### 5.3 Settlement Idempotency

KakaoPay approve와 webhook은 같은 결제 성공 사실을 중복으로 전달할 수 있습니다.  
두 진입점은 같은 settlement path로 합류하며, `transaction_id`를 기준으로 멱등 처리합니다.

아래 다이어그램은 payment ready 이후 전체 UX가 아니라, KakaoPay 결과 이벤트가 backend settlement로 합류하는 구간을 나타냅니다.

```mermaid
sequenceDiagram
    autonumber

    participant KakaoPay
    participant API as Payment API
    participant Settlement
    participant Payment
    participant Order
    participant Inventory as Book / Ledger

    KakaoPay-->>API: approve callback / webhook event
    API->>Settlement: settle(transaction_id, amount)

    Settlement->>Payment: lock payment by transaction_id
    Settlement->>Settlement: idempotency / conflict check

    alt already settled
        Settlement-->>API: return current result
    else conflict
        Settlement-->>API: reject settlement
    else first settlement
        Settlement->>Inventory: lock target books
        Settlement->>Inventory: validate stock

        Note over Payment,Inventory: apply in one DB transaction
        Settlement->>Payment: Payment.status = SUCCESS
        Settlement->>Order: Order.status = PAID
        Settlement->>Inventory: Book.stockQty decrease
        Settlement->>Inventory: InventoryLedger(ORDER, -qty)

        Settlement-->>API: return settled result
    end
```

동일 거래의 중복 성공 이벤트는 현재 settled result를 반환하고, 상태 변경 / 재고 차감 / 원장 기록을 다시 수행하지 않습니다.

---

### 5.4 Transaction Consistency

결제 성공 settlement는 다음 변경을 하나의 트랜잭션 안에서 처리합니다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stockQty decrease
InventoryLedger(reason = ORDER, quantity = -qty)
```

환불 완료 시에도 재고 복구와 원장 기록을 함께 처리합니다.

```text
Refund.status = COMPLETED
Book.stockQty restore
InventoryLedger(reason = VOID, quantity = +qty)
```

전액 환불이면 `Payment.status = CANCELED`로 변경될 수 있고, 부분 환불이면 `Payment.status = SUCCESS`를 유지합니다.  
`Order.status`는 결제 이후 환불이 발생해도 `PAID`를 유지합니다.

---

### 5.5 Stock Concurrency

결제 settlement에서는 두 가지 동시성 경계를 분리했습니다.

```text
Payment lock
→ 동일 Payment 중복 settlement 방지

Book row lock
→ 동일 Book 재고 차감 경쟁 방지
```

Payment lock은 approve / webhook 중복 처리를 직렬화하기 위한 경계입니다.  
동일 도서 재고 차감 경쟁은 차감 대상 Book row에 pessimistic lock을 적용해 처리합니다.

---

### 5.6 Refund Validation

환불 요청 시 서버는 다음을 검증합니다.

- 환불 대상 payment가 `SUCCESS` 상태인지
- 환불 item이 해당 payment의 order에 속하는지
- 환불 수량이 0보다 큰지
- 주문 상품별 누적 환불 수량이 주문 수량을 초과하지 않는지
- 결제별 누적 환불 금액이 결제 금액을 초과하지 않는지
- `refund.amount == SUM(refund_items.amount)`인지

환불 금액은 클라이언트 입력을 받지 않고 서버가 계산합니다.

---

### 5.7 Query / Index Audit

대표 조회 API를 대상으로 실행계획과 반복 측정을 확인하고, 조회 조건에 맞는 복합 인덱스를 Flyway migration으로 반영했습니다.

대상:

- Catalog price ascending
- Catalog price descending
- My order list

측정 기준:

- local Docker Compose
- MySQL 8
- synthetic data
- page 0, size 50
- warmup 3, runs 30

추가한 migration:

```text
V8__query_indexes.sql
```

추가한 index:

```sql
idx_books_sale_price_asc_id_desc
idx_books_sale_price_desc_id_desc
idx_orders_user_created_id
```

Query / Index Audit은 위 대표 조회 경로를 대상으로 진행했습니다.  
전체 검색 최적화나 운영 트래픽 기준 성능 검증은 현재 범위에 포함하지 않습니다.

---

## 6. API Overview

상세 API는 Swagger UI와 OpenAPI JSON을 기준으로 확인할 수 있습니다.

### Public API

| Domain | Examples |
|---|---|
| Health | `GET /api/health` |
| Auth | email verification, signup, login, refresh, logout |
| OAuth2 | Google OAuth2 login |
| Catalog | categories, book list, book detail, search |
| Payment | callback, webhook |

### Authenticated API

| Domain | Description |
|---|---|
| Profile | 본인 profile 조회 / 수정 |
| Address | 본인 address CRUD |
| Cart | 본인 cart 조회 / item 추가 / 수량 변경 / 삭제 |
| Order | 본인 주문 생성 / 목록 / 상세 / 취소 |
| Refund | 본인 결제에 대한 환불 요청 |

### Admin Boundary

`/api/admin/**`는 `ADMIN` role이 필요한 API boundary입니다.  
현재 범위에서는 admin 운영 기능 전체가 아니라 admin 접근 경계 확인을 중심으로 둡니다.

---

## 7. Local Run

### 7.1 Requirements

- Java 17
- Docker
- Docker Compose

### 7.2 Run

```bash
docker compose up --build
```

기본 확인 경로:

```text
http://localhost:8080/api/health
http://localhost:8080/api/catalog/books?page=0&size=10&sort=newest
```

Actuator 확인 경로:

```text
http://localhost:8081/actuator/health
http://localhost:8081/actuator/info
http://localhost:8081/actuator/metrics
```

> 실제 secret/env 값은 repository에 포함하지 않습니다.  
> local 실행 전 환경에 맞는 env 파일을 준비해야 합니다.

---

## 8. API Docs

```text
Swagger UI: /swagger-ui/index.html
OpenAPI JSON: /v3/api-docs
```

환경에 따라 base URL은 local 또는 dev demo entrypoint 기준으로 달라질 수 있습니다.

---

## 9. Dev Demo

CloudFront 기준 dev demo entrypoint는 다음 구조로 구성했습니다.

```text
CloudFront
├─ default behavior → S3 static assets
└─ /api/* behavior → EC2 Spring Boot API

EC2 Spring Boot API
└─ RDS MySQL
```

API smoke examples:

```text
/api/health
/api/catalog/books?page=0&size=10&sort=newest
```

Frontend application source와 production build artifact는 이 repository 범위에 포함하지 않습니다.  
이 repository는 backend API와 `/api/*` routing 기준을 다룹니다.

---

## 10. Scope

### Included

- 회원가입 / 로그인
- 이메일 인증
- JWT access / refresh
- refresh token rotation
- logout revoke
- Google OAuth2 backend login
- owner-only resource boundary
- profile / address
- catalog / search
- cart
- order create / read / cancel
- KakaoPay ready / approve / callback / webhook
- payment settlement idempotency
- refund request / finalization
- inventory ledger
- stock concurrency control
- Query / Index Audit
- Docker Compose local reproduction
- GitHub Actions build/test
- EC2 / RDS dev deployment
- CloudFront / S3 / EC2 API routing

### Out of Scope

- 배송 상태 전이
- 관리자 운영 기능 전체
- 리뷰
- 위시리스트
- 공지 / FAQ / 문의
- Direct buy
- 외부 도서 import API
- S3 file upload API
- presigned URL upload
- 이미지 리사이징
- 실제 도서별 표지 연동
- QueryDSL
- FULLTEXT / search engine
- Redis
- Kafka
- CD
- Docker registry / image push workflow
- Terraform
- Kubernetes
- ALB
- WAF
- custom domain
- production monitoring
- APM / tracing / alerting
- provider signature verification hardening
- production payment operation
- production load test

---

## 11. Documentation

이 README에는 프로젝트의 핵심 흐름과 실행 기준만 요약합니다.

상세 설계 문서는 공개 범위에 맞춰 main repository의 `docs/` 아래에 선별 정리하는 것을 기준으로 합니다.

예정 문서:

```text
docs/architecture.md
docs/domain-flow.md
docs/payment-settlement.md
docs/refund-inventory.md
docs/query-index-audit.md
docs/decisions/
```

---

## 12. Development Log

프로젝트 진행 과정은 Velog에 slice 단위 개발 기록으로 정리했습니다.

기록 범위:

- 요구사항 정리
- 도메인 정책과 상태 전이
- JPA 학습
- 인증 / 인가
- Catalog / Cart / Order
- KakaoPay ready / approve / webhook
- Refund validation / finalization
- Inventory ledger
- Stock concurrency
- Query / Index Audit

---

## 13. Repository Scope Summary

이 repository는 Moonseo Bookstore의 backend API와 backend-side dev demo 구성을 다룹니다.

주요 구현 범위는 다음입니다.

```text
Auth / Catalog / Cart / Order / Payment / Refund / Inventory
```

핵심 정합성 흐름은 다음입니다.

```text
Order PLACED
→ Payment READY
→ Payment SUCCESS
→ Order PAID
→ InventoryLedger ORDER
→ Refund REQUESTED
→ Refund COMPLETED
→ InventoryLedger VOID
```
