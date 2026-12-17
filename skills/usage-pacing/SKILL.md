---
name: usage-pacing
description: "Use when the midweek usage pacing routine fires, or when the owner asks whether their plan usage will last until it resets. Pings only when ahead of pace, with cuts to pick."
---

# Usage pacing

Checks whether the owner's plan usage will last until it resets, and suggests cuts only when it won't. Quiet otherwise.

## Method

1. Read plan usage with CheckSubscriptionUsage: share used, when it resets, and the breakdown by bot and by routine.
2. Work out the pace: share used versus share of the period gone. On or under pace: tell no one, log one line in /workspace/bot-health/usage-pacing.log, stop.
3. Ahead of pace enough to run out before the reset: message the owner once, following the writing-rules skill, with:
   - share used and when it resets (owner's local time with a label);
   - the top three bots or routines by share;
   - at most three ranked cuts, each with the saving it would give (for example "run the inbox check every 2 hours instead of every 30 minutes", "pause a rarely used watch until the reset");
   - a pick card.
4. Don't send the same warning twice in one period unless the pace got worse.

## Rules

- Change no routine until the owner picks. Then apply only what they picked, on the owning bot (or ask that bot to), and confirm the new schedule in one line.
- Never upgrade the plan, buy anything or switch on paid extras.
- Never invent usage numbers. If the usage tool fails, say so once and stop.