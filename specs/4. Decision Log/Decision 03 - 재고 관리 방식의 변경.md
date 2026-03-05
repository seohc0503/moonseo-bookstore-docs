# Decision 03 - 재고 관리 방식의 변경

> 재고 관리 방식 변경 : 원장(Ledger) 기반 재고 관리 도입
> 

### Context

- 초기 설계에서는 `books.stock_qty` 컬럼을 직접 감소시키는 방식으로 재고를 관리하는 방안을 고려했다.
- 주문 발생 시 `UPDATE books SET stock_qty = stock_qty - 1` 형태의 단순 수량 차감 구조였다.

---

### Considerations

- 동시성 측면
    - 트래픽이 집중될 경우 `books` 테이블에 대한 락 경합이 발생할 수 있으며,
        
        상황에 따라 데드락 위험도 존재한다.
        
- 이력 추적 한계
    - 재고 수량이 변경되었을 때, 해당 변경이 주문·관리자 수정·반품 입고 중
        
        어떤 사유로 발생했는지 추적할 근거 데이터가 없다.
        
- 데이터 정합성 및 복구 문제
    - `books` 테이블의 재고 수량 값이 훼손될 경우,
        
        과거 상태를 기반으로 복구할 수 있는 방법이 존재하지 않는다.
        

---

### Decision

- `inventory_ledger`(재고 원장) 테이블을 도입한다.
- 재고 변동이 발생하는 모든 사건을 Insert Only 방식으로 기록한다.
- 현재 재고 수량은 다음 방식으로 산정한다.
    - `현재 재고 = 초기 재고 + SUM(inventory_ledger.change_qty)`
- 재고 변동 사유를 명확히 하기 위해 Reason Code를 정의한다.
    - `ORDER`, `VOID`, `RETURN`, `MANUAL`

---

### Outcome

- 재고 변동 이력을 투명하게 추적할 수 있어,
    
    정산·CS 응대·운영 분석 시 신뢰 가능한 근거 자료로 활용 가능하다.
    
- 재고 변경 시 발생하던 `books` 테이블의 락 부하를
    
    `inventory_ledger` 테이블의 Insert 부하로 분산시킬 수 있다.