---
dg-publish: true
title: "Noncoding RNA in Cardiovascular Disease"
tags: [noncoding-RNA, microRNA, lncRNA, RNA-therapeutics, extracellular-RNA, cardiac-hypertrophy, atherosclerosis]
last_updated: 2026-12-26
aliases: ["Long Noncoding RNA", "Long Noncoding RNA in CVD", "lncRNA", "ncRNA", "exRNA"]
summary: "Regulatory RNA classes (>80% of the transcribed genome) encompassing miRNA, snoRNA, Y-RNA, tsRNA, circRNA, lncRNA (>30,000 transcripts), and extracellular RNA, alongside approved siRNA drugs (inclisiran, patisiran) and investigational anti-miRs."
---

# Noncoding RNA in Cardiovascular Disease

## Introduction

Noncoding RNAs (ncRNAs) comprise >80% of the transcribed human genome, regulating cardiac development, hypertrophy, lipid metabolism, vascular remodeling, and arrhythmia without translating into protein ([[sources/noncoding-rna-aha-2020|AHA 2020 Noncoding RNA]], rating: high). Spanning small ncRNAs (miRNA, snoRNA, Y-RNA, tsRNA), long ncRNAs (>200 nt; >30,000 transcripts), circular RNAs, and circulating extracellular RNA, this biology underpins clinically approved siRNA drugs (inclisiran, patisiran) and emerging anti-miR therapies.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Clinical RNA biomarkers & therapeutics | Approved siRNA drugs (*PCSK9* inclisiran; *TTR* patisiran) target protein-coding mRNAs; endogenous circulating ncRNAs (miRNA/lncRNA/circRNA) remain **investigational biomarkers** without standardized assays | No dedicated clinical guideline endorses endogenous exRNA biomarkers; lncRNA therapeutics lack clinical-stage candidates due to large size | AHA 2020: Scientific statement (no formal COR/LOE) |

Source: [[sources/noncoding-rna-aha-2020|AHA 2020 Noncoding RNA]] (high).

## Detailed Discussion

### Major Noncoding RNA Classes

| ncRNA Class | Size / Biogenesis | Representative Cardiovascular Examples & Roles | Key Technical / Translational Caveat |
| --- | --- | --- | --- |
| microRNA (miRNA) | 17–22 nt; Microprocessor → Dicer → RISC | Exercise ↑ miR-21/150/222/17-3p, ↓ miR-1/133a/208; clinical anti-miR-92a (`NCT03603431`/`NCT03494712`) & CDR132L anti-miR-132 (`NCT04045405`) | Promiscuous (100s of targets); AAV-miR-199 porcine MI showed dose-dependent toxicity |
| snoRNA | 60–200 nt; nucleolar rRNA/snRNA mod | *Rpl13a* (oxidative stress, doxorubicin cardiotoxicity); *Snora73* (cholesterol); FHS stroke link (SNO1402) | Dysregulated in tetralogy of Fallot |
| Y-RNA | 83–112 nt (blood s-RNY 20–40 nt) | Plasma elevated in CAD; CDC EV-YF1 reduces mouse MI infarct mass & Ang II hypertrophy | Unproven human diagnostic utility |
| tsRNA (tiRNA / tRF) | Angiogenin halves / T- or D-loop fragments | Stress-induced tiRNAs (stroke/ischemia); tRFs drive hypertrophy via *Timp3* | Modifications block sequencing (require AlkB pre-treatment) |
| circRNA | Back-spliced, RNase R-resistant | `circANRIL` (atheroprotective), `circ_lrp4` (SMC proliferation), `CDR1as` (63× miR-7 sites) | Low plasma copy numbers limit biomarker use |
| lncRNA | >200 nt; Pol II, capped/spliced (>30,000) | Guides, scaffolds, decoys, ceRNAs (detailed table below) | Nuclear/cis localization resists siRNA; large size blocks AAV/LNP delivery |
| exRNA | All classes in EVs / lipoproteins / RBPs | FHS atlas (n=2,763); AF (miR-21/150), MI (miR-208b/1/133) | Bulk plasma cannot identify tissue origin; poor cross-kit reproducibility |

### Long Noncoding RNAs (lncRNAs) by Cardiovascular Domain

| Domain | Key lncRNAs | Mechanism / Disease Link |
| --- | --- | --- |
| CVD risk loci | *ANRIL* (9p21.3), *MIAT*, *H19* | *ANRIL* scaffolds CDKN2A/B (circular form atherogenic; stroke); *MIAT* binds miR-150-5p (MI/stroke prognosis); *H19* boosts IGF2/SREBP-1c (CAD, AAA) |
| Lipids & metabolism | *MALAT1*, *LeXis*, *MeXis*, *APOA1-AS*/*APOA4-AS*, *CHROME* | *LeXis* blocks *Srebf2* synthesis; *MeXis* promotes *Abca1* efflux (DDX17); *CHROME* sponges miR-27b/-33a/-33b/-128 |
| Hypertrophy & HF | *Mhrt/MHRT*, *Chast*, *Chaer* | *Mhrt* modulates *Myh6*/*Myh7* via Brg1 (cardioprotective); *Chast* blocks autophagy (Plekhm1); *Chaer* hits PRC2 (silencing protects) |
| Vascular & stroke | *PUNISHER*, *MEG3*, *GATA6-AS*, *LincRNA-p21*, *Snhg12* | Angiogenesis and SMC restraint; *Malat1*/*Snhg12* upregulated post-OGD in brain endothelium |

Experimental loss/gain tools: ASOs/Gapmers, CRISPRi/CRISPRa, genomic deletions (>1 kb), ChIRP, CLIP, RNA-FISH, and ddPCR (valid ceRNA claims require coprecipitation, derepression on knockout, and binding-site mutation loss) ([[sources/noncoding-rna-aha-2020|AHA 2020]]).

## Other Subtopics & Evidences

- **Clinically translated RNA silencing:** GalNAc-siRNA inclisiran (*PCSK9*, sustained LDL-C lowering at 240 days) and LNP-siRNA patisiran (*TTR*, ATTR amyloidosis) validate targeted RNA therapeutics (see [[concepts/Gene-Silencing-Therapy|Gene Silencing Therapy]]).

## Knowledge Gaps

- **ceRNA stoichiometry & micropeptide boundary:** Most lncRNA/circRNA miRNA-sponging claims lack stoichiometric copy-number proof, and up to **20% of cardiac lncRNAs** (*DANCR*, *TUG1*, *JPX*, *myheart*, *UPPERHAND*) encode functional micropeptides.
- **Reproducibility & tiRNA paradox:** exRNA assays vary heavily by heparin/kit/biofluid; angiogenin drives angiogenesis yet its tiRNA halves inhibit endothelial tube formation.
- **Delivery ceiling:** No clinical-stage lncRNA drug exists due to large transcript size and cardiac targeting barriers.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Gene-Silencing-Therapy]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/Epigenetics-Cardiac-Arrhythmia]]
- [[entities/ATTR-Amyloidosis]] · [[entities/HCM]] · [[entities/Heart-Failure]] · [[entities/Atrial-Fibrillation]] · [[concepts/Lipoprotein-a]]

### Sources
- [[sources/noncoding-rna-aha-2020]]
