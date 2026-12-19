# Hospital Management System (HMS)

**CSE 220 — Software Engineering Project · V-1.1/V-1.2 revisions (Draft) · V-1.0 baseline retained**

> **Academic documentation and design simulation.** This repository records a proposed web-based Hospital Management System through the Agile Scrum lifecycle — requirements engineering, UML design, test design, sprint planning and software configuration management. No operational system, deployed application or real patient data is involved; all stakeholder roles are simulated, all sprint dates are proposed simulation dates, and every review and approval is still pending.

---

## Project Overview

The Hospital Management System (HMS) is a CSE 220 Software Engineering project that designs a web-based system for managing hospital operations — from patient registration and appointments to prescriptions, laboratory results, pharmacy stock, billing and reports. The work is carried out as a complete, traceable artifact set: **requirements → product backlog → sprint plans → UML diagrams → test scenarios and summary matrix → ceremonies → Gantt schedule**, linked throughout by consistent identifiers (`FR`, `NFR`, `US`, `T`, `EP`, `AC`, `TC`, `D-…`, `DOC`).

The project is deliberately a **documentation and design simulation**. Artifacts describe what is proposed, not what has been built: there is no implementation, no test execution and no deployed system, and no document claims otherwise.

## Objectives

- Elicit and specify **ten functional requirements** (`FR-01`–`FR-10`) and **eight non-functional requirements** (`NFR-01`–`NFR-08`) with a stakeholder register and elicitation plan.
- Maintain end-to-end **traceability** from requirements to user stories, tickets, UML diagrams, acceptance criteria and test cases.
- Model the proposed system with **seven UML diagrams** (use case, class, sequence and activity) produced in Draw.io.
- Plan and track **two Agile sprints** (21 story points each, 42 in total) with capacity assumptions, ceremonies and a Gantt schedule.
- Design **80 test scenarios** across unit, integration, system and user-acceptance levels, recorded in a summary matrix.
- Apply **software configuration management (SCM)** through versioned artifacts, sequential screenshot numbering (SS-01 onward) and a public GitHub repository.

## Team

| Member | Role in project |
| --- | --- |
| **Bigyan Tripathi** | Scrum facilitator / requirements |
| **Previous Sunuwar** | System design lead |
| **Suryadeep Chaudhary** | Quality assurance / testing |

