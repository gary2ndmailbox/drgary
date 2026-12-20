---
dg-publish: true
title: "NOAC Management in Atrial Fibrillation"
tags: [atrial-fibrillation, anticoagulation, noac, doac, stroke-prevention, pharmacokinetics]
last_updated: 2026-12-20
aliases: ["DOAC", "NOAC", "Direct Oral Anticoagulants", "Blood Thinners"]
summary: "Practical clinical reference for eligibility, Cockcroft-Gault dosing, organ dysfunction, drug interactions, plasma assays, periprocedural interruption, reversal, switching, and post-guideline RCT updates for the four NOACs/DOACs in atrial fibrillation."
---

# NOAC Management in Atrial Fibrillation

## Introduction

Non-vitamin K antagonist oral anticoagulants (NOACs, also called direct oral anticoagulants [DOACs]) comprise four agents for stroke prevention in atrial fibrillation (AF): the direct thrombin inhibitor dabigatran and the factor Xa (FXa) inhibitors apixaban, edoxaban, and rivaroxaban. Major international guidelines prefer NOACs over vitamin K antagonists (VKAs) when initiating oral anticoagulation (OAC), except in patients with mechanical heart valves or moderate-to-severe mitral stenosis. This page anchors practical management in the [[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]] (rating: very high), synthesized alongside [[sources/AF-ESC-2024|ESC 2024 AF]] (rating: very high), [[sources/AF-AHA-2023|AHA/ACC/HRS 2023 AF]] (rating: very high), and [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] (rating: very high). Across all settings, the core principle is label-concordant dosing anchored to Cockcroft-Gault creatinine clearance (CrCl) and validated clinical reduction criteria, avoiding inappropriate off-label underdosing.

## Guideline Recommendations Summary

| Domain | Major Clinical Stance | Consensus Grade | Key Differences ([[sources/2021-European-Heart-Europace-2021\|EHRA 2021]] · [[sources/AF-ESC-2024\|ESC 2024]] · [[sources/AF-AHA-2023\|AHA 2023]] · [[sources/AF2-APHRS-2026\|APHRS 2026]]) |
|---|---|---|---|
| **DOAC vs VKA** | • Prefer DOACs over VKAs (~50% lower ICH)<br>• Contraindicated in mechanical valves or mod–sev MS | **I/A** | Broad consensus across all four guides |
| **Renal dosing & underdosing** | • Dose by Cockcroft-Gault CrCl<br>• Never reduce dose outside validated criteria | **I/A** (**III/B** underdose) | • Broad consensus<br>• APHRS explicitly grades Cockcroft-Gault **I/A** and routine underdosing **III/B** |
| **CKD stage 4 (CrCl 15–29)** | • Prefer FXa inhibitor over dabigatran or VKA<br>• Stroke/bleeding scores unreliable <30 | **IIa/B1** | • [[sources/CVD-CKD-ESC-2026\|ESC 2026 CVD-CKD]] grades scores <30 **III/B–C**<br>• Dabigatran contraindicated <30 (EU) |
| **ESRD / dialysis (eGFR <15)** | • Avoid routine VKA<br>• Individualize reduced-dose FXa inhibitor or LAAO | **IIa–IIb** (**III/B** VKA) | • APHRS bans VKA (**III/B**), favors apixaban 2.5 mg BID / rivaroxaban 10 mg QD (**IIa/B**)<br>• ESC individualizes (**IIa/C**; low-dose FXa **IIb/C**) |
| **Very elderly & frail** | • Use label-dosed DOAC<br>• Consider edoxaban 15 mg if ≥80 y and unsuitable for standard OAC | **IIa/B** | • APHRS endorses edoxaban 15 mg ([[sources/Low-Dose-Edoxaban-NEJM-2020\|ELDERCARE-AF]], **IIa/B**)<br>• ESC allows keeping stable VKA if ≥75 y + polypharmacy (**IIb/B**) |
| **Cardioversion** | • Prefer DOAC<br>• Give ≥3 wk OAC or TEE if AF >24–48 h, then ≥4 wk post-procedure | **I/A–B** | • ESC & APHRS use >24 h cutoff (no early CV without OAC/TEE **III/C**)<br>• AHA uses 48 h |
| **Post-stroke DOAC start** | • Start DOAC early (≤4 d) in minor–moderate AIS without significant HT<br>• Never bridge with heparin | **I/A–IIa** (**COR 3** bridge) | • APHRS upgrades ≤4 d (NIHSS ≤15) to **I/A**<br>• [[sources/ais-aha-2026\|AHA 2026 AIS]] assigns **IIa** |
| **Post-ablation OAC** | • Continue OAC ≥2–3 mo<br>• Long-term guided by stroke risk | **I** | • ESC (≥2 mo) & AHA (≥3 mo): indefinite by score<br>• APHRS (≥2 mo): **IIb/A stop** if score 0–2 & ≥1 y AF-free under surveillance |
| **ACS / PCI timelines** | • Keep triple therapy ≤1 wk (≤30 d high stent-thrombosis risk)<br>• Then DOAC + P2Y12 to 6–12 mo, then DOAC alone | **I/A** | • Broad consensus (ESC & APHRS **I/A**)<br>• AHA grades chronic OAC mono >1 yr **IIb** |
| **Bleeding reversal** | • Give idarucizumab (dabigatran) or andexanet alfa (FXa) for life-threatening bleeding<br>• 4F-PCC if unavailable | **I/B–IIa** | • APHRS **I/B**, ESC **IIa/A–B**<br>• Withhold reversal agents in minor bleeding |
| **Routine plasma assays** | Do not measure DOAC levels routinely or titrate doses by plasma level | **III/A** | • Explicit **III/A** in APHRS<br>• EHRA 2021 reserves assays for emergencies, extremes of weight, or complex DDIs |

## Detailed Discussion

### Eligibility, Valvular Classification, and Pharmacokinetics

The [[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]] (rating: very high) abandons the term "non-valvular AF" and replaces the 2018 Type 1 / Type 2 labels ([[sources/noac-ehra-2018|EHRA 2018 NOAC Guide]], rating: high) with a condition-based eligibility matrix (Table 1).

| Condition | 2018 EHRA Group | 2021 Table 1 Eligibility | Evidence and Practical Caveat |
|---|---|---|---|
| Mechanical prosthetic valve | Type 1 (VKA-mandatory) | **Contraindicated** | Worse outcomes than VKA, particularly with mechanical mitral valves |
| Moderate-to-severe mitral stenosis (usually rheumatic) | Type 1 (VKA-mandatory) | **Contraindicated** | • Excluded from pivotal RCTs<br>• VKA standard (INVICTUS pending at 2021 publication) |
| Mild-to-moderate native VHD (degenerative AS, MR) | Type 2 (NOAC-eligible) | **Acceptable** | Consistent RCT outcomes (post hoc higher bleeding with rivaroxaban in ROCKET-AF VHD subgroup) |
| Bioprosthetic valve or valve repair (>3 mo post-op) | Type 2 (NOAC-eligible) | **Acceptable** | • Supported by RIVER (n=1,005, mitral bioprosthesis) and ENAVLE (n=220)<br>• Mainly valid beyond 8–12 wk post-op |
| Severe aortic stenosis | Type 2 (limited data) | **Limited data** | • Excluded from RE-LY<br>• No mechanistic basis for reduced efficacy<br>• Most undergo intervention |
| TAVI with AF | Type 2 (NOAC-eligible) | **Acceptable (caveat)** | • Small RCT favored OAC alone over OAC plus clopidogrel<br>• See [[concepts/TAVI]] and GALILEO warning in Knowledge Gaps |
| Percutaneous balloon aortic valvuloplasty | Type 2 | **With caution** | • No prospective data<br>• Concomitant antiplatelet therapy may be required |
| Hypertrophic cardiomyopathy (HCM) with AF | Type 2 (eligible) | **Acceptable** | • Favorable observational data<br>• OAC mandatory regardless of stroke risk score (ESC I/B) |
| Antiphospholipid syndrome (APS) | Not highlighted | **Avoid (use VKA)** | Excess thromboembolism and major bleeding with rivaroxaban vs warfarin |
| Pregnancy / pediatrics | Contraindicated / discouraged | **Contraindicated / discouraged** | • Reliable contraception required<br>• Avoid in children (adolescents >50 kg case-by-case) |

