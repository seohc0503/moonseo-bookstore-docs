# Release Scope

> **Release Scope (R1 = v0.1 ~ v1.0)**
> 

## 0) 우선순위 등급

- **S(승부 포인트, 깊게)**: 재현/검증/근거(테스트·로그·정책)까지 남김
- **A(필수, 제품 최소선)**: 빠지면 완성도 하락. 다만 깊이는 S만큼 안 감
- **B(존재/최소 정책 증명)**: “구현은 했네” + 문서 일관성 유지용. 깊이 투자 금지
- **Backlog(명시적 제외)**: 문서에 있더라도 R1에서는 제외(README에 “릴리즈 계획”으로만)

---

## 1) Core 도메인(금전/재고/상태/운영)

### 주문/결제/웹훅/멱등성 **[S]**

**포함(깊게)**

- KakaoPay **ready/approve**
- **Webhook 수신** + `raw_payload` 저장 + 최소 검증(가능한 범위)
- **멱등성 방어**
    - `payments.transaction_id UNIQUE`
    - 동일 승인/웹훅 중복 유입 시 **데이터 불변**(성공 1회 + 이후 안전 실패/무시)
- 주문 상태 전이(정책): **PLACED → PAID**
- 실패 시나리오 1~2개는 **재현 + 회귀 고정**(postman/테스트로 반복 가능)

**제외/축소**

- 복수 PG/결제수단 다변화
- 결제 UI/대시보드

---

### 환불(부분환불) **[S]**

**포함(깊게)**

- `refunds` + **`refund_items`(부분환불)**
- 검증 규칙(필수)
    - 누적 환불 qty ≤ 주문 qty
    - `refund.amount == sum(refund_items.amount)`
    - 총 환불 누적 ≤ 결제금액
- 상태: **REQUESTED → PROCESSING → COMPLETED/FAILED**
- COMPLETED 확정 시
    - 재고 원장 **RETURN 기록**(환불/반품 성격)
    - 멱등 처리(중복 확정/중복 콜에도 결과 불변)

**제외/축소**

- 완전 자동 환불(복잡한 자동화)
- 환불 사유 체계/고객 커뮤니케이션 확장

---

### 재고(InventoryLedger) + 동시성 **[S]**

**포함(깊게)**

- 결제 SUCCESS 시 **ORDER 차감**
- **결제 전 취소(PLACED→CANCELED)**: **InventoryLedger 없음**
- **결제 SUCCESS 이후, 출고(Shipment 생성) 전 무효화/전액환불**: **VOID(+qty)**
- **배송 후 반품/환불**: **RETURN(+qty)**
- 수동 조정 **MANUAL**
- 불변식: **재고 음수 불가**(서비스 레벨 보장)
- **동시성 재현 테스트** → 락(비관/낙관/분산락 중 1) 적용 → **반복 통과(Flaky 제거)**

**제외/축소**

- Redis/Redisson “강제 도입” 없음(선택한 1개 방식만)
- 재고 예약/홀드(예약 정책) 없음

---

### 배송(Shipment) 상태전이 **[A(상태정합성 때문에 S 근접)]**

**포함**

- 주문당 shipment 1개, 초기 **READY**
- 상태 전이: **READY → SHIPPED → DELIVERED, DELIVERED → RETURNED**
- `carrier`/`tracking_no` 업데이트
- 불허 전이 차단(**STATE_INVALID**)

**제외/축소**

- 택배사 트래킹 API 연동
- 다중 배송/부분 배송

---

### 성능 1건(측정→개선→재측정) **[S]**

**포함**

- 타겟 1개 고정(예: 주문 상세 / 관리자 주문 조회)
- 개선 전 지표 확보(쿼리 수 or 시간 중 1)
- fetch join/entity graph/batch 등 1개 적용
- 개선 후 지표 기록(전/후 수치)

**제외/축소**

- 전 구간 최적화
- 캐시 계층 도입

---

### 통계(sales_stats) **[A]**

**포함**

- DB VIEW(sales_stats) 기반 **read-only Admin API 1~2개**
    - 일별 매출(from/to)
    - Top N 도서(from/to, limit)

**제외/축소**

- 차트/UI/대시보드 화면
- 별도 집계 배치(뷰만 사용)

---

## 2) Auth/보안/공통 규약

