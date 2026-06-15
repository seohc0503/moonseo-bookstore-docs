# 사용자 연락처 선택값 전환과 회원 생성 기준
> Optional User Contact and Signup Policy

`users.phone`은 가입 필수값이 아니라 프로필 연락처로 다룬다. 일반 회원가입과 Google OAuth2 회원 생성 모두 `phone` 없이 사용자 row를 만들 수 있도록 schema와 입력 정책을 맞춘다.

이 결정은 회원 도메인 전체를 다시 설계하기 위한 것이 아니다. 가입 시점의 최소 사용자 생성 기준과 배송 연락처의 책임 위치를 분리하기 위한 결정이다.

---

## 1. 결정 배경

Google OAuth2 callback에서 안정적으로 확보할 수 있는 값은 provider, provider user id, email, name이다. 반면 `phone`은 항상 제공된다고 보기 어렵다.

기존처럼 `users.phone`을 가입 필수값으로 두면, 소셜 로그인 성공 직후 회원 생성을 바로 처리하기 어렵다. 별도 추가 정보 입력 단계와 중간 상태 저장이 필요해지고 인증 흐름이 복잡해진다.

또한 주문 배송에 필요한 연락처는 `users.phone`이 아니라 배송지의 `user_address.phone`에서 입력 / 검증된다. 주문 생성 시점에는 해당 값이 `orders.receiver_phone`으로 snapshot 저장된다.

---

## 2. 선택한 결정

`users.phone`을 선택값으로 전환한다.

구체적인 기준은 다음이다.

| 구분 | 기준 |
|---|---|
| DB column | `users.phone`은 NULL 허용 |
| Entity | `User.phone`은 nullable field |
| 일반 회원가입 최소 요건 | `email + password + name` |
| Google OAuth2 회원 생성 최소 요건 | `provider + provider_user_id + email + name` |
| 배송 연락처 | `user_address.phone`에서 입력 / 검증 |
| 주문 연락처 보존 | 주문 생성 시 `orders.receiver_phone`으로 snapshot 저장 |

일반 회원가입 DTO에서도 `phone`은 `@NotBlank` 대상이 아니다. 값이 들어오면 길이만 검증한다.

---

## 3. 대안과 제외 이유

### 3.1 소셜 로그인 후 추가 가입 폼으로 이동

`phone`을 계속 필수로 유지할 수 있지만, callback 성공 후 회원 생성 전까지 중간 상태를 저장해야 한다. 만료, 재진입, 중복 제출, 정리 기준이 추가되므로 현재 인증 흐름에 비해 복잡도가 커진다.

### 3.2 DB / Entity만 nullable로 두고 일반 가입에서는 계속 필수로 유지

소셜 가입 문제는 피할 수 있지만, 일반 가입과 소셜 가입의 회원 생성 기준이 달라진다. `users.phone`의 의미가 schema에서는 선택값, 일반 가입 정책에서는 필수값으로 갈라지므로 제외했다.

### 3.3 `users.phone`을 배송 연락처로 계속 사용

배송 연락처는 주소별로 달라질 수 있고, 주문 시점에 보존되어야 한다. 따라서 배송 연락처는 `user_address.phone`과 `orders.receiver_phone`에서 다루고, `users.phone`은 프로필 연락처로 남긴다.

---

## 4. 구현 기준

구현은 다음 기준을 따른다.

1. Flyway migration으로 `users.phone`을 nullable column으로 변경한다.
2. `User.phone` Entity field는 `nullable = false`로 강제하지 않는다.
3. 일반 회원가입은 `email`, `password`, `name`을 필수로 받고, `phone`은 선택 입력으로 둔다.
4. 소셜 회원 생성은 `email`, `name`, active status를 기준으로 사용자 row를 만들고 `phone = null`로 둔다.
5. 프로필 수정에서는 `phone`을 선택적으로 보완하거나 null로 변경할 수 있다.
6. 주소 등록 / 수정에서는 배송 연락처인 `user_address.phone`을 별도로 검증한다.
7. 주문 생성 시 배송지 연락처를 `orders.receiver_phone`으로 snapshot 저장한다.

동일 email의 일반 가입 계정이 이미 있는 경우 소셜 회원 생성은 `409 CONFLICT`로 차단한다.

---

## 5. 결과와 검증 기준

이 결정으로 다음 기준을 만족한다.

- 일반 가입과 소셜 가입 모두 `users.phone` 없이 사용자 row를 생성할 수 있다.
- `users.phone`은 가입 필수값이 아니라 프로필 연락처로 해석된다.
- 배송 / 주문에 필요한 연락처는 주소와 주문 snapshot에서 보장된다.
- 소셜 로그인 도입을 위해 별도 중간 상태 table을 추가하지 않는다.

검증할 때는 다음을 확인한다.

- `V7__users_phone_nullable.sql`에서 `users.phone`이 NULL 허용으로 변경되는지
- `SignUpRequest.phone`에 `@NotBlank`가 없는지
- `User.createSocialUser`가 `phone = null`로 사용자를 생성하는지
- 프로필 수정에서 `phone`을 선택적으로 변경할 수 있는지
- 주문 생성 시 배송지 연락처가 `orders.receiver_phone`으로 저장되는지

---

## 6. 관련 문서

- [요구사항 요약](../requirements.md)
- [현재 논리 스키마](../logical-schema-current.md)
- [확장 보류 범위](../reserved-scope.md)
- [상태 코드와 오류 응답 기준](../status-code-spec.md)
