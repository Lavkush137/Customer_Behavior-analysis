# Customer Behavior Analysis | Python, SQL & Power BI

An end-to-end data analytics project focused on understanding customer purchasing behaviour, identifying revenue patterns, evaluating customer preferences, and generating actionable business recommendations using Python, MySQL and Power BI.

## Project Overview

Customer purchasing behaviour plays an important role in business growth and decision-making. Businesses need to understand what customers purchase, how much they spend, which product categories perform well, and what factors influence their purchasing decisions.

This project analyzes a customer shopping behavior dataset to identify purchasing patterns, evaluate customer segments, understand category-level revenue performance, and explore opportunities to improve sales and customer satisfaction.

The project combines Python-based data cleaning and exploratory data analysis (EDA), SQL-based business analysis, and an interactive Power BI dashboard.

## Business Objectives

- Analyze customer purchasing behaviour and spending patterns.
- Identify high-performing product categories.
- Compare revenue contribution across customer demographics.
- Understand subscription and discount-related purchasing behaviour.
- Analyze customer preferences and product review ratings.
- Evaluate purchase frequency and previous purchasing behaviour.
- Develop actionable recommendations to support business decisions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data cleaning and exploratory analysis |
| Pandas | Data manipulation and preprocessing |
| MySQL 8.0 | SQL-based business analysis |
| Power BI | Interactive dashboard development |
| DAX | Measures and analytical calculations |
| Jupyter Notebook | Python development and analysis |

## Dataset Information

**Dataset:** Customer Shopping Behavior

**Source:** https://www.kaggle.com/code/abdullahaydnn/customer-shopping-behavior/input?select=shopping_behavior_updated+%282%29.csv

**Records:** 3,900 customer records

**Original features:** 18 columns

The dataset contains customer demographics, shopping preferences, purchase information, product categories, subscription details, discounts, shipping methods, payment methods and review ratings.

### Key Dataset Features

| Feature | Description |
|---|---|
| Customer ID | Unique customer identifier |
| Age | Customer age |
| Gender | Customer gender |
| Item Purchased | Product purchased |
| Category | Product category |
| Purchase Amount (USD) | Amount spent by customer |
| Location | Customer location |
| Season | Purchase season |
| Review Rating | Customer product review |
| Subscription Status | Subscription information |
| Shipping Type | Selected shipping method |
| Discount Applied | Discount usage |
| Previous Purchases | Number of previous purchases |
| Payment Method | Customer payment method |
| Frequency of Purchases | Purchasing frequency |

*The processed dataset also includes engineered features such as age_group and purchase_frequency_days.*

## Project Workflow

### 1. Data Cleaning and Preprocessing — Python

The dataset was imported into Python using Pandas and inspected to understand its structure, data types and missing values.

Key preprocessing activities:

- Inspected dataset structure using `info()` and `describe()`.
- Identified missing values and duplicate records.
- Handled missing review ratings using category-wise median imputation.
- Standardized column names to lowercase and replaced spaces with underscores.
- Renamed the purchase amount column for easier analysis.
- Created customer age groups using quartile-based segmentation with `pd.qcut()`.
- Converted purchase frequency categories into numerical day intervals.
- Compared discount and promotional code fields and removed the redundant promotional code field from the working dataset.
- Prepared the processed dataset for SQL analysis.

### 2. SQL Business Analysis — MySQL

The processed customer dataset was loaded into MySQL using SQLAlchemy.

SQL concepts and techniques used include:

- SELECT, WHERE and ORDER BY
- GROUP BY and aggregate functions
- COUNT(), SUM() and AVG()
- CASE statements
- Subqueries
- Common Table Expressions (CTEs)
- Window functions
- ROW_NUMBER() and ranking

Business questions explored:

1. What is the revenue contribution by gender?
2. Which customers used discounts while spending at least the average purchase amount?
3. Which products have the highest average review ratings?
4. How do average purchase amounts differ between shipping methods?
5. Do subscribed customers spend more than non-subscribers?
6. Which products have the highest discount usage rates?
7. How can customers be categorized using previous purchase history?
8. Which products are most frequently purchased within each category?
9. How does revenue differ across customer age groups?
10. How does previous purchasing behaviour vary across subscription groups?

### 3. Power BI Dashboard

An interactive Customer Behavior Dashboard was developed using Power BI and DAX.

**Dashboard KPIs:**
- Number of Customers
- Average Purchase Amount
- Average Review Rating

**Visualizations:**
- Customer distribution by subscription status.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.

**Interactive Filters:**
- Subscription Status
- Gender
- Product Category
- Shipping Type

These filters allow users to explore customer behaviour across different segments and compare business performance.

## Key Analytical Findings

The following findings are based on the original 3,900-record dataset and the corresponding SQL analysis.

