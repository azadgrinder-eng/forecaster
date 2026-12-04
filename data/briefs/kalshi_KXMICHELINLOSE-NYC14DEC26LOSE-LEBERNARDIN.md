# Research brief: Will Le Bernardin lose at least one Michelin star in the 2026 guide?

## 1. Resolution mechanics

- **Answer:** YES only if Le Bernardin (155 W 51st St, Manhattan) has fewer than 3 stars, or no stars at all, in the official 2026 Michelin Guide, compared with the 2025 edition. In the 2025 edition, released November 18, 2025, it held **3 stars**.
- **Event:** the stars come from the MICHELIN Guide Northeast Cities 2026 ceremony, which covers NYC, Boston, Chicago, Philadelphia and DC. It is scheduled for **December 14, 2026**, at The Glasshouse in Manhattan, as a private event for chefs, restaurateurs and media (Michelin North America press release; Inquirer, Aug 11, 2026; Forbes, Nov 18, 2026). The rules say "only the official publication for Dec 14, 2026" counts. Later revisions and mid-year changes do not.
- **Timing quirk:** the market closes at 2026-12-14 04:59 UTC, which is 11:59 pm ET on Dec 13, before the ceremony. Resolution still depends on the Dec 14 publication. The practical point is that any information traders see before close will come from leaks or pre-notifications (see section 3).
- **Who decides:** Michelin's inspectors decide the stars. Kalshi resolves the market by comparing the official listings.
- **Edge cases:**
  - Going from 3 to 2, 1 or 0 stars all count as YES.
  - If the restaurant permanently closes before the Guide comes out and is not listed, the market resolves NO. I found no sign of a closure.
  - A name change or temporary closure doesn't count unless Michelin changes the star count.
  - If the ceremony slipped past Dec 14, the "Dec 14 publication only" wording would become ambiguous. I found no sign of a postponement.

## 2. Reference classes and base rates

**A. Le Bernardin's own record.** It has held 3 stars in every NYC edition since the guide launched in New York (2005 ceremony / 2006 edition), roughly 20 consecutive editions with no demotion (Michelin Guide article, Apr 23, 2018; Penguin Random House bio). Using Laplace's rule, that implies about 1 in 22, or roughly 4–5% a year.

**B. NYC three-star restaurants, 2006–2025.** By my rough count of restaurant-years:

| Restaurant | Approx. years at 3 stars |
|---|---|
| Per Se | ~20 |
| Le Bernardin | ~20 |
| Jean-Georges | ~12 |
| Masa | ~16 |
| Chef's Table at Brooklyn Fare | ~12 |
| Eleven Madison Park | ~13 |
| Daniel | ~5 |
| Alain Ducasse at Essex House | ~1–2 |
| Jungsik | 1 (from Dec 2024) |

That totals about 100 restaurant-years. Demotions of restaurants that were still operating:

