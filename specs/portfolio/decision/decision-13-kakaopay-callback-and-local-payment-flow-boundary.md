# Decision 13 - KakaoPay Callback / Local Payment Flow 경계 전략

> **KakaoPay provider callback을 결제 결과의 기준 진입점으로 두고, local flow는 별도 정책을 만들지 않고 같은 callback / settlement 흐름을 재현하는 방식으로 유지한다.**
> 

### Context

- 결제 흐름에는 실제 KakaoPay HTTP adapter를 사용하는 흐름과, 외부 provider 없이 로컬에서 결제 과정을 재현하는 흐름이 함께 존재한다.
- `ready` 단계는 같은 사용자 API에서 시작하고, 내부 `KakaoPayReadyClient` 구현만 local / http로 갈린다.
- `approve` 단계에는 두 진입점이 존재한다.
    - authenticated user가 직접 호출하는 approve API
    - KakaoPay redirect 이후 public callback으로 들어오는 approve callback
- 결제 중 취소와 결제 실패는 실제 provider 환경에서는 KakaoPay가 `cancel_url`, `fail_url`로 사용자 브라우저를 되돌려 보내면서 발생한다.
- local 환경에서는 실제 KakaoPay 화면과 redirect가 없기 때문에, 성공 / 취소 / 실패를 어떤 방식으로 재현할지 경계를 고정해야 했다.
- 추가적으로 callback 처리 후 브라우저를 어떤 결과 화면으로 연결할지도 함께 결정해야 했다.

---

### Considerations

- **provider callback과 도메인 상태 변경의 경계**
    - KakaoPay callback은 provider에서 사용자 브라우저가 되돌아오는 진입점이다.
    - provider adapter가 주문 / 결제 / 재고 / 환불 상태 변경 정책을 직접 가지면 local / http 구현마다 정책이 갈라질 수 있다.
    - provider 종류와 무관하게 같은 애플리케이션 정책을 적용하려면, 상태 변경은 서버 내부 서비스 흐름으로 모아야 한다.
- **approve와 cancel / fail의 성격 차이**
    - approve는 결제 성공을 확정하고 settlement로 이어지는 핵심 경로다.
    - authenticated approve API는 실제 브라우저 redirect를 재현하는 경로는 아니지만, 외부 redirect 없이 settlement 자체를 빠르게 검증하는 데 유용하다.
    - 반면 cancel / fail은 성공 정산이 아니라 `READY` 결제 시도의 종료 또는 중단을 표현하는 callback 이벤트에 가깝다.
    - cancel / fail에 별도 authenticated direct API를 만들면 외부 사용자 API의 의미가 불필요하게 늘어나고, callback 흐름과 정책이 중복될 수 있다.
- **cancel과 fail의 의미 구분**
    - 결제 실패는 주문 취소와 같은 의미가 아니다.
    - fail을 주문 취소로 처리하면 미결제 주문 재시도 정책과 충돌한다.
    - cancel은 사용자가 결제 진행 중 주문을 중단한 흐름이고, fail은 결제 시도 자체가 실패한 흐름이다.
    - 두 흐름은 payment 종료 방식은 비슷해도 order 상태 해석이 다르다.
- **local flow의 역할**
    - local adapter는 실제 KakaoPay HTTP 호출을 대체해 `transactionId`, `redirectUrl`, raw payload를 만들어주는 역할이다.
    - local flow가 별도 주문 / 결제 / 환불 정책을 가지면 provider adapter가 도메인 정책을 침범하게 된다.
    - local 환경은 별도 정책을 만드는 곳이 아니라, 기존 애플리케이션 흐름을 재현하는 경로여야 한다.
- **callback 응답 방식**
    - KakaoPay approve / cancel / fail callback은 사용자의 브라우저가 도착하는 endpoint다.
    - callback endpoint가 JSON만 반환하면 실제 사용자 화면 흐름과 맞지 않는다.
    - callback 처리 후에는 서버가 정한 frontend 결과 URL로 이동시키는 방식이 더 자연스럽다.
- **결제 후 주문 취소와 callback의 분리**
    - 결제 완료 후 사용자가 서비스 화면에서 주문 취소를 누르는 흐름은 KakaoPay callback이 아니다.
    - 이 흐름까지 callback에 섞으면 provider 결과 처리와 사용자 주문 취소 API의 책임이 흐려진다.
    - 결제 후 주문 취소는 authenticated user의 주문 취소 API에서 별도로 처리하는 것이 더 명확하다.

---

### Decision

