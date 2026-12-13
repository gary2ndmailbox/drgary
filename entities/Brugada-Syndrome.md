---
dg-publish: true
title: "Brugada Syndrome"
tags: [channelopathies, inherited-arrhythmias, sudden-cardiac-death, BrS]
last_updated: 2026-12-13
aliases: ["BrS", "Brugada"]
summary: "Inherited channelopathy defined by coved ST-segment elevation >=2 mm with T-wave inversion in the right precordial leads (type 1 pattern) without structural heart disease, predisposing to nocturnal/rest VF and SCD."
---

# Brugada Syndrome (BrS)

**Contents.** [Details](#details) · [Epidemiology](#epidemiology) · [Pathophysiology](#pathophysiology) · [Genetics](#genetics) · [ECG Patterns and Diagnosis](#ecg-patterns-and-diagnosis) · [Drug-Induced Brugada Syndrome](#drug-induced-brugada-syndrome) · [SCB Provocation Testing — 2025 EHRA Consensus](#scb-provocation-testing--2025-ehra-consensus) · [Risk Stratification and Management Overview](#risk-stratification-and-management-overview) · [Contradictions / Open Questions](#contradictions--open-questions) · [Connections](#connections) · [Sources](#sources)

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/Brugada-Syndrome-Management]] | Risk stratification rates, PVS, conservative measures, sports, quinidine, ICD arithmetic, RVOT ablation, ESC 2022 table, and gene therapy |
| [[concepts/Shanghai-Score-System]] | Full diagnostic points table integrating ECG, clinical history, family history, and genotype |
| [[concepts/Pharmacological-Provocation-Testing]] | Sodium-channel blocker protocols, safety, and interpretation across channelopathies |
| [[entities/SCN5A]] | Na<sub>V</sub>1.5 channel biology, overlap phenotypes, and variant interpretation |
| [[entities/Early-Repolarization-Syndrome]] | Left-ventricular J-wave counterpart, shared I<sub>to</sub> physiology, and overlapping management |

## Details

Brugada syndrome is an inherited channelopathy defined by coved ST-segment elevation ≥2 mm with T-wave inversion in the right precordial leads (the type 1 pattern) in the absence of structural heart disease, predisposing to syncope and sudden cardiac death from ventricular fibrillation. It accounts for up to 28% of SCD in structurally normal hearts and ~5–10% of resuscitated cardiac arrest. Arrhythmias cluster at rest, during sleep, and after large meals (periods of high vagal tone) rather than during exertion, governing both risk assessment and sports advice.

## Key Facts

### Epidemiology
- **Prevalence ~1:2,000** for the type 1 ECG pattern and **~1:500** for types 2 and 3; most common in Asia, followed by Europe and the United States. In children prevalence falls to ~1:20,000, reflecting age-dependent phenotypic expression. ([[sources/brs-jaccep-2022]], rating: high)
- **Ethnic gradient:** type 1 ECG prevalence is 0.0–0.94% in Asians, 0.15% in Japanese-Americans, 0.0–0.02% in Europeans, and 0.005–0.1% in North Americans. ([[sources/inherited-arrhythmias-nrdp-2020]], rating: very high)
- **Male predominance (80–90%):** emerges after adolescence via sex-hormone regulation rather than X-linked inheritance.
- **Presentation and conduction overlap:** two-thirds are asymptomatic at diagnosis; one-third present with syncope or palpitations, and SCD can be the first event. A minority exhibit coexisting first-degree AV block, RBBB, intraventricular conduction delay, or sick sinus syndrome. ([[sources/channelopathies-jaha-2025]], rating: high)

### Pathophysiology
Three non-mutually-exclusive hypotheses describe the substrate, and a confluence is likely:

| Hypothesis | Mechanism | Evidence | What it implies |
|---|---|---|---|
| **Depolarization** | Fibrosis, inflammatory infiltrate, and reduced connexin-43 in epicardial RVOT → conduction delay and heterogeneity of depolarization | RVOT histopathology; electroanatomic mapping showing low voltage and fractionated electrograms in the RVOT | Substrate ablation (epicardial RVOT modification) |
| **Repolarization** | Increased outward I<sub>to</sub> during phase 1 shortens the AP dome selectively in RVOT subepicardium, where I<sub>to</sub> density is highest → "all-or-none" dome loss → transmural voltage gradient → phase 2 reentry triggers VF | I<sub>to</sub> pharmacology; KChIP2 expression gradients | I<sub>to</sub>-blocking drugs (quinidine) |
| **Neural crest** | Abnormal cardiac neural crest migration → impaired connexin-43 expression → electrical uncoupling in the outflow tract | Developmental models | — |

