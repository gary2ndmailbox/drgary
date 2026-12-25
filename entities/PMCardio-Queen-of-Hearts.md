---
dg-publish: true
title: "PMCardio Queen of Hearts"
tags:
  - artificial-intelligence-ECG
  - occlusion-MI
  - ECG-diagnosis
last_updated: 2026-12-26
aliases:
  - Queen of Hearts
  - PMcardio
  - Powerful Medical AI-ECG
summary: "Deep-learning 12-lead ECG model developed by Powerful Medical to detect acute coronary occlusion myocardial infarction (OMI) beyond standard STEMI criteria, plus PMcardio automated feature extraction used for the quantitative HATW score."
---

# PMCardio Queen of Hearts

## Introduction

PMCardio Queen of Hearts is a deep-learning 12-lead ECG model developed by Powerful Medical (Slovakia) to identify acute coronary occlusion myocardial infarction (OMI), including presentations that fail to meet standard STEMI millimeter criteria. The accompanying PMcardio platform also performs automated ECG feature extraction and median-beat construction, enabling quantitative metrics such as the hyperacute T-wave (HATW) score.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Acute OMI detection beyond STEMI criteria | • Trained to detect OMI using subtle ECG patterns (hyperacute T waves, subtle ST elevation, terminal QRS distortion, and reciprocal changes)<br>• Evaluated as an adjunct decision-support model rather than a guideline-mandated activation trigger | • Standard STEMI criteria missed 38% (20/53) of LAD TIMI-0 occlusions in DOMI-ARIGATO<br>• Queen of Hearts matched blinded expert sensitivity (100%) on the first ECG in that sub-study<br>• Specificity could not be calculated in the LAD-only sub-study | No formal guideline endorsement or COR/LOE assigned ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025\|Meyers et al. 2025]]) |
| Automated ECG feature extraction (HATW score) | • PMcardio automated median-beat generation measures T-wave area under the curve, QRS amplitude, T-wave symmetry, and 4th Universal Definition STEMI criteria<br>• Enables computation of the quantitative HATW score, which cannot be calculated manually | • High expert-to-automated agreement for STEMI criteria: 97.3% (κ=0.80) in derivation and 98.4% (κ=0.88) in validation<br>• Dedicated software dependency limits bedside manual use | No formal guideline endorsement or COR/LOE assigned ([[sources/hatw-jacc-advances-2025\|Meyers et al. 2025 HATW]]) |
| External validation and clinical deployment | • Current evidence derives mainly from enriched academic cohorts with high OMI prevalence<br>• Independent prospective community ED and prehospital validation is still required before routine autonomous use | • Real-world false-positive cath lab activation rates remain unreported<br>• Separate AI-ECG screening research demonstrates substantial performance drop under lower community disease prevalence (spectrum effect) | • No formal guideline COR/LOE ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025\|Meyers et al. 2025]])<br>• Low-rating supplementary evidence on spectrum effect ([[sources/AI-ECG-SHD-JACC-2026\|PREVUE-VALVE 2026]]) |

## Detailed Discussion

### Model Scope and Occlusion MI Detection Framework

Queen of Hearts applies a deep-learning architecture to the standard 12-lead ECG to detect acute coronary occlusion regardless of whether standard ST-elevation thresholds are met ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). Its diagnostic scope targets subtle ischemic signatures, including [[concepts/Hyperacute-T-waves|hyperacute T waves]], subtle ST elevation, terminal QRS distortion, and reciprocal ST-T changes. The tool serves as the central AI evaluator in the DOMI-ARIGATO sub-study examining STEMI-criteria failure in left anterior descending (LAD) artery occlusion.

### Diagnostic Performance in DOMI-ARIGATO and Validation Cohorts

In the DOMI-ARIGATO LAD sub-study, Queen of Hearts detected every total LAD occlusion on the initial ECG, matching blinded expert interpretation (S.W. Smith) and significantly outperforming standard STEMI criteria ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). In the broader international validation cohort (Herman et al., Eur Heart J Digital Health 2023), the model doubled sensitivity for OMI (defined as TIMI-0/1 flow or TIMI-2/3 with culprit intervention) compared with STEMI millimeter criteria at fixed specificity.

