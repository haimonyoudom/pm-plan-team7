# Project Schedule (Mermaid Gantt Fallback)

> ProjectLibre is not installed in this environment, so the schedule is maintained here in Mermaid `gantt` syntax and rendered to [`gantt.png`](gantt.png).
> - **Start date:** Mon `2026-09-28` (forward scheduled)
> - **Calendar:** Mon–Fri, 8 h/day, excluding Cambodian institute public holidays (`2026-10-12` Pchum Ben, `2026-10-15` King Father Commemoration, `2026-10-29` Coronation Day, `2026-11-09` Independence Day, `2026-11-23` to `2026-11-25` Water Festival, `2026-12-29` Peace Day)
> - **Notes on non-FS links:** Mermaid `gantt` `after` supports `FS+0` directly; the four non-FS/lead links (`A07` `SS+3` after `A06`, `A11` `SS+3` after `A10`, `A16` `FS-1` after `A12`/`A15`, `A21` `FF+0` with `A20`) use their forward-pass start dates computed from the dependency logic and are documented in [`levelling-notes.md`](levelling-notes.md).

```mermaid
gantt
  title Realtime Quiz · baseline v1.0
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends, 2026-10-12, 2026-10-15, 2026-10-29, 2026-11-09, 2026-11-23, 2026-11-24, 2026-11-25, 2026-12-29

  section 1 Plan
  A01 Charter (PM)                :crit, a01, 2026-09-28, 4d
  A02 WBS and baseline (Team)     :crit, a02, after a01, 5d
  M1 Plan approved                :milestone, m1, after a02, 0d

  section 2 Build
  A03 Repo CI and Docker (S2)     :crit, a03, after a02, 3d
  A04 Schema and Flyway (S1)      :crit, a04, after a03, 5d
  A05 Register login JWT (S3)     :a05, after a04, 8d
  A06 Quiz CRUD API (S2)          :a06, after a04, 7d
  %% A07 SS+3 after A06 (starts working day 20 = 2026-10-28)
  A07 Quiz editor UI (S4)         :a07, 2026-10-28, 6d
  A08 Session state machine (S1)  :crit, a08, after a04, 5d
  A09 SessionRegistry join (S1)   :crit, a09, after a08, 4d
  A10 Open/close timer (S1)       :crit, a10, after a09, 6d
  %% A11 SS+3 after A10 (starts working day 29 = 2026-11-12)
  A11 STOMP WS client (S3)        :crit, a11, 2026-11-12, 5d
  A12 Host console UI (S3)        :crit, a12, after a11, 5d
  A13 Student play UI (S4)        :a13, after a11, 4d
  A14 Scoring leaderboard (S2)    :crit, a14, after a10, 4d
  A15 Results CSV export (S2)     :crit, a15, after a14, 3d
  %% A16 FS-1 after A12 and A15 (starts working day 38 = 2026-11-30)
  A16 Results dashboard UI (S4)   :crit, a16, 2026-11-30, 4d
  M2 MVP session end-to-end       :milestone, m2, after a12, 0d

  section 3 Verify and pilot
  A17 E2E test suite (S3, S4)     :crit, a17, after a16, 4d
  A18 Security audit fixes (S1,S3):crit, a18, after a17, 4d
  A19 Load test 100 users (S2)    :crit, a19, after a17, 4d
  A20 TLS and VPS deploy (S2)     :crit, a20, after a19, 3d
  %% A21 FF+0 with A20 (starts working day 50 = 2026-12-16)
  A21 Runbook and guide (PM)      :crit, a21, 2026-12-16, 3d
  M3 Ready for pilot              :milestone, m3, after a20, 0d
  Reserve 5 d (PM)                :crit, res, after a20, 5d
  A22 Pilot 50 students (Team)    :crit, a22, after res, 3d
  M4 Pilot done                   :milestone, m4, after a22, 0d
```
