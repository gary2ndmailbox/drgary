---
dg-publish: true
title: "Hypertrophic Cardiomyopathy (HCM)"
tags: [cardiomyopathy, sudden-cardiac-death, genetics, multimodality-imaging, guidelines]
last_updated: 2026-12-20
aliases: ["HOCM", "Hypertrophic Cardiomyopathy", "Hypertrophic Obstructive Cardiomyopathy"]
---

# Hypertrophic Cardiomyopathy (HCM)

**Contents.** [[#Details]] · [[#Key Facts]] · [[#Diagnosis, Genetics and Phenotype]] · [[#Sudden Death Risk]] · [[#Mechanism]] · [[#Management]] · [[#Ventricular Tachycardia]] · [[#Contradictions / Open Questions]] · [[#Connections]] · [[#Sources]]

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/HCM-Diagnosis-and-Phenotype]] | Diagnostic thresholds, genetics and phenotype |
| [[concepts/HCM-Risk-SCD]] | HCM Risk-SCD and device selection |
| [[concepts/HCM-Mechanism]] | Sarcomere to hypertrophy, fibrosis and arrhythmia |
| [[concepts/HCM-Management]] | Obstruction, symptoms and stage-based therapy |
| [[concepts/VT-in-HCM]] | Ventricular tachycardia ablation |

| Spoke                                    | Covers                                                                                              | Detail pages                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [[concepts/HCM-Diagnosis-and-Phenotype]] | Diagnostic criteria, genetic architecture and testing, imaging, invasive haemodynamics, phenocopies | [[entities/MYBPC3]] (sub-hub, with [[concepts/Sarcomere-Biology]] and [[concepts/Haploinsufficiency]] beneath it), [[entities/MYH7]], [[concepts/Fabry-Cardiomyopathy]], [[entities/Anderson-Fabry-Disease]], [[concepts/Danon-Disease]], [[concepts/HCM-AI-ECG-Scar]], [[concepts/Late-Gadolinium-Enhancement]], [[concepts/ECG-Ventricular-Hypertrophy]] |
| [[concepts/HCM-Risk-SCD]]                | SCD epidemiology, calculators, ICD thresholds and device selection                                  | Self-contained                                                                                                                                                                                                                                                                                                                                             |
| [[concepts/HCM-Mechanism]]               | Sarcomere biology, ion channel remodelling, calcium homeostasis, arrhythmogenic substrate           | Self-contained                                                                                                                                                                                                                                                                                                                                             |
| [[concepts/HCM-Management]]              | Drug ladder, myosin inhibition, septal reduction, AF, pregnancy, exercise                           | [[concepts/LVOTO]], [[concepts/Septal-Reduction-Therapy]], [[entities/Mavacamten]], [[entities/Aficamten]], [[concepts/Atrial-Cardiomyopathy\|HCM atrial myopathy]], [[concepts/HCM-Exercise]]                                                                                                                                                                                    |
| [[concepts/VT-in-HCM]]                   | Scar-mediated VT, ablation by site, electrical storm                                                | Self-contained                                                                                                                                                                                                                                                                                                                                             |

## Details

### Definition

Hypertrophic cardiomyopathy is the most common inherited cardiomyopathy and the most common monogenic cardiac disorder, defined as hypertrophy of any LV segment unexplained by abnormal loading conditions or infiltration. The LV cavity is small and the ejection fraction supranormal, usually 70–75%. Histology shows myocyte disarray, interstitial fibrosis and thick-walled intramural arteries. ([[sources/HCM-NEJM-2025]], rating: very high; [[sources/esc-cmp-2023]], rating: very high)

Most patients are asymptomatic and have a normal lifespan; a minority develop symptomatic obstruction (hypertrophic obstructive cardiomyopathy, HOCM), atrial fibrillation, systolic heart failure or sudden death. The clinical course is heterogeneous and annual cardiovascular mortality is 1–2%. Two structural facts organise the whole of management: whether there is a gradient, and whether the ventricle is hypercontractile or fibrotic — because those two questions determine whether therapy relieves obstruction or treats systolic failure. ([[sources/esc-cmp-2023]]; [[sources/HCM-NEJM-2025]])

## Key Facts

### Epidemiology and Phenotype

