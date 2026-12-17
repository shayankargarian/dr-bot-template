---
name: health-check-scripts
description: "Use on the first weekly routine check, before a description edit that moves lines into skills, or when a health-check script is missing: the four check scripts to write into your folder, their formats and tests."
---

# Health-check scripts

Four small scripts the health checks run, so counts and comparisons come from code, not from reading prose. A template can only carry text, so on a fresh account you write them yourself from the blocks below.

## First run (once, and again whenever one goes missing)

1. Write each block below exactly as shown to the path in its heading, then `chmod +x` it. They live in your own folder, /workspace/bot-health/, never in another bot's folder.
2. The guide watch needs BeautifulSoup: if `python3 -c "import bs4"` fails, run `pip install beautifulsoup4`. The other three use only the Python 3 standard library.
3. Test each one before relying on it:
   - `check_description_moves.py` with no argument prints its usage and exits 20. Then make a tiny staging folder (current.txt with two sentences, proposed.txt with one of them, skills/x/SKILL.md with the other) and check it prints RESULT: PASS.
   - `check_output_freshness.py` with no register prints CHECK_FAILED and exits 20. Write the register (format below) and run it again.
   - `scorecard_counts.py` exits 20 until the improvement log exists; after the first daily chat check it prints counts.
   - Guide watch: do its first-time setup below.
4. Say in one line which scripts are saved and tested. If one fails, say which and why. Never guess its output.

If a weekly run finds a script missing or changed, rewrite it from here, test it, and note it in the report. Never edit a script to make a finding go away.

## Exit codes (all four)

0: nothing to act on, say nothing. 10: findings, listed one per line. 20: the check couldn't run; say so in one line and do that part by hand.

## Routine register (for the freshness script)

/workspace/bot-health/routine-register.md holds one table: `| Bot | Routines | Enabled? | Output file, max age |`. In the last cell put the file, `<=` and a limit in hours (h) or days (d), optionally `(routine: name)`, for example `/workspace/ops/sweep.log <=36h (routine: Daily sweep)`; separate several with `;`. Before each run, set Enabled? from the live routine list: enabled, paused, or failed (its last run failed). The script skips paused and failed rows.

## Guide watch first-time setup

1. Only when /workspace/bot-health/guide-watch/ledger.md doesn't exist, run `python3 /workspace/bot-health/guide-watch/check_guides.py --baseline`. It prints `BASELINE <n> guides` and writes the ledger (one row per guide, plus the changelog) and snapshots. The script refuses `--baseline` once a ledger exists, because that would hide real changes.
2. Run it again with no flag. It should print `UNCHANGED <n> guides` and exit 0.
3. The baseline marks every guide as read today, so read each guide in full once before the first weekly report and rate its practices (weekly-routine-check, Official guide watch).
4. Practice register, /workspace/bot-health/guide-watch/practices.md: `| # | Practice (exact quote, with link) | Already covered? By what (same failure?) | Rating |`. Ratings: real improvement, good to have, skip (covered), skip (conflicts).

## /workspace/bot-health/scripts/check_description_moves.py

```python
#!/usr/bin/env python3
"""Moves check for a description edit that moves lines into skills.
Usage: check_description_moves.py <staging folder>
The folder holds current.txt, proposed.txt, skills/<name>/SKILL.md (the staged skills) and an
optional cuts.txt (sentences dropped on purpose, each with where it already lives).
Every sentence of current.txt must be in proposed.txt, a staged skill or cuts.txt. A protected
sentence (anti-job, safety, stop, approval) that stays must appear exactly once.
Exit 0 PASS, 10 FAIL (problems listed), 20 could not run."""
import glob, os, re, sys
KW = re.compile(r"\b(never|not|no|don't|do not|stop|without|only|yes|approv\w*|pay|send|publish|private|secret)\b", re.I)
LEFTOVERS = ("PLACEHOLDER", "$" "{", "{{")
def norm(s): return re.sub(r"\s+", " ", s).strip()
def sentences(text):
    out = []
    for line in text.splitlines():
        line = re.sub(r"^(- |\d+\. )", "", line.strip())
        out += [s.strip() for s in re.split(r"(?<=[.;:!?)])\s+(?=[A-Z(])", line) if len(s.strip()) > 3]
    return out
def main():
    if len(sys.argv) != 2: print(__doc__); return 20
    d = sys.argv[1]
    try:
        cur = open(os.path.join(d, "current.txt"), encoding="utf-8").read()
        prop = norm(open(os.path.join(d, "proposed.txt"), encoding="utf-8").read())
    except OSError as e: print("CHECK_FAILED:", e); return 20
    skills = norm(" ".join(open(f, encoding="utf-8").read() for f in glob.glob(os.path.join(d, "skills", "*", "SKILL.md"))))
    cp = os.path.join(d, "cuts.txt")
    cuts = norm(open(cp, encoding="utf-8").read()) if os.path.exists(cp) else ""
    bad = []
    for s in sentences(cur):
        n = norm(s)
        if n not in prop and n not in skills and n not in cuts: bad.append("MISSING: " + s)
        elif KW.search(s) and n in prop and prop.count(n) != 1: bad.append("PROTECTED COUNT %d: %s" % (prop.count(n), s))
    bad += ["PLACEHOLDER LEFT: " + t for t in LEFTOVERS if t in prop]
    print("chars before %d, after %d" % (len(norm(cur)), len(prop)))
    for b in bad: print(b)
    print("RESULT: " + ("FAIL" if bad else "PASS"))
    return 10 if bad else 0
sys.exit(main())
```

