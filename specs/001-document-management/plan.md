# Implementation Plan: Document Upload and Management

**Branch**: `001-document-management` | **Date**: 2026-12-25 | **Spec**: [spec.md](./spec.md)

## Summary

Add document upload, organization, sharing, search, preview, project/task integration,
dashboard summaries, audit, and administrator recovery to the existing Blazor Server
application. Keep metadata in SQL Server and file content in a private filesystem
store. Every uploaded file must pass malware scanning before it becomes available.
`isBackgroundScanEnabled` defaults to `false` and selects only the execution mode:
false scans synchronously in the upload request; true scans asynchronously through
Azure Queue Storage and an Azure Functions worker. Snapshot the mode per file
generation so later configuration changes do not alter in-progress work. Enforce
access in services and on every download/preview request; all files remain unavailable
until a generation-matched clean result and successful persistence/promotion.

## Technical Context

**Language/Version**: C# 14 / .NET 10 (`net10.0`)

**Primary Dependencies**: Existing ASP.NET Core Blazor Server, Entity Framework Core
SQL Server provider, and cookie authentication; Azure Storage Queues and an Azure
Functions isolated-worker scan service are runtime dependencies only when background
scanning is enabled. Add a shared scanner abstraction/adapter usable by both the web
app (inline mode) and the Function worker (background mode), plus Azure Storage Queue
and Functions packages in their respective projects. A test project is needed; use
xUnit with SQLite in-memory for relational service tests, a deterministic scanner, and
temporary filesystem roots.

**Storage**: SQL Server for document metadata, scan jobs, and a transactional
dispatch-outbox record; a private filesystem for quarantined, accepted, and recovery
content. The web app and Function worker must reach the same database and the same
private quarantine root through a shared mount or an explicitly co-located deployment.
Storage and recovery roots remain outside `wwwroot`. LocalDB and local directories are
development-only; a deployed worker requires a reachable SQL Server and shared
filesystem configuration.

**Testing**: No test project currently exists. Add focused unit, service integration,
and worker tests in `ContosoDashboard.Tests`; use SQLite in-memory, temporary
directories, and a deterministic scanner fake. Test queue dispatch/worker behavior
against an isolated Azure Queue-compatible test service (Azurite where appropriate),
and include focused configuration tests for inline/background modes plus a configured
Azure Queue/Function deployment smoke test. Verify synchronous scan completion and
per-file errors when background mode is disabled. Exercise
authorization and file response behavior with an ASP.NET Core test host where
practical; retain manual LocalDB scenarios for the development profile in
[quickstart.md](./quickstart.md).

**Target Platform**: .NET 10 Blazor Server application and a separately deployable
Azure Functions isolated worker, with Azure Queue Storage when background scanning is
enabled. The default local profile uses LocalDB, a private local filesystem, and a
locally installed scanner in inline mode; it can operate offline without starting the
Function host. Background mode requires a reachable queue, database, and private
quarantine storage accessible to both app and worker. The shared scanner adapter may
use a locally installed engine and signatures in either mode.

**Project Type**: Existing ASP.NET Core web application plus a separately deployed
Azure Functions isolated-worker project.

**Performance Goals**: Meet spec targets: upload a 25 MB file within 30 seconds; list
up to 500 documents and search within 2 seconds; preview supported files within
3 seconds. Measure with local training data and document the test environment.

