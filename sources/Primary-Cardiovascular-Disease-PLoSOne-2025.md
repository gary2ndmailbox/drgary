---
dg-publish: true
title: "Primary Prevention Cardiovascular Disease Risk Prediction Model for Contemporary Chinese (1°P-CARDIAC): Model Derivation and Validation Using a Hybrid Statistical and Machine-Learning Approach"
date_ingested: 2026-12-26
source_type: original article
Citation: "Zhou Y, Lin CJ, Yu Q, Blais JE, Wan EYF, Wong E, et al. Primary prevention cardiovascular disease risk prediction model for contemporary Chinese (1°P-CARDIAC): Model derivation and validation using a hybrid statistical and machine-learning approach. PLoS One. 2025;20(7):e0322419. doi:10.1371/journal.pone.0322419"
DOI: "https://doi.org/10.1371/journal.pone.0322419"
tags: [humans, male, female, middle-aged, cardiovascular-diseases, machine-learning, primary-prevention, aged, ascvd-risk-assessment, cardiovascular-kidney-metabolic-syndrome]
rating: medium
raw_path: raw/Primary-Cardiovascular-Disease-PLoSOne-2025.md
tier: supplementary
---

# Primary Prevention Cardiovascular Disease Risk Prediction Model for Contemporary Chinese (1°P-CARDIAC): Model Derivation and Validation Using a Hybrid Statistical and Machine-Learning Approach

## Authors, Journal, Affiliations, Type, DOI
- **Authors:** Yekai Zhou (co-first), Celia Jiaxi Lin (co-first), Qiuyan Yu, Joseph Edgar Blais, Eric Yuk Fai Wan, Emmanuel Wong, Kathryn Tan, David Chung-Wah Siu, Kai Hang Yiu, Esther Wai Yin Chan, Doris Yu, William Wong, Tak-Wah Lam, Ian Chi Kei Wong, Ruibang Luo (co-corresponding), and Celine S. L. Chui (co-corresponding)
- **Journal:** PLOS One, 2025;20(7):e0322419 (published July 28, 2025)
- **Affiliations:** School of Computing and Data Science, School of Nursing, Department of Pharmacology and Pharmacy, Department of Family Medicine and Primary Care, and Department of Medicine, The University of Hong Kong; Laboratory of Data Discovery for Health (D24H), Hong Kong Science Park; Advanced Data Analytics for Medical Science (ADAMS) Limited; Aston Pharmacy School, Aston University (Birmingham, UK)
- **Type:** Retrospective longitudinal EHR cohort model derivation and geographic external validation (TRIPOD-reported)
- **DOI:** https://doi.org/10.1371/journal.pone.0322419
- **Ethics / ID:** `UW20-073` (`PMID: 40720453`)
- **Funding:** Innovation and Technology Fund (Innovation and Technology Commission, Hong Kong) and Amgen Asia Holdings Limited

## Overview
Using territory-wide Hong Kong Hospital Authority (HA) electronic health records (2004 to 2019), investigators derived and geographically validated 1°P-CARDIAC, a hybrid statistical and machine-learning (XGBoost Cox with ridge regularization) primary-prevention CVD risk prediction model for contemporary Chinese adults. Derivation used 179,953 patients in Hong Kong West Cluster (HKWC; 16,965 [9%] incident CVD events; median follow-up 6.8 years; 10-year Kaplan-Meier event rate 11.7%), and geographic validation used 1,083,924 patients in Kowloon (n=522,631; 14% events; 10-year rate 16.2%) and New Territories (n=561,293; 12% events; 10-year rate 14.1%). The 103-variable full model achieved Harrell C-statistic 0.87 (95% CI 0.87 to 0.87; calibration slope 0.94) internally and 0.82 (95% CI 0.82 to 0.82) in both external validation cohorts, outperforming the 8-variable basic model (validation C 0.71 to 0.72), PREDICT (0.71 to 0.72), PCE White (0.70 to 0.71), China-PAR (0.69 to 0.70), Framingham Asian (0.69 to 0.70), and PCE African (0.68).

## Keywords
1°P-CARDIAC, cardiovascular risk prediction, Hong Kong Hospital Authority, XGBoost Cox, machine learning, China-PAR, PCE, PREDICT, primary prevention

## Key Takeaways

