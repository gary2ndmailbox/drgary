---
dg-publish: true
title: "ICD Programming"
tags: [implantable-cardioverter-defibrillator, ICD-programming, tachycardia-detection, antitachycardia-pacing, defibrillation-testing]
last_updated: 2026-12-26
aliases: ["Defibrillator Programming", "Tachycardia Detection Programming", "ICD Therapy Programming"]
summary: "Configuration of detection zones, prolonged detection duration, ATP schemes, SVT discriminators, bradycardia pacing, and defibrillation testing to terminate sustained ventricular arrhythmias while minimizing inappropriate shocks and unnecessary RV pacing."
---

# ICD Programming

## Introduction

ICD programming configures tachycardia detection zones, detection duration, antitachycardia pacing (ATP), shock energy, supraventricular tachycardia (SVT) discriminators, bradycardia pacing, and oversensing rejection algorithms. Its primary objective is prompt termination of sustained ventricular arrhythmias while minimizing inappropriate shocks, avoidable therapies, and unnecessary right ventricular pacing. Because identical clinical principles translate differently across manufacturers, randomized trial evidence anchors standardized zone cutoffs and prolonged detection defaults.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
|---|---|---|---|
| Bradycardia pacing mode | • Single-chamber: VVI 40 bpm<br>• Dual-chamber: DDD with RV-pacing minimization<br>• CRT-D: DDD with or without rate response, BiV pacing >=98% | • Avoid AV intervals >250-300 ms<br>• After AF + AVJ ablation: 80-90 bpm for 1-2 mo ([[sources/icd-programming-hrs-2015\|HRS 2015]])<br>• Manufacturer minimization names differ ([[sources/icd-programming-hrs-2019\|HRS 2019]]) | Consensus (HRS 2015/2019; 32 balloted recommendations) |
| Tachycardia detection (no VT history) | • Prolonged detection (30/40 intervals or equivalent delay) and VF zone >=200 bpm for primary prevention<br>• Optional monitor zone | • Delayed-therapy vs single high-rate strategy across manufacturers ([[sources/icd-programming-hrs-2019\|HRS 2019]])<br>• [[sources/Reduction-Inappropriate-Therapy-NEJM-2012\|MADIT-RIT]] tested >=200 bpm vs 60 s/12 s/2.5 s delayed arms | High-certainty RCT anchor (MADIT-RIT); HRS consensus |
| Known VT and SVT discrimination | • Program VT zone 10-20 bpm below clinical VT rate<br>• Enable SVT discriminators with upper limit ~230 bpm | • Medtronic and Abbott switch FVT OFF and use ATP during charging<br>• Discriminators not required in complete heart block<br>• Dual-chamber not superior to single-chamber for most patients | Consensus (HRS 2015/2019) |
| Tachycardia therapy | • ATP first for all VT including fast VT (188-250 bpm), shocks as backup<br>• At least 1 burst of 8 pulses at ~88% VT CL with 10 ms decrement | • Up to 2 ATP bursts recommended (limited yield beyond 2)<br>• ATP during capacitor charging in VF zone where available | Consensus (HRS 2015/2019) |
| Oversensing rejection and S-ICD | • Turn ON lead-integrity alerts, T-wave oversensing filters, and lead-noise rejection<br>• S-ICD uses dual-zone programming | Boston Scientific S-ICD translation: conditional zone >=200 bpm, shock zone >=230 bpm, post-shock pacing considered ON ([[sources/icd-programming-hrs-2019\|HRS 2019]]) | Consensus (HRS 2015/2019) |
| Defibrillation threshold testing (DFT) | • Omit routine DFT for standard left-sided transvenous implants with verified lead position<br>• Full-output shocks unless DFT-guided | • Remains reasonable for S-ICD, right-sided implants, HCM, channelopathies, or uncertain systems<br>• Contraindicated with intracardiac thrombus, unanticoagulated AF (<3 wk), or instability | Consensus (HRS 2015/2019; SIMPLE/NORDIC-ICD) |

## Detailed Discussion

### The Four Core Programming Domains

