# Decisions

The ledger for this product. Newest first. Every thread reads it before working and adds to it through its pull request.

An entry is written when something was chosen over something else: a direction, a layout, a stack, a cut. It records what was looked at, not only what won, so nobody rebuilds a rejected option later.

Rules:

- Add entries. Do not rewrite old ones. To reverse a decision, write a new entry that names the one it replaces.
- "Rejected" keeps the user's own words where there are any.
- A number is measured or it is left out.
- Before proposing options for anything, search this file for the same question.

## Format

```
## YYYY-MM-DD: <the decision, as a sentence>

Area: <brand | layout | interaction | content | architecture | data | scope | release>
Compared: <what was built or laid out side by side, and where: canvas link, `?v=` switch, spike branch>
Chosen: <which, and the reason>
Rejected: <each other option, and why it lost>
Evidence: <screenshots, a measurement, a test result, with paths under evidence/>
Follow-up: <what this commits us to, or what to check later. Omit if none.>
```

## Taste notes

What the user likes and dislikes for this product, in their words. These belong to this product only. Add a line when a pick or a rejection says something general about how this product should look or feel.

Likes:

- Posts that make him think "Wow, i wish i thought of that"; AI-native work, "as thats the future" (2026-12-16). Examples he sent are listed in `evidence/measurements/2026-12-16-taste-test-2/README.md`.

Dislikes:

- Ideas tied to a tool he expects to matter less by 2027-2028, such as Figma. Not a ban: "Its still a crucial part of everyones workflow its just, based on trends, i dont see it being particularly relevant in 2027-2028" (2026-12-16)
- "generic, oversaturated product ideas with little evidence of actual demand" (2026-12-16)

---

<entries start here, newest first>

## 2026-12-16: Bet A, Narrated hands, is handed off as a draft brief

Area: scope
Compared: (a) hand A off as a draft brief, nothing built; (b) build A as a product now; (c) keep A as a signal only
Chosen: (a), Bob on a decision card, 2026-12-16 23:23 UTC. It is the scout's first real handoff, and tests that step before any weekly run exists.
Rejected: (b), because "kind of cool" is interest, not a decision to spend weeks. (c), because the handoff is the one part of this product not yet tried.
Evidence: `handoffs/narrated-hands/BRIEF.md`; `evidence/measurements/2026-12-16-taste-test-2/`
Follow-up: Bob created FLX-2/narrated-hands (private) the same day; this project's GitHub access cannot create repos. Seeded from product-kit `spine/`, brief in its pull request 1. Bob, on the scope: "we're just doing this for testing the discovery kit right? I dont want to muddy this project space up with a completely different product". No threads for it open here; if built, it gets its own project. Whether Bob accepts or kills it there is the first reading of this product's measure.

## 2026-12-16: The bet moves from mining complaints to pairing new AI capabilities with Bob's taste

