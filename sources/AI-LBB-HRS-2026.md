---
dg-publish: true
title: "A Semi-Automated Tool Improves the Reproducibility of Physiology-Based Electrocardiographic Criteria Quantification for Left Bundle Branch Capture Assessment"
date_ingested: 2026-11-26
source_type: original article
Citation: "Garnier J, Frints S, Klein F, van Koll J, Rijks J, Luermans J, Vernooy K, Meiburg R, Nguyen UC. A semi-automated tool improves the reproducibility of physiology-based electrocardiographic criteria quantification for left bundle branch capture assessment. Heart Rhythm. 2026 (journal pre-proof). doi:10.1016/j.hrthm.2026.11.025"
DOI: "https://doi.org/10.1016/j.hrthm.2026.11.025"
tags: [left-bundle-area-pacing, conduction-system-pacing, electrocardiography, ecg-criteria, reproducibility]
rating: low
tier: supplementary
raw_path: raw/AI-LBB-HRS-2026.md
---

# A Semi-Automated Tool Improves the Reproducibility of Physiology-Based Electrocardiographic Criteria Quantification for Left Bundle Branch Capture Assessment

## Authors, Journal, Affiliations, Type, DOI
- **Authors:** Julien Garnier, MSc; Sylvia Frints; Florien Klein, MD; Johan van Koll, MD; Jesse Rijks, MD; Justin Luermans, MD, PhD; Kevin Vernooy, MD, PhD; Roel Meiburg, PhD; Uyen Chau Nguyen, MD, PhD. Garnier and Frints are joint first authors; Meiburg and Nguyen joint last authors
- **Affiliations:** Department of Cardiology, Maastricht University Medical Center+, Cardiovascular Research Institute Maastricht (CARIM); Department of Biomedical Engineering, Eindhoven University of Technology, the Netherlands
- **Journal:** *Heart Rhythm* 2026, journal pre-proof (PII S1547-5271(26)03008-0). Received 13 August 2026; revised 28 October 2026; accepted 14 November 2026
- **Type:** Original article — a **research letter**, main text **484 words**, reporting a single-centre method-comparison study of measurement reproducibility
- **DOI:** 10.1016/j.hrthm.2026.11.025
- **Ethics and disclosures:** local ethics committee and institutional review board approval (METC 2019-1313); Declaration of Helsinki; the authors report no conflicts of interest

## Overview
Assessment of physiology-based ECG criteria — V6 R-wave peak time, the V1–V6 interpeak interval and QRS duration — is what confirms conduction system capture during left bundle branch area pacing, and it is done by hand with calipers. Because capture-type interpretation was recently shown to have limited inter- and intra-observer reproducibility among experienced cardiologists, the Maastricht group built a Python 3 tool that combines automated signal processing with user checkpoints and tested whether it makes the measurements reproducible. In 48 intra-procedural ECGs read twice by each of three experienced readers, mean intra-observer ICC rose from 0.49 to 0.88 and mean inter-observer ICC from 0.49 to 0.85, with the largest gain in QRS duration, the least reliable parameter when measured manually. The study demonstrates precision, not accuracy: there is no invasive reference standard, the readers are from the developing centre, and only 14.7-second intra-procedural recordings from one electrophysiology system were tested.

## Keywords
semi-automated tool, left bundle branch area pacing, electrocardiographic criteria quantification, 12-lead ECG, reproducibility

## Key Takeaways

### The Problem
- Physiology-based criteria per the EHRA consensus are assessed intra-procedurally on the electrophysiology recording system or post-procedurally on paper ECGs, generally by manual caliper measurement
- Capture-type interpretation was shown to have limited inter- and intra-observer reproducibility among experienced cardiologists; the authors hypothesised that manual quantification of the underlying criteria contributes to that variability
- The study therefore asks a narrow, measurable question: does standardising the measurement improve agreement on the numbers?

### The Tool
- Written in **Python 3**; accepts standard digital ECG files (**.pdf** or **.txt**)
- Automated signal processing with **user verification at predefined clinical decision points**:
  1. **Beat selection** — automatically detected paced beats are displayed for the user to exclude non-captured, premature or noisy complexes
  2. **Median beat construction** — from all selected paced beats, minimum **n ≥ 3**
  3. **Marker detection** — pacing spike, R-wave peaks and QRS offset detected automatically using **NeuroKit2**, displayed on the median beat for optional adjustment
- Reports **V6 R-wave peak time (V6RWPT)**, **V1–V6 interpeak interval** and **QRS duration**, with V6RWPT and QRS duration measured from the pacing spike

### Validation Design
- **48 patients** who underwent LBBAP implantation at Maastricht University Medical Center+
- **Intra-procedural 12-lead ECGs** (14.7 ± 0.3 s) acquired during **unipolar pacing at constant output**, exported from the electrophysiology system (LabSystem PRO, Boston Scientific)
- **Three experienced ECG readers** (FK, JK, UCN) independently assessed all ECGs by both conventional manual measurement and the semi-automated tool
- **Manual method:** a single beat selected by the user, custom-made software with digital calipers and a zoom function
- Each observer performed **two assessments with each method**, allowing both intra- and inter-observer agreement
- Reproducibility quantified with **absolute-agreement intraclass correlation coefficients, ICC(2,1)**

