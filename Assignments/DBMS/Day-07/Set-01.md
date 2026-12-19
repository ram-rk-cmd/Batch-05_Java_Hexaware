# Day 7 – Joins and Subqueries – MySQL 8.4 LTS
## Set 1 – Logistics Shipment Analysis

### Database Setup

```sql
CREATE DATABASE IF NOT EXISTS LogisticsDB;
USE LogisticsDB;

CREATE TABLE hubs (
    hub_id INT PRIMARY KEY,
    hub_name VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL
);

CREATE TABLE carriers (
    carrier_id INT PRIMARY KEY,
    carrier_name VARCHAR(50) NOT NULL,
    contact_email VARCHAR(80)
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50) NOT NULL,
    role VARCHAR(40),
    hub_id INT,
    supervisor_id INT,
    FOREIGN KEY (hub_id) REFERENCES hubs(hub_id),
    FOREIGN KEY (supervisor_id) REFERENCES employees(employee_id)
);

CREATE TABLE shipments (
    shipment_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    carrier_id INT NOT NULL,
    origin_hub_id INT NOT NULL,
    dest_hub_id INT NOT NULL,
    ship_date DATE NOT NULL,
    expected_date DATE NOT NULL,
    delivered_date DATE,
    shipping_cost DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (carrier_id) REFERENCES carriers(carrier_id),
    FOREIGN KEY (origin_hub_id) REFERENCES hubs(hub_id),
    FOREIGN KEY (dest_hub_id) REFERENCES hubs(hub_id)
);

CREATE TABLE delivery_events (
    event_id INT PRIMARY KEY,
    shipment_id INT NOT NULL,
    event_time DATETIME NOT NULL,
    event_status VARCHAR(30) NOT NULL,
    location VARCHAR(50),
    FOREIGN KEY (shipment_id) REFERENCES shipments(shipment_id)
);
```

### Sample Data

**1. Hubs**

```sql
INSERT INTO hubs VALUES
(1, 'Chennai Hub', 'Chennai'),
(2, 'Salem Hub', 'Salem'),
(3, 'Coimbatore Hub', 'Coimbatore');
```

**2. Carriers**

```sql
INSERT INTO carriers VALUES
(101, 'FastTrack Express', 'ops@fasttrack.in'),
(102, 'BlueWing Cargo', 'support@bluewing.in'),
(103, 'SwiftLine Logistics', 'desk@swiftline.in');
```

**3. Customers**

```sql
INSERT INTO customers VALUES
(1, 'Arun', 'Chennai'),
(2, 'Priya', 'Salem'),
(3, 'Kavin', 'Coimbatore');
```

**4. Employees**

```sql
INSERT INTO employees VALUES
(10, 'Suresh', 'Regional Manager', 1, NULL),
(11, 'Meena', 'Hub Lead', 1, 10),
(12, 'Anitha', 'Dispatcher', 1, 11);
```

**5. Shipments**

```sql
INSERT INTO shipments VALUES
(1001, 1, 101, 1, 1, '2026-10-01', '2026-10-03', '2026-10-06', 1200.00, 'Delivered'),
(1002, 1, 101, 1, 2, '2026-10-02', '2026-10-04', '2026-10-04', 1800.00, 'Delivered'),
(1003, 1, 102, 2, 3, '2026-10-03', '2026-10-05', '2026-10-09', 2500.00, 'Delivered'),
(1004, 2, 102, 2, 1, '2026-10-05', '2026-10-07', NULL, 1500.00, 'In Transit');
```

*(Note: Hub 3 – Coimbatore Hub has no outbound shipments; Carrier 103 – SwiftLine Logistics has no shipments; Customer 3 – Kavin has no shipments; Customer 1 – Arun has shipped to all 3 destination hubs.)*

**6. Delivery Events**

```sql
INSERT INTO delivery_events VALUES
(1, 1001, '2026-10-01 09:00:00', 'Picked Up', 'Chennai'),
(2, 1001, '2026-10-06 16:30:00', 'Delivered', 'Chennai'),
(3, 1003, '2026-10-09 18:00:00', 'Delivered', 'Coimbatore');
```

---

## Part 1 – Ten Business Questions Using INNER, LEFT, RIGHT and Self Joins

### 1. Shipments Delayed by More Than 2 Days with Carrier Names (INNER JOIN)

