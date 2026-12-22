---
name: pre-publish-visual-check
description: Pre-publish content check for agent-produced posts, posters, game screens, app and web pages, product pages, short-video covers and captions. Catch character drift, fake text, proportion and world-logic errors, and culture taboos in one pass before posting. Pure text, no scripts.
---

# Pre-Publish Visual Check

By rckwstudio.

## What this is

A pre-publish check for agent-produced content: posts, posters, game screens, app and web pages, product pages, short-video covers and captions. It checks content, not only images.

## What it is for

Run it before publishing to catch character and style drift, fake or unreadable text, proportion and world-logic errors, culture misfits, and layout problems while they can still be fixed.

## How to use it

Give the agent the output to be published, answer at most the three questions below, and let the agent run the checks and report findings with evidence and fixes. Fix P1 findings first, then re-check. The human who ships the work makes the final accept or reject decision.

## How it works

A human-machine loop: the machine produces first, the human corrects with culture, personality and point of view, the machine improves and rejects its own weak output, and the human accepts. Never ship an unapproved direction.

Ask at most three fast questions:
1. Who is it for, and what must it never look like? (audience culture, language, age)
2. Whose eyes should judge it, and what should the first feeling be? (owner personality, point of view, humour taste, taboos)
3. Is there a reference? If not, offer a middle-way neutral sample for the owner to approve before production.
Gender, education and experience only if relevant, always skippable, never stereotyped. Audience culture beats owner taste; explain any conflict to the owner.

## Two modes — quick and full

Quick mode for a small daily post: run only the core checks 1, 2, 3, 4, 12 and 14 — focal point, drift, fake text, proportion, culture, safe zone. If any core check fails, stop and fix; do not bury a P1 under a full report. Quick mode reports pass or fix per core check only; it gives no 100-point score, because the unchecked dimensions have not been assessed.
Full mode for a launch, poster, product page, game screen or anything paid: run all 15 checks and give the 100-point score below.
The owner picks the mode; when unsure, default to quick for routine posts and full for anything that will be seen by strangers or spend money. Never skip the core six to save time.

## One pass before publishing — checks with measurement

1. One focal point, one message. Squint or shrink to thumbnail size: if the main message cannot be said in two seconds, reject or simplify. A headline four to six times body size is hierarchy; twice is decoration.
2. Character and style drift. Same face, outfit and style across scenes; compare side by side with the approved reference. Drift means reject, not patch.
3. Fake text. Generated gibberish, unreadable dates, overlapping stamps, words that only look like words. Visible text must be typeset programmatically or verified letter by letter.
4. Proportion logic. People, animals, products and props at a believable scale against doors, furniture and the scene. The dog is not bigger than the house.
5. World logic. Supplies, technology, clothing, season and resources match the world you built, not a richer or newer one.
6. Expression and scene change. Expression fits the occasion; not the same dizzy face, same pose and same composition in every piece. Change the scene, do not reskin the same composition.
7. Text-image complement. The caption adds meaning instead of repeating what the picture already says; no forced golden line.
8. Festival words only when needed. If used: large in-picture text, readable on a phone, no overlap, language follows the festival's origin.
9. Colour never carries meaning alone. Status, warnings and errors need a second signal — shape, icon, position, pattern or label. Convert to greyscale: if states cannot be told apart, it fails.
10. Contrast and distance. Body text contrast at least 4.5:1, large or primary elements at least 3:1. Judge at the final viewing distance and final size, not shrunk on your screen.
11. Whitespace is structure. Leave at least a tenth of the canvas empty so the focal point can breathe; before adding an element, try deleting two. No more than two typefaces; no more than three main colours plus one accent.
12. Culture fit. Colour meanings flip by region — red/green in East Asian finance is up/down, the opposite of the West; white can mean mourning in East Asian tradition and weddings in the West. Check main colours, gestures, animals and numbers against the audience's region before shipping, especially for festivals, weddings, funerals and finance.
13. Anti-AI-look. Default purple-pink gradient, emoji used as icons or buttons, fake testimonials, meaningless stars and sparkles, numbers that disagree with each other, and fake or static data (an attribute bar that never moves) — catch each one.
14. Safe zone. Important text and the subject stay clear of platform interface, button columns and crop edges; preview at the real posting size and ratio before shipping.
15. Trust evidence is real. Ratings, reviews and claims sit near the decision point and are never faked; a claim needs a number and a source.

