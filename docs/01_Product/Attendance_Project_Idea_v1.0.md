# Intelligent Academic Attendance Automation Platform
> **Historical source baseline:** This document preserves the supplied v1.0 concept and its original proposals. Where it mentions TypeScript, synthetic datasets, mock ECAP, or other superseded implementation ideas, the current v5.0 requirements and specifications take precedence.


> **PRESERVED v1.0 BASELINE NOTICE (v2.0 Errata):**
> This document preserves the original Version 1.0 product baseline (archived verbatim at [Attendance_Project_Idea_v1.0.md](../references/original/Attendance_Project_Idea_v1.0.md)).
> **Confirmed v2.0 Override:** Section 11.3 below originally listed `TypeScript` as a candidate frontend language. Per confirmed project-owner direction in Version 2.0, the frontend is fixed to **React, JavaScript (ES6+), JSX, and Vite** with **zero TypeScript** (see [ADR-001](../04_Architecture/decisions/ADR-001-frontend-react-javascript.md) and [Frontend_Architecture.md](../04_Architecture/Frontend_Architecture.md)). All other baseline requirements remain preserved and expanded in the v2.0 engineering documentation suite.

> **Project Idea & Requirements Baseline — Version 1.0**
>
> A staff-operated attendance automation platform that connects existing classroom infrastructure with ECAP, beginning with a 70-student pilot in AI & DS and designed for potential institution-wide adoption.

| Document information | Details |
| --- | --- |
| Status | Product concept — feasibility and institutional approval pending |
| Prepared for | Project team, faculty, HOD, principal, management and technical reviewers |
| Development team | Five students |
| Department | Artificial Intelligence & Data Science (AI & DS) |
| Initial cohort | III B.Tech, II Semester, Section 1; 70 students |
| Existing academic system | ECAP |
| Future deployment objective | 10,000–11,000 students |
| Document date | 12 December 2026 |

## 1. Problem statement

Our college currently uses ECAP for academic administration and attendance. Professors take attendance manually during classes and record it in ECAP. This consumes teaching time, creates repetitive administrative work and can lead to errors or delayed updates.

We propose an intermediate platform that automates the collection, validation, review and synchronization of attendance while preserving ECAP as the official academic system. The platform should use existing college infrastructure wherever it is suitable, reduce faculty workload and make attendance records reliable and accountable.

The project is not intended to replace ECAP or create a second student portal.

## 2. Product vision and objectives

Build a dependable academic attendance infrastructure, not merely a computer vision demonstration.

- Initiate attendance automatically for each eligible period, 15 minutes after its scheduled start, subject to authorized changes and college policy.
- Associate each attendance record with the correct student, subject, professor, date, period and academic session.
- Reuse existing classroom CCTV infrastructure for authorized computer vision observations where technically appropriate.
- Support reliable individual presence verification and faculty review.
- Provide role-specific operational dashboards and academic analytics.
- Prevent duplicate records, unauthorized changes, wrong-period submissions and silent synchronization failures.
- Preserve the existing student experience: students view their official attendance only in ECAP.
- Begin with our own class of 70 students; expand only after measured reliability, affordability and institutional acceptance.

## 3. Original idea and proposed verification boundary

The team's original idea is to register each student's facial information once, associate it with their ECAP identifier and use classroom CCTV footage to identify students and automate attendance. This is a proposed concept, not a validated or approved technical capability.

Passive one-to-many biometric identification introduces privacy, security, misidentification and accessibility risks. Existing cameras may not provide sufficient visibility, particularly for students in the back rows or laboratories. A missing observation cannot establish that a student is absent.

For the initial operational pilot, the recommended boundary is anonymous classroom occupancy observations combined with independently authenticated individual presence verification (for example, an institution-approved college ID credential) and professor confirmation. No separate student application is required. Anonymous occupancy alone cannot establish individual attendance. The precise verification method remains open; any separate biometric proposal requires institutional and legal review, appropriate data protections and an accessible non-biometric alternative. Continuous individual tracking and a centralized facial identity database for passive CCTV surveillance are outside the recommended MVP scope.

