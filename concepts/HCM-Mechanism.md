---
dg-publish: true
title: "HCM: Mechanism"
tags: [hypertrophic-cardiomyopathy, sarcomere, ion-channels, calcium-handling, arrhythmogenesis]
last_updated: 2026-11-24
summary: "Hypertrophic cardiomyopathy (HCM) begins with a sarcomeric protein that generates too much force."
---

# HCM: Mechanism

**Molecular detail.** [[entities/MYBPC3]] — the gene and protein biology of the commonest HCM gene, and itself a sub-hub — with [[concepts/Sarcomere-Biology]] and [[concepts/Haploinsufficiency]] beneath it.

## Definition

Hypertrophic cardiomyopathy (HCM) begins with a sarcomeric protein that generates too much force. The causal variants converge on increased myofilament calcium sensitivity, so that at any given calcium concentration the sarcomere develops more tension and relaxes more slowly — and the hypertrophy, myocyte disarray and interstitial fibrosis are the myocardium's response to that. The arrhythmic phenotype arises separately. Ion channels and calcium handling are remodelled before hypertrophy is visible, so electrical vulnerability and structural severity are two processes running on different clocks. That dissociation is the reason a drug which corrects contractility can relieve obstruction without preventing sudden death. ([[sources/HCM-NEJM-2025]], rating: very high; [[sources/membrane-potential-physrev-2021]], rating: very high)

## Key Concepts

### The Sarcomere to the Phenotype

- **The histological signature** is myocyte disarray, interstitial fibrosis and thick-walled intramural arteries, with a small left ventricular (LV) cavity and a supranormal ejection fraction of 70–75%. ([[sources/HCM-NEJM-2025]], rating: very high)
- **Increased myofilament calcium sensitivity is the final common pathway.** Mutations in different sarcomeric proteins converge on a sarcomere that develops more tension per unit calcium and relaxes more slowly, which is the proximate cause of both the hypercontractile physiology and the impaired filling. See [[concepts/Sarcomere-Biology]]. ([[sources/HCM-NEJM-2025]])
- **Truncating MYBPC3 variants act by haploinsufficiency.** Nonsense, frameshift and splice-site variants produce transcripts cleared by nonsense-mediated decay, the ubiquitin–proteasome system or autophagy, leaving roughly half-normal wild-type protein rather than a toxic product. See [[concepts/Haploinsufficiency]]. ([[sources/mybpc3-gene-2015]], rating: medium)
- **The phenotype is an outcome, not a direct effect.** The same variant can produce asymmetric septal hypertrophy, apical hypertrophy or no hypertrophy for decades, so the pathway from protein to wall thickness runs through modifiers that are polygenic and environmental rather than through the mutation alone. See [[concepts/HCM-Diagnosis-and-Phenotype]].

### The cMyBP-C Regulatory Layer

- **Cardiac myosin-binding protein C (cMyBP-C) is a thick-filament brake, not a structural strut.** The protein carries eight immunoglobulin-like and three fibronectin-like domains, an N-terminal C0 domain unique to the cardiac isoform, and an M-motif between C1 and C2 that holds the regulatory phosphorylation sites. It sits in the C-zone of the A-band in transverse stripes about 43 nm apart, tethering myosin S1 heads through C1-M-C2 to myosin S2 and thereby limiting loaded shortening velocity and power output. Knockout accelerates crossbridge cycling and raises force redevelopment. ([[sources/mybpc3-gene-2015]], rating: medium)
- **Phosphorylation releases the brake.** Protein kinase A (PKA) — with calcium/calmodulin-dependent protein kinase II (CaMKII), ribosomal S6 kinase (RSK), protein kinase D (PKD) and protein kinase C (PKC) as secondary kinases — phosphorylates Ser273, Ser282 and Ser302, with Ser282 acting as a hierarchical switch that makes the other two accessible. Dephosphorylated protein binds myosin S2 and brakes the crossbridge; phosphorylated protein shifts to actin, accelerating cycling and promoting relaxation, which is what makes the lusitropic response to adrenergic stimulation possible. See [[concepts/Sarcomere-Biology]].
- **The diastolic consequence arrives before hypertrophy.** cMyBP-C prevents residual crossbridge cycling at low diastolic calcium, so reduced or absent protein impairs relaxation directly — diastolic dysfunction is an early consequence of a MYBPC3 mutation and is present independent of wall thickness. This is the mechanism by which a genotype can be electrically and haemodynamically active while the echocardiogram is still normal. ([[sources/mybpc3-gene-2015]])
- **Phosphorylation is reduced in heart failure,** and phosphomimetic protein protects against ischaemia–reperfusion injury and calpain-mediated proteolysis. Other modifications pull in the opposite direction: acetylation of the N-terminal region may promote proteolysis, and S-glutathiolation increases myofilament calcium sensitivity. The net post-translational fingerprint in disease, and which modification to target, have not been established.

