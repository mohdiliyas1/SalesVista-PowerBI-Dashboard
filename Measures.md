# SalesVista | Measure reference

These are equivalent DAX examples for rebuilding the dashboard. Replace 'Sales' with the actual model table name. Create each measure separately.

```dax
Total Sales = SUM('Sales'[Sales])

Total Profit = SUM('Sales'[Profit])

Total Orders = DISTINCTCOUNT('Sales'[OrderID])

Total Units Sold = SUM('Sales'[Quantity])

Average Order Value = DIVIDE([Total Sales], [Total Orders])

Average Profit per Order = DIVIDE([Total Profit], [Total Orders])

Profit Margin = DIVIDE([Total Profit], [Total Sales])
```

Format Profit Margin as a percentage with two decimals. Calculate it from the totals in the current filter context. Averaging row percentages would give small and large orders equal weight.

## Acceptance checks

| Measure | All orders | East only |
|---|---:|---:|
| Sales | 4,141,389 | 568,300 |
| Profit | 916,279 | 115,500 |
| Orders | 80 | 8 |
| Units | 261 | 26 |
| Average order value | 51,767.36 | 71,037.50 |
| Average profit per order | 11,453.49 | 14,437.50 |
| Margin | 22.12% | 20.32% |

Clear the date filter before testing East. Clear the region filter afterward and verify that all totals return to the first column.
