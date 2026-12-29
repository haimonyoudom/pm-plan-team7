# Bottom-up cost estimate · Realtime Quiz

## Source and method

The estimate uses all **22 activities** in `lab05/activity-list.csv` and the corresponding `effort_h` values in `lab05/estimates.csv`. The source `effort_h` is the PERT expected duration multiplied by the number of people and 8 hours/day; it is treated as person-hours and copied without re-estimating. Weeks are derived from the start/finish dates in `lab05/baseline.csv`, using 2026-09-28 as the start of project week 1. Activity work packages are mapped to the closest Lab-04 level-1 WBS element; the original Lab-04 WBS file is not present in this repository, so the supplied 10-element reference WBS is used.

The handout's generic example refers to approximately 30 activities and 576 student hours. This repository's Lab-05 data instead contains 22 activities and **1256.0 activity person-hours**. The project-specific data is retained rather than adding invented activities or changing estimates.

## WBS roll-up

| WBS | Element | Hours | Cost USD | Share |
|---:|---|---:|---:|---:|
| 1 | Project management | 248.0 | 1660 | 23.2% |
| 2 | Setup and CI | 72.0 | 360 | 5.0% |
| 3 | Accounts and security | 48.0 | 240 | 3.4% |
| 4 | Quiz authoring | 104.0 | 520 | 7.3% |
| 5 | Live session core | 304.0 | 1520 | 21.3% |
| 6 | Scoring and leaderboard | 48.0 | 240 | 3.4% |
| 7 | Analytics and export | 72.0 | 360 | 5.0% |
| 8 | Notifications, media and polish | 32.0 | 160 | 2.2% |
| 9 | Testing and hardening | 256.0 | 1280 | 17.9% |
| 10 | Documentation and pilot | 128.0 | 640 | 9.0% |
| 11 | Non-labour | 0.0 | 160 | 2.2% |
| | **Total** | **1312.0** | **7140** | **100.0%** |

## Grand total

- Activity labour: 1256.0 h × $5 = $6,280
- Weekly student stand-ups: 28.0 h × $5 = $140
- Lecturer supervision: 28.0 h × $20 = $560
- Non-labour cash: VPS $100 + domain $15 + paid tools $45 + TLS $0 + backups $0 = $160
- **Total estimated project cost: $7,140**
- **Total student person-hours including stand-ups: 1,284.0 h; lecturer hours: 28.0 h.** The WBS roll-up's 1,312.0 total hours includes both student and lecturer hours.

## Parametric cross-check

The Lab-03 Sprint 1 backlog contains 30 story points (3 + 3 + 5 + 3 + 5 + 8 + 3). Using the lab's parametric factor of 6 hours per point at $5/hour:

**30 points × 6 h/point × $5/h = $900 labour.**

This is a limited cross-check, not a full-project estimate: the CSV is explicitly the Sprint 1 backlog, while the bottom-up estimate covers the full Lab-05 schedule. Therefore the $900 figure is expected to be much lower and should not be treated as evidence that the full-project estimate is excessive. The lab handout says to use 120 points only if no story points exist; story points do exist in this repository.

## Basis of estimate

- **Scope:** 22 Lab-05 activities, weekly lecturer supervision, weekly student stand-ups, three priced cash items, and two zero-cost/declined items.
- **Labour rates:** student $5/person-hour and lecturer $20/hour, from `rates.csv`.
- **Cash assumptions:** VPS 4 × $25 = $100; domain $15; paid tools $45; TLS $0; backups declined ($0).
- **Formula:** Labour = Hours × Rate; Total = Labour + NonLabour. The workbook `estimate.xlsx` keeps formulas on the `estimate` sheet and `SUMIF` formulas on the `rollup` sheet. `estimate.csv` is the value-oriented export for review.
- **Accuracy class:** definitive (−5%/+10%) for the exercise because activity-level PERT estimates and stated rates/prices are available. The result is still a notional planning estimate, not an audited cash forecast.
- **Exclusions:** laptops and unpriced indirect costs (lab room, Wi-Fi, electricity and GitHub organisation); no contingency reserve is included here.