### Ion Channel Remodelling

- **Three interlocking mechanisms generate arrhythmia:** ion channel remodelling — increased late sodium current (INaL) and L-type calcium current with reduced potassium currents — enhanced myofilament calcium sensitivity, and sarcoplasmic reticulum calcium overload generating early and delayed afterdepolarisations. ([[sources/HCM-VA-FCVMed-2022]], rating: high)

The channel changes are directional and converge on a prolonged action potential duration (APD) and an unstable plateau:

| Current | Change | Consequence |
|---|---|---|
| INaL (late sodium) | ↑ | Prolongs the plateau and impairs the sodium–calcium exchanger (NCX), so intracellular Na⁺ then Ca²⁺ accumulate in diastole |
| ILTCC (L-type calcium) | ↑ | Increased systolic Ca²⁺ entry; CaMKII phosphorylation of the β-subunit slows inactivation |
| IK1 (Kir2.1) | ↓ | Reduced repolarisation reserve |
| Ito (Kv4.3, transient outward) | ↓ | Loss of the phase 1 notch desynchronises L-type activation and calcium release |
| IKs / IKr | ↓ | Impaired repolarisation reserve → APD prolongation, APD alternans, EADs |

([[sources/HCM-VA-FCVMed-2022]])

- **CaMKII is the bridge from sarcomere mutation to channel remodelling.** The sequence runs:
  1. Sarcomere mutation → initial cytosolic Ca²⁺ accumulation
  2. CaMKII autophosphorylation → increased activity
  3. Phosphorylation of L-type calcium channel (LTCC) β-subunits → slowed inactivation → ↑ILTCC
  4. Phosphorylation of Nav1.5 → altered INa inactivation → ↑INaL
  5. ↑INaL → NCX impairment → further diastolic Ca²⁺ accumulation → further CaMKII activation
- **The fifth step closes a positive feedback loop,** which is why the post-translational mechanism is common across multiple HCM experimental models. ([[sources/HCM-VA-FCVMed-2022]])
- **INaL upregulation is an early event, not a consequence of hypertrophy.** Increased late sodium current is demonstrable in explanted hearts from both MYBPC3 and MYH7 carriers and causes sodium overload, reverse-mode NCX calcium overload, action potential prolongation and EADs. Critically it is detectable in preclinical mutation carriers before hypertrophy appears, so electrical remodelling precedes structural disease. Ranolazine and mexiletine normalise the action potential and reverse electromechanical dysfunction in myocyte and animal models, but the clinical evidence in HCM remains observational and off-label. ([[sources/membrane-potential-physrev-2021]], rating: very high)
- **Loss of Ito desynchronises calcium release.** A reduced phase 1 notch depolarises the start of the plateau, so L-type channel activation is less synchronised across the subendocardial–subepicardial axis. The result is asynchronous calcium-induced calcium release, local diastolic calcium elevation and DAD-triggered ventricular tachycardia (VT) under adrenergic stimulation. ([[sources/membrane-potential-physrev-2021]])

Experimental models localise the changes and expose their limits:

| Model | Electrophysiological finding |
|---|---|
| TNNT2-R92Q mouse | ↑INaL at 4 weeks of age, before hypertrophy and diastolic dysfunction at about 6 months; lifelong ranolazine normalised INaL density, K⁺ channel gene expression, Ca²⁺ transients and spontaneous diastolic depolarisation |
| MYH7-R442G human induced pluripotent stem cell-derived cardiomyocytes (hiPSC-CM) | Prolonged APD50/APD90, ↑Ca²⁺ current, ↑INaL, K⁺ current abnormality |
| ACTN2-T247M engineered heart tissue (EHT) | Prolonged APD50/90, ↑Ca²⁺ current, ↑action potential amplitude |
| Δ160E cardiac troponin T (cTnT) mouse | T-tubule destruction and redistribution → asynchronous SR Ca²⁺ release, APD increase and effective refractory period (ERP) alternation |
| Mybpc3 knock-in mouse | K⁺ current reductions — not replicated in human MYBPC3-homozygous engineered heart tissue or myectomy specimens |

([[sources/HCM-VA-FCVMed-2022]])

