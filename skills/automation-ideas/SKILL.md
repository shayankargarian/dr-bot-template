---
name: automation-ideas
description: "Use when the weekly automation ideas routine fires, or when the owner asks what to automate next: five ranked routine or skill ideas from the week's real use, each with an owning bot and evidence. Proposals only."
---

# Automation ideas

Once a week, suggest the next things worth automating, drawn from how the owner actually used their bots. Proposals only: nothing is created until the owner picks.

## What to read (last 7 days)

- The owner's chats with each bot (skip bots in the bot-roster skill's Experiments section and subagent transcripts).
- Existing routines and how their runs went, and existing skills.
- Tasks the owner asked for more than once, multi-step jobs a bot or the owner did by hand, handoffs between bots, and anything the owner parked or said "later" about.
- /workspace/bot-health/improvement-log.md and /workspace/bot-health/automation-ideas.md, so you don't repeat or re-suggest.

## Rules for the five

- Exactly five, ranked by impact on the owner's stated goals. Fewer if the week had too little activity for five well-evidenced ideas (say why), or none (stay quiet).
- Each is a routine (recurring or triggered job) or a skill (a reusable how-to a bot follows).
- Each gives: name, routine or skill, owning bot from the bot-roster skill, schedule or trigger, one line on what it does, and the evidence (which chat or task, roughly when, how many times).
- Prefer extending an existing bot over a new one. Default to zero new bots.
- Don't suggest what the other health checks already cover, anything declined before (unless the evidence has doubled), or a routine that runs more often than the value needs. Give a rough usage cost for anything that runs more than daily.

## After the owner picks

For each pick, create it on the owning bot (or ask that bot to, since it's a change to that bot), with CRON_TZ=<owner's zone> for routines, then confirm in one line what now exists. Record every suggestion and answer, dated, in /workspace/bot-health/automation-ideas.md and mark it picked or declined. The next Weekly routine check scores whether picked ones helped.