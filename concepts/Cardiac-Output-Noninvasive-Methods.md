---
dg-publish: true
title: "Cardiac Output Noninvasive and Pulse-Contour Methods"
tags: [cardiac-output, hemodynamic-monitoring, pulse-contour-analysis, echocardiography, critical-care]
last_updated: 2026-12-13
aliases: ["Pulse Contour Cardiac Output", "Noninvasive Cardiac Output Monitoring"]
summary: "Minimally invasive and noninvasive cardiac output techniques: calibrated and uncalibrated pulse contour analysis (Modelflow, LiDCO, PiCCO, PRAM, Vigileo/FloTrac), echo-Doppler (TOD/ODM, CCE, USCOM), thoracic bioimpedance/bioreactance, and esCCO."
---

# Cardiac Output Noninvasive and Pulse-Contour Methods

## Definition
Minimally invasive pulse contour analysis and noninvasive modalities (echo-Doppler, thoracic bioimpedance/bioreactance, and pulse wave transit time) trade invasive mass-balance certainty for beat-to-beat continuity or safety; only calibrated pulse contour (Modelflow, LiDCOplus) and trained critical care echocardiography reliably meet clinical agreement criteria against pulmonary artery thermodilution. ([[sources/co-bjcp-2010]], rating: high; [[sources/co-cocc-2022]], rating: medium)

## Key Concepts

### Pulse Contour Analysis
Pulse contour systems derive continuous beat-to-beat CO from the arterial pressure waveform using mathematical variants of Otto Frank's 1899 Windkessel model (aorta as compliant reservoir + peripheral resistance, using backward filtering from peripheral arteries). Because they rely on models rather than mass balance, rapid SVR changes, valvular disease, arrhythmia, and poor waveform damping introduce direct error. **Calibrated systems** (PiCCO, LiDCO) derive a patient-specific scaling factor from thermodilution or lithium dilution and require recalibration after SVR shifts; **uncalibrated systems** (PRAM, Vigileo/FloTrac) rely on demographics or waveform morphology alone and degrade further during hemodynamic instability. ([[sources/co-bjcp-2010]], rating: high)

| System | Calibration | Algorithm basis | Performance vs PAC thermodilution | Key limitation |
|---|---|---|---|---|
| **Modelflow** (FMS) | Optional | Three-element Windkessel + Langewouters aortic compliance | Calibrated: bias 0.00%, limits **±17%**, 2 SD 16%; uncalibrated limits ±31% | Aortic compliance assumptions |
| **LiDCO/PulseCO** | Thermodilution or lithium dilution | Remington-Noback nonlinear pressure-volume curve | Bias 0.91%, limits **±24%**, 2 SD 22% | Recalibrate every 8 h or major shift |
| **PiCCO** (Pulsion) | Transpulmonary thermodilution | Modified Wesseling cZ (`K × HR × ∫[P(t)/SVR + C(P) dP/dt]dt`) | Bias 0.73%, limits ±32%, 2 SD 30% | Recalibrate ≤1 h and after SVR shifts |
| **Vigileo/FloTrac** (Edwards) | None | `SV = σAP × Khi` (20 s pressure SD × multivariate 60 s polynomial) | Bias 4.55%, limits ±41%, 2 SD 40% | Worst performer (pre-2009 software ≥1.07); version-dependent |
| **PRAM** (Vytech) | None | `SV = A[(P/t) × K(t)]`; impedance Z from waveform morphology (12-beat mean) | Sparse validation (3 studies in 2010); excluded from Geerts table | Vulnerable to signal quality and aortic valve disease |

**Comparative Performance vs PAC Thermodilution (Geerts 2010, Table 1; [[sources/co-bjcp-2010]], rating: high)**

| Method | N | Bias (%) | Limits of agreement (%) | Replaces 3-sync TD? | Replaces 3-random TD? | Replaces single TD? |
|---|---|---|---|---|---|---|
| Modelflow-calibrated | 995 | 0.00 | 17 | No | **Yes** | Yes |
| LiDCOplus | 452 | 0.91 | 24 | No | **Yes** | Yes |
| Modelflow-uncalibrated | 924 | 5.63 | 31 | No | No | Yes |
| PiCCOplus | 1,802 | 0.73 | 32 | No | No | Yes |
| FloTrac-Vigileo | 1,777 | 4.55 | 41 | No | No | Yes |
| CO₂ rebreathing | 601 | −4.35 | 35 | No | No | Yes |
| Transpulmonary TD (3 averaged) | — | — | — | No | **Yes** | Yes |

No method replaces three ventilatory-synchronized thermodilution injections (2 SD precision ≤10%). Bioimpedance was excluded due to inadequate meta-analytic agreement and ultrasound due to sparse comparative data in 2010.

### Echo-Doppler Ultrasound

