# KakaoPay Ready / Approve API Contract

- Source: KakaoPay Developers official docs / KakaoPay Developers forum
- Primary docs: https://developers.kakaopay.com/docs/payment/online/single-payment
- Checked at: 2026-05-13
- Scope: online single payment ready / approve only
- Secrets: not included
- Production operation: out of scope
- Moonseo usage: S17 real HTTP adapter + local/dev smoke

---

## 1. API Version

Moonseo uses KakaoPay Open API online single payment endpoints.

- Ready endpoint: `https://open-api.kakaopay.com/online/v1/payment/ready`
- Approve endpoint: `https://open-api.kakaopay.com/online/v1/payment/approve`
- Auth header format: `Authorization: SECRET_KEY ${SECRET_KEY}`
- Content type: `application/json`

Legacy endpoint/header combinations are not used.

- Do not use `https://kapi.kakao.com/v1/payment/ready`
- Do not use `https://kapi.kakao.com/v1/payment/approve`
- Do not use `KakaoAK ...`
- Do not use `application/x-www-form-urlencoded;charset=utf-8`

---

## 2. Ready API

### Endpoint

```http
POST https://open-api.kakaopay.com/online/v1/payment/ready
```

### Headers

```http
Authorization: SECRET_KEY ${SECRET_KEY}
Content-Type: application/json
```

### Request fields

- `cid`
- `partner_order_id`
- `partner_user_id`
- `item_name`
- `quantity`
- `total_amount`
- `vat_amount`
- `tax_free_amount`
- `approval_url`
- `cancel_url`
- `fail_url`

### Moonseo request mapping

- `cid` comes from KakaoPay properties.
- For local/dev smoke, use KakaoPay test CID if available for the selected KakaoPay Developers app.
- Do not hard-code `cid` in Java code.
- `partner_order_id` uses `orders.order_no`.
- `orders.id` is not sent to KakaoPay as `partner_order_id`.
- `partner_user_id` uses a non-sensitive stable surrogate derived from authenticated user id.
- Format: `moonseo-user-{userId}`
- Raw email, phone number, or access token must not be sent as `partner_user_id`.
- `item_name` is generated server-side from order items.
- If the order has one item, use that book title.
- If the order has multiple items, use `{firstBookTitle} 외 {n}건`.
- `quantity` is generated server-side from order items.
- Use the sum of `order_items.qty`.
- `total_amount` comes from `orders.pay_amount`.
- `vat_amount` follows KakaoPay official contract and Moonseo local/dev policy.
- `tax_free_amount` follows KakaoPay official contract and Moonseo local/dev policy.
- If the selected KakaoPay API contract allows zero values for local/dev smoke, use `0` unless a stricter tax policy is introduced.
- Before S17 CP1, verify whether `vat_amount` and `tax_free_amount` are required for the selected CID / payment mode.
- `approval_url`, `cancel_url`, `fail_url` come from Moonseo KakaoPay callback properties.

### Response fields used by Moonseo

- `tid`
- `next_redirect_pc_url`
- full raw payload

### Moonseo response mapping

- `tid` -> `payments.transaction_id`
- `next_redirect_pc_url` -> ready API response `redirectUrl`
- full response body -> `payments.raw_payload`

### Server-owned values

KakaoPay ready response must not overwrite:

- order ownership
- `orders.pay_amount`
- `orders.currency`
- `payments.status`
- authenticated user identity

---

## 3. Approve API

### Endpoint

```http
POST https://open-api.kakaopay.com/online/v1/payment/approve
```

### Headers

```http
Authorization: SECRET_KEY ${SECRET_KEY}
Content-Type: application/json
```

### Request fields

- `cid`
- `tid`
- `partner_order_id`
- `partner_user_id`
- `pg_token`

### `pg_token` source

- `pg_token` is not returned by the ready API.
- After user payment authentication succeeds, KakaoPay redirects to `approval_url` with `pg_token` as a query parameter.
- Moonseo calls approve API with stored `tid` and received `pg_token`.

### Moonseo request mapping

