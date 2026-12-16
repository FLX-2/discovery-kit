# Brief: Discovery Kit (working name)

One page. If it grows past one page, something belongs in DECISIONS.md or in the code.
Last changed: 2026-12-16

## The problem

Bob, a product and design engineer, struggles to find problems worth building, and AI brainstorming hands him generic, crowded ideas with no evidence of demand (his words, 2026-12-16). His portfolio (read in full 2026-12-16) lists seven 2026 projects. Four reached real use: Shoji (open-source desktop app, released 2026-11-02), Blueprint (live web app with a public demo), Job Hunter (his own agent, running every four hours) and True Contrast (in Figma Community review). Three are concepts never tried with people: Milemark, Kia K5 display, Juiced. Five of the seven started from his own friction: he lifts, he pays for AI coding, he built his site, he is job hunting, he rented the car. No case study publishes a number from other people's use; each ends with "Next, I'd test it with..." (guess) So what is missing is not ideas or shipping. It is problems beyond his own life, with evidence that others have them and people he can reach to measure. No single time the search went wrong has been described yet, so this section is still an assumption.

## Who it is for

- Bob, once a week, between projects or while one is running, deciding what to pick up next.
- (guess, later) Other product and design engineers who need portfolio work with real users. Not in the first version.

## The bet

If a weekly scout keeps a ledger of what people in Bob's field complain about (their own words, with links) and only brings him a problem once several different people have it and he can reach them, then within six weeks of weekly runs Bob will approve at least one bet into the Product Kit that he says he would not have found himself, because his own friction is where his ideas come from now, and what his case studies lack is other people who have the problem and can be measured.

Also honest: it is for his own use and to show what he can do. It is meant to become a flagship case study, so its own evidence trail is part of the product.

Already doing this job: Reddit pain finders and idea feeds (IdeaBrowser, Eureka Database, Painbase and others on Product Hunt). They serve founders looking for markets: they rank by demand and market size, not by fit with one person's work or by whether he can reach the people. GummySearch, the best known, closed on 2025-11-30 to comply with Reddit's ban on commercial API use. None hands over a framed bet. Closest in Bob's own work: Job Hunter, an always-on agent that narrows thousands of postings to a short queue he approves, checking every line against his facts. The scout reuses its shape (scheduled runs, an approval queue, nothing claimed without a source); its case study has to say what is new beyond that.

## The riskiest assumption

That bets drawn from public conversation and fitted to Bob are ones he rates above what a plain Claude brainstorm gives him. If they are not, the scout is an expensive brainstorm.

Cheapest test: a blind taste test. One scouting pass done by hand with web search produces five framed bets; one plain brainstorm prompt with the same profile produces five more. Shuffled and unlabelled, Bob rates each "would I build this" from 1 to 5 and picks any he would take into the Product Kit. Costs him about 20 minutes. Proves relative quality once; does not prove the weekly loop holds up.
Result: Untested. Waiting on Bob's ratings.

Runner-up: the scout cannot reach its sources cheaply and within their terms. Measured 2026-12-16 from this project's cloud environment: reddit.com, hn.algolia.com and public.api.bsky.app were refused by the network policy; api.github.com answered. Reddit forbids commercial API use (that is what closed GummySearch). Handled by a spike: one scheduled cloud run against an allowed set of sources, measuring what it reached and how much of the Max plan's usage one run takes.

Third: that Bob builds someone else's problem with the care he gives his own. Every shipped project so far was his own itch. Accepted for now; the taste test shows it partly, since he rates the bets himself.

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