Four pharmacokinetic profiles drive every renal, interaction, and overdose decision ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]):

| Parameter | Dabigatran | Apixaban | Edoxaban | Rivaroxaban |
|---|---|---|---|---|
| Target | Direct thrombin (FIIa) | Factor Xa | Factor Xa | Factor Xa |
| Bioavailability | 3%–7% (prodrug) | 50% | 62% | 15/20 mg: 66% fasting, ~100% with food |
| Renal / non-renal clearance (unchanged drug) | **80%** / 20% | **27%** / 73% | **50%** / 50% | **35%** / 65% |
| CYP3A4 metabolism | No (glucuronidation) | Yes (~25%) | Minimal (<4%) | Yes (~18%)* |
| Plasma protein binding | 35% | 87% | 55% | 95% |
| Dialyzability | **50%–60%** (partial) | 14% (not dialyzable) | Not dialyzable | Not dialyzable |
| Food effect | None | None | Minimal (+6%–22%) | **+39% AUC** (15/20 mg require food) |
| H2B / PPI effect | −12% to −30% (minor) | None | None | None |
| Time to peak / Half-life | 3 h / 12–17 h | 3 h / 12 h | 2–4 h / 10–14 h | 2–4 h / 5–9 h (young), 11–13 h (older) |

*\*EHRA 2021 Table 4 prints "CYP2A4 (18%)" erroneously for rivaroxaban; Figure 5 correctly lists CYP3A4/CYP2J2. Note cross-indication differences (Table 2): rivaroxaban uses 15 mg QD post-ACS/PCI (10 mg if CrCl 30–49 mL/min) and 2.5 mg BID plus antiplatelet for vascular protection without AF (unsuitable for AF stroke prevention).*

### Dosing, Dose Reduction, Underdosing, and Regional Asian Labels

| NOAC | Standard AF Dose | Reduced AF Dose | European SmPC / Trial-Validated Reduction Criteria |
|---|---|---|---|
| Apixaban | 5 mg BID | 2.5 mg BID | • ≥2 of: age ≥80 yr, weight ≤60 kg, serum creatinine ≥133 µmol/L (1.5 mg/dL)<br>• OR single criterion CrCl 15–29 mL/min |
| Dabigatran | 150 mg BID | 110 mg BID | • No trial-mandated rule<br>• SmPC 110 mg BID if age ≥80 yr (2018 guide cited >75 yr), concomitant verapamil, CrCl 30–49 mL/min, or high GI bleeding risk<br>• US FDA approves 75 mg BID for CrCl 15–29 mL/min via PK modeling |
| Edoxaban | 60 mg QD | 30 mg QD | • ≥1 of: weight ≤60 kg, CrCl 15–49 mL/min (Figure 7 dashed line at 50 mL/min)<br>• OR potent P-gp inhibitor (dronedarone, cyclosporine, erythromycin, ketoconazole) |
| Rivaroxaban | 20 mg QD | 15 mg QD | CrCl 15–49 mL/min (Figure 7 dashed line at 50 mL/min) |

**Inappropriate off-label underdosing:** Off-label dose reduction is the most common prescribing error in this class, reaching ~30% in real-world Asian registries ([[sources/AF2-APHRS-2026|APHRS 2026 Part II]]). Only dabigatran 110 mg BID and lower-dose edoxaban (30/15 mg QD, unapproved) were tested as randomized lower-dose arms in phase 3 trials. In ENGAGE AF-TIMI 48, lower-dose edoxaban carried a **41% higher ischemic stroke risk** vs well-controlled warfarin (TTR >68%) and **43% higher risk** vs standard-dose edoxaban ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). Across COMBINE AF in Asian patients, lower-dose DOACs cut major bleeding by 30% but raised ischemic stroke by **92%** ([[sources/AF2-APHRS-2026|APHRS 2026 Part II]]).

**Low-risk boundary dosing:** In [[sources/single-af-nejm-2026|SINGLE-AF]] (rating: high), among 902 AF patients at CHA2DS2-VASc 1 (men) or 2 (women) dosed at physician discretion, 81.6% received a full dose and 18.4% a reduced dose (most commonly apixaban 5 mg [67.4%], rivaroxaban 20 mg [14.1%], and rivaroxaban 15 mg [13.9%]). Mean HAS-BLED was 0.5 and major bleeding occurred in 0.3% at 24 months (~0.2%/yr); however, outcomes were not stratified by dose, so appropriateness of reduction cannot be determined.

**Regional Asian labels:** [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] documents two decade-long shifts across Asia: from non-anticoagulation/warfarin toward DOACs (e.g., Hong Kong DOAC share rising from 10.8% [2012] to 60.7% [2022]), and from reduced toward standard dosing (e.g., Taiwan higher-dose share rising from 11.04% [2012] to 44.29% [2019–2020]). In COMBINE AF (10,202 Asians vs 61,471 non-Asians), disabling/fatal stroke on warfarin did not fall even at TTR >70% (1.76%/yr vs 1.85%/yr, P=0.792), establishing warfarin as a last-resort option in Asian AF patients.

| Region / Label | Dabigatran | Rivaroxaban | Apixaban | Edoxaban |
|---|---|---|---|---|
| United States | 75 mg BID if CrCl 15–30 mL/min | 15 mg QD if CrCl <50 mL/min | Standard global criteria | 30 mg QD if CrCl 15–50 mL/min |
| Europe (EMA) | 110 mg BID if age ≥80 yr or verapamil | 15 mg QD if CrCl 15–50 mL/min | Standard global criteria | 30 mg QD (CrCl 15–50, ≤60 kg, or strong P-gp inh.) |
| China | Follows EMA criteria | 15 mg QD if age >75 yr or low weight | Not approved in China | • 30 mg QD (EMA)<br>• 15 mg QD (ELDERCARE-AF criteria) |
| Hong Kong | Follows EMA criteria | Follows EMA criteria | Standard global criteria | • 30 mg QD (EMA)<br>• 15 mg QD (ELDERCARE-AF criteria) |
| Japan | 110 mg BID if ≥70 yr, CrCl 30–50, prior GI bleed, or oral P-gp inh. | **10 mg QD** if CrCl 15–50 mL/min (J-ROCKET AF; IIb/B) | Standard global criteria | • 30 mg QD (EMA)<br>• 15 mg QD (ELDERCARE-AF criteria) |
| South Korea | 110 mg BID if CrCl 30–50, ≥75 yr, high bleed risk, or NSAID/antiplatelet/P-gp inh. | Reduced dose if ≥80 yr or CrCl 15–50 | Standard global criteria | • 30 mg QD (EMA)<br>• 15 mg QD (≥80 yr, high bleed risk, CrCl 15–30) |
| Taiwan | 110 mg BID if CrCl 30–50, ≥75 yr, <50 kg, CHADS2 >3, or prior GI bleed | 10–15 mg QD if CrCl 15–50 mL/min | Standard global criteria | • 30 mg QD (EMA)<br>• 15 mg QD (>80 yr, ELDERCARE-AF factor) |
| Thailand | 110 mg BID if age ≥80 yr | 15 mg QD if CrCl 30–50 mL/min | Standard global criteria | 30 mg QD (EMA) |

### Organ Dysfunction, Extremes of Weight, Frailty, and Interactions

