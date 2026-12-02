# Research brief: Will eligible AI labs announce solutions to 0 qualifying Millennium Prize Problems in 2026?

*Prepared 2 Dec 2026. Method note: web search worked, but every attempt to open a full page directly (OpenAI, Scientific American, Wikipedia, Waterloo, Kingy, Crypto Briefing) was refused by the network proxy. The facts below come from search-result summaries of the cited pages, not from reading the primary documents in full. Where the summaries disagree, I say so.*

## 1. Resolution mechanics

- **What the question asks.** This is one bracket of a count market. It resolves YES only if the number of distinct qualifying problems with a qualifying announcement by Dec 31, 2026, 11:59 PM ET is **zero**. One qualifying announcement on any one of the five problems resolves it NO.
- **Problems that count.** Birch and Swinnerton-Dyer, Hodge, P vs NP, the Riemann Hypothesis (RH), and Yang-Mills existence and mass gap. **Navier-Stokes is explicitly excluded.** That exclusion was very likely written because of OpenAI's September 2026 Navier-Stokes claim.
- **Who must announce.** An eligible lab (a long list that includes Anthropic, OpenAI and Google, plus anything on the MMLU-Pro leaderboard) or "an official representative of the lab."
- **What the announcement must do:**
  - **Claim a full solution.** It must say the problem "has been solved." Partial results and progress do not count.
  - **Credit the lab.** It must present the solution as "the work of the lab, its researchers, or its models, alone or jointly with outside researchers."
  - Announcements that only credit or congratulate outside researchers who used the lab's tools do not count.
- **No outside confirmation needed.** Clay or any other body does not have to confirm. The primary source is official lab information, but "a consensus of credible reporting may also be used."
- **The key ambiguity.** Does a lab *employee* announcing on a *personal* channel count as an "official representative"? It matters directly here: Anthropic mathematician Levent Alpöge announced an RH proof made with Claude on his own website, and I found no official Anthropic statement (see §3). The rest of the wording points toward counting it:
  - The rules list "its researchers" as acceptable credit.
  - Credible reporting widely headlines it as "Anthropic mathematician proves/claims Riemann hypothesis."
  - It is not credited to an *outside* researcher.
  - The fact that the company has said nothing official is the main argument for NO-qualification. A secondary question is whether Alpöge's wording ("I believe I have a proof…") counts as stating that the problem "has been solved."

## 2. Reference classes and base rates

1. **AI lab claims of a full Millennium solution before 2026: 0.** From 2000 to 2025, no AI lab claimed one. Humans produced one accepted solution in about 25 years (Poincaré, Perelman 2002–03). Clay still lists only Poincaré as solved (Wikipedia, *Millennium Prize Problems*, 2026).
2. **AI lab claims of full Millennium solutions in 2026 so far: 2 events.**
   - OpenAI on Navier-Stokes, Sept 8–9, 2026. Excluded here.
   - Alpöge/Claude on RH (plus GRH for Dirichlet L-functions), Nov 20, 2026. Its eligibility is the crux.
   - So the 2026 rate of qualifying-type claims is roughly 1–2 per year, concentrated in H2. That makes a *new* qualifying claim in the 29 days left plausible but not likely on its own; a rough Poisson estimate at 1–2 per year gives about 8–15%.
3. **Partial or "progress" claims by labs in 2026: at least 4, none of which qualify.**
   - Anthropic, Aug 2026: raised the proportion of zeta zeros known to lie on the critical line from 41.6% to 67.2%.
   - OpenAI, Oct 2026: "quasi-Riemann hypothesis."
   - OpenAI, Sept/Oct 2026: rational Hodge conjecture for CM abelian varieties.
   - OpenAI, Oct 26, 2026: Yang-Mills/QCD *existence* without the mass gap.
   - Labs have repeatedly framed these as partial results, which shows they distinguish "progress" from "solved."

## 3. Current state of the world (most recent first)