- `cid` comes from KakaoPay properties.
- `tid` comes from stored `payments.transaction_id`.
- `partner_order_id` comes from the same Moonseo order identifier used in ready.
- `partner_user_id` comes from the same Moonseo user surrogate used in ready.
- `pg_token` comes from KakaoPay redirect query parameter.

### Response fields used by Moonseo

- `tid`
- `amount.total`
- `approved_at`
- full raw payload

### Moonseo response mapping

- `tid` -> settlement transaction id
- `amount.total` -> provider amount check only
- `approved_at` -> provider approval timestamp reference
- full response body -> settlement raw payload

### Server-owned values

KakaoPay approve response must not overwrite:

- order ownership
- `orders.pay_amount`
- `orders.currency`
- `payments.status` transition authority
- authenticated user identity

Provider amount may be compared against server-owned amount, but must not become the source of truth.

---

## 4. Redirect URL Policy

KakaoPay redirects to one of the URLs sent in ready request.

- `approval_url`: success path, receives `pg_token`
- `cancel_url`: user cancellation path
- `fail_url`: authentication/payment failure path

For local/dev smoke, these URLs must be reachable by the client environment that completes KakaoPay authentication.

`localhost` may fail when the redirect happens from a mobile or external KakaoPay context. Use a reachable dev URL or public tunnel if needed.

Recommended local/dev shape:

```text
https://<public-dev-host>/api/payments/kakaopay/approve
https://<public-dev-host>/api/payments/kakaopay/cancel
https://<public-dev-host>/api/payments/kakaopay/fail
```

If using ngrok, the host will look similar to:

```text
https://<random-or-fixed-subdomain>.ngrok-free.app
```

Do not commit the actual ngrok URL if it is temporary and local-only.

- The actual local/dev URL is supplied through environment variables.
- Temporary public tunnel URLs must not be committed as fixed project config.

---

## 5. Moonseo Properties

Recommended property names:

```yaml
moonseo:
  payment:
    kakao:
      base-url: https://open-api.kakaopay.com
      cid: ${KAKAOPAY_CID}
      secret-key: ${KAKAOPAY_SECRET_KEY}
      approval-url: ${KAKAOPAY_APPROVAL_URL}
      cancel-url: ${KAKAOPAY_CANCEL_URL}
      fail-url: ${KAKAOPAY_FAIL_URL}
```

Local/dev example values must be supplied through environment variables, IntelliJ run configuration, or non-committed local config.

Do not commit:

- `KAKAOPAY_SECRET_KEY`
- production `cid`
- actual production account values
- `.env`
- local config files containing secrets

---

## 6. Moonseo S17 Scope

S17 includes:

- `KakaoPayReadyHttpClient`
- `KakaoPayApproveHttpClient`
- request / response DTOs for KakaoPay ready and approve
- KakaoPay properties
- local/dev smoke path
- existing S13~S16 settlement regression

S17 excludes:

- production-grade PG failure handling
- refund provider HTTP adapter
- provider signature verification hardening
- production secret operation
- dashboard / monitoring / alerting
- APM / tracing

---

## 7. Moonseo Adapter Rules

### Ready adapter

The ready HTTP adapter may use KakaoPay-specific request / response fields.

However, after adapter mapping, the application layer must only depend on Moonseo internal contract values:

- `transactionId`
- `redirectUrl`
- `rawPayload`

The ready adapter must not decide:

- order ownership
- order amount source of truth
- currency source of truth
- payment status transition

### Approve adapter

The approve HTTP adapter may use KakaoPay-specific request / response fields.

However, after adapter mapping, settlement must depend on Moonseo internal contract values:

- `transactionId`
- provider amount for comparison only
- `rawPayload`
- provider approval timestamp as reference only

The approve adapter must not decide:

- order ownership
- final order amount
- currency source of truth
- inventory mutation
- `Payment.status`
- `Order.status`

---

## 8. Amount Policy

Moonseo server-owned amount is the source of truth.

- Ready request `total_amount` is derived from `orders.pay_amount`.
- Approve response `amount.total` may be compared with `orders.pay_amount`.
- If provider amount and server-owned amount differ, settlement must not proceed.
- Provider amount must not overwrite `orders.pay_amount` or `payments.amount`.

