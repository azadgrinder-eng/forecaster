# Research brief: Will Google have the top LiveBench "Coding Average" model on Dec 31, 2026?

**Data caveat.** Every direct page fetch failed: the proxy refused livebench.ai, livebench.github.io, benchleader, Google Cloud docs and VentureBeat. So I never saw the live leaderboard. Everything below comes from search-result summaries, mostly third-party aggregators, and they disagree with each other. A forecaster should check the official table directly if possible.

---

## 1. Resolution mechanics

- **YES condition:** On Dec 31, 2026, the #1 model on LiveBench.ai, sorted by "Coding Average", must be a Google model (Gemini, and probably Gemma or other Google/DeepMind models). The market closes 2026-12-31 15:00 UTC, so the deciding snapshot is presumably whatever the site shows around then.
- **Who decides:** The market operator, reading livebench.ai. LiveBench itself is run by the Abacus.AI/NYU team behind the original paper.
- **Edge cases and ambiguities:**
  1. **Which version of the site counts.** LiveBench 1.0 was reportedly frozen on June 25, 2026 (BenchLeader, Nov 2026). LiveBench 2.0, a long-horizon agentic relaunch, reportedly first released 2026-10-14 with 471 tasks in 7 suites, including a "Coding" suite of 29 bug-fix tasks taken from real merged PRs (vakati-tech, LiveBench 2.0 explainer). The question says "Coding Average", which was the 1.0 column name. If the 2.0 default view labels the column differently ("Coding" or similar), the resolver will most likely use the 2.0 coding column. If 1.0 is still reachable and frozen, its leader is fixed. One aggregator lists a 1.0 leader of Claude Sonnet 5.5 (max) at 91.4, which would mean NO.
  2. **Ties and effort variants.** The leaderboard lists effort settings separately (e.g. "xhigh", "max"). The top single row decides. Ties are unaddressed.
  3. **Small, noisy suite.** With about 29 coding tasks, one task is worth roughly 3.4 points under binary scoring. Gaps under 1 point between leaders are within noise, and re-runs or rescoring could flip the order.
  4. **Listing lag.** New models are added days to weeks after release. A model released in late December may not appear by Dec 31.
  5. **Score scales differ by snapshot.** One aggregator reports 97.7 for the top model, while others put the top in the low 90s. The scoring may have changed or the sources may be mislabeled.

## 2. Reference classes and base rates

1. **Share of time Google has led LiveBench coding since 2024.** This is low. Leaders have mostly been Anthropic (Claude 3.5 Sonnet in 2024, Claude 4.x/5.x at times) and OpenAI (o1, o3-mini, o3/o4-mini, GPT-5 and Codex variants in 2025, GPT-5.2-Codex at 83.6 in an older snapshot). Gemini 2.5 Pro was near the top briefly in spring 2025. Gemini 3 Pro Preview High scored 74.60, behind Claude Sonnet 5 xHigh at 78.57 and GPT-5.2-Codex at 83.6 (LiveBench snippet, via search). A later snippet has Gemini 3.5 Flash High at 78.18. My rough estimate from memory, not a verified count: Google held #1 on coding for about 5–15% of the time from 2024 to mid-2026. This is the weakest-sourced number in the brief.
2. **Whether the leader one month out is still the leader at the target date.** Frontier labs release often (each of the three shipped a frontier model between Oct 13 and Nov 18, 2026). Over 2024–26, the LiveBench coding #1 changed roughly every 1–3 months. So for a ~29-day window, the chance the current leader keeps #1 is roughly 55–75%, unless a release lands in the window.
3. **December releases.** Google shipped in December in 2023 (Gemini 1.0, Dec 6), 2024 (Gemini 2.0 Flash, Dec 11) and 2025 (Gemini 3 Flash). OpenAI did too in 2024 (o1/o1-pro, "12 days") and 2025 (GPT-5.2). December is historically an active month for both.

## 3. Current state of the world (most recent first)

