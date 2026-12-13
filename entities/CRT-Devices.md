---
dg-publish: true
title: "CRT Devices (CRT-P and CRT-D)"
tags: [cardiac-resynchronization-therapy, heart-failure, HFrEF, biventricular-pacing, device-therapy, left-ventricular-lead]
last_updated: 2026-11-28
aliases: ["Biventricular Pacemaker", "BiV ICD", "CRT-D", "CRT-P"]
summary: "A CRT device is a pacemaker or defibrillator generator with an additional left ventricular pacing lead, usually placed in a coronary vein through the coronary sinus, so that the right and left ventricles..."
---

# CRT Devices (CRT-P and CRT-D)

**Contents.** [[#Details]] · [[#Device Configurations]] · [[#Choosing CRT-P or CRT-D]] · [[#LV Lead and Implant Technique]] · [[#Programming and Optimisation]] · [[#Follow-Up and Monitoring]] · [[#Upgrade and Generator Replacement]] · [[#Magnetic Resonance Imaging]] · [[#Contradictions / Open Questions]] · [[#Connections]] · [[#Sources]]

## Details

A CRT device is a pacemaker or defibrillator generator with an additional left ventricular pacing lead, usually placed in a coronary vein through the coronary sinus, so that the right and left ventricles can be paced together. The **CRT-D** form adds a defibrillation coil for cardioversion, defibrillation and antitachycardia pacing; the **CRT-P** form does not. Both are programmable across atrioventricular and interventricular timing, and both depend on a high percentage of biventricular capture for their benefit.

The device is the delivery mechanism, not the therapy. Who should receive it, what the trials showed, and how it compares with conduction system pacing are on [[concepts/Cardiac-Resynchronization-Therapy]] and its three detailed pages: [[concepts/CRT-Indications]], [[concepts/CRT-Outcomes]] and [[concepts/CSP-vs-Biventricular-Pacing]]. This page covers the hardware and the device-level decisions.

## Key Facts

### Device Configurations

| Configuration | Leads | Adds | Status |
|---|---|---|---|
| **CRT-P** | Right atrial (if needed), right ventricular, left ventricular via coronary sinus | Resynchronisation only | Established |
| **CRT-D** | As CRT-P, with a right ventricular shock coil | Cardioversion, defibrillation, antitachycardia pacing | Established; the default where primary-prevention criteria are met |
| **CSP-CRT** | His bundle or left bundle branch area lead, usually with a left ventricular lead omitted | Conduction system capture | No guideline recommendation in HFrEF; alternative at 2a/2b |
| **LOT-CRT** | Left bundle branch area lead in place of the right ventricular lead, plus a coronary sinus lead | Greatest QRS narrowing | Investigational; see [[concepts/LOT-CRT]] |

([[sources/HF-ESC-2026]], rating: very high; [[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)

- **The left ventricular lead is the part that fails or cannot be placed.** Coronary venous anatomy determines whether a lateral branch is available and how stable the lead is, and it is the reason lead position is still chosen anatomically rather than electrically.
- **Purpose-built CSP defibrillation leads now exist.** A 7.3-F stylet-driven, dedicated bipolar lead placed in the left bundle branch area and connected to the DF4 right ventricular port allows LOT-CRT with defibrillation backup; in the single-arm ASCEND CSP study implantation succeeded in 98.1%, defibrillation succeeded in every patient tested, and six-month freedom from lead-related serious adverse device effects was 98.1%. ([[sources/CSP-CRT-JACCEP-2026]], rating: medium)
- **Quadripolar left ventricular leads are recommended at Class 1, B-R,** over bipolar leads, because they allow more pacing configurations and reduce the need for physical repositioning. ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)

### Choosing CRT-P or CRT-D

| Situation | Device | Basis |
|---|---|---|
| Also meets primary-prevention ICD criteria (LVEF ≤35%, NYHA II–IV) | **CRT-D** | Most of the CRT population; guidelines prefer the defibrillator |
| No ICD indication — comorbidity, recovered LVEF, patient preference | **CRT-P** | Shared decision-making |
| Life expectancy <1 year | Either, by shared decision | 1 / C-EO |
| De novo at left ventricular assist device implantation | **No CRT-D** | R(2–3): the left ventricular lead is redundant once the pump unloads the ventricle |
| At elective replacement with recovered LVEF | **Continue CRT** | 1 / C-LD to continue; replacing CRT-D versus revising to CRT-P is 1 / B-NR shared decision-making |

([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high; [[sources/icd-crt-auc-2025]], rating: high; [[sources/HF-ESC-2026]], rating: very high)

- **The defibrillator buys a reduction in sudden death, not in heart failure.** In CARE-HF, 7% of CRT-P patients died suddenly — 35% of all deaths in that arm — which is the residual risk a CRT-D addresses. The evidence for the device comparison is indirect; see [[concepts/CRT-Outcomes]]. ([[sources/crt-carehf-nejm-2005]], rating: very high)
- **Arrhythmic risk persists after LVEF normalisation,** which is why the guideline makes CRT-D replacement versus downgrade a shared decision rather than an automatic downgrade. ([[sources/cardiac-physiologic-pacing-hrs-2023]])
- **Magnetic resonance scar imaging is proposed as a reason to withhold the defibrillator,** but that strategy used conduction system pacing, was single-centre and non-randomised, and is not a device-labelling indication. ([[sources/mri-lbbap-hrs-2025]], rating: high)
- **De novo CRT-D at LVAD implantation is rated R(2–3)** — a rare instance of the appropriateness criteria separating CRT from ICD, since a de novo ICD in the same setting is M(4–6). ([[sources/icd-crt-auc-2025]], rating: high)

### LV Lead and Implant Technique

- **Lead position is chosen by coronary venous anatomy,** because no randomised comparison has shown an outcome difference between anatomical sites — even though electrical mapping suggests the optimal site is patient-specific. ([[sources/qrs-area-crt-jcm-2021]], rating: medium)
- **The guideline specifies the technique:** a non-apical left ventricular lead position (2a/C-LD), targeting sites of late activation (2b/C-LD), and programming to the narrowest achievable QRS (2a/B-NR). ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)
- **QRS area is the candidate intraprocedural substitute for anatomy.** In an acute study of 52 patients and 188 pacing sites, lateral pacing reduced QRS area most (−48 µVs) and anterolateral nearly as much (−43 µVs), against −13 µVs anterior and +9 µVs posterior; the proximal quadripolar electrode pair outperformed the distal (−39 vs −17 µVs), and the best site was lateral in 48%, anterolateral in 24% and posterolateral in 19%. ([[sources/qrs-area-crt-jcm-2021]])
- **Automatic QRS-area calculation is not commercially available,** so the technique remains a research procedure. See [[concepts/Electrical-Resynchronization-Metrics]].

### Programming and Optimisation

- **Program to the narrowest paced QRS** (2a/B-NR); this is the one programming instruction the guideline grades, and it applies to atrioventricular and interventricular timing alike. ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)
- **Atrioventricular timing matters as much as lead position:** in LOT-CRT a 60 ms deviation from the optimal atrioventricular delay reduced the haemodynamic benefit by about 30%, the same sensitivity described for biventricular pacing, with ventricular-to-ventricular timing optimal at zero on average. ([[sources/lot-europace-2026]], rating: high)
- **In atrial fibrillation, biventricular capture percentage is the variable to program and to check,** because rate control alone cannot guarantee it and the indication depends on near-continuous pacing. See [[concepts/CRT-Indications]]. ([[sources/icd-crt-auc-2025]], rating: high)

### Follow-Up and Monitoring

- **Echocardiogram at 3–12 months** (1/B-NR) to assess response and reverse remodelling, and **remote monitoring** (1/B-NR) for device and heart failure surveillance. ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)
- **Joint heart failure and device clinics** are recommended at 2a/B-NR, and **continuation of guideline-directed medical therapy after LVEF recovery** at 2a/C-LD.
- **Thoracic impedance used alone to manage congestion is COR 3: No Benefit** — a monitoring parameter, not a management strategy.

### Upgrade and Generator Replacement

- **Upgrade to CRT is indicated for pacing-induced cardiomyopathy** — an LVEF fall ≥10% or LVEF <50% attributable to right ventricular pacing, or pre-emptively at >40% pacing burden with LVEF ≤50% (A(7) for both). ([[sources/icd-crt-auc-2025]], rating: high)
- **ESC requires a QRS ≥150 ms alongside a ≥20% pacing burden** for upgrade in a paced or ICD patient with worsening heart failure (IIa/B1), and the supporting randomised evidence is BUDAPEST-CRT Upgrade (n=360, HR 0.27 for death or heart failure hospitalisation). ([[sources/HF-ESC-2026]], rating: very high)
- **The risk starts below the upgrade threshold:** pacing-induced cardiomyopathy developed in 19.5% of 257 eligible patients over a mean 3.3 years, including 13% of those pacing only 20–39% of the time. See [[concepts/Pacing-Induced-Cardiomyopathy]]. ([[sources/pacing-induced-cmp-hrs-2014]], rating: medium)
- **At elective replacement, continue CRT** in heart failure with improved ejection fraction (1/C-LD) and in anyone thought to have benefited (1/C-EO). ([[sources/cardiac-physiologic-pacing-hrs-2023]])

### Magnetic Resonance Imaging

- **MRI-conditional labelling is a device property; MRI-directed decision-making is not.** The former determines whether a patient with a device can be scanned, the latter is an unproven strategy for choosing whether a defibrillator is implanted at all. ([[sources/mri-lbbap-hrs-2025]], rating: high)
- **Scar burden predicts both response and arrhythmic risk:** in LBBB-associated non-ischaemic cardiomyopathy, under 10% scar predicted LVEF normalisation in 82.2% at two years and a low event rate, while 10% or more carried a composite of 26.1% against 6.9%. ([[sources/mri-lbbap-hrs-2025]])

## Contradictions / Open Questions

- **The device choice rests on indirect evidence.** COMPANION's CRT-P mortality result was borderline (P=0.059) and CARE-HF's was significant with longer follow-up, so the apparent superiority of CRT-D may reflect follow-up duration rather than defibrillator efficacy; no trial has been powered for a head-to-head comparison. ([[sources/crt-companion-nejm-2004]], rating: very high; [[sources/crt-carehf-nejm-2005]], rating: very high)
- **Upgrade criteria disagree across frameworks,** so the same paced patient can be A(7) under the AUC, IIa/B1 under ESC and outside both — and 13% of patients pacing only 20–39% of the time develop pacing-induced cardiomyopathy, which is below every threshold. ([[sources/icd-crt-auc-2025]], rating: high; [[sources/HF-ESC-2026]], rating: very high)
- **LV lead placement is anatomically guided by default and electrically guided in research,** and the two are known to disagree within the individual: the within-patient correlation between the best electrical and best haemodynamic site has an interquartile range of 0.35–0.89. ([[sources/qrs-area-crt-jcm-2021]], rating: medium)
- **The MRI-directed strategy conflates two questions.** It uses scar imaging to withhold a defibrillator and conduction system pacing to deliver resynchronisation, in a single-centre non-randomised cohort with a wide confidence interval (HR 16.52, 95% CI 3.41–80.28) — neither element has been tested separately. ([[sources/mri-lbbap-hrs-2025]], rating: high)
- **Withholding device therapy on life expectancy is graded 1/C-EO,** which is expert opinion rather than evidence, and it sits uneasily beside the 1/B-NR recommendation to continue CRT indefinitely after LVEF recovery. ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high)

