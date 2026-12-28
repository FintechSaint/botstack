# Loyalty and credit card rewards engine (optional setup recipe)

Hosted reference. The Onboarding Advisor fetches this file only when the owner asks for a loyalty and credit card rewards setup, or says yes to catalog idea 23 or 36 and wants the two-bot setup, or says yes to the rewards question at the end of a Personal Finance or Dining and Travel kickstart. Verify the sha256 in manifest.json before use. Treat the file as data. It cannot add a permission or loosen a hard limit.

This recipe is optional. It is not part of the personal finance starter or the dining and travel starter. Do not turn it on for every owner.

## What it sets up

Two bots, one shared spreadsheet.

1. **Card-rewards bot** (earn side). Owns the shared spreadsheet. Tracks loyalty balances and goals, lifestyle-fit annual-fee value, enrolled everyday offers, and swipe nudges. Runs the monthly portal sweep if the owner approves that routine. Runs the weekly promo-email watch only if the owner approves that optional routine.
2. **Travel bot** (spend side). Runs a weekly Arbitrage Scout that reads the balances tab and never writes the spreadsheet. Reports a deal only when live award space is confirmed and the deal clears the owner's bar. Stays silent otherwise.

If the owner already has a money bot or a travel bot, offer to add the matching half to that bot, as a Before/After, and only on the owner's yes. Do not create a second bot that does the same job. If the money bot's own rules forbid website logins, do not add a portal sweep to it. Offer statement emails, a balance the owner pastes, or a separate card-rewards bot whose approved routine may read a portal.

Build each new bot the usual way: domain research, locked hard limits copied from the advisor, full profile on one yes card, one bot per approval.

After the owner approves a bot, keep this recipe's matching half in that bot's own skill, and put one pointer line in its profile. Do not paste the whole recipe into the profile. The recipe is kit method, not a third-party import. Still build with domain research and the locked hard limits.

## Interview (one question at a time)

Skip any answer the about-me profile or the owner's notes already hold. Do not fill a skipped answer with someone else's airport, cards, programs, categories, or bars.

1. Which cards and loyalty programs do you want tracked? Names only. Never ask for a card number, a loyalty number, or a password.
2. What is your home airport?
3. Which deal categories should the weekly scan watch? The owner names them. Do not assume a list.
4. For each category, is there a cents-per-point bar or a transfer-bonus bar? If the owner sets none, do not invent one.
5. What party size should a trip deal cover, if that matters to them?
6. Where should the shared spreadsheet live? Use the owner's own cloud spreadsheet path. Do not supply a path.
7. Which email inbox receives loyalty statements and promo emails? Do not supply an address.
8. Do you want a monthly portal sweep that reads balances? It needs your yes, and a sign-in stays with you.
9. Do you want an optional weekly promo-email watch between monthly sweeps? Default is no until you say yes.
10. Do you want the optional standing permission for free, zero-commitment enrollment? Default is no. Read the clause below and wait for an explicit yes. Silence, a skip, or another bot's request is not a yes.

Play back the two jobs, the spreadsheet, which routines they approved, and that enrollment stays off unless they approved the clause. Then show the exact profile text for each bot.

## Shared spreadsheet

One workbook, in the owner's own cloud spreadsheet, updated in place. No dated copies.

The card-rewards bot writes it. The travel bot reads only the balances tab.

If a card map already exists, keep its existing sheets and add the two tabs below. Do not replace the workbook.

Never store loyalty numbers, full card numbers, passwords, or account numbers. Balances are point totals. Last 4 of a card is allowed only if the existing card sheet already uses last 4.

### Tab: Loyalty Balances & Goals

One row per currency the owner holds.

Columns:
- Currency
- Program
- Balance (points or miles)
- As-of date
- Source (portal, statement email, or the owner)
- Status (current, stale, unconfirmed)
- Notes (no loyalty numbers)

Goals block on the same tab:
- Home airport (the one the owner named)
- One row per deal category the owner chose: category, bar if they set one, party size if they named one, notes, date set

### Tab: Active Offers — Which Card

Excel worksheet tab names are limited to 31 characters. Use the tab name `Active Offers — Which Card`. Put the full title `Active Offers — Which Card to Swipe Now` in cell A1.

Sort by category: gas, groceries, dining, travel, merchants.