- **~Nov 29, 2026:** A third-party tracker of the LiveBench v2 coding board ranks the models: (1) GPT-6.2 Astra (OpenAI), (2) Gemini 4 Carbon (Google), (3) Claude Fable 5.1 (Anthropic), (4) Gemini 4 Neon (Google) (search summary of superindex.app / benchmarklist, updated 29 Nov).
- **Reported LiveBench 2.0 figures (aggregators, Nov 2026):**
  - GPT-6.2 Astra (max): 91.9 coding (BenchLeader, newest result Nov 6)
  - Gemini 4 Carbon: 91.0 coding (also reported as 89.1 elsewhere)
  - Gemini 4 Neon: 89.7 coding, and reportedly the top *overall* LiveBench 2.0 score at 87.4
  - Gemini 4 Argon: 89.7 coding (BenchLeader/Failing Fast; Vellum says 85.7)
  - Gemini 4 Hydrogen: 78.5
  - Claude Fable 5.2 (xhigh): 84.9, reported only by Kingy.ai, probably an overall score
  - An earlier BenchLeader snapshot (data as of Nov 5) has Claude Fable 5.1 at 97.7, Claude Opus 5.5 at 96.3 and GPT-6.1 Sol at 96.0 on "LiveBench 2.0 Coding". This conflicts with the above and may be stale, rescaled or wrong.
  - **Synthesis:** The most consistent picture is OpenAI narrowly first (~91.9) with Google close behind (~91.0, a gap of about 0.9). Anthropic's standing is very uncertain: anywhere from #1 to #3, depending on the snapshot.
- **Dec 1, 2026:** Gemini 4 Argon and Carbon API prices reportedly doubled to $4/$20 per million tokens (nhimg.org). This doesn't matter for the benchmark.
- **Nov 18, 2026:** Google released Gemini 4 Neon at $3/$15. It ranked #1 on the Artificial Analysis Coding Agent Index (58.6). It scored 65.2% on Terminal-Bench 4.1 vs Opus 5.5's 65.8%, and 46.2% on FrontierCode 2.0 vs 47.3% (VentureBeat; Google blog, Nov 2026). One independent KingBench run put Neon 2nd of 18, behind Claude Fable 5.2.
- **~Nov 17, 2026:** OpenAI released GPT-6.2 Astra and Sol. Reception on coding was mixed: Artificial Analysis shows little or no gain over GPT-6 Astra, and some developers complained (Wccftech; Geeky Gadgets; Android Headlines, Nov 2026).
- **Nov 10–12, 2026:** Google released Gemini 4 Carbon and Gemini 4 Hydrogen (tecadmin release table).
- **Nov 9, 2026:** Anthropic released Claude Fable 5.2 and Mythos 5.2. Its LiveBench results weren't published at launch (GPTunnel).
- **Oct 13–14, 2026:** Google released Gemini 4 Argon, and LiveBench 2.0 launched.
- **Sep 24, 2026:** Google DeepMind's Koray Kavukcuoglu said Gemini 4 was in post-training and would ship "as soon as possible" (9to5Google).
- **Unverified rumor:** A Google model nicknamed "Krypton" that would beat Neon has been reported from a single social media post. No date is known (Crypto Briefing; Emergent).
- **Scheduled before Dec 31:** No confirmed model launches. Watch for December release habits (Google, OpenAI), LiveBench monthly updates and new rows, and NeurIPS (early December).

## 4. Drivers and scenarios

**Paths to YES:**
1. The board already shows Gemini 4 Carbon or Neon at #1. Snapshots conflict, and a ~0.9-point gap is small enough that a rescoring or re-run could flip it.
2. Google releases a new model in December (e.g. "Krypton", a Gemini 4 Pro/Ultra, or a Deep Think variant) and LiveBench lists it before Dec 31 above about 92.
3. LiveBench refreshes its questions monthly, and the new task mix favors Gemini, which is already strong on agentic coding indexes.

**Paths to NO:**
1. The status quo holds: GPT-6.2 Astra, or an Anthropic model, stays #1.
2. Claude Fable 5.2 or Mythos 5.2 are scored or re-scored and land at the top. Anthropic historically does well on agentic coding.
3. OpenAI or Anthropic ship something in December, such as a Codex variant or a Fable point release.
4. Resolution uses the frozen 1.0 board, where Anthropic leads.

The key dependencies are the actual current top row, December release timing, and LiveBench's listing lag.

## 5. Signposts

