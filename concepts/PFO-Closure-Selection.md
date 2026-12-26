---
dg-publish: true
title: "PFO Closure Selection"
tags: [patent-foramen-ovale, pfo-closure, rope-score, pascal-classification, cryptogenic-stroke, heterogeneity-of-treatment-effect]
last_updated: 2026-12-26
aliases: ["RoPE Score", "PASCAL Classification"]
summary: "Selecting patients for PFO closure after ischemic stroke uses RoPE and PASCAL to identify the ~15% unlikely-to-benefit stratum while balancing AF and VTE risks."
---

# PFO Closure Selection

## Introduction

Selecting patients for [[concepts/Patent-Foramen-Ovale|PFO]] closure after ischemic stroke is a Bayesian causal-inference decision rather than an anatomical reflex. The Risk of Paradoxical Embolism (RoPE) score estimates causal probability from clinical traits, while PASCAL adds shunt size and atrial septal aneurysm to separate non-benefiters from candidates. Six landmark randomized trials underpin modern practice.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Ages 18–60 With PFO Stroke | Recommend closure + antiplatelet therapy over antiplatelet alone | • **SCAI 2022:** strong for, **anatomy-independent**<br>• **ESO 2024:** strong for selected patients; weak *against* in PASCAL "unlikely" | SCAI 2022: Strong (moderate); ESO 2024: Strong (high) |
| Age ≥60 or <18 Years | Individualize outside trial boundaries | • SCAI ≥60 conditional *for* (very low); <18 out of scope<br>• ESO: no evidence-based rec; consensus 13–17 by anatomy | SCAI 2022: Conditional (very low); ESO 2024: Consensus |
| Closure vs Anticoagulation | Prefer closure + APT over long-term anticoagulation | No trial compares closure vs DOACs (CLOSE was 92.8% warfarin) | SCAI 2022 / ESO 2024: Conditional/weak (low) |
| Timing & Post-Closure APT | • Close promptly after confirming indication<br>• DAPT 1–6 mo then SAPT ≥5 y | • ESO consensus: close ≤6 mo (9/9) and post-op regimen (9/9)<br>• SCAI gives no timing rule or regimen beyond 1 mo | ESO 2024: Consensus only |

## Detailed Discussion

### Pooled Effect, RoPE & PASCAL Decision Framework

In SCOPE (n=3,740, 121 events, median 57 mo), closure lowered annual stroke from **1.09% to 0.47%** (adjusted HR **0.41**, 0.28–0.60; 2y ARR 1.72%; NNT ~47), cutting *PFO-associated* recurrence by 76% (HR 0.24, 0.14–0.43; ARR 2.21%) ([[sources/pfo-jama-2021|SCOPE JAMA 2021]], rating: very high).

**RoPE Score (0–10; derived from n=3,023):** No hypertension (+1), no diabetes (+1), no prior stroke/TIA (+1), non-smoker (+1), cortical infarct (+1), and age 18–29 (+5), 30–39 (+4), 40–49 (+3), 50–59 (+2), 60–69 (+1), ≥70 (0) ([[sources/pfo-jama-2025|Kent & Wang JAMA 2025]], rating: high). PFO prevalence rises from 23% (RoPE <3; AF ≈0%) to 77% (RoPE 9–10; AF ≈90%). Although RoPE modifies relative effect (HR 0.61 vs 0.21, interaction P=0.02), **every stratum benefits** (ARR 1.1% vs 2.1%; NNT 91 vs 49).

| PASCAL Category | High RoPE (≥7) | High-Risk Anatomy (>20 Bubbles / ASA ≥10 mm) | HR (95% CI) | 2-Year ARR / NNT | Post-45d AF Excess |
| --- | --- | --- | --- | --- | --- |
| Unlikely (~15%) | No | No | 1.14 (0.53–2.46) | −0.7% (4.1% vs 3.4%) | +4.41% (1.02–7.80) |
| Possible | Either | Either | 0.38 (0.22–0.65) | 2.1% / NNT 47 | +1.53% |
| Probable | Yes | Yes | 0.10 (0.03–0.35) | 2.1% / NNT 47 | +0.65% (−0.41 to 1.71) |

Large shunt **and** ASA together (disregarding RoPE) yield 5.9% vs 0.4% 2-year recurrence (**ARR 5.5%**, 7.1% at 5 y, **NNT 14**) ([[sources/pfo-jama-2021|SCOPE JAMA 2021]], rating: very high).

