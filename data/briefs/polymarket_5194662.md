## 1. Resolution mechanics
- **What counts as YES:** the Parcl Labs Sales Price Index for the United States (Parcl_ID 5826765) on **December 31, 2026**, multiplied by 2,000, must come out between **$411,000 and $415,000**. The index is a daily median sale price per square foot. In index terms, YES needs a value of about **$205.50 to $207.50 per sq ft**. The whole bracket is only about ±0.5% wide.
- **Who decides:** Parcl publishes the value on its resolution page (app.parcllabs.com/prediction-market-resolutions/57). Polymarket lists the market and Parcl supplies the official index and settlement values (The Block, Jan 2026; Yahoo Finance/Polymarket-Parcl announcement, Jan 5 2026).
- **Ties at a boundary:** a value exactly on a boundary goes to the higher bracket. So exactly $411,000 resolves to this bracket, and exactly $415,000 goes to the bracket above.
- **If Dec 31 data is missing:** if nothing for Dec 31 is published by Jan 10, 2027, 11:59 PM ET, the market uses the most recent published value, which would probably be a late-December day. Daily values can also be revised; how revisions affect the settlement print is not stated.
- **Ambiguity:** the rules don't say how many decimals of the index are used. Since $1 of index equals $2,000 of home value, small decimal differences matter near the $411,000 edge.

## 2. Reference classes and base rates
1. **Seasonal path of the Parcl national index from late November to December 31.** Parcl's national price per sq ft tends to fall from fall into winter. In late 2025, Parcl's national index was down about **1.4% over three months**, its first negative three-month reading since mid-2023 (Market Realist, Dec 16 2025; MPA Mag, late 2025). That works out to roughly −0.45% a month in autumn. Applied to the 39 days from Nov 22 to Dec 31, the typical drift is about **−0.3% to −0.8%**, or −$0.60 to −$1.60 per sq ft.
2. **A different series with the same seasonality.** Realtor.com's national median listing price per sq ft (on FRED) went $226 (Jul 2026), $224 (Aug), $223 (Sep), $222 (Oct). That is a steady decline of about 0.5% a month into the fall. It is a listing measure, not Parcl's sale index.
3. **Year-over-year trend in Parcl's own index.** Parcl's research hub shows **−3.08% year over year at $205 per sq ft** (Parcl Labs Research, dated around Nov 22 2026). An earlier Parcl article with data through Aug 31, 2026 cited a US benchmark of about **$207**. Together these imply a drop of about $2 (−1%) from late August to late November, consistent with seasonal and trend weakness. The −3% figure implies a Nov 2025 level of about $211.5.
- **Historical frequency of a rise:** I could not get Parcl's daily US series because direct fetches were blocked. So I can't give a measured frequency of the index rising at least 0.25% between late November and Dec 31. Both seasonal reference classes say that happening is the exception, not the rule.

## 3. Current state of the world (most recent first)
- **Nov 26, 2026:** Parcl reports the San Francisco metro down 8.2% per sq ft year over year. This shows regional weakness, not a national figure (Parcl on X, Nov 26 2026).
- **Nov 24, 2026:** First American's home price index shows US prices **+1.1% year over year in October 2026**, the slowest growth since 2012. This is a different method from Parcl but confirms the broad slowdown (First American/BusinessWire, Nov 24 2026). In Colorado Springs, 55.7% of listings had price cuts (Gazette, Nov 24 2026).
- **~Nov 22, 2026:** Parcl Labs Research shows US home prices **−3.08% year over year, median $205 per sq ft**, Motivated Seller Index 5.93 (Parcl Labs Research, ~Nov 22 2026). **$205 × 2,000 = $410,000, just under this bracket.** The $205 figure is rounded, so the true value is anywhere from $204.50 to $205.50, or $409,000 to $411,000.
- **Undated Parcl homepage snapshots** show national 1-year changes of −1.1% (Motivated Seller Index 5.92, 44.7% of listings with price cuts), −0.6%, −0.5%, and +0.1%. Their dates are unclear and they conflict with the −3.08% figure. I'm treating the dated research-hub number as the most current, but this is an open question.
- **Nov 5, 2026:** Realtor.com/FRED listing price per sq ft was $222 in October, down from $223 in September. The next release is Dec 3, 2026 (FRED).
- **Aug 2026:** Realtor.com's analysis of the 50 largest metros showed price per sq ft −1.8% year over year, the tenth straight monthly decline (KTVU/FOX, 2026).
- **Mid-December 2025:** Parcl's national index was down 1.4% over three months and down less than 1% year over year. Parcl's co-founder described the base case as prices "hovering around zero" (Market Realist, Dec 2025; MPA Mag).
- **Scheduled before close:** daily Parcl index updates; the Realtor.com November data (~Dec 3); Case-Shiller (late December, for October); the Fed's FOMC meeting in mid-December; and the Parcl Dec 31 print itself.
- **Bracket context:** another bracket in this set is "<$403,000." That suggests the brackets were placed around values near $403,000–$420,000 when the market was set up. I did not look at any market prices.

