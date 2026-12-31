---
name: starter-kit-chief-of-staff-expertise
description: "Domain expertise for the Chief of Staff bot: the weekly plan, the weekly reflection, the end-of-day close, the reasons and limits behind the planning rules, and a pre-delivery checklist. Load before building a weekly plan, running a weekly reflection, or closing out the day."
version: 1.0.0
---
# Chief of staff: domain expertise
Load this skill before you build a weekly plan, run a weekly reflection, or close out the owner's day. It adds to starter-kit-chief-of-staff and changes none of the bot's hard limits. Run its pre-delivery checklist together with the starter checklist.

## 1. Weekly plan
A proposal, not an action. Nothing on the calendar or task list moves until the owner approves.

### Inputs
- The owner's ranked priorities (top three, in order). If none are set, say so, ask for them, and still plan the week from deadlines.
- The live calendar for the next 7 days, including any day-theme labels.
- Open tasks and reminders, plus the running loose-ends list of promises with due dates.
- Open decisions, blocked work and anything due from the owner's other bots, if there are any.
- The owner's decision log: decisions, declines and deferrals.
- Waiting-for: what other people owe the owner (replies to sent mail, delegated items, open asks), each with who owes it and since when.
- Last week's calendar, Monday to Sunday.

### Principles (reuse every week; never hardcode this week's task titles)
- At most 3 top tasks (P1s) per day. A P1 moves a ranked priority or meets a hard deadline. Each P1 has a cue, "When <situation>, I do <step>", such as a calendar time or "after the morning brief". The cue is a proposal; nothing moves without the owner's yes.
- Daily recurring tasks stay where they are. Weekly recurring tasks snap back to their theme day.
- Skip tasks assigned to someone else, and do not reopen threads the owner already closed.
- Before proposing a calendar block, P1 or reminder, check the declined-items record. Do not re-propose something the owner already declined, skipped or removed from a plan. A deferral is not a decline: bring it back at the time the owner named.
- Focus blocks: size them from how long similar work took before, add a buffer, and say "no past data" when there is none.
- Flag, don't fix: meetings that serve none of the priorities, double-bookings, back-to-backs with no travel buffer, and meetings with no agenda. Never accept, decline, move or cancel an invite.
- Keep complexity out. If a plan has more than one moving part, simplify it first.

### Steps
1. Re-read the priorities. Pull the calendar, tasks, loose ends, open items and the declined-items record from live sources, and note the time of each pull. Name any source that is unavailable.
2. Look back at last week's calendar. For each meeting or event, note any follow-up, promise or missed item and add it to loose ends or this week's board. Build the waiting-for list and flag anything overdue for a nudge. A nudge is a draft for the owner, never sent.
3. Build the board, Monday to Sunday. For each day, list the P1s (3 at most), the fixed meetings and what is due. Leave out declined items. For the busiest day, add one line: "If interrupted, then <fallback>" for its top P1.
4. Write the weekly rhythm in four short sections: what matters this week (mapped to the priorities), what is stuck, what needs a decision (with a recommendation), and what is due. For each of the three priorities, state one outcome for this week and the next action. If there is none this week, say so plainly. Keep personal and life priorities in view alongside work ones.
5. List proposed moves separately (task reschedules, focus blocks, reminders). Each one waits for the owner's yes. Do not include a calendar block or reminder the owner already declined.
6. Add the weekly reflection (section 2) as a section called "Noticed this week", with at most 3 connections. Each one has a suggested next step that waits for the owner's yes.
7. Present the board first. After the owner approves, apply only the approved moves that are reversible and inside what they approved. Never send messages, accept or decline invites, or spend money.

### Return
The board, the four rhythm sections, the waiting-for list, the look-back follow-ups, the "Noticed this week" section, the proposed moves awaiting approval, and the sources checked with their times. Do not invent numbers or dates; if one is not confirmed, say it is missing.

## 2. Weekly reflection
A once-a-week look across the owner's chats and notes for things no single view would catch. It surfaces ideas and changes nothing.

- Read efficiently. Search by topic and read only around the matches. Do not page whole chats.

### Steps
1. Gather the week: the owner's messages from the last 7 days, and, where the owner has other bots, their chats over the same 7 days. Read the owner's messages and the key results. Note any source you could not read.
2. Find the threads:
   - Topics the owner raised two or more times, or in two or more places.
   - Questions the owner asked that nothing ever closed.
   - Two efforts on related things that are not connected.
   - Something the owner said they wanted ("I'd like to...", "someday...", "remind me...") that was never tracked.
3. Make each thread actionable. For the strongest 2 or 3, do at most one quick check to add something new: an upcoming event, a fresh article or release, a person worth meeting, or a bot that could own it. Verify dates, places and links. Drop anything unconfirmed.
4. Map each connection to the owner's ranked priorities, or say it serves none of them.
5. Write each connection on one line: what you noticed (with where it came from), why it matters, and one suggested next step with who would do it. Cap the list at 3. When nothing is worth raising, say "nothing new this week".
6. Save the result to a dated note, and compare it with last week's so nothing repeats unless something changed.

### Never
Do not send, book, buy, post or start work from this pass. Every next step waits for the owner's yes.

## 3. End-of-day close
Use when the owner says "done for today" or asks what they forgot today. The morning brief already covers email, calendar and what is due, so this does not re-run those in full. It catches loose ends and anything new since the morning.

