# Council ledger

The council's shared memory: every idea it has reviewed and every verdict, newest first. The Judge adds an entry at the end of each session. The full arguments are in [`sessions/`](sessions/).

Entry format:

```markdown
## <YYYY-MM-DD> · <idea name>

- **Idea:** one or two sentences
- **Verdict:** BUILD | FIX FIRST | KILL
- **Biggest risk:** one line
- **10-minute test:** what the founder runs before writing any code
- **Flips to BUILD when:** the exact change (FIX FIRST only)
- **Next session starts from:** where to pick up
- **Arguments:** links to the session's idea brief and each role's argument
```

---

<!-- New entries go directly below this line, newest first. -->

## 2026-12-03 · First Principle as the referee (power-bank testing)

- **Idea:** Stop making products and become the referee instead. First Principle would buy overclaimed power banks off the shelf, publish measured Wh against the label with a published method, raw CSVs and stated uncertainty, in English, and earn from YouTube ads, affiliate links and later memberships. The brief reread check 2 for a media idea as "does real money show up, at a cost the founder can carry?"
- **Verdict:** KILL
- **Biggest risk:** Free referees already own the number: techtest.org (200+ banks, measured in Wh) and lygte-info (English, with curves) publish it. The closest of them says that after 10 years his affiliate income "no longer flows like it used to". So check 3 fails a third time, and check 2 fails even under the softened wording.
- **10-minute test:** Every figure in the session came from search snippets, so check the fact the KILL rests on yourself. Take the top 10 power banks under €40 on Amazon.de's bestseller list today and search for each model on techtest.org, lygte-info and the Stiftung Warentest 02/2026 list. Count how many already have published measured capacity. If 6 or more do, the gap doesn't exist and the KILL stands. If 4 or fewer do, bring the list back. The council reopens the idea only to run the Investor's paid-pot page, and it moves forward only if 100 different strangers pay within 30 days. Then open techtest.org's "Info und Transparenz" page and read for yourself what the only person already doing this full-time earns.
- **Flips to BUILD when:** Not applicable (KILL). A better format (CSVs, per-unit records, AliExpress listings) can't flip it, because the number is already published free and the money doesn't show up even on the Believer's best case. Only the 10-minute test coming out the other way, followed by 100 paying strangers, reopens it.
- **Next session starts from:** The project stays archived. Three candidates have now hit the same wall, so the founder should adopt the referee clause in check 3 before the next council: consumer testers and free hobby testers that buy off the shelf count as owning the number. If non-product ideas are allowed back in, rewrite check 2 for them with a number and a deadline (for example, €X a month from strangers within 12 months), not "does real money show up". Next candidate: shortlist #2, measured-comfort bedding, and run the referee check first. The instrumentation portfolio (a calibrated rig, an uncertainty budget, a public repo of logs, about 20 hours) is worth doing as a personal project outside First Principle and outside the council.
- **Arguments:** [Idea brief](sessions/2026-12-03-referee-rebrand/idea.md) · [Believer](sessions/2026-12-03-referee-rebrand/1-believer.md) · [Skeptic](sessions/2026-12-03-referee-rebrand/2-skeptic.md) · [Investor](sessions/2026-12-03-referee-rebrand/3-investor.md) · [Judge](sessions/2026-12-03-referee-rebrand/4-judge.md)

## 2026-09-28 · First Principle, verified-SPF facial sunscreen

