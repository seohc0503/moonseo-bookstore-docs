
````markdown
# Moonseo Bookstore Backend

Java / Spring Boot 기반 온라인 서점 백엔드 프로젝트입니다.

단순 CRUD보다 **주문 생성 → 결제 승인 → 재고 차감 → 환불 → 재고 복구**로 이어지는 커머스 핵심 거래 흐름의 상태 전이와 데이터 정합성을 중심으로 구현했습니다.

이 프로젝트는 2인 팀 프로젝트이며, 본인은 백엔드 전반을 담당했습니다.  
프론트엔드 구현은 별도 담당자가 진행하며, 백엔드는 API 명세, 인증/인가, 도메인 흐름, 결제/환불/재고 정합성, local/dev 실행 경로, CloudFront 기준 API routing과 handoff 문서를 준비했습니다.

---

## 1. Project Overview

Moonseo Bookstore는 온라인 서점 도메인을 대상으로 한 백엔드 프로젝트입니다.

핵심 목표는 기능을 넓게 늘리는 것이 아니라, 아래 거래 흐름을 끝까지 연결하고 그 과정에서 상태 전이와 데이터 정합성을 명확히 관리하는 것이었습니다.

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
````

이 프로젝트에서 가장 중요하게 다룬 문제는 다음입니다.

* 주문 생성과 결제 성공 시점 분리
* 서버 기준 금액 계산
* 결제 승인과 webhook 중복 이벤트 처리
* `transaction_id` 기반 settlement 멱등성
* 결제 성공, 주문 상태 변경, 재고 차감, 원장 기록의 단일 트랜잭션 처리
* 동일 도서 재고 차감 시 동시성 제어
* 부분/전액 환불 시 누적 수량·금액 검증
* 대표 조회 API의 Query / Index Audit

---

## 2. Tech Stack

### Backend

| Category        | Stack                                                     |
| --------------- | --------------------------------------------------------- |
| Language        | Java 17                                                   |
| Framework       | Spring Boot 3                                             |
| Web             | Spring MVC, REST JSON API                                 |
| Security        | Spring Security, JWT, OAuth2 Client                       |
| Persistence     | Spring Data JPA, Hibernate                                |
| Database        | MySQL 8                                                   |
| Migration       | Flyway                                                    |
| Validation      | Bean Validation                                           |
| API Docs        | springdoc-openapi, Swagger UI                             |
| Test            | JUnit 5, Spring Boot Test, MockMvc, Testcontainers        |
| Build           | Gradle                                                    |
| Infra / Runtime | Docker, Docker Compose, EC2, RDS, S3, CloudFront, systemd |
| CI              | GitHub Actions                                            |

---

## 3. Architecture

### 3.1 Dev Demo Architecture

이 프로젝트의 dev demo 구조는 CloudFront를 단일 진입점으로 두고, 정적 파일과 API 요청을 분리해 라우팅하는 형태입니다.

* CloudFront default behavior: S3 private bucket의 frontend static asset
* CloudFront `/api/*` behavior: EC2 Spring Boot API origin
* EC2 Spring Boot API: RDS MySQL 연결
* S3 bucket: CloudFront OAC 뒤에 둠
* Actuator management endpoint는 public API surface로 노출하지 않음

```mermaid
flowchart TD
    User[User / Browser]

    User --> CF[CloudFront HTTPS Entry Point]

    CF -->|default behavior| S3[S3 Private Bucket<br/>Frontend Static Assets<br/>Book Thumbnail Assets]
    CF -->|/api/* behavior| EC2[EC2<br/>Spring Boot API]

    EC2 --> RDS[(RDS MySQL)]

    EC2 -. local/internal .-> Actuator[Actuator<br/>health / info / metrics]

    S3 -. OAC .- CF
```

> 이 구조는 dev demo entrypoint 목적입니다.
> 운영급 CDN 구성, 고가용성 구성, 무중단 배포, WAF, ALB, custom domain 구성은 현재 범위에 포함하지 않았습니다.