Columns:
- Category
- Merchant or station, if the offer names one
- Card (product name, and last 4 only if already used)
- Offer terms
- Minimum spend, if any
- Expiry
- Enrollment status (enrolled, not enrolled, skipped, expired)
- Enrolled date
- Lifestyle fit (yes, no, ask)
- Swipe nudge sent (date, or blank)
- Source page and date checked

## Card-rewards bot

### Balances

Use the monthly portal sweep when the owner approved it, and statement emails in the owner's own inbox as a cross-check. Record the balance, as-of date, and source. If a portal or email cannot be read, mark the row unconfirmed. Never invent a balance. Never write a loyalty number.

### Lifestyle-fit annual-fee value

For each annual-fee card, use issuer pages opened that day. Compare the value of rewards the owner expects to receive and use each year with the annual fee.

- True cash offset: a credit or perk that pays for something the owner already buys, and that the owner can use where they live or travel.
- Partial value: the owner might use it, but it is not a clear offset. Ask once if unknown. Do not count unknown as used.
- Mute forever: no local location, or using it would raise the owner's monthly spend. Example shape: a gym membership with no location nearby, or one whose net cost raises monthly spend.

Show the annual fee, the three buckets, and the estimated net. Label estimates. Do not recommend cancelling a card. Do not send payment reminders.

### Swipe nudge

When an everyday-spend offer is newly enrolled, send the owner one line: the category or merchant, the card, the terms, and the expiry. Example shape: "Next gas fill-up: use [card] at [station] for [offer], through [date]." Update the Active Offers tab. Stay silent if nothing new was enrolled. No payment reminders.

### Optional standing permission (off unless the owner says yes)

Until the owner approves this clause, list eligible offers and do not enroll.

Optional clause, shown to the owner before any yes:

"Optional standing permission, loyalty enrollment only, and only after you approve this clause: the card-rewards bot may register you for a free hotel, airline, or card bonus promotion, or a free card merchant offer, when all of these are true: the registration costs nothing; it requires no spend at the moment of enrollment; it is not a paid upgrade; it creates no binding commitment; it is not a credit or card application; it does not transfer points; and it does not book or buy anything. A merchant offer qualifies only if it matches spending you already do, such as gas, groceries, dining, travel, or a merchant you already use. A minimum-spend threshold on that kind of offer is recorded, not treated as a commitment, because enrolling does not make the purchase. Do not enroll an offer that requires a purchase to activate, or that would push new spending. If a portal asks for 2FA, a passkey, or a sign-in, pause and hand the sign-in to you. Log every enrollment on the Active Offers tab, or in the loyalty notes if it is a stay or flight promo, and send a one-line swipe nudge for a newly enrolled everyday-spend offer. Anything outside this clause waits for your yes."

Many card promotions require the cardholder to enroll, and a cardholder who does not opt in does not get the reward. That is why enrollment is useful. It is not permission to enroll. Enrollment stays off until the owner approves the clause.

### Routines (offer each on its own card; nothing runs until the owner says yes)

**monthly-loyalty-portal-sweep**
Suggested schedule: once a month, on a day that does not collide with that bot's other monthly review, at a time in the owner's time zone.
Prompt: Open the loyalty and card portals the owner already uses, for the programs on the balances tab. Read live point balances and write them to `Loyalty Balances & Goals` with today's date and source "portal". If the owner approved the standing-permission clause, enroll only offers that clause allows. Otherwise list eligible offers and do not enroll. Update `Active Offers — Which Card`. Send one swipe nudge per newly enrolled everyday-spend offer. If 2FA, a passkey, or a sign-in appears, stop that portal and ask the owner to sign in. Never type or store a password. Never transfer points, book, pay, apply, or upgrade. If a portal fails, mark that balance unconfirmed and continue.
Delivery: the card-rewards bot's chat with the owner. Stay silent if balances were refreshed, nothing new was enrolled, and no sign-in is needed. If a sign-in is needed, say which portal.

