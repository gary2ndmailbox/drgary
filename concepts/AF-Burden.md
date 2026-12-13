---
dg-publish: true
title: "Atrial Fibrillation Burden"
tags: [atrial-fibrillation, stroke-prevention, subclinical-atrial-fibrillation, risk-stratification, cardiac-monitoring]
last_updated: 2026-10-16
aliases: ["Atrial Fibrillation Burden"]
summary: "Atrial fibrillation (AF) burden is the amount of AF an individual has — a quantitative treatment of AF that replaces the binary question of whether AF is present with how much of it there is."
---

# Atrial Fibrillation Burden

## Definition
Atrial fibrillation (AF) burden is **the amount of AF an individual has** — a quantitative treatment of AF that replaces the binary question of whether AF is present with how much of it there is. The ideal operational definition is **the proportion of time spent in AF during a monitoring period, expressed as a percentage**, because it is the only one that scales naturally with the arrhythmia's actual exposure. That definition requires **continuous ambulatory monitoring**, which is why the literature built on it is sparse; in practice AF burden is almost always proxied by either **AF pattern** (paroxysmal, persistent, long-standing persistent, permanent) or **device-detected AF duration** from cardiac implantable electronic devices (CIEDs). The concept was formalised in the 2018 AHA scientific statement that argues AF should be treated as quantitative rather than categorical ([[sources/afburden-aha-2018]], rating: high).

Distinguish burden from two neighbours: [[concepts/Subclinical-AF]] describes AF that is *asymptomatic and device-detected*, whereas burden applies to **all** AF and can be high in symptomatic, ECG-documented disease; and [[concepts/AF-Staging]] classifies AF by progression stage rather than by measured exposure.

## Key Concepts

### Why the Binary Framing Persisted
- Clinical guidelines recommend assessing stroke risk from the **individual patient risk profile** (e.g. the CHA₂DS₂-VASc/[[concepts/CHA2DS2-VA]] variables), explicitly **not** from AF pattern, type or burden
- The stated reason is that the anticoagulation decision is itself binary — an oral anticoagulant is either prescribed or not — and risk attributable to patient characteristics was thought to overwhelm risk attributable to AF pattern. On its own, a pattern is unlikely to spare a high-risk patient from treatment or justify treating a low-risk one ([[sources/afburden-aha-2018]], rating: high)
- The 2018 statement's position is that this is a limitation of the decision, not of the biology — and that quantifying AF could eventually sharpen the threshold

### AF Pattern as a Burden Proxy — What the Evidence Shows
The strongest and most consistent finding in the field is that **persistent AF carries more stroke risk than paroxysmal AF**, and it replicates across trial designs:
- **Anticoagulated patients (DOAC era):** ARISTOTLE adjusted HR **0.70 (95% CI 0.51–0.93)**, ROCKET-AF **0.79 (0.63–1.0)**, ENGAGE-AF **0.79** — all favouring paroxysmal AF after adjustment ([[sources/afburden-aha-2018]], rating: high)
- **Anticoagulated patients (older era):** SPORTIF III/V annual stroke/systemic embolism **1.73% persistent vs 0.93% paroxysmal** (adjusted HR 1.87, 1.04–3.36); AMADEUS nonparoxysmal HR **1.68 (1.08–2.55)**
- **Aspirin-treated patients** (ACTIVE-A, AVERROES): annual ischaemic stroke **2.1% paroxysmal, 3.0% persistent, 4.2% permanent**; permanent vs paroxysmal adjusted HR **1.83**, persistent vs paroxysmal **1.44**
- **Pooled:** a meta-analysis of 12 studies (**nearly 100,000 patients**) found a multivariable adjusted HR of **1.38 (1.19–1.61)** for nonparoxysmal vs paroxysmal AF
- **But the effect disappears at the high end of risk.** SPORTIF III/V found similar stroke rates among patients with ≥2 risk factors, "which suggests that at the higher end of the risk spectrum, the paroxysmal AF pattern is not associated with significantly lower stroke risk"
- **Two older antiplatelet studies found no difference at all** (SPAF: 3.2% intermittent vs 3.3% sustained; ACTIVE-W: adjusted RR 0.94, 0.63–1.40), though both were small and ACTIVE-W had unbalanced warfarin use favouring the persistent arm
- **Registry data are contradictory and treatment-confounded**, running in both directions (Loire Valley, EORP-AF, J-RHYTHM and the Euro Heart Survey finding no independent pattern effect; Fushimi AF Registry and a secondary-prevention study finding one)

