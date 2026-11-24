---
dg-publish: true
title: "Cardiac Output Measurement"
tags: [cardiac-output, hemodynamic-monitoring, thermodilution, pulmonary-artery-catheter, fick-principle, pulse-contour-analysis, critical-care]
last_updated: 2026-11-24
---

# Cardiac Output Measurement

## Definition

Cardiac output (CO) is the volume of blood ejected per minute, and its measurement methods fall into six families: Fick, indicator dilution, pulse contour analysis, echo-Doppler, thoracic bioimpedance or bioreactance, and pulse wave transit time. No method is simultaneously accurate, precise, operator-independent, fast-responding, non-invasive, continuous, easy to use, cheap and safe; every method trades one of those properties against another. ([[sources/co-bjcp-2010]], rating: high)

| Class | Principle | What it measures | Representative methods | Clinical status |
|---|---|---|---|---|
| Fick | Mass balance of O₂ or CO₂ across the lungs | Total CO (direct O₂); effective pulmonary perfusion (CO₂ rebreathing) | Direct Fick; NICO partial CO₂ rebreathing | Direct Fick is the laboratory reference standard; neither is routine |
| Indicator dilution | Stewart–Hamilton curve after a known indicator | Total CO, except where a shunt recirculates the indicator | Pulmonary artery thermodilution (intermittent and continuous); transpulmonary thermodilution (PiCCO); ultrasound dilution (COstatus); lithium dilution (LiDCO) | Pulmonary artery thermodilution is the clinical reference |
| Pulse contour | Arterial pressure waveform plus a mathematical model | Beat-to-beat CO | PiCCO; PRAM; LiDCO/PulseCO; Vigileo/FloTrac; Modelflow | Calibrated systems acceptable after validation; uncalibrated systems variable |
| Echo-Doppler | Doppler velocity × valve cross-sectional area | Left or right ventricular output, depending on the window | Transoesophageal Doppler; transthoracic Doppler; critical care echocardiography; USCOM | Acceptable in trained hands; intermittent rather than continuous |
| Thoracic bioimpedance / bioreactance | Thoracic electrical properties | CO surrogate | Bioimpedance; bioreactance (Cheetah Medical) | Not interchangeable with bolus thermodilution |
| Pulse wave transit time | ECG-to-pulse-oximeter delay | CO surrogate | esCCO | Poor accuracy in unstable patients |

## Key Concepts

### Ideal Method Criteria and Statistical Evaluation

- **Critchley–Critchley criterion.** A new CO method is acceptable only if its 2 SD precision does not exceed that of the reference method. When the reference — pulmonary artery thermodilution — has 2 SD precision of ±20%, the Bland–Altman limits of agreement for the new method must be below √(20² + 20²) = **±28%**, not the commonly used ±30% threshold. ([[sources/co-bjcp-2010]], rating: high)
- **Bland–Altman, not regression.** Linear regression and correlation coefficients are range-dependent and insufficient for method comparison; the appropriate analysis is the Bland–Altman plot of bias ± 2 SD. ([[sources/co-bjcp-2010]])
- **Reference precision depends on injection technique:**

| Reference condition | 2 SD precision |
|---|---|
| Three injections synchronised to the ventilatory cycle | 10% |
| Three random injections | 20% |
| Single injection | 30% |

([[sources/co-bjcp-2010]])

### Fick Principle

| Method | Invasiveness | Accuracy | Precision | Continuous | Key limitation |
|---|---|---|---|---|---|
| Direct Fick for O₂ | High: pulmonary artery catheter plus spirometry or calorimetry | Highest; laboratory reference standard | Moderate | No | Labour-intensive; FiO₂ >60% degrades accuracy; requires haemodynamic stability |
| Partial CO₂ rebreathing (NICO) | Low: rebreathing loop | Low | Low | No | Measures effective lung perfusion, not total CO; requires mechanical ventilation |

**Direct Fick for Oxygen**

- **Formula.** CO = VO₂ / (CaO₂ − CvO₂), where VO₂ is oxygen uptake in mL O₂ min⁻¹ and CaO₂ and CvO₂ are arterial and mixed venous oxygen content in mL O₂ L⁻¹. ([[sources/co-bjcp-2010]], rating: high)
- **Measurement.** VO₂ comes from spirometry with a CO₂ absorber or from an indirect calorimetry monitor; mixed venous blood for CvO₂ requires a pulmonary artery catheter (PAC). ([[sources/co-bjcp-2010]])
- **Accuracy.** Direct Fick is the most accurate method and the laboratory reference standard to which all others are compared, but it is not practical for routine clinical monitoring. ([[sources/co-bjcp-2010]])
- **Caveats.** Many measured variables compound their errors; FiO₂ >60% reduces accuracy; haemodynamic stability is required; the technique is labour-intensive.