**Constraints**: Every file generation requires a clean malware scan. The
`isBackgroundScanEnabled` setting defaults to `false`; read it once at upload
acceptance and persist the resulting immutable `ScanExecutionMode` (`Inline` or
`Background`) per generation. Inline mode stages the payload privately, scans it in
the web request, and commits/promotes it only after a clean result. Background mode
persists a pending generation and durable scan-job/outbox state; Azure Queue Storage
and an Azure Functions worker process it. Queue/worker outages keep background-mode
files unavailable and retryable. Configuration changes affect new generations only.
Malformed explicit configuration must surface an error rather than silently selecting
a mode. The default inline mode preserves offline operation when the configured local
scanner is available; enabling background mode opts into Azure infrastructure and
requires project-owner approval/alignment with the offline principle before that
deployment is enabled. Never send file bytes, original filenames, or filesystem paths
in queue messages. Keep file content in private filesystem storage shared with the
worker for background mode. Limit files to 25 MB and a fixed extension allowlist;
retain current mock authentication, integer document IDs, and text categories; check
current database membership and role data for access. Malware, indeterminate results,
scanner failures, and terminal background failures never make a generation available.
A local recovery copy is not off-device disaster recovery and has no promised RTO/RPO.

**Scale/Scope**: Existing training dataset and up to 500 documents per user's list for
the stated load target. One current file per document; no version history, deleted-file
recovery, collaborative editing, approval workflow, quota, mobile app, or external
storage.

## Constitution Check

| Principle / constraint | Gate | Plan alignment |
|---|---|---|
| Training-first, offline-by-default | PASS IN DEFAULT MODE; APPROVAL GATE FOR BACKGROUND MODE | Default inline scanning uses the configured local scanner and can run offline. Enabling background scanning opts into Azure Queue Storage and Azure Functions; obtain project-owner approval for that deployment profile. Queue messages contain identifiers only, not document content. |
| Authorization at the data boundary | PASS | The document service checks current user, role, project membership, department membership, and share state. File endpoints authorize every request and never expose physical paths. |
| Separated and replaceable responsibilities | PASS | Focused document, storage, shared scanner, queue-dispatch, scan-job, and recovery interfaces keep file-system and scanning concerns out of UI/domain workflows; isolate the queue-triggered worker in its own project. |
| Verify behavior and data integrity | PASS | Add focused authorization, validation, queue/outbox, duplicate delivery, retry/poison, scan-outcome, persistence, and recovery tests. |
| Small, clear, observable changes | PASS | Extend the existing app and add only the required Function worker and test project; no generalized workflow engine. Record scan state/outcomes without logging file contents, credentials, or absolute paths. |
| Database initialization and seed compatibility | PASS WITH ACTION | The app currently calls `EnsureCreated`, which does not update an existing schema. Replace it with EF migrations, make current `HasData` timestamps deterministic, and document a backed-up adoption path for existing LocalDB databases; do not silently drop user data. |
| Security/privacy and training scope | PASS WITH DEPLOYMENT GATE | Upload content remains outside `wwwroot`; use safe generated names, bounded streams, allowlisted types, require a clean scan for every generation, and authorize reads and writes. Queue messages carry identifiers only. Document that background mode requires Azure services and that local recovery is not production disaster recovery. |

All uploads require a clean scan. The default inline mode preserves offline operation
with the configured local scanner. The optional background mode requires Azure Queue
Storage, a Function worker, and shared database/quarantine access; obtain project-owner
approval before enabling that deployment profile. FR-023 distinguishes the offline
default from background deployment. Extension or MIME checks never substitute for a
malware scan. Missing scanner configuration or a non-clean result prevents
availability in inline mode; background queue/worker outages keep files pending and
unavailable until processing succeeds or reaches a terminal failure.

## Research and Design Decisions

The SDD artifacts are updated together for mandatory scanning with inline and
background execution modes. Keep [research.md](./research.md),
[data-model.md](./data-model.md), [quickstart.md](./quickstart.md), and the UI
contract aligned with the execution mode captured per file generation.

The main design decisions are:

- Keep document metadata in SQL Server and content in the local filesystem.
- For every generation, use a private quarantine area and scan before acceptance.
  Inline generations are scanned by the web request; background generations are
  enqueued and scanned by the Azure Functions worker before promotion.
- Interpret `isBackgroundScanEnabled` as the upload-time execution-mode selector. It
  defaults to `false`; absent configuration uses that default, and malformed explicit
  configuration must surface an error rather than silently selecting a mode. Persist
  `ScanExecutionMode` (`Inline` or `Background`) with each file generation. Setting
  changes apply only to later uploads and replacements.
