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

**Sample Output:**

| total_revenue | total_profit | profit_margin_pct |
|---|---|---|
| 500000 | 120000 | 24.00 |

**Explanation:** Measures revenue, profit, and business efficiency.

**Why It Matters:** Helps management evaluate profitability, pricing effectiveness, and overall financial performance.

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

**Sample Output:**

| month | revenue | prev_month | growth_pct |
|---|---|---|---|
| 2026-01 | 100000 | NULL | NULL |
| 2026-02 | 120000 | 100000 | 20.00 |

**Explanation:** Tracks growth trend.

**Why It Matters:** Helps identify whether business revenue is increasing or declining over time.

---

### ✅ KPI: Revenue Volatility (Standard Deviation)
```sql
SELECT 
DATE_FORMAT(order_date,'%Y-%m') month,
ROUND(STDDEV(amount),2) AS revenue_volatility
FROM orders
GROUP BY month;
```

**Sample Output:**

| month | revenue_volatility |
|---|---|
| 2026-01 | 1500.45 |
| 2026-02 | 4200.90 |

**Explanation:** Measures revenue fluctuations.

**Why It Matters:** High volatility may indicate unstable sales patterns, seasonal impact, or inconsistent customer demand.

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

**Sample Output:**

| month | revenue | moving_avg_3m |
|---|---|---|
| 2026-01 | 100000 | 100000 |
| 2026-02 | 120000 | 110000 |
| 2026-03 | 140000 | 120000 |

**Explanation:** Smooths trends for forecasting.

**Why It Matters:** Helps analysts remove short-term fluctuations and identify long-term sales trends.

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

**Sample Output:**

| customer_id | lifetime_value |
|---|---|
| C101 | 15000 |
| C102 | 22000 |

**Explanation:** Total value per customer.

**Why It Matters:** Helps identify high-value customers for retention and targeted marketing.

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

**Sample Output:**

| customer_type | customers |
|---|---|
| New | 120 |
| Repeat | 340 |

**Explanation:** Customer segmentation.

**Why It Matters:** Shows customer loyalty and repeat purchase behavior.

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

**Sample Output:**

| customer_id | total_spent | segment |
|---|---|---|
| C201 | 85000 | 1 |
| C305 | 76000 | 1 |

**Explanation:** Identifies high-value customers.

**Why It Matters:** Helps businesses focus retention efforts on premium customers driving major revenue.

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

**Sample Output:**

| churned_customers |
|---|
| 85 |

**Explanation:** Finds inactive customers.

**Why It Matters:** Helps identify customers at risk of leaving and supports retention campaigns.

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

**Sample Output:**

| product_id | inventory_turnover |
|---|---|
| P101 | 1.80 |
| P102 | 0.65 |

**Explanation:** Measures stock efficiency.

**Why It Matters:** Helps businesses identify fast-moving and slow-moving inventory.

---

### ✅ KPI: Demand Variability (Std Dev)
```sql
SELECT 
product_id,
ROUND(STDDEV(quantity),2) AS demand_std_dev
FROM orders
GROUP BY product_id;
```

**Sample Output:**

| product_id | demand_std_dev |
|---|---|
| P101 | 5.20 |
| P102 | 12.75 |

**Explanation:** Demand fluctuation.

**Why It Matters:** Helps forecast inventory needs and avoid stockouts or overstocking.

---

### ✅ KPI: Dead Stock
```sql
SELECT product_id
FROM inventory
WHERE product_id NOT IN (
SELECT DISTINCT product_id FROM orders
);
```

**Sample Output:**

| product_id |
|---|
| P500 |
| P701 |

**Explanation:** Unsold inventory.

**Why It Matters:** Helps identify products occupying warehouse space without generating revenue.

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

**Sample Output:**

| product_id | forecast_demand |
|---|---|
| P101 | 120.50 |
| P102 | 75.25 |

**Explanation:** Predicts future demand.

**Why It Matters:** Supports procurement and inventory planning decisions.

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

**Sample Output:**

| product_id | month | qty | prev_qty | trend |
|---|---|---|---|---|
| P101 | 2026-02 | 120 | 100 | Increasing |
| P101 | 2026-03 | 90 | 120 | Decreasing |

**Explanation:** Identifies demand trends.

**Why It Matters:** Helps businesses react early to changing customer demand patterns.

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

**Sample Output:**

| discount_flag | revenue | orders |
|---|---|---|
| Discount | 300000 | 420 |
| No Discount | 180000 | 250 |

**Explanation:** Measures promotion effectiveness.

**Why It Matters:** Helps evaluate whether discounts are increasing sales volume and revenue.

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

**Sample Output:**

| order_id | amount | z_score |
|---|---|---|
| O1001 | 25000 | 2.85 |
| O2040 | 30000 | 3.12 |

**Explanation:** Detects anomalies.

**Why It Matters:** Helps identify unusual spikes, fraud, bulk orders, or data quality issues.

---

# 🚀 FINAL INTERVIEW LINE

**“I built advanced KPI queries using SQL including growth rates, moving averages, standard deviation, and anomaly detection across sales, customer behavior, inventory, demand forecasting, and supply chain analytics.”**