# Tasks: Document Upload and Management

**Input**: Design documents from `/specs/001-document-management/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are included because the implementation plan requires focused automated coverage of validation, authorization, persistence, scan, queue, worker, and recovery behavior.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish scope, obtain required approvals, and create the project/test/worker structure.

- [ ] T001 Resolve and record project-owner approval for the opt-in Azure background-scan deployment profile and verify its offline/constitution exception is accurately scoped in `specs/001-document-management/spec.md` and `specs/001-document-management/plan.md` before enabling that profile
- [ ] T002 Verify `spec.md`, `plan.md`, `research.md`, `data-model.md`, `quickstart.md`, and `contracts/document-management-ui.md` consistently require a clean scan in both inline and background modes before implementation
- [ ] T003 Create the shared scanner library `ContosoDashboard.DocumentScanning/ContosoDashboard.DocumentScanning.csproj` and the Azure Functions isolated-worker project `ContosoDashboard.ScanWorker/ContosoDashboard.ScanWorker.csproj`
- [ ] T004 [P] Create the xUnit test project `ContosoDashboard.Tests/ContosoDashboard.Tests.csproj` with web, shared scanner, and Azure Functions worker references plus EF SQLite and Azure Queue test dependencies
- [ ] T005 [P] Add Azure Storage Queue client packages and scan-worker package references in `ContosoDashboard/ContosoDashboard.csproj` and `ContosoDashboard.ScanWorker/ContosoDashboard.ScanWorker.csproj`
- [ ] T006 [P] Configure solution and project references in `ContosoDashboard.sln` and project files so the web app, shared scanner library, worker, and test project compile together
- [ ] T007 [P] Add `"isBackgroundScanEnabled": false` to `ContosoDashboard/appsettings.json`, private storage roots to the web configuration, and background worker/queue settings to `ContosoDashboard.ScanWorker/appsettings.json`
- [ ] T008 [P] Add ignored local upload, quarantine, accepted, recovery, and test output directories in `.gitignore` and document operator setup in `specs/001-document-management/quickstart.md`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Create persistence, migration, storage, authorization, configuration, and asynchronous scan infrastructure required by every user story.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T009 Stabilize time-dependent seed values in `ContosoDashboard/Data/ApplicationDbContext.cs` and replace `EnsureCreated` with EF Core migration initialization or an explicit migration command in `ContosoDashboard/Program.cs`
- [ ] T010 [P] Create the baseline/adoption EF Core migration and snapshot under `ContosoDashboard/Data/Migrations/` for existing LocalDB databases without deleting existing users, projects, tasks, or seed data
- [ ] T011 [P] Add document entity properties and constraints in `ContosoDashboard/Models/Document.cs` and `ContosoDashboard/Data/ApplicationDbContext.cs` for data-model.md fields: `Document.DocumentId`, `Document.Title`, `Document.Description`, `Document.Category`, `Document.OriginalFileName`, `Document.StorageKey`, `Document.ContentType`, `Document.FileSizeBytes`, `Document.UploadedAtUtc`, `Document.UploadedByUserId`, `Document.ProjectId`, `Document.TaskId`, `Document.ScanExecutionMode`, `Document.AvailabilityState`, `Document.ScanState`, `Document.ScanProvider`, `Document.ScannedAtUtc`, and `Document.GenerationNumber`
- [ ] T012 [P] Add `DocumentTag` with the unique normalized `(DocumentId, Tag)` constraint and data-model.md fields `DocumentTag.DocumentTagId`, `DocumentTag.DocumentId`, and `DocumentTag.Tag` in `ContosoDashboard/Models/DocumentTag.cs` and `ContosoDashboard/Data/ApplicationDbContext.cs`
- [ ] T013 [P] Add `DocumentShare` with exactly-one-target and revocation fields from data-model.md: `DocumentShare.DocumentShareId`, `DocumentShare.DocumentId`, `DocumentShare.RecipientUserId`, `DocumentShare.Department`, `DocumentShare.SharedByUserId`, `DocumentShare.SharedAtUtc`, `DocumentShare.RevokedByUserId`, and `DocumentShare.RevokedAtUtc` in `ContosoDashboard/Models/DocumentShare.cs`
- [ ] T014 [P] Add append-only `DocumentActivity` fields from data-model.md: `DocumentActivity.DocumentActivityId`, `DocumentActivity.DocumentId`, `DocumentActivity.ActorUserId`, `DocumentActivity.Action`, `DocumentActivity.OccurredAtUtc`, `DocumentActivity.TargetType`, and `DocumentActivity.Details` in `ContosoDashboard/Models/DocumentActivity.cs`
- [ ] T015 [P] Add immutable per-generation `ScanExecutionMode` and availability/scan outcome enums in `ContosoDashboard/Models/Document.cs`, including `GenerationNumber`, `AvailabilityState`, `ScanState`, and nullable provider/result timestamps
- [ ] T016 [P] Add `DocumentScanJob` and `ScanOutboxMessage` models with stable job ID, generation, dispatch state, attempt/lease/timestamp fields, and poison/terminal state in `ContosoDashboard/Models/DocumentScanJob.cs` and `ContosoDashboard/Models/ScanOutboxMessage.cs`
- [ ] T017 [P] Add database indexes for document uploads/projects/tasks/categories/tags/shares/activity and a unique index on `Document.StorageKey` in `ContosoDashboard/Data/ApplicationDbContext.cs`
- [ ] T018 [P] Implement strict `isBackgroundScanEnabled` configuration binding in `ContosoDashboard/Services/DocumentScanConfiguration.cs`: absent means false/inline; malformed explicit values surface a configuration error
- [ ] T019 [P] Implement focused interfaces `IFileStorageService`, shared `IDocumentScanner`, `IScanQueuePublisher`, and `IDocumentRecoveryService`, plus the configured local scanner adapter in `ContosoDashboard.DocumentScanning/` and private quarantine/accepted/recovery operations in the web project
- [ ] T020 Implement local private filesystem storage and safe opaque-key operations in `ContosoDashboard/Services/LocalFileStorageService.cs`, including staging, promotion, atomic replace, deletion, recovery copy, and restricted orphan cleanup
- [ ] T021 [P] Implement Azure Queue publication and versioned `{ messageVersion, scanJobId }` payloads in `ContosoDashboard/Services/AzureQueueScanPublisher.cs`; keep file bytes and paths out of queue messages
- [ ] T022 Implement transactional durable scan outbox dispatch/retry in `ContosoDashboard/Services/ScanOutboxDispatcher.cs` and register it with bounded retry in `ContosoDashboard/Program.cs`
- [ ] T023 [P] Implement current-record authorization helpers in `ContosoDashboard/Services/DocumentAuthorizationService.cs` for owner, administrator, team lead, project manager, project/task membership, direct share, and current department share access
- [ ] T024 [P] Add authorization-checked `GET /documents/{documentId:int}/download` and preview endpoints in `ContosoDashboard/Program.cs`, never serving paths from `wwwroot`
- [ ] T025 [P] Implement a background scan-job processor and isolated worker host in `ContosoDashboard.ScanWorker/Services/ScanJobProcessor.cs`, `ContosoDashboard.ScanWorker/Program.cs`, and `ContosoDashboard.ScanWorker/host.json`
- [ ] T026 [P] Implement Azure Queue and poison triggers in `ContosoDashboard.ScanWorker/Functions/DocumentScanFunction.cs` and `ContosoDashboard.ScanWorker/Functions/PoisonScanFunction.cs`, referencing the shared scanner contract and adapter from `ContosoDashboard.DocumentScanning/`
- [ ] T027 [P] Add test host setup with SQLite in-memory, temporary private roots, fake shared scanner, and queue-compatible test configuration in `ContosoDashboard.Tests/TestHost.cs`, `ContosoDashboard.Tests/TestDbContext.cs`, and `ContosoDashboard.Tests/ContosoDashboard.Tests.csproj`
- [ ] T028 [P] Add migration/adoption tests and existing-data preservation checks in `ContosoDashboard.Tests/Services/MigrationTests.cs`
- [ ] T029 [P] Add data-model constraint tests covering `Document.Title` 255 characters, `Document.Description` 2,000 characters, category allowlist, `Document.FileSizeBytes` 25 MiB maximum, storage key uniqueness, and normalized tags in `ContosoDashboard.Tests/Services/DocumentConstraintTests.cs`
- [ ] T030 [P] Add authorization matrix tests for owner/admin/team lead/project manager/project/direct share/current department/revoked share behavior in `ContosoDashboard.Tests/Services/DocumentAuthorizationTests.cs`

**Checkpoint**: Foundation ready; migrations, private storage, authorization, configuration, and scan/outbox/worker infrastructure are complete.

---

## Phase 3: User Story 1 - Upload and Organize Documents (Priority: P1) 🎯 MVP

**Goal**: Authenticated employees can upload, validate and scan every file inline or in the background according to configuration, then list, sort, filter, and safely isolate accepted documents.

**Independent Test**: Upload supported and invalid files as an authenticated user, verify per-file outcomes and private availability, then verify list sorting/filtering and private-document isolation.

### Tests for User Story 1

- [ ] T031 [P] [US1] Add scan-mode configuration tests for absent=false/inline default, malformed explicit configuration, both mode captures, and immutable generation policy in `ContosoDashboard.Tests/Services/DocumentScanConfigurationTests.cs`
- [ ] T032 [P] [US1] Add upload validation/persistence tests for allowlisted content, 25 MiB boundary, title/category, and independent batch outcomes in `ContosoDashboard.Tests/Services/DocumentUploadTests.cs`
- [ ] T033 [P] [US1] Add inline/background mode, synchronous response, mandatory clean-before-available, background-job absence/presence, pending/unavailable, malicious, timeout, scanner-unavailable, failed, and stale-generation tests in `ContosoDashboard.Tests/Services/DocumentScanStateTests.cs`
- [ ] T034 [P] [US1] Add list/filter/sort authorization tests for 500-document scale and private-document isolation in `ContosoDashboard.Tests/Services/DocumentListTests.cs`

### Implementation for User Story 1

- [ ] T035 [US1] Implement server-authoritative metadata validation in `ContosoDashboard/Services/DocumentService.cs` from data-model.md for `Document.Title`, `Document.Description`, `Document.Category`, `Document.OriginalFileName`, `Document.ContentType`, and `Document.FileSizeBytes`
- [ ] T036 [P] [US1] Implement allowlist and content-signature validation, GUID storage-key generation, private staging, and 25 MiB streaming limits in `ContosoDashboard/Services/DocumentUploadValidator.cs` and `ContosoDashboard/Services/LocalFileStorageService.cs`
- [ ] T037 [US1] Capture `isBackgroundScanEnabled` once during upload acceptance and persist immutable `ScanExecutionMode` per generation in `ContosoDashboard/Services/DocumentService.cs`; malformed explicit configuration must error
- [ ] T038 [US1] Implement the false/inline upload path in `ContosoDashboard/Services/DocumentService.cs`: validate, quarantine, synchronously scan through the shared scanner, promote/persist only when clean, return the final per-file result, and create no queue job/outbox
- [ ] T039 [US1] Implement the true/background upload path in `ContosoDashboard/Services/DocumentService.cs`: quarantine bytes, persist `PendingScan` with generation/job/outbox, and return “submitted/pending scan” without exposing metadata
- [ ] T040 [US1] Implement rollback/orphan cleanup for staging, database, and promotion partial failures in `ContosoDashboard/Services/DocumentService.cs` and `ContosoDashboard/Services/LocalFileStorageService.cs`
- [ ] T041 [US1] Implement malicious/indeterminate/failed background worker transitions and atomic quarantine promotion in `ContosoDashboard.ScanWorker/Services/ScanJobProcessor.cs`; only a generation-matched clean result becomes available
- [ ] T042 [P] [US1] Implement background scan-job status query in `ContosoDashboard/Services/DocumentService.cs`, restricted to uploader or administrator and always excluding pending/rejected/failed document content
- [ ] T043 [US1] Implement document list, sorting, category/project/date filters, and five-recent-document query in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T044 [P] [US1] Build the upload form and per-file progress/error UI in `ContosoDashboard/Pages/Documents.razor`, with no more than three initiation actions
- [ ] T045 [P] [US1] Build document list/filter/sort UI and distinct pending/rejected/failed status presentation in `ContosoDashboard/Pages/Documents.razor`
- [ ] T046 [US1] Register document page navigation and services/endpoints in `ContosoDashboard/Program.cs` and `ContosoDashboard/Shared/NavMenu.razor`

**Checkpoint**: User Story 1 works independently: only clean-scanned uploads become available; inline uploads return final results, background uploads may remain pending, and invalid/pending/rejected/failed files remain unavailable.

---

## Phase 4: User Story 2 - Collaborate on Project and Task Documents (Priority: P1)

**Goal**: Project and task documents are associated with the actual project and visible only to authorized members/managers.

**Independent Test**: Upload/view project and task documents as members, and verify non-members and unrelated users receive no metadata or content.

### Tests for User Story 2

- [ ] T047 [P] [US2] Add project/task association and authorization tests in `ContosoDashboard.Tests/Services/ProjectDocumentTests.cs`
- [ ] T048 [P] [US2] Add project/task UI and direct-object-access tests in `ContosoDashboard.Tests/Endpoints/ProjectTaskDocumentEndpointTests.cs`

### Implementation for User Story 2

- [ ] T049 [US2] Resolve and validate `Document.ProjectId` and `Document.TaskId` relationships from trusted project/task records in `ContosoDashboard/Services/DocumentService.cs`; a task must use its actual project
- [ ] T050 [US2] Implement project-document query and upload authorization in `ContosoDashboard/Services/DocumentService.cs` using current project membership and project-manager records
- [ ] T051 [US2] Implement task-document attachment/upload association in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T052 [P] [US2] Update project document sections and actions in `ContosoDashboard/Pages/ProjectDetails.razor`
- [ ] T053 [P] [US2] Update task document sections and actions in `ContosoDashboard/Pages/Tasks.razor`

**Checkpoint**: User Story 2 works independently with project/task membership enforced for document discovery and direct file access.

---

## Phase 5: User Story 3 - Find, Preview, and Manage Documents (Priority: P1)

**Goal**: Authorized users can search, preview/download, edit, replace, and delete their current documents without exposing unrelated or unavailable content.

**Independent Test**: Search authorized documents, preview/download, and verify edit/replacement/deletion permissions and confirmed-deletion permanence.

### Tests for User Story 3

- [ ] T054 [P] [US3] Add authorized search/filter tests for title, description, tag, uploader, project, and no-disclosure behavior in `ContosoDashboard.Tests/Services/DocumentSearchTests.cs`
- [ ] T055 [P] [US3] Add preview/download/edit/replace/delete authorization tests in `ContosoDashboard.Tests/Endpoints/DocumentFileAccessTests.cs`
- [ ] T056 [P] [US3] Add replacement failure and one-current-file tests in `ContosoDashboard.Tests/Services/DocumentReplacementTests.cs`

### Implementation for User Story 3

- [ ] T057 [US3] Implement authorized search and `DocumentTag.Tag` matching in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T058 [US3] Implement preview/download behavior and re-check availability/current authorization in `ContosoDashboard/Program.cs`
- [ ] T059 [US3] Implement owner/team-lead/project-manager/admin edit and replacement rules in `ContosoDashboard/Services/DocumentService.cs`, without creating version history
- [ ] T060 [US3] Implement confirmed deletion, active-file/recovery-copy removal, deletion tombstone, and audit record in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T061 [P] [US3] Build search and document management actions in `ContosoDashboard/Pages/Documents.razor`
- [ ] T062 [P] [US3] Ensure preview uses validated PDF/image content types and anti-sniffing headers in `ContosoDashboard/Pages/Documents.razor` and `ContosoDashboard/Program.cs`

**Checkpoint**: User Story 3 works independently: only available authorized documents can be found/read/managed, replacements keep one current file, and confirmed deletions stay absent.

---

## Phase 6: User Story 4 - Share Documents and Receive Updates (Priority: P2)

**Goal**: Owners can share with users/departments, recipients receive in-app notifications, and only administrators can revoke shares.

**Independent Test**: Share to a user and department, verify notifications/access changes, revoke as administrator, and verify unrelated users remain denied.

### Tests for User Story 4

- [ ] T063 [P] [US4] Add direct/department share and revocation tests in `ContosoDashboard.Tests/Services/DocumentShareTests.cs`
- [ ] T064 [P] [US4] Add project notification and authorization tests in `ContosoDashboard.Tests/Services/DocumentNotificationTests.cs`

### Implementation for User Story 4

- [ ] T065 [US4] Implement owner-only direct-user/department sharing and exact-one-target validation in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T066 [US4] Implement current department membership evaluation and administrator-only share revocation in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T067 [US4] Implement Shared with Me and add notification delivery for document shares/project additions in `ContosoDashboard/Pages/SharedDocuments.razor` and `ContosoDashboard/Services/NotificationService.cs`
- [ ] T068 [P] [US4] Record sharing, revocation, independent-access preservation, and notification activity in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: User Story 4 works independently with dynamic department grants, owner sharing, administrator revocation, and recipient notifications.

---

## Phase 7: User Story 5 - Recent Activity and Audit Reports (Priority: P2)

**Goal**: Users see dashboard document totals/recent uploads and administrators can review audit activity and reports.

**Independent Test**: Create document activity and verify the dashboard widget/count and administrator reports reflect uploads, reads, edits, shares, revocations, deletions, and restorations.

### Tests for User Story 5

- [ ] T069 [P] [US5] Add dashboard and audit/report tests in `ContosoDashboard.Tests/Services/DocumentDashboardTests.cs` and `ContosoDashboard.Tests/Services/DocumentReportTests.cs`
- [ ] T070 [P] [US5] Add administrator-only report/recent-activity endpoint tests in `ContosoDashboard.Tests/Endpoints/DocumentReportTests.cs`

### Implementation for User Story 5

- [ ] T071 [US5] Add the five-recent-document and document-count dashboard queries in `ContosoDashboard/Services/DashboardService.cs`
- [ ] T072 [US5] Append upload/download/preview/edit/replace/delete/share/revoke/recovery events to `DocumentActivity` in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T073 [US5] Implement administrator document type/uploader/access-pattern reports in `ContosoDashboard/Services/DocumentReportService.cs`
- [ ] T074 [P] [US5] Add dashboard document widgets in `ContosoDashboard/Pages/Index.razor`
- [ ] T075 [P] [US5] Add administrator activity/report UI in `ContosoDashboard/Pages/DocumentReports.razor`

**Checkpoint**: User Story 5 works independently with accurate recent/count dashboard data and administrator audit/report views.

---

## Phase 8: User Story 6 - Restore Documents After Storage Failure (Priority: P2)

**Goal**: Administrators restore valid retained content and metadata, while permanently deleted documents remain permanently unavailable.

**Independent Test**: Corrupt/delete active content, restore a valid copy, and verify metadata/current authorization; verify missing/corrupt copies and tombstones fail safely.

### Tests for User Story 6

- [ ] T076 [P] [US6] Add recovery manifest and deletion-tombstone tests in `ContosoDashboard.Tests/Services/DocumentRecoveryTests.cs`
- [ ] T077 [P] [US6] Add administrator-only recovery endpoint/UI tests in `ContosoDashboard.Tests/Endpoints/DocumentRecoveryTests.cs`

### Implementation for User Story 6

- [ ] T078 [US6] Implement recovery copy and validated manifest creation for accepted documents in `ContosoDashboard/Services/LocalDocumentRecoveryService.cs`
- [ ] T079 [US6] Implement administrator restore with metadata validation, content integrity verification, current authorization recomputation, and no-deleted-tombstone restore in `ContosoDashboard/Services/LocalDocumentRecoveryService.cs`
- [ ] T080 [US6] Record restoration activity and explicit missing/corrupt-copy failure results in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T081 [P] [US6] Add administrator recovery UI in `ContosoDashboard/Pages/DocumentRecovery.razor`

**Checkpoint**: User Story 6 works independently: retained documents restore safely and permanently deleted documents cannot be revived.

---

## Phase 9: Worker Reliability, Security, and Cross-Cutting Validation

**Purpose**: Complete queue/worker reliability, security, performance, accessibility, migration, and deployment validation across stories.

- [ ] T082 [P] Add outbox replay and queue outage tests in `ContosoDashboard.Tests/Queue/ScanOutboxTests.cs`
- [ ] T083 [P] Add duplicate delivery, worker lease/replay, stale-generation, and idempotent terminal-state tests in `ContosoDashboard.Tests/ScanWorker/ScanJobProcessorTests.cs`
- [ ] T084 [P] Add malicious, indeterminate, timeout, scanner unavailable, poison, unknown-version, missing-payload, and cleanup-retention tests in `ContosoDashboard.Tests/ScanWorker/ScanOutcomeTests.cs`
- [ ] T085 [P] Add inline/background mode-change, immutable generation mode, synchronous completion, and worker-policy independence tests in `ContosoDashboard.Tests/ScanWorker/DocumentScanPolicyTests.cs`
- [ ] T086 Implement stable scan-job claiming, expiring leases, generation checks, conditional transitions, and duplicate/terminal no-ops in `ContosoDashboard.ScanWorker/Services/ScanJobProcessor.cs`
- [ ] T087 Implement bounded indeterminate/transient retry, malicious terminal rejection, exhausted poison failure, and restricted payload cleanup in `ContosoDashboard.ScanWorker/Functions/DocumentScanFunction.cs` and `ContosoDashboard.ScanWorker/Functions/PoisonScanFunction.cs`
- [ ] T088 [P] Configure queue visibility, maximum delivery, retry/backoff, poison trigger, scanner timeout, cleanup retention, and private-root settings in `ContosoDashboard.ScanWorker/host.json` and `ContosoDashboard.ScanWorker/appsettings.json`
- [ ] T089 [P] Add ASP.NET Core test-host tests for every file endpoint, non-disclosing forbidden/not-found responses, anti-sniffing headers, and private-path non-disclosure in `ContosoDashboard.Tests/Endpoints/DocumentFileAccessTests.cs`
- [ ] T090 [P] Add performance and scale checks for 500-document lists, authorized searches, and 25 MiB upload/preview targets in `ContosoDashboard.Tests/Performance/DocumentPerformanceTests.cs`
- [ ] T091 [P] Add background-mode Azure deployment smoke/manual verification instructions for queue, database, scanner, and shared quarantine mount in `specs/001-document-management/quickstart.md`
- [ ] T092 [P] Review UI labels/status text for synchronous final outcomes and background pending/clean/rejected/failed states; keep all non-clean states unavailable in `ContosoDashboard/Pages/Documents.razor` and `ContosoDashboard/Pages/SharedDocuments.razor`
- [ ] T093 [P] Review and document backup, migration, rollback, private-root permissions, recovery limitations, and secret/configuration handling in `specs/001-document-management/quickstart.md`
- [ ] T094 Run build and test validation, update affected documentation, and remove only rejected/failed staging payloads or temporary test artifacts in `ContosoDashboard/`, `ContosoDashboard.ScanWorker/`, `ContosoDashboard.Tests/`, and `specs/001-document-management/quickstart.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 is a consistency gate; T001 is required before enabling the Azure background deployment profile.
- **Foundational (Phase 2)**: Depends on Setup and blocks every user story.
- **User Stories (Phases 3-8)**: Depend on Foundational completion. They may proceed in parallel after that phase.
- **Worker Reliability (Phase 9)**: Depends on the foundational worker/outbox implementation and relevant user-story upload/worker tasks.
- **Polish/validation**: Final phase is complete after all desired stories and worker reliability tasks pass.

