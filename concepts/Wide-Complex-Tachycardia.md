---
dg-publish: true
title: "Wide Complex Tachycardia"
tags: [wide-complex-tachycardia, ventricular-tachycardia, supraventricular-tachycardia, electrocardiography, ECG-algorithm]
last_updated: 2026-12-26
aliases: ["WCT", "Broad Complex Tachycardia", "WCT ECG Algorithms", "Wide Complex Tachycardia Algorithms", "Brugada Algorithm", "Vereckei Algorithm", "Basel Algorithm"]
summary: "Regular tachycardia with QRS >=120 ms (VT in 50-80% depending on clinical setting); integrates diagnostic physiology, bedside assessment, Brugada/Vereckei/Chen/Basel/Pava/Lau/Jastrzebski/Pachon/classical/automated ECG algorithms, diagnostic pitfalls, and acute ESC/AHA management."
---

# Wide Complex Tachycardia (WCT)

## Introduction

Wide QRS complex tachycardia (WCT) is a regular tachycardia with a QRS duration ≥120 ms and represents a diagnostic emergency. Ventricular tachycardia (VT) accounts for 50–80% of cases depending on clinical setting, with the remainder due to supraventricular tachycardia (SVT) with aberrancy, pre-excited SVT, pacing, or toxic-metabolic widening. Misdiagnosing VT or pre-excited arrhythmias as benign SVT risks hemodynamic collapse or ventricular fibrillation, so uncertainty favors treating as VT.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Default diagnostic approach | • Treat uncertain regular WCT without typical BBB morphology as VT by default<br>• Combining morphology, AV dissociation, and structural heart disease yields >95% PPV for VT<br>• Hemodynamic stability does not exclude VT | • AHA 2015 and ESC 2019 both emphasize default VT management<br>• ESC 2019 pairs bedside clinical assessment with updated algorithm limitations<br>• Griffith 1994 formalized the VT-as-default ECG rule | Consensus principle ([[sources/svt-aha-2015\|AHA 2015 SVT]]; [[sources/svt-esc-2019\|ESC 2019 SVT]]) |
| Acute cardioversion and vagal maneuvers | • Synchronized DC cardioversion is mandatory for unstable WCT and always appropriate if stable<br>• Vagal maneuvers are a safe initial bedside test in stable regular WCT | • No major divergence on DC cardioversion or vagal maneuvers<br>• Keep a defibrillator immediately ready if administering diagnostic adenosine | • Class I/B (ESC 2019) for DC cardioversion<br>• Class I/C (ESC 2019) for vagal maneuvers |
| IV procainamide | • Preferred pharmacologic agent for hemodynamically stable WCT of unknown etiology<br>• Prolongs myocardial, accessory-pathway, and retrograde AV nodal refractoriness | • PROCAMIO showed higher 40-minute termination and fewer major cardiac adverse events vs IV amiodarone<br>• Limited by lack of drug availability in many countries | Class IIa/B ([[sources/svt-esc-2019\|ESC 2019 SVT]]) |
| IV adenosine | • Reasonable for stable, regular, monomorphic WCT with no resting pre-excitation<br>• Can unmask AV dissociation by blocking retrograde VA conduction | • Contraindicated if irregular or resting pre-excitation is present (risk of AF degenerating to VF)<br>• Requires immediate defibrillator backup in case antidromic AVRT converts to pre-excited AF | Class IIa/C ([[sources/svt-esc-2019\|ESC 2019 SVT]]) |
| IV amiodarone | • Second-line pharmacologic option for stable WCT when etiology is uncertain<br>• Widely used where IV procainamide is unavailable | • Downgraded from Class I (2003) to IIb/B in ESC 2019 after PROCAMIO<br>• Contraindicated (harm) in pre-excited AF because of VF risk | Class IIb/B ([[sources/svt-esc-2019\|ESC 2019 SVT]]) |
| IV verapamil and AV nodal blockers | • Avoid IV verapamil in WCT of unknown etiology<br>• Avoid verapamil, diltiazem, digoxin, amiodarone, and beta-blockers in pre-excited AF | • AV nodal blockade risks hemodynamic collapse in VT<br>• In pre-excited AF, AV nodal blockade accelerates accessory-pathway conduction and precipitates VF | • Class III/B (ESC 2019) against verapamil in unknown WCT<br>• Class III/Harm (AHA 2015) in pre-excited AF |

