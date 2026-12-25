---
dg-publish: true
title: "Cardiac Output Measurement"
tags: [cardiac-output, hemodynamic-monitoring, thermodilution, pulmonary-artery-catheter, fick-principle, pulse-contour-analysis, critical-care]
last_updated: 2026-12-13
aliases: ["CO Measurement", "Thermodilution", "Fick Cardiac Output"]
summary: "Six families of cardiac output measurement, Critchley-Critchley statistical criteria, Fick methods (direct O2 and NICO CO2 rebreathing), invasive indicator dilution (PAC bolus/continuous thermodilution, PiCCO, COstatus, LiDCO), and setting-based selection."
---

# Cardiac Output Measurement

**Contents.** [Definition](#definition) · [Statistical Evaluation and Precision Standards](#statistical-evaluation-and-precision-standards) · [Fick Principle](#fick-principle) · [Indicator Dilution Methods](#indicator-dilution-methods) · [Pulse Contour, Echo-Doppler, and Noninvasive Methods Overview](#pulse-contour-echo-doppler-and-noninvasive-methods-overview) · [Choosing by Setting](#choosing-by-setting) · [Contradictions / Open Questions](#contradictions--open-questions) · [Connections](#connections) · [Sources](#sources)

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/Cardiac-Output-Noninvasive-Methods]] | Pulse contour analysis (PiCCO, PRAM, LiDCO, Vigileo/FloTrac, Modelflow), Geerts comparative table, echo-Doppler (TOD/ODM, CCE, USCOM), bioimpedance/bioreactance, and esCCO |
| [[concepts/RHC-Technique-and-Measurement]] | Pulmonary artery catheter insertion, PAWP/CO technique, and tricuspid regurgitation pitfalls |
| [[concepts/RHC-Haemodynamic-Interpretation]] | Pressure, saturation, and vascular resistance interpretation alongside thermodilution |
| [[concepts/Right-Heart-Catheterization]] | Procedure indications, safety, and mixed-venous sampling |

## Definition

Cardiac output (CO) is the volume of blood ejected per minute, measured across six method families: Fick, indicator dilution, pulse contour analysis, echo-Doppler, thoracic bioimpedance or bioreactance, and pulse wave transit time. No single method is simultaneously accurate, precise, operator-independent, fast-responding, noninvasive, continuous, easy to use, inexpensive, and safe; every technique trades one property against another. ([[sources/co-bjcp-2010]], rating: high)

| Class | Principle | What it measures | Representative methods | Clinical status |
|---|---|---|---|---|
| Fick | Mass balance of O₂ or CO₂ across the lungs | Total CO (direct O₂); effective pulmonary perfusion (CO₂ rebreathing) | Direct Fick; NICO partial CO₂ rebreathing | Direct Fick is the laboratory reference standard; neither is routine |
| Indicator dilution | Stewart-Hamilton curve after a known indicator | Total CO unless a shunt recirculates indicator | PA thermodilution (bolus and continuous); transpulmonary thermodilution (PiCCO); ultrasound dilution (COstatus); lithium dilution (LiDCO) | PA thermodilution is the clinical reference |
| Pulse contour | Arterial pressure waveform + mathematical model | Beat-to-beat CO | PiCCO; PRAM; LiDCO/PulseCO; Vigileo/FloTrac; Modelflow | Calibrated systems acceptable; uncalibrated variable |
| Echo-Doppler | Doppler velocity × valve cross-sectional area | LV or RV output by window | Transesophageal Doppler; transthoracic Doppler; critical care echocardiography; USCOM | Acceptable in trained hands; intermittent |
| Thoracic bioimpedance / bioreactance | Thoracic electrical properties | CO surrogate | Bioimpedance; bioreactance (Cheetah Medical) | Not interchangeable with bolus thermodilution |
| Pulse wave transit time | ECG-to-pulse-oximeter delay | CO surrogate | esCCO | Poor accuracy in unstable patients |

## Key Concepts

### Statistical Evaluation and Precision Standards
- **Critchley-Critchley criterion:** a new CO method is acceptable only if its 2 SD precision does not exceed the reference method. When reference PA thermodilution has 2 SD precision of ±20%, Bland-Altman limits of agreement must be below √(20² + 20²) = **±28%** (tighter than the commonly quoted ±30%). ([[sources/co-bjcp-2010]], rating: high)
- **Bland-Altman over regression:** linear regression and correlation coefficients are range-dependent; method comparison requires Bland-Altman bias ± 2 SD. Reference precision depends heavily on injection protocol:

| Reference condition | 2 SD precision |
|---|---|
| Three injections synchronized to the ventilatory cycle | 10% |
| Three random injections | 20% |
| Single injection | 30% |

### Fick Principle

| Method | Invasiveness | Accuracy | Precision | Continuous | Key limitation |
|---|---|---|---|---|---|
| Direct Fick for O₂ | High (PAC + spirometry/calorimetry) | Highest (laboratory reference) | Moderate | No | Labor-intensive; FiO₂ >60% degrades accuracy; needs stability |
| Partial CO₂ rebreathing (NICO) | Low (rebreathing loop) | Low | Low | No | Measures effective lung perfusion, not total CO; requires mechanical ventilation |

- **Direct Fick for O₂:** `CO = VO₂ / (CaO₂ − CvO₂)` (VO₂ from spirometry with CO₂ absorber or indirect calorimetry; CvO₂ from PAC mixed venous blood). Laboratory gold standard, but compounded multi-variable error, FiO₂ >60% inaccuracy, stability requirement, and labor preclude routine ICU monitoring. ([[sources/co-bjcp-2010]])
- **Partial CO₂ rebreathing (NICO):** `CO = ΔVCO₂ / (S × ΔEtCO₂)`. In full content-difference derivation, pairing non-rebreathing and added-dead-space partial rebreathing states eliminates pulmonary-arterial CO₂ content (`Cpaco₂`) under the assumption it remains constant during brief rebreathing (CO₂ diffuses ~22× faster than O₂): `CO = (V̇CO₂,non − V̇CO₂,rebr) / (Csaco₂,rebr − Csaco₂,non)`, estimating `Csaco₂` from hemoglobin and PaCO₂ and correcting intrapulmonary shunt via Nunn iso-shunt plots ([[sources/co-ccmj-2015]], rating: high). Because it captures only effective lung perfusion, shunts and V/Q mismatch underestimate total CO; against PAC thermodilution, bias is −4.35%, limits ±35%, and 2 SD precision 29% (unacceptable as a replacement for triplicate thermodilution). ([[sources/co-bjcp-2010]])

### Indicator Dilution Methods

| Method | Access | Indicator | Measures | Key limitation |
|---|---|---|---|---|
| Intermittent bolus PAC thermodilution | PAC (RA → PA) | Cold saline | RV output (systemic CO unless shunt) | Tricuspid regurgitation; 9 error sources |
| Continuous PAC thermodilution | PAC with heating filament | Heat | RV output | 9–12 min response delay |
| Transcardiopulmonary thermodilution (PiCCO) | Central vein + femoral artery | Cold saline | Total CO + GEDV + EVLW | Needs arterial line; no PA pressures or mixed SvO₂ |
| Transpulmonary ultrasound dilution (COstatus) | Existing extracorporeal AV loop | Isotonic saline | CO and Qp/Qs | Pediatric/ECMO use; underestimates shunt magnitude |
| Lithium dilution (LiDCO) | Peripheral vein + arterial line | Lithium chloride | CO | Contraindications; needs 3 runs for precision |

- **Stewart-Hamilton basis:** `CO = indicator amount / ∫c(t)dt` (Stewart 1897 `C₀V₀/(C₁×t)`; Hamilton 1928 integral form), assuming complete mixing, zero indicator loss, and steady flow; thermodilution substitutes temperature depression for concentration. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **PAC revival and modern features:** after medical ICU trials showed no mortality benefit, PAC use revived in cardiac ICUs for RV failure, pulmonary arterial hypertension, LV failure, and mixed shock. An RV port displays simultaneous PA and RV waveforms (RVEDP overlapping PAEDP is the earliest sign of RV decompensation); continuous cardiac output monitoring (CCOM) via heating filament displays CO, SV, SvO₂, SVR, and RVEF every 20 seconds without cold-saline volume load. PAC measures right-sided output (invalid for LV CO in shunts/TR), wedging is contraindicated in PAH and severe MR (PA rupture risk; severe MR mimics PA trace), and misinterpretation is the leading cause of complications. ([[sources/co-cocc-2022]], rating: medium)
- **Intermittent bolus PA thermodilution (IB-PATD):** 10 mL iced or room-temperature saline into RA with PA thermistor; Swan-Ganz equation `CO = V_I(T_B − T_I) K₁ K₂ / ∫₀^∞ ΔT_B(t)dt` (K₁ density/specific-heat ratio, K₂ catheter dead space/heat-exchange/rate constant). Three assumptions (finite integral, perfect mixing, accurate ΔT) fail in TR, frequent injections, low flow, and post-CPB thermal drift ([[sources/co-ccmj-2015]]). 2 SD precision is **3.5%** (3 ventilatory-synchronized injections), **10%** (3 random), and **15%** (single); minimum significant change is **13%** (triplicate) vs **22%** (single). Complications: PA rupture, PE, infection. ([[sources/co-bjcp-2010]]; [[sources/co-indicator-anesthanalg-2010]])

