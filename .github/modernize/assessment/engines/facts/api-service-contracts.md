# API & Service Communication Contracts

The application exposes four HTTP routes for gallery access, image upload, photo detail, and deletion. Requests are handled synchronously in one application process; no inter-service API, asynchronous broker, or API gateway was identified.

## Service Catalog

| Service | Port | Category | Purpose |
|---|---:|---|---|
| photoalbum-java-app | 8080 | API Layer | Serves HTML pages, JSON upload responses, and photo bytes |
| oracle-db | 1521 | Infrastructure | Stores photo metadata and image BLOBs; third-party container image |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| photoalbum-java-app | GET | `/` | None | Thymeleaf gallery page; photos are loaded through `PhotoService` |
| photoalbum-java-app | POST | `/upload` | Multipart `files` list | JSON map with success, uploaded photo summaries, and failed uploads; 400 when no files are supplied |
| photoalbum-java-app | GET | `/detail/{id}` | Path parameter `id` | Thymeleaf detail page or redirect to `/` when unavailable |
| photoalbum-java-app | POST | `/detail/{id}/delete` | Path parameter `id` | Redirect to `/` with success or error flash message |
| photoalbum-java-app | GET | `/photo/{id}` | Path parameter `id` | Photo bytes as a `Resource`; 404 when missing and 500 on an unexpected error |

## Management & Observability Endpoints

| Service | Endpoint | Custom Metrics |
|---|---|---|
| photoalbum-java-app | None identified | No custom metrics or Spring Boot Actuator endpoints found |

## DTOs & Contracts

`Photo` is the domain entity used as the model for gallery and detail pages; it is not an immutable API DTO. `UploadResult` is a mutable service result carrying per-file success/error information and the resulting photo identifier. The upload controller assembles response maps rather than using a dedicated response DTO. Jackson is present through Spring Boot's JSON starter. No OpenAPI, protobuf, or GraphQL contract files were found.

## Communication Patterns

HTTP calls from the browser are synchronous. Controllers call `PhotoService`, which uses the injected Spring Data repository to perform database operations; the repository uses JPA/Hibernate and the Oracle JDBC driver. There are no REST clients, message queues, service discovery components, resilience libraries, gateway aggregation, retries, or circuit breakers.

The application uses HTTP Basic authentication for `POST /upload` and `POST /detail/{id}/delete`; gallery, detail, and image-read routes are public. CSRF is disabled in the security configuration. No application TLS/HTTPS configuration was found, so transport encryption depends on deployment infrastructure and is not established by this repository.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| photoalbum-java-app | Spring MVC | Spring Data JPA / Hibernate | None | None | Not detected | None detected | None detected |
| oracle-db | Oracle Database | JDBC server | None | None | Container health check only | N/A | None detected |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Browser as "Web Browser"
    participant Security as "Spring Security"
    participant Home as "HomeController"
    participant Service as "PhotoService"
    participant Repository as "PhotoRepository"
    participant Database as "Oracle Database"

    Browser->>Security: POST /upload with multipart files
    Security->>Home: Authenticated request
    loop Each uploaded file
        Home->>Service: uploadPhoto(file)
        Service->>Service: Check size, MIME, and image dimensions
        Service->>Repository: Save Photo metadata and bytes
        Repository->>Database: Insert photo row and BLOB
        Database-->>Repository: Persisted photo
        Repository-->>Service: Saved Photo
        Service-->>Home: UploadResult
        Home->>Service: getPhotoById(photoId)
        Service->>Repository: Find photo
        Repository->>Database: Select photo metadata
        Database-->>Repository: Photo record
        Repository-->>Service: Photo
        Service-->>Home: Photo summary data
    end
    Home-->>Browser: 200 JSON upload summary
```
