# SQL Notes - Expanded Edition

> **Relational Databases, Queries, Joins, Window Functions & Optimization**  
> Source PDF: [`SQL_Notes_Expanded.pdf`](../SQL_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** SQL, RDBMS, Joins, CTE, Window Functions, Indexing, Transactions

## Table of Contents

- [Page 1 — SQL Introduction & RDBMS](#page-1--sql-introduction--rdbms)
- [Page 2 — Database Design & ERD](#page-2--database-design--erd)
- [Page 3 — Database Normalization](#page-3--database-normalization)
- [Page 4 — SQL Data Types Guide](#page-4--sql-data-types-guide)
- [Page 5 — SQL Execution Order](#page-5--sql-execution-order)
- [Page 6 — Practice Schema (Used in Notes)](#page-6--practice-schema-used-in-notes)
- [Page 7 — DDL: Databases & Schemas](#page-7--ddl-databases--schemas)
- [Page 8 — CREATE & ALTER TABLE](#page-8--create--alter-table)
- [Page 9 — SQL Constraints](#page-9--sql-constraints)
- [Page 10 — Foreign Keys](#page-10--foreign-keys)
- [Page 11 — DML: INSERT/UPDATE/DEL](#page-11--dml-insertupdatedel)
- [Page 12 — SELECT Fundamentals](#page-12--select-fundamentals)
- [Page 13 — WHERE Filtering](#page-13--where-filtering)
- [Page 14 — AND, OR, IN & BETWEEN](#page-14--and-or-in--between)
- [Page 15 — LIKE & Wildcards](#page-15--like--wildcards)
- [Page 16 — NULL & 3-Valued Logic](#page-16--null--3-valued-logic)
- [Page 17 — ORDER BY & Pagination](#page-17--order-by--pagination)
- [Page 18 — CASE & Type Casting](#page-18--case--type-casting)
- [Page 19 — String Functions](#page-19--string-functions)
- [Page 20 — Math & Date Functions](#page-20--math--date-functions)
- [Page 21 — Aggregate Functions](#page-21--aggregate-functions)
- [Page 22 — GROUP BY & HAVING](#page-22--group-by--having)
- [Page 23 — INNER JOIN](#page-23--inner-join)
- [Page 24 — LEFT, RIGHT & FULL JOIN](#page-24--left-right--full-join)
- [Page 25 — SELF, CROSS & NATURAL](#page-25--self-cross--natural)
- [Page 26 — UNION, INTERSECT & EXCEPT](#page-26--union-intersect--except)
- [Page 27 — Visual Join Guide](#page-27--visual-join-guide)
- [Page 28 — SQL Subqueries](#page-28--sql-subqueries)
- [Page 29 — EXISTS & Correlated](#page-29--exists--correlated)
- [Page 30 — CTEs & Recursive WITH](#page-30--ctes--recursive-with)
- [Page 31 — Window Functions (1)](#page-31--window-functions-1)
- [Page 32 — Ranking & LAG / LEAD](#page-32--ranking--lag--lead)
- [Page 33 — Window Frames](#page-33--window-frames)
- [Page 34 — Views & Materialized](#page-34--views--materialized)
- [Page 35 — Transactions & ACID](#page-35--transactions--acid)
- [Page 36 — Isolation & Locks](#page-36--isolation--locks)
- [Page 37 — Indexes & B-Trees](#page-37--indexes--b-trees)
- [Page 38 — EXPLAIN & Tuning](#page-38--explain--tuning)
- [Page 39 — Procedures & Triggers](#page-39--procedures--triggers)
- [Page 40 — Analytics, Pivot & JSON](#page-40--analytics-pivot--json)
- [Page 41 — Security, DCL & SQLi](#page-41--security-dcl--sqli)
- [Page 42 — Production SQL Recipes](#page-42--production-sql-recipes)

---

## Page 1 — SQL Introduction & RDBMS

*Structured Query Language, Relational Tables, Sub-Languages & SQL Dialects*

### 1. What is SQL?

- **SQL** (*Structured Query Language*) is the universal language for storing, querying & managing **Relational Databases (RDBMS)**.
- First standardized by **ANSI/ISO** in 1986; based on E. F. Codd's Relational Model.
- SQL is declarative: you specify **WHAT** data you want, and the Query Optimizer decides **HOW** to fetch it fastest!

### 2. Relational Table Anatomy

- Data lives in structured **Tables** made of strongly-typed **Columns (Fields)** and **Rows (Records)**.

| id (PK) | name | city | tier |
|---|---|---|---|
| 1 | Ada | Delhi | Gold |
| 2 | Bob | Pune | Silver |
| 3 | Cara | Delhi | Gold |

### 3. The 5 SQL Sub-Languages

- **DQL (Query):** SELECT
- **DDL (Structure):** CREATE, ALTER, DROP
- **DML (Data):** INSERT, UPDATE, DELETE
- **TCL (Transactions):** COMMIT, ROLLBACK
- **DCL (Security):** GRANT, REVOKE

### 4. Popular SQL Dialects (Same Core!)

| Database | Strength | Auto-ID Keyword |
|---|---|---|
| PostgreSQL | Rich types, strict ANSI, JSONB | GENERATED / SERIAL |
| MySQL / MariaDB | Fast web apps (LAMP/Laravel) | AUTO_INCREMENT |
| SQLite | Zero-config embedded file DB | INTEGER PRIMARY KEY |
| SQL Server (T-SQL) | Enterprise .NET / Azure BI | IDENTITY(1,1) |

### 5. SQL vs NoSQL (Document/Key-Value)

| Aspect | SQL (RDBMS) | NoSQL (e.g. MongoDB) |
|---|---|---|
| Schema | Strict typed tables | Flexible schema-less docs |
| Relations | Native JOINs & Foreign Keys | Embedded docs / lookups |
| Transactions | Full multi-row ACID | Limited / higher overhead |
| Best For | Finance, Orders, ERP, SaaS | Logs, Catalogs, Rapid Cache |

### 6. First Query Demo

```sql
SELECT name, city FROM customers WHERE tier = 'Gold' ORDER BY name;
```

**Output:**

```text
Ada | Delhi
Cara | Delhi
```

### 7. Key Principles

- ✅ Keywords (`SELECT`, `FROM`) are case-insensitive — **UPPERCASE** them cleanly!
- ✅ End SQL statements with a semicolon `;`.
- ✅ Master standard ANSI SQL first — 90% transfers unchanged across Postgres, MySQL, SQLite & Oracle.

---

## Page 2 — Database Design & ERD

*Entities, Keys, Cardinality (1:1, 1:N, M:N) & Relational Schema Modeling*

### 1. Entities, Attributes & Keys

- **Entity → Table:** A noun (`Customer`, `Order`, `Product`).
- **Attribute → Column:** Property (`email`, `price`, `created_at`).
- **Primary Key (PK):** Uniquely identifies every row (`id`); never `NULL` & never changes.
- **Foreign Key (FK):** Points to a parent PK (`orders.cust_id → customers.id`) enforcing integrity.

### 2. Natural vs Surrogate Primary Keys

| Key Type | Example | Pros & Cons |
|---|---|---|
| Surrogate Key | id BIGINT, UUID | Never changes, compact FK links |
| Natural Key | email, SSN, SKU | Human meaning, painful if edited! |
| Composite Key | (order_id, prod_id) | Ideal PK on M:N junction tables |

> [!NOTE]
> Best practice: Use an immutable surrogate `id` as PK, and add `UNIQUE` on `email`/`SKU`!

### 3. Three Cardinality Relationships

| Relationship | Real-World Example | How SQL Models It |
|---|---|---|
| One-to-One (1:1) | User <-> Passport / Profile | Place UNIQUE FK on child referencing parent PK |
| One-to-Many (1:N) | Customer -> Orders | Add Foreign Key cust_id on the 'Many' (orders) table! |
| Many-to-Many (M:N) | Students <-> Courses | Create a **Junction Table** (enrollments) with 2 FKs! |

### 4. Modeling Many-to-Many (M:N) Junction

```mermaid
flowchart LR
    N0["orders — (id PK)"] --> N1["order_items — (order_id, prod_id)"]
    N1 --> N2["products — (id PK)"]
```

- The bridge table `order_items` splits `M:N` into **two `1:N` links**, also storing extra attributes like `qty` & `unit_price`!

### 5. Clean Naming Conventions

- ✅ **Lowercase `snake_case`:** `order_items`, `created_at` (zero quoting headaches!).
- ✅ **Timestamps on every entity:** `created_at`, `updated_at` in UTC.
- ✅ **Foreign key naming:** `<parent_singular>_id` (`customer_id`).
- ✅ **Booleans:** `is_active`, `has_paid` prefix clearly.

### 6. Common Modeling Mistakes

- ❌ Storing comma-separated IDs `'1,4,9'` inside a single text column!
- ❌ Repeating numbered columns `item1, item2, item3` instead of a child table.
- ❌ Deleting parent rows without deciding `CASCADE` vs soft-delete (`deleted_at`).

### 7. Key Points

- ✅ Put the Foreign Key on the **'Many'** side in `1:N`.
- ✅ Resolve every **M:N** relationship with a junction table.
- ✅ Use surrogate `id` PKs + `UNIQUE` business keys.

---

## Page 3 — Database Normalization

*Eliminating Redundancy & Data Anomalies (1NF, 2NF, 3NF & BCNF)*

### 1. Why Normalize? (Stopping 3 Anomalies)

- **Update Anomaly:** Changing a customer's city in 1 of 5 order rows leaves stale copies elsewhere.
- **Insert Anomaly:** Cannot store a new product until someone buys it.
- **Delete Anomaly:** Deleting the last order accidentally wipes out product details!

### 2. Unnormalized Table (0NF Violation)

| ord_id | cust_name | items (Multi-Value!) | city |
|---|---|---|---|
| 101 | Ada | Pen, Book | Delhi |
| 102 | Ada | Bag | Delhi (duplicated!) |

> [!NOTE]
> **Fix:** Break repeating lists & redundant attributes cleanly across tables!

### 3. Step-by-Step Normal Forms

| Form | Strict Rule to Satisfy | Concrete Fix Applied |
|---|---|---|
| 1NF (Atomic) | No repeating groups/arrays; 1 atomic value per cell; PK exists | Split comma list 'Pen, Book' into separate rows in order_items |
| 2NF (Full PK) | In 1NF + No partial dependency on part of a composite PK | Move prod_name out of (order_id, prod_id) into products(id, name) |
| 3NF (No Transitive) | In 2NF + Non-key columns depend ONLY on PK, not other columns | Move city_name / dept_name keyed by zip/dept_id into own table |
| BCNF | Every determinant is a candidate superkey (strict 3NF) | Split overlapping composite candidate keys cleanly |

### 4. Clean 3NF Result Tables

**Normalized Schema (Zero Duplicate Text):**

```sql
CREATE TABLE customers (id INT PK, name TEXT, zip CHAR(6));
CREATE TABLE orders    (id INT PK, cust_id INT FK);
CREATE TABLE products  (id INT PK, title TEXT, price DECIMAL);
CREATE TABLE order_items (ord_id INT, prod_id INT, qty INT);
```

### 5. When to Intentionally Denormalize

- ✅ **Snapshots at Time of Purchase:** Copy `unit_price` into `order_items` so later price hikes don't alter past invoices!
- ✅ **Read-Heavy Analytics / Warehouses:** Pre-joined Star Schemas / summary counters reduce expensive runtime `JOIN`s.

### 6. Classic Mantra to Remember

> [!NOTE]
> Every non-key column must depend on **"The Key (1NF), The Whole Key (2NF), and Nothing But The Key (3NF)"** — *so help me Codd!*

### 7. Key Points

- ✅ **1NF:** One single atomic value per cell.
- ✅ **2NF:** Eliminate partial dependencies on composite keys.
- ✅ **3NF:** Eliminate transitive `A -> B -> C` dependencies.
- ✅ Aim for **3NF** on OLTP transactional databases cleanly.

---

## Page 4 — SQL Data Types Guide

*Exact Numbers, Floating Point, Strings, Dates, Booleans, UUID & JSON*

### 1. 1. Numeric Types (Exact vs Approximate)

| Type | Range / Precision | Use When |
|---|---|---|
| SMALLINT / INT | 2B / 4B (~2.1B max) | Ages, quantities, counters |
| BIGINT | 8-byte integer | User/Order IDs at scale! |
| DECIMAL(p, s) | Exact base-10 (e.g. (10,2)) | Money, tax, prices ONLY! |
| FLOAT / DOUBLE | IEEE binary approx | Scientific / GPS / sensors |

### 2. 2. String Types (CHAR vs VARCHAR vs TEXT)

| Type | Storage | Best For |
|---|---|---|
| CHAR(n) | Fixed padding to n | Country codes ('IN', 'US'), hashes |
| VARCHAR(n) | Variable up to n chars | Names, emails, titles |
| TEXT | Large variable text | Articles, comments, descriptions |

> [!NOTE]
> **Tip:** Don't compare `DECIMAL` money with `FLOAT` — binary floats fail `0.1 + 0.2 == 0.3`!

### 3. 3. Date & Time Types

| Type | Format Example | Notes |
|---|---|---|
| DATE | 2026-12-12 | Calendar date only |
| TIME | 14:30:00 | Time of day |
| TIMESTAMP / DATETIME | 2026-12-12 14:30:00 | Always store in UTC! |
| TIMESTAMPTZ (PG) | 2026-12-12T14:30Z | Timezone-aware instant |

### 4. 4. Boolean, Binary, UUID & JSON

| Type | Purpose | Dialect Mapping |
|---|---|---|
| BOOLEAN | TRUE / FALSE | PG bool; MySQL TINYINT(1); SQLite 0/1 |
| UUID | 128-bit unique ID | PG uuid native; MySQL BINARY(16)/CHAR(36) |
| JSON / JSONB | Structured doc | PG JSONB (indexed!); MySQL JSON |
| BLOB / BYTEA | Raw binary bytes | Store files on S3/disk + save URL instead! |

### 5. Choosing Right Types Saves Speed & Space

- ✅ Pick the **smallest exact type** that safely fits future growth (`BIGINT` for fast-growing logs/transactions!).
- ✅ Store timestamps in **UTC** and format for user's timezone in app code.
- ✅ Store phone numbers/ZIP codes as `VARCHAR` (not `INT` — ints strip leading `0` in `00701`!).

### 6. Common Type Mistakes

- ❌ Using `INT` primary key when table may exceed 2.14 billion rows (`BIGINT` avoids painful migrations!).
- ❌ Using `FLOAT`/`DOUBLE` for invoices/balances (rounding drift errors!).
- ❌ Storing dates as `'12-10-2026'` strings (breaks range sorting & `BETWEEN`!).

---

## Page 5 — SQL Execution Order

*Written Syntax vs Logical Evaluation Pipeline — Why Aliases Work in ORDER BY Only!*

### 1. Written Order vs Logical Execution Order

```mermaid
flowchart LR
    N0["1. FROM / JOIN — Assemble Rows"] --> N1["2. WHERE — Filter Raw Rows"]
    N1 --> N2["3. GROUP BY — Make Buckets"]
    N2 --> N3["4. HAVING — Filter Groups"]
    N3 --> N4["5. SELECT — Compute & Alias"]
    N4 --> N5["6. ORDER BY — Sort & Limit"]
```

> [!WARNING]
> **Critical Insight:** SQL does NOT execute `SELECT` first! `FROM -> JOIN -> WHERE -> GROUP BY -> HAVING` ALL run **BEFORE** `SELECT` aliases even exist!

### 2. Full Query Clause Sequence

| Step | Clause | What It Does |
|---|---|---|
| 1 | FROM / JOIN | Identifies base tables & merges rows on ON |
| 2 | WHERE | Discards raw rows failing predicate (pre-group) |
| 3 | GROUP BY | Collapses rows into grouped buckets |
| 4 | HAVING | Filters aggregated groups (COUNT/SUM) |
| 5 | SELECT / Window | Evaluates expressions, aggregates & OVER() |
| 6 | DISTINCT | Deduplicates projected result rows |
| 7 | ORDER BY | Sorts output (CAN use SELECT aliases!) |
| 8 | LIMIT / OFFSET | Slices top/page rows cleanly |

### 3. Why Column Aliases Fail in WHERE!

- ❌ `SELECT total * 1.1 AS gross FROM orders WHERE gross > 200;` → Error! `gross` doesn't exist yet during Step 2 WHERE!

- ✅ Repeat expression in `WHERE`, wrap in a CTE (`WITH`), OR alias in `ORDER BY gross DESC` (Step 7 runs AFTER Step 5!).

```sql
SELECT id, total * 2 AS dbl FROM orders WHERE total * 2 > 300 ORDER BY dbl DESC;
```

**Output:**

```text
104 | 800.0
101 | 500.0
```

### 4. Database Query Engine Pipeline

```mermaid
flowchart LR
    N0["SQL Text"] --> N1["Parser — Syntax/AST"]
    N1 --> N2["Optimizer — Cost Plan"]
    N2 --> N3["Executor — Scan/Index"]
```

- The **Cost-Based Optimizer** chooses Index Seek vs Table Scan & Join order using table statistics.

### 5. Key Takeaways

- ✅ Filter early in `WHERE` (reduces work before `GROUP BY` and sorting!).
- ✅ `SELECT` aliases are visible in `ORDER BY` (and MySQL/SQLite `GROUP BY`/`HAVING`), **never** in standard `WHERE`.
- ✅ Window functions (`OVER()`) run in Step 5 **after** `WHERE`/`GROUP BY`.

---

## Page 6 — Practice Schema (Used in Notes)

*Clean 4-Table Relational Dataset for Testing Joins, Aggregations & Window Functions*

### 1. customers & orders (1:N Relation)

**DDL Schema:**

```sql
CREATE TABLE customers (
  id INT PRIMARY KEY, name VARCHAR(50), city VARCHAR(40), tier VARCHAR(20)
);
CREATE TABLE orders (
  id INT PRIMARY KEY, cust_id INT, total DECIMAL(10,2),
  status VARCHAR(20), order_date DATE,
  FOREIGN KEY (cust_id) REFERENCES customers(id)
);
```

### 2. employees & products Tables

**Self-Join & Analytics Dataset:**

```sql
CREATE TABLE employees (
  id INT PRIMARY KEY, name VARCHAR(50), dept VARCHAR(30),
  salary INT, manager_id INT NULL
);
CREATE TABLE products (
  id INT PRIMARY KEY, title VARCHAR(60), category VARCHAR(30), price DECIMAL(10,2)
);
```

### 3. customers Data Rows

| id | name | city | tier |
|---|---|---|---|
| 1 | Ada | Delhi | Gold |
| 2 | Bob | Pune | Silver |
| 3 | Cara | Delhi | Gold |
| 4 | Dev | Mumbai | NULL |

### 4. orders Data Rows

| id | cust_id | total | status | order_date |
|---|---|---|---|---|
| 101 | 1 | 250.0 | paid | 2026-10-01 |
| 102 | 1 | 150.0 | paid | 2026-10-05 |
| 103 | 2 | 90.0 | pending | 2026-10-08 |
| 104 | 3 | 400.0 | paid | 2026-10-10 |

### 5. employees Data Rows (Self-Join Ready)

| id | name | dept | salary | manager_id |
|---|---|---|---|---|
| 1 | Elena | Eng | 120 | NULL |
| 2 | Farid | Eng | 95 | 1 |
| 3 | Gita | Sales | 80 | 1 |
| 4 | Hari | Sales | 80 | 3 |

### 6. Why This Dataset Exercises Everything

- ✅ Customer `4` (`Dev`) has **0 orders** & `NULL` tier — great for testing `LEFT JOIN`, `IS NULL` & `COALESCE`!
- ✅ `orders` has multiple paid rows per customer (`1` has 2) — great for `GROUP BY`, `HAVING` & Window rankings!
- ✅ `employees` contains a hierarchy (`manager_id`) + tied salaries (`80`, `80`) — great for `SELF JOIN`, `RANK()` & `DENSE_RANK()`!

---

## Page 7 — DDL: Databases & Schemas

*CREATE DATABASE, DROP DATABASE, Schemas/Namespaces & Collations*

> [!TIP]
> Always specify UTF-8 character encoding (utf8mb4 in MySQL, UTF8 in Postgres) when creating databases!

### 1. What is DDL?

- **Data Definition Language** creates & modifies database objects (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`).
- Note: Many engines auto-commit DDL immediately (cannot easily rollback in MySQL/Oracle — Postgres allows transactional DDL!).

### 2. CREATE DATABASE / SCHEMA

**Syntax:**

```sql
CREATE DATABASE IF NOT EXISTS shop_db
  CHARACTER SET utf8mb4;
```

- `IF NOT EXISTS` prevents errors on re-run scripts cleanly.

### 3. Switching & Listing Databases

| Dialect | Select DB | List DBs |
|---|---|---|
| MySQL | USE shop_db; | SHOW DATABASES; |
| PostgreSQL | \c shop_db | \l |
| SQL Server | USE shop_db; | SELECT name FROM sys.databases; |
| SQLite | File IS the DB! | .databases |

### 4. Schemas (Logical Namespaces)

- In Postgres/SQL Server, a **Schema** groups tables inside 1 DB (`sales.orders`, `hr.employees`, default `public`/`dbo`).
- In MySQL, `CREATE SCHEMA` is an alias for `CREATE DATABASE`.

**Postgres Schema:**

```sql
CREATE SCHEMA IF NOT EXISTS billing;
CREATE TABLE billing.invoices (id INT PRIMARY KEY);
```

### 5. Character Sets & Collations

- **Charset:** Defines valid characters (`UTF8` / `utf8mb4` supports emojis + all languages).
- **Collation:** Defines sorting & case equality (`_ci` = case-insensitive, `_cs`/`_bin` = case-sensitive).

> [!NOTE]
> Postgres defaults to case-sensitive strings; MySQL `utf8mb4_unicode_ci` treats `'Ada' = 'ada'`!

### 6. DROP DATABASE (Irreversible!)

**Syntax:**

```sql
DROP DATABASE IF EXISTS temp_test;
```

- Deletes ALL tables, views, triggers & rows permanently — zero undo prompt in CLI!

### 7. Creating Comments & Metadata

**Self-Documenting DDL (PostgreSQL):**

```sql
COMMENT ON TABLE customers IS 'Verified CRM accounts';
```

### 8. Standard Information Schema

- Query metadata about your own tables portably via `INFORMATION_SCHEMA`:

**Inspect All Tables:**

```sql
SELECT table_name, table_type
FROM information_schema.tables
WHERE table_schema = 'public';
```

### 9. Temporary Tables (Per Session)

- Exist ONLY for current session and drop automatically on disconnect!

```sql
CREATE TEMP TABLE scratch (x INT);
INSERT INTO scratch VALUES (99);
SELECT x FROM scratch;
```

**Output:**

```text
99
```

### 10. Identifier Quoting Across Dialects

| Dialect | Quote Char | Avoid Reserve Words! |
|---|---|---|
| ANSI / Postgres / SQLite | "order" | Quote only if needed |
| MySQL | `order` | Prefer order_id names! |
| SQL Server | [order] | Avoid reserved table names |

### 11. Common DDL Mistakes

- ❌ Using MySQL's broken `utf8` (3-byte, drops emojis!) instead of `utf8mb4`.
- ❌ Running `DROP DATABASE` without double-checking active host/environment!

### 12. Key Points

- ✅ Guard setup scripts with `IF NOT EXISTS` / `IF EXISTS`.
- ✅ Always select full UTF-8 encoding at DB creation.
- ✅ Keep table & column names lowercase `snake_case` avoiding reserved words like `user`/`order`.

---

## Page 8 — CREATE & ALTER TABLE

*Defining Schemas, Copying Tables (CTAS), Modifying Columns & DROP vs TRUNCATE*

> [!TIP]
> Prefer CREATE TABLE IF NOT EXISTS and avoid destructive ALTER DROP COLUMN in prod without backups!

### 1. CREATE TABLE Syntax

**Full Structured Table Definition:**

```sql
CREATE TABLE IF NOT EXISTS accounts (
  id         INTEGER PRIMARY KEY,
  email      VARCHAR(120) NOT NULL UNIQUE,
  balance    DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
  is_active  BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. CTAS: Create Table As Select

- Clone query results directly into a brand new table!
- Add `WHERE 1 = 0` to copy structure ONLY (zero rows).

```sql
CREATE TABLE gold_vip AS
  SELECT id, name FROM customers WHERE tier = 'Gold';
SELECT COUNT(*) FROM gold_vip;
```

**Output:**

```text
2
```

### 3. ALTER TABLE — Adding & Dropping

**Add & Remove Columns:**

```sql
ALTER TABLE accounts ADD COLUMN phone VARCHAR(20);
ALTER TABLE accounts DROP COLUMN phone;
```

### 4. Renaming Columns & Tables

**Standard Rename Operations:**

```sql
ALTER TABLE accounts RENAME COLUMN email TO user_email;
ALTER TABLE accounts RENAME TO app_accounts;
```

### 5. Changing Data Types (Dialect Note)

| Dialect | Alter Column Type |
|---|---|
| PostgreSQL | ALTER TABLE t ALTER COLUMN c TYPE BIGINT; |
| MySQL | ALTER TABLE t MODIFY COLUMN c BIGINT; |
| SQL Server | ALTER TABLE t ALTER COLUMN c BIGINT; |

### 6. Adding / Dropping Constraints Later

**Named Constraint Modification:**

```sql
ALTER TABLE accounts ADD CONSTRAINT chk_bal CHECK (balance >= 0);
ALTER TABLE accounts DROP CONSTRAINT chk_bal;
```

### 7. DROP vs TRUNCATE vs DELETE

| Command | Removes... | Type | Resets Auto-ID? | Rollback? |
|---|---|---|---|---|
| DELETE FROM t [WHERE] | Filtered / all rows | DML | No | Yes (logged row-by-row) |
| TRUNCATE TABLE t | ALL rows instantaneously | DDL | Yes (usually) | Engine dependent |
| DROP TABLE t | Data + table structure + indexes | DDL | Table gone | PG yes; MySQL no |

### 8. Generated / Computed Columns

- Derived columns computed automatically (`STORED` on disk or `VIRTUAL` on read)!

**SQL Line Total:**

```sql
CREATE TABLE line (
  qty INT, price INT,
  total INT GENERATED ALWAYS AS (qty * price) STORED
);
```

### 9. Common Schema Change Pitfalls

- ❌ Adding a `NOT NULL` column without a `DEFAULT` to a table that ALREADY has rows (fails immediately!).
- ❌ Note: SQLite does not support `TRUNCATE TABLE` — use `DELETE FROM t;`!
- ❌ `ALTER TABLE` locking large 50M-row tables in production (use online migrations!).

### 10. Key Points

- ✅ Always include `DEFAULT` when adding `NOT NULL` columns to populated tables.
- ✅ `TRUNCATE` empties massive tables far faster than un-filtered `DELETE`.
- ✅ `CTAS` (`CREATE TABLE ... AS SELECT`) copies structure & rows without copying FKs/indexes.

---

## Page 9 — SQL Constraints

*NOT NULL, UNIQUE, PRIMARY KEY, Composite Keys, CHECK & DEFAULT*

> [!TIP]
> Enforce business rules with DB constraints — application checks alone can suffer race conditions!

### 1. Why Database Constraints?

- Guarantee data validity inside the DB regardless of whether inserts come from PHP, Python, admin scripts, or imports!

- NOT NULL
- UNIQUE
- PRIMARY KEY
- CHECK
- DEFAULT
- FOREIGN KEY

### 2. NOT NULL & DEFAULT

- `NOT NULL` rejects missing/`NULL` inserts.
- `DEFAULT` supplies fallback value when column omitted.

```sql
CREATE TEMP TABLE t (id INT, role TEXT NOT NULL DEFAULT 'user');
INSERT INTO t (id) VALUES (1);
SELECT id, role FROM t;
```

**Output:**

```text
1 | user
```

### 3. UNIQUE Constraint (Nullable Rule!)

- Prevents duplicate values across rows (auto-creates an index!).
- Note: Standard SQL treats `NULL != NULL`, so multiple `NULL`s ARE allowed in `UNIQUE` columns!

**Single & Multi-Col Unique:**

```sql
email VARCHAR(90) UNIQUE,
UNIQUE (tenant_id, username)
```

### 4. PRIMARY KEY (Single & Composite)

- `PRIMARY KEY` = **`UNIQUE + NOT NULL`** (max 1 per table!).
- Multiple columns can form ONE **Composite PK**:

**Composite PK:**

```sql
CREATE TABLE enrollments (
  student_id INT,
  course_id  INT,
  PRIMARY KEY (student_id, course_id)
);
```

### 5. CHECK Constraints (Domain Rules)

- Rejects rows failing any boolean condition (`INSERT` or `UPDATE`!).

```sql
CREATE TEMP TABLE prod (price INT CHECK (price > 0));
INSERT INTO prod VALUES (50);
SELECT price FROM prod;
```

**Output:**

```text
50
```

### 6. Multi-Column Named Constraints

- Name constraints via `CONSTRAINT <name>` for clear error logs and clean `DROP CONSTRAINT` later:

**Table-Level Rules:**

```sql
CREATE TABLE promo (
  starts DATE,
  ends   DATE,
  CONSTRAINT chk_dates CHECK (ends > starts),
  CONSTRAINT uq_code UNIQUE (starts, ends)
);
```

### 7. Primary Key vs Unique Key

| Aspect | PRIMARY KEY | UNIQUE |
|---|---|---|
| Allows NULL? | No (Never) | Yes (multiple NULLs OK) |
| Count Per Table | Strictly 1 | As many as needed |
| Index Created? | Yes (Clustered in InnoDB/MSSQL) | Yes (Unique secondary index) |
| Typical Use | Row identity (id) | email, slug, phone, national_id |

### 8. Auto-Incrementing PK Syntax

| DB Engine | Syntax |
|---|---|
| ANSI / PG 10+ | GENERATED ALWAYS AS IDENTITY |
| MySQL | INT AUTO_INCREMENT PRIMARY KEY |
| SQLite | INTEGER PRIMARY KEY |
| SQL Server | INT IDENTITY(1,1) PRIMARY KEY |

### 9. Constraint Violation Behavior

- If ANY row in a batch insert violates a constraint, the entire statement rolls back atomically (unless `ON CONFLICT` / upsert handling is specified!).

### 10. Common Constraint Mistakes

- ❌ Omitting `NOT NULL` on required columns (defaults to nullable!).
- ❌ Putting `CHECK (age >= 18)` in old MySQL `< 8.0.16` (was parsed & silently ignored before 8.0.16!).
- ❌ Using 2 `PRIMARY KEY` clauses on 2 columns instead of `PRIMARY KEY (a, b)`!

### 11. Key Points

- ✅ Constraints protect integrity at the lowest shared layer.
- ✅ `PRIMARY KEY` uniquely identifies rows and forbids `NULL`.
- ✅ Always name non-trivial `CHECK`/`UNIQUE` constraints cleanly.
- ✅ `CHECK (a < b)` can reference multiple columns at table level.

---

## Page 10 — Foreign Keys

*Referential Integrity, Parent–Child Links & ON DELETE / ON UPDATE Actions*

> [!TIP]
> Always create an index on your Foreign Key columns (Postgres does NOT index FKs automatically — MySQL does!)

### 1. What is a Foreign Key?

- Column(s) in a **Child** table referencing a `PRIMARY KEY` (or `UNIQUE`) in a **Parent** table.
- Prevents **orphan records** (e.g., an order for non-existent `cust_id = 999`).

```mermaid
flowchart LR
    N0["Parent: users — (id PK)"] --> N1["FK Link — user_id"]
    N1 --> N2["Child: orders — (user_id FK)"]
```

### 2. Defining a Foreign Key

**Column & Named Constraint Styles:**

```sql
CREATE TABLE order_items (
  id       INT PRIMARY KEY,
  order_id INT NOT NULL,
  prod_id  INT NOT NULL,
  CONSTRAINT fk_item_order FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  CONSTRAINT fk_item_prod  FOREIGN KEY (prod_id)  REFERENCES products(id) ON DELETE RESTRICT
);
```

### 3. Referential Actions (ON DELETE / UPDATE)

| Action | When Parent Row Is Deleted... | Best Use Case |
|---|---|---|
| RESTRICT / NO ACTION | Blocks parent delete (Error!) | Default safety on orders/invoices! |
| CASCADE | Auto-deletes all child rows too | order -> order_items, post -> comments |
| SET NULL | Sets child FK column to NULL (must allow NULL!) | user -> audit_logs, dept -> employee |
| SET DEFAULT | Sets child FK to column's DEFAULT value | Fallback default category |

### 4. SQLite FK Gotcha!

- Remember: **SQLite** parses `FOREIGN KEY` syntax cleanly but does NOT enforce it until you run `PRAGMA foreign_keys = ON;` per connection!

```sql
PRAGMA foreign_keys = ON;
CREATE TEMP TABLE p (id INT PRIMARY KEY);
CREATE TEMP TABLE c (pid INT REFERENCES p(id));
INSERT INTO p VALUES (1);
INSERT INTO c VALUES (1);
SELECT pid FROM c;
```

**Output:**

```text
1
```

### 5. Self-Referencing Foreign Key

- A table can reference its own PK (org hierarchies, nested category trees)!

**Org Tree FK:**

```sql
CREATE TABLE staff (
  id INT PRIMARY KEY,
  manager_id INT NULL REFERENCES staff(id) ON DELETE SET NULL
);
```

### 6. Insertion & Deletion Order Rules

1. **INSERT:** Parent row MUST exist FIRST (unless FK is `NULL` or `DEFERRABLE`).
2. **DELETE:** Delete Child rows FIRST (unless `CASCADE` or `SET NULL`), then Parent!
3. **DROP TABLE:** Drop Child table BEFORE Parent table!

### 7. Indexing Foreign Keys Matters!

- DB engines check FKs on parent deletes & updates, and apps `JOIN` on them constantly.
- **PostgreSQL & SQLite:** Do NOT auto-index FKs — add `CREATE INDEX` manually!

### 8. Soft Delete Alternative (deleted_at)

- For financial records (`invoices`), avoid `ON DELETE CASCADE`! Keep `RESTRICT` and set `deleted_at TIMESTAMP` instead.

### 9. Common FK Mistakes

- ❌ Mismatched types (`INT` FK referencing `BIGINT` PK, or unsigned vs signed in MySQL!) → fails creation!
- ❌ Setting `ON DELETE SET NULL` on a `NOT NULL` column!
- ❌ Putting `ON DELETE CASCADE` on `users -> financial_payments` (accidentally wipes audit history!).

### 10. Key Points

- ✅ FKs guarantee referential integrity across normalized tables.
- ✅ FK type & signedness must match Parent PK identically.
- ✅ Choose `CASCADE` vs `RESTRICT` vs `SET NULL` intentionally.
- ✅ Always index Foreign Key columns for fast `JOIN`s & deletes.

---

## Page 11 — DML: INSERT/UPDATE/DEL

*Adding Rows, Bulk Insert, Safe Updates, Upserts & RETURNING Clause*

> [!TIP]
> ALWAYS test your WHERE condition with SELECT * BEFORE running UPDATE or DELETE in production!

### 1. INSERT INTO (Explicit Columns!)

- Always list column names explicitly so future `ALTER TABLE ADD COLUMN` changes don't break inserts!

```sql
CREATE TEMP TABLE log (id INT, msg TEXT);
INSERT INTO log (id, msg) VALUES (1, 'Start'), (2, 'OK');
SELECT COUNT(*) FROM log;
```

**Output:**

```text
2
```

### 2. INSERT INTO ... SELECT (Copy Rows)

- Copy or transform filtered rows from one table into another in one set-based query!

**Archive Old Orders:**

```sql
INSERT INTO archived_orders (id, total)
SELECT id, total FROM orders WHERE order_date < '2026-01-01';
```

### 3. Upsert (INSERT OR UPDATE)

| Dialect | Upsert Syntax |
|---|---|
| PostgreSQL / SQLite | ON CONFLICT (id) DO UPDATE SET ... |
| MySQL | ON DUPLICATE KEY UPDATE col = VALUES(...) |
| ANSI / SQL Server | MERGE INTO target USING src ON ... |

```sql
CREATE TEMP TABLE kv (k TEXT PRIMARY KEY, v INT);
INSERT INTO kv VALUES ('a', 1), ('a', 9)
  ON CONFLICT(k) DO UPDATE SET v = excluded.v;
SELECT k, v FROM kv;
```

**Output:**

```text
a | 9
```

### 4. UPDATE ... SET ... WHERE

- Updates existing rows matching `WHERE`. Omit `WHERE` = overwrites EVERY row in table!

```sql
CREATE TEMP TABLE prod (id INT, price INT);
INSERT INTO prod VALUES (1, 100), (2, 200);
UPDATE prod SET price = price + 25 WHERE id = 2;
SELECT id, price FROM prod ORDER BY id;
```

**Output:**

```text
1 | 100
2 | 225
```

### 5. RETURNING Clause (PG / SQLite 3.35+)

- Return inserted/updated/deleted values in ONE round-trip (great for getting generated IDs!).

```sql
CREATE TEMP TABLE items (id INTEGER PRIMARY KEY, n TEXT);
INSERT INTO items (n) VALUES ('Desk') RETURNING id, n;
```

**Output:**

```text
1 | Desk
```

### 6. DELETE FROM ... WHERE

**Syntax:**

```sql
DELETE FROM table_name WHERE condition;
```

```sql
CREATE TEMP TABLE q (id INT);
INSERT INTO q VALUES (1), (2), (3);
DELETE FROM q WHERE id < 3;
SELECT id FROM q;
```

**Output:**

```text
3
```

### 7. Update/Delete Safety Protocol

1. Write `SELECT * FROM t WHERE ...` FIRST to verify affected rows.
2. Wrap inside `BEGIN; ... COMMIT/ROLLBACK;` so you can inspect count before committing!
3. Never run DML with an empty `WHERE` unless intentionally clearing table.

### 8. Multi-Table UPDATE / DELETE (PG vs MySQL)

**PostgreSQL FROM / ANSI Subquery:**

```sql
UPDATE orders SET status = 'vip'
WHERE cust_id IN (SELECT id FROM customers WHERE tier = 'Gold');
```

### 9. Batching Huge Millions-Row Deletes

- Deleting 10M rows in one transaction bloats logs & locks tables! Delete in small batches (`LIMIT 10000`) inside a loop.

### 10. Common DML Mistakes

- ❌ Running `UPDATE users SET role = 'guest';` missing `WHERE` (wipes all admin accounts!).
- ❌ Relying on positional `INSERT INTO t VALUES (...)` without column list.
- ❌ Forgetting SQL uses single quotes `'text'` for strings, NOT double quotes `"text"`!

### 11. Key Points

- ✅ Always specify target column names in `INSERT INTO`.
- ✅ Batch multi-row `VALUES (...), (...)` instead of 1,000 single `INSERT` calls.
- ✅ Preview `UPDATE`/`DELETE` predicates via `SELECT` + Transaction.
- ✅ Use `ON CONFLICT` / `MERGE` for atomic race-free upserts.

---

## Page 12 — SELECT Fundamentals

*Projection, Expressions, Aliases (AS), DISTINCT & Avoiding SELECT **

> [!TIP]
> Explicitly name only needed columns instead of SELECT * — saves network I/O and enables Index-Only Scans!

### 1. Basic SELECT Syntax

**Syntax:**

```sql
SELECT col1, col2 FROM table_name;
```

```sql
SELECT id, name FROM customers ORDER BY id;
```

**Output:**

```text
1 | Ada
2 | Bob
3 | Cara
4 | Dev
```

### 2. Column & Table Aliases (AS)

- `AS` renames result columns or shortens table names in joins.
- Quote multi-word aliases cleanly: `"Net Total"`.

```sql
SELECT c.name AS customer_name, c.city
FROM customers AS c WHERE c.id <= 2 ORDER BY c.id;
```

**Output:**

```text
Ada | Delhi
Bob | Pune
```

### 3. Calculated Expressions & Literals

- Compute math, string concatenation & constants inside `SELECT`.

```sql
SELECT id, total, total * 0.1 AS tax
FROM orders WHERE id IN (101, 104) ORDER BY id;
```

**Output:**

```text
101 | 250.0 | 25.0
104 | 400.0 | 40.0
```

### 4. Removing Duplicates: DISTINCT

- Applies to the **entire row combination** of columns listed after `DISTINCT`!

```sql
SELECT DISTINCT city FROM customers ORDER BY city;
```

**Output:**

```text
Delhi
Mumbai
Pune
```

### 5. Multi-Column DISTINCT Behavior

- Returns unique `(city, tier)` pairs — NOT just unique cities!

```sql
SELECT DISTINCT city, tier FROM customers
WHERE tier IS NOT NULL ORDER BY city;
```

**Output:**

```text
Delhi | Gold
Pune | Silver
```

### 6. Testing Queries Without FROM (DUAL)

| Dialect | Scalar Expression Test |
|---|---|
| PG / MySQL / SQLite | SELECT 10 + 5, UPPER('sql'); |
| Oracle (Needs DUAL!) | SELECT 10 + 5 FROM DUAL; |

```sql
SELECT 2 * 21 AS ans;
```

**Output:**

```text
42
```

### 7. Why Avoid SELECT * in App Code

- ❌ Fetches huge `TEXT`/`JSON` blobs unnecessarily, inflating RAM & latency.
- ❌ Blocks **Covering Index** (Index-Only) optimizations.
- ❌ Breaks positional column reads or leaks hidden fields (`password_hash`) if schema grows!

### 8. SQL Expression Precedence

1. Parentheses `( ... )`
2. Multiplication `*` / Division `/` / `%`
3. Addition `+` / Subtraction `-`

```sql
SELECT 2 + 3 * 4, (2 + 3) * 4;
```

**Output:**

```text
14 | 20
```

### 9. Integer Division Dialect Watch!

> [!NOTE]
> In Postgres/SQLite/SQL Server, `5 / 2` returns integer `2`! Multiply by `1.0`: `5 * 1.0 / 2 -> 2.5` (MySQL `5 / 2` returns `2.5000`).

### 10. Common SELECT Mistakes

- ❌ Writing `SELECT a, DISTINCT b` (`DISTINCT` must sit immediately after `SELECT`!).
- ❌ Using `AS alias` inside `WHERE` (remember execution order!).
- ❌ Expecting guaranteed row order without an explicit `ORDER BY`!

### 11. Key Points

- ✅ Select only the exact columns your feature requires.
- ✅ Always use `AS` for calculated expression readability.
- ✅ `DISTINCT` deduplicates unique column tuples across output.
- ✅ Force floating division via `col * 1.0 / n` cleanly.

---

## Page 13 — WHERE Filtering

*Comparison Operators, Filtering Text/Numbers/Dates & SARGable Predicates*

> [!TIP]
> Rows are never guaranteed to stay ordered — combine WHERE with ORDER BY, and avoid wrapping columns in functions!

### 1. How WHERE Works

```mermaid
flowchart LR
    N0["Scan Table"] --> N1["Eval WHERE — Per Row"]
    N1 --> N2["TRUE? — Keep"]
    N2 --> N3["FALSE/NULL — Drop"]
```

- Only rows evaluating strictly to TRUE survive (`FALSE` and `UNKNOWN` drop!).

### 2. All 6 Comparison Operators

| Operator | Meaning | Example | Matches |
|---|---|---|---|
| = | Equal (single =, NOT ==!) | city = 'Delhi' | Ada, Cara |
| `<>` or != | Not equal (`<>` is pure ANSI) | status `<>` 'paid' | order 103 |
| > / >= | Greater / Greater or Equal | salary >= 95 | Elena, Farid |
| < / <= | Less / Less or Equal | total < 200 | 150.0, 90.0 |

### 3. Filtering Numbers & Strings

```sql
SELECT id, total FROM orders WHERE total >= 200 ORDER BY id;
```

**Output:**

```text
101 | 250.0
104 | 400.0
```

```sql
SELECT name FROM customers WHERE city = 'Pune';
```

**Output:**

```text
Bob
```

### 4. Filtering Dates Cleanly (ISO-8601)

- Always write dates as `'YYYY-MM-DD'` — unambiguous and sortable alphabetically!

```sql
SELECT id, order_date FROM orders
WHERE order_date >= '2026-10-08' ORDER BY id;
```

**Output:**

```text
103 | 2026-10-08
104 | 2026-10-10
```

### 5. Case Sensitivity Across Engines

| Engine | 'delhi' = 'Delhi'? |
|---|---|
| PostgreSQL | FALSE (case-sensitive!) |
| SQLite | FALSE (BINARY default) |
| MySQL / SQL Server | TRUE (_ci collation default) |

### 6. NULL Comparison Bug (= NULL)

- `WHERE tier = NULL` returns **0 rows ALWAYS** because `NULL = NULL` is `UNKNOWN`!
- Use `IS NULL` / `IS NOT NULL` (or `IS DISTINCT FROM`).

```sql
SELECT name FROM customers WHERE tier IS NULL;
```

**Output:**

```text
Dev
```

### 7. Keeping WHERE SARGable (Index-Fast)

- ❌ Slow Full Scan: `WHERE YEAR(order_date) = 2026` — wrapping column disables indexes!

- ✅ Fast Index Seek: `WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01'`!

### 8. Filtering Boolean Flags Cleanly

**Standard Boolean Checks:**

```sql
WHERE is_active = TRUE   -- PG/MySQL/SQLite 3.23+
WHERE NOT is_deleted
```

### 9. Common WHERE Mistakes

- ❌ Writing `==` instead of single `=` in SQL!
- ❌ Using `WHERE col = NULL` instead of `IS NULL`.
- ❌ Comparing string `'100'` with integer `100` (implicit cast disables index use!).

### 10. Key Points

- ✅ `<>` is universal ANSI SQL for not-equal.
- ✅ Single quotes `'...'` wrap string & `'YYYY-MM-DD'` date literals.
- ✅ Keep indexed columns bare on the left side of comparisons.
- ✅ Remember `WHERE` filters BEFORE `GROUP BY` and `SELECT`.

---

## Page 14 — AND, OR, IN & BETWEEN

*Boolean Precedence Parentheses Rule, List Membership & Date Range Bounds*

> [!TIP]
> AND binds tighter than OR! Always wrap OR conditions in parentheses whenever mixing AND and OR!

### 1. AND, OR & NOT Precedence Trap!

- Precedence order: **`NOT` → `AND` → `OR`**.
- `WHERE city = 'Delhi' OR city = 'Pune' AND status = 'paid'` evaluates `city = 'Delhi' OR (city = 'Pune' AND status = 'paid')`!

```sql
-- Safe Explicit Parentheses:
SELECT id, name FROM customers
WHERE (city = 'Delhi' OR city = 'Pune') AND tier = 'Gold' ORDER BY id;
```

**Output:**

```text
1 | Ada
3 | Cara
```

### 2. NOT Operator

- Negates truth (`TRUE <-> FALSE`; `NOT UNKNOWN` stays `UNKNOWN`!).

```sql
SELECT name FROM customers WHERE NOT city = 'Delhi' AND tier IS NOT NULL;
```

**Output:**

```text
Bob
```

### 3. IN & NOT IN Lists

- Cleaner shorthand for multiple `OR =` conditions.

```sql
SELECT id, name FROM customers
WHERE city IN ('Pune', 'Mumbai') ORDER BY id;
```

**Output:**

```text
2 | Bob
4 | Dev
```

### 4. DANGEROUS: NOT IN with NULLs!

- `x NOT IN (1, NULL)` means `x != 1 AND x != NULL` → `UNKNOWN` → returns ZERO ROWS!!

```sql
SELECT COUNT(*) FROM customers WHERE id NOT IN (1, NULL);
```

**Output:**

```text
0
```

> [!NOTE]
> Prefer **`NOT EXISTS`** over `NOT IN (subquery)`!

### 5. BETWEEN a AND b (Inclusive!)

- Equivalent to `col >= a AND col <= b` (**BOTH** endpoints included!). Lower bound must come FIRST.

```sql
SELECT id, total FROM orders
WHERE total BETWEEN 150 AND 250 ORDER BY id;
```

**Output:**

```text
101 | 250.0
102 | 150.0
```

### 6. TIMESTAMP BETWEEN Date Bug!

- ❌ `WHERE created_at BETWEEN '2026-10-01' AND '2026-10-31'` treats `'2026-10-31'` as `2026-10-31 00:00:00` — **misses every order placed on Oct 31 after midnight!**

- ✅ Always use half-open intervals: `WHERE created_at >= '2026-10-01' AND created_at < '2026-11-01'`!

### 7. NOT BETWEEN Outside Range

```sql
SELECT name, salary FROM employees
WHERE salary NOT BETWEEN 80 AND 100;
```

**Output:**

```text
Elena | 120
```

### 8. Tuple Row Value IN (PG / MySQL)

**Multi-Column Tuple Match:**

```sql
SELECT * FROM orders
WHERE (cust_id, status) IN ((1, 'paid'), (2, 'pending'));
```

### 9. Common Logical Mistakes

- ❌ Mixing `AND` & `OR` without `(...)` parentheses.
- ❌ Writing `WHERE 10 < age < 20` (doesn't chain in SQL — use `BETWEEN`!).
- ❌ `BETWEEN 250 AND 150` backwards returns 0 rows!

### 10. Key Points

- ✅ Parenthesize every `OR` group mixed with `AND`.
- ✅ Use `IN (...)` instead of repeated `col = a OR col = b`.
- ✅ `BETWEEN` is inclusive `[a, b]` — watch timestamp end-of-day bounds!
- ✅ Avoid `NOT IN (subquery)` if subqueries can ever return `NULL`.

---

## Page 15 — LIKE & Wildcards

*Pattern Matching with % and _, ESCAPE Characters, ILIKE & Index Rules*

> [!TIP]
> Prefix searches LIKE 'abc%' can use B-Tree indexes fast; leading wildcard LIKE '%abc%' forces a Full Table Scan!

### 1. The Two Core SQL Wildcards

| Wildcard | Matches | Example |
|---|---|---|
| % | Zero or more ANY chars | 'A%' matches 'A', 'Ada' |
| _ | Strictly ONE single char | '_a_' matches 'cat', 'Ada' |

- Combine freely: `'A__'` (starts with A, exact 3 chars).

### 2. Prefix, Suffix & Contains Searches

```sql
SELECT name FROM customers WHERE name LIKE 'C%' OR name LIKE '%ev' ORDER BY id;
```

**Output:**

```text
Cara
Dev
```

```sql
SELECT name FROM customers WHERE name LIKE '___' ORDER BY id;
```

**Output:**

```text
Ada
Bob
Dev
```

### 3. Negating: NOT LIKE

- Excludes matching patterns (still skips `NULL` rows!).

```sql
SELECT name FROM customers WHERE city NOT LIKE '%i' ORDER BY id;
```

**Output:**

```text
Bob
```

### 4. Searching Literal % or _ (ESCAPE)

- How to search for actual `'50%'` or `'user_1'`? Define an `ESCAPE` character!

```sql
CREATE TEMP TABLE p (txt TEXT);
INSERT INTO p VALUES ('50% off'), ('500 off');
SELECT txt FROM p WHERE txt LIKE '50\%%' ESCAPE '\';
```

**Output:**

```text
50% off
```

### 5. Case-Insensitive Matching

| Engine | Case-Insensitive Pattern |
|---|---|
| PostgreSQL | WHERE name ILIKE 'ada%' |
| MySQL (ci) / SQLite | WHERE name LIKE 'ada%' (ASCII!) |
| Portable ANSI | WHERE LOWER(name) LIKE 'ada%' |

### 6. Index Performance Impact

- ✅ `LIKE 'ada%'` → Fast B-Tree Range Scan!

- ❌ `LIKE '%ada'` / `LIKE '%ada%'` → Full Table Scan! (Use Full-Text Search or PG Trigram `pg_trgm` index!).

### 7. Regex Matching Across Dialects

| Database | Regex Operator / Function | Example |
|---|---|---|
| PostgreSQL | ~ (match), ~* (i-case) | WHERE email ~ '^[a-z0-9]+@' |
| MySQL | REGEXP / REGEXP_LIKE() | WHERE code REGEXP '^[0-9]{4}$' |
| SQLite | GLOB (Unix * ? []) | WHERE code GLOB '[0-9][0-9]*' |

### 8. Common Patterns Cheat Sheet

| Pattern | Finds |
|---|---|
| 'a%' | Starts with 'a' |
| '%z' | Ends with 'z' |
| '%sub%' | Contains 'sub' |
| '_o%' | 2nd letter is 'o' |

### 9. Combining LIKE with COALESCE

- Remember `NULL LIKE '%'` is `UNKNOWN`! Filter explicitly if including `NULL`s with `NOT LIKE`.

### 10. Common LIKE Mistakes

- ❌ Writing `WHERE city = '%hi'` (using `=` looks for literal `%`, NOT wildcard!).
- ❌ Writing `WHERE code LIKE '%_%'` trying to match underscore (`_` matches ANY single char unless escaped!).
- ❌ Using `%search%` on 10M text rows without Full-Text Search.

### 11. Key Points

- ✅ `%` matches 0+ chars; `_` matches strictly 1 char.
- ✅ Use `LIKE` (never `=`) with wildcards.
- ✅ Escape literal `%` and `_` via `ESCAPE '\'`.
- ✅ Prefix-only `LIKE 'pre%'` stays index-friendly.

---

## Page 16 — NULL & 3-Valued Logic

*UNKNOWN Truth Logic, IS NULL, COALESCE, NULLIF & IS DISTINCT FROM*

> [!TIP]
> NULL means 'unknown/missing' — NOT zero and NOT empty string! Comparing NULL = NULL yields UNKNOWN!

### 1. What is NULL?

- Represents **missing or unknown** data — strictly distinct from `0`, `''`, or `false`.
- Any math/concat with `NULL` propagates `NULL` (`10 + NULL = NULL`)!

```sql
SELECT 10 + NULL, 'Hi' || NULL;
```

**Output:**

```text
None | None
```

### 2. Three-Valued Truth Table

| Expression | Result | AND UNKNOWN | OR UNKNOWN |
|---|---|---|---|
| TRUE | TRUE | UNKNOWN | TRUE |
| FALSE | FALSE | FALSE | UNKNOWN |
| UNKNOWN (NULL op) | UNKNOWN | UNKNOWN | UNKNOWN |

- Only `TRUE` passes `WHERE`! So `WHERE col = NULL` and `WHERE col <> NULL` BOTH drop NULL rows!

### 3. IS NULL & IS NOT NULL

- The ONLY standard way to test nullability!

```sql
SELECT name FROM customers WHERE tier IS NOT NULL ORDER BY id;
```

**Output:**

```text
Ada
Bob
Cara
```

### 4. COALESCE(a, b, c) — Null Fallback

- ANSI standard function returning the **first non-NULL** argument cleanly!

```sql
SELECT name, COALESCE(tier, 'Standard') AS plan
FROM customers ORDER BY id;
```

**Output:**

```text
Ada | Gold
Bob | Silver
Cara | Gold
Dev | Standard
```

### 5. NULLIF(a, b) — Divide-by-Zero Shield

- Returns `NULL` if `a = b`, otherwise returns `a`!
- Pairs cleanly with `COALESCE(total / NULLIF(qty, 0), 0)`!

```sql
SELECT 100 / NULLIF(0, 0), NULLIF('NA', 'NA');
```

**Output:**

```text
None | None
```

### 6. IS DISTINCT FROM (NULL-Safe Equal!)

- Compares two nullable columns treating `NULL = NULL` cleanly as identical (`FALSE` distinct)!
- Note: SQLite spells this `IS` / `IS NOT`; MySQL spells equal `<=>`!

**ANSI / PostgreSQL:**

```sql
WHERE old_tier IS DISTINCT FROM new_tier
```

### 7. Aggregate NULL Behavior!

- `COUNT(*)` counts **ALL rows** (including NULLs).
- `COUNT(col)`, `SUM(col)`, `AVG(col)` **SKIP NULLs**!

```sql
SELECT COUNT(*), COUNT(tier) FROM customers;
```

**Output:**

```text
4 | 3
```

### 8. AVG() Skew Trap With Nullable Scores

- `AVG` divides by `COUNT(non-null)` (3, not 4!). Use `AVG(COALESCE(col, 0))` if NULL means 0.

### 9. Oracle Empty String '' Quirk Note

> [!NOTE]
> In Postgres/MySQL/SQLite, `''` is a 0-length string (`IS NOT NULL`). In **Oracle**, empty `''` is treated as `NULL`!

### 10. Common NULL Mistakes

- ❌ Using `col = NULL` or `col != NULL` inside `WHERE`/`ON`.
- ❌ `WHERE city != 'Delhi'` silently drops rows where `city IS NULL`! Add `OR city IS NULL` or `IS DISTINCT FROM`.

### 11. Key Points

- ✅ Always check nulls using `IS NULL` / `IS NOT NULL`.
- ✅ Prefer ANSI `COALESCE()` over dialect-only `IFNULL`/`NVL`.
- ✅ Guard denominators cleanly using `NULLIF(divisor, 0)`.
- ✅ Keep `NOT NULL` defaults on columns unless unknown genuinely exists.

---

## Page 17 — ORDER BY & Pagination

*Multi-Column Sorting, NULLS FIRST/LAST, LIMIT/OFFSET & Cursor Seek Pagination*

> [!TIP]
> Deep OFFSET 500000 scans and discards 500K rows! Use Keyset Pagination (WHERE id > last_id LIMIT 20) instead!

### 1. Sorting with ORDER BY

- `ASC` (ascending, default) or `DESC` (descending).
- Evaluated near the end — CAN sort by `SELECT` column aliases cleanly!

```sql
SELECT id, total FROM orders ORDER BY total DESC;
```

**Output:**

```text
104 | 400.0
101 | 250.0
102 | 150.0
103 | 90.0
```

### 2. Multi-Column Tie-Breaker Sort

- Each column specifies its OWN `ASC`/`DESC` direction cleanly (`ORDER BY a DESC, b ASC`)!

```sql
SELECT name, salary FROM employees
ORDER BY salary ASC, name DESC;
```

**Output:**

```text
Hari | 80
Gita | 80
Farid | 95
Elena | 120
```

### 3. Null Sorting: NULLS FIRST / LAST

- PG & SQLite 3.30+ support `NULLS FIRST` / `NULLS LAST` explicitly!

```sql
SELECT name, tier FROM customers ORDER BY tier ASC NULLS LAST, id;
```

**Output:**

```text
Ada | Gold
Cara | Gold
Bob | Silver
Dev | None
```

### 4. Slicing Rows: LIMIT & OFFSET

| Dialect | Top 10 Rows Syntax |
|---|---|
| PG / MySQL / SQLite | ORDER BY id LIMIT 10 OFFSET 20 |
| ANSI Standard | OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY |
| SQL Server | SELECT TOP 10 ... ORDER BY id |

```sql
SELECT id, total FROM orders ORDER BY id LIMIT 2 OFFSET 1;
```

**Output:**

```text
102 | 150.0
103 | 90.0
```

### 5. The Deep OFFSET Performance Cliff

```mermaid
flowchart LR
    N0["OFFSET 100000 — LIMIT 20"] --> N1["DB Reads — 100,020 Rows!"]
    N1 --> N2["Throws Away — 100,000"]
    N2 --> N3["Returns 20 — (Very Slow!)"]
```

- `OFFSET` ALSO suffers **page drift** if new rows insert while user clicks Page 2!

### 6. Keyset (Cursor) Pagination [O(log N)!]

- Remember the last seen `(sort_col, id)` and jump straight via index — constant <1ms speed at Page 10,000!

```sql
-- Suppose last seen id on Page 1 was 102:
SELECT id, total FROM orders
WHERE id > 102
ORDER BY id ASC LIMIT 2;
```

**Output:**

```text
103 | 90.0
104 | 400.0
```

### 7. Custom Sort Priority with CASE

```sql
SELECT name, tier FROM customers
ORDER BY CASE tier WHEN 'Silver' THEN 1 WHEN 'Gold' THEN 2 ELSE 3 END, id;
```

**Output:**

```text
Bob | Silver
Ada | Gold
Cara | Gold
Dev | None
```

### 8. Deterministic Tie-Breaking

> [!NOTE]
> Always append PK `, id` to non-unique sorts (`ORDER BY order_date DESC, id DESC`), otherwise duplicate timestamps return shuffled rows across pages!

### 9. Common Sorting Mistakes

- ❌ Writing `ORDER BY a, b DESC` thinking BOTH sort `DESC` (`a` still defaults to `ASC`!).
- ❌ Using `LIMIT` WITHOUT `ORDER BY` (arbitrary unstable DB scan order!).
- ❌ Sorting by positional number `ORDER BY 2` (fragile if `SELECT` columns edit later).

### 10. Key Points

- ✅ Specify `ASC` or `DESC` per column explicitly.
- ✅ Always include `ORDER BY` alongside `LIMIT`/`OFFSET`.
- ✅ Append unique PK tie-breaker for consistent pagination.
- ✅ Use **Keyset (`WHERE id > last`)** for infinite scroll & large feeds.

---

## Page 18 — CASE & Type Casting

*Simple & Searched CASE Expressions, Conditional Aggregation Pivots & CAST*

> [!TIP]
> Combine SUM(CASE WHEN cond THEN 1 ELSE 0 END) to count multiple statuses in ONE single table scan!

### 1. Searched CASE Expression (General)

- Evaluates conditions top-to-bottom; first match wins; defaults to `NULL` if `ELSE` omitted!

```sql
SELECT id, total,
  CASE
    WHEN total >= 300 THEN 'High'
    WHEN total >= 150 THEN 'Med'
    ELSE 'Low'
  END AS bucket
FROM orders ORDER BY id;
```

**Output:**

```text
101 | 250.0 | Med
102 | 150.0 | Med
103 | 90.0 | Low
104 | 400.0 | High
```

### 2. Simple CASE (Value Mapping)

**Syntax:**

```sql
CASE col WHEN val1 THEN r1 ELSE r_def END
```

```sql
SELECT id,
  CASE status WHEN 'paid' THEN 'Done' ELSE 'Open' END
FROM orders WHERE id IN (101, 103) ORDER BY id;
```

**Output:**

```text
101 | Done
103 | Open
```

### 3. CASE Trap: NULL Equality!

> [!NOTE]
> `CASE tier WHEN NULL THEN ...` FAILS (checks `tier = NULL` -> UNKNOWN!). Use searched `CASE WHEN tier IS NULL THEN ...`!

### 4. Conditional Aggregation Pivot Trick!

- Compute separate metrics side-by-side in **one single pass** without subqueries!

```sql
SELECT
  SUM(CASE WHEN status = 'paid' THEN total ELSE 0 END) AS paid_rev,
  COUNT(CASE WHEN status = 'pending' THEN 1 END) AS pending_cnt
FROM orders;
```

**Output:**

```text
800.0 | 1
```

### 5. PG / SQLite FILTER (WHERE ...)

- Even cleaner ANSI SQL:2003 syntax supported natively in **PostgreSQL** & **SQLite 3.30+**!

```sql
SELECT COUNT(*) FILTER (WHERE status = 'paid') FROM orders;
```

**Output:**

```text
3
```

### 6. Using CASE Inside ORDER BY / UPDATE

- Bulk conditional updates in a single atomic query:

**Single-Pass Bonus Tiers:**

```sql
UPDATE employees SET salary = CASE
  WHEN dept = 'Eng' THEN salary + 10
  ELSE salary + 5 END;
```

### 7. Explicit Casting: CAST(expr AS type)

- Portable ANSI type conversion (PG also offers `val::INT` shorthand!).

```sql
SELECT CAST('42' AS INT) + 8, CAST(5 AS REAL) / 2;
```

**Output:**

```text
50 | 2.5
```

### 8. Safe Casting (TRY_CAST)

- `TRY_CAST('abc' AS INT)` (SQL Server / DuckDB / Snowflake) returns `NULL` cleanly instead of crashing on dirty data!

### 9. CASE Return Type Rules

- All `THEN`/`ELSE` branches in a `CASE` must return compatible types (don't mix `INT` in `THEN 1` with `'NA'` string in `ELSE`!).

### 10. Common Mistakes

- ❌ Forgetting `END` keyword at end of `CASE ... END`.
- ❌ Writing `ELSE 0` inside `COUNT(CASE WHEN cond THEN 1 ELSE 0 END)` (`COUNT(0)` STILL counts zero! Omit `ELSE` so unmatched yields `NULL`!).

### 11. Key Points

- ✅ `CASE` is an expression usable in `SELECT`, `WHERE`, `ORDER BY` & `SET`.
- ✅ Use searched `CASE WHEN col IS NULL` for `NULL` branches.
- ✅ Remember `COUNT()` counts `0` — omit `ELSE 0` when counting conditionals!
- ✅ Use standard `CAST(x AS TYPE)` for cross-DB portability.

---

## Page 19 — String Functions

*Case, Length, Trim, Substring, Replace, Concatenation & Padding*

> [!TIP]
> Standard SQL joins strings with `||` (PG/SQLite/Oracle), while MySQL requires CONCAT() unless PIPES_AS_CONCAT is on!

### 1. Case & Length Functions

| Function | Result |
|---|---|
| UPPER('Sql') / LOWER('Sql') | 'SQL' / 'sql' |
| LENGTH('SQL 8') | 5 (PG CHAR_LENGTH for chars) |

```sql
SELECT UPPER(name), LENGTH(name) FROM customers WHERE id = 1;
```

**Output:**

```text
ADA | 3
```

### 2. Trimming Whitespace & Characters

- `TRIM()`, `LTRIM()`, `RTRIM()` remove spaces or custom characters cleanly!

```sql
SELECT TRIM('  hello  '), TRIM('/api/', '/');
```

**Output:**

```text
hello | api
```

### 3. Joining Strings (|| vs CONCAT)

| Dialect | Concat Operator / Fn | NULL Handling |
|---|---|---|
| PG / SQLite / Oracle | a \|\| ' ' \|\| b | NULL propagates! |
| PG / MySQL / MSSQL | CONCAT(a, ' ', b) | Skips NULL as '' |
| All Modern | CONCAT_WS(',', a, b) | Skips NULL + adds sep |

```sql
SELECT name || ' (' || city || ')' FROM customers WHERE id = 2;
```

**Output:**

```text
Bob (Pune)
```

### 4. Extracting Substrings (1-Based!)

- Notice SQL positions start at 1 (unlike 0-based Python/PHP/JS!).

```sql
SELECT SUBSTR('Developer', 1, 3), SUBSTR('Developer', -4);
```

**Output:**

```text
Dev | oper
```

### 5. Finding Position & Replacing Text

```sql
SELECT REPLACE('foo-bar-foo', 'foo', 'sql'), INSTR('hello@sql.io', '@');
```

**Output:**

```text
sql-bar-sql | 6
```

> [!NOTE]
> Dialect note: Postgres uses `POSITION('@' IN email)` or `STRPOS(email, '@')`.

### 6. Padding & Repeating

| Function (PG/MySQL) | Output |
|---|---|
| LPAD('42', 5, '0') | '00042' |
| RPAD('Hi', 4, '.') | 'Hi..' |
| LEFT('Python', 2) / RIGHT(..., 2) | 'Py' / 'on' |
| REVERSE('SQL') | 'LQS' |

### 7. Normalizing Emails & Parsing Domains

```sql
WITH e AS (SELECT '  Ada@Example.COM ' AS raw)
SELECT LOWER(TRIM(raw)) AS clean,
       SUBSTR(LOWER(TRIM(raw)), INSTR(TRIM(raw), '@') + 1) AS domain
FROM e;
```

**Output:**

```text
ada@example.com | example.com
```

### 8. String Aggregation Across Rows

| Dialect | Aggregate List |
|---|---|
| PostgreSQL / MSSQL | STRING_AGG(name, ', ') |
| MySQL / SQLite | GROUP_CONCAT(name, ', ') |

```sql
SELECT dept, GROUP_CONCAT(name, ', ') FROM employees GROUP BY dept ORDER BY dept;
```

**Output:**

```text
Eng | Elena, Farid
Sales | Gita, Hari
```

### 9. CHAR_LENGTH vs LENGTH (Bytes!)

> [!NOTE]
> In **MySQL**, `LENGTH('€')` returns `3` bytes while `CHAR_LENGTH('€')` returns `1` char! Always use `CHAR_LENGTH()` for UTF-8 character limits.

### 10. Common String Mistakes

- ❌ Passing 0-indexed `SUBSTRING(s, 0, 3)` expecting 3 chars (SQL counts from `1`!).
- ❌ Joining nullable column via `first || ' ' || middle || ' ' || last` turns entire name `NULL` when `middle IS NULL` (use `COALESCE` or `CONCAT_WS`)!

### 11. Key Points

- ✅ SQL string indexes are **1-based**.
- ✅ Sanitize search inputs with `LOWER(TRIM(col))` or indexed generated cols.
- ✅ Prefer `CONCAT_WS()` / `COALESCE()` when concatenating nullable columns.
- ✅ Use `STRING_AGG` / `GROUP_CONCAT` to roll grouped text into CSVs.

---

## Page 20 — Math & Date Functions

*Rounding, Modulo, Extracting Parts, Date Truncation & Intervals Across DBs*

> [!TIP]
> Use DATE_TRUNC('month', ts) in Postgres (or STRFTIME('%Y-%m', ts) in SQLite) to build monthly revenue charts cleanly!

### 1. Essential Math Functions

| Function | Meaning | Output |
|---|---|---|
| ROUND(3.456, 2) | Round to 2 decimals | 3.46 |
| CEIL(4.1) / FLOOR(4.9) | Up / Down integer | 5 / 4 |
| ABS(-42) | Absolute value | 42 |
| MOD(17, 5) / 17 % 5 | Remainder | 2 |
| POWER(2, 8) / SQRT(81) | Exponent / Root | 256 / 9.0 |

```sql
SELECT ROUND(3.456, 2), ABS(-42), 17 % 5;
```

**Output:**

```text
3.46 | 42 | 2
```

### 2. Current Date & Timestamp

| Expression | Returns |
|---|---|
| CURRENT_DATE | 2026-12-12 (Date only) |
| CURRENT_TIME | 14:30:05 (Time only) |
| CURRENT_TIMESTAMP / NOW() | 2026-12-12 14:30:05 |

> [!NOTE]
> Always keep DB server & timestamp columns in **UTC** cleanly!

### 3. Extracting Date Parts

| Engine | Get Year / Month |
|---|---|
| ANSI / PG / MySQL | EXTRACT(YEAR FROM order_date) |
| MySQL / SQL Server | YEAR(d), MONTH(d), DAY(d) |
| SQLite | STRFTIME('%Y', d) |

```sql
SELECT STRFTIME('%Y-%m', order_date), COUNT(*) FROM orders GROUP BY 1;
```

**Output:**

```text
2026-10 | 4
```

### 4. Date Arithmetic Across Engines

| Dialect | Add 7 Days | Days Between Two Dates |
|---|---|---|
| PostgreSQL | dt + INTERVAL '7 days' | (d2 - d1) -> int or INTERVAL |
| MySQL | DATE_ADD(dt, INTERVAL 7 DAY) | DATEDIFF(d2, d1) |
| SQLite | DATE(dt, '+7 days') | CAST(JULIANDAY(d2) - JULIANDAY(d1) AS INT) |
| SQL Server | DATEADD(day, 7, dt) | DATEDIFF(day, d1, d2) |

```sql
SELECT DATE('2026-10-10', '+7 days'), CAST(JULIANDAY('2026-10-10') - JULIANDAY('2026-10-01') AS INT);
```

**Output:**

```text
2026-10-17 | 9
```

### 5. Truncating Dates for Reporting

- Group timestamps by day, week, or month cleanly:

**PostgreSQL / MySQL:**

```sql
-- Postgres:
SELECT DATE_TRUNC('month', created_at), COUNT(*)
FROM orders GROUP BY 1;
-- MySQL:
SELECT DATE_FORMAT(created_at, '%Y-%m-01'), COUNT(*) ...
```

### 6. Computing Age / Retention Cohorts

**Last 30 Days Active Query (PG):**

```sql
SELECT * FROM orders
WHERE order_date >= CURRENT_DATE - INTERVAL '30 days';
```

### 7. Parsing & Formatting Strings ↔ Dates

| Dialect | String → Date | Date → Text |
|---|---|---|
| PostgreSQL | TO_DATE(s, 'DD/MM/YYYY') | TO_CHAR(d, 'Mon DD') |
| MySQL | STR_TO_DATE(s, '%d/%m/%Y') | DATE_FORMAT(d, '%b %d') |
| SQLite | DATE(iso_str) | STRFTIME('%Y-%m-%d', d) |

### 8. Safe Rounding vs Bankers' Rounding

> [!NOTE]
> IEEE `FLOAT` `ROUND(2.5)` in SQLite/Python can round to even (`2.0`) while `DECIMAL` `ROUND` rounds half-away-from-zero (`3`). Store money in `DECIMAL` or integer cents!

### 9. Random Rows Tip (Fast vs Slow)

- `ORDER BY RANDOM() LIMIT 5` (`RAND()` in MySQL) works nicely on <10K rows, but scans the whole table on millions of rows!

### 10. Common Date Mistakes

- ❌ Comparing localized `'10/12/2026'` strings (Oct 12 vs Dec 10 bug!) — always store ISO `'YYYY-MM-DD'` / `DATE`!
- ❌ Mixing naive local times across servers instead of UTC.

### 11. Key Points

- ✅ Always use `ROUND(..., 2)` or `DECIMAL` for financial totals.
- ✅ Use `DATE_TRUNC` / `STRFTIME` for time-series reporting buckets.
- ✅ Keep index columns bare in `WHERE order_date >= ...` (never wrap in `YEAR()`).
- ✅ Check dialect specifics cleanly for `INTERVAL` & `DATEDIFF`.

---

## Page 21 — Aggregate Functions

*COUNT(*) vs COUNT(col) vs COUNT(DISTINCT), SUM, AVG, MIN, MAX & NULLs*

> [!TIP]
> COUNT(*) counts every row including NULLs; COUNT(col) skips NULLs; COUNT(DISTINCT col) counts unique non-nulls!

### 1. What Do Aggregate Functions Do?

```mermaid
flowchart LR
    N0["Many Rows — 101..104"] --> N1["Aggregate — SUM / COUNT"]
    N1 --> N2["Single — Summary Row"]
```

- Collapse multiple rows into a single summary statistic per query (or per `GROUP BY` bucket!).

### 2. The 5 Standard Aggregates

| Function | Behavior | Example Output (orders) |
|---|---|---|
| COUNT(*) | Total rows (even all-NULL rows) | 4 |
| COUNT(col) | Rows where col IS NOT NULL | 3 (customers.tier) |
| COUNT(DISTINCT col) | Distinct non-NULL values | 2 ('Gold', 'Silver') |
| SUM(col) / AVG(col) | Sum / Average of non-NULL numbers | 890.0 / 222.5 |
| MIN(col) / MAX(col) | Smallest / Largest (works on dates/text!) | 90.0 / 400.0 |

### 3. COUNT(*) vs COUNT(col) Proof

```sql
SELECT COUNT(*) AS total_rows,
       COUNT(tier) AS non_null_tiers,
       COUNT(DISTINCT tier) AS distinct_tiers
FROM customers;
```

**Output:**

```text
4 | 3 | 2
```

### 4. SUM, AVG, MIN & MAX Demo

```sql
SELECT SUM(total), AVG(total), MIN(total), MAX(total)
FROM orders;
```

**Output:**

```text
890.0 | 222.5 | 90.0 | 400.0
```

### 5. Empty Set Aggregate Return!

- When `WHERE` matches 0 rows: `COUNT(*)` returns **`0`**, while `SUM`/`AVG`/`MIN`/`MAX` return **`NULL`**!

```sql
SELECT COUNT(*), COALESCE(SUM(total), 0)
FROM orders WHERE total > 9999;
```

**Output:**

```text
0 | 0
```

### 6. MIN & MAX on Dates and Strings

- Work cleanly on text (alphabetical) & dates (earliest/latest)!

```sql
SELECT MIN(order_date) AS first_order, MAX(order_date) AS latest
FROM orders;
```

**Output:**

```text
2026-10-01 | 2026-10-10
```

### 7. Aggregating Inside Expressions

```sql
SELECT SUM(total) * 1.18 AS gross_rev, MAX(total) - MIN(total) AS spread
FROM orders;
```

**Output:**

```text
1050.2 | 310.0
```

### 8. Finding Who Matches MAX(total)!

- You cannot write `SELECT id, MAX(total)` safely in standard SQL — `id` isn't grouped!
- Use `ORDER BY total DESC LIMIT 1` or a Subquery/Window function!

### 9. Distinct Aggregation Note

```sql
SELECT SUM(DISTINCT salary) FROM employees;
```

**Output:**

```text
295
```

> [!NOTE]
> `DISTINCT` inside `SUM()` deduplicates identical `80` salaries (`120 + 95 + 80 = 295`)!

### 10. Common Aggregate Mistakes

- ❌ Using `SUM()`/`COUNT()` directly inside `WHERE` (aggregates belong in `SELECT` or `HAVING`!).
- ❌ Assuming `COUNT(1)` is faster than `COUNT(*)` (modern engines optimize both identically — `COUNT(*)` is clearer!).
- ❌ Expecting `AVG(col)` to include `NULL` rows as `0`.

### 11. Key Points

- ✅ Wrap `SUM(...)` in `COALESCE(SUM(x), 0)` when 0-row matches must return `0`.
- ✅ Know `COUNT(*)` vs `COUNT(col)` vs `COUNT(DISTINCT col)` cold!
- ✅ Never mix plain non-grouped columns with aggregates.
- ✅ `MIN`/`MAX` work on numbers, text & dates alike.

---

## Page 22 — GROUP BY & HAVING

*Bucket Aggregation, Non-Aggregated Column Rule, WHERE vs HAVING & ROLLUP*

> [!TIP]
> Filter individual rows FIRST with WHERE, THEN filter entire aggregated groups with HAVING!

### 1. How GROUP BY Buckets Rows

```mermaid
flowchart LR
    N0["Raw Rows — 4 Employees"] --> N1["Group Into — Eng | Sales"]
    N1 --> N2["Aggregate — Per Bucket"]
```

```sql
SELECT dept, COUNT(*) AS cnt, AVG(salary) AS avg_sal
FROM employees GROUP BY dept ORDER BY dept;
```

**Output:**

```text
Eng | 2 | 107.5
Sales | 2 | 80.0
```

### 2. The Strict SELECT Column Rule!

- ✅ Every column in `SELECT` MUST either: **1)** Appear inside `GROUP BY`, OR **2)** Be wrapped in an aggregate (`SUM`, `COUNT`, `MAX`)!

- ❌ `SELECT dept, name, MAX(salary) FROM employees GROUP BY dept;` fails in Postgres/MySQL strict (`ONLY_FULL_GROUP_BY`)!

### 3. Multi-Column Grouping

- Creates one summary bucket per distinct `(col1, col2)` pair:

```sql
SELECT cust_id, status, SUM(total)
FROM orders GROUP BY cust_id, status ORDER BY cust_id;
```

**Output:**

```text
1 | paid | 400.0
2 | pending | 90.0
3 | paid | 400.0
```

### 4. Filtering Groups: HAVING Clause

- `HAVING` filters buckets AFTER `GROUP BY` aggregates complete!

```sql
SELECT cust_id, SUM(total) AS spent
FROM orders GROUP BY cust_id
HAVING SUM(total) >= 200 ORDER BY cust_id;
```

**Output:**

```text
1 | 400.0
3 | 400.0
```

### 5. WHERE vs HAVING Crucial Difference

| Aspect | WHERE | HAVING |
|---|---|---|
| Runs When | Step 2 (**BEFORE** GROUP BY) | Step 4 (**AFTER** GROUP BY) |
| Targets | Individual raw rows | Collapsed summary groups |
| Can Use Aggregates? | No (Error!) | Yes (COUNT, SUM, AVG... ) |
| Performance Tip | Put non-aggregate filters here! | Use only for aggregate filters |

```sql
SELECT cust_id, SUM(total) FROM orders
WHERE status = 'paid' GROUP BY cust_id HAVING SUM(total) >= 400 ORDER BY cust_id;
```

**Output:**

```text
1 | 400.0
3 | 400.0
```

### 6. How GROUP BY Handles NULLs

- Unlike `WHERE`, `GROUP BY` groups ALL `NULL` values together into one shared `NULL` bucket!

```sql
SELECT COALESCE(tier, 'None'), COUNT(*) FROM customers GROUP BY tier ORDER BY 2 DESC, 1 ASC;
```

**Output:**

```text
Gold | 2
None | 1
Silver | 1
```

### 7. Grouping After JOIN

```sql
SELECT c.name, COALESCE(SUM(o.total), 0)
FROM customers c LEFT JOIN orders o ON c.id = o.cust_id
GROUP BY c.id, c.name ORDER BY c.id;
```

**Output:**

```text
Ada | 400.0
Bob | 90.0
Cara | 400.0
Dev | 0
```

### 8. Subtotals with ROLLUP (PG / MySQL)

- `GROUP BY ROLLUP (dept, role)` auto-adds hierarchical subtotals AND a grand total row cleanly!

**PostgreSQL / Standard SQL:**

```sql
SELECT dept, SUM(salary) FROM employees
GROUP BY ROLLUP (dept);
```

### 9. Finding Duplicate Values with HAVING

```sql
SELECT salary, COUNT(*) AS cnt FROM employees
GROUP BY salary HAVING COUNT(*) > 1;
```

**Output:**

```text
80 | 2
```

### 10. Common Grouping Mistakes

- ❌ Putting non-aggregated columns in `HAVING` instead of `WHERE` (wastes work grouping rows that could be dropped first!).
- ❌ Grouping by `c.name` alone when two customers could share a name (always include `c.id`!).

### 11. Key Points

- ✅ `WHERE` narrows input rows; `GROUP BY` forms groups; `HAVING` narrows groups.
- ✅ Include all un-aggregated `SELECT` columns inside `GROUP BY`.
- ✅ `GROUP BY` places all `NULL`s into one shared group.
- ✅ `GROUP BY x HAVING COUNT(*) > 1` finds duplicates fast.

---

## Page 23 — INNER JOIN

*Combining Normalized Tables, Explicit JOIN ... ON, Aliases & Multi-Table Joins*

> [!TIP]
> Always use explicit `INNER JOIN ... ON` syntax — avoid old 1989 comma joins (`FROM a, b WHERE a.id = b.id`)!

### 1. Why Joins Exist

- Normalized tables split data cleanly (`customers`, `orders`) to prevent duplication.
- `JOIN` recombines matching rows cleanly at query time!

### 2. INNER JOIN Syntax & Example

- Returns ONLY rows where matching keys exist in BOTH tables (`INNER` keyword is optional; plain `JOIN` = `INNER JOIN`).

```sql
SELECT o.id, c.name, o.total
FROM orders o
INNER JOIN customers c ON o.cust_id = c.id
ORDER BY o.id;
```

**Output:**

```text
101 | Ada | 250.0
102 | Ada | 150.0
103 | Bob | 90.0
104 | Cara | 400.0
```

### 3. Notice Unmatched Rows Are Dropped!

- Look closely: Customer `4` (`Dev`) placed 0 orders, so `Dev` does NOT appear in the `INNER JOIN` result!

> [!NOTE]
> If you MUST keep unmatched rows (e.g. `Dev` with `$0`), use `LEFT JOIN` (Page 24)!

### 4. Joining 3+ Tables Cleanly

- Chain additional `INNER JOIN` clauses one per table, qualifying every column with short aliases (`o.`, `c.`, `p.`).

**Multi-Table E-Commerce Join:**

```sql
SELECT o.id AS order_id, c.name, p.title, oi.qty
FROM orders o
JOIN customers c    ON o.cust_id = c.id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p     ON oi.prod_id = p.id;
```

### 5. USING (col) Shorthand

- When both tables share the exact same FK/PK column name (`dept_id`), `JOIN t USING (dept_id)` simplifies `ON` cleanly!

**Clean Shared-Name Join:**

```sql
SELECT e.name, d.title
FROM staff e JOIN depts d USING (dept_id);
```

### 6. Composite & Inequality Joins

- `ON` supports ANY condition (`AND`, `<`, `BETWEEN`) — not just `=`!

**Price History Lookup Join:**

```sql
FROM orders o JOIN tax_rates r
  ON o.city = r.city
 AND o.order_date BETWEEN r.valid_from AND r.valid_to
```

### 7. Comma Join vs Explicit JOIN

- ❌ `FROM a, b WHERE a.id = b.id` — easy to miss `WHERE` creating accidental huge `CROSS JOIN`!

- ✅ `FROM a INNER JOIN b ON a.id = b.id` separates join rules cleanly from `WHERE` filters!

### 8. Join Cardinality Fan-Out Watch!

> [!NOTE]
> Joining `1` order to `5` items multiplies that order row **5 times**! Never `SUM(o.total)` after joining child items unless you aggregate children first!

### 9. Common Join Mistakes

- ❌ `ambiguous column name: id` — always prefix columns (`c.id`, `o.id`) in joins!
- ❌ Joining on unindexed columns across 1M+ rows.

### 10. Key Points

- ✅ `INNER JOIN` returns intersection where `ON` matches both sides.
- ✅ Always use short, clear table aliases (`c`, `o`, `oi`).
- ✅ Beware duplicate row multiplication (fan-out) when joining `1:N:M`.
- ✅ Keep join columns indexed and identically typed!

---

## Page 24 — LEFT, RIGHT & FULL JOIN

*Preserving Unmatched Rows, NULL Padding, Anti-Joins & WHERE vs ON Trap*

> [!TIP]
> Filtering the right table inside WHERE converts a LEFT JOIN back into an INNER JOIN — put right-table filters in ON!

### 1. LEFT [OUTER] JOIN

- Keeps ALL left table rows; missing right columns become `NULL`!

```sql
SELECT c.name, COUNT(o.id) AS ord_cnt
FROM customers c
LEFT JOIN orders o ON c.id = o.cust_id
GROUP BY c.id, c.name ORDER BY c.id;
```

**Output:**

```text
Ada | 2
Bob | 1
Cara | 1
Dev | 0
```

### 2. RIGHT [OUTER] JOIN

- Exact mirror: keeps ALL **right** rows + matching left rows (`NULL` if none).
- Most teams swap table order and write `LEFT JOIN` consistently instead!

### 3. FULL [OUTER] JOIN

- Keeps **EVERY row from BOTH sides** (`NULL` wherever counterpart is missing).
- Supported natively in PG, MSSQL, Oracle & SQLite 3.39+ (MySQL simulates via `LEFT UNION RIGHT`).

### 4. THE CLASSIC TRAP: WHERE vs ON Filter!

- ❌ `LEFT JOIN orders o ON c.id = o.cust_id WHERE o.status = 'paid'` → DROPS Dev & Bob! (`Dev` has `o.status = NULL`, so `WHERE NULL = 'paid'` removes him!)

- ✅ Fix: Filter the outer-joined table INSIDE the `ON` clause to keep all customers!

```sql
SELECT c.name, COALESCE(SUM(o.total), 0)
FROM customers c
LEFT JOIN orders o ON c.id = o.cust_id AND o.status = 'paid'
GROUP BY c.id, c.name ORDER BY c.id;
```

**Output:**

```text
Ada | 400.0
Bob | 0
Cara | 400.0
Dev | 0
```

### 5. Left Anti-Join (Find Missing!)

```sql
SELECT c.name FROM customers c
LEFT JOIN orders o ON c.id = o.cust_id
WHERE o.id IS NULL;
```

**Output:**

```text
Dev
```

### 6. COUNT(o.id) vs COUNT(*) in LEFT JOIN!

- For `Dev` (0 orders), `LEFT JOIN` emits **1 padded row** `(Dev, NULL)`!
- `COUNT(*)` would return 1 for `Dev`! Use **`COUNT(o.id)`** to return `0` accurately!

### 7. Simulating FULL JOIN in MySQL

**MySQL Workaround:**

```sql
SELECT * FROM a LEFT JOIN b ON a.id = b.id
UNION ALL
SELECT * FROM a RIGHT JOIN b ON a.id = b.id
WHERE a.id IS NULL;
```

### 8. Chaining Multiple LEFT JOINs Safely

> [!NOTE]
> Once you start with a `LEFT JOIN B`, if you `INNER JOIN C ON B.id = C.id`, that `INNER JOIN` will wipe out unmatched `NULL` rows from `A`! Keep subsequent links as `LEFT JOIN` too!

### 9. Finding Orphan / Unlinked Records

- Anti-joins (`LEFT JOIN ... WHERE right.pk IS NULL`) and `NOT EXISTS` are the fastest clean patterns for data quality checks.

### 10. Common Outer Join Mistakes

- ❌ Filtering outer table in `WHERE` (breaks outer guarantee).
- ❌ Using `COUNT(*)` instead of `COUNT(child.id)` on left joins.
- ❌ Follow-up `INNER JOIN` after a `LEFT JOIN` silently erasing left rows.

### 11. Key Points

- ✅ Use `LEFT JOIN` when "0-match" left rows must remain visible.
- ✅ Put right-table filters in `ON`, left-table filters in `WHERE`.
- ✅ Put `WHERE o.id IS NULL` for Left Anti-Join (*customers with 0 orders*).
- ✅ Count child rows with `COUNT(child.id)` instead of `COUNT(*)`.

---

## Page 25 — SELF, CROSS & NATURAL

*Hierarchical Trees, Pair Comparisons, Cartesian Grids & Why Avoid NATURAL JOIN*

> [!TIP]
> Use CROSS JOIN cleanly to build reporting date/product scaffolds, then LEFT JOIN actual metrics onto them!

### 1. SELF JOIN (Table Joined to Itself)

- Joins a table with itself using **two different aliases** (`e` and `m`).
- Classic use: **Manager → Employee**, Categories, Referrals!

```sql
SELECT e.name AS emp, COALESCE(m.name, 'CEO') AS mgr
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id
ORDER BY e.id;
```

**Output:**

```text
Elena | CEO
Farid | Elena
Gita | Elena
Hari | Gita
```

### 2. Pairwise Self-Join (Unique Pairs!)

- Find distinct pairs in the same city/dept using `a.id < b.id` (prevents `(Ada, Ada)` AND avoids `(Ada, Cara)` + `(Cara, Ada)` duplicate reverse pairs!).

```sql
SELECT a.name, b.name
FROM customers a
JOIN customers b ON a.city = b.city AND a.id < b.id;
```

**Output:**

```text
Ada | Cara
```

### 3. CROSS JOIN (Cartesian Product)

- Pairs **EVERY row** of A with **EVERY row** of B (`M * N` rows — NO `ON` clause!).

```sql
WITH sizes(s) AS (VALUES ('S'),('M')),
     cols(c)  AS (VALUES ('Red'),('Blue'))
SELECT s, c FROM sizes CROSS JOIN cols;
```

**Output:**

```text
S | Red
S | Blue
M | Red
M | Blue
```

### 4. CROSS JOIN + LEFT JOIN Zero-Fill Report!

- Build a complete calendar/category scaffold via `CROSS JOIN`, then `LEFT JOIN` facts so empty months still show `0`!

**All Days x Categories Including Zero-Sale Days:**

```sql
SELECT d.day, c.cat, COALESCE(SUM(s.amt), 0) AS revenue
FROM calendar_days d
CROSS JOIN categories c
LEFT JOIN sales s ON s.day = d.day AND s.cat = c.cat
GROUP BY d.day, c.cat;
```

### 5. Why Avoid NATURAL JOIN!

- ❌ `NATURAL JOIN` silently joins on ALL columns sharing identical names (`updated_at`, `name`, `id`)!
- ❌ Adding a `created_at` column months later silently breaks old `NATURAL JOIN` queries returning **0 rows**!

- ✅ Always write explicit `ON a.fk = b.pk`!

### 6. LATERAL Joins (For-Each Subquery!)

- **`CROSS JOIN LATERAL` (Postgres / MySQL 8.0.14+) / `CROSS APPLY` (MSSQL):** Runs a correlated subquery **per left row** — cleanest way to grab Top-N items per customer!

**Latest 2 Orders Per Customer (Postgres/MySQL 8):**

```sql
SELECT c.name, o.id, o.total
FROM customers c
LEFT JOIN LATERAL (
  SELECT id, total FROM orders WHERE cust_id = c.id ORDER BY order_date DESC LIMIT 2
) o ON TRUE;
```

### 7. Comparing Join Sizes (3 Rows x 4 Rows)

| Join Type | Row Count Bounds |
|---|---|
| INNER JOIN | 0 to M * N (typically <= N) |
| LEFT JOIN | >= M (left count) |
| CROSS JOIN | Strictly M * N (3 x 4 = 12) |

### 8. Multi-Level Hierarchies

- Use `SELF JOIN` for fixed 2–3 levels (`emp -> mgr`), OR **Recursive CTE** (Page 30) for arbitrary N-level trees!

### 9. Common Mistakes

- ❌ Using `INNER` instead of `LEFT` on `employees -> manager` (drops the CEO whose `manager_id` is `NULL`!).
- ❌ Accidental `CROSS JOIN` on 100K x 100K tables = **10 BILLION rows**!

### 10. Key Points

- ✅ Use distinct table aliases (`e`, `m`) for readable `SELF JOIN`s.
- ✅ Deduplicate unordered self-pairs cleanly via `a.id < b.id`.
- ✅ `CROSS JOIN` is awesome for size grids & gap-free calendars.
- ✅ Never use `NATURAL JOIN` in production schemas.

---

## Page 26 — UNION, INTERSECT & EXCEPT

*Stacking Query Results Vertically: Deduplication, Performance & Sorting*

> [!TIP]
> Prefer UNION ALL over UNION when duplicates don't exist or don't matter — UNION ALL skips expensive sorting!

### 1. Set Ops vs Joins (Vertical vs Horizontal)

- `JOIN` combines columns **side-by-side** (horizontally).
- `UNION` / `INTERSECT` / `EXCEPT` stack rows **vertically**!

### 2. Two Strict Compatibility Rules

1. Both queries MUST return the **exact same number of columns**.
2. Corresponding columns MUST have **compatible data types** (`INT` + `INT`, `TEXT` + `TEXT`).

> [!NOTE]
> Output column names come strictly from the **FIRST** `SELECT` statement!

### 3. UNION vs UNION ALL

| Operator | Duplicates | Speed |
|---|---|---|
| UNION | Removed (sorts/hashes) | Slower |
| UNION ALL | Kept all rows | Fastest O(N) |

```sql
SELECT city FROM customers WHERE id = 1
UNION ALL
SELECT city FROM customers WHERE id = 3;
```

**Output:**

```text
Delhi
Delhi
```

### 4. INTERSECT (Common Rows in Both)

- Returns rows present in BOTH Query 1 and Query 2 (deduplicated!).

```sql
SELECT id FROM customers
INTERSECT
SELECT cust_id FROM orders ORDER BY 1;
```

**Output:**

```text
1
2
3
```

### 5. EXCEPT / MINUS (Rows in A Not in B)

- Returns rows in Query 1 missing from Query 2 (Oracle calls it `MINUS`).
- Great for quick set subtraction (`NULL`-safe!).

```sql
SELECT id FROM customers
EXCEPT
SELECT cust_id FROM orders;
```

**Output:**

```text
4
```

### 6. Ordering & Limiting Combined Results

- `ORDER BY` & `LIMIT` go ONCE at the **very end** (wrap individual legs in `(...)` if needed).

```sql
SELECT name AS label FROM customers WHERE id <= 2
UNION
SELECT dept FROM employees
ORDER BY label ASC;
```

**Output:**

```text
Ada
Bob
Eng
Sales
```

### 7. Tagging Row Origin in UNION ALL

- Combine disparate event tables cleanly with a string literal source tag (AND avoids unnecessary dedup work!).

```sql
SELECT 'cust' AS kind, name FROM customers WHERE id = 1
UNION ALL
SELECT 'emp', name FROM employees WHERE id = 1;
```

**Output:**

```text
cust | Ada
emp | Elena
```

### 8. NULLs in Set Operations!

- Unlike `WHERE NULL = NULL` (`UNKNOWN`), `UNION`/`INTERSECT`/`EXCEPT` treat **two `NULL`s as identical** for deduplication/matching!

### 9. Dialect Support Summary

| Engine | UNION/ALL | INTERSECT / EXCEPT |
|---|---|---|
| PostgreSQL / SQLite / MSSQL | Yes | Yes |
| MySQL 8.0.31+ | Yes | Yes (added 8.0.31!) |
| Oracle | Yes | MINUS instead of EXCEPT |

### 10. Common Set-Op Mistakes

- ❌ Putting `ORDER BY` in middle before `UNION` without parentheses → Syntax Error!
- ❌ Using `UNION` out of habit when combining mutually exclusive sets (`UNION ALL` saves sorting RAM!).

### 11. Key Points

- ✅ Match column count & types across every `SELECT` leg.
- ✅ Default to **`UNION ALL`** unless deduplication is genuinely needed.
- ✅ First `SELECT` dictates output column names.
- ✅ Put final `ORDER BY` at the very bottom.

---

## Page 27 — Visual Join Guide

*All 7 Relational Join Patterns Side-by-Side (Venn Diagrams & Anti-Joins)*

> [!TIP]
> Master all 7 Venn patterns cleanly — Left Anti-Join (LEFT JOIN + WHERE b.id IS NULL) shows up in nearly every SQL interview!

### 1. 1. INNER JOIN (Intersection)

**Matches on Both Sides:**

```sql
SELECT * FROM a
INNER JOIN b ON a.id = b.a_id;
```

### 2. 2. LEFT JOIN (All Left + Match)

**All A, NULLs Where B Missing:**

```sql
SELECT * FROM a
LEFT JOIN b ON a.id = b.a_id;
```

### 3. 3. LEFT ANTI-JOIN (Only A!)

**A Rows With NO Match in B:**

```sql
SELECT a.* FROM a
LEFT JOIN b ON a.id = b.a_id
WHERE b.a_id IS NULL;
```

### 4. 4. RIGHT JOIN (All Right + Match)

**All B, NULLs Where A Missing:**

```sql
SELECT * FROM a
RIGHT JOIN b ON a.id = b.a_id;
```

### 5. 5. FULL OUTER JOIN (All Both)

**Everything from Both Tables:**

```sql
SELECT * FROM a
FULL OUTER JOIN b ON a.id = b.a_id;
```

### 6. 6. Symmetric Difference (Unmatched)

**Audit Sync Mismatches:**

```sql
SELECT * FROM a
FULL OUTER JOIN b ON a.id = b.a_id
WHERE a.id IS NULL OR b.a_id IS NULL;
```

### 7. 7. CROSS JOIN & SELF JOIN

- `CROSS JOIN`: Every pair `M x N`.
- `SELF JOIN`: Same table twice (`emp` -> `mgr`).

**All Combos:**

```sql
SELECT * FROM colors CROSS JOIN sizes;
```

### 8. JOIN vs EXISTS Semi-Join Watch!

- Question: *"List customers who placed at least one order."*
- `INNER JOIN orders` outputs **Ada TWICE** unless you add `DISTINCT`!
- `WHERE EXISTS (SELECT 1 FROM orders o WHERE o.cust_id = c.id)` outputs **Ada ONCE** cleanly & stops scanning on first match!

```sql
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.cust_id = c.id)
ORDER BY c.id;
```

**Output:**

```text
Ada
Bob
Cara
```

### 9. Duplicate Keys Multiplication Reminder

> [!NOTE]
> If `A` has `3` rows with key `x` and `B` has `2` rows with key `x`, `INNER JOIN` produces `3 * 2 = 6` rows! Check uniqueness of join keys before summing!

### 10. Quick Pattern Picker

| Question Goal | Best Pattern |
|---|---|
| Only matching pairs + columns from both | INNER JOIN |
| Keep all left rows + counts (include 0) | LEFT JOIN + COUNT(child.id) |
| Find left rows missing in right | NOT EXISTS or LEFT ANTI-JOIN |
| Check if at least 1 child exists (no child cols needed) | WHERE EXISTS (...) |

---

## Page 28 — SQL Subqueries

*Scalar, Multi-Row (IN / ANY / ALL), Derived Tables & Nested Pitfalls*

> [!TIP]
> Never use `NOT IN (subquery)` if the inner column might contain NULL — use `NOT EXISTS` or add `WHERE col IS NOT NULL`!

### 1. What is a Subquery?

- A query nested inside `( ... )` within `SELECT`, `FROM`, `WHERE`, or `HAVING`.
- **Non-correlated:** Runs once independently; **Correlated:** Runs per outer row.

```mermaid
flowchart LR
    N0["Inner Query — Runs First"] --> N1["Value / Table — Result"]
    N1 --> N2["Outer Query — Evaluates"]
```

### 2. 1. Scalar Subquery (1 Row, 1 Col)

- Returns a single value usable with `=`, `>`, `<`, or directly in `SELECT`!

```sql
SELECT id, total FROM orders
WHERE total > (SELECT AVG(total) FROM orders)
ORDER BY id;
```

**Output:**

```text
101 | 250.0
104 | 400.0
```

### 3. 2. Multi-Row IN Subquery

- Checks membership in a list of single-column results.

```sql
SELECT id, total FROM orders
WHERE cust_id IN (SELECT id FROM customers WHERE city = 'Delhi')
ORDER BY id;
```

**Output:**

```text
101 | 250.0
102 | 150.0
104 | 400.0
```

### 4. 3. Derived Table (FROM Subquery)

- Aggregate inside `FROM ( ... ) AS sub`, then aggregate or join the result! (Must give alias `sub`!)

```sql
SELECT MAX(cust_total) AS top_spend
FROM (
  SELECT cust_id, SUM(total) AS cust_total FROM orders GROUP BY cust_id
) AS t;
```

**Output:**

```text
400.0
```

### 5. 4. Scalar Subquery in SELECT List

```sql
SELECT id, total,
       ROUND(total - (SELECT AVG(total) FROM orders), 1) AS diff
FROM orders WHERE id = 104;
```

**Output:**

```text
104 | 400.0 | 177.5
```

### 6. ANY / SOME and ALL (PG / MySQL / MSSQL)

| Predicate | True When... |
|---|---|
| x > ANY (sub) | x > smallest item (at least 1) |
| x > ALL (sub) | x > largest item (beats EVERY row) |
| x = ANY (sub) | Identical to x IN (sub) |

> [!NOTE]
> Notice: `> ALL (...)` returns **TRUE** on empty subqueries, and `FALSE` if any `NULL` exists!

### 7. CRITICAL: The NOT IN + NULL Bug!

- ❌ `SELECT name FROM customers WHERE id NOT IN (SELECT manager_id FROM employees);` → **RETURNS 0 ROWS!** Why? Elena's `manager_id` is `NULL`, making `id != NULL` `UNKNOWN` for everyone!!

```sql
-- Safe Fix: filter IS NOT NULL (or use NOT EXISTS):
SELECT name FROM customers
WHERE id NOT IN (SELECT manager_id FROM employees WHERE manager_id IS NOT NULL)
ORDER BY id;
```

**Output:**

```text
Bob
Dev
```

### 8. HAVING Subquery Comparison

```sql
SELECT dept FROM employees GROUP BY dept
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees);
```

**Output:**

```text
Eng
```

### 9. Subquery Mistakes

- ❌ Scalar `WHERE x = (SELECT ...)` crashing with *"Subquery returned > 1 row"* (add `IN` or `LIMIT 1`).
- ❌ Forgetting alias on derived table `FROM (...) sub` (syntax error in MySQL/PG!).

### 10. Key Points

- ✅ Use `=` with guaranteed 1-row scalar subqueries; `IN` for lists.
- ✅ Always guard `NOT IN` against `NULL`s or use `NOT EXISTS`.
- ✅ Name every derived table alias (`FROM (...) AS sub`).
- ✅ Prefer **CTEs (`WITH`)** over 3-deep nested subqueries!

---

## Page 29 — EXISTS & Correlated

*Correlated Inner Queries, EXISTS / NOT EXISTS Short-Circuiting & Correlated DML*

> [!TIP]
> EXISTS (SELECT 1 FROM ...) is NULL-safe AND stops scanning as soon as 1 matching row is found!

### 1. How Correlated Subqueries Work

- Inner query references a column from the outer table (`e2.dept = e1.dept`).
- Logically evaluates once per outer row (though optimizers often transform it into a fast Hash Semi-Join!).

```mermaid
flowchart LR
    N0["Outer Row r1"] --> N1["Run Inner — Using r1.col"]
    N1 --> N2["Check Condition"]
    N2 --> N3["Next Outer r2"]
```

### 2. Example: Above Department Average

```sql
SELECT e1.name, e1.dept, e1.salary
FROM employees e1
WHERE e1.salary > (
  SELECT AVG(e2.salary) FROM employees e2 WHERE e2.dept = e1.dept
);
```

**Output:**

```text
Elena | Eng | 120
```

### 3. EXISTS (Semi-Join — Short Circuits!)

- Tests ONLY if >= 1 row exists — `SELECT 1` is ignored; only existence counts!
- Avoids duplicate rows cleanly vs `INNER JOIN`!

```sql
SELECT c.name FROM customers c
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.cust_id = c.id AND o.total >= 250
) ORDER BY c.id;
```

**Output:**

```text
Ada
Cara
```

### 4. NOT EXISTS (The Safe Anti-Join!)

- Returns outer rows where inner query finds 0 matches — **100% immune to `NULL` traps** unlike `NOT IN`!

```sql
-- Customers who are NOT listed as any employee's manager_id (safe even with NULL manager_id!):
SELECT name FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM employees e WHERE e.manager_id = c.id
) ORDER BY c.id;
```

**Output:**

```text
Bob
Dev
```

### 5. IN vs EXISTS Performance Guide

| Case | Better Choice |
|---|---|
| Tiny static list ('a','b') | IN ('a', 'b') |
| Checking presence in large child table | EXISTS (indexed FK) |
| Anti-join with possible NULLs | NOT EXISTS (ALWAYS!) |
| Need columns from child table too | INNER / LEFT JOIN |

### 6. Correlated UPDATE & DELETE

- Update or clean rows dynamically based on child summaries cleanly:

**Standard Correlated Update:**

```sql
UPDATE customers c
SET tier = 'VIP'
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.cust_id = c.id AND o.total >= 400
);
```

### 7. Correlated Scalar in SELECT (Careful!)

```sql
SELECT c.name,
  (SELECT COUNT(*) FROM orders o WHERE o.cust_id = c.id) AS ords
FROM customers c ORDER BY c.id;
```

**Output:**

```text
Ada | 2
Bob | 1
Cara | 1
Dev | 0
```

### 8. Does SELECT 1 vs SELECT * Matter in EXISTS?

> [!NOTE]
> In ALL modern engines (Postgres, MySQL, MSSQL, SQLite), `EXISTS (SELECT *)` and `EXISTS (SELECT 1)` generate identical plans — columns inside `EXISTS` are ignored!

### 9. Common Correlated Pitfalls

- ❌ Forgetting outer correlation predicate inside `EXISTS` (`WHERE 1=1`) makes it TRUE for ALL rows!
- ❌ Reusing same alias inside & outside (`FROM emp e ... WHERE EXISTS (... FROM emp e)`) causes inner table to shadow outer!

### 10. Key Points

- ✅ Always use distinct aliases (`e1`, `e2`) for correlated outer/inner tables.
- ✅ `EXISTS` replaces `JOIN + DISTINCT` for simple existence checks.
- ✅ Always choose `NOT EXISTS` over `NOT IN (subquery)`.
- ✅ Ensure inner correlation key (`o.cust_id`) is indexed!

---

## Page 30 — CTEs & Recursive WITH

*Readable Top-Down Pipelines, Chained CTEs & Hierarchical Tree Traversal*

> [!TIP]
> Refactor ugly nested subqueries into sequential CTEs (`WITH step1 AS ..., step2 AS ...`) for effortless reading!

### 1. What is a CTE (WITH Clause)?

- **Common Table Expression:** A temporary named result set scoped cleanly to ONE SQL statement.
- Reads top-to-bottom like clean functions instead of inside-out parentheses!

```mermaid
flowchart LR
    N0["CTE 1 — Clean Data"] --> N1["CTE 2 — Aggregate"]
    N1 --> N2["Final — SELECT"]
```

### 2. Chaining Multiple CTEs

- Use ONE `WITH` keyword at the top, separated by commas `,` — later CTEs can query earlier ones cleanly!

```sql
WITH
  paid AS (SELECT cust_id, SUM(total) AS spent FROM orders WHERE status='paid' GROUP BY cust_id),
  vips AS (SELECT c.name, p.spent FROM paid p JOIN customers c ON c.id = p.cust_id)
SELECT name, spent FROM vips ORDER BY name;
```

**Output:**

```text
Ada | 400.0
Cara | 400.0
```

### 3. Recursive CTE Anatomy (WITH RECURSIVE)

- Traverses arbitrary-depth trees (org charts, category breadcrumbs) & generates number/date sequences cleanly:

```sql
WITH RECURSIVE nums(n) AS (
  SELECT 1               -- Anchor base case
  UNION ALL
  SELECT n + 1 FROM nums WHERE n < 5 -- Recursive step + STOP guard!
)
SELECT GROUP_CONCAT(n, ',') FROM nums;
```

**Output:**

```text
1,2,3,4,5
```

### 4. Recursive Rules Checklist

1. Start with `WITH RECURSIVE` (MSSQL omits `RECURSIVE`).
2. Provide **Anchor** member.
3. Combine with `UNION ALL` (or `UNION` to guard graph cycles).
4. Include strict stopping `WHERE` condition!

### 5. Org Chart Tree Traversal (Employees)

```sql
WITH RECURSIVE org AS (
  SELECT id, name, 0 AS lvl, name AS path
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, o.lvl + 1, o.path || ' > ' || e.name
  FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT lvl, path FROM org ORDER BY id;
```

**Output:**

```text
0 | Elena
1 | Elena > Farid
1 | Elena > Gita
2 | Elena > Gita > Hari
```

### 6. CTEs Inside DELETE / UPDATE / INSERT

**Clean Batch Cleanup:**

```sql
WITH stale AS (
  SELECT id FROM orders
  WHERE status = 'pending'
)
DELETE FROM orders
WHERE id IN (SELECT id FROM stale);
```

### 7. CTE Optimization & Materialization

- PostgreSQL 12+ inlines non-recursive CTEs automatically (or force cache via `AS MATERIALIZED (...)`)!

### 8. Common CTE Mistakes

- ❌ Repeating `WITH` twice between chained CTEs (`WITH a AS (...), b AS (...)` — only 1 `WITH`!).
- ❌ Infinite recursion loop from missing `WHERE depth < 100` (or cyclic data!).
- ❌ Thinking CTE stays alive across two separate semicolon statements (it ends at `;`!).

### 9. Key Points

- ✅ CTEs make complex reporting queries readable and self-documenting.
- ✅ Chain data-prep steps cleanly via comma-separated CTEs.
- ✅ Use `WITH RECURSIVE` for hierarchies & date-series generation.
- ✅ Note: CTEs are supported in PostgreSQL, MySQL 8+, SQLite 3.8.3+, MSSQL & Oracle.

---

## Page 31 — Window Functions (1)

*OVER(), PARTITION BY, Running Totals & Comparing Rows Without Collapsing Them*

> [!TIP]
> Unlike GROUP BY, Window Functions keep EVERY individual detail row intact while adding group or running metrics!

### 1. GROUP BY vs Window Functions (OVER)

```mermaid
flowchart LR
    N0["GROUP BY — 4 Rows -> 2"] --> N1["vs"]
    N1 --> N2["OVER() — 4 Rows -> 4!"]
```

- Compute averages, sums, counts, or ranks alongside detail columns with NO self-join!

### 2. Anatomy of OVER (PARTITION / ORDER)

**Syntax:**

```sql
FUNC() OVER (
  PARTITION BY group_col
  ORDER BY sort_col
)
```

- `OVER ()` empty = entire result set is 1 window.
- `PARTITION BY` creates group buckets without collapsing rows.

### 3. Global % of Total (OVER ())

```sql
SELECT id, total,
       ROUND(100.0 * total / SUM(total) OVER (), 1) AS pct
FROM orders ORDER BY id;
```

**Output:**

```text
101 | 250.0 | 28.1
102 | 150.0 | 16.9
103 | 90.0 | 10.1
104 | 400.0 | 44.9
```

### 4. Partition Aggregates (Compare Row vs Dept)

```sql
SELECT name, dept, salary,
       AVG(salary) OVER (PARTITION BY dept) AS dept_avg,
       salary - AVG(salary) OVER (PARTITION BY dept) AS diff
FROM employees ORDER BY id;
```

**Output:**

```text
Elena | Eng | 120 | 107.5 | 12.5
Farid | Eng | 95 | 107.5 | -12.5
Gita | Sales | 80 | 80.0 | 0.0
Hari | Sales | 80 | 80.0 | 0.0
```

### 5. Named WINDOW w AS (...) Reuse

- Define a shared window once at the bottom instead of duplicating `OVER (...)` 4 times!

**DRY Window Clause:**

```sql
SELECT dept, SUM(salary) OVER w, COUNT(*) OVER w
FROM employees
WINDOW w AS (PARTITION BY dept);
```

### 6. Running Cumulative Sum (ORDER BY!)

- Adding `ORDER BY` inside `OVER (...)` switches from "whole partition" to **"cumulative up to current row"**!

```sql
SELECT id, order_date, total,
       SUM(total) OVER (ORDER BY order_date, id) AS running_rev
FROM orders ORDER BY order_date, id;
```

**Output:**

```text
101 | 2026-10-01 | 250.0 | 250.0
102 | 2026-10-05 | 150.0 | 400.0
103 | 2026-10-08 | 90.0 | 490.0
104 | 2026-10-10 | 400.0 | 890.0
```

### 7. Partitioned Running Total

```sql
SELECT cust_id, id, total,
       SUM(total) OVER (PARTITION BY cust_id ORDER BY id) AS cust_cum
FROM orders WHERE cust_id = 1;
```

**Output:**

```text
1 | 101 | 250.0 | 250.0
1 | 102 | 150.0 | 400.0
```

### 8. Execution Order: WHERE vs Window!

> [!NOTE]
> You **CANNOT** put window functions in `WHERE` (`WHERE ROW_NUMBER() OVER () = 1` fails!). Wrap the window in a CTE (`WITH`), then filter in the outer `WHERE`!

### 9. Common Window Traps

- ❌ Tie rows in `SUM() OVER (ORDER BY non_unique_col)` use default `RANGE` — identical dates lump together unless you add `, id` tie-breaker or `ROWS`!

### 10. Key Points

- ✅ `OVER ()` computes across all rows; `PARTITION BY` resets per group.
- ✅ `ORDER BY` inside `OVER` computes running/cumulative values.
- ✅ Filter window outputs cleanly by wrapping inside a CTE.
- ✅ Use `WINDOW w AS (...)` to keep multi-metric queries concise.

---

## Page 32 — Ranking & LAG / LEAD

*ROW_NUMBER, RANK, DENSE_RANK, NTILE, Top-N Per Group & LAG / LEAD*

> [!TIP]
> Wrap ROW_NUMBER() / DENSE_RANK() OVER (PARTITION BY grp ORDER BY val DESC) in a CTE to solve ANY Top-N-Per-Group query cleanly!

### 1. ROW_NUMBER vs RANK vs DENSE_RANK

| Function | Tied Salaries [120, 95, 80, 80] | Tie Behavior |
|---|---|---|
| ROW_NUMBER() | 1, 2, 3, 4 | Always unique sequential (breaks ties arbitrarily) |
| RANK() | 1, 2, 3, 3 (next is 5!) | Same rank on tie, SKIPS next gap |
| DENSE_RANK() | 1, 2, 3, 3 (next is 4!) | Same rank on tie, NO gaps! |

```sql
SELECT name, salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC, id) AS rn,
  RANK()       OVER (ORDER BY salary DESC) AS rnk,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS drnk
FROM employees ORDER BY salary DESC, id;
```

**Output:**

```text
Elena | 120 | 1 | 1 | 1
Farid | 95 | 2 | 2 | 2
Gita | 80 | 3 | 3 | 3
Hari | 80 | 4 | 3 | 3
```

### 2. NTILE(n) Bucketing (Quartiles)

- Splits sorted rows into `n` roughly equal buckets (`1..n`) — ideal for top 25% / median quartiles!

```sql
SELECT id, total, NTILE(2) OVER (ORDER BY total DESC) AS half
FROM orders ORDER BY total DESC;
```

**Output:**

```text
104 | 400.0 | 1
101 | 250.0 | 1
102 | 150.0 | 2
103 | 90.0 | 2
```

### 3. Classic Top-N Per Group Recipe!

- Find the highest-paid employee (or latest order) in **each department/customer**:

```sql
WITH ranked AS (
  SELECT dept, name, salary,
         DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS r
  FROM employees
)
SELECT dept, name, salary FROM ranked WHERE r = 1 ORDER BY dept, name;
```

**Output:**

```text
Eng | Elena | 120
Sales | Gita | 80
Sales | Hari | 80
```

### 4. Deduplication With ROW_NUMBER()

**Keep Latest Row Per Email:**

```sql
WITH dedup AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY email ORDER BY updated_at DESC) rn
  FROM users
) SELECT * FROM dedup WHERE rn = 1;
```

### 5. LAG() & LEAD() (Previous / Next Row)

- Peek at previous row (`LAG(col, offset, default)`) or next row (`LEAD(...)`) cleanly for day-over-day diffs & session funnels!

```sql
SELECT id, order_date, total,
       LAG(total, 1, 0) OVER (ORDER BY order_date) AS prev_amt,
       total - LAG(total, 1, total) OVER (ORDER BY order_date) AS delta
FROM orders ORDER BY order_date;
```

**Output:**

```text
101 | 2026-10-01 | 250.0 | 0 | 0.0
102 | 2026-10-05 | 150.0 | 250.0 | -100.0
103 | 2026-10-08 | 90.0 | 150.0 | -60.0
104 | 2026-10-10 | 400.0 | 90.0 | 310.0
```

### 6. FIRST_VALUE & NTH_VALUE

```sql
SELECT name, dept, FIRST_VALUE(name) OVER (PARTITION BY dept ORDER BY salary DESC) AS top_earner
FROM employees ORDER BY id;
```

**Output:**

```text
Elena | Eng | Elena
Farid | Eng | Elena
Gita | Sales | Gita
Hari | Sales | Gita
```

### 7. QUALIFY Clause (Modern Shortcut!)

- Snowflake, BigQuery & DuckDB let you write `QUALIFY ROW_NUMBER() OVER (...) = 1` directly without a wrapper CTE!

### 8. Common Ranking Pitfalls

- ❌ Using `ROW_NUMBER() = 2` for "2nd Highest Salary" when ties exist (`DENSE_RANK() = 2` handles ties accurately!).
- ❌ Leaving out `ORDER BY` inside `RANK() OVER (...)` (mandatory!).

### 9. Key Points

- ✅ `ROW_NUMBER`: 1 row per rank; `RANK`: skips gaps; `DENSE_RANK`: no gaps.
- ✅ Combine Window + CTE (`WHERE rnk <= N`) for Top-N per group.
- ✅ `LAG` & `LEAD` eliminate messy self-joins for time-series deltas.
- ✅ Pass a 3rd fallback default to `LAG(col, 1, 0)` to avoid `NULL` edge rows.

---

## Page 33 — Window Frames

*ROWS vs RANGE BETWEEN, Moving Averages & Avoiding LAST_VALUE() Frame Trap*

> [!TIP]
> By default ORDER BY implies RANGE UNBOUNDED PRECEDING TO CURRENT ROW — ALWAYS specify ROWS BETWEEN when using LAST_VALUE()!

### 1. What is a Window Frame?

- Sub-slices which rows inside a partition feed the window aggregate relative to each `CURRENT ROW`!

**Syntax:**

```sql
ROWS|RANGE BETWEEN start AND end
```

### 2. Frame Boundary Keywords

| Boundary | Meaning |
|---|---|
| UNBOUNDED PRECEDING | Very first row of current partition |
| N PRECEDING | Exact N rows (ROWS) or value delta (RANGE) before |
| CURRENT ROW | The row currently being evaluated |
| N FOLLOWING / UNBOUNDED FOLLOWING | N rows after / Very last row of partition |

### 3. Rolling / Moving Average (ROWS)

- Compute a 2-order sliding average cleanly using `ROWS BETWEEN 1 PRECEDING AND CURRENT ROW`!

```sql
SELECT id, total,
  ROUND(AVG(total) OVER (ORDER BY id ROWS BETWEEN 1 PRECEDING AND CURRENT ROW), 1) AS roll_avg
FROM orders ORDER BY id;
```

**Output:**

```text
101 | 250.0 | 250.0
102 | 150.0 | 200.0
103 | 90.0 | 120.0
104 | 400.0 | 245.0
```

### 4. ROWS vs RANGE Critical Difference!

| Mode | On Tied Values [80, 80] |
|---|---|
| ROWS | Strictly physical row-by-row (1st 80, then 2nd 80) |
| RANGE | Peers share SAME value -> sums BOTH 80s together! |

### 5. THE FAMOUS LAST_VALUE() BUG!

- ❌ `LAST_VALUE(name) OVER (PARTITION BY dept ORDER BY salary)` defaults end frame to `CURRENT ROW` — so it just echoes the current employee instead of the top earner!

```sql
-- Fixed with UNBOUNDED FOLLOWING:
SELECT name, dept,
  LAST_VALUE(name) OVER (PARTITION BY dept ORDER BY salary ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS highest
FROM employees ORDER BY id;
```

**Output:**

```text
Elena | Eng | Elena
Farid | Eng | Elena
Gita | Sales | Hari
Hari | Sales | Hari
```

### 6. Centered Moving Window

**Prev + Current + Next Row Avg:**

```sql
AVG(val) OVER (
  ORDER BY day
  ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
)
```

### 7. Time-Range Intervals (PG / SQLite 3.28+)

**True 7-Day Date Window (PG):**

```sql
SUM(amt) OVER (
  ORDER BY order_date
  RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
)
```

### 8. Common Frame Mistakes

- ❌ Forgetting `UNBOUNDED FOLLOWING` on `LAST_VALUE` / `NTH_VALUE`.
- ❌ Confusing `RANGE` default when running totals have duplicate `ORDER BY` dates/salaries (use `ROWS UNBOUNDED PRECEDING` or add `, id`!).

### 9. Key Points

- ✅ `ROWS` counts exact rows; `RANGE` groups logical value peers.
- ✅ Use `ROWS BETWEEN N PRECEDING AND CURRENT ROW` for clean moving averages.
- ✅ Specify `BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` on `LAST_VALUE()`.
- ✅ `EXCLUDE CURRENT ROW` skips self inside modern ANSI frames.

---

## Page 34 — Views & Materialized

*Virtual Saved Queries, Security Abstraction, Updatable Rules & Materialized Views*

> [!TIP]
> Standard Views store NO data (re-run query every read); Materialized Views cache physical results cleanly for dashboards!

### 1. What is a SQL View?

- A named **virtual table** defined by a stored `SELECT` query.
- Takes zero row storage (always reflects latest underlying table edits!).

```mermaid
flowchart LR
    N0["User Queries — paid_orders_v"] --> N1["View Expands — Saved SELECT"]
    N1 --> N2["Reads Base — customers+orders"]
```

### 2. CREATE & DROP VIEW Syntax

```sql
CREATE TEMP VIEW vip_orders AS
SELECT o.id, c.name, o.total
FROM orders o JOIN customers c ON o.cust_id = c.id
WHERE o.status = 'paid';

SELECT name, SUM(total) FROM vip_orders GROUP BY name ORDER BY name;
```

**Output:**

```text
Ada | 400.0
Cara | 400.0
```

### 3. Why Use Views?

- ✅ **Simplicity:** Hide messy 6-table joins behind `SELECT * FROM order_summary`.
- ✅ **Column/Row Security:** Expose `id, name, city` while hiding `salary`, `ssn`, `password_hash`!
- ✅ **Backward Compatibility:** Refactor physical tables while keeping legacy views unchanged.

### 4. Updatable View Restrictions

- You CAN `INSERT`/`UPDATE` through simple 1-table views — adds `WITH CHECK OPTION` to block invisible edits!

- ❌ Views with `JOIN`, `GROUP BY`, `DISTINCT`, `UNION`, or aggregates are **READ-ONLY**!

### 5. Standard View vs Materialized View

| Aspect | Standard View | Materialized View |
|---|---|---|
| Stores Data? | No (virtual) | Yes (cached on disk) |
| Freshness | Always live real-time | Snapshot until REFRESH |
| Can Be Indexed? | No (mostly) | Yes (B-Tree indexes!) |
| Best Use | Security, clean DRY SQL | Heavy BI analytics |

### 6. Materialized Views (Postgres / Oracle)

**Create, Index & Refresh Without Blocking Reads:**

```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT DATE_TRUNC('month', order_date) AS mon, SUM(total) AS rev
FROM orders GROUP BY 1;

CREATE UNIQUE INDEX idx_mv_mon ON mv_monthly_sales (mon);
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_sales;
```

### 7. View Nesting Performance Danger!

> [!NOTE]
> Avoid stacking views 4 levels deep (`view4 -> view3 -> view2 -> tables`)! Optimizers struggle and query unnecessary extra joins silently.

### 8. Replacing vs Dropping Views

**Update Existing View Cleanly (PG/MySQL):**

```sql
CREATE OR REPLACE VIEW v_users AS
SELECT id, name, city FROM customers;
DROP VIEW IF EXISTS v_users;
```

### 9. Common View Mistakes

- ❌ Thinking a regular `CREATE VIEW` caches heavy joins like a Materialized View.
- ❌ Putting `ORDER BY` inside a View definition (ignored by optimizer or wasted sort!).
- ❌ Note: MySQL lacks native `MATERIALIZED VIEW` (simulate via summary table + scheduled event).

### 10. Key Points

- ✅ Views simplify complex joins and restrict column visibility.
- ✅ Regular views execute their underlying query on EVERY access.
- ✅ Materialized Views cache results for fast BI (need manual/cron `REFRESH`).
- ✅ Don't nest views multiple layers deep.

---

## Page 35 — Transactions & ACID

*Atomicity, Consistency, Isolation, Durability & COMMIT / ROLLBACK / SAVEPOINT*

> [!TIP]
> Always keep database transactions as short as possible — NEVER hold a transaction open while calling external HTTP APIs!

### 1. What is a Transaction?

- A logical unit of 1+ SQL statements that succeeds all together or fails completely unchanged!
- Classic example: Bank transfer = debit Account A + credit Account B.

```mermaid
flowchart LR
    N0["BEGIN — Start TX"] --> N1["Debit A — Credit B"]
    N1 --> N2["COMMIT — Save Both!"]
    N2 --> N3["Rollback — Undo All"]
```

### 2. The 4 ACID Guarantees

| Letter | Property | Guarantee Provided |
|---|---|---|
| A | Atomicity | All-or-nothing: power loss/error rolls back entire TX cleanly |
| C | Consistency | Only constraint-valid transitions move DB state forward |
| I | Isolation | Concurrent transactions don't corrupt each other mid-flight |
| D | Durability | Committed data survives crashes via WAL / redo logs on disk |

### 3. Transaction Control Commands (TCL)

```sql
CREATE TEMP TABLE acct (id INT, bal INT);
INSERT INTO acct VALUES (1, 500), (2, 100);
BEGIN;
  UPDATE acct SET bal = bal - 200 WHERE id = 1;
  SAVEPOINT sp1;
  UPDATE acct SET bal = 9999 WHERE id = 2; -- mistake!
  ROLLBACK TO sp1;
  UPDATE acct SET bal = bal + 200 WHERE id = 2;
COMMIT;
SELECT id, bal FROM acct ORDER BY id;
```

**Output:**

```text
1 | 300
2 | 300
```

### 4. Autocommit Mode Behavior

- By default in MySQL/PG/SQLite, **every single query auto-commits** individually!
- Starting `BEGIN` / `START TRANSACTION` disables autocommit until `COMMIT` or `ROLLBACK`.

### 5. SAVEPOINT (Partial Rollback)

- Creates named checkpoints INSIDE a transaction so an error recovers safely without discarding prior work!

**Syntax:**

```sql
SAVEPOINT name;
ROLLBACK TO [SAVEPOINT] name;
RELEASE SAVEPOINT name;
```

### 6. Write-Ahead Logging (WAL / Undo Logs)

- Engines append edits sequentially to a crash-safe **WAL** log BEFORE returning `COMMIT OK`, guaranteeing **Durability** rapidly!

### 7. DDL Auto-Commit Dialect Difference

| Engine | Can Rollback CREATE/ALTER TABLE? |
|---|---|
| PostgreSQL / SQLite / MSSQL | Yes (Full Transactional DDL!) |
| MySQL / Oracle | No (Implicit COMMIT on DDL!) |

### 8. App Pattern (try / commit / rollback)

**Safe Application Pattern:**

```py
try:
  with conn: # BEGIN -> COMMIT on clean exit
    debit(); credit()
except Exception:
  raise # Context manager runs ROLLBACK!
```

### 9. Common Transaction Mistakes

- ❌ Holding transactions open while waiting on user prompts or external Stripe/email HTTP calls (holds row locks & crashes concurrency!).
- ❌ Assuming MySQL `MyISAM` engine supports transactions (only **InnoDB** does!).

### 10. Key Points

- ✅ Use transactions for multi-step writes that must stay atomic.
- ✅ Keep transactions short, fast & free of network calls.
- ✅ Use `SAVEPOINT` for graceful sub-step retries.
- ✅ Remember **ACID** — Atomicity, Consistency, Isolation, Durability.

---

## Page 36 — Isolation & Locks

*Read Anomalies, 4 ANSI Isolation Levels, MVCC, FOR UPDATE & Deadlocks*

> [!TIP]
> Prevent concurrent inventory overselling cleanly using `SELECT ... FOR UPDATE` inside a transaction!

### 1. Three Concurrency Read Anomalies

| Anomaly | What Goes Wrong Between TX 1 & TX 2 |
|---|---|
| Dirty Read | TX1 reads uncommitted changes from TX2 that later ROLLBACK! |
| Non-Repeatable Read | TX1 reads same row twice & sees TX2's committed UPDATE change! |
| Phantom Read | TX1 runs range query twice & sees brand-new rows INSERTED by TX2! |

### 2. Setting Isolation Level

**Syntax:**

```sql
SET TRANSACTION ISOLATION LEVEL
  REPEATABLE READ;
```

- **Postgres default:** `READ COMMITTED`
- **MySQL InnoDB default:** `REPEATABLE READ`

### 3. ANSI Isolation Levels Matrix

| Isolation Level | Dirty Read | Non-Repeatable | Phantom Read | Speed |
|---|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible | Fastest (Unsafe!) |
| READ COMMITTED | Prevented | Possible | Possible | Fast (PG default) |
| REPEATABLE READ | Prevented | Prevented | Possible (MVCC prevents in PG!) | Balanced (MySQL default) |
| SERIALIZABLE | Prevented | Prevented | Prevented | Slowest (Retries needed) |

### 4. MVCC (Readers Don't Block Writers!)

- **Multi-Version Concurrency Control** (Postgres, MySQL InnoDB, Oracle) gives each transaction a consistent **Snapshot**, so `SELECT`s rarely wait on `UPDATE` locks!

### 5. Lost Update Bug & SELECT FOR UPDATE

- Under `READ COMMITTED`, two checkouts reading `stock = 1` simultaneously can BOTH decrement it!
- **Pessimistic Lock:** Lock the row cleanly until commit using `FOR UPDATE` (or update atomically `WHERE stock >= 1`!).

**Race-Safe Inventory Lock:**

```sql
BEGIN;
SELECT stock FROM products WHERE id = 7 FOR UPDATE;
-- Other TXs wait cleanly until we COMMIT:
UPDATE products SET stock = stock - 1 WHERE id = 7 AND stock >= 1;
COMMIT;
```

### 6. Optimistic Locking (No DB Lock Held!)

- Add an integer `version` column & check it in `WHERE` — 0 affected rows = retry cleanly!

**CAS Update:**

```sql
UPDATE docs SET body = ?, version = version + 1
WHERE id = ? AND version = ?;
```

### 7. Deadlocks & Consistent Lock Ordering

```mermaid
flowchart LR
    N0["TX1 holds A — wants B"] --> N1["Deadlock!"]
    N1 --> N2["TX2 holds B — wants A"]
```

- DB kills 1 victim TX. Prevent by locking rows in **consistent ID order** (`ORDER BY id`)!

### 8. Common Concurrency Mistakes

- ❌ Read-modify-write balance checks in Python/PHP without `FOR UPDATE`, atomic SQL `bal - amt`, or `REPEATABLE READ`!
- ❌ App code NOT retrying transient `Deadlock` / `Serialization` exceptions.

### 9. Key Points

- ✅ Know Dirty vs Non-Repeatable vs Phantom anomalies.
- ✅ Postgres defaults `READ COMMITTED`; MySQL defaults `REPEATABLE READ`.
- ✅ Use `FOR UPDATE` (pessimistic) or `version` (optimistic) against lost updates.
- ✅ Always acquire multi-row locks in deterministic PK order.

---

## Page 37 — Indexes & B-Trees

*Full Scan vs Index Seek, Composite Leftmost Prefix Rule & Covering Indexes*

> [!TIP]
> Composite index (a, b) speeds up `WHERE a = 1` AND `WHERE a = 1 AND b = 2`, NOT `WHERE b = 2` alone!

### 1. What is a SQL Index?

- Like a textbook index — sorted lookup structure (`B-Tree`) mapping column values to row pointers!
- Turns `O(N)` 10M-row table scan into `O(log N)` ~3–4 tree hops (<1ms!).

```mermaid
flowchart TD
    P["Root [50 | 100]"] --> C0["[1..49]"]
    P --> C1["[50..99]"]
    P --> C2["[100+]"]
```

### 2. Creating & Dropping Indexes

**Single, Unique & Partial Index:**

```sql
CREATE INDEX idx_orders_cust ON orders(cust_id);
CREATE UNIQUE INDEX idx_cust_email ON customers(email);
-- Partial Index (PG / SQLite — tiny & fast!):
CREATE INDEX idx_open_orders ON orders(order_date)
  WHERE status = 'pending';
```

### 3. Trade-Offs: Reads vs Writes!

- ✅ Dramatically speeds up `WHERE`, `JOIN`, `ORDER BY` & `MIN/MAX`.

- ❌ Every `INSERT`/`UPDATE`/`DELETE` must update EVERY index on that table + consumes disk/RAM!
- ❌ Never index every column blindly!

### 4. Composite Index & Leftmost Prefix Rule!

- An index on `(city, tier, id)` sorts FIRST by `city`, then `tier`, then `id` (**telephone-book rule**!):

| WHERE Query Condition | Uses Index (city, tier, id)? | Why |
|---|---|---|
| WHERE city = 'Delhi' | Yes (Full range seek) | Matches leftmost prefix |
| WHERE city = 'Delhi' AND tier = 'Gold' | Yes (Even faster!) | Matches 2 leftmost cols |
| WHERE tier = 'Gold' | No (Full Table Scan!) | Skipped leftmost col city! |
| WHERE city > 'A' AND tier = 'Gold' | Partially (city only!) | Range stop after > stops tier! |

### 5. Cardinality & Selectivity Rule

- **High Selectivity** (`email`, `order_id`): Best index candidates!
- **Low Selectivity** (`gender`, `is_active` 50/50 split): Single index rarely helps — put high-cardinality col or partial index instead!

### 6. Covering Index (Index-Only Scan)

- When ALL selected columns live inside the index, the DB never even reads the main table heap!

**INCLUDE Extra Payload Cols (PG/MSSQL):**

```sql
CREATE INDEX idx_ord_cov
ON orders (cust_id) INCLUDE (total, status);
```

### 7. Clustered vs Non-Clustered Index

| Type | How Rows Are Stored |
|---|---|
| Clustered (MySQL PK / MSSQL) | Table rows physically sorted inside leaf nodes (max 1 per table!) |
| Secondary / Heap Index | Separate B-Tree storing key -> row pointer / PK lookup |

### 8. Specialized Index Types

| Index Type | Engine / Best Use |
|---|---|
| B-Tree (Default) | =, <, >, BETWEEN, prefix LIKE 'a%' |
| GIN (PostgreSQL) | JSONB, Arrays, Full-Text Search |
| Hash Index | Pure equality = lookups only |
| Expression Index | CREATE INDEX ON users (LOWER(email)) |

### 9. Zero-Downtime Index Creation

- In PostgreSQL, run `CREATE INDEX CONCURRENTLY ...` so production writes aren't locked!

### 10. Common Index Mistakes

- ❌ Putting range columns (`created_at > ...`) BEFORE equality columns (`tenant_id = ...`) in composite indexes (**Equality FIRST, Range SECOND**!).
- ❌ Creating redundant single index `(a)` when composite `(a, b)` already exists!

### 11. Key Points

- ✅ Design composite indexes in order: **Equality → Sort → Range**.
- ✅ Verify leftmost prefix matching on every `WHERE` clause.
- ✅ Always index Foreign Keys and high-traffic filter columns.
- ✅ Drop unused/duplicate indexes to keep writes fast.

---

## Page 38 — EXPLAIN & Tuning

*Reading Execution Plans, Making Predicates SARGable & Top Bottleneck Fixes*

> [!TIP]
> Always check `EXPLAIN ANALYZE` (Postgres / MySQL 8) to measure actual runtime & row counts before guessing!

### 1. Inspecting Plans: EXPLAIN / ANALYZE

| Engine | Command |
|---|---|
| PostgreSQL | EXPLAIN (ANALYZE, BUFFERS) SELECT ... |
| MySQL 8+ | EXPLAIN ANALYZE SELECT ... |
| SQLite | EXPLAIN QUERY PLAN SELECT ... |

```sql
EXPLAIN QUERY PLAN SELECT * FROM customers WHERE id = 1;
```

**Output:**

```text
2 | 0 | 33 | SEARCH customers USING INTEGER PRIMARY KEY (rowid=?)
```

### 2. Warning Signs Inside EXPLAIN

| Plan Node / Term | Meaning | Action Needed |
|---|---|---|
| Seq Scan / ALL / SCAN | Reads EVERY row on disk | Add index on filter/join col! |
| Index Scan / ref / SEARCH | Jumps straight via B-Tree | Fast & healthy! |
| Index Only Scan / Using index | Answers purely from index! | Ideal fastest path! |
| Filesort / External Sort | Heavy sort spilling to disk | Add composite index matching ORDER BY |
| Est Rows vs Actual Off by 100x | Stale optimizer statistics | Run ANALYZE table_name; |

### 3. Make Queries SARGable (Rule #1!)

- **SARGable** = *Search ARGument ABLE* — keep indexed columns untouched on one side!

| Non-SARGable (Breaks Index!) | SARGable Fast Rewrite |
|---|---|
| WHERE YEAR(order_date) = 2026 | WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01' |
| WHERE LOWER(email) = 'a@b.com' | Store lowercase or index LOWER(email) |
| WHERE salary * 1.1 > 100 | WHERE salary > 100 / 1.1 |
| WHERE name LIKE '%ada%' | LIKE 'ada%' OR Full-Text / GIN Trigram |
| WHERE phone = 9876543210 (int vs varchar) | WHERE phone = '9876543210' (Match type!) |

### 4. OR Across Two Columns Kill Indexes!

- `WHERE a = 1 OR b = 2` often triggers a full scan! Rewrite with `UNION ALL` (or `UNION` if overlap) so EACH leg uses its own index cleanly!

### 5. Fix N+1 Queries in Applications

- ❌ Looping 200 users in Python/PHP and executing `SELECT * FROM orders WHERE cust_id = ?` 200 times!

- ✅ Batch into ONE `JOIN` or `WHERE cust_id IN (...)`!

### 6. Avoid Unnecessary DISTINCT / ORDER

- `SELECT DISTINCT` after a bad sloppy `JOIN` masks fan-out bugs and forces an expensive sort/hash! Fix the join or use `EXISTS`!

### 7. Fast Pagination & Pre-Aggregation

- ✅ Replace deep `OFFSET` with **Keyset (`id > last`)**.
- ✅ Filter (`WHERE`) BEFORE joining giant logs if possible.
- ✅ Aggregate child rows before joining to avoid multiplying millions of rows.

### 8. Approximate Count for UI Badges

- `SELECT COUNT(*)` on a 100M-row Postgres MVCC table scans pages! Use `reltuples` stats (`pg_class`) or summary counters when exact precision isn't needed.

### 9. Common Optimization Myths

- ❌ Testing performance on 10 local rows (Seq Scan looks faster on 10 rows — test realistic 1M-row volumes!).
- ❌ Adding 15 indexes blindly slows writes & hurts optimizer choices.

### 10. Key Points

- ✅ Run `EXPLAIN ANALYZE` on every slow endpoint.
- ✅ Keep indexed columns bare (SARGable) with matching literal types.
- ✅ Eliminate N+1 loops, `SELECT *`, and deep `OFFSET`.
- ✅ Refresh DB stats periodically (`ANALYZE`).

---

## Page 39 — Procedures & Triggers

*Stored Procedures vs Functions (UDF), Parameters & Trigger Audit Logs*

> [!TIP]
> Keep heavy business logic in version-controlled app code when possible; reserve triggers strictly for audit logs & invariants!

### 1. Stored Procedure vs User Function

| Aspect | Stored Procedure | Stored Function (UDF) |
|---|---|---|
| Invoked By | CALL proc_name(...); | Directly inside SELECT fn(col)! |
| Return Value | 0+ via OUT params / result sets | Must return single value (or table) |
| Transactions (COMMIT) | Yes (in PG 11+ / MySQL) | No (cannot COMMIT inside SELECT!) |
| DML Allowed? | Yes (INSERT/UPDATE/DELETE) | Usually read-only preferred |

### 2. Calling a Procedure Example

**PostgreSQL Procedure:**

```sql
CREATE PROCEDURE archive_paid()
LANGUAGE SQL AS $$
  UPDATE orders SET status = 'archived'
  WHERE status = 'paid';
$$;
CALL archive_paid();
```

### 3. Database Triggers (Event Hooks)

- Code executing **automatically** when `INSERT`, `UPDATE`, or `DELETE` fires!
- **`BEFORE`:** Validate/normalize `NEW` values (`updated_at`, uppercase code).
- **`AFTER`:** Record audit log entry cleanly.

```mermaid
flowchart LR
    N0["DML Event — UPDATE row"] --> N1["BEFORE — Modify NEW"]
    N1 --> N2["Row Saved — to Table"]
    N2 --> N3["AFTER — Write Audit"]
```

### 4. Runnable Audit Trigger Example (SQLite)

```sql
CREATE TEMP TABLE audit (msg TEXT);
CREATE TEMP TABLE t_item (id INT, price INT);
CREATE TEMP TRIGGER tr_price AFTER UPDATE OF price ON t_item
BEGIN
  INSERT INTO audit VALUES ('Changed ' || OLD.price || '->' || NEW.price);
END;
INSERT INTO t_item VALUES (1, 100);
UPDATE t_item SET price = 150 WHERE id = 1;
SELECT msg FROM audit;
```

**Output:**

```text
Changed 100->150
```

### 5. OLD vs NEW Trigger Pseudo-Rows

| Trigger Event | OLD Row Available? | NEW Row Available? |
|---|---|---|
| INSERT | No | Yes (new values) |
| UPDATE | Yes (before edit) | Yes (after edit) |
| DELETE | Yes (deleted row) | No |

### 6. Parameter Modes in Procedures

- **`IN` (default):** Read-only input passed in.
- **`OUT`:** Output parameter returned to caller.
- **`INOUT`:** Passed in, modified, returned back.

### 7. Pros & Cons of DB Stored Logic

- ✅ Reduces network round-trips for bulk batch ETL jobs.

- ❌ Harder to unit-test, debug & scale horizontally vs app code.
- ❌ Hidden triggers (`AFTER INSERT` firing 3 cascading updates) surprise teammates!

### 8. Auto-Update Timestamp Trigger

**Keep updated_at Always Fresh:**

```sql
BEFORE UPDATE ON orders FOR EACH ROW
SET NEW.updated_at = CURRENT_TIMESTAMP;
```

### 9. Trigger Gotchas

- ❌ Infinite trigger recursion (Table A updates B -> B trigger updates A!).
- ❌ Calling slow external network webhooks inside synchronous DB triggers locks transactions!

### 10. Key Points

- ✅ Procedures (`CALL`) suit multi-step DB workflows; UDFs work in `SELECT`.
- ✅ `BEFORE` triggers can tweak `NEW.col`; `AFTER` triggers write audit logs.
- ✅ Always track DDL/triggers in versioned migrations (Flyway/Liquibase/Alembic).

---

## Page 40 — Analytics, Pivot & JSON

*Row-to-Column Pivots, Bucket Histograms, JSON Columns & Finding Duplicates*

> [!TIP]
> Conditional aggregation (SUM(CASE WHEN ... END)) works across EVERY SQL database cleanly to pivot rows into columns!

### 1. Pivoting Rows Into Columns (Portable!)

- Turn status/month values cleanly into summary matrix columns without dialect-specific `PIVOT` syntax:

```sql
SELECT c.city,
  SUM(CASE WHEN o.status = 'paid'    THEN o.total ELSE 0 END) AS paid_rev,
  SUM(CASE WHEN o.status = 'pending' THEN o.total ELSE 0 END) AS pend_rev
FROM customers c JOIN orders o ON c.id = o.cust_id
GROUP BY c.city ORDER BY c.city;
```

**Output:**

```text
Delhi | 800.0 | 0
Pune | 0 | 90.0
```

### 2. Creating Histogram Buckets

```sql
SELECT
  CASE WHEN total < 200 THEN '<200' ELSE '>=200' END AS tier,
  COUNT(*) AS orders
FROM orders GROUP BY 1 ORDER BY 1;
```

**Output:**

```text
<200 | 2
>=200 | 2
```

### 3. Querying Semi-Structured JSON Columns

| Engine | Extract Nested Text Value | JSON Path Example |
|---|---|---|
| PostgreSQL (JSONB) | data -> 'user' ->> 'city' | ->> unquotes to TEXT! |
| MySQL 8+ | JSON_UNQUOTE(JSON_EXTRACT(...)) / ->> | data ->> '$.user.city' |
| SQLite 3.38+ | json_extract(data, '$.a') / ->> | data ->> '$.city' |

```sql
WITH d AS (SELECT '{"user":{"city":"Delhi","vip":true}}' AS j)
SELECT j ->> '$.user.city', JSON_EXTRACT(j, '$.user.vip') FROM d;
```

**Output:**

```text
Delhi | 1
```

### 4. Generating Reports With Rollups

**Cohort Percent Split:**

```sql
SELECT status,
  COUNT(*) AS n,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS share
FROM orders GROUP BY status;
```

### 5. Deleting Duplicate Rows Safely

- Keep the earliest (lowest `id`) row per duplicate email cleanly via `ROW_NUMBER()` or correlated `MIN(id)`:

```sql
CREATE TEMP TABLE dup (id INT, email TEXT);
INSERT INTO dup VALUES (1,'a@x'),(2,'a@x'),(3,'b@x');
DELETE FROM dup WHERE id NOT IN (
  SELECT MIN(id) FROM dup GROUP BY email
);
SELECT id, email FROM dup ORDER BY id;
```

**Output:**

```text
1 | a@x
3 | b@x
```

### 6. Unpivoting (Columns -> Rows)

**Portable UNION ALL Unpivot:**

```sql
SELECT id, 'Q1' AS q, q1 AS amt FROM sales
UNION ALL
SELECT id, 'Q2', q2 FROM sales;
```

### 7. Indexing JSON Fields (PG vs MySQL)

- **Postgres:** Index entire `JSONB` via `CREATE INDEX ON tbl USING GIN (payload);`!
- **MySQL:** Add virtual generated column + normal B-Tree index!

### 8. Analytics Pitfalls

- ❌ Dividing two integer aggregates (`COUNT(ok) / COUNT(*)`) returning `0` instead of `0.45` — multiply by `100.0` or `1.0` FIRST!
- ❌ Storing relational foreign keys inside `JSON` arrays instead of a real junction table!

### 9. Key Points

- ✅ Use `SUM(CASE WHEN ...)` for portable pivot tables.
- ✅ `->>` extracts JSON fields cleanly as plain text.
- ✅ `MIN(id)` or `ROW_NUMBER() = 1` safely removes duplicate rows.
- ✅ Force decimal math with `1.0 *` or `100.0 *` in ratios.

---

## Page 41 — Security, DCL & SQLi

*GRANT / REVOKE Least Privilege, Roles, SQL Injection & Parameterized Queries*

> [!TIP]
> Your web app should NEVER connect as `root` / `postgres` superuser — give it a least-privilege role on ONE database!

### 1. DCL: GRANT & REVOKE Privileges

- **Principle of Least Privilege:** Grant only the minimum permissions a service/user strictly needs!

**Create Read-Only Analytics Role:**

```sql
CREATE ROLE analyst_role;
GRANT SELECT ON shop.orders, shop.customers TO analyst_role;
GRANT analyst_role TO 'bi_user'@'localhost';
-- Remove permission later:
REVOKE INSERT, DELETE ON shop.orders FROM analyst_role;
```

### 2. Common Privilege Levels

| Privilege | Permits |
|---|---|
| SELECT | Read rows |
| INSERT / UPDATE | Add / edit rows |
| DELETE | Remove rows |
| CREATE / ALTER | DDL schema changes |
| ALL PRIVILEGES | Full admin (avoid for apps!) |

### 3. How SQL Injection (SQLi) Works!

- ❌ Building SQL by joining user strings lets attackers alter SQL syntax itself!

**Vulnerable App String Concat:**

```sql
-- User inputs: ' OR '1'='1' --
SELECT * FROM users
WHERE email = '' OR '1'='1' --' AND pass = '...';
-- Returns FIRST user (admin) bypassing login!
```

### 4. THE ONLY CURE: Parameterized Queries

- Prepared statements send the **SQL structure** & **user values separately** — the database NEVER parses bound parameters as SQL keywords!

**Safe Python / PHP / SQL Prepared Usage:**

```py
# Python sqlite3/psycopg:
cur.execute('SELECT * FROM customers WHERE city = ?', (user_city,))
# PHP PDO:
$st = $pdo->prepare('SELECT * FROM customers WHERE city = :c'); $st->execute(['c' => $user_city]);
```

### 5. Dynamic Identifiers (Table / ORDER BY)

- `?` placeholders ONLY bind values — NOT table/column names or `ASC`/`DESC`!
- Fix: Check user sort inputs against an explicit **strict allowlist**!

**Strict Sort Allowlist:**

```py
allowed = {'name': 'name', 'total': 'total'}
col = allowed.get(sort_param, 'id')
```

### 6. Sensitive Data & Backups Hygiene

- ✅ Hash passwords (`bcrypt`/`Argon2`) BEFORE storing — never store plaintext!
- ✅ Require TLS/SSL for remote DB connections.
- ✅ Encrypt backups & test restore regularly (`pg_restore` / `mysqldump`).

### 7. Row-Level Security (PostgreSQL RLS)

- Multi-tenant isolation enforced right inside Postgres policies automatically:

**Tenant Policy:**

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_iso ON orders
  USING (tenant_id = current_setting('app.tid')::INT);
```

### 8. SQL Escaping Myths (Why Not Enough)

> [!NOTE]
> Manual backslash escaping (`addslashes()`) fails on unquoted numeric contexts (`WHERE id = 1 OR 1=1`) & charset tricks! **Always use Prepared Statements!**

### 9. Common Security Mistakes

- ❌ Connecting web apps using DB superuser (`root` / `sa` / `postgres`).
- ❌ Exposing raw SQL error messages (`PDOException` text) to public users.
- ❌ Exposing port `5432`/`3306` directly to public `0.0.0.0` internet!

### 10. Key Points

- ✅ Separate app runtime user (`SELECT, INSERT, UPDATE`) from migration admin role.
- ✅ Use Prepared Statements (`?` / `:param`) on 100% of user values.
- ✅ Whitelist dynamic `ORDER BY` columns strictly in app code.
- ✅ Bind DB ports to localhost/VPC firewall & encrypt backups.

---

## Page 42 — Production SQL Recipes

*Top 8 Battle-Tested Patterns: Nth Highest, Running %, Retention & Gaps/Islands*

> [!TIP]
> Nearly every tough real-world SQL problem breaks cleanly into: CTE -> Window Function -> Aggregate/Filter!

### 1. 1. Nth Highest Salary (Tie-Safe!)

- Works for ANY N (`N=2` here), handles ties cleanly via `DENSE_RANK()`!

```sql
WITH r AS (
  SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS dr
  FROM employees
)
SELECT name, salary FROM r WHERE dr = 2;
```

**Output:**

```text
Farid | 95
```

### 2. 2. Consecutive Streaks (Gaps & Islands)

- Subtract sequential `ROW_NUMBER()` from date/id — consecutive runs share identical difference key!

**Group Consecutive Days:**

```sql
WITH g AS (
  SELECT uid, login_day,
    DATE(login_day, '-' || ROW_NUMBER() OVER (PARTITION BY uid ORDER BY login_day) || ' days') AS grp
  FROM logins
)
SELECT uid, MIN(login_day), MAX(login_day), COUNT(*) AS streak
FROM g GROUP BY uid, grp;
```

### 3. 3. Pareto / Cumulative 80% Share

```sql
SELECT id, total,
  ROUND(100.0 * SUM(total) OVER (ORDER BY total DESC, id) / SUM(total) OVER (), 1) AS cum_pct
FROM orders ORDER BY total DESC, id;
```

**Output:**

```text
104 | 400.0 | 44.9
101 | 250.0 | 73.0
102 | 150.0 | 89.9
103 | 90.0 | 100.0
```

### 4. 4. Customers Buying Every Product

- Relational Division (`HAVING COUNT(DISTINCT prod_id) = total products`):

**All-Items Match:**

```sql
SELECT cust_id FROM order_items oi
JOIN orders o ON o.id = oi.order_id
GROUP BY cust_id
HAVING COUNT(DISTINCT prod_id) = (SELECT COUNT(*) FROM products);
```

### 5. 5. Year-over-Year / Order Growth %

```sql
SELECT id, total,
  ROUND(100.0 * (total - LAG(total) OVER (ORDER BY id)) / LAG(total) OVER (ORDER BY id), 1) AS chg_pct
FROM orders ORDER BY id;
```

**Output:**

```text
101 | 250.0 | None
102 | 150.0 | -40.0
103 | 90.0 | -40.0
104 | 400.0 | 344.4
```

### 6. 6. Latest Record Per Customer (3 Ways)

1. **Window CTE:** `ROW_NUMBER() OVER (PARTITION BY cust_id ORDER BY order_date DESC) = 1`
2. **Postgres Distinct On:** `SELECT DISTINCT ON (cust_id) * FROM orders ORDER BY cust_id, order_date DESC`
3. **LATERAL Join** (fastest with `(cust_id, order_date DESC)` index!).

### 7. 7. Median Calculation (Percentile)

**PostgreSQL / Standard Ordered-Set:**

```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total) AS median
FROM orders;
```

### 8. 8. Checking Overlapping Bookings/Ranges

- Two date intervals `[A1, A2)` & `[B1, B2)` overlap iff: **`A1 < B2 AND A2 > B1`**!

**Detect Schedule Conflicts:**

```sql
SELECT * FROM bookings
WHERE start_at < :req_end AND end_at > :req_start;
```

### 9. SQL Debugging Rapid Workflow

```mermaid
flowchart TB
    L0["1. Verify grain (1 row = what?)"]
    L0 --> L1["2. Test each CTE alone"]
    L1 --> L2["3. Check NULLs & fan-out"]
    L2 --> L3["4. Profile w/ EXPLAIN ANALYZE"]
```

### 10. Dialect Quick-Translate Reference

| Task | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| Top 1 Per Group | DISTINCT ON / ROW_NUMBER | ROW_NUMBER() / LATERAL | ROW_NUMBER() |
| Concat Strings | STRING_AGG(c, ',') | GROUP_CONCAT(c SEPARATOR ',') | GROUP_CONCAT(c, ',') |
| Boolean Literal | TRUE / FALSE | TRUE / FALSE (1/0) | 1 / 0 (TRUE/FALSE 3.23+) |
| Auto-Increment PK | GENERATED ALWAYS AS IDENTITY | AUTO_INCREMENT | INTEGER PRIMARY KEY |

### 11. Final SQL Mastery Checklist

- ✅ Normalize schemas to 3NF; index FKs.
- ✅ Think in **Logical Execution Order** (`FROM -> WHERE -> GROUP -> HAVING -> SELECT -> ORDER`).
- ✅ Use CTEs + Window Functions instead of tangled nested subqueries.
- ✅ Parameterize EVERY query & inspect plans via `EXPLAIN ANALYZE`!

---