| Source of IB-PATD error | Effect | Correction or note |
|---|---|---|
| Pre-injection indicator loss | +1°C warming → ~3% CO overestimate | Discard first measurement in each series |
| Intra-catheter conductive warming | 9–17% loss → ~20% CO overestimate | Catheter-specific computation constant K₂ |
| Post-injection conductive rewarming | Worse in low flow and longer transit (TCPTD) | — |
| Injectate volume error | 9 mL assumed 10 mL → 11% CO overestimate | Exact volume control |
| Recirculation | Left-to-right shunt prolongs curve → CO underestimate | Blind to systemic shunt flow |
| Malpositioning | Tip in collapsed lung branch → CO underestimate | Verify PA position |
| Tricuspid regurgitation | Conflicting direction: overestimate in low flow, underestimate in high flow | Severity-dependent and unresolved |
| Baseline temperature fluctuation | Concurrent IV infusions, respiratory swings | Ensure thermal stability |
| Respiratory cycle variation | SV varies up to 50% across cycle | 3 synchronized injections standard |

- **Continuous PA thermodilution (CPATD):** SVC electric filament heats blood intermittently (Vigilance II pseudorandom 1–4 s pulses; Q2plus 20 s every 40 s) with stochastic cross-correlation. **50% response takes ~9 min and 80% ~12 min** (averaging prior 1–6 min, up to 12 min), making it unsuitable for rapid changes; IB-PATD outperforms CPATD during post-CPB/liver-transplant hypothermia. ([[sources/co-indicator-anesthanalg-2010]]; [[sources/co-bjcp-2010]])
- **Transcardiopulmonary thermodilution (TCPTD — PiCCO):** central venous cold bolus detected at femoral/axillary/brachial arterial thermistor without a PAC (r >0.9, bias <10% vs IB-PATD; slight LV-RV difference from cold-induced sinus slowing). Adds **GEDV** (`ITTV − PTV`, superior preload index to PAWP/CVP) and **EVLW** (`ITTV − GEDV − ITBV`, guiding earlier extubation/shorter ICU stay), paired with pulse-contour CO; cannot measure PA pressures or mixed SvO₂. ([[sources/co-indicator-anesthanalg-2010]])
- **Transpulmonary ultrasound dilution (COstatus):** body-temperature isotonic saline into an extracorporeal AV loop exploits ultrasound velocity difference (saline 1,530 vs blood 1,560–1,585 m/s) for CO and Qp/Qs from curve asymmetry. In 44 children (mean 12 months, ASD/VSD), shunt detection achieved **Sn 95.7%, Sp 97.6%, AUC 0.97**, though Qp/Qs magnitude was underestimated in small/moderate shunts. ([[sources/shunt-nature-sr-2020]], rating: medium)
- **Lithium dilution (LiDCO):** 1–2 mL IV isotonic LiCl (150–300 mmol) read by arterial ion-selective electrode: `CO = (Li dose × 60) / [(1 − PCV) × ∫Δc_Li dt]`. Needs only peripheral venous + arterial access (3 runs for precision; combines with PulseCO in LiDCO-Plus). Contraindicated in active lithium therapy, high-dose neuromuscular blockade (electrode drift), weight <40 kg, and first-trimester pregnancy. ([[sources/co-indicator-anesthanalg-2010]]; [[sources/co-bjcp-2010]])

### Pulse Contour, Echo-Doppler, and Noninvasive Methods Overview
Full detail: [[concepts/Cardiac-Output-Noninvasive-Methods]].

