# Critical Path and PERT Probability Analysis

## 1. Project Duration & Critical Path Summary

- **Project duration (with 5-day `FS+5` reserve):** **77 working days** (`EF(A22) = 77`)
- **Active work duration (without 5-day reserve):** **72 working days** (pre-pilot work finishes on **day 69**; reserve spans days 69–74; pilot `A22` runs days 74–77)
- **Critical path(s) (`TF = 0`, 77 d total / 72 d without reserve):**
  1. `A01 → A02 → A03 → A04 → A08 → A09 → A10 --(SS+5)--> A11 → A12 → A16 → A17 → A18 → A20 --(FS+5)--> A22`
  2. `A01 → A02 → A03 → A04 → A08 → A09 → A10 --(SS+5)--> A11 → A12 → A16 → A17 → A19 → A20 --(FS+5)--> A22`
  *(Note: `A21` is linked to `A20` by `FF+0` with equal duration `4 d`, so `A20 --(FF+0)--> A21 --(FS+5)--> A22` runs concurrently on days 65–69 and shares `TF = 0`.)*
- **Near-critical paths (within 3 days of the critical path):**
  - **75 d** (`TF = 2 d`, `A14` & `A15`): `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-A17-{A18|A19}-A20-(A21)-A22`
  - **74 d** (`TF = 3 d`): `A01-A02-A03-A04-A08-A09-A10-A12-A16-A17-{A18|A19}-A20-(A21)-A22`

### Dependency conventions used
- `A06 --(SS+3)--> A07`: `ES(A07) = ES(A06) + 3 = 18 + 3 = 21`
- `A10 --(SS+5)--> A11`: `ES(A11) = ES(A10) + 5 = 30 + 5 = 35` (adds 5 d between `A10` start and `A11` start)
- `A12 --> A16` (`FS+0`) and `A15 --(FS-2)--> A16` (per `activity-list.csv`: 2-day lead before CSV export `A15` finishes)
- `A20 --(FF+0)--> A21`: `EF(A21) = EF(A20) = 69`, `ES(A21) = 69 - 4 = 65`
- `A20, A21 --(FS+5)--> A22`: `ES(A22) = 69 + 5 = 74` (5-day visible schedule reserve before live pilot)

---

## 2. All Paths from Start to End

Lengths include the `FS+5` pre-pilot reserve (subtract 5 d for active work without reserve).

