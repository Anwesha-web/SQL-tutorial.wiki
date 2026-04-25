# SQL `LAG()` vs `LEAD()` — Clear Difference

Both are **window functions** used to access values from another row without using a self join.

They usually use:

```sql
LAG(column)  OVER(ORDER BY ...)
LEAD(column) OVER(ORDER BY ...)
```

They look at nearby rows based on the given order.

---

# Core Difference

```text
LAG()  = previous row value
LEAD() = next row value
```

---

# Example Table: Monthly Sales

| month | sales |
|------|------:|
| Jan | 1000 |
| Feb | 1200 |
| Mar | 900 |
| Apr | 1500 |
| May | 1100 |

---

# 1. `LAG()` = Previous Row

```sql
SELECT month,
       sales,
       LAG(sales) OVER(ORDER BY month) AS prev_sales
FROM sales_data;
```

## Output

| month | sales | prev_sales |
|------|------:|-----------:|
| Jan | 1000 | NULL |
| Feb | 1200 | 1000 |
| Mar | 900 | 1200 |
| Apr | 1500 | 900 |
| May | 1100 | 1500 |

---

# 2. `LEAD()` = Next Row

```sql
SELECT month,
       sales,
       LEAD(sales) OVER(ORDER BY month) AS next_sales
FROM sales_data;
```

## Output

| month | sales | next_sales |
|------|------:|-----------:|
| Jan | 1000 | 1200 |
| Feb | 1200 | 900 |
| Mar | 900 | 1500 |
| Apr | 1500 | 1100 |
| May | 1100 | NULL |

---

# Side-by-Side Difference

| month | sales | LAG | LEAD |
|------|------:|----:|-----:|
| Jan | 1000 | NULL | 1200 |
| Feb | 1200 | 1000 | 900 |
| Mar | 900 | 1200 | 1500 |
| Apr | 1500 | 900 | 1100 |
| May | 1100 | 1500 | NULL |

---

# Visual Memory Trick

```text
LAG()  = look backward
LEAD() = look forward
```

---

# Example: Monthly Growth

```sql
SELECT month,
       sales,
       sales - LAG(sales) OVER(ORDER BY month) AS growth
FROM sales_data;
```

| month | sales | growth |
|------|------:|-------:|
| Jan | 1000 | NULL |
| Feb | 1200 | 200 |
| Mar | 900 | -300 |
| Apr | 1500 | 600 |
| May | 1100 | -400 |

---

# Offset Examples

## `LAG(sales,2)` = Previous 2 Rows

```sql
SELECT month,
       sales,
       LAG(sales,2) OVER(ORDER BY month) AS prev_2
FROM sales_data;
```

### Output

| month | sales | prev_2 |
|------|------:|-------:|
| Jan | 1000 | NULL |
| Feb | 1200 | NULL |
| Mar | 900 | 1000 |
| Apr | 1500 | 1200 |
| May | 1100 | 900 |

### Meaning

For May:

```text
May <- Apr <- Mar
```

So result = `900`

---

## `LEAD(sales,2)` = Next 2 Rows

```sql
SELECT month,
       sales,
       LEAD(sales,2) OVER(ORDER BY month) AS next_2
FROM sales_data;
```

### Output

| month | sales | next_2 |
|------|------:|-------:|
| Jan | 1000 | 900 |
| Feb | 1200 | 1500 |
| Mar | 900 | 1100 |
| Apr | 1500 | NULL |
| May | 1100 | NULL |

### Meaning

For Jan:

```text
Jan -> Feb -> Mar
```

So result = `900`

---

## Default Value Instead of NULL

```sql
SELECT month,
       sales,
       LAG(sales,2,0) OVER(ORDER BY month) AS prev_2
FROM sales_data;
```

### Output

| month | sales | prev_2 |
|------|------:|-------:|
| Jan | 1000 | 0 |
| Feb | 1200 | 0 |
| Mar | 900 | 1000 |
| Apr | 1500 | 1200 |
| May | 1100 | 900 |

---

# Department Example

```sql
LAG(salary) OVER(
    PARTITION BY dept
    ORDER BY salary
)
```

Looks at previous salary within the same department.

---

# Interview Answer

> `LAG()` returns a previous row’s value, while `LEAD()` returns a next row’s value based on the specified order. Offset decides how many rows backward or forward to move.

---

# One-Line Summary

```text
LAG = previous
LEAD = next
Offset = jump count
```