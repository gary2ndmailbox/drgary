---
dg-publish: true
title: "Conduction System Pacing"
tags: [conduction-system-pacing, cardiac-pacing, his-bundle-pacing, left-bundle-area-pacing, right-bundle-branch-pacing, cardiac-resynchronization-therapy]
last_updated: 2026-12-26
aliases: ["CSP", "Right Bundle Branch Pacing", "RBBP"]
summary: "Master hub for conduction system pacing (HBP, LBBAP, RBBP, and LVSP): taxonomy, ESC/EHRA 2025 and HRS 2023 consensus indications, hemodynamics vs RVP and BiV-CRT, lead design, absorbed RBBP diagnostic criteria, and ongoing landmark trials."
---

# Conduction System Pacing

## Introduction

Conduction system pacing (CSP) delivers stimuli directly to the His-Purkinje axis, encompassing His bundle pacing (HBP), left bundle branch area pacing (LBBAP), and right bundle branch pacing (RBBP), to achieve more physiological ventricular activation than right ventricular pacing (RVP). Capture level is classified by lead position, paced QRS morphology, and potential-to-QRS interval. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

- **Left-sided & hybrid pacing:** [[concepts/Left-Bundle-Branch-Area-Pacing]] · [[concepts/LBBAP-Capture-Criteria]] · [[concepts/LBBAP-Implantation-Technique]] · [[concepts/LBBAP-Outcomes]] · [[concepts/LOT-CRT]]
- **Right-sided & comparative evidence:** [[concepts/His-Bundle-Pacing]] · [[concepts/CSP-vs-Biventricular-Pacing]]

## Summary of Guidelines and Expert Consensus

