---
dg-publish: true
title: "iPSC-Derived Cardiomyocytes"
tags: [precision-medicine, channelopathies, genetics, drug-testing]
last_updated: 2026-12-26
aliases: ["hiPSC-CM", "iPSC-CM"]
summary: "Patient-specific cardiomyocytes reprogrammed from somatic cells enabling VUS functional assays, CRISPR genotype-phenotype dissection, and preclinical drug screening (e.g., lumacaftor in LQT2), limited by fetal-like Ca2+/repolarization immaturity."
---

# iPSC-Derived Cardiomyocytes

## Introduction

Human induced pluripotent stem cell-derived cardiomyocytes (hiPSC-CMs) are patient-specific heart muscle cells reprogrammed from somatic cells to preserve the donor's exact genetic background ([[sources/channelopathies-jaha-2025|Channelopathies JAHA 2025]], rating: high). They enable variant-of-uncertain-significance (VUS) functional testing, CRISPR disease modeling, and drug screening across channelopathies and cardiomyopathies, though fetal-like immaturity limits direct clinical extrapolation ([[sources/HCM-VA-FCVMed-2022|HCM VA FCVMed 2022]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Translational & diagnostic role | Preclinical research and VUS-characterization adjunct; **not** a standalone routine clinical diagnostic or prescribing test | Functional assays from validated hiPSC-CMs may contribute to ACMG/AMP `PS3`/`BS3` evidence when rigorously standardized | No formal COR/LOE ([[sources/channelopathies-jaha-2025\|JAHA 2025]], high) |

Sources: [[sources/channelopathies-jaha-2025|Channelopathies JAHA 2025]] (high), [[sources/HCM-VA-FCVMed-2022|HCM VA FCVMed 2022]] (high).

## Detailed Discussion

### Core Research and Translational Applications

| Application | Exemplar / Capability | Clinical / Translational Output |
| --- | --- | --- |
| VUS functional resolution | High-throughput automated patch-clamp on patient hiPSC-CMs | Separates GOF vs LOF and tests variant-specific drug sensitivity |
| CRISPR allelic series | Isogenic comparisons (hom vs het, background modifiers) | Isolates causal mutation effects from genetic background |
| Drug repurposing / chaperones | Lumacaftor rescued LQT2 (*KCNH2*) trafficking defect | Progressed to Phase II trial (`NCT04581408`) |
| HCM & Ca²⁺ reporting | CRISPR-knocked-in Ca²⁺ indicators + confocal line scans; ML on Ca²⁺ transients | Captures early-stage HCM before surgery; ML differentiates HCM vs LQTS in vitro |
| Maturation engineering | Nanopatterned surfaces, 3D culture, engineered heart tissue (EHT) | Partially restores adult-like structure and sarcomere alignment |

Sources: [[sources/channelopathies-jaha-2025|JAHA 2025]] and [[sources/HCM-VA-FCVMed-2022|HCM VA FCVMed 2022]].

## Other Subtopics & Evidences

- **Multi-omics integration:** Pairing hiPSC-CMs with in silico models, transcriptomics, proteomics, and metabolomics accelerates mechanistic modeling of incomplete penetrance ([[sources/channelopathies-jaha-2025|JAHA 2025]]).

## Knowledge Gaps

- **Electrophysiologic & Ca²⁺ immaturity:** hiPSC-CM repolarization and intracellular Ca²⁺ handling differ markedly from adult human ventricular myocytes, risking false drug-response predictions.
- **Mutation heterogeneity & clinical pipeline:** Distinct sarcomere alleles yield divergent contractility spectra, and ML-based Ca²⁺-transient subtyping lacks validated clinical diagnostic pipelines.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Channelopathies]] · [[concepts/Cardiac-Gene-Editing]] · [[concepts/Variant-Interpretation-and-Cardiogenetic-Workflow]]
- [[entities/Long-QT-Syndrome]] · [[entities/Brugada-Syndrome]] · [[entities/CPVT]] · [[entities/HCM]] · [[concepts/HCM-Mechanism]] · [[concepts/Modifier-Genes]]

### Sources
- [[sources/HCM-VA-FCVMed-2022]]
- [[sources/channelopathies-jaha-2025]]