Sources: [[sources/svt-aha-2015|ACC/AHA/HRS 2015 SVT]] (very high), [[sources/svt-esc-2019|ESC 2019 SVT]] (very high), [[sources/svt-vt-europace-2011|Europace 2011 BCT Review]] (high).

## Detailed Discussion

### Epidemiology and Differential Diagnosis

Published WCT algorithm metrics largely derive from tertiary electrophysiology (EP) referral cohorts with VT prevalence of ~74–75%, systematically overestimating predictive performance in unselected community emergency departments ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]], rating: medium).

- **VT (50–80%):** ~80% in tertiary EP series and structural heart disease; 50–70% in unselected emergency cohorts. Mechanisms include scar-based reentry, automaticity, and triggered activity.
- **SVT with aberrant conduction (~15–20%):** Preexisting or rate-related bundle branch block (BBB) with rapid initial His-Purkinje ventricular activation.
- **Pre-excited SVT (<5%):** Antidromic AVRT or Mahaim tachycardia activating myocardium muscle-to-muscle via an accessory pathway.
- **Ventricular-paced rhythms and toxic-metabolic widening:** Hyperkalemia and Class I sodium-channel blocker toxicity can mimic VT.

### Physiological Basis of Differentiation

Initial ventricular activation distinguishes VT from aberrant SVT. In VT, activation spreads slowly muscle-to-muscle, prolonging the initial QRS deflection (delayed time to first peak in leads II and aVR), then accelerates once the His-Purkinje network is engaged. In SVT with BBB, initial activation uses the His-Purkinje system (short time to first peak <40 ms), delaying only terminal activation in the blocked bundle's territory.

Supraventricular WCT (SWCT) is constrained by the His-Purkinje system to morphologies close to the baseline sinus ECG, whereas VT propagates freely and usually alters both depolarization and repolarization markedly relative to baseline ([[sources/wct-baseline-jecg-2021|JECG 2021 Baseline Comparison]], rating: low). Key exceptions that mimic baseline morphology are fascicular VT and bundle branch reentry VT (BBRT).

### Clinical Assessment and Hallmark ECG Principles

Hemodynamic stability does not distinguish VT from SVT: VT can be well tolerated and SVT can cause shock. Physical examination findings of AV dissociation (intermittent cannon A waves versus regular AVNRT frog sign) are unreliable at the bedside. Retrograde 1:1, 2:1, or Wenckebach VA conduction occurs in up to 50% of VTs, and visible dissociated P waves appear on the 12-lead ECG in only ~20–22% of VTs ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]; [[sources/wct-bmj-2021|BMJ 2021 WCT]], rating: medium). Capture and fusion beats confirm AV dissociation but require baseline ECG comparison. IV adenosine can unmask AV dissociation by blocking retrograde VA conduction; Lewis lead placement (RA electrode at right 2nd intercostal space parasternal, LA at right 4th intercostal space, 1 mV = 20 mm) and echocardiography (M-mode/Doppler) aid detection.

Seven hallmark ECG building blocks underpin structured WCT differentiation ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]; [[sources/wct-baseline-jecg-2021|JECG 2021 Baseline Comparison]]):

1. **AV dissociation:** Near-100% specific for VT when unequivocally present, but only ~20–22% sensitive (1:1 P-QRS relationship does not exclude VT).
2. **Morphological criteria (V1–V2, V6):** Configurations incompatible with typical RBBB or LBBB favor VT (exceptions: fascicular VT and BBRT).
3. **QRS duration:** >140 ms (RBBB pattern) or >160 ms (LBBB pattern) favors VT (Akhtar 1988), with broad overlap; fascicular VT can be <120 ms.
4. **Precordial concordance:** >90% specific but <20% sensitive; positive concordance points to posterobasal LV (exception: left posterior/lateral antidromic AVRT), and negative concordance to anteroapical LV.
5. **QRS axis:** Northwest axis (−90° to −180°), left-axis deviation with RBBB, or right-axis deviation with LBBB favor VT.
6. **Ventricular activation velocity:** RWPT ≥50 ms in lead II, RS interval ≥100 ms in precordials, or Vi/Vt ≤1 favor VT; r wave <30 ms in V1/V2 favors SWCT.
7. **Baseline ECG comparison:** QRS axis shift ≥40° from baseline predicts VT (Griffith 1991: 83% VT vs 36% SWCT); identical initial activation vector occurred in 44% of aberrant SVT beats vs 4% of PVCs (Sandler and Marriott 1965).

