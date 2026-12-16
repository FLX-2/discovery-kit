# Brief: Narrated hands (working name)

Draft handed off by the Discovery Kit, 2026-12-16. Guesses are marked (guess). Bob accepts, changes or kills it.
Last changed: 2026-12-16

## The problem

When a computer-use agent works on your machine, you cannot follow it: which app it is in, what it is about to send, whether it is stuck. OpenAI's Skydive (2026-12-14) acts by voice across a Mac, "up to 26x faster" than its earlier computer use (OpenAI's own figure). Under its launch post: "You've opened Pandora's box". (guess) Speed makes this worse: a person can check a slow agent, not a fast one. No time Bob himself lost track of an agent has been recorded yet.

## Who it is for

- (guess) People who have just started letting an agent work on their computer, at the moment it does something they did not expect.
- Bob, who builds with agents daily (Shoji, Job Hunter).

## The bet

If an agent's work is shown as it happens (the app it is in, each step checked off, a pause before anything leaves the machine), then people will let it do more, and stop it less often for the wrong reasons, because what they lack is not control but the ability to follow along. It is the bank-link wait screen, for agents.

Also honest: a flagship design-engineering case study on the interface layer of AI, the line Bob's site leads with ("I give ideas an interface").

## The riskiest assumption

That a third party can read an agent's actions as they happen. Skydive has no developer API (techstartups.com, 2026-12-14). Claude's computer use runs through an API whose actions the caller sees, so it can be built there. (guess) Whether that reaches people who use Skydive is open.

Cheapest test: a spike. A Claude computer-use agent does one real task in a browser; the overlay draws from its action stream. Proves it can be built; does not prove people trust the agent more.
Result: Untested.

Runner-up: platforms draw their own. Skydive already circles controls on screen. Accepted: the case study stands on the interaction design even if a platform ships something similar.

## How we will know

| Measure | Now | Target | Read on |
| --- | --- | --- | --- |
| Times a person stops the agent, with and without the overlay, on the same task | | | After the first test with five people |

## In (the thinnest first version)

One sentence: one task, run by a Claude computer-use agent in a browser, shown twice in a 30-second film, raw and narrated.

## Out

- Hooking into Skydive or any agent without a readable action stream.
- A general agent platform. The overlay only.

## What this product owns

- The moment a person cannot tell what an agent is doing on their computer.
- The agent's action stream, turned into steps a person can read.
- The pause before anything leaves the machine.

## Evidence

- Bet card A, `evidence/measurements/2026-12-16-taste-test-2/bets.md` in FLX-2/discovery-kit (PR 1).
- Bob, 2026-12-16: "\"A\" actually seems kind of cool".
- Posts Bob sent: Matthew Canham (Atlassian) on Skydive; Derrick Choi (OpenAI), Skydive launch; Mohab Marwan, bank-linking wait screen.
