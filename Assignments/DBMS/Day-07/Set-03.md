# Day 7 – Joins and Subqueries – MySQL 8.4 LTS
## Set 3 – Retail Returns and Refunds

### Database Setup

```sql
CREATE DATABASE IF NOT EXISTS RetailReturnsDB;
USE RetailReturnsDB;

CREATE TABLE stores (
    store_id INT PRIMARY KEY,
    store_name VARCHAR(50) NOT NULL,
    region VARCHAR(30) NOT NULL,
    city VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    role VARCHAR(40),
    store_id INT,
    manager_id INT,
    FOREIGN KEY (store_id) REFERENCES stores(store_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    category VARCHAR(40),
    unit_price DECIMAL(10,2) NOT NULL
);

CREATE TABLE sales (
    sale_id INT PRIMARY KEY,
    store_id INT NOT NULL,
    customer_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    sale_date DATE NOT NULL,
    FOREIGN KEY (store_id) REFERENCES stores(store_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE returns (
    return_id INT PRIMARY KEY,
    sale_id INT,
    customer_id INT,
    product_id INT NOT NULL,
    return_qty INT NOT NULL,
    return_date DATE NOT NULL,
    reason VARCHAR(60),
    FOREIGN KEY (sale_id) REFERENCES sales(sale_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE refunds (
    refund_id INT PRIMARY KEY,
    return_id INT,
    refund_amount DECIMAL(10,2) NOT NULL,
    refund_date DATE NOT NULL,
    refund_mode VARCHAR(20),
    FOREIGN KEY (return_id) REFERENCES returns(return_id)
);
```

### Sample Data

**1. Stores**

```sql
INSERT INTO stores VALUES
(1, 'Chennai Central', 'South', 'Chennai'),
(2, 'Salem Junction', 'South', 'Salem'),
(3, 'Bengaluru Indiranagar', 'West', 'Bengaluru');
```

**2. Employees**

```sql
INSERT INTO employees VALUES
(10, 'Ramesh', 'Regional Manager', 1, NULL),
(11, 'Lakshmi', 'Store Manager', 1, 10),
(12, 'Kavya', 'Associate', 1, 11);
```

**3. Customers**

```sql
INSERT INTO customers VALUES
(1, 'Arun', 'Chennai'),
(2, 'Priya', 'Salem'),
(3, 'Kavin', 'Bengaluru');
```

**4. Products**

```sql
INSERT INTO products VALUES
(101, 'Laptop', 'Electronics', 50000.00),
(102, 'Headphones', 'Accessories', 2000.00),
(103, 'Running Shoes', 'Footwear', 3500.00);
```

**5. Sales**

```sql
INSERT INTO sales VALUES
(1, 1, 1, 101, 5, '2026-10-01'),
(2, 2, 2, 102, 10, '2026-10-02'),
(3, 3, 3, 103, 4, '2026-10-03');
```

**6. Returns**

```sql
INSERT INTO returns VALUES
(201, 1, 1, 101, 1, '2026-10-10', 'Defective screen'),
(202, 2, 2, 102, 2, '2026-10-11', 'Sound issue'),
(203, 3, 3, 103, 1, '2026-10-12', 'Wrong size');
```

**7. Refunds** *(includes one `NULL` `return_id` row to demonstrate the `NOT IN` pitfall)*

```sql
INSERT INTO refunds VALUES
(301, 201, 50000.00, '2026-10-12', 'Card'),
(302, 202, 4000.00, '2026-10-13', 'UPI'),
(303, NULL, 500.00, '2026-10-18', 'Store Credit');
```

---

## Part 1 – Ten Business Questions

### 1. Products with a Return Rate Above 10%

```sql
SELECT p.product_id,
       p.product_name,
       SUM(s.quantity) AS total_sold,
       COALESCE(SUM(r.return_qty), 0) AS total_returned,
       ROUND(COALESCE(SUM(r.return_qty), 0) * 100.0 / SUM(s.quantity), 2) AS return_rate_pct
FROM products p
INNER JOIN sales s ON p.product_id = s.product_id
LEFT JOIN (
    SELECT product_id, SUM(return_qty) AS return_qty
    FROM returns
    GROUP BY product_id
) r ON p.product_id = r.product_id
GROUP BY p.product_id, p.product_name
HAVING return_rate_pct > 10;
```

| product_id | product_name | total_sold | total_returned | return_rate_pct |
| --- | --- | --- | --- | --- |
| 101 | Laptop | 5 | 1 | 20.00 |
| 102 | Headphones | 10 | 2 | 20.00 |
| 103 | Running Shoes | 4 | 1 | 25.00 |

### 2. Customers with Returns but No Refund (LEFT JOIN)

```sql
SELECT DISTINCT c.customer_id,
       c.customer_name,
       r.return_id
FROM customers c
INNER JOIN returns r ON c.customer_id = r.customer_id
LEFT JOIN refunds rf ON r.return_id = rf.return_id
WHERE rf.refund_id IS NULL;
```

