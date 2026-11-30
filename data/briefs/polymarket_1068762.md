# Research brief: Will USDC's market cap reach 50% of USDT's on any day by Dec 31, 2026?

## 1. Resolution mechanics
- **What counts as YES:** On any calendar day up to and including Dec 31, 2026, USDC's daily "Market Cap" on CoinGecko's Historical Data page must be at least 0.50 × USDT's daily "Market Cap" on the same page. The market resolves YES immediately once that happens. Otherwise it resolves NO.
- **When a day counts:** A day's figure is final once CoinGecko publishes the next calendar day's data for both coins. For Dec 31, 2026, that means waiting for Jan 1, 2027 data, which fits the close time of Jan 1, 2027 05:00 UTC.
- **What source counts:** Only CoinGecko's historical-data tables. DefiLlama, CoinMarketCap, Circle's transparency page, Tether's attestations and spot prices do not count. CoinGecko's figures are circulating supply × price, so they can differ slightly from DefiLlama's. For example, CoinDesk shows USDT "total supply" of about $189B, while circulating supply is about $174–179B; DiaData says about $14B of USDT sits unissued in Tether's treasury (DiaData, undated). The resolution depends on CoinGecko's circulating-supply method.
- **Edge cases:**
  - A data glitch, such as a bad supply entry or a missing or mispriced row for one coin, could briefly put the ratio over 50% on CoinGecko. The rules say "any day" and do not mention data errors, so a glitch is a small path to YES. Whoever resolves the market would probably have to judge whether to accept it.
  - A USDT depeg would lower USDT's market cap through price as well as supply.
  - I could not reach CoinGecko directly. My fetch requests were blocked, so every figure below comes from DefiLlama-based secondary reporting.
- **Time left:** About 31 days (Nov 30 to Dec 31, 2026).

## 2. Reference classes and base rates
**Current gap.** As of Nov 29, 2026 (DefiLlama via search summary), USDT was about $173.5B and USDC about $69.6B, so USDC is about **40.1%** of USDT. To hit 50% by Dec 31, one of these must happen:
- USDC grows to about $86.8B with USDT flat: +$17B, or +25% in one month, which would also be about $5–6B above USDC's all-time high of about $79–81B in March 2026.
- USDT shrinks to about $139B with USDC flat: −$34B, or −20% in one month.
- Some combination, for example USDC +$8B (to about $77.6B) and USDT −$18B (to about $155B).

**Reference class A: how much the USDC/USDT ratio has risen in a single month.**
- The ratio has only risen this fast during a Tether stress event. In May–July 2022 (Terra/Luna collapse), USDT fell from about $83B to about $66B while USDC rose from about $49B to about $56B. The ratio went from about 59% to about 80–85% over roughly two months, with the biggest single month at about +20–25% relative. These figures are from my background knowledge of 2022 market data, not sources fetched for this brief.
- In 2024–2026, monthly ratio moves have been a few percentage points at most. USDT's share drifted from about 62% to about 59% over the year to July 2026 (Spark/DefiLlama summaries), and USDC's share moved only from about 21% to 24%.
- **Base rate:** About 1 qualifying month out of roughly 70+ months since 2020 (about 1–2%), and it needed a crisis specific to Tether.

**Reference class B: when the ratio was last at or above 50%.**
- USDC was above half of USDT through 2022 and into early 2023. It fell below 50% around mid-March 2023, when USDC briefly depegged after the Silicon Valley Bank collapse (background knowledge; approximate).
- Since then the ratio seems to have peaked at about 42–44% in Q1 2026. USDC was about $78–81B then (Artemis, Mar 13, 2026; Yahoo/Cryptonews Q1 2026), and USDT was about $183–185B.
- So the ratio has not reached 50% in about 3.7 years. Its 2026 high is still about 6–8 points short, and the current value is about 10 points short.

**Reference class C: largest one-month supply moves.**
- USDT's biggest monthly drop was about −$10B (about −12%) in May 2022. Bloomberg Law also describes November 2026 as USDT's "biggest monthly retreat since 2022", at roughly −$6–7B.
- USDC's biggest monthly gains have been about +$5–9B, during strong growth periods such as late 2024–early 2025 and Q1 2026.
- Neither number is close to the moves needed now.

