# Research brief: NEAR price at 12:00 AM EST on Jan 1, 2027, band $6.5000–$6.9999

## 1. Resolution mechanics
- **What YES requires:** the average of the 60 per-second values of CF Benchmarks' NEARUSD_RTI in the minute before 12:00 AM EST on Jan 1, 2027 must be between $6.5000 and $6.9999. That moment is 05:00 UTC, which matches the close date. The minute runs from 04:59:00 to 04:59:59 UTC on Jan 1, 2027.
- **Who decides:** CF Benchmarks' Real Time Index is the source. Coinbase, CoinGecko, Google and similar sites do not count. The RTI combines prices from several constituent exchanges, so it can differ from any single venue by a few cents. That only matters if the price is very close to $6.50 or $7.00.
- **Edge cases:**
  - This is one bucket in a ladder of price ranges. A price of $7.0000 or higher, or below $6.5000, resolves NO.
  - A 60-second average makes a brief spike unlikely to decide the outcome.
  - Possible ambiguities include a CF Benchmarks outage or a methodology change for the RTI. I did not check CF's fallback rules.
  - The year-end settlement falls on a holiday, when liquidity is thin.

## 2. Reference classes and base rates
**Required move.** Spot is about $2.95–$3.05 (Nov 27–29, 2026). Reaching $6.50 needs about +117%, and reaching $7.00 needs about +133%, within about 32 days. In log terms, the band is ln(6.5/3.0) = 0.77 to ln(7.0/3.0) = 0.85.

**A. Lognormal volatility model (my own calculation).**
- NEAR's 2026 realized volatility is very high: +122–143% in one month (Sept–Oct) and roughly −50% from the October high.
- At 100% annualized volatility, the 32-day standard deviation is about 0.30. P(≥$6.50) ≈ 0.45% and P(≥$7.00) ≈ 0.2%, so the **band is about 0.25%**.
- At 130% annualized volatility, the standard deviation is about 0.385. P(≥$6.50) ≈ 2.2% and P(≥$7.00) ≈ 1.4%, so the **band is about 0.8%**.
- Fat tails could roughly double these figures. Even so, the band stays around 1% or less.

**B. NEAR's history of monthly gains above +100%.**
- Such months are rare: a handful out of roughly 70 months of trading.
- Examples: the 2021 bull run (Aug–Sept 2021), and the Sept–Oct 2026 move of about +122–143%, which went from about $2.3 to about $5.2–6.0 (24/7 Wall St., Oct 1 & Oct 7, 2026; CryptoTimes, Oct 6, 2026).
- One tracker lists December 2023 (+95%) as NEAR's best month since mid-2022 (CFGI, as of Sept 2026). That month still falls short of the +117% needed here.
- My rough estimate: about 3–6% of months see a doubling or more. Landing inside a 7.4%-wide band after such a move is less likely still. Most +100% months end well above or below a band this narrow.

**C. Price-level context.**
- The 2026 high is about $5.90–6.00 (Oct 10–12, 2026). The October high is said to have been about $5.90 (U.Today/Blockchain.News, Nov 27), and Binance briefly touched $6.00 (crypto.news, October).
- YES therefore requires a new 2026 high about 10–15% above the October peak, reached from a much weaker starting point.
- The all-time high was about $20 (Jan 2022), so there is no resistance at that level.

## 3. Current state of the world (most recent first)
- **Nov 28–29, 2026:** NEAR is about $2.94–$3.01, with a market cap of about $3.9B (Coinbase; CMC-cited reports, Nov 28).
- **Nov 29, 2026:** BTC is about $58,900 and ETH about $1,634, after a roughly 25% drop in BTC during November. BTC is about 39% below its Jan 14, 2026 high (The Company Chronicle, Nov 29; Sunday Guardian). The Fear & Greed index has been reported at 10, "Extreme Fear" (CoinCodex; the date is unclear).
- **Nov 27, 2026:**
  - NEAR fell from $3.10 to $2.98 in one hour, and about $830k of long positions were liquidated (TokenPost, Nov 27).
  - Analysts put resistance at $3.20–$3.30 and support at $2.80, with the November low near $2.60 (U.Today; Blockchain.News, Nov 27).
  - US spot BTC ETFs had net outflows of $389M on that day (Coinglass).
  - NEAR AI released E2EE v3 (ad-hoc-news).
