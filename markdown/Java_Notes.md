# Java Notes - Expanded Edition

> **Modern Java 21/25 LTS, OOP, Records, Streams, Virtual Threads, JVM & Testing**  
> Source PDF: [`Java_Notes_Expanded.pdf`](../Java_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Java, Java 21, OOP, Records, Sealed Classes, Streams, Virtual Threads, JVM, JUnit

## Table of Contents

- [Page 1 — Java & JVM Architecture](#page-1--java--jvm-architecture)
- [Page 2 — JDK Setup, Maven & Gradle](#page-2--jdk-setup-maven--gradle)
- [Page 3 — Primitives, Wrappers & var](#page-3--primitives-wrappers--var)
- [Page 4 — Strings, Pool & Text Blocks](#page-4--strings-pool--text-blocks)
- [Page 5 — Control Flow & Switch (->)](#page-5--control-flow--switch--)
- [Page 6 — Arrays & Enhanced Loops](#page-6--arrays--enhanced-loops)
- [Page 7 — Java Methods, Overloading & Varargs](#page-7--java-methods-overloading--varargs)
- [Page 8 — Java Classes, Constructors & static](#page-8--java-classes-constructors--static)
- [Page 9 — Java Encapsulation & Immutability](#page-9--java-encapsulation--immutability)
- [Page 10 — Java Inheritance, super & @Override](#page-10--java-inheritance-super--override)
- [Page 11 — Java Interfaces & Abstract Classes](#page-11--java-interfaces--abstract-classes)
- [Page 12 — Java Records & Compact Ctors](#page-12--java-records--compact-ctors)
- [Page 13 — Java Sealed Classes & Exhaustiveness](#page-13--java-sealed-classes--exhaustiveness)
- [Page 14 — Java Rich Enums: Fields & Methods](#page-14--java-rich-enums-fields--methods)
- [Page 15 — Java Pattern Matching (21 LTS)](#page-15--java-pattern-matching-21-lts)
- [Page 16 — Java Inner & Anonymous Classes](#page-16--java-inner--anonymous-classes)
- [Page 17 — Java Exceptions & try-with-resources](#page-17--java-exceptions--try-with-resources)
- [Page 18 — Java Generics Core & Bounded Types](#page-18--java-generics-core--bounded-types)
- [Page 19 — Java Wildcards & PECS Rule](#page-19--java-wildcards--pecs-rule)
- [Page 20 — Java Optional<T> Clean Usage](#page-20--java-optionalt-clean-usage)
- [Page 21 — Java equals, hashCode & Ordering](#page-21--java-equals-hashcode--ordering)
- [Page 22 — Java List Internals: Array vs Linked](#page-22--java-list-internals-array-vs-linked)
- [Page 23 — Java Set, HashMap & Sequenced API](#page-23--java-set-hashmap--sequenced-api)
- [Page 24 — Java Lambdas, :: & Functional API](#page-24--java-lambdas---functional-api)
- [Page 25 — Java Streams Core: Lazy Pipelines](#page-25--java-streams-core-lazy-pipelines)
- [Page 26 — Java Streams Collectors & Grouping](#page-26--java-streams-collectors--grouping)
- [Page 27 — Java Modern Date & Time API](#page-27--java-modern-date--time-api)
- [Page 28 — Java NIO.2 File I/O: Path & Files](#page-28--java-nio2-file-io-path--files)
- [Page 29 — Java JSON Serialization (Jackson)](#page-29--java-json-serialization-jackson)
- [Page 30 — Java Concurrency: Pools, Locks & volatile](#page-30--java-concurrency-pools-locks--volatile)
- [Page 31 — Java CompletableFuture Async Pipelines](#page-31--java-completablefuture-async-pipelines)
- [Page 32 — Java Virtual Threads & Structured API](#page-32--java-virtual-threads--structured-api)
- [Page 33 — Java Atomics, ConcurrentHashMap & Locks](#page-33--java-atomics-concurrenthashmap--locks)
- [Page 34 — Java Built-In HttpClient (HTTP/2)](#page-34--java-built-in-httpclient-http2)
- [Page 35 — Java Reflection, Annotations & Proxies](#page-35--java-reflection-annotations--proxies)
- [Page 36 — Java JVM Memory & G1 / ZGC Collectors](#page-36--java-jvm-memory--g1--zgc-collectors)
- [Page 37 — Java JPMS Modules & Build Packaging](#page-37--java-jpms-modules--build-packaging)
- [Page 38 — Java Testing: JUnit 5, AssertJ & Mockito](#page-38--java-testing-junit-5-assertj--mockito)
- [Page 39 — Java Spring Boot 3: DI, Web & Records](#page-39--java-spring-boot-3-di-web--records)
- [Page 40 — Java JDBC, JPA & N+1 Query Pitfalls](#page-40--java-jdbc-jpa--n1-query-pitfalls)
- [Page 41 — Java Modern Design Patterns](#page-41--java-modern-design-patterns)
- [Page 42 — Java Top 10 Bugs & Mastery](#page-42--java-top-10-bugs--mastery)

---

## Page 1 — Java & JVM Architecture

*Write Once, Run Anywhere: Source -> Bytecode -> JIT Native Code*

### 1. How Java Compiles and Executes (JVM Pipeline)

```mermaid
flowchart LR
    S["Source (.java) — Human-readable Java 21/25 code"] -->|javac| B["Bytecode (.class) — Platform-neutral JVM instructions"]
    subgraph JVM["JVM (Java Virtual Machine)"]
        CL["ClassLoader — Verify & Link"]
        JIT["JIT + Interp — Hot Machine Code"]
        GC["Heap + GC — Auto Memory"]
    end
    B -->|load| JVM
```

Java is **statically typed** and **compiled** to portable **bytecode** (`.class`), then executed by the **JVM** which interprets cold paths and uses the **JIT (Just-** **In-Time)** compiler to optimize hot loops into native CPU instructions.

### 2. JDK vs JRE vs JVM

| Layer | Contains | Purpose |
|---|---|---|
| `JVM` | ClassLoader, JIT, GC | Runs `.class` bytecode |
| `JRE` | JVM + Std Class Libs | Runtime environment |
| `JDK` | JRE + `javac`, `jdb`, `jar` | Full dev & build kit |

> [!NOTE]
> Modern Java (11+) ships only the **JDK**; use `jlink` to build slim custom runtimes.

### 3. Your First Modern Java Program

**Classic Entry Point (Hello.java):**

```java
public class Hello {
  public static void main(String[] args) {
    var ver = Runtime.version().feature();
    System.out.println("Java " + ver);
  }
}
```

**Output:**

```text
Java 21
```

Run directly with `java Hello.java` (single-file launch) or `javac Hello.java` then `java Hello`.

### 4. Java 25 Compact Source & Bytecode CLI

**Java 25 Compact Main (No Boilerplate):**

```java
void main() {
  IO.println("Hello from Java 25!");
}
```

**Terminal — Compile, Run & Disassemble:**

```bash
$ javac -d out src/Hello.java
$ java -cp out Hello
$ javap -c out/Hello.class   # inspect bytecode
```

### 5. JVM Subsystem Responsibilities

```mermaid
flowchart TB
    L0["1. ClassLoader: Bootstrap -> Platform -> App"]
    L0 --> L1["2. Runtime Data: Heap, Stacks, Metaspace"]
    L1 --> L2["3. Execution Engine: Interpreter + C1/C2 JIT + GC"]
```

**AOT & CDS** (Class Data Sharing) speed up startup, while **C2 JIT** optimizes peak server throughput.

### 6. Modern LTS Evolution (8 -> 25)

```mermaid
flowchart LR
    N0["Java 8 — Lambdas"] --> N1["Java 11 — var / HTTP"]
    N1 --> N2["Java 17 — Records/Seal"]
    N2 --> N3["Java 21 — Virt Threads"]
    N3 --> N4["Java 25 — LTS Polish"]
```

- **Java 17/21/25 LTS**: Long-Term Support releases for production.
- **Java 21+** adds Virtual Threads, Record Patterns, Sequenced Collections.

### 7. Key Points & Common Pitfalls

- ❌ File name mismatch: `public class Foo` MUST live in `Foo.java`.
- ❌ Passing `.java` extension when launching compiled class (`java Foo.class`).
- ✅ Bytecode is OS-independent; the **JVM** is OS-specific.
- ✅ **JIT** profiles running code so long-running JVM apps get faster.

---

## Page 2 — JDK Setup, Maven & Gradle

*Tooling, Single-File Execution, JShell REPL & Build Systems*

### 1. JDK Install & Environment Check

Install an OpenJDK LTS build (Eclipse Temurin, Corretto, or Oracle JDK 21/25) and verify `JAVA_HOME` and `PATH`.

**Terminal — Verify JDK & Single-File Run:**

```bash
$ java -version
openjdk version "21.0.5" LTS
$ javac -version
javac 21.0.5
$ java Scratch.java   # compile+run in RAM
```

### 2. JShell Interactive REPL (Java 9+)

Test snippets, imports, and Streams instantly without writing boilerplate classes.

**Terminal — jshell Session:**

```bash
$ jshell
jshell> var nums = List.of(1, 2, 3);
nums ==> [1, 2, 3]
jshell> nums.stream().mapToInt(i->i).sum()
$2 ==> 6
jshell> /vars   # list vars   /exit # quit
```

### 3. Maven (pom.xml) Basics

Declarative XML build tool using standard conventions (`src/main/java`, `src/test/java`).

**pom.xml (Java 21 & Dependency):**

```java
<properties>
  <maven.compiler.release>21</maven.compiler.release>
</properties>
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>5.11.0</version>
  <scope>test</scope>
</dependency>
```

Commands: `mvn clean test`, `mvn package`, `./mvnw spring-boot:run`.

### 4. Gradle (build.gradle.kts) Basics

Incremental, task-graph build tool with Kotlin/Groovy DSL and fast build cache.

**build.gradle.kts:**

```java
plugins { java }
java {
  toolchain {
    languageVersion.set(JavaLanguageVersion.of(21))
  }
}
dependencies {
  testImplementation(
    "org.junit.jupiter:junit-jupiter:5.11.0")
}
```

Commands: `./gradlew test`, `./gradlew build`, `./gradlew dependencies`.

### 5. Maven vs Gradle Quick Comparison

| Aspect | Maven | Gradle |
|---|---|---|
| Config DSL | XML (`pom.xml`) | Kotlin / Groovy DSL |
| Build speed | Good (full phases) | Very fast (incremental cache) |
| Wrapper | `./mvnw` | `./gradlew` |
| Ecosystem | Strict standard plugins | Flexible, Android & JVM |

### 6. Multi-File Launch & Dependency Inspection

**Terminal — Useful Build & Launch Commands:**

```bash
$ java Main.java Helper.java  # Java 22+ multi-file
$ ./mvnw dependency:tree -Dverbose
$ ./gradlew dependencies --configuration runtimeClasspath
```

> [!NOTE]
> Use **SDKMAN** (`sdk install java 21.0.5-tem`) on macOS/Linux/WSL to switch JDK versions cleanly.

### 7. Standard Project Layout

- **src/main/java:** App Source
- **src/main/res:** Config/Props
- **src/test/java:** Unit Tests
- **target / build:** Compiled JAR

### 8. Common Mistakes & Key Points

- ❌ Using global `mvn`/`gradle` instead of project wrappers `./mvnw` & `./` `gradlew`.
- ❌ Putting classes in the default (unnamed) package in real projects.
- ✅ Use `maven.compiler.release` (or Gradle `toolchain`) to lock bytecode version.
- ✅ Put `src/main/resources` for `application.properties`, SQL, and templates.

---

## Page 3 — Primitives, Wrappers & var

*8 Primitive Types, Overflow Traps, Autoboxing & Type Inference*

### 1. The 8 Primitive Types

| Type | Bits | Default | Notes / Suffix |
|---|---|---|---|
| `byte` | 8 | 0 | -128 to 127 |
| `short` | 16 | 0 | -32,768 to 32,767 |
| `int` | 32 | 0 | Default integer (~2.1B) |
| `long` | 64 | 0L | Suffix `L` (e.g. `9_000L`) |
| `float` | 32 | 0.0f | Suffix `f` (7 digits) |
| `double` | 64 | 0.0d | Default decimal (15 digits) |
| `char` | 16 | '\u0000' | Single UTF-16 code unit |
| `boolean` | 1* | false | Only `true` or `false` |

### 2. Wrappers, Autoboxing & Cache Trap

Each primitive has a heap-allocated Wrapper (`Integer`, `Long`, `Double`, `Boolean`) required by generics (`List<Integer>`).

**Integer Cache (-128 to 127):**

```java
Integer a = 127, b = 127;
Integer x = 200, y = 200;
System.out.println((a == b) + ", " + (x == y));
System.out.println(x.equals(y));
```

**Output:**

```text
true, false
true
```

> [!NOTE]
> Never compare Wrapper objects with `==`! Unboxing a `null` `Integer` throws **NullPointerException**.

### 3. Overflow, Casting & Precision

**Silent Overflow vs Exact Math:**

```java
int max = Integer.MAX_VALUE; // 2147483647
System.out.println(max + 1); // wraps!
// Throws ArithmeticException on overflow:
int safe = Math.addExact(max, 1);
```

**Output:**

```text
-2147483648
ArithmeticException
```

- **Integer division**: `5 / 2` is `2`; cast `5.0 / 2` for `2.5`.
- **Money**: never use `double` (`0.1 + 0.2 != 0.3`); use `BigDecimal` or `long` cents.

### 4. Local Type Inference: var (Java 10+)

`var` is **statically typed** at compile time—it infers the exact type from the right-hand initializer.

**Valid vs Invalid var:**

```java
var users = List.of("Ada", "Lin"); // List<String>
var map = new HashMap<String, Integer>();
// var x;            ERROR: must initialize
// var n = null;     ERROR: unknown type
// private var id=1; ERROR: local vars only
```

### 5. Precision Money With BigDecimal

**Avoid Binary Floating-Point Drift:**

```java
System.out.println(0.1 + 0.2);
var price = new BigDecimal("0.1");
var tax   = new BigDecimal("0.2");
System.out.println(price.add(tax));
```

**Output:**

```text
0.30000000000000004
0.3
```

Always construct `BigDecimal` from a **String** (`"0.1"`), never `new` `BigDecimal(0.1)`!

### 6. Numeric Promotion & Operators

```mermaid
flowchart LR
    N0["byte / short / char"] --> N1["promote -> int"]
    N1 --> N2["long -> float -> double"]
```

- `byte b = 1; b = b + 1;` fails (`b + 1` is `int`); compound `b += 1` casts implicitly.
- Unsigned helpers: `Integer.toUnsignedString(-1)` & `divideUnsigned`.

### 7. Readable Literals & Casting

- Use underscores for readability: `1_000_000`, `0xFF_EC`, `0b1010_0101`.
- **Widening** (`int -> long -> double`) is automatic; **Narrowing** (`(int) 3.9 -` `> 3`) truncates.

### 8. Common Mistakes & Key Points

- ❌ Using `==` on `Integer` or `Double` objects above 127.
- ❌ Using `var` when the RHS obscures the type (`var x = getData();`).
- ✅ Primitives live on the stack (or inline in objects) with zero GC pressure.
- ✅ Use `Objects.equals(a, b)` or `.equals()` for all Wrapper comparisons.

---

## Page 4 — Strings, Pool & Text Blocks

*Immutability, String Constant Pool, Text Blocks """ & StringBuilder*

### 1. Immutability & The String Pool

`String` is **immutable** (`final` class). String literals live in the **String Pool** on the Heap so identical literals share one instance.

**Pool Literal vs new String():**

```java
String a = "Java";
String b = "Java";
String c = new String("Java"); // new Heap obj
System.out.println((a == b) + ", " + (a == c));
System.out.println(a.equals(c));
```

**Output:**

```text
true, false
true
```

### 2. Text Blocks """ (Java 15+)

Multi-line strings with automatic **incidental indentation stripping** aligned to the closing `"""` (or leftmost char).

**Clean SQL & Formatting:**

```java
String sql = """
    SELECT id, name
    FROM users
    WHERE status = '%s'
    """.formatted("ACTIVE");
```

> [!NOTE]
> Use `\` at line end to suppress a newline, and `\s` to preserve trailing spaces.

### 3. Essential String Methods

| Method | Behavior | Notes |
|---|---|---|
| `s.isBlank()` | `" ".isBlank() -> true` | Unicode-aware (Java 11+) |
| `s.strip()` | Trims Unicode spaces | Prefer over `trim()` |
| `s.lines()` | Returns `Stream<String>` | Splits `\n` / `\r\n` |
| `s.formatted(a)` | Replaces `String.format` | Java 15+ instance method |
| `String.join(",", xs)` | Joins Iterable/array | Null-safe separator |

### 4. StringBuilder for Loop Concatenation

Looping `s += item` allocates O(n^2) temporary `String` objects. Use `StringBuilder` (O(n) amortized)!

**Mutable Builder:**

```java
var sb = new StringBuilder();
for (int i = 1; i <= 3; i++) {
  sb.append("#").append(i).append(" ");
}
System.out.println(sb.toString().strip());
```

**Output:**

```text
#1 #2 #3
```

### 5. String Compact Memory & Interning

**intern() & Splitting:**

```java
String dyn = new String("ok").intern();
System.out.println(dyn == "ok");
String[] parts = "a, b, c".split("\\s*,\\s*");
System.out.println(Arrays.toString(parts));
```

**Output:**

```text
true
[a, b, c]
```

Since Java 9, **Compact Strings** store Latin-1 text as `byte[]` (1 byte/char) instead of `char[]` (2 bytes/char), cutting String RAM nearly in half!

### 6. Pattern Matching & String Templates Note

- Use `String.valueOf(obj)` instead of `obj.toString()`—returns `"null"` instead of throwing NPE!
- Use `"* ".repeat(3)` (Java 11+) and `indent(2)` / `stripIndent()` (Java 12+).
- For thread-safe legacy buffers `StringBuffer` exists, though local `StringBuilder` is faster.

### 7. Concatenation Memory Flow

```mermaid
flowchart LR
    N0["s += x in loop — O(n^2) Copies"] --> N1["StringBuilder — byte[] Buffer"]
    N1 --> N2["toString() — 1 Final String"]
```

Single-expression `a + b + c` compiles to fast `invokedynamic` (`StringConcatFactory`), so only **loops** need `StringBuilder`.

### 8. Common Mistakes & Key Points

- ❌ Using `==` to compare Strings instead of `.equals()`.
- ❌ Calling `userInput.equals("OK")` when `userInput` can be `null` (NPE!).
- ✅ Flip the literal first: `"OK".equals(userInput)` or `Objects.equals(a, b)`.
- ✅ String immutability makes it thread-safe and safe as a `HashMap` key.

---

## Page 5 — Control Flow & Switch (->)

*Conditionals, Loops & Modern Switch Expressions (Arrow + yield)*

### 1. If/Else, Ternary & Guard Clauses

Java requires strict `boolean` conditions (`if (count)` won't compile). Prefer **early returns** to flatten nesting.

**Guard Clause & Ternary:**

```java
String label = (score >= 60) ? "PASS" : "FAIL";
if (user == null) return;
if (!user.isActive()) throw new IllegalStateException();
```

Short-circuit operators `&&` and `||` skip the RHS once the result is known (safe for `s != null && !s.isEmpty()`).

### 2. Switch Expressions (Java 14+)

Arrow `->` cases **never fall through**, support comma-separated labels, and return a value directly.

**Arrow + Block with yield:**

```java
int days = switch (month) {
  case "JAN", "MAR", "MAY" -> 31;
  case "FEB" -> {
    int feb = isLeap ? 29 : 28;
    yield feb;
  }
  default -> 30;
};
```

**Output:**

```text
days = 31 (no break needed!)
```

### 3. Loops: for, while, do-while & Labels

**Loop Forms & Labeled Break:**

```java
for (int i = 0; i < 5; i++) { /* ... */ }
while (queue.hasNext()) { /* 0+ runs */ }
do { prompt(); } while (retry); // 1+ runs
outer: for (int r = 0; r < 3; r++) {
  for (int c = 0; c < 3; c++) {
    if (grid[r][c] == 0) break outer;
  }
}
```

### 4. Classic Switch vs Switch Expression

| Feature | Classic `:` | Modern `->` |
|---|---|---|
| Fall-through | Yes (needs `break`) | No (single branch) |
| Returns value | No (assign temp var) | Yes (expression) |
| Exhaustiveness | Optional | Checked by compiler |
| Multi-line value | Assign + `break` | `{ ... yield val; }` |

```mermaid
flowchart LR
    N0["case A, B -> val"] --> N1["case C -> { yield }"]
    N1 --> N2["default / Exhaustive"]
```

### 5. Classic Fall-Through Trap vs Continue

**Why Legacy Colon Cases Bite:**

```java
int x = 1, res = 0;
switch (x) {
  case 1: res += 10; // missing break!
  case 2: res += 20; break;
}
System.out.println(res);
```

**Output:**

```text
30  (silently fell through to case 2!)
```

### 6. Supported Switch Selector Types

- **Primitives & Wrappers**: `byte`, `short`, `char`, `int` (NOT `long`, `float`, `double`, `boolean`).
- **References**: `String`, `enum`, and in **Java 21+** ANY reference type via pattern matching!
- **continue**: skips the rest of the current loop iteration and jumps to the next step.

### 7. Common Mistakes & Key Points

- ❌ Forgetting `break;` in legacy `case X:` statements causing silent fall-through bugs.
- ❌ Using `return` inside a `switch` expression block instead of `yield` (compile error or exits enclosing method!).
- ✅ Always prefer `switch` **expressions** (`->`) over legacy `switch` statements.
- ✅ Every path in a `switch` expression must produce a value (needs `default` unless exhaustive on an `enum` or `sealed` type).

---

## Page 6 — Arrays & Enhanced Loops

*Fixed-Size Memory Buffers, 2D Jagged Arrays & java.util.Arrays*

### 1. Creating & Indexing Arrays

Arrays are **fixed-length**, zero-indexed objects storing primitives or references contiguously.

**Declaration, Length & 2D:**

```java
int[] nums = {10, 20, 30};
int[] empty = new int[4]; // [0, 0, 0, 0]
int[][] grid = {{1, 2}, {3, 4, 5}}; // jagged
System.out.println(nums.length + ", " + grid[1][2]);
```

**Output:**

```text
3, 5
```

> [!NOTE]
> Use `arr.length` (field), whereas `String` uses `s.length()` and `List` uses `list.size()`.

### 2. Enhanced for-each vs Indexed Loop

**Choose the Right Loop:**

```java
// Read elements cleanly (no index):
for (int n : nums) { total += n; }
// Need index OR updating array slots:
for (int i = 0; i < nums.length; i++) {
  nums[i] *= 2;
}
```

Assigning `n = 99` inside `for (int n : nums)` only updates the local copy `n`, **not** `nums[i]`!

### 3. java.util.Arrays Essentials

**Print, Sort, Copy & Compare:**

```java
int[] a = {3, 1, 2};
Arrays.sort(a); // in-place Dual-Pivot QSort
int idx = Arrays.binarySearch(a, 2);
int[] copy = Arrays.copyOf(a, 5);
System.out.println(Arrays.toString(copy));
```

**Output:**

```text
[1, 2, 3, 0, 0]
```

Use `Arrays.deepToString(grid)` and `Arrays.deepEquals(g1, g2)` for 2D/ nested arrays.

### 4. Arrays.asList() vs List.of()

| Method | Add/Remove | Set | Nulls |
|---|---|---|---|
| `Arrays.asList(a)` | Unsupported | Yes | Allowed |
| `List.of(a)` | Unsupported | No | Throws NPE |
| `new ArrayList<>()` | Yes | Yes | Allowed |

```mermaid
flowchart LR
    N0["int[] raw — Fixed Size"] --> N1["Arrays.copyOf — Resize Copy"]
    N1 --> N2["ArrayList<T> — Dynamic Grow"]
```

### 5. 2D Traversal & Row Sums

**Nested Enhanced Loop:**

```java
int[][] m = {{1, 2, 3}, {4, 5}};
for (int[] row : m) {
  int sum = 0;
  for (int v : row) sum += v;
  System.out.print(sum + " ");
}
```

**Output:**

```text
6 9
```

### 6. Copying Ranges & Streams From Arrays

**Slicing & Streaming:**

```java
int[] slice = Arrays.copyOfRange(a, 1, 3); // [1..2]
Arrays.fill(empty, -1);
int sum = Arrays.stream(a).sum();
```

`Arrays.mismatch(a, b)` (Java 9+) returns the first index where two arrays differ (or `-1` if equal).

### 7. Common Mistakes & Key Points

- ❌ Printing `arr` directly (`[I@3f99bd52`) instead of `Arrays.toString(arr)`.
- ❌ Comparing contents with `a.equals(b)` (checks reference!) instead of `Arrays.equals(a, b)`.
- ❌ Passing `int[]` to `Arrays.asList(ints)` -> creates `List<int[]>` of size 1, NOT `List<Integer>`!
- ✅ Arrays allow primitives (`int[]`) with zero boxing overhead; use `ArrayList<T>` when size changes.
- ✅ Calling `Arrays.binarySearch` requires the array to be **sorted** first.

---

## Page 7 — Java Methods, Overloading & Varargs

*Signatures, Pass-by-Value Semantics, Varargs & Stack Dispatch*

> [!TIP]
> Java is ALWAYS pass- by-value! For objects, the reference copy is passed by value.

### 1. Method Anatomy & Pass-by-Value Semantics

**Method Declaration:**

```java
public static double calcTax(double price, double rate) {
  return price * rate;
}
```

**Reference Copy vs Reassignment:**

```java
static void mutate(StringBuilder sb, int n) {
  sb.append("!");            // mutates shared heap object
  sb = new StringBuilder();  // only reassigns local copy
  n = 99;                    // only updates local primitive
}
```

**Output:**

```text
Caller sees sb + "!", but NOT the new StringBuilder or 99!
```

### 2. Call Stack Frames

```mermaid
flowchart TB
    L0["calcTax() Frame"]
    L0 --> L1["processOrder() Frame"]
    L1 --> L2["main() Frame"]
```

Each call pushes a **stack frame** with local vars & parameters; returning pops it. Deep recursion without a base case throws `StackOverflowError`.

### 3. Method Overloading

Same method name, **different parameter list** (count, types, or order). Resolved at **compile time**.

**Valid Overloads:**

```java
void log(String msg) {}
void log(String msg, int code) {}
// Differing ONLY by return type
// does NOT compile!
```

### 4. Varargs (T... args)

Compiles to an array `T[]`. Accepts 0, 1, or many args —or an existing array.

**Sum Any Count:**

```java
static int sum(int... nums) {
  int s = 0;
  for (int n : nums) s += n;
  return s;
}
System.out.println(sum(2, 4, 6));
```

**Output:**

```text
12
```

### 5. Overload Resolution Order

1. **Exact match** (`int` -> `int`)
2. **Widening** (`int` -> `long` / `double`)
3. **Autoboxing** (`int` -> `Integer`)
4. **Varargs** (`int` -> `int...`)

> [!NOTE]
> Passing `null` to two unrelated reference overloads causes an **ambiguous call** error.

### 6. Recursion & Base Case

**Factorial Stack Unwind:**

```java
static long fact(int n) {
  if (n <= 1) return 1; // base case
  return n * fact(n - 1);
}
System.out.println(fact(5));
```

**Output:**

```text
120
```

### 7. Compile-Time Overload Dispatch Demo

**Widening Beats Boxing:**

```java
static String pick(long x)    { return "long"; }
static String pick(Integer x) { return "Integer"; }
System.out.println(pick(42)); // exact int absent -> widens to long!
```

**Output:**

```text
long
```

Note: `int` will NOT widen AND box simultaneously (`int -> long -> Long` fails to compile).

### 8. Tip: Designing Clean Signatures

Keep parameter lists short (`<= 4`). Group related inputs into a `record` or Builder, and avoid boolean flag params (`save(doc, true)`).

### 9. Common Mistakes

- ❌ Putting varargs anywhere except the **last** parameter.
- ❌ Expecting `swap(a, b)` on primitives or references to swap caller variables.
- ❌ Passing `(int[]) null` to varargs without a null check (throws NPE on `for-each`!).

### 10. Key Points

- ✅ Method signature = name + parameter types (return type excluded).
- ✅ Overloading = compile-time; Overriding = runtime polymorphism.
- ✅ Every varargs call allocates a small array unless passed directly.

---

## Page 8 — Java Classes, Constructors & static

*Object Instantiation, this Chaining, Static Members & Init Order*

> [!TIP]
> Static belongs to the class; instance belongs to each object created with new.

### 1. Class Blueprint, Constructors & this(...)

**Constructor Chaining & Shadowing:**

```java
public class User {
  private final String name;
  private String role;
  public User(String name) { this(name, "GUEST"); } // chains to 2-arg ctor
  public User(String name, String role) {
    this.name = name; // 'this' resolves field vs parameter
    this.role = role;
  }
}
```

If you write **any** constructor, Java no longer generates the no-arg default constructor automatically.

### 2. Class vs Instances

```mermaid
flowchart TD
    P["User Class (static count)"] --> C0["u1 (Heap)"]
    P --> C1["u2 (Heap)"]
    P --> C2["u3 (Heap)"]
```

`static` fields are shared across all instances in Metaspace/Class object; instance fields live inside each object on the Heap.

### 3. static Members & Blocks

**Static Factory & Counter:**

```java
class Counter {
  static int total = 0;
  static { total = 10; } // runs once
  Counter() { total++; }
  static int getTotal() { return total; }
}
```

### 4. Initialization Order

1. `static` fields & `static {}` blocks (once at class load)
2. Parent constructor (`super(...)`)
3. Instance fields & `{}` init blocks
4. Class constructor body

### 5. Method Chaining with this

**Fluent Setter Pattern:**

```java
Query q = new Query()
  .select("name")
  .limit(10);
// Each method ends: return this;
```

Returning `this` enables readable fluent builder APIs.

### 6. Copy Constructor & Static Factory Pattern

**Safe Cloning & Named Factory:**

```java
public class Cart {
  private final List<String> items;
  private Cart(List<String> items) { this.items = new ArrayList<>(items); }
  public Cart(Cart other) { this(other.items); } // copy ctor (deep list copy)
  public static Cart empty() { return new Cart(List.of()); }
}
```

**Output:**

```text
Cart.empty() reads clearer than new Cart() & avoids Cloneable pitfalls!
```

### 7. Non-Instantiable Utility Class

**Private Ctor Guard:**

```java
public final class MathUtils {
  private MathUtils() {
    throw new AssertionError();
  }
  public static int sq(int x) {
    return x * x;
  }
}
```

### 8. Tip: Static Factories

Prefer named static factory methods (`User.of(name)`, `List.of()`) when constructors need clearer names, caching, or subtype returns.

### 9. Common Mistakes

- ❌ Accessing instance fields or `this` inside a `static` method (compile error!).
- ❌ Calling `this(...)` on line 2 of a constructor—it MUST be the **very first** statement.

### 10. Key Points

- ✅ Call static methods via `ClassName.method()`, never `obj.method()`.
- ✅ Constructors have NO return type (not even `void`).
- ✅ `static final` constants use `UPPER_SNAKE_CASE`.

---

## Page 9 — Java Encapsulation & Immutability

*Access Modifiers, Invariants & Thread-Safe Immutable Design*

> [!TIP]
> Defensive copies protect mutable List/ Date fields from caller tampering.

### 1. Access Modifiers Visibility Matrix

| Modifier | Same Class | Same Package | Subclass (Other Pkg) | World |
|---|---|---|---|---|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes | No |
| (package-private) | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

Default visibility (when you omit any keyword) is **package-private**—great for hiding internal helpers inside a package.

### 2. Defensive Copy Flow

```mermaid
flowchart LR
    N0["Caller List"] --> N1["List.copyOf()"]
    N1 --> N2["Private Final — Snapshot"]
```

Even if a field is `final`, the referenced `List` or `Date` can still be mutated unless copied!

### 3. Designing a Truly Immutable Class

**5 Rules of Immutability:**

```java
public final class Order {             // 1. final class (no subclass overrides)
  private final String id;             // 2. private final fields
  private final List<String> items;
  public Order(String id, List<String> items) {
    this.id = Objects.requireNonNull(id); // 3. validate invariants in ctor
    this.items = List.copyOf(items);      // 4. defensive unmodifiable copy
  }
  public List<String> items() { return items; } // 5. no setters; safe to share!
}
```

### 4. Why Immutability Wins

- **Zero data races**: safely shared across threads without locks.
- **Safe Map/Set keys**: `hashCode()` never changes after insertion.
- **Predictable state**: objects are always valid after construction.

### 5. Getter Invariants & Validation

**Enforce Domain Rules:**

```java
public void setAge(int age) {
  if (age < 0 || age > 150) {
    throw new IllegalArgumentException(
      "Invalid age: " + age);
  }
  this.age = age;
}
```

### 6. Proof: Defensive Copy Stops Caller Tampering

**Caller Mutation Cannot Corrupt Order:**

```java
var input = new ArrayList<>(List.of("Book"));
var order = new Order("ORD-1", input);
input.add("Laptop"); // mutates caller's list, NOT order!
System.out.println("Order: " + order.items() + " vs Input: " + input);
```

**Output:**

```text
Order: [Book] vs Input: [Book, Laptop]
```

### 7. Tip: Wither Methods

Instead of setters, add `withItems(...)` methods that return a **new** instance with the updated field (or use a `record`!).

### 8. Common Mistakes

- ❌ Returning `private List<T>` directly from a getter (`order.getItems().clear()` breaks encapsulation!).
- ❌ Using `unmodifiableList(in)` without copying—if caller mutates `in`, yours changes too!

### 9. Key Points

- ✅ Keep fields `private`; expose behavior, not raw mutable internals.
- ✅ `List.copyOf(c)`, `Set.copyOf(c)`, `Map.copyOf(m)` create shallow immutable copies.
- ✅ `record` classes automate immutability for pure data carriers.

---

## Page 10 — Java Inheritance, super & @Override

*extends, Dynamic Dispatch, Covariant Returns & final*

> [!TIP]
> Favor composition (has- a) over deep inheritance (is-a) for flexible code.

### 1. Single Inheritance Tree

```mermaid
flowchart TD
    P["java.lang.Object"] --> C0["Animal"]
    P --> C1["Dog"]
    P --> C2["Cat"]
```

Every Java class implicitly extends `Object` (`toString`, `equals`, `hashCode`). A class can `extends` only **one** superclass.

### 2. @Override & Runtime Polymorphism

**Dynamic Method Dispatch:**

```java
class Animal { String speak() { return "..."; } }
class Dog extends Animal {
  @Override String speak() { return "Woof!"; }
}
Animal pet = new Dog(); // Ref type=Animal, Runtime=Dog
System.out.println(pet.speak());
```

**Output:**

```text
Woof!
```

### 3. super Keyword & Chaining

**Calling Parent Ctor/Method:**

```java
class Dog extends Animal {
  Dog(String n) { super(n); }
  @Override String speak() {
    return super.speak() + " Woof";
  }
}
```

### 4. final Keyword Semantics

- `final class`: cannot be subclassed (e.g., `String`).
- `final method`: subclasses cannot override it.
- `final var`: reference cannot be reassigned.

> [!NOTE]
> `private` & `static` methods are **hidden**, never overridden.

### 5. Composition vs Inheritance

**Prefer HAS-A Injection:**

```java
class LoggerService {
  private final Writer out;
  LoggerService(Writer out) {
    this.out = out;
  }
}
```

Avoid extending `ArrayList` just to count adds; wrap it instead.

### 6. Covariant Return Types & Safe Downcasting

**Narrower Return + Pattern instanceof:**

```java
class BaseFactory { Animal create() { return new Animal(); } }
class DogFactory extends BaseFactory {
  @Override Dog create() { return new Dog(); } // covariant subtype OK!
}
Animal a = new Dog();
if (a instanceof Dog d) { System.out.println(d.speak()); }
```

**Output:**

```text
Woof!  (never blind-cast (Dog) a without instanceof!)
```

### 7. Field/Static Hiding Trap

**Reference Type Wins for Fields:**

```java
class P { int v = 1; }
class C extends P { int v = 2; }
P obj = new C();
System.out.println(obj.v);
```

**Output:**

```text
1  (fields don't polymorph!)
```

### 8. Tip: Always Use @Override

`@Override` makes the compiler verify the signature matches the parent—catching typos like `equals(Dog` `d)` instead of `equals(Object o)`.

### 9. Common Mistakes

- ❌ Calling an overridable method inside a parent constructor (subclass fields aren't initialized yet!).
- ❌ Reducing visibility in an override (`public` -> `private` fails to compile).

### 10. Key Points

- ✅ Instance methods dispatch on the **runtime** **object** type.
- ✅ Fields and `static` methods resolve on the **compile-time reference** type.
- ✅ Covariant returns let overrides return a narrower subtype.

---

## Page 11 — Java Interfaces & Abstract Classes

*Contracts, default/static/private Methods & Multiple Inheritance*

> [!TIP]
> Program to an interface (List, Storage), not a concrete class (ArrayList).

### 1. Modern Interface Capabilities (Java 8 & 9+)

**Abstract, default, static & private Methods:**

```java
public interface Notifier {
  int MAX_RETRY = 3;                 // implicitly public static final
  void send(String msg);             // abstract contract
  default void sendUrgent(String m) { log(m); send("[!] " + m); }
  static Notifier noop() { return m -> {}; }
  private void log(String m) { System.out.println(m); } // Java 9+ helper
}
```

`default` methods let you evolve interfaces without breaking existing implementations!

### 2. Abstract Class Role

**Shared State + Template:**

```java
abstract class Job {
  protected final String id;
  Job(String id) { this.id = id; }
  abstract void run();
}
```

Cannot be instantiated directly; holds constructors & mutable state.

### 3. Interface vs Abstract Class Decision Matrix

| Feature | Interface | Abstract Class |
|---|---|---|
| Multiple inheritance | Yes (`implements A, B`) | No (single `extends`) |
| Instance fields | No (only `static final`) | Yes (any visibility) |
| Constructors | No | Yes (called via `super()`) |
| Best for | Capabilities (`Comparable`, APIs) | Shared base state & template |

### 4. Diamond Conflict Fix

**Explicit Interface Super:**

```java
class Both implements A, B {
  @Override public void ping() {
    A.super.ping(); // pick A
  }
}
```

If `A` and `B` both define `default ping()`, the class must override and disambiguate.

### 5. Marker & SAM Interfaces

- **Marker interface**: empty contract (`Serializable`, `RandomAccess`).
- **@FunctionalInterface**: 1 abstract method (`Comparator`, `Runnable`) -> lambda target!

### 6. Template Method in Abstract Class vs Interface Hook

**Combining Abstract Base + Interface Capability:**

```java
abstract class Report implements Notifier {
  public final void publish() { send(buildBody()); } // template method
  protected abstract String buildBody();
}
class CsvReport extends Report {
  @Override protected String buildBody() { return "id,name"; }
  @Override public void send(String m) { System.out.println(m); }
}
```

**Output:**

```text
new CsvReport().publish() -> id,name
```

### 7. Tip: Keep Interfaces Small

Follow Interface Segregation: prefer small, single-purpose interfaces (`@FunctionalInterface` when 1 abstract method) so lambdas work cleanly.

### 8. Common Mistakes

- ❌ Trying to declare mutable state (`int count;`) inside an `interface`.
- ❌ Forgetting `public` when implementing an interface method (interface methods are implicitly `public`).

### 9. Key Points

- ✅ Classes win over interface `default` methods on name conflicts.
- ✅ `private` interface methods share helper logic between `default` methods.
- ✅ Single-abstract-method interfaces power Java lambdas.

---

## Page 12 — Java Records & Compact Ctors

*Transparent Data Carriers, Compact Validation & Local Records (Java 16+)*

> [!TIP]
> Records are shallowly immutable: copy mutable List inputs inside a compact ctor!

### 1. What a record Generates Automatically

**1-Line Data Carrier + Generated API:**

```java
public record Point(int x, int y) {}
var p1 = new Point(3, 4);
var p2 = new Point(3, 4);
System.out.println(p1.x() + " | " + p1.equals(p2) + " | " + p1);
```

**Output:**

```text
3 | true | Point[x=3, y=4]
```

Compiler generates `final` class extending `java.lang.Record`, `private final` fields, canonical ctor, accessors `x()`/`y()` (not `getX()`), `equals`, `hashCode`, and `toString`.

### 2. Record Anatomy

- **final class:** No Subclass
- **private final:** Components
- **p.x():** Accessors
- **equals/hash:** toString()

### 3. Compact Constructor & Defensive Copies

**Compact Ctor (No Parameter List!):**

```java
public record Order(String id, List<String> items) {
  public Order { // runs before field assignment
    if (id == null || id.isBlank()) throw new IllegalArgumentException();
    items = List.copyOf(items); // reassigns parameter -> stored in this.items
  }
  public int count() { return items.size(); }
}
```

### 4. Local Records & Interfaces

**Inside a Method (Java 16+):**

```java
record Pair(String k, int v) {}
var top = Stream.of("a", "bb")
  .map(s -> new Pair(s, s.length()))
  .toList();
```

Records can `implements` interfaces and define static methods/fields.

### 5. Delegating Constructors & Wither Methods

**Overloaded Ctor + Immutable Update:**

```java
public record Money(long cents, String ccy) {
  public Money(long cents) { this(cents, "USD"); } // MUST call this(...)
  public Money withCents(long next) { return new Money(next, ccy); }
}
System.out.println(new Money(500).withCents(750));
```

**Output:**

```text
Money[cents=750, ccy=USD]
```

### 6. Record vs Regular Class

| Feature | Record | Class |
|---|---|---|
| Boilerplate | Zero | Manual/IDE |
| State | Immutable | Mutable/Imm |
| Extends | `Record` only | Any non-final |
| Use for | DTOs, Keys | Services, Entities |

### 7. Tip: DTOs & Map Keys

Use records for REST DTOs, config properties, multi-value method returns, and composite `Map` keys (`record Key(String org, long id) {}`).

### 8. Common Mistakes

- ❌ Trying to add mutable instance fields inside a `record` body (compile error!).
- ❌ Extending a class from a `record` (`record A()` `extends B` is illegal; `Record` is the parent).
- ❌ Using `this.items = ...` inside a compact ctor (assign the parameter `items`, not `this.items`!).

### 9. Key Points

- ✅ Records are implicitly `final` and state-complete (equals uses all components).
- ✅ Additional constructors MUST delegate via `this(...)` to the canonical ctor.
- ✅ Pair records with `sealed` interfaces & pattern matching for clean ADTs.

---

## Page 13 — Java Sealed Classes & Exhaustiveness

*Closed Type Hierarchies, permits, non-sealed & Compiler Checks (Java 17+)*

> [!TIP]
> Sealed interfaces + records form Algebraic Data Types with exhaustive switches!

### 1. Restricting Inheritance with sealed & permits

**Closed Sum Type (ADT) in Same File:**

```java
public sealed interface Payment permits Card, Cash, Wallet {}
public record Card(String last4, int cents) implements Payment {}
public record Cash(int cents) implements Payment {}
public final class Wallet implements Payment { /* ... */ }
```

When subtypes live in the **same** `.java` **file** (or nested inside the sealed type), the `permits` clause can be omitted!

### 2. Subtype Modifiers

```mermaid
flowchart TD
    P["sealed Shape"] --> C0["final Circle"]
    P --> C1["sealed Poly"]
    P --> C2["non-sealed Box"]
```

Every permitted direct subtype MUST declare `final`, `sealed`, or `non-sealed` (re-opens subtree).

### 3. Exhaustive Pattern Switch (Zero default Needed!)

**Compiler Proves All Cases Covered:**

```java
int fee(Payment p) {
  return switch (p) {
    case Card(var l4, var c) -> (int) (c * 0.02);
    case Cash(var c)         -> 0;
    case Wallet w            -> 10;
  }; // Adding Crypto to permits breaks compile until handled here!
}
```

**Output:**

```text
Exhaustive switch: missing subtype is a compile-time error!
```

### 4. Permitted Rules

- Must be in the **same module** (or same package if unnamed module).
- Records are implicitly `final`, so they satisfy the subtype rule cleanly.
- Java reflection exposes `Class.isSealed()` and `getPermittedSubclasses()`.

### 5. Re-Opening With non-sealed

**Open Subtree for Plugins:**

```java
public non-sealed class CustomPay
    implements Payment {
  // Any class can extend CustomPay,
  // while switch(Payment) stays closed!
}
```

### 6. Domain State Machine With Sealed + Records

**Illegal States Unrepresentable:**

```java
sealed interface OrderState permits Draft, Paid, Shipped {}
record Draft() implements OrderState {}
record Paid(String txId) implements OrderState {}
record Shipped(String tracking) implements OrderState {}
String msg(OrderState s) { return switch (s) { case Draft d -> "Edit";
  case Paid p -> "Tx " + p.txId(); case Shipped sh -> sh.tracking(); }; }
```

**Output:**

```text
Shipped ALWAYS has tracking; Draft NEVER carries a tracking number!
```

### 7. Tip: Model Result`<T>` ADTs

Model domain outcomes cleanly: `sealed interface` `Outcome<T> permits Ok, Err {}` so callers cannot forget error cases!

### 8. Common Mistakes

- ❌ Adding a careless `default -> ...` branch in a sealed `switch`, hiding future missing subtypes!
- ❌ Forgetting `final`/`sealed`/`non-sealed` on a direct subclass of a `sealed class`.

### 9. Key Points

- ✅ `sealed` controls WHO can extend/implement a type.
- ✅ Omitting `default` turns `switch` into a compile-time safety net.
- ✅ Great for AST nodes, payment states, API responses, and events.

---

## Page 14 — Java Rich Enums: Fields & Methods

*Type-Safe Singletons, Constructors, Abstract Methods & EnumMap*

> [!TIP]
> Java enums are full classes! Use EnumSet and EnumMap for ultra- fast bit/array lookups.

### 1. Enums With State, Private Constructors & Behavior

**Rich Domain Enum:**

```java
public enum Status {
  OPEN(200, true), CLOSED(410, false);
  private final int code;
  private final boolean active;
  Status(int code, boolean active) { this.code = code; this.active = active; }
  public int code() { return code; }
  public boolean isActive() { return active; }
}
System.out.println(Status.OPEN.code() + ":" + Status.OPEN.name());
```

**Output:**

```text
200:OPEN
```

### 2. Constant-Specific Methods

**Abstract Method per Constant:**

```java
enum Op {
  ADD {
    double apply(double a, double b) {
      return a + b;
    }
  };
  abstract double apply(
    double a, double b);
}
```

### 3. Built-In Enum API

| Method | Returns |
|---|---|
| `values()` | Array of all constants |
| `valueOf("OPEN")` | Constant (or throws IAE) |
| `name()` | Exact declared name |
| `ordinal()` | 0-based position |

### 4. EnumSet & EnumMap (High-Performance Collections)

**Bit-Vector Set & Array-Backed Map:**

```java
EnumSet<Status> live = EnumSet.of(Status.OPEN);
EnumSet<Status> all  = EnumSet.allOf(Status.class); // O(1) 64-bit mask!
EnumMap<Status, String> labels = new EnumMap<>(Status.class);
labels.put(Status.OPEN, "Accepting requests");
```

`EnumSet` uses a `long` bitset (for <= 64 constants) and `EnumMap` uses a flat array indexed by `ordinal()`—faster than `HashSet`/`HashMap`!

### 5. Cached Reverse Lookup Map & Enum Strategy

**O(1) Code -> Enum Lookup (Avoid Iterating values()):**

```java
private static final Map<Integer, Status> BY_CODE = Arrays.stream(values())
    .collect(Collectors.toUnmodifiableMap(Status::code, s -> s));
public static Optional<Status> fromCode(int c) { return Optional.ofNullable(BY_CODE.get(c)); }
```

**Output:**

```text
Status.fromCode(200) -> Optional[OPEN]
```

### 6. Lambda-Backed Enum Ops

**Clean Functional Strategy:**

```java
enum Calc {
  PLUS((a, b) -> a + b),
  MINUS((a, b) -> a - b);
  final IntBinaryOperator fn;
  Calc(IntBinaryOperator f) { fn = f; }
}
```

### 7. Tip: Safe Enum Switching

Switch directly on enum constants (`case OPEN -> 1`) without `Status.` prefix—the compiler checks exhaustiveness!

### 8. Common Mistakes

- ❌ Persisting `enum.ordinal()` to a database— reordering constants corrupts stored IDs!
- ❌ Calling `new` on an enum or declaring a `public` enum constructor (always implicitly `private`).

### 9. Key Points

- ✅ Compare enum values safely with `==` (each constant is a JVM singleton).
- ✅ Enums can `implements` interfaces (and work cleanly in `switch`).
- ✅ Enum `equals`, `hashCode`, and `Comparable` are `final`.

---

## Page 15 — Java Pattern Matching (21 LTS)

*instanceof Patterns, switch Type Patterns, when Guards & Record Patterns*

> [!TIP]
> Always put guarded when cases BEFORE unguarded catch-all type cases!

### 1. instanceof Pattern Variable

**Test + Cast + Bind in 1 Step:**

```java
if (obj instanceof String s
    && s.length() > 3) {
  System.out.println(s.toUpperCase());
}
// Flow-scoped after early return:
if (!(obj instanceof String s)) return;
```

### 2. Switch Type Patterns, case null & when Guards (Java 21)

**Type + Null + Guarded Patterns:**

```java
static String describe(Object obj) {
  return switch (obj) {
    case null -> "empty"; // prevents NPE!
    case Integer i when i > 0 -> "positive: " + i;
    case Integer i -> "non-positive: " + i;
    case String s  -> "text(" + s.length() + ")";
    default        -> "other";
  };
}
```

**Output:**

```text
describe(null) -> "empty" | describe(5) -> "positive: 5"
```

### 3. Nested Record Patterns (Java 21 Deconstruction)

**Destructure Nested Records Directly:**

```java
record Point(int x, int y) {}
record Box(Point topLeft, int size) {}
int area = switch (shape) {
  case Box(Point(var x, int y), int s) when x >= 0 -> s * s;
  case Box b -> 0;
  default -> -1;
};
```

You can even mix `var` and explicit types inside nested record patterns!

### 4. Deconstruction Flow

```mermaid
flowchart LR
    N0["Match Box"] --> N1["Extract — Point(x,y)"]
    N1 --> N2["Check — when x>=0"]
```

> [!NOTE]
> Java 22+ adds unnamed `_` (`case Box(Point(var x,` `_), _)`) to ignore unused components.

### 5. Sealed Hierarchy + Record Pattern Exhaustiveness

**Zero default + Guarded Edge Handling:**

```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}
double area(Shape s) { return switch (s) {
  case Circle(var r) when r <= 0 -> 0.0;  // guarded MUST come before Circle(var r)!
  case Circle(var r) -> Math.PI * r * r;
  case Rect(var w, var h) -> w * h; }; }
```

**Output:**

```text
area(new Rect(3, 4)) -> 12.0
```

### 6. Switch Label Ordering

1. `case null` (or `case null, default`)
2. Specific subtype / guarded `when`
3. Unguarded catch-all (`case Shape`)
4. `default` (if not sealed/enum)

### 7. Tip: Pattern Dominance

The compiler rejects unreachable cases! Specific subtypes and `when`-guarded cases MUST appear before unguarded supertypes.

### 8. Common Mistakes

- ❌ Using `||` with a pattern binding (`if (o` `instanceof String s || s.isEmpty())` — `s` isn't bound on RHS!).
- ❌ Forgetting `case null` when switching on nullable input (throws `NullPointerException` by default).

### 9. Key Points

- ✅ `case null, default -> ...` handles `null` and fallback together.
- ✅ Record patterns work in both `instanceof` and `switch`.
- ✅ Eliminates ugly manual `(Type) obj` casts across codebases.

---

## Page 16 — Java Inner & Anonymous Classes

*Static Nested, Non-Static Inner, Local & Anonymous Classes*

> [!TIP]
> Default to static nested classes! Non- static inner classes hold a hidden Outer.this ref.

### 1. Static Nested vs Inner

**Instantiation Difference:**

```java
class Outer {
  static class Node {}
  class Cursor {
    Outer parent() { return Outer.this; }
  }
}
var n = new Outer.Node();
var c = new Outer().new Cursor();
```

### 2. Anonymous Class vs Lambda

**Multi-Method Interface / Abstract:**

```java
var task = new TimerTask() {
  @Override public void run() {
    System.out.println(this); // TimerTask
  }
};
```

Inside anonymous class, `this` = the anonymous instance; in a lambda, `this` = enclosing class!

### 3. Effectively Final Capture

**Local Variable Rule:**

```java
int prefix = 10; // never reassigned
Runnable r = () -> {
  System.out.println(prefix);
};
// prefix++; -> COMPILE ERROR!
```

Captured locals must be `final` or **effectively final** (never mutated).

### 4. Practical Use: Encapsulated Iterator & Stateful Callback

**Anonymous Class With Instance Field vs Lambda:**

```java
var counter = new IntSupplier() {
  int calls = 0; // anonymous class CAN hold mutable instance state!
  @Override public int getAsInt() { return ++calls; }
};
System.out.println(counter.getAsInt() + ", " + counter.getAsInt());
```

**Output:**

```text
1, 2
```

### 5. Private Access Sharing

Since Java 11, nested classes and their enclosing class are **nestmates** (`Class.getNestMembers()`), sharing `private` members directly without synthetic bridge accessors!

### 6. Tip: Avoid Memory Leaks

A long-lived callback (or Thread) created as a non-static inner/anonymous class keeps `Outer` alive on the heap and blocks GC.

### 7. Common Mistakes

- ❌ Omitting `static` on a nested `Builder` or `Node` class out of habit.
- ❌ Using an anonymous class for a 1-method interface where a lambda is cleaner.

### 8. Key Points

- ✅ Prefer `static class` unless you genuinely need `Outer.this`.
- ✅ Anonymous classes CAN have instance state & implement multiple methods.
- ✅ Since Java 16, inner classes can also declare `static` members.

---

## Page 17 — Java Exceptions & try-with-resources

*Checked vs Unchecked, Multi-Catch, AutoCloseable & Cause Chaining*

> [!TIP]
> Always use try-with- resources for streams, JDBC connections, and files!

### 1. Throwable Hierarchy

```mermaid
flowchart TD
    P["Throwable"] --> C0["Error (Fatal)"]
    P --> C1["Exception (Chkd)"]
    P --> C2["RuntimeEx (Unchkd)"]
```

`Error` (`OutOfMemoryError`) shouldn't be caught. `RuntimeException` (`NPE`, `IAE`) is **unchecked**; other `Exception`s are **checked**.

### 2. try-with-resources & Suppressed Exceptions

**Deterministic AutoCloseable Cleanup (LIFO Order):**

```java
try (var in = Files.newBufferedReader(src);
    var out = Files.newBufferedWriter(dst)) {
  in.transferTo(out);
} catch (IOException | UncheckedIOException e) { // multi-catch
  throw new OrderSyncException("Copy failed", e);  // wrap & preserve cause!
} // out.close() runs BEFORE in.close(); close errors attach via getSuppressed()
```

### 3. Checked vs Unchecked

- **Checked**: recoverable caller conditions (`IOException`); must `catch` or `throws`.
- **Unchecked**: programming bugs or domain invariants (`IllegalArgumentException`, `IllegalStateException`).

### 4. Custom Domain Exception

**Preserve Cause Chain:**

```java
public class PaymentException
    extends RuntimeException {
  public PaymentException(
      String msg, Throwable cause) {
    super(msg, cause);
  }
}
```

### 5. finally Pitfalls

`finally` always runs (unless `System.exit()` or JVM crash).

> [!NOTE]
> Never `return` or `throw` inside `finally`—it silently **overwrites** the original exception!

### 6. Custom AutoCloseable Resource & Suppressed Proof

**Primary Exception Preserved + Close Error Attached:**

```java
class LockRes implements AutoCloseable {
  final String id; LockRes(String id) { this.id = id; }
  @Override public void close() { System.out.print("close:" + id + " "); }
}
try (var r1 = new LockRes("A"); var r2 = new LockRes("B")) { System.out.print("work "); }
```

**Output:**

```text
work close:B close:A   (strict reverse LIFO closing!)
```

### 7. Standard Exceptions Guide

| Exception | When to Throw |
|---|---|
| `IllegalArgumentEx` | Bad input arg |
| `IllegalStateEx` | Bad object state |
| `NullPointerEx` | `requireNonNull` |
| `UnsupportedOpEx` | Immutable call |

### 8. Tip: Specific Catches

Catch the most specific exception first. Use `Objects.requireNonNull(x, "msg")` at public method boundaries to fail fast.

### 9. Common Mistakes

- ❌ Empty `catch (Exception e) {}` swallowing errors silently!
- ❌ Logging AND rethrowing the same exception (creates duplicate noisy logs).
- ❌ Dropping root cause: `throw new` `AppEx(e.getMessage())` loses stack trace!

### 10. Key Points

- ✅ Java 9+ lets `try (existingFinalRes)` reuse an effectively final variable.
- ✅ Resources close in **reverse** declaration order.
- ✅ Multi-catch subtypes cannot share an inheritance relationship.

---

## Page 18 — Java Generics Core & Bounded Types

*Type Safety, Generic Methods, Bounded `<T extends>` & Type Erasure*

> [!TIP]
> Generics exist for compile-time type safety; at runtime types are erased to bounds!

### 1. Generic Classes, Methods & Multiple Bounds

**Generic Box & Bounded Utility Method:**

```java
public class Box<T> {
  private final T value;
  public Box(T value) { this.value = value; }
  public T value() { return value; }
}
// Class bound MUST appear before interface bounds:
public static <T extends Number & Comparable<T>> T max(T a, T b) {
  return a.compareTo(b) >= 0 ? a : b;
}
```

### 2. Type Erasure Pipeline

```mermaid
flowchart LR
    N0["List<String> — Compile Check"] --> N1["Type Erasure — Insert Casts"]
    N1 --> N2["Raw List — JVM Bytecode"]
```

`<T>` erases to `Object`; `<T extends Number>` erases to `Number`.

### 3. Diamond Operator `<>`

**Clean Inference:**

```java
Map<String, List<Integer>> m =
  new HashMap<>(); // inferred!
// Or even cleaner:
var m2 = new HashMap<String, Integer>();
```

### 4. What Type Erasure Forbids at Compile Time

| Illegal Code | Why It Fails | Clean Workaround |
|---|---|---|
| `new T()` | `T` is unknown at runtime | Pass `Supplier<T>` or `Class<T>` |
| `new T[10]` | Arrays know element type at runtime | Use `List<T>` or `IntFunction<T[]>` |
| `x instanceof List<String>` | Erased to raw `List` | Use `x instanceof List<?>` |
| `List<int>` | Generics need reference types | Use `List<Integer>` or `IntStream` |

### 5. Bounded Comparable Max & Recursive Type Bound

**Type-Safe Generic Method:**

```java
static <T extends Comparable<? super T>> Optional<T> findMax(List<T> xs) {
  if (xs.isEmpty()) return Optional.empty();
  T best = xs.getFirst();
  for (T x : xs) if (x.compareTo(best) > 0) best = x;
  return Optional.of(best);
}
```

**Output:**

```text
findMax(List.of(4, 9, 2)) -> Optional[9]
```

### 6. Type Token Pattern

**Runtime Safe Cast:**

```java
static <T> T cast(
    Object o, Class<T> type) {
  return type.cast(o);
}
```

Passes `String.class` to preserve `T` past erasure.

### 7. Tip: Type Tokens Class`<T>`

Need the runtime type inside generic code (like Jackson)? Accept a `Class<T> type` parameter: `mapper.readValue(json, type)`.

### 8. Common Mistakes

- ❌ Using **raw types** (`List items = new` `ArrayList();`)—bypasses type checks and risks `ClassCastException` later!
- ❌ Overloading `void f(List<String>)` and `void` `f(List<Integer>)` (same erasure -> compile error!).

### 9. Key Points

- ✅ Naming convention: `T` Type, `E` Element, `K` Key, `V` Value, `R` Return.
- ✅ Generics eliminate manual casts and catch mismatches at compile time.
- ✅ Bridge methods preserve polymorphism after erasure.

---

## Page 19 — Java Wildcards & PECS Rule

*Invariance, Upper/Lower Bounds & Producer-Extends Consumer-Super*

> [!TIP]
> PECS: Producer Extends (? extends T) to READ; Consumer Super (? super T) to WRITE!

### 1. Why Generics Are Invariant

**Arrays Covariant vs List Invariant:**

```java
// Compiles, fails at runtime:
Object[] arr = new String[2];
arr[0] = 42; // ArrayStoreException!
// Compile-time error (safer!):
// List<Number> ns = new ArrayList<Int>();
```

### 2. PECS Mnemonic Visual & Collections.copy

```mermaid
flowchart LR
    N0["Producer — <? extends T>"] --> N1["Transfer / Copy"]
    N1 --> N2["Consumer — <? super T>"]
```

**Real JDK Signature (Collections.copy):**

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
  for (int i = 0; i < src.size(); i++) dest.set(i, src.get(i));
}
```

### 3. Upper Bound: `<? extends T>`

**Read Numbers Safely:**

```java
double sum(List<? extends Number> xs) {
  double s = 0;
  for (Number n : xs) {
    s += n.doubleValue();
  }
  // xs.add(1); ERROR: maybe Double!
  return s;
}
```

### 4. Lower Bound: `<? super T>`

**Write Integers Safely:**

```java
void addInts(List<? super Integer> out) {
  out.add(10); // Integer/Number/Object
  out.add(20);
  Object first = out.get(0); // Object
}
```

### 5. Unbounded `<?>` vs Raw

| Type | Add? | Read |
|---|---|---|
| `List<?>` | Only `null` | `Object` |
| `List<Object>` | Any obj | `Object` |
| `List` (raw) | Unsafe! | `Object` |

Use `List<?>` when element type doesn't matter (`size`, `isEmpty`).

### 6. Real-World PECS in Standard JDK APIs

**addAll (Producer) & sort Comparator (Consumer):**

```java
List<Number> target = new ArrayList<>();
List<Integer> ints  = List.of(3, 1, 2);
target.addAll(ints); // Collection<? extends E> accepts List<Integer>!
List<String> names = new ArrayList<>(List.of("b", "a"));
names.sort(Comparator.comparingInt(Object::hashCode)); // Comparator<? super T>
```

**Output:**

```text
PECS makes List<Integer> & Comparator<Object> work seamlessly!
```

### 7. Wildcard Capture Helper

**Swap Elements in List<?>:**

```java
static void swap(List<?> xs, int i, int j) {
  swapT(xs, i, j); // captures ? as T
}
private static <T> void swapT(
    List<T> xs, int i, int j) {
  T tmp = xs.get(i);
  xs.set(i, xs.get(j));
  xs.set(j, tmp);
}
```

### 8. Tip: Never Return Wildcards

Use wildcards in **method parameters** for flexibility (`Iterable<? extends T>`), NOT in return types— returning `List<? extends Foo>` forces wildcards onto callers.

### 9. Common Mistakes

- ❌ Writing `List<Number>` as a parameter and wondering why `List<Integer>` fails to pass.
- ❌ Trying to `.add(item)` to a `List<? extends T>` (only `null` is allowed!).

### 10. Key Points

- ✅ Use `<? extends T>` when your method **reads** `T` items from a collection.
- ✅ Use `<? super T>` when your method **writes** `T` items into a collection.
- ✅ Use exact `<T>` when you both read AND write `T`.

---

## Page 20 — Java Optional<T> Clean Usage

*Explicit Absence for Return Types, Pipelines & Avoiding Anti-Patterns*

> [!TIP]
> Use orElseGet(fn) for lazy fallbacks— orElse(val) ALWAYS evaluates val!

### 1. Creating Optionals

**3 Factory Methods:**

```java
Optional<User> a = Optional.empty();
Optional<User> b = Optional.of(user);
// Note: Optional.of(null) throws NPE!
var c = Optional.ofNullable(maybeUser);
```

Use `of(x)` to fail fast on unexpected `null`; `ofNullable(x)` when `x` may be `null`.

### 2. Transforming & Unwrapping Pipelines

```mermaid
flowchart LR
    N0["findUser(id) — Optional<User>"] --> N1["map(User::email) — Optional<String>"]
    N1 --> N2["filter(!isBlank)"]
    N2 --> N3["orElse('none')"]
```

**Fluent Chaining (Zero null Checks):**

```java
String city = findUser(id)
  .flatMap(User::address)   // use flatMap when getter returns Optional!
  .map(Address::city)
  .filter(c -> !c.isBlank())
  .orElse("Unknown");
```

**Output:**

```text
Clean default without nested if (x != null)!
```

### 3. Choosing the Right Terminal Unwrap Method

| Method | When Empty | Notes |
|---|---|---|
| `orElse(val)` | Returns `val` | Evaluates `val` EAGERLY even if present! |
| `orElseGet(fn)` | Calls `fn.get()` | LAZY—use for DB/HTTP/new object fallbacks |
| `orElseThrow()` | Throws `NoSuchElementEx` | Preferred over `.get()` (Java 10+) |
| `orElseThrow(exFn)` | Throws custom exception | Great for REST 404 mapping |
| `ifPresentOrElse(a, b)` | Runs `b` Runnable | Side-effect handler (Java 9+) |
| `stream()` | 0-or-1 element Stream | `list.stream().flatMap(Optional::stream)` |

### 4. Where NOT to Use Optional

- **Class fields**: not `Serializable` & adds object wrapper overhead.
- **Method params**: use overloading or `@Nullable`.
- **Collections**: return `List.of()`, never `Optional<List<T>>`.

### 5. Optional.stream() & or()

**Filter Present in Stream:**

```java
var xs = List.of(
  Optional.of("A"), Optional.<String>empty());
var res = xs.stream()
  .flatMap(Optional::stream)
  .toList();
```

**Output:**

```text
[A]
```

### 6. Fallback Recovery With Optional.or() (Java 9+)

**Chain Cache -> DB -> Throw Cleanly:**

```java
User user = cache.findUser(id)
  .or(() -> db.findUser(id))             // lazy backup Optional!
  .orElseThrow(() -> new NotFoundException("Missing " + id));
```

### 7. Tip: Avoid Optional.get()

If you write `if (opt.isPresent()) return` `opt.get();`, you just rewrote `!= null`! Replace with `map(...).orElse(...)` or `orElseThrow()`.

### 8. Common Mistakes

- ❌ Writing `opt.orElse(create())` — `create()` STILL runs even when `opt` is full!
- ❌ Passing `null` into `Optional.of(val)` or returning `null` from a method typed `Optional<T>`.

### 9. Key Points

- ✅ `Optional` was designed specifically for **method** **return types** that may lack a result.
- ✅ Java 9+ `.or(() -> backupOpt)` recovers with another `Optional`.
- ✅ Java 11+ `opt.isEmpty()` reads cleaner than `!` `opt.isPresent()`.

---

## Page 21 — Java equals, hashCode & Ordering

*Object Equality Contract, Hash Key Safety, Comparable & Comparator*

> [!TIP]
> NEVER subtract ints in compare(): a - b overflows! Use Integer.compare(a, b).

### 1. The equals() & hashCode() Contract

**Canonical Override Pattern (Or Just Use a record!):**

```java
@Override public boolean equals(Object o) {
  if (this == o) return true;
  if (!(o instanceof User u)) return false; // null-safe + exact/subtype check
  return age == u.age && Objects.equals(email, u.email);
}
@Override public int hashCode() {
  return Objects.hash(age, email); // MUST use the exact same fields as equals!
}
```

Rule: If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` MUST be `true` (reverse isn't required—hash collisions are allowed).

### 2. 5 equals() Rules

1. **Reflexive**: `x.equals(x)`
2. **Symmetric**: `x.equals(y) == y.equals(x)`
3. **Transitive**: `x=y & y=z => x=z`
4. **Consistent**: stable if unchanged
5. **Null-safe**: `x.equals(null) == false`

### 3. Comparable`<T>` (Natural)

**Inside the Class Itself:**

```java
record Score(String name, int pts)
    implements Comparable<Score> {
  @Override
  public int compareTo(Score o) {
    return Integer.compare(pts, o.pts);
  }
}
```

### 4. Comparator`<T>` Fluent Composition (Java 8+)

**Multi-Field, Reversed & Null-Safe Ordering:**

```java
Comparator<Score> byRank = Comparator.comparingInt(Score::pts).reversed()
  .thenComparing(Score::name,
    Comparator.nullsLast(String::compareToIgnoreCase));
scores.sort(byRank);
```

Use primitive extractors `comparingInt`, `comparingLong`, `comparingDouble` to avoid autoboxing during sorts!

### 5. Safe Null & Array Helpers

- `Objects.equals(a, b)`: null-safe equality.
- `Objects.hash(f1, f2)`: allocates varargs array (use manual prime `31 * h` only in extreme hot paths).

### 6. Proof: Why Mutating HashSet/HashMap Keys Breaks Lookup

**Bucket Lost After Mutation:**

```java
var set = new HashSet<List<String>>();
var key = new ArrayList<>(List.of("A"));
set.add(key);         // stored in bucket for hash([A])
key.add("B");         // hash([A, B]) changes, but node stays in old bucket!
System.out.println(set.contains(key));
```

**Output:**

```text
false  (object is trapped in wrong hash bucket!)
```

### 7. Tip: TreeSet Consistency

`TreeSet` and `TreeMap` use `compareTo == 0` (NOT `equals`!) to check duplicate keys. Keep `compareTo` consistent with `equals` (careful with `BigDecimal`: `1.0` vs `1.00`).

### 8. Common Mistakes

- ❌ Overriding `equals` without overriding `hashCode` (`HashSet`/`HashMap` fail to find equal keys!).
- ❌ Mutating a field used in `hashCode` AFTER placing the object into a `HashMap`/`HashSet`.
- ❌ Writing `return a.id - b.id;` in a Comparator (integer overflow flips sign!).

### 9. Key Points

- ✅ `Comparable` = single natural order (`compareTo`); `Comparator` = external strategy (`compare`).
- ✅ Use `Objects.equals` & `Objects.hash`—or `record` to auto-generate both.
- ✅ Always prefer `Integer.compare` / `Comparator.comparing`.

---

## Page 22 — Java List Internals: Array vs Linked

*Collections Hierarchy, ArrayList Growth, LinkedList & ArrayDeque*

> [!TIP]
> Use ArrayList by default and ArrayDeque for queues or stacks— almost never LinkedList!

### 1. Collections Hierarchy

```mermaid
flowchart TD
    P["Iterable -> Collection"] --> C0["List"]
    P --> C1["Set"]
    P --> C2["Queue / Deque"]
```

`Map<K, V>` is a separate hierarchy (not a `Collection`), offering `keySet()`, `values()`, `entrySet()`.

### 2. ArrayList vs LinkedList Internals

- **ArrayList**: contiguous `Object[]` buffer (default capacity `10`). Grows by `1.5x` (`old + (old >> 1)`) via `Arrays.copyOf`. Great **CPU cache locality**!
- **LinkedList**: doubly-linked `Node<E>` objects (`prev`, `item`, `next`). High memory overhead (24+ extra bytes/ element) and pointer-chasing cache misses.

**Pre-Size ArrayList When Size Is Known:**

```java
List<String> items = new ArrayList<>(1_000); // avoids ~10 array reallocations!
```

### 3. Big-O Performance & Unmodifiable Lists

| Operation | ArrayList | LinkedList | ArrayDeque |
|---|---|---|---|
| `get(index)` | O(1) | O(n) | N/A |
| `add(end)` | O(1) amort. | O(1) | O(1) amort. |
| `add(0, elem)` / `pollFirst` | O(n) shift | O(1) | O(1) circular |
| `remove(index)` middle | O(n) shift | O(n) find+unlink | N/A |

### 4. Immutable List Factories

**Java 9/10+ Safe Lists:**

```java
var fixed = List.of("A", "B");
var copy = List.copyOf(mutable);
// fixed.add("C") -> UnsupportedOp
// List.of(null)  -> NullPointerEx
```

### 5. SubList Views, Safe Removal & Fail-Fast Iteration

**subList Shares Backing Storage + removeIf:**

```java
var xs = new ArrayList<>(List.of("a", "b", "c", "d"));
xs.subList(1, 3).clear();         // clears "b", "c" directly in xs!
xs.removeIf(s -> s.equals("d"));  // safe O(n) conditional remove
System.out.println(xs);
```

**Output:**

```text
[a]
```

### 6. Queue / Deque Operations

| Action | Throws Ex | Returns null |
|---|---|---|
| Insert | `add(e)` | `offer(e)` |
| Remove | `remove()` | `poll()` |
| Inspect | `element()` | `peek()` |

### 7. Tip: Use ArrayDeque

Need a FIFO Queue or LIFO Stack? Use `Deque<T>` `q = new ArrayDeque<>()`—faster and far less RAM than `LinkedList` or legacy `Stack`.

### 8. Common Mistakes

- ❌ Removing inside `for (var x : list)` -> throws `ConcurrentModification`! Use `removeIf()`.
- ❌ Calling `list.remove(1)` on `List<Integer>` expecting value `1` removed—it removes **index 1**! Use `Integer.valueOf(1)`.

### 9. Key Points

- ✅ `ArrayList` wins 99% of `List` workloads due to CPU cache locality.
- ✅ `List.of(...)` forbids `null` elements and structural changes.
- ✅ `removeIf(Predicate)` runs in O(n) single pass cleanly.

---

## Page 23 — Java Set, HashMap & Sequenced API

*Buckets, Collision Treeification, Map Methods & Java 21 Sequenced Ops*

> [!TIP]
> HashMap treeifies long collision chains into Red-Black Trees (O(log n)) at threshold 8!

### 1. HashMap Internals & Collision Resolution

```mermaid
flowchart LR
    N0["key.hashCode() — Spread Bits"] --> N1["idx = hash & (n-1) — Bucket Slot"]
    N1 --> N2["Node List (<8) — O(n) Chain"]
    N2 --> N3["Red-Black Tree — >= 8 & cap>=64"]
```

Default capacity `16`, load factor `0.75` (resizes `2x` at `12` entries). Since Java 8, buckets with `>= 8` collisions treeify to prevent HashDoS O(n^2) degradation.

### 2. Set Implementations

| Set | Order | Lookup |
|---|---|---|
| `HashSet` | None | O(1) |
| `LinkedHashSet` | Insertion | O(1) |
| `TreeSet` | Sorted | O(log n) |

`LinkedHashMap` also supports LRU eviction via `removeEldestEntry()`.

### 3. Modern Map Update Methods (Java 8+)

**Avoid Check-Then-Put Boilerplate:**

```java
Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent("java", k -> new ArrayList<>()).add("21");
Map<String, Integer> counts = new HashMap<>();
counts.merge("hits", 1, Integer::sum); // sets 1 if absent, else adds!
int n = counts.getOrDefault("misses", 0);
```

**Output:**

```text
groups={java=[21]}, counts={hits=1}, n=0
```

### 4. Java 21 Sequenced API

**Uniform First/Last/Reverse:**

```java
SequencedCollection<String> s =
  new LinkedHashSet<>(List.of("a","b"));
String first = s.getFirst();
String last  = s.getLast();
var rev = s.reversed(); // live view!
```

`SequencedMap` adds `firstEntry()`, `lastEntry()`, `putFirst()`.

### 5. NavigableMap / TreeMap Range Lookups

**Sorted Boundaries & Sub-Ranges:**

```java
NavigableMap<Integer, String> tiers = new TreeMap<>(Map.of(
  0, "Bronze", 100, "Silver", 500, "Gold"));
System.out.println(tiers.floorEntry(250).getValue() + " | " + tiers.subMap(0, 500));
```

**Output:**

```text
Silver | {0=Bronze, 100=Silver}
```

### 6. SequencedMap Operations

**Ordered LinkedHashMap:**

```java
SequencedMap<String, Int> m =
  new LinkedHashMap<>();
m.putLast("b", 2);
m.putFirst("a", 1);
System.out.println(m.firstEntry());
```

**Output:**

```text
a=1
```

### 7. Tip: Immutable Map.of()

Use `Map.of("k1", 1, "k2", 2)` (up to 10 pairs) or `Map.ofEntries(Map.entry("k", 1), ...)` for unlimited entries. Null keys/values throw NPE.

### 8. Common Mistakes

- ❌ Using `Map.of()` when values may be `null` (use `HashMap` or `unmodifiableMap`).
- ❌ Mutating keys inside a `HashMap` or `TreeSet` after insertion (breaks bucket/tree lookup!).

### 9. Key Points

- ✅ Java 21 `SequencedCollection` unifies `List`, `Deque`, `LinkedHashSet`, and `SortedSet`.
- ✅ `computeIfAbsent` & `merge` simplify grouping and word-counting maps.
- ✅ Pre-size maps cleanly via `HashMap.newHashMap(size)` (Java 19+!).

---

## Page 24 — Java Lambdas, :: & Functional API

*@FunctionalInterface, Target Typing, Method Refs & Composition*

> [!TIP]
> Use IntPredicate / ToIntFunction in hot loops to avoid autoboxing Integer objects!

### 1. Core java.util.function Interfaces

| Interface | Signature | Example Lambda |
|---|---|---|
| `Predicate<T>` | `T -> boolean` | `s -> !s.isBlank()` |
| `Function<T, R>` | `T -> R` | `String::length` |
| `Consumer<T>` | `T -> void` | `System.out::println` |
| `Supplier<T>` | `() -> T` | `ArrayList::new` |
| `UnaryOperator<T>` | `T -> T` | `String::strip` |
| `BiFunction<T, U, R>` | `(T, U) -> R` | `(a, b) -> a + "-" + b` |

### 2. Lambda Syntax & Rules

**Target-Typed Function:**

```java
(String s) -> s.length()
s -> s.trim().toLowerCase()
(a, b) -> { return a + b; }
```

A lambda implements any `@FunctionalInterface` (exact **1 abstract** method; `default`/`static` methods don't count).

### 3. The 4 Method Reference Forms (::)

| Kind | Method Ref | Equivalent Lambda |
|---|---|---|
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Bound instance | `logger::info` | `msg -> logger.info(msg)` |
| Unbound instance | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `User::new` | `name -> new User(name)` |

### 4. Composing Functions

**Predicate & Function Chaining:**

```java
Predicate<String> ok = s -> s != null;
var nonEmpty = ok.and(s -> !s.isEmpty());
Function<String, String> trim =
  String::strip;
var up = trim.andThen(String::toUpperCase);
System.out.println(up.apply(" hi "));
```

**Output:**

```text
HI
```

### 5. Primitive Functional Specializations (Zero Boxing Overhead)

| Primitive Interface | Signature | Replaces Boxed Form |
|---|---|---|
| `IntPredicate` / `LongPredicate` | `int -> boolean` | `Predicate<Integer>` |
| `ToIntFunction<T>` | `T -> int` | `Function<T, Integer>` |
| `IntUnaryOperator` | `int -> int` | `UnaryOperator<Integer>` |
| `IntConsumer` / `IntSupplier` | `int -> void` / `() -> int` | `Consumer` / `Supplier<Integer>` |

### 6. Wrapping Checked Exceptions

**Unchecked Lambda Adapter:**

```java
static String readUnchecked(Path p) {
  try { return Files.readString(p); }
  catch (IOException e) {
    throw new UncheckedIOException(e);
  }
}
```

### 7. Tip: Checked Exceptions

Standard functional interfaces don't declare checked exceptions. Extract a named helper method wrapping `IOException` into `UncheckedIOException`.

### 8. Common Mistakes

- ❌ Trying to mutate a local `int count = 0` inside a lambda (must be effectively final!).
- ❌ Using `Function<Integer, Integer>` in tight loops instead of `IntUnaryOperator`.

### 9. Key Points

- ✅ Lambdas use `invokedynamic`—no extra `.class` files generated per lambda.
- ✅ `f.compose(g)` runs `g` first; `f.andThen(g)` runs `f` first.
- ✅ `Predicate.not(String::isBlank)` (Java 11+) negates method refs cleanly.

---

## Page 25 — Java Streams Core: Lazy Pipelines

*Source -> Intermediate Lazy Ops -> Terminal Op, flatMap & IntStream*

> [!TIP]
> Streams do ZERO work until a terminal operation (toList, count, findFirst) runs!

### 1. map vs flatMap

**1-to-1 vs 1-to-N Flattening:**

```java
var rows = List.of(
  List.of(1, 2), List.of(3, 4));
var flat = rows.stream()
  .flatMap(List::stream)
  .toList(); // Java 16+ unmodifiable!
System.out.println(flat);
```

**Output:**

```text
[1, 2, 3, 4]
```

### 2. Key Intermediate & Terminal Ops

- **Filter/Slice**: `filter`, `distinct`, `limit(n)`, `skip(n)`, `takeWhile`, `dropWhile`.
- **Order/Reduce**: `sorted(cmp)`, `reduce(id, op)`, `min`/ `max`, `anyMatch`/`noneMatch`.
- **Java 16+**: `mapMulti` (push 0..N without inner streams) & `.toList()`.

### 3. Primitive Streams

**IntStream Zero Boxing:**

```java
var stats = IntStream.rangeClosed(1, 5)
  .filter(n -> n % 2 == 1)
  .summaryStatistics();
System.out.println(stats.getSum());
```

**Output:**

```text
9  (1 + 3 + 5)
```

Use `.mapToInt(...)` for `.sum()`, `.average()`, and `.boxed()` / `.mapToObj()` to switch back.

### 4. reduce(), takeWhile() & Short-Circuit Matching

**Ordered Slicing & Folding:**

```java
var nums = List.of(2, 4, 6, 1, 8);
var prefix = nums.stream().takeWhile(n -> n % 2 == 0).toList(); // stops at 1!
int product = List.of(2, 3, 4).stream().reduce(1, (a, b) -> a * b);
System.out.println(prefix + " | prod=" + product);
```

**Output:**

```text
[2, 4, 6] | prod=24
```

### 5. Java 16+ mapMulti

**Zero-Alloc 0..N Emit:**

```java
var out = Stream.of(1, 2)
  .<Integer>mapMulti((n, sink) -> {
    sink.accept(n);
    sink.accept(n * 10);
  }).toList(); // [1, 10, 2, 20]
```

### 6. Tip: Debugging With peek()

Insert `.peek(x -> log.debug("item={}", x))` between stages to inspect values flowing through, then remove it before prod.

### 7. Common Mistakes

- ❌ Reusing a `Stream` variable twice -> `IllegalStateException: stream already operated`.
- ❌ Mutating an external `List` inside `.forEach()` instead of returning a new collection cleanly.
- ❌ Calling `.parallelStream()` for blocking HTTP/DB I/O (starves `ForkJoinPool.commonPool()`!).

### 8. Key Points

- ✅ Streams do NOT mutate the underlying source collection.
- ✅ Prefer `stream.toList()` (Java 16+) for unmodifiable lists.
- ✅ Put `filter()` BEFORE `sorted()` or `map()` to shrink work early.

---

## Page 26 — Java Streams Collectors & Grouping

*toMap, groupingBy, partitioningBy, joining & teeing*

> [!TIP]
> Always pass a merge function (a, b) -> a to Collectors.toMap if keys might collide!

### 1. Collectors.toMap & Duplicate Key Merge

**Safe Map Building & Collision Merge:**

```java
Map<Long, User> byId = users.stream()
  .collect(Collectors.toMap(User::id, Function.identity())); // throws on dup key!
Map<String, Integer> roleTotals = users.stream().collect(
  Collectors.toMap(User::role, User::points, Integer::sum, TreeMap::new));
```

3rd arg merges duplicate keys (`(oldV, newV) -> newV`); 4th arg picks the `Map` implementation (e.g., `TreeMap`, `LinkedHashMap`).

### 2. joining & teeing

**Strings & Dual-Collector:**

```java
String csv = names.stream().collect(
  Collectors.joining(",", "[", "]"));
// Java 12+ teeing combines 2:
var avg = nums.stream().collect(
  Collectors.teeing(
    summingDouble(x->x), counting(),
    (sum, cnt) -> sum / cnt));
```

### 3. groupingBy & Downstream Collectors

**Multi-Level Aggregation:**

```java
Map<String, Long> countByDept = emps.stream()
  .collect(Collectors.groupingBy(Emp::dept, Collectors.counting()));
Map<String, List<String>> namesByDept = emps.stream()
  .collect(Collectors.groupingBy(Emp::dept,
    Collectors.mapping(Emp::name, Collectors.toList())));
```

**Output:**

```text
{ENG=12, OPS=4} and {ENG=[Ada, Lin], ...}
```

### 4. partitioningBy

**Fast Boolean Split:**

```java
Map<Boolean, List<Emp>> split =
  emps.stream().collect(
    Collectors.partitioningBy(
      e -> e.salary() > 100_000));
```

Always contains BOTH `true` and `false` keys (even if a list is empty).

### 5. summarizingInt & maxBy

**1-Pass Aggregate Stats:**

```java
var stats = emps.stream().collect(
  Collectors.summarizingInt(
    Emp::salary));
System.out.println(stats.getMax());
```

**Output:**

```text
count, sum, min, avg, max
```

### 6. filtering(), flatMapping() & collectingAndThen()

**Keep Empty Groups + Finalize Result:**

```java
Map<String, Set<String>> tagsByDept = emps.stream().collect(groupingBy(
  Emp::dept, flatMapping(e -> e.tags().stream(), toUnmodifiableSet())));
List<Emp> frozen = emps.stream().collect(
  collectingAndThen(toList(), Collections::unmodifiableList));
```

### 7. Tip: List Collectors Compared

| API | Mutable? | Nulls? |
|---|---|---|
| `stream.toList()` | No | Yes |
| `toUnmodifiableList()` | No | No |
| `Collectors.toList()` | Yes* | Yes |

### 8. Common Mistakes

- ❌ Using `groupingBy` when the classifier returns `null` -> throws `NullPointerException`!
- ❌ Using 2-arg `Collectors.toMap(k, v)` on real data with duplicate keys (`IllegalStateException`).

### 9. Key Points

- ✅ Use `Collectors.filtering` & `flatMapping` (Java 9+) inside `groupingBy` to keep empty groups.
- ✅ `toUnmodifiableMap` (Java 10+) guarantees read-only result maps.
- ✅ Static-import `Collectors.*` for clean, readable pipelines.

---

## Page 27 — Java Modern Date & Time API

*Immutable LocalDate, Instant, ZonedDateTime, Duration & Formatters*

> [!TIP]
> Store UTC Instant in databases and convert to ZonedDateTime only at UI boundaries!

### 1. Core java.time Types Matrix (Never Use java.util.Date!)

| Class | Stores | Time Zone? | Best Use Case |
|---|---|---|---|
| `LocalDate` | Date (`2026-12-13`) | No | Birthdays, invoices, holidays |
| `LocalTime` | Time (`14:30:00`) | No | Daily store opening hours |
| `LocalDateTime` | Date + Time | No | Local calendar events (no offset) |
| `Instant` | UTC Epoch nanos | UTC | Timestamps, logs, DB columns |
| `ZonedDateTime` | Date + Time + Zone | IANA Zone | User display across DST rules |
| `OffsetDateTime` | Date + Time + `+05:30` | Fixed Offset | ISO-8601 JSON/SQL payloads |

### 2. Timezone Boundary Flow

```mermaid
flowchart LR
    N0["UI Input — ZonedDateTime"] --> N1["DB / API — Instant (UTC)"]
    N1 --> N2["Render UI — withZoneSame"]
```

Every `java.time` object is **immutable** and **thread-** **safe**.

### 3. Fluent Immutable Math

**Always Capture Return Value:**

```java
var today = LocalDate.of(2026, 3, 15);
var next = today.plusWeeks(2)
  .withDayOfMonth(1);
System.out.println(next);
```

**Output:**

```text
2026-03-01
```

### 4. Duration vs Period

**Exact Time vs Calendar Dates:**

```java
var d = Duration.between(t1, t2);
var p = Period.between(d1, d2);
long mins = d.toMinutes();
int days = p.getDays();
```

**Output:**

```text
Duration=secs/ns; Period=Y/M/D
```

### 5. Thread-Safe Formatting

**DateTimeFormatter:**

```java
var fmt = DateTimeFormatter
  .ofPattern("dd MMM yyyy HH:mm");
String s = ldt.format(fmt);
var parsed = LocalDate.parse(
  "2026-05-01"); // ISO default
```

### 6. Converting Between Instant, ZonedDateTime & OffsetDateTime

**Timezone & Truncation Conversions:**

```java
Instant now = Instant.now().truncatedTo(ChronoUnit.SECONDS);
ZonedDateTime ny = now.atZone(ZoneId.of("America/New_York"));
ZonedDateTime tokyo = ny.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));
Instant backToUtc = tokyo.toInstant(); // exact same moment in time!
```

**Output:**

```text
atZone() attaches zone to UTC Instant; withZoneSameInstant() shifts wall clock
```

### 7. TemporalAdjusters Shortcuts

**Calendar Snapping:**

```java
var mon = today.with(
  TemporalAdjusters.next(
    DayOfWeek.MONDAY));
var end = today.with(
  TemporalAdjusters.lastDayOfMonth());
```

### 8. Tip: Inject Clock for Tests

Instead of calling `Instant.now()` directly inside services, inject `java.time.Clock` and pass `Clock.fixed(...)` in unit tests!

### 9. Common Mistakes

- ❌ Ignoring return value: `date.plusDays(1);` does nothing because `LocalDate` is immutable!
- ❌ Using `LocalDateTime.now()` on servers in different timezones instead of `Instant.now()`.
- ❌ Using `YYYY` (week-based year!) instead of `yyyy` in `ofPattern` (breaks late December dates!).

### 10. Key Points

- ✅ Months in `LocalDate.of(2026, 1, 1)` are **1-based** (`1=Jan`, or use `Month.JANUARY`).
- ✅ `DateTimeFormatter` is thread-safe (unlike legacy `SimpleDateFormat`).
- ✅ Use `ZoneId.of("America/New_York")` for DST-aware zones.

---

## Page 28 — Java NIO.2 File I/O: Path & Files

*Path Resolution, UTF-8 Quick Helpers, Streaming & Atomic Moves*

> [!TIP]
> Always wrap Files.lines() and Files.walk() in try-with- resources to close OS handles!

### 1. Path.of & Resolution

**Cross-Platform Paths (Java 11+):**

```java
Path base = Path.of("data", "logs");
Path file = base.resolve("app.log");
Path clean = file.normalize();
boolean exists = Files.exists(clean);
```

Prefer `Path` & `Files` over legacy `java.io.File`.

### 2. Quick Read/Write Strings & Large File Streaming

**Small Files (UTF-8 Default in Java 11+) vs Gigantic Files:**

```java
Files.writeString(file, "hello\n",
  StandardOpenOption.CREATE, StandardOpenOption.APPEND);
String text = Files.readString(file); // loads entire file into RAM!
try (Stream<String> lines = Files.lines(bigCsv)) { // lazy + MUST close!
  long errors = lines.filter(l -> l.contains("ERROR")).count();
}
```

### 3. Directory Walking & Find

**Find All .java Files:**

```java
try (var s = Files.find(root, 5,
    (p, attr) -> p.toString()
      .endsWith(".java"))) {
  s.forEach(System.out::println);
}
```

### 4. Copy, Move & Temp Files

**Safe File Operations:**

```java
Files.createDirectories(dir);
Path tmp = Files.createTempFile(
  "exp-", ".json");
Files.move(tmp, target,
  StandardCopyOption.REPLACE_EXISTING,
  StandardCopyOption.ATOMIC_MOVE);
```

### 5. Read/Write Flow

```mermaid
flowchart LR
    N0["Path.of() — Locate"] --> N1["Files.lines() — Stream UTF-8"]
    N1 --> N2["try-with-res — Close FD"]
```

Use `Files.newBufferedReader` / `newBufferedWriter` for explicit buffering & charsets.

### 6. Buffered Streams, transferTo & Path Traversal Guard

**Safe Root Check + Fast Binary Copy:**

```java
Path safe = base.resolve(userFile).normalize().toAbsolutePath();
if (!safe.startsWith(base.toAbsolutePath())) throw new SecurityException("Bad path");
try (var in = Files.newInputStream(src); var out = Files.newOutputStream(safe)) {
  in.transferTo(out); // Java 9+ efficient zero-boilerplate stream copy!
}
```

### 7. File Attributes & Metadata

- `Files.size(p)`: byte size.
- `Files.isRegularFile(p)` / `isDirectory(p)`.
- `Files.getLastModifiedTime(p)`.
- `Files.deleteIfExists(p)`: safe delete.

### 8. Tip: Path Traversal Check

Always normalize untrusted paths with `resolve(name)` + `normalize()` and verify `safe.startsWith(root)` so `../../etc` is blocked cleanly!

### 9. Common Mistakes

- ❌ Forgetting `try (var s = Files.lines(p))` -> leaks OS file descriptors until GC!
- ❌ Calling `Files.readAllLines()` on a 2GB log file -> `OutOfMemoryError`!
- ❌ Using `String.join("/", ...)` instead of `Path.of(...)` / `resolve()`.

### 10. Key Points

- ✅ `Files.readString` / `writeString` (Java 11+) default to `UTF_8`.
- ✅ `Files.createDirectories` creates missing parent dirs cleanly (unlike `createDirectory`).
- ✅ `Files.mismatch(p1, p2)` (Java 12+) finds first differing byte fast.

---

## Page 29 — Java JSON Serialization (Jackson)

*Mapping Records, ObjectMapper Config, TypeReference & Polymorphism*

> [!TIP]
> ObjectMapper is heavy to create and thread- safe once configured— reuse a singleton!

### 1. Zero-Boilerplate JSON With Java Records

**Serialize & Deserialize Records Directly:**

```java
public record UserDto(long id, @JsonProperty("full_name") String name,
    @JsonIgnore String secret) {}
ObjectMapper mapper = JsonMapper.builder()
    .addModule(new JavaTimeModule()) // for Instant/LocalDate
    .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS)
    .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
    .build();
String json = mapper.writeValueAsString(new UserDto(7, "Ada", "pw"));
```

**Output:**

```text
{"id":7,"full_name":"Ada"}
```

### 2. Essential Annotations

| Annotation | Effect |
|---|---|
| `@JsonProperty` | Rename JSON field |
| `@JsonIgnore` | Skip field |
| `@JsonInclude` | Omit `null` / empty |
| `@JsonFormat` | Date/number pattern |

### 3. Generic Lists: TypeReference

**Preserve Generic Type:**

```java
List<UserDto> users = mapper.readValue(
  jsonArray,
  new TypeReference<List<UserDto>>() {}
);
```

Anonymous subclass captures `List<UserDto>` despite type erasure!

### 4. Polymorphic JSON With Sealed Interfaces

**Type Discriminator Property:**

```java
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "kind")
@JsonSubTypes({
  @JsonSubTypes.Type(value = EmailEvent.class, name = "email"),
  @JsonSubTypes.Type(value = SmsEvent.class, name = "sms")
})
public sealed interface Event permits EmailEvent, SmsEvent {}
```

### 5. Dynamic JsonNode Tree & Jdk8Module (Optional)

**Safe Partial Extraction Without Full DTO:**

```java
JsonNode root = mapper.readTree("{\"user\":{\"id\":42,\"role\":\"ADMIN\"}}");
long id = root.path("user").path("id").asLong(-1); // missing nodes won't NPE!
String role = root.at("/user/role").asText("GUEST");
```

**Output:**

```text
id=42, role=ADMIN  (note: register Jdk8Module for Optional<T> fields)
```

### 6. Naming Strategies

**Auto camelCase <-> snake_case:**

```java
JsonMapper.builder()
  .propertyNamingStrategy(
    PropertyNamingStrategies
      .SNAKE_CASE)
  .build();
```

### 7. Tip: JsonNode Tree Parsing

Prefer `root.path("k")` over `root.get("k")`—`.path()` returns a safe `MissingNode` instead of `null`, preventing NPE chains.

### 8. Common Mistakes

- ❌ Instantiating `new ObjectMapper()` inside a loop or per HTTP request (slow reflection caching!).
- ❌ Forgetting `JavaTimeModule` -> `InvalidDefinition` error on `LocalDate` / `Instant`.
- ❌ Trying `mapper.readValue(json, List.class)` -> returns `List<LinkedHashMap>`, NOT `List<UserDto>`!

### 9. Key Points

- ✅ Jackson natively inspects record canonical constructors without needing a no-arg ctor!
- ✅ Disable `FAIL_ON_UNKNOWN_PROPERTIES` for forward-compatible APIs.
- ✅ Use `@JsonInclude(NON_NULL)` to keep JSON responses compact.

---

## Page 30 — Java Concurrency: Pools, Locks & volatile

*ExecutorService, synchronized Monitors, volatile JMM & Deadlocks*

> [!TIP]
> volatile guarantees visibility across threads, NOT atomicity for count++!

### 1. ExecutorService Thread Pools (Java 19+ AutoCloseable)

**Managed Pool Lifecycle:**

```java
try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
  Future<Integer> f = pool.submit(() -> 21 * 2);
  Integer ans = f.get(2, TimeUnit.SECONDS); // waits with timeout!
} // Java 19+: try-with-resources calls close() -> shutdown + awaitTermination!
```

Never spawn raw `new Thread(...).start()` per request in production; reuse bounded pools (or Virtual Threads in Java 21!).

### 2. Producer-Consumer Queue

```mermaid
flowchart LR
    N0["Producer — put(task)"] --> N1["BlockingQueue — Thread-Safe"]
    N1 --> N2["Worker Pool — take()"]
```

`ArrayBlockingQueue` & `LinkedBlockingQueue` synchronize & block safely.

### 3. synchronized Monitor Lock

**Mutual Exclusion + Visibility:**

```java
class SafeCounter {
  private final Object lock = new Object();
  private int n = 0;
  void inc() {
    synchronized (lock) { n++; }
  }
}
```

### 4. volatile & Java Memory Model

**Visibility Stop Flag:**

```java
private volatile boolean running = true;
void worker() {
  while (running) { step(); }
}
void stop() { running = false; }
```

`volatile` flushes CPU caches (`happens-before`), stopping stale reads.

### 5. Coordination & Deadlocks

- `CountDownLatch(n)`: wait until `n` tasks call `.countDown()`.
- `Semaphore(permits)`: cap concurrent access (e.g. max 5 DB calls).
- **Deadlock fix**: acquire multiple locks in a strict **global order**.

### 6. Deadlock Anatomy vs Consistent Lock-Ordering Fix

**Avoid Circular Lock Wait (Order by Account ID):**

```java
void transfer(Account from, Account to, int amt) {
  Account first  = (from.id() < to.id()) ? from : to;
  Account second = (from.id() < to.id()) ? to : from;
  synchronized (first) { synchronized (second) { /* move amt safely! */ } }
}
```

### 7. Scheduled & Named Pools

**Periodic Tasks:**

```java
var sched = Executors
  .newScheduledThreadPool(1);
sched.scheduleAtFixedRate(
  job, 0, 10, TimeUnit.SECONDS);
```

### 8. Tip: Name Your Threads

Pass a `ThreadFactory` via `Thread.ofPlatform().name("io-", 0).factory()` so thread dumps and logs stay debuggable.

### 9. Common Mistakes

- ❌ Calling `thread.run()` instead of `thread.start()` (runs synchronously on caller thread!).
- ❌ Marking `volatile int count` and doing `count++` (3 ops: read-add-write -> lost updates!).
- ❌ Synchronizing on a `String` literal or boxed `Integer` (shared JVM pool lock!).

### 10. Key Points

- ✅ `synchronized` is reentrant (same thread can enter nested blocks on the same lock).
- ✅ Prefer `private final Object lock` over `synchronized (this)`.
- ✅ Use `Callable<T>` when tasks return a value or throw checked exceptions.

---

## Page 31 — Java CompletableFuture Async Pipelines

*Non-Blocking Composition, allOf/anyOf, Timeouts & Error Recovery*

> [!TIP]
> Never block the shared commonPool with I/O— pass a dedicated Executor!

### 1. Async Pipeline: supplyAsync -> thenCompose -> thenApply

```mermaid
flowchart LR
    N0["supplyAsync — Fetch ID"] --> N1["thenCompose — FlatMap User"]
    N1 --> N2["thenApply — Format DTO"]
    N2 --> N3["exceptionally — Fallback"]
```

**Chaining Non-Blocking Dependent Stages:**

```java
CompletableFuture<String> pipe = CompletableFuture
  .supplyAsync(() -> fetchUserId(), ioPool)
  .thenCompose(id -> fetchUserAsync(id)) // flatMap: avoids CF<CF<User>>!
  .thenApply(User::email)
  .orTimeout(2, TimeUnit.SECONDS)        // Java 9+: TimeoutException
  .exceptionally(ex -> "guest@app.io");  // recover on error or timeout
```

### 2. Key Stage Methods

| Method | Purpose |
|---|---|
| `thenApply` | Map value (`T -> R`) |
| `thenCompose` | Chain async (`T -> CF<R>`) |
| `thenAccept` | Consume (`T -> void`) |
| `thenCombine` | Join 2 futures `(A, B)->C` |
| `handle` | Handle `(val, ex)` both |

### 3. Fan-Out / Fan-In With allOf & Custom Executor

**Run Parallel Queries & Join Cleanly:**

```java
var f1 = CompletableFuture.supplyAsync(() -> loadProfile(id), ioPool);
var f2 = CompletableFuture.supplyAsync(() -> loadOrders(id), ioPool);
var combined = f1.thenCombine(f2, Dashboard::new);
CompletableFuture.allOf(f1, f2).join(); // waits for all; unchecked exception
```

**Output:**

```text
Both HTTP/DB calls overlap concurrently!
```

### 4. join() vs get()

- `join()`: throws unchecked `CompletionException` (clean in streams).
- `get()`: throws checked `InterruptedException`, `ExecutionException`.
- `completeOnTimeout(def, t, u)`: returns default instead of failing.

### 5. Racing With anyOf & Constants

**Fastest Mirror Wins:**

```java
var fast = CompletableFuture.anyOf(
  fetchMirrorA(), fetchMirrorB());
var cached = CompletableFuture
  .completedFuture("cached-val");
```

### 6. Unified Recovery With handle((val, ex) -> ...)

**Inspect Both Success Value & Failure:**

```java
CompletableFuture<String> res = callService()
  .completeOnTimeout("fallback", 500, TimeUnit.MILLISECONDS)
  .handle((val, ex) -> ex != null ? "err: " + ex.getMessage() : val.toUpperCase());
```

**Output:**

```text
handle() ALWAYS runs whether upstream succeeded or failed!
```

### 7. Tip: *Async Suffix Choice

`thenApply(fn)` runs on the completing thread (or caller if already done); `thenApplyAsync(fn, pool)` guarantees execution on `pool`.

### 8. Common Mistakes

- ❌ Using `thenApply` on an async method and creating nested `CF<CF<T>>` instead of `thenCompose`.
- ❌ Calling `.get()` inside a pipeline stage instead of composing asynchronously.
- ❌ Omitting `ioPool` on `supplyAsync`, exhausting `commonPool`.

### 9. Key Points

- ✅ `allOf` returns `CompletableFuture<Void>`; read child results via `.join()` afterward.
- ✅ `anyOf` completes as soon as the **first** future finishes.
- ✅ Java 21 Virtual Threads often simplify blocking fan-out code even further!

---

## Page 32 — Java Virtual Threads & Structured API

*Project Loom M:N Scheduling, Pinning Rules & StructuredTaskScope (Java 21+)*

> [!TIP]
> NEVER pool Virtual Threads! Spawn 1 per task via VirtualThreadPerTask.

### 1. How Virtual Threads Scale Blocking I/O (Java 21 LTS)

```mermaid
flowchart TB
    VT["Millions of Virtual Threads (JVM Heap Continuations, ~few KB)"] -->|mount / unmount on I/O| CP["Carrier Platform Threads (ForkJoinPool = CPU Cores, 1:1 OS)"]
```

When a Virtual Thread hits blocking I/O (`HttpClient`, JDBC, `Socket`, `sleep`), the JVM **unmounts** its stack frame to the Heap and frees the OS carrier thread immediately!

### 2. Creating Virtual Threads

**Task-Per-Request Executor:**

```java
try (var exec = Executors
    .newVirtualThreadPerTaskExecutor()) {
  exec.submit(() -> callApi());
}
// Or single virtual thread:
Thread.ofVirtual().start(() -> work());
```

### 3. Pinning & ScopedValue

- **Java 21 Pinning**: `synchronized` around blocking I/ O pins the carrier thread -> use `ReentrantLock`! (Fixed in Java 24 JEP 491).
- **ScopedValue** (21+ preview / 25 final): immutable, bounded alternative to `ThreadLocal`.

### 4. Structured Concurrency (Preview 21-24 / Java 25)

**Fail-Fast Sibling Cancellation (Zero Orphaned Threads!):**

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
  Subtask<User> u   = scope.fork(() -> fetchUser(id));
  Subtask<Order> ord = scope.fork(() -> fetchOrders(id));
  scope.join().throwIfFailed(); // cancels sibling immediately if either fails!
  return new Profile(u.get(), ord.get());
}
```

### 5. Platform Threads vs Virtual Threads Comparison

| Property | Platform Thread | Virtual Thread (Java 21+) |
|---|---|---|
| OS Mapping | 1:1 kernel OS thread | M:N JVM-scheduled on carrier pool |
| Stack Memory | ~1 MB reserved upfront | Resizable heap chunks (~few KB) |
| Creation Cost | Slow (~1 ms OS syscall) | Ultra-cheap (~microseconds) |
| Scale Ceiling | Thousands (OOM / thrashing) | Millions of concurrent I/O tasks |

### 6. ScopedValue Context

**Immutable Thread Context:**

```java
static final ScopedValue<String> UID
  = ScopedValue.newInstance();
ScopedValue.where(UID, "u-42").run(() -> {
  log(UID.get()); // auto-unbound on exit!
});
```

### 7. Tip: I/O vs CPU Bound

Virtual Threads skyrocket **I/O-bound** concurrency (DB, REST, gRPC), NOT CPU-bound math (still bounded by CPU cores).

### 8. Common Mistakes

- ❌ Limiting Virtual Threads inside a `newFixedThreadPool(10)` (defeats 1M-thread scaling!).
- ❌ Storing huge `byte[]` caches inside `ThreadLocal` per virtual thread (OOM across 100k threads!).

### 9. Key Points

- ✅ Virtual Threads are ALWAYS daemon threads; join or `try-with-resources` before exit.
- ✅ Limit concurrency on downstream DBs using a `Semaphore`, NOT thread pool size.
- ✅ Keep simple synchronous style while getting async-grade throughput.

---

## Page 33 — Java Atomics, ConcurrentHashMap & Locks

*Lock-Free CAS, LongAdder, ConcurrentHashMap & ReentrantLock*

> [!TIP]
> Use ConcurrentHashMap compute() for atomic map updates—never get() then put()!

### 1. Lock-Free CAS & LongAdder

**Compare-And-Swap Atomics:**

```java
var cnt = new AtomicInteger(0);
int next = cnt.incrementAndGet();
boolean ok = cnt.compareAndSet(1, 5);
// Under heavy contention:
var hits = new LongAdder();
hits.increment(); // striped cells!
```

**Output:**

```text
next=1, ok=true, cnt=5
```

### 2. ConcurrentHashMap Thread-Safe Operations

**Per-Bucket Locking & Atomic Compute:**

```java
ConcurrentHashMap<String, LongAdder> metrics = new ConcurrentHashMap<>();
metrics.computeIfAbsent(route, k -> new LongAdder()).increment();
ConcurrentHashMap<String, Integer> stock = new ConcurrentHashMap<>();
stock.compute("SKU-1", (k, v) -> (v == null ? 0 : v) + 1); // atomic per bin!
```

Reads (`get`) are mostly lock-free `volatile` reads; writes lock only the single bucket head! Null keys/values are forbidden.

### 3. ReentrantLock & tryLock

**Timed & Unlock-Safe Pattern:**

```java
if (lock.tryLock(
    50, TimeUnit.MILLISECONDS)) {
  try { updateState(); }
  finally { lock.unlock(); }
}
```

Supports `Condition`, fairness, and avoids Java 21 virtual-thread pinning.

### 4. Choosing the Right Concurrency Primitive

| Need | Best Tool | Why |
|---|---|---|
| High-throughput counter | `LongAdder` | Splits contention across CPU cells |
| Single flag / ref swap | `AtomicReference<T>` | Lock-free CAS `compareAndSet` |
| Shared key-value cache | `ConcurrentHashMap` | Bin-level CAS + `computeIfAbsent` |
| Read-heavy cache (95% read) | `StampedLock` / `ReadWriteLock` | Concurrent readers, optimistic reads |
| Timed / interruptible lock | `ReentrantLock` | `tryLock(timeout)` prevents deadlocks |

### 5. StampedLock Optimistic Read Pattern

**Lock-Free Fast Path With Write Validation:**

```java
long stamp = stampedLock.tryOptimisticRead();
int curX = this.x, curY = this.y;
if (!stampedLock.validate(stamp)) { // did a writer interleave?
  stamp = stampedLock.readLock();   // fallback to real shared read lock
  try { curX = this.x; curY = this.y; } finally { stampedLock.unlockRead(stamp); }
}
```

### 6. AtomicReference Update

**Lock-Free State Swap:**

```java
var ref = new AtomicReference<>(
  new Config(1));
ref.updateAndGet(
  c -> new Config(c.ver() + 1));
```

### 7. Tip: Avoid Long compute()

Never run slow network/DB calls inside `computeIfAbsent()`—it holds the bucket lock and can stall other keys in that bin!

### 8. Common Mistakes

- ❌ Forgetting `try { ... } finally {` `lock.unlock(); }` -> leaks lock forever on exceptions!
- ❌ Doing `if (!map.containsKey(k)) map.put(k, v)` on `ConcurrentHashMap` (non-atomic race condition!).

### 9. Key Points

- ✅ Use `ConcurrentHashMap` over legacy `synchronizedMap` or `Hashtable`.
- ✅ `CopyOnWriteArrayList` fits tiny listener lists that rarely mutate.
- ✅ CAS spins CPU on heavy contention—switch to `LongAdder` for metrics.

---

## Page 34 — Java Built-In HttpClient (HTTP/2)

*HTTP/2 Client, Synchronous GET/POST, Timeouts & Async Pipelines (Java 11+)*

> [!TIP]
> Create ONE shared HttpClient instance per app to reuse its HTTP/2 connection pool!

### 1. Configuring HttpClient

**Reusable Immutable Client:**

```java
HttpClient client = HttpClient
  .newBuilder()
  .version(HttpClient.Version.HTTP_2)
  .connectTimeout(Duration.ofSeconds(5))
  .followRedirects(Redirect.NORMAL)
  .build();
```

Thread-safe, supports HTTP/2 multiplexing & WebSockets out of the box.

### 2. GET & POST JSON Requests (Sync)

**Request Builder + BodyHandlers / BodyPublishers:**

```java
var req = HttpRequest.newBuilder(URI.create("https://api.example.com/items"))
  .timeout(Duration.ofSeconds(10))
  .header("Content-Type", "application/json")
  .POST(HttpRequest.BodyPublishers.ofString("{\"name\":\"book\"}"))
  .build();
HttpResponse<String> res = client.send(req, HttpResponse.BodyHandlers.ofString());
if (res.statusCode() >= 400) throw new RuntimeException("HTTP " + res.statusCode());
```

### 3. Non-Blocking Async Requests (sendAsync)

```mermaid
flowchart LR
    N0["HttpRequest"] --> N1["client.sendAsync()"]
    N1 --> N2["CF<HttpResponse>"]
    N2 --> N3["thenApply(body)"]
```

**Parallel Async Fetch:**

```java
CompletableFuture<String> bodyFuture = client
  .sendAsync(req, HttpResponse.BodyHandlers.ofString())
  .thenApply(HttpResponse::body);
// Pair with Virtual Threads + sync client.send() for ultra-clean code!
```

### 4. BodyHandlers Options

| Handler | Use Case |
|---|---|
| `ofString()` | JSON / text APIs |
| `ofFile(path)` | Download to disk |
| `ofInputStream()` | Stream large payload |
| `discarding()` | Ignore body (HEAD) |

### 5. Parallel Fan-Out & Parsing JSON Body With Jackson

**Fetch Multiple Endpoints Concurrently:**

```java
var futures = urls.stream()
  .map(u -> HttpRequest.newBuilder(URI.create(u)).GET().build())
  .map(r -> client.sendAsync(r, BodyHandlers.ofString()).thenApply(HttpResponse::body))
  .toList();
List<String> payloads = futures.stream().map(CompletableFuture::join).toList();
```

### 6. Auth & WebSocket Builder

**Bearer Header & WebSocket:**

```java
.header("Authorization",
        "Bearer " + token)
// Built-in WebSocket support:
client.newWebSocketBuilder()
  .buildAsync(wsUri, listener);
```

### 7. Tip: Always Check Status

`HttpClient` does NOT throw on HTTP 404 or 500! Always inspect `res.statusCode()` before parsing the response body.

### 8. Common Mistakes

- ❌ Calling `HttpClient.newHttpClient()` inside every request (leaks selector threads & sockets—note Java 21 adds `client.close()` if scoped!).
- ❌ Omitting `.timeout(...)` on `HttpRequest`, allowing stalled servers to hang callers indefinitely.

### 9. Key Points

- ✅ Zero external dependencies needed for modern HTTP/1.1 & HTTP/2 calls.
- ✅ `connectTimeout` caps TCP handshake; `request.timeout` caps total exchange.
- ✅ Use `BodyHandlers.ofInputStream()` (and close it!) for huge downloads.

---

## Page 35 — Java Reflection, Annotations & Proxies

*Runtime Metadata, Custom @interface, Dynamic Proxies & Cost Tradeoffs*

> [!TIP]
> Annotations are passive metadata; frameworks (Spring/Jackson) read them via Reflection or APT.

### 1. Custom Annotations

**Declare & Apply:**

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Timed {
  String unit() default "ms";
}
// Usage: @Timed(unit = "ns")
```

### 2. Runtime Inspection With Reflection

**Read Annotations & Invoke Methods Dynamically:**

```java
Class<?> cls = OrderService.class;
for (Method m : cls.getDeclaredMethods()) {
  if (m.isAnnotationPresent(Timed.class)) {
    System.out.println(m.getName() + " -> " + m.getAnnotation(Timed.class).unit());
  } // cache Method lookups rather than scanning on every request!
}
```

**Output:**

```text
saveOrder -> ms
```

Use `getDeclaredFields()` + `f.setAccessible(true)` cautiously—JPMS modules block deep reflection into JDK internals.

### 3. Dynamic Proxies (How AOP & @Transactional Work)

```mermaid
flowchart LR
    N0["Caller"] --> N1["JDK Proxy — InvocationHandler"]
    N1 --> N2["Before/After — Advice"]
    N2 --> N3["Real Target — method.invoke"]
```

**JDK Interface Proxy:**

```java
Store proxy = (Store) Proxy.newProxyInstance(Store.class.getClassLoader(),
  new Class<?>[]{Store.class}, (p, method, args) -> {
    long t0 = System.nanoTime();
    try { return method.invoke(realStore, args); }
    finally { log(method.getName(), System.nanoTime() - t0); }
  });
```

### 4. Modern Alternatives

- **MethodHandles**: faster, typed, JIT-friendly invoke API.
- **APT / Annotation Processors**: generate code at compile time (zero runtime cost!).
- **Record reflection**: `cls.isRecord()` & `getRecordComponents()`.

### 5. MethodHandles: Fast Typed Runtime Invocation (Java 7+)

**Lookup + invokeExact (JIT Inlines Like Direct Call!):**

```java
var lookup = MethodHandles.lookup();
MethodType mt = MethodType.methodType(int.class); // returns int, 0 args
MethodHandle len = lookup.findVirtual(String.class, "length", mt);
int n = (int) len.invokeExact("hello");
```

**Output:**

```text
5
```

### 6. @Retention Policies

| Policy | Kept In |
|---|---|
| `SOURCE` | Source only (`@Override`) |
| `CLASS` | `.class` file (default) |
| `RUNTIME` | JVM Reflection / AOP |

### 7. Tip: Cache Class Metadata

`getDeclaredMethods()` allocates fresh arrays on every call. Reflect once at startup and cache `Method` / `MethodHandle` lookups.

### 8. Common Mistakes

- ❌ Forgetting `@Retention(RUNTIME)` on custom annotations (default `CLASS` is invisible at runtime!).
- ❌ Using `Proxy.newProxyInstance` on a concrete class (JDK proxies require an **interface**; classes need bytecode proxies).

### 9. Key Points

- ✅ `Reflection` bypasses compile-time safety—use for frameworks/tests, not regular business logic.
- ✅ Self-calls (`this.helper()`) inside a proxied bean bypass the proxy!
- ✅ GraalVM Native Image prefers compile-time generation over reflection.

---

## Page 36 — Java JVM Memory & G1 / ZGC Collectors

*Heap Generations, Metaspace, Escape Analysis & Garbage Collection*

> [!TIP]
> Enable HeapDumpOnOOM in prod so OutOfMemoryError crashes save a snapshot!

### 1. JVM Runtime Memory Architecture

```mermaid
flowchart LR
    subgraph Heap["JVM Heap (-Xms / -Xmx) -- Objects & Arrays"]
        Y["Young Gen (Minor GC): Eden + S0 / S1"]
        O["Old / Tenured Gen: Long-lived Objects"]
    end
    S["Thread Stacks (-Xss): Frames, Primitives, Refs"]
    M["Native Metaspace & JIT: Class Metadata, Code Cache"]
```

**Weak Generational Hypothesis**: most objects die young in **Eden**. Survivors copy between `S0`/`S1`, then promote to **Old Gen**.

### 2. Escape Analysis & GC Roots

- **GC Roots**: stack local vars, active threads, `static` fields, JNI refs.
- **Escape Analysis**: JIT eliminates heap allocation (scalar replacement) if an object never escapes a method!

### 3. Garbage Collector Comparison (Java 21 / 25 LTS)

| Collector | Pause Goal | Best For | Flag |
|---|---|---|---|
| `G1GC` (Default) | Balanced (~10-100ms) | General server apps (4GB-64GB) | `-XX:+UseG1GC` |
| `ZGC` (Gen.) | Sub-millisecond (`<1ms`) | Low-latency APIs, huge heaps | `-XX:+UseZGC -XX:+ZGenerational` |
| `Shenandoah` | Sub-millisecond | Low-latency OpenJDK builds | `-XX:+UseShenandoahGC` |
| `ParallelGC` | High throughput | Batch jobs (pauses OK) | `-XX:+UseParallelGC` |

### 4. Essential JVM Flags

**Terminal — Production Flags:**

```bash
java -Xms2g -Xmx2g \
  -XX:+UseZGC -XX:+ZGenerational \
  -XX:MaxMetaspaceSize=512m \
  -XX:+HeapDumpOnOutOfMemoryError \
  -jar app.jar
```

In containers, JVM reads cgroup RAM limits (`MaxRAMPercentage=75.0`).

### 5. JVM Diagnostic & Profiling Toolkit (Built Into JDK)

| Tool / Flag | Command Example | What It Inspects |
|---|---|---|
| `jcmd` | `jcmd <pid> GC.heap_info` | Heap stats, thread dumps, VM flags |
| `jfr` | `jcmd <pid> JFR.start duration=60s` | Low-overhead (<1%) prod profiler |
| `jmap` | `jmap -histo:live <pid>` | Live object counts & retained bytes |
| `jstat` | `jstat -gcutil <pid> 1000` | Eden/Old usage & GC pause times |

### 6. GC Logging Flag

**Terminal — Unified GC Logging:**

```bash
java -Xlog:gc*:file=gc.log \
  -jar service.jar
```

Analyze `.hprof` heap dumps cleanly in Eclipse MAT or VisualVM.

### 7. Tip: Memory Leaks in Java

GC can't free **reachable** garbage! Top leak sources: unbounded static `Map` caches, unclosed streams/ listeners, and `ThreadLocal.remove()` omissions.

### 8. Common Mistakes

- ❌ Calling `System.gc()` in application code (triggers costly Full GC pause and isn't guaranteed).
- ❌ Setting `-Xmx` larger than container memory without leaving headroom for Metaspace, Stacks & OS (Linux OOM-killer!).

### 9. Key Points

- ✅ Java 8+ replaced fixed `PermGen` with native-memory **Metaspace**.
- ✅ Generational ZGC is default in ZGC on Java 23/25 (sub-ms pauses even on TB heaps).
- ✅ Inspect live memory via `jcmd <pid> GC.heap_info` or JDK Flight Recorder (`jfr`).

---

## Page 37 — Java JPMS Modules & Build Packaging

*module-info.java, Strong Encapsulation, Build Lifecycles & jlink*

> [!TIP]
> Run mvn dependency:tree (or ./ gradlew dependencies) to hunt down version conflicts!

### 1. Java Platform Module System (module-info.java)

**Explicit Dependencies & Package Visibility (Java 9+):**

```java
module com.acme.orders {
  requires java.net.http;             // compile + runtime dependency
  requires transitive com.acme.model; // re-exports model to callers
  exports com.acme.orders.api;        // public API packages only
  opens com.acme.orders.dto to com.fasterxml.jackson.databind; // reflection!
}
```

Non-exported packages are **strongly encapsulated**—even `public` classes inside them cannot be accessed externally!

### 2. Classpath vs Modulepath

- **Classpath** (`-cp`): flat JAR bag; allows split packages & accidental conflicts.
- **Modulepath** (`-p`): fails fast at startup on missing deps or duplicate packages.

> [!NOTE]
> Legacy `--add-opens java.base/java.lang=ALL-` `UNNAMED` opens JDK internals when old libs reflect.

### 3. Maven / Gradle Packaging Lifecycle

```mermaid
flowchart LR
    N0["validate"] --> N1["compile"]
    N1 --> N2["test"]
    N2 --> N3["package — (JAR / Fat JAR)"]
    N3 --> N4["verify / install"]
```

| Artifact Type | Built With | Runtime Requirement |
|---|---|---|
| Thin JAR | `mvn package` | Needs `-cp` with dependency JARs |
| Fat / Uber JAR | Spring Boot / `maven-shade` | `java -jar app.jar` (all deps inside) |
| `jlink` Runtime | `jlink --add-modules ...` | Tiny custom JVM image (~40MB vs ~300MB!) |

### 4. Dependency Scopes

| Maven / Gradle | When Loaded |
|---|---|
| `compile` / `impl` | Compile + Run |
| `runtime` / `rtOnly` | Run only (JDBC) |
| `test` / `testImpl` | Tests only |
| `provided` / `compOnly` | Compile only |

### 5. ServiceLoader Decoupling With JPMS (uses / provides)

**Plugin Discovery Without Hard Compile Coupling:**

```java
// In provider module-info.java:  provides com.api.Pay with com.stripe.StripePay;
// In consumer module-info.java:  uses com.api.Pay;
ServiceLoader<Pay> providers = ServiceLoader.load(Pay.class); // discovers at runtime!
```

### 6. Module CLI Inspection

**Terminal — Analyze Module Graph:**

```bash
$ java --list-modules
$ jdeps -s app.jar
$ jlink --add-modules java.base \
    --output mini-jre
```

### 7. Tip: Reproducible JARs

Lock plugin & dependency versions cleanly and inspect fat JAR entrypoints with `jar tf app.jar` or `META-INF/MANIFEST.MF`.

### 8. Common Mistakes

- ❌ Splitting the same package (`com.acme.util`) across two modules (illegal split package!).
- ❌ Forgetting `opens` in `module-info.java` when Jackson/Hibernate reflects on private fields.

### 9. Key Points

- ✅ Standard apps without `module-info.java` still run smoothly on the **unnamed module**.
- ✅ `jdeps` analyzes which JDK modules your JAR needs before running `jlink`.
- ✅ `jpackage` bundles a `jlink` runtime into native `.exe`/`.dmg`/`.deb` installers.

---

## Page 38 — Java Testing: JUnit 5, AssertJ & Mockito

*Parameterized Tests, Fluent Assertions, Mocking & Test Pyramid*

> [!TIP]
> Mock external I/O boundaries (HTTP, DB, Clock), NEVER simple Records or Value Objects!

### 1. JUnit 5 Lifecycle & Parameterized Tests

**Clean AAA (Arrange-Act-Assert) + @ParameterizedTest:**

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
  @Mock PaymentClient payments; @InjectMocks OrderService svc;
  @ParameterizedTest @CsvSource({"100, 10", "250, 25"})
  void calculatesFee(int cents, int expected) {
    when(payments.rate()).thenReturn(0.10);
    assertThat(svc.fee(cents)).isEqualTo(expected);
    verify(payments, times(1)).rate();
  }
}
```

### 2. Testing Pyramid

```mermaid
flowchart TB
    L0["E2E / Contract Tests (Few)"]
    L0 --> L1["Integration (@SpringBootTest / TC)"]
    L1 --> L2["Fast Unit Tests (Many, JUnit 5)"]
```

Use **Testcontainers** for real PostgreSQL/Kafka integration tests in Docker.

### 3. Fluent AssertJ Assertions (Way Better Than assertEquals!)

**Readable Chains & Exception Testing:**

```java
assertThat(users).hasSize(2)
  .extracting(User::name)
  .containsExactly("Ada", "Lin");
assertThatThrownBy(() -> svc.charge(-5))
  .isInstanceOf(IllegalArgumentException.class)
  .hasMessageContaining("positive");
```

### 4. Mockito Essentials

- `when(m.get(1)).thenReturn(v)`: stub return.
- `doThrow(ex).when(m).save(any())`: stub `void` method.
- `verify(m, never()).delete(any())`: assert NOT called.
- `@Captor ArgumentCaptor<T>`: inspect passed object.

### 5. @TempDir File Tests & ArgumentCaptor Verification

**Auto-Cleaned Temp Dir + Inspect Mock Arguments:**

```java
@Test void writesReport(@TempDir Path dir) throws IOException {
  Path out = exporter.write(dir, "data");
  assertThat(out).hasContent("data");
  var cap = ArgumentCaptor.forClass(AuditEvent.class);
  verify(audit).emit(cap.capture()); assertThat(cap.getValue().ok()).isTrue();
}
```

### 6. Test Doubles Cheat Sheet

| Double | Role |
|---|---|
| Stub | Canned return values |
| Mock | Verifies calls made |
| Fake | In-memory working impl |
| Spy | Wraps real object |

### 7. Tip: Use @Nested & Names

Group edge cases with `@Nested` inner test classes and `@DisplayName("returns 404 when missing")` for living documentation.

### 8. Common Mistakes

- ❌ Mixing raw values and `any()` matchers (`call(1,` `any())` throws invalid matcher error! Use `eq(1),` `any()`).
- ❌ Verifying every private implementation call instead of observable behavior (brittle tests!).

### 9. Key Points

- ✅ JUnit 5 creates a **fresh test class instance** per `@Test` method by default.
- ✅ `@BeforeEach` / `@AfterEach` run around every test; `@BeforeAll` is `static`.
- ✅ AssertJ gives clear failure diffs (`expected: [A]` `but was: [B]`).

---

## Page 39 — Java Spring Boot 3: DI, Web & Records

*IoC Container, Constructor Injection, REST DTOs & ProblemDetail*

> [!TIP]
> Prefer constructor injection with private final fields—never @Autowired field injection!

### 1. Layered Architecture

```mermaid
flowchart TB
    L0["HTTP / JSON Request"]
    L0 --> L1["@RestController (Web)"]
    L1 --> L2["@Service (Business Logic)"]
    L2 --> L3["@Repository (DB Access)"]
```

Spring IoC manages singleton Beans (`@Service`, `@Repository`, `@Component`).

### 2. Controller + Constructor DI + Records

**Spring Boot 3 Clean Endpoint:**

```java
@RestController @RequestMapping("/api/users")
public class UserController {
  private final UserService svc; // single ctor: @Autowired is automatic!
  public UserController(UserService svc) { this.svc = svc; }
  @PostMapping
  public ResponseEntity<UserRes> create(@Valid @RequestBody CreateUserReq req) {
    return ResponseEntity.status(201).body(svc.register(req));
  }
}
public record CreateUserReq(@NotBlank String name, @Email String email) {}
```

### 3. Global Errors (ProblemDetail) & Config Records

**RFC 7807 ProblemDetail & Immutable Config:**

```java
@RestControllerAdvice
public class GlobalErrors {
  @ExceptionHandler(UserNotFoundException.class)
  ProblemDetail notFound(UserNotFoundException ex) {
    return ProblemDetail.forStatusAndDetail(
      HttpStatus.NOT_FOUND, ex.getMessage());
  }
}
@ConfigurationProperties("app.mail")
public record MailProps(String host, int port) {} // binds application.yml!
```

### 4. Boot 3.2+ Virtual Threads

**application.properties:**

```java
spring.threads.virtual.enabled=true
server.port=8080
spring.jpa.open-in-view=false
```

One property enables Virtual Threads for Tomcat & `@Async`!

### 5. @Configuration @Bean Factories & Actuator Health

**Explicit Bean Wiring & Profiles:**

```java
@Configuration
public class HttpConfig {
  @Bean @Profile("!test")
  public Clock systemClock() { return Clock.systemUTC(); }
}
// Spring Boot Actuator exposes /actuator/health & /actuator/metrics!
```

### 6. Fast @WebMvcTest Slice

**Test Web Layer Alone:**

```java
@WebMvcTest(UserController.class)
class WebTest {
  @Autowired MockMvc mvc;
  @MockitoBean UserService svc;
}
```

### 7. Tip: Slice Tests

Use `@WebMvcTest` for fast controller tests with `MockMvc` instead of booting the entire app with `@SpringBootTest` every time.

### 8. Common Mistakes

- ❌ Using `@Autowired` on fields (hides dependencies, blocks `final`, harder to unit-test!).
- ❌ Storing mutable per-request state in a singleton `@Service` field (data race!).
- ❌ Leaving `open-in-view=true` (holds DB connections open during JSON view rendering!).

### 9. Key Points

- ✅ Spring Boot 3 requires **Java 17+** (Java 21 recommended for Virtual Threads).
- ✅ Expose `record` DTOs at API edges—never leak JPA `@Entity` classes as JSON!
- ✅ Bean Validation (`@Valid`, `@NotBlank`) validates request DTOs automatically.

---

## Page 40 — Java JDBC, JPA & N+1 Query Pitfalls

*PreparedStatement, Entity States, Fixing N+1 & @Transactional Rules*

> [!TIP]
> Turn on SQL logging in dev and watch query counts—1 list query + N child queries = N+1 bug!

### 1. Safe JDBC / JdbcClient

**Parameterized Query (Zero SQLi):**

```java
var user = jdbcClient.sql(
    "SELECT id, name FROM users"
  + " WHERE id = :id")
  .param("id", userId)
  .query(UserRow.class)
  .optional();
```

Never concatenate variables into SQL strings!

### 2. JPA Entity Lifecycle & The N+1 Query Problem

```mermaid
flowchart LR
    N0["new Order() — Transient"] --> N1["em.persist() — Managed (DirtyChk)"]
    N1 --> N2["tx.commit() — SQL Flush"]
    N2 --> N3["tx.close() — Detached"]
```

**N+1 Bug vs JOIN FETCH / @EntityGraph Fix:**

```java
// BAD: loads 50 Orders (1 query), then o.getItems() fires 50 extra SQL queries!
// FIX: Fetch parent + lazy child collection in 1 SQL JOIN:
@Query("SELECT DISTINCT o FROM Order o JOIN FETCH o.items WHERE o.status = :st")
List<Order> findWithItems(@Param("st") String status);
```

### 3. DTO / Record Projections

**Fast Read-Only Query:**

```java
public interface OrderSummary {
  Long getId(); BigDecimal getTotal();
}
// Or JPQL constructor to record:
// SELECT new com.app.Row(o.id, o.total)
```

Avoids loading full entities & dirty-checking overhead for read views.

### 4. @Transactional Proxy Rules & Pitfalls

| Scenario | Behavior | Fix |
|---|---|---|
| `this.innerTxMethod()` | Bypasses Spring proxy -> NO transaction! | Move method to another `@Service` bean |
| Checked exception thrown | Does NOT roll back by default! | Add `rollbackFor = Exception.class` |
| Read-only service query | Skips Hibernate dirty-checking flush | Use `@Transactional(readOnly = true)` |
| Slow HTTP call inside `@Transactional` | Exhausts HikariCP DB pool! | Fetch HTTP data BEFORE opening transaction |

### 5. Optimistic Locking (@Version)

**Prevent Lost Updates:**

```java
@Entity class Inventory {
  @Id Long id;
  int qty;
  @Version long version;
}
```

Throws `OptimisticLockException` if row changed concurrently.

### 6. HikariCP Pool Sizing & JDBC Batch Inserts

**Batching + Pool Settings (application.properties):**

```java
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.datasource.hikari.maximum-pool-size=16
```

Small pools (`~10-20` conns) beat huge pools (`200+`) by avoiding DB lock contention & context switching!

### 7. Tip: Pagination + JOIN FETCH

Hibernate warns `firstResult/maxResults` (in-memory pagination!) if you `JOIN FETCH` a collection with `Pageable`. Paginate IDs first or use `@BatchSize`!

### 8. Common Mistakes

- ❌ Using `FetchType.EAGER` on `@OneToMany` (still fires N+1 or massive Cartesian joins everywhere!).
- ❌ Putting Lombok `@Data` or `equals`/`hashCode` using lazy fields on `@Entity` classes.

### 9. Key Points

- ✅ Keep `@ManyToOne` & `@OneToOne` `LAZY` explicitly (JPA defaults them to `EAGER`!).
- ✅ Use `JdbcClient` / jOOQ when writing complex analytical SQL or batch inserts.
- ✅ Manage schema migrations deterministically with **Flyway** or **Liquibase**.

---

## Page 41 — Java Modern Design Patterns

*Builder, Lambda Strategy, Sealed Factory, Decorator & Enum Singleton*

> [!TIP]
> Replace single-method Strategy/Command boilerplate classes with lambdas and method refs!

### 1. Strategy Pattern: Lambdas + Map Dispatch

**Zero Subclass Boilerplate:**

```java
enum Tier { STANDARD, VIP }
Map<Tier, IntUnaryOperator> pricing = Map.of(
  Tier.STANDARD, cents -> cents,
  Tier.VIP,      cents -> (int) (cents * 0.85)
);
int due = pricing.get(Tier.VIP).applyAsInt(1000);
```

**Output:**

```text
850
```

Functional interfaces turn classic Strategy, Command, and Template Method patterns into concise data-driven maps or callbacks!

### 2. Enum Singleton (Best)

**Serialization & Reflection Safe:**

```java
public enum AppClock {
  INSTANCE;
  public Instant now() {
    return Instant.now();
  }
}
```

JVM guarantees 1 instance without double-checked locking bugs.

### 3. Fluent Builder + Validation

**Readable Optional Params:**

```java
var req = HttpRequest.newBuilder()
  .uri(uri)
  .timeout(Duration.ofSeconds(3))
  .GET()
  .build(); // validates state
```

### 4. Sealed Static Factory

**Named Creators:**

```java
sealed interface Result<T> {
  static <T> Result<T> ok(T v) {
    return new Ok<>(v);
  }
  record Ok<T>(T v)
    implements Result<T> {}
}
```

### 5. Functional Decorator

**Compose Behavior via andThen:**

```java
UnaryOperator<String> trim =
  String::strip;
UnaryOperator<String> lower =
  String::toLowerCase;
var pipe = trim.andThen(lower);
```

### 6. Classic GoF vs Idiomatic Modern Java Patterns

| Pattern | Classic Heavyweight | Modern Java 21 Idiom |
|---|---|---|
| Strategy / Command | Interface + N classes | `Function` / Lambda + `Map` |
| Value Object / DTO | POJO + getters + equals | `record` + compact ctor |
| Visitor / AST | Double-dispatch boilerplate | `sealed interface` + pattern `switch` |
| Singleton | Private ctor + volatile DCL | `enum INSTANCE` (or Spring `@Bean`) |

### 7. Observer via Consumers

**Lightweight Pub-Sub:**

```java
List<Consumer<String>> hooks =
  new CopyOnWriteArrayList<>();
hooks.add(System.out::println);
hooks.forEach(h -> h.accept("UP"));
```

### 8. Tip: Prefer Records First

Only write a Builder when a class has `4+` parameters or optional fields. For `2-3` required fields, a `record` constructor is simpler and cleaner.

### 9. Common Mistakes

- ❌ Over-engineering `AbstractFactoryImpl` hierarchies when a `Function` or `sealed interface` suffices.
- ❌ Writing non-`volatile` double-checked locking Singletons (broken memory visibility!).

### 10. Key Points

- ✅ Builder validates cross-field invariants inside `.build()`.
- ✅ JDK uses Decorator everywhere (`BufferedReader(new FileReader(...))`).
- ✅ Static factory methods (`Optional.of`, `List.of`) clarify intent better than `new`.

---

## Page 42 — Java Top 10 Bugs & Mastery

*Production Gotchas, Bug Prevention & Modern Java 21/25 Readiness Checklist*

> [!TIP]
> Master immutability, Optional, Streams, Virtual Threads, and clean error handling!

### 1. Top 10 Java Production Bugs & How to Prevent Them

| # | Classic Bug / Trap | Root Cause | Modern Fix |
|---|---|---|---|
| 1 | `str1 == str2` / `Integer == Integer` | Compares references, not values | Always use `.equals()` or `Objects.equals` |
| 2 | `NullPointerException` chains | Calling methods on nullable refs | Fail fast (`requireNonNull`), return `Optional` |
| 3 | `ConcurrentModificationException` | Removing from `List` in `for-` `each` | Use `list.removeIf(...)` or `Iterator.remove()` |
| 4 | Missing `hashCode()` with `equals()` | Breaks `HashMap`/`HashSet` lookup | Use `record` or `Objects.hash(...)` |
| 5 | Mutable key in `HashMap` | `hashCode` changes post- insert | Only use immutable keys (`String`, `record`) |
| 6 | Unclosed streams / DB connections | Leaks file descriptors & pool slots | Always use `try-with-resources` |
| 7 | `opt.orElse(expensiveCall())` | `orElse` evaluates eagerly | Use lazy `opt.orElseGet(() -> ...)` |
| 8 | Swallowed exceptions / lost cause | `catch (Exception e) {}` | Log once or wrap `new AppEx(msg, e)` |
| 9 | `volatile count++` data race | Read-modify-write isn't atomic | Use `AtomicInteger` / `LongAdder` |
| 10 | `synchronized` + I/O on Virtual Threads | Pins carrier threads (Java 21) | Use `ReentrantLock` or upgrade to 24+ |

### 2. Mastery Roadmap

- **1. Core:** JVM & Types
- **2. OOP:** Records/Seal
- **3. Data:** Streams/Time
- **4. Async:** Virt Threads
- **5. Perf:** G1/ZGC/SQL
- **6. Ship:** JUnit/Boot 3

Build 2 real services using Records, `HttpClient`, Virtual Threads, JUnit 5, and PostgreSQL.

### 3. Core & OOP Checklist

- ✅ Use `record` + compact ctors for immutable DTOs.
- ✅ Combine `sealed interface` + pattern `switch` (no `default`).
- ✅ Apply `try-with-resources` to every `AutoCloseable`.
- ✅ Use `BigDecimal` / `long` cents for money, never `double`.

### 4. Streams & Concurrency Checklist

- ✅ Write `stream.toList()` & `Collectors.groupingBy` cleanly.
- ✅ Prefer `java.time.Instant` in UTC for backend timestamps.
- ✅ Never pool Virtual Threads; bound downstream calls with `Semaphore`.
- ✅ Reuse 1 `ObjectMapper` & 1 `HttpClient` across the app.

### 5. Testing & Prod Checklist

- ✅ Test domain invariants with JUnit 5 + AssertJ + Testcontainers.
- ✅ Use constructor injection (`private final`), never field `@Autowired`.
- ✅ Eliminate JPA N+1 queries with `JOIN FETCH` & record projections.
- ✅ Enable `HeapDumpOnOutOfMemoryError` (`-XX:+...`) in prod.

---
