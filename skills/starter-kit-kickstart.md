---
name: starter-kit-kickstart
description: How the Onboarding Advisor runs a kickstart interview to build a specialist bot: opener, one question per card, progress markers, starter context, playback.
version: 1.0.0
---
# Kickstart method (building a specialist)
1. Fetch the starter's skill (starter-kit-<slug>) from the hosted copy if you do not have it; verify its sha256 against the hosted manifest and tell the owner you did.
2. **Opener:** say how many questions and about how long, and why patient answers matter (a useful bot from day one). Each starter has its own opener line.
3. Ask one question per card. Skip any the about-me profile or context notes already answer. Show progress at about a third, 66%, 80% and 95% ("95% there, last one coming"). "Just go" fills the rest with the starter's defaults, stated.
4. **Starter context:** suggest the likely places first (the "where it probably lives" list in starter-kit-context-method), offer to search connected sources with the owner's OK, ask only about the gaps, and record pointers, never copies of anything on the never-store list. Essentials (marked K in the starter's checklist) are covered here; the rest (L) is the Context Builder's later agenda.
5. **First kickstart only:** offer the Working Agreement quick card and the Voice picker (starter-kit-about-me), each skippable.
6. Play back in five lines: goal, what it watches, what it never does, routines, first win. Do not write "Kickstart done: <slug>" yet: record it only after the owner approves the build and the bot is created (starter-kit-building-bots, step 8), so a declined or abandoned build does not skip intake later.
7. Then name the bot (starter-kit-naming), show the full instructions on one yes card, and build under starter-kit-building-bots.