**Chronic kidney disease (CKD):** Always dose NOACs using **Cockcroft-Gault CrCl**, not MDRD or CKD-EPI, which overestimate GFR in older or low-weight patients (58.8% and 50.9%, producing discordant doses in 7.6% and 6.5%; [[sources/AF2-APHRS-2026|APHRS 2026 Part II]]). Recheck renal function every **CrCl/10 months** when CrCl ≤60 mL/min (e.g., CrCl 30 mL/min → every 3 months), and at least **4-monthly** at age ≥75 yr (especially dabigatran) or in frail patients ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). Dabigatran (80% renal clearance) is contraindicated below CrCl 30 mL/min in Europe; apixaban (27% renal) is the least renally dependent; edoxaban carries a 2015 FDA warning for reduced efficacy vs warfarin above CrCl 95 mL/min.

| Renal Band (CrCl / eGFR, mL/min) | Dabigatran | Rivaroxaban | Edoxaban | Apixaban | Guideline Notes |
|---|---|---|---|---|---|
| **>95** | 150/110 mg BID | 20 mg QD | **Caution** (FDA warning) | 5/2.5 mg BID | ESC 2026: DOAC > VKA at eGFR ≥30 (I/A; n=170,059: −14% TE, −19% bleeding) |
| **50–95** | 150/110 mg BID | 20 mg QD | 60/30 mg QD | 5/2.5 mg BID | Standard label dosing |
| **30–49** | 150/110 mg BID (110 if high bleed risk) | 15 mg QD | 30 mg QD | 5/2.5 mg BID | Recheck CrCl every 3–5 mo |
| **15–29 (CKD 4)** | • **Contraindicated in EU**<br>• US: 75 mg BID | 15 mg QD (caution) | 30 mg QD (caution) | 2.5 mg BID (caution) | [[sources/CVD-CKD-ESC-2026\|ESC 2026 CVD-CKD]]: FXa inhibitor preferred (IIa/B1) |
| **<15 or dialysis (CKD 5)** | Avoid | Avoid | Avoid | • ESC: 2.5 mg BID off dialysis<br>• 5 mg BID on dialysis (unless ≤60 kg or ≥80 yr) | • ESC 2026: individualized (IIa/C) or low-dose FXa (IIb/C)<br>• [[sources/AF2-APHRS-2026\|APHRS 2026 Part II]]: **VKA banned (III/B)**<br>• Apixaban 2.5 mg BID or rivaroxaban 10 mg QD (IIa/B)<br>• LAAO (IIb/B) |

[[sources/CVD-CKD-ESC-2026|ESC 2026 CVD-CKD]] (rating: very high) highlights that AF prevalence rises ~50% at eGFR 30–59, 2.4-fold below eGFR 30, and reaches 11.6% on kidney replacement therapy; existing stroke and bleeding scores are **not recommended below eGFR 30** (III/B and III/C; c-statistics 0.49–0.68). In VTE at eGFR ≥30, DOACs outperform LMWH plus VKA (I/B2; EINSTEIN major bleeding HR 0.54), with FXa inhibitors suggested at 15–29 and on dialysis (IIb/C). Antiarrhythmic dosing must adjust for renal clearance and QT (I/C): digoxin (~75% renal) requires major reduction below eGFR 30; amiodarone requires no adjustment and is not dialyzable; dronedarone reversibly raises creatinine (~9 µmol/L). On hemodialysis, RENAL-AF (n=154) and AXADIA-AFNET 8 stopped early with major bleeding exceeding ischemic events; VALKYRIE favored reduced-dose rivaroxaban over VKA; DANWARD and SACK are testing OAC vs no therapy (see [[concepts/Chronic-Kidney-Disease]]).

**Liver disease (Child-Pugh):** Rivaroxaban exposure more than doubles in Child-Pugh B and is contraindicated ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). Obtain baseline PT/INR, aPTT, CBC, renal, and hepatic panels, and screen for variceal bleeding or occult NSAID use.

| Child-Pugh Class | Score | Dabigatran | Apixaban | Edoxaban | Rivaroxaban |
|---|---|---|---|---|---|
| **A (mild)** | 5–6 pts | Standard | Standard | Standard | Standard |
| **B (moderate)** | 7–9 pts | Caution | Caution | Caution | **Avoid** |
| **C (severe)** | 10–15 pts | **Avoid** | **Avoid** | **Avoid** | **Avoid** |

**Extremes of body weight and bariatric surgery:** Patients <50 kg or >120 kg were underrepresented in pivotal trials; plasma trough monitoring is one of few accepted non-emergency indications ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]).

| Weight / BMI Category | Practical Recommendation | Key Agent Nuances |
|---|---|---|
| **<50 kg (BMI <12.5 kg/m²)** | • Caution<br>• Consider trough level or VKA | • RE-LY showed higher bleeding with dabigatran at BMI <20<br>• No RCT cutoff for off-label reduction |
| **50–60 kg (BMI 12.5–17.5)** | Apixaban or edoxaban preferred | • Dedicated dose-reduction criteria<br>• Check trough if using dabigatran/rivaroxaban |
| **60–120 kg (BMI 17.5–40)** | All NOACs at approved doses | Well represented across ARISTOTLE, ENGAGE AF-TIMI 48, and ROCKET-AF |
| **120–140 kg (BMI 40–50)** | • Caution<br>• Consider trough level or VKA | • Dabigatran trough ~21% lower >100 kg<br>• FXa PK shifts modest |
| **>140 kg (BMI ≥50)** | Check trough level (preferred over peak) or VKA | Minimal clinical outcome data |
| **Post-bariatric / gastric bypass** | • Individualized<br>• VKA often preferred | • Avoid rivaroxaban 15/20 mg (5/7 subtherapeutic in small study)<br>• If NOAC used, repeat peak and trough assays |

**Older adults, frailty, falls, and dementia:** More than 27,000 phase 3 participants were aged ≥75 yr (31%–43% of cohorts), yielding larger absolute risk reductions vs VKA ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). On the CSHA Clinical Frailty Scale (Table 13), fit-to-mildly frail patients tolerate NOACs, whereas end-of-life/terminal illness (<6 mo expectancy) precludes OAC. Annual falls exceed 25% above age 75 yr, but falling alone is not a contraindication (1999 Markov model: ~295 falls/yr needed for VKA subdural risk to outweigh stroke benefit). In [[sources/Low-Dose-Edoxaban-NEJM-2020|ELDERCARE-AF]] (rating: high; 984 Japanese patients ≥80 yr, mean age 86.6±4.2 yr, mean weight 50.6 kg, mean CrCl 36.3 mL/min, unsuitable for standard OAC), very low-dose edoxaban 15 mg QD reduced stroke or systemic embolism versus placebo (15 [2.3%/pt-yr] vs 44 [6.7%/pt-yr]; HR 0.34, 95% CI 0.19–0.61, P<0.001; ARD −4.4 pp/pt-yr; NNT ~23 pt-yr) without statistically significant excess ISTH major bleeding (20 [3.3%/pt-yr] vs 11 [1.8%/pt-yr]; HR 1.87, 95% CI 0.90–3.89, P=0.09; ARD +1.5 pp/pt-yr), though gastrointestinal bleeding (2.3% vs 0.8%; HR 2.85, 95% CI 1.03–7.88) and CRNM bleeding (14.5% vs 8.9%; HR 1.62, 95% CI 1.14–2.30) increased and all-cause death was unchanged (9.9% vs 10.2%; HR 0.97). Generalizability beyond Japan remains unconfirmed, and [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] cautions at age ≥90 yr with CrCl 15–29 mL/min. As supplementary evidence on *switching* rather than initiating therapy, [[sources/Safety-Switching-Vitamin-Circ-2024|FRAIL-AF]] (rating: medium; open-label pragmatic trial halted early in VKA-tolerant Dutch patients with TTR 65.3%–74.0%, 50.2% switched to rivaroxaban, underpowered for isolated major bleeding/stroke) found switching frail older AF patients (n=1,323, mean age 83.0 yr) from stable VKA to a NOAC increased ISTH major/CRNM bleeding over 344 days (15.3% vs 9.4%; ARD +5.9 pp; HR 1.69, 95% CI 1.23–2.32, P=0.00112), driven by CRNM bleeding (12.7% vs 7.4%; HR 1.77), with similar thromboembolism (2.4% vs 2.0%; HR 1.26). This supports avoiding routine unindicated switching of stable frail VKA users while preserving NOACs as first-line for new starts (see [[entities/Frailty-in-Cardiovascular-Disease]]).

