# 📊 KPI Queries in SQL (Retail / E-commerce + FMCG)

---

## 🧾 Overview
Advanced KPI queries using:
- Standard Deviation
- Moving Average
- Growth Rates
- Trend Analysis
- Forecasting
- Percentile Segmentation

---

# 🛒 RETAIL / E-COMMERCE KPI QUERIES

---

## 🔹 1. SALES ANALYTICS

### ✅ KPI: Total Revenue, Profit & Margin
```sql
SELECT 
SUM(o.amount) AS total_revenue,
SUM(o.amount - (p.cost * o.quantity)) AS total_profit,
ROUND(SUM(o.amount - (p.cost * o.quantity)) * 100.0 / SUM(o.amount),2) AS profit_margin_pct
FROM orders o
JOIN products p ON o.product_id = p.product_id;
```
**Explanation:** Measures revenue, profit, and business efficiency.

---

### ✅ KPI: Month-over-Month Growth %
```sql
WITH monthly AS (
SELECT DATE_FORMAT(order_date,'%Y-%m') month,
SUM(amount) revenue
FROM orders
GROUP BY month
)

SELECT 
month,
revenue,
LAG(revenue) OVER(ORDER BY month) prev_month,
ROUND((revenue - prev_month) * 100.0 / prev_month,2) AS growth_pct
FROM monthly;
```
**Explanation:** Tracks growth trend.

---

### ✅ KPI: Revenue Volatility (Standard Deviation)
```sql
SELECT 
DATE_FORMAT(order_date,'%Y-%m') month,
ROUND(STDDEV(amount),2) AS revenue_volatility
FROM orders
GROUP BY month;
```
**Explanation:** Measures revenue fluctuations.

---

### ✅ KPI: 3-Month Moving Average Revenue
```sql
WITH monthly AS (
SELECT DATE_FORMAT(order_date,'%Y-%m') month,
SUM(amount) revenue
FROM orders
GROUP BY month
)

SELECT 
month,
revenue,
ROUND(AVG(revenue) OVER(ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW),2) AS moving_avg_3m
FROM monthly;
```
**Explanation:** Smooths trends for forecasting.

---

## 🔹 2. CUSTOMER BEHAVIOR ANALYSIS

### ✅ KPI: Customer Lifetime Value (CLV)
```sql
SELECT 
customer_id,
SUM(amount) AS lifetime_value
FROM orders
GROUP BY customer_id;
```
**Explanation:** Total value per customer.

---

### ✅ KPI: Repeat vs New Customers
```sql
SELECT 
CASE WHEN order_count = 1 THEN 'New' ELSE 'Repeat' END AS customer_type,
COUNT(*) customers
FROM (
SELECT customer_id, COUNT(*) order_count
FROM orders
GROUP BY customer_id
) t
GROUP BY customer_type;
```
**Explanation:** Customer segmentation.

---

### ✅ KPI: Top 10% Customers (Percentile)
```sql
SELECT *
FROM (
SELECT 
customer_id,
SUM(amount) total_spent,
NTILE(10) OVER(ORDER BY SUM(amount) DESC) AS segment
FROM orders
GROUP BY customer_id
) t
WHERE segment = 1;
```
**Explanation:** Identifies high-value customers.

---

### ✅ KPI: Customer Churn Indicator
```sql
SELECT COUNT(*) churned_customers
FROM (
SELECT customer_id, MAX(order_date) last_order
FROM orders
GROUP BY customer_id
) t
WHERE last_order < DATE_SUB(CURDATE(), INTERVAL 90 DAY);
```
**Explanation:** Finds inactive customers.

---

## 🔹 3. INVENTORY ANALYSIS

### ✅ KPI: Inventory Turnover
```sql
SELECT 
o.product_id,
ROUND(SUM(o.quantity) / AVG(i.stock_qty),2) AS inventory_turnover
FROM orders o
JOIN inventory i ON o.product_id = i.product_id
GROUP BY o.product_id;
```
**Explanation:** Measures stock efficiency.

---

### ✅ KPI: Demand Variability (Std Dev)
```sql
SELECT 
product_id,
ROUND(STDDEV(quantity),2) AS demand_std_dev
FROM orders
GROUP BY product_id;
```
**Explanation:** Demand fluctuation.

---

