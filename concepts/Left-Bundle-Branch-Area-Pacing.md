---
dg-publish: true
title: "Left Bundle Branch Area Pacing"
tags: [conduction-system-pacing, left-bundle-area-pacing, cardiac-pacing, cardiac-resynchronization-therapy]
last_updated: 2026-12-26
aliases: ["LBBAP", "LBBP", "Left Bundle Branch Pacing"]
summary: "Sub-hub for transseptal left bundle branch area pacing (LBBP, LFP, LVSP): ESC/EHRA 2025 and HRS 2023 guidance, MELOS capture taxonomy, electrophysiology, LVSP vs LBBP activation mapping, anodal/bipolar transitions, and links to capture, implant, and outcome spokes."
---

# Left Bundle Branch Area Pacing

## Introduction

Left bundle branch area pacing (LBBAP) captures the subendocardial left side of the interventricular septum, encompassing left bundle branch pacing (LBBP), left fascicular pacing (LFP), and left ventricular septal pacing (LVSP). Developed to bypass proximal conduction block where His bundle pacing (HBP) fails, it delivers low, stable thresholds and broad resynchronization. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/melos-lbbap-ehj-2022|MELOS 2022]])

- **Core technical spokes:** [[concepts/LBBAP-Capture-Criteria]] · [[concepts/LBBAP-Implantation-Technique]] · [[concepts/LBBAP-Outcomes]]
- **Comparative & hybrid pacing:** [[concepts/CSP-vs-Biventricular-Pacing]] · [[concepts/LOT-CRT]]

## Summary of Guidelines and Expert Consensus

LBBAP progressed from ungraded emerging therapy in 2021 to a preferred CSP modality across key 2023 to 2025 documents. The source XML for [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]] omits graphical strength-of-evidence icons, so verbatim advice headers are listed below without reconstructing icons or ACC/AHA COR/LOE labels.

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Overall guideline status | Formal physiological pacing option for bradycardia and select HF indications | ESC 2021 deferred formal grading pending RCTs; HRS 2023 and ESC/EHRA 2025 incorporate LBBAP under CSP | ESC 2021: no formal grade<br>HRS 2023: COR 2a/2b CSP<br>ESC/EHRA 2025: verbatim headers below |
| LBBAP vs HBP selection | LBBAP preferred over HBP for scheduled AVNA, significant aortic valve disease (future TAVI/SAVR), and infra-nodal AV block; HBP preferred for tricuspid valve sparing | ESC/EHRA 2025 Table 2 lists infra-nodal AVB under HBP-preferred, contradicting its text and verbatim Advice box favoring LBBAP; LBBAP usually needs no backup lead | ESC/EHRA 2025: Advice TO DO (modality selection); May be appropriate TO DO (AVNA preference) |
| AV block & PICM prevention | Implant CSP (including LBBAP) in LVEF >40% or ≤40% with frequent (>20 to 40%) anticipated VP; avoid RVP in LVEF <40% with >20% VP | HRS 2023 allows LBBAP 2b even for infrequent VP in normal LVEF; ESC/EHRA 2025 adds minimized VP if <20% | HRS 2023: 2b B-NR (normal LVEF) / 2a B-NR (LVEF 36 to 50%)<br>ESC/EHRA 2025: May be appropriate TO DO; RVP Advice NOT TO DO |
| Rescue CRT & HFrEF CRT | Rescue after failed CS lead; alternative to BiVP in LVEF ≤35%, LBBB (QRS ≥130 to 150 ms) or BiV non-responders | HRS 2023 keeps BiV-CRT at 1 A and CSP at 2a/2b C-LD; ESC/EHRA 2025 flags non-LBBB and LVEF >35% without pacing need as uncertain | HRS 2023: 2a/2b C-LD<br>ESC/EHRA 2025: Advice TO DO (rescue); May be appropriate TO DO (LBBB); Areas of uncertainty (non-LBBB) |
| Technical standards, training & SDM | Perform systematic capture evaluation (LBBP, LFP, LVSP) after adequate training; engage in shared decision-making | EHRA 2023 defines operational capture criteria and 6-step workflow | EHRA 2023: expert consensus<br>ESC/EHRA 2025: Advice TO DO |

