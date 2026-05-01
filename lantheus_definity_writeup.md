---
# Definity® — Contrast-Enhanced Echocardiography | SPC Analytics Portfolio
**Employer:** Lantheus Canada | **Location:** Toronto, ON
**Role:** Data Analyst, Medical Affairs and RWE
**Candidate:** Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111

---

## Project Overview
This portfolio demonstrates statistical process control methodology applied to real-world evidence collection for Definity (perflutren lipid microspheres), a ultrasound contrast agent for cardiac chamber opacification, across Canadian echocardiography laboratories. Monthly cohort monitoring of left ventricular opacification quality and diagnostic adequacy rates uses dual XmR and p-chart control limits to identify out-of-control imaging performance events, enabling rapid Medical Affairs engagement with sonography departments and cardiology centres on technique standardization and quality protocol optimization.

## Drug & Indication Summary
Definity is a perflutren-based ultrasound contrast agent delivered as a 1.2 mcL/mL lipid microsphere injectable suspension approved by Health Canada for enhancement of cardiac left ventricular chamber opacification in patients with suboptimal transthoracic echocardiograms. The mechanism leverages microbubble acoustic properties to enhance ultrasound backscatter from blood pools, dramatically improving endocardial border visualization and enabling reliable assessment of ventricular function, regional wall motion, and structural abnormalities in technically challenging patients (obesity, lung disease, post-operative states). Real-world Canadian utilization across academic tertiary care and community echocardiography labs represents substantial opportunity for RWE collection demonstrating clinical utility, cost-effectiveness in reducing inconclusive or repeat studies, and quality-of-life benefits in cardiology patient populations. Continuous surveillance of Definity utilization patterns and imaging quality outcomes supports Medical Affairs engagement with cardiology programmes and sonography professional organizations.

## SPC Methodology

### Chart 1: XmR Chart (Individual & Moving Range)
- **Metric:** Monthly Left Ventricular Opacification Quality Index — composite normalized metric (0–100 scale) integrating echocardiographic quality grading per American Society of Echocardiography (ASE) standards, including endocardial border definition across all cardiac segments and left ventricular apex visualization
- **Center Line (xbar):** 84.2
- **Control Limits:** Upper and lower control limits derived from mean moving range (MR-bar) divided by 1.128, multiplied by 3σ for statistical control region establishment
- **OOC Events:** Out-of-control signals at months 4, 13, and 21 — monthly opacification quality index falls below lower control limit, flagging suboptimal imaging quality
- **Interpretation:** OOC events signal months with statistically compromised left ventricular opacification, potentially indicating dosing preparation inconsistencies, activation technique variability, or ultrasound system calibration drift. Medical Affairs engagement with sonography departments supports protocol review and technique standardization, reducing study inconclusion rates and improving diagnostic yield.

### Chart 2: p-Chart (Proportion)
- **Metric:** Proportion of patients achieving adequate left ventricular opacification (all three cardiac segments visualized with clear endocardial borders per ASE criteria) per monthly patient cohort — binary diagnostic adequacy outcome
- **Baseline Rate (p-bar):** 0.684 (68.4%)
- **Sample Size (n):** 100 contrast echocardiograms per monthly cohort
- **OOC Events:** Out-of-control signals at months 5, 14, and 22 — observed diagnostic adequacy rate drops below lower control limit
- **Interpretation:** OOC events in adequate opacification indicate months where statistically fewer patients achieve complete ventricular assessment. These signals trigger sonographer technique review, contrast preparation training, and potential protocol modifications (timing, acquisition parameters), supporting sustained diagnostic quality and reducing study repetition costs.

## Real-World Evidence Implications
Continuous SPC surveillance of Definity utilization and imaging quality across Canadian echocardiography networks generates dynamic, outcomes-focused evidence supporting sonographer training optimization and cardiology centre quality benchmarking. Out-of-control event detection enables rapid Medical Affairs response with cardiology departments and sonography leadership, identifying technique or preparation factors requiring standardization. This RWE foundation strengthens economic evidence arguments demonstrating diagnostic cost-effectiveness (reduced repeat studies, faster clinical decision-making) and supports cardiology professional organization adoption recommendations for contrast echocardiography in technically challenging patient populations.

## Technical Implementation
- **Language:** Python 3.x (NumPy for statistical computation, matplotlib for visualization, reportlab for PDF generation)
- **SPC Engine:** Custom XmR + p-chart pipeline with automated out-of-control event flagging using Western Electric Rules and Nelson Rules
- **Visualization:** Side-by-side dual-chart layout (11.5" × 4"), Lantheus brand colour scheme (blue/gold), professional publication-ready rendering
- **Output:** PNG charts embedded in ATS-clean PDF cover letter with cardiology centre engagement summaries and imaging quality benchmarking dashboards

## Relevance to Lantheus Canada
Lantheus Canada's cardiac imaging portfolio prioritizes real-world evidence collection and cardiology centre relationship building to drive appropriate Definity utilization. This SPC analytics project directly supports Lantheus's Medical Affairs strategy by enabling continuous surveillance of imaging quality across Canadian echocardiography labs, rapid identification of sonography technique and protocol optimization opportunities, and evidence-backed engagement with cardiology programmes. The methodology scales across Lantheus's cardiac and vascular imaging portfolio, delivering actionable intelligence for Medical Affairs teams and supporting sustained market access in Canadian cardiology practice.
