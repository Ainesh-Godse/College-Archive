# College Archive

A distributable college study-material archive intended to preserve and provide access to academic material and institutional records. It is intended for publication on Git as a long-term reference and portfolio project.

## Status

Requirements and responsibilities have been reviewed and documented. Architecture rules for metadata, File Index, physical storage, versioning, validation, administration, resource protection, and module responsibilities are recorded in [Planning/docs/decisions.md](Planning/docs/decisions.md). Authentication/session handling and selected operational details remain deferred; see [Planning/docs/open-questions.md](Planning/docs/open-questions.md).

No implementation or technology choices have been made yet: language/runtime, framework, database/serialization, and storage backend remain undecided. This repository contains documentation only.

`Planning/college_archive_architecture_summary.txt` is the original source context and predates later amendments recorded in `Planning/docs/`.

## Scope and deployment

- **Domain:** the college-archive domain model — taxonomy/classification fields and roles — remains as previously decided.
- **Distribution:** the software is distributable and not tied to one college deployment. Infrastructure and deployment constraints are editable configuration.
- **Deployment configuration:** includes storage root, allowed media types, coalescing thresholds per logical file type, upload/resource limits, per-principal quotas, monitoring thresholds, alert webhooks/SMTP settings, and backup/export settings. The full configuration schema remains to be specified.
- **No numeric defaults:** numeric limits and thresholds do not have hard-coded defaults; required unset settings cause affected operations to fail closed with a clear configuration error.
- **Administration:** the deployer is the OS-level administrator, controls the host and archive CLI, and decides who has OS-level operator access. The archive provides no application admin account or web-admin workflow.

## Original deployment context

- Fewer than 500 people, including students and faculty.
- One department: CSE.
- Four specialisations: CSE, CSE DS, CSE AI&ML, and CSAM.
- Four-year course structure.
- Core study material has remained largely unchanged for approximately four years.
- Frequent changes mainly concern emails, notices, circulars, timetables, schedules, and similar institutional records.
- Some archived data already exists.
- Ceremonial photographs are handled separately through Google Photos.
- Photographs of notes are converted to PDFs before upload.
- There is no personal project budget; time and learning are available.

## Design process

The agreed design order is:

1. Requirements
2. Responsibilities
3. Modules / subsystems
4. Communication / interfaces
5. Implementation
6. Technology choices

Diagrams in `Planning/` represent backend responsibilities and interactions. Labels such as "Read", "Write", and "Explore" describe operations or interfaces, not necessarily frontend pages, screens, or buttons.

## Roles and authorization

| Category | Student | Class Representative | Staff | OS-level operator (CLI) |
|---|---|---|---|---|
| Notices | View | View | View / upload / update | Delete via CLI, maintenance |
| Academic timetable / calendar | View | View | View / upload / update | Delete via CLI, maintenance |
| Normal timetable | View | View | View / upload / update | Delete via CLI, maintenance |
| Schedules | View | View | View / upload / update | Delete via CLI, maintenance |
| Notes | View | View / upload / update | View / upload / update | Delete via CLI, maintenance |
| PYQs | View | View / upload / update | View / upload / update | Delete via CLI, maintenance |
| Assignments | View | View / upload / update | View / upload / update | Delete via CLI, maintenance |
| Lab | View | View / upload / update | View / upload / update | Delete via CLI, maintenance |
| Other subject material | View | View / upload / update | View / upload / update | Delete via CLI, maintenance |

- `Student`, `Class Representative`, `Staff` are the application roles. `Staff` includes all college staff, teaching and administrative.
- `View` covers browse, search, and download. `Update` creates a new version or replaces the current file according to the versioning rules below.
- Any authorized uploader in a category may update any document in that category. Every version or replacement records the actual contributor.
- References are stored under `Notes` (`material_type = notes`).
- Assignment due-date notices are filed under `Notices` by publication year.
- Explicit deletion is restricted to the OS-level operator through the archive CLI.

## Logical document taxonomy

```text
/
|-> Notices
|-> Academics
    |-> Specialisation
        |-> Year
            |-> Semester
                |-> Subject
                    |-> Notes
                    |-> PYQs
                    |-> Assignments
                    |-> Lab
                    |-> Other subject material
```

Specialisations for the original deployment: CSE, CSE DS, CSE AI&ML, CSAM.

Classification rules:

- Notices are a direct child of the root.
- College-wide circulars and notices are classified by publication year, not by academic year or programme.
- Academic material is classified by specialisation, year, semester, and subject.
- Subject-specific material is grouped under its subject.
- The logical taxonomy is a browsing/display and metadata model. It is not mirrored by the physical storage layout.

## Timetables, calendars, and schedules

