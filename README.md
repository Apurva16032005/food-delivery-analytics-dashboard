# Food Delivery Analytics Dashboard

End-to-end analytics project on food delivery order history data covering data cleaning, SQL analysis, and an interactive Power BI dashboard.

## Project Highlights

- Cleaned and transformed 21,000+ food delivery order records using Python and SQL, handling missing values, duplicates, and inconsistent data formats across order, restaurant, customer, and discount attributes.
- Analyzed order trends, average order value (AOV), repeat customer rate, cancellations, and delivery performance using SQL joins, CTEs, window functions, and DAX measures.
- Developed an interactive Power BI dashboard with week-over-week KPI tracking, anomaly detection in order volumes, delivery delay analysis, and discount impact assessment to generate actionable business insights.

## Dataset

- **File:** `data/raw/food_delivery.csv`
- **Records:** 21,321 rows, 29 columns
- **Source:** [Food Delivery Order History Data – Kaggle](https://www.kaggle.com/datasets/sujalsuthar/food-delivery-order-history-data)
- **Includes:** Restaurant & location details, order ID/timestamps/status, items, bill & discount breakdown, ratings/reviews, cancellations, KPT duration, rider wait time, complaints, and customer IDs.

## Tools & Technologies

- Python
- SQL
- Excel
- Power BI
- DAX

## Repository Structure

```text
food-delivery-analytics-dashboard/
├── data/
│   ├── raw/
│   │   └── food_delivery.csv
│   ├── processed/
│   │   └── cleaned_orders.csv
│   └── rejected/
├── notebooks/
│   ├── 01_data_profiling.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_eda.ipynb
├── excel/
│   └── data_validation.xlsx
├── sql/
│   ├── 01_database_setup.sql
│   ├── 02_data_validation.sql
│   ├── 03_business_analysis.sql
│   └── 04_advanced_analysis.sql
├── powerbi/
│   └── Food_Delivery_Analytics.pbix
├── screenshots/
├── reports/
│   ├── data_quality_report.csv
│   └── weekly_business_report.md
└── README.md
```

> *Note: Data profiling, cleaning, and EDA notebooks, the cleaned dataset (`data/processed/cleaned_orders.csv`), and the data quality report (`reports/data_quality_report.csv`) are complete. SQL scripts, Excel validation workbook, weekly business report, screenshots, and the Power BI dashboard (`.pbix`) will be added in upcoming commits.*
