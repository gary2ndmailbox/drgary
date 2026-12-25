---
dg-publish: true
title: "Pulsed-Field Ablation"
tags: [pulsed-field-ablation, electroporation, catheter-ablation, lattice-tip, dual-energy-ablation, atrial-fibrillation, ventricular-tachycardia]
last_updated: 2026-12-26
aliases: ["PFA", "Sphere-9", "Affera", "Lattice-Tip Catheter"]
summary: "Master energy page for pulsed-field ablation (irreversible electroporation), covering tissue selectivity, device classification, all commercial platforms, workflow, safety, and full Sphere-9/Affera dual-energy lattice-tip RF/PFA design and clinical data."
---

# Pulsed-Field Ablation

## Introduction

Pulsed-field ablation (PFA) delivers high-voltage, microsecond-to-nanosecond electrical pulses to induce irreversible electroporation without relying on thermal injury. Across more than 500,000 atrial procedures, it has reshaped procedural speed and esophageal safety, though waveform heterogeneity prevents treating PFA as a uniform class effect. This master energy page also integrates the dual-energy **Sphere-9 (Affera) lattice-tip platform**, linking [[concepts/PFA-Atrial-Arrhythmias]] and [[concepts/Ventricular-PFA]].

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
|---|---|---|---|
| Atrial fibrillation positioning | • Noninferior efficacy and safety to thermal ablation in five randomized trials<br>• First-line PVI option for paroxysmal and early persistent AF | • [[sources/pfa-af-ehra-2026\|EHRA/HRS 2026 PFA]]: scientific statement (no COR/LOE)<br>• Superiority achieved in one trial ([[sources/pfa-cryo-singleshotchampion-nejm-2025\|SINGLE SHOT CHAMPION]]) | Scientific statement consensus |
| Tissue selectivity and safety | • Describe as tissue-selective, contact-dependent, minimally thermal, and voltage-dependent rather than cardioselective<br>• Monitor for coronary spasm, hemolysis, and conduction-system effects | • Zero reported atrioesophageal fistulas in >500,000 voluntary pentaspline cases does not prove a true zero rate<br>• Prophylactic nitroglycerin recommended for CTI and periannular PFA | Consensus safety guidance |
| Device taxonomy and disclosure | • Classify platforms by largest tissue-contact dimension: regional (>12 mm), large-tip focal (>4 to <=12 mm), focal (<=4 mm)<br>• PFA is not a class effect | • Replaces terms single-shot, wide-area focal, and lattice-tip<br>• Proprietary waveforms remain undisclosed across vendors | Consensus taxonomy |
| Anesthesia and imaging workflow | • Deep sedation is acceptable with biphasic waveforms in most cases<br>• ICE is noninferior to TEE for excluding LAA thrombus and reduces radiation | • No randomized trial compares sedation with general anesthesia<br>• Fluoroscopy-only workflows shorten time at the cost of radiation dependence | Observational consensus |
| Competency and training | • Lead operators require recognized EP certification<br>• Structured pathway: didactic biophysics, simulation or animal models, then proctored clinical cases | • Applies specifically per platform to prevent unsafe extrapolation from RF or cryoballoon habits<br>• Registry participation recommended | Expert consensus |
| Ventricular and dual-energy use | • Monopolar PFA depth ceiling (6 to 8 mm) limits transmural LV ablation<br>• Dual-energy RF/PFA platforms allow intraprocedural energy selection without exchange | • All ventricular PFA datasets remain single-arm and short-term<br>• No randomized trial compares dual-energy versus single-energy PFA | Investigational / emerging |

## Detailed Discussion

### Biophysics, Tissue Selectivity, and Healing

High-voltage pulses exceed the transmembrane potential across the lipid bilayer (~0.5 V over 5 nm, about 10^8 MV/m), forming nanoscale pores that admit water and reactive oxygen species, oxidize lipids, and disrupt membrane proteins ([[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]], rating: very high). Reversible electroporation occurs beyond the final lesion border, transiently collapsing electrograms before excitability recovers unpredictably, which explains stunned conduction and dormant recovery.

