---
dg-publish: true
title: "LBBAP Implantation Technique"
tags: [left-bundle-area-pacing, conduction-system-pacing, implantation-technique, cardiac-pacing]
last_updated: 2026-12-26
aliases: ["LBBP Implant Technique"]
summary: "Stepwise transvenous, transseptal LBBAP implantation guide covering septal anatomy, lumenless vs stylet-driven leads, fluoroscopic/9-partition/contrast/ICE entry, real-time depth and COI monitoring, perforation and RBB injury prevention, anatomical workarounds, and electrical programming."
---

# LBBAP Implantation Technique

## Introduction

LBBAP implantation places a pacing lead transvenously across the interventricular septum to the left subendocardial surface to capture the left bundle branch or adjacent septal myocardium. Rather than relying on a single anatomical coordinate, the procedure follows a sequence of real-time electrical and imaging checks while advancing the lead ([[sources/csp-ehra-2023|EHRA 2023]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Training and learning curve | • Perform CSP only after adequate training with systematic capture evaluation<br>• Center should ideally offer HBP, LBBAP, and BiVP | • [[sources/melos-lbbap-ehj-2022\|MELOS 2022]]: learning curve rises through 250–270 cases (fluoroscopy/V6RWPT plateau ~110)<br>• Single-center tertiles plateaued at 95% over 126 cases ([[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025 CSP]]) | Advice TO DO (ESC/EHRA 2025; XML omits icon) |
| Entry site and septal depth | • Target mid-septum ≥1.5–2.0 cm below His toward RV apex in RAO 30°; orient 10–40° superior to horizontal in LAO 30–40°<br>• Keep entry >16.1 mm from tricuspid annulus when valve is normal | • [[sources/csp-ehra-2023\|EHRA 2023]]: 15–35 mm from annulus at −10° to 30°<br>• [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]: ≥1.5 cm below His to engage muscular septum and avoid fibrous left surface | Expert consensus (EHRA ≥80%; no COR/LOE) |
| Backup RV lead and AVNA | • Backup RV lead not usually required for LBBAP (unlike HBP)<br>• Prefer LBBAP over HBP when AV node ablation is planned | • Mandatory temporary backup pacing in LBBB or high-grade AVB because sheath-induced RBBB causes CHB ([[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]])<br>• AVNA causes 0% >1 V rise in LBBAP vs 11–14.5% in HBP ([[sources/Indications-Conduction-System-Europace-2025\|ESC/EHRA 2025 CSP]]) | Advice TO DO / May be appropriate (ESC/EHRA 2025; XML omits icons) |
| Microperforation management | • Detect via COI drop, QS morphology, and impedance drop (<450 Ω LLL / <400 Ω SDL)<br>• Reposition overt perforation; do not simply withdraw | • [[sources/csp-ehra-2023\|EHRA 2023]]: observe stable microperforation without anticoagulation (endothelialization protective)<br>• [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]: reposition even with acceptable thresholds | Divergent consensus (no outcome RCT) |
| Electrical targets | • Unipolar/bipolar threshold <1.5 V at 0.5 ms (ideally <1 V)<br>• Bipolar sensing ideally >4 mV; verify V6RWPT and terminal R in V1 | • [[sources/lbbap-beginners-guide-hrs-2019\|HRS Guide 2019]]: CRT port wiring depends on rhythm (AF: atrial port; SR: LV port)<br>• Document anodal and ns-to-s transition thresholds; routine high-output anodal pacing optional | Expert consensus (EHRA ≥80%; no COR/LOE) |

*Note on grading:* [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025 CSP]] XML (`PMC11957271`) omits graphical strength-of-evidence icons; only verbatim advice headers are cited.

## Detailed Discussion

### Applied Anatomy and Histology

| Structure | Key Dimensions / Variability | Procedural Implication |
| --- | --- | --- |
| **His bundle & membranous septum** ([[sources/lbb-anatomy-jacccase-2020\|JACC Case 2020]]) | • AVN-to-His transition superior in 58.5%, inferior in triangle of Koch in 41.5%<br>• Membranous septum 4.6 ± 1.5 mm (1–9 mm); interventricular part minimal/absent in ~60% | Variable landmark explains shifting target depth and His-to-apex orientation |
| **Left bundle branch origin** ([[sources/lbb-anatomy-jacccase-2020\|JACC Case 2020]]; [[sources/ice-guided-plbb-circep-2023\|ICE 2023]]) | • Width <1–14 mm; non-branching segment 1–3 mm in 75–85%<br>• Main trunk runs 10–15 mm apically; ICE places proximal LBB 10–20 mm from TA (4.5 ± 1.1 cm²) | Transseptal leads typically land in the mid-septum; 3 fascicles (anterior, septal/middle, posterior) match Durrer's 3 LV islands within 5 ms |
| **Histology & sheath** ([[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]) | • 15–20 mm subendocardial structure in basal muscular septum inside connective-tissue sheath<br>• Pale conduction myocytes 0.2–1 mm thick (1–25 cell layers) mixed with fibrofatty tissue | • Connective-tissue density alters potential amplitude, threshold, and selectivity<br>• Adipose infiltration begins after age 50 (nodes/His bifurcation) |
| **Fascicular targets** ([[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]) | • Superior (anterior) fascicle is thinnest<br>• Inferior (posterior) fascicle is thickest, shortest, and broadest | Target inferior/posterior zone when proximal attempts hit fibrous tissue |
| **Septal depth rule** ([[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]) | • Target ≥1.5 cm below His (optimal ~2 cm on His-to-apex line)<br>• 1–1.5 cm below His risks left fibrous surface | Reposition more distally and inferiorly if septal stiffness/fibrosis impairs capture |

### Leads and Delivery Systems

| Feature | Lumenless (Medtronic 3830) | Stylet-Driven (Solia S / Tendril STS / Ingevity+) |
| --- | --- | --- |
| Body and helix | 4.1 Fr, cable conductor, no lumen; fixed isodiametric exposed helix | 5.6–6.0 Fr, hollow stylet lumen; extendable/retractable helix |
| Delivery sheaths | C315 His (fixed double curve) or C304 (deflectable) | Selectra 3D; CPS Locator 3D / Direct; SSPC 2/3 |
| Support and pacing | Less support ("floppy"), requires perpendicularity; separate rotational adapter for pacing | Stiffer sheath + stylet give torque/push (can penetrate off-axis, though selectivity drops); crocodile clamp on stylet allows continuous unipolar pacing/impedance |
| Failure mode & durability | • Extraction: no locking stylet; fixed helix can avulse myocardium<br>• Bench 10-yr fracture 0.02%; LIFE-LBBAP **2/5,609 (0.04%)** fracture, all proximal to ring (3-yr KM 99.9%) | • Helix retraction, entanglement, deformation/fracture; stiffer, arguably higher perforation<br>• LIFE-LBBAP **10/2,646 (0.4%; all Solia S)** fracture in distal interelectrode segment (3-yr KM 98.6%; **aHR 21.6**, 3.4 to 133; P<0.001) |

*Sources: [[sources/lumenless-vs-stylet-leads-jcm-2024|JCM 2024]], [[sources/csp-ehra-2023|EHRA 2023]], [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025 CSP]], [[sources/Lead-Integrity-Failure-JACCEP-2025|LIFE-LBBAP 2025]].*

- **LIFE-LBBAP lead-handling safeguards (n=8,255; 99.7% overall survival, 12 fractures [0.15%]):** No fractured lead had its ring electrode fully embedded (depth 7 to 14 mm). Maintain maximal delivery-sheath coverage up to the septal entrance with coaxial force to avoid kinking flexible SDL interelectrode segments; screen continuously in LAO during screwing; inspect multi-view final slack to prevent interlead contact (especially ICD coils); and keep femoral snare tools ready for extraction of fragmented distal segments. ([[sources/Lead-Integrity-Failure-JACCEP-2025|LIFE-LBBAP 2025]], rating: medium)

- **SDL helix-retraction countermeasures:** (1) **Pretension** (extend helix, turn stylet tool 10–15 turns clockwise, push over silicone seal to store torque; Solia S); (2) **integrated locking tools** (Abbott co-rotates inner/outer coils); (3) **home-made silicone-cut lead cap** bridging stylet guide and outer body (Ingevity+). No universal locking system exists; **counter-torque during rotation signals failed penetration/entanglement**, risking unretrievable helix fracture ([[sources/lumenless-vs-stylet-leads-jcm-2024|JCM 2024]], rating: medium).
- **Multicenter SDL registry (8 Belgian hospitals, n=353):** Solia S60/Selectra 3D achieved **334/353 (94.6%)** success across experienced EPs (>5 yrs), independent of volume (median 25, range 5–162; 97 ± 3%, P = .75): threshold 0.6 ± 0.4 V at 0.4 ms (12-mo 0.7 ± 0.3 V, P = .291, n=67 [19%]), R-wave 10 ± 5 mV, QRS 126 ± 21 ms, Stim-LVAT 74 ± 17 ms, depth 13 ± 2 mm, 2.2 ± 1.9 attempts; capture was 57% nsLBBP, 16% sLBBP (73% LBB), 27% LVSP, and LBB potential in **14%** ([[sources/stylet-lbbap-jce-2022|SDL 2022]], rating: medium).

### Stepwise Entry-Site Selection and Imaging Guidance

| Strategy | Protocol / Coordinate Target | Key Performance / Caution |
| --- | --- | --- |
| **Standard fluoroscopy** ([[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]]) | • RAO 30°: His-to-RV-apex line, advance 1–1.5 cm inferiorly with CCW torque; Liu sector **15–35 mm from TA at −10° to 30°**<br>• LAO 30–40°: confirm perpendicularity + small contrast puff for RV septal contour<br>• Pre-fixation QRS: V1 "W" notch, II > III (discordant II/III), discordant aVR/aVL | • Tangential RAO sheath prevents perpendicular entry<br>• Keep >16.1 mm from TA when valve is normal (≤16.1 mm predicts TR worsening; [[sources/tricuspid-regurgitation-lbbap-hrs-2023\|TR 2023]])<br>• Advance over wire first to avoid septal leaflet entrapment; require R >5 mV + robust COI before fixation |
| **9-partition grid** ([[sources/lbbap-9-partition-hrs-2020\|HRS 2020]], rating: medium) | • RAO 30°: identify ventricular contraction ring (CT = valves)<br>• Divide IVS ring-to-apex into 3×3 = 9 partitions | • 11/11 His leads in partition 2; **33/35 (94.3%) LBB leads** at 2/5 junction<br>• Tip-to-NCC/RCC: 3.8 ± 0.6 cm (LBB) vs 1.9 ± 0.2 cm (His)<br>• Same 45-pt derivation/validation; 2-D RAO cannot resolve septal depth |
| **Contrast-guided entry** ([[sources/contrast-guided-lbbap-hrs-2021\|HRS 2021]], rating: medium) | • Opacify TA via second C315 sheath (10–15 mL) in RAO 30°<br>• Fan-shaped target **15–35 mm from summit at 110–230°** (10–20 mm distal to annulus) | • RCT (n=60): procedure **66.8 vs 85.5 min**, fluoro **7.8 vs 11.1 min**, attempts **2.03 vs 2.96**, LBB potential **79.3% vs 46.4%**<br>• Procedural gain only; LVAT/QRS/thresholds identical |
| **ICE guidance** ([[sources/ice-guided-plbb-circep-2023\|ICE 2023]], rating: high) | Direct visualization of proximal LBB target zone (10–20 mm from TA) | • RCT (n=101): attempts **1.43 ± 0.62 vs 1.98 ± 0.75 (P = 0.0002)**, procedure **26 ± 8 vs 43 ± 9 min**, fluoro **7.4 ± 1.8 vs 10.7 ± 2.4 min**<br>• LBB trunk **46.8% vs 25% (P = 0.031)**; PLBB **91.5% vs 72.7% (P = 0.0267)**; single-center, experienced operators |

### Septal Crossing and Fuwai Procedural Framework

- **Orientation and RAO checks:** Orient **10–40° (usually 20–30°) superior to horizontal in LAO 30–40°**. In RAO, posterior course shows no lead progression; anterior course shows no terminal R in V1 despite apparent progression ([[sources/csp-ehra-2023|EHRA 2023]], rating: high).
- **Three rotational behaviors:** **Screwdriver effect** (desired smooth progression), **entanglement** (torque build-up, no advance; reposition, do not force), and **drill effect** (rotations without progress forming a tunnel; change site or increase support).
- **Fuwai framework** ([[sources/lbbap-implant-jce-2019|Fuwai 2019]], rating: medium): **Single-lead** (His marker under RAO 30°, advance 10–20 mm inferior to septal leaflet) vs **dual-lead** (two 3830/C315 systems for enlarged RA/RV or LBBB block mapping). **Stop immediately when RBB delay appears in V1/V2.** Depth bounds: normal septum 6–11 mm, 3830 helix 1.8 mm, helix-to-ring 9 mm (ring capture at 5 V/0.5 ms implies tip near left surface, though not required). Evoked PVCs reflect depth; **slit C315 after placing other leads** to prevent dislodgement.

### Real-Time Depth Monitoring and Continuous Pacing

| Method | What It Shows | Stop / Caution Threshold |
| --- | --- | --- |
| **Fluoroscopy (LAO 30–40°)** ([[sources/csp-ehra-2023\|EHRA 2023]]) | Lead progression | Subtle; insufficient alone |
| **Unipolar paced QRS** ([[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/lead-i-rwpt-lbbap-hrs-2026\|HRS 2026]]) | V6RWPT shortens during advance | • Terminal R in V1: stop and test<br>• If V6 shows rS (SP drops to 10%), use **Lead I RWPT** (82/88 ms; 80% SP in rS, 87.2% overall) |
| **Fixation beats** ([[sources/fixation-beats-hrs-2020\|HRS 2020]], rating: high) | Qr/qR/rsR′ in V1 and/or QRS ≤130 ms at 327/339 final vs 9/939 intermediate sites (SN 96.4%, SP 97.3%, PPV 97.3%, NPV 96.5%) | • Finish rotation episode once seen (15/21 [71.4%] single-episode vs median 3)<br>• Every observed perforation passed the first fixation beat; **perforation beats**: dominant V1 R + descending notch (Marriott's sign), QRS ~190 ms |
| **M-beat** ([[sources/m-beat-jce-2022\|JCE 2022]], rating: medium) | rsR′ in V1, slurred V6 S (>50% rise), rounded aVR terminal deflection (69/210, 32.8%) | Predicts selective capture: SP 96.8%, PPV 98.6%, SN 58.6% (rule-in only) |
| **Impedance** ([[sources/csp-ehra-2023\|EHRA 2023]]; [[sources/impedance-lbbap-jce-2022\|JCE 2022]]) | Rises intraseptally, falls at LV endocardium (stylet vs pin R² = 0.9481, bias 12 ± 37 Ω; drop 143 ± 87 Ω then discrete rise) | **<500 Ω** or **>200 Ω drop** = caution; once at 600 Ω monitor COI closely |
| **Myocardial / Tip-ring COI** ([[sources/coi-lead-depth-hrs-2022\|HRS 2022]]; [[sources/coi-lbbap-hrs-2024\|COI 2024]]) | • Rises to 20–35 mV intraseptally, falls ~10–12 mV subendocardially<br>• Tip COI ≥25% of R wave in 475/513 (92.6%): predicts threshold recovery in 10–20 min (33/47 vs 0/8) | • <3–5 mV or absent tip COI flags 11/11 perforations (SN 100%, SP 94.6%, NPV 100%, PPV 29%)<br>• **Tip/ring COI ratio** correlates with depth (r = −0.624); <1 = microperforation (0.07 ± 0.04; SN 100%, SP 98.2%, NPV 100%) |
| **LBB COI** ([[sources/lbb-current-of-injury-jce-2020\|JCE 2020]], rating: medium) | On LBB potential–V segment; present in 77/115 (67.0%) narrow-QRS pts (3 morphologies) | Low threshold 100% vs 76.3%; selective 54.5% vs 0%; disappearance with V-COI marks perforation |
| **Continuous screwing** ([[sources/coi-lbbap-hrs-2024\|COI 2024]]; [[sources/csp-jaccep-2023\|JACC EP 2023]]) | • Rotatable connector (n=105): COI peak 26.3 ± 11.3 mV, depth 15.1 ± 2.6 mm, perf 3/105 (3.4%), thr 0.76 → 0.61 V<br>• Uninterrupted (n=20) vs interrupted (n=10): selective 70% both (P = .584), 1st-attempt 90% vs 70% | COI morphology (not amplitude: 10.4 vs 11.7 mV RVSP vs sLBBP) guides depth; watch V6RWPT drop ≥10 ms, V1 R′, I/V5/V6 S waves, V5–V6 repolarization |

**Six-station continuous-pacing continuum** (n=97; [[sources/continuous-pacing-lvsp-cjc-2023|CJC 2023]], rating: medium): RVSP (W in V1; n=1) → IVSP1 (last W; Stim-V6RWPT 91.0 ± 13.7 ms) → IVSP2 (W → Qr; 86.9 ± 12.3 ms) → LVS(e)P (RBBB pre-capture; 82.1 ± 10.9 ms; n=9) → NSLBBP (Stim-V6RWPT drop ≥10 ms; 67.1 ± 8.7 ms; 87/97, 89.7%) → SLBBP (fixed V6RWPT + isoelectric interval + discrete EGM; 67.0 ± 9.3 ms; 82/97, 84.5%; each step P < 0.05).

### Perforation Surveillance and Consolidated Thresholds

| Marker | Threshold / Finding | Source / Note |
| --- | --- | --- |
| Unipolar tip COI | ≤2.3 mV | [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]] |
| Sensed COI | <5 mV with QS/rS, rising threshold, loss of fascicular potentials | [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]] |
| COI / ventricular EGM ratio | <25% amplitude (SN 100%, SP 94.6%, PPV 29.0%, NPV 100%) | [[sources/coi-lead-depth-hrs-2022\|HRS 2022]] |
| COI morphology | New QS or RS pattern | [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]] |
| Tip-to-ring COI ratio | Ring COI > tip COI; ratio <1 (SN 100%, SP 96.6% review / 98.2% original) | [[sources/lbbap-anatomy-hrs-2026\|HRS Anatomy 2026]] |
| Unipolar impedance | <450 Ω (LLL) or <400 Ω (SDL), or >20% drop (>200 Ω drop); thr >3 V / contrast leak | • Electrical series (n=212): 14.1% perf, <450 Ω SN 100% / PPV 83% (no imaging; [[sources/septal-perforation-hrs-2022\|HRS 2022]])<br>• SDL registry: 2% (8/353), all asymptomatic/repositioned |
| Delayed perforation | 0.1–0.3% (usually within 1 mo); rare LV thrombus, stroke, VT/VF | Suspected microperforation advancing with systolic twist; echo shadowing mimics perf long term |

## Other Subtopics & Evidences

### Coronary Injury, Septal Hematoma, and RBB Injury

- **Coronary injury / septal hematoma (<1%):** LAD septal perforators are longer (40–80 mm) and more numerous than PDA perforators (~15 mm). **Positive II and III in RAO warns of an anterior trajectory**; rotate CCW posteriorly toward mid-inferior septum. Presents with chest pain, dyspnea, troponin rise, or rare "dry tamponade" (hypoechoic thickened septum); manage conservatively unless expanding/bleeding requires coiling or stenting ([[sources/lbbap-anatomy-hrs-2026|HRS Anatomy 2026]], rating: high).
- **RBB injury:** Transient **8.0–20.4%**, persistent **2.1–8.9%** (clinical significance unresolved). Usually occurs during **sheath withdrawal**, not fixation: keep the lead inside the catheter and withdraw with controlled CCW rotation. Always place a **backup RV lead in LBBB or high-grade AV block** ([[sources/lbbap-anatomy-hrs-2026|HRS Anatomy 2026]], rating: high).

### Anatomical Obstacles and Workarounds

| Obstacle | Mechanism | Recommended Workaround |
| --- | --- | --- |
| Marked RA dilation | Catheter too short, poor torque transfer | Sheath-in-sheath (flexible inner inside supportive outer) |
| Dilated LV/RV + septal fibrosis | Stiff septum, reduced contact/support | Reposition distally/inferiorly; CMR scar map; consider LBBAP + CS LV lead |
| Right pectoral implant | Shorter, vertical subclavian course | Continuous CCW torque, ample slack pre-slit, manual sheath reshaping |
| Thin or scarred septum | Proximal site hits left fibrous tissue | Target ≥1.5 cm below His; pre-procedural imaging |

*Source: [[sources/lbbap-anatomy-hrs-2026|HRS Anatomy 2026]].*

### Electrical Targets, Port Wiring, and Extraction Context

- **Targets & programming:** Threshold **<1.5 V at 0.5 ms (ideally <1 V)**; sensing **>4 mV**; compare unipolar vs bipolar QRS (anodal capture ~3.5 V/0.4 ms trades battery drain for RV delay compensation); enable safety pacing/autocapture and optimize AV delay in LBBB ([[sources/csp-ehra-2023|EHRA 2023]], rating: high). **CRT ports:** chronic AF → atrial port; sinus rhythm → LV port (AV delay for native RBB); IVCD → combine with LV lead ([[sources/lbbap-beginners-guide-hrs-2019|HRS Guide 2019]], rating: high).
- **Extraction (TECSPAM):** Early HBP/LBBAP extraction showed high success/safety, but mean dwell time was only **~2 years**; retained distal fragments may require femoral retrieval ([[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025 CSP]], rating: very high).

## Knowledge Gaps

- **Repositioning threshold after failure:** [[sources/stylet-lbbap-jce-2022|SDL 2022]] averaged 2.2 ± 1.9 attempts (ICE: 1.43–1.98), whereas [[sources/lbbap-implant-jce-2019|Fuwai 2019]] advises against multiple attempts; stopping rules (e.g., 5 attempts / 20 min or 3–4 sites; [[sources/lbbap-avb-hrs-2019|HRS AVB 2019]]) vary by operator and distort published success rates.
- **Detection-dependent complication rates:** Perforation spans **0–14.1%** (2% SDL, 3.6% MELOS, 14.1% electrical-only, 10.2% LLL / 11.6% SDL technical review, 0.08–0.3% delayed); transient/persistent RBBB spans 8.0–20.4% / 2.1–8.9%. Rates cannot be compared without detection definitions ([[sources/lumenless-vs-stylet-leads-jcm-2024|JCM 2024]]; [[sources/lbbap-anatomy-hrs-2026|HRS Anatomy 2026]]).
- **Unrandomized lead choice and expert bias:** No RCT compares LLL vs SDL extraction or complications; SDL volume-independence reflects experienced EPs (>5 yrs), and SDL perforation (2%) and coronary fistula (1.4%) exceeded single-center LLL reports ([[sources/stylet-lbbap-jce-2022|SDL 2022]]).
- **Microperforation conflict:** [[sources/csp-ehra-2023|EHRA 2023]] advises observation if electrically stable (no anticoagulation), whereas [[sources/lbbap-anatomy-hrs-2026|HRS Anatomy 2026]] recommends repositioning regardless; neither has outcome trial backing.
- **Inconsistent success definitions:** MELOS (92.4% success, 21.5% LVSP) and SDL (94.6%, 27% LVSP) both pool LVSP with true LBBP without publishing confirmed-LBB-only success rates.

## Related Topics & Sources

### Related Topics
- [[concepts/Conduction-System-Pacing|Conduction System Pacing (LBBAP & CSP)]]
- [[concepts/LBBAP-Capture-Criteria|LBBAP Capture Criteria]]
- [[concepts/CSP-vs-Right-Ventricular-Pacing|CSP vs Right Ventricular Pacing]]
- [[concepts/CSP-vs-Biventricular-Pacing|CSP vs Biventricular Pacing]]
- [[concepts/Pacing-Induced-Cardiomyopathy|Pacing-Induced Cardiomyopathy]]

### Sources
- [[sources/csp-ehra-2023|EHRA 2023 CSP Implantation]]
- [[sources/Indications-Conduction-System-Europace-2025|ESC/EHRA 2025 CSP]]
- [[sources/csp-jaccep-2023|JACC EP 2023 CSP Review]]
- [[sources/lbbap-beginners-guide-hrs-2019|HRS 2019 Beginner's Guide]]
- [[sources/lbbap-implant-jce-2019|Fuwai Implant Guide (JCE 2019)]]
- [[sources/lbbap-avb-hrs-2019|LBBAP AVB (HRS 2019)]]
- [[sources/lbb-anatomy-jacccase-2020|LBB Anatomy (JACC Case 2020)]]
- [[sources/lbbap-9-partition-hrs-2020|9-Partition Grid (HRS 2020)]]
- [[sources/contrast-guided-lbbap-hrs-2021|Contrast-Guided LBBAP (HRS 2021)]]
- [[sources/ice-guided-plbb-circep-2023|ICE-Guided pLBB (Circ EP 2023)]]
- [[sources/lumenless-vs-stylet-leads-jcm-2024|Lumenless vs Stylet Leads (JCM 2024)]]
- [[sources/stylet-lbbap-jce-2022|Belgian SDL Registry (JCE 2022)]]
- [[sources/Lead-Integrity-Failure-JACCEP-2025|LIFE-LBBAP (JACC EP 2025)]]
- [[sources/melos-lbbap-ehj-2022|MELOS Registry (EHJ 2022)]]
- [[sources/fixation-beats-hrs-2020|Fixation Beats (HRS 2020)]]
- [[sources/m-beat-jce-2022|M-Beat (JCE 2022)]]
- [[sources/coi-lead-depth-hrs-2022|COI Lead Depth (HRS 2022)]]
- [[sources/lbb-current-of-injury-jce-2020|LBB COI (JCE 2020)]]
- [[sources/coi-lbbap-hrs-2024|Continuous COI (HRS 2024)]]
- [[sources/impedance-lbbap-jce-2022|Stylet Impedance (JCE 2022)]]
- [[sources/continuous-pacing-lvsp-cjc-2023|Continuous Pacing Continuum (CJC 2023)]]
- [[sources/septal-perforation-hrs-2022|Septal Perforation (HRS 2022)]]
- [[sources/tricuspid-regurgitation-lbbap-hrs-2023|TR After LBBAP (HRS 2023)]]
- [[sources/lead-i-rwpt-lbbap-hrs-2026|Lead I RWPT (HRS 2026)]]
- [[sources/lbbap-anatomy-hrs-2026|LBBAP Anatomy Review (HRS 2026)]]
