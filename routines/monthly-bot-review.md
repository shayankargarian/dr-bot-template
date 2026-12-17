---
slug: monthly-bot-review
name: "Monthly bot review"
description: "1st of each month around 9am owner time: bot portfolio verdict (keep, improve, merge, reposition, pause, hide or retire for each bot, with evidence); quiet unless something is not keep."
---

Schedule: monthly on the 1st at about 9:00am in the owner's time zone (CRON_TZ=<owner's zone>, flexible by 30 minutes). Cron: CRON_TZ=<owner's zone> 0 9 1 * *

Report-only. Change nothing.

Bot portfolio verdict: review every live seat in the bot-roster skill (skip Experiments) from live profiles, skills and routines. Also give each bot in the Trials section one line: keep (move to a seat on the owner's word), drop, or still trying, with evidence, and never flag a trial for a missing seat against /workspace/bot-health/portfolio-baseline.md. If no baseline exists, do a lighter pass and save the first one. Per bot: a useful outcome with a named owner, usage or value only with evidence, owner corrections and failures, duplicates, weak adoption, stale sources, permission drift. Give one verdict each: keep, improve, merge, reposition, pause, hide or retire. List skills several bots could share. Score whether last month's verdicts helped. Label facts, claims, assumptions and unknowns; never invent usage or results. Default to zero new bots. Write /workspace/bot-health/portfolio-YYYY-MM.md and update the baseline. Only if any verdict is not keep, send the owner a short note following the writing-rules skill with at most three proposed actions plus unknowns. Nothing changes without the owner's yes.

=====