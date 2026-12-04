# Research brief: Will a Google model be #1 on the Arena text leaderboard (style control removed) on Dec 31, 2026?

**Research limits:** Every page fetch failed (proxy refused). That includes the live leaderboard at arena.ai. All figures below come from search-result summaries of third-party pages and Arena's posts on X. These sources often disagree, so treat exact scores as ±5–10 points. I did not find a direct reading of the leaderboard with style control removed for late November or December.

---

## 1. Resolution mechanics

- **What counts as YES:** On Dec 31, 2026, the #1 model on the Arena text leaderboard is a Google model. Arena was called LMArena until it rebranded on Jan 28, 2026, and now lives at arena.ai. The market title says "Gemini", but the rule says "Google has the top-ranked LLM", so a Gemma model or any other Google model would presumably count.
- **Which view:** The checker must turn on "Remove Style Control". Style control has been Arena's default view since May 2025 (Arena on X, May 2025). In the current interface this toggle seems to be "Adjustments → None", or the URL parameter `scoring=raw` (arena.ai/leaderboard/chat/text?scoring=raw, seen in search results). The default view people usually quote is not the one that resolves this market.
- **Tie-breakers:** Ranking is by Rank (UB). Rank UB is roughly 1 plus the number of models that are statistically better, so several models can share rank 1 when confidence intervals overlap. Ties go to the higher Arena Score, then more votes, then the earlier release. In practice, the model with the highest raw score among those at rank 1 wins.
- **Timing:** The close is listed as 2026-12-31 15:00 UTC (10:00 AM ET). The market reads whatever the board shows then. Arena updates the board irregularly, about weekly, so the last update before the close may be from mid-to-late December.
- **Edge cases:**
  1. A "preliminary" model with few votes but a high score could rank #1. Carbon was tagged preliminary (±10) on Nov 9.
  2. The interface or toggle could change.
  3. Labeling could be unclear, for example an anonymous or codenamed model.
  4. A model could be deprecated or removed from the board.
  5. Arena could re-baseline its scores. One source claims this happened in July 2026; I could not verify it.

## 2. Reference classes and base rates

1. **How often #1 changes between labs over a month.** Rough history of #1 on the text board:
   - Gemini 2.5 Pro, about March to November 2025.
   - Gemini 3 Pro, around late 2025.
   - Claude Opus 4.6 on top in March 2026 (Arena "March 2026 updates" blog).
   - Claude Fable 5 / Opus 5.5 on top around mid-2026. claude-opus-5.5-high led at **1518 with style control off** and 1509 in the default view on Sept 25, 2026 (VersusApp blog, Sept 2026).
   - Gemini 4 Argon (High) #1 **with style control off at 1532** by Oct 20, 2026 (aggregator summary).
   - Gemini 4 Carbon #1 since its debut in late October / early November.

   That is roughly 4–6 changes of the leading lab in about 20 months, or about one every 3–5 months. A naive chance of a change within a 27-day window is about 15–25%.

   BenchLM counts these changes differently. Its market-share page says the lab holding #1 changed 3 times between Aug 2024 and Nov 22, 2026. Its history page counts 21 changes of #1 model since May 2023, including changes within the same lab (BenchLM, Nov 2026).
2. **Whether new releases take #1 straight away.** New flagship models from a lab usually debut at or near #1 when they are the expected next frontier step: Gemini 2.5, Gemini 3, Opus 4.6, Gemini 4 Argon, Gemini 4 Carbon. Mid-cycle updates and coding-focused models often do not. GPT-6.2 Astra debuted around **#52–57 on text (about 1467)** while placing #3 on Arena's Coding Index (DEV Community, Nov–Dec 2026; Arena on X).

   So the main risk to the leader is a new frontier release from a rival lab, not drift in existing scores.
3. **December release timing.** Labs have often shipped in December: Gemini 2.0 in Dec 2024, and OpenAI's "12 days" events in 2024. That raises the release hazard somewhat. On the other hand, a model released after about Dec 20 may not have enough votes to appear on the board by Dec 31.

## 3. Current state of the world (most recent first)

