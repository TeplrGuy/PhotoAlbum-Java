# Architecture Diagram

Photo Album is a server-rendered web application for uploading, browsing, and managing photos. Its application tier stores photo metadata and image bytes in a relational database.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["Client Layer"]
        Browser["Web Browser"]
    end
    subgraph App["Application Layer - Spring Boot 2.7.18"]
        Security["Spring Security Filter"]
        Controllers["Spring MVC Controllers"]
        Templates["Thymeleaf Views"]
        Service["Photo Service"]
        Repository["Spring Data JPA Repository"]
    end
    subgraph Data["Data Layer"]
        Oracle[("Oracle Database")]
    end

    Browser -->|"HTTP requests"| Security
    Security -->|"authorized requests"| Controllers
    Controllers -->|"photo operations"| Service
    Service -->|"CRUD and queries"| Repository
    Repository -->|"JPA and SQL"| Oracle
    Controllers -->|"render views"| Templates
    Templates -->|"HTML response"| Browser
    Controllers -->|"JSON upload response"| Browser
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Presentation | Spring MVC and Thymeleaf | Spring Boot 2.7.18; Thymeleaf 3.0.15 | Server-rendered gallery, details, and upload endpoint |
| Security | Spring Security | 5.7.11 | HTTP Basic authentication for upload and deletion |
| Business | Spring services | Spring Boot 2.7.18 | Photo upload, retrieval, and deletion logic |
| Persistence | Spring Data JPA and Hibernate | 2.7.18 and 5.6.15.Final | Repository abstraction and ORM mapping |
| Database | Oracle Database | Free image in Compose; driver 21.5.0.0 | Stores photo metadata and image BLOBs |
| Runtime | Java | 8 | Application runtime and compilation target |

### Data Storage & External Services

Oracle is the sole application data store. The `Photo` entity contains both metadata and the image bytes, which are persisted as a BLOB; the application does not use a separate object-storage service, cache, or message broker.

### Key Architectural Decisions

- Uses a layered controller, service, and repository structure in a single deployable application.
- Photo content is stored in the relational database rather than on the application filesystem.
- Uses Thymeleaf for HTML pages and returns a JSON result for multipart uploads.

## Component Relationships

```mermaid
flowchart LR
    subgraph Presentation["Presentation"]
        Home["HomeController"]
        Detail["DetailController"]
        PhotoFile["PhotoFileController"]
        Views["Thymeleaf Templates"]
        Filter["Spring Security Filter"]
    end
    subgraph Business["Business Logic"]
        PhotoService["PhotoServiceImpl"]
    end
    subgraph DataAccess["Data Access"]
        PhotoRepository["PhotoRepository"]
        PhotoEntity["Photo Entity"]
    end
    subgraph Infrastructure["Infrastructure"]
        OracleDB[("Oracle Database")]
    end

    Filter -.->|"protects write routes"| Home
    Filter -.->|"protects write routes"| Detail
    Home -->|"gallery and upload operations"| PhotoService
    Detail -->|"detail and deletion operations"| PhotoService
    PhotoFile -->|"loads image bytes"| PhotoService
    Home -->|"renders gallery"| Views
    Detail -->|"renders details"| Views
    PhotoService -->|"queries and persists"| PhotoRepository
    PhotoRepository -->|"maps"| PhotoEntity
    PhotoRepository -->|"database operations"| OracleDB
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| HomeController | Presentation | Spring MVC controller | Displays the gallery and handles multipart uploads |
| DetailController | Presentation | Spring MVC controller | Displays photo details, navigation, and deletion |
| PhotoFileController | Presentation | Spring MVC controller | Serves stored photo bytes |
| Thymeleaf Templates | Presentation | View layer | Renders gallery and photo details |
| SecurityConfig | Presentation | Security configuration | Requires HTTP Basic authentication for upload and delete requests |
| PhotoServiceImpl | Business Logic | Spring service | Validates upload limits and coordinates photo operations |
| PhotoRepository | Data Access | Spring Data JPA repository | Performs photo queries and persistence |
| Photo | Data Access | JPA entity | Represents the stored photo and its metadata |
| Oracle Database | Infrastructure | Relational database | Persists photo records and image BLOB data |