([[sources/brs-jaccep-2022]], rating: high; [[sources/channelopathies-jaha-2025]], rating: high)

- **I<sub>to</sub> molecular determinants and sex difference:** I<sub>to</sub> is carried by Kv4.3 (*KCND3*), modulated by KChIP2 and KCNE3/KCNE5 (rare gain-of-function *KCNE3* Arg99His and X-linked *KCNE5* variants raise I<sub>to</sub>; atrial I<sub>to</sub> prominence explains BrS atrial arrhythmias). Androgen-receptor signaling raises KChIP2 expression in males while estrogen suppresses it, explaining why males with a given *SCN5A* loss-of-function variant reach AP dome loss at a smaller reduction in I<sub>Na</sub> and premenopausal women are partly protected. ([[sources/brs-jaccep-2022]]; [[sources/membrane-potential-physrev-2021]], rating: very high)
- **Partial cardiomyopathy and conduction disease:** CMR increasingly shows structural RVOT abnormalities (enlarged volumes and regional remodeling), and *SCN5A*-BrS carries progressive conduction disease at every level more frequently than non-*SCN5A* BrS. ([[sources/scn5a-jaccep-2018]], rating: high)
- **Unresolved mechanistic debate:** Antzelevitch's repolarization model cites J-wave diminution at fast heart rates, quinidine's I<sub>to</sub> blockade, absence of RVOT conduction delay in a whole-heart model, and RVOT ablation removing prominent-notch cells; Wilde's depolarization model counters that quinidine improves conduction safety under either hypothesis by altering AP morphology, so drug response cannot adjudicate between them. Early repolarization is the left-ventricular inferior-wall counterpart, with fractionated epicardial signals in 75% of patients read differently by each camp. ([[sources/inherited-arrhythmias-nrdp-2020]], rating: very high)

### Genetics
*SCN5A* encodes Na<sub>V</sub>1.5; loss of function reduces peak I<sub>Na</sub>, slows phase 0 upstroke, and shortens epicardial RVOT action potential duration, with temperature-dependent gating explaining fever-precipitated events. ***SCN5A* is identified in only ~20% of probands** and is curated as **Definitive** under the broad "SCN5A-related cardiac rhythm disorder" designation (ClinGen, 10/08/2025). Nearly every other historical BrS gene has been disputed or refuted:

| Gene | ClinGen status | Date |
|---|---|---|
| *SCN5A* | **Definitive** (broad designation) | 10/08/2025 |
| *KCNH2* | Disputing | 06/2025 |
| *CACNA1C* | Disputing | 02/2025 |
| *CACNB2* | Disputing | 07/2025 |
| *SCN10A* | Disputing | 09/2025 |
| *ABCC9* | Disputing | 10/2025 |
| *HCN4*, *SCN1B*, *SCN2B*, *PKP2* | Disputing | 11/2017 |
| ***TRPM4*, *SCN3B*** | **Refuting** | 12/2025 |

([[sources/arrhythmia-genetics-mgenetik-2025]], rating: high; [[sources/clingen-summary-2026-05-09]], rating: high; [[sources/inherited-arrhythmias-nrdp-2020]], rating: very high)

*SLMAP*, *SEMA3A*, and *SCNN1A* (Campuzano et al., 2019) lack ClinGen validation; see [[concepts/ClinGen-Gene-Disease-Validity]]. Sporadic presentation, low penetrance (~50% in *SCN5A* families), and phenotype-positive genotype-negative relatives point to oligogenic/polygenic architecture.

