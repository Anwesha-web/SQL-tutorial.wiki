# KPI Queries in SQL (Data Analyst Tutorial)

## What is KPI?

KPI = **Key Performance Indicator**

Used by management to measure business performance.

Examples:

- Total Revenue  
- Total Orders  
- Total Customers  
- Avg Order Value  
- Growth %  
- Repeat Customers  
- Conversion Rate  
- Profit Margin  

---

# Sample Table: orders

| order_id | customer_id | order_date | region | amount | profit |
|---------|------------|-----------|-------|-------|-------|
| 101 | 1 | 2024-01-10 | East | 500 | 80 |
| 102 | 2 | 2024-01-12 | West | 700 | 120 |
| 103 | 1 | 2024-02-05 | East | 300 | 50 |
| 104 | 3 | 2024-02-10 | North | 900 | 200 |
| 105 | 2 | 2024-03-02 | West | 400 | 70 |
| 106 | 1 | 2024-03-15 | East | 600 | 100 |

---

# 1. Total Revenue KPI

```sql
SELECT SUM(amount) AS total_revenue
FROM orders;
```

Output:

| total_revenue |
|--------------|
| 3400 |

---

# 2. Total Orders KPI

```sql
SELECT COUNT(*) AS total_orders
FROM orders;
```

Output:

| total_orders |
|-------------|
| 6 |

---

# 3. Total Unique Customers KPI

```sql
SELECT COUNT(DISTINCT customer_id) AS total_customers
FROM orders;
```

Output:

| total_customers |
|----------------|
| 3 |

---

# 4. Average Order Value KPI

```sql
SELECT ROUND(AVG(amount),2) AS avg_order_value
FROM orders;
```

Output:

| avg_order_value |
|----------------|
| 566.67 |

---

# 5. Total Profit KPI

```sql
SELECT SUM(profit) AS total_profit
FROM orders;
```

---

# 6. Profit Margin %

Formula:

```text
Profit / Revenue * 100
```

```sql
SELECT
ROUND(SUM(profit) * 100.0 / SUM(amount),2) AS profit_margin_pct
FROM orders;
```

---

# 7. Revenue by Region KPI

```sql
SELECT region,
SUM(amount) AS revenue
FROM orders
GROUP BY region
ORDER BY revenue DESC;
```

Output:

| region | revenue |
|-------|--------|
| East | 1400 |
| West | 1100 |
| North | 900 |

---

# 8. Monthly Revenue KPI

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) AS revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
ORDER BY month;
```

---

# 9. Monthly Growth KPI

```sql
WITH monthly AS
(
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) AS revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
)

SELECT
month,
revenue,
LAG(revenue) OVER(ORDER BY month) AS prev_month,
revenue - LAG(revenue) OVER(ORDER BY month) AS growth
FROM monthly;
```

---

# 10. Top Customer KPI

```sql
SELECT customer_id,
SUM(amount) AS total_spent
FROM orders
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 1;
```

---

# 11. Repeat Customers KPI

Customers who purchased more than once.

```sql
SELECT COUNT(*) AS repeat_customers
FROM
(
SELECT customer_id
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1
) x;
```

---

# 12. Customer Retention %

```sql
SELECT
ROUND(
COUNT(DISTINCT CASE WHEN total_orders > 1 THEN customer_id END)
* 100.0 /
COUNT(*),2
) AS retention_pct
FROM
(
SELECT customer_id,
COUNT(*) total_orders
FROM orders
GROUP BY customer_id
) x;
```

---

# 13. Highest Order Value KPI

```sql
SELECT MAX(amount) AS highest_order
FROM orders;
```

---

# 14. Lowest Order Value KPI

```sql
SELECT MIN(amount) AS lowest_order
FROM orders;
```

---

# 15. Orders Per Customer KPI

```sql
SELECT customer_id,
COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id;
```

---

# 16. Revenue Contribution %

Which customer contributes most revenue.

```sql
WITH cust AS
(
SELECT customer_id,
SUM(amount) revenue
FROM orders
GROUP BY customer_id
)

SELECT
customer_id,
revenue,
ROUND(revenue * 100.0 / SUM(revenue) OVER(),2) AS contribution_pct
FROM cust;
```

---

# 17. Daily Orders KPI

```sql
SELECT order_date,
COUNT(*) AS total_orders
FROM orders
GROUP BY order_date;
```

---

# 18. Executive Summary Query

```sql
SELECT
SUM(amount) AS revenue,
SUM(profit) AS profit,
COUNT(*) AS orders,
COUNT(DISTINCT customer_id) AS customers,
ROUND(AVG(amount),2) AS avg_order_value
FROM orders;
```

---

# Added Practice Answers

# 19. Find Top 3 Regions by Revenue

```sql
SELECT
region,
SUM(amount) AS revenue
FROM orders
GROUP BY region
ORDER BY revenue DESC
LIMIT 3;
```

Output:

| region | revenue |
|-------|--------|
| East | 1400 |
| West | 1100 |
| North | 900 |

---

# 20. Find Monthly Profit

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(profit) AS total_profit
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
ORDER BY month;
```

Output:

| month | total_profit |
|------|-------------|
| 2024-01 | 200 |
| 2024-02 | 250 |
| 2024-03 | 170 |

---

# 21. Find Customer with Max Orders

```sql
SELECT
customer_id,
COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
ORDER BY total_orders DESC
LIMIT 1;
```

Output:

| customer_id | total_orders |
|------------|-------------|
| 1 | 3 |

---

# 22. Find Avg Revenue Per Customer

```sql
SELECT
ROUND(
SUM(amount) * 1.0 /
COUNT(DISTINCT customer_id),2
) AS avg_revenue_per_customer
FROM orders;
```

Output:

| avg_revenue_per_customer |
|-------------------------|
| 1133.33 |

---

# 23. Find Growth % Month-over-Month

```sql
WITH monthly AS
(
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
)

SELECT
month,
revenue,
LAG(revenue) OVER(ORDER BY month) AS prev_month,
ROUND(
(revenue - LAG(revenue) OVER(ORDER BY month))
* 100.0 /
LAG(revenue) OVER(ORDER BY month),2
) AS growth_pct
FROM monthly;
```

Output:

| month | revenue | prev_month | growth_pct |
|------|--------|-----------|-----------|
| 2024-01 | 1200 | NULL | NULL |
| 2024-02 | 1200 | 1200 | 0.00 |
| 2024-03 | 1000 | 1200 | -16.67 |

---

# Real Dashboard KPIs Used in Power BI

- Revenue  
- Profit  
- Margin %  
- Orders  
- Customers  
- Repeat Rate  
- Monthly Growth  
- Top Regions  
- Top Products  

---

# Interview Questions

## Q1 What KPIs have you built in SQL?

Revenue, orders, customers, margin %, growth %, retention, top customer contribution.

## Q2 Why use SQL for KPIs?

SQL aggregates raw transactional data into business metrics.

## Q3 SQL or Power BI for KPI?

SQL prepares data, Power BI visualizes KPI.

---

# Must Master for Analyst Jobs

- SUM  
- COUNT  
- DISTINCT  
- AVG  
- GROUP BY  
- CASE WHEN  
- CTE  
- LAG  
- WINDOW FUNCTIONS