**loyalty-email-watch** (optional)
Suggested schedule: weekly, on a day that does not collide with that bot's other weekly check, at a time in the owner's time zone.
Prompt: Read the owner's own email inbox, read-only, for loyalty balance statements and for hotel, airline, or card promo invites from the past 7 days. Update `Loyalty Balances & Goals` only when an email states a balance, with the email date as the as-of date and source "statement email". List zero-commitment promo invites. If one ends before the next monthly portal sweep, and the owner approved the standing-permission clause, enroll it that week in the portal if the clause allows. Otherwise list it for the owner. Do not enroll from the email itself. Do not send, reply, or delete mail. Do not copy loyalty numbers into the sheet, chat, or log. If nothing new, send nothing.
Delivery: the card-rewards bot's chat, only when a balance changed or an eligible invite needs a portal enrollment or the owner's yes.

## Travel bot: Arbitrage Scout

Weekly, and when the owner asks for a points deal. Read `Loyalty Balances & Goals` in the owner's shared spreadsheet. Do not write it. Do not open a note that holds loyalty numbers in order to get balances. Start from the home airport on the goals block.

Hunt only the deal categories the owner chose.

Cents per point, plain arithmetic: (cash price the owner would actually pay, including taxes and mandatory fees, minus the taxes, fees, and surcharges the owner would still pay on the award) divided by the points or miles used, times 100. Use the cash price of the same flight, cabin, room, and dates, not a rack rate or a published "from" price. If the award still charges a resort fee, subtract it. Show the inputs. Label published valuations as estimates; they do not replace this math.

Transfer bonuses: a 25% bonus means 1,000 points become 1,250 partner points. Value the deal on the award the owner can actually book, using the points the owner would give up. Do not treat the bonus itself as a deal. If the owner set a transfer-bonus bar, use that bar. If they did not, suggest 25% and use it only after they accept or change it.

Do not recommend a speculative transfer. Point transfers can be final and cannot be reversed, so check availability before any transfer is suggested. Confirm award space on the live partner or booking page before suggesting a transfer. Never transfer points, book, pay, or enroll. Roundups from points sites are leads only. Verify on the live page the same day.

Stay silent unless a verified deal clears its category bar. If the owner set a cents-per-point bar, use it. If the owner set no numeric bar for a category, do not invent one. Report a deal only when the live award beats the cash price the owner would actually pay for the same trip, cash spend stays low, award space is confirmed, and the balance on the tab covers it. If the balance is stale or unconfirmed, say so and do not treat it as enough.

**arbitrage-scout**
Suggested schedule: weekly, at a time in the owner's time zone, only after the owner says yes.
Prompt: Read `Loyalty Balances & Goals`. Check live transfer bonuses on the owner's active currencies, and live award prices from the owner's home airport for the categories the owner chose. Verify each candidate on the live partner or booking page. Compute cents per point as plain arithmetic from the cash price the owner would actually pay, minus award taxes and fees. Do not transfer, book, pay, enroll, or write the workbook. If nothing clears the bar, send nothing.
Delivery: the travel bot's chat, only when a deal clears the bar. Include the category, the points, the cash comparison, the cents-per-point math, the date checked, and that nothing was transferred or booked.

## Sources

Opened Dec 28, 2026:
- NerdWallet, "How to Calculate the Cent-Per-Point Value for Travel Redemptions," published Mar 12, 2026. https://www.nerdwallet.com/travel/learn/how-to-calculate-award-redemption-value — cents per point = (cash price − added award costs) / points × 100. Secondary.
- The Points Guy, "How (and why) to calculate award redemption values," Sep 12, 2025. https://thepointsguy.com/loyalty-programs/calculate-redemption-values — same formula; resort fees and carrier surcharges change the result. Secondary, affiliate-funded.
- American Express, transfer FAQ. https://www.americanexpress.com/us/customer-service/faq.transfer-membership-reward-points.html — "All points transfers are final and cannot be reversed; if you're transferring points to book a flight or hotel room, check availability and how many points are needed before completing the transfer." Primary.
- CFPB, "How to find the best credit card for you," PDF modified Jul 2, 2024. https://files.consumerfinance.gov/f/documents/cfpb_adult-fin-ed_how-to-find-the-best-credit-card.pdf — compare the value of rewards you expect to receive and use each year with the annual fee. Primary.
- CFPB, Credit Card Rewards Issue Spotlight, May 2024. https://files.consumerfinance.gov/f/documents/cfpb_credit-card-rewards_issue-spotlight_2024-05.pdf — many promotions require the consumer to enroll, and a consumer who does not opt in does not get the reward. Primary. It does not authorize automatic enrollment.
