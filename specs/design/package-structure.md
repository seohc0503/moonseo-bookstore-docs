# 7. Package Structure

[Package Structure (작게 보기)](https://www.notion.so/Package-Structure-2e0493f7aa4e8002add6cc652baac251?pvs=21)

```java
src/main/java/com/moonseo

├─ BootApplication.java                      // @SpringBootApplication (앱 엔트리)
│
├─ config                                    // 전역 설정
│  ├─ WebConfig.java                         // CORS, 메시지 컨버터, Locale
│  ├─ SecurityConfig.java                    // Spring Security: JWT 필터 체인, /api/admin/** 권한
│  ├─ SwaggerConfig.java                     // OpenAPI/Swagger (선택)
│  ├─ JacksonConfig.java                     // OffsetDateTime / LocalDate 직렬화 규칙
│  ├─ MapperConfig.java                      // MapStruct 설정
│  ├─ PersistenceConfig.java                 // JPA(EntityManager, TxManager)
│  └─ properties/
│     ├─ JwtProperties.java                  // JWT 시크릿/만료 설정
│     └─ PayProperties.java                  // KakaoPay 등 PG 설정 (@ConfigurationProperties)
│
├─ common                                    // 공통 유틸 / 예외 / 응답
│  ├─ exception/                             // 예외 · 에러코드
│  │  ├─ BusinessException.java
│  │  ├─ ErrorCode.java                      // 도메인별 에러코드 표준화
│  │  └─ GlobalExceptionHandler.java         // @ControllerAdvice 통합 에러 응답
│  │
│  ├─ pagination/                            // 페이지네이션 공통 모델
│  │  ├─ PageMeta.java
│  │  └─ PageRequestResolver.java
│  │
│  ├─ validator/                             // 입력값 검증기
│  │  └─ PhoneNumberValidator.java
│  │
│  └─ util/                                  // 공통 유틸
│     ├─ MoneyUtils.java
│     ├─ DateTimeUtils.java
│     └─ StringUtils.java
│
├─ security                                  // 인증 / 인가 / 감사
│  ├─ annotation/
│  │  ├─ guard/
│  │  │  └─ RequireRole.java                 // 관리자/권한 가드 (사전 인가)
│  │  └─ log/
│  │     └─ AdminActionLog.java              // 관리자 액션 감사 로그 (사후 기록)
│  │
│  ├─ aspect/
│  │  ├─ GuardAspect.java                    // @RequireRole 처리
│  │  └─ AdminLogAspect.java                 // @AdminActionLog 처리
│  │
│  ├─ jwt/
│  │  ├─ JwtProvider.java                    // JWT 발급 / 검증
│  │  ├─ JwtAuthenticationFilter.java        // 요청 인증 필터
│  │  └─ JwtAuthenticationEntryPoint.java    // 401 / 403 응답 처리
│  │
│  └─ AuthUser.java                          // 인증 주체(Principal)
│
├─ enums                                     // 상태 / 코드 정의 (ERD lookup과 1:1)
│  ├─ UserStatusCode.java                    // { ACTIVE, WITHDRAWN }
│  ├─ BookStatusCode.java                    // { ON_SALE, OUT_OF_STOCK, HIDDEN }
│  ├─ OrderStatusCode.java                   // { PLACED, PAID, CANCELED }
│  ├─ ShipmentStatusCode.java                // { READY, SHIPPED, DELIVERED, RETURNED }
│  ├─ ShipmentCarrierCode.java               // { CJ, LOGEN, POST, HANJIN }
│  ├─ PaymentStatus.java                     // { READY, SUCCESS, FAILED, CANCELED }
│  ├─ RefundStatus.java                      // { REQUESTED, PROCESSING, COMPLETED, FAILED }
│  ├─ InventoryReasonCode.java               // { ORDER, VOID, RETURN, MANUAL }
│  ├─ InquiryStatusCode.java                 // { PENDING, ANSWERED }
│  ├─ ExtSource.java                         // { GOOGLE_BOOKS, NAVER_BOOKS }
│  ├─ FileOwnerType.java                     // { NOTICE, INQUIRY, REVIEW }
│  └─ AdminAction.java                       // { CREATE, UPDATE, DELETE, APPROVE }
│
├─ dto                                        // API 계약(record) — 유저/관리자 명확 분리
│  ├─ admin/
│  │  └─ PaymentAdminDTO.java                 // 관리자 전용: rawPayload 포함
│  │
│  ├─ user/                                   // 회원 / 주소 / 소셜
│  │  ├─ UserSummaryDTO.java
│  │  ├─ UserDetailDTO.java
│  │  ├─ UserCreateDTO.java
│  │  ├─ UserUpdateDTO.java
│  │  ├─ ChangePasswordDTO.java
│  │  ├─ UserAddressDTO.java
│  │  ├─ UserAddressCreateDTO.java            // boolean isDefaultShipping
│  │  └─ UserAddressUpdateDTO.java            // Boolean isDefaultShipping (tri-state)
│  │
│  ├─ book/                                   // 도서 / 카테고리 / 리뷰 / 위시리스트
│  │  ├─ CategoryDTO.java
│  │  ├─ CategoryCreateDTO.java
│  │  ├─ CategoryUpdateDTO.java
│  │  ├─ BookDTO.java
│  │  ├─ BookCreateDTO.java
│  │  ├─ BookUpdateDTO.java
│  │  ├─ ReviewDTO.java
│  │  ├─ ReviewCreateDTO.java
│  │  ├─ ReviewUpdateDTO.java
│  │  ├─ WishlistItemDTO.java
│  │  └─ WishlistAddDTO.java
│  │
│  ├─ cart/                                    // 장바구니
│  │  ├─ CartDTO.java
│  │  ├─ CartItemDTO.java
│  │  ├─ CartAddItemDTO.java
│  │  ├─ CartUpdateItemDTO.java
│  │  └─ CartRemoveItemDTO.java
│  │
│  ├─ order/                                    // 주문
│  │  ├─ OrderItemDTO.java
│  │  ├─ OrderSummaryDTO.java
│  │  ├─ OrderDetailDTO.java                    // PaymentDTO, ShipmentDTO, List<RefundDTO> 포함
│  │  ├─ OrderCreateDTO.java
│  │  └─ OrderCreateItemDTO.java
│  │
│  ├─ pay/                                      // 결제 / 환불
│  │  ├─ PaymentDTO.java
│  │  ├─ PaymentApproveDTO.java
│  │  ├─ RefundDTO.java
│  │  ├─ RefundCreateDTO.java
│  │  ├─ RefundItemDTO.java
│  │  └─ RefundItemCreateDTO.java
│  │
│  ├─ ship/                                      // 배송
│  │  ├─ ShipmentDTO.java
│  │  ├─ ShipmentCreateDTO.java
│  │  └─ ShipmentUpdateDTO.java
│  │
│  ├─ cs/                                        // 고객센터 / 공지 / FAQ
│  │  ├─ InquiryDTO.java
│  │  ├─ InquiryCreateDTO.java
│  │  ├─ InquiryAnswerDTO.java
│  │  ├─ InquiryAnswerCreateDTO.java
│  │  ├─ NoticeDTO.java
│  │  ├─ NoticeCreateDTO.java
│  │  ├─ NoticeUpdateDTO.java
│  │  ├─ FAQDTO.java
│  │  ├─ FAQCreateDTO.java
│  │  └─ FAQUpdateDTO.java
│  │
│  ├─ inventory/
│  │  └─ InventoryLedgerDTO.java
│  │
│  ├─ file/
│  │  ├─ FileDTO.java
│  │  └─ FileUploadDTO.java
│  │
│  ├─ auth/
│  │  ├─ RefreshTokenRecordDTO.java
│  │  └─ TokenPairDTO.java
│  │
│  ├─ adminlog/
│  │  └─ AdminLogDTO.java
│  │
│  └─ stats/
│     └─ SalesStatDTO.java
│
├─ mapper                                         // DTO ↔ Domain 매핑 (MapStruct)
│  ├─ UserMapper.java
│  ├─ BookMapper.java
│  ├─ OrderMapper.java
│  └─ PaymentMapper.java
│
├─ api                                            // REST Controller (입출력 DTO)
│  ├─ auth/
│  │  └─ AuthController.java
│  │
│  ├─ users/
│  │  ├─ UserController.java
│  │  ├─ AddressController.java
│  │  └─ SocialController.java
│  │
│  ├─ books/
│  │  ├─ BookController.java
│  │  ├─ CategoryController.java
│  │  ├─ ReviewController.java
│  │  └─ WishlistController.java
│  │
│  ├─ cart/
│  │  └─ CartController.java
│  │
│  ├─ orders/
│  │  ├─ OrderCommandController.java
│  │  └─ OrderQueryController.java
│  │
│  ├─ payment/
│  │  ├─ PaymentController.java
│  │  ├─ RefundController.java
│  │  └─ webhook/
│  │     └─ KakaoWebhookController.java            // POST /api/webhooks/kakao
│  │
│  ├─ shipping/
│  │  └─ ShipmentController.java
│  │
│  ├─ cs/
│  │  ├─ InquiryController.java
│  │  ├─ NoticeController.java
│  │  └─ FAQController.java
│  │
│  └─ file/
│     └─ FileController.java
│
├─ application                                     // 유스케이스 / 트랜잭션 경계 (service)
│  ├─ user/
│  ├─ book/
│  ├─ cart/
│  ├─ order/
│  ├─ payment/
│  │  └─ webhook/
│  ├─ ship/
│  ├─ cs/
│  └─ file/
│
├─ domain                                          // 도메인 모델(규칙) + Repository Port
│  ├─ user/
│  ├─ book/
│  ├─ cart/
│  ├─ order/
│  ├─ payment/
│  ├─ ship/
│  ├─ inventory/
│  ├─ cs/
│  └─ file/
│
└─ infra                                           // 어댑터 (JPA / 외부 연동 구현)
   │  └─ jpa/
   │     ├─ entity/
   │     └─ repository/                             
   │
   └─ external/
      ├─ kakao/
      ├─ books/
      ├─ storage/
      └─ mail/

```

```java
src/main/resources

├─ application.yml
├─ application-local.yml
├─ application-dev.yml
├─ application-prod.yml
└─ db/migration/                // Flyway (resources/db/migration)
   ├─ V1__init.sql
   ├─ V2__seed_lookups.sql
   ├─ V3__seed_demo_data.sql
   └─ V4__extra_indexes.sql
```

```java
src/test/java/com/moonseo

├─ domain/        // 도메인 단위 테스트
├─ application/   // 유스케이스 테스트
├─ api/           // @WebMvcTest
└─ infra/         // JPA + Testcontainers(MySQL)
```

```java
src/test/resources

├─ application-test.yml
└─ fixtures/
   ├─ kakao/
   ├─ books/
   └─ sql/
```