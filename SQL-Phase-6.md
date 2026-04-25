# SQL Phase 6 — Real Data Analyst SQL (Business Reporting & BI)

This phase teaches how SQL is used in **real companies** for:

- KPI Reports  
- Monthly Trends  
- Top Customers  
- Retention Analysis  
- Cohort Basics  
- Revenue Reporting  
- Executive Dashboards  
- Ad-hoc Management Queries  

This is where interviewers feel:

> “Yes, this person has worked in real projects.”

---

# Sample Tables Used

## customers

| customer_id | customer_name | join_date |
|------------|--------------|----------|
| 1 | Ravi | 2024-01-10 |
| 2 | Neha | 2024-01-15 |
| 3 | Amit | 2024-02-01 |

---

## orders

| order_id | customer_id | order_date | amount |
|---------|------------|-----------|-------|
| 101 | 1 | 2024-01-20 | 500 |
| 102 | 2 | 2024-01-25 | 700 |
| 103 | 1 | 2024-02-10 | 300 |
| 104 | 3 | 2024-02-15 | 900 |
| 105 | 2 | 2024-03-05 | 400 |
| 106 | 1 | 2024-03-10 | 600 |

---

# PART 1 — KPI Reports

## What is KPI?

KPI = Key Performance Indicator

Common KPIs:

- Total Revenue  
- Total Orders  
- Total Customers  
- Avg Order Value  
- Repeat Customers  
- Monthly Growth %

---

## Query: Revenue, Orders, Customers

```sql
SELECT
SUM(amount) AS total_revenue,
COUNT(order_id) AS total_orders,
COUNT(DISTINCT customer_id) AS total_customers,
AVG(amount) AS avg_order_value
FROM orders;
```

---

## Output

| total_revenue | total_orders | total_customers | avg_order_value |
|--------------|-------------|----------------|----------------|
| 3400 | 6 | 3 | 566.67 |

---

# PART 2 — Monthly Trends

Used in MIS reports / dashboards.

---

## Query: Monthly Revenue Trend

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) AS revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
ORDER BY month;
```

---

## Output

| month | revenue |
|------|--------|
| 2024-01 | 1200 |
| 2024-02 | 1200 |
| 2024-03 | 1000 |

---

## Query: Monthly Orders Count

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
COUNT(*) AS total_orders
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m');
```

---

# PART 3 — Top Customers

Very common business request:

> Show top paying customers.

---

## Query

```sql
SELECT
c.customer_name,
SUM(o.amount) AS total_spent
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_name
ORDER BY total_spent DESC
LIMIT 5;
```

---

## Output

| customer_name | total_spent |
|--------------|------------|
| Ravi | 1400 |
| Neha | 1100 |
| Amit | 900 |

---

# PART 4 — Retention Analysis

## Meaning:

How many customers came back and purchased again?

---

## Query: Repeat Customers

```sql
SELECT
customer_id,
COUNT(order_id) AS total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(order_id) > 1;
```

---

## Output

| customer_id | total_orders |
|------------|-------------|
| 1 | 3 |
| 2 | 2 |

---

## Query: Retention %

```sql
SELECT
ROUND(
COUNT(DISTINCT CASE WHEN total_orders > 1 THEN customer_id END) * 100.0
/
COUNT(DISTINCT customer_id),2
) AS retention_pct
FROM
(
SELECT customer_id, COUNT(*) AS total_orders
FROM orders
GROUP BY customer_id
) x;
```

---

# PART 5 — Cohort Basics

## Meaning:

Group customers by join month and track future behavior.

---

## Example: Customers Joined Per Month

```sql
SELECT
DATE_FORMAT(join_date,'%Y-%m') AS cohort_month,
COUNT(*) AS new_customers
FROM customers
GROUP BY DATE_FORMAT(join_date,'%Y-%m');
```

---

## Output

| cohort_month | new_customers |
|-------------|--------------|
| 2024-01 | 2 |
| 2024-02 | 1 |

---

# PART 6 — Revenue Reporting

Used for finance teams.

---

## Query: Revenue by Customer

```sql
SELECT
customer_id,
SUM(amount) AS revenue
FROM orders
GROUP BY customer_id;
```

---

## Query: Revenue by Month

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m');
```

---

## Query: Highest Single Order

```sql
SELECT *
FROM orders
ORDER BY amount DESC
LIMIT 1;
```

---

# PART 7 — Executive Queries

Senior management often asks:

- Which month best performed?  
- Who are top 10 customers?  
- Revenue growth?  
- Any customer drop?  
- What % revenue from top clients?  

---

## Query: Best Revenue Month

```sql
SELECT
DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
ORDER BY revenue DESC
LIMIT 1;
```

---

## Query: Top Customer Contribution %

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
FROM cust
ORDER BY revenue DESC;
```

---

# PART 8 — Month Over Month Growth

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
revenue - LAG(revenue) OVER(ORDER BY month) AS growth
FROM monthly;
```

---

# PART 9 — Real BI Dashboard SQL Flow

Usually process is:

1. SQL pulls cleaned data from tables  
2. SQL creates KPI views  
3. Power BI / Tableau connects  
4. Dashboards refresh daily  
5. Leadership reviews metrics  

---

# PART 10 — Interview Questions

## Q1 What reports did you create in SQL?

- KPI reports  
- Revenue reports  
- Monthly trends  
- Customer retention  
- Top customer reports  
- Ad-hoc business queries  

---

## Q2 How did you help management?

By providing accurate SQL reports for revenue, growth, customer behavior, and trends.

---

## Q3 Why use SQL before Power BI?

SQL reduces raw data into business-ready datasets.

---

# Real Project Practice Tasks

## Practice 1

Find top 3 customers by revenue.

## Practice 2

Find repeat customer count.

## Practice 3

Find monthly growth.

## Practice 4

Find average order value by month.

## Practice 5

Find revenue contribution by customer.

---

# What To Master Deeply

- GROUP BY  
- JOIN  
- CASE WHEN  
- CTE  
- Window Functions  
- DATE Functions  
- Aggregations  
- KPI Logic  

---

# Next Best Phase

## Phase 7 — SQL Interview Masterclass

Includes:

- 100 Most Asked SQL Interview Questions  
- Scenario Based SQL  
- 8 Years Experience SQL Questions  
- Data Analyst SQL Answers  
- Real Project Explanations