### User Story Dependencies

- **US1 (P1)**: No dependency on later stories; MVP foundation.
- **US2 (P1)**: Uses US1 document primitives and authorization; can be delivered after foundational infrastructure, but independently testable.
- **US3 (P1)**: Uses US1 and US2 associations; independently testable for search/preview/manage behavior.
- **US4 (P2)**: Uses US1 documents and authorization; share/revoke behavior can be tested independently.
- **US5 (P2)**: Uses US1 document/activity records and administrator authorization.
- **US6 (P2)**: Uses US1 accepted files, deletion tombstones, and administrator authorization.

### Within Each User Story

- Tests must be written and fail before implementation for the story.
- Models and constraints before services.
- Services before pages/endpoints.
- Core implementation before integration and story checkpoint.
- Inline outcome handling and background worker outcome/lease behavior must precede the upload-state UI checkpoint.

---

## Parallel Opportunities

- T003-T008 in Setup can run after cross-artifact consistency; background deployment configuration can be enabled after T001 approval.
- T009-T030 in Foundation: migration, models, storage interfaces, authorization, worker host, and test setup may run in parallel once schema ownership is assigned.
- In US1, T031-T034 tests can run in parallel; T036, T042, T044, and T045 are independent file-level work where marked.
- In US2, project/task tests and page updates can run independently once shared document services exist.
- In US3, search, file access, replacement, and UI tasks can proceed in parallel after T057-T060 define the service contracts.
- In US4-US6, independent test, service, and UI tasks can proceed in parallel within their phases.
- T082-T085 worker tests can run in parallel.

