# Brief: Discovery Kit (working name)

One page. If it grows past one page, something belongs in DECISIONS.md or in the code.
Last changed: 2026-12-16

## The problem

Bob, a product and design engineer, struggles to find problems worth building, and AI brainstorming hands him generic, crowded ideas with no evidence of demand (his words, 2026-12-16). What his portfolio shows (read 2026-12-16): all three case studies (Milemark, Kia K5 display, True Contrast) are independent concepts with no real users, while his own process ends in "Measure" and his About page says he is "learning to measure what I build". (guess) So what is missing is not ideas. It is evidence that real people have the problem, and people he can actually reach to build for and measure. No single time the search went wrong has been described yet, so this section is an assumption.

## Who it is for

- Bob, once a week, between projects or while one is running, deciding what to pick up next.
- (guess, later) Other product and design engineers who need portfolio work with real users. Not in the first version.

## The bet

If a weekly scout keeps a ledger of what people in Bob's field complain about (their own words, with links) and only brings him a problem once several different people have it and he can reach them, then within six weeks of weekly runs Bob will approve at least one bet into the Product Kit that he says he would not have found himself, because evidence and reachability, not the number of ideas, are what his case studies lack.

Also honest: it is for his own use and to show what he can do. It is meant to become a flagship case study, so its own evidence trail is part of the product.

Already doing this job: Reddit pain finders and idea feeds (IdeaBrowser, Eureka Database, Painbase and others on Product Hunt). They serve founders looking for markets: they rank by demand and market size, not by fit with one person's work or by whether he can reach the people. GummySearch, the best known, closed on 2025-11-30 to comply with Reddit's ban on commercial API use. None hands over a framed bet.

## The riskiest assumption

That bets drawn from public conversation and fitted to Bob are ones he rates above what a plain Claude brainstorm gives him. If they are not, the scout is an expensive brainstorm.

Cheapest test: a blind taste test. One scouting pass done by hand with web search produces five framed bets; one plain brainstorm prompt with the same profile produces five more. Shuffled and unlabelled, Bob rates each "would I build this" from 1 to 5 and picks any he would take into the Product Kit. Costs him about 20 minutes. Proves relative quality once; does not prove the weekly loop holds up.
Result: Untested. Waiting on Bob's ratings.

Runner-up: the scout cannot reach its sources cheaply and within their terms. Measured 2026-12-16 from this project's cloud environment: reddit.com, hn.algolia.com and public.api.bsky.app were refused by the network policy; api.github.com answered. Reddit forbids commercial API use (that is what closed GummySearch). Handled by a spike: one scheduled cloud run against an allowed set of sources, measuring what it reached and how much of the Max plan's usage one run takes.
Result (spike, 2026-12-16, `evidence/measurements/2026-12-16-scheduled-run-spike.md`): a one-shot scheduled run worked unattended in 153 s. Raw fetches reached only GitHub; WebFetch reached 8 of 14 sources (Hacker News, dev.to, Mastodon, Medium, Product Hunt, Indie Hackers, GitHub) but returns summaries, so quotes cannot be verified verbatim. Reddit and Stack Exchange are refused. The account's weekly meter read 0.41 before and 0.42 after, shared with other sessions. Partly holds: reach within terms is possible; verbatim evidence is not, yet. Then, from a dedicated environment allowing five public APIs (2026-12-16, `evidence/measurements/2026-12-16-exact-quote-run.md`): curl read Hacker News, dev.to and Mastodon raw, Bluesky refused without sign-in, and 8 quotes were checked word for word. Holds for those sources.

## How we will know

| Measure | Now | Target | Read on |
| --- | --- | --- | --- |
| Bets Bob approves into the Product Kit, out of bets shown | | | Six weeks after the first weekly run |

Leave a cell empty until it is measured. Never fill one with an estimate.

## In (the thinnest first version)

One sentence: once a week Bob gets a pull request with up to three evidence-backed bets, and approving one starts a product repo seeded with the Product Kit spine and that bet as a draft brief.

- A scheduled Claude Code cloud task, weekly, on the Max plan. No API bill.
- `profile.md` (who Bob is, what he has built, what he will not build) and `sources.md` (where to look), both in this repo.
- An evidence ledger in the repo: each problem, each person's words, the link, the date seen. Problems recur across weeks; only those past a threshold become bets.
- A bet is written in the Product Kit's own brief template, guesses marked, with the evidence attached. Dismissing one asks for a reason, which goes into `profile.md`.

## Out

- Continuous or real-time watching. Problems worth a product do not change by the hour, and every run spends the plan's usage.
- Concepts, flows or screens for a bet. The Product Kit does that from the brief; doing it here would be done twice.
- A web app or dashboard. Until the taste test passes there is nothing to design a surface for. It is the likely second slice, and where the case study's design work will show.
- Scraping against a site's terms, or paid data APIs.
- Anyone but Bob.

## What this product owns

- Other people's words about their problems, verbatim, with where and when they were said.
- How a problem builds over weeks: how many different people, in how many places.
- Bob's profile and every reason he gave for turning a bet down.
- The moment: a weekly review of at most three bets, ending in approve or dismiss.
- The handoff: a bet arrives in the Product Kit already framed, with its evidence.
