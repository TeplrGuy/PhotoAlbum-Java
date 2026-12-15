# Dependency Map

Photo Album is a Maven application with 9 declared non-test dependencies and 2 declared test dependencies. Spring Boot parent 2.7.18 manages versions for the Spring ecosystem and many transitive libraries.

## Dependencies

```mermaid
flowchart LR
    App["Photo Album 1.0.0"]
    Parent["Spring Boot parent 2.7.18"]
    subgraph Web["Web Frameworks"]
        WebStarter["Spring Boot Web 2.7.18"]
        Thymeleaf["Spring Boot Thymeleaf 2.7.18"]
    end
    subgraph Persistence["Database and ORM"]
        Jpa["Spring Boot Data JPA 2.7.18"]
        Oracle["Oracle JDBC ojdbc8 21.5.0.0"]
    end
    subgraph Security["Security"]
        SecurityStarter["Spring Boot Security 2.7.18"]
    end
    subgraph Utilities["Utilities and Validation"]
        Validation["Spring Boot Validation 2.7.18"]
        Json["Spring Boot JSON 2.7.18"]
        CommonsIo["Commons IO 2.11.0"]
        Devtools["Spring Boot DevTools 2.7.18 optional"]
    end

    App -->|"web interface"| Web
    App -->|"persistence"| Persistence
    App -->|"access control"| Security
    App -->|"support libraries"| Utilities
    Parent -.->|"manages Spring versions"| WebStarter
    Parent -.->|"manages persistence versions"| Jpa
    Parent -.->|"manages security versions"| SecurityStarter
```

### Dependency Summary

| Category | Count | Key Libraries | Notes |
|---|---:|---|---|
| Web Frameworks | 2 | Spring Boot Web, Spring Boot Thymeleaf | MVC and server-rendered templates |
| Database / ORM | 2 | Spring Boot Data JPA, Oracle JDBC | Oracle is the configured runtime database |
| Security | 1 | Spring Boot Security | HTTP Basic authentication |
| Utilities | 4 | Validation, JSON, Commons IO, DevTools | DevTools is optional; Commons IO is explicitly versioned |

### Version & Compatibility Risks

Spring Boot 2.7.18 and its managed Spring Framework 5.3 line are older framework generations. The AppCAT assessment flags the Spring Boot/Spring Framework versions and Java 8 for upgrade consideration. The Oracle JDBC driver is Boot-managed; Commons IO is declared directly at 2.11.0.

### Notable Observations

- Spring Boot parent 2.7.18 supplies dependency management for the Spring starters and many transitive artifacts.
- Oracle JDBC is runtime-scoped; H2 is used only in tests.
- No messaging, distributed cache, or separate observability client libraries are declared.
- Advisory checks were attempted against the GitHub Advisory API, but the requests returned HTTP 401; see the security assessment for the resulting coverage limitation.

## Test Dependencies

| Framework | Version | Notes |
|---|---|---|
| Spring Boot Starter Test | 2.7.18 | Declared test-scoped starter; brings JUnit Jupiter, Mockito, AssertJ, Hamcrest, Spring Test, and related libraries |
| H2 Database | 2.1.214 | Declared test-scoped in-memory database |
| JUnit Jupiter | 5.8.2 | Resolved through the test starter |
| Mockito | 4.5.1 | Resolved through the test starter |

Total test-scope dependencies: 23 resolved dependency-tree entries.

The project has a Spring Boot test starter and an H2 database but no separate contract-test or Testcontainers dependency was detected.
