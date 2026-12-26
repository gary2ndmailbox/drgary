---
dg-publish: true
title: "Direct-to-Consumer Genetic Testing (DTC-GT)"
tags: [genetic-testing, direct-to-consumer-genetics, polygenic-risk-score, pharmacogenomics, precision-medicine]
last_updated: 2026-12-26
aliases: ["DTC Genetic Testing", "DTC-GT"]
summary: "Consumer-initiated genetic tests covering monogenic CVD risk, polygenic risk scores, and pharmacogenomics (>33 million tests in 2022); insufficient for routine CVD care and require CLIA/accredited confirmation before clinical action."
---

# Direct-to-Consumer Genetic Testing (DTC-GT)

## Introduction

Direct-to-consumer genetic testing (DTC-GT) markets monogenic risk, polygenic risk scores (PRS), and pharmacogenomics directly to consumers without clinician gatekeeping (>33 million tests in 2022) ([[sources/consumer-genetictest-aha-2025|AHA 2025 DTC-GT]], rating: high). Insufficient evidence supports routine DTC-GT in cardiovascular care, and SNP-chip limitations require accredited clinical confirmation before changing therapy or initiating family screening ([[sources/incident-gene-aha-2023|AHA 2023 Incidental]], rating: high).

## Summary of Guidelines and Expert Consensus

| Domain | Major Clinical Stance | Key Differences | Consensus Grade |
| --- | --- | --- | --- |
| Routine CVD use & confirmation | AHA 2025 finds insufficient evidence for routine DTC-GT in CVD care; mandate **CLIA-certified / accredited confirmation** for all actionable monogenic DTC findings before clinical action | • Exception: FDA waived confirmatory testing in 2020 specifically for 23andMe *CYP2C19* (clopidogrel/citalopram)<br>• No dedicated HK IMACE DTC-GT guideline | AHA 2025 / 2023: Scientific statements (no formal COR/LOE) |
| Regulation & privacy | Pure DTC-GTs remain largely unregulated and **outside HIPAA**; hybrid clinician-mediated tests fall under FDA 2024 LDT phased oversight; 23andMe is the sole FDA-authorized DTC company | • Third-party raw-data reinterpretation apps are unregulated<br>• GINA 2008 excludes life, disability, and long-term care insurance | Regulatory status (US FDA / CMS CLIA / FTC) |
| PRS, cascade, and athletes | Do **not** use unvalidated DTC PRS or athletic talent prediction for clinical decisions; engage genetic counselors for confirmed findings; DTC companies do not facilitate cascade screening | • No DTC PRS holds FDA clearance<br>• Traditional cascade adoption is <50%, and no DTC-specific cascade guideline exists | AHA 2025: Scientific statement; [[sources/lipid-aha-2026\|AHA 2026 Lipid]] (very high) |

Sources: [[sources/consumer-genetictest-aha-2025|AHA 2025 DTC-GT]] (high), [[sources/incident-gene-aha-2023|AHA 2023 Incidental]] (high), [[sources/lipid-aha-2026|AHA 2026 Lipid]] (very high).

## Detailed Discussion

### Three DTC-GT Categories and Technical Limitations

| Category | Typical Method | Clinical Scope / Examples | Key Limitation |
| --- | --- | --- | --- |
| Monogenic CVD risk | SNP-chip (most common) or NGS | FH (*LDLR*, *APOB*, *PCSK9*), DCM/HCM/ACM, *TTR*/*GLA*/*GAA*, LQTS/BrS/CPVT, HTAD (listed in ACMG SF v3.2+) | SNP-chips miss rare/novel variants (**high false-negative rate**; negative DTC never excludes inherited CVD) |
| Polygenic risk scores (PRS) | SNP-chip | CAD, AF relative risk | No FDA clearance; opaque weights; poor non-European ancestry transfer; must integrate clinical risk factors |
| Pharmacogenomics | SNP-chip (23andMe: 33 variants / 8 genes) | *CYP2C19* (clopidogrel, citalopram), *SLCO1B1* (statin myopathy), *CYP2D6*, *CYP2C9* | 99% carry ≥1 PGx variant; follow CPIC (`cpicpgx.org`) and FDA tables; raw-data apps unregulated |

### Six-Step Clinical Workflow for Patient-Brought DTC-GT Results

| Step | Action | Key Check / Referral |
| --- | --- | --- |
| 1. Review report | Query ClinVar/ClinGen; verify ACMG/AMP curation | Do not trust vendor assertions or third-party apps at face value |
| 2. Nonactionable findings | Low PRS, absent risk data, or negative monogenic (no FH/symptoms) | Reassure; no further testing in most cases |
| 3. Confirm monogenic hits | Order CLIA/accredited clinical sequencing | Required before therapy, imaging escalation, or cascade |
| 4. Bayesian workup | 3-gen pedigree, exam, lipid/ECG/EST/echo/CMR | Apply [[concepts/Incidental-and-Secondary-Cardiovascular-Variants\|AHA 2023 Bayesian framework]] |
| 5. Engage genetic counselor | System, vendor telehealth, or independent GC | Addresses anxiety, VUS uncertainty, and GINA privacy limits |
| 6. Cascade (P/LP only) | Offer family testing only after accredited confirmation | Never cascade unconfirmed DTC hits or VUSs |

### ACCE Quality Domains and Special Populations

- **ACCE framework (44 questions):** Analytical validity, Clinical validity (FDA-reviewed only for authorized 23andMe tests), Clinical utility (gene-first FH screening likely cost-effective ≤50 y; behavioral change evidence mixed), and Ethical/legal/social implications ([[sources/consumer-genetictest-aha-2025|AHA 2025]]).
- **Special groups:** Not supported for **athletes** (talent/training); useful with confirmation for **adoptees** lacking family history; caution around *APOE* ε4 in **aging** users; widens disparities via self-pay costs and digital divide in **limited-resource communities**.

## Other Subtopics & Evidences

- **Clinician-brought reality:** Despite advising against routine DTC-GT, AHA 2025 supplies an operational workflow because patients routinely present results to primary care and cardiology clinics ([[sources/consumer-genetictest-aha-2025|AHA 2025]]).

## Knowledge Gaps

- **No DTC cascade guidelines:** Family-letter and follow-up responsibility between vendors, patients, and health systems remains undefined.
- **Regulatory inconsistency:** FDA removed confirmatory testing for 23andMe *CYP2C19* while clinical statements still advise confirmation for actionable findings broadly; hybrid vs DTC PRS boundaries are blurring.
- **Equity gap:** Higher VUS rates and weak PRS transferability risk worsening cardiovascular disparities in non-European populations.

## Related Topics & Sources

### Related Topics
- [[concepts/Cardiogenetics]] · [[concepts/Incidental-and-Secondary-Cardiovascular-Variants]] · [[concepts/Variant-Interpretation-and-Cardiogenetic-Workflow]] · [[concepts/Cascade-Family-Screening]]
- [[concepts/Genetic-Testing-in-Cardiomyopathy]] · [[concepts/Pharmacogenomics-in-HF]] · [[concepts/Polygenic-Risk-Score]] · [[concepts/ASCVD-Risk-Assessment]] · [[concepts/Familial-Hypercholesterolemia]]

### Sources
- [[sources/consumer-genetictest-aha-2025]]
- [[sources/incident-gene-aha-2023]]
- [[sources/lipid-aha-2026]]
