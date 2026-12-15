# Configuration & Externalized Settings Inventory

This is a single-module Spring Boot application with three property files (default/docker/test), environment-variable-driven secrets via a `.env` file consumed by Docker Compose, and no external config server, feature-flag framework, or secrets vault.

## Configuration Sources

| Source | Type | Path/Location | Notes |
|---|---|---|---|
| `application.properties` | Spring Boot properties | `src/main/resources/application.properties` | Default profile; local/dev datasource, JPA, file-upload, and logging settings |
| `application-docker.properties` | Spring Boot properties | `src/main/resources/application-docker.properties` | Activated via `SPRING_PROFILES_ACTIVE=docker`; used by the containerized app in `docker-compose.yml` |
| `application-test.properties` | Spring Boot properties | `src/test/resources/application-test.properties` | Activated for tests; uses H2 in-memory DB |
| `docker-compose.yml` | Container orchestration | repo root | Defines `oracle-db` and `photoalbum-java-app` services, environment variable injection, health checks |
| `Dockerfile` | Container build | repo root | Multi-stage Maven/JRE build; sets `JAVA_OPTS` |
| `.env.example` | Env var template | repo root | Template for local `.env` (git-ignored); documents required secrets |
| `oracle-init/*.sql`, `oracle-init/create-user.sh` | DB init scripts | `oracle-init/` | Run by Oracle container entrypoint to create schema user and verify setup |
| `pom.xml` | Maven build descriptor | repo root | Single module, no Maven profiles defined |

No Spring Cloud Config, Azure App Configuration, HashiCorp Vault, AWS AppConfig/Secrets Manager, or Consul KV integration was found.

## Build Profiles

| Profile | Activation | Purpose | Key Dependencies/Plugins |
|---|---|---|---|
| (none defined) | N/A | `pom.xml` contains a single build configuration with no `<profiles>` section | `spring-boot-maven-plugin` (packaging/repackage) is the only build plugin |

> Note: Maven compiler is fixed to Java 8 (`java.version=1.8`) via `<properties>`, not via profile switching. There is no `dev`/`cloud`/`buildDocker` profile pattern.

## Runtime Profiles

| Profile | Activation Method | Config Files | Key Overrides |
|---|---|---|---|
| default | No `spring.profiles.active` set (local run) | `application.properties` | Datasource defaults to `jdbc:oracle:thin:@oracle-db:1521/FREEPDB1`; `logging.level.com.photoalbum=DEBUG`; `spring.jpa.show-sql=true` |
| `docker` | `SPRING_PROFILES_ACTIVE=docker` env var set in `docker-compose.yml` for `photoalbum-java-app` | `application-docker.properties` | Same datasource URL pattern via env vars; logging reduced to `INFO`/`WARN` for app/web, `DEBUG` for Hibernate SQL; file-upload validation settings unchanged |
| `test` | Implicit Spring Boot test profile (`application-test.properties` under `src/test/resources`) | `application-test.properties` | Switches to H2 in-memory DB (`jdbc:h2:mem:testdb`), `ddl-auto=create-drop`, disables SQL logging, overrides `app.file-upload.upload-path=target/test-uploads` |

No multiple simultaneous profile composition (e.g., `profile1,profile2`) was found; only one profile is active at a time.

## Properties Inventory

### `application.properties` (default)

| Property Key | Default | Profiles | Source |
|---|---|---|---|
| `server.port` | `8080` | default, docker | static |
| `server.servlet.encoding.charset` | `UTF-8` | default, docker | static |
| `server.servlet.encoding.enabled` | `true` | default, docker | static |
| `server.servlet.encoding.force` | `true` | default, docker | static |
| `spring.datasource.url` | `jdbc:oracle:thin:@oracle-db:1521/FREEPDB1` | default, docker | `${SPRING_DATASOURCE_URL:...}` env var placeholder |
| `spring.datasource.username` | `photoalbum` | default, docker | `${SPRING_DATASOURCE_USERNAME:...}` env var placeholder |
| `spring.datasource.password` | *(required, no default)* | default, docker | `${SPRING_DATASOURCE_PASSWORD}` env var — **required**, app fails to start if unset |
| `spring.datasource.driver-class-name` | `oracle.jdbc.OracleDriver` | default, docker | static |
| `spring.jpa.database-platform` | `org.hibernate.dialect.OracleDialect` | default, docker (H2Dialect in test) | static |
| `spring.jpa.hibernate.ddl-auto` | `create` | default, docker (`create-drop` in test) | static |
| `spring.jpa.show-sql` | `true` | default, docker (`false` in test) | static |
| `spring.jpa.properties.hibernate.format_sql` | `true` | default, docker | static |
| `spring.servlet.multipart.max-file-size` | `10MB` | default, docker | static |
| `spring.servlet.multipart.max-request-size` | `50MB` | default, docker | static |
| `app.file-upload.max-file-size-bytes` | `10485760` (10MB) | default, docker, test | static (long) |
| `app.file-upload.allowed-mime-types` | `image/jpeg,image/png,image/gif,image/webp` | default, docker, test | static (CSV → String[]) |
| `app.file-upload.max-files-per-upload` | `10` | default, docker, test | static (int) |
| `app.file-upload.upload-path` | *(unset in default/docker)* | test only (`target/test-uploads`) | static |
| `logging.level.com.photoalbum` | `DEBUG` | default (`INFO` in docker) | static |
| `logging.level.org.springframework.web` | `DEBUG` | default (`WARN` in docker) | static |
| `logging.level.org.hibernate.SQL` | *(unset in default)* | `DEBUG` in docker only | static |
| `app.admin.username` | `admin` | test | `@Value("${app.admin.username:admin}")` in `SecurityConfig` |
| `app.admin.password` | *(required, no default)* | test, docker (`APP_ADMIN_PASSWORD` env) | `@Value("${app.admin.password}")` — **required**, used to construct in-memory admin principal for protected endpoints |

