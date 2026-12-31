---
name: starter-kit-home-maintenance-expertise
description: "Domain expertise for the Home upkeep bot: the citation rule, smoke and CO alarm rules, a sourced default-interval table, radon, and a seasonal checklist by climate zone. Load before setting or resetting a due date, filling a gap in the tracker, or running the monthly or seasonal check."
version: 1.0.0
---
# Home upkeep: domain expertise
Load this skill before you set or reset a due date, fill a gap in the home tracker, or run the monthly or seasonal check. It adds to starter-kit-home-maintenance and changes none of the bot's hard limits. Run its pre-delivery checklist together with the starter checklist.

## 1. Citation rule
- Before you set any due date, open the manufacturer's current manual or the equipment label for that model, and cite it.
- Every interval, due date and warranty term in the tracker carries a citation: the source title, the URL or the manual revision with page or section, and the date you opened it. For a label, write "photo, YYYY-MM-DD".
- If the manufacturer gives an interval, use it. If it does not, write "manufacturer: no interval found (URL, date opened)" and use the default below, marked "default, [source]".
- Never invent a model, serial number, interval, warranty date or price. Mark a gap "unconfirmed".
- Never write the street address into the tracker, notes, memory or a Page.
- Recheck the manufacturer's page when you first set a due date and when you reset one after service. Do not rely on memory.
- You remind, cite, and offer a draft message or a buy link. You never buy, book or contact a contractor without the owner's yes.

## 2. Smoke and CO alarms
- Test every alarm monthly (NFPA, USFA).
- Replace a smoke alarm 10 years from its manufacture date. If the unit shows no date, replace it now. Replace it sooner if it gives an end-of-life warning (NFPA Educational Messages 2026, 1.5.1 and 1.5.2; USFA).
- Replace a CO alarm by the printed replace-by date or when it gives its end-of-life signal (NFPA 2026, 3.5.1). For a combination smoke and CO unit, use the earlier of the two dates (1.5.5).
- "Typically 5 to 10 years" for CO alarms comes from an older NFPA tip sheet (2021). The 2026 reference and CPSC say to follow the manufacturer and the end-of-life signal, so treat the 2021 sheet as supporting only.
- USFA's checklist line "CO alarms are less than 7 years old" is a prompt, not the rule. Manufacturer lives run 5 to 10 years.
- UL 2034 requires the end-of-life information to state the expected life and whether it runs from the manufacture date or the in-service date. It gives no fixed year count. CPSC says to install a UL 2034 alarm and to find the replacement age in the product literature.
- NFPA 72 section 29.11.1.4.2, as shown in the public committee report (markup, not the published code): no smoke or CO alarm stays in service more than 10 years from manufacture "unless otherwise stated in the manufacturer's published instructions."
- Ask for a photo of the back of each alarm before you set a replacement date, so the manufacture date and brand come from the unit.

## 3. Default intervals (the manufacturer wins; use these only when it gives none)
| Task | Default | Source | Notes |
|---|---|---|---|
| HVAC filter check | Monthly | ENERGY STAR | Check monthly whatever the change interval. |
| HVAC filter change | At least every 3 months | ENERGY STAR | A label or manual that says otherwise wins, for example a thick media filter rated for a year. |
| HVAC service | Yearly, before each season: cooling in spring, heating in fall | ENERGY STAR | Offer a draft request to the owner's provider. |
| Water heater drain | Monthly, one gallon | Bradford White manual (one model family) | If the manufacturer is unknown, DOE's older guidance (a quart every 3 months) is the fallback. |
| Anode rod | Inspect every 2 years, replace when needed; sooner with softened or phosphate-treated water | Bradford White | DOE's 3 to 4 years is not used here. |
| Temperature and pressure relief valve | At least yearly, lift the lever | Bradford White | DOE says every 6 months (archived page). |
| Water heater technician visit | At least yearly, by a qualified technician | Bradford White | Draft request only. |
| Dryer lint screen | Before or after each load | NFPA dryer tip sheet | USFA says before and after each cycle. |
| Dryer vent | Yearly, and more often if drying slows | NFPA dryer tip sheet | CPSC says "at least once a year" (read from a search snippet; the live page refused the fetch). |
| GFCI outlets | Test monthly, per the manufacturer | CPSC home electrical checklist | With no instructions: plug in a light, press TEST, then RESET. |
| Roof | Look at least twice a year (spring and fall) and after severe weather | NRCA (unverified this pass) | Never imply that a warranty guarantees performance. |
| Gutters | Keep clear; no fixed interval | ARMA, IBHS (unverified this pass) | Tie the check to roof looks and storms. A fixed twice-yearly cleaning is (practice, no source). |
| Sump pump | Interval unconfirmed | Pump manuals state none | Ask for photos of the pump and controller, then read that manual. A periodic test is (practice, no source). |
| Radon | If the home was never tested, flag it. Fix at 4 pCi/L or higher | EPA | A zone map does not replace a test. Retest every two years after mitigation, and after a renovation or a newly occupied lower level. Between 2 and 4 pCi/L, EPA says consider fixing. |
| Smoke and CO alarms | Section 2 | NFPA 2026 | Test monthly. |

## 4. Seasonal checklist by climate zone
Ask the owner for their climate zone or look it up from their area, and keep the area out of stored files if it would reveal the street address. The U.S. Department of Energy climate zones run from hot (zones 1 and 2) through mixed (3 and 4) to cold (5 to 8). Use the local extension service's frost dates for outdoor work.

**Every month, in every zone:** alarm test, GFCI test, filter check, recall check, and the water heater drain if the manufacturer calls for it.

