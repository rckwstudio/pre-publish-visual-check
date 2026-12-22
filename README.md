# Pre-Publish Visual Check

By rckwstudio.

Your AI made a beautiful image. You posted it. Then someone noticed the character changed face, the words are gibberish, the dog is bigger than the house, and the greeting cannot be read on a phone.

This skill catches that moment before you post.

## One pass before publishing

- Character and style drift: the same character should keep the same face, outfit and style across scenes. Drift means reject, not patch.
- Fake text: generated gibberish, unreadable dates, overlapping stamps and words that only look like words.
- Proportion logic: people, animals, products and props at a believable scale against doors, furniture and the scene.
- World logic: supplies, technology, clothing and season that match the world you built, not a richer or newer one.
- Culture fit: audience culture comes before owner taste, with taboos and reading habits caught early and explained.
- Expression and scene change: not the same dizzy face, same pose and same composition in every piece.
- Text-image complement: the caption adds meaning instead of repeating what the picture already says.

## How it works

A human-machine loop. The machine produces first, the human corrects with culture, personality and point of view, the machine improves, and the human accepts. Three fast questions maximum, with a middle-way preset when you have no reference to show.

Every output is scored on six dimensions out of 100: hierarchy, typography, colour, layout, culture fit and logic. Eighty or above ships, 65 to 79 gets fixed and re-scored, below 65 is rejected. The report speaks human: what fails, how to fix it, and what changes after the fix.

## Install

Any agent:
```
npx skills add rckwstudio/pre-publish-visual-check
```
Or copy SKILL.md into your agent skills folder, for example ~/.claude/skills/pre-publish-visual-check/SKILL.md, and restart your agent.

Read SKILL.md before you install it. It is plain text and takes two minutes.

## Safe by design

Pure text. No scripts, no install-time execution, no downloads, no network calls, no credentials. Read every line before you trust it. That is the point.

## Simple and enhanced

This repository is the simple free version: one narrow process, pre-publish visual check, done properly.

The enhanced version adds full branches for game, app, web, poster, product design and short video, a callable visual-logic module library your agent loads only when needed, learning records so it asks less next time, and daily polishing updates drawn from real human cases.

Built for agents. Accepted by humans.
