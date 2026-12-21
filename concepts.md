# SQL Prerequisites (PostgreSQL)

Read this before solving the practice questions. Run `SET search_path TO shop_practice;` first.

## 1. Commands and clauses

| Keyword | What it does | When to use it | Structure |
|---|---|---|---|
| `SELECT` | Reads data | View columns or calculations | `SELECT name, city FROM users;` |
| `FROM` | Names the source table | Reading from a table | `FROM users` |
| `JOIN` | Combines tables | Data is in two or more tables | `FROM orders o JOIN users u ...` |
| `ON` | Sets the matching condition | With most joins (not `CROSS JOIN`) | `ON o.user_id = u.user_id` |
| `WHERE` | Filters rows | Before grouping | `WHERE city = 'Pune'` |
| `GROUP BY` | Collects rows into groups | Totals per user or category | `GROUP BY user_id` |
| `HAVING` | Filters groups | Conditions on totals or counts | `HAVING COUNT(*) > 1` |
| `ORDER BY` | Sorts the result | Rankings, latest first | `ORDER BY price DESC` |
| `LIMIT` | Caps the number of rows | "Top 5" | `LIMIT 5` |
| `OFFSET` | Skips rows | Pagination | `LIMIT 5 OFFSET 5` |
| `INSERT` | Adds rows | New records | `INSERT INTO categories VALUES (6, 'Garden');` |
| `UPDATE` | Changes existing rows | Correct or change values | `UPDATE products SET price = 849 WHERE product_id = 101;` |
| `DELETE` | Removes selected rows | Remove specific records | `DELETE FROM order_items WHERE order_id = 1004;` |
| `TRUNCATE` | Removes all rows | Empty a table quickly | `TRUNCATE TABLE order_items;` |

**Caution:** without `WHERE`, `UPDATE` and `DELETE` affect every row. Run `BEGIN;` first and `ROLLBACK;` afterwards to undo practice changes.

## 2. Writing order

```sql
SELECT   u.name, SUM(oi.quantity * oi.unit_price) AS total
FROM     users u
JOIN     orders o       ON o.user_id = u.user_id
JOIN     order_items oi ON oi.order_id = o.order_id
WHERE    o.status <> 'CANCELLED'
GROUP BY u.user_id, u.name
HAVING   SUM(oi.quantity * oi.unit_price) > 1000
ORDER BY total DESC
LIMIT    5 OFFSET 0;
```

## 3. Logical execution order

`FROM` → `ON` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `OFFSET` → `LIMIT`

So `WHERE` can't use `SUM()` or the alias `total`, but `ORDER BY` can use `total`.

## 4. Join types

| Join | Keeps |
|---|---|
| `INNER JOIN` | Only matching rows |
| `LEFT JOIN` | All left rows, plus matches |
| `RIGHT JOIN` | All right rows, plus matches |
| `FULL OUTER JOIN` | All rows from both sides |
| `CROSS JOIN` | Every combination |
| Self join | A table joined to itself |

## 5. Most used aggregate functions

| Function | Returns | Example |
|---|---|---|
| `COUNT(*)` | Number of rows | `SELECT COUNT(*) FROM users;` |
| `COUNT(column)` | Non-NULL values | `SELECT COUNT(city) FROM users;` |
| `SUM` | Total | `SELECT SUM(quantity) FROM inventory;` |
| `AVG` | Average | `SELECT AVG(price) FROM products;` |
| `MIN` | Smallest value | `SELECT MIN(price) FROM products;` |
| `MAX` | Largest value | `SELECT MAX(price) FROM products;` |
| `STRING_AGG` | Values joined as text | `SELECT STRING_AGG(name, ', ') FROM users;` |
