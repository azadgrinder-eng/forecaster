# Research Brief: UFC 335 — Damian Pinas vs. Baisangur Susurkaev (Market: "Damian Pinas")

## 1. Resolution mechanics

- **What counts as YES ("Damian Pinas"):** UFC must officially declare Pinas the winner of *the fight against Baisangur Susurkaev* at UFC 335: Oliveira vs. Lopes. The event is scheduled for **December 12, 2026** at T-Mobile Arena, Las Vegas.
- **What counts as "Baisangur Susurkaev":** UFC officially declares Susurkaev the winner.
- **What counts as "50-50":** a draw, technical draw, No Contest, an unscored fight, a cancellation, or a postponement beyond **December 26, 2026**.
- **Who decides:** the resolution source is official information from the UFC. The market closes 2026-12-13 04:59:59 UTC, just after the event ends in the US.
- **The main edge case, which now decides the question:** Susurkaev has withdrawn, and Pinas has been rebooked against a short-notice replacement, Christopher "El Tanke" Ewert. The rules name Susurkaev as the opponent. Read literally, the Pinas–Susurkaev fight has been **canceled**, which points to a **50-50** resolution whatever happens in Pinas vs. Ewert.
  - The other reading: a careless or "spirit of the market" resolver could argue that "Damian Pinas wins his UFC 335 fight" should resolve to Pinas. That reading is hard to square with the explicit text ("the fight against Baisangur Susurkaev"). It is also further weakened because the replacement bout reportedly moved to **light heavyweight**, while the market title says "Middleweight, Main Card". Several reports also say the bout may no longer be on the main card.
  - Standard practice for fight-outcome markets is to treat an opponent change as a cancellation. I could not confirm how this specific platform has handled opponent swaps before.
- **Can Susurkaev get back in?** Rebooking Susurkaev before December 26 looks practically impossible. He reportedly broke his foot and said he would be out for the rest of 2026.

## 2. Reference classes and base rates

1. **Fight cancellation after a confirmed withdrawal close to the event.** In this reference class, once a named fighter has withdrawn with a fracture and the promotion has publicly booked a replacement, the original pairing goes ahead on the original date almost never (≈0%). I know of no UFC case where a fighter with a reported broken foot and an announced replacement was reinstated within two weeks. This is my judgment from the general UFC record, not a counted dataset.
2. **How markets resolve after an opponent swap.** Rules like these ("against X… canceled → 50-50") are normally applied so that a replacement opponent means the original market is canceled. I could not find a counted dataset. Qualitatively, nearly all opponent-specific fight markets resolve void or 50-50 when the opponent changes.
3. **Fallback if the resolver wrongly uses the Pinas–Ewert result.** Pinas is reported at 11-1, with all of his UFC wins ending in the first round. His 2026 results:
   - R1 TKO of Wes Schultz, February 28, 2026
   - R1 KO of Cesar Almeida, UFC 329, July 11, 2026
   - R1 KO of Andrey Pulyaev, UFC 332, October 3, 2026

   Ewert is debuting on about 12 days' notice and reportedly lost on Dana White's Contender Series. A previously booked UFC debut against Jackson McVey was scrapped over weight-cut problems. Reports put his record at 9-2 (Sherdog) or 7-0 (SI). As a rough historical guide, UFC fighters making their debut on short notice win roughly 30–40% of the time. A proven finisher would therefore usually be a clear favorite in this matchup, plausibly winning 70–80% of the time, though the jump to 205 lb adds some uncertainty.

## 3. Current state of the world (most recent first)

- **~Nov 30 – Dec 1, 2026:** Christopher Ewert was announced as Pinas's replacement opponent for December 12.
  - The bout is reportedly at **light heavyweight**.
  - Reports differ on card placement. One outlet says it "likely won't" be on the main card, while a Yahoo listing has it on the main card.
  - Bloody Elbow says Ewert had been cut before ever fighting in the UFC and has now been re-signed.
  - (Bloody Elbow, Nov 30, 2026; Sherdog via search, ~Nov 29–30, 2026; SI/Yahoo, ~Nov 30, 2026; MiddleEasy; MMA Official)
