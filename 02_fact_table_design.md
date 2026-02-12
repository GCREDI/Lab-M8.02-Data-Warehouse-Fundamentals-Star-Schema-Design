# Fact Table Design

## Table Name
fact_sales

## Measures (Numeric Values)
- order_amount
- quantity
- discount_amount
- profit_amount

Reason:
These are numeric values used for aggregation and analytics.

## Foreign Keys
- customer_id (FK → dim_customer)
- product_id (FK → dim_product)
- date_id (FK → dim_date)
- region_id (FK → dim_region)

Reason:
These connect the fact table to descriptive dimensions for analysis.

## Grain Definition
One row represents: One product in one sales transaction.

Why?
This allows detailed analysis and aggregation across all dimensions.
