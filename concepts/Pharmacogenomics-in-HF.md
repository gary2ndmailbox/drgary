---
dg-publish: true
title: "Pharmacogenomics in Heart Failure"
tags: [pharmacogenomics, heart-failure, precision-medicine, beta-blockers, CYP450]
last_updated: 2026-12-26
aliases: ["HF Pharmacogenomics"]
summary: "Inherited pharmacokinetic (CYP2D6, CYP3A5) and pharmacodynamic (ADRB1, GRK5, GNB3) variants modulating beta-blocker, H-ISDN, and tacrolimus efficacy and toxicity in heart failure and heart transplant."
---

# Pharmacogenomics in Heart Failure

## Introduction

Pharmacogenomics in heart failure (HF) evaluates how inherited pharmacokinetic and pharmacodynamic variants alter drug efficacy, dosing, and toxicity across guideline-directed therapies and post-transplant immunosuppression ([[sources/HF-Precision-Medicine-AHA-2019|AHA 2019 HF Precision Medicine]], rating: high). While preemptive panels and CPIC guidance exist for *CYP3A5*-tacrolimus and *CYP2D6*-metoprolol, most HF pharmacodynamic associations remain investigational rather than standard clinical practice ([[sources/consumer-genetictest-aha-2025|AHA 2025 DTC-GT]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| *CYP3A5* and tacrolimus (post-transplant) | CPIC recommends **1.5–2× higher initial tacrolimus doses** in *CYP3A5* extensive or intermediate metabolizers to reach therapeutic troughs faster and reduce rejection | Supported by RCT showing faster day-3 target attainment; meta-analysis OR 1.32 (P=0.04) for rejection with standard dosing | CPIC guideline recommendation (no ACC/AHA COR/LOE) |
| *CYP2D6* and metoprolol | Royal Dutch Pharmacists Association advises switching poor/intermediate metabolizers to bisoprolol or reducing metoprolol 50–75% (ultrarapid: switch or up to 250%) | US FDA labeling only warns of interactions without genotype-based dose adjustments; no dedicated HK IMACE PGx guideline | DPWG guideline (no ACC/AHA COR/LOE) |
| *ADRB1*, *GRK5*, *GNB3* in HF | Not currently recommended for routine clinical prescribing; prospective replication required | *ADRB1* Arg389 benefit seen only with bucindolol (BEST), not carvedilol/metoprolol/bisoprolol | AHA 2019: Scientific statement (no formal COR/LOE) |

Sources: [[sources/HF-Precision-Medicine-AHA-2019|AHA 2019 HF Precision Medicine]] (high), [[sources/consumer-genetictest-aha-2025|AHA 2025 DTC-GT]] (high).

## Detailed Discussion

### Pharmacodynamic and Pharmacokinetic Variants

| Gene / Variant | Class / Drug(s) | Key Cohort / Trial Evidence | Clinical / Dosing Note |
| --- | --- | --- | --- |
| *ADRB1* Arg389Gly | Pharmacodynamic / bucindolol | BEST trial: Arg389 homozygotes showed **38% mortality reduction** vs no benefit in Gly389 carriers | Not replicated with carvedilol, metoprolol, or bisoprolol |
| *GRK5* Leu41 (vs Gln41) | Pharmacodynamic / beta-blockers | 2,460-patient HF cohort: Leu41 carriers showed no beta-blocker mortality benefit ("intrinsic beta-blockade") | Allele frequency **10× higher in Black (0.23) vs White (0.02)** patients |
| *GNB3* Thr825/Cys825 | Pharmacodynamic / H-ISDN | A-HeFT: Thr825 homozygotes had superior event-free survival with H-ISDN | Prospective replication underway (GRAFFITI trial) |
| *CYP2D6* (PM/IM/EM/UM) | Pharmacokinetic / metoprolol, carvedilol | Rotterdam Study: PMs had HR −8.5 bpm, BP −5 mmHg, and **4× higher bradycardia risk** | DPWG: switch to bisoprolol or adjust dose (50–75% reduction / up to 250% UM) |
| *CYP3A5* (EM/IM) | Pharmacokinetic / tacrolimus | Meta-analysis: lower troughs and rejection OR 1.32 (P=0.04) with standard dosing | CPIC: 1.5–2× starting dose (RCT-supported faster target attainment) |

Source: [[sources/HF-Precision-Medicine-AHA-2019|AHA 2019 HF Precision Medicine]].

### Implementation Strategy

- **Preemptive EHR-integrated genotyping:** Academic centers embed CLIA-validated multi-pharmacogene panels inside electronic health records to trigger point-of-order decision support, eliminating reactive testing delays ([[sources/HF-Precision-Medicine-AHA-2019|AHA 2019]]).

## Other Subtopics & Evidences

- **DTC-GT overlap:** Although 99% of individuals carry ≥1 actionable PGx variant, AHA 2025 cautions against unregulated third-party raw-data apps (note FDA waived confirmation solely for 23andMe *CYP2C19* clopidogrel/citalopram) ([[sources/consumer-genetictest-aha-2025|AHA 2025]]).

## Knowledge Gaps

- **Lack of class-wide beta-blocker replication:** *ADRB1* Arg389 associations remain restricted to bucindolol, and no genotype-stratified RCT clarifies whether standard beta-blockade retains mortality benefit in *GRK5* Leu41 carriers.
- **Small sample sizes and rare ADEs:** Most HF PGx findings lack replication cohorts, power for rare adverse events, and ancestry-stratified calibration.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[entities/Heart-Failure]] · [[concepts/Beta-Blockers]] · [[concepts/DTC-Genetic-Testing]] · [[concepts/Genetic-Testing-in-AF]]

### Sources
- [[sources/HF-Precision-Medicine-AHA-2019]]
- [[sources/consumer-genetictest-aha-2025]]
