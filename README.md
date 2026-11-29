# BMW Car Sales Dashboard

**Stack:** Power BI · Power Query · Excel

An interactive BMW sales dashboard built from a 50,000-row dataset.

## What it does

- Landing page where you pick a model: M3, i8, X3 or X6.
- A dedicated page per model with navigation arrows to move between them.
- Year slicers (2022, 2023, 2024) that filter everything instantly.
- KPI cards for total Price (USD), Sales Volume and Average Engine Size.
- Donut chart comparing Manual vs Automatic transmissions; bar chart of sales by car color.

## Findings

- The X6 led total price value (72.97M), followed by the X3, i8 and M3.
- Manual vs Automatic is almost an even split across all four models.
- Blue was the top color for the X6, X3 and i8; grey led for the M3.

## The challenge that taught the most

Engine sizes like 3.5 and 1.6 were showing up in Power BI as dates (3/5/2026, 1/6/2026) - mixed text and number values in the Excel column confused Power Query's automatic type detection. Fixing it meant cleaning the source data and setting the data type properly: data cleaning comes before any visual.

## Dashboard walkthrough

The full 5-page walkthrough is in [docs/bmw-car-sales-dashboard.pdf](docs/bmw-car-sales-dashboard.pdf), with page screenshots in [docs/](docs).

Case study on my portfolio: https://ahmedmohameddata.vercel.app/en/work/bmw-car-sales-dashboard
More of my data work: https://www.kaggle.com/ahmedmohamedibrahim1
