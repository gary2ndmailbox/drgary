---
dg-publish: true
title: "Cardiac Gene Editing"
tags: [gene-therapy, gene-editing, CRISPR-Cas9, channelopathies, inherited-cardiac-conditions, precision-medicine]
last_updated: 2026-12-26
aliases: ["CRISPR-Cas9 in Channelopathies", "Gene Editing Risk-Benefit Framework", "Cardiovascular Gene Editing"]
summary: "In vivo and ex vivo DNA editing platforms (CRISPR-Cas9 nuclease, base editing, prime editing, CRISPRi) plus the 5-criterion clinical risk-benefit and ACC 2026 governance framework for inherited cardiac, hepatic ATTR, and lipid diseases."
---

# Cardiac Gene Editing

## Introduction

Cardiac gene editing uses programmable nucleases (CRISPR-Cas9), base editors, prime editors, or transcriptional repressors (CRISPRi) to permanently modify or silence disease-causing loci across inherited arrhythmias, cardiomyopathies, ATTR amyloidosis, and dyslipidemia ([[sources/gene-editing-acc-2026|ACC 2026 Gene Editing]], rating: very high). Because edits are irreversible, clinical candidacy hinges on weighing disease severity and unmet need against off-target, hepatotoxicity, immunogenicity, and mosaicism risks ([[sources/gene-editing-cv-tcm-2025|TCM 2025]], rating: medium).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Delivery platform strategy (ACC 2026) | Use **LNP** (re-dosable, non-viral) for hepatic targets (*TTR*, *PCSK9*, *ANGPTL3*, *LPA*) and **AAV** for myocardial targets until non-viral cardiac LNPs mature | LNP enables first-in-human ATTR-CM and lipid editing; AAV-CRISPR faces innate-immune lethality at high doses (>1×10¹⁴ vg/kg) | ACC 2026: Scientific statement (no formal COR/LOE) |
| Safety monitoring & germline rules | Germline editing is prohibited; FDA mandates **15-year minimum long-term follow-up** for somatic gene therapies plus post-approval registries | Sponsor-insolvency registry continuity and offspring monitoring remain unresolved policy gaps | ACC 2026 / FDA policy (no formal COR/LOE) |
| Genetic testing access bottleneck | Only **~1% of eligible CVD patients** receive guideline-recommended testing, leaving **90–95%** of pathogenic variant carriers unaware | Equitable deployment of gene editing requires fixing testing, specialist access, and GINA life/disability coverage gaps first | ACC 2026: Scientific statement (no formal COR/LOE) |

Sources: [[sources/gene-editing-acc-2026|ACC 2026 Gene Editing]] (very high), [[sources/gene-editing-cv-tcm-2025|TCM 2025]] (medium), [[sources/CRISPR-Cas9-NEJM-2025|CTX310 NEJM 2025]] (high).

## Detailed Discussion

### Editing Modalities and Preclinical / Clinical Applications

| Target / Disease | Editing Modality & Delivery | Headline Evidence & Stage | Key Limitation / Safety Note |
| --- | --- | --- | --- |
| **ATTR-CM (*TTR*)** | CRISPR-Cas9 nuclease knockout, **LNP** ([[concepts/TTR-Silencer-and-Editing-Therapy\|nex-z]]) | Phase 1 (n=36): **TTR −89% (28 d), −90% (12 mo)**, durable 24 mo | **MAGNITUDE Phase 3 paused Oct 2025** (severe hepatotoxicity incl. 1 death) |
| **Dyslipidemia (*ANGPTL3*)** | CRISPR-Cas9 nuclease, **LNP** ([[concepts/ANGPTL3-Inhibition\|CTX310]]) | Phase 1 (n=15): **LDL-C −48.9%, TG −55.2% (60 d)** at 0.8 mg/kg; 0 DLTs | 1 unrelated death d179 (low dose); small n cannot exclude rare toxicity |
| **Dyslipidemia (*PCSK9*)** | Adenine base editing, **GalNAc-LNP** (`VERVE-102`) | Phase 1 (n=35): **PCSK9 −88%, LDL-C −62% (−78 mg/dL)** at 1.0 mg/kg, ≥18 mo | No thrombocytopenia/DLTs; DSB-free advantage vs CTX310 unproven |
| **CPVT1 (*RYR2*-R4496C)** | AAV9-SaCas9 nuclease | Mouse: **~41% editing**; 0/7 treated vs 7/8 control arrhythmias (Pan 2023) | Allele-specific (impractical across >150 *RYR2* variants) |
| **LQT3 (*SCN5A*-M1875T)** | Dual-AAV9 base editor (`ABE8e-SpRY`) | Mouse: **54% editing**, late I<sub>Na</sub> −66%; **~20%** stops VT (Qi 2024) | Split dual-AAV inefficiency; base edits limited to specific transitions |
| **Calmodulinopathy (*CALM2*)** | CRISPRi (`dCas9-KRAB`) | Normalized APD and Ca<sub>v</sub>1.2 CDI in hiPSC-CMs (Limpitikul 2017) | DSB-free, gene-selective; preclinical only |
| **HCM (*MYBPC3*) / DMD / *PRKAG2*** | Cas9 HDR / exon-23 excision / postnatal sgRNA | *MYBPC3* embryo correction (Ma 2017); DMD 40% dystrophin; *PRKAG2* mouse rescue | DMD AAV-CRISPR trial: **day-8 innate-immune fatality**; minimal Cas12 rescue |

