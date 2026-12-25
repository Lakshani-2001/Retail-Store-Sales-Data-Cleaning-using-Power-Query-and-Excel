# Retail Store Sales – Data Cleaning & Transformation

An end-to-end data cleaning project using Power Query and Excel to transform a dirty retail dataset of ~12,000 transactions into an analysis-ready dataset.

## Project Overview

The objective was to identify data-quality issues, handle missing values, investigate duplicates, standardize inconsistent values, validate transaction amounts and prepare a clean dataset for reliable sales reporting.

## Business Problem

Retail transaction data often contains incomplete records, duplicates, inconsistent text, incorrect data types and inaccurate amounts. These issues reduce the reliability of business reports and sales analysis. This project addresses them through a structured cleaning workflow.

## Dataset

11 fields: Transaction ID, Customer ID, Category, Item, Price Per Unit, Quantity, Total Spent, Payment Method, Location, Transaction Date, Discount Applied.

- **Records after cleaning:** 11,971
- **Categories:** 8

## Tools & Technologies

- Microsoft Power BI Desktop (Power Query)
- Microsoft Excel
- Excel formulas, PivotTables, Conditional Formatting

## Data Cleaning Methodology

### 1. Data Inspection
- Column profiling and structure inspection
- Missing value and error identification
- Distinct value analysis

### 2. Data Cleaning
- Missing value investigation and treatment
- Exact duplicate identification and removal
- Text standardization and data type correction
- Date standardization, split into Year, Month, and Day
- Invalid numerical value investigation

### 3. Data Validation
- Duplicate Transaction ID investigation
- Price × Quantity validation against Total Spent

## Excel Analysis

- `COUNTIF`, `COUNTBLANK`, `IF` formulas
- Conditional formatting to highlight duplicate Categories
- PivotTable: Category distribution

### Key Finding: Category Distribution

| Category | Transactions |
| --- | --- |
| Furniture | 1,525 |
| Electric Household Essentials | 1,516 |
| Milk Products | 1,513 |
| Food | 1,507 |
| Beverages | 1,496 |
| Butchers | 1,496 |
| Computers and Electric Accessories | 1,477 |
| Patisserie | 1,441 |

Distribution is fairly even across all 8 categories, with no single category dominating.

## Repository Structure

- `datasets/` – Raw and cleaned datasets
- `power-query/` – Power BI file with Power Query transformations
- `excel-analysis/` – Initial assessment and PivotTable analysis
- `screenshots/` – power query and excel screenshots

## Limitations

Missing information that could not be reliably recovered was documented and flagged rather than replaced with invented values.

## Conclusion

This project demonstrates practical data cleaning, transformation and validation skills using Power Query and Excel, producing a dataset ready for reliable retail sales reporting and further analysis.
