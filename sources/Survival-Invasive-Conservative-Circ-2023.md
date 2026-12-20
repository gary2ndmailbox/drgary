---
dg-publish: true
title: "Survival After Invasive or Conservative Management of Stable Coronary Disease"
date_ingested: 2026-12-20
source_type: randomized-controlled-trial
Citation: "Hochman JS, Anthopolos R, Reynolds HR, Bangalore S, Xu Y, O'Brien SM, et al. Survival After Invasive or Conservative Management of Stable Coronary Disease. Circulation. 2023 Jan 03. doi:10.1161/CIRCULATIONAHA.122.062714"
DOI: "https://doi.org/10.1161/CIRCULATIONAHA.122.062714"
tags: [chronic-coronary-disease, mortality, cardiovascular-mortality, noncardiovascular-mortality, invasive-strategy, conservative-strategy, extended-follow-up, randomized-controlled-trial, bayesian-analysis]
rating: very high
raw_path: raw/Survival-Invasive-Conservative-Circ-2023.md
---

## Authors, Journal, Affiliations, Type, DOI

- **Authors:** Hochman JS, Anthopolos R, Reynolds HR, Bangalore S, Xu Y, O'Brien SM, et al.
- **Journal:** *Circulation*, 2023 Jan 3
- **Affiliations:** Sponsored by the National Institutes of Health / National Heart, Lung, and Blood Institute (NIH/NHLBI); vital status collected across 36 of the original 37 participating countries (1 pending regulatory approval; 3 using central death index data)
- **Type:** Randomized controlled trial, interim extended mortality follow-up (ISCHEMIA-EXTEND, `NCT04894877`)
- **DOI:** https://doi.org/10.1161/CIRCULATIONAHA.122.062714 | PMID: `36335918` | PMCID: `PMC9797439`

## Overview

ISCHEMIA-EXTEND is the ongoing extended vital-status follow-up of all 5,179 patients originally randomized in [[sources/Initial-Invasive-Conservative-NEJM-2020|ISCHEMIA]] to an initial invasive versus conservative management strategy for chronic coronary disease with moderate or severe ischemia. This interim report includes data through December 2021, spanning a median follow-up of 5.7 years with 557 total deaths (268 added during the extended phase). At 7 years, all-cause mortality did not differ between strategies (12.7% vs 13.4%; adjusted HR 1.00, 95% CI 0.85 to 1.18; log-rank P = 0.74). However, the initial invasive strategy was associated with lower 7-year cardiovascular mortality (6.4% vs 8.6%; difference -2.19%, 95% CI -3.85% to -0.53%; adjusted HR 0.78, 95% CI 0.63 to 0.96; Fine-Gray P = 0.008) offset by higher noncardiovascular mortality (5.6% vs 4.4%; difference +1.20%, 95% CI -0.32% to 2.72%; adjusted HR 1.44, 95% CI 1.08 to 1.91; Fine-Gray P = 0.015). No treatment-effect heterogeneity was evident across prespecified subgroups, including multivessel coronary artery disease on baseline coronary CT angiography.

## Keywords

ISCHEMIA-EXTEND, chronic coronary disease, all-cause mortality, cardiovascular mortality, noncardiovascular mortality, invasive strategy, conservative strategy, multivessel coronary disease, competing risks, Bayesian survival modeling

## Key Takeaways

### Background and Study Design

In the initial [[sources/Initial-Invasive-Conservative-NEJM-2020|ISCHEMIA]] phase (median 3.2 years), the invasive strategy produced more periprocedural MIs and fewer spontaneous MIs, with no difference in all-cause mortality (4-year rates 6.5% vs 6.4%; HR 1.05, 95% CI 0.83 to 1.32) and early signals of diverging 4-year cardiovascular mortality (4.1% vs 5.0%; HR 0.87, 95% CI 0.66 to 1.15) and noncardiovascular mortality (2.5% vs 1.4%; HR 1.63, 95% CI 1.06 to 2.52). Because spontaneous MI carried stronger subsequent mortality risk than periprocedural MI, ISCHEMIA-EXTEND tracked long-term survival (protocol consent permits up to 20 years).