### Quantified Burden and Stroke — the Dose–Response That Isn't There
This is the central difficulty, and it is not a small caveat — it is what the largest dataset in the field shows:
- **SOS AF project** — pooled individual patient data, 5 prospective studies, **10,016 patients** without permanent AF. Annual stroke risk by AF burden category:

| AF burden | 0–<5 min | ≥5 min–<1 h | ≥1–<6 h | ≥6–<12 h | ≥12–<23 h | ≥23 h |
|---|---|---|---|---|---|---|
| Annual stroke risk | **0.24%** | **0.08%** | 0.34% | 0.26% | 0.30% | **0.23%** |

  **There is no monotonic gradient across a >250-fold range of burden, and the lowest burden category carries nearly the highest risk** ([[sources/afburden-aha-2018]], rating: high)
- **Turakhia case-crossover analysis** (9,850 CIED patients, Veterans Administration, 2002–2012): AF burden ≥5.5 h on a given day raised short-term stroke risk **4- to 5-fold**, highest in the **5–10 days after** the episode and **no longer elevated by 30 days**. When the cutoff was swept from 30 minutes to 6 hours, **no risk threshold was identified**
- **Most strokes are temporally dissociated from AF episodes** — so a transient per-episode risk increase exists, but the overall attributable risk is low

### Every Threshold in the Literature Is Arbitrary
- **TRENDS** (2,846 patients): risk doubled above **5.5 hours on any single day in a 30-day window** — but 5.5 h was the **median burden**, chosen as a cutoff, not an empirically derived risk point
- **ASSERT**: 6-minute and 24-hour cutoffs came from **manufacturer categories**; only episodes **>24 h** increased stroke risk on follow-up (adjusted HR **3.24, 1.51–6.95**), while 6 min–6 h (HR 0.75) and 6–24 h (HR 1.32) were **not significantly different from no subclinical AT**
- **MOST** (316 patients): a **5-minute** cutoff chosen to avoid oversensing false positives → death or nonfatal stroke HR **2.79 (1.51–5.15)**; shorter and longer episodes never evaluated
- The 2018 statement states the consequence bluntly: **"In virtually all studies, cutoffs for AF burden were arbitrarily prespecified rather than empirically derived"**

### Non-Stroke Outcomes
- **Heart failure and mortality:** compared with paroxysmal AF, **nonparoxysmal AF is associated with higher prevalence and incidence of heart failure and higher mortality**; the data are **less clear for device-detected AHRE** ([[sources/afburden-aha-2018]], rating: high)
- **Cognition:** one small cross-sectional study associated persistent AF with lower cognitive function, but **data on burden and cognition are scarce** — an explicit gap
- **Quality of life — counter-intuitive and clinically important:** **"higher AF burden is not necessarily related to lower quality of life; new-onset AF is associated with worse quality of life than reported in patients with permanent AF."** Interventions aimed at reducing AF burden have **not** translated into improved quality of life

### What Reduces AF Burden
- **A structured and comprehensive risk-factor management programme** targeting atherosclerotic risk factors, weight loss, and maintenance of a healthy weight **is effective in reducing AF burden** — the statement's one clear interventional conclusion, and consistent with weight management as a pillar of AF care in [[concepts/AF-CARE]] ([[sources/afburden-aha-2018]], rating: high)

