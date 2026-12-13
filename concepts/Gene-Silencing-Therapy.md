---
dg-publish: true
title: "Gene Silencing Therapy"
tags: [gene-therapy, channelopathies, RNA-interference, precision-medicine, RNA-therapeutics]
last_updated: 2026-10-29
summary: "Gene silencing therapy (GST) is a class of gene therapy that attenuates expression of a target gene at the RNA level without altering the underlying DNA sequence."
---

# Gene Silencing Therapy

## Definition
Gene silencing therapy (GST) is a class of gene therapy that attenuates expression of a target gene at the RNA level without altering the underlying DNA sequence. It is primarily used to counteract gain-of-function or dominant-negative mutations. Key modalities include antisense oligonucleotides (ASOs), RNA interference (RNAi via siRNA/shRNA), and CRISPR interference (CRISPRi).

## Key Concepts
- **Antisense oligonucleotides (ASOs):** Single-stranded DNA or RNA sequences that bind complementary mRNA, promoting RNase H-mediated degradation or blocking translation. Deliverable without viral vectors. ([[sources/gene-therapy-arrhythmia-2025]])
- **PLN-R14del ASO (cardiomyopathy proof-of-concept):** In PLN-R14del mice, PLN-ASO prevented PLN protein aggregation, reduced cardiac dysfunction and improved survival — the leading RNA-level candidate for this treatment-resistant DCM subtype. ([[sources/DCM-Lancet-2023]], rating: very high)
- **Small interfering RNA (siRNA):** Double-stranded RNA incorporated into the RISC complex that cleaves complementary target mRNA. Used to silence mutant CASQ2-R33Q in CPVT: siRNA reduced mutant mRNA/protein by ~60% and prevented arrhythmias after 3 injections every 2 weeks (Bongianino 2017). ([[sources/gene-therapy-arrhythmia-2025]])
- **Short hairpin RNA (shRNA):** Viral-vector-encoded siRNA precursor enabling stable, long-term gene silencing. Core component of SupRep therapy — shRNA silences both WT and mutant endogenous transcripts, paired with shRNA-immune replacement cDNA. ([[sources/gene-therapy-arrhythmia-2025]])
- **CRISPRi:** Uses a catalytically inactive Cas9 (dCas9) with a guide RNA to block transcription without cleaving DNA. Emerging tool for cardiac gene silencing. ([[sources/gene-therapy-arrhythmia-2025]])
- **Allele-specific silencing:** Targets only the pathogenic allele by exploiting SNPs near the mutation site. Applied to RYR2 in CPVT1 — suppressed arrhythmias and restored junctional SR ultrastructure (Bongianino 2017). Limitation: variant-specific constructs needed for each mutation, impractical in highly heterogeneous diseases. ([[sources/gene-therapy-arrhythmia-2025]])
- **Dominant-negative gene transfer** (a form of GST): Delivery of a non-functional dominant-negative protein that outcompetes the endogenous channel. Examples in AF: dominant-negative KCNH2-G628S prolonged atrial APD and reduced AF inducibility in porcine models. ([[sources/gene-therapy-arrhythmia-2025]])
- GST is combined with replacement cDNA in SupRep therapy to achieve mutation-agnostic treatment of heterozygous channelopathies. ([[sources/gene-therapy-arrhythmia-2025]])
- **Clinical-stage siRNA — inclisiran (PCSK9):** N-acetylgalactosamine (GalNAc)-conjugated siRNA targeting PCSK9 mRNA in hepatocytes; 2'-O-methyl modifications improve stability and reduce immunogenicity; phase II trial showed sustained LDL-C reduction at 240 days after only 2 doses; liver targeting via GalNAc limits cardiac use. ([[sources/noncoding-rna-aha-2020]] — high)
- **Clinical-stage siRNA — patisiran (TTR):** Lipid nanoparticle–delivered siRNA targeting transthyretin; phase III trial demonstrated improvement across multiple clinical endpoints in ATTR amyloidosis; first approved RNA therapeutic for a cardiovascular-adjacent condition. ([[sources/noncoding-rna-aha-2020]] — high)
- **Clinical-stage siRNA — vutrisiran (TTR; HELIOS-B, NEJM 2025):** Next-generation GalNAc-siRNA (subcutaneous 25 mg Q12W) targeting hepatic TTR mRNA. Differs from patisiran (lipid nanoparticle IV) in delivery route and chemistry: phosphonothioate linkages + triantennary GalNAc ligand binding asialoglycoprotein receptor + increased 2'-O-methyl content → quarterly SC dosing. Achieves 81% serum TTR knockdown. Phase 3 HELIOS-B RCT (n=655): HR 0.72 for all-cause death + recurrent CV events (P=0.01); HR 0.65 for all-cause mortality through 42 months (P=0.01); 6MWT +26.5 m; KCCQ-OS +5.8 pts — all vs placebo in ATTR-CM. First siRNA therapeutic with proven mortality benefit in cardiac disease. ([[sources/vutrisiran-attrcm-heliosb-nejm-2025]] — very high)
- **Clinical-stage siRNA — zilebesiran (angiotensinogen):** the same GalNAc-hepatocyte logic as inclisiran, aimed at a haemodynamic rather than a metabolic target. A single subcutaneous dose of 800 mg suppressed serum angiotensinogen by >90% for 24 weeks and lowered 24-hour ambulatory pressure by −22.5/−10.8 mmHg at week 24 in eight patients with stage 1–2 hypertension; the effect was abolished by a high-salt diet and augmented by irbesartan. It is the clearest demonstration that RNAi can treat a chronic condition that is not itself genetic — the target is a normal gene being silenced for therapeutic effect, not a mutant one. ([[sources/zilebesiran-ht-nejm-2023]], rating: high)
- **Anti-miR clinical trials:** Anti-miR-92a (phase I; NCT03603431, NCT03494712); CDR132L/anti-miR-132 for maladaptive cardiac remodeling (phase I; NCT04045405); LNA-anti-miR-155-5p approved in EU for cutaneous T-cell lymphoma. ([[sources/noncoding-rna-aha-2020]] — high)
- **Key hurdles for cardiac RNA therapeutics:** (1) delivery to myocardium (hepatocyte targeting easy; cardiomyocyte targeting unresolved); (2) RNA chemistry optimisation for stability; (3) off-target suppression; (4) large RNA molecules (lncRNA) too large for current vectors. ([[sources/noncoding-rna-aha-2020]] — high)
- **Fatty-acid conjugation is the current answer to the delivery problem.** Conjugating siRNAs or ASOs to long-chain fatty acids — docosanoic acid, palmitate — markedly improves muscle tropism, and this is what made the cardiac ASO and siRNA programmes possible rather than AAV-dependent. ([[sources/gene-therapy-arrhythmia-cjca-2026]], rating: high)
- **Palmitate-conjugated CALM1 ASO: the clearest genotype-specific proof.** In hiPSC-CMs from a CALM1-p.F142L patient the ASO normalised action potentials; in CALM1-p.Asn98Ser knock-in mice, where caffeine and epinephrine provoked bidirectional VT, the ASO abolished it. Two numbers matter: it required **>85% silencing** of the mutant transcript, and the effect lasted only **4 weeks** — so this is a chronic-therapy model, not a cure. ([[sources/gene-therapy-arrhythmia-cjca-2026]])
- **Palmitate-conjugated PLN ASO tripled survival** in homozygous p.R14del mice (median 7.5 → 24 weeks) on a 50% reduction in PLN protein — the strongest efficacy signal of any cardiac ASO to date. ([[sources/gene-therapy-arrhythmia-cjca-2026]])
- **A subcutaneous siRNA against PLN p.R14del is in Phase I** (NCT07241104, PULSE): single- and multiple-ascending-dose cohorts in adults with LVEF ≤45%, with PLN mRNA measured in endomyocardial biopsy. It is the only non-viral programme among the five arrhythmia gene-therapy trials now running, and the first to test whether a cardiac RNA therapeutic can be dosed like a drug rather than like a procedure. ([[sources/gene-therapy-arrhythmia-cjca-2026]])
- **Tunability is the strategic advantage, not just a convenience.** Where over-silencing is itself pathogenic — *RYR2* silencing risking calcium release deficiency syndrome, *CALM* silencing risking loss of calmodulin, *KCNH2* silencing risking long QT — a re-dosable agent that can be stopped is fundamentally different from a single-shot viral construct that cannot. ([[sources/gene-therapy-arrhythmia-cjca-2026]])

