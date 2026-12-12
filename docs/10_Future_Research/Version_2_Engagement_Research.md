# Version 2 Research: Classroom Learning Engagement & Educational Intelligence

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `FUT-V2-ENG-001` |
| **Version** | 3.0 |
| **Status** | RESEARCHED (Separate Future Initiative — Strictly Out of Version 1 Scope) |
| **Document Owner** | Member 2 (Applied Research) & Member 1 (Architect) |
| **Intended Audience** | Faculty, Principal, Academic Leadership, Research Team |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose & Strict Scope Boundary

Investigates scientifically grounded, privacy-preserving approaches to classroom learning engagement **only after Version 1 attendance automation achieves proven reliability**.

**Non-Negotiable Version 2 Guardrails:**
1. **Zero Implementation Now:** Version 2 is **not** designed or built during Version 1 delivery.
2. **Zero Impact on Version 1 Official Records:** Version 2 metrics must **never** alter official attendance, internal marks, or examination eligibility.
3. **Zero Individual CCTV Surveillance or Emotion Profiling:** Rejects individual camera-based attention scores, emotion/gaze grading, behavioral surveillance, or punitive student/faculty rankings.

---

## 2. Scientific Distinction: Visible Behaviour vs. Cognitive Engagement

A foundational finding across educational psychology and affective computing is that **visible classroom posture cannot be equated with cognitive attentiveness**:
- A student looking steadily toward the front podium may be mind-wandering or fatigued (*high apparent orientation, zero cognitive engagement*).
- A student looking downward may be taking structured notes, solving equations, or reflecting deeply on a concept (*apparent non-eye-contact, high constructive cognitive engagement*).
- Neurodivergent students, students with visual impairments, or students using assistive devices display heterogeneous physical postures that passive vision classifiers systematically misread as "disengagement".

---

## 3. Peer-Reviewed Literature Review

### Paper 1: Fredricks, Blumenfeld, & Paris (2004)
- **Title:** *School Engagement: Potential of the Concept, State of the Evidence*
- **Authors & Year:** Jennifer A. Fredricks, Phyllis C. Blumenfeld, Alison H. Paris (2004)
- **Journal / DOI:** *Review of Educational Research*, 74(1), 59–109 | `https://doi.org/10.3102/00346543074001059` (`REF-032`)
- **Methodology & Sample:** Comprehensive literature synthesis across K–12/academic educational psychology studies.
- **Ground Truth & Metrics:** Self-report surveys, teacher ratings, and structured classroom observations across three constructs: **Behavioral**, **Emotional**, and **Cognitive** engagement.
- **Reported Findings:** Engagement is multidimensional; students can exhibit high behavioral compliance (attending, sitting quietly) alongside low cognitive investment (surface learning).
- **Limitations:** Synthesis largely draws from Western K–12 settings; self-reports suffer social desirability bias.
- **Relevance & Ethics for Our College:** Directly explains why attendance (`Version 1`) and physical stillness cannot measure deep engineering comprehension, motivating non-punitive learning instruments rather than camera surveillance.

### Paper 2: Whitehill, Serpell, Lin, Foster, & Movellan (2014)
- **Title:** *The Faces of Engagement: Automatic Recognition of Student Engagement from Facial Expressions*
- **Authors & Year:** Jacob Whitehill, Zewelanji Serpell, Yi-Cheng Lin, Aysha Foster, Javier R. Movellan (2014)
- **Journal / DOI:** *IEEE Transactions on Affective Computing*, 5(1), 86–98 | `https://doi.org/10.1109/TAFFC.2014.2316163` (`REF-033`)
- **Methodology & Dataset:** Machine learning (Gabor/CERT/SVM/Boosted classifiers) trained on video clips of students interacting individually with a cognitive skills computer game (*1.7s*–*10s* clips).
- **Sample Population & Ground Truth:** 34 undergraduate students (HBCU sample); ground truth via retrospective human coder ratings (`1–4` engagement scale) on face/upper-body video.
- **Evaluation Metrics:** Area Under ROC Curve (`AUC`) and inter-rater reliability (Cohen's kappa / correlation).
- **Reported Findings:** Human raters themselves disagreed substantially on subtle engagement states from video alone; automated accuracy degraded sharply across unseen subjects, head-pose shifts, and occlusion.
- **Limitations:** Close-up webcam view of 1 student at a laptop computer task — drastically easier than a 70-student lecture hall with ceiling CCTV (`10m+` distance).
- **Relevance & Ethics:** Demonstrates that even in optimal webcam setups, facial expression classifiers are noisy approximations of rater perception, not objective ground truth — disqualifying individual CCTV attention scoring in our classrooms.

### Paper 3: Chi & Wylie (2014)
- **Title:** *The ICAP Framework: Linking Cognitive Engagement to Active Learning Outcomes*
- **Authors & Year:** Michelene T. H. Chi & Ruth Wylie (2014)
- **Journal / DOI:** *Educational Psychologist*, 49(4), 219–243 | `https://doi.org/10.1080/00461520.2014.965823` (`REF-034`)
- **Methodology & Sample:** Theoretical synthesis and empirical classroom intervention studies across STEM/college and school populations.
- **Ground Truth & Metrics:** Overt student learning outputs categorized into **Passive < Active < Constructive < Interactive** (`P < A < C < I`) paired with pre/post conceptual test gains.
- **Reported Findings:** Learning gains depend on whether classroom activities elicit *constructive* (concept maps, self-explanation) or *interactive* (peer debate) cognition — not passive lecture attendance.
- **Limitations:** Requires deliberate instructional task design by faculty rather than automated passive observation.
- **Relevance & Ethics:** Provides an ethical blueprint for Version 2: measure **voluntary formative micro-assessments, anonymous muddiest-point feedback, and professor-confirmed activity effectiveness** instead of watching students via cameras.

---

## 4. Ethical Version 2 Exploration Pathways & Reusable Version 1 Infrastructure

### Permitted Future Research Instruments (Opt-In / Aggregate Only)
1. **Classroom-Level Aggregate Participation Trends:** Anonymous, session-level counts of professor-facilitated poll/activity participation (no student ID linkage unless explicitly consented for formative self-reflection).
2. **Voluntary Learning Checkpoints & Anonymous Exit Feedback:** Short 1-minute end-of-session concept clarity ratings visible exclusively to the teaching professor to adjust next-lecture pacing.
3. **Professor-Confirmed Activity Tagging:** Comparing anonymous aggregate attendance/completion trends across lecture vs `DL LAB` vs interactive sessions (`ICAP` alignment).

### Version 1 Infrastructure Reusable for Version 2 (Strict Data Boundary)
- **Reusable:** `academic_sessions`, `classrooms`, `subjects`, `staff` authentication & scoped RBAC (`PROFESSOR` sees own class only), Prometheus/Grafana monitoring, structured logging.
- **Strictly Segregated:** Separate database schema (`v2_engagement`), separate consent/purpose governance under DPDP Rules 2025, and zero foreign-key coupling into `attendance_records` or `sync_outbox`.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 3.0 | 2026-12-12 | Member 2 & Member 1 | Peer-reviewed Version 2 classroom engagement research & ethical boundaries |
