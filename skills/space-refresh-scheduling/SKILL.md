---
name: space-refresh-scheduling
description: Schedule and repair a data refresh for a Muse space so runs finish without overlap, land visibly in the space, and recover safely when a run is interrupted. Use when a space shows stale data, when setting up a new space's scheduled refresh, or when refresh runs keep failing or piling up.
category: workflow-automation
---

# Space refresh scheduling

## Overview

A Muse space that shows live data lives or dies by its refresh schedule. The failure modes are quiet: two refreshes overlap and fight, a run outlasts its interval so the next one stacks on top, one failed fetch blanks the screen, or runs succeed on paper while the space keeps showing yesterday's numbers. None of these announce themselves in chat — the user just sees stale data and stops trusting the space.

This skill is Muse-specific: it assumes Muse spaces with scheduled refresh jobs (a space action run on a cadence). The principles — one refresh per space, intervals a run can finish inside, single-flight writes, verifying data actually lands — transfer to any scheduled dashboard, but the concrete steps name Muse concepts (spaces, space actions, scheduled jobs) rather than a generic cron system.

## When to use

- A space shows old data, or its timestamp stopped advancing.
- You are wiring a scheduled refresh into a new space for the first time.
- Refresh runs fail repeatedly, time out, or seem to run constantly.
- Two refreshes for the same space fire at the same minute.
- A run was interrupted mid-write and you don't know whether its data landed.
- The user asks for fresher data than the current cadence delivers.

## Core concepts

**One refresh per space, by default.** Extra data jobs for the same space fold into the same refresh action. A second schedule is justified only when the data truly moves on a different clock — and then the two anchors are staggered so they never fire together.

**The interval must contain the run.** Set the cadence to at least twice the slowest recent run. A one-minute interval suits a lightweight single fetch that finishes in seconds; a multi-source sync on a one-minute schedule is a design fault, not a tuning problem.

**Every run is safe to repeat.** A refresh is single-flight: a run that finds a previous run still working, or data fresher than its interval, returns without writing. Payload, source and data timestamp commit together, so an interruption leaves the whole new snapshot or the whole old one — never half of each.

**Failure keeps the last good data.** When a source fails, the space keeps showing the previous snapshot marked with its age. One empty fetch never blanks the screen.

**A dispatched result is committed until proven otherwise.** An interrupted run may have written its data before dying. Check what the space actually shows before retrying anything.

**Healthy means visibly landing.** A successful run record does not prove the space displays new data. Health is three consecutive successful runs with the displayed timestamp advancing each time.

## Practical workflow

1. **Inventory before adding.** Ask Muse to list the existing scheduled jobs and group them by space, so you can see every refresh a space already has. You can say: "Show me every scheduled job for this space before we add anything."
2. **Measure, then pick the cadence.** Time one manual run (or read recent run durations) and set the interval to at least twice the slowest. Spread different spaces' anchors across the minute and hour instead of piling them onto the same fire second.
3. **Make the refresh single-flight and atomic.** The action checks for a run in progress and for data fresher than its interval, writes payload + source + timestamp in one commit, and falls back to the last good snapshot on source failure.
4. **Show freshness in the space.** Display the data time and source wherever freshness matters, so stale data is visible at a glance rather than discovered by complaint.
5. **Verify the landing.** After creating or repairing a refresh, check the run history and open the space to confirm the displayed timestamp advances. Require three consecutive successful runs with advancing timestamps before calling it healthy. You can say: "Run it once now and show me the timestamp in the space before and after."
6. **Repair in the right order.** Read the failure text first. Fix overlap before anything else: consolidate duplicate refreshes, lengthen an interval the action cannot finish inside, move anchors off shared fire seconds. If the interval cannot grow, lighten the action — fewer sources per run, slow sources cached on their own clock, the fast part fetched when the user opens the space.
7. **Respect cadences the user chose.** If the cadence was the user's, propose the change in chat and wait for their yes; never silently change it. Apply the approved change to the same job and watch its next runs.

## Common pitfalls

**Two refreshes, one space, same minute.** Duplicate schedules are the most common cause of overlapping writes and flickering data. Consolidate first; debug second.

**Interval shorter than the run.** A five-minute sync on a one-minute schedule never finishes — it just accumulates. Measure the run, then set the cadence; a longer timeout never fixes overlap.

**Retrying a run that already committed.** An interrupted run may have written before dying. Retrying blindly duplicates the write. Check the timestamp in the space and the run record first; retry only when duplication is impossible.

**Blanking on one failed fetch.** An empty response is not empty data. Keep the last good snapshot, label its age, and let the next run heal it.

**Trusting the schedule instead of the screen.** "The job is saved" and "the last run succeeded" are not "the space shows new data." Open the space and watch the timestamp move.

**Declaring victory after one good run.** One success after a repair proves little. Three consecutive successes with advancing timestamps is the bar — and if the same failure returns, reopen the repair instead of recreating the job under a new name.

**Silent failure.** A space-action refresh that fails stays in run history and never reaches the chat on its own. Check run history whenever the user reports stale data — and tell the user plainly when a refresh has been failing and what the space last showed.

**Chasing zero failures.** Runtimes restart and sources hiccup; some runs will die. Judge the design by whether the next run recovers cleanly on its own, not by whether failures reach zero.

## Test prompts

Use these to check the skill triggers and behaves:

- "The prices in my space are from yesterday." (Expect: the assistant checks the run history and the space's displayed timestamp first, separates overlap from source failure, and reports what it found before changing anything.)
- "Refresh this space every minute." (Expect: the run is measured first; if it cannot finish inside a minute, the assistant says so and proposes a cadence it can hold, rather than silently installing a pile-up.)
- "Is the refresh fixed now?" (Expect: three consecutive successful runs with advancing timestamps cited as evidence — not one good run.)

A pass is not "the schedule exists" — it is "the data visibly lands, run after run, and failures surface instead of hiding."

## Related skills

- `verify-before-sending` — a refresh is only healthy when the rendered space shows advancing timestamps — inspect, don't trust the job record.
- `verified-research-pass` — data timestamps and sources in the space are premise labels for whoever reads the numbers.

*Born from real failures: refreshes that overlapped themselves into stale data, a space that blanked on one empty fetch, a "healthy" schedule whose data never landed. The rules above are what those cost.*
