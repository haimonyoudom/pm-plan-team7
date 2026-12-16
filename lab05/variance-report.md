# Schedule variance report

Status date: Fri 20 Nov 2026 (end of week 8, working day 36)
Baseline: v1.0 (M1, 8 Oct 2026), ruler = [baseline.csv](baseline.csv), which is left unchanged by this slip
Sign convention: variance = baseline finish − actual/forecast finish, in working days. **Negative = late**, positive = early.
Calendar: Mon–Fri. Water Festival 23–25 Nov and Peace Day 29 Dec are non-working.

## Variance per activity

| id | Activity | Base finish | Actual / forecast | Var (d) | Status | Cause |
|-----|-----------|-------------|-------------------|-----:|--------|--------|
| A05 | Register, login, JWT (auth API) | 2026-11-04 | 2026-11-02 actual | **+2** | done | Finished early. Non-critical (float > 17 d), so no effect on the end date. |
| A10 | Question open/close and timer (last session-engine activity) | 2026-11-16 | 2026-11-20 actual | **−4** | done | Late-answer races and timer edge cases took 4 extra days. **Critical.** |
| A11 | STOMP WebSocket client | 2026-11-18 | 2026-11-26 forecast | **−3** | active (1 d left) | S3 ill for 3 days in week 8. Critical. |
| A14 | Scoring engine and leaderboard | 2026-11-20 | 2026-12-01 forecast | −4 | not started | Waiting for A10 (FS). Now drives the critical path. |
| A12 | Host console live page | 2026-11-30 | 2026-12-03 forecast | −3 | not started | Waiting for A11 (merge of A10 −4 and A11 −3). |
| A13 | Student mobile play page | 2026-11-27 | 2026-12-02 forecast | −3 | not started | Waiting for A11. Non-critical, so it now has 5 d float to A17. |
| A15 | Results and CSV export | 2026-11-30 | 2026-12-04 forecast | −4 | not started | Follows A14. |
| A16 | Results dashboard UI | 2026-12-03 | 2026-12-09 forecast | −4 | not started | FS−1 after A15 (A15 is now the later predecessor). |
| A17 | E2E integration test suite | 2026-12-09 | 2026-12-15 forecast | −4 | not started | Follows A16. |
| A18 | Security audit and fixes | 2026-12-15 | 2026-12-21 forecast | −4 | not started | Follows A17. |
| A19 | Load test, 100 students | 2026-12-15 | 2026-12-21 forecast | −4 | not started | Follows A17. |
| A20 | TLS and VPS deploy (M3) | 2026-12-18 | 2026-12-24 forecast | −4 | not started | Follows A18/A19. **M3 slips 4 d into week 13.** |
| A21 | Runbook and user guide | 2026-12-18 | 2026-12-24 forecast | −4 | not started | FF+0 with A20. |
| RES | 5-day schedule reserve | 2026-12-25 | 2026-12-25 (1 d left) | 0 | – | 4 of 5 days used up. |
| A22 | Pilot with 50 students (M4) | 2026-12-31 | 2026-12-31 forecast | 0 | not started | Protected by the reserve. |

**Merge point A12/A13 (preds A10 + A11):** A10 finished on 20 Nov, so A14 can start Thu 26 Nov. A11 finishes Thu 26 Nov, so A12/A13 can start Fri 27 Nov. A10's −4 and A11's −3 overlap in time, so they **do not add up** to −7. At the A16 merge (FS−1 after A12 and A15), the A12 branch arrives 3 d late and the A14→A15 branch 4 d late. **The net effect at the merge is −4 d**, driven by A10 through A14/A15. A11's −3 is hidden behind it for now: fixing A10's branch alone would only recover 1 day.

## Forecast

