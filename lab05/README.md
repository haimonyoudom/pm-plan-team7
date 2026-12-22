# Lab-05: scheduling and time management · Realtime Quiz

The schedule combines a CPM network (22 activities, levelled into baseline v1.0, 61 working days from Mon 28 Sep 2026 to Thu 31 Dec 2026) with five 2-week build sprints (120 story points). A visible 5-day reserve sits in week 13 before the week-14 pilot. The MVP milestone M2 is in week 10.

## Files

| File | What it contains (one line) |
|---|---|
| lab05/activity-list.csv | 22 activities with WBS work package, predecessors, relationship type, lag/lead and owner. |
| lab05/milestones.csv | Milestones M1–M4 with acceptance criterion, target week and predecessors. |
| lab05/estimates.csv | Three-point (O/M/P) PERT estimates with E, σ, variance, duration, people and effort hours. |
| lab05/network.md | Mermaid precedence network with critical activities highlighted and non-FS links labelled. |
| lab05/cpm-table.csv | Forward/backward pass by hand: ES, EF, LS, LF, total and free float, critical flag. |
| lab05/critical-path.md | All paths, critical and near-critical paths, PERT σ and completion probabilities, shortening plan. |
| lab05/gantt.md | Baseline v1.0 Gantt (Mermaid fallback for ProjectLibre) on the holiday calendar. |
| lab05/levelling-notes.md | Holiday calendar, resource levelling and compression decisions, milestone placement check. |
| lab05/sprint-plan.md | Activities mapped to Sprint 0–5 and the pilot fortnight with points, capacity check and velocity forecast. |
| lab05/burnup.md | Release burnup chart (scope vs done), velocity, remaining points and descoping decision. |
| lab05/baseline.csv | Schedule baseline v1.0: baseline start/finish/duration and critical flag per activity, reserve and milestone. |
| lab05/variance-report.md | Status at 20 Nov 2026: variance per activity, critical-path and pilot forecast, reserve, probability, proposal. |
| lab05/schedule-management-plan.md | Method, tools, calendar, estimating, reserve policy, thresholds, reporting and baseline change rule. |
| lab05/README.md | This file: lab record, inputs reused and change log. |
| lab05/challenge/compression.csv | Challenge: crash slopes (`slope_h_per_day`), max savings formulas, and fast-track options for critical-path activities. |
| lab05/challenge/monte-carlo.csv | Challenge: 10-run triangular Monte-Carlo simulation of the compressed schedule with Excel/Calc formulas and day-60 count. |
| lab05/challenge/memo.md | Challenge: one-page sponsor memo with step-by-step compression to day 60, PERT vs. Monte-Carlo comparison, 3 options, and recommendation. |

## Inputs reused

| Input | Version / tag |
|---|---|
| lab01/project-charter.md | v1.0 (2026-09-29): 14-week constraint, week-14 pilot, team of four. |
| lab02/moscow.md | v0.2 (2026-11-03): 8 Must features, 300 h; F13 media = Could. Used for descoping. |
| lab03/tailoring-decision-record.md | TDR-01 v1.0, commit `8345d2f`: hybrid life cycle (predictive plan plus 2-week sprints). |
| lab03/governance.md | v1.0, commit `8345d2f`: stage gates and time tolerances (Stage 3: +2 working days). |
| lab03/scrum-setup.md | v1.0, commit `11a1ac3`: team roles, sprint length and Definition of Done. |
| lab04/wbs.csv | Not committed in this repository. The WBS codes (1.1.1 … 1.6.3) are carried in the `work_package` column of activity-list.csv. |

## Change log

| Date | Version | Change |
|---|---|---|
| 2026-12-15 | 0.1 | Activity list, milestones, three-point estimates, network and CPM table, ProjectLibre/Mermaid schedule and levelling |
| 2026-12-16 | 1.0 | Schedule baseline v1.0 added; MVP milestone moved to week 10; reserve of 5 days before the pilot |
| 2026-12-22 | 1.1 | Lab-05 Challenge added: schedule compression to day 60 (`compression.csv`), 10-run Monte-Carlo simulation (`monte-carlo.csv`), and sponsor decision memo (`memo.md`). |