Area: scope
Compared: (a) keep mining complaints, with a profile that steers away from designer tools; (b) a forward scout: dated capability shifts paired with situations Bob knows, kept only if they improve as models improve, tuned by a swipe file of posts he reacted to; (c) no scout at all: generate only from the swipe file; (d) stop the product
Chosen: (b), taking the swipe file from (c). Taste test 1 took 0 of 10 bets, and Bob's reason points at novelty and staying power, not demand. Brief rewritten; this pull request carries it, and Bob accepts it by merging.
Rejected: (a), because his reason ("something that will very soon be obsolete") is about direction, not steering: complaints describe today's tools, and five of the six Figma-based bets came from the scout. (c), because a swipe file alone gives no "why now", and both arms of test 1 already showed that generating from a profile misses. (d), because the failure was in what the bets aimed at, and the next test costs about 15 minutes.
Evidence: `evidence/measurements/2026-12-16-taste-test/` (pull request 3); Bob, 2026-12-16 21:31 and 21:46 UTC
Follow-up: taste test 2 when Bob's LinkedIn posts arrive. The scout's environment (pull request 2's entry) was chosen for complaint sources; the hosts that report capability shifts (release notes, changelogs) need a fresh look once test 2 passes. Supersedes the riskiest assumption in the entry "The brief is accepted for now".

## 2026-12-16: The scout gets its own environment that reads five public APIs directly

Area: architecture
Compared: (a) a dedicated "Discovery Kit" environment allowing a short list of source hosts, so quotes come from raw text; (b) keep the built-in environment and accept WebFetch's summarized quotes
Chosen: (a). Bob, 2026-12-16 21:13Z, on the recommendation: "go with all your recomendations and continue". Hosts: hn.algolia.com, hacker-news.firebaseio.com (Hacker News), dev.to (Forem API), mastodon.social, public.api.bsky.app (Bluesky). Personal scope, package registries and MCP servers allowed, no variables, no secrets, no setup script.
Rejected: (b) breaks the rule that evidence is quoted, not paraphrased. Left out of (a): reddit.com (bans commercial API use; WebFetch refuses it), api.stackexchange.com (WebFetch refuses it; its owner restricts data use by AI providers, and its API terms were not read), forum.figma.com (terms not found), lobste.rs (robots.txt disallows).
Evidence: `evidence/measurements/2026-12-16-scheduled-run-spike.md`. Terms read 2026-12-16 through WebFetch (summaries): mastodon.social terms of service say "Anyone, or any computer, might access your Content via RSS aggregators and readers"; Bluesky's developer guidelines ban bulk actions that notify users and require deleting content when a user asks; the HN Search API page states no terms.
Follow-up: the project still runs on the built-in environment until Bob selects "Discovery Kit" in Project settings, under Cloud environment. Then one more one-shot run measures raw reach from it. The evidence ledger must remove a quote when its author deletes it or asks (Bluesky guideline).
Note, same day: the bet has since moved to capability shifts (entry above). These hosts were picked for complaints; what carries over is the environment itself, the raw-read pattern and the cost numbers. The host list gets redone for release notes and changelogs.

## 2026-12-16: The spike ran once in the project's own locked-down environment, not the unrestricted Default one

Area: architecture
Compared: (a) the project's built-in environment (network limited to package registries and GitHub); (b) the account's "Default" environment (unrestricted network, holds secrets for other projects); (c) a new environment allowing a few source hosts
Chosen: (a), on Bob's temporary go-ahead ("temporarily auto approve all decisions right now"). It is what a weekly run in this project gets today, and a run that reads untrusted web pages should not sit next to unrelated deploy and database tokens.
Rejected: (b) would have measured reach that the real run should never have, with secrets exposed to whatever the pages say. (c) needs Bob to approve a prompt, and he is away.
Evidence: `evidence/measurements/2026-12-16-scheduled-run-spike.md`
Follow-up: the spike showed raw text reaches only GitHub here, and WebFetch's summaries cannot be quoted verbatim. Next choice for Bob: approve a dedicated "Discovery Kit" environment allowing a short list of sources whose terms permit it (candidates the run could read through WebFetch: hn.algolia.com, dev.to, mastodon.social), or accept summarized evidence and drop the verbatim rule. Recommendation: the dedicated environment, because verbatim quotes are what the brief says this product owns. The one-shot scheduled task is disabled and nothing recurring exists.

## 2026-12-16: The brief is accepted for now, on Bob's temporary go-ahead

Area: scope
Compared: waiting for Bob to read the brief, or accepting it and moving to the taste test
Chosen: accepted provisionally. Bob wrote that he would be away and to "temporarily auto approve all decisions right now". The three open questions below stay open and can change the brief.
Rejected: waiting, because the next step (the taste test) needs nothing from the brief that his answers would change before he rates.
Evidence: `BRIEF.md`
Follow-up: 2026-12-16, after reading the summary of this brief, Bob wrote "go with all your recomendations and continue". The brief stands as written; merging this pull request is still his. Bob reviews this entry and the two below when back. Open questions: (1) After Shoji and Job Hunter, what made finding the next project hard, in one real instance? (changes "The problem"; the case studies already say where each project came from) (2) Is "worth building" a strong concept, or a product with real users he can measure? (changes the bet and the measure) (3) Which communities and feeds does he actually read? (changes `sources.md`)

## 2026-12-16: Discovery stops at a framed bet; the Product Kit does everything after

Area: scope
Compared: (a) the scout writes full concepts with flows and screens; (b) the scout hands over a draft brief plus its evidence; (c) the scout hands over raw signals and Bob frames them himself
Chosen: (b). The Product Kit's entry point is framing a bet, so a bet already in its template, guesses marked, with evidence attached, joins it with nothing done twice. The Product Kit keeps its own rule that Bob accepts the brief.
Rejected: (a) duplicates finding-a-direction and deciding-by-comparison, and concepts made without Bob's reactions are the generic output he asked to avoid. (c) leaves the hardest step, turning complaints into a bet, with Bob.
Evidence: product-kit `README.md`, `project/threads.md`, `skills/framing-a-bet/SKILL.md` (read 2026-12-16)
Follow-up: approving a bet creates a product repo seeded from product-kit `spine/` with the bet as a draft `BRIEF.md` and its evidence under `evidence/measurements/`. The kit is read, never changed, by this product.

## 2026-12-16: Runs on the Max plan's scheduled cloud tasks, weekly (provisional until the spike)

Area: architecture
Compared: (a) Claude Code scheduled cloud tasks on the Max plan; (b) a hosted service calling the Claude API; (c) a local script on Bob's computer
Chosen: (a), weekly. Runs draw on the subscription Bob already pays for, work with the laptop closed, can read and write this repo and open pull requests. Documented limits (code.claude.com/docs/en/routines, read 2026-12-16): research preview; schedules no more often than hourly; 100 scheduled runs per hour per account.
Rejected: (b) adds a per-token bill Bob asked to avoid. (c) stops when the laptop sleeps.
Evidence: network check from this project's cloud environment, 2026-12-16: reddit.com, hn.algolia.com, public.api.bsky.app refused; api.github.com reachable.
Follow-up: the spike measures what one run reaches and how much usage it spends. The environment's network policy will need the chosen sources allowed.

