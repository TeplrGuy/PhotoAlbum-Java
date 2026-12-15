# API & Service Communication Contracts

The application exposes five HTTP routes for gallery, detail, photo retrieval, upload, and delete operations. Communication is synchronous HTTP from the browser into one application; no inter-service API calls or asynchronous messaging were found.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---:|---|---|
| photoalbum-java-app | 8080 | API Layer | Serves the gallery UI and photo upload, detail, image, and delete operations |
| oracle-db | 1521 | Infrastructure | Oracle database container used for photo metadata and BLOB storage |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| photoalbum-java-app / HomeController | GET | `/` | None | Thymeleaf gallery page |
| photoalbum-java-app / HomeController | POST | `/upload` | Multipart `files` list | JSON map with success, uploaded photo metadata, and upload errors |
| photoalbum-java-app / DetailController | GET | `/detail/{id}` | Path parameter `id` | Thymeleaf detail page or redirect to `/` |
| photoalbum-java-app / DetailController | POST | `/detail/{id}/delete` | Path parameter `id` | Redirect to `/` with a flash message |
| photoalbum-java-app / PhotoFileController | GET | `/photo/{id}` | Path parameter `id` | Photo bytes with the stored MIME type, or 404 |

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics |
|---|---|---|
| photoalbum-java-app | None detected | No custom metrics or Spring Boot Actuator endpoints detected |

## DTOs & Contracts

`UploadResult` is an internal service result used to represent upload success, the original filename, a photo ID, or an error. The upload controller builds its JSON response from maps rather than a dedicated response DTO. `Photo` is the service-level persisted entity returned as photo metadata; its BLOB is served separately by `/photo/{id}`. No OpenAPI/Swagger, protobuf, or GraphQL contracts were detected. Spring Boot's default Jackson configuration handles JSON serialization.

## Communication Patterns

Browser requests use synchronous HTTP to the Spring MVC application, which invokes `PhotoService` and then `PhotoRepository` directly. The repository uses Spring Data JPA and parameterized native queries. No REST clients, service discovery, gateway aggregation, message broker, retry policy, circuit breaker, or bulkhead was identified. Docker Compose starts the application after the Oracle health check succeeds; see `configuration-inventory.md` for startup details.

HTTP Basic authentication protects `POST /upload` and `POST /detail/{id}/delete`; read routes are public. Application-level TLS is not configured, so HTTPS termination must be provided outside this application if required.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| photoalbum-java-app | Spring MVC | Spring Data JPA / Hibernate | None | None | None detected | None detected | None detected |
| oracle-db | Oracle listener | Oracle database | None | None | Container health check | None | None detected |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Client as "Browser"
    participant Web as "Spring MVC"
    participant Security as "Security Filter"
    participant Service as "PhotoService"
    participant Repo as "PhotoRepository"
    participant DB as "Oracle Database"

    Client->>Security: POST /upload with multipart photo
    alt Authenticated
        Security->>Web: Forward upload request
        Web->>Service: uploadPhoto(file)
        Service->>Service: Check declared MIME and file size
        Service->>Service: Read image metadata within pixel limit
        Service->>Repo: save(Photo metadata and BLOB)
        Repo->>DB: Persist photo
        DB-->>Repo: Saved photo
        Repo-->>Service: Photo with ID
        Service-->>Web: UploadResult
        Web-->>Client: JSON upload result
    else Unauthenticated
        Security-->>Client: 401 authentication challenge
    end
```
