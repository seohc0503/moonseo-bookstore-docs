[구현][S04] 이메일 인증(send/confirm) + 재발송/멱등성

```
### Done
- Flyway V5로 `email_verifications` 테이블 추가
  - `email` UNIQUE + `code / expires_at / used_at` 기반 상태 관리
- 현재는 실제 메일 발송 대신, 로컬에서 코드 로그 출력으로 검증(운영 발송은 추후 연동)
- `POST /auth/email-verifications/send` 구현
  - 최초 요청: 코드 발급 + 만료시간 세팅
  - 만료 전 재발송: 동일 코드 유지(send 여러 번 눌러도 confirm 안정)
  - 만료 후 재발송: 새 코드로 갱신
  - 이미 인증 완료(`used_at` 존재): `alreadyVerified=true`로 200 응답(추가 발송 없음)
- `POST /auth/email-verifications/confirm` 구현
  - 성공 시 `used_at` 저장 → 재사용 불가
  - 재확인 멱등: used 상태에서 같은 code면 200, 다른 code면 409
- 에러 규약 적용
  - 입력 형식 문제 → `VALIDATION_ERROR(400)`
  - 상태 문제(미요청/만료/불일치/재사용) → `STATE_INVALID(409)`로 통일
- signup 선행 조건용 `assertVerifiedForSignup(email)` 준비(미인증이면 409로 차단)
- SecurityConfig에 `/auth/email-verifications/**` permitAll 추가(로그인 전 접근 허용)
- MockMvc 테스트 추가(성공/만료 전 재발송 시 동일코드/틀린 코드 409/선행조건 차단)

### Decision
- send를 여러 번 눌러 코드가 바뀌는 것을 방지하기 위해, 재발송 정책을 '만료 전 동일 코드 유지 + 만료 후에만 새 코드 발급'으로 고정했다.
- 인증 완료의 단일 기준은 `used_at != null`로 고정했다.
- 상태 문제는 `STATE_INVALID(409)`로 통일하고 `details.reason`로 실패 원인을 남겨 추적 가능하게 했다.
- Security에서 `/auth/**` 전체를 오픈하는 대신, `/auth/email-verifications/**`만 최소 범위로 permitAll 처리했다.

### Lesson
- 이메일 인증 관리를 위한 별도의 테이블을 두는 것이 운영/관리에 있어 안정적이다.
- 이메일 인증은 '입력 검증(400)'과 '상태 검증(409)'을 분리하면, 실패 원인이 헷갈리지 않는다.
  - 입력 검증은 `@Valid`를 통해 컨트롤러 단에서 400으로 처리된다. 따라서 서비스는 상태 검증만 409로 관리하면 규약이 깔끔해진다.
- 로그인 전 엔드포인트는 Security에서 한 줄만 빠져도 무조건 401로 막히기 때문에, 먼저 permitAll 범위를 정확히 잡는 것이 필수다.
- confirm 성공 시 `used_at`만 남겨도 인증 판정이 단순해지고, 재확인도 자연스럽게 처리할 수 있다.

### Verify
![](https://velog.velcdn.com/images/seohc0503/post/d0597ccb-bb17-43ef-b080-2ec579e191cc/image.png)

![](https://velog.velcdn.com/images/seohc0503/post/01e33fcf-f432-453a-b1a7-35e9810f6b02/image.png)

```