- **Critical path forecast:** active work now ends with A20 on Thu 24 Dec, working day 57 instead of 53. That is **−4 d** against the baseline (baseline 61 d including the reserve → forecast 65 d if the reserve were not there). New driving path: `A10 → A14 → A15 → A16 → A17 → A19 → A20 → RES → A22`.
- **Reserve:** 5 d, **4 used**, **1 left** (Fri 25 Dec only).
- **Pilot:** **holds**. A22 runs Mon 28 Dec – Thu 31 Dec 2026, so M4 stays on Thu 31 Dec. M2 (MVP, A12 done) moves from Mon 30 Nov to Thu 3 Dec, still inside week 10. M3 moves from Fri 18 Dec to Thu 24 Dec.
- **Threshold breach:** −4 d on the critical path is more than the 2-day escalation threshold in the [schedule management plan](schedule-management-plan.md). It also breaches the Stage 3 time tolerance (+2 working days) in [governance.md](../lab03/governance.md). The sponsor gets an exception report this week.

## Probability P(pilot done by 1 Jan 2027)

The deadline is the end of week 14 (Fri 1 Jan is the New Year holiday), so A22 must finish by Thu 31 Dec. The probability uses the PERT variances from [estimates.csv](estimates.csv) for the activities still ahead on the driving path:

$$\sigma^2 = \text{var}(A14) + \text{var}(A15) + \text{var}(A16) + \text{var}(A17) + \text{var}(A19) + \text{var}(A20) + \text{var}(A22)$$
$$= 0.694 + 0.250 + 0.444 + 0.694 + 1.778 + 0.444 + 0.250 = 4.556 \Rightarrow \sigma = 2.13\text{ d}$$

| Situation | Buffer to deadline | Z = buffer / σ | P |
|---|---:|---:|---:|
| Baseline v1.0 (whole critical path, σ = 3.05 d from [critical-path.md](critical-path.md)) | 5 d reserve | 5 / 3.05 = 1.64 | **≈ 95 %** |
| Now, no action (σ = 2.13 d) | 1 d reserve left | 1 / 2.13 = 0.47 | **≈ 68 %** |
| Now, with the proposal below (σ = 2.07 d, A12 path) | 2 d reserve left | 2 / 2.07 = 0.96 | **≈ 83 %** |

> [!NOTE]
> These probabilities assume the levelled baseline durations are the means. Those durations are shorter than the unlevelled PERT means E, so the real probability is lower (see critical-path.md §3). The fall from 95 % to 68 % is the signal that matters.

## Re-planning options (slide 25)

| # | Option | Effect | Cost / risk |
|---|---|---|---|
| 1 | **Use the reserve** | Absorbs all 4 d. Pilot holds with 1 d left (P ≈ 68 %). | Almost no protection left for A19, the activity with the largest variance (σ = 1.33 d). |
| 2 | **Fast-track / crash:** reassign A15 to S1 (free since A10 finished) and start it with a 2-day lead on A14 (FS−2) | A15 finishes 2 Dec instead of 4 Dec. The A12 branch (−3) then drives, so the net slip is −3 d and 2 d of reserve are left (P ≈ 83 %). | Rework risk if the scoring DTO changes after A15 has started. No extra cash. S1 is free until A18 starts. |
| 3 | **Reduce scope:** take the media/Could stories out of A19's load-test scope and A17's E2E scope | Saves about 1 d on A17/A19. | Needs product owner agreement. The pilot quizzes are text-only anyway (lab02 MoSCoW F13 = Could). |
| 4 | **Re-baseline** with a change request (Lab-04 integrated change control) | Pilot moves into week 15. | The pilot date is fixed in the charter, so this needs sponsor approval. It is only justified if the reserve runs out. |

## Proposal (decision needed by Thu 26 Nov 2026)

Take **option 2 together with option 1**. Reassign A15 to S1 with an FS−2 lead on A14, so A15 runs Mon 30 Nov – Wed 2 Dec. This uses **3 d** of the reserve and leaves **2 d**. The pilot stays on 28–31 Dec and P rises to ≈ 83 %. **Trigger for option 3:** if the reserve left is below 1 d at the status date Fri 4 Dec (end of Sprint 4), drop the media stories from the A17/A19 test scope. Option 4 (re-baseline) is not needed while the pilot date holds.

The decision is due Thu 26 Nov, the first working day after the Water Festival. A14 starts that day, and A15 has to be reassigned before its new start on Mon 30 Nov. Decided by the sponsor, with the PM as owner of the reserve.