```sql
SELECT s.shipment_id,
       c.carrier_name,
       s.expected_date,
       s.delivered_date,
       DATEDIFF(s.delivered_date, s.expected_date) AS delay_days
FROM shipments s
INNER JOIN carriers c ON s.carrier_id = c.carrier_id
WHERE s.delivered_date IS NOT NULL
  AND DATEDIFF(s.delivered_date, s.expected_date) > 2;
```

| shipment_id | carrier_name | expected_date | delivered_date | delay_days |
| --- | --- | --- | --- | --- |
| 1001 | FastTrack Express | 2026-10-03 | 2026-10-06 | 3 |
| 1003 | BlueWing Cargo | 2026-10-05 | 2026-10-09 | 4 |

### 2. Hubs with No Outbound Shipments (LEFT JOIN)

```sql
SELECT h.hub_id,
       h.hub_name,
       h.city
FROM hubs h
LEFT JOIN shipments s ON h.hub_id = s.origin_hub_id
WHERE s.shipment_id IS NULL;
```

| hub_id | hub_name | city |
| --- | --- | --- |
| 3 | Coimbatore Hub | Coimbatore |

### 3. Employees with Their Supervisors (Self Join – LEFT JOIN)

```sql
SELECT e.employee_name AS employee,
       e.role AS employee_role,
       COALESCE(m.employee_name, 'Top Level') AS supervisor
FROM employees e
LEFT JOIN employees m ON e.supervisor_id = m.employee_id;
```

| employee | employee_role | supervisor |
| --- | --- | --- |
| Suresh | Regional Manager | Top Level |
| Meena | Hub Lead | Suresh |
| Anitha | Dispatcher | Meena |

### 4. All Shipments with Customer Name, Origin Hub, and Destination Hub (INNER JOIN)

```sql
SELECT s.shipment_id,
       cu.customer_name,
       oh.hub_name AS origin_hub,
       dh.hub_name AS destination_hub,
       s.shipping_cost,
       s.status
FROM shipments s
INNER JOIN customers cu ON s.customer_id = cu.customer_id
INNER JOIN hubs oh ON s.origin_hub_id = oh.hub_id
INNER JOIN hubs dh ON s.dest_hub_id = dh.hub_id
ORDER BY s.shipment_id;
```

| shipment_id | customer_name | origin_hub | destination_hub | shipping_cost | status |
| --- | --- | --- | --- | --- | --- |
| 1001 | Arun | Chennai Hub | Chennai Hub | 1200.00 | Delivered |
| 1002 | Arun | Chennai Hub | Salem Hub | 1800.00 | Delivered |
| 1003 | Arun | Salem Hub | Coimbatore Hub | 2500.00 | Delivered |
| 1004 | Priya | Salem Hub | Chennai Hub | 1500.00 | In Transit |

### 5. All Carriers and Their Total Shipments, Including Unused Carriers (RIGHT JOIN)

```sql
SELECT c.carrier_id,
       c.carrier_name,
       COUNT(s.shipment_id) AS total_shipments
FROM shipments s
RIGHT JOIN carriers c ON s.carrier_id = c.carrier_id
GROUP BY c.carrier_id, c.carrier_name;
```

| carrier_id | carrier_name | total_shipments |
| --- | --- | --- |
| 101 | FastTrack Express | 2 |
| 102 | BlueWing Cargo | 2 |
| 103 | SwiftLine Logistics | 0 |

### 6. Customers with No Shipments (LEFT JOIN)

```sql
SELECT cu.customer_id,
       cu.customer_name,
       cu.city
FROM customers cu
LEFT JOIN shipments s ON cu.customer_id = s.customer_id
WHERE s.shipment_id IS NULL;
```

| customer_id | customer_name | city |
| --- | --- | --- |
| 3 | Kavin | Coimbatore |

### 7. Shipments That Have No Delivery Events Recorded (LEFT JOIN)

```sql
SELECT s.shipment_id,
       s.status,
       s.ship_date
FROM shipments s
LEFT JOIN delivery_events de ON s.shipment_id = de.shipment_id
WHERE de.event_id IS NULL;
```

| shipment_id | status | ship_date |
| --- | --- | --- |
| 1002 | Delivered | 2026-10-02 |
| 1004 | In Transit | 2026-10-05 |

### 8. Total Revenue and Average Shipping Cost per Carrier (INNER JOIN)

```sql
SELECT c.carrier_name,
       COUNT(s.shipment_id) AS shipments_count,
       SUM(s.shipping_cost) AS total_revenue,
       ROUND(AVG(s.shipping_cost), 2) AS avg_shipping_cost
FROM carriers c
INNER JOIN shipments s ON c.carrier_id = s.carrier_id
GROUP BY c.carrier_id, c.carrier_name
ORDER BY total_revenue DESC;
```

