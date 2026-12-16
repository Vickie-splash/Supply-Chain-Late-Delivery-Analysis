# Supply Chain and Late Delivery Analysis



> **A Structured Supply& Late Delivery Analysis Using Excel,and PowerBI | Prepared by Victoria Onyenso**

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

* **Power BI** — interactive dashboarding, visual KPI tracking, and slicers




## Data Description

### Dataset Overview
The dataset (`DataCoSupplyChainDataset.csv`) has about **180,000 order lines** and **53 columns**. It covers order and shipping dates, expected vs. actual shipping days, delivery status, shipping modes, markets, regions, product categories, sales, discounts, and profits

| Column Name | Data Type | What It Means |
| :--- | :--- | :--- |
| `Order Id` / `Order Item Id` | Integer | Unique ID numbers for each order and order item |
| `Customer Fname` / `Lname` | Text | Customer first and last names (combined into `Customer_Name`)|
| `order date (DateOrders)` | Date/Time | The date and time the customer placed the order |
| `shipping date (DateOrders)` | Date/Time | The date and time the order was shipped out|
| `Days for shipping (real)` | Integer | Actual number of days it took to ship the order |
| `Days for shipment (scheduled)` | Integer | Expected number of days the shipment was supposed to take |
| `Delivery Status` | Text | Whether the order was late, on time, early, or cancelled |
| `Shipping Mode` | Text | Shipping option chosen (e.g., Standard Class, First Class, Same Day) |
| `Market` & `Order Region` | Text | The global market and specific region where the order was placed |
| `Category Name` | Text | The category of the product ordered |
| `Sales` | Decimal | Total sales amount for the order line|
| `Discount` | Decimal | Discount given on the order line |
| `Profit` | Decimal | Net profit (or loss) made on the order line |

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

## 4. Methodology

### Analytical Tools
This project uses a multi-stage workflow combining Microsoft Excel, SQL, and Power BI across approximately 180,000 order lines and 53 columns from `DataCoSupplyChainDataset.csv`.

| Stage | Tool | Core Activities & Deliverables |
| :--- | :--- | :--- |
| 1. Data Preparation & Cleaning | Microsoft Excel (`Raw_Data`, `Clean_Data`, `Final_Data`) | Imported `DataCoSupplyChainDataset.csv` using `1252: Western European` encoding; removed masked, empty, or unneeded columns (`Customer Email`, `Customer Password`, `Product Description`, `Product Image`, `Order Zipcode`); merged `Customer_Name`; split out `Order Date`, `Year`, and `Month`; calculated `Delay_Days`; checked for duplicate order items and negative sales; and standardized text fields|


| Stage | Tool | Core Activities & Deliverables |
| :--- | :--- | :--- |
| 2. Interactive Visualization | Microsoft Power BI | Built an interactive dashboard with KPI cards, slicers, and visuals tracking delivery performance, shipping modes, regions, product categories, sales, and profit |



