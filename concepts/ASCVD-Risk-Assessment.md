---
dg-publish: true
title: "ASCVD Risk Assessment"
tags: [ASCVD, primary-prevention, risk-stratification, dyslipidemia, guidelines]
last_updated: 2026-12-19
aliases: ["PREVENT Score", "SCORE2", "ASCVD Risk"]
summary: "ASCVD (atherosclerotic cardiovascular disease) risk assessment quantifies an individual's probability of experiencing a hard ASCVD event (fatal/nonfatal stroke, nonfatal MI, or CHD death)."
---

# ASCVD Risk Assessment

## Definition
ASCVD (atherosclerotic cardiovascular disease) risk assessment quantifies an individual's probability of experiencing a hard ASCVD event (fatal/nonfatal stroke, nonfatal MI, or CHD death). Accurate risk estimation is the cornerstone of shared decision-making for lipid-lowering therapy in primary prevention. The 2026 ACC/AHA guideline mandates adoption of the AHA PREVENT-ASCVD equations, replacing the older Pooled Cohort Equations (PCE) that substantially overestimated risk.

## Key Concepts

### PREVENT-ASCVD Equations — Overview
#### Calculator (<https://cardiologywiki-pwa.pages.dev/#/calc>)

- Derived in ~3.3 million contemporary US adults; validated in separate ~3.3 million — far larger and more contemporary than PCE (~25,000 subjects, older cohorts) [[sources/lipid-aha-2026]] (very high)
- Age range: 30–79 years
- Variables (base model): age, sex, systolic BP, total cholesterol, HDL-C, diabetes, tobacco use, BMI, eGFR, statin use, antihypertensive medication use
- Optional enhanced inputs: HbA1c (glycaemic status), urine albumin-to-creatinine ratio (proteinuria/CKD), zip code (social deprivation index)
- **Race/ethnicity is NOT included** — did not add predictive value in derivation
- Outputs: 10-year and 30-year estimates for hard ASCVD, heart failure, and total CVD
- Risk estimates are **40–50% lower** than PCE for the same risk profile; PCE was substantially over-calibrated
- **Cross-guideline PREVENT suite (2026 ACC/AHA Primary Prevention Guideline):** Use PREVENT-ASCVD for lipid-lowering decisions (COR 1, B-NR), PREVENT-CVD for stage 1 hypertension initiation (>=7.5% triggers prompt pharmacotherapy) and SGLT2i/GLP-1RA initiation in type 2 diabetes (>=7.5%; CKM stage 3 at >=20%), and PREVENT-HF (>=5%) to prompt subclinical heart failure evaluation ([[sources/2026-ACC-AHA-Circ-2026]], rating: very high).
- **Guardrail against under-treatment (COR 3: Harm, B-NR):** A low PREVENT-ASCVD or PREVENT-CVD estimate must not be used to delay or avoid aggressive lifestyle optimization or pharmacotherapy in adults with CAC, persistent severe atherogenic lipid elevations (LDL-C >=190 mg/dL, non-HDL-C >220 mg/dL, ApoB >140 mg/dL), or >=stage 1 hypertension ([[sources/2026-ACC-AHA-Circ-2026]]).

### Risk Categories (PREVENT vs PCE Crosswalk)
| Risk Group | PREVENT-ASCVD (New) | PCE (Old) |
|---|---|---|
| Low | <3% | <5% |
| Borderline | 3% to <5% | 5% to <7.5% |
| Intermediate | 5% to <10% | 7.5% to <20% |
| High | ≥10% | ≥20% |

- These thresholds were re-examined empirically: net benefit for moderate-intensity statin emerges at ~3% 10-year event rate; net benefit for high-intensity statin at ~7% (Figure 4 in guideline) [[sources/lipid-aha-2026]] (very high)
- Number needed to treat to prevent 1 ASCVD event = number needed to cause 1 new case of diabetes at 3% 10-year risk for moderate-intensity statin

### CPR Framework — Practical Risk Assessment
A structured three-step approach for primary prevention decision-making [[sources/lipid-aha-2026]] (very high):