| carrier_name | shipments_count | total_revenue | avg_shipping_cost |
| --- | --- | --- | --- |
| BlueWing Cargo | 2 | 4000.00 | 2000.00 |
| FastTrack Express | 2 | 3000.00 | 1500.00 |

### 9. Pairs of Employees Working in the Same Hub (Self Join – INNER JOIN)

```sql
SELECT e1.employee_name AS employee_1,
       e2.employee_name AS employee_2,
       h.hub_name
FROM employees e1
INNER JOIN employees e2
    ON e1.hub_id = e2.hub_id
   AND e1.employee_id < e2.employee_id
INNER JOIN hubs h ON e1.hub_id = h.hub_id;
```

| employee_1 | employee_2 | hub_name |
| --- | --- | --- |
| Suresh | Meena | Chennai Hub |
| Suresh | Anitha | Chennai Hub |
| Meena | Anitha | Chennai Hub |

### 10. All Destination Hubs with Latest Delivery Date (RIGHT JOIN)

```sql
SELECT dh.hub_name AS destination_hub,
       COUNT(s.shipment_id) AS inbound_shipments,
       MAX(s.delivered_date) AS latest_delivery_date
FROM shipments s
RIGHT JOIN hubs dh ON s.dest_hub_id = dh.hub_id
GROUP BY dh.hub_id, dh.hub_name;
```

| destination_hub | inbound_shipments | latest_delivery_date |
| --- | --- | --- |
| Chennai Hub | 2 | 2026-10-06 |
| Salem Hub | 1 | 2026-10-04 |
| Coimbatore Hub | 1 | 2026-10-09 |

---

## Part 2 – Subqueries Using IN, EXISTS, ANY, and ALL

### 11. Customers Who Shipped to Every Hub (NOT EXISTS – Double Negation)

```sql
SELECT cu.customer_id,
       cu.customer_name
FROM customers cu
WHERE NOT EXISTS (
    SELECT 1
    FROM hubs h
    WHERE NOT EXISTS (
        SELECT 1
        FROM shipments s
        WHERE s.customer_id = cu.customer_id
          AND s.dest_hub_id = h.hub_id
    )
);
```

| customer_id | customer_name |
| --- | --- |
| 1 | Arun |

### 12. Carriers Whose Average Delay Is Above the Overall Average (Subquery with AVG)

```sql
SELECT c.carrier_name,
       ROUND(AVG(DATEDIFF(s.delivered_date, s.expected_date)), 2) AS avg_delay_days
FROM carriers c
INNER JOIN shipments s ON c.carrier_id = s.carrier_id
WHERE s.delivered_date IS NOT NULL
GROUP BY c.carrier_id, c.carrier_name
HAVING AVG(DATEDIFF(s.delivered_date, s.expected_date)) > (
    SELECT AVG(DATEDIFF(delivered_date, expected_date))
    FROM shipments
    WHERE delivered_date IS NOT NULL
);
```

| carrier_name | avg_delay_days |
| --- | --- |
| BlueWing Cargo | 4.00 |

### 13. Customers Who Have Shipped Using `FastTrack Express` (IN)

```sql
SELECT customer_id,
       customer_name
FROM customers
WHERE customer_id IN (
    SELECT s.customer_id
    FROM shipments s
    INNER JOIN carriers c ON s.carrier_id = c.carrier_id
    WHERE c.carrier_name = 'FastTrack Express'
);
```

| customer_id | customer_name |
| --- | --- |
| 1 | Arun |

### 14. Shipments Costing More Than ANY Shipment Sent from `Salem Hub` (ANY)

```sql
SELECT shipment_id,
       shipping_cost
FROM shipments
WHERE shipping_cost > ANY (
    SELECT s.shipping_cost
    FROM shipments s
    INNER JOIN hubs h ON s.origin_hub_id = h.hub_id
    WHERE h.hub_name = 'Salem Hub'
);
```

| shipment_id | shipping_cost |
| --- | --- |
| 1002 | 1800.00 |
| 1003 | 2500.00 |

### 15. Shipments Costing More Than ALL Shipments by `FastTrack Express` (ALL)

```sql
SELECT shipment_id,
       shipping_cost
FROM shipments
WHERE shipping_cost > ALL (
    SELECT s.shipping_cost
    FROM shipments s
    INNER JOIN carriers c ON s.carrier_id = c.carrier_id
    WHERE c.carrier_name = 'FastTrack Express'
);
```

