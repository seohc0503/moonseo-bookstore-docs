# Decision 11 - 대표 조회 쿼리 인덱스 전략

> **대표 조회 쿼리의 필터 / 정렬 조건에 맞춰 복합 인덱스를 구성하고, contains 검색은 B-tree 인덱스 개선 대상에서 제외한다.**
> 

### Context

- Catalog 목록 조회는 공개 상품 탐색의 핵심 조회 경로이며, 가격 오름차순 / 가격 내림차순 / 최신순 정렬을 제공한다.
- 내 주문 목록 조회는 사용자별 주문 이력을 최신순으로 확인하는 핵심 조회 경로다.
- 기존 인덱스 구조에서는 Catalog 가격 정렬 조회에서 `books` 전체 스캔과 filesort가 발생했다.
- 내 주문 목록 조회는 `user_id` 조건 인덱스는 사용했지만, 실제 정렬 조건인 `created_at DESC, id DESC` 전체를 인덱스로 해결하지 못해 filesort가 남았다.
- Catalog 검색은 `title` / `author`에 대한 contains 검색 구조를 사용하고 있어, 일반 B-tree 인덱스만으로 개선 대상을 확정하기 어렵다.

---

### Considerations

- **대표 조회 경로 우선**
    - 모든 조회 API를 한 번에 최적화하기보다, 공개 Catalog 목록과 내 주문 목록처럼 반복 사용 가능성이 높고 설명 가능한 조회 경로를 우선한다.
    - Catalog 가격 정렬과 내 주문 목록은 필터 / 정렬 조건이 명확해 인덱스 설계 기준을 세우기 좋다.
- **실제 정렬 조건 반영**
    - Catalog 가격 오름차순은 `sale_price ASC, id DESC` 정렬을 사용한다.
    - Catalog 가격 내림차순은 `sale_price DESC, id DESC` 정렬을 사용한다.
    - 두 정렬은 방향 조합이 다르므로 하나의 인덱스로 두 조건을 모두 정확히 대체하기는 어렵다.
- **안정적인 페이지네이션**
    - 내 주문 목록은 `created_at DESC`만으로 정렬하면 동일 시각 row가 존재할 때 페이지 순서가 불안정해질 수 있다.
    - `id DESC`를 보조 정렬키로 함께 사용해 동일 `created_at` 값에 대한 순서를 확정한다.
    - 따라서 인덱스도 `user_id`, `created_at DESC`, `id DESC` 순서로 실제 조회 조건에 맞춘다.
- **중복 인덱스 최소화**
    - 새 주문 목록 인덱스는 기존 `user_id, created_at DESC` 인덱스의 역할을 포함한다.
    - 동일한 leading column을 가진 중복 인덱스를 계속 유지하면 쓰기 비용과 저장 공간이 불필요하게 증가할 수 있다.
- **검색 구조의 한계 인정**
    - Catalog 검색은 `LIKE '%keyword%'` 형태의 contains 검색이다.
    - 일반 B-tree 인덱스는 contains 검색과 잘 맞지 않는다.
    - 검색 구조 개선은 별도 검색 전략이 필요하므로, 현재 인덱스 조정 범위에서는 제외한다.

---

### Decision

- **Catalog 가격 오름차순 조회를 위한 복합 인덱스를 추가한다.**
    - `idx_books_sale_price_asc_id_desc`
    - 대상 컬럼은 `books(sale_price ASC, id DESC)`로 둔다.
    - 인덱스 순서를 `priceAsc`의 `sale_price ASC, id DESC` 정렬 조건에 맞춘다.
- **Catalog 가격 내림차순 조회를 위한 복합 인덱스를 추가한다.**
    - `idx_books_sale_price_desc_id_desc`
    - 대상 컬럼은 `books(sale_price DESC, id DESC)`로 둔다.
    - 인덱스 순서를 `priceDesc`의 `sale_price DESC, id DESC` 정렬 조건에 맞춘다.
- **내 주문 목록 조회를 위한 복합 인덱스를 추가한다.**
    - `idx_orders_user_created_id`
    - 대상 컬럼은 `orders(user_id, created_at DESC, id DESC)`로 둔다.
    - 사용자별 주문 필터와 최신순 정렬 조건을 함께 반영한다.
- **기존 주문 목록 인덱스는 새 인덱스로 대체한다.**
    - 기존 `idx_orders_user_created`는 `orders(user_id, created_at DESC)` 구조다.
    - 새 인덱스가 기존 인덱스의 역할을 포함하므로, 새 인덱스 생성 후 기존 인덱스를 제거한다.
- **Catalog 최신순 조회는 별도 인덱스 추가 대상에서 제외한다.**
    - 최신순 조회는 `id DESC` 기준으로 처리되며, 기본키 역방향 스캔으로 충분히 처리 가능하다.
- **Catalog contains 검색은 B-tree 인덱스 개선 대상에서 제외한다.**
    - `title` / `author` contains 검색은 현재 구조를 유지한다.
    - 별도 검색 전략은 현재 인덱스 조정 범위에 포함하지 않는다.

---

### Outcome

- Catalog 가격 오름차순 조회는 `sale_price ASC, id DESC` 정렬 인덱스를 사용해 전체 스캔과 filesort를 피할 수 있다.
- Catalog 가격 내림차순 조회는 `sale_price DESC, id DESC` 정렬 인덱스를 사용해 전체 스캔과 filesort를 피할 수 있다.
- 내 주문 목록 조회는 사용자 조건과 `created_at DESC, id DESC` 정렬을 하나의 복합 인덱스로 처리할 수 있다.
- 기존 `user_id, created_at DESC` 인덱스는 더 구체적인 주문 목록 인덱스로 대체되어 중복 인덱스가 줄어든다.
- 최신순 Catalog 조회는 기존 기본키 역방향 스캔 기준을 유지한다.
- contains 검색은 일반 B-tree 인덱스 조정 범위에서 제외되어, 검색 구조와 목록 정렬 인덱스 설계의 책임이 분리된다.
