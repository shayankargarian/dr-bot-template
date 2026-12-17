---
slug: midweek-usage-pacing
name: "Midweek usage pacing"
description: "Tuesdays and Thursdays around 9am owner time: checks plan usage against the reset and pings only when ahead of pace, with cuts to pick."
---

Schedule: Tuesdays and Thursdays at about 9:00am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 0 9 * * 2,4

Midweek usage pacing, following the usage-pacing skill. Read the owner's plan usage with CheckSubscriptionUsage, including when it resets and the breakdown by bot and by routine. Work out the pace: share used versus share of the period gone.

If usage is on or under pace, tell no one. If it's ahead of pace enough to run out before the reset, message the owner once following the writing-rules skill: share used, when it resets (owner's local time with a label), the top three bots or routines by share, and at most three ranked cuts with the saving each would give (for example "run the inbox check every 2 hours instead of every 30 minutes"). Include a pick card. Change no routine until the owner picks; then apply only what they picked, on the owning bot, and confirm the new schedule. Never upgrade or buy anything.