| Domain | Default Strategy | Key Mechanistic Rationale |
|---|---|---|
| Bradycardia pacing | • Single-chamber: VVI 40 bpm<br>• Dual-chamber: DDD with pacing minimization (MVP, VIP, IRS Plus/OPT, RYTHMIQ, AV Search+, SafeR)<br>• CRT-D: DDD with AV/VV optimization (BiV >=98%) | DAVID showed DDDR-70 worsened HF and death vs VVI-40 via RV pacing; MADIT-CRT showed no CRT gain <90% BiV pacing (+6% HF/death drop per 1%) ([[sources/icd-programming-hrs-2015\|HRS 2015]], rating: high) |
| Tachycardia detection | Prolonged detection (30/40 intervals or time delay) with VF >=200 bpm in primary prevention; VT OFF or monitor-only without VT history | SVT/VT rates overlap most at 181-213 bpm; prolonged detection allows self-terminating NSVT and SVT to resolve before therapy ([[sources/icd-programming-hrs-2019\|HRS 2019]], rating: high) |
| Tachycardia therapy | ATP first (8 pulses, ~88% VT CL, 10 ms scan decrement, up to 2 bursts); ATP during charging in VF zone; shocks backup | PainFREE Rx II cut shocks 71% for fast VT (188-250 bpm); second burst raised success from 64% to 83%; burst beat ramp (PITAGORA ICD); 8 pulses matched 15 (ADVANCE-D) |
| Defibrillation testing | Omit routinely for left-sided transvenous ICD (R-wave >=5-7 mV); prefer anodal shock polarity | SIMPLE (n=2,500) and NORDIC-ICD (n=1,077) established noninferiority without DFT; cathodal polarity predicted failure (MODALITY OR 2.37, 95% CI 1.12-5.03) |

- **Post-AV junction ablation safety:** Program minimum pacing rate to 80-90 bpm for the first 1-2 months after AVJ ablation for AF to prevent bradycardia-dependent QT prolongation and sudden death ([[sources/icd-programming-hrs-2015|HRS 2015]], rating: high).
- **Why shocks are minimized:** Appropriate shocks carried a 5-fold and inappropriate shocks a 2-fold mortality increase in SCD-HeFT; mortality after a first shock is ~10% within days, ~25% at 1 year, and ~40% at 2 years, largely from progressive HF ([[sources/icd-programming-hrs-2015|HRS 2015]]).

### Evidence Base: MADIT-RIT and Prolonged Detection Trials

[[sources/Reduction-Inappropriate-Therapy-NEJM-2012|MADIT-RIT]] (rating: high; n=1,500 primary-prevention dual-chamber ICD/CRT-D recipients in sinus rhythm, 98 centers, mean age 63 yr, mean LVEF 26%, mean follow-up 1.4 yr) randomized patients 1:1:1 to conventional therapy (170-199 bpm after 2.5 s; >=200 bpm after 1.0 s), high-rate therapy (monitor 170-199 bpm; therapy >=200 bpm after 2.5 s), or delayed therapy (60 s at 170-199 bpm; 12 s at 200-249 bpm; 2.5 s at >=250 bpm).

| MADIT-RIT End Point | Conventional (N=514) | High-Rate (N=500) | Delayed (N=486) | High-Rate vs Conv HR (95% CI); P | Delayed vs Conv HR (95% CI); P |
|---|---|---|---|---|---|
| First inappropriate therapy (crude) | 105 (20%) | 21 (4%) | 26 (5%) | 0.21 (0.13-0.34); <0.001 (ARD -16.2 pp, NNT ~6) | 0.24 (0.15-0.40); <0.001 (ARD -15.1 pp, NNT ~7) |
| First inappropriate therapy (2.5-yr KM) | 29% | 6% | 6% | Derived ARD -23 pp (NNT ~4.3) | Derived ARD -23 pp (NNT ~4.3) |
| All-cause death (crude) | 34 (6.6%) | 16 (3.2%) | 21 (4.3%) | 0.45 (0.24-0.85); 0.01 (ARD -3.4 pp, NNT ~29) | 0.56 (0.30-1.02); 0.06 |
| All-cause death (2.5-yr KM) | 12% | 5% | 9% | Derived ARD -7 pp | Derived ARD -3 pp (NS) |
| First syncope episode | 23 (4.5%) | 22 (4.4%) | 22 (4.5%) | 1.32 (0.71-2.47); 0.39 | 1.09 (0.58-2.05); 0.80 |
| Cumulative inappropriate shock energy | 3,714 J | 868 J (-77%) | 1,698 J (-54%) | P=0.01 | P=0.03 |

