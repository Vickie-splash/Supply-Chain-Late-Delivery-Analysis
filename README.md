# Supply Chain and Late Delivery Analysis



> **A Structured Lending & Credit Risk Analysis Using Excel, SQL and PowerBI | Prepared by Victoria Onyenso**

## Key Metrics at a Glance


## Table of Contents

1. [Introduction](#1-introduction)
2. [Executive Summary](#2-executive-summary)
3. [Data Description](#2-data-description)
4. [Methodology](#3-methodology)
5. [Analysis and Findings](#4-analysis-and-findings)
6. [Key Insights](#5-key-insights)
7. [Recommendations](#6-recommendations)
8.  [Limitations](#8-limitations)
9. [Conclusion](#7-conclusion)
10.  [Appendix](#9-appendix)

## 1. Introduction 

## Domain & Supply Chain Context

An E-commerce business rely on timely order fulfillment to retain customers and protect profit margins. This report presents a structured fulfillment and late delivery analysis of 180,000 order lines across 53 columns from the DataCo Smart Supply Chain dataset. It evaluates which shipping modes, markets, regions, and product categories drive delivery delays and profit losses. It also provides insights on where fulfillment operations can improve to reduce customer churn.

## Background & Purpose of the Study

To analyze the supply chain dataset provided in order to identify where, how, and on what products deliveries run late as well as the financial cost of those delays and to generate evidence-based insights for logistics optimization and customer retention.

The project was carried out as a multi-tool data analytics project using:

* **Microsoft Excel** — data importing (1252: Western European encoding), duplicate/anomaly checks, and text standardization
* **SQL (SQLite / SSMS)** — structured business queries, late delivery rate breakdowns, and profit comparisons
* **Power BI** — interactive dashboarding, visual KPI tracking, and slicers




## Data Description

### Dataset Overview
The dataset (`DataCoSupplyChainDataset.csv`) has about **180,000 order lines** and **53 columns**[span_0](start_span)[span_0](end_span). It covers order and shipping dates, expected vs. actual shipping days, delivery status, shipping modes, markets, regions, product categories, sales, discounts, and profit[span_1](start_span)[span_1](end_span).

| Column Name | Data Type | What It Means |
| :--- | :--- | :--- |
| `Order Id` / `Order Item Id` | Integer | Unique ID numbers for each order and order item |
| `Customer Fname` / `Lname` | Text | Customer first and last names (combined into `Customer_Name`)[span_2](start_span)[span_2](end_span) |
| `order date (DateOrders)` | Date/Time | The date and time the customer placed the order[span_3](start_span)[span_3](end_span) |
| `shipping date (DateOrders)` | Date/Time | The date and time the order was shipped out[span_4](start_span)[span_4](end_span) |
| `Days for shipping (real)` | Integer | Actual number of days it took to ship the order[span_5](start_span)[span_5](end_span) |
| `Days for shipment (scheduled)` | Integer | Expected number of days the shipment was supposed to take[span_6](start_span)[span_6](end_span) |
| `Delivery Status` | Text | Whether the order was late, on time, early, or cancelled[span_7](start_span)[span_7](end_span) |
| `Shipping Mode` | Text | Shipping option chosen (e.g., Standard Class, First Class, Same Day) |
| `Market` & `Order Region` | Text | The global market and specific region where the order was placed[span_8](start_span)[span_8](end_span) |
| `Category Name` | Text | The category of the product ordered[span_9](start_span)[span_9](end_span) |
| `Sales` | Decimal | Total sales amount for the order line[span_10](start_span)[span_10](end_span) |
| `Discount` | Decimal | Discount given on the order line[span_11](start_span)[span_11](end_span) |
| `Profit` | Decimal | Net profit (or loss) made on the order line[span_12](start_span)[span_12](end_span) |

---

## Data Cleaning

To keep the work organized and easy to check, the dataset was cleaned in Excel across three sheets (`Raw_Data`, `Clean_Data`, and `Final_Data`):

### 1. Importing & Setup (`Raw_Data`)
* Opened `DataCoSupplyChainDataset.csv` in Excel using **Data → From Text/CSV** and set File Origin to **1252: Western European** so customer and location names display properly.

### 2. Removing Unneeded Columns (`Clean_Data`)
Deleted columns that had masked data, were empty, or added no value to the analysis:
* `Customer Email` (masked data)
* `Customer Password` (masked data)
* `Product Description` (empty)
* `Product Image` (not needed for analysis)
* `Order Zipcode` (mostly blank)

### 3. Creating & Fixing Columns
* **Full Name:** Combined `Customer Fname` and `Customer Lname` into a single column called `Customer_Name`
* **Dates:** Converted `order date (DateOrders)` and `shipping date (DateOrders)` into real Excel dates, and split out **Order Date**, **Year**, and **Month** into separate columns
* **Shipping Delay:** Added a new column `Delay_Days` using the formula: `Days for shipping (real) - Days for shipment (scheduled)`
### 4. Checking for Errors & Cleaning Text 
* **Error Checks:** Checked the dataset for duplicate order item rows (0 found) and negative sales ( 0 found)
* **Text Clean-Up:** Trimmed extra spaces and fixed inconsistent capitalization across product category and region names