- **Polygenic architecture and PRS:** GWAS identified **21 independent loci across 12 chromosomal regions** (including *SCN5A*, *HEY2*, and *MAPRE2*), with >4 of 6 early risk alleles predicting spontaneous type 1 ECG. The BrS polygenic risk score predicts spontaneous type 1 ECG and positive sodium-channel blocker provocation (**OR 2.12 per SD**, portable into Japanese cohorts) but **does not predict VF or SCD**. ([[sources/brs-jaccep-2022]]; [[sources/gwas-arrhythmias-cmp-genes-2025]], rating: high; [[sources/inherited-arrhythmias-nrdp-2020]])
- **H558R (rs1805124) modifier:** rescues Na<sub>V</sub>1.5 gating and trafficking in pathogenic-variant carriers and lowers *SCN5A* promoter methylation to raise expression, yet the G allele paradoxically associates with QTc prolongation in population studies. ([[sources/genetics-va-fcvm-2022]], rating: medium)

### ECG Patterns and Diagnosis

| Type | Morphology | Criteria | Diagnostic alone |
|---|---|---|---|
| **1** | Coved ST with negative T | J-point ≥2 mm, descending ST segment, negative T in V1/V2 | **Yes** |
| **2** | Saddleback | J-point ≥2 mm, terminal ST ≥1 mm, positive or biphasic T | No |
| **3** | Saddleback | J-point ≥2 mm, terminal ST <1 mm | No |

([[sources/channelopathies-jaha-2025]], rating: high)

- **Pseudo-RBBB vs true RBBB:** true RBBB exhibits a wide S wave in leads I and V6, whereas Brugada lacks it and shows dynamic ST-T changes. When genuine RBBB conceals a Brugada pattern, the **Chiale maneuver** (right ventricular apical pacing at tailored AV intervals) unmasks it. ([[sources/rbbb-ccr-2021]], rating: medium)
- **High precordial leads and Shanghai score:** placing V1/V2 at intercostal spaces 2–4 increases diagnostic sensitivity ~1.5-fold ([[sources/brs-jaccep-2022]]). The Shanghai score accounts for phenocopies (RVOT compression, ischemia, electrolytes, drugs): **≥3.5 probable/definite, 2–3 possible, <2 nondiagnostic**; drug-induced type 1 scores only 2 points and requires additional features (full table: [[concepts/Shanghai-Score-System]]). ([[sources/channelopathies-jaha-2025]])
- **Provocation performance:** ajmaline is the most effective agent, though exact sensitivity and specificity remain unknown; false positives reach **~8% with high-dose ajmaline in BrS families** (Tadros), **~27% in AVNRT patients**, and **4.5% of healthy controls** (Hasdemir). Vagal loading (postprandial or post-exercise ECG) is an alternative when drugs are unavailable. ([[sources/brs-jaccep-2022]]; [[sources/inherited-arrhythmias-nrdp-2020]])
- **Imaging, genetics, and family screening:** perform echocardiography in all patients (CMR in complex RVOT cases). *SCN5A* genetic testing is Class I for spontaneous type 1 (cascade screening) but **not indicated for isolated type 2 or 3 patterns** ([[sources/genetic-test-aha-2020]], rating: high; [[sources/arrhythmia-genetics-mgenetik-2025]]). Screen adult first-degree relatives with standard and high-lead ECG ± provocation (one negative test suffices); screen children with ECG at age 3 and every 3 years to age 15, deferring provocation past 15 due to pediatric adverse-event risk. ([[sources/brs-jaccep-2022]])

### Drug-Induced Brugada Syndrome
Drug-induced BrS occurs when a normal baseline ECG develops a type 1 pattern after drug exposure, unmasking silent genetic or polygenic susceptibility ([[sources/drug-arrhythmia-aha-2020]], rating: very high). Major culprits act via I<sub>Na</sub> blockade: antiarrhythmics (ajmaline, pilsicainide, flecainide, procainamide, propafenone), tricyclics (2.3–15.3% in overdose), bupivacaine, propofol, cocaine, lithium, and oxcarbazepine, plus alcohol via I<sub>CaL</sub> blockade (maintained list: brugadadrugs.org; ajmaline induction reaches 39–48.2% in high-pretest cohorts).

