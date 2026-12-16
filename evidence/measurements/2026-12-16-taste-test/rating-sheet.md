# Rating sheet: ten bets

About 20 minutes. Ten bets for your next project, in a random order. They came from two different methods, and nothing here says which is which. Please rate them before opening anything else in this folder or the project files.

For each bet:

1. **Would you build this next?** 1 = no, 2 = unlikely, 3 = maybe, 4 = probably, 5 = I'd start this week.
2. **Into the Product Kit?** Yes if you would take it in as a bet now. Any number of yeses, including none.
3. **Why, in a few words.** Most useful for 1s and 2s: every reason you give for turning one down goes into `profile.md`, so the next round knows.

Rate the bet, not the writing. Every card uses the same template and roughly the same length.

Fill in the table at the bottom, or just reply in the thread with something like `A4 B2 C5 ... picks: C, F`.

---

## A. Review Clock

**In one line:** A free site and preflight check for Figma plugin authors: how long Community reviews are taking now, and what gets plugins rejected.

**The problem:** Plugin authors submit to Figma Community and wait weeks with no status and automated replies. Some miss the one email asking for a demo video; some are rejected for reasons they say don't apply. The forum fills with threads about plugins stuck in review, answered one at a time.

**Who has it:** Independent Figma plugin and widget authors, including him with True Contrast in review.

**The bet:** If authors can see review times reported by other authors and run a preflight before submitting, then fewer submissions bounce and fewer anxious threads get posted, because what they lack is a sense of normal and the rules up front.

**Riskiest assumption:** Enough authors report their dates to make the clock trustworthy.

**Thinnest first version:** A static page with a form for submit and decision dates, plus a preflight checklist of known rejection reasons.

**Why him:** He is an author in the queue now, so he is the first user, and the others post in one place.

## B. Motion Tokens

**In one line:** A Figma plugin that turns animations made in Figma Motion into per-layer specs and named motion tokens a developer can copy.

**The problem:** Figma Motion lets designers animate on a timeline, but at handoff a developer can't select one layer and read its own values. Named easings like Slow and Gentle aren't plain curves, and exports carry raw values, not tokens. Teams have no agreed way to name motion tokens.

**Who has it:** Designers and front-end developers on teams that took up Figma Motion this year.

**The bet:** If a plugin reads a Motion timeline and outputs per-layer specs plus a motion token set, then teams will ship animations that match the design without a round of guessing, because motion becomes as inspectable as colour.

**Riskiest assumption:** Figma's plugin API exposes enough of a Motion timeline to read it accurately.

**Thinnest first version:** A plugin that lists a selected layer's keyframes and easing as values and exports a tokens file.

**Why him:** Motion, interaction and tokens are all skills he lists, and True Contrast shows he ships plugins that compute what Figma doesn't show.

## C. Read Order

**In one line:** A Figma plugin that shows designers how a screen reader will announce a frame, including reading order, names, roles and missing labels, before any code exists.

**The problem:** Accessibility problems like illogical focus order and unlabeled icons are decided in design but found only after build. Designers rarely use screen readers and have no way to hear their layout. Fixing it later costs engineering time and gets skipped.

**Who has it:** Product designers handing off screens to engineers on teams with accessibility requirements.

**The bet:** If designers can play a simulated screen-reader pass over a frame and fix order and labels in place, then handoffs will carry fewer accessibility defects, because the problem becomes visible at the moment it is cheapest to fix.

**Riskiest assumption:** A plugin can infer reading order and roles from Figma layers accurately enough that designers trust it.

**Thinnest first version:** A plugin that lists the inferred reading sequence of a selected frame, flags unnamed icons, and lets designers reorder and annotate for handoff.

**Why him:** He already ships through Figma Community with True Contrast and pairs accessibility with interface craft.

## D. Problem Ledger

**In one line:** A personal research agent that collects recurring complaints from a chosen niche's forums and communities, clusters them, and cites every source behind each problem.

**The problem:** AI brainstorming produces generic, saturated ideas with no evidence of demand. The real complaints are scattered across threads, issue trackers and reviews. Pulling them together by hand takes too long to be worth doing for each new idea.

**Who has it:** Indie builders, design engineers and small product teams deciding what to build next.

**The bet:** If we build an agent that only surfaces problems with several independent, cited complaints and flags existing solutions, then builders will pick ideas with real demand more often, because evidence replaces invention as the starting point.

**Riskiest assumption:** Public complaints are dense and honest enough to show real, unsolved demand rather than noise.

**Thinnest first version:** A weekly run over a few design-tool communities that writes a cited markdown digest of the top recurring problems, which he uses himself.

**Why him:** It reuses Job Hunter's cite-and-fact-check pipeline and fixes his own stated frustration with idea generation.

## E. Proof Card

**In one line:** A drop-in kit that turns a clickable prototype into a small, real test with task timing, a few follow-up questions and an outcome card ready for a case study.

**The problem:** Most design portfolios stop at a prototype, so the claims in them go unchecked. Running even a light usability test takes setup, recruiting and analysis that solo designers skip. Hiring managers learn to discount the outcome sections.

**Who has it:** Junior and mid-level product designers, bootcamp graduates and design engineers building portfolios.

**The bet:** If we build a one-line embed that records task success and time on any hosted prototype and produces a shareable result card, then designers will attach real outcomes to case studies they would otherwise leave unmeasured, because the cost of measuring drops below the cost of skipping it.

**Riskiest assumption:** Designers can find even a handful of testers once the tooling friction is gone.

