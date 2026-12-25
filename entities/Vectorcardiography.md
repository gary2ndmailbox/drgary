---
dg-publish: true
title: "Vectorcardiography"
tags:
  - vectorcardiography
  - Frank-lead-system
  - ECG-derived-VCG
  - QRS-T-angle
  - cardiac-signal-processing
last_updated: 2026-12-26
aliases:
  - VCG
  - Frank Lead System
  - ECG-Derived VCG
  - Spatial QRS-T Angle
summary: "Three-dimensional dipole representation of cardiac electrical activity via direct Frank orthogonal leads or 12-lead ECG transformations (Kors, Inverse Dower, PLSV, QLSV, Mason-Likar), key parameters, clinical advantages including LBBB/CRT and Shvilkin 2010 criteria, and standardization gaps."
---

# Vectorcardiography

## Introduction

Vectorcardiography (VCG) represents the cardiac electrical generator as an equivalent dipole (electric heart vector, EHV), displaying continuous P, QRS, and T loops across three mutually perpendicular planes. Unlike the time-domain 12-lead ECG, VCG captures three-dimensional spatial sequence, direction, and magnitude of depolarization and repolarization. Although more sensitive than standard ECG in selected contexts, VCG is not routinely acquired in clinical practice.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Routine clinical adoption | • VCG is not routinely measured in clinical practice or mandated by guidelines<br>• Direct Frank acquisition requires 7 dedicated electrodes | • Research literature shows higher sensitivity than ECG for LQTS, MI classification, and true LBBB detection<br>• Lack of cardiologist-validated standardized cutoffs prevents formal guideline integration | Review evidence only, no formal COR/LOE ([[sources/vcg-fronphysiol-2022\|Vondrak & Penhaker 2022]]) |
| Lead derivation methodology | • Direct Frank orthogonal lead system (1956) is the gold standard for VCG measurement<br>• When deriving VCG from a 12-lead ECG, Kors regression (~98% accuracy) is preferred overall<br>• Quasi-orthogonal approximation (~90%) is not recommended | • Kors matches Frank leads closely for spatial QRS-T angle<br>• Inverse Dower (~97.2%) is widely cited in research but degrades on P and T waves and is contraindicated for AF f-wave analysis<br>• PLSV (~96.8%) is preferred for P-wave analysis | Review evidence only, no formal COR/LOE ([[sources/vcg-fronphysiol-2022\|Vondrak & Penhaker 2022]]) |
| LBBB characterization and CRT optimization | • Mid-end conduction delay in the QRS loop is pathognomonic of true LBBB<br>• QRS area predicts CRT response more strongly than QRS duration or conventional LBBB morphology in observational cohorts | • Acute pacing data show ΔQRS area tracks %ΔLVdP/dtmax where ΔQRS duration fails to differentiate LV sites<br>• No randomized trial validates QRS-area-guided CRT selection or LV lead placement | • Review evidence only, no formal COR/LOE ([[sources/lbbb-evg-ane-2019\|Perez-Riera et al. 2019]])<br>• Retrospective study evidence, no formal COR/LOE ([[sources/qrs-area-crt-jcm-2021\|Ghossein et al. 2021]]) |

## Detailed Discussion

### Direct Orthogonal Lead Systems and Anatomical Planes

The Frank lead system (1956), which uses 7 measuring electrodes, was the first corrected orthogonal lead system and remains the gold standard for direct VCG measurement of orthogonal X, Y, and Z leads ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium). Earlier uncorrected systems such as Schellong (1937) preceded Frank, while less common alternatives include McFee-Parungao (1961) and SVEC III (Schmitt 1955).

VCG plots three continuous electrical loops (P loop for atrial depolarization, QRS loop for ventricular depolarization, and T loop for ventricular repolarization) across three mutually perpendicular planes: frontal (X-Y), transversal (X-Z), and sagittal (Y-Z).

### Derivation of VCG from the Standard 12-Lead ECG

Because direct Frank recordings are rarely performed clinically, VCG leads are typically derived mathematically from the standard 12-lead ECG using transformation matrices (V = M × E) ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium).

The **Kors regression method (Kors 1990)** offers the best overall performance (~98% accuracy). Derived by minimizing mean QRS regression error in the CSE database, it shows no significant difference from directly measured Frank leads for spatial QRS-T angle and is recommended when direct VCG is unavailable:

- X = 0.38·I − 0.07·II − 0.13·V1 + 0.05·V2 − 0.01·V3 + 0.14·V4 + 0.06·V5 + 0.54·V6
- Y = −0.07·I + 0.93·II + 0.06·V1 − 0.02·V2 − 0.05·V3 + 0.06·V4 − 0.17·V5 + 0.13·V6
- Z = 0.11·I − 0.23·II − 0.43·V1 − 0.06·V2 − 0.14·V3 − 0.20·V4 − 0.11·V5 + 0.31·V6

