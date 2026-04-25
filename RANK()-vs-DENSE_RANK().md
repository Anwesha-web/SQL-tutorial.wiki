# SQL `RANK()` vs `DENSE_RANK()` — Short & Clear

Both are window functions used for ranking.

```sql
RANK() OVER(ORDER BY score DESC)
DENSE_RANK() OVER(ORDER BY score DESC)
```

They differ only when there are **ties**.

---

# Main Difference

```text
RANK()       = same rank for ties + gaps
DENSE_RANK() = same rank for ties + no gaps
```

---

# Example 1

Scores:

| score |
|------:|
| 100 |
| 90 |
| 90 |
| 80 |

| score | RANK | DENSE_RANK |
|------:|----:|-----------:|
| 100 | 1 | 1 |
| 90 | 2 | 2 |
| 90 | 2 | 2 |
| 80 | 4 | 3 |

---

# Example 2

Scores:

| score |
|------:|
| 95 |
| 92 |
| 92 |
| 92 |
| 88 |

| score | RANK | DENSE_RANK |
|------:|----:|-----------:|
| 95 | 1 | 1 |
| 92 | 2 | 2 |
| 92 | 2 | 2 |
| 92 | 2 | 2 |
| 88 | 5 | 3 |

---

# Example 3 (No Ties)

| score |
|------:|
| 100 |
| 95 |
| 90 |

| score | RANK | DENSE_RANK |
|------:|----:|-----------:|
| 100 | 1 | 1 |
| 95 | 2 | 2 |
| 90 | 3 | 3 |

Same result when no ties.

---

# SQL Example

```sql
SELECT name,
       score,
       RANK() OVER(ORDER BY score DESC) AS rnk,
       DENSE_RANK() OVER(ORDER BY score DESC) AS drnk
FROM students;
```

---

# When to Use

## Use `RANK()`

- Competition ranking  
- Real positions  

## Use `DENSE_RANK()`

- Top unique values  
- Cleaner ranking list  

---

# Interview Answer

> `RANK()` skips rank numbers after ties, while `DENSE_RANK()` does not skip ranks.

---

# One-Line Memory Trick

```text
RANK() = 1,2,2,4
DENSE_RANK() = 1,2,2,3
```