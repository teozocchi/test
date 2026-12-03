# 2. The Skeptic

Council session 2026-12-03 · [Idea brief](idea.md) · [Believer's case](1-believer.md)

## The number is already owned, free and paid

The last Judge ruled that referees count under check 3. This idea doesn't get around that ruling. It proposes to compete with the referees directly, and in power banks there are a lot of them.

| Who | What they publish | Price to the reader |
|---|---|---|
| Stiftung Warentest (test 02/2026) | 24 power banks bought in shops in September 2025. It scores usable energy against the declared energy. Headline: "Nicht alle liefern so viel wie draufsteht" (not all deliver what the label says) | Paywalled; the headline and press coverage are free |
| Which? | Says it has tested 100+ power banks on real devices | Paywalled |
| CHOICE | 31 models with measured capacity | Partly free |
| techtest.org | One author, 200+ power banks, each measured in Wh at several loads (5V/1A, 5V/2A, 20V/1.5A), with a stated "normal" band of 80–90% | Free, in German |
| lygte-info.dk | Separate test tracks for power banks, with discharge curves; English | Free |
| ChargerLAB | Power-bank reviews, a 100-device compatibility test, and the POWER-Z meter that Tom's Hardware uses as its main instrument | Free |
| Tom's Hardware | 13 banks with capacity and wattage charts | Free |
| Project Farm | "Best Power Bank Under $30?", every unit and tool bought by the creator (January 2024, per a mirror listing) | Free, on YouTube |
| Digitec/Galaxus | Community test of 19 banks at 1A and 2A | Free |

The Believer's positioning line is "None of them offers free, per-unit raw data, in English." lygte-info is free, in English, and publishes the curves. Every tester above measures one unit per model, which is all "per-unit" means here. What's left of the gap is a CSV download and the listings on AliExpress. That is a format choice, not a gap in the market.

## The Believer's scandal is mostly a unit convention

The headline evidence for overclaiming is mostly physics that every tester above already explains.
- **The mAh figure is for the 3.7 V cell, but the port delivers 5 V or more.** lygte-info says a 10,000 mAh bank will "usually" deliver 5,920–6,660 mAh at the USB port. Anker says 60–75% is typical. techtest.org calls 80–90% of rated Wh "good" and below 80% "unusual".
- **CHOICE's "20,000 mAh gave 10,932 mAh" is 55%.** That's a little below the normal band, not a scandal. The real frauds, like the 500,000 mAh bank that delivered 1%, are no-name listings that come and go.
- **So the honest answer to "does my 20,000 mAh bank really hold 20,000?" is a rule of thumb:** expect about 60–65% at 5 V. An AI Overview gives that answer in one sentence, no click needed. A page for each listing only adds value for outliers, and the outliers are listings nobody searches for by name.

## Three of the Believer's "why now" points don't hold up

- **The 100 Wh cabin rule works against the idea.**
  - The airline limit applies to the cell's rated Wh, which is the figure printed on the label. Measured Wh at the port is always lower because of conversion losses.
  - So "passes the 100 Wh cabin rule" on a measured record is the wrong measurement. A bank that overclaims passes more easily, not less.
  - Security staff read the label, not a CSV. The banks most people buy (10,000 or 20,000 mAh, about 37–74 Wh) are nowhere near 100 Wh.
  - Lufthansa's regional pages don't even agree on the cap: one says a 100 Wh maximum, another allows 100–160 Wh with airline approval.
- **The Anker recalls are about safety, not capacity.** Both are US CPSC actions (about 1.16M in June 2025 and 481,000 in September 2025) over cells that can overheat. A €30 USB load tester can't detect a recall-class cell defect. Using recalls to sell a capacity register borrows fear the product can't address.
- **The EU Article 13 date isn't settled.** Several law-firm sources tie the expanded labelling to "18 August 2026 or 18 months after the implementing act, whichever is later". They say that act is overdue by about a year and that 18 August 2026 is "not, in practice, the operative compliance date". Others call it a hard date with soft enforcement. Either way, "a legally required number on the box" isn't established, and the Believer already marked the power-bank coverage as an inference.

## Who won't pay

- **The mainstream buyer.** She spends about €25–40 (estimate) and decides in under a minute on star rating and brand. Buying Anker, UGREEN or INIU already gets her 80–90% of the label. She doesn't search for "real capacity of ASIN B0XXXX". If she does ask, the AI Overview's rule of thumb is enough.
- **The enthusiast on r/UsbCHardware**, the Believer's chosen amplifier. He already owns a POWER-Z, reads lygte-info and ChargerLAB, and posts his own measurements for free. He won't pay a membership for numbers he can produce himself. He's also the person most likely to publicly challenge a newcomer's n=1 result.
- **Advertisers.** Third-party data put long-form "Gadgets & Tech" at a median RPM of about $2.33 (AIR Media-Tech, 300 channels). Vendor tables claiming $5–18 sell courses.
- **Affiliate programs.**
  - Amazon.de has historically paid about 3% on electronics (Händlerbund; the 2026 rate is unconfirmed). That's about €0.90 on a €30 bank (estimate).
  - The only products the referee can honestly link to are the ones that pass, which means the same Anker and UGREEN models every other site already links to.
  - The Believer's AliExpress stream would mean earning from the marketplace whose listings are the villain.
- **Data licensees.** RTINGS's own "how we make money" page describes licensing as "badges from our recommendations and the use of our quotes". That money comes from the brands that won. It's brand money for verdicts in all but name, the exact model the brief rules out.
- **YouTube Shopping in Germany.** The partners named are OTTO, MediaMarktSaturn, Kaufland, About You and similar retailers, not Amazon. Access needs YPP plus 500 subscribers, three uploads in 90 days and 3,000 watch hours in 12 months (Inc.). A brand-new channel is many months away from that (estimate). I couldn't confirm the September 2026 date.

## The free workaround that already solves it

| The pitch | Already exists |
|---|---|
| Real Wh against the label | techtest.org (200+ banks), lygte-info, ChargerLAB, Tom's Hardware, all free |
| An independent referee who buys off the shelf | Warentest (24 banks, 02/2026), Which? (100+), CHOICE (31) |
| A video showing the misleading cheap banks | Project Farm's under-$30 test. A commenter's takeaway was how misleading the "popup companies" are |
| "How much will my bank really give?" | The 60–75% rule of thumb, on Anker's own support pages and in every AI answer |
| Checking your own unit | A €15–30 USB meter and a forum guide (BudgetLightForum, Anker's how-to) |

## What the founder is too close to see

1. **RTINGS is a warning, not an opening.** The biggest open measurement site in consumer tech put its full results behind a paywall in March 2026. Its stated reason was that AI "actively scrapes and reuses our test results". The Believer says "Original measurements can't be generated by an AI, only cited." RTINGS's experience says they get absorbed, and the reader never clicks through. The founder plans to give away for free exactly what RTINGS couldn't afford to keep free, with no brand and no back catalogue.
2. **The traffic loss is worse than the Believer says.** The Believer quotes 38–40%. Ahrefs' updated study (about 300,000 keywords, December 2023 against December 2025) puts the drop in clicks for the top result at 58% when an AI Overview appears, with position two losing about half. The Believer even cites HouseFresh. That was an independent measured-review site that went from about 4,000 Google visits a day to about 200 after big publishers outranked it, and it was told to shut down and relaunch under a new domain.
3. **The brand is baggage, not an advantage.** The First Principle thesis was "industrial-grade hardware for human biology". Power banks have nothing to do with it. The Claims Log and house rules aren't a moat: techtest.org, lygte-info and Warentest all publish their methods, and lygte-info has years of reputation. "Two council sessions to define the rules" means something to the founder and nothing to a reader.
4. **The brief changed the rules to let this through.** Check 2 was rewritten from "50% gross margin" to "does real money show up". Check 3 was written as "nobody already owns the number", and the idea's own premise is that referees own it. Read as written and as the last Judge recommended, this fails check 3 again, the same way sunscreen did. That's the third candidate to fail it.
5. **"Per-unit" is expensive, and it doesn't do what the Believer says.**
   - Telling a cell swap apart from normal unit-to-unit spread takes repeat purchases of the same listing over time. That multiplies product spend.
   - "Under €100 of gear" leaves out the products themselves. Ten tests at about €20–60 per bank is €200–600 (estimate), which would likely exceed the first year's ad revenue.
   - Returning tested units to Amazon would be quietly dishonest for a brand built on honesty.
6. **The legal position is weaker than "a publisher with no products of its own".** This is my reading, not legal advice.
   - The OLG Munich ruled on 30 October 2025 that a press outlet's affiliate link without adequate disclosure is an unfair commercial act under §5a(4) UWG. Affiliate income makes the content commercial for UWG purposes.
   - Publishing that a named seller's listing is fraudulent, on one unit tested by one person with a hobby-grade tester, is the kind of claim warning letters target. In Germany, consumer tests are tolerated when they are neutral, objective and expert. That's my understanding of long-standing case law; I didn't verify it this session.
   - Warentest meets that standard with accredited labs. A one-person affiliate site is in a weaker position.
7. **The tripwire can't fire, either way.**
   - "Kill if nothing is growing (no search traffic, no returning viewers)" sets no number. A few dozen visits always show up, so it never triggers.
   - Ten uploads is also far too few to read anything. vidIQ reports that most creators pass 1,000 subscribers only after 40–150+ uploads.
   - So after 10 tests the founder learns nothing, and the "few weekends" turn into a few months.
8. **The time cost is still unstated.**
   - Each test means a full charge, discharges at several loads (hours each), a temperature log, a write-up and, for YouTube, filming and editing.
   - At a beginner's pace that's roughly 15–30 hours per published test (estimate), so 150–300 hours for the tripwire.
   - It also means repeatedly charging and discharging lithium packs at home, including the no-name ones the format is built to catch.
9. **The career value is real, and it's a reason not to start a business.** A calibrated test rig, a written uncertainty budget and a GitHub repo of logs make the same portfolio piece. That needs no channel, no affiliate links, no brand and no council. If the portfolio is what survives failure, it's also the whole point, and it costs 20 hours, not 300.

## The money, on the Believer's own best case

Illustrative estimate. A new English channel that averages 3,000 views per test video (optimistic for a channel starting at zero subscribers), at the AIR median of $2.33 RPM:

| Item | 10 tests |
|---|---|
| Ad revenue, if YPP were already active (it won't be) | about $70 |
| Affiliate: 1% click-through, 5% conversion, €0.90 each | about €14 |
| Units bought | €200–600 |
| Hours | 150–300 |

Even at 10 times that traffic it's under €1,000, against months of evenings. The previous analysis's "10× better in English" multiplies a number that is close to zero.

## The fastest way this dies

Someone types "how much does a 20000mAh power bank really hold". Google's AI Overview answers "about 12,000–13,000 mAh at 5 V, because of 3.7 V cells and conversion losses". Sometimes it cites techtest.org or lygte-info, sometimes First Principle. Nobody clicks. Ten careful tests later, the site has a few hundred visits. The founder can't tell whether that counts as "growing", so the project drifts instead of dying cleanly. The archive was meant to prevent exactly that outcome.

## The fatal flaw

**For most buyers, the question this register answers is settled by a free rule of thumb, and the outliers are already measured.** An honest bank delivers about 60–75% of its mAh at the port, and every AI answer says so. The remaining cases are already covered free by techtest.org, lygte-info and ChargerLAB, and with paid authority by Warentest and Which?.
- What's left for a newcomer is no-name listings that change too fast to rank and that nobody searches for by name.
- Those clicks are being cut by 58% by AI Overviews, and they earn about $2 per 1,000 views.
- RTINGS, with the best brand in the field, just concluded that open test data doesn't pay.

If the rule of thumb answers most searchers' question, there's no audience and therefore no money, and check 3 fails for the third time. Don't build it as a business. If the founder wants the instrumentation portfolio, build the rig and publish the repo; that doesn't need First Principle.

---

**Estimates and gaps:**
- My estimates: the revenue table, units and hours per test, purchase prices, and the time before YPP.
- I couldn't get search-volume data for per-listing capacity queries. Everything I say about demand is inferred.
- Every figure comes from search-result snippets; I didn't open any of the pages.
- Not verified:
  - lygte-info's total count of power-bank reviews;
  - Amazon.de's 2026 electronics rate;
  - the YouTube Shopping Germany launch date;
  - the German case law on consumer tests (my understanding).

**Sources:**
- Referees and testers:
  - Warentest: [test page](https://www.test.de/Powerbanks-im-Test-5019032-5019037/), [press release 2026](https://www.test.de/presse/pressemitteilungen/Powerbanks-Verlaessliche-Stromreserve-fuer-alle-Faelle-6273514-0/), [earlier press release](https://www.test.de/presse/pressemitteilungen/Powerbanks-Nicht-immer-so-energiegeladen-wie-draufsteht-5844107-0/), [inside-digital](https://www.inside-digital.de/news/beste-powerbank-kaufen-stiftung-warentest-deckt-fiese-falle-auf)
  - [Which? how we test](https://trustedtraders.which.co.uk/reviews/portable-power-bank-chargers/article/how-we-test-portable-power-bank-chargers-abE1B5y8zDhk)
  - [CHOICE](https://www.choice.com.au/electronics-and-technology/phones/mobile-phones/articles/power-banks-that-dont-live-up-to-claimed-capacity)
  - techtest.org: [200+ comparison](https://techtest.org/?p=40084), [method](https://techtest.org/wie-powerbanks-und-ladegeraete-testen/), [Zendure X6PD](https://techtest.org/die-zendure-zdpx6pd-usb-c-hub-und-powerbank-20000mah-im-test/)
  - [lygte-info method](https://lygte-info.dk/info/usbPowerSupplyTestHow%20UK.html), [BudgetLightForum USB power devices](https://budgetlightforum.com/c/edc-gear/usb-power-devices/65), [MySensors forum on lygte-info](https://forum.mysensors.org/post/111381)
  - [ChargerLAB power banks](https://www.chargerlab.com/category/reviews-power-banks-stations/), [Tom's Hardware 13 banks](https://www.tomshardware.com/peripherals/usb/we-tested-13-power-banks-to-help-you-choose-the-best-one-from-10-25k-mah-and-20-220w)
  - [Project Farm video mirror](https://makiuto.github.io/p/best-power-bank-portable-charger-under-30-let-s-find-out.html), [Digitec community test](https://www.digitec.ch/en/page/which-power-bank-really-has-power-12991)
- Capacity physics: [Anker support](https://service.anker.com/uk/article-description/Why-is-the-Rated-Capacity-of-Power-Banks-Lower-Than-Expected), [Anker how-to](https://www.anker.com/uk/blogs/power-banks/how-to-check-capacity-of-power-bank)
- Believer's "why now" checks:
  - [Lufthansa Group notice](https://business.lufthansagroup.com/us/en/program/experts/news/power-banks-on-board--updated-regulations-from-january-2026)
  - [CPSC second Anker recall](https://www.cpsc.gov/Recalls/2025/Anker-Power-Banks-Recalled-Due-to-Fire-and-Burn-Hazards-Manufactured-by-Anker-Innovations-1), [Notebookcheck](https://www.notebookcheck.net/Nearly-half-a-million-Anker-power-banks-recalled-over-fire-and-burn-hazards.1118942.0.html), [KTVU June recall](https://www.ktvu.com/news/anker-bower-banks-recall)
  - EU battery labelling: [CMS](https://cms.law/en/gbr/legal-updates/eu-sustainable-batteries-regulation-where-are-we-now), [Element](https://www.element.com/resources/articles/eu-battery-regulation-compliance-deadlines), [UK gov](https://www.gov.uk/guidance/eu-batteries-regulations-in-northern-ireland)
- AI and traffic:
  - [Ahrefs: AI Overviews reduce clicks 58%](https://ahrefs.com/blog/ai-overviews-reduce-clicks-update), [Business Wire](https://www.businesswire.com/news/home/20260518322756/en/)
  - RTINGS: [membership](https://www.rtings.com/company/revamping-our-membership-program), [how we make money](https://www.rtings.com/company/how-we-make-money), [Back2Gaming](https://www.back2gaming.com/news/rtings-locks-full-test-results-behind-a-paywall-to-combat-ai-scraping/)
  - [Search Engine Land: HouseFresh](https://searchengineland.com/review-site-google-traffic-affiliate-seo-content-440143)
- Money:
  - RPM: [AIR Media-Tech](https://air.io/en/air-data-findings/which-youtube-niche-makes-the-most-money-in-2026-ranked-by-real-rpm-and-cpm), [FluxNote](https://fluxnote.io/blog/youtube-rpm-by-niche-2026)
  - Growth: [vidIQ subscriber benchmarks](https://vidiq.com/research/youtube-subscriber-benchmarks-2026/), [vidIQ uploads to 1,000](https://vidiq.com/blog/post/how-many-videos-to-get-1000-subscribers)
  - YouTube Shopping: [YouTube Germany](https://blog.youtube/intl/de-de/news-and-events/youtube-affiliate-shopping-startet-in-deutschland/), [retail-news](https://retail-news.de/youtube-shopping-affiliate-programm-deutschland/), [Inc.](https://www.inc.com/annabel-burba/youtube-just-lowered-the-bar-for-affiliate-earnings-now-creators-with-500-subscribers-can-cash-in/91321914)
  - Amazon.de: [Händlerbund](https://ohn.haendlerbund.de/themen/unternehmen-maerkte/9599-amazon-neues-affiliate-provisionsmodell), [fee schedule](https://partnernet.amazon.de/gp/associates/promo/advertisingfeeschedule)
- Legal: [OLG München 29 U 2633/24 e](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-GRURRS-B-2025-N-38058), [BGH I ZR 27/22 (LTO)](https://www.lto.de/recht/kanzleien-unternehmen/k/bgh-i-zr27-22-keine-haftung-amazon-uwg-irrefuehrende-werbung-affiliate-partner)
- Project files read:
  - /home/user/test/council/sessions/2026-12-03-referee-rebrand/idea.md
  - /home/user/test/council/sessions/2026-12-03-referee-rebrand/1-believer.md
  - /home/user/test/council/ledger.md
  - /home/user/test/council/sessions/2026-09-28-verified-spf-sunscreen/2-skeptic.md
  - /home/user/test/council/sessions/2026-09-28-verified-spf-sunscreen/4-judge.md
  - /home/user/test/README.md (searched for the re-entry checks, not read in full)
