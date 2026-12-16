
# SQL Practice – QA Portfolio



## Task 1 – INNER JOIN

**Goal:** Display users and their order totals.

```sql
SELECT users.name, orders.total
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

## Task 2 – LEFT JOIN

**Goal:** Display all users, including users without orders.

```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

## Task 3 – COUNT and GROUP BY

**Goal:** Count orders for each status.

```sql
SELECT status, COUNT(*) AS orders_count
FROM orders
GROUP BY status;
```

## Task 4 – HAVING

**Goal:** Find users who have at least 2 orders.

```sql
SELECT user_id, COUNT(*) AS orders_count
FROM orders
GROUP BY user_id
HAVING COUNT(*) >= 2;
```

## Task 5 – AVG Subquery

**Goal:** Find orders with a total greater than the average order total.

```sql
SELECT *
FROM orders
WHERE total > (
    SELECT AVG(total)
    FROM orders
);
```

## Task 6 – SUM and ORDER BY

**Goal:** Calculate total order amount for each user.

```sql
SELECT user_id, SUM(total) AS total_amount
FROM orders
GROUP BY user_id
ORDER BY total_amount DESC;
```
