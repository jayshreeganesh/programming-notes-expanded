# C# Notes - Expanded Edition

> **Modern C# 12/13 & .NET 8/9: LINQ, Async, Records, Span, Minimal APIs & EF Core**  
> Source PDF: [`CSharp_Notes_Expanded.pdf`](../CSharp_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** C#, .NET 8, .NET 9, LINQ, async await, Records, Span, EF Core, ASP.NET, xUnit

## Table of Contents

- [Page 1 — C# & .NET Architecture](#page-1--c--net-architecture)
- [Page 2 — dotnet CLI & .csproj Setup](#page-2--dotnet-cli--csproj-setup)
- [Page 3 — Top-Level, Namespaces & Usings](#page-3--top-level-namespaces--usings)
- [Page 4 — Value Types vs Reference Types](#page-4--value-types-vs-reference-types)
- [Page 5 — Strings, Raw Literals & StringBuilder](#page-5--strings-raw-literals--stringbuilder)
- [Page 6 — Operators (??, ??=, is, as) & Loops](#page-6--operators---is-as--loops)
- [Page 7 — C# Methods & Parameters](#page-7--c-methods--parameters)
- [Page 8 — C# Classes, Properties & Ctors](#page-8--c-classes-properties--ctors)
- [Page 9 — C# Inheritance & Polymorphism](#page-9--c-inheritance--polymorphism)
- [Page 10 — C# Interfaces & Explicit Impl](#page-10--c-interfaces--explicit-impl)
- [Page 11 — C# Records & Record Structs](#page-11--c-records--record-structs)
- [Page 12 — C# Pattern Matching](#page-12--c-pattern-matching)
- [Page 13 — C# Nullable Reference Types](#page-13--c-nullable-reference-types)
- [Page 14 — C# Exceptions & Guard Helpers](#page-14--c-exceptions--guard-helpers)
- [Page 15 — C# Generics & Generic Math](#page-15--c-generics--generic-math)
- [Page 16 — C# Delegates, Lambdas & Events](#page-16--c-delegates-lambdas--events)
- [Page 17 — C# LINQ Part 1: Core Pipelines](#page-17--c-linq-part-1-core-pipelines)
- [Page 18 — C# LINQ Part 2: Grouping & Traps](#page-18--c-linq-part-2-grouping--traps)
- [Page 19 — C# Collections & Frozen Types](#page-19--c-collections--frozen-types)
- [Page 20 — C# Extensions & Collection Expr](#page-20--c-extensions--collection-expr)
- [Page 21 — C# Value Tuples & Deconstruction](#page-21--c-value-tuples--deconstruction)
- [Page 22 — C# Index (^) & Range (..)](#page-22--c-index---range-)
- [Page 23 — C# IDisposable & using](#page-23--c-idisposable--using)
- [Page 24 — C# Span<T> & Zero-Allocation](#page-24--c-spant--zero-allocation)
- [Page 25 — C# async & await Internals](#page-25--c-async--await-internals)
- [Page 26 — C# Parallel Tasks & Channels](#page-26--c-parallel-tasks--channels)
- [Page 27 — C# File I/O & System.Text.Json](#page-27--c-file-io--systemtextjson)
- [Page 28 — C# Date, TimeProvider & Regex](#page-28--c-date-timeprovider--regex)
- [Page 29 — C# Dependency Injection](#page-29--c-dependency-injection)
- [Page 30 — C# Minimal APIs & TypedResults](#page-30--c-minimal-apis--typedresults)
- [Page 31 — C# Middleware & ExceptionHandler](#page-31--c-middleware--exceptionhandler)
- [Page 32 — C# Entity Framework Core 8/9](#page-32--c-entity-framework-core-89)
- [Page 33 — C# EF Core Perf & Migrations](#page-33--c-ef-core-perf--migrations)
- [Page 34 — C# Config & IOptions<T>](#page-34--c-config--ioptionst)
- [Page 35 — C# Logging & OpenTelemetry](#page-35--c-logging--opentelemetry)
- [Page 36 — C# Testing: xUnit & NSubstitute](#page-36--c-testing-xunit--nsubstitute)
- [Page 37 — C# Memory, GC & Native AOT](#page-37--c-memory-gc--native-aot)
- [Page 38 — C# Thread-Safe Concurrency](#page-38--c-thread-safe-concurrency)
- [Page 39 — C# Result Pattern vs Exceptions](#page-39--c-result-pattern-vs-exceptions)
- [Page 40 — C# Architecture Patterns](#page-40--c-architecture-patterns)
- [Page 41 — C# Attributes & Source Gens](#page-41--c-attributes--source-gens)
- [Page 42 — C# Top 10 Gotchas & Mastery](#page-42--c-top-10-gotchas--mastery)

---

## Page 1 — C# & .NET Architecture

*From C# Source Code to Native Machine Execution in .NET 8/9*

### 1. Compilation & Execution Pipeline (JIT vs Native AOT)

```mermaid
flowchart LR
    N0["C# 12/13 — (.cs source)"] --> N1["Roslyn — (IL + Meta)"]
    N1 --> N2["CLR Runtime — (Verify + Load)"]
    N2 --> N3["RyuJIT / AOT — (x64 / ARM64)"]
    N3 --> N4["OS Kernel — (Win/Linux/Mac)"]
```

**Roslyn** compiles `.cs` files into **IL** (Intermediate Language) + metadata inside `.dll` assemblies. At runtime, **CoreCLR** uses **RyuJIT** (Tiered JIT + Dynamic PGO in .NET 8/9) to emit native machine code -- or **Native AOT** compiles ahead-of-time into a standalone binary with zero JIT.

**Terminal — Inspect Local SDKs & Runtimes:**

```bash
$ dotnet --info          # Shows active SDK, OS RID (win-x64 / linux-x64) & installed runtimes
$ dotnet --list-sdks     # Verify .NET 8 (LTS) / .NET 9 (STS) SDK availability
```

### 2. Core .NET Building Blocks

```mermaid
flowchart TB
    L0["App Code (C# 12/13, Minimal API, EF Core)"]
    L0 --> L1["BCL (Collections, LINQ, System.Text.Json)"]
    L1 --> L2["CoreCLR (GC, ThreadPool, Type Loader, JIT)"]
    L2 --> L3["PAL (Windows / Linux / macOS / Containers)"]
```

- **CTS** (Common Type System) unifies value & ref types.
- **Assembly** is the deployment unit (`.dll` + manifest).
- **GC** manages heap memory automatically across Gen 0/1/2.
- **STS vs LTS**: .NET 8 is **LTS (3 yrs)**; .NET 9 is **STS (24 mo)**.

### 3. RyuJIT vs Native AOT Trade-offs

| Feature | CoreCLR + RyuJIT | Native AOT |
|---|---|---|
| Startup time | Fast (Tier 0 JIT) | **Instant (<10 ms)** |
| Peak throughput | **Highest (Dynamic PGO)** | High (Static PGO) |
| Memory / disk | Runtime + IL DLLs | **Tiny single binary** |
| Reflection | Full dynamic emit | **Restricted / SourceGen** |
| Best for | Web APIs, heavy services | CLI, Serverless, edge |

> [!NOTE]
> **Tiered PGO** in .NET 8/9 profiles hot loops at runtime and re-JITs them for **10-30% faster** throughput with zero code changes.

### 4. Target Framework Monikers (TFMs)

- **net8.0:** LTS Cross-Plat
- **net9.0:** STS Latest Perf
- **net9.0-ios:** MAUI Mobile
- **netstandard2.0:** Legacy Share

**Multi-Targeting in .csproj:**

```csharp
<TargetFrameworks>net8.0;net9.0</TargetFrameworks>
```

### 5. Managed Execution Lifecycle

1. **Compile**: `csc` / Roslyn emits CPU-neutral IL + type metadata.
2. **Load**: `AssemblyLoadContext` loads assemblies lazily on demand.
3. **Tier 0 JIT**: Fast initial compilation per method on first call.
4. **Tier 1 PGO**: Recompiles hot methods with branch & inlining stats. Platform-specific APIs compile cleanly behind `OperatingSystem.IsLinux()` or `#if NET9_0_OR_GREATER` guards.

### 6. Modern C# 12/13 Highlights

- ✅ **C# 12 (.NET 8)**: Primary ctors, `[1, 2, ..x]` collections, `ref readonly`.
- ✅ **C# 13 (.NET 9)**: `params ReadOnlySpan<T>`, `System.Threading.Lock`.
- ✅ **Type safety**: Nullable reference types + pattern matching.
- ✅ **Zero-alloc**: `Span<T>`, source generators (`Json`, `Regex`).

### 7. Architecture Pitfalls to Avoid

- ❌ Targeting EOL .NET versions instead of `.NET 8` / `.NET 9`.
- ❌ Using reflection libraries when publishing with `PublishAot`.
- ❌ Confusing **.NET Framework 4.8** (Win-only) with **.NET 8/9**.
- ❌ Ignoring compiler warnings on `#nullable enable`.

---

## Page 2 — dotnet CLI & .csproj Setup

*Project Scaffolding, SDK-Style MSBuild Files & NuGet Packages*

### 1. Essential dotnet CLI Workflow

```mermaid
flowchart LR
    N0["dotnet new"] --> N1["restore"]
    N1 --> N2["build / run"]
    N2 --> N3["test / publish"]
```

**Terminal — Create & Run:**

```bash
$ dotnet new webapi -n OrdersApi --use-controllers false
$ cd OrdersApi
$ dotnet add package Microsoft.EntityFrameworkCore
$ dotnet watch run
$ dotnet test --configuration Release
$ dotnet publish -c Release -o ./out
```

`dotnet build` and `dotnet run` trigger NuGet `restore` automatically unless `--` `no-restore` is passed.

### 2. Modern SDK-Style .csproj Anatomy

**OrdersApi.csproj:**

```csharp
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.AspNetCore"
                      Version="8.0.0" />
    <ProjectReference Include="..\Core\Core.csproj" />
  </ItemGroup>
</Project>
```

> [!NOTE]
> SDK-style projects auto-include all `*.cs` files in the folder -- no manual file lists needed!

### 3. Common Templates & Multi-Project Solutions

| Template | Purpose | Default SDK |
|---|---|---|
| `console` | CLI apps, small workers | `Microsoft.NET.Sdk` |
| `webapi` | Minimal APIs / Controllers | `Microsoft.NET.Sdk.Web` |
| `classlib` | Reusable domain / shared DLL | `Microsoft.NET.Sdk` |
| `xunit` | Unit & integration test project | `Microsoft.NET.Sdk` + Test SDK |
| `worker` | Background `IHostedService` daemon | `Microsoft.NET.Sdk.Worker` |

**Terminal — Solution & Central Config:**

```bash
$ dotnet new sln -n Shop && dotnet sln add src/Api src/Core tests/Unit
$ dotnet new globaljson --sdk-version 9.0.100  # Pin SDK version in CI
```

### 4. Repo-Wide Directory.Build.props

**Directory.Build.props (repo root):**

```csharp
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <AnalysisLevel>latest</AnalysisLevel>
  </PropertyGroup>
</Project>
```

### 5. Central Package Management

**Directory.Packages.props:**

```csharp
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>
      true
    </ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="xunit" Version="2.9.2" />
  </ItemGroup>
</Project>
```

### 6. Best Practices

- ✅ Use `Directory.Build.props` for repo-wide compiler rules.
- ✅ Use `Directory.Packages.props` to prevent version drift.
- ✅ Use `dotnet watch` for hot reload during API work.

### 7. Common Setup Mistakes

- ❌ Committing `bin/` and `obj/` folders (`dotnet new gitignore`).
- ❌ Hardcoding secrets in `.csproj` or `appsettings.json`.
- ❌ Using wildcard NuGet versions (`*`) causing flaky builds.

---

## Page 3 — Top-Level, Namespaces & Usings

*Clean File Structure with Minimal Boilerplate in Modern C#*

### 1. Top-Level Statements (Program.cs)

One file per executable can omit `class Program` and `static void Main`. The compiler synthesizes an implicit `internal partial class Program` with `args` in scope.

**Program.cs:**

```csharp
Console.WriteLine($"Args: {args.Length}");
await Task.Delay(1); // Async Main auto-generated!
return 0;
static int Add(int a, int b) => a + b;
public partial class Program { } // Expose for xUnit
```

**Output:**

```text
Args: 0
```

> [!NOTE]
> Add `public partial class Program { }` at the bottom so `WebApplicationFactory<Program>` can reference it in tests.

### 2. File-Scoped Namespaces

Put `namespace Foo.Bar;` at the top with a semicolon to eliminate one full indentation level across the entire file.

**Modern vs Classic:**

```csharp
// Modern (C# 10+)
namespace Shop.Orders;
public sealed class OrderService
{
    public void Process() { }
}
// Classic block form (extra braces)
namespace Shop.Legacy { public class Old { } }
```

- Only **one** file-scoped namespace per `.cs` file.
- Namespace names should mirror folder structure.

### 3. Implicit Usings, Global Usings & C# 12 Type Aliases

- **ImplicitUsigns:** SDK defaults
- **global using:** Project-wide
- **global using static:** Math.Max -> Max
- **using Alias =:** C# 12 any type

**GlobalUsings.cs & Type Aliases:**

```csharp
global using System.Text.Json;
global using static System.Math;
// C# 12: alias tuples, arrays, generics, or nullable types
using Point = (int X, int Y);
using Scores = System.Collections.Generic.Dictionary<string, int>;
Point origin = (0, 0);
Console.WriteLine(Max(origin.X, 5));
```

### 4. Default Implicit Usings by SDK

| SDK | Auto-Imported Namespaces |
|---|---|
| `Microsoft.NET.Sdk` | `System`, `System.IO`, `System.Linq`, `System.Threading.Tasks` |
| `Microsoft.NET.Sdk.Web` | Adds `Microsoft.AspNetCore.*`, `System.Net.Http.Json` |
| `.csproj` override | `<Using Include="Xunit" />` or `<Using` `Remove="..." />` |

### 5. Using Directives Order & Scope

1. `global using` directives apply to **every** `.cs` file in the project.
2. File-level `using` directives go above `namespace X;`.
3. Use `using Alias = Ns.Type;` to resolve name clashes cleanly.
4. Avoid `using static` except for `System.Math` or `TypedResults`.

### 6. Key Rules

- ✅ Put shared project imports in a single `GlobalUsings.cs`.
- ✅ Prefer file-scoped `namespace X;` in every new `.cs` file.
- ✅ Use `using Alias = ...` to simplify complex tuple/generic types.

### 7. Common Mistakes

- ❌ Putting top-level statements in **two** files in one project.
- ❌ Putting type definitions above top-level statements.
- ❌ Overusing `global using static` and polluting global scope.

---

## Page 4 — Value Types vs Reference Types

*Stack / Inline Storage vs Managed Heap, Copying & Boxing*

### 1. Memory Model: Stack/Inline vs Heap

```mermaid
flowchart TD
    P["System.Object (Unified Root)"] --> C0["ValueType (struct, enum)"]
    P --> C1["Primitives (int, bool)"]
    P --> C2["Class / Array / Delegate"]
```

| Dimension | Value Type (struct, enum, tuple) | Reference Type (class, record, array) |
|---|---|---|
| Storage | Stack local or inline inside parent | Reference on stack -> object on Managed Heap |
| Assignment `b = a` | **Copies full value** (independent) | **Copies pointer** (both alias same object) |
| Default value | Zeroed bits (`0`, `false`) | `null` (unless `#nullable` non-null) |
| Inheritance | Cannot inherit (interfaces OK) | Single class inheritance + interfaces |

### 2. struct, readonly struct & enum

**Immutable Value Types:**

```csharp
public readonly struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }
    public Money(decimal amt, string cur)
        => (Amount, Currency) = (amt, cur);
}
[Flags]
public enum Perms
{
    None = 0, Read = 1, Write = 2, All = Read | Write
}
```

Use `readonly struct` whenever possible so passing by `in` or calling getters never triggers hidden defensive copies.

### 3. Copy Semantics & Boxing Trap

**Value Copy vs Reference Alias:**

```csharp
var s1 = new PointStruct(1, 2);
var s2 = s1; s2.X = 99; // s1.X stays 1
var c1 = new PointClass(1, 2);
var c2 = c1; c2.X = 99; // c1.X becomes 99!
// Boxing: value wrapped on heap as object
int n = 42;
object boxed = n; // Heap allocation!
```

**Output:**

```text
s1.X=1, c1.X=99, boxed=42
```

> [!NOTE]
> Rule of thumb: keep structs **<= 16-24 bytes** and immutable; use `class` or `record` for larger mutable entities.

### 4. ref struct & Inline Arrays (C# 12)

**Stack-Only Types & Fixed Buffers:**

```csharp
// Cannot be boxed, stored in classes, or cross await
public ref struct Parser
{
    private ReadOnlySpan<char> _buf;
}
[System.Runtime.CompilerServices.InlineArray(4)]
public struct Buffer4 { private int _element0; }
```

### 5. Modern Enum Helpers (.NET 5/8+)

**Generic Zero-Boxing Enum APIs:**

```csharp
var perms = Perms.Read | Perms.Write;
bool canWrite = perms.HasFlag(Perms.Write);
Perms[] all = Enum.GetValues<Perms>();
Console.WriteLine(
    $"{canWrite}, {Enum.IsDefined(Perms.Read)}");
```

**Output:**

```text
True, defined=True
```

### 6. Key Takeaways

- ✅ Use generics (`List<int>`) to completely avoid boxing.
- ✅ Mark flag enums with `[Flags]` and powers of 2 (`1, 2, 4`).
- ✅ Prefer `readonly record struct` for small value objects.

### 7. Common Traps

- ❌ Mutating a `struct` returned from a property (`list[0].X = 5` fails).
- ❌ Passing non-`readonly` structs by `in` (compiler silently copies!).
- ❌ Storing value types in `object` or non-generic `ArrayList`.

---

## Page 5 — Strings, Raw Literals & StringBuilder

*Immutable Text, Interpolation, UTF-8 Literals & High-Speed Building*

### 1. String Immutability & Interpolation

`System.String` is an **immutable** reference type of UTF-16 `char`s. Every `+` or `.Replace()` allocates a new string unless folded at compile time.

**Formatting & Alignment:**

```csharp
string item = "Widget";
decimal price = 19.5m;
var line = $"{item,-8} | {price,7:C2}";
Console.WriteLine(line);
```

**Output:**

```text
Widget   |  $19.50
```

- `{val,width:fmt}` aligns right (`+`) or left (`-`).
- `@"C:\logs\app.txt"` disables backslash escaping.

### 2. Raw String Literals (""" ... """) & UTF-8

C# 11+ raw strings need zero escaping for quotes/newlines. Leading whitespace matching the closing `"""` is auto-stripped!

**JSON & Multi-Dollar Interpolation:**

```csharp
int id = 7;
string json = $$"""
    {
      "id": {{id}},
      "status": "ok"
    }
    """;
// UTF-8 literal: zero UTF-16 alloc!
ReadOnlySpan<byte> utf8 = "GET /health"u8;
```

> [!NOTE]
> Count of `$` before `"""` sets how many braces `{{...}}` trigger interpolation -- great for JSON & CSS!

### 3. StringBuilder & Modern String Helpers

**Loop Concatenation & String.Create:**

```csharp
using System.Text;
var sb = new StringBuilder(capacity: 256);
for (int i = 0; i < 3; i++)
    sb.Append(i).Append(", ");
string csv = string.Join(" | ", new[] { "A", "B", "C" });
Console.WriteLine($"{sb} -> {csv}");
```

**Output:**

```text
0, 1, 2,  -> A | B | C
```

| API | When to Use | Allocation |
|---|---|---|
| `$"{a}-{b}"` | Known small count of parts | Single pooled handler alloc |
| `string.Join(sep, seq)` | Joining collections cleanly | Single exact-size string |
| `StringBuilder` | Dynamic loops / conditional appends | Chunked internal `char[]` |
| `string.Create(len, ...)` | Hot-path formatting via `Span<char>` | **Zero intermediate strings** |

### 4. Common Format Specifiers

- **:N2:** 1,234.50
- **:C2:** $19.50
- **:P1:** 85.0%
- **:X8:** 000000FF

### 5. Culture-Safe Comparison & Search

**Fast Ordinal Checks:**

```csharp
bool same = string.Equals(a, b,
    StringComparison.OrdinalIgnoreCase);
string clean = input.Trim();
foreach (Range r in "a,b,c".AsSpan().Split(','))
    { /* .NET 9 zero-alloc split! */ }
```

### 6. String Best Practices

- ✅ Use `StringComparison.OrdinalIgnoreCase` for keys/URLs.
- ✅ Use `string.IsNullOrWhiteSpace(s)` for user input checks.
- ✅ Use `"""` raw literals for SQL, JSON, and regex patterns.

### 7. Common Mistakes

- ❌ Using `s += item` inside a loop (`O(n^2)` heap allocations).
- ❌ Using `s.ToLower() == "ok"` (allocates + culture bugs!).
- ❌ Forgetting closing `"""` indentation governs trim column.

---

## Page 6 — Operators (??, ??=, is, as) & Loops

*Null-Safe Expressions, Type Checking & Iteration Control*

### 1. Null-Safe & Type Operators

| Op | Meaning | Example |
|---|---|---|
| `??` | Fallback if left is `null` | `name ?? "Guest"` |
| `??=` | Assign only if target is `null` | `list ??= [];` |
| `?.` | Short-circuit member if `null` | `user?.Address?.City` |
| `is` | Type/pattern test (+ var bind) | `if (x is string s)` |
| `as` | Safe cast (`null` if mismatch) | `var d = obj as IDisposable;` |

**Null Operators in Action:**

```csharp
List<int>? items = null;
items ??= [10, 20];
int first = items?[0] ?? -1;
Console.WriteLine(first);
```

**Output:**

```text
10
```

### 2. Loops & Lazy Iterators (yield)

**for, foreach, while & yield:**

```csharp
// foreach works on any GetEnumerator()
foreach (var n in new[] { 2, 4, 6 })
    if (n == 4) continue;
// C# 13: Span<T> can be iterated cleanly
for (int i = 0; i < 3; i++) { /* indexed */ }
// Lazy iterator with yield return
IEnumerable<int> Evens(int max)
{
    for (int i = 0; i <= max; i += 2)
        yield return i;
}
```

- `do { ... } while (cond);` runs at least once.
- `foreach` forbids reassigning the loop variable.
- Use `yield break;` to terminate an iterator early.

### 3. is vs as vs Direct Cast (T)x

```mermaid
flowchart LR
    N0["Need value?"] --> N1["if (x is Foo f) — (Best: test+bind)"]
    N1 --> N2["x as Foo — (Ref/nullable)"]
    N2 --> N3["(Foo)x — (Throws if wrong)"]
```

Prefer `if (obj is Order o)` over `var o = obj as Order; if (o != null)` -- it works for both value and reference types, triggers zero double-casts, and narrows nullability cleanly.

### 4. Ternary, Checked Overflow & Bitwise

**Checked Arithmetic & Ternary:**

```csharp
int score = 85;
string tier = score >= 90 ? "A" : "B";
int big = checked(2_000_000_000 + 1);
// Throws OverflowException on overflow!
Console.WriteLine($"{tier} {big}");
```

**Output:**

```text
B 2000000001
```

Use `nameof(param)` instead of string literals in exceptions & logs --refactoring-safe at compile time!

### 5. Classic switch Statement & Jump Controls

**switch, break, continue & return:**

```csharp
switch (status)
{
    case 200: case 204: HandleOk(); break;
    case >= 400 and < 500: HandleClientErr(); break;
    default: throw new InvalidOperationException();
}
```

> [!NOTE]
> Unlike C/C++, C# forbids accidental fall-through between non-empty `case` blocks (`break` or `return` is mandatory).

### 6. Best Practices

- ✅ Use `??=` for lazy initialization of cached lists/fields.
- ✅ Prefer `foreach` for readability; `for` when index/Span needed.
- ✅ Use `is not null` instead of `!= null` (bypasses overloaded `!=`).

### 7. Common Mistakes

- ❌ Modifying a `List<T>` inside `foreach` (throws `InvalidOperationException`).
- ❌ Using `as` with non-nullable value types (`x as int` won't compile).
- ❌ Forgetting `?.` short-circuits the entire remaining chain.

---

## Page 7 — C# Methods & Parameters

*ref, out, in, params Collections, Local Functions & =>*

> [!TIP]
> C# 13 lets params accept ReadOnlySpan`<T>` with zero array alloc!

### 1. Parameter Passing Modes

| Modifier | Direction | Must Init Before? | Must Assign Inside? |
|---|---|---|---|
| (default) | By value (copy) | Yes | No |
| `ref` | By ref (read + write) | Yes | No |
| `out` | By ref (output only) | No | **Yes, before return** |
| `in` | By ref (read-only) | Yes | Forbidden |
| `ref readonly` | Strict read-only ref (C# 12) | Yes (variable) | Forbidden |

**out var, ref & in:**

```csharp
bool ok = int.TryParse("42", out int num);
void Bump(ref int v) => v += 10;
int x = 5; Bump(ref x);
Console.WriteLine($"{ok}, {num}, {x}");
```

**Output:**

```text
True, 42, 15
```

### 2. Expression Bodies (=>)

Single-expression methods, properties, ctors, and indexers use `=>`.

**Concise Members:**

```csharp
public class Box(int w, int h)
{
  public int Area => w * h;
  public int Scale(int k) =>
    Area * k;
  public override string ToString()
    => $"{w}x{h}";
  public int this[int i] =>
    i == 0 ? w : h;
}
```

### 3. params & C# 13 Span Params

**Zero-Alloc params (C# 13):**

```csharp
// Classic: allocates int[]
int SumOld(params int[] nums)
  => nums.Sum();
// C# 13: stack-only, 0 heap!
int Sum(params ReadOnlySpan<int> n)
{
  int t = 0;
  foreach (var v in n) t += v;
  return t;
}
int s = Sum(1, 2, 3);
```

### 4. Named, Optional & Local Funcs

**Defaults & static Local Functions:**

```csharp
void Log(string msg, string level = "INFO", bool utc = true) { }
Log("Started", utc: false); // Named args skip middle optional
int Factorial(int n)
{
    return Step(n, 1);
    // static prevents accidental closure heap capture!
    static int Step(int k, int acc) => k <= 1 ? acc : Step(k - 1, k * acc);
}
```

Local functions validate outer arguments eagerly before `yield return` iterators or `async` blocks begin!

### 5. CallerInfo & Diagnostics

**Automatic Caller Argument Capture (C# 10+):**

```csharp
using System.Runtime.CompilerServices;
static void Assert(bool cond, [CallerArgumentExpression("cond")] string? expr = null)
    { if (!cond) throw new InvalidOperationException($"Failed: {expr}"); }
// Calling Assert(x > 0) automatically passes expr = "x > 0" at compile time!
```

### 6. Method Overloading

- Distinguished by param count/type/modifier.
- Return type alone CANNOT overload.
- C# 13 prioritizes `ReadOnlySpan<T>` over `T[]`.

### 7. Pro Tip

> [!NOTE]
> Mark helper local functions `static` when they don't capture outer locals -- zero delegate/closure allocation!

### 8. Common Mistakes

- ❌ Using `ref`/`out` in `async` methods (forbidden!).
- ❌ Passing mutable structs with `in` (defensive copies).
- ❌ Changing optional parameter defaults in public NuGet libs.

### 9. Key Points

- ✅ Use `out var` with `TryParse`/`TryGetValue`.
- ✅ Prefer C# 13 `params ReadOnlySpan<T>`.
- ✅ Use named args for `bool` flags (`utc: false`).

---

## Page 8 — C# Classes, Properties & Ctors

*get, init, required Modifiers & C# 12 Primary Constructors*

> [!TIP]
> Combine required + init for safe, immutable DTOs!

### 1. Property Accessors

**get, set, init & required:**

```csharp
public sealed class User
{
  public required string Name
    { get; init; }
  public string Role
    { get; private set; } = "User";
  public int Age { get; set; }
}
```

`init` allows setting only in ctors or `{ ... }` initializers. `required` enforces init at compile time!

### 2. C# 12 Primary Constructors

Parameters placed on the `class` declaration are in scope across the entire class body (ideal for DI services and concise domain objects).

**Primary Constructor on Service & Base Forwarding:**

```csharp
public sealed class OrderHandler(IRepo repo, ILogger<OrderHandler> log)
{
    // Captured only if used in methods; NOT exposed as public properties!
    public Task<Order?> GetAsync(int id)
    {
        log.LogInformation("Fetching {Id}", id);
        return repo.FindAsync(id);
    }
}
```

### 3. Object Initializers & C# 13 ^

**Object Initializer + Implicit Index Access (C# 13):**

```csharp
var u = new User { Name = "Ada", Age = 30 };
// C# 13: ^ index from end inside object initializers!
var packet = new Packet
{
    Bytes = { [0] = 0xAA, [^1] = 0xFF }
};
```

- Use `init` + `required` instead of giant 10-arg constructors.
- `[SetsRequiredMembers]` marks legacy ctors that already initialize `required` fields.

### 4. Backing Fields & Validation

**Validated Setter:**

```csharp
private decimal _price;
public decimal Price
{
  get => _price;
  set => _price = value >= 0
    ? value
    : throw new ArgumentException();
}
```

### 5. Access Modifiers

| Modifier | Visible To |
|---|---|
| `public` | Anyone |
| `internal` | Same assembly |
| `file` (C# 11) | Same `.cs` file only |
| `private` | Same class/struct |

### 6. Static Ctors, Partial & C# 13 Partial Props

**Thread-Safe Static Setup & C# 13 Partial Properties:**

```csharp
public sealed partial class Config
{
    public static string Machine { get; }
    static Config() => Machine = Environment.MachineName; // Runs once, thread-safe!
    // Source-generated property (C# 13):
    public partial string Token { get; set; }
}
```

### 7. Primary Ctor Note

> [!NOTE]
> Primary ctor parameters are **mutable** inside methods! Assign to `readonly` fields if strict immutability is needed.

### 8. Common Mistakes

- ❌ Thinking primary ctor params create public props (unlike `record`!).
- ❌ Exposing `public set;` on domain invariants.
- ❌ Creating both `readonly` field AND unused param capture.

### 9. Key Points

- ✅ Use `required init` for mandatory DTO fields.
- ✅ Use primary ctors to cut DI boilerplate.
- ✅ Seal classes (`sealed class`) by default.

---

## Page 9 — C# Inheritance & Polymorphism

*virtual, override, abstract, sealed & Devirtualization*

> [!TIP]
> Seal leaf classes! JIT devirtualizes calls on sealed types.

### 1. Polymorphic Hierarchy Flow

```mermaid
flowchart TD
    P["abstract Shape"] --> C0["sealed Circle"]
    P --> C1["sealed Rect"]
```

- **Single inheritance**: one base class only.
- `base(...)` passes args up to parent ctor.
- `protected` exposes members to subclasses.

> [!NOTE]
> Never call a `virtual` method inside a base constructor -- derived fields aren't initialized yet!

### 2. abstract vs virtual vs sealed

**Abstract Base + Sealed Leaf:**

```csharp
public abstract class Shape
{
    public abstract double Area();               // Must override
    public virtual string Tag() => "Shape";      // Optional override
}
public sealed class Circle(double r) : Shape
{
    public override double Area() => Math.PI * r * r;
    public override string Tag() => base.Tag() + ":Circle";
}
```

**Output:**

```text
new Circle(2).Tag() -> Shape:Circle
```

### 3. override vs new (Method Hiding Trap!)

**Why 'new' Breaks Polymorphism:**

```csharp
class Base { public virtual void Say() => Console.Write("Base "); }
class Good : Base { public override void Say() => Console.Write("Good "); }
class Trap : Base { public new void Say() => Console.Write("Trap "); }
Base b1 = new Good(); b1.Say(); // Calls Good (dynamic dispatch)
Base b2 = new Trap(); b2.Say(); // Calls Base! (static type wins)
```

**Output:**

```text
Good Base
```

### 4. Keyword Quick Matrix

| Keyword | Meaning |
|---|---|
| `abstract` | No body; cannot `new` |
| `virtual` | Has body; overridable |
| `override` | Replaces base impl |
| `sealed` | Blocks further override |

### 5. Covariant Return Types (C# 9+)

**Narrowing Return Types in Subclass Overrides:**

```csharp
public abstract class Builder { public abstract object Build(); }
public sealed class UserBuilder : Builder
    { public override User Build() => new("Ada"); }
User u = new UserBuilder().Build(); // Strongly typed without casting!
Console.WriteLine(u.Name);
```

**Output:**

```text
Ada
```

### 6. System.Object Overrides

**Base Contract Methods:**

```csharp
public override string ToString()
  => $"Circle({r})";
public override int GetHashCode()
  => r.GetHashCode();
```

Always override `GetHashCode()` when overriding `Equals()`.

### 7. Performance Note

> [!NOTE]
> RyuJIT turns `virtual` calls on `sealed` classes into fast direct/inlined calls (guarded devirtualization).

### 8. Common Mistakes

- ❌ Calling `virtual` methods inside a constructor!
- ❌ Using `new` instead of `override` (hiding bug).
- ❌ Deep inheritance trees instead of composition.

### 9. Key Points

- ✅ Prefer **composition** over deep inheritance.
- ✅ Mark concrete classes `sealed` by default.
- ✅ Use `sealed override` to stop overrides.

---

## Page 10 — C# Interfaces & Explicit Impl

*Contracts, Multiple Interfaces, DIMs & Static Abstracts*

> [!TIP]
> Keep interfaces small & focused (Interface Segregation).

### 1. Defining & Implementing Contracts

**Multiple Interfaces & Default Interface Method:**

```csharp
public interface INotifier
{
    Task SendAsync(string msg, CancellationToken ct = default);
    // Default Interface Method (C# 8+): non-breaking evolution
    Task WarnAsync(string msg) => SendAsync("[WARN] " + msg);
}
public sealed class EmailNotifier : INotifier, IDisposable
{
    public Task SendAsync(string msg, CancellationToken ct) => Task.CompletedTask;
    public void Dispose() { }
}
```

### 2. Interface vs Abstract Class

| Aspect | Interface | Abstract |
|---|---|---|
| Multi-impl | **Yes** | No (1 base) |
| Fields | No instance | Yes |
| Ctors | No | Yes |
| Structs | **Supported** | No |

### 3. Explicit Interface Implementation

Resolves method name collisions between two interfaces, or hides internal plumbing from the class's public API.

**Disambiguating Colliding Methods:**

```csharp
interface ILog { void Write(); }
interface IAudit { void Write(); }
class Service : ILog, IAudit
{
    void ILog.Write() => Console.Write("Log ");
    void IAudit.Write() => Console.Write("Audit");
}
var s = new Service();
((ILog)s).Write(); ((IAudit)s).Write(); // s.Write() is hidden!
```

**Output:**

```text
Log Audit
```

### 4. Static Abstract Members

**Factory Contract (C# 11+):**

```csharp
interface IParse<T>
{
  static abstract T Parse(
    string s);
}
T Load<T>(string s)
  where T : IParse<T>
  => T.Parse(s);
```

### 5. Core .NET BCL Interfaces

- **IEnumerable<T>:** Lazy Iteration
- **IReadOnlyList<T>:** Index + Count
- **IDisposable:** Sync Cleanup
- **IComparable<T>:** Natural Sort
- **IEquatable<T>:** Zero-Box Eq
- **IParsable<T>:** Static Parse

### 6. Segregation Rule

Split fat interfaces (`IReader` + `IWriter` instead of `IStorage`) so mocks in tests stay tiny and focused.

### 7. Struct Boxing Warning

> [!NOTE]
> Casting a `struct` to an `interface` boxes it on the heap! Use generic constraints (`where T : IFoo`) to avoid boxing.

### 8. Common Mistakes

- ❌ Bloated 20-method god interfaces (`IService`).
- ❌ Forgetting explicit impl cannot have `public`.
- ❌ Calling DIM methods without interface cast.

### 9. Key Points

- ✅ Prefix interface names with `I` (`IRepo`).
- ✅ Use `where T : IMyFace` on structs for 0-alloc.
- ✅ Use explicit impl to resolve collisions cleanly.

---

## Page 11 — C# Records & Record Structs

*Value-Based Equality, Immutability & with Nondestructive Mutation*

> [!TIP]
> Use record for DTOs/ events; readonly record struct for tiny values!

### 1. Positional Record & with Expression

Positional parameters generate `public { get; init; }` properties automatically, plus structural equality comparing every property by value.

**Value Equality, Deconstruction & with:**

```csharp
public record OrderDto(int Id, string Status, decimal Total);
var o1 = new OrderDto(1, "New", 50m);
var o2 = o1 with { Status = "Paid" }; // Shallow copy + override
var o3 = new OrderDto(1, "New", 50m);
var (id, st, _) = o2; // Auto-generated Deconstruct!
Console.WriteLine($"eq={o1 == o3}, o2={o2}");
```

**Output:**

```text
eq=True, o2=OrderDto { Id = 1, Status = Paid, Total = 50 }
```

### 2. What Compiler Generates

- ✅ `init`-only properties
- ✅ Value `Equals` & `==`
- ✅ `GetHashCode()` override
- ✅ Pretty `ToString()`
- ✅ `Deconstruct(...)`
- ✅ Clone ctor for `with`

### 3. record struct vs record class

| Type | Kind | Default Mutability | Best Use Case |
|---|---|---|---|
| `record` (`record class`) | Reference (Heap) | Immutable (`init`) | DTOs, API models, domain events |
| `readonly record struct` | Value (Stack/Inline) | Immutable (`init`) | Coordinates, Money, small IDs |
| `record struct` | Value (Stack/Inline) | **Mutable (**`set`**!)** | Rare; mutable value tuples |

**Strong ID Value Object & Mixed Body:**

```csharp
public readonly record struct CustomerId(Guid Value);
public record Money(decimal Amount, string Currency)
    { public bool IsZero => Amount == 0; }
```

### 4. Shallow Copy Trap

**Nested List Gotcha:**

```csharp
record Cart(List<string> Items);
var a = new Cart(["Book"]);
var b = a with { };
b.Items.Add("Pen");
// a.Items ALSO has "Pen"!
// Value eq fails on List<T>!
```

### 5. Record Inheritance (Closed Event Hierarchy)

**Sealed Discriminated Events + Switch Exhaustiveness:**

```csharp
public abstract record DomainEvent(DateTimeOffset At);
public sealed record OrderPaid(int Id, decimal Amt, DateTimeOffset At)
    : DomainEvent(At);
public sealed record OrderFailed(int Id, string Err, DateTimeOffset At)
    : DomainEvent(At);
string Describe(DomainEvent ev) => ev switch {
    OrderPaid p => $"Paid {p.Amt:C}",
    OrderFailed f => $"Err: {f.Err}", _ => "Other" };
Console.WriteLine(Describe(new OrderPaid(1, 25m, DateTimeOffset.UtcNow)));
```

**Output:**

```text
Paid $25.00
```

### 6. PrintMembers Hook

**Mask Sensitive ToString:**

```csharp
protected virtual bool
  PrintMembers(StringBuilder sb)
{
  sb.Append("Token = ***");
  return true;
}
```

### 7. Customizing Equality

> [!NOTE]
> Records use reference equality for nested `List<T>`! Use `ImmutableArray<T>` or override `Equals`/`GetHashCode` for collections.

### 8. Common Mistakes

- ❌ Using `record` as mutable EF Core entities.
- ❌ Assuming `record struct` is `readonly` by default.
- ❌ Putting mutable `List<T>` inside value records.

### 9. Key Points

- ✅ `==` compares **values**, not memory address.
- ✅ Always add `readonly` to `record struct`.
- ✅ Use `with` for clean state transitions.

---

## Page 12 — C# Pattern Matching

*Switch Expressions, Property, Relational & List Patterns*

> [!TIP]
> Compiler checks exhaustiveness on switch expressions!

### 1. Switch Expressions & Guards

**Relational + Logical + Property Patterns:**

```csharp
string Classify(Order o) => o switch
{
    { Total: <= 0 }                      => "Invalid",
    { Vip: true, Total: >= 100 and < 500 } => "VIP-Silver",
    { Vip: true, Total: >= 500 }          => "VIP-Gold",
    { Items.Count: 0 }                   => "Empty",
    _                                    => "Standard"
};
Console.WriteLine(Classify(new Order(true, 250)));
```

**Output:**

```text
VIP-Silver
```

### 2. Pattern Building Blocks

- **Type:** is string s
- **Relational:** < >= and or
- **Property:** { A: 1 }
- **List Slice:** [1, .., 9]

- `not null` beats `!= null`.
- `_` is the discard wildcard.

### 3. Tuple & Positional Patterns

**Multi-Value Switch:**

```csharp
string Gate(bool auth, string r)
  => (auth, r) switch
{
  (false, _)       => "401",
  (true, "Admin")  => "200",
  (true, _)        => "403"
};
```

Works on any type with `Deconstruct(...)`.

### 4. List & Slice Patterns (C# 11+)

**Matching Arrays, Spans & Slices:**

```csharp
string ParseCmd(string[] args) => args switch
{
    []                         => "No args",
    ["help"] or ["-h"]         => "Usage info",
    ["get", var key]           => $"Fetch {key}",
    ["sum", .. var rest]       => $"Items: {rest.Length}",
    [var first, .., var last]  => $"{first} -> {last}"
};
Console.WriteLine(ParseCmd(["sum", "1", "2", "3"]));
```

**Output:**

```text
Items: 3
```

### 5. Extended Property & Span Patterns

**Nested Dot-Paths, when Guards & Zero-Alloc Span Matching:**

```csharp
bool IsLocalHttp(Request req)
    => req is { Uri.Host: "localhost", Port: > 1024 } when req.Method == "GET";
bool IsHeader(ReadOnlySpan<char> ln)
    => ln is ['X', '-', .. var key, ':'] && !key.IsEmpty;
Console.WriteLine(IsHeader("X-Trace:".AsSpan()));
```

**Output:**

```text
True
```

### 6. Pattern Precedence & Safety

| Syntax | Meaning |
|---|---|
| `and` | Both must match |
| `or` | Either matches |
| `not` | Negates pattern |
| `var x` | Matches anything (incl null!) |

### 7. Negated Pattern Tip

> [!NOTE]
> Use `if (x is not null)` and `if (ch is >= 'a' and` `<= 'z')` -- crisp, readable, and ignores operator overloads.

### 8. Common Mistakes

- ❌ Using two `..` slice patterns in one list pattern.
- ❌ Putting general `_` arm above specific arms.
- ❌ Using `var x` thinking it rejects `null` (`{ }` rejects `null`!).

### 9. Key Points

- ✅ Switch expressions return a value cleanly.
- ✅ Match `ReadOnlySpan<char>` in list patterns!
- ✅ Combine `and`, `or`, `not` without repeating var.

---

## Page 13 — C# Nullable Reference Types

*#nullable enable Flow Analysis & The Null-Forgiving ! Trap*

> [!TIP]
> The ! operator only silences warnings; it adds ZERO runtime check!

### 1. Compile-Time Safety Contract

With `<Nullable>enable</Nullable>` in `.csproj`, `string` means never null (warning if null assigned), while `string?` means may be null (warning if dereferenced unchecked).

**Flow Analysis Narrows Nullability:**

```csharp
string GetUpper(string? input)
{
    if (string.IsNullOrWhiteSpace(input))
        return "NONE";
    // Compiler knows 'input' is non-null here via [NotNullWhen(false)]!
    return input.ToUpperInvariant();
}
```

### 2. Value vs Ref Nullable

| Type | Underneath |
|---|---|
| `int?` | `Nullable<int>` struct |
| `string?` | Compiler annotation |

`int?` changes runtime type (`HasValue`); `string?` is identical at IL level to `string`!

### 3. The Null-Forgiving Operator (!) Trap

**Silent Crash Risk:**

```csharp
// BAD: tells compiler 'trust me'
string? raw = FindName();
int len = raw!.Length;
// If raw IS null -> BOOM!
// NullReferenceException!
// GOOD: explicit guard or ??
int safe = raw?.Length ?? 0;
```

### 4. Nullability Attributes for Helpers

**Teaching the Compiler About Your Methods:**

```csharp
using System.Diagnostics.CodeAnalysis;
bool TryParseUser(string raw, [NotNullWhen(true)] out User? user)
{
    user = raw.Length > 0 ? new User(raw) : null;
    return user is not null;
}
// Caller: if (TryParseUser(s, out var u)) u.Name; // No CS8602 warning!
[MemberNotNull(nameof(_conn))]
void Init() => _conn = Open(); // Tells ctor analyzer _conn is non-null!
```

### 5. More Null Analysis Attributes

| Attribute | Contract Expressed to Compiler |
|---|---|
| `[NotNullWhen(true)]` | `out` parameter is non-null when method returns `true` |
| `[MemberNotNull(nameof(X))]` | Helper method initializes field/prop `X` before returning |
| `[NotNullIfNotNull("s")]` | Return value is non-null whenever input `s` is non-null |
| `[DoesNotReturn]` | Method always throws (stops flow-analysis after call) |
| `[DisallowNull]` | Property can read `null` initially, but rejects `null` writes |

### 6. Strict CI Enforcement

**Fail Build on Null Bugs:**

```csharp
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>
    Nullable
  </WarningsAsErrors>
</PropertyGroup>
```

Turns CS86xx warnings into compile errors.

### 7. Where ! Is OK

> [!NOTE]
> Only use `= null!;` on EF Core `DbSet<T>` properties or `[Required]` DTOs populated by frameworks, or in unit test null tests.

### 8. Common Mistakes

- ❌ Sprinkling `!.` everywhere to silence warnings.
- ❌ Leaving `<Nullable>` disabled in new projects.
- ❌ Trusting external JSON payloads without validation.

### 9. Key Points

- ✅ Enable `<Nullable>enable</Nullable>` globally.
- ✅ Use `ArgumentNullException.ThrowIfNull` at boundaries.
- ✅ Use `[NotNullWhen]` / `[MemberNotNull]` on helpers.

---

## Page 14 — C# Exceptions & Guard Helpers

*when Filters, Preserving Stack Traces & Modern ThrowIf Helpers*

> [!TIP]
> Always rethrow with 'throw;' -- NEVER 'throw ex;'!

### 1. Exception Filters (when)

A `when` filter evaluates before unwinding the stack -- preserving original crash state if the filter returns `false` and keeping catch blocks clean.

**Filtering by StatusCode & Logging:**

```csharp
try
{
    await client.GetStringAsync(url);
}
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    return null; // Handle 404 specifically
}
catch (Exception ex) when (LogAndIgnoreFalse(ex))
{
    // Never enters if helper returns false, stack preserved!
}
```

### 2. throw; vs throw ex;

**Stack Trace Preservation:**

```csharp
catch (Exception ex)
{
  log.LogError(ex, "Fail");
  throw;    // GOOD: keeps stack
  // throw ex; // BAD: wipes origin!
}
```

Or wrap with `throw new AppException("msg", ex);` (`InnerException`).

### 3. Custom Exception Pattern

**Domain Exception:**

```csharp
public sealed class StockException(
  string sku, int avail)
  : Exception($"Low {sku}: {avail}")
{
  public string Sku { get; } = sku;
}
```

### 4. .NET 6/8+ Built-In ThrowIf Guards

**Modern One-Line Parameter Guards:**

```csharp
public void CreateOrder(string sku, int qty, Customer? cust)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(sku);
    ArgumentOutOfRangeException.ThrowIfNegativeOrZero(qty);
    ArgumentNullException.ThrowIfNull(cust); // Auto-captures 'cust'!
    ObjectDisposedException.ThrowIf(_disposed, this);
}
```

**Output:**

```text
Throws: Value cannot be null. (Parameter 'cust')
```

### 5. Built-In ThrowIf Guard Reference

| Helper Method | Throws When... |
|---|---|
| `ArgumentNullException.ThrowIfNull(x)` | `x is null` |
| `ArgumentException.ThrowIfNullOrWhiteSpace(s)` | Null, `""`, or whitespace |
| `ArgumentOutOfRangeException.ThrowIfNegative(n)` | `n < 0` (`ThrowIfZero`, `ThrowIfGreaterThan`) |
| `ObjectDisposedException.ThrowIf(flag, this)` | Resource already disposed |

### 6. Async Rethrow Capture

**Keep Stack Across Tasks:**

```csharp
ExceptionDispatchInfo? edi;
// Capture inside catch:
edi = ExceptionDispatchInfo
  .Capture(ex);
// Rethrow later cleanly:
edi.Throw();
```

### 7. Performance Note

> [!NOTE]
> Exceptions are slow when thrown (stack walk). Don't use `try/catch` for normal flow -- use `TryParse` or the Result pattern.

### 8. Common Mistakes

- ❌ Empty `catch (Exception) { }` swallowing bugs.
- ❌ Using `throw ex;` instead of `throw;`.
- ❌ Throwing base `Exception` instead of specific types.

### 9. Key Points

- ✅ Use `ThrowIfNull` / `ThrowIfNullOrWhiteSpace`.
- ✅ Use `when` filters to inspect before catching.
- ✅ Put cleanup in `finally` or `using` blocks.

---

## Page 15 — C# Generics & Generic Math

*Type Constraints, Variance (in/out) & INumber`<T>` in .NET 8/9*

> [!TIP]
> INumber`<T>` lets one method add int, double & decimal natively!

### 1. Generic Types & Constraints

**Constraining T for Safety & Zero Boxing:**

```csharp
public sealed class Cache<TKey, TVal>
    where TKey : notnull
    where TVal : class, new()
{
    private readonly Dictionary<TKey, TVal> _map = new();
    public TVal GetOrCreate(TKey key)
        => _map.TryGetValue(key, out var v) ? v : (_map[key] = new TVal());
}
```

### 2. Common Constraints

| Constraint | Allows |
|---|---|
| `where T : class` | Reference types |
| `where T : struct` | Non-null value types |
| `where T : notnull` | Non-nullable types |
| `where T : new()` | Parameterless ctor |
| `allows ref struct` | C# 13 `Span<T>` OK! |

### 3. Variance: out & in

- `out T` (**Covariant**): return-only (`IEnumerable<Dog>` - > `IEnumerable<Animal>`).
- `in T` (**Contravariant**): input-only (`IComparer<Animal>` -> `IComparer<Dog>`). Variance applies only to interfaces and delegates with reference types.

### 4. .NET Generic Math (INumber`<T>`)

Using `static abstract` operators in `System.Numerics.INumber<T>`, you can write math algorithms once for `int`, `float`, `double`, and `decimal`.

**Polymorphic Sum with Zero Boxing:**

```csharp
using System.Numerics;
static T SumAll<T>(ReadOnlySpan<T> items) where T : INumber<T>
{
    T total = T.Zero;
    foreach (var x in items) total += x;
    return total;
}
Console.WriteLine($"{SumAll<int>([1, 2, 3])} | {SumAll<decimal>([1.5m, 2.5m])}");
```

**Output:**

```text
6 | 4.0
```

### 5. C# 13 allows ref struct Anti-Constraint

**Passing Span<T> into Generic Methods & Delegates (C# 13):**

```csharp
public delegate void SpanAction<T>(Span<T> buf);
public static void Process<T>(T buffer, Action<T> act) where T : allows ref struct
{
    act(buffer); // T can be Span<byte> or class/struct!
}
```

### 6. Generic Math Interfaces

| Interface | Capabilities |
|---|---|
| `INumber<T>` | `+ - * /`, `Abs`, `Sign` |
| `IBinaryInteger<T>` | `& \| ^ << >>` |
| `IFloatingPoint<T>` | `Round`, `Ceiling`, `Pi` |

### 7. JIT Specialization

> [!NOTE]
> Unlike Java type erasure, CLR reifies generics! `List<int>` stores raw 32-bit ints with zero boxing; JIT shares code for ref types.

### 8. Common Mistakes

- ❌ Putting `static` fields on generic `Cache<T>` expecting one shared field.
- ❌ Returning `List<Dog>` where `List<Animal>` is expected (invariant!).
- ❌ Forgetting `notnull` on `Dictionary` key wrapper.

### 9. Key Points

- ✅ Use `INumber<T>` / `IFloatingPoint<T>` for math libs.
- ✅ Use `IEnumerable<T>` / `IReadOnlyList<T>` for covariance.
- ✅ Use C# 13 `where T : allows ref struct` for Spans.

---

## Page 16 — C# Delegates, Lambdas & Events

*Action, Func, Default Lambda Params, Events & Closure Traps*

> [!TIP]
> Unsubscribe -= event handlers on long-lived publishers!

### 1. Built-In Delegates & Lambdas

| Type | Signature | Example |
|---|---|---|
| `Action<T>` | Returns `void` (0-16 args) | `Action<string> log = s => ...;` |
| `Func<T, R>` | Last type arg is return `R` | `Func<int, int, int> add = (a, b) => a + b;` |
| `Predicate<T>` | Returns `bool` (1 arg) | `Predicate<int> isEven = n => n % 2 == 0;` |

**C# 12 Default Lambda Parameters & static Lambdas:**

```csharp
var inc = static (int x, int by = 1) => x + by;
Console.WriteLine($"{inc(5)}, {inc(5, 3)}");
```

**Output:**

```text
6, 8
```

### 2. Multicast Delegates

Delegates can chain with `+=` and `-=` and invoke safely via `?.Invoke(...)`.

**Safe Invocation:**

```csharp
Action<string>? pipe = null;
pipe += Console.Write;
pipe += s => Debug.Write(s);
pipe?.Invoke("Hi");
```

### 3. Events vs Raw Delegate Fields

**Encapsulated Publisher with EventHandler<T> & Unsubscribe:**

```csharp
public sealed record PriceChangedArgs(decimal Old, decimal New);
public sealed class Ticker
{
    // 'event' stops outsiders from invoking or overwriting (= null)!
    public event EventHandler<PriceChangedArgs>? PriceChanged;
    public void Update(decimal p) => PriceChanged?.Invoke(this, new(10m, p));
}
// Subscriber: ticker.PriceChanged += OnPrice; ... ticker.PriceChanged -= OnPrice;
```

### 4. Closure Capture Trap

**for Loop Shared Variable:**

```csharp
var acts = new List<Func<int>>();
for (int i = 0; i < 3; i++)
  acts.Add(() => i); // Captures var!
// BAD prints: 3 3 3
// FIX: int copy = i; () => copy
```

**Output:**

```text
for: 3 3 3 | foreach: 0 1 2
```

### 5. Func`<T>` vs Expression`<Func<T>`>

`Func<User, bool>` compiles to executable **IL** (in-memory LINQ). `Expression<Func<User, bool>>` compiles to an **AST tree** so EF Core translates it into SQL `WHERE` clauses!

**Compiling vs Translating:**

```csharp
Expression<Func<User, bool>> expr = u => u.IsActive;
var sqlQuery = db.Users.Where(expr); // Translated to SQL WHERE IsActive = 1!
// Avoid calling expr.Compile() inside loops (slow JIT emit; cache compiled Func!).
```

### 6. Method Group Conversion

**Zero-Wrapper Syntax:**

```csharp
// Instead of x => int.Parse(x):
var strs = new[] { "3", "7" };
var sum = strs.Select(int.Parse).Sum();
Console.WriteLine(sum);
```

**Output:**

```text
10
```

### 7. Memory Leak Warning

> [!NOTE]
> A long-lived event publisher holds strong refs to every subscriber! Always `-=` in `Dispose()` or use `WeakEventManager`.

### 8. Common Mistakes

- ❌ Capturing loop index `i` in `for` lambdas.
- ❌ Invoking `evt(this, args)` without `?.Invoke`.
- ❌ Capturing `this` in `static` hot-path lambdas.

### 9. Key Points

- ✅ Prefer `Func<...>` / `Action<...>` over custom delegates.
- ✅ Use `static x => ...` to forbid accidental closures.
- ✅ Always expose `event`, never bare `public Action`.

---

## Page 17 — C# LINQ Part 1: Core Pipelines

*Deferred Execution, Filtering, Projection & Ordering*

> [!TIP]
> LINQ builds a lazy recipe -- nothing runs until you iterate!

### 1. Deferred Execution Pipeline

```mermaid
flowchart LR
    N0["Source — (List / DB)"] --> N1[".Where() — (Lazy filter)"]
    N1 --> N2[".Select() — (Lazy map)"]
    N2 --> N3[".OrderBy() — (Buffer sort)"]
    N3 --> N4[".ToList() — (Materialize!)"]
```

**Fluent Method Syntax (Preferred):**

```csharp
var nums = new[] { 5, 1, 4, 2, 8 };
var top = nums.Where(n => n > 2)
              .OrderByDescending(n => n)
              .Select(n => n * 10)
              .ToList(); // Executes right here!
Console.WriteLine(string.Join(",", top));
```

**Output:**

```text
80,50,40
```

### 2. Query vs Fluent Syntax

**SQL-Like Query Form:**

```csharp
var q =
  from n in nums
  where n > 2
  orderby n descending
  select n * 10;
```

Compiles to exact same IL! Use fluent for most work; query syntax shines for multi-`from` joins.

### 3. Checking Existence Fast

**Any() vs Count():**

```csharp
// BAD: walks whole sequence
if (seq.Count() > 0) { }
// GOOD: stops on 1st element!
if (seq.Any()) { }
bool hasBig = seq.Any(x => x > 99);
```

### 4. Element Operators (First vs Single)

| Method | 0 Items | 1 Item | 2+ Items | Use When |
|---|---|---|---|---|
| `First()` | **Throws** | Returns item | Returns 1st | Must exist |
| `FirstOrDefault()` | Returns `default` | Returns item | Returns 1st | First match optional |
| `Single()` | **Throws** | Returns item | **Throws** | Exactly 1 (by ID) |
| `SingleOrDefault()` | Returns `default` | Returns item | **Throws** | 0 or 1 unique match |

### 5. Deferred vs Immediate Operators

| Category | Operators | Execution Timing |
|---|---|---|
| Streaming (Deferred) | `Where`, `Select`, `Take`, `Skip` | Lazy element-by-element |
| Buffering (Deferred) | `OrderBy`, `ThenBy`, `Distinct` | Buffers all on 1st read |
| Immediate | `ToList`, `ToArray`, `Count`, `Any` | **Runs immediately** |

### 6. OfType`<T>`, Take & Aggregate

**Filter Type + Range Take:**

```csharp
var ints = objs.OfType<int>();
var last3 = nums.Take(^3..);
int sum = last3.Sum();
Console.WriteLine(sum);
```

**Output:**

```text
last 3 elements summed
```

### 7. SIMD Speed in .NET 8/9

> [!NOTE]
> .NET 8/9 auto-vectorizes `.Sum()`, `.Min()`, `.Max()`, `.Average()` on arrays/Spans via AVX2/NEON!

### 8. Common Mistakes

- ❌ Using `.Where(...).Count() > 0` instead of `.Any(...)`.
- ❌ Calling `.OrderBy(x => x).OrderBy(y => y)` (overwrites sort -- use `.ThenBy()`!).
- ❌ Mutating captured state inside `.Select()`.

### 9. Key Points

- ✅ Filter (`Where`) BEFORE sorting (`OrderBy`).
- ✅ Use `.SingleOrDefault()` to enforce uniqueness.
- ✅ Use `.ToArray()` / `.ToList()` to materialize once.

---

## Page 18 — C# LINQ Part 2: Grouping & Traps

*GroupBy, SelectMany, Chunk, .NET 9 CountBy & Multi-Enum Trap*

> [!TIP]
> Multiple enumeration re-runs DB queries and side effects!

### 1. GroupBy, SelectMany & Chunk

**Flattening, Grouping & Batching:**

```csharp
// SelectMany flattens nested sequences into one stream
var tags = orders.SelectMany(o => o.Tags).Distinct();
// GroupBy summarizes per key
var totals = orders.GroupBy(o => o.CustomerId)
                  .Select(g => new { Id = g.Key, Sum = g.Sum(x => x.Total) });
// Chunk(n) splits into batches (great for bulk DB/API calls!)
foreach (var batch in items.Chunk(100)) { /* process 100 at a time */ }
```

**Output:**

```text
tags=[fast,vip], batches of <=100
```

### 2. .NET 8/9 LINQ Additions

**CountBy, AggregateBy, Index:**

```csharp
// .NET 9: zero intermediate groups!
var freq = words.CountBy(w => w);
var sums = tx.AggregateBy(
  x => x.Cat, 0m, (a, x) => a + x.Amt);
foreach (var (i, v) in seq.Index())
  Console.WriteLine($"{i}:{v}");
```

Also in .NET 6+: `DistinctBy`, `MaxBy`, `MinBy`, `Order()`.

### 3. The Multiple Enumeration Trap

**Re-Evaluating Expensive Queries Twice:**

```csharp
// BAD: 'rows' is a deferred IEnumerable -- executes query TWICE!
void SaveReport(IEnumerable<Row> rows)
{
    if (!rows.Any()) return;          // Execution #1
    foreach (var r in rows) Write(r); // Execution #2 (stale or 2x slow!)
}
// FIX: accept IReadOnlyList<Row> or materialize once: var list = rows.ToList();
```

### 4. TryGetNonEnumeratedCount

**Zero-Cost Count Check:**

```csharp
if (seq.TryGetNonEnumeratedCount(
    out int n))
{
  // Instant for List/Array!
  var arr = new T[n];
}
```

### 5. Join, Zip & Set Operations

**Combining, Diffing & Comparing Streams:**

```csharp
var pairs = users.Join(orders, u => u.Id, o => o.Uid, (u, o) => (u.Name, o.Total));
var zipped = new[] { "A", "B" }.Zip([1, 2], (k, v) => $"{k}={v}");
bool same = new[] { 1, 2 }.SequenceEqual([1, 2]);
Console.WriteLine($"{string.Join(", ", zipped)} | eq={same}");
```

**Output:**

```text
A=1, B=2 | eq=True
```

### 6. ToDictionary vs ToLookup

| Type | Dup Keys | Missing Key |
|---|---|---|
| `ToDictionary` | **Throws!** | **Throws!** |
| `ToLookup` | **Grouped** | **Empty seq** |

`ToLookup` is immutable and lock-free after build.

### 7. Lookup vs GroupBy

> [!NOTE]
> Need repeated key lookups across groups? Call `.ToLookup(x => x.Key)` -- unlike `Dictionary`, missing keys return an empty sequence!

### 8. Common Mistakes

- ❌ Enumerating `IEnumerable<T>` 2+ times without `ToList()`.
- ❌ Calling `.ToList()` inside `.Where()` / `.Select()` loops.
- ❌ Using `.Join()` in memory when `ToLookup()` is clearer.

### 9. Key Points

- ✅ Use `.NET 9 CountBy` / `AggregateBy` over `GroupBy`.
- ✅ Use `.Chunk(n)` for API / DB batching.
- ✅ Take `IReadOnlyList<T>` if iterating multiple times.

---

## Page 19 — C# Collections & Frozen Types

*List, Dictionary, HashSet, PriorityQueue & .NET 8 FrozenDictionary*

> [!TIP]
> Use FrozenDictionary for read-heavy static lookup tables!

### 1. Choosing the Right Collection

| Collection | Lookup | Insert | Best Scenario |
|---|---|---|---|
| `List<T>` | `O(1)` by index | `O(1)` amortized | Dynamic ordered sequence (pass capacity if known) |
| `Dictionary<K, V>` | `O(1)` **hash** | `O(1)` amortized | Mutable key-value map (`TryGetValue`!) |
| `HashSet<T>` | `O(1)` **hash** | `O(1)` amortized | Unique items, fast `Contains` & set union/intersect |
| `PriorityQueue<E, P>` | `O(1)` peek min | `O(log n)` | Task scheduling, Dijkstra, top-K heaps |
| `FrozenDictionary<K, V>` | **Fastest** `O(1)` | Build once | Config maps, routing tables, read-only lookups |

### 2. List Capacity & Marshaling

**Pre-Sizing Saves Resizes:**

```csharp
// Pre-alloc avoids doubling copies
var list = new List<int>(1000);
// .NET 8/9 fast Span over List
Span<int> span =
  CollectionsMarshal.AsSpan(list);
```

Never `Add`/`Remove` on `list` while holding `AsSpan()`!

### 3. Fast Dictionary Updates

**Single-Lookup Update:**

```csharp
// 1 hash lookup instead of 2!
ref int count = ref CollectionsMarshal
  .GetValueRefOrAddDefault(
    map, word, out _);
count++;
```

### 4. FrozenDictionary & FrozenSet (.NET 8)

Located in `System.Collections.Frozen`. Pays a small upfront cost to pick optimal hash/length strategies for ultra-fast, thread-safe reads.

**Static Read-Only Lookup Table:**

```csharp
using System.Collections.Frozen;
private static readonly FrozenDictionary<string, int> Codes =
    new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
    {
        ["USD"] = 840, ["EUR"] = 978, ["JPY"] = 392
    }.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);
Console.WriteLine(Codes.GetValueOrDefault("usd", -1));
```

**Output:**

```text
840
```

### 5. Zero-Alloc Span Lookup (.NET 9)

**GetAlternateLookup<ReadOnlySpan<char>> & PriorityQueue:**

```csharp
var map = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
    { ["Admin"] = 1 };
var lookup = map.GetAlternateLookup<ReadOnlySpan<char>>();
bool found = lookup.TryGetValue("role:admin".AsSpan()[5..], out int roleId);
var pq = new PriorityQueue<string, int>();
pq.Enqueue("Low", 5); pq.Enqueue("High", 1);
Console.WriteLine($"found={found}, role={roleId}, top={pq.Dequeue()}");
```

**Output:**

```text
found=True, role=1, top=High
```

### 6. Immutable vs ReadOnly

| Type | Guarantee |
|---|---|
| `IReadOnlyList<T>` | Read-only view |
| `ImmutableArray<T>` | Frozen copy |
| `FrozenSet<T>` | Fast `O(1)` set |

### 7. Public API Return Types

> [!NOTE]
> Return `IReadOnlyList<T>` or `IReadOnlyDictionary<K, V>` instead of mutable `List<T>` on public methods to protect encapsulation.

### 8. Common Mistakes

- ❌ Using `dict.ContainsKey(k)` then `dict[k]` (2 lookups!).
- ❌ Using mutable objects as `Dictionary` keys.
- ❌ Using `List.Contains()` inside loops (`O(n^2)`!).

### 9. Key Points

- ✅ Use `dict.TryGetValue(k, out var v)` always.
- ✅ Pass `StringComparer.OrdinalIgnoreCase` to string maps.
- ✅ Use `FrozenDictionary` for startup static maps.

---

## Page 20 — C# Extensions & Collection Expr

*this Extension Methods & C# 12/13 [1, 2, ..x] Collection Expressions*

> [!TIP]
> Use [] instead of Array.Empty`<T>`() or new List`<T>`()!

### 1. Writing Clean Extension Methods

Static methods in a top-level `static class` whose first parameter has `this` behave like instance methods --even when the target is `null`!

**Null-Safe String & Fluent Extensions:**

```csharp
public static class StringExtensions
{
    public static string OrDefault(this string? s, string fallback)
        => string.IsNullOrWhiteSpace(s) ? fallback : s;
}
string? raw = null;
Console.WriteLine(raw.OrDefault("N/A"));
```

**Output:**

```text
N/A
```

### 2. Resolution Rules

- Instance methods ALWAYS win over extensions.
- Only active if namespace is imported (`using`).
- Cannot access `private` fields.

### 3. C# 12 Collection Expressions & Spread (..)

**Uniform Syntax for Arrays, Lists, Spans & Empty []:**

```csharp
int[] a = [1, 2];
List<int> b = [3, 4];
ReadOnlySpan<int> c = [..a, 99, ..b]; // Spread + stack alloc!
int[] empty = [];                     // Zero-alloc Array.Empty<int>()
ImmutableArray<string> tags = ["api", "v2"];
Console.WriteLine(string.Join("-", c.ToArray()));
```

**Output:**

```text
1-2-99-3-4
```

### 4. Custom CollectionBuilder

**Opt In Your Own Types:**

```csharp
[CollectionBuilder(
  typeof(GridBld), "Create")]
class Grid<T> { /* ... */ }
// Enables: Grid<int> g = [1, 2];
```

### 5. Target Conversions of Collection Expressions

- **T[]:** Array.Empty<T>()
- **List<T>:** Pre-sized List
- **ReadOnlySpan<T>:** Stack / ReadOnly
- **ImmutableArray<T>:** Zero-copy wrap

C# 13 also optimizes `params IEnumerable<T>` / `params ReadOnlySpan<T>` with `[1, 2, 3]` syntax automatically --and `Dictionary` literals are not supported yet (use `new() { [k] = v }`).

### 6. Fluent LINQ Extension

**WhereIf Pattern:**

```csharp
public static IQueryable<T>
  WhereIf<T>(
    this IQueryable<T> q,
    bool cond,
    Expression<Func<T, bool>> p)
  => cond ? q.Where(p) : q;
// Usage: db.Orders.WhereIf(vip, o => o.Vip)
```

### 7. Target Typing Note

> [!NOTE]
> Collection expressions need a target type! `var x =` `[1, 2];` won't compile -- write `int[] x = [1, 2];` or `List<int> x = [1, 2];`.

### 8. Common Mistakes

- ❌ Writing `var x = [1, 2];` (no natural type yet).
- ❌ Polluting `object` or `T` with generic extensions.
- ❌ Putting extension classes in a random sub-namespace.

### 9. Key Points

- ✅ Use `[]` for empty arrays/lists/spans cleanly.
- ✅ Use `[..a, ..b]` to combine collections concisely.
- ✅ Keep extension methods pure and domain-clear.

---

## Page 21 — C# Value Tuples & Deconstruction

*Lightweight Multi-Return (int Id, string Name) & Deconstruct()*

> [!TIP]
> ValueTuple is a mutable struct -- keep it internal or return-only!

### 1. Named Value Tuples

`ValueTuple<T1, T2>` is a stack/inline value type (unlike legacy heap-allocated `System.Tuple`). Element names exist at compile time for readability.

**Multi-Value Return, Equality & Swapping:**

```csharp
(bool ok, int min, int max) Range(ReadOnlySpan<int> s)
    => s.IsEmpty ? (false, 0, 0) : (true, s[0], s[^1]);
var (ok, lo, hi) = Range([3, 7, 9]);
(lo, hi) = (hi, lo); // Clean tuple swap without temp var!
Console.WriteLine($"ok={ok}, lo={lo}, hi={hi}, eq={(1, 2) == (1, 2)}");
```

**Output:**

```text
ok=True, lo=9, hi=3, eq=True
```

### 2. Tuple vs Record

| Feature | ValueTuple | Record |
|---|---|---|
| Public API | **Avoid** | **Great** |
| Naming | Compile-only | Real props |
| Alloc | 0 (value) | Heap (class) |
| JSON | Fields/quirks | First-class |

### 3. C# 12 Tuple Aliasing

**Readable Signatures:**

```csharp
using Geo = (double Lat, double Lon);
Geo home = (37.77, -122.41);
Console.WriteLine(home.Lat);
```

### 4. Custom Deconstruct() on Any Class or Struct

**Adding Destructuring to Existing Types:**

```csharp
public sealed class Rect(int w, int h)
{
    public void Deconstruct(out int width, out int height)
        => (width, height) = (w, h);
}
var (w, _) = new Rect(12, 8); // Discard height with _
// Even works on Dictionary entries: foreach (var (k, v) in dict)
Console.WriteLine($"width={w}");
```

**Output:**

```text
width=12
```

### 5. Extension Deconstruct & Dictionary Iteration

**Deconstruct Anything via Extension Method + Tuple Keys:**

```csharp
public static void Deconstruct(this DateOnly d, out int y, out int m, out int day)
    => (y, m, day) = (d.Year, d.Month, d.Day);
var (year, month, _) = new DateOnly(2026, 12, 13);
var grid = new Dictionary<(int X, int Y), string> { [(1, 2)] = "Wall" };
Console.WriteLine($"{year}-{month} -> {grid[(1, 2)]}");
```

**Output:**

```text
2026-12 -> Wall
```

### 6. Tuple HashKeys & Sort

Tuples implement structural `Equals`, `GetHashCode`, AND `IComparable` (compares element 1, then 2, etc.) -- great for multi-key sorting!

### 7. JSON Warning

> [!NOTE]
> `System.Text.Json` omits fields by default (`Item1`/ `Item2` are fields, not properties!). Always return a `record` from Web APIs.

### 8. Common Mistakes

- ❌ Returning tuples from public library/API contracts.
- ❌ Assuming tuple names survive reflection/JSON.
- ❌ Using legacy `Tuple.Create(...)` heap wrapper.

### 9. Key Points

- ✅ Use `(a, b) = (b, a)` for clean swaps.
- ✅ Use `foreach (var (k, v) in dict)` natively.
- ✅ Use `Deconstruct` + `_` discards for clarity.

---

## Page 22 — C# Index (^) & Range (..)

*From-End Indexing (^1), Slicing (1..4) & Zero-Alloc Span Slices*

> [!TIP]
> arr[1..4] copies an array; span[1..4] is ZERO allocation!

### 1. Index & Range Mechanics

| Index / From End | `[0] / ^5` | `[1] / ^4` | `[2] / ^3` | `[3] / ^2` | `[4] / ^1` |
|---|---|---|---|---|---|
| Value | `"A"` | `"B"` | `"C"` | `"D"` | `"E"` |

**Start Inclusive, End Exclusive:**

```csharp
string[] arr = ["A", "B", "C", "D", "E"];
string last = arr[^1];         // "E" (arr[arr.Length - 1])
string[] mid = arr[1..4];     // ["B", "C", "D"] (allocates new array)
string[] tail = arr[^2..];    // ["D", "E"]
Console.WriteLine($"{last} | {string.Join(",", mid)}");
```

**Output:**

```text
E | B,C,D
```

### 2. Range Types

| Syntax | Type |
|---|---|
| `^1` | `System.Index` |
| `1..4` | `System.Range` |
| `..3` | `0..3` |
| `2..` | `2..^0` |
| `..` | Full slice `0..^0` |

`^0` equals `Length` -- valid as Range end (`1..^0`), throws on single access `arr[^0]`!

### 3. C# 13 Initializer ^ Index

**Assign from End:**

```csharp
var frame = new Buffer
{
  Data = {
    [^1] = 0xFF,
    [^2] = 0x0D
  }
};
```

### 4. Zero-Alloc Slicing with Span / string

**Array Copies vs ReadOnlySpan Window:**

```csharp
string log = "2026-12-13 ERROR Timeout";
ReadOnlySpan<char> view = log.AsSpan();
var date = view[..10];        // Zero heap alloc!
var msg  = view[11..];        // "ERROR Timeout"
// Note: string[1..4] creates a new substring; AsSpan()[1..4] does NOT!
Console.WriteLine($"{date} -> {msg}");
```

**Output:**

```text
2026-12-13 -> ERROR Timeout
```

### 5. Index/Range Variables & Bounds Resolution

**First-Class Index & Range Structs + GetOffsetAndLength:**

```csharp
Index tail = ^2;
Range midRange = 1..^1;
var (offset, len) = midRange.GetOffsetAndLength(arr.Length);
Console.WriteLine($"tail={arr[tail]}, off={offset}, len={len}");
```

**Output:**

```text
tail=D, off=1, len=3
```

On `List<T>`, `list[1..4]` calls `GetRange` (allocates a new `List<T>`), whereas `CollectionsMarshal.AsSpan(list)` `[1..4]` is 0-alloc!

### 6. Custom Slice Support

**Enable .. on Your Type:**

```csharp
public int Length => _len;
public T this[int i] => _d[i];
public MyBuf Slice(int s, int n)
  => new(_d, s, n);
```

### 7. Custom Type Support

> [!NOTE]
> Any class with `Count` or `Length` plus `this[int]` and `Slice(int, int)` automatically supports `^` and `..`!

### 8. Common Mistakes

- ❌ Accessing `arr[^0]` (throws `IndexOutOfRangeException`).
- ❌ Assuming `arr[1..4]` returns a view (it copies!).
- ❌ Using `^` on `List<T>` in hot slices (`GetRange` copies).

### 9. Key Points

- ✅ `^1` is always the last element.
- ✅ Pair `..` with `.AsSpan()` for 0-alloc parsing.
- ✅ Save reusable slices as `Range r = 1..^1;`.

---

## Page 23 — C# IDisposable & using

*Deterministic Cleanup, using Declarations & IAsyncDisposable*

> [!TIP]
> Prefer 'using var' to cut nesting; 'await using' for async streams!

### 1. Deterministic Cleanup vs GC

The GC frees managed memory eventually, NOT file handles, sockets, or DB connections. `using` guarantees `Dispose()` runs even on exceptions (`try/finally`).

**using Declaration (C# 8+) & await using:**

```csharp
public async Task CopyAsync(string src, string dst)
{
    using var reader = File.OpenRead(src);        // Disposed at method end
    await using var writer = File.OpenWrite(dst); // Async flush + close!
    await reader.CopyToAsync(writer);
} // writer.DisposeAsync() then reader.Dispose() run here (LIFO)
```

### 2. Scope Block Control

**Early Release with Braces:**

```csharp
// Release lock/file early
using (var fs = File.Create(p))
{
  fs.Write(bytes);
} // Closed right here!
var text = File.ReadAllText(p);
```

### 3. Dispose Rules Matrix

| Owner | Who Disposes? |
|---|---|
| Created locally | **You (**`using`**)** |
| Injected via DI | **DI Container** |
| `HttpClient` (single) | Keep shared / Factory |
| `DbContext` (Web) | Scoped DI auto-cleans |

### 4. Implementing IDisposable Correctly

**Sealed Class Sync + Async Dispose Pattern:**

```csharp
public sealed class PipeWrapper : IDisposable, IAsyncDisposable
{
    private readonly Stream _stream = new MemoryStream();
    private bool _disposed;
    public void Dispose() { if (!_disposed) { _stream.Dispose(); _disposed = true; } }
    public async ValueTask DisposeAsync()
    {
        if (!_disposed) { await _stream.DisposeAsync(); _disposed = true; }
    }
}
```

### 5. Virtual Dispose(bool) for Unsealed Base Classes

**Classic Inheritance Pattern (When Class Isn't Sealed):**

```csharp
public void Dispose() { Dispose(true); GC.SuppressFinalize(this); }
protected virtual void Dispose(bool disposing)
{
    if (_disposed) return;
    if (disposing) { _managedRes.Dispose(); } // Safe only when disposing==true!
    _disposed = true;
}
```

### 6. SafeHandle > Finalizers

- Avoid raw `~Finalizer()` methods.
- Wrap OS handles in `SafeHandle`.
- `GC.SuppressFinalize(this)` skips finalizer queue. Also dispose `CancellationTokenSource` & `SemaphoreSlim`!

### 7. Idempotency Tip

> [!NOTE]
> `Dispose()` must be safe to call **multiple times** without throwing! Track `_disposed` and never throw from `Dispose()`.

### 8. Common Mistakes

- ❌ Disposing an injected DI service manually.
- ❌ Returning a `Stream` wrapped in `using var` (closed!).
- ❌ Creating `new HttpClient()` in a `using` loop (socket exhaustion!).

### 9. Key Points

- ✅ Use `using var` for clean flat methods.
- ✅ Use `await using` for `IAsyncDisposable`.
- ✅ Use `ObjectDisposedException.ThrowIf` on guards.

---

## Page 24 — C# Span<T> & Zero-Allocation

*ReadOnlySpan`<T>`, stackalloc, Memory`<T>` & SearchValues`<T>`*

> [!TIP]
> Span`<T>` cannot cross await -- use Memory`<T>` for async!

### 1. What Makes Span`<T>` Zero-Alloc?

`Span<T>` is a stack-only `ref struct` holding a pointer + length over any contiguous memory: managed arrays, `string`, `stackalloc`, or unmanaged buffers.

**Parsing CSV Line with Zero Heap Strings:**

```csharp
ReadOnlySpan<char> row = "42,Ada,99.5".AsSpan();
int c1 = row.IndexOf(',');
int id = int.Parse(row[..c1]);             // No substring alloc!
var rest = row[(c1 + 1)..];
int c2 = rest.IndexOf(',');
var name = rest[..c2];                     // Slice over original string
Console.WriteLine($"id={id}, name={name}");
```

**Output:**

```text
id=42, name=Ada
```

### 2. Stack vs Heap Buffers

**stackalloc + ArrayPool:**

```csharp
// Safe small stack buffer
Span<byte> buf = len <= 256
  ? stackalloc byte[len]
  : new byte[len];
// Large reusable heap buf
var rented = ArrayPool<byte>
  .Shared.Rent(4096);
try { /* use rented */ }
finally {
  ArrayPool<byte>.Shared.Return(rented);
}
```

### 3. Span`<T>` vs Memory`<T>` Rules

| Feature | Span`<T>` / ReadOnlySpan`<T>` | Memory`<T>` / ReadOnlyMemory`<T>` |
|---|---|---|
| Type kind | `ref struct` (stack-only!) | Normal `struct` (heap-storable) |
| Async `await` | **Forbidden across await** | **Allowed in async methods** |
| Class fields | **No (unless ref struct)** | **Yes, store as field** |
| Speed | **Fastest (direct ptr+len)** | Call `.Span` when processing |

### 4. SearchValues`<T>` (.NET 8/9)

**SIMD Accelerated Scan:**

```csharp
static readonly SearchValues<char>
  Hex = SearchValues.Create(
    "0123456789ABCDEF");
bool ok = !span
  .ContainsAnyExcept(Hex);
```

### 5. Span.Split (.NET 9) & MemoryMarshal

**Zero-Alloc Span Split, Trim & SequenceEqual:**

```csharp
ReadOnlySpan<char> csv = " a , b , c ";
int count = 0;
foreach (Range r in csv.Split(','))
    if (!csv[r].Trim().IsEmpty) count++;
Span<byte> raw = MemoryMarshal.AsBytes(stackalloc int[] { 1, 2 });
Console.WriteLine($"tokens={count}, bytes={raw.Length}");
```

**Output:**

```text
tokens=3, bytes=8
```

### 6. Async Memory`<T>` + BufferWriter

**Async Stream Read:**

```csharp
Memory<byte> m = new byte[1024];
int n = await stream
  .ReadAsync(m, ct);
ParseHeader(m.Span[..n]);
```

### 7. .NET 9 SearchValues

> [!NOTE]
> .NET 9 extends `SearchValues.Create(["ERR",` `"WARN"])` to match **multiple substrings** via vectorized Teddy/Aho-Corasick!

### 8. Common Mistakes

- ❌ Using `stackalloc` inside a loop (stack overflow!).
- ❌ Rented `ArrayPool` buffer not returned in `finally`.
- ❌ Trying to pass `Span<T>` into `async` or lambdas.

### 9. Key Points

- ✅ Use `ReadOnlySpan<char>` for parsers/validators.
- ✅ Pass `Memory<T>` across `await`, then `.Span`.
- ✅ Cache `SearchValues<T>` in `static readonly` fields.

---

## Page 25 — C# async & await Internals

*State Machines, Task vs ValueTask & Why async void Kills Apps*

> [!TIP]
> Never block on async (.Result/.Wait) and NEVER use async void!

### 1. How async/await Works

```mermaid
flowchart LR
    N0["Call Async() — (Sync until 1st await)"] --> N1["Incomplete? — (Yields thread!)"]
    N1 --> N2["OS I/O Completes — (IOCP / epoll)"]
    N2 --> N3["ThreadPool — (Resumes state)"]
```

**Non-Blocking I/O Async Method:**

```csharp
public async Task<User?> FetchUserAsync(int id, CancellationToken ct)
{
    using var res = await _http.GetAsync($"/users/{id}", ct);
    if (!res.IsSuccessStatusCode) return null;
    return await res.Content.ReadFromJsonAsync<User>(ct);
}
```

### 2. ConfigureAwait(false)

- ASP.NET Core has **no** `SynchronizationContext`.
- UI apps (WPF/MAUI) marshal back to UI thread.
- Libraries should use `.ConfigureAwait(false)`.

**Library Best Practice:**

```csharp
var data = await _io
  .ReadAsync(ct)
  .ConfigureAwait(false);
```

### 3. Why async void Is Deadly

**Uncatchable Crash:**

```csharp
// BAD: caller cannot await
// & exceptions crash process!
async void SaveBad() =>
  await db.SaveChangesAsync();
// GOOD: return Task
async Task SaveOk() =>
  await db.SaveChangesAsync();
```

### 4. Task vs ValueTask

| Aspect | Task / Task`<T>` | ValueTask / ValueTask`<T>` |
|---|---|---|
| Allocation | Heap object (except cached bool/0) | **Zero alloc on synchronous hit!** |
| Await multiple times? | **Yes, safely reusable** | **NO! Await once only!** |
| `.GetAwaiter().GetResult()` | Blocks (still avoid!) | **Undefined if not completed!** |
| When to use | Default for 95% of async APIs | Hot caches, `IAsyncEnumerator`, sockets |

### 5. Async Streams (IAsyncEnumerable`<T>`)

**Streaming Paginated Results Lazily:**

```csharp
async IAsyncEnumerable<Row> FetchAllAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    int page = 0;
    while (await HasMoreAsync(page, ct))
        foreach (var r in await GetPageAsync(page++, ct)) yield return r;
}
```

### 6. TaskCompletionSource

**Wrap Callback as Task:**

```csharp
var tcs = new TaskCompletionSource
  <string>(TaskCreationOptions
    .RunContinuationsAsynchronously);
onMsg += s => tcs.TrySetResult(s);
return await tcs.Task;
```

### 7. Eliding async/await

> [!NOTE]
> Simple pass-through? `return repo.GetAsync(id);` avoids a state machine -- BUT keep `async/await` inside `using` or `try/catch`!

### 8. Common Mistakes

- ❌ Calling `.Result` or `.Wait()` (ThreadPool starvation / deadlocks!).
- ❌ Using `async void` outside top-level UI event handlers.
- ❌ Awaiting a `ValueTask` twice or calling `.AsTask()` late.

### 9. Key Points

- ✅ Go async all the way down (`Async` suffix).
- ✅ Always accept `CancellationToken ct = default`.
- ✅ Default to `Task`; use `ValueTask` only on hot caches.

---

## Page 26 — C# Parallel Tasks & Channels

*Task.WhenAll, .NET 9 WhenEach, CancellationToken & Channel`<T>`*

> [!TIP]
> Bound I/O fan-outs with ForEachAsync or SemaphoreSlim!

### 1. Concurrent Fan-Out: WhenAll & .NET 9 WhenEach

**Wait All vs Process As Each Finishes (.NET 9):**

```csharp
// 1. Run independent I/O concurrently
var t1 = GetProfileAsync(id, ct);
var t2 = GetOrdersAsync(id, ct);
await Task.WhenAll(t1, t2);
var (profile, orders) = (await t1, await t2);
// 2. .NET 9 Task.WhenEach: stream tasks in completion order!
await foreach (var done in Task.WhenEach(tasks).WithCancellation(ct))
    Process(await done);
```

### 2. Bounded Parallel.ForEachAsync

**Throttle Concurrent Work:**

```csharp
var opts = new ParallelOptions
{
  MaxDegreeOfParallelism = 8,
  CancellationToken = ct
};
await Parallel.ForEachAsync(
  urls, opts, async (u, tok) =>
  await PingAsync(u, tok));
```

### 3. Timeouts & Linked Tokens

**Timeout + Caller Cancel:**

```csharp
using var cts = CancellationTokenSource
  .CreateLinkedTokenSource(ct);
cts.CancelAfter(
  TimeSpan.FromSeconds(5));
await DoWorkAsync(cts.Token);
```

### 4. System.Threading.Channels (Producer / Consumer)

`Channel<T>` is the modern async-native queue for background pipelines with built-in backpressure.

**Bounded Channel Pipeline:**

```csharp
var ch = Channel.CreateBounded<Job>(new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.Wait // Applies backpressure!
});
await ch.Writer.WriteAsync(new Job(1), ct);  // Producer
ch.Writer.Complete();
await foreach (var job in ch.Reader.ReadAllAsync(ct)) { Handle(job); }
```

### 5. Async Concurrency Patterns

| API | Best Scenario | Cancellation Behavior |
|---|---|---|
| `Task.WhenAll` | Fixed set of independent I/O calls | Waits all; throws 1st error |
| `Task.WhenEach` (.NET 9) | Stream completions as ready | Respects `WithCancellation` |
| `Parallel.ForEachAsync` | Bounded fan-out over `N` items | Stops scheduling new items |
| `Task.WaitAsync(t, ct)` | Timeout on any `Task` | Throws `TimeoutException` |

Set `SingleReader = true` / `SingleWriter = true` on `ChannelOptions` when only 1 producer/consumer runs for extra speed.

### 6. CPU vs I/O Parallelism

- **I/O**: `Task.WhenAll`, `ForEachAsync`.
- **CPU**: `Parallel.ForEach` / `PLINQ`.
- Never wrap DB calls in `Task.Run`!

**Channel TryWrite:**

```csharp
if (!ch.Writer.TryWrite(job))
  await ch.Writer.WriteAsync(job, ct);
```

### 7. WhenAll Exception Note

> [!NOTE]
> `await Task.WhenAll(...)` rethrows only the first exception! Inspect `whenAllTask.Exception?.InnerExceptions` to see all.

### 8. Common Mistakes

- ❌ Launching 10,000 `Task.WhenAll` HTTP calls unbounded.
- ❌ Forgetting `using` on `CancellationTokenSource`.
- ❌ Using `Task.Run` inside ASP.NET request handlers.

### 9. Key Points

- ✅ Use `Parallel.ForEachAsync` for bounded I/O loops.
- ✅ Use `Channel.CreateBounded<T>` for async queues.
- ✅ Use `Task.WhenEach` (.NET 9) for streaming completions.

---

## Page 27 — C# File I/O & System.Text.Json

*Async File Streams, JSON Options & AOT-Safe Source Generators*

> [!TIP]
> Use [JsonSerializable] source gen for fast startup & Native AOT!

### 1. Modern File & Path I/O

**Async Read/Write + Path:**

```csharp
var path = Path.Combine(
  AppContext.BaseDirectory, "a.txt");
await File.WriteAllTextAsync(
  path, "Hello", ct);
await foreach (var ln in
  File.ReadLinesAsync(path, ct))
{
  Console.WriteLine(ln);
}
```

`File.ReadLinesAsync` streams line-by-line (low RAM!) unlike `ReadAllLinesAsync`.

### 2. System.Text.Json & Web Defaults

**CamelCase Serialization & Attributes:**

```csharp
using System.Text.Json;
public record Item(int Id, string Name);
// .NET 8+: JsonSerializerOptions.Web = camelCase + case-insensitive
var opts = JsonSerializerOptions.Web;
string json = JsonSerializer.Serialize(new Item(1, "Pen"), opts);
var item = JsonSerializer.Deserialize<Item>(json, opts);
Console.WriteLine(json);
```

**Output:**

```text
{"id":1,"name":"Pen"}
```

### 3. JSON Source Generator (Zero Reflection)

Generates serialization code at compile time -- eliminates startup reflection, reduces allocations, and is required for **Native AOT**.

**Compile-Time JsonSerializerContext:**

```csharp
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(Item))]
[JsonSerializable(typeof(List<Item>))]
internal partial class AppJsonCtx : JsonSerializerContext { }
string s = JsonSerializer.Serialize(new Item(2, "Cup"), AppJsonCtx.Default.Item);
```

### 4. JsonNode vs JsonDocument

| API | Mode |
|---|---|
| `JsonDocument` | Read-only, pooled (`using`) |
| `JsonNode` | Mutable DOM tree |
| `Utf8JsonReader` | Zero-alloc forward |

### 5. Streaming JSON & RandomAccess

**Async Array Streaming & JsonNode Mutation:**

```csharp
await using var stream = File.OpenRead("items.json");
await foreach (var x in
    JsonSerializer.DeserializeAsyncEnumerable<Item>(stream, opts, ct))
    Process(x); // Constant memory even on 1 GB JSON arrays!
var node = JsonNode.Parse("{\"ok\":false}")!;
node["ok"] = true;
Console.WriteLine(node.ToJsonString());
```

**Output:**

```text
{"ok":true}
```

### 6. JSON Attributes & Streams

- `[JsonPropertyName("id")]`
- `[JsonIgnore]` (omit secrets)
- `[JsonPolymorphic]` (subtypes)
- `RandomAccess.ReadAsync` (lock-free offset I/O)

### 7. Options Reuse Tip

> [!NOTE]
> **Always** cache and reuse `JsonSerializerOptions` in a `static readonly` field! Creating `new` `JsonSerializerOptions()` per call kills perf.

### 8. Common Mistakes

- ❌ Instantiating `new JsonSerializerOptions()` inside a loop.
- ❌ Reading multi-GB files with `File.ReadAllTextAsync`.
- ❌ Hardcoding `/` or `\` instead of `Path.Combine`.

### 9. Key Points

- ✅ Use `JsonSerializerOptions.Web` for standard JSON.
- ✅ Register `AppJsonCtx.Default` in Minimal APIs.
- ✅ Use `File.ReadLinesAsync` for large text files.

---

## Page 28 — C# Date, TimeProvider & Regex

*DateOnly, TimeOnly, Testable TimeProvider & [GeneratedRegex]*

> [!TIP]
> Inject TimeProvider instead of calling DateTime.UtcNow directly!

### 1. DateOnly & TimeOnly

**No Midnight/TZ Bugs:**

```csharp
var bday = new DateOnly(1998, 5, 14);
var open = new TimeOnly(9, 0);
var close = open.AddHours(8);
bool ok = new TimeOnly(11, 30)
  .IsBetween(open, close);
Console.WriteLine($"{bday:yyyy-MM-dd}");
Console.WriteLine($"Open now: {ok}");
```

**Output:**

```text
1998-05-14
Open now: True
```

Maps cleanly to SQL `date` and `time` in EF Core 8+.

### 2. Testable TimeProvider (.NET 8+)

**Abstracting Clock & Timers for Deterministic Tests:**

```csharp
// Program.cs: builder.Services.AddSingleton(TimeProvider.System);
public sealed class TokenService(TimeProvider time)
{
    public bool IsExpired(DateTimeOffset exp) => time.GetUtcNow() >= exp;
}
// In xUnit (Microsoft.Extensions.TimeProvider.Testing):
var fake = new FakeTimeProvider(DateTimeOffset.Parse("2026-01-01T00:00Z"));
fake.Advance(TimeSpan.FromMinutes(30)); // No Task.Delay flaky tests!
```

### 3. [GeneratedRegex] Source Generator

Generates an optimized, backtrack-free (with `NonBacktracking`) C# state machine at compile time -- zero runtime Regex JIT and AOT-safe!

**Compile-Time Regex + Span Support:**

```csharp
public static partial class Patterns
{
    [GeneratedRegex(@"^[A-Z]{2}-\d{4}$",
        RegexOptions.IgnoreCase, matchTimeoutMilliseconds: 200)]
    public static partial Regex OrderCode();
}
bool valid = Patterns.OrderCode().IsMatch("ab-1234".AsSpan());
```

### 4. DateTime vs Offset

| Type | Use For |
|---|---|
| `DateTimeOffset` | UTC instants/logs |
| `DateOnly` | Birthdays, invoices |
| `TimeOnly` | Store hours, alarms |
| `DateTime.Now` | **Avoid in backends!** |

### 5. Monotonic Timestamps & Zero-Alloc Regex

**High-Res Elapsed Time, Timers & ValueMatch Loop:**

```csharp
long t0 = TimeProvider.System.GetTimestamp();
using var timer = time.CreateTimer(_ => Refresh(),
    null, TimeSpan.FromMinutes(1), Timeout.InfiniteTimeSpan);
TimeSpan elapsed = TimeProvider.System.GetElapsedTime(t0);
foreach (ValueMatch m in
    Patterns.OrderCode().EnumerateMatches(span)) { /* 0 alloc */ }
```

### 6. ISO 8601 & TimeZoneInfo

Format API dates with `dt.ToString("O")` (`2026-12-13T18:30:00Z`). Convert for UI using IANA IDs (`"America/New_York"`) via `TimeZoneInfo`.

### 7. ReDoS Protection

> [!NOTE]
> Always set a `matchTimeout` or `RegexOptions.NonBacktracking` on user-supplied strings to prevent catastrophic ReDoS CPU spikes.

### 8. Common Mistakes

- ❌ Using `DateTime.Now` (breaks across server timezones).
- ❌ Using `new Regex(...)` per request instead of static/gen.
- ❌ Calling `Thread.Sleep` in tests instead of `FakeTimeProvider`.

### 9. Key Points

- ✅ Store timestamps as UTC `DateTimeOffset`.
- ✅ Inject `TimeProvider` for clock & timer testability.
- ✅ Use `[GeneratedRegex]` on `partial` methods.

---

## Page 29 — C# Dependency Injection

*Singleton, Scoped, Transient, Keyed Services & Captive Trap*

> [!TIP]
> NEVER inject a Scoped service into a Singleton (Captive Trap)!

### 1. Service Lifetimes Compared

| Lifetime | Created | Disposed | Typical Examples |
|---|---|---|---|
| `AddSingleton` | Once per app lifetime | App shutdown | Caches, `TimeProvider`, config, `HttpClient` |
| `AddScoped` | Once per HTTP request | End of request | `DbContext`, user context, Unit of Work |
| `AddTransient` | Every time requested | End of scope | Lightweight stateless validators/mappers |

**Registering & Keyed Services (.NET 8+):**

```csharp
builder.Services.AddScoped<IOrderRepo, EfOrderRepo>();
builder.Services.AddKeyedSingleton<ICache, RedisCache>("redis");
// Inject keyed service: public Api([FromKeyedServices("redis")] ICache c)
```

### 2. DI Resolution Flow

```mermaid
flowchart TB
    L0["Root Provider (Singleton)"]
    L0 --> L1["Request Scope (Scoped)"]
    L1 --> L2["Call Site (Transient)"]
```

Validate scopes on startup (`ValidateOnBuild = true` runs in Development automatically!).

### 3. Factory & TryAdd Helpers

**Library Safe Registration:**

```csharp
// Only adds if missing:
services.TryAddScoped<IFoo, Foo>();
// Multiple impls -> IEnumerable<T>
services.AddSingleton<IRule, R1>();
services.AddSingleton<IRule, R2>();
```

### 4. The Captive Dependency Trap!

If a **Singleton** captures a **Scoped** service (like `DbContext`) in its constructor, that `DbContext` stays alive forever -- causing stale data, memory leaks, and thread-safety crashes!

**Fixing Singleton -> Scoped with IServiceScopeFactory:**

```csharp
public sealed class CleanupWorker(IServiceScopeFactory scopes) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await db.PurgeExpiredAsync(ct);
    }
}
```

### 5. Module Registration & Typed HttpClient

**Clean IServiceCollection Feature Extension + Socket-Safe HttpClient:**

```csharp
public static IServiceCollection AddBilling(
    this IServiceCollection s, IConfiguration cfg)
{
    s.AddHttpClient<StripeClient>(c => c.BaseAddress = new(cfg["Stripe:Url"]!));
    return s.AddScoped<IBillingService, BillingService>();
}
```

### 6. Keyed & Decorator DI

Note: `AddHttpClient<T>()` registers `T` as **Transient** while pooling `HttpMessageHandler` instances safely for 2 min!

### 7. Scope Validation

> [!NOTE]
> Enable `options.ValidateScopes = true;` & `ValidateOnBuild = true;` in CI tests to catch captive/missing DI bindings immediately.

### 8. Common Mistakes

- ❌ Injecting `DbContext` (Scoped) into Singleton / `BackgroundService`.
- ❌ Using Service Locator (`sp.GetService()`) everywhere.
- ❌ Registering disposable `Transient` objects infinitely on root.

### 9. Key Points

- ✅ Use constructor injection for clear dependencies.
- ✅ Use `IServiceScopeFactory` inside `BackgroundService`.
- ✅ Use `[FromKeyedServices]` (.NET 8+) over marker types.

---

## Page 30 — C# Minimal APIs & TypedResults

*MapGroup, Parameter Binding, Endpoint Filters & TypedResults*

> [!TIP]
> Return TypedResults so endpoints are testable & OpenAPI-ready!

### 1. Clean Minimal API Endpoint Group

**Program.cs / OrderEndpoints.cs:**

```csharp
var api = app.MapGroup("/api/orders").WithTags("Orders")
    .RequireAuthorization();
api.MapGet("/{id:int}", async Task<Results<Ok<OrderDto>, NotFound>> (
    int id, IOrderRepo repo, CancellationToken ct) =>
{
    var order = await repo.FindAsync(id, ct);
    return order is not null ? TypedResults.Ok(order) : TypedResults.NotFound();
});
api.MapPost("/", (CreateOrder req, IOrderRepo repo) =>
    TypedResults.Created($"/api/orders/{req.Id}", req));
api.MapPut("/{id:int}", (int id, UpdateOrder req) => TypedResults.NoContent());
```

### 2. Parameter Binding Sources

| Attr / Type | Source |
|---|---|
| `int id` | Route or Query |
| `[FromQuery]` | Query string |
| `[FromHeader]` | HTTP Header |
| `CreateOrder` | JSON Body |
| `IOrderRepo` | DI Container |
| `[AsParameters]` | Group params |

### 3. Why TypedResults Beats Results

| Aspect | `Results.Ok(...)` | `TypedResults.Ok(...)` |
|---|---|---|
| Return type | Opaque `IResult` interface | Concrete `Ok<T>` / `Results<Ok<T>, NotFound>` |
| OpenAPI / Swagger | Needs manual `.Produces<T>()` | **Auto-inferred status codes & schema!** |
| Unit Testing | Must cast/execute `HttpContext` | **Direct assert** `res.Result is Ok<OrderDto>`**!** |

### 4. Endpoint Filter (IEndpointFilter)

**Cross-Cutting Validation:**

```csharp
api.AddEndpointFilter(async (ctx, next) =>
{
  // Run before handler
  var res = await next(ctx);
  return res;
});
```

### 5. [AsParameters], Filters & Rate Limiting

**Bundling Query Args, Validation Filter & Output Cache:**

```csharp
public record PageQuery(int Page = 1, int Size = 20, string? Q = null);
api.MapGet("/", ([AsParameters] PageQuery q, IOrderRepo r) => r.SearchAsync(q))
    .RequireRateLimiting("fixed")
    .CacheOutput(p => p.Expire(TimeSpan.FromSeconds(30)));
api.MapDelete("/{id:int}", async (int id, IOrderRepo r) =>
    await r.DeleteAsync(id) ? TypedResults.NoContent() : TypedResults.NotFound());
```

### 6. Route Constraints & Docs

- `{id:int}`, `{uid:guid}`
- `{slug:minlength(3)}`
- `.WithSummary("Get order")`
- `.ProducesProblem(400)`

### 7. .NET 9 Built-In OpenAPI

> [!NOTE]
> .NET 9 ships `Microsoft.AspNetCore.OpenApi` natively: `builder.Services.AddOpenApi();` + `app.MapOpenApi();` with zero Swashbuckle needed!

### 8. Common Mistakes

- ❌ Cramming 50 endpoints directly into `Program.cs`.
- ❌ Returning `Results.Ok()` instead of `TypedResults`.
- ❌ Forgetting `CancellationToken` on DB endpoints.

### 9. Key Points

- ✅ Organize routes via `MapGroup` extension methods.
- ✅ Use `Results<T1, T2>` union return types.
- ✅ Enable `AddProblemDetails()` for RFC 9457 errors.

---

## Page 31 — C# Middleware & ExceptionHandler

*Request Pipeline Ordering & .NET 8+ IExceptionHandler*

> [!TIP]
> Middleware order matters: ExceptionHandler first, Auth before Endpoints!

### 1. ASP.NET Core Pipeline Flow

```mermaid
flowchart LR
    N0["Request — (Kestrel)"] --> N1["Exception — Handler"]
    N1 --> N2["CORS & Routing"]
    N2 --> N3["AuthN & AuthZ"]
    N3 --> N4["Minimal API — Endpoint"]
```

Each middleware runs code **before** `await next(ctx)`, passes control down, then runs code **after** `next(ctx)` as the response unwinds.

### 2. Inline & Custom Middleware

**Timing Middleware:**

```csharp
app.Use(async (ctx, next) =>
{
  var sw = Stopwatch.StartNew();
  await next(ctx);
  log.LogDebug("{Ms}ms",
    sw.ElapsedMilliseconds);
});
```

### 3. Pipeline Ordering Rules

1. `UseExceptionHandler()`
2. `UseHttpsRedirection()`
3. `UseCors()`
4. `UseAuthentication()`
5. `UseAuthorization()`
6. `MapGet` / `MapControllers`

### 4. Global IExceptionHandler (.NET 8+)

**Clean Centralized Error Mapping to ProblemDetails:**

```csharp
public sealed class GlobalExHandler(IProblemDetailsService pds) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext ctx, Exception ex, CancellationToken ct)
    {
        ctx.Response.StatusCode = ex is DomainNotFoundException ? 404 : 500;
        return await pds.TryWriteAsync(new() { HttpContext = ctx, Exception = ex });
    }
}
// Program.cs: builder.Services.AddProblemDetails()
//     .AddExceptionHandler<GlobalExHandler>();
// app.UseExceptionHandler(); // Must be at the top of pipeline!
```

### 5. Typed Class Middleware & Branching

**Scoped-Safe IMiddleware & Conditional UseWhen Pipeline:**

```csharp
public sealed class TenantMiddleware(ITenantResolver resolver) : IMiddleware
{
    public Task InvokeAsync(HttpContext ctx, RequestDelegate next)
        { resolver.Bind(ctx); return next(ctx); }
}
app.UseWhen(c => c.Request.Path.StartsWithSegments("/api"),
    b => b.UseMiddleware<TenantMiddleware>());
```

### 6. Short-Circuiting & TraceId

- Check `!ctx.Response.HasStarted`.
- Return early without `next(ctx)` to short-circuit.
- `ProblemDetails` adds `traceId`!

### 7. Chaining Handlers

> [!NOTE]
> You can register multiple `IExceptionHandler`s! Return `false` from `TryHandleAsync` to pass unhandled exceptions to the next handler.

### 8. Common Mistakes

- ❌ Writing headers/body after `await next()` if response started.
- ❌ Putting `UseAuthorization()` before `UseAuthentication()`.
- ❌ Calling `UseExceptionHandler()` WITHOUT `AddProblemDetails()` / handler.

### 9. Key Points

- ✅ Use `IExceptionHandler` instead of custom `try/` `catch` middleware.
- ✅ Return standard RFC 9457 `ProblemDetails` JSON.
- ✅ Never leak stack traces in Production responses.

---

## Page 32 — C# Entity Framework Core 8/9

*DbContext, AsNoTracking, ExecuteUpdateAsync & Complex Types*

> [!TIP]
> Use AsNoTracking() on all read-only queries for 2x speed!

### 1. DbContext Setup & Read-Only Queries

**AppDbContext & Fast Read Query:**

```csharp
public sealed class AppDbContext(DbContextOptions<AppDbContext> opts)
    : DbContext(opts)
{
    public DbSet<Product> Products => Set<Product>();
}
// Read-only: skip snapshot ChangeTracker overhead!
var items = await db.Products.AsNoTracking()
    .Where(p => p.InStock).Select(p => new ProductDto(p.Id, p.Name)).ToListAsync(ct);
```

### 2. EF Core 8/9 Features

- ✅ `[ComplexType]` value objects
- ✅ Native `List<string>` columns
- ✅ `DateOnly` / `TimeOnly` mapping
- ✅ Raw SQL to DTOs (`SqlQuery<T>`)

### 3. Tracking vs NoTracking

| Mode | Use When |
|---|---|
| Tracked (default) | Read -> modify -> `SaveChanges` |
| `AsNoTracking()` | Read-only API GETs |
| `...IdentityResolution()` | Read graphs w/ shared refs |

### 4. Bulk ExecuteUpdateAsync & ExecuteDeleteAsync

Executes a single `UPDATE` / `DELETE` statement directly in SQL without loading 10,000 entities into RAM!

**Single-Roundtrip Set-Based SQL:**

```csharp
int updated = await db.Products
    .Where(p => p.Category == "Sale")
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, p => p.Price * 0.9m), ct);
await db.Logs.Where(l => l.CreatedAt < cutoff).ExecuteDeleteAsync(ct);
```

### 5. Complex Types & Raw SqlQuery`<T>`

**Inline Value Objects & EF 8+ Unmapped SQL DTO Queries:**

```csharp
[ComplexType] public record Address(string City, string Zip); // ShipTo_City
public sealed class OrderCfg : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> b)
        => b.Property(o => o.Sku).HasMaxLength(32).IsRequired();
}
var stats = await db.Database.SqlQuery<StatDto>(
    $"SELECT Region, COUNT(*) AS Cnt FROM Orders GROUP BY Region").ToListAsync(ct);
```

### 6. Concurrency & Tracker Clear

**Prevent Lost Updates:**

```csharp
[Timestamp]
public byte[] Ver { get; set; } = [];
// Batch loop cleanup:
db.ChangeTracker.Clear();
```

### 7. Bypass Warning

> [!NOTE]
> `ExecuteUpdateAsync` / `ExecuteDeleteAsync` bypass the `ChangeTracker` and `SaveChanges` interceptors! Keep tracked entities synced.

### 8. Common Mistakes

- ❌ Sharing one `DbContext` across parallel `Task.WhenAll`.
- ❌ Loading entire entity just to `.Select()` 2 columns.
- ❌ Calling `.AsEnumerable()` early (runs filter in C# RAM!).

### 9. Key Points

- ✅ Keep `DbContext` **Scoped** (1 per request).
- ✅ Always project to DTOs with `.Select()`.
- ✅ Use `ExecuteUpdateAsync` for bulk updates.

---

## Page 33 — C# EF Core Perf & Migrations

*Fixing N+1 Queries, Split Queries, Compiled Queries & Migrations*

> [!TIP]
> Never turn on Lazy Loading blindly -- it causes silent N+1 queries!

### 1. Solving the N+1 Query Problem

Looping over 100 orders and accessing `order.Items` with lazy loading fires **101 SQL queries**! Fix it with `.Select()` projection (best) or `.Include()`.

**Projection Beats Include() + Prevents Cartesian Explosion:**

```csharp
// 1. BEST: fetch only needed columns in 1 SQL query
var list = await db.Orders.AsNoTracking()
    .Select(o => new OrderSum(o.Id, o.Items.Count, o.Customer.Name)).ToListAsync(ct);
// 2. When loading multiple child collections, avoid huge JOIN duplication:
var full = await db.Orders.Include(o => o.Items).Include(o => o.Payments)
    .AsSplitQuery().FirstOrDefaultAsync(o => o.Id == id, ct);
```

### 2. Migrations CLI Workflow

**Terminal — EF Core Tools:**

```bash
$ dotnet ef migrations add Init
$ dotnet ef migrations script
  --idempotent -o m.sql
$ dotnet ef database update
$ dotnet ef dbcontext info
```

Generate idempotent SQL scripts (`--idempotent`) for safe production CI/CD deploys!

### 3. Diagnostics & Tagging

**SQL Log Correlation:**

```csharp
var rows = await db.Users
  .TagWith("GET /users/active")
  .Where(u => u.Active)
  .ToListAsync(ct);
// Adds SQL comment in profiler!
```

Enable `.LogTo(Console.WriteLine,` `LogLevel.Information)` in Dev to spot slow queries early.

### 4. Compiled Queries & DbContext Pooling

**Skip LINQ Expression Translation on Hot Queries:**

```csharp
private static readonly Func<AppDbContext, int, Task<User?>> _byId =
    EF.CompileAsyncQuery((AppDbContext db, int id) =>
        db.Users.AsNoTracking().FirstOrDefault(u => u.Id == id));
// Also pool DbContext instances in Program.cs (~20% faster allocations):
builder.Services.AddDbContextPool<AppDbContext>(o => o.UseNpgsql(connStr));
```

### 5. Fast Keyset Pagination & Global Query Filters

**O(1) Seek Pagination & Soft Delete Filter:**

```csharp
var page = await db.Orders.AsNoTracking()
    .Where(o => o.Id > lastSeenId).OrderBy(o => o.Id).Take(25).ToListAsync(ct);
// Soft delete filter in OnModelCreating (bypass with .IgnoreQueryFilters()):
modelBuilder.Entity<Order>().HasQueryFilter(o => !o.IsDeleted);
```

### 6. Perf Tuning Matrix

| Bottleneck | Fix |
|---|---|
| N+1 calls | `.Select()` / `.Include()` |
| Big JOINs | `.AsSplitQuery()` |
| Deep `Skip` | Keyset `Id > last` |
| Bulk seed | Batch + 1 `SaveChanges` |

Disable change tracking globally via `UseQueryTrackingBehavior(NoTracking)` for read-heavy microservices.

### 7. Pagination Tip

> [!NOTE]
> Always pair `.Skip(n).Take(k)` with deterministic `.OrderBy(x => x.Id)` -- or use keyset pagination (`Where(x => x.Id > lastId)`) at scale!

### 8. Common Mistakes

- ❌ Running `db.Database.Migrate()` concurrently on 10 API pods.
- ❌ Multiple `.Include()` chains without `.AsSplitQuery()`.
- ❌ Calling `SaveChangesAsync()` inside a `foreach` loop.

### 9. Key Points

- ✅ Prefer `.Select()` DTOs over `.Include()` graphs.
- ✅ Use `.TagWith()` to trace slow queries in DB logs.
- ✅ Batch inserts and call `SaveChangesAsync()` once.

---

## Page 34 — C# Config & IOptions<T>

*IConfiguration, Options Pattern, DataAnnotations & ValidateOnStart*

> [!TIP]
> Always call ValidateOnStart() so bad config fails fast at boot!

### 1. Strongly Typed Options + Startup Validation

**Fail-Fast Options Registration:**

```csharp
public sealed class JwtOptions
{
    public const string Section = "Jwt";
    [Required, MinLength(32)] public string SigningKey { get; set; } = "";
    [Range(1, 1440)] public int ExpiryMinutes { get; set; } = 60;
}
// Program.cs:
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.Section)
    .ValidateDataAnnotations().ValidateOnStart();
```

### 2. Config Precedence

1. `appsettings.json`
2. `appsettings.{Env}.json`
3. User Secrets (Dev)
4. Env Vars (`Jwt__Key`)
5. CLI `--Jwt:Key=val` Later sources override earlier ones automatically at startup.

### 3. Local Secrets Workflow

**Terminal — User Secrets (Dev Only):**

```bash
$ dotnet user-secrets init
$ dotnet user-secrets set
  "Jwt:SigningKey" "dev-secret..."
```

Stored outside the Git repo so secrets never leak!

### 4. IOptions vs IOptionsSnapshot vs IOptionsMonitor

| Interface | DI Lifetime | Hot Reload? | Best Use Case |
|---|---|---|---|
| `IOptions<T>` | Singleton | No (read once) | Static startup settings (fastest) |
| `IOptionsSnapshot<T>` | Scoped | **Yes (per request)** | Request-consistent reloadable flags |
| `IOptionsMonitor<T>` | Singleton | **Yes (OnChange event)** | Background services & singletons needing live updates |

### 5. Custom Rules, Named Options & Live OnChange

**Cross-Field Validation, Named Instances & Live Reload Callback:**

```csharp
builder.Services.AddOptions<SmtpOpts>("Primary").BindConfiguration("Smtp:Primary")
    .Validate(o => !o.UseTls || o.Port is 465 or 587, "TLS requires port 465/587")
    .ValidateOnStart();
// Listen for live config reloads in Singletons:
monitor.OnChange((opts, name) => log.LogInformation("Reloaded {Name}", name));
```

### 6. Env Var & JSON Mapping

**Docker / Linux Safe:**

```csharp
# Double underscore = :
Jwt__SigningKey=prod-key
Jwt__ExpiryMinutes=30
```

Use `cfg.GetRequiredSection("Jwt")` to fail fast if missing.

> [!NOTE]
> On Linux containers, env vars are case-insensitive during .NET binding, and `__` always maps nested keys.

### 7. Source Gen Validator

> [!NOTE]
> .NET 8+ `[OptionsValidator] partial class` `ValidateJwt : IValidateOptions<JwtOptions> {}` generates AOT-safe zero-reflection validation!

### 8. Common Mistakes

- ❌ Injecting `IConfiguration["Key"]` raw strings everywhere.
- ❌ Injecting `IOptionsSnapshot<T>` into a Singleton (captive!).
- ❌ Committing prod API keys into `appsettings.json`.

### 9. Key Points

- ✅ Group config into POCO `*Options` classes.
- ✅ Use `.ValidateDataAnnotations().ValidateOnStart()`.
- ✅ Use `__` double-underscore in Docker env vars.

---

## Page 35 — C# Logging & OpenTelemetry

*Structured ILogger, [LoggerMessage], Serilog & OTel Observability*

> [!TIP]
> NEVER use $"..." inside ILogger -- use message templates {Id}!

### 1. Structured Templates vs String Interpolation

**Queryable JSON Fields vs Flat Strings:**

```csharp
// BAD: loses structured fields AND allocates string even when LogLevel is off!
log.LogInformation($"Order {orderId} paid {amount}");
// GOOD: preserves 'OrderId' & 'Amount' as searchable JSON properties!
log.LogInformation("Order {OrderId} paid {Amount}", orderId, amount);
```

### 2. Zero-Alloc [LoggerMessage]

**Source-Generated Logging:**

```csharp
public static partial class Log
{
  [LoggerMessage(
    Level = LogLevel.Information,
    Message = "Paid {Id}")]
  public static partial void Paid(
    this ILogger l, int id);
}
```

### 3. Log Levels Guide

| Level | When |
|---|---|
| `Debug` | Dev diagnostics |
| `Information` | Key domain milestones |
| `Warning` | Recoverable anomalies |
| `Error` | Failed request/op |
| `Critical` | App-wide outage |

### 4. OpenTelemetry Tracing, Metrics & Serilog

**Unified Logs, Traces (ActivitySource) & Metrics (Meter):**

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation().AddOtlpExporter())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation().AddOtlpExporter());
// Custom span & counter using built-in BCL types (zero vendor lock-in!):
private static readonly ActivitySource Trace = new("Shop.Orders");
using var span = Trace.StartActivity("ChargeCard");
```

### 5. Log Scopes & Custom OTel Metrics

**Correlating Tenant Scopes, Serilog & Low-Overhead Counters:**

```csharp
using (log.BeginScope(new Dictionary<string, object> { ["TenantId"] = tid }))
    log.LogInformation("Order processed {@Summary}", summary); // @ destructures JSON!
private static readonly Counter<long> PaidCount =
    new Meter("Shop").CreateCounter<long>("orders.paid");
PaidCount.Add(1, new KeyValuePair<string, object?>("region", "eu"));
// Serilog: builder.Host.UseSerilog((ctx, lc) => lc.ReadFrom.Configuration(ctx.Configuration));
```

### 6. Observability Pillars

- **Logs:** ILogger / Serilog
- **Traces:** ActivitySource
- **Metrics:** Meter / OTLP
- **Health:** /healthz Checks

### 7. Serilog Enrichers

> [!NOTE]
> Pair `UseSerilog()` with `Enrich.FromLogContext()` and `Activity.Current?.TraceId` so every log line auto-links to distributed traces!

### 8. Common Mistakes

- ❌ Using `$"{var}"` interpolation in `LogInformation`.
- ❌ Logging passwords, JWT tokens, or PII.
- ❌ Logging inside tight hot loops at `Information` level.

### 9. Key Points

- ✅ Use `[LoggerMessage]` on hot paths (zero boxing).
- ✅ Emit Traces & Metrics via `System.Diagnostics` + OTel.
- ✅ Pass `ex` as first arg: `LogError(ex, "Msg {Id}",` `id)`.

---

## Page 36 — C# Testing: xUnit & NSubstitute

*AAA Tests, [Theory], Mocking with NSubstitute & WebApplicationFactory*

> [!TIP]
> Mock I/O boundaries (HTTP/DB), test real domain logic directly!

### 1. xUnit [Fact], [Theory] & NSubstitute

**Clean AAA Unit Test with NSubstitute:**

```csharp
public sealed class OrderTests
{
    [Theory]
    [InlineData(100, 10, 90)]
    [InlineData(50, 0, 50)]
    public async Task ApplyDiscount_CalculatesNet(
        decimal gross, decimal disc, decimal exp)
    {
        var repo = Substitute.For<IRepo>();
        repo.GetDiscountAsync(1).Returns(disc);
        var svc = new PriceService(repo);
        var net = await svc.CalcAsync(1, gross);
        Assert.Equal(exp, net);
        await repo.Received(1).GetDiscountAsync(1);
    }
}
```

### 2. xUnit Lifecycle

- xUnit creates a **fresh class instance** per test method (great isolation!).
- Use `IClassFixture<T>` to share heavy fixtures.
- Use `IAsyncLifetime` for async setup/teardown.

### 3. Test Pyramid Mix

```mermaid
flowchart TB
    L0["E2E / Smoke (Few)"]
    L0 --> L1["WebApplicationFactory + Testcontainers"]
    L1 --> L2["Fast Unit Tests (Many, ms!)"]
```

### 4. Minimal API Integration Testing (WebApplicationFactory)

**In-Memory Full HTTP Pipeline Test:**

```csharp
public sealed class ApiTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task GetOrder_Returns200_WhenExists()
    {
        var client = factory.WithWebHostBuilder(b => b.ConfigureServices(s =>
            s.AddSingleton(Substitute.For<IOrderRepo>()))).CreateClient();
        var res = await client.GetAsync("/api/orders/1");
        Assert.Equal(HttpStatusCode.OK, res.StatusCode);
    }
}
```

### 5. NSubstitute Matchers & Direct TypedResults Tests

**Testing Minimal API Endpoints Without Starting HTTP Server:**

```csharp
repo.FindAsync(Arg.Is<int>(id => id > 0), Arg.Any<CancellationToken>())
    .Returns(new OrderDto(1, "Paid", 20m));
var res = await OrderEndpoints.GetById(1, repo, CancellationToken.None);
var ok = Assert.IsType<Ok<OrderDto>>(res.Result); // Direct strongly-typed assertion!
```

### 6. Verify Exceptions

**Async ThrowsAsync:**

```csharp
await Assert.ThrowsAsync<
  ArgumentNullException>(
  () => svc.SaveAsync(null!));
```

### 7. Real DB in Tests

> [!NOTE]
> Don't trust EF InMemory provider for SQL behavior! Use **Testcontainers** (real Postgres/SQL Server in Docker) with `WebApplicationFactory`.

### 8. Common Mistakes

- ❌ Using `Task.Delay` in tests (use `FakeTimeProvider`).
- ❌ Over-mocking simple DTOs/value objects.
- ❌ Testing private methods instead of public behavior.

### 9. Key Points

- ✅ Follow Arrange-Act-Assert (`[Fact]` / `[Theory]`).
- ✅ Expose `public partial class Program { }` for integration tests.
- ✅ Use `NSubstitute` for clean, readable stubs/ mocks.

---

## Page 37 — C# Memory, GC & Native AOT

*Generational GC (Gen 0/1/2, LOH) & .NET 8/9 Native AOT Publishing*

> [!TIP]
> Objects >= 85,000 bytes go straight to LOH (expensive Gen 2 GC)!

### 1. Generational Garbage Collector

```mermaid
flowchart LR
    N0["New Object — (Gen 0: fast!)"] --> N1["Survives GC — (Gen 1 buffer)"]
    N1 --> N2["Long-Lived — (Gen 2: full)"]
    N2 --> N3[">= 85,000 B — (LOH -> Gen 2)"]
```

| Heap | Size / Cost | Compacted? |
|---|---|---|
| **Gen 0** | Tiny (~<1 ms pause); most objects die young | Yes |
| **Gen 1** | Buffer between short-lived & long-lived | Yes |
| **Gen 2** | Long-lived caches/static graphs (slower) | Yes |
| **LOH** | Arrays/objects >= 85,000 bytes | On-demand only |
| **POH** | Pinned buffers (`GC.AllocateArray(pinned: true)`) | No (fixed addr) |

### 2. Server vs Workstation GC

- **Server GC**: multi-threaded heaps per core (ASP.NET default).
- **DATAS (.NET 9)**: dynamically adapts GC heap count under container limits!
- Pool buffers > 85 KB via `ArrayPool<T>`.

### 3. Trimming / AOT Rules

- No `Reflection.Emit` or dynamic `Assembly.Load`.
- Fix `IL2026` & `IL3050` warnings!
- Use Source Gens (`Json`, `Regex`, `EF`).

**AOT-Safe Attribute:**

```csharp
[DynamicallyAccessedMembers(
  PublicProperties)]
Type t
```

### 4. Native AOT (.NET 8/9)

Compiles IL + runtime directly to a self-contained native binary with instant cold start and tiny RAM footprint -- no JIT required.

**AOT .csproj + Slim Web Builder:**

```csharp
// In .csproj: <PublishAot>true</PublishAot>  (run: dotnet publish -c Release)
var builder = WebApplication.CreateSlimBuilder(args);
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonCtx.Default));
```

### 5. Live Memory & GC Profiling CLI

**Terminal — Diagnose Leaks, Allocation Rates & Native AOT Build:**

```bash
$ dotnet-counters monitor -n MyApi --counters System.Runtime
$ dotnet-gcdump collect -n MyApi -o heap.gcdump  # Inspect roots
$ dotnet publish -c Release -r linux-x64          # Native AOT binary!
```

Use `GC.GetAllocatedBytesForCurrentThread()` in microbenchmarks to assert zero-allocation hot paths.

### 6. Top Leak Culprits

- Unsubscribed `event` handlers
- Unbounded `static Dictionary`
- Forgotten `Timer` / `CTS`
- Closures capturing large objects Call `GC.GetTotalMemory(false)` to track live heap size.

### 7. Leak Diagnosis

> [!NOTE]
> Monitor Gen 0/1/2 sizes & heap leaks live using `dotnet-counters monitor` and `dotnet-gcdump` `collect`!

### 8. Common Mistakes

- ❌ Calling `GC.Collect()` manually in production code.
- ❌ Allocating >85 KB arrays repeatedly instead of `ArrayPool`.
- ❌ Suppressing `IL2026` AOT warnings blindly.

### 9. Key Points

- ✅ Short-lived allocations in Gen 0 are nearly free.
- ✅ Avoid LOH churn with `Span<T>` / `ArrayPool<T>`.
- ✅ Use `CreateSlimBuilder` + source gens for AOT.

---

## Page 38 — C# Thread-Safe Concurrency

*C# 13 Lock, Interlocked, ConcurrentDictionary & SemaphoreSlim*

> [!TIP]
> NEVER use lock(...) across an await -- use SemaphoreSlim.WaitAsync!

### 1. Synchronization Primitives

| Tool | Async Safe? | Cost | Use Case |
|---|---|---|---|
| `Interlocked.Increment` | N/A (lock-free) | **Fastest** | Atomic counters, flags, `CompareExchange` |
| `System.Threading.Lock` (.NET 9) | **No (sync only)** | Fastest lock | Short in-memory critical sections (C# 13) |
| `SemaphoreSlim(n)` | **Yes (**`WaitAsync`**)** | Low | Async rate limiting / async mutex (`n=1`) |
| `ConcurrentDictionary` | Lock-striped | Low | Thread-safe shared cache/map |

**C# 13 Lock & Async SemaphoreSlim:**

```csharp
private readonly Lock _gate = new();           // .NET 9 dedicated Lock type!
private readonly SemaphoreSlim _sem = new(1, 1); // Async mutex (1 at a time)
public void SyncUpdate() { lock (_gate) { _count++; } }
public async Task AsyncUpdate(CancellationToken ct)
{
    await _sem.WaitAsync(ct); try { await SaveAsync(ct); } finally { _sem.Release(); }
}
```

### 2. PeriodicTimer (.NET 6+)

**Clean Async Loop Timer:**

```csharp
using var timer = new PeriodicTimer(
  TimeSpan.FromSeconds(30));
while (await timer
  .WaitForNextTickAsync(ct))
{
  await SyncCacheAsync(ct);
}
```

No overlapping callbacks like `System.Timers.Timer`!

### 3. Atomic Counters

**Lock-Free Stats:**

```csharp
private long _hits;
public void Hit() =>
  Interlocked.Increment(ref _hits);
public long Read() =>
  Volatile.Read(ref _hits);
```

### 4. ConcurrentDictionary GetOrAdd Trap!

`dict.GetOrAdd(key, factory)` is thread-safe for the dictionary, **NOT** atomic for `factory`! Two threads can run `factory(key)` simultaneously (one result is discarded).

**Ensuring Expensive Factory Runs Only Once:**

```csharp
// Wrap in Lazy<T> so only ONE thread initializes the expensive resource!
var cache = new ConcurrentDictionary<string, Lazy<Client>>();
var client = cache.GetOrAdd(name, k => new Lazy<Client>(() => CreateClient(k))).Value;
```

### 5. Lock-Free Snapshot Swaps (Read-Heavy Config/Caches)

**Atomic Reference Swap & CompareExchange CAS Loop:**

```csharp
private FrozenDictionary<string, Rule> _rules = FrozenDictionary<string, Rule>.Empty;
public bool TryGet(string k, out Rule? r)
    => _rules.TryGetValue(k, out r); // Lock-free read!
public void Reload(Dictionary<string, Rule> next)
    => Interlocked.Exchange(ref _rules, next.ToFrozenDictionary());
// Lock-free max update: Interlocked.CompareExchange(ref _max, nextVal, prevVal);
```

### 6. Other Concurrent Types

- `ConcurrentQueue<T>` (FIFO)
- `ConcurrentBag<T>` (thread-local)
- `Channel<T>` > `BlockingCollection` for async code!

### 7. Lock Contention Tip

> [!NOTE]
> Never `lock (this)` or `lock ("str")` or `lock` `(typeof(T))`! Always use a `private readonly Lock` (or `object` pre-.NET 9).

### 8. Common Mistakes

- ❌ Using `List<T>` / `Dictionary` concurrently without locks.
- ❌ Assuming `GetOrAdd` runs the lambda once.
- ❌ Forgetting `finally { _sem.Release(); }` on `SemaphoreSlim`.

### 9. Key Points

- ✅ Use `Lock` (C# 13) for sync; `SemaphoreSlim` for async.
- ✅ Use `Interlocked` for simple counters.
- ✅ Use `PeriodicTimer` in `BackgroundService` loops.

---

## Page 39 — C# Result Pattern vs Exceptions

*Explicit Error Modeling, Railway Chaining & TypedResults Mapping*

> [!TIP]
> Exceptions for crashes/bugs; Result`<T>` for expected business errors!

### 1. When to Use Exceptions vs Result`<T>`

| Situation | Best Choice | Why |
|---|---|---|
| Invalid email / coupon expired | `Result<T>` | Expected domain outcome; zero stack-walk cost |
| Null arg / impossible invariant | **Exception** | Programming bug -- fail fast! |
| DB timeout / socket reset | **Exception** | Infrastructure fault handled by retry / `IExceptionHandler` |
| Out of stock / insufficient funds | `Result<T>` | Explicit caller-handled control flow |

### 2. Error Value Object

**Typed Error Record:**

```csharp
public enum ErrKind
  { NotFound, Validation, Conflict }
public sealed record Error(
  string Code,
  string Msg,
  ErrKind Kind);
```

### 3. Railway Pipeline Flow

```mermaid
flowchart LR
    N0["Validate — (Ok / Err)"] --> N1["Reserve — (Bind)"]
    N1 --> N2["HTTP Map — (Match)"]
```

If step 1 fails, `Bind` skips remaining steps and passes `Error` straight to `Match`!

### 4. Minimal Generic Result`<T>` + API Mapping

**Clean Domain Result Mapped to TypedResults:**

```csharp
public readonly record struct Result<T>(T? Value, Error? Err, bool IsOk)
{
    public static Result<T> Ok(T v) => new(v, null, true);
    public static Result<T> Fail(Error e) => new(default, e, false);
    public TOut Match<TOut>(Func<T, TOut> ok, Func<Error, TOut> fail)
        => IsOk ? ok(Value!) : fail(Err!);
}
// At Minimal API edge:
return res.Match<IResult>(v => TypedResults.Ok(v), e => TypedResults.BadRequest(e));
```

### 5. Chaining Bind, Map & Mapping to RFC 9457 ProblemDetails

**Railway Chaining + Clean HTTP Status Mapping:**

```csharp
public Result<TOut> Bind<TOut>(Func<T, Result<TOut>> next)
    => IsOk ? next(Value!) : Result<TOut>.Fail(Err!);
static IResult ToProblem(Error e) => TypedResults.Problem(
    title: e.Code, detail: e.Msg,
    statusCode: e.Kind switch
        { ErrKind.NotFound => 404, ErrKind.Conflict => 409, _ => 400 });
var r = Result<int>.Ok(5).Bind(x => Result<int>.Ok(x * 2));
Console.WriteLine(r.Match(v => $"ok:{v}", e => e.Code));
```

**Output:**

```text
ok:10
```

### 6. Validation Errors

Keep a `Result` (unit) type for `void`-like commands, or return `TypedResults.ValidationProblem(dict)` for multi-field form errors.

### 7. Library Ecosystem

> [!NOTE]
> Popular battle-tested libraries (`ErrorOr`, `FluentResults`, `OneOf`) save writing boilerplate `Bind`/`Match` helpers.

### 8. Common Mistakes

- ❌ Forgetting to check `.IsOk` and reading `.Value` directly.
- ❌ Catching `DbUpdateException` inside `Result` instead of `IExceptionHandler`.
- ❌ Using exceptions for routine validation branches.

### 9. Key Points

- ✅ Make failure states explicit in method signatures.
- ✅ Keep `Result<T>` as a lightweight `readonly record` `struct`.
- ✅ Convert `Error` -> `ProblemDetails` at API boundary.

---

## Page 40 — C# Architecture Patterns

*Clean Architecture Layers vs Vertical Slice Architecture*

> [!TIP]
> Start small with Vertical Slices; don't over-layer CRUD apps!

### 1. Clean Architecture (Dependency Rule)

```mermaid
flowchart TB
    L0["Web / API (Endpoints, DI)"]
    L0 --> L1["Infrastructure (EF, HTTP, Email)"]
    L1 --> L2["Application (Use Cases, Ports)"]
    L2 --> L3["Domain (Entities, Pure Rules)"]
```

Dependencies point **inward**: Domain depends on ZERO libraries/DBs!

### 2. Vertical Slice Architecture

Instead of splitting every feature across 4 projects (`Controllers/`, `Services/`, `Repos/`), group everything for one use case in a single cohesive folder or file!

**Features/Orders/CreateOrder.cs (Self-Contained Slice):**

```csharp
public static class CreateOrder
{
    public sealed record Request(int CustomerId, decimal Total);
    public sealed record Response(int OrderId);
    public static async Task<Ok<Response>> Handle(
        Request req, AppDbContext db, CancellationToken ct)
    { /* Validate -> Persist -> Return DTO in one clear place! */ }
}
```

### 3. Clean vs Vertical Slices Comparison

| Aspect | Clean Architecture | Vertical Slices |
|---|---|---|
| Organization | Horizontal layers (`Domain`, `Infra`) | Feature folders (`Features/Orders/...`) |
| Coupling | Low to DB/frameworks; high cross-layer | **High cohesion per feature; low cross-feature** |
| Change blast | Touch 4+ files/projects per endpoint | **Touch 1 feature file/folder!** |
| Best for | Complex rich domain invariants, multi-host | Modern APIs, CQRS, fast-evolving teams |

### 4. CQRS Light

- **Commands**: mutate state, validate invariants.
- **Queries**: bypass heavy domain models -- read SQL/Dapper/EF `AsNoTracking` straight to DTO! Use `Domain Events` to decouple side effects (email, audit) from core transactions.

### 5. Modular Monolith Boundary Map

- **Modules.Orders:** Features + Domain
- **Modules.Billing:** Features + Stripe
- **SharedKernel:** Result, Time, Auth
- **Host.Api:** Program.cs + DI

**Enforcing Architecture Rules Automatically in CI (NetArchTest):**

```csharp
var ok = Types.InAssembly(typeof(Order).Assembly)
    .ShouldNot().HaveDependencyOn("Shop.Infrastructure").GetResult().IsSuccessful;
```

### 6. Slice Rule of Thumb

1. Keep slice handlers thin.
2. Push business rules into Domain.
3. Use EF `DbContext` directly in slices.
4. Avoid MediatR unless pipeline behaviors truly earn it.

### 7. Modularity Tip

> [!NOTE]
> You can combine both! Keep a shared `Domain/` core for complex rules and organize API endpoints/ handlers as Vertical Slices.

### 8. Common Mistakes

- ❌ Wrapping EF `DbContext` in a generic `IRepository<T>`.
- ❌ Forcing 5 projects for a 4-endpoint microservice.
- ❌ Sharing mutable EF entities directly as API JSON DTOs.

### 9. Key Points

- ✅ Organize code by **feature**, not technical layer.
- ✅ Keep domain logic testable without DB/HTTP.
- ✅ Separate read DTO queries from write commands.

---

## Page 41 — C# Attributes & Source Gens

*Custom Attributes, Reflection Costs & Roslyn Source Generators*

> [!TIP]
> Replace runtime reflection with Compile- Time Source Generators!

### 1. Custom Attributes & Runtime Reflection

**Attribute Definition & Cached Inspection:**

```csharp
[AttributeUsage(AttributeTargets.Property)]
public sealed class MaskAttribute : Attribute { }
// Reflection inspects metadata at runtime (slow -> cache results!):
bool masked = typeof(User).GetProperty("Ssn")!
    .IsDefined(typeof(MaskAttribute), false);
```

Runtime reflection (`GetProperties`, `Activator.CreateInstance`) is slow, allocates, and breaks **Native AOT** trimming.

### 2. .NET 8/9 Built-In Source Gens

- **[JsonSerializable]:** System.Text.Json
- **[GeneratedRegex]:** Compile-Time DFA
- **[LoggerMessage]:** Zero-Alloc Logs
- **[LibraryImport]:** AOT P/Invoke

### 3. Reflection vs SourceGen

| Metric | Reflect | SourceGen |
|---|---|---|
| Startup | Slow | **Instant** |
| Errors | Runtime | **Compile** |
| AOT | **Breaks** | **100% Safe** |

### 4. How Roslyn Incremental Source Generators Work

```mermaid
flowchart LR
    N0["User Code — ([MyAttr] partial)"] --> N1["Incremental — Pipeline"]
    N1 --> N2["Emit .g.cs — (Zero Reflection!)"]
    N2 --> N3["Compiled IL — (Full Speed + AOT)"]
```

**IIncrementalGenerator Skeleton (Roslyn):**

```csharp
[Generator]
public sealed class MapGen : IIncrementalGenerator
{
    public void Initialize(IncrementalGeneratorInitializationContext ctx)
        => ctx.RegisterSourceOutput(
            ctx.SyntaxProvider.ForAttributeWithMetadataName("MyAttr", ...), Emit);
}
```

### 5. Zero-Reflection Private Access & Module Initializers

**.NET 8/9 [UnsafeAccessor] & [ModuleInitializer] + Analyzer Config:**

```csharp
[UnsafeAccessor(UnsafeAccessorKind.Field, Name = "_id")]
static extern ref int GetId(Order o); // Fast AOT-safe access!
[ModuleInitializer] internal static void Boot() => RegisterHandlers();
// Reference generator in .csproj:
// OutputItemType="Analyzer" ReferenceOutputAssembly="false"
```

### 6. Caching Reflection

When legacy reflection is unavoidable, cache `PropertyInfo[]` or compiled `Expression` delegates in `ConcurrentDictionary<Type, ...>` once at startup.

### 7. UnsafeAccessor (.NET 8/9)

> [!NOTE]
> Need high-speed private member access in serializers without slow reflection? Use `[UnsafeAccessor]` -- zero alloc & AOT-safe!

### 8. Common Mistakes

- ❌ Scanning assemblies via `Reflection` on every HTTP request.
- ❌ Writing non-incremental `ISourceGenerator` (slows IDE).
- ❌ Forgetting `partial` keyword on source-gen target types.

### 9. Key Points

- ✅ Prefer built-in `.NET 8/9` source generators first.
- ✅ Always cache `PropertyInfo` if reflection is unavoidable.
- ✅ Use `ForAttributeWithMetadataName` in custom gens.

---

## Page 42 — C# Top 10 Gotchas & Mastery

*Production Bug Killers & Final Modern .NET 8/9 Checklist*

> [!TIP]
> Bookmark this page for code reviews & production readiness!

### 1. Modern C# 12/13 Feature Map

- **Primary Ctors:** class Svc(IDb)
- **Collection Expr:** [1, 2, ..rest]
- **params Span<T>:** Zero-Alloc Args
- **Threading.Lock:** .NET 9 Sync Gate
- **FrozenDict:** Ultra-Fast Reads
- **TimeProvider:** Testable Clock
- **IExceptionHandler:** Global ProblemJSON
- **Native AOT:** Instant Startup

Upgrade path: adopt `<Nullable>enable</Nullable>`, `TypedResults`, `ExecuteUpdateAsync`, and source generators (`Json`, `Regex`, `LoggerMessage`) first for instant safety & speed wins.

### 2. Daily .NET CLI & Diagnostics

**Terminal — Essential Commands:**

```bash
$ dotnet watch run
$ dotnet test -c Release
$ dotnet format --verify
$ dotnet publish -c Release
$ dotnet-counters monitor
```

### 3. Modern C# 12/13 Quick Picks

- ✅ `record` & `with` for immutable DTOs
- ✅ `[1, 2, ..rest]` & `[]` collection exprs
- ✅ Primary ctors + `required init` props
- ✅ Pattern matching (`switch`, `[a, .., b]`)
- ✅ `Span<T>` / `SearchValues<T>` zero-alloc
- ✅ C# 13 `Lock` & `params ReadOnlySpan<T>`

### 4. .NET 8/9 Production Checklist

- ✅ `<Nullable>enable</Nullable>` on all projects
- ✅ Typed `IOptions<T>` + `.ValidateOnStart()`
- ✅ `IExceptionHandler` + `ProblemDetails`
- ✅ `TypedResults` + `CancellationToken ct`
- ✅ `AsNoTracking()` + `.Select()` EF DTOs
- ✅ OpenTelemetry + `[LoggerMessage]` logs

### 5. Daily Code Review Anti-Patterns

- ❌ `DateTime.Now` instead of `TimeProvider`
- ❌ Empty `catch { }` swallowing failures
- ❌ `s += x` string building inside loops
- ❌ Unbounded `Task.WhenAll` over 10k items
- ❌ N+1 EF loops without `.Select()`/`.Include()`
- ❌ Missing `await using` on async streams

---
