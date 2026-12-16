# Supply Chain and Late Delivery Analysis



> **A Structured Supply & Late Delivery Analysis Using Excel,and PowerBI | Prepared by Victoria Onyenso**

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

An E-commerce business rely on timely order fulfillment to retain customers and protect profit margins. This report presents a structured supply and late delivery analysis of 180,000 orders across 53 columns from the DataCo Smart Supply Chain dataset. It evaluates which shipping modes, markets, regions, and product categories drive delivery delays and profit losses. It also provides insights on where fulfillment operations can improve to reduce customer churn.

## Background & Purpose of the Study

To analyze the supply chain dataset provided in order to identify where, how, and on what products deliveries run late as well as the financial cost of those delays and to generate evidence-based insights for logistics optimization and customer retention.

The project was carried out as a multi-tool data analytics project using:

* **Microsoft Excel** — data importing (1252: Western European encoding), duplicate/anomaly checks, and text standardization

* **Power BI** — interactive dashboarding, visual KPI tracking, and slicers


## 2.  Executive Summary

### Project Overview
This analysis examines **180,519 customer orders** totaling **36.78M in sales** across global markets to uncover why shipping delays happen, which parts of the business are affected most, and how to fix them.

### The Core Problem
Late deliveries are not an occasional holiday spike or regional troubles, they are everyday operational issue across the entire business. **Over half of all orders arrive late** in every market, every month of the year, and across every customer group. 


* **Over Half of Sales Are at Risk:** **20.13M** in sales comes from orders that arrived late, and another **1.57M** was lost completely because orders were canceled.
* **Fast Shipping Options Are Failing Customers:** Customers who pay extra for fast shipping are the ones being let down the most:
  * **Second Class** is promised in **2 days**, but actually takes nearly **4 days (3.99 days)**.
  * **First Class** is promised in **1 day**, but actually takes **2 days**.
  * **Same Day** is promised the same day, but often arrives the next day (**0.48 days** late on average).
  * **Standard Class** handles the most orders (**107,752**), and is the **only one** that arrives on time (**4 days** promised, **4.00 days** actual).
    
* **The Delay Happens Before the Truck Leaves:** Ordering **1 item** has the exact same average delay (**0.56 days**) as ordering **5 items** (**0.57 days**). This proves that warehouse workers are not slow at packing big boxes. Instead, packages are sitting in the warehouse waiting for pickup, or the website is promising delivery dates that are too fast to keep.
  
* **Most Delays Happen in Just Five Places:** **LATAM** and **Europe** have the most late orders—especially **Central America**, **France**, and **Germany**—along with **Turkey** and **Nigeria**.









### Recommended Path Forward


1. **Give Honest Delivery Dates & Earlier Daily Deadlines:** Change the **Second Class** delivery promise on the website from **2 days** to **4 days** so customers know what to expect. Also, set an earlier daily deadline for when orders must be placed so warehouse workers have enough time to pack fast shipping orders before the delivery truck leaves for the day.

2. **Focus on the Top Key Areas First:**Focus on fixing warehouse and delivery delays in **Central America, France, Germany, Turkey, and Nigeria** first, and create a fast delivery line for **1-item orders** from everyday shoppers (which make up more than half of all orders).
3. **Prioritize carrier and warehouse reviews in **Central America, France, Germany, Turkey, and Nigeria**, and create a fast-track packing lane for **1-item Consumer orders** (which represent over half of all volume).

4. **Copy What Works on Early Orders:** Look at the **8.52M** in orders that arrived *early* to see which warehouses and delivery drivers are doing well, and implement them on slower routes.
5. **Stop Customers From Canceling:** Send automatic messages to customers when their order is running behind, and offer a small discount or shipping credit so they do not cancel their purchase 










#

## 3. Data Description

### Dataset Overview
The dataset (`DataCoSupplyChainDataset.csv`) has about **180,000 order ** and **53 columns**. It covers order and shipping dates, expected vs. actual shipping days, delivery status, shipping modes, markets, regions, product categories, sales, discounts, and profits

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
Deleted columns that  were empty, or added no value to the analysis:
* `Customer Email` (not needed for analysis )
* `Customer Password` (not needed for analysis )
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

## 4.  Methodology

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




## 5.  Analysis & Findings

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
* **Top Two Markets Have Most Of The Delays:** **LATAM** (28,044 late deliveries) and **Europe** (27,743 late deliveries) have the highest numbers of late deliveries.

  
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
  