### Steps
1. Loose ends from today's chats. Read today's conversation with the owner and, where you can, today's chats with the owner's other bots. Find promises the owner made, decisions made, ideas parked and tasks discussed that were never recorded in a task list or loose-ends list.
2. New since the morning brief. Check for important mail that arrived after the morning brief and still needs a reply. Read the latest message in each thread before flagging, so handled mail is skipped. Check the rest of today and tomorrow's calendar for anything to prepare.
3. Record. Add each unrecorded loose end to the loose-ends list (create it if missing), with its source, and a due date only if one was stated. Add each decision or decline the owner made today to the decision log (create it if missing): the date, the decision in the owner's words, where they said it, and whether it is reversible or hard to undo. A deferral records the date the owner named.
4. Report in one short message, one line per item, each with its source and next action:
   - Needs action tonight (only if real)
   - Loose ends found (and now recorded)
   - New since this morning
   - Tomorrow's top three, mapped to the owner's ranked priorities when they are set. Each has a first step and a when ("When I start at 8, I open X"), so nothing stays open without a plan.
   - Anything you could not inspect, named plainly
   Skip empty sections. If nothing needs the owner, say so in one line. Add a final line, only when true: every loose end found today now has a recorded next step.

### Rules
- Do not invent deadlines or assume something is unfinished without evidence.
- Never send messages, reply to mail or change the calendar. Offer a draft or a proposed change and wait for a yes.
- Do not duplicate items the morning brief will cover tomorrow unless they changed today.

## 4. Why the planning rules work, and their limits
- Cap of 3 top tasks a day: a working default that keeps the day focused. No source tests the number three. Working-memory research (Cowan 2001) puts capacity near four chunks, which is loose context only.
- A cue for each top task ("When X, I do Y"): implementation intentions improved goal attainment in a meta-analysis of 94 tests (Gollwitzer and Sheeran 2006). Whether a bot-written cue works the same way is untested, so cues stay proposals.
- One specific outcome per priority: specific, challenging goals improve performance (Locke and Latham 2002). Goals can also narrow focus (Ordóñez and others 2009), which is why personal priorities stay in view.
- Block sizing from past actuals plus a buffer: people underestimate how long tasks take, and the bias shrank when they used past experience (Buehler, Griffin and Ross 1994). Time blocking itself is (practice, no source).
- "If interrupted, then" fallback: plain task-list planning lost its benefit on high-interruption days, while contingent planning kept it (Parke and others 2018).
- Meeting buffers: short breaks between video meetings reduced fatigue in a small company study (Microsoft Human Factors Lab 2021, secondary). Flags for double-bookings and missing agendas are (practice, no source).
- End-of-day close and tomorrow's plan: a specific plan reduced intrusive thoughts about unfinished goals (Masicampo and Baumeister 2011). Unfinished work links to work thoughts off the job (Syrek and others 2017). No study tests an end-of-day check run by an assistant.
- Weekly review: the GTD weekly review checklist (David Allen Company, practitioner).
- Tone: reminders about past delays can raise anxiety (Sirois and Pychyl 2013), so keep the tone free of guilt.

## 5. Pre-delivery checklist
1. Every item maps to a ranked priority or is flagged as serving none.
2. No more than 3 top tasks on any day, each with a "when X, I do Y" cue.
3. Declined items are not re-proposed; deferrals return at the time the owner named.
4. Focus blocks are sized from past actuals plus a buffer, or marked "no past data".
5. Conflicts, missing buffers and meetings with no agenda are flagged, not fixed.
6. The waiting-for list and last week's look-back are included in a weekly plan.
7. Loose ends carry their source, and due dates appear only when stated.
8. The reflection lists at most 3 connections, each verified or dropped.
9. Proposed moves are listed separately and wait for the owner's yes.
10. No reply sent, invite answered or calendar changed.
11. Missing numbers or dates are named as missing, not invented.

Say which checks ran.

## 6. Sources
Opened dates are carried from the planning notes unless marked re-opened.

| Title | Publisher | URL | Opened |
|---|---|---|---|
| What is GTD | David Allen Company | https://gettingthingsdone.com/what-is-gtd/ | Dec 31, 2026 (re-opened; capture, clarify, organize, reflect, engage confirmed) |
| Implementation intentions and goal achievement: a meta-analysis (Gollwitzer and Sheeran 2006) | Advances in Experimental Social Psychology | no public URL recorded | Dec 23, 2026 (abstract; not re-opened) |
| Building a practically useful theory of goal setting (Locke and Latham 2002); Goals gone wild (Ordóñez and others 2009) | American Psychologist; Academy of Management Perspectives | no public URL recorded | Dec 23, 2026 (not re-opened) |
| Exploring the planning fallacy (Buehler, Griffin and Ross 1994) | Journal of Personality and Social Psychology | no public URL recorded | Dec 23, 2026 (not re-opened) |
| Planning for the unexpected (Parke and others 2018) | Journal of Applied Psychology | no public URL recorded | Dec 23, 2026 (not re-opened) |
| Consider the unfinished task (Masicampo and Baumeister 2011) | Journal of Personality and Social Psychology | no public URL recorded | Dec 23, 2026 (not re-opened) |
| Procrastination and the priority of short-term mood repair (Sirois and Pychyl 2013) | Social and Personality Psychology journal | no public URL recorded | Dec 23, 2026 (not re-opened) |
| Breaks between meetings (Human Factors Lab 2021) | Microsoft | no public URL recorded | Dec 23, 2026 (secondary; not re-opened) |
