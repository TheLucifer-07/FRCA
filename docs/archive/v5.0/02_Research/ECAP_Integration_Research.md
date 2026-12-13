# ECAP Integration Research

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-ECAP-001` |
| **Version** | 2.0 |
| **Status** | RESEARCHED (Vendor Access Pending — `DEP-006`, `DEP-007`) |
| **Document Owner** | Member 1 (Architecture & ECAP Integration Lead) |
| **Intended Audience** | Engineering Team, ECAP Administrator, Principal |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Documents verified findings regarding Webpros ECAP integration capabilities, separates confirmed public facts from institutional assumptions, and establishes a safe, non-invasive integration boundary.

## 2. Verified Findings on ECAP (`REF-029`)

- **Vendor:** Webpros Solutions Pvt Ltd (Visakhapatnam, Andhra Pradesh, India).
- **Product:** ECAP (Engineering College Automation Package), a proprietary ERP deployed per institution (`ecap.<college>.ac.in`).
- **Public API Availability:** **No public REST API documentation, OpenAPI spec, or public developer sandbox exists.**
- **Known Integration Patterns Observed in Institutional Deployments:**
  1. Hardware biometric/RFID sync via *Student Bio-ID* mapping and vendor-supplied middleware or cron sync utilities.
  2. Vendor-configured webhooks, SOAP/REST endpoints, or database staging tables provisioned strictly under an institutional Service Level Agreement (SLA) / support ticket.
  3. Administrative Excel/CSV bulk import/export templates inside ECAP staff portals.

## 3. Explicitly Prohibited Integration Approaches

1. **No Unsanctioned Browser Automation / Scraping:** Automating ECAP web logins via headless Playwright/Selenium against production ECAP UI or bypassing CAPTCHAs/auth is prohibited — brittle to UI updates, violates institutional security boundaries, and creates audit ambiguity.
2. **No Direct Unapproved Production DB Writes:** Never write directly into ECAP's underlying MySQL/SQL Server tables without written vendor + ECAP Admin authorization.
3. **No Invented Endpoints:** All REST paths documented in our `MockECAP` specification are explicitly labeled **proposed internal mock contracts**, NOT real Webpros endpoints.

## 4. Viable Authorized Integration Pathways (Ranked)

| Priority | Pathway | Description | Requires Vendor/IT Action? |
| :---: | :--- | :--- | :--- |
| **Path 1 (Preferred)** | **Vendor-Authorized REST / Webhook API** | Authenticated HTTPS service-to-service API with idempotency key and reconciliation read endpoint. | Yes (Webpros SLA ticket via ECAP Admin) |
| **Path 2 (Practical Fallback)** | **Authorized Staging Table / Middleware Sync** | Agreed intermediate DB table or middleware agent owned by ECAP IT that ingests approved period batches. | Yes (College IT + Webpros) |
| **Path 3 (Zero-Vendor-Change Fallback)** | **Signed Official Batch Export (CSV/XLSX)** | Our platform generates ECAP-formatted attendance batch files per session/day for authorized upload, tracking checksums & manual upload confirmation. | Minimal (ECAP Admin confirms CSV column format) |

## 5. Questions Required from ECAP Administrator (`DEP-006`, `DEP-007`)

1. Exact installed ECAP version and hosting model (on-premise college server vs vendor-hosted).
2. Whether Webpros provides an attendance push API, staging DB interface, or bulk CSV import.
3. Exact canonical attendance unit in ECAP for: (a) 3-period labs (`DL LAB`), (b) consecutive theory slots (`DM` P6–P7), (c) special slots (`Weekly`, `Sports`, `Counselling`).
4. Official primary key formats for `student_id`, `subject_code`, `faculty_id`, `section_id`, and `period_slot`.
5. Availability of a non-production ECAP test/staging instance for Stage 1 integration testing.

## 6. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 1 | Documented verified ECAP public findings and authorized integration paths |