- **KakaoPay provider callback 진입점은 아래 세 가지로 고정한다.**
    - `GET /api/payments/kakaopay/approve`
    - `GET /api/payments/kakaopay/cancel`
    - `GET /api/payments/kakaopay/fail`
- **KakaoPay approve callback은 provider approve 호출 후 기존 settlement 경로로 합류한다.**
    - 결제 성공 처리는 공통 settlement 로직에서 수행한다.
    - 중복 approve callback은 추가 상태 변경 없이 기존 성공 상태를 기준으로 처리한다.
    - 처리 후 frontend success URL로 302 redirect한다.
- **KakaoPay cancel callback은 사용자가 결제 진행 중 주문을 중단한 결제 전 취소 흐름으로 처리한다.**
    - `Order.status = PLACED` 주문을 `CANCELED`로 전이한다.
    - 연결된 `READY` payment는 `FAILED`로 종료한다.
    - 재고와 재고 이력은 변경하지 않는다.
    - 처리 후 frontend cancel URL로 302 redirect한다.
- **KakaoPay fail callback은 결제 시도 실패 흐름으로 처리한다.**
    - 연결된  `READY` payment는 `FAILED`로 종료한다.
    - `Order.status = PLACED`는 유지한다.
    - 주문 취소로 처리하지 않는다.
    - 재고와 재고 이력은 변경하지 않는다.
    - 처리 후 frontend fail URL로 302 redirect한다.
- **KakaoPay cancel / fail callback은 `READY` payment가 존재할 때만 정상 처리한다.**
    - 이미 `SUCCESS` 또는 `FAILED`로 종료된 payment에 대한 cancel / fail callback은 정상 재처리 대상으로 보지 않는다.
- **frontend 결과 URL은 서버 설정값으로 구성한다.**
    - callback 처리 결과에 따라 success / cancel / fail URL 중 하나를 선택한다.
    - query parameter에는 최소 식별값만 포함한다.
- **local payment flow는 별도 cancel / fail 비즈니스 로직을 만들지 않는다.**
    - local 취소 / 실패 재현은 기존 cancel / fail callback endpoint를 직접 호출해 처리한다.
    - local adapter는 provider 응답 대체 역할만 가진다.
    - 주문 / 결제 / 재고 상태 변경은 provider adapter가 아니라 애플리케이션 서비스와 공통 settlement / cancel / refund 로직에서 처리한다.
- **local 환경에서 성공 settlement를 빠르게 검증할 때는 authenticated approve API를 사용할 수 있다.**
    - 이 경로는 실제 브라우저 redirect를 재현하는 경로가 아니라, local approve adapter와 공통 settlement 흐름을 검증하기 위한 편의 진입점이다.
- **callback 기반 성공 흐름은 별도 local 전용 API를 만들지 않고, 필요 시 기존 approve callback endpoint를 테스트 또는 개발용 호출로 직접 검증한다.**
    - 현재 local adapter가 approve callback을 자동 호출하는 흐름은 없다.
    - 이 경로는 KakaoPay redirect 이후 public approve callback이 들어오는 흐름을 검증하기 위한 것이다.
- **실제 브라우저 기반 결제 성공 흐름의 기준 진입점은 KakaoPay approve callback으로 둔다.**
    - authenticated approve API와 KakaoPay approve callback은 진입점이 다르지만, 결제 성공 처리는 공통 settlement 기준으로 합류한다.
- **결제 완료 후 주문 취소는 KakaoPay callback 흐름으로 처리하지 않는다.**
    - authenticated user의 주문 취소 API에서 처리한다.
    - 응답은 302 redirect가 아니라 JSON으로 반환한다.
    - frontend는 응답 후 주문 상세를 재조회하거나 화면을 갱신한다.

---

### Outcome

- 실제 KakaoPay HTTP 흐름과 local 재현 흐름이 같은 애플리케이션 정책을 공유한다.
- provider adapter가 주문 / 결제 / 환불 상태 전이 정책을 직접 가지지 않는다.
- cancel / fail에 대해 별도 local API 없이 기존 callback endpoint 직접 호출로 재현할 수 있다.
- authenticated approve API와 KakaoPay approve callback은 진입점은 다르지만, 결제 성공 처리는 같은 settlement 기준으로 합류한다.
- KakaoPay callback 응답은 브라우저 흐름에 맞게 frontend 결과 페이지로 연결된다.
- 결제 중 취소, 결제 실패, 결제 후 주문 취소의 책임 경계가 명확히 분리된다.
- 결제 실패와 주문 취소를 분리해 미결제 주문 재시도 정책과 충돌하지 않는다.