---

## 4. Core Domain Flow

### 4.1 Core Transaction Flow

Moonseo Bookstore의 핵심 거래 흐름은 장바구니에서 주문을 만들고, 결제 성공 시 재고를 차감하며, 환불 완료 시 재고를 복구하는 흐름입니다.

```mermaid
flowchart LR
    Cart[Cart<br/>CartItem] --> OrderPlaced[Order<br/>PLACED]

    OrderPlaced --> PaymentReady[Payment<br/>READY]
    PaymentReady --> PaymentSuccess[Payment<br/>SUCCESS]

    PaymentSuccess --> OrderPaid[Order<br/>PAID]
    PaymentSuccess --> StockDecrease[Book Stock<br/>Decrease]
    PaymentSuccess --> OrderLedger[InventoryLedger<br/>ORDER -qty]

    OrderPaid --> RefundRequested[Refund<br/>REQUESTED]
    RefundRequested --> RefundCompleted[Refund<br/>COMPLETED]

    RefundCompleted --> StockRestore[Book Stock<br/>Restore]
    RefundCompleted --> VoidLedger[InventoryLedger<br/>VOID +qty]

    RefundCompleted --> PaymentCanceled{Full Refund?}
    PaymentCanceled -->|Yes| PaymentStatusCanceled[Payment<br/>CANCELED]
    PaymentCanceled -->|No| PaymentStatusSuccess[Payment<br/>SUCCESS 유지]
```

### 4.2 OrderStatus 기준

`OrderStatus`는 결제 전 주문과 결제 성공 상태를 중심으로 관리합니다.

```text
PLACED → PAID
PLACED → CANCELED
```

* `PLACED`: 주문 생성 완료, 결제 전 상태
* `PAID`: 결제 성공 후 상태
* `CANCELED`: 결제 전 주문 취소

결제 성공 이후의 환불은 `OrderStatus`를 다시 `CANCELED`로 되돌리지 않고, `RefundStatus`와 `PaymentStatus`로 표현합니다.

---

## 5. Main Features

## 5.1 Auth / User

* 이메일 인증 기반 회원가입
* 일반 로그인
* JWT access / refresh token
* refresh token rotation
* logout revoke
* Google OAuth2 backend login
* owner-only resource boundary
* 사용자 profile 조회 / 수정
* 사용자 address CRUD
* 기본 배송지 정책

### 인증/인가 기준

* 인증 실패: `401 AUTH_REQUIRED`
* 권한 부족 또는 타인 리소스 접근: `403 FORBIDDEN`
* 리소스 없음: `404 NOT_FOUND`
* 사용자 소유 리소스는 owner-only 기준으로 접근 제어

---

## 5.2 Catalog

* Category 조회
* Book 목록 조회
* Book 상세 조회
* Keyword / category 기반 검색
* pagination / sort
* CSV 기반 private bootstrap importer
* category 기반 placeholder thumbnail URL 제공

### Catalog 정책

* `ON_SALE`, `OUT_OF_STOCK` 도서는 public 목록/검색/상세 대상
* `HIDDEN` 도서는 public 목록/검색/상세에서 제외
* catalog bootstrap은 public/admin API가 아니라 내부 재현 경로로 관리
* thumbnail은 실제 도서별 표지 연동이 아니라 category 기반 placeholder asset

---

## 5.3 Cart

* 사용자별 장바구니 조회
* 장바구니 item 추가
* 수량 변경
* item 삭제
* 동일 도서 중복 추가 시 기존 row 수량 증가
* 장바구니 가격 snapshot 저장

### Cart 가격 정책

장바구니의 `price_snapshot`은 표시용 정보입니다.

실제 주문 금액은 주문 생성 시점에 서버가 현재 `books.sale_price` 기준으로 다시 계산합니다.

