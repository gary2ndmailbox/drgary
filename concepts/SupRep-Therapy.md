---
dg-publish: true
title: "Suppression-and-Replacement (SupRep) Therapy"
tags: [gene-therapy, channelopathies, LQTS, precision-medicine]
last_updated: 2026-12-26
aliases: ["SupRep", "SupRep Therapy", "Suppression-Replacement Gene Therapy"]
summary: "Mutation-agnostic hybrid gene therapy pairing shRNA suppression of endogenous alleles with shRNA-immune wild-type cDNA replacement; normalizes QT and APD across preclinical LQT1, LQT2, and universal CALM1–3 calmodulinopathy models."
---

# Suppression-and-Replacement (SupRep) Therapy

## Introduction

Suppression-and-replacement (SupRep) therapy is a mutation-agnostic gene therapy strategy that silences endogenous alleles via shRNA while simultaneously delivering an shRNA-immune (`shIMM`) wild-type cDNA replacement ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]], rating: high). Designed to overcome the hundreds of rare variants in *KCNQ1*, *KCNH2*, and *CALM1–3*, SupRep remains preclinical with no human trials yet ([[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Clinical readiness | Preclinical proof-of-concept only; EHRA/HRS/APHRS/LAHRS 2022 notes SupRep as a promising mutation-agnostic future strategy for dominant-negative channelopathies | Human suppression-to-replacement stoichiometry, cardiac-specific promoter safety, and arrhythmia-protection endpoints remain unestablished | No formal COR/LOE ([[sources/Rhythm-Rhythm-Asia-Europace-2022\|EHRA/HRS/APHRS/LAHRS 2022]], very high) |

Sources: [[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]] (high), [[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]] (high), [[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022]] (very high).

## Detailed Discussion

### Preclinical SupRep Results by Disease

| Target Disease / Gene | Construct Design | Key Preclinical Outcome | Critical Caveat |
| --- | --- | --- | --- |
| LQT1 ([[entities/Long-QT-Syndrome\|*KCNQ1*]]) | AAV9 shRNA + `shIMM` *KCNQ1* cDNA (lentivirus in hiPSC-CMs) | Covered 4 different *KCNQ1* variants in hiPSC-CMs; normalized rabbit QTi/APD90, dispersion, and β-adrenergic shortening on ~30% mutant mRNA knockdown | Arrhythmia inducibility not comprehensively tested; ubiquitous U6 promoter risks inner-ear/gut/kidney/thyroid knockdown |
| LQT2 ([[entities/Long-QT-Syndrome\|*KCNH2*]]) | AAV9 shRNA + `shIMM` *KCNH2* cDNA | Normalized rabbit QTc (**470 → 414 ms**), APD90 (519 → 424 ms), and β-adrenergic shortening; suppressed EADs and TdP | Exact knockdown-to-replacement stoichiometry unmeasured in treated animals |
| SQTS1 (*KCNH2*-N588K) | shRNA-only silencing (no replacement needed for GOF) | Prolonged QTc (**283 → 333 ms**); TdP dropped **5/7 → 1/8**; 60% silencing recovered apicobasal APD₉₀ and normalized I<sub>Kr</sub> in 47% of cells | Over-silencing risks iatrogenic LQT2 |
| [[concepts/Calmodulinopathy\|Calmodulinopathy]] (*CALM1–3*) | Universal **3 shRNAs** (*CALM1/2/3*) + `shIMM` *CALM1* cDNA | Normalized APD across *CALM1*-F142L, *CALM2*-D130G, and *CALM3*-D130G hiPSC-CMs | Unique to identical-protein *CALM* family; GOF interface rescue unproven |

Sources: [[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]] and [[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]].

### Stoichiometry Therapeutic Window

Excess suppression without sufficient replacement worsens LQTS (loss of I<sub>Ks</sub>/I<sub>Kr</sub>), whereas excess replacement risks inducing short QT syndrome — a narrow bidirectional window further complicated by single-shot AAV non-titratability ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]]).

## Other Subtopics & Evidences

- **Why not allele-specific RNAi:** Designing separate constructs for hundreds of unique *KCNQ1*/*KCNH2* alleles is clinically impractical; SupRep covers an entire gene with one construct ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]]).

## Knowledge Gaps

- **Unmeasured stoichiometry & surrogate-only endpoints:** Neither `shIMM` nor endogenous ratios were quantified in LQT1 rabbits, and arrhythmia protection relies heavily on APD/QTc surrogates rather than SCD endpoints.
- **Off-target tissue knockdown & AAV limits:** Cardiomyocyte-specific promoters are needed before human translation; pre-existing AAV immunity, pediatric dilution, and non-re-dosability all apply.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Gene-Therapy-in-Arrhythmia]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/Gene-Silencing-Therapy]] · [[concepts/iPSC-Derived-Cardiomyocytes]]
- [[entities/Long-QT-Syndrome]] · [[entities/Short-QT-Syndrome]] · [[entities/Long-QT-Syndrome|KCNQ1]] · [[entities/Long-QT-Syndrome|KCNH2]] · [[concepts/Calmodulinopathy]] · [[entities/NDLVC|PLN]]

### Sources
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/gene-therapy-arrhythmia-cjca-2026]]
- [[sources/Rhythm-Rhythm-Asia-Europace-2022]]
