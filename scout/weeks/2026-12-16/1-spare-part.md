# Bet 1: Spare part

## The scout's lines

- Why now: GPT-6.3 Astra, 2026-12-11 (https://openai.com/index/introducing-gpt-6-3-astra/): keeps reasoning toward one goal across many tool calls, and was shown two days later making 3D models by writing code (https://simonwillison.net/2026/Dec/13/astra-is-a-beast/, HN 942 points). Nano Banana 3, 2026-12-08, for the photo-real preview.
- Why it lasts: the part is written as CAD code, so every better model reads the photo more exactly and writes better geometry; things keep breaking in 2028, and printers keep getting cheaper. A better model does not remove the need for a measured, printable file in your hand.
- What could kill it: a printer maker (Bambu, Prusa) or a parts marketplace ships "photo to part" inside its own app; or photos cannot give dimensions to within a millimetre, even with a coin for scale (guess: the riskiest part).
- The film: a snapped dishwasher-rack clip on the counter next to a coin, one phone photo, a 3D preview turning on screen, the printer running, the new clip clicking into place. Under 40 seconds.

---

# Brief: Spare part

One page. If it grows past one page, something belongs in DECISIONS.md or in the code.
Last changed: 2026-12-16

## The problem

A small plastic part breaks (a rack clip, a knob, a battery cover) and the whole thing becomes useless. Today people search for the part number, buy a whole new appliance, or learn CAD to model it. (guess: from common experience, not from anything the scout saw people say this run.)

## Who it is for

- Someone holding a broken plastic part, who owns or can reach a 3D printer. (guess)
- Later: anyone, with the print sent to a print service. (guess)

## The bet

If a phone photo of a broken part next to a coin becomes a printable model that fits on the first print, then people will print it instead of buying a replacement, because the hard step today is the modelling, not the printing. (guess)

## The riskiest assumption

That a photo, a scale reference and a model's reasoning give dimensions accurate enough to fit on the first or second print.

Cheapest test: ten broken parts from around the house, photographed with a coin, run through Astra writing OpenSCAD; count how many fit after one print and after two. Costs API calls (price not checked this run) and filament.
Result:

## How we will know

| Measure | Now | Target | Read on |
| --- | --- | --- | --- |
| Parts that fit by the second print, out of parts tried | | | |

Leave a cell empty until it is measured. Never fill one with an estimate.

## In (the thinnest first version)

- One sentence: take a photo of the part beside a coin, see the 3D model and its measurements, correct one number if needed, and download the STL.

## Out

- Moving parts, threads and springs: the first version is for simple rigid parts. (guess)
- Ordering prints: the person prints it themselves.
- A parts catalogue or marketplace.

## What this product owns

- The moment a thing breaks and the person decides whether to replace it.
- The photo-to-measurement step, with the scale reference.
- A record of which parts fit, which teaches the next attempt.

Not already built? One HN search ("photo to 3D printable replacement part") found nothing. Text-to-CAD tools are known to exist (Zoo, Adam) but were not checked this run; the difference argued here is a photo of a broken part, not a typed description.
Closest swipe-file post: ThumbLock (one person reworks one everyday moment), with the Proxima-1 feeling of a phone image becoming a real object.