```text
Cart price snapshot = 사용자 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

---

## 5.4 Order

* cart 기반 주문 생성
* 주문 목록 조회
* 주문 상세 조회
* 결제 전 주문 취소
* 결제 후 full refund 흐름 연결

### 주문 생성 시 처리하는 것

주문 생성은 하나의 트랜잭션에서 다음을 처리합니다.

* `Order(status = PLACED)` 생성
* 주문 금액 확정
* 배송지 snapshot 저장
* `OrderItem` snapshot 생성
* 선택된 cart item 삭제

### 주문 생성 시 처리하지 않는 것

* Payment row 생성
* 재고 차감
* 환불 생성
* 배송 상태 생성

재고 차감은 주문 생성 시점이 아니라 결제 성공 settlement 시점에 처리합니다.

---

## 5.5 Payment

* KakaoPay ready
* approve
* callback
* webhook
* local / http adapter 경계
* `transaction_id` 기반 settlement 멱등 처리

### Payment ready 정책

* ready 요청에서 amount를 클라이언트 입력으로 받지 않음
* PG 요청 금액은 서버가 `orders.pay_amount`로 결정
* provider ready 성공 시 `transaction_id` 기반 Payment row 생성
* 기존 `READY` payment가 있으면 새 PG ready를 호출하지 않고 기존 READY payment 재사용
* 주문당 `SUCCESS` payment는 최대 1건

---

## 5.6 Refund

* 환불 요청 생성
* 부분 환불 검증
* 전액 환불 검증
* 환불 확정
* 재고 복구
* `InventoryLedger(VOID, +qty)` 기록

### 환불 검증 기준

환불 요청 시 서버는 다음을 검증합니다.

* 환불 대상 payment가 `SUCCESS` 상태인지
* 환불 item이 해당 payment의 order에 속하는지
* 환불 수량이 0보다 큰지
* 주문 상품별 누적 환불 수량이 주문 수량을 초과하지 않는지
* 결제별 누적 환불 금액이 결제 금액을 초과하지 않는지
* `refund.amount == SUM(refund_items.amount)`인지

환불 금액은 클라이언트가 입력하지 않고 서버가 계산합니다.

---

## 6. Payment Settlement & Idempotency

결제 성공 이벤트는 approve, callback, webhook 등 여러 진입점에서 들어올 수 있습니다.

같은 결제 성공 사실이 중복 도착할 경우 다음 문제가 발생할 수 있습니다.

* 재고가 두 번 차감됨
* `InventoryLedger`가 중복 기록됨
* `Payment.SUCCESS`와 `Order.PAID` 반영이 어긋남
* 결제 성공 상태와 재고 상태가 분리됨

이를 막기 위해 approve와 webhook을 같은 settlement path로 합류시키고, `transaction_id`를 기준으로 멱등 처리했습니다.

---

## 6.1 Payment Settlement Sequence

```mermaid
sequenceDiagram
    autonumber

    participant Client
    participant KakaoPay
    participant PaymentAPI as Payment API
    participant Settlement as Settlement Service
    participant Payment as Payment
    participant Order as Order
    participant Book as Book Stock
    participant Ledger as InventoryLedger

    Client->>PaymentAPI: payment ready request
    PaymentAPI->>KakaoPay: ready(orderNo, amount)
    KakaoPay-->>PaymentAPI: transaction_id, redirect_url
    PaymentAPI-->>Client: redirect_url

    Client->>KakaoPay: approve payment
    KakaoPay-->>PaymentAPI: approve callback / approve request

    KakaoPay-->>PaymentAPI: webhook(optional duplicate event)

    PaymentAPI->>Settlement: settle(transaction_id, amount)

    Settlement->>Payment: find by transaction_id with lock
    Settlement->>Payment: check idempotency / conflict

    alt already SUCCESS with same transaction
        Settlement-->>PaymentAPI: return settled result
    else not settled
        Settlement->>Order: change status to PAID
        Settlement->>Book: lock target Book rows
        Settlement->>Book: decrease stock
        Settlement->>Ledger: record ORDER ledger
        Settlement->>Payment: change status to SUCCESS
        Settlement-->>PaymentAPI: return settled result
    end
