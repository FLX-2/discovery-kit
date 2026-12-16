# Capability log

What AI could newly do, week by week: one line each, dated, with the primary link. A shift is a release, a new API, or a capability shown working for the first time. Newest run first. Facts only; a person's reaction is quoted exactly, with its link and date, or left out.

Format: `- YYYY-MM-DD · <what became possible, in one line> · <primary link> · seen: <where, with HN points if any>`

<runs start here, newest first>

## Run 2026-12-16 (window 2026-12-02 to 2026-12-16, first run)

- 2026-12-16 · Gemini Live Duplex 1: a voice model that listens, sees (camera or screen) and talks at the same time, so a person can interrupt it and it can interject mid-thought; built on via the Live Interactions API over WebRTC and WebSocket, with async tool calls · https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ · seen: HN 193 points (https://news.ycombinator.com/item?id=50925298)
  - "The duplex model looks like its about $6/hour in practice to run. Which is interesting but IMO really need <$1/hour to open up most people's practical usecases." (https://news.ycombinator.com/item?id=50926173, 2026-12-16)
  - "Separately, I wish it were easy to calculate how much the model would cost to run a call for 30 mins or 60 mins." (https://news.ycombinator.com/item?id=50927897, 2026-12-16)
- 2026-12-16 · Anthropic and Arm widen the Model Hardware Standard: more kinds of physical devices that AI agents can operate (read from the news index summary only; article not opened) · https://www.anthropic.com/news/model-hardware-standard-arm · seen: HN 9 points (https://news.ycombinator.com/item?id=50921499)
- 2026-12-15 · Diffusers.js: image generation and editing (Qwen-Image 2.1, FLUX.3 Klein and others), 5-second video (Wan 2.1) and songs (ACE-Step 1.5) generated in the browser on the user's own GPU through WebGPU; no server, no API key · https://huggingface.co/blog/diffusersjs · seen: HN 4 points (https://news.ycombinator.com/item?id=50908387)
- 2026-12-15 · Google Flow agent, experimental preview for AI Ultra: turns a brief into a finished multi-shot video in one workspace · https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/ · seen: no HN story found
- 2026-12-15 · Phonon: three open text-to-speech models of 12 to 22 MB, small enough to ship inside a web page or app (title only; post not opened) · https://huggingface.co/blog/phonon-small · seen: HN not checked
- 2026-12-14 · Skydive: ChatGPT sees and operates your Mac in real time, from typed or spoken instructions, and you can guide it while it works · https://openai.com/index/meet-skydive · seen: HN 1688 points (https://news.ycombinator.com/item?id=50895017); open-source copies within two days, e.g. Opensky, 404 points (https://news.ycombinator.com/item?id=50920909)
  - "Having an agent be able to use the niche software you actually use on your day to day could be transformative for "normie" jobs." (https://news.ycombinator.com/item?id=50925576, 2026-12-16)
  - "Until the day comes where I can do the equivalent function of Skydive offline, this product category is an absolute non-starter for me." (https://news.ycombinator.com/item?id=50925031, 2026-12-16)
- 2026-12-11 · GPT-6.3 Astra: OpenAI's new flagship; the Responses API takes audio directly, inspects recordings through a video understanding tool, and keeps reasoning toward one goal across many tool calls. Shown by Simon Willison (2026-12-13) making 2D animation and 3D models by writing code plus image generation · https://openai.com/index/introducing-gpt-6-3-astra/ · seen: HN 1777 points (https://news.ycombinator.com/item?id=50857431); "a beast at video creation and 3D modeling", 942 points (https://news.ycombinator.com/item?id=50899404)
  - "As you scroll, snow gets scraped off individual letters and buttons, falls down the page, and accumulates again on whatever it hits next." (https://news.ycombinator.com/item?id=50926248, 2026-12-16)
- 2026-12-10 · Qwen-SVG: an open model that draws in SVG, so the output is editable vector code (repository not opened; read from the HN thread) · https://github.com/QwenLM/Qwen-SVG · seen: HN 767 points (https://news.ycombinator.com/item?id=50837516)
- 2026-12-10 · Search Live answers voice conversations with visual responses, on Gemini 4 Live · https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/ · seen: HN not checked
- 2026-12-10 · SynthID Detector now checks C2PA Content Credentials, and a Verify AI API lets developers ask whether media was AI-made · https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/ · seen: HN not checked
- 2026-12-08 · Nano Banana 3: image generation with precise step-by-step edits and transparent backgrounds, in Search and the Gemini app · https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/ · seen: HN 1317 points (https://news.ycombinator.com/item?id=50810966)
  - "How well does Nano Banana 3 preserve the exact shape of a logo when you ask for those two exports?" (https://news.ycombinator.com/item?id=50819439, 2026-12-09)
  - "Nano Banana 3 is the first one that has successfully generated a realistic wing." (https://news.ycombinator.com/item?id=50814629, 2026-12-08)
- 2026-12-07 · Cohere Transcribe 2 Nano, open speech recognition (Apache 2.0); on 2026-12-08 a 4-bit port of about 290 MB ran real-time transcription inside Mobile Safari on an iPhone (Earshot) · https://simonwillison.net/2026/Dec/8/earshot/ · seen: HN 22 points (https://news.ycombinator.com/item?id=50795981)
  - "I use cohere transcribe all day, every day, for everything." (https://news.ycombinator.com/item?id=50801003, 2026-12-07)
- 2026-12-04 · Qwen 4: open models aimed at running on-device, including Qwen4-35B-A3B · https://huggingface.co/blog/qwen4 · seen: HN 1039 points (https://news.ycombinator.com/item?id=50755448)
- 2026-12-03 · Gemini API: system instructions and tools can change in the middle of a conversation without losing the prompt cache · https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/ · seen: HN not checked
- 2026-12-02 · Dots reach ChatGPT Plus worldwide: a proactive assistant that acts across your apps without being asked · https://openai.com/index/bringing-dots-to-more-people-in-chatgpt · seen: "My OpenAI Dot made a discovery without me asking", HN 818 points (https://news.ycombinator.com/item?id=50768834)
  - "For me having someone do most of the boring work for things like warranty requests, renewing things, researching leases, following up on emails which I forget to reply to, etc is very handy." (https://news.ycombinator.com/item?id=50862997, 2026-12-12)
