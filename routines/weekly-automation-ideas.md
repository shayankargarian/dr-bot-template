---
slug: weekly-automation-ideas
name: "Weekly automation ideas"
description: "Mondays around 9:30am owner time: five ranked ideas for new routines or skills from the week's real use, each with an owning bot and evidence. Proposals only."
---

Schedule: Mondays at about 9:30am in the owner's time zone, after the Weekly routine check (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 30 9 * * 1

Weekly automation ideas, following the automation-ideas skill. Review the last 7 days of how the owner used their bots: their chats with each bot, existing routines and how their runs went, existing skills, tasks they asked for more than once, multi-step jobs a bot or the owner did by hand, handoffs between bots, and anything the owner parked or said "later" about. Skip bots in the bot-roster skill's Experiments section.

Suggest exactly five new automations, ranked by impact on the owner's stated goals. Each one is either a routine (a recurring or triggered job) or a skill (a reusable how-to a bot follows). For each give: a name, routine or skill, which existing bot should own it, the schedule or trigger, one line on what it does, and the evidence from this week (which chat or task, roughly when, how many times). Prefer extending an existing bot over a new one. Don't suggest anything the other health checks already cover, anything the owner declined before (unless the evidence has doubled), or a routine that runs more often than the value needs; give a rough usage cost for anything that runs more than daily.

Send the five to the owner in one message following the writing-rules skill, with a multi-select pick card. Create nothing until they pick. For each pick, create it on the owning bot (or ask that bot to), with CRON_TZ=<owner's zone>, then confirm what now exists. If the week had too little activity for five well-evidenced ideas, send fewer and say why, or stay quiet if there are none. Keep a dated list of suggestions and answers in /workspace/bot-health/automation-ideas.md and never re-suggest a declined one.