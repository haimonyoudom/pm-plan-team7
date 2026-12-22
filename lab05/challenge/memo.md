# Sponsor Decision Memo — Moving the Pilot to Week 12

**To:** Head of the IT Department (Project Sponsor)
**From:** Team 7 (Realtime Quiz Project)
**Date:** Mon 12 Oct 2026 (start of week 3)
**Subject:** Impact of moving the live pilot from week 14 (day 68/70) to week 12 (day 60, Fri 18 Dec 2026)

---

## Executive Recommendation

**We recommend Option 2 — run a reduced-scope open-day pilot with 20 students in week 12 (Fri 18 Dec 2026) using core quiz play only, and keep the full 50-student pilot in week 14.** Compressing the full-scope project to day 60 (Option 1) costs **980 USD** in extra effort (98 h at 10 USD/h), strips away the entire 5-day schedule reserve, introduces heavy rework risk from three fast-tracked links, and still carries only a **~31 %** PERT probability (and **0/10 runs, mean 65.4 d** in the triangular Monte-Carlo simulation) of finishing on time. **A sponsor decision is needed by Fri 16 Oct 2026** so we can freeze the week-3 sprint scope and onboarding plan before `A04` (schema) finishes.

---

## 1. Step-by-Step Schedule Compression (Baseline → Day 60)

Our Task 3 CPM baseline (`lab05/cpm-table.csv`) finishes in **77 working days** (**72 d** active work + **5 d** `FS+5` pre-pilot reserve). Reaching **day 60** requires **17 days saved** across reserve removal, fast-tracking, and crashing, following the crash slopes in [compression.csv](compression.csv). The full forward pass was re-run after every step:

| Step | Technique | Activity / Link | Saved (d) | Extra h | Cost (USD) | New Dur (d) | Critical Path After (`TF = 0`) |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 0 | Baseline | — | — | 0 | $0 | **77** | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A12-A16-A17-{A18\|A19}-A20-(FF0 A21)-(FS+5)-A22` |
| 1 | Remove reserve | `A20/A21 → A22` (`FS+5 → FS+0`) | 5 | 0 | $0 | **72** | Unchanged (no buffer left before pilot) |
| 2 | Fast-track | `A12 → A16` (`FS+0 → FS-3`) | 2 | 0 | $0 | **70** | Shifts to `A14-A15`: `…-A10-A14-A15-(FS-2)-A16-A17-{A18\|A19}-A20-A22` |
| 3 | Fast-track | `A16 → A17` (`FS+0 → FS-2`) | 2 | 0 | $0 | **68** | Same `A14-A15` critical path (`A11-A13` = 67 d, 1 d float) |
| 4 | Fast-track | `A10 → A11` (`SS+5 → SS+3`) | 0 | 0 | $0 | **68** | Same `A14-A15` path; buys 2 d float on `A11-A13` (65 d) so Step 5 is unblocked |
| 5 | Crash (frontend) | `A16` (5 → 3 d, 10 h/d) | 2 | 20 | $200 | **66** | Same `A14-A15` critical path (`A11-A13` = 65 d) |
| 6 | Crash (backend) | `A09` (5 → 1 d, 12 h/d) | 4 | 48 | $480 | **62** | Same `A14-A15` critical path (`A11-A13` = 61 d) |
| 7 | Crash (design) | `A08` (7 → 5 d, 15 h/d) | 2 | 30 | $300 | **60** | `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-(FS-2)-A17-{A18\|A19}-A20-A22` |
| **Total** | | **5 d reserve + 4 d FT + 8 d crash** | **17** | **98** | **$980** | **60** | **P1 (`A14-A15`) = 60 d · P3 (`A11-A13`) = 59 d · P2 (`A11-A12`) = 57 d** |

*Notes:*
- `A09` (`5 → 1 d`) is the cheapest high-leverage backend crash (**12 h/d**), and `A16` is the cheapest frontend crash (**10 h/d**). Pre-emptive fast-tracking of `A10 → A11` (`SS+5 → SS+3`) in Step 4 is essential; without it, crashing `A16` beyond 1 day would immediately stall on `A11-A13`.
- Cost uses the fallback tutor rate of **10 USD/h** (`98 h × 10 USD/h = 980 USD`).

---

## 2. Probability Analysis: Monte-Carlo vs. PERT Z

For the three crashed activities (`A08`, `A09`, `A16`), optimistic/most-likely/pessimistic durations were scaled proportionally to their crashed duration (`A08`: `3.57/5.0/7.14 d`, `A09`: `0.8/1.0/1.6 d`, `A16`: `2.4/3.0/4.8 d`); all other activities use their `lab05/estimates.csv` values.

**PERT Z check on the compressed critical path `P1` (`A14-A15`, deterministic 60 d):**
- Via `A19` (highest variance): `E_path = 61.38 d`, `Σ var = 7.81`, `σ_path = 2.79 d`, `Z = (60 − 61.38) / 2.79 = −0.50` → **`P(≤ 60 d) ≈ 31.0 %`**
- Via `A18`: `E_path = 61.88 d`, `Σ var = 6.73`, `σ_path = 2.59 d`, `Z = (60 − 61.88) / 2.59 = −0.73` → **`P(≤ 60 d) ≈ 23.4 %`**
- Near-critical `P3 (A11-A13 via A19)`: `E_path = 60.68 d`, `σ_path = 2.59 d`, `Z = −0.26` → **`P(≤ 60 d) ≈ 39.6 %`**

**10-run Triangular Monte-Carlo simulation ([monte-carlo.csv](monte-carlo.csv), `seed = 42`):**

| Run | `P1 (A14-A15)` | `P2 (A11-A12)` | `P3 (A11-A13)` | `MAX` (d) | `≤ 60 d`? |
| ---: | ---: | ---: | ---: | ---: | :---: |
| 1 | 61.88 | 56.08 | 56.97 | 61.88 | 0 |
| 2 | 72.76 | 63.78 | 64.94 | 72.76 | 0 |
| 3 | 63.23 | 61.12 | 63.19 | 63.23 | 0 |
| 4 | 67.04 | 59.43 | 61.84 | 67.04 | 0 |
| 5 | 64.71 | 61.10 | 62.09 | 64.71 | 0 |
| 6 | 64.77 | 62.01 | 62.61 | 64.77 | 0 |
| 7 | 67.24 | 63.10 | 65.26 | 67.24 | 0 |
| 8 | 67.18 | 63.68 | 66.16 | 67.18 | 0 |
| 9 | 63.73 | 59.23 | 61.33 | 63.73 | 0 |
| 10 | 61.88 | 60.33 | 59.84 | 61.88 | 0 |
| **Summary** | | | **Mean** | **65.44** | **0 / 10 (0 %)** |

**Why Monte-Carlo is harsher than single-path PERT Z:**
1. **Right-skewed triangular vs. Beta-PERT mean:** Every activity has `P − M > M − O`. PERT weights `M` four times (`E(P1) = 61.38 d`), whereas the triangular distribution weights `O, M, P` equally (`(O+M+P)/3`), pulling `P1`'s mean up to **64.77 d** (+3.39 d).
2. **Merge bias:** Taking `MAX(A18, A19)` and `MAX(P1, P2, P3)` adds another **+1.25 d** of expected delay (a 10,000-run cross-check gives mean MAX **66.02 d** and **`P(≤ 60 d) = 2.1 %`**).

Even under the more optimistic PERT Z calculation, hitting day 60 on full scope is below 1-in-3 odds.

---

## 3. Options for the Sponsor

| Option | Pilot Date & Scope | Extra Cost | On-Time Probability | Key Risks & Trade-offs |
| --- | --- | ---: | ---: | --- |
| **Option 1: Compress full scope** | Week 12 (day 60, Fri 18 Dec), full 50-student pilot | **$980** (98 h) | **~31 %** PERT Z (**0/10** MC) | Zero schedule reserve; severe onboarding crunch on `A09` (`5 → 1 d`); rework risk on 3 fast-tracked links (`A10→A11`, `A12→A16`, `A16→A17`); high chance of visible open-day failure. |
| **Option 2: Reduced open-day pilot *(Recommended)*** | Week 12 (20 students, core quiz flow only) + full 50-student pilot in week 14 | **$0** | **High** for week-12 demo (defers dashboard/export polish & full load hardening) | Gives the department a working live demo on open day without burning budget or risking core stability. Full CSV export, full load test (`A19`), and 50-student pilot still finish cleanly in week 14 with buffer. |
| **Option 3: Keep week 14** | Week 14 (baseline plan, 50 students) | **$0** | Baseline (`lab05/critical-path.md`, requires standard Task 3 shortening plan) | Lowest delivery risk and zero rework, but the IT department open day in week 12 has no live pilot showcase. |

---

## Decision Requested

Please confirm **Option 1, Option 2 (recommended), or Option 3** by **Fri 16 Oct 2026** so Team 7 can lock the sprint scope, resource assignments, and baseline change request (via Lab-04 integrated change control).