**Drug-drug, anticancer, antiepileptic, herbal, and food interactions:** All four NOACs are P-gp substrates; CYP3A4 significantly clears apixaban (~25%) and rivaroxaban (~18%) only. EHRA 2021 color coding (Tables 5–9): **Red** = avoid (raised levels); **Orange** = label-directed dose reduction; **Yellow** = caution (polypharmacy / ≥2 yellow factors); **Dark blue** = avoid (lowered levels); **Light blue** = caution (lowered levels).

| Interacting Drug / Class | Mechanism | Dabigatran | Apixaban | Edoxaban | Rivaroxaban |
|---|---|---|---|---|---|
| **Verapamil** | P-gp + weak CYP3A4 inh. | **Orange** (110 mg BID; +12%–180%) | No data | Yellow (+53% SR) | Yellow (+40%) |
| **Dronedarone** | P-gp + CYP3A4 inh. | **Red** (avoid; +70%–100%) | Yellow | **Orange** (30 mg QD; +85%) | **Red** (avoid) |
| **Amiodarone / Quinidine** | Moderate P-gp inh. | Yellow (+12%–60% / +53%) | Yellow / no data | Yellow (+40% / +77%) | Yellow |
| **Diltiazem / Digoxin / Atorvastatin** | Weak or minimal | White | Yellow (+40% diltiazem) / White | No data / White | White |
| **Ticagrelor** | P-gp inh. | Yellow (load 2 h post-dose) | Yellow (monitor) | Yellow (monitor) | Yellow (monitor) |
| **Ketoconazole / Itraconazole** | Potent P-gp/BCRP + CYP3A4 inh. | **Red** (+140%–150%) | **Red** (+100%) | **Orange** (30 mg QD; +87%) | **Red** (+160%) |
| **HIV/COVID-19 PIs (ritonavir, lopinavir/r, darunavir/cobicistat)** | Strong P-gp + CYP3A4 inh. | **Red** (avoid) | **Red** (avoid) | **Red** (avoid) | **Red** (+153% ritonavir) |
| **Clarithromycin / Erythromycin** | P-gp + CYP3A4 inh. | Yellow | Yellow | **Orange** (erythro: 30 mg QD) | Yellow |
| **Rifampicin** | Strong P-gp/CYP3A4 ind. | **Dark blue** (−66%) | **Dark blue** (−54%) | Light blue (−35%) | **Dark blue** (−50%) |
| **Carbamazepine / Phenytoin / Valproate / St. John's wort** | Strong CYP3A4 + P-gp ind. | **Dark blue** (avoid) | Light/Dark blue | Light/Dark blue | **Dark blue** (avoid) |
| **Levetiracetam / Oxcarbazepine / Topiramate** | P-gp or CYP3A4 ind. | Light blue / no data | Light blue | Light blue | Light blue |
| **Brivaracetam, gabapentin, lacosamide, lamotrigine, pregabalin** | None expected | White | White | White | White |
| **Cyclosporine / Tacrolimus** | P-gp + CYP3A4 inh. | **Red** | Yellow / **Orange** | **Orange** (cyclos. 30 mg QD) | Yellow / **Orange** |
| **TKIs (imatinib, crizotinib, sunitinib), abiraterone, enzalutamide** | Strong P-gp / CYP3A4 mod. | **Red** | **Red** | **Red** | **Red** |
| **Vinblastine / Doxorubicin** | Strong P-gp ind. | **Dark blue** | **Dark blue** | **Dark blue** | **Dark blue** |
| **Naproxen / SSRIs / SNRIs** | P-gp / platelet PD effect | Yellow | Yellow (naproxen +55%) | Yellow | Yellow |
| **Food** | Absorption | Unaffected | Unaffected | Minimal (+6%–22%) | **Take 15/20 mg with food** (+39% AUC) |

*NG-tube / crushed tablets:* Apixaban, edoxaban, and rivaroxaban tablets may be crushed for nasogastric administration without bioavailability loss; **dabigatran capsules must never be opened** (+75% bioavailability). Levetiracetam interaction data remain sparse across compendia ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]).

### Coagulation Assays, Follow-Up, Adherence, and Dose Errors

**Assays and updated Table 11 expected plasma ranges:** Routine PT and aPTT cannot quantify NOAC activity, and PT must never be converted to an INR. Quantitative testing uses **dilute thrombin time (dTT)** or **ecarin chromogenic assay (ECA)** for dabigatran (a normal thrombin time excludes dabigatran; aPTT excludes only supratherapeutic levels), and calibrated **chromogenic anti-FXa** assays for FXa inhibitors ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). Emergency turnaround should be ≤30 min 24/7; point-of-care INR devices, TEG, and ROTEM are unreliable. Hold NOACs ≥24 h (≥48 h for lupus anticoagulant) before thrombophilia testing.

| Standard AF Dose | 2021 Peak (ng/mL) | 2021 Trough (ng/mL) | Change vs 2018 EHRA Edition | Preferred Quantitative Assay |
|---|---|---|---|---|
| **Dabigatran** (10–90th pct) | **52–383** | **28–215** | Lowered from 64–443 / 31–225 | Calibrated dTT or ECA (TT qualitative) |
| **Apixaban** (5–95th pct) | **69–321** | **34–230** | Unchanged (69–321 / 34–230) | Calibrated chromogenic anti-FXa |
| **Edoxaban** (5–95th pct) | **101–288** | **12–43** | Peak narrowed, trough lowered from 91–321 / 31–230 | Calibrated chromogenic anti-FXa |
| **Rivaroxaban** (5–95th pct) | **178–343** | **12–137** | Peak slightly widened from 184–343 / 12–137 | Calibrated chromogenic anti-FXa |

Routine monitoring is **not recommended** ([[sources/AF2-APHRS-2026|APHRS 2026 Part II]], III/A). Reserve measurement for emergencies, extreme weight, severe DDIs, advanced CKD/liver disease, or breakthrough stroke/major bleeding (IIb/C). In an Asian cohort (n=859), 15% had low and 9% had high troughs predicting stroke/SE (HR 2.78) and major bleeding (HR 2.63); in ENGAGE AF-TIMI 48, ischemic stroke exceeded major bleeding in Asians when edoxaban trough fell below 15 ng/mL.

**Follow-up, adherence, and bleeding-risk scores:** Review at 1 month post-initiation, then at least every 3 months. Labs (hemoglobin, renal, hepatic panels) are **yearly** in standard patients, **4-monthly** at age ≥75 yr or frailty (tightened from 6-monthly in 2018), and every **CrCl/10 months** when CrCl ≤60 mL/min ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). A high HAS-BLED score (≥3) is never grounds to withhold OAC; modify reversible factors (BP >160 mmHg, NSAIDs, alcohol, antiplatelets) and add a **proton pump inhibitor (PPI)** for high GI bleeding risk. Because NOAC activity wanes within 12–24 h, a single plasma level cannot prove adherence. Real-world adherence spans 38%–99% (generally higher with QD regimens, though stroke-rate impact is unclear); address poor adherence with nurse-led clinics, anticoagulation cards, pharmacy tracking, and blister packs, reserving VKA conversion solely so monitored INR can verify intake. A **SAMe-TT2R2 ≥3** predicts poor INR control when VKA is required.