- **Dec 1, 2026:** Coverage of the Navier-Stokes plagiarism dispute is still running. Clay lists Navier-Stokes as "Active" (TechNewsReel, Dec 1 2026; search summaries).
- **Nov 25, 2026:** Luke Sernau "with colleagues at Anthropic and Claude" released grh-lean, a much shorter Lean proof of the same theorems: about 76k lines compact, about 300k readable, Apache license. Sources disagree on whether it is an Anthropic release; one says it is on Sernau's personal GitHub and Anthropic had not announced it (OfficeChai, 36Kr, ai-tldr, late Nov 2026).
- **Nov 21, 2026:** The Lean FRO and the Mathlib Initiative put out a joint statement reportedly certifying that the formal statement matches the classical RH and that the proof checks. An MIT mathematician's report says it compiles and an independent checker accepts the exported proof (Kingy; Wikipedia *Riemann hypothesis*; search summaries).
- **Nov 20, 2026:** Alpöge announced a proof of RH and GRH (Dirichlet L-functions) "found with Anthropic's Claude." It was released as about 17 million lines of Lean in about 175k files, with a 4-page note and no conventional paper; a Waterloo page hosts it.
  - Headlines: "Anthropic mathematician proves Riemann hypothesis" (Scientific American) and "Anthropic Mathematician Claims He's Solved the Riemann Hypothesis Using Claude" (Futurism).
  - Nature reports Anthropic did not immediately respond to a request for comment. Andrew Granville criticized the lack of a readable write-up.
  - IBM Think says independent mathematicians have yet to verify it, while Scientific American says it was later verified by independent researchers.
  - Clay still lists RH as unsolved, per one report. A Wikipedia article titled "Alpöge's proof of the Riemann hypothesis" now exists.
- **Nov 10, 2026:** A committee led by David Gross reportedly validated the Lean code for OpenAI's Yang-Mills/QCD existence proof. The mass gap is not proved, and OpenAI does not claim it (pasqualepillitteri.it; OfficeChai).
- **Oct 26–28, 2026:** OpenAI announced machine-checked existence of 4D pure Yang-Mills and QCD, explicitly not the mass gap. It is described as "part of" the Millennium problem, so it is a partial result.
- **Oct 2026:** OpenAI announced the quasi-RH result, which also implies there are no Landau-Siegel zeros. Quanta (Oct 19) called it a weaker version of RH.
- **Sept 30 / Oct 2026:** OpenAI's math catalog included a preprint proving the rational Hodge conjecture for CM abelian varieties, a special case.
  - OpenAI told the New York Times it had made "substantial progress" on a second, unnamed Millennium problem. Linking that to Hodge comes from The Information's anonymous sources and has not been confirmed by OpenAI (Decrypt).
- **Sept 8–9, 2026:** OpenAI claimed a Navier-Stokes solution (finite-time blowup, with Lean). It is excluded from this market. Tristan Buckmaster alleges the method came from him and Alpöge, and a reported 1,000+ mathematicians objected (Washington Post, Sept 9; Quartz).
- **Aug 10–11, 2026:** Anthropic's research post said Claude improved the critical-line zero fraction (41.6% → 67.2%). Anthropic said it does not expect the techniques to lead to an RH proof.
- **Scheduled before Dec 31:** I found no scheduled lab events. A LeftToSolve platform reportedly ran a 24-hour attempt on Birch and Swinnerton-Dyer, but it is not a listed lab and I found no outcome.

## 4. Drivers and scenarios

**Paths to NO** (at least one qualifying problem):
- **The Alpöge RH claim is ruled qualifying.** He is an Anthropic researcher and the work is credited to him and Claude, which matches "its researchers, or its models." Credible reporting broadly frames it as an Anthropic or Claude result, and the rules allow a consensus of credible reporting. This is by far the dominant path.
- **Anthropic officially endorses the proof before Dec 31.** A blog post, executive statement or official social-media post would remove the "official representative" doubt.
- **OpenAI announces a full solution to Hodge or the Yang-Mills mass gap.** OpenAI hinted at "substantial progress" on a second problem, and its release cadence has been about monthly since September.

