---
dg-publish: true
title: "Electrical Resynchronization Metrics"
tags: [cardiac-resynchronization-therapy, ventricular-dyssynchrony, qrs-area, body-surface-mapping, electrocardiography]
last_updated: 2026-12-26
aliases: ["CRT Electrical Metrics", "QRS Area and SDAT"]
summary: "Noninvasive electrical resynchronization metrics (QRS duration, QRS area, V6RWPT, V6-V1 interpeak, SDAT, LVAT, dispersion) and invasive LV dP/dtmax and AV/VV timing for assessing ventricular dyssynchrony, capture, and pacing optimization."
---

# Electrical Resynchronization Metrics

## Introduction

Electrical resynchronization metrics noninvasively measure how dyssynchronous ventricular activation is and how completely pacing restores synchrony. They span time-domain QRS duration and peak-time markers, vectorcardiographic QRS area, and body-surface activation-time mapping (SDAT, LVAT, dispersion), complemented by invasive LV dP/dtmax and AV/VV timing. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/vcg-fronphysiol-2022|Front Physiol 2022]])

## Summary of Guidelines and Expert Consensus

No major guideline establishes QRS area, body-surface activation-time metrics, or semi-automated ECG measurement tools as formal CRT selection or optimization criteria. The table below summarizes the current evidentiary and regulatory status across metric families reported in the ingested literature.

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| QRS duration & LBBB morphology | Only electrical criterion embedded in CRT guidelines for patient selection | Time-domain summary ignores activation direction/morphology; poor manual reproducibility (~20 ms variability; ICC 0.27 to 0.29) | Standard guideline entry criterion (no new grade in metric sources) |
| QRS area (vectorcardiography) | Strongest noninvasive substrate and response predictor in observational cohorts; not embedded in guidelines | Needs Kors transformation software; lower variability (<50% of QRS duration) and tracks within-patient acute hemodynamics | No guideline recommendation (validation against surrogates/registries only) |
| Body-surface mapping (SDAT, LVAT, dispersion) | Research tool for global and intra-chamber activation-time heterogeneity; not in guidelines | Requires proprietary multi-electrode torso belt; can diverge sharply from QRS duration (e.g., anodal capture) | No guideline recommendation (20-patient LBBAP study only) |
| Physiology-based LBB capture markers (V6RWPT, V1-V6 interpeak) | Used procedurally to verify conduction-system engagement rather than chronic remodeling alone | Manual caliper agreement is poor (mean ICC 0.49); semi-automated median-beat tools raise ICC to 0.85 to 0.88 | No formal COR/LOE in metric sources (precision only, no invasive standard) |
| Acute hemodynamics (LV dP/dtmax) & AV/VV timing | Research contractility surrogate and mechanistic timing benchmark | Electrical narrowing and LV dP/dtmax can diverge sharply; fixed AV programming forfeits ~30% of hemodynamic gain | No guideline mandate for routine invasive optimization |

(Sources: [[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/vcg-fronphysiol-2022|Front Physiol 2022]]; [[sources/crp-lbbap-jice-2023|JICE 2023]]; [[sources/AI-LBB-HRS-2026|Garnier 2026]]; [[sources/lot-europace-2026|CSPOT Timing 2026]])

## Detailed Discussion

### Comparison of Noninvasive Metric Families