(Sources: [[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021]]; [[sources/csp-ehra-2023|EHRA 2023]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

## Detailed Discussion

### Classification and Capture Spectrum

LBBAP is an umbrella term used when differentiation among its three sub-types is impossible, uncertain, or not feasible ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/melos-lbbap-ehj-2022|MELOS 2022]]):

| Sub-type | Potential-to-QRS | Key ECG Features | Prevalence (MELOS, n=2,533) |
| --- | --- | --- | --- |
| **LBBP** | 25 to 34 ms | Terminal R in V1; normal axis | **9%** |
| **LFP** | <25 ms | Abnormal axis: LAFP (II+, III+), LSFP (II+/iso, III iso/-), LPFP (II-, III-) | **69.5%** |
| **LVSP** | No conduction-system capture criteria | Terminal R in V1 | **21.5%** |

- **Selective vs nonselective:** Nonselective LBBP captures the LBB and adjacent septal myocardium; selective LBBP captures the LBB alone. ([[sources/csp-ehra-2023|EHRA 2023]])
- **LBB capture vs LVSP:** LVSP captures working myocardium near Purkinje exit sites without proving conduction-system capture. In a 415-patient comparison, LBBP yielded higher freedom from HFH/death than LVSP or BiVP (**76.6% vs 48.4% vs 43.6%**); LVSP and BiVP did not differ. ([[sources/lbbp-lvsp-crt-jaccep-2024|JACC EP 2024]])
- **Foundational principles:** The target is a midseptal region rather than a point ([[sources/lbb-anatomy-jacccase-2020|JACC Case 2020]]); continuous pacing reveals six capture stations within a few turns ([[sources/continuous-pacing-lvsp-cjc-2023|CJC 2023]]); electrical narrowing does not equal proven LBB capture ([[sources/lbbp-vs-lvsp-criteria-jaccep-2021|JACC EP 2021]]); and major risks (perforation, RBBB, CHB, TR) are mechanical.

### Implantation Workflow and Safety Summary

Full detail: [[concepts/LBBAP-Implantation-Technique]].

