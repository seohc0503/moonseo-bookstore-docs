# 주문 상품 가격 스냅샷 저장
> Order Item Price Snapshot

주문 상품은 `books`를 참조하지만, 주문 이후에도 주문 시점의 상품명과 금액을 안정적으로 보여 줄 수 있어야 한다. 따라서 주문 생성 시점의 도서 정보 일부를 `order_items`에 snapshot으로 저장한다.

이 결정은 가격 변경 이력 전체를 관리하기 위한 것이 아니라, 주문 내역, 결제 금액, 환불 금액을 같은 기준으로 설명하기 위한 최소한의 반정규화다.

---

## 1. 결정 배경

`order_items`가 `books`만 참조하고 가격 정보를 따로 저장하지 않으면, 도서 판매가가 변경된 뒤 과거 주문 내역을 조회할 때 주문 당시 금액이 아니라 현재 `books.sale_price`가 노출될 수 있다.

금액 기준은 다음처럼 분리한다.

```text
Cart price snapshot = 장바구니 표시용
Order amount = 주문 생성 시점의 서버 기준 확정 금액
Payment amount = orders.pay_amount
Refund amount = order_items.unit_price × refund quantity
```

특히 `cart_items.price_snapshot`은 장바구니 화면 표시용 값이다. 주문 생성 시 최종 주문 금액은 장바구니 snapshot을 그대로 신뢰하지 않고, 서버가 현재 `books.sale_price` 기준으로 다시 계산한다.

---

## 2. 선택한 결정

주문 생성 시 `OrderItem`에 주문 시점의 상품 정보를 snapshot으로 저장한다.

저장 대상은 다음이다.

| Column | 의미 |
|---|---|
| `title_snapshot` | 주문 시점의 도서 제목 |
| `unit_price` | 주문 시점의 판매가 |
| `qty` | 주문 수량 |
| `subtotal` | `unit_price × qty` |
| `currency` | 금액 통화 |

주문 금액은 서버가 현재 `books.sale_price` 기준으로 계산하고, 그 결과를 `orders.items_amount`, `orders.pay_amount`, `order_items.unit_price`, `order_items.subtotal`로 확정한다.

---

## 3. 대안과 제외 이유

### 3.1 `books.sale_price`만 참조

정규화 관점에서는 단순하지만, 가격 변경 이후 과거 주문 내역과 환불 금액 기준이 흔들릴 수 있다. 주문은 당시 거래 사실을 보존해야 하므로 제외했다.

### 3.2 `cart_items.price_snapshot`을 주문 금액으로 사용

장바구니 snapshot은 표시용 값이다. 사용자가 장바구니에 담은 뒤 도서 가격이 변경될 수 있으므로, 주문 생성 시점에는 서버가 현재 판매가를 다시 확인해야 한다.

### 3.3 가격 변경 이력 전체를 별도 관리

가격 변경 이력 전체를 관리하면 더 많은 분석이 가능하지만, 현재 거래 흐름에서 필요한 것은 주문과 환불 금액 기준의 안정성이다. 따라서 별도 가격 이력 체계가 아니라 주문 상품 snapshot으로 제한한다.

---

## 4. 구현 기준

주문 생성 흐름은 다음 기준을 따른다.

1. 선택한 장바구니 항목이 로그인한 사용자의 항목인지 검증한다.
2. 주문 가능한 도서 상태와 재고를 확인한다.
3. `cart_items.price_snapshot`이 아니라 현재 `books.sale_price` 기준으로 주문 상품 총액을 계산한다.
4. `Order.status = PLACED` 주문을 생성한다.
5. 각 장바구니 항목을 `OrderItem`으로 변환하면서 `title_snapshot`, `unit_price`, `qty`, `subtotal`, `currency`를 저장한다.
6. 선택한 장바구니 항목을 삭제한다.

주문 생성 단계에서는 결제 생성, 재고 차감, `InventoryLedger ORDER` 기록, 환불 생성을 하지 않는다. 재고 차감과 원장 기록은 결제 성공 settlement에서 처리한다.

환불 요청 금액은 `order_items.unit_price × refund quantity`로 계산한다. 따라서 주문 이후 `books.sale_price`가 바뀌더라도 환불 금액은 주문 상품 snapshot 기준으로 유지된다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- 도서 판매가가 변경되어도 과거 주문 상품의 제목과 금액은 주문 당시 기준으로 유지된다.
- 결제 금액은 `orders.pay_amount` 기준으로 연결된다.
- 환불 금액은 `order_items.unit_price × refund quantity` 기준으로 계산된다.
- 장바구니 표시용 가격과 주문 확정 금액의 책임이 분리된다.

검증할 때는 다음을 확인한다.

- 주문 생성 응답과 주문 상세 응답이 `OrderItem` snapshot 기준으로 상품 금액을 반환하는지
- 주문 생성 시 `items_amount`, `pay_amount`, `unit_price`, `subtotal`이 현재 `books.sale_price` 기준으로 계산되는지
- 환불 요청 시 클라이언트 입력 금액이 아니라 서버 계산 금액을 사용하는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [도메인 정책과 상태 전이 규칙](../domain-policy-state-rules.md)
- [트랜잭션 정합성 전략](../transaction-consistency-strategy.md)
- [현재 논리 스키마](../logical-schema-current.md)
