# Core Business Workflows

Photo Album lets users upload images, browse a shared gallery, view photo details, navigate by upload time, and delete stored photos. Photo records and image content are maintained together in the application's database.

## Domain Entities

| Entity | Service / Bounded Context | Description | Key Relationships |
|---|---|---|---|
| `Photo` | photoalbum-java-app / Photo Gallery | An uploaded image and its display metadata | No related domain entities; one photo record owns its image bytes |

## Service-to-Domain Mapping

| Service | Domain Context | Owned Entities | External Dependencies |
|---|---|---|---|
| photoalbum-java-app | Photo Gallery and Management | `Photo` | Oracle Database |

The application is a single deployable service. Controllers and the photo service operate on the same photo domain and repository; there are no cross-service entity references or data exchanges.

## Primary Workflows

### Workflow 1: Upload Photos

1. An authenticated user submits one or more multipart files through the gallery upload form.
2. `HomeController` processes each multipart part and delegates to `PhotoServiceImpl`.
3. The service checks the reported MIME type, configured per-file byte limit, and non-empty size. It reads image dimensions when an ImageIO reader is available and rejects dimensions exceeding 40 million pixels.
4. The service generates a UUID-based compatibility filename, builds a `Photo` record, and persists the image bytes and metadata through `PhotoRepository`.
5. The controller gathers saved photo summaries and per-file errors into a JSON response.

The configured `app.file-upload.max-files-per-upload=10` property is not enforced by the request-processing code. Image parsing is also best-effort after the initial MIME check; this behavior is noted in the security assessment.

### Workflow 2: Browse and View Photos

1. A visitor opens the gallery page.
2. `HomeController` requests photos ordered newest first from the service and renders the gallery.
3. A visitor opens a detail page; `DetailController` loads the selected photo and its previous/next navigation neighbors.
4. The page requests the photo resource by identifier, and `PhotoFileController` returns the stored bytes and recorded MIME type.
5. Missing photo identifiers result in a redirect from the detail page or a not-found response from the resource route.

### Workflow 3: Delete a Photo

1. An authenticated user submits the detail-page delete action.
2. `DetailController` delegates the identifier to the photo service.
3. The service looks up the record and deletes it through the repository; the controller redirects to the gallery with a success or error message.

## Cross-Service Data Flows

No cross-service composition occurs. The application service obtains all photo data from its own repository and Oracle database. Oracle is a persistence dependency, not an independently called business service; there is no fallback path if the database is unavailable.

## Business Workflow Sequence

```mermaid
sequenceDiagram
    participant User as "Gallery User"
    participant Security as "Spring Security"
    participant Home as "HomeController"
    participant PhotoService as "PhotoService"
    participant Repository as "PhotoRepository"
    participant Database as "Oracle Database"

    User->>Security: Submit multipart upload
    Security->>Home: Authenticated upload request
    loop Each uploaded file
        Home->>PhotoService: Validate and upload file
        alt Type, size, or empty-file check fails
            PhotoService-->>Home: UploadResult with error
        else File passes basic checks
            PhotoService->>PhotoService: Read dimensions and enforce pixel limit
            alt Dimensions exceed maximum
                PhotoService-->>Home: UploadResult with error
            else Accept for persistence
                PhotoService->>Repository: Save photo and image bytes
                Repository->>Database: Insert photo record
                Database-->>Repository: Persisted record
                Repository-->>PhotoService: Saved Photo
                PhotoService-->>Home: UploadResult with photo identifier
            end
        end
    end
    Home-->>User: JSON summary of successful and failed uploads
```

## Business Rules & Decision Logic

- Uploads are accepted only when the reported MIME type is in the configured JPEG, PNG, GIF, or WebP list, the file is non-empty, and the reported size does not exceed the configured per-file limit.
- Image dimensions are limited to 40 million pixels when the image reader identifies dimensions; parse or reader failures do not necessarily reject an otherwise accepted upload.
- A UUID provides the generated compatibility filename and photo identifier; the original filename is retained as metadata.
- The maximum file-count setting is configured as 10, but no request-level enforcement was identified.
- Photos are displayed newest first. Detail navigation selects older and newer records based on upload timestamps.
- Deletion removes the selected photo record; no related entities or compensating business actions are present.
- `PhotoServiceImpl` defines a transaction boundary for photo operations, with read operations marked read-only. No event-driven workflow, saga, audit trail, or role-specific business authorization was identified.
