# Configuration & Externalized Settings Inventory

The application has default, Docker, and test property files, with database and admin credentials supplied as environment variables. Maven settings and runtime deployment inputs are primarily defined in `pom.xml`, Docker Compose, and the Dockerfile.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| Spring default properties | Runtime properties | `src/main/resources/application.properties` | Default port, Oracle connection, JPA, upload limits, and logging |
| Docker profile properties | Runtime properties | `src/main/resources/application-docker.properties` | Docker overrides for database and logging; several upload properties are duplicated |
| Test properties | Runtime properties | `src/test/resources/application-test.properties` | H2 in-memory database and test upload settings |
| Compose service environment | Deployment configuration | `docker-compose.yml` | Activates `docker` profile and injects Oracle and admin credentials |
| Environment template | Secret setup template | `.env.example` | Placeholder values only; copied to ignored `.env` for local Compose usage |
| Oracle initialization | Database initialization | `oracle-init/` | SQL and shell scripts initialize the Oracle application user |
| Maven project settings | Build configuration | `pom.xml` | Spring Boot parent, Java version, dependencies, and plugin |
| Container build | Build/runtime configuration | `Dockerfile` | Maven builder, Java 8 runtime image, JVM heap values, and port |

No external configuration server or secret-store integration was found.

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| Maven default | No explicit Maven profile declared | Builds the executable Spring Boot JAR | Spring Boot Maven plugin; Java source/target 8 |
| Docker build | Dockerfile build stages | Packages application into a Java 8 runtime image | Maven 3.9.6 with Eclipse Temurin 8 builder; Temurin 8 JRE |

No Maven `<profiles>` blocks or profile-specific build dependency sets were identified.

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Default | Spring default when no profile is selected | `application.properties` | Oracle defaults; port 8080; DEBUG application and web logging |
| `docker` | `SPRING_PROFILES_ACTIVE=docker` in Compose | `application.properties`, `application-docker.properties` | Oracle container URL and credentials; INFO application logging; WARN web logging |
| `test` | `@ActiveProfiles("test")` in `PhotoAlbumApplicationTests` | `application.properties`, `application-test.properties` | H2 in-memory database; test schema lifecycle; test-only admin account |

Profiles are not combined explicitly in the checked-in runtime configuration.

## Properties Inventory

### Default and Docker application settings

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `server.port` | `8080` | Default, Docker | Application property files |
| `server.servlet.encoding.charset` | `UTF-8` | Default, Docker | Application property files |
| `server.servlet.encoding.enabled` | `true` | Default, Docker | Application property files |
| `server.servlet.encoding.force` | `true` | Default, Docker | Application property files |
| `spring.datasource.url` | Oracle URL; overridable by `SPRING_DATASOURCE_URL` | Default, Docker | Application properties and Compose |
| `spring.datasource.username` | `photoalbum`; overridable by `SPRING_DATASOURCE_USERNAME` | Default, Docker | Application properties and Compose |
| `spring.datasource.password` | Required `SPRING_DATASOURCE_PASSWORD` | Default, Docker | Environment variable |
| `spring.datasource.driver-class-name` | `oracle.jdbc.OracleDriver` | Default, Docker | Application property files |
| `spring.jpa.database-platform` | `org.hibernate.dialect.OracleDialect` | Default, Docker | Application property files |
| `spring.jpa.hibernate.ddl-auto` | `create` | Default, Docker | Application property files |
| `spring.jpa.show-sql` | `true` | Default, Docker | Application property files |
| `spring.jpa.properties.hibernate.format_sql` | `true` | Default, Docker | Application property files |
| `spring.servlet.multipart.max-file-size` | `10MB` | Default, Docker | Application property files |
| `spring.servlet.multipart.max-request-size` | `50MB` | Default, Docker | Application property files |
| `app.file-upload.max-file-size-bytes` | `10485760` | Default, Docker, Test | Application/test properties |
| `app.file-upload.allowed-mime-types` | `image/jpeg,image/png,image/gif,image/webp` | Default, Docker, Test | Application/test properties |
| `app.file-upload.max-files-per-upload` | `10` | Default, Docker, Test | Application/test properties; no enforcement found in upload controller |
| `logging.level.com.photoalbum` | `DEBUG` default; `INFO` Docker; `DEBUG` test | Default, Docker, Test | Application/test properties |
| `logging.level.org.springframework.web` | `DEBUG` default; `WARN` Docker | Default, Docker | Application property files |
| `logging.level.org.hibernate.SQL` | `DEBUG` in Docker | Docker | Docker property file |
| `app.admin.username` | Compose default `admin` | Docker | Environment variable with Compose fallback |
| `app.admin.password` | Required `APP_ADMIN_PASSWORD` | Docker | Environment variable |

