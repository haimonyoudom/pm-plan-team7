# Earned Value Management Status Reports · Realtime Quiz

All EVM figures below use our Task 2 / Task 3 baseline (**BAC = \$7,140**, **Cost baseline = \$7,390**, **Project budget = \$8,129**) paired with the given weekly cumulative EV (`150 .. 2,000`) and AC (`150 .. 2,300`) series in [`evm.csv`](evm.csv) and the `ev-detail` / `evm` sheets of [`estimate.xlsx`](estimate.xlsx).

> **Reconciliation with our Task 2 WBS budgets (`ev-detail` sheet):** Applying the stated EV rules to our repository's WBS budgets (BAC = \$7,140) yields **EV = \$2,105** at Week 4 and **EV = \$3,710** at Week 8, with identical **AC = \$985** (Week 4) and **AC = \$2,300** (Week 8). The difference against the handout's summary totals (EV = \$885 / \$2,000) comes purely from the larger Lab-05 activity budgets in this repository — primarily WBS 1 Project Management (\$1,660 vs. \$700 reference, because A01 Charter \$160 and A02 WBS/Baseline \$800 sit in W1–W2), WBS 2 Setup & CI (\$360 vs. \$120), and WBS 5 Live session core (\$1,520 vs. \$600). Applying the exact same rules to the handout's \$3,600 reference budgets on `ev-detail` reproduces **EV = \$885 / \$1,980** (rounded to \$2,000 in the handout summary) and **AC = \$985 / \$2,300**. Because `evm.csv` pairs our \$7,140-scale PV with the given \$3,600-scale EV series, `CPI` (`EV / AC`) accurately reflects cost efficiency, while `SPI` (`EV / PV`) is additionally depressed by the baseline scale gap.

---

## Status Report 1 · Week 4 (Status date: 2026-10-25)

| Measure | Week 4 | Threshold | Status |
|---|---|---|---|
| BAC | 7,140 | — | — |
| PV · EV · AC | 1,918.33 · 885 · 985 | — | — |
| SV · CV | −1,033.33 · −100.00 | ≥ 0 | **red** |
| SPI · CPI | 0.46 · 0.90 | green ≥ 0.95 · amber 0.85–0.95 · red < 0.85 | **red · amber** |
| EAC (1 · 2 · 3) | 7,240 · 7,947 · 16,075 | ≤ 7,390 baseline | **red** |
| ETC (formula 2) · VAC | 6,962 · −807 | — | — |
| TCPI to BAC · to EAC | 1.02 · 0.90 | ≤ CPI + 0.10 (≤ 1.00) | **red · green** |

At Week 4, the project is **amber on cost** (CPI = 0.90, CV = −\$100: we earned \$0.90 of planned value for every \$1.00 spent) and **red on schedule** (SPI = 0.46, SV = −\$1,033.33, amplified by the scale difference between our \$7,140 PV baseline and the given \$3,600-scaled EV series). From the progress breakdown (`ev-detail`), the cost overrun is concentrated in three early build work packages: **WBS 2 Setup and CI** took 28 h (\$140 actual vs. \$120 reference budget), **WBS 3 Accounts and security** took 52 h (\$260 actual vs. \$240 budget), and **WBS 4 Quiz authoring** has already consumed 60 h (\$300 actual) while earning only 50% credit under the 50/50 rule (\$240 reference / \$260 our budget), signalling early friction with Spring Boot 4 and Security 7 (risk R1). Meanwhile, WBS 1 Project Management (8 h student + 8 h lecturer = \$200) and WBS 11 Non-labour (1 VPS bill + domain + tools = \$85) are tracking exactly on plan.