| # | Path (`Start` ... `End`) | Length | Slack vs CP | Note |
|---|---|---|---|---|
| 1 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A12-A16-A17-A18-A20-(FS+5)-A22` | **77 d** | 0 d | **Critical** |
| 2 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A12-A16-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | **77 d** | 0 d | **Critical (FF parallel)** |
| 3 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A12-A16-A17-A19-A20-(FS+5)-A22` | **77 d** | 0 d | **Critical (max variance)** |
| 4 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A12-A16-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | **77 d** | 0 d | **Critical (FF parallel)** |
| 5 | `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-A17-A18-A20-(FS+5)-A22` | 75 d | 2 d | Near-critical |
| 6 | `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 75 d | 2 d | Near-critical |
| 7 | `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-A17-A19-A20-(FS+5)-A22` | 75 d | 2 d | Near-critical |
| 8 | `A01-A02-A03-A04-A08-A09-A10-A14-A15-(FS-2)-A16-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 75 d | 2 d | Near-critical |
| 9 | `A01-A02-A03-A04-A08-A09-A10-A12-A16-A17-A18-A20-(FS+5)-A22` | 74 d | 3 d | Near-critical |
| 10 | `A01-A02-A03-A04-A08-A09-A10-A12-A16-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 74 d | 3 d | Near-critical |
| 11 | `A01-A02-A03-A04-A08-A09-A10-A12-A16-A17-A19-A20-(FS+5)-A22` | 74 d | 3 d | Near-critical |
| 12 | `A01-A02-A03-A04-A08-A09-A10-A12-A16-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 74 d | 3 d | Near-critical |
| 13 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A13-A17-A18-A20-(FS+5)-A22` | 72 d | 5 d | |
| 14 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A13-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 72 d | 5 d | |
| 15 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A13-A17-A19-A20-(FS+5)-A22` | 72 d | 5 d | |
| 16 | `A01-A02-A03-A04-A08-A09-A10-(SS+5)-A11-A13-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 72 d | 5 d | |
| 17 | `A01-A02-A03-A04-A08-A09-A10-A13-A17-A18-A20-(FS+5)-A22` | 69 d | 8 d | |
| 18 | `A01-A02-A03-A04-A08-A09-A10-A13-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 69 d | 8 d | |
| 19 | `A01-A02-A03-A04-A08-A09-A10-A13-A17-A19-A20-(FS+5)-A22` | 69 d | 8 d | |
| 20 | `A01-A02-A03-A04-A08-A09-A10-A13-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 69 d | 8 d | |
| 21 | `A01-A02-A03-A04-A06-(SS+3)-A07-A17-A18-A20-(FS+5)-A22` | 52 d | 25 d | |
| 22 | `A01-A02-A03-A04-A06-(SS+3)-A07-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 52 d | 25 d | |
| 23 | `A01-A02-A03-A04-A06-(SS+3)-A07-A17-A19-A20-(FS+5)-A22` | 52 d | 25 d | |
| 24 | `A01-A02-A03-A04-A06-(SS+3)-A07-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 52 d | 25 d | |
| 25 | `A01-A02-A03-A04-A05-A17-A18-A20-(FS+5)-A22` | 49 d | 28 d | |
| 26 | `A01-A02-A03-A04-A05-A17-A18-A20-(FF+0)-A21-(FS+5)-A22` | 49 d | 28 d | |
| 27 | `A01-A02-A03-A04-A05-A17-A19-A20-(FS+5)-A22` | 49 d | 28 d | |
| 28 | `A01-A02-A03-A04-A05-A17-A19-A20-(FF+0)-A21-(FS+5)-A22` | 49 d | 28 d | |

---

## 3. PERT Variance, Standard Deviation, and Completion Probabilities

Using the unrounded PERT means (`E`) and variances (`var`) from `lab05/estimates.csv` along the highest-variance critical path (`A01-A02-A03-A04-A08-A09-A10-A11-A12-A16-A17-A19-A20-A22`):

### Variance and $\sigma_{\text{path}}$
$$\sum \text{var} = 0.1111 + 0.4444 + 0.2500 + 1.0000 + 0.6944 + 0.4444 + 1.3611 + 0.6944 + 0.6944 + 0.4444 + 0.6944 + 1.7778 + 0.4444 + 0.2500 = 9.3056$$

$$\sigma_{\text{path}} = \sqrt{9.3056} = 3.05\text{ d}$$

*(Note: on the tied `A18` branch, `var(A18) = 0.6944` instead of `var(A19) = 1.7778`, giving $\sum \text{var} = 8.2222$ and $\sigma_{\text{path}} = 2.87\text{ d}$. Also, `A21` runs concurrently with `A20` via `FF+0`, so its variance is not double-counted on top of `A20`.)*

### Expected path length $E_{\text{path}}$ (unrounded PERT means)
Because `A10 --(SS+5)--> A11` contributes the fixed 5-day lag before `A11` starts and `A20 --(FS+5)--> A22` adds the 5-day schedule reserve:
- **Without reserve (active work only):**
  $$E_{\text{work}} = 4.000 + 5.333 + 3.167 + 6.333 + 7.167 + 5.333 + 5.000_{\text{(SS+5)}} + 5.167 + 7.167 + 5.333 + 7.167 + 5.667 + 4.333 + 3.167 = 74.33\text{ d}$$
  *(Via `A18`: $E(A18) = 6.167 \Rightarrow E_{\text{work}} = 74.83\text{ d}$.)*
- **With 5-day `FS+5` reserve:**
  $$E_{\text{total}} = 74.33 + 5.00 = 79.33\text{ d} \quad (\text{via } A18: 79.83\text{ d})$$
- **Pre-pilot work (before reserve and pilot `A22`):**
  $$E_{\text{pre-pilot}} = 74.33 - E(A22) = 74.33 - 3.17 = 71.17\text{ d} \quad (\text{via } A18: 71.67\text{ d})$$

### Probability calculations (standard normal Z table)
1. **Probability of finishing all work by day 70 (end of week 14):**
   - **Including the 5-day reserve ($E_{\text{total}} = 79.33\text{ d}$):**
     $$Z = \frac{70 - 79.33}{3.05} = -3.06 \implies P \approx 0.11\% \quad (\text{via } A18: Z = \frac{70 - 79.83}{2.87} = -3.43 \implies P \approx 0.03\%)$$
   - **Active work excluding the 5-day reserve ($E_{\text{work}} = 74.33\text{ d}$):**
     $$Z = \frac{70 - 74.33}{3.05} = -1.42 \implies P \approx 7.8\% \quad (\text{via } A18: Z = \frac{70 - 74.83}{2.87} = -1.69 \implies P \approx 4.6\%)$$

2. **Probability of finishing pre-pilot work by day 65 (last day the pilot can start without delaying week 14):**
   $$Z = \frac{65 - 71.17}{3.05} = -2.02 \implies P \approx 2.2\% \quad (\text{via } A18: Z = \frac{65 - 71.67}{2.87} = -2.32 \implies P \approx 1.0\%)$$

**Conclusion:** Under the current unadjusted Task 2 estimates, finishing by week 14 (day 70) is highly unlikely ($< 1\%$ with the 5-day reserve, $< 8\%$ even without reserve) because the critical path reaches **77 d** (pre-pilot work ends on **day 69**, 4 days past day 65, and 7 days past the ideal day-62 pre-reserve target).

---

## 4. Shortening Plan (Duration Exceeds 65 Days)

Per Step 6, Task 2 estimates are **not** modified silently; instead, to bring pre-pilot work (`A20`/`A21`) from day 69 down to **day 62 or earlier** (so the 5-day reserve fits on days 62–67 and the 3-day pilot `A22` finishes by day 70 in week 14), we recommend saving at least **7 working days** along the critical path in this order:

1. **Fast-track `A16` (Results dashboard UI, 5 d) relative to `A12` (Host console UI, 7 d) — saves up to 3–5 d:**
   - Currently `A12 --> A16` is `FS+0`, pushing `A16` to days 47–52 while `A13` finishes at day 47 and `A15` has a 2-day lead (`FS-2`).
   - *Why:* The dashboard layout and charts only depend on the session-results DTO contract, not on the live host console controls (`A12`) being 100% finished. Changing `A12 --> A16` to `FS-3` (or `SS+4`) allows S4 to build `A16` concurrently with `A12`/`A15` at zero extra hours, with low UI-contract rework risk. *(Note: this drops the `A12` path so `A14-A15` or `A13` at day 47 governs next — saving 2 days before `A14-A15` becomes critical, and 5 days if `A15` is also overlapped.)*
2. **Overlap/fast-track `A17` (E2E integration tests, 7 d) — saves 2 d:**
   - Currently `A17` waits via `FS+0` for `A13` and `A16`.
   - *Why:* S3 can author Playwright test scaffolds and run auth/quiz/session E2E specs (`A05`, `A07`, `A13`) as soon as `A13` completes (day 47), leaving only dashboard assertions for the last 2 days (`FS-2` from `A16`).
3. **Pair/crash `A08` (Session state machine, 7 d → 5 d) or tighten `A10 --(SS+5)--> A11` to `SS+3` — saves 2–4 d:**
   - *Why:* `A08` has a high PERT pessimistic tail (`P = 10 d`, `var = 0.69`) and sits upstream of the entire session engine (`A09 → A10 → A11`). Pairing S1 with the lecturer/S2 to review the state machine diagram early cuts 2 days off `A08`, and freezing the STOMP topic schema 2 days earlier (`SS+5 → SS+3`) brings `A11` forward by 2 days with manageable schema-change risk.
4. **Crash `A18` & `A19` simultaneously (Security audit & Load test, both 6 d → 4–5 d) — saves 1–2 d:**
   - *Why:* `A18` and `A19` are tied parallel critical activities (`TF = 0`), and `A19` carries the largest single variance in the project (`var = 1.78`). Running k6 load scripts and OWASP checks in parallel with two people per task (or preparing k6 scripts during `A17`) trims 1–2 days and reduces schedule variance before VPS deployment (`A20`).