## Parallel Example: User Story 1

```text
Launch T031, T032, T033, and T034 together for upload/configuration/state/list tests.
Launch T036, T042, T044, and T045 after foundational interfaces exist.
Complete T035-T041 before finalizing T043/T046 integration checkpoints.
```

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete T001-T030, including approval/alignment gates and foundational infrastructure.
2. Complete T031-T046 for User Story 1.
3. **STOP and VALIDATE**: test inline synchronous completion, background pending-to-terminal behavior, non-clean invisibility, list/filter/sort, and private file access.
4. Verify default false uses inline scanning. Enable the Azure background deployment only after T001 approval and queue/worker smoke tests.

### Incremental Delivery

1. Setup + Foundation (T001-T030) produces migration, storage, authorization, queue, and worker readiness.
2. Add US1 (T031-T046) to deliver the MVP document upload/list workflow.
3. Add US2 (T047-T053), US3 (T054-T062), US4 (T063-T068), US5 (T069-T075), and US6 (T076-T081) in priority order.
4. Finish Phase 9 worker reliability and cross-cutting validation.

### Parallel Team Strategy

1. Team completes Setup and Foundational together; obtain T001 approval before enabling background deployment.
2. Developer A: US1 plus worker policy/outcome integration.
3. Developer B: US2 and US3 project/task/search/manage UI.
4. Developer C: US4-US6 sharing, dashboard/reporting, and recovery.
5. Complete Phase 9 reliability/security validation before final review.

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to a specific user story for traceability
- Each user story is independently completable and testable
- Every file generation must be scanned; pending/rejected/failed generations remain unavailable and absent from normal document lists/search/read endpoints
- Malformed explicit scan-mode configuration must fail visibly; only absence uses the false/inline default
- Worker processing follows persisted generation mode/job state, not the current flag
