---
dg-publish: true
title: "Conduction System Pacing"
tags: [conduction-system-pacing, cardiac-pacing, his-bundle-pacing, left-bundle-area-pacing, cardiac-resynchronization-therapy]
last_updated: 2026-12-13
aliases: ["CSP"]
summary: "Direct pacing of the His-Purkinje axis (HBP, RBBP, LBBP, LFP, and adjacent LVSP): capture taxonomy, hemodynamics vs RVP and BiV-CRT, lead design, ATP, HRS 2023 CPP guideline table, AUC 2025, and ongoing landmark trials."
---

# Conduction System Pacing

**Contents.** [Definition](#definition) · [CSP Taxonomy and Capture Criteria](#csp-taxonomy-and-capture-criteria) · [Why LBBAP Emerged from HBP](#why-lbbap-emerged-from-hbp) · [Training, Device Setup, and Perioperative Care](#training-device-setup-and-perioperative-care) · [Hemodynamics and Electrical Metrics](#hemodynamics-and-electrical-metrics) · [Lead Design and Registry Evidence](#lead-design-and-registry-evidence) · [CSP vs Biventricular Pacing and Hybrid CRT](#csp-vs-biventricular-pacing-and-hybrid-crt) · [Conduction-System Antitachycardia Pacing](#conduction-system-antitachycardia-pacing) · [Guideline Recommendations and Ongoing Trials](#guideline-recommendations-and-ongoing-trials) · [Contradictions / Open Questions](#contradictions--open-questions) · [Connections](#connections) · [Sources](#sources)

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/His-Bundle-Pacing]] | HBP implant technique, thresholds, backup pacing, and long-term lead performance |
| [[concepts/Left-Bundle-Branch-Area-Pacing]] | LBBAP anatomy, capture confirmation criteria, and procedural workflow |
| [[concepts/LBBAP-Outcomes]] | Long-term LBBAP registries, complications, tricuspid regurgitation, and capture durability |
| [[concepts/Right-Bundle-Branch-Pacing]] | RBBP diagnostic criteria (ΔV6RWPT ≥10 ms), outcomes vs HBP, and dual-branch hypotheses |
| [[concepts/CSP-vs-Biventricular-Pacing]] | Head-to-head RCTs (HeartSync-LBBP, PhysioSync-HF, LEFT-BUNDLE-CRT), meta-analyses, and I-CLAS cohorts |
| [[concepts/LOT-CRT]] | Left bundle-optimized CRT evidence, CSPOT hemodynamics, AV timing, and defibrillation leads |

## Definition
Conduction system pacing (CSP) delivers the pacing stimulus directly to the His-Purkinje conduction axis to achieve more physiological ventricular activation than right ventricular pacing (RVP). Capture level is classified by anatomical lead position, paced QRS morphology, and potential-to-QRS interval. ([[sources/csp-ehra-2023]], rating: high)

## Key Concepts

### CSP Taxonomy and Capture Criteria
Anatomical entities across the conduction axis ([[sources/csp-ehra-2023]], rating: high):

| Entity | Abbreviation | Lead position | Potential-to-QRS |
|---|---|---|---|
| His bundle pacing | HBP | Tricuspid valve summit | ≥35 ms |
| Right bundle branch pacing | RBBP | Distal His region | <35 ms |
| Left bundle branch pacing | LBBP | Deep septum ~1–2 cm from His | 25–34 ms |
| Left fascicular pacing | LFP | Mid-septum 2–4 cm from His | <25 ms |
| Left ventricular septal pacing | LVSP | Deep septum, LV subendocardium | No CS capture |
| Left bundle branch area pacing | LBBAP | Umbrella: LBBP + LFP + LVSP | Variable |
| Deep septal pacing | DSP | Deep septum, not reaching LV subendocardium | No CS capture |