| Component | Technical Summary | Sources |
| --- | --- | --- |
| Six-step workflow | Localize His/tricuspid summit in RAO 20 to 30°; target **15 to 35 mm** distally (avoid anterior LAD septal perforators; >16.1 mm from tricuspid annulus); orient **20 to 30° superior to horizontal** in LAO 30 to 40° with smooth screwdriver advance; stop on RBBB delay in V1/V2 (temp backup first in LBBB); monitor fixation beats, COI, impedance, and V6RWPT continuously; target threshold **<1.5 V at 0.5 ms** (ideally <1 V) and sensing >4 mV. | [[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/lbbap-anatomy-hrs-2026\|HRS 2026]] |
| Lead selection & perforation triad | Lumenless leads (Medtronic 3830) give stable fixation (bench 10-yr fracture 0.02%) without a locking stylet; stylet-driven leads enable continuous pacing during rotation with higher helix-retraction/entanglement risk. Marked COI drop + QS morphology + impedance **<450 Ω** marks septal perforation (reposition, do not merely withdraw). | [[sources/lumenless-vs-stylet-leads-jcm-2024\|Leads 2024]] |
| Learning curve | Single-center success rose across tertiles of 126 cases (**79% → 90% → 95%**); MELOS success climbed through **270 cases**, with fluoroscopy time and V6RWPT plateauing after **~110 cases**. | [[sources/melos-lbbap-ehj-2022\|MELOS 2022]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |

### Capture Criteria Overview

Full detail: [[concepts/LBBAP-Capture-Criteria]].

| Criterion | Threshold / Rule | Diagnostic Performance & Caveat | Sources |
| --- | --- | --- | --- |
| Output-dependent QRS transition | ns→s: V1 RWPT +>10 ms; ns→LVSP: V6 RWPT +≥15 ms | Practical gold standard (**100% specific**), but present in only **~26%** of implants | [[sources/melos-lbbap-ehj-2022\|MELOS 2022]] |
| V6RWPT | <74 ms (narrow/RBBB) or <80 ms (LBBB/IVCD) | Rapid bedside surrogate; overlaps with LVSP | [[sources/csp-ehra-2023\|EHRA 2023]] |
| V6-V1 interpeak interval | >44 ms | High specificity; lower retest sensitivity (23% at >33 ms) | [[sources/v6-v1-interpeak-europace-2022\|V6-V1 2022]] |
| Abrupt Stim-LVAT shortening | ≥10 ms drop during screwing | **100% specific** for LBB capture | [[sources/lbb-capture-criteria-hrs-2021\|HRS 2021]] |
| Transseptal activation delta | Ring minus tip V6RWPT ≥25 ms | AUC **0.88** overall; **0.95** in LBBB | [[sources/tad-lbbap-hrs-2026\|TAD 2026]] |
| Lead I RWPT | 82 ms / 88 ms | Essential when V6 shows rS morphology (V6 specificity drops to **10%** vs **80%** for Lead I) | [[sources/lead-i-rwpt-lbbap-hrs-2026\|Lead I 2026]] |

### Electrophysiology and Rationale

**Origins and 2019 founding evidence.** LBBAP emerged because RV apical pacing causes dyssynchrony, BiVP leaves non-responders, and HBP fails at discrete distal block (His-SYNC could not normalize QRS in nearly half of LBBB cases due to the His bundle's ~1 to 2 mm diameter, 5 to 10% high/unstable thresholds, small R waves, and injury risk). ([[sources/lbbap-jacc-2019|JACC 2019]])

| Milestone | Key Observation |
| --- | --- |
| El-Sherif et al. | First attempted LBB capture acutely via ~20 V HBP |
| Huang et al. (first direct LBBP) | HBP at **10 V failed** to correct LBBB; advancing the tip resolved LBBB at **0.5 V** (LVEF **32% to 62%**), producing RBBB at short paced AV delay (40 ms) that normalized with AV prolongation |
| Chen et al. (transseptal approach) | Founding QRS comparison: LBBP **111.85 ± 10.77 ms** vs RV septal **154.80 ± 9.85 ms** vs RV apical **165.50 ± 17.80 ms** |

**LVSP vs LBB capture physiology.** Founding canine left-IVS pacing (Little et al., 1982) and human mapping (Durrer, 1970: three LV sites activated within 5 ms) showed near-physiological septal activation; Mafi-Rad (2016) achieved QRS 144 ± 20 ms vs 172 ± 33 ms (RV apical). However, CS mapping (**27 LBBP vs 16 LVSP**) showed all LBBP patients preserved intrinsic lateral-to-posterior LV activation while **all LVSP patients reversed it**; LBBP in CRT shortened QRS from 168 ± 38 to 119 ± 12 ms. ([[sources/lvsp-vs-lbbp-cepc-2022|CEPC 2022]]; [[sources/lbbp-vs-lvsp-criteria-fcm-2022|FCM 2022]])

Ultra-high-frequency ECG (68 patients, 186 capture recordings; [[sources/lvsp-vs-lbbp-dyssynchrony-hrs-2021|HRS 2021]]):

| Parameter | nsLBBP (n=35) | LVSP (n=96) | nsHBP (n=55) |
| --- | --- | --- | --- |
| **V5 RWPT** | **70 (66;73) ms** | **86 (84;89) ms** | **88 (86;91) ms** |
| **Lead depth** | **14 (13;15) mm** | **11 (11;12) mm** | None |
| **LBB potential present** | **28/35 (80%)** | **7/96 (7%)** | 55/55 |
| **QRS duration** | **104 (100;108) ms** | **103 (100;107) ms** | **93 (89;97) ms** |
| **e-DYS** (negative = delayed RV) | **-24 (-28;-19) ms** | **-12 (-16;-9) ms** | **+10 (7;14) ms** |
| **Vd in V5 to V8** (LV lateral wall) | **36 to 43 ms** | **44 to 51 ms** | **38 to 43 ms** |

- nsLBBP preserves physiological LV lateral-wall depolarization (identical V5 to V8 durations to nsHBP) at the cost of greater interventricular dyssynchrony from late transseptal RV activation.
- LVSP balances ventricles but slows LV lateral-wall depolarization cell-to-cell; **53% of LVSP (51/96)** had V5 RWPT ≤88 ms (overlapping nsLBBP). Terminal **rs/Rs** vs **r/R** in V1 reflected shallower depth (**10 vs 12 mm, P=.01**) and less dyssynchrony (**e-DYS +3 vs -16 ms, P<.001**), while visible potentials in LVSP showed V5 RWPT >10 ms longer than native potential-to-V5 (non-capture trap).

**Selective capture, proximal/distal site, and anodal/bipolar transitions:**

| Electrophysiological Phenomenon | Key Measurements & Mechanism | Clinical Implication | Sources |
| --- | --- | --- | --- |
| Selective QRS inversion | Stim-QRSend was **narrowest in IVSP2 (136.6 ± 15.2 ms)** and **widest in s-LBBP (150.6 ± 19.3 ms; P<0.05 vs ns-LBBP 140.0 ± 17.1 ms)** while Stim-V6RWPT shortened. | Paced QRS reflects collision of fast conduction and slow myocardial wavefronts; narrowing proves resynchronization, not LBB capture. | [[sources/lbbp-vs-lvsp-criteria-jaccep-2021\|JACC EP 2021]]; [[sources/continuous-pacing-lvsp-cjc-2023\|CJC 2023]]; [[sources/ecg-lbbap-criteria-jaccep-2025\|JACC EP 2025]] |
| Proximal vs distal capture | Distal LBB: shorter LVAT, wider QRS (delayed retrograde RBB). Proximal: narrower QRS, longer LVAT. | Best interventricular synchrony occurs at first late r in V1 (LVSP1); clinical superiority unresolved. | [[sources/csp-jaccep-2023\|JACC EP 2023]] |
| Anodal capture (unipolar/ECGi) | Earlier RV septal myocardial capture (not RBB) shortens QRS without hemodynamic benefit. | Routine anodal programming is not recommended. | [[sources/csp-jaccep-2023\|JACC EP 2023]] |
| Bipolar two-transition test | High output ns-bipolar LBB (**QRS 118.2 ± 14.2 ms**, V1 RWPT 95.6 ms, V6 RWPT 64.8 ms, **2.5 ± 1.2 V**) → Transition 1 (anodal loss): **QRS 133.8 ± 15.8 ms**, V1 RWPT 107.5 ms, V6 unchanged, **0.8 ± 0.4 V** → Transition 2: s-LBB (V1 120.5 ms, QRS 145.3 ms, 0.5 V) or LVS-only (V6 82.8 ms). | Speculative "ideal" synchronization requires ~2.5 V and lacks outcome data. | [[sources/bipolar-lbbp-hrs-2022\|HRS 2022]] |

### Outcomes and Comparative Evidence Summary

Full detail: [[concepts/LBBAP-Outcomes]] and [[concepts/CSP-vs-Biventricular-Pacing]].

| Study / Comparison | Design (n) | Key Result |
| --- | --- | --- |
| **LBBAP vs BVP cohorts** (LBBAP-CRT, I-CLAS LVEF ≤50% & HFmrEF) | Retrospective / propensity-matched (n=1,004 to 2,579) | Consistently lower **HF hospitalization** (HR 0.63 to 0.64) and fewer complications (3.8% vs 7.5%), with **no adjusted mortality benefit** |
| **LEFT-BUNDLE-CRT** (EHJ 2026) | RCT (n=176, typical LBBB) | ITT response 94.6% vs 89.7% (RR 0.95, 0.88 to 1.02); **noninferiority not met** (20.7% BVP to LBBAP crossover); powered **Left vs Left** (n=2,136) awaited |
| **LBBP vs LVSP vs BIVP** (JACC EP 2024) | Observational (n=415) | Freedom from HFH/death **76.6% vs 48.4% vs 43.6%** favoring LBBP over both LVSP and BIVP |
| **LBBAP vs HBP** (ESC/EHRA 2025 summary) | Meta-analysis (15 studies, n=2,491) & multicenter (n=870) | Higher success (**91.1% vs 80.9%**; **95% vs 88%**), fewer lead complications (**1.1% vs 4.3%**), lower late >1 V threshold rise (**1.4% vs 13.2%**) |
| **LBBAP vs RVP** (Europace 2020; PROTECT-HF, LEAP) | Cohort (n=554) + ongoing RCTs (n=470 to 2,600) | Narrower QRS (132 vs 178 ms) and stable 2-year thresholds (0.65 to 0.69 V); hard-outcome RCTs pending |
| **Scar & LOT-CRT** (MADURAI, n=225) | Observational | CMR scar <10% predicts LVEF normalization (**82.2% vs 25%**); add CS lead ([[concepts/LOT-CRT]]) when QRS ≥171 ms with deep septal delay |

- **Procedural complications:** Septal perforation 0 to 14.1%, RBBB 19.9% (6.3% permanent), acute CHB 9.4% (2.6% permanent), TR worsening 7.3 to 32.6% (up to 33% cited in ESC/EHRA 2025), loss of LBB capture 0.3 to 11.5% (up to 13.5% reported in ESC/EHRA 2025), coronary fistula 1.4 to 2.0%. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/left-bundle-crt-ehj-2026|LEFT-BUNDLE-CRT 2026]]; [[sources/iclas-lbbap-crt-hrs-2025|I-CLAS 2025]]; [[sources/lbbap-crt-jacc-2023|JACC 2023]]; [[sources/mri-lbbap-hrs-2025|MRI-LBBAP 2025]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

## Other Subtopics & Evidences

| Subtopic | Key Evidence & Practical Note | Sources |
| --- | --- | --- |
| Non-responders & intact-Purkinje LBBB | **~36%** of LBBB patients retain intact Purkinje activation; no reliable pre-implant surface ECG identifies them. | [[sources/lbbap-jacc-2019\|JACC 2019]] |
| AVNA & aortic valve disease | LBBAP avoids ablation-induced threshold rise (0% >1 V rise vs 11 to 14.5% in HBP across two AVNA series) and spares the aortic valve/His region for future TAVI/SAVR. | [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| Durability & extraction | LIFE-LBBAP: **99.7%** mid-term survival (fracture 0.04 to 0.4%). TECSPAM: high early extraction safety, but mean dwell was only **2 years**. | [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| LBBA antitachycardia pacing | Preclinical canine model: higher VT termination than RV ATP (**70.2% vs 47.3%**, RR 1.44) without excess acceleration/VF. No human data. | [[sources/lbbap-atp-jaccep-2026\|LBBA ATP 2026]] |

## Knowledge Gaps

- **Intact-Purkinje LBBB:** ~36% of LBBB candidates cannot be identified pre-implant and may not benefit from LBB pacing alone. ([[sources/lbbap-jacc-2019|JACC 2019]])
- **Is conduction-system capture necessary?** LEAP (`NCT04595487`, n=470) tests LVSP vs RVP, but no RCT tests confirmed LBB capture directly against LVSP. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/csp-jaccep-2023|JACC EP 2023]])
- **Selective capture pursuit & durability:** Selective capture drops from ~75% at implant to **30.9%** at follow-up; overemphasis risks overscrewing and perforation. ([[sources/longterm-lbbap-circep-2021|Circ EP 2021]]; [[sources/lbbap-implant-jce-2019|Fuwai 2019]])
- **Unstandardized "success":** Registries pool LBBP and LVSP (MELOS 92.4% with 21.5% LVSP; SDL 94.6% with 27% LVSP) without reporting confirmed-LBB-only success. ([[sources/melos-lbbap-ehj-2022|MELOS 2022]]; [[sources/stylet-lbbap-jce-2022|SDL 2022]])
- **HFH vs mortality gap:** Observational cohorts show reduced HFH without adjusted mortality gain. ([[sources/iclas-lbbap-crt-hrs-2025|I-CLAS 2025]]; [[sources/lbbap-crt-jacc-2023|JACC 2023]])
- **Divergent electrical metrics & generalizability:** QRS, LVAT, SDAT, and capture proof rank configurations differently; MELOS plateaued near 250 to 270 cases while SDL volume-independence reflected experienced EPs. ([[sources/crp-lbbap-jice-2023|JICE 2023]]; [[sources/lbbp-vs-lvsp-criteria-jaccep-2021|JACC EP 2021]])
- **Long-term lead extraction & TR:** No long-dwell extraction evidence exists (lumenless leads lack a locking stylet); reported TR worsening up to **33%** requires validation in large prospective cohorts. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

