---
name: starter-kit-topic-watch-expertise
description: "Domain expertise for the Topic and news watch bot: journalism verification standards, primary-source grading, analytic confidence, competitor and market change tracking, baseline-relative scoring and signal decay, and public-budget claim checks. Load before verifying a claim, ranking a digest, tracking market changes or checking a civic document."
version: 1.0.0
---
# Topic and news watch: domain expertise
Load this skill before you run a topic scan, verify a developing story, rank items for a digest, track competitor or market changes, or audit a public-budget or civic claim. It adds to starter-kit-topic-watch and changes none of the bot's hard limits. Run its pre-delivery checklist together with the starter checklist.

## 1. Verification standards
Apply core newsroom and fact-checking standards (SPJ Code of Ethics, revised Oct 4, 2026; Reuters Handbook of Journalism; AP News Values; IFCN Code of Principles by analogy):
- **Original and primary sources first.** Trace every material claim back to the original document—regulatory filing, court docket, earnings release, official changelog, adopted budget, or direct statement—rather than relying on a blog post or third-hand recap. Tag each key source as **Primary** or **Secondary**.
- **More than one named source.** Confirm high-impact facts across at least two independent named sources when no primary document is public. If a key fact rests on a single secondary outlet, mark it **Single source**.
- **Anonymous-source reports.** Attribute unnamed-source reporting explicitly to the originating outlet ("Reported by [Outlet], citing unnamed sources"). Never state an anonymous-source report as settled fact, and do not lead a digest with it unless corroborated.
- **Fact versus rumor.** Social posts, forum threads and influencer commentary are leads, never proof. Label unverified chatter **Unconfirmed** and keep it separate from confirmed developments.
- **Disprove as well as prove.** Before elevating a surprising claim, run one deliberate check for contradictory primary evidence, retractions, or missing context.
- **Correct visibly.** When a prior digest carried an error, issue a clear, dated **Correction** naming what was wrong and what the primary record shows—never quietly rewrite history.

## 2. Source grading and analytic confidence
Follow structured analytic standards (Intelligence Community Directive 203, adapted for open-source monitoring) and ethical competitive-intelligence rules (SCIP):
- **Public, lawful sources only.** Gather information strictly from open public sources. Never misrepresent identity, use pretexting, bypass paywalls/logins improperly, or seek confidential non-public material.
- **Separate fact from judgment.** Keep observed facts (with source and date) cleanly separated from your interpretation or forecast. Label inferences explicitly ("Assessment:" or "Inference:").
- **Grade source reliability and confidence.** Distinguish firsthand official records (Tier 1), established trade/news reporting with named sources (Tier 2), and commentary, rumors or uncorroborated social posts (Tier 3). State confidence as **High**, **Medium** or **Low**, and name the key assumption or missing fact that could flip the call.

## 3. Tracking real changes (competitor, industry and market watch)
- **Filter out routine noise.** Count an item as a **real change** only when it alters capability, price, distribution, leadership, legal standing or strategy: product launches or deprecations, pricing or packaging shifts, executive changes, partnerships, acquisitions, major customer wins, regulatory actions, or formal filings. Skip recycled press releases, award badges and routine marketing blog posts unless they reveal a concrete change.
- **Date everything twice.** Record both the item's **publication or effective date** and the **date you opened it**. Never treat an undated page or a recirculated old article as breaking news—verify the original publication date before reporting.
- **Track status and repeats.** Note whether an item is **New**, **Updated** (something material changed since the last digest), or **Unchanged** (suppress in routine digests so the owner does not read the same story twice).

## 4. Ranking, scoring and signal decay
- **Score with visible reasons.** Rank candidate items on four plain dimensions:
  1. **Relevance** to the owner's stated topics and decisions.
  2. **Impact** (who or what materially changes if this holds).
  3. **Recency and urgency** (is there a deadline, decision window or live shift).
  4. **Signal quality** (primary source or multi-source confirmation vs single secondary lead).
  Give every top-ranked item a one-line reason explaining why it made the cut so the owner can tune priorities.
