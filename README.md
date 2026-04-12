# Data-Driven Analysis of Malaysia’s Cost of Living and Salary Gap

An end-to-end data engineering project developed using Databricks Free Edition, leveraging publicly available datasets from [data.gov.my](https://data.gov.my).

## 🎯 Business Objective  
**Are Malaysians experiencing a decline in real purchasing power over time?**

## 📊 Visualization Highlights  

- Nominal vs Real Income Trends
![Nominal vs Real Income](assets/nominal-vs-real-income.png)

- Income Growth vs Inflation Comparison
![Income Growth vs Inflation](assets/income-growth-vs-inflation.png)

- State-Level Affordability Analysis
![Affordability by State](assets/affordability-by-state.png)
  
- Income Distribution Across B40, M40, and T20
![B40/M40/T20 Distribution](assets/income-group-distribution.png)

## 🏗️ Data Architecture  
This project follows the **Medallion Architecture** pattern:

> **Bronze → Silver → Gold**

- **Bronze Layer**: Raw data ingestion from multiple public datasets  
- **Silver Layer**: Data cleansing, standardization, and enrichment  
- **Gold Layer**: Curated datasets optimized for analytics and reporting  

## 📦 Data Sources  

All datasets are sourced from official Malaysian statistics (DOSM / data.gov.my):

- Consumer Price Index (CPI) – Monthly & Annual  
- Household Income Survey (HIES)  
- Household Income by State  
- Income Percentile Distribution  
- Labour Force Statistics  

## 🔍 Key Insights  

- Real income growth outpaced inflation in **9 out of 10 survey periods (2002–2022)**  
- **2020** marked the only decline in purchasing power due to COVID-19 impact  
- The **T20 income group earns approximately 5.87× more than B40 (as of 2024)**  
- At the median level, **household income remains sufficient to cover basic living costs across all states**  

## 🛠️ Technology Stack  

- Databricks  
- Delta Lake (Bronze / Silver / Gold layers)  
- PySpark  
- Plotly & Matplotlib  
- Lakeview Dashboard (BI visualization)  

## 📊 Dashboard  

📄 [View the full dashboard in PDF format:](assets/dashboard.pdf)


## 📒 Notebooks Overview  

| Notebook | Description |
|----------|------------|
| 00_setup_and_config | Initialize environment and configurations |
| 01_bronze_ingestion | Ingest multiple datasets from data.gov.my |
| 02_silver_transformation | Perform data cleaning, type casting, and enrichment |
| 03_gold_analytics | Build aggregated and analytics-ready tables |
| 04_analysis_and_insights | Generate visualizations and derive key findings |
