# Academic domain and supplied pilot timetable

This is a transcription of the supplied v5 timetable context, not confirmation that it remains current. Resolve the academic-year/effective-date mismatch and verify current roster and academic rules with the HOD/Registrar before any implementation uses these values.

## Supplied section

Department AI & DS; III B.Tech; II semester; Section 1; 2023 admitted batch; academic year 2025–2026; effective date **07 December 2026**. The AY and effective date conflict. The previous material reports an approximately 70-person section, split 63 regular + 6 lateral entry + 1 readmission; counts are provisional aggregate statements and must not be treated as live enrollment.

Timezone: Asia/Kolkata. Each teaching period is 50 minutes. Default attendance collection trigger was specified as scheduled/actual start + 15 minutes. A break is never an attendance unit.

| Slot | Time | Mon | Tue | Wed | Thu | Fri | Sat |
|---|---|---|---|---|---|---|---|
| P1 | 08:30–09:20 | CNAP | CNS | Weekly | DL | Technical Paper Writing | Soft Skills |
| P2 | 09:20–10:10 | CNS | DL | Weekly | CNAP | Technical Paper Writing | Soft Skills |
| Break | 10:10–10:35 | Break | Break | Break | Break | Break | Break |
| P3 | 10:35–11:25 | DL | DL LAB (AB-05) | CNAP | NLP (AB-04) | DM | CNAP |
| P4 | 11:25–12:15 | SPM | DL LAB (AB-05) | CNS | NLP (AB-04) | NLP | DM |
| P5 | 12:15–13:05 | NLP | DL LAB (AB-05) | NLP | NLP (AB-04) | SPM | DM |
| Lunch | 13:05–14:05 | Lunch | Lunch | Lunch | Lunch | Lunch | Lunch |
| P6 | 14:05–14:55 | DM | NLP | DL | SPM | NLP | SPM |
| P7 | 14:55–15:45 | DM | CNAP | SPM | CNS | Sports | Counselling |

## Domain invariants

- Resolve calendar events in explicit precedence order: approved daily override, institutional/department holiday or exam calendar, effective-dated section timetable, then academic-year template.
- Keep schedules isolated by academic year, department, section and effective date; support substitutions, room changes and special sessions through authorized audit-recorded overrides.
- Treat merged multi-period blocks and per-period attendance as a policy decision. Tue DL LAB (P3–P5), Thu NLP (P3–P5), Mon DM (P6–P7), Fri Technical Paper Writing (P1–P2), and Sat Soft Skills (P1–P2) require confirmation of attendance unit semantics.
- Support manual attendance when a location has no approved evidence mechanism. Sports and counselling are not assumed to have camera coverage.
- Cancellation and holidays exclude affected sessions from denominators and cancel pending work atomically. No cancellation can silently create absence.
- Retain the previous stable `BR-*` and `SCH-*` identifiers; see the archived Academic Business Rules for full scenario examples, pending policy verification.

## Required institutional decisions

Confirm timetable version and dates; subjects/abbreviations; location and event type for AB-04/AB-05; class cancellation, late/leave and merged-block policies; enrollment authority and readmission/elective semantics; who can substitute/approve/correct; official attendance denominator rules; and ECAP mapping. Until then, these are blocked decisions, not defaults.