- **~Dec 1–2, 2026:** Anthropic reportedly pushed back *pre-training* of its next frontier model from November to January, a delay of at least 6 weeks (dev.to and dentro.de roundups, about Dec 1–2, 2026). This makes a new Anthropic frontier model before Dec 31 unlikely. A smaller update, such as an Opus 5.5 point release or a broader Mythos release, cannot be ruled out.
- **~Dec 1, 2026:** Arena posted that GPT-6.2 Sol (Max) ranks #3 on the new Arena 3D leaderboard, with Claude models at the top. That leaderboard is about code and 3D, not text (Arena on X, about Dec 1, 2026).
- **Late Nov / early Dec 2026:** OpenAI released GPT-6.2 Astra and GPT-6.2 Sol. On text, Astra was **57th at 1466.66 on the Nov 22 board, from 5,268 votes**. On Arena's Agent Arena Index it ranked #6 with 1291, and on the Coding Index #3 with 1338 (DEV Community; Arena on X). That puts OpenAI about 60 points behind on text.
- **Nov 22, 2026 (latest snapshot found):** Google held the top three spots: Gemini 4 Carbon (High) **1527**, Gemini 4 Argon (High) **1520**, Gemini 4 Neon **1512**. Claude Opus 5.5 was at about **1507** (4SAPI blog; Arena page snippet; FourWeekMBA). These look like default (style-controlled) figures. One aggregator dated December lists Carbon at 1539, and NanoGPT lists 1526.5, #1 of 427 models.
- **Nov 10, 2026:** Gemini 4 Carbon became generally available (API, enterprise, Ultra). Its standard price of $4/$20 per million tokens started Dec 1 (llm-stats; Atlas Cloud).
- **Late Oct / early Nov 2026:** Arena announced that "Gemini 4 Carbon (High)… landing #1 in Text Arena" at **1528**, with Argon #2 at 1520 (Arena on X; OfficeChai). Gemini 4 Carbon was announced Oct 28.
- **Oct 20, 2026:** Gemini 4 Argon (High) was reported #1 **with style control off at 1532**. This is the only raw-view data point I found showing Google ahead.
- **Claude Mythos 5:** Several aggregators list it with an "Arena Elo 1531" and the label "limited access". Another source says Mythos is **not** on the public Arena board and that its figures actually belong to Claude Fable 5.1 (AI Rank). This is unverified. If a Mythos-class model at about 1531 were on the board, it would be a direct threat.
- **xAI (now reportedly "SpaceXAI"):** Its best text models are far behind. Grok 4.5 is at about 1448 (around #60) and Grok 4.20 Beta at about 1451 (arena.ai snippet). There is no sign that Grok 5 has launched.
- **"Gemini 4 Hydrogen (High)" at 1631:** It appears on one BenchLM category listing. This is unexplained and probably not the overall text board. If it is a real upcoming Google model, it would only help YES.

**Scheduled events before close:** Nothing confirmed. Possible but unconfirmed: further December releases from OpenAI, a point release from Anthropic, or Google releases such as Gemini 4 Hydrogen or a Carbon update.

## 4. Drivers and scenarios

**Paths to YES (Google holds #1):**
- **Things stay as they are.** Carbon or Argon stays on top through Dec 31. In the default view, Google led by about 18–20 points over the best non-Google model (Opus 5.5) as of Nov 22. That is well outside the typical ±5–8 confidence interval for well-sampled models.
- **Google ships again.** If Google releases another model (Hydrogen, a Carbon update), it would most likely debut at or near #1 and strengthen the lead.

**Paths to NO:**
- **Style control flips the order.** This is the main uncertainty. Removing style control has historically *hurt* Claude and *helped* Grok and GPT relative to Claude (Arena on X, July 2025). In September, though, Opus 5.5 scored *higher* raw (1518) than with style control (1509), and Argon's raw score was 1532. If Carbon's raw score is about 1527–1535 and Opus 5.5's raw score is about 1518–1525, Google probably still leads, but by less than in the default view. I could not confirm the current raw-view order.
- **A surprise frontier release from a rival** that debuts above about 1530 raw. OpenAI's latest model is far behind on text. Anthropic's next frontier model is delayed to after January. A smaller Anthropic release, such as a broader Mythos launch or an Opus 5.6, is the most plausible threat.
- **Scoring drift.** A re-baseline or a methodology change at Arena reorders the top.
- **Resolution or interface ambiguity.** The checker uses the wrong view, or a preliminary model with a high score but few votes briefly takes #1.

## 5. Signposts

- **Strongest evidence:** The current arena.ai text board in raw / "remove style control" mode. If Google leads by 10 or more points there, YES becomes much more likely. If a Claude model is within the confidence interval or ahead, the probability falls sharply.
- **Strongly toward NO:** Any announcement from Anthropic of a new Claude (Opus 5.6, Fable 5.x, or a Mythos general release), especially before about Dec 15, so it can gather votes before the close. An Arena post saying "new #1 in Text Arena" for a non-Google model.
- **Moderately toward NO:** A new OpenAI release aimed at chat (not coding or agents), or a Grok 5 launch.
- **Toward YES:** A new Google release such as Gemini 4 Hydrogen, Arena leaderboard updates around Dec 10–24 that still show Google on top, and quiet holiday release schedules.

## 6. Uncertainties

- I could not confirm the current ranking with style control removed. This is the most important unknown.
- The latest dated snapshot I found is Nov 22, so there are about 12 days of possible changes I have not seen.
- Whether Claude Mythos 5 is actually ranked on the public text board, and its raw score.
- What "Gemini 4 Hydrogen" is.
- The exact number of times the leading lab changed, since sources conflict (3 vs 21 depending on how changes are counted).
- Whether Arena will update the board during the last week of December, and how a preliminary model would be treated.
- Possible interface changes to the "Remove Style Control" toggle before the close.

## Sources
- [LMArena Text Leaderboard – llm-stats](https://llm-stats.com/benchmarks/lmarena-text)
- [Best AI Model Right Now? November 2026 Rankings Compared – freakyjolly](https://freakyjolly.com/best-ai-model-leaderboard-november-2026/)
- [LMArena (Arena) Leaderboard 2026 – blocksize.hr](https://ai.blocksize.hr/blog/en/lmarena-arena-ai-leaderboard-human-preference-2026)
- [LMArena Text leaderboard (Nov 2026) – benchleader](https://www.benchleader.com/benchmarks/lmarena_text)
- [LMArena Text Arena: Google's Gemini 4 Carbon… – AGI Hunt](https://agihunt.info/en/p/1a1f09f60916aa49383c1a50f98)
- [LMArena Leaderboard October 2026 – VersusApps](https://www.versusapps.com/blog/lmarena-leaderboard-september-2026)
- [LMArena Leaderboard September 2026 – VersusApp](https://app.versusapp.com/blog/lmarena-leaderboard-september-2026)
- [LMArena (Chatbot Arena) Elo Leaderboard (December 2026) – metatext](https://metatext.io/benchmarks/lmarena-elo)
- [Arena.ai on X – style control default view](https://x.com/arena/status/1923398957964657116)
- [Arena.ai on X – Grok rises, Claude drops without style control](https://x.com/arena/status/1952769863665238383)
- [Arena.ai on X – Gemini 4 Carbon (High) #1 in Text Arena](https://x.com/arena/status/2115495002998751262)
- [Gemini 4 Carbon Tops Text Arena – OfficeChai](https://officechai.com/ai/gemini-4-carbon-tops-text-arena-places-2nd-on-agent-arena/)
- [Gemini 4 Carbon vs Neon – 4SAPI Blog](https://blog.4sapi.com/blog/gemini-4-carbon-argon-neon-arena-comparison)
- [FourWeekMBA – Gemini 4 Carbon / Arena text board (resolution rules context)](https://fourweekmba.com/ai-polymarket-gives-google-87-odds-of-best-ai-model-by-dec-31/)
- [Gemini 4 Carbon Is Out – Atlas Cloud](https://www.atlascloud.ai/blog/tips/gemini-4-carbon)
- [Gemini 4 Carbon – llm-stats](https://llm-stats.com/models/gemini-4-carbon)
- [Gemini 4 Carbon model – NanoGPT](https://nano-gpt.com/models/text/google/gemini-4-carbon)
- [Gemini 4 Neon vs Carbon vs Hydrogen – Van Data Team](https://vandatateam.com/blog/gemini-4-neon-vs-gemini-4-carbon-vs-gemini-4-hydrogen)
- [Claude Mythos: Access, Pricing… – AI Rank](https://airanks.app/articles/claude-mythos)
- [LMArena Leaderboard November 2026 – swfte](https://www.swfte.com/lmarena)
- [Arena.ai on X – GPT-6.2 Sol Arena 3D](https://x.com/arena/status/2127884846815232124)
- [Arena.ai on X – GPT-6 Astra #1 Code Arena](https://x.com/arena/status/2096290434700247250)
- [AGTP on X – GPT-6 Astra release timeline](https://x.com/AGTPinsights/status/2106987764915040440)
- [Arena.ai on X – GPT-6.2 Astra Agent Arena Index](https://x.com/arena/status/2123234410032214464)
- [GPT-6.2 Astra Is #2 on Benchmarks and #57 on Arena – DEV Community](https://dev.to/eristoddle/gpt-62-astra-is-2-on-benchmarks-and-57-on-arena-14b)
- [Text Arena (raw scoring) – arena.ai](https://arena.ai/leaderboard/chat/text?scoring=raw)
- [Arena (AI platform) – Wikipedia](https://en.wikipedia.org/wiki/Arena_(AI_platform))
- [LLM Leaderboard History – BenchLM](https://benchlm.ai/llm-leaderboard-history)
- [LLM Market Share Statistics – BenchLM](https://benchlm.ai/stats/llm-market)
- [March 2026 Arena Updates – arena.ai blog](https://arena.ai/blog/march-2026-arena-updates)
- [LLM Arena Leaderboard 2026 – anotherwrapper](https://anotherwrapper.com/tools/llm-pricing/leaderboards/arena)
- [Your Next Frontier Model Just Slipped Six Weeks – DEV Community](https://dev.to/shivaysinghrajput/your-next-frontier-model-just-slipped-six-weeks-heres-what-to-do-about-it-epk)
- [AI News – December 2026 – dentro.de](https://dentro.de/ai/news/)