1. **Academic timetable / calendar** — one document for the entire college covering all branches and years; published once per academic year; contains the academic year's start and end, examinations, major holidays, and related information; may be revised multiple times before a final version is issued.
2. **Normal timetable** — one timetable per specialisation; published twice yearly when a semester starts; applies to that particular semester; may be revised multiple times before a final version is issued; not reusable across years because faculty availability changes.
3. **Schedules** — includes examination timetables and similar schedules; published before the relevant examinations or events; may change relatively little during their validity period; revisions are preserved.

These three categories are distinct document categories. "Academic Calendar" as an alternative label for "Academic Timetable" was not adopted.

## Metadata and File Index

Common metadata fields for every document version:

```text
document_id           stable identity shared across versions
version_id            identity of this version
title                 human-readable title
original_filename
media_type
size_bytes
checksum_algorithm
checksum_value
contributor           uploader identity for this version/replacement
uploaded_at           timestamp
category              notice | academic_timetable | normal_timetable |
                      schedule | subject_material
material_type         notes | pyqs | assignments | lab | other
                      (required for subject_material only)
```

Classification fields:

| Category | Classification fields |
|---|---|
| Notice | `publication_year` |
| Academic timetable / calendar | `academic_year` |
| Normal timetable | `specialisation`, `academic_year`, `semester` |
| Schedule | `specialisation`, `academic_year`, `semester`, `title`, `publication_date` |
| Subject material | `specialisation`, `year`, `semester`, `subject`, `material_type` |

`checksum_algorithm` is a stored field; the algorithm is not fixed here.

Storage structures:

- **Metadata ledger** — one ledger holds all document/version metadata and tombstones, stored separately from file bytes. Serialization and backend are selected in the technology phase.
- **Current version** — derived from the version chain via `previous_version_id`; there is no mutable current-version pointer.
- **File Index** — minimal authoritative mapping `version_id -> storage_address`, one entry per stored version. It contains no classification metadata, checksum, contributor, or current pointer.
- **Physical storage**:
  - `<storage_root>/<document_id>/<version_id>`
  - `document_id` is an opaque, stable identifier; each logical document has its own directory directly under the storage root.
  - Version files are named exactly `version_id`; the original filename is retained only in metadata.
  - `storage_address` is the relative key `<document_id>/<version_id>` under the configured storage root.

Conceptual read path:

```text
Request -> Authentication / session validation -> Authorization
        -> Metadata lookup / taxonomy query -> resolve version
        -> File Index resolves storage_address -> Storage returns file bytes
        -> Verify checksum before returning bytes
```

Checksum verification happens on every download. A mismatch fails the download and records/reports an integrity error. Search covers metadata and taxonomy filters only (`title`, category, specialisation, year, semester, subject, material type, publication year, contributor, timestamps); no full-text content extraction is required.

## Versioning and retention

**Critical documents** — `Notices` (including circulars and assignment due-date notices), `Academic timetable / calendar`, `Normal timetable`, and `Schedules`:

- Versioned.
- A version's age is fixed from its creation timestamp.
- Coalescing overwrite is allowed only while `now - created_at < threshold`, with `threshold` configurable per logical file type and default `0` (no coalescing until set).
- Within the window, an update keeps the same `version_id` and storage address, atomically replaces the file, and updates the version's metadata (checksum, size, media type, `uploaded_at`, contributor). The File Index entry is unchanged. Intermediate bytes are not retained.
- Outside the window, an update creates a new version with a new `version_id`.
- Maximum 10 versions per logical document. Creating an 11th prunes the oldest version's file and File Index entry, but keeps its metadata record as a tombstone. Retained versions stay indefinitely.

**Study material** — `Notes` (including references), `PYQs`, `Assignments`, `Lab`, `Other`:

- No version history.
- A replacement creates a new version file named with a new `version_id`, then removes the old version file, its File Index entry, and its metadata record atomically with the new record. No tombstone is kept.
- Lab material is handled externally by the MoU university in the original context; its external revision process remains unknown. No assumption about that process is invented; the current file is recorded as it arrives.

These rules explicitly amend the original general no-overwrite invariant and the earlier strict revision-history requirement for PYQs and assignments.

## Validation and uploads

Core validation before staging is promoted:

- Reject zero-byte files.
- Verify required metadata and classification fields are present and valid.
- Require a non-empty title.
- Validate original filename length/control characters.
- Detect media type from file bytes; ensure it matches the declared type and the configured allowed-media-type list.
- Compute checksum.
- Any validation failure rejects the upload with no state change.

Allowed formats are a deployment-configured allowlist. If unset/empty, uploads are rejected until configured.

Duplicate detection: reject an upload only when its bytes exactly match the target logical document's current file. Identical bytes under different logical documents are allowed.

Writes use temporary staging and an atomic single-writer commit across storage, metadata ledger, and File Index. The storage object is written first to a unique address; metadata and index changes then become visible as one unit. Failure/interruption semantics and recovery details remain open (see `Planning/docs/open-questions.md`).

## Authentication and sessions

Authentication and session handling are deliberately set aside for now. Retained context from the original summary:

- There is no application sign-up; users already have college-issued email accounts.
- The authentication mechanism is undecided; college SSO, email OTP, and magic links have been discussed but not adopted, and access to SSO/email infrastructure is unknown.
- Email syntax must not be treated as an infallible role authority.
- Students do not require persistent application profiles; contributor identity and attribution are associated with upload/version records.
- Every authenticated user receives a session with a mandatory, temporarily stored session ID; the system tracks validity/expiry and derives online-user count from valid active sessions rather than a separate counter.

Keep these responsibilities distinct: **Authentication** proves identity; **Session Manager** validates request session state; **Authorization** checks the permission matrix above.

## Administration, maintenance, and backup

- Administrators use an archive-specific CLI tool run from the terminal by the OS-level operator. The tool acquires the single-writer lock and keeps storage, metadata ledger, and File Index consistent. Direct manual editing of archive data is not the supported workflow.
- Administrative deletion is whole-document only: remove all version files and the document directory, remove File Index entries, and mark metadata records as deleted tombstones. `document_id` is never reused.
- Maintenance is report-first: verification reports consistency across storage/metadata/File Index, checks sums, and reports orphans, missing objects, mismatches, and stale staging; automated recovery options are exposed through the CLI after reporting. Exact CLI commands and recovery details remain deferred.
- An in-app backup/export tool is required; its exact design and restore procedure remain deferred.

## Resource limits, monitoring, and abuse protection

Application users may share one OS execution identity, so attribution and limits are tracked per authenticated principal in the application:

- Reject zero-byte files.
- Maximum upload size.
- Per-principal upload rate limit.
- Per-principal total byte quota and file-count quota.
- Archive-wide free-byte and inode monitoring/limits.
- Stale staging cleanup as part of maintenance.

Limits are enforced before staging/promotion and are deployment-configurable with no numeric defaults; missing required limits cause uploads to be refused with a configuration error. Admin override is available through the CLI.

Monitoring tracks free bytes/inodes, staging bytes/files/age, per-principal usage, quota/rate-limit rejections, failed validations, and pending/recovery state. It provides a CLI status report and records warning-log entries when configurable thresholds are crossed. External alert hooks include both configurable HTTP webhook(s) and email via configured SMTP; hook/email delivery failure is logged and never blocks archive operations. Delivery retry/timeout/throttling details remain deferred.

## Modules and interfaces

Responsibility-aligned modules adopted provisionally:

| Module | Responsibility |
|---|---|
| Access Control | Authentication/session (deferred) + authorization against role/category matrix |
| Query / Catalog | Browse, metadata search, document/version lookup, read orchestration |
| Ingest | Upload flow: staging, validation calls, version decision, commit, cleanup |
| Validation | Core metadata/file validation, media sniffing/allowlist, checksum, duplicate check |
| Version Policy | Coalesce vs new version vs study-material replace vs prune-oldest decision |
| Storage | Staging and permanent per-document directories, atomic file operations, reads |
| Metadata Ledger | Single ledger of document/version metadata, version chains, tombstones |
| File Index | `version_id -> storage_address` mapping |
| Commit / Recovery | Single-writer lock, atomic commit across storage/ledger/index, recovery |
| Admin CLI | Whole-document deletion with tombstones, verify/report, recovery options, backup/export/restore |
| Resource Guard | Per-principal rate/size/byte/file-count limits, archive capacity/inode checks |
| Monitoring / Alerting | Threshold warnings, CLI status report, HTTP webhook + email alerts |
| Configuration | Load/validate deployment config; fail closed on missing required settings |

Writes reach Storage, Metadata Ledger, and File Index only through Commit/Recovery under the single-writer lock. Stores are passive and role-agnostic; Access Control runs before any archive operation. Detailed interfaces and failure contracts remain pending deferred failure-semantics deliberation.

## Repository guide

- `Planning/` — original planning material (architecture summary and diagrams, historical source context predating later decisions), with current planning/decision docs under `Planning/docs/`.
- [Planning/docs/requirements.md](Planning/docs/requirements.md) — amended requirements, invariants, and design guardrails.
- [Planning/docs/decisions.md](Planning/docs/decisions.md) — adopted decisions, amendments, and suggestions not adopted.
- [Planning/docs/open-questions.md](Planning/docs/open-questions.md) — deferred and unresolved questions.

### Next architectural step

Continue from requirements and invariants. For each requirement:

1. Identify the responsibility needed to satisfy it.
2. Define the inputs, outputs, and guarantees of that responsibility.
3. Identify which responsibilities need to communicate.
4. Derive module boundaries from those responsibilities.
5. Define interfaces and failure behaviour.
6. Only then select implementation approaches and technologies.

Do not choose a framework, database, or storage product before the relevant responsibilities and interfaces have been sufficiently defined. Resolve the deferred items in `Planning/docs/open-questions.md` before freezing module interfaces.
