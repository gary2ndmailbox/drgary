---
dg-publish: true
title: "Comparative Efficacy of Pharmacological Add-On Agents in Resistant Hypertension Including Aldosterone Synthase Inhibitors: A Bayesian Network Meta-Analysis"
date_ingested: 2026-12-20
source_type: meta-analysis
Citation: "Kumar B, Bharghavi B, S M, S S, Meher BR. Comparative efficacy of pharmacological add-on agents in resistant hypertension including aldosterone synthase inhibitors: a Bayesian network meta-analysis. Eur J Clin Pharmacol. 2026 Dec 15 (assigned issue 2027;83:2). doi:10.1007/s00228-026-04246-w"
DOI: "https://doi.org/10.1007/s00228-026-04246-w"
tags: [resistant-hypertension, hypertension, aldosterone-synthase-inhibitor, bayesian-network-meta-analysis, spironolactone, baxdrostat, aprocitentan]
rating: low
tier: supplementary
raw_path: raw/Comparative-Efficacy-Pharmacological-EurJ-2026.md
---

# Comparative Efficacy of Pharmacological Add-On Agents in Resistant Hypertension Including Aldosterone Synthase Inhibitors: A Bayesian Network Meta-Analysis

## Authors, Journal, Affiliations, Type, DOI
- **Authors:** Bharath Kumar, Bavatharini Bharghavi, Madhumitha S, Sahana S, Bikash Ranjan Meher.
- **Affiliations:** Department of Pharmacology, All India Institute of Medical Sciences (AIIMS), Bhubaneswar, India (Kumar, Madhumitha S, Sahana S, Meher); Department of Pediatrics, AIIMS, Raipur, India (Bharghavi).
- **Journal:** *European Journal of Clinical Pharmacology*. Epub 2026 Dec 15; PDF assigned issue `(2027) 83:2` (pages 1-16; received July 5, 2026; accepted December 8, 2026; PMID 43190795).
- **Type:** Systematic review and Bayesian random-effects contrast-based network meta-analysis (PROSPERO CRD420261428387; PRISMA-P and PRISMA-NMA compliant).
- **DOI:** https://doi.org/10.1007/s00228-026-04246-w
- **Funding and disclosures:** Not specified in the extracted source text (full declarations omitted after authors' contributions).

## Overview
This Bayesian random-effects network meta-analysis compares established and emerging pharmacological add-on therapies for adults with resistant hypertension across 15 randomized controlled trials (reported as approximately 3,900 participants in the Abstract and 3,867 in Results; follow-up 4-32 weeks). Unlike earlier syntheses that predated aldosterone synthase inhibitors (ASIs) and dual endothelin receptor antagonists, this review incorporates baxdrostat and aprocitentan alongside spironolactone, eplerenone, darusentan, clonidine, guanfacine, and propranolol, while excluding lorundrostat because its pivotal phase 3 trial enrolled a mixed uncontrolled and resistant hypertension population. Spironolactone was the only agent to significantly lower office systolic BP versus placebo (MD -14.2 mmHg, 95% CrI -23.6 to -5.2) and was also significant for office diastolic BP and 24-hour ambulatory SBP; baxdrostat 2 mg significantly lowered office DBP (-5.1 mmHg) and 24-hour ambulatory SBP (-14.0 mmHg) and ranked first by SUCRA (0.868) for 24-hour SBP, whereas aprocitentan showed modest, non-significant reductions across all outcomes. Because all networks were star-shaped without closed loops, GRADE certainty was low to moderate, nearly half of included trials had high risk of bias or missing-data/reporting concerns, and safety outcomes were not pooled quantitatively, this study is rated **low** (`tier: supplementary`).

## Keywords
Resistant hypertension; Network meta-analysis; Spironolactone; Aldosterone synthase inhibitor; Aprocitentan; Bayesian statistics

## Key Takeaways

### Methods and Evidence Base
- **Search and eligibility:** MEDLINE (PubMed), Embase, Cochrane CENTRAL, ClinicalTrials.gov, and WHO ICTRP searched from inception to September 2026. Included adult RCTs meeting either the 2025 AHA resistant hypertension definition (BP >=130/80 mmHg on >=3 complementary drugs including a diuretic, or controlled on >=4) or the 2023 ESH definition (office BP >=140/90 mmHg confirmed out-of-office). Renal denervation, lifestyle-only, secondary hypertension, and non-RCT studies were excluded.
- **Study selection:** 1,717 records identified (PubMed 255, Embase 1,232, CENTRAL 190, registries 40); 458 duplicates removed; 1,259 screened; 113 full texts assessed; 98 excluded (1 inadequate data, 18 not RCT, 59 wrong population/intervention, 20 abstract-only); **15 RCTs** included (~3,867 participants; follow-up 4-32 weeks; mean age ~49-74 years; BMI 28-34 kg/m²; baseline office SBP 144-181 mmHg).
- **Modeling:** Contrast-based Bayesian random-effects consistency model using `gemtc` in R 4.6.0 with JAGS (4 chains, 20,000 burn-in, 100,000 sampling iterations, thin 10; weakly informative priors, half-normal heterogeneity prior). Convergence was satisfactory (PSRF approaching 1.00); deviance-based I² ranged from 0% to 3%. All networks were star-shaped, anchored on placebo, with **no closed loops** (node-splitting inconsistency testing not possible).
- **Risk of bias (RoB 2.0):** 4 trials (27%) low risk, 7 (47%) some concerns, 4 (27%) high risk. Concerns were most frequent for missing outcome data (47%) and selection of reported result (40%; high risk in 13%).
- **GRADE certainty:** Ranged from **low to moderate** across all eight outcomes, downgraded primarily for imprecision, inconsistency, and risk of bias.

### Primary and Key Secondary Outcomes (vs Placebo)

| Outcome (Network Size) | Statistically Significant Agents vs Placebo (MD, 95% CrI) | Notable Non-Significant Agents & Top SUCRA |
|---|---|---|
| **Office SBP** (15 trials, 13 nodes, 20 contrasts) | **Spironolactone:** -14.2 (-23.6 to -5.2) | Clonidine -16.3 (-37.0 to 4.1); propranolol -11.6 (-31.3 to 8.3); baxdrostat 2 mg -10.3 (-20.7 to 0.1); eplerenone -9.9 (-28.8 to 9.3); baxdrostat 1 mg -8.4 (-21.1 to 4.6); darusentan -6.9 (-17.5 to 3.6); aprocitentan 12.5 mg -3.8 (-21.6 to 14.0), 25 mg -3.7 (-21.4 to 14.4); baxdrostat 0.5 mg -3.0 (-21.2 to 15.5). SUCRA: spironolactone 0.798, clonidine 0.797, propranolol 0.664, baxdrostat 2 mg 0.653, eplerenone 0.612, placebo 0.224. |
| **Office DBP** (13 trials, 10 nodes) | **Darusentan:** -6.1 (-10.4 to -1.8); **Baxdrostat 2 mg:** -5.1 (-9.3 to -0.9); **Spironolactone:** -5.1 (-8.0 to -2.1) | SUCRA: darusentan 0.741, clonidine 0.697, propranolol 0.643, spironolactone 0.625, baxdrostat 2 mg 0.620, alt. drug regimen 0.089. |
| **24-hour ABPM SBP** (9 trials, 10 nodes) | **Eplerenone:** -14.8 (-27.0 to -2.5); **Baxdrostat 2 mg:** -14.0 (-24.3 to -4.0); **Spironolactone:** -9.4 (-16.7 to -2.0); **Darusentan:** -7.8 (-15.2 to -0.8) | SUCRA: baxdrostat 2 mg 0.868, eplerenone 0.859, spironolactone 0.674, darusentan 0.573, placebo 0.073. Note: eplerenone estimate rests largely on a single small trial (n=33). |
| **24-hour ABPM DBP** (8 trials, 9 nodes) | None significant vs placebo | Top SUCRA: eplerenone 0.771 (all CrIs crossed null). |
| **Daytime ABPM SBP / DBP** (7 trials, 8 nodes / 5 trials, 5 nodes) | None significant vs placebo | Largest numerical daytime SBP drops: baxdrostat 2 mg -14.1 (-29.0 to 0.9), eplerenone -14.0 (-30.2 to 2.1). |
| **Night-time ABPM SBP / DBP** (7 trials, 8 nodes / 5 trials, 5 nodes) | None significant vs placebo | All CrIs crossed null. |

### Meta-Regression, Publication Bias, and Context
- **Meta-regression:** Exploratory study-level meta-regression for office SBP and 24-hour ABPM SBP (age, proportion male, BMI, baseline office SBP/DBP, treatment duration; plus diabetes prevalence for office SBP only) showed no significant effect modification (all 95% CrIs crossed zero). Diabetes prevalence (for 24-hour SBP) and CVD prevalence had insufficient reporting.
- **Publication bias:** Egger test showed no significant asymmetry for office SBP (intercept -1.190, SE 1.131, t=-1.051, df=18, P=0.31) or office DBP (intercept -0.056, SE 0.569, t=-0.099, df=12, P=0.92). Other outcomes had <10 trials and were not formally tested.
- **Comparison with prior NMAs:** Results align directionally with the earlier frequentist NMA by Tian et al. (24 trials, n=3,458; search to March 2022) for spironolactone office SBP (-13.30 mmHg) and 24-hour SBP (-8.46 mmHg) and complement the broader 30-trial [[sources/Resistant-HT-JAHA-2026|Zhao et al. JAHA 2026 NMA]]. Unlike the JAHA NMA (which included lorundrostat, amiloride, and bisoprolol across 30 trials and reported high CINeMA certainty for key spironolactone and baxdrostat contrasts), this strictly restricted network yielded much wider credible intervals and lower certainty.

## Limitations of the Document
- **Star-shaped networks with zero closed loops:** Indirect comparisons dominate the network, formal local inconsistency testing (node-splitting) was impossible, and the transitivity assumption could not be empirically verified.
- **Substantial clinical heterogeneity despite narrow inclusion criteria:** Trials spanned multiple eras using either 2025 AHA (>=130/80 mmHg) or 2023 ESH (>=140/90 mmHg) definitions, varied in background regimen optimization, baseline BP (144-181 mmHg), and follow-up duration (4-32 weeks; e.g., 4-week double-blind period in PRECISION for aprocitentan).
- **Small networks, wide credible intervals, and sparse single-trial nodes:** Eplerenone's strong 24-hour SBP estimate (-14.8 mmHg) was driven largely by one trial of n=33; clonidine achieved a top-two SUCRA for office SBP (0.797) despite a CrI crossing zero (-37.0 to 4.1).
- **Lorundrostat excluded:** The pivotal phase 3 trial enrolled a mixed uncontrolled and resistant hypertension cohort without separately extractable RH subgroup data.
- **Low-to-moderate GRADE certainty and trial risk of bias:** Only 27% of trials (4/15) were low risk of bias; 27% (4/15) were high risk, and 47% (7/15) had some concerns. Some SEs had to be derived from summary statistics.
- **No quantitative safety synthesis or clinical outcomes:** Inconsistent reporting prevented NMA of hyperkalemia, discontinuation, or adverse events (summarized descriptively only). All endpoints are surrogate BP measurements; no MI, stroke, HF, renal, or mortality outcomes were evaluated.
- **Minor internal/editorial discrepancies in source PDF:** Participant count is reported as "approximately 3,900" in the Abstract versus "approximately 3,867" in Results; PDF running headers state `(2027) 83:2` while the PubMed citation date is December 15, 2026; one Discussion paragraph omits spironolactone when listing significant 24-hour ABPM SBP agents despite Abstract, Results, and Conclusions including it; and the Figure 5 caption misprints "office systolic" for office diastolic BP.

## Key Concepts Mentioned
- [[concepts/Aldosterone-Synthase-Inhibitors]] (baxdrostat positioning vs MRAs and lorundrostat exclusion)
- [[entities/Hypertension|Hypertension Management]] (fourth-line resistant hypertension sequencing and guideline definitions)
- [[concepts/Renal-Denervation]] (excluded comparator pathway reserved after medical optimization)
- Bayesian network meta-analysis and SUCRA ranking probabilities
- Office versus 24-hour ambulatory blood pressure monitoring
- Transitivity, star-shaped network geometry, and GRADE certainty

## Key Entities Mentioned
- [[entities/Hypertension]] (resistant hypertension phenotype and 2025 AHA / 2023 ESH definitions)
- [[sources/Resistant-HT-JAHA-2026]] (concurrent 30-trial frequentist NMA in *JAHA*)
- [[sources/baxdrostat-baxhtn-nejm-2025]] (phase 3 baxdrostat evidence context)
- [[sources/lorundrostat-advancehtn-nejm-2025]] (lorundrostat mixed-population context)
- [[sources/HT-AHA-2025]] (2025 AHA resistant hypertension definition and fourth-line guidance)
- Spironolactone, eplerenone, baxdrostat, lorundrostat, aprocitentan, darusentan, clonidine, guanfacine, propranolol
- PATHWAY-2, ASPIRANT, BrigHTN, PRECISION trials
- Tian et al. (2022) and Elbahloul et al. prior NMAs
- PROSPERO CRD420261428387; R `gemtc` / JAGS; Cochrane RoB 2.0

## Wiki Pages Updated
- `wiki/sources/Comparative-Efficacy-Pharmacological-EurJ-2026.md`
- `wiki/concepts/Aldosterone-Synthase-Inhibitors.md`
- `wiki/concepts/Hypertension-Management.md`
