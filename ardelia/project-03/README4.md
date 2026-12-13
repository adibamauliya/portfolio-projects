# Data Warehouse & BI – Teachers and Poverty Mapping Across Indonesian Provinces

## Project Overview
A Data Warehouse & Business Intelligence project that maps the condition of elementary school (SD/MI) teachers and principals across Indonesian provinces and links it with provincial poverty data, to detect regional inequality and support data-driven primary education policy.

**Original title:** Pemetaan Kondisi Tenaga Pendidik dan Tingkat Kemiskinan antar Provinsi di Indonesia

## Category
Data Warehouse & Business Intelligence

## Project Type
Final Semester Group Project (Tugas Besar)

## Year
2025 (Nov – Dec)

## Background
The distribution of teachers across Indonesian provinces is still uneven, both in number and in employment status (civil servant/PNS vs. non-PNS). Poverty and education quality affect each other, so this project combines teacher data and poverty data to see whether poorer provinces also face a shortage of stable, qualified teachers.

## Workflow
1. **KPI design** – defined objectives and 5 KPIs using the Customer/Social perspective of the Balanced Scorecard.
2. **Data source analysis & EDA** – teacher and principal data per province (PNS, non-PNS, civil service grades I–IV) plus provincial poverty data.
3. **Star schema design** – 2 fact tables (`fact_tenaga_pendidik`, `fact_kemiskinan`) and 4 dimensions (`dim_wilayah`, `dim_time`, `dim_status_sekolah`, `dim_status_kemiskinan`).
4. **Implementation in RDBMS** – MySQL via phpMyAdmin.
5. **ETL** – extract from CSV, clean and standardize, then load into the warehouse using Pentaho.
6. **Data mining** – K-Means clustering (k = 3) of provinces with Python (scikit-learn).
7. **KPI dashboard** – interactive dashboard in Looker Studio.

## KPIs
| # | KPI | Target |
|---|-----|--------|
| 1 | Total SD/MI teachers per province | ≥ 5,000 per province |
| 2 | **Proportion of PNS (civil servant) teachers** | ≥ 70% in high-poverty regions |
| 3 | Distribution of PNS teachers by grade | Grade III ≥ 50% of PNS in poor regions |
| 4 | Dependence on non-PNS teachers | ≤ 40% per province |
| 5 | Education profile by poverty level (clustering) | Poor cluster ≤ 30% below national average |

## Key Insights
- The share of PNS teachers is relatively stable (above 70%), but dependence on non-PNS (honorary) teachers is still high (above 40%).
- Clustering shows that high-poverty provinces (Cluster 1) consistently have fewer teachers (around 15,000 on average vs. over 30,000 in the other clusters).
- The star schema made it easy to combine education and economic data in one dashboard.
- Policy should focus on reducing dependence on honorary teachers in high-poverty provinces.

## My Contribution
- Built **KPI 2 – Proportion of PNS Teachers** in Looker Studio: a pivot table with heatmap showing the percentage of PNS teachers per province, used to compare teacher stability between poorer and more prosperous regions. The KPI target was **achieved**.
- Prepared the **presentation slides (PPT)** for the final project.

## Dashboard
![Looker Studio Dashboard](./Dashboard_Looker_Studio.png)

## Star Schema
![Star Schema](./Star_Schema.png)

## Tools & Technologies
- Looker Studio
- MySQL (phpMyAdmin)
- Pentaho Data Integration (ETL)
- Python (pandas, scikit-learn – K-Means)
- Balanced Scorecard & KPI design

## Team
- Nailla Najwa Khanaya Sakti
- Veronica Benita Sanjaya
- Muhammad Syuja Al Abid
- Ardelia Elvina
- Anissa Yasmina Zahra

## Institution
S1 Sistem Informasi, Telkom University Jakarta

## Project Documentation
- `Dashboard_Looker_Studio.png`
- `Star_Schema.png`
