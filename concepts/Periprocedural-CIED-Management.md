---
dg-publish: true
title: "Periprocedural CIED Management"
tags: [cied-management, perioperative-care, leadless-pacemaker, electromagnetic-interference, mri, radiotherapy, icd]
last_updated: 2026-12-26
aliases: ["Perioperative CIED Management", "CIED Perioperative Care", "CIED MRI Management"]
summary: "Multidisciplinary three-phase framework for managing transvenous and leadless pacemakers, transvenous/S-ICD/EV-ICD systems, CRT devices, and ILRs around surgery, MRI, and radiotherapy, integrating AHA 2024 and ESC 2021 pacing guidelines."
---

# Periprocedural CIED Management

## Introduction
Periprocedural management of cardiac implantable electronic devices (CIEDs) protects patients with transvenous or [[concepts/Leadless-Pacemakers]], transvenous ICDs, [[entities/S-ICD-and-EV-ICD]], CRT systems, and implantable loop recorders (ILRs) during surgery, magnetic resonance imaging (MRI), and radiotherapy. Care centers on a structured three-phase workflow: preprocedural screening and planning, intraprocedural electromagnetic interference (EMI) mitigation and monitoring, and mandatory postprocedural device restoration.

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Preprocedural planning and EMI mitigation | • Screen device type, manufacturer, indication, pacing dependency, battery life, and EMI source within 3 mo<br>• Prefer true bipolar cautery; apply monopolar cautery in short <=5 s bursts with return pad away from device<br>• Reprogram pacing-dependent patients to asynchronous mode (VOO/DOO/AOO) if EMI occurs above umbilicus | • AHA 2024 details device-specific magnet rules (Micra has none; AVEIR magnet harder to activate; Biotronik ICD auto-reactivates at 8 h) and mandates physician-led planning (not industry reps)<br>• ESC 2021 notes bipolar cautery >5 cm from CIED rarely causes EMI and stresses tailored, often minimal intervention | • AHA 2024: scientific statement, no formal COR/LOE ([[sources/periop-cied-aha-2024\|AHA 2024 Peri-op CIED]])<br>• ESC 2021: narrative guidance in Section 11.4 ([[sources/Cardiac-Pacing-Cardiac-EHJ-2021\|ESC 2021 Pacing]]) |
| ICD deactivation and postprocedural restoration | • Suspend ICD tachytherapy detection/delivery for EMI above umbilicus via magnet or reprogramming<br>• Keep external defibrillation pads immediately available while therapies are off<br>• Re-enable ICD therapies before discharge from monitored care | AHA 2024 highlights reported patient deaths from failure to reactivate ICD therapies and clarifies that magnet application never alters pacing function on any ICD | AHA 2024: scientific statement, no formal COR/LOE |
| Implantation infection prevention and anticoagulation | • Administer IV antibiotic prophylaxis within 1 h of incision; use chlorhexidine-alcohol skin prep and saline pocket rinse<br>• Prefer cephalic or axillary venous access; avoid heparin bridging<br>• Delay implantation during fever until afebrile >=24 h | ESC 2021 assigns formal Class I to III grades across implantation workflow, including TYRX antibacterial envelope for high-risk reinterventions (IIb/B) | ESC 2021: I/A (antibiotics), IIa/B (chlorhexidine; cephalic/axillary vein), IIa/C (saline rinse; multiple fluoro views; quadripolar CS), IIb/B (envelope), III/A (heparin bridging), III/B (fever) |
| Magnetic resonance imaging (MRI) | • MRI-conditional systems are safe when entire system (generator plus all leads) meets labeling<br>• Non-MRI-conditional systems without abandoned, epicardial, or damaged leads can be scanned under institutional protocols<br>• Institutional MRI-CIED protocols are mandatory | ESC 2021 upgrades MRI-conditional scanning to I/A and non-conditional intact systems to IIa/B, and adds IIb/C for abandoned transvenous leads when no alternative exists | ESC 2021: I/A (conditional), IIa/B (non-conditional intact), IIb/C (abandoned transvenous leads) |
| Radiotherapy and temporary pacing | • Avoid direct beam on generator, limit cumulative dose, and minimize neutron-producing photon energy (>6 to 10 MV)<br>• Relocate CIED rarely (only if blocking tumor therapy or selected high-risk cases)<br>• Minimize temporary transvenous pacing duration; use active-fixation externalized lead for prolonged bridging | • ESC 2021 details weekly comprehensive checks for >10 MV neutron-producing therapy and grades temporary pacing modalities formally<br>• AHA 2024 identifies therapeutic radiation as the EMI source most likely to cause device reset | ESC 2021: I/C (temporary TVP for refractory bradycardia), IIa/C (transcutaneous, reversible, bridge, active-fixation externalized lead) |

