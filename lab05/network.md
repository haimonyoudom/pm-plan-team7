# Activity Precedence Network

- **Legend:** Red nodes (`TF = 0`) are on the critical path; gray nodes have positive float (`TF > 0`). Unlabeled arrows are `FS+0` (Finish-to-Start, 0 lag); non-FS relationships and non-zero lags/leads are labeled directly on the arrows.
- **Note on `A16`:** Per `activity-list.csv`, `A16` depends on `A12` (`FS+0`) and `A15` (`FS-2`, 2-day lead before CSV export finishes).

```mermaid
flowchart LR
  S((Start)) --> A01["A01 Charter<br/>4 d"]
  A01 --> A02["A02 WBS and baseline<br/>5 d"]
  A02 --> A03["A03 Repo CI & Docker<br/>3 d"]
  A03 --> A04["A04 Schema & Flyway<br/>6 d"]

  A04 --> A05["A05 Auth & JWT<br/>6 d"]
  A04 --> A06["A06 Quiz CRUD API<br/>7 d"]
  A04 --> A08["A08 Session state machine<br/>7 d"]

  A06 -- "SS+3" --> A07["A07 Quiz editor UI<br/>6 d"]

  A08 --> A09["A09 SessionRegistry & join<br/>5 d"]
  A09 --> A10["A10 Question open/close & timer<br/>7 d"]

  A10 -- "SS+5" --> A11["A11 STOMP WS client<br/>5 d"]
  A10 --> A12["A12 Host console UI<br/>7 d"]
  A10 --> A13["A13 Student play UI<br/>7 d"]
  A10 --> A14["A14 Scoring & leaderboard<br/>6 d"]

  A11 --> A12
  A11 --> A13
  A14 --> A15["A15 Results & CSV export<br/>4 d"]

  A12 --> A16["A16 Results dashboard UI<br/>5 d"]
  A15 -- "FS-2" --> A16

  A05 --> A17["A17 E2E integration tests<br/>7 d"]
  A07 --> A17
  A13 --> A17
  A16 --> A17

  A17 --> A18["A18 Security audit & fixes<br/>6 d"]
  A17 --> A19["A19 Load test 100 users<br/>6 d"]

  A18 --> A20["A20 TLS & VPS deploy<br/>4 d"]
  A19 --> A20

  A20 -- "FF+0" --> A21["A21 Runbook & user guide<br/>4 d"]
  A20 -- "FS+5" --> A22["A22 Pilot 50 students<br/>3 d"]
  A21 -- "FS+5" --> A22

  A22 --> Z((End))

  classDef crit fill:#fde8e8,stroke:#c92a2a,stroke-width:2px,color:#111;
  classDef noncrit fill:#f1f3f5,stroke:#495057,stroke-width:1px,color:#111;
  classDef term fill:#e7f5ff,stroke:#1971c2,stroke-width:2px,color:#111;

  class S,Z term;
  class A01,A02,A03,A04,A08,A09,A10,A11,A12,A16,A17,A18,A19,A20,A21,A22 crit;
  class A05,A06,A07,A13,A14,A15 noncrit;
```