| customer_id | customer_name | return_id |
| --- | --- | --- |
| 3 | Kavin | 203 |

### 3. Store with the Highest Refund Value

```sql
SELECT st.store_name,
       SUM(rf.refund_amount) AS total_refund_value
FROM stores st
INNER JOIN sales s ON st.store_id = s.store_id
INNER JOIN returns r ON s.sale_id = r.sale_id
INNER JOIN refunds rf ON r.return_id = rf.return_id
GROUP BY st.store_id, st.store_name
ORDER BY total_refund_value DESC
LIMIT 1;
```

| store_name | total_refund_value |
| --- | --- |
| Chennai Central | 50000.00 |

### 4. Employees and Their Managers (Self Join)

```sql
SELECT e.employee_name AS employee,
       e.role,
       COALESCE(m.employee_name, 'Top Level') AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
```

| employee | role | manager |
| --- | --- | --- |
| Ramesh | Regional Manager | Top Level |
| Lakshmi | Store Manager | Ramesh |
| Kavya | Associate | Lakshmi |

### 5. All Products with Return Count (Including Never Returned)

```sql
SELECT p.product_name,
       COUNT(r.return_id) AS return_events
FROM products p
LEFT JOIN returns r ON p.product_id = r.product_id
GROUP BY p.product_id, p.product_name;
```

| product_name | return_events |
| --- | --- |
| Laptop | 1 |
| Headphones | 1 |
| Running Shoes | 1 |

### 6. Total Refund Value by Refund Mode

```sql
SELECT refund_mode,
       COUNT(*) AS refund_count,
       SUM(refund_amount) AS total_refunded
FROM refunds
GROUP BY refund_mode
ORDER BY total_refunded DESC;
```

| refund_mode | refund_count | total_refunded |
| --- | --- | --- |
| Card | 1 | 50000.00 |
| UPI | 1 | 4000.00 |
| Store Credit | 1 | 500.00 |

### 7. Customers Who Purchased but Never Returned Anything

```sql
SELECT DISTINCT c.customer_id,
       c.customer_name
FROM customers c
INNER JOIN sales s ON c.customer_id = s.customer_id
LEFT JOIN returns r ON c.customer_id = r.customer_id
WHERE r.return_id IS NULL;
```

| customer_id | customer_name |
| --- | --- |

*(0 rows returned)*

### 8. Returns Older Than Their Refund Date vs Same/Later Date (Join Check)

```sql
SELECT r.return_id,
       r.return_date,
       rf.refund_date,
       DATEDIFF(rf.refund_date, r.return_date) AS processing_days
FROM returns r
INNER JOIN refunds rf ON r.return_id = rf.return_id;
```

| return_id | return_date | refund_date | processing_days |
| --- | --- | --- | --- |
| 201 | 2026-10-10 | 2026-10-12 | 2 |
| 202 | 2026-10-11 | 2026-10-13 | 2 |

### 9. Region-Wise Return Quantity Summary

```sql
SELECT st.region,
       SUM(r.return_qty) AS total_returned_qty
FROM stores st
INNER JOIN sales s ON st.store_id = s.store_id
INNER JOIN returns r ON s.sale_id = r.sale_id
GROUP BY st.region;
```

| region | total_returned_qty |
| --- | --- |
| South | 3 |
| West | 1 |

### 10. All Stores Including Stores with Zero Refunds (RIGHT JOIN)

```sql
SELECT st.store_name,
       COALESCE(SUM(rf.refund_amount), 0) AS total_refund_amount
FROM refunds rf
INNER JOIN returns r ON rf.return_id = r.return_id
INNER JOIN sales s ON r.sale_id = s.sale_id
RIGHT JOIN stores st ON s.store_id = st.store_id
GROUP BY st.store_id, st.store_name;
```

| store_name | total_refund_amount |
| --- | --- |
| Chennai Central | 50000.00 |
| Salem Junction | 4000.00 |
| Bengaluru Indiranagar | 0.00 |

---

## Part 2 – The `NULL` Pitfall with `NOT IN` vs `NOT EXISTS`

### Problem: `NOT IN` Returns 0 Rows When Subquery Contains `NULL`

```sql
-- Returns EMPTY result set because refund_id 303 has return_id = NULL!
SELECT r.return_id,
       r.reason
FROM returns r
WHERE r.return_id NOT IN (
    SELECT rf.return_id
    FROM refunds rf
);
```

| return_id | reason |
| --- | --- |

*(0 rows returned)*

*Why?* `x NOT IN (201, 202, NULL)` evaluates to `x <> 201 AND x <> 202 AND x <> NULL`. Because `x <> NULL` is `UNKNOWN`, the entire `WHERE` condition never evaluates to `TRUE`.

### Fix: Use `NOT EXISTS`

```sql
-- Correctly returns 203 (Wrong size)
SELECT r.return_id,
       r.reason
FROM returns r
WHERE NOT EXISTS (
    SELECT 1
    FROM refunds rf
    WHERE rf.return_id = r.return_id
);
```