Because current density peaks at the electrode interface, PFA is not purely non-thermal; duty-cycle-dependent heating and blood-pool current conduction occur, driving dose-dependent hemolysis via red cell electroporation. Healing preserves microcirculation and extracellular matrix, permitting faster lesion maturation than thermal necrosis.

| Ablation Method | Cell Damage | Microvasculature | Extracellular Matrix | Healing |
|---|---|---|---|---|
| Radiofrequency | Indiscriminate protein denaturation | Thrombogenic thermal damage | Coagulation | Delayed from periphery |
| Cryoablation | • Ice crystal formation<br>• Membrane and osmotic injury | Clogged and damaged | Preserved | Delayed from periphery |
| Pulsed-field ablation | Membrane lipid oxidation and protein damage | Preserved with transient hypoperfusion and permeability rise | Preserved | Facilitated by preserved microcirculation |

Source: [[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]] (rating: very high).

### Device Classification and Commercial Platforms

The 2026 consensus replaces marketing descriptors with maximum tissue-contact dimension: **regional** (>12 mm), **large-tip focal** (>4 to <=12 mm), and **focal** (<=4 mm) ([[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]], rating: very high). Adagio, Lotos, nsPFA, Optishot, and Arga remain in development; undisclosed waveform parameters hinder cross-system comparison.

| System (Manufacturer) | Architecture | Size, Diameter | Mode | Amplitude | Delivery |
|---|---|---|---|---|---|
| Farapulse (Boston Scientific) | Pentaspline, over the wire | 12 F, 31/35 mm | Bipolar biphasic | 1.8 to 2.0 kV/us | 2.5 s; >=8 per PV advised |
| PulseSelect (Medtronic) | Circular array, over the wire | 9 F, 25 mm | Bipolar biphasic | 1.5 kV/us | 4 to 5 s; >=8 per PV advised |
| Varipulse (Biosense Webster) | Variable-loop circular | 8.5 F, 25 to 35 mm | Bipolar biphasic | 1.8 kV/us | ~22 s (3 applications); 4 per PV |
| Volt (Abbott) | Basket, impedance contact sensing | 13 F, 28 mm | Bipolar biphasic | 1.5 to 1.8 kV/us | ~20 s, 10 R-wave-gated bursts |
| Globe PF (Kardium) | Spherical array | 16 F, 30 mm | Bipolar biphasic | 1.7 kV/us | 2 s per train, 2 to 6 trains |
| Sphere 360 (Medtronic) | Spherical array | 8 F, 34 mm | Monopolar biphasic | 1.3 to 2.0 kV/us | 5 to 6 s; 4 per PV |
| Sphere-9 (Medtronic) | Lattice tip, 3D integrated, dual energy | 8 F, 9 mm | Monopolar biphasic | 2 kV/us | 4 s |
| Omnypulse (Biosense Webster) | Large-tip focal, 3D integrated | 7.5 F, 12 mm | Bipolar biphasic | 1.2 to 1.5 kV/us | Up to 12 applications |
| Faraflex (Boston Scientific) | Large-tip focal, 3D integrated | 8 F, 9 mm | Monopolar/bipolar | 2 kV/us | 2.5 s |
| QuickShot (CardioFocus) | Large-tip focal | 8.5 F, 10 mm | Monopolar biphasic | 3.5 kV/us | 3 s (QS) / 6.8 s (QS+) |
| Farapoint (Boston Scientific) | RF-style focal | 8 F | Bipolar biphasic | 1.4 to 2.0 kV/us | 2.5 s |
| Centauri (CardioFocus) | RF-style focal, CF sensing | 8 F | Monopolar biphasic | 19 to 25 A/us | 3 to 7 s by current |
| STSF Dual Energy (Biosense Webster) | RF-style focal, CF sensing, dual energy | 8 F | Monopolar biphasic | 1.0 to 1.5 kV/us | Up to 24 applications |
| TactiFlex Dual Energy (Abbott) | RF-style focal, CF sensing, dual energy | 8 F | Monopolar biphasic | 1.9 to 2.2 kV/us | ~5 s (2.2 kV) / ~10 s (1.9 kV) |

