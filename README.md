Sales Forecasting & Inventory Optimization System

Forecast-Driven Decision Support for SMEs

📌 Project Overview

This project demonstrates how data science and analytics can directly drive operational decisions in inventory management.

I built a forecast-driven inventory optimization system that:

Forecasts product demand using time-series models

Determines optimal reorder points and order quantities

Compares traditional ordering policies vs optimized policies

Quantifies cost savings per product and region

Visualizes insights in a Power BI executive dashboard

The project is designed to reflect real-world SME inventory challenges such as over-stocking, under-stocking, and cash flow inefficiencies.

🧠 Business Problem

Many businesses struggle with inventory decisions because they either:

Over-stock → capital tied down in excess inventory

Under-stock → stock-outs and lost revenue

These decisions are often made using intuition rather than data.

❓ Key Questions Addressed

How much should we order?

When should we reorder?

What is the cost impact of our current policy?

How much can we save using optimized inventory decisions?

🚀 What This Project Delivers
✅ Analytics Outputs

Daily demand forecasts per product & region

Forecast accuracy measurement

Optimal reorder points

Economic Order Quantity (EOQ)

Simulation-based optimal ordering policy

Estimated cost savings (₦)

✅ Business Outputs

Cost reduction insights

Inventory risk reduction

Data-driven decision framework

Executive-ready dashboard

🛠️ Tools & Technologies

Python

pandas, numpy

statsmodels (Exponential Smoothing)

matplotlib

Jupyter Notebook

Power BI

CSV data pipelines

Time Series Forecasting

Operations Analytics

Cost Optimization

📊 Methodology
1️⃣ Data Preparation

Cleaned and aggregated transactional sales data

Grouped by date, product, and region

Created daily demand series

2️⃣ Demand Forecasting

Used Holt-Winters Exponential Smoothing

Trained on historical data

Generated forward demand forecasts

Compared actual vs forecast demand

3️⃣ Inventory Policy Design

Reorder Point calculated using average daily demand and lead time

EOQ (Economic Order Quantity) calculated using classical cost-based optimization

Incorporated:

Ordering cost

Holding cost

Stock-out cost

4️⃣ Scenario Simulation

Simulated multiple order quantities

Calculated total inventory cost per scenario

Identified minimum-cost ordering policy

Compared optimized policy vs current policy

5️⃣ Cost Savings Estimation

Quantified savings per product-region

Converted analytics into financial impact

📈 Power BI Dashboard

The final output is a client-ready Power BI dashboard featuring:

📉 Forecast vs Actual Demand (Line Chart)

🔴 Inventory Risk Visualization (Scatter Plot)

📦 Optimal Reorder Points & EOQ

💰 Estimated Cost Savings (KPI Cards)

🎯 Product & Region slicers for decision-makers

This dashboard is designed for:

Operations Managers

Supply Chain Teams

Business Owners

Executives

📂 Repository Structure
├── data/
│   └── sales_inventory_data.csv
│
├── notebooks/
│   └── sales_forecast_inventory_optimization.ipynb
│
├── outputs/
│   └── inventory_decision_outputs.csv
│
├── dashboard/
│   └── power_bi_dashboard.pbix
│
└── README.md

📌 Key Insights (Example)

Forecast-driven inventory decisions reduced inventory-related costs by ₦200k+ per product-region annually

Simulation-based ordering policies consistently outperformed static reorder rules

Inventory optimization directly improves cash flow and service levels

💡 Why This Project Matters

This project goes beyond prediction.

It shows:

How analytics → operational decisions

How models → business value

How data science → real money saved

It reflects how analytics is used in real companies, not just academic exercises.

🔮 Future Enhancements

Multi-product joint optimization

Probabilistic demand forecasting

Safety stock optimization

Supplier lead-time uncertainty

Automated dashboard refresh

👤 Author

Victor Ebere
Data Analyst | Operations Analytics | Forecasting & Optimization

📧 Email: vecharisma@gmail.com

🔗 LinkedIn: Victor Ebere
🐦 X (Twitter): @vumalo