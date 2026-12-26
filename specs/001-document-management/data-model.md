# Data Model: Document Upload and Management

## Document

Represents one current uploaded file and its searchable metadata.

| Field | Type | Constraints / behavior |
|---|---|---|
| DocumentId | integer | Primary key; follows existing entity key conventions. |
| Title | string | Required; maximum 255 characters. |
| Description | nullable string | Optional; maximum 2,000 characters. |
| Category | string | Required text value; one of Project Documents, Team Resources, Personal Files, Reports, Presentations, Other. |
| OriginalFileName | string | Required display/download name; never used as a storage path. |
| StorageKey | string | Required unique, generated relative path; GUID-based name and allowlisted extension only. |
| ContentType | string | Required; maximum 255 characters; verified server-side rather than trusted from browser input. |
| FileSizeBytes | 64-bit integer | Required; greater than zero and at most 25 MiB (25 × 1,024 × 1,024 bytes). |
| UploadedAtUtc | datetime | Required UTC upload timestamp. |
| UploadedByUserId | integer | Required foreign key to User. |
| ProjectId | nullable integer | Optional foreign key to Project. |
| TaskId | nullable integer | Optional foreign key to TaskItem; when set, use the task's actual project association. |
| ScanExecutionMode | string/enum | Required immutable per file generation; `Inline` or `Background`, captured from `isBackgroundScanEnabled` at upload acceptance. |
| AvailabilityState | string/enum | Required; `PendingScan`, `Available`, `Rejected`, or `Failed`. Only `Available` documents are discoverable or readable. |
| ScanState | string/enum | Required; `Pending`, `InProgress`, `Clean`, `Malicious`, `Indeterminate`, or `Failed`. A document is never available unless `ScanState=Clean`. |
| ScanProvider | nullable string | Set when a scan result is recorded; identifies the configured scanner. Null while background scanning is pending. |
| ScannedAtUtc | nullable datetime | Set when a scan outcome is recorded; UTC. Null while background scanning is pending. |
| GenerationNumber | integer | Required positive generation number; increments when the current file is replaced. Scan results apply only to the matching generation. |

### Validation and lifecycle

- Accept only the allowlisted PDF, Office, plain-text, JPEG, and PNG file extensions.
  Validate the file content as well as the supplied extension and content type.
- Every uploaded file generation requires a malware scan. `Inline` means the upload
  request waits for the scanner; `Background` means the generation is persisted as
  `PendingScan` and queued. Neither mode exposes content or metadata to normal
  document queries before a clean result and successful promotion.
- For inline scanning, scan the private staged file before committing the document as
  `Available/Clean`; malicious, indeterminate, or failed scans remain unavailable and
  produce an explicit per-file error. For background scanning, only the matching
  generation's clean worker result can transition `PendingScan` to `Available/Clean`.
- Capture `ScanExecutionMode` once at upload acceptance. A later configuration change
  affects new generations only and cannot skip or change a scan already in progress.
- `ScanProvider` and `ScannedAtUtc` are null only while a background scan is pending
  or in progress, or when no final scan outcome is recorded. They are populated for
  terminal scan outcomes; only `Clean` can coexist with `Available`.
- Staging payloads and rejected files are not durable documents; remove them after
  rejection or failed persistence.
- A document has one current file. Replacement overwrites the active file only after
  validation and a clean scan succeed using the generation's captured execution mode;
  there is no version history.
- User-confirmed deletion removes the active file and recovery copy. Retain the
  minimum deletion activity/tombstone needed to prevent restoration from an older
  recovery copy.

## DocumentScanJob

Represents asynchronous scan work only for generations whose captured
`ScanExecutionMode` is `Background`.

| Field | Type | Constraints / behavior |
|---|---|---|
| ScanJobId | GUID/string | Primary key; stable opaque identifier used by queue messages. |
| DocumentId | integer | Required foreign key to Document. |
| GenerationNumber | integer | Required; must match the document generation being scanned. |
| State | string/enum | Required; queued, processing, clean, malicious, indeterminate, or failed. |
| AttemptCount | integer | Non-negative; bounded by configured retry policy. |
| LeaseExpiresAtUtc | nullable datetime | Allows a crashed worker's processing claim to be safely reclaimed. |
| CreatedAtUtc / UpdatedAtUtc | datetime | Required UTC timestamps. |

Each job has a unique `(DocumentId, GenerationNumber)` pair. Duplicate delivery is
idempotent; stale generations cannot publish an old result.

## ScanOutboxMessage

