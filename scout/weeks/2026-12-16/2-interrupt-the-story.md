# Bet 2: Interrupt the story

## The scout's lines

- Why now: Gemini Live Duplex 1, 2026-12-16 (https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/): listens and talks at the same time, so a listener can cut in mid-sentence and it changes course; built on through the Live Interactions API. Nano Banana 3, 2026-12-08, for a picture of each scene.
- Why it lasts: every better duplex model makes the voice warmer, the timing more natural and the story more coherent; bedtime stories exist in 2028. A better general assistant can tell a story, but not keep one child's world, characters and running jokes from night to night.
- What could kill it: Google adds a story mode to the Gemini app; cost, put by one HN commenter at "about $6/hour in practice" (https://news.ycombinator.com/item?id=50926173, 2026-12-16), about $1.50 for a 15-minute story (guess, from that estimate); or parents not wanting a model talking to their child.
- The film: a child in bed, the story's voice mid-sentence, the child shouts "no, the dragon is scared of the dark!", and the story turns on that line without a pause; the night's picture appears on the wall.

---

# Brief: Interrupt the story

One page. If it grows past one page, something belongs in DECISIONS.md or in the code.
Last changed: 2026-12-16

## The problem

Children interrupt stories: "what if", "no, make it a cat". A book can't follow, and turn-taking voice assistants stop and wait, which breaks the story. (guess: from common experience; not something the scout saw people say this run.) Parents improvise, and run out of energy at 8 pm. (guess)

## Who it is for

- A parent at bedtime, tired, who wants the child to steer a story. (guess)
- The child, aged about 4 to 9, who interrupts. (guess)

## The bet

If a story can be interrupted mid-sentence and follows the child's turn at once, and remembers its characters from night to night, then families will come back to it most nights for a month, because steering is the part children love and no book or turn-taking assistant allows it. (guess)

## The riskiest assumption

That interruption handling is good enough with a child's voice, in a dark room, with half-words and giggles, for the story to feel like it is listening.

Cheapest test: ten recorded bedtime-style interruptions (from consenting families) played into Gemini Live Duplex 1 in AI Studio; count how many the story follows without stopping or talking over the child.
Result:

## How we will know

| Measure | Now | Target | Read on |
| --- | --- | --- | --- |
| Nights used in the first 30 days, per family | | | |

Leave a cell empty until it is measured. Never fill one with an estimate.

## In (the thinnest first version)

- One sentence: start a story by voice, interrupt it anywhere, and tomorrow it picks up the same world.

## Out

- Accounts for children, or anything collected from them beyond the night's story. (guess: a hard line, to confirm with Bob)
- Video or animation: one still picture per night at most.
- Publishing or sharing stories.

## What this product owns

- The bedtime moment, and the child's right to change the story.
- One family's story world: characters, places and jokes that carry over.
- The timing of an interruption: when to yield, when to keep the thread.

Not already built? One HN search ("interruptible bedtime story") found nothing. AI bedtime story apps that generate a story to be read or played back are known to exist and were not checked this run; the difference argued here is live, full-duplex steering.
Closest swipe-file post: Waterllama (make the one moment people repeat every day delightful), with the Skydive feeling of talking to a machine that keeps up.
