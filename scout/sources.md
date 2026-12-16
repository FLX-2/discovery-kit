# Sources

Where the scout reads capability shifts. Primary sources first: the lab or the builder saying what shipped. Hacker News is the cross-check and the place for people's reactions, quoted exactly.

Checked 2026-12-16 from the "Discovery Kit" cloud environment: every row below answered 200 with curl, and its robots.txt allows the path (or the path is an API meant for programs). Bob approved adding openai.com, blog.google, simonwillison.net and huggingface.co to the environment on 2026-12-16.

| Source | URL | What it gives | Terms note |
| --- | --- | --- | --- |
| OpenAI news | https://openai.com/news/rss.xml | Launches and model releases, dated | robots.txt `Allow: /`; a published RSS feed |
| Google AI blog | https://blog.google/technology/ai/rss/ | Gemini and Google AI launches, dated | robots.txt disallows only search paths |
| Anthropic news | https://www.anthropic.com/news | Claude launches (HTML, no feed) | Read the index page once a run |
| Simon Willison | https://simonwillison.net/atom/everything/ | A daily, linked log of what new models and tools can do, often tried by hand | robots.txt disallows only /admin/ and /search/ |
| Hugging Face daily papers | https://huggingface.co/api/daily_papers | Research shown for the first time, with upvotes | Public API; robots.txt `Allow: /` |
| Hugging Face blog | https://huggingface.co/blog/feed.xml | Open model releases | Same host |
| Hacker News (Algolia) | https://hn.algolia.com/api/v1/ | Which launches people noticed (points), and comments to quote | Public API built for this |
| GitHub | `gh api`, raw.githubusercontent.com | Changelogs and releases of SDKs and agents | API use under GitHub's terms |

Not used, and why:

- LinkedIn: no permitted access. Bob forwards posts by hand into `swipe-file.md`.
- Reddit, Stack Exchange, Lobsters: their terms or robots.txt refuse this use (spike, 2026-12-16).
- dev.to, Mastodon, Bluesky: still allowed in the environment from the complaint-mining framing. Not read by the scout now; kept for finding people to test with once a bet is taken.
- WebFetch: in this environment it can reach only the allowed hosts, and it returns a model's summary, so a person's words taken through it are not exact. The scout reads raw text with curl.