### Excel Functions Used
* `TRIM` : Removed extra spaces from text columns.
* `PROPER` : Standardized capitalization across colunms
* ` COUNTIF : To check for values < 0 across Sales




## 5. Analysis & Findings

### Late Deliveries by Market
Across the dataset, a total of **98,977 orders** were delivered late. Breaking down the delays by global market reveals where the highest volume of late deliveries occurs:



| Market | Total Late Delivery |
| :--- | :---: |
| Africa | 6,340 |
| Europe | 27,743 |
| LATAM | 28,044 |
| Pacific Asia | 22,712 |
| USCA | 14,138 |
| **Grand Total** | **98,977** |




#### Key Findings 
* **Top Two Markets Drive Most Of The Delays:** **LATAM** (28,044 late deliveries) and **Europe** (27,743 late deliveries) have the highest numbers of late orders .

  
* **3rd Highest Market, Pacific Asia:**  with **22,712** late deliveries (22.95%)
  
* **Lower delays in USCA and Africa:** **USCA** (14,138) and **Africa** (6,340) have the fewest late deliveries 



### Late Deliveries by Order Region
Breaking down the **98,977** late deliveries across individual regions shows the exact areas experiencing the highest volume of shipping delays:

| Order Region | Total Late Delivery |
| :--- | :---: |
| **Central America** | 15,518 |
| **Western Europe** | 15,140 |
| **South America** | 8,111 |
| **Oceania** | 5,482 |
| **Southeast Asia** | 5,297 |
| **Northern Europe** | 5,292 |
| **Southern Europe** | 5,129 |
| **Caribbean** | 4,415 |
| **South Asia** | 4,350 |
| **West of USA** | 4,313 |
| **Eastern Asia** | 3,955 |
| **East of USA** | 3,849 |
| **West Asia** | 3,322 |
| **US Center** | 3,252 |
| **South of USA** | 2,256 |
| **Eastern Europe** | 2,182 |
| **West Africa** | 1,953 |
| **North Africa** | 1,762 |
| **East Africa** | 1,036 |
| **Central Africa** | 972 |
| **Southern Africa** | 617 |
| **Canada** | 468 |
| **Central Asia** | 306 |
| **Grand Total** | **98,977** |




#### Key Findings 
* **Top Two Regions:** Late deliveries happen most in **Central America** (15,518), followed closely by **Western Europe** (15,140).
  
* **Regional Concentration:** **South America** (8,111), **Oceania** (5,482), and **Southeast Asia** (5,297) round out the top five regions, while **Central Asia** (306) and **Canada** (468) record the lowest numbers of late orders.
  
* **Volume vs. Delay Rate:** Just like at the market level, smaller regions show lower late-delivery counts mainly because they have fewer total orders, not necessarily because shipping is faster. 





### Delivery Performance & Average Delay by Shipping Mode
Analyzing order volume and average delay days across shipping mode reveals how each delivery option performs against its scheduled timeline:

| Shipping Mode | Total Orders | Average Delay (Days) |
| :--- | :---: | :---: |
| **Standard Class** | 107,752 | 0.00 |
| **Second Class** | 35,216 | 1.99 |
| **First Class** | 27,814 | 1.00 |
| **Same Day** | 9,737 | 0.48 |
| **Grand Total** | **180,519** | **0.57** |





#### Key Insights
* **Second Class Has the Worst Delay:It has the longest average delay at **1.99 days (nearly 2 full days)** across **35,216** orders making it the slowest shipping option.
  
* **First Class Runs 1 Day Behind Schedule:** **First Class** orders (**27,814** orders) arrive an average of **1.00 day** late. Because customers pay more for faster shipping, a consistent 1-day delay creates a high risk of customer frustration.
* **Standard Class Has Average Zero Delay: handles the bulk of all orders (**107,752** orders), and its average delay is **0.00 days**.
  
* **Same Day Has Small Delays on Average:** **Same Day** is the least used option (**9,737** orders) and averages **0.48 days** (about 11.5 hours) of delay, bringing the overall average delay across all **180,519** orders to **0.57 days** (about 13.7 hours).


### Late Deliveries vs. Total Orders by Market
Comparing total late deliveries against the total number of orders in each market shows how order volume relates to shipping delays across global regions:

| Market | Total Late Delivery | Number of Orders | Late Delivery Rate (%) |
| :--- | :---: | :---: | :---: |
| **LATAM** | 28,044 | 51,594 | 54.36% |
| **Europe** | 27,743 | 50,252 | 55.21% |
| **Pacific Asia** | 22,712 | 41,260 | 55.05% |
| **USCA** | 14,138 | 25,799 | 54.80% |
| **Africa** | 6,340 | 11,614 | 54.59% |
| **Grand Total** | **98,977** | **180,519** | **54.83%** |

#### Key Insights
* **More Orders Bring More Delays:** **LATAM** (**51,594** orders) and **Europe** (**50,252** orders) handle the largest share of company business, which explains why they have the highest numbers of late deliveries (**28,044** and **27,743**).
* **Over Half of Orders Are Late Everywhere:** Across all **180,519** orders, **98,977** arrived late—an overall late delivery rate of **54.83%**. Every single market falls within a tight range of **54.36% to 55.21%**, meaning more than 1 in 2 orders runs late regardless of where the customer is located.
* **Small Markets Face the Same Delay Risk:** Even though **Africa** (**11,614** orders) and **USCA** (**25,799** orders) have fewer total late deliveries, their customers experience late shipments just as frequently (**54.59%** and **54.80%**) as customers in larger markets.
* **Company-Wide Issue, Not Regional:** Because every market performs almost identically, shipping delays are driven by broader operational factors—such as shipping methods and scheduling—rather than geography alone.

