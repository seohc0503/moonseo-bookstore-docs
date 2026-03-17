# Moonseo Bookstore API Handoff (Short)


## 공통
- baseUrl: `http://localhost:8080`
- auth: `Authorization: Bearer {accessToken}`
- 공통 에러 형식:
```json
{
  "code": "AUTH_REQUIRED",
  "message": "인증이 필요합니다.",
  "details": {}
}
```

---

## 1) 이메일 인증 코드 발송
- **POST** `/auth/email-verifications/send`
- auth: 없음
- body:
```json
{
  "email": "user@test.com"
}
```
- success 예시:
```json
{
  "email": "user@test.com",
  "sent": true,
  "alreadyVerified": false,
  "resent": false,
  "expiresAt": "2026-03-17T21:10:00",
  "verifiedAt": null
}
```

---

## 2) 이메일 인증 확인
- **POST** `/auth/email-verifications/confirm`
- auth: 없음
- body:
```json
{
  "email": "user@test.com",
  "code": "123456"
}
```
- success 예시:
```json
{
  "email": "user@test.com",
  "confirmed": true,
  "alreadyConfirmed": false,
  "confirmedAt": "2026-03-17T21:03:20"
}
```
- 비고:
  - 같은 코드로 재확인하면 `alreadyConfirmed=true` 로 성공 응답 가능

---

## 3) 회원가입
- **POST** `/auth/signup`
- auth: 없음
- body:
```json
{
  "email": "user@test.com",
  "password": "Password123!",
  "name": "홍길동",
  "phone": "010-1234-5678"
}
```
- success 예시:
```json
{
  "userId": 1
}
```
- 비고:
  - 이메일 인증 완료 후에만 signup 가능
  - 미인증이면 409(`STATE_INVALID`)

---

## 4) 로그인
- **POST** `/auth/login`
- auth: 없음
- body:
```json
{
  "email": "user@test.com",
  "password": "Password123!"
}
```
- success 예시:
```json
{
  "accessToken": "jwt-access-token",
  "refreshToken": "jwt-refresh-token"
}
```

---

## 5) 토큰 재발급
- **POST** `/auth/refresh`
- auth: 없음
- body:
```json
{
  "refreshToken": "jwt-refresh-token"
}
```
- success 예시:
```json
{
  "accessToken": "new-jwt-access-token",
  "refreshToken": "new-jwt-refresh-token"
}
```
- 비고:
  - refresh 성공 시 새 refreshToken으로 교체 필요
  - 예전 refreshToken 다시 쓰면 실패

---

## 6) 로그아웃
- **POST** `/auth/logout`
- auth: 없음
- body:
```json
{
  "refreshToken": "jwt-refresh-token"
}
```
- success:
  - HTTP 204 No Content
- 비고:
  - 클라이언트에서 access/refresh token 둘 다 제거 권장

---

## 참고용 API
- **GET** `/api/health` → 공개
- **GET** `/api/ping` → 공개
- **GET** `/api/ping-auth` → accessToken 필요
- **GET** `/api/admin/ping` → ADMIN만 가능
- **GET** `/api/admin/auth-check` → ADMIN만 가능

## 주의
- `/api/dev/**` 는 로컬 테스트용이라 프론트 실사용 API로 쓰지 않는 걸 권장
- 현재 프론트가 바로 붙을 핵심은 auth / email verification 쪽
