# API & Service Communication Contracts

The application exposes a small surface of 5 server-rendered/REST endpoints through 3 Spring MVC controllers, with no inter-service communication (single-module monolith).

## Service Catalog

| Service | Port | Category | Purpose |
|---|---|---|---|
| photoalbum-java-app (Spring Boot, `photo-album` module) | 8080 | Business / API Layer (monolith) | Serves the photo gallery UI, handles photo upload/delete, and streams photo BLOBs from Oracle |
| oracle-db (`gvenzl/oracle-free:latest`) | 1521 | Infrastructure (third-party container) | Oracle Database Free 23ai instance backing the `photos` table; not a source-built service |

## API Endpoints Inventory

| Service | Method | Path | Request Type | Response Type |
|---|---|---|---|---|
| photoalbum-java-app (HomeController) | GET | `/` | none | HTML view `index` (Model: `List<Photo>`, timestamp) |
| photoalbum-java-app (HomeController) | POST | `/upload` | `multipart/form-data` — `List<MultipartFile> files` | `ResponseEntity<Map<String,Object>>` JSON — `success`, `uploadedPhotos[]`, `failedUploads[]` |
| photoalbum-java-app (DetailController) | GET | `/detail/{id}` | Path param `id` (String/UUID) | HTML view `detail` (Model: `Photo`, `previousPhotoId`, `nextPhotoId`) or redirect to `/` |
| photoalbum-java-app (DetailController) | POST | `/detail/{id}/delete` | Path param `id` | Redirect to `/` with flash attribute (`successMessage`/`errorMessage`) |
| photoalbum-java-app (PhotoFileController) | GET | `/photo/{id}` | Path param `id` | `ResponseEntity<Resource>` — raw image bytes with `Content-Type` set from stored MIME type, or 404/500 |

No API versioning scheme is present (no URL/header/query version). Endpoints are not grouped under a `/api` prefix; this is a traditional server-rendered MVC app with one JSON endpoint (`/upload`) and one binary-streaming endpoint (`/photo/{id}`).

## Management & Observability Endpoints

None found. Spring Boot Actuator is not included as a dependency in `pom.xml`, so there are no `/actuator/*` health, info, or metrics endpoints. No Micrometer `@Timed` annotations or custom metrics registrations were found. The application relies solely on SLF4J logging (`logging.level.com.photoalbum=DEBUG`) for observability.

## DTOs & Contracts

- `Photo` (`com.photoalbum.model.Photo`) — JPA entity used directly as both the persistence model and the view/response model (served to Thymeleaf templates and partially mapped into the `/upload` JSON response). Mutable (JavaBean getters/setters). See `data-architecture.md` for full field/column mapping.
- `UploadResult` (`com.photoalbum.model.UploadResult`) — internal service-to-controller result object (not directly serialized); mutable JavaBean with a `failure(fileName, errorMessage)` static factory. `HomeController` unpacks it into an ad-hoc `Map<String,Object>` before returning JSON, rather than exposing `UploadResult` itself as the wire format.
- No dedicated gateway-level aggregation DTOs exist — this is a single service with no composition across backends.
- No OpenAPI/Swagger specification, `.proto`, or GraphQL schema files were found.
- Serialization uses the default Spring Boot Jackson `ObjectMapper` (via `spring-boot-starter-json`); no custom serializers or Jackson annotations were found on `Photo` or `UploadResult`.

## Communication Patterns

- **Synchronous only**: All communication is classic HTTP request/response handled by Spring MVC controllers calling `PhotoService` directly (in-process method calls, no network hop). There is no outbound HTTP client, gRPC, or RPC call to any other service.
- **Asynchronous / messaging**: None. No message broker (Kafka, RabbitMQ, Azure Service Bus, SQS) or event-driven pattern is present.
- **Resilience patterns**: None. No circuit breaker (Resilience4j/Polly), retry policy, or bulkhead configuration was found. `PhotoFileController` and `DetailController` catch generic `Exception` and return HTTP 404/500 or redirect, but this is plain error handling, not a resilience library.
- **Service discovery**: Not applicable — single application service; the only other component is the `oracle-db` container, addressed by a hardcoded hostname (`oracle-db`) via `SPRING_DATASOURCE_URL`, not a discovery registry.
- **API gateway / aggregation**: None — there is only one deployable service, so there is no gateway or multi-service response composition.
- **Client-side load balancing**: None.
- **Startup dependency chain**: `docker-compose.yml` makes `photoalbum-java-app` wait on `oracle-db: condition: service_healthy` before starting, so the app (and therefore all its endpoints) is unavailable until the Oracle health check passes. Full probe/wait details are in `configuration-inventory.md`.
- **Security posture**: Spring Security (`SecurityConfig`) enforces stateless HTTP Basic authentication only on the two state-changing routes — `POST /upload` and `POST /detail/{id}/delete` — using an in-memory admin user (`app.admin.username`/`app.admin.password`). All other endpoints (`GET /`, `GET /detail/{id}`, `GET /photo/{id}`) are `permitAll()` and publicly accessible without authentication. CSRF protection is explicitly disabled (justified in code comments by the stateless Basic-auth model). No TLS/HTTPS is configured at the application layer (`server.port=8080` plain HTTP); TLS termination, if any, would need to be handled externally.

## Service Technology Matrix

| Service | Web | Data Access | Discovery | Gateway | Actuator | Cache | Metrics |
|---|---|---|---|---|---|---|---|
| photoalbum-java-app | Spring MVC (Thymeleaf + REST) | Spring Data JPA (Hibernate, Oracle dialect) | None | None | None | None | None |

## Service Communication Sequence

```mermaid
sequenceDiagram
    participant Client
    participant Home as "HomeController"
    participant Detail as "DetailController"
    participant PhotoFile as "PhotoFileController"
    participant Svc as "PhotoServiceImpl"
    participant DB as "Oracle DB"

    Client->>Home: GET /
    Home->>Svc: getAllPhotos()
    Svc->>DB: SELECT * FROM photos ORDER BY uploaded_at DESC
    DB-->>Svc: List of Photo rows
    Svc-->>Home: List Photo
    Home-->>Client: 200 HTML (index view)

    Client->>Home: POST /upload (multipart files) [requires Basic auth]
    alt Authenticated
        Home->>Svc: uploadPhoto(file) per file
        Svc->>DB: INSERT INTO photos (BLOB photo_data, metadata)
        DB-->>Svc: Persisted Photo
        Svc-->>Home: UploadResult(success, photoId)
        Home-->>Client: 200 JSON uploadedPhotos / failedUploads
    else Unauthenticated
        Home-->>Client: 401 Unauthorized
    end

    Client->>Detail: GET /detail/{id}
    Detail->>Svc: getPhotoById(id)
    Svc->>DB: SELECT * FROM photos WHERE id = ?
    DB-->>Svc: Photo or empty
    alt Photo found
        Detail->>Svc: getPreviousPhoto(photo) / getNextPhoto(photo)
        Svc->>DB: SELECT neighbor rows by uploaded_at
        DB-->>Svc: Previous/Next Photo
        Detail-->>Client: 200 HTML (detail view)
    else Not found
        Detail-->>Client: 302 Redirect to /
    end

    Client->>PhotoFile: GET /photo/{id}
    PhotoFile->>Svc: getPhotoById(id)
    Svc->>DB: SELECT photo_data BLOB WHERE id = ?
    DB-->>Svc: Photo with bytes
    alt Data present
        PhotoFile-->>Client: 200 binary image (Content-Type from mimeType)
    else Missing or error
        PhotoFile-->>Client: 404 / 500
    end
```
