## Research brief: Will the general US tariff rate on EU imports be ≥10% on Jan 1, 2027?

*Prepared 2026-12-02. Method note: every WebFetch call was refused by the proxy, so the facts below come from search-result summaries of the listed pages, not from reading the full documents. The Federal Register and USTR primary documents should be checked directly before final calibration.*

---

### 1. Resolution mechanics

- **YES** if the general import tariff rate on EU-origin goods that is actually being collected on Jan 1, 2027 is **≥10%**. The threshold is inclusive, so exactly 10% resolves YES.
- **What counts:** universal tariffs plus EU-specific general tariffs, added together if more than one applies. Product-specific duties are excluded: Section 232 steel/aluminum at 50%/25%, autos, AD/CVD, and product exemptions. Announced, proposed, paused or suspended tariffs do not count.
- **Who decides:** the market operator, reading the rules. No named data source is given beyond the examples.
- **Key precedent in the rules:** the Jan 1, 2026 example lists the EU at "15% Reciprocal Tariff 'Floor' (EO 14326)". That floor was MFN-inclusive: the extra duty topped up MFN to 15% and was zero for goods with MFN ≥15%. So the resolver counts the headline floor or cap figure, not the effective average add-on. Under the same logic, today's EU rate reads as **10%**.
- **Edge cases and ambiguities:**
  - **(a) Headline vs. add-on.** The current EU duty is "10% inclusive of MFN": Section 301 duty = 10% minus MFN, and zero where MFN ≥10%. A literalist could argue the "general rate" is less than 10%, but the 2026 example argues strongly against that reading.
  - **(b) Partial court relief.** If a court vacates the tariff only for named plaintiffs, or only for some countries, it is still "being collected" from everyone else, which should still mean YES.
  - **(c) Timing.** The close is 2027-01-01 04:59 UTC, which is Dec 31 at 11:59 pm Eastern. Anything effective "12:01 a.m. Jan 1" is right at the boundary.

### 2. Reference classes and base rates

1. **Continuity of a ≥10% general US tariff on the EU since April 2025.**
   - 10% IEEPA baseline from Apr 5, 2025.
   - 15% MFN-inclusive floor from Aug 7, 2025.
   - After the Supreme Court struck down the IEEPA tariffs (Feb 2026), a 10% Section 122 surcharge took over. My recollection, not verified this session, is that there was no gap.
   - Section 122 expired Jul 24, 2026. The 10% Section 301 forced-labor duty took effect the **same day** (Honigman; Kroll).
   - Result: about 20 months and three changes of legal basis, and as far as I could find, no day with the EU general rate below 10%. Each time one legal basis lapsed or was struck down, the administration put a replacement in place with no gap.
2. **Federal Circuit stays of CIT rulings against broad tariffs.**
   - May 2025: CIT struck down the IEEPA tariffs (V.O.S. Selections). The Federal Circuit granted an administrative stay within about a day, and collection continued until the Supreme Court ruled about 9 months later. This is from memory.
   - May 7, 2026: CIT ruled the Section 122 tariffs unlawful but limited the injunction to the named plaintiffs. The government appealed on May 8, and the Federal Circuit entered an administrative stay on May 12. Collection continued for everyone until expiry (Skadden, May 2026; Troutman; Morgan Lewis).
   - Result: in 2 of 2 cases, a CIT loss did **not** stop general collection within weeks.
3. **Section 301 actions repealed or cut quickly.** The 2018–19 Section 301 tariffs on China ran for more than 6 years, changing only through formal modification processes. Section 301 actions have no statutory expiry (SEC filings summarized by search). Quick removal within a month without a deal is very rare.

### 3. Current state of the world (most recent first)

