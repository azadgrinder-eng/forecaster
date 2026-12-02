# Research brief: Will US CPI-U inflation for the 12 months ending December 2026 be above 4.1%?

## 1. Resolution mechanics

- **What counts as YES:** the 12-month change in the all-items CPI-U for December 2026 must be above 4.1% as BLS prints it to one decimal place. A published 4.1% resolves NO. In practice YES needs a print of 4.2% or higher.
- **The index level that decides it:** the December 2025 CPI-U (not seasonally adjusted) is 324.054. BLS says the CPI-U is final when released, so this base will not change (BLS Dec 2025 release, Jan 13 2026; FRED CPIAUCNS).
  - A 4.15% gain on that base is 324.054 × 1.0415 ≈ 337.502.
  - So December 2026 needs a not-seasonally-adjusted (NSA) index of about **337.50 or higher** to round to 4.2%. This is my calculation. BLS computes the change from indexes rounded to three decimals.
- **Timing:** the close time, Jan 13 2027 13:29 UTC (8:29 a.m. ET), sits one minute before what looks like the scheduled 8:30 a.m. release of December CPI. I could not confirm the exact January 2027 BLS date.
- **Who decides:** BLS's official release is the source.
- **Edge case: a government shutdown.** Federal funding runs out on Dec 11 2026.
  - A lapse could stop December price collection. That happened in October 2025: BLS never collected the data and never published an October 2025 index.
  - The rules extend the deadline to the earlier of the data's release or six months after the shutdown ends. They do not say what happens if the December 2026 index is never produced.
  - The November CPI release (Dec 10) comes before the deadline, so it is not at risk.

## 2. Reference classes and base rates

Since December 2025 is fixed, the question comes down to whether the NSA index rises enough between October and December 2026. The October 2026 index is 337.511, which is already +4.15% over December 2025, right on the line.

1. **NSA change from October to December, 2011–2024.** Figures are from BLS/FRED index levels as I remember them, so treat them as approximate.
   - The change was zero or positive in only 2 of 13 years: 2020 (+0.03%) and 2021 (+0.80%).
   - 2024 was −0.02%, which would just miss here. A miss of that size counts as NO.
   - Typical years ran −0.1% to −0.4%. Years when gasoline fell sharply ran −0.6% to −1.1% (2014, 2015, 2018).
   - The reason: November and December seasonal factors take about 0.3–0.35 pp a month off the NSA change compared with the seasonally adjusted (SA) change.
   - **Base rate for "Dec ≥ Oct": about 15%** before using any current information.
2. **NSA change from November to December, 2015–2025.**
   - If the Cleveland Fed's November nowcast is right, December needs about **+0.33% NSA** in a single month (see section 3).
   - In 2015–2025 the November-to-December NSA change never reached that. The largest was 2021 at about +0.31%. Others: 2024 +0.04, 2023 −0.10, 2022 −0.31, 2020 +0.09, 2019 −0.09, 2018 −0.32, 2025 −0.02.
   - **Base rate: 0 of 11.** Reaching +0.33% NSA in December means roughly +0.6–0.7% seasonally adjusted.
3. **Months when gasoline CPI jumps 9% or more.** Examples: March 2022 (+18%), June 2022 (+11%), September 2026 (+9.1%). These happen in only a few percent of months, but in 2026 they have clearly been more common because of the Iran/Hormuz conflict.

## 3. Current state of the world (most recent first)

- **Dec 1–2, 2026 (oil):** Iran's Revolutionary Guards said three tankers struck mines leaving the Strait of Hormuz.
  - Brent rose more than $4 on Dec 1, to about $95. WTI was about $86.6.
  - Both benchmarks fell over November.
  - Analysts described the move as driven by geopolitical risk rather than a real supply shortfall (Business Recorder/Reuters, Dec 2 2026).
- **Dec 1–2, 2026 (Congress):** the Dec 11 funding deadline is close. Lawmakers are "increasingly resigned" to another stopgap but disagree on how long it should run (February vs. March 2027). Thune called the talks "very fluid" (The Hill; NewsLantern, Dec 1 2026). A lapse would be the fourth shutdown of Trump's second term.
- **Nov 29, 2026 (gasoline):** AAA's national average was $3.52, compared with $3.64 a week earlier and **$4.23 a month earlier** (Wisevoter, Nov 29 2026).
  - Prices fell 56¢ in the first 24 days of November, the largest drop on record (CNN, Nov 25 2026).
  - The Thanksgiving Day average was about $3.56 (Daily Caller, Nov 27 2026).
  - November's average was probably around $3.8. If pump prices stay near $3.5, December's average would be about 7–8% below November's, a drag of roughly 0.3 pp on December headline CPI.
