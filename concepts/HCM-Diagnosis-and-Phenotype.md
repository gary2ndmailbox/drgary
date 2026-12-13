---
dg-publish: true
title: "HCM: Diagnosis, Genetics and Phenotype"
tags: [hypertrophic-cardiomyopathy, diagnosis, phenotype, genotype, genetics, cardiac-mri, cascade-screening]
last_updated: 2026-11-20
---

# HCM: Diagnosis, Genetics and Phenotype

**Detail pages.** [[entities/MYBPC3]] · [[entities/MYH7]] · [[concepts/Fabry-Cardiomyopathy]] · [[entities/Anderson-Fabry-Disease]] · [[concepts/Danon-Disease]] · [[concepts/HCM-AI-ECG-Scar]] · [[concepts/Late-Gadolinium-Enhancement]] · [[concepts/ECG-Ventricular-Hypertrophy]]

## Definition

Hypertrophic cardiomyopathy is the most common monogenic cardiac disorder, affecting approximately 1 in 500 adults. It is defined by phenotype, not genotype: increased left ventricular wall thickness in one or more segments unexplained by abnormal loading conditions or infiltration, with a threshold of 15 mm in an adult, 13 mm in a first-degree relative of an index case and a z-score above 2 in a child. A causal sarcomeric variant is found in only 40–60% of patients, and the remainder are not gene-negative by default — a polygenic contribution is measurable, and an overlapping minority have a phenocopy. The genetics of HCM is therefore the problem of discriminating three populations that look identical on echocardiography: sarcomeric disease, polygenic disease and mimics. Risk estimation begins only once the phenotype is established and is on [[concepts/HCM-Risk-SCD]]. ([[sources/esc-cmp-2023]], rating: very high; [[sources/HCM-NEJM-2025]], rating: very high)

## Key Concepts

### Diagnostic Criteria

| Population | Threshold | Caveat |
|---|---|---|
| Adult, index case | Maximum LV wall thickness ≥15 mm in any segment | Must be unexplained by abnormal loading conditions or infiltration |
| Adult, first-degree relative | ≥13 mm | Same caveat; the lower threshold reflects pre-test probability |
| Child | Wall thickness z-score >2 | Indexed to body surface area |

(Table: [[sources/esc-cmp-2023]], rating: very high)

- **Diagnosis rests on phenotype, not genotype.** A negative genetic test does not exclude disease and a positive one does not establish it, so the wall-thickness criterion remains the definition. ([[sources/esc-cmp-2023]])
- **The threshold differs by population for a reason.** The 13 mm cut-off for relatives and the z-score for children are pre-test-probability adjustments, not separate diseases. ([[sources/esc-cmp-2023]])

### Clinical Suspicion and Initial Assessment

- **The initial work-up comprises history, a three- to four-generation pedigree, ECG, echocardiography, CMR and first-line laboratory testing,** with genetic testing and family cascade screening added once HCM is confirmed. ([[sources/esc-cmp-2023]])
- **Echocardiography is usually decisive for obstruction,** but a normal resting gradient does not exclude it — provocation is required before nonobstructive disease is accepted. ([[sources/HCM-NEJM-2025]], rating: very high)
- **The definition is exclusionary,** so the diagnosis is only as secure as the work-up that excludes loading conditions and infiltration; CMR identifies mimics and family testing detects the phenocopies. ([[sources/HCM-NEJM-2025]])
- **Family evaluation is part of the diagnosis, not an afterthought.** Cascade testing detects both affected relatives and phenocopies, and gene-positive relatives with normal wall thickness need longitudinal follow-up rather than discharge. ([[sources/HCM-NEJM-2025]])

### Imaging

- **CMR is recommended at baseline (Class I, Level B).** It detects apical and lateral hypertrophy missed by echocardiography, apical aneurysm and myocardial fibrosis; LGE is present in about 65% of patients, and CMR is the non-invasive standard for measuring wall thickness. ([[sources/esc-cmp-2023]]; [[sources/HCM-NEJM-2025]])
- **Cardiac CT and PET are problem-solving alternatives** — CT when MRI is contraindicated and for epicardial disease or myocardial bridging, PET for ischaemia and microvascular perfusion. ([[sources/HCM-NEJM-2025]])
- **Fibrosis imaging is a diagnosis question as well as a risk question.** The LGE patterns that characterise HCM, and the patterns that instead suggest amyloid or Fabry disease, are on [[concepts/Late-Gadolinium-Enhancement]]. ([[sources/HCM-NEJM-2025]])
- **Machine learning is entering the pathway but not the guideline.** An explainable model detects and localises LV scar from a 12-lead ECG with an F1 of 89% on external validation, which would matter most where CMR is unavailable; no guideline incorporates it and it cannot quantify scar. See [[concepts/HCM-AI-ECG-Scar]]. ([[sources/lvh-scar-aiecg-naturesr-2025]], rating: high)

