---
dg-publish: true
title: "Gene Therapy in Arrhythmia"
tags: [gene-therapy, arrhythmia, channelopathies, AAV, gene-editing, gene-silencing, inherited-arrhythmias, precision-medicine]
last_updated: 2026-12-26
aliases: ["Biological Pacemaker", "Cardiac Arrhythmia Gene Therapy"]
summary: "Nucleic-acid therapeutics (gene replacement, RNA silencing, SupRep, and DNA editing) targeting monogenic arrhythmia causes across five active Phase I/Ib human trials (PKP2, RYR2-CPVT1, PLN) plus preclinical biological pacemakers."
---

# Gene Therapy in Arrhythmia

## Introduction

Gene therapy in arrhythmia delivers nucleic-acid therapeutics to replace, silence, or edit causal genes in cardiomyocytes rather than merely suppressing electrical triggers with drugs or ICDs ([[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]], rating: high). Five human Phase I/Ib programs are active across *PKP2*-ARVC, *RYR2*-CPVT1, and *PLN* p.R14del cardiomyopathy, constrained primarily by AAV cargo limits (~4.5–4.7 kb) and vector safety ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]], rating: high).

- **Platform spokes:** [[concepts/AAV-Gene-Delivery|AAV Gene Delivery]] (serotypes, delivery routes, and transduction thresholds), [[concepts/Gene-Silencing-Therapy|Gene Silencing Therapy]] (ASOs, siRNA, shRNA, CRISPRi), [[concepts/SupRep-Therapy|SupRep Therapy]] (mutation-agnostic suppression-replacement), and [[concepts/Cardiac-Gene-Editing|Cardiac Gene Editing]] (CRISPR/base/prime editing and ACC 2026 governance).
- **Adjacent therapeutics and models:** [[concepts/Lipid-Gene-Therapy|Lipid Gene Therapy]], [[concepts/ANGPTL3-Inhibition|CTX310]], [[concepts/TTR-Silencer-and-Editing-Therapy|Nexiguran Ziclumeran]], and [[concepts/iPSC-Derived-Cardiomyocytes|iPSC-Derived Cardiomyocytes]].

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Clinical positioning & risk-benefit | Investigational only; ACC 2026 frames cardiovascular gene therapy/editing around severe unmet need, monogenic/hepatic targets, LNP (liver) vs AAV (cardiac), and mandatory 15-year FDA safety follow-up | Germline editing prohibited; somatic arrhythmia trials remain Phase I/Ib safety-first cohorts competing with effective ICD/drug standards | ACC 2026: Scientific statement (no formal COR/LOE) |
| Genetic prerequisites | EHRA/HRS/APHRS/LAHRS 2022 highlights gene replacement for recessive loss (*CASQ2*/TKOS), RNAi/editing for dominant variants, and mutation-agnostic SupRep for heterogeneous channelopathies | Only ~1% of eligible CVD patients receive guideline-recommended genetic testing, limiting equitable trial enrollment | EHRA/HRS/APHRS/LAHRS 2022: Future-direction commentary (no COR/LOE) |

Sources: [[sources/gene-editing-acc-2026|ACC 2026 Gene Editing]] (very high), [[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]] (high), [[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022]] (very high).

## Detailed Discussion

### Three Core Modalities and Active Clinical Landscape

Standard AAV capacity (~4.5–4.7 kb) accommodates small replacement targets (*PKP2*, *CASQ2*, *TMEM43*) but excludes *RYR2* (~15 kb) and *SCN5A* (~6 kb), dictating silencing, editing, or pathway workarounds ([[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]]). Partial correction (**~30–50%**) suppresses arrhythmia triggers via electrotonic coupling, versus **>70%** for structural repair (see [[concepts/AAV-Gene-Delivery|AAV Gene Delivery]]).

| Disease | Gene(s) | Modality | Furthest Stage | Key Finding / Trial |
| --- | --- | --- | --- | --- |
| ***PKP2*-ARVC** | *PKP2* (~40%) | AAV replacement | **3 Phase I trials** | `NCT05885412` (AAVrh74), `NCT06228924` (AAV9), `NCT06109181` (AAVrh10); 2.0–6.0×10¹³ vg/kg |
| **CPVT1** | *RYR2* (~70%) | Pathway AAV (*CASQ2*) / silencing | **Phase Ib** | `NCT07148089` (AAV8-*CASQ2*, adults then ages 7–17, day-180 EST score) |
| ***PLN*-CM** | *PLN* p.R14del | SC siRNA (non-viral) | **Phase I** | `NCT07241104` (PULSE); sole re-dosable non-viral arrhythmia program |
| **CPVT2** | *CASQ2* (~5%) | Replacement | Preclinical | AAV9-*CASQ2* protects ≥12 mo; >33% transduction abolishes VT (dimerization-null rescued; polymerization poison-peptides untested) |
| **LQT1 / LQT2** | *KCNQ1*, *KCNH2* | [[concepts/SupRep-Therapy\|SupRep]] | Preclinical (rabbit/hiPSC) | Single construct covers 4 LQT1 variants; ~30% knockdown normalizes QT |
| **LQT3** | *SCN5A* | Dual-AAV base editing | Preclinical | ABE8e-SpRY (54% editing; 20% prevents VT without normalizing QT) |
| **SQT1** | *KCNH2* (GOF) | Silencing / SupRep | Preclinical (rabbit) | 60% mutant silencing recovers QTc and dispersion |
| **Calmodulinopathy** | *CALM1–3* | Universal SupRep / ASO / CRISPRi | Preclinical | 3-shRNA SupRep covers all 3 genes; ASO >85% silencing lasts 4 wk |
| **Brugada / Post-MI VT / AF** | *SCN5A* / acquired | MOG1, *SCN10A*-short, *KCNH2*-G628S, TASK-1 | Preclinical | No human trials; atrial-specific delivery unsolved |

