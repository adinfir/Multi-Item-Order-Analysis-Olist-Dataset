# Olist E-Commerce — Multi-Item Order Analysis

## Project Overview

This project explores multi-item purchasing behavior in the Olist Brazilian E-Commerce dataset. The analysis focuses on the distribution of single-item and multi-item orders, differences in customer review scores between both order types, and product category combinations frequently purchased together.

Through this analysis, I aim to understand how customers purchase products within a single order, evaluate whether order size is associated with customer satisfaction, and identify product combinations that can support cross-selling opportunities.

## Business Objectives

This project covers three business cases to understand multi-item purchasing behavior and its relationship with customer satisfaction:

### Business Case 1: Single-Item vs Multi-Item Order Distribution

**Objective:** Analyze the percentage of orders containing only one item compared to orders containing more than one item.

### Business Case 2: Review Score Comparison by Order Type

**Objective:** Examine whether there is a difference in average review scores between Single-Item Orders and Multi-Item Orders.

### Business Case 3: Frequently Purchased Product Category Combinations

**Objective:** Identify product category combinations that are most frequently purchased together within the same order.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**

- `order_items_dataset` — Provides order item information, including order IDs and product IDs, used to identify order types and product combinations.
- `order_reviews_dataset` — Provides customer review scores used to compare customer satisfaction between order types.
- `products_dataset` — Provides product category information used to identify product combinations.
- `product_category_name_translation` — Provides English translations of product category names for easier interpretation.

**Data Scope:**

- No specific scope restrictions or additional filters were applied.
- Orders are classified as Single-Item Orders when they contain one item and Multi-Item Orders when they contain more than one item.
- Review score comparison uses average review scores aggregated at the `order_id` level.
- Product category combinations are analyzed using Multi-Item Orders.
- Products with missing category names are retained and assigned an `unkown_` label followed by the last five characters of their `product_id`.
- Two products with missing physical dimension and weight information are retained because there is no reliable basis for imputing those values.

## Tools & Technologies

- **Python** — Main programming language for data analysis.
- **Pandas** — Data cleaning, transformation, merging, and aggregation.
- **NumPy** — Numerical operations and data processing.
- **Matplotlib** — Data visualization.
- **Seaborn** — Statistical data visualization.
- **itertools** — Generating combinations of product categories.
- **Matplotlib Ticker** — Chart axis formatting.
- **Jupyter Notebook** — Interactive environment for analysis and documentation.
- **Tableau** — Dashboard development and data visualization.

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data processing, analysis, and visualization.
2. **Data Gathering** — Load the order items, order reviews, products, and product category translation datasets.
3. **Data Understanding** — Review dataset structures, columns, data types, and sample records to understand the available information.
4. **Data Quality Assessment & Cleaning** — Check missing values and duplicate records, handle missing product category names, and translate product categories into English.
5. **Data Preparation** — Classify orders into Single-Item Orders and Multi-Item Orders based on the number of items in each order.
6. **Exploratory Data Analysis (EDA)** — Analyze order type distribution, compare average review scores, and identify frequently purchased product category combinations.
7. **Key Insights** — Summarize the main findings from each business case.
8. **Business Implications** — Translate the findings into considerations for customer experience improvement and cross-selling strategies.

## Key Findings

### Business Case 1: Single-Item vs Multi-Item Order Distribution

- **90.0645% of orders are Single-Item Orders**, containing only one product.
- Meanwhile, **9.9355% of orders are Multi-Item Orders**, containing more than one product.
- Single-Item Orders account for the majority of the analyzed order distribution.

### Business Case 2: Review Score Comparison by Order Type

- Single-Item Orders have an average review score of **4.1604**.
- Multi-Item Orders have a lower average review score of **3.6012**.
- The difference indicates that Multi-Item Orders receive lower average customer ratings than Single-Item Orders.

### Business Case 3: Frequently Purchased Product Category Combinations

- **bed_bath_table & furniture_decor** is the most frequently purchased category combination, appearing together in **70 orders**.
- **bed_bath_table & home_confort** ranks second, appearing together in **43 orders**.
- Other recurring combinations include `furniture_decor & housewares` with 24 orders and `bed_bath_table & housewares` with 20 orders.

## Dashboard Preview

The dashboard presents an overview of Single-Item and Multi-Item Order distribution, compares average customer review scores between both order types, and highlights the product category combinations most frequently purchased together.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardMultiItemOrderAnalysis/DashboardMultiItemOrderAnalysis)**

### Dashboard Screenshot

![Multi-Item Order Analysis Dashboard](Dashboard/Dashboard_Multi_Item_Order_Analysis.png)

## Business Implications

- **Evaluate Multi-Item Order experiences:** The lower average review score for Multi-Item Orders highlights an opportunity to evaluate the customer experience, including product handling, packaging, and order fulfillment.
- **Develop cross-selling strategies:** The combinations of `bed_bath_table & furniture_decor` and `bed_bath_table & home_confort` can be considered for product recommendations or bundling strategies.
- **Improve product recommendations:** Frequently purchased product combinations can help identify relevant products to recommend on product pages and during checkout.
- **Increase order value opportunities:** Using purchasing patterns to suggest complementary products may create opportunities to increase the number of items purchased per order.

## Repository Structure

```text
Multi-Item-Order-Analysis-Olist-Dataset/
│
├── Multi-Item Order Analysis.ipynb
│
└── Dashboard/
    └── Dashboard_Multi_Item_Order_Analysis.png
```

## Conclusion

This analysis shows that most orders contain only one item, while Multi-Item Orders account for a smaller portion of total orders. The average review score is also lower for Multi-Item Orders compared to Single-Item Orders, indicating an area worth evaluating in terms of customer experience.

The analysis also identifies `bed_bath_table & furniture_decor` and `bed_bath_table & home_confort` as the two most frequently purchased product category combinations. These patterns can provide useful insights for developing cross-selling strategies, improving product recommendations, and creating relevant product bundles.

## Project Category

**Data Analysis | E-Commerce | Order Behavior & Product Association Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
