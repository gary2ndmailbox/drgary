---
dg-publish: true
title: "Polygenic Risk Score"
tags: [polygenic-risk-score, long-qt-syndrome, cardiac-repolarization, genetics, precision-medicine, cardiomyopathy, GWAS, inherited-arrhythmias]
last_updated: 2026-12-26
aliases: ["PRS", "Polygenic Risk Scores"]
summary: "Weighted aggregate of common GWAS SNPs quantifying polygenic susceptibility across CAD (Class IIa risk enhancer in 2026 dyslipidemia guidelines), HCM, DCM, BrS ECG expression, LQTS, drug-induced TdP, and AF."
---

# Polygenic Risk Score (PRS)

## Introduction

A polygenic risk score (PRS) aggregates weighted effects of many common single nucleotide polymorphisms (SNPs) from genome-wide association studies (GWAS) to estimate inherited susceptibility to complex and nominally "Mendelian" cardiac traits ([[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]], rating: high). Over 400 cardiovascular PRS exist, spanning coronary artery disease (3–5× risk in top 5%) to cardiomyopathy and channelopathy penetrance modifiers, though ancestry transferability and score standardization limit universal deployment ([[sources/Polygenic-Risk-Scores-EHJ-2026|PRS EHJ 2026]], rating: medium).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| CAD PRS in prevention | 2026 multi-society dyslipidemia guidelines recognize CAD-PRS as a Class IIa risk-enhancing factor; earlier ESC 2021 prevention and AHA PREVENT equations do not include PRS | • Prospective utility remains limited to MI-GENES (n=203; 10-yr MACE)<br>• ~20% individual discordance across >40 CAD scores<br>• No dedicated HK IMACE PRS guideline | 2026 dyslipidemia guideline: Class IIa (per [[sources/Polygenic-Risk-Scores-EHJ-2026\|PRS EHJ 2026]], medium); AHA 2025 DTC-GT: insufficient routine evidence |
| Inherited arrhythmias & CMP | Not recommended as a standalone diagnostic or ICD-decision test; explains a meaningful share of genotype-negative LQTS, BrS ECG positivity, and HCM/DCM penetrance | • BrS PRS predicts type 1 ECG / ajmaline response (OR 2.12/SD) but **not** lethal VF/SCD<br>• SQTS PRS remains completely unstudied | No formal COR/LOE (research/adjunctive context) |
| Consumer (DTC) PRS | No DTC PRS holds FDA clearance; AHA 2025 advises against clinical decisions from unvalidated DTC PRS reports | Opaque weights and poor non-European ancestry transfer undermine direct consumer interpretation | AHA 2025: Scientific statement (no formal COR/LOE) |

Sources: [[sources/Polygenic-Risk-Scores-EHJ-2026|PRS EHJ 2026]] (medium), [[sources/inherited-basis-cad-nejm-2026|CAD Genetics NEJM 2026]] (high), [[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]] (high), [[sources/consumer-genetictest-aha-2025|AHA 2025 DTC-GT]] (high), [[sources/repolarisation-jaccep-2023|JACCEP 2023]] (high).

## Detailed Discussion

### Cardiovascular PRS Performance Across Diseases

