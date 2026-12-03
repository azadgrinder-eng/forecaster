# Research brief: Will August be Bitcoin's best month of 2026?

## 1. Resolution mechanics
- **Market structure.** This is a multi-outcome market that resolves to whichever 2026 calendar month has the highest "Change" percentage on Binance's BTC/USDT monthly candle. The August outcome resolves YES if August's Change is the largest of all 12 months.
- **Ties go to August.** If two months tie, the earlier month wins. So if December exactly matches August, August still wins. December has to be strictly higher.
- **Finalization.** A monthly candle is final once the next month's candle is published. December's candle should be final when January 2027's candle opens on Binance at 00:00 UTC on Jan 1, 2027, before the market closes at 05:00 UTC. The resolver can also mark any month that can no longer win as "No" early.
- **Where things stand.** January through November 2026 are finished, so the only month that can still beat August is December. The August outcome is YES unless December's Binance BTC/USDT Change is above August's.
- **August's figure on Binance.** A Cryptometer listing of Binance BTC-USDT shows August 2026 at **+24.95%** (Cryptometer, via search snippet). CoinGlass-based reports also give 24.95% (CryptoTimes, Sep 1 2026). Other data providers show +23–25% (StatMuse; Cointelegraph; Canada News Group, Aug 31 2026). Only the Binance number counts. I could not open the Binance kline endpoint directly to confirm it.
- **December's starting price.** Two Binance-spot reports put the November close, which is roughly December's open, at **$59,269** and **$59,613** (search summary of Nov 30 coverage; Bitcoin Magazine, Nov 30 2026). December therefore has to close above about **$74,060–$74,490** on Binance to beat +24.95%. The exact threshold depends on Binance's actual December open price.
- **Edge cases.**
  1. Binance's "Change" is shown rounded to two decimals, and a tie favors August.
  2. Binance was hacked for about $6.3B on Oct 29, 2026, and paused withdrawals, possibly trading too. If Binance data is disrupted or its price breaks away from other exchanges, its candle could differ from the rest of the market. Only Binance's number counts.
  3. The rules don't say how "Change" is calculated. Binance normally uses close versus open of the month, and December's open is close to November's close.

## 2. Reference classes and base rates
1. **Does December gain 25% or more in any year?** Approximate CoinGlass-style December returns, from memory: 2013 −35%, 2014 −15%, 2015 +14%, 2016 +31%, 2017 +39%, 2018 −5%, 2019 −5%, 2020 +47%, 2021 −19%, 2022 −4%, 2023 +12%, 2024 −3%, 2025 about −3% (2026 opened near $87.5k per CoinGlass). That gives **3 of 13 Decembers (about 23%)** at +25% or more, and all three were in strong bull years. Sources put the average December at about +4–8%, with a median between about −3% and +2%. About half of Decembers closed lower (Motley Fool/Nasdaq; Yahoo Finance; Stocktwits, 2025).
2. **December after a red November.** A Motley Fool analysis says that since 2013, every red November was followed by a red December. My own check agrees: 2018, 2019, 2021, 2022 and 2025 all had a red November and then a December between −3% and −19%. That is **0 of 5** Decembers at +25% or more, though the sample is small.
3. **Any month gaining 25% or more in a bear market or after a big drop.** These rebounds are uncommon but do happen:
   - April 2018: about +33% after March 2018's −33%.
   - April and May 2019: about +30% and +52%, as the bear-market bottom turned.
   - January 2023: about +40% after the FTX crash in November 2022.
   - None in 2014 or 2022 (my recollection; not re-checked this session).

   Roughly 3–4 such months out of about 40–50 bear or recovery months gives **about 6–10% per month**. CryptoSlate found that after a down month, the next month was positive 55.3% of the time (2016–2025), which is no meaningful edge.
4. **Volatility model.** From about $60–61k on Dec 3, December needs roughly +20% to +23% in about 28 days, or a log-return of 0.19–0.21. With monthly volatility of about 15–17% (high-stress regime), that is about 1.2–1.45 standard deviations, or roughly **7–11%** under a no-drift lognormal model. Fat tails would raise this somewhat. Momentum, ETF outflows and history after red Novembers point lower.

## 3. Current state of the world (most recent first)
- **Dec 3, 2026:**
  - Early UTC: BTC about $58,958, down 1.2% over 24h, 24h range $58,758–$60,732 (CoinGlass).
  - 16:07 UTC: about $61,030, up 3.7% over 24h, after an overnight low near $57,848 (KuCoin daily report citing CoinGecko).
  - RSI(14) about 28.6, i.e. oversold (KuCoin, Dec 3 2026).
- **Dec 2, 2026:** BTC about $59,400–$59,800. Spot ETF outflows for a 10th straight day (Admiral Markets; Fortune; The Daily Coins). The Fear & Greed Index read 12, "Extreme Fear" (search summary).
- **Nov 30, 2026:** November closed down about 23–25%, the worst month since June 2022.
  - Low about $55.1–56k around Nov 21–22, a two-year low.
  - Eight straight red weekly closes.
  - Spot ETF outflows of about $5.8–6.2B for the month, the largest since launch (CoinDesk; Bitcoin Magazine; Incrypted; Bitfinex Alpha, Nov 30 2026).
  - Bitfinex called it the sixth negative month of 2026 and put BTC about 32% below its 2025 close.
