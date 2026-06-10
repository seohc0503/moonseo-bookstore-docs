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

S29 — Query / Index Audit + Demo Data Scale
S30 — CloudFront Demo Integration
S31 — README / Portfolio Finalization
S32 — Final Freeze

- `Core Implementation Line`의 최종 동결 종료 슬라이스는 `S32`이다.
- S29는 최종 active query 기준으로 기존 인덱스와 실제 조회 쿼리를 점검하고, 데모 데이터 규모와 성능 측정 근거를 보강하는 구간이다.
- S29는 새로운 비즈니스 기능 추가가 아니라 Query / Index Audit + Demo Data Scale 보강이다.
- S29에서는 대표 조회 API에 대해 EXPLAIN / 성능 측정을 수행하고, 필요한 경우에만 신규 Flyway migration으로 인덱스를 조정한다.
- S29의 데모 catalog data는 프론트 데모와 검색 / 정렬 / 페이지네이션 확인이 가능한 수백 권 규모로 확장할 수 있다.
- S29의 성능 측정용 synthetic data는 기본 데모 bootstrap data와 분리한다.
- S30은 frontend production build output이 아직 준비되지 않은 상태를 전제로 한다.
- S30은 CloudFront HTTPS demo entrypoint를 구성해 placeholder frontend static page, S3 thumbnail static asset, EC2 `/api/**` backend 요청을 하나의 공개 데모 경로로 묶는다.
- S30은 새로운 비즈니스 로직 추가가 아니라, CloudFront / S3 / EC2 routing / API policy / thumbnail static asset을 검증하는 공개 데모 인프라 연결 구간이다.
- S30에서는 실제 frontend UI full smoke를 완료 조건으로 두지 않는다.
- S30의 root frontend 화면은 CloudFront / S3 entrypoint 검증용 minimal placeholder `index.html`로 대체한다.
- S30은 CORS / API route / Authorization header 전달 / query string 전달 / API cache disabled / demo data / API smoke를 다룬다.
- S30에서는 S3를 애플리케이션 파일 업로드 기능으로 사용하지 않고, CloudFront demo에서 사용할 placeholder static page와 catalog thumbnail static asset을 제공하는 최소 범위로만 사용한다.
- S30의 S3 thumbnail 사용은 `book-thumbnails/` prefix에 준비된 placeholder PNG를 업로드하고, catalog demo data의 `thumbnail_url`을 CloudFront URL로 연결하는 수준으로 제한한다.
- S30 이후 frontend 팀원은 production build output의 내용물을 같은 S3 bucket root에 업로드해 placeholder를 실제 frontend 화면으로 교체할 수 있다.
- S30에서는 frontend 팀원에게 전달할 현재 상태 / 업로드 방식 / API base URL / CloudFront 확인 방법을 간단한 handoff guide로 정리한다.
- S30에서 환불은 사용자 환불 요청 생성까지만 포함하고, 환불 승인 / 거절 / 처리 및 운영 PG 환불 검증은 관리자/운영 영역으로 제외한다.
- S31은 S29와 S30 결과를 반영해 README와 지원용 포트폴리오 문구를 최종 정리하는 구간이다.
- S32는 새 작업을 열지 않고 CI / 배포 / Docker / 데모 / README / secret / 범위를 최종 점검하고 Core Implementation Line을 동결하는 구간이다.
- S07 ~ S32에서는 Shipment / Admin 운영 / sales_stats / QueryDSL / Review / Wishlist / S3 업로드 / files 활용 / 외부 Book Import / direct buy를 선구현하지 않는다.
- 단, S30의 CloudFront Demo에서 placeholder frontend static page와 catalog thumbnail 표시를 위한 S3 정적 demo asset 업로드는 예외로 허용한다.
- S28의 monitoring 범위는 Spring Boot Actuator + 최소 metrics 확인까지만 포함한다.
- 관측 플랫폼 / 대시보드 / 알림 / APM / tracing 은 current line에서 다루지 않는다.

---

## 3. Post-Core Extension Line

- S3 업로드 / files 활용
- 미들웨어 활용

S33 — 동시성 안정화  
S34 — Shipment 최소  
S35 — Admin 조회 최소  
S36 — 회귀 / 릴리즈 v0.2  

- `Post-Core Extension Line`은 `Core Implementation Line` 이후에만 다룬다.
- Post-Core Extension Line은 메인 거래 증명 라인이 아니라, 이력서 제출 이후 선택 확장 라인이다.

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
- 운영급 HTTPS / 도메인 고도화 (S30의 CloudFront demo HTTPS entrypoint는 제외)
- Postman 회귀 패키징
- 관측 플랫폼 / 대시보드 / 알림 / APM / tracing / 고도화 관측 루틴
- 검색 엔진 / FULLTEXT / 전문 검색 고도화
- 운영급 부하 테스트

---

## 5. Dropped

- 외부 Book Import API (Google / Naver / 신간/베스트 연동)
```