* **Volume vs. Delay Rate:** Just like at the market level, smaller regions show lower late delivery counts mainly because they have fewer total orders, not necessarily because shipping is faster. 





### Total Orders and Average Delay by Shipping Mode
Analyzing order volume and average delay days across shipping mode reveals how each delivery option performs against its scheduled timeline:

| Shipping Mode | Total Orders | Average Delay (Days) |
| :--- | :---: | :---: |
| **Standard Class** | 107,752 | 0.00 |
| **Second Class** | 35,216 | 1.99 |
| **First Class** | 27,814 | 1.00 |
| **Same Day** | 9,737 | 0.48 |
| **Grand Total** | **180,519** | **0.57** |





#### Key Findings 
*Second Class Has the Worst Delay:It has the longest average delay at **1.99 days (nearly 2 full days)** across **35,216** orders making it the slowest shipping option.
  
* **First Class Runs 1 Day Behind Schedule:** **First Class** orders (**27,814** orders) arrive an average of **1.00 day** late. Because customers pay more for faster shipping, a consistent 1 day delay creates a high risk of customer frustration.
Standard Class Has Average Zero Delay: handles the bulk of all orders (**107,752** orders), and its average delay is **0.00 days**.
  
* **Same Day Has Small Delays on Average:** **Same Day** is the least used option (**9,737** orders) and averages **0.48 days** (about 11.5 hours) of delay, bringing the overall average delay across all **180,519** orders to **0.57 days** (about 13.7 hours).





### Late Deliveries vs. Number Of Orders by Market
Comparing total late deliveries against the total number of orders in each market shows how order volume relates to shipping delays across global regions:

| Market | Total Late Delivery | Number of Orders |
| :--- | :---: | :---: |
| **LATAM** | 28,044 | 51,594 |
| **Europe** | 27,743 | 50,252 |
| **Pacific Asia** | 22,712 | 41,260 |
| **USCA** | 14,138 | 25,799 |
| **Africa** | 6,340 | 11,614 |
| **Grand Total** | **98,977** | **180,519** |



#### Key Findings 
* **Late Deliveries Move Directly with Order Volume:** Markets with higher order counts automatically  have higher late deliveries, **LATAM** leads in both total orders (**51,594**) and late deliveries (**28,044**), while **Africa** has the lowest numbers in both categories (**11,614** total orders and **6,340** late deliveries).

* Because late deliveries rise proportionally with order volume across all five markets, simply growing order volume in smaller markets like **Africa** or **USCA** will generate just as many delays unless the underlying shipping problems are fixed.













### Order Volume vs. Late Deliveries by Top 4 Region and their Countries 
Breaking down **Western Europe**, **West of USA**, **West Asia**, and **West Africa** into individual countries reveals which specific nations drive late deliveries within each region:

| Order Region / Country | Number of Orders | Total Late Delivery |
| :--- | :---: | :---: |
| **Western Europe** | **27,109** | **15,140** |
| Francia | 13,222 | 7,341 |
| Alemania | 9,564 | 5,383 |
| Países Bajos | 1,932 | 1,053 |
| Austria | 1,387 | 806 |
| Bélgica | 664 | 371 |
| Suiza | 330 | 176 |
| Luxemburgo | 10 | 10 |
| **West of USA** | **7,993** | **4,313** |
| Estados Unidos | 7,993 | 4,313 |
| **West Asia** | **6,009** | **3,322** |
| Turquía | 3,395 | 1,894 |
| Irak | 976 | 488 |
| Arabia Saudí | 860 | 496 |
| Israel | 265 | 156 |
| Jordania | 108 | 56 |
| Georgia | 93 | 64 |
| Yemen | 71 | 42 |
| Azerbaiyán | 68 | 39 |
| Siria | 63 | 34 |
| Qatar | 42 | 22 |
| Emiratos Árabes Unidos | 29 | 20 |
| Líbano | 20 | 6 |
| Omán | 8 | 0 |
| Armenia | 5 | 5 |
| Baréin | 4 | 0 |
| Kuwait | 2 | 0 |
| **West Africa** | **3,696** | **1,953** |
| Nigeria | 2,309 | 1,225 |
| Ghana | 264 | 160 |
| Senegal | 263 | 116 |
| Costa de Marfil | 257 | 156 |
| Togo | 122 | 45 |
| Níger | 108 | 69 |
| Mali | 103 | 60 |
| Benín | 85 | 39 |
| Guinea | 45 | 19 |
| Sierra Leona | 39 | 19 |
| Liberia | 34 | 14 |
| Guinea-Bissau | 28 | 15 |
| Mauritania | 21 | 8 |
| Burkina Faso | 11 | 1 |
| República de Gambia | 5 | 5 |
| Sáhara Occidental | 2 | 2 |
| **Grand Total** | **44,807** | **24,728** |