## Contradictions / Open Questions
- **The dose–response relationship the concept implies is not present in the best available data.** If AF burden were the quantitative driver of stroke, SOS AF's 10,016-patient pooled analysis should show a gradient — and it does not (0.24%, 0.08%, 0.34%, 0.26%, 0.30%, 0.23%), with the **lowest** burden category nearly the **highest** risk. The concept is far better supported for **pattern** (paroxysmal vs persistent) than for **quantified burden**, which is the version the 2018 statement's title advances. This tension is unresolved and is the strongest argument that AF may be a **marker** of an underlying atrial substrate rather than the direct embolic cause ([[sources/afburden-aha-2018]], rating: high)
- **No validated threshold exists for anticoagulation.** The statement identifies "determination of the threshold of AF burden that results in an increased risk of stroke that warrants anticoagulation" as a principal knowledge gap, and the Turakhia sweep found no threshold at any cutoff between 30 minutes and 6 hours. Every threshold subsequently quoted in the device-detected AF literature is a convention inherited from an arbitrary choice ([[sources/afburden-aha-2018]], rating: high)
- **Most strokes are not proximate to AF, which burdens any burden-based mechanism.** In CIED patients the majority of ischaemic strokes are temporally discordant from AF episodes; the elevated risk window closes by 30 days after an episode. A therapy justified by reducing burden therefore rests on an exposure that only occasionally coincides with the outcome ([[sources/afburden-aha-2018]], rating: high)
- **Reducing burden does not improve quality of life.** Higher burden is not reliably associated with worse quality of life, new-onset AF is worse than permanent AF, and burden-reducing interventions have not translated into better quality of life — which undercuts burden reduction as an endpoint in its own right ([[sources/afburden-aha-2018]], rating: high)
- **Device-detected AF is an imperfect surrogate, so measured burden is partly measurement artefact.** 17.3% of ASSERT's AHREs at >190 bpm lasting >6 minutes were false positives; implantable monitors relying on R-R irregularity have lower sensitivity and specificity than atrial-lead CIEDs; and several key studies may have included atrial flutter, whose stroke risk may differ. Burden figures from device studies therefore carry an unspecified false-positive component ([[sources/afburden-aha-2018]], rating: high)
- **The statement predates the trials that tested it.** ARTESIA (apixaban vs aspirin in SCAF 6 min–24 h; stroke HR 0.63) and NOAH-AFNET 6 (edoxaban vs placebo; HR 0.81, not significant, with safety harm) directly randomised device-detected AF and are the evidence the 2018 statement called for. Their **discordance** — and the observation that NOAH's baseline stroke rate was lower still — is analysed on [[concepts/Subclinical-AF]]; what matters here is that they tested the *threshold* question without resolving the *burden* concept ([[sources/afburden-aha-2018]], rating: high; [[sources/apixaban-scaf-artesia-nejm-2024]], rating: very high; [[sources/edoxaban-ahre-noahafnet6-nejm-2023]], rating: very high)
- **Continuous monitoring may create the problem rather than solve it.** The statement's closing note — that monitoring technologies "will likely change the landscape of long-term AF monitoring and could allow better definition of the significance of changes in AF burden over time" — cuts both ways: more monitoring detects more brief, low-burden AF of uncertain significance, in populations where the absolute stroke rate is low and the anticoagulation trade-off least favourable ([[sources/afburden-aha-2018]], rating: high)

## Connections
- Related to [[concepts/Subclinical-AF]] — device-detected AF is where burden is measured continuously; the TRENDS, ASSERT, MOST and SOS AF material is shared between the two pages
- Related to [[concepts/AF-Staging]] — an alternative quantitative-ish framing, by progression stage rather than measured exposure
- Related to [[concepts/CHA2DS2-VA]] — the risk score guidelines use *instead of* burden when deciding on anticoagulation
- Related to [[concepts/AF-CARE]] — the "Avoid stroke" pillar, whose threshold this concept problematises; risk-factor modification appears in both
- Related to [[entities/Atrial-Fibrillation]] — carries the AF pattern (paroxysmal/persistent/permanent) definitions used as burden proxies
- Related to [[concepts/Poststroke-AF-Monitoring]] — detection yield after stroke, where monitoring strategy and burden measurement meet
- Related to [[concepts/Atrial-Cardiomyopathy]] — the competing explanation in which atrial structural disease, not AF episodes, drives stroke risk

## Sources
- [[sources/afburden-aha-2018]]