| Cohort or Evaluation | Endpoint Definition | Queen of Hearts Performance | Comparator Performance |
| --- | --- | --- | --- |
| DOMI-ARIGATO LAD sub-study (n=53) | All total LAD occlusions (TIMI-0 flow) on first ECG | 100% sensitivity (53/53) | • STEMI criteria: 62% sensitivity (P<0.0001)<br>• Blinded expert (S.W. Smith): 100% sensitivity |
| DOMI-ARIGATO STEMI-negative LAD subgroup (n=20) | LAD TIMI-0 never meeting STEMI criteria on any serial ECG | 100% sensitivity (20/20) on first ECG | Blinded expert (S.W. Smith): 100% sensitivity |
| International validation study (Herman et al. 2023) | OMI (TIMI-0/1 or TIMI-2/3 with culprit intervention) at fixed specificity | 67% sensitivity | STEMI millimeter criteria: 33% sensitivity |

### Explainability and Saliency Mapping

Explainability outputs using saliency maps indicate that Queen of Hearts prioritizes hyperacute T waves in leads V2 to V4 when detecting subtle LAD occlusion ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). The model appears to synthesize T/R amplitude ratios, T-wave morphology, reciprocal changes, and QRS features, mirroring the multi-feature framework used by expert ECG interpreters. However, the exact internal computational mechanism remains uncharacterized.

### Automated Feature Extraction in the HATW Score

Beyond binary OMI classification, the PMcardio software platform provides automated median-beat construction and quantitative waveform measurement, including T-wave area under the curve, QRS amplitude, T-wave symmetry, and 4th Universal Definition STEMI criteria ([[sources/hatw-jacc-advances-2025|Meyers et al. 2025 HATW]], rating: very high). This automation was essential for deriving and validating the quantitative HATW score in Meyers et al. 2025 because the score cannot be calculated by hand and requires dedicated software. Automated STEMI criteria agreement against expert adjudication reached 97.3% in derivation (κ=0.80) and 98.4% in validation (κ=0.88).

## Other Subtopics & Evidences

### Financial Conflicts of Interest and Internal Validation

Key investigators carry commercial ties to Powerful Medical: H.P. Meyers and S.W. Smith (lead authors of the DOMI-ARIGATO sub-study) and R. Herman hold equity in and/or consult for Powerful Medical, and R. Herman serves as its Chief Medical Officer ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high). These financial relationships warrant cautious interpretation of reported performance claims, although equivalence between the AI model and independent blinded expert interpretation provides partial internal validation.

### Spectrum Effects and External Transportability

Real-world diagnostic performance of AI-ECG models shifts substantially when deployed outside enriched academic cohorts. For a different AI-ECG model (EchoNext), discrimination declined from AUC 82.5% in a hospital test cohort to 71.0% in the community-based PREVUE-VALVE study, where structural heart disease prevalence was 7.5% rather than 42.8%; propensity matching closed only part of the gap ([[sources/AI-ECG-SHD-JACC-2026|PREVUE-VALVE 2026]], rating: low — single community cohort, different model). This measured spectrum effect underscores why Queen of Hearts requires prospective evaluation across lower-prevalence emergency and prehospital settings.

## Knowledge Gaps

- **Unassessed specificity and false-positive activation rates:** The DOMI-ARIGATO LAD sub-analysis excluded non-OMI controls, preventing specificity calculation; although the full validation study reports specificity at fixed thresholds, real-world false-positive catheterization laboratory activation rates remain unreported ([[sources/failure-stemi-criteria-lad-omi-ehjacc-2025|Meyers et al. 2025]], rating: high).
- **Limited generalizability outside enriched academic centers:** Prospective validation in community emergency departments and prehospital EMS workflows has not been established, and spectrum effects observed in other AI-ECG models raise concern for attenuated performance at lower OMI prevalence.
- **Proprietary black-box architecture:** Saliency maps highlight hyperacute T waves, but model architecture, training parameters, and feature weightings remain proprietary, limiting independent reproducibility and auditing.
- **Regulatory status:** Formal regulatory clearance or approval status (such as FDA or CE pathways) is not documented in the indexed wiki sources.

## Related Topics & Sources

### Related Topics

- [[entities/Acute-Coronary-Syndrome]]: clinical context for the OMI/NOMI paradigm and acute reperfusion triage
- [[concepts/Hyperacute-T-waves]]: primary ECG signature highlighted by saliency mapping and quantitative HATW score automation

### Sources

- [[sources/failure-stemi-criteria-lad-omi-ehjacc-2025]]: Failure of standard contemporary STEMI ECG criteria to identify acute LAD occlusion (high)
- [[sources/hatw-jacc-advances-2025]]: Hyperacute T Waves Are Specific for Occlusion Myocardial Infarction, Even Without Diagnostic ST-Segment Elevation (very high)
- [[sources/AI-ECG-SHD-JACC-2026]]: AI-ECG Detection of Structural Heart Disease in the Community Setting: Transportability and Spectrum Effects in PREVUE-VALVE (low, supplementary)
