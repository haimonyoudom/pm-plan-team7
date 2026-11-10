# Lab-03: life cycle and methodology · Realtime Quiz

The Realtime Quiz project adopts a **hybrid life cycle** (weighted score 4.00, compared to Pure Scrum 2.90 and Waterfall 2.65), as formally documented in [TDR-01](tailoring-decision-record.md). The project exhibits a constrained hybrid profile (score 3.05): it combines fixed governance milestones (week-3 baseline, week-7 MVP demo, week-14 pilot, and a $200 cash cap) with significant technical uncertainty surrounding real-time WebSocket connectivity, server-authoritative timers, and concurrency. Predictive upfront planning (weeks 1–3) baselines the eight Must features, schedule, and quality standards, while four two-week agile delivery sprints (weeks 4–11) allow the part-time four-student team to mitigate technical risks through rapid iterations, continuous integration, and frequent stakeholder feedback.

The sponsor maintains strict governance over this hybrid life cycle through four formal stage gates ([G1–G4 in governance.md](governance.md)), stage-specific tolerances managed by exception, and regular communication checkpoints. Formal sponsor approval is required at G1 (week 3 plan approval), G2 (week 7 MVP demo), G3 (week 11 release candidate), and G4 (week 14 acceptance and closure). Between gates, the sponsor is invited to bi-weekly sprint reviews, receives a 1-page weekly highlight report every Monday, and is protected by defined thresholds across time, cost, scope, quality, and risk. Any forecast or actual tolerance breach immediately triggers a structured three-line exception report escalating through the Scrum Master and Project Manager to the sponsor for decision.

## Files

| File | What it contains (one line) |
|---|---|
| lab03/project-profile.md | Weighted evaluation across five dimensions scoring 3.05, placing the project firmly in the hybrid life cycle band. |
| lab03/approach-comparison.md | Comparative analysis of Waterfall, Pure Scrum, and Hybrid against project constraints with sensitivity testing. |
| lab03/approach-scoring.csv | Multi-criteria decision matrix scoring the three candidate life cycles across weighted evaluation criteria. |
| lab03/tailoring-decision-record.md | Tailoring Decision Record (TDR-01) documenting the adoption of the hybrid model, tailored practices, and phase gates. |
| lab03/life-cycle.mmd | Mermaid Gantt chart detailing the 14-week hybrid schedule across predictive, agile delivery, and release phases. |
| lab03/life-cycle.svg | Rendered SVG vector graphic of the 14-week hybrid life cycle Gantt chart with phase gates. |
| lab03/scrum-setup.md | Scrum roles table, sprint 1 goal and event calendar, Definition of Ready, Definition of Done, and team capacity. |
| lab03/sprint-1-backlog.csv | Sprint 1 backlog containing 7 Must items totaling 30 story points with BDD acceptance criteria. |
| lab03/governance.md | Stage gate checklists (G1–G4), stage tolerances, reporting frameworks, and project closure criteria. |
| lab03/challenge/sprint-1-planning.md | Sprint 1 planning poker simulation resolving estimates, capacity sanity check, and burndown analysis. |
| lab03/challenge/burndown.mmd | Mermaid xychart-beta diagram plotting the 10-day Sprint 1 ideal and actual burndown lines. |
| lab03/challenge/retrospective-template.md | Sprint 1 retrospective record with data observations and actionable process improvement commitments. |
| lab03/challenge/prince2-comparison.md | Comparison mapping 10 hybrid elements to PRINCE2 equivalents with project-specific trade-off analysis. |

## Inputs reused

| Input | Version / tag |
|---|---|
| lab01/project-charter.md | Version 1.0 (2026-09-29) · SMART objectives (O1–O5), 14-week timeline, 490 h effort, $200 cash cap, and constraints (§7). |
| lab01/stakeholder-list.md` | Version 1.0 (2026-10-20) · Stakeholder register (`stakeholders.md`/`stakeholders.csv`) defining sponsor (S01), PM (S02), team (S03), and veto DPO (S09). |
| lab02/moscow-list.md | Version 0.2 (2026-11-03) · MoSCoW prioritization catalog (`moscow.md`/`features.csv`) with 8 Must features (300 h) and FR-xx IDs. |
| lab02/constraint-analysis.md | Version 0.2 (2026-11-03) · Six-constraint analysis (`constraints.md`/`constraints-assumptions-log.md`) establishing fixed time/cost/quality and flexible scope. |

## Change log

| Date | Version | Change |
|---|---|---|
| 2026-11-10 | 0.1 | Lab-03 · life cycle selection, Scrum setup and governance added |
| 2026-11-10 | 0.2 | Lab-03 Challenge · Sprint 1 simulation, burndown, retrospective, and PRINCE2 comparison added |
