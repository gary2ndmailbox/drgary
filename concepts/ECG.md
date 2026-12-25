---
dg-publish: true
title: "ECG Interpretation"
tags: [electrocardiography, ECG, diagnosis, cardiac-electrophysiology, clinical-assessment, guidelines]
last_updated: 2026-12-26
aliases: ["ECG", "Electrocardiogram", "12-Lead ECG", "Electrocardiography"]
summary: "Master hub for 12-lead ECG interpretation, summarizing normal adult limits, systematic reading sequence, AHA/ACCF/HRS standardization rules, acute ischemia/OMI patterns, conduction blocks, chamber hypertrophy, lead standards, and AI-assisted ECG limitations."
---

# ECG Interpretation

## Introduction

The 12-lead electrocardiogram (ECG) records cardiac surface potentials across six limb and six precordial views and anchors nearly every acute and chronic cardiology decision. Structured interpretation follows a fixed sequence of rate, rhythm, axis, intervals, QRS morphology, ST-T segments, chamber enlargement, and comparison with prior tracings.

- **Ischemia & repolarization:** [[concepts/ST-T-Changes|ST-T Changes]] (primary vs secondary changes and OMI patterns), [[concepts/Hyperacute-T-waves|Hyperacute T-Waves]], [[concepts/Wellens-Syndrome|Wellens Syndrome]], [[concepts/Q-Wave-Remodeling|Q-Wave Remodeling]], [[concepts/Sgarbossa-Criteria|Sgarbossa Criteria]] (LBBB and pacing), and [[concepts/Cardiac-Memory|Cardiac Memory]].
- **Conduction & hypertrophy:** [[concepts/ECG-Conduction-Disturbances|Conduction Disturbances]], [[concepts/LBBB-Criteria|LBBB Criteria]], [[concepts/RBBB|RBBB]], [[concepts/Fascicular-Blocks|Fascicular Blocks]], [[concepts/Inter-Atrial-Block|Inter-Atrial Block]], and [[concepts/ECG-Ventricular-Hypertrophy|Ventricular Hypertrophy]].
- **Rhythm, standards & emerging tools:** [[concepts/Wide-Complex-Tachycardia|Wide-Complex Tachycardia]], [[concepts/ECG-Lead-Standards|ECG Lead Standards]], [[entities/Vectorcardiography|Vectorcardiography]], and [[entities/PMCardio-Queen-of-Hearts|PMCardio Queen of Hearts]].

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Acute chest pain ECG acquisition and triage | • Acquire and interpret a 12-lead ECG within 10 min of emergency arrival<br>• Review prehospital tracings, prior ECGs, and serial recordings<br>• Route tracings into STEMI/STEMI-equivalent, ischemic non-ST-elevation, or nonischemic accelerated-pathway tiers | • 2022 ACC ECDP formalizes STEMI-equivalent patterns (posterior MI, de Winter, hyperacute T waves, modified Sgarbossa)<br>• New LBBB alone is no longer treated as a STEMI equivalent<br>• Traditional STEMI thresholds miss up to 1 in 4 occlusions managed as NSTEMI | • AHA/ACCF/HRS 2009: consensus scientific statement, no formal COR/LOE ([[sources/ecg-ischemia-aha-2009\|AHA/ACCF/HRS 2009 Part VI]])<br>• ACC 2022 ECDP: expert consensus pathway, no formal COR/LOE ([[sources/2022-ACC-Expert-JACC-2022\|ACC 2022 ECDP]])<br>• 5th UDMI 2026: consensus task force, no formal COR/LOE ([[sources/5thMI-AHA-2026\|5th UDMI 2026]]) |
| Normal limits and J-point thresholds | • Apply age-, sex-, and race-specific upper limits for J-point elevation and ST-T variants<br>• In V2 to V3, abnormal J-point elevation is ≥0.25 mV (men <40 yr), ≥0.20 mV (men ≥40 yr), and ≥0.15 mV (women)<br>• In all other standard leads, ≥0.10 mV is abnormal | • Older bedside habits apply a uniform 0.1 mV threshold across leads<br>• Upper normal J-point elevation in V2 differs threefold between young Black men and older White women<br>• Posterior (V7 to V9) and right-sided (V3R to V4R) leads use 0.05 mV thresholds in most adults | • AHA/ACCF/HRS 2009: consensus scientific statement, no formal COR/LOE ([[sources/ecg-sttu-aha-2009\|AHA/ACCF/HRS 2009 Part IV]])<br>• 5th UDMI 2026: consensus task force, no formal COR/LOE ([[sources/5thMI-AHA-2026\|5th UDMI 2026]]) |
| Conduction and bundle-branch block definitions | • Measure QRS duration globally (earliest onset to latest offset across all leads)<br>• Complete block is QRS ≥120 ms with characteristic morphology; incomplete block is 110 to 119 ms<br>• Discourage "bifascicular block" and "trifascicular block" umbrella labels | • 2009 AHA/ACCF/HRS definitions remain the automated vendor standard<br>• Strauss strict LBBB criteria aim to capture "true LBBB" mechanistically but remain contested for CRT selection<br>• Global QRS measurement exceeds single-lead values used to derive CRT thresholds (e.g., ≥150 ms) | AHA/ACCF/HRS 2009: consensus scientific statement, no formal COR/LOE ([[sources/ecg-bbb-aha-2009\|AHA/ACCF/HRS 2009 Part III]]) |
| Chamber hypertrophy and atrial abnormality | • Treat LVH voltage criteria as supporting evidence, not standalone diagnoses<br>• Accompanying secondary ST-T abnormality carries primary prognostic weight<br>• Assess atrial abnormality via P-wave morphology and duration, including inter-atrial block when P >120 ms | • AHA 2009 cautions against relying on isolated voltage thresholds because specificity is limited<br>• ESC 2025 atrial cardiomyopathy consensus integrates inter-atrial block and P-wave duration into atrial remodeling assessment | • AHA/ACCF/HRS 2009: consensus scientific statement, no formal COR/LOE ([[sources/ecg-chambers-aha-2009\|AHA/ACCF/HRS 2009 Part V]])<br>• ESC 2025: consensus statement, no formal COR/LOE ([[sources/atrial-cmp-esc-2025\|ESC 2025 Atrial CMP]]) |
| Recording, display, and automated reporting | • Standardize lead placement and avoid treating Mason-Likar torso placement as interchangeable for serial ST comparisons<br>• Enable Cabrera frontal sequence (aVL, I, -aVR, II, aVF, III) to display contiguous territories<br>• Treat automated computer statements as a second reader, never the final report | • Automated labeling of ambiguous diagnoses such as "Brugada pattern" is discouraged<br>• Vendor algorithms are not standardized or audited across manufacturers and show up to 2-fold variation in ACS detection | • AHA/ACCF/HRS 2007: consensus scientific statement, no formal COR/LOE ([[sources/ecg-technology-aha-2007\|AHA/ACCF/HRS 2007 Part I]])<br>• AHA/ACCF/HRS 2009: consensus scientific statement, no formal COR/LOE ([[sources/ecg-bbb-aha-2009\|AHA/ACCF/HRS 2009 Part III]]) |