### 1. Overall Business Metrics

| Metric | Result |
|---|---:|
| Total Customers | 3,900 |
| Total Purchase Revenue | $233,081 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 / 5 |
| Duplicate Records | 0 |
| Missing Review Ratings | 37 |

### 2. Revenue by Product Category

| Category | Revenue | Revenue Share |
|---|---:|---:|
| Clothing | $104,264 | 44.73% |
| Accessories | $74,200 | 31.83% |
| Footwear | $36,093 | 15.49% |
| Outerwear | $18,524 | 7.95% |

**Insight:** Clothing is the highest revenue-generating category, contributing approximately 44.73% of total purchase revenue. Accessories ranks second.

### 3. Revenue by Customer Age Group

| Age Group | Revenue |
|---|---:|
| Young Adult | $62,143 |
| Middle-age | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

**Insight:** Young Adults contribute the highest purchase revenue among the four age groups.

### 4. Subscription Analysis

| Subscription Status | Customers | Revenue | Average Purchase |
|---|---:|---:|---:|
| Subscribed | 1,053 | $62,645 | $59.49 |
| Not Subscribed | 2,847 | $170,436 | $59.87 |

**Insight:** Non-subscribers contribute a larger share of total revenue because they represent a larger customer group. Their average purchase amount is also slightly higher than that of subscribers.

### 5. Customer Segmentation

Customer groups were categorized using previous purchase history.

| Customer Segment | Customers |
|---|---:|
| New | 83 |
| Returning | 701 |
| Loyal | 3,116 |

Segmentation criteria:
- New: 1 previous purchase.
- Returning: 2–10 previous purchases.
- Loyal: More than 10 previous purchases.

**Insight:** The majority of records fall into the loyal customer segment under the defined classification.

### 6. Product Review Analysis

Top five products based on average review rating:

| Product | Average Rating |
|---|---:|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.79 |

**Insight:** Gloves have the highest average review rating among the listed products.

## Business Recommendations

Based on the analytical findings, the following recommendations can help businesses make more informed decisions.

**1. Strengthen Clothing Category Performance**

Clothing generates the highest revenue. Businesses can prioritize inventory planning, product availability and targeted marketing campaigns for this category.

**2. Improve Accessories Sales**

Accessories contribute approximately 31.83% of revenue. Businesses can test product bundling and cross-selling strategies to increase the value of customer purchases.

**3. Develop Targeted Customer Campaigns**

Young Adults generate the highest revenue among the analyzed age groups. Businesses can test targeted marketing campaigns and personalized product recommendations for this segment.

**4. Improve Subscription Conversion**

Non-subscribers contribute most of the revenue. Businesses can investigate subscription adoption barriers and test benefits such as exclusive offers, loyalty rewards and shipping incentives.

**5. Improve Customer Experience**

Businesses can analyze product ratings and customer feedback to identify opportunities for improving product quality, service and customer satisfaction.

**6. Optimize Discount Strategies**

Discount usage should be evaluated alongside purchase amounts and product categories. Businesses should test whether discounts generate incremental purchases rather than simply reducing revenue margins.

## Business Value

This analysis helps businesses:

- Understand customer purchasing patterns.
- Identify important revenue-generating categories.
- Evaluate customer segments.
- Explore subscription and discount behaviour.
- Understand product ratings and customer preferences.
- Identify potential opportunities for marketing and sales improvement.
- Support data-driven business decisions.

## Project Limitations

- The dataset contains customer-level shopping records rather than a dated transaction history.
- It does not include transaction dates, so actual monthly or yearly revenue trends cannot be established.
- Customer retention and churn cannot be directly measured over time.
- Customer segmentation is based on previous purchase counts and defined classification rules.
- Business recommendations should be validated through additional operational data and experiments.

## Repository Structure

```text
Customer-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── python/
│   └── customer_behavior_analysis.ipynb
│
├── sql/
│   └── customer_analysis.sql
│
├── powerbi/
│   ├── Customer_Behavior_Dashboard.pbix
│   └── dashboard_preview.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from data cleaning and preprocessing to SQL-based business analysis and interactive Power BI reporting.

By combining Python, Pandas, MySQL, Power BI and DAX, the project transforms customer shopping data into meaningful insights and practical business recommendations.

The objective is not only to understand what customers purchase, but also to identify opportunities that can support better business decisions.

**Project Category:** Data Analytics | Customer Behavior Analysis

**Tools:** Python | Pandas | MySQL | Power BI | DAX
  

**Dataset Source:** [Kaggle — Customer Shopping Behavior](https://www.kaggle.com/code/abdullahaydnn/customer-shopping-behavior/input?              select=shopping_behavior_updated+%282%29.csv)