Source: [[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]] (rating: very high).

### Energy Dosing, Workflow, and Safety Themes

Dose depends on amplitude (500 to 3,000 V), pulse duration (ns to us), pulse count, repetition frequency, and waveform; bipolar biphasic delivery limits charge buildup and skeletal muscle capture, whereas monopolar monophasic pulses penetrate deeper ([[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]]). Irrigation modifies thermal management rather than electroporation physics, and ECG gating has been abandoned on most atrial platforms. Manufacturer-mandated application minima lack dose-response evidence; DOPPIO (NCT07021313) is testing escalation.

- **Anesthesia and imaging:** Over 80% of MANIFEST-PF procedures (>17,000 patients) used deep sedation; in EU-PORIA (n=1,233), sedation yielded shorter procedure and fluoroscopy times with equivalent serious adverse events and 1-year AF/AT freedom (~74%). Pre-procedural CT/MRI maps PV anatomy, 3D mapping verifies lesion overlap, and ICE matches TEE for thrombus exclusion while lowering radiation.
- **Contact and endpoints:** Coaxial antral alignment is mandatory because PFA lacks thermal latency; entrance and exit block remain the procedural endpoint, with little yield from adenosine or routine waiting periods.
- **Safety themes:** Coronary vasospasm arises near the CTI, mitral isthmus, and epicardial arteries; hemolysis-related kidney injury scales with dose and voltage; transient AV nodal effects occur near the conduction system. Silent cerebral events average ~14% (below RF at 18% and cryoballoon at 21%). Lobed LAA occluders can distort the field and abort left-sided applications, with rare generator resets or leadless-pacemaker interference.

### Atrial and Ventricular Randomized Evidence Summary

Full atrial detail lives on [[concepts/PFA-Atrial-Arrhythmias]] and ventricular detail on [[concepts/Ventricular-PFA]]. Five randomized AF trials confirm noninferiority to thermal energy, with shorter procedures throughout and superiority in one.

| Trial | Design | Key Result |
|---|---|---|
| [[sources/pfa-advent-nejm-2023\|ADVENT]] (rating: very high) | Pentaspline vs thermal (RF/cryo), PAF, n=607, 1 y | • Efficacy: 73.3% vs 71.3% (NI met, posterior >0.999)<br>• Safety: 2.1% vs 1.5% (NI met)<br>• PV area change: -0.9% vs -12.0% (superior) |
| [[sources/pfa-cryo-singleshotchampion-nejm-2025\|SINGLE SHOT CHAMPION]] (rating: high) | Pentaspline vs cryoballoon, PAF, ICM, n=210, 1 y | • Recurrence d 91 to 365: 37.1% vs 50.7% (diff -13.6 pp; P<0.001 NI, P=0.046 superiority)<br>• Procedure: 55 vs 73 min |
| [[sources/PFA-LPeAF-AVANT-GUARD-NEJM-2026\|AVANT GUARD]] (rating: very high) | First-line pentaspline PVI+PW vs AAD, persistent AF, ICM, n=310, 1 y | • Success: 56% vs 30% (diff +26 pp; failure HR 0.46, 95% CI 0.33 to 0.65; P<0.001)<br>• Safety: 5.1% SAE; 6 pre-pause strokes, 0 post-protocol update |
| BEAT PAROX-AF | Pentaspline vs RF, PAF, n=289 | Noninferior efficacy and safety |
| INSIGHT PFA | Nanosecond biphasic vs RF, n=287 | Noninferior efficacy and safety |
| SPHERE Per-AF | Sphere-9 dual-energy lattice-tip vs RF, persistent AF, n=420 | • Freedom from AF/AT: 73.8% vs 65.8% (noninferior)<br>• Safety: 1.4% vs 1.0%<br>• Procedure: 101 vs 126 min |