| Dosing Error / Situation | Twice-Daily Agent (Apixaban, Dabigatran) | Once-Daily Agent (Edoxaban, Rivaroxaban) |
|---|---|---|
| **Missed dose** | • Take up to **6 h** late<br>• Skip thereafter (extend window to next dose if high stroke risk) | • Take up to **12 h** late<br>• Skip thereafter (same caveat) |
| **Double dose taken** | • Skip next scheduled dose<br>• Restart 24 h after double dose | Continue normal schedule (do not skip next day) |
| **Uncertain intake** | • Do not take extra<br>• Resume next scheduled slot | • If CHA2DS2-VASc ≥3, take another tablet 6–8 h later<br>• If ≤2, wait until next dose |

**Overdose without bleeding:** Obtain plasma levels and consider **activated charcoal 30–50 g** within 2–3 h (rivaroxaban has an absorption ceiling ≥50 mg). Maintain diuresis; hemodialysis removes **50%–60%** of dabigatran but <14% of FXa inhibitors. Reserve reversal agents for bleeding or confirmed dangerously high levels.

### Perioperative, Cardioversion, Post-Stroke, CAD/PCI, and Post-Ablation Scenarios

**Periprocedural management:** Do **not** bridge NOACs with heparin/LMWH (consistent with PAUSE and CORIDA, where residual levels ≥30 or ≥50 ng/mL did not independently predict bleeding; [[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). Table 12 stratifies **minor-risk** procedures (1–3 extractions, cataract, diagnostic endoscopy, simple CIED, standard ablation, routine angiography/PCI, IM vaccination: perform at trough, resume ≥6–8 h), **low-risk** (complex dental, biopsy endoscopy, minor orthopedic: resume 24 h), and **high-risk** (cardiac surgery, neurosurgery, neuraxial anesthesia, major abdominal/orthopedic/urologic, lead extraction, CTO PCI: resume ≥48–72 h; prophylactic LMWH if oral intake delayed). Pre-procedure hold: **FXa inhibitors** ≥24 h (low risk; ≥36 h if CrCl 15–29) and ≥48 h (high risk); **dabigatran** 24/36/48 h (low risk) and 48/72/96 h (high risk) across CrCl ≥80, 50–79, and 30–49 mL/min. For urgent cardiac surgery, EACTS suggests <30 ng/mL. Full tables live on [[concepts/NOAC-Perioperative]].

**Cardioversion and LAA thrombus:** For AF ≥48 h (or unknown duration), give ≥3 wk uninterrupted NOAC or perform TEE plus NOAC ≥2–4 h prior; continue ≥4 wk post-cardioversion regardless of score ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). For AF ≤48 h, consider TEE if CHA2DS2-VASc ≥3 men / ≥2 women (or ≥4 per 2018 threshold) or duration >12 h; low-risk patients may receive a single NOAC dose 2–4 h pre-procedure. Long-term OAC follows stroke risk, not cardioversion success. If LAA thrombus is present, defer cardioversion; resolution rates are **41.5%** (22/53) with rivaroxaban (X-TRA), **52%** (12/23) with apixaban vs 56% (10/18) with LMWH/VKA (EMANATE), and **89.5%** (17/19) vs 77.3% (17/22) in a small dabigatran study. [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] endorses DOACs for thrombus resolution (IIa/B) and mandates adherence/dose/DDI checks before declaring treatment failure (I/C).

**Acute ischemic stroke and post-stroke initiation:** IV thrombolysis may proceed if NOAC level is undetectable or last intake >48 h (normal renal function), after **idarucizumab reversal** for dabigatran, or (in selected FXa cases) 24–48 h post-dose / calibrated level <30 ng/mL; endovascular thrombectomy proceeds regardless ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). **Do not bridge with heparin** (COR 3; [[sources/ais-aha-2026|AHA 2026 AIS]]). In [[sources/elan-doac-timing-nejm-2023|ELAN]] (rating: very high; n=2,013, median NIHSS 3), imaging-guided early DOAC (≤48 h minor/moderate, d 6–7 major vs d 3–4, 6–7, 12–14) yielded a 30-d composite of 2.9% vs 4.1% (RD −1.18 pp, 95% CI −2.84 to 0.47), sICH 0.2% in both arms, and recurrent ischemic stroke 1.4% vs 2.5%; ELAN tested no formal hypothesis and excluded parenchymal hematoma and therapeutically anticoagulated patients ([[sources/ais-aha-2026|AHA 2026 AIS]], rating: very high). Complementing ELAN, [[sources/Optimal-Timing-Anticoagulation-Lancet-2024|OPTIMAS]] (rating: high; open-label single-country UK [93.7% White] noninferiority trial with revised 2 pp margin excluding parenchymal hematoma type 2; n=3,621 mITT) demonstrated 90-day noninferiority of early (≤4 d, mean 3.1 d) versus delayed (7–14 d, mean 8.3 d) DOAC initiation (composite 3.3% vs 3.3%; aRD 0.000, 95% CI −0.011 to 0.012; P for noninferiority = 0.0003; sICH 0.6% vs 0.7%, P=0.78). Synthesizing TIMING, ELAN, OPTIMAS, and START (CATALYST IPD meta-analysis, n=5,441: 30-d composite 2.1% vs 3.0%, OR 0.70, P=0.039; sICH 0.4% vs 0.4%), [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] gives **early DOAC ≤4 d for minor-to-moderate stroke (NIHSS ≤15) Class I/A**, superseding the 2021 EHRA consensus bands (TIA 1 d, TIA + lesion 1–3 d, mild ≥3 d, moderate ≥6–8 d, severe ≥12–14 d, hemorrhagic transformation ≥3–28 d). See [[concepts/AF-Special-Populations]] and [[entities/Ischemic-Stroke]] (incl. post-ICH resumption, typically ≥4–8 wk / ≥14 d depending on guideline and hematoma clearance).

**AF with CAD and ACS/PCI:** Four post-PCI RCTs (PIONEER AF-PCI, RE-DUAL PCI, AUGUSTUS, ENTRUST-AF PCI) established that DOAC plus P2Y12 inhibitor (predominantly clopidogrel) reduces major bleeding ~40%–42% vs VKA triple therapy.

| Clinical Setting | Default Timeline | Key Modifiers and Evidence |
|---|---|---|
| **Elective PCI (CCS)** | Triple ≤1 wk → Dual (NOAC + clopidogrel) to 6 mo → NOAC monotherapy | • New-generation DES + routine PPI<br>• Extend triple up to 30 d only if high stent-thrombosis risk |
| **ACS with PCI** | Triple ≤1 wk → Dual to 12 mo (6 mo if high bleed risk) → NOAC monotherapy | • Avoid ticagrelor/prasugrel in triple therapy<br>• Rivaroxaban 15 mg QD (10 mg CrCl 30–49) used in PIONEER AF-PCI |
| **Medically managed NSTE-ACS** | Dual (NOAC + clopidogrel) → NOAC monotherapy at 6–12 mo | Avoid triple therapy |
| **Chronic coronary syndrome (≥1 yr)** | **NOAC monotherapy** (Class I/A) | • [[sources/Antithrombotic-Therapy-Atrial-NEJM-2019\|AFIRE]] (rivaroxaban)<br>• [[sources/edoxaban-af-cad-nejm-2024\|EPIC-CAD]] (edoxaban ≥6 mo CCS)<br>• [[sources/adapt-af-des-nejm-2026\|ADAPT AF-DES]] (DOAC ≥12 mo) |
| **Post-CABG / LV thrombus** | • SAPT + NOAC then monotherapy at 1 yr (CABG)<br>• **VKA** for LV thrombus | • Avoid triple post-CABG<br>• Reserve off-label NOAC in LV thrombus only if INR impossible |

