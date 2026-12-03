# Blind calibration test, 2026-12-03

**Why:** three First Principle candidates in a row were killed. The founder asked whether the ideas were bad, or whether the council kills more easily than it approves. This test runs the council, unchanged, on four real companies as they were pitched on day one. Two later succeeded and two failed. If the council kills all four, it can't tell them apart.

**Design:**
- Four briefs, labelled A to D, with names removed. Each describes the idea, the founder and the market as they stood on the pitch date, with no hindsight.
- Each runs through the normal sequence (Believer, Skeptic, Investor, Judge) with the agents' prompts unchanged.
- First Principle's re-entry checks are left out, so this tests the council itself, not the founder's checks.
- Each role is told to use only evidence from before the pitch date and to end with a one-line recognition note, so leaks can be flagged.
- Nothing is written to the ledger.

**Scoring, fixed before running:**
- A later success is scored right if it gets BUILD or FIX FIRST, and wrong if it gets KILL.
- A later failure is scored right if it gets KILL. FIX FIRST on a failure gets half credit only if its "flips to BUILD" condition would have exposed the real cause of failure before major money was spent.
- Sessions where a role recognised the company or used later facts are flagged as contaminated.

The identities and outcomes are added below only after all four Judges have ruled, so no agent can find them in the repo.

## Results

| Brief | Real company | Pitch date | What happened | Council verdict | Score |
|---|---|---|---|---|---|
| [A](idea-a/4-judge.md) | Anker | mid-2011 | Success: became a leading charging-accessory brand, listed in Shenzhen in 2020 | FIX FIRST | Right |
| [B](idea-b/4-judge.md) | Oura | October 2015 | Success: Kickstarter funded, later a multi-billion-dollar company | FIX FIRST | Right |
| [C](idea-c/4-judge.md) | Juicero | early 2016 | Failure: shut down in September 2017 | KILL | Right |
| [D](idea-d/4-judge.md) | Molekule | early 2017 | Failure: an advertising watchdog (NAD) told it to drop or change its performance claims in 2019, independent tests rated it poorly, and it went bankrupt in 2023 | FIX FIRST | Half: its flip condition (independent CADR and aldehyde tests, drop the "HEPA only captures" claims) targets the actual cause of failure |

**Score: 3.5 out of 4.**

### Contamination: every role recognised every company

All 16 roles said they recognised the real company. Each one said it used only evidence from before the pitch date, and the cited sources mostly support that. But every Judge also said hindsight could have nudged its verdict, and each nudge pointed toward the real outcome:
- **A:** away from KILL.
- **B:** toward leniency.
- **C:** toward KILL.
- **D:** more weight on the Skeptic's room-performance argument.

So 3.5 out of 4 is an upper bound, not a clean measurement. The full recognition notes are below. They were kept out of the repo until all four Judges had ruled. Partway through the test, at the founder's request, the notes naming the companies were removed from the argument files, so the later roles couldn't read them. By then the Skeptics had already read the Believers' notes.

### What the test does show

1. **The council doesn't kill everything.** Three of four got FIX FIRST, including both later successes, and it killed the one with the clearest broken economics (C).
2. **It never gives BUILD.** Even the two that later succeeded only got FIX FIRST, because no idea has paying customers on paper. FIX FIRST is the council's "yes, with conditions". Read it that way, not as a failure.
3. **The conditions are where it discriminates.** For A and B, FIX FIRST came with cheap demand tests: a price test and a Kickstarter used as a go/no-go gate. For D, the condition was a performance test the product would probably have failed.
4. **The First Principle re-entry checks were not part of this test.** By the Skeptics' own findings, both successes had incumbents already selling the thing: Lenmar for A, and Fitbit, Basis and WHOOP for B. Check 3 as currently written ("nobody owns the number") would probably have stopped both.

### Recognition notes, verbatim summaries

- A, Believer: recognised; left out what happened after mid-2011; all sources dated February 2011 or earlier.
- A, Skeptic: recognised; sources dated September 2010 or earlier plus one from April 2011; later AmazonBasics growth figures ignored.
- A, Investor: recognised; fee figures in search results were current or undated, so treated only as rough estimates.
- A, Judge: recognised; that knowledge could have pushed it away from KILL; held back BUILD on the unproven price premium and the fire liability.
- B, Believer: recognised; all evidence on or before October 2015 except one undated article, used only for a 2007 citation.
- B, Skeptic: recognised; WHOOP's $12M round couldn't be dated, so it relied on earlier funding only; dates on the Basis validation findings unchecked.
- B, Investor: recognised; later smart-ring coverage ignored. It also anonymised other companies in its table, over-applying the no-names rule.
- B, Judge: recognised; hindsight could have pushed it toward leniency and may have helped it choose FIX FIRST over KILL.
- C, Believer: recognised; evidence dated 2014–2015.
- C, Skeptic: recognised, along with the founder's link to Organic Avenue, which closed in October 2015, before the pitch; latest sources from February 2016 are borderline "early 2016".
- C, Investor: recognised; SodaStream's FY2015 20-F may be a few weeks after the pitch; later meal-kit retention data excluded.
- C, Judge: recognised; that knowledge could have pushed it toward KILL; every load-bearing point rests on the arguments.
- D, Believer: recognised; post-2017 search results left out, except that the EPA "up to 10x" wording may postdate the pitch.
- D, Skeptic: recognised; current-page Coway and Airocide figures used only as estimates.
- D, Investor: recognised; some post-pitch pages used only for list prices and a 2016 Kickstarter total.
- D, Judge: recognised; can't rule out that hindsight reinforced the weight it gave the room-performance argument.

### A cleaner rerun, if wanted

Use companies the models are unlikely to know: small crowdfunded hardware projects with a known outcome, matched in pairs of successes and failures. Separately, rerun A and B with the First Principle re-entry checks added, to measure how much of the past kills came from the checks rather than from the council.
