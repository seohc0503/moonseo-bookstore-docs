# 4. DDL Pre-Validation Report (V1-V2)

## 목적

- Physical ERD 및 DDL(V1, V2)에 정의한 핵심 제약 사항이
    
    문서 수준이 아닌 DB 레벨에서 실제로 강제되는지 사전 검증한다.
    
- ‘설계상 불가능’으로 정의한 주요 케이스들이
    
    애플리케이션 로직 이전 단계(DB 단) 에서 차단되는지 확인한다.
    

---

## 검증 환경

- MySQL (Local)
- 빈 스키마 생성 후 검증 수행
- Flyway 미사용
    
    (V1, V2 DDL을 **직접 실행**하여 순수 스키마/제약 검증에 집중)
    

---

## 검증 범위

### 1. 스키마 생성 검증

- `V1__init.sql` 전체 실행
- `V2__seed_lookups.sql` 전체 실행

결과

- 모든 테이블 정상 생성
- Lookup 테이블(user_status, book_status, order_status,
    
    shipment_status, inquiry_status, payment_methods) 데이터 정상 삽입
    
- FK / UNIQUE / generated column 포함하여 DDL 실행 중 오류 없음

---

### 2. 제약 조건 실제 반영 여부 확인

다음 제약들이 DB에 실제로 존재하며 의도대로 동작함을 확인했다.

### (1) 결제 관련 핵심 제약

- `payments(transaction_id)` UNIQUE
    - 동일 PG 트랜잭션 중복 저장 방지
- `payments(order_id, success_flag)` UNIQUE
    - 주문당 success_flag = true 인 결제는 1건만 허용
    - FAILED 결제는 복수 건 존재 가능

### (2) 사용자 기본 배송지 제약

- `user_address(user_id, is_default_shipping_flag)` UNIQUE
    - 사용자당 기본 배송지 1개만 허용
    - 기본 배송지 자동 해제는 서비스 책임

### (3) 주문/출고 구조 제약

- `shipments.order_id` UNIQUE
    - 주문당 출고(Shipment) 1건 고정

### (4) 주문 금액 생성 컬럼

- `orders.pay_amount`
    - `items_amount + shipping_fee − discount_amount`
        
        generated column으로 자동 계산됨을 확인
        

### (5) FK 방향성 및 삭제 정책

- 모든 FK는 하위 → 상위 방향
- 순환 참조 없음
- 모든 FK에 `ON DELETE RESTRICT` 적용됨을 확인

---

### 3. 정상 시나리오 INSERT 검증

다음 흐름을 실제 INSERT 순서로 검증했다.

- 사용자 생성
- 카테고리 / 도서 생성
- 장바구니 생성
- 주문 생성
- 주문 아이템 생성

**결과**

- FK 제약으로 인한 차단 없음
- 설계한 생성 순서가 실제 DB 레벨에서 문제없이 수행됨
- 주문 생성 시 `pay_amount` 자동 계산 정상 동작

---

### 4. 실패 시나리오 차단 검증

의도적으로 **설계상 불가능한 케이스**를 실행하여

DB 레벨에서 차단되는지 확인했다.

### (1) 동일 주문에 success_flag = true 결제 2회 시도

- 첫 번째 SUCCESS 결제 INSERT → 정상
- 두 번째 success_flag = true 결제 INSERT → UNIQUE(order_id, success_flag) 위반 발생

### (2) 동일 사용자에 기본 배송지 2개 시도

- 첫 번째 기본 배송지 INSERT → 정상
- 두 번째 기본 배송지 INSERT → **복합 UNIQUE 위반 발생**

**결과**

- 모든 실패 케이스가 **애플리케이션 로직 이전 단계(DB)** 에서 정상적으로 차단됨
- 핵심 비즈니스 불변식이 DB 차원에서 보장됨을 확인

---

## 결론

- V1, V2 DDL은 설계 문서의 핵심 의도를 **정확하게 DB에 반영**하고 있다.
- 주문·결제·배송·주소 등 **중요 비즈니스 제약이 DB 레벨에서 강제됨**을 검증 완료했다.
- 이후 Phase에서는 **“DB 무결성은 이미 보장된다”는 전제 하에**
    
    애플리케이션 레이어의 상태 전이·도메인 로직 구현에 집중할 수 있다.