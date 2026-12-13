# Frontend Architecture Specification (React + JavaScript + Vite)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `ARCH-FE-001` |
| **Version** | 2.0 |
| **Status** | PROPOSED (Stack Confirmed by Project Owner) |
| **Document Owner** | Member 4 (Frontend Lead) |
| **Intended Audience** | Frontend, Backend, QA Engineers |
| **Last Updated** | 2026-12-12 |

---

## 1. Confirmed Technology Mandate (Zero TypeScript)

Per explicit project-owner specification:
- **Confirmed Frontend Stack:** **React, JavaScript (ES6+), JSX (`.jsx`), and Vite**. Exact versions and supporting libraries require a dated compatibility review before selection.
- **Language boundary:** `.ts`, `.tsx`, TypeScript interfaces/generics, and `tsc` build steps are outside the confirmed frontend scope. Other architecture and state-management choices remain open for evaluation.
- **JavaScript quality options:** Runtime schema validation, JSDoc, linting, accessibility checks, and JavaScript-compatible tests are candidates; select versions after compatibility review.
- **JSX component libraries:** Any selected generator or component library must be configured to output JavaScript/JSX; the specific library and configuration remain proposed.

---

## 2. JavaScript & JSX Project Structure (`frontend/`)

```text
frontend/
├── index.html
├── package.json                # React and Vite versions to be selected after compatibility review; supporting libraries proposed
├── jsconfig.json               # {"compilerOptions":{"baseUrl":".","paths":{"@/*":["./src/*"]}}}
├── components.json             # shadcn/ui config with "tsx": false
├── vite.config.js              # @vitejs/plugin-react + @tailwindcss/vite + alias '@'
├── eslint.config.js            # Flat config + no-restricted-syntax blocking .ts/.tsx
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css               # Tailwind v4 theme variables
    ├── lib/
    │   ├── apiClient.js        # fetch wrapper, AbortSignal, cookie credentials, 401 refresh
    │   ├── queryClient.js      # TanStack Query defaults (staleTime, retry rules)
    │   └── utils.js            # cn() helper
    ├── context/
    │   └── AuthContext.jsx     # Current staff user, roles, scopes, logout
    ├── components/
    │   ├── ui/                 # shadcn/ui .jsx components (Button, Table, Dialog, Badge, Alert...)
    │   ├── layout/             # AppShell.jsx, Sidebar.jsx, RoleSwitcher.jsx, ErrorBoundary.jsx
    │   └── feedback/           # LoadingSkeleton.jsx, EmptyState.jsx, ErrorBanner.jsx, ConfirmModal.jsx
    └── features/
        ├── auth/               # LoginPage.jsx, ProtectedRoute.jsx
        ├── professor/          # Dashboard, AssignedClasses, ActiveSessionReview, StudentRegistry,
        │                       # TimetablePage, ExceptionsPage, HistoryPage, CorrectionsPage, ClassAnalytics
        ├── hod/                # DeptOverview, YearSectionReports, SubmissionsMonitor, ShortageReports,
        │                       # DeptExceptions, EscalatedApprovals
        ├── principal/          # CollegeOverview, DeptComparison, CompliancePage, PolicyConfig, Escalations
        ├── management/         # InstitutionalPerf, TimeSavings, InfraUtilization, CostOverview
        └── admin/              # UsersRoles, PermissionsView, ClassroomsDevices, EcapIntegration,
                                # FailedJobs, SystemMonitoring, AuditHistory, BackupsIncidents
```

---

## 3. Core Architectural Patterns

### 3.1 API Client & Request Cancellation (`src/lib/apiClient.js`)
- Always sends `credentials: 'include'` (`HttpOnly` JWT cookie) and generates/forwards `X-Request-ID`.
- Passes TanStack Query's `{ signal }` directly to `fetch(..., { signal })` so navigating away or changing date/section filters cancels stale requests cleanly.
- Validates critical API payloads with Zod schemas (`.safeParse()`) in dev/test and logs structured contract drift errors to `/api/v1/telemetry/client-error` without crashing the UI (`ErrorBoundary.jsx`).

### 3.2 Authentication & Role-Protected Routes
- `<ProtectedRoute allowedRoles={['PROFESSOR', 'HOD']} />` verifies loaded `AuthContext` roles before rendering workspace chunks (`React.lazy` code splitting).
- **Important:** Backend still enforces every scope rule (`SEC-002`); frontend route guards prevent accidental navigation only.
- **No Student Portal:** `/login` rejects any student concept; no student registration or student password reset routes exist.

