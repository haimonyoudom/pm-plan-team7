# Governance · Realtime Quiz hybrid life cycle

## Stage gates

### G1 · Plan approved · end of week 3 (2026-10-19)
- [ ] Scope statement and level-2 WBS covering all eight Must features baselined with zero unassigned work packages (evidence: `lab01/project-charter.md` and `lab02/moscow.md`)
- [ ] Schedule baseline established for 14 weeks with 4 delivery sprints and milestones aligned with charter constraints (evidence: `lab03/life-cycle.mmd`)
- [ ] Feature effort reconciled with team capacity (504 h feature estimate mapped to 490 h charter allocation) with Must features at 59.5% <= 60% limit (evidence: `lab02/moscow.md` §Totals)
- [ ] Financial budget confirmed with total cash commitments <= $200 cash cap and hosting reserve verified >= 14% (evidence: `lab01/business-case.csv`)
- [ ] Initial risk register baselined with all 10 identified risks assigned to named owners and concrete mitigation actions documented (evidence: `lab02/constraints-assumptions-log.md`)
Inputs: charter, scope statement, WBS, milestone schedule, budget in hours, risk register
Decision maker: Head of IT (sponsor) with supervising lecturer (PM) · Outcomes: continue / continue with changes / stop / repeat

### G2 · MVP checkpoint · end of week 7 (2026-11-16)
- [ ] Live demonstration successfully demonstrates all eight Must features running end-to-end on target environment (evidence: sprint 2 review demonstration and test record)
- [ ] Automated CI test suite passes with zero failing tests and line coverage >= 80% on core service and WebSocket modules (evidence: JaCoCo report in CI pipeline)
- [ ] Zero open Sev-1 (blocking) defects and at most two open Sev-2 (major) defects (evidence: GitHub issue backlog export)
- [ ] Actual cumulative effort across Sprints 1–2 is within +10% of planned 210 person-hours (evidence: consolidated team timesheet report)
- [ ] Cash expenditure to date is <= $50 and remaining forecast confirms delivery within the $200 cash cap (evidence: expense receipts log)
Inputs: sprint 2 review notes, working software build, CI test/coverage report, defect register, timesheets
Decision maker: Head of IT (sponsor) with supervising lecturer (PM) · Outcomes: continue / continue with changes / stop / repeat

### G3 · Release candidate · end of week 11 (2026-12-14)
- [ ] All Must and at least 80 % of Should items meet the DoD (evidence: backlog export)
- [ ] Line coverage >= 80 % on service and realtime (evidence: JaCoCo report in CI)
- [ ] Load test with 100 simulated students, p95 broadcast < 500 ms (evidence: report)
- [ ] Security checklist signed, no secret in the repository (evidence: checklist file)
- [ ] Hours used <= 90 % of 560 h (evidence: timesheet total)
Inputs: sprint 4 review notes, CI report, load test report, risk register
Decision maker: Head of IT (sponsor) with supervising lecturer (PM) · Outcomes: continue / continue with changes / stop / repeat

### G4 · Acceptance and closure · week 14 (2027-01-04)
- [ ] 50-student live pilot executed with 100% scheduled questions completed, zero server crashes, and p95 broadcast latency <= 500 ms (evidence: pilot server logs and analytics export)
- [ ] Formal pilot user satisfaction survey completed with >= 80% positive rating from participating students and instructors (evidence: survey results report)
- [ ] Operations handover package completed: tagged repository `v1.0.0-pilot`, operational runbook verified, and VPS credentials securely transferred to IT Operations (evidence: signed handover certificate)
- [ ] Team lessons learned retrospective conducted and project closure report delivered with financial reconciliation showing total cash <= $200 (evidence: lessons learned report and budget ledger)
- [ ] Data protection sign-off completed: pilot student session data sanitized or archived per university retention policy (evidence: signed DPO confirmation)
Inputs: pilot execution logs, pilot evaluation report, operational runbook, handover sign-off sheet, final expenditure ledger, lessons learned report
Decision maker: Head of IT (sponsor) with supervising lecturer (PM) · Outcomes: continue / continue with changes / stop / repeat

## Tolerances (manage by exception)

