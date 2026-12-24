# Decision Log

Source: `Planning/college_archive_architecture_summary.txt` plus decisions made during the open-question review. The original summary is historical context; amendments below supersede it where they conflict.

## Adopted decisions from the original architecture summary

| # | Decision | Current status |
|---|----------|----------------|
| D1 | The logical taxonomy is rooted at `Notices` and `Academics`. | Active |
| D2 | Four specialisations (CSE, CSE DS, CSE AI&ML, CSAM) and a four-year academic structure. | Active as original-deployment domain context |
| D3 | Notices are classified by publication year. | Active |
| D4 | Academic timetable/calendar, normal timetable, and schedules are distinct document categories. | Active |
| D5 | No application sign-up; users already have college-issued email accounts. | Retained context; auth deferred |
| D6 | Students do not need persistent application profiles. | Active |
| D7 | Every authenticated user receives a session ID. | Retained context; session design deferred |
| D8 | The session mechanism supports session validity/expiry and online-user counts. | Retained context; session design deferred |
| D9 | The administrator operates outside the application through the host OS; only the OS-level administrator explicitly deletes; no web-admin account or workflow. | Active, clarified/amended by D15, D19, D39, D40 |
| D10 | "File Index" is retained as the name for the authoritative storage-address mapping. | Active |
| D11 | Existing files must not be silently overwritten; updates create a new version where revision history is required. | Amended by D34, D38, D40 |
| D12 | The design order is Requirements → Responsibilities → Modules / subsystems → Communication / interfaces → Implementation → Technology choices. | Active |
| D13 | The logical taxonomy and physical storage layout remain distinct unless a concrete requirement justifies coupling them. | Active; physical layout set by D32 |

## Scope, deployment, and administration

| # | Decision |
|---|----------|
| D14 | The project is distributable software, no longer dedicated to one college. The college-archive domain model remains fixed; infrastructure/deployment constraints are editable configuration. |
| D15 | The deployer is the OS-level administration authority, controls the host and archive CLI, and decides who has OS-level operator access. The project provides no application-level admin account or web-admin workflow. |
| D16 | Deployment configuration includes storage root, allowed media types, coalescing thresholds per logical file type, quotas/limits, monitoring thresholds, alert hooks/SMTP, and backup/export settings. The full configuration schema remains to be specified. |
| D17 | Numeric limits and thresholds have no built-in defaults: required values are explicit deployment configuration; missing required values cause affected operations to fail closed with a clear configuration error. |
| D18 | An archive-specific CLI tool is the supported administrative/maintenance interface for the OS-level operator. It acquires the single-writer lock and keeps storage, metadata ledger, and File Index consistent. Direct manual editing of archive files is not the supported workflow. |
| D19 | Administrative deletion is whole-document: remove all version files and the document directory, remove File Index entries, and mark metadata records as deleted tombstones. `document_id` is never reused. |
| D20 | Maintenance is report-first: verification reports consistency, checksums, orphans/missing objects/mismatches, and stale staging; automated recovery options are exposed through the CLI afterward. Exact CLI commands and recovery details are deferred. |
| D21 | An in-app backup/export tool is required; design and restore procedure are deferred. |

## Roles, permissions, and classification

| # | Decision |
|---|----------|
| D22 | Application roles are `Student`, `Class Representative`, and `Staff`. `Staff` includes all college staff (teaching and administrative). |
| D23 | Permission matrix: Students view all categories only. Class Representatives view all, and upload/update subject material (`Notes`, `PYQs`, `Assignments`, `Lab`, `Other`). Staff view, upload, and update all categories. Explicit deletion is OS-level operator only. |
| D24 | Any authorized uploader in a category may update any existing document in that category. Every version/replacement records the actual contributor. |
| D25 | References are stored under `Notes` (`material_type = notes`). |
| D26 | Assignment due-date notices are classified under `Notices` by publication year. |

## Metadata, File Index, and storage

| # | Decision |
|---|----------|
| D27 | Common metadata fields per version: `document_id`, `version_id`, `title`, `original_filename`, `media_type`, `size_bytes`, `checksum_algorithm`, `checksum_value`, `contributor`, `uploaded_at`, `category`, `material_type` (required only for subject material). Checksum algorithm is a stored field, not fixed here. |
| D28 | Classification fields: notice → `publication_year`; academic timetable/calendar → `academic_year`; normal timetable → `specialisation`, `academic_year`, `semester`; schedule → `specialisation`, `academic_year`, `semester`, `title`, `publication_date`; subject material → `specialisation`, `year`, `semester`, `subject`, `material_type`. |
| D29 | Metadata is stored in a single metadata ledger physically separate from file bytes; backend and serialization format are chosen in the technology phase. |
| D30 | File Index entries are minimal: one entry per stored version, `version_id -> storage_address`. No metadata, checksum, contributor, or current-version pointer in the File Index. |
| D31 | Current version of a logical document is derived from the `previous_version_id` chain in the metadata ledger; no mutable current-version pointer. |
| D32 | Physical layout: one opaque per-document directory under the storage root, with version files named exactly `version_id`: `<storage_root>/<document_id>/<version_id>`. `storage_address` is the relative key `<document_id>/<version_id>`. `document_id` is stable and opaque; original filename stays in metadata. |
| D33 | Uploads/updates use temporary staging and an atomic single-writer commit protocol: storage object written first to a unique address, then metadata record and File Index entry become visible together as one unit. Implementation mechanism (transaction or commit journal) is deferred to technology phase; recovery cleans incomplete staging/unreferenced objects and verifies ledger/index/storage agreement. |

