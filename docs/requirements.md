# Requirements and Invariants

Source: `Planning/college_archive_architecture_summary.txt`, as amended by decisions recorded in [docs/decisions.md](decisions.md). Implementation and technology choices are not implied.

## Core invariants (current)

1. **Protected overwrites (amended)** — Files must not be silently overwritten. For critical documents, overwrite is permitted only by the explicit bounded coalescing rule inside the configured window; outside that window, updates create a new version. For study material, replacement is an explicit policy that overwrites by creating a new version file and removing the old file, File Index entry, and metadata record.
2. **Version preservation (amended)** — Critical documents preserve prior versions, up to the maximum of 10 versions per logical document; creating an 11th prunes the oldest file and File Index entry while retaining its metadata tombstone. Retained versions stay indefinitely. Study material has no version history. Lab material's external revision process remains unknown and no policy is invented beyond recording the current file.
3. **Attribution** — Every upload, new version, coalesced replacement, or study-material replacement must be attributable to the authenticated contributor recorded in metadata.
4. **Logical retrievability** — Files must be retrievable through the logical archive structure.
5. **Index resolution** — File retrieval must resolve the correct physical object through the File Index (`version_id -> storage_address`).
6. **Integrity verification** — Every file version has checksum metadata. Checksums are verified on every download; mismatch fails the download and records/reports an integrity error.
7. **Authorization before storage** — Unauthorized operations must be prevented before reaching storage. Authorization enforces the role/category matrix: Students view only; Class Representatives view all and upload/update subject material; Staff (all college staff) view, upload, and update all categories; only the OS-level operator explicitly deletes via the CLI.
8. **Restricted deletion (amended)** — Explicit administrative deletion is restricted to the OS-level operator through the archive CLI. Automatic retention pruning of the oldest critical-document version (at the 10-version cap) and study-material replacement removal are defined update/retention mechanics, not administrative deletion.
9. **Failure consistency** — Failed operations must not leave the archive's data, metadata, and File Index inconsistent. Writes use staging and an atomic single-writer commit; detailed failure/interruption and recovery semantics remain open.
10. **Abuse and error handling** — Storage abuse and human error must be detectable and recoverable through layered per-principal limits, monitoring, alerts, staging cleanup, verification, and recovery.
11. **Externally supplied material** — The design accommodates externally supplied material whose revision process is unknown (notably lab material) by recording the current file as it arrives without inventing an external process.
12. **Taxonomy decoupling** — The logical taxonomy lives in metadata and browsing. Physical storage uses opaque per-document directories (`<storage_root>/<document_id>/<version_id>`), independent of taxonomy.

## Additional functional and deployment requirements

- **Search scope** — Browsing and search cover the logical taxonomy and metadata fields only; no full-text content extraction or content indexing is required.
- **Metadata ledger** — One metadata ledger stores document/version records and tombstones separately from file bytes. Current version is derived from the `previous_version_id` chain; there is no mutable current pointer.
- **Physical layout** — One directory per logical document named by opaque `document_id`; version files are named exactly `version_id`; `storage_address` is the relative key `<document_id>/<version_id>` under a configured storage root.
- **Critical document versioning** — Critical documents (Notices including circulars and assignment due-date notices; Academic timetable/calendar; Normal timetable; Schedules) are versioned. Coalescing overwrite is allowed only while a version's age (fixed from creation time) is below a threshold configured per logical file type, default `0`. Within the window, the same `version_id` file is atomically replaced and its metadata updated; outside it, a new version is created. Maximum 10 versions; oldest pruned with metadata tombstone at the cap.
- **Study-material versioning** — Notes (including references), PYQs, Assignments, Lab, and Other have no version history. Replacement creates a new `version_id` file, then removes the old file, File Index entry, and metadata record atomically with the new record.
- **Validation** — Reject zero-byte files; require valid required metadata/classification fields; non-empty title; safe/bounded original filename; media type detected from bytes must match declared type and configured allowlist; compute checksum. Any failure rejects with no state change. Duplicate rejection applies only when bytes exactly match the target logical document's current file.
- **Deployment configuration** — The software is distributable software for the college-archive domain; infrastructure settings are deployment configuration. Numeric limits/thresholds have no built-in defaults; missing required config fails closed with a clear configuration error. Allowed-media-type allowlist empty/unset rejects uploads until configured.
- **Administration** — The deployer controls the host OS and archive CLI and decides OS-level operator access. No application admin account or web-admin workflow exists. Administrative deletion is whole-document: remove all version files and the document directory, remove File Index entries, and keep metadata tombstones marked deleted; `document_id` is never reused.
- **Maintenance and backup** — Verification is report-first, followed by automated recovery options exposed through the CLI; exact commands deferred. An in-app backup/export tool is required; its design is deferred.
- **Resource protection and monitoring** — Layered per-principal limits: reject zero-byte files, maximum upload size, upload rate limit, per-principal byte and file-count quotas, archive-wide free-space/inode monitoring and limits, stale staging cleanup. Enforced before staging/promotion. Monitoring provides CLI status report, threshold warning log entries, and external alerts via HTTP webhook(s) and SMTP email; hook/email failures are logged and non-blocking.
- **Module boundaries (provisional)** — Responsibility-aligned modules: Access Control, Query/Catalog, Ingest, Validation, Version Policy, Storage, Metadata Ledger, File Index, Commit/Recovery, Admin CLI, Resource Guard, Monitoring/Alerting, Configuration. Writes to Storage, Metadata Ledger, and File Index go only through Commit/Recovery under the single-writer lock; stores are passive and role-agnostic; Access Control is upstream. Detailed interfaces remain pending deferred failure semantics.

## Design guardrails

- Follow the design order: Requirements → Responsibilities → Modules / subsystems → Communication / interfaces → Implementation → Technology choices.
- Do not choose a framework, database, serialization format, or storage product before the relevant responsibilities and interfaces have been sufficiently defined.
- Do not invent revision policies for externally supplied lab material; record what actually arrives and keep the system adaptable.
- Email syntax may help distinguish student and staff patterns, but it must not be treated as an infallible role authority.
- Prefer deriving the online-user count from valid active sessions rather than a separate counter that can become inconsistent.
- Application users are generic principals. Access control belongs upstream of the storage interface; the storage interface is operation-oriented and need not distinguish user roles.
- The administrator is an OS-level operator outside the application. There is no web-admin account or web-admin workflow. The deployer is the admin authority and decides OS-level operators.
- Do not hard-code numeric limits, thresholds, allowed formats, or storage root; all are deployment configuration and required values fail closed when missing.
- Do not couple physical storage paths to the logical taxonomy.
- Rejected or non-adopted options include content-addressed storage, taxonomy-mirrored storage, full-text content search, direct manual filesystem administration, an application/web admin account, and the alternative label "Academic Calendar".

## Related documents

- [Decisions](decisions.md)
- [Open questions](open-questions.md)