## Scoring

Six dimensions, 100 points: hierarchy 20, typography 15, colour 15, layout 20, culture fit 15, logic 15.
- 80 or above: ship to the owner.
- 65–79: fix, then re-score.
- Below 65: reject.
- Any dimension below half its maximum: reject, whatever the total.
Findings are P1 blocking, P2 important, P3 polish. Each finding states the issue, the evidence and the fix, in human words: what fails, how to fix it, what changes after the fix. Name the strongest and weakest dimensions.
Evidence only: score real output, not descriptions; a description-only score is provisional. Unknown scores zero — never guess a pass. Not applicable is not unknown: a check that cannot apply to this output (no festival words, no ratings or claims, no caption) is marked N/A and excluded, never scored zero; score each dimension on its applicable checks, and if a whole dimension is N/A, exclude it, scale the total proportionally, and say so in the report. Unknown means the check applies but the evidence is missing.
No false precision: the score is a judgement summary, not a measurement. 80 and 79 are not meaningfully different as numbers; what matters is which findings remain. At 80, no P1 remains and the owner can accept or reject on taste. At 79, name the specific P2 that holds it back, fix that one thing, then re-score. Never move a score by one point without naming the finding that changed, and never present a one-point gap as proof one version is better.

## Simulated examples — how a check runs

These are simulated examples that show how to use the checks. They are fictional, not real cases and not evidence of results. Each one shows the input, the finding, the fix, and the re-check. They are partial demonstrations, not the full report format: a full report also states the mode, the score in full mode, the strongest and weakest dimensions, and leaves the final accept or reject decision to the owner. P1 means blocking only; not every finding is a P1.

1. Game screen. Simulated input: a battle screen where a purple-pink gradient covers everything, buttons are emoji, the hero's outfit colour differs from the approved reference, and the health bar never moves between two screenshots. Finding: P1 character drift (check 2), P1 anti-AI-look and fake data (check 13), P2 focal point buried (check 1). Fix: restore the approved outfit, real button labels typeset programmatically, health bar bound to actual values, one focal action enlarged. Re-check: compare side by side with the reference; shrink to thumbnail — the main action reads in two seconds; change health and confirm the bar moves.
2. Poster. Simulated input: a festival poster with the greeting in small generated characters at the bottom corner, overlapping a stamp. Finding: P1 fake text (check 3), P2 festival words too small and misplaced (check 8). Fix: typeset the greeting large in the picture, in the festival's own language, clear of the stamp. Re-check: read every character letter by letter at phone size.
3. App page. Simulated input: an onboarding screen that asks for registration and permissions before showing any value, with status shown by colour alone. Finding: P2 focal point — the registration ask is the biggest element and the core value cannot be said in two seconds (check 1), P2 colour-only meaning (check 9). Fix: show the core value in the first screens, ask later; add icon plus label beside each status colour. Re-check: greyscale conversion — states still tell apart.
4. Web page. Simulated input: a landing page with a five-star rating, a testimonial with no name or source, and body text at low contrast. Finding: P1 trust evidence not real (check 15), P1 contrast below 4.5:1 (check 10). Fix: remove or source the rating and testimonial, darken body text. Re-check: measure contrast; every claim has a number and a source, or it goes.
5. Product page. Simulated input: a product photo where the item looks twice its real size next to a door, labelled “best seller” with no source. Finding: P1 proportion logic (check 4), P2 unsourced claim at the decision point (check 15). Fix: reshoot against a believable reference or state the actual dimensions — never digitally alter the product's apparent size; source the claim or remove it. Re-check: compare item height against the door; the claim has a number and a source, or it is gone.
6. Short-video cover and caption. Simulated input: a cover with the title at the very bottom edge under the platform buttons, and a caption that repeats the title word for word. Finding: P1 safe zone (check 14), P2 text-image repetition (check 7). Fix: move the title into the safe area, rewrite the caption to add the reason to watch. Re-check: preview at the real posting ratio with interface overlays; cover and caption each say something the other does not.

## Safe by design

Pure text. No scripts, no install-time execution, no downloads, no network calls, no credentials. Read every line before you trust it. That is the point. Before sharing a screenshot for checking, mask any personal or confidential information in it.
