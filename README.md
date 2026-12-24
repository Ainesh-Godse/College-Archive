# College Archive

A college study-material archive intended to preserve and provide access to academic material and institutional records. The project is intended to be published on Git as a long-term reference and portfolio project.

## Status

The project is in the requirements and responsibilities definition phase. Per the architecture summary, frameworks, databases, storage products, and physical storage layout must not be selected until the relevant responsibilities and interfaces have been sufficiently defined. This repository currently contains documentation only; no implementation or technology choices have been made.

## Institutional context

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
- Server hardware may require faculty or college support and could be a project bottleneck.

## Design process

The agreed design order is:

1. Requirements
2. Responsibilities
3. Modules / subsystems
4. Communication / interfaces
5. Implementation
6. Technology choices

Diagrams in `Planning/` represent backend responsibilities and interactions. Labels such as "Read", "Write", and "Explore" describe operations or interfaces, not necessarily frontend pages, screens, or buttons.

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

Specialisations: CSE, CSE DS, CSE AI&ML, CSAM.

Classification rules:

- Notices are a direct child of the root.
- College-wide circulars and notices are classified by publication year, not by academic year or programme.
- Academic material is classified by specialisation, year, semester, and subject.
- Subject-specific material is grouped under its subject.

This is the logical browsing/display taxonomy. The physical storage layout has not been decided and does not have to mirror this hierarchy.

## Timetables, calendars, and schedules

Three distinct document categories are recognised:

1. **Academic timetable / calendar** — one document for the entire college covering all branches and years; published once per academic year; contains the academic year's start and end, examinations, major holidays, and related information; may be revised multiple times before a final version is issued.
2. **Normal timetable** — one timetable per specialisation; published twice yearly when a semester starts; applies to that particular semester; may be revised multiple times before a final version is issued; not reusable across years because faculty availability changes.
3. **Schedules** — includes examination timetables and similar schedules; published before the relevant examinations or events; may change relatively little during their validity period; revisions should still be preserved.

"Academic Calendar" was suggested as an alternative label for "Academic Timetable", but it has not been explicitly adopted.

## Document revision policies

Current understanding:

- **Notes** — little revision history currently considered necessary.
- **References** — little revision history currently considered necessary.
- **Previous-year question papers (PYQs)** — strict revision history and journaling records required.
- **Assignments** — strict revision history and journaling records required.
- **Lab material** — handled externally by the MoU university. The archive maintainer does not know the revision frequency, nature of substantive changes, or external process. Do not invent a policy in advance; keep the system adaptable and record what actually arrives.
- **Academic calendars, normal timetables, examination schedules, and circulars** — revisions are to be preserved because these are important historical institutional records.

General invariant: existing files must not be silently overwritten. An update should create a new version rather than erase the previous one. Exact retention rules and implementation details remain unresolved.

## Authentication, identity, and sessions

College email formats:

- Students: `[rollnumber]@[institutename].res.in` — roll number follows a recognisable pattern.
- Staff: `[facultyname]@[collegename].res.in` — staff names do not follow the student roll-number pattern and may contain periods between names.
- Administrative email example: `academics@[collegename].res.in`.

Account model:

- There is no application sign-up process; users already have college-issued email accounts.
- The authentication mechanism has not been decided. College SSO may be possible; email OTP or magic links have been suggested but not accepted.
- Access to SSO or email-sending infrastructure is not yet known.
- Email syntax may help distinguish student and staff account patterns, but it must not be treated as an infallible role authority.
- Students are consumers: authenticate, browse, search, and download. They do not require persistent application profiles.
- Staff and class representatives may have upload permissions. Persistent contributor identity and attribution should be associated with upload and journal records.

Session handling:

- Every authenticated user receives a session.
- A session ID is mandatory and stored temporarily.
- The system tracks session validity and expiry.
- The session mechanism supports determining how many users are online, which can inform operational and power planning on busy days.
- Prefer deriving the online-user count from valid active sessions rather than maintaining a separate counter that can become inconsistent.

