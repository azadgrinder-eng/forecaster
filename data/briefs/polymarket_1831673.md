# Research brief: will any model reach a 1600 Math Arena Score (style control off) by Dec 31, 2026?

**Caveat on sourcing:** I could not open arena.ai or any third-party leaderboard page directly; every fetch was blocked by the proxy. All figures below come from search-result snippets and aggregator summaries, and many of them disagree with each other. I don't think the inconsistencies change the overall picture, but the forecaster should treat every exact number as ±5–10 points.

## 1. Resolution mechanics

- **What counts as YES:** any model shows a "Score" of at least 1600 in the "Text Arena | Math" tab at arena.ai/leaderboard/text/math-no-style-control, with style control off, at any point up to Dec 31, 2026, 11:59 PM ET.
- **Time left:** about 29 days from today (Dec 2, 2026).
- **Who decides:** the market operator, by reading the leaderboard. Neither Arena nor a model lab decides.
- **Edge cases and ambiguities:**
  - **Preliminary entries.** Arena shows new models with a "preliminary" tag and wide confidence intervals before they settle. Math is a small sub-category with fewer votes, and recent math entries carry ±16 to ±37 point intervals (e.g. 1541±22, 1519±37). The rules don't exclude preliminary scores, so one briefly displayed preliminary score of 1600+ might be enough. This is the main source of tail risk.
  - **"Reaches at any time" vs. "at check time."** The wording ("reaches at least… by December 31") suggests any time is enough. Whether the market would count a score that was shown and then revised down is not spelled out.
  - **Rescaling.** Arena has changed how it anchors scores before. In 2026 it renamed itself from LMArena to Arena and moved to arena.ai. On Nov 18, 2026 it launched an Agent Arena Index whose anchoring was designed to keep scores stable (Arena blog, Nov 18, 2026). A re-anchoring of the Text/Math scale could move every score up or down at once. I found no sign that a Text re-anchor is planned.
  - **Two different views.** The default math view uses style control, which usually lowers verbose models' scores. The market uses the view with style control off, which tends to sit a few points higher at the top. For example, overall Text in September 2026 showed 1518 with style control off vs. 1509 with it on (VersusApp, Sep 2026).
  - **Outage.** If the leaderboard is temporarily down, the market waits for it to come back. If it is permanently down, the market resolves NO.

## 2. Reference classes and base rates

**A. How fast the top Arena score rises (overall Text, used as a proxy for Math).** Overall dates are from 2025; the 2026 figures are aggregator snapshots, and earlier figures are from my background knowledge.

| Date | Top overall Text score | Notes |
|---|---|---|
| Nov 2025 | 1501 | Gemini 3 Pro launch (Fast Company / OfficeChai, Nov 2025) |
| Dec 21, 2025 | ~1490 | Year-end summary (Powerdrill) |
| Sep 2026 | 1518 (style control off) | VersusApp |
| Oct 2026 | 1524–1532 | Mid-October snapshots, including style control off (VersusApp) |
| Nov 2026 | 1526–1528 | Gemini 4 Carbon (Benchleader / Tokenando snapshots) |

- That works out to roughly +25–35 points per year at the top, or about +2–3 points per month on average.
- Reaching 1600 from about 1540 in Math needs +55–60 points in one month, which is about 20× the average monthly drift.

**B. Biggest single-model jumps over the previous leader.** This comes from background knowledge, not verified this session:
- Gemini 2.5 Pro (March 2025) debuted about 40 points above the previous #1.
- Gemini 3 Pro (Nov 2025) debuted about 17 points above the next model (1501 vs. Grok-4.1-thinking at 1484).
- Most frontier launches since then have added 0–15 points at the top.
- I know of no case since 2024 where the overall #1 rose 55+ points in a single launch.
- Base rate for a 55+ point single-month jump at the top: about 0 cases in roughly 24 months of the post-2024 era.

**C. How the Math top score has moved.**
- An April 27, 2026 Arena post put GPT-5.5 at #3 in Math, about 16 points behind Claude Opus 4.6 (Arena on X, Apr 27, 2026).
- Snapshots from August to November 2026 put the Math #1 between about 1537 and 1541:
  - Gemini 4 Argon (High) at 1537–1538 (Oct 2026 snapshots)
  - Gemini 4 Carbon (High) at 1539 (BenchLM, November snapshot)
  - claude-opus-5-max at 1541±22 in the view with style control off (undated arena.ai snapshot)
- Math leaders have been bunched within about 10 points of each other for months, with no breakaway leader.