### 3.3 Accessibility, Performance & Browser Compatibility
- **Target Browsers:** Chrome/Edge 120+, Firefox 120+, Safari 17+ (desktop & tablet responsive).
- **WCAG 2.1 AA:** Semantic landmarks, keyboard shortcuts on Active Session Review (`P` = Present, `A` = Absent, `L` = Late, `Tab/Arrow` navigation) to achieve `< 30 second` review target (`NFR-005`, `NFR-009`), ARIA live regions for toast/sync updates.

---

## 4. Complete Workspace & Screen Specifications

*(All screens implement standardized `LoadingSkeleton`, `EmptyState`, `ErrorBanner` with Retry, and `ConfirmModal` for destructive/approval actions.)*

### 4.1 Professor Workspace (12 Screens)
1. **Professor Dashboard (`/prof/dashboard`):** Today's schedule timeline, active period countdown, pending review alerts, quick "Open Active Session" CTA (`API-SCH-05`, `API-ATT-03`).
2. **Assigned Classes (`/prof/classes`):** Assigned `(subject, section, room)` cards + roster counts (`API-SCH-06`).
3. **Student Registry (`/prof/students`):** Searchable 70-student table, Individual Registration modal (`API-STU-01`), Bulk CSV/XLSX Import wizard with Dry-Run preview & row-level error downloader (`API-STU-02`), Audited Edit modal with mandatory reason (`API-STU-03`).
4. **Student Enrollment (`/prof/enrollments`):** View section & elective rosters; request transfer (`API-ENR-01`).
5. **Timetable (`/prof/timetable`):** Weekly Mon–Sat grid with breaks clearly grayed (`10:10–10:35`, `13:05–14:05`), `authorized laboratory room`/`authorized laboratory room` badges, and "Request Delay / Room Swap / Extra Class" action (`API-SCH-01`, `API-SCH-03`, `API-SCH-04`).
6. **Active Session (`/prof/sessions/:id`):** Shows trigger countdown (`start + 15 min`), device health badge (`OK` / `MANUAL FALLBACK`), anonymous room occupancy comparison (`Observed: 64 | Verified: 62`), and quick transition to Review.
7. **Attendance Review (`/prof/sessions/:id/review`):** **Core <30s screen.** Exception-first table: `PENDING_REVIEW` students pinned at top! Bulk "Mark All Verified Present", individual Present/Absent/Late/Excused toggles, optimistic-locked "Approve & Queue ECAP Sync" button (disabled while any `PENDING_REVIEW` remains).
8. **Attendance Exceptions (`/prof/exceptions`):** Cross-session list of unresolved students, late arrivals, and camera-outage manual fallbacks (`API-ATT-04`).
9. **Historical Attendance (`/prof/history`):** Filterable past sessions with sync badge (`CONFIRMED`, `PENDING`, `CONFLICT`) & "Request Correction" trigger.
10. **Correction Requests (`/prof/corrections`):** Submit/track corrections with mandatory `reason` (`>=15 chars`) and version history drawer (`API-COR-01`).
11. **Correction Approvals (`/prof/approvals`):** Approve/reject self-window requests if policy permits (`API-COR-02`).
12. **Class Analytics (`/prof/analytics`):** Subject-wise %, student shortage list (`<75%`), completeness badge (`API-ANA-01`).

### 4.2 HOD Workspace (6 Screens)
- **Dept Overview (`/hod/dashboard`):** Today's dept attendance %, pending/failed faculty submissions, room conflicts, repeated camera alerts (`API-ANA-02`).
- **Year & Section Reports (`/hod/reports`):** Filter by academic year (independent lunch/break schedules), section, subject, date range; CSV export.
- **Faculty Submission Status (`/hod/submissions`):** Traffic-light matrix of Period 1–7 completion across all sections.
- **Attendance Shortage Reports (`/hod/shortages`):** Pre-exam shortage threshold filter (`<75%`, `<65%`) with unresolved-record warning flags.
- **Department Exceptions (`/hod/exceptions`):** Unresolved sessions, ECAP reconciliation mismatches, neutral correction frequency trends.
- **Escalated Approvals (`/hod/approvals`):** Approve/reject out-of-window corrections, section transfers, and faculty substitutions (`API-COR-02`, `API-ENR-01`).