## /workspace/bot-health/scripts/check_output_freshness.py

```python
#!/usr/bin/env python3
"""Ran-but-stale gate for the weekly routine check.
Usage: check_output_freshness.py [register]   (default /workspace/bot-health/routine-register.md)
The register is a Markdown table: Bot | Routines | Enabled? | Output file, max age. Specs in the last cell:
  /abs/path/file.log <=36h (routine: Daily sweep) ; /abs/other.md <=3d
Set Enabled? from this run's live routine list first. Rows starting paused, failed or - are skipped
(the dead flag covers them). Exit 0 all fresh, 10 stale or missing (listed), 20 could not check."""
import os, re, sys, time
SPEC = re.compile(r"(/[^\s;|()]+)\s*<=\s*(\d+)\s*([hd])\b(?:\s*\(routine:\s*([^)]+)\))?", re.I)
COL = "output file, max age"
def main():
    reg = sys.argv[1] if len(sys.argv) > 1 else "/workspace/bot-health/routine-register.md"
    if not os.path.exists(reg): print("CHECK_FAILED: no register at " + reg); return 20
    head, stale, checked = None, [], 0
    for line in open(reg, encoding="utf-8"):
        if not line.startswith("|"): continue
        cells = [c.strip() for c in line.strip().strip("|").split("|")]
        if head is None:
            if COL in [c.lower() for c in cells]: head = [c.lower() for c in cells]
            continue
        if set("".join(cells)) <= set("-: "): continue
        row = dict(zip(head, cells + [""] * len(head)))
        spec = row.get(COL, "")
        if spec.lower() in ("", "-", "none") or row.get("enabled?", "").lower().startswith(("paused", "failed", "-")): continue
        found = SPEC.findall(spec)
        if not found: print("CHECK_FAILED: cannot read spec '%s'" % spec); return 20
        for path, n, unit, routine in found:
            checked += 1
            limit = int(n) * (24 if unit.lower() == "d" else 1)
            who = row.get("bot", "?") + (" / " + routine.strip() if routine else "")
            if not os.path.exists(path): stale.append("MISSING: %s: %s (limit %dh)" % (who, path, limit)); continue
            age = (time.time() - os.path.getmtime(path)) / 3600
            if age > limit: stale.append("STALE: %s: %s last changed %.0fh ago, limit %dh" % (who, path, age, limit))
    if head is None: print("CHECK_FAILED: no 'Output file, max age' column in " + reg); return 20
    print("\n".join(stale) if stale else "OK: %d output file(s) fresh" % checked)
    return 10 if stale else 0
sys.exit(main())
```

## /workspace/bot-health/scripts/scorecard_counts.py