### Cohort Construction and Outcomes (2004 to 2019)
- Data source: Hong Kong HA EHR covering >70% of Hong Kong hospitalizations (prior validation PPV 85% MI, 91% stroke); index date was first lipid test since 2004.
- Excluded prior CVD, death on index date, heart failure, or use of cardiac glycosides or nitrates.
- Composite outcome (ICD-9-CM): first coronary heart disease, ischemic or hemorrhagic stroke, peripheral artery disease, or revascularization.

| Cohort Metric | Derivation: HK Island (HKWC) | Validation: Kowloon | Validation: New Territories |
|---|---|---|---|
| Participants, n | 179,953 | 522,631 | 561,293 |
| Age, yr (median, IQR) | 57 (47 to 67) | 60 (51 to 70) | 58 (50 to 66) |
| Female sex, n (%) | 97,516 (54%) | 291,035 (56%) | 307,740 (55%) |
| Hypertension / Diabetes, % | 39% / 20% | 65% / 25% | 63% / 24% |
| Dyslipidemia / AF / CKD, % | 7% / 1% / 1% | 6% / 1% / 0% | 5% / 1% / 0% |
| Total person-years | 1,288,080 | 4,038,513 | 4,303,907 |
| Median follow-up, yr (5th to 95th) | 6.8 (0.4 to 15.2) | 7.8 (1.0 to 15.4) | 7.8 (1.2 to 15.3) |
| Incident CVD events, n (%) | 16,965 (9%) | 73,551 (14%) | 67,189 (12%) |
| Event rate per 1,000 person-years | 13 | 18 | 16 |
| 10-year KM event rate, % (95% CI) | 11.7% (11.5 to 11.9) | 16.2% (16.1 to 16.3) | 14.1% (13.9 to 14.2) |
| CHD / MI / Stroke / PAD share, % | • CHD: 64% (MI 10%)<br>• Stroke: 32%<br>• PAD: 4% | • CHD: 55% (MI 18%)<br>• Stroke: 43%<br>• PAD: 3% | • CHD: 56% (MI 16%)<br>• Stroke: 42%<br>• PAD: 3% |
| 28-day fatal events, n (%) | 978 (6%) | 6,576 (9%) | 4,938 (7%) |

### Model Architecture and Adjusted Hazard Ratios
- Predictors retained if missingness <10% (labs imputed via MICE), event rate >1% (disease/medication history), and P<0.05 in LASSO regression (103 covariates total).
- Eight mandatory variables: age, sex, HDL-C, dyslipidemia, diabetes, atrial fibrillation, hypertension, and chronic kidney disease (with 8 additional clinically important mandatory-field inputs: LDL-C, HbA1c, SBP, DBP, and prior lipid-lowering, antihypertensive, antidiabetic, and antiplatelet drug use).
- Hybrid full model regressed ridge-regularized Cox proportional hazards on mandatory variables plus an XGBoost nonlinear/interaction risk score (SHAP highlighted creatine kinase, INR, eGFR, and U-shaped electrolyte associations).

| Mandatory Variable | Basic Model HR (95% CI) | Basic P Value | Full Model HR (95% CI) | Full P Value |
|---|---|---|---|---|
| Age (per year) | 1.04 (1.04 to 1.05) | <0.05 | 1.01 (1.00 to 1.01) | <0.05 |
| Female sex | 0.62 (0.60 to 0.64) | <0.05 | 0.88 (0.86 to 0.91) | <0.05 |
| HDL-C (per 1 mmol/L) | 0.70 (0.67 to 0.73) | <0.05 | 0.87 (0.84 to 0.91) | <0.05 |
| Dyslipidemia | 1.89 (1.81 to 1.97) | <0.05 | 1.19 (1.14 to 1.24) | <0.05 |
| Atrial fibrillation | 1.60 (1.45 to 1.77) | <0.05 | 1.02 (0.92 to 1.12) | 0.71 |
| Hypertension | 1.19 (1.16 to 1.23) | <0.05 | 1.03 (1.00 to 1.06) | 0.38 |
| Diabetes | 1.29 (1.25 to 1.33) | <0.05 | 1.01 (0.98 to 1.05) | 0.06 |
| Chronic kidney disease | 2.04 (1.81 to 2.29) | <0.05 | 1.12 (1.00 to 1.25) | 0.06 |
| XGBoost risk score | Not included | Not applicable | 1.06 (1.06 to 1.06) | <0.05 |

### External Validation Performance (1,000 Bootstrap Replicates)

