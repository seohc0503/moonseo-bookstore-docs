======================================================================

# Moonseo Bookstore Slice Index 

## Phase 3 — Core 구현 + AWS 최소 도입

S01 프로젝트 초기화 + Flyway V1~V4 + 패키지 골격 + health/ping
S02 공통 에러 규약 고정 (ErrorCode/예외핸들러/응답 {code,message,details})
S03 Security 골격 (JWT + /api/admin/** + 401/403 + 소유위반=403 고정)
S04 이메일 인증 send/confirm (만료/used/재요청 정책)

S05 Auth 완주 (signup/login/refresh/logout + RTR + revoke)
S06 Google OAuth2 Login (소셜 전용 로그인: 구글 로그인 성공 → 우리 JWT 발급 + 최초 로그인 즉시 user/user_social 생성 + email 충돌 409(CONFLICT))

S07 User/Profile (내 정보 조회/수정 + phone 선택 입력 + 소유위반=403 재사용)
S08 Address (CRUD + 기본배송지 정확히 1개 + 주문 주소 스냅샷 원칙)
S09 Catalog (Category/Book list/detail + paging/sort 최소 + 상태/숨김 반영)
S10 Google Books Import (ADMIN import 1개 + 중복방지 기준 1개 고정 + Catalog로 확인)

S11 Search 최소 (키워드 + 카테고리, QueryDSL은 Phase4)
S12 Cart (add/update/delete + 중복담기 정책 + price_snapshot)
S13 Order 생성(PLACED) (Order/OrderItem 저장 + 금액 서버 계산 + 재고 반영 금지)
S14 Inventory 차감 모듈 (ORDER 음수방지 + 성공처리 결속은 S16에서)

S15 KakaoPay ready (연동 + Payment row 생성(tid) + 외부에러→PAYMENT_ERROR)
S16 KakaoPay approve (SUCCESS/paid_at + 주문 PAID + ORDER ledger 결속 + 중복승인 대비)
S17 Webhook 수신 (raw_payload 저장 + 기본검증 + txid 멱등 + SoT=DB Payment.status)
S18 멱등성 고정 (transaction_id UNIQUE + 중복 approve/webhook 방어 + 중복응답 정책)
S19 결제 플로우 회귀/시나리오 완주 (성공1 + 실패1~2 고정)

S20 S3 업로드 최소 1개 (upload API 1개 + files 저장 + IAM 최소권한/키관리)

S21 Shipment 최소 (주문당 1개 READY 생성 + 생성 시 carrier/tracking_no 입력 필수(DDL NOT NULL) + 불허 전이 1개 차단)
S22 Admin 조회 최소 (주문/결제/배송 리스트+상세 + 운영 조건 1개)
S23 Wishlist 최소 (add/remove/list + 유니크 + 권한)
S24 Review 최소 (create/list/delete(작성자 삭제만) + 구매자만 + 1인1회 정책 / 관리자 삭제+AdminLog는 S42에서)

S25 AWS 인프라 (RDS+EC2+IAM + EC2→RDS 통신 증명)
S26 배포 시나리오 (결제+S3 포함 흐름 완주 + RDS 사용 증명)
S27 배포 v0.1 (EC2 기동 유지 + RDS 연결 + S3 env + 장애 추적 루틴 고정)

## Phase 4 — Money/Stock/State 증명

S28 Refund 골격 (refunds/refund_items + REQUESTED, SUCCESS 결제만 허용)
S29 Refund 검증 고정 (qty/금액/총환불≤결제금액/중복방어 + 테스트 3케이스)
S30 Refund 확정 (COMPLETED/FAILED + processed_at + ledger(VOID/RETURN) 반영 + 중복확정 안전)
S31 결제 후 취소 정책 반영 (PAID 유지 + Refund / CANCELED는 결제 전만, CANCEL 용어 금지)
S32 Shipment 상태전이 강화 (READY→SHIPPED→DELIVERED/RETURNED + Admin만 변경, IN_TRANSIT 금지)
S33 Admin 운영 최소 (환불 처리 + 재고 수기조정(MANUAL) + AdminLog 핵심)
S34 동시성 재현 테스트 (결제 SUCCESS 처리의 재고 차감 구간 기준)
S35 동시성 해결 (비관락/낙관락/Redisson 중 1개 선택 적용 + 이유 3줄)
S36 동시성 안정화 (flaky 제거 + 경합 로그/원인 추적)
S37 성능 측정(전) (느린 조회 1개 고정 + 수치 기록)
S38 성능 개선(후) (기법 1개 적용 + 전/후 비교 + 부작용 체크)
S39 QueryDSL 세팅 + 동적검색(조건 2~3개)
S40 sales_stats API 1 (VIEW read-only + 기간 필터)
S41 sales_stats API 2 (Top N 등 1개 선택)
S42 AdminLog(AOP) 마감 (핵심 변경 엔드포인트만, entity_type/entity_id 비움 금지)
S43 회귀/릴리즈 v0.2 (재검증 + 릴리즈노트)

## Phase 5 — 운영 마감

S44 Docker 재현 (docker-compose MySQL + 클론→실행 + 외부의존 폴백/스킵)
S45 CI 필수 (GitHub Actions build(+최소 테스트), 실패 로그 가시성)
S46 CD 시도 (자동배포 or 수동배포+롤백 1줄)
S47 환경/시크릿/로그 (local/dev/prod 분리 + 키 주입 + 마스킹 + 섞임 방지 검증)
S48 HTTPS/도메인(옵션, 1일 컷)
S49 안정화/관측 루틴 (체크리스트 고정)
S50 회귀 패키징 (Postman: 성공1/실패1 + 멱등 1 + 배포 env 포함)
S51 README 마감 (정책/리스크/검증 중심 + Release Scope/Backlog)
S52 Final Freeze (태그/릴리즈노트 + 최종 배포 확인 + 키/토큰 점검)

======================================================================
