# Architecture Diagram

Photo Album is a monolithic Spring Boot 2.7 web application that lets users upload, browse, and delete photos, storing image binaries as BLOBs in an Oracle database.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
    end
    subgraph App["Application Layer - Spring Boot 2.7 (Java 8)"]
        Web["Spring MVC Controllers + Thymeleaf Views"]
        Security["Spring Security (HTTP Basic, stateless)"]
        Service["PhotoService (business logic)"]
    end
    subgraph Data["Data Layer"]
        JPA["Spring Data JPA Repository"]
        DB[("Oracle Database Free 23ai")]
    end

    Browser -->|"HTTP requests / file upload"| Web
    Web --> Security -->|"authorized state changes"| Service
    Service -->|"CRUD + native Oracle queries"| JPA
    JPA -->|"SQL / BLOB storage"| DB
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | Spring MVC + Thymeleaf | Spring Boot 2.7.18 | Server-rendered gallery, detail, and upload UI |
| Security | Spring Security | Spring Boot 2.7.18 | Stateless HTTP Basic auth guarding upload/delete endpoints |
| Business Logic | Spring Service beans | Spring Boot 2.7.18 | Photo validation, image dimension checks, orchestration |
| Data Access | Spring Data JPA / Hibernate | Spring Boot 2.7.18 | Entity mapping and native Oracle SQL queries |
| Database | Oracle Database Free | 23ai (via `gvenzl/oracle-free`) | Stores photo metadata and BLOB image data |
| Runtime | Java | 1.8 | Application runtime (Maven build) |

### Data Storage & External Services

The application uses a single Oracle Database (23ai Free edition, run via Docker Compose) as its only external dependency. Photo binary data is stored directly as a `BLOB` column (`photo_data`) alongside metadata (filename, size, MIME type, dimensions, upload timestamp) in the `PHOTOS` table — there is no separate object storage, cache, or message broker. The JDBC connection uses the Oracle thin driver (`ojdbc8`), and credentials are injected via environment variables rather than hard-coded.

### Key Architectural Decisions

- Photos are persisted as database BLOBs rather than on the filesystem, so the database is the sole source of truth for both metadata and binary content (`PhotoFileController` streams BLOB bytes directly as the HTTP response body).
- Data access relies on Oracle-specific native SQL (`ROWNUM` pagination, `TO_CHAR` date functions, analytic `RANK()`/`SUM() OVER`) in `PhotoRepository`, tightly coupling the app to Oracle syntax.
- Security is intentionally minimal and stateless: public read-only browsing is allowed for everyone, while only the upload and delete endpoints require HTTP Basic authentication against an in-memory admin user (CSRF disabled since there is no session).

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        HomeCtrl["HomeController"]
        DetailCtrl["DetailController"]
        FileCtrl["PhotoFileController"]
    end
    subgraph Business["Business Logic"]
        PhotoSvcIface["PhotoService (interface)"]
        PhotoSvcImpl["PhotoServiceImpl"]
        MathUtil["MathUtil"]
    end
    subgraph DataAccess["Data Access"]
        PhotoRepo["PhotoRepository"]
        PhotoEntity["Photo (JPA Entity)"]
        UploadResult["UploadResult (DTO)"]
    end
    subgraph Infra["Infrastructure"]
        SecurityConfig["SecurityConfig"]
    end

    HomeCtrl -->|"list / upload photos"| PhotoSvcIface
    DetailCtrl -->|"get / navigate / delete"| PhotoSvcIface
    FileCtrl -->|"get photo BLOB"| PhotoSvcIface
    PhotoSvcIface -.->|"implemented by"| PhotoSvcImpl
    PhotoSvcImpl -->|"validates size using"| MathUtil
    PhotoSvcImpl -->|"CRUD + native queries"| PhotoRepo
    PhotoRepo -->|"maps rows to"| PhotoEntity
    PhotoSvcImpl -->|"returns"| UploadResult
    SecurityConfig -.->|"secures POST /upload, /detail/*/delete"| HomeCtrl
    SecurityConfig -.->|"secures POST /upload, /detail/*/delete"| DetailCtrl
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| HomeController | Presentation | MVC Controller | Renders gallery page, handles multi-file photo upload |
| DetailController | Presentation | MVC Controller | Displays single photo with prev/next navigation, handles delete |
| PhotoFileController | Presentation | REST-style Controller | Streams raw photo BLOB bytes with content-type headers |
| PhotoService | Business Logic | Service Interface | Defines photo CRUD and navigation contract |
| PhotoServiceImpl | Business Logic | Service Implementation | Validates uploads, extracts image dimensions safely, delegates persistence |
| MathUtil | Business Logic | Utility | Helper math/validation routines used during upload processing |
| PhotoRepository | Data Access | Spring Data JPA Repository | Native Oracle SQL queries for listing, navigation, pagination, stats |
| Photo | Data Access | JPA Entity | Maps to `PHOTOS` table, holds metadata and BLOB image data |
| UploadResult | Data Access | DTO | Carries upload success/failure status and photo ID back to controllers |
| SecurityConfig | Infrastructure | Security Configuration | Defines stateless HTTP Basic auth and endpoint authorization rules |