**Paths to YES** (zero qualifying problems):
- **Alpöge's claim is judged non-qualifying** because:
  - it was a personal announcement, not by an "official representative";
  - Anthropic stays silent or distances itself; or
  - the wording is read as a belief or claim rather than a statement that the problem "has been solved."
- **The proof is retracted or found flawed before resolution.** For example, the Lean statement turns out not to match RH, or an axiom or `sorry` is found. This seems less likely given the Lean FRO/Mathlib certification and the independent short rewrite.
- **No other lab makes a full claim** on Hodge, BSD, P vs NP or Yang-Mills mass gap by Dec 31. OpenAI's recent framing has been carefully partial.

## 5. Signposts

- **Toward NO:**
  - Any official Anthropic blog post, newsroom item or executive post on the RH proof, or Anthropic moving grh-lean to an official repository.
  - Market-operator clarification that employee announcements count.
  - Independent human mathematicians confirming the proof, which would make an Anthropic statement more likely.
  - An OpenAI announcement stating that Hodge or the mass gap is solved.
- **Toward YES:**
  - Anthropic publicly disclaiming the proof as a company result.
  - The operator ruling that only official corporate channels count.
  - A serious flaw found in the Lean statement or its trust base, or a retraction.
- **Wording to check:** Alpöge's exact note wording ("proof" vs "believe") and whether the Waterloo page or the note describes it as Anthropic work.

## 6. Uncertainties

