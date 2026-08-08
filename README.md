# Customer Shopping Behavior Analysis

End-to-end retail analytics project: data cleaning and feature engineering in Python, business analysis in SQL, and an interactive Power BI dashboard — built on 3,900 customer transactions.

🔗 [Read the write-up on Medium](https://medium.com/@yemtech96/customer-shopping-behavior-analysis-95d3b2ce0a00)
📊 [View the interactive Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiYzc3OTllYzItY2Q0Yy00NjYwLThhMjEtMTc2NzlhYjIzNjk2IiwidCI6ImZjY2Y0MmRmLTE2ZDktNGU4Ny1hNmUwLWU0OTYyMjAxN2Y3NCJ9)

---

## 1. Project Overview

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. The objective was to uncover insights into spending patterns, customer segments, product preferences, discount reliance, and subscription behavior in order to guide retail strategy — covering the full pipeline from raw data to an interactive dashboard.

**Business Question:** How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategy?

## 2. Dataset Summary

| Attribute | Value |
|---|---|
| Rows | 3,900 |
| Columns | 18 (19 after feature engineering) |
| Missing data | 37 values in `Review Rating` |
| Key fields | Demographics (age, gender, location, subscription status), purchase details (item, category, amount, season, size, color), behavior (discount, previous purchases, purchase frequency, rating, shipping type, payment method) |

## 3. Data Preparation (Python)

Data cleaning and feature engineering were performed in pandas:

- **Missing values:** `Review Rating` had 37 nulls, imputed using the median rating **within each product category** to preserve category-level rating patterns.
- **Column standardization:** All column names converted to snake_case; `purchase_amount_(usd)` renamed to `purchase_amount`.
- **Feature engineering:**
  - `age_group` — customers binned into quartiles: Young Adult, Adult, Middle-aged, Senior.
  - `purchase_frequency_days` — categorical frequency values (e.g., "Weekly," "Quarterly") mapped to numeric day counts.
- **Redundancy check:** `discount_applied` and `promo_code_used` were confirmed identical across all rows; `promo_code_used` was dropped.
- **Database load:** The cleaned DataFrame was loaded into MySQL via SQLAlchemy (`df.to_sql(...)`) to serve as the source table for SQL analysis.

## 4. SQL Analysis — Business Questions & Findings

Ten business questions were answered using SQL against the cleaned `customers` table.

| # | Question | Result | Insight |
|---|---|---|---|
| 1 | Revenue by gender | Male: $157,890 · Female: $75,191 | Gap reflects customer mix more than spend-per-customer difference |
| 2 | Discount users spending above average | 839 customers, avg $79.79 | Sizeable group of discount users are not purely price-sensitive |
| 3 | Top 5 rated products | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), T-shirt (3.78) | Accessories/footwear lead in satisfaction |
| 4 | Standard vs. Express avg. spend | Express $60.48 vs Standard $58.46 | Minimal difference; shipping speed isn't a strong spend predictor |
| 5 | Subscribers vs. non-subscribers | Non-sub: 2,847 customers / $59.87 avg / $170,436 total. Sub: 1,053 / $59.49 avg / $62,645 total | Subscribers don't outspend non-subscribers per order |
| 6 | Top 5 products by discount rate | Hat (50.0%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%) | High margin exposure concentrated in 5 categories |
| 7 | Customer segmentation (New/Returning/Loyal) | Loyal: 3,116 · Returning: 701 · New: 83 | Base is loyalty-heavy; "Returning" is the key growth segment |
| 8 | Top 3 products per category | Even spread across top items per category (e.g., Clothing: Pants, Blouse, Shirt) | No single runaway bestseller per category |
| 9 | Repeat buyers (>5 purchases) by subscription | Non-sub: 2,518 · Sub: 958 | Most repeat buyers are not subscribers |
| 10 | Revenue by age group | Young Adult 26% · Middle-aged 25% · Adult 24% · Senior 23% | Revenue is evenly distributed across age groups |

## 5. Visualization (Power BI)

The validated dataset was imported into Power BI to build an interactive dashboard covering revenue by segment, discount exposure by category, subscription behavior, and age-group contribution — enabling stakeholders to filter and explore findings without writing SQL.

🔗 [View the interactive dashboard here](https://app.powerbi.com/view?r=eyJrIjoiYzc3OTllYzItY2Q0Yy00NjYwLThhMjEtMTc2NzlhYjIzNjk2IiwidCI6ImZjY2Y0MmRmLTE2ZDktNGU4Ny1hNmUwLWU0OTYyMjAxN2Y3NCJ9)

## 6. Business Recommendations

1. **Strengthen subscription value** — subscribers currently show no spend premium over non-subscribers; redesign perks (free express shipping, early access, bundled discounts) to justify the tier and drive higher-value behavior.
2. **Prioritize the "Returning" segment** — with only 701 customers in this tier, targeted retention campaigns (loyalty points, personalized offers) can efficiently convert them into "Loyal" status.
3. **Audit discount depth** on Hats, Sneakers, Coats, Sweaters, and Pants — each discounted in roughly half of all sales; test smaller discount tiers or bundling to protect margin.
4. **Promote top-rated categories** (Gloves, Sandals, Boots) in campaigns and cross-sell placements to leverage existing customer satisfaction.
5. **Keep marketing broad by age**, since revenue contribution is nearly even across age groups; segment instead by behavioral signals (discount sensitivity, subscription status, shipping preference).

## 7. Conclusion

The analysis moves beyond top-line revenue to show where the real business levers are: subscription status alone doesn't currently predict higher spend, discount reliance is concentrated in a handful of categories, and the customer base's biggest growth opportunity is the relatively small "Returning" segment. The accompanying Power BI dashboard makes these findings actionable for stakeholders across marketing, merchandising, and loyalty teams.

## 8. Project Files

- **Python notebook:** `Customer_Shopping_Behavior_Analysis.ipynb`
- **SQL queries:** `Customer_Shopping_Behavior_Analysis.sql`
- **Dataset source:** [Customer Shopping Trends Dataset, Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset)

---

**Author:** Saheed Okegbemi
**Date:** August 2026
