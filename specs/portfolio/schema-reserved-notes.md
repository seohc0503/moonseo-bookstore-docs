# Schema Reserved Notes

---

## 1. 문서 목적

- 이 문서는 `logical-schema-current.md`에서 제외된 물리 스키마 잔존 요소만 정리한다.

---

## 2. Reserved Table / View

### 2.1 배송

- `shipment_status`
- `shipments`

현재 라인에서 shipment 도메인을 다루지 않으므로 제외한다.

### 2.2 위시리스트 / 리뷰

- `wishlists`
- `reviews`

현재 라인에서 wishlist / review를 다루지 않으므로 제외한다.

### 2.3 게시판 / 고객센터

- `notices`
- `faqs`
- `inquiry_status`
- `inquiries`
- `inquiry_answers`

현재 라인에서 notice / FAQ / inquiry를 다루지 않으므로 제외한다.

### 2.4 파일 / 운영 보조

- `files`
- `admin_logs`

현재 라인에서 files / admin 운영 로그를 다루지 않으므로 제외한다.

### 2.5 통계

- `sales_stats` (VIEW)

현재 라인에서 sales stats를 다루지 않으므로 제외한다.

---

## 3. Reserved Column Notes

### 3.1 `categories.parent_id`

- self-reference FK 컬럼으로 물리적으로 남아 있다.
- 현재 라인은 flat category만 사용하므로 제외한다.

### 3.2 `books.subtitle`

- 도서 부제 컬럼으로 물리적으로 남아 있다.
- 현재 catalog 설명 범위에서 사용하지 않으므로 제외한다.

### 3.3 `books.ext_source`

- 외부 연동 source 저장 컬럼으로 물리적으로 남아 있다.
- 외부 Book Import API를 현재 라인에서 다루지 않으므로 제외한다.

### 3.4 `books.ext_payload`

- 외부 원문 payload 보관용 JSON 컬럼으로 물리적으로 남아 있다.
- 외부 Book Import API를 현재 라인에서 다루지 않으므로 제외한다.

---

## 4. Reserved Domain / Seed Notes

### 4.1 `payment_methods.code`

- `CARD`
- `NAVERPAY`
- `TOSS`

seed row는 남아 있으나 현재 라인에서는 사용하지 않는다.

### 4.2 `shipment_status.code`

- `READY`
- `SHIPPED`
- `DELIVERED`
- `RETURNED`

lookup row는 남아 있으나 현재 라인에서는 사용하지 않는다.

### 4.3 `inquiry_status.code`

- `PENDING`
- `ANSWERED`

lookup row는 남아 있으나 현재 라인에서는 사용하지 않는다.

### 4.4 `inventory_ledger.reason_code`

- `RETURN`
- `MANUAL`

schema에는 남아 있으나 현재 라인에서는 사용하지 않는다.

### 4.5 `shipments.carrier`

- `CJ`
- `LOGEN`
- `POST`
- `HANJIN`

shipment 도메인 자체가 현재 라인에서 제외되어 있으므로 포함하지 않는다.

### 4.6 `files.owner_type`

- `NOTICE`
- `INQUIRY`
- `REVIEW`

files 도메인 자체가 현재 라인에서 제외되어 있으므로 포함하지 않는다.