| Feature | Proportion | Note |
|---|---|---|
| Prevalence | 1 in 500 adults (0.2%) | Highest of the inherited cardiomyopathies |
| Sarcomeric variant identified | 40–60% | MYBPC3 and MYH7 dominate; metabolic and syndromic phenocopies account for up to 25% of childhood cases |
| LVOT obstruction | ~70% | Dynamic — varies inversely with LV volume |
| Nonobstructive phenotype | ~30% of overt disease | 5–10% eventually progress to a dilated, burned-out phenotype |
| Atrial fibrillation | ~25% of symptomatic patients | Anticoagulation indicated regardless of CHA₂DS₂-VASc score |
| Sudden cardiac death | 0.5–1% per year | Concentrated in the young; prophylactic ICDs have cut disease-related mortality more than tenfold |

(Table: [[sources/HCM-NEJM-2025]], rating: very high; [[sources/esc-cmp-2023]], rating: very high; [[sources/HCM-AHA-2024]], rating: very high; [[sources/HCM-VA-FCVMed-2022]], rating: high)

### Organising Principles

- **Diagnosis rests on phenotype, not genotype.** A negative genetic test does not exclude disease, and a positive one does not establish risk. ([[sources/esc-cmp-2023]], rating: very high)
- **Genotype and phenotype dissociate in both directions.** Up to 60% of patients have a causal sarcomeric variant, yet a polygenic score independent of rare variants also predicts case status and outcome; conversely, carriers can remain phenotype-negative for decades while showing electrical remodelling before hypertrophy appears. ([[sources/gwas-arrhythmias-cmp-genes-2025]], rating: high; [[sources/membrane-potential-physrev-2021]], rating: very high)
- **Risk is a continuous estimate, not a threshold.** HCM Risk-SCD and HCM Risk-Kids produce five-year probabilities, and the two major guidelines disagree about how binding that number should be — a disagreement that changes which patients receive an ICD. ([[sources/esc-cmp-2023]]; [[sources/HCM-AHA-2024]])
- **Obstruction is volume-dependent, and every drug rule follows from that.** Preload-reducing and inotropic agents worsen the gradient; vasopressors and volume correct it. This governs anaesthesia, pregnancy, and the choice between medical and interventional therapy. ([[sources/periop-aha-2024]], rating: very high)
- **Myosin inhibition works best where contractility is the problem, and only marginally where it is not.** In obstructive disease it relieves the gradient and raises exercise capacity by 1.7–2.3 ml/kg/min. In nonobstructive disease, where symptoms arise from diastolic dysfunction, ischaemia and microvascular disease, the effect shrinks to roughly a third of that — 0.67 ml/kg/min and 3 KCCQ points with aficamten in ACACIA-HCM, against no significant effect with mavacamten in ODYSSEY-HCM. ([[sources/aficamten-maplehcm-nejm-2025]], rating: very high; [[sources/aficamten-acaciahcm-nejm-2026]], rating: very high; [[sources/mavacamten-odysseyhcm-nejm-2025]], rating: very high)
- **Comorbidity is not incidental.** Obesity, hypertension, diabetes and sleep apnoea are highly prevalent and worsen prognosis, making their treatment part of disease management rather than an adjunct to it. ([[sources/HCM-AHA-2024]])

### Diagnosis, Genetics and Phenotype

Full detail: [[concepts/HCM-Diagnosis-and-Phenotype]].

This spoke covers the phenotypic definition and thresholds, the initial work-up and genetic testing, CMR and ECG imaging, the invasive haemodynamic assessment of the gradient, the sarcomeric and polygenic architecture, and the phenocopies that must be excluded before the label applies. Its detail pages are [[entities/MYBPC3]] — itself a sub-hub for the molecular biology of the commonest gene — [[entities/MYH7]], the three phenocopies whose management diverges most ([[concepts/Fabry-Cardiomyopathy]], [[concepts/Danon-Disease]] and [[entities/Anderson-Fabry-Disease]]), and [[concepts/HCM-AI-ECG-Scar]] for the emerging ECG-based scar model.

The diagnosis is phenotypic: a maximum LV wall thickness of ≥15 mm in any segment, or ≥13 mm in a first-degree relative of an index case, unexplained by abnormal loading conditions — in a child, a wall-thickness z-score >2 (Class I). CMR at baseline is recommended to detect apical and lateral hypertrophy, apical aneurysm and fibrosis. ([[sources/esc-cmp-2023]], rating: very high)

