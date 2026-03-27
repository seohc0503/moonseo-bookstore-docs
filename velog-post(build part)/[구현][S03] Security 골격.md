[구현][S03] Security 골격

```
### Done
- Spring Security 적용(Stateless) + JWT 인증 필터 골격 추가
- `JwtProperties`(설정 바인딩) + `JwtProvider`(토큰 생성/검증) 구현
- `Authorization: Bearer <token>` → `SecurityContext` 주입(`JwtAuthenticationFilter`)
- 401/403 응답을 `{code, message, details}`로 고정
  - 401: `JwtAuthenticationEntryPoint` → `AUTH_REQUIRED`
  - 403: `JwtAccessDeniedHandler` → `FORBIDDEN`
- `GlobalExceptionHandler` 내부에 있던 `baseDetails()`(private)를 `ErrorDetails.baseDetails()` 유틸로 추출해,  EntryPoint/DeniedHandler에서도 동일한 `details` 기본 설정을 재사용하도록 정리
- `/api/admin/**`은 `ADMIN`만 접근 가능하도록 경계 확정
- 로컬 검증용 토큰 발급 엔드포인트 추가(`@Profile("local")`)
  - `GET /api/dev/token?userId=&role=`
- 타인 리소스 접근 차단(ownerwhip) 검증용 데모 엔드포인트 추가
  - `GET /api/users/{userId}/profile` (path userId ≠ userId → 403)

### Decision
- 인증 방식은 세션을 쓰지 않는 JWT(stateless)로 고정해, 서버 상태 공유 없이 운영 가능하도록 했다.
- 401/403 응답을 공통 포맷 `{code, message, details}`로 강제해, 인증 문제(401)와 권한 문제(403)를 클라이언트/로그에서 즉시 구분 가능하도록 했다.
- 보안 핸들러(EntryPoint/DeniedHandler)는 `GlobalExceptionHandler`를 거치지 않으므로, 기존 `GlobalExceptionHandler`의 private `baseDetails()`를 공용 유틸(`ErrorDetails`)로 승격해 응답 `details` 기본값 생성 로직을 단일화했다.
- 역할(Role) 기반 경계(`/api/admin/**`)는 Security 인가 규칙으로 처리하고, 타인 리소스 접근 차단(ownership)은 요청의 `userId`와 인증된 사용자(`Authentication.principal.userId`)를 비교하는 앱 정책 검사로 처리했다.

### Lesson
- JWT 인증은 요청 진입 단계에서 토큰을 검증하고(Security Filter), 인증 정보를 `SecurityContext`에 주입해 이후 레이어가 인증된 사용자를 전제로 동작하도록 만든다.
- 403이 항상 같은 경로에서 발생하는 것은 아니다. `/api/admin/**`처럼 역할 기반으로 거절되는 경우는 `JwtAccessDeniedHandler`로 내려가고, ownership 같은 리소스 소유권 검증은 컨트롤러/서비스의 정책 검사에서 403을 만들어야 응답 규악을 안정적으로 유지할 수 있다.
- Security에서 발생하는 401/403은 `@RestControllerAdvice`로 잡히지 않기 때문에, 응답 스키마를 일관되게 유지하려면 `details` 기본값 생성 같은 공통 로직은 핸들러 내부에 private으로 두지 말고 공용 유틸로 따로 빼는 편이 안전하다.

### Verify

↓ `GET /api/ping-auth` (token X)
![](https://velog.velcdn.com/images/seohc0503/post/1e747d3d-ca28-42f7-840c-01d89a4dddd6/image.png)

↓ `GET /api/admin/ping` (USER)
![](https://velog.velcdn.com/images/seohc0503/post/b1e78481-0af5-45ed-89af-b67e9812eb3b/image.png)

↓ `GET /api/users/1/profile` & `GET /api/users/2/profile` (userId=1)
![](https://velog.velcdn.com/images/seohc0503/post/9c6df7cc-12b2-426d-a279-b680586a9cef/image.png)

![](https://velog.velcdn.com/images/seohc0503/post/aa8aca00-d9cd-4a38-b5bf-8266f7397de3/image.png)

```