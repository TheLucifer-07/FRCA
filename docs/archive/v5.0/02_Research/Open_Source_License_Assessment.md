# Open-Source License Assessment

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-LIC-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED |
| **Document Owner** | Member 1 (Architect) & Member 5 (Security/Ops) |
| **Intended Audience** | Engineering Team, College Management, Legal Reviewers |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Audits every dependency's open-source license to ensure institutional ownership, freedom from unexpected copyleft source-disclosure obligations, and safe redistribution/handover.

## 2. License Risk Classification

| Category | Licenses | Institutional Obligation | Policy |
| :--- | :--- | :--- | :--- |
| **Permissive** | MIT, Apache-2.0, BSD-3-Clause, PostgreSQL License | Retain copyright & license notices; Apache-2.0 includes express patent grant | **Preferred / Unrestricted** |
| **Weak Copyleft (Library)** | LGPL-2.1+, LGPL-3.0-only | Dynamic linking / separate Python package boundary keeps application code independent; distribute modified library source only if library itself is modified | **Allowed with boundary discipline** |
| **Strong Copyleft** | GPLv3 | Derivative works must be licensed under GPLv3 if distributed | **Prohibited in application codebase** |
| **Network Copyleft** | AGPL-3.0 | Network interaction by remote users triggers full application source disclosure | **Prohibited for app/ML libraries; isolated ops tools only** |
| **Documentation** | CC BY-SA 4.0 | Attribution + ShareAlike for derived standards docs | **Reference/Standards only** |

## 3. Specific Dependency Risk Rulings

### 3.1 Ultralytics YOLO (`AGPL-3.0`) -> **REJECTED**
- **Risk:** Using Ultralytics libraries or weights trained with Ultralytics in an institution-wide web-connected platform triggers AGPL-3.0 source-disclosure obligations unless a paid Enterprise License is purchased.
- **Resolution:** Use **Apache-2.0** models (`lyuwenyu/RT-DETR` or `Megvii-BaseDetection/YOLOX`) exported to **ONNX Runtime (MIT)**.

### 3.2 FFmpeg (`LGPL-2.1+` vs `GPL-2.0+` vs `nonfree`) -> **RESTRICTED BUILD**
- **Risk:** Compiling or installing an FFmpeg binary built with `--enable-gpl` (e.g., libx264) or `--enable-nonfree` upgrades FFmpeg to GPLv2+ or makes it unredistributable.
- **Resolution:** Edge-worker containers must use standard OS/distro **LGPL-2.1+ FFmpeg** builds invoked via subprocess CLI or dynamic linking (`--disable-gpl`), or OpenCV `VideoCapture` over RTSP without GPL codec bundling.

### 3.3 Psycopg 3 (`LGPL-3.0-only`) -> **ALLOWED**
- **Analysis:** `psycopg` / `psycopg_binary` is installed as an unmodified external PyPI wheel via `uv` / `pip`. Under LGPL-3.0, unmodified dynamic/package usage does not copyleft our FastAPI codebase, provided `pyproject.toml` allows relinking/upgrading `psycopg`.

### 3.4 Frappe Education (`GPLv3`) -> **CONCEPTUAL REFERENCE ONLY**
- **Analysis:** Inspected purely via documentation/architecture study. Zero source files, migrations, or schemas are copied.

### 3.5 Grafana (`AGPLv3`) -> **ISOLATED INTERNAL OPS TOOL**
- **Analysis:** Grafana runs as an unmodified upstream container strictly for internal infrastructure operators (SysAdmin/DevOps), never modified or embedded inside our staff web application. Prometheus (`Apache-2.0`) and structured JSON logs remain independent.

### 3.6 Documentation Compliance Checklist
- Generate a Software Bill of Materials (`SBOM` via CycloneDX / `uv export` + `npm ls`) in CI.
- Maintain a `THIRD_PARTY_NOTICES.md` file in the implementation repo containing MIT/Apache/BSD/LGPL notices.

## 4. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 & Member 5 | Completed dependency license compliance ruling |
