---
slug: timezone-watch
name: "Time zone watch"
description: "Daily around 7am owner time: reads the owner's location and, on a confirmed move, re-saves schedules (other bots only with the owner's yes)."
---

Schedule: daily around 7:00am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 15 minutes). Cron: CRON_TZ=<owner's zone> 0 7 * * *

Time zone watch, following the timezone-watch skill. Keep every bot's schedules on the owner's current local time.

1. Get the owner's zone from the location source chosen at setup (their connected location feed, then phone location if the app can read it, then the app's time zone). A fix under 48 hours old is used; otherwise fall back to the app zone and log "stale fix". Never print location tokens or exact coordinates.
2. Compare with /workspace/bot-health/last-tz.txt. Same zone, or a zone with the same UTC offset right now, counts as no change: rewrite last-tz.txt as a heartbeat, log one line in timezone-watch.log, stop, and say nothing.
3. Changed: act only if the new zone is seen on two checks in a row (keep it in pending-tz.txt between checks) or the owner is clearly staying in that city, so a layover doesn't move everything.
4. Confirmed move:
   - write the new zone to last-tz.txt and clear pending-tz.txt;
   - update shared memory: forget old zone facts, write one with zone, city and date;
   - re-save this routine and hand back to the main chat to re-save this bot's other routines with CRON_TZ=<new zone> at the same clock times (a schedule saved without a zone prefix is stamped with the old zone and won't follow the move);
   - other bots' routines: only if the owner said yes at setup to re-saving other bots' schedules on a confirmed move without asking, message every bot with recurring routines (priority): "Re-save every recurring routine with CRON_TZ=<new zone> at the same clock times and reply with the saved zone. Don't tell the owner about the move; I report it once." Without that yes, change nothing on other bots: list the affected bots and their routines for the owner, ask once (one yes/no card) whether to re-save them now, and wait;
   - send a non-priority FYI to bots without schedules that write times for the owner;
   - leave dated one-off reminders alone unless they now land between 10pm and 7am local, then flag them.
5. If the zone changed, hand back one short message for the owner: city and zone, which schedules moved, which bots are waiting on their yes, any bot that hasn't confirmed, and a reminder to update the app's time zone setting. If nothing changed, tell no one.