# The first scout run, measured (2026-12-16)

The first run done the new way (capability shifts paired with Bob's situations), as one one-off scheduled task. Its own record, with every request and every cut, is `scout/weeks/2026-12-16/README.md`.

## How it was produced

- One-shot scheduled task "Discovery Kit: first scout run (one-off)", created 23:31:44Z for 23:40:00Z, fresh session, no connectors, no notifications. Fired 23:40:25Z and disabled itself (`ended_reason: run_once_fired`). Nothing recurring exists.
- Ran in the "Discovery Kit" environment (confirmed from the session record), after Bob approved four more hosts there on 2026-12-16 (see the ledger).
- Its prompt only pointed at `scout/RUN.md` on branch `claude/project-thread-uorel8`. It pushed to its own branch, `claude/project-thread-lunpxi`, which this pull request merges.
- Usage from the run session's `result` and `rate_limit_event` records.

## Usage (measured)

| Measure | This run | Exact-quote spike (complaints, same environment) |
| --- | --- | --- |
| Wall clock (session result) | 361 s | 162 s |
| Turns | 40 | 31 |
| Source requests | 27 of 30 allowed, all 200 | 15 |
| Opus 5.5: cache read / cache write / uncached input / output | 4,640,430 / 152,545 / 65 / 34,388 (thinking 16,698) | 2,458,679 / 115,870 / 48 / 13,415 |
| Web search, WebFetch | 0, 0 | 0, 0 |
| API list-price equivalent, as the session reports it (not billed on Max) | $2.84 | $1.69 |
| Plan meter, 5-hour window, first then last reading in the run | 0.30, then 0.31 | 0.01, then 0.02 |
| Plan meter, 7-day window, first then last reading in the run | 0.46, then 0.46 | 0.42, then 0.42 |

The meter is account-wide, rounded to two decimals, and its first reading came 55 s into the run; other sessions (this thread, the coordinator) were open at the same time. What it supports: the 7-day meter did not move by 0.01 during the run's readings.

## What it produced

- 15 capability shifts logged in `scout/capabilities.md`, dated 2026-12-02 to 2026-12-16, each with a primary link; 11 with Hacker News points.
- 11 candidate bets: 9 cut with a reason, 2 kept. It did not force a third.
- Quotes checked: 2 of the run's 11 Hacker News quotes were compared with the raw comment text afterwards (items 50926173 and 50925031). Both match word for word; the second is cut from a longer sentence. The other 9 were not checked.

## Not measured

- Whether the bets are any good. That is Bob's answer.
- The cost of a run on its own, separate from the other sessions on the meter.