## Detailed Discussion

### Three-Phase Multidisciplinary Workflow

| Phase | Core Required Actions | Key Safety Checkpoints |
| --- | --- | --- |
| Phase 1: Advance preprocedural planning | • Identify CIED type, manufacturer, location, indication, pacing dependency, battery status, and EMI source<br>• Interrogate device within 3 mo (thresholds, sensing, pacing burden, magnet response)<br>• Identify unknown hardware via card, app, company records, or CXR (coil = ICD; RA + RV capsules = dual-chamber leadless) | • Physician leads recommendations (industry-employed allied professionals must NOT bear primary responsibility per HRS 2023)<br>• High VA burden or recent ICD therapy prompts cardiac evaluation pre-surgery |
| Phase 2: Day of procedure and intraprocedural | • Review plan for interval changes and test magnet response in monitored setting<br>• Continuous telemetry plus plethysmography or arterial BP backup if EMI degrades ECG<br>• Apply bipolar cautery, contralateral lower-limb return pad, and monopolar bursts <=5 s; avoid whole-body return pads | • External defibrillator/transcutaneous pacing pads immediately ready if ICD deactivated<br>• Telemetry pacing spikes are algorithmic and may disappear at low output |
| Phase 3: Postprocedural restoration | • Re-enable ICD therapies and restore baseline programming BEFORE leaving monitored care<br>• Document all reprogramming in the EHR<br>• Interrogate device after cardiac arrest, ICD therapy, external defibrillation, RF ablation, or suspected reset | Patient deaths reported after failure to reactivate ICD therapies post-elective procedures |

### Device-Specific Magnet Responses and Key Caveats

| Device Class | Magnet Response | Critical Clinical Caveat |
| --- | --- | --- |
| Transvenous PM / CRT-P | Asynchronous pacing (VOO/DOO) at manufacturer/battery-specific rate | Abbott/Boston Scientific magnet mode can be programmed off; Biotronik gives 10 asynchronous beats then reverts; test pre-op |
| Medtronic Micra VR/AV (leadless) | None | Must reprogram to VOO if pacing-dependent with EMI above umbilicus; cannot be palpated |
| Abbott Aveir VR/DR (leadless) | VOO/DOO at 100 bpm x 5 s, then battery-based rate | Intracardiac depth and body habitus impede activation; verify before OR entry |
| Transvenous ICD / CRT-D | Inhibits tachytherapy detection/delivery; NO effect on pacing | Oversensing and pacing inhibition still occur; Biotronik auto-reactivates after 8 h continuous magnet |
| S-ICD (Boston Scientific) | Inhibits tachytherapy | No long-term or emergency bradycardia pacing; ring magnet placed directly over left midaxillary generator |
| EV-ICD (Medtronic) | Inhibits tachytherapy | Pause-prevention pacing (40 bpm) unaffected; ATP and emergency bradycardia pacing available |
| Implantable loop recorder (ILR) | Magnet may trigger data communication | Negligible surgical risk; download prior data, log procedure time, remove if inside incision |

- **Pacing dependency under anesthesia:** Autonomic shifts and anesthetic agents can unmask or increase pacing dependency; even non-dependent patients may lack adequate intrinsic rate for surgical hemodynamics ([[sources/periop-cied-aha-2024|AHA 2024 Peri-op CIED]], rating: high).
- **Magnet and battery limits:** Magnet responses become unpredictable near end-of-service battery voltage; low battery also heightens EMI susceptibility because protection circuitry depends on battery current.

