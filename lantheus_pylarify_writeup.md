---
# Pylarify® — PSMA PET Imaging | SPC Analytics Portfolio
**Employer:** Lantheus Canada | **Location:** Toronto, ON
**Role:** Data Analyst, Medical Affairs and RWE
**Candidate:** Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111

---

## Project Overview
This portfolio applies statistical process control analytics to real-world evidence collection for Pylarify (piflufolastat F-18), a fluorine-18 labeled PSMA-targeted positron emission tomography imaging agent, in Canadian high-risk prostate cancer staging and biochemical recurrence detection cohorts. Monthly SPC surveillance of PSMA lesion detection metrics and scan positivity rates uses dual XmR and p-chart control limits to identify out-of-control imaging performance events, enabling rapid Medical Affairs engagement with nuclear medicine centres on appropriate patient selection and imaging protocol optimization supporting Health Canada post-market commitments.

## Drug & Indication Summary
Pylarify is an F-18 labeled prostate-specific membrane antigen (PSMA) targeting radiopharmaceutical approved by Health Canada for PSMA PET imaging in men with high-risk prostate cancer at initial staging and in the setting of suspected biochemical recurrence. The compound consists of piflufolastat F-18, a small-molecule PSMA ligand conjugated to fluorine-18, enabling high-resolution PET imaging of PSMA-expressing lesions with superior sensitivity and specificity versus conventional imaging modalities (CT, bone scan, conventional MRI). Pylarify addresses a critical diagnostic gap in Canadian urology, enabling earlier detection of metastatic disease at lower PSA thresholds and supporting treatment stratification for curative-intent salvage therapy. Real-world Canadian PSMA PET imaging data is rapidly accumulating; Pylarify RWE tracking across academic and community nuclear medicine centres directly supports Health Canada post-market surveillance commitments and enables comparative imaging effectiveness assessments versus established staging modalities.

## SPC Methodology

### Chart 1: XmR Chart (Individual & Moving Range)
- **Metric:** Monthly PSMA Lesion Detection Score Index — composite normalized metric (0–100 scale) integrating lesion standardized uptake value maximum (SUVmax) and independent reader confidence ratings (1–5 scale) for lesion characterization and clinical significance
- **Center Line (xbar):** 84.2
- **Control Limits:** Upper and lower control limits derived from mean moving range (MR-bar) divided by 1.128, multiplied by 3σ for statistical control region
- **OOC Events:** Out-of-control signals at months 4, 13, and 21 — monthly lesion detection score falls below lower control limit, indicating compromised detection sensitivity or reader confidence
- **Interpretation:** OOC events signal months with statistically lower PSMA imaging performance, potentially reflecting image quality degradation, patient selection challenges, or technical factors requiring nuclear medicine centre protocol review. Medical Affairs engagement supports troubleshooting discussions and imaging standardization optimization.

### Chart 2: p-Chart (Proportion)
- **Metric:** Proportion of scans yielding PSMA-positive findings (at least one lesion detected per PSMA criteria) per monthly patient cohort — binary imaging efficacy outcome
- **Baseline Rate (p-bar):** 0.724 (72.4%)
- **Sample Size (n):** 100 scans per monthly cohort
- **OOC Events:** Out-of-control signals at months 5, 14, and 22 — observed scan positivity rate drops below lower control limit
- **Interpretation:** OOC events in PSMA-positive scan rates indicate months with statistically lower detection yields. These signals guide Medical Affairs discussions with nuclear medicine directors on appropriate patient selection (PSA thresholds, prior imaging results) and support comparative effectiveness narratives positioning Pylarify against conventional CT and bone scintigraphy.

## Real-World Evidence Implications
Continuous SPC surveillance of Pylarify imaging outcomes across Canadian nuclear medicine networks generates dynamic, outcome-focused evidence supporting appropriate patient selection strategies and imaging protocol standardization. Out-of-control event detection enables rapid Medical Affairs response with nuclear medicine centres, identifying technical or patient selection factors requiring protocol refinement. This RWE foundation strengthens Health Canada post-market commitment deliverables and enables robust comparative imaging effectiveness assessments, supporting urologist and radiation oncologist adoption patterns and reinforcing Pylarify's clinical utility in Canadian prostate cancer management pathways.

## Technical Implementation
- **Language:** Python 3.x (NumPy for statistical computation, matplotlib for visualization, reportlab for PDF generation)
- **SPC Engine:** Custom XmR + p-chart pipeline with automated out-of-control event flagging using Western Electric Rules and Nelson Rules
- **Visualization:** Side-by-side dual-chart layout (11.5" × 4"), Lantheus brand colour scheme (blue/gold), professional publication-ready rendering
- **Output:** PNG charts embedded in ATS-clean PDF cover letter with nuclear medicine centre engagement summaries and imaging performance benchmarking

## Relevance to Lantheus Canada
Lantheus is the leading global nuclear medicine company, with Canadian operations focused on diagnostic imaging agent innovation and medical affairs excellence. This SPC analytics project directly supports Lantheus Canada's Pylarify launch strategy by enabling continuous surveillance of real-world imaging performance, rapid identification of imaging optimization opportunities, and evidence-backed engagement with nuclear medicine centres. The methodology aligns with Lantheus's commitment to outcomes-focused Medical Affairs and supports Health Canada post-market surveillance obligations while building the clinical evidence foundation for sustained market access and reimbursement in Canadian prostate cancer imaging.