- **Lower risk and acute management:** SCD incidence is ~0.08%/year versus 0.8–1.2%/year for asymptomatic spontaneous type 1, though VT/VF can emerge weeks to years after initiation and fever precipitates events. Stop the offending agent, monitor, cardiovert/defibrillate VT/VF, and use amiodarone for recurrence (**procainamide is contraindicated**). Asymptomatic drug-induced BrS requires avoidance and observation only. ([[sources/drug-arrhythmia-aha-2020]])
- **Ambulatory and ICM detection of spontaneous type 1:** ambulatory monitoring after drug withdrawal is mandatory. In 59 asymptomatic ajmaline-induced type 1 patients followed with a long-sensing-vector ICM and daily transmissions over median 21.6 months, **29 (49%)** manifested a spontaneous type 1 pattern (**72% within 1 month**, 86% within 2 months), while only **3.4%** of 50,666 transmissions were positive (**7.4% at night**); zero ventricular arrhythmias occurred, so prognostic significance remains unproven. ([[sources/ICM-BrS-HRS-2026]], rating: low — single-center, no comparator, single unblinded adjudicator, industry co-authors)

### SCB Provocation Testing — 2025 EHRA Consensus
Indications and contraindications carrying >90% consensus ([[sources/pharmacological-provocation-europace-2025]], rating: high):

| Decision | Scenario |
|---|---|
| **Test** | Unexplained VF or polymorphic VT after comprehensive workup (ECG, echo, coronary assessment, CMR) |
| **Test** | Asymptomatic first-degree relative of a definite *SCN5A*-negative BrS patient |
| **Test** | Type 2/3 pattern with cardiac or suspected cardiac syncope and no significant structural disease |
| **Test** | First-degree relative of a SADS decedent where circumstances suggest BrS (sleep, fever, suspicious ECG) |
| **Test** | *SCN5A* VUS with symptoms or family history (for segregation) |
| **Test** | Substrate ablation for symptomatic BrS, to enable mapping (the only setting where documented type 1 is not a contraindication) |
| **Do not test** | Documented type 1 pattern already present, other than for phenocopy or ablation |
| **Do not test** | Asymptomatic incidental type 2/3 pattern with no supporting features |
| **Do not test** | Known *SCN5A* pathogenic or likely pathogenic variant (increased arrhythmia risk; expert center only) |
| **Do not test** | Active fever |

Ajmaline is preferred (class 1A, t½ ~5 min, max 1 mg/kg or 100 mg over 5–10 min) with high precordial leads throughout, continuous or q30–60 s ECG monitoring, and **isoproterenol immediately available**; higher-risk patients (pre-existing AV conduction disease, *SCN5A* variants) require catheter-lab testing with temporary pacing standby. A positive test in an *SCN5A*-negative relative may reflect polygenic susceptibility rather than monogenic BrS.

### Risk Stratification and Management Overview
Full detail: [[concepts/Brugada-Syndrome-Management]].

Annual severe arrhythmic event rates span from **0.21–0.3%/year** (asymptomatic drug-induced type 1) and **0.8–1.2%/year** (asymptomatic spontaneous type 1) to **2.3–3.7%/year** (cardiogenic syncope plus spontaneous type 1) ([[sources/brs-jaccep-2022]], rating: high). All patients require avoidance of aggravating drugs (brugadadrugs.org) and aggressive fever treatment; competitive sport is reasonable after expert evaluation under the 2025 AHA/ACC statement. Secondary-prevention ICD is Class I after cardiac arrest or sustained VT, whereas asymptomatic spontaneous type 1 generally favors close follow-up because annual ICD complications (3.3% inappropriate shocks + 4.5% other) exceed baseline SCD risk (~0.19%/year). Quinidine (or IV isoproterenol acutely in storm) and epicardial RVOT catheter ablation (Class IIa for drug-refractory shocks; Class III in asymptomatic BrS) provide targeted escalation. ([[sources/VA-SCD-ESC-2022]], rating: very high)

