# SQL Window Functions — Complete Guide to `OVER()` + `PARTITION BY` + `ORDER BY`

## Base Table: Employees

| emp_id | name  | dept | salary |
|-------:|-------|------|-------:|
| 1 | Ravi  | IT | 60000 |
| 2 | Neha  | IT | 40000 |
| 3 | John  | IT | 55000 |
| 4 | Amit  | HR | 45000 |
| 5 | Pooja | HR | 35000 |
| 6 | Sara  | HR | 50000 |

---

# 1. `OVER()` Only = Whole Table Window

```sql
SELECT name,
       salary,
       AVG(salary) OVER() AS company_avg
FROM employees;
```

Every row gets company average.

---

# 2. `PARTITION BY` Only = Group Window

```sql
SELECT name,
       dept,
       salary,
       AVG(salary) OVER(PARTITION BY dept) AS dept_avg
FROM employees;
```

Each department gets its own average.

---

# 3. `ORDER BY` Only = Ordered Whole Table

```sql
SELECT name,
       salary,
       SUM(salary) OVER(ORDER BY salary) AS running_total
FROM employees;
```

## Output Idea

| name | salary | running_total |
|------|-------:|--------------:|
| Pooja | 35000 | 35000 |
| Neha | 40000 | 75000 |
| Amit | 45000 | 120000 |
| Sara | 50000 | 170000 |

Rows are ordered and cumulative sum is calculated.

---

# 4. `PARTITION BY + ORDER BY` Combined (Most Important)

```sql
SELECT name,
       dept,
       salary,
       SUM(salary) OVER(
           PARTITION BY dept
           ORDER BY salary
       ) AS dept_running_total
FROM employees;
```

## What Happens?

First SQL creates groups:

- IT group
- HR group

Then inside each group, sorts by salary.

Then running total starts separately in each group.

## Output

| name | dept | salary | dept_running_total |
|------|------|-------:|-------------------:|
| Neha | IT | 40000 | 40000 |
| John | IT | 55000 | 95000 |
| Ravi | IT | 60000 | 155000 |
| Pooja | HR | 35000 | 35000 |
| Amit | HR | 45000 | 80000 |
| Sara | HR | 50000 | 130000 |

---

# 5. Ranking Within Department

```sql
SELECT name,
       dept,
       salary,
       ROW_NUMBER() OVER(
           PARTITION BY dept
           ORDER BY salary DESC
       ) AS rn
FROM employees;
```

Highest salary in each department gets rank 1.

---

# 6. `RANK()` vs `ROW_NUMBER()`

If two employees have same salary:

```sql
RANK() OVER(
    PARTITION BY dept
    ORDER BY salary DESC
)
```

Ties get same rank.

```sql
ROW_NUMBER() OVER(
    PARTITION BY dept
    ORDER BY salary DESC
)
```

Always unique sequence.

---

# 7. Previous Salary in Same Department

```sql
SELECT name,
       dept,
       salary,
       LAG(salary) OVER(
           PARTITION BY dept
           ORDER BY salary
       ) AS prev_salary
FROM employees;
```

Within each department, bring previous row salary.

---

# 8. Next Salary in Same Department

```sql
LEAD(salary) OVER(
    PARTITION BY dept
    ORDER BY salary
)
```

Shows next salary value.

---

# 9. Cumulative Average Per Department

```sql
SELECT name,
       dept,
       salary,
       AVG(salary) OVER(
           PARTITION BY dept
           ORDER BY salary
       ) AS running_avg
FROM employees;
```

Average grows row by row inside department.

---

# 10. Compare Salary with Department Highest

```sql
SELECT name,
       dept,
       salary,
       MAX(salary) OVER(PARTITION BY dept) AS dept_max,
       MAX(salary) OVER(PARTITION BY dept) - salary AS gap
FROM employees;
```

Shows how far employee is from top salary in department.

---

# How SQL Reads Combined Clause

```sql
OVER(
    PARTITION BY dept
    ORDER BY salary
)
```

Means:

1. Split rows into departments  
2. Sort rows inside each department  
3. Apply function row by row  

---

# Golden Memory Trick

```text
OVER() = whole table
PARTITION BY = separate groups
ORDER BY = sequence inside group
```

Combined:

```text
PARTITION BY + ORDER BY
= grouped sequence analytics
```

---

# Most Common Interview Use Cases

## Top 3 Employees Per Department

```sql
ROW_NUMBER() OVER(
    PARTITION BY dept
    ORDER BY salary DESC
)
```

## Running Sales by Region

```sql
SUM(sales) OVER(
    PARTITION BY region
    ORDER BY month
)
```

## Previous Month Revenue

```sql
LAG(revenue) OVER(
    PARTITION BY region
    ORDER BY month
)
```

---

# Final Summary

```text
GROUP BY = collapse rows
OVER() = keep rows
PARTITION BY = group internally
ORDER BY = sequence rows
```

Most powerful combo:

```sql
FUNCTION() OVER(
    PARTITION BY ...
    ORDER BY ...
)
```