**Partial CO₂ Rebreathing (NICO)**

- **Formula.** CO = ΔVCO₂ / (S × ΔEtCO₂), where ΔVCO₂ is the change in CO₂ production, ΔEtCO₂ is the change in end-tidal CO₂ during rebreathing, and S is the slope of the CO₂ dissociation curve. ([[sources/co-bjcp-2010]], rating: high)
- **Content-difference derivation.** The CO₂ Fick equation uses the pulmonary-arterial to systemic-arterial CO₂ content difference rather than a dissociation-curve slope: CO = V̇co₂ / (Cpaco₂ − Csaco₂). Because that content difference cannot be measured non-invasively, the technique measures the same patient in two ventilatory states — non-rebreathing with minimal dead space and partial rebreathing with added dead space — assuming CO is unchanged between them: CO = V̇co₂,non / (Cpaco₂,non − Csaco₂,non) = V̇co₂,rebr / (Cpaco₂,rebr − Csaco₂,rebr). Combining the two states gives CO = (V̇co₂,non − V̇co₂,rebr) / [(Cpaco₂,non − Csaco₂,non) − (Cpaco₂,rebr − Csaco₂,rebr)], which simplifies to CO = (V̇co₂,non − V̇co₂,rebr) / (Csaco₂,rebr − Csaco₂,non) if Cpaco₂ is assumed unchanged — the assumption the NICO device rests on. Csaco₂ is estimated from haemoglobin concentration and arterial CO₂ partial pressure, with Nunn iso-shunt plots relating Q̇s/Q̇t to Pao₂ and Fio₂ to correct for intrapulmonary shunt. ([[sources/co-ccmj-2015]], rating: high)
- **Hardware.** A disposable rebreathing loop with an infrared CO₂ sensor, a differential pressure transducer and a pulse oximeter eliminates CvCO₂ mathematically, because CO₂ diffuses about 22 times faster than O₂ and mixed venous CO₂ is therefore unchanged during brief rebreathing. ([[sources/co-bjcp-2010]])
- **What it measures.** Effective lung perfusion rather than total CO, so anatomic shunts and ventilation-perfusion inequality cause underestimation. It is clinically acceptable only in mechanically ventilated patients with minor lung abnormalities. ([[sources/co-bjcp-2010]])
- **Performance.** Against PAC thermodilution, bias is −4.35%, limits of agreement ±35% and 2 SD precision 29% against a reference of 20%; it cannot replace triplicate thermodilution. ([[sources/co-bjcp-2010]])

### Indicator Dilution

| Method | Access | Indicator | Measures | Key limitation |
|---|---|---|---|---|
| Intermittent bolus PAC thermodilution | PAC, right atrium to pulmonary artery | Cold saline | Right ventricular output (systemic CO unless shunt) | Tricuspid regurgitation; nine error sources |
| Continuous PAC thermodilution | PAC with heating filament | Heat | Right ventricular output | 9–12 min response delay |
| Transcardiopulmonary thermodilution (PiCCO) | Central vein and femoral artery | Cold saline | Total CO plus GEDV and EVLW | Needs arterial line; no PA pressures or mixed SvO₂ |
| Transpulmonary ultrasound dilution (COstatus) | Existing extracorporeal arteriovenous loop | Isotonic saline | CO and Qp/Qs | Paediatric and ECMO use; underestimates shunt magnitude |
| Lithium dilution (LiDCO) | Peripheral vein and arterial line | Lithium chloride | CO | Contraindications; three measurements for precision |

**Stewart–Hamilton Basis**

- **General equation.** CO = amount of indicator / ∫c(t)dt, where ∫c(t)dt is the area under the concentration–time curve. The method assumes complete mixing, no indicator loss, and constant blood flow between injection and detection. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **Historical forms.** Stewart in 1897 proposed CO = C₀V₀ / (C₁ × t); Hamilton in 1928 modified it to CO = C₀V₀ / ∫c(t)dt to account for laminar flow and variable path lengths.
- **Thermodilution.** Temperature change substitutes for chemical indicator concentration, so CO is inversely proportional to the blood temperature depression multiplied by transit duration. ([[sources/co-indicator-anesthanalg-2010]])

**PAC Revival and Modern Features**