| Model | Kowloon Harrell C (95% CI) | New Territories Harrell C (95% CI) | Recalibration Note |
|---|---|---|---|
| **1°P-CARDIAC (full, 103 vars)** | 0.82 (0.82 to 0.82) | 0.82 (0.82 to 0.82) | Best Brier score and decision-curve net benefit |
| **1°P-CARDIAC (basic, 8 vars)** | 0.71 (0.71 to 0.71) | 0.72 (0.72 to 0.72) | Recalibrated; derivation C 0.75, slope 0.91 |
| PREDICT | 0.71 (0.71 to 0.71) | 0.72 (0.72 to 0.72) | Recalibrated |
| PCE (White) | 0.70 (0.70 to 0.70) | 0.71 (0.71 to 0.71) | Unrecalibrated in Table 4 footnote |
| China-PAR | 0.69 (0.69 to 0.69) | 0.70 (0.70 to 0.70) | Recalibrated; overestimated high-risk patients |
| Framingham (Asian) | 0.69 (0.69 to 0.69) | 0.70 (0.70 to 0.70) | Underperformed in care-seeking EHR population |
| PCE (African) | 0.68 (0.68 to 0.68) | 0.68 (0.68 to 0.68) | Recalibrated |

- Note on internal validation: 100 repeats of 10-fold cross-validation yielded C 0.87 (calibration slope 0.94) for the full model and C 0.75 (calibration slope 0.91) for the basic model.
- Note on IMACE 2026 exclusion: IMACE 2026 declined to endorse 1°P-CARDIAC due to lack of prior CPG endorsement, proprietary/access constraints, and input burden relative to parsimonious scores.

## Limitations of the document
- **Healthcare-seeking EHR spectrum and missing lifestyle data:** Inclusion required lipid (derivation) and blood pressure plus lipid testing (validation) within public hospitals/clinics, generating elevated 10-year CVD rates (11.7% to 16.2%) not representative of healthy community adults; smoking, alcohol, and inflammatory biomarkers (CRP, neutrophils) had high missingness and were omitted from the basic model.
- **No data/code sharing and non-transportable 103-variable dependency:** HA data-governance rules prohibit sharing the dataset or analysis syntax, and the full model relies on 103 EHR features (including troponin, creatine kinase, INR, healthcare utilization, and diagnoses such as dementia/cancer) not routinely entered in manual primary-care calculators.
- **Internal optimism and wording discrepancy:** Abstract reports derivation metrics (C 0.87 vs 0.75) and claims "similar level of accuracy" between basic and full models, whereas external validation showed a 0.10 to 0.11 C-statistic gap (0.82 vs 0.71 to 0.72).
- **Time-static predictors and composite endpoint:** Longitudinal time-varying covariate updates were not modeled; the composite mixes CHD, ischemic/hemorrhagic stroke, PAD, and revascularization without disease-specific risks.
- **Coauthor industry relationships and non-local generalizability:** Several coauthors report prior Amgen/industry funding (study co-funded by Amgen Asia Holdings), and Hong Kong's urbanized healthcare profile differs from mainland rural and other East Asian populations.

## Key Concepts Mentioned
- [[concepts/ASCVD-Risk-Assessment]]: Hong Kong EHR comparison against China-PAR, PCE, PREDICT, and Framingham Asian; excluded from IMACE 2026 endorsements
- [[concepts/Dyslipidemia]]: baseline lipid profile entry criterion and mandatory HDL-C/dyslipidemia predictors
- [[concepts/Chronic-Kidney-Disease]]: mandatory CKD predictor and eGFR SHAP feature

## Key Entities Mentioned
- [[entities/Cardiovascular-Kidney-Metabolic-Syndrome]]: overlapping diabetes, HTN, dyslipidemia, and CKD primary-prevention domain
- [[entities/Type-2-Diabetes]]: 20% to 25% baseline prevalence; mandatory predictor
- [[entities/Hypertension]]: 39% to 65% baseline prevalence; mandatory predictor
- [[entities/Atrial-Fibrillation]]: 1% baseline prevalence; mandatory predictor
- 1°P-CARDIAC, China-PAR, PCE, PREDICT, Framingham (Asian): primary-prevention CVD risk prediction models

## Wiki Pages Updated
- `wiki/sources/Primary-Cardiovascular-Disease-PLoSOne-2025.md`
- `wiki/concepts/ASCVD-Risk-Assessment.md`
