# SalesVista | Sales Performance Dashboard
[![Live Demo](https://img.shields.io/badge/Live_Demo-View_Dashboard-2EA44F?style=for-the-badge&logo=github)](https://mohdiliyas1.github.io/SalesVista-PowerBI-Dashboard/)

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)](Dashboard.png)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat-square)](Measures.md)
[![CSV](https://img.shields.io/badge/CSV-217346?style=flat-square)](#scope-and-validation)
[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-181717?style=flat-square&logo=github)](https://mohdiliyas1.github.io/SalesVista-PowerBI-Dashboard/)
  
Which categories generate the most revenue, and which retain the most profit per unit of sales?

![Power BI dashboard showing seven KPIs, monthly sales, category and city comparisons, payment shares and two filters](Dashboard.png)

[Read the sales report](SalesVista-Report.pdf) · [Review the KPI definitions and sample DAX](Measures.md)

## What the 80 orders show

| Category | Orders | Sales (₹) | Profit (₹) | Margin |
|---|---:|---:|---:|---:|
| Electronics | 48 | 3,562,250 | 751,550 | 21.10% |
| Furniture | 24 | 576,975 | 163,575 | 28.35% |
| Stationery | 8 | 2,164 | 1,154 | 53.33% |
| **Total** | **80** | **4,141,389** | **916,279** | **22.12%** |

Electronics generated 86% of sales. Furniture earned 7.25 percentage points more margin than Electronics. Stationery had the highest margin but contributed only ₹1,154 in profit.

**Laptop discounts.** The five orders at 10% off covered 23 laptops and earned ₹1,72,500. Four full-price orders covered 12 laptops and earned ₹1,56,000. The report shows how many units it took to offset the lower profit per laptop. These orders alone cannot tell us whether the discount increased demand.

## How to read the dashboard

- Use the monthly chart to compare payment methods. Gaps indicate months without recorded transactions for that method.
- Compare sales by city and category, then check each payment method's share of total profit. UPI led in profit share (33.99%), while cards led in margin (23.62%).
- In Power BI, set the Order Date slider to the full range. Selecting East narrows the sample to 8 orders, 26 units and ₹5,68,300 in sales. All eight orders came from Kolkata, so this view cannot represent the wider region.

## Scope and validation

The sample retail sales dataset (CSV) covers 9 January to 28 October 2026, with 80 distinct order IDs across 10 cities and four regions. Each row represents one order. Sales reconcile to quantity × unit price × (1 − discount rate), and profit reconciles to sales less cost. The dashboard displays amounts in Indian rupees (INR).

This is a descriptive portfolio exercise. Ten months of sparse data cannot establish annual seasonality or show that a payment method causes higher profits. The GitHub preview is static. The source CSV and Power BI model are excluded to keep row-level records private.