| Technique | Access | Measures | Accuracy and precision | Key limitation |
|---|---|---|---|---|
| Transesophageal Doppler (TOD / ODM) | Esophageal probe at 35–45 cm | Descending aortic flow | Minimal bias, limited agreement; reliable trend if position stable | Poorly tolerated awake; esophageal disease; 10–12% operator variability; fails if angle error >20° |
| Transthoracic Doppler (TTD) | Jugular notch or apical window | Aortic or pulmonary outflow | Moderate accuracy, low precision; higher variability than TOD | Operator and acoustic-window dependent |
| Critical care echocardiography (CCE) | TTE or TEE | LV/RV output + shock etiology | **Percentage error 25%** vs PAC (meets ≤30% criterion) | Intermittent; requires structured training |
| USCOM | Suprasternal or left sternal CW Doppler | Trans-aortic or trans-pulmonary flow (`VTI × nomogram CSA`) | Pooled weighted percentage error **42.7%** (10 studies) vs bolus TD | Unacceptable agreement; practitioner-dependent |

- **TOD / Esophageal Doppler monitoring (ODM):** calculates velocity `V = (Fd × c) / (2 × Fo × cosθ)` with age/weight/height aortic cross-sectional area nomogram; Dark and Singer meta-analysis showed minimal bias with limited absolute agreement but reliable trending. NICE guidance supports ODM in high-risk surgery to lower complications, length of stay, and central-line use. ([[sources/co-bjcp-2010]]; [[sources/co-cocc-2022]], rating: medium)
- **Critical care echocardiography (CCE):** uniquely combines CO estimation with differential diagnosis of shock; TTE is primary and TEE preferred in ventilated patients, with excellent PAC agreement even in critically ill pregnant women. Focused Doppler/VTI training enables reproducible ICU-physician measurements, making CCE complementary to PAC in septic shock and a candidate future noninvasive reference standard; ESICM defines core competencies and ASE offers certification. ([[sources/co-cocc-2022]])

### Thoracic Bioimpedance and Bioreactance
- **Bioimpedance:** converts thoracic alternating-current impedance swings to CO, but motion artifact, thoracic anatomy, valve disease, arrhythmia, electrical interference, and lung water degrade ICU accuracy. Both Raaijmakers (3 decades of data) and Sanders (2020 meta-analysis) concluded agreement is inadequate to replace bolus thermodilution. ([[sources/co-bjcp-2010]]; [[sources/co-cocc-2022]])
- **Bioreactance (Cheetah Medical):** tracks electrical phase shift to reduce thoracic-fluid artifact, yet in the **NICOM cardiogenic shock study** correlated poorly with both Fick and PAC thermodilution, likely due to pulmonary congestion and low flow. ([[sources/co-bjcp-2010]]; [[sources/co-cocc-2022]])

### Pulse Wave Transit Time (esCCO)
esCCO (Nihon Kohden) estimates continuous noninvasive CO from the ECG R-wave to pulse-oximeter upstroke delay plus ECG and arterial pressure ([[sources/co-cocc-2022]]). Based on the **Moens-Korteweg equation** `V = k(Eh / ρD)^(1/2)` (elastic modulus E, wall thickness h, diameter D, blood density ρ), it assumes stroke volume scales with pulse pressure and pulse wave velocity; however, vasomotor tone shifts alter vessel diameter and compliance directly, confounding the signal ([[sources/co-ccmj-2015]], rating: high). Accuracy and precision are poor against transpulmonary thermodilution in cardiac surgery and liver transplantation, and it fails to track preload or vasomotor CO shifts in ICU patients.

## Contradictions / Open Questions
- **Undefined instability thresholds for uncalibrated pulse contour:** all waveform models assume a stable pressure-flow relation, yet the hemodynamic instability cutoff at which each device loses clinical validity is undefined. ([[sources/co-bjcp-2010]], rating: high)
- **Software-version confounding:** major proprietary updates (notably Vigileo/FloTrac since pre-2009 software ≥1.07) invalidate cross-era performance comparisons. ([[sources/co-bjcp-2010]])
- **Narrow correlation gap between thermodilution and Doppler:** mean-weighted correlations against reference standards were 0.85 for thermodilution vs 0.80 for Doppler — a 0.05 difference of uncertain clinical weight against invasiveness, slower response, and tricuspid-valve dependence. ([[sources/co-ccmj-2015]], rating: high)

## Connections
- Part of [[concepts/Cardiac-Output-Measurement]] — the parent overview covering statistical criteria, Fick, invasive indicator dilution, and setting-based selection
- Related to [[concepts/Cardiogenic-Shock]] — failure of bioreactance (NICOM) and uncalibrated pulse contour in low-flow states
- Related to [[concepts/Cardiogenic-Shock|ECPELLA]] — pulse contour limitations on mechanical circulatory support

## Sources
- [[sources/co-bjcp-2010]]
- [[sources/co-cocc-2022]]
- [[sources/co-ccmj-2015]]