## Detailed Discussion

### Bioelectric Basis and Systematic Reading Sequence
The electrocardiogram records the potential difference between surface electrodes plotted as voltage against time across 12 standard views: six frontal-plane limb leads and six horizontal-plane precordial leads ([[sources/ecg-technology-aha-2007|AHA/ACCF/HRS 2007 Part I]], rating: high). Reading every tracing in the same order (rate, rhythm, axis, intervals [P wave, PR, QRS, QT], QRS morphology, ST-T segment, chamber enlargement, and comparison with a prior tracing) prevents anchoring on a single prominent waveform. A wide-complex tachycardia is a rhythm diagnosis first before morphology rules are applied; see [[concepts/Wide-Complex-Tachycardia]].

Comparison with prior ECGs exposes rate-dependent conduction defects, pseudo-normalization of Q waves, and dynamic ST-T shifts that a single 10-second strip cannot reveal ([[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 Part IV]], rating: high). A normal single ECG does not exclude acute disease, so serial tracings and clinical context remain essential ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high).

### Normal Adult Values and Measurement Standards
Global interval measurement (earliest QRS onset to latest offset across all leads) is preferred over single-lead measurement, yet yields systematically longer durations ([[sources/ecg-technology-aha-2007|AHA/ACCF/HRS 2007 Part I]], rating: high).

