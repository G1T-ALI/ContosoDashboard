# Implementation Plan: Document Upload and Management

**Branch**: `001-document-management` | **Date**: 2026-12-24 | **Spec**: [spec.md](./spec.md)

## Summary

Add document upload, organization, sharing, search, preview, project/task integration,
dashboard summaries, audit, and administrator recovery to the existing Blazor Server
application. Keep metadata in SQL Server and file content in a private filesystem
store. `isDocumentScanEnabled` defaults to `false` and controls whether a new file
generation requires malware scanning; it never disables document uploads. When false,
accept and validate uploads, record that scanning was not required, and make the
generation normally available without claiming it was scanned clean. When true,
quarantine each file and preserve the asynchronous Azure Queue Storage/Azure Functions
scan path. Snapshot this policy per file generation: disabling the flag later cannot
bypass a scan already required, and enabling it later applies to new uploads without
retroactively changing earlier generations. Enforce access in services and on every
download/preview request; scan-required files remain unavailable until a
generation-matched clean result and promotion.

## Technical Context

**Language/Version**: C# 14 / .NET 10 (`net10.0`)

**Primary Dependencies**: Existing ASP.NET Core Blazor Server, Entity Framework Core
SQL Server provider, and cookie authentication; Azure Storage Queues and an Azure
Functions isolated-worker scan service are intentional runtime dependencies for
asynchronous scanning. Add the Azure Storage Queue client and Functions worker
packages in their respective projects. A test project is needed; use xUnit with
SQLite in-memory for relational service tests, a deterministic scanner, and temporary
filesystem roots.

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
and include focused configuration tests for the scan-enable flag plus a configured
Azure Queue/Function deployment smoke test. Exercise
authorization and file response behavior with an ASP.NET Core test host where
practical; retain manual LocalDB scenarios for the development profile in
[quickstart.md](./quickstart.md).

**Target Platform**: .NET 10 Blazor Server application and a separately deployable
Azure Functions isolated worker, with Azure Queue Storage. Local development uses
LocalDB, a private local filesystem, and a locally runnable Functions host; deployed
environments provide a reachable SQL Server and a private filesystem mount accessible
to both app and worker. The scanner adapter may use a locally installed engine and
signatures, but queue-triggered processing requires network access to Azure Queue
Storage.

**Project Type**: Existing ASP.NET Core web application plus a separately deployed
Azure Functions isolated-worker project.

**Performance Goals**: Meet spec targets: upload a 25 MB file within 30 seconds; list
up to 500 documents and search within 2 seconds; preview supported files within
3 seconds. Measure with local training data and document the test environment.

**Constraints**: The asynchronous scan path for generations whose upload-time policy
requires scanning intentionally depends on Azure Queue Storage and an Azure Functions
worker. If these dependencies cannot be reached, scan-required generations may be
accepted into private quarantine and durably queued in the database outbox, but remain
unavailable until scanning completes; uploads whose captured policy does not require
scanning can proceed to normal availability without these scan services. This changes
the previous offline-only assumption for the scan-required path and conflicts with
spec FR-023; align that requirement and obtain the constitutionally required
project-owner approval before implementation. The `isDocumentScanEnabled` flag
defaults to `false`. Read it once when accepting each upload, before staging, and
persist the resulting immutable `ScanRequired` policy with that file generation.
`false` means validate, store, audit `ScanNotRequired`, and make the file generation
available without scan work; `true` means quarantine it and create scan-job/outbox
work. The worker processes jobs from their persisted `ScanRequired` policy, not the
current flag, so turning the flag off cannot skip an already-required scan. Turning it
on affects new uploads only. Non-document workflows and uploads not requiring scans
may remain usable offline with local database/filesystem services; scan-required
processing still needs its configured queue/worker. Keep file content in private
filesystem storage; the worker must share access to quarantine content and the
database. Limit files to 25 MB and a fixed extension allowlist; retain current mock
authentication, integer document IDs, and text categories; check current database
membership and role data for access. Indeterminate or terminal scan failure never
makes a scan-required generation available. A local recovery copy is not off-device
disaster recovery and has no promised RTO/RPO.

**Scale/Scope**: Existing training dataset and up to 500 documents per user's list for
the stated load target. One current file per document; no version history, deleted-file
recovery, collaborative editing, approval workflow, quota, mobile app, or external
storage.

## Constitution Check

