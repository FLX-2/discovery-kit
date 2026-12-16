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

## 2026-12-16: The taste test reads its result by a rule fixed before any rating

Area: scope
Compared: (a) reading the ratings by feel once they arrive; (b) a rule written down now
Chosen: (b). Scout ahead if scouted bets get more "into the Product Kit" picks and a higher mean; behind or level if the brainstorm matches or beats them on both; mixed otherwise, decided from Bob's reasons. Also read without "Problem Ledger", the brainstorm bet that is the Discovery Kit itself. Made by Claude under Bob's temporary go-ahead ("temporarily auto approve all decisions right now").
Rejected: (a), because with five bets a side any gap can be talked into a win after the fact.
Evidence: `evidence/measurements/2026-12-16-taste-test/README.md`
Follow-up: Bob can change the rule before he rates, not after.

## 2026-12-16: The brainstorm arm is a fresh session with no tools; evidence is shown only after rating

Area: scope
Compared: (a) Claude writes both arms itself; (b) a fresh Claude session with no tools writes the brainstorm arm from the same profile, word for word; and for blinding, (c) cards with their evidence attached, (d) cards alone first, evidence revealed after
Chosen: (b) and (d). (b) keeps the scouting Claude had already done out of the control arm. (d) makes the first rating blind, and an optional second rating after the evidence shows whether evidence itself sways Bob, apart from which problems were picked. Same template and length for all ten; shuffled with a recorded seed. Made by Claude under Bob's temporary go-ahead.
Rejected: (a), because the control would know what the scout found. (c), because quotes and links would mark every scouted card.
Evidence: `evidence/measurements/2026-12-16-taste-test/`, answer key and scouting ledger in the project files under `taste-test/sealed/` until Bob has rated
Follow-up: after Bob rates, move the answer key and scouting ledger into the same folder in this repo and write the result into BRIEF.md.

## 2026-12-16: One profile for every run, written from the portfolio

Area: data
Compared: (a) a profile per run, written into each prompt; (b) one `profile.md` in this repo, read by the scout and any brainstorm, updated by every dismissal
Chosen: (b), as the brief's first version already names it. Written from the portfolio's `content.js`, guesses marked. Made by Claude under Bob's temporary go-ahead.
Rejected: (a), because runs would drift apart and a test between them would be unfair.
Evidence: `profile.md`
Follow-up: the portfolio lists seven works, including Shoji (released, free and open source, a measured result) and Job Hunter (running daily), where BRIEF.md's problem section names three concepts with no real users. Corrected in the brief's second framing (on main, 2026-12-16).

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

