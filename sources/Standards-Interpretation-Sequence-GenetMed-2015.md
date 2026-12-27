---
dg-publish: true
title: "Standards and guidelines for the interpretation of sequence variants: a joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology."
date_ingested: 2026-12-26
source_type: consensus
Citation: "Richards S, Aziz N, Bale S, Bick D, Das S, Gastier-Foster J, et al.. Standards and guidelines for the interpretation of sequence variants: a joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology. Genet Med. 2015 May. doi:10.1038/gim.2015.30"
DOI: "https://doi.org/10.1038/gim.2015.30"
tags: [humans, case-control-studies, gene-frequency, genetic-testing, genetic-variation, mutation, odds-ratio, sequence-analysis-dna, consensus]
rating: very high
raw_path: raw/Standards-Interpretation-Sequence-GenetMed-2015.md
---

# ACMG/AMP Standards and Guidelines for the Interpretation of Sequence Variants (2015)

## Authors, Journal, Affiliations, Type, DOI

- **Authors:** Richards S, Aziz N, Bale S, Bick D, Das S, Gastier-Foster J, et al.
- **Journal:** *Genetics in Medicine* (2015 May)
- **Affiliations / Organizations:** Joint workgroup convened by the American College of Medical Genetics and Genomics (ACMG), the Association for Molecular Pathology (AMP), and the College of American Pathologists (CAP), comprising clinical laboratory directors and clinicians.
- **Type:** Joint consensus recommendation (`PMID: 25741868`, `PMC4544753`)
- **DOI:** https://doi.org/10.1038/gim.2015.30

## Overview

This joint ACMG/AMP consensus recommendation establishes standardized terminology and an evidence-based framework for interpreting Mendelian sequence variants detected by genotyping, single-gene testing, multigene panels, exome sequencing, and genome sequencing in CLIA-approved clinical laboratories. It recommends replacing "mutation" and "polymorphism" with "variant" qualified by a five-tier classification: pathogenic, likely pathogenic, uncertain significance, likely benign, and benign, defining "likely" as >90% certainty. Evidence criteria are organized across pathogenic weights (very strong `PVS1`, strong `PS1`–`PS4`, moderate `PM1`–`PM6`, supporting `PP1`–`PP5`) and benign weights (stand-alone `BA1`, strong `BS1`–`BS4`, supporting `BP1`–`BP7`), alongside HGVS nomenclature, reporting, reanalysis, and orthogonal confirmation standards. The guideline explicitly excludes somatic variants, pharmacogenomic variants, and multigenic complex-trait alleles from Mendelian pathogenicity assertions.

## Keywords

ACMG/AMP guidelines, sequence variant interpretation, five-tier classification, pathogenic, likely pathogenic, variant of uncertain significance, likely benign, benign, HGVS nomenclature, in silico prediction, population databases, ClinVar, segregation analysis, de novo variants, functional studies, clinical reporting, variant reanalysis, genes of uncertain significance, mitochondrial variants

## Key Takeaways

### Workgroup Development and Scope

Convened in 2013, the ACMG/AMP/CAP workgroup surveyed over 100 US and Canadian sequencing laboratories listed in GeneTests.org (first survey February 2013: >45 responding laboratories, >75 attendees at the ACMG open forum, 11 shared internal protocols). A second survey (August 2013, sent via GeneTests.org and the AMP listserv of ~2,000 members) drew >33 laboratory responses supporting the framework. At the November 2013 AMP workshop (>50 attendees), although a majority favored a numeric point system, the workgroup rejected point assignment because quantitative weighting was not yet scientifically supported for all evidence types. Clinical molecular testing should occur in a CLIA-approved laboratory with interpretation by a board-certified clinical molecular geneticist, molecular genetic pathologist, or equivalent.

Scope includes Mendelian (and overview guidance for mitochondrial) variants in genes with definitive disease roles. Pathogenicity applies to the variant independent of whether it explains an individual patient's presentation. It is not intended for somatic cancer variants, pharmacogenomic alleles, complex non-Mendelian traits, or gene-discovery research.