### Invasive Haemodynamic Assessment

- **Catheterisation is required when non-invasive data are inconclusive,** to document a resting or provoked gradient ≥50 mmHg before septal reduction. ([[sources/hemodynamics-circ-2012]], rating: high)
- **Provoke in a fixed sequence: Valsalva, then post-extrasystolic potentiation, then isoproterenol,** the last being the most sensitive manoeuvre for labile obstruction. Post-procedurally both resting and provoked gradients are repeated, and a residual provocable gradient ≥50 mmHg indicates an incomplete result. ([[sources/hemodynamics-circ-2012]])
- **The technique itself** — the Braunwald–Brockenbrough sign, transseptal versus retrograde access and catheter entrapment — is set out on [[concepts/LVOTO]]. ([[sources/hemodynamics-circ-2012]])

### Genetic Architecture

- **Diagnostic yield is contested between sources.** Approximately 40–60% of patients have a causal sarcomeric variant identified, with the highest likelihood in young patients and those with familial disease; one major review puts the figure at about 40% of those tested. ([[sources/esc-cmp-2023]], rating: very high; [[sources/HCM-NEJM-2025]], rating: very high)
- **The core sarcomeric genes** are MYBPC3, the most common, and MYH7, together accounting for about 45% and 35% of gene-positive cases respectively. Also causal: TNNT2, TNNI3, MYL2, MYL3, ACTC1 and TPM1 — at least eight genes in total. ([[sources/HCM-NEJM-2025]]; [[sources/esc-cmp-2023]])
- **ClinGen gene-disease validity, 2026-05-09.** Definitive for HCM: MYBPC3, MYH7, TNNI3, TNNC1, TPM1, FHOD3, CSRP3 (semidominant), ACTC1 and ALPK3 (autosomal recessive definitive, autosomal dominant strong). PLN is definitive for intrinsic cardiomyopathy spanning the hypertrophic–dilated spectrum. ([[sources/clingen-summary-2026-05-09]], rating: high)
- **Genes that should not be reported as pathogenic for HCM:** CALR3, MYH6, CASQ2, DSP (for HCM specifically), VCL, KCNQ1 and ANKRD1 are all disputed; RYR2 has only limited evidence. Broad legacy panels may therefore return false-positive results. See [[concepts/ClinGen-Gene-Disease-Validity]]. ([[sources/clingen-summary-2026-05-09]])
- **MYBPC3 mutation burden.** More than 350 individual MYBPC3 mutations are described, over 60% of them truncating. Most heterozygous carriers have late onset and benign progression. Bi-allelic truncating mutations — homozygotes or compound heterozygotes — cause fatal neonatal cardiomyopathy with death within the first year, for which transplantation is the only curative option. Compound variants account for 14% of childhood-onset HCM. ([[sources/mybpc3-gene-2015]], rating: medium)
- **The South Asian founder variant.** A 25-bp deletion in MYBPC3 intron 32 is carried by 4% of the South Asian population and confers a 6.99-fold increase in heart failure risk, which materially raises pre-test probability in South Asian patients with unexplained cardiomyopathy. ([[sources/mybpc3-gene-2015]])
- **Regional founder mutations** raise the risk of compound heterozygosity: Iceland 58% of HCM, Veneto 19.5%, the Netherlands, Finland and Japan around 16–17% each, Tuscany 14%, and centre-east France 8.4%. ([[sources/mybpc3-gene-2015]])

### Polygenic Risk

- **Common-variant loci outside the sarcomere** have been associated with HCM at FHOD3, ALPK3, PLN, ACTN2 and CSRP3 — implicating calcium handling and actin cytoskeletal organisation as polygenic contributors. ([[sources/gwas-arrhythmias-cmp-genes-2025]], rating: high)
- **A multi-ancestry PRS confers an odds ratio of 2.34 per standard deviation** for HCM case status. The effect is independent of sarcomeric variant carrier status, so a patient without an identifiable pathogenic rare variant can still carry substantially elevated inherited risk. The PRS also predicts death and clinical progression. ([[sources/gwas-arrhythmias-cmp-genes-2025]])
- **Several loci act in opposite directions in HCM and dilated cardiomyopathy** — the same allele that raises HCM risk lowers dilated cardiomyopathy risk at MYBPC3, ALPK3 and FHOD3. The two diseases therefore sit at opposing ends of a single contractility axis, and cardiac myosin inhibition acts on that axis from the hypertrophic side. See [[concepts/GWAS-Cardiac-Genetics]] and [[entities/DCM]]. ([[sources/gwas-arrhythmias-cmp-genes-2025]])