| Metric | How Measured | Key Diagnostic / Predictive Performance | Main Limitation | Sources |
| --- | --- | --- | --- | --- |
| Paced QRS duration | Surface 12-lead ECG (manual calipers or semi-automated) | • Guideline entry metric<br>• Manual variability ~20 ms; semi-automated tool raises intra/inter ICC **0.27 to 0.76** and **0.29 to 0.73**<br>• In CSPOT echo, acute QRS shortening tracked 6-mo LVEF (**r=0.65**)<br>• I-CLAS cohorts consistently show narrower QRS with LBBAP/CSP (~129 vs 143 to 144 ms BiVP) | • Ignores direction/morphology<br>• Fails to discriminate 5 LV lead sites (p=0.23) or electrode pairs (p=0.77)<br>• **Longer** in selective LBBP than nonselective LBBP or LVSP | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]]; [[sources/lbbp-vs-lvsp-criteria-jaccep-2021\|Wu 2021]]; [[sources/AI-LBB-HRS-2026\|Garnier 2026]]; [[sources/iclas-lbbap-crt-hrs-2025\|I-CLAS 2025]]; [[sources/iclas-hfmref-hrs-2025\|I-CLAS HFmrEF 2025]] |
| QRS area | Kors transform to X, Y, Z orthogonal leads: √(Xarea² + Yarea² + Zarea²) | • Detects delayed LV lateral wall activation better than QRS duration or LBBB<br>• Variability <50% of QRS duration<br>• Baseline & ΔQRS area predict echo response, survival, MACE, and fewer VAs (incl. n=1,299 cohort)<br>• Tracks acute LV dP/dtmax (188 sites, Rs=0.47; median within-patient **R=0.76**, IQR 0.35 to 0.89)<br>• In **36/43 (84%)**, best QRS-area site within 5% of max %ΔLVdP/dtmax | • Requires custom VCG software (not commercially automated)<br>• Single primary research group (Maastricht/CARIM)<br>• Wide within-patient IQR (0.35 to 0.89) | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]]; [[sources/vcg-fronphysiol-2022\|Front Physiol 2022]] |
| SDAT, LVAT & LV/RV dispersion | Multi-electrode torso ECG belt (unipolar activation times) | • SDAT reduction predicts 6-mo reverse remodeling better than QRS duration/morphology/radial strain<br>• Optimized LBBAP cut **SDAT 47%** and **LV dispersion 61%** vs only **16%** QRS reduction (157 to 133 ms)<br>• Adding CS pacing (LOT-CRT) shortened LVAT (**22.7 vs 43.9 ms**, P=0.003) | • Small (n=20), Medtronic-funded study<br>• Internal p-value discrepancy between abstract and results<br>• Proprietary belt unavailable routinely | [[sources/crp-lbbap-jice-2023\|JICE 2023]] |
| V6RWPT / Stim-LVAT & V1-V6 interpeak | Unipolar 12-lead ECG, spike to R peak (manual vs NeuroKit2 median beat ≥3 beats) | • Direct invasive validation (n=30): Stim-LVAT fell from LVSP to LBB capture (non-LBBB **90.8 to 70.7 ms**, LBBB **97.4 to 81.7 ms**, both P<0.001)<br>• Abrupt Stim-LVAT drop **≥10 ms** and selective LBBP criteria: **100% specific** for direct LBB capture<br>• Semi-automated tool lifted mean ICC across V6RWPT, V1-V6 interpeak, and QRSd from **0.49 to 0.88** (intra) and **0.49 to 0.85** (inter) | • In **53.3%**, LBBP Stim-LVAT exceeded native PLBB-LVAT by ≥5 ms (cannot rule out capture)<br>• AI-LBB letter (n=48) proves precision, not diagnostic accuracy | [[sources/lbbp-vs-lvsp-criteria-jaccep-2021\|Wu 2021]]; [[sources/AI-LBB-HRS-2026\|Garnier 2026]] |

### Individualized Lead Placement (QRS Area)

| Anatomical Site / Electrode Pair | Mean ΔQRS Area (µVs) | Optimal Site Frequency (n=43) | Sources |
| --- | --- | --- | --- |
| Lateral LV | **-48 µVs** | **48%** | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]] |
| Anterolateral LV | **-43 µVs** | **24%** | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]] |
| Posterolateral / Anterior / Posterior | Anterior -13 µVs; Posterior **+9 µVs** (worsening) | Posterolateral **19%**; occasional anterior/posterior | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]] |
| Proximal vs distal electrode pair | **-39 vs -17 µVs** (mirrored hemodynamics) | Patient-specific | [[sources/qrs-area-crt-jcm-2021\|JCM 2021]] |

