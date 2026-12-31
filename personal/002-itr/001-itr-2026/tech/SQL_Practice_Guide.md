# PostgreSQL interview practice

**22 tables · 185,255 rows · 40 query challenges · 5 hands-on labs**

The companion setup file creates the schema, tables, indexes, views and synthetic records in one transaction. Start with the small employee tables. Use orders and telemetry when you need to see how a query behaves at scale.

[Schema map](#schema-map) · [Questions](#questions) · [Answer key](#answer-key) · [Hands-on labs](#hands-on-labs)

## Setup in pgAdmin

1. Connect to your local PostgreSQL server. Right-click **Databases**, select **Create → Database**, enter **sql_practice** and save.
2. Right-click **sql_practice** and open the **Query Tool**. Use **Open File** to select **PostgreSQL_Interview_Lab.sql**. Clear any text selection and run the entire script once. Keep auto-commit on for the setup. The file manages its own transaction.
3. Check the last result for **22 tables, 185255 total rows, 12000 orders and 100002 readings**.
4. Refresh **Schemas → sql_lab → Tables**. Your new objects live under **sql_lab**. Existing practice schemas stay separate.
5. In each new query window run the next two SET statements. Alternatively, qualify names as sql_lab.employees and keep the session in UTC for date exercises.

```sql
SET search_path TO sql_lab;
SET TIME ZONE 'UTC';
SELECT * FROM row_counts ORDER BY table_name;
SELECT * FROM employees ORDER BY id;
```

### Terminal alternative

Run these commands in the folder containing the downloaded file, using a PostgreSQL role that can create a database. Adjust the username if necessary. Skip the first command if you already created the database.

```bash
createdb -U postgres sql_practice
psql -U postgres -d sql_practice -v ON_ERROR_STOP=1 -f PostgreSQL_Interview_Lab.sql
psql -U postgres -d sql_practice
```

**If something goes wrong**  •  For a duplicate schema error, run ROLLBACK and check sql_lab.row_counts. To start fresh, create a separate empty database and run the file there. If a table cannot be found, check the database and search path. If setup fails partway through, roll back and correct the first error before retrying.

## Schema map

Read each arrow as one parent with zero or more children unless a unique key limits the relationship. Column names appear below the diagrams.

```mermaid
flowchart TD
  U[users] --> O[orders]
  O --> I[order_items]
  P[products] --> I
  O --> M[payments]
  M --> R[refunds]
  M --> W[webhook_events]
  O --> S[shipments]
  O --> B[outbox]
  C[categories] --> P
  P --> V[inventory]
```

```mermaid
flowchart TD
  U[users] --> D[devices]
  D --> T[telemetry]
  D --> A[alerts]
  D --> C[certificates]
  U --> L[logins]
  U --> B[accounts]
  B -->|sender or recipient| X[transfers]
```

| Table | Rows | Columns |
|---|---:|---|
| `departments` | 6 | id, name, city |
| `employees` | 15 | id, name, department_id, manager_id, salary, bonus, hired_at |
| `projects` | 5 | id, name, budget |
| `employee_projects` | 13 | employee_id, project_id, hours |
| `users` | 1,200 | id, name, email, city, created_at, deleted_at |
| `logins` | 7,206 | id, user_id, logged_at, success |
| `categories` | 8 | id, name, parent_id |
| `products` | 100 | id, category_id, name, price, active, tags |
| `inventory` | 100 | product_id, qty, version |
| `orders` | 12,000 | id, user_id, status, created_at, amount |
| `order_items` | 24,000 | order_id, product_id, quantity, unit_price |
| `payments` | 10,936 | id, order_id, attempt, status, amount, method, created_at |
| `refunds` | 1,048 | id, payment_id, amount, refunded_at |
| `shipments` | 7,382 | order_id, carrier, shipped_at, delivered_at |
| `webhook_events` | 11,202 | id, event_id, payment_id, received_at, payload |
| `outbox` | 7,716 | id, order_id, kind, created_at, published_at |
| `accounts` | 4 | id, user_id, balance |
| `transfers` | 2 | id, from_id, to_id, amount, reference, created_at |
| `devices` | 200 | id, user_id, serial, model, registered_at, config |
| `certificates` | 224 | id, device_id, cert_ref, status, issued_at, expires_at |
| `telemetry` | 100,002 | id, device_id, recorded_at, temperature, battery, payload |
| `alerts` | 1,886 | id, device_id, code, severity, raised_at, resolved_at |

### Rules that matter for your answers

- Department membership is optional. An employee’s manager is another employee. Use employee_projects to connect employees to projects.
- Dates use UTC. Use 1 January 2026 as a fixed reporting date. Data is historical, so a filter based on today may find nothing.
- Amounts are in rupees. A line uses quantity times unit_price. A product’s current price can differ. Use successful payments for cash collected. Subtract refunds for net sales. Partial refunds may leave the order marked paid.
- Orders can have several items and payment attempts. Group each child table by order before joining aggregates. Joining both raw child tables can inflate sums.
- The views row_counts and order_summary are useful for checking your work. Use SELECT pg_get_viewdef('sql_lab.order_summary'::regclass, true) to inspect the latter.
- Webhook event IDs can repeat. A zero temperature is a real value. A missing reading, a null measurement and a reading of zero mean different things.
- The lab uses simplified tables for interview exercises. It is independent of the small prep30 fixture in your 30-day plan.

## Questions

Before writing SQL, decide what **one output row** should represent. Pick the starting table, identify relationships, choose filters, then aggregate or rank. Check an empty case and a duplicate case before marking a question done. Try one section per session.

### 1. Select and filter

- [ ] **01** List the first five users by ID. Return ID, name and city.
- [ ] **02** Count users whose city is Pune.
- [ ] **03** Find users with no email address.
- [ ] **04** List the top three salaries with employee names. Break ties by smaller employee ID.
- [ ] **05** List distinct known user cities alphabetically.
- [ ] **06** Find active products priced between 500 and 1000 inclusive.
- [ ] **07** Find orders placed in February 2024, including leap day.
- [ ] **08** Label each employee bonus as missing, zero or positive.


### 2. Aggregates and joins

- [ ] **09** Return order count and gross order amount by status, including unsuccessful orders.
- [ ] **10** Show duplicate normalized non-null emails, ignoring spaces at the ends and case.
- [ ] **11** Count employees per department, including departments without employees.
- [ ] **12** Find customers who have never ordered, including any soft-deleted users.
- [ ] **13** Find products never ordered in any status.
- [ ] **14** Show every employee and their direct manager, including the top manager.
- [ ] **15** Who is assigned to at least two projects? Return ID, project count and total hours.
- [ ] **16** Find orders whose stored amount differs from the sum of historical item prices times quantity.


### 3. Subqueries and payment reconciliation

- [ ] **17** Find every employee earning the second-highest distinct salary across the company.
- [ ] **18** Find employees paid above their own department average. Exclude unassigned employees.
- [ ] **19** Find paid orders with no successful payment.
- [ ] **20** Which orders succeeded on a later attempt after a failed payment?
- [ ] **21** Find duplicate webhook event IDs and their delivery counts.
- [ ] **22** Show amounts collected, refunded and retained across all orders. Use the summary view and then reproduce its logic.
- [ ] **23** Return orders with successful payment and no shipment record.
- [ ] **24** Which receipt events are still unpublished? Order by oldest first and break ties by ID.


### 4. Window functions and recursion

- [ ] **25** Find the top two distinct salary levels per assigned department, retaining all ties.
- [ ] **26** Find the latest order for each buyer, breaking timestamp ties by highest ID.
- [ ] **27** Show monthly net sales and a running total. Assign refunds to the original order month.
- [ ] **28** Compute the change in net sales from the previous observed month.
- [ ] **29** Find the longest consecutive successful login streak for user 1 in UTC days.
- [ ] **30** Show employees reporting directly or indirectly to Ravi, employee 2, with depth.
- [ ] **31** Build a full breadcrumb for every product category starting from the root.
- [ ] **32** Calculate the median employee salary, excluding employees without a department.


### 5. IoT, PostgreSQL and production queries

- [ ] **33** Get the latest temperature for every device, including silent devices. Prefer higher IDs on timestamp ties.
- [ ] **34** Count devices with no readings.
- [ ] **35** Count missing temperatures and measured zero temperatures separately.
- [ ] **36** Find active certificates expiring in January 2026. Exclude those already expired.
- [ ] **37** Which devices have two active certificate records?
- [ ] **38** Find devices with firmware v2 and push enabled using JSONB containment.
- [ ] **39** Find products tagged wireless using a PostgreSQL array operator.
- [ ] **40** Show daily order counts for every date in December 2025, including days with no orders.


## Answer key

These checks use the untouched seed and UTC. Sample rows follow the specified ordering. Text ordering may differ with database collation.

### 01. List the first five users by ID. Return ID, name and city.

```sql
SELECT id,
       name,
       city
FROM users
ORDER BY id
LIMIT 5;
```

**Check**  ·  5 rows  ·  `id = 1, name = Customer 1, city = Pune`

### 02. Count users whose city is Pune.

```sql
SELECT count(*) AS pune_users
FROM users
WHERE city = 'Pune';
```

**Check**  ·  1 row  ·  `pune_users = 232`

### 03. Find users with no email address.

```sql
SELECT id
FROM users
WHERE email IS NULL
ORDER BY id;
```

**Check**  ·  2 rows  ·  `id = 7`

### 04. List the top three salaries with employee names. Break ties by smaller employee ID.

```sql
SELECT id,
       name,
       salary
FROM employees
ORDER BY salary DESC,
         id
LIMIT 3;
```

**Check**  ·  3 rows  ·  `id = 1, name = Asha, salary = 200000.0`

### 05. List distinct known user cities alphabetically.

```sql
SELECT DISTINCT city
FROM users
WHERE city IS NOT NULL
ORDER BY city;
```

**Check**  ·  5 rows  ·  `city = Bengaluru`

### 06. Find active products priced between 500 and 1000 inclusive.

```sql
SELECT id,
       price
FROM products
WHERE active
  AND price BETWEEN 500 AND 1000
ORDER BY id;
```

**Check**  ·  31 rows  ·  `id = 1, price = 929.5`

### 07. Find orders placed in February 2024, including leap day.

```sql
SELECT id
FROM orders
WHERE created_at >= '2024-02-01'
  AND created_at < '2024-03-01'
ORDER BY id;
```

**Check**  ·  485 rows  ·  `id = 1`

### 08. Label each employee bonus as missing, zero or positive.

```sql
SELECT id,
       CASE
           WHEN bonus IS NULL THEN 'missing'
           WHEN bonus = 0 THEN 'zero'
           ELSE 'positive'
       END AS bonus_kind
FROM employees
ORDER BY id;
```

**Check**  ·  15 rows  ·  `id = 1, bonus_kind = missing`

### 09. Return order count and gross order amount by status, including unsuccessful orders.

```sql
SELECT status,
       count(*) AS orders,
       sum(amount) AS gross
FROM orders
GROUP BY status
ORDER BY status;
```

**Check**  ·  5 rows  ·  `status = cancelled, orders = 1477, gross = 6124214.2`

### 10. Show duplicate normalized non-null emails, ignoring spaces at the ends and case.

```sql
SELECT lower(trim(email)) AS normalized,
       count(*) AS copies
FROM users
WHERE email IS NOT NULL
GROUP BY lower(trim(email))
HAVING count(*) > 1
ORDER BY normalized;
```

**Check**  ·  2 rows  ·  `normalized = user1@demo.test, copies = 2`

### 11. Count employees per department, including departments without employees.

```sql
SELECT d.name,
       count(e.id) AS staff
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id,
         d.name
ORDER BY d.id;
```

**Check**  ·  6 rows  ·  `name = Engineering, staff = 6`

COUNT(e.id) skips the null placeholder that a left join produces for an empty department. COUNT(*) would count it.

### 12. Find customers who have never ordered, including any soft-deleted users.

```sql
SELECT u.id
FROM users u
WHERE NOT EXISTS
    (SELECT 1
     FROM orders o
     WHERE o.user_id = u.id)
ORDER BY u.id;
```

**Check**  ·  200 rows  ·  `id = 1001`

### 13. Find products never ordered in any status.

```sql
SELECT p.id
FROM products p
LEFT JOIN order_items i ON i.product_id = p.id
WHERE i.order_id IS NULL
ORDER BY p.id;
```

**Check**  ·  10 rows  ·  `id = 91`

### 14. Show every employee and their direct manager, including the top manager.

```sql
SELECT e.id,
       e.name,
       m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id
ORDER BY e.id;
```

**Check**  ·  15 rows  ·  `id = 1, name = Asha, manager = NULL`

### 15. Who is assigned to at least two projects? Return ID, project count and total hours.

```sql
SELECT employee_id,
       count(*) AS projects,
       sum(hours) AS hours
FROM employee_projects
GROUP BY employee_id
HAVING count(*) >= 2
ORDER BY employee_id;
```

**Check**  ·  3 rows  ·  `employee_id = 6, projects = 3, hours = 112`

### 16. Find orders whose stored amount differs from the sum of historical item prices times quantity.

```sql
SELECT o.id
FROM orders o
LEFT JOIN order_items i ON i.order_id = o.id
GROUP BY o.id,
         o.amount
HAVING o.amount <> coalesce(sum(i.unit_price * i.quantity), 0)
ORDER BY o.id;
```

**Check**  ·  0 rows  ·  All order totals reconcile.

### 17. Find every employee earning the second-highest distinct salary across the company.

```sql
SELECT id,
       name,
       salary
FROM employees
WHERE salary =
    (SELECT max(salary)
     FROM employees
     WHERE salary <
         (SELECT max(salary)
          FROM employees))
ORDER BY id;
```

**Check**  ·  1 row  ·  `id = 2, name = Ravi, salary = 150000.0`

### 18. Find employees paid above their own department average. Exclude unassigned employees.

```sql
SELECT e.id,
       e.salary
FROM employees e
WHERE e.salary >
    (SELECT avg(x.salary)
     FROM employees x
     WHERE x.department_id = e.department_id)
ORDER BY e.id;
```

**Check**  ·  6 rows  ·  `id = 2, salary = 150000.0`

### 19. Find paid orders with no successful payment.

```sql
SELECT o.id
FROM orders o
WHERE o.status = 'paid'
  AND NOT EXISTS
    (SELECT 1
     FROM payments p
     WHERE p.order_id = o.id
       AND p.status = 'succeeded')
ORDER BY o.id;
```

**Check**  ·  1 row  ·  `id = 1`

### 20. Which orders succeeded on a later attempt after a failed payment?

```sql
SELECT p.order_id
FROM payments p
WHERE p.status = 'succeeded'
  AND EXISTS
    (SELECT 1
     FROM payments f
     WHERE f.order_id = p.order_id
       AND f.attempt < p.attempt
       AND f.status = 'failed')
ORDER BY p.order_id;
```

**Check**  ·  1929 rows  ·  `order_id = 4`

### 21. Find duplicate webhook event IDs and their delivery counts.

```sql
SELECT event_id,
       count(*) AS deliveries
FROM webhook_events
GROUP BY event_id
HAVING count(*) > 1
ORDER BY event_id;
```

**Check**  ·  266 rows  ·  `event_id = evt_10004, deliveries = 2`

### 22. Show amounts collected, refunded and retained across all orders. Use the summary view and then reproduce its logic.

```sql
SELECT sum(collected) AS captured,
       sum(refunded) AS refunds,
       sum(net) AS net
FROM order_summary;
```

**Check**  ·  1 row  ·  `captured = 32168437.6, refunds = 3056507.65, net = 29111929.95`

### 23. Return orders with successful payment and no shipment record.

```sql
SELECT p.order_id
FROM payments p
WHERE p.status = 'succeeded'
  AND NOT EXISTS
    (SELECT 1
     FROM shipments s
     WHERE s.order_id = p.order_id)
ORDER BY p.order_id;
```

**Check**  ·  334 rows  ·  `order_id = 23`

### 24. Which receipt events are still unpublished? Order by oldest first and break ties by ID.

```sql
SELECT id,
       order_id
FROM outbox
WHERE published_at IS NULL
ORDER BY created_at,
         id;
```

**Check**  ·  265 rows  ·  `id = 6193, order_id = 9628`

### 25. Find the top two distinct salary levels per assigned department, retaining all ties.

```sql
WITH ranked AS
  (SELECT department_id,
          id,
          salary,
          dense_rank() OVER (PARTITION BY department_id
           ORDER BY salary DESC) AS pos
   FROM employees
   WHERE department_id IS NOT NULL)
SELECT *
FROM ranked
WHERE pos <= 2
ORDER BY department_id,
         pos,
         id;
```

**Check**  ·  11 rows  ·  `department_id = 1, id = 2, salary = 150000.0, pos = 1`

DENSE_RANK keeps ties without skipping a salary level. ROW_NUMBER would choose individual employees.

### 26. Find the latest order for each buyer, breaking timestamp ties by highest ID.

```sql
WITH ranked AS
  (SELECT user_id,
          id,
          row_number() OVER (PARTITION BY user_id
           ORDER BY created_at DESC, id DESC) AS rn
   FROM orders)
SELECT user_id,
       id
FROM ranked
WHERE rn = 1
ORDER BY user_id;
```

**Check**  ·  1000 rows  ·  `user_id = 1, id = 11349`

### 27. Show monthly net sales and a running total. Assign refunds to the original order month.

```sql
WITH m AS
  (SELECT date_trunc('month', created_at)::date AS MONTH,
          sum(net) AS n
   FROM order_summary
   GROUP BY 1)
SELECT MONTH,
       n,
       sum(n) OVER (ORDER BY MONTH ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running
FROM m
ORDER BY MONTH;
```

**Check**  ·  24 rows  ·  `month = 2024-01-01, n = 1199304.08, running = 1199304.08`

### 28. Compute the change in net sales from the previous observed month.

```sql
WITH m AS
  (SELECT date_trunc('month', created_at)::date AS MONTH,
          sum(net) AS n
   FROM order_summary
   GROUP BY 1)
SELECT MONTH,
       n,
       n - lag(n) OVER (ORDER BY MONTH) AS CHANGE
FROM m
ORDER BY MONTH;
```

**Check**  ·  24 rows  ·  `month = 2024-01-01, n = 1199304.08, change = NULL`

### 29. Find the longest consecutive successful login streak for user 1 in UTC days.

```sql
WITH days AS
  (SELECT DISTINCT logged_at::date AS d
   FROM logins
   WHERE user_id = 1
     AND success),
     islands AS
  (SELECT d,
          d - (row_number() OVER (ORDER BY d))::int AS grp
   FROM days)
SELECT min(d) AS first_day,
       max(d) AS last_day,
       count(*) AS streak
FROM islands
GROUP BY grp
ORDER BY streak DESC,
         first_day
LIMIT 1;
```

**Check**  ·  1 row  ·  `first_day = 2025-01-01, last_day = 2025-01-03, streak = 3`

Remove same-day repeats first. Consecutive dates minus consecutive row numbers share one group key.

### 30. Show employees reporting directly or indirectly to Ravi, employee 2, with depth.

```sql
WITH RECURSIVE team AS
  (SELECT id,
          1 AS depth
   FROM employees
   WHERE manager_id = 2
   UNION ALL SELECT e.id,
                    t.depth + 1
   FROM employees e
   JOIN team t ON e.manager_id = t.id)
SELECT *
FROM team
ORDER BY depth,
         id;
```

**Check**  ·  5 rows  ·  `id = 6, depth = 1`

### 31. Build a full breadcrumb for every product category starting from the root.

```sql
WITH RECURSIVE tree AS
  (SELECT id,
          name AS PATH
   FROM categories
   WHERE parent_id IS NULL
   UNION ALL SELECT c.id,
                    t.path || ' / ' || c.name
   FROM categories c
   JOIN tree t ON t.id = c.parent_id)
SELECT *
FROM tree
ORDER BY id;
```

**Check**  ·  8 rows  ·  `id = 1, path = Electronics`

### 32. Calculate the median employee salary, excluding employees without a department.

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY salary) AS median
FROM employees
WHERE department_id IS NOT NULL;
```

**Check**  ·  1 row  ·  `median = 100000`

### 33. Get the latest temperature for every device, including silent devices. Prefer higher IDs on timestamp ties.

```sql
SELECT d.id,
       t.id AS reading_id,
       t.temperature