![](/raw/assets/WCT-JAMA-2020.pdf-2-0.png)

### Overview of Published ECG Algorithms

Structured ECG algorithms operationalize activation velocity, axis, concordance, AV dissociation, and baseline comparison. Even in expert hands, ~1 in 10 WCTs defies reliable ECG differentiation ([[sources/wct-bmj-2021|BMJ 2021 WCT]], rating: medium).

| Algorithm | Year | Design | Key Criteria | Leads | Complexity |
| --- | --- | --- | --- | --- | --- |
| Brugada | 1991 | Multistep | • RS absent in precordials<br>• RS >100 ms<br>• AV dissociation<br>• V1/V6 morphology | All 12 | High |
| Griffith (default) | 1994 | VT-as-default | • SWCT only if typical LBBB or RBBB criteria met<br>• All others classified as VT | V1, V6 | Low |
| Lau (Bayesian) | 2000 | Multiplicative LR | • Pretest LR=4 multiplied by serial criterion LRs<br>• Final LR >=1 favors VT | All 12 | Very high |
| Vereckei (aVR) | 2008 | Multistep | • Initial R in aVR<br>• Initial r/q >40 ms<br>• Notching on initial downstroke<br>• Vi/Vt <=1 | aVR only | High |
| Pava (RWPT) | 2010 | Single criterion | RWPT in lead II >=50 ms | Lead II | Very low |
| Jastrzebski (VT score) | 2016 | Point-based | • 5 criteria (RBBB pattern only)<br>• PPV 100% for score >=4 | Multiple | Moderate |
| Pachon | 2019 | Point-based | • 7 criteria (4 baseline comparisons)<br>• PPV 100% VT (>=2) and 98% SWCT (-1) | All 12 | Moderate |
| Chen (LLA) | 2019 | Multistep | • Monophasic R in aVR<br>• Negative I, II, and III simultaneously<br>• Opposing QRS in limb leads (OQL) | Limb leads | Low (no measurement) |
| Basel | 2022 | Multistep (>=2/3) | • Clinical high-risk feature<br>• Lead II TFP >40 ms<br>• Lead aVR TFP >40 ms | II + aVR | Very low |

### Likelihood Ratios and Derivation Performance

Individual ECG features carry wide diagnostic weight in Bayesian estimation (adapted from Lau et al. in [[sources/wct-bmj-2021|BMJ 2021 WCT]], rating: medium):

| Feature | Likelihood Ratio for VT |
| --- | --- |
| QRS width >160 ms | 22.9 |
| Intrinsicoid deflection in V6 >80 ms | 19.3 |
| Northwest axis | 7.9 |
| Left-axis deviation with RBBB-like pattern | 8.2 |
| Right-axis deviation with LBBB-like pattern | 3.9 |
| RBBB-like V1: taller left peak | 50 |
| RBBB-like V1: biphasic Rs or qR | 4.0 |
| LBBB-like V1/V2: r >=40 ms | 50 |
| LBBB-like V1/V2: notched S downstroke | 50 |
| LBBB-like V1/V2: S nadir >60 ms | 50 |
| V6 monophasic QS or biphasic rS | 50 |

Original derivation performance is not consistently reproduced externally ([[sources/wct-bmj-2021|BMJ 2021 WCT]]):

| Algorithm | Sensitivity (%) | Specificity (%) | Accuracy (%) |
| --- | --- | --- | --- |
| Kindwall | 100 | 88.9 | 97.4 |
| Brugada | 98.7 | 96.5 | 98.0 |
| Vereckei (2007) | 95.7 | 72.4 | 90.3 |
| Vereckei aVR (2008) | 96.5 | 75.0 | 91.5 |
| Pava RWPT | 93.2 | 99.3 | Not reported |
| Chen limb lead | 87.2 | 90.8 | 88.1 |

### Brugada 4-Step Algorithm (1991)

Derived in 554 broad complex tachycardias (derivation sensitivity 98.7%, specificity 96.5%; [[sources/vt-brugada-circ-1991|Brugada 1991]], rating: very high), this sequential algorithm diagnoses VT at the first positive step:

1. Absence of an RS complex in all precordial leads indicates VT.
2. RS interval >100 ms in any precordial lead indicates VT.
3. AV dissociation present indicates VT.
4. Morphological VT criteria in both V1 and V6 indicate VT; otherwise classify as SVT with aberrancy.

