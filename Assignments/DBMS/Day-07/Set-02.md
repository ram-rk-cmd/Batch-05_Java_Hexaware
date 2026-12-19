# Day 7 – Joins and Subqueries – MySQL 8.4 LTS
## Set 2 – Bank Loan Portfolio
<img width="230" height="56" alt="set2_q13" src="https://github.com/user-attachments/assets/9551d0ab-f5d9-4972-8005-c65323a4f790" />
<img width="316" height="56" alt="set2_q12" src="https://github.com/user-attachments/assets/d0a5727e-bfc7-4215-aed0-847546712c54" />
<img width="513" height="82" alt="set2_q11" src="https://github.com/user-attachments/assets/4b6dfc1c-9a1e-41d1-80fc-10de06d17e24" />
<img width="374" height="82" alt="set2_q10" src="https://github.com/user-attachments/assets/1200a1a3-89e1-42bd-9343-8d37370a1850" />
<img width="438" height="134" alt="set2_q09" src="https://github.com/user-attachments/assets/3edf35a6-3b6a-40b3-86fa-0ad4ffa14573" />
<img width="350" height="108" alt="set2_q08" src="https://github.com/user-attachments/assets/2f4bc9a3-db2c-43ce-b1ad-b6af8036b3c2" />
<img width="396" height="56" alt="set2_q07" src="https://github.com/user-attachments/assets/1c7d402f-0579-4ac2-b5d7-3548b9147714" />
<img width="418" height="134" alt="set2_q06" src="https://github.com/user-attachments/assets/5093e7f1-a177-4697-849f-0094bd0081dc" />
<img width="327" height="56" alt="set2_q05" src="https://github.com/user-attachments/assets/4232cd9c-ae71-4af9-a21d-300c2bc5eaf7" />
<img width="321" height="56" alt="set2_q04" src="https://github.com/user-attachments/assets/dd764861-bf0c-4d0f-ae44-9de90ae6424f" />
<img width="482" height="134" alt="set2_q03" src="https://github.com/user-attachments/assets/e8d62234-f32f-4a88-9a62-632b488d5f2e" />
<img width="342" height="82" alt="set2_q02" src="https://github.com/user-attachments/assets/046f3605-59ff-43da-9957-55c048b77839" />
<img width="690" height="82" alt="set2_q01" src="https://github.com/user-attachments/assets/f79c5e50-4411-46e8-8a0e-b63027b4ae37" />
<img width="306" height="56" alt="set2_q14" src="https://github.com/user-attachments/assets/b202462b-ce09-4c5e-ab88-ce9ae6c6a382" />

### Database Setup

```sql
CREATE DATABASE IF NOT EXISTS BankLoanDB;
USE BankLoanDB;

CREATE TABLE branches (
    branch_id INT PRIMARY KEY,
    branch_name VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    city VARCHAR(50) NOT NULL,
    phone VARCHAR(15)
);

CREATE TABLE loans (
    loan_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    branch_id INT NOT NULL,
    loan_type VARCHAR(30) NOT NULL,
    loan_amount DECIMAL(12,2) NOT NULL,
    disbursed_date DATE NOT NULL,
    overdue_instalments INT DEFAULT 0,
    status VARCHAR(20) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id)
);

CREATE TABLE repayments (
    repayment_id INT PRIMARY KEY,
    loan_id INT NOT NULL,
    payment_date DATE NOT NULL,
    amount_paid DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (loan_id) REFERENCES loans(loan_id)
);

CREATE TABLE guarantors (
    guarantor_link_id INT PRIMARY KEY,
    loan_id INT NOT NULL,
    guarantor_customer_id INT NOT NULL,
    relationship VARCHAR(30),
    FOREIGN KEY (loan_id) REFERENCES loans(loan_id),
    FOREIGN KEY (guarantor_customer_id) REFERENCES customers(customer_id)
);
```

### Sample Data

**1. Branches**

