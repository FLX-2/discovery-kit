# Brief: Discovery Kit (working name)

One page. If it grows past one page, something belongs in DECISIONS.md or in the code.
Last changed: 2026-12-16 (second framing, after taste test 1)

## The problem

Bob, a product and design engineer, struggles to find problems worth building, and AI brainstorming hands him generic, crowded ideas (his words, 2026-12-16). His portfolio lists seven 2026 projects; four reached real use (Shoji, Blueprint, Job Hunter, True Contrast), and five of seven started from his own friction.

The first framing bet that what he lacked was evidence of demand, and scouted complaints from public forums. Taste test 1 (2026-12-16, `evidence/measurements/2026-12-16-taste-test/`) answered it: ten bets, five scouted and five brainstormed, and he took none: "dont really love any of them. they dont particularly stand out to me". His reason: what stands out are LinkedIn posts that make him think "Wow, i wish i thought of that"; he is "heavily invested in ai as thats the future" and "wouldnt want to invest my time in something that will very soon be obsolete. Figma, for exmaple, is not here to stay."

So the gap is not demand evidence. (guess) It is a steady view of what has only just become possible, and a filter for ideas that will still matter in two years. Complaints look backward: people complain about today's tools, and six of the ten bets were built on Figma, a tool he sees as still central today but less relevant by 2027-2028.

## Who it is for

- Bob, once a week, between projects or while one runs, deciding what to pick up next.

## The bet

If a weekly scout pairs what AI has just made possible (a release, a new API, a capability shown for the first time, each dated and linked) with situations from Bob's life and work, keeps only ideas that get better as models get better, and learns from the posts that made him say "wish I'd thought of that", then Bob will take at least one of its first ten bets into the Product Kit, because what he lacks is a forward view tuned to his taste, not more evidence of today's pain.

Also honest: it is for his own use and to show what he can do, as a flagship case study.

Already doing a near job: AI news digests and launch feeds (newsletters, Product Hunt, Hacker News' Show HN) say what was built, for everyone. Not looked at closely. None says what Bob in particular should build next, or argues why it will last. Closest in his own work: Job Hunter (scheduled runs, an approval queue, nothing claimed without a source).

## The riskiest assumption

That an idea which earns "wish I'd thought of that" can be produced to order at all. Taste test 1 showed that neither scouting nor a brainstorm did it from his portfolio alone.

Cheapest test: taste test 2. Bob sends three to five LinkedIn posts that gave him that reaction. Claude names what they share, then writes five bets the new way, each with its "why now" (the dated capability) and its "why it lasts" (what improves it as models improve). Bob takes any, or none, into the Product Kit. Costs him about 15 minutes. Proves the new framing can hit once; does not prove a weekly run keeps hitting.
Result: run 2026-12-16 from six posts Bob sent; five bets in `evidence/measurements/2026-12-16-taste-test-2/`. Bob, 2026-12-16: "\"A\" actually seems kind of cool" (Narrated hands, an overlay that makes a computer-use agent's work legible). Bob took it into the Product Kit by merging its brief (FLX-2/narrated-hands pull request 1, 2026-12-16 23:27 UTC). Passed, once: the new framing can hit; a weekly run keeping it up is untested.

Runner-up: that "gets better as models get better" can be judged before building. If it cannot, the durability filter is decoration. Accepted for now; each bet must state its argument in one line, so Bob can reject a weak one.

Third: the scout cannot read LinkedIn (no permitted access), so the posts he reacts to reach it only when he forwards them. Accepted: the first version asks for them by hand.

## How we will know

| Measure | Now | Target | Read on |
| --- | --- | --- | --- |
| Bets Bob takes into the Product Kit, out of bets shown | 0 of 10 (taste test 1, old framing); 1 of 5 taken (taste test 2, 2026-12-16) | | Six weeks after the first weekly run |

Leave a cell empty until it is measured. Never fill one with an estimate.

## In (the thinnest first version)

One sentence: once a week Bob gets a pull request with up to three bets, each pairing a newly possible capability with a situation he knows, and approving one starts a product repo seeded with the Product Kit spine and that bet as a draft brief.

- A scheduled Claude Code cloud task, weekly, on the Max plan, in the scout's own environment.
- `profile.md`, plus a swipe file: posts Bob forwards with "wish I'd thought of that", and every reason he gives for turning a bet down.
- A dated log of capability shifts: what became possible, when, the link.
- Each bet in the Product Kit's brief template, guesses marked, with "why now" and "why it lasts".

## Out

- Mining complaints as the main source. Kept only to find people to test with once a bet is taken.
- Bets that only make sense inside a tool Bob expects to matter less by 2027-2028. Figma is still in everyone's workflow and is not banned; it is a time-horizon test ("based on trends, i dont see it being particularly relevant in 2027-2028", 2026-12-16).
- Concepts, flows or screens. The Product Kit does that from the brief.
- A web app or dashboard, until a bet lands. Likely the second slice, and where the case study's design work will show.
- Reading LinkedIn or any source against its terms.
- Anyone but Bob.

## What this product owns

- Bob's swipe file: the ideas that made him say "wish I'd thought of that", and why each turned-down bet missed.
- A dated record of what AI could newly do, week by week.
- The argument for each bet: why now, and why it lasts.
- The moment: a weekly review of at most three bets, ending in take or dismiss.
- The handoff: a bet arrives in the Product Kit already framed.