![](/raw/assets/SVT-VT-Europace-2011.pdf-3-0.png)

In external evaluation (Grimm et al., 240 BCTs), sensitivity exceeded 90% with specificity ~70% for RBBB and 87% for LBBB, with no gain from combining Wellens and Brugada criteria. In a later validation, real-world specificity fell to 59.5% overall and 48.1% in RBBB patterns vs 75.9% in LBBB (Steps 1–3 retained 98%, 94%, and 94% specificity; Step 4 failed largely because SVT with RBBB plus LAFB was misclassified as VT) ([[sources/vt-chen-hrs-2019|Chen 2019 LLA]], rating: high).

### Vereckei aVR Algorithm (2007/2008)

The 2007 12-lead version evaluates three steps: (1) AV dissociation, (2) initial R wave in aVR, and (3) Vi/Vt ≤1. The 2008 aVR-only simplification achieved identical accuracy in 313 patients using four steps in lead aVR: (1) initial R wave, (2) initial r or q >40 ms, (3) notching on the initial downstroke, and (4) Vi/Vt ≤1 ([[sources/vt-vereckei-ehj-2007|Vereckei 2007]], rating: high).

![](/raw/assets/SVT-VT-Europace-2011.pdf-4-0.png)

Accuracy reached 90.3% vs Brugada 84.8% (P=0.006; Step 4 Vi/Vt 82.2% vs Brugada morphology 68%). Measurement reproducibility is constrained by near-isoelectric aVR (15/528 tracings) and borderline 40 ms q waves (32/528 tracings), producing κ=0.90 vs κ=0.98 for the Chen Limb Lead Algorithm ([[sources/vt-chen-hrs-2019|Chen 2019 LLA]]).

### Chen Limb Lead Algorithm (2019)

The Limb Lead Algorithm (LLA) uses only frontal-plane leads with zero caliper measurements; any one criterion diagnoses VT. In 528 EP-confirmed WCTs, LLA achieved sensitivity 87.2%, specificity 90.8% (highest vs Brugada 59.5% and Vereckei 76.3%), PPV 96.7%, and κ=0.98 ([[sources/vt-chen-hrs-2019|Chen 2019 LLA]], rating: high):

1. **Monophasic R wave in aVR** (extreme superior VT axis).
2. **Predominantly negative QRS in leads I, II, and III simultaneously** (northwest axis).
3. **Opposing QRS in limb leads (OQL):** Concordant monophasic QRS in all inferior leads (II, III, aVF) and concordant opposite-polarity monophasic QRS in ≥2 of I, aVL, and aVR (vertical muscle-to-muscle VT spread vs horizontal His-Purkinje SVT spread).

LLA applies readily to limb-lead telemetry and Holter strips, but misses conduction-system VTs (fascicular, para-Hisian, papillary muscle) and non-extreme-axis VTs.

### Basel Algorithm (2022)

The Basel algorithm integrates one clinical variable with two single-lead timing criteria; VT is diagnosed when ≥2 of 3 criteria are present (0–1 favors SVT) ([[sources/svt-vt-basel-jaccep-2022|Basel 2022]], rating: high):

1. **Clinical high-risk feature:** Prior myocardial infarction, CHF with LVEF ≤35%, or implanted ICD/CRT-D.
2. **Lead II time to first peak (TFP) >40 ms** (QRS onset to first polarity change).
3. **Lead aVR TFP >40 ms.**

![](/raw/assets/SVT-VT-JACCEP-2022.pdf-2-0.png)

In validation (n=203; 151 VT, 52 SVT), sensitivity was 93.3% and specificity was 90.4%. In clinician testing (8 physicians, 50 ECGs), Basel exceeded Vereckei (81% vs 72%, P=0.002) and Chen (72%, P=0.03) in accuracy and reduced time to diagnosis to 38 s vs 106 s for Brugada (P=0.002) and 48 s for Vereckei (P=0.02), with the largest speed gains among fellows and residents.

### Pava, Lau, Jastrzebski, and Pachon Algorithms

