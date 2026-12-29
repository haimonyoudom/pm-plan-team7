# Cost baseline and reserves · Realtime Quiz

## 1. Contingency reserve (EMV risk table)

The contingency reserve is sized using Expected Monetary Value ($\text{EMV} = P \times \text{Impact}$) for the five project risks, using the labour and cash rates in [`rates.csv`](rates.csv) (student \$5/h, lecturer \$20/h, VPS upgrade \$25/month). Formulas are maintained on the `reserves` sheet of [`estimate.xlsx`](estimate.xlsx).

| ID | Risk | Probability ($P$) | Cost impact if it happens | Impact (USD) | EMV (USD) |
|---|---|---:|---|---:|---:|
| R1 | Spring Boot 4 and Security 7 are newer than most tutorials: time lost to outdated examples | 50% (0.50) | 40 student hours (`=40*5`) | 200 | 100 |
| R2 | WebSocket blocked by the campus proxy; SockJS fallback needs extra work and documentation | 30% (0.30) | 20 student hours (`=20*5`) | 100 | 30 |
| R3 | Load test with 100 simulated students fails; rework of the session registry | 40% (0.40) | 30 student hours (`=30*5`) | 150 | 60 |
| R4 | VPS must be resized to 8 GB for the pilot | 40% (0.40) | 2 months × 25 USD extra (`=2*25`) | 50 | 20 |
| R5 | A student leaves the team; the lecturer covers critical work | 20% (0.20) | 10 lecturer hours (`=10*20`) | 200 | 40 |
| | **Contingency reserve (sum of EMVs)** | | | | **250** |

## 2. Cost totals and reserve governance

| Line item | Formula | Amount (USD) | Owner | Release mechanism |
|---|---|---:|---|---|
| **Cost estimate** | Task 2 total (`estimate!I31`) | **7,140** | Project Manager (PM) | Authorised by approved WBS and schedule baseline (`cost-baseline.csv`) |
| Contingency reserve | `=SUM(E2:E6)` (sum of EMVs) | 250 | **Project Manager (PM)** | Released by the PM through the **change log** when an identified risk (R1–R5) materialises; tracked within the cost baseline |
| **Cost baseline** | `= Cost estimate + Contingency` | **7,390** | Project Manager (PM) | Performance measurement baseline for Earned Value Management (Task 4) |
| **Management reserve** | `= ROUND(Cost baseline × 10%, 0)` | **739** | **Project Sponsor** | Released by the sponsor **on formal request** (change request) for unforeseen ("unknown-unknown") work; updates the cost baseline upon approval |
| **Project budget** | `= Cost baseline + Management reserve` | **8,129** | Project Sponsor | Total authorised funding across the three milestone tranches below |

## 3. Funding tranches and cash-flow check

Three funding tranches are tied directly to Lab-05 milestones (`lab05/milestones.csv`) and sum exactly to the **\$8,129** project budget:

| Tranche | Milestone gate | Release timing | Tranche (USD) | Cumulative released (USD) | Share |
|---|---|---|---:|---:|---:|
| Tranche 1 | Kick-off (charter initiation) | Week 0 (before W1) | 1,500 | 1,500 | 18.5% |
| Tranche 2 | **M1** — Plan approved (sponsor signs charter & baseline v1.0) | End of Week 2 (before W3) | 4,000 | 5,500 | 49.2% |
| Tranche 3 | **M2** — MVP session runs end to end | End of Week 10 (before W11) | 2,629 | 8,129 | 32.3% |
| | **Total funding** | | **8,129** | **8,129** | **100.0%** |

> **Tranche timing rationale:** If Tranche 2 were delayed until M2 (Week 10), cumulative PV reaches \$5,115.00 by Week 10, which would exceed a \$1,500 kick-off tranche by Week 4 (\$1,918.33) and force releasing \$5,500 (67.7% of the budget) upfront before the plan is signed. Tying Tranche 2 to **M1 (Week 2)** keeps the initial kick-off release modest (\$1,500) while ensuring cumulative PV never exceeds released funding in any week.

### Week-by-week Planned Value vs. released funding

Values match the `Weekly PV` and `Cumulative PV` rows in [`cost-baseline.csv`](cost-baseline.csv) (activities spanning 3 weeks — A06, A10, A12 at \$280 each — are split \$93.33 / \$93.33 / \$93.34 so every row's `Check` is exactly 0).

| Week | Weekly PV (USD) | Cumulative PV (USD) | Released funding (USD) | Headroom (USD) | Cum PV ≤ Released? |
|---:|---:|---:|---:|---:|:---:|
| W1 | 650.00 | 650.00 | 1,500.00 | 850.00 | Yes |
| W2 | 510.00 | 1,160.00 | 1,500.00 | 340.00 | Yes |
| W3 | 275.00 | 1,435.00 | 5,500.00 | 4,065.00 | Yes |
| W4 | 483.33 | 1,918.33 | 5,500.00 | 3,581.67 | Yes |
| W5 | 508.33 | 2,426.66 | 5,500.00 | 3,073.34 | Yes |
| W6 | 636.67 | 3,063.33 | 5,500.00 | 2,436.67 | Yes |
| W7 | 243.33 | 3,306.66 | 5,500.00 | 2,193.34 | Yes |
| W8 | 716.67 | 4,023.33 | 5,500.00 | 1,476.67 | Yes |
| W9 | 388.33 | 4,411.66 | 5,500.00 | 1,088.34 | Yes |
| W10 | 703.34 | 5,115.00 | 5,500.00 | 385.00 | Yes |
| W11 | 690.00 | 5,805.00 | 8,129.00 | 2,324.00 | Yes |
| W12 | 730.00 | 6,535.00 | 8,129.00 | 1,594.00 | Yes |
| W13 | 75.00 | 6,610.00 | 8,129.00 | 1,519.00 | Yes |
| W14 | 530.00 | 7,140.00 | 8,129.00 | 989.00 | Yes |

At Week 14, cumulative PV equals the **\$7,140.00** Task 2 estimate total, leaving **\$989.00** of unreleased-against-PV headroom (exact sum of the \$250 contingency reserve and \$739 management reserve).

## 4. Cost baseline S-curve

The bars show Cumulative PV across Weeks 1–14 (ending at the \$7,140 estimate total) and the horizontal line shows the **\$7,390** cost baseline (estimate + \$250 contingency), making the \$250 contingency gap visible at Week 14. Rendered image: [`s-curve.png`](s-curve.png).

```mermaid
xychart-beta
    title "Cost baseline S-curve (cumulative PV, USD)"
    x-axis [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
    y-axis "USD" 0 --> 8000
    bar [650, 1160, 1435, 1918.33, 2426.66, 3063.33, 3306.66, 4023.33, 4411.66, 5115, 5805, 6535, 6610, 7140]
    line [7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390, 7390]
```
