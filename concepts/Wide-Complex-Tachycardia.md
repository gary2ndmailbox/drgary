---
dg-publish: true
title: "Wide Complex Tachycardia"
tags: [wide-complex-tachycardia, ventricular-tachycardia, supraventricular-tachycardia, electrocardiography, ECG-algorithm]
last_updated: 2026-12-13
aliases: ["WCT", "Broad Complex Tachycardia"]
summary: "Regular tachycardia with QRS >=120 ms (VT in 50-80% depending on clinical setting); covers physiology, bedside and ECG principles, diagnostic pitfalls (fascicular VT, pre-excitation, BBRT, drugs), and acute ESC/AHA management."
---

# Wide Complex Tachycardia (WCT)

**Contents.** [Definition](#definition) · [Epidemiology and Etiology](#epidemiology-and-etiology) · [Physiological Basis of Differentiation](#physiological-basis-of-differentiation) · [Clinical Assessment and Hallmark ECG Principles](#clinical-assessment-and-hallmark-ecg-principles) · [ECG Algorithms Overview](#ecg-algorithms-overview) · [Special Diagnostic Challenges](#special-diagnostic-challenges) · [Acute Management](#acute-management) · [Contradictions / Open Questions](#contradictions--open-questions) · [Connections](#connections) · [Sources](#sources)

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/WCT-ECG-Algorithms]] | Step-by-step criteria, likelihood ratios, derivation vs real-world performance, and limitations across Brugada, Vereckei, Pava, Lau, Jastrzebski, Chen LLA, Pachón, Basel, classical, and automated algorithms |
| [[concepts/Fascicular-Ventricular-Tachycardia]] | Left posterior/anterior/upper-septal fascicular VT, where fast Purkinje exit defeats standard WCT algorithms |
| [[concepts/AVRT-Accessory-Pathway]] | Antidromic AVRT, Mahaim tachycardia, and pre-excited AF |
| [[concepts/SVT-Management]] | Acute and long-term management of supraventricular tachycardias |
| [[concepts/ECG-Conduction-Disturbances]] | Typical RBBB and LBBB morphologies underlying aberrant SVT |

## Definition
Wide QRS complex tachycardia (WCT) is a regular tachycardia with QRS duration ≥120 ms. It is a diagnostic emergency: ventricular tachycardia (VT) accounts for **50–80% of cases** (~80% in tertiary EP referral series and structural heart disease; 50–70% in unselected emergency department cohorts), with the remainder caused by SVT with aberrant conduction, pre-excited SVT, ventricular-paced rhythms, and drug- or electrolyte-induced QRS widening. Treating VT as SVT (verapamil/diltiazem in VT, or AV-nodal blockers/adenosine in pre-excited AF or antidromic AVRT) risks hemodynamic collapse or VF. ([[sources/wct-kashou-jaha-2020]], rating: medium; [[sources/svt-esc-2019]], rating: very high)

## Key Concepts

### Epidemiology and Etiology
- **Referral bias in published metrics:** published algorithm sensitivity and specificity mostly reflect tertiary EP referral populations (VT prevalence ~74–75%), systematically overestimating real-world community predictive performance. ([[sources/wct-kashou-jaha-2020]], rating: medium)
- **Differential diagnosis:**
  - **VT (50–80%):** scar-based reentry (most common in structural heart disease), automaticity, or triggered activity.
  - **SVT with aberrant conduction (~15–20%):** preexisting or rate-related bundle branch block with rapid initial His-Purkinje activation.
  - **Pre-excited SVT (<5%):** antidromic AVRT or Mahaim tachycardia activating myocardium muscle-to-muscle via an accessory pathway.
  - **Ventricular-paced rhythms** and **metabolic/drug widening** (hyperkalemia, Class I sodium-channel toxicity).

### Physiological Basis of Differentiation
- **Time-to-peak asymmetry:** in VT, initial ventricular activation spreads slowly muscle-to-muscle, prolonging the initial QRS deflection (**delayed time to first peak** in leads II and aVR), while terminal activation accelerates once the His-Purkinje network is engaged. In SVT with BBB, initial activation uses the His-Purkinje system (**short time to first peak <40 ms**), with delayed terminal activation in the blocked bundle's territory.
- **Electrical constraint vs electrical freedom:** supraventricular WCT (SWCT) is constrained by the His-Purkinje system to morphologies near the baseline ECG, whereas VT propagates freely and usually alters both depolarization and repolarization markedly compared with baseline. Key exceptions that mimic baseline morphology are **fascicular VT** and **bundle branch reentry VT**. ([[sources/wct-baseline-jecg-2021]], rating: low)