- Definitive HCM genes are MYBPC3, MYH7, TNNI3, TNNC1, TPM1, FHOD3, CSRP3, ACTC1 and ALPK3; seven genes long reported as HCM genes are now disputed by ClinGen. ([[sources/clingen-summary-2026-05-09]], rating: high)
- A polygenic score confers an odds ratio of 2.34 per standard deviation, independent of rare-variant status. ([[sources/gwas-arrhythmias-cmp-genes-2025]])
- **A genotype-positive relative with normal wall thickness has no diagnosis,** only a follow-up obligation; electrical remodelling can precede hypertrophy by years. ([[sources/HCM-NEJM-2025]], rating: very high; [[sources/membrane-potential-physrev-2021]], rating: very high)
- **Phenocopies produce the same hypertrophy and need different treatment** — Fabry disease, Danon disease, ATTR amyloidosis and mitochondrial disease each require their own therapy. ([[sources/HCM-NEJM-2025]]; [[sources/esc-cmp-2023]])
- Mitochondrial HCM is the commonest cardiomyopathy phenotype in mitochondrial disease — and is invisible to standard gene panels. ([[sources/mitochondrial-cv-aha-2025]], rating: very high)
- Invasive assessment is required when non-invasive data are inconclusive, with provocation by Valsalva, post-extrasystolic potentiation and then isoproterenol. ([[sources/hemodynamics-circ-2012]], rating: high)

### Sudden Death Risk

Full detail: [[concepts/HCM-Risk-SCD]].

This spoke covers SCD epidemiology, the HCM Risk-SCD and HCM Risk-Kids calculators, the three competing threshold frameworks and the device-selection decisions that follow.

- **SCD occurs at 0.5–1% per year,** approaching 8–10% cumulative at five years in childhood, and prophylactic ICDs have reduced disease-related mortality more than tenfold. ([[sources/HCM-VA-FCVMed-2022]], rating: high; [[sources/HCM-NEJM-2025]], rating: very high)
- **ESC 2022 grades an ICD at five-year risk ≥6% as Class I; ESC 2023 grades the same threshold Class IIa,** while AHA 2024 uses the estimate as a shared-decision aid rather than a threshold. ([[sources/VA-SCD-ESC-2022]], rating: very high; [[sources/esc-cmp-2023]]; [[sources/HCM-AHA-2024]])
- **The Maron registry quantifies the trade-off:** 15.6% of patients with a risk marker and a primary-prevention ICD received device-terminated ventricular arrhythmia, against 0.3% sudden death among those without markers and without devices. ([[sources/HCM-NEJM-2025]])

### Mechanism

Full detail: [[concepts/HCM-Mechanism]].

This spoke explains how a sarcomeric variant becomes hypertrophy, fibrosis and ventricular arrhythmia, and why the two phenotypes respond differently to therapy. It carries the cellular electrophysiology itself — ion channel remodelling and calcium homeostasis — and the molecular layer beneath it runs through [[entities/MYBPC3]] to [[concepts/Sarcomere-Biology]] and [[concepts/Haploinsufficiency]].

- Increased myofilament calcium sensitivity is the final common pathway; truncating MYBPC3 variants act by haploinsufficiency rather than a toxic product. ([[sources/HCM-NEJM-2025]]; [[sources/mybpc3-gene-2015]], rating: medium)
- Increased late sodium current is detectable in preclinical carriers before hypertrophy, so electrical remodelling precedes structural disease. ([[sources/membrane-potential-physrev-2021]], rating: very high)
- Nonobstructive symptoms arise from diastolic dysfunction, ischaemia and microvascular disease, which myosin inhibition does not correct. ([[sources/mavacamten-odysseyhcm-nejm-2025]], rating: very high)

### Management

Full detail: [[concepts/HCM-Management]].

This spoke covers the treatment of obstruction — the drug ladder, cardiac myosin inhibitors and septal reduction — and then the management of the nonobstructive phenotype, systolic heart failure, atrial fibrillation, pregnancy, exercise, the perioperative period and cardiometabolic comorbidity.

