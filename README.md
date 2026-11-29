# BMW Car Sales Dashboard

**Stack:** Power BI · DAX · Excel

An interactive car sales dashboard covering $371M+ in YTD sales across 13,300+ vehicles.

## What it does

- Overview page with YTD/MTD KPI cards (sales, average price, cars sold), a weekly sales trend chart, sales breakdowns by body style and color, a dealer-region map and a company-wise performance table.
- Details page with full transaction-level records.
- DAX time-intelligence measures (TOTALYTD, SAMEPERIODLASTYEAR, TOTALMTD) with dynamic color-coded YoY growth indicators.
- Cleaned mixed-type fields such as engine size in Power Query to keep figures accurate.

## Dataset

The full data model is published on Kaggle: [Car Sales Dashboard](https://www.kaggle.com/datasets/ahmedmohamedibrahim1/car-sales-dashboard) - 23,906 rows across 16 columns (car_id, date, customer, dealer, company, model, engine, transmission, color, price, body style, dealer region) plus a Calendar table for the YTD/MTD/YoY measures.

Case study on my portfolio: https://ahmedmohameddata.vercel.app/en/work/bmw-car-sales-dashboard
More of my data work: https://www.kaggle.com/ahmedmohamedibrahim1
