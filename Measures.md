# SalesVista | DAX Measures

The following DAX formulas represent the seven key performance indicators (KPIs) in the SalesVista dashboard, covering revenue, profitability, order volume and sales performance. The table name Sales is used for reference.
```dax
Total Sales = SUM('Sales'[Sales])

Total Profit = SUM('Sales'[Profit])

Total Orders = DISTINCTCOUNT('Sales'[OrderID])

Total Units Sold = SUM('Sales'[Quantity])

Average Order Value = DIVIDE([Total Sales], [Total Orders])

Average Profit per Order = DIVIDE([Total Profit], [Total Orders])

Profit Margin = DIVIDE([Total Profit], [Total Sales])
```

Profit margin is calculated by dividing total profit by total sales. This ensures accurate profitability analysis across different regions and date ranges.
## 	KPI Validation

| Measure | All orders | East only |
|---|---:|---:|
| Sales | 4,141,389 | 568,300 |
| Profit | 916,279 | 115,500 |
| Orders | 80 | 8 |
| Units | 261 | 26 |
| Average order value | 51,767.36 | 71,037.50 |
| Average profit per order | 11,453.49 | 14,437.50 |
| Margin | 22.12% | 20.32% |

The table compares overall performance with the East region for the full reporting period, illustrating how regional filtering affects each KPI.
