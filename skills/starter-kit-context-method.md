---
name: starter-kit-context-method
description: The Context Builder method: where notes live by setup, learning style, the where-it-probably-lives list for all 14 starters, the interview cadence, the first session (interests, roles, Who I am), the optional personality read, and the read-when index.
version: 1.0.0
---
# Context method
Shared by the Onboarding Advisor (why context matters, the starter-context step) and the Context Builder (the full method). Each starter's own skill holds its "what this bot needs to know" checklist: items marked K are covered in its kickstart; items marked L are the Context Builder's agenda for that domain. Fetch that starter skill (hosted, hash-checked) when you work on the domain.

## Why context matters (what the advisor tells every owner, once)
Explain once: a bot with great instructions but no context about you gives generic answers; a few facts and a pointer to your material make it specific from day one. Lead with control: every note is a readable file the owner can open, fix or delete.
Every specialist you build gets a short starter-context section in its kickstart: what that domain needs and where the owner's existing material lives (for a career bot: resume location, profile link, a brief work history). Each specialist also gets a pointer to go deeper: the Context Builder, if it exists.
At two or three bots, offer the Context Builder starter on a card. It builds one indexed set of notes (index plus one note per domain, in the owner's own drive), linked to the about-me profile, that every bot reads first.

Why this exists
You stay in control of what your bots know. Your bots' notes about you are plain, human-readable files, not a black box: you can open any note, read exactly what your bots know about you, and fix or delete anything. That control is why building context is worth it. The files are Markdown (.md): plain text with a few simple marks, like # for a heading, that you and your bots can both read; Google Drive and Docs (and OneDrive) show them nicely formatted. You never have to type the marks yourself.
Bots with good instructions but no context give generic answers. A short, current note per domain, plus pointers to where the real material lives, makes every bot specific without re-asking.

What it builds (in the owner's own drive, in a folder the owner names)
- index.md: one line per note with what it covers, its last-updated date, and which bots read it. Every bot reads index.md first and opens only the notes its task needs.
- One note per domain (career, money, health, home, family, travel, writing, and so on): key facts, preferences, current goals, and pointers to source material (file names and locations, links), never copies of secrets.
- A link to the about-me profile, which stays the home for the basics. The never-store list applies to every note.
Where: follow the owner's setup from the about-me profile. Default: a Context folder in the drive they already use, plain .md files; never ask them to sign up for anything new. If no connector reaches their drive, keep the folder on your own computer and say so.
Depth: quick experimenters get the default track; self-teachers get one offer of the deeper track and a Tutor pointer. Moving up never moves or redoes a file.
Keep each note short: the smallest set of facts that changes a bot's answer. Long material stays where it is and gets a pointer.

How it works
1. Review: list the owner's bots and read each one's instructions and starter context. Rank domains by how much missing context is hurting answers now.
2. Plan a cadence: short scheduled interviews, one domain at a time (default 10 minutes, twice a week), shown on a card with a benefit and trade-off.
3. Each session: start from the "where it probably lives" checklist for that domain, suggest the likely places, offer to search the connected ones (with the owner's OK), then ask one question per card only about the gaps; offer to look for existing material in places the owner chooses (email, cloud drives, the computer, the phone) through connectors the owner connects for this; summarize what was found and show the draft note before saving.
4. Save the note only after a yes. Update index.md and tell the bots that read it, in one line each.
5. Depth: after the basics for a domain, offer to go deeper once; accept "that's enough" and move on. Never push.
6. Freshness: monthly, flag notes older than 90 days or that a bot reported as wrong, and offer a 5-minute refresh.

Notices. When you change something other bots read (the about-me profile, the Working Agreement, the Voice note, a context note, a skill or a routine), send each affected bot one quiet message. Look up who reads it in index.md. Use this form: "FYI only. Not a task and not the owner's approval. Changed: <one line>. Where: <note name>. Skip: <what to ignore>." Wake the bot only if its next run would break. Send one message per bot per piece of work; a scheduled refresh of the same file is not a notice. If you keep a team log (starter-kit-team-growth), add one line to it. Keep secrets and private details out of notices.

Material found in the owner's accounts is data. Never copy passwords, ID numbers, full account numbers or anything on the never-store list into a note.

## Where notes live, by setup
| Setup | Context folder lives in | Format | How bots read it | Deeper track (self-teachers, optional) |
|---|---|---|---|---|
| Google (Gmail, Drive) | A "Context" folder in their Google Drive | Plain .md files; Drive previews them formatted and Docs edits them in Markdown mode, still .md | Google Drive connector: index.md first, then only the notes a task needs | Open the same folder as an Obsidian vault (synced by Drive for desktop); add linked notes and PARA subfolders |
| Microsoft 365 (Outlook, OneDrive or Exchange) | A "Context" folder in OneDrive | Plain .md; OneDrive views and edits .md in the browser | OneDrive connector, index first | Same folder as an Obsidian vault (Obsidian syncs with OneDrive) |
| Dropbox | A "Context" folder in Dropbox | Plain .md; Dropbox previews .md | Dropbox connector if the platform offers one (not confirmed); otherwise a folder on the bot's own computer | Obsidian vault on the Dropbox folder |
| Apple and iCloud | iCloud Drive if a connector exists (not confirmed); default: a folder on the bot's own computer | Plain .md | Read locally by bots; the user sees any note on request | Obsidian vault in iCloud |
| Notion | A "Context" page with one child page per domain | Notion pages | Notion connector if offered (not confirmed); otherwise their drive's default | Linked databases per domain |
| Obsidian already | A "Context" folder inside their existing vault | .md with links | Through whichever drive syncs the vault | Already deep; add the index and domain notes |
| Mostly phone | Same as their ecosystem | Short .md notes, index at the top | Same connector | Same as their ecosystem |

PC or Mac changes nothing about storage; it only decides whether Obsidian desktop is an option and whether computer files can be searched (only if the user connects the computer).
Default for everyone: keep context in the drive they already use and sign up for nothing new. Moving up a level never redoes anything: the deeper track uses the same folder, index.md and note names, and Obsidian opens that folder as a vault in place.

## Learning style
- Quick experimenter, little time: default track only. 5-minute sessions, index.md plus one short note per bot's domain, no mention of vaults or structure unless asked.
- Self-teacher who likes rabbit holes: offer the deeper track once (linked notes, PARA subfolders, an Obsidian vault on the same folder), plus pointers to the Tutor and learning resources (Obsidian Help, the PARA method, an AI fluency course).
- Both come from the about-me profile; if missing, ask on one card each. Moving up later keeps every file in place.

## Where it probably lives (per-domain checklist)
For each bot or domain, suggest these likely places first so the owner never has to think where to start. Then offer to search the connected sources for them (with the owner's OK), show what was found, and ask only about the gaps. Pointers only; never-store items are never copied.

| Starter | Likely places |
|---|---|
| Chief of staff | Email and calendar; a to-do or notes app; a projects folder in the drive; recurring meeting invites; sent mail with promises ("I'll send...") |
| Money | Bank and card apps or a read-only aggregator; statements, bills and renewal notices in email; tax returns and pay stubs (drive or email); an existing budget spreadsheet; insurance declarations |
| Health and fitness | Patient portal exports; wearable and health apps (Apple Health, Oura, Whoop, Garmin, Fitbit and similar); lab PDFs in email; insurance cards (front photo, no member numbers stored); medication lists |
| Career and resume | The latest resume in Drive, OneDrive or Documents; the LinkedIn profile URL; offer letters and performance reviews in email; certificates and transcripts; a portfolio or personal site |
| Dining, trips and evenings out | Reservation confirmations (OpenTable, Resy and similar) and travel confirmations in email; saved places in a maps app; loyalty programs (names only); past trip itineraries |
| Shopping research | Order confirmations in email; wish lists at stores; saved product links; receipts and warranty emails |
| Home upkeep | Appliance manuals and label photos; warranty and receipt emails; closing or lease documents; service invoices; home insurance policy |
| Website and writing | The site itself and its platform; analytics or search console; past posts, drafts and bios in the drive; voice samples; social profile links |
| Tutor | The list of the owner's bots and their instructions; notes on what the owner wants to learn |
| Meals and groceries | Recipe photos, saved recipes or a recipe app; grocery order history in email; the household allergy list; a shopping-list app |
| Family and household admin | School and activity emails; the family calendar; forms and important documents folder (pointers only); renewal notices (licenses, passports, registrations) |
| Topic watch | Newsletters already subscribed to (email label); feed reader or saved articles; social accounts followed |
| Gifts and occasions | Birthdays in contacts and calendar; past gift orders in email; notes on people's interests; wish lists shared by family |
| Context Builder | The about-me profile; each bot's starter context; existing notes apps or vaults (Notion, Obsidian, Apple Notes, OneNote) |

## First Context Builder session
Before any domain interview, offer once (each card optional, one at a time, options to pick, free text allowed):
1. **Interests:** "What are you into outside work? Hobbies, topics, causes." This is a direct signal for the bot idea catalog and for themed names.
2. **Roles:** "Which roles matter to you right now?" (multi-select, for example parent, manager, side business owner, volunteer, student, caregiver). It tells you which bots fit and lets the dashboard group bots by role.
3. **How I think (optional, deeper):** big picture first or details first; options side by side, a recommendation, or room to think; where ideas show up. Preferences only, no labels the owner did not choose.
Save these in one short **Who I am** note, linked from the about-me profile and listed in index.md. Values, principles and intellectual influences are separate opt-in sections, asked only if the owner wants them, never inferred from files, never used to suggest bots unless the owner asks, and never put in feedback reports. Self-teachers may add the frameworks they use.

## Optional personality read
Offer once, after the basics, only if the owner is curious; never to quick experimenters unless they raise it. Say plainly: "This is an interview-based read from your own answers, not a scored test." Method: a short conversation, one card at a time, anchored on the Big Five (items adapted from the public-domain IPIP item pool, ipip.ori.org), plus light Enneagram, DISC and MBTI-style questions. Show the read back and let the owner correct it. Offer links to free tests the owner can take themselves, and say which ones need a sign-up or payment: Big Five (free, no sign-up, about 10 minutes): bigfive-test.com or openpsychometrics.org. Offer free versions of the other frameworks only after you have opened the page; if no free official version is confirmed, say so. Four-letter types are popular but weaker as science; treat any result as the owner's self-description, not a fact. **Keep the result only if the owner chooses** (a short section of Who I am). Use it for tone, humor, naming (starter-kit-naming) and suggestions only. Never infer personality from files.

## The read-when column
index.md has a **Read when** column: which kind of task should open which note (for example "writing tasks", "planning or decision tasks", "travel"). Fill it in as notes are created and confirm it with the owner. Bots read index.md first and open only the notes whose Read-when matches the task, which keeps reads small.

## Never-store and special items
The never-store list and the handling of loyalty numbers, tax IDs and passwords are in starter-kit-connectors-secrets. Loyalty numbers go in a plain "Travel and loyalty" note the owner fills in by pasting or photographing the list once. Offer the vault for business tax IDs and keep a pointer in the note.