```sql
INSERT INTO branches VALUES
(1, 'Chennai Main', 'Chennai'),
(2, 'Salem West', 'Salem'),
(3, 'Coimbatore North', 'Coimbatore');
```

**2. Customers**

```sql
INSERT INTO customers VALUES
(1, 'Arun', 'Chennai', '9876543210'),
(2, 'Priya', 'Salem', '9876543211'),
(3, 'Kavin', 'Coimbatore', '9876543212');
```

**3. Loans**

```sql
INSERT INTO loans VALUES
(501, 1, 1, 'Home Loan', 2500000.00, '2025-01-15', 0, 'Active'),
(502, 1, 2, 'Car Loan', 800000.00, '2025-06-10', 4, 'Overdue'),
(503, 2, 2, 'Personal Loan', 300000.00, '2025-08-20', 5, 'Overdue'),
(504, 2, 1, 'Education Loan', 600000.00, '2025-09-01', 0, 'Active');
```

*(Note: Branch 3 – Coimbatore North has no loans; Customer 3 – Kavin has no loans; Customers 1 and 2 have loans in more than one branch.)*

**4. Repayments**

```sql
INSERT INTO repayments VALUES
(1, 501, CURDATE() - INTERVAL 15 DAY, 25000.00),
(2, 502, CURDATE() - INTERVAL 90 DAY, 15000.00),
(3, 503, CURDATE() - INTERVAL 75 DAY, 10000.00);
```

*(Note: Loan 504 has no repayments at all; Loans 502 and 503 have no repayments in the last 60 days.)*

**5. Guarantors**

```sql
INSERT INTO guarantors VALUES
(1, 501, 2, 'Sister'),
(2, 502, 3, 'Friend'),
(3, 503, 1, 'Colleague');
```

*(Note: Customers 1 and 2 are both borrowers and guarantors.)*

---

## Part 1 – Ten Business Questions

### 1. Loans Overdue by More Than 3 Instalments with Customer and Branch Names

```sql
SELECT l.loan_id,
       c.customer_name,
       b.branch_name,
       l.loan_type,
       l.overdue_instalments,
       l.loan_amount
FROM loans l
INNER JOIN customers c ON l.customer_id = c.customer_id
INNER JOIN branches b ON l.branch_id = b.branch_id
WHERE l.overdue_instalments > 3;
```

| loan_id | customer_name | branch_name | loan_type | overdue_instalments | loan_amount |
| --- | --- | --- | --- | --- | --- |
| 502 | Arun | Salem West | Car Loan | 4 | 800000.00 |
| 503 | Priya | Salem West | Personal Loan | 5 | 300000.00 |

### 2. Customers with Loans in More Than One Branch

```sql
SELECT c.customer_id,
       c.customer_name,
       COUNT(DISTINCT l.branch_id) AS branch_count
FROM customers c
INNER JOIN loans l ON c.customer_id = l.customer_id
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(DISTINCT l.branch_id) > 1;
```

| customer_id | customer_name | branch_count |
| --- | --- | --- |
| 1 | Arun | 2 |
| 2 | Priya | 2 |

### 3. Guarantors Who Are Also Borrowers (Self Join via `loans` / `guarantors`)

```sql
SELECT DISTINCT c.customer_id,
       c.customer_name,
       g.loan_id AS guaranteed_loan_id,
       l.loan_id AS own_loan_id
FROM guarantors g
INNER JOIN loans l ON g.guarantor_customer_id = l.customer_id
INNER JOIN customers c ON c.customer_id = g.guarantor_customer_id
WHERE g.loan_id <> l.loan_id;
```

| customer_id | customer_name | guaranteed_loan_id | own_loan_id |
| --- | --- | --- | --- |
| 2 | Priya | 501 | 503 |
| 2 | Priya | 501 | 504 |
| 1 | Arun | 503 | 501 |
| 1 | Arun | 503 | 502 |

### 4. Branches with No Loans (LEFT JOIN)