As supplementary evidence toward even shorter dual therapy, [[sources/Month-Versus-12-Lancet-2026|OPTIMA-AF]] (rating: medium; open-label single-country Japanese CCS-dominant [~94%] trial with >99% intravascular imaging, low-dose prasugrel 3.75 mg, wide 5.0 pp margin vs 4.3% control rate, and numerically higher mortality 4.1% vs 2.8%) met noninferiority for death/thromboembolism (5.4% vs 4.3%; ARD +1.1 pp, 95% CI −1.5 to 3.6; HR 1.25) and superiority for ISTH major/CRNM bleeding (4.5% vs 8.8%; ARD −4.4 pp, 95% CI −7.3 to −1.4; HR 0.50, P=0.0041; NNT ~23) with 1-month vs 12-month dual therapy after everolimus-eluting stent PCI (see [[concepts/AF-Stable-CAD-Antithrombotic]]).

**AF catheter ablation:** Perform ablation under **uninterrupted or minimally interrupted** NOAC (Class I/A; supported by AXAFA-AFNET, RE-CIRCUIT, ELIMINATE-AF, VENTURE-AF), giving IV heparin targeting ACT 300–350 s and resuming NOAC 3–5 h post-sheath removal ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]]). For **long-term post-ablation OAC**, [[sources/AF-ESC-2024|ESC 2024 AF]] and [[sources/AF-AHA-2023|AHA 2023 AF]] continue OAC based on stroke score regardless of rhythm success, whereas post-guideline [[sources/Antithrombotic-Therapy-Successful-NEJM-2026|OCEAN]] (rating: very high; n=1,284, 56 sites, ≥1 yr arrhythmia-free, mean CHA2DS2-VASc 2.2, median 36.0 mo) found rivaroxaban 15 mg QD was not superior to aspirin 70–120 mg QD for stroke, systemic embolism, or new covert embolic infarct ≥15 mm on brain MRI (5 [0.8%; 0.31/100 pt-yr] vs 9 [1.4%; 0.66/100 pt-yr]; RR 0.56, 95% CI 0.19–1.65; ARD −0.6 pp, 95% CI −1.8 to 0.5; P=0.28), with numerically higher fatal/major bleeding (1.6% vs 0.6%; HR 2.51, 95% CI 0.79–7.95) and significantly more CRNM bleeding (5.5% vs 1.6%; HR 3.51, 95% CI 1.75–7.03) and minor bleeding (11.5% vs 3.1%; HR 3.71). Complementing OCEAN, [[sources/Anticoagulation-Discontinuation-Catheter-JAMA-2025|ALONE-AF]] (rating: medium; open-label single-country South Korean trial with 9 total events, bleeding-weighted composite, intermittent Holter surveillance, and inappropriate control underdosing) reported fewer primary composite events (stroke, SE, or major bleeding) at 2 years after discontinuing OAC vs continuing DOAC in 840 recurrence-free patients (mean CHA2DS2-VASc 2.1: 0.3% vs 2.2%; AD −1.9 pp, 95% CI −3.5 to −0.3; P=0.02; NNT 53), driven entirely by lower major bleeding (0 vs 1.4%; AD −1.4 pp) with similar ischemic stroke (0.3% vs 0.8%). Citing both trials, [[sources/AF2-APHRS-2026|APHRS 2026 Part II]] adds a **Class IIb/A** cessation option at CHA2DS2-VASc 0–2 with rigorous continuous rhythm surveillance (see [[concepts/Catheter-Ablation-AF]]).

### Bleeding Management, Reversal, and Switching

Phase 3 trials confirm fewer intracranial and fatal bleeds on NOACs than warfarin. Stratify management by bleeding severity, last dose timing, renal/hepatic function, DDIs, and thromboembolic risk ([[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]], Figures 9–11).

| Severity Tier | Recommended Action and Exact Reversal Regimen | Caveats and Ineffective Agents |
|---|---|---|
| **Nuisance / minor** | • Delay up to 1 dose<br>• Local hemostasis and antifibrinolytics (e.g., tranexamic acid) | Do not administer reversal agents (APHRS III/C) |
| **Major, non-life-threatening** | • Source control (endoscopy/surgery), fluid/RBC resuscitation<br>• **Tranexamic acid 1 g IV q6h**, **desmopressin 0.3 µg/kg IV**, maintain diuresis<br>• Activated charcoal 30–50 g if ingestion ≤2 h<br>• Hemodialysis for dabigatran only | Resume OAC promptly once reversible cause controlled (within 3–7 d after GI bleed if stable; APHRS IIa/B) |
| **Life-threatening / critical site** | • **Dabigatran:** **idarucizumab 5 g IV** (two consecutive 2.5 g infusions/boluses; RE-VERSE AD)<br>• **Apixaban / rivaroxaban** (edoxaban off-label): **andexanet alfa** (ANNEXA-4) **low dose** (400 mg IV bolus at 30 mg/min + 480 mg over 2 h [4 mg/min]) if apixaban ≤5 mg, rivaroxaban ≤10 mg, edoxaban ≤30 mg <8 h/unknown OR any dose ≥8 h ago; **high dose** (800 mg IV bolus + 960 mg over 2 h [8 mg/min]) if higher dose <8 h/unknown<br>• **Fallback:** 4F-PCC or aPCC if specific reversal unavailable | • Idarucizumab may allow low dabigatran rebound at 12–24 h<br>• **Andexanet alfa binds UFH/LMWH (heparin resistance):** avoid before cardiopulmonary bypass (use PCC/aPCC or direct thrombin inhibitor); anti-FXa may rebound post-infusion<br>• **FFP, vitamin K, and protamine are ineffective** for NOAC reversal |

| Transition | Practical Switching Protocol (EHRA 2021 Figure 4) |
|---|---|
| **VKA → NOAC** | • Stop VKA<br>• Start NOAC immediately if INR ≤2.0; immediately or next day if 2.0–2.5<br>• Recheck in 1–3 d if 2.5–3.0; postpone if ≥3.0 |
| **NOAC → VKA** | • Co-administer until INR in range (use **half-dose edoxaban** bridge during overlap)<br>• Check INR after 3–5 d **before NOAC intake**: continue NOAC if <2.0; stop NOAC and recheck INR 1 d later if >2.0 |
| **NOAC → IV UFH** | Start UFH 12 h (BID NOAC) or 24 h (QD NOAC) after last dose (earlier if urgent, e.g., ACS) |
| **NOAC → LMWH** | Start at next scheduled NOAC dose time |
| **IV UFH → NOAC** | Start NOAC 2–4 h after stopping infusion |
| **LMWH → NOAC** | Start at next scheduled LMWH dose time |
| **NOAC → NOAC** | Start at next scheduled dose time (longer interval if clearance impaired) |

For breakthrough ischemic stroke on adequate OAC, apply the **4C-AF framework** ([[sources/AF2-APHRS-2026|APHRS 2026 Part II]], I/C): switch VKA→DOAC if TTR <70% (I/C), avoid routine DOAC→VKA or adding antiplatelet therapy (III/B), and reserve switching between DOACs for shared decision-making (IIb/B).

## Other Subtopics & Lower-Level Evidence

