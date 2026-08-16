# Coffee Shop Sales Analysis Dashboard

## Project Overview

This project was completed as **Project 1 of my Labmentix Internship Program**.

The project focuses on analyzing coffee shop transaction data using **Microsoft Power BI**. The dashboard provides an interactive view of sales performance, product performance, store performance, and sales patterns over time.

## Internship

**Organization:** Labmentix
**Project:** Real World Coffee Shop Sales Analysis
**Project Duration:** 03-08-2026 to 10-08-2026
**Tool:** Microsoft Power BI
**Dataset:** 149,116 transaction records

## Dataset

The dataset was provided in Excel format and contains the following fields:

* transaction_id
* transaction_date
* transaction_time
* transaction_qty
* store_id
* store_location
* product_id
* unit_price
* product_category
* product_type
* product_detail

The dataset was validated before analysis and no invalid data entries or blank spaces were found.

## Data Preparation

The following preparation steps were performed:

* Dataset validation
* Revenue calculation
* Time column transformation
* Data ordering based on transaction ID
* Date table creation
* Additional calculated columns
* DAX measure creation

### Revenue

Revenue was calculated using:

```DAX
Revenue = transaction_qty * unit_price
```

## Data Modeling

A dedicated DateTable was created using DAX:

```DAX
DateTable =
CALENDAR(
    MIN(Transactions[transaction_date]),
    MAX(Transactions[transaction_date])
)
```

Additional date-related columns were created for:

* Month Name
* Month Number
* Week Number
* Weekday
* Weekday Number
* Day Number

Additional transaction-level columns were created for:

* Hour
* Day
* Day Type

## DAX Measures

### Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(Transactions[transaction_id])
```

### Total Quantity Sold

```DAX
Total Quantity Sold =
SUM(Transactions[transaction_qty])
```

### Total Sales

```DAX
Total Sales =
SUM(Transactions[Revenue])
```

## Dashboard Components

The interactive Power BI dashboard contains:

* KPI Cards
* Month Slicer
* Calendar Matrix
* Sales Per Day and Hour Matrix
* Sales by Transaction Date
* Sales by Day Type
* Sales by Store Location
* Sales by Product Category
* Sales by Product Type
* Conditional Formatting with Data Bars

## Key Business Insights

* Total sales were approximately **$698.81K**.
* **149,116** orders/transactions were recorded.
* **214,470** total product quantities were sold.
* Sales increased from approximately **$81.68K in January to $166.49K in June**.
* Coffee contributed approximately **38.63%** of total revenue.
* Coffee and Tea together contributed approximately **66.74%** of total revenue.
* Barista Espresso was the highest-performing product type at approximately **$91.41K**.
* Store performance was relatively evenly distributed among the three locations.
* Weekdays contributed approximately **72.06%** of total revenue.
* The period between **7 AM and 10 AM contributed approximately 45.8%** of total revenue.

## Project Outcome

The final outcome is an interactive Power BI Coffee Shop Sales Analysis Dashboard that allows users to filter and analyze sales data based on different time periods and business dimensions.

This project provided practical experience in:

* Microsoft Excel
* Power BI
* Data Validation
* Data Transformation
* Data Modeling
* DAX
* Data Visualization
* Conditional Formatting
* Business Intelligence
* Business Analysis

## Project Status

**Project 1 – Completed**
