# Requirements and Invariants

Source: `Planning/college_archive_architecture_summary.txt`, sections 11 and 12 (approved architecture summary). Requirements and invariants are carried forward as recorded; no implementation decisions are implied.

## Core invariants

1. **No silent overwrite** — Files must not be silently overwritten.
2. **Version preservation** — Updates must preserve previous versions where revision history is required.
3. **Attribution** — Uploads must be attributable to a contributor.
4. **Logical retrievability** — Files must be retrievable through the logical archive structure.
5. **Index resolution** — File retrieval must resolve to the correct physical object through the File Index.
6. **Integrity verification** — File integrity should be verifiable using suitable metadata, such as checksums.
7. **Authorization before storage** — Unauthorized operations must be prevented before reaching storage.
8. **Restricted deletion** — Administrative deletion must remain restricted to the OS-level administrator.
9. **Failure consistency** — Failed operations must not leave the archive's data, metadata, and File Index inconsistent.
10. **Abuse and error handling** — Storage abuse and human error must be detectable and recoverable.
11. **Externally supplied material** — The design must accommodate externally supplied material whose revision process is unknown.
12. **Taxonomy decoupling** — The logical taxonomy and physical storage layout should remain distinct unless a concrete requirement justifies coupling them.

## Design guardrails

- Follow the design order: Requirements → Responsibilities → Modules / subsystems → Communication / interfaces → Implementation → Technology choices.
- Do not choose a framework, database, or storage product before the relevant responsibilities and interfaces have been sufficiently defined.
- Do not invent revision policies for externally supplied lab material; keep the system adaptable and record what actually arrives.
- Email syntax may help distinguish student and staff patterns, but it must not be treated as an infallible role authority.
- Prefer deriving the online-user count from valid active sessions rather than a separate counter that can become inconsistent.
- Application users are generic principals. Access control belongs upstream of the storage interface; the storage interface is operation-oriented and need not distinguish user roles.
- The administrator is an OS-level operator outside the application. There is no web-admin account or web-admin workflow.
- The physical storage layout has not been decided and does not have to mirror the logical browsing taxonomy.
- Content-addressed or opaque object storage, specific validation steps, specific abuse protections, and command-line maintenance tools are suggestions only — not adopted decisions.

## Related documents

- [Decisions](decisions.md)
- [Open questions](open-questions.md)
