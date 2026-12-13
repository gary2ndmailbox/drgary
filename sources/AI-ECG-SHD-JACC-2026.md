---
dg-publish: true
title: "AI-ECG Detection of Structural Heart Disease in the Community Setting: Transportability and Spectrum Effects in the PREVUE-VALVE Study"
date_ingested: 2026-11-28
source_type: original article
Citation: "Poterucha TJ, Hughes JW, Brener MI, Chuang ML, Hamid NB, Snyder C, Thompson J, Ungarten J, Takahashi K, Lindman BR, Roedan Oliver FA, Finer J, Hartzel D, Hartman H, Long A, Rocha D, Malta P, Castillo M, Pimentel Ricart R, Ruhl JA, vanMaanen D, Rogers AJ, Perez M, Tastet O, Avram R, Nishimura R, Granada JF, Mack MJ, Leon MB, Elias P, Cohen DJ; PREVUE-VALVE Study Investigators. AI-ECG detection of structural heart disease in the community setting: transportability and spectrum effects in the PREVUE-VALVE study. J Am Coll Cardiol. 2026;88(7):752–764. doi:10.1016/j.jacc.2026.06.013"
DOI: "https://doi.org/10.1016/j.jacc.2026.06.013"
tags: [artificial-intelligence-ECG, structural-heart-disease, screening, diagnostic-accuracy, transportability]
rating: low
tier: supplementary
raw_path: raw/AI-ECG-SHD-JACC-2026.md
---

# AI-ECG Detection of Structural Heart Disease in the Community Setting: Transportability and Spectrum Effects in the PREVUE-VALVE Study

## Authors, Journal, Affiliations, Type, DOI
- **Authors:** Timothy J. Poterucha, MD; John Weston Hughes, PhD (joint first authors); Michael I. Brener, MD, MS; Michael L. Chuang, MD; Nadira B. Hamid, MD; Clayton Snyder, MPH; Julia Thompson, MS; Jena Ungarten, MS; Kayo Takahashi, MD, PhD; Brian R. Lindman, MD, MSCI; Francisco Alberto Roedan Oliver, MD; Joshua Finer, MS; Dustin Hartzel, BS; Heidi Hartman, MD, MS; Aaron Long, MS; Daniel Rocha, MS; Paloma Malta, MD; Michelle Castillo, BS; Ramon Pimentel Ricart, MD; Jeffrey A. Ruhl, MS; David vanMaanen, MS; Albert J. Rogers, MD, MBA; Marco Perez, MD; Olivier Tastet, MSc; Robert Avram, MD; Raphael Nishimura, PhD; Juan F. Granada, MD; Michael J. Mack, MD; Martin B. Leon, MD; Pierre Elias, MD; David J. Cohen, MD, MSc (joint senior authors); on behalf of the PREVUE-VALVE Study Investigators
- **Affiliations:** Department of Cardiology, Mayo Clinic, Rochester, MN; Division of Cardiology, Columbia University Irving Medical Center, New York, NY; Cardiovascular Research Foundation, New York, NY; Minneapolis Heart Institute Foundation, MN; Vanderbilt University Medical Center, Nashville, TN; NewYork-Presbyterian Hospital, New York, NY; Stanford University School of Medicine, CA; Montreal Heart Institute, Quebec, Canada; Institute for Social Research, University of Michigan, Ann Arbor, MI; Baylor Scott & White Health, Dallas, TX; St Francis Hospital, Roslyn, NY
- **Journal:** *Journal of the American College of Cardiology* 2026;88(7):752–764, 18 August 2026 (open access, CC BY-NC-ND). Manuscript received 17 March 2026; revised 11 June 2026; accepted 12 June 2026
- **Type:** Original research — prospective, community-based diagnostic accuracy study of an AI-ECG model, with comparison to hospital-based derivation and external validation cohorts. ClinicalTrials.gov NCT05357404
- **DOI:** 10.1016/j.jacc.2026.06.013
- **Ethics and disclosures:** Sterling Institutional Review Board approval and informed consent; Declaration of Helsinki. Funded by the PREVUE-VALVE study sponsors (not itemised in the text reviewed); author disclosures are listed in the source document

