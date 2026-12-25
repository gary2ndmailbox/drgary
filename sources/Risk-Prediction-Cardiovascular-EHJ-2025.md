---
dg-publish: true
title: "Risk Prediction of Cardiovascular Disease in the Asia-Pacific Region: The SCORE2 Asia-Pacific Model"
date_ingested: 2026-12-20
source_type: original article
Citation: "SCORE2 Asia-Pacific writing group, Hageman SHJ, Huang Z, Lee H, Kaptoge S, Dorresteijn JAN, et al. Risk prediction of cardiovascular disease in the Asia-Pacific region: the SCORE2 Asia-Pacific model. Eur Heart J. 2025 Feb 21. doi:10.1093/eurheartj/ehae609"
DOI: "https://doi.org/10.1093/eurheartj/ehae609"
tags: [humans, cardiovascular-diseases, male, female, middle-aged, algorithms, asia, risk-assessment, ascvd-risk-assessment, cardiovascular-kidney-metabolic-syndrome]
rating: high
raw_path: raw/Risk-Prediction-Cardiovascular-EHJ-2025.md
---

# Risk Prediction of Cardiovascular Disease in the Asia-Pacific Region: The SCORE2 Asia-Pacific Model

## Authors, Journal, Affiliations, Type, DOI

- **Authors:** SCORE2 Asia-Pacific writing group; Hageman SHJ, Huang Z, Lee H, Kaptoge S, Dorresteijn JAN, et al. (complete author list and institutional affiliations not reproduced in PMC JATS XML full-text extract).
- **Journal:** *European Heart Journal* 2025 Feb 21 (accompanying editorial comment: M. Woodward, "Understanding cardiovascular risk scores in the international context", https://doi.org/10.1093/eurheartj/ehae805).
- **Collaboration:** Designed and completed by the SCORE2 Asia-Pacific Working Group in collaboration with the ESC Cardiovascular Risk Collaboration.
- **Document Type:** Original article (model recalibration and external validation study; PMC Open Access PMC11842970; PMID 39217477).
- **DOI:** [https://doi.org/10.1093/eurheartj/ehae609](https://doi.org/10.1093/eurheartj/ehae609)

## Overview

SCORE2 Asia-Pacific systematically recalibrates the European sex-specific, competing-risk-adjusted SCORE2 10-year cardiovascular disease (CVD) risk algorithm for apparently healthy adults aged 40-69 years without prior CVD or diabetes mellitus across Asia and Oceania. Retaining the original SCORE2 predictor coefficients derived from European cohorts (44 Emerging Risk Factor Collaboration cohorts and UK Biobank), the investigators converted country-specific WHO Global Health Estimates 2019 CVD mortality rates into fatal and non-fatal CVD incidence using age-, sex-, and region-specific multipliers derived from 8,405,574 individuals (556,421 CVD events) across five Asian datasets, grouped into four risk regions. External validation in 9,560,266 individuals without prior CVD or diabetes from 13 prospective studies across 12 countries (350,550 incident CVD events) yielded a pooled competing-risk-adjusted Harrell's C-index of 0.710 (95% CI 0.677-0.744; cohort range 0.605-0.840), matching WHO CVD risk chart discrimination (difference -0.003, 95% CI -0.034 to 0.028). Predicted 10-year CVD risk varied several-fold across risk regions and was generally higher than original European SCORE2 estimates for identical risk factor profiles, providing a contemporarily recalibrated, competing-risk-adjusted tool that can be updated with local registry data.

## Keywords

SCORE2 Asia-Pacific; CVD risk prediction; Asia-Pacific; Recalibration; Competing risk; External validation; WHO risk charts; Global Health Estimates; Non-HDL cholesterol; Primary prevention

## Key Takeaways

### 1. Model Architecture, Target Population, and Endpoints

- **Algorithm basis:** Uses the original sex-specific, competing-risk-adjusted SCORE2 predictor coefficients derived from 44 Emerging Risk Factor Collaboration cohorts and the UK Biobank.
- **Included predictors:** Age, current smoking, history of diabetes mellitus (included at derivation with adjustment because aggregate population mortality/risk-factor data could not exclude diabetes, though SCORE2 Asia-Pacific is **not** intended for clinical use in patients with diabetes), systolic blood pressure (SBP), total cholesterol, and HDL cholesterol, plus age-interaction terms for all predictors. Risk charts display **non-HDL cholesterol** rather than separate total and HDL cholesterol values for practical use.
- **Target population:** Apparently healthy individuals aged 40-69 years without prior CVD or diabetes mellitus.
- **Primary composite outcome:** First occurrence of cardiovascular mortality (death from coronary heart disease, heart failure, stroke, or sudden death), non-fatal myocardial infarction, or non-fatal stroke, with non-CVD deaths treated as competing events.
- **Coefficient transportability:** Refitting the SCORE2 model in several Asia-Pacific prospective cohorts showed no substantial geographical heterogeneity in subdistribution hazard ratios compared with original European SCORE2 coefficients (Supplementary Figure S8 in the journal supplement).
- **Online calculators:** Planned integration into the ESC CVD risk prediction app and CE-marked U-Prevent tool (www.U-Prevent.com); research-only R Shiny implementation at https://hagemanshj.shinyapps.io/SCORE2ASIAPACIFIC/.

### 2. Four Asia-Pacific Risk Regions and Data Availability

Countries were assigned to four risk regions using the same WHO Global Health Estimates 2019 age- and sex-standardized overall CVD mortality cutoffs (`I00-I99`) per 100,000 population as European SCORE2:

| Risk Region | WHO GHE Age- and Sex-Standardized CVD Mortality (per 100,000) | Countries Explicitly Named in Main Text | Specific Note on HK, Singapore, China, Taiwan, Japan, South Korea |
|---|---|---|---|
| Low risk | <100 | Not listed country-by-country in XML prose (mapped in Figure 2 / Table S4) | Main text references low-risk region calibration results alongside Singapore NHG/NUHS and South Korea NHIS, without enumerating the full country table in XML text |
| Moderate risk | 100 to <150 | Not listed country-by-country in XML prose (mapped in Figure 2 / Table S4) | Exact assignments for Hong Kong, China, Taiwan, Japan, South Korea, and Singapore are in Figure 2 and Supplementary Table S4 (absent from PMC XML text) |
| High risk | 150 to <300 | Not listed country-by-country in XML prose (mapped in Figure 2 / Table S4) | Fewer high-quality longitudinal validation cohorts available; lower-quality mortality data noted |
| Very high risk | >=300 | Not listed country-by-country in XML prose (mapped in Figure 2 / Table S4) | Fewer high-quality longitudinal validation cohorts available; lower-quality mortality data noted |

*Data-completeness note:* The PMC JATS XML full-text extract does not include the image map of Figure 2 or Supplementary Table S4, so individual region assignments for Hong Kong, Singapore, China, Taiwan, Japan, and South Korea cannot be confirmed solely from this source text. For cross-reference, the Singapore validation study ([[sources/Cardiovascular-Disease-Risk-LancetReg-2026]], rating: high) explicitly classifies Singapore as a low-risk region under SCORE2 Asia-Pacific.

### 3. Recalibration Data Sources and External Validation Cohorts

- **Mortality and risk-factor inputs:** Country-specific CVD mortality from WHO Global Health Estimates (GHE) 2019; age- and sex-specific mean risk factors (SBP, total cholesterol, HDL cholesterol, diabetes prevalence, smoking status) from NCD-RisC; risk-factor correlation structures for simulations from Korean NHIS.
- **Multiplier derivation (fatal-to-non-fatal + fatal conversion):** Combined data on **8,405,574 individuals (556,421 CVD events)** across five Asian sources (plus original European SCORE2 multipliers to stabilize age slopes):

| Data Source | Country | Role Reported in Main Text |
|---|---|---|
| Singhealth dataset | Singapore | Multiplier derivation (recalibration) |
| Korean National Health Insurance Service (NHIS) | South Korea | Multiplier derivation, risk-factor correlation for simulation, and calibration assessment |
| CHinese Electronic health Records Research in Yinzhou (CHERRY) | China | Multiplier derivation (recalibration) |
| Brunei Healthcare Information Management System (BruHIMS) | Brunei Darussalam | Multiplier derivation and calibration assessment (7-year follow-up; high missing data) |
| Health Checks Ubon Ratchathani (HCUR) | Thailand | Multiplier derivation and calibration assessment |
| NHG/NUHS health cluster | Singapore | External calibration assessment (approximately nationally representative) |

- **Multiplier pattern:** Multipliers were somewhat higher in women than in men, decreased with age (mirroring European SCORE2), and were lower in higher-risk regions than in low/moderate-risk regions.
- **External validation pool:** **9,560,266 individuals** without prior CVD or diabetes across **13 prospective studies in 12 countries** (**350,550 incident CVD events**). Individual cohort names and cohort-specific C-indices (including whether Hong Kong CRISPS or Singapore NHG/NUHS contributed cohort-specific C-indices) are contained in Figure 4 and Supplementary Table S2, which are **not reproduced** in the PMC XML extract.

### 4. Discrimination and Calibration Performance

| Metric / Cohort | Result Reported in Main Text | Comparison vs WHO Risk Charts / Original SCORE2 |
|---|---|---|
| Pooled C-index (all 13 studies, 12 countries) | **0.710** (95% CI **0.677-0.744**) | Comparable to WHO CVD risk charts (lab-based): difference **-0.003** (95% CI **-0.034 to 0.028**) |
| Cohort-specific C-index range | **0.605** (95% CI 0.597-0.613) to **0.840** (95% CI 0.771-0.909) | Broadly similar in men and women and across all four risk regions |
| Singapore NHG/NUHS calibration | Predicted risks **matched observed risks well** | Similar performance to WHO CVD risk charts |
| Thailand HCUR calibration | **Best match** to observed risks | Better calibration than WHO CVD risk charts |
| South Korea NHIS calibration | Predicted risks **higher than observed risks** (overestimation) | Similar performance to WHO CVD risk charts |
| Brunei BruHIMS calibration | **Overestimated** observed risks (note: 7-year follow-up, high missing data) | WHO CVD risk charts **underestimated** observed risks |
| Hong Kong CRISPS | Not mentioned in PMC XML main text | Check Figure 4 / Supplementary Table S2 in original PDF if required |
| Overall vs original European SCORE2 | Generally **better matched** observed incidence | Predicted risks generally **higher** than original SCORE2 for identical risk-factor profiles |

*Statistical calibration note:* Formal goodness-of-fit testing (e.g., modified Nam-D'Agostino) was intentionally omitted because it lacks an extension to the competing-risk setting and is inherently power-dependent. Calibration was assessed visually per 5-year age group only in cohorts deemed approximately nationally representative (NHIS, NHG/NUHS, HCUR, BruHIMS).

### 5. Estimated 10-Year CVD Risk Variation and Threshold Context

Color bands on the SCORE2 Asia-Pacific risk charts represent categories of predicted 10-year CVD risk and do **not** represent universal automatic treatment thresholds. The authors emphasize that treatment cutoffs depend on local CVD burden, national prevention guidelines, socioeconomic context, and patient-physician preferences, and may be either age-specific (as in European ESC guidelines) or age-independent.

| Metric | Low-Risk Region | Very-High-Risk Region |
|---|---|---|
| Example profile: 50-year-old non-smoker, SBP 140 mmHg, TC 5.5 mmol/L, HDL-C 1.3 mmol/L (men) | **7%** | **14%** |
| Example profile: 50-year-old non-smoker, SBP 140 mmHg, TC 5.5 mmol/L, HDL-C 1.3 mmol/L (women) | **3%** | **13%** |
| Simulated population aged 40-69 years with predicted 10-year risk >10% (men) | **38%** | **92%** |
| Simulated population aged 40-69 years with predicted 10-year risk >10% (women) | **0.8%** | **87%** |

*Reporting standard:* Analysis and reporting followed PROBAST and TRIPOD guidelines using R 4.3.2 and Stata 15.1.

## Limitations of the document

- **European derivation coefficients:** Original SCORE2 coefficients were derived from predominantly European cohorts (Emerging Risk Factor Collaboration and UK Biobank), though refitting in Asia-Pacific cohorts showed no substantial geographical heterogeneity in subdistribution hazard ratios.
- **Overlap between recalibration and validation cohorts:** Several datasets (e.g., NHIS, HCUR, BruHIMS) contributed to both multiplier derivation and external calibration assessment due to the scarcity of nationally representative datasets capturing both fatal and non-fatal events; discrimination remains unbiased because recalibration does not alter coefficients.
- **Data sparsity and quality in higher-risk regions:** High- and very-high-risk countries had fewer high-quality longitudinal external validation cohorts and lower-quality mortality data for recalibration; available cohorts in some countries were not nationally representative.
- **Within-region heterogeneity:** Calibration differences within the low-risk region (e.g., NHIS overestimation vs NHG/NUHS good fit) indicate residual within-region and within-country variation that may benefit from country-specific or subnational recalibration.
- **Follow-up and missingness in BruHIMS:** BruHIMS had only 7-year follow-up (contributing to 10-year risk overestimation since risk rises steepest late in the decade) and high missingness (diminishing risk-factor associations and discrimination).
- **Omitted predictors and endpoints:** Does not incorporate medication use (lipid-lowering or antihypertensive therapy), family history, socioeconomic status, nutrition, physical activity, renal function, or ethnicity; does not model separate stroke etiologies (ischemic vs hemorrhagic).
- **Raw text extract limitation:** `raw/Risk-Prediction-Cardiovascular-EHJ-2025.md` is a PMC JATS XML full-text extract omitting embedded images/tables for Figures 2-5 and Supplementary Tables S1-S14; exact country-to-region listings, individual cohort C-indices (such as HK CRISPS and Singapore NHG/NUHS numeric C-indices), and chart color cutoffs are not present in the extracted text.

## Key Concepts Mentioned

- [[concepts/ASCVD-Risk-Assessment]]
- [[concepts/Dyslipidemia-Management]]
- [[entities/Hypertension|Hypertension Management]]
- [[concepts/Chronic-Kidney-Disease]]
- Competing risk adjustment
- Systematic model recalibration

## Key Entities Mentioned

- SCORE2 Asia-Pacific
- SCORE2
- WHO CVD risk charts
- China-PAR
- Globorisk
- Japanese JALS risk score
- U-Prevent
- [[entities/Ischemic-Stroke]]
- [[entities/Heart-Failure]]
- [[entities/Type-2-Diabetes]]
- Cardiovascular-Kidney-Metabolic Syndrome (tag context; not modeled in SCORE2 Asia-Pacific)

## Wiki Pages Updated

- `wiki/sources/Risk-Prediction-Cardiovascular-EHJ-2025.md`
