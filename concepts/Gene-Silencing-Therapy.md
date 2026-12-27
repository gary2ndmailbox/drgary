---
dg-publish: true
title: "Gene Silencing Therapy"
tags: [gene-therapy, channelopathies, RNA-interference, precision-medicine, RNA-therapeutics]
last_updated: 2026-12-26
aliases: ["RNA Interference", "Antisense Oligonucleotide Therapy", "GST"]
summary: "Reversible RNA-level attenuation (ASOs, siRNA, shRNA, CRISPRi, dominant-negative transfer) for gain-of-function and hepatic targets, spanning proven mortality benefit (vutrisiran ATTR-CM) to fatty-acid-conjugated cardiac programs (PLN PULSE Phase I)."
---

# Gene Silencing Therapy

## Introduction

Gene silencing therapy (GST) attenuates target gene expression at the RNA level without permanently altering DNA sequence, making it ideal for gain-of-function mutations and narrow therapeutic windows requiring titratability ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]], rating: high). While hepatic GalNAc/LNP siRNAs (vutrisiran, patisiran, inclisiran, zilebesiran) are clinically established, fatty-acid conjugation now enables the first non-viral cardiac siRNA trial (`NCT07241104`, *PLN*) ([[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Hepatic RNAi (ATTR-CM / lipids) | Approved, guideline-integrated therapies target hepatic mRNAs (vutrisiran mortality benefit in ATTR-CM; patisiran; inclisiran for *PCSK9*) | Reversible repeat dosing provides safety/stoppage flexibility over irreversible liver gene editing | Trial-backed approved therapies ([[sources/vutrisiran-attrcm-heliosb-nejm-2025\|HELIOS-B]], very high) |
| Cardiac/arrhythmia silencing | Investigational only (*PLN* p.R14del siRNA Phase I `NCT07241104`); cardiomyocyte delivery and durability remain key barriers | Tunable non-viral ASO/siRNA preferred over one-shot AAV where over-silencing causes opposite disease (*RYR2*→CRDS, *KCNH2*→LQT2) | No formal COR/LOE ([[sources/gene-therapy-arrhythmia-cjca-2026\|CJC 2026]], high) |

Sources: [[sources/vutrisiran-attrcm-heliosb-nejm-2025|HELIOS-B NEJM 2025]] (very high), [[sources/DCM-Lancet-2023|DCM Lancet 2023]] (very high), [[sources/gene-therapy-arrhythmia-cjca-2026|Gene Therapy CJC 2026]] (high), [[sources/noncoding-rna-aha-2020|AHA 2020 Noncoding RNA]] (high).

## Detailed Discussion

### Clinical-Stage and Preclinical Silencing Platforms

| Drug / Target | Modality & Delivery | Headline Outcome / Stage | Key Strategic Note |
| --- | --- | --- | --- |
| **[[concepts/TTR-Silencer-and-Editing-Therapy\|Vutrisiran]]** (*TTR*) | GalNAc-siRNA (SC 25 mg Q12W) | HELIOS-B (n=655): **TTR −81%**; **HR 0.72** death+CV events, **HR 0.65** mortality 42 mo (P=0.01); 6MWT +26.5 m, KCCQ +5.8 | First siRNA with proven cardiac mortality benefit |
| **Patisiran** (*TTR*) | LNP-siRNA (IV) | Phase 3 ATTR benefit; first approved CV-adjacent RNAi | Superseded operationally by quarterly SC GalNAc-siRNA |
| **Inclisiran** (*PCSK9*) | GalNAc-siRNA (SC) | Sustained LDL-C reduction at 240 d after 2 doses | Hepatic GalNAc limits use to liver-expressed targets |
| **[[entities/Zilebesiran\|Zilebesiran]]** (*AGT*) | GalNAc-siRNA (SC 800 mg) | >90% AGT drop 24 wk; −22.5/−10.8 mmHg 24-h BP (n=8) | Non-genetic target; blunted by high salt, boosted by irbesartan |
| ***PLN* p.R14del** | SC siRNA (**PULSE `NCT07241104`**), palmitate-ASO, DWORF, CRISPR KO | **Phase I** (LVEF ≤45%, EMB mRNA); mouse ASO **tripled survival** (7.5→24+ wk, 50% PLN drop); DWORF cleared SR/ER clusters (7–8→17–20 wk); CRISPR KO (15–20% drop) | Only non-viral re-dosable arrhythmia gene-therapy trial |
| ***CALM1*** / ***CASQ2*-R33Q** / ***RYR2*** | Palmitate-ASO / siRNA / shRNA | *CALM1* ASO >85% silencing abolished VT (4 wk); *CASQ2* siRNA ~60% drop (3 doses q2wk) | Allele-specific RNAi impractical across heterogeneous loci |
| **Anti-miRs** (`CDR132L`, anti-miR-92a) | LNA-anti-miR | Phase I (`NCT04045405`, `NCT03603431`/`NCT03494712`) | EU-approved LNA-anti-miR-155 exists for CTCL |

Sources: [[sources/vutrisiran-attrcm-heliosb-nejm-2025|HELIOS-B]], [[sources/zilebesiran-ht-nejm-2023|Zilebesiran NEJM 2023]] (high), [[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]], [[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]], [[sources/DCM-Lancet-2023|DCM Lancet 2023]], and [[sources/noncoding-rna-aha-2020|AHA 2020]].

## Other Subtopics & Evidences

- **Dominant-negative transfer & CRISPRi:** Adenoviral *KCNH2*-G628S prolonged porcine atrial APD but faded by day 21; dCas9-KRAB CRISPRi enables DNA-break-free transcriptional repression ([[sources/gene-therapy-arrhythmia-2025|Gene Therapy 2025]]).
- **Fatty-acid conjugation breakthrough:** Palmitate and docosanoic acid linkers improve striated-muscle tropism, unlocking non-viral ASO/siRNA delivery outside the liver ([[sources/gene-therapy-arrhythmia-cjca-2026|CJC 2026]]).

## Knowledge Gaps

- **Myocardial delivery & durability trade-off:** Repeated siRNA dosing (q2–4 wk in mice) lacks head-to-head durability comparisons against AAV-shRNA, while cardiomyocyte uptake remains far below hepatic GalNAc efficiency.
- **Transient viral expression & large RNAs:** Adenoviral AF constructs fail long-term durability; lncRNAs remain too large for current vectors.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Gene-Therapy-in-Arrhythmia]] · [[concepts/SupRep-Therapy]] · [[concepts/AAV-Gene-Delivery]] · [[concepts/Cardiac-Gene-Editing]] · [[concepts/Noncoding-RNA-in-CVD]]
- [[entities/ATTR-Amyloidosis]] · [[concepts/TTR-Silencer-and-Editing-Therapy|Vutrisiran]] · [[entities/Zilebesiran]] · [[entities/NDLVC]] · [[entities/RYR2]] · [[entities/CPVT]] · [[entities/Long-QT-Syndrome]] · [[entities/DCM]]

### Sources
- [[sources/gene-therapy-arrhythmia-cjca-2026]]
- [[sources/DCM-Lancet-2023]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/noncoding-rna-aha-2020]]
- [[sources/vutrisiran-attrcm-heliosb-nejm-2025]]
- [[sources/zilebesiran-ht-nejm-2023]]
