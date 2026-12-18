---
name: verified-research-pass
description: Run a research pass on locked, labelled premises: verify live requirements on the page itself, separate verified facts from inference, and never let an unconfirmed premise silently decide the answer.
---

# Verified research pass

## Lock the premises before you search

- Restate the premises the pass will rely on in one short list before you search anything.

- Mark every premise as confirmed by the user, unconfirmed, or corrected by the user, and keep that label visible through the pass and into any later work that uses the premise.

- Ask the user to confirm or correct any unconfirmed premise that would change which options count, and wait for that answer before you search on it.

- Treat a premise the user has corrected as replaced, and recheck any earlier recommendation that relied on the old version.

- Stop the pass and say so plainly when a premise you need is still unknown and no honest answer is possible without it.

## Search only inside the locked premises

- Search only for options that satisfy the locked premises, and exclude an option that fails one even when it looks attractive.

- Check each live requirement on the page itself, such as a credential, a fee, a language level, or a capital need, and record the page as the source.

- Mark any option you could not verify as untested rather than treating it as a survivor or a kill.

## Present the full breakdown first

- Present every component of a total or a ranking in the first answer, and name each component you left out and why.

- Label a partial figure as partial in the same sentence that gives the number, and give the conditions that would change it.

- Recheck the scope of your answer before you defend it when the user challenges a number, and correct the scope first when you find a missing component.

## Carry movable premises into later work

- Mark any premise that can move after the pass, such as an announced opening or closing date, a price, an eligibility window or an availability claim, and record its source, the date you checked it and the announcement that would change it.

- State a movable premise in later copy, deadlines and reminders no more firmly than its source states it, and keep words like planned or expected wherever the source keeps them.

- Recheck a movable premise against its primary or official source before any deadline, listing, purchase or scheduled reminder that depends on it, and record the new check date beside the premise.

- Treat a deadline built on a movable premise as provisional until that recheck is done, and say so in the same message that gives the user the deadline.

- Sweep every downstream artifact in the same pass when a movable premise changes or the user corrects one, covering listing copy, scheduled jobs, tracked items and saved notes, so no stale version keeps acting on the old premise.

## Record what was killed and what stays open

- List the options you killed with the reason for each, so the user can see what was checked and not only what survived.

- List the premises that stayed untested at the end, and name the single question that would test each one.

- Offer the next concrete step only after the premises, the full breakdown, the killed list and any movable premise recheck are all on the table.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for one document or screenshot that settles a disputed premise instead of searching around it.

- Split a wide pass into one small pass per premise when the premises point to different option sets.