### EMI Sources and Device-Specific Vulnerabilities

| Source or Hardware Scenario | Risk Mechanism and Level | Mitigation Strategy |
| --- | --- | --- |
| Unipolar cautery above umbilicus (or abdominal generator) | Oversensing, pacing inhibition, inappropriate ICD shock/ATP; reset uncommon | Bipolar cautery preferred; monopolar bursts <=5 s; contralateral lower-limb return pad |
| Unipolar cautery below umbilicus (return pad below) | Low EMI risk; bipolar >5 cm from CIED rarely interferes | Usually no reprogramming needed |
| RF catheter ablation | High risk with prolonged energy near leads; lead damage/threshold shift | Check sensing, impedance, and thresholds post-ablation |
| Therapeutic radiation (photon >6 to 10 MV or >2 Gy) | Most common cause of soft-error reset (secondary neutrons) or hard error (direct beam) | Limit beam energy (<=6 to 10 MV), shield/avoid direct beam; weekly check if >10 MV (ESC 2021) |
| GI electrosurgery, APC, lithotripsy, nerve stimulators, LVAD | Oversensing, reset, or inappropriate shocks (LVAD frequently interacts) | Advance EP consultation and tailored monitoring |
| Ipsilateral central venous access / dual-coil ICD wires | Venous stenosis, infection, dislodgement, VA induction, or HV circuit shorting | Avoid ipsilateral access; keep guidewires clear of dual-coil leads |
| Conduction system pacing (HBP vs LBBAP) | HBP carries higher risk of threshold rise or microdislodgement than RV or LBBP | Monitor thresholds closely after nearby instrumentation |
| S-ICD / EV-ICD widely spaced sensing | Higher EMI susceptibility than transvenous bipolar sensing | Keep generator and defibrillation coil out of cautery current path |

### ESC 2021 Implantation Workflow and Complication Rates

| Perioperative / Procedural Element | ESC 2021 Grade | Reported Complication Rates (ESC 2021 Table 12) |
| --- | --- | --- |
| IV antibiotic prophylaxis within 1 h of incision | I/A | CIED infection <12 mo: 0.7% to 1.7% (>12 mo: 1.1% to 4.6%) |
| Chlorhexidine-alcohol over povidone-iodine-alcohol | IIa/B | Any CIED complication: 5% to 15% |
| Cephalic or axillary vein first choice (subclavian 7.8x higher complications) | IIa/B | Pneumothorax: 0.5% to 2.2%; DVT: 0.1% to 2.6% |
| Normal saline pocket rinse; multiple fluoro views; quadripolar CS lead | IIa/C | Lead reintervention: 1.0% to 5.9% (LV 4.3%, RA 2.3%, RV 2.2%) |
| Antibacterial envelope (reinterventions / high-risk) | IIb/B | WRAP-IT: 0.7% vs 1.2% (HR 0.60, P=0.04; see [[concepts/CIED-Infection-and-Lead-Extraction]]) |
| Mid-ventricular septal pacing (high perforation risk) | IIb/C | Cardiac perforation: 0.3% to 0.7%; CS dissection/perforation: 0.7% to 2.1% |
| Avoid heparin bridging | III/A | Pocket hematoma: 2.1% to 5.3% |
| Delay implantation during fever until afebrile >=24 h | III/B | 30-day mortality: 0.8% to 1.4%; TR: 5% to 15%; PM syndrome: 1% to 20% |

- **Temporary pacing note:** Transvenous temporary pacing increases permanent CIED infection risk and carries perforation, delirium, and dislodgement risks. Prefer the shortest duration possible, use jugular access if ipsilateral permanent implant is planned, and deploy an active-fixation externalized lead for prolonged bridging (ESC 2021 IIa, C) ([[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021 Pacing]], rating: very high).

### MRI and Radiotherapy Protocols

