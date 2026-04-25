# SQL Phase 5 — Advanced SQL From Scratch (Step-by-Step)

This phase is where SQL becomes **professional-level**.  
Used heavily in:

- Data Analyst roles  
- BI Reporting  
- Dashboards  
- Banking / Finance reports  
- Interview questions  
- Real company analytics  

We will learn slowly from scratch:

1. Subqueries  
2. CTE  
3. Window Functions  
4. OVER()  
5. ROW_NUMBER / RANK  
6. PARTITION BY  
7. LAG / LEAD  
8. Running Total  
9. Real Scenarios  

---

# Sample Table We’ll Use

## employees

| emp_id | name  | dept | salary |
|-------|------|------|--------|
| 1 | Ravi | IT | 50000 |
| 2 | Neha | HR | 60000 |
| 3 | Amit | IT | 70000 |
| 4 | Kiran | HR | 55000 |
| 5 | Sonia | IT | 65000 |

---

# PART 1 — Subquery (Query Inside Query)

## What is Subquery?

A query written inside another query.

Used when:

> One query result is needed by another query.

---

## Example 1: Find employees earning above average salary

### Step 1: Find average salary

```sql
SELECT AVG(salary)
FROM employees;
```

Result:

```text
60000
```

### Step 2: Use result to filter employees

```sql
SELECT name, salary
FROM employees
WHERE salary > 60000;
```

### Combined as Subquery

```sql
SELECT name, salary
FROM employees
WHERE salary >
(
   SELECT AVG(salary)
   FROM employees
);
```

Output:

| name | salary |
|------|--------|
| Amit | 70000 |
| Sonia | 65000 |

---

## Example 2: Highest salary employee

```sql
SELECT name, salary
FROM employees
WHERE salary =
(
   SELECT MAX(salary)
   FROM employees
);
```

---

# PART 2 — CTE (Common Table Expression)

## What is CTE?

Temporary named result set.

Think:

> First make mini table, then use it.

---

## Syntax

```sql
WITH temp_name AS
(
   query
)
SELECT * FROM temp_name;
```

---

## Example: Department total salary

```sql
WITH dept_totals AS
(
   SELECT dept,
          SUM(salary) AS total_salary
   FROM employees
   GROUP BY dept
)

SELECT *
FROM dept_totals;
```

Output:

| dept | total_salary |
|------|-------------|
| IT | 185000 |
| HR | 115000 |

---

## Example: Only departments above 120000

```sql
WITH dept_totals AS
(
   SELECT dept,
          SUM(salary) AS total_salary
   FROM employees
   GROUP BY dept
)

SELECT *
FROM dept_totals
WHERE total_salary > 120000;
```

Output:

| dept | total_salary |
|------|-------------|
| IT | 185000 |

---

# PART 3 — Window Functions

Used when you want calculations **without losing rows**.

---

# PART 4 — OVER()

## Meaning:

> Calculate across rows but keep original rows.

---

## Example: Show each employee + company total salary

```sql
SELECT name,
       salary,
       SUM(salary) OVER() AS company_total
FROM employees;
```

Output:

| name | salary | company_total |
|------|--------|--------------|
| Ravi | 50000 | 300000 |
| Neha | 60000 | 300000 |
| Amit | 70000 | 300000 |
| Kiran | 55000 | 300000 |
| Sonia | 65000 | 300000 |

---

## Example: Salary % of company total

```sql
SELECT name,
       salary,
       ROUND(salary * 100.0 / SUM(salary) OVER(),2) AS pct
FROM employees;
```

---

# PART 5 — PARTITION BY

## Meaning:

Split rows into groups, then calculate.

---

## Example: Show employee + department total

```sql
SELECT name,
       dept,
       salary,
       SUM(salary) OVER(PARTITION BY dept) AS dept_total
FROM employees;
```

Output:

| name | dept | salary | dept_total |
|------|------|--------|-----------|
| Ravi | IT | 50000 | 185000 |
| Amit | IT | 70000 | 185000 |
| Sonia | IT | 65000 | 185000 |
| Neha | HR | 60000 | 115000 |
| Kiran | HR | 55000 | 115000 |

---

# PART 6 — ROW_NUMBER()

Gives serial number.

```sql
SELECT name,
       salary,
       ROW_NUMBER() OVER(ORDER BY salary DESC) AS rn
FROM employees;
```

Output:

| name | salary | rn |
|------|--------|----|
| Amit | 70000 | 1 |
| Sonia | 65000 | 2 |
| Neha | 60000 | 3 |
| Kiran | 55000 | 4 |
| Ravi | 50000 | 5 |

---

# PART 7 — Rank Inside Department

```sql
SELECT name,
       dept,
       salary,
       ROW_NUMBER() OVER
       (
         PARTITION BY dept
         ORDER BY salary DESC
       ) AS dept_rank
FROM employees;
```

Output:

| name | dept | salary | dept_rank |
|------|------|--------|----------|
| Amit | IT | 70000 | 1 |
| Sonia | IT | 65000 | 2 |
| Ravi | IT | 50000 | 3 |
| Neha | HR | 60000 | 1 |
| Kiran | HR | 55000 | 2 |

---

# PART 8 — RANK vs DENSE_RANK

If salaries tie:

## RANK()

1,2,2,4

## DENSE_RANK()

1,2,2,3

```sql
SELECT name,
       salary,
       RANK() OVER(ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER(ORDER BY salary DESC) AS drnk
FROM employees;
```

---

# PART 9 — LAG()

Gets previous row value.

## monthly_sales

| month | sales |
|------|------|
| Jan | 100 |
| Feb | 150 |
| Mar | 130 |

```sql
SELECT month,
       sales,
       LAG(sales) OVER(ORDER BY month) AS prev_sales
FROM monthly_sales;
```

Output:

| month | sales | prev_sales |
|------|------|-----------|
| Jan | 100 | NULL |
| Feb | 150 | 100 |
| Mar | 130 | 150 |

---

# PART 10 — LEAD()

Gets next row value.

```sql
SELECT month,
       sales,
       LEAD(sales) OVER(ORDER BY month) AS next_sales
FROM monthly_sales;
```

---

# PART 11 — Running Total

```sql
SELECT month,
       sales,
       SUM(sales) OVER(ORDER BY month) AS running_total
FROM monthly_sales;
```

Output:

| month | sales | running_total |
|------|------|--------------|
| Jan | 100 | 100 |
| Feb | 150 | 250 |
| Mar | 130 | 380 |

---

# Real Analyst Scenario

## Top Employee in Each Department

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
          ) AS rn
   FROM employees
)

SELECT *
FROM ranked
WHERE rn = 1;
```

---

# Interview Questions

## Why use OVER()?

Keeps row details and adds calculations.

## Why CTE?

Makes complex query readable.

## ROW_NUMBER vs RANK?

ROW_NUMBER always unique.  
RANK handles ties.

---

# What to Practice Deeply

- CTE  
- OVER()  
- PARTITION BY  
- ROW_NUMBER  
- LAG / LEAD  
- Running totals