Durable intent to publish one background scan job to Azure Queue Storage.

| Field | Type | Constraints / behavior |
|---|---|---|
| ScanOutboxMessageId | integer/GUID | Primary key. |
| ScanJobId | GUID/string | Required reference to one `DocumentScanJob`; unique. |
| State | string/enum | Required; pending or dispatched. |
| CreatedAtUtc / DispatchedAtUtc | datetime | Required creation time; dispatch time is nullable. |

Inline generations do not create a scan job or outbox message. Queue messages contain
only a version and opaque scan job ID, not document content, user filenames, or paths.

## DocumentTag

Represents one custom search tag for a document.

| Field | Type | Constraints / behavior |
|---|---|---|
| DocumentTagId | integer | Primary key. |
| DocumentId | integer | Required foreign key to Document; delete with document. |
| Tag | string | Required trimmed text; bounded length; comparison normalized consistently. |

Unique constraint: `(DocumentId, normalized Tag)` so the same tag is not duplicated
for one document. Tags do not grant access.

## DocumentShare

Represents a direct-user or department share. A share grants access in addition to
existing project, task, ownership, or administrator access.

| Field | Type | Constraints / behavior |
|---|---|---|
| DocumentShareId | integer | Primary key. |
| DocumentId | integer | Required foreign key to Document. |
| RecipientUserId | nullable integer | Direct share target; foreign key to User. |
| Department | nullable string | Department target; current `User.Department` membership determines access. |
| SharedByUserId | integer | Required foreign key to User; must be the document owner. |
| SharedAtUtc | datetime | Required UTC timestamp. |
| RevokedByUserId | nullable integer | Administrator who revoked the share, if any. |
| RevokedAtUtc | nullable datetime | Revocation timestamp; set by an administrator only. |

Exactly one of `RecipientUserId` or `Department` is set. Department access is evaluated
against current normalized department membership on every request; it is not a
share-time snapshot. Revocation removes only this share's grant. An independent access
grant remains effective.

## DocumentActivity

Append-only audit event for uploads, downloads, previews, metadata edits, replacements,
deletions, sharing, share revocation, and recovery.

| Field | Type | Constraints / behavior |
|---|---|---|
| DocumentActivityId | integer | Primary key. |
| DocumentId | nullable integer | Stable identifier recorded without a cascading FK so events survive permanent deletion. |
| ActorUserId | integer | Required user performing the action. |
| Action | string | Required bounded action name. |
| OccurredAtUtc | datetime | Required UTC timestamp. |
| TargetType | nullable string | User or department for share actions, without sensitive content. |
| Details | nullable string | Minimal structured detail; no file content, secrets, or absolute storage paths. |

Use audit events to support administrative reports and to prevent a deleted
`DocumentId` from being restored. Do not store document bodies in the activity log.

## Recovery manifest (filesystem)

Private local sidecar metadata associated with each available recovery copy. It stores
the document ID, storage key, required document metadata, tag values, original file
name, content type, size, and content integrity hash. It is not a public entity and
must be validated before restoration. Recovery restores metadata, then recalculates
current authorization from active membership and share state; it must not reinstate a
revoked share or a document with a deletion tombstone.

## Relationships and access rules

- User 1—many Document as uploader.
- Project 0..1—many Document; project managers and current project members may access
  project documents as specified.
- Task 0..1—many Document; task documents also carry the task's project association.
- Document 1—many DocumentTag.
- Document 1—many DocumentShare.
- Document 1—many DocumentScanJob by file generation; at most one job per generation.
- DocumentScanJob 1—0..1 ScanOutboxMessage.
- User 1—many DocumentShare as recipient or sharer.
- Document and User may have many DocumentActivity events; activity survives document
  deletion.
- Effective access is the union of owner, administrator, authorized team-lead,
  project/task, direct-user-share, and current-department-share grants. An action
  (view, download, edit, delete, share, revoke, restore) has its own role check.
- Resolve user role and department from current database records, not client-provided
  department values.

## Indexes

- Unique index on `Document.StorageKey`.
- Indexes on `(UploadedByUserId, UploadedAtUtc)`, `(ProjectId, UploadedAtUtc)`,
  `(TaskId, UploadedAtUtc)`, `(Category, UploadedAtUtc)`.
- Indexes on `(DocumentId, Tag)` and share recipient/department plus `RevokedAtUtc`.
- Indexes on `(OccurredAtUtc, Action)` and `(DocumentId, OccurredAtUtc)` for activity
  review and report queries.