### Acute Hemodynamics (LV dP/dtmax) and Divergence from Electrical Metrics

| Comparison / Phenomenon | Electrical Change (QRS / Activation Time) | Hemodynamic Change (LV dP/dtmax) | Implication | Sources |
| --- | --- | --- | --- | --- |
| LOT-CRT vs BiVP vs LBBAP (CSPOT, n=48) | LOT-CRT **-29.5 ms** > BiVP -18.5 ms > unipolar -11.9 ms / bipolar -11.7 ms | BiVP **+26.4%** vs LOT-CRT **+25.8%** (P=0.45); both > unipolar +19.3% / bipolar +16.4% | Acute electrical superiority did not yield acute contractile superiority | [[sources/lot-crt-circep-2024\|CSPOT 2024]] |
| Anodal (ring) capture in bipolar LBBAP | Slightly **narrower** QRS duration (ECG belt) / similar paced QRS (CSPOT) | • Worsened LVAT (**51.9 vs 47.5 ms**, P=0.01) and LV dispersion (**10.5 vs 8.7 ms**, P=0.01)<br>• Reduced LV dP/dtmax (**+18.6% vs +23.7%** unipolar, P<0.001) | Optimizing QRS width alone can favor a hemodynamically inferior polarity | [[sources/crp-lbbap-jice-2023\|JICE 2023]]; [[sources/lot-crt-circep-2024\|CSPOT 2024]] |
| Acute surrogate vs 6-mo LVEF change (CSPOT echo) | Acute QRS shortening correlated with 6-mo LVEF change (**r=0.65**) | Acute ΔLV dP/dtmax did **not** correlate with 6-mo LVEF change (**r=0.01**) | Best acute intraprocedural target remains uncertain | [[sources/lot-crt-hrs-2025\|CSPOT Echo 2025]] |

### AV and VV Timing Optimization

| Modality | Optimal PAV (LV dP/dtmax) | Optimal PAV (QRS Duration) | Patient-Specific Regression Formula | VV Default (Predominantly IVCD) | Sources |
| --- | --- | --- | --- | --- | --- |
| LBBAP | **152 ms** | 164 ms | PAV ≈ 0.54 × (Ap-LBBs) + 3.8 ms | N/A | [[sources/lot-europace-2026\|CSPOT Timing 2026]] |
| LOT-CRT | **171 ms** | 160 ms | PAV ≈ 0.56 × (Ap-LBBs) + 7.7 ms | **VV = 0** (LBBAP -30 ms reduced dP/dtmax) | [[sources/lot-europace-2026\|CSPOT Timing 2026]] |
| BiVP | **167 ms** | 165 ms | PAV ≈ 0.48 × (Ap-RVs) + 28.0 ms | **VV = 0** | [[sources/lot-europace-2026\|CSPOT Timing 2026]] |

- **Magnitude of AV sensitivity:** A 60 ms deviation from optimal paced AV delay cut LV dP/dtmax benefit by roughly **30%** across LBBAP, LOT-CRT, and BiVP; regression-based formulas cut mean error by ~10 ms versus the best fixed delay. ([[sources/lot-europace-2026|CSPOT Timing 2026]])

## Other Subtopics & Evidences

### Direct Electrophysiological Validation Reference Standard

In the 30-patient invasive validation study (21 non-LBBB, 9 Strauss LBBB), retrograde His potentials matched intrinsic His-to-PLBB intervals (**21.8 ± 5.9 vs 21.8 ± 6.9 ms**), establishing direct LBB capture independent of surface ECG surrogates. Paced RBBB (R′ in V1) appeared in **100%** of LBB capture but also **23.4%** (non-LBBB) and **44.4%** (LBBB) of LVSP, proving morphology is necessary but insufficient; meanwhile, selective LBBP lengthened surface QRS relative to nonselective LBBP or LVSP because septal myocardial capture partially neutralizes delayed RV activation. ([[sources/lbbp-vs-lvsp-criteria-jaccep-2021|Wu 2021]])