### Five-Tier Terminology and Nomenclature

"Mutation" and "polymorphism" (historically >1% frequency) cause confusion and should be replaced by "variant" with one of five modifiers, reported with respect to a specific condition and inheritance pattern (e.g., `c.1521_1523delCTT` [`p.Phe508del`], pathogenic, cystic fibrosis, autosomal recessive).

| Tier | Clinical Meaning / Certainty Threshold | Recommended Clinical Use |
| --- | --- | --- |
| Pathogenic (P) | Disease-causing; highest evidence tier | May be used in clinical decision-making alongside other clinical information when possible |
| Likely pathogenic (LP) | >90% certainty of being disease-causing (vs IARC 95%) | May be used in clinical decision-making when combined with other evidence of disease; pursue follow-up testing to reclassify toward P |
| Uncertain significance (VUS) | Insufficient or conflicting pathogenic/benign evidence | Do not use for clinical decision-making; pursue reclassification efforts; additional patient monitoring may be prudent |
| Likely benign (LB) | >90% certainty of being benign | Conclude not causative when combined with other clinical information (e.g., non-segregation) |
| Benign (B) | Not disease-causing | Conclude not causative of the patient's disorder |

Internal sub-classification of VUSs is acceptable. The workgroup rejected cytogenetic microarray CNV phrasing ("uncertain clinical significance - likely pathogenic/benign") to avoid diluting stronger sequence-variant evidence.

- **HGVS Nomenclature:** Use Human Genome Variation Society (HGVS) nomenclature with genome build (e.g., `hg19`), complete RefSeq or Locus Reference Genomic (LRG) reference sequence with version, and DNA/coding/protein descriptions (`g.`, `c.` with A of ATG as position 1, `p.`, `m.`). Evaluate alternate clinically relevant transcripts.
- **Three ACMG exceptions to HGVS:** (1) `X` remains acceptable alongside `*` and `Ter` for nonsense variants; (2) number exons according to the chosen reference transcript; (3) use "pathogenic" rather than "affects function."

### Databases and Computational (In Silico) Tools

Population databases (e.g., 1000 Genomes, NHLBI ESP Exome Variant Server, ExAC with >60,000 exomes including ~two-thirds of ESP) may contain pathogenic variants or subclinical disease and must be checked for ancestry matching, read depth, cohort health status, and relatedness. Disease databases frequently propagate misclassified or duplicated observations (watch overlapping authorships/institutions). Laboratories should track variants internally and contribute assertions and evidence to public repositories such as ClinVar under HIPAA compliance.

| In Silico Tool Category | Examples Cited | Reported Performance | Interpretation Rule |
| --- | --- | --- | --- |
| Missense prediction | PolyPhen2, SIFT, MutationTaster | 65–80% accuracy on known disease variants; low specificity (over-predicts deleteriousness); less reliable for mild effects | Combine multiple concordant tools as a single piece of supporting evidence (`PP3`/`BP4`); never use as sole basis |
| Splice-site prediction | Splicing algorithms (exonic/intronic) | Sensitivity ~90–100%; specificity ~60–80% | Confirm predicted splice defects with RNA or protein analysis when possible |

### ACMG/AMP Evidence Criteria Framework (Prose-Verified Specifications)

The guideline assigns pathogenic criteria as very strong (`PVS1`), strong (`PS1`–`PS4`), moderate (`PM1`–`PM6`), and supporting (`PP1`–`PP5`), and benign criteria as stand-alone (`BA1`), strong (`BS1`–`BS4`), and supporting (`BP1`–`BP7`). Note that the raw prose overview says `BP1–6` once while providing a dedicated `BP7` section below. Criteria can be upgraded or downgraded with professional judgment (e.g., `PM3` upgraded to strong with multiple in-trans observations; `PP1` upgraded to moderate/strong with robust multi-family segregation).

