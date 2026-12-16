# Schedule management plan · Realtime Quiz · v1.0

## 1. Scheduling method (CPM plus sprints)

- **Predictive layer:** the Critical Path Method on the 22-activity network ([activity-list.csv](activity-list.csv), [cpm-table.csv](cpm-table.csv)), levelled and compressed into baseline v1.0 ([levelling-notes.md](levelling-notes.md)). It fixes the milestones M1–M4 and the reserve.
- **Adaptive layer:** five 2-week build sprints, Sprint 1–5 in weeks 3–12 ([sprint-plan.md](sprint-plan.md)). Each sprint takes the activities whose ES has been reached. Progress is measured in story points on a release burnup ([burnup.md](burnup.md)).
- The two views are reconciled at every sprint review. A sprint result that moves a critical activity is translated into days on the CPM network.

## 2. Tool and file

| Purpose | Tool | File |
|---|---|---|
| Network, Gantt, baseline columns | ProjectLibre (Mermaid `gantt` fallback where ProjectLibre is not installed) | [gantt.md](gantt.md) |
| Schedule baseline (the ruler) | CSV under Git | [baseline.csv](baseline.csv), baseline v1.0 |
| Estimates and PERT | CSV / spreadsheet | [estimates.csv](estimates.csv) |
| Release progress | Mermaid `xychart-beta` | [burnup.md](burnup.md) |
| Status and variance | Markdown | [variance-report.md](variance-report.md) |

## 3. Units and calendar

- **Unit:** working days (1 d = 8 h of calendar time per activity; student effort is limited by the capacity in §4). Durations are whole days. Story points are used only inside sprints.
- **Week 1:** Mon **28 Sep 2026**. Working week Mon–Fri. Week 14 = 28 Dec 2026 – 1 Jan 2027.
- **Holidays (non-working):** 12 Oct (Pchum Ben), 15 Oct (King Father Commemoration), 29 Oct (Coronation Day), 9 Nov (Independence Day), 23–25 Nov (Water Festival), 29 Dec (Peace Day). 1 Jan 2027 (New Year) is treated as a non-working deadline day.

## 4. Estimating approach (three-point, who estimates)

- **Durations:** three-point PERT. E = (O + 4M + P) / 6, σ = (P − O) / 6. Values are rounded up to whole days for scheduling ([estimates.csv](estimates.csv)).
- **Who estimates:** the activity owner (S1–S4 or PM) gives O, M and P. A second team member reviews them, and the PM checks them against the activity's acceptance note. Estimates are never changed silently. A changed estimate after the baseline goes through §8.
- **Story points:** planning poker by the whole team at sprint planning. Capacity is 4 students × 10 days × 4 h × 75 % focus ÷ 5 h per point = 24 points per sprint, reduced in sprints with holidays.

## 5. Reserve policy

- **Size:** a visible **5-working-day schedule reserve** (`RES`, A20 → A22 with FS+5) in week 13, before the pilot. It was sized from the PERT spread of the critical path. σ(path) = 3.05 d, and 1.64 σ ≈ 5.0 d gives about a **95 %** chance that the pilot still finishes in week 14 (see [critical-path.md](critical-path.md) §3).
- **Owner:** the **PM** owns the reserve. The PM may release up to 5 d to absorb critical-path slips and records each release in the variance report. The team cannot spend it.
- **Beyond the reserve:** any forecast that needs more than the remaining reserve, or that moves M4, is a sponsor decision.

## 6. Control thresholds

| Variance | Action | Who / by when |
|---|---|---|
| Non-critical activity late but still inside its float | Note it in the weekly status | PM |
| Critical-path variance of **1–2 d** | Recovery inside the team (re-order backlog, pair) and log it | Scrum Master / PM, same week |
| Critical-path variance of **more than 2 d**, or reserve left **≤ 2 d** | **Escalate to the sponsor** with an exception report and the four re-planning options | PM → sponsor **within one week** |
| Any milestone M2–M4 forecast to move to another week | Sponsor decision; change request if the baseline must move | Sponsor, at the next gate or sooner |
| Velocity below 20 for two sprints in a row | Descope Could stories at the next sprint review | Product owner |

These thresholds match the stage tolerances in [governance.md](../lab03/governance.md) (Stage 3: +2 working days).

## 7. Reporting cadence

- **Weekly status:** every Friday is the **status date** (data as of end of day Friday). The report goes to the sponsor as the Monday 17:00 highlight report. Content: actual/forecast finish and variance per active or late activity, critical-path forecast, reserve used and left, P(pilot by week 14).
- **Every sprint review (bi-weekly):** burnup update (scope, done, velocity, forecast) and descoping decision if needed.
- **At gates (M1, M2, M3, M4):** full variance report against [baseline.csv](baseline.csv).

## 8. Rule for changing the baseline

- [baseline.csv](baseline.csv) is **never edited** to make a slip disappear. Actuals and forecasts go into the variance report; the baseline stays as the ruler for Lab-06.
- A new baseline (v1.1, v2.0, …) is created **only** through a change request in Lab-04's **integrated change control**: CR raised → impact on time, cost and scope analysed → sponsor approval → baseline version bumped and tagged in Git → README change log updated.
- Using the reserve, re-ordering the sprint backlog, or fast-tracking without moving a milestone does **not** change the baseline.