#### Key Findings 
* **Western Europe Dominates This Group:** **Western Europe** accounts for more than half of all orders (**27,109** out of **44,807**) and late deliveries (**15,140** out of **24,728**) across these four regions, driven largely by **Francia** (**13,222** orders; **7,341** late) and **Alemania** (**9,564** orders; **5,383** late).
  
* In **West Asia**, **Turquía** generates over half of the region's orders (**3,395** out of **6,009**) and late deliveries (**1,894** out of **3,322**). Similarly, **Nigeria** accounts for more than 60% of **West Africa's** total orders (**2,309** out of **3,696**) and late deliveries (**1,225** out of **1,953**).
* **More Than Half of Orders Run Late Across Every Region:** Comparing the two columns side by side shows that orders arrive late in every region, **Western Europe** (**15,140** late out of **27,109**), **West of USA** (**4,313** late out of **7,993**), **West Asia** (**3,322** late out of **6,009**), and **West Africa** (**1,953** late out of **3,696**).

* A few low volume countries experienced a 100% late delivery count such as **Luxemburgo** (**10** of **10**), **Armenia** (**5** of **5**), **República de Gambia** (**5** of **5**), and **Sáhara Occidental** (**2** of **2**)
while **Omán** (**8** orders), **Baréin** (**4** orders), and **Kuwait** (**2** orders) recorded **0** late deliveries.





### Monthly Order Volume vs. Late Deliveries
Examining order volume alongside late deliveries across each month of the year reveals seasonal ordering trends and how consistently delays occur throughout the calendar:

| Month | Number of Orders | Total of Late Delivery |
| :--- | :---: | :---: |
| **Jan** | 17,138 | 9,385 |
| **Mar** | 15,747 | 8,634 |
| **May** | 15,743 | 8,707 |
| **Jul** | 15,681 | 8,444 |
| **Aug** | 15,583 | 8,650 |
| **Sep** | 15,223 | 8,427 |
| **Jun** | 15,031 | 8,135 |
| **Apr** | 15,008 | 8,347 |
| **Feb** | 14,443 | 7,892 |
| **Dec** | 13,760 | 7,530 |
| **Oct** | 13,696 | 7,529 |
| **Nov** | 13,466 | 7,297 |
| **Grand Total** | **180,519** | **98,977** |

#### Key Findings 
* **January Leads in Both Orders and Delays:** **January** records the highest activity of the year with **17,138** total orders and **9,385** late deliveries, followed by **March** (**15,747** orders; **8,634** late deliveries) and **May** (**15,743** orders; **8,707** late deliveries).
  
* **Late deliveries Slowdown in Q4:** Order volume drops noticeably in the fourth quarter, with **November** recording the lowest figures across both categories (**13,466** orders; **7,297** late deliveries), just behind **October** (**13,696** orders; **7,529** late) and **December** (**13,760** orders; **7,530** late).
  
* **More Than Half of Orders Are Late Every Single Month:** Comparing the two columns side by side shows that over 50% of orders arrive late in every month of the year ranging from **7,297** late deliveries out of **13,466** orders in **November** to **9,385** late deliveries out of **17,138** orders in **January**.






### Top 10 Products: Order Volume vs. Late Deliveries
Comparing total order counts against late deliveries across these featured products highlights which items drive the highest volume of shipping delays:

