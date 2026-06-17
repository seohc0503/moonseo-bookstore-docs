# Moonseo Bookstore Backend

[![CI](https://github.com/seohc0503/moonseo-bookstore/actions/workflows/ci.yml/badge.svg)](https://github.com/seohc0503/moonseo-bookstore/actions/workflows/ci.yml)

Moonseo Bookstore는 온라인 서점 도메인을 대상으로 한 Java / Spring Boot 기반 백엔드 프로젝트입니다.

이 repository는 2인 팀 프로젝트 중 **백엔드 담당 범위인 API 구현, DB 설계, 결제/환불/재고 정합성 처리, 테스트/CI, 백엔드 기준 dev demo 구성**을 다룹니다.

프론트엔드 애플리케이션 소스는 이 repository 범위에 포함하지 않으며, 별도 프론트엔드 담당자가 구현 중입니다.

핵심 목표는 단순 CRUD보다 **주문-결제-환불-재고로 이어지는 거래 흐름의 상태 전이와 데이터 정합성**을 설명 가능한 수준으로 구현하는 것입니다.

---

## 1. Project Focus

핵심 구현 요약:

- KakaoPay approve callback / webhook 중복 성공 이벤트를 공통 settlement 로직에서 `transactionId` 검증과 Payment lock·상태 확인으로 멱등 처리
- 결제 성공 시 `Payment SUCCESS`, `Order PAID`, 재고 차감, `InventoryLedger ORDER` 기록을 단일 트랜잭션으로 처리
- 동일 Payment 중복 settlement와 동일 Book 재고 차감 경쟁의 lock 책임 분리
- 부분/전액 환불에서 누적 환불 수량·금액을 검증하고, 환불 완료 시 `VOID` 원장과 재고 복구 처리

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

중점적으로 구현한 내용은 다음입니다.

| Area | Focus |
|---|---|
| Order / Payment | cart 기반 주문 생성, KakaoPay ready / approve / callback / webhook |
| Consistency | 결제 성공 시 Payment / Order / Stock / InventoryLedger 단일 트랜잭션 처리 |
| Idempotency | approve callback / webhook 중복 성공 이벤트를 공통 settlement 로직에서 `transactionId` 검증과 Payment lock·상태 확인으로 멱등 처리 |
| Concurrency | Payment 중복 settlement와 Book 재고 차감 경쟁의 lock 책임 분리 |
| Refund | 부분 / 전액 환불 누적 수량·금액 검증, VOID 원장 기록과 재고 복구 |
| Query / Index | 대표 조회 API 실행계획 확인과 복합 인덱스 반영 |
| Test / CI | JUnit5 / MockMvc / Testcontainers 기반 테스트와 GitHub Actions build/test 검증 |
| Dev Demo | Docker Compose local reproduction, EC2 / RDS / CloudFront / S3 / nginx 기반 dev demo entrypoint |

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
| Runtime / Infra | Docker, Docker Compose, EC2, RDS, S3, CloudFront, nginx, systemd |
| CI | GitHub Actions |

---

## 3. Architecture

CloudFront를 HTTPS dev demo entrypoint로 두고, 정적 이미지 asset과 frontend/backend 요청을 경로 기준으로 분리해 라우팅합니다.

```mermaid
flowchart TD
    User["User / Browser"] --> CF["CloudFront<br/>HTTPS entrypoint"]

    CF -->|/book-thumbnails/*| S3["S3 Private Bucket<br/>Static thumbnail assets"]
    CF -->|default, /api/*| Nginx["EC2 nginx<br/>Reverse Proxy"]

    Nginx -->|/| Next["Next.js Frontend Runtime<br/>localhost:3000"]
    Nginx -->|/api/*| API["Spring Boot API<br/>localhost:8080"]

    API --> RDS[("RDS MySQL")]
    API -. local/internal .-> Actuator["Actuator<br/>127.0.0.1:8081"]
```

구성 요약:

- CloudFront: HTTPS dev demo entrypoint
- CloudFront `/book-thumbnails/*`: S3 static asset origin
- CloudFront default `*`: EC2 nginx origin
- CloudFront `/api/*`: EC2 nginx origin
- EC2 nginx `/`: Next.js frontend runtime `localhost:3000`
- EC2 nginx `/api/*`: Spring Boot API `localhost:8080`
- Spring Boot API: RDS MySQL 연결
- `/api/health`: public health endpoint
- `/actuator/**`: public API surface에서 제외

현재 CloudFront dev demo URL:

```text
https://d1vitca2vy82q8.cloudfront.net
```

API / static asset smoke examples:

```text
https://d1vitca2vy82q8.cloudfront.net/api/health
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books?page=0&size=10&sort=newest
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png
```

> 이 구성은 dev demo entrypoint 목적입니다.  
> production-ready 배포, 운영급 CDN hardening, custom domain, WAF, ALB, CD, production monitoring은 현재 범위에 포함하지 않습니다.
>
> 비용 관리를 위해 EC2/RDS dev runtime은 일시 중지될 수 있으며, 이 경우 CloudFront를 통한 frontend/API 요청이 실패할 수 있습니다.

---

## 4. Core Transaction Flow

주문 생성 시점에는 `PLACED` 주문과 주문 상품 snapshot을 만들고, 실제 재고 차감은 결제 성공 settlement 시점에 처리합니다.

```mermaid
flowchart LR
    Cart["Cart<br/>장바구니"] --> OrderPlaced["Order.status = PLACED<br/>주문 생성"]
    OrderPlaced --> PaymentReady["Payment.status = READY<br/>결제 준비"]
    PaymentReady --> Settlement["Settlement<br/>결제 성공 처리"]

    Settlement --> PaymentSuccess["Payment.status = SUCCESS<br/>결제 성공"]
    Settlement --> OrderPaid["Order.status = PAID<br/>주문 결제 완료<br/>(환불 이후에도 유지)"]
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

결제 성공 이후의 취소 / 환불은 `OrderStatus`를 다시 `CANCELED`로 되돌리지 않고, `RefundStatus`와 `PaymentStatus`로 표현합니다.

---

## 5. Key Implementation Points

### 5.1 Server-owned Amount

클라이언트가 주문 / 결제 / 환불 금액을 결정하지 않도록 처리했습니다.

```text
Cart price snapshot = 장바구니 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

장바구니의 `price_snapshot`은 표시용 값이며, 주문 생성 시 서버가 현재 판매가 기준으로 주문 금액을 다시 계산합니다.

---

### 5.2 Settlement Idempotency

KakaoPay approve callback과 webhook은 같은 결제 성공 사실을 중복으로 전달할 수 있습니다.

이를 별도 정책으로 분리하지 않고 공통 settlement 로직으로 합류시키고, KakaoPay 응답/payload의 `transactionId`와 결제 금액을 검증한 뒤 Payment lock과 상태 확인을 기준으로 멱등 처리했습니다.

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
    API->>Settlement: settle payment result

    Settlement->>Payment: find payment to settle
    Settlement->>Payment: lock target payment
    Settlement->>Settlement: validate transactionId / amount
    Settlement->>Settlement: check idempotency / conflict

    Note over Settlement,Payment: already settled → return current result
    Note over Settlement,Payment: conflict → reject settlement

    Settlement->>Inventory: lock target books
    Settlement->>Inventory: validate stock

    Note over Payment,Inventory: first settlement applies in one DB transaction
    Settlement->>Payment: Payment.status = SUCCESS
    Settlement->>Order: Order.status = PAID
    Settlement->>Inventory: Book.stockQty decrease
    Settlement->>Inventory: InventoryLedger(ORDER, -qty)

    Settlement-->>API: return settled result
```

동일 거래의 중복 성공 이벤트는 기존 처리 결과를 반환하고, 상태 변경 / 재고 차감 / 원장 기록을 다시 수행하지 않습니다.

`transactionId`, 금액, 주문, 상태 해석이 충돌하면 settlement를 진행하지 않습니다.

---

### 5.3 Transaction Consistency

결제 성공 settlement는 다음 변경을 하나의 트랜잭션 안에서 처리합니다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stockQty decrease
InventoryLedger(reason = ORDER, quantity = -qty)
```

이 중 일부만 반영되면 결제 상태와 주문 / 재고 상태가 어긋날 수 있으므로, 하나라도 실패하면 전체가 rollback되도록 처리했습니다.

환불 완료 시에도 재고 복구와 원장 기록을 함께 처리합니다.

```text
Refund.status = COMPLETED
Book.stockQty restore
InventoryLedger(reason = VOID, quantity = +qty)
```

전액 환불이면 `Payment.status = CANCELED`로 변경될 수 있고, 부분 환불이면 `Payment.status = SUCCESS`를 유지합니다.  
`Order.status`는 결제 이후 환불이 발생해도 `PAID`를 유지합니다.

---

### 5.4 Stock Concurrency

결제 settlement에서는 Payment row와 Book row에 각각 pessimistic lock을 적용하되, 두 lock의 책임을 분리했습니다.

| Lock | Responsibility |
|---|---|
| Payment row pessimistic lock | 동일 Payment 중복 settlement 방지 |
| Book row pessimistic lock | 동일 Book 재고 검증 / 차감 보호 |

Payment row lock은 동일 Payment에 대한 중복 settlement를 직렬화하기 위한 경계입니다.  
Book row lock은 서로 다른 Payment가 같은 Book 재고를 동시에 차감할 때 초과 차감이 발생하지 않도록, 재고 검증과 차감을 보호하기 위한 경계입니다.

재고 검증과 차감은 locked Book 기준으로 수행합니다.

---

### 5.5 Refund Validation

환불 요청 시 서버는 다음을 검증합니다.

- 환불 대상 payment가 `SUCCESS` 상태인지
- 환불 item이 해당 payment의 order에 속하는지
- 환불 수량이 0보다 큰지
- 주문 상품별 누적 환불 수량이 주문 수량을 초과하지 않는지
- 결제별 누적 환불 금액이 결제 금액을 초과하지 않는지
- `refund.amount == SUM(refund_items.amount)`인지

환불 금액은 클라이언트 입력을 받지 않고 서버가 계산합니다.

```text
refund_items.amount = order_items.unit_price × refund quantity
```

환불 완료 시에는 환불 수량만큼 재고를 복구하고, `InventoryLedger(reason = VOID)`를 기록합니다.

---

### 5.6 Query / Index Audit

대표 조회 API를 대상으로 실행계획과 반복 측정을 확인하고, 조회 조건에 맞는 복합 인덱스를 Flyway migration으로 반영했습니다.

대상은 전체 검색이 아니라 아래 대표 조회 3개로 제한했습니다.

- Catalog price ascending
- Catalog price descending
- My order list

아래 측정은 production traffic이나 운영 DB 기준이 아니라, local Docker Compose / MySQL 8.4 / synthetic performance data 기준입니다.

측정 데이터:

- Performance books: `20,000`
- Performance users: `100`
- Performance orders: `5,000`
- Measured user orders: `50`

측정 방식:

- 대표 조회 API를 `curl`로 반복 호출
- warmup `3`회 후 측정 `30`회 수행
- `curl`의 `time_total` 기준으로 응답 시간 수집
- MySQL `EXPLAIN`으로 실행계획과 filesort 여부 확인
- 인덱스 적용 전후의 응답 시간과 실행계획 비교

추가한 migration:

```text
V8__query_indexes.sql
```

추가한 indexes:

```sql
idx_books_sale_price_asc_id_desc
idx_books_sale_price_desc_id_desc
idx_orders_user_created_id
```

요약 결과:

| Target | Before avg / p95 | After avg / p95 | Result |
|---|---:|---:|---|
| Catalog priceAsc | 24.525ms / 33.015ms | 7.137ms / 7.855ms | filesort removed |
| Catalog priceDesc | 21.150ms / 26.579ms | 7.106ms / 8.336ms | filesort removed |
| My order list | 13.576ms / 19.333ms | 8.331ms / 10.411ms | filesort removed |

전체 검색 최적화, production 성능 검증, 대규모 트래픽 검증은 현재 범위에 포함하지 않습니다.

---

### 5.7 Persistence Boundary

JPA OSIV를 비활성화하고, Controller 계층에서 지연 로딩에 의존하지 않도록 Service 트랜잭션 안에서 필요한 조회와 DTO 조립을 마무리했습니다.

```yaml
spring:
  jpa:
    open-in-view: false
```

---

## 6. Test & CI

주문, 결제, 환불, 인증 등 주요 API와 settlement / concurrency 흐름에 대해 JUnit5, MockMvc, Testcontainers 기반 테스트를 작성했습니다.

테스트 구성:

- JUnit 5
- Spring Boot Test
- MockMvc
- Testcontainers
- MySQL Testcontainer

테스트 현황:

- Test files: `19`
- Test cases: `107`
- CI command: `./gradlew clean build --no-daemon --stacktrace`

주요 검증 범위:

- Auth / email verification
- Profile / Address / Cart API
- Catalog / Order API
- Payment ready / approve / callback / webhook
- Refund request / processing
- Payment settlement concurrency

CI는 GitHub Actions로 구성했습니다.

```text
push
pull_request to main
workflow_dispatch
```

CI job은 Java 17 환경에서 Gradle build/test를 실행합니다.

CI 실패 시 원인 확인을 위해 Gradle test report artifact를 업로드합니다.

---

## 7. Local Run

### 7.1 Requirements

- Java 17
- Docker
- Docker Compose

### 7.2 Runtime Modes

| Mode | App 위치 | DB 위치 | Spring profile | Env file | 사용 목적 |
|---|---|---|---|---|---|
| IntelliJ local direct run | Mac / IntelliJ | Docker Compose `mysql` | `local` | `deploy/moonseo-local.env` | 평소 로컬 개발 |
| Docker Compose full run | Docker `app` container | Docker Compose `mysql` | `dev` | `deploy/moonseo-compose.env` | app + MySQL 전체 재현 |

테스트 실행은 별도 흐름입니다. 테스트는 `test` profile과 Testcontainers 기반 MySQL을 사용합니다.

---

### 7.3 IntelliJ Local Direct Run

app은 IntelliJ에서 실행하고, MySQL만 Docker Compose로 실행합니다.

```bash
cp deploy/moonseo-local.env.example deploy/moonseo-local.env
docker compose up -d mysql
```

IntelliJ Run Configuration 기준:

```text
Active profiles: local
EnvFile: deploy/moonseo-local.env
```

기본 확인 경로:

```text
http://localhost:8080/api/health
http://localhost:8080/api/catalog/books?page=0&size=10&sort=newest
```

---

### 7.4 Docker Compose Full Run

app과 MySQL을 모두 Docker Compose로 실행합니다.

```bash
cp deploy/moonseo-compose.env.example deploy/moonseo-compose.env
docker compose up --build -d
docker compose ps
```

기본 확인 경로:

```text
http://localhost:8080/api/health
http://localhost:8080/api/catalog/books?page=0&size=10&sort=newest
http://localhost:8080/api/catalog/books?page=0&size=10&sort=priceAsc
http://localhost:8080/api/catalog/books?page=0&size=10&sort=priceDesc
```

Actuator 확인 경로:

```text
http://localhost:8081/actuator/health
http://localhost:8081/actuator/info
http://localhost:8081/actuator/metrics
```

> IntelliJ local app과 Docker Compose `app` service는 둘 다 host port `8080`을 사용하므로 동시에 실행하지 않습니다.  
> 실제 secret/env 값은 repository에 포함하지 않습니다.

---

## 8. API Docs

Swagger UI와 OpenAPI JSON을 제공합니다.

```text
Swagger UI: /swagger-ui/index.html
OpenAPI JSON: /v3/api-docs
```

`/v3/api-docs`는 Swagger UI가 사용하는 OpenAPI JSON 명세입니다.  
Endpoint, method, request/response schema, parameter 정보를 기계적으로 확인할 수 있습니다.

local example:

```text
http://localhost:8080/swagger-ui/index.html
http://localhost:8080/v3/api-docs
```

CloudFront public dev demo entrypoint는 frontend routes와 `/api/*` 요청을 중심으로 구성되어 있습니다.  
Swagger / OpenAPI는 local backend runtime 기준으로 확인합니다.

---

## 9. Dev Demo Status

CloudFront 기준 dev demo entrypoint는 다음 구조로 구성했습니다.

```text
Browser
  ↓ HTTPS
CloudFront
  ├─ /book-thumbnails/* → S3 static assets
  └─ default, /api/*    → EC2 nginx :80
                          ├─ /      → Next.js frontend runtime :3000
                          └─ /api/* → Spring Boot API :8080

Spring Boot API
└─ RDS MySQL
```

CloudFront smoke examples:

```text
https://d1vitca2vy82q8.cloudfront.net/api/health
https://d1vitca2vy82q8.cloudfront.net/api/catalog/books?page=0&size=10&sort=newest
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png
```

현재 상태:

- CloudFront는 HTTPS dev demo entrypoint로 동작합니다.
- `/book-thumbnails/*` 요청은 S3 정적 이미지 asset으로 라우팅됩니다.
- default와 `/api/*` 요청은 EC2 nginx로 라우팅됩니다.
- EC2 nginx는 `/` 요청을 Next.js frontend runtime으로, `/api/*` 요청을 Spring Boot API로 분기합니다.
- 프론트엔드 UI는 별도 담당자가 구현 중이며, 전체 UI smoke는 담당자 구현 완료 후 진행합니다.
- frontend/backend 연동 기준은 CloudFront 도메인의 `/api` 경로를 기준으로 정리했습니다.
- custom domain은 현재 적용하지 않았으며, CloudFront 기본 도메인을 사용합니다.

---

## 10. Static Thumbnail Assets

Catalog / Cart 응답의 `thumbnailUrl`은 CloudFront 정적 asset URL을 가리킵니다.

```text
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/backend.png
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/database.png
https://d1vitca2vy82q8.cloudfront.net/book-thumbnails/cloud.png
```

Catalog demo data는 `src/main/resources/bootstrap/catalog-books.csv`를 source of truth로 두고, 360권의 demo catalog data를 bootstrap importer로 dev DB에 반영했습니다. 현재 catalog thumbnail URL도 해당 CSV에서 CloudFront `/book-thumbnails/*.png` 경로를 기준으로 관리합니다.

Bootstrap importer는 public/admin upload API가 아니라 dev demo data 재현을 위한 내부 실행 경로입니다.

현재 thumbnail은 실제 도서별 고유 표지가 아니라 category 기반 placeholder asset입니다.

예시 mapping:

| Category | Thumbnail |
|---|---|
| 백엔드 | `backend.png` |
| 데이터베이스 | `database.png` |
| 클라우드 | `cloud.png` |
| CS기초 | `cs.png` |
| 아키텍처 | `architecture.png` |
| 보안 | `security.png` |
| 테스트 | `test.png` |
| 운영 | `ops.png` |
| 기타 / 예외 | `default.png` |

현재 범위에 포함하지 않는 항목:

- 실제 도서별 고유 표지 360개
- 외부 도서 표지 scraping
- S3 upload API
- presigned URL upload
- image resizing server
- image management API

---

## 11. Repository Scope

이 repository는 Moonseo Bookstore의 백엔드 API 구현과 백엔드 기준 dev demo 구성을 다룹니다.

### Included

- 인증 / 인가
- 이메일 인증
- JWT access / refresh token
- Google OAuth2 backend login
- Profile / Address
- Catalog / Search
- Cart
- Order create / read / cancel
- KakaoPay ready / approve / callback / webhook
- 결제 settlement 멱등 처리
- 환불 요청 / 확정
- 재고 차감 / 복구와 inventory ledger
- 대표 조회 Query / Index Audit
- JUnit5 / MockMvc / Testcontainers 기반 테스트
- GitHub Actions CI
- Docker Compose local reproduction
- EC2 / RDS dev API runtime
- CloudFront HTTPS dev demo entrypoint
- EC2 nginx reverse proxy를 통한 frontend/backend 경로 분기
- S3 / CloudFront 기반 thumbnail static asset 제공
- Frontend API handoff 기준

### Out of Scope

현재 프로젝트는 핵심 거래 흐름에 집중하기 위해 아래 항목은 제외했습니다.

- 프론트엔드 애플리케이션 소스
- 배송, 리뷰, 위시리스트 등 커머스 확장 기능
- 관리자 운영 기능 전체
- S3 upload API / 실제 도서 표지 연동
- production-grade 배포 / 모니터링 / 부하 테스트
- KakaoPay production 운영과 webhook signature hardening
- custom domain / WAF / ALB / CD

---

## 12. Related Links

- Project docs: [docs/README.md](./docs/README.md)
- Design decisions: [docs/decisions/README.md](./docs/decisions/README.md)
- Development log: https://velog.io/@seohc0503/series/Moonseo-Bookstore

블로그는 설계 기준, 구현 과정, 학습 내용, 주요 검증 결과를 단계별로 기록한 개발 로그입니다.

---

## 13. Project Summary

Moonseo Bookstore Backend는 기능 수를 넓히는 것보다, 제한된 커머스 범위 안에서 아래 흐름을 끝까지 연결하는 데 집중했습니다.

```text
주문 생성
→ 결제 준비
→ 결제 성공 settlement
→ 재고 차감
→ 주문 조회
→ 환불 요청
→ 환불 완료
→ 재고 복구
```

핵심은 주문 / 결제 / 환불 / 재고의 상태 전이와 데이터 정합성을 설명 가능한 수준으로 구현하는 것입니다.
