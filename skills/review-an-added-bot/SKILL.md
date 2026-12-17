---
name: review-an-added-bot
description: "Use when the owner adds or names a bot (or template) to review and asks what's in it, whether to keep it, or what to take from it, before giving any analysis or recommending any change."
---

# Review an added bot

Goal: a review the owner can trust because every word of the bot was read, counted and tested, and nothing was concluded from what couldn't be seen. Read only. Never change our system, the reviewed bot, or its routines until the owner says go. Never delete the reviewed bot.

## Hard rules

- No analysis, verdict or "it has nothing" until steps 1 to 4 are done and the counts match.
- A bot's own skills are saved to that bot. Other bots, and the box files, can't see them. Absence from your search is not absence from the bot.
- A bot's helpers (executors, background workers, routine runs) may not see its bot-scoped skills. The bot must load each skill by name in its own main turn. Treat "not found" from a helper as unverified, and say so.
- Never trust a claim you can check, including the reviewed bot's own claims about where its things live. Check it, and correct it if wrong.
- If something can't be read, say exactly what is missing and ask the owner for the text or screenshots. Do not fill the gap with a guess.

## 1. Inventory what should be there

Before asking the bot anything, write down what the owner can see, so you have something to count against:
- the marketplace listing or template preview: instructions, every skill name, routines, integrations, author, date
- the bot's profile Knowledge tab skill list (ask the owner for a screenshot if you can't see it)
- any template setup recipe or import notes
- the agent folder on the box, if any: profile.json, routines (automations), files

## 2. Ask the bot for everything, verbatim

Message the bot with priority. Ask it to paste back, word for word, no summaries or trimming, one item per message, numbered with a total ("3/8"):
1. name, title and full description or instructions
2. every skill: load each one by name with its Skill tool and paste the full returned body, plus its stored description (the Skill tool drops the description, so also take it from the Knowledge tab or listing)
3. every routine: name, schedule or trigger with zone, enabled or paused, where it reports, full prompt
4. its memory, knowledge and uploaded files
5. plugins and connectors it relies on, and what it uses each for in its design
6. anything else it was given that shapes how it works
Say: read only, change nothing.

## 3. Save and verify the dump

- Save every piece verbatim to one file in your own folder (for example /workspace/bot-health/reviews/<bot-name>/), with source and time.
- Count skills, routines and integrations against step 1. Every listed skill needs a full body. Missing, partial or summarised items go back to the bot by name. If it can't produce one, ask the owner for screenshots.
- Check its claims (paths, counts, "none", "shared") against what you can see. Note any you corrected.
- List every skill, script and path the description, routines and other skills call by name. Each must load or exist. A routine, enabled or paused, that calls a missing one is a broken install: report it first.
- If the owner sent screenshots, compare them line by line with the dump and note any differences.

## 4. Read everything, word for word

Read every line of every skill, routine prompt, the instructions, the listing and its files. Then read what it has produced, if anything: chats, reports, proposals, logs. Work out how the pieces fit together (which skill calls which, what each plugin is for here). A plugin built for one kind of work can be used for something else, such as its way of planning, proving and running on its own. Write a short map of the bot's design in your own words before comparing.

## 5. Compare line by line

For every skill and routine, find our closest equivalent and read it in full too. Make one row per line or idea that differs: their text (quoted), our text (quoted, or "nothing"), what would change in practice, and a verdict:
- real improvement: fixes a failure we have actually had (cite it)
- good to have: sensible, no failure seen yet
- skip, covered: name our check and show it catches the same failure (nearby is not covered)
- don't import: clashes with a named standing rule of the owner's
Include candidates that appear only in its output. Don't skip a narrow useful check because the bot's broader method is wrong.

## 6. Two verdicts, kept apart

1. Keep this bot? (overlap with existing seats, routines that would double-run ours)
2. What to take from it? "Don't keep" never means "nothing to take".

## 7. Red-team before sending

- Did I read every item, and do my counts in the message match the listing?
- Is every "covered" proven, every "real" backed by a real failure?
- Did I judge any plugin or skill by its name rather than its use here?
- Does any recommendation clash with a standing rule?
- What would the owner find if they opened the bot themselves that I haven't mentioned?

## 8. Report to the owner

Lead with what you read ("8 skills, 2 routines, instructions, listing, all verbatim; corrected one wrong claim"). Then the keep verdict, then real improvements with exact draft wording and where each goes, then good to have, then don't import with the rule each clashes with. Link the full comparison file. Wait for the owner's pick before changing anything. If a later look changes a verdict, say plainly the first pass was wrong and why, then hold one position.