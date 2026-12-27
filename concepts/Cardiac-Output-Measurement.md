---
dg-publish: true
title: "Cardiac Output Measurement"
tags: [cardiac-output, hemodynamic-monitoring, thermodilution, pulmonary-artery-catheter, fick-principle, pulse-contour-analysis, echocardiography, critical-care]
last_updated: 2026-12-27
aliases: ["CO Measurement", "Thermodilution", "Fick Cardiac Output", "Pulse Contour Cardiac Output", "Noninvasive Cardiac Output Monitoring", "Cardiac Output Noninvasive Methods"]
summary: "Comprehensive reference uniting all six cardiac output measurement families: Critchley-Critchley criteria, Fick/NICO, invasive indicator dilution (PAC, PiCCO, COstatus, LiDCO), calibrated/uncalibrated pulse contour (Geerts table), echo-Doppler, bioimpedance, and esCCO."
---

# Cardiac Output Measurement

## Introduction

Cardiac output (**CO**) is measured across six method families — **Fick**, **indicator dilution**, **pulse contour analysis**, **echo-Doppler**, **thoracic bioimpedance/bioreactance**, and **pulse wave transit time** — each trading accuracy, precision, continuity, and invasiveness. **Direct Fick** is the laboratory reference standard and **pulmonary artery (PA) thermodilution** is the clinical reference. This page integrates both invasive and **noninvasive/pulse-contour methods** (merged) with setting-based selection.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Method validation standard | • Apply **Bland-Altman** bias and limits of agreement (NOT correlation/regression)<br>• Require **Critchley-Critchley** limits `≤±28%` vs `±20%` reference TD | • Commonly quoted `±30%` assumes looser reference precision<br>• No method replaces 3 ventilatory-synchronized TD injections (`±10%`) | Methodological consensus (no formal COR/LOE) |
| Invasive PAC / CCOM | • Use PA thermodilution (`3` synchronized injections) in cardiac ICU, RV failure, PAH, and mixed shock<br>• Avoid wedging in PAH or severe MR | ESC/AHA HF & PH guidelines guide selective RHC use; medical ICU RCTs showed no routine mortality benefit | Critical-care / HF consensus (no standalone COR/LOE) |
| Noninvasive & pulse contour | • Prefer trained **critical care echocardiography (CCE)** (`25%` error) or **calibrated** pulse contour (Modelflow, LiDCOplus)<br>• NICE supports **esophageal Doppler (ODM)** in high-risk surgery | Avoid USCOM (`42.7%` error), bioimpedance/bioreactance (NICOM failure), and esCCO in unstable shock | NICE guidance (ODM); ASE/ESICM competencies (CCE) |

## Detailed Discussion

### Six Method Families & Precision Standards

| Family | Principle & Key Methods | Clinical Status |
| --- | --- | --- |
| Fick | Mass balance of `O₂`/`CO₂` (Direct Fick; NICO partial `CO₂` rebreathing) | Direct Fick = lab reference; NICO captures effective lung perfusion only |
| Indicator dilution | Stewart-Hamilton curve (PA bolus/CPATD, PiCCO, COstatus, LiDCO) | PA thermodilution = clinical reference (`3.5%`–`15%` 2 SD) |
| Pulse contour | Arterial waveform + Windkessel model (Modelflow, LiDCO, PiCCO, Vigileo, PRAM) | Calibrated acceptable; uncalibrated degrades in shock |
| Echo-Doppler | Velocity × CSA (TOD/ODM, TTD, CCE, USCOM) | CCE (`25%` error) diagnoses shock etiology too |
| Bioimpedance / bioreactance | Thoracic AC impedance or phase shift (NICOM) | Fails interchangeability with bolus TD |
| Pulse wave transit time | ECG-to-SpO₂ delay (esCCO, Moens-Korteweg) | Poor accuracy during vasomotor swings |

