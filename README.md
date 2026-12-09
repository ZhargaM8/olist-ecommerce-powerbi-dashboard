# Olist E-Commerce Performance & Logistics Analytics (Power BI)

An end-to-end business intelligence report analyzing **~99,000 orders** (`2016–2018`) across Brazil's Olist marketplace. Designed as a 3-page executive dashboard backed by a normalized Star Schema and custom DAX measures, this project diagnoses revenue concentration, customer retention bottlenecks, and the operational impact of delivery delays on customer satisfaction.

---

## Dashboard Preview

### 1. Executive Sales Overview
Tracks top-line Gross Merchandise Value (GMV), net product revenue, order volume, average order value, monthly seasonality, product category performance, regional demand, and payment method share.
![Executive Sales Overview](assets/page1_sales.png)

### 2. Customer Retention & Review Sentiment
Evaluates repeat purchase behavior across unique buyers, rating distributions, delivery time impact on review scores, installment usage, and category-level satisfaction.
![Customer Retention & Review Sentiment](assets/page2_customers.png)

### 3. Logistics Efficiency & Seller Operations
Monitors on-time delivery performance, late order volume, freight costs, state-level shipping transit times, and seller order volume versus customer rating quality.
![Logistics Efficiency & Seller Operations](assets/page3_logistics.png)

---

## Key Business Findings & Recommendations

* **Delivery Speed Is the Primary Driver of 1-Star Reviews:** While the marketplace maintains a **4.07** average review score, **11.86%** of orders receive 1-star ratings. Orders rated 1 star take an average of **21+ days** to arrive—more than double the **~10.5-day** average for 5-star orders.
  * *Recommendation:* Enforce stricter dispatch SLAs and proactive buyer notifications when shipments exceed estimated transit windows.
* **Low Repeat Purchase Rate (3.12%):** Across **96K unique customers**, only **3.12%** place a repeat order, meaning growth relies heavily on new customer acquisition.
  * *Recommendation:* Introduce targeted post-delivery loyalty vouchers for first-time buyers in high-volume, high-satisfaction categories (`health_beauty`, `watches_gifts`, `sports_leisure`).
* **Severe Regional & Category Concentration:** Sales are heavily concentrated in southeastern Brazil—led by **São Paulo (SP)**, **Rio de Janeiro (RJ)**, and **Minas Gerais (MG)**—while northern states (`RR`, `AP`, `AM`) experience average delivery times exceeding **25 days**. Meanwhile, high-volume categories like `office_furniture` (**3.61** avg rating) and `telephony` (**3.99** avg rating) underperform platform benchmarks.
  * *Recommendation:* Audit seller packaging and fulfillment partners in underperforming categories and establish regional fulfillment hubs to reduce northern transit bottlenecks.
* **Credit Card & Single-Installment Dominance:** **75.24%** of orders are paid via credit card (followed by **19.46%** via Boleto), with single-installment checkouts representing the largest share of transactions.

---

## Data Architecture & Technical Highlights

![Star Schema Data Model](assets/data_model.png)

* **Star Schema Data Modeling:** Modeled 7 relational Olist tables (`orders`, `order_items`, `order_payments`, `order_reviews`, `customers`, `products`, `sellers`) alongside a custom DAX `Date` dimension table (`CALENDAR` + `ADDCOLUMNS`) to support clean time-intelligence filtering.
* **Bidirectional Cross-Filtering via DAX:** Resolved Star Schema filter propagation boundaries where `product_category_name` and `seller_id` filter `order_items` rather than `order_reviews` directly by implementing `CALCULATE` with `CROSSFILTER(..., Both)` inside explicit measures.
* **Accurate Unique Customer Identification:** Distinguished transactional `customer_id` (unique per order) from `customer_unique_id` to accurately compute the **3.12%** repeat buyer rate.
* **ETL & Locale Data Cleaning:** Resolved decimal separator parsing discrepancies during CSV ingestion in Power Query using locale-aware type conversion (`en-US`) so currency metrics (`price`, `freight_value`, `payment_value`) reflect exact Brazilian Real (`R$`) values.

---

## Sample DAX Measures

```dax
// Repeat Customer Rate (%) using customer_unique_id
Repeat Customer Rate % = 
VAR TotalUniqueCustomers = DISTINCTCOUNT(customers_dataset[customer_unique_id])
VAR RepeatCustomers = 
    COUNTROWS(
        FILTER(
            VALUES(customers_dataset[customer_unique_id]),
            CALCULATE(DISTINCTCOUNT(orders_dataset[order_id])) > 1
        )
    )
RETURN
    DIVIDE(RepeatCustomers, TotalUniqueCustomers, 0)

// Average Review Score per Seller across Fact Tables
Seller Avg Review Score = 
CALCULATE(
    AVERAGE(order_reviews_dataset[review_score]),
    CROSSFILTER(orders_dataset[order_id], order_items_dataset[order_id], Both)
)

// Average Freight Cost per Order
Avg Freight Value = 
DIVIDE(
    SUM(order_items_dataset[freight_value]),
    DISTINCTCOUNT(order_items_dataset[order_id]),
    0
)
```

---

## Repository Structure

```text
├── assets/
│   ├── page1_sales.png        # Executive Sales Overview screenshot
│   ├── page2_customers.png    # Customer Retention & Review Sentiment screenshot
│   ├── page3_logistics.png    # Logistics Efficiency & Seller Operations screenshot
│   └── data_model.png         # Power BI Star Schema diagram
├── olist_ecommerce_dashboard.pbix
└── README.md
```

---

## Dataset & Tools

* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
* **Tools:** Power BI Desktop, DAX, Power Query (M)
