# Architecture Diagram

Photo Album is a single Spring Boot web application with a browser interface and Oracle-backed photo storage. The diagrams show the application layers and the principal in-process component relationships.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
    end
    subgraph App["Application Layer - Spring Boot 2.7.18"]
        Web["Spring MVC Controllers"]
        Templates["Thymeleaf UI"]
        Security["HTTP Basic Security Filter"]
        Service["Photo Service"]
        Repository["Spring Data JPA Repository"]
    end
    subgraph Data["Data Layer"]
        Oracle[("Oracle Database")]
        H2[("H2 In-memory Test Database")]
    end
    subgraph External["External Resources"]
        CDN["Bootstrap CDN"]
    end

    Browser -->|"HTTP page and upload requests"| Web
    Web -->|"renders gallery and detail pages"| Templates
    Security -.->|"protects upload and delete POST requests"| Web
    Web -->|"photo operations"| Service
    Service -->|"CRUD and ordered queries"| Repository
    Repository -->|"JPA persistence"| Oracle
    Repository -.->|"test profile only"| H2
    Browser -->|"loads Bootstrap assets"| CDN
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | Spring MVC and Thymeleaf | Spring Boot 2.7.18 | Server-rendered gallery, details, and upload endpoints |
| Business | Java | 8 | Photo upload, retrieval, navigation, and deletion logic |
| Persistence | Spring Data JPA and Hibernate | Boot-managed | Repository abstraction and ORM persistence |
| Database | Oracle Database | Configured by deployment | Stores photo metadata and BLOB content |
| Test persistence | H2 | Boot-managed | In-memory database for test profile |
| Browser assets | Bootstrap and vanilla JavaScript | Bootstrap 5.3.0 CDN | Responsive layout and upload interactions |

### Data Storage & External Services

The application stores photo metadata and the original image bytes in an Oracle database through JPA. H2 is configured only for tests. The browser retrieves Bootstrap assets from jsDelivr; no other external application APIs, caches, or message brokers were identified.

### Key Architectural Decisions

- The application is a single deployable service using MVC, a service layer, and a Spring Data repository.
- Photo content is stored as Oracle BLOB data; generated filenames and relative paths are retained for compatibility rather than used as filesystem paths.
- HTTP Basic authentication is configured for state-changing upload and delete requests; browsing and photo reads are public.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        Home["HomeController"]
        Detail["DetailController"]
        PhotoFile["PhotoFileController"]
        Views["Thymeleaf Views"]
    end
    subgraph Business["Business Logic"]
        PhotoSvc["PhotoService"]
        PhotoSvcImpl["PhotoServiceImpl"]
    end
    subgraph DataAccess["Data Access"]
        PhotoRepo["PhotoRepository"]
        PhotoEntity["Photo Entity"]
    end
    subgraph Infrastructure["Infrastructure"]
        Filter["Spring Security Filter Chain"]
        OracleDb[("Oracle Database")]
    end

    Home -->|"gallery and upload operations"| PhotoSvc
    Detail -->|"detail, navigation, delete"| PhotoSvc
    PhotoFile -->|"retrieve photo bytes"| PhotoSvc
    PhotoSvc -->|"implemented by"| PhotoSvcImpl
    PhotoSvcImpl -->|"queries and persistence"| PhotoRepo
    PhotoRepo -->|"maps"| PhotoEntity
    PhotoRepo -->|"JPA SQL"| OracleDb
    Home -->|"returns gallery view"| Views
    Detail -->|"returns detail view"| Views
    Filter -.->|"authorizes POST operations"| Home
    Filter -.->|"authorizes delete operation"| Detail
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| HomeController | Presentation | Spring MVC controller | Displays the gallery and handles multi-file upload requests |
| DetailController | Presentation | Spring MVC controller | Displays one photo, provides previous/next navigation, and handles deletion |
| PhotoFileController | Presentation | Spring MVC controller | Returns stored photo bytes and their saved content type |
| PhotoService / PhotoServiceImpl | Business Logic | Service interface and implementation | Coordinates photo validation, image metadata extraction, persistence, retrieval, and deletion |
| PhotoRepository | Data Access | Spring Data JPA repository | Persists photos and runs ordered and parameterized native queries |
| Photo | Data Access | JPA entity | Represents photo metadata and BLOB data |
| SecurityConfig | Infrastructure | Spring Security configuration | Configures HTTP Basic authentication for state-changing endpoints |