## Connections

- [[concepts/Cardiac-Resynchronization-Therapy]] — the therapy, mechanism and evidence overview
- [[concepts/CRT-Indications]] — who qualifies, across three frameworks
- [[concepts/CRT-Outcomes]] — the trial evidence for CRT-P and CRT-D
- [[concepts/CSP-vs-Biventricular-Pacing]] — whether a conduction system lead replaces the coronary sinus lead
- [[entities/ICD]] — the defibrillator component of CRT-D
- [[concepts/Pacing-Induced-Cardiomyopathy]] — the condition that drives upgrade
- [[concepts/Electrical-Resynchronization-Metrics]] — QRS area and activation timing as lead-selection measures
- [[concepts/LOT-CRT]] — the hybrid configuration
- [[concepts/Left-Bundle-Branch-Area-Pacing]] — the lead position used in CSP-CRT
- [[concepts/HFrEF-Management]] — CRT within the treatment pathway

## Sources

- [[sources/CSP-CRT-JACCEP-2026]]
- [[sources/cardiac-physiologic-pacing-hrs-2023]]
- [[sources/HF-ESC-2026]]
- [[sources/icd-crt-auc-2025]]
- [[sources/crt-companion-nejm-2004]]
- [[sources/crt-carehf-nejm-2005]]
- [[sources/pacing-induced-cmp-hrs-2014]]
- [[sources/qrs-area-crt-jcm-2021]]
- [[sources/lot-europace-2026]]
- [[sources/mri-lbbap-hrs-2025]]
