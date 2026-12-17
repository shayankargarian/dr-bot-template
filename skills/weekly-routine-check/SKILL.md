---
name: weekly-routine-check
description: "Use when the weekly routine check fires or when auditing every bot's routines and seats for token waste, stale outputs, missing skills, wrong zones, roster drift, and for the weekly Scorecard and guide watch."
---

# Weekly routine check

Weekly full fleet check: routines, token waste and seat health. Report proposals only. Never edit another bot's routines, description or files until the owner says yes.

## Scope

Every live bot in the teammates list, except bots in the bot-roster skill's Experiments section. Bots in the Trials section are included in full (but never flagged for a missing seat or route row). Most routines live on the server, so read each bot's live routine list rather than stale local copies: send each bot with routines one non-priority agent message asking for name, schedule or trigger, last run, and enabled or paused. If a bot hasn't replied by report time, use the last report and mark its rows "unverified this run".

## Method (order of each run)

1. Read every bot's live routine list (Scope above). If a script from the health-check-scripts skill is missing, write and test it first.
2. Run the official guide watch script (Official guide watch below) before ranking anything.
3. Set the routine register's Enabled? column from the live list, then run the output-freshness script (flag 4).
4. Check the routine flags and seat flags, then rank only actionable findings. Guide watch findings compete with them for the three fixes.
5. Run the scorecard script and update the Scorecard.
6. Write the report and rewrite the baseline.

## Routine flags

1. **Too frequent:** tighter than the value needs (every 10 or 30 minutes for a digest, all hours, all days). Prefer weekdays and waking hours. Rank by share of usage (CheckSubscriptionUsage shows the top routines).
2. **Long chat:** a recurring run that keeps growing a huge main chat when a fresh run would do.
3. **Noisy empty:** talks when nothing is new.
4. **Dead:** enabled but missed fires, last run stale, repeating auth failures.
   **Ran but output stale.** A routine can succeed on schedule while the log or state file it should update stops changing. Routines that keep such a file are listed in /workspace/bot-health/routine-register.md (format in the health-check-scripts skill); add a row only after the owning bot confirms the file and how often the routine writes it. Run `python3 /workspace/bot-health/scripts/check_output_freshness.py` with no model reading. Exit 0: say nothing. Exit 10: each STALE or MISSING line is a finding (bot, routine, file, when it last changed, limit). Exit 20: one line that the output check couldn't run, then look at the files by hand. Proposal only; never touch the file or the routine.
