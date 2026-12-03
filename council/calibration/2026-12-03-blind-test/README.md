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

*Pending.*
