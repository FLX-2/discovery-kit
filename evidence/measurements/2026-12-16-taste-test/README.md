# Taste test 1: scouted bets against a plain brainstorm

Tests the riskiest assumption in `BRIEF.md`: that bets drawn from public conversation and fitted to Bob are ones he rates above what a plain Claude brainstorm gives him.
Run 2026-12-16. Result (2026-12-16, 21:31 UTC): **no bet from either method stood out.** Bob: "looked through the bets, dont really love any of them. they dont particularly stand out to me". No numbers were given.

## Files

- `rating-sheet.md`: the ten bets, shuffled, unlabelled. Bob rates these first.
- `answer-key.md` and `scouting-ledger.md`: which method made each bet, and the evidence behind the scouted ones. Kept out of the repo until Bob had looked at the bets.
- `../../../profile.md`: the one profile both methods worked from.

## Method

1. **Profile.** Written once from Bob's portfolio (eli-dev.vercel.app, `content.js`, read 2026-12-16), guesses marked. Both arms got the same text.
2. **Brainstorm arm.** A fresh Claude session (Opus 5.5) with no tools and no web, given the profile and a plain prompt: brainstorm ideas, pick the best five, write each in the card template, at most 160 words, no links, quotes or invented numbers. Its five cards are used word for word.
3. **Scouted arm.** One hand-run pass by Claude (Opus 5.5): web search plus a page fetcher, about 25 pages, Figma forum, Cursor forum, Ministry of Testing, practitioner blogs. A problem became a bet only with three or more different people, dated 2026 where possible. Five bets written in the same template.
4. **Blinding.** Same template, field order and length (scouted cards 186 to 193 words, brainstorm 184 to 216). Scouted cards carry no quotes or links; evidence is held back until after rating. Shuffled with Python's `random.Random(20261216)`.
5. **Two readings.** First, ratings on the cards alone. Then, optionally, ratings again after seeing the evidence, to separate "better problems" from "evidence sways me".

## How the result will be read

Decided before any rating (recorded in DECISIONS.md, 2026-12-16):

- **Scout ahead:** scouted bets get more "into the Product Kit" picks than brainstorm bets, **and** a higher mean rating.
- **Scout behind or level:** brainstorm bets match or beat scouted bets on both.
- **Mixed:** anything else. Read Bob's reasons before deciding anything.
- Also read with bet "Problem Ledger" left out: the brainstorm came up with the Discovery Kit itself, and Bob may rate it for that reason.

Five against five, rated once by one person, cannot show a small difference. It can show a large one, and Bob's reasons are worth as much as the numbers.

## Known weaknesses

- Claude wrote the scouted cards after reading the brainstorm cards, which may have steered it away from their topics.
- The scouted arm was helped by the brief's own framing (evidence, reachable people); the brainstorm arm saw that only through the profile's guesses.
- Quotes came through a fetcher that relays the page through a model, and were not checked against the raw pages: the cloud network refuses forum.figma.com and most community sites. Reddit, Hacker News, Bluesky, LinkedIn and Discord were not read at all.
- Bob's own communities (open question 3 in DECISIONS.md) are unknown, so the scout looked where Claude guessed.

## Result

Bob looked at all ten and took none into the Product Kit: "looked through the bets, dont really love any of them. they dont particularly stand out to me" (2026-12-16). No ratings were given, so the means are empty.

Read by the rule: picks were 0 scouted, 0 brainstorm. The scout did not come out ahead. The rule's second half (mean rating) could not be read.

What it says about the bet: the riskiest assumption is not supported. As run, scouting public conversation made bets no more wanted than a brainstorm's. It also shows something the test was not built for: neither method made a bet Bob wants, so the gap may sit upstream of the method, in what the profile tells both arms to look for.

What Claude noticed afterwards (guesses, not tested):
- The shared profile steered both arms to tools for designers ("Patterns: tools for designers and builders"). The works on Bob's portfolio that look the most finished, Milemark and the Kia K5 display, are not tools for designers.
- His two live works, Shoji and Job Hunter, solve problems he has himself. None of the ten bets came from a problem he has himself, except Review Clock and Problem Ledger in part.

## Bob's reason (2026-12-16, 21:46 UTC)

"A bet that would stand out for me is hard to define - but sometimes ill see posts on linkedin and think "Wow, i wish i thought of that", im heavily invested in ai as thats the future. i wouldnt want to invest my time in something that will very soon be obsolete. Figma, for exmaple, is not here to stay."

What this does to the brief (Claude's reading, for the brief's own thread to settle):
- The brief bet that evidence of demand and reachable people were what Bob's search lacked. His reason is different: novelty and staying power.
- Mining complaints looks backward. People complain about today's tools, so a pain scout is pulled toward the tools Bob expects to vanish. Six of the ten bets were Figma-based, and five of those six came from the scout.
- A scout that fits him would look forward: what has just become possible with AI, and the ideas that drew the "wish I'd thought of that" reaction, rather than complaint threads.

Clarified by Bob, 22:15 UTC: "I didnt mean to completely ditch the idea of figma by the way. Its still a crucial part of everyones workflow its just, based on trends, i dont see it being particularly relevant in 2027-2028". The filter is relevance in 2027-2028, not "no Figma".
