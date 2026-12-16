# Healthcare Patient Operations & Hospital Performance (Tableau + SQL)

An executive hospital operations dashboard built using **SQL** and **Tableau** to monitor patient admissions, emergency wait times, bed occupancy, average length of stay (LoS), readmission rates, and billing revenue across **2,450 patients** in FY 2025.

## Dashboard Preview
![Healthcare Patient Operations Dashboard](healthcare_tableau_dashboard.png)

## Key Performance Indicators (FY 2025)
| Metric | Value | Benchmark / Variance |
| :--- | :--- | :--- |
| **Total Admissions** | 2,450 | +12.4% YoY |
| **Average Wait Time** | 28.5 Min | -4.2 Min vs Target |
| **Avg Length of Stay (LoS)** | 4.2 Days | Target: <4.5 Days |
| **Total Hospital Revenue** | ₹14.84 Cr | +15.1% vs Budget |
| **Readmission Rate** | 8.4% | Target: <10.0% |
| **Patient Satisfaction** | 4.15 / 5.0 | Goal: >4.00 |

## Key Clinical & Operational Insights
- **Departmental Volume & Bed Utilization:** **Emergency** handled the highest admissions (**680 patients**, **88%** bed occupancy), while **ICU** recorded the highest bed utilization at **92%** (**240 admissions**).
- **Wait Time vs. Length of Stay:** Emergency had the longest average wait time (**42 min**) with a shorter stay (~2.0 days), whereas **ICU** (~6.5 days) and **Cardiology** (**35 min** wait, ~5.8 days LoS) required extended inpatient care.
- **Payer & Insurance Mix:** **Private Insurance** contributed **42.0%** of total revenue, followed by **Government Schemes (28.0%)**, **Self-Pay (18.0%)**, and **Corporate Tie-ups (12.0%)**.
- **Monthly Trend:** Admissions peaked in **August (220)** and **October (218)**, driving monthly revenue past **₹1.30 Cr** in peak months.

## Repository Structure
- `README.md` – Project documentation, KPIs, and operational insights
- `healthcare_tableau_dashboard.png` – High-resolution Tableau executive dashboard visual
- `hospital_analysis.sql` – SQL queries used to extract KPIs, department occupancy, and readmission metrics
- `hospital_summary.csv` – Aggregated department and insurance payer dataset

## Tools & Skills Used
- **SQL (MySQL / PostgreSQL):** Joins, CTEs, Window Functions, Aggregations, Cohort & Readmission Queries
- **Tableau Desktop / Public:** Dual-Axis Charts, KPI Cards, Interactive Filters, Donut & Bullet Visuals
