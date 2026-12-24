# Decision Log

Source: `Planning/college_archive_architecture_summary.txt`. Only adopted decisions belong in the first section. Suggestions that were discussed but not adopted are kept separately so they are not mistaken for decisions.

## Adopted decisions and project choices

| # | Decision |
|---|----------|
| D1 | The logical taxonomy is rooted at `Notices` and `Academics`. |
| D2 | Four specialisations (CSE, CSE DS, CSE AI&ML, CSAM) and a four-year academic structure. |
| D3 | Notices are classified by publication year. |
| D4 | Academic timetable/calendar, normal timetable, and schedules are distinct document categories. |
| D5 | No application sign-up; users already have college-issued email accounts. |
| D6 | Students do not need persistent application profiles. |
| D7 | Every authenticated user receives a session ID. |
| D8 | The session mechanism supports session validity/expiry and online-user counts. |
| D9 | The administrator operates outside the application through the host OS; only the OS-level administrator can delete, and there is no web-admin account or workflow. |
| D10 | "File Index" is retained as the name for the authoritative storage-address mapping. |
| D11 | Existing files must not be silently overwritten; updates create a new version where revision history is required. |
| D12 | The design order is Requirements → Responsibilities → Modules / subsystems → Communication / interfaces → Implementation → Technology choices. |
| D13 | The logical taxonomy and physical storage layout remain distinct unless a concrete requirement justifies coupling them. |

## Revision policy as currently understood

- Notes: little revision history currently considered necessary.
- References: little revision history currently considered necessary.
- PYQs: strict revision history and journaling records required.
- Assignments: strict revision history and journaling records required.
- Lab material: external (MoU university); revision process unknown; do not invent a policy in advance.
- Academic calendars, normal timetables, examination schedules, and circulars: revisions preserved as important historical institutional records.

Exact retention rules and implementation details remain unresolved.

## Suggestions discussed but NOT adopted

- College SSO, email OTP, or magic-link authentication.
- Content-addressed or opaque object storage.
- Specific validation steps such as duplicate detection.
- Specific storage-abuse protections such as quotas and rate limits.
- Archive-specific command-line maintenance tools (noted as potentially useful, not adopted).
- "Academic Calendar" as an alternative label for "Academic Timetable".

## Related documents

- [Requirements and invariants](requirements.md)
- [Open questions](open-questions.md)