## Versioning and retention (amendments)

| # | Decision |
|---|----------|
| D34 | Bounded coalescing amendment confirmed: overwriting a recent version is permitted only inside a configured coalescing window for eligible documents; outside it, updates create a new version. This explicitly amends the original no-silent-overwrite invariant. |
| D35 | Critical documents eligible for versioning: `Notices` (including circulars and assignment due-date notices), `Academic timetable / calendar`, `Normal timetable`, and `Schedules`. |
| D36 | Study material has no version history. This covers `Notes` (including references), `PYQs`, `Assignments`, `Lab`, and `Other`. This supersedes the summary's strict revision-history/journaling requirement for PYQs and assignments. |
| D37 | Coalescing age is measured from version creation time (fixed, not sliding): overwrite is allowed only while `now - created_at < threshold`. Threshold is configurable per logical file type; default `0` means no coalescing until set. |
| D38 | A coalesced overwrite keeps the same `version_id` and storage address, atomically replaces the file, and updates that version's metadata (checksum, size, media type, `uploaded_at`, contributor). File Index is unchanged. Intermediate bytes are not retained. |
| D39 | Maximum 10 versions per logical document for critical documents. Creating an 11th prunes the oldest version's file and File Index entry, but keeps its metadata record as a tombstone. Retained versions stay indefinitely. |
| D40 | Study-material replacement creates a new `version_id` file, then removes the old version file, its File Index entry, and its metadata record atomically with the new record. No tombstone is kept. |
| D41 | Lab material is handled externally and its revision process is unknown; no policy is invented beyond recording the current file as it arrives under the study-material rule. |

## Validation and uploads

| # | Decision |
|---|----------|
| D42 | Mandatory core validation: reject zero-byte files; verify required metadata/classification fields; require non-empty title; validate original filename length/control characters; detect media type from bytes and ensure it matches declared type and allowed list; compute checksum. Any failure rejects with no state change. |
| D43 | Allowed formats are a deployment-configured allowlist. If unset/empty, uploads are rejected until configured. |
| D44 | Duplicate detection: reject only if uploaded bytes exactly match the target logical document's current file. Identical bytes under different logical documents are allowed. |
| D45 | Detailed failure/interruption and recovery semantics are deferred for further deliberation. |

## Resource limits, monitoring, and alerts

| # | Decision |
|---|----------|
| D46 | Layered per-principal abuse protection: reject zero-byte files; max upload size; per-principal upload rate limit; per-principal byte quota and file-count quota; archive-wide free-byte/inode monitoring and limits; stale staging cleanup. Limits enforced before staging/promotion; admin override via CLI. |
| D47 | Numeric limit values have no built-in defaults; all are explicit deployment configuration. Missing required limits refuse uploads with a clear configuration error. |
| D48 | Monitoring tracks free bytes/inodes, staging bytes/files/age, per-principal usage, quota/rate-limit rejections, failed validations, and pending/recovery state; provides CLI status report and warning-log entries at configured thresholds. |
| D49 | External alert hooks include both configurable HTTP webhook(s) and email via configured SMTP. Hook/email delivery failure is logged and never blocks archive operations. Retry/timeout/throttling/payload details are deferred. |

## Modules, search, and read path

| # | Decision |
|---|----------|
| D50 | Responsibility-aligned modules adopted provisionally: Access Control; Query/Catalog; Ingest; Validation; Version Policy; Storage; Metadata Ledger; File Index; Commit/Recovery; Admin CLI; Resource Guard; Monitoring/Alerting; Configuration. Writes reach Storage/Metadata Ledger/File Index only through Commit/Recovery under the single-writer lock; stores are passive and role-agnostic; Access Control is upstream. |
| D51 | Search capability is metadata/taxonomy filtering only (title/category/specialisation/year/semester/subject/material type/publication year/contributor/timestamps). No full-text content extraction. |
| D52 | Every download verifies the checksum before returning bytes; a mismatch fails the download and records/reports an integrity error. |
| D53 | Detailed module interfaces and failure contracts remain deferred until deferred operational semantics are settled. |

## Superseded earlier choices

- Immutable metadata ledger records as the journal for PYQs/assignments (from the initial Q5 review) was superseded when PYQs/assignments were placed under no-version-history study material (D36, D40).
- Coalescing for notes/references or study material was superseded: coalescing applies only to critical documents (D35–D38).
- The original summary's strict revision-history and journaling requirement for PYQs and assignments is superseded by D36/D40.
- The original general no-overwrite invariant is amended by D34/D38/D40.

## Suggestions discussed but NOT adopted

- Content-addressed or opaque object storage (rejected in favour of per-document directories with version-named files; D32).
- Taxonomy-mirrored physical storage (rejected; D13, D32).
- Direct manual filesystem administration as the supported deletion/maintenance workflow (rejected; D18).
- Application/web admin account (rejected; D15).
- `"Academic Calendar"` as an alternative label for `"Academic Timetable"` (not adopted).
- Full-text content search/indexing (not adopted; D51).
- College SSO, email OTP, or magic-link authentication (discussed, not adopted; auth is deferred).
- Automatic max-age/count pruning beyond the 10-version cap/tombstone rule (not adopted; D39).

## Related documents

- [Requirements and invariants](requirements.md)
- [Open questions](open-questions.md)
