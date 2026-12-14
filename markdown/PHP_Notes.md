# PHP Notes - Expanded Edition

> **PHP 8 Programming Notes**  
> Source PDF: [`PHP_Notes_Expanded.pdf`](../PHP_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** PHP, PHP 8, MySQL, PDO, OOP, Web Development

## Table of Contents

- [Page 1 — PHP Introduction](#page-1--php-introduction)
- [Page 2 — How PHP Works & Architecture](#page-2--how-php-works--architecture)
- [Page 3 — PHP Installation](#page-3--php-installation)
- [Page 4 — Local Dev Servers (XAMPP / Laragon / CLI)](#page-4--local-dev-servers-xampp--laragon--cli)
- [Page 5 — VS Code Setup for PHP](#page-5--vs-code-setup-for-php)
- [Page 6 — PHP Configuration (php.ini & phpinfo)](#page-6--php-configuration-phpini--phpinfo)
- [Page 7 — Syntax & HTML](#page-7--syntax--html)
- [Page 8 — Variables & Constants](#page-8--variables--constants)
- [Page 9 — Keywords & Standards](#page-9--keywords--standards)
- [Page 10 — Data Types](#page-10--data-types)
- [Page 11 — Type Casting & Checks](#page-11--type-casting--checks)
- [Page 12 — Output & Formatting](#page-12--output--formatting)
- [Page 13 — Operators (Part 1)](#page-13--operators-part-1)
- [Page 14 — Operators (Part 2)](#page-14--operators-part-2)
- [Page 15 — Conditionals & match](#page-15--conditionals--match)
- [Page 16 — Loops & Iteration](#page-16--loops--iteration)
- [Page 17 — Pattern & Loop Logic](#page-17--pattern--loop-logic)
- [Page 18 — Strings & Search](#page-18--strings--search)
- [Page 19 — String Functions](#page-19--string-functions)
- [Page 20 — Arrays](#page-20--arrays)
- [Page 21 — Array Functions (1)](#page-21--array-functions-1)
- [Page 22 — Array Functions (2)](#page-22--array-functions-2)
- [Page 23 — Functions](#page-23--functions)
- [Page 24 — Scope & Recursion](#page-24--scope--recursion)
- [Page 25 — Closures & Callbacks](#page-25--closures--callbacks)
- [Page 26 — HTTP & Superglobals](#page-26--http--superglobals)
- [Page 27 — Forms & Validation](#page-27--forms--validation)
- [Page 28 — Files & Uploads](#page-28--files--uploads)
- [Page 29 — Cookies & Sessions](#page-29--cookies--sessions)
- [Page 30 — Include & Routing](#page-30--include--routing)
- [Page 31 — OOP Fundamentals](#page-31--oop-fundamentals)
- [Page 32 — Encapsulation & Enums](#page-32--encapsulation--enums)
- [Page 33 — Inheritance & Traits](#page-33--inheritance--traits)
- [Page 34 — Magic Methods & NS](#page-34--magic-methods--ns)
- [Page 35 — Errors & Exceptions](#page-35--errors--exceptions)
- [Page 36 — Composer & PSR-4](#page-36--composer--psr-4)
- [Page 37 — PDO & MySQL CRUD](#page-37--pdo--mysql-crud)
- [Page 38 — MySQLi & DB Patterns](#page-38--mysqli--db-patterns)
- [Page 39 — JSON, cURL & APIs](#page-39--json-curl--apis)
- [Page 40 — Security Best Practices](#page-40--security-best-practices)
- [Page 41 — Regex, DateTime & Yield](#page-41--regex-datetime--yield)
- [Page 42 — Testing & Frameworks](#page-42--testing--frameworks)

---

## Page 1 — PHP Introduction

*Server-Side Web Scripting Language — Overview, Architecture & Comparison*

### 1. What is PHP?

- **PHP** stands for PHP: Hypertext Preprocessor (originally *Personal Home Page*).
- Created by Rasmus Lerdorf in 1994 (first public release in 1995).
- An open-source, server-side scripting language embedded directly inside HTML.
- Modern PHP 8.x delivers JIT compilation, union types, attributes, enums, and fibers.

### 2. Core Characteristics

- ✅ **Server-Side Execution:** Runs on web server; browser only receives output.
- ✅ **Dynamic & Optional Strict Typing:** Flexible types or `strict_types=1`.
- ✅ **Cross-Platform:** Identical code runs on Windows, Linux, and macOS.
- ✅ **Database Native:** Built-in `PDO` & `MySQLi` for MySQL, PostgreSQL, SQLite.

### 3. Key Features of PHP

- ✅ Clean C-like syntax — easy to learn for beginners
- ✅ Zend Engine with OPcache + JIT compiler for high speed
- ✅ Native HTTP forms, cookies, sessions, JSON & uploads
- ✅ Full OOP: Classes, Traits, Interfaces, Namespaces, Enums
- ✅ Rich ecosystem: **Composer**, Laravel, Symfony, WordPress
- ✅ Supports CLI scripting, REST APIs, webhooks & queues

### 4. Applications of PHP

- **Dynamic Websites**
- **REST & JSON APIs**
- **CMS & WordPress**
- **E-Commerce:** Platforms
- **Admin Panels**
- **Auth & Sessions**
- **CLI & Cron Jobs**
- **SaaS Backends**

> [!NOTE]
> **Fun Fact:** PHP powers WordPress, Wikipedia, Slack backend services & WooCommerce.

### 5. How PHP Works (Request–Response Lifecycle)

```mermaid
flowchart LR
    N0["1. Browser — GET /index.php"] --> N1["2. Web Server — Apache / Nginx"]
    N1 --> N2["3. PHP Engine — Parses & Runs"]
    N2 --> N3["4. Database — MySQL / PDO"]
    N3 --> N4["5. Response — HTML / JSON"]
```

- Users never see raw `.php` code — only the generated HTML, JSON, CSV, or PDF response.

### 6. First PHP Script

```php
<?php
$lang = "PHP 8";
echo "Hello, $lang!";
?>
```

**Output:**

```text
Hello, PHP 8!
```

### 7. PHP vs Other Languages

| Feature | PHP 8 | Python | Node.js | Java |
|---|---|---|---|---|
| Execution | Zend + JIT | Interpreted | V8 JIT | JVM Bytecode |
| Typing | Dynamic/Strict | Dynamic | Dynamic (TS) | Static |
| Strength | Web & APIs | AI/ML & Data | Real-time I/O | Enterprise |
| Hosting | Everywhere | Cloud/VPS | Cloud/VPS | Cloud/JVM |

### 8. PHP 8.x Modern Evolution

| Version | Headline Features |
|---|---|
| PHP 7.4 | Typed properties, arrow fn =>, preload |
| PHP 8.0 | JIT, Union types, match(), Named args, Nullsafe ?-> |
| PHP 8.1+ | Enums, readonly, Fibers, Typed constants, Property hooks |

### 9. Key Takeaways

- ✅ Save files with `.php` extension and run via a server or CLI.
- ✅ PHP executes on the server before sending HTML to browsers.
- ✅ Modern PHP 8 supports strong types, Composer & MVC frameworks.
- ✅ Great balance of fast setup, low hosting cost & enterprise scale.

---

## Page 2 — How PHP Works & Architecture

*Zend Engine Internals, PHP-FPM, OPcache & Execution Pipeline*

### 1. Static vs Dynamic Web Pages

| Aspect | Static (.html) | Dynamic (.php) |
|---|---|---|
| Processing | Sent directly by server | Executed by PHP first |
| Content | Same for all visitors | Custom per user/DB data |
| DB Access | None directly | MySQL, PostgreSQL, Redis |
| Source View | Visible in View Source | Hidden on server |

### 2. Zend Engine Internals

- **Lexing & Parsing:** Converts `.php` text into tokens & an **AST** (Abstract Syntax Tree).
- **Compilation:** Transforms AST into portable **Opcodes**.
- **Execution:** Zend VM runs opcodes to produce output.
- **JIT (PHP 8+):** Compiles hot CPU loops directly to native machine code.

### 3. Internal PHP Execution Pipeline

```mermaid
flowchart LR
    N0[".php Source — Text File"] --> N1["Tokenizer — Lexical Scan"]
    N1 --> N2["Parser — Builds AST"]
    N2 --> N3["Zend Opcodes — OPcache RAM"]
    N3 --> N4["Zend VM / JIT — CPU Exec"]
```

> [!NOTE]
> **OPcache** keeps compiled opcodes in shared RAM so PHP skips re-parsing files on every HTTP request!

### 4. SAPI Modes (How PHP Runs)

| SAPI Mode | Used With | Best For |
|---|---|---|
| PHP-FPM | Nginx / Apache Event | Production high-traffic sites |
| mod_php | Apache Prefork | Simple local XAMPP dev |
| CLI SAPI | Terminal / Cron | Scripts, queues, Artisan/Composer |
| Built-in | php -S host:port | Quick local testing only |

### 5. PHP Request Memory Lifecycle

1. **Request Starts:** PHP allocates fresh request memory.
2. **Superglobals Built:** `$_GET`, `$_POST`, `$_SESSION` populated.
3. **Script Executes:** Code runs top-to-bottom; builds response.
4. **Request Shutdown:** All variables/DB handles freed cleanly!

### 6. Inspecting Engine & SAPI in Code

```php
echo PHP_VERSION . " | " . PHP_SAPI . " | " . PHP_OS_FAMILY;
```

**Output:**

```text
8.5.11 | cli | Windows
```

### 7. Key Takeaways

- ✅ **Shared-nothing architecture:** Every request starts clean (zero leaked state).
- ✅ Enable **OPcache** in production for 3x–5x faster throughput.
- ✅ Use **PHP-FPM + Nginx/Apache** for real apps; CLI for background jobs.

---

## Page 3 — PHP Installation

*Step-by-Step Setup on Windows, macOS & Linux (Ubuntu/Debian)*

### 1. Prerequisites & Downloads

- 64-bit Windows 10/11, macOS, or Linux OS (~200 MB free disk).
- Windows binaries: https://windows.php.net/download
- Main docs & source: https://www.php.net/downloads.php
- Choose **Thread Safe (TS)** ZIP for Apache, or **Non-Thread Safe (NTS)** for Nginx/CLI.

### 2. Quick All-in-One vs Standalone

| Option | Includes | Ideal For |
|---|---|---|
| Standalone PHP | PHP + CLI + Built-in Server | Light dev & Laravel/Composer |
| Laragon | PHP + Nginx/Apache + MySQL | Cleanest Windows dev setup |
| XAMPP | Apache + MariaDB + PHP + phpMyAdmin | Classic beginner tutorials |
| Homebrew / APT | Native OS PHP + extensions | macOS & Linux developers |

### 3. Install PHP on Windows

1. Download PHP 8.x ZIP from `windows.php.net`.
2. Extract to `C:\php` (avoid spaces in path).
3. Copy `php.ini-development` and rename it to `php.ini`.
4. Add `C:\php` to Windows **System Environment Variables → Path**.
5. Also install **Visual C++ Redistributable (x64)** if missing.

### 4. Install PHP on macOS (Homebrew)

1. Install Homebrew from `brew.sh` if not installed.
2. Run `brew install php` in Terminal.
3. Check active binary & loaded extensions.

**Terminal — macOS Terminal:**

```bash
$ brew install php
$ php -v
PHP 8.5.x (cli) (built: ...)
$ which php
/opt/homebrew/bin/php
```

### 5. Install on Linux (Ubuntu / Debian)

1. Update APT package index.
2. Install PHP CLI + essential extensions (`mbstring`, `mysql`, `xml`, `curl`).

**Terminal — Ubuntu Terminal:**

```bash
$ sudo apt update
$ sudo apt install php php-cli php-mysql php-mbstring php-xml php-curl -y
$ php -v
```

### 6. Verify Installation & Modules

**Terminal — Verify CLI & Built-in Server:**

```bash
$ php -v          # Show version
$ php -m          # List compiled extensions
$ php --ini       # Show loaded php.ini path
$ php -r "echo 2 + 3;"  # Run inline code -> 5
```

> [!NOTE]
> If `'php' is not recognized`, reopen your terminal after editing PATH!

### 7. Essential PHP Extensions to Enable

| Extension | Purpose | Extension | Purpose |
|---|---|---|---|
| pdo_mysql / mysqli | Connect to MySQL / MariaDB | mbstring | UTF-8 & multi-byte strings |
| curl | HTTP requests & REST API calls | openssl | HTTPS, password_hash & TLS |
| gd / imagick | Image resizing & CAPTCHA | fileinfo / zip | MIME checks & ZIP archives |

---

## Page 4 — Local Dev Servers (XAMPP / Laragon / CLI)

*Running PHP Locally — Apache Stacks vs PHP Built-in Web Server*

### 1. Local Server Flow

```mermaid
flowchart LR
    N0["Write Code — index.php"] --> N1["Save in Root — htdocs / www"]
    N1 --> N2["Start Server — Apache / php -S"]
    N2 --> N3["Open Browser — localhost:8000"]
    N3 --> N4["View Rendered — HTML Page"]
```

### 2. Option 1: PHP Built-in Server (Fastest)

- Zero configuration — bundled directly in PHP CLI!
- Serve any project directory cleanly from terminal.

**Terminal — Start Dev Server:**

```bash
$ cd my-php-app
$ php -S localhost:8000
# Or custom document root folder:
$ php -S 127.0.0.1:8000 -t public/
```

> [!WARNING]
> **Warning:** Built-in server is single-threaded — for local dev only, never production!

### 3. Option 2: XAMPP Stack

- **XAMPP** = Cross-Platform (X) + **A**pache + **M**ariaDB + **P**HP + **P**erl.
- Start **Apache** & **MySQL** in XAMPP Control Panel.
- Save files inside `C:\xampp\htdocs\myproject\`.
- Open `http://localhost/myproject/` in browser.
- DB GUI: `http://localhost/phpmyadmin`.

### 4. Option 3: Laragon / Docker / Herd

- **Laragon (Windows):** Auto pretty URLs (`myapp.test`), switch PHP versions in 1 click, ultra-light.
- **Laravel Herd (Win/macOS):** Zero-hassle native PHP + Composer + Nginx.
- **Docker:** `php:8.4-fpm` + `nginx` + `mysql:8` isolates per-project environments.

### 5. Comparing Local Dev Environments

| Tool | DB Included? | Pretty URLs | Switch PHP? |
|---|---|---|---|
| php -S | No (use MySQL) | Manual | Use system PATH |
| XAMPP | Yes (MariaDB) | Manual | Reinstall / copy |
| Laragon | Yes (MySQL) | Auto (.test) | 1-click switch |
| Docker | Yes (Container) | Configurable | Per Dockerfile |

### 6. Common Setup Mistakes

- ❌ Double-clicking `index.php` via `file://` URL — PHP won't run!
- ❌ Port `80` or `3306` conflict (IIS/Skype/local MySQL already running).
- ❌ Forgetting to start MySQL module in XAMPP before PDO queries.

### 7. Key Points

- ✅ Always visit `http://localhost/...` — never open `.php` directly via `file://`.
- ✅ Use `php -S localhost:8000` for instant quick scripts & APIs.
- ✅ Use **XAMPP** or **Laragon** when practicing full-stack PHP + MySQL.

---

## Page 5 — VS Code Setup for PHP

*Recommended Extensions, IntelliSense, Debugging & Integrated Terminal*

### 1. Why VS Code for PHP?

- Free, lightweight, cross-platform editor by **Microsoft**.
- Great autocomplete, signature help, refactoring & Git integration.
- Built-in terminal lets you run `php`, `composer`, and `php -S` side-by-side.

### 2. Install & Configure Workflow

```mermaid
flowchart LR
    N0["Install — VS Code"] --> N1["Install — Intelephense"]
    N1 --> N2["Set PHP — PATH Setting"]
    N2 --> N3["Open Folder — my-app/"]
    N3 --> N4["Run & Debug — in Terminal"]
```

### 3. Top VS Code Extensions for PHP

| Extension | What It Provides |
|---|---|
| PHP Intelephense | Fast autocomplete, go-to-def, diagnostics |
| PHP Debug (Xdebug) | Breakpoints, step-over, variable watch |
| Laravel Extension Pack | Blade syntax, Artisan & route hints |
| Error Lens | Shows syntax & type errors inline cleanly |
| Thunder Client | Test PHP REST APIs right inside VS Code |

### 4. Essential settings.json Config

**VS Code settings.json:**

```json
{
  "php.validate.executablePath": "C:/php/php.exe",
  "php.suggest.basic": false,
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay"
}
```

> [!NOTE]
> Turn off `php.suggest.basic` when using **Intelephense** to avoid duplicate hints!

### 5. Create & Run Your First PHP Project

1. Create folder `hello-php` and open it in VS Code (`File → Open Folder`).
2. Create `index.php` with `<?php echo 'Hi from VS Code!'; ?>`.
3. Press Ctrl + `` ` `` to toggle Integrated Terminal.
4. Run `php index.php` (CLI) or `php -S localhost:8000` (Browser).

### 6. Useful Shortcuts & Terminal Commands

| Action | Shortcut / Command |
|---|---|
| Toggle Terminal | Ctrl + `` ` `` (backtick) |
| Quick Open File | Ctrl + P |
| Lint PHP File | php -l index.php |
| Format Code | Shift + Alt + F |
| Kill Server | Ctrl + C in terminal |

### 7. Alternative Professional PHP IDEs

- ✅ **PhpStorm (JetBrains):** Most complete PHP/Laravel/Composer IDE (paid / student free).
- ✅ **VS Code:** Best free lightweight choice with Intelephense + Xdebug.
- ✅ **Sublime Text / Neovim:** Ultra-fast minimal editors with LSP plugins.

### 8. Key Points

- ✅ Always check syntax before running with `php -l file.php`.
- ✅ Install **PHP Intelephense** for real-time typo and type-hint warnings.
- ✅ Use **Xdebug** instead of dumping `var_dump(); die;` everywhere!

---

## Page 6 — PHP Configuration (php.ini & phpinfo)

*Controlling Errors, Uploads, Memory, Extensions & Timezones*

### 1. What is php.ini?

- `php.ini` is the **master configuration file** read when PHP starts.
- Controls error display, memory limits, upload caps, timezones & loaded extensions.
- PHP ships two templates: `php.ini-development` (verbose) and `php.ini-production` (secure).

### 2. Locating Your Active php.ini

**Terminal — CLI Check:**

```bash
$ php --ini
Configuration File (php.ini) Path: C:\php
Loaded Configuration File:         C:\php\php.ini
```

**Or inspect inside browser (DEV ONLY):**

```php
<?php phpinfo(); // Shows PHP version, ini path & modules ?>
```

### 3. Critical php.ini Directives

| Directive | Dev Setting | Prod Setting | Purpose |
|---|---|---|---|
| display_errors | On | Off | Show errors in browser (hide in prod!) |
| log_errors | On | On | Write errors to error_log file safely |
| error_reporting | E_ALL | E_ALL & ~E_DEPRECATED | Which PHP errors/warnings to catch |
| memory_limit | 256M / 512M | 128M–256M | Max RAM a single PHP script can allocate |
| upload_max_filesize | 20M | 10M–50M | Max size per uploaded file in $_FILES |
| post_max_size | 25M (>= upload) | 12M–55M | Total HTTP POST payload limit |
| max_execution_time | 60 | 30 | Seconds before long script aborts |
| date.timezone | Asia/Kolkata | UTC | Default timezone for DateTime functions |

### 4. Enabling Extensions in php.ini

**Remove leading semicolon (;) to enable:**

```ini
extension_dir = "ext"
extension=curl
extension=mbstring
extension=openssl
extension=pdo_mysql
;extension=gd  ; disabled while ; remains
```

> [!NOTE]
> After editing `php.ini`, **restart Apache / PHP-FPM** for changes to take effect!

### 5. Runtime Config: ini_get() & ini_set()

```php
echo ini_get('memory_limit') . "\n";
ini_set('display_errors', '1');
error_reporting(E_ALL);
echo date_default_timezone_get();
```

**Output:**

```text
128M
UTC
```

- Note: `upload_max_filesize` & `post_max_size` cannot be changed via `ini_set()` — edit `php.ini` or `.htaccess`.

### 6. Security Warning About phpinfo()

- ❌ Never leave a public `info.php` file calling `phpinfo()` on a live site!
- ❌ It leaks server paths, PHP version, DB modules & environment variables.

### 7. Key Points

- ✅ `php --ini` confirms which config file CLI actually uses.
- ✅ `post_max_size` must always be `>= upload_max_filesize`.
- ✅ Production rule: `display_errors = Off`, `log_errors = On`.

---

## Page 7 — Syntax & HTML

*PHP Tags, Statements, Comments, Case Sensitivity & Template Mixing*

> [!TIP]
> Pure PHP files should omit the closing ?> tag to avoid accidental whitespace headers!

### 1. What is PHP Syntax?

- Syntax is the set of grammar rules parsed by the PHP Zend engine.
- Every script starts with an opening PHP tag `<?php`.
- Each instruction ends with a semicolon (;)!

**Syntax:**

```php
<?php
// PHP statements end with ;
?>
```

### 2. Standard & Short Echo Tags

| Tag | Name | Status |
|---|---|---|
| `<?php ... ?>` | Standard tag | Always enabled |
| `<?= $var ?>` | Short echo tag | Always on (PHP 5.4+) |
| `<? ... ?>` | Short open tag | Avoid! Off by default |

**Clean Template Echo:**

```php
<h1>Hi <?= htmlspecialchars($name) ?></h1>
```

### 3. Omitting Closing ?> Tag

- In **pure `.php` files** (classes, configs, APIs), **omit** the closing `?>`.
- Trailing spaces after `?>` can trigger `"headers already sent"` errors.

**Good Pure PHP File (config.php):**

```php
<?php
declare(strict_types=1);
return ['env' => 'prod'];
// No closing tag!
```

### 4. Statements & Whitespace

- Whitespace, newlines & indentation do not affect execution (for readability).
- Code blocks use curly braces `{ ... }`.

```php
$a = 5;
$b = 10;
if ($a < $b) {
  echo $a + $b;
}
```

**Output:**

```text
15
```

### 5. Embedding PHP Inside HTML

- Switch freely between HTML and PHP inside `.php` views.

```php
<!DOCTYPE html>
<html><body>
  <h2>Status: <?php echo 'Online'; ?></h2>
  <p>Year: <?= 2026 ?></p>
</body></html>
```

**Output:**

```text
Status: Online
Year: 2026
```

### 6. Case Sensitivity Rules

| Element | Case-Sensitive? |
|---|---|
| Variables ($x vs $X) | YES (Different!) |
| Constants (APP_KEY) | YES (Always in PHP 8+) |
| Keywords (if, ECHO) | NO (Keep lowercase) |
| Functions & Classes | NO (Match exact anyway) |

```php
$color = "Red";
ECHO $color; // Works, prefer lowercase
```

**Output:**

```text
Red
```

### 7. Single-Line Comments

- Comments are ignored by PHP; explain **why**, not obvious code.
- Use `//` (C-style) or `#` (shell-style).

```php
// C-style comment
# Shell-style comment
echo "Run"; // Inline comment
```

**Output:**

```text
Run
```

### 8. Multi-Line & PHPDoc Comments

- `/* ... */` spans lines; `/** ... */` powers IDE PHPDoc & static tools.

**PHPDoc Example:**

```php
/**
 * Calculates order total.
 * @param float $price
 * @return float
 */
function calcTotal(float $price): float {
  return $price * 1.18;
}
```

### 9. Escaping From HTML Conditionally

- HTML inside `if` only outputs when condition is true!

```php
<?php $loggedIn = true; ?>
<?php if ($loggedIn): ?>
  <b>Welcome Back!</b>
<?php else: ?>
  <b>Please Login</b>
<?php endif; ?>
```

**Output:**

```text
Welcome Back!
```

### 10. Heredoc & Nowdoc Syntax

- Multi-line strings cleanly: `<<<EOT` parses `$vars`; `<<<'EOT'` keeps literal.

```php
$u = "Sam";
echo <<<TXT
Hello $u!
TXT;
```

**Output:**

```text
Hello Sam!
```

### 11. Common Syntax Errors

- ❌ Missing `;` at line end → `ParseError: syntax error`.
- ❌ Missing `$` before variable name.
- ❌ Unclosed quotes `"` or braces `}`.
- ❌ Closing `?>` followed by blank lines breaking `header()`.

### 12. Key Points

- ✅ Always use standard `<?php` or short echo `<?=` tags.
- ✅ End every PHP statement with a semicolon `;`.
- ✅ Variables `$name` and constants are case-sensitive.
- ✅ Omit closing `?>` in pure PHP logic files.
- ✅ Use PHPDoc `/** ... */` for IDE & team clarity.

---

## Page 8 — Variables & Constants

*Naming Rules, Value Assignment, Constants, Magic Constants & Superglobals*

> [!TIP]
> Prefer const over define() in classes, and remember variables are ALWAYS case-sensitive!

### 1. What is a Variable?

- A named container storing data in memory.
- All PHP variables start with a dollar sign ($).
- No `var` or type keyword needed before assignment.

```php
$name = "Asha";
$age = 24;
echo "$name is $age";
```

**Output:**

```text
Asha is 24
```

### 2. Variable Naming Rules

- ✅ Must start with `$` then letter or `_` (`$user_1`).
- ✅ May contain letters, digits, underscores.

- ❌ Cannot start with a digit (`$1st` → error).
- ❌ Cannot contain spaces or hyphens (`$my-var`).
- ❌ `$name` and `$Name` are two different variables!

### 3. Variable Variables ($$x)

- Uses a variable's string value as the name of another variable.
- Rarely needed in modern code (arrays are cleaner!).

```php
$key = "city";
$$key = "Pune"; // creates $city
echo $city;
```

**Output:**

```text
Pune
```

### 4. Assign by Value vs Reference

- Default `=` copies value; `=&` aliases the same memory slot.

```php
$x = 10;
$y = &$x; // alias
$y = 99;
echo "$x, $y";
```

**Output:**

```text
99, 99
```

### 5. Constants with define()

- Immutable values without a `$` sign; global scope automatically.
- `define()` runs at runtime (can be inside `if`).

```php
define("SITE_NAME", "MyPortal");
echo SITE_NAME;
```

**Output:**

```text
MyPortal
```

### 6. Compile-Time const Keyword

- Defined at compile-time; works at top-level or inside classes/enums.

```php
const TAX_RATE = 0.18;
const ROLES = ["admin", "user"];
echo TAX_RATE . " | " . ROLES[0];
```

**Output:**

```text
0.18 | admin
```

### 7. define() vs const Comparison

| Feature | define() | const |
|---|---|---|
| Evaluation | Runtime | Compile-time |
| Inside if() | Yes | No |
| Inside Class | No | Yes (typed PHP 8.3+) |
| Dynamic Name | Yes | No |

### 8. Magic Constants

- Predefined `__CAPS__` constants whose values change by context:

| Constant | Returns |
|---|---|
| __LINE__ | Current line number in file |
| __FILE__ | Full path & filename |
| __DIR__ | Directory path (great for require!) |
| __FUNCTION__ | Current function name |
| __CLASS__ | Current class name (namespaced) |

### 9. Predefined Superglobals Map

- Built-in associative arrays available in every scope:

| Superglobal | Holds |
|---|---|
| $_GET / $_POST | URL query & HTTP POST form data |
| $_SERVER | Headers, paths, method, client IP |
| $_SESSION / $_COOKIE | Server session & browser cookies |
| $_FILES / $_ENV | Uploaded files & env variables |

### 10. Practical __DIR__ Pattern

- Always anchor relative `require` paths with `__DIR__`.

**Safe Absolute Include:**

```php
require_once __DIR__ . '/config/db.php';
// Never fails from nested subfolders!
```

### 11. Common Mistakes

- ❌ Writing `NAME = 'x';` without `$` thinking it's a variable.
- ❌ Trying to reassign a `const` (throws Fatal Error).
- ❌ Using `$this` as a custom variable name (reserved!).
- ❌ Enabling `register_globals` thinking — deprecated & removed long ago!

### 12. Key Points

- ✅ Variables start with `$` and are case-sensitive.
- ✅ Constants have NO `$` and are typically `UPPER_SNAKE_CASE`.
- ✅ Use `const` for fixed compile-time values & class constants.
- ✅ Use `__DIR__` for reliable file loading paths.
- ✅ Superglobals work in any function without `global`.

---

## Page 9 — Keywords & Standards

*Reserved Keywords, Identifier Naming, Strict Types & PSR-12 Style*

> [!TIP]
> Following PSR-12 makes your PHP code instantly readable across every Laravel/Symfony project!

### 1. Reserved Keywords in PHP

- Reserved words have special language meaning and cannot be used as constants, class names, or functions (variables `$if` technically work, but avoid!).

| Control | OOP | Modifiers/Types | Values/Misc |
|---|---|---|---|
| if, else, elseif | class, interface | public, protected | true, false, null |
| switch, match | trait, enum | private, final | echo, print, return |
| for, foreach, do | extends, implements | static, abstract | try, catch, finally |
| while, break | namespace, use | readonly, const | throw, yield, fn |
| continue, goto | new, clone, self | callable, iterable | require, include |

### 2. PSR-1 & PSR-12 Overview

- **PSR** = *PHP Standards Recommendation* (maintained by PHP-FIG).
- Modern teams format code using PSR-12 (or PER Coding Style).

- ✅ Use `<?php` or `<?=` tags only.
- ✅ Files MUST use **UTF-8 without BOM**.
- ✅ Indent with **4 spaces** (not tabs).
- ✅ LF (`\n`) line endings cleanly.

### 3. Standard Naming Conventions

| Identifier Type | Convention | Good Example | Avoid |
|---|---|---|---|
| Classes / Interfaces / Enums | PascalCase (StudlyCaps) | UserController | user_controller |
| Methods & Functions | camelCase | getUserById() | Get_User_Id() |
| Variables & Properties | camelCase or snake_case (consistent) | $totalAmount | $TotalAmount |
| Constants & Enum Cases | UPPER_SNAKE_CASE / PascalCase | MAX_RETRY = 3 | maxRetry |
| Namespaces | PascalCase matching folders | App\Services | app\services |

### 4. Brace Placement (PSR-12)

- Classes & functions: opening `{` on **new line**.
- Control structures (`if`, `for`): `{` on **same line**.

**PSR-12 Formatting:**

```php
class OrderService
{
    public function pay(int $id): void
    {
        if ($id > 0) {
            echo "OK";
        }
    }
}
```

### 5. Enabling strict_types=1

- Forces strict scalar type matching per file (no silent string-to-int coercion!).
- Must be the very first statement after `<?php`.

```php
<?php
declare(strict_types=1);
function add(int $a, int $b): int {
  return $a + $b;
}
echo add(3, 4); // add("3", 4) throws TypeError!
```

**Output:**

```text
7
```

### 6. Side Effects vs Declarations (PSR-1)

- A file should **either** declare symbols (classes/functions) **or** cause side effects (`echo`, DB writes, `ini_set`) — never mix both!

> [!NOTE]
> This clean separation lets Composer **PSR-4 autoloading** work safely.

### 7. Quick Style Check Tools

- **PHP CS Fixer** — auto-formats code to PSR-12.
- **Laravel Pint** — zero-config code style fixer.
- **PHPCS** — checks standard compliance in CI.

**Terminal — CLI Syntax Check:**

```bash
$ php -l src/OrderService.php
No syntax errors detected
```

### 8. Identifiers: Valid vs Invalid

- ✅ `$firstName`, `$_token`, `function calcTax()`
- ✅ `class InvoiceRepository {}`

- ❌ `$99price` (starts with digit)
- ❌ `function class() {}` (reserved keyword)

### 9. Strict Types Scope Gotcha

> [!NOTE]
> `declare(strict_types=1);` applies to calls made **inside that file**, NOT inside files that call your function unless they declare it too!

### 10. Key Points

- ✅ Never name classes or constants after PHP reserved keywords.
- ✅ Follow PSR-12: 4-space indentation, StudlyCaps classes, camelCase methods.
- ✅ Add `declare(strict_types=1);` in new files to catch type bugs early.
- ✅ Separate class definitions from side-effect scripts.

---

## Page 10 — Data Types

*Scalar, Compound, and Special Types in Modern PHP*

> [!TIP]
> Use get_debug_type($v) in PHP 8+ for exact class & type names during debugging!

### 1. What are Data Types?

- Data types define the kind of value stored and allowed operations.
- PHP determines type dynamically at runtime (weakly typed unless `strict_types=1`).

```mermaid
flowchart TD
    P["10 PHP Types"] --> C0["4 Scalar"]
    P --> C1["4 Compound"]
    P --> C2["2 Special"]
```

### 2. All Built-in PHP Types

| Category | Type | Example | Description |
|---|---|---|---|
| Scalar | int | 42, -7, 0xFF | Whole numbers (64-bit signed) |
| Scalar | float | 3.14, 1.5e3 | Decimal / floating-point numbers |
| Scalar | string | "PHP 8", 'Hi' | Sequence of bytes/characters |
| Scalar | bool | true, false | Logical truth value |
| Compound | array | [1, 'a' => 2] | Ordered hash map |
| Compound | object | new User() | Instance of a class or stdClass |
| Compound | callable / iterable | fn($x)=>$x | Invokable or loopable values |
| Special | null / resource | null, $fp | No value / external handle (file/curl) |

### 3. Integer (int) & Underscores

- Supports decimal, binary (`0b`), octal (`0o`), hex (`0x`) & `_` separators.

```php
$pop = 1_000_000;
$hex = 0x1A;
echo $pop . " | " . $hex;
```

**Output:**

```text
1000000 | 26
```

### 4. Float (float / double)

- IEEE 754 doubles. Never compare floats directly with `==` for money — use cents (`int`) or `round()`!

```php
$pi = 3.14159;
var_dump(0.1 + 0.2 == 0.3);
```

**Output:**

```text
bool(false)
```

### 5. String (string)

- Double quotes `"..."` interpret `$vars` & `\n`; single quotes `'...'` are literal.

```php
$x = 5;
echo "Val: $x" . ' | Literal: $x';
```

**Output:**

```text
Val: 5 | Literal: $x
```

### 6. Boolean (bool)

- Only `true` or `false` (case-insensitive).
- **Falsy values:** `false`, `0`, `0.0`, `""`, `"0"`, `[]`, `null`.

```php
$isAdmin = true;
var_dump((bool) "0", (bool) "false");
```

**Output:**

```text
bool(false)
bool(true)
```

### 7. Array & Object Preview

- `array` maps keys to values; `object` models state + methods.

```php
$arr = [10, 20];
$obj = (object)["id" => 1];
echo $arr[0] . " | " . $obj->id;
```

**Output:**

```text
10 | 1
```

### 8. NULL & Resource Types

- `null` represents an unassigned or cleared variable (`unset()`).
- `resource` holds external streams (like `fopen()` handles).

```php
$token = null;
var_dump($token, is_null($token));
```

**Output:**

```text
NULL
bool(true)
```

### 9. Inspecting Types: var_dump()

- `var_dump()` displays both type, length, and value cleanly.
- `get_debug_type()` (PHP 8+) is better than `gettype()`.

```php
echo get_debug_type(3.5) . "\n";
var_dump("PHP");
```

**Output:**

```text
float
string(3) "PHP"
```

### 10. Union, Nullable & Mixed Types

- PHP 8 allows typed parameters combining types:

**Type Hints:**

```php
function id(?int $v): int|string {
  return $v ?? 'guest';
}
```

### 11. Key Points

- ✅ 4 scalars (`int`, `float`, `string`, `bool`), 4 compound, 2 special.
- ✅ Store currency in integer cents (`1999`), not floats.
- ✅ Remember string `"0"` is falsy, while `"false"` is truthy!
- ✅ Use `get_debug_type()` & `var_dump()` for inspection.

---

## Page 11 — Type Casting & Checks

*Implicit Type Juggling, Explicit Casts & Truthy Verification Functions*

> [!TIP]
> Always prefer === over == to avoid unexpected implicit type juggling!

### 1. Implicit Type Juggling

- PHP automatically converts types based on operator context (unless strict).
- `+` expects numbers; `.` expects strings.

```php
echo "10" + 5;       // string -> int
echo " | " . (10 . 5); // int -> string
```

**Output:**

```text
15 | 105
```

### 2. Explicit Type Casting

- Place target type in parentheses before value to force conversion.

**Syntax:**

```php
$out = (target_type) $value;
```

```php
$x = (int) "42px";
$y = (float) 7;
echo "$x | " . get_debug_type($y);
```

**Output:**

```text
42 | float
```

### 3. All Explicit Cast Operators

| Cast | Result Type | Example Result |
|---|---|---|
| (int) / (integer) | int | (int) 9.9 -> 9 |
| (float) / (double) | float | (float) "3.5" -> 3.5 |
| (string) | string | (string) true -> "1" |
| (bool) / (boolean) | bool | (bool) [] -> false |
| (array) / (object) | array / stdClass | (array) 5 -> [5] |

### 4. Int & Float Conversion Helpers

- `intval()`, `floatval()`, `strval()`, `boolval()` behave like casts.
- `settype($var, 'int')` mutates `$var` in-place!

```php
$s = "99.7";
settype($s, "int");
var_dump($s);
```

**Output:**

```text
int(99)
```

### 5. PHP 8 Numeric String Rules

- In PHP 8, `0 == "hello"` is now FALSE (previously true in PHP 7!).
- Arithmetic on non-numeric strings throws a TypeError in PHP 8+.

```php
var_dump(0 == "hello", 0 == "0");
```

**Output:**

```text
bool(false)
bool(true)
```

### 6. Type Checking Functions

| Function | Returns true when... |
|---|---|
| is_int($v) | Strict integer |
| is_float($v) | Strict floating point |
| is_string($v) | Strict string |
| is_numeric($v) | Int, float, or numeric string |
| is_bool($v) / is_array($v) | Strict bool or array |

### 7. isset() vs empty() vs is_null()

| Expression ($v) | isset($v) | empty($v) | is_null($v) |
|---|---|---|---|
| $v = "" | true | true | false |
| $v = "0" or 0 | true | true | false |
| $v = [] | true | true | false |
| $v = false | true | true | false |
| $v = null | false | true | true |
| unset($v) / not defined | false | true | true + Warning! |

### 8. Safe Form Input Casting

- HTTP `$_GET` & `$_POST` values arrive as **strings** — always validate or cast!

**Safe Page ID Cast:**

```php
$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);
// Or strict fallback:
$page = max(1, (int) ($_GET['page'] ?? 1));
```

### 9. Strict Comparison Always Wins

```php
var_dump("42" == 42, "42" === 42);
```

**Output:**

```text
bool(true)
bool(false)
```

### 10. Common Type Casting Pitfalls

- ❌ `(int) "abc"` silently evaluates to `0`!
- ❌ `(int) 9.99` truncates toward zero (`9`), it doesn't round.
- ❌ Using `empty($qty)` treats valid string `"0"` as empty!

### 11. Key Points

- ✅ `===` compares value AND type (no juggling).
- ✅ `isset()` checks defined & not null without warnings.
- ✅ Watch `empty("0") === true` edge case on forms.
- ✅ Use `filter_var()` when validating user strings into ints.

---

## Page 12 — Output & Formatting

*echo, print, printf, sprintf, var_dump, print_r & CLI Input*

> [!TIP]
> Use echo for fast output, sprintf() for formatted strings, and var_dump() when debugging!

### 1. The echo Statement

- Language construct (parentheses optional); faster than `print`.
- Accepts multiple comma-separated arguments.
- Has **no return value** (`void`).

```php
echo "Hello ", "PHP", "!";
echo(" Clean");
```

**Output:**

```text
Hello PHP! Clean
```

### 2. The print Statement

- Also a language construct, accepts **only 1** argument.
- Always returns integer 1 (usable inside expressions).

```php
$ok = print "Running... ";
echo "ret=$ok";
```

**Output:**

```text
Running... ret=1
```

### 3. echo vs print Comparison

| Feature | echo | print |
|---|---|---|
| Return value | None | 1 (int) |
| Multiple args | Yes (echo a, b) | No |
| Speed | Marginally faster | Slight overhead |
| In expression | No | Yes |

### 4. printf() — Formatted Printing

- Prints formatted text directly using `%` placeholders.

```php
$item = "Book"; $price = 19.5;
printf("%s costs $%.2f", $item, $price);
```

**Output:**

```text
Book costs $19.50
```

### 5. sprintf() — Format Into String

- Identical placeholders to `printf()`, but **returns a string** instead of printing.

```php
$code = sprintf("INV-%05d", 42);
echo $code;
```

**Output:**

```text
INV-00042
```

### 6. Common Format Specifiers

| Spec | Meaning | Example |
|---|---|---|
| %s | String | %s -> "Hi" |
| %d / %04d | Signed integer / zero-pad | 7 -> 0007 |
| %.2f | Float to 2 decimals | 3.5 -> 3.50 |
| %x / %b | Hex / Binary | 255 -> ff |

### 7. var_dump() vs print_r()

- `var_dump()` reveals **exact types, lengths & nulls**.
- `print_r($arr, true)` returns readable structure (add `true` to capture).

```php
$a = [1, "hi"];
print_r($a);
```

**Output:**

```text
Array
(
    [0] => 1
    [1] => hi
)
```

### 8. var_export() — Valid PHP Code

- Outputs valid parseable PHP code (`true` flag returns string).

```php
echo var_export(["k" => 5], true);
```

**Output:**

```text
array (
  'k' => 5,
)
```

### 9. HTML Line Breaks & Pre Tag

- CLI uses `PHP_EOL` or `"\n"`; browsers ignore `\n` unless wrapped in `<pre>` or `nl2br()`.

```php
echo nl2br("Line 1\nLine 2");
```

**Output:**

```text
Line 1<br />
Line 2
```

### 10. CLI User Input (readline / STDIN)

- For interactive terminal scripts, use `readline()` or `fgets(STDIN)`.

**CLI Prompt Example:**

```php
$name = readline("Enter your name: ");
$age  = (int) trim(fgets(STDIN));
echo "Hi $name, age $age!\n";
```

### 11. Heredoc Output Block

- PHP 7.3+ allows indented closing labels for clean formatting!

```php
$role = "Admin";
echo <<<HTML
  <div>Role: $role</div>
HTML;
```

**Output:**

```text
<div>Role: Admin</div>
```

### 12. Key Points

- ✅ Use `echo` or `<?= $v ?>` for everyday HTML output.
- ✅ Wrap HTML debug dumps in `<pre>` or check View Source.
- ✅ Never leave `var_dump()` debug code active in production.
- ✅ Use `sprintf()` for zero-padded IDs & decimal prices.

---

## Page 13 — Operators (Part 1)

*Arithmetic, Assignment, Increment/Decrement & Comparison Operators*

> [!TIP]
> Always prefer === and !== over == and != unless you intentionally want loose casting!

### 1. What are Operators?

- Special symbols performing math, assignment, or comparisons on operands.

- **Arithmetic:** + - * / % **
- **Assignment:** = += .= ??=
- **Inc / Dec:** ++$x  $x--
- **Comparison:** == === <=>
- **Logical:** && || ! ??
- **Bitwise:** & | ^ ~ <<

### 2. Arithmetic Operators

| Operator | Name | Example ($a=10, $b=3) | Output |
|---|---|---|---|
| + | Addition | $a + $b | 13 |
| - | Subtraction | $a - $b | 7 |
| * | Multiplication | $a * $b | 30 |
| / | Division (float if needed) | $a / $b | 3.333333... |
| intdiv() | Integer division | intdiv(10, 3) | 3 |
| % | Modulo (Remainder) | $a % $b | 1 |
| ** | Exponentiation | 2 ** 5 | 32 |

### 3. Assignment Operators

| Op | Equivalent To | Result ($x=10) |
|---|---|---|
| $x += 5 | $x = $x + 5 | 15 |
| $x -= 3 | $x = $x - 3 | 7 |
| $x *= 2 | $x = $x * 2 | 20 |
| $x /= 2 | $x = $x / 2 | 5 |
| $s .= "!" | $s = $s . "!" | Concatenate |
| $x ??= 9 | $x = $x ?? 9 | Assign if null |

### 4. String Concatenation (. vs .=)

- Unlike JavaScript/Python (`+`), PHP joins strings with dot (.)!

```php
$msg = "Hello";
$msg .= " World";
echo $msg . "!";
```

**Output:**

```text
Hello World!
```

### 5. Increment & Decrement

- `++$x` (Pre): increments FIRST, then returns.
- `$x++` (Post): returns FIRST, then increments.

```php
$a = 5; $b = $a++;
$c = 5; $d = ++$c;
echo "a=$a,b=$b | c=$c,d=$d";
```

**Output:**

```text
a=6,b=5 | c=6,d=6
```

### 6. Comparison Operators

| Op | Name | Example | Result | Notes |
|---|---|---|---|---|
| == | Loose Equal | 5 == "5" | true | Converts types automatically |
| === | Strict Identical | 5 === "5" | false | Same value AND same type |
| != / `<>` | Loose Not Equal | 5 != "6" | true | Compares after type juggle |
| !== | Strict Not Identical | 5 !== "5" | true | Preferred check! |
| < / > / <= / >= | Relational | 10 >= 10 | true | Numeric or lexical strings |
| <=> | Spaceship | 3 <=> 5 | -1 | -1 (less), 0 (eq), 1 (greater) |

### 7. Spaceship Operator (<=>)

- Ideal for custom `usort()` sorting comparators!

```php
echo (2<=>5) . " " . (5<=>5) . " " . (9<=>5);
```

**Output:**

```text
-1 0 1
```

### 8. == vs === Subtle Examples

```php
var_dump("" == false, "" === false);
```

**Output:**

```text
bool(true)
bool(false)
```

> [!NOTE]
> For `strpos('hello', 'h')` returning `0`, always check `!== false`, never `!= false`!

### 9. Division by Zero (PHP 8+)

- ❌ `10 / 0` or `10 % 0` throws DivisionByZeroError in PHP 8+ (used to be Warning).
- ❌ `fdiv(10, 0)` returns `INF` cleanly if IEEE infinity is intended.

### 10. Key Points

- ✅ Use `.` and `.=` for joining strings (never `+`).
- ✅ Use `===` and `!==` by default to avoid type coercion bugs.
- ✅ Use `intdiv()` for integer division & `**` for exponents.
- ✅ Use `<=>` inside `usort()` sorting callbacks.

---

## Page 14 — Operators (Part 2)

*Logical, Null Coalescing, Ternary, Nullsafe, Bitwise & Precedence*

> [!TIP]
> Always use && and || instead of low-precedence and/or words in assignments!

### 1. Logical Operators & Truth Table

| Operator | Meaning | Example | Output | Note |
|---|---|---|---|---|
| && / and | Logical AND | true && false | false | Short-circuits if left is false |
| \|\| / or | Logical OR | true \|\| false | true | Short-circuits if left is true |
| ! | Logical NOT | !true | false | Inverts boolean truth value |
| xor | Exclusive OR | true xor true | false | True if strictly ONE is true |

> [!WARNING]
> **Precedence Trap:** `$x = false || true;` is `true`, whereas `$x = false or true;` assigns `false` FIRST (`=` binds tighter than `or`)!

### 2. Short-Circuit Evaluation

- PHP stops evaluating as soon as result is certain!

```php
$user = null;
if ($user !== null && $user->active) {
  echo "Active";
}
echo "Safe!";
```

**Output:**

```text
Safe!
```

### 3. Ternary (? :) & Elvis (?:)

- **Ternary:** `$cond ? $yes : $no`
- **Elvis:** `$val ?: $default` (uses left if truthy).

```php
$age = 20;
$tag = ($age >= 18) ? "Adult" : "Minor";
$name = "" ?: "Guest";
echo "$tag | $name";
```

**Output:**

```text
Adult | Guest
```

### 4. Null Coalescing (?? and ??=)

- Checks `isset()` (exists AND not `null`), without undefined-key warnings!
- Great for `$_GET`, `$_POST` & config defaults.

```php
$data = ["qty" => 0];
// Keeps 0! (Unlike Elvis ?:)
echo $data["qty"] ?? 1;
echo " | " . ($data["city"] ?? "NA");
```

**Output:**

```text
0 | NA
```

### 5. Nullsafe Operator (?->) [PHP 8+]

- Safely chains object calls — short-circuits to `null` if any step is `null`.

**Clean Nullsafe Chain:**

```php
$country = $user?->getAddress()?->country ?? 'Unknown';
```

### 6. Bitwise Operators

| Op | Name | 5 &/^/\| 3 | Result |
|---|---|---|---|
| & | AND | 0101 & 0011 | 1 |
| \| | OR | 0101 \| 0011 | 7 |
| ^ | XOR | 0101 ^ 0011 | 6 |
| ~ | NOT | ~5 | -6 |
| << / >> | Shift L/R | 5 << 1 / 5 >> 1 | 10 / 2 |

### 7. Execution, Error & Type Ops

| Operator | Role |
|---|---|
| instanceof | Check if object implements class/interface |
| @expr | Suppress warnings (avoid! use try/catch) |
| `cmd` | Backtick shell exec (disabled in safe setups) |

```php
$dt = new DateTime();
var_dump($dt instanceof DateTimeInterface);
```

**Output:**

```text
bool(true)
```

### 8. Operator Precedence (High → Low)

1. `new`, `()`, `[]`, `->`, `?->`
2. `**`, `++`, `--`, `!`, `(cast)`
3. `*`, `/`, `%` then `+`, `-`, `.`
4. `<`, `<=`, `>`, `>=` then `==`, `===`
5. `&&` → `||` → `??` → `?:`
6. `=`, `+=`, `??=` → `and` → `or`

### 9. ?? vs ?: Key Difference

```php
$x = "0";
echo "?? => " . ($x ?? "def");
echo " | ?: => " . ($x ?: "def");
```

**Output:**

```text
?? => 0 | ?: => def
```

### 10. Common Mistakes

- ❌ Nesting unparenthesized ternaries `a ? b : c ? d : e` — Fatal Error in PHP 8+!
- ❌ Silencing errors with `@` hides critical production bugs.

### 11. Key Points

- ✅ Use `&&` / `||` everywhere; avoid low-precedence `and`/`or`.
- ✅ Use `??` for array keys/null defaults (preserves `0` and `""`).
- ✅ Use `?->` (PHP 8) to replace deep `if ($a && $a->b)` pyramids.
- ✅ Parenthesize complex expressions to keep precedence explicit.

---

## Page 15 — Conditionals & match

*if, else, elseif, switch & Modern PHP 8 match() Expressions*

> [!TIP]
> Prefer PHP 8 match() over switch for strict === comparison, no fallthrough, and direct return!

### 1. What are Conditionals?

- Control structures execute different branches based on boolean conditions.

```mermaid
flowchart TD
    Q{"Condition?"} -->|True| Y["Run if-block"]
    Q -->|False| N["Run else-block"]
```

### 2. if & if-else Statements

```php
$score = 78;
if ($score >= 50) {
  echo "Pass";
} else {
  echo "Fail";
}
```

**Output:**

```text
Pass
```

### 3. if - elseif - else Ladder

- Checks multiple conditions sequentially; `elseif` can be one word.

```php
$m = 86;
if ($m >= 90) echo "Grade A";
elseif ($m >= 75) echo "Grade B";
else echo "Grade C";
```

**Output:**

```text
Grade B
```

### 4. Nested Conditions & Guard Clauses

- Deep nested `if` hurts readability — use early-return **guard clauses** instead!

```php
function ship(bool $paid, bool $stock): string {
  if (!$paid)  return "Pay first";
  if (!$stock) return "Out of stock";
  return "Shipped";
}
echo ship(true, false);
```

**Output:**

```text
Out of stock
```

### 5. The switch Statement

- Matches one expression loosely (`==`) against multiple `case` arms.
- Must end each case with break; to prevent fallthrough!

```php
$day = "Mon";
switch ($day) {
  case "Sat":
  case "Sun": echo "Weekend"; break;
  default: echo "Workday";
}
```

**Output:**

```text
Workday
```

### 6. PHP 8 match() Expression

- An expression returning a value cleanly with strict === comparison and NO `break`!
- Supports comma-separated arms & throws `UnhandledMatchError` if no arm matches.

```php
$code = 404;
$msg = match ($code) {
  200, 201 => "OK",
  404 => "Not Found",
  default => "Error",
};
echo $msg;
```

**Output:**

```text
Not Found
```

### 7. switch vs match() Comparison

| Feature | switch | match() [PHP 8+] |
|---|---|---|
| Comparison Type | Loose (==) | Strict (===) |
| Returns Value Directly? | No (assign inside arm) | Yes (it's an expression) |
| Fallthrough Bug Risk? | Yes (needs break;) | No automatic fallthrough |
| Missing Case Behavior | Continues silently | Throws UnhandledMatchError |
| Multi-Line Statements | Yes directly | Only single expressions / fn calls |

### 8. Alternative Template Syntax

- Use `if (...): ... endif;` inside HTML views for crystal-clear blocks.

**View Template:**

```php
<?php if ($isPro): ?>
  <span>PRO Badge</span>
<?php endif; ?>
```

### 9. Truthy match(true) Idiom

- Use `match (true)` as a clean range/rule dispatcher!

```php
$age = 15;
echo match (true) {
  $age < 13 => "Child",
  $age < 20 => "Teen",
  default   => "Adult",
};
```

**Output:**

```text
Teen
```

### 10. Common Mistakes

- ❌ Using `=` instead of `==` inside `if ($x = 5)` (assigns 5, always true!).
- ❌ Forgetting `break;` inside `switch` cases.
- ❌ Forgetting the trailing semicolon `;` after `match (...) { ... };`!

### 11. Key Points

- ✅ Use early returns instead of deeply nested `if` blocks.
- ✅ Use `match()` in PHP 8+ for value mapping & strict matching.
- ✅ `switch` still works well when arms execute multi-line code.
- ✅ Remember `0 == 'foo'` would match in `switch` pre-PHP 8; use `match`.

---

## Page 16 — Loops & Iteration

*for, while, do-while, foreach, break & continue Control Statements*

> [!TIP]
> After foreach ($arr as &$v), ALWAYS call unset($v) to prevent reference bugs!

### 1. Loop Flow Overview

- Loops repeat a code block while a condition holds true or items remain.

```mermaid
flowchart LR
    N0["Init — $i=0"] --> N1["Check — $i < n"]
    N1 --> N2["Run — Body"]
    N2 --> N3["Update — $i++"]
```

### 2. The for Loop (Fixed Count)

**Syntax:**

```php
for (init; condition; update) { ... }
```

```php
for ($i = 1; $i <= 5; $i++) {
  echo $i . " ";
}
```

**Output:**

```text
1 2 3 4 5
```

### 3. The while Loop (Pre-Test)

- Checks condition before each iteration; runs 0+ times.

```php
$n = 3;
while ($n > 0) {
  echo $n-- . " ";
}
```

**Output:**

```text
3 2 1
```

### 4. The do-while Loop (Post-Test)

- Runs body at least once, then checks condition at bottom.

```php
$x = 10;
do {
  echo "Ran once: $x";
} while ($x < 5);
```

**Output:**

```text
Ran once: 10
```

### 5. The foreach Loop (Arrays & Objects)

- Safest way to traverse indexed or associative arrays.

```php
$scores = ["Ann"=>90, "Bob"=>82];
foreach ($scores as $k => $v) {
  echo "$k:$v ";
}
```

**Output:**

```text
Ann:90 Bob:82
```

### 6. Modifying In-Place with &$val

- Prefix `&` modifies array elements in-place; unset($v) right after!

```php
$nums = [1, 2, 3];
foreach ($nums as &$v) { $v *= 10; }
unset($v);
echo implode(",", $nums);
```

**Output:**

```text
10,20,30
```

### 7. break & Nested Level Break (break 2)

- `break` exits current loop; `break 2` exits outer loop too!

```php
for ($i = 1; $i <= 5; $i++) {
  if ($i === 4) break;
  echo "$i ";
}
```

**Output:**

```text
1 2 3
```

### 8. continue Statement (Skip Turn)

- Skips remainder of current iteration and jumps to next step.

```php
for ($i = 1; $i <= 5; $i++) {
  if ($i === 3) continue;
  echo "$i ";
}
```

**Output:**

```text
1 2 4 5
```

### 9. Nested Loops (2D Tables)

- Inner loop completes all turns for each turn of outer loop.

```php
for ($r = 1; $r <= 2; $r++) {
  for ($c = 1; $c <= 3; $c++) echo "($r,$c)";
  echo "\n";
}
```

**Output:**

```text
(1,1)(1,2)(1,3)
(2,1)(2,2)(2,3)
```

### 10. Loop Choice Guide

| Loop | Best Use Case |
|---|---|
| for | Known fixed iteration count |
| while | Streams/DB rows while data remains |
| do-while | Menus / retry at least once |
| foreach | Arrays, Iterators & Collections |

### 11. Common Loop Errors

- ❌ Infinite `while` loop from forgetting `$i++`.
- ❌ Off-by-one error: `$i <= count($arr)` reads out of bounds!
- ❌ Calling `count($arr)` inside loop header unnecessarily.
- ❌ Using `continue;` inside a `switch` (acts like `break` in PHP — emits warning!).

### 12. Key Points

- ✅ Prefer `foreach` over manual index loops for arrays.
- ✅ Always `unset($ref)` right after reference `foreach` loops.
- ✅ Use `break N` / `continue N` to control nested loops cleanly.
- ✅ Cache `count()` before heavy `for` loops.

---

## Page 17 — Pattern & Loop Logic

*Classic Interview Patterns, Math Algorithms & Array Loop Exercises*

> [!TIP]
> Master outer loop (rows) vs inner loop (spaces & columns) to build any pattern fast!

### 1. Right Triangle Stars

```php
for ($r = 1; $r <= 4; $r++) {
  echo str_repeat("* ", $r) . "\n";
}
```

**Output:**

```text
*
* *
* * *
* * * *
```

### 2. Inverted Star Triangle

```php
for ($r = 4; $r >= 1; $r--) {
  echo str_repeat("* ", $r) . "\n";
}
```

**Output:**

```text
* * * *
* * *
* *
*
```

### 3. Centered Pyramid

```php
$n = 4;
for ($r = 1; $r <= $n; $r++) {
  echo str_repeat(" ", $n - $r);
  echo str_repeat("* ", $r) . "\n";
}
```

**Output:**

```text
   *
  * *
 * * *
* * * *
```

### 4. Number Triangle

```php
for ($r = 1; $r <= 4; $r++) {
  for ($c = 1; $c <= $r; $c++) echo "$c ";
  echo "\n";
}
```

**Output:**

```text
1
1 2
1 2 3
1 2 3 4
```

### 5. Floyd's Number Triangle

```php
$k = 1;
for ($r = 1; $r <= 4; $r++) {
  for ($c = 1; $c <= $r; $c++) echo $k++ . " ";
  echo "\n";
}
```

**Output:**

```text
1
2 3
4 5 6
7 8 9 10
```

### 6. Alphabet Triangle (chr)

```php
for ($r = 0; $r < 4; $r++) {
  for ($c = 0; $c <= $r; $c++)
    echo chr(65 + $c) . " ";
  echo "\n";
}
```

**Output:**

```text
A
A B
A B C
A B C D
```

### 7. Fibonacci Series

```php
$a = 0; $b = 1;
for ($i = 0; $i < 7; $i++) {
  echo "$a ";
  [$a, $b] = [$b, $a + $b];
}
```

**Output:**

```text
0 1 1 2 3 5 8
```

### 8. Prime Number Check

```php
$n = 29; $prime = $n > 1;
for ($i = 2; $i * $i <= $n; $i++) {
  if ($n % $i === 0) { $prime = false; break; }
}
echo $prime ? "Prime" : "Not Prime";
```

**Output:**

```text
Prime
```

### 9. Factorial Calculation

```php
$n = 5; $fact = 1;
for ($i = 2; $i <= $n; $i++) $fact *= $i;
echo "$n! = $fact";
```

**Output:**

```text
5! = 120
```

### 10. Reverse Digits & Palindrome

```php
$n = 12321; $orig = $n; $rev = 0;
while ($n > 0) {
  $rev = $rev * 10 + ($n % 10);
  $n = intdiv($n, 10);
}
echo $orig === $rev ? "Palindrome" : "No";
```

**Output:**

```text
Palindrome
```

### 11. Sum, Max & Even Count

```php
$arr = [12, 45, 8, 91, 24];
$max = $arr[0]; $sum = 0;
foreach ($arr as $v) {
  $sum += $v;
  if ($v > $max) $max = $v;
}
echo "Sum=$sum Max=$max";
```

**Output:**

```text
Sum=180 Max=91
```

### 12. Key Points

- ✅ Outer loop drives **rows**; inner loop drives **columns**.
- ✅ Use `str_repeat()` to simplify space/star patterns cleanly.
- ✅ Tuple swap `[$a, $b] = [$b, $a + $b]` keeps Fibonacci tight.
- ✅ Stop prime checks at `$i * $i <= $n` for `O(sqrt(n))` speed.

---

## Page 18 — Strings & Search

*Quotes, Interpolation, Indexing, Substrings & Multi-Byte UTF-8 Safety*

> [!TIP]
> Use PHP 8 str_contains(), str_starts_with() & str_ends_with() instead of ugly strpos() checks!

### 1. Single vs Double Quotes

- **Single (`'...'`):** Literal characters only (`\'` & `\\` escape).
- **Double (`"..."`):** Expands `$variables`, `{$expr}` & `\n`, `\t`.

```php
$x = "PHP";
echo "Hi $x" . ' | Literal $x';
```

**Output:**

```text
Hi PHP | Literal $x
```

### 2. Complex Braces {$var} Syntax

- Wrap array keys or object properties in `{...}` inside strings cleanly.

```php
$u = ["name" => "Zara"];
echo "Welcome, {$u['name']}!";
```

**Output:**

```text
Welcome, Zara!
```

### 3. String Character Layout

| Index / Key | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Value | P | H | P |  | 8 |

```php
$s = "PHP 8";
echo $s[0] . "-" . $s[-1]; // PHP 7.1+
```

**Output:**

```text
P-8
```

### 4. strlen() vs mb_strlen()

- `strlen()` counts bytes (emoji/Hindi chars take 3–4 bytes!).
- `mb_strlen()` counts actual UTF-8 characters.

```php
$s = "Café";
echo strlen($s) . " bytes | " . mb_strlen($s) . " chars";
```

**Output:**

```text
5 bytes | 4 chars
```

### 5. Extracting Parts: substr()

**Syntax:**

```php
substr(string, start, ?length)
```

```php
$s = "Developer";
echo substr($s, 0, 3) . " | " . substr($s, -4);
```

**Output:**

```text
Dev | oper
```

### 6. Finding Position: strpos()

- Returns 0-based index, or false if missing.
- `stripos()` performs case-insensitive search.

```php
$pos = strpos("Hello PHP", "PHP");
echo $pos !== false ? "Found@$pos" : "No";
```

**Output:**

```text
Found@6
```

### 7. Modern Substring Helpers [PHP 8+]

| Function | Returns | Example |
|---|---|---|
| str_contains($hay, $needle) | bool | str_contains("PHP 8.5", "8") -> true |
| str_starts_with($hay, $pre) | bool | str_starts_with("https://", "http") -> true |
| str_ends_with($hay, $suf) | bool | str_ends_with("app.php", ".php") -> true |

```php
var_dump(str_contains("user@mail.com", "@"));
var_dump(str_ends_with("logo.png", ".png"));
```

**Output:**

```text
bool(true)
bool(true)
```

### 8. Splitting Strings into Chars

- `str_split()` splits bytes; `mb_str_split()` handles Unicode!

```php
echo implode("-", mb_str_split("PHP"));
```

**Output:**

```text
P-H-P
```

### 9. Heredoc & Nowdoc Deep Look

```php
$v = 8;
$a = <<<'RAW'
No var: $v
RAW;
echo $a;
```

**Output:**

```text
No var: $v
```

### 10. Common String Bugs

- ❌ Checking `if (strpos($s, $x))` instead of `!== false` (breaks when found at index `0`!).
- ❌ Using `strlen()` instead of `mb_strlen()` on Unicode inputs.
- ❌ Mutating invalid UTF-8 strings with `$str[$i]` indexing.

### 11. Key Points

- ✅ Use `"..."` for interpolation, `'...'` for literal strings.
- ✅ Use `str_contains` / `str_starts_with` / `str_ends_with` in PHP 8+.
- ✅ Prefer `mb_*` string functions for international UTF-8 apps.
- ✅ Negative indices like `$str[-1]` grab characters from the end.

---

## Page 19 — String Functions

*Case, Replace, Trim, Split/Join, Escaping & Formatting Toolkit*

> [!TIP]
> Always escape dynamic user text with htmlspecialchars() before echoing into HTML!

### 1. Case Conversion Functions

| Function | Effect |
|---|---|
| strtolower($s) | all lowercase |
| strtoupper($s) | ALL UPPERCASE |
| ucfirst($s) | Capitalize first letter |
| ucwords($s) | Capitalize Each Word |

```php
echo ucwords(strtolower("hELLO pHP"));
```

**Output:**

```text
Hello Php
```

### 2. Replacing Text: str_replace()

- Replaces all occurrences cleanly (supports array search/replace too!).
- Use `str_ireplace()` for case-insensitive matching.

```php
$t = "I love Java";
echo str_replace("Java", "PHP", $t);
```

**Output:**

```text
I love PHP
```

### 3. Trimming Whitespace

- `trim()` strips spaces/tabs/newlines from both ends (or custom chars!).
- `ltrim()` (left), `rtrim()` (right).

```php
echo "[" . trim("  PHP 8  ") . "]\n";
echo trim("/users/42/", "/");
```

**Output:**

```text
[PHP 8]
users/42
```

### 4. explode() & implode() [Split/Join]

- `explode($sep, $str)` splits a string into an array.
- `implode($sep, $arr)` joins an array back into a string.

```php
$tags = explode(",", "php,sql,api");
echo implode(" | ", $tags);
```

**Output:**

```text
php | sql | api
```

### 5. Padding & Repeating

- `str_pad()` aligns strings; `str_repeat()` multiplies characters.

```php
echo str_pad("42", 5, "0", STR_PAD_LEFT);
echo " " . str_repeat("=", 4);
```

**Output:**

```text
00042 ====
```

### 6. Counting, Reversing & Wrapping

```php
echo substr_count("banana", "na");
echo " | " . strrev("PHP");
echo " | " . str_word_count("Hi PHP 8");
```

**Output:**

```text
2 | PHP | 2
```

> [!NOTE]
> Notice `str_word_count` ignores pure numbers unless charlist passed!

### 7. Number & Currency Formatting

**Syntax:**

```php
number_format(num, decimals, dec_sep, thou_sep)
```

```php
echo number_format(12500.5, 2, ".", ",");
```

**Output:**

```text
12,500.50
```

### 8. Safe HTML Escaping (XSS Shield)

- Converts `< > " ' &` into safe HTML entities before rendering.

```php
$bad = "<script>x</script>";
echo htmlspecialchars($bad, ENT_QUOTES, 'UTF-8');
```

**Output:**

```text
&lt;script&gt;x&lt;/script&gt;
```

### 9. URL Query Encoding

- `urlencode()` encodes URL query values; `http_build_query()` serializes arrays.

```php
echo http_build_query(['q'=>'php 8', 'p'=>2]);
```

**Output:**

```text
q=php+8&p=2
```

### 10. String Manipulation Summary

| Task | Function | Return Type |
|---|---|---|
| Split CSV / text to array | explode(',', $str) | array |
| Join array to string | implode('-', $arr) | string |
| Escape user HTML safely | htmlspecialchars($str, ENT_QUOTES) | string |
| Strip tags completely | strip_tags($html) | string |
| Compare ignoring case | strcasecmp($a, $b) | int (0 if equal) |

### 11. Key Points

- ✅ Strings are mutable by index, though most functions return a new string.
- ✅ `explode`/`implode` pair cleanly for CSVs, slugs & tags.
- ✅ Always escape output with `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.
- ✅ `trim($path, '/')` makes URL routing super clean!

---

## Page 20 — Arrays

*Indexed, Associative and Multidimensional Data Structures*

> [!TIP]
> PHP arrays are ordered hash maps — one unified structure for lists and dictionaries!

### 1. What is a PHP Array?

- Stores multiple values inside a single variable.
- Internally implemented as ordered hash maps.
- Holds any mix of ints, strings, objects, or sub-arrays.

```php
$fruits = ["Apple", "Banana", "Mango"];
echo $fruits[0] . " & " . $fruits[2];
```

**Output:**

```text
Apple & Mango
```

### 2. Creating Arrays

- Modern short syntax `[...]` is preferred everywhere.
- Use `range(1, 5)` to generate quick sequences.

```php
$nums  = [10, 20, 30];
$seq   = range(1, 4);
$empty = [];
echo implode(",", $seq);
```

**Output:**

```text
1,2,3,4
```

### 3. Indexed Array Layout

| Index / Key | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Value | 10 | 20 | 30 | 40 |

- Automatic keys start at 0; `array_is_list()` (PHP 8.1) checks 0..n.

```php
$a = [10, 20, 30, 40];
echo $a[1] . ", " . end($a);
```

**Output:**

```text
20, 40
```

### 4. Associative Arrays

- Custom string keys mapped to values using `=>`.

**Syntax:**

```php
$map = ["key" => "value", ...];
```

```php
$user = ["name" => "Ali", "age" => 22];
echo "{$user['name']} ({$user['age']})";
```

**Output:**

```text
Ali (22)
```

### 5. Adding & Updating Items

- `$arr[] = $v` appends to the end; `$arr[$k] = $v` sets key.

```php
$colors = ["Red", "Blue"];
$colors[] = "Green";
$colors[1] = "Sky";
echo implode(", ", $colors);
```

**Output:**

```text
Red, Sky, Green
```

### 6. Removing Items Safely

- `unset()` leaves an index hole; call `array_values()` to re-index `0..n`.

```php
$n = [10, 20, 30];
unset($n[1]);
$clean = array_values($n);
echo implode("-", $clean);
```

**Output:**

```text
10-30
```

### 7. Multidimensional Arrays

- Nested arrays representing grids, menus, or DB query tables.

```php
$grid = [
  ["name" => "Mia", "score" => 92],
  ["name" => "Leo", "score" => 85],
];
echo $grid[1]["name"] . ": " . $grid[0]["score"];
```

**Output:**

```text
Leo: 92
```

### 8. Looping with foreach

- Reads both keys and values cleanly in insertion order.

```php
$cap = ["IN" => "Delhi", "JP" => "Tokyo"];
foreach ($cap as $k => $v) {
  echo "$k:$v ";
}
```

**Output:**

```text
IN:Delhi JP:Tokyo
```

### 9. Spread & Destructuring

- `...$arr` unpacks lists (and string keys since PHP 8.1!).

```php
$a = [1, 2]; $b = [...$a, 3, 4];
[$first, $second] = $b;
echo "$first-$second (" . count($b) . ")";
```

**Output:**

```text
1-2 (4)
```

### 10. Keys, Values & Array Info

| Function | Returns |
|---|---|
| count($a) | Number of elements |
| array_keys($a) | All keys as indexed array |
| array_values($a) | Re-indexed values (0..n-1) |
| array_flip($a) | Swaps keys with values |
| array_is_list($a) | true if keys are 0..count-1 |

### 11. Common Array Gotchas

- ❌ `$a + $b` keeps LEFT array keys instead of overwriting!
- ❌ Accessing missing `$a['k']` emits warning — use `$a['k'] ?? ''`.
- ❌ `$arr[-1]` does NOT work on arrays (use `array_key_last()` or `end()`).

### 12. Key Points

- ✅ Prefer short `[...]` syntax everywhere.
- ✅ Arrays power lists, hash maps & JSON records.
- ✅ Use `array_values()` after `unset()` to keep sequential indices.
- ✅ Spread `[...$a, ...$b]` merges arrays cleanly in PHP 8.1+.

---

## Page 21 — Array Functions (1)

*Adding, Removing, Searching, Slicing, Merging & Set Differences*

> [!TIP]
> Always pass strict = true as the 3rd argument to in_array() and array_search()!

### 1. Push, Pop, Shift & Unshift

| Function | Position | Mutates? |
|---|---|---|
| array_push($a, $x) | Add end | Yes (returns count) |
| array_pop($a) | Remove end | Yes (returns item) |
| array_unshift($a,$x) | Add start | Yes (re-indexes) |
| array_shift($a) | Remove start | Yes (re-indexes) |

```php
$s = [1, 2];
array_push($s, 3); $last = array_pop($s);
echo "last=$last count=" . count($s);
```

**Output:**

```text
last=3 count=2
```

### 2. Searching Values: in_array()

- Checks if value exists; pass true for strict `===` comparison!

```php
$roles = ["admin", "editor"];
var_dump(in_array("editor", $roles, true));
```

**Output:**

```text
bool(true)
```

### 3. Key Lookup & Value Search

- `array_search()` finds the key for a value.
- `array_key_exists()` returns true even if value is `null`!

```php
$u = ["a" => null, "b" => 5];
var_dump(array_key_exists("a", $u));
echo array_search(5, $u, true);
```

**Output:**

```text
bool(true)
b
```

### 4. Extracting Range: array_slice()

- Returns sub-array **without** modifying original.

**Syntax:**

```php
array_slice($arr, $offset, ?$length, $preserveKeys)
```

```php
$x = [10, 20, 30, 40, 50];
echo implode(",", array_slice($x, 1, 3));
```

**Output:**

```text
20,30,40
```

### 5. Replacing In-Place: array_splice()

- Removes/replaces a slice **inside** original array.

```php
$a = ["A", "B", "C", "D"];
array_splice($a, 1, 2, ["X", "Y"]);
echo implode("-", $a);
```

**Output:**

```text
A-X-Y-D
```

### 6. Merging & Combining

- `array_merge()` appends numeric keys & overwrites string keys.
- `array_combine($keys, $vals)` builds map from 2 arrays.

```php
$m = array_combine(["id","name"], [1,"Sam"]);
echo $m["id"] . ":" . $m["name"];
```

**Output:**

```text
1:Sam
```

### 7. Set Operations (Diff & Intersect)

- **Array $a only:** diff
- **Intersection (Array $a ∩ Array $b):** intersect
- **Array $b only:** diff

```php
$a = [1, 2, 3]; $b = [2, 3, 4];
echo implode(",", array_diff($a, $b)) . " | ";
echo implode(",", array_intersect($a, $b));
```

**Output:**

```text
1 | 2,3
```

### 8. Chunking & Deduplication

- `array_unique()` removes duplicates; `array_chunk()` splits into pages/batches.

```php
$u = array_unique([1, 2, 2, 3, 1]);
echo implode(",", $u);
```

**Output:**

```text
1,2,3
```

### 9. Compact, Reverse & Pad

```php
$rev = array_reverse([1, 2, 3]);
$pad = array_pad([5], 3, 0);
echo implode(",", $rev) . " | " . implode(",", $pad);
```

**Output:**

```text
3,2,1 | 5,0,0
```

### 10. First & Last Helpers [PHP 7.3+/8.5]

- `array_key_first()` / `array_key_last()` inspect edges without moving internal pointer.
- `array_first()` / `array_last()` added natively in PHP 8.5!

```php
$x = ["k1"=>10, "k2"=>99];
echo array_key_first($x) . ":" . $x[array_key_last($x)];
```

**Output:**

```text
k1:99
```

### 11. Mutation vs Non-Mutation Watch

- ❌ `array_push/pop/splice` mutate `$arr` directly (pass-by-ref!).
- ❌ `array_slice/merge/diff` return a NEW array — save the result!
- ❌ `array_unique()` preserves old keys — wrap with `array_values()` if creating JSON!

### 12. Key Points

- ✅ Always use `in_array($v, $a, true)` for strict matching.
- ✅ `array_slice` copies safely; `array_splice` edits in-place.
- ✅ `array_combine` pairs separate keys & values lists.
- ✅ Re-index `array_unique()` / `array_diff()` before `json_encode()`!

---

## Page 22 — Array Functions (2)

*map, filter, reduce, Sorting Algorithms, array_column & Utilities*

> [!TIP]
> Remember: sort() changes keys to 0..n, whereas asort() keeps your associative keys intact!

### 1. Transform: array_map()

- Applies a callback to every item; returns transformed array.
- Note: **callback comes FIRST** (`array_map($fn, $arr)`).

```php
$nums = [1, 2, 3, 4];
$sq = array_map(fn($n) => $n ** 2, $nums);
echo implode(",", $sq);
```

**Output:**

```text
1,4,9,16
```

### 2. Filter: array_filter()

- Keeps elements where callback returns `true` (preserves keys!).
- Note: **array comes FIRST** (`array_filter($arr, $fn)`).

```php
$n = [5, 12, 3, 18];
$big = array_filter($n, fn($v) => $v >= 10);
echo implode(",", $big);
```

**Output:**

```text
12,18
```

### 3. Aggregate: array_reduce()

- Reduces entire array into a single value (sum, product, grouped map).

```php
$cart = [100, 250, 50];
$sum = array_reduce($cart, fn($acc, $x) => $acc + $x, 0);
echo "Total: $sum";
```

**Output:**

```text
Total: 400
```

### 4. Column & Grouping: array_column()

- Extracts one field from nested DB rows (optionally indexed by ID key!).

```php
$users = [
  ['id'=>10, 'name'=>'Eva'],
  ['id'=>20, 'name'=>'Raj'],
];
$map = array_column($users, 'name', 'id');
echo $map[20];
```

**Output:**

```text
Raj
```

### 5. Counting Occurrences & Math

- `array_count_values()`, `array_sum()`, `array_product()`, `max()`, `min()`.

```php
$votes = ["A", "B", "A", "A"];
$cnt = array_count_values($votes);
echo "A=" . $cnt["A"] . " sum=" . array_sum([2,4,6]);
```

**Output:**

```text
A=3 sum=12
```

### 6. Sorting Functions Matrix

| Function | Sorts By | Order | Keeps Keys? |
|---|---|---|---|
| sort() / rsort() | Value | Asc / Desc | No (re-indexes) |
| asort() / arsort() | Value | Asc / Desc | Yes |
| ksort() / krsort() | Key | Asc / Desc | Yes |
| usort() / uasort() | Custom fn | <=> cmp | No / Yes |

### 7. Basic Sorting Examples

```php
$prices = ["Pen"=>10, "Bag"=>50, "Cup"=>25];
asort($prices);
echo implode(",", array_keys($prices));
```

**Output:**

```text
Pen,Cup,Bag
```

### 8. Custom Sort with usort() & <=>

- Combine `usort()` with spaceship `<=>` for multi-field object/row sorting.

```php
$rows = [['age'=>30], ['age'=>19], ['age'=>25]];
usort($rows, fn($a,$b) => $a['age'] <=> $b['age']);
echo implode(",", array_column($rows, 'age'));
```

**Output:**

```text
19,25,30
```

### 9. Validation Helpers [PHP 8.4+]

- `array_find()`, `array_any()`, `array_all()` simplify predicate checks in PHP 8.4+!

```php
$nums = [2, 4, 6];
var_dump(array_all($nums, fn($n) => $n % 2 === 0));
echo array_find($nums, fn($n) => $n > 3);
```

**Output:**

```text
bool(true)
4
```

### 10. Chaining Transformation Pipeline

```mermaid
flowchart LR
    N0["Raw Data"] --> N1["filter — >0"]
    N1 --> N2["map — * 1.1"]
    N2 --> N3["sum — Total"]
```

```php
$raw = [-5, 10, 20];
$pos = array_filter($raw, fn($v) => $v > 0);
$tax = array_map(fn($v) => $v * 1.1, $pos);
echo array_sum($tax);
```

**Output:**

```text
33
```

### 11. Watch Out!

- ❌ Sort functions return `true` (bool), NOT the sorted array — they mutate in-place!
- ❌ `array_filter()` without a callback strips all falsy items (`0`, `""`, `null`, `false`)!
- ❌ JSON bug: `[1=>"b", 3=>"d"]` from `array_filter` encodes as JSON `{}` object unless wrapped in `array_values()`!

### 12. Key Points

- ✅ `array_map($fn, $a)` transforms; `array_filter($a, $fn)` selects.
- ✅ Notice opposite argument order between `array_map` & `array_filter`!
- ✅ All `sort()` variants mutate in-place and return `true`.
- ✅ `array_column()` is huge for formatting PDO database results.

---

## Page 23 — Functions

*Modular Code, Typed Parameters, Named Arguments & Variadics*

> [!TIP]
> Use union types (int|float) and named arguments in PHP 8 for crystal-clear self-documenting APIs!

### 1. What is a Function?

- A reusable named code block performing a single task.
- Eliminates duplicate logic (**DRY**: *Don't Repeat Yourself*).

```php
function greet(): void {
  echo "Hello PHP!";
}
greet();
```

**Output:**

```text
Hello PHP!
```

### 2. Parameters vs Arguments

- **Parameter:** Variable listed in definition (`$name`).
- **Argument:** Actual value passed at call site (`"Aria"`).

```php
function add(int $a, int $b): int {
  return $a + $b;
}
echo add(4, 6);
```

**Output:**

```text
10
```

### 3. Default Parameter Values

- Optional parameters must come after required ones.

```php
function tax(float $amt, float $rate = 0.1): float {
  return $amt * $rate;
}
echo tax(200) . " | " . tax(200, 0.2);
```

**Output:**

```text
20 | 40
```

### 4. Return Types, ?Nullable & void

| Declaration | Meaning |
|---|---|
| : int / : string | Must return exact type |
| : ?string | Returns string OR null |
| : int\|float | Union type (PHP 8.0+) |
| : void | Returns nothing (return;) |
| : never | Never returns (throws/exits) |

### 5. Named Arguments [PHP 8.0+]

- Pass values by parameter name — order doesn't matter & skips defaults!

```php
function makeBtn(string $txt, bool $big=false, string $col='blue'): string {
  return "$txt:$col:" . ($big ? 'L' : 'S');
}
echo makeBtn(txt: "Save", col: "green");
```

**Output:**

```text
Save:green:S
```

### 6. Variadic Functions (...$args)

- Accepts any number of arguments gathered into an array.
- Also unpack arrays with `add(...$nums)`!

```php
function total(int ...$nums): int {
  return array_sum($nums);
}
echo total(10, 20, 30);
```

**Output:**

```text
60
```

### 7. Returning Multiple Values

- Return an array & unpack cleanly via destructuring `[$a, $b] = ...`.

```php
function minMax(array $n): array {
  return [min($n), max($n)];
}
[$lo, $hi] = minMax([7, 2, 9]);
echo "Min=$lo Max=$hi";
```

**Output:**

```text
Min=2 Max=9
```

### 8. Mixed & Never Return Types

- `mixed` = `object|resource|array|string|int|float|bool|null`.
- `never` (PHP 8.1) guarantees `exit`, `die`, or `throw`.

**Redirect Helper:**

```php
function redirect(string $url): never {
  header("Location: $url");
  exit;
}
```

### 9. Function Execution Flow

```mermaid
flowchart LR
    N0["Caller — add(4,6)"] --> N1["Bind Args — $a=4,$b=6"]
    N1 --> N2["Run Body — $a+$b"]
    N2 --> N3["Return — 10"]
```

> [!NOTE]
> Function names in PHP are **case-insensitive**, but always write exact camelCase!

### 10. Checking & Unpacking Safely

```php
var_dump(function_exists("strlen"));
$args = [5, 8];
echo (fn($a, $b) => $a + $b)(...$args);
```

**Output:**

```text
bool(true)
13
```

### 11. Common Function Mistakes

- ❌ Redeclaring same function name in two files (use `require_once`).
- ❌ Code after `return` executes never (unreachable).
- ❌ Passing positional args AFTER named args → Syntax Error!

### 12. Key Points

- ✅ Keep functions small, focused & single-purpose.
- ✅ Always declare parameter and return type hints.
- ✅ Use named args when functions have optional boolean flags.
- ✅ Use `...$items` variadics for flexible argument lists.

---

## Page 24 — Scope & Recursion

*Local, Global, Static Variables, Pass-by-Reference & Call Stacks*

> [!TIP]
> Prefer passing variables into functions via parameters rather than relying on global state!

### 1. Local Scope Inside Functions

- Variables created inside a function are local and invisible outside.
- Functions do NOT automatically read outer file variables (unlike Python/JS!).

```php
$x = 50;
function test(): void {
  $x = 10; // completely separate!
  echo "Inside:$x ";
}
test(); echo "Out:$x";
```

**Output:**

```text
Inside:10 Out:50
```

### 2. Global Keyword & $GLOBALS

- Import outer top-level variables explicitly via `global` or `$GLOBALS['name']`.

```php
$tax = 5;
function apply(): void {
  global $tax;
  echo $tax * 2;
}
apply();
```

**Output:**

```text
10
```

### 3. Static Function Variables

- `static` preserves value between calls to the same function!

```php
function counter(): void {
  static $n = 0;
  echo ++$n . " ";
}
counter(); counter(); counter();
```

**Output:**

```text
1 2 3
```

### 4. Pass by Value (Default)

- PHP passes scalars and arrays **by value** (copy-on-write) — caller variable stays safe.

```php
function dbl(int $x): void { $x *= 2; }
$a = 5;
dbl($a);
echo $a; // Unchanged!
```

**Output:**

```text
5
```

### 5. Pass by Reference (&$param)

- Prefix `&` modifies the caller's original variable directly (how `sort()` works!).

```php
function addFive(int &$n): void {
  $n += 5;
}
$v = 10;
addFive($v);
echo $v;
```

**Output:**

```text
15
```

### 6. Objects Are Handle-Passed!

- Passing an object shares its handle, so property changes persist outside.

```php
$u = (object)["pts" => 10];
function bonus(object $o): void { $o->pts += 5; }
bonus($u); echo $u->pts;
```

**Output:**

```text
15
```

### 7. What is Recursion?

- A function calling itself on a smaller subproblem.
- Must have: **Base Case** (stops) + **Recursive Step**.

```mermaid
flowchart TB
    L0["fact(3) -> 3 * fact(2)"]
    L0 --> L1["fact(2) -> 2 * fact(1)"]
    L1 --> L2["fact(1) -> base return 1"]
```

### 8. Recursive Factorial & Sum

```php
function fact(int $n): int {
  if ($n <= 1) return 1;
  return $n * fact($n - 1);
}
echo fact(5);
```

**Output:**

```text
120
```

### 9. Practical Recursion: Nested Tree

- Ideal for nested categories, menus & recursive directory scans.

```php
function sumTree(array $a): int {
  $s = 0;
  foreach ($a as $v)
    $s += is_array($v) ? sumTree($v) : $v;
  return $s;
}
echo sumTree([1, [2, [3, 4]]]);
```

**Output:**

```text
10
```

### 10. Scope Comparison Summary

| Scope | Lifetime | Accessible Where? |
|---|---|---|
| Local | Single call | Inside declared function |
| Global | Whole request | Outside + via global |
| Static | Whole request | Persists inside one fn |
| Superglobal | Whole request | Everywhere automatically |

### 11. Recursion & Scope Pitfalls

- ❌ Missing base case → stack overflow crash!
- ❌ Reaching outer `$db` inside function silently fails (`Undefined variable`) without parameter or `global`.
- ❌ Passing literal `addFive(10)` to `&$n` throws Error.

### 12. Key Points

- ✅ PHP isolates function local scope cleanly by default.
- ✅ Inject dependencies via parameters instead of `global`.
- ✅ Use `static` variables sparingly (e.g., per-request memoization).
- ✅ Ensure every recursive function shrinks toward a base case.

---

## Page 25 — Closures & Callbacks

*Anonymous Functions, Arrow fn(), First-Class Callables & Built-ins*

> [!TIP]
> Use fn($x) => ... for clean 1-line callbacks — it auto-captures outer variables by value!

### 1. Anonymous Functions (Closures)

- Functions without a name assigned to variables or passed as callbacks.
- Note trailing semicolon `;` after closing brace!

```php
$sayHi = function (string $n): string {
  return "Hi, $n!";
};
echo $sayHi("Mira");
```

**Output:**

```text
Hi, Mira!
```

### 2. Importing Scope: use ($var)

- Closures don't auto-capture outer scope — pass `use ($x)` explicitly!
- Use `use (&$x)` to mutate outer variable.

```php
$tax = 1.18;
$calc = function ($p) use ($tax) { return $p * $tax; };
echo $calc(100);
```

**Output:**

```text
118
```

### 3. Arrow Functions (fn =>) [7.4+]

- Concise single-expression closures returning automatically.
- Auto-captures outer variables by value (no `use` keyword needed!).

```php
$mult = 3;
$fn = fn(int $x): int => $x * $mult;
echo $fn(7);
```

**Output:**

```text
21
```

### 4. Closures vs Arrow Functions

| Feature | function() | fn() => |
|---|---|---|
| Body lines | Multi-line `{ ... }` | Single expression only |
| Outer variables | Explicit `use ($v)` | Auto-capture by value |
| Mutate outer &$v | Yes with use(&$v) | No (by-value only) |
| Return keyword | Explicit `return` | Implicit return |

### 5. Callbacks & callable Type

- Higher-order functions take callbacks via `callable` or `Closure`.

```php
function runTwice(int $x, callable $fn): int {
  return $fn($fn($x));
}
echo runTwice(2, fn($v) => $v + 3);
```

**Output:**

```text
8
```

### 6. First-Class Callables (...) [8.1+]

- Modern `fn(...)` creates a Closure directly without string quotes!

```php
$words = [" php ", " sql "];
$clean = array_map(trim(...), $words);
echo implode("|", $clean);
```

**Output:**

```text
php|sql
```

### 7. Returning a Closure (Factory)

- Build customized multiplier or route middleware factories.

```php
function multiplier(int $k): Closure {
  return fn(int $n): int => $n * $k;
}
$triple = multiplier(3);
echo $triple(11);
```

**Output:**

```text
33
```

### 8. Essential Math Built-ins

| Function | Result |
|---|---|
| abs(-15) / pow(2,4) | 15 / 16 |
| round(3.456, 2) | 3.46 |
| ceil(4.1) / floor(4.9) | 5 / 4 |
| random_int(1, 6) | Cryptographically secure 1..6 |

### 9. Invoking Any Callback

- Invoke `$cb($arg)` directly or use `call_user_func_array($cb, $args)`.

```php
$cb = strtoupper(...);
echo $cb("modern php");
```

**Output:**

```text
MODERN PHP
```

### 10. Valid PHP Callable Forms

- ✅ Closure: `fn($x) => $x`
- ✅ First-class: `strlen(...)` or `$obj->save(...)`
- ✅ Array pair: `[$user, 'save']` or `[Helper::class, 'run']`
- ✅ Invokable object implementing `__invoke()`

### 11. Common Mistakes

- ❌ Using `rand()` for tokens/OTPs instead of `random_int()`!
- ❌ Forgetting `;` after `function() { ... };`.
- ❌ Expecting `fn()` to modify an outer counter by reference.

### 12. Key Points

- ✅ Arrow `fn()` simplifies `array_map`/`array_filter`/`usort` calls.
- ✅ Standard closures need `use ($var)` for outer variables.
- ✅ PHP 8.1 `func(...)` replaces legacy `'func'` string callbacks safely.
- ✅ Always use `random_int()` for tokens, codes & dice!

---

## Page 26 — HTTP & Superglobals

*$_GET, $_POST, $_SERVER, Headers, Redirects & Status Codes*

> [!TIP]
> Always call header() BEFORE sending any HTML/echo output, and call exit after Location redirect!

### 1. HTTP Request–Response Model

```mermaid
flowchart LR
    N0["Client — GET / POST"] --> N1["$_GET/$_POST — $_SERVER"]
    N1 --> N2["PHP Logic — Response"]
    N2 --> N3["HTTP Headers — + Body"]
```

- Superglobals are auto-populated per request and available everywhere.

### 2. $_GET — Query Parameters

- Reads URL query strings: `/search.php?q=php&page=2`.
- Bookmarkable & visible in address bar — never send passwords!

**Reading Safely:**

```php
$q = trim($_GET['q'] ?? '');
$page = max(1, (int) ($_GET['page'] ?? 1));
echo htmlspecialchars($q);
```

### 3. $_POST — Form Body Payloads

- Sent in HTTP body (`application/x-www-form-urlencoded` or `multipart/form-data`).
- Use for login, signup, updates & large data.

**Handle POST:**

```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $email = trim($_POST['email'] ?? '');
}
```

### 4. GET vs POST Comparison

| Aspect | GET | POST |
|---|---|---|
| Location | URL query string | HTTP request body |
| Visibility | Visible in URL & history | Hidden from URL bar |
| Size Limit | ~2KB–8KB (URL limits) | Large (post_max_size) |
| File Upload | No | Yes (multipart) |
| Best Use | Search, filters, pagination | Create, login, mutate |

### 5. $_SERVER — Request Metadata

| Key | Example Value |
|---|---|
| REQUEST_METHOD | GET, POST, PUT, DELETE |
| REQUEST_URI | /products?cat=books |
| HTTP_HOST | localhost:8000 |
| REMOTE_ADDR | Client IP (127.0.0.1) |
| HTTP_USER_AGENT | Browser/client info |

### 6. HTTP Headers & Redirects

- `header()` sends raw HTTP response headers.
- Follow Post-Redirect-Get (**PRG**) pattern after saving forms!

**Redirect & Content-Type:**

```php
header('Content-Type: application/json; charset=utf-8');
// Redirect safely:
header('Location: /dashboard.php', true, 302);
exit;
```

### 7. HTTP Status Codes in PHP

**http_response_code():**

```php
http_response_code(404);
echo json_encode(['error' => 'Not found']);
```

| Code | Meaning | Use When |
|---|---|---|
| 200 / 201 | OK / Created | Success / POST created |
| 302 / 301 | Temp / Perm Redirect | After login or moved URL |
| 400 / 422 | Bad / Unprocessable | Validation failed |
| 401 / 403 | Unauth / Forbidden | Not logged / no role |

### 8. Parsing URLs cleanly: parse_url()

```php
$u = parse_url("/users/5?tab=bio");
echo $u["path"] . " | " . $u["query"];
```

**Output:**

```text
/users/5 | tab=bio
```

### 9. Reading Custom Headers & Body

- JSON APIs send payloads in raw body (NOT `$_POST`!).

**Read Raw JSON & Auth Header:**

```php
$raw = file_get_contents('php://input');
$data = json_decode($raw, true) ?? [];
$auth = $_SERVER['HTTP_AUTHORIZATION'] ?? '';
```

### 10. Why Avoid $_REQUEST?

> [!NOTE]
> `$_REQUEST` merges GET, POST & COOKIE together — making it ambiguous where input came from. Read explicit `$_GET` or `$_POST` instead!

### 11. Common HTTP Mistakes

- ❌ Printing HTML whitespace before `header()` → `Headers already sent`!
- ❌ Forgetting `exit;` right after `header('Location: ...')` (script keeps executing!).
- ❌ Trusting `$_SERVER['HTTP_X_FORWARDED_FOR']` blindly for auth.

### 12. Key Points

- ✅ Use `$_GET` for read/filter URLs; `$_POST` for form mutations.
- ✅ Always guard missing keys with `??` before reading.
- ✅ Send headers & status codes before any body output.
- ✅ Read JSON bodies via `file_get_contents('php://input')`.

---

## Page 27 — Forms & Validation

*Form Processing, Server-Side Checks, filter_var() & XSS Escaping*

> [!TIP]
> Client HTML5 attributes are UX only — ALWAYS validate and sanitize every input on the PHP server!

### 1. Form Processing Lifecycle

```mermaid
flowchart LR
    N0["Render Form — GET"] --> N1["Submit POST — Validate"]
    N1 --> N2["Valid? — Save DB"]
    N2 --> N3["Redirect — PRG / Errors"]
```

- Submit forms back to a handler checking `REQUEST_METHOD === 'POST'`.

### 2. Secure HTML Form Markup

**register.php Form:**

```php
<form method="POST" action="">
  <input name="email" value="<?= htmlspecialchars($email ?? '') ?>">
  <button type="submit">Save</button>
</form>
```

### 3. Validating vs Sanitizing

- ✅ **Validation:** Rejects invalid data (e.g., bad email, empty password, min length).
- ✅ **Sanitization:** Cleans input (e.g., `trim()`, strip spaces).
- ✅ **Output Escaping:** Neutralizes `< > " '` at render via `htmlspecialchars()`.

### 4. Collecting Errors in an Array

**Clean Validation Controller:**

```php
$errors = [];
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $name  = trim($_POST['name'] ?? '');
  $email = trim($_POST['email'] ?? '');
  $age   = filter_var($_POST['age'] ?? '', FILTER_VALIDATE_INT);

  if ($name === '' || mb_strlen($name) < 2) $errors['name'] = 'Min 2 chars';
  if (!filter_var($email, FILTER_VALIDATE_EMAIL)) $errors['email'] = 'Invalid email';
  if ($age === false || $age < 13) $errors['age'] = 'Must be 13+';

  if (!$errors) { /* Save to DB & redirect! */ }
}
```

### 5. Sticky Inputs & Inline Errors

- Repopulate user values cleanly on error (except passwords!).

**View Helper:**

```php
<input name="name"
  value="<?= htmlspecialchars($name ?? '') ?>">
<small><?= $errors['name'] ?? '' ?></small>
```

### 6. Built-in filter_var() Validators

| Filter Flag | Validates | Example Return |
|---|---|---|
| FILTER_VALIDATE_EMAIL | RFC Email syntax | string or false |
| FILTER_VALIDATE_INT | Strict integer (even ranges!) | int or false |
| FILTER_VALIDATE_FLOAT | Decimal number | float or false |
| FILTER_VALIDATE_URL | Valid URL with scheme | string or false |
| FILTER_VALIDATE_IP | IPv4 or IPv6 address | string or false |
| FILTER_VALIDATE_BOOLEAN | true/1/yes/on strings | bool or null (with flag) |

### 7. Checkboxes & Multi-Selects

- Name array inputs `skills[]`; unchecked boxes aren't sent in `$_POST`!

**Handle Checkboxes:**

```php
$agree  = isset($_POST['agree']);
$skills = $_POST['skills'] ?? [];
if (!is_array($skills)) $skills = [];
```

### 8. Range Options in filter_var()

```php
$ok = filter_var("25", FILTER_VALIDATE_INT, [
  "options" => ["min_range" => 1, "max_range" => 100]
]);
var_dump($ok);
```

**Output:**

```text
int(25)
```

### 9. Common Form Pitfalls

- ❌ Relying only on HTML `required` (trivial to bypass via curl/DevTools).
- ❌ Echoing `$_POST['name']` directly without `htmlspecialchars()` → **XSS hack!**
- ❌ Note: `FILTER_SANITIZE_STRING` was deprecated in PHP 8.1 — escape output instead!

### 10. Key Points

- ✅ Never trust client-side validation alone.
- ✅ Validate structure & types with `filter_var()` + business rules.
- ✅ Keep error arrays keyed by field name for clean inline UI feedback.
- ✅ Use Post-Redirect-Get (`header('Location: ...')`) to prevent duplicate submits.

---

## Page 28 — Files & Uploads

*$_FILES Validation, Uploading Files, fopen Streams & File Helpers*

> [!TIP]
> Never trust $_FILES['file']['name'] or ['type'] — check MIME with finfo and rename files securely!

### 1. Quick File Read / Write Helpers

- `file_get_contents()` reads an entire file to string in 1 call.
- `file_put_contents()` writes/appends cleanly.

**Simple Log & Read:**

```php
file_put_contents('app.log', "Started\n", FILE_APPEND | LOCK_EX);
$txt = file_get_contents('app.log');
```

### 2. Stream Handling: fopen / fwrite

- Use streams for huge files (avoids blowing RAM limit).

**Line-by-Line Read:**

```php
$fp = fopen('data.csv', 'r');
while (($row = fgetcsv($fp)) !== false) {
  // process $row array
}
fclose($fp);
```

### 3. File Open Modes (fopen)

| Mode | Action | Creates? |
|---|---|---|
| 'r' / 'r+' | Read / Read+Write | No (false if missing) |
| 'w' / 'w+' | Write (truncates to 0!) | Yes |
| 'a' / 'a+' | Append to end safely | Yes |
| 'rb' / 'wb' | Binary safe (images/PDF) | Same as above |

### 4. HTML Upload Form & $_FILES

- Requires `method="POST"` and `enctype="multipart/form-data"`!

**Form + Superglobal Keys:**

```php
<form method="POST" enctype="multipart/form-data">
  <input type="file" name="avatar">
</form>
// $_FILES['avatar'] keys:
// name, type, tmp_name, error, size
```

### 5. Secure File Upload Handler

**Validate Error, Size, Real MIME & Randomize Name:**

```php
$f = $_FILES['avatar'] ?? null;
if (!$f || $f['error'] !== UPLOAD_ERR_OK) exit('Upload error');
if ($f['size'] > 2_000_000) exit('Max 2MB allowed');

$finfo = new finfo(FILEINFO_MIME_TYPE);
$mime  = $finfo->file($f['tmp_name']);
$extMap = ['image/jpeg' => 'jpg', 'image/png' => 'png'];
if (!isset($extMap[$mime])) exit('Invalid image type');

$safeName = bin2hex(random_bytes(16)) . '.' . $extMap[$mime];
move_uploaded_file($f['tmp_name'], __DIR__ . '/uploads/' . $safeName);
```

### 6. Directory & Path Utilities

| Function | Role |
|---|---|
| file_exists($p) / is_file($p) | Check existence / file |
| mkdir($dir, 0755, true) | Create nested folder |
| unlink($file) | Delete a file permanently |
| glob('img/*.png') | Find files matching pattern |
| basename($p) / pathinfo($p) | Safe filename & extension |

### 7. Working with JSON & CSV Files

**Save & Load JSON Config:**

```php
$cfg = ['theme' => 'dark', 'v' => 2];
$json = json_encode($cfg, JSON_PRETTY_PRINT);
file_put_contents('cfg.json', $json);
$data = file_get_contents('cfg.json');
$read = json_decode($data, true);
```

### 8. Upload Size Config Limits

- Check BOTH `upload_max_filesize` and `post_max_size` in `php.ini`.
- `UPLOAD_ERR_OK === 0`; `UPLOAD_ERR_INI_SIZE === 1`.

> [!NOTE]
> Store uploaded files **outside** webroot or disable PHP execution inside `/uploads`!

### 9. Dangerous Upload Vulnerabilities

- ❌ **RCE Risk:** Allowing `.php` uploads inside public folders lets attackers execute arbitrary server code!
- ❌ **Client Spoofing:** `$_FILES['f']['type']` comes from the browser and is trivially faked — always inspect bytes via `finfo`!
- ❌ **Path Traversal:** Joining user `$_GET['file']` directly without `basename()` lets attackers read `../../etc/passwd` or `.env`.

### 10. Key Points

- ✅ Add `enctype="multipart/form-data"` to upload forms.
- ✅ Inspect actual MIME bytes using `finfo(FILEINFO_MIME_TYPE)`.
- ✅ Generate UUID/hex filenames (`random_bytes`) before saving.
- ✅ Use `file_put_contents` for small files, `fopen` loops for huge ones.

---

## Page 29 — Cookies & Sessions

*Stateless HTTP State Management, Auth Security & Lifecycle*

> [!TIP]
> Always call session_regenerate_id(true) immediately upon login to stop Session Fixation attacks!

### 1. Why State Management?

- HTTP is stateless — each request starts fresh with no memory.
- Cookies (client) & Sessions (server) preserve logins, carts & preferences.

```mermaid
flowchart LR
    N0["Browser — PHPSESSID Cookie"] --> N1["Server Lookup — Session Storage"]
    N1 --> N2["Populate — $_SESSION[]"]
```

### 2. Setting & Reading Cookies

- Small key-value pairs (`<= 4KB`) stored in user's browser.
- Must call `setcookie()` BEFORE HTML output!

**Secure Cookie (PHP 7.3+ Array Options):**

```php
setcookie('theme', 'dark', [
  'expires'  => time() + 86400 * 30,
  'path'     => '/',
  'secure'   => true,   // HTTPS only
  'httponly' => true,   // Blocks JS XSS
  'samesite' => 'Lax',  // CSRF guard
]);
$theme = $_COOKIE['theme'] ?? 'light';
```

### 3. Deleting a Cookie

- Expire it in the past (`time() - 3600`) with matching `path`!

**Remove Cookie:**

```php
setcookie('theme', '', time() - 3600, '/');
unset($_COOKIE['theme']);
```

### 4. PHP Sessions: Start, Write, Read

- Data stays securely on the **server**; only a random `PHPSESSID` cookie reaches the browser.

**Session Usage:**

```php
session_start(); // Before any output!
$_SESSION['user_id'] = 42;
$_SESSION['role']    = 'admin';
// Next page:
session_start();
echo $_SESSION['user_id'] ?? 'Guest';
```

### 5. Secure Login & Logout Pattern

**Login:**

```php
session_start();
session_regenerate_id(true); // Critical!
$_SESSION['uid'] = $user['id'];
```

**Full Logout:**

```php
session_start();
$_SESSION = [];
setcookie(session_name(), '', time()-3600, '/');
session_destroy();
```

### 6. Cookies vs Sessions

| Aspect | Cookies | Sessions |
|---|---|---|
| Stored Where | User Browser | Server (Disk/Redis) |
| Size Limit | ~4 KB | Server memory/disk |
| Tamperable? | Yes (client edits) | No (hidden on server) |
| Expires | Custom timestamp | On close / gc_maxlifetime |
| Best For | UI prefs, Remember token | Auth ID, Cart, Flash msgs |

### 7. Flash Messages Pattern

- Show a one-time success alert after a PRG redirect, then unset it.

**Set & Consume Flash:**

```php
// Save page:
$_SESSION['flash'] = 'Profile updated!';
// Next view page:
if (isset($_SESSION['flash'])) {
  echo htmlspecialchars($_SESSION['flash']);
  unset($_SESSION['flash']);
}
```

### 8. Hardening Session Cookies

**php.ini / session_start options:**

```ini
session.cookie_httponly = 1
session.cookie_secure = 1
session.cookie_samesite = Lax
session.use_strict_mode = 1
```

### 9. Remember-Me Token Warning

> [!NOTE]
> **Never** store `user_id=42` in a raw cookie! Anyone could edit `42` to `1`! Store a hashed random selector/validator token matched in DB.

### 10. Common Mistakes

- ❌ HTML or whitespace echoed before `session_start()` → `headers already sent`!
- ❌ Calling `session_unset()` alone without deleting the cookie on logout.
- ❌ Storing sensitive PII or unhashed passwords in cookies or unencrypted URL params.

### 11. Key Points

- ✅ Call `session_start()` at the very top of authenticated scripts.
- ✅ Always set `httponly`, `secure`, and `samesite` cookie flags.
- ✅ Call `session_regenerate_id(true)` after login/privilege change.
- ✅ Never trust client-editable cookies for user identity or roles.

---

## Page 30 — Include & Routing

*Modular Partials, require_once, Environment Config & Front Controller*

> [!TIP]
> Use require_once __DIR__ . '/...' for PHP classes/config and include for optional UI partials!

### 1. Why Split PHP Files?

- Keep shared headers, footers, DB configs & functions modular and reusable.

```mermaid
flowchart TD
    P["index.php (Public)"] --> C0["header.php"]
    P --> C1["home.view.php"]
    P --> C2["footer.php"]
```

### 2. include vs require Matrix

| Statement | If File Missing? | Prevents Duplicate Load? | Best For |
|---|---|---|---|
| include | E_WARNING (keeps running) | No | Optional view partials |
| include_once | E_WARNING (keeps running) | Yes (loads max 1x) | Non-fatal optional scripts |
| require | Fatal Error (halts app!) | No | Must-have template per loop |
| require_once | Fatal Error (halts app!) | Yes (loads max 1x) | Classes, helpers, DB config |

### 3. Reusable Layout Partials

**about.php:**

```php
<?php
$title = 'About Us';
require __DIR__ . '/partials/header.php';
?>
<h1><?= htmlspecialchars($title) ?></h1>
<?php require __DIR__ . '/partials/footer.php'; ?>
```

### 4. Returning Config Arrays

- Included files can `return` an array directly into a variable!

**config.php & app.php:**

```php
// config.php:
<?php return ['db' => 'shop', 'debug' => true];

// app.php:
$cfg = require __DIR__ . '/config.php';
echo $cfg['db']; // shop
```

### 5. Front Controller Pattern

- Route all requests through ONE `public/index.php` entry point!
- Keeps `src/`, `config/`, `.env` safely **outside** public folder.

```mermaid
flowchart LR
    N0["/users — /orders"] --> N1["public/ index.php"]
    N1 --> N2["Router — match()"]
    N2 --> N3["Controller — & View"]
```

### 6. Minimal PHP Router Example

**public/index.php Clean Router:**

```php
<?php
$uri = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
$routes = [
  '/'        => __DIR__ . '/../views/home.php',
  '/about'   => __DIR__ . '/../views/about.php',
  '/contact' => __DIR__ . '/../views/contact.php',
];
if (array_key_exists($uri, $routes)) {
  require $routes[$uri];
} else {
  http_response_code(404);
  echo '404 Page Not Found';
}
```

### 7. Running Built-in Router in Dev

**Terminal — Terminal:**

```bash
$ php -S localhost:8000 -t public public/index.php
```

- Static assets (`.css`/`.js`/`.png`) in `public/` serve directly; all URL paths hit `index.php`!

### 8. Dynamic View Helper Function

**Safe Data Scoping:**

```php
function view(string $name, array $data = []): void {
  extract($data, EXTR_SKIP);
  require __DIR__ . "/views/$name.php";
}
```

### 9. Path & Security Gotchas

- ❌ Relative `require '../db.php'` breaks depending on which entry script called it — use `__DIR__`!
- ❌ NEVER pass unsanitized user input directly into `include($_GET['page'])` (**LFI / RCE** flaw!).

### 10. Key Points

- ✅ Always prefer `require_once __DIR__ . '/...'` for code dependencies.
- ✅ Whitelist routes in an array map instead of dynamic filename includes.
- ✅ Keep `.env`, DB credentials & source code outside `public/`.
- ✅ Returning arrays from `config.php` keeps globals clean.

---

## Page 31 — OOP Fundamentals

*Classes, Objects, $this, Constructors, Promotion & readonly*

> [!TIP]
> PHP 8 Constructor Property Promotion cuts boilerplate in half for clean domain models!

### 1. What is OOP?

- **Object-Oriented Programming** models software around reusable **Classes** (blueprints) and **Objects** (instances).
- Core 4 pillars: **Encapsulation, Inheritance, Polymorphism, Abstraction**.

```mermaid
flowchart TD
    P["Class: User (Blueprint)"] --> C0["$u1 = new User()"]
    P --> C1["$u2 = new User()"]
```

### 2. Defining a Class & Creating Object

```php
class Car {
  public string $brand;
  public function drive(): string {
    return "Driving {$this->brand}";
  }
}
$c = new Car();
$c->brand = "Honda";
echo $c->drive();
```

**Output:**

```text
Driving Honda
```

### 3. The $this Pseudo-Variable

- `$this` refers to the current calling object instance inside methods.
- Properties require `$this->prop` (NO `$` on the property name!).

> [!NOTE]
> Notice: `$this->brand` ✓ vs `$this->$brand` ✗ (unless dynamic property name)!

### 4. Classic Constructor (__construct)

- Runs automatically whenever `new ClassName(...)` initializes an object.

```php
class Product {
  public string $name;
  public function __construct(string $name) {
    $this->name = $name;
  }
}
$p = new Product("Laptop");
echo $p->name;
```

**Output:**

```text
Laptop
```

### 5. Constructor Property Promotion [8.0+]

- Declare + type + assign properties directly in `__construct()` parameters!

```php
class User {
  public function __construct(
    public string $name,
    public int $age = 18,
  ) {}
}
$u = new User("Kiran", 24);
echo "{$u->name} ({$u->age})";
```

**Output:**

```text
Kiran (24)
```

### 6. Readonly Properties & Classes [8.1+/8.2+]

- `readonly` prevents modification after initialization (immutable DTOs!).

```php
readonly class Order {
  public function __construct(public int $id) {}
}
$o = new Order(101);
// $o->id = 99; -> Error: readonly!
echo $o->id;
```

**Output:**

```text
101
```

### 7. Method Chaining (Fluent API)

- Return `$this` from mutator methods (`: self`) to chain calls cleanly!

```php
class Query {
  private string $s = '';
  public function select(string $c): self { $this->s .= "SELECT $c "; return $this; }
  public function from(string $t): string { return $this->s . "FROM $t"; }
}
echo (new Query())->select('id')->from('users');
```

**Output:**

```text
SELECT id FROM users
```

### 8. Object Cloning & Identity

- `$b = $a;` shares the SAME object; `clone $a` creates a shallow copy.
- `===` checks same instance; `==` checks same properties & class.

```php
class Tag { public function __construct(public string $t) {} }
$a = new Tag("A"); $b = $a; $c = clone $a;
var_dump($a === $b, $a === $c, $a == $c);
```

**Output:**

```text
bool(true)
bool(false)
bool(true)
```

### 9. Destructor (__destruct)

- Runs automatically when no references remain or script shuts down (closing handles).

**Cleanup Hook:**

```php
class TempFile {
  public function __destruct() {
    // Close resources / temp files
  }
}
```

### 10. Checking Object Types

```php
class Dev {}
$u = new Dev();
var_dump($u instanceof Dev);
echo $u::class; // Class string (PHP 8+)
```

**Output:**

```text
bool(true)
Dev
```

### 11. Common OOP Mistakes

- ❌ Writing `$this->$prop` with extra `$` by mistake.
- ❌ Accessing uninitialized typed property before assigning it (throws Error!).
- ❌ Dynamic undeclared properties (`$u->foo = 1`) — deprecated since PHP 8.2!

### 12. Key Points

- ✅ Always explicitly declare and type class properties.
- ✅ Use Constructor Property Promotion to eliminate repetitive assignments.
- ✅ Use `readonly` for Value Objects & DTOs.
- ✅ Remember `$b = $a` shares object handle — use `clone` to copy.

---

## Page 32 — Encapsulation & Enums

*Visibility Modifiers, Getters/Setters, Static Members, self vs static & Enums*

> [!TIP]
> Always prefer PHP 8.1+ Backed Enums over magic strings/constants for states, roles, and statuses!

### 1. Visibility Access Modifiers

| Modifier | Inside Same Class | Child Class (extends) | Outside Code |
|---|---|---|---|
| public | Yes | Yes | Yes |
| protected | Yes | Yes | No (Error) |
| private | Yes | No (Error) | No (Error) |

- **Encapsulation** hides internal data as `private` and validates changes via `public` methods.

### 2. Encapsulated Wallet Example

```php
class Wallet {
  private float $bal = 0;
  public function deposit(float $a): void {
    if ($a > 0) $this->bal += $a;
  }
  public function balance(): float { return $this->bal; }
}
$w = new Wallet(); $w->deposit(50);
echo $w->balance();
```

**Output:**

```text
50
```

### 3. Static Properties & Methods

- Belong to the class itself, shared across all instances — call with `::` (no `new`!).

```php
class Counter {
  public static int $count = 0;
  public static function inc(): void {
    self::$count++;
  }
}
Counter::inc(); Counter::inc();
echo Counter::$count;
```

**Output:**

```text
2
```

### 4. Class Constants (const)

- Immutable per-class constants (typed constants supported in PHP 8.3+!).

```php
class Http {
  public const int OK = 200;
  public const int NOT_FOUND = 404;
}
echo Http::OK;
```

**Output:**

```text
200
```

### 5. self:: vs static:: vs parent::

- `self::` binds to **defining** class; `static::` uses **Late Static Binding** (actual runtime subclass!).

```php
class A { public static string $t = 'A';
  public static function who(): string { return static::$t; }
}
class B extends A { public static string $t = 'B'; }
echo B::who(); // 'B' (self would return 'A'!)
```

**Output:**

```text
B
```

### 6. Pure & Backed Enums [PHP 8.1+]

- First-class fixed set of cases! **Backed enums** attach a scalar `int` or `string` value, support `.value`, `::from()`, `::tryFrom()`, and methods!

```php
enum Status: string {
  case Pending = 'pending';
  case Paid    = 'paid';
  public function label(): string {
    return match($this) {
      self::Pending => 'Awaiting Payment', self::Paid => 'Completed'
    };
  }
}
$s = Status::tryFrom('paid');
echo $s->value . ' -> ' . $s->label();
```

**Output:**

```text
paid -> Completed
```

### 7. Asymmetric Visibility [PHP 8.4+]

- Read publicly, modify only internally: `public private(set)`!

**PHP 8.4+ Property:**

```php
class Book {
  public function __construct(
    public private(set) string $isbn
  ) {}
}
```

### 8. Enum Built-in Helpers

| Member | Returns |
|---|---|
| Status::cases() | Array of all enum cases |
| $case->name | Case identifier string ('Paid') |
| $case->value | Backed scalar value ('paid') |
| Status::from('x') | Case or ValueError exception |
| Status::tryFrom('x') | Case or null safely |

### 9. Common Mistakes

- ❌ Using `$this` inside a `static` method → Fatal Error!
- ❌ Confusing `$this->prop` (instance) with `self::$prop` (`$` REQUIRED after `::`).
- ❌ Trying to store mutable per-instance state inside an Enum case (enums cannot have properties).

### 10. Key Points

- ✅ Keep class state `private`/`protected`; expose clean public methods.
- ✅ Remember `$` stays after `self::$prop` in static properties.
- ✅ Use `static::` (not `self::`) when subclasses override static methods/consts.
- ✅ Use Backed Enums (`enum Role: string`) for finite choices.

---

## Page 33 — Inheritance & Traits

*extends, Abstract Classes, Interfaces, Traits & Method Overriding*

> [!TIP]
> Favor small Interfaces + Traits over deep inheritance hierarchies — PHP supports single inheritance only!

### 1. Single Inheritance (extends)

```mermaid
flowchart TD
    P["Animal (Parent)"] --> C0["Dog extends"]
    P --> C1["Cat extends"]
```

- Child inherits `public`/`protected` members from ONE parent class.
- Call `parent::__construct()` when overriding constructors.

### 2. Inheritance & Override Example

```php
class Animal {
  public function speak(): string { return "..."; }
}
class Dog extends Animal {
  public function speak(): string { return "Woof!"; }
}
echo (new Dog())->speak();
```

**Output:**

```text
Woof!
```

### 3. The final Keyword

- `final class X` prevents subclassing altogether.
- `final public function y()` forbids child overriding.

**Lock Class / Method:**

```php
final class Money { /* safe from inherit */ }
class Base { final public function id() {} }
```

### 4. Abstract Classes (abstract)

- Cannot be instantiated directly (`new Shape()` fails!).
- Can hold BOTH shared concrete code AND abstract methods children MUST implement.

```php
abstract class Shape {
  abstract public function area(): float;
  public function info(): string {
    return "Area=" . $this->area();
  }
}
class Sq extends Shape {
  public function __construct(private float $s) {}
  public function area(): float {
    return $this->s ** 2;
  }
}
echo (new Sq(4))->info();
```

**Output:**

```text
Area=16
```

### 5. Interfaces (implements)

- Pure behavior contracts (`public` methods only; no state properties).
- One class can `implements A, B` multiple interfaces!

```php
interface Payable { public function pay(float $n): string; }
class Stripe implements Payable {
  public function pay(float $n): string { return "Paid $n"; }
}
echo (new Stripe())->pay(50);
```

**Output:**

```text
Paid 50
```

### 6. Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| Properties | Yes | No (consts only) |
| Concrete Methods | Yes | Signatures only |
| Multi-Extend | 1 parent only | Multiple interfaces |
| Visibility | public/protected | public only |

### 7. Traits — Horizontal Code Reuse

- Share reusable methods cleanly across unrelated classes via `use TraitName;`.

```php
trait Timestamps {
  public function now(): string { return "2026-10-12"; }
}
class Post { use Timestamps; }
echo (new Post())->now();
```

**Output:**

```text
2026-10-12
```

### 8. Resolving Trait Collisions

- When two traits define the same method, pick explicitly with `insteadof` or rename with `as`.

**Conflict Resolution:**

```php
class Report {
  use LoggerA, LoggerB {
    LoggerA::log insteadof LoggerB;
    LoggerB::log as logB;
  }
}
```

### 9. Method Override Attribute [PHP 8.3+]

- `#[\Override]` verifies at compile time that a parent/interface method genuinely exists!

**Catch Renamed Typos:**

```php
class Card implements Payable {
  #[\Override]
  public function pay(float $n): string { return 'OK'; }
}
```

### 10. Dependency Inversion with Interfaces

**Type-hint Interfaces, Not Concrete Classes:**

```php
function checkout(Payable $gateway, float $total): string {
  return $gateway->pay($total); // Works with Stripe, PayPal, Razorpay or Mock!
}
```

### 11. Key Points

- ✅ Classes extend 1 parent but can implement many interfaces.
- ✅ Abstract classes share base state; interfaces define clean contracts.
- ✅ Traits inject horizontal reusable helpers without forcing inheritance.
- ✅ Mark classes `final` unless explicitly designed for extension.

---

## Page 34 — Magic Methods & NS

*Polymorphism, Dunder Methods, Namespaces, use Aliasing & Attributes*

> [!TIP]
> Always declare one namespace per file matching your folder path for seamless Composer autoloading!

### 1. Polymorphism in PHP

- Same method signature behaves differently depending on the concrete object passed.

```php
interface Notifier { public function send(): string; }
class Email implements Notifier { public function send(): string { return "Email"; } }
class Sms implements Notifier { public function send(): string { return "SMS"; } }
foreach ([new Email(), new Sms()] as $n) echo $n->send() . " ";
```

**Output:**

```text
Email SMS
```

### 2. Magic Methods Overview (__*)

| Magic Method | Triggered When... | Common Use |
|---|---|---|
| __construct() / __destruct() | new / object destroyed | Initialize / close resources |
| __toString(): string | (string) $obj or echo $obj | Human-readable representation |
| __invoke(...$args) | $obj(...) called like a function | Single-action Controllers / Tasks |
| __get($k) / __set($k, $v) | Read/write inaccessible property | Lazy proxies & virtual attributes |
| __call($name, $args) | Call undefined/private method | Fluent wrappers & facades |
| __clone() | After clone $obj finishes | Deep-copy nested inner objects |

### 3. __toString() & __invoke() Examples

```php
class Greeter {
  public function __construct(private string $tag) {}
  public function __toString(): string { return "[$this->tag]"; }
  public function __invoke(string $n): string { return "$this->tag $n"; }
}
$g = new Greeter("Hi");
echo $g . " -> " . $g("Eva");
```

**Output:**

```text
[Hi] -> Hi Eva
```

### 4. Namespaces (Prevent Name Collisions)

- Virtual folders grouping classes cleanly (`App\Models\User`).
- Must be the very first statement (or right after `declare`).

**src/Models/User.php:**

```php
<?php
namespace App\Models;

class User { /* FQCN: \App\Models\User */ }
```

### 5. Importing with use & Aliasing (as)

- Import external namespaces; resolve collisions with `as`.
- Prefix global classes (`\DateTime`, `\PDO`) inside namespaced files!

**Controller Usage:**

```php
<?php
namespace App\Controllers;
use App\Models\User;
use App\Services\Mailer as Mail;
use DateTimeImmutable;
```

### 6. Grouped Imports & Dynamic ::class

```php
// Group syntax from same namespace:
// use App\Models\{User, Order, Product};
class Item {}
echo Item::class;
```

**Output:**

```text
Item
```

### 7. PHP 8 Attributes (#[...])

- Structured, type-safe metadata on classes, methods & parameters (replaces old `@annotations`).
- Read at runtime using Reflection API!

**Framework Route Attribute:**

```php
#[\Attribute]
class Route { public function __construct(public string $path) {} }
class HomeCtrl {
  #[Route('/home')]
  public function index() {}
}
```

### 8. Anonymous Classes

- One-off inline objects implementing an interface (great for unit test doubles!).

```php
$log = new class {
  public function info(string $m): string { return "LOG:$m"; }
};
echo $log->info("Boot");
```

**Output:**

```text
LOG:Boot
```

### 9. Relative vs Fully Qualified Paths

| Syntax | Resolves As |
|---|---|
| new User() | CurrentNamespace\User |
| new \PDO(...) | Global root namespace PDO |
| namespace\Foo | Sub-item relative to current NS |

### 10. Common Mistakes

- ❌ Calling `new PDO()` inside `namespace App;` without `use PDO;` or leading `\PDO` → *Class App\PDO not found!*
- ❌ Writing code/echo BEFORE `namespace ...;` declaration → Fatal Error!
- ❌ Overusing `__get`/`__set` hides bugs from IDEs & PHPStan.

### 11. Key Points

- ✅ Polymorphism lets you add new implementations without touching callers.
- ✅ Namespaces prevent collisions across libraries (`Vendor\Package\Class`).
- ✅ Remember to import global classes (`use PDO;`, `use Exception;`).
- ✅ PHP 8 Attributes `#[...]` power modern Laravel/Symfony/Doctrine routing & validation.

---

## Page 35 — Errors & Exceptions

*Throwable Hierarchy, try/catch/finally, Custom Exceptions & Logging*

> [!TIP]
> Never catch broad Exception silently — log details to error_log() and show clean safe messages!

### 1. PHP Throwable Hierarchy

```mermaid
flowchart TD
    P["Throwable (Interface)"] --> C0["Error (Engine)"]
    P --> C1["Exception (App)"]
```

- PHP 7+ unifies engine Errors (`TypeError`, `ParseError`) & app Exceptions under `Throwable`!

### 2. try / catch / finally Block

- `finally` ALWAYS executes whether an exception occurred or not (even after `return`!).

```php
try {
  throw new RuntimeException("Disk full");
} catch (RuntimeException $e) {
  echo "Err: " . $e->getMessage();
} finally {
  echo " | Cleanup";
}
```

**Output:**

```text
Err: Disk full | Cleanup
```

### 3. Multiple & Pipe Catch (A | B)

- Catch specific classes FIRST, then general parents; combine identical handlers with `|`.

**Multi-Catch:**

```php
try {
  risky();
} catch (InvalidArgumentException | DomainException $e) {
  http_response_code(400);
} catch (Throwable $e) {
  http_response_code(500);
}
```

### 4. throw as an Expression [PHP 8.0+]

- Since PHP 8, `throw` works inline right after `??`, `?:`, and `fn()`!

**Clean Null Check:**

```php
$user = $repo->find($id)
  ?? throw new RuntimeException("User #$id missing");
```

### 5. Custom Exception Classes

- Extend `Exception` or `RuntimeException` for clear domain errors.

```php
class AuthException extends RuntimeException {}
try {
  throw new AuthException("Invalid token", 401);
} catch (AuthException $e) {
  echo $e->getCode() . ": " . $e->getMessage();
}
```

**Output:**

```text
401: Invalid token
```

### 6. Useful Exception Methods

| Method | Returns |
|---|---|
| $e->getMessage() | Error message string |
| $e->getCode() | Numeric/status code |
| $e->getFile() / getLine() | Where exception fired |
| $e->getTraceAsString() | Full stack trace string |

### 7. Common Built-in Exceptions & Errors

| Class | When Triggered |
|---|---|
| InvalidArgumentException | Caller passed invalid argument value |
| RuntimeException | Errors only detectable at runtime (DB, network) |
| TypeError (Error) | Wrong scalar/object type in strict mode |
| DivisionByZeroError (Error) | Dividing or modulo by 0 in PHP 8+ |
| JsonException | json_encode/decode fails with JSON_THROW_ON_ERROR |
| PDOException | Database connection or SQL query failure |

### 8. Logging Errors Safely

- Log internals privately; send safe message to users.

**Safe Production Log:**

```php
catch (Throwable $e) {
  error_log($e->getMessage() . ' in ' . $e->getFile());
  echo 'Something went wrong.';
}
```

### 9. Global Exception & Error Handlers

**Bootstrap Catch-All:**

```php
set_exception_handler(function (Throwable $e) {
  error_log((string) $e);
  http_response_code(500);
});
```

### 10. Common Error Mistakes

- ❌ Empty `catch (Throwable $e) {}` swallows failures silently!
- ❌ Putting `catch (Throwable)` BEFORE `catch (PDOException)` makes the specific arm unreachable!
- ❌ Printing `$e->getTraceAsString()` directly to end users leaks DB credentials & file layout!

### 11. Key Points

- ✅ Always catch the most specific exception class first.
- ✅ Use `Throwable` (not only `Exception`) as global fallback.
- ✅ Leverage `?? throw new ...()` in PHP 8 for concise guards.
- ✅ Hide stack traces in production (`display_errors = Off`).

---

## Page 36 — Composer & PSR-4

*Dependency Management, Semantic Versioning, Autoloading & Packagist*

> [!TIP]
> Commit composer.json AND composer.lock to Git — NEVER commit the vendor/ folder!

### 1. What is Composer?

- PHP's official **dependency manager** (like `npm` for Node or `pip` for Python).
- Pulls third-party packages from Packagist.org and generates a single autoloader!

```mermaid
flowchart LR
    N0["composer.json"] --> N1["Packagist — Download"]
    N1 --> N2["vendor/ Packages"]
    N2 --> N3["autoload.php"]
```

### 2. Essential Composer Commands

| Command | What It Does |
|---|---|
| composer init | Create a new composer.json interactively |
| composer require vendor/pkg | Install package & record in composer.json + .lock |
| composer require --dev phpunit/phpunit | Install dev/test-only dependency |
| composer install | Install exact locked versions from composer.lock |
| composer update | Upgrade dependencies & regenerate composer.lock |
| composer dump-autoload -o | Rebuild optimized PSR-4 class map |

### 3. Inside composer.json

**Project Manifest:**

```json
{
  "name": "app/web-store",
  "require": {
    "php": ">=8.2",
    "vlucas/phpdotenv": "^5.6"
  },
  "autoload": {
    "psr-4": { "App\\": "src/" }
  }
}
```

### 4. PSR-4 Namespace → Folder Mapping

- With `"App\\": "src/"`, class names map 1-to-1 to disk paths!

| Class Name | File Path |
|---|---|
| App\Models\User | src/Models/User.php |
| App\Services\PdfMaker | src/Services/PdfMaker.php |
| App\Http\Router | src/Http/Router.php |

> [!NOTE]
> Filename & class casing MUST match exact spelling (critical on Linux servers!).

### 5. Using vendor/autoload.php

- Include just **one file** at app entry — ZERO manual `require` statements for classes!

**public/index.php:**

```php
<?php
require __DIR__ . '/../vendor/autoload.php';

use App\Models\User;
$user = new User(); // Auto-loaded!
```

### 6. Semantic Versioning (SemVer)

- Format: **MAJOR.MINOR.PATCH** (e.g., `2.4.1`).

| Constraint | Allows Versions |
|---|---|
| ^2.4 | >=2.4.0 and <3.0.0 (Default!) |
| ~2.4.1 | >=2.4.1 and <2.5.0 |
| 2.4.* | >=2.4.0 and <2.5.0 |
| ^8.2 | PHP 8.2, 8.3, 8.4, 8.5 |

### 7. composer.lock vs composer.json

- ✅ `composer.json`: Declares desired version ranges.
- ✅ `composer.lock`: Pins **exact** tested commit/version.
- ✅ Production servers run `composer install --no-dev --optimize-autoloader`.

### 8. Top Packagist Ecosystem Packages

| Package | Purpose |
|---|---|
| guzzlehttp/guzzle | HTTP & API client |
| monolog/monolog | Structured app logging |
| vlucas/phpdotenv | Load .env secrets cleanly |
| symfony/mailer | Sending transactional email |
| phpunit/phpunit | Automated unit/feature tests |

### 9. Custom Helper Files Autoloading

**Auto-load Global Helpers:**

```json
"autoload": {
  "psr-4": { "App\\": "src/" },
  "files": [ "src/helpers.php" ]
}
```

### 10. Common Composer Mistakes

- ❌ Adding a class in PSR-4 and forgetting `composer dump-autoload` after editing `composer.json`.
- ❌ Checking the massive `vendor/` directory into Git (add `vendor/` to `.gitignore`!).
- ❌ Running `composer update` directly in production instead of `composer install`.

### 11. Key Points

- ✅ One `require 'vendor/autoload.php'` loads all app + vendor classes.
- ✅ Match PSR-4 namespace spelling & directory case exactly.
- ✅ Commit `composer.json` + `composer.lock`; gitignore `vendor/`.
- ✅ Deploy with `--no-dev --optimize-autoloader` flags.

---

## Page 37 — PDO & MySQL CRUD

*Connecting Safely, Prepared Statements, Fetch Modes & Transactions*

> [!TIP]
> ALWAYS use PDO Prepared Statements (? or :name) — NEVER concatenate variables into SQL strings!

### 1. What is PDO?

- **PHP Data Objects** — unified, secure OOP database abstraction layer.
- Supports 12+ databases (MySQL, MariaDB, PostgreSQL, SQLite) cleanly.

```mermaid
flowchart LR
    N0["PHP App"] --> N1["PDO — Prepare(?)"]
    N1 --> N2["Execute — [$params]"]
    N2 --> N3["MySQL — Rows"]
```

### 2. Connecting to MySQL with PDO

**Production-Grade DSN Connection:**

```php
$dsn = 'mysql:host=127.0.0.1;port=3306;dbname=shop;charset=utf8mb4';
$pdo = new PDO($dsn, $user, $pass, [
  PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
  PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
  PDO::ATTR_EMULATE_PREPARES   => false, // Real native DB prepares!
]);
```

### 3. SELECT (Single & All Rows)

**Prepared Query:**

```php
$stmt = $pdo->prepare('SELECT id, name FROM users WHERE id = :id');
$stmt->execute(['id' => $id]);
$user = $stmt->fetch(); // Single row or false

// Multiple rows:
$all = $pdo->query('SELECT * FROM users')->fetchAll();
```

### 4. INSERT & Last Insert ID

**Positional ? Placeholders:**

```php
$sql = 'INSERT INTO users (name, email) VALUES (?, ?)';
$stmt = $pdo->prepare($sql);
$stmt->execute([$name, $email]);
$newId = (int) $pdo->lastInsertId();
```

### 5. UPDATE & DELETE with rowCount()

**Check Affected Rows:**

```php
$stmt = $pdo->prepare('UPDATE users SET role = :r WHERE id = :id');
$stmt->execute(['r' => 'editor', 'id' => 5]);
$updated = $stmt->rowCount();

$del = $pdo->prepare('DELETE FROM users WHERE id = ?');
$del->execute([5]);
```

### 6. Common PDO Fetch Modes

| Mode | Returns |
|---|---|
| PDO::FETCH_ASSOC | Associative ['name' => 'Ali'] |
| PDO::FETCH_OBJ | Anonymous stdClass $row->name |
| PDO::FETCH_COLUMN | Single scalar / column list |
| PDO::FETCH_KEY_PAIR | Map [id => name] cleanly |

### 7. Database Transactions (ACID)

- Ensure multiple dependent queries succeed **all-or-nothing** (e.g., bank transfer, checkout order + stock deduction).

**Atomic Commit & Rollback:**

```php
try {
  $pdo->beginTransaction();
  $pdo->prepare('UPDATE accts SET bal = bal - ? WHERE id = ?')->execute([100, 1]);
  $pdo->prepare('UPDATE accts SET bal = bal + ? WHERE id = ?')->execute([100, 2]);
  $pdo->commit();
} catch (Throwable $e) {
  if ($pdo->inTransaction()) $pdo->rollBack();
  throw $e;
}
```

### 8. SQLite Zero-Config File DB with PDO

**Instant Local File or :memory: DB:**

```php
$pdo = new PDO('sqlite:' . __DIR__ . '/app.db');
// Or in-memory for tests:
$mem = new PDO('sqlite::memory:');
```

### 9. Dangerous SQL Mistakes

- ❌ Writing `"SELECT * FROM users WHERE id = $id"` → SQL Injection vulnerability!
- ❌ Omitting `charset=utf8mb4` in MySQL DSN (breaks emojis!).
- ❌ Note: Legacy `mysql_connect()` was REMOVED in PHP 7.0 — never use it!

### 10. Key Points

- ✅ Always enable `ERRMODE_EXCEPTION` & `ATTR_EMULATE_PREPARES => false`.
- ✅ Bind all user input using `?` or `:named` placeholders.
- ✅ Wrap multi-table writes inside `beginTransaction()` / `commit()` / `rollBack()`.
- ✅ Use `utf8mb4` charset to support all Unicode text & emojis.

---

## Page 38 — MySQLi & DB Patterns

*OOP MySQLi, Singleton Connection, Pagination & Query Hygiene*

> [!TIP]
> Reuse ONE shared DB connection per HTTP request and use LIMIT/OFFSET pagination for large tables!

### 1. PDO vs MySQLi Comparison

| Feature | PDO | MySQLi |
|---|---|---|
| Supported DBs | MySQL, PgSQL, SQLite, 12+ | MySQL / MariaDB only |
| Named Parameters | Yes (:email) | No (? only) |
| API Style | OOP only | OOP & Procedural |
| MySQL Specific Features | Most | Full native (multi-query, async) |
| Recommendation | Default for new PHP apps | Fine if strict MySQL-only |

### 2. Enable Strict Error Mode [PHP 8.1+]

- Since PHP 8.1, `mysqli` throws `mysqli_sql_exception` by default!

**OOP Connect:**

```php
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);
$db = new mysqli('127.0.0.1', 'root', '', 'shop');
$db->set_charset('utf8mb4');
```

### 3. MySQLi Prepared Statements

- `bind_param()` takes type string (`i`=int, `d`=double, `s`=string, `b`=blob).
- In PHP 8.1+, `execute([$a, $b])` binds directly — cleaner!

**Safe MySQLi Query:**

```php
$stmt = $db->prepare('SELECT name FROM users WHERE id = ?');
$stmt->execute([$id]);
$user = $stmt->get_result()->fetch_assoc();
```

### 4. Clean DB Connection Wrapper

- Never create `new PDO(...)` inside every function or loop! Share one instance cleanly.

**Single Shared Connection:**

```php
class DB {
  private static ?PDO $conn = null;
  public static function get(): PDO {
    return self::$conn ??= new PDO($_ENV['DB_DSN'], $_ENV['DB_USER'], $_ENV['DB_PASS'], [
      PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
      PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);
  }
}
```

### 5. Safe Pagination (LIMIT / OFFSET)

**Page Query Helper:**

```php
$page  = max(1, (int) ($_GET['page'] ?? 1));
$limit = 15;
$offset = ($page - 1) * $limit;
$stmt = $pdo->prepare('SELECT * FROM posts ORDER BY id DESC LIMIT ? OFFSET ?');
$stmt->bindValue(1, $limit, PDO::PARAM_INT);
$stmt->bindValue(2, $offset, PDO::PARAM_INT);
$stmt->execute();
```

### 6. Dynamic LIKE Search Safely

- Concatenate `%` in PHP, NOT inside SQL quotes!

**Safe Search:**

```php
$q = '%' . trim($_GET['q'] ?? '') . '%';
$st = $pdo->prepare('SELECT * FROM items WHERE title LIKE ?');
$st->execute([$q]);
```

### 7. Handling Duplicate Key (1062)

**Catch Unique Email Conflict:**

```php
try {
  $stmt->execute([$email]);
} catch (PDOException $e) {
  if ($e->errorInfo[1] === 1062) echo 'Email taken!';
  else throw $e;
}
```

### 8. Avoiding N+1 Query Slowdown

- Bad: Running a SQL `SELECT` inside a `foreach` loop of 100 items = 101 queries!
- Good: Use `JOIN` or collect IDs + single `WHERE id IN (...)` query!

### 9. Preventing Credential Leaks

- ✅ Keep DB passwords in `.env` outside public webroot (never hardcode in Git!).
- ✅ Catch `PDOException` so raw connection errors never print to screen.

### 10. DB Anti-Patterns

- ❌ `SELECT *` on wide tables when you only need 2 columns.
- ❌ Opening a brand-new connection on every helper call.
- ❌ Building `WHERE id IN ($csv)` directly from unvalidated strings.

### 11. Key Points

- ✅ Choose **PDO** for multi-DB portability & `:named` params.
- ✅ Bind `LIMIT` / `OFFSET` strictly as `PDO::PARAM_INT`.
- ✅ Use `JOIN`s instead of queries inside loops (`N+1`).
- ✅ Handle MySQL error `1062` cleanly for duplicate unique entries.

---

## Page 39 — JSON, cURL & APIs

*json_encode/decode, Building REST Endpoints & Consuming External APIs*

> [!TIP]
> Always pass JSON_THROW_ON_ERROR to json_encode() and json_decode() to catch malformed JSON instantly!

### 1. Encoding PHP Data to JSON

**Syntax:**

```php
json_encode($value, $flags = 0)
```

```php
$user = ['id' => 1, 'name' => 'Asha', 'pro' => true];
echo json_encode($user, JSON_THROW_ON_ERROR);
```

**Output:**

```text
{"id":1,"name":"Asha","pro":true}
```

### 2. Decoding JSON to PHP Array/Obj

- Pass `associative: true` to decode into clean PHP arrays instead of `stdClass`.

```php
$raw = '{"lang":"PHP","ver":8.5}';
$arr = json_decode($raw, true, flags: JSON_THROW_ON_ERROR);
echo $arr['lang'] . ' ' . $arr['ver'];
```

**Output:**

```text
PHP 8.5
```

### 3. Handy JSON Flags

| Flag | Effect |
|---|---|
| JSON_THROW_ON_ERROR | Throws JsonException on error |
| JSON_PRETTY_PRINT | Indented readable JSON |
| JSON_UNESCAPED_SLASHES | Keeps URLs clean (no \/) |
| JSON_UNESCAPED_UNICODE | Keeps UTF-8 readable |

### 4. Building a JSON API Endpoint

**api/users.php Clean Response:**

```php
<?php
declare(strict_types=1);
header('Content-Type: application/json; charset=utf-8');

$method = $_SERVER['REQUEST_METHOD'];
if ($method === 'POST') {
  $input = json_decode(file_get_contents('php://input'), true, flags: JSON_THROW_ON_ERROR);
  http_response_code(201);
  echo json_encode(['status' => 'created', 'data' => $input]);
  exit;
}
http_response_code(200);
echo json_encode(['users' => [['id' => 1, 'name' => 'Sam']]]);
```

### 5. CORS Headers for React / Frontend

- Browser apps on another port/origin need CORS headers & `OPTIONS` preflight!

**CORS Setup:**

```php
header('Access-Control-Allow-Origin: https://app.example.com');
header('Access-Control-Allow-Methods: GET, POST, PUT, DELETE');
header('Access-Control-Allow-Headers: Content-Type, Authorization');
if ($_SERVER['REQUEST_METHOD'] === 'OPTIONS') { http_response_code(204); exit; }
```

### 6. Consuming APIs with cURL (GET)

**Fetch External JSON:**

```php
$ch = curl_init('https://api.example.com/v1/posts');
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_TIMEOUT        => 10,
  CURLOPT_HTTPHEADER     => ['Accept: application/json'],
]);
$body = curl_exec($ch);
$code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
```

### 7. cURL POST JSON + Bearer Token

**Authenticated POST:**

```php
$payload = json_encode(['title' => 'Hello']);
$ch = curl_init('https://api.example.com/posts');
curl_setopt_array($ch, [
  CURLOPT_POST           => true,
  CURLOPT_POSTFIELDS     => $payload,
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER     => [
    'Content-Type: application/json',
    'Authorization: Bearer ' . $token,
  ],
]);
$res = json_decode(curl_exec($ch), true);
```

### 8. Modern Client: Guzzle / Symfony HttpClient

- In Composer projects, **Guzzle** (`guzzlehttp/guzzle`) gives clean retries, async pools & readable responses over raw cURL:

**Guzzle Snippet:**

```php
$res = $client->post('/items', ['json' => ['qty' => 2]]);
$data = json_decode($res->getBody(), true);
```

### 9. Empty Associative vs List Gotcha

```php
$sparse = [1 => 'a', 3 => 'b'];
echo json_encode($sparse) . " | ";
echo json_encode(array_values($sparse));
```

**Output:**

```text
{"1":"a","3":"b"} | ["a","b"]
```

### 10. Common API Mistakes

- ❌ Checking `$_POST` for `application/json` payloads (`$_POST` stays empty! Read `php://input`).
- ❌ Leaving `CURLOPT_SSL_VERIFYPEER => false` in production (breaks HTTPS security!).
- ❌ Not setting `CURLOPT_TIMEOUT` (stalled external API hangs your PHP-FPM workers!).

### 11. Key Points

- ✅ Send `Content-Type: application/json` + proper HTTP status codes.
- ✅ Always use `JSON_THROW_ON_ERROR` & catch `JsonException`.
- ✅ Set strict timeouts (`CURLOPT_TIMEOUT`) on every outbound call.
- ✅ Use `array_values()` before `json_encode()` if a list had gaps.

---

## Page 40 — Security Best Practices

*Defending Against SQLi, XSS, CSRF, Weak Passwords & Path Traversal*

> [!TIP]
> Never hash passwords with md5() or sha256() — ALWAYS use password_hash() & password_verify()!

### 1. 1. SQL Injection (SQLi) Defense

- ❌ `$pdo->query("SELECT * FROM users WHERE id = $_GET[id]");`

- ✅ Use **PDO Prepared Statements** (`prepare` + `execute`) with `ATTR_EMULATE_PREPARES => false`.

**Safe SQL:**

```php
$st = $pdo->prepare('SELECT * FROM users WHERE email = ?');
$st->execute([$email]);
```

### 2. 2. Cross-Site Scripting (XSS) Defense

- Untrusted input rendered raw executes attacker JavaScript in victims' browsers.

**Context Escaping:**

```php
// Create tiny helper e():
function e(?string $s): string {
  return htmlspecialchars((string)$s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}
// Output:
<p>Hello <?= e($username) ?></p>
```

### 3. 3. Password Hashing (bcrypt / Argon2)

- Salts & stretches passwords safely using modern algorithms automatically.

```php
$hash = password_hash('Secret#99', PASSWORD_DEFAULT);
$ok   = password_verify('Secret#99', $hash);
var_dump($ok);
```

**Output:**

```text
bool(true)
```

### 4. 4. CSRF Token Protection

- Stops malicious 3rd-party sites from tricking logged-in users into submitting forms.

**Generate, Embed & Constant-Time Verify:**

```php
// 1. Generate once per session:
$_SESSION['csrf'] ??= bin2hex(random_bytes(32));
// 2. Hidden input in HTML form:
<input type="hidden" name="csrf" value="<?= e($_SESSION['csrf']) ?>">
// 3. Verify on POST with hash_equals() (prevents timing attacks):
if (!hash_equals($_SESSION['csrf'], $_POST['csrf'] ?? '')) {
  http_response_code(403); exit('Invalid CSRF token');
}
```

### 5. 5. Cryptographic Tokens & Randomness

- NEVER use `rand()`, `mt_rand()`, or `uniqid()` for secrets/tokens!

**Secure Tokens & OTPs:**

```php
$token = bin2hex(random_bytes(32));
$otp   = (string) random_int(100000, 999999);
```

### 6. 6. Path Traversal & File Safety

- Stop `../../.env` reads by clamping filenames with `basename()` + `realpath()` prefix checks.

**Safe Download Check:**

```php
$base = realpath(__DIR__ . '/files');
$file = realpath($base . '/' . basename($_GET['f'] ?? ''));
if (!$file || !str_starts_with($file, $base)) exit('Forbidden');
```

### 7. 7. Security HTTP Response Headers

**Protect Clickjacking & Sniffing:**

```php
header('X-Frame-Options: DENY');
header('X-Content-Type-Options: nosniff');
header('Referrer-Policy: strict-origin-when-cross-origin');
```

### 8. 8. Secrets & Error Handling

- ✅ Store API keys & DB credentials in `.env` (never in `.git`).
- ✅ Disable `display_errors` in production `php.ini`.
- ✅ Whitelist allowed values via `in_array()` / `match()` before `ORDER BY` dynamic columns!

### 9. OWASP Quick Threat–Defense Map

| Vulnerability | Primary Root Cause | PHP Defense |
|---|---|---|
| SQL Injection | Concatenated SQL strings | PDO Prepared Statements |
| XSS | Raw echo of user input | htmlspecialchars(..., ENT_QUOTES) |
| CSRF | Unverified cross-site POSTs | random_bytes token + hash_equals() |
| Broken Auth | MD5/plaintext passwords or session ID reuse | password_hash + session_regenerate_id(true) |
| RCE via Uploads | Uploading .php inside public/ | finfo MIME check + non-exec folder |

### 10. Key Points

- ✅ Prepared statements solve SQLi cleanly.
- ✅ Escape ALL dynamic HTML output (`e()`).
- ✅ Use `password_hash` + `random_bytes` + `hash_equals`.
- ✅ Whitelist table/column names if dynamic sorting is needed.

---

## Page 41 — Regex, DateTime & Yield

*PCRE Pattern Matching, DateTimeImmutable Intervals & Memory-Efficient Generators*

> [!TIP]
> Prefer DateTimeImmutable over DateTime — calling ->modify() returns a copy without surprise mutations!

### 1. Regular Expressions (PCRE)

- Patterns wrapped in delimiters like `/pattern/flags` (`i` ignore-case, `u` UTF-8).

| Function | Role |
|---|---|
| preg_match($p,$s,$m) | Find first match (0 or 1) |
| preg_match_all() | Find ALL matches in string |
| preg_replace() | Search & replace by regex |
| preg_split() | Split string by regex |

### 2. preg_match & Replace Examples

```php
$txt = "Order #409 total $55";
preg_match('/#(\d+)/', $txt, $m);
$clean = preg_replace('/\s+/', '-', "hi   php");
echo "ID={$m[1]} | $clean";
```

**Output:**

```text
ID=409 | hi-php
```

### 3. Common Regex Tokens

| Token | Matches |
|---|---|
| \d / \w / \s | Digit / Word char / Whitespace |
| ^ / $ | Start / End of string |
| + / * / ? | 1+ / 0+ / Optional (0 or 1) |
| [a-z0-9]{3,8} | Char class repeated 3 to 8 times |

### 4. DateTimeImmutable Basics

- Safe immutable OO API for dates, formatting & timezones.

```php
$now = new DateTimeImmutable('2026-10-12 09:30');
$next = $now->modify('+5 days');
echo $now->format('d-M') . ' -> ' . $next->format('d-M');
```

**Output:**

```text
12-Oct -> 17-Oct
```

### 5. Date Difference & Intervals

- Use `->diff()` to compute exact days/hours between timestamps.

```php
$d1 = new DateTimeImmutable('2026-01-01');
$d2 = new DateTimeImmutable('2026-01-20');
echo $d1->diff($d2)->days . ' days';
```

**Output:**

```text
19 days
```

### 6. Timezones & Classic date()

```php
$tz  = new DateTimeZone('Asia/Kolkata');
$dt  = new DateTimeImmutable('2026-12-12 10:00', new DateTimeZone('UTC'));
echo $dt->setTimezone($tz)->format('H:i T');
```

**Output:**

```text
15:30 IST
```

### 7. Generators (yield) — Lazy Memory

- Produce items **one by one** on demand without storing millions of rows in RAM!

```php
function seq(int $n): Generator {
  for ($i = 1; $i <= $n; $i++) yield $i * 10;
}
foreach (seq(3) as $v) echo "$v ";
```

**Output:**

```text
10 20 30
```

### 8. Streaming Big Files with Yield

**Constant ~2MB RAM even for 10GB files:**

```php
function readLines(string $path): Generator {
  $f = fopen($path, 'r');
  while (($line = fgets($f)) !== false) yield trim($line);
  fclose($f);
}
```

### 9. Quick Date Format Letters

| Format | Example |
|---|---|
| Y-m-d | 2026-12-12 |
| H:i:s | 19:45:00 (24h) |
| d M Y, h:i A | 12 Dec 2026, 07:45 PM |
| c (ISO-8601) | 2026-12-12T19:45:00+05:30 |

### 10. Fibers (Lightweight Cooperative Multitasking)

- Introduced in PHP 8.1; powers async non-blocking frameworks (`Revolt`, `Amp`, `ReactPHP`) via `Fiber::suspend()` / `resume()`.

### 11. Common Regex & Date Pitfalls

- ❌ Never parse HTML with regex — use `DOMDocument` / `Dom\HTMLDocument` (PHP 8.4)!
- ❌ Mutating shared `DateTime` objects accidentally (use `DateTimeImmutable`!).
- ❌ Storing local timezone timestamps in DB instead of **UTC**.

### 12. Key Points

- ✅ Use `preg_*` with `/u` modifier when matching Unicode text.
- ✅ Store dates in **UTC**, format in user timezone at render.
- ✅ Choose `DateTimeImmutable` by default everywhere.
- ✅ Use `yield` Generators when processing huge CSVs or DB exports.

---

## Page 42 — Testing & Frameworks

*PHPUnit, Static Analysis (PHPStan), Xdebug, MVC & Laravel / Symfony*

> [!TIP]
> Combine Composer + PHPUnit + PHPStan + Laravel/Symfony to ship reliable enterprise PHP apps!

### 1. Unit Testing with PHPUnit / Pest

- Verify business logic automatically on every change; **Pest** adds expressive syntax atop PHPUnit.

**tests/CartTest.php (PHPUnit):**

```php
use PHPUnit\Framework\TestCase;
final class CartTest extends TestCase {
  public function test_applies_discount_correctly(): void {
    $cart = new Cart(price: 100);
    $this->assertSame(80.0, $cart->withDiscount(20));
  }
}
```

### 2. Common PHPUnit Assertions

| Assertion | Verifies |
|---|---|
| assertSame($a, $b) | Strict === equality |
| assertTrue / False | Boolean condition |
| assertCount(3, $arr) | Collection length |
| expectException() | Code throws expected error |

### 3. Static Analysis (PHPStan / Psalm)

- Catches type mismatches, dead branches & null dereferences WITHOUT running code!

**Terminal — CLI Check:**

```bash
$ vendor/bin/phpstan analyse src --level=8
 [OK] No errors
```

### 4. Step Debugging with Xdebug 3

- Set breakpoints in VS Code / PhpStorm, inspect call stacks & profile slow code.

**php.ini (Xdebug 3):**

```ini
zend_extension=xdebug
xdebug.mode=debug
xdebug.start_with_request=yes
```

### 5. MVC Architecture Pattern

```mermaid
flowchart LR
    N0["Router — Routes"] --> N1["Controller — Logic"]
    N1 --> N2["Model — PDO/Data"]
    N2 --> N3["View — HTML"]
```

- **Model:** DB & rules · **View:** Template UI · **Controller:** Coordinates request.

### 6. Laravel (Most Popular PHP Framework)

- Batteries-included framework featuring **Eloquent ORM**, **Blade** templates, queues, Auth & **Artisan CLI**.

**routes/web.php & Eloquent:**

```php
Route::get('/posts/{post}', [PostController::class, 'show']);

$recent = Post::where('published', true)->latest()->take(5)->get();
```

### 7. Artisan CLI Essentials

**Terminal — Laravel Artisan:**

```bash
$ php artisan serve
$ php artisan make:model Post -mc
$ php artisan migrate
$ php artisan test
```

### 8. Symfony (Enterprise Component Ecosystem)

- Modular components powering Laravel, Drupal & Magento (`HttpFoundation`, `Console`, `Mailer`).
- Uses **Doctrine ORM**, **Twig** templates & PHP 8 `#[Route]` attributes.

### 9. Code Quality & Modern Workflow

```mermaid
flowchart TB
    L0["1. Write strict PHP 8 + PSR-4"]
    L0 --> L1["2. Format with Laravel Pint / CS Fixer"]
    L1 --> L2["3. Analyse with PHPStan Level 8"]
    L2 --> L3["4. Verify with PHPUnit / Pest"]
```

### 10. Final Mastery Checklist

- ✅ Type everything cleanly (`strict_types=1`).
- ✅ Separate presentation HTML from business & DB logic.
- ✅ Sanitize/escape views & parameterize ALL SQL with PDO.
- ✅ Adopt Composer, PHPUnit & a modern framework (Laravel/Symfony).

---
