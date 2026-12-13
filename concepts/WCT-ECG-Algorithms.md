---
dg-publish: true
title: "WCT ECG Algorithms"
tags: [wide-complex-tachycardia, ventricular-tachycardia, electrocardiography, ECG-algorithm]
last_updated: 2026-12-13
aliases: ["Wide Complex Tachycardia Algorithms", "Brugada Algorithm", "Vereckei Algorithm", "Basel Algorithm"]
summary: "Comprehensive comparison of WCT ECG differentiation algorithms: Brugada, Vereckei aVR, Pava RWPT, Lau Bayesian, Jastrzebski, Chen Limb Lead, Pachon, Basel, classical morphological criteria, automated paired-ECG models, and limitations."
---

# WCT ECG Algorithms

## Definition
WCT ECG algorithms operationalize ventricular activation velocity, axis, concordance, AV dissociation, and baseline-ECG comparison to differentiate ventricular tachycardia from supraventricular tachycardia with aberrancy; all show high derivation accuracy in EP laboratories but substantially lower real-world specificity, leaving ~1 in 10 WCTs indeterminate even for experts. ([[sources/wct-bmj-2021]], rating: medium; [[sources/wct-kashou-jaha-2020]], rating: medium)

## Key Concepts

### Overview of Published Algorithms

| Algorithm | Year | Design | Key Criteria | Leads | Complexity |
|---|---|---|---|---|---|
| Brugada | 1991 | Multistep | RS absent in precordials; RS >100 ms; AV dissociation; V1/V6 morphology | All 12 | High |
| Griffith (default) | 1994 | VT-as-default | SWCT only if typical LBBB or RBBB criteria met; all others = VT | V1, V6 | Low |
| Lau (Bayesian) | 2000 | Multiplicative LR | Pretest LR=4 × serial criterion LRs; final LR ≥1 = VT | All 12 | Very high |
| Vereckei (aVR) | 2008 | Multistep | Initial R in aVR; initial r/q >40 ms; notching; Vi/Vt ≤1 | aVR only | High |
| Pava (RWPT) | 2010 | Single criterion | RWPT in lead II ≥50 ms | Lead II | Very low |
| Jastrzebski (VT score) | 2016 | Point-based | 5 criteria; RBBB pattern only; PPV 100% for score ≥4 | Multiple | Moderate |
| Pachón | 2019 | Point-based | 7 criteria (4 baseline comparisons); PPV 100% VT (≥2), 98% SWCT (−1) | All 12 | Moderate |
| Chen (LLA) | 2019 | Multistep | Monophasic R aVR; OR neg I+II+III; OR opposing limb leads (OQL) | Limb leads | Low (no measurement) |
| Basel | 2022 | Multistep (≥2/3) | Clinical high-risk + Lead II TFP >40 ms + Lead aVR TFP >40 ms | II + aVR | Very low |

### Likelihood Ratios and Derivation Performance
Individual ECG features carry wide diagnostic weight (adapted from Lau et al. in [[sources/wct-bmj-2021]], rating: medium):

| Feature | Likelihood ratio for VT |
|---|---|
| QRS width >160 ms | 22.9 |
| Intrinsicoid deflection in V6 >80 ms | 19.3 |
| Northwest axis | 7.9 |
| Left-axis deviation with RBBB-like pattern | 8.2 |
| Right-axis deviation with LBBB-like pattern | 3.9 |
| RBBB-like V1: taller left peak | 50 |
| RBBB-like V1: biphasic Rs or qR | 4.0 |
| LBBB-like V1/V2: r ≥40 ms | 50 |
| LBBB-like V1/V2: notched S downstroke | 50 |
| LBBB-like V1/V2: S nadir >60 ms | 50 |
| V6 monophasic QS or biphasic rS | 50 |

Original derivation performance (not consistently reproduced externally; [[sources/wct-bmj-2021]]):

| Algorithm | Sensitivity (%) | Specificity (%) | Accuracy (%) |
|---|---|---|---|
| Kindwall | 100 | 88.9 | 97.4 |
| Brugada | 98.7 | 96.5 | 98.0 |
| Vereckei (2007) | 95.7 | 72.4 | 90.3 |
| Vereckei aVR (2008) | 96.5 | 75.0 | 91.5 |
| Pava RWPT | 93.2 | 99.3 | — |
| Chen limb lead | 87.2 | 90.8 | 88.1 |

AV dissociation has ~100% specificity but only ~22% sensitivity on 12-lead ECG (1:1 P-QRS does not exclude VT); capture and fusion beats confirm AV dissociation but require baseline ECG comparison. Criteria are unreliable with Class I/III drugs, severe electrolyte shifts, congenital heart disease, prior cardiac surgery/ablation, and immediately post-arrest. ([[sources/wct-bmj-2021]])

### Major Algorithms in Detail