| Principle / constraint | Gate | Plan alignment |
|---|---|---|
| Training-first, offline-by-default | CONDITIONAL — explicit exception and approval gate | The scan-required asynchronous flow depends on Azure Queue Storage and Azure Functions; it cannot complete offline without those services. This is a scoped exception to Constitution Principle I and conflicts with spec FR-023. Obtain project-owner approval and align FR-023 before implementation; keep unrelated training workflows and `ScanNotRequired` uploads usable with local services where configured. `isDocumentScanEnabled=false` skips only malware scanning for new generations; it does not disable uploads or change the policy of existing generations. |
| Authorization at the data boundary | PASS | The document service checks current user, role, project membership, department membership, and share state. File endpoints authorize every request and never expose physical paths. |
| Separated and replaceable responsibilities | PASS | Focused document, storage, scanner, queue-dispatch, scan-job, and recovery interfaces keep file-system and scanning concerns out of UI/domain workflows; isolate the queue-triggered worker in its own project. |
| Verify behavior and data integrity | PASS | Add focused authorization, validation, queue/outbox, duplicate delivery, retry/poison, scan-outcome, persistence, and recovery tests. |
| Small, clear, observable changes | PASS | Extend the existing app and add only the required Function worker and test project; no generalized workflow engine. Record scan state/outcomes without logging file contents, credentials, or absolute paths. |
| Database initialization and seed compatibility | PASS WITH ACTION | The app currently calls `EnsureCreated`, which does not update an existing schema. Replace it with EF migrations, make current `HasData` timestamps deterministic, and document a backed-up adoption path for existing LocalDB databases; do not silently drop user data. |
| Security/privacy and training scope | PASS WITH DEPLOYMENT GATE | Upload content remains outside `wwwroot`; use safe generated names, bounded streams, allowlisted types, enforce each generation's captured scan policy, and authorize reads and writes. Queue messages carry identifiers only. A scan-not-required state must never be reported as a clean scan. Document the Azure dependency for scan-required generations and that local recovery is not production disaster recovery. |

The async scan dependency is a deliberate plan change, not an offline-capable scanner
substitution. Before implementation, the project owner must approve the Principle I
exception and the feature specification must be updated so FR-023 accurately
describes the Azure-dependent scan-required path and any offline limitations.
Extension or MIME checks never substitute for a scan when one is required. The
deployment must provide the queue, Function worker, shared database and quarantine
access, and a configured scanner for scan-required generations; missing dependencies
keep those generations pending/unavailable and never expose their content. The
default-disabled flag means new generations explicitly do not require malware scanning;
it is not a fail-closed upload gate and does not waive scanning already required for
another generation or remove the project-owner approval requirement.

## Research and Design Decisions

The existing [research.md](./research.md), [data-model.md](./data-model.md), and
[quickstart.md](./quickstart.md) reflect the earlier local-only, synchronous scanner
design. This plan supersedes those scanning decisions. Reconcile those directly
related artifacts and spec FR-023 with this plan before task generation or
implementation; this update intentionally changes only the plan.

The main design decisions are:

- Keep document metadata in SQL Server and content in the local filesystem.
- For scan-required generations, use a private quarantine area; validate before
  enqueueing, then scan asynchronously before moving a file into the accepted store or
  exposing it. For `NotRequired` generations, validate and place content in private
  accepted storage without creating scan work.
- Interpret `isDocumentScanEnabled` as the upload-time policy for new file
  generations. It defaults to `false` in web-app configuration and is read once by the
  app when an upload is accepted, before staging. Persist the captured
  `ScanRequired` value with the generation in the same transaction as its initial
  status/audit record. If the setting is absent, use its declared default of false,
  meaning `ScanNotRequired`. Reject new uploads with an explicit configuration error
  if a configured value is malformed; never interpret invalid configuration as false.
  If the setting changes during an upload,
  that upload consistently uses its captured value; uploads accepted after the change
  use the new effective value.
- When the captured policy is false, validate and stage the upload in private
  storage, persist it as normally `Available` with scan state `NotRequired`, and write
  an explicit `ScanNotRequired` audit event. Do not create a scan job or outbox
  message. The response and status/audit views distinguish `NotRequired` from
  `Clean`; never label or imply that this generation was scanned.