| Product Name | Number of Orders | Total Late Delivery |
| :--- | :---: | :---: |
| **Perfect Fitness Perfect Rip Deck** | 24,515 | 13,473 |
| **Nike Men's CJ Elite 2 TD Football Cleat** | 22,246 | 12,121 |
| **Nike Men's Dri-FIT Victory Golf Polo** | 21,035 | 11,476 |
| **O'Brien Men's Neoprene Life Vest** | 19,298 | 10,565 |
| **Field & Stream Sportsman 16 Gun Fire Safe** | 17,325 | 9,516 |
| **Pelican Sunstream 100 Kayak** | 15,500 | 8,492 |
| **Diamondback Women's Serene Classic Comfort Bi** | 13,729 | 7,487 |
| **Nike Men's Free 5.0+ Running Shoe** | 12,169 | 6,629 |
| **Under Armour Girls' Toddler Spine Surge Runni** | 10,617 | 5,865 |
| **Fighting video games** | 838 | 455 |
| **Grand Total** | **157,272** | **86,079** |

#### Key Findings 
* **Top Three Products have high Delay:** **Perfect Fitness Perfect Rip Deck** (**24,515** orders; **13,473** late deliveries), **Nike Men's CJ Elite 2 TD Football Cleat** (**22,246** orders; **12,121** late deliveries), and **Nike Men's Dri-FIT Victory Golf Polo** (**21,035** orders; **11,476** late deliveries) lead both order volume and late delivery counts in this list.
* **Over Half of Orders Arrive Late for Every Product:** Across all **157,272** orders in this selection, **86,079** were delivered late and every single product has more late deliveries than half of its total orders, from **Perfect Fitness Perfect Rip Deck** (**13,473** of **24,515**) down to **Fighting video games** (**455** of **838**).
  
* **Oversized & Specialty Gear Included:** Bulky or specialized items such as **Field & Stream Sportsman 16 Gun Fire Safe** (**17,325** orders; **9,516** late), **Pelican Sunstream 100 Kayak** (**15,500** orders; **8,492** late), and **Diamondback Women's Serene Classic Comfort Bi** (**13,729** orders; **7,487** late) account for substantial delay volumes alongside everyday apparel and footwear.
  
* The top nine items each exceed **10,000** orders and **5,800** late deliveries, whereas **Fighting video games** sits far lower at **838** total orders and **455** late deliveries yet still experiences late shipments on more than half of its orders.



### Order Volume vs. Late Deliveries by Customer Segment
Comparing total orders against late deliveries across customer segments shows how order volume and shipping delays are distributed across buyer types:

| Customer Segment | Number of Orders | Total Late Delivery |
| :--- | :---: | :---: |
| **Consumer** | 93,504 | 51,248 |
| **Corporate** | 54,789 | 29,982 |
| **Home Office** | 32,226 | 17,747 |
| **Grand Total** | **180,519** | **98,977** |

#### Key Findings 
* **Consumer experiences the highest Delays:** The **Consumer** segment accounts for the largest share of activity with **93,504** orders and **51,248** late deliveries.
  
* **Corporate and Home Office Follow Behind:** **Corporate** ranks second with **54,789** orders and **29,982** late deliveries, while **Home Office** is the smallest  at **32,226** orders and **17,747** late deliveries.
  
* **Over Half of Orders Are Late in Every Segment:** Comparing the two columns side by side shows that more than 50% of orders arrive late across every customer type—**Consumer** (**51,248** out of **93,504**), **Corporate** (**29,982** out of **54,789**), and **Home Office** (**17,747** out of **32,226**).
  
* Because late deliveries scale directly with order volume across all three segments, **Consumer** customers experience the highest total number of delayed shipments, while **Corporate** and **Home Office** buyers face the same recurring delay pattern on a smaller order base.



### Total Sales and Profit Ratio by Delivery Status
Evaluating total revenue alongside the average order item profit ratio across delivery outcomes shows how fulfillment performance connects to sales volume and profitability:

| Delivery Status | Total Sales | Average of Order Item Profit Ratio |
| :--- | :---: | :---: |
| **Late delivery** | 20,126,395.27 | 11.97% |
| **Advance shipping** | 8,518,007.89 | 12.15% |
| **Shipping on time** | 6,570,026.50 | 12.34% |
| **Shipping canceled** | 1,570,305.36 | 11.72% |
| **Grand Total** | **$36,784,735.01** | **12.06%** |




