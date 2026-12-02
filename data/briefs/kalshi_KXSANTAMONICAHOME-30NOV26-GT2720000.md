# Research brief: Will Zillow's single-family home value index (ZHVI) for Santa Monica, CA (region 26964) be above $2.72M for November 2026?

**Most important gap:** I could not get the latest value of the actual series. Every page fetch was refused by the network proxy, including Zillow's research CSVs, Zillow pages, Redfin and the Zillow press-release PDF. Searches only returned the all-homes index, which is about $1.6–1.7M. That index blends condos and houses, so it says almost nothing about the level of the single-family series. Before forecasting, someone should pull the Santa Monica row from Zillow's City_zhvi_uc_sfr_tier_0.33_0.67_sm_sa_month.csv (Zillow Research data page). Distance from $2.72M decides this question.

## 1. Resolution mechanics
- **YES condition:** Zillow's monthly single-family index for Santa Monica (region 26964), for the November 2026 data month, is strictly above $2,720,000. "Above" means $2.72M exactly resolves NO.
- **Which series variant:** Zillow's headline index is smoothed and seasonally adjusted, covering homes in the middle third of values (35th–65th percentile). Kalshi most likely uses the value on Zillow's public data or page, but the rules quoted don't name the variant. This matters only if the value lands within a few thousand dollars of the strike.
- **Timing:** November data is usually published in Zillow's mid-December research data update. A search snippet said Zillow's November 2026 market report is due **December 4, 2026**, and the October report came out November 5. That suggests Zillow now publishes earlier than the old mid-month schedule. The market closes December 17, 2026 at 15:00 UTC, which leaves room for publication.
- **Edge cases:**
  - Zillow revises past values every month, so the October figure that forecasters see now could be revised in the December release. Assume Kalshi resolves on the November value as first published.
  - The rules don't say what happens if Zillow delays publication.
  - The rules don't say which variant is used: smoothed/seasonally adjusted versus raw.

## 2. Reference classes and base rates
1. **One-month change in a smoothed metro or city index.** Because the series is smoothed and seasonally adjusted, monthly moves are small: usually ±0.2–0.8%, rarely more than 1.5%. From recent Zillow reports:
   - US index: −0.5% month over month in September 2026 and about −0.6% in October 2026 (Zillow reports, Oct 6 and Nov 5, 2026).
   - Los Angeles metro: −0.4% in October 2026 (Zillow October 2026 market report).
   
   So if the October Santa Monica value is more than about 1.5% from $2.72M (roughly $40K), the outcome is close to settled. If it is within about 0.5% ($14K), it is close to a coin flip, tilted by momentum.
2. **Momentum in smoothed series.** Zillow smooths over several months, so the direction of a monthly change usually carries into the next month. My working rule, from long experience of these series and not computed here: same sign as the prior month about 75–85% of the time. The latest direction is down nationally and in LA.
3. **Santa Monica's all-homes index, as a proxy for the local trend.** Note that I couldn't confirm all of these were measured the same way:

   | Data month | Value | Year-over-year change | Source |
   |---|---|---|---|
   | Nov 2025 | $1,604,804 | −2.3% | Zillow page |
   | Jan 2026 | $1,668,263 | −1.4% | Zillow page / City-Stats |
   | Jul 2026 | $1,685,560 | +1.4% | Zillow page; flat month over month |
   | Sep 2026 | $1,657,936 | +1.7% | Prestige.luxe, citing Zillow |

   Read at face value, the index rose through mid-2026 and fell about 1.6% from July to September. The local trend over the last year swung between roughly −2% and +2%. The single-family series is likely within a few points of that.

## 3. Current state of the world (most recent first)
- **Dec 4, 2026 (scheduled):** Zillow's November market report, per a search snippet (Zillow press materials, Nov 2026).
- **Nov 14, 2026:** A Ruby Home listing page showed a median list price of $1.525M across 231 listings, about $1,561 per square foot. The scope is unclear (Ruby Home, Nov 14, 2026).
- **Nov 2026:** Movoto shows a Santa Monica median list price of about $1.65M, roughly 5% lower than November 2025, with price per square foot also down about 5% (Movoto, Nov 2026).
- **Nov 5, 2026:** Zillow's October report:
  - US newly pending listings fell 16.8% year over year, the biggest drop since August 2023, and about 9.1% from September.
  - Existing home sales fell 8.7% year over year.
  - The US index was about −0.6% month over month and +0.7% year over year.
  - LA metro index: $950,752, −0.4% month over month, +0.8% year over year.
  - (Zillow Oct 2026 report / Zillow Group IR, Nov 5, 2026.)
