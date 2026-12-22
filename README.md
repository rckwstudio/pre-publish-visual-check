# Pre-Publish Visual Check

By rckwstudio.

[繁體中文](README.zh.md)

Catch the dog that is bigger than the house before your audience does.

Pre-Publish Visual Check is a free agent skill for checking agent-produced content before it goes out: posts, posters, game screens, app and web pages, product pages, short-video covers and captions. It checks content, not only images.

## What it catches

- Character and style drift: the same character quietly changing face, outfit or style between pieces.
- Fake text: generated characters that only look like words, unreadable dates, overlapping stamps.
- Proportion and world-logic errors: products, animals, props, technology or resources at a scale or level the scene cannot support.
- Culture misfits: colours, gestures, animals and numbers that mean something different to the audience than to the maker.
- Layout problems: no focal point, weak contrast, cramped whitespace, important text hidden under platform buttons or crop edges.
- Anti-AI-look tells: default purple-pink gradients, emoji used as buttons, fake testimonials, meaningless stars, numbers that disagree, and fake or static data.

## Quick mode and full mode

Quick mode is for a small daily post. It runs only the six core checks: focal point, drift, fake text, proportion, culture and safe zone. It reports pass or fix for each core check and gives no 100-point score, because the unchecked dimensions have not been assessed.

Full mode is for an important launch, a poster, a product page, a game screen or content with promotion spend behind it. It runs all 15 checks with measurement methods and gives a 100-point score across hierarchy, typography, colour, layout, culture fit and logic. Findings are labelled P1 blocking, P2 important or P3 polish, and each finding states the issue, the evidence and the fix. As a guide, 80 or above can ship to the owner, 65 to 79 means fix and re-score, and below 65 means reject; the owner still makes the final call.

When unsure, use quick mode for routine posts and full mode for anything strangers will see or promotion money will be spent on. Never skip the core six to save time.

## How to use it

This skill only checks and reports. It does not generate the content, fix the artwork or publish for you; fixing stays with you and your agent, using the findings as the list.

1. Mask any personal or confidential information in screenshots first, then give your agent the output you are about to publish, and say which mode to run. For example: "Use pre-publish-visual-check in quick mode to check this post before I publish it."
2. Answer at most three fast questions. Who is it for, and what must it never look like? Whose eyes should judge it, and what should the first feeling be? Is there a reference? If there is no reference, the agent first offers a middle-way neutral sample — a plain, no-strong-style version — for you to approve as the judging baseline for this check, or before the next round of production.
3. Let the agent run the checks and report findings with evidence and fixes.
4. Fix the problems that block publishing first (the P1 findings in full mode), then re-check.

The human who ships the work makes the final accept or reject decision. Never ship an unapproved direction.

## Simulated examples

The skill includes six simulated examples, one each for a game screen, poster, app page, web page, product page and short-video cover. They are fictional demonstrations of how a check runs — input, finding, fix and re-check — not real cases and not evidence of results. They show the shape of the work so a new user can see what the agent will actually do. One shortened simulated example: a festival poster has its greeting in small generated characters overlapping a stamp; the finding, in full mode, is P1 fake text; the fix is to typeset the greeting large in the picture, in the festival's own language; the re-check is reading every character at phone size.

## Install

```bash
npx skills add rckwstudio/pre-publish-visual-check
```

Or copy `SKILL.md` into your agent's skills folder, for example `~/.claude/skills/pre-publish-visual-check/SKILL.md`, and restart the agent. Other agents use their own skills folder; put the file where your agent loads skills from.

## Safe by design

The skill file itself is pure text: no scripts, no downloads, no network calls and no credentials inside it. The `npx skills add` install route is different — that tool itself downloads and runs code to fetch the file. If you want no install-time execution at all, read `SKILL.md` line by line first, then copy it into your skills folder manually. Read every line before you trust it — that is the point.

By rckwstudio.

## Copyright

Copyright (c) 2026 rckwstudio. All rights reserved. Free to use as-is; no resale, redistribution or derivative distribution without permission. See [COPYRIGHT](COPYRIGHT).
