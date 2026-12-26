# Research: Document Upload and Management

**Date**: 2026-12-25
**Scope**: Resolve design choices required by the approved feature specification.

## Decision: Local file storage with a private staging area

**Decision**: Store accepted files outside web-accessible paths under a configurable
local root. Generate an opaque unique storage key; keep the original file name only as
display/download metadata. Stage files in a private quarantine directory, enforce server-side size and extension
checks, scan every file, and only then promote clean files to the accepted store.
`isBackgroundScanEnabled=false` scans inline in the upload request; true queues work
for an Azure Functions worker.

**Rationale**: The default profile is offline-first and the feature requires private
filesystem storage. Microsoft ASP.NET Core guidance recommends dedicated
non-web-root upload storage, app-generated filenames, extension and size checks, and
malware scanning before storing uploaded content.

**Alternatives considered**:

- Store documents under `wwwroot`: rejected because static-file middleware can serve
  files without authorization.
- Use submitted names as paths: rejected because names are user-controlled and may
  collide or contain path manipulation.
- Store uploads in a cloud-backed public container: rejected because document content
  must remain private and background queue messages need contain identifiers only.

**Reference**: [Upload files in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-10.0)

## Decision: Required malware scanning with inline and background modes

**Decision**: Define a shared scanner interface and a Windows local-engine adapter
usable by both the web application and background worker. Capture
`isBackgroundScanEnabled` once per file generation; default false scans inline and
returns a final outcome, while true persists a pending job and queues background
processing. In either mode, only a clean result permits availability. Malware,
indeterminate results, timeout, missing scanner, or scanner failure keep the file
unavailable and return an explicit error or terminal status. Use a deterministic fake
scanner in tests.

**Rationale**: File extension, MIME type, and signature validation do not establish
that a file is malware-free. Scanning is mandatory regardless of execution mode. The
project does not include a scanner package or service. Microsoft's MpCmdRun
documentation describes a Windows-only command-line scanner and says it must run in
an elevated command prompt; therefore neither web app nor worker may assume it can
safely launch this tool under its normal process identity. The deployment must verify
an approved local scanning method and its permissions.

**Alternatives considered**:

- Treat extension or MIME validation as a malware scan: rejected; it does not scan
  content.
- Treat the scan-mode flag as a malware-scanning bypass: rejected because every
  uploaded generation must be scanned before availability.
- Run MpCmdRun directly without checking process permissions: rejected because the
  published command-line usage requires elevation, which should not be granted to the
  web application implicitly.
- Make Azure Queue Storage mandatory for every upload: rejected because inline mode
  must remain usable offline without the Function host or queue.

**Deployment limitation**: Both modes require a usable scanner. Inline mode requires
the scanner in the web process environment. Background mode additionally requires
Azure Queue Storage, a running Functions worker, and shared private quarantine access.
If any scanner dependency is unavailable, the affected upload cannot become available;
there is no bypass mode.

**Configuration behavior**: `isBackgroundScanEnabled` defaults to false in
`ContosoDashboard/appsettings.json`. Missing configuration uses false; malformed
explicit values are errors, not a fallback. Capture the chosen mode per generation so
configuration changes affect only later uploads and cannot bypass or strand in-flight
work. Queue messages contain only a schema version and opaque scan-job ID.

**References**:

- [ASP.NET Core file upload security considerations](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-10.0)
- [Use the command line to manage Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus)

## Decision: Recovery copy is local and best-effort, not disaster recovery

**Decision**: For each accepted file, keep a separate local recovery copy and a
validated manifest of the document metadata required for restoration. Recovery is an
administrator-only workflow. Restore the content and metadata only when a valid copy
exists, and evaluate current project, department, role, and share authorization when
access resumes. Preserve a deletion record so old copies cannot resurrect documents
permanently deleted after confirmation. A missing or corrupt copy is an explicit
failure.

**Rationale**: The specification calls for administrator recovery after accidental
loss/corruption but excludes deleted-document recovery and does not define an RTO or
RPO. Local copies maintain offline operation, but cannot protect against loss of the
entire device or storage volume. The UI and docs must not promise off-device recovery.

**Alternatives considered**:

- Use cloud backup: rejected by the offline-only constraint.
- Restore deleted files from any old copy: rejected because confirmed deletion is
  permanent.
- Claim hardware-disaster recovery from another directory on the same device:
  rejected because a single device/volume failure can destroy both copies.

**Operational assumption**: The recovery root is separately configurable and
permissions-restricted. Operators may point it to a separate local volume for better
resilience, but the feature does not require network or cloud storage.

## Decision: Move schema management to EF Core migrations

**Decision**: Add EF Core migrations for existing and new tables. Replace runtime
`EnsureCreated` with migration-based initialization or an explicit migration command.
Provide a documented backup and baseline/adoption procedure for databases previously
created by `EnsureCreated`; never silently delete an existing training database.

**Rationale**: The application currently calls `EnsureCreated`. Microsoft documents
that `EnsureCreated` initializes only an empty schema, does not update an existing
schema, and does not work well alongside migrations. A planned transition is needed
before adding document tables. The current model also seeds several timestamps with
`DateTime.UtcNow`; migration work must make seed values deterministic so model
snapshots do not change on every run.

**Alternatives considered**:

- Keep `EnsureCreated` and expect it to add tables: rejected; it does not update an
  existing database.
- Drop and recreate every existing database without notice: rejected because local
  users may have changed training data.
- Mix `EnsureCreated` and migrations: rejected by EF Core guidance.
- Generate migration snapshots from moving `HasData` timestamps: rejected because
  changing seed values can create spurious migration differences.

**Reference**: [EF Core Create and Drop APIs](https://learn.microsoft.com/en-us/ef/core/managing-schemas/ensure-created)

## Decision: Reuse existing identity, project, department, and notification data

**Decision**: Use integer user/project/task keys consistent with the current model.
Derive current role and department from the database, not caller-supplied values or
stale client state. Reuse `ProjectMember` and project-manager relationships. Treat
`User.Department` as the dynamic department-share group because no Team entity exists.
Extend the notification service/type for document notifications.

**Rationale**: This preserves existing application semantics and allows membership
changes to take effect on the next authorization check. It also avoids introducing a
second team membership source.

**References**: `ContosoDashboard/Models/User.cs`,
`ContosoDashboard/Models/ProjectMember.cs`,
`ContosoDashboard/Services/ProjectService.cs`,
`ContosoDashboard/Services/NotificationService.cs`.

## Decision: Use focused relational and filesystem tests

**Decision**: Add a test project using xUnit and SQLite in-memory for relational
service tests. Use temporary filesystem roots and a fake scanner for deterministic
validation of upload, authorization, deletion, and recovery paths. Run a small
LocalDB/manual acceptance matrix for migration and app-host integration.

**Rationale**: The repository currently has no test project. The feature has important
authorization and data integrity behavior that should not be validated only by UI
smoke tests. SQLite provides relational constraints without requiring LocalDB for
each fast test; LocalDB remains necessary for provider/migration verification.

**Alternatives considered**:

- No tests because none exist: rejected by the project constitution's verification
  principle.
- Test only with EF InMemory: rejected for relational constraint and transaction
  scenarios.