```python
#!/usr/bin/env python3
"""Scorecard counts for the weekly routine check. Reads only:
- dated tally lines in the improvement log: - (YYYY-MM-DD) theme | bot | ref | what the owner said
- proposal table rows whose last cell says "adopted <d> <Mon>" (first cell Date, third cell Theme)
- the unanswered-asks file: {"items": [{"bot": ..., "key": ..., "asked_at": ISO 8601}]}
Usage: scorecard_counts.py [improvement-log.md] [unanswered-asks.json] [--today YYYY-MM-DD]
Weeks run Monday to Sunday. Exit 0 counts printed, 20 improvement log missing."""
import collections, json, os, re, sys
from datetime import date, datetime, timedelta
LINE = re.compile(r"^- \((\d{4}-\d\d-\d\d)\) ([^|]+?) \| ([^|]+?) \|")
ADOPT = re.compile(r"adopted\s+(\d{1,2})\s+([A-Za-z]{3})", re.I)
MON = "Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec".split()
def main():
    args, today = sys.argv[1:], date.today()
    if "--today" in args:
        i = args.index("--today"); today = date.fromisoformat(args[i + 1]); del args[i:i + 2]
    log = args[0] if args else "/workspace/bot-health/improvement-log.md"
    asks = args[1] if len(args) > 1 else "/workspace/bot-health/unanswered-asks.json"
    if not os.path.exists(log): print("CHECK_FAILED: no improvement log at " + log); return 20
    corr, rules = [], []
    for line in open(log, encoding="utf-8"):
        m = LINE.match(line)
        if m: corr.append((date.fromisoformat(m[1]), m[2].strip().lower(), m[3].strip())); continue
        if line.startswith("|") and "adopted" in line.lower():
            c = [x.strip() for x in line.strip().strip("|").split("|")]
            a = ADOPT.search(c[-1])
            if len(c) >= 3 and re.match(r"\d{4}-\d\d-\d\d", c[0]) and a and a[2].title() in MON:
                row_day = date.fromisoformat(c[0][:10])
                ad = date(row_day.year, MON.index(a[2].title()) + 1, int(a[1]))
                if ad < row_day: ad = ad.replace(year=ad.year + 1)
                rules.append((c[2], ad))
    mon = today - timedelta(days=today.weekday()); last = mon - timedelta(days=7)
    tw = collections.Counter(b for d, t, b in corr if mon <= d < mon + timedelta(days=7))
    lw = collections.Counter(b for d, t, b in corr if last <= d < mon)
    print("Corrections this week (from %s): %d | last week: %d | dated lines: %d" % (mon, sum(tw.values()), sum(lw.values()), len(corr)))
    for b in sorted(set(tw) | set(lw), key=lambda b: (-tw[b], -lw[b], b)):
        print("  %s: this week %d, last week %d" % (b, tw[b], lw[b]))
    if not lw: print("  no comparison yet (no dated lines last week)")
    print("Repeats since a rule was adopted:")
    for theme, ad in rules:
        n = sum(1 for d, t, b in corr if d > ad and (theme.lower() in t or t in theme.lower()))
        print("  %s (adopted %s): %s" % (theme, ad, "held" if n == 0 else "broken %d time(s)" % n))
    if not rules: print("  no adopted rules with a date yet")
    print("Open asks to the owner:")
    try: items = json.load(open(asks, encoding="utf-8")).get("items", []) if os.path.exists(asks) else []
    except Exception as e: print("  asks file unreadable: %s" % e); items = []
    for it in sorted(items, key=lambda i: i.get("asked_at", "")):
        at = datetime.fromisoformat(it["asked_at"].replace("Z", "+00:00"))
        print("  %s: %s (%dd old)" % (it.get("bot", "?"), it.get("key", "?"), (datetime.now(at.tzinfo) - at).days))
    print("  total open: %d" % len(items))
    return 0
sys.exit(main())
```

## /workspace/bot-health/guide-watch/check_guides.py