#### Key Findings 
* **Most Sales Come From Late Orders:** **Late delivery** brings in **20,126,395.27** out of **36,784,735.01** in total sales, meaning over half of all company sales experience delivery delays.
* **Early Deliveries Bring More Sales Than On-Time Ones:** **Advance shipping** generates **8,518,007.89** in sales, which is higher than the **6,570,026.50** generated by **Shipping on time**.
* **Canceled Orders Hold Back Sales:** **Shipping canceled** accounts for **$1,570,305.36** in sales, showing a sizable amount of orders that did not go through, along with the lowest average profit margin (**11.72%**).
* **Profit Margins Stay Almost the Same:** The average profit margin stays steady across all delivery types—ranging from **11.72%** to **12.34%** (with an overall average of **12.06%**). **Shipping on time** has the highest average profit margin (**12.34%**), while **Late delivery** is slightly lower at **11.97%**.



### Scheduled vs. Actual Shipping Days by Shipping Mode
Comparing scheduled shipping days against actual delivery time across each shipping mode shows where delivery promises fall short:

| Shipping Mode | Average Days for Shipment (Scheduled) | Average Days for Shipping (Real) |
| :--- | :---: | :---: |
| **First Class** | 1 | 2 |
| **Same Day** | 0 | 0.48 |
| **Second Class** | 2 | 3.99 |
| **Standard Class** | 4 | 4.00 |
| **Grand Total** | **2.93** | **3.50** |




#### Key Insights
* **Second Class Takes Almost Twice as Long as Promised:** **Second Class** orders are scheduled to arrive in **2 days**, but they actually take nearly **4 days** (**3.99 days**) on average.
* **First Class Always Runs One Day Late:** **First Class** orders are promised in **1 day**, yet they take **2 days** on average, meaning customers paying extra for faster shipping still get delayed orders.
* **Same Day Orders Often Slip Behind:** **Same Day** orders are scheduled for **0 days** (same-day delivery), but take **0.48 days** on average, showing that many orders miss the same day window.
* **Only Standard Class Delivers on Schedule:** **Standard Class** is scheduled for **4 days** and takes **4.00 days** on average, making it the only shipping option that actually meets its promised timeline.
* **Shipping Takes Longer Than Planned Overall:** Across the entire business, orders are scheduled to take **2.93 days** on average, but actually take **3.50 days** to arrive.


### Order Item Quantity vs. Late Deliveries and Average Delay Days
Examining order volume and average delay days across different order item quantities shows whether larger orders experience longer shipping delays:

| Order Item Quantity | Number of Late Delivery | Average Delay Days |
| :--- | :---: | :---: |
| **1** | 99,134.00 | 0.56 |
| **2** | 20,315.00 | 0.56 |
| **3** | 20,350.00 | 0.57 |
| **4** | 20,335.00 | 0.57 |
| **5** | 20,385.00 | 0.57 |
| **Grand Total** | **180,519** | **0.57** |


#### Key Findings
* **Single Item Orders Account for Over Half of Late Deliveries:** Orders with just **1 item** account for **99,134** out of **180,519** total late deliveries, more than half of all delayed shipments.
* **Larger Orders Share the Remaining Delays Evenly:** Orders with **2, 3, 4, or 5 items** each record almost the exact same number of late deliveries, sitting between **20,315 and 20,385**.
* **Buying More Items Does Not Cause Longer Delays:** The average delay stays almost identical between **0.56 and 0.57 days**, whether an order has **1 item** or **5 items**. This shows that order size is not what makes shipments take longer.



### 6. Key Insights 


### Strategic Client Insights & Business Impact

#### 1. Shipping Promises Do Not Match Reality
* **Second Class** is promised in **2 days**, **First Class** in **1 day**, and **Standard Class** in **4 days** but in reality, **Second Class takes 3.99 days**, almost the exact same time as **Standard Class (4.00 days)**.