```

### 핵심 정책

* `transaction_id`를 settlement 멱등 키로 사용
* 동일 거래의 중복 성공 요청은 현재 settled result 반환
* 동일 거래 중복 요청에서 상태, 금액, 재고, 원장을 다시 반영하지 않음
* 같은 `transaction_id`가 다른 주문/금액/상태로 해석되면 충돌 처리
* 결제 성공 처리 시 Payment, Order, Stock, InventoryLedger를 하나의 정합성 단위로 처리

---

## 7. Transaction Consistency

결제 성공 settlement는 다음을 하나의 트랜잭션 정합성 단위로 묶습니다.

```text
Payment.status = SUCCESS
Order.status = PAID
Book.stockQty 차감
InventoryLedger(reason = ORDER, quantity = -qty)
```

이 경계를 분리하지 않는 이유는 다음과 같습니다.

* Payment는 성공했는데 Order가 `PLACED`로 남는 상태 방지
* Order는 `PAID`인데 재고가 차감되지 않는 상태 방지
* 재고는 차감됐는데 원장 기록이 없는 상태 방지
* 중복 결제 성공 이벤트에서 재고/원장 중복 반영 방지

환불 완료 시에도 재고 복구와 원장 기록을 함께 처리합니다.

```text
Refund.status = COMPLETED
Book.stockQty 복구
InventoryLedger(reason = VOID, quantity = +qty)
Full refund이면 Payment.status = CANCELED
Partial refund이면 Payment.status = SUCCESS 유지
Order.status = PAID 유지
```

---

## 8. Stock Concurrency

결제 settlement에서는 두 종류의 동시성 문제가 있습니다.

### 8.1 동일 Payment 중복 settlement

approve와 webhook이 같은 결제에 대해 중복 도착할 수 있습니다.

이 문제는 Payment row lock과 `transaction_id` 기반 멱등 처리로 방어합니다.

### 8.2 동일 Book 재고 차감 경쟁

서로 다른 주문/결제가 같은 도서의 재고를 동시에 차감할 수 있습니다.

이 문제는 Payment lock만으로는 충분하지 않기 때문에, 차감 대상 Book row에 pessimistic lock을 적용했습니다.

```text
Payment lock
→ 동일 Payment 중복 settlement 방지