Calibrated pulse-contour systems (**Modelflow calibrated** ±17% limits, **LiDCOplus** ±24%) can replace averaged random triplicate thermodilution, whereas **PiCCOplus** (±32%), uncalibrated **Modelflow** (±31%), and pre-2009 **FloTrac-Vigileo** (±41%) cannot, and none replaces 3 ventilatory-synchronized injections (±10%). **Critical care echocardiography (TTE/TEE)** achieves 25% percentage error against PAC while diagnosing shock etiology, whereas **USCOM** (42.7% error), **thoracic bioimpedance/bioreactance** (poor correlation in NICOM cardiogenic shock), and **esCCO pulse wave transit time** fail clinical interchangeability. ([[sources/co-bjcp-2010]]; [[sources/co-cocc-2022]])

### Choosing by Setting

| Setting | First-line | Reason | Avoid |
|---|---|---|---|
| Cardiac ICU, mixed shock | PAC (IB-PATD or CCOM); CCE | Separates RV vs LV failure; provides PA pressures and SvO₂ | Uncalibrated pulse contour during instability |
| General ICU | CCE/TTE; calibrated pulse contour if arterial line present | Noninvasive, or beat-to-beat with acceptable agreement | Bioimpedance; esCCO; USCOM |
| Pediatric or shunt | COstatus | Estimates Qp/Qs from recirculation | PAC thermodilution (blind to shunt) |
| High-risk surgery | Esophageal Doppler; calibrated pulse contour | Trend monitoring with NICE support | Uncalibrated devices during rapid SVR swings |
| Research or reference | Direct Fick | Laboratory reference standard | Routine clinical monitoring |

## Contradictions / Open Questions
- **Tricuspid regurgitation and thermodilution:** [[sources/co-indicator-anesthanalg-2010]] concludes significant TR invalidates IB-PATD with flow-dependent directional error, whereas [[sources/rhc-hf-ehj-2025]] asserts thermodilution remains accurate even in significant TR; likely reflects severity cohorts and methodology differences.
- **CPATD 9–12 min lag vs 20 s CCOM update:** [[sources/co-indicator-anesthanalg-2010]] (high) documents 9–12 min step response while [[sources/co-cocc-2022]] (medium) cites 20-second CCOM updates without validation data proving lag elimination.
- **PAC validation paradox and survival trials:** three medical-ICU RCTs found no mortality benefit from PACs (no cardiac-ICU-specific RCT exists), yet nearly all newer devices are validated against PACs rather than experimental standards — risking reproduction of PAC error. Direct Fick itself rests on physiological convention rather than large prospective comparison against thermodilution. ([[sources/co-ccmj-2015]], rating: high; [[sources/co-cocc-2022]])
- **Statistical and operational gaps:** optimal asynchronous injection count is unestablished; lithium-derived EVLW remains unconfirmed clinically; CO₂ rebreathing underestimates shunt-affected total CO unpredictably; and much of the historical literature relies on range-dependent correlation coefficients (0.85 thermodilution vs 0.80 Doppler) rather than Bland-Altman limits. ([[sources/co-indicator-anesthanalg-2010]]; [[sources/co-ccmj-2015]])
- Noninvasive and pulse-contour controversies (instability thresholds, Vigileo software revisions) are detailed in [[concepts/Cardiac-Output-Noninvasive-Methods]].

## Connections
- Detailed noninvasive & pulse-contour methods: [[concepts/Cardiac-Output-Noninvasive-Methods]]
- Related to [[concepts/RHC-Technique-and-Measurement]] — PAWP/CO technique and TR contradiction
- Related to [[concepts/RHC-Haemodynamic-Interpretation]] — pressure and saturation interpretation
- Related to [[concepts/Right-Heart-Catheterization]] — PAC access and mixed venous blood
- Related to [[concepts/Cardiogenic-Shock]] — cardiac power output `CPO = (MAP × CO)/451`
- Related to [[concepts/Pulmonary-Artery-Pulsatility-Index]] — PAPi derived from PAC hemodynamics
- Related to [[concepts/Intracardiac-Shunts]] — COstatus Qp/Qs recirculation and thermodilution error
- Related to [[entities/Heart-Failure]] — EVLW and ICU hemodynamic monitoring
- Related to [[concepts/Cardiogenic-Shock|ECPELLA]] — pulse contour unreliable on VA-ECMO circuits

## Sources
- [[sources/co-indicator-anesthanalg-2010]]
- [[sources/shunt-nature-sr-2020]]
- [[sources/co-bjcp-2010]]
- [[sources/co-cocc-2022]]
- [[sources/co-ccmj-2015]]
- [[sources/rhc-hf-ehj-2025]]
