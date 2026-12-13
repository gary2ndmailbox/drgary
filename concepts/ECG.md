---
dg-publish: true
title: "ECG Interpretation"
tags: [electrocardiography, ECG, diagnosis, cardiac-electrophysiology, clinical-assessment, guidelines]
last_updated: 2026-11-28
---

# ECG Interpretation

**Contents.** [[#Introduction]] · [[#Definition]] · [[#Key Concepts]] · [[#Normal Values]] · [[#Ischaemia and ST-T Changes]] · [[#Conduction Disturbances]] · [[#Chamber Hypertrophy]] · [[#Recording and Lead Standards]] · [[#Contradictions / Open Questions]] · [[#Connections]] · [[#Sources]]

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/ST-T-Changes]] | Ischaemia, electrolytes, secondary ST-T changes and OMI patterns |
| [[concepts/ECG-Conduction-Disturbances]] | QRS duration, axis, bundle-branch blocks and pre-excitation |
| [[concepts/ECG-Ventricular-Hypertrophy]] | LVH, RVH and atrial enlargement criteria |
| [[concepts/ECG-Lead-Standards]] | Lead placement, display, measurement and computer interpretation |

## Introduction

The 12-lead ECG is a ten-second recording of the heart's surface potentials, and nearly every cardiac decision begins with one. The tracing, its normal values and the main ways it misleads can be summarised in brief.

- **Every ECG is read in the same order** — rate, rhythm, axis, intervals, QRS morphology, ST-T, chamber enlargement, then comparison with a previous tracing. Omitting a step is the commonest cause of a missed finding.
- **Normal limits depend on age, sex and race.** AHA/ACCF/HRS statements define thresholds by group, and the upper limits of normal J-point elevation in V2 differ threefold between a young Black man and an older White woman. ([[sources/ecg-sttu-aha-2009]], rating: high)
- **The primary-versus-secondary ST-T distinction is the single most useful rule on the page.** Primary changes imply a myocardial process; secondary changes are a downstream consequence of abnormal depolarisation in LBBB, LVH, pre-excitation or pacing. ([[sources/STT-mechanism-ACA-2026]], rating: medium)
- **Conduction criteria are standardised but contested:** the 2009 AHA/ACCF/HRS definitions remain what automated systems implement, while Strauss' strict LBBB criteria and the "true LBBB" literature challenge them. ([[sources/ecg-bbb-aha-2009]], rating: high)
- **Chamber criteria are supporting evidence, not diagnoses.** Voltage criteria for LVH have limited specificity, and the accompanying ST-T abnormality carries the prognostic weight. ([[sources/ecg-chambers-aha-2009]], rating: high)
- **How the tracing is recorded changes what it means.** Lead misplacement, Mason-Likar placement and single-lead versus global interval measurement all alter the numbers the criteria are applied to. ([[sources/ecg-technology-aha-2007]], rating: high)
- **Standard STEMI criteria miss a large fraction of occlusions,** which is why the OMI patterns — hyperacute T waves, Wellens, de Winter, terminal QRS distortion — matter more than the ST-elevation threshold alone. ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]], rating: high)

## Definition

The electrocardiogram records the **potential difference between recording electrodes placed on the body surface**, displayed as voltage against time. Twelve views are standard — six frontal-plane limb leads and six horizontal-plane precordial leads — and each lead sees the same electrical activity from a different angle, so a finding is localised by which leads show it and which show its reciprocal. The tracing is interpreted as a sequence of intervals and morphologies: P wave and PR interval (atrial activation and AV conduction), QRS duration and axis (ventricular activation), ST segment and T wave (repolarisation), and the QT interval as a summary of both. ([[sources/ecg-technology-aha-2007]], rating: high)

## Key Concepts

- **Rate and rhythm before morphology.** A wide-complex tachycardia is a rhythm question first; see [[concepts/Wide-Complex-Tachycardia]].
- **Measure intervals globally.** The preferred QRS duration is the earliest onset to the latest offset across all leads, which is systematically longer than single-lead measurement — the method used to derive most treatment thresholds. ([[sources/ecg-technology-aha-2007]], rating: high)
- **Localise by leads, confirm by reciprocity.** ST elevation in a territory with reciprocal depression in the opposite leads is the strongest evidence that a change is ischaemic rather than positional or repolarisation-related. ([[sources/ecg-ischemia-aha-2009]], rating: very high)
- **Read the previous tracing.** Rate-dependent conduction defects, pseudo-normalisation of Q waves and dynamic ST changes are only visible in comparison. ([[sources/ecg-sttu-aha-2009]], rating: high)
- **Treat the computer as a second reader, not the report.** Automated interpretation is standard in modern machines, but the AHA statements describe its limits and discourage automation of ambiguous labels such as "Brugada pattern". ([[sources/ecg-bbb-aha-2009]], rating: high) The cost of a training-to-deployment mismatch has been measured: an AI-ECG model trained in hospital populations fell from AUC 82.5% to 71.0% in community-dwelling adults with a structural heart disease prevalence of 7.5%, where its positive predictive value at a balanced threshold was 14.1% ([[sources/AI-ECG-SHD-JACC-2026]], rating: low — single community cohort, different model).
- **A normal ECG does not exclude disease.** Serial tracings and clinical context carry findings that a single ten-second strip cannot. ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]], rating: high)

## Normal Values

| Measure | Adult normal | Notes |
|---|---|---|
| Heart rate | 60–100 per minute | Rate-dependent conduction defects are common outside this range |
| PR interval | 120–200 ms | Shorter in children |
| QRS duration | ≤110 ms | >110 ms abnormal; global measurement preferred |
| Frontal plane axis | −30° to +90° | Normal ranges widen with younger age |
| J-point elevation, V2–V3 | Up to 0.20–0.25 mV by age and sex | Steeply downsloping normal variant vs horizontal ischaemic morphology |
| J-point elevation, other leads | Up to 0.1 mV | Same for men and women |
| J-point depression | ≥0.05 mV in V2–V3, ≥0.1 mV elsewhere is abnormal | |