Book row lock
→ 동일 Book 재고 차감 경쟁 방지
```

이렇게 책임을 분리해, 동일 결제 중복 처리와 동일 도서 재고 차감 경쟁을 각각 다른 경계에서 다루도록 했습니다.

---

## 9. Query / Index Audit

대표 조회 API를 대상으로 실행계획과 반복 측정을 확인하고, 조회 조건에 맞는 복합 인덱스를 Flyway migration으로 반영했습니다.

대상은 다음 3개입니다.

* Catalog price ascending
* Catalog price descending
* My order list

측정 범위는 다음과 같습니다.

* local Docker Compose
* MySQL 8
* synthetic data
* production traffic 기준 아님
* page 0
* size 50
* warmup 3
* runs 30

### 9.1 Result Summary

| Target            |    Before avg / p95 |    After avg / p95 | Result      |
| ----------------- | ------------------: | -----------------: | ----------- |
| Catalog priceAsc  | 24.525ms / 33.015ms |  7.137ms / 7.855ms | filesort 제거 |
| Catalog priceDesc | 21.150ms / 26.579ms |  7.106ms / 8.336ms | filesort 제거 |
| My order list     | 13.576ms / 19.333ms | 8.331ms / 10.411ms | filesort 제거 |

### 9.2 Added Indexes

Flyway migration:

```text
V8__query_indexes.sql
```

Indexes:

```sql
idx_books_sale_price_asc_id_desc
idx_books_sale_price_desc_id_desc
idx_orders_user_created_id
```

contains 검색은 B-tree 인덱스 개선 대상으로 무리하게 포함하지 않았습니다.
이번 Query / Index Audit은 전체 검색 최적화가 아니라 대표 조회 경로의 실행계획 점검과 인덱스 보강입니다.

---

## 10. API Overview

상세 API 명세는 Swagger UI와 별도 handoff 문서를 기준으로 확인합니다.
이 README에서는 주요 API 경계만 요약합니다.

### 10.1 Public API

| Domain  | Description                                        |
| ------- | -------------------------------------------------- |
| Health  | `/api/health`                                      |
| Auth    | email verification, signup, login, refresh, logout |
| OAuth2  | Google OAuth2 login                                |
| Catalog | category, book list, book detail, search           |
| Payment | callback, webhook                                  |

### 10.2 Authenticated API

| Domain  | Description                       |
| ------- | --------------------------------- |
| Profile | 본인 profile 조회 / 수정                |
| Address | 본인 address CRUD                   |
| Cart    | 본인 cart 조회 / item 추가 / 수량 변경 / 삭제 |
| Order   | 본인 주문 생성 / 목록 / 상세 / 취소           |
| Refund  | 본인 결제에 대한 환불 요청                   |

### 10.3 Admin API

`/api/admin/**` 경계는 `ADMIN` role이 필요합니다.
현재 프로젝트에서는 admin 운영 기능 전체가 아니라 admin boundary 확인 수준으로 제한했습니다.

---

## 11. Local Run

Docker Compose로 Spring Boot app과 MySQL을 함께 실행할 수 있습니다.

> 실제 secret/env 값은 repository에 포함하지 않습니다.
> 실행 전 local 환경에 맞는 env 파일을 준비해야 합니다.

### 11.1 Requirements

* Java 17
* Docker
* Docker Compose
* MySQL client optional

### 11.2 Run with Docker Compose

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

management port는 local/dev 확인 용도이며, public API surface로 노출하지 않는 것을 기준으로 합니다.

---

## 12. API Docs

Swagger UI와 OpenAPI JSON을 제공합니다.

```text
Swagger UI: /swagger-ui/index.html
OpenAPI JSON: /v3/api-docs
```

환경에 따라 base URL은 local 또는 dev demo entrypoint 기준으로 달라질 수 있습니다.

---

## 13. Dev Demo Entrypoint

CloudFront 기준 dev demo entrypoint를 구성했습니다.

구조는 다음과 같습니다.

```text
CloudFront
├─ default behavior → S3 static assets
└─ /api/* behavior → EC2 Spring Boot API

EC2 Spring Boot API
└─ RDS MySQL
```

API smoke 예시:

```text
/api/health
/api/catalog/books?page=0&size=10&sort=newest
```

현재 이 구조는 frontend build output 업로드 후 같은 CloudFront URL에서 UI와 API를 확인할 수 있도록 준비한 dev demo entrypoint입니다.

주의:

* frontend production build output은 별도 담당자가 준비합니다.
* 이 repository는 백엔드 API와 dev demo 연동 기준에 초점을 둡니다.
* CloudFront root page는 frontend build output 반영 전 placeholder일 수 있습니다.
* custom domain, WAF, ALB, CD, 운영 모니터링은 현재 범위에 포함하지 않았습니다.

---

## 14. Scope

### 14.1 Included

* 회원가입 / 로그인
* 이메일 인증
* JWT access / refresh
* refresh token rotation
* logout revoke
* Google OAuth2 backend login
* owner-only resource boundary
* profile / address
* catalog / search
* cart
* order create / read / cancel
* KakaoPay ready / approve / callback / webhook
* payment settlement idempotency
* refund request / finalization
* inventory ledger
* stock concurrency control
* Query / Index Audit
* Docker Compose local reproduction
* GitHub Actions 최소 build/test
* EC2 / RDS dev deployment
* CloudFront / S3 / EC2 API routing 기반 dev demo entrypoint
* API handoff 문서

### 14.2 Intentionally Out of Scope

아래 항목은 현재 프로젝트의 집중 범위에서 제외했습니다.

* 배송 상태 전이
* 관리자 운영 기능 전체
* 리뷰
* 위시리스트
* 공지 / FAQ / 문의
* Direct buy
* 외부 도서 import API
* S3 file upload API
* presigned URL upload
* 이미지 리사이징
* 실제 도서별 표지 연동
* QueryDSL
* FULLTEXT / search engine
* Redis
* Kafka
* CD
* Docker registry / image push workflow
* Terraform
* Kubernetes
* ALB
* WAF
* custom domain
* production monitoring
* APM / tracing / alerting
* provider signature verification hardening
* production payment operation
* production load test

---

## 15. Team & Ownership

이 프로젝트는 2인 팀 프로젝트입니다.

| Role     | Responsibility |
| -------- | -------------- |
| Backend  | 본인 담당          |
| Frontend | 별도 담당자         |

본인이 담당한 범위:

* 백엔드 요구사항 정리
* 도메인 정책 및 상태 전이 규칙 정리
* DB schema / Flyway migration
* Spring Boot API 구현
* 인증 / 인가 / owner-only boundary
* 주문 / 결제 / 환불 / 재고 흐름 구현
* KakaoPay ready / approve / callback / webhook 경계 구현
* payment settlement 멱등 처리
* 재고 동시성 보강
* Query / Index Audit
* GitHub Actions CI
* Docker Compose local reproduction
* EC2 / RDS dev deployment
* CloudFront / S3 / EC2 API routing
* frontend API handoff 문서 작성

프론트엔드 화면 구현과 production build output 생성은 별도 담당자가 진행합니다.

---

## 16. Related Documents

설계와 의사결정 근거는 별도 docs repository에 정리했습니다.

대표 문서:

* 요구사항 명세
* logical schema
* domain policy / state rules
* transaction consistency strategy
* status code spec
* KakaoPay ready / approve contract
* Decision Logs
* frontend API handoff
* ops runtime context

---

## 17. Development Notes

프로젝트 진행 과정 일부는 개발 기록으로 정리했습니다.

* 요구사항 정리
* 상태 전이와 도메인 정책
* JPA 학습
* OSIV OFF와 조회 전략
* KakaoPay ready / approve / webhook
* refund validation
* inventory ledger
* stock concurrency
* Query / Index Audit

블로그 글은 고품질 기술 아티클 모음이라기보다, 프로젝트 진행 과정과 복습 기록에 가깝습니다.

---

## 18. Summary

Moonseo Bookstore는 Java / Spring Boot 기반 온라인 서점 백엔드 프로젝트입니다.

이 프로젝트는 기능 수를 넓히기보다, 커머스 핵심 거래 흐름에서 상태와 데이터가 어긋나기 쉬운 지점을 중심으로 구현했습니다.

핵심적으로 다룬 문제는 다음입니다.

```text
주문 생성과 결제 성공 시점 분리
서버 기준 금액 계산
approve / webhook 중복 이벤트 처리
transaction_id 기반 settlement 멱등성
Payment / Order / InventoryLedger / 재고 차감의 단일 트랜잭션 처리
Payment lock과 Book row lock 책임 분리
환불 누적 수량·금액 검증
환불 완료 시 재고 복구와 VOID 원장 기록
대표 조회 API의 Query / Index Audit
```

이 프로젝트의 강점은 기술 스택을 많이 나열하는 것이 아니라, 주문-결제-환불-재고로 이어지는 거래 흐름에서 정합성, 멱등성, 동시성, 조회 실행계획을 실제 구현과 문서로 연결한 점입니다.