## Related Topics & Sources

### Related Topics
- Spokes: [[concepts/LBBAP-Capture-Criteria]] · [[concepts/LBBAP-Implantation-Technique]] · [[concepts/LBBAP-Outcomes]] · [[concepts/CSP-vs-Biventricular-Pacing]] · [[concepts/LOT-CRT]]
- Related to [[concepts/Conduction-System-Pacing]] (wider family including HBP and absorbed RBBP)
- Related to [[concepts/His-Bundle-Pacing]] (proximal alternative and failure modes)
- Related to [[concepts/Cardiac-Resynchronization-Therapy]] (comparator strategy)
- Related to [[concepts/Pacing-Induced-Cardiomyopathy]] · [[concepts/Cardiac-Refractoriness]] · [[concepts/LBBB-Criteria]] · [[concepts/Electrical-Resynchronization-Metrics]]
- Related to [[entities/Heart-Failure]] · [[entities/Atrial-Fibrillation]] · [[entities/ICD]]

### Sources

Sources for this hub and its three detailed pages:

**Guidelines, reviews and foundations**
- [[sources/Cardiac-Pacing-Cardiac-EHJ-2021]]
- [[sources/csp-ehra-2023]]
- [[sources/csp-jaccep-2023]]
- [[sources/Indications-Conduction-System-Europace-2025]]
- [[sources/lbbap-jacc-2019]]
- [[sources/lbbap-beginners-guide-hrs-2019]]
- [[sources/lvsp-vs-lbbp-cepc-2022]]
- [[sources/lbbp-vs-lvsp-criteria-fcm-2022]]

