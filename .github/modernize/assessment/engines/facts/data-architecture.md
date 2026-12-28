# Data Architecture & Persistence Layer

The application has one persisted domain entity, `Photo`, mapped with JPA/Hibernate to Oracle in its normal and Docker configurations and to H2 during tests. Image bytes and photo metadata share the same relational record.

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| photoalbum-java-app | Oracle | Default | Oracle JDBC `ojdbc8` 21.5.0.0 | Environment-overridable JDBC URL, username, and required password | None detected; Hibernate creates the schema |
| photoalbum-java-app | Oracle | `docker` | Oracle JDBC `ojdbc8` 21.5.0.0 | Compose supplies the Oracle service URL and credentials through environment variables | None detected; Hibernate creates the schema |
| photoalbum-java-app | H2 in-memory | `test` | H2 2.1.214 | In-memory test database | None detected; Hibernate creates and drops the schema |

Oracle schema initialization is managed through Hibernate `create`; no Flyway or Liquibase migrations were found. Docker Compose mounts SQL initialization scripts into the Oracle container. HikariCP is provided transitively by Spring Boot.

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| photoalbum-java-app | `PHOTOS` (`Photo`) | Spring Data JPA / Hibernate | None detected | Stores image BLOB and associated metadata |

## Entity Model

```mermaid
erDiagram
    Photo {
        string ID PK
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

`Photo` is the only JPA entity and has no entity relationships or foreign keys. Its identifier and upload timestamp are initialized in the no-argument constructor; upload logic populates the photo bytes and descriptive metadata.

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| photoalbum-java-app | `PhotoRepository` (`src/main/java/com/photoalbum/repository/PhotoRepository.java`) | `findAllOrderByUploadedAtDesc()` | Lists photos newest first |
| photoalbum-java-app | `PhotoRepository` | `findPhotosUploadedBefore(LocalDateTime uploadedAt)` | Loads older photos for navigation; uses a bound timestamp parameter |
| photoalbum-java-app | `PhotoRepository` | `findPhotosUploadedAfter(LocalDateTime uploadedAt)` | Loads newer photos for navigation; uses a bound timestamp parameter |
| photoalbum-java-app | `PhotoRepository` | `findPhotosByUploadMonth(String year, String month)` | Filters by upload month using Oracle `TO_CHAR` and bound parameters |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithPagination(int startRow, int endRow)` | Applies Oracle `ROWNUM` pagination with bound row values |
| photoalbum-java-app | `PhotoRepository` | `findPhotosWithStatistics()` | Returns file-size ranking and running-total query results |

The repository also inherits standard `JpaRepository` CRUD operations, including `findById`, `save`, and `delete`.

## Caching Strategy

No application cache, cache provider, cache annotations, Hibernate second-level cache, or cache TTL configuration was detected.

## Data Ownership Boundaries

The single application owns the `PHOTOS` table in one Oracle database; there are no service-to-service data exchanges or database-per-service boundaries. Controllers call the application service, which accesses the repository directly. The repository is the shared persistence boundary, with Spring Data handling ordinary CRUD operations and explicit native queries used for Oracle-specific listing and navigation behavior.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification (PII/PHI/PCI/None) | Controls in Place |
|---|---|---|---|
| `Photo` | `PhotoData`, `OriginalFileName` | Photo content may contain personal data; the filename can identify a person or subject | No application-level encryption, masking, or field-level access controls were identified. The deployment's database encryption settings are not established by this repository. |

No health-record or payment-card fields were identified in the entity model.