- **Nov 28–29, 2026:** Susurkaev withdrew.
  - Pinas first broke the news with an expletive-laden tweet ("P*ssykaev") (Low Kick MMA, Nov 28, 2026; BVM Sports, Nov 28, 2026).
  - Susurkaev then confirmed on Instagram that he broke his foot in training or sparring. He apologized to the UFC and Pinas and said he would be out for the rest of 2026 (MMAmania; MMA Sucka; Sherdog, as cited in search summaries, ~Nov 29, 2026).
  - One outlet described the injury as a broken leg (Peradaban/secondary sources).
  - Yousri Belgaroui publicly questioned the injury and demanded an X-ray. One outlet calls this Susurkaev's second straight withdrawal (Fanatik, MMA Sucka, Boxing News, late Nov 2026).
- **Other changes to UFC 335 (late Nov 2026):** the card also lost bouts involving Nikolay Veretennikov, Maycee Barber, and Joe Pyfer (Yahoo, late Nov 2026). The headliner is Oliveira vs. Lopes for the BMF title, and the co-main is Pereira vs. Pavlovich at heavyweight. Part of the card will air on CBS.
- **Oct 3, 2026:** Pinas knocked out Andrey Pulyaev in round 1 (1:15) at UFC 332 (Cageside Press, Oct 3, 2026).
- **May 9, 2026:** Susurkaev beat Djorden Santos by R3 rear-naked choke at UFC 328, moving to 12-0 and 3-0 in the UFC (UFC.com regional athlete pages).
- **Stale listing:** Tapology's bout page still shows the original Susurkaev–Pinas pairing.
- **Scheduled before close:** UFC 335 fight week, with weigh-ins around December 11 and the event on December 12, 2026.

## 4. Drivers and scenarios

- **Path to 50-50 (dominant):** the Pinas–Susurkaev fight does not happen, Susurkaev cannot return before December 26, and the resolver applies the "canceled" clause. This depends only on the resolver reading the rules literally, which the text strongly supports.
- **Path to "Damian Pinas" (low probability):** the resolver treats the market as "Pinas's UFC 335 fight" and Pinas beats Ewert. This needs both a non-literal ruling and a Pinas win. A Pinas win against a short-notice debutant is likely, perhaps 70–80%, but the ruling itself is unlikely.
- **Path to "Baisangur Susurkaev":** essentially zero. He is injured and off the card.
- **Path to a fight that actually happens:** Susurkaev is reinstated before December 26. This is essentially nil given the fracture and his own statement.

## 5. Signposts

- **Any clarification from the market operator** about the opponent change. This is the biggest swing factor: a "50-50 / canceled" ruling locks in the outcome, while a statement that the market follows Pinas's bout moves it sharply toward "Damian Pinas" (conditional on him beating Ewert).
- **The official UFC.com card for UFC 335.** It should show Pinas vs. Ewert at 205 lb, which confirms the original fight is canceled.
- **Fight week:** whether Pinas–Ewert actually happens and its result. This matters only under the non-literal resolution reading.
- Any surprise reports that Susurkaev's injury is minor or that he is reinstated. This is extremely unlikely, but it would reopen a real fight market.

## 6. Uncertainties

- I could not fetch UFC.com or Wikipedia directly because the proxy refused the connection. The official card status is inferred from consistent reporting by multiple outlets (Sherdog, Bloody Elbow, SI/Yahoo, MMAmania, MMA Sucka).
- Ewert's exact record (9-2 vs. 7-0) and the final weight class are unconfirmed.
- I did not establish whether this market operator has precedent for resolving opponent-swap fight markets to 50-50 versus following the named fighter's new bout.
- Pinas's exact UFC record and any earlier UFC loss (UFC.com shows 9-1 before his latest fight) are not fully verified. One search result summarized an outlet as saying Almeida replaced Susurkaev in this matchup, but that appears to come from a garbled report about an earlier fight.

