# International Trade & Commercial Sales Analytics

## Project Overview
This project focuses on cleaning, standardizing, and analyzing a commercial cross-border order dataset across European markets (`Germany`, `Poland`, `United Kingdom`, `Netherlands`, and `France`). The goal is to turn raw transactional data into reliable revenue metrics, return rate indicators, and shipping performance insights to support commercial and operational decision-making.

## Dataset & Structure
The repository includes the workbook, summary export, and dashboard preview:
* `International_Trade_Sales_Analytics_2026.xlsx`: Multi-tab workbook containing raw data (`01_Raw_Data`), cleaned data with audit notes (`02_Cleaned_Data`), and KPI/summary views (`03_Executive_Summary`).
* `International_Trade_Sales_Analytics_2026 - 03_Executive_Summary.csv`: Exported summary dataset.
* `2.png`: Visual preview of the summary and KPI view.

## Data Cleaning & Transformation
Key data quality steps applied before analysis:
* Removed duplicate order records (`TRD-1004`).
* Standardized date formats to `YYYY-MM-DD`.
* Normalized inconsistent country names and trailing spaces (`germany`, `GERMANY ` -> `Germany`; `UK` -> `United Kingdom`; `netherlands` -> `Netherlands`; `poland ` -> `Poland`; `france` -> `France`).
* Standardized category casing (`electronics` -> `Electronics`).
* Corrected invalid negative quantity (`-5` -> `0` on `TRD-1005`) and added `Cleaning_Note` documentation per row.
* Calculated `Gross_Revenue_EUR` and `Net_Revenue_EUR` (accounting for order discounts).

## Key Metrics & Analysis Areas
* **Revenue KPIs:** Total Net Revenue and Delivered Net Revenue across orders.
* **Return & Risk Monitoring:** Order return rate (`Returned` share of total orders) and cancellation/return tracking by category.
* **Logistics Performance:** Average shipping days for delivered orders and country-level revenue comparison.

## Dashboard Preview
![Executive Summary Preview](executive_summary.png)

## Conclusion
Structured data cleaning and standardized KPI tracking make cross-border sales, returns, and fulfillment performance much easier to audit and compare across markets and product categories. This workflow can be expanded further with automated reporting and BI visualizations.
