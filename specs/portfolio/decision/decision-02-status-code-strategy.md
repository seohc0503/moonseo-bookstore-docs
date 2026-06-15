# Decision 02 - 상태 코드 관리 전략 이원화

> **상태 코드(Status Code) 관리 전략 이원화**
> 

### Context

- User, Book, Order, Payment, Refund, Inventory 등 여러 도메인에서 공통적으로 상태(Status) 값을 관리해야 한다.
- 상태를 DB Lookup Table로 관리할지, 애플리케이션 Enum으로 관리할지에 대한 기준이 필요했다.

---

### Considertations

- **Lookup Table 일괄 적용 시**
    - 결제 실패와 같은 단순 시스템 상태까지 테이블로 관리하게 된다.
    - 불필요한 Join 비용이 발생하고, 상태 관리가 과도하게 복잡해진다.
- **Enum String 일괄 적용 시**
    - 도서/주문 상태처럼 확장 가능성이 있는 비즈니스 상태를 코드로만 관리하게 된다.
    - DB 레벨에서의 무결성 검증(FK)이 어렵고, 통계·집계 쿼리가 복잡해진다.

---

### Decision

- 상태의 성격에 따라 관리 전략을 이원화 한다.

**1. Lookup Table + FK 참조**

- 비즈니스 로직의 핵심이며, 확장 가능성이 있는 상태
- DB 제약조건을 통해 무결성을 보장해야 하는 경우
- 대상:
    - `UserStatusCode`
    - `BookStatusCode`
    - `OrderStatusCode`

**2. Enum String (애플리케이션 관리)**

- 시스템 로직에 가깝거나 외부 의존성(PG사 등)이 강한 고정 상태
- 상태 확장 가능성이 낮고, 코드 레벨에서 충분히 통제가 가능한 경우
- 대상:
    - `PaymentStatus`
    - `RefundStatus`
    - `InventoryReasonCode`

---

### Out of Scope: Non-status Code

- 본 결정은 상태 코드 관리 전략에 한정한다.
- 상태 전이나 도메인 생명주기와 무관한 행위/권한 코드는 본 결정의 적용 대상에서 제외한다.

---

### Outcome

- 데이터 무결성이 중요한 도메인은 DB 제약조건으로 보호할 수 있다.
- 시스템 성격이 강한 상태는 개발 및 운영 복잡도를 낮출 수 있다.
- 상태 코드와 비상태 코드의 경계를 명확히 하여, 도메인 모델의 책임과 역할을 분리할 수 있다.
