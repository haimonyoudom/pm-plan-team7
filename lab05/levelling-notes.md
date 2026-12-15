# Levelling Notes & CPM Cross-Check

## 1. Calendar and Institute Holidays

- **Project start:** Mon `2026-09-28` (forward scheduled, Mon–Fri, 8 h/day).
- **Non-working public holidays marked (Cambodia / ITC calendar, Oct–Dec 2026):**
  - `2026-10-12` (Mon): Pchum Ben Festival
  - `2026-10-15` (Thu): Commemoration Day of King Father Norodom Sihanouk
  - `2026-10-29` (Thu): King's Coronation Day
  - `2026-11-09` (Mon): Independence Day
  - `2026-11-23` to `2026-11-25` (Mon–Wed): Water Festival (Bon Om Touk) — 3 days
  - `2026-12-29` (Tue): Peace Day in Cambodia
- **Net effect:** 7 working days lost in Oct–Nov before Week 14 (plus 1 day on `2026-12-29` inside Week 14), leaving **58 working days** before Mon `2026-12-28`.

---

## 2. CPM Cross-Check (`cpm-table.csv` vs Schedule)

- **Unadjusted `cpm-table.csv` (Task 3):** `EF(A22) = 77` working days (pre-pilot work `EF(A20) = 69` d, plus 5 d `FS+5` reserve, plus 3 d pilot `A22`), ignoring holidays. On the `2026-09-28` calendar with 7 Oct–Nov holidays, 77 working days would finish on **Thu `2027-01-21`** (Week 17) — **15 working days past** the Week 14 deadline (`2027-01-01`).
- **Predecessor & float check:** All 22 activity IDs, relationships (`FS`, `SS`, `FF`), and lags match `activity-list.csv` (with `A12 --> A16` and `A15 --> A16` fast-tracked as documented below). Before levelling, `A05` (`TF = 28`) and `A08` (`TF = 0`) overlapped on `S1` (days 18–23, 200%).
- **Baseline v1.0 schedule (after levelling & compression):** Total duration = **61 working days** (`EF(A20) = 53` d, `Reserve` days 53–58, `A22` days 58–61), finishing **Thu `2026-12-31`** inside Week 14 (`28 Dec – 1 Jan`) without any "Must start on" constraint.

---

## 3. Resource Levelling & Schedule Compression Decisions

Every duration or dependency difference from Task 2 (`estimates.csv`) and Task 3 (`cpm-table.csv`) is explicitly recorded below:

| # | Over-allocation / Issue | Option Chosen | Float Impact | End Date Impact |
|---|---|---|---|---|
| 1 | **`S1` over-allocated 200% on working days 18–23 (`A05` + `A08`)** | Reassign `A05` (Register/Login/JWT) from `S1` to free `S3`; add +2 d ramp-up (`6 d -> 8 d`). | `A05` TF: `28 -> 17 d` (still ample float) | `0 d` (removes `S1` conflict cleanly) |
| 2 | **Critical path (`77 d` + 7 Oct–Nov holidays) exceeds Week 14 (`58 d` pre-pilot budget)** | Pair `S1+S2` on `A04` (`6 -> 5 d`), `S1+PM` on `A08` (`7 -> 5 d`), `S1+S2` on `A09` (`5 -> 4 d`), and narrow `A10` timer edge cases (`7 -> 6 d`). | `A04, A08, A09, A10` stay critical (`TF = 0`) | **-5 d** (`69 -> 64 d` pre-pilot) |
| 3 | **STOMP contract lag & live UI (`A10 -> A11`, `A12`, `A13`, `A14`, `A15`)** | Fast-track `A10 --(SS+5)--> A11` to `SS+3`; trim `A12` (`7 -> 5 d`), `A13` (`7 -> 4 d`), `A14` (`6 -> 4 d`), `A15` (`4 -> 3 d`) to MVP scope. | `A11, A12, A14, A15` aligned (`TF = 0`); `A13` `TF = 4 d` | **-5 d** (`64 -> 59 d` pre-pilot) |
| 4 | **`A16` dashboard start & `S4` conflict check (`A13` vs `A16`)** | Trim `A16` (`5 -> 4 d`) and fast-track `A12 -> A16` (`FS+0 -> FS-1`) and `A15 -> A16` (`FS-2 -> FS-1`). `A13` finishes at day 38 before `A16` starts at day 38, avoiding any `S4` overlap. | `A16` `TF = 0`; `S4` stays at ≤ 100% | **-2 d** (`59 -> 57 d` pre-pilot) |
| 5 | **Verification & Deployment (`A17`, `A18`, `A19`, `A20`, `A21`)** | Split `A17` Playwright & JUnit suites across `S3+S4` (`7 -> 4 d`); pair `S1+S3` on `A18` (`6 -> 4 d`) alongside `S2` on `A19` (`6 -> 4 d`); streamline `A20` VPS deploy (`4 -> 3 d`) & `A21` runbook (`4 -> 3 d`, `FF+0`). | `A17..A21` stay critical (`TF = 0`); `S1..S4` ≤ 100% | **-4 d** (`57 -> 53 d` pre-pilot) |

---

## 4. Baseline v1.0 Milestone & Pilot Placement Check

- **`M1` Plan approved** (after `A02`): **Thu `2026-10-08`** (Week 2 — matches target Week 2)
- **`M2` MVP session runs end to end** (`A10, A11, A12, A13`): **Mon `2026-11-30`** (Week 10 — matches target Week 10)
- **`M3` Ready for pilot** (`A19, A20`): **Fri `2026-12-18`** (end of Week 12 — ahead of target Week 13, leaving Week 13 for the visible reserve)
- **`Reserve` (5 working days, PM-owned):** **Mon `2026-12-21` – Fri `2026-12-25`** (Week 13)
- **`A22` Pilot with 50 students (3 working days, whole team):** **Mon `2026-12-28` – Thu `2026-12-31`** (skipping `2026-12-29` Peace Day — lands cleanly inside **Week 14, `28 Dec – 1 Jan`**)
- **`M4` Pilot done:** **Thu `2026-12-31`** (Week 14 — matches target Week 14)