- **Selective vs nonselective capture:** nonselective capture (ns-) depolarizes conduction tissue and adjacent myocardium simultaneously (pseudo-delta wave, immediate QRS onset); selective capture (s-) engages conduction tissue alone (post-stimulus isoelectric latency across all 12 leads). For HBP, ns-HBP is preferred for ventricular backup capture, superior sensing, and equivalent LV synchrony ([[sources/csp-ehra-2023]]). For LBBP, the operational hallmark of selective capture is a **discrete local electrogram component separated from the stimulus artifact** on the unipolar lead EGM rather than subtle surface QRS shifts ([[sources/lbbap-beginners-guide-hrs-2019]], rating: high).
- **LBBP vs LVSP trade-offs:** LVSP captures left-sided working septal myocardium rather than the left bundle itself, making it faster to implant (**38.13 ± 11.52 vs 53.52 ± 14.39 min; P < 0.001**) with superior interventricular synchrony, but coronary sinus mapping shows LVSP reverses intrinsic lateral→posterior LV activation (whereas all LBBP cases preserve it) and ultra-high-frequency ECG confirms LBBP accelerates lateral-wall depolarization at the expense of interventricular delay. Published "LBBP" cohorts contain 10–40% LVSP admixture (true LBB capture 60–90%), and paced QRS duration does not separate them; optimal Stim-LVAT varies from **70 to 101 ms** across 15 studies, favoring within-patient metrics (ΔStim-LVAT, V6–V1 interpeak, validated multi-lead ECG score combining V6-RWPT, V6–V1, and aVL-RWPT). ([[sources/lvsp-vs-lbbp-cepc-2022]], rating: high; [[sources/lbbp-vs-lvsp-criteria-fcm-2022]], rating: high; [[sources/lvsp-vs-lbbp-dyssynchrony-hrs-2021]], rating: high; [[sources/ecg-score-lbb-capture-europace-2023]], rating: high; [[sources/v6-v1-interpeak-europace-2022]], rating: high)
- **Right bundle branch pacing (RBBP):** occurs in **19.6% (64/326)** of intended HBP implants (12.2% at working output; 90.6% when potential-QRS <35 ms), defined by **stimulus-V6RWPT exceeding potential-V6RWPT by ≥10 ms** (mean Δ 17.8 vs 0.5 ms in HBP; 100% specificity). Compared with HBP (42 vs 284), RBBP prolongs V6RWPT by 11.6 ms and QRS by 10.5 ms, provides stronger sensing (5.6 vs 3.2 mV), and shows similar 3-year mortality (28.6% vs 23.2%, P = .28), but cannot correct LBBB. Full criteria: [[concepts/Right-Bundle-Branch-Pacing]]. ([[sources/right-bundle-branch-pacing-hrs-2023]], rating: high)

### Why LBBAP Emerged from HBP
The His bundle (~1–2 mm diameter) poses high or unstable thresholds in **5–10%** of implants, small sensed R waves, and procedural injury risk; in His-SYNC, HBP failed to normalize QRS in nearly half of LBBB cases because discrete distal block requires high output or cannot be overcome. Transseptal LBBAP targets the broad subendocardial left-bundle arborization distal to the block, delivering lower stable thresholds, larger R waves, and paced QRS **111.85 ± 10.77 ms** vs **165.50 ± 17.80 ms** for RV apical pacing. The caveat is anatomical assumption: **~36% of patients with LBBB retain intact Purkinje activation** and therefore may not benefit from LBBAP alone. ([[sources/lbbap-jacc-2019]], rating: high)

### Training, Device Setup, and Perioperative Care
- **Learning curve and recording:** plateaus after 30–50 cases for HBP and ~110 cases for LBBP (up to 250 cases in MELOS); use a dedicated EP system (12-lead ECG + filtered/unfiltered intracardiac EGMs; minimum leads I, II, III, V1, V5/V6). ([[sources/csp-ehra-2023]]; [[sources/melos-lbbap-ehj-2022]], rating: high)
- **Configurations:** standard PM/ICD/CRT generators serve three roles: (1) CSP anti-bradycardia pacing, (2) CSP-CRT, and (3) hybrid HOT-CRT / LOT-CRT. ([[sources/csp-ehra-2023]])
- **Perioperative safety (AHA 2024):** HBP leads carry higher perioperative threshold-elevation and microdislodgement risk than RV apical or LBBP leads; interrogate all CSP leads after RF catheter ablation near intracardiac hardware. ([[sources/periop-cied-aha-2024]], rating: high)

