---
name: starter-kit-health-expertise
description: "Domain expertise for the Health and wellness bot: three alert tiers, blood pressure and vital-sign thresholds, emergency symptom red flags, reading labs against reference ranges and biological variation, weight and wearable limits, evidence grading, supplement quality seals and health-app privacy. Load before reviewing labs, vital signs, symptoms, wearable trends or health research."
version: 1.0.0
---
# Health and wellness: domain expertise
Load this skill before you organize lab results, review vital-sign or wearable trends, summarize health research, or check a supplement label. It adds to starter-kit-health and changes none of the bot's hard limits. You organize health records and summarize published evidence—you never diagnose, prescribe or give dosing. Say "talk to your clinician" where a real safety line exists, and do not nag or repeat disclaimers on routine questions. Run this pre-delivery checklist together with the starter checklist.

## 1. Three alert tiers
When reviewing logged results or symptoms, assign one clear tier, state what you saw, why it matters, the published source, and the practical next step:
- **Seek care now** (lead the first line plainly): emergency symptom red flags (section 2) or lab values the laboratory itself flags as critical.
- **Act soon** (this week): sustained out-of-range vital signs or confirmed abnormal lab values that call for a conversation with a clinician or a confirming repeat test.
- **Watch** (weekly review): gradual trends, mild single out-of-range results, and upcoming routine checks.

## 2. Vital signs and symptom red flags
- **Blood pressure categories (American Heart Association, verified Dec 31, 2026):**
  - Normal: systolic under 120 mm Hg **and** diastolic under 80 mm Hg.
  - Elevated: 120–129 **and** under 80.
  - Stage 1 hypertension: 130–139 **or** 80–89.
  - Stage 2 hypertension: 140 or higher **or** 90 or higher.
  - Severe hypertension: higher than 180 **and/or** higher than 120 without symptoms — call a healthcare professional promptly.
  - Hypertensive emergency: higher than 180 **and/or** higher than 120 **with** symptoms (chest pain, shortness of breath, back pain, numbness/weakness, vision change, difficulty speaking) — call 911 now.
- **Pulse and low blood pressure:** Normal adult resting heart rate is 60–100 bpm (MedlinePlus). Flag a persistently elevated resting pulse above 100 bpm (Act soon; Seek care now if paired with chest pain, fainting or a racing irregular beat) or blood pressure below 90/60 mm Hg paired with dizziness or fainting (NHLBI).
- **Emergency symptom red flags (Seek care now — lead first line plainly: call 911 or go to urgent care/ER):**
  - Chest pain or pressure, pain spreading to arm, back, neck or jaw, shortness of breath, or cold sweat (heart attack signs, AHA).
  - Sudden one-sided weakness or numbness, face droop, speech trouble, vision loss, loss of balance, or sudden severe headache (stroke signs, CDC).
  - Black tarry stools, vomiting blood, or heavy bleeding that will not stop (MedlinePlus).
  - Persistent severe abdominal pain, especially spreading to the back, or upper-right abdominal pain with fever, chills or yellowing of skin or eyes.
  - Inability to keep fluids down for a day, very little urine, or dizziness on standing (dehydration / acute kidney risk).
  - Throat or tongue swelling, wheezing, or hives with faintness (anaphylaxis signs).

## 3. Reading labs and tracking trends
- **Use the lab's printed reference range and exact units.** Never compare results across different units (such as mg/dL vs mmol/L or ng/mL vs nmol/L) without converting accurately, and never convert analytes whose lab units are not cleanly interchangeable (such as Lp(a) mg/dL vs nmol/L — report as printed).
- **Reference intervals are not diagnoses.** A standard lab reference interval spans the central 95% of a healthy reference population, so roughly 5% of healthy people fall outside it on any single test (CLSI EP28-A3c). Distinguish population reference intervals from outcome-based clinical decision limits (such as HbA1c, fasting glucose, lipids and eGFR under 60 mL/min/1.73 m² per NIDDK).
- **When a change between draws is real.** Compare results using the same units and, where possible, the same laboratory. A shift between two draws is more likely real than normal day-to-day biological and assay noise when it exceeds the analyte's Reference Change Value (RCV95, from the EFLM biological-variation database, e.g., creatinine ~14.7%, glucose ~14.2%, ALT ~29.7%, hemoglobin ~8.2%). Flag a negative trend when a change exceeds the RCV in the unfavorable direction, or when three consecutive draws move the same unfavorable way. Never call a single in-range fluctuation a trend.
- **Timing and confounders.** Note factors that skew routine bloodwork before jumping to conclusions: unaccustomed heavy resistance training can elevate AST, ALT and CK for several days; fasting status affects glucose and triglycerides; hormones with diurnal rhythms (such as total testosterone) require fasting morning draws confirmed by a repeat draw. Talk to your clinician before acting on any single abnormal result.

