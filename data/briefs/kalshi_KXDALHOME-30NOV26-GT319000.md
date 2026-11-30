# Research Brief: Will Zillow's single-family home value index for the City of Dallas (region 38128) be above $319,000 for November 2026?

**Most important caveat:** Every page fetch failed (the proxy refused all of them), so I could not read Zillow's single-family series for the city directly. The only Zillow city figures I could confirm cover all home types. The single-family level below is an estimate built from those figures and the market's ladder of price thresholds. A forecaster should check the actual October value before relying on this brief.

## 1. Resolution mechanics
- **What counts as YES:** Zillow's monthly home value index for single-family homes in Dallas city (region 38128), for the month of November 2026, must be strictly above $319,000. "At November 2026" means the single value for that one month, not any value during the period (Kalshi/Zillow rule filings on CFTC, Nov 2026).
- **Who decides:** Zillow is the only publisher of the index. The market's estimated resolution date is Dec 17, 2026. Zillow usually publishes the previous month's data in mid-month, so the November value should appear around Dec 11–17.
- **Edge cases:**
  - **Revisions:** Zillow recalculates its whole history every month. As I understand the contract, the first published November value is what counts. Later revisions probably don't matter, but small revisions to October's value will change the starting point.
  - **Which version of the series:** The contract doesn't say whether it uses the smoothed, seasonally adjusted series (Zillow's headline) or the raw one. Nearby months can differ by several tenths of a percent between the two.
  - **Wrong series:** This is the single-family series, not the all-homes series (about $303k) that most websites quote.
  - **Late publication:** If Zillow publishes after Dec 17, the contract rules on delays would apply. I couldn't read them.
- **Threshold ladder:** The November market has 5 thresholds, including $316,000 and $319,000 (Public.com/Kalshi mirror listings, Nov 2026). Kalshi usually centers its ladder near the latest published value. That suggests the October single-family value is roughly in the mid-$310ks, with $319k at or a bit above it.

## 2. Reference classes and base rates
- **Monthly change in this index during a softening market.** The city's all-homes index fell about 1.4% over the year to September 2026, which averages about −0.12% a month. Recent monthly changes have been about 0.0% to +0.1%: city all-homes +0.1% in September; Dallas County 0.0% in October.
  - For YES, November has to beat October by whatever gap separates October's value from $319k.
  - In flat or declining years, the smoothed index rarely moves more than ±0.5% in a month. I'd estimate that for a well-established city like this, about 80–90% of monthly moves fall within ±0.4% (a judgment from how the index is built, not a computed count).
  - At about $317k, a 0.4% move is about $1,270.
- **Zillow's own forecast as a direction check.** A third-party page reproducing Zillow's metro forecast, with September 30, 2026 as the starting point, shows 0.0% by October 31, −0.3% by December 31, and −0.9% by September 2027. That implies roughly −0.1% to −0.15% for November.
- **Seasonality in the raw index.** Raw home values typically weaken from October to January. Zillow's October report showed the national index down 0.6% for the month and the Dallas metro down 0.7% (Zillow October 2026 Market Report). If the contract uses an unadjusted series, November has a seasonal drag of perhaps −0.3% to −0.7%.

## 3. Current state of the world (most recent first)
- **Nov 25, 2026:** Zillow economist Treh Manhertz said mortgage rates are keeping buyers on the sidelines and inventory is building. Zillow showed a Dallas median sale price of $433k and about 5,200 homes for sale (Dallas Observer, Nov 25 2026).
- **Nov 8, 2026:** Dallas median list price was $410k, down 3.5% from a year earlier, with 5,243 active listings (Movoto).
- **October 2026 report (Realtor.com, metro):** Median list price was $419,900, down 1.2% from a year earlier. 26.4% of listings had a price cut, versus 20.5% nationally.
- **Zillow October report (released mid-November):**
  - National index $364,812: down 0.6% for the month, up 0.7% over the year.
  - Dallas metro $355,891: down 0.7% for the month, down 1.9% over the year.
  - Newly pending sales were down 17% from a year earlier nationally, the biggest drop since 2023 (Zillow Research, Nov 2026).