## 3. Current state of the world (most recent first)
- **Nov 29, 2026:** DefiLlama shows USDT at about $173.5B, USDC at about $69.6B, total stablecoins about $278.6B, and a ratio of about 40.1% (search summary of DefiLlama).
- **Nov 25–26:** Total dollar-pegged supply was about $282–283B. USDT and USDC together saw about $15–17B of redemptions over 30 days (Crypto Briefing, Nov 26, 2026).
- **Nov 23:** Total was $284.44B (−1.53% for the week). USDT was $174.59B (−$641M, 61.4% share) and USDC was $68.72B (−$607M, 24.2% share). Ratio about 39.4% (Stablecoin Insider, Nov 23, 2026).
- **Nov 16:** Total $288.87B. USDT $175.33B, USDC $69.24B, ratio about 39.5% (Stablecoin Insider, Nov 16, 2026).
- **Nov 12:** USDC's weekly transparency window showed a net drop of about 1.3B tokens. The Nov 5 window showed about $69.2B in circulation, with redemptions exceeding new issuance (EdgeX news, Nov 2026).
- **Nov 9–11:** Glassnode reported a 30-day stablecoin contraction of $14.2B, the largest since June 2022. CryptoQuant reported USDT down $6.6B over 60 days (The Block, Nov 11, 2026). The steepest weekly drop of 2026 was −$6.66B in the week to Nov 7, when USDT went from $180.09B (Oct 31) to $177.00B (Nov 7).
- **Nov 8:** USDT about $176.9B and USDC about $70.4B, ratio about 39.8% (CoinMarketCap historical snapshot, Nov 8, 2026).
- **Nov 4:** Circle's Q3 filing showed USDC on-chain volume up 49% from a year earlier, average Q3 USDC circulation of about $73.3B, and reserve income under pressure (Mitrade, Nov 9, 2026).
- **Oct 2026:** USDT about $183.4B, about 60.6% share (DefiLlama via search summary). Tether's Q3 attestation showed $191.45B of reserves against $183.5B of liabilities as of Sep 30, 2026, with no reported depeg.
- **May 17, 2026:** Total stablecoin supply peaked at $315.54B and is down about $21B since (Crypto Briefing).
- **March 2026:** USDC hit an all-time high of about $79–81B (Artemis, Cointelegraph).
- **Trend:** Both coins are shrinking during a crypto risk-off period. Measured in percent, USDC has been shrinking about as fast as USDT or slightly faster, so the ratio has stayed flat at roughly 39–40% all month.
- **No crisis reported:** I found no reports of a USDT depeg, an enforcement action or a major exchange delisting as of late November 2026.
- **Scheduled before Dec 31:** Circle's and Tether's weekly and monthly attestations, the FOMC meeting in mid-December (rate changes affect stablecoin demand), and any GENIUS Act implementation milestones or deadlines. I could not confirm any specific regulatory deadline for USDT that falls in December 2026.

## 4. Drivers and scenarios
**Paths to YES (each unlikely in 31 days):**
1. **Tether crisis.** Examples: a reserve shortfall or attestation problem, US or EU enforcement, a forced delisting from major US-regulated venues under GENIUS Act rules, a hack or freeze, or a sharp drop in bitcoin or gold, which are part of Tether's reserves. Any of these could set off a run of more than $30B with money moving into USDC, as in 2022. Speculative commentary does raise delisting risk if Tether misses reserve-restructuring deadlines, but no event has been reported.
2. **Huge USDC inflows.** For example, a large institutional or exchange conversion such as Binance or another big venue switching base pairs, or tokenized-fund or treasury issuance adding more than $15B. That would be unprecedented in one month.
3. **CoinGecko data error.** A one-day glitch, such as a USDT supply misreport or a missing price, could push the published ratio over 50%. Small but not zero, given the "any day" wording.

**Paths to NO (default):** Both supplies keep moving together during the drawdown. The ratio stays around 38–42% until Dec 31.

## 5. Signposts
- **Toward YES:**
  - USDT trading below about $0.99 for any sustained period.
  - Tether redemptions above $5B in a single week.
  - News of an enforcement action, a missed or qualified attestation, or a delisting of USDT by Coinbase, Binance or another major venue.
  - USDC weekly mints above $5B.
  - The DefiLlama or CoinGecko ratio climbing above 43–45% by mid-December.