## Overview
AI-ECG models detect structural heart disease with high accuracy in hospital populations, where disease is common and advanced, and that performance is widely assumed to transfer to community screening. This study tested the assumption directly by applying EchoNext, a convolutional network trained on hospital-based ECGs, to 2,402 community-dwelling adults aged 65–85 in PREVUE-VALVE, all of whom had in-home ECG and a core-laboratory transthoracic echocardiogram. Discrimination fell from AUC 82.5% in the internal hospital test cohort to **71.0%** in the community cohort, where structural heart disease prevalence was **7.5%** rather than 42.8% and disease was milder and phenotypically different (more moderate tricuspid regurgitation, less systolic heart failure). Propensity matching attenuated but did not eliminate the gap (AUC 76.3%), and performance improved in subgroups with higher prevalence or greater severity — abnormal ECG 79.3%, impaired health status 76%. The study measures transportability, not clinical utility: no outcome data, no calibration analysis by decision threshold, and the model remains proprietary.

## Keywords
artificial intelligence, AI-ECG, structural heart disease, valvular heart disease, screening, transportability, spectrum effect, positive predictive value, PREVUE-VALVE

## Key Takeaways

### The Question
- AI diagnostic models are developed in hospital populations enriched for disease prevalence and severity, where health and disease separate clearly
- In community populations the same conditions are milder and more heterogeneous, so the model's learned features may no longer discriminate — a problem invisible during development and visible only on deployment
- AI-ECG for structural heart disease was used as the test case

### Design
- **PREVUE-VALVE** (NCT05357404): random sample of adults aged 65–85 with a retail-pharmacy prescription history, invited by e-mail, text or mail; in-home 12-lead ECG and transthoracic echocardiogram
- Of 3,000 participants, 2,402 formed the analytic cohort after excluding missing or poor-quality waveforms, paced rhythms, uninterpretable LVEF and prior valve intervention
- Median age 71 years (IQR 67–75), 57.9% female, structural heart disease prevalence **7.5%**
- **EchoNext v2** — convolutional neural network taking ECG, age and sex; trained on hospital-based ECGs with an echocardiogram within a year
- Comparisons: internal New York-Presbyterian test cohort, three external hospital cohorts (Stanford, Montreal, New York-Presbyterian Queens), and propensity-matched comparisons
- Metrics: AUC, area under the precision–recall curve, sensitivity, specificity, PPV and NPV at a balanced threshold and at fixed 75% sensitivity

### Results

| Measure | PREVUE-VALVE (community) | Hospital test cohort |
|---|---|---|
| Structural heart disease prevalence | **7.5%** | 42.8% |
| AUC | **71.0%** (95% CI 66.3–75.5) | 82.5% (81.9–83.1) |
| Severe disease among cases | 16% | 56% |
| Sensitivity at balanced threshold | 66.9% | — |
| Specificity at balanced threshold | 66.9% | — |
| PPV at balanced threshold | **14.1%** (11.8–16.5) | — |
| NPV at balanced threshold | **96.1%** (95.2–97.1) | — |

- **Propensity matching to the hospital cohort raised AUC to 76.3%** — attenuation, not elimination, of the difference
- **External hospital cohorts ranged 76.0–79.3%**, so the model's performance was consistent across hospital settings and fell specifically in the community setting
- **Better than a clinical baseline model** incorporating age, sex, ECG abnormality and impaired health status (AUC 65.6%; P=0.02)
- **Subgroups with more disease did better:** clinically abnormal ECG 79.3% (75.1–83.4; PPV 20.4%, NPV 96.4%); KCCQ-OS <90 76% (70–82); abnormal ECG or KCCQ <90 combined 76.9% (71.9–81.1)
- **Sex difference:** AUC 82.4% in men versus 63.3% in women (P<0.0001); excluding moderate or severe tricuspid regurgitation narrowed it (82.8% vs 72.3%), and restricting to abnormal ECGs eliminated it (84.0% vs 86.4%)
- **Phenotype shift:** moderate tricuspid regurgitation was more frequent in the community cohort (36% vs 17% of cases) and systolic heart failure less frequent (10% vs 43%)