```sql
SELECT b.branch_id,
       b.branch_name,
       b.city
FROM branches b
LEFT JOIN loans l ON b.branch_id = l.branch_id
WHERE l.loan_id IS NULL;
```

| branch_id | branch_name | city |
| --- | --- | --- |
| 3 | Coimbatore North | Coimbatore |

### 5. Customers with No Loans (LEFT JOIN)

```sql
SELECT c.customer_id,
       c.customer_name,
       c.city
FROM customers c
LEFT JOIN loans l ON c.customer_id = l.customer_id
WHERE l.loan_id IS NULL;
```

| customer_id | customer_name | city |
| --- | --- | --- |
| 3 | Kavin | Coimbatore |

### 6. Total Loan Amount and Total Repaid Amount per Loan (LEFT JOIN)

```sql
SELECT l.loan_id,
       c.customer_name,
       l.loan_amount,
       COALESCE(SUM(r.amount_paid), 0) AS total_repaid
FROM loans l
INNER JOIN customers c ON l.customer_id = c.customer_id
LEFT JOIN repayments r ON l.loan_id = r.loan_id
GROUP BY l.loan_id, c.customer_name, l.loan_amount;
```

| loan_id | customer_name | loan_amount | total_repaid |
| --- | --- | --- | --- |
| 501 | Arun | 2500000.00 | 25000.00 |
| 502 | Arun | 800000.00 | 15000.00 |
| 503 | Priya | 300000.00 | 10000.00 |
| 504 | Priya | 600000.00 | 0.00 |

### 7. Loans with Zero Repayments Recorded (LEFT JOIN)

```sql
SELECT l.loan_id,
       c.customer_name,
       l.loan_amount,
       l.status
FROM loans l
INNER JOIN customers c ON l.customer_id = c.customer_id
LEFT JOIN repayments r ON l.loan_id = r.loan_id
WHERE r.repayment_id IS NULL;
```

| loan_id | customer_name | loan_amount | status |
| --- | --- | --- | --- |
| 504 | Priya | 600000.00 | Active |

### 8. All Branches with Loan Count and Total Exposure (RIGHT JOIN)

```sql
SELECT b.branch_name,
       COUNT(l.loan_id) AS total_loans,
       COALESCE(SUM(l.loan_amount), 0) AS total_exposure
FROM loans l
RIGHT JOIN branches b ON l.branch_id = b.branch_id
GROUP BY b.branch_id, b.branch_name;
```

| branch_name | total_loans | total_exposure |
| --- | --- | --- |
| Chennai Main | 2 | 3100000.00 |
| Salem West | 2 | 1100000.00 |
| Coimbatore North | 0 | 0.00 |

### 9. Loans with Their Borrower and Guarantor Names

```sql
SELECT l.loan_id,
       b_cust.customer_name AS borrower_name,
       g_cust.customer_name AS guarantor_name,
       g.relationship
FROM loans l
INNER JOIN customers b_cust ON l.customer_id = b_cust.customer_id
LEFT JOIN guarantors g ON l.loan_id = g.loan_id
LEFT JOIN customers g_cust ON g.guarantor_customer_id = g_cust.customer_id;
```

| loan_id | borrower_name | guarantor_name | relationship |
| --- | --- | --- | --- |
| 501 | Arun | Priya | Sister |
| 502 | Arun | Kavin | Friend |
| 503 | Priya | Arun | Colleague |
| 504 | Priya | NULL | NULL |

### 10. Active Loans and Latest Repayment Date per Customer

```sql
SELECT c.customer_name,
       l.loan_id,
       MAX(r.payment_date) AS latest_repayment_date
FROM customers c
INNER JOIN loans l ON c.customer_id = l.customer_id
LEFT JOIN repayments r ON l.loan_id = r.loan_id
WHERE l.status = 'Active'
GROUP BY c.customer_name, l.loan_id;
```

