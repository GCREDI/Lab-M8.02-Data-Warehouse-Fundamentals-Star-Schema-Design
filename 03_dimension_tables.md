# Dimension Tables Design

## dim_customer

Primary Key: customer_id (surrogate key)

Attributes:
- customer_name
- email
- segment
- registration_date
- city
- state
- country

Slowly Changing Dimension Strategy:
Type 2 (keep history by creating new records when changes occur)

---

## dim_product

Primary Key: product_id (surrogate key)

Attributes:
- product_name
- category
- subcategory
- brand
- unit_price
- unit_cost

Slowly Changing Dimension Strategy:
Type 2 (track historical changes in product attributes)

---

## dim_date

Primary Key: date_id (surrogate key)

Attributes:
- date
- year
- quarter
- month
- week
- day_of_week
- is_holiday
- is_weekend

Purpose:
Used for time-based analysis.

---

## dim_region

Primary Key: region_id (surrogate key)

Attributes:
- region_name
- country
- state
- city
- timezone

Purpose:
Used for geographic analysis.
