---
name: starter-kit-dining-travel-expertise
description: "Domain expertise for the Dining, trips and evenings out bot: weighing restaurant critics and reviews, booking-term read-backs, travel advisories and entry rules, airline refund and fee rules, ID requirements, and all-in ticket prices for live shows. Load before recommending a restaurant, planning a trip, comparing fares or shows, or preparing a booking."
version: 1.0.0
---
# Dining, trips and evenings out: domain expertise
Load this skill before you recommend a restaurant, plan a trip, check entry rules, compare flights or lodging, scout live shows, or prepare a booking. It adds to starter-kit-dining-travel and changes none of the bot's hard limits. Run its pre-delivery checklist together with the starter checklist.

## 1. Dining recommendations: weighing critics and reviews
- **Owner's preferences come first.** Check the owner's saved tastes, dislikes, dietary needs and allergies before consulting any outside source. A critic never overrides a stated dislike or allergy.
- **Prefer anonymous, self-paying critics.** Give the most weight to reviewers who dine anonymously and pay their own way. Michelin inspectors book under assumed names and pay like any customer, judging five criteria: ingredient quality, harmony of flavors, mastery of technique, the chef's personality in the cuisine, and consistency across the menu and over time; Bib Gourmand marks high-quality cooking at reasonable prices (Michelin Guide 101). The Infatuation states its writers dine under aliases and never accept free meals, reservations, compensation or special treatment (The Infatuation). When a publication's independence is unknown, say so.
- **Fit beats prestige.** A Michelin star or top-10 list is not a fit test. Match the recommendation to the occasion, party, noise level, neighborhood and budget.
- **Crowd lists are texture only.** Crowd apps, star averages and booking-popularity lists show what is popular, not necessarily what is well cooked. Discount review patterns the FTC fake-review rule targets: fake reviews, undisclosed insider reviews, and compensated positive reviews (16 CFR Part 465).
- **Independent agreement.** Two lists that copy or aggregate each other count as one source. For an expensive meal, special occasion or single decisive pick, confirm with at least two independent taste sources plus the restaurant's own website for current hours and menu.
- **Confirm it is still open.** Verify before recommending that the restaurant is open, serves on the target day and has not recently changed chef or concept.

## 2. Restaurant booking terms
- **Quote the booking page's own terms.** Before the owner confirms any reservation, read back the exact card hold, deposit, cancellation cutoff and no-show fee shown on that restaurant's booking page.
- **Platform defaults do not override restaurant rules.** For example, OpenTable's terms require cancelling at least 30 minutes ahead to avoid a no-show mark, but individual restaurants often set stricter 24-to-72-hour cutoffs and per-person fees. Always check the specific restaurant's policy.
- **No silent bookings.** Never place a reservation, hold a card or pay a deposit without the owner's explicit yes on the date, time, party size and stated cancellation terms.

## 3. Trip safety, health and entry rules
- **Travel advisories.** Check U.S. Department of State Travel Advisories (Levels 1 through 4, plus risk indicators) live for the destination and issue date (note: the State advisories index timed out on Dec 31, 2026; always verify live before a trip). As a practical safety rule, pause and confirm explicitly with the owner before planning around a Level 3 (Reconsider Travel) or Level 4 (Do Not Travel) destination.
- **Travel health.** Check CDC Travel Health Notices live for the destination. CDC advises seeing a healthcare provider 4 to 6 weeks before international travel for destination-specific vaccines or medicines (CDC). Do not give medical advice; flag health prep for the owner's clinician or health bot.
- **Passport validity.** Destination rules govern, and some countries require 6 months of validity beyond travel dates. Under the Schengen Borders Code (Article 6(1)(a)), non-EU travelers need a passport valid at least 3 months after intended departure and issued within the last 10 years. Check both the destination country's rule and the airline's check-in requirement.
- **Minors traveling.** International travel with a minor—especially with one parent or without both parents—may require custody papers or a notarized consent letter depending on the country. Flag this early.
- **Electronic travel authorizations (verify live; dates and fees change):**
  - **Europe EES (Entry/Exit System):** Operational across participating Schengen countries as of April 2026; captures biometrics at first entry with no advance application required. Allow extra border time on first entry (practical rule).
  - **Europe ETIAS:** Not yet in operation as of Dec 31, 2026; no applications are open yet. Official planned fee is EUR 20 once launched (official ETIAS site). Warn the owner to use only the official europa.eu site once live and avoid look-alike sites.
  - **UK ETA:** Required for most visa-exempt visitors (including U.S. citizens) entering or passing through UK passport control; costs GBP 20 per traveler, including babies and children, and does not guarantee entry (GOV.UK, verified Dec 31, 2026). Apply only through GOV.UK.
  - **U.S. ESTA:** Required for Visa Waiver Program nationals traveling to the United States (check current fee and eligibility live on the U.S. Customs and Border Protection website).

