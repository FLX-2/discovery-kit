# Scout run 2026-12-16

The first run, one-off. Window: 2026-12-02 to 2026-12-16 (first run: the last 14 days).

Started: 2026-12-16 23:40:39 UTC. Ended: 2026-12-16 23:46:05 UTC.

## Requests

27 of 30 allowed, curl only, User-Agent `discovery-kit-scout/0.1`. Every request answered 200; none failed.

| Host | Requests | What for |
| --- | --- | --- |
| openai.com | 1 | news RSS |
| blog.google | 2 | AI RSS; the Gemini Live Duplex 1 post |
| www.anthropic.com | 1 | news index |
| simonwillison.net | 1 | Atom feed |
| huggingface.co | 3 | daily papers API; blog feed; the Diffusers.js post |
| hn.algolia.com | 19 | 8 shift searches, 1 sweep of stories over 250 points in the window, 4 comment pulls on one story each, 6 "already built" searches |
| GitHub | 0 | not read this run |

Mistakes, so the next run avoids them: the first three HN searches (Skydive, GPT-6.3 Astra, Gemini Live Duplex) used a date filter a year too early (2025-12-02); their results still covered the window, but they held some older hits. One comment pull went to "Rex is now available to everyone", which turned out to be a terminal app, not an AI shift. Wasted.

## Bets, in rank order

1. **Spare part** (`1-spare-part.md`): photograph a broken plastic part next to a coin and get a printable model that fits. Ranked first because a phone photo turning into a real object in your hand is the Proxima-1 feeling, in a moment everyone has had.
2. **Interrupt the story** (`2-interrupt-the-story.md`): a bedtime story a child can interrupt mid-sentence, which turns on their line and remembers its world the next night. Second because the film is strong, but the cost per night and a platform story mode are real threats.

Only two survived. No third was forced.

## Candidates cut

1. Spotter (a full-duplex voice that watches your set through the phone camera and cues you mid-rep): Gemini Live Duplex 1 "keeps watching even while it speaks" out of the box, so a better general model makes it unnecessary; the only thing left is Blueprint, already shown as taste test 2's bet D. HN search ("AI spotter real time form feedback camera"): no match.
2. Footage to case study (Astra's video understanding tool turns a screen recording of a build into a case study with every claim pointing to a timestamp): fails the swipe-file test: a tool for designers' portfolios, not an ordinary moment, and no post in the swipe file is close. The HN search found nothing built.
3. Tempo (a running soundtrack generated in the browser that follows your pace, from Diffusers.js): the why-now does not hold. Diffusers.js composes songs (ACE-Step 1.5); nothing in the post shows music made live fast enough to follow a pace. HN search: no match.
4. Show me (highlight a paragraph and get a short animated explainer written as code by Astra): already built: "AI that generates 3blue1brown-style explainer videos", 2025-01-03 (https://news.ycombinator.com/item?id=42590290), and X-Pilot, code-driven course videos (https://news.ycombinator.com/item?id=46705382).
5. Cut me off (a job-interview rehearsal that interrupts like a real interviewer, on Gemini Live Duplex 1): Google's own launch post offers "Pressure-test a rough pitch" in AI Studio, so the platform ships it; and interview practice is the crowded, generic kind of idea Bob turned down.
6. Over my shoulder (a design critique partner that watches your screen and speaks up while you work): the same launch post offers "share your screen for live feedback" in AI Studio. Platform feature.
7. Agent film (Skydive plus an agent that records a 30-second film of what it did): too close to taste test 2's bet A, Narrated hands, which is on the "Do not repeat" list.
8. Clean whiteboard (a photo of a whiteboard becomes editable vector art, from Qwen-SVG): why-now not verified. The repository was not opened, and the HN thread shows it drawing from text prompts, not from photos.
9. Private ears (a web page that transcribes and answers you with nothing leaving the phone, from Transcribe 2 Nano in Mobile Safari and Phonon's 12 MB voices): too close to taste test 2's bet E, Ask my work, in its form, and a note app in its moment; no "wish I'd thought of that".

## Not checked

- Gemini Agent (HN 633 points, 2026-12-14), Gemini Transcribe 1, Gemini Decision 2, Gemini 4 Live Translate, Muse Video 2 and Muse Image 2, Kling 4.5, DeepSeek-v4.1-Flash, Perplexity's "Browser in the Agent API" and openpilot 1.0 appeared in Hacker News listings or comments but were not read, so they are not in the log. Gemini Titanium (cyber defence) was left out as outside Bob's area.
- Hugging Face daily papers were read; none was logged. The most upvoted (360°-JEPA, HiDream Video, Just-in-Time Worlds) had no public demo the scout could check, and none paired with an ordinary moment.
- Anthropic articles beyond the index page; the Model Hardware Standard line is the index summary only.
- Qwen-SVG's repository, Phonon's post, Search Live, SynthID and the Gemini API post: titles and feed summaries only. HN not checked for four of the fifteen shifts.
- Prices: Astra's API price; the $6/hour duplex figure is one commenter's estimate.
- Whether Astra's 3D output is accurate to the millimetre; text-to-CAD products (Zoo, Adam) and AI bedtime-story apps, named from memory, not searched.
- GitHub releases and changelogs (a listed source) were not read this run.
- Nothing on any page asked the scout to do anything. The Diffusers.js post tells developers to point their coding agents at its AGENTS.md; that is advice to its readers, and was not followed.

## How Bob answers

For each bet: take it into the Product Kit, or not, with one line on why. His reasons go into `../../swipe-file.md`.

| Bet | Take it? | Why, in one line |
| --- | --- | --- |
| 1. Spare part | | |
| 2. Interrupt the story | | |