| Modality | Scenario | Recommendation and Monitoring |
| --- | --- | --- |
| MRI | Entire system MRI-conditional (generator + all leads) | Safe under labeled conditions and institutional protocol (ESC 2021 I/A) |
| MRI | Non-MRI-conditional intact system (no abandoned/epicardial/damaged leads) | Scanning permissible under structured institutional protocol (ESC 2021 IIa/B) |
| MRI | Abandoned transvenous leads | Consider only if no alternative imaging exists (ESC 2021 IIb/C) |
| MRI | Implantable loop recorder (ILR) | Minimal device risk; local imaging artifact possible |
| Radiotherapy | Photon energy <=6 to 10 MV, cumulative dose <=2 Gy | Low risk; comprehensive PM check before and after course; avoid direct beam |
| Radiotherapy | Cumulative dose >2 Gy (moderate) or >10 Gy (high risk) | Estimate/measure dose to device and shield; rare relocation only if blocking tumor plan |
| Radiotherapy | Neutron-producing beam >10 MV (or proton therapy) | Weekly comprehensive PM evaluation during treatment (ESC 2021 Figure 15); proton data limited |

## Other Subtopics & Evidences

### Remote Monitoring, Leadless Nuances, and Sports
- **Remote monitoring:** Reduces in-office visits (ESC 2021 I, A) and monitors recalled/advisory hardware (I, C); stable single- and dual-chamber pacemakers with remote monitoring can extend in-office checks to 24 months (IIa, A), while CRT-P and HBP use remote checks every 6 months with annual in-office visits ([[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021 Pacing]]).
- **Leadless device nuances:** Both Medtronic Micra and Abbott Aveir can be programmed off (unlike most transvenous pacemakers); rate response uses an accelerometer in Micra and blood temperature in Aveir ([[sources/periop-cied-aha-2024|AHA 2024 Peri-op CIED]]). See [[concepts/Leadless-Pacemakers]].
- **Sports participation:** Avoid contact sports (e.g., rugby, martial arts) to prevent pocket hematoma or lead damage; use protective shields for ball sports and consider lateral access or submuscular placement based on arm dominance ([[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021 Pacing]]).

## Knowledge Gaps
- **Limited RCT evidence for workflows:** Most perioperative CIED recommendations rest on expert consensus rather than randomized trials comparing anesthesia-based, EP-based, or hybrid care models ([[sources/periop-cied-aha-2024|AHA 2024 Peri-op CIED]]).
- **Remote programming absent:** Most devices lack remote reprogramming capability, keeping in-person staffing mandatory for surgical reprogramming.
- **Proton radiotherapy uncertainty:** Secondary neutron production exceeds photon beams, yet clinical CIED data remain insufficient for formal guidance ([[sources/Cardiac-Pacing-Cardiac-EHJ-2021|ESC 2021 Pacing]]).
- **Abandoned leads in MRI:** Safety evidence remains limited (ESC 2021 IIb, C), and device-specific exceptions continue to evolve.

## Related Topics & Sources

### Related Topics
- [[concepts/Perioperative-Cardiovascular-Assessment]]: broader AHA 2024 perioperative evaluation framework
- [[concepts/Leadless-Pacemakers]]: Micra and Aveir design, indications, and perioperative magnet differences
- [[concepts/CIED-Infection-and-Lead-Extraction]]: infection prevention, WRAP-IT, diagnosis, and extraction
- [[concepts/Permanent-Pacing-Indications]]: primary device selection and pacing indications
- [[concepts/Conduction-System-Pacing]]: HBP and LBBAP threshold and dislodgement considerations
- [[concepts/Conduction-System-Pacing]]: elevated perioperative threshold/microdislodgement risk
- [[concepts/Conduction-System-Pacing]]: more stable perioperative threshold profile than HBP
- [[entities/S-ICD-and-EV-ICD]]: subcutaneous and extravascular ICD perioperative precautions
- [[entities/Atrial-Fibrillation]]: SVT triggers for inappropriate ICD shocks perioperatively
- [[entities/Heart-Failure]]: CRT perioperative management and ICD indications
- [[entities/DCM]]: common ICD/CRT indication
- [[entities/HCM]]: common ICD indication

### Sources
- [[sources/periop-cied-aha-2024]]
- [[sources/Cardiac-Pacing-Cardiac-EHJ-2021]]