- **Dec 1, 2026:** EU trade ministers renewed Commissioner Šefčovič's negotiating mandate. The EU aims to keep 15% on cars and **10% on other goods**, and insists on the 15% all-inclusive Turnberry ceiling. Steel and aluminum are the main dispute, with about €22bn of exports at risk (Wisevoter, Dec 1, 2026; Euronews, Dec 1, 2026).
- **EU Regulation 2026/1455 checkpoint:** the Commission may suspend EU concessions if US duties above 15% on steel and aluminum derivatives continue past **Dec 31, 2026** (EUR-Lex). That could provoke escalation, but any escalation would push the rate up, not down.
- **Nov 25, 2026:** USTR proposed Section 301 "overcapacity" tariffs on 14 economies. For the EU the proposal is **15%, net of MFN and the existing forced-labor 301 duty**, so roughly 15% all-in, with an alternative of up to 20% if talks are "unsatisfactory". The proposed action would end Dec 1, 2028. Timeline:
  - Comments and requests to appear are due **Jan 5, 2027**.
  - Hearings start **Jan 25, 2027**.
  - No effective date has been announced.
  - Sources: USTR EU FRN; Skadden, Dec 2026; Holland & Knight, Nov 2026; Traders Agency.
  - This **cannot take effect before Jan 1**, so it matters for resolution only as a sign of US intent to keep EU rates at or above 10–15%.
- **Nov 4, 2026:** the CIT ordered the forced-labor plaintiffs to list the countries they import from. This signals that any vacatur may be limited to those countries (Inside Trade). An item from about Nov 3 said no ruling yet, and I found **no ruling as of early December**.
- **Oct 16, 2026:** supplemental briefs filed in *In re Section 301 Forced Labor Cases*, CIT No. 26-03555 (Liberty Justice Center filing).
- **Sep 30, 2026:** three-judge CIT panel heard argument. Plaintiffs argue USTR exceeded its statutory authority, acted arbitrarily, and used forced labor as a pretext, pointing to near-uniform rates across 60 countries. The duties are estimated at about $58bn a year (WWD; Shopappy/AAF).
- **Aug 3, 2026:** 25 state attorneys general sued over the forced-labor tariffs (International Trade Insights; Nakachi Eckhardt).
- **Jul 24, 2026:** Section 122 expired without congressional extension. The **Section 301 forced-labor tariffs** took effect the same day on 60 economies. The **EU and Taiwan get 10% inclusive of MFN** (HTS 9903.05.38/.39); Japan, Korea and Switzerland get 12.5%. There is no statutory expiry (Federal Register, Jul 28, 2026; Honigman; Baker Donelson; CustomsGenius).
- **Jul 24, 2026:** Trump threatened new tariffs on the EU after a DMA fine against Google (Axios). **Jun 26, 2026:** Trump threatened 100% tariffs over digital services taxes (Al Jazeera; Euronews). I found no implementation of either.
- **Jul 1, 2026:** EU implementing regulation for the Turnberry deal took effect: EU tariffs on US industrial goods go to zero, with safeguard clauses, through 2029 (Thomson Reuters; Sullivan & Cromwell).
- **Scheduled before close:** a possible CIT forced-labor ruling at any time; the Dec 31 EU steel-derivatives checkpoint; continuing Šefčovič–Greer talks. Overcapacity comments are due Jan 5, after the close.

### 4. Drivers and scenarios

**Paths to YES (status quo):**
- The 10% MFN-inclusive forced-labor duty stays in place through Dec 31. This needs no action by anyone.
- Even an adverse CIT ruling would probably be (a) limited to plaintiffs or plaintiff countries and (b) stayed by the Federal Circuit within days, as happened in May 2025 and May 2026.

**Paths to NO:**
1. **The CIT vacates the forced-labor action nationwide, or for the EU, in December, the Federal Circuit refuses a stay, and CBP stops collecting before Jan 1.** This needs three things to happen in under 4 weeks. The CIT has already signaled a narrow remedy, and in both precedents the appeals court stayed the ruling. This is the main tail risk.
2. **A US–EU deal cuts the EU general rate below 10%,** for example an exemption. Very unlikely: both sides frame 10–15% as the floor, and the US is proposing to raise it.
3. **The administration suspends the duty** for political or inflation reasons. No sign of this.
4. **The resolver interprets "10% inclusive of MFN" as below 10%.** This contradicts the rules' own EU example, but it is a small interpretive risk because the result sits exactly on the threshold.

