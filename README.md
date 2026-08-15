# Inventory and Supply Chain Analysis

## Project Overview

Effective inventory management and supply chain efficiency are essential for maintaining product availability, minimizing holding costs, and optimizing warehouse operations.

This project analyzes inventory and supply chain performance to identify inefficiencies in warehouse utilization, inventory movement, and lead times. Using Power BI and DAX, key performance indicators (KPIs) were developed to evaluate inventory efficiency across product categories, warehouses, regions, and years.

The analysis focuses on three major inventory and warehouse performance metrics:

- Warehouse Utilization Rate
- Days Sales of Inventory (DSI)
- Inventory Turnover Ratio

The analysis also examines unit sales, average inventory, lead times, and inventory growth to identify areas of strong performance and potential operational improvement.

## Business Questions

The analysis was designed to answer the following business questions:

- How efficiently is available warehouse capacity being utilized?
- How many days does inventory take to sell?
- How frequently is inventory being sold and replenished?
- Which product categories have improving or deteriorating inventory efficiency?
- Which warehouses have the fastest inventory movement?
- Which product categories are experiencing increasing lead times?
- How has unit sales growth changed over time?

## Key Performance Indicators
#### Warehouse Utilization Rate
Measures how effectively the available warehouse capacity is being used.

#### Days Sales of Inventory (DSI)
Measures the average number of days inventory remains in stock before being sold. A lower DSI generally indicates faster inventory movement.

#### Inventory Turnover Ratio
Measures how frequently inventory is sold and replenished over a given period. A higher turnover ratio generally indicates more efficient inventory movement.

## Data Source

The dataset was sourced from GitHub and downloaded as a CSV file.

The dataset contains:

1,200 rows
15 columns and
1 table

The dataset contains information relating to inventory, warehouses, product categories, sales, lead times, and other supply chain variables used for the analysis.

## Tools Used
- Power BI – Data cleaning, transformation, visualization, and dashboard development
- DAX – KPI calculations and analytical measures
- CSV – Source data format

## Data Preparation and Analysis

The dataset was imported into Power BI from a CSV file.

The following data preparation steps were performed:

- Reviewed the dataset for data-quality issues.
- Checked column data types for consistency.
- Reviewed missing and null values and treated them where necessary.
- Standardized selected column names to make them easier to understand and use in analysis.
- Created DAX measures to calculate the major KPIs and supporting metrics.
- Analyzed inventory performance across years, product categories, warehouses, and regions.
- Date table was created for easy time-intelligence, filter analysis and connected to the fact table on a one to many relationship at single cross direction

<img width="589" height="449" alt="Capture1999" src="https://github.com/user-attachments/assets/f701fe1c-ff61-44ca-8db9-311a0fd91672" />

## DAX Analysis

DAX measures were created to calculate and analyze:

- Warehouse Utilization Rate
<img width="1007" height="66" alt="warehouse utilization" src="https://github.com/user-attachments/assets/144e473a-5504-47da-adb9-8c080ea387ea" />

- Days Sales of Inventory
<img width="1112" height="61" alt="dsi" src="https://github.com/user-attachments/assets/9d2dac25-611a-485e-8628-8b23dc4f4724" />

- Inventory Turnover Ratio
<img width="1026" height="57" alt="inventory turn ratio" src="https://github.com/user-attachments/assets/bb2aafdd-3cfd-41a1-9a45-a949c3b1f080" />

- Total Unit Sold
<img width="479" height="66" alt="total unit sold" src="https://github.com/user-attachments/assets/44e1a84a-a298-4100-9d0b-a7145372db60" />

- Unit Sales Growth Rate
<img width="576" height="70" alt="growth rate" src="https://github.com/user-attachments/assets/888ebc1e-2e55-4263-bad8-4a9b603f7ce9" />

- Previous year unit sold
<img width="625" height="51" alt="previous unit sold" src="https://github.com/user-attachments/assets/d9202b60-9fcc-44a7-8898-b2b9e6d1e3c8" />


## Dashboard

The Power BI dashboard was developed to provide an interactive view of inventory and supply chain performance.

Overall Dashboard
<img width="1142" height="641" alt="dashboard 1" src="https://github.com/user-attachments/assets/16c1cf5b-6d55-4320-9896-3cbee5380722" />


## Key Findings
1. **Warehouse Capacity Is Significantly Underutilized:**
The overall warehouse utilization rate was 34.08%, compared with a target of 75%. This indicates that a substantial amount of available warehouse capacity is currently unused and may require further investigation into warehouse allocation, inventory distribution, or capacity planning.
<img width="465" height="309" alt="Capture 222" src="https://github.com/user-attachments/assets/a698a397-f234-425f-a1c5-9ce03f7bc48c" />