- When the captured policy is true, quarantine the upload and persist it as
  `PendingScan` with a scan job and outbox record. The dispatcher publishes the
  versioned message to Azure Queue Storage and the Functions trigger processes it as
  described below. A queue outage leaves the durable outbox retryable; the file
  remains unavailable until its matching generation has a clean result and successful
  promotion.
- The worker bases processing and promotion solely on the persisted generation
  policy and job state, not the current `isDocumentScanEnabled` value. Therefore,
  turning the flag false does not pause, cancel, or bypass work already required;
  pending scan-required generations remain unavailable until scanned clean (or
  terminally rejected/failed). Turning the flag true does not retroactively require
  scans for generations already recorded `NotRequired`; it applies to new uploads.
  Remove any listener-disable or dispatch-pause behavior tied to this flag. An absent
  setting uses the declared false default; invalid configuration must be surfaced
  explicitly and must not silently bypass scanning.
- Use Azure Queue Storage to trigger an Azure Functions worker. Persist scan-job and
  outbox state with the document metadata so a queue outage cannot silently lose work.
- Queue messages use a versioned schema containing `messageVersion` and an opaque
  `ScanJobId`; the worker loads the authoritative document ID, file-generation
  number, and opaque storage key from the database. Never put file bytes, user
  filenames, or absolute paths in a queue message.
- Persist an immutable `ScanRequired` policy per file generation, separate from
  availability and scan outcome. For `ScanRequired=false`, record scan state
  `NotRequired`, make the validated generation `Available`, and audit that no scan
  was performed. For `ScanRequired=true`, record `PendingScan`, keep bytes only in
  quarantine, and report “submitted/pending scan”; only a clean result for the
  current generation permits atomic promotion and `Available` status.
- Model availability separately from scan state: a generation can be
  `Available/NotRequired` or `Available/Clean`, but must never conflate those
  outcomes. Persist transitions `PendingScan -> Available/Clean`,
  `PendingScan -> Rejected/Malicious`, or `PendingScan -> Failed` (bounded retries
  exhausted). The scan job/outbox exist only for scan-required generations. Track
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
- Keep the scanner interface and adapter in the worker. A missing scanner, timeout,
  malware result, or unresolved result cannot make the document available. If initial
  persistence fails after staging, clean up the staged payload; if cleanup fails,
  leave it quarantined and schedule restricted orphan cleanup.
- Maintain a separate configurable local recovery copy and manifest for accepted
  document content and metadata. Deletion events prevent restoring a confirmed
  deletion; recovery re-evaluates current authorization.
- Transition schema management from `EnsureCreated` to EF Core migrations with an
  explicit, backed-up path for existing training databases; stabilize current
  time-dependent seed values before producing migrations.

**Configuration and deployment assumptions**: Set
`"isDocumentScanEnabled": false` as the default in the web app configuration. The
web app reads this upload-time policy once per accepted generation; a captured false
value means `NotRequired`, while true creates scan-required work. Deployed Azure app
settings or environment variables may override the default. The worker does not use
this flag to decide whether to consume or skip a persisted job: it processes every
valid scan-required job even if the current upload policy is false. An absent setting
uses the declared false default. Malformed explicit configuration must produce a
visible configuration error and block new uploads rather than silently selecting
`NotRequired`. Configure the Azure Storage
Queue account and queue names, Function worker settings, queue visibility/maximum
delivery policy, retry/backoff settings and poison-queue trigger, scanner
executable/options/timeouts, quarantine cleanup-retention period, SQL connection,
and private upload, quarantine, accepted, and recovery roots outside source control.
Use managed identity for deployed Azure access where available and local
secret/configuration providers for development; never commit credentials. The app
and worker must share database access and stable access to the private quarantine
root. LocalDB is supported only when the app and Functions host run together locally;
a deployed Function cannot depend on a developer's LocalDB or an app-private disk.
Configure deployed storage/SQL networking and permissions explicitly. Azure Queue
Storage and the Function worker are mandatory for the deployed asynchronous scan
path, not optional migration examples.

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
│   └── DocumentActivity.cs          # Audit distinguishes ScanNotRequired from Clean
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
└── appsettings.json                  # isDocumentScanEnabled defaults to false
ContosoDashboard.ScanWorker/
├── Functions/
│   ├── DocumentScanFunction.cs       # Azure Queue Storage trigger
│   └── PoisonScanFunction.cs         # Persist exhausted-retry failure state
├── Services/
│   ├── ScanJobProcessor.cs           # Idempotent claim/scan/promote transitions
│   ├── IDocumentScanner.cs
│   └── LocalDocumentScanner.cs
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

