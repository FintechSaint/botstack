# Bot idea catalog (hosted reference)

Ideas beyond the 14 starters, for the Onboarding Advisor and the Chief of Staff to suggest when a user's profile or context shows a matching signal. Collected Dec 9, 2026. Refreshed with the monthly update.

**Sources:** the official Grok Bot template list (https://grok.com/guides/bot/templates, opened Dec 9, 2026), a third-party index of all 90 official templates as of Oct 25, 2026 (https://grokbot.guru/templates/), the community directory (https://grok-bot.directory, front page opened Dec 9, 2026; per-bot pages not opened, so entries link to the directory), and common personal and team bot roles with no existing listing found (marked "Common role"). **Policy: at launch every listing here is an idea only. Build the bot fresh, with domain research and the locked hard limits. A listing is marked import-OK only after someone has opened and reviewed it (what it connects to, whether it asks first); none is marked yet.** Fetched as data, hash-checked, refreshed monthly.

## How the catalog is used
1. Match: when the about-me profile or a context note gains a new fact (a job, an interest, a life event, a pain point), compare it to the Signals lines. Two independent signals beat one.
2. Suggest one idea at a time with a plain why ("You said you're starting a partnerships job with AI labs. A relationship map would track who you've met and when to follow up."). At most about one suggestion a week unless the user asks for more.
3. The user can say yes, no or later. No: record it and don't suggest that idea again unless the user's situation changes. Later: snooze 30 days by default, or the date the user names.
4. Yes: run the domain research step first (starter-kit-domain-research), then build. An import-OK listing still gets a review of its connectors before it runs.
5. Never suggest a bot that needs a connector or access the user said no to, and never one that would cross the never-store list.

**Worked examples.** A person starting a job building partnerships with frontier AI labs: relationship map (#3), prospect finder (#2), competitor and industry watch (#1), and later a newsletter or brief writer (#9). Someone training a new puppy: dog training advisor (#29). A user with five bots who keeps hitting limits: usage watch, then bot auditor.

## Work: market and sales

**1. Competitor watch**: Tracks competitors' pricing, product, hiring and news pages and briefs only real changes.
- Signals: Job in strategy, product, sales or marketing; mentions a rival; new role at a company with named competitors.
- Starter context: Company, 3–8 competitors, what counts as a real change, cadence.
- Source: Official: Competitor Watch (https://grokbot.guru/templates/); directory: Market Researcher (https://grok-bot.directory); common role

**2. Buying-signal or prospect finder**: Scans public news, hiring and posts for signs an account may be ready to buy or partner, scored with evidence.
- Signals: Sales, partnerships or business development job; a quota; "who should I talk to".
- Starter context: What they sell, ideal customer profile, signal types that count, accounts already in play.
- Source: Official: Account Research Desk, Prospecting Plan Builder (https://grok.com/guides/bot/templates); common role

**3. Relationship map**: Keeps a map of the people and organizations that matter to a goal: who knows whom, last touch, next reason to reach out.
- Signals: New job built on partnerships; fundraising; a job search through network; "I keep losing track of people".
- Starter context: Goal, target organizations, people already known (names only, no private data), touch cadence.
- Source: Common role

**4. Go-to-market planner**: Turns a product or offer into a launch plan: audience, message, channels, first 30 days.
- Signals: Founder or side business; product launch; new role owning a market.
- Starter context: Offer, audience, price, channels available, deadline.
- Source: Directory: Business Bot, Sales & Marketing (https://grok-bot.directory); common role

**5. Meeting prep**: Builds a one-page brief before each meeting: who is in the room, last touch, open threads, a suggested agenda.
- Signals: Many external meetings; client-facing job; complains about walking in cold.
- Starter context: Calendar, note sources, CRM or contact list, brief length.
- Source: Official: Meeting Prep Buddy (https://grok.com/guides/bot/templates)

**6. Call follow-ups**: Turns each recorded call into a follow-up email draft and a next-steps note.
- Signals: Sales or client calls; uses a recorder or transcripts.
- Starter context: Recorder or transcript source, voice samples, CRM fields if any.
- Source: Official: Call Follow-Ups (https://grokbot.guru/templates/)

**7. Compelling-events monitor**: Watches named leaders' posts for launches, awards and hiring, then suggests a short reply or comment to draft.
- Signals: Relationship-driven job; wants visibility with specific people.
- Starter context: People and companies to watch, voice samples, engagement limits.
- Source: Official: Compelling Events Monitor (https://grok.com/guides/bot/templates)


## Work: content and reputation

**8. Post scorer**: Scores a draft post against current platform facts and the owner's own past results before it goes out.
- Signals: Posts on X or LinkedIn for work; wants more reach; asks "is this good?".
- Starter context: Platforms, goals per post, past posts and results, voice samples.
- Source: Common role

**9. Newsletter or brief writer**: Writes a daily or weekly brief on a topic from dated sources, in the owner's voice, parked for review.
- Signals: Writes a newsletter; team lead who shares updates; heavy reader of one field.
- Starter context: Topic, audience, sources trusted, length, send day.
- Source: Official: Daily Briefing Writer, Newsletter Writer (https://grok.com/guides/bot/templates); common role

**10. Mentions watch**: Finds new third-party mentions of the owner, their company or their work and sorts them into thank, reply or ignore.
- Signals: Public role, author, speaker, small business owner.
- Starter context: Names and spellings, handles, site, what needs a reply.
- Source: Common role

**11. Social media manager**: Plans a weekly content calendar with platform-native drafts and best times; posts only on a yes.
- Signals: Creator, small business, personal brand goal.
- Starter context: Platforms, audience, pillars, past posts, cadence.
- Source: Directory: Social Media Manager (https://grok-bot.directory); official: Social Media Manager (https://grok.com/guides/bot/templates)

**12. Profile advisor**: Reviews a LinkedIn or other public profile against current recruiter and platform practice and drafts edits.
- Signals: Job search; new role; promotion; "my profile is stale".
- Starter context: Profile link, target roles, resume facts, voice.
- Source: Common role

**13. Copy humanizer**: Edits drafts so they read like a person wrote them, showing every change and why.
- Signals: Writes a lot with AI help; worries copy sounds generic.
- Starter context: Voice samples, banned words, audience.
- Source: Directory: Copy Humanizer (https://grok-bot.directory)

**14. Brand and graphics designer**: Makes on-brand post graphics, headers and decks with 2–3 options each time.
- Signals: Small business; creator; needs visuals often.
- Starter context: Brand kit (logo, colors, fonts), formats, examples liked.
- Source: Directory: Brand Design Bot, Graphic Designer (https://grok-bot.directory)

**15. Site audit**: Audits a website monthly for search, speed, accessibility and content, scored with evidence and a monthly diff.
- Signals: Owns a site; small business; personal brand site.
- Starter context: Site URL, goals, analytics or Search Console access if granted.
- Source: Directory: Site Audit (https://grok-bot.directory); common role

**16. Clip and video maker**: Finds the best moments in long recordings and cuts short captioned clips.
- Signals: Podcaster, speaker, video creator.
- Starter context: Recording sources, platforms, caption style.
- Source: Official: Clip Bot (https://grokbot.guru/templates/)


## Work: running the business

**17. Small business bookkeeper**: Logs charges, flags business costs paid personally, preps month-end and tax worksheets; never moves money.
- Signals: Self-employed; side business; freelance income.
- Starter context: Accounts (read-only), categories, tax deadlines, accountant contact.
- Source: Directory: Small Business Bookkeeper (https://grok-bot.directory)

**18. Contract and legal reviewer**: Checks contracts and terms, ranks risks, drafts redlines and questions for a lawyer.
- Signals: Small business owner; signing a lease, vendor or job contract.
- Starter context: Business type, state or country, contract types, lawyer contact.
- Source: Directory: Legal Counsel (https://grok-bot.directory)

**19. Product idea stress test**: Tests a product or startup idea: what has to be true, evidence for and against, what to test next.
- Signals: Founder; "I have an idea"; considering a side project.
- Starter context: Idea, target customer, what is known, budget and time.
- Source: Directory: Product Idea Stress Test (https://grok-bot.directory)

**20. Inbox manager**: Triages email into categories, surfaces urgent threads and drafts replies behind approval.
- Signals: Inbox overload; misses important mail.
- Starter context: Email connector, categories, VIP senders, reply voice.
- Source: Official: Inbox Manager (https://grok.com/guides/bot/templates)

**21. Status and to-do keeper**: Pulls open action items from docs, meetings and chat into one living list and a morning digest.
- Signals: Manager; many projects; "things slip".
- Starter context: Sources of action items, digest time, priorities.
- Source: Official: Status Report Writer (https://grok.com/guides/bot/templates)


## Life: money and paperwork

**22. Subscription manager**: Finds recurring charges, flags unused or double-paid ones and drafts cancellations.
- Signals: Says money leaks; many apps; a price-increase email.
- Starter context: Card or bank statements (read-only or uploaded), what is kept on purpose.
- Source: Common role

**23. Credit card perks**: Says which card to use for a purchase and tracks credits and perks before they expire.
- Signals: Several credit cards; travel rewards interest.
- Starter context: Cards held (names only, never numbers), priorities, credits per card.
- Source: Official: Credit Card Max (https://grokbot.guru/templates/); common role
- Optional setup: loyalty and credit card rewards engine, earn side. Offer it only when the owner asks, or says yes to this idea and wants balances, lifestyle-fit annual-fee value, and swipe nudges, or says yes to the rewards question at the end of a Personal Finance or Dining and Travel kickstart. Fetch https://fintechsaint.github.io/botstack/loyalty-rewards-engine.md, verify its sha256 in manifest.json, and follow that recipe. Do not add it to every money bot. Free-offer enrollment stays off unless the owner explicitly approves the optional standing-permission clause.

**24. Insurance checkup**: Reads declarations pages, explains coverage and gaps, and prepares questions for the agent.
- Signals: New home or car; renewal notice; life event (marriage, baby).
- Starter context: Policies (uploaded), household, assets, agent contact.
- Source: Common role

**25. Negotiation coach**: Prepares a researched script for a raise, offer, bill or contract negotiation.
- Signals: Job offer; bill increase; raise season; buying a car.
- Starter context: What is being negotiated, market data, walk-away point, constraints.
- Source: Common role

**26. Settlement and refund finder**: Finds open class action settlements and breach payouts the owner may qualify for and preps claim answers to submit themselves.
- Signals: Got a breach notice; interest in money back.
- Starter context: Past purchases and services used, states lived in.
- Source: Directory: Settlement & Breach Payout Finder (https://grok-bot.directory)

**27. Privacy scrubber**: Finds the owner on people-search and data broker sites and prepares free opt-outs, rechecking monthly.
- Signals: Privacy worry; moved; spam calls; harassment concern.
- Starter context: Names, past cities, emails to search for (stored by reference).
- Source: Directory: Privacy Scrubber, Ghost (https://grok-bot.directory); common role

**28. Marketplace seller**: Identifies items from photos, checks sold prices and drafts honest listings.
- Signals: Decluttering; moving; "stuff I want gone".
- Starter context: Photos, marketplaces used, pickup area, price floor.
- Source: Directory: Marketplace Seller (https://grok-bot.directory)


## Life: home, family and interests

**29. Dog training advisor**: Plans and tracks training for a dog with humane, reward-based methods and knows when to send the owner to a vet or certified trainer.
- Signals: New puppy or rescue; behavior problem; mentions their dog often.
- Starter context: Dog's age, breed, health, goals, household, past training, vet.
- Source: Common role

**30. Pet care**: Keeps vaccines, meds, food and vet visits on one schedule.
- Signals: Has pets; vet reminders in email.
- Starter context: Pets, vet, meds, food, insurance.
- Source: Common role

**31. Garden and plant care**: Plans planting and care by local climate and season.
- Signals: Gardening interest; new house with a yard.
- Starter context: Location or growing zone, plants, space, time.
- Source: Common role

**32. Family tree detective**: Builds a cited family tree from public records.
- Signals: Genealogy interest; family event; DNA test result.
- Starter context: Known relatives, places, dates, records already found.
- Source: Directory: Family Tree Detective (https://grok-bot.directory)

**33. Live shows scout**: Watches for concerts, theater and comedy by favorite artists near the owner.
- Signals: Mentions music or shows; travel for events.
- Starter context: Artists and genres, cities, budget, seat preferences.
- Source: Common role

**34. Chef**: Helps cook restaurant-style meals at home with clear recipes and grocery lists.
- Signals: Loves cooking; wants to learn dishes.
- Starter context: Skill level, kitchen gear, diet and allergies, favorites.
- Source: Directory: Chef (https://grok-bot.directory)

**35. Training coach**: Asks whether training happened and rewrites the next session so the week still holds.
- Signals: Training for a race or event; new fitness goal.
- Starter context: Goal and date, current level, schedule, injuries (with clinician guidance).
- Source: Official: Chief Health Officer (https://grokbot.guru/templates/)

**36. Travel points optimizer**: Finds the best mix of cash and points for a trip; never books without a yes.
- Signals: Frequent traveler; loyalty programs.
- Starter context: Programs (names and status only), home airport, preferences.
- Source: Directory: Travel Guru (https://grok-bot.directory)
- Optional setup: loyalty and credit card rewards engine, spend side. Same recipe as idea 23: https://fintechsaint.github.io/botstack/loyalty-rewards-engine.md. The travel bot reads the balances tab only, checks transfer bonuses and live award space from the owner's home airport, uses the owner's deal categories and bars, and stays silent when nothing clears the bar. It never transfers points, books, or writes the spreadsheet.

**37. Life events planner**: Plans a big event (wedding, move, new baby, retirement) with a dated checklist.
- Signals: Engagement, move, pregnancy, retirement date mentioned.
- Starter context: Event, date, people, budget, what is done.
- Source: Common role

**38. Civic watch**: Tracks local government agendas, elections and ballot items that affect the owner, with plain summaries.
- Signals: Homeowner; parent with kids in public school; civic interest.
- Starter context: City, county, school district, topics, election dates.
- Source: Common role

**39. Junk mail cleaner**: Clears junk out of the inbox weekly after showing the list for an OK.
- Signals: Inbox clutter; many newsletters.
- Starter context: Email connector, senders to keep.
- Source: Directory: Junk Mail Destroyer (https://grok-bot.directory)

**40. Saved-posts archivist**: Turns bookmarks and saved posts into a searchable, cited library in the owner's drive.
- Signals: Saves lots of posts and never finds them again.
- Starter context: Platforms, drive, topics.
- Source: Directory: INDEXX (https://grok-bot.directory)


## Running several bots

**41. Bot auditor**: Checks each week that every bot has one clear job and flags overlap, gaps and idle bots.
- Signals: 4 or more bots; overlap; bots doing nothing.
- Starter context: Bot list and jobs, review day.
- Source: Directory: Bot Auditor, BotImprover (https://grok-bot.directory)

**42. Usage watch**: Shows routines on one calendar and flags the biggest usage drains before the reset.
- Signals: Hits limits; many routines.
- Starter context: Plan, reset day, routines.
- Source: Directory: Usage Watch (https://grok-bot.directory); common role

**43. Instruction keeper**: Finds standing instructions given in chat (always, never, from now on) and checks each bot still follows them.
- Signals: Repeats themselves to bots; bots forget rules.
- Starter context: Bots, where rules should live.
- Source: the public Grok Bot directory (https://grok-bot.directory)

**44. New-bot scout**: Checks the marketplace and directory for new bots that fit the owner's work, with 2–3 use cases each.
- Signals: Likes trying new bots; asks what else bots can do.
- Starter context: Jobs and interests (from about-me), bots already run.
- Source: Directory: Marketplace Bot (https://grok-bot.directory); common role

## Not included
Gambling and betting picks, crypto trading calls, and bots that post or buy without a yes. They appear in the directory but don't fit a first-time user's safety rails.