### Integration of the Three Metric Families

Together, QRS duration (guideline gatekeeper), QRS area (best-validated substrate predictor), and SDAT/regional activation times (mechanistic dispersion readout) converge on the same physiological target: delayed LV lateral wall activation. Practical availability remains the barrier because only QRS duration is universally displayed on standard ECG reports. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/crp-lbbap-jice-2023|JICE 2023]])

## Knowledge Gaps

- **No metric-guided outcome RCT:** QRS area is validated against acute %ΔLVdP/dtmax and registries, and SDAT against 6-month remodeling in only 20 patients; no randomized trial has tested metric-guided CRT selection or programming against hard endpoints. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/crp-lbbap-jice-2023|JICE 2023]])
- **Evidence-practice gap:** Guidelines rely on QRS duration despite weaker reproducibility and substrate prediction than QRS area. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/vcg-fronphysiol-2022|Front Physiol 2022]])
- **Within-patient dispersion & cross-metric disagreement:** The IQR for QRS area vs LV dP/dtmax runs from **0.35 to 0.89**; QRS duration, QRS area, and SDAT have never been compared head-to-head with outcomes in one cohort; and anodal capture narrows QRS while worsening LVAT, LV dispersion, and LV dP/dtmax. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/crp-lbbap-jice-2023|JICE 2023]]; [[sources/lot-crt-circep-2024|CSPOT 2024]])
- **Single-group VCG & proprietary ECG-belt limits:** Maastricht/CARIM generated the Kors-transform QRS-area datasets (n=52 pooled acute cohorts) without commercial automation; the 20-patient ECG-belt study is Medtronic-funded, underpowered, has inconsistent LVAT p-values, and may hit a 40-electrode resolution floor. ([[sources/qrs-area-crt-jcm-2021|JCM 2021]]; [[sources/crp-lbbap-jice-2023|JICE 2023]])
- **Electrical vs mechanical decoupling:** Acute ΔLV dP/dtmax did not predict 6-month LVEF gain (r=0.01) while QRS shortening did (r=0.65), and unoptimized AV delay confounds pacing-modality comparisons. ([[sources/lot-crt-hrs-2025|CSPOT Echo 2025]]; [[sources/lot-europace-2026|CSPOT Timing 2026]])
- **Semi-automated tool scope:** Garnier 2026 is a 484-word single-center research letter (LabSystem PRO, 14.7 s unipolar recordings, developer readers, no capture-classification endpoint or public code availability). ([[sources/AI-LBB-HRS-2026|Garnier 2026]])

## Related Topics & Sources

### Related Topics
- Part of [[concepts/Cardiac-Resynchronization-Therapy]] (parent CRT hub including selection criteria)
- Related to [[entities/Vectorcardiography]] · [[concepts/LBBB-Criteria]] · [[concepts/Left-Bundle-Branch-Area-Pacing]]
- Related to [[concepts/Conduction-System-Pacing]] · [[concepts/LOT-CRT]] · [[entities/CRT-Devices]]

### Sources
- [[sources/qrs-area-crt-jcm-2021]]
- [[sources/crp-lbbap-jice-2023]]
- [[sources/vcg-fronphysiol-2022]]
- [[sources/lbbp-vs-lvsp-criteria-jaccep-2021]]
- [[sources/lot-crt-circep-2024]]
- [[sources/lot-crt-hrs-2025]]
- [[sources/lot-europace-2026]]
- [[sources/iclas-hfmref-hrs-2025]]
- [[sources/iclas-lbbap-crt-hrs-2025]]
- [[sources/AI-LBB-HRS-2026]]
