# Taste test 1: scouted bets against a plain brainstorm

Tests the riskiest assumption in `BRIEF.md`: that bets drawn from public conversation and fitted to Bob are ones he rates above what a plain Claude brainstorm gives him.
Run 2026-12-16. Result: **waiting on Bob's ratings.**

## Files

- `rating-sheet.md`: the ten bets, shuffled, unlabelled. Bob rates these first.
- `answer-key.md` and `scouting-ledger.md`: which method made each bet, and the evidence behind the scouted ones. Kept out of this repo, in the project files under `taste-test/sealed/`, until Bob has rated, so the pull request does not reveal them. Added here afterwards.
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