#### Brugada 4-Step Algorithm (1991)
Derived in 554 BCTs (derivation Sn 98.7%, Sp 96.5%; [[sources/vt-brugada-circ-1991]], rating: very high):
1. Absence of an RS complex in all precordial leads → **VT**.
2. RS interval >100 ms in any precordial lead → **VT**.
3. AV dissociation present → **VT**.
4. Morphological VT criteria in both V1 and V6 → **VT**; otherwise **SVT with aberrancy**.

![](/raw/assets/SVT-VT-Europace-2011.pdf-3-0.png)

Grimm et al. (240 BCTs) found >90% sensitivity but ~70% specificity for RBBB and 87% for LBBB (no gain from combining Wellens and Brugada). Real-world specificity fell to **59.5% overall** and **48.1% in RBBB patterns** vs 75.9% in LBBB (Steps 1–3 kept 98%/94%/94% specificity; Step 4 failed largely due to SVT with RBBB+LAFB misclassified as VT) ([[sources/vt-chen-hrs-2019]], rating: high).

#### Vereckei aVR Algorithm (2007/2008)
2007 12-lead steps: (1) AV dissociation; (2) initial R in aVR; (3) Vi/Vt ≤1. 2008 aVR-only simplification (identical accuracy in 313 patients): (1) initial R wave; (2) initial r or q >40 ms; (3) notching on initial downstroke; (4) Vi/Vt ≤1 ([[sources/vt-vereckei-ehj-2007]], rating: high).

![](/raw/assets/SVT-VT-Europace-2011.pdf-4-0.png)

Accuracy reached 90.3% vs Brugada 84.8% (P=0.006; Step 4 Vi/Vt 82.2% vs Brugada morphology 68%). Measurement reproducibility is limited by near-isoelectric aVR (15/528) and borderline 40 ms q waves (32/528), yielding κ=0.90 vs LLA κ=0.98 ([[sources/vt-chen-hrs-2019]]).

#### Chen Limb Lead Algorithm (LLA, 2019)
Frontal-plane only, zero caliper measurements; VT diagnosed if **any one** criterion is present (n=528 EP-confirmed: Sn 87.2%, **Sp 90.8%**, **PPV 96.7%**, **κ 0.98**; [[sources/vt-chen-hrs-2019]], rating: high):
1. **Monophasic R wave in aVR** (extreme superior VT axis).
2. **Predominantly negative QRS in I, II, and III simultaneously** (northwest axis).
3. **Opposing QRS in Limb leads (OQL):** concordant monophasic QRS in all inferior leads (II, III, aVF) AND concordant opposite-polarity monophasic QRS in ≥2 of I, aVL, aVR (vertical muscle-to-muscle VT spread vs horizontal His-Purkinje SVT spread).

LLA achieves the highest specificity (90.8% vs Brugada 59.5%, Vereckei 76.3%) and works on limb-lead telemetry/Holter, but misses conduction-system VTs (fascicular, para-Hisian, papillary muscle) and non-extreme-axis VTs.

#### Basel Algorithm (Moccetti et al., 2022)
VT diagnosed if **≥2 of 3** criteria are present (0–1 = SVT; [[sources/svt-vt-basel-jaccep-2022]], rating: high):
1. **Clinical high-risk feature:** prior MI, CHF with LVEF ≤35%, or implanted ICD/CRT-D.
2. **Lead II time to first peak (TFP) >40 ms** (QRS onset to first polarity change).
3. **Lead aVR TFP >40 ms**.

![](/raw/assets/SVT-VT-JACCEP-2022.pdf-2-0.png)

Validation (n=203; 151 VT, 52 SVT): Sn 93.3%, Sp 90.4%. In physician testing (8 clinicians, 50 ECGs), Basel beat Vereckei (81% vs 72%; P=0.002) and Chen (72%; P=0.03) in accuracy and cut **time to diagnosis to 38 s vs 106 s (Brugada, P=0.002) and 48 s (Vereckei, P=0.02)**, especially among fellows and residents.

#### Pava, Lau, Jastrzebski, and Pachón Algorithms
- **Pava RWPT (2010):** lead II RWPT ≥50 ms = VT; simple and fast with high derivation specificity but limited sensitivity if used alone.
- **Lau Bayesian (2000):** multiplies pretest odds (LR=4) serially by criterion LRs (final LR ≥1 = VT; e.g., V6 QS LR=50); avoids early truncation but requires bedside arithmetic and assumes criterion independence ([[sources/wct-kashou-jaha-2020]]).
- **Jastrzebski VT Score (2016):** 5-criterion score for RBBB-pattern WCT; score ≥4 gives 100% PPV while leaving lower scores indeterminate.
- **Pachón (2019):** PPV 100% for VT (score ≥2) and 98% for SWCT (score −1), with four high-specificity baseline-ECG rules: sudden QRS normalization in baseline AF (Sn 11%, Sp 100% VT), narrower QRS during WCT than baseline (Sn 10%, Sp 99% VT), discordant BBB vs preexisting BBB (Sn 15%, Sp 99% VT), and identical WCT-to-baseline QRS (Sn 37%, Sp 99% SWCT) ([[sources/wct-baseline-jecg-2021]], rating: low).