- **Nov 25, 2026:** US spot NEAR ETFs took in $16.2M, all into Bitwise's fund (ticker NRR). Cumulative net inflows are about $92.6M (Blockchain.News, Nov 26).
- **Nov 18, 2026:** NEAR rose 3.9% to $3.38 on the issuance-cut news (KuCoin/crypto.news).
- **Nov 16, 2026:** HSP-029 was finalized after the 14-day Security Council review passed with no veto. It cuts maximum annual issuance from 2.5% to 1.6% over 24 months, avoiding about 11.8M NEAR of new issuance. The vote closed on Nov 2 with 99.96% support (cryptonews.net; KuCoin).
- **Nov 17, 2026:** An MPC node incident affected Chain Signatures. The node was removed by onchain vote and key shares were rotated (ad-hoc-news).
- **Over the past month:** NEAR is down about 31–39% (aggregator snapshots).
- **Nov 9, 2026:** Talos integrated NEAR Intents. Cumulative Intents volume is reported above $32–40B.
- **Oct 10–12, 2026:** The 2026 high of about $5.90–6.00 was set, after the Bitwise NEAR spot ETF launched (Sept 29 per one outlet; SEC effectiveness Sept 24).
- **Scheduled before Jan 1, 2027:** I found no NEAR-specific scheduled catalyst. The Grayscale NEAR Trust ETF conversion (filed Jan 2026) has no status update that I could find. Macro events include a December FOMC meeting (mid-December, typical schedule; date not verified) and newly proposed US tariffs (Traders Union).

## 4. Drivers and scenarios
**Paths to YES (all low probability):**
- A sharp crypto-wide V-shaped reversal combined with a NEAR-specific squeeze, similar to the Sept–Oct 2026 run of about +130% in roughly a month. The precedent shows NEAR can do this, but that run started from a neutral or bullish market. Today the market is in extreme fear and BTC is falling.
- A surprise catalyst. Examples would be the Grayscale ETF approval, a large exchange or institutional announcement, a big jump in ETF inflows, or a NEAR AI or Intents narrative surge. Even then, the price would have to finish inside the $6.50–$7.00 band, not simply above $6.50.

**Paths to NO:**
- The base case: the price stays roughly in a $2–$4.5 range. That alone covers well over 95% of outcomes.
- An extreme rally that overshoots $7 or ends below $6.50 at the deadline.

## 5. Signposts
- **Moves the probability up meaningfully:**
  - NEAR reclaims $4–4.5 by mid-December. At $4.5, the band needs only about +45–55%, and a 15-day probability becomes low single digits.
  - BTC quickly recovers above $70k.
  - Daily NEAR ETF inflows exceed $50M.
  - An announced Grayscale ETF approval.
- **Moves it down:**
  - NEAR loses $2.60–2.80.
  - BTC breaks below $55k.
  - Continued ETF outflows.
  - Each week that passes without a rally shrinks the remaining time, and the chance falls toward zero.

## 6. Uncertainties
- I could not get an exact Nov 30 price or an exchange-grade RTI value. The best estimates are $2.94–$3.05.
- I could not verify a precise monthly-return series for NEAR, so the base rate in reference class B is approximate.
- I could not measure NEAR's current implied volatility or confirm its realized volatility. My calculations assume 100–130%.
- I found no confirmed December catalysts and no Grayscale ETF status update.
- Some aggregator pages show stale and conflicting prices ($1.84–$4.89). I relied on late-November dated reports.