| Measure | Adult Normal Limit | Clinical Notes |
| --- | --- | --- |
| Heart rate | 60 to 100 beats/min | Rate-dependent conduction defects are common outside this range |
| PR interval | 120 to 200 ms | Shorter in children |
| QRS duration | ≤110 ms | • >110 ms is abnormal<br>• Global measurement across all leads preferred |
| Frontal plane axis | -30° to +90° | Normal range widens at younger ages |
| J-point elevation (V2 to V3) | Up to 0.20 to 0.25 mV by age and sex | • Steeply downsloping normal variant vs horizontal ischemic morphology<br>• Threefold normal range span across demographic groups |
| J-point elevation (other leads) | Up to 0.10 mV | Same threshold for men and women |
| J-point depression | • ≥0.05 mV in V2 to V3 abnormal<br>• ≥0.10 mV elsewhere abnormal | Horizontal or downsloping morphology increases specificity for ischemia |

([[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 Part IV]], rating: high; [[sources/ecg-bbb-aha-2009|AHA/ACCF/HRS 2009 Part III]], rating: high)

### Ischemia, ST-T Distinction, and OMI Patterns
The primary-versus-secondary ST-T distinction is the single highest-yield rule in ECG interpretation ([[sources/STT-mechanism-ACA-2026|STT Mechanism 2026]], rating: medium). Primary changes arise directly from myocardial processes (ischemia, electrolyte disturbance, tachycardia) after a normal QRS complex, whereas secondary changes follow abnormal depolarization in LBBB, LVH, pre-excitation, PVCs, or ventricular pacing and are discordant to the QRS by mechanism.

Localization uses contiguous lead territories and gains specificity from reciprocal ST depression in electrically opposite leads ([[sources/ecg-ischemia-aha-2009|AHA/ACCF/HRS 2009 Part VI]], rating: very high). Because standard STEMI thresholds detect only 43% of acute coronary occlusions in published meta-analyses and miss 38% (20/53) of total LAD occlusions across serial ECGs, recognizing occlusion myocardial infarction (OMI) patterns — including [[concepts/Hyperacute-T-waves|hyperacute T waves]], [[concepts/Wellens-Syndrome|Wellens syndrome]], de Winter morphology, terminal QRS distortion, and [[concepts/Sgarbossa-Criteria|Sgarbossa criteria]] — is central to acute triage ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). Full detail: [[concepts/ST-T-Changes]].

### Conduction Disturbances and Chamber Hypertrophy
QRS duration and morphology separate complete bundle-branch block (≥120 ms) from incomplete block (110 to 119 ms). Axis shifts without substantial QRS widening reflect [[concepts/Fascicular-Blocks|fascicular blocks]], which can simulate or conceal infarction and mask RBBB. Pre-excitation produces a short PR interval, delta wave, and wide QRS, and its risk cannot be graded from the resting surface ECG ([[sources/ecg-bbb-aha-2009|AHA/ACCF/HRS 2009 Part III]], rating: high). Full detail: [[concepts/ECG-Conduction-Disturbances]].