## Sources
- [Baisangur Susurkaev vs. Damian Pinas, UFC 335 (Tapology)](https://www.tapology.com/fightcenter/bouts/1199211-ufc-335-baisangur-the-real-hunter-susurkaev-vs-damian-the-baba-yaga-pinas)
- [Baisangur Susurkaev out of UFC 335 vs. Damian Pinas (MMAmania)](https://www.mmamania.com/ufc-news/489083/bummer-baisangur-susurkaev-out-ufc-335-damian-pinas-broken-foot)
- [Damian Pinas draws DWCS alum after Baisangur Susurkaev's withdrawal from UFC 335 (Sherdog)](https://www.sherdog.com/news/news/Damian-Pinas-draws-DWCS-alum-after-Baisangur-Susurkaevs-withdrawal-from-UFC-335-203805)
- [Damian Pinas gets UFC 335 replacement as light heavyweight who was cut before even fighting is re-signed (Bloody Elbow, Nov 30, 2026)](https://bloodyelbow.com/2026/11/30/damian-pinas-gets-ufc-335-replacement-as-light-heavyweight-who-was-cut-before-even-fighting-is-re-signed/)
- [UFC Newcomer Booked to Save UFC 335 Fight on Less Than Two Weeks' Notice (SI)](https://www.si.com/fannation/mma/news/ufc-newcomer-save-ufc-335-fight-less-than-two-weeks-notice)
- [Damian Pinas Gets New Opponent for UFC 335 (Yahoo Sports)](https://sports.yahoo.com/mma/articles/damian-pinas-gets-opponent-ufc-214410955.html)
- [Christopher Ewert Replaces Baisangur Susurkaev Against Damian Pinas At UFC 335 (MiddleEasy)](https://middleeasy.com/mma-news/christopher-ewert-damian-pinas-ufc335-replacement/)
- [UFC 335: Christopher Ewert Replaces Injured Baisangur Susurkaev (MMA Official)](https://mma-official.com/en/ufc-335-christopher-ewert-replaces-injured-baisangur-susurkaev-against-damian-pinas/)
- [Pinas vs Ewert: Susurkaev Out of UFC 335 (Fight.tv)](https://www.fight.tv/post/ufc-335-susurkaev-out-pinas-vs-ewert)
- [Baisangur Susurkaev out of UFC 335 with broken foot, Damian Pinas reacts (MMA Sucka)](https://mmasucka.com/news/baisangur-susurkaev-out-of-ufc-335-with-broken-foot-damian-pinas-reacts/)
- [Damian Pinas tears into Baisangur Susurkaev (Low Kick MMA)](https://www.lowkickmma.com/damian-pinas-tears-into-baisangur-susurkaev/)
- [Damian Pinas Slams Baisangur Susurkaev After UFC 335 Exit (BVM Sports, Nov 28, 2026)](https://bvmsports.com/2026/11/28/damian-pinas-slams-baisangur-susurkaev-after-ufc-335-exit/)
- [Yousri Belgaroui Criticizes Baisangur Susurkaev After Second Straight Withdrawal (Fanatik)](https://www.fanatik.com.tr/en/yousri-belgaroui-criticizes-baisangur-susurkaev-after-second-straight-withdrawal-2646443)
- [Reports say Baisangur Susurkaev has pulled out of his fight with Damian Pinas (AgentMMA)](https://agentmma.com/news/93447-reports-say-baisangur-susurkaev-has-pulled-out-of-his-fight-with-damian-pinas)
- [Three Fights OFF UFC 335! (Yahoo Sports)](https://sports.yahoo.com/mma/articles/three-fights-off-ufc-335-155256187.html)
- [UFC 335: Oliveira vs Lopes (UFC.com)](https://www.ufc.com/event/ufc-335)
- [Damian Pinas scores brutal knockout of Andrey Pulyaev at UFC 332 (Cageside Press, Oct 3, 2026)](https://cagesidepress.com/2026/10/03/damian-pinas-scores-brutal-knockout-of-andrey-pulayev-at-ufc-332/)
- [Damian Pinas Flattens Almeida With Devastating KO At UFC 329 (Cageside Press, Jul 11, 2026)](https://cagesidepress.com/2026/07/11/damian-pinas-flattens-almeida-with-devastating-ko-at-ufc-329/)
- [UFC Mexico City: Damian Pinas makes short work of Wesley Schultz (Cageside Press, Feb 28, 2026)](https://cagesidepress.com/2026/02/28/ufc-mexico-city-damian-pinas-makes-short-work-of-wesley-schultz)
- [Baisangur Susurkaev athlete page (UFC Brazil)](https://www.ufc.com.br/athlete/baisangur-susurkaev)