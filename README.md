# Retail-_Sales-_and-_Profitability_Analysis-
Developed a Power BI project that explores sales performance, profitability, customer segments, product categories, and regional trends. Using data analysis and dynamic visualizations, the project identifies key business insights, highlights high-performing areas, and uncovers opportunities to improve sales performance and profitability.
![Retail Sales Dashboard](Dashboard.png)
#### Retail Sales & Profitability Analysis (Excel & Power BI)

 

#### Executive Summary

High revenue does not always translate into healthy profit margins. In this end-to-end analysis of **9,994 retail transaction records** (spanning **5,009 distinct orders** from January 2014 to December 2017), I evaluated regional performance, product profitability, customer segments, and discounting patterns to uncover profit leaks and growth opportunities. 

* **Total Sales:** $2.30M
* **Total Profit:** $286,397
* **Overall Profit Margin:** 12.47% (sales-weighted)
* **Tools Used:** Microsoft Excel (Data Cleaning & QA), Power BI (Data Modeling, DAX, Interactive Dashboarding)

#### Business Problem

Management needed visibility beyond top-line revenue to understand which product categories, regions, and customer segments actually drive bottom-line profit—and where aggressive discounting or operational costs were eroding margins. 

#### Data Preparation & Quality Assurance

Before building the dashboard, the raw dataset (superstore cleaned.xlsx) underwent structured validation in Excel and Power BI: 

* **Schema & Type Standardization:** Formatted Order Date and Ship Date as date fields; enforced numeric currency/decimal precision across Sales, Profit, Discount, and Profit Margin; validated Quantity as whole numbers.
* **Granularity & Deduplication:** Audited 9,994 transaction lines across 20 fields, isolating Order ID as a transaction-level identifier (DISTINCTCOUNT) to accurately track 5,009 unique orders across 793 customers and 1,862 products.
* **Margin & Outlier Validation:** Verified row-level Profit Margin formulas (Profit / Sales) and flagged negative-profit and high-discount records for commercial investigation rather than treating them as data errors.

#### Key Analytical Insights

#### 1. Discounting Above 20% Erodes Profitability

* Transactions discounted **above 20%** consistently generated negative aggregate profit across the dataset: 

  * **20%–30% discount band:** -$10,369 net loss
  * **30%–50% discount band:** -$48,448 net loss
  * **50%+ discount band:** -$76,559 net loss

#### 2. Furniture Drives Volume, Not Profit

* **Technology** is the primary profit engine, generating **$836,154** in sales and **$145,455** in profit (~17.4% margin), followed by **Office Supplies** at **$122,491** in profit.
* **Furniture** generated **$742,000** in sales but contributed only **$18,451** in profit (~2.5% margin).
* At the sub-category level, **Tables** lost **-$17,725** (despite $206,966 in sales) and **Bookcases** lost **-$3,473**, severely dragging down category performance.

#### 3. Regional & Segment Disparities

* **West** ($725.5K sales | $108.4K profit) and **East** ($678.8K sales | $91.5K profit) lead overall performance.
* **Central** generated **$501.2K** in sales—over $109K more than the **South** ($391.7K)—yet delivered lower profit (**$39.7K** vs. **$46.7K**), signaling regional margin compression.
* **Consumer** accounts for the largest share of revenue (**$1.16M** sales | **$134.1K** profit), followed by **Corporate** (**$706.1K** sales | **$92.0K** profit) and **Home Office** (**$429.7K** sales | **$60.3K** profit).

#### 4. Multi-Year Growth & Q4 Seasonality

* Annual revenue grew **51.4%** from **$484,248** in 2014 to **$733,215** in 2017, while annual profit nearly doubled from **$49,544** to **$93,439** (+88.6%).
* **September, November, and December** consistently represent peak seasonal demand across the four-year period.

#### Actionable Recommendations

1. **Enforce Discount Guardrails:** Cap standard sales-rep discounting at **20%** and require management sign-off for deeper promotions, particularly on low-margin items.
2. **Restructure Tables & Bookcases:** Audit supplier costs, shipping/fulfillment expenses, and promotional pricing on Tables and Bookcases to eliminate the combined **-$21,198** profit drag.
3. **Audit Central Region Margins:** Review product mix and state-level discount rates in the Central region to bring its profitability in line with the West and East regions.
4. **Capitalize on Technology & Q4 Peaks:** Bundle high-margin Technology products ahead of the September–December demand surge and align inventory and marketing spend around Q4 seasonality.

#### Repository Files

* Dashboard.png — High-resolution preview of the interactive Power BI report.
* superstore cleaned.xlsx — Cleaned dataset used for analysis.
* Retail_Sales_Profitability_Project_Documentation.docx — Full project documentation and technical notes.