Sources: [[sources/nexz-crispr-attrcm-nejm-2024|nex-z NEJM 2024]] (high), [[sources/verve102-pcsk9-nejm-2026|VERVE-102 NEJM 2026]] (high), [[sources/CRISPR-Cas9-NEJM-2025|CTX310 NEJM 2025]] (high), [[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]] (high), [[sources/channelopathies-jaha-2025|JAHA 2025]] (high), [[sources/gene-editing-cv-tcm-2025|TCM 2025]].

### Five-Criterion Risk-Benefit Candidacy Framework

Evaluate five domains before pursuing editing: **(1) disease severity**, **(2) inadequacy of standard therapy**, **(3) monogenic vs polygenic architecture**, **(4) somatic delivery feasibility**, and **(5) durability vs irreversibility** ([[sources/gene-editing-cv-tcm-2025|TCM 2025]]).

| Candidacy Tier | Exemplar Conditions | Rationale |
| --- | --- | --- |
| **Appropriate** | *PRKAG2* HCM phenocopy, HoFH, refractory dyslipidemia (*CTX310*), ATTR-CM, severe *RYR2*-CPVT, DMD CMP, *CALM* LQTS | High morbidity/mortality; standard care non-curative or adherence-limited; single correctable node |
| **Inappropriate** | Isolated WPW syndrome; diseases controlled well by safe drugs | Catheter ablation achieves **90–95% success (<2% complications)**; irreversible genomic risk is disproportionate |
| **Future frontier** | Primary prevention (*PCSK9*, *ANGPTL3*, *LPA*) | Requires far stricter long-term safety bar, germline exclusion, and lifelong registries |

**Trial design pillars (ACC 2026):** Balance pre-clinical prevention vs advanced disease, age/child-bearing potential, ethical equipoise against effective drugs/ICDs, and non-inferiority vs superiority thresholds for one-time irreversible therapy ([[sources/gene-editing-acc-2026|ACC 2026]]).

## Other Subtopics & Evidences

- **Prime editing:** Third-generation DSB-free editing capable of arbitrary substitutions/indels without base-editor restriction; awaits optimized cardiac delivery ([[sources/gene-editing-cv-tcm-2025|TCM 2025]]).
- **Cardiac mosaicism threshold:** Structural restoration in mice requires **>70% correction**, below which unedited patches provoke fibrosis, neoantigens, and arrhythmias ([[sources/gene-editing-cv-tcm-2025|TCM 2025]]).

## Knowledge Gaps

- **Phase 1 fails to predict rare irreversible Phase 3 toxicity:** MAGNITUDE (n=36 Phase 1 → Phase 3 hepatotoxicity pause) and CTX310 (n=15) underscore a higher evidentiary bar for permanent edits vs reversible siRNA/mAbs.
- **Unproven nuclease vs base-editing safety & durability:** Theoretical DSB avoidance remains untested head-to-head in humans; long-term off-target malignancy risk requires 15+ year follow-up.
- **Allele-specific scalability & polygenic limits:** Designing individual gRNAs for hundreds of *RYR2*/*KCNQ1*/*KCNH2* alleles is impractical compared with [[concepts/SupRep-Therapy|SupRep]]; polygenic risk remains outside editing scope.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Gene-Therapy-in-Arrhythmia]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/SupRep-Therapy]] · [[concepts/Gene-Silencing-Therapy]]
- [[concepts/Lipid-Gene-Therapy]] · [[concepts/ANGPTL3-Inhibition|CTX310]] · [[concepts/TTR-Silencer-and-Editing-Therapy|Nexiguran Ziclumeran]] · [[entities/ATTR-Amyloidosis]] · [[concepts/Familial-Hypercholesterolemia]]
- [[concepts/iPSC-Derived-Cardiomyocytes]] · [[entities/CPVT]] · [[entities/Long-QT-Syndrome]] · [[entities/RYR2]] · [[entities/HCM]]

### Sources
- [[sources/gene-editing-acc-2026]]
- [[sources/gene-editing-cv-tcm-2025]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/channelopathies-jaha-2025]]
- [[sources/nexz-crispr-attrcm-nejm-2024]]
- [[sources/verve102-pcsk9-nejm-2026]]
- [[sources/CRISPR-Cas9-NEJM-2025]]
