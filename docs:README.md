# Moonseo Bookstore 프로젝트 문서

이 디렉터리는 Moonseo Bookstore Backend의 공개 설계 문서를 모아 둔 문서 index입니다.

문서는 넓은 커머스 전체 기능보다, 현재 구현된 백엔드 범위와 주문-결제-환불-재고 흐름의 상태 전이와 데이터 정합성을 설명하는 데 집중합니다.

---

## 1. 읽는 순서

| 순서 | 문서 | 역할 |
|---:|---|---|
| 1 | [요구사항 요약](./requirements.md) | 현재 구현된 핵심 요구사항과 문서에서 제외한 확장 항목을 요약합니다. |
| 2 | [도메인 정책과 상태 전이 규칙](./domain-policy-state-rules.md) | 인증 경계, 주문 / 결제 / 환불 / 재고 상태 전이, 차단해야 하는 상태를 정리합니다. |
| 3 | [트랜잭션 정합성 전략](./transaction-consistency-strategy.md) | 결제 성공 settlement와 환불 완료 처리의 트랜잭션 경계, 멱등 처리, 락 책임을 설명합니다. |
| 4 | [현재 논리 스키마](./logical-schema-current.md) | 현재 구현 범위에 포함되는 주요 table, relation, code 값을 정리합니다. |
| 5 | [확장 보류 범위](./reserved-scope.md) | 초기 schema에 남아 있지만 현재 구현 설명에서 분리한 기능과 code 값을 정리합니다. |
| 6 | [상태 코드와 오류 응답 기준](./status-code-spec.md) | 도메인 상태값, 오류 응답 형식, HTTP 상태와 `ErrorCode` 사용 기준을 정리합니다. |
| 7 | [설계 결정 기록](./decisions/README.md) | 공개용으로 선별한 설계 결정 문서 목록을 안내합니다. |

---

## 2. 문서 범위 요약

현재 공개 문서의 중심 범위는 다음과 같습니다.

- 인증 / 인가, 이메일 인증, JWT access / refresh token, Google OAuth2 backend login
- Profile / Address
- Catalog / Search
- Cart
- Order create / read / cancel
- KakaoPay ready / approve / redirect callback / webhook
- 결제 settlement 멱등 처리
- 환불 요청 / 완료 / 실패 처리
- 재고 차감 / 복구와 `InventoryLedger`
- 대표 조회 Query / Index Audit
- Docker Compose local reproduction과 EC2 / RDS / CloudFront / S3 / nginx 기반 dev demo runtime

다음 항목은 별도 구현 완료 범위로 설명하지 않고, 필요한 경우 [확장 보류 범위](./reserved-scope.md)에서만 다룹니다.

- 배송 처리 흐름
- 리뷰 / 위시리스트
- 고객센터 문의 / 공지 / FAQ
- 파일 업로드 / 이미지 관리 API
- 관리자 운영 기능 / 운영 로그 / 통계 기능
- 매출 통계 view
- 여러 결제수단 처리 흐름
- 실제 도서별 고유 표지 관리

---

## 3. 기술 구성 요약

기술 스택은 최상위 `README.md`에 이미 정리되어 있으므로, 이 디렉터리에서는 문서 이해에 필요한 수준만 요약합니다.

| 구분 | 사용 기술 |
|---|---|
| Language / Framework | Java 17, Spring Boot 3 |
| Web / API | Spring MVC, REST JSON API, Swagger / OpenAPI |
| Security | Spring Security, JWT, OAuth2 Client |
| Persistence | MySQL 8, Spring Data JPA, Hibernate, Flyway |
| Test | JUnit5, Spring Boot Test, MockMvc, Testcontainers |
| Runtime | Docker, Docker Compose, EC2, RDS, S3, CloudFront, nginx |
| CI | GitHub Actions 기반 build / test 검증 |

EC2 / RDS / S3 / CloudFront / nginx 구성은 frontend와 backend 연동을 확인하기 위한 dev demo runtime 기준으로 설명합니다. 장시간 외부 사용자 트래픽 검증이나 추가 인프라 보강은 현재 문서 묶음의 설명 범위에 포함하지 않습니다.

---

## 4. 설계 결정 기록 안내

설계 결정 기록은 공개용으로 선별한 11개 문서만 안내합니다.

공개용 목록은 주문 상품 가격 스냅샷 저장, 상태 코드 관리 전략 이원화, JPA OSIV OFF 및 조회 최적화 기준, 이메일 인증코드 발급과 전달 책임 분리, 로그인 실패 응답 은닉, 사용자 연락처 선택값 전환과 회원 생성 기준, 기본 배송지 전환 정책, 미결제 주문 재시도와 Cart 복구 제외 정책, KakaoPay Callback과 Local Payment Flow 경계, 결제 정산 락 경계와 재고 동시성 전략, 대표 조회 쿼리 인덱스 전략을 중심으로 구성합니다.

공개용 목록에서 제외한 결정은 독립 문서로 연결하지 않고, 필요한 내용만 도메인 정책, 현재 논리 스키마, 확장 보류 범위 문서에 흡수합니다.