| Disease / Trait | Key Cohort / Score | Effect Size / Variance Explained | Critical Clinical Caveat |
| --- | --- | --- | --- |
| Coronary artery disease (CAD) | 346 loci (>180k cases, >1M total) | **Top 5% = 3–5× risk** (FH-like); multiplies clinical risk (PREVENT/PCE/SCORE2); intermediate-risk (5–10% 10-yr): reclassifies ~10%, prevents ~1 event/340 screened | Healthy lifestyle nearly offsets high PRS; larger statin (JUPITER/WOSCOPS/ASCOT) & PCSK9i (FOURIER/ODYSSEY) benefit; 40-yr-old man top vs bottom quintile: **30–40% vs 10%** CAD by age 70 |
| Hypertrophic cardiomyopathy (HCM) | Zheng 2025 multi-ancestry GWAS | **OR 2.34/SD**; independent of sarcomere variants; predicts progression/death | Novel loci: *FHOD3*, *ALPK3*, *PLN*, *ACTN2*, *CSRP3*; European-weighted |
| Dilated cardiomyopathy (DCM) | Jurgens 2024 multi-ancestry + MTAG | **OR 1.73 (EUR), 1.61 (AFR), 1.34 (AMR)** per SD | Inverse HCM-DCM alleles (*MYBPC3*, *ALPK3*, *FHOD3*) mirror hyper- vs hypocontractility |
| Brugada syndrome (BrS) | Ishikawa 2024 (21 loci, 12 regions) | **OR 2.12/SD** for type 1 ECG / SCB response; similar in Japanese | **Does NOT predict VF/SCD**; novel loci *HEY2*, *MAPRE2* |
| Congenital LQTS | Lahrouchi 2020 (1,656 vs 9,890); 176 QT-SNPs (n=252,977) | Common SNPs explain **~15%** susceptibility variance; top decile +8.7 ms QTc | Higher in genotype-negative LQTS; Kolder/Turkowski showed QTc modulation but inconsistent event links |
| Drug-induced LQTS / TdP | 60–61 SNP QT-PRS (Simon 2024; Strauss) | **~30% variance** in drug QTc response; **OR 1.34/SD** (216 TdP vs 771 controls) | **75% of marked unexplained QTc prolongation is non-genetic** (drugs/electrolytes/autonomic) |

Sources: [[sources/inherited-basis-cad-nejm-2026|CAD Genetics NEJM 2026]], [[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]], [[sources/repolarisation-jaccep-2023|JACCEP 2023]], and [[sources/modifier-genes-scd-ehj-2018|Modifier Genes EHJ 2018]] (high).

### Single-Variant Modifiers Versus Multi-SNP PRS

Single GWAS-derived alleles ([[concepts/Modifier-Genes|NOS1AP]], *KCNH2*-K897T) capture partial modifier variance, whereas multi-SNP QT-PRS integrates cumulative common-variant load (and TpTe-specific loci reveal distinct repolarization-heterogeneity biology) ([[sources/modifier-genes-scd-ehj-2018|EHJ 2018]]; [[sources/repolarisation-jaccep-2023|JACCEP 2023]]). In *NOS1AP* models, regulation of neuronal nitric oxide synthase (NOS1) mechanistically confirms the GWAS hit.

## Other Subtopics & Evidences

- **Score discordance and catalog scale:** The Polygenic Score Catalog lists >400 validated CVD PRS, yet comparing >40 CAD scores places ~20% of individuals into discordant top-5% vs bottom-5% extremes depending on the score chosen ([[sources/Polygenic-Risk-Scores-EHJ-2026|PRS EHJ 2026]], medium).
- **Insurance limits:** US GINA protects health coverage/employment but excludes life, disability, and long-term care insurance ([[sources/inherited-basis-cad-nejm-2026|CAD Genetics NEJM 2026]]).

## Knowledge Gaps

- **No single-score standard or prospective mega-RCT:** Over 30 competing CAD PRS lack consensus reporting thresholds, and MI-GENES (n=203) remains the primary prospective disclosure dataset.
- **BrS phenotype-vs-event dissociation:** PRS identifies ECG susceptibility without stratifying SCD/ICD need.
- **Monogenic + PRS integration & ancestry bias:** Validated algorithms merging rare Mendelian alleles with PRS do not exist, SQTS PRS is unstudied, and European-trained weights underperform in non-European cohorts (outside DCM/BrS exceptions).

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/GWAS-Cardiac-Genetics]] · [[concepts/Modifier-Genes]] · [[concepts/ASCVD-Risk-Assessment]] · [[concepts/DTC-Genetic-Testing]]
- [[entities/Long-QT-Syndrome]] · [[entities/Short-QT-Syndrome]] · [[entities/Brugada-Syndrome]] · [[entities/HCM]] · [[entities/DCM]] · [[concepts/Drug-Induced-Arrhythmia]]

### Sources
- [[sources/Polygenic-Risk-Scores-EHJ-2026]]
- [[sources/inherited-basis-cad-nejm-2026]]
- [[sources/gwas-arrhythmias-cmp-genes-2025]]
- [[sources/repolarisation-jaccep-2023]]
- [[sources/modifier-genes-scd-ehj-2018]]
- [[sources/consumer-genetictest-aha-2025]]
