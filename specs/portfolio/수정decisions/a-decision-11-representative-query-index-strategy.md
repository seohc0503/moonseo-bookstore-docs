# 대표 조회 쿼리 인덱스 전략
> Representative Query Index Strategy

Moonseo Bookstore Backend는 모든 조회를 한 번에 최적화했다고 설명하지 않고, 반복 사용 가능성이 높고 조건이 명확한 대표 조회 3개를 대상으로 Query / Index Audit를 수행했다.

이 결정은 Catalog 가격 정렬과 내 주문 목록 조회의 실행계획을 확인하고, 해당 조회 조건에 맞는 복합 인덱스를 Flyway migration으로 반영한 기준을 정리한다.

---

## 1. 결정 배경

README와 요구사항 문서에서 공개한 조회 점검 범위는 대표 조회 3개다.

- Catalog price ascending
- Catalog price descending
- My order list

Catalog 목록 조회는 public 도서 탐색 경로이고, 가격 오름차순 / 가격 내림차순 / 최신순 정렬을 제공한다. 내 주문 목록 조회는 로그인한 사용자가 본인의 주문 이력을 최신순으로 확인하는 경로다.

기존 인덱스 구조에서는 가격 정렬과 사용자별 주문 최신순 정렬에서 filesort가 발생할 수 있었다. 따라서 실제 조회 조건과 정렬 조건에 맞춰 복합 인덱스를 추가했다.

---

## 2. 선택한 결정

대표 조회 3개에 대해 다음 인덱스를 추가한다.

| 대상 조회 | 인덱스 | 컬럼 |
|---|---|---|
| Catalog price ascending | `idx_books_sale_price_asc_id_desc` | `books(sale_price ASC, id DESC)` |
| Catalog price descending | `idx_books_sale_price_desc_id_desc` | `books(sale_price DESC, id DESC)` |
| My order list | `idx_orders_user_created_id` | `orders(user_id, created_at DESC, id DESC)` |

인덱스는 `V8__query_indexes.sql` migration으로 반영한다.

```text
V8__query_indexes.sql
```

기존 주문 목록 인덱스인 `idx_orders_user_created`는 새 인덱스가 역할을 포함하므로 제거한다.

---

## 3. 대안과 제외 이유

### 3.1 단일 인덱스로 가격 오름차순 / 내림차순을 모두 설명

`priceAsc`는 `sale_price ASC, id DESC` 정렬이고, `priceDesc`는 `sale_price DESC, id DESC` 정렬이다.

정렬 방향 조합이 다르므로, 각 대표 조회의 실행계획을 명확히 설명하기 위해 오름차순용 인덱스와 내림차순용 인덱스를 분리했다.

### 3.2 Catalog contains 검색까지 B-tree 인덱스로 개선

현재 Catalog 검색은 `title` 또는 `author`에 대한 contains 검색이다.

```text
LIKE '%keyword%'
```

일반 B-tree 인덱스는 contains 검색과 잘 맞지 않는다. 별도 검색 구조가 필요한 영역이므로 이번 Query / Index Audit 대상에서 제외했다.

### 3.3 전체 조회 최적화로 설명

이번 점검은 대표 조회 3개에 한정된다. 모든 조회 API, 모든 검색 조건, 모든 데이터 분포를 대상으로 한 최적화가 아니다.

따라서 문서에서도 대표 조회 3개 기준의 점검으로만 설명한다.

---

## 4. 구현 기준

### 4.1 Catalog price ascending

Catalog 가격 오름차순은 다음 정렬을 사용한다.

```text
salePrice ASC
id DESC
```

이에 맞춰 다음 인덱스를 사용한다.

```text
idx_books_sale_price_asc_id_desc
```

### 4.2 Catalog price descending

Catalog 가격 내림차순은 다음 정렬을 사용한다.

```text
salePrice DESC
id DESC
```

이에 맞춰 다음 인덱스를 사용한다.

```text
idx_books_sale_price_desc_id_desc
```

### 4.3 My order list

내 주문 목록은 로그인한 사용자의 주문만 최신순으로 조회한다.

```text
where orders.user_id = ?
order by created_at DESC, id DESC
```

`created_at`이 같은 row가 있을 수 있으므로 `id DESC`를 보조 정렬키로 둔다. 이에 맞춰 다음 인덱스를 사용한다.

```text
idx_orders_user_created_id
```

### 4.4 측정 범위

측정과 실행계획 확인은 local Docker Compose / MySQL / synthetic data 기준으로 해석한다.

README에 공개한 측정 대상은 다음이다.

```text
Performance books: 20,000
Performance users: 100
Performance orders: 5,000
Measured user orders: 50
```

측정 방식은 대표 조회 API를 반복 호출하고, MySQL `EXPLAIN`으로 실행계획과 filesort 여부를 확인하는 방식이다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- Catalog 가격 오름차순 조회는 `sale_price ASC, id DESC` 정렬 조건에 맞는 인덱스를 가진다.
- Catalog 가격 내림차순 조회는 `sale_price DESC, id DESC` 정렬 조건에 맞는 인덱스를 가진다.
- 내 주문 목록 조회는 `user_id` 필터와 `created_at DESC, id DESC` 정렬 조건을 하나의 복합 인덱스로 설명할 수 있다.
- 기존 `idx_orders_user_created`는 더 구체적인 인덱스로 대체된다.
- contains 검색과 전체 검색 개선은 이번 인덱스 결정과 분리된다.

README에 공개한 요약 결과는 다음 범위에서만 해석한다.

| Target | Before avg / p95 | After avg / p95 | Result |
|---|---:|---:|---|
| Catalog priceAsc | 24.525ms / 33.015ms | 7.137ms / 7.855ms | filesort removed |
| Catalog priceDesc | 21.150ms / 26.579ms | 7.106ms / 8.336ms | filesort removed |
| My order list | 13.576ms / 19.333ms | 8.331ms / 10.411ms | filesort removed |

검증할 때는 다음을 확인한다.

- `V8__query_indexes.sql`에 세 인덱스가 존재하는지
- `idx_orders_user_created`가 제거되는지
- 대표 조회 3개에 대해서만 Query / Index Audit 결과를 설명하는지
- contains 검색, 모든 API, 별도 검색 구조를 현재 인덱스 결정의 결과처럼 설명하지 않는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [확장 보류 범위](../reserved-scope.md)