- **Decline and return.** PAC use declined after outcome studies in medical intensive care units (ICUs) showed no survival benefit, but it has been revisited in cardiac ICUs for right ventricular (RV) failure, pulmonary arterial hypertension, left ventricular (LV) failure and mixed shock. ([[sources/co-cocc-2022]], rating: medium)
- **RV port.** Simultaneous pulmonary artery (PA) and RV pressure waveforms are displayed; overlap of RV end-diastolic pressure over PA end-diastolic pressure is the earliest indicator of RV decompensation. ([[sources/co-cocc-2022]])
- **Continuous cardiac output monitoring (CCOM).** A temperature filament adds heat to blood flow and a rapid-response thermistor detects the downstream temperature change, displaying CO, stroke volume, mixed venous oxygen saturation (SvO₂), systemic vascular resistance (SVR) and RV ejection fraction (RVEF) every 20 seconds without cold-saline volume loading. ([[sources/co-cocc-2022]])
- **Preference and pitfall.** PAC is preferred in the cardiac surgical ICU for differentiating mixed shock; misinterpretation of PAC data is the leading cause of complications, so training is essential. ([[sources/co-cocc-2022]])
- **Right-sided measurement.** PAC CO measures RV output and is not a valid surrogate for LV CO in intracardiac shunts or tricuspid valve abnormalities. ([[sources/co-cocc-2022]])
- **Wedging.** Wedging is contraindicated in pulmonary arterial hypertension and severe mitral regurgitation because of PA rupture risk; in severe mitral regurgitation the wedged waveform resembles the PA waveform and is prone to misinterpretation. ([[sources/co-cocc-2022]])

**Intermittent Bolus PA Thermodilution (IB-PATD)**

- **Technique.** Cold saline, 10 mL iced or at room temperature, is injected into the right atrium through a PAC, and a thermistor near the tip in the PA records the dilution curve. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **Swan–Ganz equation.** CO = V_I(T_B − T_I) K₁ K₂ / ∫₀^∞ ΔT_B(t)dt, where V_I is injectate volume, T_B is blood temperature, T_I is injectate temperature, K₁ is a density factor (specific heat × specific gravity of injectate divided by the same product for blood), and K₂ is a computation constant accounting for catheter dead space, heat exchange in transit and injection rate. ([[sources/co-ccmj-2015]], rating: high)
- **Three assumptions.** A finite measurement period does not meaningfully affect the estimate of the integral; injectate and bloodstream are perfectly mixed; the measured temperature difference is accurate. All three are violated in tricuspid regurgitation, frequent repeated measurement, low-flow states and rapid temperature change after cardiopulmonary bypass. In tricuspid regurgitation, cold indicator regurgitated into the right atrium distorts the curve much as a low-CO state does, and because the effect is flow-dependent, simple cut-off adjustments are unreliable. ([[sources/co-ccmj-2015]])
- **What it measures.** Swan thermodilution measures between right atrium and PA, so it represents right-sided CO only and is blind to shunt. It was the clinical gold standard for more than 40 years, and the PAC additionally measures PA pressures and SvO₂. ([[sources/co-indicator-anesthanalg-2010]])
- **Precision.** Three injections equally distributed over the ventilatory cycle give 2 SD precision of 3.5%; three random injections 10%; a single injection 15%. ([[sources/co-bjcp-2010]], rating: high)
- **Reproducibility.** A 22% change is required for statistical significance with a single measurement, and 13% with triplicate measurements. ([[sources/co-indicator-anesthanalg-2010]])
- **Complications.** PA rupture, pulmonary embolism (PE) and catheter-related infection; three major randomised trials showed no mortality benefit versus no PAC, which may reflect interpretation failure rather than device failure. ([[sources/co-bjcp-2010]])

| Source of measurement error | Effect | Correction or note |
|---|---|---|
| Pre-injection indicator loss | Injectate warming of 1°C causes about 3% CO overestimate | Discard the first measurement in each series |
| Intra-catheter conductive warming | 9–17% loss, about 20% CO overestimate | Catheter-specific computation constant K₂ |
| Post-injection conductive rewarming | Worse in low-flow states and longer transit, especially TCPTD | — |
| Injectate volume error | 9 mL assumed to be 10 mL gives 11% CO overestimate | — |
| Recirculation | Left-to-right intracardiac shunt detected repeatedly gives CO underestimate | — |
| Malpositioning | Catheter in a collapsed lung branch prolongs the curve and gives CO underestimate | — |
| Tricuspid regurgitation | Error direction conflicts: overestimate in low flow, underestimate in high flow | Severity-dependent and unresolved |
| Baseline temperature fluctuation | Concurrent intravenous infusions and respiratory oscillations | Requires stable baseline |
| Respiratory cycle variation | Stroke volume varies up to 50% across the cycle | Three synchronised injections are standard but may be insufficient |