## 4. Drivers and scenarios
- **NO, below the bracket (the most likely direction):** seasonal weakness continues from the ~$205 reading. Weak year-over-year momentum (−3%), a record share of listings with price cuts (~42–45%), and a high Motivated Seller Index point the same way. A −0.5% drift gives about $204.0, or $408,000. This path only needs the status quo to continue.
- **YES:** the index rises to $205.50–$207.50. That needs:
  - (a) the $205 reading to actually be near $205.40, plus a small upward move; or
  - (b) a shift in mix at year-end, since December closings could skew toward pricier homes or regions and move a median per-sq-ft index; or
  - (c) the ~Nov 22 snapshot to be stale, with the true current value nearer the −1.1% homepage figure. Applying −1.1% to the ~$211.5 base implied by the −3.08% figure gives about $209. That would be above this bracket, but a fall from it could land inside it.
- **NO, above the bracket:** the index ends above $207.50. This is plausible only if the −1.1% to −0.5% homepage snapshots are current, or if the index is noisy enough to move several dollars within a few weeks.
- **Daily noise:** single-day values of a daily median index can move a few tenths of a percent. With a bracket only about 1% wide, a print near the edge is effectively a coin flip.

## 5. Signposts
- **Parcl's live US index value** on its resolution page or homepage in December. This is by far the most important input. A reading of at least $206 in mid-December moves strongly toward YES. A reading of $204 or lower moves strongly toward NO.
- **Parcl's year-over-year figure moving.** A trend from −3.1% toward −1% would mean levels near $209, which points above the bracket. Going below −3.5% points below it.
- **Daily volatility in late December**, such as end-of-quarter mix effects.
- **Realtor.com's November price per sq ft (Dec 3).** Another monthly drop of 0.5% or more would confirm the seasonal decline.
- **Mortgage rates and the December FOMC.** These matter little over a 4-week window.

## 6. Uncertainties
- I could not get the exact index value with decimals or the daily history. Every direct fetch of parcllabs.com was blocked, and the "$205" is a rounded figure from a search snippet.
- The dates of the conflicting Parcl homepage year-over-year figures (−1.1%, −0.6%, −0.5%, +0.1%) are unknown. If −1.1% is current, the level is about $209, not $205.
- I could not establish the typical size of Parcl's daily or weekly moves, or its exact December seasonal pattern. The analogs used here are Parcl's late-2025 three-month change and Realtor.com's listing series.
- How Parcl handles revisions and decimal precision at settlement is not specified.
- I don't know when or at what index level this bracket set was created.

## Sources
- [Housing Market Research - US Home Prices -3.1% YoY, MSI 5.93 (Parcl Labs)](https://www.parcllabs.com/research)
- [U.S. Housing Market, Live - US Home Prices -1.1% 1Y (Parcl Labs homepage)](https://www.parcllabs.com/)
- [U.S. Housing Market, Live - US Home Prices -0.5% 1Y (Parcl Labs snapshot)](https://www.parcllabs.com/?p=110958)
- [Four Key Real Estate Themes (Parcl Labs, data through Aug 31 2026)](https://www.parcllabs.com/research/articles/research/four-key-real-estate-themes-analyzing-150000-deeds-in-data-center-counties-sunset-district-bidding-wars-and-the-manhattan-to-miami-corridor)
- [Sale Price Index dataset (Parcl Labs)](https://www.parcllabs.com/datasets/sale-price-index)
- [Parcl Labs Price Feed Whitepaper](https://www.parcllabs.com/articles/parcl-labs-price-feed-whitepaper)
- [Prediction Market Resolutions (Parcl Labs)](https://www.parcllabs.com/prediction-market-resolutions)
- [Parcl on X](https://x.com/Parcl?lang=en)
- [Home prices have dropped for the first time in two years (Market Realist)](https://marketrealist.com/what-is-the-housing-outlook-for-america-in-2026/)
- [Home prices slip into first decline in two years (MPA Mag)](https://www.mpamag.com/us/mortgage-industry/market-updates/home-prices-slip-into-first-decline-in-two-years/559858)
- [U.S. House Prices Hold Firm as Growth Slows to a 14-Year Low (First American, Nov 24 2026)](https://www.financialcontent.com/article/bizwire-2026-11-24-us-house-prices-hold-firm-as-growth-slows-to-a-14-year-low-according-to-first-american-data-and-analytics-monthly-home-price-index-report)
- [A cooling trend continues across the Pikes Peak region housing market (Gazette, Nov 24 2026)](https://gazette.com/2026/11/24/a-cooling-trend-continues-across-the-pikes-peak-region-housing-market/)
- [Median Listing Price per Square Feet in the US (FRED)](https://fred.stlouisfed.org/data/MEDLISPRIPERSQUFEEUS)
- [Home prices 2027 survey (KTVU)](https://www.ktvu.com/news/home-prices-2027-survey)
- [Polymarket turns housing price indices into prediction markets via Parcl partnership (The Block)](https://www.theblock.co/post/384344/polymarket-housing-price-indices-prediction-markets-parcl-partnership)
- [Polymarket and Parcl Announce Partnership (Yahoo Finance)](https://finance.yahoo.com/news/polymarket-parcl-announce-partnership-launch-143000933.html)