# 확장 보류 범위

> Reserved Scope

이 문서는 Moonseo Bookstore Backend의 현재 공개 구현 설명에서 분리한 schema와 기능 후보를 정리한다.

여기 적힌 항목은 현재 구현 완료 범위로 주장하지 않는다. 일부는 초기 migration에 물리 table, column, seed, comment 형태로 남아 있지만, 현재 공개 문서에서는 [현재 논리 스키마](./logical-schema-current.md)와 구분해 읽어야 한다.

---

## 1. 문서 역할

현재 공개 문서의 기준은 주문-결제-환불-재고 정합성을 중심으로 한 백엔드 구현이다.

이 문서는 다음 항목을 짧게 분리해 둔다.

- 현재 구현 설명에서 제외한 schema
- 향후 확장 가능성으로만 남긴 schema
- 초기 설계에서 고려했지만 현재 API / Service 흐름에 연결하지 않은 항목
- 물리 schema에 남아 있어도 구현 완료처럼 설명하면 안 되는 항목

---

## 2. 현재 구현 설명에서 분리한 table / view

### 2.1 배송

| 항목 | 분리 이유 |
|---|---|
| `shipment_status` | 배송 상태 lookup table이지만 현재 주문-결제-환불 흐름의 API / Service 설명 대상이 아니다. |
| `shipments` | 배송 도메인 table이지만 현재 공개 구현 설명에서는 배송 처리 흐름을 다루지 않는다. |

현재 주문 상태는 `PLACED`, `PAID`, `CANCELED`를 사용하고, 결제 이후 취소 / 무효화 / 환불은 `RefundStatus`와 `PaymentStatus`로 표현한다. 배송 상태를 주문 상태 전이에 섞어 설명하지 않는다.

### 2.2 위시리스트 / 리뷰

| 항목 | 분리 이유 |
|---|---|
| `wishlists` | 현재 카탈로그 / 장바구니 / 주문 흐름에 연결된 구현 설명 대상이 아니다. |
| `reviews` | 현재 public catalog 조회와 주문-결제-환불 흐름의 구현 주장에 포함하지 않는다. |

현재 README 기준 핵심은 도서 조회, 장바구니, 주문, 결제, 환불, 재고 원장이다. 위시리스트와 리뷰는 현재 구현 설명에서 제외한다.

### 2.3 공지 / FAQ / 문의

| 항목 | 분리 이유 |
|---|---|
| `notices` | 현재 공개 API 흐름의 핵심 구현 설명 대상이 아니다. |
| `faqs` | 현재 공개 API 흐름의 핵심 구현 설명 대상이 아니다. |
| `inquiry_status` | 문의 상태 lookup이지만 현재 고객센터 처리 흐름을 설명하지 않는다. |
| `inquiries` | 현재 고객센터 요청 / 답변 흐름을 구현 범위로 주장하지 않는다. |
| `inquiry_answers` | 관리자 답변 흐름을 현재 구현 설명에 포함하지 않는다. |

### 2.4 파일 / 관리자 운영 로그

| 항목 | 분리 이유 |
|---|---|
| `files` | 현재 thumbnail은 정적 asset 경로를 사용하며, 파일 업로드 / 관리 API를 구현 범위로 설명하지 않는다. |
| `admin_logs` | 관리자 운영 로그 흐름을 현재 구현 설명에 포함하지 않는다. |

`thumbnail_url`은 Catalog / Cart 응답에서 정적 이미지 asset URL을 전달하기 위한 값이다. 파일 업로드, 이미지 리사이징, 이미지 관리 API를 의미하지 않는다.

### 2.5 매출 통계 view

| 항목 | 분리 이유 |
|---|---|
| `sales_stats` | 결제 / 환불 결과를 기반으로 한 통계 view지만, 현재 공개 문서의 핵심 구현 설명에는 포함하지 않는다. |

현재 성능 관련 설명은 대표 조회 API 3개에 대한 Query / Index Audit로 제한한다. 통계 view를 별도 분석 기능으로 주장하지 않는다.

---

## 3. 현재 구현 설명에서 분리한 column / seed / code 값

### 3.1 `categories.parent_id`

`categories.parent_id`는 self-reference FK column으로 초기 schema에 존재한다.