1. **C — Calculate** 10-year (and if appropriate, 30-year) ASCVD risk using PREVENT-ASCVD equations
2. **P — Personalize** estimated risk by considering risk enhancers not captured in PREVENT (see below)
3. **R — Reclassify** with selective use of CAC scoring (and Reassess treatment recommendations)

### Risk Enhancers (Personalise Step)
Factors that increase risk beyond PREVENT estimate, organized into four domains in the 2026 ACC/AHA Primary Prevention and Dyslipidemia guidelines ([[sources/lipid-aha-2026]], rating: very high; [[sources/2026-ACC-AHA-Circ-2026]], rating: very high). Risk enhancers carry **COR 2a (B-NR)** at borderline (3% to <5%) 10-year PREVENT-ASCVD risk to guide lifestyle, pharmacotherapy, surveillance, or CAC testing, and **COR 2b (B-NR)** in adults aged <30 years or at low (<3%) 10-year risk for longer-term prevention planning; their absence never justifies lowering calculated risk or deferring indicated therapy ([[sources/2026-ACC-AHA-Circ-2026]]).
- **High-risk ancestry and genetics:** Family history of premature ASCVD in a parent or sibling (men <55 y, women <65 y; HR 1.5-2.5; routine assessment COR 1 in adults and children >=2 y; triggers Lp(a) testing and metabolic/lifestyle surveillance at least every 3 y, COR 1 B-NR) and higher-risk ancestry (South Asian [2-fold higher ASCVD], Filipino).
- **Autoimmune, chronic inflammatory, and infectious conditions:** Systemic lupus erythematosus, rheumatoid arthritis (+50% to 100% risk; note active-disease lipid paradox), advanced psoriasis/psoriatic arthritis/ankylosing spondylitis (+50%), inflammatory bowel disease (+25%), multiple sclerosis (+30% MI), and living with HIV (+50% to 100% risk; statin therapy COR 1 B-R at age 40-75 y on stable ART per REPRIEVE, and risk enhancer COR 2a B-NR at age <40 y).
- **Lipid abnormalities and biomarkers:** Lp(a) >=125 nmol/L (>=50 mg/dL) — universal once-in-lifetime measurement is recommended in all adults (see [[concepts/Lipoprotein-a]]; the 2021 AHA statement's PCE-era formula `Updated 10-y risk = PCE risk x 1.11^(Lp(a) nmol/L / 50)` [[sources/lpa-aha-2021]] was not validated with PREVENT); hsCRP >=2 mg/L on >1 occasion (or >3 mg/L in inflammatory disease remission; JUPITER: 44% RRR in MACE); triglycerides persistently >=175 mg/dL (nonfasting) or >=150 mg/dL (fasting); LDL-C persistently 160-189 mg/dL or non-HDL-C 190-219 mg/dL; ApoB >=120 mg/dL; CKM syndrome.
- **Reproductive and sex-specific risk markers (routine history COR 1, B-NR):**
  - *Female-specific (COR 2a B-NR at borderline risk):* Early (<=10 y) or late (>=15 y) menarche, polyendocrine metabolic ovarian syndrome (PMOS, formerly PCOS), irregular cycles, primary ovarian insufficiency, early (<45 y) or premature (<40 y) menopause, the menopause transition (ASCVD reassessment COR 1 B-NR; oral MHT COR 3: No Benefit for primary ASCVD prevention), endometriosis, infertility, gynecologic/breast cancers and treatments, and adverse pregnancy outcomes (gestational hypertension, preeclampsia/eclampsia, gestational diabetes, preterm delivery, placental abruption, pregnancy loss/stillbirth; cumulative breastfeeding up to 12 mo is protective).
  - *Male-specific (COR 2a B-NR at borderline risk):* Vasculogenic erectile dysfunction (typically precedes clinical ASCVD by 2 to 5 years); low testosterone lacks sufficient evidence as an independent risk enhancer.

### CAC Scoring — Reclassification Step
Coronary artery calcium (CAC) scoring by non-contrast cardiac CT is the primary reclassification tool [[sources/lipid-aha-2026]] (very high):

**When to use CAC (2026 ACC/AHA Primary Prevention and Dyslipidemia Guidelines):**
- **Adults 40-75 y at intermediate (5% to <10%) or select borderline (3% to <5%) risk** when preventive pharmacotherapy decisions remain uncertain (**COR 1, A**; CAUGHT-CAD reduced 3-y total plaque progression, 15.4 vs 24.9 mm) ([[sources/2026-ACC-AHA-Circ-2026]], rating: very high).
- **Incidental CAC on noncardiac CT (NCCT)** in adults without prior ASCVD should be integrated into shared decision-making (**COR 1, B-R**; 108-study meta-analysis >113,000 patients: RR 2.13 all-cause mortality, RR 2.91 MACE; NOTIFY-1 increased 6-mo statin initiation; absence of CAC on NCCT should not alone defer therapy due to slice thickness/motion) ([[sources/2026-ACC-AHA-Circ-2026]]).
- **Repeat CAC after 3-7 y** is reasonable in adults 40-75 y with initial CAC = 0 (5-7 y low risk, 3-5 y intermediate risk; MESA: 20%-25% convert) if results will inform therapy changes (**COR 2a, B-NR**); repeat scanning is discouraged if already on LLT or CAC >=100 ([[sources/2026-ACC-AHA-Circ-2026]]).
- **Adults at intermediate or high risk** when LLT intensity is uncertain (**COR 2a**) ([[sources/lipid-aha-2026]]).
- **Adults 40-75 y with diabetes or severe hypercholesterolemia (LDL-C >=190 mg/dL or FH)** already indicated for therapy, to guide intensification such as PCSK9 inhibitors when CAC >100 or >300 (**COR 2b, B-NR**; T2D ASCVD rates per 1,000 person-years: ~15 for CAC 1-99, 20 for 100-399, >30 for >=400) ([[sources/2026-ACC-AHA-Circ-2026]]).
- **Select adults 30-39 y with multiple traditional risk factors** when uncertain (**COR 2b, B-NR**; detectable in 10%-20%; NNS ~4 men, ~10 women with >=2 risk factors; not recommended <30 y), **women 40-60 y with prior preeclampsia and <5% risk** (**COR 2b, B-NR**), and **adults >75 y** with uncertain initiation (**COR 2b, C-LD**; MESA 75-84 y CAC = 0 had 1.5 CHD events/1,000 person-years; BioImage CAC <10 strongest negative predictor) ([[sources/2026-ACC-AHA-Circ-2026]]).

**Interpreting CAC results:**
| CAC Score | Interpretation | Action |
|---|---|---|
| 0 AU | Very low coronary atherosclerosis burden | Defer LLT, reassess with repeat CAC in 3–7 y (unless DM, active smoking, FH, LDL-C ≥190 mg/dL) |
| 1–99 AU, <75th percentile | Mild subclinical atherosclerosis | Moderate-intensity statin; LDL-C <100 mg/dL |
| 100–299 AU or ≥75th percentile | Moderate subclinical atherosclerosis | Statin (first-line); LDL-C <70 mg/dL |
| 300–999 AU | Significant subclinical atherosclerosis | Statin; LDL-C <70 mg/dL; consider intensification to <55 mg/dL |
| ≥1000 AU | Severe subclinical atherosclerosis (near-ASCVD equivalent) | LDL-C <55 mg/dL; non-HDL-C <85 mg/dL |

- Both absolute CAC score AND age-sex-race standardised percentile have prognostic importance; CAC = 0 does not defer therapy in severe hypercholesterolemia/FH, active smoking, diabetes, or very strong family history of premature ASCVD ([[sources/2026-ACC-AHA-Circ-2026]]).
- **Noncoronary subclinical atherosclerosis (2026 ACC/AHA):** Carotid ultrasound for plaque detection/quantification may be reasonable in borderline or intermediate risk when uncertain (**COR 2b, B-NR**), particularly when CAC is unavailable or contraindicated, though absent carotid plaque does not justify withholding therapy. Carotid intima-media thickness (CIMT), screening carotid duplex for stenosis, and routine ankle-brachial index (ABI) in average-risk asymptomatic adults are discouraged (consider resting ABI only in PAD-risk groups: age >=65 y; 50-64 y with atherosclerosis risk factors, CKD, or PAD family history; <50 y with diabetes plus 1 risk factor). Femoral plaque ultrasound, extracoronary CT calcification, and breast arterial calcification on mammography remain emerging tools without formal recommendations ([[sources/2026-ACC-AHA-Circ-2026]]).

### CKM-Staged Risk Factor Screening and Clinician-Patient Discussion
The 2026 ACC/AHA Primary Prevention Guideline aligns adult screening frequency to CKM stage alongside routine clinician-patient risk discussion (**COR 1, B-NR**; poor communication raises nonadherence by 19%, whereas trained clinicians achieve 1.6-fold higher adherence odds) and routine SDOH assessment (**COR 1, B-R**) ([[sources/2026-ACC-AHA-Circ-2026]], rating: very high):

| Risk Factor | Pediatric Baseline | Adult Stage 0 CKM | Adult Stage 1 CKM | Adult Stages 2-4 CKM |
|---|---|---|---|---|
| Adiposity (BMI / WC) | Annually >=2 y (COR 1) | Annually | Annually | Annually |
| Blood pressure | Annually >=3 y (COR 1) | Annually | Annually | Annually |
| Lipids & Lp(a) | Universal age 9-11 y (or age 2 y if FH/premature ASCVD, COR 1) | Every 5 y; Lp(a) once | Every 2-3 y; Lp(a) once | Annually; Lp(a) once |
| Glycemia | >=10 y or puberty if BMI >=85th %ile + >=1 DM RF (COR 2a) | Every 5 y | Every 2-3 y | Annually (T2D every 3-6 mo) |
| Kidney function | No routine screening | Every 5 y (eGFR) | Every 2-3 y (eGFR) | Annually (eGFR + UACR; every 3-6 mo in advanced CKM) |

### Imaging versus Risk Scores — The REACT Atlas

- **REACT imaged 16,808 adults aged 18–70 without known ASCVD and found silent atherosclerosis in 57.1%.** Prevalence was 8.7% in men and 6.7% in women aged 18–29, and only 1.9% of men and 8.1% of women aged 60–70 had no plaque in any examined territory. ([[sources/Silent-Atherosclerosis-NEJM-2026]], rating: high)
- **SCORE2 and imaging capture different information.** A high SCORE2 risk category identified only 0.5% of participants with single-territory disease and 3.8% of those with combined peripheral and coronary disease; high SCORE2 risk was highly specific (99.8%) but had a sensitivity of only 1.9%.
- **The discordance is greatest in younger adults**, in whom 10-year risk scores are low by construction but plaque may already be present. Imaging detects disease; risk scores estimate the probability of an event over a fixed horizon.
- **Calcium scoring alone does not exclude early coronary atherosclerosis.** Among participants aged 30–39 with coronary plaque, 41.8% of men and 48.4% of women had a coronary calcium score of 0.
- The full prevalence atlas and its implications are on [[concepts/Subclinical-Atherosclerosis]].

### Troponin-Based Risk after Myocardial Infarction Is Ruled Out

- **High-sensitivity troponin stratifies risk even when MI is excluded.** In TARGET-CTCA, patients with a maximum troponin above 5 ng/L but below the sex-specific 99th percentile had an intermediate risk of subsequent MI or cardiac death, and were the population in which CTCA was tested. ([[sources/TARGET-CTCA-NEJM-2026]], rating: high)
- **The trial did not show that CTCA reduces hard events in this group** (7.1% vs 7.3%; adjusted HR 0.95), although it detected obstructive disease in 22.6% and increased preventive therapy. The troponin threshold identifies risk; whether imaging-based management modifies it remains unproven. See [[concepts/CT-Coronary-Angiography-in-Acute-Chest-Pain]].

### 30-Year Risk and Young Adults
- 10-year risk estimation is less useful for younger adults due to long latency between risk factor exposure and ASCVD events
- 30-year risk estimates (available from PREVENT) can guide discussion in adults 30–59 y at low 10-year risk
- Low 10-year risk + LDL-C 160–189 mg/dL OR 30-year risk ≥10% → moderate-intensity statin reasonable (COR 2a)

### Polygenic Risk Scores (PRS)
- CAD polygenic risk scores (PRS) can improve risk prediction beyond clinical factors, particularly in adults <55 y [[sources/lipid-aha-2026]] (very high)
- High CAD PRS is enriched in those with family history of premature CAD; effects additive
- Post hoc RCT analyses: high PRS associated with greater relative and absolute benefit from LLT
- Not yet standardised for routine clinical use; different PRS may yield different estimates
- Included in risk enhancers if measured; not a stand-alone clinical recommendation yet

### DTC-GT PRS — Distinct Limitations from Clinical PRS
- **No DTC PRS product has achieved FDA clearance or approval** — clinical validation is absent for all commercially available DTC cardiovascular PRS products ([[sources/consumer-genetictest-aha-2025]] — high)
- Array-based genotyping (used in most DTC products) may not adequately capture allele diversity in the target population; low-coverage WGS may partially address this but requires adequate imputation panel representation
- **DTC PRS construction is opaque** — limited public benchmarking makes cross-product comparison and result interpretation difficult; clinicians should not interpret DTC PRS results using the same framework as physician-ordered clinical PRS
- **Ancestry integration is highly variable** — PRS performance depends substantially on the population in which it was trained; non-European ancestry populations are substantially underrepresented in GWAS training datasets; DTC PRS results may be unreliable or systematically biased for these groups
- An integrated risk score incorporating clinical risk factors alongside genetics is the desired standard — a DTC PRS alone does not account for medication use, comorbidities, or lifestyle factors ([[sources/consumer-genetictest-aha-2025]] — high)
- For DTC-GT PRS clinical context, see [[concepts/DTC-Genetic-Testing]]

### Limitations of Risk Assessment
- PREVENT derived in US adults 30–79 y; generalizability to non-US populations uncertain
- Population-level probability estimates applied to individuals — inherent uncertainty
- HeFH: standard PREVENT equations should NOT be used (COR 3: Harm) — risk is substantially underestimated
- Competing non-ASCVD mortality (especially elderly) affects net benefit estimation

### ESC 2025: SCORE2/SCORE2-OP Framework
- **SCORE2** (age <70 y) and **SCORE2-OP** (age ≥70 y) replace the original SCORE algorithm: COR I B [[sources/lipid-esc-2025]] (very high)
- Key advantages over SCORE: uses non-HDL-C (not total cholesterol); estimates fatal + non-fatal events; valid to age 89
- SCORE2/SCORE2-OP thresholds are approximately double SCORE thresholds (total CVD events ~2–3× fatal CVD events)
- **ESC 2025 Risk Categories:**

| Category | SCORE2/SCORE2-OP |
|---|---|
| Very high | ≥20% (or documented ASCVD, DM+TOD, severe CKD, FH+ASCVD) |
| High | 10–<20% (or FH, markedly elevated single RF, DM without TOD, moderate CKD) |
| Moderate | 2–<10% (or young DM) |
| Low | <2% |

- ESC 2025 LDL-C targets (unchanged from 2019): very high risk <1.4 mmol/L (<55 mg/dL) + ≥50% reduction; high risk <1.8 mmol/L (<70 mg/dL); moderate risk <2.6 mmol/L (<100 mg/dL); low risk <3.0 mmol/L (<116 mg/dL)
- **CAC as risk modifier** (new ESC 2025 COR IIa B): subclinical coronary atherosclerosis by imaging or elevated CAC score should be considered as risk modifier at moderate risk or around treatment thresholds [[sources/lipid-esc-2025]] (very high)
- SCORE2/SCORE2-OP should NOT be used in patients with existing ASCVD or those on lipid-lowering therapy
- **What to do at ≥70 — randomized evidence now exists (STAREE, 2026).** SCORE2-OP quantifies risk, but until 2026 the *treatment* decision in this age group rested on extrapolation. STAREE randomized 9,971 adults ≥70 with no cardiovascular disease, diabetes or dementia to atorvastatin 40 mg or placebo (median 5.9 y): **major cardiovascular events fell from 15.5 to 10.9 per 1000 person-years (HR 0.70; 95% CI 0.61–0.82; P<0.001)** while **disability-free survival was unchanged (HR 0.94; 0.84–1.05; P=0.25)** and **cardiovascular death was identical (74 vs 74; HR 1.00)**. The demonstrated benefit at ≥70 is therefore in **nonfatal** events — nonfatal MI (HR 0.58) and coronary revascularization (HR 0.57) — and the trade-off includes a **four-fold hepatobiliary adverse-event excess** (3.3% vs 0.9%) in a population with a median of 2 concurrent medications. See [[concepts/Dyslipidemia-Management]] for the full result and safety table. ([[sources/lipid-staree-nejm-2026]], rating: very high)

### Clonal Hematopoiesis as Emerging ASCVD Risk Factor
- **DNMT3A/TET2/ASXL1 CH confers 1.7–2× higher ASCVD risk** vs. non-carriers; CH carriers have higher CAC scores; CH is enriched **4-fold in early-onset MI**. ([[sources/ch-aha-2026]], rating: very high)
- Larger clones (VAF ≥10%) and TET2/JAK2 variants carry the greatest ASCVD risk; association with recurrent events in established disease is inconsistent across datasets. ([[sources/ch-aha-2026]])
- CH is **not yet incorporated in PREVENT-ASCVD or ESC SCORE2/SCORE2-OP** — it functions as an emerging risk enhancer analogous to hsCRP, but without a validated risk adjustment formula. Current guidance: apply guideline-concordant primary and secondary prevention until CH-specific CVD therapies are proven. ([[sources/ch-aha-2026]])
- **CHIP clinics** at tertiary centres provide multidisciplinary haematologic malignancy + CV risk surveillance; ASCVD risk in CH carriers is evaluated by cardio-oncology. ([[sources/ch-aha-2026]])
- See [[concepts/Clonal-Hematopoiesis]] for gene-specific mechanisms and emerging therapeutic strategies.

## Contradictions / Open Questions
- Whether PREVENT-ASCVD equations will be validated in all major non-US ethnic populations before widespread global adoption — race not in the model but ancestry-specific calibration may still be needed
- **CH as emerging ASCVD risk factor not yet in risk models:** CH (DNMT3A/TET2/ASXL1) confers 1.7–2× higher ASCVD risk but is excluded from PREVENT and SCORE2 equations. Whether CH is causally upstream of ASCVD (favoured by longitudinal data) or a shared marker of biological aging, and how to incorporate it into clinical risk prediction, are active areas of investigation. ([[sources/ch-aha-2026]], rating: very high)
- Optimal integration of PRS into clinical workflows: methodological heterogeneity across PRS scores; a "low PRS" from one score does not guarantee low genetic risk
- Serial CAC testing as a surrogate for treatment response — not yet validated as ASCVD outcome surrogate
- **ESC SCORE2 vs ACC/AHA PREVENT — different risk category thresholds:** ESC defines high risk at SCORE2 ≥10% (fatal+non-fatal 10-year); ACC/AHA defines high risk at PREVENT ≥10% (hard ASCVD 10-year including HF). Thresholds appear similar but equations are not interchangeable: populations, endpoints, and calibration differ. Applying one in a population calibrated for the other may misclassify risk [[sources/lipid-aha-2026]] [[sources/lipid-esc-2025]] (both very high)
- **PREVENT dual-use — lipid vs. hypertension guideline thresholds differ:** The 2026 ACC/AHA lipid guideline uses PREVENT-ASCVD with a ≥10% threshold for initiating high-intensity statin. The 2025 AHA HT guideline uses PREVENT total CVD with a ≥7.5% threshold for initiating antihypertensives at SBP ≥130 mmHg. The same PREVENT tool generates both ASCVD and total CVD outputs — clinicians must use the correct output for each decision context. A patient at 8% total CVD risk may qualify for antihypertensive initiation but not yet for statin intensification. ([[sources/HT-AHA-2025]], rating: very high)
- **ESC vs ACC/AHA treatment initiation thresholds differ substantially** for moderate-risk primary prevention: ESC recommends pharmacological LLT consideration at LDL-C ≥2.6 mmol/L (100 mg/dL) in moderate risk (COR IIa A); ACC/AHA defines intermediate risk at PREVENT 5–<10% with LDL-C ≥70 mg/dL. Practical implications for who gets treated vary across guidelines
- **Risk-based eligibility at ≥70 rests substantially on age alone, and the one RCT in that group returned a split verdict.** SCORE2-OP places most people ≥70 in at least a moderate risk category largely *because of their age*, making them eligible for primary-prevention statins — yet STAREE showed that treating them reduces nonfatal cardiovascular events without extending disability-free survival, preventing dementia, or reducing cardiovascular death. **A risk score cannot express that dissociation**: it estimates the probability of events, not whether preventing those events changes survival, cognition or independence. Both the 2024 ESC and the 2026 ACC/AHA lipid guidance predate the trial, so the eligibility threshold in this age band is currently set by a score whose implied treatment benefit has not been confirmed for the outcomes patients most care about. ([[sources/lipid-staree-nejm-2026]], rating: very high)
- **Risk scores and imaging disagree systematically about who has disease.** In REACT, high SCORE2 risk had a sensitivity of only 1.9% for silent atherosclerosis, and the discordance was greatest in younger adults — the group in which the 30-year horizon matters most. Whether imaging-based detection improves outcomes compared with risk-score-based treatment has not been tested in a randomized trial. ([[sources/Silent-Atherosclerosis-NEJM-2026]], rating: high)
- **Unresolved 2026 Primary Prevention evidence gaps:** Despite PREVENT adjusting for competing risk, risk compression still overestimates net benefit in multimorbid older adults; no RCTs confirm hard ASCVD event reduction from CAC-guided, carotid-plaque-guided, or CCTA-guided strategies; and quantitative weighting of single or combined risk enhancers across life stages remains undefined ([[sources/2026-ACC-AHA-Circ-2026]], rating: very high).

## Connections
- Related to [[concepts/Dyslipidemia]] — risk score drives all treatment threshold and intensity decisions
- Related to [[concepts/Lipoprotein-a]] — Lp(a) is a key risk enhancer not captured by PREVENT or SCORE2 equations
- Related to [[concepts/Familial-Hypercholesterolemia]] — PREVENT equations explicitly contraindicated in HeFH; SCORE2/SCORE2-OP similarly not validated in FH
- Related to [[entities/Hypertension]] — 2025 AHA HT guideline adopts PREVENT at ≥7.5% threshold for medication initiation at SBP ≥130 mmHg
- Related to [[concepts/DTC-Genetic-Testing]] — DTC PRS products have no FDA clearance; population-ancestry bias; not interchangeable with physician-ordered clinical PRS
- Related to [[concepts/Clonal-Hematopoiesis]] — CH as emerging ASCVD risk factor (1.7–2× risk with DNMT3A/TET2/ASXL1) not yet incorporated in PREVENT or SCORE2 equations
- Related to [[sources/ch-aha-2026]]
- Related to [[concepts/Dyslipidemia-Management]] — STAREE statin evidence for primary prevention at age ≥70

## Sources
- [[sources/2026-ACC-AHA-Circ-2026]]
- [[sources/HT-AHA-2025]]
- [[sources/ch-aha-2026]]
- [[sources/consumer-genetictest-aha-2025]]
- [[sources/lipid-aha-2026]]
- [[sources/lipid-esc-2025]]
- [[sources/lpa-aha-2021]]
- [[sources/lipid-staree-nejm-2026]]
- [[sources/Silent-Atherosclerosis-NEJM-2026]]
- [[sources/TARGET-CTCA-NEJM-2026]]
