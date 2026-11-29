# Research brief: zero confirmed VEI 4+ eruptions worldwide in 2026?

*Research note: every WebFetch call (GVP, NASA, ScienceDaily, Wikipedia) was refused by the network proxy, so this brief relies on search-result summaries and my own background knowledge. I could not view the GVP resolution page directly. I left out market-price pages that came up in searches.*

## 1. Resolution mechanics

- **YES** requires the Smithsonian GVP page "Eruptions Avg 2000-2024 (N/T)" (faq `question=eruptionsbyyear`) to show **0** in the 2026 VEI 4, VEI 5 and VEI 6 columns combined, as of **31 March 2027, 12 PM ET**. Earlier snapshots don't count.
- **How the table counts:** It appears to count eruptions by **start year**, not every eruption that was active during the year. Two pieces of evidence support this:
  - The 2025 row reportedly shows exactly **1 VEI 4** out of 71 eruptions, apparently Hayli Gubbi in Ethiopia (Nov 2025).
  - The 2026 row as of the 31 March 2026 update showed **no VEI 4 entries**, even though long-running eruptions with a maximum VEI of 4 (Semeru since 2019, Manam since 2018, Sheveluch since 1999) were active and appear on the `checkyear=2026` page (GVP eruptions-by-year page, snapshot 2026).
  - So big explosions within old ongoing eruptions (e.g. Sheveluch) probably do **not** count. A new eruption that **began in 2026** and gets a GVP VEI of 4 or more **would** count. This is my inference; I could not check the page's column definitions.
- **Who decides:** GVP staff assign VEI, often months after an eruption, and sometimes leave it blank ("?") while an eruption is still going (Wikipedia 21st-century list shows "Krakatoa, Indonesia, 2026" with VEI "?").
  - **Edge case 1:** an eruption could be VEI 4 in fact but still unrated on 31 March 2027. That would favor YES under a strict reading of the rules.
  - **Edge case 2:** the fallback ("consensus of credible scientific sources") applies only if GVP "has not been updated to include all relevant events" or goes offline. A rating still pending at GVP could trigger disputes over the fallback.
- **Update timing:** GVP's database updates are periodic. One snapshot said data ran through 31 March 2026, and a later one (eruption list updated 4 Nov 2026) showed 70 eruptions in 2026, 28 of them new. Whether there will be an update between now and 31 March 2027 that rates the Krakatau eruption is the key mechanical uncertainty.

## 2. Reference classes and base rates

1. **VEI 4+ eruptions by start year since 2000** (from background knowledge of GVP/Wikipedia lists; approximate).
   - Years with at least one: 2000 (Ulawun), 2002 (Ruang, Reventador), 2005 (Manam), 2008 (Chaitén, Okmok, Kasatochi), 2009 (Sarychev), 2010 (Eyjafjallajökull, Merapi), 2011 (Grímsvötn, Cordón Caulle, Nabro), 2014 (Kelud), 2015 (Calbuco, Wolf), 2019 (Raikoke, Ulawun), 2021 (La Soufrière St Vincent), 2022 (Hunga Tonga–Hunga Haʻapai, VEI 5–6), 2024 (Ruang), 2025 (Hayli Gubbi).
   - That is about 15–16 of 26 years with at least one, so **about 40% of years have zero**.
   - The mean is about 0.9–1.0 per year. A Poisson model gives P(0) ≈ 0.37–0.41.
   - GVP's own ratings may differ from this list.
2. **The remaining window (1–31 Dec 2026):** at about 0.9 per year, the chance of a new VEI 4+ eruption starting in one month is about 7%. A December eruption would also need a GVP rating by 31 March 2027, so its effective contribution is perhaps 3–6%.
3. **Anak Krakatau's own history:** GVP rated the 2018 flank-collapse eruption VEI 3 (my background knowledge). Anak Krakatau has rarely, if ever, reached VEI 4. A September 2026 paper asks whether the 2026 eruption was "an unprecedented event" (ResearchGate, 2026).

## 3. Current state of the world (most recent first)

