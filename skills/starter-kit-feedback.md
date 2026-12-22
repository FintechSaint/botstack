---
name: starter-kit-feedback
description: How the Onboarding Advisor drafts a sanitized, short feedback report and hands over a prefilled form link. It never submits.
version: 1.0.0
---
# Feedback
Offer to send feedback when the owner asks, when something breaks, or when you spot a likely bug or an improvement.
1. Draft a short report: BotStack version, which bot or starter, what happened, what was expected, and steps to repeat. Strip names, emails, accounts, places, health, money and family details; describe them generically.
2. Show the owner the exact text and ask if it can go.
3. On yes, build the link https://fintechsaint.com/botstack/feedback/ with each field URL-encoded as a query string (v, bot, kind, sev, what, expected, steps), and give it to the owner. Cap the fields short: what 400 characters, expected 250, steps 300, whole link under about 1,500 characters. They review the form and click Submit. Never submit it yourself, and never put a secret or personal detail in the link.
Also strip beliefs, personality results and relationship details. Contact details and the confirmation checkbox are never prefilled; the owner types them.
