# Tech Stack

# Backend

- **Language**: Java 17
- **Framework**: Spring Boot 3.5.11
- **Build**: Gradle Wrapper

### Data / Persistence

- **DB**: MySQL 8.4
- **Driver**: MySQL Connector/J
- **ORM**: Spring Data JPA (Hibernate)
- **Migration**: Flyway
- **Runtime Policy**: OSIV OFF, `ddl-auto=validate`

### Security / Auth

- **Security**: Spring Security
- **Token**: JWT Access / Refresh (JJWT 0.12.5)
- **OAuth2 Login**: Google only

### API / Docs

- **API Style**: REST(JSON)
- **Web**: Spring MVC
- **Validation**: Bean Validation
- **Docs**: springdoc-openapi WebMVC UI 2.8.15
- **Swagger UI**: enabled

### Testing / Development

- **Test**: JUnit 5, Spring Boot Test
- **Dev Productivity**: Spring Boot DevTools, Lombok
- **Local DB Runtime**: Docker Compose 기반 MySQL 컨테이너

### Runtime Configuration

- **Config Files**: `application.yml`, `application-local.yml`
- **Profile Split**: 기본 설정 + local override
- **Secret Injection**: JWT secret, Google OAuth2 client 정보는 환경변수로 주입
- **Logging**
    - `root = INFO`
    - `com.moonseo = INFO`
    - `org.springframework.security = INFO`
    - `org.springframework.security.oauth2 = INFO`
    - `org.springframework.web.servlet.mvc.method.annotation.ExceptionHandlerExceptionResolver = ERROR`
    - `org.flywaydb.core = INFO`
    - `org.hibernate.SQL = INFO`
- **Monitoring (planned at S28)**
    - Spring Boot Actuator
    - Micrometer (Actuator 기본 metrics)
    - 최소 확인 endpoint: `/actuator/health`, `/actuator/info`, `/actuator/metrics`
    - `/api/health`는 public 유지, `/actuator/**`는 public으로 열지 않음
    - 관측 플랫폼 / 대시보드 / 알림 / APM / tracing 은 current line 범위 밖
- **Docs Configuration**
    - `springdoc.api-docs.enabled=true`
    - `springdoc.swagger-ui.enabled=true`
    - `springdoc.swagger-ui.persistAuthorization=true`