## Contradictions / Open Questions
- **Unresolved pathophysiology with therapeutic divergence:** depolarization, repolarization, and neural-crest hypotheses remain unreconciled; ablation targets conduction substrate while quinidine targets repolarization, yet both camps claim quinidine's efficacy under their own model. ([[sources/channelopathies-jaha-2025]], rating: high; [[sources/brs-jaccep-2022]], rating: high; [[sources/inherited-arrhythmias-nrdp-2020]], rating: very high)
- **Polygenic architecture vs monogenic counseling:** GWAS shows 21 susceptibility loci, *SCN5A* yields a positive result in only ~20–30% of probands with ~50% penetrance, and relatives without the familial variant can still manifest BrS, so family screening cannot rely on genetics alone. ([[sources/brs-jaccep-2022]]; [[sources/VA-SCD-ESC-2022]], rating: very high)
- **PRS dissociates ECG from death:** the BrS PRS predicts type 1 ECG and ajmaline positivity (OR 2.12/SD) but does not predict VF or SCD. ([[sources/gwas-arrhythmias-cmp-genes-2025]], rating: high)
- **Collapse of the historical gene panel:** ClinGen has disputed or refuted nearly all non-*SCN5A* BrS genes (*TRPM4* and *SCN3B* refuted 12/2025); variants in these genes should not be reported as monogenic causes. ([[sources/clingen-summary-2026-05-09]], rating: high)
- **Continuous monitoring challenges the "drug-induced-only" risk tier:** ICM surveillance detected spontaneous type 1 patterns in **49%** of asymptomatic ajmaline-induced patients over 21.6 months, suggesting intermittent-ECG natural-history strata (0.21–0.3% vs 0.8–1.2%/year) may partly measure sampling frequency rather than distinct biology. ([[sources/ICM-BrS-HRS-2026]], rating: low; [[sources/brs-jaccep-2022]], rating: high)
- Risk stratification and treatment controversies (PVS registries vs ESC Class IIb, QUIDAM negative trial, asymptomatic ICD net-harm arithmetic, and ablation binary indications) are detailed in [[concepts/Brugada-Syndrome-Management]].

## Connections
- Detailed management: [[concepts/Brugada-Syndrome-Management]]
- Related to [[entities/SCN5A]] — gene, Na<sub>V</sub>1.5 channel, and variant interpretation
- Related to [[entities/Early-Repolarization-Syndrome]] — overlapping phenotype, shared I<sub>to</sub> mechanism, and Shanghai scoring
- Related to [[concepts/Shanghai-Score-System]] — full diagnostic points table
- Related to [[concepts/Pharmacological-Provocation-Testing]] — provocation procedures across channelopathies
- Related to [[concepts/Channelopathies]] — wider inherited arrhythmia group
- Related to [[concepts/ClinGen-Gene-Disease-Validity]] — collapse of the historical BrS gene list
- Related to [[concepts/Genetic-Testing-in-Arrhythmias]] — testing indications, panel content, and negative results
- Related to [[concepts/Variant-Reclassification]] — reappraisal of historical non-*SCN5A* reports
- Related to [[concepts/GWAS-Cardiac-Genetics]] — polygenic architecture
- Related to [[concepts/Polygenic-Risk-Score]] — scope and limits of PRS prediction
- Related to [[concepts/Cardiac-Action-Potential]] — phase 1 I<sub>to</sub> and epicardial AP dome
- Related to [[concepts/Electrical-Remodeling]] — age-dependent conduction substrate
- Related to [[concepts/Electrical-Storm]] — acute storm management
- Related to [[concepts/Drug-Induced-Arrhythmia]] — provoking drugs
- Related to [[concepts/RBBB]] — pseudo-RBBB and Chiale maneuver
- Related to [[concepts/Sudden-Cardiac-Death]] — outcome prevented
- Related to [[concepts/Sports-Cardiology-SDM]] — 2025 sports framework
- Related to [[concepts/Cardiogenetic-Centers]] — provocation and family screening
- Related to [[concepts/iPSC-Derived-Cardiomyocytes]] — mechanistic model system

## Sources
**Core reviews**
- [[sources/brs-jaccep-2022]]
- [[sources/channelopathies-jaha-2025]]

**Genetics**
- [[sources/arrhythmia-genetics-mgenetik-2025]]
- [[sources/clingen-summary-2026-05-09]]
- [[sources/gwas-arrhythmias-cmp-genes-2025]]
- [[sources/scn5a-jaccep-2018]]
- [[sources/genetic-test-aha-2020]]
- [[sources/genetics-va-fcvm-2022]]
- [[sources/inherited-arrhythmias-nrdp-2020]]

**Diagnosis and provocation**
- [[sources/pharmacological-provocation-europace-2025]]
- [[sources/rbbb-ccr-2021]]
- [[sources/ICM-BrS-HRS-2026]]

**Management and physiology**
- [[sources/VA-SCD-ESC-2022]]
- [[sources/drug-arrhythmia-aha-2020]]
- [[sources/membrane-potential-physrev-2021]]