([[sources/co-indicator-anesthanalg-2010]], rating: high)

**Continuous PA Thermodilution (CPATD)**

- **Principle.** An electric filament on the PAC heats blood intermittently in the superior vena cava, and a thermistor at the tip detects the downstream response; stochastic cross-correlation reconstructs the dilution curve. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **Systems.** Vigilance II (Edwards) uses pseudorandom 1–4 s pulses; Q2plus (Hospira) uses 20 s pulses every 40 s.
- **Response delay.** The 50% response arrives at about 9 minutes and the 80% response at about 12 minutes, making the method unsuitable for detecting rapid haemodynamic change; the displayed value is the average of the previous 1–6 minutes and up to 12 minutes in extreme conditions. ([[sources/co-indicator-anesthanalg-2010]]; [[sources/co-bjcp-2010]])
- **Hypothermia.** After cardiopulmonary bypass or during liver transplantation, IB-PATD is more reliable until temperature normalises.
- **Modern claim.** The 2022 CCOM algorithm claims CO, stroke volume, SvO₂, SVR and RVEF every 20 seconds through a temperature filament; the response-lag contradiction is unresolved. ([[sources/co-cocc-2022]])

**Transcardiopulmonary Thermodilution (TCPTD) — PiCCO**

- **Principle.** Cold indicator is injected centrally and a femoral, axillary or brachial arterial thermistor records the dilution curve after the indicator traverses the whole cardiopulmonary circuit; no PAC is required. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **Agreement.** Correlation with IB-PATD is r >0.9 with bias below 10%; the slight LV-versus-RV CO difference reflects cold-induced sinus slowing, which affects the RV more.
- **Additional variables.** Global end-diastolic volume (GEDV) = intrathoracic thermal volume (ITTV) − pulmonary thermal volume (PTV), and is superior to pulmonary artery wedge pressure (PAWP) or central venous pressure (CVP) as a preload estimate. Extravascular lung water (EVLW) = ITTV − GEDV − intrathoracic blood volume (ITBV); EVLW-guided management shortens extubation and ICU stay.
- **Combined system.** The same device provides pulse contour CO, which makes the combined unit the PiCCO system.
- **Limitations.** It requires a femoral arterial catheter and cannot measure PA pressures or mixed SvO₂.

**Transpulmonary Ultrasound Dilution — COstatus**

- **Principle.** Isotonic saline at body temperature is injected into the venous port of an existing extracorporeal arteriovenous loop, and the difference in ultrasound velocity between saline (1,530 m/s) and blood (1,560–1,585 m/s) produces a measurable transient signal. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **CO and shunt.** CO is calculated by Stewart–Hamilton; a left-to-right shunt delays the descent of the arterial dilution curve through recirculation, so the pulmonary-to-systemic flow ratio (Qp/Qs) is estimated from curve asymmetry.
- **Shunt detection.** In 44 children with a mean age of 12 months and atrial or ventricular septal defects (ASD/VSD), sensitivity was 95.7%, specificity 97.6% and area under the curve (AUC) 0.97; the technique significantly underestimates Qp/Qs magnitude in moderate and small shunts. ([[sources/shunt-nature-sr-2020]], rating: medium)

**Lithium Dilution (LiDCO)**

- **Principle.** A 1–2 mL bolus of isotonic lithium chloride (150–300 mmol) is given intravenously, and an ion-selective electrode in a peripheral arterial line measures the dilution: CO = (lithium dose × 60) / [(1 − packed cell volume (PCV)) × ∫Δc_li dt], corrected for PCV because lithium distributes only in plasma. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **Access.** Peripheral venous injection makes it feasible with only arterial and peripheral venous access; three measurements are needed for precision. ([[sources/co-bjcp-2010]], rating: high)
- **Combined system.** LiDCO-Plus combines lithium dilution calibration with continuous pulse contour CO.
- **Contraindications.** Active lithium therapy, high-dose neuromuscular blockers causing electrode drift, weight below 40 kg, and first-trimester pregnancy.

### Pulse Contour Analysis

**General Principles**

- **Model, not mass balance.** CO is estimated from the arterial pressure waveform using a mathematical model, so deviations from its assumptions — rapid SVR change, valve disease, arrhythmia, poor signal quality — cause error directly. ([[sources/co-bjcp-2010]], rating: high)
- **Origin.** The approach derives from Otto Frank's 1899 Windkessel model, which treats the aorta as a compliant reservoir with peripheral resistance; peripheral arterial pressure substitutes for aortic pressure only after backward filtering.
- **Calibration.** Calibrated systems such as PiCCO and LiDCO derive a patient-specific factor from an independent CO measurement and require recalibration when SVR changes; uncalibrated systems such as PRAM and Vigileo/FloTrac rely on demographic data or pressure morphology alone and are more susceptible to error during haemodynamic instability.
- **Advantage.** Beat-to-beat, continuous CO from an arterial catheter with or without a central venous catheter.