- **5–11 Nov 2026:** GVP weekly report says Lewotolok plumes were only 100–300 m above the summit. A 50,000 ft Lewotolok plume figure on Wikipedia appears to date from Nov 2020, not 2026.
- **4 Nov 2026:** GVP's eruption list shows Krakatau's eruption **starting 26 June 2026 and still continuing**. The weekly report for 29 Oct–4 Nov reportedly lists Alert Level 3 of 4, which conflicts with reports that the level was lowered to II on 21 Sept.
- **22–28 Oct 2026:** Watchers' weekly summary: new activity or unrest at 5 volcanoes, ongoing activity at 23. No large explosive event was reported.
- **30 Oct 2026:** Mayon (Philippines) ash plume of about 10,000 ft. Far below VEI 4 scale.
- **Mid–late Oct 2026:** Krakatau VAAC plumes were only 4,000–8,000 ft (1.2–2.4 km) (VolcanoDiscovery VAAC reposts, 16–27 Oct 2026).
- **17–23 Sept 2026:** GVP weekly report notes new activity at Ambrym, Chikurachki, Krakatau, Nevados de Chillán and Tokachidake. JMA said Tokachidake's activity "continued to intensify".
- **21 Sept 2026:** Anak Krakatau alert lowered from Level III to II after activity declined and the ground deflated.
- **4–7 Sept 2026: Anak Krakatau eruption, the key candidate.**
  - Continuous explosive phase of about 25 hours (23:07 on 4 Sept to 00:04 on 6 Sept).
  - Darwin VAAC plumes: 45,000 ft (13.7 km) on 4 Sept and 50,000 ft (15.2 km) on 7 Sept 08:10 UTC (VolcanoDiscovery VAAC reposts).
  - Indonesia's met agency (BMKG) reported ash at 6 km to the east and 15 km to the west.
  - Ashfall in Jakarta and West Java, and eight airports affected (ScienceDaily, Sept 2026; SciTechDaily; NASA Earth Observatory "Anak Krakatau Rumbles Again", Sept 2026).
  - **No official VEI found.** One aggregator (volcanodb) labels it VEI 2, which is unverified. A ResearchGate paper says no volume estimate exists yet. Wikipedia lists the VEI as "?".
- **2 July 2026:** Krakatau raised to Level III. GVP gives the eruption start as 26 June.
- **May 2026:** Dukono eruption, VEI 3, three hikers killed. Dukono has been erupting continuously since 1933, so this would not be a new eruption.
- **16 Mar 2026:** Sheveluch plume to 10.4 km. This is part of the eruption ongoing since 1999.
- **31 Mar 2026 GVP update:** 2026 row showed 0 VEI 4.
- **Scheduled events before close:** none for eruptions themselves. A possible GVP database update could come between now and 31 March 2027.

## 4. Drivers and scenarios

**Paths to YES (0):**
- GVP rates Anak Krakatau 2026 VEI 3 or lower. The plume height is ambiguous: VEI 3 covers 3–15 km columns and VEI 4 covers 10–25 km, but VEI 4 requires at least 0.1 km³ of tephra. Short pulses reaching 15 km are common in VEI 3 events.
- GVP leaves the Krakatau VEI blank because the eruption is still ongoing.
- No new major eruption starts in December.

**Paths to NO (1 or more):**
- GVP assigns Krakatau VEI 4. The case for it: a sustained 25-hour phase, ashfall about 150 km away in Jakarta, and plumes reaching the stratosphere (above the tropical tropopause at about 16 km?). The 15 km figure is borderline.
- A different 2026 eruption I didn't identify already has VEI 4 in the 4 Nov GVP dataset. There were 28 new eruptions this year, and I couldn't see their VEIs.
- A new VEI 4+ eruption happens in December and is rated quickly. Hunga Tonga, Ruang and Hayli Gubbi were all rated fast.

## 5. Signposts

