# ADR-011: Transactional Outbox & Read-Before-Retry ECAP Reconciliation

- **ADR Identifier:** `ADR-011`
- **Title:** Use PostgreSQL Transactional Outbox with `UNKNOWN_OUTCOME` Reconciliation
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Network timeouts or ECAP maintenance during `POST /attendance` can lose HTTP responses after ECAP already processed the request, risking duplicate submissions or silent divergence.

## Requirements
`INT-002..004`, `NFR-003`, `NFR-004`, `FR-019`.

## Alternatives Considered
1. **PostgreSQL `sync_outbox` + `UNKNOWN_OUTCOME` state + `fetch_session_status` reconciliation**
2. Synchronous HTTP POST to ECAP inside the professor's "Approve" API request
3. Blind retry loop on HTTP timeout

## Evaluation Criteria
Professor UX speed (`< 30s`), zero lost approvals during ECAP/WAN outages, zero unsafe duplicate submissions.

## Decision
Write `sync_outbox` rows atomically inside the approval DB transaction; run async outbox worker with exponential backoff; transition lost-response timeouts to `UNKNOWN_OUTCOME` requiring `fetch_session_status()` reconciliation before retrying writes.

## Justification
Decouples faculty approval responsiveness (<200ms DB commit) from external ERP latency/outages and acknowledges that exactly-once over unverified HTTP is impossible without reconciliation.

## Consequences
- **Positive:** 100% durability during ECAP outages; zero duplicate submission races; conflict detection if ECAP was edited manually.
- **Negative:** Slight delay (typically 1–5s) between local approval and ECAP reflection; requires ECAP reconciliation read support (or manual admin check in CSV mode).

## Risks & Reconsideration
- **Reconsideration:** If ECAP provides a strictly idempotent upsert key verified in staging, reconciliation remains as a safety belt.

## References
- `ECAP_Connector_Design.md`, `Failure_Handling_Design.md`.
