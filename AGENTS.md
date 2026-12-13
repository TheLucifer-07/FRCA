# Repository instructions

## Required reading

Read `README.md`, `PROJECT_STATE.md`, `PLANS.md`, then `DOCUMENTATION_INDEX.md` before changing project documentation. For a domain change, read its canonical document from the index and the relevant requirement IDs.

## Authority and scope

- Current normative sources are the v6.1 documents linked by `DOCUMENTATION_INDEX.md`. Archived v5.0 documents are historical evidence only.
- Keep all states explicit: proposed, implemented, tested, verified, approved, deployed, and blocked are different claims. Never report a plan as implementation or a check that was not run.
- Preserve stable requirement IDs and trace changes through requirements, design, acceptance criteria, and backlog.
- The project is faculty and specifically authorized staff only. Do not add student accounts, student apps, facial recognition, or automatic absence decisions.
- PostgreSQL is authoritative. Redis is an optional cache only; do not place durable jobs, audit evidence, approvals, or authoritative records in Redis.
- The application direction is React Native mobile first, React web second, and Rust/Axum/SQLx backend. Python is restricted to the separately owned internal AI/ML subsystem.
- Do not introduce application code, SQL migrations, deployment configuration, synthetic data, or generated artifacts while doing documentation-only work.

## Change practice

- Keep one canonical specification per domain. Link to it instead of copying requirements into competing documents.
- Do not invent institutional facts, hardware, service costs, approvals, or policy. Mark unknowns as blockers and name the owner/evidence needed.
- Do not delete source material or unrelated user changes. Move superseded specifications to a labeled archive and document the mapping.
- Avoid dependency/version pins until compatibility is confirmed in a real project build. Date any time-sensitive upstream research.
- Follow the task's stated validation scope. Report exactly which documentation checks were run and their limits.