- **The official livebench.ai coding column today.** This matters most. If a Gemini row is #1, YES becomes the base case. If Google is a close #2, the question is near a coin flip that hinges on releases.
- **A Google December launch** with strong agentic-coding numbers (Terminal-Bench, SWE-bench) above Neon's → strongly up.
- **OpenAI or Anthropic December coding releases** (Codex, Fable 5.3) → down.
- **A LiveBench question refresh or rescoring** → more variance, which helps whoever is in second place.
- **Anthropic Fable 5.2 or Mythos 5.2 coding scores appearing** → likely down if they land above 92.
- **Clarification of which column or version** the resolver uses → down if it's 1.0.

## 6. Uncertainties

- I could not view livebench.ai. The current #1 on the coding column is unconfirmed, and aggregators range from 97.7 (Fable 5.1) to 91.9 (GPT-6.2 Astra), with a Gemini model possibly in contention.
- Whether "Coding Average" still exists as a column on LiveBench 2.0, or how the resolver will map it.
- Whether Fable 5.2 and Mythos 5.2 are on the board yet, and how they score on coding.
- Whether Google, OpenAI or Anthropic will release in December, and how quickly LiveBench adds new models.
- The historical base rate in reference class 1 is from memory, not a verified time series.

## Sources
- [LiveBench (official, github.io mirror, via search snippet)](https://livebench.github.io/)
- [LiveBench 2.0 official site (search snippet)](https://livebench.ai/#/)
- [LiveBench 2.0 Coding leaderboard (Nov 2026) – BenchLeader](https://www.benchleader.com/benchmarks/livebench2_coding)
- [LiveBench Coding leaderboard – BenchLeader](https://www.benchleader.com/benchmarks/livebench_coding)
- [LiveBench v2 Coding – SuperIndex](https://superindex.app/benchmarks/livebench-v2-coding-20261106/)
- [Gemini 4 Carbon – SuperIndex](https://superindex.app/models/google/gemini-4-carbon/)
- [LiveBench 2.0 Benchmark Scores – benchmarklist](https://benchmarklist.com/benchmarks/livebench_2/)
- [Gemini 4 Argon – BenchLeader](https://www.benchleader.com/models/gemini-4-argon)
- [Best LLM models for coding – Vellum](https://vellum.ai/best-llm-for-coding)
- [AI coding benchmarks – Failing Fast](https://failingfast.io/ai-coding-guide/benchmarks/)
- [LiveBench 2.0 Explained – vakati-tech](https://www.vakati-tech.ai/topics/livebench-2)
- [Google launches Gemini 4 Neon – VentureBeat](https://venturebeat.com/technology/google-launches-gemini-4-neon-with-opus-5-5-level-coding-performance-at-25-lower-api-token-prices)
- [Introducing Gemini 4 Neon – Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- [Gemini Models (2026) release table – tecadmin](https://tecadmin.net/models/gemini/)
- [Google Gemini Models: Specs, Prices – nhimg](https://nhimg.org/google-gemini-llm-models-guide)
- [Claude Fable 5.2 review – GPTunnel](https://www.gptunnel.ru/en/blog/claude-fable-5-2)
- [How to get Fable 5.2 – Kingy.ai](https://kingy.ai/blog/claude-fable-5-2/)
- [Introducing GPT-6.2 Astra and Sol – OpenAI](https://openai.com/index/introducing-gpt-6-2-astra-sol)
- [GPT-6.2 Astra ARC-AGI-3 / user reception – Wccftech](https://wccftech.com/openais-gpt-6-2-astra-becomes-the-first-model-to-achieve-a-100-score-on-arc-agi-3-while-being-8x-cheaper-than-anthropics-fable-5-2-but-actual-users-are-not-impressed/)
- [Geeky Gadgets on GPT-6.2 extra high](https://www.geeky-gadgets.com/extra-high/)
- [Android Headlines on GPT-6.2](https://www.androidheadlines.com/?p=1325179)
- [Google says Gemini 4 release coming 'as soon as possible' – 9to5Google](https://9to5google.com/2026/09/24/google-says-gemini-4-release-is-coming-as-soon-as-possible/)
- [Gemini "Krypton" rumor – Crypto Briefing](https://cryptobriefing.com/google-gemini-krypton-model-rumor-neon/)
- [New Gemini model rumored to surpass Neon – Emergent](https://emergent.sh/news/new-gemini-model-rumored-surpass-gemini-4)
- [LiveBench GitHub](https://github.com/livebench/livebench)
- [LiveBench paper – arXiv 2406.19314](https://arxiv.org/abs/2406.19314v2)