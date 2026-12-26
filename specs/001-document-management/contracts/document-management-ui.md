# Document Management UI and File Access Contract

This is an internal browser-facing contract for the Blazor Server application. No
public API integration is introduced. Every route requires cookie authentication and
document-level authorization; role checks in the UI are not a security boundary.

## Pages

| Route | Audience | Behavior |
|---|---|---|
| `/documents` | Authenticated users | List documents the current user uploaded or is currently authorized to access; supports search, filters, sorting, upload, and permitted management actions. |
| `/documents/shared` | Authenticated users | Show documents accessible through current direct-user or department shares. |
| `/projects/{projectId}` | Authorized project members/managers | Include authorized documents associated with the project. |
| `/tasks/{taskId}` | Users authorized for the task | Show related documents and allow attachment/upload only when authorized; use the task's persisted project association. |
| `/admin/documents/reports` | Administrators | Show document type, uploader, and access-activity reports. |
| `/admin/documents/recovery` | Administrators | List eligible recovery copies and provide validated restore actions. |

## File endpoints

| Method and route | Audience | Response |
|---|---|---|
| `GET /documents/{documentId:int}/download` | Any user with current read access | Streams the authorized file as an attachment, with a safe display filename and validated content type. |
| `GET /documents/{documentId:int}/preview` | Any user with current read access; PDF/image only | Streams the authorized file inline with a validated content type and anti-sniffing headers. |

Both endpoints return a non-disclosing not-found/forbidden result when access is not
granted. They MUST NOT accept a filesystem path or storage key from the browser and
MUST re-check current user role, membership, share state, document availability, and
deletion status before opening content. A request never serves files from `wwwroot`.

## Upload behavior

- The authenticated Blazor upload form accepts only the documented allowlist and 25 MB
  per file; server-side validation is authoritative.
- Each file has an independent outcome. A clean scan and successful persistence are
  required before showing a success state.
- With `isBackgroundScanEnabled=false`, the upload request scans each private staged
  file inline and returns its final result; it must not report success before a clean
  scan and persistence complete.
- With `isBackgroundScanEnabled=true`, the upload response identifies the file as
  pending scan. The uploader may query its status; the UI reports success only after
  the background worker records a clean result and the file is promoted.
- Scanner unavailable, scan timeout/failure/indeterminate result, detected malware,
  unsupported content, oversize, storage failure, or database failure returns a clear
  per-file error or terminal failure and does not expose the file.
- The upload-time execution mode is fixed for that file generation; configuration
  changes affect only later uploads. A clean scan is required in both modes.
- The client cannot choose `UploadedByUserId`, scan result, storage key, or access
  grants; the server derives these from trusted state and current records.

## Authorization summary

- Owners can edit/replace/delete and share their own documents.
- Team leads can manage documents uploaded by their current department/team members as
  defined by the spec; project managers can manage documents in their projects.
- Administrators have document administration and recovery privileges. Only
  administrators revoke a share.
- Project/task membership, direct user shares, and current department shares grant
  access according to the specification. A revoked grant does not remove independent
  access.
- Any report, export, preview, or download must use the same current authorization
  rules as document lists.
