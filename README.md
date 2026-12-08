# snoozey-scout

**Find the Reels that beat their own account's normal, name the hook formula behind each, and build a swipe file you can write from.**

A skill for [Claude Code](https://claude.com/claude-code), by [snoozey](https://snoozeyai.com).

## Who it is for

Anyone who copies the biggest accounts and learns nothing from it.

## What it does

- Ranks Reels by outlier multiple: views divided by that account's own recent median. A big account's quiet Tuesday is not a signal.
- Helps you pick 6 to 12 accounts: direct, adjacent and a few outsized ones for format only.
- `swipe.py` names the hook formula for each row, scores the hook and shows what separates the top third from the bottom.
- Reports which formulas over-index, with counts, and lists the rows no formula fits yet.
- Reads only. It never logs in for you, scrapes, posts, follows or messages.

## What you get

- `snoozey-scout`: the skill, `swipe.py`, and a copy of the 26 hook formulas (`hooks.json`) and `hookscore.py`.
- `snoozey-brand-setup`: the setup skill.

`snoozey-brand-setup` is bundled so this skill works on its own. It is the same copy in every snoozey Instagram repo, so installing several is safe.

## Install

```bash
git clone https://github.com/lukedlsantos/snoozey-scout.git
cp -R snoozey-scout/skills/* ~/.claude/skills/
```

Or copy the folders inside `skills/` into `~/.claude/skills/` by hand. Start a new Claude Code session, then say "set up my brand". `snoozey-brand-setup` asks three short batches of questions and writes a brand folder under `~/.claude/snoozey-brands/`. Every snoozey Instagram skill reads that same folder, so you set it up once.

## Requirements

- Python 3, standard library only.
- Optional: `yt-dlp` to read public YouTube Shorts counts and captions.

## Optional keys

None. No key is needed and nothing here calls a paid service.

## Works well with

This skill names these skills as optional next steps. Each is a separate install, and this one works without them:

- [snoozey-content-plan](https://github.com/lukedlsantos/snoozey-content-plan)
- [snoozey-reels](https://github.com/lukedlsantos/snoozey-reels)

## What it will not do

It never posts, schedules, follows, likes or messages anyone. Every skill ends in text or files you use yourself. A number that is not in your brand folder does not get used.

## More snoozey skills

**Websites**: [snoozey-design](https://github.com/lukedlsantos/snoozey-design), [snoozey-website-samples](https://github.com/lukedlsantos/snoozey-website-samples), [snoozey-quiet-minimal](https://github.com/lukedlsantos/snoozey-quiet-minimal), [snoozey-showcase-video](https://github.com/lukedlsantos/snoozey-showcase-video), [snoozey-seo](https://github.com/lukedlsantos/snoozey-seo), [snoozey-docs](https://github.com/lukedlsantos/snoozey-docs)

**Instagram content**: [snoozey-reels](https://github.com/lukedlsantos/snoozey-reels), [snoozey-carousel](https://github.com/lukedlsantos/snoozey-carousel), [snoozey-captions](https://github.com/lukedlsantos/snoozey-captions), [snoozey-stories](https://github.com/lukedlsantos/snoozey-stories), [snoozey-engage](https://github.com/lukedlsantos/snoozey-engage), [snoozey-repurpose](https://github.com/lukedlsantos/snoozey-repurpose), [snoozey-content-plan](https://github.com/lukedlsantos/snoozey-content-plan), [snoozey-profile-audit](https://github.com/lukedlsantos/snoozey-profile-audit), [snoozey-proof](https://github.com/lukedlsantos/snoozey-proof), [snoozey-review](https://github.com/lukedlsantos/snoozey-review), [snoozey-de-slop](https://github.com/lukedlsantos/snoozey-de-slop)

**Sales and video**: [snoozey-gtm](https://github.com/lukedlsantos/snoozey-gtm), [snoozey-capcut-editor](https://github.com/lukedlsantos/snoozey-capcut-editor)

**Also**: [snoozey-reel-copy](https://github.com/lukedlsantos/snoozey-reel-copy), [reanimate-snoozey](https://github.com/lukedlsantos/reanimate-snoozey), [snoozey-humanizer](https://github.com/lukedlsantos/snoozey-humanizer)

## Credits and licence

Built on Jake Schincariol's MIT-licensed `instagram-agent-skill`. See `NOTICE.md`.

MIT. See `LICENSE`.
