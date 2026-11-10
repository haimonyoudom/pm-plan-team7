# Scrum setup · Realtime Quiz

## Roles

| Role | Person | Accountable for | Not responsible for |
|---|---|---|---|
| Product owner | Student A | Maximizing product value, maintaining and ordering the Product Backlog, defining acceptance criteria, and ensuring user stories align with sponsor expectations and MoSCoW priorities. | Day-to-day task assignment to developers, facilitating sprint ceremonies, managing project budget/cash, or deciding how code is implemented technically. |
| Scrum master | Student B | Facilitating Scrum events, coaching the team in Scrum practices, removing blockers and impediments, and protecting the team from scope creep during sprints. | Prioritizing backlog items, making business trade-offs, managing project governance gates, or directing developer technical solutions. |
| Developers | Students A, B, C, D | Estimating story points, breaking user stories into tasks, delivering increments that meet the Definition of Done, and self-organizing during the sprint. | Approving formal stage gate transitions, managing the $200 cash budget, or negotiating contractual scope with the sponsor. |
| Project manager | Supervising Lecturer | Stage gates, overall budget/hours governance, academic compliance, stakeholder communication, and project-level risk/exception escalation (outside Scrum). | Managing daily sprint backlog tasks, assigning daily dev work, or dictating sprint velocity. |
| Sponsor | Head of IT | Authorizing project funding ($200 cash cap), approving phase gates (G1–G4), validating pilot acceptance, and steering business direction (outside Scrum). | Attending daily scrums, micro-managing sprint backlog items, or resolving technical implementation defects. |

When a Product Owner also acts as a developer, a conflict of interest arises where they may prioritize technical preferences or ease of implementation over user value and scope discipline; this is limited by requiring explicit Given/When/Then acceptance criteria per item, peer review of backlog priorities with the Scrum Master, and validating delivery against the baselined Must requirements.

## Sprint goal (sprint 1, weeks 4-5)

Deliver a verifiable end-to-end foundation where instructors can register, securely authenticate, create multiple-choice quizzes, and add timed questions on a verified CI-tested skeleton.

## Event calendar · sprint 1 (weeks 4-5, 2026-10-20 to 2026-11-02)

| Event | Date(s) | Time | Timebox | Attendees | Output |
|---|---|---|---|---|---|
| Sprint planning | Tue 2026-10-20 | 10:00 | 2 h | PO (Student A), SM (Student B), Developers (Students A-D) | Sprint goal, Sprint 1 backlog |
| Daily scrum | Mon-Fri 10-21..11-02 | 09:00 | 15 min | Developers (Students A-D), SM (Student B) | Daily plan update, identified blockers and impediments |
| Backlog refinement | Wed 2026-10-28 | 14:00 | 1 h | PO (Student A), SM (Student B), Developers (Students A-D) | Refined and estimated stories for Sprint 2 with acceptance criteria |
| Sprint review | Mon 2026-11-02 | 14:00 | 1 h | Team (Students A-D), PM (Lecturer), Sponsor (Head of IT invited) | Demonstrated working increment, stakeholder feedback, updated backlog |
| Sprint retrospective | Mon 2026-11-02 | 15:30 | 45 min | PO (Student A), SM (Student B), Developers (Students A-D) | Actionable process improvements for Sprint 2 |

## Definition of ready

A backlog item must satisfy all five criteria before entering sprint planning:

1. **Requirement Traceability:** The user story has a clear user/business description and maps to at least one approved Functional Requirement ID (`FR-xx`).
2. **Acceptance Criteria:** Specific, testable acceptance criteria are defined in Given/When/Then (BDD) format with clear pass/fail conditions.
3. **Fibonacci Estimation:** Sized by the developers in Fibonacci story points (1, 2, 3, 5, or 8) with no single story exceeding 8 points.
4. **Dependencies Resolved:** All technical, architectural, and data dependencies are identified, evaluated, and unblocked.
5. **UI/UX Sketch & API Contract:** A wireframe/sketch or defined API endpoint contract exists and is agreed upon by developers.

## Definition of done

An increment is considered "Done" when all of the following generic criteria are satisfied:

1. **Automated Build (CI):** Code compiles and builds cleanly with zero errors/warnings on the automated CI pipeline.
2. **Automated Unit & Integration Tests (CI):** All existing and new automated unit and integration tests pass green on the CI pipeline upon every pull request.
3. **Code Coverage Floor (CI):** Line coverage of new/modified service and business logic code is >= 80% as verified by the CI JaCoCo coverage report.
4. **Static Analysis & Secret Check (CI):** Static analysis passes with zero critical/high security vulnerabilities and no credentials, tokens, or secrets committed in git.
5. **Code Style & Linting (CI):** Code strictly adheres to repository linting and style rules with zero automated CI lint violations.
6. **Peer Code Review:** Pull request has been reviewed and approved by at least one other developer, with all discussions resolved.
7. **Acceptance Criteria Verification:** All Given/When/Then acceptance criteria specified in the user story are validated and demonstrated.
8. **Responsive & Cross-Browser Verification:** Demonstrated and verified on both desktop and mobile-sized viewports across the last two versions of major browsers.
9. **Documentation & Release Notes:** Public APIs, endpoints, and deployment configuration changes are documented in the repository.

Planning velocity: 30 points · capacity: 4 x 10 h x 2 weeks = 80 h

