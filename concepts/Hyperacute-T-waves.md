---
dg-publish: true
title: "Hyperacute T-Waves"
tags: [occlusion-MI, ECG-diagnosis, LAD-occlusion, myocardial-ischemia, hyperacute-T-waves]
last_updated: 2026-12-26
aliases: ["HATW", "Hyperacute T-waves", "Hyperacute T wave", "de Winter Pattern"]
summary: "Hyperacute T-waves are disproportionately large, broad, symmetric T-waves representing early acute coronary occlusion (OMI), including the de Winter variant and the first validated quantitative HATW score."
---

# Hyperacute T-Waves

## Introduction

Hyperacute T-waves (HATWs) are tall, broad, often symmetric T-waves that arise during early acute myocardial ischemia and frequently substitute for, rather than precede, diagnostic ST-segment elevation. Defined by proportionality to the QRS complex rather than peak amplitude alone, HATWs are the most common ECG sign in subtle occlusion myocardial infarction (OMI). The 2022 ACC Chest Pain pathway classifies both HATWs and the de Winter variant as STEMI equivalents warranting emergent angiography evaluation.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Emergent triage of HATWs | • Treat HATWs (after excluding electrolyte disturbance or significant LVH) as a STEMI equivalent requiring emergent coronary angiography evaluation<br>• Apply expert ECG over-reading or validated AI interpretation when STEMI thresholds are absent | • 2022 ACC ECDP and 2017 ESC STEMI guidelines recognize HATWs conceptually but supply no quantitative cutoff<br>• Meyers et al. 2025 supplies the first validated software-based HATW score (≥2 contiguous leads ≥0.7) | ACC 2022 ECDP: expert consensus pathway, no formal COR/LOE ([[sources/2022-ACC-Expert-JACC-2022\|ACC 2022 ECDP]]) |
| de Winter pattern | • Treat upsloping ST depression >1 mm in precordial leads with tall, symmetric peaked T waves (± aVR STE) as a proximal LAD occlusion equivalent<br>• Activate emergent coronary angiography without awaiting classic ST elevation | • Explicitly listed as a standalone STEMI equivalent in the 2022 ACC ECDP<br>• Poorly captured by the 2-variable HATW score; requires a 3-variable extension incorporating ST depression | ACC 2022 ECDP: expert consensus pathway, no formal COR/LOE ([[sources/2022-ACC-Expert-JACC-2022\|ACC 2022 ECDP]]) |
| Quantitative HATW score | • Combine T-wave area relative to QRS amplitude with T-wave symmetry via automated software<br>• Threshold of ≥2 contiguous leads with mean score ≥0.7 yields 98% to 99% specificity for OMI | • Amplitude-only cutoffs cannot achieve 98% specificity with >10% sensitivity<br>• Requires automated computation and is not feasible for manual bedside calculation | Validation study, no formal guideline COR/LOE ([[sources/hatw-jacc-advances-2025\|Meyers et al. 2025 HATW]]) |

## Detailed Discussion

### Mechanism and Non-Evolution on Serial ECGs
HATWs reflect early subepicardial ischemia: intact subendocardial myocytes repolarize ahead of ischemic subepicardial tissue, directing the T-wave vector toward the ischemic zone to produce tall, wide positive T waves in overlying leads. Traditional teaching portrays HATWs as a brief transitional stage preceding classic ST-segment elevation, but serial ECG evidence contradicts that expectation.

In the DOMI-ARIGATO LAD TIMI-0 sub-study, 17 of 20 (85%) total LAD occlusions that never met STEMI criteria exhibited HATWs, and 16 of 16 patients with serial pre-angiography ECGs never evolved to diagnostic ST-segment elevation ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). A separate published cohort of 17 TIMI-0 LAD patients with diagnostic HATWs on initial ECG similarly showed zero evolution to diagnostic ST-elevation on serial tracings ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]], rating: very high).

### Morphologic Features and Differential Diagnosis
The key visual discriminator between anterior HATWs and benign early repolarization is **proportionality**, not absolute T-wave height ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high):

| Feature | Hyperacute T-Waves (Anterior OMI) | Benign Early Repolarization / Normal Variant |
| --- | --- | --- |
| T/R amplitude ratio | • Elevated ratio<br>• R-wave amplitude drops while T wave stays tall or grows | • Preserved ratio<br>• Both R-wave and T-wave amplitudes are large |
| T-wave bulk (area) | Broad base and large area relative to QRS size | Narrower relative to QRS amplitude |
| Symmetry | Excessive symmetry (equal ascending and descending limbs) | Asymmetric (slower upslope, steeper downslope) |
| Clinical context | Acute ischemic symptoms; exclude hyperkalemia and significant LVH | Often asymptomatic young adults; stable vs prior tracings |

For subtle anterior OMI versus benign early repolarization, **Smith's formula** incorporates R-wave amplitude in V4, corrected QT interval, and ST elevation 60 ms after the J-point in V3; **Driver et al.** added total QRS amplitude in V2 to refine discrimination.

