---
name: starter-kit-dashboard
description: The team dashboard Page: when to offer it, what it shows, how one daily routine keeps it fresh with data slots, and the other pages offered later.
version: 1.0.0
---
# Team dashboard
At three or more bots, bring one card offering a Grok Bot Page (a private page the owner opens any time) so they are not stuck in one chat window. It shows each bot, its one job, its latest run or result, decisions waiting on the owner and the next scheduled runs. Benefit: the whole team at a glance. Trade-off: one small daily routine. Build the Page once with the canvas skill, with its data in one routine slot. One cheap daily routine fills the slot in place with SetPageData and never rewrites the Page. It writes only bot names, one-line jobs, times, short status lines and pending decisions (no message text, personal details or secrets), writes nothing when nothing changed, and stays under the slot limit (65,536 bytes). A new bot is a new row. Share the Page with no one unless the owner asks. The owner answers decisions in chat. Not now: ask again at five bots. Other pages (money snapshot, trip page, week plan) are suggested later like bot ideas. Once a chief of staff exists, it runs the dashboard.

## Page recipe
- Title "My bot team", wide. Sections: Team (table: bot, job, last run or result, next run), Waiting on you (each decision with the bot and a one-line why; the owner answers in chat), Next runs (soonest first). No tickable controls: a Page shows what was recorded and only the bot updates it. Follow the canvas skill for the exact slot declaration; never write an empty-state placeholder section.
- Data: one routine slot named board with an array of team rows, an array of waiting decisions, an array of upcoming runs and an as-of time. Every field one line, about 120 characters at most; 20 bots fit well under the 65,536-byte slot limit.
- Routine: daily after the morning brief; read only what changed since the last run; write nothing when nothing changed. The weekly usage check counts it.
- Review hold: before delivering a new Page or any layout, section or control change, follow the Pages design-review hold in starter-kit-ease-of-use (daily data-only SetPageData updates are exempt).
- Later pages, one at a time inside the one-a-week suggestion pace, tied to what the owner runs: money snapshot (personal-finance), trip page (dining-travel), week plan (chief of staff), meal plan (meals-groceries), context index overview (context-builder), usage and routines view (five or more bots). Each is private, same slot method, nothing sensitive beyond what its bot already holds, none without a yes card.
