---
slug: daily-chat-check
name: "Daily chat check"
description: "Daily around 8:45am owner time: reviews the bots' actual work from the last day (quality of what the owner reads, corrections, stuck or failed turns, bots out of lane, repeated manual jobs) and proposes ranked fixes, routines or skills; quiet when nothing is wrong."
---

Schedule: daily around 8:45am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 45 8 * * *

Daily fleet chat check, following the daily-chat-check skill. Every check only proposes: when the owner picks a fix, apply it (or ask the owning bot to), then confirm in one line what changed. The window is everything since the last successful run (about 24 hours), so the context is still fresh.

This scheduled run may not be able to read other bots' live chats. If so, don't report that as a failure. Split the work:

1. In this run, do the file-side scan. Note which bots' work folders changed in the window, and check anything the owner reads (new PDFs, docs and reports) against the writing-rules skill: em dashes, internal labels, missing links, wrong time zones. List the bots that look active, most active first. Skip bots in the bot-roster skill's Experiments section.
2. Hand off to the main chat with one clear request: "Read the live chats for these bots since <window start, owner's local time>." Include the active-bot list, any file-side issues, and what to look for: owner corrections or frustration, stuck or failed turns, failed routine runs, bots working outside their one job or overlapping another bot, writing-rule misses in anything the owner saw, repeated manual tasks worth a skill or routine, and any bot paying, turning purchase auto-approve on or editing the owner's payment rules when it isn't the bot the owner named for payments. Also, in the main chat, follow steps 6 to 9 of the daily-chat-check skill: compare each bot's live description with standing orders the owner gave it later (flag only where the description still says the opposite), note routines that fired and whether the owner used the output (no sign is unknown, not ignored), note what the owner changed in drafts when both versions are visible, and find asks a bot put to the owner that they never answered (step 9: only the owner's own words count; pass new items to the chief of staff's backlog; include trials). In the main chat, read each listed bot's chat with the transcript tools, plus your own, skipping subagent transcripts.
3. Freshness rules before anything reaches the owner:
   - Read each bot's chat right up to now, not just to the window end, plus the owning bot's status files for the issue.
   - Drop any issue the owning bot is already fixing or already has a question out to the owner about. Flag it only if it has stalled with no progress for 24 hours, and say so.
   - For a finding about another bot's live work, ask that bot for its current status first (one agent message) and propose a fix only if the gap is confirmed.
   - Stamp each finding "as of <owner's local time>" and name the evidence (file or chat moment).
   - Pick cards are dismissed when the owner moves on. At the start of each run, recheck yesterday's unanswered findings and withdraw any now resolved, in one line.
4. Log each owner correction as one dated line in the tally (step 4 of the skill). On the third break of a written rule, propose what could enforce it, not a louder rule.
5. If confirmed friction remains, tell the owner in this chat following the writing-rules skill: what happened, which bot and roughly when, then at most three ranked fixes with a pick card. If nothing remains, tell no one. Change nothing until the owner picks. Log each run as a journal memory.