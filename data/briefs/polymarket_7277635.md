# Research brief: Will the average Ornn OCPI-B200 index value for December 2026 be above $9.00?

*Prepared 2026-12-03. Every page fetch failed (data.ornn.com, index.ornn.com/docs, Quiver Quant and the news sites all returned "proxy refused the connection"). All figures below come from search-result snippets of those pages, not from pages I read in full. Snippets are often cached copies and can be stale.*

---

## 1. Resolution mechanics

- **What counts as YES:** the arithmetic mean of the finalized daily settled values of Ornn's OCPI-B200 index dated December 1–31, 2026, rounded to the nearest cent, must be strictly above $9.00. A mean of exactly $9.00 resolves NO. In practice the unrounded mean needs to be at least about $9.005.
- **Finalization:** a day's value counts as finalized once the next day's value is published. Revisions after that are ignored. The Dec 31 value is finalized when the Jan 1, 2027 value comes out. Values not finalized by 11:59 PM ET on Jan 7, 2027 are left out, and the mean uses whatever is finalized by then.
- **Who decides:** Ornn's published data at data.ornn.com/markets/b200 is the source. There is a correction window of up to 7 days for clearly erroneous data. If the index is discontinued or its methodology or unit changes so that no December values exist, "another credible source" is used, and failing that it resolves 50-50. Other B200 indices (Silicon Data showed ~$6.94–7.21 in late November) run far below Ornn's. That fallback would therefore very likely mean NO, but the scenario looks very unlikely.
- **Edge cases:**
  - Ornn's methodology reportedly says the index "settles once per trading day." Whether weekends and holidays (Dec 25, Dec 31/Jan 1) get their own settles is unconfirmed. A Blockspace report of a record set "on Sunday" suggests weekend values exist. If some days are missing, the average simply uses fewer values.
  - The question closes Jan 1, 2027 04:59 UTC, before the Dec 31 value is finalized. Resolution itself can wait until Jan 7.
- **How the index is built (secondary sources):** a volume-weighted, winsorized average of transacted rental prices (not posted list prices) from 30+ neoclouds plus hyperscaler sublease capacity. The methodology is dated July 24, 2026 and cites IOSCO benchmark principles. It also discloses that Ornn affiliates sell GPU capacity, which is a conflict of interest. The index is on Bloomberg, and ICE lists futures on it (symbol BKL). Trading volume behind each print is not published.

## 2. Reference classes and base rates

**A. Where the latest value sits against the threshold, and how far the index moves within a month.**
- The last known value is **$8.95 on Dec 1** (Quiver Quant citing Ornn, ~Dec 1–2). That is 0.6% below the threshold and the lowest value in the past 30 days (30-day range $8.95–$9.94).
- Daily moves are large and partly reverse:
  - Nov 24: $9.07
  - Nov 25: $9.76 (+7.6% in a day)
  - Nov 26: $9.78
  - Nov 30: $9.25
  - Dec 1: $8.95 (−3.2%)
- Moves within a month in 2026 have often been 20–30%:
  - May 30 $6.11 → Jun 21 $4.22 (−31% in about 3 weeks)
  - Oct 11 $7.45 → Oct 25 $9.70 (+30% in 2 weeks)
  - Nov 8 peak ~$9.94 → Nov 23 $9.06 (−8.8%)
- **Rough implication:** with daily volatility of about 3%, a December average starting near $8.95 has a standard deviation of very roughly ±$0.50–0.90. The threshold sits almost exactly at the starting point, so the trend over the month decides the outcome. This is a near coin-flip before considering drift.

**B. Month-over-month direction of the monthly average in 2026.** Approximate path from snippets:

| Date | Value ($/GPU-hr) |
|---|---|
| Early March | 2.31 |
| ~April | 4.95 |
| May 30 peak | 6.11 |
| June 21 | 4.22 |
| Late July | 6.58 |
| Oct 11 | 7.45 |
| Oct 25–26 | ~9.70–9.76 |
| October average | 9.54 |
| November | ~9.4–9.5 (all daily values in the 30 days to Nov 30 were $9.06–$9.94; BigGo put the "past month" figure at $9.49) |

- Roughly 5–6 of about 8 month-to-month changes were up.
- The most recent change (Oct → Nov) was slightly down, and the series has fallen about 10% since the Nov 8 peak.
- Down months have tended to come in streaks (late May to June fell for about 3 weeks in a row).

**C. Persistence of monthly averages.** In November the monthly average (~$9.4–9.5) stayed close to the Nov 1 value ($9.44) despite swings within the month. If December behaves the same way, the average lands near $8.95–9.25, right at the line.

**Caveats:**
- I could not get a full daily series, so these frequencies are approximate.
- Some snippet figures look inconsistent. For example, an October average of $9.54 is hard to square with $7.45 on Oct 11 unless late October was very high. One November figure of $9.07 was labeled "November-to-date" and may actually be a spot value.

