# Technology Compatibility and Version Observation Report

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-COMP-001` |
| **Version** | 3.0 |
| **Status** | PENDING VALIDATION — host runtimes observed; project dependency installation and compatibility remain untested |
| **Document Owner** | Member 1 (Architect) & Member 5 (DevOps/QA) |
| **Intended Audience** | 5-Developer Team, Ops |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Separates dated official compatibility observations from local host-binary presence and untested project dependency installations (`Section 7` requirement: *"A compatible-looking version matrix is not equivalent to an executed compatibility test"*).

---

## 2. Dated Version Observations, Support Lifecycles, and Compatibility Questions

| Component | Verified Version / Release | Support Lifecycle (Verified Official Policy) | OS / CPU Compatibility | Installation / Smoke Test Status (`2026-12-12`) | Unresolved Issues |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PostgreSQL** | `17.11` (local binary) / current supported majors `17`–`19` | PGDG **5-year community support** per major version (no "LTS" tier); current version table lists PG 17.12, PG 18.7, PG 19.0 | macOS ARM64 (`17.11` binary verified), Linux x86_64/ARM64 | Local PostgreSQL host binary was observed. Former DDL execution and restore are historical; the v5 Markdown data model has not been applied to a database. | Local `17.11` trails current `17.12`; test planned production major/patch in Linux container |
| **Python Runtime** | `3.12` / `3.13` as conservative proposed container targets; `3.14.7` observed locally | Active CPython security support | macOS ARM64 (`3.14.7` verified), Linux x86_64/ARM64 | Local interpreter/package versions observed; full application dependency compatibility not tested | Do not infer full stack compatibility from interpreter support alone. Verify exact standard/free-threaded wheels, OS/CPU, and native libraries for the locked package set. Container target remains proposed pending install tests. |
| **Node.js / npm** | `v24.20.0` (observed local host) | Active LTS | macOS ARM64 (`v24.20.0` verified), Linux x86_64/ARM64 | **LOCAL BINARY PRESENT** (`node`, `npm`, `npx`, cached `create-vite@9.1.2`, `playwright@1.61.1`) | Project `npm ci` & Vite build not executed (no `frontend/` yet) |
| **FastAPI / Pydantic / SQLAlchemy / Alembic / Psycopg 3** | Candidate lines `0.167` / `2.14.4` / `2.1.10` / `1.20` / `3.3` | Active release lines; see upstream release records | Standard CPython `3.11`–`3.14` proposed | **NOT INSTALLED LOCALLY** | Resolve exact pins and platform markers in lockfile; run clean `uv sync` on macOS ARM64 and Linux x86_64/ARM64 before approving compatibility |
| **React** | `19.3.1` | npm registry current `latest` tag checked | Node `24.20.0` local; browser target still to define | **NOT INSTALLED LOCALLY** | Verify React DOM pairing and browser support in lockfile/CI |
| **Vite** | `8.4.2` | npm registry current `latest`; requires Node `^20.19.0 || >=22.12.0` | Local Node `24.20.0` satisfies declared engine | **NOT INSTALLED LOCALLY** | React plugin and JS/JSX build still need install/build smoke test |
| **React Router / TanStack Query** | `8.5.4` / `5.108.7` | npm current releases checked; chosen exact versions need lockfile review | Node/browser runtime | **NOT INSTALLED LOCALLY** | Verify app API usage and peer-dependency graph |
| **Tailwind / Zod / React Hook Form / Recharts** | `4.3.5` / `4.6.7` / `7.93.0` / `3.11.3` | npm current releases checked | Node/browser runtime | **NOT INSTALLED LOCALLY** | Check React peer compatibility; verify Tailwind v4 + shadcn JS configuration |
| **Vitest / React Testing Library** | `5.1.2` / `16.3.3` | npm current releases checked | Vitest declares Node `^22.12.0 || ^24.0.0 || >=26.0.0`; local Node `24.20.0` satisfies | **NOT INSTALLED LOCALLY** | Verify Vitest/Vite and RTL/React peer dependency resolution |
| **OpenCV / ONNX Runtime / FFmpeg** | Candidate snapshot `5.1` / `1.32` / `9.1` | Active releases reported by upstream; candidate versions only | Linux x86_64/ARM64; macOS | **NOT INSTALLED LOCALLY** | Verify exact wheel/build license, OpenCV video backend, ONNX Runtime provider, and detector export on target Linux/edge CPU (`DEP-003`) |
| **Docker Engine** | `/usr/local/bin/docker` binary present | Docker Compose v2 | Linux / macOS | **DAEMON NOT RUNNING** locally (`docker info` failed) | Compose stack smoke test deferred to Phase 0 |
| **`uv` Package Manager** | `0.12.11` (`/opt/homebrew/bin/uv`) | Active | macOS ARM64 / Linux | **LOCAL BINARY PRESENT** | Networked lockfile resolution (`uv lock`) deferred to Phase 0 |

The release snapshot was cross-checked against upstream records: [PostgreSQL](https://www.postgresql.org/support/versioning/), [FastAPI](https://pypi.org/project/fastapi/), [Pydantic](https://pypi.org/project/pydantic/), [SQLAlchemy](https://pypi.org/project/SQLAlchemy/), [OpenCV](https://opencv.org/releases/), [ONNX Runtime](https://pypi.org/project/onnxruntime/), [React](https://registry.npmjs.org/react/latest), [Vite](https://registry.npmjs.org/vite/latest), [React Router](https://www.npmjs.com/package/react-router), [TanStack Query](https://www.npmjs.com/package/@tanstack/react-query), [Tailwind](https://registry.npmjs.org/tailwindcss/latest), [Zod](https://www.npmjs.com/package/zod), [React Hook Form](https://www.npmjs.com/package/react-hook-form), [Recharts](https://www.npmjs.com/package/recharts), [Vitest](https://registry.npmjs.org/vitest/latest), and [React Testing Library](https://www.npmjs.com/package/@testing-library/react). These checks confirm published releases and the Vite/Vitest Node engine declarations, not that the full set resolves or runs together. Remaining Alembic, Psycopg, FFmpeg and model-package versions need authoritative per-package verification before a lockfile is approved.

---

## 3. Critical Compatibility Findings

1. **PostgreSQL Support Policy Correction:** Unlike Ubuntu or Node.js, PostgreSQL does **not** designate specific versions as "LTS". Every annual major release receives 5 years of community bugfix/security minor updates (`REF-031`). Choosing PG 17 (supported until Nov 2029) or PG 18/19 in Docker Compose is sound, provided `pg_dump` matches the server major version.
2. **Python Runtime Risk:** The developer workstation runs Python `3.14.7`. A previous claim that ONNX Runtime lacked all Python 3.14 wheel support is too broad; PyPI lists CPython 3.14 artifacts for ONNX Runtime 1.32.0. Execution-provider support and macOS/Linux ARM/x86 wheel compatibility still depend on the specific artifact and native stack. Use Python `3.12` or `3.13` only as a conservative proposed baseline until the complete lockfile is installed and exercised on macOS Apple Silicon and target Linux hardware.
3. **Hardware Acceleration:** No discrete NVIDIA GPU is assumed (`DEP-003`). Target ONNX Runtime `CPUExecutionProvider` (`x86_64` AVX2/VNNI or ARM64) first; evaluate Intel OpenVINO EP only if edge hardware survey confirms Intel iGPU.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 3.0 | 2026-12-12 | Member 1 & Member 5 | Evidence-separated compatibility & local smoke-test report |
| 4.0 | 2026-12-12 | Engineering audit | Reconciled current source-published versions and removed overbroad Python 3.14 wheel claims; full installs still pending |
