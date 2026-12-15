# Data Architecture & Persistence Layer

The data model has one persisted photo entity backed by Oracle in normal and Docker runtime configurations, with H2 used by tests. Spring Data JPA and Hibernate provide repository-based persistence; no cache or migration framework was detected.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| photoalbum-java-app | Oracle | Default | Oracle JDBC | JDBC URL supplied by `SPRING_DATASOURCE_URL`, with a Compose service default | None detected; Hibernate creates the schema |
| photoalbum-java-app | Oracle | docker | Oracle JDBC | Compose supplies the Oracle service JDBC URL and credentials | None detected; Hibernate creates the schema |
| Tests | H2 in-memory | test | H2 | `jdbc:h2:mem:testdb` | None; schema is created and dropped for tests |

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| photoalbum-java-app | PHOTOS | Hibernate / Spring Data JPA | None detected | Stores image metadata and BLOB data in Oracle |

## Entity Model

```mermaid
erDiagram
    Photo {
        string Id PK
        string OriginalFileName
        bytes PhotoData
        string StoredFileName
        string FilePath
        long FileSize
        string MimeType
        datetime UploadedAt
        int Width
        int Height
    }
```

`Photo` is defined in `src/main/java/com/photoalbum/model/Photo.java`. It maps to the `photos` table and contains a UUID identifier, user-supplied filename and MIME metadata, file-size and dimension metadata, upload timestamp, and image bytes. No entity relationships were detected. `PhotoServiceImpl` applies transaction boundaries at service level and marks read operations as read-only.

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| photoalbum-java-app | `PhotoRepository` (`src/main/java/com/photoalbum/repository/PhotoRepository.java`) | `findAllOrderByUploadedAtDesc()` | Retrieves gallery photos newest first |
| photoalbum-java-app | `PhotoRepository` | `findPhotosUploadedBefore(LocalDateTime)` | Finds older photos for navigation; timestamp is a bound parameter |
| photoalbum-java-app | `PhotoRepository` | `findPhotosUploadedAfter(LocalDateTime)` | Finds newer photos for navigation; timestamp is a bound parameter |
| photoalbum-java-app | `PhotoRepository` | `findPhotosByUploadMonth(String, String)` | Filters uploads by year and month using bound parameters |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithPagination(int, int)` | Applies Oracle ROWNUM pagination using bound parameters |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithStatistics()` | Returns file-size and upload-order analytical statistics |

## Caching Strategy

No application cache, cache provider, or cache annotations were detected. The photo endpoint sends no-cache response headers to prevent browser caching of image responses.

## Data Ownership Boundaries

The application is the only service accessing its photo data. It writes and reads the `PHOTOS` table through its repository; no separate services or direct cross-service database access patterns were found. There is no separate database-per-service or CQRS arrangement.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification (PII/PHI/PCI/None) | Controls in Place |
|---|---|---|---|
| Photo | `originalFileName` and photo bytes can contain identifying or sensitive user content | Potential PII; actual uploaded content is user-dependent | No field-level encryption or masking is visible in application code; database encryption-at-rest configuration is not specified |