Consensus documents converge on CSP for rescue after failed coronary sinus (CS) lead placement and to prevent pacing-induced cardiomyopathy (PICM), while diverging on first-line heart failure (HF) use because large randomized mortality trials exist only for biventricular pacing (BiV-CRT). The source XML for [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]] omits graphical strength-of-evidence icons, so verbatim advice headers are preserved below without reconstructing icons or ACC/AHA COR/LOE labels.

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Rescue CRT after failed CS lead | Implant CSP (HBP or LBBAP) when CS lead placement fails in BiVP candidates | ESC 2021 specifies HBP alongside epicardial lead; HRS 2023 and ESC/EHRA 2025 encompass CSP broadly | ESC 2021: IIa, B<br>HRS 2023: 2a C-LD<br>ESC/EHRA 2025: Advice TO DO |
| HFrEF with LBBB (LVEF ≤35%, QRS ≥130 to 150 ms) | BiV-CRT remains first-line because only CRT holds randomized mortality trials; CSP is an alternative when CRT fails or simpler device is desired | HRS 2023 reserves 2a C-LD for unachievable CRT (else 2b C-LD for QRS ≥150 ms; none for 120 to 149 ms); ESC/EHRA 2025 covers QRS ≥130 ms | HRS 2023: CRT 1 A; CSP 2a/2b C-LD<br>ESC/EHRA 2025: May be appropriate TO DO<br>ESC 2021: no LBBAP grade |
| HFrEF with non-LBBB (LVEF ≤35%, QRS ≥150 ms) | BiV-CRT preferred for NYHA III to IV; CSP benefit remains uncertain | HRS 2023 issues conditional 2b C-LD for CSP; ESC/EHRA 2025 classifies impact as uncertain | HRS 2023: CRT 2a A (NYHA III to IV) / 2b B-R (II); CSP 2b C-LD<br>ESC/EHRA 2025: Areas of uncertainty |
| HFmrEF / LVEF >35% without pacing need | Insufficient randomized outcome data to endorse routine CSP | HRS 2023 offers 2b C-LD for LVEF 36 to 50% with LBBB ≥150 ms; ESC/EHRA 2025 flags LVEF >35% without pacing need as uncertain | HRS 2023: 2b C-LD<br>ESC/EHRA 2025: Areas of uncertainty |
| AV block, LVEF >40%, frequent VP (>20 to 40%) | CSP is an appropriate alternative to RVP to preserve LV function | ACC/AHA/HRS 2018 did not grade normal-LVEF CSP; HRS 2023 also allows LBBAP for infrequent VP; ESC/EHRA 2025 sets >20% VP threshold and advises minimized VP if <20% | ESC 2021: HBP IIb, C<br>HRS 2023: 2b B-NR<br>ESC/EHRA 2025: May be appropriate TO DO<br>AUC 2025: A(7) |
| AV block, LVEF ≤40% (or 36 to 50%), frequent VP | Physiological pacing (CRT or CSP) favored over RVP | 2018 ACC/AHA/HRS starts at >40% VP (LVEF 36 to 50%); ESC 2021 upgrades CRT over RVP to I, A (<40%); ESC/EHRA 2025 explicitly advises against RVP when LVEF <40% and >20% VP | 2018 AHA/HRS: IIa B-R<br>ESC 2021: CRT I, A<br>HRS 2023: 2a B-NR (LVEF 36 to 50%)<br>ESC/EHRA 2025: May be appropriate TO DO; RVP Advice NOT TO DO |
| AV node ablation (pace-and-ablate) | Physiological pacing favored over RVP in LV dysfunction; LBBAP preferred over HBP to avoid ablation-induced threshold rise | ESC 2021 prioritizes CRT (<40% I, B; 40 to 49% IIa, C) and HBP with backup (IIb, C); ESC/EHRA 2025 favors CSP in both LVEF ≤40% and >40% | ESC 2021: HBP IIb, C<br>HRS 2023: 2b C-LD (LVEF ≤50%)<br>ESC/EHRA 2025: May be appropriate TO DO |
| PICM upgrade & BiV non-responders | Upgrade PICM to physiological pacing; assess pacing burden, LVEF, and symptoms before generator change | HRS 2023 retains BiV-CRT at 1 B-NR vs CSP 2a B-NR; ESC/EHRA 2025 advises incorporating existing leads for backup/MRI conditionality | HRS 2023: CRT 1 B-NR; CSP 2a B-NR<br>ESC/EHRA 2025: Advice TO DO (assessment); May be appropriate TO DO (upgrade) |
| HBP vs LBBAP selection, backup & follow-up | Centers should ideally offer HBP, LBBAP, and BiVP; backup lead advised for pacing-dependent HBP but usually not LBBAP | ESC/EHRA 2025 prefers LBBAP for AVNA, significant aortic valve disease, and infra-nodal AVB (note Table 2 discrepancy below) and HBP for tricuspid valve sparing | ESC 2021: HBP prog. I, C; backup IIa, C; q6 mo in-office IIa, C<br>HRS 2023: HBP backup 2b C-LD; 12-lead ECG 1 B-NR<br>ESC/EHRA 2025: Advice TO DO |
| HOT/LOT-CRT, SND & shared decision-making | Hybrid pacing for suboptimal CSP or BiVP ECG/clinical response; discuss novelty, limited RCTs, and alternatives | ESC/EHRA 2025 issues no consensus advice for sinus node dysfunction (SND) due to scarce data | ESC/EHRA 2025: HOT/LOT-CRT May be appropriate TO DO; SDM Advice TO DO<br>AUC 2025: CSP-CRT M(5 to 6) |

*Note on ESC/EHRA 2025 source discrepancy:* Table 2 lists "infra-nodal AV block" under HBP-preferred and "nodal AV block" under LBBAP-preferred, whereas the accompanying body text and verbatim `Advice: HBP vs. LBBAP` box state that in infra-nodal AV block "LBBAP is preferred over HBP."

**HRS/APHRS/LAHRS 2023 CRT vs CSP matrix** ([[sources/cardiac-physiologic-pacing-hrs-2023|HRS 2023 CPP]]):

| Scenario | CRT | CSP (HBP or LBBAP) |
| --- | --- | --- |
| LVEF ≤35%, LBBB, QRS ≥150 ms, NYHA II to IV on GDMT | **1 A** | 2a C-LD only if effective CRT cannot be achieved; otherwise 2b C-LD |
| LVEF ≤35%, LBBB, QRS 120 to 149 ms, NYHA II to IV | **1 A** (select, e.g. female); 2a B-R | No recommendation |
| LVEF ≤35%, non-LBBB, QRS ≥150 ms, NYHA III to IV | **2a A** | 2b C-LD if CRT cannot be achieved |
| LVEF ≤35%, non-LBBB, QRS ≥150 ms, NYHA II | 2b B-R | 2b C-LD |
| LVEF 36 to 50%, LBBB, QRS ≥150 ms, NYHA II to IV | None | 2b C-LD |
| Normal LVEF awaiting PPM, expected pacing ≥20 to 40% | 2b B-NR (BiV CRT is **3: No Benefit**) | 2b B-NR (LBBAP 2b even if infrequent) |
| LVEF 36 to 50% awaiting PPM, expected pacing ≥20 to 40% | 2a B-R | 2a B-NR |
| PICM with high-burden RVP | **1 B-NR** | 2a B-NR (revision to CSP) |
| AF with AV junction ablation, LVEF ≤50% | 2a B-R | HBP 2b C-LD; LBBAP 2b C-LD |

