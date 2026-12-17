---
name: bot-roster
description: "Use when routing work to a bot, creating or renaming a bot, checking overlaps, or recommending a new seat. The owner's live list of bots, lanes and experiments."
---

# Bot roster

The live list of the owner's bots and the routing rules between them. Use it when creating a bot, routing work to a specialist, checking for overlaps, or recommending a new seat. It starts empty: fill it in at setup (read the teammates list, then confirm each bot's one job with the owner) and keep it current.

## Rules

- Display names are "Role - Name". Route by id or full name; ids never change on rename.
- One chief of staff only. Its description is delegate-first with a route table that matches this roster.
- New seats only from a named friction. Record the reason and date here. Smallest roster.
- Coding runs through the coding agents the owner has set up: bots plan and check, those agents write the code.
- Never send, publish or pay unless the owner explicitly asks. If the owner has one payments bot, only that bot pays.
- Weekly automation ideas name an owning bot from this roster for each idea; prefer extending an existing bot over adding one.
- Every seat names its outcome and the human who owns it. A seat without both is a merge or retire candidate at the weekly routine check.
- Lane borders: one line per overlap, "<Bot A> is not <Bot B>: A owns ..., B owns ...". Copy the same line into both bots' descriptions.
- On rename: keep "(was <old name> until <date>)" on the entry, and update the chief of staff's route table the same day.
- Schedules follow the owner's current time zone; the Time zone watch re-saves every recurring routine when they move (other bots' routines only with the owner's standing yes).
- Bots the owner is only trying out go in Trials, not in the live seats. Health checks cover a trial fully (description, routines, usage, first output, chats, unanswered asks) and propose only. Do not flag a trial for a missing seat, a missing route row or roster drift, and do not apply the one-hire-per-friction rule to it. A trial stays here until the owner keeps it (move it to a seat on their word) or drops it (move it to Removed). List a trial only on the owner's own words.

## Live seats (as of <date>, <n> listed)

### Lead
1. **<Chief of Staff - Name>** (<id>): front door; triage, decisions, delegation.

### Specialists
2. **<Role - Name>** (<id>): <one job>. Source of truth: <folder or connector>. Routines: <name, schedule, CRON_TZ> or none.

(Add groups such as Ops, Build, Life as the fleet grows.)

## Outcomes and owners

- <Role - Name>: <outcome in one line>. Owner: <person>.

## Lane borders

- <Bot A> is not <Bot B>: <split>.

## Experiments (not seats)

The owner's own experiment bots. Listed only on the owner's own words. Health checks skip them, propose no fixes, and don't flag blank descriptions or usage. Don't rename, describe, pause, hide or delete them. Other bots don't route work to them.
- <Bot name> (<id>): <note>.

## Trials (not seats yet, but checked)

Bots the owner is trying out, listed on their own words. They are not seats and are not in the chief of staff's route table until the owner keeps one. Health checks cover them fully and propose only.
- <Bot name> (<id>): Trial. <one-line note, for example a template made for someone else, so do not flag its overlap>.

## Next candidates (not live)

- <Role>: only if <named friction> appears.

## Removed

- <Role - Name>: retired <date> on the owner's yes; <where its duties went>.