| Tolerance | Stage 1 (W1-3) | Stage 2 (W4-7) | Stage 3 (W8-11) | Stage 4 (W12-14) |
|---|---|---|---|---|
| Time | +0 days (gate date 2026-10-19 fixed) | +3 working days | +2 working days | +0 days (immovable pilot date 2027-01-04) |
| Cost (hours) | +10 % | +10 % | +5 % | 0 % (no overtime in the pilot week) |
| Scope | 0 % change to 8 Must features; Should/Could open | 0 % Must features dropped; Should/Could reordered | 0 % Must features dropped; <= 20 % Should deferred if needed | No scope changes; defect resolution and hardening only |
| Quality | 100 % baseline documentation approved | CI coverage >= 80 %; 0 Sev-1 / <= 2 Sev-2 defects | CI coverage >= 80 %; p95 < 500 ms; 0 Sev-1 / <= 1 Sev-2 defect | 0 open Sev-1/2 defects; p95 < 500 ms; timer drift < 200 ms |
| Risk | 0 unassigned risks; max residual severity <= 12 | WebSocket/timing risks prototyped; fallback documented | 100-student load test verified; DPO approval confirmed | Zero critical/high open risks; verified rollback plan |

Escalation: developers -> scrum master -> PM -> sponsor

Exception report when: Any forecast or actual metric breaches a stage tolerance threshold (e.g., effort variance > allowable %, schedule delay threatening a gate milestone, any Sev-1 defect remaining open > 48 hours, or any risk threatening pilot cancellation).

## Reporting

### Weekly highlight report
- **Timing:** Every Monday at 17:00
- **Length:** Maximum 1 page (A4) / under 300 words
- **Headings:**
  1. **Done:** Deliverables, user stories, and technical spikes completed during the preceding week.
  2. **Next:** Planned objectives, scheduled sprint events, and upcoming milestones for the next week.
  3. **Risks & Issues:** Top 3 project risks, changes in probability/impact, and newly identified blockers with proposed mitigations.
  4. **Tolerance status:** RAG (Red/Amber/Green) traffic light indicators for Time, Cost, Scope, Quality, and Risk.

### Sprint review as a checkpoint for the PM
Held bi-weekly on Monday at 14:00 at the conclusion of each sprint. The PM attends the sprint review as a formal governance checkpoint to:
1. Inspect the live working software increment demonstrated by the developers.
2. Track actual velocity and sprint progress against the baselined Must features and release burn-up.
3. Verify CI automated test results, line coverage (>= 80%), and defect counts against stage gate criteria.
4. Review student timesheets and forecast remaining capacity against the 490 h effort cap.
5. Authorize team progression into the subsequent sprint or trigger exception escalation if tolerances are threatened.

### Three-line exception report template
- **Deviation:** [Specific baseline or tolerance threshold breached, root cause, and projected impact on project milestone, quality, or budget]
- **Options:** [Option A (e.g. descope specific Should feature), Option B (e.g. allocate contingency effort reserve), Option C (e.g. request sponsor schedule adjustment)]
- **Recommendation:** [Recommended option with cost, schedule, and quality trade-off rationale, specifying the required sponsor decision]

## Closure criteria

| Area | Criterion | Verified by | Owner |
|---|---|---|---|
| Acceptance | 50-student live pilot executed with p95 broadcast latency < 500 ms, 0 unresolved Sev-1/Sev-2 defects, and sponsor signs formal acceptance sheet | Sponsor (Head of IT) with Supervising Lecturer (PM) | Student A (Product Owner / Team Lead) |
| Hand-over | Git repository handed over at tag `v1.0.0-pilot`, VPS credentials transferred to IT Operations, and operational runbook (deployment, restart, monitoring, backup/restore) verified | IT Operations / VPS Administrator (S06) and Sponsor | Student D (QA/DevOps Engineer) |
| Lessons learned | Findings and process improvements synthesized from all 4 sprint retrospectives, and final closure workshop conducted with retrospective report published | Supervising Lecturer (PM) and Capstone Owner (S08) | Student B (Scrum Master) |
| Administrative closure | All issue tracker tickets and PRs closed, cash expenditures finalized with receipts under $200 cap, timesheets audited against 490 h budget, and formal closure sign-off archived | Supervising Lecturer (PM) and Faculty Administrator | Supervising Lecturer (PM) |