- I could not read primary documents (Alpöge's note, the Waterloo page, the Lean FRO statement, the Anthropic research page, the OpenAI posts) because every direct fetch was blocked. All details come from search-engine summaries, some of them low-quality aggregators (pasqualepillitteri.it, KuCoin, FourWeekMBA, Kingy).
- **Whether Anthropic has made any official statement** since Nov 20. I found none, and Nature reported no immediate comment, but I could not check Anthropic's X account or blog for Nov 21–Dec 2.
- **Verification status conflicts:** Scientific American says independently verified, IBM says not yet.
- **The Wikipedia date conflict:** the Anthropic riemann-zeta page cited on Wikipedia is dated Aug 10, which conflicts with the Nov 20 announcement. It is probably a separate, earlier partial-result page, but I could not confirm that.
- **How the market creator will interpret** "official representative" for employee announcements. I found no clarification.
- **Whether OpenAI's "second Millennium problem"** will become a full-solution claim before Dec 31, and which problem it is.
- Dates differ slightly across sources: Navier-Stokes Sept 8 vs 9–10; Yang-Mills Oct 26 vs 28; Hodge preprint Sept 30 vs October.

## Sources
- [OpenAI says its AI solved Navier-Stokes Millennium Prize Problem (Quartz)](https://qz.com/openai-ai-navier-stokes-millennium-prize-math-090826)
- [On the Navier–Stokes Millennium Prize Problem (OpenAI)](https://openai.com/index/navier-stokes-solution/)
- [OpenAI claims it solved elusive math problem with a $1 million prize (Washington Post, Sept 9 2026)](https://www.washingtonpost.com/technology/2026/09/09/openai-claims-it-solved-elusive-math-problem-with-1-million-prize/)
- [Millennium Prize Problems (Wikipedia)](https://en.wikipedia.org/wiki/Millennium_Prize_Problems)
- [Millennium Prize Problems and AI (Kingy)](https://kingy.ai/millennium-prize-problems-ai/)
- [OpenAI claims substantial progress on second Millennium Prize problem (Crypto Briefing)](https://cryptobriefing.com/openai-hodge-conjecture-math-pushback/)
- [OpenAI Claims Solution to Millennium Prize Problem Amid Plagiarism Allegations (TechNewsReel)](https://technewsreel.com/artificial-intelligence/openai-claims-solution-to-millennium-prize-problem-amid-plagiarism-allegations-2)
- [OpenAI Says It's Made Progress on a Second $1 Million Math Problem (Decrypt)](https://decrypt.co/378551/openai-progress-second-millennium-prize-math-problem)
- [OpenAI says its internal model solved parts of two more Millennium Problems (pasqualepillitteri.it)](https://pasqualepillitteri.it/en/news/21359/openai-millennium-problems-riemann-hodge)
- [OpenAI Proves The Rational Hodge Conjecture For CM Abelian Varieties (OfficeChai)](https://officechai.com/ai/hodge-conjecture-abelian-varieties/)
- [AI proved the quasi-Riemann hypothesis. What happens now? (Quanta, Oct 2026)](https://quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019)
- [An unreleased Anthropic model made progress on one of math's biggest unsolved problems (TechCrunch, Aug 11 2026)](https://techcrunch.com/2026/08/11/an-unreleased-anthropic-model-made-progress-on-one-of-maths-biggest-unsolved-problems/)
- [Anthropic research: Riemann zeta](https://www.anthropic.com/research/riemann-zeta?lid=i2ZReyFoObKpFjCQ)
- [No, AI didn't just solve the thorniest problem in math (Scientific American)](https://scientificamerican.com/article/no-ai-didnt-just-solve-the-thorniest-problem-in-math)
- [What Is The Yang-Mills Theory OpenAI Claims To Have Proven (OfficeChai)](https://officechai.com/ai/what-is-the-yang-mills-theory-openai-claims-to-have-proven-and-what-it-means-for-physics/)
- [OpenAI Yang-Mills proof confirmed, mass gap open (pasqualepillitteri.it)](https://pasqualepillitteri.it/en/news/32547/openai-yang-mills-proof-confirmed-mass-gap-open)
- [Which million-dollar math problem could AI solve next? (Scientific American)](https://www.scientificamerican.com/article/which-million-dollar-math-problem-could-ai-solve-next/)
- [Mathematicians explain how OpenAI solved a Millennium Prize Problem (State Press, Nov 2026)](https://www.statepress.com/article/2026/11/navier-stokes-solution-ai)
- [Alpöge/Claude proof of the Generalized Riemann Hypothesis (U. Waterloo)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
- [Anthropic mathematician proves Riemann hypothesis (Scientific American)](https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/)
- [Claude helped crack the 167-year-old Riemann hypothesis, Anthropic researcher claims (Interesting Engineering)](https://interestingengineering.com/ai-robotics/anthropic-167-year-old-riemann-hypothesis-claude)
- [Levent Alpöge's Claude-assisted Riemann hypothesis proof verified in Lean (Kingy)](https://kingy.ai/blog/levent-alpoge-claude-riemann-hypothesis-proof/)
- [Anthropic mathematician claims AI helped solve a 167-year-old math mystery (IBM Think)](https://www.ibm.com/think/news/anthropic-claude-riemann-hypothesis-math-proof)
- [Mathematicians astounded by AI and human-written proofs of iconic Riemann hypothesis (Nature)](https://www.nature.com/articles/d41586-026-03812-7)
- [Anthropic Mathematician Claims He's Solved the Riemann Hypothesis Using Claude (Futurism)](https://futurism.com/artificial-intelligence/anthropic-riemann-hypothesis)
- [Riemann hypothesis (Wikipedia)](https://en.wikipedia.org/wiki/Riemann_hypothesis)
- [Alpöge's proof of the Riemann hypothesis (Wikipedia)](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis)
- [Anthropic Researchers Use Claude To Shrink Riemann Hypothesis Proof To 76,000 Lines (OfficeChai)](https://officechai.com/ai/anthropic-researchers-use-claude-to-shrink-riemann-hypothesis-proof-from-17-4-million-lines-of-lean-to-76000/)
- [grh-lean: 76k-Line Lean Proof of the Riemann Hypothesis (ai-tldr)](https://ai-tldr.dev/releases/anthropic-grh-lean-short-proof/)
- [Riemann Hypothesis Proof Code Reduced by 99.5% (36Kr)](https://eu.36kr.com/en/p/4085937380043398)
- [Why the legendary Erdős problems are falling to AI (Quanta, Aug 2026)](https://quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803)