---
dg-publish: true
title: "GWAS in Cardiac Genetics"
tags: [GWAS, polygenic-risk-score, cardiomyopathy, inherited-arrhythmias, genetics, coronary-artery-disease, mendelian-randomization]
last_updated: 2026-12-26
aliases: ["GWAS Cardiac Genetics", "Cardiac GWAS"]
summary: "Hypothesis-free genome-wide association studies (P < 5×10^-8) revealing polygenic architecture in HCM, DCM, BrS, and LQTS, 346 CAD loci driving target validation, and Mendelian randomization separating causal drivers (LDL-C, Lp(a), alcohol) from markers (HDL-C, CRP)."
---

# GWAS in Cardiac Genetics

## Introduction

Genome-wide association studies (GWAS) test millions of common SNPs (genome-wide significance P < 5×10⁻⁸) without prior biological hypotheses, shifting traditionally "Mendelian" disorders (HCM, DCM, BrS, LQTS) toward a polygenic-plus-rare-variant spectrum ([[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]], rating: high). In coronary artery disease, 346 loci and Mendelian randomization directly validate lipid and inflammatory drug targets while deprioritizing non-causal biomarkers ([[sources/inherited-basis-cad-nejm-2026|CAD Genetics NEJM 2026]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Rare cardiac disease GWAS & PRS | Research and modifier context only; genotype-negative probands may carry heavy polygenic burden rather than non-genetic disease | • BrS PRS predicts ECG/provocation but not VF/SCD<br>• Inverse HCM-DCM loci (*MYBPC3*, *ALPK3*, *FHOD3*) validate contractility axis | No formal COR/LOE ([[sources/gwas-arrhythmias-cmp-genes-2025\|GWAS 2025]], high) |
| Drug-target validation & MR | Human genetic support strongly predicts drug-approval success; MR confirms LDL-C, Lp(a), TG, BP, BMI, T2D, height, and alcohol as causal CAD drivers, while refuting HDL-C, CRP, vitamin D, and uric acid | • Reverses observational J-curve alcohol cardioprotection hypothesis<br>• Explains failure of CETP/niacin HDL-raising trials | No formal COR/LOE ([[sources/inherited-basis-cad-nejm-2026\|CAD Genetics NEJM 2026]], high) |

Sources: [[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]] (high), [[sources/inherited-basis-cad-nejm-2026|CAD Genetics NEJM 2026]] (high).

## Detailed Discussion

### Inherited Disease GWAS Discoveries and Inverse Axis

Methods pair SNP-array genotyping (imputation to 10–15M SNPs), fine-mapping/eQTL colocalization, multi-trait analysis (MTAG), and weighted [[concepts/Polygenic-Risk-Score|PRS]] construction ([[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]]).

| Condition | Scale / Key Loci | Key Biological Insight |
| --- | --- | --- |
| HCM | Multi-ancestry GWAS (Zheng 2025; OR 2.34/SD) | Novel non-sarcomere loci: *FHOD3*, *ALPK3*, *PLN*, *ACTN2*, *CSRP3* |
| DCM | Multi-ancestry + MTAG (Jurgens 2024; OR 1.73 EUR / 1.61 AFR / 1.34 AMR) | Intermediate-effect *BAG3* p.C151R bridges common-to-rare spectrum |
| Inverse HCM-DCM | Tadros et al. (*MYBPC3*, *ALPK3*, *FHOD3*) | Opposing alleles drive hypercontractility (HCM / mavacamten) vs hypocontractility (DCM / omecamtiv mecarbil) |
| Brugada syndrome | 21 loci, 12 regions (Ishikawa 2024; OR 2.12/SD) | *HEY2* (RVOT transcription) and *MAPRE2* (microtubule/myofilament); European PRS transfers to Japanese |
| QT / LQTS | 176 QT-SNPs (n=252,977); ~15% LQTS variance | *NOS1AP* validated mechanistically via NOS1 in hiPSC-CMs/mice (see [[concepts/Modifier-Genes\|Modifier Genes]]) |

### CAD Genetics-to-Therapeutics Pipeline (346 Loci, >1M Participants)

| Genetic Locus / Pathway | Resulting / Validated Therapeutic | Evidence / Status |
| --- | --- | --- |
| *LDLR* / *PCSK9* | Statins / evolocumab, alirocumab, inclisiran | Approved, CVOT-proven |
| *NPC1L1* / *ACLY* | Ezetimibe / bempedoic acid | Approved, CVOT-proven |
| *LPA* | Olpasiran, muvalaplin, lepodisiran | Strongest non-LDL locus; RNA agents in CVOTs |
| *ANGPTL3* / *APOC3* | Evinacumab / olezarsen, plozasiran, volanesorsen | HoFH / severe HTG |
| *NLRP3* inflammasome | Colchicine (COLCOT, LoDoCo2) | MR-validated inflammatory pathway |
| Emerging targets | *SVEP1*, *ADAMTS7* (Ab/vaccine), *SH2B3/LNK*, *CCM2*, *TLNRD1* | Preclinical / early translation |

### Mendelian Randomization: Causal Drivers Versus Non-Causal Markers

| MR Classification | Factors | Clinical Implication |
| --- | --- | --- |
| Validated causal CAD drivers | LDL-C, triglycerides, hypertension, BMI/obesity, Lp(a), T2D, shorter height (coronary diameter/shear), habitual alcohol (*ADH1B*) | Actionable modification targets; refutes moderate-alcohol J-curve |
| Non-causal biomarkers (MR null) | HDL-C, CRP, vitamin D, uric acid | Explains failed HDL-raising CETP/niacin CVOTs; risk markers rather than mediators |

## Other Subtopics & Evidences

- **Rare-plus-common complementarity:** In HCM/DCM, PRS predicts progression independent of rare variants, whereas 75% of marked unexplained QTc prolongation lacks both high PRS and rare pathogenic variants ([[sources/gwas-arrhythmias-cmp-genes-2025|GWAS 2025]]).

## Knowledge Gaps

- **Underpowered rare-disease GWAS & ancestry bias:** HCM and BrS GWAS remain small compared with CAD (>1M); HCM and LQTS PRS remain mostly European-derived.
- **No validated action thresholds:** Combining monogenic alleles with continuous PRS lacks prospective clinical algorithms; opposing HCM-DCM drug axes raise theoretical phenotype-shift questions.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Polygenic-Risk-Score]] · [[concepts/Modifier-Genes]] · [[concepts/Familial-Hypercholesterolemia]] · [[concepts/Dyslipidemia]] · [[concepts/Lipoprotein-a]]
- [[entities/HCM]] · [[entities/DCM]] · [[entities/Brugada-Syndrome]] · [[entities/Long-QT-Syndrome]] · [[entities/Chronic-Coronary-Disease]] · [[concepts/Channelopathies]] · [[concepts/Genetic-Testing-in-Cardiomyopathy]] · [[concepts/Cardiac-Gene-Editing]]

### Sources
- [[sources/gwas-arrhythmias-cmp-genes-2025]]
- [[sources/inherited-basis-cad-nejm-2026]]