### Results

| Parameter | Intra-observer ICC, manual → tool | Inter-observer ICC, manual → tool |
|---|---|---|
| Mean across V6RWPT, V1–V6 interpeak, QRS duration | **0.49 → 0.88** | **0.49 → 0.85** |
| QRS duration (least reproducible parameter) | **0.27 (95% CI 0.09–0.43) → 0.76 (0.54–0.93)** | **0.29 (95% CI 0.14–0.41) → 0.73 (0.53–0.88)** |

- Agreement improved for **all three parameters** in both intra- and inter-observer analyses
- QRS duration was both the **least reproducible** measurement manually and the one that **improved most** with the tool
- Per-parameter point estimates and confidence intervals for V6RWPT and the V1–V6 interpeak interval appear in Figure 1C only, not in the text

### Conclusion
- A semi-automated approach to LBBAP ECG analysis substantially improved intra- and inter-observer reproducibility of clinically relevant physiology-based criteria versus conventional manual assessment
- Combining automated marker detection with user verification "may support more standardized and reliable assessment of conduction system capture" during LBBAP

## Limitations of the document
- **Precision is not accuracy.** The study measures agreement between observers, not correctness: no invasive His–Purkinje or left conduction system recording was used, and no independent capture-type reference standard was applied. A tool that places a marker consistently but in the wrong place scores higher on ICC by the same mechanism
- **Readers were not independent of the tool.** The three readers are from the developing institution and two are co-authors; no external centre tested the tool, so agreement may reflect a shared convention built into both the tool and the readers
- **The task was marker placement, not diagnosis.** Agreement on V6RWPT, interpeak interval and QRS duration is not agreement on LBBP versus LVSP; the letter does not report whether capture-type classification agreement improved, which is the clinical problem it was motivated by
- **A research letter of 484 words.** Methodological detail is minimal: no blinding procedure, no reader training or washout interval, no per-parameter confidence intervals in the text, and no sample-size or power calculation
- **Narrow technical scope.** One centre, one electrophysiology system (LabSystem PRO, Boston Scientific), intra-procedural unipolar pacing at constant output, 14.7-second recordings. Not tested on paper ECGs or outpatient follow-up recordings, nor on bipolar, anodal or other-vendor configurations
- **Judgement remains in the loop.** Beat inclusion/exclusion and marker adjustment are user decisions, so the tool standardises the arithmetic rather than removing the observer
- **Availability is not stated.** The letter does not say whether the Python tool is released, licensed or otherwise obtainable, which limits both replication and the claim that the approach can be adopted
- **Journal pre-proof.** The version assessed is not the version of record and may change during copyediting

## Key Concepts Mentioned
- [[concepts/LBBAP-Capture-Criteria]] — the criteria being quantified; the paper addresses measurement reliability rather than criterion validity
- [[concepts/Left-Bundle-Branch-Area-Pacing]] — the procedure whose acute assessment depends on these ECG measurements
- [[concepts/Electrical-Resynchronization-Metrics]] — paced QRS duration as a resynchronisation metric, and the recurring problem of its measurement variability
- **V6 R-wave peak time (V6RWPT)** — stimulus-to-V6-R-peak interval, measured here from the pacing spike
- **V1–V6 interpeak interval** — difference between the R-wave peaks in V1 and V6
- **Paced QRS duration** — measured from the pacing spike; the least reproducible of the three parameters manually
- **Median beat** — signal-averaged beat constructed from ≥3 selected paced beats, the basis for marker detection
- **Intraclass correlation coefficient, ICC(2,1)** — absolute-agreement two-way random-effects model, the reproducibility statistic
- **NeuroKit2** — open-source Python toolbox for neurophysiological and ECG signal processing, used for marker detection

## Key Entities Mentioned
- **Maastricht University Medical Center+ (MUMC+)** and **CARIM** — the single investigating centre
- **Eindhoven University of Technology**, Department of Biomedical Engineering — co-affiliation of the senior engineering authors
- **LabSystem PRO (Boston Scientific)** — the electrophysiology recording system from which the ECGs were exported
- **NeuroKit2** — the Python toolbox used for automated ECG marker detection (Makowski et al., *Behav Res Methods* 2021;53:1689–1696)
- **EHRA** — publisher of the conduction system pacing consensus statement whose criteria are quantified here ([[sources/csp-ehra-2023]])
- **Elsevier / Heart Rhythm Society** — publisher and society for *Heart Rhythm*
- **van Koll et al., *Heart Rhythm* 2025;22:3218–3227** — the reproducibility study of capture-type judgement that motivated this tool (cited as reference 2; no wiki page)

## Wiki Pages Updated
- Created: wiki/sources/AI-LBB-HRS-2026.md (supplementary tier; not indexed)
- Updated: wiki/concepts/LBBAP-Capture-Criteria.md
- Updated: wiki/concepts/Electrical-Resynchronization-Metrics.md
