# Core Business Workflows

PhotoAlbum is a photo gallery application that lets users upload, browse, view, and delete personal photos, with all image data persisted directly in the database.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| Photo | Photo Management (single module) | Represents an uploaded photo and its display metadata (original name, dimensions, size, MIME type, upload timestamp). The sole aggregate root in the system. | Ordered chronologically by `uploadedAt` to support gallery listing and prev/next navigation; no relationships to other entities. |
| UploadResult | Photo Management (single module) | Transient, non-persisted outcome object returned from an upload attempt, capturing success/failure and either the new photo's ID or an error message. | Produced by the upload workflow per file; not stored. |

## Service-to-Domain Mapping

This is a single-module Spring Boot monolith (no microservices or separate bounded-context modules). All business logic lives in one context.

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| photoalbum-app (Spring Boot monolith) | Photo Management | Photo | Oracle Database (sole persistence dependency; photo bytes stored as BLOB, no external file storage or third-party services) |

## Primary Workflows

### Workflow 1: Upload Photo(s)

Entry point: `POST /upload` (`HomeController.uploadPhotos`), batch-capable (accepts multiple files in one request).

1. For each submitted file, `PhotoServiceImpl.uploadPhoto` runs validation in sequence:
   - **File type check**: content type must be in the configured allow-list (`image/jpeg`, `image/png`, `image/gif`, `image/webp`); otherwise rejected with "File type not supported."
   - **File size check**: rejected if size exceeds the configured maximum (10 MB by default) with a size-limit error message.
   - **Empty file check**: rejected if size is zero or negative ("File is empty.").
2. On passing validation, a new storage filename is generated (`UUID` + original extension) and a relative path is recorded for compatibility (not used for actual retrieval, since photos are stored as BLOBs).
3. Image header is parsed (without full decode) to extract width/height; if decoded pixel count would exceed a safety ceiling (40M pixels), the upload is rejected to prevent decompression-bomb style resource exhaustion — dimensions are otherwise optional and upload continues without them if extraction fails.
4. A `Photo` entity is constructed (original name, raw bytes, stored name, path, size, MIME type, dimensions) and persisted via `PhotoRepository.save`; a new UUID is assigned to the entity on construction.
5. The controller aggregates per-file outcomes into `uploadedPhotos` (ID, original name, path, uploaded timestamp, size, dimensions) and `failedUploads` (file name + error message), returning an overall `success=true` if at least one file succeeded.
6. Each failure is independent — one invalid file in a batch does not block others from being saved.

### Workflow 2: Browse Gallery

Entry point: `GET /` (`HomeController.index`).

1. All photos are retrieved via `PhotoService.getAllPhotos`, ordered newest-first by upload timestamp.
2. A cache-busting timestamp is attached to the view model so previously viewed images are not served stale from the browser.
3. On a retrieval error, the page degrades gracefully by rendering an empty gallery rather than failing the request.

### Workflow 3: View Photo Detail with Navigation

Entry point: `GET /detail/{id}` (`DetailController.detail`).

1. The requested photo ID is validated for presence; a blank ID redirects to the gallery.
2. The photo is looked up; if not found, the user is redirected back to the gallery (no error page).
3. The business logic then determines navigation context: the photo immediately **older** than the current one (previous) and immediately **newer** (next), each resolved via timestamp-based repository queries, enabling prev/next browsing without the client needing the full photo list.
4. Any unexpected error during lookup also redirects to the gallery rather than surfacing a failure.

### Workflow 4: Delete Photo

Entry point: `POST /detail/{id}/delete` (`DetailController.deletePhoto`).

1. `PhotoService.deletePhoto` looks up the photo by ID; if absent, the deletion is a no-op that reports "not found" rather than throwing.
2. If present, the photo (including its BLOB data) is removed from the database in one step — there is no soft-delete or archival state.
3. The result (success or not-found) is communicated back to the user via flash message, and the browser is redirected to the gallery view.

### Workflow 5: Serve Photo Binary

Entry point: `GET /photo/{id}` (`PhotoFileController.servePhoto`).

1. Validates the ID is present, then loads the `Photo` record and specifically its BLOB `photoData`.
2. If the photo record exists but contains no binary data, the response is treated as not-found (data-integrity guard).
3. Returns the raw bytes with the photo's stored MIME type and aggressive no-cache headers, ensuring the client always re-fetches current binary content (important because photo IDs are reused across replace/delete cycles).

## Cross-Service Data Flows

