# Release burnup (status: end of Sprint 5)

```mermaid
xychart-beta
    title "Realtime Quiz MVP: scope vs done (story points)"
    x-axis [S0, S1, S2, S3, S4, S5, S6]
    y-axis "Story points" 0 --> 150
    line [120, 120, 125, 125, 135, 135, 135]
    line [0, 21, 44, 63, 88, 110, 132]
```

Upper line = **scope** (120 at S0, 125 from S2, 135 from S4). Lower line = **done**, cumulative: 21, 21+23 = 44, 44+19 = 63, 63+25 = 88, 88+22 = 110. The S6 value, 110 + 22 = **132**, is the forecast at average velocity.

| Sprint | Done in sprint | Done cumulative | Scope |
|---|---:|---:|---:|
| S0 | – | 0 | 120 |
| S1 | 21 | 21 | 120 |
| S2 | 23 | 44 | 125 |
| S3 | 19 | 63 | 125 |
| S4 | 25 | 88 | 135 |
| S5 | 22 | 110 | 135 |
| S6 (forecast) | 22 | 132 | 135 |

Average velocity = (21 + 23 + 19 + 25 + 22) / 5 = 110 / 5 = **22.0 points per sprint**

Remaining = 135 − 110 = **25 points**

Sprints needed = 25 / 22 = 1.14 → **2 sprints** (rounded up)

Fits before the pilot (only S6 = weeks 13–14 remains)? **No.** Only one sprint is left, and S6 is the reserve and pilot fortnight. At average velocity S6 reaches 110 + 22 = **132 of 135**, 3 points short. At the slowest observed velocity (19) it would be 6 points short. At the planning floor of 20 it would be 5 short.

Points to drop or defer to fit: **at least 3 points** (5 points to be safe at velocity 20) move from the release scope to **Could** and are dropped from the pilot. The candidates are the stories added after S0. Scope grew by 15 points, which is why the done line cannot catch the scope line.

> [!WARNING]
> Even after descoping, S6 is the reserve and pilot fortnight. Building in S6 uses up the 5-day reserve. The descoping decision must be taken at the S5 review so that S6 starts with at most 22 points (at most 20 to keep a buffer).
