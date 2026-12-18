# Food Delivery Analytics Dashboard

End-to-end analytics project on food delivery order history data covering data cleaning, SQL analysis, and an interactive Power BI dashboard.

## Project Highlights

- Cleaned and transformed 21,000+ food delivery order records using Python and SQL, handling missing values, duplicates, and inconsistent data formats across order, restaurant, customer, and discount attributes.
- Analyzed order trends, average order value (AOV), repeat customer rate, cancellations, and delivery performance using SQL joins, CTEs, window functions, and DAX measures.
- Developed an interactive Power BI dashboard with week-over-week KPI tracking, anomaly detection in order volumes, delivery delay analysis, and discount impact assessment to generate actionable business insights.

## Dataset

- **File:** `data/order_history_kaggle_data.csv`
- **Records:** 21,321 rows, 29 columns
- **Source:** [Food Delivery Order History Data – Kaggle](https://www.kaggle.com/datasets/sujalsuthar/food-delivery-order-history-data)
- **Includes:** Restaurant & location details, order ID/timestamps/status, items, bill & discount breakdown, ratings/reviews, cancellations, KPT duration, rider wait time, complaints, and customer IDs.

## Tools & Technologies

- Python
- SQL
- Power BI
- DAX

## Repository Structure

```text
food-delivery-analytics-dashboard/
├── dashboard/
│   └── food_delivery_dashboard.pbix
├── data/
│   └── order_history_kaggle_data.csv
└── README.md
```

> *Note: Data cleaning scripts, SQL queries, and the completed Power BI dashboard file (`.pbix`) will be added in upcoming commits (currently a blank placeholder).*