In [[sources/PFA-LPeAF-AVANT-GUARD-NEJM-2026|AVANT GUARD]], enrollment paused briefly after 6 strokes (all NIHSS <5, full recovery), with no neurologic events after excluding CHA2DS2-VASc >=4, requiring TEE/CT within 24 hours, uninterrupted OAC >=4 weeks, and ACT >=350 s. For ventricular arrhythmias, monopolar PFA plateaus at 6 to 8 mm, yielding single-arm 3-to-6-month recurrence freedom of 72% to 82% in populations heavily enriched for prior failed ablation ([[sources/avaar-registry-europace-2025|AVAAR]], rating: high; [[sources/pfa-vt-circ-2025|VCAS]], rating: high; [[sources/pfa-vt-case-series-jacep-2023|JACC EP 2023 PFA VT]], rating: low).

### Dual-Energy Platforms and Sphere-9 (Affera Lattice-Tip System)

Sphere-9 (developed by Affera, Watertown, MA; owned by Medtronic; EU and US approved) is an 8-Fr bidirectional deflectable large-tip focal catheter whose expandable nitinol lattice opens into a **9-mm sphere** ([[sources/lattice-tip-rf-lesion-circep-2019|Circ EP 2019 Lattice RF]], rating: medium; [[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]]). Nine surface sensors act simultaneously as microelectrodes and thermocouples (two rings of four plus one tip sensor ~5 mm apart) surrounding a protected central irrigation nozzle. Because blood and saline conduct current outward, the **effective ablating surface area is approximately 275 mm^2** (roughly ten times a 3.5-mm irrigated tip), while a central electrode that never touches tissue helps separate near-field from far-field electrograms.

A unified generator switches between high-current temperature-controlled RF and high-voltage biphasic PFA (2 kV/us, 4 s) with impedance, temperature, and voltage feedback. Mapping and ablation occur with the same tip without exchange, enabling tailored energy selection (PFA on thin walls, RF on thick myocardium or near coronary arteries) and colocalized RF+PF "lesion stacking" (also pursued by ThermoCool SmartTouch SF Dual Energy with TRUPULSE).

#### Sphere-9 RF Biophysics and Lesion Depth

Conventional 40 W RF through a 28 mm^2 tip delivers ~600 mA at ~20 mA/mm^2, whereas the lattice delivers up to 3,700 mA at <=13 mA/mm^2: higher total current at lower current density drives deeper conductive heating without surface overheating ([[sources/lattice-tip-rf-lesion-circep-2019|Circ EP 2019 Lattice RF]], rating: medium). In perfused swine thigh preparations, temperatures matched at 3 mm but ran **+15.1 ± 2.4 C higher at 7 mm**, with 0% steam pops versus 92% with linear catheters. The spherical tip creates angle-independent contact (101.5 / 92.6 / 130.7 mm^2 at 0 / 45 / 90 degrees vs 27.5 / 18.5 / 10.8 mm^2 linear). Because surface thermocouples read the endocardium rather than hotter subendocardial layers, the 60 C limit may need adjustment by duration and tissue.

| Model | Setting | Lattice Tip | Conventional Tip | Comparator |
|---|---|---|---|---|
| Ex vivo bovine/porcine, unipolar, 30 s | Tmax 60 C vs 40 W | 6.7 ± 1.3 mm deep | 4.8 ± 1.2 mm | CF 10 g |
| Ex vivo, unipolar, 60 s | Tmax 60 C vs 40 W | 8.3 ± 1.4 mm deep | 5.4 ± 0.8 mm | CF 10 g |
| Ex vivo, unipolar, 120 s | Tmax 60 C vs 40 W | 10.0 ± 1.6 mm, 2.4 ± 1 mL | 6.1 ± 1.6 mm, 0.5 ± 0.3 mL | CF 10 g |
| Ex vivo, bipolar, 60 s | Two tips | 15.8 ± 4.1 mm, 80% transmural | 10.5 ± 1.4 mm, 0% transmural | Two tips |
| In vivo swine ventricle, 60 s | Unipolar | 10.5 ± 1.4 mm deep, 27.3 ± 5.2 mm wide | 6.5 ± 0.8 mm, 9.2 ± 1.3 mm | Conventional irrigated |
| Ovine LV, unipolar, 60 to 120 s | 2.7 A / 60 C / 30 mL/min | 10.3 ± 2.9 mm deep, 1,707 ± 771 mm^3 | 5.5 ± 2.4 mm, 563 ± 398 mm^3 | 30 to 35 W / 60 s |