## 3. Current state of the world (most recent first)

- **Dec 1, 2026:** OCPI-B200 at $8.95, a 30-day low (Quiver Quant citing Ornn, ~Dec 1–2). H100 SXM on Ornn at $2.87, down about 5% over 30 days (range $2.78–3.53) (data.ornn.com H100 page, Dec 1). Weakness is broad across GPU types.
- **Nov 30:** B200 at $9.25, 30-day range $9.06–9.94 (data.ornn.com/markets/b200 page title). A trader made a large bet against the December average being above $9.20 (Quiver Quant, Nov 30). I'm noting it only as a sign of sentiment, not as a price.
- **Nov 27:** Polymarket listed B200 and B300 perpetual futures on Ornn's index (averaged over the latest 24 hourly readings). This adds attention and hedging activity but should not mechanically affect a transaction-based index.
- **~Nov 26:** A SemiAnalysis client note, as reported by Wccftech and Xenospectrum, says SpaceX cut spot quotes for small Blackwell clusters to $10–12 per GPU-hour from about $15–15.50. It also says Anthropic is not renewing its lease on about 50,000 H200s, which SpaceX is offering from early 2027 at about $5 per GPU-hour. Both point to more Blackwell and Hopper supply and pressure on prices.
- **Nov 25–26:** B200 at $9.76–9.78 and B300 at $10.81 (Polymarket guide / Quiver Quant). The B300 premium over B200 is about 11%.
- **Nov 22–24:** B200 at $9.06–9.08, down 8.8% from the Nov 8 peak (BigGo / Ornn comparison page). H200 at about $6.53–6.70.
- **Mid-November:** B200 peaked around $9.84–9.94. CryptoBriefing reported Ornn data showing rents rising across GPU generations, and 24/7 Wall St (Nov 15) said rental data contradicts Burry's fast-depreciation thesis. Burry and Ken Griffin publicly warned that rents could go into "freefall" once supply catches up.
- **October:** B200 rose about 30% in two weeks to $9.70 on Oct 25 (FourWeekMBA). Compute Desk reported B300 on-demand prices at a record after 17 straight up days in mid-October, with B300 at about $7–10 per hour and Supermicro supply as a constraint.
- **Scheduled before Dec 31:**
  - No Ornn methodology change I could find.
  - Holiday period (Dec 24–Jan 1), when enterprise and research demand for short-term spot rentals may soften. There is no December history for this index to confirm that.
  - Possible frontier-model releases. Tom Tunguz documented B200 spot spikes after model launches earlier in 2026.
  - Continued Rubin and B300 ramp news.

## 4. Drivers and scenarios

**Paths to YES (average ≥ $9.005):**
- Mean reversion back into the $9.06–9.94 band that held for all of November. The $8.95 print may be a one-day dip like Nov 22–24, which bounced to $9.76 within a day.
- A demand shock: a major model release or a big training or inference buildout that soaks up spot B200 capacity. Earlier spikes were 30% in 2 weeks.
- Blackwell supply stays tight (Supermicro or CoWoS limits, B300 still at a premium), keeping B200 as the substitute.

**Paths to NO:**
- The downtrend continues: −10% from the Nov 8 peak and a 30-day low on Dec 1, together with broader softness (H100 −5% over 30 days, H200 weak).
- More supply: SpaceX/xAI cutting Blackwell quotes, Anthropic's H200 capacity coming back to the market (from early 2027, but it may affect pricing expectations now), and B300/GB300 and Rubin ramps pushing B200 down the value curve.
- A holiday lull lowers spot transaction prices in late December.
- Small moves are enough: even a flat December around $8.95 resolves NO. Being below the line by only 5 cents means the tie goes to NO.

**Key dependency:** whether Dec 1 marks the start of a downtrend, like the 3-week slide in June, or is noise inside a range.

## 5. Signposts

- **Daily Ornn B200 settles for Dec 2–10 (strongest signal).** Each day's value carries about 1/31 weight. If the first ~10 days average below $8.80, the rest of the month would need to average about $9.10 or more, so the odds drop sharply. A quick return above $9.30 would favor YES.
- **H100/H200 indices on Ornn:** a continued broad decline is bearish for B200.
- **Neocloud spot quotes:** more reports of Blackwell price cuts (SpaceX, CoreWeave, Lambda, Nebius) are bearish. Reports of sold-out Blackwell capacity are bullish.
- **Frontier model launches in December:** historically bullish for spot B200 rates.
- **B300 vs B200 spread:** if the B300 premium narrows (more B300 supply), that is bearish for B200.
- **Any Ornn methodology notice, index outage or revision:** adds resolution risk.

## 6. Uncertainties