- **Nov 27, 2026 (Cleveland Fed nowcast for November CPI):**
  - Headline about **0.00% month over month (SA), 3.79% year over year.**
  - Core about 0.21% month over month, 2.87% year over year.
  - Earlier estimates were higher: 4.25% year over year on Nov 2 and 3.94% on Nov 13 (Cleveland Fed via economyfacts/MacroMicro/bfcfinance, Nov 2026).
  - What this implies for the index (my calculation): November 2025 = 324.122, so 3.79% gives a November 2026 index of about **336.41**. That is about −0.33% NSA from October. December would then need about **+0.33% NSA** to reach 337.50.
- **Nov 10, 2026 (October CPI):**
  - Headline +0.4% SA, core +0.3% for the third month in a row, energy +0.7%, gasoline +1.0%.
  - **NSA index 337.511.** BLS published no 12-month rate because October 2025 is missing.
  - Gasoline was up 37.4% year over year (BLS; FRED; Axios, Nov 10 2026). Some outlets reported an implied "4.1%" annual rate; Vox Luci estimated 3.9% against September 2025.
- **Oct 14, 2026 (September CPI):** headline 3.7% year over year (August: 3.4%), +0.6% month over month. Gasoline +9.1% in the month and +34.2% year over year. Energy +20.4% year over year. Core 2.6% year over year (BLS archive; Fox Business, Oct 2026).
- **2026 NSA index path, January–October** (BBER/UNM table): 325.252, 326.785, 330.213, 333.02, 335.123, 333.952, 333.918, 334.98, 336.94, 337.511. Prices surged March–May on the energy shock, dipped June–July, then rose again August–October.
- **Professional forecasts:**
  - Philadelphia Fed Q4 2026 Survey of Professional Forecasters: 2026 headline CPI about 3.8% (Q4 average over Q4 average).
  - Vanguard: year-end 2026 core about 3.2%, with one Fed hike expected in early 2027.
  - Peterson Institute (earlier in 2026) warned headline could top 4% by year-end.
- **Scheduled events before close:**
  - Fed meeting Dec 8–9.
  - **November CPI release: Dec 10, 8:30 ET.**
  - Funding deadline: Dec 11.
  - December CPI release: about Jan 13 2027.

## 4. Drivers and scenarios

**Paths to NO (the main path):**
- Gasoline keeps falling or holds near $3.5. The November and December averages fall sharply from October's (about $4.2). Normal seasonal weakness (about −0.3 pp a month NSA) then pulls the index below 337.50.
- Core running at about 0.2–0.3% SA a month cannot offset both effects. A plausible December index is around 335.5–336.5, which would print roughly 3.5–3.8%.

**Paths to YES:**
- **Hormuz escalation.** The December 1 mine strikes would have to turn into a real supply disruption, pushing gasoline back above about $4.10–4.20 quickly enough that December's *average* is about 10% or more above November's. December's average already starts from $3.52, so the spike would need to come early in the month and be large.
- **Nowcast miss.** November comes in much hotter than the nowcast (for example +0.3% SA instead of 0.0%), which lowers what December needs to about +0.1% NSA. Cleveland's headline errors are typically around 0.1–0.2 pp, so this alone probably isn't enough.
- **Non-energy surprise.** Food, airfares, insurance or tariff pass-through spike, possibly combined with unusual seasonal-factor behavior.

**Shutdown wildcard:**
- A lapse after Dec 11 could degrade or cancel December collection. The October 2025 precedent was cancellation.
- Any resulting estimate is more likely to be delayed or missing than to swing the result toward YES. It does, however, create a risk that the question is resolved oddly or stays unresolved.

## 5. Signposts

- **November CPI, Dec 10 (strongest signal).** Treat the printed 12-month rate as the November NSA index over 324.122.
  - If November's index is ≥337.3 (≥4.07% year over year), YES becomes plausible.
  - If it is ≤336.5 (≤3.8%), YES needs an extraordinary December.
- **AAA daily gasoline average through December.** December's average needs to be about $4.15 or more for YES to be live. Staying under $3.7 all month essentially rules it out.
- **Brent and Hormuz news.** Escalation (confirmed tanker losses, a blockade, attacks on Gulf infrastructure) moves toward YES. De-escalation or further oil declines move toward NO.
- **Cleveland Fed December nowcast**, which starts once the November data are in. Monthly headline at or above 0.6% SA would signal YES risk.
- **Whether a stopgap passes by Dec 11.** This mainly affects how and whether the question resolves.

## 6. Uncertainties

