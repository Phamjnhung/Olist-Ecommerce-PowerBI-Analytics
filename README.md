# 📊 Olist E-Commerce Performance & Logistics Analytics

This project transforms over **100,000 rows** of raw e-commerce data from the Olist Brazilian Marketplace into an interactive business intelligence tool. It is an end-to-end Power BI project designed to turn complex transactional and operational data into actionable business insights, enabling data-driven decision-making for marketplace management.

---

## 🎯 Business Goals & Objectives
The primary objective of this project was to provide the executive team with a centralized, self-service BI tool to answer critical business questions:

* **Comprehensive Revenue vs Shipping Cost Analysis**: Compare Sales Revenue against Shipping Costs across four key dimensions: **City, State, Seller, and Product Category**.
* **Logistics & Delivery Optimization**: Measure the average time from order purchase to customer receipt (**12.50 days**).
* **Geographic Insights**: Identify regions where shipping costs are disproportionately high compared to revenue.
* **Seller & Category Performance**: Evaluate the efficiency of **3,095 sellers** and determine which product categories incur the highest freight burden.

---

## 📈 Dashboard Preview
<img width="1117" height="624" alt="image" src="https://github.com/user-attachments/assets/57587947-ff68-4205-93e8-66f15ad5cd2b" />

---

## ⚙️ Technical Stack Summary
* **Business Intelligence**: Power BI Desktop.
* **Data Modeling**: Snowflake Schema elements, Relationship management (1:N), Data cleaning.
* **Advanced DAX**: `AVERAGEX`, `DATEDIFF`, `CALCULATE`, `FILTER`, `ISBLANK`.
* **Visualization**: Multi-axis reporting, Conditional Formatting, Slicers, Cross-filtering.

---

## 🛠️ Step-by-Step Implementation

### Step 1: Data Transformation (Power Query) & Date Table
Before building the visuals, I used **Power Query Editor** to perform ETL processes:
* **Data Cleaning**: Handled missing values in timestamps and standardized product category names.
* **Schema Optimization**: Removed redundant columns and optimized data types for improved performance.
* **Dynamic Date Table**: Generated a specialized `dim_date` table to support time-series analysis.

### Step 2: Professional Measure Management
To ensure a scalable and organized architecture, I implemented a dedicated workspace:
* **Centralized Measure Table**: Created a separate `measure_table` to store all DAX formulas.
<img width="434" height="362" alt="image" src="https://github.com/user-attachments/assets/f8d782cc-6281-4bec-b482-a5ebb5d5579f" />


* **Organization Benefit**: This practice keeps the model clean and makes the report easier to audit for stakeholders.

### Step 3: Advanced Data Modeling (Snowflake Schema Elements)
I built a robust relational model to ensure data integrity and enable complex cross-filtering across the marketplace ecosystem:

* **Fact Table Hub**: The `fact_order_items` table serves as the central hub.
* **Multi-level (Snowflake) Relationships**: To provide a granular view, I implemented tiered relationships:
    * **Product Hierarchy**: `dim_products` connects further to `dim_product_category_name_translation` to provide accurate English category labels for global reporting.
    * **Geographic Mapping**: Both `dim_customers` and `dim_sellers` are integrated with `dim_geolocation` via zip code prefixes, allowing for precise logistics and distance-based analysis.
* **Extended Dimensionality**: The model includes specialized tables to capture every aspect of the order lifecycle:
    * **Order Details**: `dim_orders` provides essential status and timestamp data, linked directly to the fact table.
    * **Customer Experience**: Integration of `dim_order_reviews` and `dim_order_payments` via `order_id` to analyze customer satisfaction and payment methods.
* **Relationship Integrity**: Established strict **1:N (One-to-Many)** relationships using unique keys to ensure that filters applied to any dimension (e.g., Seller State or Product Category) accurately update all KPIs without data duplication.

<img width="1034" height="648" alt="image" src="https://github.com/user-attachments/assets/3115d780-aa21-4b7c-ac64-f56f6b62fcaf" />


### Step 4: Advanced DAX & Feature Engineering
I developed custom DAX measures to extract operational insights, specifically focusing on logistics efficiency:

```dax
Avg_Shipping_Time = 
AVERAGEX(
    FILTER(
        dim_orders, 
        dim_orders[order_status] = "delivered" && 
        NOT(ISBLANK(dim_orders[order_delivered_customer_date]))
    ),
    DATEDIFF(
        dim_orders[order_purchase_timestamp], 
        dim_orders[order_delivered_customer_date], 
        DAY
    )
)
```

### Step 5: UI/UX & Dashboarding
* **Consistent Branding**: Applied a professional **Olist blue theme** with high-contrast accents (**Pink/Light Blue**) to ensure intuitive and easy **Shipping Cost vs. Revenue** comparisons across all charts.
* **Conditional Logic**: Integrated **color-coded indicators** (Conditional Formatting) to highlight key growth and performance metrics, allowing stakeholders to spot outliers instantly.
* **Interactive Filtering (Cross-Filtering)**: Enabled advanced report connections so that selecting a specific **City, Seller, State, or Product Category** updates all visuals and KPIs simultaneously for deep-dive analysis.

---

## 💡 Dashboard Analysis & Recommendations

* **Market Leadership**: **Sao Paulo (SP)** is the dominant revenue driver, indicating a high-demand market where Olist maintains a strong stronghold.
* **Shipping Cost Correlation**: While revenue in major cities is high, total freight costs are significant (**$2.06M**). Localized fulfillment centers are recommended to minimize distance-based charges and optimize the bottom line.
* **Category Focus**: **Beleza & Saude** and **Relogios Presentes** are identified as the primary revenue drivers. Business efforts should focus on these high-ticket categories for upcoming promotional campaigns.
* **Strategic Recommendation**: 
    * Implement a **seller-incentive program** in the **SP region** to maintain market dominance.
    * Expand **logistics partnerships** in **PR** and **MG** states to reduce delivery lead times and improve overall customer satisfaction.