- **Pava RWPT (2010):** Lead II R-wave peak time ≥50 ms indicates VT; fast and simple with high derivation specificity, but limited sensitivity alone.
- **Lau Bayesian (2000):** Multiplies pretest odds (LR=4) serially by criterion likelihood ratios (final LR ≥1 favors VT; e.g., V6 QS LR=50), avoiding early truncation at the cost of bedside calculation and assumed independence ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]).
- **Jastrzebski VT Score (2016):** Five-criterion point score restricted to RBBB-pattern WCT; score ≥4 yields 100% PPV while lower scores remain indeterminate.
- **Pachon (2019):** Seven-criterion score yielding 100% PPV for VT (score ≥2) and 98% for SWCT (score −1), including four high-specificity baseline-ECG rules: sudden QRS normalization in baseline AF (sensitivity 11%, specificity 100% VT), narrower QRS during WCT than baseline (sensitivity 10%, specificity 99% VT), discordant BBB vs preexisting BBB (sensitivity 15%, specificity 99% VT), and identical WCT-to-baseline QRS (sensitivity 37%, specificity 99% SWCT) ([[sources/wct-baseline-jecg-2021|JECG 2021 Baseline Comparison]], rating: low).

### Classical Morphological Criteria (1965–1997)

Core historical criteria remain embedded inside modern multistep algorithms ([[sources/svt-vt-europace-2011|Europace 2011 BCT Review]], rating: high):

- **Sandler and Marriott (1965) and Rabbit Ears (1971):** Monophasic or biphasic V1 occurred in 92% of RBBB-like ventricular ectopic beats vs triphasic (rsR'/rSR') favoring SVT; taller left peak ("bad rabbit") favors VT, whereas taller right peak ("good rabbit") favors RBBB aberrancy. Baseline initial vector matched in 44% of aberrant SVT beats vs 4% of PVCs.
- **Precordial concordance (Marriott):** Positive concordance favors VT (exception: left posterior/lateral antidromic AVRT); negative concordance is nearly always VT (one case report described pectus excavatum with LBBB SVT).
- **Swanick (1972) and Wellens (1978):** RBBB-like VT is favored by S in V4 deeper than V1, V1 r ≥30 ms, negative lead I, or QR/QS in V5–V6 (89% of post-MI VT; absent in idiopathic VT per Coumel 1984).
- **Griffith (1991) and Alberca (1997):** Griffith's 4 independent predictors (prior MI, negative aVF, monophasic/biphasic V1 in RBBB, axis shift ≥40° from baseline) achieved 93–95% accuracy but only 50% sensitivity in fascicular/normal-heart VT. Among 12 criteria, Alberca identified only 5 with >90% specificity: Rsr'/Rr' in V1 with RBBB (98%), QS/QR/R in V6 with RBBB (98%), any Q in V6 with LBBB (92%), full precordial concordance (100%), and absent precordial RS (91%).

![](/raw/assets/SVT-VT-Europace-2011.pdf-2-0.png)

### Automated Paired-ECG Models

Three Mayo Clinic and Washington University logistic regression models compare paired WCT and baseline ECGs using computerized ECG interpretation software ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]; [[sources/wct-baseline-jecg-2021|JECG 2021 Baseline Comparison]]):

| Method | Year | Key Variables | AUC |
| --- | --- | --- | --- |
| WCT Formula | 2019 | Frontal and horizontal percent amplitude change (PAC) | 0.97 |
| VT Prediction Model | 2020 | • QRS duration change<br>• QRS axis change<br>• T-wave axis change | 0.90 |
| WCT Formula II | 2020 | Frontal and horizontal percent time-voltage area change (PTVAC) | 0.96 |

In derivation, VT frontal PTVAC was 226.5% vs SWCT 53.6% (P<0.001), and T-wave axis shift was 92° vs 41° (P<0.001). Because all three models require a paired baseline ECG, acute emergency applicability is constrained, and real-time deep-learning classifiers remain investigational.

### Special Diagnostic Challenges and Pitfalls

Criteria are unreliable with Class I/III antiarrhythmics, severe electrolyte disturbances, congenital heart disease, prior cardiac surgery or ablation, and immediately post-arrest ([[sources/wct-bmj-2021|BMJ 2021 WCT]]).