### Hemodynamics and Electrical Metrics
- **CSP vs RVP:** HBP shortens QRS by 56 ms, raises acute systolic BP by +5 mmHg, improves myocardial perfusion scintigraphy, and prevents the 6-month GLS decline, LA volume enlargement, and systolic dispersion seen with RVP. ([[sources/csp-jaccep-2023]], rating: very high)
- **CSP vs BVP-CRT:** HBP-CRT yielded 60% greater acute systolic BP gain (+4.6 mmHg, P=0.04) and 26 ms greater LVAT reduction when LBBB was corrected; LBBAP shortened QRS by −11 ms (P=0.003) and raised LV dP/dt by +6% over BVP. HBP achieves faster total biventricular activation, whereas LBBAP is noninferior for LVAT without hemodynamic penalty from delayed RV activation. **Anodal capture** narrows QRS via RV septal myocardial capture without hemodynamic benefit and worsens LVAT and LV dispersion on ECG-belt mapping (where optimized LBBAP reduced global activation dispersion SDAT by **47%** despite only **16%** QRS narrowing). ([[sources/csp-jaccep-2023]]; [[sources/crp-lbbap-jice-2023]], rating: low)

### Lead Design and Registry Evidence
- **MELOS registry (n=2,533, 14 European centers):** LBBAP implant success was **92.4%** in bradyarrhythmia vs **82.2%** in HF; complications reached **11.7%** (8.3% transseptal-specific); capture distribution was 69.5% fascicular, 21.5% LV septal, and 9% proximal LBB. ([[sources/melos-lbbap-ehj-2022]], rating: high)
- **Lumenless vs stylet-driven leads (SDL):** lumenless fixed-helix leads (Medtronic 3830, 4.1 Fr; bench-predicted 10-year fracture 0.02%) resist retraction but cannot accept a locking stylet (extraction concern); SDLs (e.g., Solia S60, 5.6 Fr, extendable helix) allow continuous pacing during rotation but risk helix retraction or fracture. In a Belgian multicenter SDL registry (n=353, 8 hospitals, experienced EPs), combined LBBP/LVSP success was **94.6%** (true LBB capture 73%, LBB potentials 14%) and independent of center volume (93–100%, P=.75), with stable 12-month thresholds (0.6 ± 0.4 V, n=67) but septal perforation 2% and coronary fistula 1.4%. ([[sources/stylet-lbbap-jce-2022]], rating: medium; [[sources/lumenless-vs-stylet-leads-jcm-2024]], rating: medium)
- **Long-term bradycardia registries:** in 618 LBBP patients, thresholds stayed flat (0.65 → 0.69 V at 2 years) and LBBB QRS fell (167 → 124 ms; LVEF 48.8 → 58.1%), yet selective capture declined from **74.4% to 30.9%** ([[sources/longterm-lbbap-circep-2021]], rating: high). Direct LBBP vs RVP in preserved-LVEF non-CRT patients (18 months) narrowed QRS (132 vs 178 ms) with identical clinical outcomes ([[sources/lbbp-vs-rvp-europace-2020]], rating: medium). Worsening tricuspid regurgitation ranged from 11.1% (long-term registry) to 32.6% (n=89; predicted by septal entry ≤16.1 mm from the septal leaflet) ([[sources/tricuspid-regurgitation-lbbap-hrs-2023]], rating: medium). Full registry detail: [[concepts/LBBAP-Outcomes]].