## 4. Project scope and assumptions

| Area | Initial pilot | Future direction |
| --- | --- | --- |
| Students | 70 in AI & DS, III B.Tech, Section 1 | 10,000–11,000 across the institution |
| Schedule | Seven periods, Monday–Saturday | Configurable year, department and section schedules |
| Locations | Assigned lecture room, AB-05 and AB-04 where applicable | Multiple classrooms, labs and buildings |
| Staff | Assigned professors and pilot administrators; scoped HOD reporting | All authorized institutional roles |
| Student access | ECAP only | ECAP only unless requirements change |
| Integration | Mock ECAP or approved test interface | Authorized production integration |
| Deployment | Local-first, small modular platform | Distributed processing as justified by benchmarks |

No new learning management system, examination portal, fee system or general ERP is in scope. The pilot must not modify official attendance until approvals and validation are complete.

## 5. Student registration and identity lifecycle

Authorized professors should register and maintain the students within their assigned scope. The initial 70 records may be imported from an approved Excel/CSV roster; ECAP identifiers must be checked before activation.

| Student record | Purpose |
| --- | --- |
| Internal student ID | Stable local reference |
| ECAP registration ID and roll number | Authoritative identity mapping |
| Full name | Staff-facing identification |
| Department, academic year, semester, section | Academic association |
| Admission batch | Enrollment context |
| Enrollment and verification status | Eligibility for attendance operations |
| Record version, authorized actor and timestamps | Accountability and history |

PostgreSQL is recommended for operational data; Excel/CSV is only an import/export format. Validate missing fields, duplicate identifiers and invalid enrollment before accepting an import. Identity-critical changes require revalidation. Transfers, lateral entry, elective enrollment, semester progression, graduation and deactivation must preserve applicable historical academic records. Collect only necessary information; apply approved retention and deletion rules.

## 6. Actual pilot timetable

The supplied timetable identifies III B.Tech, II Semester, Section 1, 2023 admitted batch, effective 07.12.2026. It also displays AY 2025–2026; that apparent inconsistency needs departmental confirmation before official use.

All times below are local college time (Asia/Kolkata), in 24-hour format.

| Slot | Starts | Ends | Default attendance trigger |
| --- | --- | --- | --- |
| Period 1 | 08:30 | 09:20 | 08:45 |
| Period 2 | 09:20 | 10:10 | 09:35 |
| Morning break | 10:10 | 10:35 | Disabled |
| Period 3 | 10:35 | 11:25 | 10:50 |
| Period 4 | 11:25 | 12:15 | 11:40 |
| Period 5 | 12:15 | 13:05 | 12:30 |
| Lunch break | 13:05 | 14:05 | Disabled |
| Period 6 | 14:05 | 14:55 | 14:20 |
| Period 7 | 14:55 | 15:45 | 15:10 |

Each regular period is 50 minutes. Morning break is 25 minutes; lunch is 60 minutes. Scheduled teaching slots total 350 minutes per day. Attendance processing must not start during breaks; this does not change the separate security CCTV operations.

### 6.1 Weekly timetable

Subject abbreviations are preserved as supplied rather than expanded without confirmation.

| Day | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Monday | CNAP | CNS | DL | SPM | NLP | DM | DM |
| Tuesday | CNS | DL | DL LAB | DL LAB | DL LAB | NLP | CNAP |
| Wednesday | Weekly | Weekly | CNAP | CNS | NLP | DL | SPM |
| Thursday | DL | CNAP | NLP | NLP | NLP | SPM | CNS |
| Friday | Technical Paper Writing | Technical Paper Writing | DM | NLP | SPM | NLP | Sports |
| Saturday | Soft Skills | Soft Skills | CNAP | DM | DM | SPM | Counselling |

Tuesday DL LAB (P3–P5) is in AB-05. Thursday NLP (P3–P5) is in AB-04; its formal event type needs confirmation. The repeated cells represent merged or consecutive timetable slots, not a decision that each must have a separate attendance collection. Confirm how ECAP counts labs, consecutive periods, Weekly, Technical Paper Writing, Soft Skills, Sports and Counselling.

