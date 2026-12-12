# ADR-016: Multi-Layer Testing & Shadow-Mode Validation Architecture

- **ADR Identifier:** `ADR-016`
- **Title:** Enforce Test Pyramid (Pytest + Vitest + RTL + Playwright) Plus 30-Day Shadow-Mode Gate
- **Status:** PROPOSED
- **Date:** 2026-12-12

## Context
Academic attendance directly impacts student exam eligibility; software bugs, wrong triggers, or silent CV non-detection could unfairly penalize students if deployed without shadow validation.

## Requirements
`NFR-003`, `NFR-007`, `NFR-009`, `NFR-010`, Pilot acceptance targets (`>= 99.9%`).

## Alternatives Considered
1. **Pytest (Backend/DB/Faults) + Vitest/RTL (JS FE) + Playwright (E2E) + 30-Day Shadow Mode**
2. Manual QA + direct live pilot launch
3. Unit tests only without real PostgreSQL or Mock ECAP

## Evaluation Criteria
Confidence in PostgreSQL constraints/locks, JS frontend safety without TS, ECAP failure resilience, empirical accuracy measurement.

## Decision
Adopt **Pytest `9.2`**, **Vitest `5.1` + React Testing Library `16.3`**, and **Playwright `1.65`** running against containerized PostgreSQL + Mock ECAP in GitHub Actions, gated by a mandatory **30-teaching-day Shadow Mode** measuring automated vs finalized accuracy separately.

## Justification
Tests actual PostgreSQL GiST/unique constraints and `SKIP LOCKED` races (impossible with SQLite mocks) and prevents professor corrections from masking weak automation in shadow mode.

## Consequences
- **Positive:** High confidence in concurrency, RBAC, and zero `.ts`/`.tsx` compliance; quantitative go/no-go pilot evidence.
- **Negative:** CI runtime (~3–5 min) due to real PostgreSQL + Playwright containers.

## Risks & Reconsideration
- **Reconsideration:** None — mandatory institutional safety gate.

## References
- `REF-027` (`Pytest`, `Vitest`, `Playwright`), `Test_Strategy.md`, `Shadow_Mode_Test_Plan.md`.
