# JPA OSIV OFF 및 조회 최적화 기준
> JPA OSIV OFF & Query Optimization Criteria

Moonseo Bookstore Backend는 JPA OSIV를 끄고, 응답에 필요한 연관 데이터 조회와 DTO 조립을 Service transaction 안에서 마무리하는 방식을 사용한다.

이 결정은 모든 지연 로딩 문제를 제거했다는 의미가 아니라, 조회 책임의 경계를 Service layer로 고정하고 대표 조회에 한해 Query / Index Audit를 수행한 기준을 정리한다.

---

## 1. 결정 배경

OSIV가 켜져 있으면 Service transaction이 끝난 뒤에도 Controller 또는 응답 직렬화 과정에서 지연 로딩이 발생할 수 있다. 이 경우 쿼리 실행 위치가 응답 처리 구간으로 밀려나고, 조회 책임과 성능 문제의 원인을 추적하기 어려워진다.

프로젝트의 핵심 목표는 주문-결제-환불-재고 흐름의 상태 전이와 데이터 정합성을 설명 가능한 수준으로 유지하는 것이다. 조회 역시 어떤 transaction 안에서 어떤 데이터를 준비하는지 명확해야 한다.

---

## 2. 선택한 결정

JPA OSIV를 OFF로 고정한다.

```yaml
spring:
  jpa:
    open-in-view: false
```

조회 API는 다음 기준을 따른다.

1. Service method에 transaction 경계를 둔다.
2. 응답에 필요한 연관관계는 Service transaction 안에서 준비한다.
3. Controller나 JSON 직렬화 과정에서 지연 로딩에 의존하지 않는다.
4. 필요한 경우 repository query, fetch join, `@EntityGraph`, DTO 조립을 조합한다.
5. Query / Index Audit는 대표 조회 3개로 제한한다.

대표 조회 점검 대상은 다음이다.

- Catalog price ascending
- Catalog price descending
- My order list

측정과 점검은 local Docker Compose / MySQL / synthetic data 기준으로 해석한다.

---

## 3. 대안과 제외 이유

### 3.1 OSIV ON 유지

응답 생성 중 지연 로딩이 동작할 수 있어 단기적으로는 편해 보인다. 하지만 transaction 외부에서 DB 접근이 발생할 수 있고, 조회 책임이 Controller / 직렬화 구간으로 번진다. 조회 경계를 명확히 하기 어렵기 때문에 제외했다.

### 3.2 모든 연관관계를 EAGER로 전환

지연 로딩 문제를 단순하게 피할 수 있지만, 필요하지 않은 관계까지 항상 조회될 수 있다. API별 필요한 데이터가 다르므로 전역 EAGER 전략은 제외했다.

### 3.3 전체 조회 최적화 완료로 설명

현재 점검은 대표 조회 3개에 한정되어 있다. 모든 API, 모든 검색 조건, 모든 데이터 분포를 포괄한 최적화로 설명하지 않는다.

---

## 4. 구현 기준

조회 구현은 다음 방식으로 조합한다.

### 4.1 Catalog 조회

카탈로그 목록과 상세 조회는 공개 노출 가능한 도서 상태만 대상으로 한다.

- `ON_SALE`, `OUT_OF_STOCK` 도서를 공개 조회 대상으로 사용한다.
- `HIDDEN` 도서는 공개 목록 / 상세 / 검색에서 제외한다.
- `category`, `status`는 응답에 필요하므로 repository 조회에서 함께 준비한다.
- `priceAsc`, `priceDesc`, `newest` 정렬을 지원한다.

### 4.2 주문 조회

주문 목록과 주문 상세는 로그인한 본인의 주문만 조회한다.

- 주문 목록은 `Order.status`를 함께 준비해 summary 응답을 만든다.
- 주문 상세는 `Order`, `User`, `OrderStatus`, `OrderItem`, `Book`을 필요한 범위에서 함께 조회한다.
- 응답은 `OrderItem` snapshot 기준의 제목, 단가, 수량, 소계를 사용한다.

### 4.3 대표 조회 인덱스

대표 조회 API 실행계획 점검 결과를 바탕으로 다음 인덱스를 추가한다.

```text
idx_books_sale_price_asc_id_desc
idx_books_sale_price_desc_id_desc
idx_orders_user_created_id
```

이 인덱스는 대표 조회 3개의 정렬 / 필터 조건을 대상으로 한다. 별도 검색 엔진 도입이나 모든 검색 조건의 최적화를 의미하지 않는다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- Controller 계층에서 지연 로딩에 의존하지 않는다.
- 응답에 필요한 데이터 준비 위치가 Service transaction 안으로 고정된다.
- 조회 최적화 설명 범위가 대표 조회 3개로 제한된다.
- Query / Index Audit 결과가 현재 README와 요구사항 문서의 범위와 일치한다.

검증할 때는 다음을 확인한다.

- `spring.jpa.open-in-view=false` 설정이 유지되는지
- 조회 Service가 `@Transactional(readOnly = true)` 안에서 DTO 응답에 필요한 데이터를 준비하는지
- repository query 또는 `@EntityGraph`가 응답에 필요한 연관관계를 준비하는지
- Query / Index Audit 대상이 Catalog price ascending, Catalog price descending, My order list로 제한되어 설명되는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [확장 보류 범위](../reserved-scope.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
