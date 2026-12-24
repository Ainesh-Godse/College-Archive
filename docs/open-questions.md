# Open Questions

Source: `Planning/college_archive_architecture_summary.txt`. All items below are unresolved; none imply a preferred technology or design.

## Authentication and permissions

- Which authentication mechanism is available and appropriate?
- What access to SSO or email-sending infrastructure exists?
- What are the exact roles and permissions for staff and class representatives?

## Metadata and File Index

- What metadata fields are required, and how are they physically stored?
- What is the File Index schema and update protocol?
- What physical storage layout should be used?

## Versioning and retention

- What are the exact versioning and retention rules for each document type?
- What is the revision process for externally supplied lab material? (Unknown; do not invent.)

## Failure behaviour and interfaces

- How should uploads, validation, index updates, and version creation behave when a step fails?
- What are the precise module boundaries and interfaces?

## Operations and infrastructure

- What resource limits and monitoring are appropriate for the server?
- What is the concrete storage-abuse protection model (request limits, rate limiting, quotas, staging cleanup, inode/capacity monitoring, maintenance procedures)?
- What server hardware and institutional support will be available?
- What maintenance and recovery procedures are required?
- What is the exact OS-level administrative deletion workflow?

## Related documents

- [Requirements and invariants](requirements.md)
- [Decision log](decisions.md)
