# Olist E-Commerce Performance & Logistics Analytics (Power BI)

An end-to-end business intelligence report analyzing **~99,000 orders** (`2016–2018`) across Brazil's Olist marketplace. Designed as a 3-page executive dashboard backed by a normalized Star Schema and custom DAX measures, this project diagnoses revenue concentration, customer retention bottlenecks, and the operational impact of delivery delays on customer satisfaction.

---

## Dashboard Preview

### 1. Executive Sales Overview
Tracks top-line Gross Merchandise Value (GMV), net product revenue, order volume, average order value, monthly seasonality, product category performance, regional demand, and payment method share.
![Executive Sales Overview](assets/page1_sales_overview.jpg)

### 2. Customer Retention & Review Sentiment
Evaluates repeat purchase behavior across unique buyers, rating distributions, delivery time impact on review scores, installment usage, and category-level satisfaction.
![Customer Retention & Review Sentiment](assets/page2_customer.jpg)

### 3. Logistics Efficiency & Seller Operations
Monitors on-time delivery performance, late order volume, freight costs, state-level shipping transit times, and seller order volume versus customer rating quality.
![Logistics Efficiency & Seller Operations](assets/page3_logistics.jpg)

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

<details>
<summary>Click to view all 20 DAX measures used in this report</summary>

```dax
// ==========================================
// 1. REVENUE & ORDER METRICS
// ==========================================

// Net product sales excluding shipping fees
Total Revenue = SUM(order_items_dataset[price])

// Total shipping fees collected across all items
Total Freight = SUM(order_items_dataset[freight_value])

// Gross Merchandise Value combining item price and freight
Total GMV = [Total Revenue] + [Total Freight]

// Total count of unique orders placed
Total Orders = DISTINCTCOUNT(orders_dataset[order_id])

// Average net product revenue per order
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)

// Average shipping cost per order
Avg Freight Value = DIVIDE([Total Freight], [Total Orders], 0)

// Count of unique orders recorded in the payments table
Payment Orders = DISTINCTCOUNT(order_payments_dataset[order_id])

// Count of distinct products sold
Product Orders = DISTINCTCOUNT(order_items_dataset[product_id])

// ==========================================
// 2. CUSTOMER & SATISFACTION METRICS
// ==========================================

// Count of true unique buyers (distinct from per-order customer_id)
Unique Customers = DISTINCTCOUNT(customers_dataset[customer_unique_id])

// Percentage of unique buyers who placed more than one order
Repeat Customer Rate % = 
VAR RepeatBuyers =
    COUNTROWS(
        FILTER(
            VALUES(customers_dataset[customer_unique_id]),
            [Total Orders] > 1
        )
    )
RETURN
    DIVIDE(RepeatBuyers, [Unique Customers], 0)

// Overall mean customer review score (1 to 5 scale)
Avg Review Score = AVERAGE(order_reviews_dataset[review_score])

// Percentage of total reviews receiving the lowest rating (1 star)
One Star Review Rate % = 
VAR TotalReviews = COUNTROWS(order_reviews_dataset)
VAR OneStarReviews = 
    CALCULATE(
        COUNTROWS(order_reviews_dataset),
        order_reviews_dataset[review_score] = 1
    )
RETURN
    DIVIDE(OneStarReviews, TotalReviews, 0)

// Count of unique orders that received a customer review
Review Orders = DISTINCTCOUNT(order_reviews_dataset[order_id])

// Bridges product attributes to order reviews via bidirectional cross-filtering
Avg Review Score by Product = 
CALCULATE(
    AVERAGE(order_reviews_dataset[review_score]),
    CROSSFILTER(orders_dataset[order_id], order_items_dataset[order_id], Both)
)

// ==========================================
// 3. LOGISTICS & SELLER PERFORMANCE METRICS
// ==========================================

// Average transit time in days from purchase to customer delivery
Avg Delivery Days = 
AVERAGEX(
    FILTER(orders_dataset, NOT(ISBLANK(orders_dataset[order_delivered_customer_date]))),
    DATEDIFF(orders_dataset[order_purchase_date], orders_dataset[order_delivered_customer_date], DAY)
)

// Bridges review scores back to order delivery timestamps
Avg Delivery Days by Review = 
CALCULATE(
    [Avg Delivery Days],
    CROSSFILTER(orders_dataset[order_id], order_reviews_dataset[order_id], Both)
)

// Total delivered orders arriving after the estimated delivery date
Late Orders = 
VAR DeliveredOrders = CALCULATE([Total Orders], NOT(ISBLANK(orders_dataset[order_delivered_customer_date])))
VAR OnTimeOrders = 
    CALCULATE(
        [Total Orders],
        NOT(ISBLANK(orders_dataset[order_delivered_customer_date])),
        orders_dataset[order_delivered_customer_date] <= orders_dataset[order_estimated_delivery_date]
    )
RETURN DeliveredOrders - OnTimeOrders

// Percentage of delivered orders arriving on or before the estimated date
On-Time Delivery Rate = 
VAR DeliveredOrders = CALCULATE([Total Orders], NOT(ISBLANK(orders_dataset[order_delivered_customer_date])))
VAR OnTimeOrders = 
    CALCULATE(
        [Total Orders],
        NOT(ISBLANK(orders_dataset[order_delivered_customer_date])),
        orders_dataset[order_delivered_customer_date] <= orders_dataset[order_estimated_delivery_date]
    )
RETURN DIVIDE(OnTimeOrders, DeliveredOrders, 0)

// Count of unique orders fulfilled per seller
Seller Total Orders = DISTINCTCOUNT(order_items_dataset[order_id])

// Bridges seller attributes to order reviews via bidirectional cross-filtering
Seller Avg Review Score = 
CALCULATE(
    AVERAGE(order_reviews_dataset[review_score]),
    CROSSFILTER(orders_dataset[order_id], order_items_dataset[order_id], Both)
)
```

</details>

---

## Repository Structure

```text
├── assets/
│   ├── page1_sales_overview.jpg        # Executive Sales Overview screenshot
│   ├── page2_customer.jpg    # Customer Retention & Review Sentiment screenshot
│   ├── page3_logistics.jpg    # Logistics Efficiency & Seller Operations screenshot
│   └── data_model.jpg         # Power BI Star Schema diagram
├── olist_ecommerce_dashboard.pbix
└── README.md
```

---

## Dataset & Tools

* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
* **Tools:** Power BI Desktop, DAX, Power Query (M)