### 6.2 Academic scheduling requirements

Different years may have different breaks, lunch times, period lengths and working hours. The scheduler must resolve the applicable institutional calendar, academic year, department, section, timetable version and approved daily overrides. It must handle:

- Holidays, examinations, free periods, breaks and cancelled classes.
- Faculty substitutions, delayed starts, additional classes and room changes.
- Multi-period laboratories, elective rosters, seminars, workshops and special activities.
- Late arrivals, early departure, temporary absence, medical leave and approved academic exemptions according to college rules.

The 15-minute offset is an initiation rule, not an automatic absence deadline or proof of attendance duration. Scheduled start, actual start, collection, approval and synchronization times are distinct.

## 7. End-to-end operational workflow

1. Synchronize or import authorized academic data: students, faculty, subjects, room allocations and timetable.
2. Resolve the actual eligible academic session and its student roster.
3. Calculate its attendance trigger using the configured offset and approved session timing.
4. At the trigger, initiate authorized classroom observations and collect individual verification evidence.
5. Validate the evidence against the session, roster and attendance policy; identify missing or conflicting records.
6. Present attendance and exceptions to the assigned professor for review and approval.
7. Persist approved records and an audit history before submitting to ECAP through an authorized interface.
8. Reconcile the official ECAP result against approved records; expose failures and conflicts for recovery.
9. Preserve correction history and prepare for the next eligible session.

For example, Monday CNAP starts at 08:30; its default attendance trigger is 08:45. CNS starts at 09:20, with a separate trigger at 09:35. No new attendance collection begins during the 10:10–10:35 break.

## 8. Stakeholder roles and product expectations

These are proposed requirements derived from the stakeholder analysis, not yet validated through actual staff interviews. Access is role-based and scope-based; the backend must enforce permissions independently of the user interface.

| Role | Scope and responsibility |
| --- | --- |
| Professor | Assigned students and sessions; registration, identity edits, attendance review, correction requests, authorized historical correction approvals and class analytics |
| HOD | Department-wide oversight, year/section analytics, faculty submissions, enrollment changes, academic coordination and escalated approvals |
| Principal / Vice Principal | Institution-wide analytics, academic policies, compliance and escalated academic decisions |
| Management | Aggregate institutional performance, costs, time savings, infrastructure effectiveness and strategic oversight |
| Administrator / maintenance | System-wide technical configuration, users, permissions, devices, ECAP connectivity, security, backups and recovery |
| ECAP administrator | Authorize and oversee supported integration, official record integrity and reconciliation |
| Student | No platform login or dashboard; view official attendance in ECAP and raise disputes through existing college channels |

Additional roles such as class in-charge, academic coordinator, examination staff or IT support should be configurable. Professors can approve historical corrections within their assigned scope and permitted correction window. Sensitive or locked records require the applicable higher-level approval. Full technical administration must not imply unrestricted academic modification or the ability to erase audit history.

### 8.1 Student perspective

| Concern | Required platform behaviour |
| --- | --- |
| Camera cannot see me, or I sit in the last row | Missing camera evidence must not become absence; seating must not disadvantage students. |
| I wear glasses, a mask or have accessibility needs | Provide an accessible alternative verification method. |
| I arrive late or briefly leave for the washroom | Apply official rules and allow legitimate exceptions. |
| Professor starts late, or class moves to a lab | Resolve the actual session and its location. |
| My academic year has different lunch timing | Respect the correct schedule. |
| Camera or server fails | Preserve access to attendance through manual fallback. |
| ECAP shows an incorrect absence | Provide professor-led correction and verified synchronization. |
| Someone changes my attendance | Maintain authorized correction history. |
| I graduate or discontinue | Apply approved retention and deletion policies. |

### 8.2 Professor perspective