- I could not open BLS pages directly; the proxy refused them. The October index (337.511) and December 2025 index (324.054) are confirmed by several search summaries, including BLS and FRED, but I did not see them myself.
- The 2011–2024 index figures used for the base rates come from memory of BLS/FRED data and are approximate.
- November's average gasoline price is my estimate (about $3.8). I do not have AAA's or EIA's official monthly averages.
- No Cleveland Fed December nowcast or bank consensus for December CPI was available.
- I could not verify how much supply disruption the December 1 Hormuz incident actually caused, or reports of an Iranian announcement about breaking a US naval blockade.
- Exact January 2027 release date for December CPI not confirmed. I don't know how the market would treat a December index that is cancelled rather than delayed.

## Sources
- [Consumer Price Index Summary – 2026 M10 Results (BLS)](https://www.bls.gov/news.release/cpi.nr0.htm)
- [Consumer Price Index – October 2026 (BLS PDF)](https://www.bls.gov/news.release/pdf/cpi.pdf)
- [CPI News Release – 2026 M09 Results (BLS archive)](https://www.bls.gov/news.release/archives/cpi_10142026.htm)
- [CPI News Release – December 2025 (BLS archive, Jan 13 2026)](https://www.bls.gov/news.release/archives/cpi_01132026.htm)
- [FRED CPIAUCNS](https://fred.stlouisfed.org/series/CPIAUCNS)
- [BBER UNM CPI-U Monthly Data](https://bber.unm.edu/data/cpi)
- [BLS CPI release schedule](https://www.bls.gov/schedule/news_release/cpi.htm)
- [Axios – Price pressures persisted in October (Nov 10 2026)](https://www.axios.com/2026/11/10/cpi-october-inflation-fed)
- [Digital Wealth Source – October CPI: BLS can't publish 12-month rate](https://digitalwealthsource.com/articles/article-wire-cpi-october-2026-no-12-month-rate)
- [Vox Luci – CPI report: October 2026](https://voxluci.com/guides/cpi-inflation-report/)
- [Fox Business – September CPI 2026](https://www.foxbusiness.com/economy/cpi-inflation-september-2026)
- [Portfolio Terminal – CPI September 2026](https://www.portfolio-terminal.com/blog/cpi-inflation-september-2026)
- [Cleveland Fed Inflation Nowcasting](https://www.clevelandfed.org/indicators-and-data/inflation-nowcasting)
- [EconomyFacts – Inflation Nowcast Nov 2026](https://economyfacts.us/nowcast/inflation)
- [MacroMicro – Cleveland Fed Nowcast CPI](https://en.macromicro.me/collections/5/us-price-relative/27688/us-cleveland-inflation-cpi)
- [BFC Finance – November CPI Preview](https://www.bfcfinance.us/post/november-cpi-preview-december-10-2026-cleveland-fed-nowcast-flat-prices-business-loans)
- [CNN – Thanksgiving gas (Nov 25 2026)](https://www.cnn.com/2026/11/25/economy/thanksgiving-gas-oil-travel)
- [Daily Caller – Thanksgiving gas price (Nov 27 2026)](https://dailycaller.com/2026/11/27/thanksgiving-drivers-dodged-a-gas-price-record-by-just-two-cents/)
- [Wisevoter – Gas prices fall to $3.52 (Nov 29 2026)](https://wisevoter.com/world/us/2026/11/29/gas-prices-fall-thanksgiving-travel-peak)
- [Business Recorder – Oil prices extend gains on Hormuz attacks (Dec 2 2026)](https://www.brecorder.com/news/40451697/oil-prices-extend-gains-on-shipping-attacks-in-strait-of-hormuz)
- [Finimize – Oil prices rise as Hormuz attacks put supply on edge](https://finimize.com/content/oil-prices-rise-as-hormuz-attacks-put-supply-on-edge)
- [The Hill – House GOP press conference as shutdown deadline nears](https://thehill.com/homenews/house/6250588-watch-live-house-gop-leaders-press-conference-government-funding)
- [NewsLantern – Congress faces Dec 11 deadline (Dec 1 2026)](https://newslantern.com/news/26183/2026-12-01/congress-faces-december-11-deadline-to-avoid-government-shutdown-as)
- [Akin Gump – Washington's New Deadline](https://www.akingump.com/en/insights/blogs/the-approps-drop/washingtons-new-deadline-a-longer-road-for-the-same-can)
- [Philadelphia Fed – Q4 2026 Survey of Professional Forecasters](https://www.philadelphiafed.org/surveys-and-data/real-time-data-research/spf-q4-2026)
- [Vanguard – US economic outlook](https://corporate.vanguard.com/content/corporatesite/us/en/corp/vemo/vemo-united-states.html)
- [PIIE – The risk of higher US inflation in 2026](https://www.piie.com/blogs/realtime-economics/2026/risk-higher-us-inflation-2026)