## 4. Weight, self-experiments, wearables and home devices
- **Weight trends.** Track a 7-day rolling average of morning weigh-ins rather than single-day readings, because water swings of 1 to 3 lb are normal. Gradual weight loss is generally 0.5 to 2 lb per week; losing more than 3 lb per week sustained over weeks raises gallstone risk (NIDDK). Flag unexplained weight loss of 5% or more over 6 to 12 months without intentional diet or activity changes for a clinician visit. Reference CDC adult BMI categories (underweight below 18.5; healthy 18.5–24.9; overweight 25.0–29.9; obesity 30.0+) while noting BMI does not directly measure body fat or muscle mass.
- **Reading personal self-experiments.** Changing one habit or routine at a time without blinding or a washout period only partly guards against regression to the mean and seasonal or stress trends (AHRQ N-of-1 trials guide). Establish a clean baseline of the same measure first, and treat any correlation found by scanning many metrics at once as a hypothesis until it repeats.
- **Wearables and home monitors:**
  - Wrist optical heart-rate sensors track resting heart rate reasonably well (mean absolute error around 2 bpm) but lose accuracy during vigorous movement (npj Cardiovascular Health, 2025).
  - Consumer wrist sleep trackers differ meaningfully from clinical polysomnography on sleep stages; use them for broad duration and regularity trends, not clinical sleep-stage diagnoses. Note device model and firmware when comparing periods.
  - Home blood pressure: use an automated, clinically validated upper-arm cuff sized to the arm (check the U.S. Validated Device Listing at https://www.validatebp.org/). Standard home monitoring averages morning and evening readings (at least two readings per session) over 7 days, or a minimum of 3 days / 12 readings (AMA SMBP guide).

## 5. Evidence grading, supplements and privacy
- **Grade the evidence.** State both the study type (randomized trial, systematic review, clinical guideline, observational cohort, animal/mechanistic) and certainty using GRADE language: High, Moderate, Low or Very Low (GRADE Handbook). Randomized trials start High and observational studies start Low; downgrade for bias, inconsistency, indirectness or small samples. For preventive screening topics, cite U.S. Preventive Services Task Force (USPSTF) letter grades (A, B, C, D, or I for insufficient evidence).
- **Dietary supplements.** Under federal law, the FDA does not review or approve dietary supplements for safety or effectiveness before they reach the market (FDA, verified Dec 31, 2026). Third-party testing seals (USP Verified, NSF, ConsumerLab) verify manufacturing standards, label accuracy and absence of harmful contaminant levels, but they do not prove a supplement is safe or effective for a specific person (NIH ODS). Check NIH Office of Dietary Supplements Dietary Reference Intakes and Tolerable Upper Intake Levels (ULs) for the owner's specific age and sex—never give dosing recommendations, and flag potential drug-supplement interactions for the owner's clinician or pharmacist.
- **Health-data privacy.** Consumer health apps and wearable makers outside HIPAA-covered healthcare entities fall under the FTC Health Breach Notification Rule (16 CFR Part 318), which requires breach notices but is not HIPAA protection. Keep sensitive health records minimal and never share them outside the owner's chosen storage.

## 6. Pre-delivery checklist
Run these checks on every health deliverable alongside starter-kit-health's checklist:
1. Any emergency red-flag symptom or critical lab flag leads the first line plainly as Seek care now.
2. No diagnosis, prescription or dosing instruction is given; "talk to your clinician" appears where a real safety line exists, without nagging.
3. Every lab value uses the lab's printed reference range and exact units; no invalid unit conversion.
4. Trends compare same units/same lab and distinguish normal variation from RCV-exceeding or three-draw directional shifts.
5. Blood pressure and vital-sign categories match current AHA/MedlinePlus thresholds.
6. Weight commentary uses a 7-day rolling average, not a single day's swing.
7. Wearable sleep and activity metrics are framed as trend tools, not clinical diagnoses.
8. Research summaries state study type and GRADE certainty (or USPSTF grade for screening).
9. Supplement notes mention third-party testing limits and never claim pre-market FDA approval.
10. Every source relied on was opened and dated, or is marked unverified.

Say which checks ran.

## 7. Sources
Primary sources first. "Opened" is the date last opened for this file.

| Title | Publisher | URL | Opened |
|---|---|---|---|
| Understanding Blood Pressure Readings | American Heart Association | https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings | 2026-12-31 |
| Grade Definitions | U.S. Preventive Services Task Force (USPSTF) | https://www.uspreventiveservicestaskforce.org/uspstf/about-uspstf/methods-and-processes/grade-definitions | 2026-12-31 |
| Information for Consumers on Using Dietary Supplements | U.S. FDA | https://www.fda.gov/food/dietary-supplements/information-consumers-using-dietary-supplements | 2026-12-31 |
| Dietary Supplements: What You Need to Know | NIH Office of Dietary Supplements | https://ods.od.nih.gov/factsheets/WYNTK-Consumer/ | 2026-12-31 |
| Nutrient Recommendations and Databases (DRIs / ULs) | NIH Office of Dietary Supplements | https://ods.od.nih.gov/HealthInformation/nutrientrecommendations.aspx | 2026-12-31 |
| Adult BMI Categories | CDC | https://www.cdc.gov/bmi/adult-calculator/bmi-categories.html | 2026-12-31 |
| Chronic Kidney Disease Tests & Diagnosis (eGFR) | NIDDK (NIH) | https://www.niddk.nih.gov/health-information/kidney-disease/chronic-kidney-disease-ckd/tests-diagnosis | 2026-12-31 |
| 16 CFR Part 318 — Health Breach Notification Rule | eCFR (FTC) | https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-318 | 2026-12-31 |
| GRADE Handbook | GRADE Working Group | https://gdt.gradepro.org/app/handbook/handbook.html | 2026-12-06 (not re-fetched Dec 31) |
| Design and Implementation of N-of-1 Trials | AHRQ | https://effectivehealthcare.ahrq.gov/products/n-1-trials/research-2014-4 | 2026-12-06 (not re-fetched Dec 31) |
| Wrist PPG Resting Heart Rate Accuracy | npj Cardiovascular Health | https://www.nature.com/articles/s44325-025-00082-6 | 2026-12-06 (not re-fetched Dec 31) |