- When the captured mode is `Inline`, validate and stage the upload in private
  quarantine, scan it in the web request, and promote/commit it as `Available/Clean`
  only after a clean result. Return the final per-file result. Do not create a scan job
  or queue outbox entry. Any non-clean outcome or persistence failure leaves the file
  unavailable and returns an explicit error.
- When the captured mode is `Background`, quarantine the upload and persist it as
  `PendingScan` with a scan job and outbox record. The dispatcher publishes the
  versioned message to Azure Queue Storage and the Functions trigger processes it.
  Queue outages leave the durable outbox retryable; the file remains unavailable
  until its matching generation has a clean result and successful promotion.
- The worker bases processing and promotion on the persisted generation mode/job
  state, not the current `isBackgroundScanEnabled` value. Therefore,
  disabling background mode does not pause or bypass queued jobs; enabling background
  mode does not change an in-flight inline upload. The flag selects execution mode only
  and never disables scanning. Malformed configuration must be surfaced explicitly;
  pending background generations remain unavailable until scanned clean (or
  terminally rejected/failed).
- Use Azure Queue Storage to trigger an Azure Functions worker. Persist scan-job and
  outbox state with the document metadata so a queue outage cannot silently lose work.
- Queue messages use a versioned schema containing `messageVersion` and an opaque
  `ScanJobId`; the worker loads the authoritative document ID, file-generation
  number, and opaque storage key from the database. Never put file bytes, user
  filenames, or absolute paths in a queue message.
- Persist immutable `ScanExecutionMode` per generation, separate from availability
  and scan outcome. Both modes require scanning. Inline mode scans before document
  availability; background mode records `PendingScan`, keeps bytes only in quarantine,
  and reports “submitted/pending scan” until the worker completes.
- Model availability separately from scan state; `Available` is valid only with
  `ScanState=Clean`. Persist transitions `PendingScan -> Available/Clean`,
  `PendingScan -> Rejected/Malicious`, or `PendingScan -> Failed` (bounded retries
  exhausted). The scan job/outbox exist only for background generations. Track
  dispatch/processing state on the scan job; an expired processing lease is
  reclaimable so a worker crash cannot leave a job permanently stuck.
- Define scan outcomes as `Clean`, `Malicious`, `Indeterminate`, and `Failed`.
  Transient infrastructure/scanner errors and indeterminate results are retried
  within a bounded policy; malicious results are terminal and never promoted.
  Delete a malicious payload from quarantine after recording its outcome. Exhausted
  retries go to the poison queue; a poison-queue trigger records terminal `Failed`
  state, leaves the document unavailable, and retains the payload only in restricted
  quarantine until the configured cleanup-retention period expires.
- Make processing idempotent by using a stable scan-job ID and file generation,
  conditional state transitions/claims with an expiring lease, and terminal-state
  checks. Duplicate queue deliveries are no-ops after completion; stale messages for
  replaced files cannot publish an old generation. Use a database outbox/dispatcher
  to retry queue publication after database/queue partial failures.
- Keep a shared scanner interface and adapter callable from both web app and worker.
  A missing scanner, timeout, malware result, or unresolved result cannot make the
  document available. If persistence fails after staging or scanning, clean up the
  staged payload; if cleanup fails, leave it quarantined and schedule restricted
  orphan cleanup.
- Maintain a separate configurable local recovery copy and manifest for accepted
  document content and metadata. Deletion events prevent restoring a confirmed
  deletion; recovery re-evaluates current authorization.
- Transition schema management from `EnsureCreated` to EF Core migrations with an
  explicit, backed-up path for existing training databases; stabilize current
  time-dependent seed values before producing migrations.

