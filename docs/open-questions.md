# Open Questions

Source: `Planning/college_archive_architecture_summary.txt` plus unresolved/deferred items from the open-question review. Resolved questions are recorded in [docs/decisions.md](decisions.md).

## Deferred: authentication and sessions

- Which authentication mechanism is available and appropriate? (College SSO, email OTP, and magic links were discussed but not adopted; session/auth design is set aside for now.)
- What access to SSO or email-sending infrastructure exists?
- What is the exact session model: session creation/validation/expiry/revocation, temporary storage mechanism, and online-user count derivation details?
- What is the authentication/role-assignment mechanism that maps authenticated principals to `Student`, `Class Representative`, or `Staff` without treating email syntax as infallible?

## Deferred: failure, interruption, and recovery semantics

- Exact failure/interruption behavior across staging, validation, storage promotion/replacement, metadata ledger, and File Index updates.
- How interrupted coalesced overwrites or study-material replacements are recovered without stale metadata, missing bytes, or orphaned objects.
- What commit record/journal representation is used and how pending operations are detected, rolled back, or completed.
- Exact guarantees and behavior when a checksum mismatch or ambiguous corruption is found during read or recovery.

## Deferred: administration, CLI, and backup details

- Exact CLI commands and output for verification/reporting, automated recovery options, deletion, and admin override.
- Exact backup/export tool design, consistent snapshot method, restore procedure, and verification after restore.
- How the CLI single-writer lock is coordinated with a running archive service and operator access.

## Deferred: alert delivery details

- HTTP webhook payload schema, endpoint configuration, timeouts, retries, and throttling.
- SMTP configuration, sender/recipient handling, timeout/retry behavior, and alert throttling.
- Which warning/critical threshold events trigger external alerts and how repeated alerts are deduplicated.

## Deferred: deployment configuration schema

- Complete list of deployment-configurable constraints/settings (storage root, allowed media types, coalescing thresholds, per-principal limits/quotas, monitoring thresholds, alert hooks, SMTP, backup/export settings) and their structure/validation.
- How configuration is loaded/updated and how invalid or missing required values are reported.
- Defaults are deliberately absent for numeric limits/thresholds; exact values are supplied per deployment after hardware/operational constraints are known.
- Which deployment/environment constraints (OS, capacity, network exposure, operating schedule) should be represented as configuration versus documented assumptions.

## Deferred: detailed interfaces

- Precise module interfaces, inputs/outputs, guarantees, and failure contracts after the above items are settled.
- Module decomposition (responsibility-aligned list in `decisions.md` D50) is provisional and may change.
- Technology choices (language/runtime, serialization format, metadata ledger and File Index implementation, HTTP/SMTP clients, CLI implementation) remain for the technology phase after responsibilities/interfaces are settled.

## External unknowns

- The exact revision process for externally supplied lab material remains unknown; the archive records only the current file as it arrives and does not invent an external policy (see D41).

## Related documents

- [Requirements and invariants](requirements.md)
- [Decision log](decisions.md)