### 5. Signposts

- **Toward NO (strong):**
  - A CIT ruling vacating the forced-labor determination with *universal* or EU-covering relief and no stay. Watch for a Federal Circuit denial of a stay motion.
  - A CBP CSMS message ending collection under 9903.05.38/.39.
- **Toward NO (weak):** reports of a US–EU agreement setting a lower rate for non-metal goods.
- **Toward YES / confirming:**
  - A CIT ruling limited to the plaintiffs.
  - A quick Federal Circuit administrative stay.
  - No ruling before Jan 1.
  - Escalation over steel or digital, which would only add tariffs.
- **Interpretation:** any operator statement or tracker that lists the EU at "10%" under the 301 forced-labor action confirms the headline-rate reading.

### 6. Uncertainties

- I could not confirm whether the CIT ruled between about Nov 25 and Dec 2, 2026. The search index showed nothing.
- I could not confirm whether the plaintiffs' countries include EU member states. The importers deal in spices and watches; the 25 states' imports likely do. I also could not confirm how relief would apply to states.
- I could not read the primary Federal Register text, because WebFetch was blocked. That leaves the exact EU mechanics (9903.05.38 vs .39) and the scope of the Annex I/II exemptions unconfirmed.
- From memory, not verified this session: that there was no gap between the IEEPA, Section 122 and Section 301 bases, and the dates of the 2025 Federal Circuit stay.
- Whether the market operator uses a specific tracker that might code the EU rate differently.

