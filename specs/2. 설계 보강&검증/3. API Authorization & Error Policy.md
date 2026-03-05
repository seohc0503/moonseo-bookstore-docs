# 3. API Authorization & Error Policy

---

## 1) 소유 검증 대상 리소스 (403)

- Order / OrderItem / Refund
- Inquiry / Review
- UserAddress / Cart / Wishlist

**검증식:** 

- `Order     : order.user_id == authUser.id`
- `OrderItem : orderItem.order.user_id == authUser.id`
- `Refund    : refund.payment.order.user_id == authUser.id`

※ 관리자 API(/api/admin/**)는 소유 검증 대상에서 제외

---

## 2) 관리자 전용 API

경로: `/api/admin/**`

- 도서/주문/배송/환불/재고/문의/리뷰/통계/로그

| 상황 | Status |
| --- | --- |
| 인증 실패 (토큰 없음/만료/위조) | 401 |
| 인증 성공 + 권한/소유 위반 | 403 |

---

## 3) HTTP Status 기준

| 상황 | Status |
| --- | --- |
| 입력 오류 | 400 |
| 인증 실패 | 401 |
| 권한 없음 | 403 |
| 리소스 없음 | 404 |
| 상태 충돌 | 409 |
| 서버 오류 | 500 |

---

## 4) 대표적인 409 (Conflict)

- 중복 결제 시도
- 상태 전이 위반
- 환불 초과
- 재고 부족
- UNIQUE 정책 위반

---

## 5) 공통 원칙

- 인증/권한/소유 검증 → 리소스 존재 확인 → 상태/정합성 검증 → 비즈니스 처리 + 저장
- 권한 없음은 403
- 상태 판단은 Service에서만(상태 전이와 정합성은 Service 단일 책임)
- 에러 응답은 `GlobalExceptionHandler` 단일 경로