| System | Calibration | Algorithm basis | Reported performance against PAC thermodilution | Key limitation |
|---|---|---|---|---|
| PiCCO | Transpulmonary thermodilution | Modified Wesseling cZ | Bias 0.73%, limits ±32%, 2 SD precision 30% | Recalibrate at ≤1 h and after major SVR change |
| PRAM | None | Characteristic impedance from pressure morphology | Sparse validation; excluded from the comparative table | Signal quality and valve disease |
| LiDCO/PulseCO | Thermodilution or lithium dilution | Remington–Noback pressure–volume relationship | Bias 0.91%, limits ±24%, 2 SD precision 22% | Recalibrate every 8 h |
| Vigileo/FloTrac | None | σAP × Khi polynomial | Bias 4.55%, limits ±41%, 2 SD precision 40% | Worst performer; software-version dependent |
| Modelflow | Optional | Three-element Windkessel | Calibrated: bias 0.00%, limits ±17%, 2 SD precision 16%; uncalibrated limits ±31% | Aortic compliance assumptions |

([[sources/co-bjcp-2010]], rating: high)

**PiCCO (Pulsion Medical Systems)**

- **Equation.** COpi = K × HR × ∫[P(t)/SVR + C(P) × dP/dt]dt, where K is the transpulmonary thermodilution calibration factor.
- **Operation.** Recalibration is required at ≤1 h intervals and after major SVR changes; radial or femoral arteries are usable.
- **Performance.** Bias 0.73%, limits of agreement ±32% and 2 SD precision 30% against a reference of 20%; it replaces a single but not triplicate thermodilution measurement. ([[sources/co-bjcp-2010]])

**PRAM (Pressure Recording Analytical Method, Vytech Health)**

- **Equation.** Stroke volume = A[(P/t) × K(t)], with characteristic impedance Z derived from pressure-curve morphology without external calibration; CO is the mean of 12 beats.
- **Limitations.** Vulnerable to signal quality and valve disease, because aortic stenosis or regurgitation alters waveform morphology; validation was sparse in 2010, with three studies and exclusion from the comparative table.

**LiDCO/PulseCO (LiDCO, London)**

- **Principle.** A Remington–Noback non-linear arterial pressure–volume relationship converts nominal stroke volume to actual stroke volume using a calibration factor from thermodilution or lithium dilution.
- **Operation.** Recalibration is needed every 8 h or after major haemodynamic change; no PAC is required.
- **Performance.** Bias 0.91%, limits of agreement ±24% and 2 SD precision 22% against a reference of 20%; it can replace averaged triplicate thermodilution. ([[sources/co-bjcp-2010]])

**Vigileo/FloTrac (Edwards Lifesciences)**

- **Equation.** Stroke volume = σAP × Khi, where σAP is the standard deviation of arterial pressure over 20 s and Khi is a multivariate polynomial of heart rate, σAP, mean arterial pressure (MAP), Langewouters compliance, body surface area (BSA), waveform skewness and kurtosis, updated on a rolling 60 s average.
- **Performance.** The worst performer in the comparative table: bias 4.55%, limits of agreement ±41% and 2 SD precision 40% against a reference of 20%, acceptable only against single-injection thermodilution. These figures reflect software version ≥1.07 before 2009; the algorithm has been substantially revised since. ([[sources/co-bjcp-2010]])

**Modelflow (FMS, Amsterdam)**

- **Principle.** A three-element Windkessel model combines characteristic impedance, Windkessel compliance and peripheral resistance; aortic compliance is pressure- and demographics-dependent through the Langewouters equation.
- **Calibration.** It can run calibrated with an independent CO or uncalibrated with demographics alone.
- **Performance.** The best calibrated pulse contour performer: bias 0.00%, limits of agreement ±17% and 2 SD precision 16%, which can replace averaged triplicate thermodilution; uncalibrated limits are ±31%. ([[sources/co-bjcp-2010]])

**Comparative Performance against PAC Thermodilution**

