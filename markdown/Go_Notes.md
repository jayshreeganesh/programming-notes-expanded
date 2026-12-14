# Go Notes - Expanded Edition

> **Modern Go (1.23/1.24): Slices, Interfaces, Errors, Goroutines, Channels, Context & Backend APIs**  
> Source PDF: [`Go_Notes_Expanded.pdf`](../Go_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Go, Golang, Goroutines, Channels, Generics, Context, slog, HTTP, Testing, Concurrency

## Table of Contents

- [Page 1 — What Is Go & Philosophy](#page-1--what-is-go--philosophy)
- [Page 2 — Go Toolchain & Modules](#page-2--go-toolchain--modules)
- [Page 3 — Variables, Zero Values & Types](#page-3--variables-zero-values--types)
- [Page 4 — Control Flow & `defer`](#page-4--control-flow--defer)
- [Page 5 — Arrays & Slices Internals](#page-5--arrays--slices-internals)
- [Page 6 — Maps & UTF-8 Strings](#page-6--maps--utf-8-strings)
- [Page 7 — Pointers & Escape Analysis](#page-7--pointers--escape-analysis)
- [Page 8 — Structs, Embedding & Tags](#page-8--structs-embedding--tags)
- [Page 9 — Functions, Multi-Return & Closures](#page-9--functions-multi-return--closures)
- [Page 10 — Methods: Value vs Pointer](#page-10--methods-value-vs-pointer)
- [Page 11 — Interfaces & Nil Trap](#page-11--interfaces--nil-trap)
- [Page 12 — Type Assertions & Switches](#page-12--type-assertions--switches)
- [Page 13 — Generics & Type Constraints](#page-13--generics--type-constraints)
- [Page 14 — Error Handling Philosophy](#page-14--error-handling-philosophy)
- [Page 15 — Error Inspection & Panic Rules](#page-15--error-inspection--panic-rules)
- [Page 16 — Packages & Project Layout](#page-16--packages--project-layout)
- [Page 17 — Iterators (`iter`) & Stdlib (1.23+)](#page-17--iterators-iter--stdlib-123)
- [Page 18 — Memory & Garbage Collector](#page-18--memory--garbage-collector)
- [Page 19 — File I/O, Streams & `embed`](#page-19--file-io-streams--embed)
- [Page 20 — JSON Encoding & Struct Tags](#page-20--json-encoding--struct-tags)
- [Page 21 — Time, Durations & Timers](#page-21--time-durations--timers)
- [Page 22 — Goroutines & GMP Scheduler](#page-22--goroutines--gmp-scheduler)
- [Page 23 — Channels & Close Semantics](#page-23--channels--close-semantics)
- [Page 24 — `select`, Timeouts & Pools](#page-24--select-timeouts--pools)
- [Page 25 — `sync` Primitives & Atomics](#page-25--sync-primitives--atomics)
- [Page 26 — Races, Leaks & `errgroup`](#page-26--races-leaks--errgroup)
- [Page 27 — `context` & Graceful Shutdown](#page-27--context--graceful-shutdown)
- [Page 28 — `net/http` & Go 1.22 Routing](#page-28--nethttp--go-122-routing)
- [Page 29 — Middleware & Hardened Server](#page-29--middleware--hardened-server)
- [Page 30 — Structured Logging (`log/slog`)](#page-30--structured-logging-logslog)
- [Page 31 — SQL & `database/sql` Pooling](#page-31--sql--databasesql-pooling)
- [Page 32 — Testing & Table-Driven Tests](#page-32--testing--table-driven-tests)
- [Page 33 — Benchmarks, Fuzzing & Coverage](#page-33--benchmarks-fuzzing--coverage)
- [Page 34 — Profiling (`pprof`) & Tracing](#page-34--profiling-pprof--tracing)
- [Page 35 — Caching & Resilience Patterns](#page-35--caching--resilience-patterns)
- [Page 36 — gRPC & Protocol Buffers](#page-36--grpc--protocol-buffers)
- [Page 37 — CLIs, `exec` & Cross-Compile](#page-37--clis-exec--cross-compile)
- [Page 38 — Production Go Dockerfiles](#page-38--production-go-dockerfiles)
- [Page 39 — Security & Static Analysis](#page-39--security--static-analysis)
- [Page 40 — Go Idioms & Patterns Cheat Sheet](#page-40--go-idioms--patterns-cheat-sheet)
- [Page 41 — Top 10 Go Mistakes & Traps](#page-41--top-10-go-mistakes--traps)
- [Page 42 — Go Production Mastery Checklist](#page-42--go-production-mastery-checklist)

---

## Page 1 — What Is Go & Philosophy

*Compiled Speed + Static Safety + Native Concurrency Without Complex Boilerplate*

### 1. Why Go Was Created (2009 at Google)

- Built by **Robert Griesemer, Rob Pike & Ken Thompson** to replace slow C++ builds & fragile dynamically typed servers.
- Combines **static typing & machine-code speed** with readable Python-like syntax & fast sub-second compiles.
- Compiles your whole app + stdlib + runtime into **one single zero-dependency static binary**!

### 2. Go vs Other Backend Languages

| Trait | Go | Java / Node / Python |
|---|---|---|
| Deploy Artifact | Single Native Binary | JVM / node_modules / venv |
| Cold Start | ~2 - 10 ms | 300 ms - 5 s (JVM) |
| Concurrency | 2 KB Goroutines | OS Threads / Event Loop |
| Typing | Static, Inferred (:=) | Static Verbose / Dynamic |
| Design Style | Simplicity (25 Keywords) | Heavy OOP / Meta-Magic |

### 3. The Go Execution & Cloud Native Ecosystem

```mermaid
flowchart LR
    N0["Source (.go) — Clean & Strict"] --> N1["go build — Static Machine Code"]
    N1 --> N2["Single Binary — No Runtime Needed"]
    N2 --> N3["Cloud Scale! — K8s / Docker / CLI"]
```

> [!NOTE]
> **Fun Fact:** Docker, Kubernetes, Terraform, Prometheus, Caddy & CockroachDB are ALL written in Go — it is the undisputed language of modern cloud infrastructure!

### 4. Where Go Shines Brightest

- **REST & gRPC APIs:** High Throughput
- **Microservices:** Tiny RAM Footprint
- **DevOps & CLIs:** Single Binary
- **Proxy & Networking:** net/http & Concurrency
- **Stream Pipelines:** Channels + Workers
- **Cloud Operators:** K8s Controllers

### 5. Minimal Hello World Program

**main.go (Every Executable Needs package main):**

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Modern Go!")
}
```

- **Zero Unused Clutter:** Unused imports or local variables are a **compile error** in Go!

### 6. Go Design Maxims (Proverbs)

- ✅ **Clear is better than clever** — explicit `if err != nil` beats hidden exceptions.
- ✅ **Formatting is nobody's favorite, `gofmt` is everyone's friend** — zero bike-shedding.

### 7. Key Takeaways

- ✅ Go values **readability & long-term maintainability** over clever syntax tricks.
- ✅ Produces **tiny static executables** ideal for containers & CLIs.
- ✅ Backward-compatibility promise (**Go 1 guarantee**) keeps old code working!

---

## Page 2 — Go Toolchain & Modules

*Built-In Compiler, Formatter, Test Runner, Linter (`go vet`) & `go.mod` Dependencies*

### 1. All-In-One CLI (No External Build Tools!)

**Terminal — Initializing & Running a Project:**

```bash
$ go mod init github.com/acme/orders
$ go get github.com/jackc/pgx/v5
$ go run .
$ go test ./...
$ go build -o bin/api ./cmd/api
```

- Unlike Java (Maven/Gradle) or JS (npm/webpack), Go ships **formatter, test runner, profiler & module resolver** out of the box.

### 2. Essential `go` CLI Commands

| Command | What It Does |
|---|---|
| `go mod tidy` | Syncs `go.mod` & `go.sum` with imports |
| `gofmt -w .` | Auto-formats every `.go` file canonically |
| `go vet ./...` | Catches subtle printf, mutex & shadow bugs |
| `go test -race ./...` | Runs tests with live Data Race Detector |
| `go doc fmt.Println` | Reads official docs directly in terminal |

### 3. Anatomy of `go.mod` & `go.sum`

**go.mod (Declares Module & Toolchain Floor):**

```go
module github.com/acme/orders

go 1.24

require (
    github.com/go-chi/chi/v5 v5.1.0
    golang.org/x/sync v0.10.0
)
```

### 4. Minimal Version Selection (MVS)

- Go uses **Minimal Version Selection**: instead of picking the newest compatible version like npm, Go picks the **lowest version satisfying all requirements** — reproducible builds every time!
- `go.sum` stores **cryptographic SHA-256 hashes** verified automatically via `sum.golang.org`.

> [!NOTE]
> **Note:** Always commit BOTH `go.mod` and `go.sum` into Git!

### 5. Multi-Module Development with `go.work`

**Terminal — Local Monorepo Workspace (No replace Hacks!):**

```bash
$ go work init ./services/api ./libs/shared
# Edits in libs/shared apply immediately when running ./services/api!
```

- Keep `go.work` local/uncommitted if each repo deploys separately, or commit for unified monorepos.

---

## Page 3 — Variables, Zero Values & Types

*Short Declarations (`:=`), Predictable Zero Values, Runes vs Bytes & `iota` Enums*

### 1. Declaring Variables: `:=` vs `var`

**Type Inference Inside Funcs vs Package Level:**

```go
var appName = "Orders" // pkg level OK

func run() {
    port := 8080        // short decl
    var count int       // zero value (0)
    const maxRetry = 3  // compile-time
}
```

- **Rule:** `:=` works **only inside functions**; package globals require `var`.

### 2. Guaranteed Zero Values (No Garbage Data!)

| Type | Zero Value | Safe To Use? |
|---|---|---|
| `int`, `float64` | `0`, `0.0` | Yes |
| `bool`, `string` | `false`, `""` | Yes |
| `struct{...}` | All fields zeroed | Yes (Mutex, Buffer) |
| `[]T` (nil slice) | `nil` (len=0, cap=0) | `append()` works! |
| `map[K]V`, `*T`, `chan` | `nil` | Write/deref panics! |

### 3. Explicit Type Conversions (Zero Implicit Coercion)

**No Auto Int -> Float Mixing:**

```go
var i int = 42
var f float64 = float64(i) // explicit!
// var bad float64 = i     // COMPILES ERR

s := string(rune(65))      // "A"
n := strconv.Itoa(65)      // "65"!
```

> [!WARNING]
> **TRAP:** `string(65)` means `'A'` (Unicode code point), NOT `"65"`! Always use `strconv.Itoa(n)` for decimal text.

### 4. Enums & Bitmasks via `const` + `iota`

**Auto-Incrementing Enum Generator:**

```go
type Role int
const (
    RoleGuest Role = iota // 0
    RoleUser              // 1
    RoleAdmin             // 2
)
// Bitflags: 1 << iota -> 1, 2, 4
```

- Resets to `0` on every new `const (...)` block; skip zero cleanly with `_ = iota` when unknown should fail validation.

### 5. Key Takeaways

- ✅ Go NEVER leaves uninitialized memory garbage — every variable starts at its **well-defined zero value**.
- ✅ No implicit numeric promotion: convert explicitly with `float64(x)` or `int64(x)`.
- ✅ Use `:=` for idiomatic local declarations and `var` when signaling zero-value intent.

---

## Page 4 — Control Flow & `defer`

*Single `for` Keyword, Go 1.22 Integer Ranges, Auto-Break `switch` & LIFO Cleanup*

### 1. One Loop Keyword (`for`) Covers All Loops

**Classic, While-Style, Infinite & Range:**

```go
for i := 0; i < 3; i++ { }   // C-style
for n < 10 { n *= 2 }        // while
for { break }                // forever
for i := range 5 { }         // Go 1.22!
for k, v := range myMap { }  // key/val
```

- **Go 1.22 Fix:** Every `for` iteration now allocates a **fresh loop variable copy** — no more `i := i` closure capture bug!

### 2. `if` Init Scope & Clean `switch`

**Short Scoped Variable & No Break Needed:**

```go
if err := save(); err != nil {
    return err // err scoped inside if!
}

switch status {
case 200, 201:
    ok()
case 404:
    notFound()
default:
    fail()
}
```

- `switch` **breaks automatically** at each case; use rare `fallthrough` only if needed.

### 3. `defer`: Guaranteed LIFO Cleanup Before Return

```mermaid
flowchart LR
    N0["f, err := os.Open(...) — Acquire Resource"] --> N1["defer f.Close() — Push Onto Stack"]
    N1 --> N2["Run Func Logic — Or Early Return!"]
    N2 --> N3["Pop Stack (LIFO) — f.Close() Always Runs"]
```

**Important `defer` Details (Args Evaluated Immediately!):**

```go
func readCfg(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil { return nil, err }
    defer f.Close() // runs when readCfg returns (even on panic!)
    return io.ReadAll(f)
}
```

> [!WARNING]
> **TRAP:** Never put `defer f.Close()` inside a loop — deferred calls wait until the **surrounding function returns**, leaking open file descriptors! Extract a helper function per iteration.

---

## Page 5 — Arrays & Slices Internals

*24-Byte Slice Header (`ptr`, `len`, `cap`), Backing Array Aliasing & `slices` Stdlib*

### 1. Array (`[N]T`) vs Slice (`[]T`)

- **Array `[3]int`:** Fixed compile-time size; assigning copies ALL elements by value (rarely passed directly).
- **Slice `[]int`:** Lightweight **24-byte header** pointing into an underlying backing array!

```mermaid
flowchart LR
    N0["Slice Header — ptr | len=3 | cap=4"] --> N1["Backing Array — [10, 20, 30, _]"]
```

### 2. Creating, Pre-Allocating & Growing Slices

**Pre-Size With make When Count Known:**

```go
nums := []int{1, 2, 3}
buf := make([]byte, 0, 1024) // cap=1024
buf = append(buf, 'a', 'b')

// Must assign append result back!
// Doubling growth cuts realloc cost
```

- Use `make([]T, 0, n)` in hot loops to prevent repeated backing-array copies.

### 3. DANGER: Sub-Slice Aliasing & Full Slice `a[i:j:k]`

**Sharing Memory Trap & 3-Index Defense:**

```go
base := []int{1, 2, 3, 4}
sub := base[:2]      // cap=4! shared!
// append(sub, 99) OVERWRITES base[2]!

safe := base[:2:2]   // cap capped to 2
safe = append(safe, 99) // new array!
```

> [!WARNING]
> **Memory Leak Trap:** Slicing 10 bytes from a 10 MB array keeps ALL 10 MB pinned from GC until copied (`slices.Clone(b)`).

### 4. Modern `slices` Stdlib (Go 1.21+)

**Clean Generic Operations (No Loops Needed):**

```go
import "slices"

slices.Sort(nums)
ok := slices.Contains(nums, 42)
cp := slices.Clone(nums)
s := slices.Delete(nums, 1, 2)
// Go 1.22+ zeros deleted tail elems!
```

### 5. Key Takeaways

- ✅ Always assign `s = append(s, x)` — `append` may allocate a larger backing array at a new address.
- ✅ Nil slice (`var s []int`) has `len == 0` and serializes to JSON `null`, whereas `[]int{}` serializes to `[]`.
- ✅ Reach for `slices.Sort`, `slices.Contains`, `slices.Clone` & `slices.Delete` instead of manual boilerplate.

---

## Page 6 — Maps & UTF-8 Strings

*Comma-Ok Lookup, Random Iteration Order, `nil` Map Panic, Runes & `strings.Builder`*

### 1. Map Essentials & Nil-Write Trap

**Allocate With make or Literal Before Writing:**

```go
var bad map[string]int // nil map!
// bad["a"] = 1        // PANICS!

m := make(map[string]int, 16)
m["go"] = 1
delete(m, "go") // safe even if absent
```

- **Randomized Order:** `range m` iterates keys in **intentionally randomized order** every run — never depend on map order!

### 2. Comma-Ok Idiom & `maps` Stdlib (Go 1.21+)

**Distinguish Missing Key vs Zero Value:**

```go
if val, ok := m["count"]; ok {
    fmt.Println("Found:", val)
}

import "maps"
copyMap := maps.Clone(m)
eq := maps.Equal(m, copyMap)
```

- **Warning:** Maps are **NOT concurrency-safe**! Concurrent read + write crashes the runtime (`fatal error`); guard with `sync.RWMutex`.

### 3. Strings Are Immutable Read-Only Byte Slices

**Bytes (`len`) vs Unicode Runes (`range`):**

```go
s := "Go\u2728"
len(s) // 5 BYTES, not 3 chars!

for i, r := range s {
    // decodes UTF-8 runes cleanly
}
```

- Indexing `s[i]` reads a raw `byte` (`uint8`), which splits multi-byte emojis/accents.

### 4. Fast String Building (`strings.Builder`)

**Avoid O(N^2) `+` Concatenation in Loops:**

```go
var sb strings.Builder
sb.Grow(128) // optional pre-size
for _, w := range words {
    sb.WriteString(w)
}
res := sb.String()
```

- ✅ `strings.Builder` appends into an internal byte buffer in **O(N)** time cleanly.

---

## Page 7 — Pointers & Escape Analysis

*`*T` & `&x`, Stack vs Heap Allocation & Choosing Value vs Pointer Semantics*

> [!TIP]
> Don't pass pointers 'for speed' prematurely — copying a small 32-byte struct on the CPU stack often beats chasing a heap pointer that triggers GC!

### 1. Pointer Basics (Safe, Zero Pointer Math!)

**Address-Of (&), Dereference (*) & No Pointer Arithmetic:**

```go
x := 10
p := &x         // p has type *int (points to x)
*p = 20         // mutates x -> now 20!
u := &User{Name: "Ada"} // heap-safe even if returned!
u.Name = "Grace"        // Go auto-derefs (*u).Name
```

### 2. Always Nil-Guard!

**Prevent Nil Panics:**

```go
if u != nil {
    log(u.Name)
}
```

- ❌ Dereferencing `nil` causes immediate runtime panic.

### 3. Stack vs Heap: Escape Analysis

```mermaid
flowchart LR
    N0["Local Struct — No Ref Escapes"] --> N1["Stack Frame — Zero GC Cost!"]
    N1 --> N2["Returned *User — Escapes Function"]
    N2 --> N3["Heap Allocated — Tracked by GC"]
```

**Terminal — Inspect Exact Compiler Decisions:**

```bash
$ go build -gcflags="-m" ./...
./user.go:12: moved to heap: u
```

### 4. Return `&Local` Safely

- ✅ Unlike C/C++, returning `&localVar` is **100% safe** — Go compiler moves it to the heap automatically!

### 5. Value vs Pointer: When To Use Which?

| Pass By Value (`T`) | Pass By Pointer (`*T`) |
|---|---|
| Small data (`time.Time`, `Point`) | Caller wants **mutation** of struct |
| Immutable DTOs / config structs | Large structs (> ~128 bytes) |
| Built-in refs (`[]T`, `map`, `chan`) | Contains `sync.Mutex` (MUST NOT copy!) |

### 6. Key Points

- ✅ Go is strictly **pass-by-value** (`*T` passes a copy of the address).
- ✅ Slices/maps already contain pointers inside their headers.
- ✅ Never copy structs holding a `sync.Mutex`.

---

## Page 8 — Structs, Embedding & Tags

*Composition Over Inheritance, Promoted Fields & Serialization Metadata Tags*

> [!TIP]
> Go has NO classes or inheritance — it uses flat Structs combined via Embedding + small Interfaces for decoupled composition!

### 1. Named Struct Literals & Anonymous Structs

**Always Use Field Names (Positional Literals Break Easily!):**

```go
type User struct {
    ID     int64     `json:"id" db:"id"`
    Email  string    `json:"email"`
    Active bool      `json:"active,omitzero"` // Go 1.24!
    secret string    // unexported (lowercase)
}
u := User{ID: 1, Email: "a@b.com"}
```

### 2. Zero-Byte `struct{}`

- `struct{}{}` takes **0 bytes**! Ideal for sets (`map[K]struct{}`) & signal channels (`chan struct{}`).

### 3. Embedding (Composition, NOT Subclassing!)

**Promoted Fields & Methods From Embedded Structs:**

```go
type Timestamps struct { CreatedAt time.Time }
type Order struct {
    Timestamps // embedded (no field name)
    Total      int
}
var o Order
_ = o.CreatedAt // promoted! Same as o.Timestamps.CreatedAt
```

### 4. Critical Distinction

- ❌ **Not Polymorphism!** You CANNOT pass an `Order` to a func expecting `Timestamps` (use an interface instead).

### 5. Struct Equality (`comparable`)

- Structs are comparable with `==` (valid as map keys!) ONLY if every field is comparable (no slices, maps or funcs).

### 6. Field Ordering & Padding

- Ordering fields largest (`int64`, pointer) to smallest (`bool`) shrinks struct alignment padding in memory-hot paths.

### 7. Key Points

- ✅ Initialize with **named fields** cleanly.
- ✅ Prefer **embedding interfaces/structs** for behavior reuse.
- ✅ Backtick tags drive `json`, `db`, and validation libs.

---

## Page 9 — Functions, Multi-Return & Closures

*`(T, error)` Returns, Variadic `...T`, First-Class Funcs & Named Return Pitfalls*

> [!TIP]
> Document named return values only to clarify `(lat, lon float64)` in docs — avoid bare `return` inside long functions because it hurts readability!

### 1. Multiple Return Values & Error Idiom

**Value First, Error Last (Universal Go Convention):**

```go
func ParsePort(s string) (int, error) {
    if s == "" {
        return 0, errors.New("empty port")
    }
    return strconv.Atoi(s)
}
port, err := ParsePort(os.Getenv("PORT"))
```

### 2. Blank Identifier `_`

- `n, _ := ...` discards an unwanted return, NEVER discard `err` silently without comment!

### 3. Variadic `...T` & Functional Options

**Variadic Parameters & Spreading Existing Slices:**

```go
func Sum(nums ...int) int {
    total := 0
    for _, n := range nums { total += n }
    return total
}
Sum(1, 2, 3)
vals := []int{4, 5}
Sum(vals...) // spread slice with ...
```

### 4. Functions Are Values

**Type Alias For Handler:**

```go
type Handler func(int) error
// pass, store in slice/map!
```

### 5. Closures & State Capture

**Closures Capture Outer Variables By Reference:**

```go
func Counter() func() int {
    n := 0
    return func() int {
        n++
        return n
    }
}
```

- Great for **HTTP middleware wrappers**, factory generators & `slices.SortFunc` comparators.

### 6. Key Points

- ✅ Errors are **explicit return values**, never hidden thrown exceptions.
- ✅ Avoid bare `return` in long funcs.
- ✅ Pass `slice...` to unpack into `...T`.

---

## Page 10 — Methods: Value vs Pointer

*Receiver Mechanics, Interface Method Sets, Consistency & `nil` Receivers*

> [!TIP]
> Pick either ALL pointer receivers or ALL value receivers on a struct type — mixing them causes confusing interface satisfaction surprises!

### 1. Defining Value vs Pointer Receivers

**Read-Only Copy vs In-Place Mutation:**

```go
type Account struct { Balance int }

func (a Account) ReadOnly() int {
    return a.Balance // gets COPY of Account
}
func (a *Account) Deposit(n int) {
    a.Balance += n   // mutates caller's Account!
}
```

### 2. Auto-Address Sugar

- `acc.Deposit(50)` works on an addressable value `acc` because Go rewrites it to `(&acc).Deposit(50)`.

### 3. CRITICAL: Method Sets & Interfaces Table

| Receiver Type | Value `T` Satisfies? | Pointer `*T` Satisfies? |
|---|---|---|
| `(t T)` Value Receiver | Yes | Yes (auto-deref) |
| `(t *T)` Pointer Receiver | NO! (compile error) | Yes |

> [!NOTE]
> **Rule:** A non-pointer `T` value inside an interface does NOT hold `*T` methods — always pass `&MySvc{}` if methods mutate!

### 4. Safe `nil` Receivers!

**Methods Can Handle nil:**

```go
func (n *Node) Len() int {
    if n == nil { return 0 }
    return 1 + n.Next.Len()
}
```

### 5. Decision Checklist

- ✅ Need to **mutate state** (`Service`, `Client`, `Builder`) -> use **Pointer `(s *Svc)`** on ALL methods.
- ✅ Small immutable value (`time.Time`, `UUID`, `Point`) -> use **Value `(p Point)`** on ALL methods.

### 6. Method Values

- `fn := srv.Handle` binds `srv` automatically into a `func(...)` closure!

---

## Page 11 — Interfaces & Nil Trap

*Implicit Duck Typing, Small Interface Design & `(type, value)` Representation*

> [!TIP]
> Keep interfaces tiny (1-3 methods) and define them in the CONSUMER package, not the implementation package: 'Accept interfaces, return structs!'

### 1. Implicit Satisfaction (Zero `implements` Keyword!)

**Compile-Time Interface Verification Idiom:**

```go
type Saver interface {
    Save(ctx context.Context, d []byte) error
}
// MemStore automatically satisfies Saver if it has Save(...)!
type MemStore struct{}
func (m *MemStore) Save(ctx context.Context, d []byte) error {
    return nil
}
var _ Saver = (*MemStore)(nil) // compile check!
```

### 2. Power of Stdlib Small Interfaces

- `io.Reader` (1 method)
- `io.Writer` (1 method)
- `error` (`Error() string`)
- `fmt.Stringer`

### 3. #1 Go Interview Trap: Typed Nil != `nil` Interface!

```mermaid
flowchart LR
    N0["var err error = nil — (type=nil, val=nil)"] --> N1["err == nil -> TRUE"]
    N1 --> N2["var p *MyErr = nil — err = p"]
    N2 --> N3["(type=*MyErr, val=nil) — err == nil -> FALSE!"]
```

**Always Return Literal `nil` For error, Not Typed `*MyErr`:**

```go
func run() error {
    var p *MyErr = nil
    return p // BAD! caller sees err != nil!
}
// FIX: declare `var err error` or explicitly `return nil`!
```

### 4. Why Does This Happen?

- An interface is a **2-word tuple**: `(concreteType, pointerValue)`. It is `nil` ONLY when **BOTH words are nil**!

### 5. Consumer-Side Interfaces

- ✅ Don't create Java-style `IUserRepository` interfaces up front — accept minimal interfaces only where mocking or swapping behavior is actually needed.

### 6. Key Points

- ✅ Use `var _ Iface = (*Impl)(nil)` guards.
- ✅ Return concrete structs + literal `nil` errors.

---

## Page 12 — Type Assertions & Switches

*Unwrapping Interface Values Safely With `comma-ok`, Type Switches & When To Use `any`*

> [!TIP]
> Always use the `val, ok := x.(T)` comma-ok form — a single-return `x.(T)` assertion panics immediately if the runtime type differs!

### 1. Safe Type Assertion (`comma-ok` Pattern)

**Inspecting Underlying Concrete or Interface Types:**

```go
var v any = "hello"
s, ok := v.(string) // safe! ok=true
if !ok { return errors.New("expected string") }

// Also checks optional capability interfaces:
if f, ok := w.(http.Flusher); ok {
    f.Flush()
}
```

### 2. Avoid Unchecked Cast

- ❌ `n := v.(int)` without `ok` crashes the process if `v` is not an `int`!

### 3. Type Switch for Clean Variant Dispatch

**Matching Concrete Types Without Reflection Overhead:**

```go
func describe(x any) string {
    switch v := x.(type) {
    case int:
        return fmt.Sprintf("int:%d", v)
    case string:
        return "str:" + v
    default:
        return fmt.Sprintf("other:%T", v)
    }
}
```

### 4. `any` vs `interface{}`

- `any` (Go 1.18+) is an exact **built-in alias** for `interface{}`. Prefer `any` everywhere in modern Go!

### 5. Reflection (`reflect`) Caution

- Reserve `reflect` for serializers/ORMs; generics & interfaces keep app code **type-safe & 10x faster**.

### 6. `%T` Debug Verb

- `fmt.Printf("%T", x)` prints any value's runtime concrete type instantly without writing reflection.

### 7. Key Points

- ✅ Prefer **interfaces or generics** before `any`.
- ✅ Never omit `, ok` on `x.(T)`.
- ✅ Probe optional interfaces like `http.Flusher` cleanly.

---

## Page 13 — Generics & Type Constraints

*Type Parameters `[T C]`, Union Constraints `~int`, `cmp.Ordered` & Generic Aliases*

> [!TIP]
> Use generics for data structures & slice/map helpers — don't turn readable `func Save(Store)` APIs into generic over-abstraction!

### 1. Generic Functions, Structs & `cmp.Ordered`

**Type-Safe Reusable Logic With Zero Boxing:**

```go
import "cmp"

func Min[T cmp.Ordered](a, b T) T {
    if a < b { return a }
    return b
}

type Set[T comparable] map[T]struct{}
func (s Set[T]) Add(v T) { s[v] = struct{}{} }
```

### 2. Built-In Constraints

| Constraint | Allows |
|---|---|
| `any` | Any Go type |
| `comparable` | `==` and `!=` |
| `cmp.Ordered` | `<`, `<=`, `>`, `>=` |

### 3. Custom Unions & Underlying Types (`~T`)

**Tilde (~) Includes Named Types Such As type UserID int64:**

```go
type Number interface {
    ~int | ~int64 | ~float64
}
func SumAll[T Number](xs []T) T {
    var total T
    for _, x := range xs { total += x }
    return total
}
```

### 4. Go 1.24 Generic Type Aliases

**Parameterized Alias:**

```go
type Pair[A, B any] = Tuple[A, B]
// Full support in Go 1.24!
```

### 5. Real-World Sweet Spots

- ✅ Typed caches, ring buffers, worker pools, `Map`/`Filter` helpers, and `Optional`/`Result` wrappers.
- ✅ **Stdlib:** Built-in `min(a, b)` & `max(a, b)` work cleanly for all ordered types without writing generics!

### 6. When NOT To Use

- ❌ Don't add `[T IoReader]` when accepting plain interface `r io.Reader` is simpler & cleaner.

---

## Page 14 — Error Handling Philosophy

*Errors Are Values: Wrapping With `%w`, Sentinel Errors & Custom Error Structs*

> [!TIP]
> Handle each error ONCE: either wrap and return it with context OR log and absorb it — never both log and return (causes duplicate noise)!

### 1. Sentinel Errors vs Wrapped Context (`%w`)

**Adding Call-Site Context While Preserving Underlying Error:**

```go
var ErrNotFound = errors.New("record not found")

func FindOrder(id string) (*Order, error) {
    o, err := db.Get(id)
    if err != nil {
        // %w wraps chain; %v hides internal details!
        return nil, fmt.Errorf("find order %s: %w", id, err)
    }
    return o, nil
}
```

### 2. Error String Rules

- ✅ Lowercase start, NO trailing period (e.g. `"open config"`, not `"Failed."`), because callers prepend context!

### 3. Structured Custom Error Types

**Attach HTTP Status, Code or Retry Metadata:**

```go
type APIError struct {
    Status int
    Msg    string
}
func (e *APIError) Error() string {
    return fmt.Sprintf("api %d: %s", e.Status, e.Msg)
}
```

### 4. `%w` vs `%v` Security

- Use `%w` when callers need `errors.Is/As`; use `%v` at **public boundary** if coupling internals isn't desired.

### 5. Early Return Happy Path

- ✅ Indent error checks cleanly & keep the normal flow un-indented down the left margin (`if err != nil { return err }`).

### 6. Key Points

- ✅ Errors are normal return values.
- ✅ Wrap once with `fmt.Errorf("...: %w", err)`.
- ✅ Prefix errors with noun/action context.

---

## Page 15 — Error Inspection & Panic Rules

*Traversing Error Chains With `errors.Is`/`As`, Multi-Errors (`Join`) & When Panic Is Allowed*

> [!TIP]
> Never compare wrapped errors with `err == ErrNotFound`! Always use `errors.Is(err, ErrNotFound)` which walks the entire `%w` chain.

### 1. Walking Error Trees: `errors.Is` & `errors.As`

**Safe Matching Regardless of Wrapping Depth:**

```go
if errors.Is(err, sql.ErrNoRows) {
    http.Error(w, "missing", 404)
    return
}
var apiErr *APIError
if errors.As(err, &apiErr) {
    http.Error(w, apiErr.Msg, apiErr.Status)
}
```

### 2. Aggregating Errors

**`errors.Join` (Go 1.20+):**

```go
err := errors.Join(e1, e2)
// Is/As checks BOTH!
```

### 3. Panic & Recover: Strictly Exceptional!

| Situation | Use `return err` | Use `panic` |
|---|---|---|
| Bad user input / network down | Yes (Expected) | NEVER |
| Missing required startup ENV | Log & exit(1) | Avoid in libs |
| Compiler/programmer bug invariant | Or check cleanly | Acceptable |
| HTTP handler crash protection | Middleware recovers | recover() edge |

### 4. Recovery Pattern

**Inside HTTP Middleware:**

```go
defer func() {
    if r := recover(); r != nil {
        logErr(r)
    }
}()
```

### 5. Why `Must*` Helpers Exist Only for Init/Compile

- `regexp.MustCompile(...)` & `template.Must(...)` panic ONLY on hardcoded invalid literals at startup — NEVER call `Must*` on user-supplied patterns!

### 6. Key Points

- ✅ Use `errors.Is` (sentinels) & `errors.As` (types).
- ✅ Use `errors.Join` for cleanup/validation lists.
- ✅ Libraries MUST NEVER panic across package bounds.

---

## Page 16 — Packages & Project Layout

*Exported Identifiers, Compiler-Enforced `internal/`, Flat Packages & Avoiding `init()`*

> [!TIP]
> Go enforces encapsulation at the PACKAGE level, not file level — every file in the same directory shares private lowercase identifiers!

### 1. Practical Standard Go Service Layout

**Idiomatic Structure (Start Simple, Grow Only When Needed):**

```bash
myservice/
  cmd/api/main.go          # entrypoints (wires deps)
  internal/                # compiler-blocked external imports!
    order/                 # domain + repo + HTTP handler
    config/                # typed env config loader
  pkg/httputil/            # optional shared public pkgs
  go.mod & go.sum
```

### 2. Capitalization Rule

- `UserService` (**Upper**) = Exported publicly.
- `parseToken` (**Lower**) = Private to package.

### 3. Compiler-Enforced `internal/` Protection

- Code under `acme/internal/...` can ONLY be imported by siblings rooted inside `acme/` — external modules get a **compile error**!

### 4. Circular Imports Are Illegal

- ❌ `pkg A` importing `pkg B` importing `pkg A` fails compilation — organize packages cleanly as a **DAG** or extract shared interfaces.

### 5. Avoid Magic `init()` Side Effects

- Avoid `func init()` opening DBs or hidden globals — pass dependencies explicitly from `main()` for **100% testability**!

### 6. Package Naming Rules

- ✅ Short lowercase nouns (`http`, `order`, `auth`) — NEVER generic buckets like `utils/`, `helpers/`, or `common/`!
- ✅ Avoid stutter: write `order.Service` rather than `order.OrderService`.

### 7. Doc Comments

- Start exported doc comments with the symbol name: `// Parse loads ...` for `pkg.go.dev`.

---

## Page 17 — Iterators (`iter`) & Stdlib (1.23+)

*Push Iterators (`range`-Over-Func), `iter.Seq`, `slices.Collect` & `maps.Keys`*

> [!TIP]
> Go 1.23 unified custom lazy iteration right into `for x := range mySeq` — zero intermediate slice allocations needed!

### 1. Writing a Custom Range Iterator (`iter.Seq[V]`)

**Lazy Generator With Early Break Support:**

```go
import "iter"

func Evens(limit int) iter.Seq[int] {
    return func(yield func(int) bool) {
        for i := 0; i <= limit; i += 2 {
            if !yield(i) { return } // stops on break!
        }
    }
}
for n := range Evens(10) { fmt.Println(n) }
```

### 2. Key + Value `Seq2`

- `iter.Seq2[K, V]` yields pairs (`yield(k, v)`) — e.g. streaming DB rows `(row, err)` lazily!

### 3. Built-In `slices` + `maps` Iterator Helpers (1.23+)

**Compose Zero-Alloc Lazy Pipelines With slices/maps:**

```go
keys := slices.Sorted(maps.Keys(scores))
for _, k := range slices.Backward(keys) {
    fmt.Println(k, scores[k])
}
for chunk := range slices.Chunk(items, 50) {
    saveBatch(chunk) // clean fixed-size batches!
}
```

### 4. Materializing Seq

**Convert Seq -> []T:**

```go
out := slices.Collect(seq)
mp := maps.Collect(seq2)
```

### 5. Why `iter.Pull` Rarely Needed vs `yield`

- Standard `for range` uses push (`yield`) smoothly; reach for `iter.Pull` only when zipping two independent streams.

### 6. Watch `yield` Return Value!

- ❌ Ignoring `if !yield(v)` causes a runtime panic (`range function continued iteration after loop exited`)!

### 7. Key Points

- ✅ `slices.Chunk`, `slices.Backward`, `maps.Keys` replace old loops.
- ✅ Always check `if !yield(...) { return }` cleanly.

---

## Page 18 — Memory & Garbage Collector

*Tri-Color Concurrent GC, Tuning `GOGC` vs `GOMEMLIMIT` & Low-Allocation Idioms*

> [!TIP]
> Set `GOMEMLIMIT=900MiB` in a 1 GiB Kubernetes container so Go's GC runs aggressively before hitting the container OOM killer!

### 1. How Go's Low-Latency Tri-Color GC Works

```mermaid
flowchart LR
    N0["Concurrent Mark — Tri-Color Graph"] --> N1["Write Barrier — Runs Alongside App"]
    N1 --> N2["Sub-ms STW Pause — < 500 Microsecs"]
    N2 --> N3["Sweep & Reuse — Spans & Arenas"]
```

- Unlike stop-the-world GC pauses of older runtimes, Go's GC runs **concurrently with your goroutines**, targeting sub-millisecond STW pauses!

### 2. Tuning Knobs

| Env Var | Role |
|---|---|
| `GOGC=100` | Target heap growth % |
| `GOMEMLIMIT` | Soft total RAM ceiling |

### 3. Production Allocation-Reduction Patterns

- ✅ **Pre-size slices/maps:** `make([]Item, 0, len(in))` avoids repeated backing-array growth.
- ✅ **`sync.Pool`:** Reuse scratch buffers across high-RPS HTTP requests (never pool DB conns here!).
- ✅ **Avoid interface boxing in tight loops:** Keep concrete structs instead of `[]any`.
- ✅ **Reuse `[]byte` buffers:** Write into caller-provided buffers (`dst = append(dst, ...)`).

### 4. Weak Pointers (Go 1.24)

- `weak.Make(ptr)` in Go 1.24 enables canonical caches that allow GC collection when RAM is tight!

### 5. Common Memory Leaks in Go

- ❌ Forgotten **goroutines blocked forever** keep their stacks + referenced objects alive!
- ❌ Unclosed `http.Response.Body` leaks sockets + TCP buffers.
- ❌ Appending endlessly to a global slice/map without eviction.

### 6. Key Points

- ✅ Set `GOMEMLIMIT` (~85-90% of container limit).
- ✅ Profile before optimizing (`pprof` heap).

---

## Page 19 — File I/O, Streams & `embed`

*`io.Reader`/`io.Writer` Pipelines, Buffered Streaming (`bufio`), `os.Root` (1.24) & `//go:embed`*

> [!TIP]
> Use `io.Copy(dst, src)` for large files instead of `os.ReadFile` — `io.Copy` streams in a 32 KB buffer using constant memory!

### 1. Streaming vs Loading Whole Files

**Small Config vs Large Line/Stream Processing:**

```go
data, err := os.ReadFile("cfg.yaml") // small file OK

// Stream large file line-by-line (O(1) RAM):
sc := bufio.NewScanner(file)
for sc.Scan() {
    process(sc.Text())
}
if err := sc.Err(); err != nil { return err }
```

### 2. Scanner 64KB Limit!

- ❌ `bufio.Scanner` fails lines > 64 KB unless you call `sc.Buffer(buf, max)` or use `bufio.Reader`!

### 3. Embedding Assets Right Into Binary (`//go:embed`)

**Ship HTML Templates, SQL Migrations & Frontend Dist Inside Binary:**

```go
import "embed"

//go:embed migrations/*.sql
var migrationsFS embed.FS

// Serves via standard io/fs everywhere:
fs.ReadFile(migrationsFS, "migrations/001.sql")
```

### 4. Go 1.24 `os.Root` Safety

- `os.OpenRoot(dir)` prevents `../` symlink path-traversal escapes strictly inside the OS kernel!

### 5. Composable `io` Stdlib Building Blocks

| Helper | Stream Superpower |
|---|---|
| `io.LimitReader(r, n)` | Protect server from huge upload bombs! |
| `io.TeeReader(r, hash)` | Compute SHA-256 hash WHILE reading stream once |
| `io.MultiWriter(f, os.Stdout)` | Write output to log file & console simultaneously |

### 6. Key Points

- ✅ Always check `sc.Err()` after `Scanner`.
- ✅ Cap untrusted reads with `io.LimitReader`.
- ✅ Bundle migrations/assets with `embed.FS`.

---

## Page 20 — JSON Encoding & Struct Tags

*Streaming Decoders, Tag Modifiers (`omitempty`, Go 1.24 `omitzero`) & Strict Parsing*

> [!TIP]
> Always wrap HTTP `r.Body` with `http.MaxBytesReader` + `dec.DisallowUnknownFields()` so malformed or bloated JSON fails safely!

### 1. Marshaling & Streaming Decoding

**Strict HTTP Request Body Parsing:**

```go
r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1 MB cap
dec := json.NewDecoder(r.Body)
dec.DisallowUnknownFields()

var req CreateOrderReq
if err := dec.Decode(&req); err != nil {
    http.Error(w, "invalid JSON", 400)
    return
}
```

### 2. Marshal vs Encoder

- `json.Marshal` -> `[]byte` (good for testing).
- `json.NewEncoder(w)` streams straight to `http.ResponseWriter`.

### 3. Essential JSON Struct Tag Reference

| Tag | Behavior |
|---|---|
| `` `json:"user_id"` `` | Maps Go `UserID` <-> JSON `user_id` |
| `` `json:"-"` `` | Completely hidden (passwords, secrets!) |
| `` `json:"bio,omitempty"` `` | Omits `""` / `0` / `nil`, NOT zero structs! |
| `` `json:"ts,omitzero"` `` | Go 1.24: Omits zero `time.Time` & `IsZero()` structs! |

### 4. Distinguish Null vs Missing

- Use pointer fields (`*string`) on PATCH DTOs so omitted (`nil`) differs from empty (`""`)!

### 5. Trap: Unexported Fields Silently Dropped!

- ❌ Lowercase fields produce `{}` in `encoding/json` with zero errors — export JSON struct fields!

### 6. Large Integers in JS Clients

- Add `,string` (`ID int64` -> `"123"`) so browsers don't lose precision past `2^53`.

### 7. Key Points

- ✅ Use `omitzero` (Go 1.24) for `time.Time`.
- ✅ Hide sensitive fields with `` `json:"-"` ``.
- ✅ Cap body size with `MaxBytesReader`.

---

## Page 21 — Time, Durations & Timers

*Reference Layout `2006-01-02`, Monotonic Clocks & Timer Memory Leaks*

> [!TIP]
> Go formatting uses a concrete date (`Mon Jan 2 15:04:05 MST 2006` = `1 2 3 4 5 6 7`), NOT `%Y-%m-%d`! Prefer built-in `time.RFC3339`.

### 1. Parsing, Formatting & Arithmetic

**Type-Safe Durations & UTC Storage:**

```go
now := time.Now().UTC()
iso := now.Format(time.RFC3339)
exp := now.Add(15 * time.Minute)

t, err := time.Parse("2006-01-02", "2026-12-14")
elapsed := time.Since(start) // uses monotonic clock!
```

### 2. Why `time.Since` Is Safe

- ✅ `time.Now()` embeds a **monotonic clock**, preventing NTP wall-clock jumps from making latency negative!

### 3. Timer & Ticker Rules (Go 1.23 Fixes GC!)

**Looping Safely With Timer & Ticker:**

```go
tick := time.NewTicker(5 * time.Second)
defer tick.Stop() // ALWAYS stop tickers!
for {
    select {
    case <-ctx.Done():
        return
    case <-tick.C:
        poll()
    }
}
```

### 4. Go 1.23 Improvement

- Go 1.23 lets unreferenced `NewTicker`/`NewTimer` get GC'd immediately, still call `defer tick.Stop()` cleanly!

### 5. Unit Testing Clocks Deterministically

- Pass a `now func() time.Time` dependency (or `testing/synctest` experimental in Go 1.24!) instead of `time.Sleep` in tests.

### 6. Serialize UTC Always

- Strip local timezone skew before DB writes: store `t.UTC()`, compare with `t1.Equal(t2)` instead of `==`!

### 7. Key Points

- ✅ Use `time.RFC3339` / `2006-01-02`.
- ✅ Compare instants with `.Equal()`, never `==`.
- ✅ Multiply units: `5 * time.Second`.

---

## Page 22 — Goroutines & GMP Scheduler

*2 KB Growable Stacks, M:N Kernel Thread Multiplexing, Work Stealing & Preemption*

> [!TIP]
> Spawning 100,000 goroutines takes ~200 MB RAM vs ~100 GB for OS threads — still NEVER spawn unbounded goroutines without a bounded lifetime!

### 1. How the GMP Runtime Scheduler Works

```mermaid
flowchart LR
    N0["G (Goroutine) — 2 KB User Stack"] --> N1["P (Processor) — Local Run Queue"]
    N1 --> N2["M (OS Thread) — 1 per CPU Core"]
    N2 --> N3["Work Stealing — Steals Idle Gs!"]
```

| Letter | Entity | Count / Behavior |
|---|---|---|
| `G` | Goroutine | Thousands+ lightweight green threads; stack grows dynamically |
| `P` | Logical Processor | Equals `GOMAXPROCS` (CPU cores / cgroup quota) |
| `M` | Machine OS Thread | Parks/switches `G` cleanly on syscall/channel block |

### 2. Launching a Goroutine

**Fire With go Keyword:**

```go
go sendEmail(userID)
// Runs concurrently!
// Note: main() exit kills all!
```

### 3. Go Scheduler Inside Containers

- Go reads host cores instead of Docker CPU quota by default; libs like `uber-go/automaxprocs` tune `GOMAXPROCS` cleanly to cgroup limits!

### 4. Asynchronous Preemption

- Since Go 1.14, tight CPU loops are **preempted cleanly** every ~10 ms so one busy loop never starves other goroutines!

### 5. Key Points

- ✅ **G** = tiny stack; **P** = queue; **M** = OS thread.
- ✅ When `main()` returns, ALL running goroutines terminate immediately.
- ✅ Always coordinate shutdown via `WaitGroup` or `context`.

---

## Page 23 — Channels & Close Semantics

*CSP Synchronization, Unbuffered Handoff vs Buffered Queues & Channel Axioms*

> [!TIP]
> 'Do not communicate by sharing memory; instead, share memory by communicating.' ONLY the SENDER ever calls `close(ch)` — never the receiver!

### 1. Unbuffered vs Buffered Channels

**Directional Channel Parameters Catch Misuse At Compile Time:**

```go
ch := make(chan Job)      // unbuffered (sync handoff)
q  := make(chan Job, 32)  // buffered queue (cap=32)

func worker(jobs <-chan Job, res chan<- Result) {
    for j := range jobs { // stops cleanly when closed!
        res <- process(j)
    }
}
```

### 2. Comma-Ok Receive

**Detect Closed Channel:**

```go
v, ok := <-ch
// ok == false means closed & drained!
```

### 3. The 4 Golden Channel Axioms (Memorize This!)

| Operation | Nil Channel | Open Channel | Closed Channel |
|---|---|---|---|
| Send (`ch <- x`) | Blocks forever | Sends / waits | PANICS! |
| Receive (`<-ch`) | Blocks forever | Receives / waits | Returns zero immediately! |
| `close(ch)` | PANICS! | Closes cleanly | PANICS! |

### 4. Why Nil Channels Rock

- Assigning `ch = nil` inside a `select` cleanly **disables that branch dynamically**!

### 5. Directional Params Enforced

- ✅ `chan<- T` (send-only) rejects `<-ch` at compile time, stopping receiver `close()` bugs.

### 6. Signaling Without Data

- `done := make(chan struct{})`; `close(done)` broadcasts shutdown to **every listening goroutine at once**!

### 7. Key Points

- ✅ Sender owns `close(ch)`.
- ✅ Closed channel yields zero + `ok=false` forever.
- ✅ Always ask: why does a buffer need size `N`?

---

## Page 24 — `select`, Timeouts & Pools

*Multiplexing Multiple Channels, Cancellation Paths & Bounded Worker Pool Pattern*

> [!TIP]
> If multiple `select` cases are ready simultaneously, Go picks ONE **uniformly at random** — never assume top-to-bottom priority inside `select`!

### 1. Multiplexing Channels With `select` + Context

**Race Data Channel Against Cancellation / Deadline:**

```go
select {
case msg := <-inbox:
    handle(msg)
case <-ctx.Done():
    return ctx.Err() // graceful cancellation exit!
case <-time.After(2 * time.Second):
    return ErrTimeout
}
// Add `default:` ONLY for non-blocking poll!
```

### 2. Avoid Hot Busy-Loops

- ❌ `for { select { ... default: } }` spins CPU at **100%**! Drop `default:` inside worker loops.

### 3. Bounded Worker Pool (Classic Production Pattern)

**Cap Concurrency to N Workers Safely:**

```go
jobs := make(chan Task, 100)
var wg sync.WaitGroup
for range 8 { // 8 bounded workers
    wg.Add(1)
    go func() {
        defer wg.Done()
        for j := range jobs { work(j) }
    }()
}
// push jobs, close(jobs), then wg.Wait()
```

### 4. WaitGroup Shortcut?

- `errgroup.SetLimit(8)` handles bounded concurrency + context cancellation + error propagation cleanly in 5 lines!

### 5. Pipeline Stage Shape

```mermaid
flowchart LR
    N0["Generator — -> out chan"] --> N1["N Workers — Transform Fan-Out"]
    N1 --> N2["Fan-In Merge — Collect Results"]
```

### 6. Key Points

- ✅ Always include `case <-ctx.Done():` in blocking selects.
- ✅ Close `jobs` once all tasks are queued so workers exit.

---

## Page 25 — `sync` Primitives & Atomics

*Protecting State With `Mutex`/`RWMutex`, `WaitGroup`, `sync.OnceValue` & `sync/atomic`*

> [!TIP]
> Use channels to coordinate **control flow & pipelines**, and `sync.Mutex` / `atomic` to protect **simple shared in-memory state** — pick whichever is clearer!

### 1. Critical Sections With `sync.RWMutex`

**Multiple Concurrent Readers OR One Exclusive Writer:**

```go
type SafeCache struct {
    mu sync.RWMutex // zero-value usable immediately!
    m  map[string]string
}
func (c *SafeCache) Get(k string) string {
    c.mu.RLock()
    defer c.mu.RUnlock()
    return c.m[k]
}
```

### 2. Mutex Rules

- ❌ Go `Mutex` is **NOT re-entrant** — calling `Lock()` twice on the same goroutine deadlocks forever!

### 3. `sync.OnceValue` & Lock-Free `sync/atomic` (Go 1.19+)

**Modern Type-Safe Atomics & Lazy Singletons:**

```go
// Thread-safe lazy initializer (Go 1.21+):
var loadCfg = sync.OnceValue(func() Config {
    return readDiskConfig()
})

// Type-safe atomic counter (no mutex overhead!):
var active atomic.Int64
active.Add(1)
```

### 4. Never Copy Mutexes!

- Always take pointer `(c *SafeCache)` and verify no copies exist with `go vet`.

### 5. Quick Choosing Guide

| Tool | Best Use Case |
|---|---|
| `atomic.Int64/Bool` | Counters, feature flags, shutdown bools |
| `sync.Mutex` | Struct invariants, caches, fast critical sections |
| `sync.RWMutex` | Read-heavy (>90% reads) lookup caches |
| `sync.WaitGroup` | Waiting for known batch of goroutines |

### 6. Key Points

- ✅ `defer mu.Unlock()` prevents forgotten unlocks.
- ✅ Keep lock sections tiny — NO network I/O while holding a lock!

---

## Page 26 — Races, Leaks & `errgroup`

*Catching Data Races (`-race`), Eliminating Goroutine Leaks & Structured Concurrency*

> [!TIP]
> ALWAYS run `go test -race ./...` in CI — a data race in Go is undefined behavior that corrupts memory silently in production!

### 1. Structured Concurrency With `golang.org/x/sync/errgroup`

**Run Parallel Calls, Cancel Siblings on First Error:**

```go
g, ctx := errgroup.WithContext(parentCtx)
g.SetLimit(10) // optional concurrency cap!

for _, id := range ids {
    g.Go(func() error {
        return fetchUser(ctx, id)
    })
}
if err := g.Wait(); err != nil { return err }
```

### 2. Why `errgroup` Wins

- ✅ Replaces error channels + manual `WaitGroup` + cancellation boilerplate cleanly!

### 3. Top 3 Concurrency Bugs & How To Fix Them

| Bug | Cause | Clean Fix |
|---|---|---|
| **Data Race** | Concurrent write + read without lock | Run `go test -race`, add Mutex/chan |
| **Goroutine Leak** | Unbuffered send blocks when reader returned | `make(chan T, 1)` or `select` + `ctx.Done()` |
| **Deadlock** | Lock A->B vs B->A or unclosed `WaitGroup` | Consistent lock order + `defer wg.Done()` |

### 4. Leak Check in Tests

- `go.uber.org/goleak.VerifyNone(t)` detects leaked goroutines right inside unit tests!

### 5. Golden Rule Before Writing `go func()`

> [!NOTE]
> **Never launch a goroutine unless you know EXACTLY how and when it terminates** — attach a `context.Context` or closed channel every single time!

### 6. Key Points

- ✅ Enable `-race` in CI builds/tests.
- ✅ Reach for `errgroup` first for parallel tasks.
- ✅ Buffer result channels `cap=1` on timeout selects.

---

## Page 27 — `context` & Graceful Shutdown

*Deadline Propagation, Cancellation Trees, Request Values & Zero-Drop Server Drain*

> [!TIP]
> `ctx` MUST be the first parameter (`func Get(ctx context.Context, ...)`) — NEVER store a `context.Context` inside a long-lived struct!

### 1. Deriving Timeouts & Cancellations

**ALWAYS Call `defer cancel()` To Free Timer Resources:**

```go
ctx, cancel := context.WithTimeout(req.Context(), 3*time.Second)
defer cancel() // frees child timer immediately on return!

row, err := db.QueryRowContext(ctx, query, id)
if errors.Is(err, context.DeadlineExceeded) {
    http.Error(w, "upstream timeout", 504)
}
```

### 2. `context.WithoutCancel`

- Go 1.21 `context.WithoutCancel(ctx)` detaches cancellation for async audit logs while keeping trace IDs!

### 3. Zero-Drop Graceful HTTP Server Shutdown

**Catch SIGINT / SIGTERM With `signal.NotifyContext`:**

```go
rootCtx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
defer stop()
go srv.ListenAndServe()
<-rootCtx.Done() // waits for SIGTERM
shutCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
defer cancel()
srv.Shutdown(shutCtx) // finishes active requests!
```

### 4. `Context.Value` Rules

- ❌ Store ONLY request-scoped metadata (`traceID`) with **unexported struct keys** — never optional func args!

### 5. Root Context Choice

- Use `context.Background()` at entrypoints (`main`, requests); use `context.TODO()` temporarily during refactors.

### 6. Cancellation Flows Down

- ✅ Cancelling a parent automatically cancels ALL derived child contexts, SQL queries & outbound HTTP calls!

### 7. Key Points

- ✅ `ctx` is always arg #1.
- ✅ Always `defer cancel()` cleanly.
- ✅ `NotifyContext` + `srv.Shutdown` avoids dropped deploys.

---

## Page 28 — `net/http` & Go 1.22 Routing

*Method Routing `GET /items/{id}`, Path Params, Custom Clients & DefaultClient Trap*

> [!TIP]
> NEVER use `http.Get()` or `http.DefaultClient` in production — its default Timeout is `0` (wait forever until file descriptors exhaust)!

### 1. Go 1.22+ Enhanced Stdlib `http.ServeMux`

**Zero-Dependency Method Matching & `{id}` Path Params:**

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /health", healthHandler)
mux.HandleFunc("GET /orders/{id}", func(w http.ResponseWriter, r *http.Request) {
    id := r.PathValue("id") // built-in since Go 1.22!
    writeJSON(w, 200, map[string]string{"id": id})
})
// Wildcards: "GET /files/{path...}" matches rest of path
```

### 2. No Router Needed?

- With Go 1.22+ `ServeMux`, many APIs need zero third-party router (`chi`/`gin` only for extras)!

### 3. Production HTTP Client Setup

**Reuse One Shared `*http.Client` With Timeouts & Pooling:**

```go
client := &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConnsPerHost: 50,
    },
}
req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
resp, err := client.Do(req)
if err != nil { return err }
defer resp.Body.Close() // ALWAYS drain & close!
```

### 4. Body Close Leak!

- ❌ Forgetting `resp.Body.Close()` prevents TCP connection reuse & leaks sockets!

### 5. Check Non-2xx Status Codes!

- `client.Do` returns `err == nil` on HTTP 404 or 500 — always inspect `resp.StatusCode` explicitly!

### 6. Reuse `*http.Client`

- Creating a new `http.Client` per request destroys keep-alive pooling & leaks sockets!

### 7. Key Points

- ✅ Use `"METHOD /path/{id}"` in `ServeMux`.
- ✅ Always set `Timeout` + `NewRequestWithContext`.
- ✅ Always `defer resp.Body.Close()`.

---

## Page 29 — Middleware & Hardened Server

*Composable `func(http.Handler) http.Handler`, Slowloris Timeouts & Request Size Guards*

> [!TIP]
> Never deploy bare `http.ListenAndServe(":8080", mux)` publicly — configure `&http.Server{ReadHeaderTimeout: ...}` to stop Slowloris attacks!

### 1. Standard Composable Middleware Pattern

**Zero-Magic `http.Handler` Wrapper Function:**

```go
func RecoverPanic(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rec := recover(); rec != nil {
                slog.Error("panic", "err", rec)
                http.Error(w, "internal error", 500)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

### 2. Middleware Order

```mermaid
flowchart TB
    L0["RecoverPanic (Outer)"]
    L0 --> L1["RequestLogger"]
    L1 --> L2["AuthJWT"]
    L2 --> L3["Route Handler (Inner)"]
```

### 3. Hardened `http.Server` Timeouts Table

| Field | Recommended | Protects Against |
|---|---|---|
| `ReadHeaderTimeout` | `5 * time.Second` | Slowloris half-open header attacks |
| `ReadTimeout` | `15 * time.Second` | Slow/stalled upload connections |
| `WriteTimeout` | `30 * time.Second` | Hung clients blocking server sockets |
| `IdleTimeout` | `60 * time.Second` | Keep-alive socket hoarding |

### 4. Per-Route Deadlines

- Go 1.20+ `http.NewResponseController` lets SSE handlers extend `.SetWriteDeadline(...)` cleanly!

### 5. Avoid Writing Body Twice

- ❌ Always `return` immediately after `http.Error(...)` — header writes can't be undone after first `Write`!

### 6. Limit Request Bodies

- Wrap `r.Body = http.MaxBytesReader(w, r.Body, 2<<20)` early so large payloads fail fast with 413.

### 7. Key Points

- ✅ Standard `func(Handler) Handler` composes everywhere.
- ✅ Always configure explicit server timeouts.
- ✅ Recover panics cleanly at outer HTTP edge.

---

## Page 30 — Structured Logging (`log/slog`)

*JSON Production Logs, Typed Attributes, Dynamic `LevelVar` & Context Correlation*

> [!TIP]
> Use `slog.New(slog.NewJSONHandler(os.Stdout, ...))` with typed fields (`slog.String`, `slog.Int`) — zero reflection cost in hot paths!

### 1. Initializing & Emitting Typed Structured Logs

**Fast JSON Logs With Persistent Request Fields:**

```go
lvl := new(slog.LevelVar) // defaults to Info
h := slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: lvl})
log := slog.New(h)
slog.SetDefault(log)

reqLog := log.With(slog.String("req_id", reqID))
reqLog.Info("order paid", slog.Int("cents", 4900))
```

### 2. Dynamic Debug Level

**Toggle At Runtime:**

```go
lvl.Set(slog.LevelDebug)
// Zero restart needed!
```

### 3. High-Performance `LogAttrs` & Secret Safety

**Implement `slog.LogValuer` To Mask Secrets Automatically:**

```go
type SecretToken string
func (SecretToken) LogValue() slog.Value {
    return slog.StringValue("[REDACTED]")
}
// Zero chance of accidental token leak anywhere in logs!
log.LogAttrs(ctx, slog.LevelWarn, "slow query",
    slog.Duration("took", elapsed),
)
```

### 4. Always Log to Stdout

- ✅ 12-factor containers emit JSON lines to `os.Stdout`; let Docker/K8s agents ship & index them.

### 5. Group Nested Fields Cleanly

- `slog.Group("http", slog.Int("status", 200))` produces clean nested JSON `{"http":{"status":200}}`.

### 6. Avoid String Concat

- ❌ Never `log.Info("user " + id)` — use key-value attributes so observability tools can query `user_id`!

### 7. Key Points

- ✅ Stdlib `log/slog` replaces `zap`/`logrus` for most apps.
- ✅ Implement `LogValuer` for PII/secrets.
- ✅ Bind `req_id` once with `log.With(...)`.

---

## Page 31 — SQL & `database/sql` Pooling

*Built-In Connection Pool Tuning, `Context` Queries, Transactions & `sqlc` Codegen*

> [!TIP]
> `sql.Open()` only validates driver setup and does NOT open a network connection — always call `db.PingContext(ctx)` on startup!

### 1. Tuning the Thread-Safe `*sql.DB` Pool

**Initialize Once in main() & Configure Pool Bounds:**

```go
db, err := sql.Open("pgx", dsn)
db.SetMaxOpenConns(25)                 // cap DB sockets
db.SetMaxIdleConns(25)                 // avoid thrashing!
db.SetConnMaxLifetime(5 * time.Minute) // recycle cleanly
if err := db.PingContext(ctx); err != nil { return err }
```

### 2. NEVER Build SQL Strings!

- ❌ ALWAYS pass `$1, $2` (Postgres) / `?` (MySQL) placeholders — `fmt.Sprintf` creates **SQL injection**!

### 3. Safe Transactions (`defer tx.Rollback()` Idiom)

**Zero-Leak Atomic Commit or Auto-Rollback:**

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil { return err }
defer tx.Rollback() // no-op if tx.Commit() succeeds!

if _, err := tx.ExecContext(ctx, "UPDATE ...", id); err != nil {
    return err
}
return tx.Commit()
```

### 4. Close `sql.Rows`!

**Check Both & Close:**

```go
defer rows.Close()
for rows.Next() { ... }
return rows.Err()
```

### 5. Modern Go DB Ecosystem: `sqlc` & `pgx`

- ✅ **`sqlc`:** Write pure SQL migrations/queries -> generates **type-safe, zero-reflection Go methods** at compile time!
- ✅ **`pgx/v5`:** Native Postgres driver supporting `pgxpool`, batching & COPY protocol directly.

### 6. Key Points

- ✅ Share ONE `*sql.DB` pool across the app.
- ✅ Always use `*Context` methods (`QueryContext`).
- ✅ Always `defer tx.Rollback()` & `rows.Close()`.

---

## Page 32 — Testing & Table-Driven Tests

*`*_test.go` Conventions, Subtests `t.Run`, `t.Helper()`, `t.Cleanup()` & `httptest`*

> [!TIP]
> Go needs zero external test runner — write clean table-driven subtests in `foo_test.go` and mark helpers with `t.Helper()` so failures point at the caller line!

### 1. Idiomatic Table-Driven Test + Subtests

**price_test.go (Clear Case Matrix With Fast Failure Context):**

```go
func TestDiscount(t *testing.T) {
    cases := []struct{ name string; in, want int }{
        {"none", 100, 100},
        {"vip",  100, 80},
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            got := Apply(tc.name, tc.in)
            if got != tc.want { t.Fatalf("got %d want %d", got, tc.want) }
        })
    }
}
```

### 2. Test Temp & Env

- `t.TempDir()` auto-cleans temp folders.
- `t.Setenv("K", "v")` restores env vars cleanly!

### 3. Testing HTTP Handlers With `net/http/httptest`

**Zero-Network Handler Testing in Milliseconds:**

```go
req := httptest.NewRequest("GET", "/orders/42", nil)
rec := httptest.NewRecorder()
mux.ServeHTTP(rec, req)

if rec.Code != http.StatusOK {
    t.Fatalf("status=%d body=%s", rec.Code, rec.Body.String())
}
```

### 4. Fast Mock Servers

- `srv := httptest.NewServer(h)`; `defer srv.Close()` tests outbound HTTP clients cleanly!

### 5. Running Selective & Parallel Tests

**Terminal — Everyday Go Test Flags:**

```bash
$ go test -v -run TestDiscount/vip ./...
$ go test -race -count=1 ./...  # bypass cache!
```

### 6. Key Points

- ✅ Mark custom assert funcs `t.Helper()`.
- ✅ Call `t.Parallel()` safely when stateless.
- ✅ Use `-count=1` to skip cached test results.

---

## Page 33 — Benchmarks, Fuzzing & Coverage

*Go 1.24 `b.Loop()`, `-benchmem` Alloc Tracking & Native `testing.F` Fuzz Testing*

> [!TIP]
> Go 1.24 introduces `for b.Loop()` — cleaner than `b.N`, automatically prevents dead-code elimination, and isolates setup timing automatically!

### 1. Microbenchmarking Allocations & Speed

**Go 1.24 `b.Loop()` Benchmark Idiom:**

```go
func BenchmarkParse(b *testing.B) {
    payload := []byte(`{"id":42}`)
    for b.Loop() { // Go 1.24+: runs N iterations cleanly!
        _ = fastParse(payload)
    }
}
// Run: go test -bench=BenchmarkParse -benchmem
```

### 2. Metrics To Watch

- `ns/op` -> CPU latency.
- `B/op` -> bytes heap-allocated.
- `allocs/op` -> GC pressure! Aim near `0` in hot loops.

### 3. Native Mutation Fuzz Testing (`testing.F`)

**Discover Crashes, Panics & Off-By-One Parsing Bugs:**

```go
func FuzzDecode(f *testing.F) {
    f.Add([]byte("valid input"))
    f.Fuzz(func(t *testing.T, data []byte) {
        _ = ParseUntrusted(data) // never panic!
    }
)}
// Run: go test -fuzz=FuzzDecode -fuzztime=30s
```

### 4. Coverage Reports

**Terminal — HTML Coverage Heatmap:**

```bash
$ go test -coverprofile=c.out ./...
$ go tool cover -html=c.out
```

### 5. Compare Optimization Before vs After (`benchstat`)

- Run benchmarks with `-count=10 > old.txt`, refactor, `> new.txt`, then `benchstat old.txt new.txt` for **statistically verified** deltas!

### 6. Key Points

- ✅ Watch `allocs/op` (`-benchmem`) closely.
- ✅ Fuzz every public parser & decoder.
- ✅ Keep regression fuzz seeds committed under `testdata/fuzz/`.

---

## Page 34 — Profiling (`pprof`) & Tracing

*Live CPU & Heap Flamegraphs, Goroutine Dumps & Execution Traces Without Guessing*

> [!TIP]
> Never attach `_ "net/http/pprof"` to a public internet port — serve `pprof` ONLY on a localhost or private admin port (`127.0.0.1:6060`)!

### 1. Exposing & Inspecting Live `pprof` Endpoints

**Register on Dedicated Internal Mux (Safe Isolation):**

```go
import _ "net/http/pprof"

// Run ONLY on private loopback in prod:
go http.ListenAndServe("127.0.0.1:6060", nil)
```

**Terminal — Capture 30s CPU Flamegraph or Live Heap:**

```bash
$ go tool pprof -http=:8081 http://127.0.0.1:6060/debug/pprof/profile?seconds=30
$ go tool pprof -http=:8082 http://127.0.0.1:6060/debug/pprof/heap
```

### 2. Built-In Profiles

| Endpoint | Finds |
|---|---|
| `profile` | Hot CPU functions |
| `heap` | Live RAM objects |
| `allocs` | Total GC churn rate |
| `goroutine` | Leaked/stuck stacks! |

### 3. Scheduler Execution Tracer & Delve (`dlv`)

**Terminal — Deep Scheduler / Lock Contention Analysis:**

```bash
$ curl -o trace.out http://127.0.0.1:6060/debug/pprof/trace?seconds=5
$ go tool trace trace.out
$ dlv debug ./cmd/api   # interactive breakpoint debugger
```

### 4. Goroutine Dump Trick

- `/debug/pprof/goroutine?debug=2` prints full stack traces of **every live goroutine** instantly when a service hangs!

### 5. PGO: Profile-Guided Optimization (Go 1.21+)

- ✅ Save a production CPU profile as `default.pgo` in your `main` package -> `go build` automatically boosts real-world speed **~2% to 14%**!

### 6. Key Points

- ✅ Bind `pprof` strictly to `127.0.0.1`.
- ✅ Check `allocs` & `goroutine` first.
- ✅ Feed prod profiles into `default.pgo`!

---

## Page 35 — Caching & Resilience Patterns

*`singleflight` Stampede Collapse, Token Bucket Rate Limiting & Jittered Retries*

> [!TIP]
> `golang.org/x/sync/singleflight` collapses 1,000 simultaneous cache-miss requests for the SAME key into a single backend DB call!

### 1. Stopping Cache Stampedes With `singleflight`

**Deduplicate Concurrent Identical Lookups Automatically:**

```go
var sf singleflight.Group

func GetProduct(ctx context.Context, id string) (Product, error) {
    v, err, _ := sf.Do(id, func() (any, error) {
        return db.LoadProduct(ctx, id) // runs ONCE for burst!
    })
    if err != nil { return Product{}, err }
    return v.(Product), nil
}
```

### 2. Watch Cancelled Callers!

- ❌ Beware if caller #1 cancels `ctx` — inside `sf.Do`, use a detached/bounded timeout so siblings don't fail unnecessarily!

### 3. Bounded Semaphore + Token Bucket Rate Limiter

**Buffered Channel Semaphore & `x/time/rate`:**

```go
sem := make(chan struct{}, 20) // max 20 in-flight!
sem <- struct{}{}
defer func() { <-sem }()

// Token bucket: 10 req/s steady, burst 30:
lim := rate.NewLimiter(rate.Limit(10), 30)
if !lim.Allow() { http.Error(w, "429", 429) }
```

### 4. Full-Jitter Backoff

- Always multiply retry delay by `rand.Float64()` jitter so recovering servers aren't DDoS'd in sync!

### 5. Resilience Checklist

- ✅ **Retry ONLY idempotent operations** (`GET`, idempotency-key `POST`), NEVER blind retries on timeouts!
- ✅ **Respect `ctx.Done()`** during retry sleep instead of plain `time.Sleep(delay)`.

### 6. Key Points

- ✅ `singleflight` protects hot DB keys.
- ✅ `buffered chan` bounds parallel outbound I/O.
- ✅ Honor `ctx.Done()` during backoff.

---

## Page 36 — gRPC & Protocol Buffers

*Typed `.proto` Contracts, Generated Go Stubs, Streaming RPCs & Interceptors*

> [!TIP]
> Always propagate `ctx` deadlines on gRPC calls (`context.WithTimeout`) — gRPC honors deadlines automatically across microservice hops!

### 1. Contract-First Schema & Code Generation

**orders.proto -> Strongly Typed Client & Server:**

```go
// syntax = "proto3"; option go_package = ".../ordersv1";
// service OrderSvc {
//   rpc GetOrder(GetReq) returns (Order);
//   rpc StreamEvents(SubReq) returns (stream Event);
// }
type server struct { ordersv1.UnimplementedOrderSvcServer }
func (s *server) GetOrder(ctx context.Context, r *ordersv1.GetReq) (*ordersv1.Order, error) {
    return &ordersv1.Order{Id: r.Id}, nil
}
```

### 2. 4 RPC Communication Modes

- **Unary:** 1 Req -> 1 Resp
- **Server Stream:** 1 Req -> N Items
- **Client Stream:** N Items -> 1 Resp
- **Bi-Di Stream:** Full Duplex

### 3. Interceptors & Typed Status Errors

**Return Semantic gRPC Codes + Clean Middleware:**

```go
import (
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)
return nil, status.Errorf(codes.NotFound, "order %s missing", id)

// Attach auth, logging & metrics cleanly via:
// grpc.ChainUnaryInterceptor(logInt, authInt)
```

### 4. Reuse Connections!

- One `grpc.NewClient(...)` multiplexes thousands of concurrent RPC streams over a single **HTTP/2** connection!

### 5. Modern Alternatives: Buf & ConnectRPC

- ✅ **Buf (`buf.build`):** Replaces brittle `protoc` flags with fast deterministic linting & breaking-change CI checks.
- ✅ **ConnectRPC:** Serves gRPC + gRPC-Web + standard JSON HTTP cleanly from one Go handler!

### 6. Key Points

- ✅ Embed `Unimplemented*Server` safely.
- ✅ Return `status.Errorf(codes.*, ...)`.
- ✅ Multiplex requests over one shared client.

---

## Page 37 — CLIs, `exec` & Cross-Compile

*Subprocess Safety With `exec.CommandContext`, `flag` / Cobra & Single-Command Cross Builds*

> [!TIP]
> Set `CGO_ENABLED=0 GOOS=linux GOARCH=amd64` to build a 100% static Linux binary right from macOS or Windows in 1 second!

### 1. Cross-Compiling & Trimming Binary Size

**Terminal — Build Any OS/Arch From Anywhere (No Docker Needed!):**

```bash
$ GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o app ./cmd/api
$ GOOS=darwin GOARCH=arm64 go build -o app-mac ./cmd/cli
# -s -w strips symbol/DWARF debug tables (~30% smaller!)
```

### 2. Embed Build Info

- `runtime/debug.ReadBuildInfo()` automatically reads VCS git commit & deps compiled into the binary!

### 3. Safe Subprocess Execution & CLI Args

**Pass Separate Args (Zero Shell Injection!) + Timeout:**

```go
cmd := exec.CommandContext(ctx, "ffmpeg", "-i", inFile, outFile)
out, err := cmd.CombinedOutput()
// NEVER pass user strings to `sh -c "..."`!

port := flag.Int("port", 8080, "HTTP port")
flag.Parse()
```

### 4. Popular CLI Stack

- Stdlib `flag` (simple tools) or `spf13/cobra` + `charmbracelet/lipgloss` (rich subcommands & TUI).

### 5. Exit Codes Cleanly (`os.Exit` Trap)

> [!WARNING]
> **TRAP:** `os.Exit(1)` skips all `defer` statements! Keep `main()` tiny: call `if err := run(); err != nil { log; os.Exit(1) }` so `run()` defers execute first.

### 6. Key Points

- ✅ `CGO_ENABLED=0` = zero glibc issues.
- ✅ Always use `exec.CommandContext`.
- ✅ Keep `defer` out of `main()` before `os.Exit`.

---

## Page 38 — Production Go Dockerfiles

*Multi-Stage Builds, Layer Caching, Non-Root `distroless`/`scratch` & ~12 MB Images*

> [!TIP]
> Go's killer container superpower: compile with `CGO_ENABLED=0` in stage 1, then copy ONE 12 MB binary into `distroless/static` with zero OS attack surface!

### 1. Tiny Multi-Stage Production Dockerfile

**Build Stage -> Zero-Shell Distroless Runtime:**

```dockerfile
FROM golang:1.24-alpine AS build
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /srv ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /srv /srv
USER nonroot:nonroot
ENTRYPOINT ["/srv"]
```

### 2. Size Comparison

```mermaid
flowchart TB
    L0["golang:1.24 (~850 MB)"]
    L0 --> L1["alpine+bin (~22 MB)"]
    L1 --> L2["distroless (~12 MB)!"]
    L2 --> L3["scratch (~10 MB)"]
```

### 3. Don't Forget CA Certs & Timezones!

- ✅ **Why `distroless/static` beats raw `scratch`:** Already ships **HTTPS CA certificates**, `/etc/passwd` (`nonroot`), and timezone data without manual copy steps!
- ✅ **If choosing `scratch`:** Copy `/etc/ssl/certs/ca-certificates.crt` or outbound HTTPS requests fail TLS verify!

### 4. Cache `go.mod` First

- `COPY go.mod go.sum` BEFORE `COPY . .` avoids re-downloading modules on code edits!

### 5. Container Runtime Best Practices

- Set **`GOMEMLIMIT`** (e.g. `400MiB` in 512Mi pod) + **`automaxprocs`** so Go stays fast & never OOMs under container CPU/RAM caps.

### 6. Key Points

- ✅ Always run `USER nonroot`.
- ✅ `distroless/static` includes CA certs.
- ✅ Two-stage cache `go.mod` + static build.

---

## Page 39 — Security & Static Analysis

*Call-Graph Vulnerability Scanning (`govulncheck`), `golangci-lint` & `go tool` (Go 1.24)*

> [!TIP]
> `govulncheck` uses static call-graph analysis — it ONLY alerts when your code actually calls a vulnerable function, eliminating noisy false positives!

### 1. Security & Linting CI Pipeline

**Terminal — Essential Automated Quality Gates:**

```bash
$ go vet ./...
$ go test -race -shuffle=on ./...
$ go run golang.org/x/vuln/cmd/govulncheck@latest ./...
$ golangci-lint run
```

### 2. Test Shuffling

- `-shuffle=on` randomizes test execution order to expose hidden shared-state bugs immediately!

### 3. Go 1.24 Native `tool` Directive in `go.mod`

**Track Codegen/Linter Tools Cleanly Without tools.go Hacks:**

```go
// Inside go.mod (new in Go 1.24!):
tool (
    golang.org/x/vuln/cmd/govulncheck
    github.com/sqlc-dev/sqlc/cmd/sqlc
)
// Execute pinned version cleanly:
// $ go tool govulncheck ./...
```

### 4. Vendoring Airgapped

- `go mod vendor` snapshots dependencies locally into `./vendor/` for restricted offline builds.

### 5. Crypto Best Practices in Stdlib

- ✅ **Use `crypto/rand` NEVER `math/rand/v2`** for tokens, nonces, salts or session IDs!
- ✅ **Password hashing:** `golang.org/x/crypto/argon2` or `bcrypt` — never bare SHA-256.
- ✅ **Timing attacks:** Compare MACs/tokens with `crypto/subtle.ConstantTimeCompare`.

### 6. Key Points

- ✅ Pin tools with Go 1.24 `tool` directive.
- ✅ Scan call graphs with `govulncheck`.
- ✅ Use `crypto/rand`, never `math/rand` for secrets.

---

## Page 40 — Go Idioms & Patterns Cheat Sheet

*Functional Options, Dependency Injection Without Containers & Clean Request Flow*

> [!TIP]
> You don't need a reflection DI framework in Go — compose structs cleanly with explicit constructors (`NewService(db, log)`) inside `main.go`!

### 1. Functional Options Pattern (Clean Extensible Config)

**Sensible Defaults + Backward-Compatible Optional Tuning:**

```go
type Option func(*Client)
func WithTimeout(d time.Duration) Option {
    return func(c *Client) { c.timeout = d }
}
func NewClient(url string, opts ...Option) *Client {
    c := &Client{url: url, timeout: 5 * time.Second}
    for _, fn := range opts { fn(c) }
    return c
}
```

### 2. Why Functional Options

- ✅ `NewClient(url)` works cleanly with zero options; adding options later NEVER breaks callers!

### 3. Explicit Constructor Wiring (`main.go`)

```mermaid
flowchart LR
    N0["Config + Pool — main()"] --> N1["Repository — NewRepo(db)"]
    N1 --> N2["Service — NewSvc(repo)"]
    N2 --> N3["HTTP Handler — NewAPI(svc)"]
```

- **Rule of Thumb:** Functions in handlers/services accept narrow interfaces (`OrderStore`) and `main()` passes the concrete `*pgRepo` struct!

### 4. Avoid Over-Nesting

- Prefer 2-3 cohesive packages over Clean Architecture's 10 layers of trivial pass-through interfaces!

### 5. Top 6 Idiomatic Go Habits

- **Zero Value Useful:** Ready Without Init
- **Early Return:** Left-Aligned Happy Path
- **Small Interfaces:** Defined At Consumer
- **Explicit DI:** Constructors in main
- **Errors Are Values:** Wrap Once With %w
- **Make Concurrency Bounded:** ctx + errgroup

---

## Page 41 — Top 10 Go Mistakes & Traps

*Subtle Language & Production Pitfalls That Catch Even Experienced Engineers*

> [!TIP]
> Bookmark this page for code reviews — recognizing these 10 traps instantly prevents production leaks, panics, and silent data corruption!

### 1. Mistakes #1 to #5 (Language & Stdlib Traps)

| # | Mistake | Why It Fails | Clean Fix |
|---|---|---|---|
| 1 | Typed `nil` pointer returned as `error` | `var p *Err = nil; return p` -> `err != nil` is TRUE! | Always `return nil` literally or type `var err error` |
| 2 | Writing to `nil` map | `var m map[K]V; m[k]=v` panics at runtime | Initialize with `make(map[K]V)` or literal `{}` |
| 3 | Sub-slice `append` mutating original | Shared capacity overwrites `base[k]` silently | Use 3-index slice `b[i:j:j]` or `slices.Clone` |
| 4 | Using `http.DefaultClient` / `http.Get` | Zero timeout hangs sockets forever under outage | Create `&http.Client{Timeout: 10*time.Second}` |
| 5 | Forgetting `defer resp.Body.Close()` | Leaks TCP connections & exhausts ephemeral ports | Check `err != nil`, then immediately `defer resp.Body.Close()` |

### 2. Mistakes #6 to #10 (Concurrency, Scope & Error Traps)

| # | Mistake | Why It Fails | Clean Fix |
|---|---|---|---|
| 6 | Launching goroutines ignoring `ctx.Done()` | Leaked workers pile up RAM & DB sockets forever | Wire `select { case <-ctx.Done(): }` cleanly |
| 7 | Comparing wrapped error via `==` | Fails once any caller wraps with `fmt.Errorf("%w")` | Always use `errors.Is(err, target)` & `errors.As` |
| 8 | Passing struct holding `sync.Mutex` by value | Copies lock state; breaks mutual exclusion silently! | Use pointer receiver `*Svc` & check with `go vet` |
| 9 | `defer f.Close()` inside a `for` loop | Defers pile until enclosing function exits -> FD exhaustion | Extract loop body into a helper function cleanly |
| 10 | Variable shadowing (`:=`) in inner blocks | `x, err := f()` creates new inner `err`, leaving outer untouched | Inspect with `go vet` & declare `err` cleanly |

---

## Page 42 — Go Production Mastery Checklist

*Everything Needed To Ship Fast, Safe, Maintainable Modern Go Services*

> [!TIP]
> Run `gofmt`, `go vet`, `go test -race`, and `govulncheck` cleanly on every PR — Go shines brightest when teams keep tooling disciplined and code simple!

### 1. Core Language & Design

- ✅ Make zero values useful cleanly.
- ✅ Keep receiver types consistent (`*T` vs `T`).
- ✅ Define tiny interfaces at the **consumer**, return concrete types.
- ✅ Wrap errors cleanly once with `fmt.Errorf("...: %w", err)`.
- ✅ Verify `err` strictly via `errors.Is` / `errors.As`.

### 2. Concurrency & Resiliency

- ✅ `ctx` always arg #1; always `defer cancel()`.
- ✅ Every spawned goroutine has a clear exit path.
- ✅ Prefer `errgroup` & bounded worker pools over fire-and-forget.
- ✅ Never copy structs embedding `Mutex` / `WaitGroup`.
- ✅ Wire `signal.NotifyContext` + `srv.Shutdown`.

### 3. Security, Perf & Shipping

- ✅ Set all 4 `http.Server` timeouts + `MaxBytesReader`.
- ✅ Never use `http.DefaultClient` (set explicit `Timeout`).
- ✅ Tune `*sql.DB` pool (`MaxOpenConns`, `ConnMaxLifetime`).
- ✅ Bind `/debug/pprof` to `127.0.0.1` only; log JSON via `slog`.
- ✅ Build `CGO_ENABLED=0` multi-stage `distroless` + `GOMEMLIMIT`.

### 4. Your Complete Go Journey At a Glance

```mermaid
flowchart LR
    N0["Types & Slices — Zero Values"] --> N1["Interfaces — Small & Implicit"]
    N1 --> N2["Goroutines & ctx — Race-Free Pools"]
    N2 --> N3["HTTP, SQL & Ship — 12 MB Static Binary!"]
```

### 5. Final Go Mindset

> [!NOTE]
> **Simplicity scales!** Write boring, obvious, race-free Go code that any teammate can read, profile, and deploy reliably in years to come.

---
