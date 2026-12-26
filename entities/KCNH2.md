---
dg-publish: true
title: "KCNH2 (hERG)"
tags: [genetics, ion-channels, channelopathies, potassium-channel, long-qt-syndrome, short-qt-syndrome, KCNH2, hERG]
last_updated: 2026-12-26
aliases: ["hERG", "Kv11.1", "LQT2 Gene", "SQTS1 Gene"]
summary: "Encodes the Kv11.1 (hERG) alpha-subunit of the rapid delayed rectifier potassium channel (IKr); loss-of-function causes LQT2, whereas gain-of-function causes SQTS1 where sotalol and amiodarone fail."
---

# KCNH2 (hERG)

## Introduction

*KCNH2* (chromosome 7q35–q36, also known as hERG) encodes the K<sub>v</sub>11.1 alpha-subunit of the rapid delayed rectifier potassium channel (I<sub>Kr</sub>), the primary target of drug-induced torsades de pointes ([[sources/channelopathies-jaha-2025|Channelopathies JAHA 2025]], rating: high). Loss-of-function causes LQT2 (the second most common LQTS subtype), whereas gain-of-function causes SQTS1, where standard I<sub>Kr</sub> blockers such as sotalol and amiodarone fail ([[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022]], rating: very high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Gene-disease validity and testing | EHRA/HRS/APHRS/LAHRS 2022 and ClinGen classify *KCNH2* as Definitive for both LQTS and SQTS; include *KCNH2* (with CNVs) in high-probability LQTS (Schwartz ≥3.5), SQTS (score >4), and selected acquired LQTS (<40 y, baseline QTc >440/450 ms, TdP) | • Also listed among secondary AF genes in the 2022 consensus<br>• No dedicated HK IMACE guideline | EHRA/HRS/APHRS/LAHRS 2022: Should do (LQTS/SQTS/aLQTS); ESC 2022: Class I (suspected LQTS/SQTS) |
| Phenotype-directed therapy | LQT2 uses nonselective beta-blockers, K⁺ maintenance, auditory trigger removal, and off-label mexiletine in select high-risk cases; SQTS1 uses ICD post-arrest and quinidine/hydroquinidine | • Sotalol and amiodarone are ineffective in SQTS1 due to inactivation-linked drug-binding loss<br>• Continue beta-blockers postpartum in LQT2 | ESC 2022: Class I (LQTS BB, SQTS secondary ICD), Class IIb (SQTS quinidine) |

Sources: [[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022 Genetic Testing]] (very high), [[sources/VA-SCD-ESC-2022|ESC 2022 VA/SCD]] (very high).

## Detailed Discussion

### Bidirectional *KCNH2* Phenotypes and Pharmacology

| Phenotype | Direction / Share | Clinical & Trigger Profile | Key Therapeutic Caveat |
| --- | --- | --- | --- |
| [[entities/Long-QT-Syndrome\|LQT2]] | LOF; 30–45% of genotype+ LQTS (25–30% older series) | Bifid/notched T waves; auditory, emotional, and postpartum triggers; SAE 0.3–0.7%/yr, CE 0.8–1.8%/yr (peak ages 30–39 y); transmembrane pore/S6 variants highest risk | Estrogen inhibits I<sub>Kr</sub> (adult female vulnerability); maintain K⁺; mexiletine reduces QTc via I<sub>NaL</sub> block; lumacaftor in Phase II (`NCT04581408`) for trafficking rescue |
| [[entities/Short-QT-Syndrome\|SQTS1]] | GOF; <10% of SQTS (most common SQTS subtype) | QTc ≤360 ms (+ criteria); later arrhythmia onset, frequent AF | Quinidine/hydroquinidine effective; **sotalol and amiodarone ineffective** (N588K disrupts C-type inactivation and F656/Y652 binding: d-sotalol IC50 ↑20× vs quinidine ↑5.8× vs disopyramide ↑1.5×; N588K+S631A abolishes disopyramide block) |
| BrS / ERS overlap | Rare GOF (e.g., p.V392I in ERS) | I<sub>to</sub> interaction producing J-wave overlap | Requires phenotypic context before prescribing |

Sources: [[sources/lqts-jaccep-2022|LQTS JACCEP 2022]] (high), [[sources/channelopathies-jaha-2025|JAHA 2025]], and [[sources/Gene-Pharmacological-EBioMed-2024|EBioMed 2024]] (low, narrative review of heterologous expression and hiPSC-CM studies).

### Intragenic Modifier (*KCNH2*-K897T)

Common coding variant *KCNH2*-K897T (p.Lys897Thr) converts asymptomatic latent LQT2 (in trans with p.A1116V) into symptomatic disease with cardiac arrest, prolongs maximal-exercise QTc in Finnish *KCNQ1*-G589D (LQT1) carriers, and elevates post-AMI life-threatening arrhythmia risk; paradoxically, in isolation it associates with shorter population QTc in most European cohorts ([[sources/modifier-genes-scd-ehj-2018|Modifier Genes EHJ 2018]], rating: high).

### Preclinical Gene Therapy Modalities

| Strategy | Construct | Preclinical Outcome | Critical Safety Limit |
| --- | --- | --- | --- |
| LQT2 [[concepts/SupRep-Therapy\|SupRep]] | AAV9 shRNA + shRNA-resistant wild-type *KCNH2* cDNA | Normalized QTc (470→414 ms), APD90 (519→424 ms), beta-adrenergic shortening; suppressed EADs/TdP in rabbits | Requires precise knockdown-to-replacement balance |
| SQTS1 silencing-only | shRNA against *KCNH2*-N588K (no replacement) | Prolonged QTc (283→333 ms); TdP inducibility dropped 5/7→1/8 in transgenic rabbits | Over-silencing risks iatrogenic LQT2 |
| AF dominant-negative | Adenoviral *KCNH2*-G628S (porcine AF) | Prolonged atrial APD; AF relative risk 0.44 | Transient (~21 days) expression; not clinically viable |

Source: [[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]] (high).

## Other Subtopics & Evidences

- **Pharmacological chaperone rescue:** Many LQT2 mutations cause ER retention rather than gating failure; lumacaftor rescued misfolded K<sub>v</sub>11.1 trafficking in hiPSC-CMs and is under evaluation in Phase II (`NCT04581408`) ([[sources/channelopathies-jaha-2025|JAHA 2025]]).

## Knowledge Gaps

- **Direction-of-effect prescribing hazard:** A novel *KCNH2* VUS cannot be treated safely without knowing whether it causes LOF (LQT2) or GOF (SQTS1).
- **SQTS1 silencing window:** Minimum safe knockdown without inducing iatrogenic LQT2 is undefined in humans.
- **Transient AF gene therapy:** No durable, non-toxic vector exists for atrial *KCNH2* modulation.

## Related Topics & Sources

### Related Topics
- [[concepts/Channelopathies]] · [[concepts/Cardiogenetics]]
- [[entities/Long-QT-Syndrome]] · [[entities/Short-QT-Syndrome]] · [[entities/Brugada-Syndrome]] · [[entities/Early-Repolarization-Syndrome]]
- [[concepts/Cardiac-Action-Potential]] · [[concepts/Cardiac-Repolarization]] · [[concepts/Torsades-de-Pointes]]
- [[concepts/Modifier-Genes]] · [[concepts/SupRep-Therapy]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/Gene-Silencing-Therapy]] · [[concepts/iPSC-Derived-Cardiomyocytes]]

### Sources
- [[sources/Rhythm-Rhythm-Asia-Europace-2022]]
- [[sources/VA-SCD-ESC-2022]]
- [[sources/channelopathies-jaha-2025]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/modifier-genes-scd-ehj-2018]]
- [[sources/lqts-jaccep-2022]]
- [[sources/Gene-Pharmacological-EBioMed-2024]]
