# Moonseo Bookstore 프로젝트 문서

이 디렉터리는 Moonseo Bookstore Backend의 설계·구현 문서를 모아 둔 문서 index입니다.

문서는 넓은 커머스 전체 기능보다, 현재 구현된 백엔드 범위와 주문-결제-환불-재고 흐름의 상태 전이와 데이터 정합성에 집중합니다.

---

## 1. 문서 목록

| 문서 | 요약 |
|---|---|
| [요구사항 요약](./requirements.md) | 현재 구현된 핵심 요구사항과 범위에서 제외한 항목을 정리합니다. |
| [도메인 정책과 상태 전이 규칙](./domain-policy-state-rules.md) | 인증 경계, 주문 / 결제 / 환불 / 재고 상태 전이, 차단해야 하는 상태를 정리합니다. |
| [트랜잭션 정합성 전략](./transaction-consistency-strategy.md) | 결제 성공 settlement와 환불 완료 처리의 트랜잭션 경계, 멱등 처리, 락 책임을 정리합니다. |
| [현재 논리 스키마](./logical-schema-current.md) | 현재 구현 범위에 포함되는 주요 table, relation, code 값을 정리합니다. |
| [확장 보류 범위](./reserved-scope.md) | 초기 schema에 남아 있지만 현재 구현 흐름에서 분리한 기능과 code 값을 정리합니다. |
| [상태 코드와 오류 응답 기준](./status-code-spec.md) | 도메인 상태값, 오류 응답 형식, HTTP status와 `ErrorCode` 사용 기준을 정리합니다. |
| [설계 결정 기록](./decisions/README.md) | 주요 설계 결정 기록을 정리합니다. |

---

## 2. 구현 범위 요약

현재 문서의 중심 범위는 다음과 같습니다.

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

다음 항목은 현재 구현 범위에 포함하지 않고, [확장 보류 범위](./reserved-scope.md)에서 별도로 정리합니다.

- 배송 처리 흐름
- 리뷰 / 위시리스트
- 고객센터 문의 / 공지 / FAQ
- 파일 업로드 / 이미지 관리 API
- 관리자 운영 기능 / 운영 로그
- 매출 통계 view
- 여러 결제수단 처리 흐름
- 실제 도서별 고유 표지 관리

---

## 3. 기술 구성 요약

기술 스택은 최상위 `README.md`에 정리되어 있으므로, 이 디렉터리에서는 문서 이해에 필요한 수준만 요약합니다.

| 구분 | 사용 기술 |
|---|---|
| Language / Framework | Java 17, Spring Boot 3 |
| Web / API | Spring MVC, REST JSON API, Swagger / OpenAPI |
| Security | Spring Security, JWT, OAuth2 Client |
| Persistence | MySQL 8, Spring Data JPA, Hibernate, Flyway |
| Test | JUnit5, Spring Boot Test, MockMvc, Testcontainers |
| Runtime | Docker, Docker Compose, EC2, RDS, S3, CloudFront, nginx |
| CI | GitHub Actions 기반 build / test 검증 |

EC2 / RDS / S3 / CloudFront / nginx 구성은 frontend와 backend 연동을 확인하기 위한 dev demo runtime 기준입니다. 장시간 외부 사용자 트래픽 검증이나 추가 인프라 보강은 현재 문서 묶음의 설명 범위에 포함하지 않습니다.
