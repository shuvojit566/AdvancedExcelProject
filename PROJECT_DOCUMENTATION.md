# Project Documentation

## E-Commerce Order & Customer Analytics Platform

### 1. Project overview

This project is an Excel analytics workbook for reviewing e-commerce orders, sales, customers, and delivery performance. It includes a synthetic FY2025 dataset with 650 order rows, an interactive dashboard, and PivotTable analysis with slicers.



### 2. Objectives

- Summarize sales, profit, order volume, and average order value.
- Explore results by region, product category, payment method, month, order status, and customer segment.
- Review delivery timeliness, returns, and customer counts.
- Demonstrate Excel tables, formulas, charts, PivotTables, slicers, and a scoring rubric.

### 3. Workbook layout

| Worksheet | Contents |
|---|---|
| **Dashboard** | KPI cards and charts. Region, Product Category, and Payment Method slicers filter the analysis. |
| **Pivot Analysis** | Seven shared-cache PivotTables, slicers, and supporting analysis. |
| **Order Data** | The source table containing 650 synthetic orders and the fields listed below. |

The three slicer fields are connected to all seven PivotTables. Dashboard KPI and chart support formulas read from those filtered PivotTables. The Order Data sheet is the source table; it is not hidden or filtered by the PivotTable slicers.

### 4. Data dictionary

| Field | Description |
|---|---|
| Order ID | Unique sample order identifier. |
| Order Date | Sample order date in FY2025. |
| Year, Month, Quarter | Calendar groupings derived from the order date. |
| Customer ID | Sample customer identifier. |
| Customer Name | Synthetic customer name. |
| Customer Segment | Illustrative segment: New, Returning, VIP, or At Risk. |
| City | Sample customer/order city. |
| Region | North, South, East, West, or Central. |
| Product Category | Electronics, Fashion, Home & Kitchen, Beauty, Sports, or Books. |
| Product | Illustrative product name. |
| Quantity | Units ordered. |
| Unit Price | Sample price per unit. |
| Discount % | Order discount rate. |
| Gross Sales | Quantity multiplied by unit price. |
| Net Sales | Gross Sales after discount. |
| Cost | Illustrative estimated cost. |
| Profit | Net Sales less estimated cost. |
| Profit Margin | Profit divided by Net Sales. |
| Payment Method | UPI, Credit Card, Debit Card, COD, Wallet, or Net Banking. |
| Order Status | Sample status, such as Delivered, Returned, Cancelled, or In Transit. |
| Delivery Days | Sample delivery duration in days. |
| Delivery SLA | On Time, Late, or N/A. Delivered orders of five days or less are marked On Time. |
| Repeat Customer | Illustrative synthetic Yes/No customer flag. |
| Rating | Sample rating from 1 to 5. |
| Channel | Website, Mobile App, Marketplace, or Social Commerce. |

### 5. KPI definitions

| KPI | Definition |
|---|---|
| Net Sales | Sum of order-level net sales after discounts. |
| Gross Profit | Sum of Net Sales less estimated Cost. |
| Orders | Count of order records. |
| Average Order Value | Net Sales divided by order count. |
| Profit Margin | Total Profit divided by total Net Sales. |
| On-Time Delivery Rate | Delivered orders marked On Time divided by delivered orders with an On Time or Late SLA. |
| Return Rate | Returned orders divided by all orders in the selected population. |
| Unique Customers | Count of distinct Customer IDs represented in the selected population. |

When slicers are active, the dashboard KPIs and chart summaries reflect the selected Region, Product Category, and Payment Method values.

### 6. Using the slicers

1. Open the **Dashboard** or **Pivot Analysis** worksheet.
2. Select one or more values in the Region, Product Category, or Payment Method slicers.
3. Use the slicer clear-filter icon to restore the full sample.
4. Review the KPI cards and charts on the Dashboard, or inspect the PivotTables on Pivot Analysis.

Slicers filter the analysis PivotTables and outputs connected to them. They do not alter the source records, rubric, or documentation.

### 7. Refreshing and extending the data

To refresh the current analysis in Excel, choose **Data → Refresh All**. If adding orders, append rows to the source table and confirm the PivotTable source range includes the new rows before refreshing. Check that totals and order counts reflect the expected row count.

The workbook is saved as `.xlsx` and does not contain an embedded VBA project. If a macro-enabled deliverable is required, save a separate copy as `.xlsm`, review the code, then add an approved refresh macro such as:



### 8. Synthetic-data notes

All sample records and customer details are fictional. Costs, customer segments, repeat-customer flags, order statuses, ratings, delivery days, and sales channels are illustrative values for demonstrating analysis workflows. They are not actual company results and should not be used for business decisions.