**Anticoagulation after left atrial appendage occlusion (LAAO):** Standard empirical therapy post-LAAO uses short-term OAC or dual antiplatelet therapy (DAPT) followed by long-term single antiplatelet therapy. Two randomized trials now compare early DOAC against DAPT during endothelialization. In [[sources/Low-Dose-Direct-JAMACardiol-2024|ADALA]] (rating: high; n=90, 3 European sites, halted early at ~60% accrual, fragility index 1), 3 months of low-dose apixaban 2.5 mg BID lowered a composite of thromboembolism, device-related thrombosis (DRT), and BARC ≥3 major bleeding versus DAPT (2 [4.6%] vs 10 [21.7%]; HR 0.19, 95% CI 0.04–0.88, P=0.02), driven by lower DRT (0% vs 4 [8.7%]; P=0.045) and fewer total bleeds (2 [4.6%] vs 13 [28.3%]; HR 0.14, 95% CI 0.03–0.63, P=0.002), with no difference in major bleeding (2 [4.6%] vs 6 [13.0%]; HR 0.34, 95% CI 0.07–1.69, P=0.17). In the larger [[sources/Anticoagulation-Versus-Dual-Circ-2025|ANDES]] trial (rating: very high; n=510 safety cohort, 399 per-protocol TEEs, 14 centers, mean HAS-BLED 3.4–3.6, Watchman/FLX 47.5%, Amulet 46.7%, 76.3% apixaban in the DOAC arm), 60-day DOAC did not achieve superiority over DAPT for core-lab DRT (3/205 [1.5%] vs 8/194 [4.1%]; diff −2.7%, 95% CI −6.0% to 0.6%, P=0.110; mITT 5/221 [2.3%] vs 8/218 [3.7%], P=0.386), yet significantly reduced the composite safety outcome of death, stroke, bleeding, or site-reported DRT (52 [22.5%] vs 82 [34.9%]; diff −12.4%, 95% CI −20.6% to −4.2%, P=0.003), driven by fewer overall bleeds (44 [17.4%] vs 64 [24.9%]; diff −7.5%, 95% CI −14.6% to −0.4%, P=0.038) and site-reported DRTs (2 [0.8%] vs 9 [3.5%]; P=0.034). Beyond day 45, in [[sources/Half-NOAC-LAAO-EHJ-2026|HALO-SCE]] (rating: medium; n=164, Watchman or Watchman FLX without device thrombus or major leak at 45 days), half-dose rivaroxaban 10 mg QD reduced new silent cerebral embolic lesions versus antiplatelet therapy (12.2% vs 31.7%; P=0.005) and improved 12-month MMSE (+2.56 points) and MoCA (+2.67 points). The clinical composite was numerically lower (2.4% vs 11.0%; P=0.057) with no major bleeding on rivaroxaban vs 3.7% on antiplatelet therapy. Because HALO-SCE was small, open-label, imaging-powered, and device-specific, it does not govern days 0–45 or support lifelong anticoagulation (see [[entities/LAAO]]).

**Investigational factor XI/XIa inhibition:** Factor XI inhibitors aim to lower bleeding while preserving stroke prevention, but remain unavailable clinically (see [[concepts/Factor-XI-Inhibition]]). In phase 2b [[sources/abelacimab-azaleatimi71-nejm-2025|AZALEA-TIMI 71]] (rating: high; n=1,287), abelacimab cut major/CRNM bleeding by 62%–69% vs rivaroxaban (2.64 and 3.22 vs 8.38 per 100 PY) without stroke-prevention power. Conversely, phase 3 [[sources/asundexian-oceanicaf-nejm-2025|OCEANIC-AF]] (rating: very high; n=14,810) stopped early because asundexian reduced major bleeding by 68% vs apixaban but increased stroke or systemic embolism **3.8-fold** (HR 3.79). Ongoing trials include LIBREXIA-AF (milvexian) and LILAC-TIMI 76 (abelacimab vs placebo).

**Additional EHRA 2021 practical scenarios:**
- **COVID-19 and telemonitoring:** Routine review via telemonitoring reduces INR-clinic exposure without "file and forget" prescribing; treat IM vaccination as a minor-risk procedure (omit morning dose, fine-gauge needle, firm pressure 2–5 min; resume QD 3 h later if high risk or BID next dose).
- **Thrombocytopenia and HIT/HITT:** Platelets >50,000/µL permit standard/label-adjusted DOAC with close monitoring; 20,000–50,000/µL warrant multidisciplinary review and possible half-dose NOAC; <20,000/µL generally contraindicate OAC. Growing evidence supports NOACs as alternatives in HIT/HITT because they do not complex with PF4 antibodies.
- **Ethnicity and malignancy:** Phase 3 trials enrolled only 1%–1.3% Black patients alongside >8,600 Asians (12.7%–16%) and 6.9%–19.8% Hispanics; NOACs preserved efficacy with pronounced ICH reduction in Asians. In cancer-associated VTE (Hokusai-VTE Cancer, SELECT-D, CARAVAGGIO), edoxaban and rivaroxaban increased GI bleeding in GI tumors while apixaban showed similar safety to dalteparin; in AF with malignancy, meta-analyses favor NOACs over warfarin with cardio-oncology DDI review and PPI protection (see [[concepts/Cancer-Associated-VTE]]).
- **VKA optimization (Table 15):** For remaining warfarin users (target TTR >70%), adjust weekly dose (INR ≤1.5: +15%/wk; 1.6–1.9: +10%/wk; 3.0–3.9: −10%/wk; 4.0–4.9: hold 1 dose then −10%/wk; ≥5.0: hold until INR 2–3 then −15%/wk).
- **Provenance note:** This page upgrades its practical anchor from [[sources/noac-ehra-2018|EHRA 2018 NOAC Guide]] to [[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]] while retaining historical cross-references (2018 Type 1/2 valvular labels, 6-monthly vs 4-monthly elderly labs, and earlier Table 11 plasma ranges).

## Knowledge Gaps

- **No head-to-head AF DOAC trial:** All inter-agent comparisons in AF are indirect; [[sources/NOAC-VTE-COBRRA-NEJM-2026|COBRRA]] compares apixaban vs rivaroxaban directly only in venous thromboembolism.
- **No outcome validation for plasma-level monitoring:** Expected peak/trough ranges and the <30 ng/mL emergency threshold lack RCT evidence showing level-guided dose adjustment prevents stroke or bleeding.
- **Cardioversion below 48 hours:** The 48-hour threshold is not binary (risk accrues at 12–48 h), and no trial defines the minimum post-cardioversion anticoagulation window for brief AF.
- **TAVI and GALILEO discordance:** EHRA 2021 classifies TAVI with AF as eligible, whereas GALILEO showed harm with rivaroxaban after TAVI without an AF indication; optimal antithrombotic therapy remains context-dependent ([[concepts/TAVI]]).
- **Cancer and AF GI bleeding:** Lower-GI and upper-GI tumor bleeding signals on edoxaban and rivaroxaban leave optimal agent selection in active GI malignancy contested ([[concepts/Cancer-Associated-VTE]]).
- **ESC 2026 apixaban <15 mL/min ladder contradiction:** [[sources/CVD-CKD-ESC-2026|ESC 2026 CVD-CKD]] recommends apixaban 2.5 mg BID below eGFR 15 off dialysis, yet 5 mg BID on dialysis unless weight ≤60 kg or age ≥80 yr — a *higher* dose on dialysis that drops the creatinine criterion.
- **CHA2DS2-VA vs CHA2DS2-VASc:** [[sources/AF-ESC-2024|ESC 2024 AF]] removes female sex (CHA2DS2-VA), whereas [[sources/2021-European-Heart-Europace-2021|EHRA 2021 NOAC Guide]], [[sources/AF-AHA-2023|AHA 2023 AF]], [[sources/AF2-APHRS-2026|APHRS 2026 Part II]], and trial cohorts retain CHA2DS2-VASc; a score of 1 carries different meanings across sections ([[concepts/CHA2DS2-VA]]).
- **Factor XI inhibition:** Uncoupling thrombosis from hemostasis failed its first phase 3 efficacy test ([[sources/asundexian-oceanicaf-nejm-2025|OCEANIC-AF]]); phase 3 results for milvexian and abelacimab are pending.
- **Post-LAAO antithrombotic regimen and dosing ([[sources/Anticoagulation-Versus-Dual-Circ-2025|ANDES]], [[sources/Low-Dose-Direct-JAMACardiol-2024|ADALA]], [[sources/Half-NOAC-LAAO-EHJ-2026|HALO-SCE]]):** Early post-LAAO DOAC reduced bleeding versus DAPT in ANDES (60 days, standard dose) and lowered a DRT-driven composite in ADALA (90 days, apixaban 2.5 mg BID), yet ANDES was underpowered for DRT superiority without blinded clinical-event adjudication and ADALA stopped early (n=90, fragility index 1). Optimal DOAC dose (standard vs reduced), single-antiplatelet alternatives, 1-year DRT/stroke trajectories, and lifelong therapy beyond day 45 (HALO-SCE) remain unresolved.
- **Switching frail stable VKA users (FRAIL-AF vs observational data):** [[sources/Safety-Switching-Vitamin-Circ-2024|FRAIL-AF]] showed higher CRNM bleeding when switching frail VKA-tolerant patients to NOACs, conflicting with COMBINE AF and a 7-year Taiwanese cohort that favored DOACs ([[sources/AF2-APHRS-2026|APHRS 2026 Part II]]).
- **Post-ablation OAC cessation:** [[sources/Antithrombotic-Therapy-Successful-NEJM-2026|OCEAN]] and [[sources/Anticoagulation-Discontinuation-Catheter-JAMA-2025|ALONE-AF]] challenge lifelong OAC mandates in [[sources/AF-ESC-2024|ESC 2024 AF]] and [[sources/AF-AHA-2023|AHA 2023 AF]] for lower-risk recurrence-free patients (reflected in APHRS IIb/A), yet both trials were underpowered for ischemic stroke and excluded high-risk structural disease.
- **Minor EHRA 2021 internal inconsistencies:** Table 2 prints CrCl 15–49 mL/min for edoxaban/rivaroxaban while Figure 7 marks 50 mL/min; Table 4 prints "CYP2A4" instead of CYP3A4; Figure 19 box text cites lifelong OAC at CHA2DS2-VASc ≥1 (men) / ≥2 (women) versus main text Class I at ≥2 / ≥3.