The three EAC formulas span **\$7,240** (formula 1: `AC + (BAC − EV)`, assuming past overruns are one-off), **\$7,947** (formula 2: `BAC / CPI`, assuming current 0.90 cost efficiency continues), and **\$16,075** (formula 3: `AC + (BAC − EV) / (CPI × SPI)`, which is heavily inflated here by the baseline-vs-EV scale gap in SPI). We believe **formula 2 (\$7,947, VAC = −\$807, ETC = \$6,962)** is the most realistic forecast because CPI has declined for three consecutive weeks (1.00 → 0.96 → 0.92 → 0.90), showing a persistent learning-curve trend rather than a one-time blip, and TCPI to BAC (1.02) already exceeds the `CPI + 0.10` (1.00) recoverability threshold. **Recommendation:** hold a technical review with the team and lecturer by **Week 5 (2026-10-30)** to resolve Spring Boot 4 / Security 7 blockers via pair programming, cap WBS 4 scope to core CRUD, and decide whether to authorise an initial \$100 drawdown from R1's contingency reserve through the change log.

---

## Status Report 2 · Week 8 (Status date: 2026-11-22)

| Measure | Week 8 | Threshold | Status |
|---|---|---|---|
| BAC | 7,140 | — | — |
| PV · EV · AC | 4,023.33 · 2,000 · 2,300 | — | — |
| SV · CV | −2,023.33 · −300.00 | ≥ 0 | **red** |
| SPI · CPI | 0.50 · 0.87 | green ≥ 0.95 · amber 0.85–0.95 · red < 0.85 | **red · amber** |
| EAC (1 · 2 · 3) | 7,440 · 8,211 · 14,191 | ≤ 7,390 baseline | **red** |
| ETC (formula 2) · VAC | 5,911 · −1,071 | — | — |
| TCPI to BAC · to EAC | 1.06 · 0.87 | ≤ CPI + 0.10 (≤ 0.97) | **red · green** |

At Week 8, cost efficiency has deteriorated further to **CPI = 0.87** (amber, CV = −\$300: \$0.87 earned per \$1.00 spent) while schedule performance remains **red** (SPI = 0.50, SV = −\$2,023.33). The primary variance driver is **WBS 5 Live session core**, which has already burned 96 student hours (\$480 actual) while only earning 50% under the 50/50 rule — confirming that risk **R1** (Spring Boot 4 and Security 7 learning curve) has materialised — compounded by **WBS 4 Quiz authoring** finishing at 110 h (\$550 actual vs. \$480 reference / \$520 our budget) and **WBS 6 Scoring and leaderboard** spending 50 h (\$250) to pass 3 of 4 test suites (75% complete). Only **WBS 7 Analytics and export** (22 h = \$110 for 2 of 4 milestones) is running under budget, while WBS 1 PM (\$400) and WBS 11 Non-labour (\$110 for 2 VPS bills, domain, and tools) remain on plan.

The forecast range at Week 8 is **\$7,440** (formula 1), **\$8,211** (formula 2), to **\$14,191** (formula 3) — every formula now exceeds the **\$7,390** cost baseline, and formula 2 exceeds the **\$8,129** total project budget. We believe **formula 2 (\$8,211, VAC = −\$1,071, ETC = \$5,911)** because CPI has fallen across six consecutive weeks (1.00 → 0.96 → 0.92 → 0.90 → 0.89 → 0.88 → 0.87 → 0.87), making a return to 1.00 efficiency (assumed by formula 1) unrealistic; TCPI to BAC (1.06) is well above `CPI + 0.10` (0.97), whereas TCPI to EAC₂ (0.87) is achievable at current efficiency. **Recommendation:** convene a Change Control Board (CCB) / sponsor decision by **Week 9 (2026-11-27)** to release **R1's contingency reserve** through the change log and descope non-critical features (PDF export milestone in WBS 7 and optional polish in WBS 8) so the team protects the **M2 MVP demo (Week 10)** and brings forecasted final cost back within the \$7,390 baseline.

---

## SPI and CPI Trend (Weeks 1 to 8)

Plotted directly from [`evm.csv`](evm.csv) (`SPI` = first line, `CPI` = second line):

```mermaid
xychart-beta
    title "SPI and CPI, weeks 1 to 8"
    x-axis [w1, w2, w3, w4, w5, w6, w7, w8]
    y-axis "index" 0 --> 1.1
    line [0.23, 0.33, 0.45, 0.46, 0.48, 0.48, 0.52, 0.50]
    line [1.00, 0.96, 0.92, 0.90, 0.89, 0.88, 0.87, 0.87]
```
