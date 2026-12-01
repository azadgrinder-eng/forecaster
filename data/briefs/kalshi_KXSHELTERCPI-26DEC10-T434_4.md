# Research brief: will the November 2026 CPI shelter index (CUSR0000SAH1, seasonally adjusted) come in above 434.4?

## 1. Resolution mechanics
- **What counts for YES:** the FRED series CUSR0000SAH1 (CPI-U Shelter, U.S. City Average, seasonally adjusted, 1982-84 = 100) must show a November 2026 value strictly above 434.4. A value of exactly 434.400 resolves NO.
- **When it is decided:** BLS publishes November 2026 CPI on Thursday, December 10, 2026 at 8:30 a.m. ET (BLS CPI release schedule; also stated in the October 2026 release). FRED usually updates within minutes. The market closes at 13:29 UTC (8:29 a.m. ET), one minute before the release.
- **Starting point:** a secondary data tracker puts October 2026 at **433.224**, up from **431.908** in September, a +0.305% monthly change consistent with BLS's "+0.3%" (BusinessQuant shelter page, accessed via search Dec 1, 2026). I could not reach FRED or BLS directly to confirm the unrounded level. NSA shelter was 422.776 in February 2026 (FRED CUUR0000SAH1), which fits a seasonally adjusted October level around 433.
- **What the threshold means as a monthly change:** 434.4 / 433.224 − 1 = **+0.2715%**. YES needs November shelter to rise about 0.272% or more in unrounded terms.
  - BLS reports changes to one decimal, so a printed "+0.3%" covers roughly 0.25% to 0.35% and does not settle the question on its own. A "+0.2%" print almost certainly means NO, and "+0.4%" or more almost certainly means YES.
  - Only the index level on FRED/BLS settles it.
- **Revisions:** seasonally adjusted CPI for prior months is normally revised only in the annual February seasonal-factor update. The October base should therefore stay fixed, and the first-published November value is what counts.
- **Edge cases:** a government shutdown or release delay could push publication past the close. I found no sign of one as of Dec 1. The October 2025 data gap means 12-month changes are missing for some indexes, but monthly seasonally adjusted levels for October and November 2026 are published normally.

## 2. Reference classes and base rates
- **A. Monthly seasonally adjusted shelter changes in 2026 (pieced together from BLS releases and secondary sources):**

  | Month | Shelter change | Source / note |
  |---|---|---|
  | Jan | not confirmed (OER 0.22%) | Zillow |
  | Feb | 0.2% | BLS |
  | Mar | not confirmed (OER 0.28%) | Zillow |
  | Apr | about 0.6% | Distorted: rents built up over the shutdown gap were added all at once (PERC, Jun 2026) |
  | May | 0.3% | PERC |
  | Jun | about 0.1% (428.00 → 428.50) | Market-data page; approximate |
  | Jul | 0.1% | Lodging −2.8% |
  | Aug | 0.3% | |
  | Sep | 0.4% | Lodging +2.0% |
  | Oct | 0.305% | Lodging +0.6% |

  - Leaving out April, about 3 to 5 of 8–9 months cleared 0.27%. Only Sep and Oct clearly did; May and Aug printed "0.3%" and are ambiguous.
  - **Rough rate: about 40–55%.**
- **B. Recent momentum:** using the approximate June level of 428.5, Jun→Oct averages about 0.28% a month. Jul→Oct (three months) averages about 0.33% a month, helped by a lodging rebound. The longer run rate sits right at the threshold.
- **C. Pre-shutdown Novembers:** shelter rose 0.6% in Nov 2022, 0.4% in Nov 2023 and 0.3% in Nov 2024 (from memory of BLS releases, not re-checked). That shows a falling trend, and the 2026 pace is lower again. This class is of limited use now.

## 3. Current state of the world (most recent first)
- **Late Nov 2026 forecasts:**
  - Zillow's November CPI Shelter Forecast: OER about +0.27% m/m, rent of primary residence about +0.23%, **total shelter about +0.28%**. That is just above the 0.2715% needed. Zillow sees the OER trend heading toward 0.26% a month over the coming year and rent toward about 0.21%. Its 2026 full-year estimates are OER about 3.5% and rent about 3.0% (Zillow, Nov 2026).
  - Continuum Economics preview: **shelter about +0.26%**, just below the needed pace. It sees November headline CPI roughly flat as gasoline falls, with core firm (Continuum Economics, late Nov 2026).
- **Nov 10, 2026 – October CPI** (BLS; CNBC; CBS):
  - Shelter +0.3%, accounting for over 30% of the +0.4% all-items rise; core +0.3%.
  - OER +0.3%; Zillow puts it at 0.32% unrounded, above its 0.27% forecast.
  - Rent +0.2%; Zillow puts it at 0.20%, below its 0.23% forecast.
  - Lodging away from home +0.6%, after +2.0% in September.
  - Commentators called the report "hotter than expected."
- **Oct 14, 2026 – September CPI:** shelter +0.4%, 3.2% year on year. OER +0.3% (about 0.35% unrounded), rent +0.2% (about 0.25% unrounded). A Zillow-affiliated tracker described the OER reading as a stall in housing disinflation (Zillow Oct 2026; Benigno Substack).
- **Aug 12, 2026 – July CPI:** shelter only +0.1% because lodging fell 2.8%. OER and rent were each +0.3% (BLS; Fortune).
- **Spring 2026:** shelter jumped about 0.6% in April as a one-off catch-up from the October 2025 shutdown gap (PERC, Jun 2026; Zillow, Apr 2026). I see no comparable mechanical catch-up in November 2026: the units priced in November are compared with their May 2026 rents, both collected normally.
- **Scheduled before close:** nothing directly relevant. The November CPI release itself (Dec 10, 8:30 ET) comes one minute after the close.

