# Lab-06 · Cost management

## Deliverables
- `rates.csv` — labour and cash resource rates, units, basis and dated sources.
- `cost-management-plan.md` — cost classification matrix, sunk/opportunity cost, accuracy and exclusions.
- `estimate.csv` — activity-level estimate with values and total formulas.
- `estimate.xlsx` — formula-preserving workbook with `estimate`, `rollup`, `cost-baseline`, `reserves`, `ev-detail`, and `evm` sheets.
- `estimate-summary.md` — WBS roll-up, grand total, parametric cross-check and basis of estimate.
- `cost-baseline.csv` — time-phased W1–W14 cost baseline with Check, Weekly PV, and Cumulative PV formulas.
- `baseline.md` — EMV reserves table, cost totals and governance, milestone funding tranches, and Mermaid S-curve.
- `s-curve.png` — rendered cost baseline S-curve (Cumulative PV vs. cost baseline).
- `evm.csv` — Weeks 1–8 Earned Value metrics with formula columns (`SV`, `CV`, `SPI`, `CPI`, `EAC`, `ETC`, `TCPI`).
- `evm-status.md` — Week 4 and Week 8 EVM status reports, two-paragraph interpretations, WBS budget reconciliation, and SPI/CPI Mermaid trend chart.
- `tco-business-case.md` — 3-year TCO build vs. SaaS tables, cumulative Mermaid chart, ROI/payback/NPV (10%), sensitivity check, non-financial factors, and recommendation.
- `recovery-options.md` — Challenge: Week-9 EVM status (CPI 0.80), three costed recovery options (A/B/C), comparison table, and recommendation.
- `CR-09.md` — Challenge: formal Change Request CR-09 for revised baseline within the approved \$8,129 budget.
- `sponsor-briefing.md` — Challenge: one-page executive briefing with four headline numbers, PV/EV/AC Mermaid chart, recommendation, and decision date.

**Budget:** **\$8,129** total project budget (estimate **\$7,140** + contingency **\$250** = **\$7,390** cost baseline + management reserve **\$739**), **definitive (−5% / +10%)** accuracy class under the dated exercise rates, compared to the Lab-01 charter's notional early-concept ROM budget (**−50% / +100%**).

## Inputs reused
- `lab05/activity-list.csv` — 22 activity names and work-package codes.
- `lab05/estimates.csv` — PERT expected effort (`effort_h`) and people assumptions.
- `lab05/baseline.csv` — activity start/finish dates used to derive project weeks.
- `lab03/sprint-1-backlog.csv` — story-point total for the parametric check.
- Lab handout dated 2026-12-29 — rates, cash cost assumptions and accuracy classes.

## Change log
| Date | Version | Change |
|---|---|---|
| 2026-12-29 | 0.1 | Completed Task 1 rates and cost-management plan; completed Task 2 bottom-up estimate, workbook and summary. |
| 2026-12-29 | 0.2 | Completed Task 3 time-phased cost baseline, EMV reserves, funding tranches, and S-curve (`s-curve.png`). |
| 2026-12-29 | 0.3 | Completed Task 4 Earned Value analysis (`ev-detail` and `evm` sheets, `evm.csv`, and `evm-status.md`). |
| 2026-12-30 | 1.0 | Completed Task 5: 3-year TCO/ROI/NPV business case (`tco-business-case.md`), Sections 3–6 of `cost-management-plan.md`, and updated `lab06/README.md` with project budget & accuracy class. |
| 2026-12-30 | 1.1 | Completed Lab-06 Challenge: Week-9 row in `evm.csv`, `recovery-options.md`, `CR-09.md`, and one-page `sponsor-briefing.md`. |

## Notes and differences from the generic reference
The repository has 22 Lab-05 activities and 1,256 person-hours in `effort_h`, not the handout's approximate 30 activities and 576 student hours. The estimate preserves the repository's source data. Lab-04's WBS file is absent, so the supplied 10-element reference WBS was used to map the activity work packages.
