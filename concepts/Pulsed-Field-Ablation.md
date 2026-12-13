---
dg-publish: true
title: "Pulsed-Field Ablation"
tags: [pulsed-field-ablation, electroporation, catheter-ablation, ablation-technology, atrial-fibrillation, ventricular-tachycardia]
last_updated: 2026-11-28
aliases: ["PFA"]
summary: "Pulsed-field ablation delivers high-voltage, short-duration electrical pulses to create irreversible electroporation of myocardium."
---

# Pulsed-Field Ablation

**Contents.** [[#Introduction]] · [[#Definition]] · [[#Key Concepts]] · [[#Mechanism and Tissue Selectivity]] · [[#Device Classification]] · [[#Platforms]] · [[#Energy Delivery and Dosing]] · [[#Workflow and Training]] · [[#Atrial Application]] · [[#Ventricular Application]] · [[#Dual-Energy Platforms]] · [[#Contradictions / Open Questions]] · [[#Connections]] · [[#Sources]]

**Detailed pages.**

| Detailed page | Covers |
|---|---|
| [[concepts/PFA-Atrial-Arrhythmias]] | Atrial trials, lesion durability, non-PV targets and safety |
| [[concepts/Ventricular-PFA]] | Depth ceiling, ventricular data and devices |
| [[entities/Sphere-9]] | Dual-energy lattice-tip platform |

## Introduction

Pulsed-field ablation delivers high-voltage, short-duration electrical pulses to create irreversible electroporation of myocardium. The technology, its platforms and its two applications can be summarised in brief.

- **It is the first ablation energy that does not work by heating or freezing tissue,** and the first in two decades to change the safety ceiling of atrial procedures: more than 500,000 pentaspline procedures have been performed without a reported atrio-oesophageal fistula. ([[sources/pfa-af-ehra-2026]], rating: very high)
- **Tissue selectivity is relative, not absolute:** myocardium is more susceptible than oesophagus, phrenic nerve and vessel wall, but every cell can be electroporated at sufficient field strength. ([[sources/pfa-af-ehra-2026]])
- **Five randomised trials show non-inferiority to thermal energy in atrial fibrillation,** with shorter procedure times throughout and formal superiority in one. ([[sources/pfa-af-ehra-2026]])
- **The depth ceiling defines the ventricular problem:** monopolar delivery plateaus at 6–8 mm regardless of waveform or catheter, which is enough for atrium and not for the left ventricular wall. ([[sources/pfa-af-ehra-2026]])
- **"PFA" is not a class effect.** Waveform, voltage, pulse duration and geometry differ more between PFA systems than between radiofrequency systems, and parameters are rarely disclosed. ([[sources/pfa-af-ehra-2026]])
- **Dual-energy catheters now deliver radiofrequency and electroporation from one tip,** which makes the energy choice intraprocedural rather than a choice of platform. ([[sources/sphere9-linear-durability-hrs-2026]], rating: medium)

## Definition

Pulsed-field ablation is the delivery of **high-voltage, microsecond-to-nanosecond electrical pulses that exceed the transmembrane potential of the cell membrane and irreversibly permeabilise it**, killing the cell without relying on thermal injury. The field is strongest at the electrode and decays rapidly with distance; the poorly conductive lipid bilayer amplifies the transmembrane field (~0.5 V over 5 nm ≈ 10⁸ MV/m) until nanoscale pores form, admitting water and reactive oxygen species, oxidising lipids and damaging transmembrane proteins. ([[sources/pfa-af-ehra-2026]], rating: very high)

## Key Concepts

### Mechanism and Tissue Selectivity

- **Reversible electroporation precedes cell death.** Permeability rises across an area larger than the eventual lesion, rendering it unexcitable and collapsing bipolar electrogram amplitude, but resealing restores excitability within minutes and unpredictably — which is why "stunned" conducting tissue, dormant conduction and recovering lesions occur.
- **Selectivity is relative.** The correct characterisation is that PFA is **tissue-selective, contact-dependent, minimally thermal and voltage-dependent**, not "cardioselective".
- **It is not purely non-thermal.** At the catheter–tissue interface current density is highest, tissue heats according to duty cycle, and the endothelium may be injured thermally; blood conducts better than myocardium, so the field extends into the blood pool and electroporates blood cells — the mechanism of dose-dependent haemolysis.
- **Healing differs from thermal ablation.** Electroporation is a membrane phenomenon that leaves the extracellular matrix intact; transient microvascular constriction and oedema occur, but preserved microcirculation allows faster lesion maturation.

| Ablation method | Cell damage | Microvasculature | Extracellular matrix | Healing |
|---|---|---|---|---|
| Radiofrequency | Indiscriminate protein denaturation | Thrombogenic, indiscriminate thermal damage | Coagulation | Delayed, from periphery |
| Cryoablation | Crystal formation, membrane damage, osmotic imbalance | Clogged and damaged | Preserved | Delayed, from periphery |
| Pulsed field | Membrane lipid oxidation and protein damage | Preserved, with transient hypoperfusion and increased permeability | Preserved | Facilitated by preserved microcirculation |

(Table: [[sources/pfa-af-ehra-2026]])

- **The depth ceiling defines the boundary with ventricular work:** contemporary platforms create atrial lesions easily but reach only 6–8 mm in thicker tissue irrespective of waveform or catheter design.

### Device Classification

The consensus classification uses the largest dimension in contact with tissue, replacing "single-shot", "wide-area focal" and "lattice-tip":

| Class | Definition | Former terms |
|---|---|---|
| **Regional** | Contact dimension **>12 mm** | Circumferential PVI catheter; single-shot |
| **Large-tip focal** | **>4 to ≤12 mm** | Wide-area focal; lattice-tip (Affera); Omnipulse |
| **Focal** | **≤4 mm** | Conventional focal; large/intermediate footprint |

Functionally the systems split three ways: circumferential or large-area devices for rapid pulmonary vein isolation (simplest, best safety data); large-footprint catheters integrated with 3D mapping (adaptable to linear and ventricular lesions, but mapping-dependent); and contact-force radiofrequency catheters repurposed to deliver PFA (versatile and familiar, but point-by-point). ([[sources/pfa-af-ehra-2026]])

### Platforms

| System (manufacturer) | Architecture | Size, diameter | Mode | Amplitude | Delivery |
|---|---|---|---|---|---|
| Farapulse (Boston Scientific) | Pentaspline, over the wire | 12 F, 31/35 mm | Bipolar biphasic | 1.8–2.0 kV/µs | 2.5 s; ≥8 per PV advised |
| PulseSelect (Medtronic) | Circular array, over the wire | 9 F, 25 mm | Bipolar biphasic | 1.5 kV/µs | 4–5 s; ≥8 per PV advised |
| Varipulse (Biosense Webster) | Variable-loop circular | 8.5 F, 25–35 mm | Bipolar biphasic | 1.8 kV/µs | ~22 s per ablation (3 applications); 4 per PV |
| Volt (Abbott) | Basket, impedance contact sensing | 13 F, 28 mm | Bipolar biphasic | 1.5–1.8 kV/µs | ~20 s, 10 R-wave-gated bursts |
| Globe PF (Kardium) | Spherical array | 16 F, 30 mm | Bipolar biphasic | 1.7 kV/µs | 2 s per train, 2–6 trains |
| Sphere 360 (Medtronic) | Spherical array | 8 F, 34 mm | Monopolar biphasic | 1.3–2.0 kV/µs | 5–6 s; 4 per PV |
| Sphere-9 (Medtronic) | Lattice tip, 3D integrated, dual energy | 8 F, 9 mm | Monopolar biphasic | 2 kV/µs | 4 s |
| Omnypulse (Biosense Webster) | Large-tip focal, 3D integrated | 7.5 F, 12 mm | Bipolar biphasic | 1.2–1.5 kV/µs | Up to 12 applications |
| Faraflex (Boston Scientific) | Large-tip focal, 3D integrated | 8 F, 9 mm | Monopolar/bipolar | 2 kV/µs | 2.5 s |
| QuickShot (CardioFocus) | Large-tip focal | 8.5 F, 10 mm | Monopolar biphasic | 3.5 kV/µs | 3 s (QS) / 6.8 s (QS+) |
| Farapoint (Boston Scientific) | RF-style focal | 8 F | Bipolar biphasic | 1.4–2.0 kV/µs | 2.5 s |
| Centauri (CardioFocus) | RF-style focal, contact force sensing | 8 F | Monopolar biphasic | 19–25 A/µs | 3–7 s by current |
| STSF Dual Energy (Biosense Webster) | RF-style focal, CF sensing, dual energy | 8 F | Monopolar biphasic | 1.0–1.5 kV/µs | Up to 24 applications |
| TactiFlex Dual Energy (Abbott) | RF-style focal, CF sensing, dual energy | 8 F | Monopolar biphasic | 1.9–2.2 kV/µs | ~5 s (2.2 kV) / ~10 s (1.9 kV) |

Adagio, Lotos, nsPFA, Optishot and Arga systems are in development; no complete list is possible because devices change continuously, and **waveform parameters are rarely disclosed**, which the writing committee names as a barrier to comparison. ([[sources/pfa-af-ehra-2026]])

### Energy Delivery and Dosing

- The dose is set by **amplitude (typically 500–3000 V), pulse duration (ns–µs), pulse number, repetition frequency and waveform**; these determine the cellular effect and the lesion's size and shape.
- **Bipolar delivery and biphasic waveforms** reduce charge build-up and skeletal muscle stimulation; **monopolar delivery and monophasic waveforms create deeper lesions.**
- Irrigation alters thermal management, not the primary mechanism.
- **ECG gating has been abandoned in most atrial platforms,** because biphasic pulses proved minimally arrhythmogenic in large studies.
- Dosing is manufacturer-defined as a minimum number of applications per vein, and the evidence behind those minima is weak: clinical studies have **not shown a clear association between application number and long-term durability**. DOPPIO (NCT07021313) is testing escalation.

(All: [[sources/pfa-af-ehra-2026]])

### Workflow and Training

- **Anaesthesia.** Early monophasic systems required general anaesthesia for skeletal muscle capture; biphasic waveforms allow deep sedation. More than 80% of MANIFEST-PF procedures (>17,000 patients) were performed under deep sedation, and in EU-PORIA sedation was associated with shorter skin-to-skin and fluoroscopy times, identical serious adverse events and essentially identical 1-year freedom from AF/AT (~74%). No randomised evidence favours general anaesthesia.
- **Imaging.** Pre-procedural CT or MRI characterises pulmonary vein anatomy; fluoroscopy-only workflows shorten procedure time at the cost of radiation dependence; 3D mapping makes lesion overlap assessable, the practical determinant of durable lesion sets; intracardiac echocardiography is not inferior to transoesophageal echocardiography for excluding appendage thrombus and reduces radiation and procedure time.
- **Contact.** Coaxial antral alignment, never deep in the vein. PFA is less forgiving of intermittent contact than radiofrequency, because ultra-short delivery has no thermal latency and proximity must exist at the instant of delivery.
- **Endpoint.** Durable entrance and exit block remain the universal endpoint; adenosine has low yield, and a standard waiting time adds little.
- **Training.** Procedures should be led by physicians with recognised electrophysiology certification, in centres providing structured team education and registry participation. The pathway is didactic biophysics and device specifics → simulators or animal models → supervised practice with a proctor, which prevents unsafe extrapolation from radiofrequency or cryoballoon experience. Acute pulmonary vein isolation is reproducible after few procedures, but the real curve continues through ablation beyond the veins, redo procedures and non-PV arrhythmias.

(All: [[sources/pfa-af-ehra-2026]], rating: very high)

### Safety Themes

- **Tissue selectivity does not mean the absence of collateral injury.** Coronary vasospasm occurs with cavotricuspid, mitral isthmus and epicardial delivery; haemolysis-related kidney injury is dose- and voltage-dependent; transient conduction-system effects occur near the AV node.
- **The oesophageal fistula signal is the field's strongest safety claim,** and the atrial page carries the registry denominators.
- **Device interactions are real but uncommon:** lobed atrial appendage occluders can distort the field and abort left-sided applications, and isolated cases of generator reset or leadless-pacemaker interference have been reported.
- **Silent cerebral events occur in about 14%,** below radiofrequency and cryoballoon, and should not be attributed to electroporation alone.

## Atrial Application

Full detail: [[concepts/PFA-Atrial-Arrhythmias]].

| Trial | Design | Result |
|---|---|---|
| ADVENT | Pentaspline vs thermal, n=607 | Non-inferior efficacy and safety; superior PV preservation |
| SINGLE SHOT CHAMPION | Pentaspline vs cryoballoon, n=210 | Non-inferior and formally superior (P=0.046) |
| BEAT PAROX-AF | Pentaspline vs RF, n=289 | Non-inferior |
| INSIGHT PFA | Nanosecond biphasic vs RF, n=287 | Non-inferior |
| SPHERE Per-AF | Lattice-tip dual-energy vs RF, persistent, n=420 | Non-inferior |

([[sources/pfa-af-ehra-2026]], rating: very high)

- **Atrial fibrillation is where the technology is established:** five randomised trials, more than 500,000 procedures and no reported oesophageal fistula.
- **Durability outside the pulmonary veins is the limitation,** and the atrial page sets out the lesion-by-lesion data.

## Ventricular Application

Full detail: [[concepts/Ventricular-PFA]].

- **The depth ceiling is the whole problem:** 6–8 mm monopolar, with bipolar, high-voltage focal and dual-energy strategies added to reach deeper.
- **Every ventricular PFA dataset is single-arm and short,** with freedom from recurrence of 72–82% at 3–6 months in populations with a high proportion of prior failed ablation.
- **Depth strategies add conduction-system and coronary risk,** including complete heart block within 1 cm of the aortic cusp in preclinical bipolar delivery.

([[sources/pfa-af-ehra-2026]], rating: very high; [[sources/avaar-registry-europace-2025]], rating: high; [[sources/lattice-tip-preclinical-circep-2024]], rating: medium)

## Dual-Energy Platforms

Full detail: [[entities/Sphere-9]].

- **One catheter, one generator, two energies.** A single tip switches between radiofrequency and high-voltage pulsed-field trains under unified power management, with impedance, temperature and voltage feedback.
- **The rationale is complementarity:** PFA for thin-walled structures, radiofrequency for thicker myocardium and where coronary spasm is a concern, and combined PF+RF on one trajectory ("lesion stacking") for greater depth. Named systems are the Affera Sphere-9 and the ThermoCool SmartTouch SF Dual Energy with TRUPULSE.
- **Durability data are lesion-specific rather than energy-specific,** and the atrial and ventricular evidence for the same catheter comes from separate non-randomised series. ([[sources/pfa-af-ehra-2026]], rating: very high)

## Contradictions / Open Questions

- **"Cardioselective" was wrong.** Early claims have given way to tissue-selective, contact-dependent and minimally thermal; phrenic capture, coronary spasm, haemolysis and conduction-system injury are all recognised field effects. ([[sources/pfa-af-ehra-2026]], rating: very high)
- **The zero-fistula claim has no denominator.** Absence in more than 500,000 voluntary registry and survey procedures cannot establish a true rate of zero, and the writing committee says so. ([[sources/pfa-af-ehra-2026]])
- **No validated lesion marker exists.** Contact force, impedance drop and temperature predict radiofrequency lesions; no PFA variable predicts irreversible transmurality, so durability cannot be confirmed at delivery. ([[sources/pfa-af-ehra-2026]])
- **Dosing minima are arbitrary.** Application-number thresholds are manufacturer-defined without dose-response evidence; DOPPIO is the first direct test. ([[sources/pfa-af-ehra-2026]])
- **Platform heterogeneity undermines the class claim.** More than a dozen systems with undisclosed waveforms and no cross-vendor standardisation mean that "PFA" trials are largely platform trials, and results may not transfer. ([[sources/pfa-af-ehra-2026]])
- **Dual-energy systems are adopted ahead of their evidence.** The rationale is complementarity, but no trial compares dual-energy with single-energy PFA, and the atrial and ventricular data for the same catheter come from separate non-randomised series. ([[sources/sphere9-linear-durability-hrs-2026]], rating: medium) ([[sources/lattice-tip-vt-europace-2024]], rating: medium)
- **Anaesthesia practice is evidence-free.** Sedation dominates and registry comparisons favour it, but no randomised trial has compared sedation with general anaesthesia. ([[sources/pfa-af-ehra-2026]], rating: very high)
- **Device compatibility is documented case by case.** Lobed appendage occluders can interrupt delivery in one third of applications, and generator resets have been reported near CIED leads — guidance rests on small series. ([[sources/pfa-af-ehra-2026]])
- **The ventricular depth problem has no accepted solution.** Bipolar, high-voltage focal and dual-energy approaches each reach deeper tissue in small studies, and none has been compared with another in a trial. ([[sources/lattice-tip-preclinical-circep-2024]], rating: medium)

## Connections

- [[concepts/PFA-Atrial-Arrhythmias]] — atrial fibrillation and flutter: trials, lesion sets, non-PV targets and the atrial safety profile
- [[concepts/Ventricular-PFA]] — ventricular delivery, depth strategies and the AVAAR registry
- [[entities/Sphere-9]] — the dual-energy lattice-tip catheter
- [[concepts/Catheter-Ablation]] — the discipline-level overview and the atrial-versus-ventricular contrast
- [[concepts/Catheter-Ablation-AF]] — where PFA sits among ablation strategies for AF
- [[concepts/VT-Ablation]] — the ventricular branch that PFA is trying to enter
- [[concepts/Late-Gadolinium-Enhancement]] — imaging lesion extent after ablation
- [[entities/ICD]] — device interaction during delivery
- [[entities/LAAO]] — occluder geometry and field distortion

## Sources

- [[sources/pfa-af-ehra-2026]]
- [[sources/pfa-advent-nejm-2023]]
- [[sources/pfa-cryo-singleshotchampion-nejm-2025]]
- [[sources/PFA-LPeAF-AVANT-GUARD-NEJM-2026]]
- [[sources/sphere9-linear-durability-hrs-2026]]
- [[sources/avaar-registry-europace-2025]]
- [[sources/pfa-vt-circ-2025]]
- [[sources/lattice-tip-preclinical-circep-2024]]
- [[sources/lattice-tip-vt-europace-2024]]
- [[sources/pfa-vt-case-series-jacep-2023]]