- **Therapy mechanisms in MADIT-RIT:** Regular SVT caused 73% of first inappropriate ATP and 55% of first inappropriate shocks, while AF caused 19% and 36%, respectively. Total appropriate therapies also fell sharply (517 vs 185 and 196; P<0.001), indicating conventional programming prematurely treated self-terminating NSVT ([[sources/Reduction-Inappropriate-Therapy-NEJM-2012|MADIT-RIT]], rating: high).
- **Broader detection-duration consensus:** Across ~7,000 patients in PREPARE, RELEVANT, MADIT-RIT, ADVANCE III, and PROVIDE, prolonged detection achieved a 50% reduction in inappropriate shocks and 30% lower all-cause mortality in meta-analysis without increasing syncope ([[sources/icd-programming-hrs-2015|HRS 2015]], rating: high).

### Manufacturer-Specific Translations (HRS 2019 Appendix B)

The 2019 update corrected Appendix B translations that had generated adverse outcomes, preserving the 32 underlying recommendations ([[sources/icd-programming-hrs-2019|HRS 2019]], rating: high).

| Manufacturer | VF / High-Rate Zone | VT Zone (Known VT) / FVT | ATP Scheme | SVT Discrimination |
|---|---|---|---|---|
| Medtronic | 30/40 intervals at 188 bpm | VT OFF if no history; 24 intervals 10-20 bpm below VT; FVT OFF | >=1 burst at 88% VT CL, 10 ms decrement | Wavelet + PR Logic; limit 260 ms (230 bpm) |
| Abbott | 30 intervals at 240/250 bpm | VT2 30 intervals at 187 bpm; FVT OFF | ATP while charging at 85% VT CL | Far-field morphology (90%, 3/10); limit 230 bpm |
| BIOTRONIK | 30/40 intervals at 231 bpm | VT2 30 intervals at 188 bpm | ATP one-shot at 88% CL | MorphMatch ON; SMART (dual-chamber) |
| Boston Scientific | 8/10 + 5 s at 250 bpm (delayed) or 8/10 + 2.5 s at 200 bpm (high-rate) | Per clinical VT rate | ATP-1 scan >=1 burst at 84% coupling interval | RhythmID; S-ICD: conditional >=200, shock >=230 bpm |
| MicroPort | >255 bpm (20 cycles, 6/8 majority) | FVT 230 bpm; VT 185 bpm | Burst/scan at 85%, 8 beats | PARAD+ |

### SVT Discriminators, Oversensing Rejection, and S-ICD Constraints

- **Discriminator architecture:** Single-chamber devices rely on morphology (Wavelet, far-field morphology, MorphMatch); dual-chamber devices add AV association logic (PR Logic, SMART, PARAD+, RhythmID) plus stability and onset, with an upper SVT limit ~230 bpm ([[sources/icd-programming-hrs-2019|HRS 2019]], rating: high). Duration safety-net overrides should be OFF or >=5-10 min ([[sources/icd-programming-hrs-2015|HRS 2015]]).
- **Oversensing rejection:** Enable lead-integrity alerts, T-wave oversensing filters, and RV lead-noise discrimination to target non-SVT inappropriate shocks ([[sources/icd-programming-hrs-2019|HRS 2019]]).
- **Subcutaneous ICD:** Cannot deliver ATP or chronic bradycardia pacing; uses morphology plus rate discrimination across conditional (>=200 bpm) and shock (>=230 bpm) zones with fixed 80 J shocks and 18/24 nonprogrammable detection ([[sources/icd-programming-hrs-2015|HRS 2015]]; [[sources/icd-programming-hrs-2019|HRS 2019]]). See [[entities/S-ICD-and-EV-ICD]].

### Relationship to Clinical Outcomes and Pacing-Induced Cardiomyopathy