| Concern | Required platform behaviour |
| --- | --- |
| Manual attendance wastes teaching time | Automatically initiate attendance at the correct time. |
| I teach different subjects and sections | Resolve assigned academic context and subject-specific roster. |
| Students need registration or profile updates | Provide bulk import, individual registration and audited authorized edits. |
| A present student is missed | Provide exception review and correction. |
| I start late, swap periods, teach an extra class or change rooms | Support authorized session and timetable overrides. |
| I conduct labs or teach electives | Apply correct block rules and enrollment rosters. |
| I make an incorrect submission or receive a historical dispute | Provide correction, approval and resynchronization. |
| Camera, internet or ECAP fails | Provide manual fallback and durable queued records. |
| I need shortage reports | Provide student-wise and subject-wise analytics. |
| Another professor modifies my class | Enforce scope restrictions and audit changes. |
| I do not want two complicated portals | Provide a simple staff interface integrated with ECAP. |

### 8.3 HOD perspective

| Concern | Required platform behaviour |
| --- | --- |
| Multiple years and sections have different schedules | Provide independent schedules and a department dashboard. |
| Attendance submissions are incomplete | Show pending, failed and unsynchronized sessions. |
| Students have attendance shortages | Provide filtered student/subject reports before deadlines. |
| Students transfer or semesters change | Update enrollments and academic assignments without losing history. |
| Staff are absent or activities change | Support substitute faculty, special sessions and room conflict validation. |
| Frequent corrections or student disputes occur | Show correction history and review patterns without presuming misconduct. |
| Professors apply inconsistent rules | Enforce approved versioned policies. |
| Devices repeatedly fail | Show department-specific infrastructure incidents. |
| Local records disagree with ECAP | Provide reconciliation and discrepancy reports. |
| I need to report to the principal | Provide consistent comparisons, scoped reports and exports. |
| Unauthorized staff access department data | Enforce departmental access restrictions. |

### 8.4 Principal perspective

| Concern | Required platform behaviour |
| --- | --- |
| College-wide scale and attendance visibility | Provide scalable institution-wide and department-wise analytics. |
| Students may have shortages before examinations | Surface incomplete records, shortage reports and policy-defined eligibility indicators. |
| Unauthorized changes or serious disputes occur | Maintain protected audit history and authorized review. |
| Incorrect automatic absences harm students | Require resolution of uncertain evidence before official submission. |
| Policies, holidays or calendars change | Apply authorized updates and cancel affected jobs. |
| The platform becomes unavailable | Maintain business continuity and manual fallback. |
| I need to know the benefit | Measure actual faculty time savings and system effectiveness. |
| Sensitive data is processed | Enforce privacy, security and retention requirements. |
| Accreditation or academic audits require evidence | Provide accurate, traceable and exportable records. |
| ECAP changes or developers graduate | Maintain adaptable integration, documentation and institutional ownership. |

### 8.5 College management perspective

| Concern | Required platform behaviour |
| --- | --- |
| Why invest in this platform? | Demonstrate measurable improvement over manual attendance. |
| We already invested in CCTV | Reuse suitable infrastructure; benchmark before purchasing equipment. |
| Hardware and recurring cloud bills may be expensive | Estimate transparent infrastructure, software and maintenance costs; prefer justified local processing. |
| Can it scale across the institution? | Validate staged expansion before committing resources. |
| Will staff accept it? | Provide usable interfaces, training and operational support. |
| Errors, disputes or unauthorized changes cause harm | Maintain validation, correction, audit and incident recovery. |
| Student information is leaked | Implement security controls, incident response and data governance. |
| Internet becomes unavailable | Continue supported local operations and reconcile after recovery. |
| We want another campus or replacement hardware | Support configurable organization boundaries and modular devices. |
| The original team graduates | Establish maintainable code, ownership, runbooks and knowledge transfer. |
| We need long-term independence | Avoid unnecessary vendor lock-in and evaluate operational costs. |

### 8.6 Administrator and maintenance perspective