- **Toward NO:**
  - Routine attestations from both issuers and USDT holding its peg.
  - The ratio staying within 38–42%.
  - The time remaining simply running out.

## 6. Uncertainties
- I could not access CoinGecko's historical-data pages to check its exact daily market caps or whether it ever printed a ratio of 50% or more in 2026, for instance through a glitch. My figures are DefiLlama-based and passed through secondary sources, some of which were AI-generated summaries.
- Supply definitions differ between sources: USDT total versus circulating supply differs by about $14B. CoinGecko's ratio could be a little different from about 40%, but probably not by more than 1–2 points.
- Exact historical ratios for 2022–2023 come from my background knowledge, not sources fetched here.
- I could not confirm whether any regulatory deadline affecting USDT falls in December 2026.

## Sources
- [Stablecoin Market Cap Chart – DefiLlama](https://defillama.com/stablecoins)
- [Stablecoin Supply Snapshot: $284.44B, −1.53% in Week to 23 Nov 2026 – Stablecoin Insider](https://stablecoininsider.org/stablecoin-supply-snapshot-2026-11-23/)
- [Stablecoin Supply Snapshot 2026-11-16 – Stablecoin Insider](https://stablecoininsider.org/stablecoin-supply-snapshot-2026-11-16/)
- [Stablecoin Supply Snapshot 2026-11-09 – Stablecoin Insider](https://stablecoininsider.org/stablecoin-supply-snapshot-2026-11-09/)
- [Historical Snapshot – 08 November 2026 – CoinMarketCap](https://coinmarketcap.com/historical/20261108/)
- [Stablecoin supply drops $14.2 billion in largest contraction since 2022 bear market – The Block](https://theblock.co/news/ecosystems/2026-11-11-stablecoin-supply-drops-14-2-billion-largest-contraction-since-2022-bear-market-437907)
- [US-dollar stablecoin supply falls $20.7 billion in 2026 – Crypto Briefing](https://cryptobriefing.com/us-dollar-stablecoin-supply-falls-2026/)
- [Stablecoin market cap drops $21B since May peak – Crypto Briefing](https://cryptobriefing.com/stablecoin-market-cap-drops-21b-since-may/)
- [Tether's USDT Set for Biggest Monthly Retreat Since 2022 – Bloomberg Law](https://news.bloomberglaw.com/crypto/tethers-usdt-set-for-biggest-monthly-retreat-since-2022-1)
- [Stablecoin supply posts 2026's steepest weekly decline – GN Crypto](https://www.gncrypto.news/news/stablecoin-supply-2026-steepest-weekly-decline/)
- [USDC Redemptions at Circle Outpace Issuance by 1.3 Billion Tokens – EdgeX](https://pro.edgex.exchange/en-US/news/article/usdc-supply-shrinks-1-3b-as-circle-redemptions-top-mints)
- [Circle's USDC Transaction Volume Rises 49% – Mitrade](https://www.mitrade.com/insights/news/live-news/article-3-2240394-20261109)
- [USDC market cap nears $80B – Cointelegraph](https://cointelegraph.com/news/usdc-market-cap-nears-80b-uae-capital-flight-analyst)
- [Stablecoin Supply Hits $315B in Q1 as USDC Gains, USDT Slips – Yahoo Finance](https://finance.yahoo.com/markets/crypto/articles/stablecoin-crypto-supply-hits-315b-122608768.html)
- [USDT vs USDC: Market Share Dynamics – Spark](https://www.spark.money/research/stablecoin-competitive-dynamics-usdt-usdc)
- [USDT Hits $183B and USDC Holds $73B – CoinGape](https://coingape.com/usdt-hits-183b-and-usdc-holds-73b-as-no-other-stablecoin-breaks-the-5b-mark/)
- [What Is USDT? Tether Stablecoin Explained – BIT](https://www.bit.com/knowledge-hub/usdt-tether-stablecoin-explained)
- [DiaData USDT stablecoin page](https://www.diadata.org/map/global-stablecoins/stablecoin/usdt/)
- [Stablecoin Market Cap Live – Stablecoin.com](https://stablecoin.com/market-cap/)