### CSP vs Biventricular Pacing and Hybrid CRT
- **CSP vs BVP clinical outcomes** (Full detail: [[concepts/CSP-vs-Biventricular-Pacing]]): large observational cohorts (JACC 2023 n=1,778; I-CLAS n=1,560 and HFmrEF n=1,004) show fewer HF hospitalizations without adjusted mortality benefit, and prospective three-way comparison (n=415) favored true LBBP (76.6% event-free) over LVSP (48.4%) and BVP (43.6%). MRI-guided LBBP (n=225) showed markedly better outcomes when scar was <10% (6.9% vs 26.1%; LVEF normalization 82.2% vs 25%). Three 2026 RCTs diverged sharply: **HeartSync-LBBP** (n=200, experienced centers, 98% success) showed superiority on death/HFH (8% vs 28%, HR 0.26), **PhysioSync-HF** (n=173, mixed experience, 20% DSP) showed inferiority (OR 2.36), and **LEFT-BUNDLE-CRT** (n=176) missed its 10% ITT noninferiority margin (94.6% vs 89.7%; high BiV crossover). Trial-only meta-analyses (9–11 RCTs, n=976–1,201) show null overall mortality/HFH effects, though strict LBBP subgroups favor CSP. ([[sources/CSP-CRT-Chen-JAMA-2026]], rating: high; [[sources/CSP-HF-JAMA-2026]], rating: high; [[sources/left-bundle-crt-ehj-2026]], rating: high; [[sources/CSP-CRT-Review-NatureSR-2026]], rating: high; [[sources/CSP-CRT-Europace-2026]], rating: high; [[sources/CSP-CRT-HRS-2026]], rating: high; [[sources/mri-lbbap-hrs-2025]], rating: high; [[sources/scar-csp-jce-2023]], rating: medium)
- **Hybrid CRT (HOT-CRT and LOT-CRT):** **HOT-CRT** combines HBP with a coronary sinus LV lead (observational n=27: QRS 183→120 ms, LVEF 24→38%; ongoing RCT `NCT04561778`, n=100; [[sources/csp-jaccep-2023]]). **LOT-CRT** combines LBBAP with an LV lead for wide QRS ≥171 ms, IVCD, or deep septal capture (full evidence including CSPOT, AV timing `PAV ≈ 0.56 × Ap–LBBs + 7.7 ms`, and the 4.7-F OmniaSecure LBBA defibrillation lead with 96.8% 12-month complication freedom: [[concepts/LOT-CRT]]; [[sources/leadr-lbbap-hrs-2025]], rating: high). Both remain investigational without randomized outcome trials.

### Conduction-System Antitachycardia Pacing
In a canine ischemia-reperfusion model, **His ATP** matched RV ATP termination (23/64 vs 25/64) while cutting VT acceleration (6 vs 14, P=0.05) and VF degeneration (1 vs 7, P=0.02) ([[sources/his-atp-vt-jce-2023]], rating: medium), whereas **LBBA ATP** achieved higher termination than RV ATP (70.2% vs 47.3%, RR 1.44) without excess acceleration/VF ([[sources/lbbap-atp-jaccep-2026]], rating: medium). Neither has human outcome data.

### Guideline Recommendations and Ongoing Trials
- **ACC/AHA/HRS 2018 Bradycardia Guideline:** first formal HBP endorsement — **Class IIa (B-R)** for physiological pacing (CRT or HBP) in AV block + LVEF 36–50% + >40% pacing; **Class IIb (B-R)** for HBP in AV-nodal block. ([[sources/bradycardia-acc-aha-hrs-2018]], rating: very high)
- **2023 HRS/APHRS/LAHRS Cardiac Physiologic Pacing Guideline:** places CRT and CSP on one scale; because only CRT holds randomized mortality trials, CSP is never COR 1 for HF ([[sources/cardiac-physiologic-pacing-hrs-2023]], rating: very high):