| Concern | Required platform behaviour |
| --- | --- |
| Cameras disconnect, freeze or are replaced | Maintain a device registry, health alerts and authorized reconfiguration. |
| Device clocks are incorrect | Synchronize and validate timestamps. |
| Jobs start simultaneously | Control concurrency and distribute work as needed. |
| Server, edge node or power fails | Recover durable jobs and prevent duplicates or record loss. |
| ECAP rejects records or changes its interface | Provide reconciliation, controlled retry and an independent connector. |
| Database fails, becomes corrupted or runs out of storage | Monitor capacity and maintain tested backups and recovery. |
| Staff join, leave or change roles | Provide secure access management and revocation. |
| Configuration or software update fails | Maintain change history, staged releases and rollback. |
| An incident requires investigation | Provide structured logs, job histories and security response procedures. |
| Deployment expands or original developers leave | Provide scalable infrastructure, deployment guides and maintenance runbooks. |

### 8.7 ECAP administrator perspective

| Concern | Required platform behaviour |
| --- | --- |
| Students, subjects and schedules already exist | Reuse official identifiers and validate mappings. |
| Duplicate or invalid submissions arrive | Prevent duplicates, expose errors and reconcile uncertain results. |
| A professor changes attendance directly in ECAP | Detect conflicts rather than overwrite official records silently. |
| Attendance is locked | Respect ECAP authorization and correction restrictions. |
| ECAP is under maintenance | Persist pending approved records until supported recovery. |
| Many submissions arrive together | Respect supported batching and rate limits. |
| An external platform accesses ECAP | Use vendor-supported authorized credentials and traceable submissions. |

## 9. Technical engineering perspectives

| Discipline | Primary concerns and requirements |
| --- | --- |
| Computer vision | Camera placement and coverage, lighting, distance, occlusion, stale footage, timestamp integrity, laboratory conditions, inference resource usage, model regression and privacy. Reject unreliable observations; use independent individual verification and faculty confirmation. |
| Software architecture | Modular boundaries, consistent contracts, persistent scheduling, session versioning, concurrency controls, independent ECAP adapter, recoverable jobs, incremental scaling and maintainability. |
| Cybersecurity | Secure staff authentication, backend authorization, least privilege, secret handling, encrypted communications and backups, device isolation, replay protection, protected audit trails, dependency scanning and incident response. |
| QA and reliability | Functional, integration, end-to-end, load, security, failure injection, regression, recovery and user acceptance testing. Verify the actual timetable and compare attendance against independent ground truth in shadow mode. |
| Data engineering and analytics | Stable identifiers, validated imports, effective-dated enrollments, versioned timetables, subject-specific rosters, unique attendance, historical versions, reconciliation, accurate aggregation, data completeness and scoped exports. |

Every team member shares responsibility for privacy, documentation and code quality. Reliable observations are the CV engineer's responsibility; correct student/session association and database integrity are data/backend responsibilities; ECAP integrity belongs to the integration engineer; failure recovery and regression prevention belong to reliability/QA.

## 10. Proposed product modules and architecture direction

| Module | Responsibility |
| --- | --- |
| Student registry | Enrollment, identity lifecycle and approved verification references |
| Staff access and organization | Authentication, roles, scopes, departments and assignments |
| Academic calendar and scheduling | Breaks, timetable versions, session creation and overrides |
| Classroom and device management | Authorized room/device mappings and health |
| Classroom observation and individual verification | Anonymous occupancy and approved presence evidence |
| Attendance policy and validation | Session context, rules, deduplication and exceptions |
| Correction and approval | Faculty review, historical changes and escalation |
| ECAP integration | Academic import, approved submissions and reconciliation |
| Analytics and reporting | Scoped academic and operational metrics |
| Audit, security and system operations | Accountability, monitoring, backups and incident recovery |

Conceptual data flow:

```mermaid
flowchart TD
    A[ECAP academic data] --> B[Academic registry and session scheduler]
    C[Authorized staff portal] --> B
    B --> D[Eligible attendance job]
    D --> E[Authorized classroom observations]
    D --> F[Approved individual verification]
    E --> G[Attendance validation and policy engine]
    F --> G
    G --> H[Professor review and approval]
    H --> I[Approved records and durable sync queue]
    I --> J[Authorized ECAP adapter]
    J --> K[Official attendance in ECAP]
    K --> L[Reconciliation and exceptions]
    L --> H
    I --> M[Scoped analytics and audit history]
```