Of 5,179 original participants, 289 (5.6%) had died during the initial trial phase, 29 (0.6%) withdrew without database search permission, and 36 (0.7%) declined extended follow-up, leaving 4,825 eligible participants (2,407 invasive, 2,418 conservative) for extended vital-status ascertainment. All 5,179 randomized participants were included in intention-to-treat analyses, censoring withdrawals at last known alive date. Consistent with the trial protocol, undetermined deaths were classified as cardiovascular deaths in primary analyses. Cause of death was not centrally adjudicated during the extended phase; one country could not supply cause of death (22 unclassified deaths), and 21 deaths had a proximate COVID-19 diagnosis (ascertained from July 2020).

### Statistical Analysis

All-cause mortality was estimated by Kaplan-Meier curves and log-rank testing; cardiovascular and noncardiovascular mortality used nonparametric cumulative-incidence functions and Fine-Gray tests to account for competing risks. Cause-specific Cox models adjusted for prespecified baseline covariates (sex, age, diabetes status, eGFR, and LVEF). Proportional-hazards tests showed no significant violation (all-cause P = 0.27; cardiovascular P = 0.06; noncardiovascular P = 0.26). Complementary Bayesian piecewise-exponential models (jointly modeling competing risks) estimated posterior mean adjusted absolute differences at 7 years and posterior probabilities exceeding 1 percentage point.

### Results

#### Baseline Characteristics

Among all 5,179 original participants, median age was 65 years, 23% were women, 16% Hispanic, 4% Black, 42% had diabetes, and median LVEF was 60% (0.60). Baseline characteristics did not differ meaningfully between the EXTEND-eligible cohort and the original cohort; those who withdrew or declined extended follow-up were older and more likely to be of Asian race.

#### 7-Year Mortality Outcomes (Median Follow-Up 5.7 Years)

A total of 557 deaths accrued (343 cardiovascular including undetermined deaths, 192 noncardiovascular, and 22 unclassified from the country lacking cause-of-death reporting). Curves for both cardiovascular and noncardiovascular mortality diverged at approximately 2.5 to 3 years in opposite directions:

| Mortality Endpoint | 7-Year Invasive Rate | 7-Year Conservative Rate | 7-Year Difference (95% CI) | Adjusted HR (95% CI) | Test P Value |
|---|---|---|---|---|---|
| All-cause mortality | 12.7% | 13.4% | -0.7 percentage points (not stated in text) | 1.00 (0.85 to 1.18) | Log-rank P = 0.74 |
| Cardiovascular mortality | 6.4% | 8.6% | -2.19% (-3.85% to -0.53%) | 0.78 (0.63 to 0.96) | Fine-Gray P = 0.008 |
| Noncardiovascular mortality | 5.6% | 4.4% | +1.20% (-0.32% to 2.72%) | 1.44 (1.08 to 1.91) | Fine-Gray P = 0.015 |

*(Compounding note: cardiovascular and noncardiovascular cumulative incidences do not sum identically to Kaplan-Meier all-cause mortality because of competing-risk estimation and the 22 unclassified deaths.)*

#### Bayesian Posterior Estimates at 7 Years

| Mortality Endpoint | Posterior Mean Adjusted Difference (95% CrI) | Posterior Probability of >=1% Advantage |
|---|---|---|
| All-cause mortality | +0.09% (-1.85% to +1.99%) | 13% favoring invasive; 17% favoring conservative |
| Cardiovascular mortality | -1.70% (-3.14% to -0.26%) | 82% favoring invasive |
| Noncardiovascular mortality | +1.65% (+0.37% to +2.82%) | 85% favoring conservative |

#### Subgroup and Sensitivity Analyses