| Category & Weight | Code(s) | Summary and Key Caveats from Source Text |
| --- | --- | --- |
| Pathogenic: Very Strong | `PVS1` | Null variants (nonsense, frameshift, canonical +/−1 or 2 splice sites, initiation codon, single/multi-exon deletion). Confirm loss-of-function is an established disease mechanism (e.g., heterozygous nonsense in MYH7 is not PVS1 for dominant HCM, unlike CFTR for recessive CF). Caution in last exon or last 50 bp of penultimate exon (escapes NMD), alternate transcripts, exons lacking known pathogenic variants (especially incidental findings), and splice sites without RNA/protein confirmation. |
| Pathogenic: Strong | `PS1` | Same amino acid change as an established pathogenic variant via a different nucleotide change; rule out DNA-level splicing disruption. |
| Pathogenic: Strong | `PS2` | De novo variant with maternity and paternity confirmed by identity testing, consistent family history, and specific matching phenotype (e.g., NIPBL in Cornelia de Lange). |
| Pathogenic: Strong | `PS3` | Well-established functional studies reflecting biological environment and full protein function (e.g., patient-tissue enzymatic assay, RNA/minigene splicing assays). Validate reproducibility and specimen integrity. |
| Pathogenic: Strong | `PS4` | Case-control enrichment. Well-phenotyped cases and controls required; modest Mendelian variants typically show OR ≥3, highly penetrant variants higher (e.g., APOE E4/E4 vs E3/E3 OR 13, CI ~10–16). Always inspect CI (CI crossing 1.0 gives little confidence). |
| Pathogenic: Moderate | `PM1` | Mutational hotspot and/or critical, well-established functional domain lacking benign variation. |
| Pathogenic: Moderate | `PM2` | Absent from (or below expected carrier frequency for recessive disease in) large race-matched population/control cohorts (>1,000 individuals) with sufficient read depth. Private benign variants exist, so absence is never strong evidence alone. |
| Pathogenic: Moderate | `PM3` | For recessive disorders, detected in trans with a known pathogenic variant (may upgrade to strong with multiple observations; control for random co-occurrence if present in population). |
| Pathogenic: Moderate | `PM4` | Protein length changes from in-frame deletions/insertions (outside repetitive/non-conserved regions) or stop-loss variants; larger/conserved changes carry greater weight. |
| Pathogenic: Moderate | `PM5` | Novel missense at the same amino acid position as a different pathogenic missense change; caution regarding conservative substitutions and phenotypic pleiotropy (e.g., FGFR3 Lys650 variants). |
| Pathogenic: Moderate | `PM6` | Assumed de novo variant without identity confirmation of biological parentage. |
| Pathogenic: Supporting | `PP1` | Co-segregation with disease in affected family members (indicates locus linkage, not variant causality; check age-related penetrance, phenocopies, distant relatives, LD). May upgrade to moderate or strong across multiple ethnically diverse families. |
| Pathogenic: Supporting | `PP2` | Missense variant in a gene with a low rate of benign missense variation where missense variants are a common mechanism of disease. |
| Pathogenic: Supporting | `PP3` | Multiple lines of computational evidence agree on a deleterious effect (do not use if tools disagree). |
| Pathogenic: Supporting | `PP4` | Patient phenotype/family history highly specific for a single genetic etiology (requires high clinical sensitivity, well-defined non-overlapping syndrome such as Gorlin syndrome, low benign gene variation, consistent inheritance). |
| Pathogenic: Supporting | `PP5` | Reputable source recently reports variant as pathogenic without available underlying evidence; do not use if underlying evidence is available to apply directly. |
| Benign: Stand-Alone | `BA1` | Allele frequency >5% in a control/general population database (e.g., ESP, 1000 Genomes, ExAC). |
| Benign: Strong | `BS1` | Allele frequency greater than expected for the disorder in a control population. |
| Benign: Strong | `BS2` | Observed in a healthy adult individual for a fully penetrant early-onset recessive (homozygous), dominant (heterozygous), or X-linked (hemizygous) disorder. |
| Benign: Strong | `BS3` | Well-established functional studies show no damaging effect on protein function or splicing. |
| Benign: Strong | `BS4` | Lack of segregation in affected family members (exclude phenocopies, mild manifestations, non-paternity/adoption, and incomplete/age-dependent penetrance). |
| Benign: Supporting | `BP1` | Missense variant in a gene where primarily truncating variants cause disease (e.g., ASPM in autosomal recessive primary microcephaly). |
| Benign: Supporting | `BP2` | Observed in trans with a pathogenic variant for a dominant disorder (may even be stand-alone in validated models like CFTR), or in cis with a pathogenic variant in recessive disorders. |
| Benign: Supporting | `BP3` | In-frame deletion/insertion in a repetitive region without known function (or non-conserved region). |
| Benign: Supporting | `BP4` | Multiple lines of computational evidence agree on no impact on gene or gene product (non-human mammalian conservation in conserved region may provide strong benign evidence). |
| Benign: Supporting | `BP5` | Variant found in a case with an alternate molecular basis for disease (stronger in dominant than recessive disorders; avoid if second variant modifies severity or in multigenic diseases like Bardet-Biedl syndrome). |
| Benign: Supporting | `BP6` | Reputable source recently reports variant as benign without available evidence; do not use if underlying evidence is available. |
| Benign: Supporting | `BP7` | Synonymous variant with no predicted splicing impact (consensus or cryptic site) and nucleotide not evolutionarily conserved (with `BP4`, can classify novel synonymous variants as Likely Benign). |