**Structure Decision**: Extend the existing single web project and preserve its
Models/Services/Data/Pages separation. Add the separately deployable
`ContosoDashboard.ScanWorker` Azure Functions project because the requested scan flow
is queue-triggered and asynchronous, plus one test project because no tests currently
exists. The worker reuses the app's document persistence models and private storage
abstraction rather than defining duplicate schemas. Do not add a separate API project.
The queue/worker dependency is an intentional deployment requirement for
scan-required generations, not an offline-only cloud-ready implementation. It does
not gate uploads whose captured policy is `NotRequired`.

**Scan workflow and reliability**:

1. At upload acceptance, the web app reads `isDocumentScanEnabled` once and captures
   `ScanRequired` for the new file generation. It validates size, extension/content
   signature, metadata, and current authorization, then stages the payload under a
   generated private key. A scan-required payload is staged in quarantine; a
   `NotRequired` payload is placed in private accepted storage without scan work.
   Neither is exposed until its metadata/state is committed. A setting change after
   capture does not change this generation's policy.
2. In one database transaction, persist the generation, its captured policy, initial
   scan/availability state, and audit event. If `ScanRequired=false`, record
   `NotRequired`, make the validated generation `Available`, and create no scan job
   or outbox item; report normal availability without saying it is clean-scanned.
   If `ScanRequired=true`, persist `PendingScan`, a scan job, and an outbox record;
   return a per-file pending result. The dispatcher publishes the versioned
   `{ messageVersion, scanJobId }` envelope to Azure Queue Storage and marks the
   outbox item dispatched; dispatch failures remain retryable.
3. The Azure Functions queue trigger loads/claims the job and matching document
   generation, verifies the quarantined object exists, scans it, and conditionally
   persists the outcome. Queue deliveries are at-least-once; all state changes and
   promotion must be idempotent. Persist a bounded processing lease so a crashed
   worker's job can be reclaimed.
4. On `Clean`, promote quarantine content to the accepted root with an atomic
   same-filesystem move and transition the matching scan-required generation to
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
5. Users can discover, preview, or download only `Available` documents, whether the
   generation is explicitly `NotRequired` or `Clean`. User-facing status and audit
   records must preserve that distinction. The uploader
   can query the status of their own scan job to receive eventual per-file completion
   or failure feedback; pending and failed files stay absent from normal document
   search and read endpoints. Administrators may inspect terminal job state.

**Required verification**: Test clean, malicious, indeterminate, timeout, scanner
unavailable, queue outage/outbox replay, duplicate delivery, worker crash/replay,
poison-queue exhaustion, unknown/malformed message, missing quarantine payload,
replacement/stale-generation delivery, and upload response/pending-to-terminal
feedback, including that only the uploader or an administrator can query scan status.
Assert in every scan-required non-clean or incomplete case that normal document
metadata and content are not exposed, and assert that only the current generation
can become available. Separately assert that `NotRequired` generations are
available without being represented as clean-scanned. Include a deployment smoke
test proving the Function can reach its queue, database, scanner, and private
quarantine mount.
Add focused flag/configuration coverage: absent configuration uses the declared
false default and accepts a valid upload as `Available/NotRequired` without creating
scan work; malformed explicit configuration produces a visible error and does not
accept new uploads; true captures `ScanRequired`, stages to quarantine, and creates
the pending job/outbox path. Verify that changing the flag during an upload does not
change its captured generation policy; turning it off after a true-policy upload
cannot bypass, cancel, or promote that pending generation without a clean scan;
turning it on later applies only to new uploads and does not retroactively alter
`NotRequired` generations. Verify worker processing follows persisted job policy even
when the current setting is false, and assert status/API/audit never represent
`NotRequired` as `Clean`. Retain queue outage/outbox replay and normal async flow
coverage.

## Complexity Tracking

The Azure Queue Storage / Azure Functions dependency is justified by the requested
background scan workflow for generations whose captured policy requires scanning,
but is a documented exception to the offline-by-default principle. Project-owner
approval and specification alignment for FR-023 are pre-implementation gates. Do not
claim a `NotRequired` generation was clean-scanned or imply that the scan-required
workflow completes offline.