## Contradictions / Open Questions
- **Durability of siRNA vs. shRNA:** siRNA-mediated silencing (e.g., allele-specific siRNA for CASQ2-R33Q in CPVT) required 3 injections every 2 weeks to maintain effect in mice — it is not a single-dose durable therapy. shRNA delivered via AAV provides stable long-term silencing but inherits all AAV re-dosing and immune limitations. No head-to-head durability comparison exists, and neither approach has human data. ([[sources/gene-therapy-arrhythmia-2025]])
- **Dominant-negative KCNH2 for AF — transient adenoviral expression:** Adenoviral delivery of KCNH2-G628S prolonged atrial APD and reduced AF inducibility in porcine models, but the effect was lost by day 21 when transgene expression was lost. Without a durable vector, this approach cannot transition to clinical use for a chronic disease like AF. The discrepancy between biological proof-of-concept and translational practicality is unresolved. ([[sources/gene-therapy-arrhythmia-2025]])

## Connections
- Part of [[concepts/Gene-Therapy-in-Arrhythmia]] — the parent overview
- Related to [[concepts/SupRep-Therapy]]
- Related to [[concepts/Gene-Therapy-Transduction-Threshold]] — why partial silencing is sufficient
- Related to [[concepts/AAV-Gene-Delivery]]
- Related to [[concepts/CRISPR-Cas9-in-Channelopathies]]
- Related to [[concepts/Noncoding-RNA-in-CVD]]
- Related to [[entities/CPVT]]
- Related to [[entities/Long-QT-Syndrome]]
- Related to [[entities/Atrial-Fibrillation]]
- Related to [[entities/ATTR-Amyloidosis]]
- Related to [[entities/Vutrisiran]]
- Related to [[entities/Zilebesiran]] — angiotensinogen siRNA in hypertension; the same platform used on a non-genetic, haemodynamic target
- Related to [[entities/RYR2]]
- Related to [[entities/KCNH2]]
- Related to [[entities/PLN]]
- Related to [[entities/DCM]]

## Sources
- [[sources/gene-therapy-arrhythmia-cjca-2026]]
- [[sources/DCM-Lancet-2023]]
- [[sources/gene-therapy-arrhythmia-2025]]
- [[sources/noncoding-rna-aha-2020]]
- [[sources/vutrisiran-attrcm-heliosb-nejm-2025]]
- [[sources/zilebesiran-ht-nejm-2023]]