**Capture criteria and physiology**
- [[sources/melos-lbbap-ehj-2022]]
- [[sources/lbbp-vs-lvsp-criteria-jaccep-2021]]
- [[sources/v6-v1-interpeak-europace-2022]]
- [[sources/lbb-capture-criteria-hrs-2021]]
- [[sources/ecg-score-lbb-capture-europace-2023]]
- [[sources/ecg-lbbap-criteria-jaccep-2025]]
- [[sources/programmed-septal-stim-lbbp-jce-2020]]
- [[sources/denker-pes-lbbap-jce-2020]]
- [[sources/denker-hps-refractoriness-circ-1983]]
- [[sources/continuous-pacing-lvsp-cjc-2023]]
- [[sources/lvsp-vs-lbbp-dyssynchrony-hrs-2021]]
- [[sources/bipolar-lbbp-hrs-2022]]

**Implantation and safety**
- [[sources/lbb-anatomy-jacccase-2020]]
- [[sources/lbbap-9-partition-hrs-2020]]
- [[sources/contrast-guided-lbbap-hrs-2021]]
- [[sources/ice-guided-plbb-circep-2023]]
- [[sources/lbbap-implant-jce-2019]]
- [[sources/lbbap-avb-hrs-2019]]
- [[sources/lumenless-vs-stylet-leads-jcm-2024]]
- [[sources/stylet-lbbap-jce-2022]]
- [[sources/fixation-beats-hrs-2020]]
- [[sources/m-beat-jce-2022]]
- [[sources/coi-lead-depth-hrs-2022]]
- [[sources/lbb-current-of-injury-jce-2020]]
- [[sources/coi-lbbap-hrs-2024]]
- [[sources/impedance-lbbap-jce-2022]]
- [[sources/septal-perforation-hrs-2022]]
- [[sources/tricuspid-regurgitation-lbbap-hrs-2023]]

**Outcomes, trials and follow-up**
- [[sources/longterm-lbbap-circep-2021]]
- [[sources/lbbp-vs-rvp-europace-2020]]
- [[sources/crp-lbbap-jice-2023]]
- [[sources/lbbap-crt-jacc-2023]]
- [[sources/iclas-lbbap-crt-hrs-2025]]
- [[sources/iclas-hfmref-hrs-2025]]
- [[sources/lbbp-lvsp-crt-jaccep-2024]]
- [[sources/left-bundle-crt-ehj-2026]]
- [[sources/mri-lbbap-hrs-2025]]
- [[sources/leadr-lbbap-hrs-2025]]
- [[sources/lot-crt-hrs-2021]]
- [[sources/lot-crt-circep-2023]]
- [[sources/lot-crt-circep-2024]]
- [[sources/lot-crt-hrs-2025]]
- [[sources/lot-europace-2026]]
- [[sources/lot-crt-vt-ane-2026]]
- [[sources/lbbap-atp-jaccep-2026]]
- [[sources/scar-csp-jce-2023]]
- [[sources/tad-lbbap-hrs-2026]]
- [[sources/lead-i-rwpt-lbbap-hrs-2026]]
- [[sources/lbbap-anatomy-hrs-2026]]
