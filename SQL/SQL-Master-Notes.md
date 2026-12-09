# SQL Master Notes (BI / Business Analyst Edition)

* **Status:** Continuous Development
* **Goal:** A practical reference for querying, reporting and analysis, written for PostgreSQL, with SQL Server (T-SQL) differences marked.
* **Legend:** 🟦 **T-SQL** = what changes in SQL Server. Anything not marked works the same in both.

---

## Core Principles
* Readability over "clever" code. Someone else (or future you) must understand it.
* Use CTEs (`WITH`) to break complex logic into named steps.
* Check your numbers: row counts before and after every join, and totals against a known source.
* Think about `NULL` in every filter, join and calculation.
* Performance basics: filter early, select only the columns you need, and read the query plan (`EXPLAIN`) before adding indexes. Indexes speed up reads but slow down writes.

---

## Table of Contents
* [1. Basic Commands and Execution Order](#1-basic-commands-and-execution-order)
* [2. Data Types](#2-data-types)
* [3. Operators and NULL](#3-operators-and-null)
    * [Text Match](#text-match)
* [4. Functions](#4-functions)
    * [Aggregate Functions](#aggregate-functions)
    * [String Functions](#string-functions)
    * [Date Functions](#date-functions)
<<<<<<< HEAD
    * [Conversion and NULL Functions](#conversion-and-null-functions)
* [5. Key Concepts](#5-key-concepts)
    * [Aliases](#aliases)
    * [CASE](#case)
    * [Joins](#joins)
    * [GROUP BY and HAVING](#group-by-and-having)
    * [Subqueries](#subqueries)
    * [CTEs](#ctes)
    * [Set Operators](#set-operators)
    * [Window Functions](#window-functions)
    * [Data Quality Checks](#data-quality-checks)
    * [Star Schema](#star-schema)
* [6. Examples](#6-examples)
* [7. Dialect Cheat Sheet](#7-dialect-cheat-sheet)
=======
    * [Conversion Functions](#conversion-functions)
* [5. Key Concepts Explained](#5-key-concepts)
   * [Aliases](#the-rules-of-aliases)
   * [Logic with CASE](#logic-with-case)
   * [Joins](#joins)
   * [Group by](#group-by)
* [6. Example](#6-example)

## 1. Basic Commands
The fundamental building blocks of every query.

* `SELECT`: Specifies which columns to retrieve.
* `DISTINCT`: Removes duplicate rows from the final result set.
* `CASE -> END`: Handles "If-Then" logic within a query.
* `FROM`: Specifies the table to pull data from.
* `JOIN`: Used to combine rows from two or more tables based on a related column.
* `WHERE`: Filters rows based on a specific condition.
* `GROUP BY`: Collapses rows into summary categories (used with math functions).
* `ORDER BY`: Sorts the results 
  * `ASC`: in ascending order (by default).
  * `DESC`: in descending order.
## 2. Data Types

### Core Data Types 

| Category | SQLite Type | Description | Example |
| :--- | :--- | :--- | :--- |
| **Integers** | `INTEGER` | Whole numbers. Best for IDs and quantities. | `15`, `2500` |
| **Decimals** | `REAL` | Numbers with decimals. Use for Money/Sales. | `99.95`, `0.15` |
| **Text** | `TEXT` | Any string of characters. | `'iPhone'`, `'USA'` |
| **Binary** | `BINARY`, `VARBINARY`, `BLOB` | "Binary Large Object". Used for images or files. | `0x1A2B3C...` |
| **Empty** | `NULL` | Represents missing or unknown data. | `NULL` |

### Dates & Time
*SQLite stores dates as strings. Always use the ISO format for sorting.*

| Format | Storage Class | Recommended ISO Format | Example |
| :--- | :--- | :--- | :--- |
| **Date** | `TEXT` | `'YYYY-MM-DD'` | `'2026-03-24'` |
| **DateTime** | `TEXT` | `'YYYY-MM-DD HH:MM:SS'` | `'2026-03-24 21:00:00'` |
>>>>>>> 322618f (2026-12-08 21:01:34 M .obsidian/appearance.json .obsidian/workspace.json SQL/SQL-Master-Notes.md)

---

## 1. Basic Commands and Execution Order

| Command | Purpose |
| :--- | :--- |
| `SELECT` | Which columns / calculations to return. |
| `DISTINCT` | Removes duplicate **rows** (the whole row, not one column). |
| `FROM` | The table to read. |
| `JOIN ... ON` | Combines rows from two tables using a shared key. |
| `WHERE` | Filters **rows** before grouping. |
| `GROUP BY` | Collapses rows into groups (used with aggregate functions). |
| `HAVING` | Filters **groups** after aggregation. |
| `ORDER BY` | Sorts the result. `ASC` (default) or `DESC`. |
| `LIMIT n` | Returns only the first n rows. 🟦 T-SQL: `SELECT TOP n ...` |

### Written order vs. execution order
You **write** a query in one order, but the database **runs** it in another:

| Written order | Logical execution order |
| :--- | :--- |
| 1. `SELECT` | 1. `FROM` / `JOIN` |
| 2. `FROM` / `JOIN` | 2. `WHERE` |
| 3. `WHERE` | 3. `GROUP BY` |
| 4. `GROUP BY` | 4. `HAVING` |
| 5. `HAVING` | 5. `SELECT` (aliases are created here) |
| 6. `ORDER BY` | 6. `ORDER BY` |
| 7. `LIMIT` | 7. `LIMIT` / `TOP` |

**Why it matters:** `WHERE` runs before `SELECT`, so you **cannot** use a column alias in `WHERE`. `ORDER BY` runs after, so aliases work there.

---

## 2. Data Types

### Core types

| Category | PostgreSQL | 🟦 T-SQL | Notes |
| :--- | :--- | :--- | :--- |
| Whole numbers | `INTEGER`, `BIGINT` | `INT`, `BIGINT` | IDs, counts. |
| Exact decimals | `NUMERIC(p,s)` | `DECIMAL(p,s)` | **Use for money.** Exact, no rounding surprises. |
| Approximate decimals | `DOUBLE PRECISION` | `FLOAT` | Fast but inexact. Avoid for money. |
| Text | `TEXT`, `VARCHAR(n)` | `VARCHAR(n)`, `NVARCHAR(n)` | `NVARCHAR` stores Unicode. |
| True/False | `BOOLEAN` | `BIT` (1/0) | |
| Date | `DATE` | `DATE` | `'2026-03-24'` |
| Date and time | `TIMESTAMP` | `DATETIME2` | `'2026-03-24 21:00:00'` |
| Binary data | `BYTEA` | `VARBINARY` | Files, images. Rare in analysis. |

`NULL` is not a type. It is a **value** meaning "missing or unknown", and any column can hold it.

> Always write dates in ISO format `'YYYY-MM-DD'`. It is unambiguous and sorts correctly.

> **SQLite note:** SQLite has no real date type. Dates are stored as `TEXT`, `REAL` or `INTEGER`.

---

## 3. Operators and NULL

| Operator | Meaning |
| :--- | :--- |
| `=`, `<>` (or `!=`) | Equal, not equal |
| `>`, `<`, `>=`, `<=` | Comparisons |
| `AND` | Both conditions true |
| `OR` | Either condition true |
| `NOT` | Reverses a condition |
| `IN (v1, v2)` | Matches any value in a list |
| `NOT IN (v1, v2)` | Matches none of the values |
| `BETWEEN x AND y` | Within a range, **inclusive** of both ends |
| `IS NULL` / `IS NOT NULL` | Tests for missing values |

**Precedence:** `AND` is evaluated before `OR`. Use parentheses to be explicit:
```sql
WHERE (country = 'Mexico' OR country = 'Canada') AND status = 'Active'
```

### NULL rules (very common source of wrong numbers)
* `NULL = NULL` is **not true**. Always use `IS NULL`.
* Any comparison with `NULL` returns unknown, so the row is filtered out. `WHERE col <> 'X'` **drops** rows where `col` is `NULL`.
* `NOT IN (...)` returns **no rows** if the list contains a `NULL`. Prefer `NOT EXISTS` or filter the `NULL`s out.
* `COUNT(*)` counts rows. `COUNT(col)` skips `NULL`s. `SUM` and `AVG` also ignore `NULL`s.
* Arithmetic with `NULL` gives `NULL` (`5 + NULL` is `NULL`). Use `COALESCE`.

### Text match

| Operator | Match |
| :--- | :--- |
| `=` | Exact match |
| `LIKE` | Pattern match with wildcards |
| `ILIKE` | Case-insensitive `LIKE` (PostgreSQL only) |

| Wildcard | Meaning |
| :--- | :--- |
| `%` | Any number of characters (including none) |
| `_` | Exactly one character |

```sql
WHERE name LIKE 'A%'        -- starts with A
WHERE name LIKE '%ing'      -- ends with ing
WHERE name LIKE '%data%'    -- contains data
WHERE code LIKE 'A_C'       -- A, any one character, C

-- Emails ending in @gmail.com
SELECT * FROM users WHERE email LIKE '%@gmail.com';
```

> **Case sensitivity depends on the database.** PostgreSQL: `=` and `LIKE` are case-sensitive (use `ILIKE` or `LOWER()`). 🟦 T-SQL: case-insensitive by default (depends on collation). To be safe, compare `LOWER(col) = 'france'`.

---

## 4. Functions

### Aggregate Functions
Collapse many rows into one value. Used in `SELECT`, `HAVING` and `ORDER BY`. Any non-aggregated column in `SELECT` must be in `GROUP BY`.

| Function | Description |
| :--- | :--- |
| `COUNT(*)` | Number of rows |
| `COUNT(col)` | Number of non-`NULL` values |
| `COUNT(DISTINCT col)` | Number of unique non-`NULL` values |
| `SUM(col)` | Total |
| `AVG(col)` | Average (ignores `NULL`s) |
| `MIN(col)` / `MAX(col)` | Smallest / largest |

### String Functions

| Function | Description |
| :--- | :--- |
| `UPPER(t)` / `LOWER(t)` | Change case |
| `a \|\| b` or `CONCAT(a, b)` | Join strings. 🟦 T-SQL: `a + b` or `CONCAT(a, b)` |
| `TRIM(t)` | Remove spaces at both ends |
| `LENGTH(t)` | Number of characters. 🟦 T-SQL: `LEN(t)` |
| `REPLACE(t, old, new)` | Swap text |
| `SUBSTRING(t, start, len)` | Extract part of text (position starts at 1) |
| `LEFT(t, n)` / `RIGHT(t, n)` | First / last n characters |
| `SPLIT_PART(t, delim, n)` | nth piece of a delimited string (PostgreSQL). 🟦 T-SQL: `STRING_SPLIT` |

> `CONCAT` treats `NULL` as empty text. `||` and `+` return `NULL` if any part is `NULL`.

### Date Functions

| Task | PostgreSQL | 🟦 T-SQL |
| :--- | :--- | :--- |
| Today | `CURRENT_DATE` | `CAST(GETDATE() AS DATE)` |
| Now | `NOW()` | `GETDATE()` |
| Get year/month | `EXTRACT(YEAR FROM d)` | `YEAR(d)`, `MONTH(d)` |
| Round to month start | `DATE_TRUNC('month', d)` | `DATETRUNC(month, d)` (SQL Server 2022+) or `DATEFROMPARTS(YEAR(d), MONTH(d), 1)` |
| Add time | `d + INTERVAL '7 days'` | `DATEADD(day, 7, d)` |
| Days between | `end_date - start_date` (for `DATE` types) | `DATEDIFF(day, start_date, end_date)` |
| Format as text | `TO_CHAR(d, 'YYYY-MM')` | `FORMAT(d, 'yyyy-MM')` |
| Last day of month | `DATE_TRUNC('month', d) + INTERVAL '1 month - 1 day'` | `EOMONTH(d)` |

> Grouping by month: use `DATE_TRUNC('month', order_date)` (not just `EXTRACT(MONTH ...)`), so January 2025 and January 2026 are not merged.

### Conversion and NULL Functions

| Function | Description |
| :--- | :--- |
| `CAST(value AS type)` | Convert type. PostgreSQL also allows `value::type` |
| `COALESCE(a, b, ...)` | First non-`NULL` value (replace `NULL` with a default) |
| `NULLIF(a, b)` | Returns `NULL` if `a = b`. Used to **avoid divide-by-zero**: `x / NULLIF(y, 0)` |
| `ROUND(num, digits)` | Round a number |

> **Integer division trap:** `5 / 2` returns `2` in both databases. For percentages, force decimals: `100.0 * a / b` or `CAST(a AS NUMERIC) / b`.

---

## 5. Key Concepts

### Aliases
Aliases are temporary nicknames.

| Type | `AS` needed? | Example |
| :--- | :--- | :--- |
| Table alias | Optional (usually omitted) | `FROM customers c` |
| Column alias | Technically optional, **always use it** | `SELECT price * qty AS revenue` |

* Prefer `snake_case` names with no quotes: `total_staff`. Double quotes make names case-sensitive and force you to quote them every time. 🟦 T-SQL uses `[square brackets]` for special names.
* Single quotes `'text'` are for **values**. Double quotes `"name"` are for **names** (columns, tables, aliases).
* Aliases cannot be used in `WHERE` (see execution order). They can be used in `ORDER BY`.

### CASE
Adds if/then logic. Starts with `CASE`, ends with `END`.

```sql
CASE
    WHEN salary > 70000 THEN 'Senior'
    WHEN salary > 50000 THEN 'Mid-Level'
    ELSE 'Entry-Level'
END AS role_level
```
* Conditions are checked **top to bottom**, and the **first match wins**.
* Without `ELSE`, no match returns `NULL`.
* Common trick, conditional sum: `SUM(CASE WHEN status = 'Returned' THEN 1 ELSE 0 END)`.

### Joins
Joins link tables using a shared **key**.

| Join | Returns |
| :--- | :--- |
| `INNER JOIN` | Only rows with a match in **both** tables |
| `LEFT JOIN` | **All** rows from the left table, plus matches from the right (`NULL` where none) |
| `RIGHT JOIN` | All rows from the right table, plus matches from the left (rarely used; swap the tables and use `LEFT`) |
| `FULL JOIN` | All rows from **both**, matched where possible |
| `CROSS JOIN` | Every combination of rows (rows A × rows B) |
| Self join | A table joined to itself (e.g., employee and manager) using two aliases |

**Watch out:**
* **Row explosion:** joining on a non-unique key multiplies rows and inflates `SUM`s. Always compare row counts before and after.
* **LEFT JOIN + WHERE:** a filter on the right table in `WHERE` turns it into an inner join. Put it in the `ON` clause instead.
* Find rows with **no match**: `LEFT JOIN ... WHERE right.id IS NULL`.

### GROUP BY and HAVING
`GROUP BY` collapses rows into groups so you can calculate totals per group.

> In standard SQL (PostgreSQL, SQL Server), every column in `SELECT` that is not inside an aggregate function **must** be in `GROUP BY`, or the query fails. (Some databases, like SQLite and old MySQL, allow it and return arbitrary values, which is dangerous.)

* `WHERE` filters rows **before** grouping. `HAVING` filters groups **after**.
```sql
SELECT dept_id, COUNT(*) AS staff
FROM people
WHERE status = 'Active'      -- row filter
GROUP BY dept_id
HAVING COUNT(*) >= 5;        -- group filter
```
* PostgreSQL lets you write `GROUP BY 1, 2` (column positions). 🟦 T-SQL does not. Repeat the expression instead.

### Subqueries
A query inside another query, always in parentheses.

* **Uncorrelated:** independent of the outer query. Conceptually runs once.
  `WHERE salary > (SELECT AVG(salary) FROM people)`
* **Correlated:** references the outer query, so it runs per outer row. Can be slow.
* `EXISTS (SELECT 1 FROM ... WHERE ...)` checks if matching rows exist and is NULL-safe. Prefer it over `NOT IN`.
* For anything long, use a CTE instead (more readable).

### CTEs
A `WITH` clause gives a query a name so you can build in readable steps.

```sql
WITH active_staff AS (
    SELECT id, dept_id, salary
    FROM people
    WHERE status = 'Active'
),
dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_salary
    FROM active_staff
    GROUP BY dept_id
)
SELECT a.id, a.salary, d.avg_salary
FROM active_staff a
INNER JOIN dept_avg d ON a.dept_id = d.dept_id;
```
* Separate multiple CTEs with commas. `WITH` is written only once.

### Set Operators
Stack the results of two queries (same number of columns, compatible types).

| Operator | Result |
| :--- | :--- |
| `UNION ALL` | All rows, including duplicates (faster, **use by default**) |
| `UNION` | All rows, duplicates removed |
| `INTERSECT` | Rows in both |
| `EXCEPT` | Rows in the first, not the second (🟦 also `EXCEPT` in T-SQL; Oracle uses `MINUS`) |

### Window Functions
Calculate across related rows **without collapsing them** (unlike `GROUP BY`). Syntax: `function() OVER (PARTITION BY ... ORDER BY ...)`.

| Function | Purpose |
| :--- | :--- |
| `ROW_NUMBER()` | Unique rank 1, 2, 3... (no ties) |
| `RANK()` | Rank with ties; leaves gaps (1, 1, 3) |
| `DENSE_RANK()` | Rank with ties; no gaps (1, 1, 2) |
| `LAG(col, n)` / `LEAD(col, n)` | Value from n rows before / after |
| `SUM(col) OVER (ORDER BY ...)` | Running total |
| `AVG(col) OVER (ORDER BY ... ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` | Moving average (3 rows) |
| `NTILE(4)` | Split into 4 equal buckets (quartiles) |

* `PARTITION BY` restarts the calculation for each group (like `GROUP BY` without collapsing). `ORDER BY` sets the order inside the window.
* Window functions run after `WHERE`/`GROUP BY`, so you **cannot filter on them directly**. Wrap in a CTE, then filter.

### Data Quality Checks
Run these before trusting any analysis:

```sql
-- Duplicates on a supposed-unique key
SELECT email, COUNT(*) FROM customers GROUP BY email HAVING COUNT(*) > 1;

-- Missing values per column
SELECT COUNT(*) AS total_rows, COUNT(email) AS non_null_emails FROM customers;

-- Orphan rows (orders without a matching customer)
SELECT o.* FROM orders o
LEFT JOIN customers c ON o.customer_id = c.id
WHERE c.id IS NULL;

-- Date range sanity check
SELECT MIN(order_date), MAX(order_date) FROM orders;
```

### Star Schema
The structure behind most BI tools (Power BI, Tableau, etc.).
* **Fact table:** events or transactions (sales, orders), with numbers to measure and foreign keys. Many rows.
* **Dimension tables:** descriptive context (customers, products, dates, regions). Fewer rows.
* Reports join one fact table to its dimensions. **Grain** = what one row in the fact table represents (e.g., one order line). Always know the grain before you aggregate.

---

## 6. Examples

### Example 1: Headcount by department and level
```sql
WITH staff AS (
    SELECT
        p.id,
        d.dept_name,
        CASE
            WHEN p.salary > 70000 THEN 'Senior'
            WHEN p.salary > 50000 THEN 'Mid-Level'
            ELSE 'Entry-Level'
        END AS role_level
    FROM people p
    INNER JOIN departments d ON p.dept_id = d.id
    WHERE p.status = 'Active'
)
SELECT
    dept_name,
    role_level,
    COUNT(*) AS total_staff
FROM staff
GROUP BY dept_name, role_level
HAVING COUNT(*) >= 2
ORDER BY total_staff DESC;
```

### Example 2: Monthly revenue, growth and running total (PostgreSQL)
```sql
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS revenue
    FROM orders
    WHERE status = 'Completed'
    GROUP BY DATE_TRUNC('month', order_date)
),
with_prev AS (
    SELECT
        month,
        revenue,
        LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
        SUM(revenue) OVER (ORDER BY month) AS running_total
    FROM monthly
)
SELECT
    month,
    revenue,
    ROUND(100.0 * (revenue - prev_revenue) / NULLIF(prev_revenue, 0), 1) AS mom_growth_pct,
    running_total
FROM with_prev
ORDER BY month;
```
🟦 T-SQL: use `DATETRUNC(month, order_date)` (SQL Server 2022+) or `DATEFROMPARTS(YEAR(order_date), MONTH(order_date), 1)`.

### Example 3: Top 3 products per category
```sql
WITH ranked AS (
    SELECT
        category,
        product_name,
        SUM(amount) AS revenue,
        ROW_NUMBER() OVER (PARTITION BY category ORDER BY SUM(amount) DESC) AS rn
    FROM sales
    GROUP BY category, product_name
)
SELECT category, product_name, revenue
FROM ranked
WHERE rn <= 3
ORDER BY category, rn;
```

### Example 4: Remove duplicates (keep the newest row per email)
```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at DESC) AS rn
    FROM customers
)
SELECT * FROM ranked WHERE rn = 1;
```

---

## 7. Dialect Cheat Sheet

| Task | PostgreSQL | 🟦 T-SQL (SQL Server) | SQLite |
| :--- | :--- | :--- | :--- |
| Limit rows | `LIMIT 10` | `SELECT TOP 10 ...` | `LIMIT 10` |
| Join strings | `a \|\| b` | `a + b` | `a \|\| b` |
| String length | `LENGTH(t)` | `LEN(t)` | `LENGTH(t)` |
| Current date | `CURRENT_DATE` | `CAST(GETDATE() AS DATE)` | `DATE('now')` |
| Year of date | `EXTRACT(YEAR FROM d)` | `YEAR(d)` | `strftime('%Y', d)` |
| Days between | `d2 - d1` | `DATEDIFF(day, d1, d2)` | `julianday(d2) - julianday(d1)` |
| Add days | `d + INTERVAL '7 days'` | `DATEADD(day, 7, d)` | `DATE(d, '+7 days')` |
| Case-insensitive match | `ILIKE` | default (collation) | `LIKE` (ASCII) |
| Cast shortcut | `x::INT` | n/a, use `CAST` | n/a, use `CAST` |
| Quote a name | `"name"` | `[name]` | `"name"` |
| `FULL JOIN` | yes | yes | 3.39+ only |