### Clinical Assessment and Hallmark ECG Principles
- **Hemodynamic stability does not distinguish VT from SVT:** VT can be hemodynamically stable and SVT can cause shock. Physical examination signs of AV dissociation (intermittent cannon A waves vs regular AVNRT frog sign) are unreliable at the bedside.
- **AV dissociation and VA conduction:** retrograde 1:1, 2:1, or Wenckebach VA conduction occurs in up to **50% of all VTs**, and visible dissociated P waves appear on the 12-lead ECG in only **~20–22% of VTs** ([[sources/wct-kashou-jaha-2020]]; [[sources/wct-bmj-2021]], rating: medium). IV adenosine can unmask AV dissociation by blocking retrograde VA conduction. **Lewis lead** placement (RA electrode at right 2nd ICS parasternal, LA at right 4th ICS, 1 mV = 20 mm) and echocardiography (M-mode/Doppler) aid detection.
- **Seven hallmark ECG building blocks** ([[sources/wct-kashou-jaha-2020]]; [[sources/wct-baseline-jecg-2021]]):
  1. **AV dissociation:** near-100% specific for VT when unequivocally present, but only ~20–22% sensitive.
  2. **Morphological criteria (V1–V2, V6):** configuration incompatible with typical RBBB or LBBB favors VT (except fascicular VT and BBRT).
  3. **QRS duration:** >140 ms (RBBB pattern) or >160 ms (LBBB pattern) favors VT (Akhtar 1988), with broad overlap; fascicular VT can be <120 ms.
  4. **Precordial concordance:** >90% specific but <20% sensitive; positive concordance points to posterobasal LV (exception: left posterior/lateral antidromic AVRT) and negative concordance to anteroapical LV.
  5. **QRS axis:** northwest axis (−90° to −180°), LAD + RBBB, or RAD + LBBB favor VT.
  6. **Ventricular activation velocity:** RWPT ≥50 ms in lead II, RS interval ≥100 ms in precordials, or Vi/Vt ≤1 favor VT; r-wave <30 ms in V1/V2 favors SWCT.
  7. **Baseline ECG comparison:** QRS axis shift ≥40° from baseline predicts VT (Griffith 1991: 83% VT vs 36% SWCT); identical initial activation vector occurred in 44% of aberrant SVT beats vs 4% of PVCs (Sandler & Marriott 1965).

![](/raw/assets/WCT-JAMA-2020.pdf-2-0.png)

### ECG Algorithms Overview
Full detail: [[concepts/WCT-ECG-Algorithms]].

Nine structured ECG tools span multistep precordial rules (**Brugada 1991**), single-lead activation velocity (**Vereckei aVR 2008**, **Pava RWPT 2010**), frontal-plane non-measurement rules (**Chen LLA 2019**: highest real-world specificity 90.8%, κ 0.98), baseline-comparison scores (**Pachón 2019**), Bayesian likelihood-ratio multiplication (**Lau 2000**), RBBB-specific scoring (**Jastrzebski 2016**), and rapid clinical-plus-ECG triage (**Basel 2022**: ≥2 of 3 of clinical high-risk, lead II TFP >40 ms, aVR TFP >40 ms; 38 s vs 106 s for Brugada). Even in expert hands, **~1 in 10 WCTs** defies reliable ECG differentiation, and automated paired-ECG regression models (AUC 0.90–0.97) require a baseline ECG unavailable in many acute presentations. ([[sources/svt-vt-basel-jaccep-2022]], rating: high; [[sources/vt-chen-hrs-2019]], rating: high; [[sources/wct-bmj-2021]], rating: medium)

### Special Diagnostic Challenges
- **Class Ic antiarrhythmics (flecainide, propafenone):** use-dependent myocardial conduction slowing produces bizarre BBB patterns (QRS 180–240 ms, extreme axes) indistinguishable on surface ECG from true Class Ic proarrhythmic monomorphic VT. ([[sources/svt-vt-europace-2011]], rating: high)
- **Class III drugs (dofetilide):** disproportionate Purkinje refractoriness yields sequential bilateral BBB and multimorphology BCTs with long cycle lengths mimicking multiple monomorphic VTs. ([[sources/svt-vt-europace-2011]])
- **Bundle branch reentry tachycardia (BBRT):** typical BBB morphology (usually LBBB) matching sinus rhythm defeats all morphological VT rules; the clue is a **rapid intrinsicoid deflection in right precordial leads** from conduction-system entry. ([[sources/svt-vt-europace-2011]])
- **Fascicular VT:** fast Purkinje exit (QRS 100–140 ms, median RS 62 ms, Vi/Vt >1, mean QRS 127.5 ms vs 144 ms in RBBB+LAHB) breaks all standard algorithms; AV dissociation is present in ~70% when sought. The **Michowitz 2017 4-criterion model** separates LPF-VT from RBBB+LAHB aberrancy (Sn 82.1%, Sp 78.3%; ≥3 of 4 = high probability LPF-VT): (1) atypical V1 with R′ not taller than R (OR 5.1; 54% of LPF-VT still have typical V1); (2) positive aVR R>S or R>Q (OR 19.2); (3) V6 R/S ≤1 (OR 6.7; <0.15 exclusive to LPF-VT); (4) QRS ≤140 ms (OR 7.7; <120 ms and axis <−100° exclusive to LPF-VT). See [[concepts/Fascicular-Ventricular-Tachycardia]]. ([[sources/lpfvt-svt-circep-2017]], rating: high)
- **Pre-excited SVT (antidromic AVRT, Mahaim, pre-excited AF):** entirely muscle-to-muscle activation via an accessory pathway mimics VT on every morphological algorithm; check resting ECG delta waves and irregularity (pre-excited AF rates can exceed 300 bpm with VF risk).
- **ECG artifact:** misdiagnosed as VT by 94% of internists, 58% of cardiologists, and 38% of electrophysiologists in simulation (Knight et al.). ([[sources/svt-vt-europace-2011]])
- **Default diagnosis principle:** combining any morphological criterion + AV dissociation (clinical, ECG, or echo) + structural heart disease yields >95% PPV for VT. When uncertainty persists and typical BBB morphology is absent, **diagnose and treat as VT by default** (Griffith 1994; ESC 2019; ACC/AHA/HRS 2015). ([[sources/svt-vt-europace-2011]]; [[sources/svt-aha-2015]], rating: very high)