- Aficamten added to background therapy improved peak oxygen consumption by 1.7 ml/kg/min and met all ten secondary endpoints in SEQUOIA-HCM. ([[sources/aficamten-sequoiahcm-nejm-2024]], rating: very high)
- Aficamten monotherapy outperformed metoprolol monotherapy on every objective endpoint in MAPLE-HCM, despite beta-blockade remaining Class I first-line. ([[sources/aficamten-maplehcm-nejm-2025]])
- Mavacamten failed on both primary endpoints in nonobstructive HCM while lowering NT-proBNP by 59%; aficamten then met both in the same phenotype at a third of its obstructive effect size. Neither is guideline-endorsed for nonobstructive disease. ([[sources/mavacamten-odysseyhcm-nejm-2025]]; [[sources/aficamten-acaciahcm-nejm-2026]], rating: very high)
- Anticoagulation for AF is mandatory irrespective of CHA₂DS₂-VASc, and mavacamten is absolutely contraindicated in pregnancy. ([[sources/HCM-AHA-2024]])
- **Universal exercise restriction is no longer indicated;** competitive sport may be considered after expert shared decision-making. ([[sources/competitive-sports-aha-2025]], rating: very high)
- **2026 US guideline reaffirmation:** The December 2026 Surveillance Committee update replaces the 2024 AHA/ACC guideline without altering any COR/LOE recommendations, updating only Top Take-Home Message #6 to reflect approval of additional agents in the cardiac myosin inhibitor class. ([[sources/2026-AHA-ACC-Circ-2026|AHA/ACC 2026 HCM]], rating: very high)

### Ventricular Tachycardia

Full detail: [[concepts/VT-in-HCM]].

This spoke separates the two arrhythmic phenotypes: polymorphic VT and VF in the young with disarray and hypertrophy, which defibrillation and substrate-independent strategies address, from scar-mediated monomorphic VT in older, dilated-phase or apical-aneurysm patients, which is mappable and ablatable.

- **The substrate is regionally biased.** In the largest mapped cohort, the lateral wall accounted for 46.9% of circuits and the apical aneurysm and superior basal region for 18.8% each; only one of 32 patients had a septal circuit. ([[sources/hcm-vt-ablation-jacep-2025]], rating: high)
- **Ablation outcomes follow the site.** Lateral-wall and apical-aneurysm circuits respond well, superior-basal and septal circuits poorly; repeat procedures are common and an ICD remains necessary afterwards. ([[sources/hcm-vt-ablation-jacep-2025]]; [[sources/apical-hcm-vt-ablation-jacep-2018]], rating: medium)
- **Electrical storm is usually monomorphic VT** and often responds to amiodarone and beta-blockers; the only dedicated cohort found no association between ablation and recurrence or survival. ([[sources/hcm-electrical-storm-jacep-2025]], rating: medium)

## Contradictions / Open Questions