### 4.3 Principal Workspace (5 Screens)
- **College Overview (`/principal/dashboard`):** Institution-wide attendance %, pending dept syncs, unresolved counts (`API-ANA-03`).
- **Department Comparisons (`/principal/departments`):** Recharts bar/trend comparison across departments with uniform calculation rules.
- **Academic Compliance (`/principal/compliance`):** Pre-exam eligibility indicators, accreditation audit export.
- **Policy Configuration (`/principal/policies`):** Versioned attendance rules (trigger offset, grace minutes, shortage threshold, lab unit mode, correction windows) (`API-ADM-05`).
- **Escalated Academic Issues (`/principal/escalations`):** Locked-record correction approvals & holiday declaration cascade (`API-SCH-03`).

### 4.4 Management Workspace (5 Screens — Zero Student PII)
- **Institutional Performance (`/mgmt/performance`)**, **Faculty Time Savings (`/mgmt/time-savings`)**, **Infrastructure Utilization (`/mgmt/infra`)**, **Operational Cost (`/mgmt/costs`)**, **Aggregate Analytics (`/mgmt/analytics`)**: Recharts visualizations consuming strictly aggregate `API-ANA-04` endpoints.

### 4.5 Administrator Workspace (8 Screens — `SYS_ADMIN` & `ECAP_ADMIN`)
- **Users & Roles (`/admin/users`)**, **Permissions Matrix (`/admin/permissions`)**, **Classrooms & Devices (`/admin/devices`)**, **ECAP Integration (`/admin/ecap`)**, **Failed Jobs & Outbox (`/admin/jobs`)**, **System Monitoring (`/admin/monitoring`)**, **Audit History (`/admin/audit`)**, **Backups & Incidents (`/admin/incidents`)**.
- `SYS_ADMIN` sees **zero** buttons to mark or edit student attendance.

---

## 5. Key Screen Wireframes

### 5.1 Professor Active Session & <30s Exception-First Review
```text
+-----------------------------------------------------------------------------------+
| [AI & DS] III B.Tech Sem II Sec 1 | MON P1: CNAP (08:30-09:20) | Room: authorized lecture room     |
| Session: COLLECTION_OPEN | Triggered: 08:45 IST | Camera: OK (Observed: 64 / 70)  |
+-----------------------------------------------------------------------------------+
| [!] 3 PENDING REVIEW (Action Required)      [Mark Remaining Absent] [Manual Mode] |
| +------------+------------------+------------+-----------------+----------------+ |
| | Roll No    | Name             | Evidence   | Decision        | Action         | |
| | [opaque test reference] | [authorized display name]     | None       | [PENDING_REV]   | [P] [A] [L] [E]| |
| | [opaque test reference] | [authorized display name]       | Late +16m  | [PROPOSED_LATE] | [P] [A] [L] [E]| |
| | [opaque test reference] | [authorized display name]       | None       | [PENDING_REV]   | [P] [A] [L] [E]| |
| +------------+------------------+------------+-----------------+----------------+ |
| [v] 67 VERIFIED PRESENT (RFID Kiosk / Confirmed)            [Expand / Edit List]  |
|-----------------------------------------------------------------------------------|
| Summary: Present: 67 | Absent: 0 | Late: 0 | Pending: 3  (Resolve Pending first)  |
|                                       [ Save Draft ]  [ Approve & Sync to ECAP ]  |
+-----------------------------------------------------------------------------------+
```

### 5.2 ECAP Reconciliation & Failed Jobs Queue (`ECAP_ADMIN`)
```text
+-----------------------------------------------------------------------------------+
| ECAP Integration & Outbox Console | Adapter: MOCK_ECAP_V1 | Health: REACHABLE     |
+-----------------------------------------------------------------------------------+
| [Outbox Summary] Pending: 2 | Unknown Outcome: 1 | Conflict: 1 | Confirmed: 412   |
| +----------+--------------+-----------------+----------------+------------------+ |
| | OutboxID | Session      | Sync State      | Last Error     | Action           | |
| | OBX-901  | MON P1 CNAP  | UNKNOWN_OUTCOME | HTTP Timeout   | [Reconcile Now]  | |
| | OBX-884  | SAT P3 CNAP  | CONFLICT        | ECAP Modified  | [Inspect Diff]   | |
| +----------+--------------+-----------------+----------------+------------------+ |
+-----------------------------------------------------------------------------------+
```

## 6. Diagram & Revision History
- Component Diagram: [05_frontend_components.mmd](./diagrams/05_frontend_components.mmd)

| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 4 | Complete React + JS + JSX + Vite architecture, 36 screens, wireframes |