## 3. Current state of the world (most recent first)

- **Dec 1–2, 2026:** Testers report Google testing a model, rumored to be "Gemini 4 Helium," on Arena under the checkpoint name "gemini-4-carbon-high." Testers describe it as Flash or Flash-Lite level, meaning a cheap model rather than a frontier one. Google has not confirmed it, and one leaker speculates a release in early December (TestingCatalog; FourWeekMBA; OrcaRouter, ~Dec 1–2, 2026). OrcaRouter notes that as of Nov 19 Google's API lists only gemini-4-carbon, -argon, -neon and -hydrogen.
- **Dec 1, 2026:** Amazon "Ergo 1.0" is listed as released (LLM Gateway timeline). I found no evidence it competes at the top.
- **Nov 22, 2026:** Overall Text top three are Gemini 4 Carbon 1527, Argon 1520 and Neon 1512 (aggregator via search, Nov 22).
- **Nov 18, 2026:** Arena launches the Agent Arena Index; Claude Fable 5.2 (Max) leads at 1448. The new scoring is anchored so that scores stay stable between releases (Arena blog / FourWeekMBA, Nov 18, 2026). This is not the Text/Math board.
- **Nov 13, 2026:** Gemini 4 Carbon takes the lead on MathArena, a separate benchmark, from GPT-6.1 Sol (DEV Community, Nov 2026). Strong benchmark math ability does not necessarily translate into large Arena Math score gains.
- **November 2026:** BenchLM says the Arena Math leader is Gemini 4 Argon (High) at 1537, and its November snapshot section says Gemini 4 Carbon (High) at 1539.
- **Oct 27, 2026:** On the "Mathematical" occupational board, GPT-6.1 Sol (Max) is #1, Gemini 4 Argon (High) is 1538±21, and Gemini 4 Carbon (High) is 1519±37 on only 247 votes (arena.ai snapshot via search).
- **View with style control off (undated, probably Sep–Nov 2026):** claude-opus-5-max 1541±22, claude-opus-5-high 1536±16, gemini-3.7-flash-high 1527±33, claude-fable-5 1525±16 (arena.ai snapshot via search). This is the highest Math score I found.
- **Rumored or unconfirmed December releases:** "GPT-6.2" is mentioned in a startup blog headline, and a "new Opus" is mentioned without details (blog.mean.ceo, Dec 2026). I found no confirmed frontier launch from OpenAI, Anthropic or Google scheduled before Dec 31.
- **Usual December pattern:** labs often ship before the holidays (Gemini 2.0 in Dec 2024, GPT-5.2 in Dec 2025), so one or two frontier releases in December 2026 are plausible.

**Gap to close:** about +59 to +63 points from the best verified Math score (about 1537–1541) to 1600.

## 4. Drivers and scenarios

**Paths to YES (all low-probability):**
1. **A breakthrough frontier model** (e.g. a Gemini 4 Ultra/Pro-class model, GPT-6.5, or a new Claude Opus/Fable) launches in December and debuts more than 60 points above the current Math leader. This would be the largest top-of-board jump since at least early 2025.
2. **Preliminary-score noise.** A new strong model enters Math with few votes and a ±30–40 interval, and its displayed point estimate overshoots to 1600+ for a while. A 1580-level true model could show 1600 with some luck, but nothing near 1580 exists now.
3. **A scale change by Arena.** A re-anchor, a change to the scoring formula, or a change to how the view with style control off is computed inflates all scores. No evidence this is planned.
4. **Resolution or reading error,** e.g. confusing this view with another board such as the occupational "Mathematical" board or an aggregator's figure.

**Paths to NO (the default):**
- Recent top-score progress has been about +2–3 points per month.
- Frontier models are bunched within about 10 points of each other in Math, which suggests the scale is crowding together at the top (score compression).
- The only model currently being tested on Arena appears to be a Flash-tier model.
- December has only about 4 weeks left, and new models need days to weeks of votes before their scores appear.

## 5. Signposts

- **Strongly toward YES:** a surprise frontier launch whose preliminary Math (style control off) score is at or above 1580, or whose overall Text debut is 30+ points above Gemini 4 Carbon (1527). An announced Arena methodology or scale change for Text would also matter.
- **Moderately toward YES:** confirmed December launches of GPT-6.5, Gemini 4 Ultra/Pro or Claude Opus 6 with large claimed jumps in reasoning.
- **Toward NO:** "Helium" launching as a Flash-Lite model, no frontier launch by around Dec 20 (votes need time to accumulate), and new models debuting only 0–15 points above the leader.

