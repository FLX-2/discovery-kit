# Spike: exact-quote run from the "Discovery Kit" environment (2026-12-16)

Second one-shot scheduled run, after Bob approved a dedicated environment (see the ledger entry of the same date). Question: can a scheduled run now read sources raw, so quotes are exact, and what does that cost?

## How it was produced

- One-shot scheduled task "Discovery Kit spike: exact-quote run", created 21:30:59Z, set for 21:35:00Z, fresh session, no connectors, no notifications. Fired 21:35:29Z, disabled itself (`ended_reason: run_once_fired`). Nothing recurring exists.
- Ran in environment `Discovery Kit` (allowed hosts: hn.algolia.com, hacker-news.firebaseio.com, dev.to, mastodon.social, public.api.bsky.app), confirmed from the session record.
- curl only, no WebFetch, User-Agent `discovery-kit-spike/0.1`, at least 1 s between requests. Part C budget: 15 requests.
- Usage from the session's `result` and `rate_limit_event` records.

## Reach (measured inside the run, curl)

| # | Host | Result | Bytes |
| --- | --- | --- | --- |
| 1 | hn.algolia.com | 200 | 9,056 |
| 2 | hacker-news.firebaseio.com | 200 | 164 |
| 3 | dev.to | 200 | 10,718 |
| 4 | mastodon.social | 200 | 24,705 |
| 5 | public.api.bsky.app | 403 from Bluesky itself (HTML page), not the proxy | 2,334 |
| 6 | www.reddit.com | refused by network policy, as intended | 0 |
| 7 | api.stackexchange.com | refused by network policy, as intended | 0 |

## Were the first run's quotes exact?

All three Hacker News quotes from the first run (taken through WebFetch's summarizer) appear word for word in the raw comment text. Two are cut from longer sentences. Three of three is too few to trust the summarizer in general; the weekly run reads raw text instead.

## Usage (measured)

| Measure | This run | First run (built-in environment, WebFetch) |
| --- | --- | --- |
| Wall clock (session result) | 162 s | 153 s |
| Turns | 31 | 42 |
| Source requests in the pass | 15 curl (4 failed: unencoded `>` in a filter) | 6 searches + 8 reads |
| Opus 5.5: cache read / cache write / uncached input / output | 2,458,679 / 115,870 / 48 / 13,415 (thinking 4,269) | 908,396 / 74,080 / 20 / 14,031 |
| Haiku 5.5 (WebFetch summarizer) | none | 308,830 in / 7,664 out |
| API list-price equivalent, as the session reports it (not billed on Max) | $1.69 | $1.09 |
| Plan meter, 5-hour window, start then end | 0.01, then 0.02 | 0.26, then 0.27 |
| Plan meter, 7-day window, start then end | 0.42, then 0.42 | 0.41, then 0.42 |

Raw JSON goes straight into the main model's context, so cache reads were 2.7 times the first run's. The weekly run should cut API responses down with `jq` to the fields it needs (text, author, time, link) before reading them. That is a guess at the cause, not measured.

## What the pass found

8 pieces of evidence, all Hacker News, each checked by the run as a substring of the raw `comment_text`. Grouped:

1. AI design and coding tools drift from the existing design system or the approved design: 3 different authors.
2. Turning a design into code loses fidelity, and developers cannot inspect what they need: 3 different authors.
3. Product designers cannot land full-time work without a following: 1 author.

Full table with quotes, permalinks, dates and authors: project thread "Discovery Kit spike: exact-quote run", 2026-12-16 21:38Z.

## What did not work

- Bluesky refuses unauthenticated search with its own 403. Reading it would need a signed-in account (an app password), which is a decision for Bob.
- Mastodon tag timelines (#figma, #designsystems) gave no usable first-person complaints: job posts, link shares, bots, and toy figures that share Figma's name.
- dev.to and the HN Firebase API were reachable but not used in the pass, so their yield is unknown.
- Authors' roles are only what their comments say.

## Not measured

- One run's own share of the plan (the meter is account-wide and rounded to 0.01).
- A pass sized like a real weekly run.