## Sources
- [Coinbase – NEAR Protocol price](https://www.coinbase.com/price/near-protocol)
- [CoinGecko – NEAR price](https://www.coingecko.com/en/coins/near)
- [Blockchain.News – NEAR price prediction, Nov 26, 2026](https://blockchain.news/news/20261126-price-prediction-near-etf-inflows-and-a-token-issuance)
- [Blockchain.News – NEAR price prediction, Nov 27, 2026](https://blockchain.news/news/20261127-price-prediction-near-supply-cut-and-etf-inflows-give)
- [Blockchain.News – Nov 24, 2026](https://blockchain.news/news/20261124-price-prediction-price-near-inflation-cut-support-meets-fragile-momentum)
- [U.Today – NEAR price analysis for Nov 27](https://u.today/price-analysis/near-protocol-near-price-analysis-for-november-27-first-resistance-amid-token-issuance-drop)
- [TokenPost – NEAR falls 3.68% to $2.98](https://www.tokenpost.com/news/investing/63704)
- [KuCoin News – NEAR rises 3.91% after issuance cut](https://www.kucoin.com/news/flash/near-protocol-rises-3-91-after-token-issuance-cut-to-1-6)
- [Cryptonews.net – House of Stake votes to cut issuance 36%](https://cryptonews.net/news/altcoins/33698883/)
- [ad-hoc-news – MPC node security update](https://ad-hoc-news.de/boerse/news/marktberichte/near-protocol-price-mpc-node-security-update-sets-operator-actions/70562852)
- [ad-hoc-news – NEAR AI E2EE v3](https://ad-hoc-news.de/boerse/news/marktberichte/near-protocol-price-near-ai-launches-e2ee-v3-with-full-field-encryption/70564004)
- [Bybit – NEAR price](https://www.bybit.com/en/price/near/)
- [CoinCodex – NEAR](https://coincodex.com/crypto/near-protocol/)
- [24/7 Wall St. – NEAR up 122% in a month (Oct 7, 2026)](https://247wallst.com/investing/cryptocurrency/2026/10/07/near-protocol-is-up-122-in-a-month-while-bitcoin-gained-8-can-the-rally-last/)
- [24/7 Wall St. – NEAR soars 156% in three months (Oct 1, 2026)](https://247wallst.com/investing/cryptocurrency/2026/10/01/near-protocol-soars-156-in-three-months-is-it-too-late-to-buy-or-is-solana-a-safer-choice/)
- [CryptoTimes – NEAR jumps 128% to $5.17 (Oct 6, 2026)](https://www.cryptotimes.io/2026/10/06/near-price-jumps-128-in-a-month-as-ai-intents-and-hack-recovery-align/)
- [crypto.news – NEAR rallies toward $6](https://crypto.news/can-near-price-reach-10/)
- [ad-hoc-news – NEAR 5.02 USD (Oct 21, 2026)](https://www.ad-hoc-news.de/boerse/news/marktberichte/near-protocol-price-gains-5-01-percent-to-5-02-usd/70383308)
- [CFGI – NEAR monthly report](https://cfgi.io/near-monthly-report/)
- [Cryptobriefing – Bitwise NEAR ETF clears NYSE Arca/SEC](https://cryptobriefing.com/bitwise-near-etf-nyse-arca-sec-approval/)
- [Cointelegraph – Grayscale files to convert NEAR trust to ETF](https://cointelegraph.com/news/grayscale-files-to-convert-near-trust-to-etf)
- [The Company Chronicle – Crypto prices Nov 29, 2026](https://thecompanychronicle.com/story/crypto-prices-today-november-29-2026)
- [Sunday Guardian – BTC at $59,403](https://sundayguardianlive.com/business/bitcoin-price-today-btc-trades-at-59403-5509-lakh-is-bitcoin-preparing-for-its-next-big-move-check-market-trends-price-snapshot-more-329486/)
- [Fortune – Bitcoin price Nov 25, 2026](https://fortune.com/article/price-of-bitcoin-11-25-2026/)
- [CryptoTimes – BTC rebounds to $61,800 (Nov 27, 2026)](https://www.cryptotimes.io/2026/11/27/bitcoin-price-today-btc-rebounds-slightly-to-61800-amid-growing-public-key-exposure-concerns/)
- [Coinglass – BTC](https://www.coinglass.com/currencies/BTC)
- [Traders Union – US trade policy risk for NEAR](https://tradersunion.com/news/cryptocurrency-news/show/4456379-near-faces-risk-from-us/)