---

## 9. Currency Policy

Moonseo current-line currency is `KRW`.

- Currency is not accepted from client request.
- Currency is not accepted from provider response as source of truth.
- Currency is derived from Moonseo server policy / owning aggregate.

---

## 10. Status Transition Policy

KakaoPay response does not directly set Moonseo domain status.

Moonseo controls status transitions.

Expected S17 flow:

```text
S13:
Payment READY created or reused

S14:
Approve / settlement path transitions:
Payment READY -> SUCCESS
Order PLACED -> PAID
InventoryLedger ORDER -qty recorded

S17:
Real KakaoPay ready/approve adapter is connected to the existing S13~S16 boundary and settlement path.
```

S17 must not redesign S13~S16 settlement rules.

---

## 11. Error Mapping Policy

KakaoPay HTTP / response errors are mapped to Moonseo payment error handling.

Minimum S17 behavior:

- network failure -> `PAYMENT_ERROR`
- non-2xx provider response -> `PAYMENT_ERROR`
- invalid / missing provider response field -> `PAYMENT_ERROR`
- amount mismatch on approve -> settlement must not proceed

Provider error response body should be preserved as raw diagnostic data where safe.

Do not expose secrets or sensitive provider credentials in API error responses.

---

## 12. Local / Dev Smoke Preconditions

Before running local/dev smoke:

- Spring Boot app is running locally.
- public tunnel or dev URL is available.
- `approval_url`, `cancel_url`, `fail_url` point to reachable HTTPS URLs.
- Kakao Developers / KakaoPay Developers platform domain is configured if required.
- `KAKAOPAY_SECRET_KEY` is available only in local environment.
- real secret values are not committed.

Smoke goal:

- ready API call succeeds and returns redirect URL.
- user can complete KakaoPay authentication in browser.
- `approval_url` receives `pg_token`.
- approve API call succeeds.
- existing settlement path updates `Payment`, `Order`, and `InventoryLedger` consistently.

Smoke is not a production readiness test.

---

## 13. Contract Assumptions For S17

S17 uses the contract defined in this document as the implementation source of truth.

The following assumptions are fixed for S17 unless the official KakaoPay docs or local/dev smoke prove otherwise.

- Ready request fields are limited to the fields listed in `## 2. Ready API`.
- Approve request fields are limited to the fields listed in `## 3. Approve API`.
- Ready response mapping uses `tid`, `next_redirect_pc_url`, and full raw payload only.
- Approve response mapping uses `tid`, `amount.total`, `approved_at`, and full raw payload only.
- For local/dev smoke, `vat_amount` and `tax_free_amount` use `0` if the selected KakaoPay CID / payment mode accepts zero values.
- If KakaoPay rejects the selected `vat_amount` / `tax_free_amount` policy, update this document before changing adapter code.
- `cid` is supplied from environment-backed KakaoPay properties.
- `TC0ONETIME` may be used only if it is valid for the selected KakaoPay Developers app / environment.
- Redirect URLs are supplied from environment variables.
- Temporary public tunnel URLs must not be committed as fixed project config.
- Mobile-specific redirect fields are excluded from S17 unless the local/dev smoke explicitly requires a mobile flow.
- Provider error body structure is not mapped into domain-specific error codes in S17.
- S17 maps provider HTTP failure, non-2xx response, malformed response, and missing required provider fields to Moonseo `PAYMENT_ERROR`.

If the official KakaoPay docs or local/dev smoke contradict any item above, update this document first and regenerate the S17 Kickoff / CP Roadmap.


## 14. Provider Error Response

Before implementing S17 HTTP adapters, verify the official KakaoPay error response structure.

Minimum Moonseo handling:

- non-2xx response -> `PAYMENT_ERROR`
- missing required response field -> `PAYMENT_ERROR`
- malformed response body -> `PAYMENT_ERROR`
- provider error body may be stored/logged only if it does not contain secrets
- API response must not expose `SECRET_KEY`, authorization header, or provider credentials
