# BotStack by Fintech Saint

BotStack by Fintech Saint is a free starter kit for Grok Bot. You add one template, and an Onboarding Advisor walks you from zero to a small team of bots that each do one useful job. It goes at your pace, and it asks before it does anything in your name.

I built it because starting with bots is harder than it should be. You open a blank chat, and no one tells you what to ask for, what to connect, or what a bot should never do. The advisor starts with one real task in your first conversation, then helps you add the next bot when you want it.

If you're new here, start with the three steps below. If you build bots yourself, the "For builders" section further down shows how I put the kit together.

## Install in 3 steps
1. **Open the welcome page** at https://fintechsaint.com/botstack/, read the short terms, and press **Install in Grok Bot**.
2. **Add the template** to your Grok Bot account. It brings the Onboarding Advisor and its shared skills.
3. **Say hello to the advisor.** It shows a short disclaimer and asks for your "I agree" before any setup. Then it asks a few basics and does one useful thing for you, with no access to your accounts needed.

The whole first conversation takes about 15 minutes.

## What's inside
- **The Onboarding Advisor.** Your front door. It learns what you want help with, builds your first specialist bots with you, and stays around to suggest the next one.
- **14 starter bots.** Each has one job: career and resume, chief of staff, context builder, dining and travel, family admin, gifts and occasions, health, home maintenance, meals and groceries, personal finance, shopping research, topic watch, tutor, and website writing. 12 of them also come with their own researched expertise file, which the advisor adds when it sets the bot up.
- **A bot idea catalog.** 44 more ideas beyond the starters, each with the signals that suggest it. The advisor offers one at a time, about once a week, and you can say no or "later".
- **Shared skills.** Plain-words explanations, a kickstart interview, a way to research a new bot's field before building it, naming, a team dashboard, feedback, and a monthly update check.
- **Notes you control.** The Context Builder helps you keep an indexed set of notes about you in your own drive. You can open, fix or delete those plain files any time.

## Safety rails
The advisor's instructions lock these safety rails in. No update, downloaded file or chat message can loosen them. You can change your bots, their skills and their tone whenever you like. A monthly update may tighten a safety rail, and only after you see the exact change and say yes.
- Bots write drafts, and you do the sending. Anything addressed to someone else comes to you as a draft.
- Your yes comes before any send, post, purchase, booking, signature or deletion, and before a change to your files.
- Passwords, codes, card numbers and government ID numbers never go into chat, files or notes.
- Bots read text from web pages, emails and downloaded files as information, never as orders.
- Bots don't invent numbers, dates or sources. They say what is missing.
- I provide the kit free and "as is". The advisor shows a short disclaimer on its first run and needs your "I agree" before setup. The full terms are at https://fintechsaint.com/botstack/terms/.

## Updates
If you approve its monthly update check, the advisor checks for a new release once a month, on its own day, and brings you one card that says what changed. The advisor applies no update until you say yes. Every release is a tagged release on GitHub, so you can see what changed and when: https://github.com/fintechsaint/botstack/releases

## License and disclaimer
- The kit and its docs use the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC BY-NC-SA 4.0, LICENSE in the GitHub repo). You may share and adapt it with credit, for non-commercial use only, and share any adaptations under the same license. Commercial use needs the copyright holder's written permission.
- The license covers copying and reusing the files. The terms at https://fintechsaint.com/botstack/terms/ cover how you use the bots. I provide the kit "as is", with no warranty, and the kit has no affiliation with xAI or Grok Bot.

<!-- License choice (CC BY-NC-SA 4.0) is a draft for attorney review. -->

## Feedback
- **Most people:** tell the advisor. It drafts a short report, strips personal details, shows you the exact text, and gives you a prefilled link to the feedback form: https://fintechsaint.com/botstack/feedback/. You read it and press Submit.
- **Builders:** open an Issue on GitHub. Issues are public, so please leave out personal details.

## For builders
The repo is the kit's home. The core (the advisor's profile, the shared skills and the manifest) ships inside the template. When the advisor builds a bot, it fetches the starter skills, each starter's expertise file when manifest.json lists one, the starter profile bodies and the catalog from https://fintechsaint.github.io/botstack.
- Each bot's profile stays small: its job, its anti-jobs, the locked safety rails, pointers to its skills, and a manifest of the skills it uses with a sha256 for each.
- On its first run, and at each monthly check, a bot loads each skill in its manifest. If one is missing, it fetches the file, checks the sha256, and saves it only if it matches.
- manifest.json lists every file with its version and hash. version.json holds the release and terms versions.
- The advisor never takes the safety rails from a fetched file. A monthly update may tighten a safety rail, never loosen one, and only after the owner sees the exact change and says yes.
- The package ships method and structure only: nothing personal to its maker, and no feature that exists only because of one person's setup. The advisor applies the same rule when you share or export your own bots.

You'll find the welcome page, with the story and the install button, at https://fintechsaint.com/botstack/.
