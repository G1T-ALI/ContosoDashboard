# Quickstart: Document Upload and Management

This guide validates the feature after implementation. It does not certify the
training application for production use.

## Prerequisites

- Windows development environment with .NET 10 SDK and SQL Server LocalDB.
- Repository restored and built.
- A configured local malware scanner accessible to the web application. If the
  scanner cannot return a clean result, uploads remain unavailable.
- `ContosoDashboard/appsettings.json` defaults `isBackgroundScanEnabled` to `false`.
  Set it to `true` only when Azure Queue Storage, the Functions worker, and shared
  private quarantine access are configured.
- Writable, access-restricted local upload and recovery directories outside
  `wwwroot`; neither directory is committed to source control.
- A backup of any existing LocalDB data before adopting EF migrations.

## Setup and start

1. Review the migration/adoption instructions in the implementation documentation.
   Back up the existing `ContosoDashboard` LocalDB before applying schema changes.
2. Set `isBackgroundScanEnabled` and the private upload/quarantine/accepted/recovery
   roots and scanner configuration using local configuration or environment
   variables. Keep the flag false for offline inline scanning; malformed explicit
   values must surface as configuration errors, not fall back to another mode. For
   background mode, obtain approval for the Azure deployment profile, then configure
   the Queue connection, queue names, Functions host, and shared quarantine mount for
   both processes. Do not put uploaded content under `wwwroot`.
3. From the repository root, restore and build:

   ```powershell
   dotnet restore .\ContosoDashboard.sln
   dotnet build .\ContosoDashboard.sln
   ```

4. Run automated tests:

   ```powershell
   dotnet test .\ContosoDashboard.Tests\ContosoDashboard.Tests.csproj
   ```

5. Start the app:

   ```powershell
   dotnet run --project .\ContosoDashboard\ContosoDashboard.csproj
   ```

6. Open the reported local URL and log in using one of the training users in
   `README.md`.

## Validation scenarios

### Upload and validation

1. With `isBackgroundScanEnabled=false`, upload a clean PDF under 25 MB with title,
   category, tags, and project. Confirm the request returns only after scanning and
   successful persistence; verify the file appears as available.
2. With `isBackgroundScanEnabled=true`, upload a clean PDF and confirm the response
   reports pending. Verify it is absent from normal lists, search, preview, and
   download until the Azure Queue-triggered Function scans it clean and promotes it.
3. Confirm changing the setting affects only new uploads; in-flight inline work
   completes inline and queued background jobs continue even if the flag is turned
   off.
4. Verify queue messages contain only the version and opaque scan-job ID, not file
   bytes, original filenames, or filesystem paths.
5. Verify the file exists only in configured private locations and cannot be fetched
   by guessing its filesystem path.
6. Attempt an unsupported extension, a file over 25 MB, and a scanner test payload
   recognized as malicious. Each must be rejected with clear feedback, and no
   rejected content may be available through a document view or download.
7. Remove or misconfigure the scanner and verify both modes fail closed with a
   visible scanner error. In background mode, separately stop the queue/worker and
   verify files remain pending and unavailable until retry or terminal failure.

### Search, preview, and authorization

1. Search by title, description, tag, uploader, and project. Check category/project
   filters and each supported sort.
2. Preview an authorized PDF and image; download other allowed formats.
3. Sign in as a project member, an unrelated employee, a team lead, a project manager,
   and an administrator. Verify every list, search, preview, download, edit, replace,
   and delete action is authorized server-side.
4. Change a user's department and repeat a department-share check. Access must follow
   current department membership.
5. Revoke a direct-user share and a department share as an administrator. Verify
   access through the revoked grant ends immediately, while independent project or
   role-based access remains unchanged. Verify a non-administrator cannot revoke.

### Persistence, failure handling, and recovery

1. Force database persistence to fail after an inline clean scan; verify staged and
   accepted files are cleaned up and no document record is reported as successful.
2. Replace a file with a valid scanned file, then try a rejected replacement; the
   previously accepted file must remain intact after a rejected replacement.
3. Restore a retained document after simulated content loss. Verify metadata and
   content are restored, current authorization applies, and the activity is audited.
4. Confirm deletion and verify active content and its recovery copy are removed.
   Verify recovery cannot restore that document, even from an older copy.
5. Corrupt or remove a recovery copy and verify restore reports failure without
   returning a success result.
6. Apply migrations to a fresh LocalDB and to a backed-up existing training database.
   Confirm existing users, projects, tasks, and seeded records are preserved.

## Expected results

- No unauthorized user can discover document metadata or content.
- Rejected uploads and failed persistence are not exposed as documents.
- Each download/preview request re-checks authorization; storage paths remain private.
- Upload, list, search, and preview meet the response targets in the specification
  under the documented local test conditions.
- Recovery succeeds only from a valid available recovery copy and never revives a
  confirmed deletion.