### Six Landmark Randomized Trials

| Trial | n / Ages | Design & Comparator | Headline Result |
| --- | --- | --- | --- |
| CLOSURE I (2012) | 909 / 18–60 | STARFlex vs APT or OAC | Negative (device withdrawn) |
| PC Trial (2013) | 414 / <60 | Amplatzer vs APT or OAC | Negative |
| RESPECT (2013/2017) | 980 / 18–60 | Amplatzer vs APT or OAC | Neutral 2.1 y; positive 5.9 y (3.6% vs 5.8%, HR 0.55, P=0.046) |
| CLOSE (2017) | 663 / 16–60 | Large shunt/ASA; APT or OAC | Positive (HR 0.03 vs APT) |
| Gore REDUCE (2017) | 664 / 18–59 | **APT only** | Positive (HR 0.23) |
| [[sources/pfo-jacc-2018\|DEFENSE-PFO]] (2018) | 120 / 18–80 | High-risk anatomy; APT or OAC | Positive (0 vs 6 events, NNT 10) |

Restricting to antiplatelet-only comparators (REDUCE, CLOSE) gives HR **0.18 (0.05–0.63)** ([[sources/pfo-eso-2024|ESO PFO 2024]], rating: very high).

### Harms & Post-Closure Residual Risk

| Adverse Outcome (As-Treated, n=1,762 vs 1,956) | Device vs Medical | RR (95% CI) |
| --- | --- | --- |
| All Atrial Fibrillation | 5.0% vs 1.1% | **4.54 (2.78–7.39)** (46% ≤45 d) |
| AF Beyond Day 45 | 2.4% vs 0.8% | **2.60 (1.44–4.70)** |
| Venous Thromboembolism | 1.4% vs 0.5% | **2.59 (1.26–5.36)** (no mechanism given) |
| Serious Adverse Events / Major Bleeding | 28.7% vs 26.4% / 1.4% vs 1.7% | 1.07 (NS) / 0.80 (NS) |

Claims registries report 3.0% vascular surgery, 0.5% tamponade/perforation, and 0.3% mortality ([[sources/pfo-jama-2025|Kent & Wang JAMA 2025]], rating: high). At 4 years post-closure, stroke remains **6.3× population risk** (2.5% vs 0.4%), driven by vascular risk factors rather than the PFO.

## Other Subtopics & Evidences

- **Unexplained VTE & device effects:** Elevated VTE (RR 2.59, P=0.007) lacks mechanistic explanation; left-disc diameter 25 mm independently increased AF risk (aOR 2.67) without head-to-head device RCTs ([[sources/pfo-eso-2024|ESO PFO 2024]], rating: very high).
- **Harmonization & derivation caveats:** Large-shunt definitions varied across trials (>20, >25, >30 bubbles), and PASCAL was derived/tested inside the same SCOPE dataset without external validation ([[sources/pfo-jama-2021|SCOPE JAMA 2021]], rating: very high).

## Knowledge Gaps

- **Disabling stroke endpoint:** Disability-worsening stroke was non-significant in SCOPE (HR 0.59, 0.37–1.22, P=0.14).
- **High RoPE vs low absolute risk:** RoPE 9–10 implies ~90% causality yet only 2% 2-year recurrence; "possible" and "probable" share identical 2.1% ARR (NNT 47).
- **Extended PASCAL & DOAC gap:** Rare DVT/PE/straddling-thrombus exceptions were absent from SCOPE data, and no RCT tests closure against contemporary DOAC therapy.

## Related Topics & Sources

### Related Topics

- Parent & Siblings: [[concepts/Patent-Foramen-Ovale]], [[concepts/PFO-Detection-and-Anatomy]], [[concepts/PFO-Non-Stroke-Indications]]
- Stroke & Rhythm: [[entities/Ischemic-Stroke]], [[entities/Atrial-Fibrillation]], [[concepts/Poststroke-AF-Monitoring]], [[concepts/Atrial-Septal-Defect]]

### Sources

- [[sources/pfo-jama-2021]]
- [[sources/pfo-eso-2024]]
- [[sources/pfo-jscai-2022]]
- [[sources/pfo-jama-2025]]
- [[sources/pfo-jacc-2018]]
