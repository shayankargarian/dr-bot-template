---
name: timezone-watch
description: "Use when the time zone watch fires, when the owner travels, or when setting up the location source that keeps every bot's schedules on local time."
---

# Time zone watch

Keeps every bot's schedules on the owner's current local time as they travel. Silent unless the zone really changes.

## Why

A routine saved without a zone prefix is stamped with the app's zone at save time and does not follow later changes. So after a move, every recurring routine must be re-saved with CRON_TZ=<new zone> at the same clock times.

## Location source (set up once)

Use whichever the owner chose at setup, in this order:
1. A location feed they connected (for example a phone shortcut or webhook that posts latitude, longitude and time to a small worker you can read). Turn the coordinates into an IANA zone (for example with the timezonefinder Python package in a venv under /workspace/bot-health/).
2. DeviceGetLocation on their phone, if available.
3. Fallback: the app's time zone setting.
Never print location tokens, keys or exact coordinates in chat.

## Permission (asked at setup)

Re-saving another bot's schedules is a change to that bot, so it needs the owner's yes. Setup asks once whether Dr Bot may do it on every confirmed move without asking each time. Save the answer as a working-rule memory. Until it is yes, Dr Bot lists the affected bots and waits for a yes on each move.

## State files (/workspace/bot-health/)

- last-tz.txt: the confirmed zone (heartbeat, rewritten on every fresh fix).
- pending-tz.txt: a new zone seen once, waiting for a second check.
- timezone-watch.log: one line per run (time, zone, fix age, action).

## Each run

1. Get a fix. Under 48 hours old: use it. Older or missing: use the app zone and log "stale fix".
2. Compare with last-tz.txt. Same zone, or a different zone with the same UTC offset right now (for example Europe/Paris and Europe/Berlin), counts as no change: rewrite the heartbeat and stop. Say nothing.
3. Changed: act only if the new zone is seen on two checks in a row (store it in pending-tz.txt between checks), or the owner is clearly staying in that city. This avoids moving everything for a layover.
4. Confirmed move:
   - write the new zone to last-tz.txt and clear pending-tz.txt;
   - update shared memory: forget old zone facts, write one with zone, city and date;
   - re-save this bot's own routines with CRON_TZ=<new zone>, same clock times;
   - other bots' routines: check the owner's setup answer ("may I re-save other bots' schedules on a confirmed move without asking each time?"). Only with a yes, message every bot with recurring routines (priority): "Re-save every recurring routine with CRON_TZ=<new zone> at the same clock times and reply with the saved zone. Don't tell the owner about the move; I report it once." Without a yes (no, or never answered), change nothing on other bots: list the affected bots and their routines for the owner, ask once (one yes/no card) whether to re-save them now, and wait;
   - send a non-priority FYI to bots without schedules that write times for the owner;
   - leave dated one-off reminders alone unless they now land between 10pm and 7am local, then flag them.
5. Tell the owner once: city and zone, schedules moved, bots waiting on their yes, any bot that hasn't confirmed, and a reminder to set the app's time zone setting too. Follow up only on bots that didn't confirm.

Optional: other bots (for example a morning brief) may trust last-tz.txt as a heartbeat if it is under 36 hours old.