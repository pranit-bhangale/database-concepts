# SQL Practice: Shop Database (PostgreSQL)

## Relationships

| Type | Tables | Meaning |
|---|---|---|
| One-to-one | users – user_profiles | A user has at most one profile |
| One-to-one | products – inventory | A product has at most one stock row |
| One-to-many | users → orders | One user places many orders |
| Many-to-one | products → categories | Many products belong to one category |
| Many-to-many | orders ↔ products | Through `order_items` |
| Many-to-many | products ↔ suppliers | Through `product_suppliers` |
| Self-referencing | users → users | `referred_by` |

```mermaid
erDiagram
  users ||--o| user_profiles : has
  users ||--o{ orders : places
  users |o--o{ users : refers
  orders ||--o{ order_items : contains
  products ||--o{ order_items : appears_in
  categories |o--o{ products : groups
  products ||--o| inventory : stocked_as
  products ||--o{ product_suppliers : sourced_by
  suppliers ||--o{ product_suppliers : supplies
```

## 1. Joins

### Inner join
1. List each order with the customer's name.
2. Show every product with its category name.
3. Show the items of order 1009 with product name, quantity and line total.
4. List user name, order date, product name and quantity (4 tables).
5. Show each product with its supplier names and supply prices.

### Left join
6. List all users and their phone numbers, including users without a profile.
7. Find users who never placed an order.
8. Find products that were never ordered.
9. Find products with no inventory row.
10. Show every category with its product count, including zero.

### Right join
11. Show all suppliers and their products, including suppliers with none.
12. Rewrite question 11 as a left join.

### Full outer join
13. Show all products and all categories, matched where possible.

### Self join
14. Show each user with the name of the person who referred them.
15. Find pairs of users living in the same city, listing each pair once.
16. Find users who referred two or more people.

### Cross join
17. Generate every combination of city (from users) and category.

### Joins with grouping
18. Find total spend per user, excluding cancelled orders.
19. Find the best-selling product by quantity, excluding cancelled orders.
20. Find revenue per category.
21. Find users who bought from more than one category.
22. For each product, show the cheapest supplier and the margin (price − supply price).

## 2. Subqueries
23. Find products priced above the average price.
24. Find the second-highest product price.
25. Find users who have ordered, using `IN`.
26. Find users who have never ordered, using `NOT EXISTS`.
27. Explain why `NOT IN (SELECT referred_by FROM users)` returns no rows.
28. Find the most expensive product in each category (correlated).
29. Find users whose total spend exceeds the average user spend (subquery in `FROM`).
30. Show each user with their latest order date (subquery in `SELECT`).
31. Find products priced higher than every product in Books (`ALL`).
32. Find products priced higher than any product in Sports (`ANY`).
33. Find users who bought both `SQL Guide` and `Wireless Mouse`.
34. Find orders whose total is above the average order total.

## 3. CTEs and window functions
35. Rank users by total spend.
36. Show a running total of revenue by order date.
37. Find the top 2 priced products per category.
38. Show the days between each user's consecutive orders.
39. Use a recursive CTE to show the referral chain starting from Aarav.

## 4. Views and indexes
40. Create a view `order_summary` (order id, user, date, status, total).
41. Create an index on `orders(order_date)` and check a date query with `EXPLAIN`.

## 5. Functions and stored procedures (PL/pgSQL)
42. `get_user_orders(user_id)`: write a function with `RETURNS TABLE` to list a user's orders with totals.
43. `add_product(...)`: insert a product and its inventory row in one transaction.
44. `place_order(user_id, product_id, qty)`: check stock, then create the order and item. Raise an error with `RAISE EXCEPTION` if stock is too low. Let trigger 47 reduce the stock.
45. `cancel_order(order_id)`: cancel only `PENDING` orders and restore their stock.
46. `get_total_spend(user_id, OUT total)`: return the total through an `OUT` parameter.

## 6. Triggers
Each needs a function that `RETURNS trigger`, then `CREATE TRIGGER`.

47. After inserting into `order_items`, reduce inventory quantity.
48. Before inserting into `order_items`, block a quantity of 0 or less, or more than the stock.
49. After updating inventory, record old and new quantity in a new `stock_log` table.
50. Before updating a product, reject a price of 0 or less.
51. After inserting a product, create its inventory row with quantity 0. Then adjust procedure 43 so it does not insert a duplicate.
52. Before deleting a user who has orders, raise a custom error.

## 7. Cursors
53. Loop through products at or below reorder level and insert them into a `reorder_list` table with a suggested quantity.
54. Loop through users and store each one's total spend in a `user_summary` table.
55. Build a comma-separated list of product names for one order. Compare with `STRING_AGG`.
56. Raise prices by 5% for products in a given category, one row at a time. Then do it with a single `UPDATE`.
57. Use nested cursors to print each user and their orders.

## 8. Challenge
58. Find the month with the highest revenue.
59. Find customers who ordered in three or more different months.
60. Find pairs of products bought together in the same order.
