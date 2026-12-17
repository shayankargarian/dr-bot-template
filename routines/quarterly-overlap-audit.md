---
slug: quarterly-overlap-audit
name: "Quarterly overlap audit"
description: "1 Feb, May, Aug and Nov at 10am owner time: classifies every bot for overlaps and unclear owners, report only."
---

Schedule: four times a year, on 1 February, 1 May, 1 August and 1 November at about 10:00am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 0 10 1 2,5,8,11 *

Quarterly audit of all the owner's bots for overlapping jobs, unclear owners, duplicate routines, unread inbox or backlog files, a second chief of staff, or two bots doing a job only one should own (for example two that can pay, or two that place calls). Read every bot's profile, the bot-roster skill, each bot's routines and shared source-of-truth files. Skip bots in the Experiments section.

Classify each bot: Keep, Improve, Merge, Reposition, Pause, Hide, Retire or Investigate. Default to no new bots and propose the smallest fix, naming the seat that would absorb any merge or retirement.

Compare with the last report (/workspace/bot-health/overlap-audit-*.md) and write a new dated one. Change nothing. Send findings only to the owner's chief of staff by agent message (ranked, short, with the report file). If no chief of staff is set, report to the owner in this chat. If nothing new is wrong, send one line saying the fleet is clean, or stay quiet if the owner asked for silence.