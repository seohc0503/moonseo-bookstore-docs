# 3. Status Code Specification

| 상태그룹 | 사용 위치 | 코드 | 설명 | 저장 방식 | 비고 |
| --- | --- | --- | --- | --- | --- |
| UserStatusCode | users.status_id | ACTIVE | 활성 사용자 | enum-lookup |  |
| UserStatusCode | users.status_id | WITHDRAWN | 탈퇴 사용자 | enum-lookup |  |
|  |  |  |  |  |  |
| BookStatusCode | books.status_id | ON_SALE | 판매 중 | enum-lookup | 노출 + 주문 가능 |
| BookStatusCode | books.status_id | OUT_OF_STOCK | 품절 | enum-lookup | 주문 불가 |
| BookStatusCode | books.status_id | HIDDEN | 판매 중지 | enum-lookup | 비노출(관리자만) |
|  |  |  |  |  |  |
| OrderStatusCode | orders.status_id | PLACED | 주문 접수 | enum-lookup | 주문서 작성 완료 (결제 승인 전) |
| OrderStatusCode | orders.status_id | PAID | 결제 완료 | enum-lookup | 결제 승인 완료, 출고 가능 상태 |
| OrderStatusCode | orders.status_id | CANCELED | 주문 취소 | enum-lookup | 결제 승인 전 취소 (PLACED 상태에서만 전이 허용) |
|  |  |  |  |  |  |
| PaymentStatus | payments.status | READY | 결제 준비 | enum-string | 주문서 작성 완료 (결제 승인 전) |
| PaymentStatus | payments.status | SUCCESS | 결제 완료 | enum-string | 결제 승인 성공 |
| PaymentStatus | payments.status | FAILED | 결제 실패 | enum-string | 결제 승인 실패 |
| PaymentStatus | payments.status | CANCELED | 전액 환불 완료 | enum-string | 금액 기준 전액 환불이 완료된 상태 |
|  |  |  |  |  |  |
| ShipmentStatusCode | shipments.status_id | READY | 출고 대기 | enum-lookup | 출고 전 상태.Shipment는 OrderStatus=PAID 상태에서만 최초 생성 가능. |
| ShipmentStatusCode | shipments.status_id | SHIPPED | 출고 완료 | enum-lookup | 배송 중 (출고 완료 후) |
| ShipmentStatusCode | shipments.status_id | DELIVERED | 배송 완료 | enum-lookup |  |
| ShipmentStatusCode | shipments.status_id | RETURNED | 반품 완료 | enum-lookup |  |
|  |  |  |  |  |  |
| RefundStatus | refunds.status | REQUESTED | 환불 요청 | enum-string |  |
| RefundStatus | refunds.status | PROCESSING | 환불 처리 중 | enum-string |  |
| RefundStatus | refunds.status | COMPLETED | 환불 완료 | enum-string |  |
| RefundStatus | refunds.status | FAILED | 환불 실패 | enum-string |  |
|  |  |  |  |  |  |
| InventoryReasonCode | inventory_ledger.reason_code | ORDER | 주문 차감(-) | enum-string |  |
| InventoryReasonCode | inventory_ledger.reason_code | VOID | 무효화 복구(+) | enum-string | 결제 SUCCESS 이후, 출고 전 주문 무효화로 인한 재고 복구 |
| InventoryReasonCode | inventory_ledger.reason_code | RETURN | 반품 복구(+) | enum-string |  |
| InventoryReasonCode | inventory_ledger.reason_code | MANUAL | 수동 조정(+/-) | enum-string |  |
|  |  |  |  |  |  |
| InquiryStatusCode | inquiries.status_id | PENDING | 답변 대기 | enum-lookup |  |
| InquiryStatusCode | inquiries.status_id | ANSWERED | 답변 완료 | enum-lookup |  |
|  |  |  |  |  |  |
| ExtSource | books.ext_source | GOOGLE_BOOKS | Google Books | enum-string |  |
| ExtSource | books.ext_source | NAVER_BOOKS | Naver Books | enum-string |  |
|  |  |  |  |  |  |
| AdminAction | admin_logs.action | CREATE | 생성 | code-only enum |  |
| AdminAction | admin_logs.action | UPDATE | 수정 | code-only enum |  |
| AdminAction | admin_logs.action | DELETE | 삭제 | code-only enum |  |
| AdminAction | admin_logs.action | APPROVE | 승인 | code-only enum |  |

---

- **enum-lookup**        : DB에 lookup 테이블 존재 + FK로 무결성 강제
- **enum-string**          : DB에는 문자열만 저장, 애플리케이션 enum으로 검증
- **code-only enum**   : DB 제약 없음, 코드 레벨에서만 enum으로 통제

---
