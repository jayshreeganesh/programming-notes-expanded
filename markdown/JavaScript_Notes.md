# JavaScript Notes - Expanded Edition

> **Modern JavaScript (ES6+ to ES2025), Async, Browser DOM, Security & Tooling**  
> Source PDF: [`JavaScript_Notes_Expanded.pdf`](../JavaScript_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** JavaScript, ES6, ES2025, Async, Event Loop, DOM, Closures, Modules, Node.js, Testing

## Table of Contents

- [Page 1 — JavaScript Introduction & Runtime](#page-1--javascript-introduction--runtime)
- [Page 2 — Environment Setup & Tooling](#page-2--environment-setup--tooling)
- [Page 3 — Variables, Scope & Hoisting](#page-3--variables-scope--hoisting)
- [Page 4 — Data Types & Coercion](#page-4--data-types--coercion)
- [Page 5 — Numbers, BigInt & Math](#page-5--numbers-bigint--math)
- [Page 6 — Operators, ?? & ?. Chaining](#page-6--operators----chaining)
- [Page 7 — Control Flow & Loops](#page-7--control-flow--loops)
- [Page 8 — Strings & Template Literals](#page-8--strings--template-literals)
- [Page 9 — Regular Expressions](#page-9--regular-expressions)
- [Page 10 — Arrays & ES2023 Methods](#page-10--arrays--es2023-methods)
- [Page 11 — Array Pipelines (map/reduce)](#page-11--array-pipelines-mapreduce)
- [Page 12 — Objects & Cloning](#page-12--objects--cloning)
- [Page 13 — Destructuring & Spread](#page-13--destructuring--spread)
- [Page 14 — Map, Set & Weak Collections](#page-14--map-set--weak-collections)
- [Page 15 — Functions & Arrow Syntax](#page-15--functions--arrow-syntax)
- [Page 16 — Closures & Lexical Scope](#page-16--closures--lexical-scope)
- [Page 17 — Call Stack & Memory Engine](#page-17--call-stack--memory-engine)
- [Page 18 — Mastering this, call & bind](#page-18--mastering-this-call--bind)
- [Page 19 — Prototypes & Inheritance](#page-19--prototypes--inheritance)
- [Page 20 — Modern Classes & #Private](#page-20--modern-classes--private)
- [Page 21 — Date, Time & Intl API](#page-21--date-time--intl-api)
- [Page 22 — Errors & Debugging](#page-22--errors--debugging)
- [Page 23 — Event Loop & Microtasks](#page-23--event-loop--microtasks)
- [Page 24 — Promises & Combinators](#page-24--promises--combinators)
- [Page 25 — async / await Mastery](#page-25--async--await-mastery)
- [Page 26 — Fetch API & HTTP](#page-26--fetch-api--http)
- [Page 27 — DOM Manipulation](#page-27--dom-manipulation)
- [Page 28 — Events & Delegation](#page-28--events--delegation)
- [Page 29 — Forms, URLs & Web Storage](#page-29--forms-urls--web-storage)
- [Page 30 — Web APIs & Observers](#page-30--web-apis--observers)
- [Page 31 — Modules (ESM vs CJS)](#page-31--modules-esm-vs-cjs)
- [Page 32 — Generators & Symbols](#page-32--generators--symbols)
- [Page 33 — Proxy, Reflect & Reactivity](#page-33--proxy-reflect--reactivity)
- [Page 34 — JSON & Serialization](#page-34--json--serialization)
- [Page 35 — Memory & Performance](#page-35--memory--performance)
- [Page 36 — Security: XSS, CSP & CORS](#page-36--security-xss-csp--cors)
- [Page 37 — Node.js Essentials](#page-37--nodejs-essentials)
- [Page 38 — Bundlers, Vite & Tooling](#page-38--bundlers-vite--tooling)
- [Page 39 — Testing (Vitest & Playwright)](#page-39--testing-vitest--playwright)
- [Page 40 — Clean JS Patterns](#page-40--clean-js-patterns)
- [Page 41 — -> TypeScript Path](#page-41----typescript-path)
- [Page 42 — Gotchas & JS Mastery](#page-42--gotchas--js-mastery)

---

## Page 1 — JavaScript Introduction & Runtime

*ECMAScript Standard, V8 Engine, Browser vs Node.js & Execution Overview*

### 1. What is JavaScript?

- The **universal language of the web** — runs natively in every web browser alongside HTML & CSS!
- Powers **frontend UI** (React/Vue/Svelte), **backend servers** (Node.js/Deno/Bun), **mobile apps** & **edge workers**.
- Governed by **ECMAScript (ES6 / ES2015 -> ES2025)** with yearly upgrades!

### 2. JavaScript vs Python vs Java / C#

| Feature | JavaScript | Python | Java |
|---|---|---|---|
| Typing | Dynamic (TS optional) | Dynamic (Hints) | Static compiled |
| Browser Support | Native (Zero Install) | Needs WASM | Removed |
| Async Model | Event Loop (Non-block) | asyncio | Threads / Virtual |
| Engine Speed | JIT V8 (~Near Native) | Interpreted | JVM JIT |

### 3. How a JavaScript Engine (V8 / SpiderMonkey) Runs Code

```mermaid
flowchart LR
    N0["Source (.js) — UTF-16 Code"] --> N1["Parser -> AST — Syntax Tree"]
    N1 --> N2["Ignition — Bytecode + Loop"]
    N2 --> N3["TurboFan JIT — Hot Machine Code"]
```

> [!NOTE]
> **ECMAScript vs Engine:** TC39 writes the language spec; **V8** (Chrome/Node/Deno), **SpiderMonkey** (Firefox), and **JavaScriptCore** (Safari/Bun) compile & run it!

### 4. Where JavaScript Runs

- **Browsers:** Chrome / Safari
- **Node.js:** Servers / CLI
- **Deno & Bun:** Modern Runtimes
- **Cloudflare:** Edge Workers
- **React Native:** iOS / Android
- **Electron:** VS Code Desktop

### 5. Your First JavaScript Program

**Modern Clean ES6+ Example:**

```javascript
const user = 'Ada';
const tasks = ['build', 'test', 'ship'];
console.log(`Hi ${user}: ${tasks.length} tasks ready!`);
```

**Output:**

```text
Hi Ada: 3 tasks ready!
```

- Semicolons `;` are optional (ASI inserts them), though consistent `;` prevents tricky ASI edge bugs!

### 6. Core JS Language Pillars

- ✅ **Multi-Paradigm:** Functional (first-class functions), OOP (classes/prototypes) & Event-driven.
- ✅ **Single-Threaded + Non-Blocking:** Event Loop orchestrates async I/O cleanly without thread deadlocks.

### 7. Key Takeaways

- ✅ Always learn **modern ES6+** (`const/let`, arrow fns, `async/await`, ESM).
- ✅ JS syntax executes safely inside browsers & servers via JIT engines.
- ✅ Open **Browser DevTools (`F12`)** Console to experiment instantly!

---

## Page 2 — Environment Setup & Tooling

*Script Tags (defer / module), Node.js LTS, npm Packages & DevTools Console*

### 1. Loading JavaScript in HTML Properly

**Best Practice Script Tags in `<head>`:**

```html
<!-- 1. Classic deferred script (non-blocking): -->
<script src="app.js" defer></script>

<!-- 2. Modern ES Module (auto-deferred + strict!): -->
<script type="module" src="/src/main.js"></script>
```

- ❌ Avoid putting bare `<script src='...'>` in `<head>` without `defer` (pauses HTML parsing!).

### 2. Node.js Runtime & Package Managers

**Terminal — Terminal — Node & npm Setup:**

```bash
$ node -v          # v22 / v24 LTS
$ node app.js      # Execute JS outside browser
$ npm init -y      # Create package.json
$ npm install zod  # Install dependency into node_modules
```

- ✅ Use **nvm** (macOS/Linux) or **nvm-windows** / **fnm** to switch Node LTS versions cleanly!

### 3. Anatomy of package.json

**Project Manifest & Scripts:**

```json
{
  "name": "web-app",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "test": "node --test"
  },
  "dependencies": { "express": "^4.21.0" }
}
```

### 4. Browser DevTools Console Power Methods

| Method | Visual Output Benefit |
|---|---|
| console.log(a, b) | Inspect interactive objects & arrays |
| console.table(rows) | Crisp sortable grid in DevTools! |
| console.error / warn | Red/yellow trace badges + stack trace |
| console.time('q') | Measure exact ms up to console.timeEnd('q') |

### 5. 'use strict' Strict Mode Rules

- Turns silent mistakes into noisy errors (`x = 5` without `let/const` throws `ReferenceError`, prevents duplicate param names).
- Modern **ES Modules** (`import`/`export`) & **`class`** bodies enable strict mode **automatically**!

### 6. Key Takeaways

- ✅ Always use `<script type="module">` or `<script defer>` in HTML.
- ✅ Add `"type": "module"` in `package.json` for modern Node ESM.
- ✅ Inspect objects & arrays easily with `console.table()` and VS Code.

---

## Page 3 — Variables, Scope & Hoisting

*const vs let vs var, Block Scope, Temporal Dead Zone (TDZ) & globalThis*

### 1. const vs let vs var Comparison

| Keyword | Reassign? | Scope Rule | Hoisted Value | Verdict |
|---|---|---|---|---|
| const | No (binding) | Block { } | TDZ (ReferenceError) | Default 90% of time! |
| let | Yes | Block { } | TDZ (ReferenceError) | When value reassigns |
| var | Yes | Function ONLY! | undefined (leaky!) | Retired — avoid! |

### 2. const Means Immutable BINDING (Not Object!)

**Mutating Properties vs Reassigning:**

```javascript
const user = { name: 'Ada' };
user.name = 'Grace'; // WORKS! (Mutating property)
// user = {};        // TypeError: Assignment to constant!
```

**Output:**

```text
{ name: 'Grace' }
```

> [!NOTE]
> Need the object's fields truly immutable too? Call **`Object.freeze(user)`** (shallow)!

### 3. Block Scope { } vs Function Scope

**Why let/const Prevents Subtle Bugs:**

```javascript
if (true) {
  var leaked = 'oops';   // Escapes if-block!
  const safe = 'hidden'; // Stays inside { }
}
console.log(leaked); // 'oops'
console.log(safe);   // ReferenceError!
```

### 4. Hoisting & Temporal Dead Zone (TDZ)

- **Function Declarations** hoist completely (`greet()` runs BEFORE `function greet() {}`).
- **`let` & `const`** hoist their name to block top in an uninitialized **TDZ** -> reading early throws `ReferenceError` instead of silent `undefined`!

### 5. Universal Global Object: globalThis

- `window` (Browser), `global` (Node), `self` (Workers) are unified cleanly into ES2020 **`globalThis`** across ALL JS environments!

- ✅ Default to **`const`**; switch to **`let`** ONLY for counters/reassignments; banish **`var`**.

---

## Page 4 — Data Types & Coercion

*7 Primitives + Object, typeof Quirks, Truthy/Falsy & Explicit Casting*

### 1. All 8 JavaScript Data Types (7 Primitives + Object)

| Type | Example | typeof x | Mutable? |
|---|---|---|---|
| string | 'hello', `hi ${1}` | 'string' | No (Primitive) |
| number | 42, 3.14, NaN, Infinity | 'number' | No (IEEE 754 float64) |
| bigint | 9007199254740993n | 'bigint' | No (Arbitrary size) |
| boolean | true, false | 'boolean' | No |
| undefined | let x; // unassigned | 'undefined' | No |
| symbol | Symbol('id') | 'symbol' | No (Unique key) |
| null | const empty = null; | 'object' (1995 bug!) | No (Check x === null!) |
| object | {}, [], fn(), Map, Date | 'object' ('function') | Yes (By Reference!) |

### 2. The 7 Falsy Values (Everything Else is Truthy!)

> [!NOTE]
> **Only 7 values are Falsy:** `false`, `0`, `-0`, `0n`, `''` (empty string), `null`, `undefined`, `NaN`.

- ❌ SURPRISE: Empty array **`[]`**, empty object **`{}`**, and string **`'0'`** / **`'false'`** are **TRUTHY** in `if (...)`!

### 3. Implicit Coercion Traps vs Explicit Conversion

**+ Concats Strings, - Converts to Number:**

```javascript
'5' + 2      // '52' (String concat!)
'5' - 2      // 3   (Math coercion!)
Number('42') // 42  (Explicit & Safe!)
Boolean(0)   // false (Same as !!0)
```

**Output:**

```text
'52' | 3 | 42 | false
```

### 4. Checking Arrays & Null Safely

**Never Trust typeof Alone on Null/Arrays:**

```javascript
typeof null;          // 'object' (Bug!)
val === null;         // True null check
Array.isArray([1,2]); // true! (typeof [] === 'object')
```

### 5. Key Takeaways

- ✅ Primitives are compared & copied **by value**; Objects/Arrays **by reference**.
- ✅ Always use `Array.isArray(x)` and `x === null` cleanly.
- ✅ Convert explicitly via `Number(s)`, `String(n)`, `Boolean(v)`.

---

## Page 5 — Numbers, BigInt & Math

*IEEE 754 Floats, NaN Safety, Numeric Separators, BigInt & Intl.NumberFormat*

### 1. Floating-Point Trap (0.1 + 0.2) & Safe Bounds

**Why Money Uses Cents (Integer Math):**

```javascript
0.1 + 0.2 === 0.3; // false! (0.30000000000000004)
Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON; // true!
Number.MAX_SAFE_INTEGER; // 9007199254740991 (2^53 - 1)
```

**Output:**

```text
false | true | 9007199254740991
```

- Use underscore separators for readability: `const budget = 1_500_000;`!

### 2. NaN & Safe Parsing Rules

**Number.isNaN() vs Global isNaN():**

```javascript
NaN === NaN;               // false! (Use Number.isNaN)
isNaN('abc');              // true  (Coerces first!)
Number.isNaN('abc');       // false (Strict & accurate!)
Number.parseInt('08', 10); // 8     (Always pass radix 10)
```

**Output:**

```text
false | true | false | 8
```

### 3. BigInt for Huge 64-bit+ Integers

**Append n Literal for Arbitrary Precision:**

```javascript
const id = 9_007_199_254_740_995n;
console.log(id + 1n); // Exact! No precision loss!
// BigInt + 5 -> TypeError! (Convert explicitly)
```

- ❌ Cannot mix `BigInt` & `Number` with `+` or pass `BigInt` directly to `Math.*` / `JSON.stringify`!

### 4. Essential Math & Random Helpers

**Rounding & Uniform Random Integer [min, max]:**

```javascript
Math.round(4.6);  // 5    Math.floor(4.9); // 4
Math.trunc(-4.9); // -4   Math.max(...nums);
const roll = (min, max) =>
  Math.floor(Math.random() * (max - min + 1)) + min;
```

### 5. Built-in Currency & Compact Formatting (Intl)

**Zero-Library Localization:**

```javascript
new Intl.NumberFormat('en-US', {
  style: 'currency', currency: 'USD'
}).format(1299.5);
```

**Output:**

```text
$1,299.50
```

### 6. Key Takeaways

- ✅ Compute currency as integer cents (`1999`) — never raw float dollars.
- ✅ Prefer `Number.isNaN()` and `Number.isFinite()` over legacy global functions.
- ✅ Format prices/numbers cleanly using native `Intl.NumberFormat`.

---

## Page 6 — Operators, ?? & ?. Chaining

*Strict ===, Nullish Coalescing ??, Optional Chaining ?. & Short-Circuit Logic*

### 1. Strict === vs Loose == (Never Use ==!)

**== Triggers Shocking Coercion Bugs:**

```javascript
0 == '';        // true!  | 0 === '';       // false
'0' == false;   // true!  | '0' === false;  // false
[] == ![];      // true!  | NaN === NaN;    // false
Object.is(NaN, NaN); // true! (Also detects -0)
```

**Output:**

```text
true / false
```

> [!NOTE]
> Exception: `x == null` cleanly checks `x === null || x === undefined`, though `x ?? ...` is even cleaner!

### 2. Nullish Coalescing (??) Beats || Bug!

**?? Only Falls Back on null / undefined:**

```javascript
const count = 0;
count || 10;  // 10  (BUG! 0 is treated as missing!)
count ?? 10;  // 0   (Preserves 0, '', and false!)
```

**Output:**

```text
10 | 0
```

- ✅ Always use **`??`** for defaults when `0`, `false`, or `''` are valid values!

### 3. Optional Chaining (?.) Stops Crashes Cleanly

**Properties, Methods & Dynamic Arrays:**

```javascript
const city = user?.address?.city ?? 'Unknown';
const first = items?.[0];
const res = config.onSave?.(); // Calls ONLY if function!
```

- If left side is `null`/`undefined`, short-circuits immediately to `undefined` instead of throwing `TypeError`!

### 4. Logical Assignment Operators (ES2021)

**Compact In-Place Defaults:**

```javascript
opts.timeout ??= 5000; // Assigns if null/undefined
user.bio     ||= 'N/A';  // Assigns if falsy
user.active  &&= check(); // Assigns only if truthy
```

### 5. Short-Circuiting && and Ternary ? :

**Ternary & Conditional Execution:**

```javascript
const badge = isAdmin ? 'Admin' : 'Member';
isReady && startApp(); // Runs right side only if truthy
```

### 6. Key Takeaways

- ✅ Default to **`===`** and **`!==`** everywhere (only rare exceptions).
- ✅ Combine **`?.`** + **`??`** cleanly: `user?.plan ?? 'free'`.
- ✅ Avoid chained nested ternaries (`a ? b : c ? d : e`) — use helper fns!

---

## Page 7 — Control Flow & Loops

*Guard Clauses, switch Fallthrough, for...of vs for...in & Break/Continue*

> [!TIP]
> Always loop Arrays with for...of (values) — NEVER for...in (which loops string keys including inherited properties)!

### 1. Guard Clauses Flatten Nesting

**Early Return Pattern (Cleaner Functions):**

```javascript
function processOrder(order) {
  if (!order) return null;
  if (order.items.length === 0) throw new Error('Empty order');
  // Happy path sits flat at zero indentation!
  return chargeCard(order);
}
```

### 2. switch Statement & Fallthrough Trap

**Block-Scope Cases Safely:**

```javascript
switch (role) {
  case 'admin':
  case 'owner': return 'full';
  case 'guest': {
    const msg = 'read-only';
    return msg;
  }
  default: return 'none';
}
```

### 3. for...of vs for...in (Critical Difference!)

| Loop | Iterates Over | Best Used For |
|---|---|---|
| for (const v of arr) | Values (elements) | Arrays, Strings, Sets, Maps, NodeLists |
| for (const k in obj) | Enumerable string KEYS | Plain object debugging ONLY (slow on Arrays!) |
| for (let i=0; i<n; i++) | Numeric indices | Backward loops, custom step counts, max speed |
| Object.entries(obj) | [key, value] pairs | Cleanest modern Object loop with for...of! |

### 4. Modern Index + Value Loop

**Use .entries() Cleanly:**

```javascript
for (const [i, item] of ['a','b'].entries()) {
  console.log(i, item); // 0 'a', 1 'b'
}
```

### 5. while vs do...while

**Entry vs Guaranteed 1-Pass:**

```javascript
while (queue.length > 0) {
  run(queue.shift());
}
let tries = 0;
do {
  tries++;
} while (!connect() && tries < 3);
```

### 6. break, continue & Labeled Loops

**Exit Nested Grid Loops Cleanly:**

```javascript
outer: for (const row of grid) {
  for (const cell of row) {
    if (cell === 99) break outer;
  }
}
```

### 7. Replacing Giant switch Tables

**O(1) Lookup Object / Map:**

```javascript
const statusMsg = {
  200: 'OK', 404: 'Missing'
}[code] ?? 'Unknown';
```

### 8. Async Iteration Sneak Peek

> [!NOTE]
> Wait for streamed chunks seamlessly inside loops using **`for await (const chunk of stream)`** — unlike `forEach()` which NEVER awaits async callbacks!

### 9. Common Loop Mistakes

- ❌ Using `arr.forEach(async ...)` expecting sequential awaits (`forEach` fires & forgets Promises!).
- ❌ Modifying array length while looping forward with index `i` (elements shift & get skipped!).

### 10. Key Points

- ✅ Use **`for...of`** for Arrays/Iterables; **`Object.entries()`** for Objects.
- ✅ Prefer **Early Return** guard clauses to flatten deep `if` trees.
- ✅ Never forget `break` (or `return`) inside `switch` cases.
- ✅ Avoid `forEach` when needing `break` or `await` — use `for...of`!

---

## Page 8 — Strings & Template Literals

*Immutability, Interpolation, Tagged Templates, Modern Methods & Unicode Emojis*

> [!TIP]
> All JS strings are immutable — methods like trim() and toUpperCase() ALWAYS return a new string!

### 1. Template Literals (`...${expr}...`)

**Clean Interpolation + Multi-Line Strings:**

```javascript
const price = 19.5, qty = 3;
const receipt = `Order Summary:
  Items: ${qty}
  Total: $${(price * qty).toFixed(2)}`;
console.log(receipt);
```

**Output:**

```text
Order Summary:
  Items: 3
  Total: $58.50
```

### 2. Tagged Template Functions

- Powers CSS-in-JS (`styled.div` templates), GraphQL tags & safe HTML escaping!

**Custom Escaping Tag:**

```javascript
function sql(strings, ...vals) {
  return strings[0] + vals[0];
}
```

### 3. High-Value Modern String Methods

| Method | Purpose | Result |
|---|---|---|
| 'hello'.at(-1) | Clean negative indexing | 'o' |
| str.includes('js') | Substring boolean check | true / false (beats indexOf!) |
| str.startsWith('https') / endsWith | Prefix/suffix validation | true / false |
| 'a-b-c'.replaceAll('-', '_') | Replace EVERY match (ES2021!) | 'a_b_c' (replace only did 1st!) |
| '5'.padStart(3, '0') | Fixed width padding | '005' |
| '  hi  '.trim() / trimStart() | Strip surrounding whitespace | 'hi' |

### 4. slice() vs substring() Rule

- ✅ Always pick **`str.slice(start, end)`** — supports clean negative indexes (`'abcdef'.slice(-3)` -> `'def'`)!
- ✅ Avoid legacy `substr()` (deprecated!).

### 5. Unicode & Emoji .length Trap!

**UTF-16 Code Units vs Code Points:**

```javascript
'\u{1F680}'.length;          // 2 (Rocket UTF-16 pair!)
[...'\u{1F680}'].length;     // 1 (True code point!)
'\u{1F44D}\u{1F3FC}'.length; // 4 (Skin-tone emoji!)
```

**Output:**

```text
2 | 1 | 4
```

> [!NOTE]
> Count real user-perceived characters safely in ES2022+ with **`new Intl.Segmenter()`**!

### 6. split() & join() Round-Trip

**Parse CSV / Build Slug:**

```javascript
'  My JS Post  '.trim()
  .toLowerCase().split(/\s+/).join('-');
```

**Output:**

```text
'my-js-post'
```

### 7. raw() & Repeated Strings

**No Backslash Escapes + Repeat:**

```javascript
String.raw`C:\new\test`; // 'C:\new\test'
'='.repeat(10);          // '=========='
```

### 8. Strings Are Immutable!

- `let s = 'cat'; s[0] = 'b';` silently fails (or throws `TypeError` in strict mode) — `'cat'` stays `'cat'`!

### 9. Common String Mistakes

- ❌ Calling `'a-b-c'.replace('-', '_')` expecting ALL dashes to change (only replaces FIRST; use `replaceAll`!).
- ❌ Slicing UTF-16 emojis with `.slice(0, 1)` producing corrupted half-surrogate chars!

### 10. Key Points

- ✅ Prefer backtick **template literals** (`${expr}`) over `+` concatenation.
- ✅ Use `.includes()`, `.startsWith()`, `.replaceAll()`, `.slice()`.
- ✅ Remember strings are immutable UTF-16 sequences.
- ✅ Use `[...str]` or `Intl.Segmenter` when slicing emojis/Unicode.

---

## Page 9 — Regular Expressions

*Flags (/g /i /u /d), Named Groups, Lookarounds & matchAll()*

> [!TIP]
> Beware /g stateful lastIndex on .test() — calling regex.test() twice in a row alternates true/false!

### 1. RegExp Flags You Actually Need

| Flag | Meaning |
|---|---|
| g | Global: find ALL matches (not just 1st) |
| i | Case-insensitive ('JS' == 'js') |
| m | Multiline: ^ and $ match each line |
| s | dotAll: . matches newline \n too |
| u / v | Full Unicode emoji & property classes! |
| d | Indices: match.indices[grp] start/end |

### 2. Essential Methods: test, matchAll & replace

**Extract Structured Matches With Named Groups:**

```javascript
const text = 'Order #102 ($45), Order #205 ($90)';
const re = /Order #(?<id>\d+) \(\$(?<amt>\d+)\)/g;
const rows = [...text.matchAll(re)].map(m => m.groups);
console.log(rows);
```

**Output:**

```text
[ { id: '102', amt: '45' }, { id: '205', amt: '90' } ]
```

### 3. Dynamic Replace With Callback Function

**Convert snake_case -> camelCase:**

```javascript
'user_first_name'.replace(/_([a-z])/g,
  (_, ch) => ch.toUpperCase()
);
```

**Output:**

```text
'userFirstName'
```

### 4. Lookahead (?=...) & Lookbehind (?<=...)

**Match Without Consuming Context:**

```javascript
'Price: $42, Tax: $5'.match(/(?<=\$)\d+/g);
```

**Output:**

```text
[ '42', '5' ]
```

- `(?=x)` positive lookahead; `(?!x)` negative lookahead.

### 5. Dynamic Pattern From Variables

**Use RegExp.escape (ES2025) Safely:**

```javascript
const safe = RegExp.escape(userInput);
const re = new RegExp(`\\b${safe}\\b`, 'i');
```

### 6. Quantifiers: Greedy vs Lazy (?)

**Stop Over-Matching Across Tags:**

```javascript
const html = '<b>One</b><b>Two</b>';
html.match(/<b>.*<\/b>/)[0];   // Whole string! (Greedy)
html.match(/<b>.*?<\/b>/)[0];  // '<b>One</b>' (Lazy!)
```

**Output:**

```text
'<b>One</b>'
```

### 7. Unicode Property Escapes (/u)

**Match Letters & Emojis (/u):**

```javascript
/^\p{Letter}+$/u.test('Café');  // true!
/\p{Emoji}/u.test('\u{1F680}'); // true!
```

### 8. Avoiding Catastrophic Backtracking

> [!NOTE]
> Never nest ambiguous quantifiers like `(a+)+$` on untrusted user input — freezes the single-threaded JS Event Loop (ReDoS)!

### 9. Regex /g + .test() Bug Trap!

**Don't Put /g on Boolean Validation:**

```javascript
const r = /js/g;
[r.test('js'), r.test('js')]; // Advances r.lastIndex!
```

**Output:**

```text
[ true, false ]
```

### 10. Common Regex Mistakes

- ❌ Putting `/g` on `if (/^\d+$/g.test(s))` causing intermittent failures.
- ❌ Parsing arbitrary nested HTML with regex (use DOMParser!).

### 11. Key Points

- ✅ Use `matchAll()` + named `(?<name>...)` groups cleanly.
- ✅ Prefer lazy `.*?` instead of greedy `.*` between delimiters.
- ✅ Omit `g` flag on `.test()` regexes unless resetting `lastIndex`.
- ✅ Prefer `.startsWith()` / `.includes()` when regex isn't needed.

---

## Page 10 — Arrays & ES2023 Methods

*Mutating vs Copy-Safe (toSorted/toReversed/with), at(), flat & Array.from*

> [!TIP]
> Calling nums.sort() WITHOUT a comparator sorts numbers as STRINGS ([10, 2] stays [10, 2]) — ALWAYS pass (a, b) => a - b!

### 1. Mutating vs Non-Mutating ES2023 Methods!

| Mutates In-Place! | Immutable Copy (ES2023!) | Example / Effect |
|---|---|---|
| arr.sort(cmp) | arr.toSorted(cmp) | Returns fresh sorted array (safe for React/Redux!) |
| arr.reverse() | arr.toReversed() | Returns reversed copy without touching arr |
| arr.splice(i, n, ...) | arr.toSpliced(i, n, ...) | Insert/remove at index cleanly as copy |
| arr[i] = val | arr.with(i, val) | Copy with element i replaced safely! |

### 2. Negative Indexing With .at()

**Cleaner Than arr[arr.length - 1]:**

```javascript
const list = [10, 20, 30];
[list.at(0), list.at(-1)];
```

**Output:**

```text
[ 10, 30 ]
```

### 3. Push/Pop vs Shift/Unshift Speed

- `push()` & `pop()` (end): **O(1) instant**.
- `unshift()` & `shift()` (front): **O(n) shifts every element!**

**Stack Operations:**

```javascript
const s = [1, 2];
s.push(3);    // [1, 2, 3]
s.pop();      // returns 3
```

### 4. Searching & Checking Elements

**Includes, Find & ES2023 findLast:**

```javascript
const nums = [5, 12, 8, 130];
nums.includes(12);            // true (handles NaN!)
nums.find(n => n > 10);       // 12
nums.findLast(n => n > 10);   // 130
nums.findIndex(n => n > 10);  // 1
```

### 5. Building & Flattening Arrays

**Array.from Range + flat():**

```javascript
// Create [1, 2, 3, 4, 5]:
Array.from({ length: 5 }, (_, i) => i + 1);
[[1, 2], [3, [4]]].flat(Infinity); // [1,2,3,4]
['hi ya', 'js'].flatMap(s => s.split(' '));
```

### 6. Numeric sort() Trap + Locale String Sort

**Always Supply Comparator!**

```javascript
[10, 2, 1].sort(); // [1, 10, 2]!
[10, 2, 1].toSorted((a, b) => a - b);
['b','A','c'].toSorted(
  (a, b) => a.localeCompare(b)
);
```

**Output:**

```text
[ 1, 10, 2 ] | [ 1, 2, 10 ]
```

### 7. Deduplicate & Copy Cleanly

**One-Liner Unique Values:**

```javascript
const unique = [...new Set([1, 2, 2, 3, 1])];
// [1, 2, 3]
```

### 8. Sparse Array Hole Warning

> [!NOTE]
> Never write `new Array(5)` expecting `[undefined, ...]`; it creates 5 empty holes skipped by `map()`! Always use `Array.from({ length: 5 })` or `.fill(0)`.

### 9. splice() vs slice() Memory Trick

- **`slice(s, e)`:** Non-mutating copy (think: *slice* of cake leaves original pie? Actually copies slice cleanly!).
- **`splice(s, del, add)`:** Mutating in-place *surgery* (`toSpliced` copies!).

### 10. Common Array Mistakes

- ❌ Sorting state directly (`items.sort()`) inside React/Redux (mutates array in-place! Use `toSorted()`!).
- ❌ Testing equality via `a === b` (`[1] === [1]` is `false` — reference check!).

### 11. Key Points

- ✅ Adopt ES2023 **`toSorted`**, **`toReversed`**, **`toSpliced`**, **`with`**!
- ✅ Always pass `(a, b) => a - b` when sorting numbers.
- ✅ Use `.at(-1)` cleanly for last item and `[...new Set(arr)]` to dedupe.
- ✅ Generate arrays via `Array.from({ length: N }, ...)` cleanly.

---

## Page 11 — Array Pipelines (map/reduce)

*map, filter, reduce, some, every, ES2024 Object.groupBy & Chaining*

> [!TIP]
> Use filter().map() for clarity, reduce() when folding to one value, and Object.groupBy() (ES2024) for grouping!

### 1. Visualizing Functional Transformations

```mermaid
flowchart LR
    N0["Input [5 items] — Raw Array"] --> N1[".filter(fn) — [3 matching]"]
    N1 --> N2[".map(fn) — [3 transformed]"]
    N2 --> N3[".reduce(fn, 0) — Single Result"]
```

### 2. map() — 1-to-1 Transform

**Transform Every Element:**

```javascript
const users = [{id:1,n:'Ada'},{id:2,n:'Bob'}];
users.map(u => u.n.toUpperCase());
```

**Output:**

```text
[ 'ADA', 'BOB' ]
```

### 3. filter() — Keep Matching Items

**Keep Truthy Callback Items:**

```javascript
[0, 12, null, 25].filter(Boolean);
users.filter(u => u.id > 1);
```

**Output:**

```text
[ 12, 25 ] | [{id:2, n:'Bob'}]
```

### 4. reduce() — Fold Array to Any Shape

**Sum With Initial Value 0:**

```javascript
const cart = [10, 25, 15];
cart.reduce((acc, x) => acc + x, 0);
```

**Output:**

```text
50
```

### 5. some() & every() Short-Circuit Booleans

**Stops Immediately on Verdict:**

```javascript
const ages = [19, 25, 16];
[ages.some(a => a < 18), ages.every(a => a >= 18)];
```

**Output:**

```text
[ true, false ]
```

- Quirk: `[].every(...)` vacuously returns `true`!

### 6. Clean ES2024 Grouping: Object.groupBy()!

**Replaces Messy reduce() Boilerplate:**

```javascript
const items = [{cat:'fruit', n:'apple'}, {cat:'veg', n:'pea'}, {cat:'fruit', n:'pear'}];
const grouped = Object.groupBy(items, x => x.cat);
console.log(grouped.fruit.length, Object.keys(grouped));
```

**Output:**

```text
2 | [ 'fruit', 'veg' ]
```

- Also `Map.groupBy(items, fn)` when keys are Objects/Symbols rather than strings!

### 7. flatMap() = Filter + Map in One Pass!

**Skip Extra Array Allocation:**

```javascript
nums.flatMap(n => n > 0 ? [n * 2] : []);
// Only doubles positive items cleanly!
```

### 8. Common Pipeline Mistakes

- ❌ Forgetting `return` inside `{}` arrow body (`arr.map(x => { x * 2 })` gives `[undefined, ...]`).
- ❌ Omitting `initialValue` (`0`, `{}`) in `reduce()` — crashes with `TypeError` on empty arrays `[]`!
- ❌ Returning an object `{ a: 1 }` without parentheses: `x => ({ a: x })`!

### 9. Key Points

- ✅ `map()` for transforming; `filter()` for subsetting; NEVER `map()` just for side effects!
- ✅ Always pass an explicit `initialValue` to `.reduce()`.
- ✅ Use `Object.groupBy()` / `Map.groupBy()` (ES2024) for grouping.
- ✅ Short-circuit early checks cleanly using `.some()` & `.every()`.

---

## Page 12 — Objects & Cloning

*Computed Keys, Method Shorthand, Object.keys/entries, Object.hasOwn & structuredClone*

> [!TIP]
> Spread ({ ...obj }) is ONLY a shallow copy! Use native structuredClone(obj) (2022+) for true deep clones!

### 1. Object Literals & Modern ES6 Shorthands

**Shorthand Props, Methods & Computed Keys:**

```javascript
const role = 'admin', dyn = 'score';
const user = {
  name: 'Ada',
  role,                  // Shorthand role: role
  [dyn]: 99,             // Computed key -> score: 99
  greet() { return this.name; }
};
```

### 2. Inspection: keys, values, entries & fromEntries

**Transform Objects Like Arrays Cleanly:**

```javascript
const prices = { apple: 2, mango: 5 };
const doubled = Object.fromEntries(
  Object.entries(prices).map(([k, v]) => [k, v * 2])
);
console.log(Object.keys(prices), doubled);
```

**Output:**

```text
[ 'apple', 'mango' ] | { apple: 4, mango: 10 }
```

### 3. Safe Own-Property Check: Object.hasOwn()

**ES2022 Safe Successor to hasOwnProperty:**

```javascript
const data = Object.create(null); // No proto!
Object.hasOwn(data, 'id'); // Works cleanly!
// Note: 'toString' in {} -> true (checks prototype!)
Object.hasOwn({}, 'toString'); // false!
```

### 4. Shallow Copy Trap vs structuredClone()

| Method | Depth | Preserves Date/Map/Set? | Circular Refs? |
|---|---|---|---|
| const b = a | None (Same reference!) | N/A | N/A |
| { ...a } / Object.assign | Shallow (nested refs shared!) | By reference | Top-level only |
| JSON.parse(JSON.stringify(a)) | Deep (lossy!) | NO (Dates become strings, drops fn/Map) | Throws TypeError! |
| structuredClone(a) | True Deep Clone! | YES (Date, Map, Set, Uint8Array!) | YES (Handled cleanly!) |

### 5. Immutability Helpers: freeze & seal

| Method | Add Keys? | Edit Values? | Delete? |
|---|---|---|---|
| Object.preventExtensions() | No | Yes | Yes |
| Object.seal(obj) | No | Yes | No |
| Object.freeze(obj) | No | No (shallow!) | No |

### 6. Optional Dynamic Delete vs Clean Omit

**Prefer Non-Mutating Rest Omit Over delete:**

```javascript
// Fast & immutable:
const { password, ...safeUser } = dbUser;
// Mutating alternative: delete obj.temp;
```

### 7. Merging Configs Cleanly With Spread

**Later Keys Win Cleanly:**

```javascript
const cfg = { timeout: 5000, ...defaults, ...userCfg };
```

### 8. Dynamic Key Access: Dot vs Brackets

- `user.name` accesses literal `'name'`; `user[keyVar]` evaluates the variable `keyVar` dynamically!

### 9. Common Object Mistakes

- ❌ Assuming `{ ...state }` deep-clones nested arrays/objects (mutating `copy.tags.push()` still mutates `state.tags`!).
- ❌ Comparing two objects `{ a: 1 } === { a: 1 }` (`false` — distinct heap references!).

### 10. Key Points

- ✅ Use `Object.entries()` + `Object.fromEntries()` to filter/map Objects.
- ✅ Prefer `Object.hasOwn(obj, key)` instead of `in` or `.hasOwnProperty`.
- ✅ Clone deep graphs safely with **`structuredClone()`**.
- ✅ Exclude keys cleanly via destructuring: `const { secret, ...pub } = obj;`.

---

## Page 13 — Destructuring & Spread

*Array/Object Unpacking, Renaming, Nested Defaults, Swaps & ...Rest vs ...Spread*

> [!TIP]
> Destructuring defaults (= value) ONLY trigger when the property is strictly undefined — NOT on null!

### 1. Array Destructuring & Zero-Temp Swap!

**Positional Unpack + Skip + Swap:**

```javascript
const [first, , third = 99] = [10, 20];
let a = 1, b = 2;
[a, b] = [b, a]; // Atomic swap!
console.log(first, third, a, b);
```

**Output:**

```text
10 99 2 1
```

### 2. Object Destructuring, Rename & Defaults

**Extract, Rename (orig: local) & Nested Fallback:**

```javascript
const res = { user: { full: 'Ada' }, code: 200 };
const { user: { full: displayName }, role = 'guest', code } = res;
console.log(displayName, role, code);
```

**Output:**

```text
Ada guest 200
```

> [!NOTE]
> **Syntax Mnemonic:** Left of `:` is **Source Key**; right of `:` is **New Local Variable Name** (`{ id: userId }`).

### 3. Function Parameter Options Object Pattern!

**Readable Self-Documenting Named Arguments (= {} Fallback!):**

```javascript
function connect({ host = 'localhost', port = 5432, ssl = true } = {}) {
  return `${host}:${port} ssl=${ssl}`;
}
connect({ port: 3306 }); // 'localhost:3306 ssl=true'
connect();               // Works with zero args cleanly thanks to '= {}'!
```

### 4. Rest (...tail) vs Spread (...items)

| Operator | Role |
|---|---|
| Rest (Left side / fn params) | Gathers remaining items into an Array |
| Spread (Right side / fn call) | Expands iterable/obj into items |

### 5. Rest Pattern Examples

**Collect Tail Elements / Remaining Props:**

```javascript
const [head, ...rest] = [1, 2, 3, 4];
const sum = (...nums) => nums.reduce((a,b)=>a+b, 0);
console.log(head, rest, sum(1, 2, 3));
```

**Output:**

```text
1 [ 2, 3, 4 ] 6
```

### 6. Spread Pattern Examples

**Merge Arrays & Function Calls:**

```javascript
const merged = [0, ...arr1, ...arr2, 9];
Math.max(...merged);
const copy = { ...base, active: true };
```

### 7. Safe Nested Default Idiom

**Default Inner Object When Missing:**

```javascript
const { auth: { token = '' } = {} } = req;
// Safe even when req.auth is undefined!
```

### 8. Destructuring Into Existing Variables

**Wrap With () So { } Isn't a Code Block:**

```javascript
let x, y;
({ x, y } = { x: 10, y: 20 });
```

### 9. Common Destructuring Mistakes

- ❌ Omitting `= {}` in `function fn({ port = 80 })` -> calling `fn()` crashes with `Cannot destructure undefined`!
- ❌ Expecting `{ port = 80 } = { port: null }` to use `80` (`port` stays `null` — defaults only fire for `undefined`!).

### 10. Key Points

- ✅ Swap variables in one line: `[a, b] = [b, a]`.
- ✅ Always default parameter destructuring objects via `= {}`.
- ✅ Rename extracted keys cleanly with `{ oldKey: newName }`.
- ✅ Use Rest `...rest` to collect args and Spread `...arr` to merge copies.

---

## Page 14 — Map, Set & Weak Collections

*Why Map Beats Objects, Deduplication, ES2025 Set Algebra & WeakMap GC Caching*

> [!TIP]
> Use Set for O(1) uniqueness checks (way faster than array.includes!) and Map when keys are dynamic or non-strings!

### 1. Map vs Plain Object ({ }) Comparison

| Aspect | Map | Plain Object {} |
|---|---|---|
| Key Types | ANY (Objects, functions, numbers, strings) | Strings & Symbols ONLY (coerces keys!) |
| Key Order | Strictly insertion ordered | Integer-like keys sorted first! |
| Size Check | map.size (Instant O(1)) | Object.keys(obj).length (O(n)) |
| Prototype Collisions? | Zero! Clean empty map | 'toString' exists unless Object.create(null) |
| JSON Support | Requires [...map] conversion | Native JSON.stringify(obj) |

### 2. Map Core API Cleanly

**set / get / has / delete:**

```javascript
const cache = new Map();
cache.set(userObj, { score: 99 });
cache.get(userObj);  // { score: 99 }
cache.has(userObj);  // true
cache.size;          // 1
```

### 3. Set — Fast Unique Collection

**Dedupe & Fast O(1) Membership:**

```javascript
const tags = new Set(['js', 'web', 'js']);
tags.add('dom').has('web'); // true
console.log([...tags]);
```

**Output:**

```text
[ 'js', 'web', 'dom' ]
```

### 4. ES2025 Native Set Operations! (Node 22+ / Browsers)

**Built-in union, intersection, difference & symmetricDifference:**

```javascript
const a = new Set([1, 2, 3]), b = new Set([2, 3, 4]);
[...a.intersection(b)];          // Common elements
[...a.difference(b)];            // In a ONLY
[...a.union(b)];                 // All unique
a.isSubsetOf(b);                 // false
```

**Output:**

```text
[ 2, 3 ] | [ 1 ] | [ 1, 2, 3, 4 ] | false
```

### 5. WeakMap & WeakSet (Zero-Leak Object Metadata)

- Keys MUST be **Objects** (or unregistered Symbols). Held **weakly** — when no other reference points to that object, the **Garbage Collector** reclaims it automatically!
- Perfect for attaching private data or computed DOM metadata without causing memory leaks.

**Auto-Clean DOM Metadata:**

```javascript
const clicks = new WeakMap();
clicks.set(btnEl, 0); // Removed cleanly when btnEl is deleted!
```

### 6. WeakMap Restrictions

- Not iterable (no `.size`, no `.keys()`, no `for...of`) because GC timing is non-deterministic!

### 7. Performance Win: Set.has() vs Array.includes()

> [!NOTE]
> Checking 10,000 IDs inside a 10,000-item `Array.includes()` does ~100M checks (`O(n^2)`). Converting once to `new Set(ids)` and calling `.has()` drops to ~10k checks (**1000x faster**)!

### 8. Common Collection Mistakes

- ❌ Writing `map['key'] = val` instead of `map.set('key', val)` (attaches dead object property instead of Map entry!).
- ❌ `new Set([{id:1}, {id:1}]).size === 2` (distinct object references!).

### 9. Key Points

- ✅ Reach for **`Map`** whenever keys aren't static config fields.
- ✅ Reach for **`Set`** for O(1) lookups & unique collections.
- ✅ Use ES2025 `.intersection()`, `.difference()`, `.union()` natively.
- ✅ Use **`WeakMap`** to attach metadata to DOM nodes/objects leak-free.

---

## Page 15 — Functions & Arrow Syntax

*Declarations vs Expressions, Arrow Functions, Defaults, Rest Args & IIFE*

> [!TIP]
> When returning an object literal implicitly from an arrow function, wrap it in parens: x => ({ id: x })!

### 1. 3 Ways to Define Functions

| Style | Syntax | Hoisted? | Has Own this / new? |
|---|---|---|---|
| Declaration | function add(a, b) { return a + b; } | Yes (Full body) | Yes (Can construct) |
| Expression | const add = function(a, b) { ... }; | Only var/TDZ | Yes |
| Arrow Function | const add = (a, b) => a + b; | Only const TDZ | NO! Lexical this (clean!) |

### 2. Object Return Gotcha

**Wrap Returned Object in (...):**

```javascript
const bad  = id => { id };   // Block! returns undefined
const good = id => ({ id }); // Object literal!
console.log(bad(5), good(5));
```

**Output:**

```text
undefined { id: 5 }
```

### 3. Default Parameters (Lazy Evaluated!)

**Evaluated Fresh on Every Call:**

```javascript
function log(msg, ts = Date.now()) {
  return `[${ts}] ${msg}`;
}
// Parameters left-to-right can reference earlier params:
function rect(w, h = w * 2) { return w * h; }
```

### 4. Rest Args (...args) Replaces Legacy arguments

- Old `arguments` was array-like (missing `.map()`, missing in arrow functions!). Always use **`...args`** — a real Array!

**Real Array Rest Parameter:**

```javascript
const tagAll = (prefix, ...items) => items.map(x => `${prefix}:${x}`);
console.log(tagAll('js', 'map', 'set'));
```

**Output:**

```text
[ 'js:map', 'js:set' ]
```

### 5. First-Class & Higher-Order Functions

**Functions Passed & Returned Like Data:**

```javascript
const makeMultiplier = k => n => n * k;
const triple = makeMultiplier(3);
triple(10); // 30
```

### 6. Pure Functions & Side-Effect Isolation

- ✅ **Pure:** Same inputs -> exact same output + zero external mutation (easy to cache & test!).

### 7. IIFE (Immediately Invoked Function Expression)

**Wrap Private Async Init in Classic Scripts:**

```javascript
(async () => {
  const cfg = await loadConfig();
})();
```

### 8. Arrow Functions CANNOT Be Constructors

- `const User = () => {}; new User();` throws `TypeError: User is not a constructor` — use `class` for constructors!

### 9. Common Function Mistakes

- ❌ Using arrow functions for object methods that rely on dynamic `this` (arrow inherits outer `this`!).
- ❌ Putting default parameter with mutable object `fn(arr = [])`? Safe in JS! (Unlike Python, JS re-evaluates `[]` on each call!)

### 10. Key Points

- ✅ Prefer `=>` arrow functions for callbacks & short transforms.
- ✅ Always wrap implicit returned objects as `x => ({ key: x })`.
- ✅ Replace `arguments` with true rest array `...args`.
- ✅ Prefer pure helper functions and keep side effects at boundaries.

---

## Page 16 — Closures & Lexical Scope

*Lexical Environment Capture, Private State Factories, Memoization & Classic Loop Bug*

> [!TIP]
> A closure lets an inner function keep live access to its outer function's variables even AFTER the outer function has returned!

### 1. What Is a Closure?

- **Lexical Scope:** Inner functions see variables declared where they were **written** (not where called!).
- When `outer()` finishes, its closed-over variables stay alive in a private **Closure Cell** attached to the returned inner function!

**Private Stateful Counter Without Classes:**

```javascript
function createCounter(start = 0) {
  let count = start; // Encapsulated privately!
  return () => ++count;
}
const next = createCounter(10);
console.log(next(), next());
```

**Output:**

```text
11 12
```

### 2. How Closure Memory Links

```mermaid
flowchart TB
    L0["createCounter(10) Returned"]
    L0 --> L1["next() Keeps Ref -> [[Scopes]]"]
    L1 --> L2["Closure Cell: { count: 12 }"]
```

### 3. Real-World Closure Pattern: Bank / API Factory

**Hidden Private Balance:**

```javascript
function wallet(bal) {
  return {
    deposit: n => (bal += n),
    read: () => bal,
  };
}
// Impossible to tamper with bal directly!
```

### 4. Real-World Pattern: Memoize & Once Wrapper

**Cache Expensive Calls Inside Closure Map:**

```javascript
function memoize(fn) {
  const cache = new Map();
  return x => cache.has(x) ? cache.get(x) : cache.set(x, fn(x)).get(x);
}
const sq = memoize(n => n * n);
console.log(sq(9), sq(9)); // Computes once!
```

**Output:**

```text
81 81
```

### 5. The Famous Interview Bug: for (var i) Loop!

**var Shares ONE Binding; let Creates Fresh Binding Per Iteration:**

```javascript
for (var i = 0; i < 3; i++) setTimeout(() => console.log('var:', i), 0);
for (let j = 0; j < 3; j++) setTimeout(() => console.log('let:', j), 0);
```

**Output:**

```text
var: 3, var: 3, var: 3   <-- Bug!
let: 0, let: 1, let: 2   <-- Fresh block scope per step!
```

### 6. Closures Live by Reference (Not Snapshot!)

> [!NOTE]
> Closures capture the **live variable binding**, NOT a frozen copy — updates to the outer variable are seen by all closures sharing that scope!

### 7. Memory Retention Warning

- Any long-lived closure (timer/event listener) keeps its parent scope variables alive — set large unused refs to `null` or keep scopes small!

### 8. Common Closure Mistakes

- ❌ Stale closure bug in React/timers: capturing initial `count` (`0`) inside `setInterval` instead of updating state functionally (`c => c + 1`).

### 9. Key Points

- ✅ Closures bundle **function + lexical environment** together.
- ✅ Powers private state, factories, memoization, currying & React hooks.
- ✅ Always use `let` inside `for` loops so each step has its own cell.
- ✅ Watch out for stale captured values inside long-lived listeners.

---

## Page 17 — Call Stack & Memory Engine

*Execution Context Phases, Scope Chain, Stack Overflow & V8 Mark-and-Sweep GC*

> [!TIP]
> Primitives & references live on the fast Stack/registers; Objects & Arrays live on the Heap and are cleaned by Mark-and-Sweep GC!

### 1. Call Stack (LIFO Execution Frames)

```mermaid
flowchart LR
    N0["main() — Frame 1 Pushed"] --> N1["greet() — Frame 2 Pushed"]
    N1 --> N2["upper() — Frame 3 Runs"]
    N2 --> N3["Pop -> Pop — Returns to main()"]
```

- JavaScript has **ONE Call Stack** — runs synchronously top-to-bottom until a frame pops.

### 2. Stack Overflow Crash

**Missing Base Case:**

```javascript
function boom() { return boom(); }
// RangeError: Maximum call stack size exceeded!
```

### 3. 2 Phases of Every Execution Context

| Phase | What JS Engine Does Before Running Line 1 |
|---|---|
| 1. Creation Phase | Allocates Scope Chain, resolves `this`, hoists `function` defs & allocates `let/const` (TDZ) / `var` (undefined). |
| 2. Execution Phase | Assigns actual variable values & runs statements line-by-line! |

### 4. Scope Chain Resolution

```mermaid
flowchart TB
    L0["Local Scope (x?)"]
    L0 --> L1["Outer Closure Scope"]
    L1 --> L2["Global Scope -> Error!"]
```

### 5. Heap Memory & Mark-and-Sweep Garbage Collection

1. **Roots:** Start from `globalThis`, active Call Stack frames & active Event listeners.
2. **Mark:** Recursively follow every reachable object/property reference.
3. **Sweep:** Free everything NOT reachable cleanly — even circular references (`a.ref = b; b.ref = a;`) get collected safely once unlinked from roots!

### 6. Pass by Value vs Object Reference

**Mutating Passed Object:**

```javascript
function edit(o, x) {
  o.k = 99; // Affects caller!
  x = 99;   // Local primitive ONLY!
}
let obj = {k:1}, num = 1;
edit(obj, num);
console.log(obj.k, num);
```

**Output:**

```text
99 1
```

### 7. TCO (Tail Call Optimization) Truth

- Only Safari JavaScriptCore implements ES6 TCO — V8/Node/Chrome do **NOT**, so convert giant 100k recursion to a `while` loop!

### 8. Common Execution Myths

- ❌ Believing circular refs leak memory in modern JS (Mark-and-Sweep collects unreachable cycles effortlessly!).
- ❌ Heavy synchronous loops (`while(true)`) blocking UI paint & clicks on the single Call Stack.

### 9. Key Points

- ✅ JS executes one frame at a time on its single **Call Stack**.
- ✅ Scope resolution climbs outward lexically until found or `ReferenceError`.
- ✅ Objects pass references **by value** (mutating props shows globally).
- ✅ Modern Mark-and-Sweep frees unreachable objects automatically.

---

## Page 18 — Mastering this, call & bind

*4 Dynamic this Rules, Arrow Lexical this, Lost Context Bug & Explicit Binding*

> [!TIP]
> this is determined by HOW a function is CALLED (except Arrow functions, which permanently inherit outer lexical this)!

### 1. The 4 Rules of Dynamic this (Priority Order!)

| Priority | Call Pattern | this Value Inside Function |
|---|---|---|
| 1. new | new User('Ada') | Freshly created instance object |
| 2. Explicit | fn.call(obj, a) / apply / bind | Explicitly passed `obj` |
| 3. Implicit | user.greet() | Object LEFT of the dot (`user`) |
| 4. Default | greet() | `undefined` (strict/ESM) or `globalThis` (sloppy) |

### 2. Arrow Functions Bypass All 4 Rules!

- ✅ Arrow `=>` has **NO own `this`**!
- ✅ It locks onto the enclosing scope's `this` cleanly (ideal inside `setTimeout` / callbacks!).

### 3. The Famous 'Lost this' Bug in Callbacks!

**Extracting Method Loses Dot Object:**

```javascript
const bot = {
  name: 'Rex',
  say() { return this?.name; }
};
const fn = bot.say;       // Detached from bot!
console.log(bot.say(), fn(), bot.say.bind(bot)());
```

**Output:**

```text
Rex undefined Rex
```

### 4. Fix Lost this Cleanly

**Arrow Wrapper or .bind():**

```javascript
// In DOM / Timer:
btn.addEventListener('click', () => bot.say());
// Or bound copy:
setTimeout(bot.say.bind(bot), 100);
```

### 5. call() vs apply() vs bind()

| Method | Executes Now? | Args Format | Mnemonic |
|---|---|---|---|
| fn.call(obj, a, b) | Yes (Immediate) | Comma-separated | **C**all = **C**omma |
| fn.apply(obj, [a, b]) | Yes (Immediate) | Array `[a, b]` | **A**pply = **A**rray (mostly replaced by `...spread`!) |
| fn.bind(obj, a) | NO (Returns new fn!) | Pre-set partial args | Locks `this` permanently! |

### 6. Arrow Inside Object Literal Trap!

**DON'T Use => as Top Object Method:**

```javascript
const dog = {
  name: 'Max',
  bark: () => this?.name
};
dog.bark(); // Inherits outer 'this'!
```

**Output:**

```text
undefined
```

### 7. Event Listener this in Browsers

- `el.addEventListener('click', function() { this })` sets `this === el` (`e.currentTarget`). An arrow listener uses outer scope instead — prefer `e.currentTarget` for clarity!

### 8. Common this Mistakes

- ❌ Passing class method directly (`onClick={this.save}`) losing `this` without binding/arrow.
- ❌ Thinking `bind()` mutates the original function (it returns a NEW bound function!).

### 9. Key Points

- ✅ Look left of the dot at call-time (`obj.fn()` -> `this === obj`).
- ✅ Never use arrow `=>` for top-level object methods needing `this`.
- ✅ Use arrow `=>` INSIDE methods (`arr.map(() => this.id)`) to preserve `this`!
- ✅ Use `.bind(ctx)` or arrow wrappers when passing methods as callbacks.

---

## Page 19 — Prototypes & Inheritance

*[[Prototype]] Delegation Chain, new Keyword, Object.create & Property Lookup*

> [!TIP]
> ES6 classes are clean syntactic sugar over JavaScript's native Prototypal Delegation engine!

### 1. How Prototype Lookup Walks Up the Chain

```mermaid
flowchart LR
    N0["user Instance — { name: 'Ada' }"] --> N1["User.prototype — { login() }"]
    N1 --> N2["Object.prototype — { toString() }"]
    N2 --> N3["null — End -> undefined"]
```

### 2. What the new Keyword Actually Does (4 Steps)

1. Creates a fresh empty object `{}`.
2. Links its hidden `[[Prototype]]` to `Fn.prototype`.
3. Calls `Fn(...)` with `this` bound to that new object.
4. Returns `this` automatically (unless fn returns an object!).

### 3. Object.create() Pure Prototypal Inheritance

**Create Object Inheriting Directly From Parent:**

```javascript
const animal = { speak() { return `${this.name} speaks`; } };
const dog = Object.create(animal);
dog.name = 'Rex';
console.log(dog.speak(), Object.getPrototypeOf(dog) === animal);
```

**Output:**

```text
Rex speaks true
```

### 4. Null-Prototype Safe Dictionaries

**Zero Object.prototype Keys:**

```javascript
const dict = Object.create(null);
// Safe from '__proto__' / 'constructor' collisions!
'toString' in dict; // false
```

### 5. __proto__ vs Object.getPrototypeOf()

- ✅ Use **`Object.getPrototypeOf(obj)`** (standard API) — avoid legacy `__proto__` getter/setter & NEVER mutate prototypes dynamically (`setPrototypeOf`) in hot paths (breaks V8 hidden classes!).

### 6. instanceof Operator Check

**Walks Prototype Chain:**

```javascript
[] instanceof Array;  // true
[] instanceof Object; // true
```

### 7. NEVER Extend Built-in Prototypes!

> [!NOTE]
> Adding `Array.prototype.last = ...` (Monkey Patching) collides with future ES standards & libraries — write standalone helper functions instead!

### 8. Common Prototype Mistakes

- ❌ Forgetting `new` when calling a legacy Constructor function (pollutes global or crashes!).
- ❌ Putting shared arrays `tags: []` on `Proto` instead of initializing per instance (all instances share ONE array!).

### 9. Key Points

- ✅ Methods belong on `.prototype` (shared once across 1M instances!).
- ✅ Use `Object.getPrototypeOf(x)` cleanly instead of `__proto__`.
- ✅ `Object.create(null)` builds collision-proof dictionaries.
- ✅ Modern code wraps prototypes cleanly inside ES6 `class` syntax.

---

## Page 20 — Modern Classes & #Private

*class, extends, super(), ES2022 #private Fields, static & Getters/Setters*

> [!TIP]
> Unlike TypeScript 'private' (compile-time only), JavaScript #private fields are 100% runtime-enforced by the engine!

### 1. Modern ES2022 Class Blueprint

**Class Fields, True #Private, Static & Getter:**

```javascript
class Account {
  #balance = 0;                 // True private field!
  static bank = 'OpenBank';
  constructor(owner, init = 0) {
    this.owner = owner;
    this.#balance = init;
  }
  deposit(n) { if (n > 0) this.#balance += n; }
  get balance() { return this.#balance; }
}
const a = new Account('Ada', 100); a.deposit(50);
console.log(a.balance, Account.bank);
```

**Output:**

```text
150 OpenBank
```

### 2. Testing Private Brand (#field in obj)

**Check Without Throwing (ES2022):**

```javascript
static isAcct(x) {
  return #balance in x;
}
// Reading a.#balance outside throws SyntaxError!
```

### 3. Inheritance: extends & super()

**Must Call super() BEFORE Using this in Subclass:**

```javascript
class SavingsAccount extends Account {
  constructor(owner, init, rate) {
    super(owner, init); // Calls parent constructor first!
    this.rate = rate;
  }
  deposit(n) { super.deposit(n + n * this.rate); }
}
```

### 4. Getters & Setters (get / set)

**Validate Assignments Cleanly:**

```javascript
class Box {
  #w = 1;
  set width(v) {
    if (v <= 0) throw new Error('Invalid');
    this.#w = v;
  }
  get width() { return this.#w; }
}
```

### 5. Static Blocks & Methods

**Utility Factories Without Instance:**

```javascript
class ID {
  static next = 1;
  static { console.log('Init once!'); }
  static make() { return ID.next++; }
}
```

### 6. Composition Over Deep Inheritance

- ✅ Prefer **flat modules + small functions/composition** (`has-a`) instead of 5-level `class A extends B extends C` trees!

### 7. Class Quirks Worth Knowing

- Classes run in **Strict Mode automatically** and are **NOT hoisted** like `function` declarations (TDZ applies!).

### 8. Auto-Bind Class Callbacks With Arrow Fields

**Preserve this on Method References:**

```javascript
class Button {
  label = 'Save';
  click = () => console.log(this.label);
} // Trade-off: 1 closure per instance
```

### 9. Common Class Mistakes

- ❌ Accessing `this` inside subclass `constructor` BEFORE `super(...)` (`ReferenceError`).
- ❌ Putting `_secret` underscore assuming privacy (`#secret` gives real privacy!).

### 10. Key Points

- ✅ Use **`#field`** & **`#method()`** for true runtime encapsulation.
- ✅ Always call `super()` before referencing `this` in subclasses.
- ✅ Attach helper factories to `static` class methods cleanly.
- ✅ Remember: small functions & plain objects often beat heavy classes in JS!

---

## Page 21 — Date, Time & Intl API

*Date Month Trap, ISO-8601 UTC Strings, Intl.DateTimeFormat, RelativeTime & Temporal*

> [!TIP]
> new Date(2026, 11, 12) is December (NOT November!) — JS Date constructor months are 0-indexed (0=Jan..11=Dec)!

### 1. Creating Dates & The Infamous 0-Month Bug!

**Use ISO Strings Instead of 0-Indexed Numbers:**

```javascript
new Date(2026, 0, 15).getMonth(); // 0 = Jan!
new Date('2026-12-12T10:30:00Z').toISOString();
Date.now(); // Current Unix ms epoch!
```

**Output:**

```text
2026-12-12T10:30:00.000Z
```

### 2. Zero-Library Formatting: Intl.DateTimeFormat

**Clean Timezone & Locale Formatting Built Into Browsers/Node:**

```javascript
const d = new Date('2026-12-12T17:00:00Z');
new Intl.DateTimeFormat('en-IN', {
  dateStyle: 'medium', timeStyle: 'short', timeZone: 'Asia/Kolkata'
}).format(d);
```

**Output:**

```text
12 Dec 2026, 10:30 pm
```

### 3. Humanized Relative Time ('2 days ago')

**Intl.RelativeTimeFormat Built-In:**

```javascript
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });
[rtf.format(-1, 'day'), rtf.format(2, 'hours')];
```

**Output:**

```text
[ 'yesterday', 'in 2 hours' ]
```

### 4. High-Precision Timers (performance.now)

**Monotonic Sub-ms Benchmark:**

```javascript
const t0 = performance.now();
doWork();
const ms = (performance.now() - t0).toFixed(2);
```

### 5. Parsing & Timezone Pitfalls

| Input | JS Parses As... |
|---|---|
| '2026-12-12' | UTC Midnight! (May show Dec 11 in US!) |
| '2026-12-12T00:00:00' | Local Timezone (Missing Z!) |
| '2026-12-12T00:00:00Z' | Exact UTC Instant! (Always include Z!) |

### 6. Immutability Warning: Dates Mutate!

- ❌ `d.setDate(d.getDate() + 7)` mutates `d` in place — clone via `new Date(d.getTime())` first!

### 7. Future Fix: Temporal API (Stage 3->4)

- Rolling into browsers (`Temporal.PlainDate`, `Temporal.ZonedDateTime`) — immutable, 1-indexed months & timezone-aware!

### 8. List & Plural Intl Helpers Bonus

**Natural Language Lists:**

```javascript
new Intl.ListFormat('en').format([
  'JS', 'HTML', 'CSS'
]); // 'JS, HTML, and CSS'
```

### 9. Common Date Mistakes

- ❌ Comparing dates directly (`d1 === d2` is ALWAYS `false` — compare `d1.getTime() === d2.getTime()`!).
- ❌ Assuming every day is `86_400_000 ms` across Daylight Saving Time jumps!

### 10. Key Points

- ✅ Store & send timestamps in **UTC ISO-8601 (`...Z`)** or epoch ms.
- ✅ Beware `new Date(y, m, d)` 0-indexed months & mutable setters!
- ✅ Use `Intl.DateTimeFormat` & `Intl.RelativeTimeFormat` instead of heavy Moment.js.
- ✅ Use `performance.now()` (not `Date.now()`) for elapsed timing.

---

## Page 22 — Errors & Debugging

*try/catch/finally, Custom Errors, Error cause (ES2022), DevTools & Stack Traces*

> [!TIP]
> Wrap low-level errors with new Error('msg', { cause: err }) (ES2022) so root debugging context is never lost!

### 1. try / catch / finally Execution Flow

**Guaranteed Cleanup in finally:**

```javascript
try {
  const data = JSON.parse(raw);
  if (!data.id) throw new ValidationError('Missing id');
  return data;
} catch (err) {
  console.error(err.name, err.message);
  throw err; // Re-throw if caller must handle!
} finally {
  hideLoadingSpinner(); // Runs even if return/throw!
}
```

### 2. Optional catch Binding (ES2019)

**Omit (err) When Unused:**

```javascript
let cfg = {};
try {
  cfg = JSON.parse(local);
} catch {
  cfg = defaults;
}
```

### 3. Built-In JavaScript Error Types

| Error Class | When Thrown |
|---|---|
| SyntaxError | Invalid code tokens or invalid JSON.parse string |
| ReferenceError | Reading undeclared variable or accessing TDZ let/const |
| TypeError | Reading prop on null/undefined or calling non-function |
| RangeError | Stack overflow recursion or new Array(-1) |
| AggregateError | Promise.any() when ALL input promises reject |

### 4. Chaining Root Errors With cause (ES2022)

**Preserve Original Stack:**

```javascript
try { await fetchUser(); }
catch (err) {
  throw new Error('Auth fail',
    { cause: err }
  );
}
```

### 5. Custom Error Subclasses

**Add HTTP Code & Metadata:**

```javascript
class HttpError extends Error {
  constructor(status, msg) {
    super(msg);
    this.name = 'HttpError';
    this.status = status;
  }
}
// err instanceof HttpError -> true!
```

### 6. Global Uncaught Safety Nets

**Telemetry Crash Hooks:**

```javascript
// Browser:
window.addEventListener('unhandledrejection',
  e => reportError(e.reason));
// Node.js:
process.on('unhandledRejection', logFatal);
```

### 7. DevTools Breakpoints > console.log

- ✅ Insert `debugger;` statement to pause execution automatically with DevTools open.
- ✅ Right-click line numbers for **Conditional Breakpoints** (`user.id === 42`)!

### 8. Throw Real Error Objects (Not Strings!)

- Never write `throw 'failed'` — strings lack `.stack` file/line traces! Always `throw new Error('failed')`.

### 9. Common Error Handling Mistakes

- ❌ Empty `catch (e) {}` swallowing real bugs silently without logging.
- ❌ Putting `try { setTimeout(() => { throw ... }) } catch` — sync `try/catch` CANNOT catch async callbacks!

### 10. Key Points

- ✅ Always `throw new Error(...)` (with `{ cause }` when rethrowing).
- ✅ Check `if (err instanceof CustomError)` cleanly in catch blocks.
- ✅ Never swallow exceptions silently in production `catch {}`.
- ✅ Register global `unhandledrejection` handlers for monitoring.

---

## Page 23 — Event Loop & Microtasks

*Call Stack, Web APIs, Microtask Queue (Promises) vs Macrotask Queue & Render Order*

> [!TIP]
> The Event Loop ALWAYS drains ALL Microtasks (Promise.then / await) BEFORE picking the next Macrotask (setTimeout) or Paint!

### 1. How Asynchronous JavaScript Works Under One Thread

```mermaid
flowchart LR
    N0["1. Call Stack — Sync JS Empty?"] --> N1["2. Microtasks — Promise / queueMicrotask"]
    N1 --> N2["3. Browser Paint — RAF & UI Frame"]
    N2 --> N3["4. 1 Macrotask — setTimeout / Click"]
```

### 2. Microtasks vs Macrotasks Priority Table

| Queue | Examples | Priority Rule |
|---|---|---|
| Synchronous Stack | Top-level code, function calls | Runs FIRST until completely empty! |
| Microtask Queue (VIP) | Promise.then / await, queueMicrotask | Drains 100% BEFORE next task or render! |
| Animation Frame | requestAnimationFrame (rAF) | Synced to monitor refresh (~16.6ms / 60fps) |
| Macrotask Queue (Tasks) | setTimeout, setInterval, DOM events, I/O | Runs ONE task per loop tick -> back to Microtasks! |

### 3. Why 0ms Timeout Isn't Instant

- `setTimeout(fn, 0)` schedules a Macrotask AFTER sync code, AFTER all pending Promises, plus browser min clamping (~4ms nested)!

### 4. The Classic Interview Execution Order Puzzle!

**Trace: Sync -> Microtasks -> Macrotask:**

```javascript
console.log('1: sync');
setTimeout(() => console.log('2: timeout'), 0);
Promise.resolve().then(() => console.log('3: promise'));
queueMicrotask(() => console.log('4: micro'));
console.log('5: sync end');
```

**Output:**

```text
1: sync
5: sync end
3: promise
4: micro
2: timeout
```

### 5. Yielding Long Tasks Cleanly

**Avoid Freezing UI (50ms+ Budget):**

```javascript
await scheduler.yield?.() 
  ?? new Promise(r => setTimeout(r, 0));
// Lets clicks & paint happen!
```

### 6. Microtask Starvation Hazard

> [!NOTE]
> Recursively scheduling `Promise.resolve().then(loop)` starves the Event Loop — no `setTimeout`, clicks, or screen repaints can EVER run!

### 7. Common Event Loop Mistakes

- ❌ Assuming `setTimeout(fn, 0)` runs before `Promise.resolve().then(...)` (Microtasks ALWAYS beat timers!).
- ❌ Blocking the main thread with heavy loops (parse/crypto — move to a Web Worker!).

### 8. Key Points

- ✅ Order: **Sync Stack -> ALL Microtasks -> Paint -> 1 Macrotask**.
- ✅ `async/await` continuations run on the **Microtask Queue**.
- ✅ Keep main-thread JS tasks under **50ms** for smooth 60fps UI.
- ✅ Use `requestAnimationFrame` for visual animations, never `setInterval`.

---

## Page 24 — Promises & Combinators

*Promise States, .then/.catch/.finally, Combinators (all / allSettled / race / any)*

> [!TIP]
> Use Promise.allSettled() when you want results from ALL requests even if one or two fail!

### 1. Promise State Lifecycle (Immutable Once Settled)

```mermaid
flowchart LR
    N0["Pending — Async Work Active"] --> N1["Fulfilled (resolve) — Calls .then(val)"]
    N1 --> N2["Rejected (reject) — Calls .catch(err)"]
    N2 --> N3[".finally() — Always Cleans Up"]
```

- Once Fulfilled or Rejected (**Settled**), a Promise's state NEVER changes again!

### 2. Creating & Wrapping Callbacks

**Promisify setTimeout Cleanly:**

```javascript
const sleep = ms => new Promise(
  resolve => setTimeout(resolve, ms)
);
await sleep(500);
```

### 3. Chaining Promises Flatly (Goodbye Callback Hell!)

**Always Return Next Promise:**

```javascript
fetchUser(1)
  .then(u => fetchOrders(u.id))
  .then(orders => render(orders))
  .catch(err => showError(err))
  .finally(() => stopSpinner());
```

### 4. The 4 Promise Combinators Compared!

| Combinator | Resolves When... | Rejects When... | Best Use Case |
|---|---|---|---|
| Promise.all(arr) | ALL fulfill ([values]) | ANY ONE fails (Fail-Fast!) | All data strictly required |
| Promise.allSettled(arr) | ALL finish (statuses) | NEVER rejects! | Independent widgets / batch emails |
| Promise.race(arr) | FIRST settles (win/fail) | First settles with reject | Request timeout vs fetch race! |
| Promise.any(arr) | FIRST fulfills | ALL fail (AggregateError) | Fastest CDN mirror win! |

### 5. Combinator Live Example

**Parallel Execution With all vs allSettled:**

```javascript
const p1 = Promise.resolve('OK');
const p2 = Promise.reject(new Error('Down'));
const res = await Promise.allSettled([p1, p2]);
console.log(res.map(r => r.status));
```

**Output:**

```text
[ 'fulfilled', 'rejected' ]
```

### 6. ES2024 Promise.withResolvers()

**Extract resolve/reject Cleanly:**

```javascript
const { promise, resolve, reject } =
  Promise.withResolvers();
// Great for events & streams!
```

### 7. Synchronous Promise Executor Note

- Code directly inside `new Promise((res, rej) => { ... })` executes **synchronously immediately** when constructed — only `.then()` callbacks are async!

### 8. Common Promise Mistakes

- ❌ Nesting `.then()` inside `.then()` instead of returning the inner Promise flatly!
- ❌ Forgetting `.catch()` on detached Promises (`UnhandledPromiseRejection` crashes Node.js!).

### 9. Key Points

- ✅ Promises represent an eventual future value cleanly without callback pyramids.
- ✅ Pick `Promise.all` for fail-fast parallel tasks, `allSettled` for partial tolerance.
- ✅ Remember executor functions run synchronously; `.then` queues a Microtask.
- ✅ Modern code awaits Promises cleanly via `async/await` (Next Page!).

---

## Page 25 — async / await Mastery

*Async Functions, try/catch, Sequential Waterfall Trap vs Parallel Promise.all*

> [!TIP]
> Writing await a(); await b(); executes in SERIES (2x slower!) — fire independent requests together via Promise.all([a(), b()])!

### 1. async / await Clean Foundation

- An `async` function **ALWAYS returns a Promise** (even `return 42` wraps cleanly into `Promise.resolve(42)`!).
- `await` pauses ONLY that `async` function cleanly while yielding the Call Stack to UI/events.

**Reads Like Sync Code, Executes Async:**

```javascript
async function loadDashboard(uid) {
  try {
    const user = await fetchUser(uid);
    return await fetchOrders(user.id);
  } catch (err) {
    return []; // Handles rejected fetch cleanly!
  }
}
```

### 2. Top-Level await in ESM

**Allowed Directly in ES Modules:**

```javascript
// config.js (type: "module")
const res = await fetch('/cfg.json');
export const cfg = await res.json();
```

### 3. THE #1 Async Trap: Waterfall vs Parallel!

**Don't Wait Serially When Calls Are Independent:**

```javascript
// SLOW (~1000ms total): user waits 500ms, THEN posts waits 500ms!
const user  = await getUser(id);
const posts = await getPosts(id);

// FAST (~500ms total!): BOTH HTTP requests fly simultaneously!
const [userFast, postsFast] = await Promise.all([getUser(id), getPosts(id)]);
```

### 4. Sequential Loops (for...of vs map)

**Strict Serial Order (Rate Limit Safe):**

```javascript
for (const url of urls) {
  const item = await fetchJson(url);
  results.push(item);
}
```

### 5. Parallel Batching (Promise.all + map)

**Run All Concurrent Fetch Calls:**

```javascript
const items = await Promise.all(
  ids.map(id => fetchUser(id))
);
```

### 6. Async Streams (for await...of)

**Consume Streaming Chunks:**

```javascript
for await (const line of stream) {
  processLine(line);
}
```

### 7. return vs return await Inside try/catch!

> [!NOTE]
> Inside `try { return await fn(); } catch (e) {}`, you **MUST** include `await` — bare `return fn()` exits the `try` block early so `catch` NEVER catches rejects!

### 8. Common async/await Mistakes

- ❌ `arr.forEach(async id => await save(id))` -> finishes IMMEDIATELY without waiting!
- ❌ Forgetting `await` on an `async` call (`const ok = isValid();` is a truthy Promise object!).

### 9. Key Points

- ✅ Pair independent `await` calls with `Promise.all([...])` for 2x–10x speed.
- ✅ Never use `forEach(async ...)` — use `for...of` (serial) or `Promise.all(map)` (parallel).
- ✅ Always use `return await ...` inside `try/catch` blocks.
- ✅ Every `async` function automatically wraps returns & throws in a Promise.

---

## Page 26 — Fetch API & HTTP

*GET/POST JSON, !res.ok Error Bug, AbortController Cancellation & FormData*

> [!TIP]
> fetch() ONLY rejects on network offline failures — HTTP 404 & 500 RESOLVE normally! ALWAYS check if (!res.ok)!

### 1. GET Request + Mandatory !res.ok Check!

**Two-Step Await (Headers -> Body Stream):**

```javascript
async function getUser(id) {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) {
    throw new Error(`HTTP ${res.status} ${res.statusText}`);
  }
  return res.json(); // Also: .text(), .blob(), .arrayBuffer()
}
```

### 2. HTTP Lifecycle Flow

```mermaid
flowchart LR
    N0["fetch(url)"] --> N1["Check — res.ok?"]
    N1 --> N2["Await — res.json()"]
```

- Works natively in BOTH Browsers AND Node.js 18+!

### 3. POST JSON With Headers

**Send JSON Payload Cleanly:**

```javascript
const res = await fetch('/api/orders', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ item: 'book', qty: 2 }),
});
```

### 4. Cancel Stale Requests & Timeouts (AbortController)

**Search Typeahead Cancel + Built-In AbortSignal.timeout():**

```javascript
// 1. Built-in 5s timeout (Modern Browsers + Node):
const res = await fetch('/api/slow', { signal: AbortSignal.timeout(5000) });

// 2. Manual cancel (e.g. user types next letter or component unmounts):
const ctrl = new AbortController();
fetch('/api/search?q=js', { signal: ctrl.signal });
ctrl.abort(); // Aborts immediately (throws DOMException 'AbortError')!
```

### 5. File Upload via FormData (No Manual Content-Type!)

**Let Browser Set Multipart Boundary:**

```javascript
const fd = new FormData();
fd.append('avatar', fileInput.files[0]);
await fetch('/upload', {
  method: 'POST', body: fd
}); // NEVER set Content-Type header here!
```

### 6. Cookies & Auth Credentials Option

| credentials: | Behavior |
|---|---|
| 'same-origin' | Default: sends cookies on same origin |
| 'include' | Sends cross-origin cookies (needs CORS header!) |
| 'omit' | Never sends or stores cookies |

### 7. Safe Retry With Exponential Backoff

- Retry idempotent `GET` on `503`/`429` (`100ms -> 200ms -> 400ms`), NEVER blind-retry non-idempotent `POST /pay`!

### 8. Checking Content-Type Before res.json()

> [!NOTE]
> If an API crashes returning HTML (`502 Bad Gateway`), calling `res.json()` throws `Unexpected token '<'` — always inspect `if (!res.ok)` first!

### 9. Common Fetch Mistakes

- ❌ Forgetting `if (!res.ok)` (404 server errors silently pass to `res.json()`!).
- ❌ Setting `'Content-Type': 'multipart/form-data'` manually on `FormData` (strips boundary & breaks upload!).

### 10. Key Points

- ✅ Always verify `if (!res.ok) throw ...` right after `await fetch()`.
- ✅ Serialize JSON bodies via `JSON.stringify` + `application/json` header.
- ✅ Protect UX cleanly with `AbortSignal.timeout(ms)` / `AbortController`.
- ✅ Never set `Content-Type` manually when posting `FormData`.

---

## Page 27 — DOM Manipulation

*querySelectorAll, createElement, DocumentFragment, textContent vs innerHTML (XSS!) & dataset*

> [!TIP]
> ALWAYS use el.textContent for untrusted user text — assigning user strings to innerHTML opens instant XSS attacks!

### 1. Browser DOM Tree Hierarchy

```mermaid
flowchart TD
    P["document (Root)"] --> C0["<head>"]
    P --> C1["<body>"]
    P --> C2["<script>"]
```

- DOM parses HTML into a live mutable JS object tree.

### 2. Selecting DOM Elements Cleanly

| Selector Method | Accepts | Returns | Live/Static? |
|---|---|---|---|
| document.querySelector('.btn') | Any CSS selector | First Element or null | Snapshot |
| el.querySelectorAll('li.active') | Any CSS selector | NodeList (has .forEach!) | Static (Predictable!) |
| el.closest('.card') | Parent CSS selector | Nearest ancestor or null | Awesome for clicks! |
| document.getElementById('nav') | ID string (no #) | Element or null | Fastest O(1) ID lookup |

### 3. textContent vs innerHTML (Security Critical!)

**Prevent XSS Injection Cleanly:**

```javascript
const title = document.querySelector('h1');
// SAFE: Escapes <tags> literally:
title.textContent = userComment;
// DANGEROUS on untrusted strings:
// title.innerHTML = userComment;
```

### 4. Building & Batch-Inserting Nodes Fast

**DocumentFragment Avoids N Repaints/Reflows:**

```javascript
const frag = document.createDocumentFragment();
for (const item of items) {
  const li = document.createElement('li');
  li.textContent = item.label;
  li.dataset.id = item.id; // Sets data-id="..."!
  frag.append(li);         // Modern append() accepts multiple nodes/text!
}
ul.replaceChildren(frag);  // Clean 1-shot DOM update!
```

### 5. classList & Inline Style Control

**Toggle CSS Classes Cleanly:**

```javascript
card.classList.add('open', 'active');
card.classList.remove('hidden');
card.classList.toggle('dark', isDark);
card.classList.contains('active');
```

### 6. Data Attributes (dataset)

**HTML data-user-id -> JS userId:**

```javascript
// <button data-user-id="7">Edit</button>
btn.dataset.userId; // '7' (camelCase!)
btn.dataset.role = 'admin';
```

### 7. Avoiding Layout Thrashing!

> [!NOTE]
> Never interleave DOM writes (`el.style.width=...`) then reads (`el.offsetHeight`) inside a loop — batch all reads first, then batch all writes!

### 8. insertAdjacentHTML / Element

- `el.insertAdjacentElement('beforeend', node)` inserts cleanly without wiping existing child event listeners like `innerHTML +=` does!

### 9. Common DOM Mistakes

- ❌ Writing `list.innerHTML += '<li>New</li>'` (parses & destroys ALL child state & listeners inside `list`!).
- ❌ Calling DOM selectors before HTML loads (fix: put `<script defer>` or `type="module"`!).

### 10. Key Points

- ✅ Default to `querySelector` / `querySelectorAll` + `.closest()`.
- ✅ Always assign user text via **`textContent`** (never raw `innerHTML`).
- ✅ Use **`classList`** & **`dataset`** cleanly instead of messy string concatenation.
- ✅ Batch multi-node inserts using `DocumentFragment` & `.replaceChildren()`.

---

## Page 28 — Events & Delegation

*Bubbling & Capturing, target vs currentTarget, Delegation Pattern, Debounce & Throttle*

> [!TIP]
> Attach ONE listener on a parent container with e.target.closest('.item') instead of 500 listeners on individual rows!

### 1. DOM Event Propagation Lifecycle (3 Phases)

```mermaid
flowchart LR
    N0["1. Capture Phase — window -> target"] --> N1["2. Target Phase — Clicked Element"]
    N1 --> N2["3. Bubble Phase — target -> window!"]
```

- `addEventListener` triggers in the **Bubble Phase** by default (`{ capture: true }` intercepts during capture!).

### 2. e.target vs e.currentTarget

| Property | Points To... |
|---|---|
| e.target | Deepest clicked element (`<span>` icon!) |
| e.currentTarget | Element holding listener (`<ul>`) |

### 3. The Event Delegation Power Pattern!

**Handles Clicks on Dynamic Future Items Automatically:**

```javascript
todoList.addEventListener('click', e => {
  const delBtn = e.target.closest('[data-delete]');
  if (!delBtn) return; // Clicked elsewhere inside ul!
  const row = delBtn.closest('li');
  deleteTodo(row.dataset.id);
});
```

### 4. Listener Options & Cleanup

**once, passive & AbortSignal:**

```javascript
const ac = new AbortController();
win.addEventListener('scroll', onScroll,
  { passive: true, signal: ac.signal }
);
ac.abort(); // Removes listener cleanly!
```

### 5. preventDefault() vs stopPropagation()

- **`e.preventDefault()`:** Stops browser default action (form reload, link jump, right-click menu).
- **`e.stopPropagation()`:** Stops event bubbling upward to parent listeners.

### 6. Debounce vs Throttle (Performance Helpers)

**Debounce (Search Box: Wait Until User Pauses Typing):**

```javascript
function debounce(fn, ms = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
searchInput.addEventListener('input', debounce(fetchResults, 300));
```

### 7. Custom Events for Decoupled UI

**Dispatch & Listen Anywhere:**

```javascript
el.dispatchEvent(new CustomEvent(
  'cart:add', { bubbles: true, detail: { id: 9 } }
));
```

### 8. Common Event Mistakes

- ❌ Checking `e.target.matches('button')` without `.closest()` (clicking `<svg>` icon inside button misses!).
- ❌ Passing `onClick()` WITH parens `addEventListener('click', save())` (calls immediately on load instead of on click!).

### 9. Key Points

- ✅ Use **Event Delegation** (`parent` + `e.target.closest(...)`) cleanly.
- ✅ Debounce search inputs; throttle scroll/resize handlers.
- ✅ Clean up window listeners with `{ signal: abortCtrl.signal }`.
- ✅ Keep `passive: true` on touch/scroll handlers for 60fps scroll.

---

## Page 29 — Forms, URLs & Web Storage

*FormData API, Constraint Validation, URLSearchParams, localStorage vs Cookies*

> [!TIP]
> NEVER store Auth JWTs inside localStorage if XSS risk exists — prefer HttpOnly Secure SameSite cookies!

### 1. Extracting Entire Forms in 2 Lines: FormData!

**Clean Submit Handler Without Querying Every Input:**

```javascript
form.addEventListener('submit', async e => {
  e.preventDefault(); // Prevent full page refresh!
  const payload = Object.fromEntries(new FormData(e.target));
  await fetch('/api/signup', {
    method: 'POST', headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(payload),
  });
});
```

### 2. Multi-Select Checkbox Gotcha

> [!NOTE]
> `Object.fromEntries(fd)` keeps only the LAST value for duplicate keys (`<input type="checkbox" name="tags">`) — use `fd.getAll('tags')` for multi-values!

### 3. Browser Storage Compared

| Store | Capacity | Lifetime | JS Access | Sent to Server? |
|---|---|---|---|---|
| localStorage | ~5–10 MB | Forever (until cleared) | Yes (Sync strings) | No |
| sessionStorage | ~5–10 MB | Current browser tab ONLY | Yes (Sync strings) | No |
| Cookies (HttpOnly) | ~4 KB | Max-Age / Expires date | NO! (XSS Protected) | Yes (Every HTTP req) |
| IndexedDB | 100s MB+ | Persistent binary/objects | Async transactional | No |

### 4. Safe JSON Storage Wrapper

**Always Serialize + Try/Catch:**

```javascript
const save = (k, v) => {
  try { localStorage.setItem(k, JSON.stringify(v)); }
  catch {} // Quota / Private Mode!
};
```

### 5. URL & URLSearchParams API (Zero String Hacking!)

**Build & Parse Query Parameters Safely:**

```javascript
const u = new URL('https://shop.dev/items?sort=asc');
u.searchParams.set('tag', 'c# & js'); // Auto-encodes!
u.searchParams.append('page', '2');
console.log(u.toString());
```

**Output:**

```text
https://shop.dev/items?sort=asc&tag=c%23+%26+js&page=2
```

### 6. Custom Input Validation

**HTML5 + Custom Message:**

```javascript
pw2.setCustomValidity(
  pw1.value !== pw2.value
    ? 'Passwords must match' : ''
);
```

### 7. Cross-Tab Sync Event

- `window.addEventListener('storage', e => ...)` fires in OTHER open tabs automatically whenever `localStorage` changes (great for multi-tab logout/theme sync!).

### 8. Common Storage & Form Mistakes

- ❌ `localStorage.setItem('user', obj)` saves literally `'[object Object]'` (missing `JSON.stringify`!).
- ❌ Building URLs with template strings `` `?q=${q}` `` without encoding `#`, `&`, spaces -> use `URLSearchParams`!

### 9. Key Points

- ✅ Always call `e.preventDefault()` on SPA form `submit` listeners.
- ✅ Extract inputs cleanly via `new FormData(form)` (`getAll` for arrays).
- ✅ Build URLs safely with `new URL()` & `URLSearchParams`.
- ✅ Keep secrets in `HttpOnly` cookies; UI prefs (`theme`) in `localStorage`.

---

## Page 30 — Web APIs & Observers

*IntersectionObserver, ResizeObserver, MutationObserver, Clipboard, WebSockets & Workers*

> [!TIP]
> Use IntersectionObserver instead of heavy scroll listeners for lazy images, reveal animations & infinite scroll!

### 1. IntersectionObserver (Lazy Load & Infinite Scroll)

**Runs Off-Scroll-Loop With Zero Jank:**

```javascript
const io = new IntersectionObserver(entries => {
  for (const e of entries) {
    if (e.isIntersecting) {
      e.target.src = e.target.dataset.src;
      io.unobserve(e.target); // Stop watching once loaded!
    }
  }
}, { rootMargin: '200px' }); // Preload 200px early!
document.querySelectorAll('img[data-src]').forEach(img => io.observe(img));
```

### 2. 3 Modern DOM Observers

| Observer | Watches |
|---|---|
| Intersection | Viewport visibility |
| ResizeObserver | Element CSS box width/height |
| MutationObserver | DOM nodes / attributes added |

### 3. Web Workers: True Multi-Thread JS!

```mermaid
flowchart LR
    N0["Main UI Thread — 60fps DOM + Events"] --> N1["postMessage(data) — Async Message"]
    N1 --> N2["Worker Thread — Parse CSV / Crypto / AI"]
```

**Offload Heavy CPU Work (Zero UI Freeze):**

```javascript
const w = new Worker('/worker.js', { type: 'module' });
w.postMessage({ rows: bigCsv });
w.onmessage = e => renderChart(e.data);
```

### 4. Worker Sandbox Limits

- Workers CANNOT touch `document`, `window`, or DOM directly — communicate strictly via structured messages!

### 5. Real-Time WebSocket Client

**Two-Way Live Stream:**

```javascript
const ws = new WebSocket('wss://api.app/ws');
ws.onopen = () => ws.send('hello');
ws.onmessage = e => showChat(e.data);
```

### 6. Clipboard, Crypto & History API

**Modern Built-In Browser APIs:**

```javascript
await navigator.clipboard.writeText(code);
crypto.randomUUID(); // True RFC UUID v4!
history.pushState({}, '', '/items/42');
```

### 7. matchMedia() Responsive JS

**React to OS Dark Mode / Width:**

```javascript
const mq = matchMedia('(prefers-color-scheme: dark)');
mq.addEventListener('change', e => setTheme(e.matches));
```

### 8. WebSocket vs SSE (Server-Sent Events)

- Need AI token streaming / live stock tickers (server -> client only)? **`EventSource` (SSE)** auto-reconnects natively over plain HTTP!

### 9. Common Observer/API Mistakes

- ❌ Forgetting `observer.disconnect()` when SPA components unmount (memory leak!).
- ❌ Calling `navigator.clipboard.writeText()` over insecure `http://` or outside user click gesture (blocked!).

### 10. Key Points

- ✅ Replace `scroll` math with `IntersectionObserver` (`rootMargin`).
- ✅ Offload heavy parsing/image math to a **Web Worker**.
- ✅ Generate unique IDs natively via `crypto.randomUUID()`.
- ✅ Always `.unobserve()` / `.disconnect()` observers when done.

---

## Page 31 — Modules (ESM vs CJS)

*Named vs Default Exports, Static Tree-Shaking, Dynamic import(), Barrels & Node ESM*

> [!TIP]
> ES Modules (import/export) analyze statically at build time, enabling dead-code Tree Shaking — legacy require() cannot!

### 1. Named vs Default Exports (ESM)

**math.js & main.js Clean Module Wiring:**

```javascript
// math.js (Multiple named exports + optional 1 default)
export const PI = 3.14159;
export function add(a, b) { return a + b; }
export default class Calculator {}

// main.js
import Calc, { PI, add as sum } from './math.js';
import * as MathKit from './math.js';
```

### 2. Named Beats Default Rule

- ✅ Prefer **Named Exports** — IDE autocomplete, refactoring & strict spelling checks work everywhere!

### 3. ES Modules (ESM) vs CommonJS (CJS)

| Feature | ES Modules (Modern) | CommonJS (Legacy Node) |
|---|---|---|
| Syntax | import x from ... / export | require(...) / module.exports |
| Loading Phase | Static Parse-Time (Async) | Dynamic Runtime (Synchronous I/O) |
| Tree-Shaking | YES! Drops unused exports | No (Dynamic runtime object) |
| Browsers + Node | Native Everywhere! | Node ONLY (Needs bundler!) |
| Strict Mode | Always Strict Mode | Sloppy unless 'use strict' |

### 4. Browser Import Maps (No Build Step!)

**Map Bare Specifiers in HTML:**

```html
<script type="importmap">
{"imports":{"zod":"https://..."}}
</script>
```

### 5. Dynamic Lazy Code Splitting: import()

**Load Heavy Chart/PDF Library ONLY When User Clicks:**

```javascript
exportBtn.addEventListener('click', async () => {
  const { generatePdf } = await import('./pdf-export.js');
  generatePdf(reportData);
}); // Cuts initial bundle load size drastically!
```

### 6. Node.js ESM File Paths

**Use import.meta.url Instead of __dirname:**

```javascript
import { dirname } from 'node:path';
import { fileURLToPath } from 'node:url';
// Or Node 20.11+:
import.meta.dirname;
```

### 7. Watch Out for Barrel Files (index.js)!

> [!NOTE]
> Re-exporting 200 components inside one giant `index.js` (`export * from './...'`) can slow dev servers & cause circular import TDZ bugs — import specific modules directly!

### 8. Common Module Mistakes

- ❌ Omitting `.js` extension in native Browser/Node ESM imports (`import './utils'` fails; must write `'./utils.js'`).
- ❌ Trying to write `export default const x = 1` (SyntaxError! Either `export default 1` or `const x = 1; export default x`).

### 9. Key Points

- ✅ Standardize on **ESM (`import/export`)** across browsers & Node.
- ✅ Prefer **Named Exports** for refactor safety & tree-shaking.
- ✅ Lazy-load heavy features with async **`import()`**.
- ✅ Enable ESM in Node cleanly via `"type": "module"` in `package.json`.

---

## Page 32 — Generators & Symbols

*Iterator Protocol, function* & yield, Lazy Streams, Symbol Keys & Well-Known Symbols*

> [!TIP]
> Generators (function*) pause execution at yield, producing huge or infinite sequences lazily with near-zero memory!

### 1. How Generator Functions (function*) Pause & Resume

**Lazy Infinite ID Generator (Zero Array Allocated!):**

```javascript
function* idGen(start = 1) {
  let n = start;
  while (true) yield n++; // Pauses right here until .next()!
}
const ids = idGen(100);
console.log(ids.next().value, ids.next().value);
```

**Output:**

```text
100 101
```

### 2. Delegating Sub-Generators (yield*)

**Flatten Sub-Iterables:**

```javascript
function* both() {
  yield* [1, 2];
  yield* [3, 4];
}
[...both()]; // [1,2,3,4]
```

### 3. Iterator Protocol: Make Any Class Work in for...of!

**Define [Symbol.iterator]() Generator Method:**

```javascript
class Range {
  constructor(s, e) { this.s = s; this.e = e; }
  *[Symbol.iterator]() {
    for (let i = this.s; i <= this.e; i++) yield i;
  }
}
console.log([...new Range(3, 6)]);
```

**Output:**

```text
[ 3, 4, 5, 6 ]
```

### 4. Async Generators (Pagination!)

**Stream Pages Cleanly:**

```javascript
async function* fetchPages(url) {
  while (url) {
    const res = await fetchJson(url);
    yield* res.items;
    url = res.next;
  }
}
```

### 5. ES2025 Iterator Helpers! (Lazy .map / .filter / .take)

**Filter Infinite Generators Without Intermediate Arrays:**

```javascript
const first3Evens = idGen(1)
  .filter(n => n % 2 === 0)
  .map(n => n * 10)
  .take(3)
  .toArray();
console.log(first3Evens);
```

**Output:**

```text
[ 20, 40, 60 ]
```

### 6. Symbols: Collision-Proof Keys

**Unique Token Keys Hidden From Object.keys:**

```javascript
const META = Symbol('meta');
const obj = { [META]: 'secret', id: 1 };
Object.keys(obj); // ['id'] only!
```

### 7. Symbol() vs Symbol.for('key')

- `Symbol('x') === Symbol('x')` is **`false`** (always fresh!). `Symbol.for('x') === Symbol.for('x')` is **`true`** (global cross-realm registry!).

### 8. Common Iterator Mistakes

- ❌ Looping the same generator object twice (a generator is single-use once exhausted — call `genFn()` again!).
- ❌ Trying `[...infiniteGen()]` -> hangs & runs out of RAM without `.take(n)`!

### 9. Key Points

- ✅ Generators (`function*`) compute values lazily on demand.
- ✅ Implement `[Symbol.iterator]` cleanly so custom types support `...spread` & `for...of`.
- ✅ Use ES2025 Iterator `.filter().map().take()` cleanly in modern runtimes.
- ✅ Use `Symbol` keys for library metadata safe from name collisions.

---

## Page 33 — Proxy, Reflect & Reactivity

*Proxy Traps (get/set/has), Vue 3 Reactivity Secret, Reflect Forwarding & Descriptors*

> [!TIP]
> ALWAYS forward inside Proxy traps using Reflect.get / Reflect.set(target, prop, val, receiver) so getters & private fields work!

### 1. How JavaScript Proxy Intercepts Operations

```mermaid
flowchart LR
    N0["Caller — proxy.price = -5"] --> N1["Handler Trap — set() Validates"]
    N1 --> N2["Reflect.set() — Updates Real Target"]
```

**Schema Validation Trap Example:**

```javascript
const user = new Proxy({ age: 20 }, {
  set(target, prop, val, receiver) {
    if (prop === 'age' && val < 0) throw new RangeError('Bad age');
    return Reflect.set(target, prop, val, receiver);
  }
});
```

### 2. How Vue 3 Reactivity Works!

- Wraps state in a `Proxy`: `get` **tracks** which UI component read `state.count`; `set` **re-renders** dependents automatically!

### 3. Python-Style Negative Array Indexing via Proxy

**Read arr[-1] Cleanly:**

```javascript
const neg = arr => new Proxy(arr, {
  get(t, p, r) {
    const idx = Number(p);
    return idx < 0 ? t[t.length + idx] : Reflect.get(t, p, r);
  }
});
const xs = neg(['a', 'b', 'c']);
console.log(xs[-1]);
```

**Output:**

```text
c
```

### 4. Most Useful Proxy Traps & Reflect Pairings

| Trap Hook | Intercepts | Matching Reflect Call |
|---|---|---|
| get(target, prop, rec) | Reading obj.prop or obj[prop] | Reflect.get(target, prop, rec) |
| set(target, prop, val, rec) | Writing obj.prop = val (must return boolean!) | Reflect.set(target, prop, val, rec) |
| has(target, prop) | 'secret' in obj checks | Reflect.has(target, prop) |
| deleteProperty(target, prop) | delete obj.prop | Reflect.deleteProperty(target, prop) |
| apply(fn, thisArg, args) | Calling proxied function fn(...) | Reflect.apply(fn, thisArg, args) |

### 5. Property Descriptors (Object.defineProperty)

**Fine-Grained Read-Only / Hidden Flag Control:**

```javascript
Object.defineProperty(cfg, 'VERSION', {
  value: '2.0', writable: false, enumerable: false, configurable: false
});
Object.getOwnPropertyDescriptor(cfg, 'VERSION');
```

### 6. Revocable Access Proxies

**Shut Down Plugin Access:**

```javascript
const { proxy, revoke } =
  Proxy.revocable(secret, h);
revoke(); // proxy.* now throws!
```

### 7. Why Proxy #Private Fields Need Care

> [!NOTE]
> Proxied classes with `#private` fields crash if `get` doesn't bind methods to `target` (`val.bind(target)`), because `#field` checks internal slot identity!

### 8. Common Proxy Mistakes

- ❌ Forgetting `return true` (or `return Reflect.set(...)`) inside `set` trap (throws `TypeError` in strict mode!).
- ❌ Putting Proxies inside ultra-tight 10M-iteration math loops (keep Proxies at state/API boundaries!).

### 9. Key Points

- ✅ Pair every `Proxy` trap cleanly with `Reflect.*` forwarding.
- ✅ Return boolean `true/false` cleanly from `set` & `deleteProperty`.
- ✅ For simple read-only snapshots, prefer `Object.freeze()` over Proxy.
- ✅ Great for reactive state, API mocks, logging & input validation.

---

## Page 34 — JSON & Serialization

*JSON.stringify/parse, Replacer & Reviver, Silent Drops, toJSON() & structuredClone*

> [!TIP]
> JSON.stringify silently DROPS undefined, functions & Symbol properties, converts Date to ISO string, and THROWS on BigInt & cycles!

### 1. What JSON.stringify Keeps, Converts or Crashes On!

| JS Value | JSON.stringify Output | Safety Note |
|---|---|---|
| string, finite num, bool, null | Exact JSON equivalent | NaN & Infinity become null! |
| undefined, Function, Symbol | Omitted (or null in Array!) | Never survives round-trip! |
| Date object | ISO String ('2026-12-12T...') | Needs reviver on parse to restore Date |
| Map / Set | '{}' (EMPTY object!!) | Convert to [...map] / [...set] first! |
| BigInt (10n) / Circular Ref | THROWS TypeError!! | Add .toString() / use structuredClone! |

### 2. Pretty Print & Redact Secrets

**Replacer Array + 2-Space Indent:**

```javascript
JSON.stringify(
  { id: 1, pw: '123', name: 'Ada' },
  ['id', 'name'],
  2
); // Drops 'pw' cleanly!
```

### 3. Safe Parsing + Date Reviver Function

**Safely Parse User JSON Without App Crash:**

```javascript
function safeParse(str, fallback = null) {
  try { return JSON.parse(str); }
  catch { return fallback; }
}
// Revive ISO strings or run transform on parse:
const d = JSON.parse('{"ts":"2026-12-12T00:00:00Z"}',
  (k, v) => k === 'ts' ? new Date(v) : v
);
console.log(d.ts instanceof Date);
```

**Output:**

```text
true
```

### 4. Custom .toJSON() Hook on Classes

**Control How JSON Sees Objects:**

```javascript
class SecretToken {
  #raw;
  constructor(t) { this.#raw = t; }
  toJSON() { return '***MASKED***'; }
}
```

### 5. Modern Deep Clone: structuredClone()

**Handles Cycles, Date, Map, Set & Nested Objects:**

```javascript
const orig = { when: new Date(), tags: new Set(['js']), nested: { ok: true } };
orig.self = orig; // Circular reference!
const copy = structuredClone(orig);
console.log(copy.when instanceof Date, copy.self === copy);
```

**Output:**

```text
true true
```

### 6. What structuredClone Throws On

- ❌ `DataCloneError` if cloning **Functions**, **DOM nodes**, or Symbols.

### 7. Base64 & UTF-8 Encoding Safely

- `btoa()`/`atob()` only handle ASCII/Latin1 and crash on emojis! Use `TextEncoder` + Uint8Array `toBase64()` (ES2025) / `Buffer` in Node.

### 8. Common Serialization Mistakes

- ❌ Unwrapped `JSON.parse(input)` crashing entire servers when malformed text arrives.
- ❌ Cloning objects with `JSON.parse(JSON.stringify(x))` and accidentally converting `Date` objects into strings!

### 9. Key Points

- ✅ Always wrap `JSON.parse()` in `try/catch` for untrusted input.
- ✅ Replace `JSON.parse(JSON.stringify(x))` clones with **`structuredClone(x)`**.
- ✅ Use `.toJSON()` on classes to mask secrets automatically.
- ✅ Convert `Map`/`Set`/`BigInt` explicitly before JSON encoding.

---

## Page 35 — Memory & Performance

*V8 Generational GC, 4 Classic Browser Memory Leaks, Heap Snapshots & Optimization*

> [!TIP]
> Most JS memory leaks aren't V8 bugs — they are forgotten setIntervals, window listeners, or Detached DOM Nodes still held in arrays/closures!

### 1. V8 Generational Garbage Collection

```mermaid
flowchart LR
    N0["1. Young Space (Scavenger) — Short-Lived ~1-16MB"] --> N1["Survives 2 GCs? — Promote!"]
    N1 --> N2["2. Old Space (Mark-Sweep) — Long-Lived Heap"]
```

- Temporary objects created inside functions die super cheaply in **Young Space**.

### 2. Keep Object Shapes Consistent!

- ✅ Initialize ALL object properties in constructor/factory in the **same order** so V8 reuses Hidden Classes!

### 3. The 4 Classic JavaScript Memory Leaks & Fixes

| Leak Pattern | How Memory Gets Trapped | Clean Prevention Fix |
|---|---|---|
| 1. Forgotten Intervals / Timers | setInterval callback keeps entire closure + UI state alive forever | Call clearInterval(id) on unmount / abort! |
| 2. Detached DOM Nodes | el.remove() deletes from page, BUT JS array/var still references el! | Null references or store per-node data inside WeakMap! |
| 3. Unremoved Global Listeners | window.addEventListener('resize', fn) stays even after route change | Remove cleanly with { signal: abortController.signal }! |
| 4. Unbounded In-Memory Caches | const cache = new Map() grows forever on long-running server! | Cap size (LRU eviction) or use WeakMap / TTL! |

### 4. Finding Leaks in Chrome DevTools

1. Open **DevTools -> Memory -> Heap Snapshot** -> Take Baseline (#1).
2. Open/close modal or navigate back-and-forth 5 times -> click Trash Can (Force GC).
3. Take Snapshot (#2) -> Filter **Comparison (`#1` vs `#2`)** or search **`Detached`**!

### 5. Modern WeakRef & Finalization

**Non-Retaining Cache Ref (ES2021):**

```javascript
const ref = new WeakRef(bigImg);
const img = ref.deref(); // undefined if GC'd!
```

### 6. Optimize Core Web Vitals (INP / LCP)

- Keep main-thread click handlers fast (**INP < 200ms**), defer heavy scripts, and virtualize 10,000-row lists!

### 7. Common Performance Mistakes

- ❌ Calling `delete obj.prop` in hot loops (de-optimizes V8 Hidden Class into slow dictionary lookup -> set `obj.prop = undefined`!).
- ❌ Scanning huge arrays with `.find()` inside loops (`O(n^2)`) instead of a `Map` index (`O(n)`).

### 8. Key Points

- ✅ Always clear `setInterval` & window listeners on view teardown.
- ✅ Store DOM metadata in **`WeakMap`** so removed nodes GC freely.
- ✅ Keep object property shapes consistent across instances.
- ✅ Profile real bottlenecks with DevTools Performance & Heap Snapshots BEFORE micro-optimizing!

---

## Page 36 — Security: XSS, CSP & CORS

*Defending XSS Sinks, CSP Headers, CORS Preflight Truth & Prototype Pollution*

> [!TIP]
> CORS is enforced by the BROWSER (not curl/Postman) to protect users — fix cross-origin blocks on the SERVER headers, not by disabling browser checks!

### 1. XSS (Cross-Site Scripting) & Dangerous DOM Sinks

- ❌ **Dangerous Sinks:** `el.innerHTML = userStr`, `document.write()`, `<a href='javascript:...'>`, `eval(userStr)`, `new Function(userStr)`!

- ✅ **Safe Fixes:** Always assign user text with **`el.textContent`**, validate URLs start with `https://` (`new URL(u).protocol`), or sanitize trusted rich HTML via **DOMPurify**!

### 2. Never Trust Client JS Checks Alone

> [!NOTE]
> Anyone can open DevTools and bypass client JS checks — ALWAYS enforce auth, pricing & role permissions on your **Backend API**!

### 3. How CORS Works (Browser Same-Origin Policy)

```mermaid
flowchart LR
    N0["app.site:3000 — POST + JSON"] --> N1["OPTIONS Preflight — Checks Server OK?"]
    N1 --> N2["Server Returns — Allow-Origin Header"]
    N2 --> N3["Browser Delivers — Response to JS"]
```

- **Rule:** Different scheme (`http/https`), domain, OR port (`:3000` vs `:8000`) = **Cross-Origin** requiring `Access-Control-Allow-Origin` from the server!

### 4. Content Security Policy (CSP)

**HTTP Header Blocks Inline XSS:**

```bash
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-rAnd0m';
```

### 5. Prototype Pollution Attack & Defense!

**Never Deep-Merge Untrusted Keys Without Blocking __proto__:**

```javascript
const BLOCKED = new Set(['__proto__', 'constructor', 'prototype']);
function safeMerge(target, src) {
  for (const [k, v] of Object.entries(src)) {
    if (BLOCKED.has(k)) continue; // Stops Object.prototype pollution!
    target[k] = v;
  }
}
```

### 6. Clickjacking & CSRF Protection

- ✅ Cookies: set **`HttpOnly; Secure; SameSite=Lax`**.
- ✅ Send `X-Frame-Options: DENY` (or CSP `frame-ancestors`).

### 7. Audit Dependencies Automatically

**Terminal — CLI Supply-Chain Check:**

```bash
$ npm audit
$ npm ci   # Exact lockfile hashes!
```

### 8. Common JS Security Mistakes

- ❌ Putting Stripe/OpenAI secret API keys inside frontend JS (`import.meta.env.VITE_*` ships publicly to every browser!).
- ❌ Setting `Access-Control-Allow-Origin: *` combined with `Access-Control-Allow-Credentials: true` (blocked by browsers!).

### 9. Key Points

- ✅ Prefer `el.textContent` (only sanitized HTML via DOMPurify when required).
- ✅ Never ship private API secrets in frontend browser bundles.
- ✅ Configure **CSP**, **CORS** headers & **`HttpOnly` SameSite cookies** on server.
- ✅ Guard dynamic object merges against `__proto__` / `constructor`.

---

## Page 37 — Node.js Essentials

*Built-In node: Prefixes, fs/promises, path, Streams pipeline, --env-file & Built-in HTTP*

> [!TIP]
> Always prefix core Node modules as 'node:fs/promises' & 'node:path' — faster resolution and crystal clear intent!

### 1. Browser vs Node.js Environment

| Capability | Browser | Node.js 22/24 |
|---|---|---|
| DOM (document, window) | Yes | No (Serverless/OS) |
| File System / OS Sockets | Sandboxed | Full (node:fs, node:net) |
| fetch, WebSocket, Crypto | Yes | Yes (Built-in!) |
| Native TypeScript Execution | Needs Vite/TS | Yes (Node 22.6+ type-strip!) |

### 2. Modern Async File & Path I/O (fs/promises)

**Cross-Platform Paths & Non-Blocking Reads:**

```javascript
import { readFile, writeFile } from 'node:fs/promises';
import path from 'node:path';

const cfgPath = path.join(import.meta.dirname, 'data', 'config.json');
const text = await readFile(cfgPath, 'utf8');
await writeFile('out.json', JSON.stringify({ ok: true }));
```

### 3. Streaming Multi-GB Files (pipeline)

**Constant Tiny RAM Usage Instead of Loading Whole 5GB File:**

```javascript
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';
import { pipeline } from 'node:stream/promises';

await pipeline(createReadStream('logs.txt'), createGzip(), createWriteStream('logs.txt.gz'));
```

### 4. Zero-Dep Env & Watch Mode!

**Terminal — Modern Node CLI Flags (20+):**

```bash
$ node --env-file=.env --watch app.js
$ node --test  # Built-in test runner!
```

### 5. Minimal Built-In HTTP Server (node:http)

**Production APIs Often Wrap Express / Fastify / Hono:**

```javascript
import http from 'node:http';
const srv = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ status: 'up', path: req.url }));
});
srv.listen(process.env.PORT || 3000);
```

### 6. Environment Variables Safely

**Fail Fast if Secret Missing:**

```javascript
const key = process.env.API_KEY;
if (!key) throw new Error('Missing API_KEY');
```

### 7. Sync I/O Rule in Servers

- `readFileSync()` is fine at **startup CLI init**, NEVER inside HTTP request handlers (blocks ALL concurrent users!).

### 8. Common Node Mistakes

- ❌ Joining paths with `'/'` strings (`dir + '/' + f`) breaking on Windows (`C:\...`) -> always use `path.join()`!
- ❌ Committing `.env` secrets or `node_modules/` to Git!

### 9. Key Points

- ✅ Use `node:*` imports (`node:fs/promises`, `node:path`, `node:crypto`).
- ✅ Stream large files with `stream/promises` `pipeline()` cleanly.
- ✅ Leverage Node 20–24 built-ins (`fetch`, `--watch`, `--env-file`, `--test`) first!
- ✅ Never run `*Sync()` calls inside active HTTP request paths.

---

## Page 38 — Bundlers, Vite & Tooling

*Vite (ESM Dev + Rollup), Tree-Shaking, Source Maps, ESLint Flat Config & Lockfiles*

> [!TIP]
> Modern bundlers like Vite serve unbundled native ESM in dev for instant startup, then bundle optimized assets for production!

### 1. Modern JS Build & Dev Pipeline

```mermaid
flowchart LR
    N0["Source Code — ESM / TS / JSX"] --> N1["Lint & Format — ESLint / Prettier"]
    N1 --> N2["Vite Dev (ESM) — Instant HMR!"]
    N2 --> N3["Prod Bundle — Tree-Shake + Minify"]
    N3 --> N4["dist/ + .map — Cached CDN Hash"]
```

### 2. Vite vs Webpack vs esbuild / Biome

| Tool | Primary Role | Why Popular |
|---|---|---|
| Vite | Dev Server + Prod Bundler | Millisecond HMR! Industry standard for React/Vue |
| esbuild / Rollup / Rolldown | Ultra-fast bundler / transpiler | Go/Rust native speeds powering Vite under the hood |
| Webpack / Turbopack | Configurable bundler | Huge legacy enterprise ecosystems + Next.js |
| ESLint + Prettier / Biome | Bug catcher + Code formatter | Consistent style + stops unused vars & hook bugs! |

### 3. Source Maps (.js.map)

- Maps minified production bundles (`a.b(e)`) back to readable original `.js/.ts` lines inside DevTools & Sentry!

### 4. ESLint Flat Config (eslint.config.js)

**ESLint v9+ Standard Setup:**

```javascript
import js from '@eslint/js';
export default [
  js.configs.recommended,
  { rules: { 'no-unused-vars': 'warn' } },
];
```

### 5. Lockfiles & Reproducible CI Installs

| Command | Use Where? |
|---|---|
| npm install | Local dev (updates package-lock.json) |
| npm ci | CI/Docker ONLY! Clean exact lock install |
| ^1.4.2 (Caret) | Allows compatible minor/patch (1.x.x) |

### 6. Vite Env Vars Rule

**Explicit Public Prefix Only:**

```javascript
// ONLY VITE_* vars reach browser:
const api = import.meta.env.VITE_API_URL;
```

### 7. Why Code Splitting Shrinks Initial Load

- Split Admin pages/heavy charts with lazy `import()` -> Vite outputs separate `.js` chunks loaded ONLY when visited!

### 8. Common Tooling Mistakes

- ❌ Deleting `package-lock.json` / `pnpm-lock.yaml` (breaks reproducible builds!).
- ❌ Putting `SECRET_KEY` into `VITE_` frontend `.env` (visible to anyone clicking View Source!).

### 9. Key Points

- ✅ Use **Vite** for fast modern web app scaffolding & production builds.
- ✅ Enforce **ESLint + Prettier** (or **Biome**) automatically in CI & save hooks.
- ✅ Always commit `package-lock.json` and run `npm ci` in CI pipelines.
- ✅ Monitor bundle sizes regularly & lazy-load rarely visited routes.

---

## Page 39 — Testing (Vitest & Playwright)

*AAA Pattern, Vitest / Node --test Assertions, Mocking Fetch, Fake Timers & E2E*

> [!TIP]
> Test observable user behavior (rendered UI text & returned outputs), NEVER brittle internal private implementation details!

### 1. Clean Unit Test Structure (Arrange - Act - Assert)

**Vitest / Jest Clean Expectation Style:**

```javascript
import { describe, it, expect } from 'vitest';
import { calcTotal } from './cart.js';

describe('calcTotal', () => {
  it('applies 10% discount over $100', () => {
    const items = [{ price: 60 }, { price: 60 }]; // Arrange
    const total = calcTotal(items);              // Act
    expect(total).toBe(108);                     // Assert
  });
});
```

### 2. Zero-Dep Node Built-In Test!

**node --test (No Packages Needed):**

```javascript
import test from 'node:test';
import assert from 'node:assert/strict';
test('adds', () => {
  assert.equal(1 + 2, 3);
});
```

### 3. Mocking Dependencies & Network Calls

**vi.spyOn & Stub Return Value:**

```javascript
import { vi } from 'vitest';
vi.spyOn(globalThis, 'fetch')
  .mockResolvedValue({
    ok: true,
    json: async () => ({ id: 7 }),
  });
// Test runs 1ms offline!
```

### 4. Fast-Forwarding Debounce Timers (Fake Timers)

**Test 5-Second Delay Without Actually Waiting 5 Seconds:**

```javascript
vi.useFakeTimers();
const fn = vi.fn();
const debounced = debounce(fn, 5000);
debounced(); debounced();
expect(fn).not.toHaveBeenCalled();
vi.advanceTimersByTime(5000); // Instant 5s time-travel!
expect(fn).toHaveBeenCalledTimes(1);
```

### 5. Playwright E2E Browser Testing

**Accessible Role Locators + Auto-Wait Assertions:**

```javascript
import { test, expect } from '@playwright/test';
test('user logs in cleanly', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('ada@dev.io');
  await page.getByRole('button', { name: 'Sign In' }).click();
  await expect(page.getByText('Welcome back')).toBeVisible();
});
```

### 6. Balanced Test Pyramid

```mermaid
flowchart TB
    L0["E2E Playwright (Critical Flows)"]
    L0 --> L1["Integration (API + Components)"]
    L1 --> L2["Unit Tests (Pure Logic & Edge Cases)"]
```

### 7. toBe() vs toEqual() Matchers

- `expect({a:1}).toBe({a:1})` FAILS (`Object.is` reference!). Always use **`.toEqual()`** for objects & arrays!

### 8. Common Testing Mistakes

- ❌ Forgetting `vi.restoreAllMocks()` / fake timer reset leaking mocks into other test files.
- ❌ Fragile CSS selectors (`div > span.x-42`) in Playwright instead of `getByRole()` / `getByLabel()`.

### 9. Key Points

- ✅ Use **Vitest** (or `node --test`) for fast unit & logic specs.
- ✅ Always use `.toEqual()` for object/array deep equality assertions.
- ✅ Mock flaky network calls & fast-forward timers cleanly in unit tests.
- ✅ Cover core checkout/auth flows end-to-end with **Playwright**.

---

## Page 40 — Clean JS Patterns

*Strategy Lookup Maps, Pub/Sub Event Bus, Factory Pattern, Composition & Pipelines*

> [!TIP]
> In JavaScript, first-class functions + plain Objects/Maps replace 80% of heavyweight Java/C# boilerplate class patterns cleanly!

### 1. Strategy Pattern Without Giant switch/if Trees

**Extensible Dispatch Dictionary:**

```javascript
const taxStrategy = {
  US: amt => amt * 0.08,
  EU: amt => amt * 0.20,
  UK: amt => amt * 0.20,
};
const getTax = (region, amt) => (taxStrategy[region] ?? (() => 0))(amt);
console.log(getTax('EU', 100));
```

**Output:**

```text
20
```

### 2. Factory Function (> Classes Often)

**Zero `this` / `new` Confusion:**

```javascript
function createLogger(ns) {
  return {
    info: m => console.log(ns, m),
  };
}
```

### 3. Tiny Pub/Sub Event Emitter (12 Lines!)

**Decoupled Observer Bus (Returns Clean Unsubscribe Hook):**

```javascript
function createBus() {
  const subs = new Map();
  return {
    on(evt, fn) {
      (subs.get(evt) ?? subs.set(evt, new Set()).get(evt)).add(fn);
      return () => subs.get(evt)?.delete(fn); // Unsubscribe!
    },
    emit: (evt, data) => subs.get(evt)?.forEach(fn => fn(data)),
  };
}
```

### 4. Singleton via ES Module Scope

- ES Modules execute **ONCE** and cache exports — exporting `export const db = initDb();` is already a clean singleton without boilerplate!

### 5. Composition Over Deep Inheritance

**Combine Small Behaviors Cleanly:**

```javascript
const canLog = s => ({ log: () => console.log(s.id) });
const makeUser = id => ({ id, ...canLog({ id }) });
```

### 6. Dependency Injection Without Containers

**Easy Offline Unit Testing:**

```javascript
async function register(email, mailer = realMailer) {
  await mailer.sendWelcome(email);
}
```

### 7. Immutable Reducer / State Transition

**Predictable State Updates:**

```javascript
const next = items.map(x =>
  x.id === id ? { ...x, done: !x.done } : x
);
```

### 8. Keep Code Stupid-Simple (KISS)

> [!NOTE]
> Don't add Factories-of-Factories when a 5-line pure function does the job — extract patterns ONLY when real duplication/variation demands it!

### 9. Common Architecture Mistakes

- ❌ Overusing inheritance (`Admin extends Staff extends User`) creating fragile coupling.
- ❌ Mutating shared global state across unrelated components instead of unidirectional updates.

### 10. Key Points

- ✅ Replace sprawling `if/switch` logic with **Strategy Object/Map** dispatch.
- ✅ Return cleanup `unsubscribe()` functions from observers & listeners.
- ✅ Inject API clients/clocks as optional default params for clean testing.
- ✅ Favor small pure functions & ESM module boundaries over heavy class trees.

---

## Page 41 — -> TypeScript Path

*Zero-Config // @ts-check JSDoc Types, Core TS Syntax, Unions & Narrowing*

> [!TIP]
> You can get 80% of TypeScript safety inside plain .js files TODAY simply by adding // @ts-check at line 1 + JSDoc comments!

### 1. Step 1: Instant Type Safety Inside Plain .js Files!

**Works With Zero Build Step Right Inside VS Code:**

```javascript
// @ts-check
/**
 * @param {{ id: number, name: string }} user
 * @returns {string}
 */
export function badge(user) {
  return `${user.id}: ${user.name.toUpperCase()}`;
  // Typo like user.naem shows instant red squiggle!
}
```

### 2. Why Teams Adopt TypeScript

- ✅ Catches `undefined.map` crashes at edit-time.
- ✅ 100% confident multi-file renames & API contracts.

### 3. Core TypeScript Primer (.ts Files)

**Interfaces, Unions & Generics Compile Away to Zero Runtime Code:**

```ts
type Status = 'pending' | 'paid' | 'failed';
interface Order { id: number; total: number; status: Status; note?: string; }

function formatStatus(order: Order): string {
  if (order.note) return order.note.trim(); // Narrowed from string | undefined!
  return order.status.toUpperCase();
}
```

### 4. TypeScript = JS + Static Types

```mermaid
flowchart TB
    L0["Write .ts / JSDoc"]
    L0 --> L1["tsc --noEmit Typecheck"]
    L1 --> L2["Strip Types -> Clean .js!"]
```

### 5. Use unknown Instead of any!

**Force Safe Runtime Check:**

```ts
function parse(raw: unknown) {
  if (typeof raw === 'string') {
    return raw.trim();
  }
  return '';
}
```

### 6. Validate External APIs (Zod / Valibot)

- TS checks vanish at runtime — validate untrusted `fetch()` / `req.body` payloads at runtime using **Zod** or **Valibot**!

### 7. Node 22.6+ Native Type Stripping!

**Terminal — Run .ts Directly in Modern Node:**

```bash
$ node app.ts  # Node 24 runs stripable TS directly!
```

### 8. 4-Step Incremental Migration

1. Enable `// @ts-check` in core utility `.js` files.
2. Add `tsconfig.json` (`strict: true`, `allowJs: true`).
3. Rename files `.js -> .ts` gradually module-by-module.
4. Keep runtime **Zod** checks at API boundaries.

### 9. Common Migration Mistakes

- ❌ Turning off `strictNullChecks` or sprinkling `as any` everywhere (defeats TypeScript!).
- ❌ Assuming TypeScript validates API JSON payloads at runtime (it doesn't!).

### 10. Key Points

- ✅ TypeScript is a **compile-time superset** of JavaScript.
- ✅ Start zero-friction with `// @ts-check` + JSDoc right inside `.js`.
- ✅ Prefer `unknown` + narrowing over `any`.
- ✅ Combine TypeScript with runtime validation (**Zod**) on network I/O.

---

## Page 42 — Gotchas & JS Mastery

*Top 10 Famous JS Gotchas Explained + ES2025 Feature Watch & Final Mastery Checklist*

> [!TIP]
> Mastering JS means knowing the spec quirks (==, sort(), this, Event Loop) so they NEVER surprise your production code!

### 1. Top 10 Famous JavaScript Gotchas Quick-Fix Table

| Gotcha Snippet | Surprising Output | Why & Clean Production Fix |
|---|---|---|
| 0.1 + 0.2 === 0.3 | false (0.30000000000000004) | IEEE 754 binary float -> use integer cents or Number.EPSILON |
| [10, 2, 1].sort() | [1, 10, 2] | Sorts UTF-16 strings by default -> nums.toSorted((a, b) => a - b) |
| ['1', '7', '11'].map(parseInt) | [1, NaN, 3] | map passes (val, index) as radix! -> .map(s => Number.parseInt(s, 10)) |
| typeof null | 'object' | 1995 spec tag bug -> check val === null explicitly |
| NaN === NaN | false | IEEE rule -> use Number.isNaN(x) or Object.is(a, b) |
| [] == ![] | true | Crazy coercion via ToNumber -> ALWAYS use strict === everywhere! |
| { ...nestedObj } | Shallow ONLY | Nested arrays/objs share refs -> use structuredClone(obj) |
| arr.forEach(async ...) | Does NOT wait! | forEach ignores returned Promises -> use for...of or Promise.all(map) |
| fetch('/404') | Resolves normally! | Only network failures reject -> check if (!res.ok) throw ... |
| new Date(2026, 12, 1) | Jan 1, 2027!! | Months are 0-indexed (0..11) -> always use ISO '2026-12-01'! |

### 2. ES2023–ES2025 Modern JS Highlights

- ✅ **ES2023 Immutable Arrays:** `.toSorted()`, `.toReversed()`, `.toSpliced()`, `.with()`, `.findLast()`.
- ✅ **ES2024 Powerups:** `Object.groupBy()`, `Map.groupBy()`, `Promise.withResolvers()`, `RegExp /v`.
- ✅ **ES2025 Spec Gems:** Native `Set` operations (`union`, `intersection`, `difference`), Sync/Lazy **Iterator Helpers** (`.filter().map().take()`), `RegExp.escape()`, JSON module `import data from './cfg.json' with { type: 'json' }`!

### 3. Quick Debugging Routine

1. Check Browser Console & Network tab (`4xx`/`5xx`).
2. Verify Event Loop timing (`Promise` vs `timeout`).
3. Inspect mutations / `this` binding with breakpoints.

### 4. Core Language Fluency Checklist

- ✅ `const` default, `===`, `??`, `?.` everywhere cleanly.
- ✅ Master `map`, `filter`, `reduce`, `Object.groupBy`, `Map`/`Set`.
- ✅ Understand Lexical Scope, Closures, `this`, & Class `#private`.

### 5. Async, DOM & Production Ready

- ✅ Explain **Sync -> Microtasks -> Paint -> Macrotask** order effortlessly.
- ✅ Fetch safely with `!res.ok` + `AbortSignal.timeout()` + `Promise.all`.
- ✅ Defend XSS (`textContent`), leaks (`WeakMap`/cleanup) & write Vitest/Playwright tests.

### 6. Final JavaScript Mindset

> [!NOTE]
> **Write clear, immutable, small modules** — let modern JS built-ins (`Intl`, `structuredClone`, `ESM`, `URL`, `fetch`) do the heavy lifting cleanly!

---
