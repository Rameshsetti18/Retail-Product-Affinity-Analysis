# Retail Product Affinity Analysis | Microsoft Excel

**Market Basket Analysis · Retail Analytics · Business Intelligence**

## Project Overview

This project uses Market Basket Analysis to identify products frequently purchased together at FreshMart Superstores, a fictional grocery retailer operating four stores in India. The analysis translates retail transaction data into actionable recommendations for cross-selling, product bundling, store layout and targeted promotions.

The primary business objective is to increase average basket value without relying heavily on discounts. The project was developed entirely in Microsoft Excel as an independent learning and portfolio project.

## Business Objectives

- Understand retail sales performance and customer purchasing patterns.
- Identify frequently purchased products and complementary product combinations.
- Evaluate product relationships using Support, Confidence and Lift.
- Develop an Excel dashboard to communicate key findings to business stakeholders.
- Recommend cross-selling strategies and design A/B tests to evaluate their potential impact.

## Dataset Overview

| Attribute | Details |
|---|---|
| Data source | Mentor-provided synthetic retail POS dataset |
| Analysis period | January–June 2026 |
| Unique transactions | 1,000 |
| Transaction line items | 3,023 |
| Unique products | 25 |
| Product categories | 8 |
| Store locations | 4 |
| Unique product pairs | 300 |

The dataset contains transaction IDs, dates, store locations, customer types, product details, quantities, unit prices, payment methods and line-level revenue.

## Tools and Techniques

- Microsoft Excel: formulas, PivotTables, charts and conditional formatting.
- Excel functions: COUNTIFS, SUMIFS, SUMIF, SUMPRODUCT, INDEX, MATCH, RANK.EQ, LARGE and IFERROR.
- Data profiling, duplicate detection, missing-value checks and revenue reconciliation.
- Binary Basket Matrix, association rule analysis and co-occurrence heatmap.
- KPI reporting, business recommendations and A/B test design.

## Analytical Methodology

| Phase | Approach |
|---|---|
| 1. Data understanding | Profiled the dataset and identified business objectives. |
| 2. Data preparation | Validated missing values, duplicate product lines, quantities, prices and revenue; summarized sales using PivotTables. |
| 3. Basket Matrix | Converted transaction data into a 1,000 × 25 binary product matrix. |
| 4. Affinity analysis | Evaluated 300 unique product pairs and calculated association metrics. |
| 5. Visualization | Developed KPI cards, charts, ranked association rules and a 25 × 25 heatmap. |
| 6. Business insights | Proposed cross-selling opportunities and an A/B testing framework. |

### Association Rule Metrics

| Metric | Calculation | Interpretation |
|---|---|---|
| Support (A, B) | Baskets containing A and B / Total baskets | Frequency of joint purchases |
| Confidence (A → B) | Baskets containing A and B / Baskets containing A | Likelihood of buying B given A |
| Lift | Support (A, B) / (Support (A) × Support (B)) | Association strength relative to independent purchases |

**Rule filtering criteria:** Minimum Support of 2%, Confidence of at least 20% in either direction, and Lift greater than 1. Qualifying pairs are ranked by Lift, with the higher-confidence direction displayed.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total revenue | ₹3,94,285 |
| Total baskets | 1,000 |
| Average basket value | ₹394.29 |
| Average basket size (distinct products) | 3.02 |
| Product pairs analyzed | 300 |
| Qualifying product pairs | 29 |
| Highest Lift | 5.10 |

## Top Association Rules

| Association rule | Support | Confidence | Lift |
|---|---:|---:|---:|
| Pasta Sauce → Pasta | 3.90% | 45.35% | 5.10 |
| Diapers → Baby Wipes | 3.40% | 40.48% | 4.45 |
| Tea → Sugar | 4.70% | 41.59% | 3.52 |
| Cooking Oil → Rice (1kg) | 4.30% | 40.95% | 3.47 |
| Salsa Dip → Potato Chips | 5.30% | 50.00% | 3.36 |

### Key Business Findings

- Milk is the most frequently purchased product, appearing in 28% of all baskets.
- Bread and Butter are the most frequently purchased pair, appearing together in 91 baskets (9.10% Support).
- Pasta Sauce and Pasta have the strongest qualifying association, with a Lift of 5.10.
- Mumbai–Andheri is the highest-revenue store, generating ₹1,35,990 (34.49% of total revenue).
- 29 of the 300 product pairs meet the defined association thresholds.

## Excel Dashboard

The dashboard summarizes retail performance and purchasing relationships through KPI cards, revenue by store, product Support, top association rules by Lift and a product co-occurrence heatmap.

<!-- Upload your dashboard screenshot, then uncomment the next line and confirm its path. -->
<!-- ![Product Affinity Dashboard](Dashboard.png) -->

## Business Recommendations

| Recommendation | Proposed action | Success KPI |
|---|---|---|
| Product bundling | Offer a Pasta and Pasta Sauce combo. | Pasta attach rate |
| Product placement | Place Diapers and Baby Wipes on adjacent shelves. | Baby Wipes attach rate |
| Store layout | Introduce a Bread and Butter breakfast display. | Average basket size |
| Targeted promotions | Test Salsa Dip and Potato Chips combo offers. | Combo conversion rate |
| Cross-selling | Recommend Rice to Cooking Oil buyers. | Grocery basket value |
| Digital recommendations | Suggest Sugar to Tea buyers. | Sugar attach rate |

## Proposed A/B Testing Framework

Compare existing practices (control group A) with the proposed intervention (test group B). Use random assignment at an appropriate level where practical, adequate sample sizes and a proposed 30-day pilot. Monitor product attach rate, average basket value, revenue and gross margin before making rollout decisions.

**Illustrative example:** If Pasta attach rate increases from 45% in the control group to 55% in the test group, the absolute improvement is 10 percentage points and the relative uplift is 22.22%. These numbers are hypothetical, not measured experiment results. Statistical significance and profitability must be evaluated before rollout.

## Limitations and Future Scope

- Synthetic data covering six months and 25 products limits real-world generalization.
- Association rules identify relationships, not causation.
- Product cost and margin data are unavailable.
- Future enhancements include fully slicer-responsive store, month, customer-type and payment-method analysis, three-product associations and profitability-based recommendations.

## Conclusion

Market Basket Analysis provides a structured way to turn transaction data into business insights. This project demonstrates how Microsoft Excel can support retail decision-making by identifying complementary products, prioritizing cross-selling opportunities and defining measurable strategies for business growth.

## Author

**Ramesh Setti** | Business Analyst

*Independent portfolio project based on mentor-provided synthetic data. FreshMart is fictional. This is not an employer or live client engagement, and no actual sales uplift is claimed.*
