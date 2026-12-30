# Recovery options · week 9 · CPI 0.80

**Status date:** End of Week 9 (2026-11-29) · **Decision meeting:** Mon 2026-11-30 · **Decision needed:** Tue 2026-12-01

All figures below use our repository's approved baseline from [`baseline.md`](baseline.md) and [`evm.csv`](evm.csv):
- **BAC (estimate total):** **\$7,140**
- **Contingency reserve (original / spent / remaining):** **\$250** / **\$160** (R1: \$100 + CR-07 Khmer font: \$60) / **\$90 remaining**
- **Cost baseline:** **\$7,390**
- **Management reserve (untouched):** **\$739**
- **Total project budget:** **\$8,129**
- **Week-9 PV (from `cost-baseline.csv`):** **\$4,411.66**

*(Note: For comparison with the handout's \$3,600 reference BAC, Week-9 reference figures are PV = \$2,700, SV = −\$460, CV = −\$560, SPI = 0.83, CPI = 0.80, EAC₁ = \$4,160, EAC₂ = \$4,500, EAC₃ = \$4,848, TCPI to BAC = 1.70, TCPI to \$3,850 = 1.30.)*

---

## Status at week 9

| PV | EV | AC | SV | CV | SPI | CPI | EAC 1 | EAC 2 | EAC 3 | ETC (EAC₂) | VAC (EAC₂) | TCPI (BAC \$7,140) | TCPI (Baseline \$7,390) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4,411.66 | 2,240 | 2,800 | −2,171.66 | −560 | 0.51 | **0.80** | 7,700 | **8,925** | 14,863 | 6,125 | −1,785 | 1.13 | 1.07 |

**Formulas:**
- `SV = EV − PV = 2,240 − 4,411.66 = −2,171.66` (red)
- `CV = EV − AC = 2,240 − 2,800 = −560` (red)
- `SPI = EV / PV = 2,240 / 4,411.66 = 0.51` (red; depressed by baseline scale gap vs. given EV series)
- `CPI = EV / AC = 2,240 / 2,800 = 0.80` (red; **down from 0.87 at Week 8**)
- `EAC₁ = AC + (BAC − EV) = 2,800 + 4,900 = 7,700` *(assumes remaining work runs at CPI = 1.00 — unrealistic after 8 weeks of decline)*
- `EAC₂ = BAC / CPI = 7,140 / 0.80 = 8,925` *(assumes current 0.80 efficiency continues)*
- `EAC₃ = AC + (BAC − EV) / (CPI × SPI) = 2,800 + 4,900 / (0.80 × 0.51) = 14,863` *(heavily inflated by SPI scale gap)*
- `ETC (EAC₂) = EAC₂ − AC = 8,925 − 2,800 = 6,125` · `VAC = BAC − EAC₂ = −1,785`
- `TCPI (to BAC \$7,140) = (7,140 − 2,240) / (7,140 − 2,800) = 4,900 / 4,340 = 1.13` *(+0.33 above CPI = 0.80 — **not credible**)*
- `TCPI (to Baseline \$7,390) = (7,140 − 2,240) / (7,390 − 2,800) = 4,900 / 4,590 = 1.07` *(still **+0.27 above CPI = 0.80** — not credible without scope or funding change)*

---

## Option A: descope the "Could" features

- **Scope change:** Remove non-essential "Could" items from the MVP backlog (media uploads in questions, in-session chat, and guest join) = **−40 student hours × \$5/h = −\$200**.
- **New BAC:** `\$7,140 − \$200 = \$6,940`.
- **Recalculated EAC:** Using `EAC₂ = new BAC / CPI` (assumes the team's 0.80 efficiency continues on the remaining Must/Should work):
  $$\text{EAC}_A = \frac{6{,}940}{0.80} = \mathbf{\$8{,}675}$$
- **ETC:** `\$8,675 − \$2,800 = \$5,875`.
- **TCPI to new BAC (`\$6,940`):** `(6,940 − 2,240) / (6,940 − 2,800) = 4,700 / 4,140 = 1.14` *(still unachievable without additional funding or re-baselining; vs. total budget **\$8,129**, Option A alone is **\$546 over budget**)*.
- **Effect on Week-14 pilot:** **Kept (moderate confidence)** — trimming 40 h frees developer capacity in Weeks 10–12 for core WebSocket stability and load testing.
- **Main risk:** Scope friction with stakeholders who hoped for media questions; still requires a funding adjustment because `EAC_A` exceeds the \$8,129 budget by \$546.

## Option B: crash with lecturer hours on the critical path

- **Resource / schedule change:** Keep full scope and add **+10 lecturer hours × \$20/h = +\$200** of targeted pairing on the critical path (`A10` session timer, `A11` STOMP client, `A19` load test) to protect Week 14.
- **New BAC:** `\$7,140` (scope unchanged); extra crash cost added on top of forecast.
- **Recalculated EAC:** Using `EAC_B = EAC₂ + \$200` (assumes crashing protects the date but does not magically reverse the 0.80 historical efficiency):
  $$\text{EAC}_B = 8{,}925 + 200 = \mathbf{\$9{,}125}$$
- **ETC:** `\$9,125 − \$2,800 = \$6,325`.
- **TCPI to total budget (`\$8,129`):** `(7,140 − 2,240) / (8,129 − 2,800) = 4,900 / 5,329 = 0.92` *(requires improving CPI from 0.80 to 0.92 across the final 5 weeks)*.
- **Effect on Week-14 pilot:** **Kept (highest schedule confidence)** — senior pairing unblocks technical bottlenecks faster.
- **Main risk:** **Most expensive option** (\$9,125 is **\$996 over the \$8,129 project budget**), consumes scarce lecturer availability, and risks adding late integration rework.

## Option C: accept overrun, release reserves, and re-baseline

- **Scope / resource change:** No scope cut and no extra crashing; formally accept the 0.80 run-rate and re-baseline at `EAC₂`.
- **New BAC / Cost baseline:** **\$8,925** (re-baselined to `EAC₂`).
- **Recalculated EAC:** `EAC₂ = \$7,140 / 0.80 = \mathbf{\$8{,}925}` *(assumes CPI remains 0.80 to completion)*.
- **ETC:** `\$8,925 − \$2,800 = \$6,125`.
- **TCPI to revised baseline (`\$8,925`):** `(7,140 − 2,240) / (8,925 − 2,800) = 4,900 / 6,125 = 0.80` *(achievable at current run-rate)*.
- **Funding needed above current Cost baseline (`\$7,390`):** **\$1,535** = **\$90 remaining contingency** + **\$739 full management reserve** + **\$706 new funding above the \$8,129 project budget**.
- **Effect on Week-14 pilot:** **At risk** — without cutting scope or adding senior pairing, the 0.80 productivity rate pushes hardening and load testing into Week 14 with zero buffer.
- **Main risk:** Exhausts 100% of reserves **and** still requires \$706 of unbudgeted funding, setting a poor cost-control precedent.

---

## Comparison and recommendation

| Option | EAC (USD) | vs. Budget \$8,129 | Scope | Week-14 Pilot | Risk | Verdict |
|---|---:|---:|---|---|---|---|
| **A: Descope Could features** (−40 h / −\$200) | 8,675 | +546 over | Reduced (no media, chat, guest join) | Kept (medium) | Unfunded gap remains | **Partial base** |
| **B: Crash with lecturer** (+10 h / +\$200) | 9,125 | +996 over | Full scope | Kept (high) | Highest cost; lecturer bottleneck | **Reject** |
| **C: Accept & re-baseline** (full `EAC₂`) | 8,925 | +796 over | Full scope | At risk | Exhausts all reserves + \$706 new funds | **Reject** |
| **Recommended: A + partial C (CR-09)** | **8,675** *(target ≤ **8,129** with reserve)* | **Within \$8,129*** | Reduced (Must/Should only) | **Kept (high)** | Must hold CPI ≥ 0.90 in W10–W14 | **Recommend** |

*\*Funding breakdown for **Option A + partial C** (see [`CR-09.md`](CR-09.md)):*
- Descope **Could** features (**−\$200**, new scope BAC = **\$6,940**) to eliminate low-value work and protect the Week-14 pilot date.
- Release the **\$90 remaining contingency** (after R1 \$100 and CR-07 \$60) **plus \$649 from the \$739 management reserve** (leaving **\$90** management reserve untouched as an emergency buffer) to set a revised cost baseline of **\$8,129** (staying strictly within the sponsor's already-approved **\$8,129 project budget**, **no new cash/funding requested**!).
- **Why each rejected option lost:**
  - **Option B (crash alone)** is rejected because it costs **\$9,125** (**\$996 over the \$8,129 budget**) while relying on scarce lecturer hours for full scope that isn't needed for the Week-14 pilot.
  - **Option C (accept and re-baseline alone)** is rejected because it exhausts every dollar of reserve **plus \$706 of new unbudgeted money** while still leaving the Week-14 pilot exposed at the current 0.80 run-rate.