- **Oct 2026:** The California Association of Realtors reported an LA County median of $955,090, −0.6% year over year and −4.0% from September, with sales down about 17.5% year over year (La Vie Zine / North Coast Financial, Nov 2026).
- **Oct 31, 2026:** Zillow's index for the City of Los Angeles was $926,192, −0.8% year over year (Zillow LA page).
- **Oct 6, 2026:** Zillow's September report described "an early winter," with newly pending sales down 8.5% and the US index down 0.5% month over month (Zillow mediaroom, Oct 6, 2026).
- **Q3 2026:** PropertyShark put Santa Monica's median sale price across all home types at $1.99M, with 187 deals, up 2.3% year over year (PropertyShark).
- **Single-family sale-price context, for orientation only:**
  - Single-family median sale price per MLS: $3.85M (Edney, June 2026; Ben Lee, Jan 2026).
  - Elliman's single-family median: $4.39M in Q2 2025, up 11.8% year over year (Elliman Q2 2025).
  - An undated aggregator gives a "median single-family value" of $2,544,400.
  - A March 2026 blog cites Zillow neighborhood values: Sunset Park $2.28M, Northeast $2.78M, North of Montana $4.86M.
  
  Zillow's single-family index uses the middle third of values, which falls below sale medians that are skewed toward high-end homes. A level in the mid-$2M to about $3M range is plausible, consistent with a strike set near the current value. **This is unverified.**

## 4. Drivers and scenarios
- **Paths to YES:**
  - The October value is already above $2.72M by more than about 0.5%, and the November decline is mild.
  - Santa Monica houses hold up better than the national market, for example on continued demand from buyers displaced by the January 2025 Palisades fire nearby. That last point is from my background knowledge; I did not re-check it here.
  - A favorable revision.
- **Paths to NO:**
  - The October value is at or below the strike.
  - Fall weakness carries through smoothing momentum. National and LA indexes were falling in September and October, pending sales are collapsing, and Santa Monica's all-homes index fell from July to September while its list prices are down about 5% year over year.
  - A downward revision.
- **What it depends on:** almost entirely the October level relative to $2.72M, then the sign of the November change.

## 5. Signposts
- **Highest value:** the October 2026 single-family figure and the last three monthly changes for region 26964, from Zillow's CSV or the city page with the "Single Family" filter. That settles most of the question.
- **Dec 4 Zillow November report:** further declines in the national and LA indexes point toward NO, particularly if the October value sits just above the strike. A flat or rising LA index points toward YES.
- **The release itself:** whatever Zillow's December data update shows decides the question.

## 6. Uncertainties
- The current level and recent path of the single-family series. I could not establish either, and nothing above should be read as a confirmed level.
- Whether Kalshi uses the smoothed/seasonally adjusted or the raw series, and how it handles revisions.
- The exact release date of the November city-level data. Dec 4 is the national report date, and city CSVs may come out the same day or later.
- How large the momentum effect is in this thin, high-priced city-level series. Small samples make it noisier than metro series.
- The all-homes figures from secondary sources may not match Zillow's current revised history.

## Sources
- [Zillow – Santa Monica, CA home values (26964)](https://www.zillow.com/home-values/26964/santa-monica-ca)
- [Zillow – Santa Monica 90408 page (July 2026 data)](https://www.zillow.com/home-values/96155/santa-monica-ca-90408/)
- [Zillow – Santa Monica 90406 page](https://www.zillow.com/home-values/96153/santa-monica-ca-90406)
- [Zillow – 90405 home values](https://www.zillow.com/santa-monica-ca-90405/home-values/)
- [Zillow – Pico District home values](https://www.zillow.com/home-values/763774/pico-district-santa-monica-ca/)
- [City-Stats – Housing in Santa Monica](https://city-stats.com/california/santa-monica/housing)
- [Santa Monica Housing Market (September 2026) – Prestige.luxe](https://theprestige.luxe/santa-monica-housing-market.html)
- [Zillow October 2026 Market Report](https://www.zillow.com/research/october-2026-market-report/)
- [Zillow Group IR – Newly pending listings fell 17% in October](https://investors.zillowgroup.com/news-and-events/news/news-details/2026/Newly-pending-listings-fell-17-in-October-the-biggest-year-over-year-drop-since-2023/default.aspx)
- [Zillow mediaroom – September 2026 Market Report](https://zillow.mediaroom.com/2026-10-06-Zillows-September-Market-Report-shows-an-early-winter-in-the-housing-market-as-newly-pending-sales-fall-8-5)
- [Zillow – Los Angeles, CA home values](https://www.zillow.com/home-values/12447/los-angeles-ca/)
- [La Vie Zine – LA housing market sales drop 17.5%](https://www.laviezine.com/1689367/los-angeles-housing-market-sees-home-sales-drop-17-5/)
- [North Coast Financial – California market analysis Oct 2026](https://www.northcoastfinancialinc.com/california-real-estate-market-analysis-october-2026/)
- [PropertyShark – Santa Monica market trends](https://www.propertyshark.com/mason/market-trends/residential/ca/los-angeles/santa-monica)
- [Elliman – Los Angeles Q2 2025 report](https://elliman.com/media/Los_Angeles_Q2_2025_1a271c4de5.pdf)
- [Danielle Edney – Santa Monica housing market June 2026](https://danielleedneyhomes.com/blog/santa-monica-housing-market-update-june-2026)
- [Ben Lee Properties – Santa Monica](https://www.benleeproperties.com/cities/santa-monica)
- [Movoto – Santa Monica](https://www.movoto.com/santa-monica-ca/)
- [Ruby Home – Santa Monica](https://www.rubyhome.com/santa-monica/)
- [Trulia – Santa Monica](https://trulia.com/CA/Santa_Monica/)
- [Zillow Research data](https://zillow.com/research/data/)