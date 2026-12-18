---
name: space-refresh-scheduling
description: Schedule and repair a space data refresh so runs finish without overlap, land visibly in the space, and recover safely when a run is interrupted.
---

# Space refresh scheduling

## Give each space one refresh

- List the existing jobs with `cron.list` before you add anything, and group them by space slug so you can see every refresh a space already has.

- Keep one `space_action` refresh cron per space as the default, and fold extra data jobs for that space into the same action instead of scheduling a second action beside it.

- Add a second refresh for the same space only when its data truly moves on a different clock, and stagger the two anchors so they never fire in the same minute.

- Pass `refresh_triggers` on `artifact.create_web_fullstack` or `artifact.edit` while a build is running, and let the builder install the refresh instead of adding the same schedule yourself with `cron.add`.

- Schedule a published action directly outside a build, and find the action name with `artifact.list_actions` before you call `cron.add`.

- Read the saved job back with `cron.view` after every add or update, and confirm the slug, action, cadence and next run match what you intended.

## Set an interval the action can finish inside

- Measure the action before you pick its cadence, using the run durations in `cron.runs` for an existing refresh or one timed manual run for a new action.

- Set the interval to at least twice the slowest recent run, so a slow source or a busy minute still leaves the run finished before the next one fires.

- Reserve a one minute interval for a lightweight single fetch that finishes in a few seconds, and treat a multi source sync on a one minute worker schedule as a design fault. Fix it by lightening the action or by proposing a longer cadence, never by silently changing a cadence the user chose.

- Meet a freshness demand the worker cannot hold by fetching in the space when the user opens it or by polling lightly on the client, and keep the scheduled worker on the slower cadence it can finish. Keep the scheduled refresh for history, ledgers and anything that must accumulate while the space is closed.

- Show the data time and source inside the space whenever freshness matters, so the user can tell fresh data from stale data at a glance.

- Spread the anchors of different spaces across the minute and the hour, and avoid piling several spaces onto the same fire second or the same quarter hour.

- Set `timeout_secs` to the budget the action really needs, and remember that a longer timeout never fixes two runs overlapping.

- Describe quarter hour timing as approximate, because those runs are dispatched up to five minutes early to spread load.

## Make every run safe to repeat

- Build the refresh action to be single flight, so a run that finds a previous run still working or data fresher than its interval returns without writing.

- Write the payload, its source and its data timestamp together in one commit, so an interrupted run leaves either the whole new snapshot or the whole old one.

- Keep the last good snapshot on screen when a source fails, mark it with its age, and never blank the space because one fetch came back empty.

- Treat an already dispatched result as committed until you prove otherwise, because the action may have written its data before the interruption.

- Check the timestamp committed in the space and the record in `cron.runs` before any manual retry with `cron.run`, and retry only when the retry cannot duplicate a committed write.

- Leave automatic retry off for a refresh whose effects may already have committed, and rely on the next scheduled run plus the single flight guard instead.

## Verify the refresh is actually landing

- Check `cron.runs` and `cron.status` after you create or repair a refresh, and confirm the first runs succeeded instead of trusting the saved schedule.

- Open the space and confirm its displayed data timestamp advances across runs, because a successful run record alone does not prove the space shows new data.

- Require three consecutive successful runs with advancing timestamps before you call a new or repaired refresh healthy.

- Check the run history whenever the user reports stale data or you touch the space for another reason, because a `space_action` failure stays in run history and never reaches the chat on its own.

- Tell the user plainly when a refresh has been failing, what the space last showed, and what you changed, and keep routine successful runs silent.

## Repair a failing refresh

- Read the failure text in `cron.runs` first, and separate worker overload and overlap from an interruption that may have committed its write.

- Fix overlap before anything else by consolidating duplicate refreshes for the space, lengthening an interval the action cannot finish inside, and moving anchors off shared fire seconds.

- Lighten the action through `artifact.edit` when the interval cannot grow, by trimming sources per run, caching slow sources on their own slower clock, or moving the fast part into the space itself.

- Propose a cadence change to the user in the chat and wait for their yes when the cadence was theirs, and apply only the change they approved with `cron.update` on the same job id.

- Watch the repaired job on the same id through its next runs, and reopen the repair when a run fails for the same reason again instead of declaring the job fixed.

- Accept that a runtime replacement can still interrupt a run, and judge the design by whether the next run recovers cleanly on its own rather than by whether failures reach zero.

- Report a refresh as unrepaired when the runs keep failing after consolidation and staggering, and name the remaining blocker instead of recreating the job under a new id.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a heavy sync into a fast core snapshot on the short cadence and slow enrichment on a daily cadence, so the visible numbers stay fresh without dragging every source into every run.

- Use a hook or a supervised service instead of a one minute cron when the space needs near continuous collection, and keep the cron for the periodic summary the user actually reads.
