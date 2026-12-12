# Local Study Assistant | Final Design Report

CS 5001 Senior Design I � Fall 2026 � Local Agent Systems

## Contents

1. [Team names including the advisor, and a project abstract](#1-team-names-including-the-advisor-and-a-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team names including the advisor, and a project abstract

**Team:** Local Agent Systems  
**Member:** Jason Galanie, sole member  
**Project advisor:** None during Fall 2026. Advisor selection is pending for Spring 2027.

**Abstract.** Local Study Assistant is a single-user Windows project that preserves course notes and turns selected material into source-linked practice. A local prototype supports text imports, checked flashcard drafts, manual cards, and review. The next release targets readable PDF import and course-scoped retrieval using local models.

## 2. Project Description

The project started as a general local agent harness and narrowed to study workflows. The prototype saves rough notes, imports text/Markdown, creates manual or optional Ollama-assisted cards, and schedules self-rated review. The first release targets the current local web app, readable PDF imports, evidence-linked guides, and course-scoped search. Calendar, lecture suggestions, PPTX parsing, and the native bridge remain designed extensions. [Project description](Project-Description.md) � [Prototype and setup](docs/prototype.md)

## 3. User Stories and Design Diagrams

The [user stories](User_Stories.md) cover guides, course-based feedback, local generation, accessible practice, and notes beside slides. [D0](Design_Diagrams/D0_High_Level_Design.md) defines component boundaries. [D1](Design_Diagrams/D1_Detailed_Design.md) defines entities, retrieval, and typed interfaces. [D2](Design_Diagrams/D2_Detailed_Design.md) extends these into component contracts, edge cases, and failure handling. [Peer review notes](Design_Diagrams/Peer_Review_Notes.md) cross-reference the supplied D0 feedback against D2.

| Diagram | What it shows and how to read it |
| --- | --- |
| [D0 architecture](Design_Diagrams/D0_Block_Diagram.svg) | Boxes are components and labeled connectors identify interfaces. |
| [D0 capture flow](Design_Diagrams/D0_Capture_Flow.svg) and [study flow](Design_Diagrams/D0_Study_Flow.svg) | Process boxes are steps, decision nodes are branches, and arrows give execution order. |
| [D1 data model](Design_Diagrams/D1_Data_Model.svg) and [D2 data extensions](Design_Diagrams/D2_Data_Extensions.svg) | Boxes are entities with keys. Lines show relationships and multiplicity. |
| [D2 import failure flow](Design_Diagrams/D2_Import_Error_Flow.svg) and [job states](Design_Diagrams/D2_Job_State_Machine.svg) | Import arrows show outcomes. Job arrows show state transitions. Red marks failure paths. |

| ID | D2 component | Purpose |
| --- | --- | --- |
| C1 | Desktop interface | Coordinate requests, note capture, and keyboard source navigation. |
| C2 | Course workspace | Keep course context and meeting associations. |
| C3 | Material importer | Validate and stage documents, preserving exact source locations. |
| C4 | Study engine | Retrieve evidence and run checked background drafting jobs. |
| C5 | Ollama connection | Bound and validate local inference calls. |
| C6 | Local data store | Keep revisions, resolve citations, and recover interrupted writes. |
| C7 | Access boundary | Restrict access to trusted local entry points. |
| C8 | Notifications | Announce job status and errors in the app. |
| C9 | Configuration/setup | Verify model readiness, consent, and setup settings. |
| C10 | Logging | Record bounded diagnostic metadata. |
| C11 | Practice/review | Reveal answers, record self-ratings, and schedule practice. |
| C12 | Lecture assistance | Keep checked slide suggestions separate from original notes. |

### Requirements-to-test traceability

The [requirements](Requirements_Document.md) define the stable IDs and priorities. The [technical specification](Technical_Specification.md) maps those IDs to the D0-D2 design. The [test plan](Test_Plan.md) and [case registry](Testing/Test_Cases.json) describe verification. The matrix below includes deferred coverage, which has [verification procedures](Testing/Deferred_Verification.md) to run when the corresponding feature returns. It records planned coverage. The complete tabular source is [Traceability.csv](Specifications/Traceability.csv).

| Requirement | Description | Design element | Test cases |
| --- | --- | --- | --- |
| REQ-01 | Course-bound persistent notes | D1 save_note; D2 C2/C6, 2.8; T4 | TC-001, TC-034, TC-035 |
| REQ-02 | Bounded readable file import | D2 F2, ImportSupervisor 2.5; C3; T6 | TC-002 |
| REQ-03 | Checked evidence and exact source opening | D1 Citation/resolve_reference; D2 C1/C4 | TC-003, TC-036, TC-037 |
| REQ-04 | Manual cards and explicit acceptance | D1 accept_item; D2 C11, 2.13; T9 | TC-004, TC-038, TC-039 |
| REQ-05 | Checked local-model flashcard drafts | D1 algorithm B/submit_task; C4/C5; T9 | TC-005 |
| REQ-06 | Course-scoped exact semantic retrieval | D1 algorithm A/search_evidence; C4/C6; T8 | TC-006, TC-040, TC-041 |
| REQ-07 | Evidence-bounded guides and coverage warnings | D1 algorithm B; StudyItem/Citation; C4; T9 | TC-007 |
| REQ-08 | Background jobs, cancellation and recovery | D2 F3/JobSupervisor 2.6; C4; T5/T9 | TC-008 |
| REQ-09 | Self-rated practice and review intervals | D2 ReviewState/ReviewEvent/rate 2.13; C11 | TC-009 |
| REQ-10 | Immutable edits and stale-revision rejection | D1 Source revisions; D2 updateNote 2.8; T4 | TC-010 |
| REQ-11 | Source deletion and dependent cleanup | D2 deleteSource/ManagedFileRecovery 2.8; C6; T10 | TC-011, TC-042, TC-043 |
| REQ-12 | Consistent portable course export | D2 exportCourse 2.8; C6; T10 | TC-012 |
| REQ-13 | Model consent and profile readiness | D2 AppSettings/ModelProfile 2.11; C9; T7 | TC-013 |
| REQ-14 | Nonintrusive progress announcements | D2 StatusPresenter 2.10; C8 | TC-014 (deferred) |
| REQ-15 | Recurring calendar (deferred) | D2 F1/ScheduleRule/saveRule 2.4; C2 | TC-015 (deferred) |
| REQ-16 | Lecture assistance (deferred) | D2 F1/SuggestionEvidence/LectureAssistant 2.14 | TC-016 (deferred) |
| REQ-17 | PPTX extraction (deferred) | D2 ImportSupervisor 2.5; C3 | TC-017 (deferred) |
| REQ-18 | Trusted native bridge (deferred) | D2 BridgeGuard 2.9; C1/C7 | TC-018 (deferred) |
| REQ-19 | Formative quiz attempts (optional) | D2 Attempt/submitAnswer 2.13; C11 | TC-019 (deferred) |
| NFR-01 | Locality, consent and content-free logs | D2 2.7/2.11/2.12; C5/C9/C10 | TC-020, TC-044, TC-045 |
| NFR-02 | No required hosted-service cost | D1 local stack sec.6; C6/C9; LICENSE | TC-021, TC-046, TC-047 |
| NFR-03 | Keyboard and spoken-label workflow | D2 2.3/2.10/2.13; C1/C8/C11; T13 | TC-022 |
| NFR-04 | Committed-note fault recovery | D2 F2/F3/2.8; C3/C4/C6; T11/T12 | TC-023, TC-048, TC-049 |
| NFR-05 | Loopback, request and text boundaries | D0 I1; D2 C7; server.py/web/app.js; T12 | TC-024, TC-050, TC-051 |
| NFR-06 | Clean-account Windows setup | D2 SetupController 2.11; C9; T14 | TC-025 |
| NFR-07 | Bounded diagnostics and graceful failure | D2 DiagnosticSink 2.12; C10; T12 | TC-026 (deferred) |
| NFR-08 | Save latency and model deadline | D0 timing; D1 size; D2 adapter 2.7; C5/C6 | TC-027 |
| NFR-09 | Question-quality evaluation record | D1 algorithm B; evaluation plan; T11/T15 | TC-028 |
| CON-01 | No required paid API or hosted backend. | D1 sec.6; C5/C6/C9 | TC-029 |
| CON-02 | One student/OS account on one device; no multi-user service. | D0 I1; D2 2.9; C1/C7 | TC-030 |
| CON-03 | Windows first; target hardware resources are not measured yet. | D1 size; D2 2.11; C3/C5/C9 | TC-031 |
| CON-04 | Use permitted content; retain MIT and upstream/model notices. | D2 2.11; C3/C9; Ethics/NOTICE | TC-032 |
| CON-05 | Sole member; 4-8 hours/week, with proposed 6-hour average. | D2 component audit; Planning T1-T15 | TC-033 |

## 4. Project Tasks and Timeline

The [task list](Tasklist.md) and [milestone plan](Planning/Task_and_Milestone_Plan.md) define 15 work packages. The first release prioritizes durable notes, readable PDF import, retrieval, practice, and data control. Test the core end-to-end flow before packaging or extending scope. [Timeline and allocation](Planning/Daily_Allocation.csv)

## 5. ABET Concerns Essay

Privacy depends on local processing, informed consent, and keeping course content out of diagnostic logs. Accessibility requires testing the keyboard and screen-reader path from practice to source and back. The prototype checks quoted spans, while students judge whether the answer is correct. [Ethics statement](Ethics_Statement.md) � [Constraints essay](Constraints_Essay.md) � [Attribution and licenses](NOTICE.md)

I used OpenAI Codex to help draft, format, and assemble design and course artifacts, including this report, the evidence-based notebook reconstruction, and the PDF exports. My supplied reviews and effort estimates underpin the participation and hours records. Pending validations and course evidence gaps are listed here and in the linked artifacts.

## 6. PPT Slideshow

[Final PowerPoint](Presentation/Local_Agent_Systems_Presentation.pptx) � [Final slide PDF](Presentation/Local_Agent_Systems_Presentation%281%29.pdf) � [Recorded presentation](Presentation/Assignment_13_Recording.md)

## 7. Self-Assessment Essays

I managed the project as the sole member. My main design lesson was to keep note capture independent of the model and require traceable evidence for AI drafts. Local model performance on ordinary laptops is the least certain part of the design. I will use TC-027 and TC-031 to measure indexing time, generation time, and peak memory on two representative Windows machines before settling the model and setup requirements. [Public readiness summary](docs/self-assessment.md)

## 8. Professional Biographies

[Jason Galanie](bios/Jason-Galanie.md) is a University of Cincinnati computer science student with experience in software, data analysis, and AI automation.

## 9. Budget

The project records list no expenses or donated items. The prototype uses existing hardware and open-source software. No required hosted-model or API fee is part of the design. Receipt and donation values have not been independently verified.

## 10. Appendix

- [Repository](https://github.com/kazoogh/local-agent-harness) � [Commit history](https://github.com/kazoogh/local-agent-harness/commits/main/)
- [Fourteen-week design notebook](notebooks/galanie_notebook.md) � [Elicitation and interview notes](docs/elicitation/week04.md) � [Advisor record](Advisor_Record.md)
- [Reference index and verification artifacts](docs/appendix.md) � [Presentation peer reviews](Presentation/Assignment_13_Peer_Reviews.md)
- The semester effort estimate is approximately **84 hours** (14 weeks x 6 hours, the midpoint of my typical 4-8-hour range). Some weeks took about 12 hours. The estimate exceeds the 45-hour target. The notebook identifies dates and artifacts that corroborate activity. Exact weekly hours and a contemporaneous time log are unavailable.
- I had no advisor this semester, so there are no advisor meeting minutes or signed advisor assessment. Evidence of peer review and student interviews is linked above.


