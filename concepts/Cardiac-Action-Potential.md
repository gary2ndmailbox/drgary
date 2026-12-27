---
dg-publish: true
title: "Cardiac Action Potential"
tags: [cardiac-electrophysiology, channelopathies, ion-channels, action-potential]
last_updated: 2026-12-26
aliases: ["Cardiac AP", "Action Potential", "Myocardial Action Potential"]
summary: "The cardiac action potential is the coordinated five-phase sequence of transmembrane voltage changes across cardiomyocytes driven by voltage-gated ion channels, exchangers, and pumps, governing excitation-contraction coupling, regional ECG morphology, pharmacologic targets, and arrhythmogenesis."
---

# Cardiac Action Potential

## Introduction

The cardiac action potential (AP) is the five-phase sequence of voltage changes across the cardiomyocyte membrane driven by coordinated opening and closing of ion channels, exchangers, and pumps. It governs the timing of electrical excitation, mechanical contraction, and relaxation throughout the heart. Regional heterogeneity in ionic currents shapes normal ECG waveforms, determines responses to antiarrhythmic drugs, and underlies inherited and acquired arrhythmias.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Canonical phase framework | • Define five sequential phases (0 to 4) for working atrial, Purkinje, and ventricular myocardium<br>• Contrast fast-response Nav1.5-driven APs with slow-response *I*Ca,L-driven nodal APs ([[sources/membrane-potential-physrev-2021\|Physiol Rev Ion Channels 2021]], rating: very high) | • No single universal cardiac AP exists across chambers, layers, or species<br>• Rodent ventricular APs are triangular (~50 to 100 ms) without a human-like plateau or functional *I*Kr/*I*Ks | Physiological consensus standard; no formal COR/LOE |
| Channelopathy mechanism mapping | • Map loss-of-function (LOF) vs gain-of-function (GOF) variants directly to AP phases before choosing therapy<br>• Example: *SCN5A* GOF prolongs phase 2 (LQT3), whereas *SCN5A* LOF reduces phase 0 *I*Na (Brugada syndrome) ([[sources/channelopathies-jaha-2025\|JAHA Channelopathies Review 2025]], rating: high) | • Brugada pathophysiology remains debated between phase 1 *I*to repolarization and RVOT *I*Na depolarization hypotheses<br>• Variant of uncertain significance (VUS) interpretation in *SCN5A* carries opposite therapeutic risks | Expert consensus framework; no formal COR/LOE |
| Safety pharmacology and drug testing | • Evaluate drug cardiotoxicity via human hERG (*I*Kr) block and integrated multi-channel modeling under the CiPA initiative<br>• Prefer human-relevant models over rodent data alone for repolarization risk ([[sources/membrane-potential-physrev-2021\|Physiol Rev Ion Channels 2021]], rating: very high) | • Conventional single-channel hERG screening overlooks multi-channel compensators such as *I*NaLate or *I*Ca,L block<br>• Dog models carry larger *I*K1 than humans, blunting drug-induced APD prolongation | Regulatory/scientific consensus framework; no formal COR/LOE |
| Electrolyte and ischemia interpretation | • Recognize *I*K,ATP activation, Na⁺/K⁺-ATPase failure, and K⁺-dependent RMP shifts as cellular drivers of acute ST-T changes<br>• Distinguish hyperkalemic partial depolarization from hypokalemic *I*Kr inhibition and hyperpolarization ([[sources/STT-mechanism-ACA-2026\|Ann Card Anaesth ST-T Review 2026]], rating: medium) | • Diastolic injury current (TP/PQ baseline shift) dominates clinical teaching, while systolic injury current models remain debated<br>• Acute ischemia dissociates APD from refractoriness via post-repolarization refractoriness | Narrative mechanistic consensus; no formal COR/LOE |

## Detailed Discussion

### Phases 0 to 4 and Primary Ionic Currents

Working atrial, Purkinje, and ventricular cardiomyocytes generate fast-response APs comprising five sequential phases ([[sources/channelopathies-jaha-2025|JAHA Channelopathies Review 2025]], rating: high; [[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high).

| Phase | Physiological Event | Dominant Currents / Transporters | Key Genes (Proteins) | Disease Links |
| --- | --- | --- | --- | --- |
| Phase 0 | Rapid depolarization | • Fast *I*Na influx (<1 ms activation above −60 mV)<br>• Inactivation τ 0.6/4 ms; recovery 2 to 20 ms<br>• Absent in central SAN and AVN | *SCN5A* (Nav1.5 + β1 to β4 subunits) | • LOF: Brugada (~20%), SSS, PCCD<br>• GOF: LQT3 |
| Phase 1 | Early repolarization notch | • Transient outward K⁺ current (*I*to)<br>• Fast Kv4.3 vs slow Kv1.4 recovery (frequency dependence) | *KCND3* (Kv4.3), *KCND2* (Kv4.2), *KCNA4* (Kv1.4) | • GOF: Brugada and early repolarization syndrome<br>• Reduced in HF, HCM, diabetes |
| Phase 2 | Sustained plateau | • Inward *I*Ca,L (triggers CICR; Ca²⁺-dependent inactivation via CaM)<br>• Persistent late Na⁺ (*I*NaLate, <0.5% of peak *I*Na)<br>• Balanced against emerging outward K⁺ currents | *CACNA1C* (Cav1.2), *SCN5A* (Nav1.5) | • *CACNA1C* LOF: BrS, SQT4; G406R GOF: LQT8 (Timothy)<br>• *I*NaLate ↑: LQT3, HF, HCM, ischemia |
| Phase 3 | Rapid terminal repolarization | • Rapid (*I*Kr) and slow (*I*Ks) delayed rectifier K⁺ currents<br>• *I*Kr recovers during repolarization and leaves residual rate-shortening current<br>• *I*Ks activates slowly (hundreds of ms to s) and expands with β-adrenergic PKA/Yotiao stimulation | *KCNH2* (hERG/Kv11.1), *KCNQ1* (Kv7.1) + *KCNE1* (MinK) | • *KCNH2* LOF: LQT2; GOF: SQT1<br>• *KCNQ1* LOF: LQT1; GOF: SQT2, familial AF |
| Phase 4 | Resting membrane potential (or pacemaker drift) | • Inward rectifier *I*K1 (Mg²⁺/polyamine rectification)<br>• Electrogenic Na⁺/K⁺-ATPase (3 Na⁺ out, 2 K⁺ in)<br>• Pacemaker *I*f in SAN, AVN, and Purkinje | *KCNJ2* (Kir2.1), *HCN4*/*HCN2*/*HCN1* | • *KCNJ2* LOF: Andersen-Tawil (LQT7); GOF: SQT3, chronic AF<br>• *HCN4* LOF: SSS; GOF: IST |

**Late Na⁺ current (*I*NaLate).** Although minor at baseline (<0.5% of peak *I*Na), *I*NaLate persists across phase 2 and is upregulated by CaMKII in heart failure (HF) and hypertrophic cardiomyopathy (HCM), by *SCN5A* GOF variants (LQT3), and by ischemia or oxidative stress ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). Sustained *I*NaLate prolongs APD, drives intracellular Na⁺ overload, promotes secondary Ca²⁺ loading via reverse-mode Na⁺/Ca²⁺ exchanger (NCX), and creates early afterdepolarization (EAD) substrate at slow heart rates.

**Exchangers and auxiliary currents.** Key non-canonical currents govern automaticity, ischemia, and atrial specificity ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high):

| Current / Transporter | Mechanism and Regulation | Regional Distribution | Clinical Relevance |
| --- | --- | --- | --- |
| NCX (3 Na⁺ : 1 Ca²⁺) | • Electrogenic exchanger<br>• Forward mode extrudes Ca²⁺ (inward depolarizing current)<br>• Reverse mode loads Ca²⁺ during Na⁺ overload or late-AP mismatch | Atria, ventricles, conduction system; upregulated in HF | • Drives EADs and delayed afterdepolarizations (DADs)<br>• Contributes to triggered activity in HF, CPVT, and SQTS |
| Na⁺/K⁺-ATPase | • Exports 3 Na⁺ and imports 2 K⁺ per ATP<br>• Electrogenic hyperpolarizing contribution | Ubiquitous in cardiomyocytes | • Inhibited by hypoxia/↓ATP and hypokalemia<br>• Digitalis target; loss shifts RMP and intracellular Na⁺ |
| *I*f (funny current) | • Hyperpolarization-activated mixed Na⁺/K⁺ inward current<br>• Forms membrane clock of automaticity | SAN (primary), AVN, Purkinje; upregulated in HF/HCM ventricles | • Blocked by ivabradine<br>• *HCN4* LOF causes SSS; GOF causes inappropriate sinus tachycardia |
| *I*Kur (Kv1.5, *KCNA5*) | • Rapid outward K⁺ current<br>• Decreased by α1-adrenergic, increased by β1-adrenergic signaling | Atria and Purkinje; minimal in ventricles | • Target for atrial-selective AF drugs<br>• Clinical trials (XEN-D0101/D0103) were disappointing |
| *I*K,ACh | • Acetylcholine/adenosine-activated K⁺ current<br>• Hyperpolarizes nodal tissue | SAN, AVN, atria, Purkinje (absent in ventricles) | • Basis of IV adenosine termination of AVNRT<br>• Constitutively active in chronic AF |
| *I*K,ATP (Kir6.2/SUR2A) | • Closed by physiological ATP<br>• Opens when ATP/ADP ratio falls | Ubiquitous in myocardium | • Shortens APD in ischemia (limits Ca²⁺ overload)<br>• Contributes to ischemic ST-T changes and preconditioning |

### Tissue-Specific and Transmural Heterogeneity

Ion channel expression varies markedly across cardiac regions, producing distinct AP waveforms and conduction velocities ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high; [[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high).

| Cardiac Region | Dominant Ionic Profile | Characteristic AP and Conduction Features |
| --- | --- | --- |
| Sinoatrial node (SAN) | • Dominant *I*f (*HCN4*), *I*Ca,L (Cav1.3), and *I*Ca,T + SR Ca²⁺ clock<br>• No Nav1.5 or *I*to in central SAN | • Spontaneous phase 4 depolarization<br>• No fast phase 0 *I*Na upstroke; stretch-activated channels modulate rate |
| AV node (AVN) | • *I*Ca,L-driven depolarization; no Nav1.5 or *I*to<br>• High *I*K,ACh expression | • Slow upstroke producing decremental conduction<br>• Dual fast/slow pathway substrate for AVNRT |
| Purkinje fibers | • Large *I*Na, large *I*to, prominent *I*Kr, robust *I*f<br>• Express *I*K,ACh (unlike ventricle) | • Fastest conduction (300 to 750 V/s); longest APD in conduction system<br>• Survive ischemia better than muscle; prone to EADs |
| Atrial myocytes | *I*Kur (*KCNA5*) absent in ventricles plus *I*K,ACh | Faster repolarization and shorter plateau than ventricle |
| Pulmonary veins | Lower *I*K1, *I*Kr, *I*Ks; similar *I*Ca,L and *I*to vs atria | • Less negative RMP, shorter APD, absent plateau<br>• Sympathetic EAD/DAD source triggering AF |
| Ventricular subepicardium | • Prominent *I*to (largest phase 1 notch)<br>• Higher *I*Ks density than subendocardium | • Shorter APD<br>• Epicardial *I*to amplified in males (higher KChIP2) |
| Ventricular M-cells | • Lowest *I*Ks density<br>• Largest *I*NaLate and NCX | • Disproportionately long APD at slow rates<br>• Peak of T-wave; contributes to transmural dispersion |
| Ventricular subendocardium | Smallest *I*to; intermediate-to-higher *I*Ks | Plateau-dominant morphology; later repolarization shift in disease |

**Transmural and regional APD gradients.** M-cells occupy the midmyocardium and express the lowest *I*Ks density; at slow heart rates when *I*Ks contribution is minimal, M-cell APD lengthens disproportionately relative to subepicardium and subendocardium ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). In intact healthy hearts, electrotonic coupling attenuates absolute dispersion compared with wedge preparations, but uncoupling during disease, ischemia, or drug block magnifies transmural dispersion of repolarization (TDR), opening a window for R-on-T reentry and torsades de pointes (TdP). Spatial differences in *I*Ks (higher in subepicardium and RV than subendocardium and LV) and apex-to-base gradients explain genotype-specific T-wave shapes: *KCNQ1* loss blunts subepicardial-to-subendocardial gradients, *KCNH2* loss exaggerates LV-over-RV prolongation (bifid T-wave), and *SCN5A* GOF lengthens the plateau (delayed T-wave onset) ([[sources/repolarisation-jaccep-2023|JACC EP Repolarization Review 2023]], rating: high).

### Vaughan-Williams Drug and Ion-Channel Interactions

Antiarrhythmic classes and non-cardiac agents alter specific AP phases and currents ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high):

| Drug Class / Agent | Primary Channel / Phase Target | AP Effect and Clinical Nuance |
| --- | --- | --- |
| Class I (*I*Na blockers: flecainide, encainide) | Peak *I*Na (phase 0) | • Slow conduction in depressed tissue, potentially converting slow conduction into unidirectional block and reentry<br>• CAST trial demonstrated increased post-MI SCD despite PVC suppression |
| Selective *I*NaLate blockers (ranolazine, mexiletine, GS967) | Persistent *I*NaLate (phase 2) | • Shorten prolonged APD and reduce Na⁺/Ca²⁺ overload<br>• Therapeutic roles in LQT3, HF, and HCM tissue |
| Class II (β-blockers) | Blunts β-adrenergic PKA/Rad/Yotiao signaling on *I*Ca,L, *I*Ks, and RyR2 | • Suppresses catecholamine-triggered arrhythmias in LQT1 and CPVT<br>• Limits sympathetic Ca²⁺ overload and DADs |
| Class III (*I*Kr blockers: dofetilide, E-4031, >100 non-cardiac drugs) | *I*Kr / hERG (phase 3) | • Prolong APD and QT interval<br>• Primary driver of drug-induced TdP across antibiotics, antipsychotics, antihistamines, and antimalarials |
| Class IV (*I*Ca,L blockers: verapamil, diltiazem, dihydropyridines) | Cav1.2 (phase 2; nodal phase 0) | • Non-dihydropyridines slow SAN/AVN conduction and attenuate plateau Ca²⁺ influx<br>• Suppress *I*Ca,L-dependent triggered activity |
| Sinus-node / atrial agents (ivabradine; XEN-D0101/D0103) | *I*f (phase 4); *I*Kur (atrial phase 1/2) | • Ivabradine selectively slows SAN rate via *I*f block<br>• *I*Kur blockers yielded variable, disappointing AF outcomes depending on remodeling state |

### Ischemia, Electrolyte Perturbations, and Arrhythmogenesis

Abnormalities in any AP phase predispose to early afterdepolarizations (EADs), delayed afterdepolarizations (DADs), TdP, and ventricular fibrillation (VF) ([[sources/channelopathies-jaha-2025|JAHA Channelopathies Review 2025]], rating: high). Electrolyte disturbances and ischemia acutely reshape the AP waveform ([[sources/STT-mechanism-ACA-2026|Ann Card Anaesth ST-T Review 2026]], rating: medium):

| Condition | Primary Ionic Mechanism | AP and ECG Manifestation |
| --- | --- | --- |
| Acute ischemia / hypoxia | • ↓ATP inhibits Na⁺/K⁺-ATPase and opens *I*K,ATP<br>• ↑extracellular K⁺ | • Initial hyperpolarization followed by partial depolarization (RMP less negative than −90 mV)<br>• Shortened APD and earlier repolarization reverse epicardium-to-endocardium gradient, driving ACS ST-T changes |
| Hyperkalemia | • ↑extracellular K⁺ shifts RMP less negative<br>• Severe elevation inactivates Nav1.5 | • Partial depolarization, shortened APD, exaggerated phase 2 to 3 slope: tall peaked T waves and shortened QT<br>• Severe: slowed phase 0, widened QRS, prolonged PR, sine-wave pattern, cardiac arrest |
| Hypokalemia | • Inhibits Na⁺/K⁺-ATPase and *I*Kr (accelerated inactivation)<br>• Reduces repolarization reserve | • Hyperpolarization (more negative RMP, not partial depolarization)<br>• Prolonged APD and QT, prominent U waves, EADs, and life-threatening arrhythmias |
| Hypomagnesemia | • Reduced physiological Ca²⁺ antagonism<br>• Enhanced *I*Ca,L | Promotes EADs and DADs during prolonged repolarization or Ca²⁺ overload ([[sources/membrane-potential-physrev-2021\|Physiol Rev Ion Channels 2021]], rating: very high) |

## Other Subtopics & Evidences

### Disease-Related Electrical Remodeling

Chronic disease systematically remodels ion channel expression, linking AP alterations to arrhythmia substrates (detailed on [[concepts/Electrical-Remodeling]]). In atrial fibrillation, ↓*I*Ca,L, ↓*I*Na, constitutive *I*K,ACh, and ↑*I*K1 (Kir2.1) produce a shorter, triangular AP that perpetuates AF ("AF begets AF") ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). In HF, ↓*I*to, ↓*I*Ks, ↓*I*K1, and ↑*I*NaLate, ↑NCX, and ↑*I*f (with CaMKII hyperactivation of Nav1.5 and RyR2) lengthen APD and fuel EAD/DAD triggers. In HCM, pre-structural ↑*I*NaLate and ↓*I*to disrupt excitation-contraction coupling and respond preclinically to ranolazine or mexiletine. Post-infarct border-zone cells show depolarized RMP with partial *I*Na inactivation and reduced *I*Kr, while surviving Purkinje fibers generate ectopic beats.

### Sex Differences, Computational Models, and Recording Methods

Sex hormones modulate repolarizing currents: estradiol decreases *I*Kr and increases *I*Ca,L (proarrhythmic, contributing to longer female QTc and higher drug-induced TdP risk), whereas testosterone increases *I*Kr, *I*Ks, and SERCA activity and progesterone increases *I*Ks (protective during pregnancy in LQT1) ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). In silico frameworks (ten Tusscher 2004, O'Hara-Rudy 2011, ToR-ORd 2020, Markov hERG models, and calibrated populations of models) support CiPA drug safety evaluation by isolating human-relevant *I*Kr dominance. Experimental recording methods include sharp microelectrodes (highest fidelity), monophasic AP (Franz catheter in vivo), whole-cell patch clamp (limited by intracellular dialysis), and optical mapping (requires excitation-contraction uncouplers such as blebbistatin).

## Knowledge Gaps

- **Species differences limit translation:** Mouse and rat ventricular APs are triangular and very short (~50 to 100 ms) because *I*to and *I*Kur dominate while functional *I*Kr and *I*Ks are nearly absent ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high). Guinea pigs lack *I*to and rely heavily on *I*Ks; rabbits express predominantly Kv1.4 rather than human Kv4.3 *I*to; dogs have larger *I*K1 and stronger repolarization reserve. Human induced pluripotent stem cell-derived cardiomyocytes (hiPSC-CMs) remain immature with low *I*K1 and spontaneous beating unless matured in 3D engineered heart tissue, so rodent findings require confirmation in large-animal or human iPSC-CM models.
- **Brugada repolarization vs depolarization debate:** Phase 1 *I*to GOF underpins the repolarization hypothesis, whereas reduced RVOT *I*Na slowing conduction underpins the depolarization hypothesis ([[sources/channelopathies-jaha-2025|JAHA Channelopathies Review 2025]], rating: high). This unresolved debate shapes opposing therapeutic strategies (*I*to blockade vs Nav1.5 enhancement or substrate catheter ablation).
- ***SCN5A* bidirectional phenotype:** Identical *SCN5A* locus variants produce opposite phenotypes depending on mutation direction (GOF causes LQT3 plateau prolongation; LOF causes Brugada syndrome). Mandatory functional characterization before therapy makes VUS interpretation high-stakes ([[sources/channelopathies-jaha-2025|JAHA Channelopathies Review 2025]], rating: high).
- **Limited human primary tissue and model assumptions:** Human patch-clamp data derive largely from surgical specimens that may not represent healthy populations, and populations-of-models simulations rely on assumed parameter distributions ([[sources/membrane-potential-physrev-2021|Physiol Rev Ion Channels 2021]], rating: very high).
- **Pharmacologic gaps:** No selective clinical *I*to inhibitor exists, and atrial-selective *I*Kur blockers have not yet yielded consistent clinical efficacy in remodeled AF.

## Related Topics & Sources

### Related Topics

- [[concepts/Cardiac-Repolarization]]: phase 2 to 3 outward K⁺ balance, repolarization reserve, and ECG T-wave morphology
- [[concepts/Cardiac-Refractoriness]]: tissue recovery of excitability, cycle-length divergence, and reentry substrate
- [[concepts/ST-T-Changes]]: primary and secondary ST-T waveform abnormalities driven by AP and activation changes
- [[concepts/Channelopathies]]: inherited ion channel disorders across *SCN5A*, *KCNQ1*, *KCNH2*, *KCNJ2*, and *CACNA1C*
- [[concepts/Torsades-de-Pointes]]: EAD-triggered polymorphic VT linked to prolonged AP repolarization
- [[concepts/Electrical-Remodeling]]: chronic ion-channel reprogramming in AF, HF, HCM, and MI
- [[concepts/Antiarrhythmic-Drugs]]: Vaughan-Williams class interactions with cardiac ion channels
- [[entities/Long-QT-Syndrome]]: prolonged phase 2/3 repolarization phenotypes (LQT1 to LQT16)
- [[entities/Short-QT-Syndrome]]: abbreviated plateau and accelerated repolarization phenotypes
- [[entities/Brugada-Syndrome]]: RVOT phase 0/1 abnormality with *SCN5A* LOF and *I*to GOF debate
- [[entities/CPVT]]: RyR2/CASQ2 Ca²⁺-leak DAD arrhythmia under catecholamine surge
- [[entities/Atrial-Fibrillation]]: atrial AP shortening, *I*Kur/*I*K,ACh remodeling, and PV triggers
- [[entities/Heart-Failure]]: AP prolongation with ↑*I*NaLate, ↑NCX, ↑*I*f, and ↓K⁺ currents
- [[entities/HCM]]: pre-structural *I*NaLate upregulation and electromechanical dysfunction
- [[entities/SCN5A]]: bidirectional Nav1.5 gene driving LQT3 and Brugada syndrome
- [[entities/Long-QT-Syndrome|KCNQ1]]: *I*Ks pore subunit driving LQT1 and SQT2
- [[entities/Long-QT-Syndrome|KCNH2]]: *I*Kr/hERG subunit driving LQT2, SQT1, and drug-induced TdP

### Sources

- [[sources/membrane-potential-physrev-2021|2021 Physiological Reviews Ion Channels Review]]
- [[sources/channelopathies-jaha-2025|2025 JAHA Channelopathies Review]]
- [[sources/repolarisation-jaccep-2023|2023 JACC EP Cardiac Repolarization Review]]
- [[sources/STT-mechanism-ACA-2026|2026 Ann Card Anaesth ST-T Mechanisms Review]]