Sources: [[sources/lattice-tip-rf-lesion-circep-2019|Circ EP 2019 Lattice RF]] and [[sources/lattice-tip-rf-lesion-jce-2019|JCE 2019 Lattice RF]] (both rating: medium). Steam pops dropped from 18.4% to 5.7% ex vivo and 14% to 0% in vivo. In ovine LV, local bipolar electrograms disappeared during delivery in 17/20 (85%) lesions.

#### Sphere-9 PFA Mode and Ventricular Clinical Series

In swine (monopolar biphasic 2 kV/us, 4 s), papillary-muscle PFA reached 5.8 ± 1.0 mm with intact chordae and no mitral regurgitation at 21 days; moderator bands were ablated transmurally; epicardial monopolar lesions measured 30.4 x 23.5 x 9.1 mm (20% transmural); and **bipolar tip-to-tip PFA reached 14.3 mm with 87% transmurality** ([[sources/lattice-tip-preclinical-circep-2024|Circ EP 2024 Lattice Preclinical]], rating: medium).

| Study | Design | Key Outcomes | Safety and Practical Caveats |
|---|---|---|---|
| [[sources/lattice-tip-vt-europace-2024\|Peichl 2024]] (rating: medium) | • Prospective, n=18<br>• 66% prior failed ablation, 22% storm | • ~4,500 points in ~18 min<br>• 89% acute non-inducibility<br>• 78% VA-free at 3 mo<br>• hsTnT 36 to 995 ng/L | • Epicardial PF not transmural<br>• Coronary spasm 3/4 epicardial (7 ± 3 mm; none at 21 mm), resolved with nitrates<br>• 0 phrenic palsy despite 3 cases near nerve |
| [[sources/avaar-registry-europace-2025\|AVAAR 2025]] (rating: high) | • Multicenter, 18 centers, n=126<br>• 64% redo; 42% dual energy | • 84% acute success<br>• 72% recurrence-free at 5.6 mo (de novo 80% vs redo 68%) | • 6% major acute complications<br>• 6% day 1 to 30 major events (3 deaths)<br>• Spasm, hemolysis without renal failure, LVAD EMI |

Documented human Sphere-9 constraints include impaired pace mapping and entrainment from small surface electrodes, myocardial capture during PFA that can pace-terminate VT and mimic isthmus elimination, and inability of the 9-mm tip to enter narrow subvalvular spaces (one inferior basal RV VT required a 4-mm tip under the tricuspid leaflet at redo; [[sources/lattice-tip-vt-europace-2024|Peichl 2024]]). One catheter-shaft insulation rupture causing simultaneous VF and AF has also been reported ([[sources/avaar-registry-europace-2025|AVAAR 2025]]).

#### Sphere-9 Atrial Approval and Invasive Linear Durability

Beyond SPHERE Per-AF (n=420 persistent AF, noninferior to RF; smartFIRE covers the dual-energy focal platform), the first invasive remapping series assessed **39 of 252 patients (16%)** after a median 46 days (36 PVs and 71 linear lesions; [[sources/sphere9-linear-durability-hrs-2026|HRS 2026 Sphere-9 Durability]], rating: medium):

- **Posterior wall (PFA alone):** Roof lines 6/6 (100%, median 564 days) and posterior box 10/10 (100%, median 58 days), versus CAPLA's 25% thermal durability at 1.4 years and 46% with pentaspline PFA in MANIFEST sub-analysis.
- **CTI (RF alone):** 7/7 (100%) durable.
- **PVI (PFA alone):** 31/36 (86%), with all right-sided veins durable and reconnections limited to left-sided veins (ridge, anterior, inferior/anterior LIPV).
- **Thick atrial lines (dual energy):** Anterior lines reconnected in 8/17 (47%, median 46 days) and mitral isthmus lines in 6/13 (46%, median 35 days), matching conventional thermal ablation rates despite RF+PF stacking. No procedural metric predicted durability.

## Other Subtopics & Evidences

