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

- Ideas that make him think "Wow, i wish i thought of that", the kind he sees on LinkedIn; AI-native work, "as thats the future" (2026-12-16)

Dislikes:

- "generic, oversaturated product ideas with little evidence of actual demand" (2026-12-16)
- Building on tools that may not last: "i wouldnt want to invest my time in something that will very soon be obsolete. Figma, for exmaple, is not here to stay." (2026-12-16)
- Clarified the same day: Figma is not banned. "Its still a crucial part of everyones workflow its just, based on trends, i dont see it being particularly relevant in 2027-2028" (2026-12-16)

---

<entries start here, newest first>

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
Follow-up: the portfolio lists seven works, including Shoji (released, free and open source, a measured result) and Job Hunter (running daily), where BRIEF.md's problem section names three concepts with no real users. That section should be corrected in the brief's own thread; it does not change the test.

## 2026-12-16: The brief is accepted for now, on Bob's temporary go-ahead

Area: scope
Compared: waiting for Bob to read the brief, or accepting it and moving to the taste test
Chosen: accepted provisionally. Bob wrote that he would be away and to "temporarily auto approve all decisions right now". The three open questions below stay open and can change the brief.
Rejected: waiting, because the next step (the taste test) needs nothing from the brief that his answers would change before he rates.
Evidence: `BRIEF.md`
Follow-up: Bob reviews this entry and the two below when back. Open questions: (1) Where did Milemark, Kia K5 and True Contrast come from, and what went wrong finding them? (changes "The problem") (2) Is "worth building" a strong concept, or a product with real users he can measure? (changes the bet and the measure) (3) Which communities and feeds does he actually read? (changes `sources.md`)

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

