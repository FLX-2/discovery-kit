# Spike: one scheduled scouting run (2026-12-16)

What one scheduled cloud run can reach, and what one scouting pass costs on the Max plan.

## How it was produced

- A one-shot scheduled task ("Discovery Kit spike: one scouting run"), created 19:36:53Z, set to run once at 19:40:00Z, fresh session, no connectors, no notifications. It fired at 19:40:36Z and disabled itself (`ended_reason: run_once_fired`). No recurring schedule was created or left running.
- It ran in this project's own environment (the built-in one: limited network, no hosts allowed beyond package registries and GitHub). The account's "Default" environment has an unrestricted network but carries secrets for other projects (`VERCEL_TOKEN`, `SUPABASE_ACCESS_TOKEN` and others), so it was not used for a run that reads untrusted web pages.
- Its prompt: try 14 sources once each with curl and with WebFetch, then one scouting pass capped at 12 web searches and 8 page reads, quotes verbatim with link and date. The prompt is stored on the scheduled task and copied at the end of this file.
- Usage numbers below come from the run session's own `result` and `rate_limit_event` records, read after it finished.

## Usage (measured)

| Measure | Value |
| --- | --- |
| Wall clock (session result) | 153 s |
| Wall clock (`date -u` inside the run) | 19:40:46Z to 19:42:39Z, 113 s, Part A and Part B only |
| Turns | 42 |
| Web searches | 7 (1 test, 6 in the pass) |
| Page reads | 8 (7 WebFetch, 1 `gh api`) |
| Opus 5.5 tokens: cache read / cache write / uncached input / output | 908,396 / 74,080 / 20 / 14,031 (of which thinking 4,578) |
| Haiku 5.5 tokens (WebFetch's summarizer): input / output | 308,830 / 7,664 |
| API list-price equivalent, as the session reports it | $1.09 (not billed: the run drew on the Max plan) |
| Plan meter, 5-hour window, at 19:40:46Z then 19:43:05Z | 0.26, then 0.27 |
| Plan meter, 7-day window, at 19:40:46Z then 19:43:05Z | 0.41, then 0.42 |

The plan meter is account-wide and shows two decimals. Other sessions on the account were open at the same time (this project's coordinator and this thread), so the 0.01 rise on each window cannot be credited to the run alone, and rounding hides anything smaller than 0.01. What the readout supports: the weekly meter read 0.41 when the run started and 0.42 when it ended.

## Reach (measured inside the run)

| # | Source | curl | WebFetch | Notes |
| --- | --- | --- | --- | --- |
| 1 | reddit.com r/UXDesign top.json | refused by network policy | refused: SITE_BLOCKED | |
| 2 | old.reddit.com r/webdev RSS | refused by network policy | refused: SITE_BLOCKED | |
| 3 | hn.algolia.com search API | refused by network policy | worked, live | also accepted search URLs the run built itself |
| 4 | hacker-news.firebaseio.com topstories | refused by network policy | worked, stored copy | copy from 2026-12-16 11:17Z |
| 5 | public.api.bsky.app searchPosts | refused by network policy | error at the site | |
| 6 | api.github.com search/issues | 422 (the URL lacked `is:issue`; my mistake in the list) | "worked" | host reachable; GitHub search later returned mostly bot digests |
| 7 | lobste.rs hottest.json | refused by network policy | refused: robots_disallowed | |
| 8 | dev.to API | refused by network policy | worked, live | |
| 9 | api.stackexchange.com | refused by network policy | refused: SITE_BLOCKED | |
| 10 | mastodon.social tag timeline | refused by network policy | worked, live | |
| 11 | forum.figma.com | refused by network policy | error at the site | search results point here often |
| 12 | medium.com tag feed | refused by network policy | worked, stored copy | copy 3 days old |
| 13 | producthunt.com feed | refused by network policy | worked, stored copy | |
| 14 | indiehackers.com | refused by network policy | worked, stored copy | some posts subscriber-only |

None needed sign-in among those reached. WebSearch worked but returned titles and links only, no snippet text. `gh api` worked.

## What the pass found

7 evidence rows. Only 3 were written in the last 90 days, all Hacker News comments about Figma, from 3 different people, none saying whether the author is a designer. The other 4 were older than 90 days or a search-result title for a page that could not be read. Full table in the run's report: project thread "Discovery Kit spike: one scouting run", 2026-12-16 19:43Z.

## What it means

- **Verbatim quotes are not possible in this environment.** curl, which returns raw text, reached only GitHub. WebFetch reaches 8 of 14 but returns a model's summary of the page, so a quote from it cannot be checked word for word. That breaks the brief's own rule ("Quote them, with the link and the date").
- **WebFetch enforces terms for us.** It refused Reddit and Stack Exchange outright and honoured Lobsters' robots.txt. Those refusals line up with the rule "never collect a source against its terms".
- **Stored copies up to 3 days old** are fine for a weekly scout.
- **The scheduling mechanics work.** One-shot fired on time (36 s after the set minute), ran unattended, disabled itself. Each run opens its own thread in this project and resolves it.
- **One pass is thin.** 3 usable quotes from about 2 minutes of work. A useful weekly pass needs either more reads per run or raw access to a few good sources, which changes the cost.

## Not measured

- The plan cost of one run on its own (the meter is shared and rounded).
- Whether WebFetch's quotes match the original text.
- Reach from an environment that allows specific hosts. Creating one needs Bob's approval on a prompt, which waits for him.
- A run larger than 6 searches and 8 reads.

## The run's prompt

Stored on the scheduled task (`trig_01XFLQPtgvEFdxrM5BHnwx79`, disabled). Summary: test reach of the 14 URLs above with curl and WebFetch, one request each, no workarounds; then at most 12 web searches and 8 page reads for first-person complaints from the last 90 days by product designers, design engineers and front-end developers; up to 10 verbatim quotes with link, date, place and route; group into at most 3 candidate problems with counts; no pushes, PRs, messages or schedule changes.