### 이메일 인증 + JWT + RTR **[A]**

**포함**

- 이메일 인증(send/confirm) 선행
- signup/login/logout/refresh
- refresh token rotation + revoke

**제외/축소**

- MFA 등 고급 보안

### 공통 에러/권한 규약 **[A]**

**포함**

- `{code, message, details}` 통일
- 에러코드 적용:
    
    `AUTH_REQUIRED`, `FORBIDDEN`, `VALIDATION_ERROR`, `NOT_FOUND`, `CONFLICT`,
    
    `STATE_INVALID`, `PAYMENT_ERROR`, `IDEMPOTENCY_CONFLICT`
    

---

## 3) Admin 범위(가성비 기준) **[A]**

### R1 포함(운영 코어만)

- 주문: 목록/상세 조회
- 배송: 상태 변경 + tracking 업데이트
- 환불: 상태 처리(REQUESTED→…→COMPLETED)
    - **부분환불 검증은 서비스에서 강제**
- 재고: MANUAL 조정(ledger 기록)
- (선택) 공지/FAQ 관리 최소 CRUD
- AdminLog(AOP): **핵심 변경(환불/배송/재고/중요 CRUD)만** 기록

### R1 제외(Backlog)

- 관리자 대시보드 UI
- “모든 도메인 완전 CRUD/검색/필터/정렬 확장”
- 복잡한 역할/권한 운영 UX

---

## 4) 부가 도메인(“존재 + 최소 정책 증명”) **[B]**

> **원칙: 기능 자체는 넣되, 깊이 투자 금지. “문서에 써놨는데 구현 없음” 방지**
> 

### 공지/FAQ **[B]**

- Admin CRUD
- User list/detail(검색 1개 정도면 OK)
- 확장(첨부/핀 다중/정교한 정렬)은 Backlog

### 문의(1:1) **[B]**

- User: create/list/detail
- Admin: answer 1회 + 상태 **PENDING → ANSWERED**
- 첨부/알림/스레드형 대화는 Backlog

### 위시리스트 **[B]**

- add/remove/list
- (user, book) 유니크
- 폴더/태그/랭킹은 Backlog

### 리뷰 **[B지만 ‘정책 증명’ 목적 포함]**

- create/list(책 상세용)/delete(작성자만)
- **구매자만 작성**(단순 기준: PAID 이상 등)
- (user, book) 1회 제한(유니크)
- **Backlog**: update, 승인/신고/숨김, 평점 집계/정렬 고도화

---

## 5) AWS/인프라/배포/운영

### AWS 최소 도입 (EC2 + RDS + S3) **[A]**

**포함**

- **RDS(MySQL)**: 운영형 DB로 사용(로컬 아님을 증명)
- **EC2**: API 서버 배포(재기동/재배포 루틴 확보)
- **S3**: 업로드 1개로 “실사용 증거” 남김
    - files 테이블에 메타 저장(경로/URL/checksum 등 최소)

**제외/축소**

- EKS/ECS 같은 과한 오케스트레이션
- CloudFront(기본 제외. 필요성이 약함: 백엔드 API 위주 + S3 업로드 1회 목적)

---

### Docker **[A(가성비)]**

- docker-compose로 **로컬 재현 고정**(DB+앱 또는 DB만)
- README에 실행 절차 명시(클론→실행 가능)

---

### CI/CD **CI=A(필수), CD=A(권장/타협 가능)**

- **CI(필수)**: GitHub Actions build/test
- **CD(권장)**: 자동배포 시도
    - 막히면 **수동 배포 절차 문서화**로 완료 처리(“운영 절차 고정”)

---

### HTTPS/도메인 **[옵션(시간 제한)]**

- 1일만 시도
- 성공 시 적용, 실패 시 **HTTP 유지 + 중단 결정/원인 기록**으로 종료

---

## 6) 명시적 Backlog(이번 R1에서 제외)

- 관리자 대시보드 UI/차트/리포트 확장
- 리뷰 고도화(update/모더레이션/평점 집계)
- 위시리스트 고도화(폴더/태그)
- 문의 첨부/알림/스레드형 대화
- 외부 배송 트래킹 연동
- 고급 보안(MFA), 다중 PG
- **CloudFront**(백엔드 중심 목표 대비 과함)

---