**Reference precision (2 SD):** `3` ventilatory-synchronized TD injections = **`3.5%`** (minimum significant change `13%`; overall method comparison limit `±10%` sync / `±20%` random / `±30%` single) ([[sources/co-bjcp-2010|BJCP 2010]], rating: high; [[sources/co-indicator-anesthanalg-2010|Anesth Analg 2010]], rating: high).

### Fick Principle & Invasive Indicator Dilution

- **Direct Fick (`O₂`):** `CO = VO₂ / (CaO₂ − CvO₂)`. Accurate lab standard, but `FiO₂ >60%`, instability, and compounded errors preclude routine ICU use.
- **Partial `CO₂` rebreathing (NICO):** `CO = ΔVCO₂ / (S × ΔEtCO₂)` (bias `−4.35%`, limits `±35%`, 2 SD `29%`) — misses intrapulmonary shunts and requires mechanical ventilation ([[sources/co-ccmj-2015|CCMJ 2015]], rating: high).
- **Bolus PA thermodilution (IB-PATD):** `10 mL` cold saline; Swan-Ganz Stewart-Hamilton curve. **9 error sources:** pre-injection warming (`+1°C → +3%` CO), intra-catheter loss (`9%–17% → +20%`), post-injection rewarming, volume error (`9` vs `10 mL → +11%`), left-to-right shunt recirculation (underestimates), malposition, tricuspid regurgitation, concurrent IV baseline drift, and respiratory SV swings (up to `50%`).
- **Continuous PA thermodilution (CPATD):** Heating filament pulses; **`50%` response `~9 min`, `80%` `~12 min`** (modern CCOM reports 20 s displayed updates; lag persists during acute changes) ([[sources/co-cocc-2022|COCC 2022]], rating: medium).
- **Transcardiopulmonary TD (PiCCO):** Central vein + femoral artery cold bolus (`r >0.9`, bias `<10%` vs IB-PATD); adds **GEDV** (preload) and **EVLW** (pulmonary water), without PA pressures or `SvO₂`.
- **COstatus (ultrasound dilution):** Extracorporeal AV loop isotonic saline; detects pediatric shunts (**Sn `95.7%`, Sp `97.6%`, AUC `0.97`**; underestimates small/moderate `Qp/Qs`) ([[sources/shunt-nature-sr-2020|Sci Rep 2020]], rating: medium).
- **LiDCO (lithium dilution):** Peripheral vein + arterial line; contraindicated on lithium, high-dose neuromuscular blockade, `<40 kg`, or T1 pregnancy.

### Pulse Contour & Noninvasive Methods (Merged from Noninvasive Methods)

**Geerts 2010 Comparative Meta-Analysis vs PAC Thermodilution** ([[sources/co-bjcp-2010|BJCP 2010]]):

| Method | N | Bias (%) | Limits (`±%`) | Replaces 3-Sync TD? | Replaces 3-Random TD? |
| --- | --- | --- | --- | --- | --- |
| **Modelflow (calibrated)** | `995` | `0.00` | **`17`** | No | **Yes** |
| **LiDCOplus** | `452` | `0.91` | **`24`** | No | **Yes** |
| **Modelflow (uncalibrated)** | `924` | `5.63` | `31` | No | No |
| **PiCCOplus** | `1,802` | `0.73` | `32` | No | No |
| **FloTrac-Vigileo** (pre-2009) | `1,777` | `4.55` | `41` | No | No |
| **CO₂ rebreathing (NICO)** | `601` | `−4.35` | `35` | No | No |