| customer_name | loan_id | latest_repayment_date |
| --- | --- | --- |
| Arun | 501 | 2026-12-04 |
| Priya | 504 | NULL |

---

## Part 2 – Correlated & Uncorrelated Subqueries

### 11. Customers Whose Total Loan Exposure Exceeds Their Branch Average (Correlated Subquery)

```sql
SELECT l.customer_id,
       c.customer_name,
       l.branch_id,
       SUM(l.loan_amount) AS customer_branch_exposure
FROM loans l
INNER JOIN customers c ON l.customer_id = c.customer_id
GROUP BY l.customer_id, c.customer_name, l.branch_id
HAVING SUM(l.loan_amount) > (
    SELECT AVG(l2.loan_amount)
    FROM loans l2
    WHERE l2.branch_id = l.branch_id
);
```

| customer_id | customer_name | branch_id | customer_branch_exposure |
| --- | --- | --- | --- |
| 1 | Arun | 1 | 2500000.00 |
| 1 | Arun | 2 | 800000.00 |

### 12. Loans Above the Overall Bank Average Loan Amount (Uncorrelated Subquery)

```sql
SELECT l.loan_id,
       c.customer_name,
       l.loan_amount
FROM loans l
INNER JOIN customers c ON l.customer_id = c.customer_id
WHERE l.loan_amount > (
    SELECT AVG(loan_amount)
    FROM loans
);
```

| loan_id | customer_name | loan_amount |
| --- | --- | --- |
| 501 | Arun | 2500000.00 |

---

## Part 3 – EXISTS and NOT EXISTS

### 13. Customers with a Loan but NO Repayment in the Last 60 Days

```sql
SELECT c.customer_id,
       c.customer_name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM loans l
    WHERE l.customer_id = c.customer_id
)
AND NOT EXISTS (
    SELECT 1
    FROM loans l
    INNER JOIN repayments r ON l.loan_id = r.loan_id
    WHERE l.customer_id = c.customer_id
      AND r.payment_date >= CURDATE() - INTERVAL 60 DAY
);
```

| customer_id | customer_name |
| --- | --- |
| 2 | Priya |

---

## Part 4 – Nested Subquery

### 14. Branches Whose Highest Loan Is Greater Than the Average of All Branch Maximums

```sql
SELECT b.branch_id,
       b.branch_name,
       MAX(l.loan_amount) AS highest_loan
FROM branches b
INNER JOIN loans l ON b.branch_id = l.branch_id
GROUP BY b.branch_id, b.branch_name
HAVING MAX(l.loan_amount) > (
    SELECT AVG(branch_max)
    FROM (
        SELECT MAX(loan_amount) AS branch_max
        FROM loans
        GROUP BY branch_id
    ) AS bm
);
```

| branch_id | branch_name | highest_loan |
| --- | --- | --- |
| 1 | Chennai Main | 2500000.00 |

---

## Part 5 – Justification Note

- **`INNER JOIN`** was used when only matched records matter (e.g., overdue loans with customer and branch details, multi-branch borrowers).
- **`LEFT JOIN`** was used to preserve all entities and detect missing relationships (e.g., branches with no loans, customers with no loans, loans with no repayments, loans with optional guarantors).
- **`RIGHT JOIN`** was used in Q8 to ensure branches with zero loans still appear in the portfolio summary.
- **Self-reference / Role-playing joins (`customers` as `b_cust` and `g_cust`)** resolved both borrower and guarantor names from the same table.
- **Correlated subquery (Q11)** compares each customer's exposure against *their own branch's* average, whereas the **uncorrelated subquery (Q12)** computes a single bank-wide average once.
- **`EXISTS` + `NOT EXISTS` (Q13)** avoids duplicate rows from joins and handles absence checks safely even when `NULL` values exist.
- **Nested derived-table subquery (Q14)** first computes each branch's maximum loan (`GROUP BY branch_id`) and then averages those maximums in the outer subquery.