| Method | N | Bias (%) | Limits of agreement (%) | Replaces 3-sync TD? | Replaces 3-random TD? | Replaces single TD? |
|---|---|---|---|---|---|---|
| Modelflow-calibrated | 995 | 0.00 | 17 | No | **Yes** | Yes |
| LiDCOplus | 452 | 0.91 | 24 | No | **Yes** | Yes |
| Modelflow-uncalibrated | 924 | 5.63 | 31 | No | No | Yes |
| PiCCOplus | 1802 | 0.73 | 32 | No | No | Yes |
| FloTrac-Vigileo | 1777 | 4.55 | 41 | No | No | Yes |
| CO₂ rebreathing | 601 | −4.35 | 35 | No | No | Yes |
| Transpulmonary TD, 3 averaged | — | — | — | No | **Yes** | Yes |

Geerts 2010, Table 1. No method replaces three synchronised injections, whose 2 SD precision is ≤10%. Impedance was excluded because a pre-existing meta-analysis found insufficient agreement; ultrasound was excluded for insufficient comparative data. ([[sources/co-bjcp-2010]], rating: high)

### Echo-Doppler Ultrasound

| Technique | Access | Measures | Accuracy and precision | Key limitation |
|---|---|---|---|---|
| Transoesophageal Doppler | Oesophageal probe at 35–45 cm | Descending aortic flow | Minimal bias, limited agreement; trend reliable if position unchanged | Poorly tolerated awake; oesophageal disease; operator-dependent |
| Transthoracic Doppler | Jugular notch or apical window | Aortic or pulmonary outflow | Moderate accuracy, low precision; greater variability than transoesophageal | Operator and window dependent |
| Critical care echocardiography | Transthoracic or transoesophageal | LV or RV output plus differential diagnosis | Percentage error 25% against PAC | Intermittent; training-dependent |
| USCOM | Suprasternal or left sternal | Aortic or pulmonary flow | Pooled percentage error 42.7% against bolus thermodilution | Operator-dependent; unacceptable agreement |

**Transoesophageal and Transthoracic Doppler**

- **Transoesophageal Doppler (TOD).** A probe at 35–45 cm measures descending aortic velocity as V = (Fd × c) / (2 × Fo × cosθ), and aortic cross-sectional area comes from a nomogram using age, weight and height. Bias is minimal but agreement limited in the Dark and Singer meta-analysis; trend monitoring is reliable if probe position is unchanged. It is poorly tolerated in awake patients, operator-dependent, and contraindicated with oesophageal disorders. ([[sources/co-bjcp-2010]], rating: high)
- **Oesophageal Doppler monitoring (ODM).** National Institute for Health and Care Excellence (NICE) guidance supports use in complex or high-risk surgery to reduce complications, hospital stay and central line use. Limitations include 10–12% operator-dependent variability and poor accuracy when alignment error exceeds 20°. ([[sources/co-cocc-2022]], rating: medium)
- **Transthoracic Doppler (TTD).** Non-invasive, using a jugular-notch probe; it measures aortic or pulmonary valve outflow, is portable, and has larger inter- and intra-observer variability than TOD. ([[sources/co-bjcp-2010]])

**Critical Care Echocardiography (CCE)**

- **Dual role.** CCE is both a CO monitor and a differential diagnostic tool, which makes it uniquely valuable in ICU haemodynamic assessment; transthoracic echocardiography (TTE) is most commonly used, and transoesophageal echocardiography (TEE) is preferred in intubated or ventilated patients. ([[sources/co-cocc-2022]], rating: medium)
- **Accuracy.** TTE has a percentage error of 25% against PAC, within the ≤30% acceptable threshold, and is accurate and precise for CO estimation in critically ill mechanically ventilated patients; in severely ill pregnant women it shows excellent agreement with PAC. ([[sources/co-cocc-2022]])
- **Training.** Focused Doppler and velocity-time integral (VTI) training added to basic TTE training allows non-cardiologist ICU physicians to achieve reproducible, accurate CO assessment in most mechanically ventilated patients. ([[sources/co-cocc-2022]])
- **Role.** CCE is complementary to PAC rather than exclusive in septic shock requiring advanced haemodynamic monitoring. Given its non-invasive nature and acceptable agreement, TTE has been proposed as a future reference method for validating other CO techniques. ([[sources/co-cocc-2022]])
- **Barriers.** Most countries lack formal CCE training programmes and defined competencies; the European Society of Intensive Care Medicine (ESICM) has published core critical care ultrasound competencies, and the American Society of Echocardiography (ASE) offers CCE certification. ([[sources/co-cocc-2022]])

**Transthoracic Doppler (USCOM)**

