---
dg-publish: true
title: "AAV Gene Delivery"
tags: [gene-therapy, viral-vectors, cardiac-delivery, channelopathies, gene-editing, source-sink, mosaicism]
last_updated: 2026-12-26
aliases: ["AAV", "Gene Therapy Transduction Threshold", "Cardiac Viral Delivery"]
summary: "Dominant cardiac gene-therapy vector platform (~4.7 kb ceiling; AAV9 in 92% of studies), encompassing serotypes, delivery routes, source-sink transduction thresholds (~30–50% arrhythmia vs >70% structural), immunogenicity, and 2025 AAV safety fatalities."
---

# AAV Gene Delivery

## Introduction

Adeno-associated virus (AAV) vectors are non-integrating, replication-deficient viral vectors dominating cardiac gene therapy (AAV9 used in 92% of arrhythmia studies, 88% in small animals) ([[sources/aav-gene-therapy-arrhythmia-hr-2024|AAV HR 2024]], rating: medium). Key translational constraints include the **~4.7 kb packaging ceiling**, immunogenicity blocking re-dosing, cell-type transduction thresholds (~30–50% for arrhythmias vs >70% for structural repair), and high-dose complement/hepatic toxicity ([[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Platform selection (ACC 2026) | Use **LNP** (re-dosable, lower immunogenicity, non-viral) for hepatic targets (ATTR-CM, lipids) and **AAV** for direct myocardial targets until non-viral cardiac LNPs mature | Four high-dose (>1×10¹⁴ vg/kg) AAV fatalities in 2025 reinforce dose reduction, capsid engineering, and optimized immunomodulation | ACC 2026: Scientific statement (no formal COR/LOE) |
| Regulatory follow-up | FDA mandates **15-year minimum long-term follow-up** for human gene therapies to monitor rare integration, malignancy, and delayed toxicity | Active cardiac AAV trials exclude neutralizing-antibody-positive patients and enroll below high-dose ceilings (2.0–6.0×10¹³ vg/kg in *PKP2*) | Regulatory standard (no ACC/AHA COR/LOE) |

Sources: [[sources/gene-editing-acc-2026|ACC 2026 Gene Editing]] (very high), [[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]] (high), [[sources/aav-gene-therapy-arrhythmia-hr-2024|AAV HR 2024]] (medium).

## Detailed Discussion

### Capsids, Cargo Ceiling, and Delivery Routes

| Feature / Platform | Key Properties & Advantages | Limitations / Examples |
| --- | --- | --- |
| Cargo ceiling (~4.7 kb) | Fits *CASQ2*, *PKP2*, *TMEM43*, *LAMP2B*, *GAA* | Excludes *RYR2* (~15 kb) and *SCN5A* (~6 kb); requires dual/split vectors, mini-genes, or pathway workarounds (MOG1, *CASQ2* for CPVT1) |
| AAV9 / AAV2i8 / AAVMYO | AAV9 standard cardiotropic; AAV2i8 cuts liver uptake; AAVMYO improves striated-muscle homogeneity | Human myocardium tropism less efficient than mouse; neutralizing antibodies block re-dosing |
| Non-viral (LNP / naked mRNA) | Re-dosable, no viral genome, low immunogenicity | EPICCURE VEGF-A mRNA safe; *TBX18* mRNA works locally; systemic cardiomyocyte LNP unresolved |
| IV vs intracoronary vs intramyocardial | IV least invasive; intracoronary higher cardiac ratio; intramyocardial highest precision | No head-to-head RCT; IV causes heavy liver exposure; CAD impairs intracoronary spread |

### Transduction Thresholds and Source-Sink Electrophysiology

Absorbing prior Gene Therapy Transduction Threshold modeling, no vector reaches 100% of cardiomyocytes, making minimum effective fraction decisive ([[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]]):

| Endpoint / Model | Minimum Corrected Fraction | Biophysical Mechanism |
| --- | --- | --- |
| 1-D / 2-D / 3-D triggered activity | **30–50%** (1-D) / **30–40%** (2-D, 3-D) | Electrotonic sink across ~11 gap-junction neighbors (~70–80 cells needed to fire 1-D; ~7–8k 2-D; ~700–800k 3-D) |
| CPVT / *CASQ2*-D307H mice | 40–66% (**>33%** abolishes arrhythmia) | Lower rates still stop sustained VT |
| LQT3 base editing / LQT1 SupRep / SQT1 / LQT2 model | **20%** / **~30%** / **47%** / **~10%** (3-D model) | Partial biochemical correction suppresses whole-tissue triggers |
| Structural cardiomyopathy (DMD, ARVC) | **>70%** | Per-cell mechanical repair required; mosaicism causes necrosis/fibrosis and neoantigens |

**Proarrhythmic clustering hazard:** Patchy, clustered (3×3 or 5×5) correction of APD-altering targets **increases APD dispersion** and can *create* reentry; fibrosis and reduced gap-junction coupling raise the required threshold toward structural levels ([[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]]; [[sources/gene-editing-cv-tcm-2025|TCM 2025]], medium).

### Human Cardiac AAV Benchmarks and Meta-Analysis

| Study / Program | Cohort & Dose | Key Efficacy | Key Safety Signal |
| --- | --- | --- | --- |
| Meta-analysis (26 preclinical studies) | Search to Jan 2024 | AF inducibility **−81% (OR 0.19)**; VA **−94% (OR 0.06)** (inherited −96%, acquired −89%) | **0 negative studies** (severe publication bias) |
| **Danon RP-A501** (rAAV9-*LAMP2B*) | n=7 males; 6.7×10¹³ or 1.1×10¹⁴ gc/kg; 3-drug IS | 7/7 alive 4.5 y; LVMi −23%, TnI −84%, NP −57%; sustained DNA/RNA (adult non-dividing) | Grade 4 complement-mediated **TMA** (high dose, LVEF 32% → transplant); glucocorticoid myopathy; **1 Phase 2 death (2025)** |
| **Pompe GC301** (rAAV9-*coGAA*) | n=4 infants; 1.2×10¹⁴ vg/kg + prednisolone | 3/4 alive 52 wk; normal HINE in 2; CNS transduction; **0 anti-GAA antibodies** | Pneumonia transient loss of activity; persistent anti-AAV9 IgG blocks re-dosing |
| **DMD/LGMD AAVrh74 & CRISPR** | High-dose (>1×10¹⁴ vg/kg) | Minimal durable dystrophin in early CRISPR-Cas12 | Innate immune fatality (day 8) + **3 acute liver failure deaths (2025)** |

Sources: [[sources/aav9-danon-nejm-2025|Danon NEJM 2025]] (high), [[sources/aav9-pompe-nejm-2025|Pompe NEJM 2025]] (high), [[sources/gene-editing-acc-2026|ACC 2026]], [[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]].

## Other Subtopics & Evidences

- **Active 2026 clinical pipeline (5 programs):** Three *PKP2*-ARVC trials (`NCT05885412`, `NCT06228924`, `NCT06109181`), AAV8-*CASQ2* for *RYR2*-CPVT1 (`NCT07148089`), and non-viral *PLN* p.R14del siRNA (`NCT07241104`, PULSE). Earlier preclinical target catalog also included 7 AF targets (*SERCA2a*, *TASK-1*, *NLRP3*, miR-27b, *IGF1*, *Myl4*, *SIRT3*), 4 acquired VA targets (*TBX5*, dystrophin CRISPRa, adiponectin, *SERCA2a*), and *PRKAG2*/*GJA1-20k*/*BAG5* ([[sources/aav-gene-therapy-arrhythmia-hr-2024|AAV HR 2024]]).

## Knowledge Gaps

- **No route RCT & unmeasured human transduction:** IV vs intracoronary lacks head-to-head human data; transduction thresholds rely on inferred silencing in small animals rather than human histology.
- **Pediatric dilution vs immunity catch-22:** Infant cardiomyocyte growth dilutes episomes while anti-AAV9 antibodies block re-dosing.
- **Differential transgene immunity:** Why *LAMP2B* provoked binding antibodies while *GAA* triggered tolerance remains unexplained; fibrosis reversibility and uncontrollable dispersed vs clustered delivery remain open.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Gene-Therapy-in-Arrhythmia]] · [[concepts/SupRep-Therapy]] · [[concepts/Gene-Silencing-Therapy]] · [[concepts/Cardiac-Gene-Editing]]
- [[concepts/Danon-Disease]] · [[concepts/Pompe-Disease]] · [[concepts/Arrhythmogenic-Cardiomyopathy]] · [[concepts/Epigenetics-Cardiac-Arrhythmia]]
- [[entities/CPVT]] · [[entities/Long-QT-Syndrome]] · [[entities/Brugada-Syndrome]] · [[entities/PKP2]] · [[entities/RYR2]] · [[entities/SCN5A]] · [[entities/CPVT|CASQ2]]

### Sources
- [[sources/gene-editing-acc-2026]]
- [[sources/gene-therapy-arrhythmia-cjca-2026]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/gene-editing-cv-tcm-2025]]
- [[sources/aav-gene-therapy-arrhythmia-hr-2024]]
- [[sources/aav9-pompe-nejm-2025]]
- [[sources/aav9-danon-nejm-2025]]