Not applicable — PhotoAlbum is a single deployable monolith with one internal service layer (`PhotoService`) and one database (Oracle). There is no gateway aggregation, no inter-service composition, and no circuit breaker/fallback logic, since all workflows resolve within a single transactional boundary against one `PhotoRepository`.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User
    participant Home as "HomeController"
    participant Detail as "DetailController"
    participant FileCtrl as "PhotoFileController"
    participant Svc as "PhotoService"
    participant DB as "Oracle Database"

    User->>Home: Upload photo(s)
    Home->>Svc: uploadPhoto(file) for each file
    Svc->>Svc: Validate MIME type, size, non-empty
    alt Validation fails
        Svc-->>Home: UploadResult (failure + reason)
    else Validation passes
        Svc->>Svc: Parse image header, enforce max pixel count
        alt Image too large (decompression-bomb guard)
            Svc-->>Home: UploadResult (failure)
        else Within limits
            Svc->>DB: Save Photo (BLOB + metadata)
            DB-->>Svc: Persisted Photo (ID assigned)
            Svc-->>Home: UploadResult (success, photoId)
        end
    end
    Home-->>User: Upload summary (succeeded / failed files)

    User->>Home: View gallery (GET /)
    Home->>Svc: getAllPhotos()
    Svc->>DB: Query photos ordered by uploadedAt DESC
    DB-->>Svc: Photo list
    Svc-->>Home: Photo list
    Home-->>User: Render gallery grid

    User->>Detail: View photo detail (GET /detail/id)
    Detail->>Svc: getPhotoById(id)
    Svc->>DB: Find photo by ID
    DB-->>Svc: Photo or empty
    alt Photo not found
        Detail-->>User: Redirect to gallery
    else Photo found
        Detail->>Svc: getPreviousPhoto / getNextPhoto
        Svc->>DB: Query by uploadedAt before/after
        DB-->>Svc: Adjacent photo IDs
        Svc-->>Detail: Previous/Next photo IDs
        Detail-->>User: Render detail view with navigation
        User->>FileCtrl: Request binary (GET /photo/id)
        FileCtrl->>Svc: getPhotoById(id)
        Svc->>DB: Find photo BLOB
        DB-->>Svc: Photo data
        Svc-->>FileCtrl: Photo (with bytes)
        FileCtrl-->>User: Image bytes + MIME type, no-cache headers
    end

    User->>Detail: Delete photo (POST /detail/id/delete)
    Detail->>Svc: deletePhoto(id)
    Svc->>DB: Find and remove Photo
    alt Photo not found
        Svc-->>Detail: false
        Detail-->>User: Flash "Photo not found"
    else Deleted
        DB-->>Svc: Deletion confirmed
        Svc-->>Detail: true
        Detail-->>User: Flash "Photo deleted successfully"
    end
```

## Business Rules & Decision Logic

**Validation rules:**
- Upload MIME type must be one of `image/jpeg`, `image/png`, `image/gif`, `image/webp` (configurable allow-list), enforced per-file in `PhotoServiceImpl.uploadPhoto`.
- Upload size must not exceed the configured maximum (10 MB by default) and must be greater than zero bytes.
- Decoded image pixel count (`width * height`) must not exceed 40,000,000 pixels — a decompression-bomb / resource-exhaustion guard; uploads exceeding this are rejected even though file size and MIME type passed.
- Entity-level constraints on `Photo` (non-blank original/stored file names, positive file size, non-blank MIME type, max field lengths) act as a secondary integrity backstop at the persistence layer.

**Decision logic:**
- Batch uploads are evaluated independently per file: failures are isolated and reported individually, and the overall response is "success" if at least one file in the batch uploaded successfully.
- Image dimension extraction is best-effort: if header parsing fails for reasons other than the pixel-count guard, the upload still proceeds without width/height populated.

**State transitions:**
- Photo lifecycle is binary and immediate: **Uploaded → (optionally viewed/navigated) → Deleted**. There is no draft, pending-approval, or soft-delete/archive state; deletion is a hard, synchronous removal of both metadata and BLOB data.

**Business constraints:**
- Each photo is addressed by a globally unique UUID (both as the entity primary key and embedded in the generated stored filename), ensuring no collisions and defeating browser caching of stale content after replace/delete.
- Navigation (previous/next) is strictly chronological based on `uploadedAt`, not on arbitrary ordering or user-defined albums — there is no album/grouping/tagging concept in the domain model.

**Computed values:**
- Previous/next photo IDs for detail-view navigation are computed on demand via timestamp comparison queries rather than stored/cached relationships.
- A cache-busting `timestamp` value is computed per gallery page load.

**Data integrity rules:**
- The photo-serving endpoint (`PhotoFileController`) treats a found `Photo` record with null/empty BLOB data as a not-found condition, preventing the UI from rendering a broken/empty image.

**Cross-cutting concerns:**
- *Transactions*: The service layer is `@Transactional` at the class level, with read-only transactions for query operations (`getAllPhotos`, `getPhotoById`, navigation lookups) and read-write transactions for upload/delete, keeping each business operation atomic.
- *Error handling*: Lookup/listing failures degrade gracefully (empty gallery, redirect to home) rather than surfacing stack traces to the user; persistence failures during upload/delete are caught and converted into user-facing error messages or runtime exceptions logged server-side.
- *Audit/logging*: Key business events (successful upload, successful/failed deletion, rejected uploads with reason) are logged via SLF4J for traceability, though there is no persisted audit trail entity.
- *Authorization*: No role-based or ownership checks are present — all workflows are unauthenticated/unrestricted at the business logic layer (see `SecurityConfig` for any perimeter-level controls, which is outside this skill's scope).