*(The exact criterion-combining rules matrix from Table 5 and disease allele-frequency examples from Table 6 are not extracted in the raw PMC XML text file; see Limitations below.)*

### Clinical Reporting, Reanalysis, and Special Considerations

| Report / Domain | Key Recommendations |
| --- | --- |
| Results & Interpretation | Tabulate variants using HGVS nomenclature (genomic/cDNA/protein, gene, disease, inheritance, exon, zygosity, classification). Group WES/WGS findings by established association, likely association, and incidental/secondary findings. Cite references and summarize (avoid raw "damaging" scores) in silico predictions; address reduced penetrance and variable expressivity. |
| Methodology & Confirmation | Specify nucleic acid capture/analysis methods, assay limitations, HGNC gene names, RefSeq transcripts, and genome build. Orthogonally confirm all P/LP sequence variants for Mendelian disorders (e.g., re-extraction, parental testing, Sanger re-sequencing, restriction digest). |
| Variant Reanalysis | Clearly disclose laboratory reanalysis policies and fees. For VUSs and LP variants, suggest periodic clinician inquiry if no proactive update exists. Proactively amend reports when near-definitive classifications (P or B) change. |
| Genes of Uncertain Significance (GUS) | Do not apply standard Mendelian classification rules to unvalidated genes (every individual harbors ~1 de novo exome variant and ~100 de novo genome variants). Always classify GUS variants as Uncertain Significance. |
| Healthy / Incidental Findings | Lower prior probability warrants higher caution, stricter evidence thresholds, and awareness that penetrance is likely lower than in disease-ascertained cohorts. |
| Mitochondrial Variants | Use `m.` numbering against rCRS (GenBank `NC_012920`); report heteroplasmy/homoplasmy percentages and tissue context (>275 disease-associated mtDNA variants in MITOMAP). Standard truncating rules generally do not apply; evaluate nuclear genes as well. |
| Pharmacogenomics (PGx) | Uses star (`*`) alleles, haplotypes, and diplotypes. Use metabolic/response/risk terminology (rapid, intermediate, poor; responsive, resistant) rather than "pathogenic." |
| Common Complex Disorders | Over 1,200 GWAS risk alleles typically explain ≤10% of population variance and confer low relative risk. Do not use "pathogenic" or "likely pathogenic"; report incidentally found loci as "established/likely/uncertain risk allele." |
| Somatic Variants | Variable allele ratios and tumor heterogeneity require assay limit-of-detection disclosure, germline confirmation, and terms such as "driver," "passenger," "responsive," or "resistant." |
| Healthcare Provider Role | Comprehensive clinical data are essential (laboratories may refuse samples lacking clinical info). Pursue trio testing (proband + parents) in exome/genome sequencing when feasible; exercise heightened caution before irrevocable prenatal decisions based solely on LP variants. |