- **Nov 26, 2026:** Binance said withdrawals were fully restored after the Oct 29 hack of about $6.3B. Binance says it covered the losses from its own funds (TheNextWeb; Cryptonomist, Nov 27 2026).
- **October 2026:** −7.3%. Coinbase open $83,556, close about $77,424. The Binance hack on Oct 29 caused the monthly low. Liquidations were $12.5B (SimpleMining; CryptoTicker; Crypto Briefing).
- **September 2026:** about +6–8%, closing near $83.5k (Cryptal; Blockworks; bGeometrics).
- **August 2026:** about +23–25% (Binance about +24.95%), from about $62–63k to about $78k. Drivers were short liquidations, about $1.9–3.5B of ETF inflows, a White House push for the CLARITY Act, and Treasury bond-market intervention (Cointelegraph; Crypto Briefing; CryptoTimes).
- **Other 2026 months (StatMuse):** Jan −10.2%, Feb −14.8%, Mar +1.8%, Apr +11.8%, May −3.6%, Jun −20.4%, Jul +7.3%. No month other than August comes close to 25%.
- **Scheduled before close:**
  - FOMC on **Dec 8–9, 2026**. One source frames a 25bp *hike* as the base case. A pause could set off a relief rally, and a 50bp hike could deepen the selloff (Bittime; InvestingLive).
  - CLARITY Act status is unclear. Reports conflict on whether it failed cloture or advanced (Crypto Briefing; InvestingLive; dates not confirmed).
  - Holiday liquidity and the Dec 31 monthly close.

## 4. Drivers and scenarios
**Paths to NO (December beats August):**
- **Capitulation-bottom rebound.** Something like January 2023 or April 2018: very oversold conditions plus short covering produce a rally to $74k+ by Dec 31.
- **Dovish surprise.** The Fed holds or signals cuts on Dec 9, possibly alongside a Treasury or liquidity move like the one that helped August.
- **Policy catalyst.** The CLARITY Act passes or another crypto-specific policy event lands.
- **ETF flows reverse** from record outflows to strong inflows.
- **Binance-specific divergence** that inflates Binance's December candle. This seems unlikely.

**Paths to YES (August stays best):**
- Bitcoin keeps drifting or chopping between $55k and $70k.
- The Fed hikes, which would follow the pattern of no December rally after a red November.
- A rally starts but tops out below $74k.

Even a strong +15–20% December would still resolve August YES.

## 5. Signposts
- **Toward NO:**
  - BTC reclaiming $66–68k by mid-December. Getting to the threshold would then need only about 10% more.
  - A dovish or no-hike FOMC outcome on Dec 9.
  - A turn to sustained daily ETF inflows.
  - A large short squeeze or liquidation cascade upward.
  - A CLARITY Act floor win.
- **Toward YES:**
  - A 25–50bp hike.
  - Continued ETF outflows.
  - A break below the November low of about $55k.
  - Any day after about Dec 20 with BTC still under about $65k. Each passing day without a rally sharply cuts the odds of December winning.
- **Key number:** Binance BTC/USDT has to close December above about **1.2495 × December's open**, roughly **$74.1–74.5k**.

## 6. Uncertainties
- **Exact Binance August value.** I couldn't confirm it directly; +24.95% comes from Cryptometer and CoinGlass-citing reports. Other providers show 23–25%.
- **Exact Binance December open.** Somewhere in $59.27–59.61k.
- **Binance trading after the hack.** Whether Binance spot trading was halted after Oct 29, and whether its BTC/USDT price differed from other exchanges, is unclear. This shouldn't matter for December unless disruption happens again.
- **Fed and CLARITY Act.** The Fed's actual policy direction (sources describe a hiking cycle) and the current status of the CLARITY Act.
- **Historical figures.** The December base rates come from secondary articles and my recollection of CoinGlass tables, and were not checked against Binance.