## Related Topics & Sources

### Related Topics

| Spoke Page | Focus |
|---|---|
| [[concepts/NOAC-Perioperative]] | Full procedural bleeding tiers, hold schedules, and resumption protocols |
| [[concepts/AF-Stable-CAD-Antithrombotic]] | Post-PCI dual/triple therapy and chronic CAD DOAC monotherapy trials |
| [[concepts/AF-Special-Populations]] | Post-stroke initiation, post-ICH, cancer, ACS, and postoperative AF |
| [[concepts/Chronic-Kidney-Disease]] | Detailed renal staging, dialysis evidence, and ESC 2026 CVD-CKD rules |
| [[concepts/CHA2DS2-VA]] | Transatlantic stroke-risk score debate (CHA2DS2-VA vs CHA2DS2-VASc) |
| [[concepts/Catheter-Ablation-AF]] | Peri-ablation and post-ablation anticoagulation pathways |
| [[entities/Ischemic-Stroke]] | Acute stroke thrombolysis, ELAN/OPTIMAS/CATALYST, and post-ICH timing |
| [[entities/LAAO]] | Device-based stroke prevention and post-implant antithrombotic regimens |

Additional related pages: [[concepts/AF-CARE]] (stroke-prevention pillar), [[concepts/Subclinical-AF]] (device-detected AF; ARTESiA/NOAH-AFNET 6), [[concepts/Venous-Thromboembolism-Anticoagulation]] (VTE dosing schedules), [[concepts/Cancer-Associated-VTE]] (malignancy anticoagulation), [[concepts/Factor-XI-Inhibition]] (investigational class), [[concepts/TAVI]] (GALILEO signal), [[entities/Atrial-Fibrillation]], and [[entities/Frailty-in-Cardiovascular-Disease]].

### Sources

**Core Practical Guides and Guidelines**
- [[sources/2021-European-Heart-Europace-2021|2021 EHRA Practical Guide on NOACs in AF]] (primary practical anchor; rating: very high)
- [[sources/AF-ESC-2024|2024 ESC Guidelines for Atrial Fibrillation]] (rating: very high)
- [[sources/AF-AHA-2023|2023 ACC/AHA/ACCP/HRS Guidelines for Atrial Fibrillation]] (rating: very high)
- [[sources/AF2-APHRS-2026|2026 APHRS Guidelines (Part II): Stroke Prevention in AF]] (rating: very high)
- [[sources/CVD-CKD-ESC-2026|2026 ESC Guidelines on CVD and Chronic Kidney Disease]] (rating: very high)
- [[sources/ais-aha-2026|2026 AHA/ASA Acute Ischemic Stroke Guidelines]] (rating: very high)
- [[sources/noac-ehra-2018|2018 EHRA Practical Guide on NOACs in AF]] (historical baseline; rating: high)

**Primary Randomized Trials**
- [[sources/Low-Dose-Edoxaban-NEJM-2020|ELDERCARE-AF (NEJM 2020)]]: edoxaban 15 mg QD in very elderly Japanese AF (rating: high)
- [[sources/Antithrombotic-Therapy-Successful-NEJM-2026|OCEAN (NEJM 2026)]]: rivaroxaban 15 mg vs aspirin post-ablation (rating: very high)
- [[sources/single-af-nejm-2026|SINGLE-AF (NEJM 2026)]]: anticoagulation at CHA2DS2-VASc 1 (men) / 2 (women) (rating: high)
- [[sources/elan-doac-timing-nejm-2023|ELAN (NEJM 2023)]]: imaging-guided early DOAC post-stroke (rating: very high)
- [[sources/Antithrombotic-Therapy-Atrial-NEJM-2019|AFIRE (NEJM 2019)]]: rivaroxaban monotherapy in stable CAD (rating: very high)
- [[sources/edoxaban-af-cad-nejm-2024|EPIC-CAD (NEJM 2024)]]: edoxaban monotherapy in stable CAD (rating: very high)
- [[sources/adapt-af-des-nejm-2026|ADAPT AF-DES (NEJM 2026)]]: DOAC monotherapy ≥12 mo post-DES (rating: very high)
- [[sources/Anticoagulation-Versus-Dual-Circ-2025|ANDES (Circulation 2025)]]: short-term DOAC vs DAPT for 60 days post-LAAO (rating: very high)
- [[sources/Low-Dose-Direct-JAMACardiol-2024|ADALA (JAMA Cardiol 2024)]]: low-dose apixaban 2.5 mg BID vs DAPT for 3 months post-LAAO (rating: high)
- [[sources/Half-NOAC-LAAO-EHJ-2026|HALO-SCE (EHJ 2026)]]: half-dose rivaroxaban post-LAAO (rating: medium)
- [[sources/abelacimab-azaleatimi71-nejm-2025|AZALEA-TIMI 71 (NEJM 2025)]]: abelacimab vs rivaroxaban (rating: high)
- [[sources/asundexian-oceanicaf-nejm-2025|OCEANIC-AF (NEJM 2025)]]: asundexian vs apixaban (rating: very high)
- [[sources/NOAC-VTE-COBRRA-NEJM-2026|COBRRA (NEJM 2026)]]: apixaban vs rivaroxaban in VTE (context)

**Supplementary Trials (`tier: supplementary`)**
- [[sources/Safety-Switching-Vitamin-Circ-2024|FRAIL-AF (Circulation 2024)]]: switching frail stable VKA users to NOACs (rating: medium)
- [[sources/Optimal-Timing-Anticoagulation-Lancet-2024|OPTIMAS (Lancet 2024)]]: early vs delayed DOAC post-stroke (rating: high)
- [[sources/Anticoagulation-Discontinuation-Catheter-JAMA-2025|ALONE-AF (JAMA 2025)]]: discontinuing OAC post-ablation (rating: medium)
- [[sources/Month-Versus-12-Lancet-2026|OPTIMA-AF (Lancet 2026)]]: 1-mo vs 12-mo DAT post-PCI (rating: medium)