## Limitations of the document

- **Missing tables in raw XML extraction:** Tables 1–6 of the published article (population/disease database lists [Table 1], in silico tool lists [Table 2], summary pathogenic/benign criteria tables [Tables 3–4], the formal **combining-rules matrix [Table 5]**, and allele-frequency examples [Table 6]) were not extracted into `raw/Standards-Interpretation-Sequence-GenetMed-2015.md`. Accordingly, this wiki source page documents only specifications present in the raw prose and does not reconstruct Table 5 combining rules from memory.
- **Expert-opinion weighting without quantitative calibration:** The >90% "likely" certainty threshold is explicitly noted as arbitrary, and the workgroup acknowledged that most variants lack quantitative data to assign precise posterior probabilities.
- **Cross-gene generalization limits:** The criteria apply broadly across Mendelian disorders; gene- and disease-specific rule refinements (later developed by ClinGen Variant Curation Expert Panels) are needed because criterion applicability varies by gene mechanism.
- **Pre-gnomAD baseline:** Population database examples reflect 2015 resources (ESP, 1000 Genomes, ExAC >60,000 exomes), predating gnomAD and subsequent ACMG/AMP updates (e.g., PP5/BP6 deprecation and Bayesian point-based frameworks).
- **Non-Mendelian exclusions:** Does not establish formal scoring frameworks for mitochondrial heteroplasmy, somatic oncology, pharmacogenomics, or polygenic risk alleles.

## Key Concepts Mentioned

- [[concepts/Variant-Interpretation-and-Cardiogenetic-Workflow|Variant Reclassification]]
- [[concepts/Variant-Interpretation-and-Cardiogenetic-Workflow|ClinGen Gene Disease Validity]]
- [[concepts/Incidental-and-Secondary-Cardiovascular-Variants|ACMG Secondary Findings]]
- [[concepts/Incidental-and-Secondary-Cardiovascular-Variants|Incidental Cardiovascular Variants]]
- [[concepts/Genetic-Testing-in-Cardiomyopathy]]
- [[concepts/Genetic-Testing-in-Arrhythmias]]
- [[concepts/GWAS-Cardiac-Genetics]]
- [[concepts/Polygenic-Risk-Score]]
- [[concepts/Mitochondrial-Cardiomyopathy|Heteroplasmy]]
- [[concepts/Mitochondrial-Cardiomyopathy]]
- [[concepts/Sarcomere-Biology-and-Cardiomyopathy-Mechanisms|Haploinsufficiency]]
- [[concepts/Cascade-Family-Screening]]
- Five-tier variant classification
- HGVS nomenclature
- In silico prediction tools
- Genes of uncertain significance (GUS)
- Orthogonal variant confirmation
- Nonsense-mediated decay (NMD)
- Trio sequencing
- Pharmacogenomics

## Key Entities Mentioned

- [[concepts/Sarcomere-Biology-and-Cardiomyopathy-Mechanisms|MYH7]]
- [[entities/HCM]]
- ClinVar
- ExAC
- 1000 Genomes
- NHLBI Exome Sequencing Project (ESP)
- MITOMAP
- PolyPhen2
- SIFT
- MutationTaster
- CFTR
- NIPBL
- FGFR3
- ASPM
- SLC26A4
- APOE
- Cornelia de Lange syndrome
- Gorlin syndrome
- Pendred syndrome
- Bardet-Biedl syndrome
- Cystic fibrosis
- Primary microcephaly

## Wiki Pages Updated

- `wiki/sources/Standards-Interpretation-Sequence-GenetMed-2015.md`
