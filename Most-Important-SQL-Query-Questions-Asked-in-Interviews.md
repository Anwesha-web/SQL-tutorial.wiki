# Most Important SQL Query Questions Asked in Interviews

These are the **most frequently asked practical SQL query questions** for:

- Data Analyst  
- Business Analyst  
- BI Analyst  
- SQL Developer  
- Reporting Roles  

Focus on solving these confidently.

---

# 1. Find Duplicate Records

## Question:
Find duplicate emails.

```sql
SELECT email, COUNT(*) AS cnt
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

---

# 2. Remove Duplicates (Keep One)

```sql
WITH cte AS
(
SELECT *,
ROW_NUMBER() OVER(PARTITION BY email ORDER BY id) rn
FROM customers
)

DELETE FROM cte
WHERE rn > 1;
```

---

# 3. Second Highest Salary

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary <
(
SELECT MAX(salary)
FROM employees
);
```

---

# 4. Nth Highest Salary

```sql
SELECT salary
FROM
(
SELECT salary,
DENSE_RANK() OVER(ORDER BY salary DESC) rnk
FROM employees
) x
WHERE rnk = 3;
```

---

# 5. Employees Earning Above Average Salary

```sql
SELECT name, salary
FROM employees
WHERE salary >
(
SELECT AVG(salary)
FROM employees
);
```

---

# 6. Top 5 Highest Paid Employees

```sql
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 5;
```

---

# 7. Department Wise Highest Salary

```sql
SELECT dept, MAX(salary) AS highest_salary
FROM employees
GROUP BY dept;
```

---

# 8. Top Employee in Each Department

```sql
WITH ranked AS
(
SELECT name,
dept,
salary,
ROW_NUMBER() OVER
(
PARTITION BY dept
ORDER BY salary DESC
) rn
FROM employees
)

SELECT *
FROM ranked
WHERE rn = 1;
```

---

# 9. Count Employees in Each Department

```sql
SELECT dept, COUNT(*) AS total_employees
FROM employees
GROUP BY dept;
```

---

# 10. Find Records Present in One Table Not Another

```sql
SELECT c.customer_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;
```

---

# 11. Inner Join Example

```sql
SELECT c.customer_name, o.order_id
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id;
```

---

# 12. Left Join Example

```sql
SELECT c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;
```

---

# 13. Monthly Sales Report

```sql
SELECT DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) AS revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m');
```

---

# 14. Running Total

```sql
SELECT order_date,
amount,
SUM(amount) OVER(ORDER BY order_date) AS running_total
FROM orders;
```

---

# 15. Previous Row Value

```sql
SELECT order_date,
amount,
LAG(amount) OVER(ORDER BY order_date) AS prev_amount
FROM orders;
```

---

# 16. Month Over Month Growth

```sql
WITH monthly AS
(
SELECT DATE_FORMAT(order_date,'%Y-%m') AS month,
SUM(amount) revenue
FROM orders
GROUP BY DATE_FORMAT(order_date,'%Y-%m')
)

SELECT month,
revenue,
revenue - LAG(revenue) OVER(ORDER BY month) AS growth
FROM monthly;
```

---

# 17. Customer Wise Total Revenue

```sql
SELECT customer_id,
SUM(amount) AS total_revenue
FROM orders
GROUP BY customer_id;
```

---

# 18. Top 3 Customers by Revenue

```sql
SELECT customer_id,
SUM(amount) total_revenue
FROM orders
GROUP BY customer_id
ORDER BY total_revenue DESC
LIMIT 3;
```

---

# 19. Find Customers with More Than 1 Order

```sql
SELECT customer_id,
COUNT(*) total_orders
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

---

# 20. Total Revenue KPI

```sql
SELECT SUM(amount) AS total_revenue
FROM orders;
```

---

# 21. Average Order Value

```sql
SELECT AVG(amount) AS avg_order_value
FROM orders;
```

---

# 22. Rank Employees by Salary

```sql
SELECT name,
salary,
RANK() OVER(ORDER BY salary DESC) rnk
FROM employees;
```

---

# 23. Row Number

```sql
SELECT name,
ROW_NUMBER() OVER(ORDER BY id) rn
FROM employees;
```

---

# 24. Customers Joined This Month

```sql
SELECT *
FROM customers
WHERE MONTH(join_date) = MONTH(CURDATE())
AND YEAR(join_date) = YEAR(CURDATE());
```

---

# 25. Records Between Dates

```sql
SELECT *
FROM orders
WHERE order_date BETWEEN '2024-01-01' AND '2024-03-31';
```

---

# 26. Null Values

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

---

# 27. Replace Null with Value

```sql
SELECT name,
COALESCE(bonus,0) AS bonus
FROM employees;
```

---

# 28. Case When Example

```sql
SELECT name,
salary,
CASE
WHEN salary >= 70000 THEN 'High'
WHEN salary >= 50000 THEN 'Medium'
ELSE 'Low'
END AS salary_band
FROM employees;
```

---

# 29. Find Odd / Even IDs

```sql
SELECT *
FROM employees
WHERE id % 2 = 0;
```

---

# 30. How Many Orders Per Day

```sql
SELECT order_date,
COUNT(*) total_orders
FROM orders
GROUP BY order_date;
```

---

# Most Important Topics Interviewers Target

- Joins  
- Group By  
- Having  
- Subquery  
- CTE  
- Window Functions  
- Date Queries  
- Duplicate Removal  
- Ranking  
- KPIs / Reporting Queries  

---

# For 8+ Years Experience They Also Ask

- Optimize slow query  
- Difference WHERE vs HAVING  
- Index usage  
- Explain joins with scenarios  
- CTE vs Temp Table  
- Rank vs Dense Rank  
- How to handle millions of rows  
- Build monthly dashboard query  

---

# Best Practice Tip

Don’t just memorize. Practice writing queries from scratch.

---

# Next Best Request

## Top 50 Scenario-Based SQL Interview Questions with Answers

or

## SQL Queries Asked in Data Analyst Interviews (Real Companies)

or

## Advanced SQL Queries for 8 Years Experience