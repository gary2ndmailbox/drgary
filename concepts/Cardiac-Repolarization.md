---
dg-publish: true
title: "Cardiac Repolarization"
tags: [cardiac-electrophysiology, long-qt-syndrome, short-qt-syndrome, channelopathies, arrhythmia]
last_updated: 2026-12-26
aliases: ["Ventricular Repolarization", "Repolarization", "QT Interval", "T-Wave Physiology"]
summary: "Cardiac repolarization restores the cardiomyocyte resting membrane potential via outward K⁺ currents (IKs, IKr, IK1) overcoming residual inward currents (ICa,L, INaLate); regional gradients generate the ECG T-wave, while depleted repolarization reserve and dispersion drive EADs, R-from-T, and torsades de pointes."
---

# Cardiac Repolarization

## Introduction

Cardiac repolarization is the restoration of the cardiomyocyte resting membrane potential following depolarization, driven by outward K⁺ currents (*I*Ks, *I*Kr, *I*K1) overcoming residual inward Ca²⁺ and Na⁺ currents during action potential phases 2 and 3. On the surface ECG, ventricular repolarization manifests as the T-wave and its duration is approximated by the QT interval. Perturbations of repolarizing currents or activation sequence generate primary or secondary ST-T abnormalities and substrates for torsades de pointes (TdP).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| QT measurement and normal limits (AHA/ACCF/HRS 2009) | • Measure QT in the lead showing the longest interval (usually V2 or V3); discard if >40 ms longer than adjacent leads<br>• Use aVR/aVL or the tangent method on the T downslope when T and U waves merge<br>• Normal limits: prolonged QT women ≥460 ms, men >450 ms; short QT ≤390 ms both sexes ([[sources/ecg-sttu-aha-2009\|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high) | • AHA thresholds use linear-regression correction and are not interchangeable with Bazett-derived Schwartz Score cutoffs (QTc ≥480 ms)<br>• SQTS syndrome diagnosis requires stricter cutoffs (QTc ≤340 ms, or ≤360 ms with clinical/family criteria) ([[sources/repolarisation-jaccep-2023\|JACC EP Repolarization Review 2023]], rating: high) | Scientific statement / consensus standardization; no formal COR/LOE |
| Heart-rate and QRS correction | • Prefer linear regression functions over Bazett's formula for QT rate correction<br>• Avoid QT correction when RR variability is high (such as AF) or T-wave end is unreliable<br>• Adjust for prolonged QRS using covariates or the JT interval (QT minus QRS) with JT-specific norms ([[sources/ecg-sttu-aha-2009\|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high) | • Bazett (QT/√RR) retains residual positive correlation (r = 0.32) and over-corrects at fast rates<br>• Fridericia (QT/∛RR) leaves negative residual (r = −0.26 to −0.32), yet Bazett remains widely embedded in LQTS guidelines | Scientific statement recommendation; no formal COR/LOE |
| QT dispersion and T-wave parameters | • Do not report QT dispersion routinely on clinical ECGs<br>• Classify ST-T abnormalities explicitly as primary (repolarization) vs secondary (depolarization) in automated reports ([[sources/ecg-sttu-aha-2009\|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high) | • Lead-to-lead QT differences reflect T-loop morphology and measurement artifact rather than localized heterogeneity<br>• Tpeak-to-Tend (TpTe) distinguishes LQTS carriers and subtypes but lacks sensitivity to separate symptomatic from asymptomatic patients ([[sources/repolarisation-jaccep-2023\|JACC EP Repolarization Review 2023]], rating: high) | Scientific statement recommendation; no formal COR/LOE |
| Arrhythmia risk and genetic framework | • Frame drug-induced and congenital TdP risk around repolarization reserve (multiple redundant currents plus modifiers)<br>• Recognize only *KCNQ1*, *KCNH2*, and *SCN5A* as ClinGen definitive for isolated AD LQTS, and *KCNH2* as definitive for SQTS ([[sources/repolarisation-jaccep-2023\|JACC EP Repolarization Review 2023]], rating: high) | • Unlike LQTS, QTc shortening severity does not correlate with arrhythmia risk in SQTS<br>• AI-based ECG models detect concealed LQTS (AUC 0.741) but remain investigational | Expert review and ClinGen curation; no formal COR/LOE |

## Detailed Discussion

### Ionic Balance, Regional Heterogeneity, and T-Wave Morphology

Ventricular repolarization reflects the net competition between outward K⁺ currents (*I*Ks/*KCNQ1*, *I*Kr/*KCNH2*, *I*K1/*KCNJ2*) and inward depolarizing currents (*I*Ca,L/*CACNA1C*, *I*NaLate/*SCN5A*) ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high). Spatial variation in ion channel density across subepicardium versus subendocardium, RV versus LV, and base versus apex generates action potential duration (APD) gradients that produce the surface T-wave. Consequently, T-wave morphology (not only QT duration) encodes the underlying channelopathy genotype:

| Gene / Current | Regional Expression and Rate Kinetics | Trigger and T-Wave Signature |
| --- | --- | --- |
| *KCNQ1* / *I*Ks (LQT1) | • Higher in subepicardium and RV<br>• Minimal at resting heart rates; dominant at fast rates via β-adrenergic PKA/Yotiao activation | • Exercise and swimming unmask QT prolongation<br>• Loss of subepicardial-to-subendocardial gradient; mild QT prolongation at rest |
| *KCNH2* / *I*Kr (LQT2) | • Relatively large at low heart rates<br>• RV compensates with higher *I*Ks, leaving LV disproportionately prolonged | • Auditory triggers; female predominance post-puberty<br>• Bifid T-wave from exaggerated LV-to-RV gradient; most drug-susceptible LQTS gene |
| *SCN5A* / *I*NaLate (LQT3) | • Persistent late Na⁺ influx across phase 2 plateau<br>• Prominent at slow heart rates | • Sleep and bradycardia triggers<br>• Prolonged ST segment with delayed T-wave onset |
| Short QT (*KCNH2*, *KCNQ1*, *KCNJ2*, *SLC4A3*) | • Gain of *I*Kr/*I*Ks/*I*K1 abbreviates plateau and accelerates phase 3<br>• ClinGen: *KCNH2* definitive; *KCNQ1*/*KCNJ2*/*SLC4A3* strong to moderate | • Short or absent ST segment; tall asymmetrical T-waves; prolonged TpTe<br>• Symptomatic patients show shorter J-point-to-Tpeak and higher TpTe/QTc ratio |

Transmural dispersion of repolarization (TDR) arises largely because midmyocardial M-cells carry the lowest *I*Ks density and prolong disproportionately at slow rates ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). Note that electrotonic coupling attenuates baseline dispersion in intact hearts compared with wedge preparations, but disease or drug blockade uncouples tissue and amplifies TDR.

### ECG Parameters of Repolarization

Clinical evaluation integrates interval measurement, rate/QRS adjustment, and waveform morphology ([[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high; [[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high):

- **QT and QTc interval:** Use the lead with the longest QT (usually V2 or V3); reject values >40 ms longer than adjacent leads. When T and U waves overlap, measure in leads lacking U waves (aVR or aVL) or apply the tangent method. Linear regression correction is recommended over Bazett (QT/√RR; r = 0.32 residual) and Fridericia (QT/∛RR; r = −0.26 to −0.32 residual); Bazett remains ubiquitous in practice and underpins LQTS scoring systems.
- **JT interval:** In wide QRS conduction delay (such as bundle branch block), adjust QT using QRS covariates or calculate the JT interval (QT minus QRS) interpreted against JT-specific standards.
- **QT dispersion:** Explicitly not recommended for routine ECG reporting because lead-to-lead variation primarily reflects T-loop morphology and measurement error.
- **Tpeak-to-Tend (TpTe):** Approximates transmural dispersion of repolarization; differentiates LQTS mutation carriers from controls and distinguishes subtypes, but cannot reliably separate symptomatic from asymptomatic LQTS patients.
- **T-wave morphology and AI:** Subtle shape abnormalities independently predict arrhythmic events in low- and moderate-risk cohorts. Because up to 40% of LQTS patients have QTc <450 ms, deep neural networks (Aufiero et al. 2022) identify concealed LQTS at AUC 0.741, with input occlusion localizing to predicted *I*Kr-inhibition T-wave footprints.
- **Microvolt T-wave alternans and U waves:** Beat-to-beat T-wave alternation (provoked by exercise, stress, or pacing) marks latent repolarization instability. Normal U waves follow the T wave by >150 ms in V2 to V3 (amplitude ~0.33 mV, or ~11% of T amplitude; present in 90% when HR <65 bpm); apparent U-wave enlargement in hypokalemia (K⁺ <2.7 mmol/L) reflects T-U fusion rather than true U-wave growth, while inverted U waves in V2 to V5 are abnormal.

### Arrhythmogenesis: Triggers, Substrate, and Torsades de Pointes

Repolarization disorders produce arrhythmias through distinct cellular triggers acting on spatially heterogeneous substrates ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high; [[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high).

| Mechanism | Electrophysiologic Trigger / Substrate | Key Quantitative / Clinical Context |
| --- | --- | --- |
| Early afterdepolarizations (EADs) | • Prolonged APD permits *I*Ca,L reactivation (slow rates) or SR Ca²⁺ release driving forward NCX (fast rates)<br>• Phase 2 or 3 depolarizing deflection | • ~70 synchronized cardiomyocytes trigger propagation in a 1D fiber<br>• ~700,000 synchronized cells required in 3D tissue to propagate to an ectopic beat |
| Delayed afterdepolarizations (DADs) | • Intracellular Ca²⁺ overload triggers diastolic SR Ca²⁺ sparks/waves and forward NCX current<br>• Occurs once depolarizing current overcomes *I*K1 | Driven by HF, chronic AF, ischemia, catecholamines, digitalis, and CPVT (*RYR2*/*CASQ2*) |
| R-from-T phenomenon | • Spontaneous wavefront arising at steep borders between long- and short-repolarization regions<br>• Distinct from classic EADs | Proposed alternative LQTS trigger; relative human contribution remains unresolved |
| SQTS Ca²⁺-APD mismatch | • Shortened APD outpaces Ca²⁺ transient decay<br>• Elevated late-AP intracellular Ca²⁺ drives reverse-mode NCX afterdepolarizations | • Tracked clinically by a negative electromechanical (EM) window (electrical QT exceeding mechanical systole)<br>• Abbreviated ERP also facilitates functional reentry |
| TdP focal-to-reentrant transition | • Initiated by focal beats in long-repolarization regions<br>• Multiple focal beats shorten APD locally more than surrounding tissue, reversing the gradient | Establishes unidirectional block and transitions from focal initiation to functional reentry |
| Post-repolarization refractoriness | Acute ischemia extends ERP beyond full phase 3 repolarization | Dissociates T-wave duration from true refractoriness heterogeneity |

### Repolarization Reserve, Sex, Autonomics, Temperature, and Electrolytes

**Repolarization reserve (Roden 1998).** Redundant currents (*I*Kr, *I*Ks, *I*K1, *I*NaLate) buffer repolarization stability ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high). When one mechanism is silently weakened by a latent LQTS variant or low-frequency modifier, an *I*Kr-blocking drug depletes remaining reserve and unmasks QT prolongation and TdP. Approximately 10 to 20% of drug-induced TdP cases carry LQTS variants; *KCNE1* p.Asp85Asn (MAF ~1%, European) adds 7.42 ms/allele and modulates severity in Finnish LQT1 families as well as drug-induced TdP cohorts.

| Modifying Factor | Ionic Mechanism | Net Repolarization Effect |
| --- | --- | --- |
| Female sex / estradiol | • Lower *I*to, *I*K1, *I*Kr, *I*Ks expression<br>• Estradiol suppresses *I*Kr and increases *I*Ca,L | • Longer baseline QTc and reduced reserve<br>• Higher drug-induced TdP risk |
| Male sex / testosterone / progesterone | • Testosterone increases *I*Kr, *I*Ks, and SERCA<br>• Progesterone increases *I*Ks | • Shorter QTc in males<br>• Pregnancy-associated protection in LQT1 ([[sources/membrane-potential-physrev-2021\|Physiol Rev Ion Channels 2021]], rating: very high) |
| Autonomic tone | • β-adrenergic stimulation enhances *I*Ks (PKA/Yotiao) and *I*Ca,L<br>• Abrupt heart-rate shifts alter *I*Kr/*I*Ks balance | • Protects healthy myocardium by rate-adapting APD<br>• Triggers LQT1 (exercise) and LQT2 (startle) when *I*Ks or *I*Kr fails |
| Hypokalemia / hypomagnesemia | • Low K⁺ accelerates *I*Kr inactivation and lowers *I*K1 (plus Na⁺/K⁺-ATPase inhibition)<br>• Low Mg²⁺ reduces Ca²⁺ antagonism, enhancing *I*Ca,L | Prolongs APD/QT, produces T-U fusion, and markedly elevates EAD and TdP risk |
| Hyperkalemia / hypercalcemia / acidosis | Accelerated phase 2/3 slope or shortened plateau | Causes acquired QTc shortening (alongside severe hyperkalemic phase 0 slowing) ([[sources/repolarisation-jaccep-2023\|JACC EP Repolarization Review 2023]], rating: high) |
| Temperature shifts / hypothermia | Alters ion-channel gating kinetics; primary ST-T modulator (AHA 2009) | Hypothermia listed among acquired SQTS precipitants alongside acidosis, hypercalcemia, hyperkalemia, and cardioversion |
| Drug effects and diabetes | • *I*Kr blockade (antiarrhythmics, antimicrobials, SSRIs, antipsychotics); rufinamide shortens QTc<br>• Reduced insulin-mediated PI3K signaling in diabetes | Depletes reserve to provoke drug-induced LQTS; rare acquired SQTS with rufinamide or carnitine deficiency |

### Primary Versus Secondary ST-T Changes and Cardiac Memory

Distinguishing primary from secondary repolarization changes anchors bedside ECG interpretation ([[sources/STT-mechanism-ACA-2026|Ann Card Anaesth ST-T Review 2026]], rating: medium; [[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high):

- **Primary ST-T changes (normal QRS):** Arise from direct AP repolarization alterations without changed depolarization order. Causes include myocardial ischemia, myocarditis, electrolyte abnormalities (K⁺, Ca²⁺), tachycardia, catecholamines, sympathetic activation, hyperventilation, temperature changes, body position, and drugs.
- **Secondary ST-T changes (abnormal QRS):** Arise from altered depolarization sequence (LBBB, RBBB, LVH, ventricular pre-excitation, PVCs, paced rhythms). Slow abnormal endocardium-to-epicardium activation causes the subendocardium to repolarize first, reversing the repolarization gradient and yielding ST-T vectors discordant to the QRS. Primary and secondary changes can coexist (for example, LVH).
- **Cardiac memory exception:** Unlike brief secondary changes after isolated ectopy, prolonged pacing or intermittent abnormal activation induces persistent T-wave changes lasting hours to days after normal activation resumes (see [[concepts/Cardiac-Memory]]). In canine subepicardial and subendocardial slabs, Geller and Rosen reproduced memory differentially and showed a pacing-induced reduction in the epicardial phase 1 notch (abolished by 4-aminopyridine, unaffected by lidocaine) keeping the transmural gradient reversed ([[sources/Cardiac-Memory-JACC-1993|Geller & Rosen Circulation 1993]], rating: medium).
- **Ischemic injury current mechanism:** Partial depolarization creates resting voltage gradients between ischemic and normal myocardium during the TP/PQ interval. In subendocardial ischemia, baseline elevation makes the phase 2 ST segment appear depressed; in transmural ischemia, baseline depression makes ST appear elevated ([[sources/STT-mechanism-ACA-2026|Ann Card Anaesth ST-T Review 2026]], rating: medium).

## Other Subtopics & Evidences

### Common Genetic Variants, Heritability, and Polygenic Risk

Population QT interval heritability ranges from 25 to 50% ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high). A 2022 multiancestry GWAS meta-analysis (n = 252,977) identified 176 independent QT-SNPs (114 novel; 62 of 68 prior loci replicated), each conferring small effects (<1 to 2 ms/allele) near both known LQTS/SQTS genes and novel loci, plus a male-specific X-chromosome locus linked to testis expression. Genome-wide genetic correlation links common QT biology directly with congenital LQTS. In Lahrouchi et al. 2020 (1,656 LQTS cases vs 9,890 controls), common SNPs explained ~15% of LQTS susceptibility variance, with higher polygenic risk scores (PRS) in genotype-negative than genotype-positive LQTS. Additional cohorts show a 60-SNP PRS predicts drug-induced TdP and QTc responses to dofetilide, quinidine, and ranolazine, while UK Biobank data (n = 130,000) found >75% of deleterious *KCNQ1* or *KCNH2* carriers had QTc <480 ms, emphasizing incomplete penetrance. See [[concepts/Polygenic-Risk-Score]] for clinical details.

## Knowledge Gaps

- **Injury current model completeness:** Although diastolic TP/PQ baseline shift dominates teaching, quantitative accuracy in human ischemia is debated, with competing systolic injury current models proposing ST shift during depolarization rather than rest ([[sources/STT-mechanism-ACA-2026|Ann Card Anaesth ST-T Review 2026]], rating: medium).
- **T-wave fails as refractoriness surrogate in ischemia:** Acute ischemic post-repolarization refractoriness decouples ERP from APD, undermining surface ECG repolarization metrics during acute coronary syndromes ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high).
- **EADs versus R-from-T contribution:** The relative dominance of classic EADs versus R-from-T wavefronts in intact human LQTS (beyond ex vivo and in silico models) remains unresolved.
- **Electromechanical window direction paradox:** Intuitively, longer mechanical relative to electrical systole (positive EM window) should protect; empirically, a decreased or negative EM window predicts arrhythmias, implicating incompletely understood stretch-activated channels.
- **SQTS risk stratification gap:** Unlike LQTS, QTc shortening severity fails to predict SQTS arrhythmia risk, and no validated equivalent of the Schwartz Score or LQTS 1-2-3 calculator exists; common-variant GWAS data in SQTS are absent.
- **Bazett persistence versus AHA/ACCF/HRS 2009 guidance:** AHA/ACCF/HRS 2009 recommends linear regression over Bazett (residual r = 0.32), yet Bazett-derived QTc thresholds (such as Schwartz Score ≥480 ms) still anchor clinical LQTS diagnosis, creating non-interchangeable reference limits (women ≥460 ms, men >450 ms by linear regression) ([[sources/ecg-sttu-aha-2009|AHA/ACCF/HRS 2009 ECG Part IV]], rating: high).

## Related Topics & Sources

### Related Topics

- [[concepts/Cardiac-Action-Potential]]: five-phase ionic architecture driving repolarization currents
- [[concepts/Cardiac-Refractoriness]]: post-repolarization refractoriness and dispersion enabling reentry
- [[concepts/Torsades-de-Pointes]]: EAD-triggered focal-to-reentrant polymorphic ventricular tachycardia
- [[concepts/Channelopathies]]: ClinGen gene curation across LQTS, SQTS, and Brugada syndrome
- [[concepts/Polygenic-Risk-Score]]: common QT-SNP modulation of congenital and drug-induced LQTS
- [[concepts/Drug-Induced-Arrhythmia]]: *I*Kr blockade, repolarization reserve depletion, and TdP prevention
- [[concepts/ST-T-Changes]]: primary versus secondary ECG waveforms and ischemic injury currents
- [[concepts/Cardiac-Memory]]: persistent secondary T-wave changes mediated by epicardial phase 1 notch remodeling
- [[concepts/Channelopathies|Sex Differences in Channelopathies]]: hormonal modulation of *I*Kr, *I*Ks, *I*to, and arrhythmia risk
- [[entities/Long-QT-Syndrome]]: diagnostic criteria, Schwartz Score, and genotype-specific management
- [[entities/Short-QT-Syndrome]]: abbreviated repolarization, ECG signatures, and risk stratification
- [[entities/Brugada-Syndrome]]: *CACNA1C*/*CACNB2* overlap phenotype with short QTc
- [[entities/SCN5A]]: *I*NaLate gain-of-function driving LQT3 delayed T-wave onset
- [[entities/Long-QT-Syndrome|KCNQ1]]: *I*Ks loss-of-function driving exercise-triggered LQT1
- [[entities/Long-QT-Syndrome|KCNH2]]: *I*Kr loss-of-function driving LQT2 bifid T-waves and drug-induced TdP
- [[entities/Andersen-Tawil-Syndrome|KCNJ2]]: *I*K1 subunit linked to Andersen-Tawil syndrome (LQT7) and SQT3

### Sources

- [[sources/repolarisation-jaccep-2023|2023 JACC EP Cardiac Repolarization Review]]
- [[sources/ecg-sttu-aha-2009|2009 AHA/ACCF/HRS ECG Standardization Part IV]]
- [[sources/STT-mechanism-ACA-2026|2026 Ann Card Anaesth ST-T Mechanisms Review]]
- [[sources/Cardiac-Memory-JACC-1993|1993 Circulation Geller & Rosen Cardiac Memory Study]]
- [[sources/membrane-potential-physrev-2021|2021 Physiological Reviews Ion Channels Review]]