- **Class Ic antiarrhythmics (flecainide, propafenone):** Use-dependent myocardial conduction slowing causes bizarre BBB patterns (QRS 180–240 ms, extreme axes) indistinguishable from true Class Ic proarrhythmic monomorphic VT ([[sources/svt-vt-europace-2011|Europace 2011 BCT Review]], rating: high).
- **Class III agents (dofetilide):** Disproportionate Purkinje refractoriness yields sequential bilateral BBB and multimorphology BCTs with long cycle lengths mimicking multiple monomorphic VTs ([[sources/svt-vt-europace-2011|Europace 2011 BCT Review]]).
- **Bundle branch reentry tachycardia (BBRT):** Typical BBB morphology (usually LBBB) matching sinus rhythm defeats morphological VT rules; the clue is a rapid intrinsicoid deflection in right precordial leads from conduction-system entry ([[sources/svt-vt-europace-2011|Europace 2011 BCT Review]]).
- **Fascicular VT:** Fast Purkinje exit (QRS 100–140 ms, median RS 62 ms, Vi/Vt >1, mean QRS 127.5 ms vs 144 ms in RBBB plus LAFB) breaks standard algorithms; AV dissociation occurs in ~70% when sought. The Michowitz 2017 4-criterion model separates left posterior fascicular VT (LPF-VT) from RBBB plus LAFB aberrancy (sensitivity 82.1%, specificity 78.3%; ≥3 of 4 indicates high probability LPF-VT): (1) atypical V1 with R' not taller than R (OR 5.1; 54% of LPF-VT still show typical V1); (2) positive aVR R>S or R>Q (OR 19.2); (3) V6 R/S ≤1 (OR 6.7; <0.15 exclusive to LPF-VT); and (4) QRS ≤140 ms (OR 7.7; <120 ms and axis <−100° exclusive to LPF-VT) ([[sources/lpfvt-svt-circep-2017|Michowitz 2017 LPF-VT]], rating: high). See [[concepts/Fascicular-Ventricular-Tachycardia|Fascicular VT]].
- **Pre-excited SVT (antidromic AVRT, Mahaim, pre-excited AF):** Muscle-to-muscle activation via an accessory pathway mimics VT on every morphological algorithm; inspect the resting ECG for delta waves and check regularity (pre-excited AF rates can exceed 300 bpm with VF risk).
- **ECG artifact:** Misdiagnosed as VT by 94% of internists, 58% of cardiologists, and 38% of electrophysiologists in simulation (Knight et al., cited in [[sources/svt-vt-europace-2011|Europace 2011 BCT Review]]).

### Acute Management

In hemodynamically stable WCT of uncertain etiology, the PROCAMIO randomized trial showed that IV procainamide achieved higher 40-minute termination and fewer major cardiac adverse events than IV amiodarone, downgrading IV amiodarone from Class I (2003) to Class IIb/B in [[sources/svt-esc-2019|ESC 2019 SVT]] (very high).

| Intervention | ESC 2019 Class/LOE | Clinical Notes |
| --- | --- | --- |
| DC cardioversion | I/B | • Always appropriate in stable WCT<br>• Mandatory if hemodynamically unstable |
| Vagal maneuvers | I/C | Safe initial bedside test in stable regular WCT |
| IV procainamide | IIa/B | • Preferred drug when diagnosis is uncertain<br>• Prolongs myocardial, AP, and retrograde AVN refractoriness |
| IV adenosine | IIa/C | • Only if regular, monomorphic, and no resting pre-excitation<br>• Keep defibrillator ready (risk of AF to VF in antidromic AVRT) |
| IV amiodarone | IIb/B | • Downgraded after PROCAMIO<br>• Widely used where IV procainamide is unavailable |
| IV verapamil (unknown WCT) | III/B (Contraindicated) | • Risks hemodynamic collapse in VT<br>• Risks VF in pre-excited AF |

In pre-excited SVT (antidromic AVRT, Mahaim, pre-excited AF), IV verapamil, diltiazem, digoxin, amiodarone, and beta-blockers are Class III/Harm because blocking the AV node accelerates accessory-pathway conduction and precipitates VF ([[sources/svt-aha-2015|ACC/AHA/HRS 2015 SVT]], very high). IV procainamide or DC cardioversion are the safe choices.

## Other Subtopics & Evidences

- **Universal algorithm blind spots:** Pre-excitation, fascicular VT, BBRT, and Class Ic/III antiarrhythmic toxicity bypass the depolarization-velocity assumptions behind Brugada, Vereckei, Chen, Pava, and Basel algorithms, making baseline sinus ECGs and clinical history indispensable.
- **Combining criteria with clinical context:** When diagnostic uncertainty persists and typical BBB morphology is absent, diagnosing and treating as VT by default protects against iatrogenic collapse (Griffith 1994; [[sources/svt-aha-2015|ACC/AHA/HRS 2015 SVT]]; [[sources/svt-esc-2019|ESC 2019 SVT]]).