### Genetic Testing and the Phenotype-Negative Carrier

- **Genetic testing is recommended in confirmed or suspected HCM and in first-degree relatives,** and a result changes surveillance and family screening rather than the diagnostic label. ([[sources/HCM-NEJM-2025]], rating: very high)
- **Carriers can remain phenotype-negative for decades while showing electrical remodelling** — increased late sodium current is detectable before hypertrophy — so a normal echocardiogram in a carrier confirms the absence of phenotype, not the absence of disease activity. ([[sources/membrane-potential-physrev-2021]], rating: very high)
- **A variant in a disputed gene should not be reported as pathogenic,** because legacy panels can return false positives for genes that ClinGen has since rejected; the gene list is above and the curation method on [[concepts/ClinGen-Gene-Disease-Validity]]. ([[sources/clingen-summary-2026-05-09]])

### Phenocopies and Genocopies

- **Genocopies that clinically resemble HCM but require different management:** Anderson–Fabry disease (GLA), transthyretin amyloidosis (TTR), the glycogen storage disorders Danon (LAMP2), Pompe (GAA) and PRKAG2, the RASopathies (PTPN11, RAF1), and Friedreich ataxia (FXN). Together they account for under 5% of adult disease but up to 25% of childhood cases. Hereditary amyloidosis, Andersen syndrome and other glycogen storage diseases are further mimics. ([[sources/esc-cmp-2023]], rating: very high; [[sources/HCM-NEJM-2025]], rating: very high)
- **The three that change management most.** Fabry disease is treatable with enzyme replacement or chaperone therapy, and its cardiac phenotype is covered on [[concepts/Fabry-Cardiomyopathy]]; Danon disease progresses to transplantation in early adulthood and is the subject of AAV gene replacement on [[concepts/Danon-Disease]]; transthyretin amyloidosis has its own disease-modifying therapies and should be excluded before a diagnosis of sarcomeric disease is accepted. See [[entities/ATTR-Amyloidosis]].
- **HCM is the commonest cardiomyopathy phenotype in mitochondrial disease.** Obstructive physiology is rare, presentation may be antenatal, and progression to a dilated phenotype with systolic dysfunction occurs. ([[sources/mitochondrial-cv-aha-2025]], rating: very high)
- **Mitochondrial syndromes to recognise:** MELAS and MIDD (m.3243A>G, the latter at lower variant allele fraction), MERRF (m.8344A>G), Leber hereditary optic neuropathy, Leigh syndrome and Pearson syndrome. See [[concepts/Mitochondrial-Cardiomyopathy]] and [[concepts/Heteroplasmy]]. ([[sources/mitochondrial-cv-aha-2025]])
- **Suspect mitochondrial disease** when HCM presents with maternal inheritance, multisystem features (neurological, ophthalmological, hearing loss, diabetes), elevated serum lactate, or no sarcomeric variant on a standard panel. Whole-genome sequencing, not a targeted panel, is first-line in this setting, with counselling for non-Mendelian inheritance. ([[sources/mitochondrial-cv-aha-2025]])

## Contradictions / Open Questions