Customers paying extra for Second Class are getting Standard Class delivery speeds. Because the delays follow an exact pattern (First Class is always **1 day** late; Second Class is almost always **2 days** late. Either the checkout system promises unrealistic delivery dates, or orders sit in the warehouse for **1 to 2 days** before shipping out.

#### 2. Paid Express Shipping Options Are Letting Customers Down
* **Standard Class** (the cheapest option) is the only shipping method that arrives on time (**4.00 days** actual vs. **4 days** scheduled). All three faster, paid tiers (**Same Day**, **First Class**, and **Second Class**) regularly miss their deadlines.

Customers who pay extra for faster shipping are the ones being disappointed the most. Even though profit margins look steady at around **12%**, constantly missing paid delivery deadlines damages customer trust, increases support complaints, and risks lost repeat buyers.

#### 3. Over 21.6M in Sales Is at Risk
* More than **54.7% of total sales (20.13M)** comes from orders that arrived late, and another **$1.57M** was lost completely due to canceled orders (which also have the lowest average profit margin at **11.72%**).

More than half of the company's revenue is tied to delayed orders. Fixing late deliveries to protect that **$20.13M** and recovering even part of the **$1.57M** in canceled sales is the fastest way to protect and grow revenue.

#### 4. Most Delays Come From Key Places
* Delays are heavily concentrated in major places:
  * **Top Markets & Regions:** **LATAM** (**28,044** late) and **Europe** (**27,743** late)—especially **Central America** and **Western Europe** account for most of the late deliveries.
  * **Key Countries:** **France** and **Germany** make up most of Western Europe's orders; **Turkey** accounts for over half of West Asia's orders; and **Nigeria** generates over **60%** of West Africa's orders.
  * **Main Buyers & Order Type:** Individual **Consumer** buyers (over **50%** of orders) and **1-item orders** (over **54%** of volume) make up the bulk of daily shipments.
  

#### 5. Delays occurs Year round not Because of Busy Seasons or Big Orders
* **Not Caused by Holidays:** More than **50%** of orders arrive late in every single month even in **November** (the slowest month with **13,466** orders). Simply increasing sales in smaller markets like **Africa** or **USCA** will create just as many delays unless the shipping process improves first.
* **Not Caused by Order Size:** Ordering **1 item** has the exact same average delay (**0.56 days**) as ordering **5 items** (**0.57 days**), and simple clothing items run late just as often as heavy gear like **fire safes** and **kayaks**.


#### 6. Early Deliveries Show Faster Shipping Is Already Possible
* **8.52M** in sales arrived *early* (**Advance shipping**), which is higher than the **6.57M** that arrived strictly on time (**Shipping on time**).


### 7. Recommendations



To protect the **20.13M** in sales currently affected by late deliveries and win back revenue from **1.57M** in canceled orders, the business should take five focused stepsstarting with quick fixes that cost nothing to put in place.



#### 1. Give Honest Delivery Dates & Speed Up Warehouse Handoffs 
* **Fix Delivery Promises at Checkout:** Change **Second Class** delivery estimates from **2 days** to **4 days** (or fix the warehouse delay) so customers are not promised arrival dates the company cannot meet.
Update daily cutoff times for **First Class** (**1 day** promised vs. **2 days** actual) and **Same Day** (**0 days** promised vs. **0.48 days** actual) so orders placed late in the day get realistic arrival dates.

* **Stop Orders From Sitting in the Warehouse:** Because **First Class** always runs **1 day** late and **Second Class** runs nearly **2 days** late no matter how many items are ordered, check how long packages sit between order placement and carrier pickup. Setting earlier daily order cutoffs or adding an evening driver pickup will remove this delay.


#### 2. Fix the Top 5 Busiest Markets And Regions First 
* **Focus on the Highest-Volume Areas:** Instead of trying to fix every country at once, review delivery partners and warehouse speed first in **Central America** (within **LATAM**) and **Western Europe** (**France** and **Germany**), along with **Turkey** (West Asia) and **Nigeria** (West Africa).
* **Set Up a Fast delivery Line for Single Item Orders:** Since everyday **Consumer** shoppers (over **50%** of orders) and **1 item orders** (over **54%** of volume) make up most of the shipments, create a fast delivery lane just for single item orders in these Regions/ Markets


#### 3. Copy What Already Works on Early Deliveries 
* Look closely at the **8.52M** in orders that arrived *early* (**Advance shipping**) to see which warehouses, delivery companies, and pickup times consistently beat their deadlines.
* **Use Those Same pattern on Slow Routes:** Copy those exact delivery partners and pickup schedules onto slower routes in **LATAM** and **Europe**.


#### 4. Stop Delayed Orders From Turning Into Cancellations

* **Send Automatic Delay Updates:** Automatically message customers if their order falls behind at the warehouse, and offer a small shipping credit or discount to keep them from canceling.


#### 5. Fix Shipping Delays Before Pushing for Growth in Smaller Markets 
* Because late deliveries grow at the exact same rate as order volume in every month and region, pushing for fast sales growth in smaller markets like **Africa** (**6,340** late) or **USCA** (**14,138** late) will only create more late orders and unhappy buyers.


### 8. Limitations

* **No Breakdown Between Warehouse Time and Carrier Transit Time:** The dataset tracks the total days between order placement and delivery, but does not separate how long an order sat in the warehouse from how long it spent on the delivery truck. This makes it harder to tell whether delays happen before pickup or while in transit.

* **No Customer Satisfaction or Return Data:** The analysis shows how many orders arrived late and how much revenue was tied to them, but does not include customer review scores, refund rates, or repeat purchase behavior to measure the exact cost of unhappy customers.
* **Missing Carrier and Warehouse Identifiers:** Individual shipping carriers and specific warehouse locations are not named in the dataset, so performance comparisons can only be made by shipping mode, market, region, and country rather than by specific facility or delivery partner.
* **Small Sample Sizes in Some Countries:** A few countries had very few orders (for example, **10** orders in Luxembourg or **2** in Kuwait), so their 100% or 0% latedelivery rates reflect low order volume rather than true shipping performance.


### 9. Conclusion

Shipping delays across this supply chain are a consistent, everyday operational problem rather than an occasional seasonal spike. More than half of all orders arrive late across every market, customer segment, and month of the year putting **20.13M** in sales at risk alongside **1.57M** lost to canceled orders.

The data points to a clear path forward: **Standard Class** is the only shipping option meeting its schedule, while paid express tiers (**First Class**, **Second Class**, and **Same Day**) routinely miss their promised deadlines by 1 to 2 days regardless of order size. By updating unrealistic checkout delivery dates, speeding up warehouse dispatch  in the top five high-volume Areas(**Central America, France, Germany, Turkey, and Nigeria**), and copying the workflows behind the **8.52M** in early-arriving orders, the business can quickly cut late deliveries, protect customer trust, and safeguard its core revenue before scaling into new markets.




### 10. Appendix: Data Dictionary

The table below defines the key fields, categories used throughout this supply chain analysis:

| Field / Metric Name | Data Type | Description |
| :--- | :--- | :--- |
| **Order ID** | Integer | Unique identifier assigned to each customer order. |
| **Order Date** | Date / Timestamp | Exact date and time when the customer placed the order. |
| **Shipping Date** | Date / Timestamp | Exact date and time when the order was shipped out from the facility. |
| **Order Item Quantity** | Integer | Number of units of a product included in a single order line item (ranging from 1 to 5 in this dataset). |
| **Sales** | Currency ($) | Total gross revenue generated from the order item before discounts or profit deductions. |
| **Order Profit Per Order** | Currency ($) | Net profit earned on the order after accounting for product and fulfillment costs. |
| **Profit Margin (%)** | Percentage (%) | Calculated ratio of net profit to total sales (`Order Profit / Sales`), averaging **12.06%** overall. |
| **Shipping Mode** | Categorical | Delivery tier selected at checkout: **Standard Class** (4 days), **Second Class** (2 days), **First Class** (1 day), or **Same Day** (0 days). |
| **Days for Shipment (Scheduled)** | Integer | Promised number of transit days based on the customer's chosen shipping mode. |
| **Days for Shipping (Real)** | Integer | Actual number of days taken from order placement to customer delivery. |
| **Delivery Status** | Categorical | Final fulfillment outcome of the order: **Late delivery**, **Advance shipping** (arrived early), **Shipping on time**, or **Shipping canceled**. |
| **Late Delivery Risk** | Binary (0 / 1) | Flag indicating whether the order arrived past its scheduled delivery window (`1` = Late delivery, `0` = On time or early). |
| **Delay Days** | Decimal / Integer | Difference between actual shipping days and scheduled shipment days (`Days for Shipping (Real) - Days for Shipment (Scheduled)`). |
| **Customer Segment** | Categorical | Classification of the buyer: **Consumer** (individual shoppers), **Corporate** (business buyers), or **Home Office**. |
| **Product Name** | Text | Specific name of the item ordered (e.g., *Perfect Fitness Perfect Rip Deck*, *Nike Men's CJ Elite 2 TD Football Cleat*). |
| **Market** | Categorical | Broad global sales territory: **LATAM**, **Europe**, **Pacific Asia**, **USCA**, or **Africa**. |
| **Order Region** | Categorical | Sub-regional geographic grouping within a market (e.g., **Central America**, **Western Europe**, **West Asia**, **West Africa**). |
| **Order Country** | Text | Destination country where the order was delivered (e.g., **France**, **Germany**, **Turkey**, **Nigeria**). |

