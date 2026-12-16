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

- (none yet)

Dislikes:

- "generic, oversaturated product ideas with little evidence of actual demand" (2026-12-16)

---

<entries start here, newest first>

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