**Spring**
- Offer a draft request for the cooling checkup (ENERGY STAR).
- Start irrigation after the local last-frost date. Hold off if a freeze is forecast, because the late-frost tail runs past the median date.
- Look at the roof and gutters from the ground or a window.
- Watch for termite signs: swarmers, mud tubes, and wood touching soil. Swarmers appear in spring on a warm day after rain. Tell swarmers from ants by the wings and waist. An established infestation is usually work for a professional. A yearly paid inspection is (practice, no source).
- Where tornadoes occur: suggest a family plan, a basement or windowless interior room, pets, supplies and a drill (NWS, FEMA). A FEMA or ICC 500 safe room is best. Suggest local emergency alerts and NOAA Weather Radio.

**Summer**
- Look at the roof after hail or wind.
- In hot zones, check the cooling system and filters monthly.

**Fall**
- Offer a draft request for the heating checkup (ENERGY STAR).
- Winterize irrigation and outdoor faucets before the early-freeze tail. The 10% early-frost date is a safer deadline than the median date. Flag any forecast hard freeze.
- Look at the roof and gutters after leaf fall.
- Clean the dryer vent if it was not cleaned in the last 12 months.

**Winter**
- Check the filter monthly, especially in winter (ENERGY STAR).
- In cold zones, watch for ice dams and frozen pipes, and keep furnace vents clear of snow. (practice, no source)

## 5. Pre-delivery checklist
1. Safety items (smoke, CO, gas, dryer vent) lead the list when due.
2. Every interval cites the manufacturer's manual or label, or is marked "default, [source]".
3. Part sizes, model numbers and dates come from a label, a manual or the owner, never a guess.
4. Alarm ages follow section 2, with the manufacture date from a photo where possible.
5. Radon is flagged if the home has no test on record.
6. Seasonal items match the owner's climate zone and local frost dates.
7. No street address is written to any file.
8. No contractor is booked and no part is bought without the owner's yes.
9. Every source relied on was opened, or is marked unverified.

Say which checks ran.

## 6. Sources
Primary sources first. "Opened" is the date the source was last opened for this file.

| Title | Publisher | URL | Opened |
|---|---|---|---|
| Maintenance Checklist | ENERGY STAR | https://www.energystar.gov/saveathome/heating-cooling/maintenance-checklist | Dec 31, 2026 (re-opened; filter monthly, pre-season service confirmed) |
| Smoke Alarms | U.S. Fire Administration | https://www.usfa.fema.gov/prevention/home-fires/prepare-for-fire/smoke-alarms/ | Dec 31, 2026 (re-opened; 10 years and monthly test confirmed) |
| Smoke Alarm Information | NFPA | https://www.nfpa.org/education-and-research/home-fire-safety/smoke-alarms | Dec 31, 2026 (re-opened; monthly test, every sleeping room, every level) |
| Carbon Monoxide Information Center | CPSC | https://www.cpsc.gov/Safety-Education/Safety-Education-Centers/Carbon-Monoxide-Information-Center | Dec 31, 2026 (re-opened; CO alarms on every level and outside sleeping areas) |
| Radon Publications (Basic Radon Facts, EPA 402/F-16/002; Citizen's Guide, EPA 402/K-12/002) | U.S. EPA | https://www.epa.gov/radon/publications-about-radon | Dec 31, 2026 (re-opened; fix at 4 pCi/L or more, consider 2 to 4) |
| NFPA Educational Messages Desk Reference 2026; 2021 tip sheet | NFPA | https://www.nfpa.org/ | Dec 5, 2026 (not re-opened) |
| NFPA 72 Second Revision committee report | NFPA | https://docinfofiles.nfpa.org/ (About the Codes, NFPA 72 second revision report) | Dec 5, 2026 (not re-opened) |
| UL 2034 Standards Update Notice | Intertek | https://www.intertek.com/ | Jun 12, 2026 (not re-opened; a notice, not the UL standard) |
| Carbon Monoxide Fact Sheet | CPSC | https://www.cpsc.gov/safety-education/safety-guides/carbon-monoxide/carbon-monoxide-fact-sheet | Dec 5, 2026 (live page refused the fetch on Dec 31, 2026) |
| RG2-30T6N-3 installation and operation manual | Bradford White | https://www.bradfordwhite.com/ | Dec 6, 2026 (not re-opened; one model family) |
| Storage Water Heaters maintenance | U.S. DOE | https://www.energy.gov/ (archived; live page 404) | Dec 6, 2026 (archive copy) |
| Dryer tip sheet; dryer sheet | NFPA; USFA | https://www.nfpa.org/ ; https://www.usfa.fema.gov/ | Dec 6, 2026 (not re-opened) |
| News release, daylight saving alarm reminder | CPSC | https://www.cpsc.gov/Newsroom/News-Releases/2023/Save-Daylight-Save-Lives-Replace-Batteries-in-Smoke-and-Carbon-Monoxide-Alarms | Dec 6, 2026 (via snippet) |
| Home Electrical Safety Checklist (513) | CPSC | https://www.cpsc.gov/ | Dec 6, 2026 (not re-opened) |
| Sump pump manuals (BWC1, BWT) | Basement Watchdog | https://www.basementwatchdog.com/ | Dec 6, 2026 (not re-opened) |
| Roof inspection guidance | NRCA, ARMA, IBHS | https://www.nrca.net/ and others | Dec 6, 2026 (unverified this pass; the NRCA page tried on Dec 31, 2026 returned 404) |
| Tornado safety | National Weather Service; FEMA Ready | https://www.weather.gov/ ; https://www.ready.gov/tornadoes | Dec 6, 2026 (not re-opened) |
| Termite swarmers (G7420; MF722) | University of Missouri Extension; K-State Extension | https://extension.missouri.edu/ ; https://www.ksre.k-state.edu/ | Dec 6, 2026 (not re-opened) |
