# Business Insights – Calculated Fields

## Purpose

To support executive decision-making, several calculated fields were created in Tableau. These metrics provide deeper visibility into profitability, customer value, operational efficiency, and return behavior.

---

# 1. Profit Margin

### Tableau Formula

```tableau
SUM([profit]) / SUM([sales])
```

### Business Meaning

Measures the percentage of revenue retained as profit after costs.

### Why Leadership Cares

* Identifies profitable and unprofitable segments.
* Helps compare profitability across categories, regions, and customer segments.
* Highlights areas where revenue growth may not translate into profit growth.

### Example Insight

A category with high sales but low profit margin may require pricing or discount optimization.

---

# 2. Cost

### Tableau Formula

```tableau
[sales] - [profit]
```

### Business Meaning

Estimates the cost incurred to generate sales revenue.

### Why Leadership Cares

* Supports understanding of profit drivers.
* Enables comparison of cost efficiency across products and regions.
* Helps identify areas with rising operational costs.

### Example Insight

High-cost products may require supplier negotiations or inventory optimization.

---

# 3. Average Order Value (AOV)

### Tableau Formula

```tableau
SUM([Sales]) / COUNTD([Order Id])
```

### Business Meaning

Measures the average revenue generated per order.

### Why Leadership Cares

* Indicates customer purchasing behavior.
* Helps evaluate effectiveness of upselling and cross-selling strategies.
* Useful for comparing customer segments and channels.

### Example Insight

Higher AOV in Corporate customers may justify targeted marketing investments.

---

# 4. Return Rate

### Tableau Formula

```tableau
SUM([Return Flag]) / COUNTD([Order Id])
```

### Business Meaning

Measures the percentage of orders returned by customers.

### Why Leadership Cares

* Directly impacts profitability.
* Helps identify quality or fulfillment issues.
* Highlights problematic products or customer segments.

### Example Insight

A product category with a high return rate may require quality review or improved product descriptions.

---

# 5. Shipping Delay Bucket

### Tableau Formula

```tableau
IF DATEDIFF('day', [Order Date], [Ship Date]) < 0 THEN "Invalid Date"
ELSEIF DATEDIFF('day', [Order Date], [Ship Date]) <= 2 THEN "0-2 Days"
ELSEIF DATEDIFF('day', [Order Date], [Ship Date]) <= 5 THEN "3-5 Days"
ELSEIF DATEDIFF('day', [Order Date], [Ship Date]) <= 10 THEN "6-10 Days"
ELSE "10+ Days"
END
```

### Business Meaning

Groups deliveries into operationally meaningful performance categories.

### Why Leadership Cares

* Enables quick monitoring of shipping performance.
* Identifies logistics bottlenecks.
* Supports service-level improvement initiatives.

### Example Insight

A growing proportion of orders in the "Highly Delayed" bucket may indicate carrier or warehouse issues.


-----------------------------------------------------------------------------------------------------------------------------------------------------


# Business Insights

## Insight 1: Sales Trend

### Observation

Sales remained relatively stable over the reporting period, with several noticeable peaks and short-term declines.

### Data Evidence

The Sales Trend View shows monthly sales fluctuating between approximately **$6M and $11M**, with the highest sales occurring in late 2025.

### Business Interpretation

The business maintains consistent demand but experiences periodic fluctuations that may be influenced by seasonal promotions or marketing campaigns.

### Recommended Action

Investigate the drivers behind the peak sales months and replicate successful campaigns during slower periods to maintain consistent revenue growth.

---

## Insight 2: Regional Performance

### Observation

The **South** region generated the highest sales among all regions.

### Data Evidence

Regional sales:

* South: **$64.69M**
* North: **$54.56M**
* West: **$48.91M**
* East: **$48.86M**

### Business Interpretation

The South region is the strongest revenue contributor and represents a key growth market.

### Recommended Action

Analyze the sales strategy, product mix, and customer behavior in the South region to identify best practices that can be replicated in other regions.

---

## Insight 3: Category Profitability

### Observation

Technology is the largest revenue-generating category.

### Data Evidence

The Category Profitability treemap shows:

* Technology: **$153.90M**
* Furniture: **$51.64M**
* Office Supplies contributes the smallest share.

### Business Interpretation

Technology products are the primary driver of revenue and should remain a strategic focus.

### Recommended Action

Continue investing in Technology while evaluating opportunities to improve profitability in Furniture and Office Supplies through pricing, product assortment, or promotional strategies.

---

## Insight 4: Customer Segment Behavior

### Observation

The Home Office segment generated the highest profit.

### Data Evidence

Customer Segment View:

* Home Office: **$74.50M**
* Consumer: **$71.89M**
* Corporate: **$70.63M**

### Business Interpretation

Although all customer segments contribute significantly, Home Office customers deliver the highest profitability.

### Recommended Action

Develop targeted marketing campaigns and loyalty programs to retain and expand the Home Office customer base.

---

## Insight 5: Discount Impact

### Observation

Higher discounts are generally associated with lower profitability.

### Data Evidence

The Discount vs. Profit scatter plot shows that many high-discount transactions generate lower profits, while lower discounts are associated with higher-profit orders.

### Business Interpretation

Aggressive discounting may increase sales volume but can reduce overall profit margins.

### Recommended Action

Review the current discount strategy and establish discount thresholds that maximize both sales and profitability. Further analysis should determine whether discounts are improving customer acquisition or simply reducing margins.

---

## Insight 6: Shipping and Delivery Performance

### Observation

Shipping performance should be monitored alongside sales and profitability to ensure operational efficiency.

### Data Evidence

Shipping metrics and delivery delay analysis are available through the dashboard filters and shipping-related calculations.

### Business Interpretation

Longer delivery times may negatively affect customer satisfaction and increase return rates.

### Recommended Action

Monitor average delivery days by shipping mode and region, identify recurring delays, and collaborate with logistics partners to improve delivery performance.

---

## Insight 7: Return Pattern

### Observation

The Home Office segment has the highest return rate.

### Data Evidence

Return Analysis shows:

* Home Office: approximately **17.76%**
* Consumer: approximately **12.33%**
* Corporate: approximately **12.77%**

### Business Interpretation

Higher return rates within the Home Office segment may indicate product quality issues, customer expectation gaps, or fulfillment problems.

### Recommended Action

Investigate the products and order types contributing to returns in the Home Office segment and implement corrective actions such as improved product descriptions, quality assurance, or enhanced customer support.

---

## Insight 8: Business Risk and Opportunity

### Observation

The business demonstrates strong overall profitability with a **15.35% profit margin**, but discounts and returns present ongoing risks.

### Data Evidence

Dashboard KPIs:

* Total Sales: **$217.0M**
* Total Profit: **$33.3M**
* Profit Margin: **15.35%**

Additionally:

* Technology is the highest-performing category.
* South is the best-performing region.
* Higher discounts correspond with lower profit.
* Home Office customers have the highest return rate.

### Business Interpretation

The organization has a solid financial position but should focus on protecting profitability by optimizing discounts and reducing returns while continuing to invest in high-performing categories and regions.

### Recommended Action

Prioritize initiatives to:

* Expand successful products in the Technology category.
* Replicate best-performing regional strategies.
* Optimize promotional discounts.
* Reduce return rates through quality improvements and better customer communication.
* Continuously monitor executive KPIs to identify emerging trends and business risks.