| shipment_id | shipping_cost |
| --- | --- |
| 1003 | 2500.00 |

---

## Part 3 – Rewrite Two Subqueries as Joins (Readability & Performance)

### Rewrite 1: Customers Who Used `FastTrack Express`

**Subquery form:**
```sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_id IN (
    SELECT s.customer_id
    FROM shipments s
    INNER JOIN carriers c ON s.carrier_id = c.carrier_id
    WHERE c.carrier_name = 'FastTrack Express'
);
```

**Join form:**
```sql
SELECT DISTINCT cu.customer_id, cu.customer_name
FROM customers cu
INNER JOIN shipments s ON cu.customer_id = s.customer_id
INNER JOIN carriers c ON s.carrier_id = c.carrier_id
WHERE c.carrier_name = 'FastTrack Express';
```

### Rewrite 2: Customers with No Shipments

**Subquery form:**
```sql
SELECT cu.customer_id, cu.customer_name
FROM customers cu
WHERE NOT EXISTS (
    SELECT 1
    FROM shipments s
    WHERE s.customer_id = cu.customer_id
);
```

**Join form (Anti-Join):**
```sql
SELECT cu.customer_id, cu.customer_name
FROM customers cu
LEFT JOIN shipments s ON cu.customer_id = s.customer_id
WHERE s.shipment_id IS NULL;
```

**Comparison:**
- **Readability:** The `IN` / `NOT EXISTS` subquery reads closer to plain English (*"customers where there is no shipment"*), and avoids needing `DISTINCT` to remove duplicates.
- **Performance:** On small tables, execution times are nearly identical. On larger indexed datasets, MySQL 8.x's optimizer often converts `IN` / `EXISTS` into semi-joins and `NOT EXISTS` into anti-joins automatically, making `EXISTS` / `LEFT JOIN ... IS NULL` very close in speed. Always verify with `EXPLAIN ANALYZE`.

---

## Part 4 – Nested Subquery: Second-Highest Shipping Cost per Hub

```sql
SELECT h.hub_name AS origin_hub,
       s.shipment_id,
       s.shipping_cost AS second_highest_cost
FROM shipments s
INNER JOIN hubs h ON s.origin_hub_id = h.hub_id
WHERE s.shipping_cost = (
    SELECT MAX(s2.shipping_cost)
    FROM shipments s2
    WHERE s2.origin_hub_id = s.origin_hub_id
      AND s2.shipping_cost < (
          SELECT MAX(s3.shipping_cost)
          FROM shipments s3
          WHERE s3.origin_hub_id = s.origin_hub_id
      )
)
ORDER BY h.hub_name;
```

| origin_hub | shipment_id | second_highest_cost |
| --- | --- | --- |
| Chennai Hub | 1001 | 1200.00 |
| Salem Hub | 1004 | 1500.00 |

---

## Part 5 – Join-Choice Table

| Q# | Business Question | Join Type Chosen | Reason |
|---|---|---|---|
| 1 | Shipments delayed > 2 days with carrier names | `INNER JOIN` | Only shipments with a valid matching carrier and delivery date are needed. |
| 2 | Hubs with no outbound shipments | `LEFT JOIN` | Must keep all hubs from the left table and filter where `shipment_id IS NULL`. |
| 3 | Employees with their supervisors | Self `LEFT JOIN` | Employee-supervisor is in the same table; `LEFT JOIN` keeps top-level managers with `NULL` supervisor. |
| 4 | Shipments with customer, origin & destination hub | Multiple `INNER JOIN` | Every shipment must have a valid customer, origin hub, and destination hub. |
| 5 | All carriers including unused carriers | `RIGHT JOIN` | Demonstrates preserving all rows from the right table (`carriers`) even when no shipments match. |
| 6 | Customers with no shipments | `LEFT JOIN` | Preserves all customers and identifies unmatched ones using `IS NULL`. |
| 7 | Shipments with no delivery events | `LEFT JOIN` | Anti-join pattern finds shipments missing any matching rows in `delivery_events`. |
| 8 | Total revenue & average cost per carrier | `INNER JOIN` | Aggregating only carriers that actually handled shipments. |
| 9 | Employee pairs in the same hub | Self `INNER JOIN` | Compares rows within `employees`; `e1.employee_id < e2.employee_id` avoids self-pairs and duplicate reverse pairs. |
| 10 | Destination hubs with latest delivery date | `RIGHT JOIN` | Preserves every destination hub even if it has zero inbound shipments. |
