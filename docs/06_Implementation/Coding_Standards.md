# Engineering Coding Standards

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `IMPL-STD-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED |
| **Document Owner** | Member 1 & Member 4 |
| **Intended Audience** | All 5 Developers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Establishes uniform quality, maintainability, and language rules across Python backend/edge code and React + JavaScript frontend code.

## 2. Frontend Standards (React + JavaScript ES6+ + JSX — ZERO TypeScript)

1. **File Extensions:** Components strictly `.jsx`; utilities/hooks/API modules strictly `.js`. **Zero `.ts` or `.tsx` files permitted.**
2. **shadcn/ui Rule:** `components.json` MUST retain `"tsx": false`. Never paste TypeScript snippets from shadcn docs without stripping type annotations to JSDoc + Zod.
3. **Runtime Validation:** Define Zod schemas (`src/features/*/schemas.js`) for every form and critical API response.
4. **JSDoc:** Annotate shared helpers and custom hooks with `@param` and `@returns` JSDoc tags.
5. **Linting & Formatting:** ESLint flat config (`eslint-plugin-react`, `react-hooks`, `jsx-a11y`, `no-unused-vars`) + Prettier (`singleQuote: true`, `printWidth: 100`).

## 3. Backend & Edge Standards (Python 3.12+)

1. **Formatting & Linting:** `ruff check` + `ruff format` (88–100 char lines) enforced in CI.
2. **Typing & Docstrings:** Full Python type annotations (`from __future__ import annotations`, PEP 604 `X | None`) on all services, schemas, and adapters; concise docstrings on every public class/function.
3. **Database Hygiene:** Zero raw string-interpolated SQL; use SQLAlchemy 2.1 `select()` statements; bind explicit `with db.begin():` transaction boundaries in services (never commit inside loops or HTTP routers).
4. **Timezone Discipline:** Never call naive `datetime.now()` or `datetime.utcnow()`; always use `datetime.now(timezone.utc)` or `ZoneInfo("Asia/Kolkata")`.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 4 | Python & pure JS/JSX coding standards |