The preferred starting architecture is a modular monolith, PostgreSQL and separate local processing/background workers. Modules are logical responsibilities, not a requirement for independent microservices. Use distributed edge processing later if measurements justify it. This is a conceptual diagram, not a finalized deployment or implementation specification.

## 11. Data and technology direction

### 11.1 Core data domains

| Domain | Main entities |
| --- | --- |
| Organization | Institutions, campuses, departments, sections |
| Student | Students, enrollments and enrollment history |
| Staff | Staff, roles, permissions and faculty assignments |
| Academic | Subjects, semesters, academic years |
| Scheduling | Calendars, period definitions, breaks and timetables |
| Sessions | Sessions, session rosters and overrides |
| Infrastructure | Classrooms, devices and edge nodes |
| Attendance | Presence events, attendance records and versions |
| Corrections | Requests, approvals and exceptions |
| Integration | ECAP mappings, synchronization jobs and reconciliation records |
| Security | Authentication events and audit logs |
| Operations | Device health, incidents and job execution history |

Each student should have at most one official local record for each applicable attendance unit, with a verified mapping to the ECAP attendance unit. Keep attendance decision, review state and synchronization state separate. Preserve authorized correction versions instead of silently replacing history.

### 11.2 Database selection

| Technology | Purpose | Direction |
| --- | --- | --- |
| PostgreSQL | Transactional academic records | Recommended |
| Redis | Caching and distributed coordination | Optional after benchmarking |
| MongoDB | Flexible document storage | Not required initially |
| Vector database | Similarity search | Not required for the recommended MVP |
| Object storage | Approved exports and permitted artifacts | Optional |
| Data warehouse | Large-scale analytical workloads | Future, if justified |
| Excel / CSV | Bulk import and export | Supported |
| SQLite | Local experiments or bounded edge storage | Optional |

### 11.3 Provisional technology stack

| Layer | Candidate technology |
| --- | --- |
| Staff web app | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI |
| Data access | PostgreSQL, SQLAlchemy, Alembic |
| Computer vision / video | OpenCV, ONNX Runtime, FFmpeg |
| Camera access | Authorized RTSP/ONVIF where supported |
| Scheduling / jobs | Persistent database-backed scheduler and Python workers |
| Deployment | Linux, Docker Compose, local-first infrastructure |
| Identity | Institutional SSO or secure staff authentication with scoped RBAC |
| Testing and version control | Pytest, Playwright, GitHub, CI |
| Observability | Structured logs, health checks and system metrics |

All selections are proposed, not validated hardware or software commitments. Avoid unnecessary Kubernetes, Kafka, vector databases and expensive cloud services until a real requirement justifies them.

## 12. Attendance integrity, security and operational recovery

The system cannot promise zero real-world errors. The objective is to prevent unverified or invalid decisions from becoming official academic records and make failures visible and recoverable.

| Scenario | Required response |
| --- | --- |
| Missing/uncertain presence evidence | Pending review; never automatic absence solely from nondetection |
| Camera failure, frozen feed or unusable observations | Health alert and manual fallback |
| Incorrect timetable or changed classroom | Revalidate session before collection or submission |
| Break, holiday or cancellation | No unauthorized attendance collection or official record |
| Duplicate job or repeated request | Idempotent local processing and supported ECAP deduplication |
| Concurrent corrections | Detect conflicting versions and preserve history |
| Network, server or ECAP failure | Preserve approved local records; recover or retry safely |
| ECAP partial success or lost response | Reconcile official records before repeating uncertain submissions |
| Unauthorized access or modification | Deny, record and investigate appropriately |
| Database failure or corruption | Tested recovery and approved manual continuity procedure |
| Software regression | Automated tests, staged release and rollback |

Use least-privilege access, secure staff authentication, MFA where appropriate, protected secrets, encrypted communications and backups, independent audit protection and device/network restrictions. Do not place real student data, facial images, footage, ECAP credentials or production backups in GitHub or development environments. Establish institutional data governance, privacy notices, retention, access revocation and incident procedures before processing real records. No unrelated monitoring or model training is intended.

## 13. Role-based analytics

