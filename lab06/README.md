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

## Notes and differences from the generic reference
The repository has 22 Lab-05 activities and 1,256 person-hours in `effort_h`, not the handout's approximate 30 activities and 576 student hours. The estimate preserves the repository's source data. Lab-04's WBS file is absent, so the supplied 10-element reference WBS was used to map the activity work packages.
