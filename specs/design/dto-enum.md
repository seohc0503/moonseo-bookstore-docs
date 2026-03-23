# 8. DTO/Enum

### **🔤 Enums**

```java
package com.moonseo.enums;

// enum-lookup (FK)
public enum UserStatusCode      { ACTIVE, WITHDRAWN }
public enum BookStatusCode      { ON_SALE, OUT_OF_STOCK, HIDDEN }
public enum OrderStatusCode     { PLACED, PAID, CANCELED }
public enum ShipmentStatusCode  { READY, SHIPPED, DELIVERED, RETURNED }
public enum InquiryStatusCode   { PENDING, ANSWERED }

// enum-string (application-managed)
public enum PaymentStatus       { READY, SUCCESS, FAILED, CANCELED }
public enum RefundStatus        { REQUESTED, PROCESSING, COMPLETED, FAILED }
public enum InventoryReasonCode { ORDER, VOID, RETURN, MANUAL }
public enum ShipmentCarrierCode { CJ, LOGEN, POST, HANJIN }
public enum FileOwnerType       { NOTICE, INQUIRY, REVIEW }
public enum ExtSource           { GOOGLE_BOOKS, NAVER_BOOKS }
public enum SocialProvider      { GOOGLE }

// code-only enum (DB X)
public enum UserRole            { USER, ADMIN }
public enum AdminAction         { CREATE, UPDATE, DELETE, APPROVE }
```

### **👤 User**

```java
package com.moonseo.dto.user;

/* 사용자 기본 응답 DTO (phone은 null 가능) */
public record UserDTO(
        Long id,
        String email,
        String name,
        String phone,
        UserStatusCode status,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.user;

/* 일반 회원가입 입력 DTO (phone은 선택값) */
public record UserCreateDTO(
        String email,
        String password,
        String name,
        String phone
) {}
```

```java
package com.moonseo.dto.user;

/* 소셜 로그인 최초 진입 시, provider/providerUserId/email/name으로 즉시 회원을 생성하기 위한 입력 DTO */
public record UserSocialCreateDTO(
        String email,
        String provider,
        String providerUserId,
        String name
) {}
```

```java
package com.moonseo.dto.user;

/* 로그인 사용자가 자신의 프로필 정보를 부분 수정할 때 사용하는 입력 DTO (phone은 선택값) */
public record UserUpdateDTO(
    String name,
    String phone
) {}

```

```java
package com.moonseo.dto.user;

/* 일반 계정 사용자가 현재 비밀번호를 검증한 뒤 새로운 비밀번호로 변경할 때 사용하는 입력 DTO */
public record ChangePasswordDTO(
    String currentPassword,
    String newPassword
) {}
```

```java
package com.moonseo.dto.user;

/* 사용자 본인이 연동된 소셜 로그인 정보를 조회할 때 사용하는 응답 DTO */
public record UserSocialDTO(
        String provider,
        String providerUserId,
        OffsetDateTime linkedAt
) {}
```

```java
package com.moonseo.dto.user;

/* 사용자의 배송지 목록/상세를 조회할 때 사용하는 주소 응답 DTO */
public record UserAddressDTO(
        Long id,
        Long userId,
        String label,
        String recipient,
        String phone,
        String zip,
        String addr1,
        String addr2,
        boolean isDefaultShipping,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.user;

/* 사용자가 기존 배송지 정보를 부분 수정할 때 사용하는 입력 DTO (null 값은 해당 필드 미변경) */
public record UserAddressUpdateDTO(
        String label,
        String recipient,
        String phone,
        String zip,
        String addr1,
        String addr2,
        Boolean isDefaultShipping
) {}
```

### 📚 **Book**

```java
package com.moonseo.dto.book;

/* 카테고리 목록/상세 조회 시 사용하는 기본 카테고리 응답 DTO */
public record CategoryDTO(
        Long id,
        String name,
        Long parentId,
        int displayOrder,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.book;

/* 관리자가 새 카테고리를 등록할 때 사용하는 입력 전용 DTO */
public record CategoryCreateDTO(
        String name,
        Long parentId,
        int displayOrder
) {}
```

```java
package com.moonseo.dto.book;

/* 기존 카테고리를 부분 수정할 때 사용하는 입력 전용 DTO (null 허용) */
public record CategoryUpdateDTO(
        String name,
        Long parentId,
        Integer displayOrder
) {}
```

