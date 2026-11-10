# Sprint 1 planning (simulated) · 2026-10-20

## Planning poker

| Item | A | B | C | D | Agreed | Note |
|---|---|---|---|---|---|---|
| B-01 Project skeleton, CI, Docker, Flyway | 3 | 3 | 5 | 2 | 3 | C explains Flyway baseline migrations and multi-stage Docker build take extra time; D argues boilerplate Spring/Vite Docker Compose exists; team agrees on 3 points using starter template. |
| B-02 Register with email, name, role | 3 | 2 | 5 | 3 | 3 | C argues custom BCrypt hashing and duplicate email error handling add overhead; B notes Spring Data JPA `@Column(unique=true)` simplifies logic; team agrees on 3 points. |
| B-03 Log in, JWT with 12 h expiry | 5 | 8 | 5 | 5 | 5 | B explains token refresh rotation and blacklisting; team agrees to keep token validation strictly stateless with 12 h HMAC-SHA256 and defers refresh rotation, agreeing on 5 points. |
| B-04 Role checks, instructor/student pages | 3 | 3 | 3 | 5 | 3 | D notes separate frontend route guards for instructor/student; team confirms `@PreAuthorize("hasRole(...)")` handles backend authorization cleanly and agrees on 3 points. |
| B-05 Create quiz (title, description, vis.) | 5 | 5 | 5 | 5 | 5 | Unanimous consensus at 5 points for quiz metadata CRUD endpoints, validation, and dashboard list view. |
| B-06 Add, edit, reorder, delete questions | 8 | 13 | 8 | 8 | 8 | B explains the drag-and-drop reorder complexity; team agrees to keep 8 points and put "drag-and-drop" out of scope (buttons up/down instead). |
| B-07 Single- and multi-answer questions | 3 | 2 | 5 | 5 | 3 | C and D raise multi-answer partial scoring complexity; team agrees on binary all-or-nothing scoring for Sprint 1, reducing scope to 3 points. |

**Committed:** 30 points (~ 75 h of 80 h capacity)  
**Capacity check:** 4 developers × 10 h/week × 2 weeks = 80 h available. At 1 story point ≈ 2.5 h, 30 points correspond to 75 person-hours (93.75% utilization, maintaining a 5 h / 6.25% contingency buffer).  
**Sprint goal:** Deliver a verifiable end-to-end foundation where instructors can register, securely authenticate, create multiple-choice quizzes, and add timed questions on a verified CI-tested skeleton.

---

## Burndown analysis

* **First two days behind:** **Day 2 (D2)**. On D2, remaining points remained at 30 while the ideal linear burndown required reaching 24 points (a 6-point deficit). Because 30 points corresponds to the ideal value on Day 0, the team was first two full working days behind schedule at the end of D2.
* **Velocity achieved:** **25 points**. Out of the 30 committed story points, items B-01 (3), B-02 (3), B-03 (5), B-04 (3), B-06 (8), and B-07 (3) satisfied all Definition of Done criteria, totaling 25 completed points.
* **Returned to product backlog:** **B-05 (5 points)**. Item B-05 ("Create quiz metadata") remained incomplete at D10 with open acceptance testing defects regarding quiz visibility persistence, returning its full 5 points to the Product Backlog for Sprint 2.
* **Forecast sprints 2–4:** **(120 - 25) / 25 = 3.8 sprints needed, with only 3 sprints left.**  
  With a total remaining Must + Should scope of 95 points (120 - 25) and an empirical velocity of 25 points/sprint, the team would require 3.8 sprints (95 / 25 = 3.8). Since only 3 sprints remain (Sprints 2, 3, and 4), maximum projected capacity is 75 points (3 × 25). The project faces a 20-point deficit (95 - 75 = 20 points). To ensure all 8 Must requirements are complete by Gate 2 without breaching the schedule tolerance, the team must formally descope at least 20 points of Should features or defer them to post-pilot releases.
