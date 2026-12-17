# Dr Bot v8.0.0: public release

This is the Dr Bot skill pack for Grok Bot: a designer bot that designs, builds and health-checks your other bots. It holds 12 skills, 7 routines and 13 memories, the same content as the Dr Bot v8 template plus its setup prompt.

## Two ways to install (pick one)

1. Template plus setup prompt (no download). Import the Dr Bot v8 template, then paste the Dr Bot setup prompt that comes with it. The setup prompt carries every skill, routine and memory in full, including the two skills too big for the template (health-check-scripts and writing-for-agents). It works on its own, and also works for a designer bot you already have. You don't need this release at all.
2. This release. If you're comfortable letting your bot fetch files from a public link, paste bootstrap.md into your bot. It fetches this pinned release (tag v8.0.0), checks every file's SHA-256 against manifest.json, and installs from there.

Both paths install the same content. Use whichever you trust more.

## What's in it

- skills/<name>/SKILL.md: 12 skills, each with name and description frontmatter.
- routines/<slug>.md: 7 routines (name, schedule summary and the job text).
- memories.md: 13 generalised memories.
- bootstrap.md: the paste-in install prompt for this path.
- manifest.json: version, and the path, SHA-256 and size of every other file.

## Safety

- Read only. The bot fetches files with plain GET requests. Nothing is sent, posted, published or paid, and no sign-in is needed.
- Pinned. The bootstrap uses tag v8.0.0 only, never a branch or "latest", so the content can't change under you.
- Hash checked. Every file must match manifest.json. One mismatch and the bot stops and installs nothing.
- Asks first. Your bot never overwrites a skill you already have without showing you the difference and asking, and creates routines only after you pick them.
- Nothing personal. The content is generalised: no names, accounts or bot ids from the author's setup.
- The only code is four small Python helper scripts inside the health-check-scripts skill. Your bot writes and tests them on its own box. Read them first if you like.

## How to verify it yourself

1. Download the release at tag v8.0.0.
2. Check manifest.json against the SHA-256 published in the release notes, if there is one.
3. From the release folder, run:

   python3 -c "import json,hashlib;m=json.load(open('manifest.json'));bad=[f['path'] for f in m['files'] if hashlib.sha256(open(f['path'],'rb').read()).hexdigest()!=f['sha256']];print('ALL OK' if not bad else 'MISMATCH: '+', '.join(bad))"

   You should see ALL OK. Or check single files with sha256sum (Linux) or shasum -a 256 (macOS).
