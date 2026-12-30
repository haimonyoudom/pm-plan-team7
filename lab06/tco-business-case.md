# Business case · build Realtime Quiz or subscribe to a SaaS quiz tool

All figures below use our repository's Task 2 bottom-up build estimate (**\$7,140**, which already includes 4 months of VPS hosting, the Year 1 domain renewal, and \$45 of paid tools) and the dated assumptions in [`rates.csv`](rates.csv) and [`cost-management-plan.md`](cost-management-plan.md). Discount rate: **10% per year**; horizon: **3 years**.

> **Reference reconciliation:** With the handout's smaller \$3,600 reference build, Option A totals \$5,430 vs. Option B \$6,520 (`ROI = +20.1%`, `payback ≈ 26 months`, `NPV(10%) = +\$673`). Using our repository's larger 1,256-hour Lab-05 estimate (\$7,140 build) flips the 3-year financial result below because the upfront build cost is nearly double.

## 1. Total cost of ownership, 3 years

| Option A: build and self-host | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Development (Task 2 estimate, incl. 4 mo VPS, Y1 domain & tools) | 7,140 | 0 | 0 | 7,140 |
| Hosting (8 mo × \$25 in Y1; 12 mo × \$25 in Y2–Y3) and domain (\$15 from Y2) | 200 | 315 | 315 | 830 |
| Maintenance (40 h, 80 h, 80 h × \$5/h) | 200 | 400 | 400 | 1,000 |
| **Total A** | **7,540** | **715** | **715** | **8,970** |

| Option B: SaaS, 10 seats | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Subscription (10 seats × \$17/mo × 12 mo) | 2,040 | 2,040 | 2,040 | 6,120 |
| Onboarding & training (20 lecturer h × \$20/h) | 400 | 0 | 0 | 400 |
| **Total B** | **2,440** | **2,040** | **2,040** | **6,520** |

## 2. Cumulative cost and chart

| Cumulative TCO (USD) | End of Year 1 | End of Year 2 | End of Year 3 |
|---|---:|---:|---:|
| Option A: build and self-host | 7,540 | 8,255 | 8,970 |
| Option B: SaaS (10 seats × \$17) | 2,440 | 4,480 | 6,520 |
| Difference (B − A) | −5,100 | −3,775 | −2,450 |

```mermaid
xychart-beta
  title "Cumulative 3-year TCO (USD)"
  x-axis ["Year 1", "Year 2", "Year 3"]
  y-axis "USD" 0 --> 10000
  bar [7540, 8255, 8970]
  line [2440, 4480, 6520]
```

*(Bars = Option A build and self-host; line = Option B SaaS.)* The lines **do not cross within the 3-year horizon**: Option A starts \$5,100 higher at Year 1 and still sits **\$2,450** above Option B at the end of Year 3 (at the \$1,325/year operating savings rate, cumulative A would only drop below cumulative B around **month 58 / Year 5**).

## 3. ROI, payback, NPV (show every step)

1. **ROI of building (3-year horizon):**
   $$\text{ROI} = \frac{\text{SaaS cost avoided} - \text{TCO}_A}{\text{TCO}_A} = \frac{6{,}520 - 8{,}970}{8{,}970} = \frac{-2{,}450}{8{,}970} = \mathbf{-27.3\%}$$

2. **Payback period (months):**
   - End of Year 1: Cumulative A = \$7,540 vs. B = \$2,440 (A is \$5,100 behind).
   - End of Year 2: Cumulative A = \$8,255 vs. B = \$4,480 (A is \$3,775 behind; yearly gain = \$2,040 − \$715 = \$1,325 = \$110.42/mo).
   - End of Year 3: Cumulative A = \$8,970 vs. B = \$6,520 (A is still \$2,450 behind).
   - **Result:** **Never within 3 years (> 36 months).** Extending at \$1,325/year gives break-even at $36 + (2{,}450 / 1{,}325) \times 12 \approx \mathbf{58\text{ months}}$.

