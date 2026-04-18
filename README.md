![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)

📊 Bottleneck – Data Analysis & Optimization

🚀 Project Overview

This project focuses on cleaning, consolidating, and analyzing multi-source business data for Bottleneck, a premium wine retailer.

The goal was to transform raw, inconsistent data into actionable insights to support better decisions in sales performance and stock management.

⸻

🧠 Key Challenges

* Multiple data sources (ERP, Web, Mapping table)
* Inconsistent product identifiers
* Data quality issues (missing values, negative prices/stocks)
* Unmatched records across datasets (~13%)

⸻

⚙️ What I Did

* 🔗 Data Integration
    Merged ERP, Web, and mapping datasets using custom keys
* 🧼 Data Cleaning
    Detected and handled anomalies (negative values, missing IDs, inconsistencies)
* ⚙️ Feature Engineering
    Created business KPIs:
    * Revenue (CA)
    * Margin
    * Stock rotation
    * Stock coverage
* 📊 Data Analysis
    * Pareto analysis (80/20)
    * Outlier detection (IQR, Z-score)
    * Correlation analysis (heatmap)
    * Stock & sales performance

⸻

📈 Key Insights

* 💰 Revenue is highly concentrated on a small number of premium products
* 📦 High stock ≠ high sales (weak correlation)
* ⚠️ Data quality issues significantly impact analysis reliability
* 📊 Some products show extreme stock coverage (overstock risk)

⸻

💡 Business Recommendations

* Improve data quality (fix negative values, missing IDs)
* Align product identifiers across systems
* Optimize stock for low-performing products
* Implement dashboards for continuous monitoring

⸻

🛠️ Tech Stack

Python • Pandas • NumPy • Seaborn • Plotly • Jupyter

⸻

🎯 Skills Demonstrated

* Data Cleaning & Validation
* Data Integration (multi-source)
* Exploratory Data Analysis (EDA)
* Business-oriented insights
* Data storytelling