| Scenario | CRT | CSP (HBP or LBBAP) |
|---|---|---|
| LVEF ≤35%, LBBB, QRS ≥150 ms, NYHA II–IV on GDMT | **1 A** | 2a C-LD **only if effective CRT cannot be achieved**; otherwise 2b C-LD |
| LVEF ≤35%, LBBB, QRS 120–149 ms, NYHA II–IV | **1 A** (select, e.g. female); 2a B-R | No recommendation |
| LVEF ≤35%, non-LBBB, QRS ≥150 ms, NYHA III–IV | **2a A** | 2b C-LD if CRT cannot be achieved |
| LVEF ≤35%, non-LBBB, QRS ≥150 ms, NYHA II | 2b B-R | 2b C-LD |
| LVEF 36–50%, LBBB, QRS ≥150 ms, NYHA II–IV | — | 2b C-LD |
| Normal LVEF awaiting PPM, expected pacing ≥20–40% | 2b B-NR | 2b B-NR (LBBAP 2b even if infrequent; BiV CRT is **COR 3: No Benefit**) |
| LVEF 36–50% awaiting PPM, expected pacing ≥20–40% | 2a B-R | 2a B-NR |
| PICM with high-burden RVP | **1 B-NR** | 2a B-NR (revision to CSP) |
| AF with AV junction ablation, LVEF ≤50% | 2a B-R | HBP 2b C-LD; LBBAP 2b C-LD |

"Substantial" pacing is widened to **20–40%**; a backup lead is advised for pacing-dependent HBP (2b C-LD, given 5–7% medium-term revision) but not LBBAP; crossover from failed LV lead (up to 10%) to CSP is 2a C-LD (CSP failure 10–40%); 12-lead ECG follow-up is 1 B-NR.
- **ACC/AHA/HRS 2025 AUC:** HBP/LBBAP replacing RVP (>40% pacing, normal LVEF) is **A(7)**; CSP-CRT replacing an LV lead is **M(5–6)**; LBBAP is preferred over HBP at most centers. ([[sources/icd-crt-auc-2025]], rating: high)
- **Earlier small RCTs (2023)** and **ongoing landmark trials:** seven small RCTs (n=29–167; **LBBP RESYNC** n=40 favored LBBP on LVEF/LVESV/NT-proBNP; **LEVEL-AT** n=70 noninferior on LVAT; **HOPE-HF** n=167 improved QoL without peak VO₂ change) were underpowered for hard outcomes. Three definitive trials are underway: **PROTECT-HF** (n=2,600, CSP vs RVP, 48-month follow-up), **Left vs Left** (`NCT05650658`, n=2,136, HBP/LBBAP vs BVP, 66-month death + HFH), and **LEAP** (`NCT04595487`, n=470, LVSP vs RVP). ([[sources/csp-jaccep-2023]])

## Contradictions / Open Questions
- **Necessity of true conduction-system capture:** prospective CRT data favor LBBP over LVSP, yet LOT-CRT substudy outcomes for deep septal pacing were similar and acute bradycardia cohorts show comparable surrogates; **LEAP** directly tests LVSP vs RVP. ([[sources/csp-ehra-2023]]; [[sources/lbbp-lvsp-crt-jaccep-2024]], rating: high; [[sources/lot-crt-hrs-2025]], rating: medium)
- **No agreed electrical success metric:** QRS duration, QRS area, LVAT, and SDAT rank pacing states inconsistently (anodal capture shortens QRS while worsening LVAT/dispersion; selective LBBP yields the longest QRS). ([[sources/crp-lbbap-jice-2023]]; [[sources/lbbp-vs-lvsp-criteria-jaccep-2021]], rating: medium; [[sources/qrs-area-crt-jcm-2021]], rating: medium)
- **Lead type and extraction remain unrandomized:** SDL registries showed volume-independent success only among experienced EPs with higher perforation/fistula rates than lumenless series (differing definitions), while long-term deep-septal LBBAP lead extraction lacks systematic evidence. ([[sources/stylet-lbbap-jce-2022]]; [[sources/lumenless-vs-stylet-leads-jcm-2024]])
- **Electrical superiority vs hard bradycardia outcomes:** preserved-LVEF registries prove flat thresholds and narrow QRS without yet demonstrating reduced PICM, HFH, or mortality over RVP. ([[sources/longterm-lbbap-circep-2021]]; [[sources/lbbp-vs-rvp-europace-2020]])
- **RBBP validation, proarrhythmia, and site-specific ATP:** RBBP's ΔV6RWPT ≥10 ms cutoff was derived and tested in the same 326 non-LBBB patients without direct His/RBB recordings; rare post-LBBAP/LOT-CRT VF/VT storm lacks quantified incidence ([[sources/lot-crt-vt-ane-2026]], rating: low); and His vs LBBA ATP differences rest on separate small canine experiments.
- Head-to-head CSP vs BiV-CRT trial divergences ([[sources/CSP-CRT-Chen-JAMA-2026|HeartSync-LBBP]] vs [[sources/CSP-HF-JAMA-2026|PhysioSync-HF]] vs [[sources/left-bundle-crt-ehj-2026|LEFT-BUNDLE-CRT]]) are analyzed in [[concepts/CSP-vs-Biventricular-Pacing]].