## 6. Uncertainties

- I could not confirm the exact current top Math score with style control off or its date. Snapshots range from 1519 to 1541 and conflict with each other.
- I don't know whether preliminary scores would count, or how the market treats a score that is shown and then revised.
- I don't know the actual December 2026 release schedule of the frontier labs. Rumors (GPT-6.2, new Opus, Gemini Helium) are unconfirmed.
- I don't know whether Arena plans any Text scale change before year end.
- Some model names and numbers come only from aggregator sites of uncertain reliability (e.g. Gemini 4 Carbon/Argon, Claude Fable 5.x, GPT-6.1 Sol, claude-opus-5-max). Several sources contradict each other on who leads.
- I could not find the full history of Math-category top scores; it would have to be pulled from the lmarena-ai leaderboard dataset on Hugging Face.

## Sources
- [Best LLM for Math: Text Arena Rankings (arena.ai)](https://arena.ai/leaderboard/text/math)
- [LLM Leaderboard – Math, no style control (arena.ai)](https://arena.ai/leaderboard/text/math-no-style-control)
- [Best LLM for Mathematical Work: Text Arena (arena.ai)](https://arena.ai/leaderboard/chat/text/industry-mathematical)
- [Arena.ai on X: GPT-5.5 ranks #7… Math #3 (Apr 27, 2026)](https://x.com/arena/status/2048794482410422326)
- [LMArena Text leaderboard (Nov 2026) – Benchleader](https://www.benchleader.com/benchmarks/lmarena_text)
- [LMArena Leaderboard 2026 – Tokenando](https://tokenando.ai/benchmarks/lmarena)
- [LMArena (Arena) Leaderboard 2026 – blocksize.hr](https://ai.blocksize.hr/blog/en/lmarena-arena-ai-leaderboard-human-preference-2026)
- [LLM Leaderboard History: Arena Rankings 2023–2026 – BenchLM](https://benchlm.ai/llm-leaderboard-history)
- [Best LLMs for Math — November 2026 – BenchLM](https://benchlm.ai/math)
- [LMArena Leaderboard September 2026 – VersusApp](https://app.versusapp.com/blog/lmarena-leaderboard-september-2026)
- [LMArena Leaderboard October 2026 – VersusApps](https://www.versusapps.com/blog/lmarena-leaderboard-september-2026)
- [Testers Spot 'Gemini 4 Helium' on Arena – FourWeekMBA](https://fourweekmba.com/ai-testers-spot-gemini-4-helium-on-arena-10-days-after-neon/)
- [Early Outputs: Google is testing Gemini 4 Helium on Arena – TestingCatalog](https://www.testingcatalog.com/early-outputs-google-is-testing-gemini-4-helium-on-arena/)
- [Gemini 4 Helium Leak – OrcaRouter](https://www.orcarouter.ai/blog/gemini-4-helium-leak)
- [Gemini 4 Carbon takes the MathArena crown – DEV Community](https://dev.to/delimitter/gemini-4-carbon-takes-the-overall-matharena-crown-from-gpt-61-sol-as-the-first-non-openai-leader-2a12)
- [Introducing the Agent Arena Index – Arena blog](https://arena.ai/blog/introducing-the-agent-arena-index)
- [Claude Fable 5.2 Tops Arena's New Agent Index – FourWeekMBA](https://fourweekmba.com/ai-claude-fable-5-2-tops-arenas-new-agent-index-by-112-points/)
- [Leaderboard Changelog – Arena](https://arena.ai/blog/leaderboard-changelog/)
- [lmarena-ai/leaderboard-dataset – Hugging Face](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)
- [Google's Gemini 3 Becomes Top AI Model On All Major LMArena Leaderboards – OfficeChai](https://officechai.com/ai/googles-gemini-3-becomes-top-ai-model-on-all-major-lmarena-leaderboards)
- [Gemini 3 – Fast Company](https://www.fastcompany.com/91444801/gemini-3-google-ai)
- [Best AI at the End of 2025 – Powerdrill](https://powerdrill.ai/blog/best-ai)
- [March 2026 Arena Updates – Arena blog](https://arena.ai/blog/march-2026-arena-updates/)
- [New AI Models — December 2026 – LLM Gateway](https://llmgateway.io/timeline)
- [New AI Model Releases News – mean.ceo](https://blog.mean.ceo/new-ai-model-releases-news-december-2026/)