- **Principle.** USCOM uses continuous-wave Doppler at the suprasternal notch for trans-aortic, left-heart CO or at the left sternal edge for trans-pulmonary, right-heart CO; stroke volume = VTI × valve cross-sectional area from a height-indexed nomogram. ([[sources/co-cocc-2022]], rating: medium)
- **Performance.** A meta-analysis of 10 studies found a pooled weighted percentage error of 42.7% against bolus thermodilution, against an acceptable precision threshold of ≤30%, so it does not achieve acceptable agreement. ([[sources/co-cocc-2022]])
- **Operator dependence.** It is operator-dependent in the ICU, and observational data show a strong USCOM–echocardiography stroke volume correlation, suggesting CO estimates may be practitioner-dependent.

### Thoracic Bioimpedance and Bioreactance

- **Bioimpedance.** Alternating current is applied across the thorax and impedance changes are converted to CO by formula, but motion artefact, abnormal thoracic anatomy, valve disease and arrhythmia degrade accuracy; a Raaijmakers meta-analysis found three decades of validation insufficient for clinical acceptance. ([[sources/co-bjcp-2010]], rating: high)
- **Modern validation.** A 2020 meta-analysis by Sanders found only modest agreement and inadequate percentage error for bioimpedance, which is therefore not interchangeable with bolus thermodilution; electrical interference and increased lung water render the devices ineffective in the ICU. ([[sources/co-cocc-2022]], rating: medium)
- **Bioreactance.** Cheetah Medical bioreactance uses phase shift, is less susceptible to thoracic fluid artefact than bioimpedance, and awaits larger validation. ([[sources/co-bjcp-2010]])
- **Cardiogenic shock.** In the NICOM study, bioreactance correlated poorly with both Fick and PAC thermodilution, probably because of thoracic fluid overload and the low-flow state. ([[sources/co-cocc-2022]])

### Pulse Wave Transit Time (esCCO)

- **Principle.** esCCO (Nihon Kohden) estimates continuous non-invasive CO from the interval between the ECG R wave and the rise point of the pulse oximeter waveform, also incorporating ECG and arterial pressure. ([[sources/co-cocc-2022]], rating: medium)
- **Physical basis.** The Moens–Korteweg equation gives V = k(Eh / ρD)^(1/2), where pulse wave velocity V depends on vessel wall elastic modulus E, wall thickness h, vessel diameter D and blood density ρ. The technique assumes that stroke volume is proportionate to pulse pressure and that pulse pressure is related to pulse wave velocity, or equivalently pulse wave transit time. Changes in vascular tone alter both diameter and compliance, and therefore the speed of the pressure wave — which is both the signal the technique exploits and the reason it fails when vasomotor tone shifts. ([[sources/co-ccmj-2015]], rating: high)
- **Performance.** Accuracy and precision are poor against invasive transpulmonary thermodilution CO monitoring in cardiac surgery and liver transplantation. ([[sources/co-cocc-2022]])
- **Tracking.** It cannot track CO changes induced by preload increase or vasomotor tone variation in ICU patients, and is not suitable for clinical decision-making where CO monitoring matters.

### Choosing by Setting

This table synthesises the comparisons above; no single trial compares all strategies.

| Setting | First-line | Reason | Avoid |
|---|---|---|---|
| Cardiac ICU, mixed shock | PAC with IB-PATD or CCOM; CCE | Differentiates RV from LV failure; gives PA pressures and SvO₂ | Uncalibrated pulse contour during instability |
| General ICU | CCE/TTE; calibrated pulse contour if an arterial line is present | Non-invasive, or beat-to-beat with acceptable agreement | Bioimpedance; esCCO; USCOM |
| Paediatric or shunt | COstatus | Estimates Qp/Qs from recirculation | PAC thermodilution, which is blind to shunt |
| High-risk surgery | Oesophageal Doppler; calibrated pulse contour | Trend monitoring with NICE support | Uncalibrated devices during rapid SVR change |
| Research or reference | Direct Fick | Laboratory reference standard | Routine clinical use |

## Contradictions / Open Questions

