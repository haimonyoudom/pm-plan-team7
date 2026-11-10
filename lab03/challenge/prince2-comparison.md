# PRINCE2 Comparison · Realtime Quiz Hybrid Life Cycle

This document compares the tailored hybrid governance framework used in the Realtime Quiz project against the standardized **PRINCE2** (Projects IN Controlled Environments) methodology.

---

## 1. Governance Mapping Table

| # | Hybrid Element (Realtime Quiz) | PRINCE2 Equivalent | Role & Purpose in Realtime Quiz Context |
|---|---|---|---|
| 1 | **Sponsor** (Head of IT) | **Project Board · Executive** | Owns the business case, authorizes project funding ($200 cash cap), signs off on stage gates G1–G4, and retains ultimate decision authority. |
| 2 | **Project Manager** (Supervising Lecturer) | **Project Manager** | Manages stage gates, academic compliance, milestone tolerances, and macro-level reporting outside the daily Scrum team. |
| 3 | **Product Owner** (Student A) | **Senior User** | Represents student and instructor stakeholder interests, orders the Product Backlog, and ensures delivered features maximize user value. |
| 4 | **Sprint** (Two-week agile delivery timebox) | **Management Stage / Work Package** | Structured development delivery increment executed under self-organizing Scrum with defined velocity, capacity, and a clear goal. |
| 5 | **Stage Gate** (G1–G4 checkpoints) | **End Stage Assessment** | Formal review point where the Sponsor and PM evaluate deliverables, verify tolerances, and authorize progression to the next phase. |
| 6 | **Backlog Item** (`B-xx` with BDD criteria) | **Product Description** | Defines the purpose, composition, derivation, format, and explicit Given/When/Then acceptance criteria for each software deliverable. |
| 7 | **Definition of Done** (DoD) | **Quality Criteria & Quality Register** | Measurable quality checklist (CI build, automated test coverage >= 80%, zero Sev-1 defects, code review) verified before accepting an increment. |
| 8 | **Weekly Report** (1-page highlight report) | **Highlight Report** | Brief periodic status update submitted to the PM and Sponsor covering progress, upcoming work, active risks, and tolerance status. |
| 9 | **Tolerance Breach** (Time, Cost, Scope, Quality) | **Exception Report & Exception Plan** | Structured escalation triggered when a forecasted or actual metric exceeds stage tolerance thresholds, proposing corrective options. |
| 10 | **Closure Criteria** (Pilot sign-off & handover) | **Closing a Project (End Project Report)** | Formal verification of final deliverables, operational runbook handover, budget reconciliation under $200, and team retrospective synthesis. |

---

## 2. What PRINCE2 Would Add That Our Governance Lacks

Adopting full PRINCE2 would introduce **continuous business justification** anchored by an evolving, audit-ready Business Case that must be re-validated at every stage boundary rather than only at project initiation. Importantly, PRINCE2 would establish formal **Senior Supplier** representation on the Project Board alongside the Executive and Senior User; for the Realtime Quiz project, this would mean IT Operations and VPS hosting administrators have direct voting accountability to verify infrastructure readiness (such as WebSocket concurrency support and network bandwidth) before authorizing delivery stages. Additionally, PRINCE2 mandates structured **Product Descriptions** baselining measurable Quality Tolerances and verification methods for every work package upfront, combined with formal **Configuration Management** and an active **Issue Register** to capture off-specifications (e.g., student devices dropping WebSocket connections during quiz trials) with rigorous impact analyses before any developer makes code compromises.

## 3. What PRINCE2 Would Make Heavier

Applying textbook PRINCE2 would impose crippling bureaucratic overhead on a part-time student capstone project where each of the four developers contributes only 10 hours per week (40 person-hours total per week). Mandating separate Stage Plans, formal Work Package authorizations signed by the PM, Daily Logs, Lessons Logs, formal End Stage Reports, and Project Board meetings for minor tolerance variances would consume an estimated 25% to 30% of team capacity on administrative documentation rather than programming. Furthermore, PRINCE2’s formal Exception Procedure—requiring an Exception Report, an Exception Plan, and formal Project Board approval before adjusting sprint backlogs—would paralyze the agile feedback loop, preventing developers from rapidly descoping non-essential Should features (such as drag-and-drop question reordering) or resolving WebSocket timer synchronization issues within their two-week sprint timebox.