## Sources
- [EU-US trade deal under pressure as steel tariffs hit 50% (Euronews, Dec 1, 2026)](https://www.euronews.com/2026/12/01/eu-us-trade-deal-under-pressure-as-steel-tariffs-hit-50-whats-at-stake-for-european-indust)
- [EU Renews Mandate for US Tariff Talks (Wisevoter, Dec 1, 2026)](https://wisevoter.com/world/2026/12/01/eu-renews-mandate-us-tariff-negotiations)
- [Regulation (EU) 2026/1455 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=OJ%3AL_202601455)
- [USTR EU Federal Register notice – overcapacity (Nov 2026)](https://ustr.gov/sites/default/files/files/Press/Releases/2026/EU%20FRN.pdf)
- [USTR Announces Intent to Impose 'Overcapacity Tariffs' on 14 Countries (Skadden, Dec 2026)](https://www.skadden.com/insights/publications/2026/12/ustr-announces-intent-to-impose-overcapacity-tariffs-on-fourteen-countries)
- [USTR Proposes Tariffs Following 14 Section 301 Investigations (Holland & Knight, Nov 2026)](https://www.hklaw.com/en/insights/publications/2026/11/ustr-proposes-tariffs-following-14-section-301)
- [USTR Proposes Section 301 Overcapacity Tariffs (Legal500)](https://www.legal500.com/intelligence/global/international-law/ustr-proposes-section-301-overcapacity-tariffs-on-14-of-16-economies-investigated-public-comment-period-and-public-hearing-will-precede-any-final-action)
- [USTR Proposes New Section 301 Tariffs of 15%-35% (Traders Agency)](https://tradersagency.com/blog/ustr-proposes-new-section-301-tariffs-of-15percent-35percent-on-china-eu-japan-and-11-other-trading-partners-over-manufacturing-overcapacity)
- [U.S. Proposes 15% Tariff on EU Goods Under Section 301 (poland.us)](https://poland.us/en/ustr-section-301-tariff-eu-goods-15-percent/)
- [Federal Register: Notice of Actions in Section 301 Forced Labor Investigations (Jul 28, 2026)](https://www.federalregister.gov/documents/2026/07/28/2026-15181/notice-of-actions-in-section-301-investigations-of-acts-policies-and-practices-of-various-economies)
- [Section 122 Tariffs Expire… Section 301 Forced-Labor Tariffs Replace Them (Honigman)](https://www.honigman.com/alert-3462)
- [Forced Labor Section 301 Tariffs Imposed to Replace Section 122 (Baker Donelson)](https://www.bakerdonelson.com/forced-labor-section-301-tariffs-imposed-to-replace-expiring-section-122-tariffs-what-importers-need-to-know)
- [9903.05.39 EU Section 301 Forced Labor: 10% Duty Explained (CustomsGenius)](https://www.customsgenius.com/articles/9903-05-39-eu-section-301-forced-labor-10-percent-duty)
- [A Tale of Tariff Substitution (Kroll)](https://www.kroll.com/en/publications/a-tale-of-tariff-substitution)
- [Section 301 Forced Labor Tariffs Challenged by 25 State AGs (International Trade Insights, Aug 2026)](https://www.internationaltradeinsights.com/2026/08/section-301-forced-labor-tariffs-challenged-again-this-time-by-25-state-attorney-generals/)
- [Court of International Trade Weighs Arguments Against Forced Labor Tariffs (WWD)](https://wwd.com/sourcing-journal/trade/court-of-international-trade-trump-forced-labor-tariffs-section-301-1239298663/)
- [CIT tells forced-labor tariff plaintiffs to name countries they import from (Inside Trade)](https://insidetrade.com/daily-news/cit-tells-forced-labor-tariff-plaintiffs-name-countries-they-import)
- [Forced-labor tariffs: $58bn at stake as court weighs ruling (Shopappy)](https://shopappy.com/trade/tariffs-customs/cit-forced-labor-tariffs-hearing-ruling)
- [Plaintiffs' Supplemental Brief, Oct 16, 2026 (Liberty Justice Center)](https://libertyjusticecenter.org/wp-content/uploads/063-In-Re-Section-301-Forced-Labor-Cases-Pls-Suppl-Br-2026.10.16.pdf)
- [Getting Duties Back: IEEPA, Section 122, Section 301 (Troutman Pepper Locke)](https://www.troutman.com/insights/getting-duties-back-where-recovery-stands-under-ieepa-section-122-and-section-301-forced-labor-tariffs/)
- [US Trade Court Strikes Down Section 122 Tariffs (Skadden, May 2026)](https://www.skadden.com/insights/publications/2026/05/us-trade-court-strikes-down-section-122-tariffs)
- [Trade Court Limits Scope of Section 122 Tariff Relief (Morgan Lewis, May 2026)](https://www.morganlewis.com/pubs/2026/05/trade-court-limits-scope-of-section-122-tariff-relief)
- [Federal Circuit Hits Pause on CIT's Section 122 Ruling (Troutman)](https://www.troutman.com/insights/federal-circuit-hits-pause-on-cits-section-122-tariff-ruling/)
- [The EU-US Tariff Framework Takes Effect (Thomson Reuters, Jul 2026)](https://www.thomsonreuters.com/en-us/help/onesource-global-trade/regulatory-insights/2026/july-16th/the-eu-us-tariff-framework-takes-effect)
- [EU Implements Tariff Commitments (Sullivan & Cromwell, Jun 2026)](https://www.sullcrom.com/insights/memo/2026/June/EU-Implements-Tariff-Commitments-EU-U-S-Trade-Deal)
- [Trump escalates EU tech fight with new tariff threat (Axios, Jul 24, 2026)](https://www.axios.com/2026/07/24/trump-eu-tariff-threat-tech-regulation)
- [Trump threatens tariffs for countries that levy digital tax (Al Jazeera, Jun 26, 2026)](https://www.aljazeera.com/amp/news/2026/6/26/trump-threatens-tariffs-for-countries-that-levy-digital-tax-on-us-firms)
- [EU trade chief urges US to 'swiftly' restore 15% tariff arrangement (Yahoo News)](https://ca.news.yahoo.com/eu-trade-chief-urges-us-170641946.html)