FROM devices d
LEFT JOIN LATERAL
  (SELECT id,
          temperature
   FROM telemetry
   WHERE device_id = d.id
   ORDER BY recorded_at DESC,
            id DESC
   LIMIT 1) t ON TRUE
ORDER BY d.id;
```

**Check**  ·  200 rows  ·  `id = 1, reading_id = 100000, temperature = 33.0`

The lateral subquery runs for the current device. LEFT JOIN preserves silent devices. Device 2 should return reading 100002 with temperature 0.

### 34. Count devices with no readings.

```sql
SELECT count(*) AS silent
FROM devices d
WHERE NOT EXISTS
    (SELECT 1
     FROM telemetry t
     WHERE t.device_id = d.id);
```

**Check**  ·  1 row  ·  `silent = 20`

### 35. Count missing temperatures and measured zero temperatures separately.

```sql
SELECT count(*) FILTER (WHERE temperature IS NULL) AS missing,
       count(*) FILTER (WHERE temperature = 0) AS measured_zero
FROM telemetry;
```

**Check**  ·  1 row  ·  `missing = 990, measured_zero = 1021`

### 36. Find active certificates expiring in January 2026. Exclude those already expired.

```sql
SELECT device_id,
       cert_ref,
       expires_at
FROM certificates
WHERE status = 'active'
  AND expires_at >= date '2026-01-01'
  AND expires_at < date '2026-02-01'