### Classical Morphological Criteria (1965–1997)
Embedded across modern algorithms ([[sources/svt-vt-europace-2011]], rating: high):
- **Sandler & Marriott (1965) & Rabbit Ears (1971):** monophasic/biphasic V1 in 92% of RBBB-like VEBs vs triphasic (rsR'/rSR') favoring SVT; taller left peak ("bad rabbit") favors VT while taller right peak ("good rabbit") favors RBBB aberrancy. Baseline initial vector matched in 44% of SVT aberrant beats vs 4% of PVCs.
- **Precordial concordance (Marriott):** positive concordance favors VT (exception: left posterior/lateral antidromic AVRT); negative concordance is nearly always VT (single case report with pectus excavatum + LBBB SVT).
- **Swanick (1972) & Wellens (1978):** RBBB-like VT favored by S in V4 deeper than V1, V1 r ≥30 ms, negative lead I, or QR/QS in V5–V6 (89% of post-MI VT; absent in idiopathic VT, Coumel 1984).
- **Griffith (1991) & Alberca (1997):** Griffith's 4 independent predictors (prior MI, negative aVF, mono/biphasic V1 in RBBB, axis shift ≥40° from baseline) reached 93–95% accuracy but only 50% sensitivity in fascicular/normal-heart VT. Among 12 criteria, Alberca found only 5 with >90% specificity: Rsr'/Rr' in V1 with RBBB (98%), QS/QR/R in V6 with RBBB (98%), any Q in V6 with LBBB (92%), full precordial concordance (100%), and absent precordial RS (91%).

![](/raw/assets/SVT-VT-Europace-2011.pdf-2-0.png)

### Automated Paired-ECG Models
Three Mayo Clinic / Washington University logistic regression models compare paired WCT and baseline ECGs via CEI software ([[sources/wct-kashou-jaha-2020]]; [[sources/wct-baseline-jecg-2021]]):

| Method | Year | Key Variables | AUC |
|---|---|---|---|
| WCT Formula | 2019 | Frontal and horizontal percent amplitude change (PAC) | **0.97** |
| VT Prediction Model | 2020 | QRS duration change, QRS axis change, T-wave axis change | **0.90** |
| WCT Formula II | 2020 | Frontal and horizontal percent time-voltage area change (PTVAC) | **0.96** |

In derivation, VT frontal PTVAC was 226.5% vs SWCT 53.6% (p<0.001) and T-wave axis shift was 92° vs 41° (p<0.001). All three require a paired baseline ECG, restricting acute emergency applicability; deep-learning real-time classifiers remain investigational.

### Limitations Across Algorithms
- **Universal blind spots:** fascicular VT (RS <80 ms), antidromic AVRT, Mahaim tachycardia, Class Ic/III toxicity, and bundle branch reentry VT.
- **EP-laboratory validation and referral bias:** nearly all algorithms derive from tertiary EP cohorts (VT ~74–75%) with only one real-world validation study, leaving unselected acute performance poorly defined. ([[sources/wct-kashou-jaha-2020]])

## Contradictions / Open Questions
- **Basel speed vs clinical outcomes:** whether Basel's 38 s vs 106 s diagnostic speed improves time-to-treatment or clinical outcomes has not been tested in an RCT or prospective registry, and its clinical criterion conflates LVEF ≤35% with ICD presence. ([[sources/svt-vt-basel-jaccep-2022]], rating: high)
- **Automated real-time WCT classification remains unvalidated:** paired-ECG formulas achieve AUC 0.90–0.97 offline, yet no validated real-time ECG-machine algorithm exists for acute care without a baseline tracing. ([[sources/wct-kashou-jaha-2020]], rating: medium)

## Connections
- Part of [[concepts/Wide-Complex-Tachycardia]] — the parent overview covering epidemiology, physiology, special diagnostic challenges, and acute ESC/AHA management
- Related to [[concepts/Fascicular-Ventricular-Tachycardia]] — Michowitz 4-criterion model for the primary algorithm blind spot
- Related to [[concepts/ECG-Conduction-Disturbances]] — baseline RBBB/LBBB patterns driving Brugada Step 4 false positives

## Sources
- [[sources/vt-brugada-circ-1991]]
- [[sources/vt-vereckei-ehj-2007]]
- [[sources/vt-chen-hrs-2019]]
- [[sources/svt-vt-europace-2011]]
- [[sources/svt-vt-basel-jaccep-2022]]
- [[sources/wct-kashou-jaha-2020]]
- [[sources/wct-baseline-jecg-2021]]
- [[sources/wct-bmj-2021]]