"Substantial" pacing is widened to **20 to 40%**; crossover from failed LV lead (up to 10%) to CSP is **2a C-LD** (CSP failure 10 to 40%). ([[sources/bradycardia-acc-aha-hrs-2018|ACC/AHA/HRS 2018]]; [[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021]]; [[sources/cardiac-physiologic-pacing-hrs-2023|HRS 2023 CPP]]; [[sources/icd-crt-auc-2025|ACC/AHA/HRS 2025 AUC]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

## Detailed Discussion

### CSP Taxonomy and Capture Criteria

Anatomical entities across the His-Purkinje axis ([[sources/csp-ehra-2023|EHRA 2023]]):

| Entity | Abbreviation | Lead Position | Potential-to-QRS |
| --- | --- | --- | --- |
| His bundle pacing | HBP | Tricuspid valve summit | ≥35 ms |
| Right bundle branch pacing | RBBP | Distal His region | <35 ms |
| Left bundle branch pacing | LBBP | Deep septum ~1 to 2 cm from His | 25 to 34 ms |
| Left fascicular pacing | LFP | Mid-septum 2 to 4 cm from His | <25 ms |
| Left ventricular septal pacing | LVSP | Deep septum, LV subendocardium | No CS capture |
| Left bundle branch area pacing | LBBAP | Umbrella: LBBP + LFP + LVSP | Variable |
| Deep septal pacing | DSP | Deep septum, not reaching LV subendocardium | No CS capture |

| Capture Distinction | Electrophysiological Hallmark | Practical Trade-offs | Sources |
| --- | --- | --- | --- |
| Selective (s-) vs nonselective (ns-) | s-: post-stimulus isoelectric latency across 12 leads (or discrete local EGM component separated from stimulus artifact in LBBP). ns-: pseudo-delta wave, immediate QRS onset. | For HBP, ns-HBP is preferred (backup capture, better sensing, equivalent LV synchrony). Roughly two-thirds of HBP are ns-HBP; LBBP, LFP, and RBBP are almost always ns- at working output. | [[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/lbbap-beginners-guide-hrs-2019\|HRS 2019]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| LBBP vs LVSP | LVSP captures left-sided working septal myocardium without direct conduction-system engagement. | LVSP is faster to implant (**38.13 ± 11.52 vs 53.52 ± 14.39 min; P < 0.001**) with better interventricular synchrony, but CS mapping shows LVSP reverses intrinsic lateral-to-posterior LV activation (all LBBP preserve it) and UHF-ECG confirms LBBP accelerates lateral-wall depolarization. | [[sources/lvsp-vs-lbbp-cepc-2022\|CEPC 2022]]; [[sources/lbbp-vs-lvsp-criteria-fcm-2022\|FCM 2022]]; [[sources/lvsp-vs-lbbp-dyssynchrony-hrs-2021\|HRS 2021]] |
| Admixture & diagnostic metrics | Published "LBBP" cohorts contain 10 to 40% LVSP (true LBB capture 60 to 90%). Paced QRS does not separate them. | Optimal Stim-LVAT varies **70 to 101 ms** across 15 studies, favoring within-patient metrics (ΔStim-LVAT, V6-V1 interpeak, validated multi-lead ECG score combining V6-RWPT, V6-V1, and aVL-RWPT). | [[sources/ecg-score-lbb-capture-europace-2023\|Europace 2023]]; [[sources/v6-v1-interpeak-europace-2022\|V6-V1 2022]] |

### Why LBBAP Emerged from HBP

The His bundle (~1 to 2 mm diameter) presents anatomical limits that motivated distal transseptal pacing ([[sources/lbbap-jacc-2019|JACC 2019]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]]):

| Comparison Metric | HBP | LBBAP | Key Caveat |
| --- | --- | --- | --- |
| Implant anatomy & thresholds | High/unstable thresholds in **5 to 10%**, small R waves, injury risk; His-SYNC failed to normalize QRS in nearly half of LBBB cases | Broad subendocardial target distal to block; lower stable thresholds, larger R waves, QRS **111.85 ± 10.77 vs 165.50 ± 17.80 ms** (RV apical) | **~36%** of LBBB patients retain intact Purkinje activation and may not benefit from LBBAP alone |
| Meta-analysis (15 studies, n=2,491) | Implant success **80.9%**; lead complications **4.3%** | Implant success **91.1%** (P<0.001); lead complications **1.1%** (P=0.003) | Observational pooling; no dislodgment difference vs RVP |
| Multicenter study (n=870; 849 at 6 mo) | Success **88%**; threshold 1.44 V (implant) to 1.59 V (6 mo); late >1 V rise **13.2%** (55/418); SAE **4.2%** | Success **95%** (P=0.002); threshold 0.69 V to 0.79 V (P<0.001); late >1 V rise **1.4%** (3/208); SAE **2.0%** (P=0.11) | Only RCT comparing HBP vs LBBAP is a 23-patient AVNA crossover trial (no LVEF difference) |

### Training, Device Setup, and Perioperative Care

| Domain | Operational Standard | Sources |
| --- | --- | --- |
| Learning curve | Plateaus after **30 to 50 cases** for HBP (87% success by 40 cases) and **~110 cases** for LBBP (success climbing up to **250 to 270 cases** in MELOS). | [[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/melos-lbbap-ehj-2022\|MELOS 2022]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| Recording setup | Dedicated EP system with 12-lead ECG plus filtered/unfiltered intracardiac EGMs (minimum leads I, II, III, V1, V5/V6). | [[sources/csp-ehra-2023\|EHRA 2023]] |
| Generator configurations | Standard PM/ICD/CRT serve (1) CSP anti-bradycardia pacing, (2) CSP-CRT, or (3) hybrid HOT-CRT / LOT-CRT. For PICM upgrades, DF-1 ICDs accept an LBBAP lead in the IS-1 port (cap DF-1 pace-sense pin); DF-4 systems require a DF-4/IS-1 generator or disabled shock ICD. | [[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| Perioperative safety (AHA 2024) | HBP leads carry higher perioperative threshold-elevation and microdislodgement risk than RV apical or LBBP leads; interrogate all CSP leads after RF catheter ablation near hardware. | [[sources/periop-cied-aha-2024\|AHA 2024]] |
| PICM definition | Affects **10 to 20%** of RVP recipients; typically LVEF decline to <40 to 50% or fall ≥10% from baseline due to chronic ventricular pacing. RV septal pacing offers no clinical advantage over RV apical pacing. | [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |

### Hemodynamics and Electrical Metrics

| Comparison | Electrical & Hemodynamic Effect | Notes | Sources |
| --- | --- | --- | --- |
| CSP vs RVP | HBP shortens QRS by **56 ms**, raises acute SBP by **+5 mmHg**, improves myocardial perfusion scintigraphy, and prevents 6-month GLS decline, LA enlargement, and systolic dispersion seen with RVP. | Electrical advantage established; large hard-outcome RCTs pending | [[sources/csp-jaccep-2023\|JACC EP 2023]] |
| CSP vs BVP-CRT | HBP-CRT yielded 60% greater acute SBP gain (**+4.6 mmHg, P=0.04**) and **26 ms** greater LVAT reduction when LBBB was corrected; LBBAP shortened QRS by **-11 ms (P=0.003)** and raised LV dP/dt by **+6%**. | HBP achieves faster biventricular activation; LBBAP is noninferior for LVAT without hemodynamic penalty from delayed RV activation | [[sources/csp-jaccep-2023\|JACC EP 2023]] |
| Anodal capture & ECG-belt | Anodal capture narrows QRS via RV septal myocardial capture without hemodynamic gain and worsens LVAT and LV dispersion. | Optimized LBBAP reduced global activation dispersion (SDAT) by **47%** despite only **16%** QRS narrowing | [[sources/csp-jaccep-2023\|JACC EP 2023]]; [[sources/crp-lbbap-jice-2023\|JICE 2023]] |

### Lead Design, Durability, and Registry Evidence

| Study / Topic | Sample & Design | Key Findings | Sources |
| --- | --- | --- | --- |
| MELOS registry | n=2,533, 14 European centers | Success **92.4%** (bradyarrhythmia) vs **82.2%** (HF); complications **11.7%** (8.3% transseptal-specific, 3.7% acute LV perforations without adverse sequelae); capture: **69.5%** fascicular, **21.5%** LV septal, **9%** proximal LBB. | [[sources/melos-lbbap-ehj-2022\|MELOS 2022]] |
| Lumenless vs stylet-driven (SDL) | Medtronic 3830 (4.1 Fr) vs Solia S60 (5.6 Fr); Belgian SDL registry n=353 | Lumenless resists retraction (bench 10-yr fracture 0.02%) but accepts no locking stylet; SDLs allow continuous pacing during rotation but risk helix retraction/fracture. SDL registry: **94.6%** success (73% true LBB, 14% potentials), volume-independent (93 to 100%, P=.75), 12-mo threshold 0.6 ± 0.4 V (n=67), perforation 2%, fistula 1.4%. | [[sources/stylet-lbbap-jce-2022\|SDL 2022]]; [[sources/lumenless-vs-stylet-leads-jcm-2024\|Leads 2024]] |
| Long-term bradycardia & durability | n=618 LBBP (2 yr); LIFE-LBBAP; TECSPAM | Thresholds flat (**0.65 to 0.69 V** at 2 yr), LBBB QRS **167 to 124 ms**, LVEF **48.8 to 58.1%**, yet selective capture fell **74.4% to 30.9%**. LIFE-LBBAP: **99.7%** mid-term lead survival (fracture 0.04 to 0.4%). TECSPAM: high early extraction safety (mean dwell only 2 yr). | [[sources/longterm-lbbap-circep-2021\|Circ EP 2021]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| LBBP vs RVP & TR | Preserved LVEF (18 mo); TR cohort (n=89) | LBBP narrowed QRS (**132 vs 178 ms**) with identical 18-mo clinical outcomes. Worsening TR ranged **11.1%** (long-term registry) to **32.6%** (n=89; predicted by septal entry ≤16.1 mm from septal leaflet; up to 33% cited in ESC/EHRA 2025). | [[sources/lbbp-vs-rvp-europace-2020\|Europace 2020]]; [[sources/tricuspid-regurgitation-lbbap-hrs-2023\|TR 2023]] |

Full LBBAP outcome details: [[concepts/LBBAP-Outcomes]].

### CSP vs Biventricular Pacing and Hybrid CRT

Detailed head-to-head trial analysis lives in [[concepts/CSP-vs-Biventricular-Pacing]]; hybrid pacing detail lives in [[concepts/LOT-CRT]].

| Study / Cohort | Design (n) | Headline Outcome | Sources |
| --- | --- | --- | --- |
| Observational CRT cohorts | JACC 2023 (n=1,778); I-CLAS (n=1,560); HFmrEF (n=1,004); Medicare (n=6,197 CSP vs 16,989 RVP) | Fewer HF hospitalizations without adjusted mortality benefit vs BVP; Medicare claims showed lower 6-mo mortality (HR 0.66) and HFH (HR 0.70) vs RVP | [[sources/CSP-CRT-Chen-JAMA-2026\|HeartSync 2026]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |
| Three-way & MRI-guided LBBP | Prospective (n=415); CMR scar (n=225) | True LBBP event-free **76.6%** vs LVSP **48.4%** vs BVP **43.6%**. Scar <10% predicted lower events (**6.9% vs 26.1%**) and LVEF normalization (**82.2% vs 25%**) | [[sources/lbbp-lvsp-crt-jaccep-2024\|JACC EP 2024]]; [[sources/mri-lbbap-hrs-2025\|MRI-LBBAP 2025]]; [[sources/scar-csp-jce-2023\|Scar 2023]] |
| 2026 RCTs (divergent) | HeartSync-LBBP (n=200); PhysioSync-HF (n=173); LEFT-BUNDLE-CRT (n=176) | HeartSync favored LBBP (death/HFH **8% vs 28%**, HR 0.26; 98% success). PhysioSync favored BiV (**OR 2.36**; 20% DSP). LEFT-BUNDLE-CRT missed 10% ITT noninferiority (**94.6% vs 89.7%**; high BiV crossover) | [[sources/CSP-CRT-Chen-JAMA-2026\|HeartSync 2026]]; [[sources/CSP-HF-JAMA-2026\|PhysioSync 2026]]; [[sources/left-bundle-crt-ehj-2026\|LEFT-BUNDLE-CRT 2026]] |
| Trial-only meta-analyses | 9 to 11 RCTs (n=976 to 1,201) | Null overall mortality/HFH effects; strict LBBP subgroups favor CSP | [[sources/CSP-CRT-Review-NatureSR-2026\|Nature SR 2026]]; [[sources/CSP-CRT-Europace-2026\|Europace 2026]]; [[sources/CSP-CRT-HRS-2026\|HRS 2026]] |
| Earlier small RCTs | LBBP-RESYNC (n=40); LEVEL-AT (n=70); HOPE-HF (n=167); STAY (n=70); HOT-CRT (n=100) | LBBP-RESYNC favored LBBP on LVEF (+5.6%, P=0.039); LEVEL-AT noninferior on LVAT; HOPE-HF improved QoL without peak VO₂ change; STAY favored CSP over RVP (LVEF diff -5.8%, HFH 5.1% vs 22.6%); HOT-CRT gained +12.4% vs +8.0% LVEF (P=0.02) | [[sources/csp-jaccep-2023\|JACC EP 2023]]; [[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025]] |

**Hybrid CRT (HOT-CRT and LOT-CRT):** HOT-CRT combines HBP with a CS LV lead (observational n=27: QRS 183 to 120 ms, LVEF 24 to 38%; [[sources/csp-jaccep-2023|JACC EP 2023]]). LOT-CRT combines LBBAP with a CS LV lead for wide QRS ≥171 ms, IVCD, or deep septal capture (10% of CSP-CRT candidates in HOT-CRT required LOT-CRT; CSPOT: 14.5% greater LV dP/dtmax and 20.8 ms shorter QRS; AV timing `PAV ≈ 0.56 × Ap–LBBs + 7.7 ms`). The 4.7-F OmniaSecure LBBA defibrillation lead achieved **96.8%** 12-month complication freedom ([[sources/leadr-lbbap-hrs-2025|LEADR 2025]]). Both hybrid modalities remain without randomized hard-outcome trials.

### Ongoing Landmark Trials

| Trial (Identifier) | Target n | Population & Comparison | Primary Follow-up / Focus |
| --- | --- | --- | --- |
| PROTECT-HF (`NCT05815745`) | 2,600 | CSP vs RVP | 48-month hard clinical outcomes |
| Left vs Left (`NCT05650658`) | 2,136 | HBP/LBBAP vs BVP | 66-month death + HFH |
| LEAP (`NCT04595487`) | 470 | LVSP vs RVP | Direct test of LVSP without LBB capture |
| PACE-FIB (`NCT05029570`) / RAFT P&A (`NCT06299514`) / ABACUS (`NCT06207383`) | Ongoing | AVNA (pace-and-ablate) CSP vs BiVP/RVP | Clinical outcomes in AF ablation |
| PROTECT UP (`NCT06052475`) / physio-VP AF (`NCT05367037`) / CONSYST-CRT 2 | 155+ / Ongoing | Upgrade in mild-moderate LV impairment; SND/AF; AVB + LVEF <40% | Filling guideline gaps |

(Sources: [[sources/csp-jaccep-2023|JACC EP 2023]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])

## Other Subtopics & Evidences

### Right Bundle Branch Pacing (RBBP)

Right bundle branch pacing (RBBP) is a right-sided CSP modality in which a lead positioned in the RV septal/His region directly captures the right bundle branch (RBB) rather than the proximal His bundle or left bundle transseptally. The paced wavefront travels **retrogradely up the RBB to the His bundle, across longitudinally dissociated His-LBB fibers, and anterogradely down the left bundle**, activating the LV via the conduction system later than HBP. It is absorbed into this master hub from the former standalone RBBP page. ([[sources/right-bundle-branch-pacing-hrs-2023|RBBP HRS 2023]])

**Prevalence and diagnostic criteria** (n=326 intended HBP implants excluding HV >55 ms and LBBB; [[sources/right-bundle-branch-pacing-hrs-2023|RBBP HRS 2023]]):

| Criterion | Performance |
| --- | --- |
| 1. Double QRS transition during threshold testing | More common <35 ms (22.6 to 50%) than ≥35 ms (3.5 to 8.2%); insufficiently specific |
| 2. Selective paced QRS differs from native conducted QRS | Sensitivity **64.1%**, specificity **91.1%** |
| **3. Stimulus-V6RWPT > potential-V6RWPT (Δ ≥10 ms)** | **Diagnostic standard:** Δ **17.8 ms** (RBBP) vs **0.5 ms** (HBP); **100% specificity**; 100% sensitivity when HBP+RBBP coexist |
| 4. Stimulus-sQRS > potential-QRS (Δ ≥10 ms) | Sensitivity **87.2%**, specificity **95.3%**, AUC **0.944** |
| 5. Small V6RWPT increase (<20 ms) with loss of capture | Sensitivity **70.5%**, specificity **94.8%**, AUC **0.888** |
| 6. Equal conduction-system and myocardial thresholds | Sensitivity **31.3%**, specificity **95.8%** |

| RBBP Feature | Value / Comparison vs HBP | Clinical Implication |
| --- | --- | --- |
| Prevalence & localization | **19.6% (64/326)** overall (**12.2% [40/326]** at working output 3.0 to 3.5 V/0.4 ms; 11.0% RBBP alone, 8.6% both, 80.4% HBP alone). Potential-to-QRS **<35 ms** predicted **90.6% (48/53)** RBBP (vs 5.6% [16/273] if ≥35 ms). | Cut-off imperfect: 9.4% of <35 ms still had HBP at some output; 2.6% of ≥35 ms had RBBP at working output |
| ECG & capture physiology | ns-HBP to ns-RBBP prolongs V6RWPT by **11.6 ± 4.3 ms** and QRS by **10.5 ± 5.4 ms** (smaller r / deeper S in V1 to V3, pronounced pseudo-delta wave). | Selective RBBP appears only near threshold; at working output RBBP is always nonselective (ample surrounding myocardium). Latency difference reflects LBB-RBB conduction delay (5 to 20 ms). In complete RBBB, s-RBBP mimics HBP QRS with long latency |
| Sensing & thresholds | Sensing acute **5.6 (3.6 to 8) vs 3.2 (2.3 to 5) mV** and chronic **5.6 (4 to 12.5) vs 3.2 (2 to 5.6) mV** (no undersensing). Thresholds equivalent (acute 1.3 vs 1.1 V; chronic 0.8 vs 0.8 V). | No RBBP patient had >3 V threshold rise or revision (vs 5.6% and 3.9% in HBP; NS). Obligatory myocardial backup capture at working output |
| Outcomes & niche | ΔLVEF **+2% vs +1%**, ΔLVEDD **-3 vs -1 mm**, 3-year mortality **28.6% vs 23.2% (P=.28)** (underpowered, elderly). | No transseptal access (easier extraction, leadless potential), but **cannot correct LBBB** (QRS usually <150 ms). Proposed niche: **dual-branch pacing (RBBP + LBBP)** or RBBP + CS pacing in AF |

### Conduction-System Antitachycardia Pacing

| Modality | Preclinical Model | Termination & Safety vs RV ATP | Status |
| --- | --- | --- | --- |
| His ATP | Canine ischemia-reperfusion | Similar termination (**23/64 vs 25/64**); reduced VT acceleration (**6 vs 14, P=0.05**) and VF degeneration (**1 vs 7, P=0.02**) | Preclinical only ([[sources/his-atp-vt-jce-2023\|His ATP 2023]]) |
| LBBA ATP | Canine ischemia-reperfusion | Higher termination (**70.2% vs 47.3%**, RR 1.44) without excess acceleration/VF | Preclinical only ([[sources/lbbap-atp-jaccep-2026\|LBBA ATP 2026]]) |

## Knowledge Gaps

- **Necessity of true conduction-system capture:** Prospective CRT data favor LBBP over LVSP, yet LOT-CRT deep septal substudies and acute bradycardia cohorts show comparable surrogates; **LEAP** directly tests LVSP vs RVP. ([[sources/csp-ehra-2023|EHRA 2023]]; [[sources/lbbp-lvsp-crt-jaccep-2024|JACC EP 2024]]; [[sources/lot-crt-hrs-2025|LOT-CRT 2025]])
- **No agreed electrical success metric:** QRS duration, QRS area, LVAT, and SDAT rank pacing states inconsistently (anodal capture shortens QRS while worsening LVAT/dispersion; selective LBBP yields the longest QRS). ([[sources/crp-lbbap-jice-2023|JICE 2023]]; [[sources/lbbp-vs-lvsp-criteria-jaccep-2021|JACC EP 2021]]; [[sources/qrs-area-crt-jcm-2021|QRS Area 2021]])
- **Lead type and long-dwell extraction:** SDL registries showed volume-independent success only among experienced operators with higher perforation/fistula rates than lumenless series (differing definitions), while long-term deep-septal extraction beyond ~2 years lacks systematic evidence. ([[sources/stylet-lbbap-jce-2022|SDL 2022]]; [[sources/lumenless-vs-stylet-leads-jcm-2024|Leads 2024]]; [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])
- **Electrical superiority vs hard bradycardia outcomes:** Preserved-LVEF registries confirm flat thresholds and narrow QRS without yet proving reduced PICM, HFH, or mortality over RVP. ([[sources/longterm-lbbap-circep-2021|Circ EP 2021]]; [[sources/lbbp-vs-rvp-europace-2020|Europace 2020]])
- **RBBP validation and equivalence:** The ΔV6RWPT ≥10 ms cutoff lacks direct retrograde His/RBB recordings, was derived and tested in the same 326 non-LBBB patients without external validation or confidence intervals (double transition in only 28 patients; partial circularity for the remaining 36), and outcomes are unadjusted; whether selective vs nonselective RBBP differs or dual-branch RBBP + LBBP helps is untested. ([[sources/right-bundle-branch-pacing-hrs-2023|RBBP HRS 2023]])
- **Proarrhythmia, ATP, and ungraded populations:** Rare post-LBBAP/LOT-CRT VF/VT storm lacks quantified incidence ([[sources/lot-crt-vt-ane-2026|ANE 2026]]); His vs LBBA ATP rest on separate small canine experiments; and scarce data prevented ESC/EHRA 2025 advice for SND, non-LBBB CRT, HFmrEF without pacing need, children/CHD, genetic cardiomyopathies, and cardiac sarcoidosis. ([[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025]])
- **Head-to-head CSP vs BiV-CRT trial divergences:** Contrasting results across HeartSync-LBBP, PhysioSync-HF, and LEFT-BUNDLE-CRT are analyzed in [[concepts/CSP-vs-Biventricular-Pacing]].

## Related Topics & Sources

### Related Topics
- Spokes: [[concepts/His-Bundle-Pacing]] · [[concepts/Left-Bundle-Branch-Area-Pacing]] · [[concepts/LBBAP-Capture-Criteria]] · [[concepts/LBBAP-Implantation-Technique]] · [[concepts/LBBAP-Outcomes]] · [[concepts/CSP-vs-Biventricular-Pacing]] · [[concepts/LOT-CRT]]
- Related to [[concepts/Cardiac-Resynchronization-Therapy]] (parent resynchronization hub)
- Related to [[concepts/Periprocedural-CIED-Management]] (perioperative threshold/dislodgement and RF ablation interrogation)
- Related to [[entities/Heart-Failure]] (CSP-CRT, HOT-CRT, and LOT-CRT indications)
- Related to [[entities/Atrial-Fibrillation]] (AV junction ablation; LBBAP preferred over HBP)
- Related to [[entities/CRT-Devices]] (RBBP cannot correct LBBB; DF-1/DF-4 upgrade compatibility)

### Sources
- [[sources/bradycardia-acc-aha-hrs-2018]]
- [[sources/Cardiac-Pacing-Cardiac-EHJ-2021]]
- [[sources/cardiac-physiologic-pacing-hrs-2023]]
- [[sources/csp-ehra-2023]]
- [[sources/csp-jaccep-2023]]
- [[sources/Indications-Conduction-System-Europace-2025]]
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