**Thinnest first version:** A script tag plus one task definition that logs completions to a free database and renders a static result card, tried first on his own Milemark and Kia prototypes.

**Why him:** He says he is learning to measure what he builds, and most of his own case studies stop at a prototype, so he is the first user.

## F. System Brief

**In one line:** A tool that keeps a compact design-system brief for coding agents current from the Figma library and codebase, and checks agent output against it.

**The problem:** Claude Code and Cursor produce screens that look almost right but use the wrong components and raw values, because the design system isn't in the prompt, or is stale or too big when it is. People hand-write rules files to make up for it.

**Who has it:** Small teams and solo builders who build UI with coding agents on a design system.

**The bet:** If the agent's design-system context is generated from the source of truth and kept small, then generated UI needs fewer corrections, because the agent always sees current tokens and component names.

**Riskiest assumption:** A generated brief measurably beats a hand-written rules file, when Figma's MCP server and paid kits aim at this too.

**Thinnest first version:** A command that writes a short rules file from a tokens file and components folder, tested on ten screens with and without it.

**Why him:** He builds this way daily, and Shoji shows he measures AI output rather than trusting it.

## G. Live Scrim

**In one line:** A browser extension and CI check that finds text sitting on images or video on live sites, tests contrast against every pixel behind it, and suggests the lightest scrim that passes.

**The problem:** Standard contrast checkers compare two flat colours and miss text over photos, gradients and rotating hero images. Content editors swap images after launch, so an accessible page can break without any code change. Teams rarely notice until someone complains.

**Who has it:** Front-end teams and marketing sites whose hero images are managed in a CMS.

**The bet:** If we bring True Contrast's per-pixel check to rendered web pages and pull requests, then teams will catch and fix image-text contrast failures before release, because the check runs where the image changes, not in the design file.

**Riskiest assumption:** Teams care enough about this specific failure to add another check to their pipeline.

**Thinnest first version:** An extension that scans the current page, outlines failing text and copies a CSS scrim, sent to the owners of failing sites from his audit of home pages.

**Why him:** It extends his shipped Figma plugin and his home-page audit into code, where he already works.

## H. Token Diff

**In one line:** A browser extension that lists every colour, spacing, radius and type value on a live page that isn't one of the design's Figma variables.

**The problem:** After a release, designers check the live product against Figma by eye or with overlays, logging mismatches with screenshots. Pixel overlays flag every rendering difference, so the drift that matters, a hard-coded grey or a wrong spacing step, gets buried. The check repeats every release.

**Who has it:** Designers and testers doing design QA on teams with a design system.

**The bet:** If design QA reports mismatches as the token each value should have been, rather than as pixels, then QA passes go faster and developers fix more of what is reported, because each item names its fix.

**Riskiest assumption:** Computed styles map back to tokens reliably, since tokens resolve to raw values in the browser.

**Thinnest first version:** An extension that loads a Figma variables export, scans the current page and lists off-token values by element.

**Why him:** True Contrast reads every pixel behind text; this reads every style on a page, and tokens are a skill he lists.

## I. Open Receipts

**In one line:** An opt-in, anonymised public ledger of Shoji's per-step cost receipts, showing which model choices actually produce accepted changes at the lowest cost.

**The problem:** Developers pick models for AI coding by reputation and benchmarks that do not reflect their real tasks or their bills. Cost and acceptance data sits privately on each machine. Nobody can tell whether a cheaper model for a given step is a false economy.

**Who has it:** Developers who code with AI agents and pay per token, starting with existing Shoji users.

**The bet:** If Shoji users can share receipts with one click into a public dashboard, then they will change their model-per-step choices based on pooled evidence, because real accepted-change costs are more persuasive than leaderboard scores.

**Riskiest assumption:** Enough users will opt in to share receipts, even anonymised, to make the pooled data meaningful.

**Thinnest first version:** A share button in Shoji that posts stripped receipts to a static dashboard grouped by step type and model.

**Why him:** He built Shoji and its receipts, already has its users, and has measured its cost results.

## J. Review Pack

**In one line:** A GitHub check that posts before-and-after screenshots and flags off-system values whenever a designer opens an AI-made UI pull request.

**The problem:** Designers now push UI changes through Claude Code, Cursor and Figma Make. Engineers get extra review cycles on changes that look right but patch symptoms, skip tokens or touch more than intended. Teams adopted the tools before they had a way to review what they produce.

**Who has it:** Product teams where designers have started shipping code, and the engineers who review it.

**The bet:** If designer pull requests arrive with visual diffs, off-system values and a scope summary, then engineers will merge more of them without rework, because review becomes checking pictures and a short list.

**Riskiest assumption:** Teams want designers merging at all, rather than keeping review as the gate on purpose.

**Thinnest first version:** A GitHub Action built on a screenshot script, run on his own repos, then offered to one team.

**Why him:** He is a designer who ships code, and he already has a script that screenshots a running product under real-use conditions.

---

## Your ratings

| Bet | Would build (1-5) | Into the Product Kit? | Why |
| --- | --- | --- | --- |
| A. Review Clock | | | |
| B. Motion Tokens | | | |
| C. Read Order | | | |
| D. Problem Ledger | | | |
| E. Proof Card | | | |
| F. System Brief | | | |
| G. Live Scrim | | | |
| H. Token Diff | | | |
| I. Open Receipts | | | |
| J. Review Pack | | | |

When you're done, open `taste-test/sealed/answer-key.md` in the project files. It says which method made each bet and shows the evidence behind the scouted ones. If seeing the evidence changes a score, note the new number beside the old one: that tells us whether evidence itself sways you, separately from the problems chosen.