**Configuration and deployment assumptions**: Set
`"isBackgroundScanEnabled": false` as the default in the web app configuration. The
web app reads this execution-mode setting once per accepted generation; false captures
`Inline`, true captures `Background`. Deployed Azure app settings or environment
variables may override the default. The worker does not use the current flag to decide
whether to consume a persisted job: it processes every valid background job even if
the current setting is false. An absent setting uses the inline default. Malformed
explicit configuration must produce a visible error and block new uploads rather than
silently selecting a mode. Configure the Azure Storage
Queue account and queue names, Function worker settings, queue visibility/maximum
delivery policy, retry/backoff settings and poison-queue trigger, scanner
executable/options/timeouts, quarantine cleanup-retention period, SQL connection,
and private upload, quarantine, accepted, and recovery roots outside source control.
Use managed identity for deployed Azure access where available and local
secret/configuration providers for development; never commit credentials. The app
and worker must share database access and stable access to the private quarantine
root. Inline mode can run locally with LocalDB and the web process's scanner; the
Functions host is not required. Background mode requires a reachable queue, database,
and private quarantine storage shared by the app and worker. A deployed Function
cannot depend on a developer's LocalDB or an app-private disk.
Configure deployed storage/SQL networking and permissions explicitly. Azure Queue
Storage and the Function worker are mandatory only for background mode; they are not
required when the default inline mode is selected.

## Project Structure

### Documentation (this feature)

```text
specs/001-document-management/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── document-management-ui.md
├── checklists/
│   └── requirements.md
└── tasks.md                         # Generated by /speckit.tasks
```

### Source Code (repository root)

```text
ContosoDashboard/
├── Data/
│   ├── ApplicationDbContext.cs
│   └── Migrations/                  # EF Core schema migration(s)
├── Models/
│   ├── Document.cs                  # Current generation and its captured scan policy/state
│   ├── DocumentScanJob.cs           # Scan state, generation, attempts, timestamps
│   ├── ScanOutboxMessage.cs         # Durable queue-dispatch intent
│   ├── DocumentTag.cs
│   ├── DocumentShare.cs
│   └── DocumentActivity.cs          # Audit records inline/background scan outcomes
├── Services/
│   ├── DocumentService.cs
│   ├── IFileStorageService.cs
│   ├── LocalFileStorageService.cs
│   ├── IScanQueuePublisher.cs
│   ├── AzureQueueScanPublisher.cs
│   ├── ScanOutboxDispatcher.cs
│   ├── IDocumentRecoveryService.cs
│   └── LocalDocumentRecoveryService.cs
├── Pages/
│   ├── Documents.razor
│   ├── SharedDocuments.razor
│   ├── DocumentReports.razor
│   └── TaskDetails.razor            # Task document integration
├── Program.cs                        # DI, authorization-checked file endpoints
└── appsettings.json                  # isBackgroundScanEnabled defaults to false
ContosoDashboard.DocumentScanning/
├── IDocumentScanner.cs              # Shared scanner contract
└── LocalDocumentScanner.cs          # Adapter shared by app and worker
ContosoDashboard.ScanWorker/
├── Functions/
│   ├── DocumentScanFunction.cs       # Azure Queue Storage trigger
│   └── PoisonScanFunction.cs         # Persist exhausted-retry failure state
├── Services/
│   ├── ScanJobProcessor.cs           # Idempotent claim/scan/promote transitions
├── Program.cs                        # Isolated worker host and DI
├── host.json                         # Queue retry/visibility/poison configuration
└── appsettings.json                  # worker settings; job policy is persisted per generation
ContosoDashboard.Tests/
├── Services/
├── Endpoints/
├── ScanWorker/
├── Queue/
└── ContosoDashboard.Tests.csproj
```

**Structure Decision**: Preserve the existing web project's Models/Services/Data/Pages
separation. Add a shared scanning class library so inline web requests and the
background Function worker use the same scanner contract/adapter. Add
`ContosoDashboard.ScanWorker` for background mode and one test project because no
tests currently exist. The worker reuses document persistence models and private
storage abstractions rather than defining duplicate schemas. Do not add a separate API
project. Azure Queue/Function dependencies are required only when background mode is
enabled; the default inline mode remains usable offline with the local scanner.

