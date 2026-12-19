# Client Sales Data — Cleaning & Dashboard (Excel + Power Query)

Cleaned and analyzed 5,150 rows of raw client sales data in Excel, with all cleaning
steps saved in Power Query so new data can be refreshed automatically.

![Client Sales Dashboard](dashboard.png)

## Cleaning (Power Query)
- Removed duplicate Order IDs: 5,150 rows → 5,000 orders
- Fixed mixed date formats (dd/mm/yyyy and mm/dd/yyyy in one column).
  Rule: the part greater than 12 is the day; ambiguous dates assumed dd/mm/yyyy.
- Standardized Category and Product names with Trim + Capitalize Each Word
- Found 136 orders with missing Price — counted in Total Orders, excluded from
  Revenue and Average Order Value
- Added Revenue = Quantity x Price

## KPIs
- Total Revenue: 23,810,667
- Total Orders: 5,000
- Total Units: 8,875
- Average Order Value: 4,895.29 (over 4,864 priced orders)

## Dashboard
KPI cards, Revenue by Category, Top 10 Products, Monthly Revenue Trend,
Category slicer connected to all charts, and a 3-month sales forecast
(FORECAST.LINEAR): 2.83M, 2.96M, 3.10M — an estimate based on the past trend.

## Tools
Microsoft Excel, Power Query, Pivot Tables, Charts, Slicers