ORDER BY expires_at,
         device_id;
```

**Check**  ·  56 rows  ·  `device_id = 31, cert_ref = old-31, expires_at = 2026-01-01`

### 37. Which devices have two active certificate records?

```sql
SELECT device_id
FROM certificates
WHERE status = 'active'
GROUP BY device_id
HAVING count(*) = 2
ORDER BY device_id;
```

**Check**  ·  10 rows  ·  `device_id = 17`

### 38. Find devices with firmware v2 and push enabled using JSONB containment.

```sql
SELECT id
FROM devices
WHERE config @> '{"firmware":"v2","push":true}'::JSONB
ORDER BY id;
```

**Check**  ·  34 rows  ·  `id = 1`

### 39. Find products tagged wireless using a PostgreSQL array operator.

```sql
SELECT id
FROM products
WHERE tags @> ARRAY['wireless']
ORDER BY id;
```

**Check**  ·  33 rows  ·  `id = 3`

### 40. Show daily order counts for every date in December 2025, including days with no orders.

```sql
WITH days AS
  (SELECT date '2025-12-01' + n AS d
   FROM generate_series(0, 30) n)
SELECT d,
       count(o.id) AS orders
FROM days
LEFT JOIN orders o ON o.created_at >= d
AND o.created_at < d + 1
GROUP BY d
ORDER BY d;
```

**Check**  ·  31 rows  ·  `d = 2025-12-01, orders = 17`

## Hands-on labs

Use a fresh session with the lab search path and UTC. Run one complete block at a time. If a block errors, run ROLLBACK before continuing.

### 41. Insert, read, change and remove a product

Use a negative ID reserved for this drill. Verify that a second insert updates the price. The delete should return a price of 650.

```sql
BEGIN;
INSERT INTO products(id, category_id, name, price)
VALUES (-1, 3, 'Practice watch', 600);
SELECT * FROM products WHERE id = -1;
INSERT INTO products(id, category_id, name, price)
VALUES (-1, 3, 'Practice watch', 650)
ON CONFLICT (id) DO UPDATE SET price = EXCLUDED.price;
DELETE FROM products WHERE id = -1 RETURNING id, price;
ROLLBACK;
```

### 42. Reserve the last unit

Two buyers want the last unit of product 1. Put the availability condition in the update itself. The first statement returns one row. The second returns none. This sequential exercise tests the guard. To observe blocking, use two separate connections as described below.

```sql
BEGIN;
UPDATE inventory SET qty = qty - 1, version = version + 1
WHERE product_id = 1 AND qty > 0 RETURNING qty, version;
UPDATE inventory SET qty = qty - 1, version = version + 1
WHERE product_id = 1 AND qty > 0 RETURNING qty, version;
ROLLBACK;
```

**Two-session challenge.** In two Query Tools connected to the same lab, set the search path in both. In A, run BEGIN and only the first UPDATE. In B, run BEGIN and the same UPDATE. It should wait for A. Run ROLLBACK in A. B can now reserve the unit because A gave it back. Run ROLLBACK in B as well. Check that the final quantity is one.

### 43. Transfer money and use a savepoint

Move ₹100 from account 1 to 2 on the clean fixture. The balances become 800 and 750. Undo just the transfer using a savepoint. Balances should return to 900 and 650. The total remains 2,000 across all four accounts.

```sql
BEGIN;
SAVEPOINT before_transfer;
SELECT id, balance FROM accounts WHERE id IN (1,2) ORDER BY id FOR UPDATE;
WITH debit AS (
  UPDATE accounts SET balance = balance - 100
  WHERE id = 1 AND balance >= 100
    AND EXISTS (SELECT 1 FROM accounts WHERE id = 2)
  RETURNING id
), credit AS (
  UPDATE accounts SET balance = balance + 100
  WHERE id = 2 AND EXISTS (SELECT 1 FROM debit)
  RETURNING id
)
INSERT INTO transfers(id, from_id, to_id, amount, reference)
SELECT -1, debit.id, credit.id, 100, 'practice-transfer'
FROM debit CROSS JOIN credit;
SELECT id, balance FROM accounts ORDER BY id;
ROLLBACK TO SAVEPOINT before_transfer;
SELECT id, balance FROM accounts ORDER BY id;
ROLLBACK;
```

### 44. Remove duplicate deliveries temporarily

Keep the earliest delivery per event, using ID to break ties. Expect 266 removals and 10,936 remaining rows inside the transaction. Roll back to keep the duplicates for later practice.

```sql
BEGIN;
WITH ranked AS (
  SELECT id, row_number() OVER (
    PARTITION BY event_id ORDER BY received_at, id
  ) AS rn
  FROM webhook_events
)
DELETE FROM webhook_events w USING ranked r
WHERE w.id = r.id AND r.rn > 1;
SELECT count(*) FROM webhook_events;
ROLLBACK;
```

### 45. Compare plans with and without an index

Compare the scan type, number of rows examined and buffers before and after creating the index. Costs depend on the machine and table statistics. A second run may benefit from cached pages. The index disappears on rollback.

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM telemetry WHERE recorded_at >= '2025-12-31 00:00+00';
CREATE INDEX practice_time_idx ON telemetry(recorded_at);
EXPLAIN (ANALYZE, BUFFERS)
SELECT id FROM telemetry WHERE recorded_at >= '2025-12-31 00:00+00';
ROLLBACK;
```


