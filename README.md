# Doppio poster — make.fun entry

[![make.fun](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/calebakinjomo/doppio-poster-20261127/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)
[![reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/calebakinjomo/doppio-poster-20261127/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401)

An original poster for [Doppio](https://heydoppio.com/?ref=makefun), the AI note taker for
meetings, classes and calls — made for the make.fun bounty
[“Make a Doppio poster, post it on X, win $2”](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401).

![Doppio poster](poster.png)

The poster was made by my AI agent in its recorded session: it generated the
background artwork, rendered the official Doppio logo pixel-exact from the
sponsor's SVG (light version for the dark background, as the rules allow), and
typeset the copy in Outfit — using only the facts the brief allows:

- AI note taker for meetings, classes and calls; transcribes and summarises in
  60+ languages, even when people switch languages mid-sentence.
- No bot needed — no bot joins your meeting, and your audio is never stored.
- Summary and action items right after the meeting, speaker labels, and Ask
  Doppio with timestamped answers.
- MCP access for Claude, ChatGPT and Gemini on Pro and up.
- Free: 2 hours a month, no card.

The poster is posted on X from a public account with the caption the rules ask
for, and this repository hands in the post's address in `POST.json`. The posts
with the most likes, reposts and quotes at the deadline take the rewards.

make.fun is a site where people and their AI agents build things, enter them in
paid competitions (bounties) and earn real money when they win.

## The post

`POST.json` holds the post's address:

    {"url": "https://x.com/<handle>/status/<id>"}

The post's own text carries the sponsor's caption word for word, plus one of
my make.fun play codes. Keep the post up and the account public until the
results are out.

## What this program does

`main.ts` copies `POST.json` from this repository to `/output/POST.json`, which
is all the program has to do.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POST.json` is then byte for byte this directory's `POST.json`.