The **Inverse Dower Transformation (IDT)** (~97.2% accuracy) is the pseudo-inverse of Dower's torso-model forward matrix and remains the most widely used research transformation. It is focused primarily on the QRS complex, is less accurate for P and T waves, and is contraindicated for atrial fibrillation (AF) f-wave spatial analysis (Guillem 2009) because P-wave contribution introduces substantial error into fibrillatory wave loops:

- X = 0.156·I − 0.010·II − 0.172·V1 − 0.074·V2 + 0.122·V3 + 0.231·V4 + 0.239·V5 + 0.194·V6

| Transformation Method | Approximate Accuracy | Primary Role and Limitations |
| --- | --- | --- |
| Kors regression (1990) | ~98% | • Best overall derivation<br>• Closely matches Frank leads for QRS-T angle |
| Inverse Dower (IDT) | ~97.2% | • Widely used in QRS research<br>• Less accurate for P and T waves; contraindicated for AF f-wave analysis |
| QLSV | ~97% | QRS-optimized regression-style transformation |
| PLSV | ~96.8% | • P-wave optimized<br>• Preferred for AF and atrial enlargement studies |
| Mason-Likar | ~95% | Adapted for exercise or stress ECG modified electrode positions |
| Quasi-orthogonal | ~90% | • Not recommended<br>• Approximates VCG from single ECG leads with poor diagnostic accuracy |

### Core Vectorcardiographic Parameters and Loop Morphology

Quantitative loop metrics capture three-dimensional electrical heterogeneity missed by scalar lead tracings ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium; [[sources/lbbb-evg-ane-2019|Perez-Riera et al. 2019]], rating: high):

- **QRS-T spatial angle:** Most frequently studied parameter; measures the 3D angle between mean QRS and T vectors and widens markedly in LBBB, hypertrophic cardiomyopathy (HCM), ischemia, and hypertension.
- **QRS area:** Area enclosed by the QRS loop; predicts cardiac resynchronization therapy (CRT) response more strongly than QRS duration and conventional LBBB morphology (van Deursen 2015, Rad 2016).
- **QRS volume:** 3D volume of the QRS loop; strongest single VCG feature for ischemia detection (AUC 0.77, Correa 2012).
- **Ventricular gradient vector (VG) and spatial ventricular gradient (SVG):** Net time integral of the cardiac cycle; differentiates primary from secondary repolarization abnormalities and aids ischemia detection when combined with the ST vector.
- **T-wave vector magnitude (VM):** Reduced VM correlates with adverse events in HCM (Jimenez 2021).
- **Morphological loop descriptors:** Planarity, roundness, thickness, and rotational angle. In LBBB, mid-end conduction delay within the QRS loop is pathognomonic of true LBBB and absent in pseudo-LBBB or LVH; see [[concepts/LBBB-Criteria]].

### Advantages Over Standard 12-Lead ECG by Application

Across published comparative cohorts, VCG improves detection sensitivity and classification accuracy over scalar ECG tracings ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium).

| Clinical Application | Reported VCG Advantage Over 12-Lead ECG |
| --- | --- |
| LQTS detection | • 86% sensitivity (VCG) vs 69% (ECG) in children<br>• Detects concealed LQTS (Diamant 2013, Cortez 2017) |
| MI classification | • ~98% automated accuracy (VCG) vs ~73% (ECG)<br>• Localizes anterior vs inferior infarction |
| Atrial enlargement | Higher sensitivity for echocardiographic left atrial enlargement (Bartall 1978) |
| HCM screening | Spatial QRS-T angle outperforms ECG Seattle and Italian criteria in pediatric cohorts |
| CRT selection | QRS area outperforms QRS duration and LBBB morphology for predicting CRT response |
| True vs pseudo-LBBB | Mid-end QRS loop conduction delay is pathognomonic of true LBBB (not detectable on standard ECG) |
| AF P-wave analysis | • P-loop abnormalities precede paroxysmal AF onset<br>• Improved atrial enlargement detection |

## Other Subtopics & Evidences

### Left Bundle Branch Block, CRT Selection, and Shvilkin 2010 Criteria

LBBB produces a very wide QRS-T spatial angle reflecting mismatch between depolarization and repolarization axes, with Frank leads representing the gold standard for spatial and vertex QRS-T angles (Schreurs 2010) ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium). Kors-derived QRS area provides a noninvasive surrogate of delayed lateral wall activation that outperforms QRS duration and LBBB morphology in predicting CRT response (Rad 2016).