**Scan workflow and reliability**:

1. At upload acceptance, the web app reads `isBackgroundScanEnabled` once and captures
   `ScanExecutionMode` (`Inline` or `Background`) for the new file generation. It
   validates size, extension/content signature, metadata, and current authorization,
   then stages the payload under a generated private key in quarantine. A later config
   change does not alter this generation's mode.
2. For `Inline`, the web request invokes the shared scanner against the quarantined
   file. Only after a clean result does it promote the file and commit metadata as
   `Available/Clean`; it returns the final per-file result and creates no scan job or
   outbox item. Any non-clean result or persistence failure leaves content unavailable
   and returns an explicit error.
3. For `Background`, persist the generation as `PendingScan`, with a scan job and
   outbox record, and return a per-file pending result. The dispatcher publishes the
   versioned `{ messageVersion, scanJobId }` envelope to Azure Queue Storage and marks
   the outbox item dispatched; dispatch failures remain retryable.
4. The Azure Functions queue trigger loads/claims the job and matching document
   generation, verifies the quarantined object exists, scans it, and conditionally
   persists the outcome. Queue deliveries are at-least-once; all state changes and
   promotion must be idempotent. Persist a bounded processing lease so a crashed
   worker's job can be reclaimed.
5. On `Clean`, promote quarantine content to the accepted root with an atomic
   same-filesystem move and transition the matching background generation to
   `Available/Clean` with provider/result timestamps. Configure the roots so promotion
   is atomic, or use a storage adapter that preserves the same no-partial-visibility
   guarantee. Ensure
   crashes between file promotion and database completion are recoverable by replay;
   if the accepted object already exists for the same job/generation, verify it and
   finish the database transition rather than treating it as a new file. `Malicious`
   becomes rejected and is never promoted. `Indeterminate` or transient failures
   retry under bounded backoff; after the configured delivery limit, the poison-queue
   trigger records terminal failure and preserves unavailability. Unknown message
   versions are non-retryable poison messages; missing jobs, duplicate terminal
   jobs, and stale generations are acknowledged as no-op after safe validation,
   without accepting content.
6. Users can discover, preview, or download only `Available/Clean` documents. The
   uploader can query the status of their own background scan job to receive eventual
   per-file completion
   or failure feedback; pending and failed files stay absent from normal document
   search and read endpoints. Administrators may inspect terminal job state.

**Required verification**: Test both inline and background modes: synchronous clean,
malicious, indeterminate, timeout and scanner-unavailable outcomes; queue
outage/outbox replay, duplicate delivery, worker crash/replay,
poison-queue exhaustion, unknown/malformed message, missing quarantine payload,
replacement/stale-generation delivery, and upload response/pending-to-terminal
feedback, including that only the uploader or an administrator can query scan status.
Assert in every non-clean or incomplete case that normal document
metadata and content are not exposed, and assert that only the current generation
can become available. Assert inline uploads return only after scan completion and
background uploads remain pending until worker completion. Include a deployment smoke
test proving the Function can reach its queue, database, scanner, and private
quarantine mount.
Add focused configuration coverage: absent configuration defaults to inline mode;
malformed explicit configuration produces a visible error and does not accept new
uploads; false captures `Inline` and scans before response; true captures `Background`
and creates the pending job/outbox path. Verify that changing the setting during or
after an upload does not alter its captured generation mode. Verify worker processing
follows persisted job state even when the current setting is false. Retain queue
outage/outbox replay and normal async flow coverage.

## Complexity Tracking

Azure Queue Storage and Azure Functions are justified only for the explicitly enabled
background mode and remain a scoped exception to offline-by-default operation.
Project-owner approval is required before enabling that deployment profile. The
default inline mode remains offline-capable with a configured local scanner; never
make a document available without a clean scan.