### Acute Management
**Hemodynamically stable WCT (ESC 2019; [[sources/svt-esc-2019]], rating: very high):**
- **PROCAMIO trial:** first RCT comparing IV procainamide vs IV amiodarone in stable WCT; procainamide achieved higher 40-minute termination and fewer major cardiac adverse events, downgrading IV amiodarone from Class I (2003) to **IIb/B**.

| Intervention | ESC 2019 Class/LOE | Clinical notes |
|---|---|---|
| DC cardioversion | **I/B** | Always appropriate; mandatory if unstable |
| Vagal maneuvers | **I/C** | Safe initial bedside test in stable regular WCT |
| IV procainamide | **IIa/B** | Preferred drug when diagnosis uncertain; prolongs myocardial, AP, and retrograde AVN refractoriness |
| IV adenosine | **IIa/C** | Only if regular, monomorphic, and no resting pre-excitation (risk of AF → VF in antidromic AVRT) |
| IV amiodarone | **IIb/B** | Downgraded after PROCAMIO; widely used where procainamide is unavailable |
| IV verapamil (unknown-etiology WCT) | **III/B (Contraindicated)** | Risks hemodynamic collapse in VT and VF in pre-excited AF |

**Pre-excited SVT (antidromic AVRT, Mahaim, pre-excited AF; [[sources/svt-aha-2015]], rating: very high):**
- **IV verapamil, diltiazem, digoxin, amiodarone, and beta-blockers in pre-excited AF are Class III/Harm** because blocking the AV node accelerates accessory-pathway conduction and precipitates VF.
- **IV procainamide or DC cardioversion** are the safe choices; if adenosine is used diagnostically in stable regular monomorphic WCT, keep a defibrillator immediately ready in case antidromic AVRT converts to pre-excited AF.

## Contradictions / Open Questions
- **Procainamide availability gap:** PROCAMIO established superiority over amiodarone and ESC 2019 downgraded amiodarone to IIb/B, yet IV procainamide is unavailable in many countries, keeping amiodarone in routine acute use. ([[sources/svt-esc-2019]], rating: very high)
- **All standard algorithms fail in pre-excitation, fascicular VT, BBRT, and Class I/III toxicity**, keeping clinical history and baseline sinus ECG indispensable. ([[sources/wct-bmj-2021]], rating: medium)
- Algorithm-specific validation gaps (EP-lab referral bias, Basel outcome translation, and automated real-time ECG integration) are detailed in [[concepts/WCT-ECG-Algorithms]].

## Connections
- Detailed algorithms: [[concepts/WCT-ECG-Algorithms]]
- Related to [[concepts/ECG-Conduction-Disturbances]] — BBB patterns mimicking VT
- Related to [[concepts/Cardiac-Action-Potential]] — physiological basis of time-to-peak asymmetry
- Related to [[concepts/Fascicular-Ventricular-Tachycardia]] — fast-Purkinje exception where standard algorithms fail
- Related to [[concepts/AVRT-Accessory-Pathway]] — antidromic AVRT and pre-excited AF management
- Related to [[concepts/SVT-Management]] — integration within acute SVT workflows
- Related to [[concepts/Electrical-Storm]] — WCT differentiation during acute storm
- Related to [[entities/Brugada-Syndrome]] — distinct from the Brugada 1991 WCT algorithm

## Sources
- [[sources/svt-vt-europace-2011]]
- [[sources/lpfvt-svt-circep-2017]]
- [[sources/vt-chen-hrs-2019]]
- [[sources/svt-vt-basel-jaccep-2022]]
- [[sources/svt-aha-2015]]
- [[sources/svt-esc-2019]]
- [[sources/wct-kashou-jaha-2020]]
- [[sources/wct-baseline-jecg-2021]]
- [[sources/wct-bmj-2021]]