- **Tricuspid regurgitation and thermodilution accuracy.** [[sources/co-indicator-anesthanalg-2010]] reports that significant tricuspid regurgitation makes IB-PATD unreliable, with conflicting error direction — overestimate in low flow and underestimate in high flow — while [[sources/rhc-hf-ehj-2025]] states that thermodilution remains accurate even in significant regurgitation, contrary to common belief. The contradiction is unresolved and probably reflects the severity studied and the publication-year gap.
- **Continuous thermodilution response latency versus the stated 20-second update.** [[sources/co-indicator-anesthanalg-2010]] (high) reports 50% response at about 9 minutes and 80% at about 12 minutes, which is unsuitable for detecting rapid change. [[sources/co-cocc-2022]] (medium) states that the modern CCOM algorithm displays CO, stroke volume, SvO₂, SVR and RVEF every 20 seconds. This probably reflects a technology generation gap between older stochastic cross-correlation and newer fast filament algorithms, but the 2022 source provides no validation data for the 20-second claim and the underlying response delay may persist.
- **CO₂ rebreathing measures effective lung perfusion, not total CO.** The magnitude of underestimation from shunts is unpredictable without concurrent arterial shunt measurement, which limits utility in the most common critical care patients with pulmonary disease.
- **Direct Fick versus thermodilution has no large prospective comparison.** Direct Fick is accepted as the gold standard by convention and physiological logic rather than by a prospective randomised trial.
- **The optimal injection number is unknown.** Three injections at the same respiratory phase is standard, and averaging over the full ventilatory cycle is theoretically superior, but the optimal number of asynchronous injections has not been established. ([[sources/co-indicator-anesthanalg-2010]], rating: high)
- **EVLW by lithium dilution is unconfirmed clinically.** Promising animal data from 2008 have not been confirmed in patients, so lithium-derived EVLW should not be used clinically. ([[sources/co-indicator-anesthanalg-2010]])
- **Uncalibrated pulse contour in haemodynamic instability.** Every model assumes a stable pressure–flow relationship, but the threshold of instability that invalidates each system is undefined. ([[sources/co-bjcp-2010]], rating: high)
- **Pulse contour software versions confound comparisons.** Major algorithm updates, especially for Vigileo, make cross-version comparisons unreliable; the ±41% figure reflects pre-2009 software and may not represent current performance. ([[sources/co-bjcp-2010]])
- **PAC survival benefit.** Multiple randomised trials show no mortality benefit in medical ICUs, and [[sources/co-cocc-2022]] (medium) argues this reflects misinterpretation of data rather than device failure, with the PAC regaining acceptance in cardiac ICUs. No randomised trial has specifically evaluated the PAC in cardiac ICU populations.
- **Every newer device is validated against a standard whose clinical use was discredited.** Three large randomised trials found no mortality benefit from the PAC and its use declined, yet because the PAC was both the historical clinical reference and the practical benchmark, present technology is almost exclusively validated against PACs in humans rather than against an experimental reference standard. A device that agrees with a PAC may simply reproduce the PAC's errors. ([[sources/co-ccmj-2015]], rating: high)
- **Thermodilution is more accurate than Doppler, but by less than the prose implies.** The review's own Table 1 gives mean-weighted correlations of 0.85 for thermodilution versus 0.80 for Doppler against reference standards, and the authors call the difference of questionable clinical significance while concluding that direct comparisons favour thermodilution. The practical question is whether 0.05 of correlation justifies greater invasiveness, slower response and dependence on a competent tricuspid valve. ([[sources/co-ccmj-2015]])
- **The evidence base rests on a statistical method the review itself criticises.** Most included studies used regression or correlation analysis, which is range-dependent and outlier-sensitive; in humans, where CO is relatively stable, methods that agree closely can show very little correlation. The authors include these studies for historical consistency, so the comparative claims are drawn from a method that neither they nor the field now considers primary. ([[sources/co-ccmj-2015]])

## Connections

- Related to [[concepts/RHC-Technique-and-Measurement]] — thermodilution as the standard CO method, pitfalls in PAWP and CO measurement, the tricuspid regurgitation contradiction, and the PAC as both clinical and de facto experimental reference standard
- Related to [[concepts/RHC-Haemodynamic-Interpretation]] — interpretation of the pressure and saturation data recorded alongside thermodilution
- Related to [[concepts/Right-Heart-Catheterization]] — the procedure that supplies PAC thermodilution and mixed venous blood
- Related to [[concepts/Cardiogenic-Shock]] — CO monitoring in shock; cardiac power output (CPO) = (MAP × CO)/451 requires accurate CO
- Related to [[concepts/Pulmonary-Artery-Pulsatility-Index]] — the pulmonary artery pulsatility index (PAPi) is derived from the same PAC data
- Related to [[concepts/Intracardiac-Shunts]] — COstatus exploits left-to-right recirculation for Qp/Qs, and recirculation is also a thermodilution error source
- Related to [[entities/Heart-Failure]] — haemodynamic monitoring and EVLW in acute and critical heart failure
- Related to [[concepts/ECPELLA]] — CO monitoring during venoarterial extracorporeal membrane oxygenation (VA-ECMO) plus Impella; pulse contour is unreliable on the ECMO circuit

## Sources

- [[sources/co-indicator-anesthanalg-2010]]
- [[sources/shunt-nature-sr-2020]]
- [[sources/co-bjcp-2010]]
- [[sources/co-cocc-2022]]
- [[sources/co-ccmj-2015]]
