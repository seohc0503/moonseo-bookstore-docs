# 3. 기술 스택

### Backend

- **Language**: Java 17
- **Framework**: Spring Boot 3.x
- **Build**: Gradle (Wrapper)

### Data

- **DB**: MySQL 8.4 LTS (Docker)
- **ORM**: Spring Data JPA (Hibernate)
- **Migration**: Flyway

### Security

- **Security**: Spring Security
- **Token**: JWT (Access/Refresh) + Refresh Token Rotation
- **Social Login**: OAuth2 Login (Google)

### API / Docs

- **API**: REST(JSON)
- **Docs**: OpenAPI/Swagger (springdoc-openapi)

### Testing / Tooling

- **Test**: JUnit 5 / Spring Boot Test / MockMvc
- **Load Test**: k6
- **Dev Tools**: IntelliJ / Docker
- **CI**: GitHub Actions

### Integrations

- **Payment(PG)**: KakaoPay API (Sandbox) + Webhook
- **Catalog Import**: Google Books API