## 4. Drivers and scenarios
A rough split of shelter by weight: OER about 75%, rent about 22–23%, lodging about 4–5%, home insurance about 1%. Approximate formula: shelter ≈ 0.75·OER + 0.22·Rent + 0.045·Lodging.
- **Central case:** OER 0.27, rent 0.22, lodging 0 gives shelter ≈ **0.25%**, just short. OER and rent alone are near the threshold but slightly below it unless OER runs 0.30% or more.
- **YES paths:**
  1. OER repeats September/October strength (0.32–0.35%), which alone gives about 0.24–0.26 points of shelter.
  2. Lodging rises 1–2% (adds about 0.05–0.09 points).
  3. Rent bounces back to 0.25–0.30%.
  4. Seasonal factors left oddly distorted by the half-month November 2025 data collection.
- **NO paths:**
  1. OER falls back toward its 0.22–0.28% early-2026 pace.
  2. Lodging falls back after +2.0% and +0.6% (a −2% move subtracts about 0.09 points, as in July).
  3. Rent stays at 0.20% or below.
- **Bottom line:** the outcome hinges on unrounded OER (needs about 0.29% or more if lodging is flat) and on how lodging moves. Lodging is very volatile month to month and can swing the result either way.

## 5. Signposts
- **Updated previews (Dec 2–9)** from sell-side desks, the Cleveland Fed or Zillow, specifically their forecasts for shelter, OER and lodging. A consensus OER of 0.3% or more points toward YES; 0.2–0.25% points toward NO.
- **Hotel data for November 2026** (STR/CoStar weekly ADR, Thanksgiving travel). Strong rates point toward YES.
- **Private rent indexes** (Zillow ZORI, Apartment List, CoreLogic). These feed into CPI only with long lags, so they matter little for one month.
- **Any BLS notice** about release timing or data-collection problems. A delay past Dec 10 would leave the question unresolved by the close.
- **Correction to note:** the Fed's December 2026 meeting comes after this release, so it is not a signpost.

## 6. Uncertainties
- **Unconfirmed October level.** I could not check 433.224 against FRED or BLS directly (only a secondary tracker). If the true value differs by even 0.1 index point, the needed monthly change shifts by about 0.02 percentage points.
- **Unrounded monthly shelter changes for 2026:** mostly unconfirmed. The June level and the January/March shelter figures are approximate.
- **November seasonal factors:** unclear whether the 2025 shutdown (no October 2025 data, late-month-only collection in November 2025) left them distorted.
- **Lodging:** the largest swing factor, and I found no November-specific forecast for it.
- **Spread of shelter forecasts:** only two (Zillow 0.28%, Continuum 0.26%), and they sit on either side of the 0.27% threshold.

## Sources
- [Consumer Price Index Summary – 2026 M10 Results (BLS)](https://www.bls.gov/news.release/cpi.nr0.htm)
- [Consumer Price Index – October 2026 (BLS PDF)](https://www.bls.gov/news.release/pdf/cpi.pdf)
- [BLS CPI News Release – September 2026 (archive)](https://www.bls.gov/news.release/archives/cpi_10142026.htm)
- [BLS CPI News Release – July 2026 (archive)](https://www.bls.gov/news.release/archives/cpi_08122026.htm)
- [BLS CPI News Release – February 2026 (archive)](https://www.bls.gov/news.release/archives/cpi_03112026.htm)
- [BLS CPI release schedule](https://www.bls.gov/schedule/news_release/cpi.htm)
- [CPI, Shelter: 433.224 points (BusinessQuant)](https://businessquant.com/economic-data/uscpishelter)
- [FRED CUUR0000SAH1 Shelter NSA](https://fred.stlouisfed.org/series/CUUR0000SAH1)
- [Zillow: CPI Shelter Forecast, November 2026](https://www.zillow.com/research/cpi-forecast-2026-nov/)
- [Zillow: CPI Shelter Forecast, October 2026](https://www.zillow.com/research/cpi-forecast-2026-oct/)
- [Zillow: CPI Shelter Forecast, April 2026](https://www.zillow.com/research/cpi-forecast-2026-apr-36302/)
- [Zillow: CPI Shelter Forecast, January 2026](https://www.zillow.com/research/cpi-forecast-2026-jan-36068)
- [Continuum Economics: Preview – U.S. November CPI](https://continuumeconomics.com/a/709c624a/preview-due-december-10-us-november-cpi-gasoline-to-slip-but-core-rate-to-remain-firm)
- [PERC (Texas A&M): One-Third of CPI: How Shelter Shapes Inflation Trends](https://perc.tamu.edu/blog/2026/06/shelter-cpi.html)
- [CNBC: October 2026 inflation breakdown](https://www.cnbc.com/2026/11/10/october-2026-cpi-inflation-breakdown.html)
- [CBS News: October CPI report](https://cbsnews.com/news/october-cpi-report-elevated-inflation)
- [NAHB Eye on Housing: Inflation persists in October](https://eyeonhousing.org/2026/11/inflation-persists-in-october/)
- [Gianluca Benigno: US September-26 CPI report](https://gianlucabenigno.substack.com/p/us-september-26-cpi-inflation-report)
- [Fortune: July inflation](https://fortune.com/2026/08/12/july-inflation-fed-energy-shock/)
- [usinflationcalculator.com: October 2026 CPI](https://www.usinflationcalculator.com/?p=73397)