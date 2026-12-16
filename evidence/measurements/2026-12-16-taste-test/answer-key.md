# Answer key: taste test 1

Open this only after rating every bet in `rating-sheet.md`.

| Bet | Method |
| --- | --- |
| A. Review Clock | Scouted |
| B. Motion Tokens | Scouted |
| C. Read Order | Plain brainstorm |
| D. Problem Ledger | Plain brainstorm |
| E. Proof Card | Plain brainstorm |
| F. System Brief | Scouted |
| G. Live Scrim | Plain brainstorm |
| H. Token Diff | Scouted |
| I. Open Receipts | Plain brainstorm |
| J. Review Pack | Scouted |

Shuffle: Python `random.Random(20261216).shuffle` over the five scouted then the five brainstorm cards.

Note on D. Problem Ledger: the brainstorm proposed the Discovery Kit itself. The result is also read without it.

If seeing the evidence below changes a score, write the new number beside the old one in the rating table.

Brainstorm bets (C, D, E, G, I): no evidence was gathered for them. They came from a fresh Claude session with no tools, given `profile.md` and a plain prompt.

Scouted bets (A, B, F, H, J): the evidence ledger follows.

---

# Scouting pass 1: evidence ledger (A Review Clock, B Motion Tokens, F System Brief, H Token Diff, J Review Pack)

Hand-run on 2026-12-16 by Claude, in this project's cloud environment, for the blind taste test in BRIEF.md.

## How it was run, and what it could not reach

- Tools: web search, and a page fetcher that returns a model-written reading of the page. Quotes below are the fetcher's copies of short sentences; they were **not checked against the raw page**, because the cloud network refuses forum.figma.com, reddit.com, news.ycombinator.com, lobste.rs, dev.to, stackexchange, producthunt.com, indiehackers.com, community.webflow.com and Mastodon (measured with curl on 2026-12-16; only api.github.com answered).
- Not used: the built-in browser on Bob's computer (not linked to this thread, and he was away). Reddit, Hacker News, Bluesky, LinkedIn, Discord and Slack communities were not read at all.
- GitHub issues in other people's repositories were not read: this session's GitHub access is limited to Bob's two repositories.
- Searches (8): design tokens drift; AI-made UI looking generic; design QA against Figma; Figma plugin review; AI coding tools ignoring the design system; motion handoff; design-system usage; designers shipping code; Figma Make handoff; missing states in handoff; Claude usage limits. About 25 pages fetched.
- The brainstorm arm's five bets were saved before the scouted bets were written, and Claude had read them. That could have pushed the scouted bets away from the brainstorm's topics.

## Problems that became bets

### Motion values are hidden at handoff (Motion Tokens)

People: 5, Jul to Dec 2026, all on forum.figma.com.
- Brie Bae, 2026-11-03: "But when we hand them off, developers can't click a layer and see its exact motion values." and, 2026-11-09: "when a developer selects a specific layer, they can't see the specs for that layer alone." https://forum.figma.com/share-your-feedback-26/figma-motion-developers-can-t-inspect-animation-values-per-layer-which-makes-design-to-dev-handoff-difficult-59608
- Albin_Brengesjo, 2026-11-16: "I consider it a significant issue that these values aren't accessible in Dev Mode." https://forum.figma.com/ask-the-community-7/understanding-the-values-behind-slow-gentle-etc-60196
- NeoTang, 2026-12-02, same thread: "Slow and Gentle aren't cubic-bezier curves." "Agree that Dev Mode should just surface these."
- MMarinov, 2026-07-07: "When exporting JSON, there are no tokens visible in the JSON file, it's just raw values." https://forum.figma.com/share-your-feedback-26/figma-motion-feedback-55734/index1.html
- vivi danino, 2026-07-09: "what is the correct way to manage easing and time variables in the design system?" https://forum.figma.com/ask-the-community-7/easing-and-timing-variabels-on-a-design-system-55873