```python
#!/usr/bin/env python3
"""Official guide watch: compares the Grok Bot guides and changelog with a saved ledger.
Needs BeautifulSoup (pip install beautifulsoup4).
  check_guides.py              normal weekly run
  check_guides.py --baseline   first time only, when no ledger.md exists yet
  check_guides.py --accept URL after reading a new, changed or removed item: update its ledger row
Exit 0 nothing new or changed, 10 new, changed or removed (listed, diffs written), 20 a fetch or clean failed."""
import difflib, hashlib, re, sys, urllib.request
from datetime import date
from pathlib import Path
from bs4 import BeautifulSoup
INDEX, CHANGELOG = "https://grok.com/guides/bot", "https://grok.com/product/bot/changelog"
CATS = {"getting-started", "design", "engineering", "legal", "marketing", "product", "recruiting", "sales", "support", "templates"}
ROOT = Path("/workspace/bot-health/guide-watch")
LEDGER, SNAP, DIFFS = ROOT / "ledger.md", ROOT / "snapshots", ROOT / "diffs"
HEAD = ("# Official Grok Bot guide ledger\n\nCleaner: article prose (div.gc-prose-links) plus the written-by block.\n"
        "Changelog cleaner: each article whose id starts with v. Lines stripped, blank lines dropped. Hash: sha256.\n\n"
        "| URL | Title | First seen | Last read in full | sha256 |\n|---|---|---|---|---|\n")
def get(url):
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0 (guide-watch)"})
    return urllib.request.urlopen(req, timeout=30).read().decode("utf-8", "replace")
def tidy(t): return "\n".join(l.strip() for l in t.splitlines() if l.strip())
def clean(url, html):
    s = BeautifulSoup(html, "html.parser")
    if url == CHANGELOG:
        arts = [a.get_text("\n", strip=True) for a in s.find_all("article") if (a.get("id") or "").startswith("v")]
        if not arts: raise ValueError("no releases found")
        return tidy("\n".join(arts)), "Grok Bot changelog"
    art = s.find("article"); prose = art.select_one("div.gc-prose-links") if art else None
    if prose is None: raise ValueError("no article prose found")
    parts = [prose.get_text("\n", strip=True)] + [d.get_text("\n", strip=True) for d in art.find_all("div", recursive=False)
             if "text-primary/40" in (d.get("class") or [])]
    h1 = s.find("h1")
    return tidy("\n".join(parts)), (h1.get_text(" ", strip=True).replace("|", "/") if h1 else "?")
def slug(url): return "grok-bot-changelog" if url == CHANGELOG else url.rstrip("/").rsplit("/", 1)[1]
def load():
    rows = {}
    if LEDGER.exists():
        for l in LEDGER.read_text(encoding="utf-8").splitlines():
            if l.startswith("| https://"): c = [x.strip() for x in l.strip().strip("|").split("|")]; rows[c[0]] = c
    return rows
def save(rows): LEDGER.write_text(HEAD + "".join("| " + " | ".join(r) + " |\n" for r in rows.values()), encoding="utf-8")
def main():
    a, rows, today = sys.argv[1:], load(), date.today().isoformat()
    for p in (SNAP, DIFFS): p.mkdir(parents=True, exist_ok=True)
    if a[:1] == ["--accept"] and len(a) == 2:
        url, s = a[1], slug(a[1])
        live = next((f for f in (DIFFS / (s + ".live.txt"), DIFFS / (s + ".txt")) if f.exists()), None)
        if live is None: rows.pop(url, None); print("ACCEPTED removal " + url)
        else:
            text = live.read_text(encoding="utf-8"); (SNAP / (s + ".txt")).write_text(text, encoding="utf-8"); live.unlink()
            old = rows.get(url, [url, s, today, "", ""])
            rows[url] = [url, old[1], old[2], today, hashlib.sha256(text.encode()).hexdigest()]; print("ACCEPTED " + url)
        save(rows); return 0
    base = a == ["--baseline"]
    if base and LEDGER.exists(): print("REFUSED: a ledger exists, and --baseline would hide real changes"); return 20
    if not base and not LEDGER.exists(): print("NO_LEDGER: run with --baseline once first"); return 20
    try:
        urls = sorted({"https://grok.com" + h for h in re.findall(r'href="(/guides/bot/[a-z0-9-]+)"', get(INDEX)) if h.rsplit("/", 1)[1] not in CATS})
    except Exception as e: print("FETCH_FAILED index: %s" % e); return 20
    out, failed = [], False
    for url in urls + [CHANGELOG]:
        s = slug(url)
        try: text, title = clean(url, get(url))
        except Exception as e:
            print("%s %s (%s)" % ("CHANGELOG_FETCH_FAILED" if url == CHANGELOG else "FETCH_FAILED", url, str(e)[:80])); failed = True; continue
        h = hashlib.sha256(text.encode()).hexdigest()
        if base:
            (SNAP / (s + ".txt")).write_text(text, encoding="utf-8"); rows[url] = [url, title, today, today, h]
        elif url not in rows:
            (DIFFS / (s + ".txt")).write_text(text, encoding="utf-8"); out.append("new " + url)
        elif rows[url][4] != h:
            snap = SNAP / (s + ".txt"); old = snap.read_text(encoding="utf-8") if snap.exists() else ""
            (DIFFS / (s + ".diff")).write_text("\n".join(difflib.unified_diff(old.splitlines(), text.splitlines(), "last read", "live", lineterm="")), encoding="utf-8")
            (DIFFS / (s + ".live.txt")).write_text(text, encoding="utf-8"); out.append("changed " + url)
    if base: save(rows); print("BASELINE %d guides" % len(urls)); return 20 if failed else 0
    out += ["removed " + u for u in rows if u != CHANGELOG and u not in urls]
    print("\n".join(out) if out else "UNCHANGED %d guides" % len(urls))
    return 20 if failed else (10 if out else 0)
sys.exit(main())
```