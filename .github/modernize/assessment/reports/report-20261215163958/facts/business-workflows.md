# Core Business Workflows

Photo Album lets users upload, browse, inspect, navigate, and delete stored photos. Photo metadata and original image bytes are persisted together so the gallery can render previews and details.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| Photo | Photo Album / Photo Management | One stored photo with its metadata and image content | No other persisted domain entity or relationship detected |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| photoalbum-java-app | Photo Management | Photo | Oracle database |

The application service is the source of truth for photo records. It persists each record through `PhotoRepository`; there are no separate bounded-context services or cross-service data exchanges.

## Primary Workflows

### Workflow 1: Upload Photos

1. An authenticated user submits one or more files through the gallery upload UI.
2. The controller passes each multipart file to `PhotoService`.
3. The service checks the client-declared MIME type, configured per-file size, and non-empty length.
4. It reads the bytes, attempts to extract image dimensions, and rejects images above the configured 40-million-pixel threshold.
5. It creates a `Photo` record and stores its metadata and bytes through the repository.
6. The controller returns upload results and the browser updates the gallery.

The configured MIME allowlist is JPEG, PNG, GIF, and WebP. The server checks the declared MIME type; the file contents are not verified against that declaration. `max-files-per-upload` is configured, but explicit enforcement in the controller was not identified.

### Workflow 2: Browse, Navigate, and Delete

The gallery loads stored photos in newest-first order. Opening a photo displays its metadata and image, with previous/next links calculated from the upload timestamp. A delete POST passes through HTTP Basic authentication, removes the selected record, and redirects to the gallery with a success or error message.

## Cross-Service Data Flows

No cross-service business data flow or response aggregation was found. All photo reads and writes pass through the application's `PhotoService` and `PhotoRepository` to the single Oracle database. Bootstrap assets are loaded by the browser from a CDN and do not participate in photo workflows.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User as "Photo User"
    participant Browser as "Gallery Browser"
    participant Security as "Security Filter"
    participant App as "Photo Application"
    participant DB as "Oracle Database"

    User->>Browser: Select photo files
    Browser->>Security: POST /upload
    alt Authenticated and accepted
        Security->>App: Forward multipart files
        App->>App: Check MIME declaration, size, and image dimensions
        App->>DB: Save photo metadata and bytes
        DB-->>App: Saved photo ID
        App-->>Browser: Upload result and photo metadata
        Browser-->>User: Show uploaded photo in gallery
    else Authentication required
        Security-->>Browser: 401 challenge
    else File rejected or persistence fails
        App-->>Browser: Upload error result
        Browser-->>User: Display upload error
    end
```

## Business Rules & Decision Logic

- Uploads must be non-empty, within the configured maximum file size, and declare an allowed image MIME type.
- Image dimensions are read from image metadata and uploads exceeding 40 million pixels are rejected.
- Image metadata extraction failures are treated as non-critical; the service may save the photo without dimensions.
- Photo records are ordered by upload timestamp for browsing and navigation.
- Upload and delete operations require HTTP Basic authentication; viewing the gallery, details, and photo bytes is public.
- Database operations are wrapped in service-level transactions. No workflow state machine, scheduled processing, messaging, or compensating transaction was found.
