# Star Schema Diagram

```mermaid
erDiagram
    FACT_SALES ||--|| DIM_CUSTOMER : "has"
    FACT_SALES ||--|| DIM_PRODUCT : "contains"
    FACT_SALES ||--|| DIM_DATE : "occurs on"
    FACT_SALES ||--|| DIM_REGION : "sold in"
    
    FACT_SALES {
        int sale_id PK
        int customer_id FK
        int product_id FK
        int date_id FK
        int region_id FK
        decimal order_amount
        int quantity
        decimal discount_amount
        decimal profit_amount
    }
    
    DIM_CUSTOMER {
        int customer_id PK
        string customer_name
        string email
        string segment
        date registration_date
    }
    
    DIM_PRODUCT {
        int product_id PK
        string product_name
        string category
        string brand
        decimal unit_price
    }
    
    DIM_DATE {
        int date_id PK
        date date
        int year
        int quarter
        int month
        string day_of_week
    }
    
    DIM_REGION {
        int region_id PK
        string region_name
        string country
        string state
    }