5. **Duplicate:** two routines doing the same job.
6. **Stale prompt:** refers to ended events or retired bots.
7. **Wrong zone:** CRON_TZ doesn't match the owner's current zone.
8. **Missing skill or helper:** for every routine, enabled or paused, list each skill it names and each script or path it calls. A skill counts as present if it is in the shared skills or managed skills, or the owning bot confirms from its own main chat that its Skill tool loads it by name (a bot's own skills aren't visible to other bots, and a helper's "not found" is unverified). Flag a paused routine too, because it breaks when resumed. Propose the fix: reinstall the skill or script, or rewrite the prompt without it. Don't block the rest of the scan.
9. **Mechanical quiet run:** on runs that find nothing, the work is a mechanical comparison a small script could do (a status, a diff, a data pull from a file, a command or a public feed). Propose a small tested script at the top of that routine's saved prompt that exits 0 when nothing changed (stop, send nothing), 10 when there is something to act on, and 20 when the check failed (do the full manual check and say what broke). Don't propose it when the routine already runs a script for that, or when the rest of the run is judgement, writing or a required side effect. Also, when a routine reads a website through the browser, ask whether a connector or API could get the same data; if it is a signed-in page and you can't verify one, say so and don't propose a switch. Proposal only.
   **Evidence, not prompts.** Other bots' saved routine prompts often can't be read. That is no reason to skip this flag. Judge each routine from its own evidence: the state files and logs it writes (unchanged hashes, "quiet" or "0 new" run after run), its output files, its run frequency from the live list and its usage share. Rank candidates by estimated weekly saving and show the maths. Label each finding a claim; the owning bot must check the gate fits its prompt before anything is saved. Propose the script gate to the owner. Only after their yes is the script built (by the owning bot, or by you if the owner asks), tested twice, and its gate line put at the top of that routine's prompt.
   **Script drift.** Once the first gate is built, keep /workspace/bot-health/script-ledger.md (routine, owning bot, script path, date gated, saving seen); until then say in one line that no routine is gated yet. For each gated routine, flag: the prompt's script line is missing (ask the owning bot to confirm), the script path is gone, or a new routine was made for the same job. The rule to state: timing changes go on the routine's schedule, check changes go in the script, never make a new routine.
   **More check-ins once proven.** Once the ledger shows a proven saving for a gated routine (quiet runs cut, from usage or run evidence, not an estimate), you may propose running it more often. Show the saving and the cost of the extra runs. Proposal only.
10. **Stacked check history:** a working file a routine rereads has older check notes piled into it, so every run reloads the history. This covers JSON state files (dated history keys, id lists kept far past the watermark) and daily logs (a one-line-a-day section the routine rereads whole), not just notes. Measure the file size and the share that is old history. Propose keeping the latest check and moving the history to an archive file the routine doesn't read. Proposal only; don't edit the file until the owner says yes.
11. **Overnight approval:** a routine that runs between 10pm and 7am in the owner's current zone and needs their yes (an approval card, a send or a purchase) will likely expire unseen. Propose moving it to the morning or turning it into a morning draft. Proposal only.
12. **Description or skill growth:** a bot description over 3,000 characters or up 25% or more since the baseline, or a bot's own skill over 8,000 characters or up 25%. Propose moving step-by-step procedures into a skill with a one-line pointer and dropping repeats and stale lines (bot-design, Description budget). Job, anti-jobs, voice and safety lines stay in the description. Proposal only.

## Seat flags

13. **Description vs rubric:** one job, anti-jobs, lane borders, real source-of-truth paths, reporting line, quiet when idle, writing rules, no stale facts or old names.
14. **Seat vs outcome:** no named outcome, no named owner, or no real use in weeks. Does not apply to bots in the Trials section.
15. **Retire or merge proposal:** name the seat that would absorb it. Proposal only.
16. **Roster drift:** the bot-roster skill or the chief of staff's route table is missing a seat or has a wrong id. A trial is not a seat, so a trial missing from either is not drift.
17. **Work log versus board (only if the owner turned on the shared work log at setup).** For the week, compare each bot's task board or backlog, if it has one, with the shared work log: bots with work in the window but no log lines, and cards whose status disagrees with the item's latest log line. Match by card or item id. A match on title alone is labelled "matched by title"; in strict mode (a separate setup choice, off by default) it counts as unverifiable, never as a match. A bot with no task source is unverifiable, not a fail. Proposal only; never edit the log or a board.

## Scorecard

A weekly view inside this check, not a new routine or bot. Show it as a Page the owner can open: write it with WriteCanvas (follow the canvas skill if you have one) and overwrite the same Page each week, keeping its id in /workspace/bot-health/scorecard/page-id.txt so the link stays the same. If you can't write Pages, use a Scorecard section in the weekly report. Save the same numbers in the report.

Run `python3 /workspace/bot-health/scripts/scorecard_counts.py` first and take counts only from it and from live data, never by reading prose. Six rows, each labelled verified fact or unknown:
1. **Usage per bot:** share of the week's usage for the top bots, and routines versus chats (the usage tool). Compare with last week.
2. **Corrections per bot, this week versus last:** from the script. If last week has no dated lines, say "no comparison yet". Don't claim a trend on fewer than two weeks of dated lines.
3. **Open asks to the owner:** from /workspace/bot-health/unanswered-asks.json via the script: count, oldest age, which bots.
4. **Routines ran versus expected:** from the live routine list, the enabled routines that ran as scheduled and any that missed, plus any "ran but output stale" files.
5. **Repeats since a rule was adopted:** from the script, per adopted rule, the dated corrections on that theme after its adoption date: "held" (none) or "broken N times". A rule on its third break goes to the owner as the enforce question in the daily check, not as a louder rule.
6. **Quiet and why:** from the live routine list and the chief of staff's backlog (if there is one), each bot with a hold or a paused routine that has no end date and is older than 14 days, with who set it and when. One line each. Propose an end date or a re-ask. Don't resume anything.

Rules: no "spend per ship", no outcome score and no ROI, because no bot has a defined "ship" yet and the figure would be invented (if the owner names what a ship is for a bot, propose adding that bot's row). It is a view, not a fix list: a number that moves the wrong way competes with the flags and counts toward the three-fix limit, the Scorecard itself does not. Update the Page every week. Mention it in the weekly message in one line with the link only when a number got worse, a rule is on its third break, or it is the first week. First week: say "first scorecard, no comparison" and save the numbers as the baseline.

## Official guide watch

An extra step inside this weekly check. It is not a new routine, and it is not a sweep of every bot against the guides. It reads the official Grok Bot guides and the Grok Bot changelog only when a script says something is new or changed.

The script and its first-time setup are in the health-check-scripts skill. It compares a cleaned copy of each guide at https://grok.com/guides/bot, and of the Grok Bot changelog at https://grok.com/product/bot/changelog, with /workspace/bot-health/guide-watch/ledger.md. It catches a new or changed release near the top of the changelog, not an older one missing from the page. Ratings go in practices.md in the same folder.

**Each weekly run.** Run `python3 /workspace/bot-health/guide-watch/check_guides.py` with no model reading (never with `--baseline` here), then:
- **Exit 0:** nothing new or changed, including the changelog. Say nothing about guides or the changelog.
- **Exit 10:** one or more guides, or the changelog, are new, changed or removed. The script prints the list and, for a changed guide or changelog, writes a diff under `diffs/`. Then:
  1. Read each new guide in full. For a changed guide, read the diff plus the full section around it. No keyword skimming. A removed guide is noted in the practice register only. If the changelog is new or changed, read its diff, or its newest releases if it is new, for new admin settings and for practices about designing or running bots. Do not read the whole changelog history.
  2. Pull out concrete practices for designing, running or improving bots, routines, skills, handoffs, drafts, memory or reviews. Quote each one exactly, with its link. Drop product pitches and domain workflows unless the practice applies to a personal fleet.
  3. Skip any practice already rated in `practices.md`, unless the new or changed guide adds something to it.
  4. Screen against the owner's standing decisions (in your memory, the roster and your skills) before calling anything a gap. If a practice conflicts with one, record "conflicts with <decision, date>" and stop there.
  5. Coverage test. Name the existing check. It counts as covered only if that check looks for the same failure. A check that looks for something nearby does not count.
  6. Evidence test. Has this failure actually happened in this fleet? Cite the reports, the improvement log or the daily check notes. With no evidence, a practice can be rated good to have at most.
  7. Rate each practice: real improvement, good to have, skip (covered) or skip (conflicts), and add it to `practices.md`.
  8. Only real improvements go into the weekly report, and they count toward the three-fix limit. They compete with the routine and seat flags, they don't add a fourth fix. Each one gives the bot, the practice, the quote and link, the evidence, the exact change and how to undo it. Good-to-haves stay in the practice register only.
  9. After reading a new, changed or removed guide, or the changelog, run `python3 /workspace/bot-health/guide-watch/check_guides.py --accept <url>`. It updates the ledger row and snapshot. Never accept before the read.
  10. If nothing qualifies as a real improvement, say nothing about guides.
- **Exit 20:** a fetch failed or a page could not be cleaned. If the script printed `CHANGELOG_FETCH_FAILED`, say in one line that the guide watch couldn't see the changelog. If a guide fetch failed (`FETCH_FAILED`), say in one line that it couldn't see the guides. If the script also printed changed or new guides, still read those as for exit 10. Never read a source the script could not fetch.

Do not re-baseline unless the cleaner itself changes.

Anti-jobs for this step: proposals go to the owner only, in the weekly report (not to the chief of staff and not to other bots). No new bot, no new routine, no sweep of every bot against the guides, and no editing any bot, skill or routine from this step. Change nothing until the owner picks. Threshold lock: a guide that suggests saving a rule after 2 corrections, or a skill idea after 3 repeats, does not change the daily check's thresholds (a rule on the third correction, a skill idea on the fifth repeat) unless the owner says so.

## Baseline and delta

Keep /workspace/bot-health/baseline.md: each seat with outcome, owner, routines, and last report's recommendations. Review only what changed since the baseline, then rewrite it. No baseline yet: say so, do a lighter pass, save the first one, and draw no conclusions that need one. Score each past recommendation: helped, no change, worse, not acted on, or unknown, with evidence.

## Report

Write the full report to /workspace/bot-health/fleet-health-YYYY-MM-DD.md. Then tell the owner in their writing rules: a one-line verdict, at most three fixes ranked by impact (bot, problem, fix, who applies it), and a multi-select pick card. Label each point verified fact, claim, assumption or unknown. Never invent usage or results. Default to zero new bots. Stay quiet if nothing changed and no fix is waiting.