Already doing part of it: Dev Mode exports a selected animated layer as React (Motion), CSS or JSON (https://motion.dev/docs/figma). An agent skill, figma-motion-handoff, turns Motion into code (12 installs, first seen 2026-07-14, https://www.skills.sh/joyco-studio/skills/figma-motion-handoff). Neither was seen to give per-layer specs or tokens. Figma staff logged the per-layer request as a feature request on 2026-11-09, so Figma may close the gap itself.
Reach: each person posted in a public thread that is still open.

### Reviewing designers' AI-made code (Review Pack)

People: 4 sources, Oct 2025 to Jul 2026. Articles by practitioners, not complaints in a forum.
- Sam Hinshaw, Plotly, 2025-10-23: "This would either lead to extra cycles of code review or returning a ticket to the backlog for a developer to implement." "LLMs often favor symptom-level changes over root-cause remedies." https://plotly.com/blog/what-i-learned-integrating-designers-wielding-llms-into-our-codebase/
- Ilona Jaudzemyte and Filipe Varela, Automattic, 2026-05-21: "the engineer catches the architectural edge cases the designer didn't see." https://automattic.design/2026/05/21/when-designers-start-building/
- Benjamin Scott, ZURB, 2026-07-18: "Your designers are already pushing code through Make." "Ad hoc adoption is the real threat, not the tools." https://radar.zurb.com/article/the-handoff-just-flipped-and-your-process-didnt
- Atlassian and Gusto have published designer-to-code workflows (titles seen in search, not opened).

Already doing part of it: visual regression services such as Chromatic and Percy (from Claude's knowledge, not checked this pass). A check aimed at designer pull requests was not searched for.
Reach: weak. Authors of company blogs, not people asking for help.

### Figma plugin review limbo (Review Clock)

People: 7 authors, Apr to Nov 2026, plus Bob (True Contrast "in review" on his portfolio). Search returned about 20 separate "stuck in review" threads from 2026.
- Servly, 2026-04-15: "Submitted a plugin for review on April 7th, it's now the 15th and I've heard no feedback or update." https://forum.figma.com/ask-the-community-7/plugin-review-unclear-waiting-periods-53000
- Nur Farhad, 2026-11-11: "I haven't received any email asking for changes." (staff: a request for a demo video had been sent on June 24) https://forum.figma.com/report-a-problem-6/plugin-figgrid-stuck-in-review-for-over-4-months-60008
- sirpooya, 2026-11-01: three plugins in review 2 to 3 weeks, only an automated billing reply from support (fetcher's summary, no exact quote). PatW, 2026-11-02, same thread: a plugin needed for a workshop that week still unreviewed. https://forum.figma.com/report-a-problem-6/three-community-plugins-stuck-in-review-for-2-to-3-weeks-59497
- Mariya Krasheninnikova, 2026-10-23, rejected with "we're not able to approve apps that overlap with native capabilities in the Figma MCP server." and replies "Figma has no native PDF import." https://forum.figma.com/report-a-problem-6/plugin-rejected-for-overlap-with-figma-mcp-server-pdf-import-which-figma-doesn-t-support-natively-59268
- Sargis, 2026-09-21, rejected for an OpenRouter key flow his plugin does not have (fetcher's summary). https://forum.figma.com/report-a-problem-6/figma-has-rejected-your-resource-58220

Already doing it: not searched. Figma itself could fix the cause.
Reach: strong. Same forum, recent, and Bob has the problem himself.

### Live product drifts from the design (Token Diff)

People: 8, May to Dec 2026.
- Nir Blustein, 2026-11-05, asks for a tool that compares a live site or app against its Figma designs to cut manual design QA (fetcher's summary). NorrisFByrd, 2026-11-16: side-by-side check in Dev Mode after each deploy, issues logged with screenshots, about 20 minutes (summary). Aayushi (Figma Ambassador), 2026-11-14: "Figma and CSS are family of sorts but very different." and suggests naming variables with code syntax so mismatches show as wrong tokens. Anton Meledin, 2026-12-10, describes an overlay method and makes MockMatch. https://forum.figma.com/ask-the-community-7/qa-of-the-live-website-app-against-the-figma-designs-after-developer-deployment-59773
- hananurrehman, 2026-05-26: "I catch component height issues very often." alexmedve, 2026-05-27: "Regression tests with Figma designs that change often really are a pain" conrad.braam, 2026-05-27: "the designers are often using a wrong version of the product to base their designs on." https://club.ministryoftesting.com/t/what-is-the-most-time-consuming-part-of-comparing-figma-designs-with-implemented-websites/87431
- JesseHilton, 2026-09-23: "How can I make sure the finished mobile app looks and works like the original Figma design?" https://forum.figma.com/ask-the-community-7/how-can-i-make-sure-figma-designs-match-the-final-mobile-app-implementation-58287

Already doing part of it: MockMatch (overlay extension), DesignQA, OverlayQA (listed on Product Hunt and Indie Hackers, not opened). All seen are pixel overlays; none seen reports by token. Forum "showcase" posts about hard-coded hex values and token drift are many, and most look like makers promoting tools, so the token-drift space is busier than the QA threads suggest.
Reach: good. Two public threads with recent posters.

### Coding agents ignore the design system (System Brief)

People: 3, Apr to Jul 2026, plus several vendor articles.
- Lenin_Aviles, 2026-04-03: "When building UI-heavy applications with Cursor, the LLM has no persistent, structured awareness of your design system." https://forum.cursor.com/t/design-system-interface-for-persistent-llm-context/156605
- seanhoenderdos, 2026-06-01, same thread: "I'm a UX/UI designer and full-stack developer researching this exact AI-assisted frontend gap."
- Dejan Veljanoski, Jul 30 (year not shown): "Every screen Claude or Cursor generated for me looked almost right." "Your design system isn't in the prompt." "When it's fresh, it's too big." https://dev.to/dejan_veljanoski/your-ai-coding-tools-are-ignoring-your-design-system-heres-how-i-fixed-it-161j

Already doing it: crowded. GliaKit (Dejan's paid boilerplate), Figma's MCP server, UXPin, LogRocket and uxdesign.cc guides, design.md conventions.
Reach: moderate.

## Looked at and not made into bets

- Figma Make: credits spent on debugging (Justin Ryea, 2026-04-03; Joan5, 2026-04-08, forum 52607) and no way to move a Make prototype into Figma Design with its interactions (six people Jun 2025 to Jan 2026, forum 41514). Not taken: the fix sits inside Figma's own product.
- Missing loading, empty and error states at handoff: one researcher's post (afoothq, 2026-08-10) and one reply. Too thin.
- Variable usage at scale: posts from 2024 (forum 60839). Too old to count as current.
- Claude Code usage limits draining without explanation: many reports in 2026 (devclass, The Register, MacRumors, dev.to). Not taken: outside the design niche, the cause is on Anthropic's side, and usage monitors already exist.
- AI-made UI looking generic ("AI slop"): many articles, few people asking for a tool. Not taken this pass.