## Sources
- [Bitcoin ETFs Post $3.52B August Inflows as BTC Jumps 25% (Cointelegraph)](https://cointelegraph.com/markets/bitcoin-etf-best-month-2026-btc-up-25-august?amp=&amp=)
- [Bitcoin Monthly Returns This Year (StatMuse)](https://www.statmuse.com/money/ask/bitcoin-monthly-returns-this-year-for-the-month)
- [Bitcoin posts strongest August performance since 2017 (Crypto Briefing)](https://cryptobriefing.com/bitcoin-strongest-august-since-2017/)
- [Bitcoin Closes August Up 24% (Canada News Group, Aug 31 2026)](https://canadanewsgroup.com/2026/08/31/bitcoin-closes-august-up-24-percent-best-month/)
- [Bitcoin Price Gained 24.95% in August (CryptoTimes, Sep 1 2026)](https://www.cryptotimes.io/2026/09/01/bitcoins-first-positive-august-since-2021-comes-with-a-familiar-september-test/)
- [Bitcoin's August Results (Cryptal)](https://cryptal.com/en/blog/bitcoin-price-august-2026-analysis)
- [BTC-USDT (Binance) market data (Cryptometer)](https://www.cryptometer.io/data/binance/btc/usdt)
- [Bitcoin September Results (Cryptal)](https://cryptal.com/en/blog/bitcoin-september-results-2026)
- [Bitcoin September 2026 Update (Blockworks)](https://app.blockworks.com/report/bitcoin-september-2026-update)
- [Bitcoin Monthly Report — September 2026 (bGeometrics)](https://bgeometrics.com/reports/monthly/2026-09.html)
- [Bitcoin Price October 2026: Down 7.3% (SimpleMining)](https://www.simplemining.io/insights/post/bitcoin-market-report-october-2026)
- [Crypto Monthly Recap October 2026 (CryptoTicker)](https://cryptoticker.io/en/crypto-monthly-recap-october-2026/)
- [Crypto liquidations hit $12.5B in October 2026 (Crypto Briefing)](https://cryptobriefing.com/crypto-liquidations-october-2026-longs/)
- [Live updates: Bitcoin closes out November near the lows (CoinDesk, Nov 30 2026)](https://www.coindesk.com/tech/2026/11/30/live-news-tech-futures-rise-premarket-as-bitcoin-holds-near-usd59-000)
- [Bitcoin Price Trades Near $59,000 As November Closes (Bitcoin Magazine)](https://bitcoinmagazine.com/markets/bitcoin-price-trades-november-closes)
- [Bitcoin's Weak November Leaves December Exposed (Bitfinex Alpha)](https://blog.bitfinex.com/bitfinex-alpha/bitcoins-weak-november-leaves-december-exposed/)
- [Bitcoin closed November down 23% (Incrypted)](https://incrypted.com/en/bitcoin-closed-november-down-23-ethereum-down-26/)
- [Crypto Market Today, November 30, 2026 (Eurasia Business News)](https://eurasiabusinessnews.com/2026/11/30/crypto-market-today-november-30-2026-bitcoin-ends-its-worst-month-since-2022-below-60000/)
- [Binance fully reopens withdrawals after $6.3B hack (TheNextWeb)](https://thenextweb.com/news/binance-withdrawals-reopen-6-3bn-hack-recovery-complete)
- [Binance reopens withdrawals after $6.3 billion hack (Cryptonomist, Nov 27 2026)](https://en.cryptonomist.ch/2026/11/27/binance-withdrawals-reopening/)
- [2026 Binance hack (Wikipedia)](https://en.wikipedia.org/wiki/2026_Binance_hack)
- [Current price of Bitcoin for December 2, 2026 (Fortune)](https://fortune.com/article/price-of-bitcoin-12-02-2026/)
- [Bitcoin Price Today 2 December 2026 (Admiral Markets)](https://admiralmarkets.com/analytics/traders-blog/bitcoin-price-today-2-december-2026-etf-outflows)
- [Crypto market today, 2 Dec 2026 (The Daily Coins)](https://thedailycoins.io/2026/12/crypto-market-today-2026-12-02/)
- [Crypto Daily Market Report Dec 3 2026 (KuCoin)](https://www.kucoin.com/news/articles/crypto-daily-market-report-december-3-2026)
- [Bitcoin Price Today (CoinGlass)](https://www.coinglass.com/currencies/BTC)
- [Bitcoin Price in 2026 historical data (CoinGlass)](https://www.coinglass.com/currencies/BTC/historical-data/2026)
- [Here's What History Says to Expect for Bitcoin in December (Nasdaq/Motley Fool)](https://www.nasdaq.com/articles/heres-what-history-says-expect-bitcoin-december)
- [Here's What History Says to Expect for Bitcoin in December (Yahoo Finance)](https://finance.yahoo.com/news/heres-history-says-expect-bitcoin-173000872.html)
- [How Crypto Does In December (Stocktwits)](https://cryptotwits.stocktwits.com/p/how-crypto-does-in-december)
- [What to watch for in December (Blockworks)](https://blockworks.co/news/btc-november-recap-december-outlook)
- [Bitcoin price has never ended a year higher after a start this bad (CryptoSlate)](https://cryptoslate.com/bitcoin-price-has-never-ended-a-year-higher-after-a-start-this-bad-can-2026-break-the-pattern/)
- [Bitcoin's monthly losses break records but history says a turnaround is brewing (Cointelegraph)](https://cointelegraph.com/news/bitcoin-s-monthly-losses-break-records-but-history-says-a-turnaround-is-brewing)
- [November 2026 FOMC Results and Their Impact on the Crypto Market (Bittime)](https://www.bittime.com/en/blog/hasil-fomc-november-2026)
- [After the failed Clarity Act vote, Bitcoin could extend losses (InvestingLive)](https://investinglive.com/cryptocurrency/after-the-failed-clarity-act-vote-bitcoin-could-extend-losses-if-the-fomc-delivers-a-hawkish-surprise/)
- [Senate advances CLARITY Act (Crypto Briefing)](https://cryptobriefing.com/senate-advances-clarity-act-bitcoin-price-outlook-slightly-optimistic/)