- **Dallas County, October 2026:** $302,888, unchanged for the month, down 1.4% over the year (Zillow county page, 10/31/2026).
- **City of Dallas, all homes, September 2026:** $303,442, up 0.1% for the month, down 1.4% over the year (Zillow city page). For August, Amortio cites $305,765 (down 1.7% over the year). For May, an iBuyer article cites $312,024 (down 3.1% over the year).
- **Single-family estimate:** Dallas has many condos (Uptown, Oak Lawn), which pull the all-homes value down. I estimate the single-family index runs about 4–6% above all homes, which puts it around $315k–$322k. That fits a threshold ladder that includes $316k and $319k. This is not verified.
- **Scheduled before close:** Zillow publishes the November data in mid-December. A Fed meeting on Dec 9–10 is unlikely to move November's index.

## 4. Drivers and scenarios
- **Paths to YES:**
  - The October single-family value is already at or above about $318.5k, and November is flat or up slightly.
  - A small upward revision to the history lifts the starting point.
  - The contract uses the seasonally adjusted series, and local prices stabilized (County's 0.0% in October is consistent with this).
- **Paths to NO:**
  - October is at or below about $317k. The softening trend (falling year over year, rising price cuts, pending sales down 17%) and Zillow's negative forecast point to a flat or −0.1% to −0.3% November.
  - If the contract uses the unadjusted series, autumn seasonality adds further downside, as the metro's −0.7% in October suggests.
- **Key dependency:** The gap between the published October single-family value and $319k matters most. Monthly moves are small (usually under $1,500), so the outcome is close to settled once October's value is known.

## 5. Signposts
- **October single-family value for Dallas city on Zillow's site or data files.** This is the decisive input:
  - At or above $319.5k: YES likely.
  - $318k–$319.5k: close to a coin flip, leaning NO given the trend.
  - At or below $317k: NO very likely.
- **Recent monthly changes in the single-family series (Aug→Sep→Oct).** Positive momentum raises the odds; repeated declines lower them.
- **Whether the contract uses the seasonally adjusted or the raw series.**
- **Mid-December release:** a revised October value plus the November value. This settles the question.

## 6. Uncertainties
- I couldn't establish the actual single-family values for Dallas city in recent months; the fetch tools were blocked. The $315k–$322k range is inferred.
- I don't know which version of the series (seasonally adjusted or not) Kalshi uses, or exactly how revisions are handled.
- Secondary sources conflict. One reports $360,437 for August, which is probably metro-level, and one reports a −4.0% year-over-year figure for July.
- I couldn't find current mortgage rate levels.

## Sources
- [Zillow October 2026 Market Report](https://www.zillow.com/research/october-2026-market-report/)
- [Zillow – Dallas County home values](https://www.zillow.com/home-values/271495/dallas-tx/)
- [Zillow – Dallas, TX home values](https://www.zillow.com/dallas-tx/home-values)
- [Zillow September 2026 Market Report press release](https://zillow.mediaroom.com/2026-10-06-Zillows-September-Market-Report-shows-an-early-winter-in-the-housing-market-as-newly-pending-sales-fall-8-5)
- [Amortio – Dallas, TX Median Home Price 2026](https://www.amortio.com/home-value/dallas-tx/)
- [iBuyer – Dallas-Fort Worth Housing Market 2026 Update](https://ibuyer.com/blog/dallas-fort-worth-housing-market/)
- [Club Property – Dallas Market Report Sept 2026](https://clubproperty.com/market-report-dallas-september-2026/)
- [HomeValuePros – Dallas TX](https://www.homevaluepros.com/tx/dallas/)
- [GeoStat – Home Values in Dallas](https://www.geostat.org/data/dallas-tx/home-values)
- [Public.com – Dallas TX home values in November (contract terms only)](https://public.com/prediction-markets/dallas-tx-home-values-in-november-ztbozyv)
- [CFTC Kalshi rule filing](https://www.cftc.gov/filings/orgrules/rules11102650799.pdf)
- [Dallas Observer – Homebuyer competition falls in Dallas (Nov 25, 2026)](https://www.dallasobserver.com/news/homebuyer-competition-falls-in-dallas-as-mortgage-rates-continue-to-rise-40737259/)
- [Movoto – Dallas TX Market Trends](https://www.movoto.com/dallas-tx/market-trends/)
- [Homevalueupgradeguide – Regional Market Trends (Zillow forecast reproduction)](https://homevalueupgradeguide.com/regional-market.html?county=Tarrant)
- [FRED – US ZHVI](https://fred.stlouisfed.org/series/USAUCSFRCONDOSMSAMID)