- **ESC 2022 and ESC 2023 grade the same ICD threshold differently.** The 2022 ventricular arrhythmia guideline makes an ICD at five-year SCD risk ≥6% Class I; the 2023 cardiomyopathy guideline makes the same threshold Class IIa. A European physician following the cardiomyopathy guideline will implant fewer devices than one following the arrhythmia guideline, with no reconciling trial. Both grades are recorded faithfully on the spokes, which means the conflict is visible but unresolved. ([[sources/VA-SCD-ESC-2022]], rating: very high; [[sources/esc-cmp-2023]], rating: very high)
- **AHA 2024/2026 and ESC 2023 disagree on the LV apical aneurysm.** AHA 2024 (reaffirmed verbatim in 2026) treats apical aneurysm with transmural scar as a major SCD risk factor warranting an ICD (Class IIa). ESC 2023 explicitly declines to accept it as a sole indication for want of evidence. A patient whose only risk factor is an apical aneurysm receives an ICD in the United States and not in Europe. ([[sources/HCM-AHA-2024]], rating: very high; [[sources/2026-AHA-ACC-Circ-2026|AHA/ACC 2026 HCM]], rating: very high; [[sources/esc-cmp-2023]])
- **AHA 2024/2026 and ESC 2023 place cardiac myosin inhibitors on different rungs.** AHA 2024 (reaffirmed verbatim in 2026, with Top Take-Home Message #6 pluralized for additional approved agents in the class) makes myosin inhibition Class I at step 3, equal to disopyramide and septal reduction. ESC 2023 makes it Class IIa at step 4, below disopyramide. No head-to-head trial against disopyramide exists, and MAPLE-HCM's comparison was against metoprolol, so the ordering is contested by inference rather than settled by evidence. ([[sources/HCM-AHA-2024]]; [[sources/2026-AHA-ACC-Circ-2026|AHA/ACC 2026 HCM]]; [[sources/esc-cmp-2023]])
- **Exercise advice is opposite in the two guidelines.** AHA 2024 states that universal restriction from vigorous activity and competitive sport is not indicated (Class III: No Benefit) and allows competitive sport after expert assessment. ESC 2023 still discourages high-intensity and competitive sport in high-risk patients. LIVE-HCM supports the American position, but no randomised data support either. ([[sources/HCM-AHA-2024]]; [[sources/esc-cmp-2023]])
- **The risk calculator is either a threshold or a conversation starter.** ESC 2023 mandates HCM Risk-SCD with a 6% threshold (Class I). AHA 2024 treats it as one element of shared decision-making (Class IIa) and states that prespecified thresholds should not be the sole arbiter. The two represent fundamentally different positions on whether a five-year probability can be acted on mechanically. ([[sources/esc-cmp-2023]]; [[sources/HCM-AHA-2024]])
- **Nonobstructive disease is described as both benign and progressive.** Long-term mortality in nonobstructive HCM does not differ significantly from obstructive disease, yet 5–10% progress to cavity dilatation and loss of obstruction requiring transplantation or mechanical support. A phenotype that is prognostically equivalent at the group level contains a subgroup that reaches end-stage disease, and no marker currently identifies that subgroup at diagnosis. ([[sources/HCM-NEJM-2025]], rating: very high)
- **Mitochondrial HCM is systematically missed by standard testing.** Standard cardiomyopathy and arrhythmia panels include neither mitochondrial DNA nor nuclear-encoded mitochondrial genes, so mitochondrial HCM returns a "gene-elusive" result that is indistinguishable from true negative. Whole-genome sequencing on clinical suspicion is the only route, and no guideline defines how hard to pursue it. ([[sources/mitochondrial-cv-aha-2025]], rating: very high)
- **Two myosin inhibitors disagree about whether the nonobstructive phenotype responds at all.** ODYSSEY-HCM (mavacamten) missed both co-primary endpoints while cutting NT-proBNP by 59%; ACACIA-HCM (aficamten) met both while cutting NT-proBNP by 57%. Because the biomarker response was nearly identical, the divergence cannot be attributed to differential suppression of wall stress, and no head-to-head trial exists. The two candidate explanations — titration to maximum tolerated versus minimum effective dose, and a less symptomatic ACACIA population (KCCQ-CSS 65.7 vs 56.9) — imply very different things: the first makes the result a dosing artefact, the second a population effect. The class-level claim that myosin inhibition cannot work without obstruction is tenable in neither case. ([[sources/mavacamten-odysseyhcm-nejm-2025]], rating: very high; [[sources/aficamten-acaciahcm-nejm-2026]], rating: very high)
- **Nonobstructive HCM has a positive trial, no threshold crossed, and no guideline.** ACACIA-HCM's 3.0-point KCCQ-CSS and 0.67 ml/kg/min gains sit below the conventional 5-point and 1.0 ml/kg/min thresholds, and the trial was powered for those larger effects — it succeeded by detecting about two-thirds of the difference it was designed to find. The principal 2025 review still describes the phase 3 nonobstructive trials as fully enrolled, so the state-of-the-art synthesis and the trials answer different questions. ([[sources/aficamten-acaciahcm-nejm-2026]], rating: very high; [[sources/HCM-NEJM-2025]], rating: very high)
- **Ablation in HCM electrical storm is unproven.** The dedicated 23-patient cohort found no association between ablation and recurrence or survival, whereas HCM-VT ablation cohorts report high acute success and durable freedom in non-storm patients. The difference may reflect storm severity, substrate, epicardial access, single versus multiple procedures, and selection bias. ([[sources/hcm-electrical-storm-jacep-2025]], rating: medium; [[sources/hcm-vt-ablation-jacep-2025]], rating: high)

## Connections

- [[concepts/HCM-Diagnosis-and-Phenotype]] — diagnostic criteria, genetic architecture, imaging and phenocopies
- [[concepts/HCM-Risk-SCD]] — calculators, ICD thresholds and device selection
- [[concepts/HCM-Mechanism]] — sarcomere biology, ion channel remodelling and the arrhythmogenic substrate
- [[concepts/HCM-Management]] — obstruction, myosin inhibition, septal reduction and comorbidity
- [[concepts/VT-in-HCM]] — ventricular tachycardia substrate, ablation and electrical storm
- [[concepts/HCM-Risk-SCD]] — calculator mechanics and validation
- [[concepts/LVOTO]] — obstruction physiology and gradients
- [[concepts/Septal-Reduction-Therapy]] — myectomy and alcohol ablation
- [[entities/Mavacamten]] and [[entities/Aficamten]] — cardiac myosin inhibitors
- [[entities/MYBPC3]] and [[entities/MYH7]] — the two dominant sarcomeric genes
- [[concepts/ClinGen-Gene-Disease-Validity]] — gene curation and disputed genes
- [[concepts/GWAS-Cardiac-Genetics]] and [[concepts/Polygenic-Risk-Score]] — common-variant architecture
- [[concepts/Mitochondrial-Cardiomyopathy]] and [[concepts/Heteroplasmy]] — mitochondrial phenocopy
- [[entities/Anderson-Fabry-Disease]] and [[entities/ATTR-Amyloidosis]] — other phenocopies
- [[concepts/Atrial-Cardiomyopathy|HCM atrial myopathy]] — atrial substrate in sarcomeric disease
- [[concepts/HCM-Exercise]] and [[concepts/Sports-Cardiology-SDM]] — athletic participation
- [[concepts/Pregnancy-in-Genetic-Cardiomyopathy]] and [[concepts/mWHO-Classification]] — pregnancy
- [[concepts/Perioperative-Cardiovascular-Assessment]] — non-cardiac surgery
- [[concepts/Sarcomere-Biology]] — myofilament physiology
- [[concepts/Late-Gadolinium-Enhancement]] — fibrosis imaging
- [[concepts/Sudden-Cardiac-Death]] and [[concepts/Phenotypic-Approach-to-Cardiomyopathy]] — wider context
- [[concepts/Cascade-Family-Screening]] — family testing

## Sources

**Guidelines and consensus statements**

- [[sources/2026-AHA-ACC-Circ-2026|AHA/ACC 2026 HCM]]
- [[sources/esc-cmp-2023]]
- [[sources/HCM-AHA-2024]]
- [[sources/VA-SCD-ESC-2022]]
- [[sources/competitive-sports-aha-2025]]
- [[sources/periop-aha-2024]]
- [[sources/mitochondrial-cv-aha-2025]]

**Reviews and synthesis**

- [[sources/HCM-NEJM-2025]]
- [[sources/HCM-VA-FCVMed-2022]]
- [[sources/membrane-potential-physrev-2021]]
- [[sources/hemodynamics-circ-2012]]

**Genetics and genomics**

- [[sources/mybpc3-gene-2015]]
- [[sources/clingen-summary-2026-05-09]]
- [[sources/gwas-arrhythmias-cmp-genes-2025]]
- [[sources/MYBPC3-MYH7-JACCEP-2024]]

**Diagnostic imaging and AI**

- [[sources/lvh-scar-aiecg-naturesr-2025]]

**Randomised trials**

- [[sources/aficamten-sequoiahcm-nejm-2024]]
- [[sources/aficamten-maplehcm-nejm-2025]]
- [[sources/aficamten-acaciahcm-nejm-2026]]
- [[sources/mavacamten-odysseyhcm-nejm-2025]]

**Ventricular arrhythmia and ablation**

- [[sources/hcm-vt-ablation-jacep-2025]]
- [[sources/hcm-vt-ablation-meta-jce-2023]]
- [[sources/apical-hcm-vt-ablation-jacep-2018]]
- [[sources/hcm-electrical-storm-jacep-2025]]

**Special populations**

- [[sources/cmp-pregnancy-jaccadv-2026]]