- **Course instructor / approver:** Gaman Aryal *(approval pending)*
- **Stakeholder:** Hospital administrator *(simulated role)*
- **Status:** V-1.0 baseline and V-1.1/V-1.2 revisions — drafts; team review and instructor approval pending
- **GitHub collaborators (confirmed):** both teammates have accepted their collaborator invitations with write access — Previous Sunuwar ([@thelearner777](https://github.com/thelearner777)) and Suryadeep Chaudhary ([@suryadipchaudhary538-gif](https://github.com/suryadipchaudhary538-gif)); repository owner/admin is Bigyan Tripathi ([@Bigyan-Tripathi](https://github.com/Bigyan-Tripathi)). Evidence: `version-control/github-screenshots/SS-19_GitHub_Collaborators.png`.

## The Ten Modules

| # | Module | FR | User Story / Ticket | Epic | Priority | Story Points |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Authentication | FR-01 | US-01 / T-01 | EP-01 | High | 5 |
| 2 | Patient management | FR-02 | US-02 / T-02 | EP-01 | High | 3 |
| 3 | Doctor management | FR-03 | US-03 / T-03 | EP-02 | High | 3 |
| 4 | Appointment booking | FR-04 | US-04 / T-04 | EP-02 | High | 5 |
| 5 | Electronic medical records | FR-05 | US-05 / T-05 | EP-02 | High | 5 |
| 6 | Prescription management | FR-06 | US-06 / T-06 | EP-02 | High | 3 |
| 7 | Laboratory reports | FR-07 | US-07 / T-07 | EP-03 | High | 5 |
| 8 | Pharmacy management | FR-08 | US-08 / T-08 | EP-03 | High | 5 |
| 9 | Billing and payment | FR-09 | US-09 / T-09 | EP-04 | High | 5 |
| 10 | Report generation | FR-10 | US-10 / T-10 | EP-04 | Medium | 3 |

**Total: 10 user stories · 42 story points · 4 epics**

| Epic | Name | Linked user stories |
| --- | --- | --- |
| EP-01 | User & Patient Management | US-01, US-02 |
| EP-02 | Clinical Management | US-03 – US-06 |
| EP-03 | Laboratory & Pharmacy | US-07, US-08 |
| EP-04 | Finance & Administration | US-09, US-10 |

The current **Product Backlog V-1.2** (`DOC-05`, `project-management/Product_Backlog_V-1.2.xlsx`) contains all ten user stories and 40 acceptance criteria (four measurable criteria per story, `AC-xx-01` to `AC-xx-04`). V-1.2 clarifies `AC-04-01` and `AC-04-04` to align with **FR-04 V-1.1** (atomic reservation, committed confirmation and preserving the original appointment on failed reschedule); scope and story-point estimates are unchanged. The earlier **Product Backlog V-1.1** is retained at `project-management/Product_Backlog_V-1.1.xlsx` as the original sprint-planning baseline for `DOC-06` and `DOC-07`; **V-1.2** is the latest revision.

## Methodology — Agile Scrum

The project follows an **Agile Scrum** process scaled for a three-member academic team, simulated over two two-week sprints:

- **Roles:** Bigyan Tripathi (Scrum facilitator / requirements), Previous Sunuwar (system design lead), Suryadeep Chaudhary (QA / testing).
- **Artifacts:** product backlog and epics (`DOC-05`), sprint task plans and capacity sheets (`DOC-06`, `DOC-07`), sprint ceremonies (`DOC-10`) and an Agile-aligned Gantt schedule (`DOC-11`).
- **Planning assumptions:** four hours per person per day at 60 % planned allocation over 10 working days per sprint — 120 gross hours, 72 planned hours and 48 reserve hours per sprint. Story points are not converted into hours.
- **Ceremonies:** simulated daily stand-ups, sprint reviews and retrospectives for both sprints (`DOC-10`). These are scenario records, not minutes of actual meetings.

## Sprint Details

### Sprint 1 — Core Foundation (SP-1) · `DOC-06`

**Simulated sprint window:** 16–29 November 2026 · **Scope:** US-01 – US-05 / T-01 – T-05 · **Planned:** 21 story points

| Task | Module | Owner | Story Points |
| --- | --- | --- | --- |
| T-01 | Authentication | Bigyan Tripathi | 5 |
| T-02 | Patient management | Suryadeep Chaudhary | 3 |
| T-03 | Doctor management | Previous Sunuwar | 3 |
| T-04 | Appointment booking | Previous Sunuwar | 5 |
| T-05 | Electronic medical records | Suryadeep Chaudhary | 5 |

Simulated ceremonies: stand-ups on 17 and 24 November 2026; sprint review and retrospective on 27 November 2026.

### Sprint 2 — Extended Operations (SP-2) · `DOC-07`

**Simulated sprint window:** 30 November – 13 December 2026 · **Scope:** US-06 – US-10 / T-06 – T-10 · **Planned:** 21 story points

| Task | Module | Owner | Story Points |
| --- | --- | --- | --- |
| T-06 | Prescription management | Bigyan Tripathi | 3 |
| T-07 | Laboratory reports | Suryadeep Chaudhary | 5 |
| T-08 | Pharmacy management | Previous Sunuwar | 5 |
| T-09 | Billing and payment | Bigyan Tripathi | 5 |
| T-10 | Report generation | Suryadeep Chaudhary | 3 |

Simulated ceremonies: stand-ups on 1 and 9 December 2026; sprint review and retrospective on 11 December 2026.

> **Status note:** `Sprint1_Tasks.xlsx` and `Sprint2_Tasks.xlsx` (`DOC-06`, `DOC-07`) are **initial sprint planning** snapshots — every task is recorded as **To Do** at planning time. The Trello screenshots and the Gantt schedule (`DOC-11`) record the later **documentation completion** (`Done – documentation`) reported by the team. No working application, executed test or stakeholder sign-off is claimed.

## UML Design

The **V-1.0 baseline** — seven Draw.io diagrams with editable `.drawio` sources, PNG exports (`SS-05`–`SS-11`) and an HTML link index — remains unchanged in `design/V-1.0/`:

| Diagram ID | Diagram | Requirements covered |
| --- | --- | --- |
| D-UC-01 | Core Hospital Operations (use case) | FR-01 – FR-05 |
| D-UC-02 | Clinical and Administrative Operations (use case) | FR-06 – FR-10 |
| D-CL-01 | Class Diagram | FR-01 – FR-10 |
| D-SQ-01 | Appointment Booking (sequence) | FR-01, FR-04, NFR-04 |
| D-SQ-02 | Prescription and Medicine Dispensing (sequence) | FR-06, FR-08, NFR-04 |
| D-ACT-01 | Patient Consultation (activity) | FR-01, FR-04, FR-05 |
| D-ACT-02 | Laboratory Testing (activity) | FR-07, NFR-02 |

`HMS_Drawio_Links.html` lists the seven diagrams with links that open each editable diagram in the Draw.io editor; `Design_Register.txt` documents coverage, notation and scope.

The **V-1.1 revision** in `design/V-1.1/` updates only the appointment booking sequence **D-SQ-01** to align with **DOC-01 V-1.1**:

- `D-SQ-01.drawio` — clarified conditional atomic reservation, committed booking-ID confirmation and rejection without a new reservation
- `Design_Register.txt` — updated V-1.1 version history and scope
- `HMS_Appointment_Booking_V-1.1_Light_Link.html` — light-mode Draw.io link for the revised diagram
- `SS-18_D-SQ-01_Appointment_Booking_V-1.1.png` — exported revised sequence screenshot

The other V-1.0 diagrams remain the current versions and are not duplicated in `design/V-1.1/`.

## Testing Status

The **V-1.1** testing documents (`DOC-08` Test Scenarios / Test Cases and `DOC-09` Test Summary Matrix) are in `testing/V-1.1/`; the V-1.0 versions remain unchanged in `testing/V-1.0/`.

- **80 test scenarios** are designed in `Test_Cases.xlsx` — 8 per ticket (`T-01`–`T-10`, four positive and four negative), across the levels **Unit, Integration, System and User Acceptance** (10 of each level per sprint). V-1.1 refines the T-04 FR-04 checks for concurrent booking and failed rescheduling; IDs and totals are unchanged.
- `Test_Matrix.xlsx` summarises both sprints: **0 passed · 0 failed · 80 pending · 0 executed**, aligned with `Test_Cases.xlsx` V-1.1.
- Every test case has status **Pending** with actual output **Not executed**. No implementation exists, so no test has been run and no result is claimed.

## Repository Structure

```text
CSE220-HMS/
├── README.md
├── requirements/
│   ├── V-1.0/
│   │   ├── Functional_Requirements.docx          (DOC-01, baseline)
│   │   ├── Non_Functional_Requirements.docx      (DOC-02)
│   │   ├── Stakeholder_Analysis.docx             (DOC-03)
│   │   └── Requirement_Gathering_Techniques.docx (DOC-04)
│   └── V-1.1/
│       └── Functional_Requirements.docx          (DOC-01, latest)
├── design/
│   ├── V-1.0/
│   │   ├── D-UC-01.drawio · D-UC-02.drawio
│   │   ├── D-CL-01.drawio
│   │   ├── D-SQ-01.drawio · D-SQ-02.drawio
│   │   ├── D-ACT-01.drawio · D-ACT-02.drawio
│   │   ├── SS-05_…_Core_Operations.drawio.png   (7 PNG exports, SS-05–SS-11)
│   │   ├── HMS_Drawio_Links.html
│   │   ├── Design_Register.txt
│   │   └── README.txt
│   └── V-1.1/
│       ├── D-SQ-01.drawio                        (revised)
│       ├── Design_Register.txt
│       ├── HMS_Appointment_Booking_V-1.1_Light_Link.html
│       └── SS-18_D-SQ-01_Appointment_Booking_V-1.1.png
├── testing/
│   ├── V-1.0/
│   │   ├── Test_Cases.xlsx                       (DOC-08, baseline)
│   │   └── Test_Matrix.xlsx                      (DOC-09, baseline)
│   └── V-1.1/
│       ├── Test_Cases.xlsx                       (DOC-08, latest)
│       └── Test_Matrix.xlsx                      (DOC-09, latest)
├── project-management/
│   ├── Product_Backlog_V-1.1.xlsx                (DOC-05, retained)
│   ├── Product_Backlog_V-1.2.xlsx                (DOC-05, latest)
│   ├── Sprint1_Tasks.xlsx                        (DOC-06)
│   ├── Sprint2_Tasks.xlsx                        (DOC-07)
│   ├── Sprint_Ceremonies.docx                    (DOC-10)
│   ├── Gantt_Chart.xlsx / Gantt_Chart.png        (DOC-11)
│   ├── SS-04_Product_Backlog.png
│   ├── sprint1-trello-screenshots/               (SS-01, SS-02, SS-12, SS-13)
│   └── sprint2-trello-screenshots/               (SS-03, SS-14, SS-15)
├── deployment/
│   └── V-1.0/
│       ├── Deployment_Plan.docx                  (DOC-13)
│       └── Maintenance_Plan.docx                 (DOC-14)
└── version-control/
    ├── V-1.2/
    │   └── Version_Control_Document.docx         (DOC-12, latest)
    ├── V-1.1/
    │   └── Version_Control_Document.docx         (DOC-12, retained)
    ├── Version_Control_Document.docx             (DOC-12, V-1.0 baseline)
    └── github-screenshots/
        ├── SS-16_GitHub_Repository.png
        ├── SS-17_GitHub_Commit_History.png
        └── SS-19_GitHub_Collaborators.png
```

Reserved workspace folder `documentation/` remains empty for later stages. The V-1.0 baseline artifacts and `Product_Backlog_V-1.1.xlsx` are preserved alongside the V-1.1 revisions, the V-1.2 backlog and the DOC-12 V-1.1/V-1.2 register.

## Deliverables

| Document ID | Deliverable | Version | Location |
| --- | --- | --- | --- |
| DOC-01 | Functional Requirements Specification | V-1.1 | `requirements/V-1.1/Functional_Requirements.docx` (V-1.0 retained) |
| DOC-02 | Non-Functional Requirements Specification | V-1.0 | `requirements/V-1.0/Non_Functional_Requirements.docx` |
| DOC-03 | Stakeholder Analysis | V-1.0 | `requirements/V-1.0/Stakeholder_Analysis.docx` |
| DOC-04 | Requirement Gathering Techniques | V-1.0 | `requirements/V-1.0/Requirement_Gathering_Techniques.docx` |
| DOC-05 | Product Backlog, Epics & Acceptance Criteria | V-1.2 | `project-management/Product_Backlog_V-1.2.xlsx` (V-1.1 retained) |
| DOC-06 | Sprint 1 Task Planning & Capacity | V-1.0 | `project-management/Sprint1_Tasks.xlsx` |
| DOC-07 | Sprint 2 Task Planning & Capacity | V-1.0 | `project-management/Sprint2_Tasks.xlsx` |
| DOC-08 | Test Scenarios / Test Cases (`T-01`–`T-10`) | V-1.1 | `testing/V-1.1/Test_Cases.xlsx` (V-1.0 retained) |
| DOC-09 | Test Summary Matrix (SP-1, SP-2) | V-1.1 | `testing/V-1.1/Test_Matrix.xlsx` (V-1.0 retained) |
| DOC-10 | Sprint Ceremonies (simulated) | V-1.0 | `project-management/Sprint_Ceremonies.docx` |
| DOC-11 | Agile-Aligned Gantt Schedule | V-1.0 | `project-management/Gantt_Chart.xlsx`, `Gantt_Chart.png` |
| DOC-12 | Configuration and Version History Register | V-1.2 | `version-control/V-1.2/Version_Control_Document.docx` (V-1.1 and V-1.0 retained) |
| DOC-13 | Deployment and Rollback Plan | V-1.0 | `deployment/V-1.0/Deployment_Plan.docx` |
| DOC-14 | Maintenance and Change Control Plan | V-1.0 | `deployment/V-1.0/Maintenance_Plan.docx` |
| — | UML Design Package (`D-UC-01`–`D-ACT-02`, 7 diagrams; D-SQ-01 revised) | V-1.0 / V-1.1 | `design/V-1.0/` (baseline), `design/V-1.1/` (revised D-SQ-01, SS-18) |
| — | Trello sprint evidence (8 screenshots) | — | `project-management/` |
| — | GitHub repository, commit-history & collaborator evidence (SS-16, SS-17, SS-19) | — | `version-control/github-screenshots/` |

All artifacts are **Draft** status with review and approval pending. Version history for each artifact is preserved inside the document or workbook itself.

## Scope & Disclaimer

- This is an academic **documentation and design simulation**; it does not represent an implemented, tested or deployed system.
- All stakeholder roles are hypothetical, and no participation by an actual hospital is claimed.
- Sprint dates and ceremony dates belong to the simulated timeline and are not records of real meetings or verified attendance.
- No real patient data is used; test fixtures are synthetic.
- Reviews and approvals remain **pending**; nothing in this repository should be read as an approved baseline.

---

**Course:** CSE 220 — Software Engineering · **Project:** Hospital Management System · **Version:** V-1.1/V-1.2 revisions (Draft) · V-1.0 baseline retained · **Last updated:** 14 December 2026

## Final Project Review

The project includes requirements documentation, stakeholder analysis,
UML design diagrams, Agile sprint planning, testing documentation,
version control, deployment planning, and maintenance planning.

Test cases and the test matrix have been prepared. Test execution
remains pending because application implementation is outside
the scope of this project-management simulation.