No significant treatment-effect heterogeneity was observed across prespecified subgroups for all-cause, cardiovascular, or noncardiovascular mortality. Baseline coronary CT angiography was performed in 3,913 (76%) of 5,179 participants and was analyzable for multivessel disease (at least 70% stenosis definition) in 3,047 (78%); no significant interaction was found between presence or absence of multivessel disease and randomized strategy. Across both trial and extended phases, deaths consisted of 267 confirmed cardiovascular deaths, 192 noncardiovascular deaths, and 98 undetermined deaths (60 during extended follow-up, including 22 unclassified from one country). Hazard ratios were robust when new undetermined extended-phase deaths were reclassified as noncardiovascular, when deaths from the unclassified country were censored or treated as undetermined, and when time-varying nonproportional-hazards Bayesian models were applied.

### Discussion

With nearly double the deaths of the original report (557 vs 289), ISCHEMIA-EXTEND narrows the 7-year all-cause mortality estimate to HR 1.00 (95% CI 0.85 to 1.18), concordant with a prior meta-analysis of revascularization versus medical therapy trials (OR 0.99, 95% CI 0.90 to 1.09). The lower cardiovascular mortality (adjusted HR 0.78) similarly aligns with prior meta-analysis (OR 0.79, 95% CI 0.67 to 0.93). The excess noncardiovascular mortality in the invasive arm remains unexpected and unexplained. Authors note that the low overall death rate makes competing risks unlikely to explain the divergence alone. Prior trial-phase analysis noted more malignancy deaths in the invasive arm despite balanced baseline cancer prevalence and an association with cumulative radiation-exposing procedures, although the latency period makes radiation-induced carcinogenesis biologically implausible within the trial timeframe; dual antiplatelet therapy use was not linked to incident malignancy. Extended follow-up is planned through 2025 to reach a projected median of approximately 10 years. For shared decision-making, patients should weigh neutral 7-year survival against earlier angina-related quality-of-life gains with an invasive strategy reported previously in symptomatic patients.

## Limitations of the document

- Pragmatic extended follow-up collected only vital status and cause of death; no data were gathered on nonfatal MI, revascularization crossovers, medication adherence, angina burden, or quality of life after the initial 3.2-year median follow-up.
- Cause of death was not centrally adjudicated during the extended phase (though trial-phase site-reported cardiovascular death had 91% sensitivity and 96% confirmation against central adjudication).
- One country (22 deaths) could not provide cause of death, and one original country remained pending regulatory approval.
- The trial tested initial management strategies (routine catheterization vs selective catheterization) rather than revascularization versus no revascularization; 23% of conservative-arm patients had undergone revascularization by 4 years.
- Statistical power remained insufficient to definitively exclude small differences in all-cause mortality (95% CI 0.85 to 1.18).
- The extracted brief omits Table 1 (year-by-year mortality differences) and supplementary tables S1 to S8, limiting extraction of raw absolute death counts per treatment arm during the extended phase.

## Key Concepts Mentioned

- [[entities/Chronic-Coronary-Disease]]
- [[entities/Acute-Coronary-Syndrome]]
- [[entities/Left-Main-Coronary-Disease]]
- [[entities/Type-2-Diabetes]]
- [[concepts/Chronic-Kidney-Disease]]
- [[concepts/Complete-Revascularization]]
- [[concepts/DAPT-Strategies]]
- [[concepts/CT-Coronary-Angiography-in-Acute-Chest-Pain]]

## Key Entities Mentioned

- [[sources/Initial-Invasive-Conservative-NEJM-2020|ISCHEMIA]] (`NCT01471522`)
- ISCHEMIA-EXTEND (`NCT04894877`)
- [[entities/Chronic-Coronary-Disease|Chronic coronary disease]]
- Cardiovascular mortality
- Noncardiovascular mortality
- Malignancy-related death
- COVID-19
- Multivessel coronary artery disease
- Coronary CT angiography
- Dual antiplatelet therapy

## Wiki Pages Updated

- `wiki/sources/Survival-Invasive-Conservative-Circ-2023.md`
