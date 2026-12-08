---
name: snoozey-scout
description: >-
  Find the Reels actually working right now in the brand's niche, rank them by
  how far each beat its own account's normal, name the hook formula each used,
  and turn that into a swipe file the other skills write from. Use when the
  user says "find viral videos", "what's working right now", "what are people
  posting in my niche", "reverse engineer this account", "build me a swipe
  file", "why is this reel doing numbers", or asks what to make next with no
  evidence to answer from.
---

# Scout

> Works on its own with `snoozey-brand-setup`, which is bundled in this repo. It also names `snoozey-content-plan`, `snoozey-reels` as optional next steps. Each is a separate install; if one is missing, skip that step and say so in the hand-back.

"What's working?" usually gets answered with the biggest accounts' biggest
numbers, which teaches nothing: a two-million-follower account doing 400,000
views had a quiet Tuesday. A four-thousand-follower account doing 400,000
found something copyable. This finds those. Run it monthly; formulas last a
season.

```bash
python3 ~/.claude/skills/snoozey-scout/swipe.py captured.tsv --out "$(python3 ~/.claude/skills/snoozey-brand-setup/brand.py path swipe.md)"
```

## The one idea

Rank on the **outlier multiple**: views divided by that account's own recent
median. Above 3x is a signal. Under 1.5x is a normal day, however big the
number. Collect accounts within about 10x of the brand's own size; a formula
that works at two million often works because of the two million.

## Step 1: pick accounts

Load the brand (`brand.md`: the viewer and the niche). Ask for 6 to 12
accounts, or propose them for approval:

- **4 direct:** same niche and offer, a little ahead.
- **4 adjacent:** different niche, same audience. Formats arrive here first.
- **2 to 4 outsized:** much bigger, for format only, never cadence or tone.

Ask the user to open their own Saved collection too. It is already filtered by
their taste.

## Step 2: look, with the user

Use whatever browser this session has, driving the user's own logged-in
browser with them present, or ask them to paste.

- **Never log in for the user and never ask for a password.**
- **Read, do not scrape.** Ten accounts, a dozen Reels each, at human speed.
  No crawler, no scraping service, nothing in the background. Automated
  collection breaks Instagram's terms and gets accounts restricted.
- **Copy the formula, never the video.** The hook shape, structure, length,
  cuts. Not their script, voice or edit. Every row names its account.

Per Reel: account, followers, median (the middle of the last 12 Reels' views),
views, the hook verbatim (first line, spoken or on screen), on-screen text,
length, and the ask at the end. The median is the one that matters.

When Instagram will not show enough, YouTube Shorts runs the same hook grammar
with public view counts and captions:

```bash
python3 -m yt_dlp --flat-playlist --playlist-end 40 -J "https://www.youtube.com/@HANDLE/shorts" > channel.json
python3 -m yt_dlp --skip-download --write-auto-subs --sub-langs "en.*" --sub-format json3 -o hook "https://www.youtube.com/watch?v=ID"
```

Caption words timed under 3.0 seconds are the hook as said.

## Step 3: rank

A tab-separated file with a header:

```
account	followers	median	views	hook
@someone	48000	11000	412000	nobody tells you your first 30 reels are supposed to flop
```

`swipe.py` computes the multiple, names the formula from
`hooks.json` in this folder (a copy of the formulas `snoozey-reels` writes with), scores each hook, and shows what separates the
top third from the bottom.

## Step 4: say what it means, carefully

Three things only:

1. **Formulas over-indexing** in the top third, with counts. Two formulas four
   times each across six accounts is a finding; one twice is not.
2. **What the top third share structurally**: hook length, a moving first
   frame, a visual payoff, where the ask sits.
3. **Unclassified rows.** Each is noise or a formula `hooks.json` does not have
   yet. Read them by hand; this column is the most valuable one.

State the sample size and confidence. Forty Reels across six accounts supports
a claim; twelve does not.

## Step 5: make it the brand's

For the top three formulas, write the brand's version: its own problem or
result from `proof.md`, in the shape that is working, as a hook line someone
could say tomorrow. Hand each to `/snoozey-reels` with the formula chosen. Never
"make one like this".

## Hand back

The swipe file goes to `swipe.md` in the brand folder, where `/snoozey-reels`
and `/snoozey-content-plan` read it.

```
swipe · 38 reels · 7 accounts · baseline: account median

outliers (above 3x)
  38.4x  hook 86  #3 Nobody Tells You   @acct_a   412,000  (median 10,700)
  11.2x  hook 79  #9 The Steal          @acct_c   180,000  (median 16,100)

over-indexing
  #3 Nobody Tells You   5 in the top third, 0 at the bottom
  hook length           8 words up top, 19 at the bottom

unclassified (6)
  two open on someone else's comment read aloud: not in hooks.json yet

the brand's version
  #3  "Nobody tells you the first 20 proposals are supposed to lose."
```

Nothing is posted, followed, liked or messaged. This skill reads.