## Knowledge Gaps

- **Procainamide availability gap:** PROCAMIO established superiority over amiodarone and ESC 2019 downgraded amiodarone to IIb/B, yet IV procainamide remains unavailable in many countries, keeping amiodarone in routine acute use ([[sources/svt-esc-2019|ESC 2019 SVT]]).
- **EP-laboratory referral bias:** Nearly all published algorithms derive from tertiary EP cohorts (~74–75% VT prevalence) with only one real-world validation study, leaving unselected acute emergency performance poorly defined ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]).
- **Basel speed versus clinical outcomes:** Whether Basel's 38 s vs 106 s diagnostic speed improves time to treatment or patient outcomes has not been tested in an RCT or prospective registry, and its clinical criterion conflates LVEF ≤35% with ICD presence ([[sources/svt-vt-basel-jaccep-2022|Basel 2022]]).
- **Automated real-time classification:** Paired-ECG regression models achieve AUC 0.90–0.97 offline, but no validated real-time ECG-machine algorithm exists for acute care without a baseline tracing ([[sources/wct-kashou-jaha-2020|Kashou JAHA 2020]]).
- **Irreducible diagnostic uncertainty:** Approximately 1 in 10 WCTs remains indeterminate even to experienced electrophysiologists ([[sources/wct-bmj-2021|BMJ 2021 WCT]]).

## Related Topics & Sources

### Related Topics

- [[concepts/Fascicular-Ventricular-Tachycardia|Fascicular Ventricular Tachycardia]]: fast-Purkinje exception where standard WCT algorithms fail; Michowitz 4-criterion model.
- [[concepts/AVRT-Accessory-Pathway|AVRT and Accessory Pathways]]: antidromic AVRT, Mahaim tachycardia, and pre-excited AF management.
- [[concepts/SVT-Management|SVT Management]]: acute and long-term supraventricular tachycardia workflows.
- [[concepts/ECG-Conduction-Disturbances|ECG Conduction Disturbances]]: baseline RBBB and LBBB morphologies driving aberrant SVT and Brugada Step 4 false positives.
- [[concepts/Cardiac-Action-Potential|Cardiac Action Potential]]: physiological basis of time-to-peak asymmetry.
- [[concepts/Electrical-Storm|Electrical Storm]]: WCT differentiation during acute arrhythmic storm.
- [[entities/Brugada-Syndrome|Brugada Syndrome]]: channelopathy distinct from the Brugada 1991 WCT algorithm.

### Sources

- [[sources/svt-vt-europace-2011|Diagnostic criteria of broad QRS complex tachycardia: decades of evolution (Europace 2011)]] (high)
- [[sources/vt-brugada-circ-1991|A New Approach to the Differential Diagnosis of a Regular Tachycardia With a Wide QRS Complex (Circulation 1991)]] (very high)
- [[sources/vt-vereckei-ehj-2007|Application of a new algorithm in the differential diagnosis of wide QRS complex tachycardia (EHJ 2007)]] (high)
- [[sources/lpfvt-svt-circep-2017|Differentiating Posterior Fascicular VT From RBBB and LAH Aberrancy (Circ Arrhythm Electrophysiol 2017)]] (high)
- [[sources/vt-chen-hrs-2019|Simple ECG Criteria for Rapid Identification of WCT: the new Limb Lead Algorithm (Heart Rhythm 2019)]] (high)
- [[sources/svt-vt-basel-jaccep-2022|Simplified Integrated Clinical and ECG Algorithm for WCT — The Basel Algorithm (JACC EP 2022)]] (high)
- [[sources/svt-aha-2015|2015 ACC/AHA/HRS Guideline for the Management of Adult Patients With SVT]] (very high)
- [[sources/svt-esc-2019|2019 ESC Guidelines for the Management of Patients with SVT]] (very high)
- [[sources/wct-kashou-jaha-2020|Wide Complex Tachycardia Differentiation: A Reappraisal of the State-of-the-Art (JAHA 2020)]] (medium)
- [[sources/wct-baseline-jecg-2021|Conceptual and Literature Basis for WCT and Baseline ECG Comparison (J Electrocardiol 2021)]] (low)
- [[sources/wct-bmj-2021|Wide complex tachycardia: differentiating VT from SVT (BMJ 2021)]] (medium)
