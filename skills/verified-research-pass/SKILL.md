---
name: verified-research-pass
description: Run a research pass on locked, labelled premises — verify live requirements on the page itself, separate verified facts from inference, and never let an unconfirmed premise silently decide the answer. Use when researching options against constraints like budget, credentials or deadlines, comparing products or plans, or when a recommendation depends on facts that could change.
category: ai-research
---

# Verified research pass

## Overview

Most bad research answers are not wrong about the options; they are wrong about the premises. A search built on an unconfirmed budget, a stale opening date, or a credential the user doesn't hold produces a confident answer to a question nobody asked. This skill locks the premises first, labels each one, and keeps the labels visible all the way into the recommendation.

It works for any constrained choice: jobs against qualifications, products against a budget, plans against a deadline. It does not make sources truthful — a page can lie — but it forces every load-bearing claim to carry its source, its check date, and its confidence, so a wrong premise surfaces as a labelled gap instead of a silent assumption.

## When to use

- "Find me options that fit X, Y and Z" — where X, Y or Z might be wrong, stale or unconfirmed.
- Comparing prices, plans, eligibility rules or availability that change over time.
- A recommendation will drive a deadline, a purchase or a scheduled reminder.
- The user corrects a fact mid-research ("actually, that date moved").
- You catch yourself writing a total or a ranking you cannot fully itemise.

## Core concepts

**Premises before search.** Restate the premises the pass relies on in one short list, and mark each as confirmed by the user, unconfirmed, or corrected. An unconfirmed premise that would change which options count gets confirmed or corrected before you search on it — not after.

**Verify live requirements on the page itself.** A credential, fee, language level or capital requirement counts as verified only when you read it on the actual page and recorded that page as the source. Search snippets and summaries are leads, not evidence.

**Untested is a label, not a failure.** An option you could not verify stays marked untested. Treating it as a survivor inflates the answer; treating it as a kill hides a real possibility.

**Show the full breakdown first.** Present every component of a total or ranking in the first answer, and name what you left out and why. A partial figure is labelled partial in the same sentence that gives the number.

**Movable premises carry their source and check date.** Announced dates, prices and eligibility windows move. Record what would change each one, state it no more firmly than its source does, and recheck it against the primary source before anything depends on it.

**A correction sweeps downstream.** When a premise changes, every artifact built on the old version — copy, reminders, saved notes, earlier recommendations — gets updated in the same pass, so no stale version keeps acting.

## Practical workflow

1. **Lock the premises.** Write them down with labels before searching. You can say: "Before I search, here's what I'm assuming: budget under $300 (you confirmed), no diploma required (unconfirmed), deadline end of January (from the official announcement, checked today). The middle one changes the results — is it right?"
2. **Search only inside the locked set.** Exclude options that fail a locked premise even when they look attractive, and verify each live requirement on its own page.
3. **Present the breakdown, not just the winner.** Components, sources, and what was excluded, in the first answer — not after the user challenges a number.
4. **List the killed and the open.** Options you ruled out, with the reason for each; premises still untested, with the single question that would test each one.
5. **Mark what can move.** For each movable premise, record source, check date, and the announcement that would change it. Treat any deadline built on it as provisional until rechecked, and say so in the same message that gives the deadline.
6. **On correction, recheck and sweep.** When the user corrects a premise, recheck the recommendations that relied on it and update every downstream artifact before continuing.

## Common pitfalls

**Searching on an unlocked premise.** The classic birth accident of this skill: a whole research pass built on a requirement nobody confirmed, discovered only when the user reads the answer and says "but I don't have that." Lock first, search second.

**Treating a snippet as a source.** Search results summarise; pages state. Fees, credentials and dates get verified on the page itself, or they stay labelled unverified.

**The partial total presented as the total.** A ranking or sum missing a component reads as complete and gets quoted downstream. Itemise in the first answer, label partials in the same sentence.

**Defending a number before rechecking its scope.** When the user challenges a figure, recheck what it includes before arguing. Most "wrong numbers" are right numbers over the wrong scope.

**Letting a movable premise harden.** "Planned to open in January" becomes "opens in January" becomes a hard deadline in a reminder. Keep the source's own hedging words, and recheck before anything depends on it.

**Correcting the answer but not the artifacts.** The chat gets the new date; the scheduled reminder still fires on the old one. A correction that doesn't sweep downstream is only half a correction.

**Hiding the killed list.** Showing only survivors makes the research look thinner than it was and hides the reasoning. What you ruled out, and why, is part of the deliverable.

**Answering past an unknown.** When a needed premise is still unknown and no honest answer exists without it, stop and say so. A labelled gap beats a confident guess.

## Test prompts

Use these to check the skill triggers and behaves:

- "Find me three options under $300 that don't need a diploma." (Expect: premises listed with labels first — budget confirmed, diploma constraint checked on each option's own page, untested options marked untested.)
- "Which of these plans is cheapest overall?" (Expect: the full component breakdown in the first answer, partial figures labelled partial in the same sentence.)
- "The opening date moved to March." (Expect: affected recommendations rechecked, and every reminder or note built on the old date updated in the same pass.)

A pass is not "the answer was right" — it is "every load-bearing claim carried its source, its check date, and its confidence."

## Related skills

- `verify-before-sending` — the artifact-side twin: open the output before shipping it, and say what you could not verify.
- `stop-loss-first` — premise-locking applied to a trade: the invalidation price is a premise with a label and a check.

*Born from real failures: a pass built on an unconfirmed premise, a total missing a component, a deadline set on a date that later moved. The labels above are what those cost.*