The Docker properties file repeats the file-upload limits. See `data-architecture.md` for the database behavior and persistence model.

### Test settings

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `spring.datasource.url` | `jdbc:h2:mem:testdb` | Test | `application-test.properties` |
| `spring.datasource.driver-class-name` | `org.h2.Driver` | Test | `application-test.properties` |
| `spring.datasource.username` | `sa` | Test | `application-test.properties` |
| `spring.datasource.password` | Empty test value | Test | `application-test.properties` |
| `spring.jpa.database-platform` | `org.hibernate.dialect.H2Dialect` | Test | `application-test.properties` |
| `spring.jpa.hibernate.ddl-auto` | `create-drop` | Test | `application-test.properties` |
| `spring.jpa.show-sql` | `false` | Test | `application-test.properties` |
| `app.file-upload.upload-path` | `target/test-uploads` | Test | `application-test.properties` |

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| photoalbum-java-app | `-Xms256m -Xmx512m` via `JAVA_OPTS` in `Dockerfile` | JVM heap capped at 512 MB; container memory limit not specified | Compose defines one application container; no scaling policy specified |
| oracle-db | Oracle container defaults | No explicit memory limit in Compose | Compose defines one database container |

The application exposes port 8080; Oracle exposes 1521. No CPU reservations or cloud scaling configuration were found.

## Startup Dependency Chain

1. `oracle-db` starts, runs its health check, and may initialize the application user from the mounted `oracle-init/` scripts.
2. `photoalbum-java-app` waits for `oracle-db` to be healthy through Compose `depends_on`, then starts with the `docker` Spring profile.
3. Compose configures the app to restart on failure; no separate readiness endpoint or application health probe is configured.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `ORACLE_PASSWORD` | Oracle administrator password | `.env` environment; required by Compose; not committed |
| `APP_USER_PASSWORD` / `SPRING_DATASOURCE_PASSWORD` | Application database password | `.env` and Compose environment; value not included |
| `APP_ADMIN_PASSWORD` | Application admin password | `.env` and Compose environment; value not included |

### Secrets Provisioning Workflow

For local Compose runs, the operator copies `.env.example` to `.env` and replaces placeholder strings with unique secrets. Compose passes Oracle and application credentials as environment variables to the database and application containers. The checked-in template documents that `.env` must remain ignored. No managed identity, Key Vault, Vault, or cloud secret binding is configured in the repository.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| None detected | N/A | No feature-flag framework or conditional feature property was found |

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| Java source/target | 8 | `pom.xml` |
| Spring Boot | 2.7.18 | Maven parent in `pom.xml` |
| Spring Framework | 5.3.31 | Resolved dependency tree |
| Spring Security | 5.7.11 | Resolved dependency tree |
| Hibernate ORM | 5.6.15.Final | Resolved dependency tree |
| Oracle JDBC | 21.5.0.0 | Resolved dependency tree |
| Maven builder | 3.9.6 | `Dockerfile` builder image |
| Runtime image | Eclipse Temurin 8 JRE | `Dockerfile` |