| return_id | reason |
| --- | --- |
| 203 | Wrong size |

---

## Part 3 – `ANY` and `ALL` Comparing Each Store's Refund Within Its Region

### 11. Stores Whose Total Refund Is Greater Than ANY Other Store in the Same Region

```sql
WITH store_refunds AS (
    SELECT st.store_id,
           st.store_name,
           st.region,
           COALESCE(SUM(rf.refund_amount), 0) AS total_refund
    FROM stores st
    LEFT JOIN sales s ON st.store_id = s.store_id
    LEFT JOIN returns r ON s.sale_id = r.sale_id
    LEFT JOIN refunds rf ON r.return_id = rf.return_id
    GROUP BY st.store_id, st.store_name, st.region
)
SELECT sr.store_name,
       sr.region,
       sr.total_refund
FROM store_refunds sr
WHERE sr.total_refund > ANY (
    SELECT sr2.total_refund
    FROM store_refunds sr2
    WHERE sr2.region = sr.region
      AND sr2.store_id <> sr.store_id
);
```

| store_name | region | total_refund |
| --- | --- | --- |
| Chennai Central | South | 50000.00 |

### 12. Stores Whose Total Refund Is Greater Than ALL Other Stores in the Same Region

```sql
WITH store_refunds AS (
    SELECT st.store_id,
           st.store_name,
           st.region,
           COALESCE(SUM(rf.refund_amount), 0) AS total_refund
    FROM stores st
    LEFT JOIN sales s ON st.store_id = s.store_id
    LEFT JOIN returns r ON s.sale_id = r.sale_id
    LEFT JOIN refunds rf ON r.return_id = rf.return_id
    GROUP BY st.store_id, st.store_name, st.region
)
SELECT sr.store_name,
       sr.region,
       sr.total_refund
FROM store_refunds sr
WHERE sr.total_refund > ALL (
    SELECT sr2.total_refund
    FROM store_refunds sr2
    WHERE sr2.region = sr.region
      AND sr2.store_id <> sr.store_id
);
```

| store_name | region | total_refund |
| --- | --- | --- |
| Chennai Central | South | 50000.00 |
| Bengaluru Indiranagar | West | 0.00 |

---

## Part 4 – Two Nested Subqueries

### 13. Products Whose Total Refund Amount Exceeds the Average Total Refund per Product

```sql
SELECT p.product_name,
       SUM(rf.refund_amount) AS product_refund_total
FROM products p
INNER JOIN returns r ON p.product_id = r.product_id
INNER JOIN refunds rf ON r.return_id = rf.return_id
GROUP BY p.product_id, p.product_name
HAVING SUM(rf.refund_amount) > (
    SELECT AVG(prod_total)
    FROM (
        SELECT SUM(rf2.refund_amount) AS prod_total
        FROM returns r2
        INNER JOIN refunds rf2 ON r2.return_id = rf2.return_id
        GROUP BY r2.product_id
    ) AS pt
);
```

| product_name | product_refund_total |
| --- | --- |
| Laptop | 50000.00 |

### 14. Customers Who Returned a Product Priced Higher Than the Overall Average Product Price

```sql
SELECT DISTINCT c.customer_name
FROM customers c
WHERE c.customer_id IN (
    SELECT r.customer_id
    FROM returns r
    WHERE r.product_id IN (
        SELECT p.product_id
        FROM products p
        WHERE p.unit_price > (
            SELECT AVG(unit_price)
            FROM products
        )
    )
);
```

| customer_name |
| --- |
| Arun |

---

## Part 5 – Scaling Note (If Data Volume Grew 100×)

- **Indexes are essential:** Add composite/covering indexes on foreign keys and filter columns (`sales(product_id, store_id, sale_date)`, `returns(sale_id, customer_id, product_id)`, `refunds(return_id, refund_date)`, `employees(manager_id)`).
- **Pre-aggregation / Materialized Summaries:** Q1 (return rate), Q3 (highest refund store), Q9 (region-wise returns), and Q10 (store refunds) should read from nightly/incremental summary tables (e.g., `daily_store_refund_summary`) rather than scanning millions of raw `sales`/`returns`/`refunds` rows on every query.
- **Avoid `NOT IN` and correlated row-by-row subqueries:** Use `NOT EXISTS` or `LEFT JOIN ... IS NULL` anti-joins (Q2, Q7, Part 2) which MySQL 8.x optimizes with hash/anti-joins.
- **Partitioning:** Range-partition `sales`, `returns`, and `refunds` by `sale_date` / `return_date` / `refund_date` so time-windowed reports prune old partitions automatically.
- **CTEs / Window Functions:** Replace `ANY`/`ALL` self-correlated comparisons (Q11, Q12) with `MAX(...) OVER (PARTITION BY region)` / `MIN(...) OVER (PARTITION BY region)` window functions for a single pass over aggregated data.
- **Pagination & `LIMIT`:** For ranking queries like Q3, ensure an index supports the sort/aggregation and avoid sorting full unaggregated datasets in temp tables.