| Professor | HOD |
| --- | --- |
| Daily class attendance | Department attendance |
| Individual student attendance | Year-wise attendance |
| Subject-wise attendance | Section-wise comparisons |
| Attendance shortage reports | Department shortage reports |
| Pending reviews | Pending faculty submissions |
| Historical corrections | Department correction history |

| Principal | Management |
| --- | --- |
| College-wide attendance | Institutional performance |
| Department comparisons | Faculty time saved |
| Examination eligibility indicators | Automation effectiveness |
| Academic compliance | Infrastructure costs |
| Unresolved attendance | Maintenance expenses |
| Institutional attendance trends | Operational efficiency |

Calculate reports according to approved institutional rules. Separate confirmed academic attendance from automation completion, pending review, synchronization status and data completeness. Do not silently treat missing records as absences, double-count combined sessions or infer misconduct from correction frequency. Management reporting should be aggregate by default.

## 14. Pilot evaluation and scaling

| Workload | Maximum student-period slots |
| --- | ---: |
| 70 students × 7 periods per day | 490/day |
| 70 × 7 × 6 working days | 2,940/week |
| 70 × 7 × 30 teaching days | 14,700 in the proposed evaluation period |
| 11,000 × 7 × 200 teaching days | 15,400,000/year (illustrative future workload) |

Actual totals depend on holidays, special activities, laboratory weighting and approved rules. These are planning estimates, not measured capacity or accuracy.

Start with synthetic data and a mock ECAP environment. After institutional authorization, evaluate real conditions in shadow mode alongside manual attendance without changing official records. Compare the proposed decisions and finalized decisions independently, so professor corrections do not hide poor automation performance.

| Metric | Proposed acceptance target |
| --- | --- |
| Finalized agreement with independently confirmed attendance | At least 99.9% |
| Incorrect period mapping, duplicate records, break-time collection | Zero observed in testing |
| Unauthorized changes or lost approved records | Zero observed in testing |
| Unreviewed uncertain records submitted | Zero |
| ECAP submissions | All approved records reconciled or visibly escalated for resolution |
| Attendance modifications | 100% audited |
| Professor review time | Under 30 seconds per session, measured |
| Manual fallback | Available for every session |

Also report automated false-present and false-absent rates, unresolved rate, automation completion, processing latency, reliability, faculty time savings and resource costs. These targets are provisional. Zero observed errors in the pilot is not proof of zero future errors.

Expansion direction: 70 → 500 → 2,000 → 5,000 → 10,000–11,000 students. Each stage depends on evidence from the previous stage, institutional approval, classroom-specific validation and operational capacity.

## 15. Five-member team and development direction

| Member | Proposed ownership |
| --- | --- |
| 1 | Architecture, technical leadership and ECAP integration |
| 2 | Computer vision, classroom infrastructure assessment and observation evaluation |
| 3 | Backend, PostgreSQL, academic scheduling and attendance logic |
| 4 | Frontend, staff workflows and analytics |
| 5 | DevOps, cybersecurity, QA, reliability and operational recovery |

Use a common GitHub repository, shared contracts, code review, synthetic test data and integration tests. Every member contributes to security, privacy and documentation.

Development sequence: requirements and feasibility → SRS/HLD → detailed design and contracts → registry and scheduling → staff portal and approved attendance collection → mock integration → shadow-mode validation → authorized ECAP pilot → measured expansion.

### 15.1 Engineering documentation backlog

| Priority | Deliverable | Responsibility |
| --- | --- | --- |
| P0 | Computer Vision Feasibility Report | CV engineer |
| P0 | Camera Infrastructure Assessment | CV and infrastructure engineers |
| P0 | Software Requirements Specification (SRS) | Entire team |
| P0 | High-Level Design (HLD) | Software architect |
| P0 | Academic Scheduling Specification | Backend engineer |
| P0 | Data Model and ER Diagram | Data engineer |
| P0 | ECAP Integration Specification | Integration engineer |
| P0 | Threat Model | Cybersecurity engineer |
| P0 | Privacy and Data Governance Policy | Security and institutional authorities |
| P0 | Role and Permission Matrix | Architect and security engineer |
| P1 | Low-Level Design (LLD) | Development team |
| P1 | API Contracts | Backend and frontend engineers |
| P1 | Test Strategy and Test Cases | QA engineer |
| P1 | Model Evaluation Report | CV engineer |
| P1 | Backup and Recovery Plan | Reliability engineer |
| P1 | Deployment Architecture | DevOps engineer |
| P1 | Incident Response Runbook | Security and reliability engineers |
| P1 | Analytics Metric Definitions | Data engineer |
| P2 | Performance Benchmark Report | Entire team |
| P2 | Production Readiness Report | Entire team |
| P2 | Maintenance and Handover Guide | Entire team |