ΔQRS area may also inform left ventricular (LV) pacing-site selection ([[sources/qrs-area-crt-jcm-2021|Ghossein et al. 2021]], rating: medium). Across 188 pacing sites in 52 patients, lateral (−48 µVs) and anterolateral (−43 µVs) LV pacing reduced QRS area more than anterior (−13 µVs) or posterior (+9 µVs) sites, and proximal quadripolar electrode pairs reduced QRS area more than distal pairs (−39 vs −17 µVs). Within patients, ΔQRS area correlated with acute %ΔLVdP/dtmax (median R = 0.76, IQR 0.35 to 0.89), whereas ΔQRS duration did not differ across pacing sites (p = 0.23).

To distinguish new from old LBBB, Shvilkin et al. (2010) used IDT-derived QRS/T vector magnitude ratio and deepest-S/largest-T ratio, achieving 100% sensitivity and 96% to 68% specificity ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium). See [[concepts/LBBB-Criteria]] for true LBBB loop morphology criteria.

### Myocardial Infarction, Ischemia, and Sudden Cardiac Death Risk

QRS-loop octant distribution (Yang 2012) achieved 97.28% sensitivity and 95.00% specificity for myocardial infarction, and automated VCG feature sets detected MI in 98% of cases versus 73% for standard ECG (Ge 2008) ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium). Combined QRS, ST, and T analysis outperforms single-component analysis. Combining Kors-derived QRS area with focal scar on cardiac MRI provided the strongest CRT response prediction (Nguyên 2018), while elevated beat-to-beat spatial variability of the IDT-derived T vector correlated with higher sudden cardiac death (SCD) risk (Waks 2015).

### Hypertrophic Cardiomyopathy, Long QT Syndrome, and Atrial Fibrillation

In HCM, spatial QRS-T angle and SVG distinguish affected patients from healthy controls, associate with genotype, and outperform Italian and Seattle ECG criteria in pediatric cohorts ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium). In long QT syndrome (LQTS), QT interval measurement from the VCG loop improves accuracy over single-lead ECG, and QT-peak analysis can unmask concealed LQTS (ecLQTS). In AF, P-loop evaluation requires PLSV rather than IDT; patients with paroxysmal AF exhibit abnormal P-loop notches, prolonged P duration and amplitude, and elevated spatial velocity.

## Knowledge Gaps

- **Standardization and dataset limitations:** Most published VCG cohorts are small (30 to 370 records), single-institution, and not cross-validated across databases; derived transformations lag direct Frank recordings on P and T waves depending on underlying pathology, and no VCG criteria are formally validated in clinical guidelines ([[sources/vcg-fronphysiol-2022|Vondrak & Penhaker 2022]], rating: medium).
- **Kors versus Inverse Dower selection:** Both achieve >97% accuracy, with practical differences remaining modest; however, Kors aligns more closely with Frank leads for QRS-T angle, whereas IDT relies on a torso model rather than patient regression data.
- **Unvalidated QRS-area-guided CRT selection:** Observational studies (van Deursen 2015, Rad 2016) have small sample sizes and lack large RCTs confirming QRS-area-guided CRT selection.
- **Unproven QRS-area-guided LV lead placement:** Acute evidence derives from a 52-patient retrospective pooled cohort using %ΔLVdP/dtmax as a surrogate endpoint of uncertain long-term prognostic value; the wide within-patient correlation IQR (0.35 to 0.89) implies substantial risk of misguiding placement in a minority, no commercial software computes QRS area, and no randomized trial has compared QRS-area-guided versus anatomy-guided lead placement ([[sources/qrs-area-crt-jcm-2021|Ghossein et al. 2021]], rating: medium).
- **Continued IDT misuse in AF studies:** Despite Guillem 2009 demonstrating substantial error for AF f-wave analysis, IDT remains frequently applied in AF spatial studies, requiring cautious interpretation of published results.

## Related Topics & Sources

### Related Topics

- [[concepts/LBBB-Criteria]]: mid-end QRS loop delay pathognomonic of true LBBB and QRS area versus duration
- [[concepts/Cardiac-Resynchronization-Therapy]]: VCG-derived QRS area as a predictor of CRT response
- [[concepts/ECG-Conduction-Disturbances]]: VCG in LBBB classification and QRS-T angle in conduction disease
- [[concepts/HCM-Risk-SCD]]: spatial QRS-T angle for HCM detection and genotype stratification
- [[concepts/Sudden-Cardiac-Death]]: beat-to-beat T-vector variability as an SCD risk marker
- [[concepts/Electrical-Resynchronization-Metrics]]: QRS area alongside activation-time metrics for resynchronization assessment

### Sources

- [[sources/vcg-fronphysiol-2022]]: Review of Processing Pathological Vectorcardiographic Records for the Detection of Heart Disease (medium)
- [[sources/lbbb-evg-ane-2019]]: Re-evaluating the electro-vectorcardiographic criteria for left bundle branch block (high)
- [[sources/qrs-area-crt-jcm-2021]]: Left Ventricular Lead Placement Guided by Reduction in QRS Area (medium)
