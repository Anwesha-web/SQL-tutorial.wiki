# SQL `ROW_NUMBER()` vs `RANK()` — Clear Difference

Both are **window functions** used for ranking rows.

They usually use:

```sql
ROW_NUMBER() OVER(ORDER BY ...)
RANK()       OVER(ORDER BY ...)
```

The main difference appears when there are **ties** (same values).

---

# Base Table: Employees

| name  | salary |
|-------|-------:|
| Ravi  | 60000 |
| John  | 55000 |
| Amit  | 55000 |
| Neha  | 40000 |
| Pooja | 35000 |

Notice:

- John = 55000  
- Amit = 55000  

Same salary = tie.

---

# 1. `ROW_NUMBER()`

```sql
SELECT name,
       salary,
       ROW_NUMBER() OVER(ORDER BY salary DESC) AS rn
FROM employees;
```

## Output

| name  | salary | rn |
|-------|-------:|---:|
| Ravi  | 60000 | 1 |
| John  | 55000 | 2 |
| Amit  | 55000 | 3 |
| Neha  | 40000 | 4 |
| Pooja | 35000 | 5 |

## Meaning

`ROW_NUMBER()` gives a **unique serial number** to every row.

Even if values are tied:

- John gets 2  
- Amit gets 3  

No tie handling.

---

# 2. `RANK()`

```sql
SELECT name,
       salary,
       RANK() OVER(ORDER BY salary DESC) AS rnk
FROM employees;
```

## Output

| name  | salary | rnk |
|-------|-------:|----:|
| Ravi  | 60000 | 1 |
| John  | 55000 | 2 |
| Amit  | 55000 | 2 |
| Neha  | 40000 | 4 |
| Pooja | 35000 | 5 |

## Meaning

Same values get same rank.

- John = rank 2  
- Amit = rank 2  

Then next rank skips 3 and becomes 4.

---

# Side-by-Side Difference

| name | salary | ROW_NUMBER | RANK |
|------|-------:|-----------:|-----:|
| Ravi | 60000 | 1 | 1 |
| John | 55000 | 2 | 2 |
| Amit | 55000 | 3 | 2 |
| Neha | 40000 | 4 | 4 |
| Pooja | 35000 | 5 | 5 |

---

# Easy Memory Trick

## `ROW_NUMBER()`

Like roll numbers in class:

```text
1, 2, 3, 4, 5
```

Always unique.

## `RANK()`

Like sports medals:

If two people tie for 2nd place:

```text
1, 2, 2, 4
```

3rd place skipped.

---

# Real Use Cases

## Use `ROW_NUMBER()` when you need:

- Unique row IDs
- Top 1 row per group
- Remove duplicates
- Pagination

Example:

```sql
ROW_NUMBER() OVER(
    PARTITION BY dept
    ORDER BY salary DESC
)
```

Get highest paid employee per department.

---

## Use `RANK()` when you need:

- Competition ranking
- Leaderboards
- Equal scores share same rank

Example:

```sql
RANK() OVER(ORDER BY sales DESC)
```

---

# Department Example

```sql
SELECT name,
       dept,
       salary,
       ROW_NUMBER() OVER(
           PARTITION BY dept
           ORDER BY salary DESC
       ) AS rn,
       RANK() OVER(
           PARTITION BY dept
           ORDER BY salary DESC
       ) AS rnk
FROM employees;
```

Each department ranked separately.

---

# Interview Answer

> `ROW_NUMBER()` gives a unique sequential number to each row, while `RANK()` gives the same rank to tied values and skips subsequent rank numbers.

---

# One-Line Summary

```text
ROW_NUMBER = no ties
RANK       = ties allowed + gaps
```

---

# Bonus: `DENSE_RANK()`

```text
RANK()       = 1,2,2,4
DENSE_RANK() = 1,2,2,3
```

No gaps.