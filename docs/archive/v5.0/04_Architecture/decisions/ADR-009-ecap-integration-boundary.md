# ADR-009: Abstract ECAP Integration Boundary & Mock-First Adapter

- **ADR Identifier:** `ADR-009`
- **Title:** Isolate External ECAP Behind `ECAPAdapter` Protocol with Mock & CSV Batch Implementations
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Webpros ECAP has no public REST API docs (`DEP-006`). Coupling core backend logic to assumed HTTP routes or fragile browser automation would block development and risk official academic records.

## Requirements
`INT-001..005`, `NFR-012`, `BR-005`.

## Alternatives Considered
1. **Abstract `ECAPAdapter` protocol (`MockECAPAdapter`, `CSVBatchECAPAdapter`, future `VendorRestECAPAdapter`)**
2. Headless browser automation (Playwright scraping ECAP portal)
3. Direct writes to ECAP SQL database without vendor API

## Evaluation Criteria
Resilience to vendor API changes, testability without live ECAP, security/authorization compliance, zero vendor lock-in.

## Decision
Define a strict Python `ECAPAdapter` protocol in `app/adapters/ecap/base.py`, build `MockECAPAdapter` + fault-injection mock server for Stage 0, and `CSVBatchECAPAdapter` as an immediate zero-API fallback. Reject browser scraping.

## Justification
Unblocks all 5 developers immediately while guaranteeing clean separation from Webpros's proprietary internals.

## Consequences
- **Positive:** Deterministic failure-injection CI tests; clean swap when Webpros SLA API arrives.
- **Negative:** Live ECAP submission cannot activate until `DEP-006` is resolved by IT/Webpros.
- **Security / Ops / Cost:** Credentials vaulted in env secrets; `$0` extra software cost.

## Risks & Reconsideration
- **Reconsideration:** Implement `VendorRestECAPAdapter` or `StagingDbECAPAdapter` once Webpros provides official contract specs.

## References
- `REF-029`, `ECAP_Integration_Research.md`, `ECAP_Connector_Design.md`.