- **Idea:** A daily facial sunscreen sold on one verified number, its SPF. Every formula and batch would be tested at several independent labs (in vivo, ISO 24444), labelled below the worst result, and every raw result published. It was the first candidate through the re-entry screen after the purifier was killed, sold first to skincare-literate buyers in DACH and the Nordics.
- **Verdict:** KILL
- **Biggest risk:** The referee already owns the number: Stiftung Warentest, which no brand pays, rated dm's €5.25 SPF 50+ face fluid "gut", and labs a brand pays for itself are weaker evidence at nearly five times the price.
- **10-minute test:** Every figure in the session came from search snippets, so check the fact the KILL rests on yourself. Open Stiftung Warentest's most recent face-sunscreen test and list the SPF 50 and 50+ products it rated "gut" that met their label on UV protection. Then look up each one's price per 50 ml at dm or Rossmann today. If at least one costs less than €24.95 (the price the Investor's unit economics need), check 3 fails and the KILL stands. If none does, bring the list back and the council reopens sunscreen.
- **Flips to BUILD when:** Not applicable (KILL). No change to the testing plan can flip it: more labs paid for by the brand don't make its evidence independent, and pre-orders don't change check 3. Only the 10-minute test coming out the other way reopens sunscreen. A different headline number would be a new candidate.
- **Next session starts from:** The KILL ends this candidate, not the brand, and the project stays archived. Both candidates hit the same wall: the number was measurable, so referees and reviewers had already measured it, and a cheap product had already passed. Before the next council, add referees to re-entry check 3: consumer testers that buy off the shelf (Warentest, Tænk, Which?, Öko-Test) count as measured competitors. Then run that check first on shortlist #2, measured-comfort bedding: does a referee already publish measured warmth for duvets that cost less? Carry one practice to any future consumable: a batch code that opens that batch's raw results.
- **Arguments:** [Idea brief](sessions/2026-09-28-verified-spf-sunscreen/idea.md) · [Believer](sessions/2026-09-28-verified-spf-sunscreen/1-believer.md) · [Skeptic](sessions/2026-09-28-verified-spf-sunscreen/2-skeptic.md) · [Investor](sessions/2026-09-28-verified-spf-sunscreen/3-investor.md) · [Judge](sessions/2026-09-28-verified-spf-sunscreen/4-judge.md)

## 2026-09-26 · First Principle, product #1 (air purifier)

- **Idea:** A €400 home air purifier (EC centrifugal fan, H13 HEPA, about 2.3 kg of refillable carbon, 300–400 m³/h CADR target, open filters, measured filter life, local control, no ozone) as the first product of First Principle, an EU brand that only claims what it can measure. It sells first to engineer-skeptics in DACH and the Nordics.
- **Verdict:** FIX FIRST
- **Biggest risk:** No winning number: a £251 PC-fan box (Luggable XL-7) already delivers 440 m³/h at 38.8 dB(A), and HEPA plus 2.3 kg of carbon cost this engine decibels and a parts bill that €400 can't carry.
- **10-minute test:** In an EC-fan maker's online selector (ebm-papst or Ziehl-Abegg), find the quietest fan for 450 m³/h at 100 Pa (the H13 module's ~75 Pa plus a wide, shallow carbon tray and housing; estimate) and read its A-weighted sound power. Up to 50 dB(A): build the prototype. Above 50 dB(A): KILL.
- **Flips to BUILD when:** all three pass. (1) A plywood prototype with the 287 × 592 mm H13 module and all 2.3 kg of carbon installed beats a Luggable XL-7 on CADR at equal noise: same room, same meter, same decay method. (2) Written supplier quotes put landed cost at no more than 50% of the net price (€168 at €400). (3) A page showing the measured chart collects 300 paid €50 refundable deposits in 30 days. If (1) fails or (3) misses 300, KILL.
- **Next session starts from:** the fan-selector result. If it passed, bring the prototype-vs-Luggable measurement, then the quotes and the deposit count. Website and Claims Log code stay frozen until (1) passes. On a KILL, the brand stays and the next session picks a new product #1.
- **Arguments:** [Idea brief](sessions/2026-09-26-first-principle/idea.md) · [Believer](sessions/2026-09-26-first-principle/1-believer.md) · [Skeptic](sessions/2026-09-26-first-principle/2-skeptic.md) · [Investor](sessions/2026-09-26-first-principle/3-investor.md) · [Judge](sessions/2026-09-26-first-principle/4-judge.md)
- **Follow-up, 2026-09-26 (recorded by Claude): gate 0 failed.** The quietest fan the founder found for 450 m³/h at 100 Pa has a sound power of 59.3 dB(A) (K3G250RE0707), 9.3 dB over the limit. Under the tripwire, product #1 as specified is killed; the brand stays. Raw numbers and analysis: [product doc](../docs/04-product.md). The next session starts from choosing what to bring: a carbon-first purifier without the H13 module, or new categories.
- **Follow-up, 2026-09-26 (founder's decision): project archived.** First Principle isn't dead; it's filed away until a category is found where the physics allow a 50% gross margin. The three re-entry checks are in the [README](../README.md). The next session starts from a candidate category that has passed them.