- **Exact Dec 2–3 values:** I could not get the live page.
- **Full daily history and precise monthly averages:** the November average and Oct/Nov figures conflict across sources.
- **Weekend and holiday settles:** whether they exist affects how many days count and how much weight late-December holidays get.
- **Trading volume behind the index:** if volume is thin, a few trades can move a day's settle, which helps explain the ±7% daily jumps. A single large transaction could swing a day.
- **How seasonal the GPU spot market is in December:** there is no prior December for this index.
- **The SpaceX/Anthropic reports:** they come from a single secondary source (a SemiAnalysis client note), and their effect on B200 pricing specifically is unclear.

## Sources
- [B200 Price: $9.25/hr (Nov 30, 2026) – Ornn](https://data.ornn.com/markets/b200)
- [H100 Price: $2.87/hr (Dec 1, 2026) – Ornn](https://data.ornn.com/markets/h100-sxm)
- [B200 vs RTX PRO 6000 (Nov 22, 2026) – Ornn](https://data.ornn.com/markets/compare/b200-vs-rtx-pro-6000)
- [GPU Cloud Price Comparison 2026 – Ornn](https://data.ornn.com/gpu-cloud-price-comparison)
- [A trader just placed a $19K bet against B200 average rental price in December 2026 being above $9.20 – Quiver Quant](https://www.quiverquant.com/news/A+trader+just+placed+a+$19K+bet+against+B200+average+rental+price+in+December+2026+being+above+$9.20)
- [A trader just placed a $14K bet on B200 average rental price in December 2026 being above $9.40 – Quiver Quant](https://www.quiverquant.com/news/A+trader+just+placed+a+$14K+bet+on+B200+average+rental+price+in+December+2026+being+above+$9.40)
- [Compute Futures: Trade GPU Rental Prices on Polymarket – startpolymarket.com](https://startpolymarket.com/guides/polymarket-compute-futures/)
- [Burry Says Nvidia Chip Rental Prices 'Have Some Catching Up to Do' – BigGo Finance](https://finance.biggo.com/news/665b5394-0763-4917-94b3-00c45b8b9e97)
- [Ornn Exchange data shows GPU rental prices climbing month-on-month – CryptoBriefing](https://cryptobriefing.com/ornn-exchange-gpu-rental-prices-rising/)
- [Nvidia B200 Rent Jumped 30% in Two Weeks to $9.70 an Hour – FourWeekMBA](https://fourweekmba.com/ai-nvidia-b200-rent-jumped-30-in-two-weeks-to-9-70-an-hour/)
- [Nvidia B200 Rental Prices Jump 23.5% as GPU Credit Tightens – FourWeekMBA](https://fourweekmba.com/ai-b200-rents-rose-23-5-since-august-as-gpu-credit-tightened/)
- [Nvidia's B200 GPU rental rates surge 74% in three months – CryptoBriefing](https://cryptobriefing.com/nvidia-b200-gpu-rental-rates-surge/)
- [Ornn B200 rentals hit record – Blockspace](https://blockspace.media/insight/ornn-b200-rentals-hit-record/)
- [B200 GPU pricing, spot market & model releases – Tom Tunguz](https://tomtunguz.com/b200-gpu-pricing-spot-market-model-releases/)
- [smbom.com report on B200 June 2026 decline](https://www.smbom.com/news/47894)
- [SpaceX reportedly slashes Blackwell GPU spot rental prices to $10–12/hour – Wccftech](https://wccftech.com/spacex-reportedly-slashes-blackwell-gpu-spot-rental-prices-to-10-12-hour-as-anthropic-dithers-on-renewing-its-compute-contract-for-50000-h200s/?type=Enterprise)
- [SpaceX GPU pricing / Anthropic contracts – Xenospectrum](https://xenospectrum.com/en/spacex-gpu-pricing-anthropic-contracts/)
- [Michael Burry Warned AI Chips Would Lose Value Fast. New Data Suggests He Was Wrong – 24/7 Wall St (Nov 15, 2026)](https://247wallst.com/investing/2026/11/15/michael-burry-warned-ai-chips-would-lose-value-fast-new-data-suggests-he-was-wrong/)
- ['Freefall': Ken Griffin's GPU Warning Gets Blunt Backing From Michael Burry – IBTimes](https://www.ibtimes.co.uk/burry-griffin-warning-gpu-price-collapse-1829051)
- [Blackwell Ultra GPU rental prices climb 17 straight days to a record high – CryptoBriefing](https://cryptobriefing.com/blackwell-ultra-gpu-rental-prices-record-high/)
- [Ornn Compute Price Index (OCPI) B200 Future – ICE](https://www.ice.com/products/83050009)
- [OCPI H100 Future contract spec – ICE](https://www.ice.com/products/83050006/Ornn-Compute-Price-Index-OCPI-H100-Future)
- [B200 Rental Price Index – Silicon Data](https://www.silicondata.com/products/silicon-index/b200)
- [GPU Price Chaos: Four Indices Diverge – KuCoin News](https://www.kucoin.com/news/flash/gpu-pricing-disarray-four-indices-diverge-market-lacks-consensus)