Voltage criteria for ventricular hypertrophy have limited specificity and serve as supporting evidence; the accompanying ST-T abnormality carries most of the prognostic weight ([[sources/ecg-chambers-aha-2009|AHA/ACCF/HRS 2009 Part V]], rating: high). Atrial enlargement and [[concepts/Inter-Atrial-Block|inter-atrial block]] (P wave >120 ms) are evaluated from P-wave duration and morphology ([[sources/atrial-cmp-esc-2025|ESC 2025 Atrial CMP]], rating: high). Full detail: [[concepts/ECG-Ventricular-Hypertrophy]].

### Recording Standards and Lead Configuration
Lead placement directly alters the tracing: misplacement of V1 to V6 or limb electrodes fabricates pseudoinfarction patterns and axis shifts ([[sources/ecg-technology-aha-2007|AHA/ACCF/HRS 2007 Part I]], rating: high). Mason-Likar torso electrode placement shifts frontal voltages and is not interchangeable with standard 12-lead limb placement for serial ST-segment comparison. The Cabrera display sequence (aVL, I, −aVR, II, aVF, III) arranges frontal leads in anatomically contiguous order and is endorsed as the preferred alternative frontal display ([[sources/ecg-ischemia-aha-2009|AHA/ACCF/HRS 2009 Part VI]], rating: very high). Full detail: [[concepts/ECG-Lead-Standards]].

## Other Subtopics & Evidences

- **Automated and AI-ECG interpretation:** Automated machine statements remain unstandardized across vendors, and AHA statements discourage automated labeling of ambiguous entities such as "Brugada pattern" ([[sources/ecg-bbb-aha-2009|AHA/ACCF/HRS 2009 Part III]]). Deployment-shift performance has been directly measured: an AI-ECG model trained in hospital populations dropped from AUC 82.5% to 71.0% in community-dwelling adults with a 7.5% structural heart disease prevalence, yielding a positive predictive value of only 14.1% at a balanced threshold ([[sources/AI-ECG-SHD-JACC-2026|AI-ECG SHD JACC 2026]], rating: low — single community cohort, different model).
- **AI OMI detection:** In the DOMI-ARIGATO LAD TIMI-0 sub-study (53 cases), both an expert interpreter and [[entities/PMCardio-Queen-of-Hearts|PMCardio Queen of Hearts]] achieved 100% sensitivity on the initial ECG compared with 62% (33/53) for serial standard STEMI criteria (P<0.0001), though specificity was not calculable in that sub-analysis ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high).
- **Orthogonal representation:** [[entities/Vectorcardiography|Vectorcardiography]] captures the same cardiac electrical dipole across orthogonal X-Y-Z axes, clarifying spatial QRS-T loops and QRS area in conduction disease and ischemia.

## Knowledge Gaps

- **Global versus single-lead QRS calibration:** Global QRS measurement is recommended over single-lead measurement, yet clinical thresholds such as QRS ≥150 ms for CRT were derived largely from single-lead or unstandardized measurements and have not been recalibrated ([[sources/ecg-technology-aha-2007|AHA/ACCF/HRS 2007 Part I]]).
- **STEMI criteria as a reperfusion gatekeeper:** Contemporary thresholds miss 38% of total LAD occlusions and have ~43% sensitivity across acute coronary occlusions overall, yet prospective outcome trials replacing STEMI thresholds with OMI-based activation are lacking ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]]).
- **Terminology discordance:** Terms such as "bifascicular block," "trifascicular block," and automated "Brugada pattern" remain widespread in clinical practice despite AHA/ACCF/HRS 2009 recommendations discouraging them ([[sources/ecg-bbb-aha-2009|AHA/ACCF/HRS 2009 Part III]]).
- **Strict LBBB definition:** Strauss criteria capture "true LBBB" mechanistically, yet a direct comparison showed no CRT response advantage over conventional definitions ([[sources/lbbb-evg-ane-2019|LBBB EVG ANE 2019]], rating: high).
- **LVH versus superimposed ischemia:** No validated rule reliably distinguishes LVH-related secondary ST-T changes from superimposed acute ischemia, a frequent diagnostic dilemma in hypertensive heart disease and HCM ([[sources/STT-mechanism-ACA-2026|STT Mechanism 2026]]).
- **Universal application of demographic limits:** Population-specific J-point normal limits vary substantially by age, sex, and race, yet clinicians routinely apply a single 0.1 mV threshold across leads ([[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 Part IV]]).
- **Vendor algorithm standardization and normal-ECG NPV:** Automated interpretation lacks cross-vendor auditing ([[sources/ecg-technology-aha-2007|AHA/ACCF/HRS 2007 Part I]]), and the negative predictive value of a single normal ECG in acute chest pain remains uncertain without serial tracings and high-sensitivity troponin ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]]).