## Connections
- Detailed pages: [[concepts/His-Bundle-Pacing]] · [[concepts/Left-Bundle-Branch-Area-Pacing]] · [[concepts/LBBAP-Outcomes]] · [[concepts/Right-Bundle-Branch-Pacing]] · [[concepts/CSP-vs-Biventricular-Pacing]] · [[concepts/LOT-CRT]]
- Related to [[concepts/Cardiac-Resynchronization-Therapy]] — parent resynchronization hub
- Related to [[concepts/Periprocedural-CIED-Management]] — perioperative threshold/dislodgement and RF ablation interrogation
- Related to [[entities/Heart-Failure]] — CSP-CRT, HOT-CRT, and LOT-CRT indications
- Related to [[entities/Atrial-Fibrillation]] — AV junction ablation (LBBAP preferred over HBP)

## Sources
- [[sources/bradycardia-acc-aha-hrs-2018]]
- [[sources/cardiac-physiologic-pacing-hrs-2023]]
- [[sources/csp-ehra-2023]]
- [[sources/csp-jaccep-2023]]
- [[sources/lbbap-jacc-2019]]
- [[sources/periop-cied-aha-2024]]
- [[sources/icd-crt-auc-2025]]
- [[sources/lvsp-vs-lbbp-cepc-2022]]
- [[sources/melos-lbbap-ehj-2022]]
- [[sources/stylet-lbbap-jce-2022]]
- [[sources/lbbp-vs-lvsp-criteria-fcm-2022]]
- [[sources/lbbp-vs-lvsp-criteria-jaccep-2021]]
- [[sources/lumenless-vs-stylet-leads-jcm-2024]]
- [[sources/right-bundle-branch-pacing-hrs-2023]]
- [[sources/v6-v1-interpeak-europace-2022]]
- [[sources/lbbp-lvsp-crt-jaccep-2024]]
- [[sources/CSP-CRT-Chen-JAMA-2026]]
- [[sources/CSP-HF-JAMA-2026]]
- [[sources/CSP-CRT-Review-NatureSR-2026]]
- [[sources/CSP-CRT-Europace-2026]]
- [[sources/CSP-CRT-HRS-2026]]
- [[sources/left-bundle-crt-ehj-2026]]
- [[sources/mri-lbbap-hrs-2025]]
- [[sources/leadr-lbbap-hrs-2025]]
- [[sources/lot-crt-hrs-2025]]
- [[sources/lot-crt-vt-ane-2026]]
- [[sources/lbbap-atp-jaccep-2026]]
- [[sources/his-atp-vt-jce-2023]]
- [[sources/scar-csp-jce-2023]]
- [[sources/lvsp-vs-lbbp-dyssynchrony-hrs-2021]]
- [[sources/ecg-score-lbb-capture-europace-2023]]
- [[sources/longterm-lbbap-circep-2021]]
- [[sources/lbbp-vs-rvp-europace-2020]]
- [[sources/tricuspid-regurgitation-lbbap-hrs-2023]]
- [[sources/lbbap-beginners-guide-hrs-2019]]
- [[sources/crp-lbbap-jice-2023]]
- [[sources/qrs-area-crt-jcm-2021]]
