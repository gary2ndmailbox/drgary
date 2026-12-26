---
dg-publish: true
title: "Variant Interpretation and Cardiogenetic Workflow"
tags: [genetics, clingen, variant-classification, acmg-amp, cardiogenetic-centers, precision-medicine]
last_updated: 2026-12-26
aliases: ["Cardiogenetic Centers", "ClinGen Gene-Disease Validity", "Variant Reclassification", "ACMG/AMP Variant Interpretation"]
summary: "Unified clinical framework integrating multidisciplinary cardiogenetic centers, ClinGen gene-disease validity curation, the 2015 ACMG/AMP 5-tier 28-criterion variant interpretation standard, and serial variant reclassification."
---

# Variant Interpretation and Cardiogenetic Workflow

## Introduction

Accurate cardiogenetic diagnosis depends on pairing multidisciplinary cardiogenetic centers with standardized gene-disease curation (ClinGen) and variant classification (2015 ACMG/AMP five-tier system) ([[sources/Standards-Interpretation-Sequence-GenetMed-2015|ACMG/AMP 2015]], rating: very high; [[sources/clingen-summary-2026-05-09|ClinGen Summary 2026]], rating: high). Because over one-third of cardiovascular variants reclassify over time (mostly downgrades), longitudinal re-evaluation every 1–3 years is integral to safe patient and family care ([[sources/arrhythmia-genetics-mgenetik-2025|MedGenetik 2025]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Multidisciplinary cardiogenetic teams | APHRS/HRS 2020 recommends multidisciplinary teams (adult/pediatric cardiology, genetics, genetic counseling, pathology for SUD) for all suspected heritable SUD/SCA; AHA 2023 advises specialist-led evaluation of incidental variants | • Access remains concentrated at academic centers, creating payer/geographic inequity<br>• No dedicated HK IMACE workflow guideline | APHRS/HRS 2020: COR 1, LOE B-NR (MDT & counseling); AHA 2023: Scientific statement |
| Panel design and ClinGen validity | EHRA/HRS/APHRS/LAHRS 2022 restricts clinical testing to Definitive/Strong (or select Moderate) ClinGen genes plus CNV analysis; do not report Limited/Disputed/Refuted genes as P/LP | • Larger WES/WGS panels primarily inflate VUSs and incidental findings rather than diagnostic yield<br>• Outdated commercial panels still harbor disputed genes | EHRA/HRS/APHRS/LAHRS 2022: Should do (no formal COR/LOE); APHRS/HRS 2020: COR 1, LOE C-LD (robust genes only) |
| Variant classification standard | ACMG/AMP 2015 mandates 5-tier classification (`P`, `LP`, `VUS`, `LB`, `B`) using 28 weighted evidence criteria (`PVS1`, `PS`, `PM`, `PP`, `BA1`, `BS`, `BP`), with `LP`/`LB` signifying >90% certainty | • 2015 workgroup rejected numeric point scoring; subsequent ClinGen GCEPs add gene-specific rule specifications<br>• Never cascade-test un-upgraded VUSs | ACMG/AMP 2015: Joint consensus (no formal COR/LOE) |
| Periodic variant reclassification | AHA 2024 HCM recommends re-evaluating genetic variants every 2–3 years; AHA 2023 advises 1–3 years for incidental CVD variants; APHRS/HRS 2020 recommends periodic re-evaluation in SCD families | Standardized EHR/registry systems to notify families after downgrades remain absent in most centers | AHA 2024 HCM: Class I, LOE B-NR; APHRS/HRS 2020: COR 1, LOE B-NR (periodic re-eval) |

Sources: [[sources/Standards-Interpretation-Sequence-GenetMed-2015|ACMG/AMP 2015]] (very high), [[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022]] (very high), [[sources/Investigation-Decedents-Sudden-HR-2021|APHRS/HRS 2020 SUD/SCA]] (high), [[sources/clingen-summary-2026-05-09|ClinGen Summary 2026]] (high), [[sources/HCM-AHA-2024|AHA 2024 HCM]] (high), [[sources/incident-gene-aha-2023|AHA 2023 Incidental]] (high).

## Detailed Discussion

### Multidisciplinary Cardiogenetic Centers and Testing Strategy

Effective centers unite EP/imaging cardiologists, pediatric cardiologists, clinical geneticists, genetic counselors, and accredited laboratories (LDTs) ([[sources/arrhythmia-genetics-mgenetik-2025|MedGenetik 2025]]). Core proband goals are: (1) establish etiology, (2) deliver a genetic diagnosis, (3) refine prognosis/therapy, and (4) identify triggers. Targeted multi-gene panels with CNV detection remain cost-effective first-line tests; WES/WGS are reserved for heterogeneous/syndromic probands, deep intronic variants, balanced translocations, or negative panels ([[sources/Rhythm-Rhythm-Asia-Europace-2022|EHRA/HRS/APHRS/LAHRS 2022]]).

### ClinGen Gene-Disease Validity Framework

ClinGen Gene Curation Expert Panels (GCEPs) score gene-disease relationships across 7 descending tiers ([[sources/clingen-summary-2026-05-09|ClinGen Summary 2026]]):

| ClinGen Tier | Evidence Standard | Clinical Panel & Reporting Action |
| --- | --- | --- |
| Definitive | ≥2 unrelated probands/families, functional data, >18 mo replicated evidence | Include on diagnostic panels; P/LP variants reportable |
| Strong | Convincing evidence, <18 mo replication or partial functional data | Appropriate for diagnostic panels |
| Moderate | Emerging evidence requiring further replication | Variable panel inclusion; interpret cautiously |
| Limited | <3 probands or weak functional data | Report as VUS only (never P/LP) |
| Disputed | Evidence raises doubt about prior causal claim | Exclude from routine panels |
| Refuting | Multiple lines actively refute causation | Remove from panels |
| No known relationship | Insufficient evidence for any link | Do not test clinically |

| Disease Area | Definitive / Strong Cardiovascular Genes (ClinGen 2026) | Key Disputed / Refuted / No-Known Genes (Do Not Over-Call) |
| --- | --- | --- |
| HCM | *MYBPC3*, *MYH7*, *TNNI3*, *TNNC1*, *TPM1*, *FHOD3*, *CSRP3*, *ALPK3*, *ACTC1* | Disputed: *CALR3*, *MYH6*, *CASQ2*, *DSP*, *VCL*, *KCNQ1*, *ANKRD1* |
| DCM | *TTN*, *LMNA*, *MYH7*, *SCN5A*, *DES*, *FLNC*, *BAG3*, *RBM20*, *TNNC1*, *TNNT2*, *TNNI3*, *VCL*, *CAMK2D* | Disputed: *PKP2* |
| ARVC / ACM | *PKP2*, *DSG2*, *DSC2*, *TMEM43*, *DSP* (ACM + woolly hair) | Refuting: *RYR2*; No known: *TNNC1*, *TNNI3*, *TNNT2*, *TPM1* |
| LQTS / CPVT / BrS | LQTS: *KCNQ1*, *KCNH2*, *CALM1–3*, *TRDN*; CPVT: *RYR2*, *CASQ2* (AR), *TECRL*, *TRDN*; BrS: *SCN5A* (rhythm disorder) | LQTS disputed: *SCN4B*; CPVT disputed: *PKP2*, *KCNJ2*; BrS disputed: *KCNH2*, *CACNA1C*, *CACNB2*, *ABCC9*, *SCN10A*, *HCN4*, *SCN1B/2B*, *PKP2*; BrS refuting: *TRPM4*, *SCN3B* |
| PAH | *BMPR2*, *CAV1*, *ATP13A3*, *EIF2AK4* | Variable emerging candidates |

### 2015 ACMG/AMP Variant Classification Framework

Richards et al. standardized five clinical terms (**Pathogenic [`P`]**, **Likely Pathogenic [`LP`]**, **Variant of Uncertain Significance [`VUS`]**, **Likely Benign [`LB`]**, **Benign [`B`]**, with `LP`/`LB` denoting >90% certainty) supported by **28 weighted criteria** (note: source prose overview writes `BP1–6` once while providing a dedicated `BP7` section; Table 5 combining matrix is absent from raw XML extraction) ([[sources/Standards-Interpretation-Sequence-GenetMed-2015|ACMG/AMP 2015]]).

| Strength / Direction | Criteria Codes & Summary | Key Interpretation Caveats |
| --- | --- | --- |
| Very Strong Pathogenic | `PVS1`: null variant (nonsense, frameshift, canonical ±1/2 splice, start-loss, exon deletion) where LOF is a known mechanism | Do not apply to dominant-negative/GOF-only genes, last exon, or untested splicing isoforms |
| Strong Pathogenic | `PS1` (same amino acid change), `PS2` (confirmed de novo), `PS3` (validated functional studies), `PS4` (case-control prevalence enrichment) | Verify maternity/paternity for `PS2`; validate in vitro assays closely mirror cardiac physiology |
| Moderate Pathogenic | `PM1` (mutational hotspot/functional domain), `PM2` (absent/rare in controls), `PM3` (in trans AR variant), `PM4` (in-frame indel/stop-loss), `PM5` (novel missense at pathogenic residue), `PM6` (assumed de novo) | Check ancestry-matched allele frequencies (gnomAD) for `PM2` |
| Supporting Pathogenic | `PP1` (co-segregation), `PP2` (missense in low-benign gene), `PP3` (in silico prediction), `PP4` (specific phenotype), `PP5` (reputable source; later retired) | In silico missense tools are only 65–80% accurate; splice tools ~90–100% sens / ~60–80% spec |
| Stand-Alone / Strong Benign | `BA1` (allele freq >5%), `BS1` (freq > disease max), `BS2` (healthy adult control), `BS3` (no functional defect), `BS4` (lack of segregation) | Account for incomplete penetrance and late onset in `BS2`/`BS4` |
| Supporting Benign | `BP1` (missense in truncating-only gene), `BP2` (in trans/cis with dominant P), `BP3` (in-frame repeat), `BP4` (benign in silico), `BP5` (alternative molecular cause), `BP6` (reputable benign), `BP7` (synonymous non-splicing) | Digenic/bilineal disease can mimic `BP2`/`BS4` |

### Variant Reclassification and VUS Clinical Management

| Metric / Rule | Finding / Protocol | Source |
| --- | --- | --- |
| Overall CVD reclassification rate | **>36%** (channelopathies **38%**, cardiomyopathies **28%**, cardiac arrest survivors **38%**, DCM **30%**) | [[sources/arrhythmia-genetics-mgenetik-2025\|MedGenetik 2025]] |
| Annual P/LP reclassification rate | **1–8%/year** (predominantly **downgrades** to VUS); HCM **11% over 6 years** | [[sources/incident-gene-aha-2023\|AHA 2023]]; [[sources/HCM-AHA-2024\|AHA 2024]] |
| Primary drivers | Updated gnomAD/ClinVar/LOVD frequencies, segregation data, functional assays (iPSC-CM), revised ClinGen curations | [[sources/arrhythmia-genetics-mgenetik-2025\|MedGenetik 2025]] |
| VUS rule (HFSA 2018 / all guidelines) | **Never use VUS for predictive cascade testing**; co-segregation analysis in affected relatives is the most powerful upgrade tool (30–35% of *MYH7*/*MYBPC3* HCM variants and 76% of other HCM genes are novel at first encounter) | [[sources/genetic-cmp-jcf-2018\|HFSA 2018]] (very high) |
| Downgrade consequence | Recall previously "genotype-negative" relatives to clinical surveillance; re-counsel genotype-positive relatives | [[sources/genetic-cmp-jcf-2018\|HFSA 2018]] |

## Other Subtopics & Evidences

- **Education and reference networks:** Cardiogenetics fellowship gaps are partially bridged by EHRA courses, EP fellowships, and ERN GUARD-Heart webinars ([[sources/arrhythmia-genetics-mgenetik-2025|MedGenetik 2025]]).
- **Source-extraction caveat:** PMC XML conversion of [[sources/Standards-Interpretation-Sequence-GenetMed-2015|Richards 2015]] omitted Tables 1–6 (including the formal Table 5 combining matrix and Table 6 frequency cutoffs); only prose-verified descriptions are retained here.

## Knowledge Gaps

- **No systematic downgrade-notification infrastructure:** Most centers lack automated EHR workflows to recall families when a variant shifts from P/LP to VUS or vice versa.
- **Clinical inertia after downgrades:** Invasive therapies (e.g., ICDs) are difficult to reverse once implanted under an earlier classification.
- **Disputed ≠ permanently benign & curation lag:** ClinGen curations can lag emerging literature by years, and academic center access creates global equity barriers.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Cascade-Family-Screening]] · [[concepts/Incidental-and-Secondary-Cardiovascular-Variants]]
- [[concepts/Genetic-Testing-in-Cardiomyopathy]] · [[concepts/Genetic-Testing-in-Arrhythmias]] · [[concepts/Genetic-Testing-in-AF]] · [[concepts/DTC-Genetic-Testing]]
- [[concepts/Channelopathies]] · [[entities/Cardiomyopathy]] · [[concepts/iPSC-Derived-Cardiomyocytes]]

### Sources
- [[sources/Standards-Interpretation-Sequence-GenetMed-2015]]
- [[sources/Rhythm-Rhythm-Asia-Europace-2022]]
- [[sources/Investigation-Decedents-Sudden-HR-2021]]
- [[sources/clingen-summary-2026-05-09]]
- [[sources/arrhythmia-genetics-mgenetik-2025]]
- [[sources/incident-gene-aha-2023]]
- [[sources/HCM-AHA-2024]]
- [[sources/genetic-cmp-jcf-2018]]
- [[sources/genetic-test-aha-2020]]