2. **Inventory Takes an Average of 16 Days to Sell:**
The overall inventory takes approximately 16 days to sell. However, inventory movement varies across warehouses and regions. The shortest DSI observed was 14 days, recorded by Warehouse 1 in the East, South, and North regions and Warehouse 3 in the West.
<img width="373" height="312" alt="Change dsi by regon and warehouse" src="https://github.com/user-attachments/assets/92408df8-f73b-4773-bd2c-3d04a8f702c0" />

3. **Inventory Availability Was Particularly Low in 2021:**
In 2021, Accessories was the only available inventory category, with just 2,942 units recorded. This coincided with the lowest recorded unit sales in 2021, at 741 units, indicating a potential relationship between limited inventory availability and sales performance.
<img width="399" height="346" alt="inventory missing 2021" src="https://github.com/user-attachments/assets/617446af-f86c-4ac4-baa9-0f7600c02d7a" />

4. From 2022 to 2024, Average Inventory level has remained within 2500 - 2550 from 2022 to 2024 despite changing total Inventory. This indicates no significant change in total Inventory level during this period
<img width="389" height="285" alt="inventory stability" src="https://github.com/user-attachments/assets/e0584651-61ad-451e-8fe6-8e24dfbf12ee" />

5. **Accessories  Has Experienced gradual Increasing average Lead Times:**
Accessories was the only product category that showed a consistent, gradual increase in average lead time over from 2021 to 2024. This could indicate potential supply chain or procurement challenges that may affect inventory availability and delivery.
<img width="503" height="323" alt="avergae lead time per year" src="https://github.com/user-attachments/assets/5f0d511a-bdb5-4c67-a982-91baa3bc175b" />

6. **Unit Sales Growth rate Has Remained Stable since 2022:**
Unit sales growth has remained relatively stable at approximately 2% since 2022. This indicates relatively consistent sales performance despite changes in inventory levels and category-level inventory efficiency.
<img width="281" height="303" alt="growth rate of unit" src="https://github.com/user-attachments/assets/323e0df9-7d55-43c9-bed4-432dffe9fd0c" />

7. **Inventory Efficiency Improved for Accessories and Clothing:**
Accessories and Clothing showed improved inventory movement in 2024 compared with the 2020 baseline.

- Accessories: DSI decreased from 17 days to 15 days
- Clothing: DSI decreased from 19 days to 15 days

This indicates that both categories were moving through inventory faster in 2024. In contrast, Furniture and Electronics experienced an increase in DSI compared with the 2020 baseline.
- Furniture: DSI increased from 14 days to 17 days
- Electronics: DSI increased from 14 days to 15 days

This suggests that inventory in these categories is taking longer to sell and may require closer monitoring of demand, purchasing, and replenishment decisions.

<img width="366" height="291" alt="dsi 2020 n 2024" src="https://github.com/user-attachments/assets/2670f2be-bae1-4712-878d-2411e865907c" />

## Recommendations
1. **Improve Warehouse Utilization**: With warehouse utilization at 34.08% compared with the 75% target, management should investigate the causes of underutilization.

Possible actions include:
- Reviewing inventory distribution across warehouses.
- Reallocating stock between locations based on demand.
- Reviewing warehouse capacity requirements before investing in additional storage.

2. **Optimize Furniture and Electronics Inventory**: Furniture and Electronics recorded increasing DSI compared with the 2020 baseline.

Management should review:
- Demand patterns
- Purchasing quantities
- Potential overstocking

Reducing excess inventory in these categories could improve inventory turnover and reduce holding costs.

3. **Investigate Increasing Lead Times for Accessories**: Since Accessories was the only category with consistently gradual increase in average lead times from 2021-2024, the company should investigate potential causes such as:

- Supplier performance
- Procurement processes
- Transportation delays

Alternative suppliers or improved supplier agreements could also be considered if supplier-related delays are confirmed.

4. **Replicate Successful Inventory Practices**: Accessories and Clothing improved their DSI between 2020 and 2024. The business should identify the inventory management practices responsible for this improvement and determine whether similar strategies can be applied to Furniture and Electronics.

## Conclusion

The analysis shows that while overall inventory performance remains relatively stable, there are significant differences across warehouses and product categories. The 34.08% warehouse utilization rate indicates substantial unused capacity, while the overall 16-day DSI suggests that inventory generally moves within a reasonable timeframe. However, category-level analysis reveals contrasting trends: Accessories and Clothing improved their inventory efficiency between 2020 and 2024, while Furniture and Electronics experienced slower inventory movement. Increasing lead times for Accessories also represent a potential supply chain risk that should be investigated.

Overall, the analysis provides management with insights into warehouse utilization, inventory efficiency, sales performance, and supply chain operations, supporting more informed decisions around inventory planning, warehouse allocation, procurement, and replenishment.

## Limitation
- There is unavailability of data for Clothings, Electronics and Furniture for 2021, making comparison and analysis limited.
- The dataset is too small to make concrete analysis and conclusion.
