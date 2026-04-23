# 🚗 NZ Crash Data Analysis (Databricks Project)

## 📌 Overview
This project analyses New Zealand road crash data using Databricks and Medallion Architecture to transform raw data into business-ready insights.

The goal is to demonstrate end-to-end data engineering capabilities, including data ingestion, transformation, data modelling, and analytics.

---

## 📂 Dataset
This project uses the New Zealand Crash Analysis System (CAS) dataset provided by NZ Transport Agency.

Source:
https://opendata-nzta.opendata.arcgis.com/datasets/NZTA::crash-analysis-system-cas-data-1/about

The dataset includes:
- Crash severity
- Location details
- Weather and road conditions
- Contributing factors

---

## 🏗️ Architecture (Medallion)

### 🔹 Bronze Layer (Raw Data)
- car_crash_bronze_raw
- cas_raw

### 🔹 Silver Layer (Cleaned Data)
- cas_crashes_silver

### 🔹 Gold Layer (Business Insights)
- gold_crashes_by_year_severity
- gold_hotspots_grid
- gold_severity_by_conditions

---

## ⚙️ Technologies Used
- Databricks (PySpark, SQL)
- Azure Data Platform
- Medallion Architecture
- Data Modelling & Transformation

---

## 🔄 Data Pipeline
1. Raw crash data is ingested into Bronze layer  
2. Data is cleaned and transformed in Silver layer  
3. Aggregations and business metrics are created in Gold layer  
4. Data is used for analytics and visualization  

---

## 📊 Key Insights

### Crash Distribution by Area Type
![Area Type](nz-crash-data-analysis/screenshots/area_type_distribution.png)

- Urban areas have significantly higher crash counts compared to open roads  

---

### Crash Severity Distribution
![Severity](nz-crash-data-analysis/screenshots/severity_distribution.png)

- Majority of crashes are non-injury  
- Serious and fatal crashes represent a smaller but critical portion  

---

### Crash Trend Over Years
![Trend](nz-crash-data-analysis/screenshots/crash_trend_by_year.png)

- Crash trends fluctuate over time with a noticeable recent decline  
 

## 📁 Project Structure
```
nz-crash-data-analysis/
│
├── notebooks/
│   ├── bronze.ipynb
│   ├── silver.ipynb
│   └── gold.ipynb
│
├── screenshots/
│   ├── area_type_distribution.png
│   ├── severity_distribution.png
│   └── crash_trend_by_year.png
│
└── README.md
```
### 🚀 Outcome
- Designed and built an end-to-end data pipeline using Databricks  
- Implemented Medallion Architecture (Bronze, Silver, Gold) for scalable data processing  
- Transformed raw crash data into analytics-ready datasets  
- Generated actionable insights to support data-driven decision making  

---

## 👩‍💻 Author
Sajna Salimon  
Data Engineer | Data Analytics Graduate