- **A phenotype-based definition leaves the preclinical carrier outside every pathway.** Diagnosis requires wall thickness above a threshold, so a genotype-positive relative with normal wall thickness has no diagnosis to code and no guideline mandate for anything beyond follow-up — even though electrical remodelling is already present. The definition and the risk model share the same blind spot. ([[sources/esc-cmp-2023]]; [[sources/HCM-VA-FCVMed-2022]], rating: high)
- **The genetic test is neither sensitive nor specific enough to be a diagnostic test, and its yield is quoted differently.** A causal variant is absent in 40–60% of patients and present in some unaffected relatives; ESC 2023 gives a 40–60% yield while the 2025 NEJM review gives about 40% of those tested. The two figures may reflect different denominators — all patients versus those actually tested — but neither document says so, and the difference matters when counselling a family about a negative result. ([[sources/esc-cmp-2023]], rating: very high; [[sources/HCM-NEJM-2025]], rating: very high)
- **ClinGen has reclassified seven genes that older literature and panels treat as HCM genes.** CALR3, MYH6, CASQ2, DSP, VCL, KCNQ1 and ANKRD1 are disputed for HCM; only RYR2 retains limited evidence. The DSP dispute applies to isolated HCM without the woolly hair and keratoderma phenotype, for which DSP retains definitive arrhythmogenic cardiomyopathy evidence. Clinicians using legacy panels may be acting on false-positive results. ([[sources/clingen-summary-2026-05-09]], rating: high)
- **PRS independence from rare variants complicates cascade screening.** Because a high polygenic score raises risk in people who test negative for a pathogenic sarcomeric variant, a negative family cascade result is not the same as low risk. Neither the ESC nor the AHA/ACC guideline incorporates a PRS into family screening, so a recognised risk signal sits outside every recommended pathway. ([[sources/gwas-arrhythmias-cmp-genes-2025]], rating: high)
- **Mitochondrial HCM is invisible to standard testing.** Neither mitochondrial DNA nor nuclear-encoded mitochondrial genes are on routine panels, so a "gene-elusive" result is compatible with mitochondrial disease — a systematic false negative rather than a true negative. Whole-genome sequencing on clinical suspicion is the correct next step, but no guideline defines how aggressively to pursue it. ([[sources/mitochondrial-cv-aha-2025]], rating: very high)
- **Phenocopy prevalence is quoted in two incompatible ways.** Genocopies are described as under 5% of adult disease but up to 25% of childhood disease, and mitochondrial disease is described separately as the commonest cardiomyopathy phenotype in mitochondrial disorders without any population denominator. A clinician deciding how hard to look for a mimic has no single estimate of prior probability to work from. ([[sources/esc-cmp-2023]]; [[sources/mitochondrial-cv-aha-2025]])
- **What counts as "unexplained" has no operational definition.** The guidelines name the tests that identify phenocopies — T1 mapping for Fabry disease, bone scintigraphy for ATTR amyloidosis — but state no minimum set that every patient with hypertrophy must receive, so the same wall thickness can be labelled HCM in one centre and a phenocopy in another. ([[sources/esc-cmp-2023]]; [[sources/HCM-NEJM-2025]])
- **Provocation is required but not standardised.** Valsalva, post-extrasystolic potentiation and isoproterenol do not provoke the same gradient in the same patient, and the treatment threshold of 50 mmHg is applied to whichever manoeuvre happens to be positive. Neither the risk models nor the septal-reduction trials specify which provocation defines obstruction, so patients can meet or miss criteria depending on local practice. ([[sources/hemodynamics-circ-2012]], rating: high; [[sources/esc-cmp-2023]])

## Connections

- Part of [[entities/HCM]] — the parent overview
- The next question after diagnosis — [[concepts/HCM-Risk-SCD]]
- The mechanism these variants produce — [[concepts/HCM-Mechanism]]
- Treatment — [[concepts/HCM-Management]]
- Gene pages — [[entities/MYBPC3]] and [[entities/MYH7]]
- Protein and cellular biology — [[concepts/Sarcomere-Biology]] and [[concepts/Haploinsufficiency]]
- Gene-disease curation — [[concepts/ClinGen-Gene-Disease-Validity]] and [[concepts/Variant-Reclassification]]
- Common-variant genetics — [[concepts/GWAS-Cardiac-Genetics]] and [[concepts/Polygenic-Risk-Score]]
- Testing and family follow-up — [[concepts/Genetic-Testing-in-Cardiomyopathy]] and [[concepts/Cascade-Family-Screening]]
- Imaging and ECG surrogates — [[concepts/Late-Gadolinium-Enhancement]], [[concepts/ECG-Ventricular-Hypertrophy]] and [[concepts/HCM-AI-ECG-Scar]]
- Phenocopies — [[concepts/Fabry-Cardiomyopathy]], [[entities/Anderson-Fabry-Disease]], [[concepts/Danon-Disease]], [[entities/ATTR-Amyloidosis]], [[concepts/Mitochondrial-Cardiomyopathy]] and [[concepts/Heteroplasmy]]
- Outflow tract obstruction and its measurement — [[concepts/LVOTO]]
- Wider context — [[concepts/Sudden-Cardiac-Death]] and [[concepts/Phenotypic-Approach-to-Cardiomyopathy]]

## Sources

- [[sources/esc-cmp-2023]]
- [[sources/HCM-NEJM-2025]]
- [[sources/clingen-summary-2026-05-09]]
- [[sources/mybpc3-gene-2015]]
- [[sources/gwas-arrhythmias-cmp-genes-2025]]
- [[sources/mitochondrial-cv-aha-2025]]
- [[sources/HCM-VA-FCVMed-2022]]
- [[sources/hemodynamics-circ-2012]]
- [[sources/lvh-scar-aiecg-naturesr-2025]]
- [[sources/membrane-potential-physrev-2021]]