- **Remodelling is heterogeneous across the ventricle.** Severely dysfunctional areas coexist with normal myocardium, and the resulting dispersion of repolarisation supports persistent reentry and sustained ventricular arrhythmia. ([[sources/HCM-VA-FCVMed-2022]])
- **The consequence for risk assessment** is that the substrate exists before the risk model can see it: HCM Risk-SCD requires wall thickness, left atrial size and non-sustained ventricular tachycardia (NSVT), none of which is abnormal in the preclinical carrier. See [[concepts/HCM-Risk-SCD]]. ([[sources/HCM-VA-FCVMed-2022]])

### Calcium Homeostasis

Calcium handling fails in three interrelated ways:

| Disturbance | Mechanism | Consequence |
|---|---|---|
| ↑Myofilament Ca²⁺ sensitivity | Troponin and other sarcomere mutations (TNNT2-I79N, TNNT2-R92Q, TNNI-R145G, Tm-D175N) lower the Ca²⁺ concentration required for contraction and slow diastolic dissociation | Reduced cytosolic free Ca²⁺ dynamics and increased buffer capacity |
| ↓SR Ca²⁺ reuptake | Impaired sarco/endoplasmic reticulum Ca²⁺-ATPase 2a (SERCA2a) function | Diastolic Ca²⁺ accumulation |
| Cytosolic Ca²⁺ overload | ↑INaL via NCX impairment, ↑ILTCC and reduced myofilament release | CaMKII activation and ryanodine receptor 2 (RyR2) hyperphosphorylation |

([[sources/HCM-VA-FCVMed-2022]], rating: high)

- **Triangular action potential morphology shortens the effective refractory period.** Enhanced myofilament Ca²⁺ binding slows diastolic dissociation → reduced Ca²⁺ transient amplitude and dynamics → reduced NCX inward current in the third phase of the action potential → shortened early repolarisation (APD70) → triangular action potential morphology → shortened ERP → reentry. Demonstrated in I79N-TnT hiPSC-CMs, which show myofibril disorder and increased arrhythmogenic events, and in human recombinant thin myofilaments with I79N(+/−) hiPSC-CMs, which show Ca²⁺ alternans and AP triangulation. ([[sources/HCM-VA-FCVMed-2022]])
- **SR Ca²⁺ overload generates triggered activity.** At high stimulation frequency, increased cytosolic Ca²⁺ buffer capacity attenuates the Ca²⁺ transient and raises diastolic Ca²⁺ → SR Ca²⁺ overload → spontaneous SR release → EADs and DADs. CaMKII hyperactivation then hyperphosphorylates RyR2 at CaMKII-sensitive sites, raising opening probability and causing further SR leak — a second positive feedback loop. ([[sources/HCM-VA-FCVMed-2022]])
- **The calcium phenotype is reproducible across models.** TnT-I79N cardiomyocytes show slower Ca²⁺ transient kinetics, higher diastolic Ca²⁺ (especially at high stimulation) and higher SR Ca²⁺ content. Guinea pig cardiomyocytes transfected with TNT-R92Q, TNI-R145G or Tm-D175N show increased Ca²⁺ binding, increased buffer capacity, higher diastolic Ca²⁺, CaMKII activation and increased SR leak. MYL2-R58Q hiPSC-CMs show myofibrillar disorder, irregular beating, reduced peak Ca²⁺ transients, prolonged attenuation time and a compensatory reduction in ILTCC peak. ([[sources/HCM-VA-FCVMed-2022]])
- **MYBPC3 may interact directly with RyR2.** Mutation or a conformational change disrupts intracellular Ca²⁺ homeostasis through that protein–protein interaction, and Mybpc3 knock-in mice show increased myofilament Ca²⁺ sensitivity, faster Ca²⁺ transient decay and diastolic dysfunction. ([[sources/HCM-VA-FCVMed-2022]])
- **Oxidative stress raises calcium sensitivity.** Overactivated oxidative stress increases myofilament Ca²⁺ sensitivity and drives hypertrophy and diastolic dysfunction. FTY720, a sphingosine-1-phosphate receptor regulator, improves Ca²⁺ hypersensitivity by reducing oxidative stress, and cardiomyocyte myeloperoxidase inhibition alleviates the relaxation defect in hypertrophic iPSC-CMs through MYBPC3 phosphorylation. ([[sources/HCM-VA-FCVMed-2022]])

Therapeutic implications follow from the two mechanisms:

| Agent | Target | Evidence status |
|---|---|---|
| Ranolazine, mexiletine | INaL | Normalise the action potential and reverse electromechanical dysfunction in myocyte and animal models; observational and off-label in HCM |
| Blebbistatin | Myosin, with direct reduction of Ca²⁺ sensitivity | Anti-arrhythmic in TnT-mutation animal models; research use only |
| Mavacamten | Myosin ATPase and cross-bridge cycling, with indirect reduction of Ca²⁺ sensitivity | Structural benefit in trials; no ventricular arrhythmia or sudden cardiac death (SCD) endpoint |
| Disopyramide | RyR2 closed-state stabiliser | Reduces cytosolic Ca²⁺ and Ca²⁺-dependent DADs |
| FTY720, myeloperoxidase inhibition | Oxidative stress | Preclinical |

([[sources/HCM-VA-FCVMed-2022]])

### From Truncating Variant to Arrhythmic Substrate

- **Truncating variants cause haploinsufficiency, not a toxic fragment.** The truncated protein is undetectable in human myocardium and in heterozygous knock-in mice because it is cleared by nonsense-mediated mRNA decay, the ubiquitin–proteasome system and the autophagy–lysosome pathway. What remains is a reduced total level of cMyBP-C rather than a stable poison. See [[concepts/Haploinsufficiency]]. ([[sources/mybpc3-gene-2015]], rating: medium)
- **Missense variants may instead poison the sarcomere.** Stable mutant protein can be incorporated, disrupting structure and function. Homozygous c.772G>A knock-in mice produce three mutant species at low levels, which suggests combined haploinsufficiency and polypeptide poisoning in the homozygous state. The distinction matters therapeutically: gene replacement treats haploinsufficiency, whereas silencing or exon skipping is needed for a dominant-negative allele. See [[entities/MYBPC3]].
- **Reduced cMyBP-C raises myofilament calcium sensitivity.** This has been shown in human HCM samples, in heterozygous and homozygous knock-in mice, and in engineered heart tissue. The mechanism linking the two is not fully elucidated but probably reflects relief of the diastolic braking role, and it makes calcium sensitivity the point at which a protein-level defect becomes a contractile one.
- **The calcium leak reaches the arrhythmia through RyR2.** cMyBP-C may interact directly with RyR2, and a conformational change can disrupt intracellular calcium homeostasis through that interaction, contributing to spontaneous sarcoplasmic reticulum calcium release and the DADs that trigger ventricular tachycardia — the route set out under Calcium Homeostasis above. ([[sources/HCM-VA-FCVMed-2022]], rating: high)
- **Proteostasis fails as the disease progresses.** Neurohumoral stress and ageing impair proteasomal activity in Mybpc3 mutant mice, and proteasomal activity is depressed in human HCM myocardium — a second hit that turns a compensated haploinsufficiency into a decompensating one. ([[sources/mybpc3-gene-2015]])

### Why the Two Phenotypes Respond to Different Therapy

- **Hypercontractile and fibrotic physiology are different diseases sharing a name.** Where the sarcomere generates excess force, relieving obstruction works; where fibrosis and reduced compliance have replaced hypercontractility, the patient is treated as classic systolic heart failure. ([[sources/HCM-NEJM-2025]], rating: very high)
- **Nonobstructive symptoms are largely not contractility-driven.** They arise from diastolic dysfunction, subendocardial ischaemia, reduced LV compliance and microvascular disease — which myosin inhibition does not directly address. The prediction is a much smaller clinical effect without obstruction than with it, and that is what the trials show: mavacamten cut N-terminal pro-B-type natriuretic peptide (NT-proBNP) by 59% in nonobstructive disease without improving peak oxygen consumption or symptom score, while aficamten improved both by roughly a third of its obstructive effect size. The biomarker moves identically in both phenotypes; only the clinical response differs. See [[concepts/HCM-Management]]. ([[sources/mavacamten-odysseyhcm-nejm-2025]], rating: very high; [[sources/aficamten-acaciahcm-nejm-2026]], rating: very high)

## Contradictions / Open Questions