```java
package com.moonseo.dto.book;

/* 도서 목록/상세 조회 시 화면에 보여주는 책 자체 응답 DTO */
public record BookDTO(
        Long id,
        Long categoryId,
        String isbn13,
        String title,
        String subtitle,
        String author,
        String publisher,
        LocalDate publishedAt,
        Integer price,
        Integer salePrice,
        String currency,
        Integer stockQty,
        BookStatusCode status,
        String thumbnailUrl,
        ExtSource extSource,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.book;

/* 관리자가 새 도서를 등록할 때 사용하는 입력 DTO */
public record BookCreateDTO(
        Long categoryId,
        String isbn13,        
        String title,
        String subtitle,
        String author,
        String publisher,
        LocalDate publishedAt,
        Integer price,
        Integer salePrice,
        String currency,
        Integer stockQty,
        BookStatusCode status,
        String thumbnailUrl,
        ExtSource extSource
) {}
```

```java
package com.moonseo.dto.book;

/* 기존 도서의 정보를 수정할 때 사용하는 입력 DTO */
public record BookUpdateDTO(
        Long categoryId,
        String title,
        String subtitle,
        String author,
        String publisher,
        LocalDate publishedAt,
        Integer price,
        Integer salePrice,
        String currency,
        Integer stockQty,
        BookStatusCode status,
        String thumbnailUrl,
        ExtSource extSource
) {}
```

```java
package com.moonseo.dto.book;

/* 사용자의 위시리스트에 담긴 '항목 1개'를 조회할 때 사용하는 응답 DTO */
public record WishlistItemDTO(
        Long id,
        Long userId,
        Long bookId,
        OffsetDateTime createdAt
) {}
```

```java
package com.moonseo.dto.book;

/* 위시리스트에 책 1권을 추가할 때 사용하는 최소 입력 DTO */
public record WishlistAddDTO(Long bookId) {}
```

```java
package com.moonseo.dto.book;

/* 리뷰 목록/상세 조회 시 사용하는 리뷰 응답 DTO */
public record ReviewDTO(
        Long id,
        Long userId,
        Long bookId,
        int rating,
        String title,
        String content,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.book;

/* 구매자가 새 리뷰를 작성할 때 사용하는 입력 DTO */
public record ReviewCreateDTO(
        int rating,
        String title,
        String content
) {}
```

```java
package com.moonseo.dto.book;

/* 작성자가 자신의 리뷰를 수정할 때 사용하는 입력 DTO */
public record ReviewUpdateDTO(
        Integer rating,
        String title,
        String content
) {}
```

### **🛒 cart**

```java
package com.moonseo.dto.cart;

/* 장바구니에 담긴 '상품 1줄'을 표현하는 응답 DTO */
public record CartItemDTO(
        Long id,
        Long cartId,
        Long bookId,
        Integer qty,
        Integer currentPrice,     // 조회 시 books 테이블에서 가져온 현재 가격
        Integer priceSnapshot,    // 담을 당시 가격
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.cart;

/* 사용자 장바구니의 전체 상태를 내려주는 응답 DTO */
public record CartDTO(
        Long id,
        Long userId,
        List<CartItemDTO> items,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.cart;

/* 장바구니에 새 책을 담을 때 사용하는 입력 DTO */
public record CartAddItemDTO(Long bookId, Integer qty) {}
```

```java
package com.moonseo.dto.cart;

/* 장바구니에 담긴 수량을 변경할 때 사용하는 입력 DTO (최소 수량 1개) */
public record CartUpdateItemDTO(Long itemId, Integer qty) {}
```

```java
package com.moonseo.dto.cart;

/* 장바구니에 담긴 상품 '1개'를 장바구니에서 삭제하는 입력 DTO */
public record CartRemoveItemDTO(Long itemId) {}
```

### 🧾 order

```java
package com.moonseo.dto.order;

/* 주문에 포함된 '주문 상품 1개'의 스냅샷 응답 DTO */
public record OrderItemDTO(
        Long id,
        Long orderId,
        Long bookId,
        String titleSnapshot,     // 스냅샷
        Integer unitPrice,        // 스냅샷
        Integer qty,
        Integer subtotal,
        String currency,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.order;

/* 주문 목록 화면에서 사용하는 주문 요약 DTO */
public record OrderSummaryDTO(
        Long id,
        String orderNo,
        Long userId,
        OrderStatusCode status,
        Integer payAmount,
        String currency,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.order;

/* 주문 상세 화면에 필요한 모든 정보를 담은 최종 응답 DTO */
/*
 * OrderStatus=CANCELED는 결제 전 취소만을 의미함.
 * 결제 완료 이후의 취소/반품은 OrderStatus를 변경하지 않고 Refund로 처리.
 * canceledAt은 결제 전 취소가 발생한 경우에만 값이 존재.
 */
public record OrderDetailDTO(
        Long id,
        String orderNo,
        Long userId,
        OrderStatusCode status,
        Long paymentMethodId,

        Integer itemsAmount,
        Integer shippingFee,
        Integer discountAmount,
        Integer payAmount,
        String currency,

        String receiverName,
        String receiverPhone,
        String addrZip,
        String addr1,
        String addr2,
        String memo,
        
        List<OrderItemDTO> items,
        List<RefundDTO> refunds,
        PaymentDTO payment,
        ShipmentDTO shipment,

        OffsetDateTime createdAt,
        OffsetDateTime updatedAt,
        OffsetDateTime canceledAt
) {}
```

