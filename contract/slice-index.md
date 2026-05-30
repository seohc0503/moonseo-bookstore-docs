# slice-index

```rust
# Moonseo Bookstore Slice Index

## 0. Interpretation

- 이 문서는 프로젝트의 **최종 슬라이스 번호와 구현 순서**를 정의한다.
- 이 문서에 적힌 번호 체계만 유효하다.
- `<next>`는 현재 슬라이스 바로 아래의 다음 슬라이스 번호를 뜻한다.
- 이 문서는 진행 상태(DONE / IN_PROGRESS 등)를 기록하지 않는다.
- 현재 슬라이스가 어느 구현 라인에 속하는지는 아래 섹션으로 판단한다.
- 현재 슬라이스가 `Foundation Line` 또는 `Core Implementation Line`에 속하면, `Post-Core Extension Line` 기능을 선구현하지 않는다.
- `Reserved`와 `Dropped`는 현재 구현 대상이 아니다. 이 범위를 구현하려면 Slice Index 자체가 먼저 변경되어야 한다.

---

## 1. Foundation Line

S01 — 프로젝트 초기화 + Flyway V1~V4 + health  
S02 — 공통 에러 규약 고정  
S03 — Security 골격 (JWT + `/api/admin/**` + 401/403 + 소유 위반 403 고정)  
S04 — 이메일 인증 send / confirm  
S05 — Auth 완주 (signup / login / refresh / logout + RTR + revoke)  
S06 — Google OAuth2 Login  

---

## 2. Core Implementation Line

S07 — User / Profile  
S08 — Address  
S09 — Catalog + Private Catalog Bootstrap Importer (CSV 기반 bulk data 공급)  
S10 — Search 최소  
S11 — Cart  
S12 — Order 생성 (cart 기반, PLACED)  
S13 — KakaoPay ready  
S14 — KakaoPay approve + Inventory 차감  
S15 — Webhook 수신  
S16 — 멱등성 고정  
S17 — 결제 플로우 회귀
S18 — Refund 골격  
S19 — Refund 검증  
S20 — Refund 확정  
S21 — 결제 후 취소 정책
S21.5 — My Commerce Read API  
S22 — 결제 정산 락 경계 정리 + 재고 동시성 보강
(S23 — 통합 S22로 흡수)
S24 — CI 최소  
S25 — AWS 인프라  
S26 — 배포 v0.1  
S27 — docker-compose 최소 재현  
S28 — 환경 / 시크릿 / 로그 / 최소 모니터링 기본
S29 — README  
S30 — Final Freeze  

- `Core Implementation Line`의 종료 슬라이스는 `S30`이다.
- S07 ~ S30에서는 주문 / 결제 / 웹훅 / 멱등성 / 환불 / 동시성 / 배포 증명을 우선한다.
- S13 ~ S15의 KakaoPay 명칭은 provider boundary와 결제 정합성 흐름을 의미한다.
- 공식 KakaoPay API spec이 없는 상태에서는 실제 HTTP adapter 구현을 강제하지 않는다.
- 공식 KakaoPay API spec이 투입된 경우에만 해당 provider boundary의 실제 HTTP adapter를 추가할 수 있다.
- S17은 결제 플로우 회귀를 닫는 구간이며, 공식 KakaoPay ready/approve API contract를 기준으로 실제 provider HTTP adapter와 local/dev smoke를 추가한다.
- S07 ~ S30에서는 Shipment / Admin 운영 / sales_stats / QueryDSL / Review / Wishlist / S3 / 외부 Book Import / direct buy를 선구현하지 않는다.
- S28의 monitoring 범위는 Spring Boot Actuator + 최소 metrics 확인까지만 포함한다.
- 관측 플랫폼 / 대시보드 / 알림 / APM / tracing 은 current line 에서 다루지 않는다.

---

## 3. Post-Core Extension Line

- S3 업로드 / files 활용
- 미들웨어 활용

S31 — 동시성 안정화  
S32 — Shipment 최소  
S33 — Admin 조회 최소  
S34 — 회귀 / 릴리즈 v0.2  

- `Post-Core Extension Line`은 `Core Implementation Line` 이후에만 다룬다.
- S32와 S33은 메인 거래 증명 라인이 아니라 후속 확장 라인이다.

---

## 4. Reserved

- Direct buy
- Admin CSV 업로드 API / 파일 업로드 기반 catalog import
- Wishlist
- Review
- Notice / FAQ / Inquiry
- Shipment 상태전이 강화 / 반품 물류
- Admin 운영 기능
- QueryDSL
- sales_stats API
- AdminLog(AOP)
- CD
- HTTPS / 도메인
- Postman 회귀 패키징
- 관측 플랫폼 / 대시보드 / 알림 / APM / tracing / 고도화 관측 루틴

---

## 5. Dropped

- 외부 Book Import API (Google / Naver / 신간/베스트 연동)
```
