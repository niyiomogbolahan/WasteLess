# WasteLess: Global Multi-Dose Open-Vial & Immunization Queue Optimizer

**Track:** Health (Aligned with UN SDG 12: Responsible Consumption and Production)[cite: 3, 7]  
**Event:** 10Alytics Global Hackathon 2026[cite: 1, 3, 4, 5, 6, 7]

## 1. Overview & Problem Statement
Across healthcare facilities globally—especially in rural clinics and low- and middle-income regions—reconstituted multi-dose vaccines (such as BCG 20-dose and Measles-Rubella 10-dose vials) must be discarded within 6 hours of opening. Clinics face an operational dilemma: open a vial for one or two patients and discard the remaining doses, or turn patients away to avoid wastage. This drives high vaccine wastage, unnecessary procurement costs, biohazard/cold-chain waste, and missed immunizations[cite: 3].

**WasteLess** optimizes immunization scheduling and open-vial tracking by batching appointments into high-utilization cohorts, monitoring active vial expiration countdowns, and matching walk-in or standby patients to open vials before discard deadlines[cite: 3].

## 2. System Architecture
* **AI / Scheduling Engine (`optimizer.py`):** Models patient attendance, no-show variability, and time-window cohort batching to maximize vial utilization and compute baseline vs. optimized operational and environmental impact.
* **Backend API (`app.py`):** A lightweight Flask REST API with CORS enabled exposing `POST /api/simulate` and `GET /health` using a standardized JSON contract.
* **Frontend Dashboard (HTML/CSS/JS):** Interactive web interface allowing clinic managers and health officers to configure clinic profiles, monitor open-vial countdowns, and simulate global scaling[cite: 4].

## 3. Data & Modeling Assumptions (Transparency Note)
To ensure safe, reproducible simulation across diverse global settings without exposing sensitive patient records, this prototype uses **synthetic clinic arrival distributions** and **modeled operational parameters** calibrated against standard World Health Organization (WHO) multi-dose vial presentations (e.g., 10- and 20-dose vials, 6-hour post-reconstitution discard windows, and indicative wastage ranges by facility type). All simulated impact figures represent modeled estimates based on these transparent assumptions[cite: 4].

## 4. Deployment & Local Setup Instructions

### Prerequisites
* Python 3.9 or higher
* `pip` (Python package manager)
* A modern web browser

### Step 1: Clone the Repository
```bash
git clone [https://github.com/YOUR_USERNAME/wasteless.git](https://github.com/YOUR_USERNAME/wasteless.git)
cd wasteless