### Safety Signals Across Cardiac AAV Programs (2025)

Four deaths occurred in 2025 across high-dose (>1×10¹⁴ vg/kg) AAV programs: one death in Rocket Pharmaceuticals' pivotal Phase 2 RP-A501 Danon trial (potentially linked to added C3-inhibitor immunosuppression) and three FDA-disclosed acute liver failure deaths with Sarepta AAVrh74 therapies (DMD/LGMD) ([[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]]). Earlier Danon RP-A501 Phase 1 data showed grade 4 complement-mediated thrombotic microangiopathy (TMA), glucocorticoid myopathy, and opportunistic infection, while Pompe GC301 demonstrated episomal stability in non-dividing cells versus infant growth dilution ([[sources/aav9-danon-nejm-2025|Danon NEJM 2025]], high; [[sources/aav9-pompe-nejm-2025|Pompe NEJM 2025]], high).

### Preclinical Biological Pacemakers

Absorbing prior Biological Pacemaker content, somatic reprogramming seeks autonomically responsive, electrode-free pacing alternatives to electronic pacemakers (all preclinical, no human trials) ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]]):

| Strategy | Construct / Model | Key Preclinical Result & Safety Barrier |
| --- | --- | --- |
| *TBX18* viral / mRNA | iSAN reprogramming (guinea pig / porcine AV block) | 5/7 guinea pigs ~154 bpm (8 wk); modified mRNA achieved rate-adaptive pacing (R=0.67, 28 d, no immune response); peak exercise rate >120 bpm unproven |
| I<sub>K1</sub> suppression | Dominant-negative `Kir2.1AAA` | Spontaneous depolarization, but prolongs APD and repolarization dispersion (proarrhythmic window undefined) |
| HCN engineering / hiPSC-SAN / optogenetics | *HCN2* canine / hiPSC-SAN rat / channelrhodopsin | Autonomic responsiveness achieved; canine rates below physiologic exercise targets; 5–10 y from first-in-human |

## Other Subtopics & Evidences

- **Publication bias warning:** In a systematic review of 26 AAV arrhythmia studies, **zero reported failure**, making the pooled OR 0.06 for VA inducibility likely overstated ([[sources/aav-gene-therapy-arrhythmia-hr-2024|AAV HR 2024]], medium).

## Knowledge Gaps

- **Late enrollment & unmeasured thresholds:** *PKP2* trials require existing ICDs (advanced substrate where mouse models still kept arrhythmias), and many studies inferred 30–50% transduction without direct cell counting.
- **Trigger vs reentry trade-off & CRDS safety:** Patchy APD-altering correction may create reentry; *RYR2* silencing trials (`NCT07148089`) do not screen for iatrogenic loss-of-function CRDS.
- **Pediatric durability & *PLN* p.R14del polarity:** Episomal dilution plus neutralizing immunity block re-dosing in children; *PLN* gain- vs loss-of-function mechanism remains debated.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/Gene-Silencing-Therapy]] · [[concepts/SupRep-Therapy]] · [[concepts/Cardiac-Gene-Editing]]
- [[entities/CPVT]] · [[entities/PKP2]] · [[entities/NDLVC]] · [[entities/Long-QT-Syndrome]] · [[entities/Short-QT-Syndrome]] · [[entities/Brugada-Syndrome]] · [[entities/SCN5A]] · [[entities/RYR2]] · [[concepts/Calmodulinopathy]]
- [[concepts/Danon-Disease]] · [[concepts/Pompe-Disease]] · [[entities/ICD]] · [[concepts/Left-Cardiac-Sympathetic-Denervation]] · [[concepts/Permanent-Pacing-Indications]] · [[concepts/Arrhythmogenic-Cardiomyopathy]]

### Sources
- [[sources/gene-therapy-arrhythmia-cjca-2026]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/aav-gene-therapy-arrhythmia-hr-2024]]
- [[sources/gene-editing-cv-tcm-2025]]
- [[sources/gene-editing-acc-2026]]
- [[sources/aav9-danon-nejm-2025]]
- [[sources/aav9-pompe-nejm-2025]]
- [[sources/calm-fcvm-2018]]
- [[sources/DCM-Lancet-2023]]
- [[sources/Rhythm-Rhythm-Asia-Europace-2022]]