### ✅ KPI: Dead Stock
```sql
SELECT product_id
FROM inventory
WHERE product_id NOT IN (
SELECT DISTINCT product_id FROM orders
);
```
**Explanation:** Unsold inventory.

---

## 🔹 4. DEMAND FORECASTING

### ✅ KPI: Moving Average Demand Forecast
```sql
WITH monthly AS (
SELECT 
product_id,
DATE_FORMAT(order_date,'%Y-%m') month,
SUM(quantity) qty
FROM orders
GROUP BY product_id, month
)

SELECT 
product_id,
ROUND(AVG(qty),2) AS forecast_demand
FROM monthly
GROUP BY product_id;
```
**Explanation:** Predicts future demand.

---

### ✅ KPI: Demand Trend Detection
```sql
WITH demand AS (
SELECT 
product_id,
DATE_FORMAT(order_date,'%Y-%m') month,
SUM(quantity) qty
FROM orders
GROUP BY product_id, month
)

SELECT 
product_id,
month,
qty,
LAG(qty) OVER(PARTITION BY product_id ORDER BY month) prev_qty,
CASE 
WHEN qty > prev_qty THEN 'Increasing'
WHEN qty < prev_qty THEN 'Decreasing'
ELSE 'Stable'
END AS trend
FROM demand;
```
**Explanation:** Identifies demand trends.

---

## 🔹 5. PRICING & PROMOTION ANALYSIS

### ✅ KPI: Discount Impact
```sql
SELECT 
CASE WHEN discount > 0 THEN 'Discount' ELSE 'No Discount' END AS discount_flag,
SUM(amount) revenue,
COUNT(*) orders
FROM orders
GROUP BY discount_flag;
```
**Explanation:** Measures promotion effectiveness.

---

### ✅ KPI: Abnormal Sales Detection (Z-Score)
```sql
WITH stats AS (
SELECT AVG(amount) avg_val, STDDEV(amount) std_val FROM orders
)

SELECT 
o.order_id,
o.amount,
ROUND((o.amount - s.avg_val)/s.std_val,2) AS z_score
FROM orders o
CROSS JOIN stats s
WHERE ABS((o.amount - s.avg_val)/s.std_val) > 2;
```
**Explanation:** Detects anomalies.

---

# 🏭 FMCG KPI QUERIES

---

## 🔹 6. SUPPLY CHAIN ANALYTICS

### ✅ KPI: On-Time Delivery %
```sql
SELECT 
ROUND(
COUNT(CASE WHEN delivery_date <= ship_date + INTERVAL 3 DAY THEN 1 END) 
* 100.0 / COUNT(*),2
) AS on_time_delivery_pct
FROM shipments;
```
**Explanation:** Delivery performance.

---

### ✅ KPI: Average Delivery Time
```sql
SELECT 
AVG(DATEDIFF(delivery_date, ship_date)) AS avg_delivery_days
FROM shipments;
```
**Explanation:** Delivery speed.

---

## 🔹 7. DEMAND PLANNING

### ✅ KPI: Demand Variability
```sql
SELECT 
product_id,
STDDEV(quantity) AS demand_variability
FROM orders
GROUP BY product_id;
```

---

### ✅ KPI: Coefficient of Variation
```sql
SELECT 
product_id,
ROUND(STDDEV(quantity)/AVG(quantity),2) AS coeff_variation
FROM orders
GROUP BY product_id;
```
**Explanation:** Demand stability.

---

## 🔹 8. CATEGORY PERFORMANCE

### ✅ KPI: Revenue by Category
```sql
SELECT 
p.category,
SUM(o.amount) revenue
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category;
```

---

### ✅ KPI: Category Contribution %
```sql
WITH cat AS (
SELECT p.category, SUM(o.amount) revenue
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category
)

SELECT 
category,
revenue,
ROUND(revenue * 100.0 / SUM(revenue) OVER(),2) contribution_pct
FROM cat;
```

---

### ✅ KPI: Category Profitability
```sql
SELECT 
p.category,
SUM(o.amount - (p.cost * o.quantity)) AS profit
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.category;
```

---

# 🚀 FINAL INTERVIEW LINE

**“I built advanced KPI queries using SQL including growth rates, moving averages, standard deviation, and anomaly detection across sales, customer behavior, inventory, demand forecasting, and supply chain analytics.”**