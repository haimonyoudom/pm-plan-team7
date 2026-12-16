# Sprint plan · Realtime Quiz (agile view of baseline v1.0)

Sources: [activity-list.csv](activity-list.csv), [cpm-table.csv](cpm-table.csv) (Task 3 ES), [baseline.csv](baseline.csv) (Task 4, levelled), [life-cycle decision TDR-01](../lab03/tailoring-decision-record.md)

Calendar: week 1 starts Mon 28 Sep 2026; Mon–Fri; holidays 12 Oct, 15 Oct, 29 Oct, 9 Nov, 23–25 Nov, 29 Dec (see [levelling-notes.md](levelling-notes.md)).

**Mapping rule:** each build activity (A03–A21) goes into exactly one sprint. An activity is never placed in a sprint that ends before its Task 3 ES, so its sprint window (10 working days, numbered as in Task 3) must contain its ES day or come after it. A05 has 28 d of float, so it is deferred from Sprint 1 to Sprint 2 to balance the load.

**Capacity per sprint:** 4 students × 10 days × 4 h = 160 h × 75 % focus = 120 h ÷ 5 h per point = **24 points**.

| Sprint | Weeks (dates) | Goal | Activities (Task 3 ES day) | Points | Capacity check (nominal 24 pts) | Holiday-adjusted capacity |
|---|---|---|---|---:|---|---|
| Sprint 0 | 1–2 (28 Sep – 9 Oct) | Plan approved (M1): charter, WBS, schedule baseline v1.0 | A01 (0), A02 (4) | – | Planning only, no story points | 10 WD |
| Sprint 1 | 3–4 (12 – 23 Oct) | Walking skeleton: CI pipeline, DB schema, quiz API, session state machine | A03 (9), A04 (12), A06 (18), A08 (18) | 4 + 7 + 7 + 6 = **24** | 24 / 24 = 100 % OK | 8 WD → 128 h × 0.75 / 5 = 19.2 pts → **over by 4.8** |
| Sprint 2 | 5–6 (26 Oct – 6 Nov) | Users log in, build a quiz, and join a session by code | A05 (18, deferred), A07 (21), A09 (25) | 9 + 8 + 7 = **24** | 24 / 24 = 100 % OK | 9 WD → 21.6 pts → **over by 2.4** |
| Sprint 3 | 7–8 (9 – 20 Nov) | Server-authoritative timer, STOMP client, scoring engine | A10 (30), A11 (35), A14 (37) | 10 + 7 + 7 = **24** | 24 / 24 = 100 % OK | 9 WD → 21.6 pts → **over by 2.4** |
| Sprint 4 | 9–10 (23 Nov – 4 Dec) | **MVP (M2):** host runs a live session, phones answer; results and CSV | A12 (40), A13 (40), A15 (43), A16 (47) | 7 + 6 + 4 + 7 = **24** | 24 / 24 = 100 % OK | 7 WD → 16.8 pts → **over by 7.2** |
| Sprint 5 | 11–12 (7 – 18 Dec) | Tests and hardening: E2E, security, load test, TLS deploy, runbook (M3) | A17 (52), A18 (59), A19 (59), A20 (65*), A21 (65*) | 8 + 6 + 5 + 3 + 2 = **24** | 24 / 24 = 100 % OK | 10 WD → 24 pts → OK |
| Pilot fortnight | 13–14 (21 Dec – 1 Jan) | 5-day reserve (PM) and pilot with 50 students (M4) | RES, A22 | – | No new build work planned | 8 WD (29 Dec holiday) |
| **Total S1–S5** | | | **19 build activities, each once** | **120** | 120 / 120 nominal | **103.2 pts holiday-adjusted (−16.8)** |

\* In the uncompressed Task 3 network, A20 and A21 have ES = day 65 (week 13). The Task 4 compression ([levelling-notes.md §3](levelling-notes.md)) brought their baseline start forward to Wed 16 Dec (working day 50, week 12). That compression is the only reason they fit into Sprint 5.

## Release forecast (120 points)

| Velocity | Sprints needed | Release complete | Effect on the pilot |
|---|---|---|---|
| 25 pts/sprint (optimistic) | 120 / 25 = 4.8 → **5 sprints** | end of Sprint 5, **week 12** (Fri 18 Dec) | Reserve (week 13) and pilot (week 14) are intact |
| 20 pts/sprint (pessimistic) | 120 / 20 = 6.0 → **6 sprints** | end of a 6th sprint, **week 14** (Fri 1 Jan) | The build runs into the reserve and the pilot fortnight, so the pilot is lost unless scope is cut |

**Forecast: 5 to 6 sprints, release complete in week 12 to 14.** The holiday-adjusted capacity is 103.2 points over Sprints 1–5, about 20.6 points per sprint. That puts the realistic forecast near the **pessimistic end** of the range.

## Does the week-10 MVP milestone (M2) hold?

- By the end of Sprint 4 the plan needs 4 × 24 = **96 points**. At velocity 25 the team delivers 100 points, so M2 holds. At velocity 20 it delivers only **80 points**, 16 short.
- M2 ("host opens a question and a phone answers before the timer closes") needs only the session chain: A03 4 + A04 7 + A08 6 + A09 7 + A10 10 + A11 7 + A12 7 + A13 6 = **54 points**. The other 42 points (A05, A06, A07, A14, A15, A16) are not needed for M2. The demo quiz can be seeded by SQL if A06/A07 are not done.
- **The week-10 MVP milestone holds even at velocity 20 only if** the product owner pulls the 54 session-chain points to the top of every sprint backlog. Any overflow (up to 16 points) must then come from A05/A06/A07, which have 25–28 d of float, and not from A14–A16, which are critical after levelling. Those 16 points then push into Sprint 5, which is already full. They must be absorbed by the 5-day reserve or cut by moving Could stories out (see [burnup.md](burnup.md)).
