# Data Architecture & Persistence Layer

The application persists a single JPA entity (`Photo`) via Spring Data JPA/Hibernate, storing photo binary data as a BLOB column in an Oracle database (H2 in-memory for tests).

## Database Configuration

| Service/Module | DB Type | Profile | Driver | Connection | Migration Tool |
|---|---|---|---|---|---|
| photo-album (monolith) | Oracle Database (FREE/XE, Oracle 23ai image) | default (`application.properties`) | `com.oracle.database.jdbc:ojdbc8` (`oracle.jdbc.OracleDriver`) | `jdbc:oracle:thin:@oracle-db:1521/FREEPDB1`, credentials via `SPRING_DATASOURCE_USERNAME`/`SPRING_DATASOURCE_PASSWORD` env vars | None (Hibernate auto-DDL; see below) |
| photo-album (monolith) | Oracle Database | `docker` (`application-docker.properties`) | `ojdbc8` | Same JDBC URL, injected via docker-compose `.env` | None (Hibernate auto-DDL) |
| photo-album (monolith) | H2 (in-memory) | `test` (`application-test.properties`) | `org.h2.Driver` | `jdbc:h2:mem:testdb`, user `sa` | None (Hibernate auto-DDL) |

- **Schema management**: No Flyway/Liquibase. Hibernate manages schema automatically; schema is authoritative only through JPA entity annotations, not SQL scripts. `oracle-init/*.sql` scripts only bootstrap the database user/grants at container startup (least-privilege schema grants), they do not define the `photos` table.
- **Seed data**: None found (no `data.sql`/`import.sql`).
- For raw property key/value details (ddl-auto mode, pool settings, logging levels), see `configuration-inventory.md`.

## Data Ownership per Service

| Service | Tables Owned | ORM Framework | Caching | Notes |
|---|---|---|---|---|
| photo-album (single Spring Boot monolith) | `PHOTOS` | Hibernate / Spring Data JPA (`JpaRepository`) | None | Single bounded context; no service decomposition. Binary photo content stored in-row as a `BLOB` column rather than on a file system or object store. |

## Entity Model

```mermaid
erDiagram
    Photo {
        string Id PK "UUID string, length 36"
        string OriginalFileName "original upload filename"
        bytes PhotoData "BLOB, binary image content"
        string StoredFileName "generated UUID + extension"
        string FilePath "compatibility field, unused for storage"
        decimal FileSize "NUMBER(19,0), bytes"
        string MimeType "e.g. image/jpeg"
        date UploadedAt "indexed, default SYSTIMESTAMP"
        int Width "pixels, nullable"
        int Height "pixels, nullable"
    }
```

> Note: `Photo` is a single, self-contained entity with no relationships to other entities; no foreign keys or associations exist in the model.

- Source: `src\main\java\com\photoalbum\model\Photo.java`.
- Index: `idx_photos_uploaded_at` on `uploaded_at` supports ordering/navigation queries.
- Transaction management: class-level `@Transactional` on `PhotoServiceImpl` (`src\main\java\com\photoalbum\service\impl\PhotoServiceImpl.java`), with `@Transactional(readOnly = true)` overrides on read methods (`getAllPhotos`, `getPhotoById`, `getPreviousPhoto`, `getNextPhoto`).
- No bidirectional relationships exist (single-entity model).

## Key Repository Methods

| Service | Repository | Notable Methods | Purpose |
|---|---|---|---|
| photo-album | `PhotoRepository` (`src\main\java\com\photoalbum\repository\PhotoRepository.java`), extends `JpaRepository<Photo, String>` | `findAllOrderByUploadedAtDesc()` | Native query returning all photos newest-first |
| photo-album | `PhotoRepository` | `findPhotosUploadedBefore(LocalDateTime uploadedAt)` | Oracle `ROWNUM`-based native query, used for "previous photo" navigation |
| photo-album | `PhotoRepository` | `findPhotosUploadedAfter(LocalDateTime uploadedAt)` | Native query for "next photo" navigation |
| photo-album | `PhotoRepository` | `findPhotosByUploadMonth(String year, String month)` | Oracle `TO_CHAR` date-part native query |
| photo-album | `PhotoRepository` | `findPhotosWithPagination(int startRow, int endRow)` | Oracle `ROWNUM`-based manual pagination (nested subquery) |
| photo-album | `PhotoRepository` | `findPhotosWithStatistics()` | Oracle analytical functions (`RANK() OVER`, `SUM() OVER`) returning `Object[]` with ranking/running totals |

All custom queries are Oracle-specific native SQL (`ROWNUM`, `TO_CHAR`, analytic `OVER` windows), which is a migration/portability consideration if the database engine changes.

## Caching Strategy

No caching layer is present. No `@Cacheable`/`@CacheEvict` annotations, no cache provider (Redis, EhCache, Caffeine), and no `CacheManager` configuration were found. Every photo read (list, detail, navigation, file-serving) hits the Oracle database directly, including BLOB retrieval for binary image bytes.

## Data Ownership Boundaries

The application is a single deployable monolith with a single, isolated Oracle schema (`photoalbum` user/schema, least-privilege grants in `oracle-init\01-create-user.sql`). There are no other services or databases to share or federate data with — no cross-service data access patterns, no REST-based data aggregation, and no CQRS separation. All reads and writes go through the one `PhotoRepository` against the one `PHOTOS` table.

### Data Classification & Sensitivity

| Entity | Sensitive Fields | Classification (PII/PHI/PCI/None) | Controls in Place |
|---|---|---|---|
| Photo | `PhotoData` (binary image content), `OriginalFileName` | Potentially PII (uploaded photos/filenames may depict or reference identifiable individuals) | No encryption-at-rest, no masking, or field-level access controls configured; BLOB stored as plain column, only transport-level protections (if any) come from `SecurityConfig` at the controller layer, not the data layer |

No PHI or PCI data elements were identified in the entity model.