- **Avoidable RV pacing causes cardiomyopathy:** Minimizing RV pacing in dual-chamber ICDs directly mitigates [[concepts/Pacing-Induced-Cardiomyopathy]] ([[sources/pacing-induced-cmp-hrs-2014|Khurshid 2014]], rating: medium).
- **Therapy classification:** Appropriate (sustained VA), inappropriate (SVT, oversensing, noise), avoidable (self-terminating VA or ATP-susceptible VT treated by shock), and phantom shocks (~5% of patients) guide follow-up reprogramming ([[sources/icd-programming-hrs-2015|HRS 2015]]).

## Other Subtopics & Evidences

- **Investigational ATP delivery sites (preclinical canine models):** ATP site is fixed by lead position, not programmable, and bears on emerging conduction-system defibrillation leads.
  - **His-bundle ATP:** In a canine ischemia-reperfusion model, termination matched RV apical ATP (23 vs 25 of 64 trials) with fewer VT accelerations (6 vs 14, P=0.05), fewer degenerations to VF (1 vs 7, P=0.02), and less incomplete epicardial capture (25% vs 43%, P=0.05) ([[sources/his-atp-vt-jce-2023|JCE 2023]], rating: medium).
  - **Left bundle branch area ATP:** In the same model, LBBA ATP outperformed RV ATP (70.2% vs 47.3%, RR 1.44) without added safety penalty ([[sources/lbbap-atp-jaccep-2026|JACC EP 2026]], rating: medium).
- **Amiodarone interaction:** Slows VT cycle length into SVT zones, requiring lower VT detection cutoffs ([[sources/icd-programming-hrs-2015|HRS 2015]]).

## Knowledge Gaps

- **MADIT-RIT limitations:** Only 71 deaths occurred, leaving the mortality-reduction mechanism hypothesis-generating; no direct comparison ran between high-rate and delayed arms; only Boston Scientific dual-chamber/CRT-D devices in sinus rhythm (no permanent AF) were enrolled; delayed-arm programming deviations reached 16.5% (vs 8.6% high-rate, 9.9% conventional); follow-up averaged 1.4 yr with 11.2% withdrawal/loss ([[sources/Reduction-Inappropriate-Therapy-NEJM-2012|MADIT-RIT]]).
- **Cross-manufacturer transferability:** Appendix B settings are approximations without new outcome RCTs validating the 2019 revisions ([[sources/icd-programming-hrs-2019|HRS 2019]]).
- **Optimal high-rate threshold:** No head-to-head RCT compares 200 bpm (Boston Scientific high-rate) vs >255 bpm (MicroPort) ([[sources/icd-programming-hrs-2019|HRS 2019]]).
- **Rapid device innovation outpaces consensus:** Conduction-system pacing, leadless pacemakers, and extravascular ICDs lack dedicated programming consensus updates ([[sources/icd-programming-hrs-2019|HRS 2019]]).
- **Thinner S-ICD evidence:** S-ICD zone cutoffs rest on registry and manufacturer data rather than randomized zone comparisons ([[sources/icd-programming-hrs-2019|HRS 2019]]).
- **No human data on non-RV ATP:** His-bundle and LBBA ATP findings derive exclusively from one small canine ischemia-reperfusion model ([[sources/his-atp-vt-jce-2023|JCE 2023]]; [[sources/lbbap-atp-jaccep-2026|JACC EP 2026]]).

## Related Topics & Sources

### Related Topics
- [[entities/ICD]]: device indications, lead technology, and master hub
- [[entities/S-ICD-and-EV-ICD]]: non-transvenous programming and sensing constraints
- [[concepts/Sudden-Cardiac-Death]]: clinical outcome prevented
- [[concepts/Pacing-Induced-Cardiomyopathy]]: rationale for minimizing RV pacing
- [[concepts/Antiarrhythmic-Drugs]]: drug effects on VT rate and detection zones
- [[concepts/SVT-Management]]: dominant trigger of inappropriate therapies
- [[entities/Heart-Failure]]: CRT-D optimization integrated in the same generator

### Sources
- [[sources/Reduction-Inappropriate-Therapy-NEJM-2012]]
- [[sources/icd-programming-hrs-2015]]
- [[sources/icd-programming-hrs-2019]]
- [[sources/pacing-induced-cmp-hrs-2014]]
- [[sources/his-atp-vt-jce-2023]]
- [[sources/lbbap-atp-jaccep-2026]]