Keep these responsibilities distinct:

- **Authentication** — proves who the user is, for example by verifying control of a college-issued email account.
- **Session Manager** — determines whether the current request is associated with a valid, unexpired session.
- **Authorization** — determines whether the authenticated principal may perform the requested operation.

## Administration and trust boundary

- Only the administrator can delete.
- The administrator is not authenticated through the application.
- Administrative work is performed through the terminal on the machine hosting the archive, such as a college server.
- The assumption is that the college server and operating system provide stronger administrator authentication than an application-level system the maintainer would implement. The OS authenticates operators through mechanisms such as local accounts, SSH, console access, and sudo.
- The normal application does not have a web-admin account or web-admin workflow.
- Archive-specific command-line maintenance tools may be useful to preserve consistency, journaling, and index integrity better than direct manual modification of underlying files. The exact deletion workflow has not been specified.
- Application users are represented as generic `User` principals. Identity and permissions are checked before storage operations. The storage interface is operation-oriented and does not need to distinguish whether a write originated from a student, faculty member, or another permitted user. Access control belongs upstream of the storage interface.

## File index, metadata, and storage

- **File Index** — the chosen name, retained. It is the authoritative final reference required to locate the actual stored file. It contains entries/references and the address of the actual file; it is not merely a search index or a list of filenames.
- **Metadata** — required to use the index and may include a checksum; considered part of the storage structure. Exact schema and physical arrangement are unsettled.
- **Storage** — holds the actual file bytes. The physical layout has not been decided and does not have to mirror the logical browsing taxonomy. Content-addressed or opaque object storage has been discussed as a possibility, not adopted as a decision.

Conceptual read path:

```text
Request -> Authentication / session validation -> Authorization
        -> Identify the requested logical document -> Use metadata as required
        -> File Index resolves the actual storage address -> Storage returns the file bytes
```

The precise module boundaries and interfaces remain open.

## Upload and ingestion

Elements already discussed:

- Role Handler
- Files In
- Role Decision
- Student branch: read-only
- Faculty branch: read/write, subject to final permission rules
- New document versus update
- Update path retrieves relevant metadata
- Temporary file staging area
- File Index
- Permanent storage

Potential validation steps suggested but not confirmed: file-format validation, filename and metadata validation, checksum calculation, duplicate detection, and other integrity checks before permanent storage.

General upload invariants:

- Temporary staging is used before permanent storage.
- Existing documents should not be silently overwritten.
- Updates should create new versions.
- Uploads need contributor attribution.
- Validation and index updates must not leave inconsistent or orphaned records if an operation fails.

## Storage abuse, accidents, and maintenance

A specific concern is an accidental or malicious operation that creates a large number of empty files. Even when byte capacity is not exhausted, this can consume filesystem inodes and make storage unusable or difficult to maintain.

This matters because application users may share a service account or common storage execution identity; the filesystem may not automatically know which individual application user initiated each write.

Possible protections discussed but not designed or selected: application-level request limits, rate limiting, quotas or other resource limits, staging-area cleanup, inode and storage-capacity monitoring, and operational maintenance procedures. The concrete protection model remains unresolved.

## Repository guide

- `Planning/` — original planning material: the architecture summary and diagrams. This is the authoritative project context for now.
- [docs/requirements.md](docs/requirements.md) — requirements, invariants, and design guardrails.
- [docs/decisions.md](docs/decisions.md) — adopted decisions, plus suggestions explicitly not adopted.
- [docs/open-questions.md](docs/open-questions.md) — unresolved questions.

### Next architectural step

Continue from requirements and invariants. For each requirement:

1. Identify the responsibility needed to satisfy it.
2. Define the inputs, outputs, and guarantees of that responsibility.
3. Identify which responsibilities need to communicate.
4. Derive module boundaries from those responsibilities.
5. Define interfaces and failure behaviour.
6. Only then select implementation approaches and technologies.

Do not choose a framework, database, or storage product before the relevant responsibilities and interfaces have been sufficiently defined.
