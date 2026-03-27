[구현][S05] Auth - signup/login/refresh/logout + RTR/revoke + Role 저장

```
### Done
- Flyway V6로 `users.role VARCHAR(20) NOT NULL DEFAULT 'USER'` 추가
- `UserRole { USER, ADMIN }` / `UserStatusCode { ACTIVE, WITHDRAWN }` 추가
- `signup / login / refresh / logout` 구현
  - signup은 이메일 인증 완료(`used_at`) 선행 강제
  - login 시 access / refresh token 발급
  - refresh 시 RTR 적용(기존 refresh revoke + 새 refresh 재발급)
  - logout 시 제출된 refresh revoke
- `User`, `UserStatus`, `RefreshToken` 도메인 및 JPA Repository 추가
- `RefreshTokenHasher(SHA-256)` 추가
  - refresh token 원문 대신 hash 저장
- AccessToken 발급 시 `roles=[user.role]` claim 포함
- SecurityConfig 갱신
  - `/auth/signup`, `/auth/login`, `/auth/refresh`, `/auth/logout` permitAll
  - `/api/admin/**`는 ADMIN만 허용
- 이메일 인증 발송 로직을 `EmailSender` 포트로 분리
  - `EmailSender` 인터페이스 추가
  - `LogEmailSender(@Profile("local"))` : local에서는 코드 로그 출력
  - `NoOpEmailSender(@Profile("!local"))` : local이 아닌 환경에서는 코드 미노출
  - `EmailVerificationService`의 직접 코드 로그는 제거
- auth/admin 검증용 최소 probe endpoint 추가
  - `/api/admin/auth-check`
- MockMvc 테스트 추가
  - signup 선행 인증 차단
  - login 성공 / wrong password 401 / withdrawn 403
  - refresh rotation / old refresh 재사용 실패
  - logout 후 refresh 실패
  - admin endpoint 권한 경계 검증

### Decision
- role 저장은 별도 Role 테이블이 아니라 `users.role` 단일 컬럼으로 고정했다. 이번 단계에서는 권한 모델을 단순하게 유지하는 편이 구현/설명 비용 측면에서 효율적이라고 판단했다.
- refresh token은 원문 저장 대신 hash 저장으로 고정했다. DB 유출 시 원문 토큰 노출을 방지하고, revoke / rotation도 hash 기준으로 처리하도록 맞췄다.
- logout의 의미를 access token 블랙리스트가 아니라, 현재 제출된 refresh token의 revoke로 고정했다.
- 이메일 인증 발송(I/O)은 서비스 내부 로그 출력에 묶지 않고 `EmailSender` 포트로 분리했다.


- Decision Log
  - Role 저장 전략
  - 이메일 인증코드 발급/전달 분리 전략
  - 로그인 실패 응답 은닉 전략

### Lesson
- auth 파트에서 중요한 것은 토큰 발급 자체보다, 발급 / 갱신 / 폐기 시 DB의 상태가 같이 맞물려 움직이도록 보장하는 것이었다. refresh token은 JWT 자체만 검증해서 끝나는 것이 아니라, DB의 revoke 상태까지 관리해야 RTR이 제대로 성립한다.
- 권한 변경은 DB 값을 수정해도 기존 access token에 반영되는 것이 아니기 때문에, 재로그인을 통해 변경된 권한이 반영된 새 토큰을 발급받아야 한다.
- Security 관리는 `/auth/**` 전체를 열지 않고 필요한 경로만 `permitAll`로 열어두는 편이 안전했다. 기본 경로를 막아두면 그 아래에 새 엔드포인트가 추가되더라도 의도치 않게 노출될 가능성이 줄고, 공개 경로와 보호 대상 경로를 더 명확하게 분리할 수 있다.

### Verify
- 409: 이메일 인증 confirm 없이 signup → `STATE_INVALID`
- 200: signup 후 login → access / refresh 발급
- RTR: old refresh 재사용 시 401 `AUTH_REQUIRED`
- logout 후 refresh 재사용 시 401 `AUTH_REQUIRED`
- `/api/admin/auth-check`: 토큰 없음 401 / USER 403 / ADMIN 200
- `./gradlew clean test --tests "com.moonseo.api.auth.AuthControllerTest"` 통과
<br>

↓ 이메일 인증 confirm 없이 signup 시 `409 STATE_INVALID`
![](https://velog.velcdn.com/images/seohc0503/post/8db5ae4d-c63c-431e-ae41-c7f3b7c870da/image.png)

↓ old refresh 재사용 시 401 `AUTH_REQUIRED`
![](https://velog.velcdn.com/images/seohc0503/post/3ef8367b-b954-4234-9472-545e891ac6de/image.png)

↓ USER 토큰으로 `/api/admin/auth-check` 접근 시 `403 FORBIDDEN`
![](https://velog.velcdn.com/images/seohc0503/post/dcfa90fe-68f0-458e-a0f3-55215c417e56/image.png)

↓ ADMIN으로 승격 후 재로그인한 토큰으로 `/api/admin/auth-check` 접근 시 `200 OK`
![](https://velog.velcdn.com/images/seohc0503/post/02607c9f-f18c-4868-8af6-6264c1d8d8f1/image.png)

↓ `AuthControllerTest` 전체 통과
![](https://velog.velcdn.com/images/seohc0503/post/d6c5a7fd-cc9e-4402-bb80-c926c3306932/image.png)

```