P0 = architecture and feasibility baseline; P1 = detailed development requirements; P2 = validation and production readiness. This idea document does not claim those deliverables have already been completed.

## 16. Decision register and outstanding dependencies

| Item | Status | Required next action |
| --- | --- | --- |
| Team, pilot population, department and section | Team-provided requirements | Verify official roster before real enrollment |
| Existing ECAP and student-only ECAP experience | Team-provided requirements | Keep official system authoritative |
| Weekly timetable and break timings | Supplied timetable | Resolve academic-year/effective-date discrepancy |
| 15-minute trigger | Proposed requirement | Confirm attendance policy and allowed overrides |
| Lab and special activity rules | Open | Confirm ECAP attendance units and weighting |
| Existing CCTV capability and lab coverage | Open | Inspect camera/NVR/DVR, network and available hardware |
| Individual verification mechanism | Open | Agree on approved, reliable, accessible verification |
| Original facial identification concept | Unvalidated proposal | Institutional/legal review; not part of recommended operational MVP |
| ECAP API/import capability and access | Open | Confirm vendor, version, supported interface and authorization |
| Faculty permission boundaries and correction window | Proposed | Validate with college authorities |
| Data protection, retention and incident governance | Open | Obtain institutional authorization and applicable legal review |
| Technology stack and edge capacity | Proposed | Benchmark and finalize in design documentation |
| Accuracy, time savings and campus scale | Targets only | Measure through approved pilot and staged expansion |

## 17. Definition of the first successful milestone

An authorized professor opens the staff dashboard for AI & DS, III B.Tech, Section 1 and sees the verified 70-student roster and the correct daily timetable. Attendance collection initiates 15 minutes into eligible sessions, respects the morning and lunch breaks, handles laboratory blocks according to approved policy, and produces reviewable records. The professor approves or corrects the results. Approved attendance is submitted and reconciled with mock ECAP or an authorized ECAP test interface. A failed collection or integration never silently penalizes a student.

This is the first milestone; campus-wide production readiness requires further evidence and approvals.

## 18. Context for developers and AI agents

Use this document as the product idea and current requirements baseline. Preserve confirmed requirements and distinguish them from candidate technologies, suggested acceptance targets and unresolved decisions. Challenge assumptions rather than invent ECAP endpoints, hardware specifications or attendance rules. Prioritize the 70-student pilot, academic accuracy, accessibility, data protection, low operating costs and maintainable engineering. Do not treat this concept document as a finalized SRS, API contract, biometric deployment authorization or proof of production readiness.

## 19. Source and revision notes

This document consolidates the team's discussions, the supplied third-year timetable screenshot and the 11 HEIC reference screenshots in `Attendance.zip`. The archive contains student, professor, HOD, principal and management concerns; analytics requirements; database options; data entities; data engineer concerns; combined engineering principles; and engineering documentation priorities.

Three archive filenames do not fully describe their visible contents: `Database selection.heic` contains the engineering documentation backlog; `ECAP administrator's perspective.heic` contains database entities; and `System administrator and maintenance team's perspective.heic` contains data engineer concerns (with the bottom of the screenshot clipped). Sections are organized by actual visible content, with administrator/ECAP and other technical perspectives supplemented by the preceding project discussions. Repeated requirements have been consolidated rather than reproduced verbatim. No external research or new hardware/API claims were added for this revision.

---

**Project principle:** Build for institutional reliability, validate for 70 students, and earn the ability to scale through evidence.