- **Pulse contour nuances:** Recalibrate **LiDCO** q8h and **PiCCO** `≤q1h` or after SVR shifts; **PRAM** had sparse 2010 validation; all degrade in aortic valve disease, arrhythmia, or VA-ECMO circuits.
- **Echo-Doppler:** **TOD/ODM** (esophageal `35–45 cm`, fails if angle `>20°`, `10%–12%` variability) reliable for trending; **CCE** (TTE/TEE) hits **`25%` error** vs PAC while diagnosing shock etiology (good agreement even in pregnancy); **USCOM** pooled error **`42.7%`** (unacceptable).
- **Bioimpedance, bioreactance & esCCO:** Bioimpedance failed meta-analyses (Raaijmakers; Sanders 2020); **NICOM** bioreactance correlated poorly in cardiogenic shock; **esCCO** (Moens-Korteweg `V = k(Eh/ρD)^(1/2)`) fails during vasomotor tone shifts ([[sources/co-ccmj-2015|CCMJ 2015]]; [[sources/co-cocc-2022|COCC 2022]]).

### Choosing by Clinical Setting

| Setting | First-Line Method | Rationale | Avoid |
| --- | --- | --- | --- |
| Cardiac ICU / mixed shock | PAC (IB-PATD or CCOM) + CCE | Separates RV vs LV failure; PA pressures + `SvO₂` | Uncalibrated pulse contour |
| General ICU | CCE/TTE or calibrated pulse contour | Noninvasive diagnosis or beat-to-beat tracking | Bioimpedance, esCCO, USCOM |
| Pediatric / shunt | COstatus | Measures `Qp/Qs` from recirculation | PAC TD (blind to shunts) |
| High-risk surgery | Esophageal Doppler / calibrated pulse contour | NICE-supported trend monitoring | Uncalibrated devices during rapid SVR swings |
| Research reference | Direct Fick | Mass-balance gold standard | Routine bedside ICU monitoring |

## Other Subtopics & Evidences

- **PAC revival features:** RV port displays simultaneous PA and RV waveforms (RVEDP overlapping PAEDP = earliest sign of RV decompensation); misinterpretation remains the leading complication ([[sources/co-cocc-2022|COCC 2022]]).
- **Thermodilution vs Doppler correlation:** Mean-weighted correlations were `0.85` (TD) vs `0.80` (Doppler) — narrow gap compared with invasiveness trade-offs ([[sources/co-ccmj-2015|CCMJ 2015]]).

## Knowledge Gaps

- **TR contradiction:** [[sources/co-indicator-anesthanalg-2010|Anesth Analg 2010]] warns significant TR invalidates IB-PATD (flow-dependent direction), whereas [[sources/rhc-hf-ehj-2025|RHC HF 2025]] asserts TD remains accurate even in significant TR.
- **CPATD lag vs CCOM 20 s update:** 9–12 min step-response lag conflicts with newer 20 s display claims without step-change validation.
- **PAC validation paradox:** New devices validate against PAC despite neutral medical-ICU PAC mortality trials (no cardiac-ICU-specific RCT exists).
- **Instability & software drift:** Undefined cutoff where uncalibrated pulse contour fails, plus proprietary updates (e.g., FloTrac versions) confounding cross-era comparisons.

## Related Topics & Sources

### Related Topics
- [[concepts/RHC-Technique-and-Measurement]]: PAC insertion, PAWP/CO technique, and TR pitfalls
- [[concepts/RHC-Haemodynamic-Interpretation]]: Pressure, saturation, and PVR interpretation
- [[concepts/Right-Heart-Catheterization]]: Indications, safety, and mixed venous sampling
- [[concepts/Cardiogenic-Shock]]: Cardiac power output (`CPO = [MAP × CO]/451`) and ECPELLA pitfalls
- [[concepts/Right-Ventricular-Failure]]: PAPi and RV-PA coupling
- [[concepts/Intracardiac-Shunts]]: COstatus `Qp/Qs` and TD shunt error

### Sources
- [[sources/co-bjcp-2010]]
- [[sources/co-indicator-anesthanalg-2010]]
- [[sources/co-ccmj-2015]]
- [[sources/co-cocc-2022]]
- [[sources/rhc-hf-ehj-2025]]
- [[sources/shunt-nature-sr-2020]]