3. **Net Present Value (NPV at 10% discount rate of yearly net cash flows `B − A`):**
   - Year 1 net cash flow: `2,440 − 7,540 = −5,100` → present value $= -5{,}100 / 1.10^1 = -4{,}636.36$
   - Year 2 net cash flow: `2,040 − 715 = +1,325` → present value $= +1{,}325 / 1.10^2 = +1{,}095.04$
   - Year 3 net cash flow: `2,040 − 715 = +1,325` → present value $= +1{,}325 / 1.10^3 = +995.49$
   - $$\text{NPV}(10\%) = -4{,}636 + 1{,}095 + 995 = \mathbf{-\$2{,}546}$$

## 4. Sensitivity (seat price \$12 / \$25, seats 5)

Option A's 3-year TCO stays **\$8,970** across all cases; Option B includes \$400 Year-1 onboarding.

| Case | Seats | Seat price/mo | Option B Y1 / Y2 / Y3 | Total B (3 yr) | ROI of A | Payback | NPV (10%) |
|---|---:|---:|---|---:|---:|---|---:|
| Base | 10 | \$17 | 2,440 / 2,040 / 2,040 | 6,520 | **−27.3%** | Never (> 36 mo; ~58 mo) | −\$2,546 |
| Low price | 10 | \$12 | 1,840 / 1,440 / 1,440 | 4,720 | **−47.4%** | Never (> 36 mo; ~106 mo) | −\$4,038 |
| **High price** | **10** | **\$25** | **3,400 / 3,000 / 3,000** | **9,400** | **+4.8%** | **33.7 mo (Y3)** | **−\$158** |
| Fewer seats | 5 | \$17 | 1,420 / 1,020 / 1,020 | 3,460 | **−61.4%** | Never (> 36 mo; ~253 mo) | −\$5,082 |

**Deciding input:** **Annual subscription spend — specifically the combination of instructor seat count and seat price** — decides the business case. At 10 seats × \$17/mo (or fewer seats / lower price), building never pays back within 3 years. Only when seat price reaches **\$25/mo for 10 seats** (\$3,000/year recurring) does Option A turn ROI-positive (**+4.8%**, payback **33.7 months**), though still slightly negative on NPV (−\$158).

## 5. Non-financial benefits and drawbacks

| Criterion | Option A: build and self-host | Option B: SaaS |
|---|---|---|
| **Data ownership & privacy** | Full ownership inside the department VPS (`gicitc.com`); no third-party data processing risk. | Student quiz responses and emails stored on an external vendor's cloud. |
| **Export formats & integration** | Custom CSV/JSON exports tailored to ITC grading workflows and LMS. | Vendor-fixed exports; may lock historical question banks in proprietary formats. |
| **Seat limits & scaling** | Unlimited instructors and courses at fixed \$25/mo VPS cost. | Per-seat pricing penalises department growth beyond 10 instructors. |
| **Maintainer after graduation** | **High risk:** requires recruiting and onboarding new student assistants every year for Spring Boot 4 / Security 7 upkeep. | **Low risk:** vendor handles patching, uptime, TLS, and upgrades automatically. |
| **Learning outcome** | **Strong:** directly delivers capstone software-engineering experience (WebSockets, security, CI/CD, ops). | None — students only configure an off-the-shelf tool. |

## 6. Recommendation to the sponsor

Based purely on **3-year cash-equivalent TCO** using our 1,256-hour build estimate (**\$8,970** vs. **\$6,520**), **Option B (SaaS) is \$2,450 cheaper over three years (`ROI = −27.3%`, `NPV = −\$2,546`)**, so if the department plans fewer than 10 seats or expects a seat price at or below \$17/mo with no long-term maintainer, **SaaS is the financially safer choice**. However, because student developer hours (\$5/h notional) are **not real cash outflow** (real 3-year cash cost of Option A is only **\$990** for VPS, domain, and tools vs. **\$6,120** cash for SaaS) and because Realtime Quiz delivers **unlimited seats, full data ownership, and core capstone learning outcomes**, **we recommend continuing Option A (build and self-host)** *provided* the department commits to (1) **limiting Year-1 scope** to the MVP to control effort and (2) **assigning a documented handover / junior-maintainer plan** before graduation.