- **Biggest signal:** a GVP Krakatau page or Bulletin of the Global Volcanism Network (BGVN) report giving a VEI for the 2026 eruption. VEI 4 would push strongly toward NO; VEI 3 strongly toward YES.
- A published tephra volume or dense-rock-equivalent (DRE) estimate from PVMBG (Indonesia's volcano agency) or peer review: at least 0.1 km³ bulk points to NO.
- GVP updating the `eruptionsbyyear` 2026 row before 31 March 2027, and what it shows.
- A new eruption in December with a sustained plume above about 15–20 km or a large SO₂ load, for example at Tokachidake, a Kamchatka volcano or Lewotobi. That would move toward NO.
- Krakatau flaring up again, which could raise its maximum VEI. That would move toward NO.

## 6. Uncertainties

- I couldn't open the GVP resolution page, so these are unconfirmed:
  - the exact meaning of its columns (start year versus active-in-year)
  - the current 2026 VEI counts
  - the date of its most recent update
- The VEIs of all 28 new 2026 eruptions are unknown, and I can't rule out that one is already rated VEI 4.
- Krakatau's erupted volume and its GVP VEI are both unknown. There are conflicting secondary claims (a VEI 2 label versus speculation that the eruption was "unprecedented").
- Whether GVP will update again before 31 March 2027, and how a still-pending rating would be treated, is unknown.
- My base-rate list comes from memory, and GVP's ratings for individual years may differ, for example on Wolf 2015, Ulawun 2000 and Reventador 2002.

## Sources
- [Global Volcanism Program – Eruptions by year FAQ](https://volcano.si.edu/faq/index.cfm?question=eruptionsbyyear)
- [Global Volcanism Program – Eruptions in 2026](https://volcano.si.edu/faq/index.cfm?question=eruptionsbyyear&checkyear=2026)
- [Global Volcanism Program – Krakatau](https://volcano.si.edu/volcano.cfm?vn=262000)
- [Global Volcanism Program – Weekly Volcanic Activity Report](https://volcano.si.edu/reports_weekly.cfm)
- [Global Volcanism Program – Lewotolok](https://volcano.si.edu/volcano.cfm?vn=264230)
- [Anak Krakatau blasts ash nearly 10 miles high (ScienceDaily, Sept 2026)](https://www.sciencedaily.com/releases/2026/09/260917003718.htm)
- [Anak Krakatau Rumbles Again – NASA Earth Observatory](https://science.nasa.gov/earth/earth-observatory/anak-krakatau-rumbles-again/)
- [Anak Krakatau Just Blasted Ash 50,000 Feet Into the Sky (SciTechDaily)](https://scitechdaily.com/anak-krakatau-just-blasted-ash-50000-feet-into-the-sky/)
- [Volcanic Eruption of Anak Krakatau – NASA Earthdata](https://www.earthdata.nasa.gov/news/worldview-image-archive/volcanic-eruption-anak-krakatau)
- [The September 2026 Anak Krakatau eruption: an unprecedented event? (ResearchGate)](https://www.researchgate.net/publication/414355609_The_September_2026_Anak_Krakatau_eruption_an_unprecedented_event)
- [Fenomena erupsi menerus Gunungapi Anak Krakatau, 5 Sept 2026 (Badan Geologi)](https://geologi.esdm.go.id/media-center/fenomena-erupsi-menerus-gunungapi-anak-krakatau-tanggal-5-september-2026)
- [Anak Krakatau Eruption: Verified 7 September 2026 Update (nine145)](https://nine145.com/2026/09/08/anak-krakatau-eruption-september-2026-verified-update/)
- [Krakatau VAAC advisory: 50,000 ft, Sep 7 2026 (VolcanoDiscovery)](https://www.volcanodiscovery.com/krakatau/news/343501/vaac-advisory-2026-195.html)
- [Krakatau VAAC advisory: 45,000 ft, Sep 4 2026 (VolcanoDiscovery)](https://www.volcanodiscovery.com/krakatau/news/341470/vaac-advisory-2026-164.html)
- [Krakatau VAAC advisory: 4,000 ft, Oct 16 2026 (VolcanoDiscovery)](https://www.volcanodiscovery.com/krakatau/news/380042/vaac-advisory-2026-229.html)
- [Krakatau VAAC advisory: 8,000 ft, Oct 27 2026 (VolcanoDiscovery)](https://www.volcanodiscovery.com/krakatau/news/390756/vaac-advisory-2026-260.html)
- [Volcanic eruption timeline (volcanodb)](https://volcanodb.com/eruption-timeline)
- [Explosive eruption at Sheveluch, March 2026 (The Watchers)](https://watchers.news/2026/03/16/explosive-eruption-sheveluch-volcano-ash-march-2026/)
- [Weekly Volcanic Activity Report Oct 22–28, 2026 (The Watchers)](https://watchers.news/2026/10/30/the-weekly-volcanic-activity-report-october-22-28-2026/)
- [Mayon Volcano erupts (Fox Weather)](https://www.foxweather.com/extreme-weather/video-philippines-mayon-volcano-erupts-massive-ash-plume)
- [Dukono (Wikipedia)](https://en.wikipedia.org/wiki/Dukono)
- [Mount Ile Lewotolok (Wikipedia)](https://en.wikipedia.org/wiki/Mount_Ile_Lewotolok)
- [List of volcanic eruptions in the 21st century (Wikipedia)](https://en.wikipedia.org/wiki/List_of_volcanic_eruptions_in_the_21st_century)
- [Hayli Gubbi (Wikipedia)](https://en.wikipedia.org/wiki/Hayli_Gubbi)
- [2024–2026 Kanlaon eruptions (Wikipedia)](https://en.wikipedia.org/wiki/2024%E2%80%932026_Kanlaon_eruptions)
- [Anak Krakatoa (Wikipedia)](https://en.wikipedia.org/wiki/Anak_Krakatoa)