Total distinct property keys discovered: ~24 (below the 100-property grouping threshold; full enumeration shown above).

## Startup Parameters & Resource Requirements

| Service | JVM/Runtime Options | Memory | Instance Count |
|---|---|---|---|
| `photoalbum-java-app` | `JAVA_OPTS="-Xmx512m -Xms256m"` (set in `Dockerfile`, applied via `ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar app.jar"]`) | No explicit `mem_limit`/`resources` block in `docker-compose.yml` (host-constrained only) | 1 (single service entry, no `deploy.replicas`) |
| `oracle-db` | N/A (vendor image `gvenzl/oracle-free:latest`) | No explicit memory limit set | 1 |

No Kubernetes manifests, CPU limits, or scaling/replica configuration were found in the repository.

## Startup Dependency Chain

1. `oracle-db` starts first.
2. `oracle-db` healthcheck (`healthcheck.sh` via `CMD-SHELL`, `interval: 30s`, `timeout: 10s`, `retries: 15`, `start_period: 180s`) must report healthy.
3. `photoalbum-java-app` waits via Docker Compose `depends_on: oracle-db: condition: service_healthy` before starting.
4. On container start, `oracle-init/*.sql` and `create-user.sh` run through the Oracle image's `/container-entrypoint-initdb.d` mechanism to provision the `photoalbum` schema user before the app's first connection attempt.
5. `photoalbum-java-app` has `restart: on-failure`, providing a retry mechanism if the app fails to connect/start (e.g., before Oracle is fully ready beyond the healthcheck window).

No Spring Cloud Config retry, custom actuator health-based startup gating, or `dockerize`-style TCP wait script was found; readiness is governed entirely by the Compose healthcheck/`depends_on` condition.

## Secrets & Sensitive Configuration

| Secret Reference | Type | Storage (masked) |
|---|---|---|
| `ORACLE_PASSWORD` | Oracle SYS/SYSTEM admin password | `.env` file (git-ignored), required, no default — `${ORACLE_PASSWORD:?...}` |
| `APP_USER_PASSWORD` | Oracle app schema user password | `.env` file (git-ignored), required, no default — `${APP_USER_PASSWORD:?...}` |
| `SPRING_DATASOURCE_PASSWORD` | Spring datasource password | Injected into container from `APP_USER_PASSWORD`; referenced in properties as `${SPRING_DATASOURCE_PASSWORD}` — [MASKED] |
| `APP_ADMIN_PASSWORD` | Admin basic-auth password for state-changing endpoints | `.env` file (git-ignored), required, no default — `${APP_ADMIN_PASSWORD:?...}`; bound to `app.admin.password` |
| `APP_USER` / `APP_ADMIN_USERNAME` | Usernames (not secret) | `.env` file, defaulted (`photoalbum`, `admin`) |

No Jasypt/DPAPI/sealed-secrets encryption, Key Vault, or Vault integration is present — secrets are plain environment variables sourced from a local, git-ignored `.env` file.

### Secrets Provisioning Workflow

- **Secret source**: Developer-managed local `.env` file, copied from `.env.example` and populated manually; not committed to source control (git-ignored).
- **Identity/access model**: None — no managed identity, service principal, or RBAC; access control is purely file-system based on the developer/host machine.
- **Provisioning sequence**: `docker compose up` reads `.env` → Compose substitutes `ORACLE_PASSWORD`/`APP_USER_PASSWORD` into the `oracle-db` service environment → Oracle container's init scripts (`oracle-init/create-user.sh`, `01-create-user.sql`) create the schema user with that password → Compose substitutes `APP_USER_PASSWORD` (as `SPRING_DATASOURCE_PASSWORD`) and `APP_ADMIN_PASSWORD` into the `photoalbum-java-app` service environment → Spring Boot resolves these into `spring.datasource.password` and `app.admin.password` at startup.
- **Which services need which secrets**: `oracle-db` needs `ORACLE_PASSWORD` and `APP_USER_PASSWORD`; `photoalbum-java-app` needs `SPRING_DATASOURCE_PASSWORD` (derived from `APP_USER_PASSWORD`) for DB connectivity and `APP_ADMIN_PASSWORD` for securing upload/delete endpoints.

## Feature Flags

No feature flag framework (LaunchDarkly, Unleash, Spring Feature Flags, .NET FeatureManagement), `@ConditionalOnProperty`/`@ConditionalOnExpression` conditional beans, or A/B testing/gradual rollout configuration was found in the codebase.

## Framework & Runtime Versions

| Component | Version | Source |
|---|---|---|
| Spring Boot (parent) | `2.7.18` | `pom.xml` `<parent>` |
| Java (language/compiler) | `1.8` (source/target `8`) | `pom.xml` `<properties>` |
| Oracle JDBC driver | `ojdbc8` (version managed by Spring Boot parent BOM) | `pom.xml` dependency |
| H2 Database | version managed by Spring Boot parent BOM (test scope) | `pom.xml` dependency |
| Commons IO | `2.11.0` | `pom.xml` dependency |
| Maven build image | `maven:3.9.6-eclipse-temurin-8` | `Dockerfile` (build stage) |
| JRE runtime image | `eclipse-temurin:8-jre` | `Dockerfile` (runtime stage) |
| Oracle Database image | `gvenzl/oracle-free:latest` | `docker-compose.yml` |
| Maven | `3.9.6` (bundled in build image) | `Dockerfile` |

> Note: Some configuration sources or properties could not be fully identified where values are injected purely at runtime via Docker/host environment variables without a visible default in the repository.