### de Winter Pattern (Proximal LAD Variant)
The de Winter pattern is a specific HATW variant indicating tight proximal LAD occlusion: upsloping ST-segment depression (>1 mm) in V1 to V6 coupled with peaked, symmetric hyperacute T waves, with or without ST elevation in aVR ([[sources/2022-ACC-Expert-JACC-2022|ACC 2022 ECDP]], rating: very high; [[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). Its electrophysiologic basis parallels classic HATWs, modified by a baseline ST-depression shift during severe proximal LAD ischemia. It is recognized in the 2022 ACC Chest Pain pathway as an indication for immediate coronary angiography.

### Quantitative HATW Score and Diagnostic Performance
[[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]] (rating: very high) derived the first objective quantitative HATW definition from 1,261 patients (2,079 ECGs) across 5 international PCI centers and validated it in a separate 1,395-patient cohort. Two variables — T-wave magnitude (area under the curve from J-point to T-wave end divided by total QRS amplitude) and T-wave symmetry (peak-to-end time divided by J-point-to-peak time) — feed a 2-layer feedforward neural network generating a unitless score from 0 to 1 across 3 separate lead groups (limb leads, V1 to V3, and V4 to V6).

- **Lead eligibility rules:** exclude aVR and V1 (insufficient annotations); require QRS ≤110 ms, QRS amplitude ≥0.1 mV, positive T-wave ≥0.1 mV, start-to-peak and peak-to-end durations each ≥40 ms, and neither inverted nor biphasic T waves.
- **Per-ECG positive threshold:** ≥2 contiguous leads with mean HATW score ≥0.7.

| Cohort / Comparison | Specificity | Sensitivity | Additional Metrics |
| --- | --- | --- | --- |
| Validation, non-STEMI (n=1,300) | 98.4% | 20.7% | • PPV 47.4%, NPV 94.5%<br>• LR+ 12.54, LR- 0.81 |
| Expert chart-review OMI definition | 99.6% | 30.3% | LR+ 72.10 |
| All patients: HATW score alone | 97% | 45% | Not statistically different from STEMI criteria |
| All patients: STEMI criteria alone | 97% | 41% | Comparable specificity baseline |
| All patients: HATW score and/or STEMI | 96% | 53% | Incremental sensitivity with 1% specificity cost |

Among 38 patients with negative STEMI criteria but positive HATW scores, 32 (84%) had a culprit lesion causing acute MI, whereas only 5 (13%) were ruled out by serial negative troponins. By contrast, T-wave amplitude alone could not simultaneously achieve 98% specificity and >10% sensitivity.

## Other Subtopics & Evidences

- **Care gap in reperfusion timing:** Despite ACC guidance endorsing emergent angiography, 42% of HATW-positive OMI patients with TIMI 0 to 1 flow did not undergo angiography within 90 minutes ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]], rating: very high).
- **AI recognition:** In the DOMI-ARIGATO LAD TIMI-0 cohort, [[entities/PMCardio-Queen-of-Hearts|PMCardio Queen of Hearts]] achieved 100% sensitivity across all 53 LAD TIMI-0 cases (including all 20 missed by standard STEMI criteria), with saliency maps highlighting precordial T-wave morphology in V2 to V4; the exact internal computational weighting remains opaque ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high).
- **Three-variable extension:** A 3-variable supplemental model adding ST-segment depression was developed to better capture de Winter morphology and reciprocal ST depression ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]], rating: very high).

## Knowledge Gaps

- **External and demographic validation:** The quantitative HATW score needs validation in independent lower-prevalence cohorts and across diverse racial and ethnic groups, as race-stratified performance data were unavailable ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]]).
- **Software dependency:** Because T-wave area-to-QRS computation cannot be performed reliably by hand, clinical deployment is currently restricted to automated and AI-assisted ECG platforms ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]]).
- **Incomplete morphology capture:** Two-variable magnitude and symmetry metrics omit T-wave concavity, reciprocal negative HATWs, and comparison against prior ECGs; the 3-variable extension incorporating ST depression remains under development ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]]).
- **de Winter detection:** The baseline 2-variable score does not optimally detect de Winter T waves because ST depression accompanies the peaked T wave in the same leads ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]]).
- **Guideline operationalization:** Although the 2022 ACC Chest Pain pathway and 2017 ESC STEMI guideline classify HATWs as STEMI equivalents, neither yet embeds a formal quantitative definition.

## Related Topics & Sources

### Related Topics

| Topic | Focus |
| --- | --- |
| [[concepts/ST-T-Changes]] | Parent overview of primary vs secondary ST-T changes and OMI patterns |
| [[concepts/ECG]] | Master 12-lead ECG interpretation hub |
| [[concepts/Wellens-Syndrome]] | Post-ischemic anterior T-wave inversion warning pattern |
| [[concepts/Sgarbossa-Criteria]] | Parallel OMI detection toolkit for LBBB and ventricular pacing |
| [[entities/Acute-Coronary-Syndrome]] | Clinical context and OMI/NOMI framework |
| [[entities/PMCardio-Queen-of-Hearts]] | AI ECG model highlighting anterior HATW morphology |

### Sources
- [[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]]
- [[sources/hatw-jacc-advances-2025]]
- [[sources/2022-ACC-Expert-JACC-2022]]
