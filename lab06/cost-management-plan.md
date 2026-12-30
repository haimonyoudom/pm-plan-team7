# Cost management plan · Realtime Quiz

## 1. Cost categories and rates

| Resource | Kind | Rate | Unit | Basis | Source |
|---|---|---:|---|---|---|
| Student developer | Labour | 5 | USD per hour | notional internal rate | course convention 2026-09 |
| Lecturer (PM) | Labour | 20 | USD per hour | 2 h/week × 14 weeks | course convention 2026-09 |
| Linode Shared 4 GB VPS | Cash | 25 | USD per month | 4 monthly bills | linode.com pricing 2026-09-26 (course-provided reference) |
| Domain gicitc.com | Cash | 15 | USD per year | one annual renewal | registrar invoice 2025-10 (course-provided reference) |
| Paid tools (icon set + load test credit) | Cash | 45 | USD one-off | sponsor approved | quote 2026-09-20 (course-provided reference) |
| TLS certificate (Let's Encrypt) | Cash | 0 | USD per year | free certificate | Let's Encrypt; course instruction 2026-12-29 |
| Backups | Cash | 0 | USD | declined; no purchase | project decision; course instruction 2026-12-29 |

### Cost type matrix

| | Fixed | Variable |
|---|---|---|
| **Direct** | Domain gicitc.com: $15/year; paid tools: $45 one-off; TLS certificate: $0 | Student development: $5/hour × actual effort; lecturer supervision: $20/hour × 28 hours; VPS: $25/month × 4 months = $100 |
| **Indirect** | Institute lab room: $0 incremental (existing facility); GitHub organisation: $0 (existing/free organisation); team laptops: excluded | Campus Wi-Fi: $0 incremental (existing service); campus electricity: excluded/not separately metered; shared CI minutes: $0 within the available free allowance |

- **Sunk cost by the end of project week 7 (2026-11-15): approximately $2,610.** This uses the 512 person-hours from activities A01–A09 whose baseline finish dates are on or before 2026-11-15 (512 × $5 = $2,560), plus two VPS bills ($50). It is an estimate of completed work only; partial work, stand-ups, supervision and other cash timing are not included. These costs are already incurred and must not justify continuing a failing option; decide using remaining cost, benefits and risks. Note: Lab-05 places the MVP milestone M2 in week 10, not week 7, so this week-7 figure is an interim sunk-cost illustration, not the MVP checkpoint.
- **Opportunity cost:** 1,256 student activity hours + 28 hours of team stand-ups = 1,284 hours could instead be used on another course or product feature. At the notional $5/hour rate, the opportunity cost is **$6,420**; this is a planning value, not a cash payment.

## 2. Units and accuracy

- Currency: USD, rounded to whole dollars in reports; hours are shown to one decimal at most.
- Labour is calculated as person-hours × hourly rate. Cash costs are recorded in NonLabour.
- **ROM:** −50%/+100%; suitable for an early concept with little detail.
- **Budgetary:** −15%/+30%; suitable after scope and major estimates are understood.
- **Definitive:** −5%/+10%; suitable when activities, effort estimates and supplier prices are available.
- **Task 2 bottom-up estimate:** definitive (−5%/+10%) for this exercise because it uses the activity-level PERT effort values in Lab-05 and the dated course/vendor rate assumptions. The estimate remains notional because student rates are not actual payroll costs.
- **Task 1 rates and cost classification:** planning assumptions, not a forecast; cash amounts use the dated values supplied by the lab.
- **Task 2 estimate and roll-up:** definitive (−5%/+10%) within the exercise assumptions. The estimate does not include unpriced indirect costs.

### Assumptions and exclusions

- The four students share one notional internal rate of $5 per person-hour. The Lab-05 `effort_h` column is used as person-hours; its total is 1,256 hours across the 22 activities.
- Lecturer supervision is added separately at 2 hours/week × 14 weeks = 28 hours.
- Weekly student stand-ups are added separately at 0.5 hour × 4 students × 14 weeks = 28 person-hours.
- VPS is budgeted for four monthly bills (4 × $25 = $100); the domain is one $15 annual renewal; paid tools are a one-off $45.
- Laptops are excluded because students use existing personal equipment and no project purchase is planned.
- Indirect lab-room, Wi-Fi, electricity and GitHub organisation costs are excluded because the institute/team already provides them and no incremental project charge is supplied. Their $0 entries are assumptions, not proof that the services have no economic cost.
- The Lab-05 repository contains 22 activities, not the handout's approximate 30. The project-specific Lab-05 estimates are used rather than inventing missing activities. The Lab-05 `effort_h` total (1,256) is used instead of the generic reference total of 576 student hours because the two datasets do not match.
- No contingency or management reserve is included in Task 2; reserve treatment belongs to Task 3.

## 3. Estimating approach

- **Bottom-up estimating (primary method):** Every Lab-05 activity (`A01–A22`) is priced individually from its PERT `effort_h` (`lab05/estimates.csv`) multiplied by the dated labour rates in [`rates.csv`](rates.csv) (student \$5/h, lecturer \$20/h), plus separate lines for lecturer supervision (2 h/week × 14 weeks), weekly stand-ups (0.5 h × 4 students × 14 weeks), and dated cash costs (VPS, domain, paid tools).
- **Three-point / PERT inputs:** Activity effort derives from team three-point estimates `(O + 4M + P) / 6` in Lab-05 (`estimate.csv` preserves the exact Lab-05 `effort_h` total of **1,256 h**).
- **Parametric cross-check:** Total effort is sanity-checked against the 120-story-point MVP backlog (`lab03/sprint-1-backlog.csv` / `estimate-summary.md`).
- **Accuracy classes:**
  - ROM: **−50% / +100%** (initial concept / Lab-01 charter).
  - Budgetary: **−15% / +30%** (after scope and WBS are agreed).
  - Definitive: **−5% / +10%** (this Lab-06 bottom-up estimate, using activity-level effort and dated vendor prices).

## 4. Baseline and reserves

| Line item | Amount (USD) | Owner | Release mechanism |
|---|---:|---|---|
| Task 2 bottom-up estimate (**BAC**) | **7,140** | Project Manager (PM) | Authorised by approved WBS and Lab-05 baseline |
| Contingency reserve (EMV of R1–R5) | **250** | Project Manager (PM) | Released through the change log when an identified risk (R1–R5) occurs |
| **Cost baseline** | **7,390** | Project Manager (PM) | Performance measurement baseline for EVM |
| Management reserve (`10%` of cost baseline, rounded) | **739** | Project Sponsor | Formal change request approved by the sponsor for unforeseen work |
| **Total project budget** | **8,129** | Project Sponsor | Funded across three milestone tranches |

**Milestone funding tranches:**
- **Tranche 1 (Week 0, kick-off):** **\$1,500** (18.5%)
- **Tranche 2 (End of Week 2, M1 Plan approved):** **\$4,000** (49.2%; cumulative **\$5,500**)
- **Tranche 3 (End of Week 10, M2 MVP demo):** **\$2,629** (32.3%; cumulative **\$8,129**)

## 5. Measurement and reporting

- **Earned Value (EV) rules by WBS element:**
  - Fixed-effort / short packages (e.g., WBS 1 PM, WBS 2 Setup & CI, WBS 11 Non-labour): **0/100** or **apportioned / time-phased** as billed (VPS, domain, tools).
  - Build packages spanning multiple weeks (WBS 3 Accounts, WBS 4 Quiz authoring, WBS 5 Live session core): **50/50 rule** (50% earned at start, 50% earned upon passing acceptance tests).
  - Test-suite-driven packages (WBS 6 Scoring & leaderboard, WBS 7 Analytics & export, WBS 8–10 Hardening/Deploy/Pilot): **weighted milestones** (credit earned only when documented test suites / deliverables pass).
  - EV is **never** computed from hours spent (`AC`).
- **Reporting cadence:** Weekly EVM status update every **Friday** (cumulative `PV`, `EV`, `AC`, `SV`, `CV`, `SPI`, `CPI`, `EAC`, `ETC`, `TCPI`) with formal written status reports at **Week 4** and **Week 8** (plus exception reports if thresholds breach).
- **Control thresholds:**
  - **Green:** `SPI` and `CPI ≥ 0.95`
  - **Amber:** `0.85 ≤ SPI or CPI < 0.95` (PM reviews root cause with the team within 1 week)
  - **Red:** `SPI or CPI < 0.85`, or `TCPI > CPI + 0.10`, or `EAC > Cost baseline (\$7,390)` (escalate immediately to the CCB / Sponsor)
- **Recipients:** Project team (S1–S4), Lecturer (PM), and Head of the IT Department (Sponsor).

## 6. Change control

- **PM authority:** The Project Manager may approve drawdowns up to **\$100** per event from the **contingency reserve** for identified risks (`R1–R5`), recording each drawdown in the change log.
- **CCB authority (Sponsor + PM):** Any single change above **\$100**, any **management reserve** request, or any change that modifies the **cost baseline (\$7,390)**, **MVP scope**, or **Week-14 pilot date** must be submitted as a formal Change Request (e.g., `CR-09.md`) to the Change Control Board (Head of IT Department + Lecturer PM).
- **Required documentation:** Every change request must state (1) current vs. proposed baseline, (2) quantified cost, schedule, and scope impacts with estimate basis, (3) funding source, (4) decision needed date, and (5) a matching entry in the change log upon approval or rejection.