## Related Topics & Sources

### Related Topics

| Topic | Focus |
| --- | --- |
| [[concepts/ST-T-Changes]] | Primary vs secondary ST-T changes, ischemia localization, and OMI patterns |
| [[concepts/Hyperacute-T-waves]] | Early LAD occlusion morphology, de Winter variant, and quantitative HATW score |
| [[concepts/Wellens-Syndrome]] | Post-ischemic anterior T-wave warning pattern for critical proximal LAD stenosis |
| [[concepts/Q-Wave-Remodeling]] | Post-infarction Q-wave regression and LGE-CMR pseudo-normalization |
| [[concepts/Sgarbossa-Criteria]] | Acute MI diagnosis in LBBB and ventricular paced rhythms |
| [[concepts/Cardiac-Memory]] | Post-pacing and post-tachycardia T-wave inversions mimicking ischemia |
| [[concepts/ECG-Conduction-Disturbances]] | QRS duration, axis, bundle-branch blocks, and pre-excitation |
| [[concepts/LBBB-Criteria]] | Conventional, AHA 2009, and Strauss strict LBBB definitions |
| [[concepts/RBBB]] | Right bundle-branch block criteria and clinical implications |
| [[concepts/Fascicular-Blocks]] | Left anterior and posterior fascicular blocks and axis shifts |
| [[concepts/Inter-Atrial-Block]] | P-wave prolongation and Bayes syndrome association |
| [[concepts/ECG-Ventricular-Hypertrophy]] | LVH, RVH, and atrial enlargement diagnostic criteria |
| [[concepts/Wide-Complex-Tachycardia]] | Rhythm differentiation algorithms for VT vs SVT with aberrancy |
| [[concepts/ECG-Lead-Standards]] | Electrode placement, Mason-Likar, Cabrera display, and measurement |
| [[concepts/Atrioventricular-Block]] | AV nodal and infranodal conduction disease |
| [[concepts/Cardiac-Repolarization]] | Cellular basis of ST-T morphology and QT interval |
| [[entities/Acute-Coronary-Syndrome]] | Clinical syndrome framing ischemic ECG triage |
| [[entities/Vectorcardiography]] | Orthogonal spatial representation of cardiac electrical vectors |
| [[entities/PMCardio-Queen-of-Hearts]] | AI ECG interpretation for occlusion myocardial infarction |

### Sources
- [[sources/ecg-sttu-aha-2009]]
- [[sources/ecg-bbb-aha-2009]]
- [[sources/ecg-chambers-aha-2009]]
- [[sources/ecg-ischemia-aha-2009]]
- [[sources/ecg-technology-aha-2007]]
- [[sources/STT-mechanism-ACA-2026]]
- [[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]]
- [[sources/lbbb-evg-ane-2019]]
- [[sources/atrial-cmp-esc-2025]]
- [[sources/AI-ECG-SHD-JACC-2026]]
- [[sources/2022-ACC-Expert-JACC-2022]]
- [[sources/5thMI-AHA-2026]]
