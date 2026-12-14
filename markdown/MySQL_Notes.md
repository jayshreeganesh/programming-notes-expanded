# MySQL Notes - Expanded Edition

> **MySQL 8.x Architecture, Queries, InnoDB, Indexing & Administration**  
> Source PDF: [`MySQL_Notes_Expanded.pdf`](../MySQL_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** MySQL, MySQL 8, InnoDB, JSON, FULLTEXT, EXPLAIN, Replication, Backups

## Table of Contents

- [Page 1 — MySQL Introduction & Architecture](#page-1--mysql-introduction--architecture)
- [Page 2 — MySQL Installation & Setup](#page-2--mysql-installation--setup)
- [Page 3 — MySQL CLI & Shell Commands](#page-3--mysql-cli--shell-commands)
- [Page 4 — MySQL Workbench & GUI Tools](#page-4--mysql-workbench--gui-tools)
- [Page 5 — MySQL Storage Engines](#page-5--mysql-storage-engines)
- [Page 6 — Server Config (my.cnf) & Tuning](#page-6--server-config-mycnf--tuning)
- [Page 7 — Databases & Identifiers](#page-7--databases--identifiers)
- [Page 8 — Numeric Data Types](#page-8--numeric-data-types)
- [Page 9 — Strings, ENUM & Binary](#page-9--strings-enum--binary)
- [Page 10 — utf8mb4 & Collations](#page-10--utf8mb4--collations)
- [Page 11 — Date, Time & Spatial](#page-11--date-time--spatial)
- [Page 12 — Tables, Alter & Checks](#page-12--tables-alter--checks)
- [Page 13 — INSERT & Upserts](#page-13--insert--upserts)
- [Page 14 — UPDATE & DELETE JOINs](#page-14--update--delete-joins)
- [Page 15 — SELECT, REGEX & NULL](#page-15--select-regex--null)
- [Page 16 — IF, CASE & CAST](#page-16--if-case--cast)
- [Page 17 — String Functions](#page-17--string-functions)
- [Page 18 — Date & Time Functions](#page-18--date--time-functions)
- [Page 19 — Math, UUID & System](#page-19--math-uuid--system)
- [Page 20 — Joins & Set Ops](#page-20--joins--set-ops)
- [Page 21 — GROUP BY & ROLLUP](#page-21--group-by--rollup)
- [Page 22 — Subqueries & LATERAL](#page-22--subqueries--lateral)
- [Page 23 — CTEs & Recursive WITH](#page-23--ctes--recursive-with)
- [Page 24 — Window Functions (8+)](#page-24--window-functions-8)
- [Page 25 — FULLTEXT Search](#page-25--fulltext-search)
- [Page 26 — JSON & Multi-Value Index](#page-26--json--multi-value-index)
- [Page 27 — JSON_TABLE & Aggregates](#page-27--jsontable--aggregates)
- [Page 28 — MySQL Views](#page-28--mysql-views)
- [Page 29 — Procedures & Routines](#page-29--procedures--routines)
- [Page 30 — Triggers & Events](#page-30--triggers--events)
- [Page 31 — InnoDB & Clustered PK](#page-31--innodb--clustered-pk)
- [Page 32 — MySQL 8 Indexes](#page-32--mysql-8-indexes)
- [Page 33 — EXPLAIN & ANALYZE](#page-33--explain--analyze)
- [Page 34 — Slow Log & Tuning](#page-34--slow-log--tuning)
- [Page 35 — InnoDB Locks & ACID](#page-35--innodb-locks--acid)
- [Page 36 — Table Partitioning](#page-36--table-partitioning)
- [Page 37 — Users & Privileges](#page-37--users--privileges)
- [Page 38 — Security & Hardening](#page-38--security--hardening)
- [Page 39 — Backup & Recovery](#page-39--backup--recovery)
- [Page 40 — Replication & Scaling](#page-40--replication--scaling)
- [Page 41 — App Drivers & Pooling](#page-41--app-drivers--pooling)
- [Page 42 — Errors & Mastery](#page-42--errors--mastery)

---

## Page 1 — MySQL Introduction & Architecture

*Relational Database Engine (MySQL 8.0 / 8.4 LTS) — Overview & Internals*

### 1. What is MySQL?

- The world's most popular open-source Relational Database Management System (RDBMS) developed originally in 1995 (now backed by Oracle).
- Core engine of the **LAMP/LEMP** web stack (WordPress, Laravel, YouTube, Uber & Shopify scale!).
- Modern **MySQL 8.0 / 8.4 LTS** adds CTEs, Window Functions, native JSON, Roles, Descending Indexes & Instant `ALTER`!

### 2. MySQL vs MariaDB & PostgreSQL

| Feature | MySQL 8.x | PostgreSQL | MariaDB |
|---|---|---|---|
| Default Storage Engine | InnoDB (ACID) | Unified MVCC | InnoDB / ColumnStore |
| JSON Indexing | Generated Col / MV Index | GIN JSONB (ultra-rich) | TEXT-based JSON |
| PK Layout | Clustered on PK | Heap + B-Tree | Clustered on PK |
| Replication | Binlog / GTID | WAL Streaming | GTID / Galera |

### 3. MySQL Server 3-Layer Architecture

```mermaid
flowchart LR
    N0["Client App — PHP / Py / CLI"] --> N1["1. Connection — Auth & Thread Pool"]
    N1 --> N2["2. SQL Layer — Parser + Optimizer"]
    N2 --> N3["3. Storage API — InnoDB / MyISAM"]
    N3 --> N4["Disk & RAM — Buffer Pool + IBD"]
```

> [!NOTE]
> **Key Change in MySQL 8.0:** The old global Query Cache was **REMOVED** because lock contention hurt multi-core performance!

### 4. Core Strengths & Use Cases

- **Web Apps:** Laravel / WP
- **E-Commerce:** ACID Orders
- **Read-Heavy:** Replicas
- **JSON & REST APIs**
- **FULLTEXT Search**
- **Analytics:** CTEs / Win
- **SaaS Multi-Tenant**
- **High Avail.:** InnoDB Clus.

### 5. Check Running Server Info

```sql
SELECT VERSION(), DATABASE(), CURRENT_USER();
```

**Output:**

```text
8.4.3 | shop_db | root@localhost
```

- ✅ Default port: 3306 (X Protocol for doc store: `33060`).
- ✅ Follow **8.4 LTS** (or 8.0) for production stability.

### 6. MySQL Daemon (mysqld) vs Client (mysql)

- ✅ **`mysqld`:** Background server daemon listening on port `3306` / Unix socket.
- ✅ **`mysql`:** Command-line interactive shell sending SQL queries.
- ✅ **`mysqldump`:** CLI utility exporting logical `.sql` backups.

### 7. Key Takeaways

- ✅ **Pluggable storage engines** separate query SQL parsing from disk layout.
- ✅ **InnoDB** gives full ACID transactions, row-level locks & crash recovery.
- ✅ MySQL 8.x supports CTEs, Window Functions, Roles & JSON cleanly.

---

## Page 2 — MySQL Installation & Setup

*Installing MySQL Server 8.x on Windows, macOS (Homebrew), Linux & Securing Root*

### 1. Windows Installation Options

1. Download **MySQL Installer / ZIP** from `dev.mysql.com/downloads` (Server + Workbench + Shell).
2. Choose **Full** or **Custom** (MySQL Server 8.x + MySQL Workbench).
3. Configure port `3306`, choose **Strong Password Encryption** (`caching_sha2_password`), set root password.
4. Or for local PHP stacks: install **Laragon** or **XAMPP** (MariaDB) with 1 click!

### 2. macOS Installation (Homebrew)

**Terminal — macOS Terminal:**

```bash
$ brew install mysql
$ brew services start mysql
$ mysql_secure_installation
$ mysql -u root -p
```

- Starts `mysqld` cleanly as a background `launchd` service.

### 3. Linux (Ubuntu / Debian) Setup

**Terminal — Ubuntu / Debian APT:**

```bash
$ sudo apt update
$ sudo apt install mysql-server -y
$ sudo systemctl status mysql
$ sudo mysql_secure_installation
```

- On fresh Ubuntu, system `root` authenticates via Unix `auth_socket` (`sudo mysql`) — create an explicit admin/app user with password!

### 4. What mysql_secure_installation Configures

- ✅ Sets strong root password & `VALIDATE PASSWORD` policy.
- ✅ Removes anonymous empty users (`''@'localhost'`).
- ✅ Disables remote root login (`root` restricted to `localhost`!).
- ✅ Deletes insecure default `test` database.

### 5. Docker Quick-Start (Clean Isolated MySQL 8.4)

**Terminal — One-Command Container:**

```bash
$ docker run -d --name mysql8 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -v mysql_data:/var/lib/mysql mysql:8.4
$ docker exec -it mysql8 mysql -u root -psecret
```

> [!NOTE]
> Always mount a named volume (`-v mysql_data:/var/lib/mysql`) so database files survive container restarts!

### 6. Controlling the MySQL Service

| OS | Start / Restart / Stop |
|---|---|
| Windows (Admin CMD) | net start MySQL84 / net stop MySQL84 |
| macOS | brew services restart mysql |
| Ubuntu / Linux | sudo systemctl restart mysql |

### 7. Common Install Fixes

- ❌ `Can't connect to local MySQL server`: `mysqld` service isn't running or port `3306` is blocked.
- ❌ Using `localhost` in CLI tries Unix socket; use `-h 127.0.0.1` to test TCP explicitly!

---

## Page 3 — MySQL CLI & Shell Commands

*Connecting, Navigating Databases, Vertical \G Formatting & Importing Scripts*

### 1. Connecting via mysql CLI

**Terminal — Common Connection Flags:**

```bash
$ mysql -u root -p                     # Prompt for password
$ mysql -h 127.0.0.1 -P 3306 -u app shop_db -p
$ mysql -e "SELECT COUNT(*) FROM users;" shop_db -p
```

> [!NOTE]
> Never type `-pMyPass` on bash command line (`ps` history leaks it)! Put `-p` alone or store safely in `~/.my.cnf` (`chmod 600`)!

### 2. Essential Navigation & Inspection SQL

| Command | What It Shows |
|---|---|
| SHOW DATABASES; | All accessible databases |
| USE shop_db; | Switch active default database |
| SHOW TABLES; | All tables & views in current DB |
| DESCRIBE users; (DESC users;) | Column names, types, Null, Key, Extra |
| SHOW CREATE TABLE users\G | Exact DDL, Engine, Charset & FKs! |

### 3. Vertical Output (\G) & Pager Control

**Terminal — Readable Wide Rows with \G:**

```bash
mysql> SELECT * FROM users WHERE id = 1\G
*************************** 1. row ***************************
   id: 1
 name: Ada
email: ada@example.com
```

- Replace `;` with `\G` to rotate wide rows vertically! Type `pager less -S` on Linux for clean horizontal scrolling.

### 4. Running External .sql Files

**Terminal — Two Ways to Import SQL Scripts:**

```bash
# Inside mysql shell:
mysql> SOURCE /path/to/schema.sql;

# From OS terminal redirect:
$ mysql -u root -p shop_db < dump.sql
```

### 5. CLI Shortcut Commands (No Semicolon Needed)

| Shortcut | Action |
|---|---|
| \c | Clear/abort current half-typed statement cleanly! |
| \s (status) | Server version, uptime, thread & active charset |
| tee out.log / notee | Log every query + result cleanly to a file |
| \q / exit | Disconnect and exit CLI cleanly |

### 6. Monitoring Active Connections & Queries

**Inspect Stuck / Slow Queries:**

```sql
SHOW PROCESSLIST; -- Or detailed performance_schema
KILL 42;          -- Terminate hung connection ID 42
```

- ✅ Stuck `Waiting for table metadata lock`? Find the blocking idle TX in `SHOW PROCESSLIST`!

### 7. Newer Interactive MySQL Shell (mysqlsh)

- `mysqlsh` adds SQL + Python + JS modes, syntax autocomplete, JSON tools & multi-thread **parallel `util.dumpInstance()`**!

### 8. Key Points

- ✅ Use `\G` instead of `;` for wide diagnostics like `SHOW ENGINE INNODB STATUS\G`.
- ✅ Abort multi-line prompt typos cleanly via `\c`.
- ✅ Always inspect existing schema details via `SHOW CREATE TABLE tbl\G`.

---

## Page 4 — MySQL Workbench & GUI Tools

*Visual Querying, EER Schema Diagrams, Data Export & GUI Alternatives*

### 1. MySQL Workbench Overview

- Official cross-platform visual IDE from MySQL team (Windows, macOS, Linux).
- Combines **SQL Editor**, **EER Visual Data Modeling**, and **Server Admin** dashboards!

- **SQL Editor:** Ctrl+Enter
- **Visual Explain:** Cost Trees
- **EER Modeler:** ERD -> SQL
- **Server Status:** Client Graphs

### 2. Essential Workbench Shortcuts

| Shortcut | Action |
|---|---|
| Ctrl + Enter | Execute current statement (under cursor) |
| Ctrl + Shift + Enter | Execute entire SQL script / selection |
| Ctrl + B | Beautify / Format selected SQL neatly |
| Ctrl + / | Toggle line comment (-- ) |
| Right-click Table | Inspect Columns, DDL, or Edit Rows inline |

### 3. Visual EER Diagram → Forward Engineer

1. **Reverse Engineer (`Ctrl+R`):** Import an existing database directly into a visual PK/FK ER diagram!
2. **Design Visually:** Add tables, drag `1:N` / `M:N` FK connectors cleanly.
3. **Forward Engineer (`Ctrl+G`):** Generate clean `CREATE TABLE` script & deploy directly to server!

### 4. Data Export & Import Wizard

- **Server → Data Export:** Export selected schemas/tables into self-contained `.sql` file (`Include Create Schema` checkbox!).
- **Table Data Import/Export:** Import/export `.csv` & `.json` directly per table cleanly.
- **Visual Execution Plan:** Click lightning-magnifying icon to see green/orange/red `EXPLAIN` cost blocks!

### 5. Safe Updates Protection in Workbench!

> [!NOTE]
> Workbench enables **Safe Updates (`Error 1175`)** by default — blocking `UPDATE`/`DELETE` unless `WHERE` uses a `KEY` column or `LIMIT`! Great safety net while learning.

### 6. Popular Modern MySQL GUI Alternatives

| Tool | Strength |
|---|---|
| phpMyAdmin | Browser-based web GUI shipped in XAMPP/cPanel |
| DBeaver (Free) | Supports MySQL + Postgres + SQLite + Mongo in 1 app |
| DataGrip (JetBrains) | Smartest refactoring, SQL completion & inspections |
| TablePlus / HeidiSQL | Ultra-fast native desktop editors |

### 7. Workbench Troubleshooting

- ❌ Unchecking **Safe Updates** carefully: `Preferences -> SQL Editor -> Safe Updates` (requires Reconnect!).
- ❌ Note: Workbench does not support all newer MySQL 8.4 features smoothly on ARM Macs — `DBeaver`/`TablePlus` work great there.

### 8. Key Points

- ✅ Keep **Safe Updates** ON during dev to block accidental full-table wipes.
- ✅ Use `Visual Explain` in Workbench to spot orange/red Full Table Scans instantly.
- ✅ Prefer CLI `mysqldump` for giant 5GB+ backups over GUI wizards.

---

## Page 5 — MySQL Storage Engines

*Pluggable Engine Architecture — Deep Dive: InnoDB vs MyISAM vs Memory*

### 1. What is a Storage Engine?

- Low-level subsystem deciding HOW table rows, indexes, locks & transactions live on disk/memory.
- Each table in the same database can technically use its own engine (`ENGINE=InnoDB`), checked via `SHOW ENGINES;`.

**Specify or Convert Engine:**

```sql
CREATE TABLE logs (id INT) ENGINE=InnoDB;
ALTER TABLE old_tbl ENGINE=InnoDB;
```

### 2. Why InnoDB is the Default Engine (5.5+ & 8.x)

- ✅ **Full ACID Transactions** (`COMMIT`, `ROLLBACK`, Savepoints).
- ✅ **Row-Level Locking + MVCC** (readers don't block writers!).
- ✅ **Foreign Key Constraints** enforced natively (`CASCADE`/`RESTRICT`).
- ✅ **Crash Recovery** via Redo/Undo logs + Doublewrite Buffer.
- ✅ **Clustered Primary Key Index** storing rows directly on PK leaves!

### 3. InnoDB vs MyISAM vs Memory Comparison

| Feature | InnoDB (Default) | MyISAM (Legacy) | MEMORY (HEAP) |
|---|---|---|---|
| Transactions (ACID) | Yes (Full) | No (Always auto-commit!) | No |
| Lock Granularity | Row-level locking | Table-level (blocks everything!) | Table-level |
| Foreign Keys | Yes | No (Ignored silently!) | No |
| Crash Recovery | Automatic WAL recovery | Corrupts easily (REPAIR TABLE) | Data WIPED on restart! |
| Index Storage | Clustered PK + Secondary | Separate .MYI index files | Hash (default) & B-Tree RAM |
| MySQL 8 System Tables | Yes (all data dict!) | Removed from system tables! | Temporary internal use |

### 4. InnoDB Files on Disk (.ibd & ibdata1)

- With `innodb_file_per_table = ON` (default), each table saves cleanly into `/var/lib/mysql/db/table.ibd` so `DROP TABLE` frees disk space back to the OS immediately!
- MySQL 8 replaced old `.frm` files with the unified InnoDB **Data Dictionary**.

### 5. Specialized Niche Engines

| Engine | Niche Role |
|---|---|
| ARCHIVE | High-compression append-only logs (no UPDATE/DELETE/indexes) |
| CSV | Plain comma-separated files editable directly in text tools |
| BLACKHOLE | Accepts & discards writes (`/dev/null` — replication relays) |

### 6. MyISAM Danger Warning!

- ❌ Legacy tutorials still show `ENGINE=MyISAM` — **NEVER use MyISAM for app data!** Even InnoDB has supported `FULLTEXT` indexes natively since MySQL 5.6!

### 7. Key Points

- ✅ Use **InnoDB** for 99.9% of workloads (`CREATE TABLE` default).
- ✅ Audit legacy DBs via `SELECT table_name, engine FROM information_schema.tables;` and convert old MyISAM tables to InnoDB!
- ✅ Never rely on `MEMORY` engine for persistent user state.

---

## Page 6 — Server Config (my.cnf) & Tuning

*my.cnf / my.ini Settings, InnoDB Buffer Pool, SQL Modes & SET PERSIST*

### 1. Locating Config Files (my.cnf / my.ini)

| OS | Typical Config Path |
|---|---|
| Ubuntu / Debian | /etc/mysql/mysql.conf.d/mysqld.cnf |
| RHEL / CentOS | /etc/my.cnf |
| macOS (Homebrew) | /opt/homebrew/etc/my.cnf |
| Windows | C:\ProgramData\MySQL\MySQL Server 8.4\my.ini |

**Terminal — Check Read Order:**

```bash
$ mysqld --verbose --help | grep -A 1 "Default options"
```

### 2. Essential my.cnf Tuning Directives

**[mysqld] Production Baseline:**

```ini
[mysqld]
port = 3306
innodb_buffer_pool_size = 4G     # ~60-75% RAM on DB host!
max_connections = 200
slow_query_log = 1
long_query_time = 0.5
character-set-server = utf8mb4
collation-server = utf8mb4_0900_ai_ci
```

### 3. Critical Memory & Engine Variables

| Variable | Meaning | Recommended Setting |
|---|---|---|
| innodb_buffer_pool_size | RAM caching hot InnoDB table & index pages | 60%–75% of dedicated DB RAM! |
| innodb_log_file_size / redo_capacity | Redo log capacity before checkpoint flush | 1G–4G (MySQL 8.0.30+ redo_log_capacity) |
| innodb_flush_log_at_trx_commit | 1=ACID fsync per commit, 2=OS flush 1/sec | 1 for strict ACID durability |
| max_connections | Max simultaneous client connections | 150–500 (use app pool, not 5000!) |
| max_allowed_packet | Max single SQL packet / BLOB import size | 64M–256M (avoids restore failures) |

### 4. Critical SQL Modes (sql_mode)

- MySQL 8 defaults strictly — NEVER weaken these:
- `STRICT_TRANS_TABLES`: Rejects invalid dates or oversized strings cleanly instead of silent truncation!
- `ONLY_FULL_GROUP_BY`: Rejects ambiguous ungrouped `SELECT` columns!
- `NO_ZERO_DATE` / `ERROR_FOR_DIVISION_BY_ZERO`: Prevents corrupt `'0000-00-00'` dates.

### 5. Dynamic Config: SET GLOBAL & SET PERSIST [8.0+]

**Inspect & Persist Across Restarts:**

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SET GLOBAL max_connections = 300;   -- Lost on restart!
SET PERSIST max_connections = 300;  -- Writes mysqld-auto.cnf!
```

- ✅ `SET PERSIST` saves tuning changes cleanly without touching `my.cnf` or restarting MySQL!

### 6. Beware Per-Connection Memory Buffers!

> [!NOTE]
> Settings like `sort_buffer_size` & `join_buffer_size` allocate **PER CONNECTION** (`200 * 4MB = 800MB`!). Keep those near default unless profiling proves need!

### 7. Key Points

- ✅ `innodb_buffer_pool_size` is the #1 performance knob in MySQL.
- ✅ Keep `STRICT_TRANS_TABLES` + `ONLY_FULL_GROUP_BY` enabled.
- ✅ Use `SET PERSIST` in MySQL 8+ so runtime changes survive restarts.

---

## Page 7 — Databases & Identifiers

*CREATE/DROP DATABASE, Backticks `` ` ```` ` ``, Linux vs Windows Case Rules & Metadata*

> [!TIP]
> Always name tables in lowercase snake_case — MySQL table names are CASE-SENSITIVE on Linux and insensitive on Windows!

### 1. Creating & Selecting Databases

**Best-Practice DB Creation:**

```sql
CREATE DATABASE IF NOT EXISTS shop_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

USE shop_db;
SHOW CREATE DATABASE shop_db\G
```

### 2. Listing, Altering & Dropping DBs

**Schema DDL Operations:**

```sql
SHOW DATABASES LIKE '%shop%';
ALTER DATABASE shop_db CHARACTER SET utf8mb4;
DROP DATABASE IF EXISTS temp_db;
```

- Note: `CREATE SCHEMA` is an exact synonym for `CREATE DATABASE` in MySQL.

### 3. Backticks (`` ` ``) vs Quotes (' and ")!

- **Backticks `` ` ``:** Wrap database/table/column identifiers (like reserved words `` `order` ``, `` `group` ``).
- **Single Quotes `' '`:** String & date literals (`'Ada'`, `'2026-12-12'`).
- **Double Quotes `" "`:** Also string literal in default MySQL (unless `ANSI_QUOTES` enabled!).

### 4. OS Case-Sensitivity Trap!

| Identifier | Windows / macOS (Default) | Linux (Default = 0!) | Safe Habit |
|---|---|---|---|
| Table & DB Names | Case-insensitive (`Users` = `users`) | CASE-SENSITIVE (`Users` != `users`!) | Always lowercase! |
| Column & Alias Names | Always case-insensitive | Always case-insensitive | Consistent snake_case |
| Trigger / Routine Names | Insensitive | Insensitive / Sensitive var | Lowercase always |

> [!NOTE]
> Writing `SELECT * FROM Users` locally on Windows works — then **crashes on Linux deploy** with `Table 'shop.Users' doesn't exist`! Controlled by `lower_case_table_names`.

### 5. Identifier Length Limits

| Object | Max Chars |
|---|---|
| DB / Table / Column | 64 chars |
| Index / Constraint | 64 chars |
| Column Alias | 256 chars |

### 6. System Schemas Inside Every MySQL 8

| System Schema | Contains |
|---|---|
| mysql | Users, grants, timezones, system tables |
| information_schema | Read-only metadata (tables, cols, sizes) |
| performance_schema | Real-time query timing & lock telemetry |
| sys | Human-friendly views over perf_schema! |

### 7. Checking Database & Table Disk Sizes

**Inspect Schema Sizes (MB) via information_schema:**

```sql
SELECT table_schema AS db,
  ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS size_mb
FROM information_schema.tables
GROUP BY table_schema ORDER BY size_mb DESC;
```

### 8. ANSI Mode Compatibility

- `SET sql_mode = 'ANSI_QUOTES';` switches `"..."` to quote identifiers like PostgreSQL, disabling `"string"`!

### 9. Common Naming Mistakes

- ❌ Naming columns `order`, `key`, `status`, `rank`, `group` without avoiding MySQL reserved keywords (`RANK`, `GROUPS`, `SYSTEM` became reserved in 8.0!).
- ❌ Putting hyphens or spaces in table names.

### 10. Key Points

- ✅ Always use lowercase `snake_case` names across all tables & DBs.
- ✅ Use single quotes `'...'` for strings, backticks `` `...` `` only when needed for identifiers.
- ✅ Create DBs with `CHARACTER SET utf8mb4` explicitly.
- ✅ Use `information_schema` & `sys` schema to inspect sizes & metadata.

---

## Page 8 — Numeric Data Types

*TINYINT..BIGINT, UNSIGNED, BOOLEAN, Exact DECIMAL vs FLOAT & Width Deprecation*

> [!TIP]
> Use BIGINT UNSIGNED for fast-growing IDs and DECIMAL(10, 2) for currency — NEVER FLOAT for money!

### 1. MySQL Integer Types & Ranges

| Type | Bytes | Signed Range | UNSIGNED Range |
|---|---|---|---|
| TINYINT | 1 | -128 to 127 | 0 to 255 |
| SMALLINT | 2 | -32,768 to 32,767 | 0 to 65,535 |
| MEDIUMINT | 3 | -8.38M to 8.38M | 0 to 16.77M |
| INT / INTEGER | 4 | -2.14B to 2.14B | 0 to 4.29B |
| BIGINT | 8 | -9.22E18 to 9.22E18 | 0 to 1.84E19 (IDs!) |

### 2. BOOLEAN / BOOL in MySQL!

- In MySQL, `BOOLEAN` is literally an alias for **`TINYINT(1)`**!
- `TRUE` = `1`, `FALSE` = `0`.

**Clean Flag Column:**

```sql
is_verified BOOLEAN NOT NULL DEFAULT FALSE
-- Stores 0 or 1 cleanly
```

### 3. UNSIGNED Attribute (Double Positive Cap!)

- `INT UNSIGNED` blocks negative values and doubles positive max from `2.1B` → `4.29B` in the same 4 bytes!
- Great for IDs, `stock_qty`, `age`, `price_cents`.

> [!NOTE]
> In strict mode, `qty - 5` on `UNSIGNED` where `qty=2` throws **`BIGINT UNSIGNED value is out of range`**! Cast or check bounds.

### 4. Exact Fixed-Point: DECIMAL(M, D)

- `M` = total digits (`1..65`), `D` = digits right of decimal (`0..30`).
- `DECIMAL(10, 2)` holds `-99,999,999.99` to `+99,999,999.99` with ZERO rounding error!

**Invoice Columns:**

```sql
subtotal DECIMAL(12, 2) NOT NULL,
tax_rate DECIMAL(5, 4)  DEFAULT 0.1800
```

### 5. Approximate Floats & BIT(M)

| Type | Bytes | Precision / Best For |
|---|---|---|
| FLOAT | 4 | ~7 decimal digits (GPS, physics) |
| DOUBLE | 8 | ~15 decimal digits (scientific) |
| BIT(n) | 1..8 | Up to 64 bit flags (b'1010') |

### 6. MySQL 8 Deprecation: INT(11) & ZEROFILL!

- `INT(11)` did **NOT** restrict max digits (an `INT(1)` still held `2,147,483,647`!) — `11` was ONLY display width for `ZEROFILL`!
- MySQL **8.0.17+ deprecated display width & `ZEROFILL`** (`SHOW CREATE TABLE` omits `(11)` cleanly except `TINYINT(1)`!). Use `LPAD()` if leading zeros are needed.

### 7. Integer Division vs Normal /

```sql
SELECT 7 / 2, 7 DIV 2, 7 MOD 2;
```

**Output:**

```text
3.5000 | 3 | 1
```

- Unlike Postgres/SQLite, `/` in MySQL returns decimal `3.5000`; use `DIV` for integer floor division!

### 8. Choosing ID Types at Scale

- ✅ Small lookup tables (`countries`, `roles`): `SMALLINT UNSIGNED` / `TINYINT UNSIGNED`.
- ✅ Users, Orders, Events, Logs: **`BIGINT UNSIGNED`** — prevents painful 2B/4B `AUTO_INCREMENT` exhaustion outages!

### 9. Common Numeric Mistakes

- ❌ Using `FLOAT` for financial amounts or tax rates.
- ❌ Creating `INT` PK without `BIGINT` on high-churn transactional tables.
- ❌ Writing `INT(4)` expecting MySQL to block `99999` (add `CHECK (code <= 9999)`!).

### 10. Key Points

- ✅ Always use `DECIMAL(M, D)` (or integer cents) for money.
- ✅ Omit display widths like `INT(11)` in modern MySQL 8+ DDL.
- ✅ Match FK signedness (`UNSIGNED` on BOTH parent PK and child FK!).
- ✅ `BOOLEAN` compiles cleanly to `TINYINT(1)`.

---

## Page 9 — Strings, ENUM & Binary

*CHAR vs VARCHAR, TEXT Tiers, Row-Size Limit, ENUM, SET & BINARY/BLOB*

> [!TIP]
> Remember: MySQL row size (excluding external TEXT/BLOB pointers) is capped at 65,535 bytes — UTF8MB4 takes up to 4 bytes per char!

### 1. CHAR vs VARCHAR

| Type | Max Length | Padding / Storage |
|---|---|---|
| CHAR(n) | 255 chars | Fixed width (right-trimmed on read) |
| VARCHAR(n) | Up to ~16,383 utf8mb4 chars | 1–2B length prefix + actual bytes |

- Use `CHAR` for fixed codes (`CHAR(2)` country, `CHAR(36)` UUID, `CHAR(64)` SHA-256 hex).
- Use `VARCHAR` for variable strings (`email`, `title`, `url`).

### 2. The 4 TEXT Tiers (Off-Page Storage)

| Type | Max Bytes | Typical Use |
|---|---|---|
| TINYTEXT | 255 B | Short notes (prefer VARCHAR!) |
| TEXT | 64 KB | Blog comments, descriptions |
| MEDIUMTEXT | 16 MB | Full Markdown articles / HTML |
| LONGTEXT | 4 GB | Giant JSON exports / logs |

> [!NOTE]
> Indexing `TEXT`/`BLOB` requires a prefix length: `INDEX (body(100))`!

### 3. InnoDB 65,535-Byte Row Limit!

- Every `VARCHAR(n)` in `utf8mb4` reserves `4 * n` bytes toward the **65,535-byte row cap** (`Row size too large` Error #1118!).
- Switch multi-KB essay columns from `VARCHAR(5000)` → `TEXT` cleanly!

### 4. ENUM Type (Predefined Closed Choices)

- Stores string label as a **tiny 1- or 2-byte integer index** (`1..65,535` items)!
- **Gotcha:** `ORDER BY enum_col` sorts by internal declaration index order, NOT alphabetically! Changing options runs an `ALTER TABLE` rebuild unless appending strictly at the END!

**Compact Status Field:**

```sql
status ENUM('pending', 'paid', 'shipped', 'cancelled') NOT NULL DEFAULT 'pending'
```

### 5. ENUM vs Lookup FK vs CHECK

- ✅ **Use `ENUM`:** Truly frozen lists (`'M','F','Other'`).
- ✅ **Use Lookup Table / `VARCHAR`+`CHECK`:** Values that users/admins add frequently!

### 6. SET Type (Multi-Value Bitmask)

- Store 0 or more of up to 64 values in 1–8 bytes (`FIND_IN_SET()` checks membership).

**Permissions Bitset:**

```sql
perms SET('read', 'write', 'delete')
-- INSERT ('read,write') -> stored compactly
```

### 7. BINARY, VARBINARY & BLOB Tiers

- Store exact raw bytes (byte-by-byte compare, zero charset/collation conversion!).
- **Killer Use:** Store UUIDv7/UUIDv4 cleanly in **`BINARY(16)`** (half the RAM & 2x faster than `CHAR(36)`!) using `UUID_TO_BIN()`!

| Type | Max Bytes |
|---|---|
| BINARY(n) / VARBINARY(n) | 255 / 65,535 bytes |
| BLOB / MEDIUMBLOB / LONGBLOB | 64KB / 16MB / 4GB |

### 8. Trailing Spaces Comparison!

- Most `PAD SPACE` collations treat `'Ada' = 'Ada '` as equal in `WHERE`, whereas `utf8mb4_0900_ai_ci` is **`NO PAD`** (`'Ada' <> 'Ada '`!) — trim inputs cleanly!

### 9. Memory Temp Table Trap (VARCHAR(255))

- Internal sorting allocates fixed memory buffers proportional to declared `VARCHAR(n)` max width — don't lazy-declare every column `VARCHAR(4000)` when `VARCHAR(60)` fits!

### 10. Common String Type Mistakes

- ❌ Inserting numeric strings `INSERT INTO t (enum_col) VALUES (2)` selects the 2nd ENUM item — super confusing bug if values are `'1','2','3'`!
- ❌ Storing 5MB images inside `MEDIUMBLOB` in DB instead of object storage (S3/disk) + URL!

### 11. Key Points

- ✅ Size `VARCHAR(n)` realistically (keeps in-memory sort buffers lean!).
- ✅ Use `TEXT` (not `VARCHAR(10000)`) for long descriptions.
- ✅ Store UUIDs & hashes as `BINARY(16)` / `BINARY(32)` at high scale.
- ✅ Remember `ENUM` sorts by declaration position (`CAST(col AS CHAR)` sorts alphabetically).

---

## Page 10 — utf8mb4 & Collations

*Fixing 3-Byte utf8 Emoji Errors, Collation Comparison Rules & Mojibake*

> [!TIP]
> ALWAYS use utf8mb4 (4-byte true UTF-8) — MySQL's legacy 'utf8' alias is actually broken 3-byte utf8mb3 and rejects emojis!

### 1. The Famous MySQL utf8 Trap!

| Charset Name | Bytes / Char | Emojis & Rare CJK? | Status in MySQL 8 |
|---|---|---|---|
| utf8mb3 (legacy utf8) | 1–3 bytes | CRASH! (Error #1366) | Deprecated! Never use! |
| utf8mb4 | 1–4 bytes | 100% Supported! | Default in MySQL 8.0+ |
| latin1 | 1 byte | Western European only | Legacy defaults (< 8.0) |

### 2. Decoding Collation Names

- Look at **`utf8mb4_0900_ai_ci`**:
- `0900`: Unicode 9.0 sorting rules.
- `_ai` / `_as`: Accent-Insensitive / Sensitive.
- `_ci` / `_cs`: Case-Insensitive / Sensitive.
- `_bin`: Exact binary byte match.

### 3. Choosing the Right Collation

| Collation | 'Cafe' = 'cafe'? | 'Cafe' = 'Café'? | Use Case |
|---|---|---|---|
| utf8mb4_0900_ai_ci | Yes (True) | Yes (True) | Modern MySQL 8 default (Search, names) |
| utf8mb4_0900_as_cs | No (Exact case) | No (Exact accent) | Case-sensitive tokens/codes |
| utf8mb4_bin | No | No | Exact byte comparison (fastest) |
| utf8mb4_unicode_ci | Yes | Yes | Pre-8.0 compatibility (MariaDB too!) |

### 4. Override Collation Per Query (COLLATE)

**Force Case-Sensitive Check:**

```sql
SELECT * FROM users
WHERE code COLLATE utf8mb4_0900_as_cs = 'AbC12';
```

> [!NOTE]
> Note: Adding `COLLATE` dynamically on a column skips its standard index unless column collation matches!

### 5. Converting Legacy Tables Cleanly

**Upgrade Old utf8/latin1 Table:**

```sql
ALTER TABLE posts
  CONVERT TO CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
```

### 6. Connection Charset Must Match! (No Mojibake)

- Ensure client driver speaks `utf8mb4` (`SET NAMES utf8mb4` or DSN `charset=utf8mb4`) so garbled text (mojibake like `Ã©`) never happens!

**Check Active Session Vars:**

```sql
SHOW VARIABLES LIKE 'character_set_%';
SHOW VARIABLES LIKE 'collation%';
```

### 7. JOIN Slowdown: Collation Mismatch!

- ❌ Joining Table A (`utf8mb4_unicode_ci`) to Table B (`utf8mb4_0900_ai_ci`) forces row-by-row conversion → **Index Ignored (`Illegal mix of collations` Error #1267)**!

### 8. Emoji & 4-Byte Test

**Verify Full Unicode Support:**

```sql
SELECT LENGTH(_utf8mb4 0xF09F9A80), CHAR_LENGTH(_utf8mb4 0xF09F9A80);
-- Result: 4 bytes | 1 char (UTF-8 Rocket!)
```

### 9. Common Charset Mistakes

- ❌ Writing `CHARACTER SET utf8` in older tutorials (gets `utf8mb3`!).
- ❌ Mixing `latin1` & `utf8mb4` or two different collations across joined FK/PK columns.

### 10. Key Points

- ✅ Standardize 100% on **`utf8mb4`** everywhere (DB, tables, connection).
- ✅ Keep ONE uniform collation across your entire schema (`utf8mb4_0900_ai_ci`).
- ✅ Remember `UNIQUE` constraints follow the column's collation (`'Ada'` blocks `'ada'` under `_ci`!).

---

## Page 11 — Date, Time & Spatial

*DATE, TIME, DATETIME vs TIMESTAMP (2038 Limit!), Fractional Seconds & POINT*

> [!TIP]
> Prefer DATETIME (or DATETIME(6)) over TIMESTAMP to avoid the Year 2038 32-bit overflow limit!

### 1. MySQL Temporal Types Summary

| Type | Bytes | Range | Timezone Behavior |
|---|---|---|---|
| DATE | 3 B | 1000-01-01 to 9999-12-31 | Calendar date only |
| TIME[(fsp)] | 3+ B | -838:59:59 to 838:59:59 | Time OR elapsed duration! |
| DATETIME[(fsp)] | 5+ B | 1000-01-01 to 9999-12-31 | No TZ conversion (literal clock) |
| TIMESTAMP[(fsp)] | 4+ B | 1970-01-01 to 2038-01-19! | Converts session TZ <-> UTC on disk! |
| YEAR | 1 B | 1901 to 2155 | 4-digit year cleanly |

### 2. DATETIME vs TIMESTAMP Decision

- ✅ Use **`DATETIME`** (with `UTC` app convention) for birthdates, schedules & any future dates past **2038**!
- ✅ Use **`TIMESTAMP`** only for 32-bit epoch behavior within 1970–2038 (Note: MySQL 8.0/8.4 `TIMESTAMP` is STILL 32-bit!).

### 3. Auto-Created & Auto-Updated Timestamps

- Auto-populate creation & update times directly in table DDL cleanly:

**Audit Columns Pattern:**

```sql
created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at DATETIME NOT NULL
  DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

### 4. Fractional Seconds Precision (fsp 0..6)

- Add `(3)` for milliseconds or `(6)` for microseconds cleanly!

**High-Precision Events:**

```sql
logged_at DATETIME(6) DEFAULT CURRENT_TIMESTAMP(6)
-- Stores: '2026-12-12 22:14:32.481920'
```

### 5. Invalid & Zero Dates in Strict Mode

- Strict mode (`NO_ZERO_DATE`) properly rejects garbage like `'2026-02-31'` or `'0000-00-00'`.
- Store optional unknown dates cleanly as **`NULL`**!

### 6. MySQL Spatial / GIS Types (Locations)

- MySQL 8 natively supports **SRID 4326** (GPS WGS84 lat/lon) + R-Tree `SPATIAL INDEX` + spherical Earth distance `ST_Distance_Sphere()`!

**Store Geo Points & Query Distance (Meters):**

```sql
CREATE TABLE stores (id INT PRIMARY KEY, loc POINT NOT NULL SRID 4326, SPATIAL INDEX(loc));
SELECT id, ST_Distance_Sphere(loc, ST_SRID(POINT(77.2, 28.6), 4326)) AS meters FROM stores;
```

### 7. Session Timezone Config

**Inspect & Set UTC:**

```sql
SELECT @@global.time_zone, @@session.time_zone;
SET time_zone = '+00:00';
```

### 8. Year 2038 Mortgage/Lease Bug!

> [!NOTE]
> Inserting `'2040-01-01'` into a `TIMESTAMP` column crashes with **`Incorrect datetime value`**! Always check `DATETIME` for future expiration/loan dates!

### 9. Common Temporal Mistakes

- ❌ Using `TIMESTAMP` for `expires_at` on 20-year loans/subscriptions!
- ❌ Mismatched precision: `DEFAULT CURRENT_TIMESTAMP(6)` on plain `DATETIME` (must write `DATETIME(6)` on both!).

### 10. Key Points

- ✅ Default to `DATETIME` (storing UTC) for future-proof dates.
- ✅ Use `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` for audit cols.
- ✅ Add `(3)` or `(6)` when sub-second event ordering matters.
- ✅ Use `POINT SRID 4326` + `SPATIAL INDEX` for fast geolocation queries.

---

## Page 12 — Tables, Alter & Checks

*AUTO_INCREMENT, INSTANT ALTER TABLE, Generated Columns & CHECK Constraints*

> [!TIP]
> MySQL 8.0.12+ supports ALGORITHM=INSTANT for adding columns in <10ms even on 100M-row production tables!

### 1. Complete InnoDB CREATE TABLE

**Production-Grade MySQL 8 DDL:**

```sql
CREATE TABLE IF NOT EXISTS products (
  id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  sku        VARCHAR(40) NOT NULL UNIQUE,
  price      DECIMAL(10, 2) NOT NULL,
  stock      INT UNSIGNED NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT chk_price CHECK (price > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

### 2. AUTO_INCREMENT Internals

- ✅ Must be defined on a `KEY` (normally `PRIMARY KEY`).
- ✅ In MySQL 8, next counter persists cleanly across server restarts via redo log!

> [!NOTE]
> **Note:** Rolled-back inserts still consume IDs (`1, 2, 4`) — gaps are normal & expected!

### 3. ALTER TABLE Online Algorithms (8.0+)

| Algorithm | Blocks Writes? | Works For |
|---|---|---|
| INSTANT | Zero table copy (<10ms!) | ADD/DROP col (8.0.29+!) |
| INPLACE | Non-blocking online | ADD INDEX, RENAME, SET DEFAULT |
| COPY | Locks writes! Slow! | Change PK, convert charset, change col type |

**Safe Instant Column Add:**

```sql
ALTER TABLE products
  ADD COLUMN badge VARCHAR(20) NULL, ALGORITHM=INSTANT;
```

### 4. Generated Columns (VIRTUAL vs STORED)

- **`VIRTUAL` (Default):** Computed on-the-fly (`0` disk bytes; **CAN be indexed** cleanly in InnoDB!).
- **`STORED`:** Saved physically to disk on write (use only if heavily queried & slow to compute).

**Indexable Email Domain Column:**

```sql
ALTER TABLE users
  ADD COLUMN domain VARCHAR(100) GENERATED ALWAYS AS
    (SUBSTRING_INDEX(email, '@', -1)) VIRTUAL,
  ADD INDEX idx_domain (domain);
```

### 5. CHECK Constraints [Enforced 8.0.16+!]

- Historical trap fixed in **8.0.16**: older MySQL parsed & ignored `CHECK`, whereas MySQL 8.0.16+ actively ENFORCES every `CHECK`!

**Check Rule:**

```sql
CONSTRAINT chk_dates CHECK (ends_at > starts_at)
```

### 6. Cloning Schema Only: CREATE TABLE LIKE

- `CREATE TABLE t_copy LIKE orders;` duplicates ALL columns, indexes & PK (zero rows), unlike `CTAS`!

**Copy Structure + Indexes:**

```sql
CREATE TABLE orders_bak LIKE orders;
INSERT INTO orders_bak SELECT * FROM orders;
```

### 7. Dropping Foreign Keys Cleanly

- Must drop the FK by **constraint name** (`SHOW CREATE TABLE`), then drop its index separately if unneeded!

**Remove FK Safely:**

```sql
ALTER TABLE orders DROP FOREIGN KEY fk_orders_cust;
```

### 8. Large Table ALTER Best Practices

- ✅ Pass `ALGORITHM=INSTANT` or `ALGORITHM=INPLACE, LOCK=NONE` explicitly so MySQL aborts instead of taking an outage lock!
- ✅ Use `gh-ost` or `pt-online-schema-change` for giant `COPY` alters.

### 9. Common DDL Mistakes

- ❌ Running `ALTER TABLE big MODIFY col INT` (switches type -> triggers slow table rebuild!).
- ❌ Resetting `AUTO_INCREMENT = 1` forgetting rows `>1` still exist (`MySQL` sets max+1 instead!).

### 10. Key Points

- ✅ Specify `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4`.
- ✅ Guard massive alters with `ALGORITHM=INSTANT` / `LOCK=NONE`.
- ✅ Use `VIRTUAL` generated columns to index JSON & expressions cleanly.
- ✅ Clone tables with indexes using `CREATE TABLE new LIKE old`.

---

## Page 13 — INSERT & Upserts

*Multi-Row INSERT, INSERT IGNORE, ON DUPLICATE KEY UPDATE & REPLACE Danger*

> [!TIP]
> Prefer INSERT ... ON DUPLICATE KEY UPDATE over REPLACE INTO — REPLACE secretly DELETES old rows & fires DELETE triggers!

### 1. Fast Multi-Row Batch INSERT

- One 1,000-row `INSERT` is **20x–50x faster** than 1,000 separate single-row `INSERT` round-trips!

**Single-Packet Batch:**

```sql
INSERT INTO users (name, email) VALUES
  ('Ada', 'ada@x.com'),
  ('Bob', 'bob@x.com'),
  ('Cara', 'cara@x.com');
```

### 2. INSERT IGNORE (Skip Conflicts)

- Converts duplicate-key / constraint errors into **warnings** cleanly, skipping conflicting rows while inserting valid ones!

**Idempotent Insert:**

```sql
INSERT IGNORE INTO tags (slug)
VALUES ('php'), ('sql'), ('php'); -- Inserts 2 cleanly
```

### 3. LAST_INSERT_ID() Connection Safety

- Returns the generated `AUTO_INCREMENT` ID scoped safely per connection (other users' inserts cannot race yours!).
- On batch insert, returns the **FIRST** inserted ID (`101`, if `101,102,103`).

### 4. Upsert: ON DUPLICATE KEY UPDATE

- If `PK` or `UNIQUE` collides, updates the existing row in-place atomically!
- **Modern MySQL 8.0.20+ Syntax:** Use row alias `AS new` (replacing old deprecated `VALUES(col)` syntax!).

**Race-Free Hit Counter & Profile Upsert (8.0.20+):**

```sql
INSERT INTO daily_views (page, day, hits)
VALUES ('/home', '2026-12-12', 1) AS new
ON DUPLICATE KEY UPDATE
  hits = daily_views.hits + new.hits;
```

### 5. Pre-8.0.20 Compatibility Note

**Classic MySQL 5.7 / 8.0:**

```sql
ON DUPLICATE KEY UPDATE
  hits = hits + VALUES(hits)
```

> [!NOTE]
> Both work in MySQL 8.0/8.4, though 8.0.20+ warns `VALUES() is deprecated` — use `AS new`!

### 6. DANGEROUS: Why Avoid REPLACE INTO!

- ❌ `REPLACE INTO users (id, email) ...` is NOT an `UPDATE`! On key collision, MySQL **DELETES** the old row and inserts a new one!
- ❌ That destroys omitted column values, generates brand-new `AUTO_INCREMENT` IDs, AND triggers **`ON DELETE CASCADE`** wiping child orders!!

### 7. INSERT ... SET Col = Val Style

- MySQL also supports readable `SET` syntax for single-row inserts:

**Single-Row SET Form:**

```sql
INSERT INTO users SET
  name = 'Dev',
  email = 'dev@x.com';
```

### 8. High-Speed CSV Import: LOAD DATA

**Bulk Load Millions of Rows:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/data.csv'
INTO TABLE sales FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n' IGNORE 1 ROWS;
```

### 9. Common INSERT Mistakes

- ❌ Using `INSERT IGNORE` on sloppy forms silently hides bad invalid dates/truncations too!
- ❌ Affected rows note: `ON DUPLICATE KEY` returns `1` for insert, `2` for updated existing row, `0` if unchanged!

### 10. Key Points

- ✅ Batch inserts (`VALUES (...), (...)`) cut round-trips dramatically.
- ✅ Always prefer `ON DUPLICATE KEY UPDATE ... AS new` over `REPLACE INTO`.
- ✅ `LAST_INSERT_ID()` is strictly per-session safe.
- ✅ Wrap large `LOAD DATA` or multi-step inserts inside a Transaction.

---

## Page 14 — UPDATE & DELETE JOINs

*Multi-Table UPDATE/DELETE, LIMIT Batching, Safe Updates & TRUNCATE*

> [!TIP]
> Unlike standard SQL, MySQL lets you JOIN tables directly inside UPDATE and DELETE — always verify with SELECT first!

### 1. Single-Table UPDATE & DELETE

**With ORDER BY & LIMIT Batching:**

```sql
UPDATE orders SET status = 'expired'
WHERE status = 'pending'
ORDER BY id ASC LIMIT 1000;

DELETE FROM logs
WHERE created_at < '2025-01-01' LIMIT 5000;
```

### 2. Multi-Table UPDATE ... JOIN

- MySQL's killer feature: join parent/lookup tables directly to update target columns cleanly without subqueries!

**Discount All Orders From Gold Customers:**

```sql
UPDATE orders o
INNER JOIN customers c ON o.cust_id = c.id
SET o.total = o.total * 0.90, o.note = 'VIP 10% off'
WHERE c.tier = 'Gold' AND o.status = 'pending';
```

### 3. Multi-Table DELETE ... JOIN

- Notice the target table alias `o` appears **BETWEEN `DELETE` and `FROM`** (`DELETE o FROM ...`)!

**Delete Orphan or Inactive-User Sessions:**

```sql
DELETE s FROM user_sessions s
LEFT JOIN users u ON s.user_id = u.id
WHERE u.id IS NULL OR u.is_active = 0;
```

### 4. Delete From BOTH Tables at Once!

**Two-Alias Target Delete:**

```sql
DELETE o, oi FROM orders o
JOIN order_items oi ON oi.order_id = o.id
WHERE o.status = 'draft';
```

### 5. Safe Updates Mode (Error #1175)

- Workbench enables `SQL_SAFE_UPDATES = 1` blocking updates missing `KEY` in `WHERE` or `LIMIT`.

**Session Override (Carefully!):**

```sql
SET SQL_SAFE_UPDATES = 0;
-- Run checked UPDATE/DELETE...
SET SQL_SAFE_UPDATES = 1;
```

### 6. TRUNCATE vs DELETE in InnoDB

| Aspect | DELETE FROM tbl | TRUNCATE TABLE tbl |
|---|---|---|
| Speed (10M rows) | Slow (row-by-row undo) | Instant drop+recreate! |
| WHERE Supported? | Yes | No (all rows) |
| AUTO_INCREMENT Reset? | No (keeps high mark) | Resets back to 1! |
| Blocked By FKs? | Checks per row | Error #1701 if parent FK exists! |

### 7. Self-Table Error #1093 Fix!

- MySQL forbids selecting from the SAME table inside `DELETE/UPDATE WHERE` directly!
- Fix: Wrap subquery in an extra `SELECT` alias OR use self `JOIN` cleanly!

**Bypass Error #1093 Cleanly:**

```sql
DELETE FROM users WHERE id IN (
  SELECT id FROM (SELECT MAX(id) AS id FROM users) tmp
);
```

### 8. Swap Two Column Values Atomically

**Left-to-Right SET Evaluation Trap!:**

```sql
-- In MySQL SET evaluates strictly LEFT to RIGHT!
-- So use @tmp or expressions cleanly:
UPDATE tbl SET a = @t:=a, a = b, b = @t;
```

### 9. Common DML Mistakes

- ❌ Putting `ORDER BY` inside multi-table `UPDATE`/`DELETE` (`MySQL` allows `ORDER BY`/`LIMIT` ONLY on single-table `UPDATE`/`DELETE`!).
- ❌ In `DELETE t FROM t JOIN ...`, forgetting `t` after `DELETE` raises Syntax Error #1064!

### 10. Key Points

- ✅ Preview target rows with `SELECT` using the exact `JOIN` + `WHERE` first.
- ✅ Batch giant cleanup deletes using `LIMIT 5000` loops.
- ✅ Keep `SQL_SAFE_UPDATES = 1` on while running interactive admin queries.
- ✅ In MySQL `UPDATE SET a=b, b=a` evaluates sequentially (NOT simultaneously like ANSI/Postgres!).

---

## Page 15 — SELECT, REGEX & NULL

*LIMIT Comma Shorthand, Null-Safe <=>, IFNULL vs COALESCE & MySQL 8 ICU Regex*

> [!TIP]
> Use NULL-safe equal (<=>) in MySQL when comparing two nullable columns (1 <=> 1 is TRUE, NULL <=> NULL is TRUE)!

### 1. MySQL LIMIT Shorthand Syntax

| Syntax | Meaning |
|---|---|
| LIMIT 5 | First 5 rows |
| LIMIT 5 OFFSET 10 | Skip 10, take next 5 (Standard SQL) |
| LIMIT 10, 5 | Notice reversed! Skip 10, take 5! |

> [!NOTE]
> Always prefer `LIMIT 5 OFFSET 10` — `LIMIT 10, 5` confuses readers (`offset` comes FIRST!).

### 2. Spaceship Null-Safe Equal (<=>)

- Works identically to `=`, EXCEPT `NULL <=> NULL` evaluates to **`1` (TRUE)** cleanly instead of `NULL`!

```sql
SELECT (NULL <=> NULL), (5 <=> NULL), (5 <=> 5);
```

**Output:**

```text
1 | 0 | 1
```

### 3. IFNULL() vs COALESCE() & ISNULL()

| Function | Args | Portable? |
|---|---|---|
| COALESCE(a, b, c) | 2 or more | Yes (ANSI SQL) |
| IFNULL(a, b) | Strictly 2 | MySQL / SQLite only |
| ISNULL(a) | 1 (returns 1/0) | Prefer ANSI `a IS NULL` |

### 4. MySQL 8 ICU Regular Expressions!

- MySQL 8 upgraded regex engine to **ICU** (Unicode-aware!) with 4 rich functions:

| Function | Action | Example |
|---|---|---|
| REGEXP_LIKE(s, pat) | Returns 1/0 if matches | REGEXP_LIKE(sku, '^PRD-[0-9]{4}$') |
| REGEXP_SUBSTR(s, pat) | Extracts matching substring | REGEXP_SUBSTR('ord#409', '[0-9]+') -> '409' |
| REGEXP_REPLACE(s,p,r) | Replaces pattern cleanly | REGEXP_REPLACE(txt, '\\s+', '-') |
| REGEXP_INSTR(s, pat) | Returns 1-based match position | REGEXP_INSTR('abc9', '[0-9]') -> 4 |

### 5. Classic REGEXP / RLIKE Shorthand

**Filter Matching SKUs:**

```sql
SELECT sku FROM products
WHERE sku REGEXP '^(EL|BK)-[0-9]+$';
-- Match flags: REGEXP_LIKE(s, pat, 'i')
```

### 6. LIKE Backslash Escape Quirk!

- Remember: in default MySQL, backslash `\` is the escape char inside strings too, so matching literal `a\b` in `LIKE` requires doubling (`'a\\b'`)!
- Match literal `%` cleanly via `'50\%'`.

### 7. DUAL Virtual Table & Session Vars

- Omit `FROM` cleanly for constant evaluations (`SELECT 1 + 2;`), or write `FROM DUAL` cleanly (`WHERE EXISTS` edge cases).
- Check `ROW_COUNT()` after DML to get affected row count.

### 8. SELECT ... INTO OUTFILE / Variables

**Capture Scalar Into @var:**

```sql
SELECT COUNT(*), MAX(total)
INTO @ord_cnt, @top_amt FROM orders;
SELECT @ord_cnt, @top_amt;
```

### 9. Deduplication & Performance: STRAIGHT_JOIN

- `SELECT SQL_NO_CACHE` was deprecated/removed in 8.0! Optimizer hints use `/*+ MAX_EXECUTION_TIME(1000) */` comments.

### 10. Common SELECT Mistakes

- ❌ Writing `LIMIT 5, 10` expecting rows 6–10 (`LIMIT 5, 10` skips 5 and returns **10 rows** 6–15!).
- ❌ Writing `WHERE col REGEXP '\d+'` with single backslash in SQL string (must write `'\\d+'` or `'[0-9]+'`!).

### 11. Key Points

- ✅ Always write `LIMIT count OFFSET skip` for unambiguous pagination.
- ✅ Use `<=>` when comparing two nullable columns cleanly.
- ✅ Use MySQL 8's Unicode-safe `REGEXP_LIKE()` / `REGEXP_REPLACE()`.
- ✅ Double backslashes (`'\\d'`) or use `[0-9]` inside regex patterns!

---

## Page 16 — IF, CASE & CAST

*IF(cond, a, b) Ternary, CASE Expressions, CAST Types & CONVERT Charset*

> [!TIP]
> Note: CAST(x AS INT) fails in MySQL 8 — MySQL CAST expects SIGNED or UNSIGNED (NOT INT or VARCHAR)!

### 1. MySQL Inline IF() Ternary

**Syntax:**

```sql
IF(condition, true_val, false_val)
```

```sql
SELECT id, IF(total >= 200, 'Big', 'Small') AS sz
FROM orders WHERE id IN (101, 103);
```

**Output:**

```text
101 | Big
103 | Small
```

> [!NOTE]
> Don't confuse expression `IF(c, a, b)` with procedural `IF ... THEN ... END IF;` inside stored procedures!

### 2. Searched & Simple CASE ... END

**Multi-Branch Grading & Pivot:**

```sql
SELECT
  SUM(IF(status='paid', total, 0)) AS paid_rev,
  COUNT(IF(status='pending', 1, NULL)) AS pend_cnt,
  CASE
    WHEN MAX(total) >= 500 THEN 'VIP'
    ELSE 'Standard'
  END AS tier_flag
FROM orders;
```

### 3. IFNULL() & NULLIF() Recipes

**Zero-Divisor & Null Guard:**

```sql
SELECT
  IFNULL(tier, 'Guest') AS plan,
  ROUND(revenue / NULLIF(orders, 0), 2) AS aov
FROM stats;
```

### 4. Valid MySQL CAST(x AS type) Targets!

- Famous MySQL quirk: `CAST('42' AS INT)` or `CAST(x AS VARCHAR)` raises Syntax Error #1064! Use these exact target types:

| Desired Type | Exact MySQL CAST Target | Example |
|---|---|---|
| Signed Integer | SIGNED [INTEGER] | CAST('42' AS SIGNED) -> 42 |
| Unsigned Integer | UNSIGNED [INTEGER] | CAST(5 AS UNSIGNED) |
| Fixed Decimal | DECIMAL(M, D) | CAST('19.99' AS DECIMAL(10,2)) |
| String / Text | CHAR[(N)] | CAST(12345 AS CHAR) -> '12345' |
| Temporal | DATE / DATETIME / TIME | CAST('2026-12-12' AS DATE) |
| JSON / Double | JSON / DOUBLE (8.0.17+) | CAST('{"a":1}' AS JSON) |

### 5. CONVERT() Dual Roles

- **1. Type Cast:** `CONVERT('42', SIGNED)` (comma syntax).
- **2. Transcode Charset:** `CONVERT(name USING utf8mb4)`!

### 6. Implicit Cast Performance Killer!

- ❌ Suppose `phone VARCHAR(20)` is indexed, and you run `WHERE phone = 9876543210` (missing quotes!).
- ❌ MySQL casts EVERY table row string to FLOAT/DOUBLE → **FULL TABLE SCAN + wrong match if `'0987...'`**!

### 7. Dynamic Sorting with CASE

**Pin VIP Status to Top:**

```sql
SELECT id, status FROM orders
ORDER BY CASE status WHEN 'pending' THEN 1 ELSE 2 END, id;
```

### 8. ELT() & FIELD() Shortcuts

- `FIELD(status, 'pending','paid','shipped')` returns index `1, 2, 3` (`0` if missing) — ultra-clean custom `ORDER BY`!

```sql
SELECT FIELD('paid', 'pending', 'paid', 'shipped');
```

**Output:**

```text
2
```

### 9. String + Integer Trap ('10' + 5!)

> [!NOTE]
> In MySQL, `+` is **math ONLY** (NEVER string concat!). `'10abc' + 5` evaluates cleanly to `15` (with truncation warning in select) — use `CONCAT()` for strings!

### 10. Common Mistakes

- ❌ Writing `CAST(val AS INT)` or `CAST(val AS VARCHAR(20))` in MySQL (use `SIGNED` and `CHAR(20)`!).
- ❌ Counting rows inside `COUNT(IF(cond, 1, 0))` (`0` still counts! Use `COUNT(IF(cond, 1, NULL))` or `SUM(cond)`!).

### 11. Key Points

- ✅ Use `IF(cond, a, b)` for quick binary checks; `CASE` for 3+ branches.
- ✅ In MySQL, cast to `SIGNED`, `UNSIGNED`, `DECIMAL`, `CHAR`, or `DATE`.
- ✅ `FIELD()` makes custom enum/priority ordering concise.
- ✅ Always pass quotes around string literals compared against indexed `VARCHAR` cols.

---

## Page 17 — String Functions

*CONCAT NULL Trap, CONCAT_WS, GROUP_CONCAT, SUBSTRING_INDEX & Length*

> [!TIP]
> If ANY argument to CONCAT() is NULL, the ENTIRE string turns NULL — use CONCAT_WS() or COALESCE() safely!

### 1. CONCAT vs CONCAT_WS (Null-Safe!)

```sql
SELECT CONCAT('Hi ', NULL), CONCAT_WS(' ', 'Hi', NULL, 'Ada');
```

**Output:**

```text
NULL | Hi Ada
```

- `CONCAT_WS(sep, a, b, ...)` automatically **skips `NULL` arguments** cleanly (without adding trailing separators)!

### 2. SUBSTRING_INDEX() — Split Without Split()

- MySQL's secret weapon for parsing emails, URLs & CSV tokens cleanly!
- Positive count `N` takes left of Nth delimiter; negative `-N` takes right!

```sql
SELECT SUBSTRING_INDEX('ada@shop.example.com', '@', -1);
```

**Output:**

```text
shop.example.com
```

### 3. LENGTH() Bytes vs CHAR_LENGTH() Chars

| Function | UTF-8 'Café' | Emoji '🚀' |
|---|---|---|
| LENGTH(s) | 5 (bytes) | 4 (bytes) |
| CHAR_LENGTH(s) | 4 (chars) | 1 (char!) |

### 4. GROUP_CONCAT() Aggregating Strings!

- Joins grouped row values into one CSV string (`DISTINCT`, internal `ORDER BY`, custom `SEPARATOR`)!
- **Gotcha:** Truncates silently at **`group_concat_max_len` (default 1024 bytes!)** — raise it in long exports!

**Sorted Deduplicated Customer Order Tags:**

```sql
SET SESSION group_concat_max_len = 65535;
SELECT dept,
  GROUP_CONCAT(DISTINCT name ORDER BY salary DESC SEPARATOR ', ') AS team
FROM employees GROUP BY dept;
```

### 5. Trimming, Case & Replace

| Function | Output |
|---|---|
| TRIM('  sql  ') | 'sql' |
| TRIM(BOTH '/' FROM '/api/') | 'api' |
| LOWER('SQL') / UPPER('sql') | 'sql' / 'SQL' |
| REPLACE('a-b', '-', '_') | 'a_b' |

### 6. Slicing & Padding Strings

| Function | Result |
|---|---|
| SUBSTRING('MySQL', 3, 3) | 'SQL' (1-based!) |
| LEFT('Python', 2) / RIGHT(..., 2) | 'Py' / 'on' |
| LPAD('42', 5, '0') | '00042' |
| RPAD('Hi', 5, '.') | 'Hi...' |
| LOCATE('@', 'a@b.c') | 2 (0 if missing!) |

### 7. Formatting Numbers: FORMAT(n, d)

- `FORMAT(12500.5, 2)` returns `'12,500.50'` string (with comma thousands separators!).
- Use `ROUND(n, 2)` when keeping numeric `DECIMAL` type for math!

### 8. Sound-Alike & Search Helpers

- `FIND_IN_SET('b', 'a,b,c')` returns `2` (`0` if absent) — handy for `SET` / CSV tags cleanly!
- `REPEAT('*', 5)` → `'*****'`.

### 9. Masking Sensitive Emails/Cards in SQL

**Mask Credit Card Digits:**

```sql
SELECT CONCAT('****-', RIGHT(card_num, 4)) AS masked FROM cards;
```

### 10. Common String Mistakes

- ❌ Writing `'Hello ' + name` expecting concatenation (`+` is addition in MySQL!).
- ❌ Silent `GROUP_CONCAT()` truncation past 1024 bytes when exporting huge lists!
- ❌ Confusing `LENGTH()` bytes with `CHAR_LENGTH()` characters in validation.

### 11. Key Points

- ✅ Always use `CONCAT_WS()` when joining potentially `NULL` columns.
- ✅ Extract domains/slugs cleanly with `SUBSTRING_INDEX()`.
- ✅ Raise `group_concat_max_len` before building large `GROUP_CONCAT` JSON/CSVs.
- ✅ Check character limits using `CHAR_LENGTH()`.

---

## Page 18 — Date & Time Functions

*NOW vs SYSDATE, DATE_ADD, TIMESTAMPDIFF, DATE_FORMAT & CONVERT_TZ*

> [!TIP]
> Prefer TIMESTAMPDIFF(MONTH, start, end) for exact unit differences — DATEDIFF(a, b) ONLY returns integer days (a - b)!

### 1. Current Clock Functions

| Function | Returns | Note |
|---|---|---|
| NOW() / CURRENT_TIMESTAMP | 2026-12-12 22:14:32 | Fixed at query start (TX-safe!) |
| SYSDATE() | Exact wall clock now | Advances mid-query (breaks binlog!) |
| CURDATE() / CURTIME() | Date only / Time only | Clean date-only lookups |
| UTC_TIMESTAMP() | Current UTC datetime | Best for TZ-safe inserts! |

### 2. DATE_ADD() & DATE_SUB() Intervals

**Add / Subtract Time Units Cleanly:**

```sql
SELECT
  DATE_ADD('2026-10-01', INTERVAL 14 DAY),
  DATE_SUB(NOW(), INTERVAL 3 MONTH),
  NOW() + INTERVAL 2 HOUR; -- Shorthand works!
```

### 3. DATEDIFF() vs TIMESTAMPDIFF()

- Watch Arg Order!
- `DATEDIFF(later, earlier)` returns **days (`later - earlier`)**.
- `TIMESTAMPDIFF(unit, earlier, later)` returns **`later - earlier`** cleanly!

```sql
SELECT DATEDIFF('2026-10-10', '2026-10-01'),
       TIMESTAMPDIFF(YEAR, '2000-05-01', '2026-12-12');
```

**Output:**

```text
9 | 26
```

### 4. DATE_FORMAT() & STR_TO_DATE()

| Specifier | Meaning | Specifier | Meaning |
|---|---|---|---|
| %Y / %y | 4-digit / 2-digit Year | %d / %e | Day (01..31 / 1..31) |
| %m / %b / %M | Month (01..12 / Dec / December) | %H / %h:%i %p | 24h / 12h AM-PM |
| %W | Weekday name (Saturday) | %Y-%m-%d %H:%i:%s | Standard ISO string |

**Format & Parse Non-ISO Dates:**

```sql
SELECT DATE_FORMAT(NOW(), '%d %b %Y, %h:%i %p'); -- '12 Dec 2026, 10:14 PM'
SELECT STR_TO_DATE('12/10/2026', '%d/%m/%Y');    -- -> DATE '2026-10-12'
```

### 5. Grouping By Month/Week Cleanly

**Monthly Revenue Query:**

```sql
SELECT DATE_FORMAT(order_date, '%Y-%m-01') AS mon,
       SUM(total) AS revenue
FROM orders
GROUP BY mon ORDER BY mon;
```

### 6. Timezone Conversion: CONVERT_TZ()

- Requires MySQL timezone tables loaded (`mysql_tzinfo_to_sql`) for named zones (`'Asia/Kolkata'`), OR works anytime with offsets (`'+00:00'`, `'+05:30'`)!

**UTC -> IST Conversion:**

```sql
SELECT CONVERT_TZ('2026-12-12 10:00:00', '+00:00', '+05:30');
-- -> '2026-12-12 15:30:00'
```

### 7. Epoch Unix Timestamps & LAST_DAY()

| Function | Returns |
|---|---|
| UNIX_TIMESTAMP(dt) | Seconds since 1970-01-01 |
| FROM_UNIXTIME(sec) | Converts Unix int -> DATETIME |
| LAST_DAY('2026-02-05') | '2026-02-28' (end of month!) |
| EXTRACT(QUARTER FROM dt) | 1, 2, 3, or 4 |

### 8. SARGable Date Range Filtering

- ❌ `WHERE YEAR(created_at) = 2026 AND MONTH(created_at) = 12` disables indexes!

- ✅ `WHERE created_at >= '2026-12-01' AND created_at < '2027-01-01'` keeps indexes 100% active!

### 9. LAST_DAY & Month Boundary Recipe

**First Day of Current Month:**

```sql
SELECT DATE_FORMAT(CURDATE(), '%Y-%m-01');
```

### 10. Common Date Mistakes

- ❌ Swapping arg order between `DATEDIFF(end, start)` and `TIMESTAMPDIFF(DAY, start, end)` (one returns `-9` if swapped!).
- ❌ `CONVERT_TZ(..., 'America/New_York')` silently returns **`NULL`** if OS tzdata wasn't imported into `mysql.time_zone`!

### 11. Key Points

- ✅ Store UTC via `UTC_TIMESTAMP()`, format on read/client cleanly.
- ✅ Remember arg order: `DATEDIFF(d2, d1)` vs `TIMESTAMPDIFF(unit, d1, d2)`.
- ✅ Use `STR_TO_DATE()` to clean messy imported CSV dates into real `DATE`.
- ✅ Keep indexed date columns bare (`>=` & `<`) in `WHERE`.

---

## Page 19 — Math, UUID & System

*ROUND vs TRUNCATE, UUID_TO_BIN(UUID(), 1), HASH, IPs & Session Functions*

> [!TIP]
> Always pass 1 as the 2nd arg to UUID_TO_BIN(UUID(), 1) to swap time bits first — keeping InnoDB B-Tree inserts sequential!

### 1. Math & Rounding Functions

| Function | Example | Result |
|---|---|---|
| ROUND(x, d) | ROUND(3.456, 2) | 3.46 |
| TRUNCATE(x, d) | TRUNCATE(3.459, 2) | 3.45 (chops, no round!) |
| CEIL / FLOOR | CEIL(4.1) / FLOOR(4.9) | 5 / 4 |
| GREATEST / LEAST | GREATEST(10, 50, 20) | 50 (NULL if any arg NULL!) |
| POW / SQRT / MOD | POW(2, 10) / MOD(9, 4) | 1024 / 1 |

### 2. UUID() & InnoDB UUID_TO_BIN()!

- Random string `UUID()` (`CHAR(36)`) scatters random InnoDB PK inserts → slow B-Tree page splits & huge secondary indexes!
- **MySQL 8 Solution:** Convert to compact `BINARY(16)` with swap-flag `1` (`UUID_TO_BIN(UUID(), 1)` / `BIN_TO_UUID(id, 1)`) OR generate time-ordered **UUIDv7** in app!

**Fast Compact UUID Column:**

```sql
CREATE TABLE events (
  id BINARY(16) PRIMARY KEY DEFAULT (UUID_TO_BIN(UUID(), 1))
);
SELECT BIN_TO_UUID(id, 1) AS readable_uuid FROM events;
```

### 3. System & Session Introspection

| Function | Returns |
|---|---|
| DATABASE() / SCHEMA() | Current active USE database |
| USER() vs CURRENT_USER() | Client login vs matched grant account |
| CONNECTION_ID() | Thread ID shown in SHOW PROCESSLIST |
| ROW_COUNT() | Rows modified by last DML statement |
| FOUND_ROWS() | Deprecated in 8.0.17 (use COUNT(*)!) |

### 4. Hashing & Encryption Helpers

- Use `SHA2(str, 256)` or `SHA2(str, 512)` for checksums (`MD5`/`SHA1` for non-security cache keys only).
- Never encrypt/hash passwords inside SQL logs (general/binlog leaks plaintext!) — hash in app with `bcrypt`/`Argon2`!

**Content Checksum:**

```sql
SELECT SHA2('payload', 256), RANDOM_BYTES(16);
```

### 5. IPv4 / IPv6 Network Storage

- Store IPs in compact `VARBINARY(16)` (supports IPv4 & IPv6 cleanly) instead of `VARCHAR(45)`!

**Binary IP Convert:**

```sql
INSERT INTO visits (ip) VALUES (INET6_ATON('2001:db8::1'));
SELECT INET6_NTOA(ip) FROM visits;
```

### 6. Distributed App Locks: GET_LOCK()

- Named cooperative advisory locks scoped to connection (`GET_LOCK('cron_job', 5)` returns `1` if acquired, `0` on timeout, auto-released on disconnect!).

### 7. SLEEP() & BENCHMARK() Debugging

**Micro-Benchmark Expression:**

```sql
-- Time 1M loops in MySQL CLI:
SELECT BENCHMARK(1000000, SHA2('abc', 256));
```

### 8. GREATEST() Nullable Gotcha!

> [!NOTE]
> `GREATEST(10, 50, NULL)` returns **`NULL`**! Wrap nullable args cleanly: `GREATEST(COALESCE(a, 0), COALESCE(b, 0))`.

### 9. UUID Storage Size Win

- ✅ `CHAR(36)` in `utf8mb4` = 36+ bytes per PK + copied into EVERY secondary index!
- ✅ `BINARY(16)` = **16 bytes** (< half RAM & faster cache hits!).

### 10. Common Utility Mistakes

- ❌ Remember `TRUNCATE(x, 2)` is a math function (`TRUNCATE(3.99, 1) -> 3.9`), completely separate from `TRUNCATE TABLE`!
- ❌ Logging plaintext secrets via `SHA2('raw_password', 256)` inside MySQL binlogs.

### 11. Key Points

- ✅ Use `UUID_TO_BIN(UUID(), 1)` (or UUIDv7) when PK must be a UUID.
- ✅ Know `CURRENT_USER()` vs `USER()` when debugging permission errors.
- ✅ Use `INET6_ATON` / `INET6_NTOA` for compact IPv4+IPv6 columns.
- ✅ Never use `SQL_CALC_FOUND_ROWS` in MySQL 8 — run a separate `COUNT(*)`.

---

## Page 20 — Joins & Set Ops

*INNER / LEFT / RIGHT / CROSS / SELF JOIN, FULL OUTER Workaround & INTERSECT/EXCEPT*

> [!TIP]
> MySQL has NO FULL OUTER JOIN syntax — simulate cleanly with LEFT JOIN ... UNION ALL ... RIGHT JOIN WHERE left.id IS NULL!

### 1. Joins Supported in MySQL 8

| Join | Supported? | Role |
|---|---|---|
| INNER JOIN / JOIN | Yes | Matching rows on both sides |
| LEFT [OUTER] JOIN | Yes | All left rows + match or NULL |
| RIGHT [OUTER] JOIN | Yes | All right rows + match or NULL |
| CROSS JOIN | Yes | Cartesian M x N product |
| FULL OUTER JOIN | NO! (Emulate) | Use LEFT UNION ALL RIGHT |

### 2. MySQL JOIN Operator Synonym Note

- Fun MySQL quirk: bare `JOIN` = `CROSS JOIN` syntactically if `ON`/`USING` is omitted, and `INNER JOIN` when `ON` is present!
- Always explicitly write `INNER JOIN` vs `CROSS JOIN`!

**Clean Join:**

```sql
SELECT c.name, COUNT(o.id) AS orders
FROM customers c LEFT JOIN orders o ON o.cust_id = c.id
GROUP BY c.id, c.name;
```

### 3. Simulating FULL OUTER JOIN

**Fast Non-Duplicate UNION ALL:**

```sql
SELECT a.id, b.id FROM a LEFT JOIN b ON a.id = b.a_id
UNION ALL
SELECT a.id, b.id FROM a RIGHT JOIN b ON a.id = b.a_id
WHERE a.id IS NULL;
```

### 4. Hash Join Engine Support [MySQL 8.0.18+!]

- ✅ Older MySQL only had **Nested Loop Join** (slow without indexes!).
- ✅ MySQL **8.0.18+** added true **Hash Joins** (`EXPLAIN FORMAT=TREE` shows `Inner hash join`) — vastly speeding up unindexed analytics joins!

### 5. INTERSECT & EXCEPT Added in 8.0.31+!

- For decades MySQL lacked `INTERSECT` & `EXCEPT` — **MySQL 8.0.31+** now supports standard `INTERSECT [ALL]` and `EXCEPT [ALL]` natively!

**Clean Set Subtraction & Intersection (8.0.31+):**

```sql
-- Active customers WITHOUT any orders:
SELECT id FROM customers
EXCEPT
SELECT cust_id FROM orders;

-- Pre-8.0.31 fallback: WHERE NOT EXISTS (...)!
```

### 6. Multi-Table LEFT JOIN + Filter Safety

**Keep Customer Even Without Paid Orders:**

```sql
SELECT c.name, COALESCE(SUM(o.total), 0)
FROM customers c
LEFT JOIN orders o
  ON o.cust_id = c.id AND o.status = 'paid'
GROUP BY c.id;
```

### 7. UNION vs UNION ALL & Order Limit

**Wrap Legs With Parentheses for Per-Leg ORDER/LIMIT:**

```sql
(SELECT name FROM customers ORDER BY id LIMIT 2)
UNION ALL
(SELECT name FROM employees ORDER BY id LIMIT 2)
ORDER BY name ASC LIMIT 3;
```

### 8. Join Buffer & Optimizer Hints

- Make sure joined columns match exact **Type** AND **Collation** so MySQL uses fast `eq_ref`/`ref` index lookups!

### 9. STRAIGHT_JOIN (Force Left-to-Right Order)

- Rare optimizer override: `SELECT STRAIGHT_JOIN ...` forces MySQL to read the left table strictly BEFORE the right table.

### 10. Common MySQL Join Mistakes

- ❌ Trying `SELECT * FROM a FULL OUTER JOIN b ...` in MySQL (raises Syntax Error #1064!).
- ❌ Putting `ORDER BY` before `UNION ALL` without wrapping the leg in `(...)` parentheses!

### 11. Key Points

- ✅ Simulate `FULL OUTER JOIN` cleanly using `LEFT ... UNION ALL RIGHT ... IS NULL`.
- ✅ Upgrade to 8.0.31+ / 8.4 for native `INTERSECT` and `EXCEPT`.
- ✅ Prefer `UNION ALL` over `UNION` to avoid wasted deduplication sorts.
- ✅ Match type & collation across all join keys.

---

## Page 21 — GROUP BY & ROLLUP

*ONLY_FULL_GROUP_BY Mode, ANY_VALUE(), HAVING & WITH ROLLUP Subtotals*

> [!TIP]
> Never turn off ONLY_FULL_GROUP_BY globally — instead fix queries properly or wrap non-dependent columns in ANY_VALUE()!

### 1. ONLY_FULL_GROUP_BY [Default On 5.7+ / 8]

- ❌ `SELECT dept, name, MAX(salary) FROM employees GROUP BY dept;` throws **Error #1055 (`not functionally dependent on columns in GROUP BY`)**!
- ❌ Why? Elena earns `120` in `Eng`, while another non-aggregated `name` picked arbitrarily would be misleading/random!

- ✅ Note: If `c.id` IS a Primary Key in `GROUP BY c.id`, MySQL 8 smartly recognizes `c.name` IS functionally dependent and allows `SELECT c.id, c.name, COUNT(o.id)` cleanly!

### 2. Explicit Bypass: ANY_VALUE()

- When ANY value inside the group genuinely works without weakening `sql_mode`, wrap column cleanly in `ANY_VALUE(col)`!

**Valid Grouped Output:**

```sql
SELECT dept, ANY_VALUE(name), MAX(salary)
FROM employees GROUP BY dept;
```

### 3. WITH ROLLUP Subtotals & Grand Total

- MySQL uses `GROUP BY col1, col2 WITH ROLLUP` (whereas Postgres uses `GROUP BY ROLLUP(col1, col2)`)!
- Notice: In MySQL 8.0.12+, you CAN pair `WITH ROLLUP` cleanly with `ORDER BY`!

**Department + Overall Payroll Report:**

```sql
SELECT
  IF(GROUPING(dept), 'ALL DEPTS', dept) AS dept_lbl,
  SUM(salary) AS payroll
FROM employees
GROUP BY dept WITH ROLLUP;
```

### 4. GROUPING() Distinguishes Real NULL!

- `GROUPING(col)` [8.0.1+] returns **`1`** on synthetic `ROLLUP` subtotal rows and **`0`** on real data `NULL` rows!

**Output:**

```text
Eng | 215
Sales | 160
ALL DEPTS | 375
```

### 5. HAVING Alias Allowance in MySQL!

- Unlike standard ANSI SQL / PostgreSQL, MySQL permits referencing `SELECT` aliases inside `GROUP BY` and `HAVING` cleanly!

**MySQL Alias Convenience:**

```sql
SELECT DATE_FORMAT(order_date,'%Y-%m') AS m, SUM(total) AS rev
FROM orders GROUP BY m HAVING rev >= 200;
```

### 6. Finding Top Item Per Group (Wait — Not MAX!)

- Never try to grab other columns via `GROUP BY`! Use MySQL 8 Window Functions (`ROW_NUMBER()` / `DENSE_RANK()`) cleanly instead!

### 7. Removed Deprecated ASC/DESC in GROUP BY

- MySQL **8.0 REMOVED** `GROUP BY col DESC` and implicit `GROUP BY` sorting! Always add an explicit `ORDER BY` clause whenever order matters!

### 8. COUNT(DISTINCT ...) Multiple Columns!

- MySQL allows `COUNT(DISTINCT col1, col2)` natively (no concatenation hack needed!) to count unique pairs!

### 9. Common Grouping Mistakes

- ❌ Disabling `ONLY_FULL_GROUP_BY` in `my.cnf` to silence legacy broken queries.
- ❌ Assuming `GROUP BY x` auto-sorts ascending in MySQL 8 (it used to pre-8.0, NO LONGER in 8.0+!).

### 10. Key Points

- ✅ Keep `ONLY_FULL_GROUP_BY` active; use `GROUP BY pk` or `ANY_VALUE()`.
- ✅ Always write explicit `ORDER BY` after `GROUP BY` in MySQL 8+.
- ✅ Use `GROUP BY ... WITH ROLLUP` + `GROUPING()` for instant subtotals.
- ✅ Count multi-column combinations cleanly with `COUNT(DISTINCT a, b)`.

---

## Page 22 — Subqueries & LATERAL

*Semi-Join Optimizer, Error #1093 Fix, Derived Tables & JOIN LATERAL [8.0.14+]*

> [!TIP]
> MySQL 8.0.14+ supports JOIN LATERAL for correlated subqueries inside FROM — fastest way to get top-N orders per user!

### 1. IN vs EXISTS in MySQL 8 Optimizer

- Historically MySQL 5.5 ran `IN (SELECT ...)` horribly slow row-by-row!
- **MySQL 8.0** automatically rewrites both `IN` & `EXISTS` into fast **Semi-Joins / Materialization** (`SHOW WARNINGS` shows the rewrite!).

**Fast Anti-Join:**

```sql
SELECT c.name FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.cust_id = c.id
);
```

### 2. MySQL 8 Anti-Join Support [8.0.17+!]

- ✅ MySQL **8.0.17+** optimizes `NOT EXISTS` & `NOT IN (non-null)` into a true **Antijoin** inside the execution plan!
- ✅ `LEFT JOIN ... WHERE b.id IS NULL` also triggers antijoin cleanly!

### 3. Derived Table Optimization (Merging)

- MySQL 8 automatically **merges** simple `FROM (SELECT ...) t` into the outer query or creates a one-time auto-hash index!
- Add `SELECT DISTINCT ...` or `LIMIT` inside `FROM (...)` ONLY when intentionally forcing materialization!

### 4. Classic Error #1093 (Same-Table Subquery)

- ❌ `DELETE FROM orders WHERE total = (SELECT MAX(total) FROM orders);` fails in MySQL with **`Error 1093: You can't specify target table for update in FROM clause`**!

**Clean Fix Using CTE or Nested Alias:**

```sql
-- Option 1: Nest extra derived layer:
DELETE FROM orders WHERE total = (
  SELECT m FROM (SELECT MAX(total) AS m FROM orders) AS tmp
);
-- Option 2 (Even cleaner MySQL 8 CTE):
WITH top AS (SELECT MAX(total) AS m FROM orders)
DELETE o FROM orders o JOIN top ON o.total = top.m;
```

### 5. Mandatory Derived Alias Rule

- ❌ `SELECT * FROM (SELECT id FROM orders);` raises `Error 1248: Every derived table must have its own alias`!

- ✅ Always write `FROM (...) AS sub;` cleanly!

### 6. JOIN LATERAL [MySQL 8.0.14+!]

- Allows a subquery inside `FROM` to reference columns from preceding tables (`c.id`) cleanly — ideal with composite `(cust_id, order_date DESC)` indexes + `LIMIT 2`!

**Latest 2 Orders Per Customer (Index-Driven):**

```sql
SELECT c.name, recent.id, recent.total
FROM customers c
LEFT JOIN LATERAL (
  SELECT id, total FROM orders
  WHERE orders.cust_id = c.id
  ORDER BY order_date DESC LIMIT 2
) AS recent ON TRUE;
```

### 7. Row Constructor Comparisons

**Clean Tuple Matching:**

```sql
SELECT id, name FROM orders
WHERE (cust_id, status) = (1, 'paid');
```

### 8. Why MySQL Lacked LIMIT Inside IN Subqueries

> [!NOTE]
> MySQL throws **Error #1235 (`doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'`)**! Fix cleanly by writing `INNER JOIN (SELECT ... LIMIT 5) sub`!

### 9. Common Subquery Mistakes

- ❌ Omitting derived alias `AS sub` (`Error #1248`).
- ❌ Trying `WHERE id IN (SELECT id FROM t LIMIT 5)` (`Error #1235` — use `JOIN` or CTE!).
- ❌ `UPDATE` / `DELETE` referencing same table directly (`Error #1093`).

### 10. Key Points

- ✅ Always alias every derived subquery (`AS sub`).
- ✅ Use `CTE + JOIN` to fix Error #1093 cleanly.
- ✅ Leverage `JOIN LATERAL` (8.0.14+) with `LIMIT` for fast Top-N per parent.
- ✅ Keep `NOT EXISTS` over `NOT IN` when `NULL` values can exist.

---

## Page 23 — CTEs & Recursive WITH

*MySQL 8 WITH Pipelines, Recursive Hierarchies & cte_max_recursion_depth*

> [!TIP]
> MySQL limits recursive CTEs to 1,000 iterations by default (cte_max_recursion_depth) to save you from infinite loops!

### 1. Non-Recursive CTE (WITH ...)

- Added in **MySQL 8.0**! Improves readability AND lets you reference the named block multiple times in one query.

**Clean Pipeline:**

```sql
WITH paid_totals AS (
  SELECT cust_id, SUM(total) AS spent FROM orders WHERE status = 'paid' GROUP BY cust_id
)
SELECT c.name, pt.spent
FROM paid_totals pt JOIN customers c ON c.id = pt.cust_id
WHERE pt.spent >= 300;
```

### 2. CTEs Inside UPDATE & DELETE (8.0+)

**Update Using CTE:**

```sql
WITH vip AS (
  SELECT cust_id FROM orders
  GROUP BY cust_id HAVING SUM(total) >= 400
)
UPDATE customers c JOIN vip ON c.id = vip.cust_id
SET c.tier = 'Gold';
```

### 3. WITH RECURSIVE (Date Calendars & Sequences)

- Note: MySQL REQUIRES **`RECURSIVE`** keyword (`WITH RECURSIVE`), `UNION [ALL]`, and a `WHERE` stop condition!

```sql
WITH RECURSIVE days AS (
  SELECT DATE('2026-10-01') AS d
  UNION ALL
  SELECT DATE_ADD(d, INTERVAL 1 DAY) FROM days WHERE d < '2026-10-04'
)
SELECT d FROM days;
```

**Output:**

```text
2026-10-01
2026-10-02
2026-10-03
2026-10-04
```

### 4. Column Width Truncation Trap!

> [!NOTE]
> **MySQL Gotcha:** In `WITH RECURSIVE`, the anchor column **locks string width**! Write `CAST('Root' AS CHAR(200))` in the anchor if later `CONCAT()` grows path longer than `'Root'` (otherwise throws Data Too Long #1406)!

### 5. Traversing Org / Category Trees

**Full Category Path With Safe Width Cast:**

```sql
WITH RECURSIVE tree AS (
  SELECT id, name, CAST(name AS CHAR(500)) AS path, 0 AS depth
  FROM categories WHERE parent_id IS NULL
  UNION ALL
  SELECT c.id, c.name, CONCAT(t.path, ' > ', c.name), t.depth + 1
  FROM categories c JOIN tree t ON c.parent_id = t.id
)
SELECT depth, path FROM tree ORDER BY path;
```

### 6. Safety Limit: cte_max_recursion_depth

- Default safety cap: **`1000`** levels (`Error 3636` if exceeded!).
- Also cap per query cleanly with `LIMIT` or optimizer hint:

**Raise for Big Date Ranges:**

```sql
SET SESSION cte_max_recursion_depth = 10000;
```

### 7. MySQL CTE Materialization Hint

- By default MySQL merges simple CTEs; force temp materialization or merge hints with `/*+ MERGE(cte) */` / `/*+ NO_MERGE(cte) */`.

### 8. Common CTE Mistakes

- ❌ Truncating recursive string paths (forgot `CAST(... AS CHAR(500))` in anchor!).
- ❌ Putting `GROUP BY`, `ORDER BY`, or subqueries inside the **recursive leg** (`MySQL` forbids aggregates/distinct in recursive part!).

### 9. Key Points

- ✅ Available natively across **MySQL 8.0+** (upgrade off 5.7!).
- ✅ Always cast anchor strings/paths wide enough (`CHAR(500)`) in recursive CTEs.
- ✅ Generate missing calendar days effortlessly via `WITH RECURSIVE`.
- ✅ Adjust `cte_max_recursion_depth` safely when over 1,000 rows.

---

## Page 24 — Window Functions (8+)

*OVER(), PARTITION BY, ROW_NUMBER, DENSE_RANK, LAG/LEAD & ROWS Frame*

> [!TIP]
> MySQL 8 supports full ANSI Window Functions — replace fragile @var session hacks with ROW_NUMBER() / LAG() cleanly!

### 1. Replacing @row_num Session Hacks!

- ❌ Legacy MySQL 5.7 used `@n := @n + 1` (broken/deprecated optimizer behavior in 8.0!).

- ✅ Use crisp **`ROW_NUMBER() OVER (...)`** in MySQL 8+!

### 2. Ranking Functions in Action

```sql
SELECT dept, name, salary,
  ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, id) AS rn,
  DENSE_RANK() OVER (ORDER BY salary DESC) AS company_rank
FROM employees;
```

**Output:**

```text
Eng | Elena | 120 | 1 | 1
Eng | Farid | 95  | 2 | 2
Sales | Gita | 80 | 1 | 3
Sales | Hari | 80 | 2 | 3
```

### 3. Running Totals & Global Share %

**Cumulative Revenue + % Share:**

```sql
SELECT id, total,
  SUM(total) OVER (ORDER BY order_date, id) AS cum_rev,
  ROUND(100 * total / SUM(total) OVER (), 1) AS share_pct
FROM orders;
```

### 4. Previous / Next Row: LAG() & LEAD()

**Delta vs Previous Order:**

```sql
SELECT id, total,
  total - LAG(total, 1, total) OVER (ORDER BY id) AS diff
FROM orders;
```

### 5. Named WINDOW Alias Reuse

**Reuse Same Window Definition:**

```sql
SELECT name, salary,
  SUM(salary) OVER w AS dept_sum,
  ROUND(AVG(salary) OVER w, 1) AS dept_avg
FROM employees
WINDOW w AS (PARTITION BY dept);
```

### 6. Sliding Windows (ROWS BETWEEN)

**3-Row Moving Avg & Proper LAST_VALUE:**

```sql
SELECT id, order_date, total,
  ROUND(AVG(total) OVER (ORDER BY id ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS ma3,
  LAST_VALUE(total) OVER (ORDER BY id ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last_amt
FROM orders;
```

### 7. Missing in MySQL 8: QUALIFY & IGNORE NULLS

> [!NOTE]
> MySQL 8 does **NOT** support Snowflake/DuckDB `QUALIFY` or `RESPECT/IGNORE NULLS` inside `LAG/LAST_VALUE` yet — filter window results cleanly using a `WITH` CTE!

### 8. Indexing for Window Speed

- Add composite index **`(partition_col, order_col)`** so MySQL computes windows in a single pass with ZERO filesort!

### 9. Common Window Mistakes

- ❌ Writing `WHERE ROW_NUMBER() OVER (...) = 1` (Error #3593 — wrap in a CTE!).
- ❌ Omitting `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` on `LAST_VALUE()`.

### 10. Key Points

- ✅ Retire legacy `@var :=` hacks completely in MySQL 8+.
- ✅ Filter window outputs via a CTE `WHERE rnk <= N`.
- ✅ Index `(PARTITION col, ORDER col)` to avoid expensive filesorts.
- ✅ Reuse `WINDOW w AS (...)` cleanly across multiple aggregates.

---

## Page 25 — FULLTEXT Search

*Natural Language Mode, Boolean Operators (+ - * ""), Stopwords & ngram*

> [!TIP]
> Unlike LIKE '%keyword%', an InnoDB FULLTEXT index tokenizes words into an inverted index for millisecond searches!

### 1. Creating a FULLTEXT Index (InnoDB!)

- MySQL **5.6+/8.x** natively supports `FULLTEXT` right inside **InnoDB** (`CHAR`, `VARCHAR`, `TEXT`)!

**Single or Multi-Col Index:**

```sql
CREATE TABLE articles (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200), body TEXT,
  FULLTEXT INDEX ft_search (title, body)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 2. Natural Language Mode (Relevance!)

- Default mode computes a **BM25/TF-IDF relevance score** (`> 0` matches) and auto-sorts highest relevance first!
- Remember: columns inside `AGAINST` must match the **exact column list** declared in `FULLTEXT INDEX`!

**Ranked Search:**

```sql
SELECT id, title, MATCH(title, body) AGAINST('mysql performance') AS score
FROM articles
WHERE MATCH(title, body) AGAINST('mysql performance' IN NATURAL LANGUAGE MODE);
```

### 3. Boolean Mode (+Required -Excluded "Phrase")

| Operator | Meaning | Example |
|---|---|---|
| +word | MUST contain word (AND) | '+mysql +index' |
| -word | MUST NOT contain word | '+python -django' |
| word* | Prefix wildcard (starts with) | 'optimi*' matches optimize/optimizer |
| "exact phrase" | Strict word sequence match | '"window function"' |

**Boolean Query:**

```sql
SELECT id, title FROM articles
WHERE MATCH(title, body) AGAINST('+innodb -myisam "foreign key"' IN BOOLEAN MODE);
```

### 4. Query Expansion Mode (2-Pass)

- `WITH QUERY EXPANSION` runs search twice — using keywords from top matches to find related docs (noisy on broad tables!).

### 5. Token Length & Stopwords Traps!

| Setting | InnoDB Default | Impact |
|---|---|---|
| innodb_ft_min_token_size | 3 chars! | 2-letter words ('go', 'js', 'db', 'c#') ignored! |
| Stopwords list | Common English words | 'the', 'and', 'with', 'about' skipped! |

> [!NOTE]
> Change `innodb_ft_min_token_size = 2` in `my.cnf` + `ALTER TABLE ... DROP/ADD FULLTEXT INDEX` if indexing `'JS'`/`'Go'`/`'AI'`!

### 6. Built-in ngram Parser (CJK / Substrings)

- Languages without spaces (Chinese/Japanese/Korean) use `WITH PARSER ngram` (`ngram_token_size = 2`)!

**CJK Tokenization:**

```sql
FULLTEXT INDEX ft_cjk (body) WITH PARSER ngram
```

### 7. When Dedicated Search Beats MySQL

- ✅ MySQL `FULLTEXT` handles 10K–5M articles great with zero extra infra.
- ✅ For typo tolerance (fuzzy matching), synonyms, faceted aggregations & multi-million docs: use **Elasticsearch / Meilisearch / Typesense**!

### 8. Boolean Mode Doesn't Auto-Sort!

> [!NOTE]
> `IN NATURAL LANGUAGE MODE` sorts by relevance automatically, whereas **`IN BOOLEAN MODE` returns in PK/storage order** unless you add `ORDER BY MATCH(...) AGAINST(...) DESC`!

### 9. Common FULLTEXT Mistakes

- ❌ Creating `FULLTEXT(title)` then querying `MATCH(title, body)` → **Error #1191 (Can't find FULLTEXT index matching the column list)**!
- ❌ Leading wildcard `'*mysql'` inside Boolean mode (only trailing prefix `'mysql*'` works!).

### 10. Key Points

- ✅ Use InnoDB `FULLTEXT` instead of slow `LIKE '%term%'` scans.
- ✅ `MATCH(...)` column list must strictly match the index definition.
- ✅ Use `IN BOOLEAN MODE` for `+must -exclude *prefix "phrase"` logic.
- ✅ Watch `innodb_ft_min_token_size` (default 3) for short tech terms (`AI`, `Go`).

---

## Page 26 — JSON & Multi-Value Index

*Native JSON Storage, ->> Path Extraction, Modifying JSON & Indexing JSON Arrays*

> [!TIP]
> Never query raw JSON expressions directly in high-traffic WHERE clauses — index a VIRTUAL generated column or Multi-Valued Index!

### 1. Native Binary JSON Column

- Validates JSON syntax automatically on insert & stores optimized binary format (faster partial field reads than `TEXT`!).

**Create & Insert JSON:**

```sql
CREATE TABLE profiles (
  id INT PRIMARY KEY, prefs JSON
);
INSERT INTO profiles VALUES (
  1, JSON_OBJECT('theme', 'dark', 'tags', JSON_ARRAY('php', 'sql'))
);
```

### 2. Path Operators: -> vs ->>

- `->` (`JSON_EXTRACT`) keeps JSON quotes (`"dark"`).
- `->>` (`JSON_UNQUOTE(JSON_EXTRACT(...))`) unquotes cleanly to plain SQL string (`dark`)!

```sql
SELECT prefs->'$.theme', prefs->>'$.theme', prefs->>'$.tags[0]' FROM profiles;
```

**Output:**

```text
"dark" | dark | php
```

### 3. Modifying JSON Partially

| Function | Action |
|---|---|
| JSON_SET(j, p, v) | Insert OR overwrite existing key |
| JSON_INSERT(j, p, v) | Add ONLY if key missing |
| JSON_REPLACE(j, p, v) | Update ONLY if key already exists |
| JSON_REMOVE(j, p) | Delete key or array element |

**Partial Atomic Update:**

```sql
UPDATE profiles SET prefs = JSON_SET(prefs, '$.theme', 'light') WHERE id = 1;
```

### 4. Indexing JSON Scalar Fields (Generated Col)

- MySQL cannot create an index directly on `prefs` JSON blob, OR even better: add a **Virtual Generated Column** + B-Tree Index (MySQL 8 Functional Indexes also support `(CAST(prefs->>'$.city' AS CHAR(50)))`)!

**Zero-Extra-Disk Index on JSON Property:**

```sql
ALTER TABLE profiles
  ADD COLUMN theme VARCHAR(20) AS (prefs->>'$.theme') VIRTUAL,
  ADD INDEX idx_theme (theme);

-- Optimizer uses idx_theme automatically EVEN if querying prefs->>'$.theme' = 'dark'!
```

### 5. Checking JSON Contents

**Search Inside Arrays/Objects:**

```sql
-- Exact membership in array:
WHERE JSON_CONTAINS(prefs, '"sql"', '$.tags')
-- Check key exists:
WHERE JSON_CONTAINS_PATH(prefs, 'one', '$.theme')
```

### 6. Multi-Valued Indexes on JSON Arrays! [8.0.17+]

- Indexes EVERY element inside a JSON array (`['php', 'sql']` or `[10, 20]`) so `MEMBER OF` & `JSON_CONTAINS` hit B-Tree indexes directly!

**Fast Tag Array Filtering:**

```sql
ALTER TABLE profiles
  ADD INDEX idx_tags ((CAST(prefs->'$.tags' AS CHAR(20) ARRAY)));

SELECT * FROM profiles WHERE 'sql' MEMBER OF (prefs->'$.tags');
```

### 7. JSON Schema Validation [8.0.17+]

**Enforce JSON Shape in CHECK:**

```sql
CHECK (JSON_SCHEMA_VALID(
  '{"type":"object","required":["theme"]}',
  prefs
))
```

### 8. Compare JSON String vs Number Trap!

> [!NOTE]
> `JSON_CONTAINS(j, '10')` looks for number `10`, while `JSON_CONTAINS(j, '"10"')` looks for string `"10"`! Quote strings inside JSON literals!

### 9. Common JSON Mistakes

- ❌ Comparing `prefs->'$.theme' = 'dark'` (works weirdly or fails vs unquoted `prefs->>'$.theme' = 'dark'`).
- ❌ Over-stuffing relational entities/FKs inside giant JSON blobs (loses Foreign Keys & clean joins!).

### 10. Key Points

- ✅ Use `->>` to extract unquoted SQL text cleanly.
- ✅ MySQL 8 supports **partial in-place JSON updates** in InnoDB logs.
- ✅ Index frequent JSON attributes using `VIRTUAL` columns + B-Tree.
- ✅ Use Multi-Valued Indexes (`AS ... ARRAY`) + `MEMBER OF` for JSON arrays.

---

## Page 27 — JSON_TABLE & Aggregates

*Unnesting JSON Arrays to Rows with JSON_TABLE, JSON_ARRAYAGG & JSON_OBJECTAGG*

> [!TIP]
> JSON_TABLE() lets you JOIN a JSON payload array directly to relational tables for clean SQL filtering, sorting & grouping!

### 1. JSON_TABLE(): JSON → Relational Table!

- Converts a JSON document or array (`'$[*]'`) into real typed SQL rows + columns usable with `JOIN`, `GROUP BY`, `WHERE` & `SUM()`!

**Flatten Cart JSON Array Directly in SQL:**

```sql
SELECT jt.*
FROM JSON_TABLE(
  '[{"sku":"A1","qty":2},{"sku":"B9","qty":5}]',
  '$[*]' COLUMNS (
    row_idx FOR ORDINALITY,
    sku VARCHAR(10) PATH '$.sku',
    qty INT         PATH '$.qty' DEFAULT '0' ON EMPTY
  )
) AS jt;
```

### 2. JSON_TABLE Column Options

| Option | Role |
|---|---|
| FOR ORDINALITY | Auto-generates 1, 2, 3... index |
| PATH '$.x' | Extracts & casts field |
| EXISTS PATH '$.x' | Returns 1/0 boolean if present |
| NESTED PATH | Unnests inner sub-arrays too! |
| ON EMPTY / ERROR | Fallback value if missing/invalid |

### 3. Joining Table JSON Column via JSON_TABLE

**Aggregate Line Items Stored in orders.items JSON:**

```sql
SELECT o.id, SUM(jt.qty * p.price) AS computed_total
FROM orders o
CROSS JOIN JSON_TABLE(o.items, '$[*]' COLUMNS (
  prod_id INT PATH '$.id', qty INT PATH '$.qty'
)) AS jt
JOIN products p ON p.id = jt.prod_id
GROUP BY o.id;
```

### 4. Relational → JSON: JSON_ARRAYAGG

- Rolls multiple query rows into one clean JSON array per group!

```sql
SELECT dept, JSON_ARRAYAGG(name) AS members
FROM employees GROUP BY dept;
```

**Output:**

```text
Eng | ["Elena", "Farid"]
Sales | ["Gita", "Hari"]
```

### 5. Key-Value Map: JSON_OBJECTAGG

```sql
SELECT dept, JSON_OBJECTAGG(name, salary)
FROM employees GROUP BY dept;
```

**Output:**

```text
Eng | {"Elena":120,"Farid":95}
Sales | {"Gita":80,"Hari":80}
```

### 6. Inspection Helpers: JSON_TYPE / VALID

| Function | Returns |
|---|---|
| JSON_VALID('{"a":1}') | 1 (0 if malformed JSON) |
| JSON_TYPE(col) | 'OBJECT', 'ARRAY', 'STRING', 'INTEGER' |
| JSON_LENGTH(col) | Count of keys or array length |
| JSON_KEYS(col) | Top-level keys as JSON array |
| JSON_PRETTY(col) | Formatted indented multi-line text |

### 7. Returning Nested API Payloads From MySQL

**1-Query Nested Order + Items JSON:**

```sql
SELECT JSON_OBJECT(
  'id', c.id, 'name', c.name,
  'orders', COALESCE(JSON_ARRAYAGG(o.id), JSON_ARRAY())
) FROM customers c LEFT JOIN orders o ON o.cust_id=c.id
GROUP BY c.id;
```

### 8. Order Trap Inside JSON_ARRAYAGG()

> [!NOTE]
> Unlike `GROUP_CONCAT(name ORDER BY ...)`, MySQL's `JSON_ARRAYAGG(name)` does **NOT** accept `ORDER BY` inside the aggregate! Order rows inside a CTE/subquery first if order matters.

### 9. Common JSON_TABLE Mistakes

- ❌ Forgetting outer table alias `AS jt` after `JSON_TABLE(...)`.
- ❌ Ignoring `ON ERROR` / `ON EMPTY` causes null vs error surprises on optional keys.

### 10. Key Points

- ✅ `JSON_TABLE()` bridges NoSQL-style JSON arrays back into clean SQL joins.
- ✅ Use `JSON_ARRAYAGG` + `JSON_OBJECT` to build nested API JSON cleanly.
- ✅ Use `JSON_OBJECTAGG(k, v)` for dynamic key-value pivot maps.
- ✅ Validate untrusted payloads via `JSON_VALID()` or `JSON_SCHEMA_VALID()`.

---

## Page 28 — MySQL Views

*CREATE OR REPLACE VIEW, MERGE vs TEMPTABLE Algorithms & WITH CHECK OPTION*

> [!TIP]
> Prefer ALGORITHM=MERGE views so outer WHERE predicates merge directly onto indexed base tables!

### 1. Creating & Replacing Views

**Clean Reusable View:**

```sql
CREATE OR REPLACE VIEW active_vip AS
SELECT id, name, city FROM customers
WHERE tier = 'Gold';

SELECT * FROM active_vip WHERE city = 'Delhi';
```

### 2. MERGE vs TEMPTABLE View Algorithms

| Algorithm | How MySQL Executes Outer Query | Performance |
|---|---|---|
| MERGE (Default when valid) | Merges View SQL + Outer WHERE into ONE query! | Fast (uses base indexes!) |
| TEMPTABLE | Materializes ENTIRE view into temp table FIRST! | Slow on huge tables! |
| UNDEFINED | MySQL picks MERGE if possible, else TEMPTABLE | Auto-chosen cleanly |

- Features forcing `TEMPTABLE`: `GROUP BY`, `HAVING`, `DISTINCT`, `UNION`, `LIMIT`, aggregates, subqueries in `SELECT`, or `OVER()` windows.

### 3. Updatable Views & WITH CHECK OPTION

- Simple `MERGE` views allow `INSERT`/`UPDATE`/`DELETE`!
- Add **`WITH CHECK OPTION`** so users CANNOT insert/update a row that vanishes from the View's own `WHERE` filter!

**Guard Updatable View Boundary:**

```sql
CREATE OR REPLACE VIEW gold_customers AS
SELECT id, name, tier FROM customers WHERE tier = 'Gold'
WITH LOCAL CHECK OPTION;
-- UPDATE gold_customers SET tier = 'Silver' -> REJECTED (#1369)!
```

### 4. View Security: SQL SECURITY

- **`DEFINER` (Default):** Runs using creator's permissions (exposes restricted subset safely!).
- **`INVOKER`:** Checks caller's own table grants!

**Safe Public Slice:**

```sql
CREATE SQL SECURITY DEFINER VIEW public_staff
AS SELECT id, name, dept FROM employees;
```

### 5. Inspecting & Managing Views

**Admin Queries:**

```sql
SHOW FULL TABLES WHERE table_type = 'VIEW';
SHOW CREATE VIEW active_vip\G
DROP VIEW IF EXISTS active_vip;
```

### 6. No Native Materialized Views in MySQL!

- Unlike PostgreSQL/Oracle, MySQL does **not** have `CREATE MATERIALIZED VIEW`.
- **Workaround:** Create a summary table (`summary_daily`) updated atomically via `CREATE EVENT` + `RENAME TABLE` swap or triggers!

### 7. Broken Views After Column Rename

- Renaming or dropping a base table column invalidates dependent views — audit via `CHECK TABLE my_view;` cleanly during migrations!

### 8. View Parameter Limitation

> [!NOTE]
> Views cannot take arguments (`WHERE id = @p`) and cannot reference user `@variables` or `TEMP` tables in MySQL! Put parameterized filters in the outer `WHERE` or a Stored Procedure.

### 9. Common View Mistakes

- ❌ Using `TEMPTABLE` views (e.g. with `GROUP BY`) over 10M-row tables then adding `WHERE cust_id = 5` outside (computes ALL 10M rows before filtering `5`!).
- ❌ Leaving hardcoded `DEFINER = 'old_admin'@'%'` in production dumps (user deleted -> view crashes!).

### 10. Key Points

- ✅ Simple `MERGE` views carry near-zero overhead & inherit base indexes.
- ✅ Guard updatable views cleanly using `WITH CHECK OPTION`.
- ✅ Beware `DEFINER` accounts missing when restoring dumps across servers.
- ✅ Simulate Materialized Views via summary tables + Scheduled Events.

---

## Page 29 — Procedures & Routines

*DELIMITER //, IN/OUT Parameters, Control Flow, Handlers & Stored Functions*

> [!TIP]
> Always change CLI DELIMITER // before defining procedures so internal semicolons don't abort CREATE PROCEDURE early!

### 1. Why DELIMITER // Is Needed

- Inside `BEGIN ... END`, statements end with `;`. Changing CLI delimiter temporarily (`DELIMITER //`) lets MySQL read the entire procedure body as one unit, then `DELIMITER ;` restores normal mode!

### 2. Stored Procedure (IN & OUT Params)

**Create & Call Parameterized Procedure:**

```sql
DELIMITER //
CREATE PROCEDURE get_cust_spend(IN cid INT, OUT total_spent DECIMAL(10,2))
BEGIN
  SELECT COALESCE(SUM(total), 0) INTO total_spent
  FROM orders WHERE cust_id = cid;
END //
DELIMITER ;

CALL get_cust_spend(1, @spent); SELECT @spent;
```

### 3. Local Variables, IF & Loops

**Variables (DECLARE) & Procedural IF / WHILE:**

```sql
DELIMITER //
CREATE PROCEDURE bonus_loop()
BEGIN
  DECLARE v_i INT DEFAULT 1;
  WHILE v_i <= 3 DO
    IF v_i = 2 THEN SET v_i = v_i + 1; END IF;
    INSERT INTO log (msg) VALUES (CONCAT('Step ', v_i));
    SET v_i = v_i + 1;
  END WHILE;
END //
DELIMITER ;
```

### 4. Error Handlers & Transactions

- Auto-rollback cleanly on any SQL error inside a procedure:

**SQLEXCEPTION Rollback Handler:**

```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
  ROLLBACK;
  RESIGNAL;
END;
START TRANSACTION;
```

### 5. Stored Function (UDF) Inside SELECT

- Must declare **`DETERMINISTIC`** / `READS SQL DATA` when binary logging is enabled (MySQL 8 default!).

**Reusable Calc Function:**

```sql
DELIMITER //
CREATE FUNCTION add_tax(amt DECIMAL(10,2))
RETURNS DECIMAL(10,2) DETERMINISTIC
BEGIN
  RETURN ROUND(amt * 1.18, 2);
END //
DELIMITER ;
SELECT add_tax(100); -- 118.00
```

### 6. Managing Stored Routines

**List, Inspect & Drop:**

```sql
SHOW PROCEDURE STATUS WHERE Db = 'shop_db';
SHOW CREATE PROCEDURE get_cust_spend\G
DROP PROCEDURE IF EXISTS get_cust_spend;
```

### 7. Cursors (Row-by-Row When Needed)

- Declare `CURSOR FOR SELECT ...`, `DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;`, `OPEN`, `FETCH`, `CLOSE` — prefer set-based `UPDATE`/`INSERT SELECT` 99% faster!

### 8. DECLARE Strict Ordering Rule!

> [!NOTE]
> Inside `BEGIN ... END`, ALL **`DECLARE` variables** MUST come FIRST, THEN `CURSOR`s, THEN `HANDLER`s — BEFORE any executable SQL (`SET`/`SELECT`)!

### 9. Common Routine Mistakes

- ❌ Omitting `DETERMINISTIC` / `NO SQL` in Functions throws **`Error #1418`** when binlog is active.
- ❌ Naming local `DECLARE id INT;` identically to table column `WHERE id = id` (ambiguous! Prefix locals `v_id` & params `p_id`!).

### 10. Key Points

- ✅ Always wrap procedures in `DELIMITER // ... END // DELIMITER ;`.
- ✅ Prefix parameter (`p_`) and local (`v_`) names to avoid column collisions.
- ✅ Prefer set-based `UPDATE`/`INSERT` queries over slow procedural cursors.
- ✅ Add `DECLARE EXIT HANDLER FOR SQLEXCEPTION` around multi-step writes.

---

## Page 30 — Triggers & Events

*BEFORE/AFTER Triggers, OLD vs NEW, SIGNAL Validation & CREATE EVENT Cron*

> [!TIP]
> MySQL's built-in Event Scheduler acts like an in-DB cron job (ON SCHEDULE EVERY 1 DAY) for cleanup & summary jobs!

### 1. Trigger Anatomy & Timing

- Executes per row (`FOR EACH ROW`) on `INSERT`, `UPDATE`, or `DELETE`.
- **`BEFORE`:** Can mutate `SET NEW.col = ...` OR abort via `SIGNAL SQLSTATE`!
- **`AFTER`:** Cannot edit `NEW` (row already saved); great for audit tables!

```mermaid
flowchart LR
    N0["DML Row"] --> N1["BEFORE — Edit NEW / Guard"]
    N1 --> N2["InnoDB — Row Saved"]
    N2 --> N3["AFTER — Write Audit"]
```

### 2. BEFORE INSERT & Audit AFTER UPDATE

**Normalize Email + Log Price Changes:**

```sql
DELIMITER //
CREATE TRIGGER bi_users_email BEFORE INSERT ON customers
FOR EACH ROW BEGIN
  SET NEW.name = TRIM(NEW.name);
END //

CREATE TRIGGER au_prod_price AFTER UPDATE ON products
FOR EACH ROW BEGIN
  IF OLD.price <> NEW.price THEN
    INSERT INTO price_audit (prod_id, old_p, new_p) VALUES (NEW.id, OLD.price, NEW.price);
  END IF;
END //
DELIMITER ;
```

### 3. Validation Guard With SIGNAL

- Raise custom error #45000 (`SIGNAL SQLSTATE '45000'`) to reject invalid business rules cleanly!

**Abort Bad Withdraw:**

```sql
IF NEW.balance < 0 THEN
  SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'Insufficient balance!';
END IF;
```

### 4. MySQL Event Scheduler (DB Cron Jobs!)

- Run recurring SQL maintenance (purge expired tokens, rebuild daily stats) inside MySQL automatically!
- First verify scheduler is running (`ON` by default in MySQL 8!): `SET GLOBAL event_scheduler = ON;`.

**Daily Midnight Cleanup Job:**

```sql
CREATE EVENT IF NOT EXISTS ev_purge_sessions
ON SCHEDULE EVERY 1 DAY STARTS '2026-12-13 02:00:00'
DO
  DELETE FROM user_sessions WHERE expires_at < NOW() LIMIT 10000;
```

### 5. One-Time Events & Event Management

**One-Shot Delayed Task:**

```sql
CREATE EVENT ev_promo_end
ON SCHEDULE AT '2027-01-01 00:00:00'
ON COMPLETION NOT PRESERVE
DO UPDATE coupons SET active = 0;

SHOW EVENTS; DROP EVENT IF EXISTS ev_promo_end;
```

### 6. Trigger Limitations Inside MySQL!

- ❌ **Error #1442:** A trigger CANNOT modify (`INSERT`/`UPDATE`/`DELETE`) the SAME table that fired it!
- ❌ Triggers cannot run `START TRANSACTION` / `COMMIT` / `ROLLBACK` directly.
- ❌ **`TRUNCATE TABLE`** & `DROP` do **NOT** fire `DELETE` triggers!

### 7. Inspecting Triggers Cleanly

**List & Drop Triggers:**

```sql
SHOW TRIGGERS LIKE 'products'\G
DROP TRIGGER IF EXISTS au_prod_price;
```

### 8. Common Trigger & Event Mistakes

- ❌ Putting `SET NEW.col = ...` inside an **`AFTER`** trigger (triggers Error #1362 — must use `BEFORE`!).
- ❌ Note: Replicas have `event_scheduler = SLAVESIDE_DISABLED` automatically so events don't run twice in replication!

### 9. Key Points

- ✅ Use `BEFORE` triggers for `NEW` cleanup & `SIGNAL` guards.
- ✅ Use `AFTER` triggers cleanly for audit log tables.
- ✅ Enable `event_scheduler = ON` for recurring in-DB cleanup jobs.
- ✅ Document triggers clearly — invisible trigger side-effects confuse debugging!

---

## Page 31 — InnoDB & Clustered PK

*Clustered Index B+Tree, Secondary Index PK Lookups, Buffer Pool & Page Splits*

> [!TIP]
> Because InnoDB stores EVERY row inside the Primary Key B+Tree and embeds PK in EVERY secondary index, keep your PK short & monotonic!

### 1. Clustered Index (Table IS the PK B+Tree!)

- Unlike Postgres/MyISAM heap tables, InnoDB stores actual table row data **directly inside the Primary Key B+Tree leaf pages**!
- **Every InnoDB table MUST have a Clustered Index** (Explicit PK → First `UNIQUE NOT NULL` → Hidden 6-byte `DB_ROW_ID`!).

```mermaid
flowchart LR
    N0["PK B+Tree Lookup — WHERE id = 42"] --> N1["Leaf Page — Holds Full Row!"]
    N1 --> N2["Single Lookup! — Zero Extra Hop"]
```

### 2. InnoDB Page Size (16 KB)

- InnoDB reads/writes 16 KB pages.
- Random UUIDs fill pages unsorted (`50%` full + constant page splits!).
- Sequential `AUTO_INCREMENT` / `UUIDv7` appends smoothly right at the end!

### 3. How Secondary Indexes Work (Double Lookup!)

- InnoDB Secondary Indexes (`INDEX (email)`) do **NOT** store a disk row pointer — they store **`(email, PRIMARY KEY)`**!
- Finding `WHERE email = 'ada@x.com'` walks: **Secondary B+Tree (`email -> id=1`) → Clustered PK B+Tree (`id=1 -> row`)**!

```mermaid
flowchart LR
    N0["WHERE email=?"] --> N1["idx_email B+Tree — Finds PK id=1"]
    N1 --> N2["Clustered PK Tree — Finds Full Row"]
```

### 4. Covering Index Free Bonus!

- ✅ Because PK is ALWAYS embedded inside every secondary index leaf automatically, `SELECT id FROM users WHERE email = 'a@b.com'` answers 100% from `idx_email` (**Using index**, zero PK hop!)!

### 5. InnoDB Buffer Pool & Change Buffer

- **Buffer Pool (`innodb_buffer_pool_size`):** Giant RAM cache holding hot table/index 16 KB pages (aim `> 99%` hit rate!).
- **Change Buffer:** Buffers non-unique secondary index inserts in RAM and merges in batches!

### 6. Redo Log & Doublewrite Buffer (Crash Safety)

- **Redo Log (`WAL`):** Sequential crash recovery log committed fast before dirty 16KB pages flush.
- **Undo Log:** Powers `ROLLBACK` AND `MVCC` snapshot reads.
- **Doublewrite Buffer:** Prevents torn half-written 16KB pages on sudden power loss!

### 7. Table Fragmentation & OPTIMIZE TABLE

- Massive historical deletes leave empty sparse 16KB pages; `OPTIMIZE TABLE tbl` (`ALTER TABLE tbl ENGINE=InnoDB`) rebuilds tightly cleanly!

### 8. Why Huge CHAR(36) UUID PKs Hurt InnoDB

- If PK = `VARCHAR(64)` and you have 5 secondary indexes, those 64 bytes repeat **6 TIMES** per row + random inserts thrash Buffer Pool RAM!

### 9. Common InnoDB Design Mistakes

- ❌ Creating a table without an explicit `PRIMARY KEY` (hidden `ROW_ID` breaks group replication & prevents clean chunking!).
- ❌ Leaving `innodb_buffer_pool_size` at tiny `128M` default on an 8GB+ production DB server!

### 10. Key Points

- ✅ Always declare an explicit sequential narrow `PRIMARY KEY` (`BIGINT UNSIGNED`).
- ✅ Secondary indexes store the PK at leaf level (`2` lookups unless covered!).
- ✅ Size `innodb_buffer_pool_size` to fit your active hot working set in RAM.
- ✅ Lookups directly by `PRIMARY KEY` are the single fastest access path in InnoDB.

---

## Page 32 — MySQL 8 Indexes

*Composite Leftmost Prefix, Descending Indexes, Functional Expressions & Invisible*

> [!TIP]
> Test dropping an unused index risk-free in production by setting ALTER INDEX ... INVISIBLE first before DROP!

### 1. Composite Index Leftmost Prefix Rule

**Index on (tenant_id, status, created_at):**

```sql
CREATE INDEX idx_t_st_dt ON orders (tenant_id, status, created_at DESC);
```

| Predicate | Uses Index? | Reason |
|---|---|---|
| WHERE tenant_id = 5 | Yes | Leftmost prefix match |
| WHERE tenant_id = 5 AND status = 'paid' | Yes (Tight!) | 2 leftmost equality cols |
| WHERE tenant_id = 5 ORDER BY created_at DESC | Skip status -> filesort! | Skipped middle col status! |
| WHERE status = 'paid' | No (ALL scan!) | Skipped leftmost tenant_id! |

### 2. Prefix Index on Long Strings

- Index just the first `N` characters of long `VARCHAR`/`TEXT` URLs cleanly:

**Compact Prefix Index:**

```sql
CREATE INDEX idx_url ON links (url(32));
```

> [!NOTE]
> Note: Prefix indexes CANNOT satisfy `ORDER BY` or `Covering Index`!

### 3. Native Descending Indexes [MySQL 8.0+]

- MySQL 5.7 ignored `DESC` in indexes! MySQL **8.0+** genuinely stores descending keys so mixed-direction sorts `ORDER BY a ASC, b DESC` use ZERO filesort!

**Mixed Direction Sort Index:**

```sql
CREATE INDEX idx_mix ON orders (cust_id ASC, total DESC);
```

### 4. Functional / Expression Indexes [8.0.13+]

- Index computed expressions directly using double parentheses `((expr))`!

**Index Month or Lowercase Email:**

```sql
ALTER TABLE orders
  ADD INDEX idx_month ((MONTH(order_date)));
-- Speeds: WHERE MONTH(order_date) = 10!
```

### 5. Invisible Indexes [Safe Drop Testing!]

- Hides an index from the Optimizer WITHOUT deleting its B-Tree — instant 1ms rollback if latency spikes!

**Safe Deprecation Test:**

```sql
ALTER TABLE orders ALTER INDEX idx_old INVISIBLE;
-- Monitor 48h, then DROP or set VISIBLE!
```

### 6. Index Skip Scan [MySQL 8.0.13+!]

- If the leftmost col (`gender`) has very few distinct values (`2–5`), MySQL 8 can sometimes skip-scan `INDEX(gender, age)` for `WHERE age > 30`!

### 7. Inspecting Indexes & Cardinality

**Find Redundant or Unused Indexes:**

```sql
SHOW INDEX FROM orders;
ANALYZE TABLE orders; -- Recompute cardinality stats
SELECT * FROM sys.schema_unused_indexes;
SELECT * FROM sys.schema_redundant_indexes;
```

### 8. Covering Index Speed (Using index)

- Design composite index `(cust_id, order_date, total)` so `SELECT order_date, total WHERE cust_id = 5` never reads the table!

### 9. Common Index Mistakes

- ❌ Adding `(a)` separately when `(a, b)` already exists (`sys.schema_redundant_indexes` catches these!).
- ❌ Putting range `date > ...` BEFORE equality `status = ...` (always **Equality FIRST, Range/Sort LAST**!).

### 10. Key Points

- ✅ Remember **EQ → SORT → RANGE** order for composite B-Tree keys.
- ✅ Use **Mixed `ASC/DESC`** & **Functional `((...))`** indexes in MySQL 8.
- ✅ Audit dead indexes cleanly via `sys.schema_unused_indexes`.
- ✅ Flip indexes `INVISIBLE` before ever running `DROP INDEX` in prod.

---

## Page 33 — EXPLAIN & ANALYZE

*Reading EXPLAIN Columns, Access Types (const -> ALL), Extra Flags & EXPLAIN ANALYZE*

> [!TIP]
> EXPLAIN estimates rows via stats; EXPLAIN ANALYZE [8.0.18+] ACTUALLY runs the query and prints real ms timings!

### 1. Three EXPLAIN Formats in MySQL 8

| Command | Output |
|---|---|
| EXPLAIN SELECT ... | Compact summary grid |
| EXPLAIN FORMAT=TREE ... | Nested iterator pipeline (8.0.16+) |
| EXPLAIN ANALYZE SELECT ... | Actual runtime ms & loops! (8.0.18+) |

### 2. EXPLAIN Access type Hierarchy (Best -> Worst)

| type Value | Speed | Meaning |
|---|---|---|
| system / const | Fastest (<1ms) | Matches 0 or 1 row via PK/UNIQUE constant lookup |
| eq_ref | Ultra Fast | 1 row per outer row via JOIN on PK/UNIQUE |
| ref | Fast | Multiple matching rows via non-unique B-Tree index |
| range | Good | Index slice (BETWEEN, >, <, IN, LIKE 'abc%') |
| index | Slow | Full scan of ENTIRE index tree leaf pages |
| ALL | Slowest! FIX! | Full Table Scan of every row on disk! |

### 3. Critical EXPLAIN Columns Explained

| Column | What to Check |
|---|---|
| possible_keys | Candidate indexes MySQL considered |
| key & key_len | Exact index chosen + bytes used (check prefix cols!) |
| rows & filtered | Estimated rows scanned & % surviving non-index WHERE |
| Extra | Crucial execution notes (`Using index`, `filesort`...) |

### 4. Decoding key_len Multi-Col Usage!

- On `INDEX (int_col, varchar_col)`: if `key_len = 4`, MySQL ONLY used `int_col`! Checking `key_len` proves how many composite columns actually engaged!

### 5. Decoding the Extra Column Flags

| Extra Flag | Good/Bad | Meaning & Fix |
|---|---|---|
| Using index | GREAT! | Covering Index! Zero main table reads! |
| Using index condition | GOOD | ICP pushes WHERE filtering down into InnoDB |
| Using where | Normal | Applies WHERE filter after reading rows |
| Using temporary | Watch! | Built internal temp table (GROUP BY / DISTINCT) |
| Using filesort | Watch! | Extra sort pass needed (add index matching ORDER BY!) |

### 6. EXPLAIN ANALYZE Sample Output

**Terminal — EXPLAIN ANALYZE Tree:**

```bash
-> Filter: (orders.total > 200) (cost=1.2 rows=2)
   (actual time=0.04..0.09 rows=2 loops=1)
   -> Table scan on orders (actual time=0.03..0.06 rows=4)
```

### 7. EXPLAIN FOR CONNECTION `<id>`

- Inspect the live execution plan of a slow running query currently visible in `SHOW PROCESSLIST` without restarting it!

### 8. Common EXPLAIN Misreads

- ❌ Seeing `type: ALL` on a 12-row lookup table and panicking (table scans are genuinely faster than B-Tree hops under ~200 rows!).
- ❌ Note: **`EXPLAIN ANALYZE` ACTUALLY EXECUTES DML!** Don't run `EXPLAIN ANALYZE DELETE ...` live without wrapping inside `BEGIN; ... ROLLBACK;`!

### 9. Key Points

- ✅ Aim for `const`, `eq_ref`, `ref`, or tight `range` on big tables.
- ✅ `Extra: Using index` is the gold-standard Covering Index scan.
- ✅ Eliminate `Using temporary` + `Using filesort` via sorted composite keys.
- ✅ Wrap `EXPLAIN ANALYZE UPDATE/DELETE` inside a rolled-back TX!

---

## Page 34 — Slow Log & Tuning

*Slow Query Log, mysqldumpslow, Buffer Pool Hit Rate & Top Optimizations*

> [!TIP]
> Enable slow_query_log with long_query_time = 0.2..0.5 in production — inspect top cumulative offenders first!

### 1. Enabling the Slow Query Log

**Dynamic Setup (No Restart Needed):**

```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 0.5; -- 500ms threshold
SET GLOBAL log_slow_extra = 'ON'; -- Rows examined + errno
```

> [!NOTE]
> Reconnect client sessions or wait for new pool conns to pick up `long_query_time`!

### 2. Analyzing Slow Logs: mysqldumpslow

**Terminal — Find Top Cumulative Time Queries:**

```bash
$ mysqldumpslow -s t -t 10 /var/log/mysql/mysql-slow.log
# Flags: -s t (sort by total time), -s c (count), -s l (lock time)
# Pro industry analyzer: pt-query-digest mysql-slow.log
```

- Always optimize queries by **Total Time = Count × Avg Time** — a `20ms` query running 50,000x/min hurts more than a 2s report running once a day!

### 3. Checking InnoDB Buffer Pool Efficiency

**Monitor RAM Hit Rate (Target > 99%!):**

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';
-- Hit Rate = 1 - (Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests)
-- Or one clean view in MySQL 8 sys schema:
SELECT * FROM sys.innodb_buffer_stats_by_schema;
```

### 4. Using the sys Schema Shortcuts

| sys View | Reveals Immediately |
|---|---|
| sys.statements_with_full_table_scans | Queries scanning full tables! |
| sys.statements_with_sorting | Queries doing heavy filesorts |
| sys.innodb_lock_waits | Who is blocking whom right now! |

### 5. Top 6 Instant MySQL Speed Fixes

| Bottleneck Pattern | Slow Version | Fast MySQL 8 Rewrite |
|---|---|---|
| 1. Function on Indexed Col | WHERE DATE(created_at) = '2026-12-12' | WHERE created_at >= '2026-12-12' AND created_at < '2026-12-13' |
| 2. Deep OFFSET Pagination | LIMIT 20 OFFSET 500000 | WHERE id > 500000 ORDER BY id LIMIT 20 (Keyset Seek!) |
| 3. Unindexed Subquery/N+1 | 200 separate SELECT per user loop | Single JOIN or WHERE user_id IN (...) |
| 4. Wildcard Leading Search | WHERE name LIKE '%book%' | InnoDB FULLTEXT MATCH(name) AGAINST('+book' IN BOOLEAN MODE) |
| 5. Lazy COUNT(*) Existence | if COUNT(*) > 0 | EXISTS (...) or SELECT 1 FROM ... LIMIT 1 |
| 6. Late Row Lookup OFFSET | ORDER BY date LIMIT 20 OFFSET 50000 | Deferred Join: JOIN (SELECT id FROM tbl ORDER BY date LIMIT 20 OFFSET 50000) sub USING(id) |

### 6. Deferred Join Optimization Magic!

- Even when forced to use `OFFSET`, paginate ONLY compact PK `id`s inside the covering index subquery, then `JOIN` full row columns ONCE for the final 20 rows!

### 7. Common Tuning Mistakes

- ❌ Turning on `general_log = ON` in high-traffic prod (huge I/O bottleneck logging every query!).
- ❌ Leaving `log_queries_not_using_indexes = ON` without throttling fills disk fast!

### 8. Key Points

- ✅ Monitor `slow_query_log` + `sys` schema views continuously.
- ✅ Focus on **Total Cumulative Time** (`frequency * latency`).
- ✅ Use **Deferred Join** or **Keyset Pagination** for deep feeds.
- ✅ Keep hot working set cached inside `innodb_buffer_pool_size`.

---

## Page 35 — InnoDB Locks & ACID

*REPEATABLE READ Default, Next-Key Gap Locks, SKIP LOCKED, NOWAIT & Deadlocks*

> [!TIP]
> Use FOR UPDATE SKIP LOCKED in MySQL 8 to build blazing-fast concurrent job queues cleanly right inside InnoDB!

### 1. InnoDB ACID Transactions

**Explicit Transaction Block:**

```sql
START TRANSACTION;
  UPDATE accts SET bal = bal - 100 WHERE id = 1;
  UPDATE accts SET bal = bal + 100 WHERE id = 2;
COMMIT; -- Or ROLLBACK; on error
```

- Note: Remember DDL (`CREATE`/`ALTER`/`DROP`/`TRUNCATE`) implicitly **COMMITS** active MySQL transactions!

### 2. REPEATABLE READ + Gap & Next-Key Locks

- InnoDB defaults to **`REPEATABLE READ`** isolation.
- Consistent plain `SELECT` reads a lock-free **MVCC Snapshot** (readers never block writers!).
- Locking reads (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`) use **Record Locks** + **Gap Locks** (= **Next-Key Locks**) preventing **Phantom Reads** — which can lock nearby gaps if your `WHERE` misses an index!

### 3. Shared vs Exclusive Locks

| Lock Clause (8.0+) | Allows Other... |
|---|---|
| FOR SHARE (old LOCK IN SHARE MODE) | Reads & FOR SHARE (blocks writes) |
| FOR UPDATE | MVCC plain reads ONLY (blocks FOR UPDATE/DML) |

### 4. NOWAIT & SKIP LOCKED [MySQL 8.0+!]

- **`NOWAIT`:** Fail immediately with Error #3572 instead of hanging 50s if row is locked!
- **`SKIP LOCKED`:** Skip rows locked by other workers — builds lock-free multi-worker DB job queues in 5 lines!

**Zero-Contention Job Queue Worker:**

```sql
START TRANSACTION;
SELECT id, payload FROM jobs WHERE status = 'queued'
ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
-- Mark running & COMMIT! Other workers grab next free job immediately!
```

### 5. Deadlocks & SHOW ENGINE INNODB STATUS

- When TX1 & TX2 wait on each other circularly, InnoDB detects immediately and rolls back the smaller TX (**Error #1213 Deadlock found**) — app code should **retry TX** 1–3x!

**Inspect Last Deadlock & Active Locks:**

```sql
SHOW ENGINE INNODB STATUS\G  -- Look under LATEST DETECTED DEADLOCK!
SELECT * FROM performance_schema.data_locks;
SELECT * FROM sys.innodb_lock_waits;
```

### 6. Why Unindexed UPDATE Locks Whole Table!

> [!NOTE]
> Under InnoDB `REPEATABLE READ`, `UPDATE orders SET x=1 WHERE non_indexed_col = 5` scans and **NEXT-KEY LOCKS EVERY ROW** in the table!! Always index `UPDATE`/`DELETE` predicates!

### 7. Lock Timeout (innodb_lock_wait_timeout)

- Default wait before Error #1205 (`Lock wait timeout exceeded`): **50 seconds** (`SET SESSION innodb_lock_wait_timeout = 5;`).

### 8. Common Locking Mistakes

- ❌ Assuming plain `SELECT ...` locks rows against concurrent `UPDATE`s (`SELECT ... FOR UPDATE` is required!).
- ❌ Locking rows in inconsistent PK order across requests (causes #1213 deadlocks).

### 9. Key Points

- ✅ MVCC snapshots let plain reads stay non-blocking in InnoDB.
- ✅ Use `FOR UPDATE SKIP LOCKED` for worker queues; `NOWAIT` to fail fast.
- ✅ Always index `UPDATE`/`DELETE` `WHERE` clauses to avoid full-table gap locks.
- ✅ Diagnose lock stalls cleanly via `sys.innodb_lock_waits` & `SHOW ENGINE INNODB STATUS\G`.

---

## Page 36 — Table Partitioning

*RANGE, LIST & HASH Partitions, Partition Pruning & Instant Data Archival*

> [!TIP]
> Partitioning's biggest win is instant zero-lock archival (ALTER TABLE logs DROP PARTITION p2024) instead of massive DELETEs!

### 1. What is MySQL Partitioning?

- Splits one logical giant table (100M+ rows) across multiple smaller physical sub-tables (`.ibd` files) by rule while keeping queries unified!

```mermaid
flowchart TD
    P["logs (Logical)"] --> C0["p2025"]
    P --> C1["p2026"]
    P --> C2["p_future"]
```

### 2. RANGE Partitioning (Time-Series Logs)

**Partition Yearly Logs cleanly:**

```sql
CREATE TABLE logs (
  id BIGINT NOT NULL,
  created_at DATE NOT NULL,
  msg TEXT,
  PRIMARY KEY (id, created_at) -- Partition col MUST be inside EVERY unique/PK!
) PARTITION BY RANGE (YEAR(created_at)) (
  PARTITION p2025 VALUES LESS THAN (2026),
  PARTITION p2026 VALUES LESS THAN (2027),
  PARTITION p_max VALUES LESS THAN MAXVALUE
);
```

### 3. LIST & HASH Partitioning

**LIST (Explicit Regions):**

```sql
PARTITION BY LIST (region_id) (
  PARTITION p_eu VALUES IN (1, 2),
  PARTITION p_us VALUES IN (3, 4)
);
```

**HASH (Even Spread Across N):**

```sql
PARTITION BY HASH(tenant_id) PARTITIONS 8;
```

### 4. Partition Pruning (Verify in EXPLAIN!)

- When `WHERE created_at BETWEEN '2026-01-01' AND '2026-12-31'` matches `p2026`, MySQL skips scanning `p2025` completely!
- Verify `partitions: p2026` inside `EXPLAIN SELECT ...`!

### 5. Instant Data Retention: DROP / TRUNCATE

**Delete 50M Old Rows in Milliseconds:**

```sql
-- Instant unlink! Zero undo log bloat:
ALTER TABLE logs DROP PARTITION p2025;

-- Split p_max safely before dropping:
ALTER TABLE logs REORGANIZE PARTITION p_max INTO (
  PARTITION p2027 VALUES LESS THAN (2028),
  PARTITION p_max VALUES LESS THAN MAXVALUE
);
```

### 6. Strict Partitioning Constraints!

- ❌ **PK / UNIQUE Rule (#1503):** Every column used in `PARTITION BY (...)` MUST be part of **EVERY `PRIMARY KEY` and `UNIQUE` index** on the table!
- ❌ **No Foreign Keys (#1506):** InnoDB tables with partitions **CANNOT have Foreign Keys** (neither outgoing FKs nor incoming child FKs)!
- ❌ **Partition Limit:** Max `8,192` partitions per table.

### 7. RANGE COLUMNS (Direct DATE Support)

**Cleaner Without YEAR() Function:**

```sql
PARTITION BY RANGE COLUMNS (created_at) (
  PARTITION p2026_11 VALUES LESS THAN ('2026-12-01'),
  PARTITION p2026_12 VALUES LESS THAN ('2027-01-01')
);
```

### 8. Inspecting Partition Sizes

**Check Row Counts Per Partition:**

```sql
SELECT partition_name, table_rows
FROM information_schema.partitions
WHERE table_name = 'logs';
```

### 9. When NOT to Partition

- ❌ Under ~10M rows: simple well-indexed InnoDB tables are FASTER than partitioning (queries without partition key scan ALL partitions!).

### 10. Key Points

- ✅ Partitioning excels at time-series archival (`DROP PARTITION`).
- ✅ Include partition column inside `PRIMARY KEY (id, created_at)`.
- ✅ Use `RANGE COLUMNS(created_at)` for clean direct `DATE` pruning.
- ✅ Verify partition pruning via `EXPLAIN SELECT` (`partitions` column).

---

## Page 37 — Users & Privileges

*Host-Scoped Accounts, caching_sha2_password, MySQL 8 Roles & GRANT/REVOKE*

> [!TIP]
> Always create scoped app accounts like 'app'@'10.0.%' instead of granting ALL ON *.* TO 'root'@'%'!

### 1. Account Identity = 'user'@'host'!

- In MySQL, `'app'@'localhost'` and `'app'@'%'` are **TWO COMPLETELY DIFFERENT USERS** with separate passwords & grants!
- `%` matches any TCP host (EXCEPT `localhost` Unix socket if explicit `'user'@'localhost'` exists!).

### 2. Creating Users & Scoped Privileges

**Create Least-Privilege Web App User:**

```sql
CREATE USER IF NOT EXISTS 'shop_app'@'127.0.0.1'
  IDENTIFIED BY 'Strong#Pass99!';

GRANT SELECT, INSERT, UPDATE, DELETE ON shop_db.* TO 'shop_app'@'127.0.0.1';
SHOW GRANTS FOR 'shop_app'@'127.0.0.1';
```

### 3. Auth Plugins: caching_sha2_password

| Plugin | Version | Security / Client Note |
|---|---|---|
| caching_sha2_password | MySQL 8.0+ / 8.4 Default! | SHA-256 fast cached (needs TLS or RSA) |
| mysql_native_password | Deprecated 8.0 / Removed 8.4+ | Weak SHA-1 legacy compat only |

> [!NOTE]
> Modern PHP 8+, PyMySQL/mysql-connector & Node `mysql2` all support `caching_sha2_password` natively!

### 4. Role-Based Access Control [MySQL 8.0+!]

- Group privileges into reusable **Roles**, assign to staff, and activate cleanly via `SET DEFAULT ROLE`!

**Manage Team Permissions via Roles:**

```sql
CREATE ROLE IF NOT EXISTS 'ro_analyst';
GRANT SELECT ON shop_db.* TO 'ro_analyst';
GRANT 'ro_analyst' TO 'ada'@'%', 'bob'@'%';
SET DEFAULT ROLE ALL TO 'ada'@'%', 'bob'@'%';
```

### 5. Changing Passwords & Locking Users

**Password Update & Account Lock:**

```sql
ALTER USER 'shop_app'@'127.0.0.1'
  IDENTIFIED BY 'New#Strong99!';
ALTER USER 'old_dev'@'%' ACCOUNT LOCK;
DROP USER IF EXISTS 'old_dev'@'%';
```

### 6. REVOKE & FLUSH PRIVILEGES Truth

**Remove Access Cleanly:**

```sql
REVOKE DELETE ON shop_db.* FROM 'shop_app'@'127.0.0.1';
```

- Note: `GRANT`, `REVOKE`, `CREATE USER` auto-reload immediately — `FLUSH PRIVILEGES` is ONLY needed if manually editing `mysql.*` grant tables (never do that!).

### 7. Password Expiry & Failed-Login Lock (8.0+)

**Brute-Force Protection:**

```sql
ALTER USER 'admin'@'%'
  FAILED_LOGIN_ATTEMPTS 5 PASSWORD_LOCK_TIME 2;
```

### 8. Checking Users Safely

**List All Users & Plugins:**

```sql
SELECT user, host, plugin, account_locked FROM mysql.user;
```

### 9. Common Privilege Mistakes

- ❌ In MySQL 8+, `GRANT ALL ON *.* TO 'newuser'@'%' IDENTIFIED BY 'pw'` is a Syntax Error — `CREATE USER` MUST come separately from `GRANT`!
- ❌ Forgetting `SET DEFAULT ROLE ALL TO ...` leaves new roles inactive on login!

### 10. Key Points

- ✅ Create separate **app runtime** (DML only) vs **migration** (DDL) users.
- ✅ Use `CREATE USER` separately from `GRANT` in MySQL 8+.
- ✅ Adopt MySQL 8 Roles + `SET DEFAULT ROLE ALL` for team accounts.
- ✅ Restrict host IPs (`127.0.0.1` / private VPC CIDR) instead of wide `%`.

---

## Page 38 — Security & Hardening

*TLS/SSL Connections, bind-address, local_infile, Audit & SQLi Defense*

> [!TIP]
> Bind MySQL to 127.0.0.1 (or private VPC subnet) and enforce REQUIRE X509/SSL on remote connections!

### 1. Network Binding (bind-address)

- NEVER expose port `3306` directly to public internet `0.0.0.0` without VPC firewall rules!

**my.cnf Local / Private Binding:**

```ini
[mysqld]
bind-address = 127.0.0.1
# Or private LAN IP only: 10.0.1.50
```

### 2. Enforcing Encrypted TLS / SSL Connections

- MySQL 8 enables TLS automatically (`require_secure_transport` enforces encrypted connections server-wide!).

**Require SSL Per Account & Verify Active Cipher:**

```sql
ALTER USER 'remote_app'@'10.0.%' REQUIRE SSL;
SHOW STATUS LIKE 'Ssl_cipher'; -- Empty if unencrypted!
```

### 3. Disable Dangerous File Privileges

**Block Client File Reads & Restrict Exports:**

```ini
[mysqld]
local_infile = OFF
secure_file_priv = /var/lib/mysql-files
```

- Never grant `FILE` or `SUPER`/`SYSTEM_USER` privileges to web application accounts!

### 4. Safe CLI Credentials: ~/.my.cnf

- Avoid leaking passwords via `ps aux` (`-pSecret`) in cron backup scripts — use a `chmod 600` config file or `mysql_config_editor` encrypted `.mylogin.cnf`!

**~/.my.cnf (chmod 600):**

```ini
[client]
user=backup_ro
password=StrongBackupPass
```

### 5. Defending SQL Injection (Prepared Ops)

- ✅ Always use **real native prepared statements** (`PDO::ATTR_EMULATE_PREPARES => false` in PHP, parameterized placeholders in Python/Node)!
- ✅ Whitelist dynamic column names (`ORDER BY`) in app code.

### 6. InnoDB Tablespace Encryption at Rest

- Encrypt physical `.ibd` files on disk using keyring plugins (`ENCRYPTION='Y'`) + encrypted cloud volumes (AWS EBS/RDS KMS) so stolen disks are unreadable!

**Encrypted Table:**

```sql
CREATE TABLE secrets (id INT PRIMARY KEY, data TEXT) ENCRYPTION='Y';
```

### 7. Password Validation Component

**Verify Server Security Rules:**

```sql
INSTALL COMPONENT 'file://component_validate_password';
SHOW VARIABLES LIKE 'validate_password%';
```

### 8. MySQL Hardening Top 5 Checklist

1. Run `mysql_secure_installation` after install.
2. Restrict port `3306` firewall / `bind-address`.
3. Set `local_infile = OFF` & `require_secure_transport = ON`.
4. Grant app accounts ONLY `SELECT/INSERT/UPDATE/DELETE` on 1 DB.
5. Keep OS & MySQL 8.4 LTS patched!

### 9. Avoid Storing App Passwords Reversible!

> [!NOTE]
> Store `VARCHAR(255)` hashes from `bcrypt`/`Argon2id` computed in app code — NEVER pass raw passwords to `INSERT INTO users VALUES (MD5(?))`!

### 10. Common Security Mistakes

- ❌ Putting `MYSQL_PWD` in environment or `-pPass` flags in CI logs.
- ❌ Granting `'admin'@'%'` WITH GRANT OPTION across all schemas.

### 11. Key Points

- ✅ Enforce TLS/SSL in transit & disk encryption at rest.
- ✅ Never expose `3306` directly to public internet IPs.
- ✅ Store cron credentials safely via `mysql_config_editor` / `0600 .my.cnf`.
- ✅ Use Prepared Statements 100% of the time.

---

## Page 39 — Backup & Recovery

*mysqldump --single-transaction, MySQL Shell Parallel Dumps, Restore & PITR*

> [!TIP]
> ALWAYS include --single-transaction when running mysqldump on InnoDB — gives consistent snapshot WITH ZERO write locks!

### 1. mysqldump Best-Practice Command

**Terminal — Online Consistent InnoDB Backup:**

```bash
$ mysqldump -u root -p --single-transaction --routines --triggers \
  --events --hex-blob --set-gtid-purged=OFF shop_db | gzip > shop_$(date +%F).sql.gz
```

| Flag | Why Critical |
|---|---|
| --single-transaction | Zero table locks! Clean InnoDB MVCC snapshot |
| --routines --triggers --events | Includes Stored Procs, Triggers & Scheduled Events! |
| --hex-blob | Safely encodes BINARY/UUID/BLOB columns in hex |
| --no-data | Dump schema DDL structure ONLY (great for Git!) |

### 2. Restoring From .sql / .sql.gz

**Terminal — CLI Restore:**

```bash
$ gunzip < shop_2026.sql.gz | mysql -u root -p shop_db
# Or plain:
$ mysql -u root -p shop_db < backup.sql
```

> [!NOTE]
> Always **test restores** regularly onto a staging DB — an untested backup is NOT a backup!

### 3. High-Speed Multi-Thread Backups (mysqlsh)

- `mysqldump` is single-threaded (slow on 50GB+ DBs!). **MySQL Shell (`mysqlsh`)** `util.dumpSchemas()` & `util.loadDump()` dump/restore in parallel with zstd compression (**5x–10x faster!**).

**Terminal — MySQL Shell Parallel Dump:**

```bash
$ mysqlsh root@localhost -- util dump-schemas shop_db --outputUrl=/backups/shop
$ mysqlsh root@localhost -- util load-dump /backups/shop --threads=8
```

### 4. Physical Backups (Giant TB DBs)

- ✅ **Percona XtraBackup (Free):** Hot non-blocking physical page copy of multi-TB InnoDB data!
- ✅ **Cloud Snapshots (RDS/CloudSQL):** Volume snapshots + binlogs.

### 5. Point-in-Time Recovery (PITR) via Binlogs!

```mermaid
flowchart LR
    N0["Daily 2AM — Full Dump"] --> N1["+ Binary Logs — Changes 2AM..3PM"]
    N1 --> N2["Stop Right Before — DROP TABLE @ 2:41PM!"]
```

**Terminal — Replay Binlogs Up to Exact Timestamp:**

```bash
$ mysqlbinlog --start-datetime="2026-12-12 02:00:00" \
  --stop-datetime="2026-12-12 14:40:59" binlog.000042 | mysql -u root -p
```

### 6. Binary Log Config & Purge

- MySQL 8 enables binary logging by default (`log_bin = ON`, default expiration 30 days `binlog_expire_logs_seconds = 2592000`).
- Verify active binlogs via `SHOW BINARY LOGS;`.

### 7. Avoiding Accidental DDL Locks During Dump

- `--single-transaction` does NOT lock writes, though running `ALTER TABLE` during backup still conflicts — run heavy schema DDL outside backup window!

### 8. Common Backup Mistakes

- ❌ Forgetting `--single-transaction` on `mysqldump` triggers `--lock-tables` — freezes website writes!
- ❌ Backing up `mysql` directory files by raw `cp` while `mysqld` is running (corrupt pages!).
- ❌ Omitting `--routines` loses your Stored Procedures on restore.

### 9. Key Points

- ✅ Use `mysqldump --single-transaction --routines --triggers --events`.
- ✅ Upgrade large DB backups to `mysqlsh` parallel dump or XtraBackup.
- ✅ Keep Binary Logs enabled for zero-data-loss **PITR** recovery.
- ✅ Automate off-site encrypted storage + monthly test restores!

---

## Page 40 — Replication & Scaling

*Source -> Binlog -> Replica Flow, GTID, Read Scaling, Failover & InnoDB Cluster*

> [!TIP]
> Direct writes + read-after-write queries strictly to Source; route analytics/feeds cleanly to Read Replicas!

### 1. How MySQL Replication Works

```mermaid
flowchart LR
    N0["Source DB — (All Writes)"] --> N1["Binary Log — (ROW Events)"]
    N1 --> N2["Replica IO — -> Relay Log"]
    N2 --> N3["Replica SQL — Applies Rows"]
```

- **Asynchronous (Default):** Source commits immediately without waiting on Replicas (fast, though slight **Replication Lag** possible).
- **Semi-Synchronous:** Waits for >= 1 Replica to acknowledge relay receipt before returning `COMMIT`!

### 2. GTID Replication (Modern 8.x!)

- **Global Transaction Identifier (`server_uuid:tx_id`):** Tracks every TX uniquely across topology (`gtid_mode = ON`, `enforce_gtid_consistency = ON`) — eliminates brittle file/offset math on failover!

### 3. Replication Setup Key Parameters (my.cnf)

**Source & Replica Essentials:**

```ini
server-id = 1             # Unique per server!
binlog_format = ROW       # Safe accurate replication
gtid_mode = ON
enforce_gtid_consistency = ON
# On Replica add:
read_only = ON
super_read_only = ON      # Prevent accidental writes!
```

### 4. MySQL 8.0.22+ Inclusive Terminology!

**Modern Replication SQL Commands:**

```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='10.0.1.10', SOURCE_USER='repl',
  SOURCE_PASSWORD='...', SOURCE_AUTO_POSITION=1;

START REPLICA;
SHOW REPLICA STATUS\G -- Check Seconds_Behind_Source!
```

### 5. High Availability: InnoDB Cluster / ProxySQL

- ✅ **InnoDB Cluster (Group Replication):** Paxos-based multi-node cluster with automatic Source failover + **MySQL Router**.
- ✅ **ProxySQL:** Smart SQL-aware proxy splitting Writes (Source) vs Reads (Replicas) + connection pooling!

### 6. Scaling MySQL Strategy Ladder

| Stage | Bottleneck Solved | Technique |
|---|---|---|
| 1. Indexing + SQL Tuning | Slow queries / High CPU | EXPLAIN ANALYZE, Composite keys, SARGable SQL |
| 2. Vertical Scale + RAM | Disk I/O reads | More RAM (`innodb_buffer_pool_size`), fast NVMe SSD |
| 3. App Cache + Read Replicas | Heavy read traffic | Redis cache + Read/Write split to Replicas |
| 4. Connection Pooling + Archival | High connection overhead / table bloat | ProxySQL + Partitioning / archive tables |
| 5. Horizontal Sharding | Massive write throughput (> 1 node limit) | Vitess / tenant-based sharding cleanly |

### 7. Handling Replication Lag Bug!

> [!NOTE]
> User submits profile edit (Write → Source), then immediately refreshes profile (Read → Lagging Replica) = sees OLD data! Pin user reads to Source for 2–5s after writes (**Read-Your-Writes**)!

### 8. Multi-Threaded Replicas [Default On 8.0+]

- `replica_parallel_workers = 4+` applies independent DB/commit groups concurrently on Replicas, cutting lag dramatically!

### 9. Common Replication Mistakes

- ❌ Omitting `super_read_only = ON` on replicas lets admin scripts write directly to a Replica, breaking replication sync (`Duplicate Key`!).
- ❌ Forgot `server-id` uniqueness (copying VM images with duplicate `server-id = 1`!).

### 10. Key Points

- ✅ Always use `binlog_format = ROW` and `gtid_mode = ON`.
- ✅ Enable `super_read_only = ON` on every Read Replica.
- ✅ Monitor `Seconds_Behind_Source` via `SHOW REPLICA STATUS\G`.
- ✅ Optimize queries & indexes BEFORE jumping to complex sharding!

---

## Page 41 — App Drivers & Pooling

*Connecting Safely from PHP (PDO / MySQLi), Python, Node.js & Connection Pools*

> [!TIP]
> Always set charset=utf8mb4 in connection strings, disable emulated prepares, and reuse connections cleanly!

### 1. Connecting From PHP (PDO — Recommended)

**Production PHP PDO Setup + Prepared Query:**

```php
$dsn = 'mysql:host=127.0.0.1;port=3306;dbname=shop_db;charset=utf8mb4';
$pdo = new PDO($dsn, $user, $pass, [
  PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
  PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
  PDO::ATTR_EMULATE_PREPARES   => false,
]);
$stmt = $pdo->prepare('SELECT id, name FROM customers WHERE city = ?');
$stmt->execute([$city]);
$rows = $stmt->fetchAll();
```

### 2. Key PHP PDO Safeguards

- ✅ `charset=utf8mb4`: Enables emojis cleanly.
- ✅ `EMULATE_PREPARES => false`: Native server prepares + accurate `INT`/`FLOAT` PHP types!
- ✅ Use `127.0.0.1` instead of `localhost` on Windows/Docker to connect reliably over TCP.

### 3. Connecting From Python (mysql-connector / PyMySQL)

**Parameterized Python Query with Auto-Close:**

```py
import mysql.connector
with mysql.connector.connect(
  host='127.0.0.1', user='app', password=pw, database='shop_db', charset='utf8mb4'
) as conn:
  with conn.cursor(dictionary=True) as cur:
    cur.execute('SELECT id, name FROM customers WHERE tier = %s', ('Gold',))
    rows = cur.fetchall()
  conn.commit()
```

### 4. Popular Driver Ecosystem Table

| Language | Recommended Driver / ORM |
|---|---|
| PHP | PDO (`pdo_mysql`) / Laravel Eloquent |
| Python | mysql-connector / PyMySQL / SQLAlchemy |
| Node.js | mysql2 / Prisma / Drizzle ORM |
| Java / C# | Connector/J / MySqlConnector |

### 5. Connection Pooling Architecture

```mermaid
flowchart LR
    N0["App Threads"] --> N1["Pool Cache — 20 Warm Conns"]
    N1 --> N2["MySQL — max_conns"]
```

- Opening a TCP + TLS + auth handshake per API call wastes latency & exhausts `max_connections`.
- Reuse long-lived pools (Python SQLAlchemy `QueuePool`, Node `mysql2.createPool`, ProxySQL for PHP-FPM)!

### 6. Handling Stale Connections (wait_timeout)

- MySQL drops idle connections after **`wait_timeout` (default 28800s / 8h)** causing `MySQL server has gone away (#2006)`!
- Fix: Enable pool `pool_pre_ping=True` (SQLAlchemy) or ping/reconnect cleanly!

### 7. Always Bind Parameters (Never Format!)

- ❌ Python `cur.execute(f"... WHERE id={x}")` or `"... %s" % x` → SQLi vulnerability!

- ✅ Pass `(x,)` tuple as **2nd arg** to `cur.execute(sql, (x,))`!

### 8. Transaction Scoping in Drivers

- Note: `mysql-connector-python` sets `autocommit=False` by default (you MUST call `conn.commit()` after `INSERT`/`UPDATE`, unlike PHP PDO which defaults to autocommit!).

### 9. Common Driver Mistakes

- ❌ Forgetting `conn.commit()` in Python leaves inserts invisible and rolls them back on close!
- ❌ Passing single value `'Gold'` instead of 1-tuple `('Gold',)` to Python `execute()`.
- ❌ Forgetting `cursor.close()`/`conn.close()` leaking connections (`Too many connections #1040`).

### 10. Key Points

- ✅ Always include `charset=utf8mb4` on client connections.
- ✅ Disable emulated prepares in PHP PDO; bind parameters 100% of the time.
- ✅ Use connection pools + pre-ping health checks for persistent workers.
- ✅ Never leave database passwords hardcoded in committed code.

---

## Page 42 — Errors & Mastery

*Common MySQL Error Codes Quick-Fix Guide, Diagnostics & Production Checklist*

> [!TIP]
> Always inspect error codes (#1062, #1213, #1452) cleanly — MySQL error messages pinpoint exact constraint & lock causes!

### 1. Top 10 MySQL Error Codes Quick-Fix Guide

| Code | Error Message Summary | Root Cause & Instant Fix |
|---|---|---|
| #1040 | Too many connections | Leaked pool conns or max_connections too low -> add pooling / close idle |
| #1045 | Access denied for user 'x'@'host' | Wrong password, wrong host grant ('localhost' vs '127.0.0.1'), or plugin mismatch |
| #1054 | Unknown column 'x' in field list | Typo in col name OR used double-quotes around strings under ANSI_QUOTES |
| #1055 | Expression not in GROUP BY | Strict ONLY_FULL_GROUP_BY violation -> include col in GROUP BY or ANY_VALUE() |
| #1062 | Duplicate entry '...' for key | Violates PK or UNIQUE -> catch cleanly in app or use ON DUPLICATE KEY UPDATE |
| #1064 | You have an error in SQL syntax | Missing comma/quote/paren, reserved word (`order`) unbackticked, or FULL OUTER JOIN |
| #1093 | Target table specified in FROM clause | UPDATE/DELETE selecting same table -> wrap in CTE + JOIN or nested derived table |
| #1213 | Deadlock found when trying lock | Circular InnoDB lock waits -> retry TX cleanly + lock rows in consistent ID order |
| #1452 | Cannot add/update child row (FK fail) | Child FK value missing in parent PK, OR FK type/UNSIGNED mismatches parent PK |
| #2006 | MySQL server has gone away | Idle wait_timeout dropped OR packet > max_allowed_packet -> reconnect / bump cap |

### 2. Live Diagnostics Queries

**Inspect Locks, Processlist & Top Slow Queries:**

```sql
-- 1. Running sessions & blocked threads:
SHOW FULL PROCESSLIST;

-- 2. Who is holding InnoDB locks right now?
SELECT waiting_pid, blocking_pid, sql_kill_blocking_query FROM sys.innodb_lock_waits;

-- 3. Top 5 queries consuming most total DB time:
SELECT query, exec_count, total_latency FROM sys.statement_analysis LIMIT 5;
```

### 3. Checking Table Corruption & Engine Stats

**Health Checks:**

```sql
CHECK TABLE orders;
ANALYZE TABLE orders;
SHOW TABLE STATUS LIKE 'orders'\G
```

### 4. MySQL 8 Version Upgrade Watch

- ✅ Prefer **MySQL 8.4 LTS** (or 8.0) in new deployments.
- ✅ Audit legacy code before upgrading: removed Query Cache, `mysql_native_password` deprecated/off, reserved keywords (`RANK`, `GROUPS`, `SYSTEM`).

### 5. Pre-Launch Database Audit

1. InnoDB + `utf8mb4` on every table?
2. Buffer pool `~70%` RAM + Slow log enabled?
3. EXPLAIN tested on core API queries?
4. Least-privilege user + firewall `3306`?
5. Automated `mysqldump`/`PITR` + tested restore?

### 6. Final MySQL Mastery Checklist

- ✅ Design normalized InnoDB schemas with narrow sequential PKs.
- ✅ Write SARGable queries leveraging Composite, Descending & JSON indexes.
- ✅ Verify every slow query via `EXPLAIN ANALYZE` + `sys` schema.
- ✅ Automate consistent non-locking backups + monitor Replication Lag cleanly!

---
