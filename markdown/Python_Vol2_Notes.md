# Python Notes Vol. 2 - Expanded Edition

> **Advanced & Production Python 3 Programming Reference**  
> Source PDF: [`Python_Notes_Vol2_Expanded.pdf`](../Python_Notes_Vol2_Expanded.pdf) · **Pages:** 44 · **Keywords:** Python, Python 3, Asyncio, OOP, Type Hints, Testing, FastAPI, Pandas

## Table of Contents

- [Page 1 — Python Vol. 2 — Advanced & Production](#page-1--python-vol-2--advanced--production)
- [Page 2 — Memory & GC](#page-2--memory--gc)
- [Page 3 — Shallow & Deep Copy](#page-3--shallow--deep-copy)
- [Page 4 — Scope (LEGB Rule)](#page-4--scope-legb-rule)
- [Page 5 — F-Strings Mastery](#page-5--f-strings-mastery)
- [Page 6 — Modern Features](#page-6--modern-features)
- [Page 7 — Type Hints & typing](#page-7--type-hints--typing)
- [Page 8 — PEP 8 & Pythonic Style](#page-8--pep-8--pythonic-style)
- [Page 9 — Closures & Functional](#page-9--closures--functional)
- [Page 10 — Decorators Deep Dive](#page-10--decorators-deep-dive)
- [Page 11 — functools Module](#page-11--functools-module)
- [Page 12 — itertools Module](#page-12--itertools-module)
- [Page 13 — Iterator Protocol](#page-13--iterator-protocol)
- [Page 14 — Generators & Pipelines](#page-14--generators--pipelines)
- [Page 15 — Context Managers](#page-15--context-managers)
- [Page 16 — collections Module](#page-16--collections-module)
- [Page 17 — Dataclasses](#page-17--dataclasses)
- [Page 18 — Enums (enum)](#page-18--enums-enum)
- [Page 19 — Bytes & Binary Struct](#page-19--bytes--binary-struct)
- [Page 20 — Dunder / Magic Methods](#page-20--dunder--magic-methods)
- [Page 21 — Methods & Slots](#page-21--methods--slots)
- [Page 22 — MRO & Mixins](#page-22--mro--mixins)
- [Page 23 — ABC & Protocols](#page-23--abc--protocols)
- [Page 24 — Descriptors & Meta](#page-24--descriptors--meta)
- [Page 25 — Design Patterns](#page-25--design-patterns)
- [Page 26 — GIL & Concurrency](#page-26--gil--concurrency)
- [Page 27 — Multithreading](#page-27--multithreading)
- [Page 28 — Multiprocessing](#page-28--multiprocessing)
- [Page 29 — concurrent.futures](#page-29--concurrentfutures)
- [Page 30 — asyncio Mastery](#page-30--asyncio-mastery)
- [Page 31 — pathlib & shutil](#page-31--pathlib--shutil)
- [Page 32 — subprocess & OS](#page-32--subprocess--os)
- [Page 33 — CLI Tools (argparse)](#page-33--cli-tools-argparse)
- [Page 34 — Logging Mastery](#page-34--logging-mastery)
- [Page 35 — SQLite (sqlite3)](#page-35--sqlite-sqlite3)
- [Page 36 — Security & Secrets](#page-36--security--secrets)
- [Page 37 — unittest & Mocking](#page-37--unittest--mocking)
- [Page 38 — pytest Mastery](#page-38--pytest-mastery)
- [Page 39 — Debug, Profile & Pack](#page-39--debug-profile--pack)
- [Page 40 — HTTP & REST APIs](#page-40--http--rest-apis)
- [Page 41 — FastAPI & Pydantic](#page-41--fastapi--pydantic)
- [Page 42 — Flask & Django](#page-42--flask--django)
- [Page 43 — NumPy & Pandas](#page-43--numpy--pandas)
- [Page 44 — Charts & Scraping](#page-44--charts--scraping)

---

## Page 1 — Python Vol. 2 — Advanced & Production

*All Topics Excluded From Vol. 1: Internals, Async, OOP Patterns, Testing & Real-World Stacks*

### 1. What Vol. 2 Covers (Zero Overlap)

- ✅ **Internals & Modern Python:** Memory model, Shallow/Deep copy, LEGB, F-strings, `match/case`, Type Hints.
- ✅ **Functional & Data Tools:** Closures, `@wraps`, `functools`, `itertools`, `collections`, `dataclasses`, `enum`, `contextlib`.
- ✅ **Deep OOP & Concurrency:** Magic methods, `@property`, MRO, `abc`/`Protocol`, GIL, `threading`, `multiprocessing`, `asyncio`.
- ✅ **Production Stack:** `pathlib`, `logging`, `sqlite3`, `pytest`, `pyproject.toml`, FastAPI, NumPy/Pandas & Scraping.

### 2. Modern Python 3.8 – 3.13+ Milestones

| Version | Key Language Upgrades |
|---|---|
| 3.8 – 3.9 | Walrus :=, f"{x=}", dict merge a \| b, zoneinfo |
| 3.10 | Structural match/case, int \| str union types |
| 3.11 | Faster CPython (~25%), tomllib, ExceptionGroup, StrEnum |
| 3.12 | Generic syntax def f[T], flexible f-strings, @override |
| 3.13+ | Interactive color REPL, Free-threaded (no-GIL) build |

### 3. CPython Execution & Bytecode Pipeline

```mermaid
flowchart LR
    N0[".py Source — UTF-8 Text"] --> N1["Tokenizer & PEG Parser"]
    N1 --> N2["AST Tree — Syntax Nodes"]
    N2 --> N3["Bytecode — __pycache__/*.pyc"]
    N3 --> N4["PVM Stack — Frame Eval"]
```

- Python compiles code to **Bytecode** (`dis` module inspects instructions) before executing on the **PVM**.

### 4. Production Ecosystem Domains

- **FastAPI:** REST APIs
- **Asyncio Concurrency**
- **Pytest:** QA Suites
- **SQLite & ORMs**
- **NumPy & Pandas**
- **Typer:** CLI Tools
- **Poetry / uv Deps**
- **Web Scraping**

### 5. Inspecting Bytecode with dis

```python
import dis
def add(a, b): return a + b
print([op.opname for op in dis.get_instructions(add)][:4])
```

**Output:**

```text
['RESUME', 'LOAD_FAST_BORROW_LOAD_FAST_BORROW', 'BINARY_OP', 'RETURN_VALUE']
```

### 6. Built-in Help & Introspection

| Built-in | Purpose |
|---|---|
| dir(obj) | List all attributes and dunder methods |
| help(obj) | Interactive docstring manual viewer |
| vars(obj) | Returns obj.__dict__ attribute dictionary |
| callable(x) | True if x can be called like x() |

### 7. Key Vol. 2 Mindset

- ✅ Write **explicit type hints** + **dataclasses** for bug-free models.
- ✅ Know whether a workload is **I/O-bound** (`asyncio`/threads) or **CPU-bound** (multiprocessing).
- ✅ Prefer **standard library** gems (`pathlib`, `collections`, `itertools`, `logging`) before adding heavy deps.

---

## Page 2 — Memory & GC

*Object References, id(), is vs ==, Mutability & Garbage Collection*

> [!TIP]
> Variables in Python are labels attached to objects — assignment binds a name, it does NOT copy memory!

### 1. Variables Are Object Labels

- Every Python value is an object on the heap holding: **type**, **value**, and **refcount**.
- Assignment `b = a` points BOTH labels to the same object!

```python
a = [1, 2]
b = a
b.append(3)
print(a, a is b)
```

**Output:**

```text
[1, 2, 3] True
```

### 2. Object Identity: id() and is

- `id(obj)` returns memory address; `is` checks identity (`id(a) == id(b)`).
- `==` checks value equality (`__eq__`).

```python
x = [1, 2]; y = [1, 2]
print(x == y, x is y)
```

**Output:**

```text
True False
```

> [!NOTE]
> Rule: Use `is` ONLY for `None`, `True`, `False`, or sentinels — use `==` for values!

### 3. Mutable vs Immutable Objects

| Immutable (New ID) | Mutable (Same ID) |
|---|---|
| int, float, bool | list |
| str, bytes | dict |
| tuple, frozenset | set, bytearray |
| None | custom class instances |

```python
s = 'hi'; i1 = id(s); s += '!'
print(i1 == id(s)) # str makes new obj
```

**Output:**

```text
False
```

### 4. Small Int & String Interning

- CPython pre-caches ints `-5..256` and identifier-like strings for speed.
- Never rely on `is` for numbers or strings — it breaks outside cache ranges!

```python
a = 256; b = 256
c = int('1000'); d = int('1000')
print(a is b, c is d)
```

**Output:**

```text
True False
```

### 5. Mutable Default Arg Trap

- Default values are created ONCE at function definition, NOT per call!

```python
def bad(x, lst=[]):
  lst.append(x); return lst
print(bad(1), bad(2)) # Shared list!
```

**Output:**

```text
[1, 2] [1, 2]
```

**Fix Always:**

```python
def good(x, lst=None):
  lst = [] if lst is None else lst
```

### 6. Reference Counting (Primary GC)

- Python tracks how many references point to each object; freed immediately at `0`.

```python
import sys
x = object()
print(sys.getrefcount(x) > 1)
```

**Output:**

```text
True
```

### 7. Reference Cycles & gc Module

- Self-referencing containers (`a.append(a)`) keep refcount >= 1 — **Cyclic GC** cleans these periodically.

```python
import gc
a = []; a.append(a)
del a
print(gc.collect() >= 1)
```

**Output:**

```text
True
```

### 8. Weak References (weakref)

- References that do NOT keep objects alive (useful for caches without memory leaks!).

```python
import weakref
class Node: pass
n = Node()
w = weakref.ref(n)
del n
print(w())
```

**Output:**

```text
None
```

### 9. Dynamic Typing vs Strong Typing

- Python is **Dynamic** (variable labels can rebind to new types) AND **Strongly Typed** (`"5" + 2` raises `TypeError` — no silent coercion!).

```python
print(type(42).__name__, isinstance(True, int))
```

**Output:**

```text
int True
```

### 10. Checking Object Memory Size

```python
import sys
print(sys.getsizeof([]) < sys.getsizeof([1,2,3]))
```

**Output:**

```text
True
```

### 11. Memory Pitfalls

- ❌ `if x == None:` instead of `if x is None:`.
- ❌ Using `def f(cache={}):` mutable default dict/list.
- ❌ Holding strong refs in global caches causing RAM bloat.

### 12. Key Points

- ✅ Names hold references; assignment never duplicates objects.
- ✅ `is` tests memory identity; `==` tests value equality.
- ✅ CPython frees objects via **Reference Counting** + **Cyclic GC**.
- ✅ Always initialize mutable defaults inside body using `None`.

---

## Page 3 — Shallow & Deep Copy

*Reference Aliasing, copy.copy(), copy.deepcopy() & Nested Traps*

> [!TIP]
> Shallow copy only clones the outer container — use copy.deepcopy() for nested lists or dicts!

### 1. 1. Aliasing (= Assignment)

- `b = a` copies ONLY the pointer — mutating `b` mutates `a` too!

```python
a = [1, 2, 3]
b = a
b[0] = 99
print(a)
```

**Output:**

```text
[99, 2, 3]
```

### 2. 2. Shallow Copy (.copy() / copy.copy)

- Creates a NEW outer container, keeping references to the same inner items.

```python
a = [1, 2]; b = a.copy()
b[0] = 99
print(a, b) # Safe for flat lists!
```

**Output:**

```text
[1, 2] [99, 2]
```

### 3. Shallow Copy Ways (Flat Data)

| Method | Works On |
|---|---|
| lst.copy() / lst[:] | Lists |
| list(seq) / dict(d) | Lists / Dicts |
| {**d1} / d1 \| d2 | Dicts (shallow) |
| copy.copy(obj) | Lists, dicts, custom classes |

### 4. The Nested Shallow Copy Trap

- Mutating a nested inner list inside a shallow copy corrupts the original!

```python
import copy
a = [[1, 2], [3, 4]]
b = copy.copy(a)
b[0][0] = 999
print(a)
```

**Output:**

```text
[[999, 2], [3, 4]]
```

### 5. 3. Deep Copy (copy.deepcopy)

- Recursively copies the outer container AND every nested object inside it!

```python
import copy
a = [[1, 2], [3, 4]]
b = copy.deepcopy(a)
b[0][0] = 999
print(a[0], b[0])
```

**Output:**

```text
[1, 2] [999, 2]
```

### 6. Visualizing Shallow vs Deep

```mermaid
flowchart TD
    P["Outer Copy"] --> C0["Shallow: shares inner []"]
    P --> C1["Deep: clones inner []"]
```

> [!NOTE]
> `deepcopy()` handles circular self-references automatically via a `memo` dict!

### 7. Classic [[]] * 3 Matrix Bug

- Multiplying a list of mutables repeats the exact same inner list reference 3 times!

```python
bad = [[]] * 3
bad[0].append(5)
print(bad) # All 3 change!
```

**Output:**

```text
[[5], [5], [5]]
```

```python
good = [[] for _ in range(3)]
good[0].append(5); print(good)
```

**Output:**

```text
[[5], [], []]
```

### 8. Copying Custom Objects

- `copy.copy(obj)` & `copy.deepcopy(obj)` work on user classes too — or define `__copy__` / `__deepcopy__`!

```python
import copy
class Box:
  def __init__(self, items): self.items = items
b1 = Box([1, 2]); b2 = copy.deepcopy(b1)
b2.items.append(3); print(b1.items, b2.items)
```

**Output:**

```text
[1, 2] [1, 2, 3]
```

### 9. Performance & Comparison

| Aspect | copy.copy | copy.deepcopy |
|---|---|---|
| Speed | Fast O(N) | Slower (recursive) |
| Nested Objects | Shared refs | Fully independent |
| Flat List/Dict | Sufficient | Overkill |
| Tuples of Ints | Returns self | Returns self (immutable) |

### 10. JSON Round-Trip Caveat

- Some devs deep-copy dicts via `json.loads(json.dumps(d))` — warning: turns int keys to strings & fails on sets/tuples/objects! Use `copy.deepcopy()`.

### 11. Common Copy Mistakes

- ❌ Using `grid = [[0]*3]*3` for 2D grids (all rows point to row 0!).
- ❌ Assuming `dict.copy()` isolates nested lists/dicts inside values.
- ❌ Trying to deep-copy open file handles or locks (not copyable!).

### 12. Key Points

- ✅ `b = a` creates an alias, not a copy.
- ✅ Use `.copy()` / `[:]` for 1-level shallow copies.
- ✅ Use `copy.deepcopy()` whenever structures contain nested mutables.
- ✅ Create 2D matrices via `[[] for _ in range(n)]`.

---

## Page 4 — Scope (LEGB Rule)

*Local, Enclosing, Global, Built-in Lookup, global vs nonlocal & Closures*

> [!TIP]
> Python resolves names in strict L -> E -> G -> B order at runtime; avoid shadowing built-ins!

### 1. The LEGB Lookup Hierarchy

```mermaid
flowchart TB
    L0["1. Local (L) — inside current def"]
    L0 --> L1["2. Enclosing (E) — outer def (closures)"]
    L1 --> L2["3. Global (G) — top-level module"]
    L2 --> L3["4. Built-in (B) — len, print, int, Exception"]
```

- If missing across all 4 levels, Python raises `NameError`.

### 2. Reading vs Rebinding in Python

- Assigning `x = ...` anywhere inside a `def` makes `x` **Local** across the ENTIRE function!

```python
x = 10
def show():
  x = 99 # local shadow
  return x
print(show(), x)
```

**Output:**

```text
99 10
```

### 3. UnboundLocalError Gotcha

- `x += 1` inside a function tries to read local `x` before assigning → crashes!

```python
x = 5
def oops():
  try:
    x += 1
  except UnboundLocalError as e:
    return type(e).__name__
print(oops())
```

**Output:**

```text
UnboundLocalError
```

### 4. The global Keyword

- Allows rebinding a module-level global variable inside a function.

```python
count = 0
def inc():
  global count
  count += 1
inc(); inc()
print(count)
```

**Output:**

```text
2
```

### 5. The nonlocal Keyword

- Rebinds a variable in the nearest enclosing (non-global) function scope.

```python
def make_counter():
  n = 0
  def step():
    nonlocal n
    n += 1; return n
  return step
c = make_counter()
print(c(), c(), c())
```

**Output:**

```text
1 2 3
```

### 6. For Loops & Comprehensions Scope

- `for i in ...:` **leaks `i`** into enclosing function/module scope!
- List comprehensions `[i for i in ...]` have their **own isolated scope** (no leak!).

```python
_ = [k for k in range(3)]
print('k' in locals())
```

**Output:**

```text
False
```

### 7. Late Binding Closure Loop Bug

- Lambdas in loops capture variable by name (evaluated when called), not loop iteration value!

```python
fns = [lambda: i for i in range(3)]
print([f() for f in fns]) # All 2!
```

**Output:**

```text
[2, 2, 2]
```

```python
# Fix with default arg binding:
fns = [lambda i=i: i for i in range(3)]
print([f() for f in fns])
```

**Output:**

```text
[0, 1, 2]
```

### 8. Inspecting Namespace Dicts

- Namespaces are literally Python dictionaries (`globals()`, `locals()`, `builtins`).

```python
def f(a=10):
  b = 20
  return locals()
print(f())
```

**Output:**

```text
{'a': 10, 'b': 20}
```

### 9. Shadowing Built-ins Trap

- ❌ Naming variables `list = [1, 2]`, `id = 5`, `str = 'x'`, `sum = 0` breaks built-ins later in that scope!
- ❌ Use `list_`, `user_id`, `total`, or `text` instead.

### 10. global vs nonlocal Table

| Keyword | Targets | Creates New? |
|---|---|---|
| global x | Module top-level | Yes if missing |
| nonlocal x | Outer def function | No (must exist!) |

### 11. Common Scope Mistakes

- ❌ Expecting `if True:` blocks to create a new scope (only `def`, `class`, module & comprehensions create scopes!).
- ❌ Modifying outer variables with `global` instead of returning values cleanly.

### 12. Key Points

- ✅ Follows strict **L → E → G → B** resolution order.
- ✅ `if`/`for`/`while`/`with` blocks share the surrounding function/module scope.
- ✅ Use `nonlocal` for stateful nested closures.
- ✅ Bind loop vars with `i=i` inside loop lambdas.

---

## Page 5 — F-Strings Mastery

*Format Mini-Language, Alignment, Debugging =, Conversions & Clean Output*

> [!TIP]
> Use f"{var=}" (Python 3.8+) to instantly print variable names + values while debugging!

### 1. Modern F-Strings Basics

- Fastest, cleanest formatting (`f"...{expr}..."`, evaluated at runtime).
- Supports any valid Python expression inside `{...}`!

```python
name, qty = 'Pen', 4
print(f"{qty}x {name.upper()} = {qty * 1.5:.2f}")
```

**Output:**

```text
4x PEN = 6.00
```

### 2. Self-Documenting Debug f"{x=}"

- Trailing `=` prints BOTH the expression text AND its repr/value!

```python
x, y = 10, 3
print(f"{x=}, {x+y=}")
```

**Output:**

```text
x=10, x+y=13
```

### 3. Escaping Braces & Quotes

- Double braces `{{` / `}}` print literal `{` / `}`.
- **Python 3.12+:** Nested same quotes inside f-strings are now completely valid!

```python
user = {'n': 'Ali'}
print(f"{{id: {user['n']}}}")
```

**Output:**

```text
{id: Ali}
```

### 4. Number Precision & Separators

| Spec | Meaning | Output |
|---|---|---|
| :.2f | 2 decimal float | 3.14 |
| :, | Thousand comma sep | 1,000,000 |
| :_ | Underscore sep | 1_000_000 |
| :05d | Zero-padded int (w=5) | 00042 |
| :.1% | Percent (* 100) | 87.5% |

```python
print(f"{42:05d} | {1250000:,} | {0.875:.1%}")
```

**Output:**

```text
00042 | 1,250,000 | 87.5%
```

### 5. Bases (Binary, Hex, Octal) & Sign

```python
n = 255
print(f"bin={n:08b} hex={n:#x} HEX={n:X} sign={5:+d}")
```

**Output:**

```text
bin=11111111 hex=0xff HEX=FF sign=+5
```

### 6. Text Alignment & Fill Tables

**Syntax:**

```python
f"{val:[fill][< | > | ^][width]}"
```

```python
print(f"{'L':<4}|{'C':^5}|{'R':.>4}")
```

**Output:**

```text
L   |  C  |...R
```

### 7. Conversion Flags (!r, !s, !a)

- `!r` calls `repr()` (quotes visible!), `!s` calls `str()`, `!a` ASCII-escapes.

```python
s = "hi\n"
print(f"str={s.strip()} repr={s!r}")
```

**Output:**

```text
str=hi repr='hi\n'
```

### 8. Date & Time Inline Formatting

- `datetime` objects understand `%Y-%m-%d` format specs right inside f-strings!

```python
from datetime import date
d = date(2026, 12, 12)
print(f"Date: {d:%d %b %Y}")
```

**Output:**

```text
Date: 12 Dec 2026
```

### 9. Raw F-Strings (rf"") & Multi-line

```python
col = 'age'
print(rf"\b{col}\d+")
```

**Output:**

```text
\bage\d+
```

### 10. F-String Alternatives When Needed

| Tool | When to Use Instead |
|---|---|
| str.format() | Stored template strings loaded from config/DB |
| string.Template | Untrusted user templates (prevents code injection!) |
| logging %s args | Lazy formatting (skipped if log level disabled) |

### 11. Common Formatting Mistakes

- ❌ Passing user input into `eval`/`.format()` → attribute injection leak (`{obj.__init__.__globals__}`)!
- ❌ Using `f"..."` inside `logger.info(f"...")` wastes formatting time even when DEBUG is off!

### 12. Key Points

- ✅ F-strings are faster & cleaner than `%` or `.format()`.
- ✅ Master `:.2f`, `:,`, `:04d`, `< ^ >` alignment & `{x=}`.
- ✅ Use `string.Template` for user-supplied template strings.
- ✅ In Python 3.12+, reuse quotes freely inside f-string expressions.

---

## Page 6 — Modern Features

*Walrus :=, Pattern Matching (match/case), Positional-Only / & Exception Groups*

> [!TIP]
> match/case performs structural unpacking on shape, keys, types & attributes — far beyond C switch!

### 1. Walrus Operator (:=) [3.8+]

- Assignment expression: assigns AND returns value in one step!
- Clean for `while` loops & filtering expensive calls in comprehensions.

```python
data = ['a', 'hello', 'python']
lens = [n for s in data if (n := len(s)) > 4]
print(lens)
```

**Output:**

```text
[5, 6]
```

### 2. Positional-Only (/) & Keyword-Only (*)

- Params before `/` MUST be positional; params after `*` MUST be keyword!

```python
def api(uid, /, *, role='user'):
  return f"{uid}:{role}"
print(api(7, role='admin'))
```

**Output:**

```text
7:admin
```

### 3. Dict Merge Operators (| and |=) [3.9+]

- Clean replacement for `{**d1, **d2}` — right dict wins on conflicts.

```python
a = {'x': 1, 'y': 2}; b = {'y': 9, 'z': 3}
print(a | b)
```

**Output:**

```text
{'x': 1, 'y': 9, 'z': 3}
```

### 4. match / case — Structural Patterns [3.10+]

- Matches literals, OR `|`, wildcard `_`, sequence length `*rest`, dict sub-keys & optional `if` guards!

```python
def handle(cmd):
  match cmd.split():
    case ['quit' | 'exit']: return 'Bye'
    case ['go', dir_name] if dir_name in ('N','S'): return f'Move {dir_name}'
    case ['sum', *nums]: return sum(map(int, nums))
    case _: return 'Unknown'
print(handle('go N'), handle('sum 2 5 3'))
```

**Output:**

```text
Move N 10
```

### 5. Matching Mappings & Classes

```python
evt = {'type': 'pay', 'amt': 50, 'ts': 9}
match evt:
  case {'type': 'pay', 'amt': int(a)}:
    print(f'Paid ${a}')
```

**Output:**

```text
Paid $50
```

> [!NOTE]
> Dict patterns match **subsets** (extra `'ts'` key is allowed cleanly)!

### 6. removeprefix() / removesuffix() [3.9+]

- Fix the classic `.rstrip()` bug (`'test.py'.rstrip('.py')` eats `'t'`!).

```python
f = 'report_final.csv'
clean = f.removesuffix('.csv')
print(clean.removeprefix('report_'))
```

**Output:**

```text
final
```

### 7. Exception Groups & except* [3.11+]

- Handle multiple concurrent errors cleanly (used by `asyncio.TaskGroup`).

```python
try:
  raise ExceptionGroup('e', [ValueError('bad'), TypeError('t')])
except* ValueError as eg:
  print('Caught ValueErrors:', len(eg.exceptions))
except* TypeError:
  pass
```

**Output:**

```text
Caught ValueErrors: 1
```

### 8. New Python 3.12+ Generics & Batched

- `itertools.batched` splits chunks; concise `[T]` type params (`def first[T](xs: list[T]) -> T:`).

```python
from itertools import batched
print(list(batched([1,2,3,4,5], 2)))
```

**Output:**

```text
[(1, 2), (3, 4), (5,)]
```

### 9. Standard zoneinfo Timezones [3.9+]

- Built-in IANA timezones (`ZoneInfo`) without third-party `pytz`!

**Modern TZ:**

```python
from datetime import datetime
from zoneinfo import ZoneInfo
dt = datetime.now(ZoneInfo('Asia/Kolkata'))
```

### 10. Pattern Matching Caveats

- ❌ `case Status.OK:` works (dotted constant), whereas `case OK:` **binds variable** `OK` matching ANYTHING!
- ❌ `match` evaluates cases top-to-bottom — put `_` wildcard LAST.

### 11. Key Points

- ✅ Use `:=` inside `while`/`if` to avoid calling helper functions twice.
- ✅ `match/case` unpacks lists, dicts & dataclasses elegantly.
- ✅ Replace `.strip('.ext')` with `.removesuffix('.ext')`!
- ✅ Use `a | b` for clean non-mutating dict merges.

---

## Page 7 — Type Hints & typing

*Function Annotations, Unions, TypedDict, Protocol, Generics & mypy*

> [!TIP]
> Type hints are NOT enforced by Python at runtime — run mypy or pyright in CI to catch bugs early!

### 1. Basic Variable & Function Types

- Annotate params & return types using PEP 484 syntax.

```python
def greet(name: str, times: int = 1) -> str:
  return (name + '! ') * times
print(greet('Ada', 2).strip())
```

**Output:**

```text
Ada! Ada!
```

### 2. Union (|), Optional & Collections

- Since Python 3.9/3.10+, use lowercase `list[int]`, `dict[str, float]` & `int | None` directly!

**Modern Built-in Generic Hints:**

```python
def find_user(uid: int) -> dict[str, str] | None:
  scores: list[int] = [95, 88]
  return {'id': str(uid)} if uid > 0 else None
```

### 3. Callable, Any, Literal & Final

| Type Hint | Meaning |
|---|---|
| Callable[[int,int], str] | Fn taking (int,int) -> str |
| Literal['GET','POST'] | Restricted exact values only |
| Final[int] = 100 | Constant (reassignment flagged) |
| Any | Opts out of static checking |
| NoReturn / Never | Always raises or exits |

### 4. TypedDict — Typed Dictionary Schemas

- Gives autocomplete & key validation on JSON-like dicts.

```python
from typing import TypedDict
class UserDict(TypedDict):
  id: int
  name: str
u: UserDict = {'id': 1, 'name': 'Sam'}
print(u['name'])
```

**Output:**

```text
Sam
```

### 5. Protocol — Structural Duck Typing

- Define interfaces by what methods exist, NO inheritance needed!

```python
from typing import Protocol
class Drawable(Protocol):
  def draw(self) -> str: ...
class Circle:
  def draw(self) -> str: return 'O'
def render(item: Drawable): print(item.draw())
render(Circle())
```

**Output:**

```text
O
```

### 6. Generics & TypeVar [3.12+ Syntax]

- Write reusable functions preserving input element type cleanly!

```python
def first[T](items: list[T]) -> T:
  return items[0]
print(first([10, 20]), first(['a', 'b']))
```

**Output:**

```text
10 a
```

### 7. Runtime Inspection & Static Tools

- Static checkers catch type mismatches before code ever runs:

**Terminal — Type Checking CLI:**

```bash
$ pip install mypy pyright
$ mypy src/
Success: no issues found in 14 source files
```

```python
def f(x: int) -> str: return str(x)
print(f.__annotations__)
```

**Output:**

```text
{'x': <class 'int'>, 'return': <class 'str'>}
```

### 8. TypeAlias & type Statement [3.12+]

**Readable Complex Types:**

```python
type UserId = int
type Matrix = list[list[float]]
from typing import Annotated
Age = Annotated[int, '0..120']
```

### 9. @override Decorator [Python 3.12+]

- Flags typos if a subclass overrides a renamed/missing parent method.

**Safe Subclassing:**

```python
from typing import override
class Base:
  def save(self) -> None: pass
class UserRepo(Base):
  @override
  def save(self) -> None: ...
```

### 10. Static vs Runtime Truth Table

| Question | Answer |
|---|---|
| Does Python block f('hi') for x: int? | No! Runtime ignores hints |
| Runtime validation needed (APIs)? | Use **Pydantic** or isinstance() |
| Old List[int] vs new list[int]? | Use built-in list[int] (3.9+) |

### 11. Common Typing Mistakes

- ❌ Assuming annotations enforce runtime conversion (`int` does NOT auto-cast strings!).
- ❌ Overusing `Any` everywhere defeats type checking completely.
- ❌ Forgetting `from __future__ import annotations` for forward refs in <3.14.

### 12. Key Points

- ✅ Use `int | str` & `list[T]` modern Python syntax.
- ✅ `TypedDict` & `Protocol` type unstructured JSON/duck-typed code cleanly.
- ✅ Combine **type hints** + `mypy` + `ruff` in every serious repo.
- ✅ Use **Pydantic** when you need runtime validation from hints.

---

## Page 8 — PEP 8 & Pythonic Style

*Formatting Conventions, EAFP vs LBYL, Docstrings & Linters (Ruff)*

> [!TIP]
> "Readability counts." Follow PEP 8 & EAFP idioms so every Python developer reads your code effortlessly!

### 1. PEP 8 Naming & Layout Cheat Sheet

| Element | Convention | Example |
|---|---|---|
| Variables / Functions / Modules | snake_case | calc_total(), user_repo.py |
| Classes / Exceptions / Protocols | PascalCase (CapWords) | OrderService, AuthError |
| Constants | UPPER_SNAKE_CASE | MAX_RETRIES = 5 |
| Internal / Non-public | _leading_underscore | _parse_header() |
| Indentation & Line Width | 4 spaces (never tabs), <= 79–88 chars | ruff / black standard |

### 2. Import Ordering (PEP 8 / isort)

1. **Standard library** (`import os, sys`)
2. **Third-party packages** (`import requests`)
3. **Local app imports** (`from app import db`)

> [!NOTE]
> Separate the 3 groups with a blank line; avoid `from mod import *`!

### 3. EAFP vs LBYL Idioms

| Style | Approach | Example |
|---|---|---|
| LBYL (Look Before You Leap) | Check every precondition with if | if k in d: v = d[k] |
| EAFP (Ask Forgiveness) | Try directly, handle exception cleanly | try: v = d[k] except KeyError: ... |

- **EAFP** avoids race conditions (e.g., file deleted between `os.path.exists()` and `open()`!) and is cleaner.

### 4. Pythonic Truthiness Checks

- ✅ `if items:` (Good — empty list/dict/str is falsy!)
- ✅ `if x is None:` (Explicit identity check)

- ❌ `if len(items) > 0:` / `if flag == True:`
- ❌ `if not items:` when `0` is a valid number!

### 5. Docstrings (__doc__) & Styles

- Triple-quoted `"""..."""` as first statement of module, class, or `def`.

```python
def square(n: int) -> int:
  """Return n squared."""
  return n * n
print(square.__doc__)
```

**Output:**

```text
Return n squared.
```

### 6. Google-Style Docstring Format

**Readable IDE Documentation:**

```python
def fetch(url: str, timeout: int = 5) -> dict:
  """Fetch JSON payload from API.

  Args:
    url: Target HTTPS endpoint.
    timeout: Seconds before aborting.
  Returns:
    Parsed JSON dictionary.
  """
```

### 7. Modern Tooling: Ruff & Black

- **Ruff** (written in Rust) replaces `flake8` + `isort` + `black` at 100x speed!

**Terminal — Format & Lint:**

```bash
$ ruff check . --fix
$ ruff format .
```

### 8. Clean Idioms: enumerate & zip

```python
names = ['Ann', 'Bob']
print([f'{i}:{n}' for i, n in enumerate(names, 1)])
print(dict(zip(names, [90, 85])))
```

**Output:**

```text
['1:Ann', '2:Bob']
{'Ann': 90, 'Bob': 85}
```

### 9. Zen of Python Highlights

- Run `import this` in Python to read Tim Peters' 19 aphorisms:
- *Flat is better than nested.* · *Explicit is better than implicit.* · *Errors should never pass silently.*

### 10. Key Points

- ✅ Use `snake_case` functions, `PascalCase` classes, `UPPER_CASE` constants.
- ✅ Prefer `enumerate()` & `zip()` instead of `range(len(...))`.
- ✅ Check `is None` explicitly and sequence emptiness via `if seq:`.
- ✅ Automate PEP 8 checks with **Ruff** in editor & CI.

---

## Page 9 — Closures & Functional

*First-Class Functions, Closure Cells, Factories & Dispatch Maps*

> [!TIP]
> Functions in Python are full objects — store them in dicts, pass them as args, and build closures!

### 1. First-Class Functions

- Functions can be assigned to variables, stored in lists/dicts, passed & returned.

```python
def shout(s): return s.upper() + '!'
fn = shout
print(fn('python'), fn.__name__)
```

**Output:**

```text
PYTHON! shout
```

### 2. What is a Closure?

- An inner function that remembers variables from its enclosing scope even after the outer function finishes!

```python
def power(exp):
  def calc(base):
    return base ** exp
  return calc
square = power(2); cube = power(3)
print(square(5), cube(3))
```

**Output:**

```text
25 27
```

### 3. Inspecting __closure__ Cells

- Captured variables live inside cell objects in `fn.__closure__`.

```python
def outer(val):
  def inner(): return val
  return inner
f = outer('secret')
print([c.cell_contents for c in f.__closure__])
```

**Output:**

```text
['secret']
```

### 4. Closure Lifecycle Visual

```mermaid
flowchart LR
    N0["outer(exp=2) — Called"] --> N1["Cell(2) — Created"]
    N1 --> N2["outer() — Exits"]
    N2 --> N3["square() — Reads Cell(2)"]
```

> [!NOTE]
> Requires 3 things: nested `def`, inner uses outer var, outer returns inner function!

### 5. Stateful Closure (No Class Needed)

- Keep private encapsulated state with `nonlocal` cleanly.

```python
def running_avg():
  tot = cnt = 0
  def add(v):
    nonlocal tot, cnt
    tot += v; cnt += 1
    return round(tot / cnt, 1)
  return add
avg = running_avg()
print(avg(10), avg(20), avg(30))
```

**Output:**

```text
10.0 15.0 20.0
```

### 6. Dictionary Dispatch Pattern

- Replace long `if/elif` chains with a function lookup dictionary!

```python
ops = {'+': lambda a,b: a+b, '*': lambda a,b: a*b}
print(ops['+'](4, 5), ops['*'](4, 5))
```

**Output:**

```text
9 20
```

### 7. Function Caching Closure

```python
def memoize(fn):
  cache = {}
  def wrap(x):
    if x not in cache: cache[x] = fn(x)
    return cache[x]
  return wrap
fast = memoize(lambda n: n * n)
print(fast(9))
```

**Output:**

```text
81
```

### 8. operator Module (Clean Callbacks)

- Built-in C-fast equivalents of `+`, `*`, indexing & attribute getters instead of `lambda`!

```python
from operator import itemgetter, mul
rows = [{'n':'B','p':20}, {'n':'A','p':10}]
print(sorted(rows, key=itemgetter('p'))[0]['n'], mul(3, 4))
```

**Output:**

```text
A 12
```

### 9. Closure vs Small Class

| Aspect | Closure | Class |
|---|---|---|
| Simplicity | Short (1–2 methods) | Better for 3+ methods |
| Serialization | Cannot pickle easily | Pickles cleanly |
| Inspection | Via __closure__ | Attributes via self |

### 10. Custom Key Sorting with Callbacks

```python
words = ['pear', 'apple', 'fig']
print(sorted(words, key=len))
```

**Output:**

```text
['fig', 'pear', 'apple']
```

### 11. Common Mistakes

- ❌ Writing `return inner()` (calling it!) instead of `return inner` (returning function object!).
- ❌ Modifying outer immutable variable without `nonlocal`.
- ❌ Forgetting `lambda i=i:` inside loops creating closures.

### 12. Key Points

- ✅ Closures package behavior + captured outer state cleanly.
- ✅ Return `inner` without parentheses to build factories.
- ✅ Use `operator.itemgetter` / `attrgetter` over tiny lambdas.
- ✅ Use `nonlocal` only when inner closure rebinds outer value.

---

## Page 10 — Decorators Deep Dive

*@functools.wraps, Arguments, Stacking, Class Decorators & Timing*

> [!TIP]
> ALWAYS decorate your inner wrapper with @functools.wraps(func) to preserve __name__ and docstrings!

### 1. How Decorators Work (@ Sugar)

- `@deco` above `def f():` is exact syntax sugar for `f = deco(f)`.

```mermaid
flowchart LR
    N0["Call f()"] --> N1["wrapper() — Before"]
    N1 --> N2["Original f() — Executes"]
    N2 --> N3["wrapper() — After"]
```

### 2. Production Decorator Template (*args)

- Accept `*args, **kwargs` so it works with ANY function signature + forward `return`!

```python
from functools import wraps
def log(fn):
  @wraps(fn)
  def wrapper(*args, **kwargs):
    print('Calling', fn.__name__)
    return fn(*args, **kwargs)
  return wrapper
@log
def add(a, b): return a + b
print(add(2, 3), add.__name__)
```

**Output:**

```text
Calling add
5 add
```

### 3. Why @functools.wraps Matters

- ✅ Without `@wraps(fn)`, `add.__name__` becomes `'wrapper'` and docstrings/type hints get lost!
- ✅ Sets `__wrapped__` so debuggers & `inspect.signature()` still see the original function!

### 4. Decorators WITH Arguments (3 Levels)

- To pass config like `@repeat(3)`, build an outer factory returning the decorator returning `wrapper`!

```python
from functools import wraps
def repeat(times: int):
  def decorator(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
      return [fn(*args, **kwargs) for _ in range(times)]
    return wrapper
  return decorator

@repeat(3)
def ping(): return 'OK'
print(ping())
```

**Output:**

```text
['OK', 'OK', 'OK']
```

### 5. Timing / Profiling Decorator

**Measure Elapsed ms:**

```python
import time
def timer(fn):
  @wraps(fn)
  def wrap(*a, **kw):
    t0 = time.perf_counter()
    res = fn(*a, **kw)
    print(f'{fn.__name__}: {(time.perf_counter()-t0)*1000:.2f}ms')
    return res
  return wrap
```

### 6. Stacking Multiple Decorators

- Applied **bottom-up** (`b` wraps `f`, then `a` wraps result), executed **top-down** when called!

```python
def bold(f): return lambda: '<b>' + f() + '</b>'
def ital(f): return lambda: '<i>' + f() + '</i>'
@bold
@ital
def text(): return 'Hi'
print(text())
```

**Output:**

```text
<b><i>Hi</i></b>
```

### 7. Class-Based Decorator (__call__)

- Clean alternative when a decorator needs rich stateful attributes.

```python
class CountCalls:
  def __init__(self, fn):
    self.fn = fn; self.n = 0
  def __call__(self, *a, **kw):
    self.n += 1; return self.fn(*a, **kw)
@CountCalls
def hi(): return 'Yo'
print(hi(), hi(), hi.n)
```

**Output:**

```text
Yo Yo 2
```

### 8. Real-World Built-in Decorators

| Decorator | Module / Use |
|---|---|
| @property / @staticmethod | OOP attributes & methods |
| @functools.cache | Memoize expensive functions |
| @dataclass | Auto-generate init/repr/eq |
| @contextmanager | Turn generator into with block |
| @app.get('/items') | FastAPI / Flask HTTP routes |

### 9. Retry / Auth Guard Pattern

**Auth Check Decorator:**

```python
def require_admin(fn):
  @wraps(fn)
  def wrap(user, *a, **kw):
    if user != 'admin': raise PermissionError()
    return fn(user, *a, **kw)
  return wrap
```

### 10. Common Decorator Pitfalls

- ❌ Forgetting `return fn(*args, **kwargs)` inside wrapper → returns `None` silently!
- ❌ Forgetting `@wraps(fn)` breaks FastAPI/pytest signature inspection!
- ❌ Side effects running at **import time** inside `deco()`, rather than inside `wrapper()`.

### 11. Key Points

- ✅ Decorators wrap functions cleanly without altering source logic.
- ✅ Always include `@wraps(fn)`, `*args, **kwargs`, and `return`.
- ✅ Parameterized decorators use 3 nested levels (`factory -> deco -> wrapper`).
- ✅ Stacked decorators wrap **bottom-to-top** at definition time.

---

## Page 11 — functools Module

*Memoization (@cache/@lru_cache), partial, singledispatch & total_ordering*

> [!TIP]
> Adding @functools.cache turns an exponential O(2^n) recursive Fibonacci into O(n) instant speed!

### 1. @cache & @lru_cache Memoization

- `@cache` (3.9+) stores unlimited results; `@lru_cache(maxsize=128)` evicts oldest LRU items.
- Args must be hashable (ints, strings, tuples — not lists!).

```python
from functools import cache
@cache
def fib(n):
  return n if n < 2 else fib(n-1) + fib(n-2)
print(fib(35), fib.cache_info().hits > 0)
```

**Output:**

```text
9227465 True
```

### 2. Cache Control Methods

| Method | Purpose |
|---|---|
| fn.cache_info() | Shows hits, misses, maxsize, currsize |
| fn.cache_clear() | Empties cached results completely |
| fn.cache_parameters() | Inspects cache settings |

> [!NOTE]
> Careful: never decorate methods on short-lived objects with `@cache` directly without care — `self` stays in global cache and leaks memory!

### 3. functools.partial (Pre-fill Args)

- Freezes positional or keyword arguments cleanly without writing a wrapper `def`.

```python
from functools import partial
base2 = partial(int, base=2)
print(base2('1010'), base2('1111'))
```

**Output:**

```text
10 15
```

### 4. @singledispatch (Type Overloading)

- Clean polymorphic function overloading based on the **first argument's type** (`@fn.register`)!

```python
from functools import singledispatch
@singledispatch
def fmt(x): return str(x)
@fmt.register(list)
def _(x): return ','.join(map(str, x))
@fmt.register(dict)
def _(x): return f'Dict({len(x)})'
print(fmt(42), '|', fmt([1,2]), '|', fmt({'a':1}))
```

**Output:**

```text
42 | 1,2 | Dict(1)
```

### 5. Method Overloading: @singledispatchmethod

- Same polymorphic dispatch for class methods (dispatches on 1st arg AFTER `self`)!

**Class Dispatch:**

```python
class Exporter:
  @singledispatchmethod
  def dump(self, data): ...
  @dump.register(list)
  def _(self, data): ...
```

### 6. @total_ordering (Auto Comparisons)

- Define `__eq__` and just ONE ordering dunder (`__lt__`) — auto-generates `<=`, `>`, `>=`!

```python
from functools import total_ordering
@total_ordering
class Ver:
  def __init__(self, n): self.n = n
  def __eq__(self, o): return self.n == o.n
  def __lt__(self, o): return self.n < o.n
print(Ver(2) >= Ver(1), Ver(2) <= Ver(2))
```

**Output:**

```text
True True
```

### 7. functools.reduce & Custom Compare

- `reduce(fn, seq, init)` folds left-to-right; `cmp_to_key` adapts legacy 2-arg comparators for `sorted()`.

```python
from functools import reduce, cmp_to_key
prod = reduce(lambda a, b: a * b, [2, 3, 4], 1)
s = sorted(['9','10','2'], key=cmp_to_key(lambda a,b: -1 if a+b>b+a else 1))
print(prod, ''.join(s))
```

**Output:**

```text
24 9210
```

### 8. @cached_property (Lazy Instance Prop)

- Computes attribute ONCE per instance, caches on `self.__dict__`, zero instance leak!

```python
from functools import cached_property
class Report:
  @cached_property
  def heavy(self): return sum(range(100))
r = Report()
print(r.heavy)
```

**Output:**

```text
4950
```

### 9. Quick Summary Table

| Tool | Solves |
|---|---|
| @cache / @lru_cache | Instant DP & expensive pure function memoization |
| @cached_property | Lazy one-time computed class property |
| partial(fn, arg=v) | Pre-configuring callbacks & adapters cleanly |
| @singledispatch | Clean type-based function overloading without isinstance chains |
| @total_ordering | Auto-implementing rich comparisons from __eq__ + __lt__ |

### 10. Key Points

- ✅ Use `@cache` ONLY on deterministic pure functions with hashable args.
- ✅ Prefer `@cached_property` over `@cache` for instance methods.
- ✅ `partial` is cleaner and pickleable vs `lambda`.
- ✅ Avoid `reduce` when `sum()`, `any()`, `all()`, or a loop is clearer.

---

## Page 12 — itertools Module

*Lazy C-Speed Iterators: Infinite, Terminating, Combinatoric & Grouping*

> [!TIP]
> Always sort your input by the same key BEFORE calling itertools.groupby() — groupby only merges consecutive runs!

### 1. Infinite Iterators (count, cycle, repeat)

- Generate endless streams lazily — always slice (`islice`) or `break`!

```python
from itertools import count, cycle, repeat, islice
c = list(islice(count(10, 5), 3))
y = list(islice(cycle('AB'), 5))
print(c, ''.join(y), list(repeat(7, 3)))
```

**Output:**

```text
[10, 15, 20] ABABA [7, 7, 7]
```

### 2. Flattening & Slicing: chain / islice

- `chain.from_iterable()` flattens nested lists lazily without building huge temp lists.

```python
from itertools import chain, islice
a = [[1, 2], [3, 4], [5]]
flat = chain.from_iterable(a)
print(list(islice(flat, 1, 4)))
```

**Output:**

```text
[2, 3, 4]
```

### 3. Running Totals: accumulate()

- Yields running prefix sums (or custom binary op like `max`, `mul`)!

```python
from itertools import accumulate
import operator
print(list(accumulate([1, 2, 3, 4])))
print(list(accumulate([2, 3, 4], operator.mul)))
```

**Output:**

```text
[1, 3, 6, 10]
[2, 6, 24]
```

### 4. Combinatorics: product / perm / comb

| Function | Meaning | Order Matters? | Duplicates? |
|---|---|---|---|
| product(A, B) | Cartesian nested loops | Yes | Yes (with repeat=) |
| permutations(A, r) | All ordered arrangements | Yes | No |
| combinations(A, r) | Unique unordered subsets | No | No |
| combinations_with_replacement | Subsets with repeated pick | No | Yes |

```python
from itertools import product, permutations, combinations
print(list(product([1,2], ['a','b']))[:2])
print(list(combinations('ABC', 2)))
```

**Output:**

```text
[(1, 'a'), (1, 'b')]
[('A', 'B'), ('A', 'C'), ('B', 'C')]
```

### 5. Grouping Runs: groupby()

- Groups adjacent items with identical key — sort first if unsorted!

```python
from itertools import groupby
for k, g in groupby('AAABCC'):
  print(f'{k}:{len(list(g))}', end=' ')
```

**Output:**

```text
A:3 B:1 C:2
```

### 6. zip_longest() & compress()

- `zip_longest` pads shorter iterables cleanly; `compress` filters by boolean mask.

```python
from itertools import zip_longest, compress
print(list(zip_longest([1,2], ['a'], fillvalue='?')))
print(list(compress('ABCD', [1, 0, 1, 0])))
```

**Output:**

```text
[(1, 'a'), (2, '?')]
['A', 'C']
```

### 7. Sliding Pairs: pairwise() & batched()

- `pairwise()` (3.10+) yields overlapping neighbors `(a, b), (b, c)` cleanly!
- `batched(seq, n)` (3.12+) chunks items into size-`n` batches.

```python
from itertools import pairwise, batched
print(list(pairwise([10, 20, 30, 40])))
print(list(batched(range(5), 2)))
```

**Output:**

```text
[(10, 20), (20, 30), (30, 40)]
[(0, 1), (2, 3), (4,)]
```

### 8. Filtering: dropwhile / filterfalse

```python
from itertools import dropwhile, takewhile
s = [1, 3, 6, 2, 8]
print(list(takewhile(lambda x: x < 5, s)), list(dropwhile(lambda x: x < 5, s)))
```

**Output:**

```text
[1, 3] [6, 2, 8]
```

### 9. Duplicate Stream Safely: tee()

- `it1, it2 = itertools.tee(stream, 2)` creates 2 independent lazy iterators from 1 stream.

### 10. Common itertools Gotchas

- ❌ Forgetting to sort before `groupby()` produces split duplicate keys!
- ❌ `groupby` sub-iterators share the source cursor — consume or `list(g)` INSIDE the loop!
- ❌ Passing an infinite `cycle()` directly to `list()` hangs RAM!

### 11. Key Points

- ✅ Every `itertools` helper runs at C speed & consumes `O(1)` memory.
- ✅ `chain.from_iterable()` beats nested list comprehension readability.
- ✅ Replace manual nested `for` loops with `product(a, b)`.
- ✅ Use `pairwise()` & `batched()` instead of manual index slices.

---

## Page 13 — Iterator Protocol

*Iterable vs Iterator, __iter__(), __next__(), StopIteration & Lazy Loops*

> [!TIP]
> Every iterator IS an iterable (iter(it) is it), so iterators exhaust after ONE pass!

### 1. Iterable vs Iterator Architecture

```mermaid
flowchart LR
    N0["Iterable — (__iter__)"] --> N1["iter(obj) — Returns"]
    N1 --> N2["Iterator — (__next__)"]
    N2 --> N3["Raises — StopIteration"]
```

| Protocol | Methods | Reusable? |
|---|---|---|
| Iterable (list, str) | __iter__() | Yes (new cursor) |
| Iterator (iter/gen) | __iter__() + __next__() | No (1-pass cursor!) |

### 2. How for-loops Really Work

- Under the hood, `for x in seq:` executes `it = iter(seq)` then calls `next(it)` repeatedly until `StopIteration`!

```python
it = iter([10, 20])
print(next(it), next(it), next(it, 'END'))
```

**Output:**

```text
10 20 END
```

### 3. One-Pass Exhaustion Trap

- Once consumed by `list()` or a `for` loop, an iterator (`zip`, `map`, file, generator) is empty!

```python
z = zip([1, 2], ['a', 'b'])
print(list(z), list(z)) # 2nd is empty!
```

**Output:**

```text
[(1, 'a'), (2, 'b')] []
```

### 4. Building a Custom Iterator Class

- Implement `__iter__` (returns `self`) and `__next__` (computes step or raises `StopIteration`).

```python
class Countdown:
  def __init__(self, start):
    self.n = start
  def __iter__(self): return self
  def __next__(self):
    if self.n <= 0: raise StopIteration
    val = self.n; self.n -= 1
    return val
print(list(Countdown(4)))
```

**Output:**

```text
[4, 3, 2, 1]
```

### 5. Separate Iterable & Iterator

- Returning a NEW iterator inside `__iter__()` lets callers loop your object multiple times cleanly (just like `range`!).

**Reusable Pattern:**

```python
class Bag:
  def __init__(self, d): self.d = d
  def __iter__(self):
    return iter(self.d)
```

### 6. Two-Argument iter(callable, sentinel)

- Loops calling zero-arg `callable()` until it returns `sentinel`!

**Chunked File Read:**

```python
with open('big.bin', 'rb') as f:
  for chunk in iter(lambda: f.read(4096), b''):
    process(chunk)
```

### 7. Checking Protocol Membership

```python
from collections.abc import Iterable, Iterator
xs = [1, 2]; it = iter(xs)
print(isinstance(xs, Iterator), isinstance(it, Iterator), isinstance(it, Iterable))
```

**Output:**

```text
False True True
```

### 8. Why range(1_000_000) Uses 48 Bytes

- `range` stores ONLY `start`, `stop`, `step` and supports `O(1)` indexing/slicing + `x in range(...)` math without building a million ints!

```python
import sys
print(sys.getsizeof(range(10**7)) < 100)
```

**Output:**

```text
True
```

### 9. Memory Efficiency Benchmark

```python
import sys
lst = [x for x in range(1000)]
gen = (x for x in range(1000))
print(sys.getsizeof(lst), 'vs', sys.getsizeof(gen))
```

**Output:**

```text
8856 vs 200
```

### 10. Common Iterator Mistakes

- ❌ Checking `len(iterator)` raises `TypeError` (iterators don't know total count in advance!).
- ❌ Calling `sum(scores)` then `max(scores)` when `scores` is a generator → 2nd call fails/gets empty!

### 11. Key Points

- ✅ Iterable has `__iter__`; Iterator has `__iter__` AND `__next__`.
- ✅ Exhaustion happens after 1 full iteration.
- ✅ Use `next(it, default)` to avoid `StopIteration` exceptions cleanly.
- ✅ In custom code, `yield` generators usually beat writing `__next__` manually.

---

## Page 14 — Generators & Pipelines

*yield Suspension, Generator Expressions, yield from, .send() & Data Streams*

> [!TIP]
> Chain small generator functions together to stream gigabytes of logs/CSVs in ~constant kilobyte RAM!

### 1. How yield Pauses Execution

- Calling a generator `def` returns a generator object without running line 1.
- Each `next()` runs up to `yield val`, freezes stack frame & locals, and yields value!

```mermaid
flowchart LR
    N0["g = gen() — Paused"] --> N1["next(g) — Runs to yield"]
    N1 --> N2["Freezes — Local Vars"]
    N2 --> N3["next(g) — Resumes"]
```

### 2. Generator Function vs List Function

```python
def fib_gen(limit):
  a, b = 0, 1
  while a < limit:
    yield a
    a, b = b, a + b
print(list(fib_gen(15)))
```

**Output:**

```text
[0, 1, 1, 2, 3, 5, 8, 13]
```

### 3. Generator Expressions ((...))

- Parentheses `(expr for x in seq)` build lazy generators inline.
- Omit extra brackets inside `sum()`, `any()`, `all()`, `join()`!

```python
tot = sum(x * x for x in range(1, 5))
has_even = any(x % 2 == 0 for x in [1, 3, 4])
print(tot, has_even)
```

**Output:**

```text
30 True
```

### 4. Delegating Sub-Generators: yield from

- `yield from iterable` flattens or delegates cleanly (replaces inner `for x in sub: yield x`).

```python
def chain_gen(*seqs):
  for s in seqs:
    yield from s
print(list(chain_gen([1, 2], ('a', 'b'))))
```

**Output:**

```text
[1, 2, 'a', 'b']
```

### 5. Streaming Data Pipelines (Zero Bloat)

- Each stage pulls ONLY 1 item at a time when `sum()` or `for` consumes the sink!

```python
lines = ['  ok:10  ', '# comment', '  err:25 ', '  ok:15 ']
clean = (ln.strip() for ln in lines)
valid = (ln for ln in clean if not ln.startswith('#'))
parsed = (int(ln.split(':')[1]) for ln in valid if ln.startswith('ok:'))
print('OK total:', sum(parsed))
```

**Output:**

```text
OK total: 25
```

### 6. Sending Data Into Generators (.send)

- `val = yield out` turns generators into coroutines accepting input via `.send()`!

```python
def accumulator():
  tot = 0
  while True:
    x = yield tot
    if x is None: break
    tot += x
g = accumulator(); next(g) # Prime first!
print(g.send(10), g.send(25))
```

**Output:**

```text
10 35
```

### 7. Return Values & Closing (.close)

- `return val` inside a generator attaches `val` to `StopIteration.value`.
- `g.close()` raises `GeneratorExit` inside so `finally:` cleanup runs!

```python
def demo():
  yield 1; return 'DONE'
g = demo(); next(g)
try: next(g)
except StopIteration as e: print(e.value)
```

**Output:**

```text
DONE
```

### 8. Recursive Tree Flattening

```python
def flatten(tree):
  for item in tree:
    if isinstance(item, list): yield from flatten(item)
    else: yield item
print(list(flatten([1, [2, [3, 4]], 5])))
```

**Output:**

```text
[1, 2, 3, 4, 5]
```

### 9. When to Use List vs Generator

| Use Case | Best Choice |
|---|---|
| Random indexing lst[5] or len() | List |
| Iterate multiple times / sort | List |
| Large files, API pages, infinite | Generator |
| Single sum()/any()/min()/max() | Generator Expr |

### 10. Generator Traps

- ❌ Putting BOTH `yield` and assuming eager execution (code won't run until `next()`/`for`!).
- ❌ Calling `.send(val)` before priming with `next(g)` raises `TypeError`!

### 11. Key Points

- ✅ Any `def` containing `yield` returns a lazy generator iterator.
- ✅ Combine small generators to stream multi-GB files cleanly.
- ✅ Use `yield from` for recursive delegation & flattening.
- ✅ Wrap file cleanup inside `try ... finally` inside generators.

---

## Page 15 — Context Managers

*with Protocol (__enter__ / __exit__), @contextmanager, ExitStack & suppress*

> [!TIP]
> Use contextlib.ExitStack to dynamically open an unknown number of files safely in a single with block!

### 1. How with Works Under the Hood

- Guarantees setup + teardown cleanup even when exceptions occur or early `return` fires!

```mermaid
flowchart LR
    N0["__enter__() — Setup/Bind"] --> N1["with Body — Runs"]
    N1 --> N2["__exit__() — ALWAYS Runs"]
```

### 2. Class-Based Context Manager

- `__enter__` returns the `as` resource; `__exit__(exc_type, exc_val, exc_tb)` runs on exit (return `True` ONLY to swallow the exception!).

```python
class Timer:
  def __enter__(self):
    print('Start'); return self
  def __exit__(self, exc_type, exc, tb):
    print('End clean' if exc is None else f'Handled {exc}')
    return True # suppress exception if handled
with Timer():
  raise ValueError('boom')
```

**Output:**

```text
Start
Handled boom
```

### 3. @contextmanager (Generator Shortcut)

- Build clean context managers without writing a class — code before `yield` runs on enter, `finally:` block runs on exit!

```python
from contextlib import contextmanager
@contextmanager
def tag(name):
  print(f'<{name}>', end='')
  try:
    yield
  finally:
    print(f'</{name}>')
with tag('b'):
  print('Python', end='')
```

**Output:**

```text
<b>Python</b>
```

### 4. Multi-Resource with Syntax [3.10+]

- Open multiple resources cleanly inside parentheses:

**Clean Multi-With:**

```python
with (
  open('in.txt') as src,
  open('out.txt', 'w') as dst,
):
  dst.write(src.read())
```

### 5. contextlib.suppress() (Ignore Errors)

- Cleaner replacement for `try: ... except FileNotFoundError: pass`!

```python
from contextlib import suppress
with suppress(KeyError):
  d = {}; _ = d['missing']
print('Moved on cleanly!')
```

**Output:**

```text
Moved on cleanly!
```

### 6. ExitStack (Dynamic Resource Lists)

- Manage variable counts of contexts/callbacks cleanly.

```python
from contextlib import ExitStack
with ExitStack() as stack:
  stack.callback(print, 'Cleanup B')
  stack.callback(print, 'Cleanup A')
  print('Body') # LIFO teardown!
```

**Output:**

```text
Body
Cleanup A
Cleanup B
```

### 7. redirect_stdout & nullcontext

```python
import io
from contextlib import redirect_stdout
buf = io.StringIO()
with redirect_stdout(buf): print('Captured!')
print(buf.getvalue().strip())
```

**Output:**

```text
Captured!
```

### 8. Real-World Context Manager Uses

- ✅ Files, sockets, temporary directories (`tempfile.TemporaryDirectory`).
- ✅ DB transactions (`with conn:` auto-commit / rollback!).
- ✅ `threading.Lock` (`with lock:`) & `unittest.mock.patch`.

### 9. Common Mistakes

- ❌ Forgetting `try ... finally:` around `yield` in `@contextmanager` (cleanup skipped on exception!).
- ❌ Returning `True` accidentally from `__exit__` swallows real bugs silently!

### 10. Key Points

- ✅ `__exit__` ALWAYS executes regardless of exceptions or returns.
- ✅ Prefer `@contextmanager` + `try/finally` for quick managers.
- ✅ Use `suppress(Err)` over silent `except Err: pass`.
- ✅ Use `ExitStack` when managing dynamic/optional resources.

---

## Page 16 — collections Module

*Counter, defaultdict, deque, namedtuple, ChainMap & UserDict*

> [!TIP]
> Use deque(maxlen=N) for O(1) fast queues & rolling logs — list.pop(0) is slow O(N)!

### 1. Counter — Instant Frequency Maps

- Dict subclass counting hashable items; supports `+`, `-`, `&`, `|` math!

```python
from collections import Counter
c = Counter('mississippi')
print(c.most_common(2), c['z'])
```

**Output:**

```text
[('i', 4), ('s', 4)] 0
```

### 2. defaultdict — Zero-KeyError Grouping

- Calls factory (`list`, `int`, `set`) automatically when accessing missing keys.

```python
from collections import defaultdict
grp = defaultdict(list)
for role, name in [('dev','Ada'), ('dev','Bob')]:
  grp[role].append(name)
print(dict(grp))
```

**Output:**

```text
{'dev': ['Ada', 'Bob']}
```

### 3. deque — Double-Ended Fast Queue

- `O(1)` fast `append`/`pop` at BOTH ends (`appendleft`/`popleft`) + bounded `maxlen`!

```python
from collections import deque
d = deque([1, 2, 3], maxlen=3)
d.append(4); d.rotate(1)
print(list(d))
```

**Output:**

```text
[4, 2, 3]
```

### 4. namedtuple — Readable Fixed Tuples

- Immutable, memory-light tuple accessible by `.field` name AND `[index]`!

```python
from collections import namedtuple
Pt = namedtuple('Pt', ['x', 'y'])
p = Pt(3, 4)
print(p.x, p[1], p._asdict()['x'])
```

**Output:**

```text
3 4 3
```

### 5. typing.NamedTuple (With Types!)

- Clean class syntax adding type hints & default values cleanly:

```python
from typing import NamedTuple
class Color(NamedTuple):
  r: int; g: int; b: int = 0
print(Color(255, 10))
```

**Output:**

```text
Color(r=255, g=10, b=0)
```

### 6. ChainMap — Layered Config Lookup

- Searches multiple dicts in priority order **without copying** (e.g., CLI > ENV > Defaults).

```python
from collections import ChainMap
default = {'port': 80, 'dbg': False}
cli = {'port': 8080}
cfg = ChainMap(cli, default)
print(cfg['port'], cfg['dbg'])
```

**Output:**

```text
8080 False
```

### 7. Counter Multiset Math

```python
from collections import Counter
a = Counter(x=3, y=1); b = Counter(x=1, y=2)
print(dict(a + b), dict(a - b)) # Positive counts only
```

**Output:**

```text
{'x': 4, 'y': 3} {'x': 2}
```

### 8. OrderedDict vs Modern dict [3.7+]

- Regular `dict` ALREADY preserves insertion order in Python 3.7+!
- Use `OrderedDict` ONLY when you need `move_to_end()`, `popitem(last=False)`, or order-sensitive `==` equality!

```python
from collections import OrderedDict
print({'a':1,'b':2} == {'b':2,'a':1}, OrderedDict([('a',1),('b',2)]) == OrderedDict([('b',2),('a',1)]))
```

**Output:**

```text
True False
```

### 9. Sliding Window with deque

```python
from collections import deque
last3 = deque(maxlen=3)
for n in [10, 20, 30, 40, 50]: last3.append(n)
print(list(last3))
```

**Output:**

```text
[30, 40, 50]
```

### 10. Container Selection Cheat Sheet

| Need | Use | Complexity Advantage |
|---|---|---|
| Count items / histograms | Counter | Clean .most_common(k), zero boilerplate |
| Group items by key | defaultdict(list/set) | No if k not in d checks |
| FIFO Queue / Sliding Window | deque | O(1) popleft/appendleft vs list O(n) |
| Fallback configs (CLI->ENV) | ChainMap | O(1) read without copying dicts |
| Lightweight immutable record | NamedTuple / dataclass | Readable dot access |

### 11. Key Points

- ✅ Note: `defaultdict(list)` inserts empty list even on accidental read access (`d['x']`)!
- ✅ Never pass `defaultdict(list())` — pass the callable class `list` without `()`.
- ✅ `Counter` returns `0` cleanly for missing keys.

---

## Page 17 — Dataclasses

*@dataclass, field(), default_factory, frozen, slots & __post_init__*

> [!TIP]
> Add frozen=True, slots=True on @dataclass for fast, lightweight, immutable, hashable value objects!

### 1. Why Dataclasses?

- Auto-generates `__init__`, clean `__repr__`, and `__eq__` from class annotations!

```python
from dataclasses import dataclass
@dataclass
class Point:
  x: int
  y: int = 0
print(Point(3, 4), Point(3) == Point(3, 0))
```

**Output:**

```text
Point(x=3, y=4) True
```

### 2. Mutable Default Trap: default_factory

- Setting `tags: list[str] = []` raises `ValueError` immediately (protects against shared mutable bug!).
- Use `field(default_factory=list)`!

```python
from dataclasses import dataclass, field
@dataclass
class User:
  name: str
  roles: list[str] = field(default_factory=list)
u = User('Sam'); u.roles.append('admin')
print(u.roles, User('Mia').roles)
```

**Output:**

```text
['admin'] []
```

### 3. Immutable Objects: frozen=True

- Blocks attribute reassignment AND auto-generates `__hash__` so objects work as dict keys/sets!

```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Money:
  cents: int; cur: str = 'USD'
s = {Money(500), Money(500)}
print(len(s))
```

**Output:**

```text
1
```

### 4. __post_init__ Validation & Derived Fields

- Runs right after auto-generated `__init__` to validate invariants or compute `init=False` fields!

```python
from dataclasses import dataclass, field
@dataclass
class Item:
  price: float; qty: int
  total: float = field(init=False)
  def __post_init__(self):
    if self.qty < 1: raise ValueError('qty>=1')
    self.total = self.price * self.qty
print(Item(12.5, 4).total)
```

**Output:**

```text
50.0
```

### 5. Updating Frozen Objects: replace()

- Clone frozen dataclasses cleanly with selective field overrides via `dataclasses.replace()`!

```python
from dataclasses import dataclass, replace
@dataclass(frozen=True)
class Cfg: env: str; dbg: bool
c1 = Cfg('dev', True)
c2 = replace(c1, env='prod')
print(c2)
```

**Output:**

```text
Cfg(env='prod', dbg=True)
```

### 6. asdict(), astuple() & Sorting (order=True)

```python
from dataclasses import dataclass, asdict
@dataclass(order=True)
class Score:
  pts: int; name: str
print(Score(90,'B') > Score(85,'A'), asdict(Score(90,'B')))
```

**Output:**

```text
True {'pts': 90, 'name': 'B'}
```

### 7. High Speed & Low RAM: slots=True [3.10+]

- `@dataclass(slots=True)` skips per-instance `__dict__`, cutting RAM ~40% & speeding attribute access!
- `kw_only=True` enforces readable named args cleanly.

**Modern Slim Model:**

```python
@dataclass(frozen=True, slots=True, kw_only=True)
class Event:
  id: int
  kind: str
```

### 8. Per-Field Options (field(...))

| Option | Purpose |
|---|---|
| default_factory=list | Fresh list/dict/set per object |
| repr=False | Hide passwords/secrets in print() |
| compare=False | Ignore field in == and < order |
| init=False | Compute inside __post_init__ |

### 9. Dataclass vs TypedDict vs Pydantic

| Tool | Output Type | Runtime Validation? |
|---|---|---|
| @dataclass | Python class instance | Manual in __post_init__ |
| TypedDict | Plain dict (static hints only) | None |
| NamedTuple | Immutable tuple subclass | None |
| Pydantic BaseModel | Validated API/config object | Yes (auto-casts & checks!) |

### 10. Key Points

- ✅ Use `@dataclass` to eliminate boilerplate `__init__`/`__repr__`/`__eq__`.
- ✅ Always use `field(default_factory=...)` for mutable fields.
- ✅ Hide sensitive secrets with `field(repr=False)`.
- ✅ Combine `frozen=True, slots=True` for fast immutable records.

---

## Page 18 — Enums (enum)

*Enum, IntEnum, StrEnum, Flag Bitmasks, @unique & auto()*

> [!TIP]
> Use StrEnum (Python 3.11+) when enum members need to serialize directly into JSON strings cleanly!

### 1. Why Enums?

- Replace error-prone magic strings (`'pending'`) and magic numbers (`1`, `2`) with strict symbolic constants.

```python
from enum import Enum
class Status(Enum):
  PENDING = 1
  PAID = 2
print(Status.PAID.name, Status.PAID.value)
```

**Output:**

```text
PAID 2
```

### 2. Lookup & Iteration

- Lookup by member name `Status['PAID']` OR by value `Status(2)`!

```python
from enum import Enum
class Role(Enum): USER='u'; ADMIN='a'
print(Role('a') is Role['ADMIN'], [r.name for r in Role])
```

**Output:**

```text
True ['USER', 'ADMIN']
```

### 3. @unique & auto() Helpers

- `auto()` assigns sequential integers automatically; `@unique` forbids duplicate aliases.

```python
from enum import Enum, auto, unique
@unique
class Step(Enum):
  INIT = auto(); RUN = auto()
print(Step.INIT.value, Step.RUN.value)
```

**Output:**

```text
1 2
```

### 4. StrEnum [3.11+] & IntEnum

- `StrEnum` inherits from `str` — works seamlessly in f-strings, paths & `json.dumps()`!
- `IntEnum` compares cleanly with plain `int` (like HTTP codes).

```python
from enum import StrEnum, IntEnum
class Method(StrEnum): GET = 'GET'; POST = 'POST'
class Http(IntEnum): OK = 200; NOT_FOUND = 404
print(f'{Method.GET}', Http.OK == 200)
```

**Output:**

```text
GET True
```

### 5. Flag & IntFlag Bitmasks

- Combine multiple permissions via `|`, test with `&` or `in`!

```python
from enum import Flag, auto
class Perm(Flag):
  READ = auto(); WRITE = auto(); EXEC = auto()
p = Perm.READ | Perm.WRITE
print(Perm.READ in p, Perm.EXEC in p)
```

**Output:**

```text
True False
```

### 6. Adding Methods & Properties to Enums

- Enums are full classes — attach helper methods and `match/case`!

```python
from enum import Enum
class Tier(Enum):
  FREE = 0; PRO = 10
  def is_paid(self): return self.value > 0
print(Tier.FREE.is_paid(), Tier.PRO.is_paid())
```

**Output:**

```text
False True
```

### 7. Matching Enums with match/case

```python
from enum import StrEnum
class Env(StrEnum): DEV='dev'; PROD='prod'
def url(e):
  match e:
    case Env.PROD: return 'https://app.io'
    case Env.DEV:  return 'http://localhost'
print(url(Env.PROD))
```

**Output:**

```text
https://app.io
```

### 8. Enum Type Comparison Table

| Class | Compare w/ Raw Value? | JSON Clean? |
|---|---|---|
| Enum | No (Status.OK != 1) | Manual .value |
| IntEnum | Yes (== int) | Yes (int) |
| StrEnum (3.11+) | Yes (== str) | Yes (str) |
| Flag / IntFlag | Bitwise ops \| & ~ | No / Yes (int) |

### 9. Enum Aliases Behavior

- Without `@unique`, two names with same value become **aliases** pointing to the first member (skipped in iteration!).

```python
from enum import Enum
class C(Enum): RED = 1; CRIMSON = 1
print(C.RED is C.CRIMSON, len(C))
```

**Output:**

```text
True 1
```

### 10. Lowercase Auto Values in StrEnum

```python
from enum import StrEnum, auto
class Mode(StrEnum): FAST = auto(); SAFE = auto()
print(Mode.FAST.value)
```

**Output:**

```text
fast
```

### 11. Common Enum Mistakes

- ❌ Checking `Status.PAID == 2` on plain `Enum` (returns `False`! Use `.value` or `IntEnum`).
- ❌ Writing `case PAID:` instead of `case Status.PAID:` in `match/case`!
- ❌ Reassigning `Status.PAID = 3` raises `AttributeError` (enums are immutable).

### 12. Key Points

- ✅ Use `Enum` for strict domain constants; `StrEnum`/`IntEnum` for interop.
- ✅ Guard against accidental duplicate values with `@unique`.
- ✅ In Python 3.11+, `auto()` on `StrEnum` defaults to lowercase member name!
- ✅ Compare enum members using `is` or `==`.

---

## Page 19 — Bytes & Binary Struct

*UTF-8 Encoding/Decoding, bytes vs bytearray, memoryview & struct/base64*

> [!TIP]
> Always specify encoding='utf-8' explicitly when converting between str and bytes across platforms!

### 1. str vs bytes Encoding Boundary

```mermaid
flowchart LR
    N0["str (Unicode) — Text in RAM"] --> N1[".encode('utf-8') — To Bytes"]
    N1 --> N2["bytes — Disk / Network"]
    N2 --> N3[".decode('utf-8') — Back to str"]
```

```python
b = 'Hi €'.encode('utf-8')
print(b, len(b), b.decode('utf-8'))
```

**Output:**

```text
b'Hi \xe2\x82\xac' 6 Hi €
```

### 2. bytes (Immutable) Indexing Gotcha

- Indexing single element `b[0]` returns an int (0..255), whereas slice `b[0:1]` returns `bytes`!

```python
b = b'ABC'
print(b[0], b[0:1], list(b))
```

**Output:**

```text
65 b'A' [65, 66, 67]
```

### 3. bytearray (Mutable Byte Buffer)

- Editable sequence of bytes (`0..255`) — avoid slow copying when building packets.

```python
buf = bytearray(b'abc')
buf[0] = 65; buf.extend(b'd')
print(bytes(buf))
```

**Output:**

```text
b'Abcd'
```

### 4. Zero-Copy Slicing: memoryview

- Shares underlying binary buffer without copying bytes — crucial for large images/sockets/NumPy!

```python
buf = bytearray(b'HELLO')
mv = memoryview(buf)
mv[0:2] = b'hi'
print(buf)
```

**Output:**

```text
bytearray(b'hiLLO')
```

### 5. Binary Packing with struct Module

- Pack Python numbers into C binary packets (`<` little-endian, `>` big-endian/network) and unpack back!

```python
import struct
pkt = struct.pack('>IH', 1024, 55) # 4B uint + 2B ushort
print(pkt.hex(), struct.unpack('>IH', pkt))
```

**Output:**

```text
000004000037 (1024, 55)
```

### 6. Hex & Base64 Encoding

- `.hex()` / `bytes.fromhex()` & `base64` convert binary data into safe ASCII text (emails, JSON tokens).

```python
import base64
b64 = base64.b64encode(b'PHP+Py')
print(b64, base64.b64decode(b64).decode())
```

**Output:**

```text
b'UEhQK1B5' PHP+Py
```

### 7. Common struct Format Codes

| Char | C Type | Size (Bytes) |
|---|---|---|
| b / B | signed / unsigned char | 1 |
| h / H | signed / unsigned short | 2 |
| i / I | signed / unsigned int | 4 |
| q / Q | int64 / uint64 | 8 |
| f / d | float / double | 4 / 8 |

### 8. Bitwise Bytes Operations

```python
n = (1024).to_bytes(2, 'big')
print(n.hex(), int.from_bytes(n, 'big'))
```

**Output:**

```text
0400 1024
```

### 9. Binary File I/O Mode

**Read/Write Exact Bytes:**

```python
with open('img.png', 'rb') as f:
  header = f.read(8) # b'\x89PNG\r\n\x1a\n'
```

### 10. Common Encoding Mistakes

- ❌ `'abc' + b'def'` raises `TypeError` — never mix `str` & `bytes` silently!
- ❌ `UnicodeDecodeError` happens when guessing wrong codec (UTF-8 vs Latin-1); handle with `errors='replace'` if dirty data.

### 11. Key Points

- ✅ `str` = Unicode text; `bytes` = raw 8-bit data.
- ✅ Always decode incoming bytes at app boundary (`UTF-8`).
- ✅ Use `bytearray` + `memoryview` for high-speed binary buffers.
- ✅ Use `struct.pack/unpack` with explicit `<` or `>` endianness.

---

## Page 20 — Dunder / Magic Methods

*Object Representation, Rich Comparisons, Operator Overloading & Callable Objects*

> [!TIP]
> Always implement __repr__ for developers first — Python automatically falls back to __repr__ if __str__ is omitted!

### 1. __repr__ vs __str__ Representation

- **`__repr__`:** Unambiguous developer string (`repr(x)`, debugger, list prints!).
- **`__str__`:** Friendly user string (`print(x)`, `str(x)`, `f"{x}"`).

```python
class Vec:
  def __init__(self, x): self.x = x
  def __repr__(self): return f'Vec({self.x!r})'
  def __str__(self):  return f'<{self.x}>'
v = Vec(5)
print(str(v), repr(v), [v])
```

**Output:**

```text
<5> Vec(5) [Vec(5)]
```

### 2. Equality & Hashing (__eq__ / __hash__)

- Defining `__eq__` sets `__hash__ = None` automatically! Define `__hash__` ONLY if object is immutable.
- Return `NotImplemented` for incompatible types.

```python
class Tag:
  def __init__(self, v): self.v = v
  def __eq__(self, o): return isinstance(o, Tag) and self.v == o.v
  def __hash__(self): return hash(self.v)
print(len({Tag('a'), Tag('a')}))
```

**Output:**

```text
1
```

### 3. Callable Objects (__call__)

- Lets any class instance be invoked like a function `obj()`!

```python
class Scaler:
  def __init__(self, k): self.k = k
  def __call__(self, x): return x * self.k
dbl = Scaler(2)
print(callable(dbl), dbl(15))
```

**Output:**

```text
True 30
```

### 4. Container Protocol (__len__, __getitem__)

- Emulate Python lists/dicts: `len(x)`, `x[i]`, slicing, `in`, and iteration automatically!

```python
class Deck:
  def __init__(self, cards): self._c = list(cards)
  def __len__(self): return len(self._c)
  def __getitem__(self, i): return self._c[i]
  def __contains__(self, v): return v in self._c
d = Deck(['A', 'K', 'Q'])
print(len(d), d[1], 'K' in d, list(d)[::-1])
```

**Output:**

```text
3 K True ['Q', 'K', 'A']
```

### 5. Boolean Truthiness (__bool__)

- `if obj:` calls `__bool__()`, falling back to `__len__() != 0` if missing.

```python
class Cart:
  def __init__(self, n): self.n = n
  def __bool__(self): return self.n > 0
print(bool(Cart(0)), bool(Cart(2)))
```

**Output:**

```text
False True
```

### 6. Arithmetic Overloading (__add__, __mul__)

```python
class Box:
  def __init__(self, w): self.w = w
  def __add__(self, o): return Box(self.w + o.w)
  def __repr__(self): return f'Box({self.w})'
print(Box(4) + Box(6))
```

**Output:**

```text
Box(10)
```

### 7. Essential Dunder Methods Map

| Expression | Dunder Called | Category |
|---|---|---|
| a + b / b + a | __add__ / __radd__ | Binary & reflected math |
| a < b / a == b | __lt__ / __eq__ | Comparisons (or @total_ordering) |
| len(a) / x in a | __len__ / __contains__ | Container size & membership |
| a[k] / a[k] = v | __getitem__ / __setitem__ | Indexing & subscript assignment |
| with a: / iter(a) | __enter__,__exit__ / __iter__ | Resource & iteration protocols |

### 8. Returning NotImplemented Safely

- Inside `__eq__` or `__add__`, return `NotImplemented` (do NOT raise!) when other type mismatches — Python then tries the right operand's `__radd__`!

### 9. Common Dunder Mistakes

- ❌ Implementing `__eq__` on mutable classes AND forcing `__hash__` breaks `dict`/`set` lookups if fields mutate!
- ❌ Mutating `self` inside `__add__` instead of returning a new object (`__iadd__` handles `+=`).

### 10. Key Points

- ✅ Dunders power Python's Data Model (`len`, `+`, `[]`, `for`, `with`).
- ✅ Always implement helpful `__repr__` on custom classes.
- ✅ `__getitem__` + `__len__` makes your class work with slicing & `for` loops.
- ✅ Never call `obj.__len__()` directly — call built-in `len(obj)`.

---

## Page 21 — Methods & Slots

*@property Encapsulation, @classmethod Factories, @staticmethod & __slots__ RAM*

> [!TIP]
> Expose plain attributes first — convert to @property later if validation is needed without breaking callers!

### 1. @property Getter & Setter

- Turn methods into attribute access (`u.age = -5` triggers setter validation cleanly!).

```python
class Account:
  def __init__(self, bal): self.balance = bal # calls setter!
  @property
  def balance(self): return self._bal
  @balance.setter
  def balance(self, v):
    if v < 0: raise ValueError('Negative!')
    self._bal = v
a = Account(100); a.balance += 50
print(a.balance)
```

**Output:**

```text
150
```

### 2. Read-Only & Deleter Properties

- Omit `@prop.setter` to make an attribute read-only!

```python
class Circle:
  def __init__(self, r): self.r = r
  @property
  def area(self): return round(3.14 * self.r**2, 2)
print(Circle(2).area)
```

**Output:**

```text
12.56
```

### 3. @classmethod (Alternative Constructors)

- Receives the class `cls` (not `self`) — works properly even when subclassed!

```python
class Date:
  def __init__(self, y, m, d): self.y, self.m, self.d = y, m, d
  @classmethod
  def from_str(cls, s):
    return cls(*map(int, s.split('-')))
d = Date.from_str('2026-12-12')
print(d.y, d.m, d.d)
```

**Output:**

```text
2026 12 12
```

### 4. @staticmethod (Namespaced Helper)

- Receives neither `self` nor `cls` — pure helper logically grouped inside the class.

```python
class Auth:
  @staticmethod
  def is_strong(pw): return len(pw) >= 8
print(Auth.is_strong('abc'), Auth.is_strong('secret123'))
```

**Output:**

```text
False True
```

### 5. 3 Method Types Compared

| Decorator | 1st Arg | Can Access... |
|---|---|---|
| (none) Instance | self | Instance + Class state |
| @classmethod | cls | Class state + factories |
| @staticmethod | None | Explicit args only |

### 6. __slots__ — Memory & Speed Boost

- Normal objects store attrs in a per-object `__dict__` hash table (~100+ bytes extra EACH!).
- `__slots__` allocates fixed C-struct slots — cuts memory **~50%–65%** across millions of objects & prevents accidental attribute typos!

```python
class Point:
  __slots__ = ('x', 'y')
  def __init__(self, x, y): self.x, self.y = x, y
p = Point(3, 4)
print(p.x, p.y, hasattr(p, '__dict__'))
```

**Output:**

```text
3 4 False
```

### 7. __slots__ Inheritance Caveat

> [!NOTE]
> Subclasses of a `__slots__` class ALSO need `__slots__ = (...)` (empty `()` if no new attrs), or Python silently re-adds `__dict__`!

### 8. Name Mangling (_ vs __)

- `_x`: internal convention (by consent). `__x`: mangled to `_ClassName__x` to avoid subclass collision.

```python
class A: __secret = 7
print(A._A__secret)
```

**Output:**

```text
7
```

### 9. Common OOP Method Mistakes

- ❌ Writing `self.bal = bal` inside `bal` setter → infinite `RecursionError`! Store in `_bal`!
- ❌ Using `@staticmethod` for factory constructors breaks inheritance (`cls(...)` fixes it!).

### 10. Key Points

- ✅ `@property` adds clean getter/setter validation without changing caller syntax.
- ✅ `@classmethod` builds subclass-friendly `from_...` factories.
- ✅ `@staticmethod` keeps pure utility checks cleanly inside the class.
- ✅ Use `__slots__` (or `@dataclass(slots=True)`) for high-volume models.

---

## Page 22 — MRO & Mixins

*Multiple Inheritance, Diamond Problem, C3 Linearization, super() & Mixins*

> [!TIP]
> Keep multiple inheritance clean using cooperative super() everywhere or focused stateless Mixins!

### 1. The Diamond Problem & MRO

```mermaid
flowchart TD
    A["A"] --> B["B(A)"]
    A --> C["C(A)"]
    B --> D["D(B, C)"]
    C --> D
```

- Python resolves ambiguous inheritance diamonds cleanly using **C3 Linearization** (`__mro__`).

### 2. Inspecting __mro__ Order

- Left-to-right depth-first search ensuring parents appear ONLY AFTER all their subclasses.

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
print([k.__name__ for k in D.__mro__])
```

**Output:**

```text
['D', 'B', 'C', 'A', 'object']
```

### 3. How super() Really Works!

- `super()` does NOT just mean "parent class" — it delegates to the NEXT class in the child's MRO!

```python
class A:
  def f(self): return 'A'
class B(A):
  def f(self): return 'B>' + super().f()
class C(A):
  def f(self): return 'C>' + super().f()
class D(B, C): pass
print(D().f())
```

**Output:**

```text
B>C>A
```

### 4. The Mixin Pattern (Clean Reuse)

- A **Mixin** is a small helper class adding a reusable capability (`JsonMixin`, `LogMixin`) — NOT meant to be instantiated standalone! Put mixins **to the LEFT** of the base class:

```python
import json
class JsonMixin:
  def to_json(self): return json.dumps(self.__dict__)
class BaseModel:
  def __init__(self, uid): self.id = uid
class User(JsonMixin, BaseModel): pass
print(User(42).to_json())
```

**Output:**

```text
{"id": 42}
```

### 5. Composition Over Inheritance

- ✅ Use **Inheritance** for strict *is-a* relationships (`Car` is a `Vehicle`).
- ✅ Use **Composition** (`has-a`: `Car` *has an* `Engine`) or **Mixins** to avoid fragile mega-hierarchies!

### 6. Cooperative __init__ with **kwargs

- In cooperative multiple inheritance, peel your own args and forward `**kwargs` cleanly via `super().__init__(**kwargs)`!

```python
class Named:
  def __init__(self, name, **kw):
    self.name = name; super().__init__(**kw)
class Aged:
  def __init__(self, age, **kw):
    self.age = age; super().__init__(**kw)
class Person(Named, Aged): pass
p = Person(name='Ali', age=25)
print(p.name, p.age)
```

**Output:**

```text
Ali 25
```

### 7. Inconsistent MRO TypeError

- If two bases contradict dependency order (`class X(A, B)` vs `class Y(B, A)`), C3 fails fast cleanly at class creation with `TypeError`!

```python
class X: pass
class Y(X): pass
try:
  class Bad(X, Y): pass
except TypeError as e:
  print('Caught:', 'MRO' in str(e))
```

**Output:**

```text
Caught: True
```

### 8. Class Creation Hook: __init_subclass__

- Simpler than metaclasses! Auto-registers every subclass cleanly when defined:

```python
class Plugin:
  reg = []
  def __init_subclass__(cls, **kw):
    super().__init_subclass__(**kw); Plugin.reg.append(cls.__name__)
class CsvPlugin(Plugin): pass
print(Plugin.reg)
```

**Output:**

```text
['CsvPlugin']
```

### 9. Inheritance Rules Checklist

| Check | Inspects |
|---|---|
| Cls.__mro__ / Cls.mro() | Exact lookup tuple/list |
| issubclass(Sub, Base) | Inheritance chain check |
| isinstance(obj, Base) | Runtime type check |

### 10. Common Inheritance Pitfalls

- ❌ Mixing `Base.__init__(self)` hardcalls with `super().__init__()` causes `A.__init__` to run TWICE in diamonds!
- ❌ Placing mixins to the RIGHT of a class whose methods block overriding.

### 11. Key Points

- ✅ Always use `super()` consistently across hierarchies — never hardcode `Parent.method(self)`.
- ✅ `super()` follows `type(self).__mro__`, not static parent!
- ✅ Put Mixins on the left (`class MyModel(JsonMixin, Model)`).
- ✅ Prefer **Composition** whenever hierarchies exceed 2–3 levels.

---

## Page 23 — ABC & Protocols

*Enforcing Contracts: Abstract Base Classes (Nominal) vs typing.Protocol (Structural)*

> [!TIP]
> Use ABC when sharing concrete base logic; use Protocol for flexible duck-typed interfaces without coupling!

### 1. Why Abstract Base Classes?

- Python has no `interface` keyword — `abc.ABC` defines required methods subclasses must implement.
- Cannot instantiate abstract classes directly!

```mermaid
flowchart TD
    P["Storage(ABC)"] --> C0["S3Storage"]
    P --> C1["LocalStorage"]
```

### 2. ABC & @abstractmethod Example

```python
from abc import ABC, abstractmethod
class Payment(ABC):
  @abstractmethod
  def pay(self, amt: float) -> str: ...
  def receipt(self, amt: float) -> str: return f'Paid {amt}'
class Card(Payment):
  def pay(self, amt: float) -> str: return self.receipt(amt)
print(Card().pay(49.5))
```

**Output:**

```text
Paid 49.5
```

### 3. Abstract Instantiation Error

- Forgetting even ONE abstract method blocks `SubClass()` with `TypeError` immediately!

```python
from abc import ABC, abstractmethod
class Shape(ABC):
  @abstractmethod
  def area(self): ...
try:
  Shape()
except TypeError as e: print(type(e).__name__)
```

**Output:**

```text
TypeError
```

### 4. Abstract Properties & Classmethods

- Place `@property`, `@classmethod`, or `@staticmethod` ABOVE `@abstractmethod`!

**Decorator Order:**

```python
class Plugin(ABC):
  @property
  @abstractmethod
  def name(self) -> str: ...
```

### 5. Calling Concrete Base Methods

- Unlike strict interfaces in old Java, an `@abstractmethod` in Python CAN have a body callable via `super()`!

**Shared Hook:**

```python
class Child(Base):
  def run(self):
    super().run() # executes abstract default
    print('Child work')
```

### 6. typing.Protocol (Duck Interfaces)

- **Structural Typing:** Any class with matching methods satisfies a `Protocol` — zero inheritance needed (great for third-party classes!).

```python
from typing import Protocol, runtime_checkable
@runtime_checkable
class Closer(Protocol):
  def close(self) -> str: ...
class Socket:
  def close(self) -> str: return 'Closed!'
print(isinstance(Socket(), Closer), Socket().close())
```

**Output:**

```text
True Closed!
```

### 7. collections.abc Built-in ABCs

- Always check standard library interfaces instead of `list`/`dict` directly:

| ABC | Covers |
|---|---|
| Sequence | list, tuple, str (len + []) |
| Mapping | dict, ChainMap (keys + []) |
| Iterable | Anything usable in for |
| Callable | Functions & __call__ objs |

### 8. ABC vs Protocol Comparison

| Feature | abc.ABC | typing.Protocol |
|---|---|---|
| Coupling | Must inherit (class X(MyABC)) | Zero coupling (duck typing) |
| Shared Default Code | Yes (concrete base methods) | Only stub signatures (...) |
| Runtime Enforcement | Blocks missing methods on new() | Static mypy + optional @runtime_checkable |
| Works on 3rd-party classes? | Requires ABC.register() | Automatically if methods match! |

### 9. Key Points

- ✅ Always put `@abstractmethod` innermost (closest to `def`).
- ✅ Use `Protocol` for clean decoupled APIs & easy unit-test fakes.
- ✅ Accept `Sequence` / `Mapping` / `Iterable` in library params!
- ✅ Use `collections.abc` rather than `isinstance(x, (list, tuple))`.

---

## Page 24 — Descriptors & Meta

*__get__ / __set__ / __set_name__, Custom Validators, __new__ & type()*

> [!TIP]
> 90% of metaclass needs are solved much more cleanly with class decorators or __init_subclass__!

### 1. What is a Descriptor?

- Any class defining `__get__`, `__set__`, or `__delete__`.
- Powering `@property`, `@classmethod`, `@staticmethod` & Django/SQLAlchemy ORM fields!

```mermaid
flowchart LR
    N0["obj.attr — Access"] --> N1["Descriptor — __get__()"]
    N1 --> N2["obj.attr = v — Calls __set__()"]
```

### 2. Reusable Validated Field Descriptor

- `__set_name__(owner, name)` automatically tells the descriptor which attribute name it lives under!

```python
class Positive:
  def __set_name__(self, owner, name): self.priv = '_' + name
  def __get__(self, obj, objtype=None):
    return self if obj is None else getattr(obj, self.priv)
  def __set__(self, obj, val):
    if val <= 0: raise ValueError('Must be > 0')
    setattr(obj, self.priv, val)
class Product:
  price = Positive()
  def __init__(self, p): self.price = p
print(Product(25).price)
```

**Output:**

```text
25
```

### 3. Data vs Non-Data Descriptors

| Kind | Defines | Lookup Priority |
|---|---|---|
| Data Descriptor | __get__ AND __set__/__del__ | Beats instance __dict__! |
| Non-Data Desc. | ONLY __get__ (methods) | Instance __dict__ shadows it |

### 4. How Functions Are Methods!

- Every plain Python function implements `__get__`, binding `self` lazily when accessed on an instance!

```python
class A:
  def f(self): return 'hi'
a = A()
print(hasattr(A.f, '__get__'), a.f.__self__ is a)
```

**Output:**

```text
True True
```

### 5. __new__() vs __init__()

- `__new__(cls)` **allocates** & returns the new object (immutable subclasses like `str`/`tuple` MUST override `__new__`).
- `__init__(self)` initializes it AFTER creation.

```python
class UpperStr(str):
  def __new__(cls, s): return super().__new__(cls, s.upper())
print(UpperStr('hello'))
```

**Output:**

```text
HELLO
```

### 6. Classes Are Objects of type!

- `type(name, bases, namespace)` dynamically constructs classes at runtime!

```python
Greeter = type('Greeter', (), {'say': lambda self: 'Hi!'})
print(Greeter().say(), type(Greeter).__name__)
```

**Output:**

```text
Hi! type
```

### 7. Custom Metaclass Basics

- A **metaclass** subclasses `type` and intercepts `class Foo:` creation via `__new__`!

```python
class ForceDoc(type):
  def __new__(mcs, name, bases, ns):
    ns.setdefault('version', 1)
    return super().__new__(mcs, name, bases, ns)
class App(metaclass=ForceDoc): pass
print(App.version)
```

**Output:**

```text
1
```

### 8. Simpler Alternatives to Metaclasses

- ✅ **Class Decorator `@deco`** — transform class dict right after build.
- ✅ **`__init_subclass__`** — register/validate children cleanly (zero metaclass conflicts!).
- ✅ **Descriptor + `__set_name__`** — validate attributes declaratively.

### 9. Attribute Lookup Priority Order

1. Data descriptors on class (`__get__` + `__set__`)
2. Instance dictionary `obj.__dict__`
3. Non-data descriptors & class attributes
4. `__getattr__()` fallback if still missing

### 10. Common Traps

- ❌ Storing per-instance values on `self.val` INSIDE the descriptor class itself (shared across ALL instances!) — store on `obj` (`getattr/setattr`)!
- ❌ Reaching for a custom metaclass when `__init_subclass__` solves it in 3 lines.

### 11. Key Points

- ✅ Descriptors encapsulate reusable attribute validation logic across models.
- ✅ Implement `__new__` only for singletons or immutable subclasses (`int`, `str`).
- ✅ `type` is the default metaclass constructing every Python class.
- ✅ Prefer `__init_subclass__` & class decorators over custom metaclasses.

---

## Page 25 — Design Patterns

*Pythonic Singleton, Factory, Strategy, Observer, Adapter & Builder*

> [!TIP]
> Because Python functions & modules are first-class objects, many OOP boilerplate patterns shrink cleanly!

### 1. 1. Singleton (Module / __new__)

- **Best Python Singleton:** Just put shared config in a `config.py` module (Python imports modules ONCE in `sys.modules`)!

```python
class DB:
  _inst = None
  def __new__(cls):
    if cls._inst is None: cls._inst = super().__new__(cls)
    return cls._inst
print(DB() is DB())
```

**Output:**

```text
True
```

### 2. 2. Factory Pattern (Registry Dispatch)

- Create objects by name/type without long `if/elif` chains in callers.

```python
class JsonFmt: pass
class CsvFmt: pass
def make_fmt(kind):
  reg = {'json': JsonFmt, 'csv': CsvFmt}
  return reg[kind]()
print(type(make_fmt('csv')).__name__)
```

**Output:**

```text
CsvFmt
```

### 3. 3. Strategy (Pass Functions!)

- No need for wrapper Strategy classes — pass interchangeable functions directly!

```python
flat10 = lambda p: p - 10
pct20  = lambda p: p * 0.8
def checkout(p, disc): return disc(p)
print(checkout(100, flat10), checkout(100, pct20))
```

**Output:**

```text
90 80.0
```

### 4. 4. Observer / Pub–Sub Pattern

- Decouple events from listeners (email, analytics, webhooks subscribe dynamically!).

```python
class EventBus:
  def __init__(self): self.subs = {}
  def on(self, evt, fn): self.subs.setdefault(evt, []).append(fn)
  def emit(self, evt, data):
    for fn in self.subs.get(evt, []): fn(data)
bus = EventBus(); bus.on('paid', lambda x: print('Email', x))
bus.emit('paid', '#42')
```

**Output:**

```text
Email #42
```

### 5. 5. Adapter Pattern

- Wrap incompatible 3rd-party APIs cleanly into your expected `Protocol` interface.

```python
class OldApi:
  def send_xml(self): return '<ok/>'
class ApiAdapter:
  def __init__(self, old): self.old = old
  def fetch(self): return {'raw': self.old.send_xml()}
print(ApiAdapter(OldApi()).fetch()['raw'])
```

**Output:**

```text
<ok/>
```

### 6. 6. Builder / Fluent Method Chaining

```python
class Query:
  def __init__(self): self.parts = []
  def select(self, c): self.parts.append(f'SELECT {c}'); return self
  def table(self, t): self.parts.append(f'FROM {t}'); return self
  def build(self): return ' '.join(self.parts)
q = Query().select('*').table('users')
print(q.build())
```

**Output:**

```text
SELECT * FROM users
```

### 7. 7. Decorator & Context Patterns

- Python natively replaces GOF Wrapper/Template/Resource patterns via **Decorators (`@wrap`)**, **Context Managers (`with`)**, and **Generators (`yield`)**!

### 8. Dependency Injection (Clean Testability)

- Pass dependencies (DB, mailer, clock) into `__init__` instead of instantiating globals inside methods!

**Clean DI:**

```python
class OrderSvc:
  def __init__(self, db, mailer): ...
```

### 9. Pattern Mapping Table

| GOF Pattern | Pythonic Implementation |
|---|---|
| Singleton | Module-level instance (or cached factory) |
| Strategy / Command | First-class functions / Callables |
| Iterator | Generator functions (yield) |
| Decorator | @functools.wraps function wrapper |
| Factory | Dict mapping keys -> classes / functions |

### 10. Key Points

- ✅ Keep code simple first — don't force Java patterns onto Python!
- ✅ Leverage functions for Strategy, modules for Singleton, `yield` for Iterator.
- ✅ Use Dependency Injection + `Protocol` to keep classes trivial to test.

---

## Page 26 — GIL & Concurrency

*Global Interpreter Lock, I/O vs CPU Workloads & Choosing the Right Model*

> [!TIP]
> I/O-bound (APIs, DBs) -> asyncio or threads; CPU-bound (math, ML, compression) -> multiprocessing!

### 1. What is the GIL?

- **Global Interpreter Lock:** A mutex in CPython letting only 1 thread execute Python bytecode at a time.
- Protects CPython's reference counting from corrupting memory!

```mermaid
flowchart LR
    N0["Thread 1 — Holds GIL"] --> N1["I/O Wait — Releases GIL"]
    N1 --> N2["Thread 2 — Acquires GIL"]
```

### 2. I/O-Bound vs CPU-Bound

| Workload Type | Bottleneck | GIL Impact | Best Tool |
|---|---|---|---|
| I/O-Bound (HTTP, DB, Disk) | Waiting on network/disk | Released during I/O waits! | asyncio / ThreadPoolExecutor |
| CPU-Bound (Loops, Crypto, Parse) | Raw CPU core crunching | Blocks multi-thread speedup! | ProcessPoolExecutor / Cython |
| Mixed NumPy / C-Ext | C/Rust library math | NumPy releases GIL inside C! | Threads OR ProcessPool |

### 3. Concurrency vs Parallelism

- ✅ **Concurrency:** Dealing with many tasks at once by interleaving (e.g., `asyncio`, `threading`).
- ✅ **Parallelism:** Executing multiple computations simultaneously on multiple CPU cores (`multiprocessing`).

### 4. 4 Python Models Compared

| Model | Memory Model | Switch Trigger | Max Scale |
|---|---|---|---|
| threading | Shared memory (needs Locks) | OS preemptive (~5ms) | Hundreds of threads |
| asyncio | Single thread (no Locks needed*) | Cooperative at await | 10,000+ sockets! |
| multiprocessing | Isolated process per CPU | OS multi-core scheduler | = CPU core count |
| Sub-interpreters (3.12+) | Per-interpreter GIL / queues | Experimental / 3.14 stdlib | Core-scaling future |

### 5. Checking Your CPU Cores

```python
import os
cores = os.cpu_count() or 1
print('CPU cores >= 1:', cores >= 1)
```

**Output:**

```text
CPU cores >= 1: True
```

### 6. Python 3.13+ Free-Threading (No-GIL)

- PEP 703 introduces optional **free-threaded Python** (`python3.13t` / `3.14t`) disabling the GIL (`PYTHON_GIL=0`) so CPU threads scale across cores!

**Check Active GIL Mode:**

```python
import sys
# Returns True if GIL active (3.13+):
has_gil = getattr(sys, '_is_gil_enabled', lambda: True)()
```

### 7. Decision Flowchart

1. CPU heavy pure Python? → **`ProcessPoolExecutor`**
2. Async libs (`httpx`, FastAPI, 1000+ sockets)? → **`asyncio`**
3. Blocking sync libs (`requests`, legacy SDK)? → **`ThreadPoolExecutor`**

### 8. Even Without GIL: Sync Still Matters!

> [!NOTE]
> Even with free-threading OR `asyncio`, shared mutable state can suffer race conditions — prefer queues or isolated messages!

### 9. Common GIL Myths

- ❌ Myth: "Threads in Python are useless." False! For HTTP/DB I/O, CPython releases the GIL so threads run I/O concurrently!
- ❌ Myth: "asyncio uses multiple CPU cores." False! Single-threaded event loop — blocking CPU freezes everything!

### 10. Key Points

- ✅ The GIL serializes Python bytecode execution within 1 process.
- ✅ Network & file I/O release the GIL automatically.
- ✅ Use `asyncio` or threads for I/O; processes for CPU work.
- ✅ NumPy, Pillow & Polars release the GIL in compiled C/Rust code.

---

## Page 27 — Multithreading

*Thread, join(), Daemon Threads, Race Conditions, Lock & queue.Queue*

> [!TIP]
> Always acquire threading.Lock() with a `with lock:` statement so exceptions never leave a lock stuck forever!

### 1. Creating & Joining Threads

- Pass target function & args to `threading.Thread`; call `.start()` then `.join()` to wait completion.

```python
import threading
res = []
def work(n): res.append(n * 2)
t = threading.Thread(target=work, args=(21,))
t.start(); t.join()
print(res)
```

**Output:**

```text
[42]
```

### 2. Daemon Threads (Background Workers)

- `daemon=True` auto-kills background threads when the main program exits (don't use for DB writes!).

**Background Heartbeat:**

```python
t = threading.Thread(target=monitor, daemon=True)
t.start()
```

### 3. Shared State Race Conditions

- `counter += 1` compiles to **load + add + store** — OS thread switches mid-step can overwrite counts!

```mermaid
flowchart LR
    N0["T1 reads 0"] --> N1["T2 reads 0"]
    N1 --> N2["T1 sets 1"]
    N2 --> N3["T2 sets 1 (Lost!)"]
```

### 4. Fixing Races with Lock & with lock:

- Only one thread enters a `with lock:` critical section at a time!

```python
import threading
count = 0; lock = threading.Lock()
def bump():
  global count
  for _ in range(1000):
    with lock: count += 1
ts = [threading.Thread(target=bump) for _ in range(4)]
for t in ts: t.start()
for t in ts: t.join()
print(count)
```

**Output:**

```text
4000
```

### 5. RLock, Semaphore & Event

| Primitive | Use Case |
|---|---|
| Lock | Basic mutual exclusion |
| RLock | Reentrant (same thread locks >1x) |
| Semaphore(k) | Limit max k concurrent connections |
| Event | Signal threads (.set() / .wait()) |

### 6. Thread-Safe Producer–Consumer Queue

- `queue.Queue` is lock-safe internally — safest architecture vs sharing raw dicts!

```python
import queue, threading
q = queue.Queue(); out = []
def worker():
  while (item := q.get()) is not None:
    out.append(item.upper()); q.task_done()
  q.task_done()
t = threading.Thread(target=worker); t.start()
q.put('a'); q.put('b'); q.put(None); q.join(); t.join()
print(out)
```

**Output:**

```text
['A', 'B']
```

### 7. Thread-Local Storage (local())

- `threading.local()` gives every thread its OWN isolated attributes (like per-thread DB connections!).

**Per-Thread Safe:**

```python
ctx = threading.local()
ctx.user_id = 42
```

### 8. Preventing Deadlocks

- ✅ Always acquire multiple locks in the **exact same global order**.
- ✅ Keep `with lock:` blocks as tiny as possible.
- ✅ Pass `timeout=2.0` to `lock.acquire()` when risky.

### 9. Common Threading Mistakes

- ❌ Passing `target=fn()` WITH parentheses runs `fn()` synchronously on main thread instead of spawning thread!
- ❌ Calling `lock.acquire()` manually without `with` / `try-finally` deadlocks on errors!

### 10. Key Points

- ✅ Great for concurrent **I/O tasks** (`requests`, files, sockets).
- ✅ Protect all shared mutable writes with `with lock:`.
- ✅ Prefer `queue.Queue` to coordinate workers cleanly.
- ✅ Prefer `ThreadPoolExecutor` (Page 29) for modern code!

---

## Page 28 — Multiprocessing

*True CPU-Core Parallelism, Process Pool, Pipes/Queues & Windows Guards*

> [!TIP]
> ALWAYS guard entry points with `if __name__ == '__main__':` so Windows/macOS child workers don't spawn recursively!

### 1. True Multi-Core Execution

- Spawns separate OS processes — each gets its OWN Python interpreter, memory & GIL!

```mermaid
flowchart TD
    P["Main Process"] --> C0["Worker 1 (GIL 1)"]
    P --> C1["Worker 2 (GIL 2)"]
```

### 2. Process Start & Windows Main Guard

- On Windows/macOS (`spawn` start method), child processes re-import your script! Missing `if __name__ == '__main__':` causes a crash/fork-bomb!

**Safe Worker Pattern:**

```python
from multiprocessing import Process
def heavy(n): print(f'Square {n*n}')

if __name__ == '__main__':
  p = Process(target=heavy, args=(12,))
  p.start(); p.join()
```

### 3. Parallel Mapping with Pool

- Distribute a list of CPU inputs across worker processes cleanly:

**Pool.map & Starmap:**

```python
from multiprocessing import Pool
def sq(x): return x * x
if __name__ == '__main__':
  with Pool(processes=4) as pool:
    res = pool.map(sq, [1, 2, 3, 4])
```

### 4. Sharing Data: Queue & Pipe

- Processes DO NOT share globals/variables — communicate via **IPC** (`Queue` or `Pipe`)!

**Passing Result Back:**

```python
from multiprocessing import Process, Queue
def work(q): q.put({'status': 'done'})
if __name__ == '__main__':
  q = Queue(); p = Process(target=work, args=(q,))
  p.start(); p.join(); print(q.get())
```

### 5. Shared Memory (Value / SharedMemory)

- `multiprocessing.Value`/`Array` or `shared_memory.SharedMemory` avoids pickling overhead for large binary buffers.

**Fast C-Type Shared Counter:**

```python
from multiprocessing import Value
num = Value('i', 0) # 'i'=int, 'd'=double
```

### 6. Start Methods: fork vs spawn

| Method | Default OS | Speed / Safety |
|---|---|---|
| spawn | Windows / macOS | Fresh clean start (safe; needs __main__) |
| fork | Linux (< 3.14) | Fast copy-on-write (unsafe with threads!) |
| forkserver | Linux 3.14 default | Clean pre-forked safe server |

### 7. Pickling Constraint (Top-Level Only!)

- Data & worker functions sent across processes MUST be **pickleable**:

- ❌ `lambda` functions, closures & nested local `def` fail with `PicklingError`!
- ❌ Define workers at top-level module scope!

### 8. Chunksize Optimization

- For 1,000,000 tiny items, `pool.map(fn, items, chunksize=5000)` batches IPC calls cleanly for **10x faster throughput**!

### 9. Threads vs Processes Quick Pick

| Metric | Thread | Process |
|---|---|---|
| Startup Cost | ~micros (Tiny) | ~50ms+ (Heavier) |
| RAM Per Worker | Shared + small stack | Isolated full Python RAM |
| Bypasses GIL? | No (I/O only) | Yes (True multi-core!) |

### 10. Common Mistakes

- ❌ Missing `if __name__ == '__main__':` guard on Windows/macOS.
- ❌ Mutating a global list in a worker and wondering why main process sees `[]`.
- ❌ Using `multiprocessing` for fast trivial math (IPC startup > compute time!).

### 11. Key Points

- ✅ True multi-core CPU parallelism bypassing the GIL.
- ✅ Always guard spawn entrypoints with `if __name__ == '__main__':`.
- ✅ Keep worker functions at top-level (avoid `lambda`).
- ✅ In new code, prefer `ProcessPoolExecutor` over raw `Pool`.

---

## Page 29 — concurrent.futures

*Unified ThreadPoolExecutor, ProcessPoolExecutor, Future & as_completed()*

> [!TIP]
> concurrent.futures lets you swap ThreadPoolExecutor <-> ProcessPoolExecutor in ONE line of code!

### 1. Why concurrent.futures?

- High-level standard library API unifying thread pools and process pools cleanly inside a `with` context manager.
- Propagates worker exceptions back to the main thread cleanly!

```mermaid
flowchart LR
    N0["pool.submit(fn)"] --> N1["Future — Object"]
    N1 --> N2["Pool Runs — Workers"]
    N2 --> N3[".result() — Or Exception"]
```

### 2. ThreadPoolExecutor.map() (Ordered)

- `executor.map()` preserves **input order** cleanly.

```python
from concurrent.futures import ThreadPoolExecutor
def sq(x): return x * x
with ThreadPoolExecutor(max_workers=4) as ex:
  res = list(ex.map(sq, [1, 2, 3, 4]))
print(res)
```

**Output:**

```text
[1, 4, 9, 16]
```

### 3. submit() & Future Objects

- `submit()` schedules 1 task immediately and returns a `Future` handle.

```python
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor() as ex:
  fut = ex.submit(pow, 2, 10)
  print(fut.done(), fut.result(timeout=2))
```

**Output:**

```text
True 1024
```

### 4. Streaming Fastest First: as_completed()

- `as_completed(futures)` yields each `Future` the moment it finishes (ideal when tasks have uneven network latency!).

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
def task(n): return n * 10
with ThreadPoolExecutor(3) as ex:
  futs = {ex.submit(task, i): i for i in [1, 2, 3]}
  got = sorted(f.result() for f in as_completed(futs))
print(got)
```

**Output:**

```text
[10, 20, 30]
```

### 5. Handling Worker Exceptions Cleanly

- Worker errors aren't lost! Calling `fut.result()` re-raises any worker exception right where you handle it:

```python
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor() as ex:
  fut = ex.submit(lambda: 1 / 0)
  try: fut.result()
  except ZeroDivisionError: print('Caught safely!')
```

**Output:**

```text
Caught safely!
```

### 6. ProcessPoolExecutor for CPU Tasks

- Identical `.submit()` / `.map()` / `as_completed()` API — just swap executor class + keep `if __name__ == '__main__':`!

**CPU-Bound Pool:**

```python
from concurrent.futures import ProcessPoolExecutor
def crunch(n): return sum(range(n))
if __name__ == '__main__':
  with ProcessPoolExecutor() as ex:
    totals = list(ex.map(crunch, [10**6, 10**6]))
```

### 7. map() vs submit() + as_completed()

| Method | Returns | Order |
|---|---|---|
| ex.map(fn, items) | Results iterator | Strictly input order |
| ex.submit(fn, *a) | Single Future | Custom per task |
| as_completed(futs) | Finished Futures | Fastest-first order! |
| wait(futs, FIRST_EXCEPTION) | (done, pending) | Fine barrier control |

### 8. Pool Sizing Best Practices

- ✅ **CPU (`ProcessPool`):** Default (`os.cpu_count()`).
- ✅ **I/O (`ThreadPool`):** Typically `min(32, cores * 5)` (or set explicit cap matching DB connection limit!).

### 9. Context Manager Auto-Shutdown

- Leaving `with ThreadPoolExecutor() as ex:` automatically waits (`shutdown(wait=True)`) for all pending tasks before continuing!

### 10. Common Futures Mistakes

- ❌ Submitting a task that calls `.result()` on another task inside the SAME tiny pool → **pool starvation deadlock**!
- ❌ Silent swallowed errors if you use `.submit()` and NEVER inspect `fut.result()` or `fut.exception()`.

### 11. Key Points

- ✅ Always wrap executors in a `with` statement for safe cleanup.
- ✅ Use `as_completed()` to process streaming I/O responses early.
- ✅ Attach metadata via dict mapping `{ex.submit(...): item_id}`.
- ✅ Check `fut.result()` inside `try/except` to catch worker failures.

---

## Page 30 — asyncio Mastery

*Event Loop, async/await Coroutines, gather(), TaskGroup & Concurrency Control*

> [!TIP]
> NEVER call blocking time.sleep() or requests.get() inside an async def coroutine — use asyncio.sleep() & httpx!

### 1. How the Event Loop Works

- One thread runs an **Event Loop** switching tasks cooperatively whenever a coroutine hits `await`!
- Scales cleanly to thousands of concurrent network connections.

```mermaid
flowchart LR
    N0["Task 1 — await I/O"] --> N1["Loop Runs — Task 2"]
    N1 --> N2["Task 1 I/O — Ready!"]
    N2 --> N3["Resume — Task 1"]
```

### 2. Coroutines: async def & asyncio.run()

- Calling `async def` returns a coroutine object; run it via `asyncio.run()`.

```python
import asyncio
async def fetch(n):
  await asyncio.sleep(0.01)
  return f'data-{n}'
print(asyncio.run(fetch(1)))
```

**Output:**

```text
data-1
```

### 3. Sequential await vs Concurrent Tasks

- Bare `await a(); await b()` runs **sequentially**!
- Use `gather()`, `TaskGroup`, or `create_task()` to run **concurrently**!

```python
import asyncio
async def job(x):
  await asyncio.sleep(0.01); return x * 10
async def main():
  return await asyncio.gather(job(1), job(2), job(3))
print(asyncio.run(main()))
```

**Output:**

```text
[10, 20, 30]
```

### 4. Modern Structured Concurrency: TaskGroup [3.11+]

- **Preferred over `gather()`:** Auto-cancels sibling tasks cleanly on error and wraps exceptions cleanly in an `ExceptionGroup`!

```python
import asyncio
async def work(n): await asyncio.sleep(0.01); return n + 100
async def main():
  async with asyncio.TaskGroup() as tg:
    t1 = tg.create_task(work(1))
    t2 = tg.create_task(work(2))
  return [t1.result(), t2.result()]
print(asyncio.run(main()))
```

**Output:**

```text
[101, 102]
```

### 5. Timeouts & Rate Limiting (Semaphore)

**Bounded Concurrency + Timeout:**

```python
sem = asyncio.Semaphore(10)
async def safe_get(url):
  async with sem:
    async with asyncio.timeout(5):
      return await client.get(url)
```

### 6. Running Blocking Sync Code Safely (to_thread)

- Offload unavoidable blocking file/SDK calls cleanly via `asyncio.to_thread()` (3.9+) so the loop stays responsive!

```python
import asyncio
def slow_sync(x): return x + 5
async def main():
  return await asyncio.to_thread(slow_sync, 10)
print(asyncio.run(main()))
```

**Output:**

```text
15
```

### 7. async for & async with Constructs

**Async Streams & Sessions:**

```python
async with httpx.AsyncClient() as client:
  async for line in stream.aiter_lines():
    process(line)
```

### 8. Blocking vs Async Library Pairs

| Task | Blocking (Avoid) | Async Alternative |
|---|---|---|
| Sleep | time.sleep(1) | await asyncio.sleep(1) |
| HTTP Client | requests | httpx / aiohttp |
| PostgreSQL / MySQL | psycopg2 | asyncpg / aiomysql |
| Files | open() | aiofiles / asyncio.to_thread |

### 9. Streaming First-Finished: as_completed

**React as Tasks Complete:**

```python
for coro in asyncio.as_completed(tasks):
  res = await coro
```

### 10. Common asyncio Mistakes

- ❌ Forgetting `await` before calling an `async def` → `RuntimeWarning: coroutine was never awaited`!
- ❌ Calling `asyncio.run()` inside an already-running loop (FastAPI/Jupyter) raises `RuntimeError` — just `await` directly!
- ❌ Hammering APIs with `gather(*10000)` without a `Semaphore` triggers rate-limit bans!

### 11. Key Points

- ✅ Always use `await` on coroutines & non-blocking async I/O drivers.
- ✅ Prefer `asyncio.TaskGroup()` (3.11+) for structured safe error handling.
- ✅ Protect APIs/DBs with `asyncio.Semaphore(N)` & `asyncio.timeout(sec)`.
- ✅ Bridge sync blocking functions using `await asyncio.to_thread(...)`.

---

## Page 31 — pathlib & shutil

*Object-Oriented Filesystem Paths, Globbing, Reading/Writing & File Operations*

> [!TIP]
> Replace messy os.path.join() strings with pathlib.Path — use the clean / operator across all OSes!

### 1. Creating & Joining Path Objects

- `/` operator joins folders cleanly on Windows (`\`) AND Linux/macOS (`/`).

```python
from pathlib import Path
p = Path('data') / '2026' / 'report.csv'
print(p.name, p.stem, p.suffix, p.parent)
```

**Output:**

```text
report.csv report .csv data\2026
```

### 2. Useful Path Properties & Checks

| Member | Returns / Does |
|---|---|
| Path.cwd() / Path.home() | Current dir / user home dir |
| Path(__file__).resolve() | Absolute path of current script |
| p.exists() / p.is_file() | Boolean existence & type check |
| p.with_suffix('.json') | New Path with swapped extension |
| p.mkdir(parents=True, exist_ok=True) | Safe nested folder creation |

### 3. One-Line Text & Binary I/O

- No manual `with open(...)` needed for small/medium files!

**Read & Write UTF-8:**

```python
p = Path('notes.txt')
p.write_text('Hello Path!', encoding='utf-8')
txt = p.read_text(encoding='utf-8')
```

### 4. Iterating & Recursive Globbing

- `p.iterdir()` lists children; `.glob('*.py')` searches folder; `.rglob('*.py')` searches **recursively**!

**Find All Python Files:**

```python
src = Path('src')
py_files = list(src.rglob('*.py'))
for f in src.iterdir():
  if f.is_file(): print(f.name)
```

### 5. shutil — High-Level File & Folder Ops

| Function | Action |
|---|---|
| shutil.copy2(src, dst) | Copy file preserving metadata/timestamps |
| shutil.copytree(src, dst, dirs_exist_ok=True) | Recursively copy entire directory |
| shutil.move(src, dst) | Move or rename file/directory across disks |
| shutil.rmtree(folder) | Delete non-empty folder recursively! (careful!) |
| shutil.make_archive('bak', 'zip', 'src/') | Create .zip / .tar.gz archive cleanly |
| shutil.which('python') | Find executable path in system PATH |

### 6. Temporary Files & Folders (tempfile)

- Auto-deletes temporary test folders even on crashes!

```python
from pathlib import Path
import tempfile
with tempfile.TemporaryDirectory() as tmp:
  f = Path(tmp) / 't.txt'; f.write_text('ok')
  print(f.exists(), f.read_text())
```

**Output:**

```text
True ok
```

### 7. Safely Unlinking & Renaming

**Delete & Rename Cleanly:**

```python
Path('old.log').unlink(missing_ok=True) # No FileNotFound!
Path('draft.txt').rename('final.txt')
```

### 8. Atomic Safe File Write Pattern

- Write to a temp file beside target, then `tmp.replace(dst)` (atomic OS rename prevents half-written corrupt configs!).

### 9. Relative Path Normalization

```python
from pathlib import Path
print(Path('a/b/c').relative_to('a').as_posix())
```

**Output:**

```text
b/c
```

### 10. Common Path Pitfalls

- ❌ Building paths via `'dir/' + name` breaks cross-platform & invites traversal.
- ❌ Passing `Path` to older C tools without `str(p)` (modern stdlib `open`/`subprocess` accept `Path` natively!).

### 11. Key Points

- ✅ Use `Path(__file__).resolve().parent` to anchor project-relative files.
- ✅ `p.mkdir(parents=True, exist_ok=True)` safely ensures folders exist.
- ✅ Use `.rglob('*.ext')` for clean recursive searches.
- ✅ Use `tempfile` + `unlink(missing_ok=True)` for scratch files.

---

## Page 32 — subprocess & OS

*Running External Commands Safely, Capturing Output, Timeouts & os.environ*

> [!TIP]
> ALWAYS pass command arguments as a list ['git', 'status'] with shell=False to stop shell injection!

### 1. Modern subprocess.run() Pattern

- Replaces legacy unsafe `os.system()` and `os.popen()` completely!

```python
import subprocess, sys
res = subprocess.run(
  [sys.executable, '-c', 'print("Sub OK")'],
  capture_output=True, text=True, check=True, timeout=5
)
print(res.returncode, res.stdout.strip())
```

**Output:**

```text
0 Sub OK
```

### 2. Key subprocess.run() Flags

| Parameter | Effect |
|---|---|
| capture_output=True | Captures stdout & stderr cleanly |
| text=True | Decodes bytes to str automatically |
| check=True | Raises CalledProcessError if rc!=0 |
| timeout=10 | Kills hung process cleanly |
| cwd='/path' | Runs inside target directory |

### 3. Handling Command Failures Gracefully

```python
import subprocess, sys
try:
  subprocess.run([sys.executable, '-c', 'import sys; sys.exit(2)'],
    check=True, capture_output=True, text=True)
except subprocess.CalledProcessError as e:
  print('Failed code:', e.returncode)
```

**Output:**

```text
Failed code: 2
```

### 4. Security: NEVER shell=True with User Input

- ❌ `subprocess.run(f'ping {host}', shell=True)` allows `host = '8.8.8.8 && rm -rf /'` command injection!!

- ✅ Pass `['ping', '-c', '1', host]` (`shell=False` default) — spaces & metacharacters cannot execute!

### 5. Streaming Live Output (Popen)

- `subprocess.run()` waits until exit; use `Popen` to stream long build logs line-by-line:

**Stream Live:**

```python
with subprocess.Popen(['pytest'], stdout=subprocess.PIPE, text=True) as p:
  for line in p.stdout: print(line, end='')
```

### 6. Reading & Passing Env Vars (os.environ)

```python
import os
os.environ['APP_ENV'] = 'staging'
print(os.getenv('APP_ENV'), os.getenv('MISSING', 'def'))
```

**Output:**

```text
staging def
```

**Inject Env to Child Only:**

```python
env = os.environ | {'DEBUG': '1'}
subprocess.run(['python', 'app.py'], env=env)
```

### 7. OS & Platform Inspection

```python
import platform, sys
print(sys.version_info[:2], bool(platform.system()))
```

**Output:**

```text
(3, 14) True
```

| Helper | Info Returned |
|---|---|
| sys.platform | 'win32', 'linux', 'darwin' |
| platform.system() | 'Windows', 'Linux', 'Darwin' |
| platform.machine() | 'AMD64', 'x86_64', 'arm64' |

### 8. Piping Text into stdin

**Send Input String:**

```python
res = subprocess.run(
  ['grep', 'err'], input='ok\nerr 42\n', text=True, capture_output=True
)
```

### 9. Graceful Exit Signals (sys.exit)

- Return `0` on success, `1+` non-zero on error; check `sys.executable` to call the SAME virtual-env Python!

### 10. Common subprocess Mistakes

- ❌ Running `'python ...'` instead of `[sys.executable, ...]` can invoke the WRONG Python outside your venv!
- ❌ Setting BOTH `capture_output=True` and `stdout=...` raises `ValueError`.
- ❌ Forgetting `timeout` leaves broken scripts hanging forever.

### 11. Key Points

- ✅ Default to `subprocess.run([...], capture_output=True, text=True, check=True)`.
- ✅ Invoke child Python scripts via `[sys.executable, ...]`.
- ✅ Avoid `shell=True`; handle `TimeoutExpired` & `CalledProcessError`.
- ✅ Read config via `os.getenv('KEY', default)`.

---

## Page 33 — CLI Tools (argparse)

*Positional & Optional Flags, Choices, Subcommands, Exit Codes & Typer*

> [!TIP]
> Use sys.argv only for trivial 1-arg scripts — use argparse (stdlib) or Typer for real CLIs!

### 1. Basic argparse Script Structure

```python
import argparse
p = argparse.ArgumentParser(description='Resize tool')
p.add_argument('src', help='Input path')
p.add_argument('-w', '--width', type=int, default=800)
p.add_argument('-v', '--verbose', action='store_true')
args = p.parse_args(['photo.jpg', '-w', '1024', '-v'])
print(args.src, args.width, args.verbose)
```

**Output:**

```text
photo.jpg 1024 True
```

### 2. Positional vs Optional Flags

| Flag Style | Behavior |
|---|---|
| 'filename' | Required positional argument |
| '-o', '--out' | Optional named option |
| action='store_true' | Boolean flag (True if present) |
| nargs='+' | Collects 1 or more args into list |
| choices=['a','b'] | Auto-validates allowed values |

### 3. Validation, Types & Choices

- `argparse` auto-prints clean `--help` usage and exits with code `2` on invalid input!

**Strict Choices:**

```python
p.add_argument('--fmt', choices=['json', 'csv'], default='json')
p.add_argument('--count', type=int, required=True)
```

### 4. Subcommands (git commit Style)

```python
import argparse
p = argparse.ArgumentParser()
sub = p.add_subparsers(dest='cmd', required=True)
init = sub.add_parser('init'); init.add_argument('name')
run  = sub.add_parser('run'); run.add_argument('--port', type=int, default=8000)
a = p.parse_args(['run', '--port', '9000'])
print(a.cmd, a.port)
```

**Output:**

```text
run 9000
```

### 5. Proper CLI Entry Point & Exit Codes

**Clean main() Returning Exit Int:**

```python
import sys
def main() -> int:
  # return 0 success, 1 failure
  return 0
if __name__ == '__main__':
  sys.exit(main())
```

### 6. Modern Alternative: Typer (Type Hints!)

- Third-party `pip install typer` builds rich colorful CLIs right from Python type hints:

**Typer Example:**

```python
import typer
def hello(name: str, formal: bool = False):
  print(f'Hello {name}')
if __name__ == '__main__': typer.run(hello)
```

### 7. pyproject.toml CLI Command Entry

- Register your CLI globally when installed (`pip install .`)!

**pyproject.toml:**

```toml
[project.scripts]
mytool = "mypkg.cli:main"
```

### 8. stdout vs stderr Convention

- ✅ Print actual data (JSON/CSV) to `sys.stdout` so Unix pipes (`|`) work cleanly.
- ✅ Print errors/progress to `sys.stderr` (`print('Err!', file=sys.stderr)`).

### 9. Common CLI Mistakes

- ❌ Mixing `print('Loading...')` into `stdout` corrupts JSON piped output!
- ❌ Parsing `sys.argv[1]` manually breaks `--help`, flags order & edge cases.

### 10. Key Points

- ✅ Always include `description=` & `help=` for instant `--help` docs.
- ✅ Use `action='store_true'` for boolean switches (`-v`).
- ✅ Use `add_subparsers()` for multi-command CLIs.
- ✅ Return exit code `0` on success, non-zero on error.

---

## Page 34 — Logging Mastery

*Log Levels, Module Loggers, Formatters, Rotating Files & Exception Traces*

> [!TIP]
> Always log using `logging.getLogger(__name__)` and `%s` placeholders — never bare `print()` in production!

### 1. Why logging Beats print()

- ✅ Built-in timestamps, severity levels, module names & thread/file destinations.
- ✅ Toggle verbosity cleanly in production without deleting code!

```mermaid
flowchart LR
    N0["Logger — __name__"] --> N1["Level Filter — INFO+"]
    N1 --> N2["Formatter — Time+Msg"]
    N2 --> N3["Handler — Console/File"]
```

### 2. The 5 Standard Log Levels

| Level | Num | When to Use |
|---|---|---|
| DEBUG | 10 | Fine diagnostic trace variables |
| INFO | 20 | Normal app milestones (started, saved) |
| WARNING | 30 | Unexpected yet recoverable event (default!) |
| ERROR | 40 | Failed operation (DB timeout, 500) |
| CRITICAL | 50 | Fatal app crash / service down |

### 3. Quick Setup: basicConfig()

- Call ONCE in main entry script; default threshold is `WARNING` unless set to `INFO`/`DEBUG`!

**App Entry Config:**

```python
import logging
logging.basicConfig(
  level=logging.INFO,
  format='%(asctime)s | %(levelname)s | %(name)s: %(message)s'
)
logging.info('Server listening on :8000')
```

### 4. Per-Module Loggers (__name__)

- Library & service files should grab a named logger — NEVER configure `basicConfig()` inside reusable modules!

**services/payment.py:**

```python
import logging
logger = logging.getLogger(__name__)
def charge(uid):
  logger.info('Charging user %s', uid)
```

### 5. Logging Exceptions with Tracebacks

- `logger.exception('...')` inside `except` logs `ERROR` PLUS the complete stack trace cleanly!

**Catch & Log Stack:**

```python
try:
  res = 10 / 0
except ZeroDivisionError:
  logger.exception('Billing calculation failed')
```

### 6. Lazy %s Formatting (Performance!)

- Good: `logger.debug('User %s: %r', uid, big_obj)` (skipped if level > DEBUG!)
- Slow: `logger.debug(f'User {uid}: {big_obj}')` evaluates string ALWAYS!

### 7. Dual Handlers: Console + Rotating File

- Prevent log files from filling disk using `RotatingFileHandler(maxBytes, backupCount)`!

**Production Handler Setup:**

```python
import logging
from logging.handlers import RotatingFileHandler
fmt = logging.Formatter('%(asctime)s %(levelname)s %(message)s')
fh = RotatingFileHandler('app.log', maxBytes=5_000_000, backupCount=3, encoding='utf-8')
fh.setFormatter(fmt)
root = logging.getLogger()
root.setLevel(logging.INFO)
root.addHandler(fh)
```

### 8. In-Memory Log Check Test

```python
import io, logging
buf = io.StringIO()
h = logging.StreamHandler(buf)
log = logging.getLogger('demo'); log.setLevel(logging.INFO)
log.addHandler(h); log.propagate = False
log.info('Boot %d', 1)
print(buf.getvalue().strip())
```

**Output:**

```text
Boot 1
```

### 9. Useful Format Specifiers

| Attr | Prints |
|---|---|
| %(asctime)s | 2026-12-12 20:06:10,123 |
| %(levelname)-8s | Padded severity name |
| %(name)s / %(lineno)d | Module logger & source line |

### 10. Common Logging Mistakes

- ❌ Logging passwords, JWT tokens, or credit cards (`logger.info(headers)`)!
- ❌ Calling `basicConfig()` twice (2nd call is silently ignored!).
- ❌ Adding handlers inside a helper function → logs print duplicated 5x!

### 11. Key Points

- ✅ Use `logger = logging.getLogger(__name__)` per module.
- ✅ Configure root handlers & levels ONCE at startup.
- ✅ Use `%s` args for lazy evaluation & `logger.exception()` for errors.
- ✅ Use `RotatingFileHandler` so logs auto-rotate by size or date.

---

## Page 35 — SQLite (sqlite3)

*Built-in Relational DB, Parameterized Queries, Row Dicts & Transactions*

> [!TIP]
> ALWAYS pass SQL parameters via `(val,)` tuples/dicts — NEVER format values into SQL with f-strings!

### 1. What is sqlite3?

- Zero-config serverless SQL engine built directly into Python's standard library!
- Great for local apps, prototypes, CLI caches & fast in-memory tests (`':memory:'`).

```mermaid
flowchart LR
    N0["sqlite3.connect"] --> N1["Cursor — ? Params"]
    N1 --> N2["Commit — with conn:"]
    N2 --> N3["app.db — ACID File"]
```

### 2. Connect, Create Table & Insert Safely

```python
import sqlite3
with sqlite3.connect(':memory:') as conn:
  conn.execute('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)')
  conn.execute('INSERT INTO users (name) VALUES (?)', ('Ada',))
  rows = conn.execute('SELECT id, name FROM users').fetchall()
print(rows)
```

**Output:**

```text
[(1, 'Ada')]
```

### 3. SQL Injection Defense (? Placeholders)

- ❌ `cur.execute(f"SELECT * FROM users WHERE name='{n}'")` → SQLi hack!

- ✅ Pass **1-tuple** `(val,)` with trailing comma or dict `{':name': val}`!

**Both Valid Forms:**

```python
conn.execute('SELECT * FROM u WHERE id=?', (uid,))
conn.execute('SELECT * FROM u WHERE id=:i', {'i': uid})
```

### 4. Batch Insert: executemany()

- Insert thousands of rows cleanly inside one fast transaction!

```python
import sqlite3
with sqlite3.connect(':memory:') as c:
  c.execute('CREATE TABLE t (n INT)')
  c.executemany('INSERT INTO t VALUES (?)', [(10,), (20,), (30,)])
  print(c.execute('SELECT sum(n) FROM t').fetchone()[0])
```

**Output:**

```text
60
```

### 5. Dict-Like Access: sqlite3.Row

- Access columns by `'name'` instead of fragile `row[1]` tuple indexes!

```python
import sqlite3
c = sqlite3.connect(':memory:')
c.row_factory = sqlite3.Row
r = c.execute("SELECT 42 AS id, 'Py' AS lang").fetchone()
print(r['id'], dict(r))
```

**Output:**

```text
42 {'id': 42, 'lang': 'Py'}
```

### 6. Fetch Methods & Transactions

| Method | Returns |
|---|---|
| cur.fetchone() | Next single row or None |
| cur.fetchmany(50) | Up to 50 rows cleanly |
| cur.fetchall() | All remaining rows as list |
| cur.lastrowid | Auto-generated ID after INSERT |
| with conn: | Auto-commits or rolls back on err! |

### 7. Important Pragmas (Foreign Keys & WAL)

- SQLite ignores `FOREIGN KEY` constraints by default unless enabled per connection!

**Recommended Startup Pragmas:**

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL; -- Better concurrency!
```

### 8. Closing Connections Cleanly

- Important: `with conn:` commits/rolls back transactions, it does **NOT** close the connection! Wrap with `contextlib.closing(sqlite3.connect(...))` or call `conn.close()` in `finally:`.

### 9. Scaling Up: SQLAlchemy ORM / PostgreSQL

- For multi-server web apps, migrate to **PostgreSQL** (`psycopg`) or **SQLAlchemy 2.0 ORM** with Alembic migrations!

### 10. Common SQLite Mistakes

- ❌ Writing `('Ada')` instead of `('Ada',)` (missing comma passes 3 chars, not a 1-tuple!).
- ❌ Assuming `with conn:` closes file descriptor (`conn.close()` closes it).
- ❌ Sharing one SQLite connection across threads without locks.

### 11. Key Points

- ✅ Always use `?` or `:named` parameter binding.
- ✅ Enable `conn.row_factory = sqlite3.Row` for readable column names.
- ✅ Use `with conn:` for atomic transactions + close `conn` cleanly.
- ✅ Enable `PRAGMA foreign_keys = ON;` on startup.

---

## Page 36 — Security & Secrets

*secrets CSPRNG, hashlib SHA-256, HMAC, .env Secrets & Safe Serialization*

> [!TIP]
> NEVER use standard `random` for passwords or API tokens, and NEVER unpickle untrusted user bytes!

### 1. CSPRNG Tokens: secrets vs random

- `random` is predictable (Mersenne Twister)! Use `secrets` for tokens, API keys, OTPs & reset links.

```python
import secrets
tok = secrets.token_urlsafe(16)
otp = secrets.randbelow(900000) + 100000
print(len(tok) > 10, 100000 <= otp <= 999999)
```

**Output:**

```text
True True
```

### 2. Constant-Time Verify: hmac.compare_digest

- Prevents **timing side-channel attacks** when comparing webhook signatures or API keys (`==` leaks byte length!).

```python
import hmac, hashlib
sig = hmac.new(b'key', b'msg', hashlib.sha256).hexdigest()
print(hmac.compare_digest(sig, sig))
```

**Output:**

```text
True
```

### 3. Hashing & Checksums: hashlib

- Verify file downloads or integrity with SHA-256 (`file_digest` added in Python 3.11!).

```python
import hashlib
h = hashlib.sha256(b'hello').hexdigest()
print(h[:12], len(h))
```

**Output:**

```text
2cf24dba5fb0 64
```

### 4. Password Hashing (Argon2 / bcrypt / scrypt)

- Plain `sha256` is WAY too fast for passwords (GPUs crack billions/sec)!
- Use slow salted **key-derivation** (`argon2-cffi`, `bcrypt`, or stdlib `hashlib.scrypt`/`pbkdf2_hmac`):

```python
import hashlib, os
salt = os.urandom(16)
dk = hashlib.pbkdf2_hmac('sha256', b'Pass#1', salt, 600_000)
print(len(dk))
```

**Output:**

```text
32
```

### 5. Environment Secrets & python-dotenv

- Keep API keys in `.env` (gitignored!) rather than hardcoding credentials in `.py` files.

**Clean Env Loading:**

```python
import os
from dotenv import load_dotenv
load_dotenv()
API_KEY = os.environ['API_KEY'] # Fails loud if unset
```

### 6. TOML Configs: tomllib [Python 3.11+]

- Built-in read-only TOML parser (zero extra install!) powering `pyproject.toml`:

```python
import tomllib
cfg = tomllib.loads('[app]\nport = 8080')
print(cfg['app']['port'])
```

**Output:**

```text
8080
```

### 7. DANGEROUS Serialization: pickle vs json

- ❌ pickle.loads(untrusted_bytes) executes arbitrary Python OS commands (**Remote Code Execution**) immediately upon decoding!
- ❌ `yaml.load(data)` without `yaml.SafeLoader` also allows RCE!

- ✅ Always use **JSON** (`json`), **TOML**, **MessagePack**, or **Pydantic** over networks/APIs!

### 8. Path Traversal Check (pathlib)

**Jail Uploads Inside Folder:**

```python
base = Path('/srv/uploads').resolve()
target = (base / user_filename).resolve()
if not target.is_relative_to(base):
  raise PermissionError('Blocked')
```

### 9. Quick Crypto / Config Selector

| Need | Secure Tool | Avoid! |
|---|---|---|
| Auth Tokens / Session IDs | secrets.token_urlsafe(32) | random / uuid1 |
| Password Storage | argon2 / bcrypt / pbkdf2_hmac | md5 / sha1 / raw sha256 |
| Token / Signature Compare | hmac.compare_digest(a, b) | a == b |
| Config & Network Data | JSON / tomllib / yaml.safe_load | pickle / eval / exec |

### 10. Key Points

- ✅ Never use `eval()` or `pickle` on untrusted data.
- ✅ Verify resolved file paths stay inside base dir (`.is_relative_to()`).
- ✅ Hash passwords slowly with random salts; check secrets with `compare_digest`.

---

## Page 37 — unittest & Mocking

*TestCase Classes, Assertions, Fixtures, Subtests & unittest.mock*

> [!TIP]
> Patch dependencies at the module WHERE they are imported/used (`patch('app.requests.get')`), NOT where defined!

### 1. Writing a TestCase Class

- Stdlib zero-install framework; test method names MUST start with `test_`.

**test_calc.py:**

```python
import unittest
def add(a, b): return a + b
class TestMath(unittest.TestCase):
  def test_add(self):
    self.assertEqual(add(2, 3), 5)
if __name__ == '__main__': unittest.main()
```

### 2. Running Test Discovery

**Terminal — CLI Test Runner:**

```bash
$ python -m unittest discover -s tests -v
test_add (test_calc.TestMath) ... ok
------------------------------------------
Ran 1 test in 0.001s  OK
```

### 3. Essential TestCase Assertions

| Assertion | Verifies |
|---|---|
| assertEqual(a, b) | a == b |
| assertAlmostEqual(a,b) | Float closeness (~7 dec) |
| assertTrue / IsNone | Truthiness / is None |
| assertIn(x, seq) | Membership check |
| assertRaises(Err) | Context catches expected err |

### 4. Testing Exceptions & subTest()

**Loop Cases Without Early Stop:**

```python
def test_errors(self):
  with self.assertRaises(ZeroDivisionError):
    _ = 1 / 0
  for n, exp in [(2, 4), (3, 9)]:
    with self.subTest(n=n):
      self.assertEqual(n * n, exp)
```

### 5. Fixtures: setUp & tearDown

- `setUp()` runs BEFORE each test; `tearDown()` cleans up AFTER each test cleanly!
- `setUpClass()` / `tearDownClass()` (`@classmethod`) run ONCE per class.

```mermaid
flowchart LR
    N0["setUp()"] --> N1["test_a()"]
    N1 --> N2["tearDown()"]
    N2 --> N3["setUp()"]
    N3 --> N4["test_b()"]
```

### 6. MagicMock & Stubbing Behavior

- Isolate tests from slow DBs/APIs/emails using fake `MagicMock` objects.

```python
from unittest.mock import MagicMock
api = MagicMock()
api.get_user.return_value = {'name': 'Ada'}
print(api.get_user(1)['name'], api.get_user.called)
```

**Output:**

```text
Ada True
```

### 7. Patching Imports: @patch Decorator

- Temporarily swap out a real network/time function during a test, then auto-restore cleanly!

```python
from unittest.mock import patch
import os
with patch.dict(os.environ, {'MODE': 'test'}):
  print(os.getenv('MODE'))
```

**Output:**

```text
test
```

### 8. Verifying Calls & Side Effects

```python
from unittest.mock import Mock
m = Mock(side_effect=[10, ValueError('bad')])
print(m())
try: m()
except ValueError: m.assert_called(); print('OK')
```

**Output:**

```text
10
OK
```

### 9. Mock Assertion Helpers

| Method | Asserts |
|---|---|
| m.assert_called_once() | Called strictly 1 time |
| m.assert_called_with(1, a=2) | Exact last arguments |
| m.call_count | Integer number of calls |

### 10. Common Mocking Mistakes

- ❌ Over-mocking everything (testing your mocks instead of real logic!).
- ❌ Using `Mock()` without `spec=RealClass` lets typos like `mock.savee()` pass silently!
- ❌ Patching `'requests.get'` globally instead of `'my_module.requests.get'` when `from requests import get` was used.

### 11. Key Points

- ✅ Keep unit tests fast, isolated & deterministic (F.I.R.S.T).
- ✅ Use `create_autospec` / `spec=Class` so mocks catch API typos.
- ✅ Prefer Dependency Injection over heavy `@patch` magic.
- ✅ Follow Arrange → Act → Assert structure per test.

---

## Page 38 — pytest Mastery

*Clean assert Checks, Fixtures, Parametrize, tmp_path, monkeypatch & Coverage*

> [!TIP]
> Share reusable fixtures across test files automatically by putting them in tests/conftest.py!

### 1. Why Developers Love pytest

- ✅ No `class Test(TestCase)` boilerplate — plain `def test_*():` + standard `assert`!
- ✅ Shows rich diff introspection when assertions fail.
- ✅ Runs existing `unittest` suites automatically too!

**tests/test_app.py:**

```python
def test_total():
  items = [10, 20]
  assert sum(items) == 30
```

### 2. Testing Exceptions: pytest.raises

**Match Error & Message:**

```python
import pytest
def test_div_zero():
  with pytest.raises(ZeroDivisionError, match='zero'):
    _ = 10 / 0
```

### 3. Essential CLI Flags

**Terminal — pytest CLI:**

```bash
$ pytest -v              # Verbose names
$ pytest -k "auth"       # Filter by name
$ pytest -x              # Stop on 1st fail
$ pytest --cov=src       # Code coverage
```

### 4. Data-Driven Tests: @pytest.mark.parametrize

- Run one test function cleanly across dozens of `(input, expected)` cases with separate test reports!

**Zero Duplicate Test Functions:**

```python
import pytest

@pytest.mark.parametrize('raw, expected', [
  ('hello world', 'hello-world'),
  ('  Python 3  ', 'python-3'),
])
def test_slugify(raw, expected):
  assert slugify(raw) == expected
```

### 5. Built-in Markers

| Marker | Effect |
|---|---|
| @pytest.mark.skip(reason=..) | Skip test cleanly |
| @pytest.mark.skipif(cond) | Skip on OS/Python ver |
| @pytest.mark.xfail | Expected known failure |
| @pytest.mark.slow | Custom tag (-m 'not slow') |

### 6. Reusable Fixtures & Setup/Teardown

- Inject dependencies by matching parameter name; use `yield` for teardown cleanup!

**tests/conftest.py:**

```python
@pytest.fixture
def db():
  conn = connect(':memory:')
  yield conn  # test receives conn
  conn.close()
```

### 7. Built-in Fixtures: tmp_path & capsys

| Fixture | Provides Automatically |
|---|---|
| tmp_path | Fresh pathlib.Path temp folder per test! |
| monkeypatch | Safe env vars, setattr & dict patches |
| capsys | Captures printed stdout/stderr cleanly |
| caplog | Asserts emitted logging records |

### 8. Monkeypatch Example (Zero Mocks Needed!)

**Patch Env & Function:**

```python
def test_api_key(monkeypatch, tmp_path):
  monkeypatch.setenv('API_KEY', 'secret123')
  cfg = tmp_path / 'a.txt'; cfg.write_text('ok')
  assert cfg.read_text() == 'ok'
```

### 9. Fixture Scopes (Performance!)

- `scope='function'` (default fresh) · `'module'` · `'session'` (shared heavy setup once!).

### 10. Common pytest Mistakes

- ❌ Comparing floats via `assert 0.1 + 0.2 == 0.3` → use `assert a == pytest.approx(0.3)`!
- ❌ Mutating a shared `scope='session'` mutable fixture across tests (breaks test isolation!).
- ❌ Writing `assert (cond, 'msg')` WITH parens (non-empty tuple is ALWAYS truthy!!).

### 11. Key Points

- ✅ Plain `assert` + rich failure diffs make tests super readable.
- ✅ Put shared fixtures in `conftest.py`; use `yield` for cleanup.
- ✅ Use `@pytest.mark.parametrize` to cover edge cases effortlessly.
- ✅ Use `tmp_path` & `monkeypatch` instead of manual file/env cleanup.

---

## Page 39 — Debug, Profile & Pack

*breakpoint()/pdb, timeit, cProfile, pyproject.toml & uv/poetry*

> [!TIP]
> Drop `breakpoint()` anywhere in code and run — inspect variables interactively instead of guessing!

### 1. Interactive Debugger: breakpoint() & pdb

- Pauses execution and opens interactive debugger (`PYTHONBREAKPOINT=0` disables all safely in CI!).

| pdb Cmd | Action |
|---|---|
| n / s | Next line (step over) / Step into fn |
| c / q | Continue until end / Quit debugger |
| l / ll | List code around current line |
| p expr | Print value of variable/expression |
| w / u / d | Show call stack / move up or down |

### 2. Micro-Benchmarking: timeit

- Measures snippet speed across thousands of runs (disables GC noise cleanly).

```python
import timeit
t = timeit.timeit('"-".join(map(str, range(50)))', number=100)
print(t >= 0)
```

**Output:**

```text
True
```

**Terminal — CLI Timer:**

```bash
$ python -m timeit "[x*x for x in range(100)]"
```

### 3. Finding Hotspots: cProfile

- Don't guess bottlenecks — profile cumulative & per-call function time!

**Terminal — CLI Profiler:**

```bash
$ python -m cProfile -s cumtime app.py
```

**tracemalloc RAM Check:**

```python
import tracemalloc; tracemalloc.start()
# run code...
curr, peak = tracemalloc.get_traced_memory()
```

### 4. Modern Package Config: pyproject.toml

- Replaces legacy `setup.py`, `setup.cfg`, and `requirements.txt` in ONE standard PEP 621 file!

**pyproject.toml Example:**

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "my-tool"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["httpx>=0.27", "pydantic>=2.0"]
```

### 5. Clean src/ Project Layout

**Terminal — Recommended Tree:**

```bash
my-tool/
├── pyproject.toml
├── src/
│   └── my_tool/
│       └── __init__.py
└── tests/
    └── test_core.py
```

> [!NOTE]
> Editable install during dev: `pip install -e .`

### 6. Modern Packaging Tools Comparison

| Tool | Role | Key Advantage |
|---|---|---|
| pip + venv | Built-in installer & envs | Zero setup (ships with Python) |
| uv (Astral) | Ultra-fast pip + venv + python mgr | 10x–100x faster! Lockfiles + builds |
| Poetry | Deps + lock + PyPI publish | Clean mature workspace tooling |
| pipx / uvx | Run isolated CLI apps globally | Installs black/ruff without polluting envs |

### 7. Reproducible Dependency Locks

**Terminal — uv / pip Workflow:**

```bash
# Fast uv modern flow:
$ uv init && uv add httpx
$ uv run pytest

# Classic pip freeze:
$ pip freeze > requirements.txt
```

### 8. Reading Exception Tracebacks

- Read Python tracebacks **bottom-up**: error type + message is at the very bottom, followed upward by the call stack!

### 9. Common Packaging Mistakes

- ❌ Installing packages into global system Python instead of `.venv`.
- ❌ Committing `.venv/` or `__pycache__/` to Git (add them to `.gitignore`!).
- ❌ Naming your local script `random.py` or `requests.py` (shadows real imports!).

### 10. Key Points

- ✅ Use `breakpoint()` or IDE step-debugging instead of spamming `print()`.
- ✅ Profile before optimizing (`cProfile` / `timeit` / `tracemalloc`).
- ✅ Use `pyproject.toml` + `src/` layout for new distributable projects.
- ✅ Adopt `uv` or `venv` + lockfiles for reproducible builds.

---

## Page 40 — HTTP & REST APIs

*requests & httpx Clients, Sessions, Headers, Error Handling & Async APIs*

> [!TIP]
> ALWAYS pass `timeout=(5, 10)` on every HTTP call and reuse a Session() for connection pooling!

### 1. GET Requests & Query Params

- Pass URL params via `params={}` (auto URL-encodes safely!) and ALWAYS set `timeout`!

**Clean GET + Status Check:**

```python
import requests
r = requests.get(
  'https://api.example.com/search',
  params={'q': 'python 3', 'page': 2},
  timeout=5
)
r.raise_for_status() # Raises on 4xx/5xx!
data = r.json()
```

### 2. POST JSON, Headers & Auth

- `json={}` serializes dict AND sets `Content-Type: application/json` automatically!

**Authenticated POST:**

```python
r = requests.post(
  'https://api.example.com/orders',
  json={'item': 'book', 'qty': 2},
  headers={'Authorization': f'Bearer {token}'},
  timeout=5
)
```

### 3. Handling HTTP & Network Errors

**Catch Specific Exceptions:**

```python
try:
  r = requests.get(url, timeout=5)
  r.raise_for_status()
except requests.Timeout:
  print('Timed out')
except requests.HTTPError as e:
  print('HTTP Err:', e.response.status_code)
```

### 4. Reusing Connections: Session()

- Top-level `requests.get()` opens a brand-new TCP/TLS handshake every call! `Session()` pools connections, shares headers/auth & persists cookies (**3x–5x faster**!).

**Session + Automatic Retries:**

```python
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry
s = requests.Session()
s.headers.update({'User-Agent': 'MyApp/1.0'})
s.mount('https://', HTTPAdapter(max_retries=Retry(total=3, backoff_factor=0.5)))
```

### 5. Streaming Large Downloads

**Chunked File Download:**

```python
with requests.get(big_url, stream=True, timeout=30) as r:
  r.raise_for_status()
  with open('out.zip', 'wb') as f:
    for chunk in r.iter_content(8192):
      f.write(chunk)
```

### 6. Modern Client: httpx (Sync + Async!)

- `pip install httpx` gives a `requests`-compatible API PLUS **HTTP/2** and native **`asyncio` support**!

**Async Concurrent API Calls:**

```python
import asyncio, httpx
async def fetch_all(urls):
  async with httpx.AsyncClient(timeout=5.0) as client:
    resps = await asyncio.gather(*(client.get(u) for u in urls))
    return [r.json() for r in resps]
```

### 7. stdlib Zero-Dep Alternative: urllib

- When zero third-party deps are allowed, use `urllib.request.urlopen()` + `json.load()` cleanly!

**Zero-Dep GET:**

```python
from urllib.request import urlopen
import json
with urlopen(url, timeout=5) as resp:
  data = json.load(resp)
```

### 8. Response Inspection Attributes

| Attr / Method | Returns |
|---|---|
| r.status_code / r.ok | 200 / True (<400) |
| r.json() | Decoded Python dict/list |
| r.text / r.content | Decoded str / raw bytes |
| r.headers['etag'] | Case-insensitive header lookup |

### 9. Common API Client Mistakes

- ❌ Omitting `timeout=` (default is **WAIT FOREVER** — hangs worker threads cleanly!).
- ❌ Ignoring `r.raise_for_status()` and crashing later on `.json()` when server returned 502 HTML!

### 10. Key Points

- ✅ Always set `timeout=` and call `.raise_for_status()`.
- ✅ Reuse `requests.Session()` or `httpx.AsyncClient()` for pooled calls.
- ✅ Use `params={}` and `json={}` instead of string-building payloads.
- ✅ Use `httpx` whenever working inside `asyncio` or FastAPI!

---

## Page 41 — FastAPI & Pydantic

*High-Speed Async APIs, Auto OpenAPI Docs, Pydantic Schemas & Depends()*

> [!TIP]
> FastAPI turns your Python type hints + Pydantic models into automatic input validation AND Swagger UI docs!

### 1. What is FastAPI?

- ✅ Modern high-performance async ASGI web framework (built on Starlette + Pydantic).
- ✅ Generates interactive `/docs` (Swagger) & `/redoc` automatically from type hints!

**Terminal — Install & Run:**

```bash
$ pip install "fastapi[standard]"
$ fastapi dev main.py
# Or: uvicorn main:app --reload
```

### 2. First FastAPI App (Path & Query Params)

**main.py:**

```python
from fastapi import FastAPI, HTTPException
app = FastAPI(title='Store API')

@app.get('/items/{item_id}')
async def get_item(item_id: int, q: str | None = None):
  if item_id <= 0:
    raise HTTPException(status_code=404, detail='Item not found')
  return {'item_id': item_id, 'query': q}
```

### 3. Pydantic v2 Validation Models

- Enforces schema types, ranges, emails & constraints at runtime — returns detailed 422 JSON errors automatically on bad input!

**schemas.py & POST Route:**

```python
from pydantic import BaseModel, Field

class UserIn(BaseModel):
  name: str = Field(min_length=2, max_length=50)
  age: int  = Field(ge=13, le=120)

@app.post('/users', status_code=201)
async def create_user(user: UserIn):
  return {'created': user.model_dump()}
```

### 4. Response Filtering (response_model)

- Never leak internal fields like `hashed_password` — pass `response_model=UserOut` so FastAPI strips hidden fields automatically!

**Safe Output Schema:**

```python
@app.get('/me', response_model=UserOut)
async def me(): return db_user
```

### 5. Dependency Injection: Depends()

- Share DB sessions, auth guards & pagination cleanly across routes!

**DB / Auth Dependency:**

```python
from fastapi import Depends
def get_db():
  db = SessionLocal()
  try: yield db
  finally: db.close()

@app.get('/orders')
def list_orders(db=Depends(get_db)): ...
```

### 6. Routers, Middleware & CORS

**Organize Large APIs cleanly:**

```python
from fastapi import APIRouter
from fastapi.middleware.cors import CORSMiddleware
app.add_middleware(CORSMiddleware, allow_origins=['http://localhost:5173'])
router = APIRouter(prefix='/api/v1')
app.include_router(router)
```

### 7. Testing FastAPI with TestClient

**No Live Server Needed:**

```python
from fastapi.testclient import TestClient
client = TestClient(app)
res = client.get('/items/5?q=pen')
assert res.status_code == 200
```

### 8. sync def vs async def Routes in FastAPI

| Route Signature | How FastAPI Runs It |
|---|---|
| async def route(): | Runs directly on main asyncio event loop (use async libs!) |
| def route(): | Auto-runs in worker threadpool (safe for blocking DBs!) |

### 9. Common FastAPI Mistakes

- ❌ Declaring `async def` and calling blocking `time.sleep()` or sync `requests.get()` inside (freezes ENTIRE API server!).
- ❌ Returning unvalidated raw DB ORM models with secret password hashes.

### 10. Key Points

- ✅ Type hints drive validation, serialization AND `/docs` OpenAPI specs.
- ✅ Use `Pydantic BaseModel` + `Field(...)` for strict request/response schemas.
- ✅ Use `Depends()` with `yield` for clean DB lifecycle & auth.
- ✅ Use `def` (not `async def`) for endpoints calling sync/blocking libraries.

---

## Page 42 — Flask & Django

*Microframework Simplicity (Flask + Jinja2) vs Batteries-Included Django MVT*

> [!TIP]
> Pick Flask for custom microservices, Django for full-featured admin/auth/ORM apps, FastAPI for pure JSON APIs!

### 1. Flask — Lightweight Microframework

- Minimal core (Werkzeug WSGI + Jinja2 templates) — add only the extensions you want (`SQLAlchemy`, `Flask-Login`).

**app.py (Routes + JSON + Templates):**

```python
from flask import Flask, request, jsonify, render_template
app = Flask(__name__)

@app.route('/greet/<name>')
def greet(name):
  return render_template('hi.html', user=name) # Jinja2 auto-escapes!

@app.post('/api/items')
def add_item():
  return jsonify({'ok': True, 'data': request.get_json()}), 201
```

### 2. Jinja2 Template Syntax (Flask)

**templates/hi.html:**

```python
{% extends 'base.html' %}
{% block body %}
  <h1>Hi {{ user }}!</h1>
  {% for t in tasks %}
    <li>{{ t }}</li>
  {% endfor %}
{% endblock %}
```

### 3. Django — Batteries-Included MVT

```mermaid
flowchart LR
    N0["urls.py — Router"] --> N1["views.py — Logic"]
    N1 --> N2["models.py — ORM DB"]
    N2 --> N3["Template — HTML"]
```

- ✅ Ships **Admin Panel**, **ORM**, **Auth**, **CSRF**, and **Migrations** built-in!

### 4. Django ORM Models & Queries

**models.py & Pythonic ORM Queries (No Raw SQL Needed):**

```python
from django.db import models

class Article(models.Model):
  title = models.CharField(max_length=120)
  published = models.BooleanField(default=False)

# Clean Queries inside views.py:
recent = Article.objects.filter(published=True).order_by('-id')[:5]
```

### 5. Essential Django CLI Commands

**Terminal — Django manage.py:**

```bash
$ django-admin startproject mysite
$ python manage.py startapp blog
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py createsuperuser
$ python manage.py runserver
```

### 6. FastAPI vs Flask vs Django Matrix

| Feature | Flask | FastAPI | Django |
|---|---|---|---|
| Architecture | Minimal micro (WSGI) | Modern async API (ASGI) | Full-stack monolith (MVT) |
| Built-in ORM & Admin | No (add SQLAlchemy) | No (SQLAlchemy/SQLModel) | Yes (World-class!) |
| Input Validation | Manual / Marshmallow | Built-in Pydantic + /docs | Django Forms / DRF |
| Best Fit | Small sites / custom stack | Microservices, AI/ML APIs | SaaS, CMS, Rapid MVPs |

### 7. Production WSGI / ASGI Servers

- Never deploy `app.run()` or `manage.py runserver` to prod!
- **Flask/Django (WSGI):** `gunicorn app:app`
- **FastAPI (ASGI):** `uvicorn main:app --workers 4`

### 8. Common Web Mistakes

- ❌ Leaving `DEBUG = True` live (leaks settings & secrets on tracebacks!).
- ❌ N+1 ORM loops in Django — use `.select_related()` / `.prefetch_related()`!

### 9. Key Points

- ✅ Choose framework by project scope: Django (full app), FastAPI (APIs), Flask (flexibility).
- ✅ Use migrations (`alembic` / `manage.py migrate`) for schema changes.
- ✅ Serve production behind Gunicorn/Uvicorn + Nginx reverse proxy.

---

## Page 43 — NumPy & Pandas

*Vectorized Arrays, Broadcasting, DataFrames, Filtering, GroupBy & Cleaning*

> [!TIP]
> Avoid Python `for` loops over NumPy/Pandas rows — vectorized column ops run 10x–100x faster in C!

### 1. NumPy ndarray vs Python List

- Contiguous C typed arrays supporting fast vectorized math & slicing without loops.

**NumPy Vector Math:**

```python
import numpy as np
a = np.array([10, 20, 30, 40])
print(a * 2, a.mean(), a[a > 15])
# [20 40 60 80] 25.0 [20 30 40]
```

### 2. Creating & Reshaping Arrays

| Function | Creates |
|---|---|
| np.zeros((2, 3)) | 2x3 matrix filled with 0.0 |
| np.ones((3,)) / np.arange(0,10,2) | Ones / range [0,2,4,6,8] |
| np.linspace(0, 1, 5) | 5 evenly spaced floats |
| arr.reshape(2, 2) / arr.shape | View new shape cleanly |

### 3. Broadcasting & Axis Aggregations

- Smaller arrays expand automatically across matching dimensions:

**2D Axis Math:**

```python
m = np.array([[1, 2], [3, 4]])
print(m + 10)          # Adds 10 to every cell
print(m.sum(axis=0))   # Column sums -> [4 6]
print(m.sum(axis=1))   # Row sums -> [3 7]
```

### 4. Pandas Series & DataFrame

- `Series` = 1D labeled column; `DataFrame` = 2D spreadsheet/SQL-like table.

**Read & Inspect Data:**

```python
import pandas as pd
df = pd.read_csv('sales.csv')
df.head(5); df.info(); df.describe()
```

### 5. Selecting: .loc[] vs .iloc[]

| Selector | Uses | Example |
|---|---|---|
| df['col'] / df[['a','b']] | Column names | Get 1 Series or sub-DataFrame |
| df.loc[rows, cols] | Labels & boolean masks | df.loc[df['age'] >= 18, ['name']] |
| df.iloc[0:5, 0:2] | Integer positions | First 5 rows, first 2 cols |

**Boolean Filtering (Use & | ~ with parens!):**

```python
vip = df[(df['age'] >= 21) & (df['city'].isin(['Delhi', 'Pune']))]
```

### 6. Cleaning Missing Data & Transforms

**NaN Handling + New Column:**

```python
df['age'] = df['age'].fillna(df['age'].median())
df = df.dropna(subset=['email']).drop_duplicates()
df['tax'] = df['price'] * 0.18
```

### 7. Grouping, Aggregating & Merging

**SQL-Style GroupBy & Join:**

```python
summary = df.groupby('dept', as_index=False).agg(
  avg_sal=('salary', 'mean'),
  headcount=('id', 'count')
)
merged = pd.merge(orders, users, on='user_id', how='left')
```

### 8. Vectorized String & Date Ops

**.str & .dt Accessors:**

```python
df['email'] = df['email'].str.strip().str.lower()
df['year']  = pd.to_datetime(df['created']).dt.year
```

### 9. Saving Results Cleanly

**CSV / Parquet / Excel:**

```python
df.to_csv('clean.csv', index=False)
df.to_parquet('fast.parquet') # Much faster & typed!
```

### 10. Common Pandas Traps

- ❌ Using `and`/`or` instead of `&`/`|` in filters (`df[a > 1 & b < 2]` without parens fails!).
- ❌ Looping with `.iterrows()` (super slow!) instead of vectorized math or `.map()`.
- ❌ Forgetting `index=False` writes an extra `Unnamed: 0` column on `.to_csv()`!

### 11. Key Points

- ✅ Use **NumPy** for fast numeric matrices & vector math.
- ✅ Use **Pandas** (or **Polars** for giant datasets) for tabular analytics.
- ✅ Use `.loc` (label) & `.iloc` (index) to avoid `SettingWithCopyWarning`.
- ✅ Always inspect `.isna().sum()` and `.dtypes` before analyzing!

---

## Page 44 — Charts & Scraping

*Matplotlib/Seaborn Figures, Plot Types & Ethical HTML Parsing (BeautifulSoup)*

> [!TIP]
> Always inspect robots.txt / APIs before scraping websites, and set explicit User-Agent + rate delays!

### 1. Matplotlib OO Pattern (fig, ax)

- Prefer explicit **Object-Oriented (`fig, ax = plt.subplots()`)** API over global `plt.*` for clean multi-panel figures!

**Clean Line & Labelled Chart:**

```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(6, 4), dpi=150)
ax.plot([1, 2, 3], [10, 25, 20], marker='o', label='Sales')
ax.set(title='Monthly Revenue', xlabel='Month', ylabel='USD ($)')
ax.grid(True, linestyle='--', alpha=0.5); ax.legend()
fig.savefig('chart.png', bbox_inches='tight')
```

### 2. Core Plot Selector

| Chart | Method | Best For |
|---|---|---|
| Line | ax.plot(x, y) | Time trends |
| Bar | ax.bar(cats, vals) | Category comparisons |
| Scatter | ax.scatter(x, y) | Correlations |
| Histogram | ax.hist(data, bins=20) | Value distributions |

### 3. Seaborn & Pandas Plotting Shortcuts

- `seaborn` wraps Matplotlib with statistical aesthetics (`sns.heatmap`, `sns.boxplot`, `sns.histplot`).

**Seaborn 1-Liner:**

```python
import seaborn as sns
sns.set_theme(style='whitegrid')
sns.barplot(data=df, x='dept', y='salary')
```

### 4. Web Scraping Architecture

```mermaid
flowchart LR
    N0["1. Check — API / robots"] --> N1["2. httpx — Fetch HTML"]
    N1 --> N2["3. Soup — CSS Select"]
    N2 --> N3["4. Clean — CSV / JSON"]
```

> [!NOTE]
> First check if the site already exposes a public **JSON API** (Network tab) — far cleaner & faster than parsing HTML!

### 5. Parsing HTML with BeautifulSoup4

**Extract Tags & Attributes:**

```python
from bs4 import BeautifulSoup
soup = BeautifulSoup(html_text, 'html.parser')
title = soup.find('h1').get_text(strip=True)
for a in soup.select('article a.link'):
  print(a.text, a['href'])
```

### 6. CSS Selectors (.select / .select_one)

| Selector | Matches |
|---|---|
| 'div.card > h2' | Direct h2 inside `<div class='card'>` |
| '#main-price' | Unique element with id='main-price' |
| 'a[href^="https"]' | Links starting with https |
| 'table tr' | All table rows inside table |

### 7. Dynamic JS Pages: Playwright

- `requests + BeautifulSoup` sees ONLY static HTML! Single-Page React/Vue apps loaded via JS need a headless browser like **Playwright**:

**Playwright Snippet:**

```python
with sync_playwright() as p:
  page = p.chromium.launch().new_page()
  page.goto(url); page.wait_for_selector('.card')
```

### 8. Ethical & Resilient Scraping Checklist

- ✅ Respect `robots.txt` & Terms of Service.
- ✅ Send descriptive `User-Agent` + `time.sleep(1..2)` between requests.
- ✅ Handle missing elements safely (`el.text if el else ''`)!

### 9. Common Matplotlib Pitfalls

- ❌ Calling `plt.show()` BEFORE `savefig()` outputs a blank white PNG!
- ❌ Leaving huge loops creating 500 figures without `plt.close(fig)` leaks memory.

### 10. Common Scraping Pitfalls

- ❌ Crash `AttributeError: 'NoneType'` when `soup.find(...)` returns `None`!
- ❌ Hammering servers concurrently without delays triggers 429 IP bans.

### 11. Vol. 2 Mastery Checklist

- ✅ Clean types (`typing`), `dataclasses`, `enum` & `collections`.
- ✅ Functional mastery: closures, `@wraps`, `itertools`, generators & `contextlib`.
- ✅ Safe concurrency (`concurrent.futures` & `asyncio`).
- ✅ Production habits: `pathlib`, `logging`, `sqlite3`, `pytest`, FastAPI & Data stack!

---