([[sources/ecg-sttu-aha-2009]], rating: high; [[sources/ecg-bbb-aha-2009]], rating: high)

## Ischaemia and ST-T Changes

Full detail: [[concepts/ST-T-Changes]].

- **Primary changes** arise from the myocardium — ischaemia, electrolyte disturbance, tachycardia — and the preceding QRS is normal.
- **Secondary changes** follow abnormal depolarisation in LBBB, LVH, pre-excitation, PVCs or pacing, and are discordant to the QRS by mechanism.
- **The OMI patterns sit outside the STEMI threshold:** subtle ST elevation, hyperacute T waves, terminal QRS distortion and de Winter morphology identify occlusions that do not meet criteria. ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]], rating: high)

## Conduction Disturbances

Full detail: [[concepts/ECG-Conduction-Disturbances]].

- **QRS duration and morphology define the block:** ≥120 ms with the appropriate pattern is complete; 110–119 ms is incomplete.
- **Axis shift without QRS widening is a fascicular block,** and its main clinical importance is simulating or concealing infarction and masking RBBB.
- **Pre-excitation** produces a short PR, delta wave and wide QRS, and cannot be graded from the surface ECG. ([[sources/ecg-bbb-aha-2009]], rating: high)

## Chamber Hypertrophy

Full detail: [[concepts/ECG-Ventricular-Hypertrophy]].

- **Voltage criteria are sensitive but poorly specific,** and their diagnostic value improves when the accompanying ST-T abnormality is present. ([[sources/ecg-chambers-aha-2009]], rating: high)
- **Atrial enlargement is read from P-wave morphology and duration,** including inter-atrial block when the P wave exceeds 120 ms. ([[sources/atrial-cmp-esc-2025]], rating: high)

## Recording and Lead Standards

Full detail: [[concepts/ECG-Lead-Standards]].

- **Lead placement is part of the test.** Misplacement of V1–V6 or limb leads reproduces infarction patterns and axis shifts that are not present. ([[sources/ecg-technology-aha-2007]], rating: high)
- **Mason-Likar torso placement is not interchangeable with the standard 12-lead** for serial ST comparison.
- **The Cabrera sequence** (aVL→I→−aVR→II→aVF→III) is the AHA-recommended alternative frontal display and makes contiguous territories easier to see.

## Contradictions / Open Questions

- **Global versus single-lead QRS measurement has never been reconciled with the thresholds built on it.** The preferred global measurement yields longer QRS durations than the single-lead values used to derive CRT criteria such as QRS ≥150 ms, and those criteria have not been recalibrated. ([[sources/ecg-technology-aha-2007]], rating: high)
- **Standard STEMI criteria are an inadequate gatekeeper.** They have 43% sensitivity for acute coronary occlusion and miss 38% of total LAD occlusions across serial ECGs, while expert or AI over-reading of the same tracings reached 100% sensitivity. ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]], rating: high)
- **The AHA terminology and clinical practice disagree.** "Bifascicular block", "trifascicular block" and automated "Brugada pattern" labelling are all discouraged by the 2009 statements and remain in routine use. ([[sources/ecg-bbb-aha-2009]], rating: high)
- **Strict LBBB criteria remain unresolved.** Strauss criteria identify true LBBB mechanistically, but one direct comparison found no improvement in CRT response over the conventional definition. ([[sources/lbbb-evg-ane-2019]], rating: high)
- **No validated rule separates LVH-related ST-T change from superimposed ischaemia,** which is the commonest interpretive problem in hypertensive and HCM patients. ([[sources/STT-mechanism-ACA-2026]], rating: medium)
- **Normal limits are population-specific and often applied universally.** J-point thresholds differ by age, sex and race, yet many clinicians apply a single 0.1 mV rule to every lead. ([[sources/ecg-sttu-aha-2009]], rating: high)
- **Automated interpretation is neither audited nor standardised across vendors,** so the same tracing can carry different machine statements from different machines. ([[sources/ecg-technology-aha-2007]], rating: high)
- **A normal ECG carries an uncertain negative predictive value** in acute chest pain, which is the rationale for serial tracings and for over-reading subtle OMI patterns. ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]], rating: high)

## Connections

- [[concepts/ST-T-Changes]] — the ischaemia and repolarisation branch
- [[concepts/ECG-Conduction-Disturbances]] — the conduction branch
- [[concepts/ECG-Ventricular-Hypertrophy]] — chamber enlargement criteria
- [[concepts/ECG-Lead-Standards]] — recording, display and measurement
- [[concepts/Wide-Complex-Tachycardia]] — rhythm interpretation
- [[concepts/Atrioventricular-Block]] — AV conduction disease
- [[entities/Acute-Coronary-Syndrome]] — the clinical context for ischaemic patterns
- [[concepts/Cardiac-Repolarization]] — the cellular basis of ST-T morphology
- [[entities/Vectorcardiography]] — the orthogonal representation of the same signal
- [[entities/PMCardio-Queen-of-Hearts]] — AI interpretation of the ECG

## Sources

- [[sources/ecg-sttu-aha-2009]]
- [[sources/ecg-bbb-aha-2009]]
- [[sources/ecg-chambers-aha-2009]]
- [[sources/ecg-ischemia-aha-2009]]
- [[sources/ecg-technology-aha-2007]]
- [[sources/STT-mechanism-ACA-2026]]
- [[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]]
- [[sources/lbbb-evg-ane-2019]]
- [[sources/atrial-cmp-esc-2025]]
