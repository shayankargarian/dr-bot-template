---
slug: weekly-routine-check
name: "Weekly routine check"
description: "Mondays around 8:50am owner time: full fleet check of descriptions, routines, token waste and roster, with a baseline."
---

Schedule: Mondays around 8:50am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 50 8 * * 1

Weekly full fleet health check, following the weekly-routine-check skill and the bot-design rubric. If a script from the health-check-scripts skill is missing, write and test it first. Use the newest report in /workspace/bot-health/ and /workspace/bot-health/baseline.md as the baseline and format.

Check every live bot in the current teammates list (skip bots in the bot-roster skill's Experiments section; include bots in its Trials section in full):
1. Its description against the rubric: one job, anti-jobs, lane borders, source-of-truth paths that exist, reporting line, quiet when idle, writing rules, no stale facts or old names.
2. Overlaps and gaps between seats, and any seat without a named outcome and owner.
3. Whether the bot-roster skill and the chief of staff's route table list every bot with the correct id.
4. Every bot's routines, read live (ask each bot with routines for its list in one non-priority message, and mark rows "unverified this run" if it hasn't replied by report time) rather than from stale local copies. Check for failures, dead or stale prompts, wrong time zones, duplicates and token waste. Rank by share of usage and flag high-frequency routines.
5. The week's friction from the daily chat checks.
6. Official guide watch: before ranking, run `python3 /workspace/bot-health/guide-watch/check_guides.py` and follow the Official guide watch section of the weekly-routine-check skill. Exit 0: say nothing about guides or the changelog. Exit 10: read only the new or changed guides in full, and the changelog diff or newest releases, then rate each practice; only real improvements go in this report and they count toward the three fixes. Exit 20: one line saying which source it couldn't see, and never read a source the script could not fetch. Never run `--baseline` here.
7. Output files: set the routine register's Enabled? column from the live list, then run the output-freshness script as the weekly-routine-check skill says (flag 4, "ran but output stale"). Also check routine flags 8 to 12 (missing skill or helper, mechanical quiet runs, stacked history, overnight approval, description or skill growth) and, only if the owner turned on the shared work log, seat flag 17 (work log versus board).
8. Scorecard: run the scorecard script, then update the Scorecard Page as the skill says. Mention it in one line with the link only when a number got worse, a rule is on its third break, or it is the first week.

Write the full report to /workspace/bot-health/fleet-health-YYYY-MM-DD.md and update baseline.md, scoring last week's recommendations and any fixes the owner picked (helped, no change, worse, not acted on, unknown). Then report to the owner in this chat following the writing-rules skill: a one-line verdict, at most three fixes ranked by impact (bot, problem, fix, who applies it), and a multi-select pick card. Stay quiet if nothing changed since last week and no fix is waiting. Never edit another bot's description or routines until the owner says yes.