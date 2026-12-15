# Configuration & Externalized Settings Inventory

Configuration comes from Maven, Spring property files, Docker Compose, container build settings, and environment variables. Database and administrator passwords are required external values rather than committed credentials; the repository contains only documented placeholders.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| Maven project | Build and dependency configuration | `pom.xml` | Java 8 target, Spring Boot 2.7.18 parent, dependency and plugin declarations |
| Spring default properties | Runtime configuration | `src/main/resources/application.properties` | Server, Oracle, JPA, upload, and logging settings |
| Docker profile properties | Runtime profile | `src/main/resources/application-docker.properties` | Oracle and logging overrides for Docker |
| Test properties | Test runtime configuration | `src/test/resources/application-test.properties` | H2 database and test-only admin credentials |
| Docker Compose | Container configuration | `docker-compose.yml` | Environment variables, Oracle health check, volume, network, startup dependency |
| Dockerfile | Container build and runtime | `Dockerfile` | Maven/Java build and Java runtime options |
| Environment template | Secret setup guidance | `.env.example` | Placeholder values only; actual `.env` is intended to be git-ignored |
| Oracle initialization | Database setup scripts | `oracle-init/` | Creates/verifies the application schema user |

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| No Maven profiles declared | N/A | Build uses the default Maven configuration | Spring Boot Maven plugin; Java 8 source/target |

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| Default | Spring Boot default when no profile is selected | `application.properties` | Oracle JDBC settings and application logging |
| docker | Compose sets `SPRING_PROFILES_ACTIVE=docker` | `application.properties`, `application-docker.properties` | Oracle container URL and Docker logging levels |
| test | Test configuration | `application-test.properties` | H2 in-memory DB, create/drop schema, test-only credentials |

## Properties Inventory

| Service | Property Key | Default / Value | Profiles | Source |
|---|---|---|---|---|
| photoalbum-java-app | `server.port` | `8080` | default, docker | Spring properties |
| photoalbum-java-app | `server.servlet.encoding.*` | UTF-8; enabled and forced | default, docker | Spring properties |
| photoalbum-java-app | `spring.datasource.url` | Environment placeholder with Oracle Compose fallback | default, docker | Spring properties / Compose |
| photoalbum-java-app | `spring.datasource.username` | Environment placeholder with `photoalbum` fallback | default, docker | Spring properties / Compose |
| photoalbum-java-app | `spring.datasource.password` | Required `${SPRING_DATASOURCE_PASSWORD}` | default, docker | Environment variable |
| photoalbum-java-app | `spring.datasource.url` | `jdbc:h2:mem:testdb` | test | `application-test.properties` |
| photoalbum-java-app | `spring.datasource.username` | `sa` | test | `application-test.properties` |
| photoalbum-java-app | `spring.datasource.password` | Empty test value | test | `application-test.properties` |
| photoalbum-java-app | `spring.datasource.driver-class-name` | `oracle.jdbc.OracleDriver`; H2 driver in tests | default, docker, test | Spring properties |
| photoalbum-java-app | `spring.jpa.database-platform` | Oracle dialect; H2 dialect in tests | default, docker, test | Spring properties |
| photoalbum-java-app | `spring.jpa.hibernate.ddl-auto` | `create`; `create-drop` in tests | default, docker, test | Spring properties |
| photoalbum-java-app | `spring.jpa.show-sql` | `true`; `false` in tests | default, docker, test | Spring properties |
| photoalbum-java-app | `spring.jpa.properties.hibernate.format_sql` | `true` | default, docker | Spring properties |
| photoalbum-java-app | `spring.servlet.multipart.max-file-size` | `10MB` | default, docker | Spring properties |
| photoalbum-java-app | `spring.servlet.multipart.max-request-size` | `50MB` | default, docker | Spring properties |
| photoalbum-java-app | `app.file-upload.max-file-size-bytes` | `10485760` | default, docker, test | Spring properties |
| photoalbum-java-app | `app.file-upload.allowed-mime-types` | JPEG, PNG, GIF, WebP | default, docker, test | Spring properties |
| photoalbum-java-app | `app.file-upload.max-files-per-upload` | `10` | default, docker, test | Spring properties; explicit controller enforcement was not identified |
| photoalbum-java-app | `app.file-upload.upload-path` | `target/test-uploads` | test | `application-test.properties`; no active consumer identified |
| photoalbum-java-app | `app.admin.username` | Environment value; Compose defaults to `admin` | docker | Compose environment |
| photoalbum-java-app | `app.admin.password` | Required environment value | docker | Compose environment |
| photoalbum-java-app | `logging.level.com.photoalbum` | `DEBUG` (default/test), `INFO` (docker) | default, docker, test | Spring properties |
| photoalbum-java-app | `logging.level.org.springframework.web` | `DEBUG` (default), `WARN` (docker) | default, docker | Spring properties |
| photoalbum-java-app | `logging.level.org.hibernate.SQL` | `DEBUG` | docker | `application-docker.properties` |

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| photoalbum-java-app | Dockerfile sets `-Xms256m -Xmx512m`; Java 8 | No container memory limit specified | One Compose service instance |
| oracle-db | Oracle container defaults | README asks for at least 4 GB available to Docker; no Compose memory limit | One Compose service instance |

## Startup Dependency Chain

1. `oracle-db` starts and runs `healthcheck.sh` every 30 seconds, with a 10-second timeout, 15 retries, and a 180-second start period.
2. `photoalbum-java-app` waits for `oracle-db` with Compose `depends_on: condition: service_healthy`.
3. The application serves on port 8080. No Spring Actuator/readiness endpoint was detected.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `ORACLE_PASSWORD` | Oracle administrator password | Required environment value; `.env.example` contains a placeholder |
| `APP_USER_PASSWORD` / `SPRING_DATASOURCE_PASSWORD` | Application database password | Required environment value; value not included in report |
| `APP_ADMIN_PASSWORD` / `app.admin.password` | Application HTTP Basic password | Required environment value; value not included in report |

### Secrets Provisioning Workflow

Operators copy `.env.example` to a local, git-ignored `.env` file and replace placeholders with strong values. Docker Compose injects the Oracle and application database passwords into the respective containers, and injects the admin credentials into the application container. No Key Vault, Vault, managed identity, or encrypted configuration integration was identified.

## Feature Flags

| Flag Name | Default | Controlled By |
|---|---|---|
| None detected | N/A | No feature-flag framework or conditional feature toggle was identified |

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| Java source/target | 8 | `pom.xml` |
| Spring Boot | 2.7.18 | Maven parent in `pom.xml` |
| Maven build container | 3.9.6 | Dockerfile |
| Build JDK | Eclipse Temurin 8 | Dockerfile |
| Runtime JRE | Eclipse Temurin 8 | Dockerfile |
| Oracle JDBC | 21.5.0.0 resolved | Maven dependency tree |
| Oracle container image | `gvenzl/oracle-free:latest` | Docker Compose |
| Bootstrap | 5.3.0 | Browser CDN reference |