- Daniel, in the fall 2014 edition (Bloomberg, Sep 30, 2014)
- Jean-Georges, in the 2018 edition released Oct 2017 (Business Insider/Time Out, Oct 2017)
- Masa, in Nov 2025 (Crain's; Time Out, Nov 13, 2025)

That works out to about **3%** per restaurant-year. Chef's Table at Brooklyn Fare left the list after its chef departed and it relocated. I could not confirm the details, and it is arguably a different case.

**C. Recent US and global three-star demotions, which have increased under director Gwendal Poullennec.**

- **US, 2025:** 3 of about 14–15 US three-star restaurants lost a star in one cycle: Masa, Alinea, and The Inn at Little Washington (Staff Canteen; ABC7 Chicago, Nov 2025). That is roughly 20% that year, an outlier compared with prior US years, which usually had 0 or 1.
- **2026 cycle elsewhere:** France demoted L'Ambroisie (3 stars since 1988) and Le Chabichou from 3 to 2 (Sortiraparis, 2026). Tokyo's Sézanne lost its stars after its head chef left (SCMP, 2026). Great Britain & Ireland demoted no three-star restaurants (Time Out UK, Feb 10, 2026).
- **Earlier demotions of long-held three-star restaurants:** Paul Bocuse (2020) and Guy Savoy (2023) (Fortune, Feb 28, 2023).

Across roughly 140 three-star restaurants worldwide, a typical year sees about 3–6 demotions that are not caused by closures, or **about 2–5% a year**. The recent trend shows Michelin is willing to demote famous, long-tenured legacy restaurants.

**Summary:** base rates of about 3–5% a year, possibly somewhat higher given the 2025–26 willingness to downgrade legacy establishments.

## 3. Current state of the world (most recent first)

- **As of Dec 4, 2026:** my searches found no report or leak of any NYC three-star demotion for the 2026 guide. In 2025, Michelin notified the demoted three-star restaurants "several days before" the ceremony. Alinea's Grant Achatz announced his demotion on Instagram on Nov 12, 2025, six days before the Nov 18 ceremony, and Masa's demotion was reported Nov 13 (reportergourmet; Time Out, Nov 13, 2025). If Michelin does the same this year, notifications would land around **Dec 8–11, 2026**. Silence as of Dec 4 is therefore only weakly informative.
- **Nov 23–24, 2026:** La Liste 2027 ranked Le Bernardin No. 1 in the world, tied with 12 others at 99.5/100, and No. 1 in the US for the 10th straight year, shared with SingleThread (Forbes, Nov 24, 2026; Forbes Argentina, Nov 2026). Coverage says Ripert still leads the kitchen.
- **Nov 18, 2026:** Michelin added 12 NYC restaurants to the guide as unstarred entries ahead of the ceremony (Forbes, Nov 18, 2026). This is routine.
- **November 2026:** reservations remain hard to get, with daily Resy release at 7 am (Pearl blog, Nov 2026). Demand looks strong.
- **May 2026:** North America's 50 Best ranked Le Bernardin about No. 13, down from No. 9 in 2025. Wine director Aldo Sohm won North America's Best Sommelier (50 Best; Time Out, May 29, 2026; The50 interview). This is a mild slip in one ranking, not a sign of quality trouble.
- **Aug 11, 2026:** the date and venue of the Dec 14 ceremony were confirmed (Inquirer).
- **Nov 18, 2025 (baseline edition):** NYC's three-star restaurants were Eleven Madison Park, Jungsik, Le Bernardin, Per Se, and Sushi Sho (newly promoted). Masa was cut to 2 stars (Fine Dining Lovers; Time Out, Nov 19, 2025).
- **Leadership:** Eric Ripert (born 1965, about 61) has been executive chef since 1994 and co-owner since 1996, with Maguy Le Coze as partner. I found no reports of a chef de cuisine change, a Ripert departure, closure, relocation or scandal in 2026.

## 4. Drivers and scenarios

**Paths to YES (low probability):**
1. **Michelin demotes a legacy restaurant again.** The 2025–26 pattern (Masa, Alinea, Inn at Little Washington, L'Ambroisie, Bocuse and Savoy earlier) shows Michelin will demote famous long-time three-star holders, apparently citing inconsistency or staleness. Le Bernardin is the oldest NYC three-star, with a chef in his 60s and a classic style. This is the main tail risk.
2. **Inspectors find inconsistency** across visits, the kind of reason given for Jean-Georges in 2017.
3. **An undisclosed change** in kitchen leadership or operations. Sézanne lost its stars after a chef departure. I found no evidence of this.

**Paths to NO (dominant):**
- Twenty years of unbroken 3-star status, plus continued top critical standing in late 2026 (La Liste No. 1 worldwide), a stable chef and owner, and strong demand.
- Michelin has just reshuffled NYC's top tier (Masa down, Sushi Sho up in 2025), so a second consecutive NYC three-star cut is possible but not indicated.
- A permanent closure would also resolve NO, though none is indicated.

## 5. Signposts

- **Strongest move toward YES:** a pre-ceremony leak or chef statement around Dec 7–13 saying Le Bernardin was notified of a demotion, as Achatz did in 2025. Reports that Michelin told *some* NYC three-star restaurant about a demotion would raise the risk somewhat until it is clear which one.
- **Moderate move toward YES:** news of a chef de cuisine departure, a change in Ripert's role, or a health problem.
- **Move toward NO:** reports in the final days that the 2025 demotions were pre-notified and that no NYC three-star restaurant has been notified this year. Ripert or the team publicly attending the ceremony as a three-star holder would also point to NO.
- **Process risk:** any postponement of the Dec 14 ceremony, which would create resolution ambiguity.

## 6. Uncertainties

- I could not confirm whether Michelin will repeat its 2025 practice of notifying demoted restaurants several days early. In 2025 one outlet called that "uncharacteristic," so silence before about Dec 10 may mean little.
- I could not access Michelin's primary pages directly because fetches were blocked, so the 2025 star roster comes from secondary sources: Fine Dining Lovers, Time Out, and search summaries of Michelin pages.
- The NYC restaurant-year counts and demotion counts in section 2 are approximate. In particular, I could not pin down exactly how and when Chef's Table at Brooklyn Fare lost its stars.
- I don't have internal information on inspection findings. I found no professional critic's review of Le Bernardin from 2025–26, for example from the NYT, that might signal a decline in quality.

## Sources
- [MICHELIN Guide Northeast Cities 2026 Ceremony returns to New York (Michelin North America)](https://michelinmedia.com/pages/blog/detail/article/c/a1479/)
- [Michelin is headed back to New York City for its 2026 awards ceremony (Inquirer, Aug 11, 2026)](https://www.inquirer.com/food/restaurants/michelin-2026-announcement-restaurants-new-york-20260811.html)
- [Michelin Guide Adds 12 New York City Restaurants (Forbes, Nov 18, 2026)](https://www.forbes.com/sites/melissakravitz/2026/11/18/michelin-guide-adds-12-new-york-city-restaurants/)
- [Le Bernardin Named No. 1 Restaurant In The World By La Liste (Forbes, Nov 24, 2026)](https://www.forbes.com/sites/melissakravitz/2026/11/24/le-bernardin-named-1-restaurant-in-the-world-by-la-liste/)
- [Le Bernardin vuelve a liderar el ranking de La Liste (Forbes Argentina, Nov 2026)](https://www.forbesargentina.com/lifestyle/le-bernardin-vuelve-liderar-ranking-mejores-restaurantes-mundo-liste-decimo-ano-consecutivo-n103275)
- [Inside the Le Bernardin Reservation Game in 2026 (Pearl)](https://joinpearl.co/blogs/inside-the-le-bernardin-reservation-game-in-2026)
- [Aldo Sohm interview – North America's Best Sommelier 2026 (50 Best)](https://www.the50.com/stories/News/aldo-sohm-interview-north-americas-best-sommelier-award-2026.html)
- [Le Bernardin – North America's 50 Best](https://www.theworlds50best.com/northamerica/en/the-list/le-bernadin.html)
- [These 13 NYC restaurants were just named some of the best in North America (Time Out, May 29, 2026)](https://www.timeout.com/newyork/news/these-13-nyc-restaurants-were-just-named-some-of-the-best-in-north-america-052926)
- [Le Bernardin – Michelin Guide listing](https://guide.michelin.com/en/new-york-state/new-york/restaurant/le-bernardin)
- [Eric Ripert / Le Bernardin three stars article (Michelin Guide, Apr 23, 2018)](https://guide.michelin.com/us/en/illinois/chicago/article/people/eric-ripert-le-bernardin-michelin-stars)
- [Eric Ripert (Wikipedia)](https://en.wikipedia.org/wiki/Eric_Ripert)
- [Michelin Northeast Cities Guide 2025 (Fine Dining Lovers)](https://www.finedininglovers.com/explore/articles/michelin-northeast-cities-guide-2025)
- [This NYC restaurant just lost a Michelin star (Time Out, Nov 13, 2025)](https://www.timeout.com/newyork/news/this-nyc-restaurant-just-lost-a-michelin-star-111325)
- [Michelin strips 3 star honor from New York restaurant Masa (Crain's New York Business)](https://www.crainsnewyork.com/restaurants/michelin-strips-3-star-honor-new-york-restaurant-masa/)
- [USA: three gourmet restaurants lose their third Michelin star; Alinea reveals it before the ceremony (Reporter Gourmet)](https://reportergourmet.com/en/news/9403-usa-three-gourmet-restaurants-lose-their-third-michelin-star-alinea-reveals-it-before-the-ceremony-sparking-controversy)
- [USA Michelin Guide 2025: New stars and key downgrades confirmed (Staff Canteen)](https://www.thestaffcanteen.com/News/usa-michelin-guide-2025-announced-results)
- [Alinea loses 3-star status (ABC7 Chicago, Nov 2025)](https://abc7chicago.com/post/michelin-star-restaurants-chicago-alinea-loses-3-status-drops-down-2-owner-says/18148683/)
- [Daniel Loses Top Ranking as Michelin Awards Stars in New York City (Bloomberg, Sep 30, 2014)](https://www.bloomberg.com/news/articles/2014-09-30/daniel-loses-top-ranking-as-michelin-awards-stars-in-new-york-city)
- [An iconic French restaurant in a NYC Trump Hotel just lost a Michelin star (Business Insider, Oct 2017)](https://www.businessinsider.in/an-iconic-french-restaurant-in-a-new-york-city-trump-hotel-just-lost-a-michelin-star-for-the-first-time/articleshow/61350637.cms)
- [L'Ambroisie loses its third Michelin star (Sortiraparis, 2026)](https://www.sortiraparis.com/en/where-to-eat-in-paris/food-events/articles/342417-l-ambroisie-one-of-the-oldest-three-michelin-starred-restaurants-in-paris-has-lost-its-third-star)
- [Michelin Guide 2026: Paris restaurants that lost their star (Sortiraparis)](https://www.sortiraparis.com/en/where-to-eat-in-paris/restaurant/guides/273021-michelin-guide-2026-the-restaurants-in-paris-and-ile-de-france-that-have-lost-their-stars)
- [Where did Sézanne's three Michelin stars go? (SCMP, 2026)](https://www.scmp.com/lifestyle/food-drink/article/3355918/where-did-sezannes-three-michelin-stars-go-guide-strips-status-after-head-chef-departure)
- [Which UK restaurants lost stars in the 2026 Michelin Guide (Time Out UK, Feb 10, 2026)](https://www.timeout.com/uk/news/which-uk-restaurants-lost-stars-in-the-2026-michelin-guide-full-list-of-10-eateries-021026)
- [Michelin guide stars downgrade: Guy Savoy, Coutanceau (Fortune, Feb 28, 2023)](https://fortune.com/2023/02/28/michelin-guide-stars-downgrade-guy-savoy-coustanceau-carbone-luger-marea/)