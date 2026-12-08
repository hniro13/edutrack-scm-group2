# Configuration Status Accounting (CSA) Change Log — EduTrack System

## 1. Change Request Lifecycle Tracking (Section 4.1.1)
Every Change Request (CR) submitted after Product Baseline `v1.0.0-prod` is tracked across six mandatory lifecycle stages in the GitHub Projects CSA Board:
**`Submitted` → `Evaluated` → `Decided` → `Implemented` → `Verified` → `Closed`**

> **Governance Policy:** Rejected or deferred Change Requests (e.g., `CR-004`) are permanently retained in this log and the issue tracker for full audit traceability and are never deleted.

---

## 2. Master Change Request (CR) Log (Section 4.1.2)

| CR ID | Title / Summary | Category | Affected CI(s) | Requester | Approval Authority | Decision | Target Branch / PR | Current Status | Version Impact |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CR-001** | Fix login authentication defect rejecting valid passwords | Critical Defect | `CI-SRC-001`, `CI-TST-002` | Farysha (QA) | Fast PM Approval (Hadi) | *Pending* | `hotfix/cr-001` | `Submitted` | `v1.0.0` → `v1.0.1` |
| **CR-002** | Add student portfolio PDF report export & QR code generation | New Requirement | `CI-SRC-003`, `CI-CFG-002`, `CI-TST-002` | Hadi (PM) | Formal CCB Vote | *Pending* | `feature/cr-002` | `Submitted` | `v1.0.0` → `v1.1.0` |
| **CR-003** | Optimize database assessment queries & upgrade library dependencies | Performance / Env | `CI-SRC-002`, `CI-SRC-004`, `CI-CFG-002` | Shahid (LD) | Formal CCB Vote | *Pending* | `feature/cr-003` | `Submitted` | `v1.0.0` → `v1.1.0` |
| **CR-004** | Real-time AI voice grading integration (High-risk / Low-ROI scope) | Rejected / Deferred | `CI-REQ-001`, `CI-DES-001`, `CI-SRC-002` | External Stakeholder | Formal CCB Vote | *Pending* | *N/A (No Branch)* | `Submitted` | *No Change (Retained)* |

---

## 3. Lifecycle Audit Trail & Decision Notes

* **CR-001:** Logged post-`v1.0.0-prod`. Awaiting Aisyah (SA) 4-dimension impact analysis and Hadi (PM) fast-track approval.
* **CR-002:** Logged post-`v1.0.0-prod`. Awaiting Aisyah (SA) impact analysis and CCB review vote.
* **CR-003:** Logged post-`v1.0.0-prod`. Awaiting Aisyah (SA) impact analysis and CCB review vote.
* **CR-004:** Logged post-`v1.0.0-prod`. Retained permanently in CSA records regardless of rejection/deferral outcome.