```java
package com.moonseo.dto.order;

/* 주문 생성 시, 주문에 포함될 '상품 1개'를 표현하는 입력 DTO */
public record OrderCreateItemDTO(Long bookId, Integer qty) {}
```

```java
package com.moonseo.dto.order;

/* 결제 직전, 주문을 생성하기 위해 클라이언트가 보내는 입력 DTO */
public record OrderCreateDTO(
        Long addressId,
        String memo,
        Long paymentMethodId,
        String currency,
        List<OrderCreateItemDTO> items
) {}
```

### **💳 pay**

```java
package com.moonseo.dto.pay;

/* 주문에 연결된 결제 정보를 사용자에게 보여주기 위한 응답 DTO */
public record PaymentDTO(
        Long id,
        Long orderId,
        PaymentStatus status,
        String transactionId,
        Integer amount,
        String currency,
        OffsetDateTime paidAt,
        OffsetDateTime createdAt
) {}
```

```java
package com.moonseo.dto.pay;

/* PG 인증 완료 후, 결제를 확정하기 위해 서버에 전달하는 입력 DTO */
public record PaymentApproveDTO(String pgToken) {}
```

```java
package com.moonseo.dto.pay;

/* 환불 내역 중 '주문 상품 단위' 환불 정보를 표현하는 응답 DTO */
public record RefundItemDTO(
        Long id,
        Long refundId,
        Long orderItemId,
        Integer qty,
        Integer amount
) {}
```

```java
package com.moonseo.dto.pay;

/* 환불 요청/처리 상태를 조회할 때 사용하는 환불 단위 응답 DTO */
public record RefundDTO(
        Long id,
        Long paymentId,
        RefundStatus status,
        List<RefundItemDTO> items,
        Integer amount,
        String reason,
        OffsetDateTime requestedAt,
        OffsetDateTime processedAt
) {}
```

```java
package com.moonseo.dto.pay;

/* 부분 환불 시, 어떤 상품을 얼마나 환불할지 지정하는 입력 DTO */
public record RefundItemCreateDTO(
        Long orderItemId,
        Integer qty
) {}
```

```java
package com.moonseo.dto.pay;

/* 환불 요청을 생성할 때 사용하는 최상위 입력 DTO */
public record RefundCreateDTO(
        Long paymentId,
        String reason,
        List<RefundItemCreateDTO> items
) {}
```

### **🚚 ship**

```java
package com.moonseo.dto.ship;

/* 주문의 배송 상태를 조회할 때 사용하는 배송 응답 DTO */
public record ShipmentDTO(
        Long id,
        Long orderId,
        ShipmentCarrierCode carrier,
        String trackingNo,
        ShipmentStatusCode status,
        OffsetDateTime shippedAt,
        OffsetDateTime deliveredAt
) {}
```

```java
package com.moonseo.dto.ship;

/* 관리자가 주문에 대한 배송 정보를 최초 등록할 때 사용하는 입력 DTO */
public record ShipmentCreateDTO(
        Long orderId,
        ShipmentCarrierCode carrier,
        String trackingNo,
        ShipmentStatusCode status,
        OffsetDateTime shippedAt
) {}
```

```java
package com.moonseo.dto.ship;

/* 배송상태/운송장 등을 갱신할 때 사용하는 입력 DTO */
public record ShipmentUpdateDTO(
        ShipmentCarrierCode carrier,
        String trackingNo,
        ShipmentStatusCode status,
        OffsetDateTime shippedAt,
        OffsetDateTime deliveredAt
) {}
```

### **🏭 inventory**

```java
package com.moonseo.dto.inventory;

/* 재고 증감 이력을 조회하기 위한 재고 원장 응답 DTO */
public record InventoryLedgerDTO(
        Long id,
        Long bookId,
        Integer changeQty,
        String refType,
        Long refId,
        InventoryReasonCode reasonCode,
        OffsetDateTime occurredAt
) {}
```

### **📨 cs**

```java
package com.moonseo.dto.cs;

/* 사용자의 1:1 문의 목록/상세를 조회할 때 사용하는 응답 DTO */
public record InquiryDTO(
        Long id,
        Long userId,
        InquiryStatusCode status,
        String subject,
        String content,
        OffsetDateTime createdAt
) {}
```