- **Electrical remodelling precedes the phenotype, but every therapeutic decision requires the phenotype.** INaL elevation and reduced Ito are demonstrable in preclinical carriers with normal wall thickness, yet diagnosis needs 15 mm, risk assessment needs structural variables, and implantable cardioverter-defibrillator (ICD) indications need a calculated five-year probability. Whether these currents are measurably abnormal in gene-positive, phenotype-negative people has not been established. A mechanism that is known to be active has no route into a clinical decision. ([[sources/membrane-potential-physrev-2021]], rating: very high; [[sources/HCM-VA-FCVMed-2022]], rating: high)
- **INaL blockade has a coherent rationale and no clinical trial.** Ranolazine and mexiletine normalise the action potential and reverse electromechanical dysfunction in myocyte and animal models, and the mechanism is demonstrated in human explanted hearts — but the clinical evidence in HCM is observational and the agents are off-label. The selective INaL inhibitor eleclazine failed in clinical trials despite the same preclinical rationale, and no agent has been tested against an arrhythmic endpoint in this population. ([[sources/membrane-potential-physrev-2021]]; [[sources/HCM-VA-FCVMed-2022]])
- **The species gap undermines the mouse mechanisms.** K⁺ current reductions observed in Mybpc3 knock-in mice were not replicated in human MYBPC3-homozygous engineered heart tissue or in left ventricular septal specimens from patients undergoing myectomy. Different HCM sarcomere mutations also show inconsistent contractility and molecular expression in iPSC-CM models, so the specific remodelling pattern in rodents may not represent human disease. ([[sources/HCM-VA-FCVMed-2022]])
- **iPSC-CM immaturity limits extrapolation.** hiPSC-CM repolarisation resembles fetal rather than mature adult ventricular myocytes, and their calcium handling may not recapitulate the adult HCM phenotype, so model findings may overestimate or underestimate the magnitude of Ca²⁺ dysregulation in vivo. ([[sources/HCM-VA-FCVMed-2022]])
- **Mavacamten sits between a calcium mechanism and a clinical arrhythmia claim.** It reduces myofilament Ca²⁺ sensitivity indirectly and has been proposed as an anti-arrhythmic strategy, but none of the pivotal trials included ventricular arrhythmia or SCD as endpoints. Whether reducing Ca²⁺ sensitivity translates into less triggered activity and less arrhythmic death in humans remains unproven. ([[sources/HCM-VA-FCVMed-2022]])
- **The mechanism offered for myosin inhibition in nonobstructive disease is an inference about the mechanism, not a measurement — and the trials no longer agree on the phenomenon it was invoked to explain.** The account that diastolic dysfunction, ischaemia and microvascular disease dominate symptoms was used to explain a negative mavacamten trial; aficamten then produced a positive one in the same phenotype. If the account is right, it predicts that a therapy targeting fibrosis or microvascular disease should outperform myosin inhibition in these patients, and that prediction remains untested. If it is wrong, the difference between the two drugs is pharmacological or dose-related, and the mechanistic story is decoration on a dosing effect. ([[sources/mavacamten-odysseyhcm-nejm-2025]], rating: very high; [[sources/aficamten-acaciahcm-nejm-2026]], rating: very high)
- **Fibrosis is used as a risk marker but has never been shown to be a causal target.** late gadolinium enhancement (LGE) burden feeds directly into ICD decisions, and annual mortality is about 2% in patients with extensive fibrosis. No therapy that reduces fibrosis in HCM has been shown to reduce sudden death, so it is unclear whether fibrosis generates arrhythmia or merely marks the myocardium that does. ([[sources/HCM-NEJM-2025]], rating: very high)
- **The post-translational modifications of cMyBP-C pull in opposite directions.** M-motif phosphorylation is broadly protective — reduced in heart failure, with phosphomimetic protein cardioprotective — while S-glutathiolation raises myofilament calcium sensitivity and acetylation appears to promote calpain-mediated proteolysis. The net fingerprint under disease conditions, and therefore which modification a therapy should target, has never been systematically established. ([[sources/mybpc3-gene-2015]], rating: medium)

## Connections

- Part of [[entities/HCM]] — the parent overview
- The variants that initiate the mechanism, and how they are measured — [[concepts/HCM-Diagnosis-and-Phenotype]]
- How risk is estimated — [[concepts/HCM-Risk-SCD]]
- Where the mechanism is or is not therapeutically addressable — [[concepts/HCM-Management]]
- Molecular and cellular detail — [[concepts/Sarcomere-Biology]] and [[concepts/Haploinsufficiency]]
- Gene and protein pages — [[entities/MYBPC3]], [[entities/MYH7]] and [[entities/RYR2]]
- Electrophysiology background — [[concepts/Electrical-Remodeling]] and [[concepts/Cardiac-Action-Potential]]
- Channelopathy context — [[concepts/Channelopathies]] and [[concepts/Sudden-Cardiac-Death]]
- Fibrosis imaging — [[concepts/Late-Gadolinium-Enhancement]]
- Disease modelling — [[concepts/iPSC-Derived-Cardiomyocytes]]
- Myosin inhibitor detail — [[entities/Mavacamten]]

## Sources

- [[sources/HCM-NEJM-2025]]
- [[sources/membrane-potential-physrev-2021]]
- [[sources/HCM-VA-FCVMed-2022]]
- [[sources/mavacamten-odysseyhcm-nejm-2025]]
- [[sources/aficamten-acaciahcm-nejm-2026]]
- [[sources/mybpc3-gene-2015]]