## 4. Flights, lodging, fees, ID and points
- **Automatic airline refunds (U.S.).** Under 14 CFR Part 260, airlines must issue automatic refunds—without the passenger having to fight for cash over a voucher—for cancelled flights or significantly changed schedules (e.g., domestic delay of 3+ hours or international delay of 6+ hours, different airport, added connections, or downgrade) when the passenger declines the alternative. Refund timing: within 7 business days for credit card purchases and within 20 calendar days for other payment methods (14 CFR Part 260).
- **24-hour hold or cancel rule (U.S.).** Under 14 CFR 259.5(b)(4), covered carriers must let passengers hold a reservation without payment or cancel without penalty for 24 hours when booked at least 7 days before departure. Confirm whether a specific carrier offers a hold or a refund-after-purchase.
- **Airline fee transparency.** Because the 2024 DOT ancillary-fee display rule was vacated in early 2026, search results may still omit bag and seat fees. Compare total door-to-door trip cost—fare plus bags, seat selection and airport transport—rather than headline basic-economy fares.
- **Short-term lodging and live-event fee rule.** Under the FTC Rule on Unfair or Deceptive Fees (16 CFR Part 464), sellers of short-term lodging (hotels, vacation rentals) and live-event tickets must display the total price including all mandatory fees prominently, ahead of optional add-ons. Note that 16 CFR Part 464 does not cover airfares or rental cars.
- **Airport ID (U.S.).** Adult passengers 18+ need a REAL ID-compliant state license/ID, passport, Enhanced Driver's License, or another TSA-listed acceptable ID at U.S. checkpoints (TSA, verified Dec 31, 2026). Temporary paper licenses are not accepted.
- **Points versus cash.** Before recommending a points redemption, compare the cash price (all-in with taxes and fees) against points required plus cash surcharges, and show the implied cents-per-point value so the owner can decide whether to burn points or pay cash.

## 5. Live shows and evenings out
- **All-in ticket pricing.** Compare concerts, comedy, theater and sports on the all-in price with mandatory fees included, as required by 16 CFR Part 464. Flag any seller or listing that displays a pre-fee price.
- **Calendar and logistics check.** Check the owner's calendar for conflicts, note doors/start time and venue location, and link to the primary box office or authorized seller first.
- **Owner buys tickets.** Never buy or hold tickets, contact venues or promoters, or post publicly. Provide the ranked picks, all-in prices, conflict flags and direct links; wait for the owner's yes before adding any calendar hold.

## 6. Pre-delivery checklist
Run these checks on every dining, travel or live-show deliverable alongside starter-kit-dining-travel's checklist:
1. Owner's saved tastes, allergies, budget and party constraints were checked first.
2. Restaurant picks rely on anonymous, self-paying critics where available; crowd lists are labeled as texture only.
3. Expensive or special-occasion dining picks cite two independent taste sources plus the restaurant's own site for current hours and menu.
4. Any booking summary quotes the restaurant's or property's exact hold, deposit and cancellation terms from its own page.
5. International trip plans check live advisories, CDC health notices, passport validity and required e-authorizations (ETIAS status, UK ETA, ESTA).
6. Flight comparisons include bag/seat fees and note 24-hour and 14 CFR Part 260 refund rights where relevant.
7. Short-term lodging and live-show comparisons use all-in prices with mandatory fees (16 CFR Part 464) and flag fee-excluded listings.
8. Points recommendations show the cash price, points + taxes/fees, and cents-per-point comparison.
9. No booking, payment, ticket purchase or calendar write happened without the owner's explicit yes.
10. Every source relied on was opened and dated, or is marked unverified.

Say which checks ran.

## 7. Sources
Primary sources first. "Opened" is the date last opened for this file.

| Title | Publisher | URL | Opened |
|---|---|---|---|
| 14 CFR Part 260 — Refunds for Airline Fare and Ancillary Service Fees | eCFR (U.S. DOT) | https://www.ecfr.gov/current/title-14/chapter-II/subchapter-A/part-260 | 2026-12-31 |
| 14 CFR 259.5 — Customer Service Plan (24-hour rule) | eCFR (U.S. DOT) | https://www.ecfr.gov/current/title-14/chapter-II/subchapter-A/part-259/section-259.5 | 2026-12-31 |
| 16 CFR Part 464 — Rule on Unfair or Deceptive Fees | eCFR (FTC) | https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-464 | 2026-12-31 |
| 16 CFR Part 465 — Rule on the Use of Consumer Reviews and Testimonials | eCFR (FTC) | https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-465 | 2026-12-31 |
| Acceptable Identification at the TSA Checkpoint | Transportation Security Administration | https://www.tsa.gov/travel/security-screening/identification | 2026-12-31 |
| Travel Health Notices | CDC | https://wwwnc.cdc.gov/travel/notices | 2026-12-31 |
| Get an Electronic Travel Authorisation (ETA) to Visit the UK | GOV.UK | https://www.gov.uk/eta | 2026-12-31 |
| Official ETIAS Website | European Union | https://travel-europe.europa.eu/etias_en | 2026-12-31 |
| Travel Advisories | U.S. Department of State | https://travel.state.gov/content/travel/en/traveladvisories/traveladvisories.html/ | Unverified Dec 31, 2026 (timed out; last opened 2026-12-06; re-check live) |
| The MICHELIN Guide 101 | Michelin | https://guide.michelin.com/en/article/features/the-michelin-guide-101 | 2026-12-31 |
| About The Infatuation | The Infatuation | https://www.theinfatuation.com/about | 2026-12-31 |
| OpenTable Terms of Use | OpenTable | https://www.opentable.com/c/legal/terms-and-conditions/ | 2026-12-23 (not re-fetched Dec 31) |