```java
package com.moonseo.dto.cs;

/* 사용자가 새 문의를 등록할 때 사용하는 입력 DTO */
public record InquiryCreateDTO(
        String subject,
        String content
) {}
```

```java
package com.moonseo.dto.cs;

/* 관리자가 작성한 문의 답변을 조회할 때 사용하는 응답 DTO */
public record InquiryAnswerDTO(
        Long id,
        Long inquiryId,
        Long adminId,
        String content,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.cs;

/* 관리자가 문의에 답변을 등록할 때 사용하는 입력 DTO */
public record InquiryAnswerCreateDTO(
        Long inquiryId,
        String content
) {}
```

```java
package com.moonseo.dto.cs;

/* 공지사항 목록/상세 조회에 사용하는 응답 DTO */
public record NoticeDTO(
        Long id,
        String title,
        String content,
        boolean pinned,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.cs;

/* 관리자가 새 공지사항을 등록할 때 사용하는 입력 DTO */
public record NoticeCreateDTO(
        String title,
        String content,
        boolean pinned
) {}
```

```java
package com.moonseo.dto.cs;

/* 공지사항을 수정할 때 사용하는 입력 DTO */
public record NoticeUpdateDTO(
        String title,
        String content,
        Boolean pinned
) {}
```

```java
package com.moonseo.dto.cs;

/* FAQ 목록/상세 조회용 응답 DTO */
public record FAQDTO(
        Long id,
        String question,
        String answer,
        int displayOrder,
        OffsetDateTime createdAt,
        OffsetDateTime updatedAt
) {}
```

```java
package com.moonseo.dto.cs;

/* 관리자가 FAQ를 새로 등록할 때 사용하는 입력 DTO */
public record FAQCreateDTO(
        String question,
        String answer,
        int displayOrder
) {}
```

```java
package com.moonseo.dto.cs;

/* 기존 FAQ를 수정할 때 사용하는 입력 DTO */
public record FAQUpdateDTO(
        String question,
        String answer,
        Integer displayOrder
) {}
```

### **📎 file**

```java
package com.moonseo.dto.file;

/* 첨부파일 메타데이터를 조회하기 위한 응답 DTO */
public record FileDTO(
        Long id,
        FileOwnerType ownerType,
        Long ownerId,
        String originalName,
        String storedName,
        String mimeType,
        Long size,
        String pathOrUrl,
        String checksum,
        OffsetDateTime createdAt
) {}
```

```java
package com.moonseo.dto.file;

/* 파일 업로드 시, 파일의 소속 대상을 지정하기 위한 입력 DTO */
public record FileUploadDTO(
        FileOwnerType ownerType,
        Long ownerId
) {}
```

### **🔐 auth**

```java
package com.moonseo.dto.auth;

/* 로그인/재발급 시 내려주는 인증 토큰 묶음 응답 DTO */
public record TokenPairDTO(
        String accessToken,
        String refreshToken,
        long expiresIn
) {}
```

```java
package com.moonseo.dto.auth;

/* 저장된 토큰 상태를 조회하기 위한 응답 DTO */
public record RefreshTokenRecordDTO(
        Long id,
        Long userId,
        OffsetDateTime expiresAt,
        OffsetDateTime revokedAt,
        OffsetDateTime createdAt
) {}
```

### **🧾 adminlog**

```java
package com.moonseo.dto.adminlog;

/* 관리자 행위 이력을 조회하기 위한 감사 로그 응답 DTO */
public record AdminLogDTO(
        Long id,
        Long adminId,
        String action,
        String entityType,
        Long entityId,
        OffsetDateTime createdAt
) {}
```

### **📈 stats**

```java
package com.moonseo.dto.stats;

/* 일자/도서 기준 매출 통계를 조회할 때 사용하는 응답 DTO */
public record SalesStatDTO(
        LocalDate statDate,
        Long bookId,
        Integer qty,
        Integer amount
) {}
```

### **🛡️ admin (관리자 전용)**

```java
package com.moonseo.dto.admin;

/* 관리자가 사용자의 소셜 로그인 연동 정보를 조회할 때 사용하는 응답 DTO */
public record UserSocialAdminDTO(
				Long id,
				Long userId,
				String provider,
				String providerUserId,
				OffsetDateTime linkedAt
) {}
```

```java
package com.moonseo.dto.admin;

/* 관리자가 결제 상세 + PG 원본 응답까지 확인할 때 사용하는 관리자 전용 DTO */
public record PaymentAdminDTO(
        Long id,
        Long orderId,
        String transactionId,
        Integer amount,
        String currency,
        PaymentStatus status,
        OffsetDateTime paidAt,
        OffsetDateTime createdAt,   
        String rawPayload
) {}
```
