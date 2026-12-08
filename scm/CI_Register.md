# Configuration Item (CI) Register — EduTrack System

## 1. CI Identification & Naming Convention (Section 2.2.1)
Every Configuration Item (CI) in the **EduTrack: Student Portfolio & Assessment Management System** follows a standardized naming convention to ensure uniqueness and traceability across all three System Library tiers:

* **CI ID Format:** `CI-[CATEGORY]-[NUMBER]`
  * `REQ` = Requirement Documents
  * `DES` = Design Documents
  * `SRC` = Source Code & Database Scripts
  * `CFG` = Configuration & Pipeline Files
  * `TST` = Test Documents & Scripts
* **File Naming Format:** `EDU-[CATEGORY]-[ShortName]-[NNN].[ext]` (e.g., `EDU-REQ-SRS-001.md`)

## 2. CI Versioning Convention (Section 2.2.2)
All CIs adhere to **Semantic Versioning (`MAJOR.MINOR.PATCH`)**:
* **`v1.0.0`**: Initial approved and frozen baseline versions (`v1.0.0-req`, `v1.0.0-des`, `v1.0.0-prod`).
* **`v1.0.x` (PATCH)**: Bug fixes and urgent security/authentication hotfixes (e.g., `CR-001` updates `v1.0.0` → `v1.0.1`).
* **`v1.x.0` (MINOR)**: Approved new features, performance optimizations, or backward-compatible enhancements (e.g., `CR-002` and `CR-003` update affected CIs to `v1.1.0`).

---

## 3. Master Configuration Item (CI) Listing (Section 2.2.3)

| CI ID | CI Name | Category | Repository File Path | Owner | Initial Version | Baseline Tag | Current Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CI-REQ-001** | Software Requirements Specification (SRS) | Requirement Document | `/docs/requirements/EDU-REQ-SRS-001.md` | Hadi (PM) | `v1.0.0` | `v1.0.0-req` | Baselined (Frozen) |
| **CI-DES-001** | System Architecture Diagram | Design Document | `/docs/design/EDU-DES-ARCH-001.png` | Aisyah (SA) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-DES-002** | Entity Relationship Diagram (ERD) | Design Document | `/docs/design/EDU-DES-ERD-002.png` | Aisyah (SA) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-DES-003** | UML Use Case & Sequence Diagrams | Design Document | `/docs/design/EDU-DES-UML-003.png` | Aisyah (SA) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-DES-004** | Software Design Document (SDD) | Design Document | `/docs/design/EDU-DES-SDD-004.md` | Aisyah (SA) & Shahid (LD) | `v1.0.0` | `v1.0.0-des` | Baselined (Frozen) |
| **CI-SRC-001** | User Authentication & Login Module | Source Code | `/src/auth/EDU-SRC-AUTH-001.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-001` target) |
| **CI-SRC-002** | Student Portfolio & Assessment Module | Source Code | `/src/portfolio/EDU-SRC-PORT-002.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-003` target) |
| **CI-SRC-003** | Report Export & QR Generation Module | Source Code | `/src/export/EDU-SRC-EXP-003.py` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-002` target) |
| **CI-SRC-004** | Database Schema & Query Migration Script | Source Code / DB | `/src/db/EDU-SRC-DB-004.sql` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-003` target) |
| **CI-CFG-001** | Application Environment Configuration | Configuration File | `/config/EDU-CFG-APP-001.yml` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
| **CI-CFG-002** | Project Dependencies & Package Manifest | Configuration File | `/config/EDU-CFG-DEPS-002.json` | Shahid (LD) | `v1.0.0` | `v1.0.0-prod` | Baselined (`CR-002`/`CR-003` target) |
| **CI-CFG-003** | GitHub Actions CI/CD Workflow Pipeline | Configuration File | `/.github/workflows/ci.yml` | Shahid (LD) & Farysha (QA) | `v1.0.0` | `v1.0.0-prod` | Active / Automated |
| **CI-TST-001** | Master QA Test Plan & Test Cases | Test Document | `/tests/EDU-TST-PLAN-001.md` | Farysha (QA) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
| **CI-TST-002** | Automated Unit & Regression Test Suite | Test Script | `/tests/EDU-TST-UNIT-002.py` | Farysha (QA) | `v1.0.0` | `v1.0.0-prod` | Baselined (Frozen) |
