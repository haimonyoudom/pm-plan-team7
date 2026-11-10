# Sprint Retrospective · Sprint 1

## Sprint
* **Sprint Name:** Sprint 1 (Foundations & Core Quiz Authoring)
* **Timebox:** 2026-10-20 to 2026-11-02 (10 working days, Weeks 4–5)
* **Date & Location:** 2026-11-02, 15:30–16:15 (Lab Room 302 & Discord)

## Attendees
* **Student A** (Product Owner / Developer)
* **Student B** (Scrum Master / Developer)
* **Student C** (Developer)
* **Student D** (DevOps / QA / Developer)

---

## Data

* **Committed Story Points:** 30 points (7 user stories: B-01 through B-07)
* **Achieved Velocity:** 25 points (6 user stories satisfied Definition of Done)
* **Incomplete Work:** 5 points (Item B-05 "Create quiz metadata" returned to Product Backlog)
* **Burndown Observations:**
  * **Initial 2-Day Flatline (D0–D2):** The team burned 0 points across the first 48 hours. Developers encountered unforeseen Docker Compose port collisions and Flyway schema migration errors during initial environment setup, placing the sprint 2 full working days behind the ideal line by end of D2.
  * **Mid-Sprint Plateau (D4–D5):** Remaining points stalled at 23 points for two days due to PR review bottlenecks on the JWT authentication module (B-03).
  * **End-of-Sprint Tail (D10):** The team entered D10 with 5 points remaining. Item B-05 had unresolved acceptance criteria defects regarding quiz visibility persistence and could not be marked "Done" under our strict DoD.

---

## What went well
1. **Core Architecture Stability:** The CI pipeline, Docker environment, and Flyway baseline (B-01) were established and stabilized, running automated unit tests on every PR.
2. **Robust Authentication Delivery:** User registration (B-02), JWT token issuing (B-03), and role-based route protection (B-04) met all Definition of Done criteria with automated test coverage exceeding 82%.
3. **Effective Scope Control in Planning:** Dropping complex drag-and-drop reordering in B-06 (in favor of arrow buttons) and using binary scoring in B-07 allowed the team to successfully close an 8-point and a 3-point story despite early delays.

---

## What to improve
1. **Environment Setup Delays:** Zero progress was registered on D1 and D2 because developers worked in silos resolving local database and Docker issues.
2. **Review Latency & Uncapped WIP:** Developers began working on new stories while previous pull requests sat unmerged, resulting in a mid-sprint review bottleneck and late discovery of defects in B-05.
3. **Overestimating Velocity Capacity:** Committing 30 points with no previous empirical velocity left zero margin for technical hiccups, leading to an incomplete 5-point story at sprint cutoff.

---

## Actions

| # | Action | Owner | Due date | Check in next retrospective |
|---|---|---|---|---|
| **A-01** | **Standardize Pre-configured Local Dev Containers:** Pre-build and publish a unified Docker image and `.env.example` template to eliminate environment drift and guarantee zero zero-burn days on D1–D2. | Student D | Sprint 2 Day 1 (2026-11-03) | Confirm D1 burndown shows burned points and no environment blockers. |
| **A-02** | **Enforce Strict WIP Limit (Max 2 Stories) & 4-Hour PR SLA:** Implement a team WIP limit of 2 in-flight stories and a 4-hour review SLA so PRs are merged before starting new stories, preventing end-of-sprint leftovers like B-05. | Student B (Scrum Master) | Sprint 2 Day 1 (2026-11-03) | Review PR turnaround times and ensure zero unfinished stories at sprint cutoff. |
| **A-03** | **Calibrate Commitment Velocity to 25 Points:** Re-baseline Sprint 2 planning commitment to the empirically achieved velocity of 25 points and descope lower-priority Should items with the PO to protect Gate 2. | Student A (Product Owner) | Sprint 2 Planning (2026-11-03) | Verify Sprint 2 velocity matches planned commitment within +/- 10% tolerance. |
