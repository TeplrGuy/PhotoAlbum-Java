# Dependency Map

The Photo Album Spring Boot application declares 11 direct Maven dependencies (plus 1 build plugin), managed primarily through the `spring-boot-starter-parent` 2.7.18 BOM.

## Dependencies

```mermaid
flowchart LR
    App["Photo Album"]

    subgraph BOM["Parent BOM"]
        Parent["spring-boot-starter-parent 2.7.18"]
    end

    subgraph Web["Web Frameworks"]
        SpringWeb["spring-boot-starter-web 2.7.18"]
        Thymeleaf["spring-boot-starter-thymeleaf 2.7.18"]
    end

    subgraph DB["Database / ORM"]
        DataJPA["spring-boot-starter-data-jpa 2.7.18"]
        Ojdbc["ojdbc8 (Oracle JDBC, runtime)"]
    end

    subgraph Sec["Security"]
        SpringSecurity["spring-boot-starter-security 2.7.18"]
        Validation["spring-boot-starter-validation 2.7.18"]
    end

    subgraph Util["Utilities"]
        Json["spring-boot-starter-json 2.7.18"]
        CommonsIO["commons-io 2.11.0"]
        DevTools["spring-boot-devtools 2.7.18 (optional)"]
    end

    App -->|"web"| Web
    App -->|"persistence"| DB
    App -->|"security"| Sec
    App -->|"utilities"| Util
    Parent -.->|"manages versions"| Web
    Parent -.->|"manages versions"| DB
    Parent -.->|"manages versions"| Sec
    Parent -.->|"manages versions"| Util
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|----------|-------|----------------|-------|
| Web Frameworks | 2 | spring-boot-starter-web 2.7.18, spring-boot-starter-thymeleaf 2.7.18 | Server-rendered MVC with Thymeleaf templating |
| Database / ORM | 2 | spring-boot-starter-data-jpa 2.7.18, ojdbc8 (runtime) | Oracle JDBC driver version is BOM-managed; no explicit version pinned in pom.xml |
| Security | 2 | spring-boot-starter-security 2.7.18, spring-boot-starter-validation 2.7.18 | Protects state-changing endpoints; bean validation for form/DTO input |
| Utilities | 3 | spring-boot-starter-json 2.7.18, commons-io 2.11.0, spring-boot-devtools 2.7.18 | commons-io used for file/image handling; devtools is dev-only (optional) |
| Parent BOM | 1 | spring-boot-starter-parent 2.7.18 | Governs transitive versions for all unpinned starters |

### Version & Compatibility Risks

The project pins to **Spring Boot 2.7.18** (the final 2.7.x release, now end-of-life as of August 2023) and targets **Java 8**, both of which are outside active support windows. Spring Boot 2.7 upgrading to 3.x requires a Jakarta EE namespace migration (`javax.*` → `jakarta.*`) and a minimum Java 17 baseline. The Oracle `ojdbc8` driver (version resolved via BOM) is tied to Java 8 semantics; a move to Java 17+ should pair with `ojdbc11` or newer. `commons-io` 2.11.0 is reasonably current but should be reviewed against the latest 2.x release for CVE fixes.

### Notable Observations

- Nearly all dependencies rely on BOM-managed versions from `spring-boot-starter-parent`, so upgrading the parent version is the primary lever for bumping the whole dependency set.
- No explicit caching, messaging, or observability libraries are present — the application has a minimal, monolithic dependency footprint.
- `spring-boot-devtools` is marked `optional`, correctly scoping it out of production packaging, but confirm it is excluded from the final deployable artifact.
- The Oracle JDBC driver (`ojdbc8`) signals a hard dependency on Oracle Database, which is a key consideration for any cloud-database migration (e.g., to PostgreSQL or Azure SQL).

## Test Dependencies

| Framework | Version | Notes |
|-----------|---------|-------|
| spring-boot-starter-test | 2.7.18 (BOM-managed) | Bundles JUnit 5, Mockito, AssertJ, Hamcrest, and Spring Test |
| H2 Database | BOM-managed | In-memory database used for test-scope persistence, replacing Oracle at test time |

Total test-scope dependencies: 2

Test infrastructure is minimal but standard for Spring Boot: no dedicated integration-test or contract-testing library (e.g., Testcontainers) is present, so tests likely rely on H2 as an Oracle substitute rather than testing against a real Oracle instance.
