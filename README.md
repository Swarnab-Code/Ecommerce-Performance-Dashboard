# 🛒 E-Commerce Order & Customer Analytics Platform

An Excel-based e-commerce analytics project that transforms raw transaction data into actionable business insights through **Power Query, PivotTables, PivotCharts, KPIs, and an interactive dashboard**.

---

## 📌 Project Overview

The **E-Commerce Order & Customer Analytics Platform** analyses six months of e-commerce transaction data, from **January to June 2026**. It explores revenue and order performance, product and category contributions, country-wise sales, transaction statuses, weekday performance, and customer-level sales.

The project demonstrates an end-to-end Excel analytics workflow, from data preparation to interactive business reporting.

## 🖼️ Dashboard Screenshots

### 1. Main Dashboard

![Main Dashboard](SCREENSHOTS/Dashboard.png)

## 🎯 Project Objectives

- 🧹 Clean and transform raw e-commerce transaction data.
- 💰 Evaluate overall revenue, order volume, and quantity sold.
- 📦 Identify top-performing products and product categories.
- 🌍 Compare revenue across countries.
- 📅 Analyse monthly and weekday sales performance.
- 🔎 Examine transaction statuses, including valid sales, cancellations, returns, adjustments, and invalid transactions.
- 👥 Explore customer-level sales performance.
- 📊 Build an interactive dashboard with slicers for dynamic analysis.

## 📂 Dataset Information

| Attribute | Details |
| --- | --- |
| Dataset | E-Commerce Transaction Dataset |
| Data records in current workbook | 48,488 |
| Time period | January–June 2026 |
| Data format | Excel |
| Number of columns | 19 |
| Worksheets | `Raw_Data`, `Analysis`, `Dashboard` |

### 🧾 Dataset Columns

#### Original transaction fields

- `InvoiceNo` – Transaction or invoice identifier.
- `StockCode` – Product identifier.
- `ProductName` – Name of the product.
- `ProductCategory` – Product category.
- `Quantity` – Number of units recorded in the transaction.
- `InvoiceDate` – Transaction date and time.
- `UnitPrice` – Price per unit.
- `CustomerID` – Customer identifier.
- `CustomerName` – Customer name.
- `Country` – Country associated with the transaction.

#### Additional analysis fields

- `TransactionStatus` – Classification of the transaction.
- `SalesAmount` – Sales amount calculated for the transaction line.
- `QuantitySold` – Quantity considered for sales analysis.
- `Month` – Month name derived from the invoice date.
- `YearMonth` – Year and month field for chronological analysis.
- `OrderValue` – Order-level value used in the analysis.
- `OrderQuantity` – Order-level quantity used in the analysis.
- `WeekDay` – Weekday derived from the invoice date.
- `WeekDayNo` – Numeric weekday field used for weekday sorting.

## 🛠️ Tools & Technologies

- Microsoft Excel 2021
- Power Query
- Excel Tables
- PivotTables
- PivotCharts
- Excel Slicers
- Excel Formulas

## 🧹 Data Cleaning & Transformation

The raw transaction data was prepared using **Power Query**. Key operations included:

- Handling missing and invalid values.
- Correcting column data types.
- Standardising text with Trim and Clean.
- Cleaning product names, categories, customer names, and country values.
- Handling date conversion errors.
- Removing duplicate records.
- Creating a `TransactionStatus` classification.
- Adding calculated fields such as `SalesAmount` and `QuantitySold`.
- Creating date-based fields for monthly, year-month, and weekday analysis.
- Preparing order-level fields for order value and order quantity analysis.

## 📈 Key Performance Indicators (KPIs)

The Analysis worksheet contains the following headline metrics:

1. **Total Revenue** – Revenue represented by the current analysis selection.
2. **Total Quantity Sold** – Total quantity included in sales analysis.
3. **Total Orders** – Distinct count of invoice numbers.
4. **Average Order Value (AOV)** – Average order value.
5. **Best Selling Weekday** – Weekday identified by the KPI calculation.

The displayed KPI values can change when the relevant analysis filters are changed.

## 📊 Analysis & Visualisations

The workbook includes these analytical views:

| Analysis | Purpose |
| --- | --- |
| Monthly Revenue Trend | Tracks revenue across the six-month period. |
| Top 10 Products by Revenue | Highlights the products generating the highest revenue. |
| Category-wise Revenue Distribution | Compares revenue contributions by product category. |
| Country-wise Revenue | Examines geographical revenue distribution. |
| Transaction Status Distribution | Compares transactions across status classifications. |
| Top 5 Customers by Revenue | Shows the five customers with the highest recorded sales value. |
| Weekday Analysis | Compares quantity sold across weekdays. |
| Transaction Status Analysis | Summarises distinct invoice counts by transaction status. |

## 🎛️ Interactive Dashboard

The Dashboard worksheet provides an interactive view of the project’s sales analysis.

Available slicers:

- 📅 **Month**
- 🌍 **Country**
- 🏷️ **Product Category**

Use the slicers to filter the dashboard and explore how sales performance changes across different months, countries, categories, and transaction statuses.

## 💡 Business Decisions & Recommendations

- **Overall Sales:** Track key KPIs and investigate sales declines.
- **Monthly Revenue:** Identify peak and low-sales months; plan promotions, inventory, and staffing.
- **Product Performance:** Stock bestsellers and review low-performing products.
- **Category Performance:** Prioritise strong categories and promote weaker ones.
- **Country-wise Sales:** Focus on high-revenue markets and explore weaker markets.
- **Weekday-wise Sales:** Align stock, staffing, and promotions with weekday demand; review patterns in the top country.
- **Transaction Status:** Monitor cancellations, returns, and adjustments to improve the buying experience.
- **Business Improvement:** Review dashboard insights.

## ✅ Conclusion

This project demonstrates how **Microsoft Excel 2021 and Power Query** can be used to clean, transform, analyse, and visualise e-commerce transaction data. Through KPIs, PivotTables, PivotCharts, and interactive slicers, the workbook provides a consolidated view of revenue, orders, products, categories, countries, transaction statuses, and weekday performance.

## 🚀 Future Improvements

- Improve customer-level analysis and customer segmentation.
- Add customer retention and repeat-purchase analysis.
- 🤖 **Integrate an AI-powered assistant into Excel** so users can ask questions about the workbook data in natural language and quickly receive relevant answers, explanations, and insights.
- Enable the AI assistant to interpret data-related questions and provide answers based on the available dataset and, where supported, the user's selected filters.
- Automate data refresh and reporting.
- Expand the dashboard with additional time periods and datasets.
- Add further business KPIs and deeper sales insights.

---

### ℹ️ Project Details

- **Project Type:** Advanced Excel / Data Analytics
- **Tools:** Microsoft Excel 2021, Power Query, PivotTables, PivotCharts, and Slicers
- **Analysis Period:** January–June 2026
