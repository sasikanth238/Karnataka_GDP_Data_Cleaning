# Karnataka District-Wise GDP & Growth Rate — Data Cleaning & Validation

## Project Overview
This project focuses on auditing, structuring, and validating district-wise Gross Domestic Product (GDP at current prices, in ₹ Crore) and Year-over-Year (YoY) growth rates across 27 districts of Karnataka from **1999-00 to 2005-06**.

## Folder Structure
- `raw/` — Original untouched CSV dataset (`13 rows × 29 columns`).
- `cleaned/` — Formatted Excel workbook containing the validated dataset and summary analysis.

## Data Quality & Verification Steps
- **Completeness Check:** Audited all 377 data cells across 27 district columns and 2 metadata columns (`Year`, `Description`) to confirm zero missing or blank entries.
- **Header & Naming Consistency:** Verified uniform spelling and formatting across all 27 district headers and financial year labels (`1999-00` to `2005-06`).
- **Calculation Accuracy:** Cross-checked YoY growth rate figures against year-over-year GDP changes to ensure zero formula or transcription discrepancies.
- **Structured Reporting:** Separated raw source data from the cleaned reporting workbook for auditability.

## Tools Used
- **Microsoft Excel** — Data Cleaning, Data Validation, Pivot Tables, Formula Verification, and Spreadsheet Formatting