- **Competency-based training curriculum:** Structured assessment covers PFA biophysics, transseptal access and anticoagulation, system-specific antral positioning, phrenic and extracardiac stimulation handling, entrance/exit block confirmation, vagal/spasm/conduction disturbance recognition, and device interactions ([[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]], rating: very high).
- **Acute vagal responses:** Ganglionated plexus stimulation occurs frequently during LSPV delivery; starting at the RSPV may suppress the anterior right GP and blunt subsequent vagal reactions.
- **Device-specific interactions:** Lobed LAA occluders interrupted delivery in one-third of nearby applications; generator resets and LVAD electromagnetic interference (HeartMate 3 preventing mapping in two AVAAR patients) require pre-procedural planning.

## Knowledge Gaps

- **No true class effect or disclosed waveforms:** Proprietary pulse shapes, voltages, and geometries vary widely across >12 commercial systems, limiting generalizability across trials ([[sources/pfa-af-ehra-2026|EHRA/HRS 2026 PFA]]).
- **Unproven zero-fistula denominator:** Voluntary reporting across >500,000 pentaspline procedures cannot establish a true rate of zero, and long-term (>1 year) outcome data remain sparse.
- **No validated lesion marker or dosing curve:** No variable predicts irreversible transmurality in real time, and manufacturer application minima lack dose-response proof pending DOPPIO.
- **Dual-energy superiority unproven:** No randomized trial compares dual-energy versus single-energy PFA, and Sphere-9 atrial durability and ventricular safety derive from separate non-randomized series. In [[sources/lattice-tip-vt-europace-2024|Peichl 2024]] and [[sources/avaar-registry-europace-2025|AVAAR 2025]], mixed RF+PF use prevents attributing outcomes or harms to either energy alone.
- **Sphere-9 remapping and volume-calculation bias:** Only 16% of patients were remapped (two-thirds for planned LAAO), follow-up varied drastically (35 to 564 days; early stunning could confound anterior/mitral lines), and groups differed in prior ablation (96% vs 50%) and LAVI (94.3 vs 76.7 mL/m^2) ([[sources/sphere9-linear-durability-hrs-2026|HRS 2026 Sphere-9 Durability]]). In [[sources/lattice-tip-rf-lesion-jce-2019|JCE 2019 Lattice RF]], spherical volume used a single cross-section formula while conventional lesions used a half-ellipsoid formula, weakening the 3-fold volume comparison.
- **Pervasive manufacturer sponsorship:** Affera funded or held equity in the 2019 biophysical studies, and Medtronic/Boston Scientific sponsored the clinical registries and pivotal trials.
- **Ventricular depth ceiling and "anecdotal epicardial" claim:** The hypothesis that 10-mm endocardial lattice lesions would make epicardial access obsolete remains untested clinically, and epicardial PF was only 20% transmural.

## Related Topics & Sources

### Related Topics

| Related Page | Relationship |
|---|---|
| [[concepts/PFA-Atrial-Arrhythmias]] | Detailed atrial PFA trials, linear durability, non-PV targets, and atrial safety profile |
| [[concepts/Ventricular-PFA]] | Ventricular depth ceiling, bipolar/high-voltage approaches, and AVAAR registry details |
| [[concepts/Catheter-Ablation]] | Master discipline hub comparing energy families and atrial vs ventricular branches |
| [[concepts/Catheter-Ablation-AF]] · [[concepts/VT-Ablation]] | Disease-specific ablation hubs where PFA integrates with thermal energies |
| [[concepts/VT-Ablation-Nonischemic-Cardiomyopathy]] · [[concepts/Epicardial-VT-Ablation]] | Intramural septal and epicardial substrates motivating dual-energy lattice-tip delivery |
| [[concepts/PVC-Mapping-Ablation]] · [[concepts/Late-Gadolinium-Enhancement]] | Papillary muscle/moderator band targets and lesion MRI characterization |
| [[entities/ICD]] · [[entities/LAAO]] | Device interactions during PFA delivery and occluder field distortion |

### Sources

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
- [[sources/lattice-tip-rf-lesion-circep-2019]]
- [[sources/lattice-tip-rf-lesion-jce-2019]]