현재 `Category` Entity와 catalog API 설명은 flat category 기준이다. 따라서 현재 논리 스키마에서는 `parent_id`를 핵심 column으로 설명하지 않는다.

### 3.2 `books.subtitle`

`books.subtitle`는 도서 부제 column으로 초기 schema에 존재한다.

현재 `Book` Entity와 공개 catalog 응답 설명은 `title`, `author`, `publisher`, `published_at`, `price`, `sale_price`, `stock_qty`, `thumbnail_url` 중심이다. `subtitle`은 현재 구현 설명에서 분리한다.

### 3.3 `books.ext_source`, `books.ext_payload`

`books.ext_source`와 `books.ext_payload`는 외부 도서 연동을 고려한 column이다.

현재 catalog data는 bootstrap CSV와 정적 thumbnail asset 경로를 기준으로 관리한다. 외부 도서 import API나 외부 payload 처리 흐름을 현재 구현 범위로 설명하지 않는다.

### 3.4 `refunds.raw_payload`

`refunds.raw_payload`는 초기 schema에 남아 있는 JSON column이다.

현재 `Refund` Entity와 환불 요청 / 완료 Service 흐름은 이 column을 사용하지 않는다. 현재 공개 문서에서는 환불 상태, 환불 금액, 환불 상품, 재고 복구, `VOID` 원장 기록을 중심으로 설명한다.

### 3.5 `payment_methods`의 비활성 seed 값

현재 결제 흐름에서 사용하는 결제수단은 `KAKAOPAY`다.

다음 seed 값은 현재 결제 API / Service 흐름에서 사용하지 않는다.

- `CARD`
- `NAVERPAY`
- `TOSS`

이 값들은 물리 seed로 남아 있어도 현재 결제 구현을 여러 결제수단으로 확장 완료했다는 의미가 아니다.

### 3.6 배송 관련 code 값

다음 값은 배송 도메인과 함께 현재 구현 설명에서 분리한다.

- `shipment_status.code`: `READY`, `SHIPPED`, `DELIVERED`, `RETURNED`
- `shipments.carrier`: `CJ`, `LOGEN`, `POST`, `HANJIN`

### 3.7 문의 관련 code 값

다음 값은 문의 도메인과 함께 현재 구현 설명에서 분리한다.

- `inquiry_status.code`: `PENDING`, `ANSWERED`

### 3.8 파일 owner type 값

다음 값은 파일 관리 도메인과 함께 현재 구현 설명에서 분리한다.

- `files.owner_type`: `NOTICE`, `INQUIRY`, `REVIEW`

### 3.9 `inventory_ledger.reason_code` 확장 값

초기 schema comment에는 `RETURN`, `MANUAL`이 고려 값처럼 남아 있다.

현재 application enum과 Service 흐름은 다음 두 값만 사용한다.

- `ORDER`
- `VOID`

따라서 현재 논리 스키마에서는 `RETURN`, `MANUAL`을 구현된 재고 원장 사유로 설명하지 않는다.

---

## 4. 읽는 기준

이 문서의 항목은 현재 구현 범위와 공개 문서 범위를 분리하기 위한 보조 설명이다.

아래처럼 해석하지 않는다.

- 구현 완료된 API
- 구현 완료된 관리자 기능
- 구현 완료된 배송 / 리뷰 / 문의 도메인
- 실제 도서 표지 업로드 기능
- 여러 결제수단 처리 완료
- 통계 분석 기능 완료

현재 공개 구현 설명은 `logical-schema-current.md`의 schema와 README의 핵심 거래 흐름을 기준으로 읽는다.

---

## 5. 현재 문서 체계와의 관계

| 문서 | 역할 |
|---|---|
| `logical-schema-current.md` | 현재 구현 설명에 포함할 주요 table, column, relation, code 값 정리 |
| `reserved-scope.md` | 현재 구현 설명에서 분리한 schema / seed / 확장 후보 정리 |
| `domain-policy-state-rules.md` | 상태 전이와 접근 경계 규칙 정리 |
| `transaction-consistency-strategy.md` | settlement, 환불 완료, 재고 원장 처리의 트랜잭션 경계 정리 |

`logical-schema-current.md`에서 구현 완료처럼 보일 위험이 있는 항목은 이 문서로 분리한다. 반대로 이 문서의 항목을 README나 이력서의 구현 주장으로 사용하지 않는다.
