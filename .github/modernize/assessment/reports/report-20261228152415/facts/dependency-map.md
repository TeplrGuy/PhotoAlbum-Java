# Dependency Map

Photo Album declares 11 direct Maven dependencies and resolves 101 unique dependency coordinates across compile, runtime, and test scopes.

## Dependencies

```mermaid
flowchart LR
    App["Photo Album"]
    subgraph Web["Web Frameworks"]
        WebStarter["Spring Boot Web 2.7.18"]
        Thymeleaf["Thymeleaf Starter 2.7.18"]
        ThymeleafLib["Thymeleaf 3.0.15.RELEASE"]
    end
    subgraph DB["Database and ORM"]
        JPA["Spring Data JPA 2.7.18"]
        Hibernate["Hibernate 5.6.15.Final"]
        Oracle["Oracle JDBC 21.5.0.0"]
        Pool["HikariCP 4.0.3"]
    end
    subgraph Security["Security"]
        SecurityStarter["Spring Security Starter 2.7.18"]
        SpringSecurity["Spring Security 5.7.11"]
    end
    subgraph Logging["Logging"]
        SLF4J["SLF4J 1.7.36"]
        Logback["Logback 1.2.12"]
    end
    subgraph Utilities["Utilities and Serialization"]
        Jackson["Jackson 2.13.5"]
        CommonsIO["Commons IO 2.11.0"]
        Validation["Hibernate Validator 6.2.5.Final"]
        SnakeYAML["SnakeYAML 1.30"]
    end
    subgraph Tests["Test Dependencies"]
        TestStarter["Spring Boot Test Starter 2.7.18"]
        H2["H2 2.1.214"]
        JUnit["JUnit Jupiter 5.8.2"]
        Mockito["Mockito 4.5.1"]
    end
    BOM["Spring Boot Parent BOM 2.7.18"]

    App -->|"web"| Web
    App -->|"persistence"| DB
    App -->|"authentication"| Security
    App -->|"logging"| Logging
    App -->|"support libraries"| Utilities
    App -->|"tests"| Tests
    BOM -.->|"manages versions"| WebStarter
    BOM -.->|"manages versions"| JPA
    BOM -.->|"manages versions"| H2
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---:|---|---|
| Web Frameworks | 3 direct/transitive highlights | Spring Boot Web 2.7.18, Thymeleaf 3.0.15.RELEASE | MVC controllers and server-rendered views |
| Database and ORM | 4 highlights | Spring Data JPA 2.7.18, Hibernate 5.6.15.Final, Oracle JDBC 21.5.0.0, HikariCP 4.0.3 | Oracle is the runtime database; H2 is used for tests |
| Security | 2 highlights | Spring Security 5.7.11 | Protects selected state-changing routes |
| Logging | 2 highlights | SLF4J 1.7.36, Logback 1.2.12 | Spring Boot logging stack |
| Utilities and Serialization | 4 highlights | Jackson 2.13.5, Commons IO 2.11.0, Hibernate Validator 6.2.5.Final, SnakeYAML 1.30 | JSON, file utilities, validation, and YAML support |
| Test Dependencies | 26 resolved test-scope coordinates | Spring Boot Test, JUnit Jupiter, Mockito, H2 | Includes Spring test support, assertions, JSON/XML test helpers, and mocking |

### Version & Compatibility Risks

The project targets Java 8 and Spring Boot 2.7.18, with Spring Framework 5.3.31 and Spring Security 5.7.11. The dependency scan found 66 high/critical advisories among resolved dependencies; the full filtered findings and affected dependency coordinates are in `security-assessment.md`.

### Notable Observations

- The Spring Boot parent POM manages most versions; Commons IO is explicitly pinned at 2.11.0.
- Oracle JDBC is runtime-scoped, while H2 and the Spring Boot test starter are test-scoped.
- The runtime includes optional Spring Boot DevTools, and the dependency tree resolves 101 coordinates including transitive libraries.
- The CVE report includes only high and critical dependency advisories in the merged assessment.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| Spring Boot Test Starter | 2.7.18 | Spring application test support |
| JUnit Jupiter | 5.8.2 | JUnit 5 test engine and API |
| Mockito | 4.5.1 | Mocking support |
| AssertJ | 3.22.0 | Fluent assertions |
| H2 | 2.1.214 | In-memory relational database for test profile |
| Spring Test | 5.3.31 | Spring test context and MVC utilities |
| JsonPath and JSONAssert | 2.7.0 and 1.5.1 | JSON response assertions |

Total test-scope dependencies: 26 resolved coordinates.

The project has a JUnit 5/Spring Boot test setup and configures an H2 in-memory database for tests. The resolved test tree also includes Mockito, AssertJ, and Spring test libraries.
