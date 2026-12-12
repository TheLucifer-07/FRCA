# CCTV Infrastructure Assessment & Site Survey Specification

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `RES-CCTV-001` |
| **Version** | 2.0 |
| **Status** | PENDING VALIDATION (Site Survey Required — `DEP-001`, `DEP-002`) |
| **Document Owner** | Member 2 (CV & Edge Engineer) |
| **Intended Audience** | CV Engineer, College IT/Maintenance, Management |
| **Last Updated** | 2026-12-12 |

---

## 1. Purpose

Defines the physical, network, and protocol assessment criteria required to verify whether existing classroom and laboratory CCTV hardware (III B.Tech AI & DS lecture room, `AB-05` DL Lab, `AB-04` NLP room) can safely feed authorized anonymous occupancy observation without disrupting campus security NVR operations.

## 2. Camera & NVR/DVR Compatibility Matrix

| Infrastructure Type | Video Access Path | Suitability for Edge Worker | Key Risk |
| :--- | :--- | :--- | :--- |
| **IP Camera (PoE, H.264/H.265)** | Direct RTSP sub-stream (`rtsp://...`) or ONVIF Profile S/T | **HIGH** (Best option: pull secondary low-bitrate sub-stream e.g. 720p/1080p @ 5fps without overloading NVR) | Main stream 4K H.265 can spike CPU decode if sub-stream unconfigured |
| **IP Camera behind NVR** | NVR RTSP proxy channel (`rtsp://nvr_ip:554/Streaming/Channels/X02`) | **MEDIUM–HIGH** (Depends on NVR concurrent RTSP stream limit) | NVR connection limits may drop security view if unthrottled |
| **Analog HD (AHD/TVI/CVI) + DVR** | DVR RTSP channel output (if DVR supports sub-stream RTSP) | **LOW–MEDIUM** (Often restricted to 480p/720p D1/CIF sub-streams with heavy compression artifacts) | Low pixel density & DVR single-stream lockouts |
| **No Camera / Blind Spots (e.g., Labs)** | None | **UNSUITABLE** | Must disable CV observation for room and rely purely on individual verification + manual review |

## 3. Mandatory Physical & Network Checks Before Pilot

1. **Mounting Geometry:** Record ceiling height, horizontal/vertical FOV, camera pitch angle, blind spots (pillars, projector screens, back row), and window backlighting direction.
2. **Protocol & Credentials:** Verify ONVIF Profile S / RTSP TCP interleaved transport (`?transport=tcp` to prevent UDP packet loss across VLANs). Create a **dedicated read-only RTSP service account** per NVR/camera — never use admin NVR credentials.
3. **Network Segmentation:** Place cameras/NVRs on an isolated **CCTV VLAN**; allow **only** edge worker IP(s) outbound TCP 554 (RTSP) and UDP 123 (NTP) via firewall ACL. Block all internet egress from cameras.
4. **Time Synchronization:** Verify camera/NVR NTP sync against campus local NTP server; record clock drift baseline.
5. **Dual-Use Safety:** Security CCTV recording on the NVR must remain 100% undisturbed during edge-worker restarts or failures.

## 4. Site Survey Template Reference

Use the following human-readable assessment for each room named by the institution-approved timetable. The pilot reference rooms include the lecture room, `AB-05` for Tuesday DL LAB, and `AB-04` for Thursday NLP; confirm room names and assignments before a site visit. This worksheet contains no measured values.

| Survey area | Record during an authorized site survey |
| :--- | :--- |
| Room and ownership | Official room code, building, room type, responsible campus unit |
| Camera and NVR | Presence, manufacturer/model, channel, connection/protocol, sub-stream capability, concurrent-view limits |
| Image quality | Resolution, frame rate, codec, lighting range, window glare, blur, back-row coverage, occlusion and blind spots |
| Placement | Mounting height, camera direction, approximate field of view, seating coverage; do not record identifiable images in this worksheet |
| Network and security | VLAN, approved read-only account owner, permitted endpoints, firewall route, credential storage location outside this repository |
| Time and reliability | NTP source, observed clock offset, authorized stream continuity observations, camera/NVR impact and recovery behavior |
| Assessment | Survey date and authorized assessors, constraints, per-room viability decision, evidence location in approved private storage, approval reference |

Record no RTSP URI, password, device IP, or footage in this repository. A room is not marked viable until authorized campus personnel complete and approve the survey.

## 5. Revision History
| Version | Date | Author | Summary |
| :--- | :--- | :--- | :--- |
| 2.0 | 2026-12-12 | Member 2 | Initial CCTV & NVR/DVR assessment specification |