### Interpretation
- The gap is attributable to **disease spectrum and clinical context**, not to the model's internal validity: it performed consistently across hospital cohorts and lost discrimination only where prevalence and severity fell
- **Positive predictive value is the practical casualty:** at a balanced threshold, seven in eight positive results were false positives in this population, while the negative predictive value stayed high
- The authors argue that AI models should be evaluated in their **intended-use population**, not only in derivation-like cohorts

## Limitations of the document
- **A single community cohort.** One United States sample recruited through pharmacy prescription records; no replication in another community population, and participants are not a random sample of the general population
- **No clinical outcomes.** The endpoint is echocardiographic structural heart disease, not symptoms, events or the yield of a screening programme; whether the model changes management is untested
- **Calibration is not reported** in the text reviewed. Discrimination (AUC) can be preserved or lost independently of calibration, and PPV depends on the threshold chosen, which was set at the balanced point rather than at a clinically mandated operating point
- **The model is proprietary.** EchoNext is not openly available, so the transportability finding cannot be reproduced or tested on another population by other groups
- **Different ECG acquisition systems** (GE MUSE and QT Medical) from those used in the hospital cohorts, so vendor effects and spectrum effects are not fully separable
- **Echocardiography was the reference standard and was performed in the home**, with core-laboratory interpretation but different machines and a protocol that did not measure LV wall thickness in 472 participants
- **Subgroup analyses are exploratory and unadjusted for multiplicity**, including the sex difference, which the authors attribute to phenotype mix rather than to the model
- **Low rating reflects design, not importance:** this is a diagnostic-accuracy study of one model in one population, rated low because its conclusions are transportability claims rather than outcome evidence and because it does not alter management guidance

## Key Concepts Mentioned
- **AI-ECG** — deep learning applied to the 12-lead ECG to infer structural disease; see [[entities/PMCardio-Queen-of-Hearts]] for the occlusion-MI application
- **Structural heart disease** — valvular disease, ventricular dysfunction, hypertrophy and pulmonary hypertension on echocardiography
- **Transportability and spectrum effect** — the fall in model performance when prevalence and severity differ between development and deployment populations
- **Positive and negative predictive value** — prevalence-dependent metrics that determine screening usefulness, as distinct from AUC
- **Propensity score matching** — used here to separate case-mix differences from setting
- **PREVUE-VALVE** — the community cohort that supplied the test population
- **EchoNext** — the AI-ECG model evaluated

## Key Entities Mentioned
- **PREVUE-VALVE Study Investigators** (NCT05357404) — the community echocardiography study
- **EchoNext** — the AI-ECG model, developed by the New York-Presbyterian/Columbia group
- **New York-Presbyterian**, **Columbia University Irving Medical Center**, **Mayo Clinic**, **Cardiovascular Research Foundation** — principal sites
- **Stanford**, **Montreal Heart Institute**, **New York-Presbyterian Queens** — external hospital validation cohorts
- **GE MUSE** and **QT Medical** — ECG acquisition systems used in the community cohort
- **Kansas City Cardiomyopathy Questionnaire (KCCQ-OS)** — health-status measure used to define an enriched subgroup
- **Journal of the American College of Cardiology** — publisher

## Wiki Pages Updated
- Created: wiki/sources/AI-ECG-SHD-JACC-2026.md (supplementary tier; not indexed)
- Updated: wiki/entities/PMCardio-Queen-of-Hearts.md
- Updated: wiki/concepts/ECG.md