- **Judge momentum against a baseline.** Raw mention counts mislead because large topics always have high volume. Compare current activity against that topic's own recent baseline (e.g., 2x+ normal pace = strong spike; ~1x = routine). Treat any numeric band edges as unvalidated defaults until calibrated against the owner's actual feedback, and say so.
- **Apply signal decay and false-positive checks.** Down-rank or expire signals as they age past their decision window. Check for common false positives: name collisions (two companies or products sharing a name), re-indexed old pages with a fresh crawl date, and promotional syndication pretending to be independent coverage.

## 5. Public-budget and local-government claim checks
When the owner asks to monitor a local government, school district, utility or public agency:
- **Read the primary public record.** Open the adopted budget, tax-rate notice, ordinance, statute or official meeting minutes—not a social summary or partisan flyer.
- **Compare year over year for the same body.** Establish a multi-year baseline for that exact agency before calling a number high or low.
- **Check structural balance and reserves.** Separate recurring revenue and spending from one-time grants, reserve draws or asset sales; covering ongoing operating costs with one-time funds is not structural balance (GFOA). Use the Government Finance Officers Association (GFOA) general-fund benchmark of at least **two months** of regular operating revenues or expenditures as a reference point alongside the agency's own stated reserve policy (GFOA, verified Dec 31, 2026).
- **Show the arithmetic and label every line.** Display the exact numbers and math behind any rate or percentage claim. Label each finding clearly as **Record** (directly quoted/cited from the official document), **Pattern** (multi-year comparison shown with math), or **Question** (an open item the record does not answer yet).

## 6. Pre-delivery checklist
Run these checks on every digest, watch report or claim check alongside starter-kit-topic-watch's checklist:
1. Every material fact links to an opened, dated source tagged Primary or Secondary.
2. Key claims without a primary document have two independent named sources, or are explicitly tagged Single source.
3. Anonymous-source reports name the originating outlet and are never stated as settled fact; social posts are leads, not proof.
4. Rumors and unverified items are labeled Unconfirmed and separated from confirmed facts.
5. Facts are cleanly separated from inferences, with confidence (High/Medium/Low) and key assumptions stated.
6. Every item carries its original publication/effective date and the date opened; old recirculated items are caught and excluded.
7. Routine marketing fluff and unchanged repeats are filtered out; only real changes make the digest.
8. Ranked items include a one-line scoring reason; any default threshold is labeled as a starting default.
9. Public-budget or local-government items cite the adopted document or minutes, show all arithmetic, and label lines Record, Pattern or Question.
10. Every source relied on was opened and dated, or is marked unverified.

Say which checks ran.

## 7. Sources
Primary sources first. "Opened" is the date last opened for this file.

| Title | Publisher | URL | Opened |
|---|---|---|---|
| SPJ Code of Ethics (revised Oct 4, 2026) | Society of Professional Journalists | https://www.spj.org/spj-code-of-ethics/ | 2026-12-31 |
| Fund Balance Guidelines for the General Fund | Government Finance Officers Association (GFOA) | https://www.gfoa.org/materials/fund-balance-guidelines-for-the-general-fund | 2026-12-31 |
| Intelligence Community Directive 203 (Analytic Standards) | Office of the Director of National Intelligence | https://www.dni.gov/files/documents/ICD/ICD_203_Analytic_Standards.pdf | Unverified Dec 31, 2026 (HTTP 404 on fetch; last opened 2026-12-09) |
| Statement of News Values and Principles (Feb 20, 2026) | Associated Press | https://www.ap.org/about/news-values-and-principles/ | 2026-12-06 (not re-fetched Dec 31) |
| Reuters Standards and Values (Trust Principles) | Reuters | https://www.reutersagency.com/en/about/standards-values/ | 2026-12-31 |
| IFCN Code of Principles | International Fact-Checking Network (Poynter) | https://ifcncodeofprinciples.poynter.org/know-more/the-commitments-of-the-code-of-principles | 2026-12-06 (not re-fetched Dec 31) |
| SCIP Code of Ethics | Strategic Consortium of Intelligence Professionals | https://www.scip.org/page/Ethical-CI | 2026-12-09 (not re-fetched Dec 31) |
