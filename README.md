#  DataCo Supply Chain & Customer RFM Analytics

An end-to-end data analysis project evaluating **commercial performance, shipping & delivery risk, product profitability, and customer RFM segmentation** using Python and Power BI.


##  Project Overview
This project analyzes historical order, shipping, product, and customer data from the **DataCo Supply Chain** dataset to answer key business questions:
- How are total sales, profit, and order volume trending over time?
- Which shipping modes, markets, and regions drive the highest **late delivery risk**?
- Which product categories and departments generate the most revenue and profit margin?
- How do high-value customer segments (**RFM**) behave, and are they experiencing late deliveries?


## Key Business Insights
- **High Late-Delivery Risk:** **54.82%** of all orders (36,048 out of 65,752) were delivered late, with actual shipping averaging **3.5 days** vs. **2.9 scheduled days**.
- **SLA Gaps by Shipping Mode:** Fast-tier shipping modes (`First Class`, `Second Class`) miss their promised windows most sharply compared to `Standard Class`, creating the biggest customer experience bottleneck.
- **Revenue Concentrated in Top Markets & Categories:** **Europe** ($10.9M) and **LATAM** ($10.3M) lead total sales, while **Fishing** ($6.9M), **Cleats** ($4.4M), and **Camping & Hiking** ($4.1M) are the top-selling product categories.
- **Healthy Overall Margin, Uneven Department Profit:** Overall profit margin is **10.78%** ($3.97M profit on $36.78M sales), driven heavily by **Fan Shop** and **Apparel** departments.
- **High-Value Customers Face Delivery Risk:** Across **20,652 RFM customers**, even **Loyal Customers** and **Potential Loyalists** experience a **~54%–56%** late delivery rate, putting high-value repeat revenue at risk.

##  Key Metrics
| Metric | Value |
| :--- | :--- |
| **Total Sales** | $36.78M |
| **Total Profit** | $3.97M |
| **Profit Margin** | 10.78% |
| **Total Orders** | 65,752 |
| **Total Items Sold** | 180.5K |
| **Late Delivery Rate** | 54.82% (36,048 late orders) |
| **Avg Actual vs. Scheduled Shipping** | 3.5 days vs. 2.9 days |
| **Total RFM Customers** | 20,652 |
| **Avg Recency / Frequency / Monetary** | 221.09 days / 3.18 orders / $1,601 |


## Tech Stack
- **Data Cleaning, EDA & RFM Analysis:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`)
- **Data Visualization & BI:** Power BI Desktop (DAX, Data Modeling, Custom JSON Theme)
- **Version Control & Portfolio:** Git & GitHub


## Data Model & Methodology
1. **Data Cleaning & EDA (Python):** Handled missing values, standardized column types, validated date fields, and explored distributions in `DataCoSupplyChain_cleaned.csv`.
2. **RFM Segmentation (Python):** Calculated **Recency, Frequency, and Monetary** metrics per unique customer (`Customer Id`) and grouped customers into actionable segments (`Loyal Customers`, `New / Promising`, `At Risk`, `Potential Loyalists`, `Hibernating / Lost`) exported as `DataCo_rfm_segment.csv`.
3. **Power BI Modeling:** Connected `DataCo_rfm_segment` (`1`) to `DataCoSupplyChain_cleaned` (`*`) on `Customer Id` (single-direction cross-filtering) and built a dedicated `_Measures` table using DAX.

## Dashboard Preview

### Page 1 : Executive Overview
![Executive Overview](https://github.com/Rakshiitha23/DataCo-SupplyChain-RFM-Analytics/blob/main/Power%20BI/Executive_Overview.png)

### Page 2 : Shipping & Delivery
![Shipping Delivery](https://github.com/Rakshiitha23/DataCo-SupplyChain-RFM-Analytics/blob/main/Power%20BI/Shipping_Delivery.png)

### Page 3 : Product Performance
![Product_Performance](https://github.com/Rakshiitha23/DataCo-SupplyChain-RFM-Analytics/blob/main/Power%20BI/Product_Performance.png)

### Page 4 : Customer RFM & Geo
![Customer_rfm_Geo](https://github.com/Rakshiitha23/DataCo-SupplyChain-RFM-Analytics/blob/main/Power%20BI/Customer_rfm_Geo.png)

## Recommendations
- **Re-evaluate Shipping SLAs:** Adjust promised delivery windows or carrier routing for `First Class` and `Second Class` orders to close the gap between actual and scheduled days.
- **Prioritize High-Value RFM Segments:** Flag orders from **Loyal Customers** and **At Risk** segments for priority fulfillment to reduce churn and protect repeat sales.
- **Focus Growth on Top-Margin Lines:** Expand inventory and marketing in **Fan Shop** and **Apparel**, while reviewing discounting (**10.17%** average) on lower-margin categories.
