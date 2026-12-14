# Programming & DevOps Visual Study Notes — Expanded Edition

A curated collection of **15 visual study guides** (**632 total pages**) available as both **print-ready PDFs (24.2 MB)** and **native GitHub Markdown (`markdown/*.md`)** with syntax-highlighted code blocks, GFM tables, GitHub alerts, and Mermaid architecture diagrams.

> **Note:** [`Python_Notes_Vol2_Expanded.pdf`](./Python_Notes_Vol2_Expanded.pdf) / [`Python_Vol2_Notes.md`](./markdown/Python_Vol2_Notes.md) focuses on 44 pages of intermediate-to-production Python topics (internals, async, OOP patterns, testing, FastAPI, and data stacks).

## Quick Catalog (PDF & Markdown Guides)

| # | Technology | Category | Markdown Guide | PDF File | Pages | Subject Covered |
|---:|---|---|---|---|---:|---|
| 1 | [**Python (Vol. 2)**](#python-vol-2) | Languages | [`Python_Vol2_Notes.md`](./markdown/Python_Vol2_Notes.md) | [`Python_Notes_Vol2_Expanded.pdf`](./Python_Notes_Vol2_Expanded.pdf) | 44 | Advanced & Production Python 3 Programming Reference |
| 2 | [**PHP**](#php) | Backend & Web | [`PHP_Notes.md`](./markdown/PHP_Notes.md) | [`PHP_Notes_Expanded.pdf`](./PHP_Notes_Expanded.pdf) | 42 | PHP 8 Programming Notes |
| 3 | [**SQL**](#sql) | Databases | [`SQL_Notes.md`](./markdown/SQL_Notes.md) | [`SQL_Notes_Expanded.pdf`](./SQL_Notes_Expanded.pdf) | 42 | Relational Databases, Queries, Joins, Window Functions & Optimization |
| 4 | [**MySQL**](#mysql) | Databases | [`MySQL_Notes.md`](./markdown/MySQL_Notes.md) | [`MySQL_Notes_Expanded.pdf`](./MySQL_Notes_Expanded.pdf) | 42 | MySQL 8.x Architecture, Queries, InnoDB, Indexing & Administration |
| 5 | [**JavaScript**](#javascript) | Languages | [`JavaScript_Notes.md`](./markdown/JavaScript_Notes.md) | [`JavaScript_Notes_Expanded.pdf`](./JavaScript_Notes_Expanded.pdf) | 42 | Modern JavaScript (ES6+ to ES2025), Async, Browser DOM, Security & Tooling |
| 6 | [**React**](#react) | Frontend & Full-Stack | [`React_Notes.md`](./markdown/React_Notes.md) | [`React_Notes_Expanded.pdf`](./React_Notes_Expanded.pdf) | 42 | Modern React 19 (Hooks, Fiber, Concurrent UI, RSC, Query, Security & Testing) |
| 7 | [**TypeScript**](#typescript) | Languages | [`TypeScript_Notes.md`](./markdown/TypeScript_Notes.md) | [`TypeScript_Notes_Expanded.pdf`](./TypeScript_Notes_Expanded.pdf) | 42 | TypeScript 5.x Static Typing, Generics, Narrowing, Utility Types, Zod & Config |
| 8 | [**MongoDB**](#mongodb) | Databases | [`MongoDB_Notes.md`](./markdown/MongoDB_Notes.md) | [`MongoDB_Notes_Expanded.pdf`](./MongoDB_Notes_Expanded.pdf) | 42 | MongoDB 8 Document Model, Queries, Aggregation, Indexing, Transactions & Scaling |
| 9 | [**Java**](#java) | Languages | [`Java_Notes.md`](./markdown/Java_Notes.md) | [`Java_Notes_Expanded.pdf`](./Java_Notes_Expanded.pdf) | 42 | Modern Java 21/25 LTS, OOP, Records, Streams, Virtual Threads, JVM & Testing |
| 10 | [**C#**](#c) | Languages | [`CSharp_Notes.md`](./markdown/CSharp_Notes.md) | [`CSharp_Notes_Expanded.pdf`](./CSharp_Notes_Expanded.pdf) | 42 | Modern C# 12/13 & .NET 8/9: LINQ, Async, Records, Span, Minimal APIs & EF Core |
| 11 | [**Git**](#git) | DevOps & Tooling | [`Git_Notes.md`](./markdown/Git_Notes.md) | [`Git_Notes_Expanded.pdf`](./Git_Notes_Expanded.pdf) | 42 | Git Architecture, Branching, Rebase, Reflog Recovery, Worktrees & Workflows |
| 12 | [**Docker**](#docker) | DevOps & Tooling | [`Docker_Notes.md`](./markdown/Docker_Notes.md) | [`Docker_Notes_Expanded.pdf`](./Docker_Notes_Expanded.pdf) | 42 | Docker Containers, Dockerfiles, Multi-Stage Builds, BuildKit, Compose, Networking & Security |
| 13 | [**Go**](#go) | Backend & Languages | [`Go_Notes.md`](./markdown/Go_Notes.md) | [`Go_Notes_Expanded.pdf`](./Go_Notes_Expanded.pdf) | 42 | Modern Go (1.23/1.24): Slices, Interfaces, Errors, Goroutines, Channels, Context & Backend APIs |
| 14 | [**Next.js**](#nextjs) | Frontend & Full-Stack | [`Nextjs_Notes.md`](./markdown/Nextjs_Notes.md) | [`Nextjs_Notes_Expanded.pdf`](./Nextjs_Notes_Expanded.pdf) | 42 | Next.js 15 App Router, Server Components, Caching, Server Actions, Auth & Deployment |
| 15 | [**Node.js**](#nodejs) | Backend & Web | [`Nodejs_Notes.md`](./markdown/Nodejs_Notes.md) | [`Nodejs_Notes_Expanded.pdf`](./Nodejs_Notes_Expanded.pdf) | 42 | Modern Node.js 22/24 Architecture, Event Loop, ESM, Streams, APIs, Security & Ops |

## Complete Topic & Page-by-Page Subject Index

### Python (Vol. 2)

- **Markdown Guide:** [`markdown/Python_Vol2_Notes.md`](./markdown/Python_Vol2_Notes.md) (44 pages, 156 KB)
- **PDF:** [Python_Notes_Vol2_Expanded.pdf](./Python_Notes_Vol2_Expanded.pdf) (44 pages, 3.18 MB)
- **Subject:** Advanced & Production Python 3 Programming Reference
- **Keywords:** Python, Python 3, Asyncio, OOP, Type Hints, Testing, FastAPI, Pandas

<details>
<summary>View all 44 pages covered in Python_Notes_Vol2_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **Python Vol. 2 — Advanced & Production** | All Topics Excluded From Vol. 1: Internals, Async, OOP Patterns, Testing & Real-World Stacks |
| 2 | **Python Memory & GC** | Object References, id(), is vs ==, Mutability & Garbage Collection |
| 3 | **Python Shallow & Deep Copy** | Reference Aliasing, copy.copy(), copy.deepcopy() & Nested Traps |
| 4 | **Python Scope (LEGB Rule)** | Local, Enclosing, Global, Built-in Lookup, global vs nonlocal & Closures |
| 5 | **Python F-Strings Mastery** | Format Mini-Language, Alignment, Debugging =, Conversions & Clean Output |
| 6 | **Python Modern Features** | Walrus :=, Pattern Matching (match/case), Positional-Only / & Exception Groups |
| 7 | **Python Type Hints & typing** | Function Annotations, Unions, TypedDict, Protocol, Generics & mypy |
| 8 | **Python PEP 8 & Pythonic Style** | Formatting Conventions, EAFP vs LBYL, Docstrings & Linters (Ruff) |
| 9 | **Python Closures & Functional** | First-Class Functions, Closure Cells, Factories & Dispatch Maps |
| 10 | **Python Decorators Deep Dive** | @functools.wraps, Arguments, Stacking, Class Decorators & Timing |
| 11 | **Python functools Module** | Memoization (@cache/@lru_cache), partial, singledispatch & total_ordering |
| 12 | **Python itertools Module** | Lazy C-Speed Iterators: Infinite, Terminating, Combinatoric & Grouping |
| 13 | **Python Iterator Protocol** | Iterable vs Iterator, __iter__(), __next__(), StopIteration & Lazy Loops |
| 14 | **Python Generators & Pipelines** | yield Suspension, Generator Expressions, yield from, .send() & Data Streams |
| 15 | **Python Context Managers** | with Protocol (__enter__ / __exit__), @contextmanager, ExitStack & suppress |
| 16 | **Python collections Module** | Counter, defaultdict, deque, namedtuple, ChainMap & UserDict |
| 17 | **Python Dataclasses** | @dataclass, field(), default_factory, frozen, slots & __post_init__ |
| 18 | **Python Enums (enum)** | Enum, IntEnum, StrEnum, Flag Bitmasks, @unique & auto() |
| 19 | **Python Bytes & Binary Struct** | UTF-8 Encoding/Decoding, bytes vs bytearray, memoryview & struct/base64 |
| 20 | **Python Dunder / Magic Methods** | Object Representation, Rich Comparisons, Operator Overloading & Callable Objects |
| 21 | **Python Methods & Slots** | @property Encapsulation, @classmethod Factories, @staticmethod & __slots__ RAM |
| 22 | **Python MRO & Mixins** | Multiple Inheritance, Diamond Problem, C3 Linearization, super() & Mixins |
| 23 | **Python ABC & Protocols** | Enforcing Contracts: Abstract Base Classes (Nominal) vs typing.Protocol (Structural) |
| 24 | **Python Descriptors & Meta** | __get__ / __set__ / __set_name__, Custom Validators, __new__ & type() |
| 25 | **Python Design Patterns** | Pythonic Singleton, Factory, Strategy, Observer, Adapter & Builder |
| 26 | **Python GIL & Concurrency** | Global Interpreter Lock, I/O vs CPU Workloads & Choosing the Right Model |
| 27 | **Python Multithreading** | Thread, join(), Daemon Threads, Race Conditions, Lock & queue.Queue |
| 28 | **Python Multiprocessing** | True CPU-Core Parallelism, Process Pool, Pipes/Queues & Windows Guards |
| 29 | **Python concurrent.futures** | Unified ThreadPoolExecutor, ProcessPoolExecutor, Future & as_completed() |
| 30 | **Python asyncio Mastery** | Event Loop, async/await Coroutines, gather(), TaskGroup & Concurrency Control |
| 31 | **Python pathlib & shutil** | Object-Oriented Filesystem Paths, Globbing, Reading/Writing & File Operations |
| 32 | **Python subprocess & OS** | Running External Commands Safely, Capturing Output, Timeouts & os.environ |
| 33 | **Python CLI Tools (argparse)** | Positional & Optional Flags, Choices, Subcommands, Exit Codes & Typer |
| 34 | **Python Logging Mastery** | Log Levels, Module Loggers, Formatters, Rotating Files & Exception Traces |
| 35 | **Python SQLite (sqlite3)** | Built-in Relational DB, Parameterized Queries, Row Dicts & Transactions |
| 36 | **Python Security & Secrets** | secrets CSPRNG, hashlib SHA-256, HMAC, .env Secrets & Safe Serialization |
| 37 | **Python unittest & Mocking** | TestCase Classes, Assertions, Fixtures, Subtests & unittest.mock |
| 38 | **Python pytest Mastery** | Clean assert Checks, Fixtures, Parametrize, tmp_path, monkeypatch & Coverage |
| 39 | **Python Debug, Profile & Pack** | breakpoint()/pdb, timeit, cProfile, pyproject.toml & uv/poetry |
| 40 | **Python HTTP & REST APIs** | requests & httpx Clients, Sessions, Headers, Error Handling & Async APIs |
| 41 | **Python FastAPI & Pydantic** | High-Speed Async APIs, Auto OpenAPI Docs, Pydantic Schemas & Depends() |
| 42 | **Python Flask & Django** | Microframework Simplicity (Flask + Jinja2) vs Batteries-Included Django MVT |
| 43 | **Python NumPy & Pandas** | Vectorized Arrays, Broadcasting, DataFrames, Filtering, GroupBy & Cleaning |
| 44 | **Python Charts & Scraping** | Matplotlib/Seaborn Figures, Plot Types & Ethical HTML Parsing (BeautifulSoup) |

</details>

### PHP

- **Markdown Guide:** [`markdown/PHP_Notes.md`](./markdown/PHP_Notes.md) (42 pages, 142 KB)
- **PDF:** [PHP_Notes_Expanded.pdf](./PHP_Notes_Expanded.pdf) (42 pages, 3.50 MB)
- **Subject:** PHP 8 Programming Notes
- **Keywords:** PHP, PHP 8, MySQL, PDO, OOP, Web Development

<details>
<summary>View all 42 pages covered in PHP_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **PHP Introduction** | Server-Side Web Scripting Language — Overview, Architecture & Comparison |
| 2 | **How PHP Works & Architecture** | Zend Engine Internals, PHP-FPM, OPcache & Execution Pipeline |
| 3 | **PHP Installation** | Step-by-Step Setup on Windows, macOS & Linux (Ubuntu/Debian) |
| 4 | **Local Dev Servers (XAMPP / Laragon / CLI)** | Running PHP Locally — Apache Stacks vs PHP Built-in Web Server |
| 5 | **VS Code Setup for PHP** | Recommended Extensions, IntelliSense, Debugging & Integrated Terminal |
| 6 | **PHP Configuration (php.ini & phpinfo)** | Controlling Errors, Uploads, Memory, Extensions & Timezones |
| 7 | **PHP Syntax & HTML** | PHP Tags, Statements, Comments, Case Sensitivity & Template Mixing |
| 8 | **PHP Variables & Constants** | Naming Rules, Value Assignment, Constants, Magic Constants & Superglobals |
| 9 | **PHP Keywords & Standards** | Reserved Keywords, Identifier Naming, Strict Types & PSR-12 Style |
| 10 | **PHP Data Types** | Scalar, Compound, and Special Types in Modern PHP |
| 11 | **PHP Type Casting & Checks** | Implicit Type Juggling, Explicit Casts & Truthy Verification Functions |
| 12 | **PHP Output & Formatting** | echo, print, printf, sprintf, var_dump, print_r & CLI Input |
| 13 | **PHP Operators (Part 1)** | Arithmetic, Assignment, Increment/Decrement & Comparison Operators |
| 14 | **PHP Operators (Part 2)** | Logical, Null Coalescing, Ternary, Nullsafe, Bitwise & Precedence |
| 15 | **PHP Conditionals & match** | if, else, elseif, switch & Modern PHP 8 match() Expressions |
| 16 | **PHP Loops & Iteration** | for, while, do-while, foreach, break & continue Control Statements |
| 17 | **PHP Pattern & Loop Logic** | Classic Interview Patterns, Math Algorithms & Array Loop Exercises |
| 18 | **PHP Strings & Search** | Quotes, Interpolation, Indexing, Substrings & Multi-Byte UTF-8 Safety |
| 19 | **PHP String Functions** | Case, Replace, Trim, Split/Join, Escaping & Formatting Toolkit |
| 20 | **PHP Arrays** | Indexed, Associative and Multidimensional Data Structures |
| 21 | **PHP Array Functions (1)** | Adding, Removing, Searching, Slicing, Merging & Set Differences |
| 22 | **PHP Array Functions (2)** | map, filter, reduce, Sorting Algorithms, array_column & Utilities |
| 23 | **PHP Functions** | Modular Code, Typed Parameters, Named Arguments & Variadics |
| 24 | **PHP Scope & Recursion** | Local, Global, Static Variables, Pass-by-Reference & Call Stacks |
| 25 | **PHP Closures & Callbacks** | Anonymous Functions, Arrow fn(), First-Class Callables & Built-ins |
| 26 | **PHP HTTP & Superglobals** | $_GET, $_POST, $_SERVER, Headers, Redirects & Status Codes |
| 27 | **PHP Forms & Validation** | Form Processing, Server-Side Checks, filter_var() & XSS Escaping |
| 28 | **PHP Files & Uploads** | $_FILES Validation, Uploading Files, fopen Streams & File Helpers |
| 29 | **PHP Cookies & Sessions** | Stateless HTTP State Management, Auth Security & Lifecycle |
| 30 | **PHP Include & Routing** | Modular Partials, require_once, Environment Config & Front Controller |
| 31 | **PHP OOP Fundamentals** | Classes, Objects, $this, Constructors, Promotion & readonly |
| 32 | **PHP Encapsulation & Enums** | Visibility Modifiers, Getters/Setters, Static Members, self vs static & Enums |
| 33 | **PHP Inheritance & Traits** | extends, Abstract Classes, Interfaces, Traits & Method Overriding |
| 34 | **PHP Magic Methods & NS** | Polymorphism, Dunder Methods, Namespaces, use Aliasing & Attributes |
| 35 | **PHP Errors & Exceptions** | Throwable Hierarchy, try/catch/finally, Custom Exceptions & Logging |
| 36 | **PHP Composer & PSR-4** | Dependency Management, Semantic Versioning, Autoloading & Packagist |
| 37 | **PHP PDO & MySQL CRUD** | Connecting Safely, Prepared Statements, Fetch Modes & Transactions |
| 38 | **PHP MySQLi & DB Patterns** | OOP MySQLi, Singleton Connection, Pagination & Query Hygiene |
| 39 | **PHP JSON, cURL & APIs** | json_encode/decode, Building REST Endpoints & Consuming External APIs |
| 40 | **PHP Security Best Practices** | Defending Against SQLi, XSS, CSRF, Weak Passwords & Path Traversal |
| 41 | **PHP Regex, DateTime & Yield** | PCRE Pattern Matching, DateTimeImmutable Intervals & Memory-Efficient Generators |
| 42 | **PHP Testing & Frameworks** | PHPUnit, Static Analysis (PHPStan), Xdebug, MVC & Laravel / Symfony |

</details>

### SQL

- **Markdown Guide:** [`markdown/SQL_Notes.md`](./markdown/SQL_Notes.md) (42 pages, 130 KB)
- **PDF:** [SQL_Notes_Expanded.pdf](./SQL_Notes_Expanded.pdf) (42 pages, 3.09 MB)
- **Subject:** Relational Databases, Queries, Joins, Window Functions & Optimization
- **Keywords:** SQL, RDBMS, Joins, CTE, Window Functions, Indexing, Transactions

<details>
<summary>View all 42 pages covered in SQL_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **SQL Introduction & RDBMS** | Structured Query Language, Relational Tables, Sub-Languages & SQL Dialects |
| 2 | **Database Design & ERD** | Entities, Keys, Cardinality (1:1, 1:N, M:N) & Relational Schema Modeling |
| 3 | **Database Normalization** | Eliminating Redundancy & Data Anomalies (1NF, 2NF, 3NF & BCNF) |
| 4 | **SQL Data Types Guide** | Exact Numbers, Floating Point, Strings, Dates, Booleans, UUID & JSON |
| 5 | **SQL Execution Order** | Written Syntax vs Logical Evaluation Pipeline — Why Aliases Work in ORDER BY Only! |
| 6 | **Practice Schema (Used in Notes)** | Clean 4-Table Relational Dataset for Testing Joins, Aggregations & Window Functions |
| 7 | **SQL DDL: Databases & Schemas** | CREATE DATABASE, DROP DATABASE, Schemas/Namespaces & Collations |
| 8 | **SQL CREATE & ALTER TABLE** | Defining Schemas, Copying Tables (CTAS), Modifying Columns & DROP vs TRUNCATE |
| 9 | **SQL Constraints** | NOT NULL, UNIQUE, PRIMARY KEY, Composite Keys, CHECK & DEFAULT |
| 10 | **SQL Foreign Keys** | Referential Integrity, Parent–Child Links & ON DELETE / ON UPDATE Actions |
| 11 | **SQL DML: INSERT/UPDATE/DEL** | Adding Rows, Bulk Insert, Safe Updates, Upserts & RETURNING Clause |
| 12 | **SQL SELECT Fundamentals** | Projection, Expressions, Aliases (AS), DISTINCT & Avoiding SELECT * |
| 13 | **SQL WHERE Filtering** | Comparison Operators, Filtering Text/Numbers/Dates & SARGable Predicates |
| 14 | **SQL AND, OR, IN & BETWEEN** | Boolean Precedence Parentheses Rule, List Membership & Date Range Bounds |
| 15 | **SQL LIKE & Wildcards** | Pattern Matching with % and _, ESCAPE Characters, ILIKE & Index Rules |
| 16 | **SQL NULL & 3-Valued Logic** | UNKNOWN Truth Logic, IS NULL, COALESCE, NULLIF & IS DISTINCT FROM |
| 17 | **SQL ORDER BY & Pagination** | Multi-Column Sorting, NULLS FIRST/LAST, LIMIT/OFFSET & Cursor Seek Pagination |
| 18 | **SQL CASE & Type Casting** | Simple & Searched CASE Expressions, Conditional Aggregation Pivots & CAST |
| 19 | **SQL String Functions** | Case, Length, Trim, Substring, Replace, Concatenation & Padding |
| 20 | **SQL Math & Date Functions** | Rounding, Modulo, Extracting Parts, Date Truncation & Intervals Across DBs |
| 21 | **SQL Aggregate Functions** | COUNT(*) vs COUNT(col) vs COUNT(DISTINCT), SUM, AVG, MIN, MAX & NULLs |
| 22 | **SQL GROUP BY & HAVING** | Bucket Aggregation, Non-Aggregated Column Rule, WHERE vs HAVING & ROLLUP |
| 23 | **SQL INNER JOIN** | Combining Normalized Tables, Explicit JOIN ... ON, Aliases & Multi-Table Joins |
| 24 | **SQL LEFT, RIGHT & FULL JOIN** | Preserving Unmatched Rows, NULL Padding, Anti-Joins & WHERE vs ON Trap |
| 25 | **SQL SELF, CROSS & NATURAL** | Hierarchical Trees, Pair Comparisons, Cartesian Grids & Why Avoid NATURAL JOIN |
| 26 | **SQL UNION, INTERSECT & EXCEPT** | Stacking Query Results Vertically: Deduplication, Performance & Sorting |
| 27 | **SQL Visual Join Guide** | All 7 Relational Join Patterns Side-by-Side (Venn Diagrams & Anti-Joins) |
| 28 | **SQL Subqueries** | Scalar, Multi-Row (IN / ANY / ALL), Derived Tables & Nested Pitfalls |
| 29 | **SQL EXISTS & Correlated** | Correlated Inner Queries, EXISTS / NOT EXISTS Short-Circuiting & Correlated DML |
| 30 | **SQL CTEs & Recursive WITH** | Readable Top-Down Pipelines, Chained CTEs & Hierarchical Tree Traversal |
| 31 | **SQL Window Functions (1)** | OVER(), PARTITION BY, Running Totals & Comparing Rows Without Collapsing Them |
| 32 | **SQL Ranking & LAG / LEAD** | ROW_NUMBER, RANK, DENSE_RANK, NTILE, Top-N Per Group & LAG / LEAD |
| 33 | **SQL Window Frames** | ROWS vs RANGE BETWEEN, Moving Averages & Avoiding LAST_VALUE() Frame Trap |
| 34 | **SQL Views & Materialized** | Virtual Saved Queries, Security Abstraction, Updatable Rules & Materialized Views |
| 35 | **SQL Transactions & ACID** | Atomicity, Consistency, Isolation, Durability & COMMIT / ROLLBACK / SAVEPOINT |
| 36 | **SQL Isolation & Locks** | Read Anomalies, 4 ANSI Isolation Levels, MVCC, FOR UPDATE & Deadlocks |
| 37 | **SQL Indexes & B-Trees** | Full Scan vs Index Seek, Composite Leftmost Prefix Rule & Covering Indexes |
| 38 | **SQL EXPLAIN & Tuning** | Reading Execution Plans, Making Predicates SARGable & Top Bottleneck Fixes |
| 39 | **SQL Procedures & Triggers** | Stored Procedures vs Functions (UDF), Parameters & Trigger Audit Logs |
| 40 | **SQL Analytics, Pivot & JSON** | Row-to-Column Pivots, Bucket Histograms, JSON Columns & Finding Duplicates |
| 41 | **SQL Security, DCL & SQLi** | GRANT / REVOKE Least Privilege, Roles, SQL Injection & Parameterized Queries |
| 42 | **SQL Production SQL Recipes** | Top 8 Battle-Tested Patterns: Nth Highest, Running %, Retention & Gaps/Islands |

</details>

### MySQL

- **Markdown Guide:** [`markdown/MySQL_Notes.md`](./markdown/MySQL_Notes.md) (42 pages, 133 KB)
- **PDF:** [MySQL_Notes_Expanded.pdf](./MySQL_Notes_Expanded.pdf) (42 pages, 1.41 MB)
- **Subject:** MySQL 8.x Architecture, Queries, InnoDB, Indexing & Administration
- **Keywords:** MySQL, MySQL 8, InnoDB, JSON, FULLTEXT, EXPLAIN, Replication, Backups

<details>
<summary>View all 42 pages covered in MySQL_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **MySQL Introduction & Architecture** | Relational Database Engine (MySQL 8.0 / 8.4 LTS) — Overview & Internals |
| 2 | **MySQL Installation & Setup** | Installing MySQL Server 8.x on Windows, macOS (Homebrew), Linux & Securing Root |
| 3 | **MySQL CLI & Shell Commands** | Connecting, Navigating Databases, Vertical \G Formatting & Importing Scripts |
| 4 | **MySQL Workbench & GUI Tools** | Visual Querying, EER Schema Diagrams, Data Export & GUI Alternatives |
| 5 | **MySQL Storage Engines** | Pluggable Engine Architecture — Deep Dive: InnoDB vs MyISAM vs Memory |
| 6 | **Server Config (my.cnf) & Tuning** | my.cnf / my.ini Settings, InnoDB Buffer Pool, SQL Modes & SET PERSIST |
| 7 | **MySQL Databases & Identifiers** | CREATE/DROP DATABASE, Backticks ``, Linux vs Windows Case Rules & Metadata |
| 8 | **MySQL Numeric Data Types** | TINYINT..BIGINT, UNSIGNED, BOOLEAN, Exact DECIMAL vs FLOAT & Width Deprecation |
| 9 | **MySQL Strings, ENUM & Binary** | CHAR vs VARCHAR, TEXT Tiers, Row-Size Limit, ENUM, SET & BINARY/BLOB |
| 10 | **MySQL utf8mb4 & Collations** | Fixing 3-Byte utf8 Emoji Errors, Collation Comparison Rules & Mojibake |
| 11 | **MySQL Date, Time & Spatial** | DATE, TIME, DATETIME vs TIMESTAMP (2038 Limit!), Fractional Seconds & POINT |
| 12 | **MySQL Tables, Alter & Checks** | AUTO_INCREMENT, INSTANT ALTER TABLE, Generated Columns & CHECK Constraints |
| 13 | **MySQL INSERT & Upserts** | Multi-Row INSERT, INSERT IGNORE, ON DUPLICATE KEY UPDATE & REPLACE Danger |
| 14 | **MySQL UPDATE & DELETE JOINs** | Multi-Table UPDATE/DELETE, LIMIT Batching, Safe Updates & TRUNCATE |
| 15 | **MySQL SELECT, REGEX & NULL** | LIMIT Comma Shorthand, Null-Safe <=>, IFNULL vs COALESCE & MySQL 8 ICU Regex |
| 16 | **MySQL IF, CASE & CAST** | IF(cond, a, b) Ternary, CASE Expressions, CAST Types & CONVERT Charset |
| 17 | **MySQL String Functions** | CONCAT NULL Trap, CONCAT_WS, GROUP_CONCAT, SUBSTRING_INDEX & Length |
| 18 | **MySQL Date & Time Functions** | NOW vs SYSDATE, DATE_ADD, TIMESTAMPDIFF, DATE_FORMAT & CONVERT_TZ |
| 19 | **MySQL Math, UUID & System** | ROUND vs TRUNCATE, UUID_TO_BIN(UUID(), 1), HASH, IPs & Session Functions |
| 20 | **MySQL Joins & Set Ops** | INNER / LEFT / RIGHT / CROSS / SELF JOIN, FULL OUTER Workaround & INTERSECT/EXCEPT |
| 21 | **MySQL GROUP BY & ROLLUP** | ONLY_FULL_GROUP_BY Mode, ANY_VALUE(), HAVING & WITH ROLLUP Subtotals |
| 22 | **MySQL Subqueries & LATERAL** | Semi-Join Optimizer, Error #1093 Fix, Derived Tables & JOIN LATERAL [8.0.14+] |
| 23 | **MySQL CTEs & Recursive WITH** | MySQL 8 WITH Pipelines, Recursive Hierarchies & cte_max_recursion_depth |
| 24 | **MySQL Window Functions (8+)** | OVER(), PARTITION BY, ROW_NUMBER, DENSE_RANK, LAG/LEAD & ROWS Frame |
| 25 | **MySQL FULLTEXT Search** | Natural Language Mode, Boolean Operators (+ - * ""), Stopwords & ngram |
| 26 | **MySQL JSON & Multi-Value Index** | Native JSON Storage, ->> Path Extraction, Modifying JSON & Indexing JSON Arrays |
| 27 | **MySQL JSON_TABLE & Aggregates** | Unnesting JSON Arrays to Rows with JSON_TABLE, JSON_ARRAYAGG & JSON_OBJECTAGG |
| 28 | **MySQL Views** | CREATE OR REPLACE VIEW, MERGE vs TEMPTABLE Algorithms & WITH CHECK OPTION |
| 29 | **MySQL Procedures & Routines** | DELIMITER //, IN/OUT Parameters, Control Flow, Handlers & Stored Functions |
| 30 | **MySQL Triggers & Events** | BEFORE/AFTER Triggers, OLD vs NEW, SIGNAL Validation & CREATE EVENT Cron |
| 31 | **MySQL InnoDB & Clustered PK** | Clustered Index B+Tree, Secondary Index PK Lookups, Buffer Pool & Page Splits |
| 32 | **MySQL 8 Indexes** | Composite Leftmost Prefix, Descending Indexes, Functional Expressions & Invisible |
| 33 | **MySQL EXPLAIN & ANALYZE** | Reading EXPLAIN Columns, Access Types (const -> ALL), Extra Flags & EXPLAIN ANALYZE |
| 34 | **MySQL Slow Log & Tuning** | Slow Query Log, mysqldumpslow, Buffer Pool Hit Rate & Top Optimizations |
| 35 | **MySQL InnoDB Locks & ACID** | REPEATABLE READ Default, Next-Key Gap Locks, SKIP LOCKED, NOWAIT & Deadlocks |
| 36 | **MySQL Table Partitioning** | RANGE, LIST & HASH Partitions, Partition Pruning & Instant Data Archival |
| 37 | **MySQL Users & Privileges** | Host-Scoped Accounts, caching_sha2_password, MySQL 8 Roles & GRANT/REVOKE |
| 38 | **MySQL Security & Hardening** | TLS/SSL Connections, bind-address, local_infile, Audit & SQLi Defense |
| 39 | **MySQL Backup & Recovery** | mysqldump --single-transaction, MySQL Shell Parallel Dumps, Restore & PITR |
| 40 | **MySQL Replication & Scaling** | Source -> Binlog -> Replica Flow, GTID, Read Scaling, Failover & InnoDB Cluster |
| 41 | **MySQL App Drivers & Pooling** | Connecting Safely from PHP (PDO / MySQLi), Python, Node.js & Connection Pools |
| 42 | **MySQL Errors & Mastery** | Common MySQL Error Codes Quick-Fix Guide, Diagnostics & Production Checklist |

</details>

### JavaScript

- **Markdown Guide:** [`markdown/JavaScript_Notes.md`](./markdown/JavaScript_Notes.md) (42 pages, 117 KB)
- **PDF:** [JavaScript_Notes_Expanded.pdf](./JavaScript_Notes_Expanded.pdf) (42 pages, 1.28 MB)
- **Subject:** Modern JavaScript (ES6+ to ES2025), Async, Browser DOM, Security & Tooling
- **Keywords:** JavaScript, ES6, ES2025, Async, Event Loop, DOM, Closures, Modules, Node.js, Testing

<details>
<summary>View all 42 pages covered in JavaScript_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **JavaScript Introduction & Runtime** | ECMAScript Standard, V8 Engine, Browser vs Node.js & Execution Overview |
| 2 | **Environment Setup & Tooling** | Script Tags (defer / module), Node.js LTS, npm Packages & DevTools Console |
| 3 | **Variables, Scope & Hoisting** | const vs let vs var, Block Scope, Temporal Dead Zone (TDZ) & globalThis |
| 4 | **Data Types & Coercion** | 7 Primitives + Object, typeof Quirks, Truthy/Falsy & Explicit Casting |
| 5 | **Numbers, BigInt & Math** | IEEE 754 Floats, NaN Safety, Numeric Separators, BigInt & Intl.NumberFormat |
| 6 | **Operators, ?? & ?. Chaining** | Strict ===, Nullish Coalescing ??, Optional Chaining ?. & Short-Circuit Logic |
| 7 | **JS Control Flow & Loops** | Guard Clauses, switch Fallthrough, for...of vs for...in & Break/Continue |
| 8 | **JS Strings & Template Literals** | Immutability, Interpolation, Tagged Templates, Modern Methods & Unicode Emojis |
| 9 | **JS Regular Expressions** | Flags (/g /i /u /d), Named Groups, Lookarounds & matchAll() |
| 10 | **JS Arrays & ES2023 Methods** | Mutating vs Copy-Safe (toSorted/toReversed/with), at(), flat & Array.from |
| 11 | **JS Array Pipelines (map/reduce)** | map, filter, reduce, some, every, ES2024 Object.groupBy & Chaining |
| 12 | **JS Objects & Cloning** | Computed Keys, Method Shorthand, Object.keys/entries, Object.hasOwn & structuredClone |
| 13 | **JS Destructuring & Spread** | Array/Object Unpacking, Renaming, Nested Defaults, Swaps & ...Rest vs ...Spread |
| 14 | **JS Map, Set & Weak Collections** | Why Map Beats Objects, Deduplication, ES2025 Set Algebra & WeakMap GC Caching |
| 15 | **JS Functions & Arrow Syntax** | Declarations vs Expressions, Arrow Functions, Defaults, Rest Args & IIFE |
| 16 | **JS Closures & Lexical Scope** | Lexical Environment Capture, Private State Factories, Memoization & Classic Loop Bug |
| 17 | **JS Call Stack & Memory Engine** | Execution Context Phases, Scope Chain, Stack Overflow & V8 Mark-and-Sweep GC |
| 18 | **JS Mastering this, call & bind** | 4 Dynamic this Rules, Arrow Lexical this, Lost Context Bug & Explicit Binding |
| 19 | **JS Prototypes & Inheritance** | [[Prototype]] Delegation Chain, new Keyword, Object.create & Property Lookup |
| 20 | **JS Modern Classes & #Private** | class, extends, super(), ES2022 #private Fields, static & Getters/Setters |
| 21 | **JS Date, Time & Intl API** | Date Month Trap, ISO-8601 UTC Strings, Intl.DateTimeFormat, RelativeTime & Temporal |
| 22 | **JS Errors & Debugging** | try/catch/finally, Custom Errors, Error cause (ES2022), DevTools & Stack Traces |
| 23 | **JS Event Loop & Microtasks** | Call Stack, Web APIs, Microtask Queue (Promises) vs Macrotask Queue & Render Order |
| 24 | **JS Promises & Combinators** | Promise States, .then/.catch/.finally, Combinators (all / allSettled / race / any) |
| 25 | **JS async / await Mastery** | Async Functions, try/catch, Sequential Waterfall Trap vs Parallel Promise.all |
| 26 | **JS Fetch API & HTTP** | GET/POST JSON, !res.ok Error Bug, AbortController Cancellation & FormData |
| 27 | **JS DOM Manipulation** | querySelectorAll, createElement, DocumentFragment, textContent vs innerHTML (XSS!) & dataset |
| 28 | **JS Events & Delegation** | Bubbling & Capturing, target vs currentTarget, Delegation Pattern, Debounce & Throttle |
| 29 | **JS Forms, URLs & Web Storage** | FormData API, Constraint Validation, URLSearchParams, localStorage vs Cookies |
| 30 | **JS Web APIs & Observers** | IntersectionObserver, ResizeObserver, MutationObserver, Clipboard, WebSockets & Workers |
| 31 | **JS Modules (ESM vs CJS)** | Named vs Default Exports, Static Tree-Shaking, Dynamic import(), Barrels & Node ESM |
| 32 | **JS Generators & Symbols** | Iterator Protocol, function* & yield, Lazy Streams, Symbol Keys & Well-Known Symbols |
| 33 | **JS Proxy, Reflect & Reactivity** | Proxy Traps (get/set/has), Vue 3 Reactivity Secret, Reflect Forwarding & Descriptors |
| 34 | **JS JSON & Serialization** | JSON.stringify/parse, Replacer & Reviver, Silent Drops, toJSON() & structuredClone |
| 35 | **JS Memory & Performance** | V8 Generational GC, 4 Classic Browser Memory Leaks, Heap Snapshots & Optimization |
| 36 | **JS Security: XSS, CSP & CORS** | Defending XSS Sinks, CSP Headers, CORS Preflight Truth & Prototype Pollution |
| 37 | **JS Node.js Essentials** | Built-In node: Prefixes, fs/promises, path, Streams pipeline, --env-file & Built-in HTTP |
| 38 | **JS Bundlers, Vite & Tooling** | Vite (ESM Dev + Rollup), Tree-Shaking, Source Maps, ESLint Flat Config & Lockfiles |
| 39 | **JS Testing (Vitest & Playwright)** | AAA Pattern, Vitest / Node --test Assertions, Mocking Fetch, Fake Timers & E2E |
| 40 | **JS Clean JS Patterns** | Strategy Lookup Maps, Pub/Sub Event Bus, Factory Pattern, Composition & Pipelines |
| 41 | **JS -> TypeScript Path** | Zero-Config // @ts-check JSDoc Types, Core TS Syntax, Unions & Narrowing |
| 42 | **JS Gotchas & JS Mastery** | Top 10 Famous JS Gotchas Explained + ES2025 Feature Watch & Final Mastery Checklist |

</details>

### React

- **Markdown Guide:** [`markdown/React_Notes.md`](./markdown/React_Notes.md) (42 pages, 119 KB)
- **PDF:** [React_Notes_Expanded.pdf](./React_Notes_Expanded.pdf) (42 pages, 1.29 MB)
- **Subject:** Modern React 19 (Hooks, Fiber, Concurrent UI, RSC, Query, Security & Testing)
- **Keywords:** React, React 19, Hooks, JSX, Fiber, TanStack Query, Zustand, RSC, Testing

<details>
<summary>View all 42 pages covered in React_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **React Introduction & Philosophy** | Declarative UI = fn(state), Fiber Reconciliation & Modern React 19 Ecosystem |
| 2 | **Project Setup & Vite** | Vite Scaffolding, Fullstack Frameworks, StrictMode & Project Structure |
| 3 | **JSX Syntax & Compilation** | JSX -> jsx() Calls, Fragments `<>`, Curly Brace Rules & Auto XSS Escaping |
| 4 | **Components & Props Flow** | PascalCase Naming, Destructuring Props, children Composition & Pure Renders |
| 5 | **Conditionals & Keyed Lists** | Ternaries, Guard Clauses, The && '0' Bug, .map() Lists & Why key={id} Matters |
| 6 | **Events & Event Handlers** | Function Reference vs Call Bug, Arguments, SyntheticEvent & Forms |
| 7 | **React useState & Batching** | State Snapshots, Automatic Batching, Updater Functions (c => c + 1) & Lazy Init |
| 8 | **React Immutable State Updates** | Why Mutations Fail Object.is, Nested Object Spreads, ES2023 Arrays & Immer |
| 9 | **React State Sharing & Key Reset** | Single Source of Truth, Derived Values During Render, Lifting Up & key={id} Reset |
| 10 | **React useReducer Architecture** | Pure Reducer Functions, Action Payloads, Discriminated Unions & State Machines |
| 11 | **React useContext & Injection** | Eliminating Prop Drilling, React 19 `<Context value>`, Splitting Context & Safe Hooks |
| 12 | **React useRef & DOM Access** | useRef vs useState, Focusing DOM Nodes, Timer IDs, Ref Callbacks & React 19 Ref Prop |
| 13 | **React useEffect & Cleanup** | Synchronizing External Systems, Dependency Array Rules & Mandatory Cleanups |
| 14 | **React You Don't Need an Effect!** | Eliminating Unnecessary Effects, Derived Values, Event Logic & Race-Free Fetch |
| 15 | **React Rules of Hooks & Internals** | Top-Level Call Rule, Why Conditionals Crash Fiber Linked Lists & ESLint Guard |
| 16 | **React Reusable Custom Hooks** | Extracting Stateful Logic (NOT Shared State!), useDebounce, useLocalStorage & useFetch |
| 17 | **React Fiber & Render Lifecycle** | Trigger -> Render -> Commit Phases, Reconciliation Diffing & Priority Lanes |
| 18 | **React Performance & Memoization** | Profile First!, React.memo, useMemo, useCallback, React Compiler & List Virtualization |
| 19 | **React Concurrent Transitions** | Non-Blocking Updates, useTransition (isPending), Async Actions & useDeferredValue |
| 20 | **React lazy(), Suspense & Portals** | Bundle Splitting, Fallback Skeletons, Avoiding Fetch Waterfalls & createPortal Modals |
| 21 | **React Error Boundaries** | Why try/catch Fails JSX, react-error-boundary, Fallback Recovery & Error Hooks |
| 22 | **React 19 New Features** | use(Promise/Context), useActionState, useOptimistic, useFormStatus, Metadata & ref Prop |
| 23 | **React Forms, Actions & Zod** | Controlled vs FormData Actions, React Hook Form + Zod Schemas & Multi-Step UX |
| 24 | **React Routing & Navigation** | Nested Layouts (`<Outlet />`), Params, URL Search State, Guards & Loaders |
| 25 | **React TanStack Query (Data)** | Server State vs UI State, useQuery Cache Keys, staleTime, Mutations & Optimistic Cache |
| 26 | **React Zustand & Global State** | State Decision Ladder, Minimal Zustand Stores, Atomic Selectors & Redux Toolkit |
| 27 | **React Styling & Design Systems** | Tailwind CSS + cn Helper, CSS Modules, Dynamic Class Traps & Headless Primitives |
| 28 | **React Server Components & SSR** | CSR vs SSR vs RSC, 'use client' Boundaries, Streaming Suspense & Hydration Fixes |
| 29 | **React Server Actions & Security** | 'use server' RPC Endpoints, Mutations, Revalidation & Mandatory Auth/Zod Defense |
| 30 | **React Accessibility (a11y)** | Semantic HTML, Keyboard Nav, Focus Traps, useId(), aria-live & Radix/React Aria |
| 31 | **React Composition Patterns** | Eliminating Prop Drilling via Slots, Compound Components (`<Tabs>`), Headless Hooks & asChild |
| 32 | **React TypeScript with React** | Typing Props, ComponentPropsWithoutRef, Events, Hooks & Generic UI Components |
| 33 | **React Animations & Transitions** | CSS Transitions, Exit Animations (AnimatePresence), Layout Motion & prefers-reduced-motion |
| 34 | **React Testing (Vitest + RTL)** | User-Centric Queries (getByRole), userEvent Interactions, Async findBy & MSW API Mocks |
| 35 | **React External APIs & Layout Effect** | useSyncExternalStore, Tearing-Free Browser Listeners, D3/Chart.js & useLayoutEffect |
| 36 | **React Debugging & DevTools** | React DevTools Inspector, Highlight Updates, Profiler Flamegraphs & Loop Diagnosis |
| 37 | **React Web Vitals & Perf** | LCP Hero Speed, CLS Zero Layout Shift, INP (<200ms) Responsiveness & Code Splitting |
| 38 | **React Auth, RBAC & Security** | HttpOnly Cookies vs Tokens, Role Guards, XSS Sinks, CSP & Safe URLs |
| 39 | **React Real-Time & Optimistic UI** | WebSocket Effect Lifecycle, Live Query Cache Sync, SSE Streaming & useOptimistic |
| 40 | **React i18n, RTL & Localization** | react-i18next Keys, Pluralization Rules, RTL Logical CSS & Intl Browser APIs |
| 41 | **React Scalable Folder Structure** | Feature-Based Colocation vs Type Folders, Shared Primitives & Clean Dependency Rules |
| 42 | **React Gotchas & Mastery** | Top 10 Famous React Bugs Quick-Fix + React 19 Readiness & Production Mastery Checklist |

</details>

### TypeScript

- **Markdown Guide:** [`markdown/TypeScript_Notes.md`](./markdown/TypeScript_Notes.md) (42 pages, 120 KB)
- **PDF:** [TypeScript_Notes_Expanded.pdf](./TypeScript_Notes_Expanded.pdf) (42 pages, 1.20 MB)
- **Subject:** TypeScript 5.x Static Typing, Generics, Narrowing, Utility Types, Zod & Config
- **Keywords:** TypeScript, TS5, Generics, Discriminated Unions, Mapped Types, Zod, tsconfig, React

<details>
<summary>View all 42 pages covered in TypeScript_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **TypeScript Introduction & Design** | Structural Type System, Zero-Cost Erasure -> JavaScript & Modern Ecosystem |
| 2 | **Setup, tsc & tsconfig.json** | Installing TypeScript, CLI Checking (tsc --noEmit), tsconfig Essentials & Runtimes |
| 3 | **Type Inference vs Annotations** | Letting TS Infer Cleanly, Parameter Rules, Empty Arrays & Const Assertions |
| 4 | **Primitives & Literal Types** | Core Primitives, String/Numeric Literals, Template Literals & strictNullChecks |
| 5 | **unknown, any, void & never** | The Type Hierarchy, Safe Top Type unknown vs Unsafe any & Exhaustive never |
| 6 | **Arrays, Tuples & readonly** | Array`<T>` vs T[], Tuple Positions, Variadic Tuples & noUncheckedIndexedAccess |
| 7 | **TS Objects & Index Signatures** | Optional Properties, readonly Fields, Record`<K, V>` & Freshness Excess Checks |
| 8 | **TS type vs interface** | Differences, Declaration Merging, Extending Performance & Team Rules |
| 9 | **TS Unions (\|) & Intersections (&)** | Combining Shapes, Handling Conflicting Keys -> never & Eliminating Boolean Soup |
| 10 | **TS Discriminated Unions** | Literal Tag Switching, Narrowing Branches & Exhaustive assertNever Guards |
| 11 | **TS Narrowing & Control Flow** | typeof, Truthiness, in Operator, instanceof, Array.isArray & Closure Traps |
| 12 | **TS Predicates, asserts & satisfies** | Custom x is T Guards, TS 5.5 Inferred Predicates, asserts Functions & satisfies |
| 13 | **TS Functions & Overloads** | Function Type Signatures, Rest/Default Params, Overloads vs Unions & Explicit this |
| 14 | **TS Enums vs as const Unions** | Why Plain String Unions & as const Objects Beat Numeric enum + Node 24 Compatibility |
| 15 | **TS Generics Core** | Type Parameters `<T>`, Call-Site Inference, Generic Interfaces, Defaults & Clean Design |
| 16 | **TS Constraints, keyof & NoInfer** | `<T extends ...>`, Type-Safe Property Lookup (keyof T), `<const T>` & TS 5.4 NoInfer |
| 17 | **TS Utility Types (Objects)** | Partial, Required, Readonly, Record, Pick vs Omit & Combining Transforms |
| 18 | **TS Utility Types (Unions & Fns)** | Exclude, Extract, NonNullable, ReturnType, Parameters, Awaited`<T>` & NoInfer |
| 19 | **TS Indexed Access Lookups** | Sub-Property Types (User['addr']['city']), Array[number] Unions & Const Dictionaries |
| 20 | **TS Mapped Types & Key Remap** | [K in keyof T], Adding/Removing +readonly / -?, Template as Remap & Filtering |
| 21 | **TS Conditional Types & infer** | T extends U ? X : Y, Naked Union Distribution, Disabling With [T] & infer Extraction |
| 22 | **TS Template Literal Types** | Combinatorial String Unions, Route Parsing With infer, Event Names & Trim Types |
| 23 | **TS Classes & Access Control** | public/private vs ES #private, override Keyword, implements Contracts & Abstract Classes |
| 24 | **TS Structural Typing & Branding** | Duck Typing, Function Parameter Contravariance & Opaque Branded ID Types |
| 25 | **TS .d.ts & Declaration Files** | How JS Libs Get Types (@types/*), declare module, Augmenting Global/Express & Env Typing |
| 26 | **TS Modules & Monorepos** | import type (verbatimModuleSyntax), NodeNext .js Rule, package.json exports & Project Refs |
| 27 | **TS Async TypeScript** | Promise`<T>`, Promise.all Tuple Inference, Generic fetch`<T>`, Abort & no-floating-promises |
| 28 | **TS Errors, Result & using** | Why catch(e) Is unknown, Subclassing Errors, Result`<T, E>` Pattern & TS 5.2 using |
| 29 | **TS Runtime Validation (Zod)** | Bridging Compile-Time vs Runtime Gap, z.infer`<typeof Schema>` & Safe API Boundaries |
| 30 | **TS Strict Config Flags** | Every Critical Flag Explained: strict, indexedAccess, verbatimModuleSyntax & erasableSyntaxOnly |
| 31 | **TS React 19 & DOM Types** | Typing React Props, ComponentPropsWithoutRef, Events, Refs & Context Safety |
| 32 | **TS Backend, APIs & ORMs** | Typed Express Request, End-to-End Inference (Hono/tRPC), Prisma/Drizzle & Node 24 |
| 33 | **TS Decorators (TS 5.0+ Spec)** | Standard ES Decorators vs Legacy experimentalDecorators, Context Hook & When to Skip |
| 34 | **TS Assertions (as) & Escape Hatches** | When as Is Valid (DOM Elements) vs Dangerous, Non-Null !, satisfies & @ts-expect-error |
| 35 | **TS Recursive Type Transforms** | DeepReadonly`<T>`, DeepPartial`<T>`, Dot-Notation Paths`<T>`, Tail Recursion & Depth Caps |
| 36 | **TS Compiler Speed & Errors** | Keeping tsc Sub-Second, interface extends vs &, Trace Profiling & Reading TS Errors |
| 37 | **TS Linting & Formatting** | typescript-eslint Type-Aware Rules, no-floating-promises, Biome Speed & Clean CI |
| 38 | **TS Type Testing & Packaging** | Vitest expectTypeOf Assertions, Negative @ts-expect-error Tests & tsup Library Builds |
| 39 | **TS Typed Design Patterns** | Typed Event Emitters, Type-State Builders, Branded Money & Type-Safe Routing |
| 40 | **TS JS to TS Migration** | 5-Phase Zero-Downtime Roadmap: allowJs, // @ts-check, strictNullChecks & File-by-File |
| 41 | **TS Error Codes Decoded** | Top 10 Cryptic TS Errors (TS2322 to TS18046) — Exact Meaning & Instant Fix |
| 42 | **TS Gotchas & TS 5.x Mastery** | Top 10 Classic TypeScript Traps + TS 5.0–5.8 Highlights & Final Checklist |

</details>

### MongoDB

- **Markdown Guide:** [`markdown/MongoDB_Notes.md`](./markdown/MongoDB_Notes.md) (42 pages, 125 KB)
- **PDF:** [MongoDB_Notes_Expanded.pdf](./MongoDB_Notes_Expanded.pdf) (42 pages, 1.39 MB)
- **Subject:** MongoDB 8 Document Model, Queries, Aggregation, Indexing, Transactions & Scaling
- **Keywords:** MongoDB, NoSQL, BSON, Aggregation, ESR Rule, Indexes, Sharding, Replica Set, Vector Search

<details>
<summary>View all 42 pages covered in MongoDB_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **MongoDB Document Model & BSON vs SQL** | Flexible BSON documents, nested data locality, and how relational concepts map to MongoDB 8.x |
| 2 | **Setup, mongosh, Compass & Atlas** | Running MongoDB 8.0 locally, connecting via URIs, and inspecting clusters visually |
| 3 | **Databases, Collections & CRUD Overview** | Lazy namespace creation, naming rules, and the core Create-Read-Update-Delete API |
| 4 | **Schema Design: Embed vs Reference** | Modeling relationships by read/write frequency, growth bounds, and cardinality |
| 5 | **BSON Types: ObjectId, Decimal128 & Dates** | Binary type codes, 12-byte ObjectId layout, exact currency arithmetic, and UUID storage |
| 6 | **Query Filters, Operators & Projections** | Matching nested documents with find(), shaping returned fields, and controlling cursors |
| 7 | **MongoDB Inserts & ordered:false** | Single and batch document inserts, _id uniqueness, and partial-failure resilience |
| 8 | **MongoDB Logical, Comparison & $expr** | Range predicates, boolean combinators, regex matching, and cross-field $expr filters |
| 9 | **MongoDB Querying Array Fields** | Matching single elements vs cross-element pitfalls, $elemMatch, $all, $size & dot-index |
| 10 | **MongoDB Document Update Operators** | Atomic in-place field mutations, numeric counters, upserts, and replaceOne semantics |
| 11 | **MongoDB Array Update Operators** | Unique sets, bounded sorted queues, conditional removals, and positional updates |
| 12 | **MongoDB bulkWrite & findOneAndUpdate** | Mixed batch writes, MongoDB 8.0 multi-collection bulkWrite, and atomic read-modify-write |
| 13 | **MongoDB Deletes & TTL Expiration** | deleteOne, deleteMany, drop() performance, and automatic time-based document eviction |
| 14 | **MongoDB Schema Validation ($jsonSchema)** | Enforcing field types, constraints, and safe rollouts inside MongoDB collections |
| 15 | **MongoDB Aggregation Pipeline** | Composable server-side data processing stages with index optimization and streaming |
| 16 | **MongoDB $match, $project & $addFields** | Filtering streams, transforming document shapes, and conditional pipeline expressions |
| 17 | **MongoDB $group & $bucket Analytics** | Aggregating streams by key, statistical accumulators, histograms, and $topN in 8.x |
| 18 | **MongoDB $unwind & Array Pipelines** | Expanding arrays safely and transforming nested lists in-place with $filter/$map/$reduce |
| 19 | **MongoDB $lookup Joins & $graphLookup** | Left outer joins, correlated sub-pipelines, and recursive hierarchy traversal |
| 20 | **MongoDB $facet, $merge & $out** | Single-pass pagination metadata, multi-branch facets, and materialized rollups |
| 21 | **MongoDB $setWindowFields Windows** | Running totals, moving averages, rankings, and lag/lead without collapsing documents |
| 22 | **MongoDB Search & $vectorSearch** | Full-text Lucene fuzzy search, HNSW vector ANN similarity, and hybrid RAG scoring |
| 23 | **MongoDB Compound Indexes & ESR** | B-tree key ordering: Equality first, Sort second, Range last for zero blocking sorts |
| 24 | **MongoDB Specialized Index Types** | Multikey arrays, partialFilterExpression, sparse vs partial, and dynamic $** wildcards |
| 25 | **MongoDB Text Indexes & Collations** | Built-in stemmed keyword search vs locale-aware case-insensitive sorting & equality |
| 26 | **MongoDB Geospatial 2dsphere Queries** | Storing GeoJSON Points/Polygons, radius queries with $nearSphere, and $geoWithin |
| 27 | **MongoDB explain('executionStats')** | Reading winningPlan trees, spotting COLLSCAN/blocking SORT, and measuring scan ratios |
| 28 | **MongoDB Profiler & Slow Queries** | Capturing slow operations in system.profile, sampling rates, and 8.0 Query Settings |
| 29 | **MongoDB Multi-Doc ACID Transactions** | ClientSession lifecycle, Snapshot isolation, transient retries, and 60s lock limits |
| 30 | **MongoDB Write & Read Concerns** | Durability acknowledgments (w, j), isolation levels, and causal session consistency |
| 31 | **MongoDB Replica Sets & Failover** | Primary-Secondary replication, Raft-like heartbeat elections, and PSS vs PSA topologies |
| 32 | **MongoDB Oplog & Read Preferences** | Idempotent local.oplog.rs replication log, lag monitoring, and readPreference routing |
| 33 | **MongoDB Sharding & Shard Keys** | Horizontal partitioning across mongos routers, config servers, and shard replica sets |
| 34 | **MongoDB Chunks & Query Routing** | 128 MiB range chunks, background balancer migrations, and targeted vs scatter-gather |
| 35 | **MongoDB Change Streams (watch)** | Real-time reactive oplog event streams with pipeline filters, resume tokens & pre-images |
| 36 | **MongoDB Time-Series & Capped Colls** | Columnar compressed buckets for IoT/metrics vs fixed-size FIFO circular buffers |
| 37 | **MongoDB Security & Encryption** | SCRAM-SHA-256 auth, least-privilege RBAC, TLS in transit, and 8.0 Queryable Encryption |
| 38 | **MongoDB Backups & PITR Recovery** | Logical BSON archives with --oplog, filesystem snapshots, and Point-in-Time Recovery |
| 39 | **MongoDB Official Drivers & ODMs** | Singleton MongoClient connection pools, Native Node vs Mongoose ODM, and PyMongo |
| 40 | **MongoDB GridFS vs Object Storage** | Chunking >16 MiB binaries in fs.files & fs.chunks vs offloading blobs to S3 + metadata URLs |
| 41 | **MongoDB WiredTiger & Performance** | Working set sizing, 50% RAM cache rule, Zstd compression, and eviction tuning |
| 42 | **MongoDB Anti-Patterns & Mastery** | Top 10 production traps to avoid and final readiness checklist across 8.x architecture |

</details>

### Java

- **Markdown Guide:** [`markdown/Java_Notes.md`](./markdown/Java_Notes.md) (42 pages, 128 KB)
- **PDF:** [Java_Notes_Expanded.pdf](./Java_Notes_Expanded.pdf) (42 pages, 1.38 MB)
- **Subject:** Modern Java 21/25 LTS, OOP, Records, Streams, Virtual Threads, JVM & Testing
- **Keywords:** Java, Java 21, OOP, Records, Sealed Classes, Streams, Virtual Threads, JVM, JUnit

<details>
<summary>View all 42 pages covered in Java_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **Java & JVM Architecture** | Write Once, Run Anywhere: Source -> Bytecode -> JIT Native Code |
| 2 | **JDK Setup, Maven & Gradle** | Tooling, Single-File Execution, JShell REPL & Build Systems |
| 3 | **Primitives, Wrappers & var** | 8 Primitive Types, Overflow Traps, Autoboxing & Type Inference |
| 4 | **Strings, Pool & Text Blocks** | Immutability, String Constant Pool, Text Blocks """ & StringBuilder |
| 5 | **Control Flow & Switch (->)** | Conditionals, Loops & Modern Switch Expressions (Arrow + yield) |
| 6 | **Arrays & Enhanced Loops** | Fixed-Size Memory Buffers, 2D Jagged Arrays & java.util.Arrays |
| 7 | **Java Methods, Overloading & Varargs** | Signatures, Pass-by-Value Semantics, Varargs & Stack Dispatch |
| 8 | **Java Classes, Constructors & static** | Object Instantiation, this Chaining, Static Members & Init Order |
| 9 | **Java Encapsulation & Immutability** | Access Modifiers, Invariants & Thread-Safe Immutable Design |
| 10 | **Java Inheritance, super & @Override** | extends, Dynamic Dispatch, Covariant Returns & final |
| 11 | **Java Interfaces & Abstract Classes** | Contracts, default/static/private Methods & Multiple Inheritance |
| 12 | **Java Records & Compact Ctors** | Transparent Data Carriers, Compact Validation & Local Records (Java 16+) |
| 13 | **Java Sealed Classes & Exhaustiveness** | Closed Type Hierarchies, permits, non-sealed & Compiler Checks (Java 17+) |
| 14 | **Java Rich Enums: Fields & Methods** | Type-Safe Singletons, Constructors, Abstract Methods & EnumMap |
| 15 | **Java Pattern Matching (21 LTS)** | instanceof Patterns, switch Type Patterns, when Guards & Record Patterns |
| 16 | **Java Inner & Anonymous Classes** | Static Nested, Non-Static Inner, Local & Anonymous Classes |
| 17 | **Java Exceptions & try-with-resources** | Checked vs Unchecked, Multi-Catch, AutoCloseable & Cause Chaining |
| 18 | **Java Generics Core & Bounded Types** | Type Safety, Generic Methods, Bounded `<T extends>` & Type Erasure |
| 19 | **Java Wildcards & PECS Rule** | Invariance, Upper/Lower Bounds & Producer-Extends Consumer-Super |
| 20 | **Java Optional`<T>` Clean Usage** | Explicit Absence for Return Types, Pipelines & Avoiding Anti-Patterns |
| 21 | **Java equals, hashCode & Ordering** | Object Equality Contract, Hash Key Safety, Comparable & Comparator |
| 22 | **Java List Internals: Array vs Linked** | Collections Hierarchy, ArrayList Growth, LinkedList & ArrayDeque |
| 23 | **Java Set, HashMap & Sequenced API** | Buckets, Collision Treeification, Map Methods & Java 21 Sequenced Ops |
| 24 | **Java Lambdas, :: & Functional API** | @FunctionalInterface, Target Typing, Method Refs & Composition |
| 25 | **Java Streams Core: Lazy Pipelines** | Source -> Intermediate Lazy Ops -> Terminal Op, flatMap & IntStream |
| 26 | **Java Streams Collectors & Grouping** | toMap, groupingBy, partitioningBy, joining & teeing |
| 27 | **Java Modern Date & Time API** | Immutable LocalDate, Instant, ZonedDateTime, Duration & Formatters |
| 28 | **Java NIO.2 File I/O: Path & Files** | Path Resolution, UTF-8 Quick Helpers, Streaming & Atomic Moves |
| 29 | **Java JSON Serialization (Jackson)** | Mapping Records, ObjectMapper Config, TypeReference & Polymorphism |
| 30 | **Java Concurrency: Pools, Locks & volatile** | ExecutorService, synchronized Monitors, volatile JMM & Deadlocks |
| 31 | **Java CompletableFuture Async Pipelines** | Non-Blocking Composition, allOf/anyOf, Timeouts & Error Recovery |
| 32 | **Java Virtual Threads & Structured API** | Project Loom M:N Scheduling, Pinning Rules & StructuredTaskScope (Java 21+) |
| 33 | **Java Atomics, ConcurrentHashMap & Locks** | Lock-Free CAS, LongAdder, ConcurrentHashMap & ReentrantLock |
| 34 | **Java Built-In HttpClient (HTTP/2)** | HTTP/2 Client, Synchronous GET/POST, Timeouts & Async Pipelines (Java 11+) |
| 35 | **Java Reflection, Annotations & Proxies** | Runtime Metadata, Custom @interface, Dynamic Proxies & Cost Tradeoffs |
| 36 | **Java JVM Memory & G1 / ZGC Collectors** | Heap Generations, Metaspace, Escape Analysis & Garbage Collection |
| 37 | **Java JPMS Modules & Build Packaging** | module-info.java, Strong Encapsulation, Build Lifecycles & jlink |
| 38 | **Java Testing: JUnit 5, AssertJ & Mockito** | Parameterized Tests, Fluent Assertions, Mocking & Test Pyramid |
| 39 | **Java Spring Boot 3: DI, Web & Records** | IoC Container, Constructor Injection, REST DTOs & ProblemDetail |
| 40 | **Java JDBC, JPA & N+1 Query Pitfalls** | PreparedStatement, Entity States, Fixing N+1 & @Transactional Rules |
| 41 | **Java Modern Design Patterns** | Builder, Lambda Strategy, Sealed Factory, Decorator & Enum Singleton |
| 42 | **Java Top 10 Bugs & Mastery** | Production Gotchas, Bug Prevention & Modern Java 21/25 Readiness Checklist |

</details>

### C#

- **Markdown Guide:** [`markdown/CSharp_Notes.md`](./markdown/CSharp_Notes.md) (42 pages, 127 KB)
- **PDF:** [CSharp_Notes_Expanded.pdf](./CSharp_Notes_Expanded.pdf) (42 pages, 1.35 MB)
- **Subject:** Modern C# 12/13 & .NET 8/9: LINQ, Async, Records, Span, Minimal APIs & EF Core
- **Keywords:** C#, .NET 8, .NET 9, LINQ, async await, Records, Span, EF Core, ASP.NET, xUnit

<details>
<summary>View all 42 pages covered in CSharp_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **C# & .NET Architecture** | From C# Source Code to Native Machine Execution in .NET 8/9 |
| 2 | **dotnet CLI & .csproj Setup** | Project Scaffolding, SDK-Style MSBuild Files & NuGet Packages |
| 3 | **Top-Level, Namespaces & Usings** | Clean File Structure with Minimal Boilerplate in Modern C# |
| 4 | **Value Types vs Reference Types** | Stack / Inline Storage vs Managed Heap, Copying & Boxing |
| 5 | **Strings, Raw Literals & StringBuilder** | Immutable Text, Interpolation, UTF-8 Literals & High-Speed Building |
| 6 | **Operators (??, ??=, is, as) & Loops** | Null-Safe Expressions, Type Checking & Iteration Control |
| 7 | **C# Methods & Parameters** | ref, out, in, params Collections, Local Functions & => |
| 8 | **C# Classes, Properties & Ctors** | get, init, required Modifiers & C# 12 Primary Constructors |
| 9 | **C# Inheritance & Polymorphism** | virtual, override, abstract, sealed & Devirtualization |
| 10 | **C# Interfaces & Explicit Impl** | Contracts, Multiple Interfaces, DIMs & Static Abstracts |
| 11 | **C# Records & Record Structs** | Value-Based Equality, Immutability & with Nondestructive Mutation |
| 12 | **C# Pattern Matching** | Switch Expressions, Property, Relational & List Patterns |
| 13 | **C# Nullable Reference Types** | #nullable enable Flow Analysis & The Null-Forgiving ! Trap |
| 14 | **C# Exceptions & Guard Helpers** | when Filters, Preserving Stack Traces & Modern ThrowIf Helpers |
| 15 | **C# Generics & Generic Math** | Type Constraints, Variance (in/out) & INumber`<T>` in .NET 8/9 |
| 16 | **C# Delegates, Lambdas & Events** | Action, Func, Default Lambda Params, Events & Closure Traps |
| 17 | **C# LINQ Part 1: Core Pipelines** | Deferred Execution, Filtering, Projection & Ordering |
| 18 | **C# LINQ Part 2: Grouping & Traps** | GroupBy, SelectMany, Chunk, .NET 9 CountBy & Multi-Enum Trap |
| 19 | **C# Collections & Frozen Types** | List, Dictionary, HashSet, PriorityQueue & .NET 8 FrozenDictionary |
| 20 | **C# Extensions & Collection Expr** | this Extension Methods & C# 12/13 [1, 2, ..x] Collection Expressions |
| 21 | **C# Value Tuples & Deconstruction** | Lightweight Multi-Return (int Id, string Name) & Deconstruct() |
| 22 | **C# Index (^) & Range (..)** | From-End Indexing (^1), Slicing (1..4) & Zero-Alloc Span Slices |
| 23 | **C# IDisposable & using** | Deterministic Cleanup, using Declarations & IAsyncDisposable |
| 24 | **C# Span`<T>` & Zero-Allocation** | ReadOnlySpan`<T>`, stackalloc, Memory`<T>` & SearchValues`<T>` |
| 25 | **C# async & await Internals** | State Machines, Task vs ValueTask & Why async void Kills Apps |
| 26 | **C# Parallel Tasks & Channels** | Task.WhenAll, .NET 9 WhenEach, CancellationToken & Channel`<T>` |
| 27 | **C# File I/O & System.Text.Json** | Async File Streams, JSON Options & AOT-Safe Source Generators |
| 28 | **C# Date, TimeProvider & Regex** | DateOnly, TimeOnly, Testable TimeProvider & [GeneratedRegex] |
| 29 | **C# Dependency Injection** | Singleton, Scoped, Transient, Keyed Services & Captive Trap |
| 30 | **C# Minimal APIs & TypedResults** | MapGroup, Parameter Binding, Endpoint Filters & TypedResults |
| 31 | **C# Middleware & ExceptionHandler** | Request Pipeline Ordering & .NET 8+ IExceptionHandler |
| 32 | **C# Entity Framework Core 8/9** | DbContext, AsNoTracking, ExecuteUpdateAsync & Complex Types |
| 33 | **C# EF Core Perf & Migrations** | Fixing N+1 Queries, Split Queries, Compiled Queries & Migrations |
| 34 | **C# Config & IOptions`<T>`** | IConfiguration, Options Pattern, DataAnnotations & ValidateOnStart |
| 35 | **C# Logging & OpenTelemetry** | Structured ILogger, [LoggerMessage], Serilog & OTel Observability |
| 36 | **C# Testing: xUnit & NSubstitute** | AAA Tests, [Theory], Mocking with NSubstitute & WebApplicationFactory |
| 37 | **C# Memory, GC & Native AOT** | Generational GC (Gen 0/1/2, LOH) & .NET 8/9 Native AOT Publishing |
| 38 | **C# Thread-Safe Concurrency** | C# 13 Lock, Interlocked, ConcurrentDictionary & SemaphoreSlim |
| 39 | **C# Result Pattern vs Exceptions** | Explicit Error Modeling, Railway Chaining & TypedResults Mapping |
| 40 | **C# Architecture Patterns** | Clean Architecture Layers vs Vertical Slice Architecture |
| 41 | **C# Attributes & Source Gens** | Custom Attributes, Reflection Costs & Roslyn Source Generators |
| 42 | **C# Top 10 Gotchas & Mastery** | Production Bug Killers & Final Modern .NET 8/9 Checklist |

</details>

### Git

- **Markdown Guide:** [`markdown/Git_Notes.md`](./markdown/Git_Notes.md) (42 pages, 95 KB)
- **PDF:** [Git_Notes_Expanded.pdf](./Git_Notes_Expanded.pdf) (42 pages, 1.20 MB)
- **Subject:** Git Architecture, Branching, Rebase, Reflog Recovery, Worktrees & Workflows
- **Keywords:** Git, Version Control, Rebase, Cherry-Pick, Reflog, Bisect, Worktree, GitHub Flow, Hooks

<details>
<summary>View all 42 pages covered in Git_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **What Is Git & Snapshot Model** | Distributed Version Control, Content Addressing & Why Snapshots Beat File Deltas |
| 2 | **Install & Global Configuration** | Modern Git 2.4x+ Defaults, Identity, Editors, Config Precedence & Conditional Profiles |
| 3 | **The 3 Areas Architecture** | Understanding Working Tree, Staging Index, Local Repository & Remote Sync Flows |
| 4 | **Init, Clone, Status, Add & Commit** | Creating Repositories, Reading Short Status Codes & Building Clean Local Commits |
| 5 | **Reading History, Switch & Restore** | Visualizing Commit Graphs, Inspecting Snapshots & Using Modern Git 2.23+ Navigation |
| 6 | **.gitignore Rules & Stop Tracking** | Pattern Syntax, Hierarchy, Debugging Ignored Files & Untracking Committed Secrets |
| 7 | **Git Interactive Hunk Staging** | Craft Surgical Atomic Commits with git add -p & git restore -p |
| 8 | **Git Inspecting Diffs** | Compare Working Tree, Staging Index, Commits & Pull Request Branches Precisely |
| 9 | **Git Branches & HEAD Pointer** | How Branches Work Internally as 41-Byte SHA Pointers & Clean Branch Management |
| 10 | **Git Merging Strategies** | Fast-Forward Pointer Slides vs 3-Way Merge Commits, --no-ff & --squash |
| 11 | **Git Resolving Merge Conflicts** | Reading Conflict Markers, zdiff3 Context, Choosing Sides & Safe Abort |
| 12 | **Git Remotes: Fetch vs Pull** | How origin/main Tracking Refs Work & Safe Pull Workflows (--ff-only / --rebase) |
| 13 | **Git Pushing Safely** | Upstream Tracking, push.autoSetupRemote & --force-with-lease vs --force |
| 14 | **Git Fork & Upstream Workflow** | Contributing to Open-Source Repos: Upstream Syncing, Rebasing & Clean PRs |
| 15 | **Git Undo Decision Matrix** | Choosing Between git restore, git revert, git reset & git reflog Every Time |
| 16 | **Git Reset: Soft, Mixed & Hard** | Exact Effects of --soft, --mixed & --hard Across Branch, Staging Index & Disk |
| 17 | **Git Revert: Public History Undo** | Safely Undoing Pushed Commits, Ranges & Merge Commits (-m 1) Without Rewriting History |
| 18 | **Git Reflog: Time Machine** | Recovering Lost Commits, Deleted Branches & Botched Rebases with git reflog |
| 19 | **Git Stash Mastery** | Shelving Work-in-Progress Cleanly with push -m, -u, -p, apply, pop & branch |
| 20 | **Git Cherry-Pick Selective Commits** | Copying Specific Bugfixes or Patches Across Branches Without Merging Unrelated Work |
| 21 | **Git Rebase & --onto Diagrams** | Linear Branch Updates, Transplanting Sub-Branches & Stacked PRs (--update-refs) |
| 22 | **Git Interactive Rebase** | Polishing Local Commits Before PR Review: squash, fixup, reword, drop & autosquash |
| 23 | **Git Bisect: Bug Search** | Pinpoint the Exact Regression Commit in O(log2 N) Steps Manual or Automated |
| 24 | **Git Blame & Pickaxe Search** | Code Archaeology with -w, -C, -L Line History & Pickaxe -S / -G Diff Search |
| 25 | **Git Worktree Parallel Branches** | Check Out Multiple Branches Simultaneously Without Stashing or Re-Cloning |
| 26 | **Git Tags & Releases** | Annotated vs Lightweight Tags, Semantic Versioning & Safe Tag Publishing |
| 27 | **Git Conventional Commits & Hygiene** | Structured Commit Messages, Atomic Commits & Automated Changelog / SemVer Generation |
| 28 | **Git Client & CI Hooks** | Automating Linting, Secret Checks & Commitlint with Husky, Lefthook & lint-staged |
| 29 | **Git Cleanup, Shallow & Sparse** | Safely Deleting Untracked Files (clean -nd) & Scaling Huge Repos with Partial/Sparse Clones |
| 30 | **Git Submodules, Subtrees & Monorepo** | Choosing the Right Architecture for Shared Code Across Projects & Teams |
| 31 | **Git Internals: Objects & DAG** | How Blobs, Trees, Commits, Packfiles & Content-Addressed Hashing Power .git/ |
| 32 | **Git Merge vs Rebase vs Squash** | Choosing the Right PR Integration Strategy for Clean History, Bisect & Audits |
| 33 | **Git Team Branching Workflows** | Comparing GitHub Flow, Trunk-Based Development & GitFlow for Modern CI/CD |
| 34 | **Git LFS & Purging Secrets** | Handling Large Binaries with Git LFS & Scrubbing Leaked Keys via git filter-repo |
| 35 | **Git SSH/GPG Commit Signing** | Cryptographic Commit & Tag Verification, SSH Keys (Git 2.34+) & Verified Badges |
| 36 | **Git Power Aliases & Tools** | High-ROI .gitconfig Aliases, git rerere Conflict Memory, delta Pager & lazygit TUI |
| 37 | **Git Fixing Detached HEAD** | Understanding Detached HEAD State & Rescuing Commits in Every Scenario |
| 38 | **Git Rebase Conflicts & --abort** | Why Rebase Conflicts Flip --ours/--theirs, Step-by-Step Recovery & Safety Nets |
| 39 | **Git Line Endings & .gitattributes** | Stopping CRLF vs LF Phantom Diffs Across Windows, macOS & Linux with .gitattributes |
| 40 | **Git PR Review & CI Hygiene** | Authoring Fast-Review PRs, CODEOWNERS, Protected Branches & gh CLI Automation |
| 41 | **Git Top 10 Disasters Playbook** | Calm, Exact Step-by-Step Recovery Commands for Every Classic Git Emergency |
| 42 | **Git Pro Mastery Checklist** | Complete Competency Roadmap & Modern Production ~/.gitconfig Starter Profile |

</details>

### Docker

- **Markdown Guide:** [`markdown/Docker_Notes.md`](./markdown/Docker_Notes.md) (42 pages, 110 KB)
- **PDF:** [Docker_Notes_Expanded.pdf](./Docker_Notes_Expanded.pdf) (42 pages, 1.27 MB)
- **Subject:** Docker Containers, Dockerfiles, Multi-Stage Builds, BuildKit, Compose, Networking & Security
- **Keywords:** Docker, Containers, Dockerfile, Multi-Stage, BuildKit, Compose, Volumes, Bridge Network

<details>
<summary>View all 42 pages covered in Docker_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **Docker & Container Philosophy** | Containers vs Virtual Machines, OS Isolation (Namespaces & cgroups) & Portability |
| 2 | **Docker Architecture & Daemon** | Docker CLI -> REST API -> dockerd -> containerd -> runc Flow & Registries |
| 3 | **Installation & Dev Setup** | Linux Engine vs Windows WSL2, File Sync Speed Traps & Docker Contexts |
| 4 | **Core Container Lifecycle** | pull, run, ps, stop, kill, rm, Images & Container State Transitions |
| 5 | **Images, Layers & OverlayFS** | Read-Only Stacked Layers, Content Hash Reuse & Writable Container Layer |
| 6 | **Interactive Container Lab** | Running Services Detached (-d), Interactive Shells (-it), Port Binding & Logs |
| 7 | **Docker Live Container Debugging** | exec Root/Shell, Streaming Logs, JSON inspect Go-Templates & Resource stats |
| 8 | **Docker Dockerfile Instructions** | FROM, WORKDIR, COPY, RUN, ENV, EXPOSE, USER & Complete Build Anatomy |
| 9 | **Docker Layer Caching Mastery** | How Cache Invalidation Cascades, Dependency Order & Rebuilding Fast (5s vs 5m!) |
| 10 | **Docker ENTRYPOINT, CMD & PID 1** | Exec Array Form vs Shell Form, Graceful SIGTERM Shutdown & Combining Entrypoint + CMD |
| 11 | **Docker ENV, ARG & Build Secrets** | Build-Time ARG vs Runtime ENV, Why NEVER to Bake Secrets in Images & Secret Mounts |
| 12 | **Docker .dockerignore & Context** | Shrinking Build Context From 2 GB -> 2 MB, Stopping node_modules/Secret Leaks |
| 13 | **Docker COPY vs ADD & Workdirs** | Why COPY Wins 99% of Time, Hidden ADD Surprises, Trailing Slashes & --chown |
| 14 | **Docker Tagging & Registries** | The :latest Floating Trap, Semantic & Git-SHA Tags, Digest Pinning & Push Flow |
| 15 | **Docker Multi-Stage Builds** | Separating Compilers From Production Runtime -> Shrinking 1.2 GB Images Down to 15 MB! |
| 16 | **Docker Base Image Selection** | Full Debian vs -slim vs -alpine (musl) vs Distroless vs Scratch Trade-Offs |
| 17 | **Docker BuildKit Power Features** | Cache Mounts (--mount=type=cache), Bind Mounts, Parallel Stages & Bake HCL |
| 18 | **Docker Multi-Arch Builds (buildx)** | Apple Silicon M1–M4 ARM64 vs Cloud x86_64 AMD64, Manifest Lists & Cross-Compile |
| 19 | **Docker Volumes, Binds & tmpfs** | Where Persistent DB Data Lives, Bind Mounts for Local Dev & Read-Only Flags |
| 20 | **Docker Volume Backup & Ops** | Listing, Inspecting, Avoiding Accidental Prune Data Loss & Tar Backup/Restore |
| 21 | **Docker Networking & Service DNS** | User-Defined Bridge vs Default Bridge, Internal DNS Names, Host & Host.Docker.Internal |
| 22 | **Docker Port Mapping & Firewalls** | -p Host:Container Syntax, 127.0.0.1 Local Binding & The UFW Public Exposure Trap |
| 23 | **Docker Compose v2 Basics** | Declarative compose.yaml Stacks, up/down/logs/exec CLI & Auto Network Wiring |
| 24 | **Docker Compose Health & Startup** | Why depends_on Alone Fails Race Conditions & Proper service_healthy Readiness Checks |
| 25 | **Docker Compose Dev & Profiles** | Docker Compose develop.watch Sync, Bind Mount Traps & Optional Service Profiles |
| 26 | **Docker Language Dockerfiles** | Production Multi-Stage Recipes for Node/React, Python, Go & Java/.NET |
| 27 | **Docker Resource Limits & Restarts** | --memory, --cpus, Preventing Host RAM Starvation, Restart Policies & Graceful Stop |
| 28 | **Docker Container Security Core** | Non-Root USER, Never Mount docker.sock, Read-Only RootFS & Dropping Capabilities |
| 29 | **Docker CVE Scanning & SBOMs** | Docker Scout, Trivy CVE Scans, Fixing Base Image CVEs & Cosign Image Signing |
| 30 | **Docker Logging & Disk Hygiene** | json-file Log Rotation Trap (max-size/max-file!), docker system df & Safe Pruning |
| 31 | **Docker Forensics & Tools** | Testing Images With Dive, Network Packet Sniffing Sidecars & Container Debuggers |
| 32 | **Docker Advanced Host Security** | Rootless Docker Daemon, Seccomp Syscall Profiles, Docker Secrets & Resource Defense |
| 33 | **Docker Podman & Ecosystem** | Docker Desktop vs Podman (Daemonless/Rootless), OrbStack, Colima & containerd |
| 34 | **Docker Testcontainers in Testing** | Spinning Up Clean Ephemeral Postgres, Redis & Kafka Containers Directly From Unit Tests |
| 35 | **Docker in CI/CD Pipelines** | GitHub Actions build-push-action, GHA Layer Cache (type=gha) & Pushing to GHCR |
| 36 | **Docker Scaling & Orchestration** | Single-Host Compose vs Managed PaaS (Cloud Run / ECS) vs Docker Swarm vs Kubernetes |
| 37 | **Docker Reverse Proxy & HTTPS** | Caddy / Traefik Automatic Let's Encrypt SSL, Routing Multiple Containers Safely |
| 38 | **Docker Running Databases Safely** | Init Scripts, Major Version Upgrade Traps, shm_size Memory & Connection Resilience |
| 39 | **Docker Build & Pull Performance** | Trimming 1 GB Images, Build Context Hygiene, Parallel Multi-Stage & Cold-Start Speed |
| 40 | **Docker Dev Containers & Tooling** | Consistent Team Onboarding via .devcontainer.json, VS Code Integration & Tools |
| 41 | **Docker Top 10 Mistakes Decoded** | Production Outages, Security Breaches, Slow Builds & Exact Root-Cause Fixes |
| 42 | **Docker Mastery Checklist** | Production Readiness Audit Across Builds, Security, Compose, Networking & Operations |

</details>

### Go

- **Markdown Guide:** [`markdown/Go_Notes.md`](./markdown/Go_Notes.md) (42 pages, 77 KB)
- **PDF:** [Go_Notes_Expanded.pdf](./Go_Notes_Expanded.pdf) (42 pages, 0.93 MB)
- **Subject:** Modern Go (1.23/1.24): Slices, Interfaces, Errors, Goroutines, Channels, Context & Backend APIs
- **Keywords:** Go, Golang, Goroutines, Channels, Generics, Context, slog, HTTP, Testing, Concurrency

<details>
<summary>View all 42 pages covered in Go_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **What Is Go & Philosophy** | Compiled Speed + Static Safety + Native Concurrency Without Complex Boilerplate |
| 2 | **Go Toolchain & Modules** | Built-In Compiler, Formatter, Test Runner, Linter (go vet) & go.mod Dependencies |
| 3 | **Variables, Zero Values & Types** | Short Declarations (:=), Predictable Zero Values, Runes vs Bytes & iota Enums |
| 4 | **Control Flow & defer** | Single for Keyword, Go 1.22 Integer Ranges, Auto-Break switch & LIFO Cleanup |
| 5 | **Arrays & Slices Internals** | 24-Byte Slice Header (ptr, len, cap), Backing Array Aliasing & slices Stdlib |
| 6 | **Maps & UTF-8 Strings** | Comma-Ok Lookup, Random Iteration Order, nil Map Panic, Runes & strings.Builder |
| 7 | **Go Pointers & Escape Analysis** | *T & &x, Stack vs Heap Allocation & Choosing Value vs Pointer Semantics |
| 8 | **Go Structs, Embedding & Tags** | Composition Over Inheritance, Promoted Fields & Serialization Metadata Tags |
| 9 | **Go Functions, Multi-Return & Closures** | (T, error) Returns, Variadic ...T, First-Class Funcs & Named Return Pitfalls |
| 10 | **Go Methods: Value vs Pointer** | Receiver Mechanics, Interface Method Sets, Consistency & nil Receivers |
| 11 | **Go Interfaces & Nil Trap** | Implicit Duck Typing, Small Interface Design & (type, value) Representation |
| 12 | **Go Type Assertions & Switches** | Unwrapping Interface Values Safely With comma-ok, Type Switches & When To Use any |
| 13 | **Go Generics & Type Constraints** | Type Parameters [T C], Union Constraints ~int, cmp.Ordered & Generic Aliases |
| 14 | **Go Error Handling Philosophy** | Errors Are Values: Wrapping With %w, Sentinel Errors & Custom Error Structs |
| 15 | **Go Error Inspection & Panic Rules** | Traversing Error Chains With errors.Is/As, Multi-Errors (Join) & When Panic Is Allowed |
| 16 | **Go Packages & Project Layout** | Exported Identifiers, Compiler-Enforced internal/, Flat Packages & Avoiding init() |
| 17 | **Go Iterators (iter) & Stdlib (1.23+)** | Push Iterators (range-Over-Func), iter.Seq, slices.Collect & maps.Keys |
| 18 | **Go Memory & Garbage Collector** | Tri-Color Concurrent GC, Tuning GOGC vs GOMEMLIMIT & Low-Allocation Idioms |
| 19 | **Go File I/O, Streams & embed** | io.Reader/io.Writer Pipelines, Buffered Streaming (bufio), os.Root (1.24) & //go:embed |
| 20 | **Go JSON Encoding & Struct Tags** | Streaming Decoders, Tag Modifiers (omitempty, Go 1.24 omitzero) & Strict Parsing |
| 21 | **Go Time, Durations & Timers** | Reference Layout 2006-01-02, Monotonic Clocks & Timer Memory Leaks |
| 22 | **Go Goroutines & GMP Scheduler** | 2 KB Growable Stacks, M:N Kernel Thread Multiplexing, Work Stealing & Preemption |
| 23 | **Go Channels & Close Semantics** | CSP Synchronization, Unbuffered Handoff vs Buffered Queues & Channel Axioms |
| 24 | **Go select, Timeouts & Pools** | Multiplexing Multiple Channels, Cancellation Paths & Bounded Worker Pool Pattern |
| 25 | **Go sync Primitives & Atomics** | Protecting State With Mutex/RWMutex, WaitGroup, sync.OnceValue & sync/atomic |
| 26 | **Go Races, Leaks & errgroup** | Catching Data Races (-race), Eliminating Goroutine Leaks & Structured Concurrency |
| 27 | **Go context & Graceful Shutdown** | Deadline Propagation, Cancellation Trees, Request Values & Zero-Drop Server Drain |
| 28 | **Go net/http & Go 1.22 Routing** | Method Routing GET /items/{id}, Path Params, Custom Clients & DefaultClient Trap |
| 29 | **Go Middleware & Hardened Server** | Composable func(http.Handler) http.Handler, Slowloris Timeouts & Request Size Guards |
| 30 | **Go Structured Logging (log/slog)** | JSON Production Logs, Typed Attributes, Dynamic LevelVar & Context Correlation |
| 31 | **Go SQL & database/sql Pooling** | Built-In Connection Pool Tuning, Context Queries, Transactions & sqlc Codegen |
| 32 | **Go Testing & Table-Driven Tests** | *_test.go Conventions, Subtests t.Run, t.Helper(), t.Cleanup() & httptest |
| 33 | **Go Benchmarks, Fuzzing & Coverage** | Go 1.24 b.Loop(), -benchmem Alloc Tracking & Native testing.F Fuzz Testing |
| 34 | **Go Profiling (pprof) & Tracing** | Live CPU & Heap Flamegraphs, Goroutine Dumps & Execution Traces Without Guessing |
| 35 | **Go Caching & Resilience Patterns** | singleflight Stampede Collapse, Token Bucket Rate Limiting & Jittered Retries |
| 36 | **Go gRPC & Protocol Buffers** | Typed .proto Contracts, Generated Go Stubs, Streaming RPCs & Interceptors |
| 37 | **Go CLIs, exec & Cross-Compile** | Subprocess Safety With exec.CommandContext, flag / Cobra & Single-Command Cross Builds |
| 38 | **Go Production Go Dockerfiles** | Multi-Stage Builds, Layer Caching, Non-Root distroless/scratch & ~12 MB Images |
| 39 | **Go Security & Static Analysis** | Call-Graph Vulnerability Scanning (govulncheck), golangci-lint & go tool (Go 1.24) |
| 40 | **Go Idioms & Patterns Cheat Sheet** | Functional Options, Dependency Injection Without Containers & Clean Request Flow |
| 41 | **Go Top 10 Go Mistakes & Traps** | Subtle Language & Production Pitfalls That Catch Even Experienced Engineers |
| 42 | **Go Production Mastery Checklist** | Everything Needed To Ship Fast, Safe, Maintainable Modern Go Services |

</details>

### Next.js

- **Markdown Guide:** [`markdown/Nextjs_Notes.md`](./markdown/Nextjs_Notes.md) (42 pages, 78 KB)
- **PDF:** [Nextjs_Notes_Expanded.pdf](./Nextjs_Notes_Expanded.pdf) (42 pages, 0.90 MB)
- **Subject:** Next.js 15 App Router, Server Components, Caching, Server Actions, Auth & Deployment
- **Keywords:** Next.js 15, App Router, RSC, Server Actions, SSR, SSG, ISR, Caching, Middleware, Vercel

<details>
<summary>View all 42 pages covered in Nextjs_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **What Is Next.js & App Router** | Full-Stack React Framework: Server Components, Hybrid Rendering, Actions & Routing |
| 2 | **Setup, Config & Structure** | create-next-app, next.config.ts, TypeScript Setup & Clean src/ Organization |
| 3 | **App Router File Conventions** | Special Files (page, layout, loading, error), Nested Wrapping & Route Groups |
| 4 | **Dynamic Routes & Async Params** | Next.js 15 Promise params/searchParams, Catch-All Slugs & generateStaticParams |
| 5 | **Navigation & Prefetching** | next/link Soft Transitions, usePathname/useRouter, Scroll & Server redirect() |
| 6 | **Rendering Strategies Overview** | Static Build, Incremental ISR, Dynamic SSR, Streaming & Partial Prerendering (PPR) |
| 7 | **Next.js React Server Components (RSC)** | Zero Client JS, Direct Backend Queries, Async Components & Serialization Rules |
| 8 | **Next.js Client Components & Slots** | 'use client' Boundary Semantics, Leaf Island Principle & Server-Inside-Client Slot Pattern |
| 9 | **Next.js Fonts & Styling (next/font)** | Zero-CLS Self-Hosted Google/Local Fonts, Tailwind CSS & CSS Modules in RSC |
| 10 | **Next.js Image Perf (next/image)** | AVIF/WebP Conversion, Preventing CLS, sizes Attributes, priority LCP & remotePatterns |
| 11 | **Next.js Metadata API, SEO & Sitemaps** | Static metadata, Dynamic generateMetadata, sitemap.ts, robots.ts & OG Images |
| 12 | **Next.js Streaming & `<Suspense>`** | Eliminating Slow Data Waterfalls With Incremental HTML Chunks & Partial Skeletons |
| 13 | **Next.js Errors, error.tsx & notFound** | Granular Recovery Boundaries, Digest Hashes, global-error.tsx & 404 Handling |
| 14 | **Next.js Parallel & Intercepting Routes** | @slot Multi-Pane Dashboards, Shareable URL Modals (.)photo & default.tsx Rules |
| 15 | **Next.js Route Handlers (route.ts)** | REST/Webhook Endpoints With Standard Request/Response, Next 15 GET Default & Signatures |
| 16 | **Next.js Server Actions ('use server')** | RPC Mutations Without API Boilerplate, Security Rules, Validation & Revalidation |
| 17 | **Next.js React 19 Forms & Optimistic UI** | useActionState Field Errors, useFormStatus Pending Indicators & useOptimistic |
| 18 | **Next.js 15 Caching Architecture** | The 4 Cache Layers, Next 15 Uncached Defaults (fetch / GET / Client) & Opt-In Knobs |
| 19 | **Next.js Revalidation & React.cache** | Surgical revalidateTag vs revalidatePath, unstable_cache & Per-Request Memoization |
| 20 | **Next.js Cookies, Headers & Dynamic APIs** | Next 15 Async await cookies()/headers(), Setting HttpOnly Cookies & Draft Previews |
| 21 | **Next.js Middleware (middleware.ts)** | Edge Pre-Routing Guards, config.matcher, Rewrites, A/B Cookies & Critical Limitations |
| 22 | **Next.js Data Fetching & Waterfalls** | Server-Side Colocation, Promise.all, Preload Pattern & Replacing Client useEffect |
| 23 | **Next.js Databases & ORM Pooling** | Drizzle / Prisma Singleton (globalThis), Dev HMR Connection Leaks & Serverless Pools |
| 24 | **Next.js Security & Data Access Layer** | Defense-in-Depth Auth Verification, server-only, DTO Projection & Preventing Prop Leaks |
| 25 | **Next.js Authentication & Session Flows** | HttpOnly Cookie Sessions, Auth.js / BetterAuth / Custom JWT, RBAC & Re-Checking Layouts |
| 26 | **Next.js Environment Variables & Secrets** | Server-Only process.env, Build-Time NEXT_PUBLIC_* Inlining & Boot Schema Validation |
| 27 | **Next.js i18n, Redirects & Rewrites** | Subpath [locale] Routing, Accept-Language Negotiation & next.config.ts Rules |
| 28 | **Next.js Validation & File Uploads** | Zod Type-Safe Server Actions & Direct Presigned S3/R2 Uploads Skipping Server Limits |
| 29 | **Next.js Performance & Bundle Tuning** | @next/bundle-analyzer, next/dynamic Lazy Charts, Tree Shaking & React Compiler |
| 30 | **Next.js Testing (Vitest + Playwright)** | Unit-Testing DAL/Actions & Client Components vs Real Full-Stack Playwright E2E |
| 31 | **Next.js Observability & instrumentation** | Boot Hook instrumentation.ts, OpenTelemetry Traces, onRequestError & Health Routes |
| 32 | **Next.js Deployment & standalone Mode** | Serverless Edge CDN vs Self-Hosted Docker Containers With .next/standalone |
| 33 | **Next.js Production Next.js Dockerfile** | 3-Stage Alpine Build (deps -> builder -> runner), Non-Root User & Static Assets |
| 34 | **Next.js Scaling Cache Across Pods** | Fixing Split-Brain ISR & revalidateTag Across Multiple Containers Using Redis cacheHandler |
| 35 | **Next.js Node.js vs Edge Runtime** | Choosing Between Full Node API Compatibility & Ultra-Fast Cold-Start V8 Isolates |
| 36 | **Next.js Static Export & Background Work** | Pure HTML/JS Hosting (output: 'export') Limitations & Reliable Webhook / Cron Jobs |
| 37 | **Next.js Fixing Hydration Mismatches** | Root Causes (Date.now(), window, Invalid HTML Nesting) & Next 15 Enhanced Diff Viewer |
| 38 | **Next.js Next 14 -> 15 Upgrade Guide** | Automated Codemod CLI, Async Request APIs, Uncached fetch & React 19 Changes |
| 39 | **Next.js Clean Next.js Architecture** | Separating Routing (app/), Data Access (dal/), Features (features/) & Shared UI |
| 40 | **Next.js Rendering & Caching Cheat Sheet** | Exact Segment Exports & Fetching Patterns For Every Common Application Scenario |
| 41 | **Next.js Top 10 Next.js Mistakes & Traps** | Real Security, Caching, Performance & Next.js 15 Upgrade Bugs To Avoid Every Time |
| 42 | **Next.js Production Mastery** | Pre-Launch Architecture, Security, Core Web Vitals & Deployment Readiness Checklist |

</details>

### Node.js

- **Markdown Guide:** [`markdown/Nodejs_Notes.md`](./markdown/Nodejs_Notes.md) (42 pages, 73 KB)
- **PDF:** [Nodejs_Notes_Expanded.pdf](./Nodejs_Notes_Expanded.pdf) (42 pages, 0.80 MB)
- **Subject:** Modern Node.js 22/24 Architecture, Event Loop, ESM, Streams, APIs, Security & Ops
- **Keywords:** Node.js, Node 24, libuv, Event Loop, Streams, ESM, Express, Fastify, Testing, Security

<details>
<summary>View all 42 pages covered in Nodejs_Notes_Expanded.pdf</summary>

| Page | Topic | Subtitle / Concepts |
|---:|---|---|
| 1 | **What Is Node.js & Architecture** | V8 Engine + libuv Non-Blocking Event-Driven I/O + Single-Language Full Stack |
| 2 | **Modern Node CLI & Native TS** | --watch, --env-file, --run, --experimental-strip-types (Node 22/24 Native TS) |
| 3 | **ESM vs CommonJS & Interop** | import/export, node: Prefixes, import.meta.dirname & require(esm) (Node 22/24) |
| 4 | **package.json & Lockfiles** | npm ci Deterministic Builds, exports Encapsulation, SemVer & Supply-Chain Safety |
| 5 | **Async JS: Promises & await** | Non-Blocking Concurrency, Promise.all vs allSettled, util.promisify & Rejection Safety |
| 6 | **process, Env & Exit Semantics** | process.env, Standard Streams (stdin/stdout/stderr), exitCode & Flushing Logs |
| 7 | **Node.js Event Loop Phases Deep Dive** | Timers -> Poll -> Check (setImmediate), Plus Microtask & process.nextTick Priority |
| 8 | **Node.js Never Block the Event Loop!** | CPU Starvation, libuv Thread Pool Bottlenecks (UV_THREADPOOL_SIZE) & ReDoS Risks |
| 9 | **Node.js Buffer & Binary Data Safety** | Subclasses of Uint8Array, alloc vs allocUnsafe Leak Risk, Base64 & Encoding |
| 10 | **Node.js File System (fs) & path Safety** | Promise APIs, path.join vs resolve, Preventing ../ Traversal & Atomic Writes |
| 11 | **Node.js EventEmitter & AbortSignal** | Unbound 'error' Crash Rule, Memory Leak Listeners, events.once & Cancellation |
| 12 | **Node.js Streams & pipeline()** | Constant-Memory Large I/O, Why .pipe() Leaks & Built-In Backpressure Handling |
| 13 | **Node.js HTTP Clients: fetch() & Undici** | Native Global fetch, AbortSignal.timeout(), Status Checks & Undici Keep-Alive |
| 14 | **Node.js HTTP Servers: Fastify vs Express** | Node http Defaults & Timeouts, Express 5 Async Support vs Schema-Validated Fastify |
| 15 | **Node.js REST Validation & Error Shapes** | Boundary Validation With Zod, RFC 9457 Problem Details & Idempotency Keys |
| 16 | **Node.js API Hardening, CORS & Limits** | Helmet Headers, Strict CORS Allowlists, trust proxy Trap & Token-Bucket Rate Limits |
| 17 | **Node.js Cryptography & Auth (node:crypto)** | Built-In crypto.scrypt, Argon2id, timingSafeEqual, CSPRNG Tokens & JWT Refresh Flows |
| 18 | **Node.js Worker Threads & Child Process** | Offloading Heavy CPU via worker_threads Pools & Safe execFile Without Shell Injection |
| 19 | **Node.js Redis Caching & Job Queues** | Cache-Aside Pattern, KEYS * Outage Trap & Reliable Async Retries With BullMQ |
| 20 | **Node.js Databases & Connection Pooling** | Singleton Pools, Parameterized Queries, Clean try/finally Transactions & N+1 Fixes |
| 21 | **Node.js Graceful Shutdown (SIGTERM)** | Zero-Drop Kubernetes Rollouts, Draining Active HTTP Requests & Closing DB Pools |
| 22 | **Node.js Native Testing (node:test)** | Zero-Dependency Suites, node:assert/strict, Built-In mock.timers & Coverage |
| 23 | **Node.js Integration & HTTP Mocking** | Fastify .inject(), undici.MockAgent HTTP Interception & Real Testcontainers DBs |
| 24 | **Node.js Logging & AsyncLocalStorage** | Fast JSON Logs With pino, Secret Redaction & Passing Trace IDs Without Prop Drilling |
| 25 | **Node.js Observability & Health Probes** | /healthz Liveness vs /readyz Readiness, OpenTelemetry Auto-Spans & Prometheus Metrics |
| 26 | **Node.js Memory Leaks & Profiling** | V8 Heap Snapshots, --max-old-space-size, Flamegraphs (--cpu-prof) & Top Leak Causes |
| 27 | **Node.js Scaling Across Cores & Pods** | Stateless Horizontal Pods (Kubernetes) vs node:cluster & Why In-Memory State Breaks |
| 28 | **Node.js Real-Time: SSE vs WebSockets** | Lightweight One-Way text/event-stream vs Bidirectional ws, Heartbeats & Disconnects |
| 29 | **Node.js TypeScript in Modern Node** | NodeNext Resolution, Strict tsconfig.json, Native Type Stripping vs tsx/tsc |
| 30 | **Node.js Security & Supply-Chain Defense** | Node Permission Model (--permission), Prototype Pollution, Lockfiles & Dep Hygiene |
| 31 | **Node.js Production Node Dockerfiles** | Multi-Stage Alpine Builds, npm ci --omit=dev, Non-Root USER node & PID 1 Signals |
| 32 | **Node.js Errors, cause & Crash Safety** | Domain Error Subclasses, Standard ES2022 { cause }, Operational vs Programmer Bugs |
| 33 | **Node.js Config & Boot Env Validation** | Fail-Fast Startup With Zod, Type Coercion, --env-file & Rotating Cloud Secrets |
| 34 | **Node.js NPM Packages & Node CLIs** | Clean exports + TypeScript .d.ts Maps, bin Shebangs, files & npm pack |
| 35 | **Node.js Streaming Uploads & S3 / R2** | Avoiding RAM Bombs With @fastify/multipart/busboy & Presigned S3 Direct PUTs |
| 36 | **Node.js Monorepos & Workspaces** | Sharing Types & Validation Across Services (pnpm / npm Workspaces & Turborepo) |
| 37 | **Node.js Retries, Backoff & Resilience** | Full-Jitter Exponential Retries, AbortSignal, Circuit Breakers & Distributed Crons |
| 38 | **Node.js Timers Safely (setInterval Trap)** | Preventing Overlapping Async Jobs With Recursive setTimeout & .unref() Cleanups |
| 39 | **Node.js Clean Node Backend Structure** | App Factory (buildApp), Dependency Injection Without Frameworks & Layer Boundaries |
| 40 | **Node.js Modern Node Stdlib Cheat Sheet** | Built-In Tools Reducing External NPM Bloat in Modern Node 20 / 22 / 24 LTS |
| 41 | **Node.js Top 10 Node.js Mistakes & Traps** | Production Incidents, Security Holes & Runtime Footguns To Eliminate Everywhere |
| 42 | **Node.js Production Mastery** | Complete Pre-Launch Checklist: Runtime, Security, Performance, Observability & Ops |

</details>
