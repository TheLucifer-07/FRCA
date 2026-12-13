# ADR-001: React and JavaScript (ES6+/JSX) for Staff Frontend

- **ADR Identifier:** `ADR-001`
- **Title:** Use React with JavaScript (ES6+) and JSX instead of TypeScript for the Staff Frontend
- **Status:** **CONFIRMED** (Explicitly mandated by Project Owner)
- **Date:** 2026-12-12

## Context
`Attendance_Project_Idea_v1.0.md` §11.3 originally listed TypeScript as a candidate frontend language, and `fastapi/full-stack-fastapi-template` defaults to TypeScript. However, the project owner has explicitly fixed the frontend stack to **React, JavaScript (ES6+), JSX, and Vite** with zero `.ts`/`.tsx` files.

## Requirements
- `NFR-010` (Maintainability by 5-student team and future B.Tech cohorts), `NFR-011` (<30s professor review UI), `NFR-009` (WCAG 2.1 AA accessibility).

## Alternatives Considered
1. **React + JavaScript (ES6+) + JSX + Vite + Zod + JSDoc**
2. React + TypeScript + TSX
3. Server-rendered Jinja2 / HTMX

## Evaluation Criteria
Team velocity, compliance with owner mandate, runtime payload safety, onboarding simplicity, accessible component support.

## Decision
Build the staff web portal in **React, JavaScript (ES6+), `.jsx` components, and Vite**, confirming exact versions during implementation planning; enforce `"tsx": false` in shadcn/ui `components.json`, `jsconfig.json` path aliases, Zod runtime validation, JSDoc type comments, and ESLint rules banning `.ts`/`.tsx`.

## Justification
Honors the confirmed project-owner requirement while retaining modern UI ergonomics, TanStack Query caching, and schema-checked API boundaries via Zod.

## Consequences
- **Positive:** Zero `tsc` build step; lower onboarding barrier; clean alignment with team preference.
- **Negative:** No compile-time type checking; typos in prop names or API fields require runtime/test guards.
- **Security Implications:** React JSX auto-escaping + Zod input schemas + CSP protect against XSS/malformed payloads; `HttpOnly` cookies avoid JS token exposure.
- **Operational Implications:** CI enforces `find frontend/src -name '*.ts*' | exit_if_found` check.
- **Cost Implications:** `$0` (MIT OSS).

## Risks & Conditions Requiring Reconsideration
- **Risk:** Silent payload drift between FastAPI and React components. *Mitigation:* Zod schemas + contract review against `API_Specification.md`.
- **Reconsideration Trigger:** Explicit written project-owner authorization to migrate to TypeScript in a future version.

## References
- `REF-003` (`facebook/react`), `REF-007` (`shadcn/ui` `"tsx": false`), `REF-009` (`Zod`).
