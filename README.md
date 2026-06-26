# Dataset Schema Review

## Dataset Overview

The dataset contains **4,200 retail order records** and **20 fields**. The data supports analysis of sales performance, profitability, customer behavior, product performance, shipping efficiency, discount impact, and returns.

---

# Field Classification

## Date Fields

| Field      | Data Type | Description                |
| ---------- | --------- | -------------------------- |
| order_date | Date      | Date the order was placed  |
| ship_date  | Date      | Date the order was shipped |

### Notes

* Both fields were correctly recognized as Date fields in Tableau.
* These fields can be used for trend analysis, seasonality analysis, and shipping performance metrics.

---

## Geographic Fields

| Field  | Data Type                     | Description     |
| ------ | ----------------------------- | --------------- |
| region | String (Geographic Dimension) | Business region |
| state  | String (Geographic Dimension) | State           |
| city   | String (Geographic Dimension) | City            |

### Notes

* State and City can be assigned geographic roles in Tableau for map visualizations.
* Region supports regional performance comparisons.

---

## Categorical Fields

| Field            | Data Type | Description                      |
| ---------------- | --------- | -------------------------------- |
| order_id         | String    | Order identifier                 |
| customer_id      | String    | Customer identifier              |
| customer_segment | String    | Consumer, Corporate, Home Office |
| category         | String    | Product category                 |
| sub_category     | String    | Product sub-category             |
| product_name     | String    | Product name                     |
| ship_mode        | String    | Shipping method                  |
| campaign_channel | String    | Marketing/acquisition channel    |

### Notes

* These fields are treated as dimensions.
* Suitable for segmentation, filtering, and drill-down analysis.

---

## Numerical Measures

| Field           | Data Type | Description                           |
| --------------- | --------- | ------------------------------------- |
| sales           | Decimal   | Sales revenue                         |
| quantity        | Integer   | Units sold                            |
| discount        | Decimal   | Discount percentage stored as decimal |
| profit          | Decimal   | Profit amount                         |
| delivery_days   | Integer   | Days between order and shipment       |
| customer_rating | Decimal   | Customer rating (1–5 scale)           |

### Notes

* Sales and Profit are primary business performance metrics.
* Discount is stored as a decimal value (e.g., 0.20 = 20%).
* Delivery Days supports shipping efficiency analysis.
* Customer Rating supports customer satisfaction analysis.

---

## Binary / Flag Fields

| Field       | Data Type     | Description                             |
| ----------- | ------------- | --------------------------------------- |
| return_flag | Integer (0/1) | Indicates whether an order was returned |

### Notes

* 1 = Returned
* 0 = Not Returned
* Useful for return-rate calculations and return behavior analysis.

---

# Tableau Data Type Validation

| Field Category     | Validation Result |
| ------------------ | ----------------- |
| Date Fields        | Valid             |
| Geographic Fields  | Valid             |
| Categorical Fields | Valid             |
| Numerical Measures | Valid             |
| Binary Flag Field  | Valid             |

No data type corrections were required during initial inspection.

---

# Assumptions

1. Each record represents a single order transaction.
2. `order_id` is unique for every order.
3. `customer_id` uniquely identifies a customer.
4. `sales` represents gross revenue generated from the order.
5. `profit` represents net profit after business costs.
6. `discount` is stored as a decimal fraction (e.g., 0.15 = 15% discount).
7. `return_flag = 1` indicates the entire order was returned.
8. `delivery_days` is calculated as the difference between `ship_date` and `order_date`.
9. Customer ratings are measured on a 1–5 scale.
10. Geographic fields contain valid and consistent location values.
11. No currency conversion is required because all sales and profit values are assumed to be in the same currency.
12. Missing values, if any, are assumed to be negligible and do not materially affect dashboard insights.

---

# Dashboard Design Implications

The dataset supports executive-level analysis across:

* Sales Performance
* Profitability
* Customer Segments
* Product Categories
* Geographic Performance
* Shipping Efficiency
* Discount Impact
* Customer Satisfaction
* Return Analysis
* Marketing Channel Performance

These dimensions will form the foundation of the Tableau Executive Dashboard.
