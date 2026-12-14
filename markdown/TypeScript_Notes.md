# TypeScript Notes - Expanded Edition

> **TypeScript 5.x Static Typing, Generics, Narrowing, Utility Types, Zod & Config**  
> Source PDF: [`TypeScript_Notes_Expanded.pdf`](../TypeScript_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** TypeScript, TS5, Generics, Discriminated Unions, Mapped Types, Zod, tsconfig, React

## Table of Contents

- [Page 1 — TypeScript Introduction & Design](#page-1--typescript-introduction--design)
- [Page 2 — Setup, tsc & tsconfig.json](#page-2--setup-tsc--tsconfigjson)
- [Page 3 — Type Inference vs Annotations](#page-3--type-inference-vs-annotations)
- [Page 4 — Primitives & Literal Types](#page-4--primitives--literal-types)
- [Page 5 — unknown, any, void & never](#page-5--unknown-any-void--never)
- [Page 6 — Arrays, Tuples & readonly](#page-6--arrays-tuples--readonly)
- [Page 7 — Objects & Index Signatures](#page-7--objects--index-signatures)
- [Page 8 — type vs interface](#page-8--type-vs-interface)
- [Page 9 — Unions (|) & Intersections (&)](#page-9--unions---intersections-)
- [Page 10 — Discriminated Unions](#page-10--discriminated-unions)
- [Page 11 — Narrowing & Control Flow](#page-11--narrowing--control-flow)
- [Page 12 — Predicates, asserts & satisfies](#page-12--predicates-asserts--satisfies)
- [Page 13 — Functions & Overloads](#page-13--functions--overloads)
- [Page 14 — Enums vs as const Unions](#page-14--enums-vs-as-const-unions)
- [Page 15 — Generics Core](#page-15--generics-core)
- [Page 16 — Constraints, keyof & NoInfer](#page-16--constraints-keyof--noinfer)
- [Page 17 — Utility Types (Objects)](#page-17--utility-types-objects)
- [Page 18 — Utility Types (Unions & Fns)](#page-18--utility-types-unions--fns)
- [Page 19 — Indexed Access Lookups](#page-19--indexed-access-lookups)
- [Page 20 — Mapped Types & Key Remap](#page-20--mapped-types--key-remap)
- [Page 21 — Conditional Types & infer](#page-21--conditional-types--infer)
- [Page 22 — Template Literal Types](#page-22--template-literal-types)
- [Page 23 — Classes & Access Control](#page-23--classes--access-control)
- [Page 24 — Structural Typing & Branding](#page-24--structural-typing--branding)
- [Page 25 — .d.ts & Declaration Files](#page-25--dts--declaration-files)
- [Page 26 — Modules & Monorepos](#page-26--modules--monorepos)
- [Page 27 — Async TypeScript](#page-27--async-typescript)
- [Page 28 — Errors, Result & `using`](#page-28--errors-result--using)
- [Page 29 — Runtime Validation (Zod)](#page-29--runtime-validation-zod)
- [Page 30 — Strict Config Flags](#page-30--strict-config-flags)
- [Page 31 — React 19 & DOM Types](#page-31--react-19--dom-types)
- [Page 32 — Backend, APIs & ORMs](#page-32--backend-apis--orms)
- [Page 33 — Decorators (TS 5.0+ Spec)](#page-33--decorators-ts-50-spec)
- [Page 34 — Assertions (as) & Escape Hatches](#page-34--assertions-as--escape-hatches)
- [Page 35 — Recursive Type Transforms](#page-35--recursive-type-transforms)
- [Page 36 — Compiler Speed & Errors](#page-36--compiler-speed--errors)
- [Page 37 — Linting & Formatting](#page-37--linting--formatting)
- [Page 38 — Type Testing & Packaging](#page-38--type-testing--packaging)
- [Page 39 — Typed Design Patterns](#page-39--typed-design-patterns)
- [Page 40 — JS to TS Migration](#page-40--js-to-ts-migration)
- [Page 41 — Error Codes Decoded](#page-41--error-codes-decoded)
- [Page 42 — Gotchas & TS 5.x Mastery](#page-42--gotchas--ts-5x-mastery)

---

## Page 1 — TypeScript Introduction & Design

*Structural Type System, Zero-Cost Erasure -> JavaScript & Modern Ecosystem*

### 1. What is TypeScript?

- A **statically typed superset of JavaScript** that compiles cleanly to plain standard JS for any browser, Node, Deno, or Bun runtime!
- Catches `undefined.map()` crashes, misspelled properties & wrong args **at edit/compile time** BEFORE shipping code.
- Uses **Structural Typing** (shape compatibility) instead of rigid Java/C# class-name hierarchies.

### 2. TypeScript vs Plain JS vs Java/C#

| Aspect | JavaScript | TypeScript 5.x | Java / C# |
|---|---|---|---|
| Type Checking | Runtime ONLY | Compile-Time | Compile + Runtime |
| Typing Style | Dynamic | Structural (Shape) | Nominal (Name) |
| Runtime Overhead | None | ZERO! (Types erased) | JVM / CLR types |
| JS Libraries | Native | 100% (@types / .d.ts) | N/A |

### 3. How TypeScript Compiles & Runs (Zero Runtime Tax)

```mermaid
flowchart LR
    N0["Source (.ts) — Interfaces + Types"] --> N1["Type Checker (tsc) — Catches Bugs!"]
    N1 --> N2["Erase Types — Vite / swc / Node 24"]
    N2 --> N3["Clean JS (.js) — Runs Everywhere!"]
```

> [!NOTE]
> **Key Fact:** All `interface`, `type`, `<T>`, and `: string` annotations vanish completely when transpiled — browser JS receives **zero bytes of TypeScript**!

### 4. Where TypeScript Shines

- **React / Vue:** Typed Props & UI
- **Node / Express:** Safe API Contracts
- **Fullstack tRPC:** Shared DTO Types
- **Vite / Next.js:** Instant HMR + TS
- **Libraries:** Rich .d.ts IntelliSense
- **Large Teams:** Confident Refactors

### 5. Your First TypeScript File

**Compile-Time Guarantee + Clean Output:**

```typescript
interface User { id: number; name: string; }

function greet(user: User): string {
  return `Hello, ${user.name.toUpperCase()}!`;
}
greet({ id: 1, name: 'Ada' }); // Verified!
```

### 6. Structural Duck-Typing Rule

- ✅ **If it walks like `User` and has `{ id: number, name: string }`,** TypeScript accepts it even without `implements User`!

### 7. Key Takeaways

- ✅ TypeScript adds **compile-time safety & IDE refactor confidence** on top of JS.
- ✅ Types **vanish at runtime** (always validate untrusted network JSON with Zod!).
- ✅ Start strictly (`"strict": true`) on new codebases for maximum protection.

---

## Page 2 — Setup, tsc & tsconfig.json

*Installing TypeScript, CLI Checking (tsc --noEmit), tsconfig Essentials & Runtimes*

### 1. Installing & Running Type Checks

**Terminal — CLI Setup & Type-Check Commands:**

```bash
$ npm install -D typescript
$ npx tsc --init        # Creates tsconfig.json
$ npx tsc --noEmit      # Type-check ONLY (Vite builds!)
$ node app.ts           # Node 22.6+/24 runs TS natively!
```

- When using Vite/Next/esbuild, they strip types fast — run `tsc --noEmit` in CI to actually enforce type errors!

### 2. Production Strict tsconfig.json

**Recommended Modern Strict Defaults:**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true
  }
}
```

### 3. Essential Flags Every Dev Should Know

| Flag | What Bug It Prevents |
|---|---|
| strict: true | Master switch: strictNullChecks, noImplicitAny, strictFunctionTypes! |
| noUncheckedIndexedAccess | Makes arr[0] and obj[k] include \| undefined cleanly! |
| verbatimModuleSyntax | Enforces 'import type' so bundlers never accidentally emit dead imports |
| noImplicitOverride | Requires 'override' keyword when overriding base class methods |
| skipLibCheck: true | Skips re-checking 3rd-party node_modules .d.ts (10x faster!) |

### 4. moduleResolution: Bundler vs NodeNext

- **Frontend (Vite/Next/Webpack):** Set `"module": "ESNext", "moduleResolution": "bundler", "noEmit": true`.
- **Backend Node ESM:** Set `"module": "NodeNext", "moduleResolution": "NodeNext"` (requires `.js` import extensions!).

### 5. Key Takeaways

- ✅ Always include **`npx tsc --noEmit`** in your `package.json` CI script.
- ✅ Turn on **`strict: true`** AND **`noUncheckedIndexedAccess: true`**.
- ✅ Node 24 executes clean TS natively (avoid legacy `enum` / param props!).

---

## Page 3 — Type Inference vs Annotations

*Letting TS Infer Cleanly, Parameter Rules, Empty Arrays & Const Assertions*

### 1. Let TypeScript Infer Local Variables!

**Noise vs Clean Inference:**

```typescript
// REDUNDANT NOISE:
const name: string = 'Ada';
const count: number = 0;

// IDIOMATIC TS (Inferred automatically!):
const name = 'Ada';   // Literal 'Ada'!
let count = 0;        // Widened number
```

- Notice `const` infers narrow literal `'Ada'`, whereas `let` widens cleanly to `number`!

### 2. Where Explicit Annotations ARE Mandatory

- ✅ **Function Parameters:** `function add(a: number, b: number)` (`strict` forbids implicit `any`!).
- ✅ **Empty Collections:** `const tags: string[] = [];` (without it, TS infers `never[]` or `any[]`!).
- ✅ **Delayed Init:** `let user: User | null = null;`.
- ✅ **Public API Returns:** Optional helper safety catching accidental return changes!

### 3. Contextual Typing (Zero Annotations in Callbacks!)

**TS Infers Parameter Types From Method Context:**

```typescript
const names = ['Ada', 'Bob'];
// Parameter `n` is AUTOMATICALLY known as string!
const upper = names.map(n => n.toUpperCase());

window.addEventListener('click', e => {
  console.log(e.clientX); // `e` is MouseEvent!
});
```

### 4. Strict Narrow Literals With `as const`

**Freeze Objects & Arrays to Literal Readonly Types:**

```typescript
const dirs = ['up', 'down'] as const;
// Type is: readonly ['up', 'down'] (NOT string[]!)

const cfg = { env: 'prod', retries: 3 } as const;
// cfg.env is literal 'prod', NOT string!
```

### 5. Why Annotate Exported Function Return Types?

- Guards against accidentally returning `undefined` inside an edited helper AND speeds up `tsc` compiler type-checking across big monorepos!

### 6. Key Takeaways

- ✅ Annotate **function params**, **empty arrays**, and **unions starting `null`**.
- ✅ Skip redundant annotations on obvious primitives (`const x = 42`).
- ✅ Use **`as const`** on static config dictionaries & lookup tuples cleanly.

---

## Page 4 — Primitives & Literal Types

*Core Primitives, String/Numeric Literals, Template Literals & strictNullChecks*

### 1. All Built-In Primitive Types (Lowercase!)

| TS Type | Example Value | Beware Common Mistake |
|---|---|---|
| string | 'hello', `hi` | NEVER write String (boxed object!) |
| number | 42, 3.14, NaN | Both int & float (never Number) |
| boolean | true, false | Strict boolean (never Boolean) |
| bigint | 100n (Target >= ES2020) | Separate from number! |
| symbol | Symbol('key') | 'unique symbol' on const declarations |
| null / undefined | null, undefined | Separate distinct types under strictNullChecks! |

### 2. Literal Types & Literal Unions (Exact Values!)

**Constrain Variables to Exact Legal Constants:**

```typescript
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
type Theme = 'light' | 'dark' | 'system';

function request(method: HttpMethod, url: string) {}
request('GET', '/api');  // OK!
// request('FETCH', '/'); // Error! Typo caught!
```

### 3. Why strictNullChecks Saves Production Apps

**Prevents 'Cannot read property of undefined':**

```typescript
function getLen(name: string | null): number {
  // return name.length;   // TS Error: possibly null!
  return name?.length ?? 0; // Forces safe guard!
}
```

> [!NOTE]
> Always handle `null` & `undefined` explicitly via **`?.`** and **`??`** or early `if (!name) return;` guards!

### 4. Template Literal Type Strings Preview

**Build Combinatorial String Unions Cleanly:**

```typescript
type Side = 'top' | 'bottom';
type Align = 'start' | 'end';
type Placement = `${Side}-${Align}`;
// 'top-start' | 'top-end' | 'bottom-start' | 'bottom-end'!
```

### 5. Boxed Wrapper Types Trap (String vs string)

- ❌ Always use lowercase **`string`, `number`, `boolean`, `object`** — uppercase `String`/`Number` refer to JS constructor objects cleanly avoided in TS!

### 6. Key Takeaways

- ✅ Always use lowercase `string`, `number`, `boolean`.
- ✅ Replace magic loose strings with **Literal Unions** (`'open' | 'closed'`).
- ✅ Embrace `strictNullChecks` — make nullability explicit via `T | null`.

---

## Page 5 — unknown, any, void & never

*The Type Hierarchy, Safe Top Type unknown vs Unsafe any & Exhaustive never*

### 1. Visualizing the TypeScript Type Hierarchy

```mermaid
flowchart LR
    N0["unknown (Top) — Accepts Everything Safely"] --> N1["object / string / ... — Narrowed Types"]
    N1 --> N2["Literals 'hi' | 42 — Specific Values"]
    N2 --> N3["never (Bottom) — Impossible / Empty Set"]
```

### 2. unknown (Safe!) vs any (Disables Type Checker!)

**unknown Forces Guarding; any Silently Spreads Bugs:**

```typescript
function safeLen(x: unknown): number {
  // x.toUpperCase(); // ERROR until checked!
  if (typeof x === 'string') return x.length;
  return 0;
}
// JSON.parse returns `any` -> type return immediately!
const data: unknown = JSON.parse(raw);
```

- ❌ Using `any` turns off TypeScript completely AND infects variables calling that function!

### 3. void vs undefined Function Returns

**Why Callback Params Return void:**

```typescript
function onSave(cb: () => void) { cb(); }
// Notice: void ignores whatever value callback returns:
onSave(() => items.push('x')); // Returns number, ACCEPTED!
// Had cb been `() => undefined`, push() would fail!
```

### 4. never: Impossible States & Exhaustive Checks

**Throws Forever OR Exhaustive Guard:**

```typescript
function fail(msg: string): never {
  throw new Error(msg); // Never returns normally!
}
function assertNever(x: never): never {
  throw new Error(`Unhandled: ${x}`);
}
```

### 5. Key Takeaways

- ✅ Always reach for **`unknown`** (never `any`) for dynamic JSON, catch errors, or unknown inputs.
- ✅ Narrow `unknown` via `typeof`, `instanceof`, or **Zod** schemas cleanly.
- ✅ Use **`void`** for callbacks whose return value should be ignored; **`never`** for exhaustive switch checks & unreachable paths.

---

## Page 6 — Arrays, Tuples & readonly

*Array`<T>` vs T[], Tuple Positions, Variadic Tuples & noUncheckedIndexedAccess*

### 1. Typed Arrays & Immutable readonly Arrays

**Prevent Accidental Mutation in Functions:**

```typescript
const nums: number[] = [1, 2, 3]; // Same as Array<number>

function sum(list: readonly number[]): number {
  // list.push(4); // Compile Error! Read-only safe!
  return list.reduce((a, b) => a + b, 0);
}
```

- Note: `number[]` is assignable to `readonly number[]`, NOT the reverse!

### 2. Tuples: Fixed Length & Positional Types

**Named, Optional & Rest Tuple Elements:**

```typescript
type Point = [x: number, y: number, z?: number];
const pt: Point = [10, 20];

// Variadic Tuple (head + rest strings!):
type Row = [id: number, ...tags: string[]];
const row: Row = [1, 'ts', 'web'];
```

### 3. Critical Safety Flag: noUncheckedIndexedAccess!

**Stops Silent Array Bounds Undefined Crashes:**

```typescript
const items = ['a', 'b'];
// Default TS: first has type string (DANGEROUS on items[99]!)
// With noUncheckedIndexedAccess: true -> string | undefined!
const first = items[0];
if (first) console.log(first.toUpperCase()); // Safe!
```

> [!NOTE]
> Without `noUncheckedIndexedAccess`, TS pretends `items[999]` is always a defined `string` — turn this flag ON cleanly!

### 4. React Hook Tuple Gotcha & Fix!

**Returning [val, fn] Cleanly From Helper:**

```typescript
function usePair(v: number) {
  // Without `as const`: infers (number | (() => void))[]!
  return [v, () => console.log(v)] as const;
} // Exact readonly [number, () => void] tuple!
```

### 5. Classic Tuple push() Quirk

- ❌ Plain mutable tuple `[number, string]` technically allows `.push()` unless marked **`readonly [number, string]`** (`as const`)!

### 6. Key Takeaways

- ✅ Accept **`readonly T[]`** in helpers that don't mutate input arrays.
- ✅ Return **`as const`** tuples (`[data, setData] as const`) to avoid union array inference.
- ✅ Enable **`noUncheckedIndexedAccess: true`** so `arr[i]` is safely `T | undefined`.

---

## Page 7 — Objects & Index Signatures

*Optional Properties, readonly Fields, Record`<K, V>` & Freshness Excess Checks*

> [!TIP]
> Prefer Record`<string, T>` (with noUncheckedIndexedAccess) or Map`<K, V>` over raw [key: string] index signatures for clean dictionary typing!

### 1. Object Properties, Optional ? & readonly

**Exact Structural Contract:**

```typescript
interface Product {
  readonly id: string;   // Cannot reassign p.id = 'x'
  title: string;
  price: number;
  discountPct?: number;  // number | undefined
}
```

### 2. object vs {} vs Record`<string, unknown>`

| Type | Matches... |
|---|---|
| Record`<string, unknown>` | Plain JSON objects! |
| object | Any non-primitive |
| {} | ALMOST ANYTHING (even 42 & 'hi'!) |

### 3. Dictionaries: Index Signatures vs Record`<K, V>`

**Dynamic Key Maps With Known Key Unions:**

```typescript
type Role = 'admin' | 'member';
// Forces EVERY Role key to exist!
const roleLimits: Record<Role, number> = {
  admin: 100,
  member: 10,
};
// Open dictionary (values may be undefined at missing keys!):
type Scores = Record<string, number | undefined>;
```

### 4. exactOptionalPropertyTypes Trap!

- By default `age?: number` accepts `{ age: undefined }`. Enabling `exactOptionalPropertyTypes: true` forbids passing explicit `undefined` cleanly!

### 5. Excess Property Check ('Freshness') Subtlety!

**Inline Object Literals Are Checked Strictly for Typos:**

```typescript
function printUser(u: { name: string }) {}
// 1. Direct literal: CAUGHT as unknown property typo!
// printUser({ name: 'Ada', emial: 'a@b.com' }); // Error!

// 2. Stored in temp variable: widens cleanly via structural typing!
const raw = { name: 'Ada', email: 'a@b.com' };
printUser(raw); // Allowed! (Because raw HAS name: string)
```

### 6. Object.keys(obj) Always Returns string[]!

> [!NOTE]
> Because extra runtime keys (`raw`) are legal in structural JS, `Object.keys(user)` strictly returns `string[]` (NOT `(keyof User)[]`) by intentional design!

### 7. Use Map Over Objects for Untrusted Dynamic Keys

- Avoid `dict[userKey]` bugs with `__proto__` by choosing `new Map<string, number>()` cleanly!

### 8. Common Object Mistakes

- ❌ Typing 'any object' as `{}` (`const x: {} = 123;` compiles because `{}` accepts everything except `null`/`undefined`!).
- ❌ Assuming `readonly` blocks deep nested mutation (`readonly` on a prop is ONLY shallow!).

### 9. Key Points

- ✅ Use `Record<string, unknown>` for generic objects (never `{}`).
- ✅ Use `Record<UnionKey, Val>` for exhaustive key-value tables.
- ✅ Pass literals inline when possible to gain excess-property typo checks.
- ✅ Mark IDs `readonly` to prevent accidental overwrites.

---

## Page 8 — type vs interface

*Differences, Declaration Merging, Extending Performance & Team Rules*

> [!TIP]
> In TypeScript, BOTH define shapes cleanly — pick interface for extendable public/class APIs and type for unions, tuples, functions & utility transforms!

### 1. Side-by-Side Feature Comparison

| Capability | interface User { ... } | type User = { ... } |
|---|---|---|
| Unions (A \| B), Primitives, Tuples | NO! (Objects/Fns ONLY) | YES! (Any type expression!) |
| Mapped / Conditional Types | NO | YES (Pick, Omit, {[K in ...]}) |
| Declaration Merging (Open/Augment) | YES! (Express/Window extensions) | Error: Duplicate identifier |
| Inheritance Syntax | interface B extends A { ... } | type B = A & { ... } |
| Compiler Check Speed at Scale | Fastest! (Flat cached shape) | Slightly slower on huge deep `&` |

### 2. Syntax Side-by-Side

**Both Work Identically for Objects & Functions:**

```typescript
interface PointI { x: number; y: number; }
type PointT = { x: number; y: number; };

// Extending:
interface Point3DI extends PointI { z: number; }
type Point3DT = PointT & { z: number; };
```

### 3. Things ONLY type Can Do!

**Unions, Tuples & Utilities:**

```typescript
type ID = string | number;
type Pair = [string, number];
type Patch = Partial<User>;
```

### 4. Declaration Merging Power (Library Plugins!)

**Add Custom Fields to Window or Express Request Without Editing node_modules:**

```typescript
declare global {
  interface Window { __APP_VER__: string; }
}
// Multiple interfaces named Window automatically merge cleanly!
```

### 5. Subtle Index Signature Quirk!

- A `type` literal auto-satisfies implicit index signatures (`Record<string, unknown>`), while an `interface` strictly requires explicit `[key: string]` (safer against accidental merging!).

### 6. Consistent Team Style Guide

- ✅ **Rule of Thumb:** Use `interface` for object shapes / React Props (`extends`) OR consistently use `type` everywhere (except module augmentation) — **consistency beats dogma**!

### 7. Common Mistakes

- ❌ Mixing `interface Foo` in two files accidentally when you wanted two different types -> silently merges them!
- ❌ Building 6-deep `type A = B & C & D` intersections instead of faster `interface A extends B, C`.

### 8. Key Points

- ✅ `type` is strictly MORE expressive (unions, tuples, utilities, mapped).
- ✅ `interface` supports **Declaration Merging** & gives cleaner `tsc` errors/perf on huge object hierarchies.
- ✅ Classes can `implements` either a `type` or `interface` object shape.
- ✅ Follow ESLint `consistent-type-definitions` cleanly per project.

---

## Page 9 — Unions (|) & Intersections (&)

*Combining Shapes, Handling Conflicting Keys -> never & Eliminating Boolean Soup*

> [!TIP]
> Think sets: Union (A | B) means value matches A OR B; Intersection (A & B) means object must satisfy BOTH A AND B properties!

### 1. Union (A | B) vs Intersection (A & B)

**Combining Types Cleanly:**

```typescript
type AdminPerms = { canBan: boolean };
type AuthInfo = { userId: string };

// Union: ONE OR THE OTHER (Only shared props readable without narrowing!)
type SearchKey = string | number;
// Intersection: MUST HAVE ALL properties from both!
type AdminUser = AuthInfo & AdminPerms;
```

### 2. Only Common Members Visible on Union

- If `x: string | number`, ONLY `.toString()` & `.valueOf()` work before narrowing with `typeof`!

### 3. The Conflict Trap: Merging Same Property Names!

**Conflicting Property Types Silently Collapse to never:**

```typescript
type A = { id: string; age: number };
type B = { id: number; name: string };
type C = A & B;
// C['id'] becomes `string & number` = NEVER!! Impossible to construct cleanly!

// Safe Overwrite Pattern:
type SafeMerge = Omit<A, keyof B> & B; // Keeps B['id']: number!
```

### 4. Intersection of Unions = Distributive!

**Matches Venn Overlap:**

```typescript
type U1 = 'a' | 'b' | 'c';
type U2 = 'b' | 'c' | 'd';
type Both = U1 & U2; // 'b' | 'c'!
```

### 5. Kill 'Boolean Soup' With Explicit State Unions!

**Make Impossible UI States Unrepresentable:**

```typescript
// BAD: Could accidentally set loading=true AND error='fail' simultaneously!
// type Req = { loading: boolean; data?: Data; error?: string };

// GOOD: Exactly ONE valid state at any moment!
type ReqState =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: string[] };
```

### 6. Mutually Exclusive Props Pattern

**Either Icon OR Label:**

```typescript
type Btn =
  | { label: string; icon?: never }
  | { icon: string; label?: never };
```

### 7. Parentheses Precedence Note

- `&` binds tighter than `|` (`A & B | C` means `(A & B) | C`). Add parens cleanly like `Common & (OptA | OptB)`!

### 8. Common Union/Intersection Mistakes

- ❌ Expecting `(A | B)` to access props unique to `A` without a narrowing guard.
- ❌ Intersecting `{ x: string } & { x: number }` creating an unusable `never` field cleanly cured via `Omit`!

### 9. Key Points

- ✅ `A | B` accepts EITHER; `A & B` requires BOTH simultaneously.
- ✅ Always overwrite shared differing keys via `Omit<Base, keyof Ext> & Ext`.
- ✅ Replace multi-boolean flags cleanly with **State Unions** (Page 10!).
- ✅ Use parenthesized grouping `Base & (VariantA | VariantB)` clearly.

---

## Page 10 — Discriminated Unions

*Literal Tag Switching, Narrowing Branches & Exhaustive assertNever Guards*

> [!TIP]
> Discriminated Unions + switch + assertNever(x) is the single highest-ROI pattern in TypeScript — catches missing case handlers automatically at compile time!

### 1. The Discriminated Union (Tagged Union) Pattern

**Every Member Shares 1 Common Literal Discriminant Field (kind / status):**

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rect'; w: number; h: number }
  | { kind: 'square'; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.radius ** 2; // TS knows s has .radius!
    case 'rect':   return s.w * s.h;              // TS knows s has .w & .h!
    case 'square': return s.side ** 2;
    default:       return assertNever(s); // Compile ERROR if new variant added!
  }
}
```

### 2. The Exhaustive Guard Helper

**Zero-Cost Compile Guard:**

```typescript
function assertNever(x: never): never {
  throw new Error(
    `Unexpected: ${JSON.stringify(x)}`
  );
}
```

- ✅ Add `| { kind: 'triangle'; ... }` later -> **`tsc` immediately flags `area()`!**

### 3. Visualizing Narrowing Through switch(s.kind)

```mermaid
flowchart LR
    N0["Input: Shape — 3-Member Union"] --> N1["case 'circle': Narrows -> .radius"]
    N1 --> N2["case 'rect': Narrows -> .w, .h"]
    N2 --> N3["default: s is never! — 100% Checked!"]
```

### 4. Real-World API Result`<T, E>` Pattern

**Force Caller to Check ok Before Reading value or error:**

```typescript
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

const res = parseConfig(raw);
if (!res.ok) return logError(res.error); // TS proves res.error exists here!
console.log(res.value);                  // TS proves res.value exists here!
```

### 5. Switch Return Without Default?

- With an explicit return type (`: number`), TS ALSO catches missing cases if you forget `return`, EXCEPT explicit `assertNever(s)` works even cleanly for side-effect `void` switches!

### 6. De-structured Prop Narrowing (TS 4.6+)

- Note: Destructuring `{ kind, radius } = s` before `if` breaks link in older TS — keep **`s.kind`** intact (or TS 4.6+ handles `const { kind } = s; if (kind === ...)` ONLY when variables aren't destructured separately first!).

### 7. Common Discriminated Union Mistakes

- ❌ Using non-literal type (`kind: string`) or different field names (`type` vs `kind`) across variants.
- ❌ Adding a silent `default: return 0;` that hides newly added variants from TypeScript!

### 8. Key Points

- ✅ Give every union variant one shared **literal tag** (`status`, `kind`, `type`).
- ✅ Always check exhaustiveness with **`assertNever(s)`** (never silent `default`).
- ✅ Ideal for **Redux/Reducer Actions**, **API Results**, **UI Modals**, **Events**.
- ✅ Works cleanly with `switch`, `if/else`, and **Zod** `z.discriminatedUnion`!

---

## Page 11 — Narrowing & Control Flow

*typeof, Truthiness, in Operator, instanceof, Array.isArray & Closure Traps*

> [!TIP]
> TS remembers checks across if/return control flow — capture mutable fields in a local const if narrowing before passing into callbacks!

### 1. All 6 Built-In TypeScript Narrowing Guards

| Guard Expression | Works On / Detects | Important Edge Caveat! |
|---|---|---|
| typeof x === 'string' | string, number, boolean, bigint, symbol, function | typeof null === 'object'! Check x !== null too! |
| if (val) { ... } | Eliminates null AND undefined together | Also treats 0, '', NaN, false as falsy! Prefer val != null! |
| val === null / val != null | Cleanly checks null / undefined only! | Preserves 0, false, and '' safely! |
| 'swim' in pet | Checks property existence on object unions | Even optional props match 'in'! |
| err instanceof Error | Class prototype chain checks (Error, Date) | Fails across JS realms/iframes cleanly |
| Array.isArray(x) | Distinguishes Array`<T>` from plain Objects | Always use over typeof x! |

### 2. Control Flow Assignment & Equality Narrowing

**Comparing Two Variables Narrows BOTH to Shared Overlap:**

```typescript
function compare(a: string | number, b: string | boolean) {
  if (a === b) {
    // Only overlap is string! BOTH a and b are now type `string`!
    return a.toUpperCase() + b.toLowerCase();
  }
}
```

### 3. Flow Diagram: Guards Shrink Union

```mermaid
flowchart TB
    L0["Input: string | number | null"]
    L0 --> L1["if (x == null) return; -> No null!"]
    L1 --> L2["typeof x === 'string' -> Pure string!"]
```

### 4. The Famous Callback Closure Narrowing Reset!

**Why TS Loses Narrowing Inside .map() or setTimeout — And Clean Fix:**

```typescript
let user: User | null = getUser();
if (user) {
  // Inside callback, TS worries `user` might be reassigned before fn runs!
  // items.map(() => user.name); // Error: user possibly null!
  const u = user; // Copy into const -> narrowed to User permanently!
  items.map(() => u.name);       // 100% Safe!
}
```

### 5. TS 5.4 Switch/If Closure Boost!

- ✅ **TS 5.4+** preserves `const` & un-reassigned `let` narrowing inside closures **after** the last assignment!

### 6. Object Prop Narrowing Note

- `if (cfg.host)` doesn't keep `cfg.host` narrowed inside nested callbacks — bind `const { host } = cfg;` first!

### 7. Common Narrowing Mistakes

- ❌ Checking `if (price)` when `price = 0` is legal -> use **`if (price != null)`** instead!
- ❌ Reaching directly for `as string` type casts instead of writing a 1-line `typeof` guard!

### 8. Key Points

- ✅ Prefer `val != null` over truthy `if (val)` for numbers/strings/booleans.
- ✅ Guard dynamic types cleanly with `typeof`, `instanceof`, `'k' in obj`, `Array.isArray`.
- ✅ Capture narrowed properties (`const name = obj.name`) before callbacks.
- ✅ Upgrade to TS 5.4+ for smarter closure narrowing.

---

## Page 12 — Predicates, asserts & satisfies

*Custom `x is T` Guards, TS 5.5 Inferred Predicates, asserts Functions & satisfies*

> [!TIP]
> Use `const cfg = {...} satisfies Config` when you want TS to validate structure WITHOUT widening away exact literal keys or values!

### 1. Custom Type Predicates (val is User)

**Reusable Runtime Guard That Narrows Caller Type:**

```typescript
function isUser(val: unknown): val is User {
  return typeof val === 'object' && val !== null && 'id' in val;
}
const items: Array<User | null> = [null, { id: '1', name: 'Ada' }];
const valid = items.filter((x): x is User => x !== null);
// TS 5.5+ Magic! `items.filter(x => x !== null)` INFERS `x is User` automatically!
```

### 2. Warning: TS Trusts Your Predicate!

> [!NOTE]
> If you write `val is User` returning `true` blindly, TS won't catch your faulty boolean logic — keep predicate checks accurate (or use **Zod**)!

### 3. Assertion Functions (asserts val is T)

**Throws on Fail — Narrows Remaining Function Below:**

```typescript
function assertDefined<T>(
  v: T, msg = 'Missing'
): asserts v is NonNullable<T> {
  if (v == null) throw new Error(msg);
}
assertDefined(user); // Below: user is User!
```

### 4. The Game-Changer: `satisfies` Operator (TS 4.9+)

**Catch Errors AND Preserve Exact Narrow Literal Keys/Types:**

```typescript
type Palette = Record<'red' | 'blue', string | [number, number, number]>;

// Problem with `: Palette` -> palette.red becomes (string | tuple) so .toUpperCase() errors!
// Solution with `satisfies Palette` -> checks structure AND keeps exact types!
const palette = {
  red: [255, 0, 0],
  blue: '#0000ff',
} satisfies Palette;
palette.blue.toUpperCase(); // WORKS! TS knows blue is string & red is RGB tuple!
```

### 5. Power Combo: as const satisfies Config

**Immutable Literal Values + Schema Verification Simultaneously:**

```typescript
const ROUTES = {
  home: '/',
  login: '/auth/login',
} as const satisfies Record<string, `/${string}`>;
// Validated to start with '/' AND ROUTES.home keeps literal '/'!
```

### 6. : Type vs satisfies vs as Comparison

| Syntax | Checks? | Preserves Narrow? |
|---|---|---|
| : Config | Yes | Widens to Config |
| satisfies Config | Yes! | YES (Best of both!) |
| as Config | Forces/Lies! | Overwrites type |

### 7. Note: `asserts` Requires Explicit Signature

- Assertion functions must be written as declarations (`function assertX(...)`) or explicit typed variable annotations cleanly.

### 8. Common Predicate/Satisfies Mistakes

- ❌ Writing `x as User` (unsafe type cast bypassing checks!) when `satisfies User` or a `Zod` check belongs there.
- ❌ Forgetting `TS < 5.5` needs explicit `(x): x is T` inside `.filter(...)` to strip `null | undefined`.

### 9. Key Points

- ✅ Upgrade to **TS 5.5+** for automatic `arr.filter(Boolean / != null)` type inference!
- ✅ Use **`satisfies`** instead of `: Type` whenever preserving literals/subtypes helps.
- ✅ Use **`asserts val is T`** helpers to validate preconditions cleanly without nesting.
- ✅ Prefer `as const satisfies Schema` for config objects & routes.

---

## Page 13 — Functions & Overloads

*Function Type Signatures, Rest/Default Params, Overloads vs Unions & Explicit this*

> [!TIP]
> Before writing complex Function Overloads, check if a simple Union Parameter or Conditional Return Type is shorter and easier to call!

### 1. Function Type Expressions & Call Signatures

**Type Aliases & Callable Objects With Props:**

```typescript
type Mapper<T, R> = (item: T, idx: number) => R;

// Callable object WITH metadata property:
type Validator = {
  (val: string): boolean;
  version: string;
};
```

### 2. Optional, Default & Rest Parameters

**Note Default Params Already Imply Optional at Call Site:**

```typescript
function paginate(page = 1, limit?: number): string {
  return `p=${page}&l=${limit ?? 20}`;
}
// Rest parameters:
const sum = (...nums: number[]): number => nums.reduce((a, b) => a + b, 0);
```

- ❌ Cannot mark a parameter BOTH optional AND default (`page?: number = 1` is a TS Error!).

### 3. Function Overloads (Distinct Input -> Output Pairings)

**Public Overload Signatures + Hidden Implementation Signature:**

```typescript
function parse(input: string): string[];
function parse(input: number): number;
// Implementation signature MUST satisfy both above (NOT directly callable!):
function parse(input: string | number): string[] | number {
  return typeof input === 'string' ? input.split(',') : input * 2;
}
const a = parse('a,b'); // Exact string[]! (No union return annoyance!)
```

### 4. Always Prefer Simpler Unions When Outputs Match!

- ✅ If return type doesn't depend on input variant (`fn(x: string | number): number`), write **ONE signature** cleanly — skip overloads!

### 5. Why () => void Accepts Value-Returning Callbacks!

**Intentional JS Array .push Compatibility:**

```typescript
const src = [1, 2], dst = [0];
// .push returns number, yet forEach takes `() => void`!
src.forEach(n => dst.push(n)); // LEGAL cleanly!
```

### 6. Typing `this` Inside Legacy Callbacks

**Explicit Fake 1st Parameter (Erased in JS):**

```typescript
function onClick(this: HTMLButtonElement, e: Event) {
  this.disabled = true; // Typed accurately!
}
```

### 7. Destructured Param Typing Syntax

**Put ': Type' AFTER Whole Braces!:**

```typescript
// Wait: `{ a: string }` renames `a` to `string` in JS!!
function run({ port, ssl = true }: { port: number; ssl?: boolean }) {}
```

### 8. Construct Signatures (newable Classes)

**Factory Taking Class Constructor:**

```typescript
type Ctor<T> = new (...args: any[]) => T;
function build<T>(Cls: Ctor<T>): T { return new Cls(); }
```

### 9. Common Function Typing Mistakes

- ❌ Writing `function fn({ port: number }) {}` thinking it's a type annotation (it destructures `port` into local JS var named `number`!).
- ❌ Putting MOST general overload signature FIRST (`tsc` always matches top-down!). Put most specific first!

### 10. Key Points

- ✅ Order function overloads from **most specific -> most general**.
- ✅ Type destructured object params as `{ a, b }: MyOptions` (not inside `{}`!).
- ✅ Use `() => void` for ignored-return callbacks (`onClick`).
- ✅ Remember implementation signature of overloads isn't callable from outside.

---

## Page 14 — Enums vs as const Unions

*Why Plain String Unions & `as const` Objects Beat Numeric `enum` + Node 24 Compatibility*

> [!TIP]
> Avoid TypeScript numeric enums in modern code — use String Union types ('asc' | 'desc') or `as const` objects for 0KB runtime & Node 24 native execution!

### 1. Why Classic Numeric enum Triggers Bugs & Bloat!

| Approach | Compiled JS Output | Type Safe? | Node 24 Strip-Types? |
|---|---|---|---|
| enum Status { Up, Down } | Emits ugly runtime IIFE + reverse numeric map! | Accepts ANY number (999)!! | Fails without flag! |
| const enum Status | Inlined numbers (breaks isolatedModules/Vite!) | Unsafe on libs | Fails! |
| type Status = 'up' \| 'down' | ZERO KB (100% erased!) | 100% Exact! | YES! Cleanest |
| const STATUS = {...} as const | Clean native JS Object! | 100% Exact + Object.values! | YES! |

### 2. The Numeric Enum Hazard!

**Broken Legacy TS Behavior:**

```typescript
enum Role { User, Admin }
function setRole(r: Role) {}
setRole(999); // NO ERROR in TS!!
```

### 3. The Modern Replacement: `as const` Dictionary Pattern!

**Zero IIFE, Supports Autocomplete, Looping & Erasable Types:**

```typescript
export const ROLES = {
  ADMIN: 'admin',
  EDITOR: 'editor',
  VIEWER: 'viewer',
} as const;

// Derive exact union cleanly: 'admin' | 'editor' | 'viewer'!
export type Role = (typeof ROLES)[keyof typeof ROLES];
function check(r: Role) {} // check(ROLES.ADMIN) OR check('admin') both work!
```

### 4. Clean String Union Alone

**90% of Cases Need Just 1 Line:**

```typescript
export type SortDir = 'asc' | 'desc';
// Zero imports needed by callers!
```

### 5. TS 5.8 `erasableSyntaxOnly` & Node 24 Native TS!

- Modern runtimes (Node 22.6+/24, Bun, Deno) strip TS syntax at load time **without bundling**. Classic `enum`, `namespace`, and parameter properties (`constructor(public x)`) generate runtime code and fail `--experimental-strip-types` — enable `"erasableSyntaxOnly": true` cleanly in TS 5.8+!

### 6. When Enum Is Acceptable

- ✅ Opaque bitwise numeric flags (`Read = 1 << 0, Write = 1 << 1`) or pre-existing large codebases.

### 7. Tiny Helper Type: ValueOf`<T>`

**Reuse Across Dictionaries:**

```typescript
type ValueOf<T> = T[keyof T];
type Status = ValueOf<typeof HTTP>;
```

### 8. Common Enum Mistakes

- ❌ Declaring `const enum` inside libraries consumed by Babel/Vite/`isolatedModules` (`tsc` fails cleanly unless `preserveConstEnums`!).
- ❌ Iterating `Object.values(NumericEnum)` getting `['Up', 'Down', 0, 1]` double reverse keys!

### 9. Key Points

- ✅ Default to **String Literal Unions** (`'idle' | 'ready'`) cleanly.
- ✅ Reach for **`as const` objects + `(typeof OBJ)[keyof typeof OBJ]`** when you need runtime constants + loops.
- ✅ Avoid `const enum` and numeric `enum` cleanly.
- ✅ Adopt `erasableSyntaxOnly: true` for future-proof native Node TS execution.

---

## Page 15 — Generics Core

*Type Parameters `<T>`, Call-Site Inference, Generic Interfaces, Defaults & Clean Design*

> [!TIP]
> Use Generics when an OUTPUT type depends on an INPUT type (like identity`<T>`(x: T): T) — if `<T>` only appears once, you probably don't need a generic!

### 1. Connecting Input Type to Output Type Cleanly

```mermaid
flowchart LR
    N0["Call first(['a', 'b'])"] --> N1["TS Infers T = string"]
    N1 --> N2["Return Type Becomes — string (NOT any/unknown!)"]
```

**TS Automatically Infers `<T>` From Arguments:**

```typescript
function first<T>(items: readonly T[]): T | undefined {
  return items[0];
}
const s = first(['Ada', 'Bob']); // Inferred string | undefined!
const n = first<number>([1, 2]);  // Explicit only when needed (e.g. empty [])!
```

### 2. Arrow Generic in .tsx File Trap!

**Add Trailing Comma `<T,>` in JSX Files:**

```typescript
// <T>(x: T) looks like JSX tag in .tsx!
const id = <T,>(x: T): T => x;
// Or <T extends unknown>(x: T) => x
```

### 3. Generic Interfaces & Type Aliases (API Wrappers)

**Standard Typed REST Response + Default Param `<E = Error>`:**

```typescript
export interface ApiResponse<TData, TErr = { msg: string }> {
  ok: boolean;
  data: TData | null;
  error?: TErr;
}
type UsersPayload = ApiResponse<User[]>; // TErr defaults cleanly!
```

### 4. Multiple Type Params (`<K, V>`)

**Pair / Transform Signatures:**

```typescript
function pair<A, B>(a: A, b: B): [A, B] {
  return [a, b];
}
const p = pair('age', 30); // [string, number]
```

### 5. Golden Rule: Don't Over-Genericize Functions!

- ❌ **Redundant Generic:** `function printLen<T extends string>(s: T): number` -> Type parameter `T` isn't returned or reused anywhere! Just write `(s: string): number` cleanly!

- ✅ **Real Generic:** `<T>` links at least **2 places** (e.g., parameter <-> return, two args matching same `T`, or property key <-> value)!

### 6. Generic Type Naming Convention

| Name | Standard Meaning |
|---|---|
| T / U | Primary / Secondary Type |
| K / V | Object Key / Value Type |
| E / R | Element / Return Type |

### 7. Don't Annotate T When Null Starts Generic State

- Calls like `fetchJson<User>('/api/u')` or `useState<User | null>(null)` need explicit `<T>` because TS has no typed argument to infer `T` from!

### 8. Common Generic Mistakes

- ❌ Inside `function fn<T>(x: T)`, trying to return `{}` or `'str' as T` (caller owns what concrete `T` actually is!).
- ❌ Writing `<T>(x: T[]) => void` when `(x: unknown[]) => void` suffices cleanly.

### 9. Key Points

- ✅ Let TypeScript infer `<T>` automatically from arguments wherever possible.
- ✅ Put a trailing comma `<T,>` on arrow generics inside React `.tsx` files.
- ✅ Provide sensible defaults (`<T = string>`) on shared Generic interfaces.
- ✅ Apply the rule of thumb: if `T` appears only once, drop the generic!

---

## Page 16 — Constraints, keyof & NoInfer

*`<T extends ...>`, Type-Safe Property Lookup (keyof T), `<const T>` & TS 5.4 NoInfer*

> [!TIP]
> Combine `<T, K extends keyof T>`(obj: T, key: K): T[K] so misspelled keys throw immediate compile errors and return values stay exact!

### 1. Constraining Generics With `extends`

**Require Minimum Required Properties Cleanly:**

```typescript
function findById<T extends { id: string }>(items: readonly T[], id: string): T | undefined {
  return items.find(item => item.id === id);
}
// Accepts User[], Order[] (preserves FULL User/Order return type!) — rejects number[]!
```

### 2. Type-Space `typeof` Operator

**Extract Type From Value Variable:**

```typescript
const cfg = { host: 'db', port: 5432 };
type Cfg = typeof cfg;
// typeof in TS types lifts JS values cleanly!
```

### 3. Classic Power Pattern: `<T, K extends keyof T>`

**100% Safe Dynamic Property Reader (No any!):**

```typescript
function pluck<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const u = { id: 1, name: 'Ada', active: true };
const nm = pluck(u, 'name');   // Exact `string`!
// pluck(u, 'typo');           // Compile Error! Not in 'id'|'name'|'active'!
```

### 4. TS 5.0 Const Type Params (`<const T>`)

**No Caller `as const` Needed!:**

```typescript
function routes<const T extends string[]>(
  paths: T
): T { return paths; }
const r = routes(['/', '/api']); // Literal tuple!
```

### 5. TS 5.4 `NoInfer<T>` Stops Accidental Widening!

**Force 2nd Param to Obey 1st Param Rather Than Widening Union:**

```typescript
function pickColor<C extends string>(colors: C[], defaultColor: NoInfer<C>) {}
// Before NoInfer: pickColor(['red','blue'], 'green') silently inferred C = 'red'|'blue'|'green'!
// WITH NoInfer<C>: rejects 'green' immediately cleanly!
```

### 6. keyof Edge Case Note

- `keyof Record<string, any>` is `string | number` because JS object key `obj[0]` coerces `0` -> `'0'`! Use **`string & keyof T`** for pure string keys!

### 7. Remember Type-Level vs JS-Level

> [!NOTE]
> JS `typeof x` runs at runtime returning `'string' | 'object'`. TypeScript `type T = typeof x` runs ONLY at compile time returning TS static shape!

### 8. Common Constraint Mistakes

- ❌ Writing `function edit<T extends { id: string }>(x: T): T { return { ...x, id: '1' }; }` -> TS blocks returning `{ ...x }` blindly when subtypes might restrict `id` literal!
- ❌ Confusing `keyof User` (union of keys `'id' | 'name'`) with `User` values.

### 9. Key Points

- ✅ Constrain `<T extends Base>` ONLY as tightly as the function body truly requires.
- ✅ Pair **`keyof T`** + **`T[K]`** for typed property getters/setters/forms.
- ✅ Add **`const T`** generics so callers get literal tuple inference without writing `as const`.
- ✅ Prevent default fallback args from polluting inferred types with TS 5.4 **`NoInfer<T>`**.

---

## Page 17 — Utility Types (Objects)

*Partial, Required, Readonly, Record, Pick vs Omit & Combining Transforms*

> [!TIP]
> Prefer Pick`<User, 'id' | 'name'>` over Omit`<User, 'password'>` for public API DTOs — if someone later adds user.secretKey, Pick hides it safely by default!

### 1. Essential Built-In Object Utility Types

| Utility Type | Transformation Applied | Practical Example |
|---|---|---|
| Partial`<T>` | Marks EVERY property optional (?) | PATCH updateUser(id: string, patch: Partial`<User>`) |
| Required`<T>` | Removes ? — makes ALL props mandatory! | Normalized config after applying defaults: Required`<Opts>` |
| Readonly`<T>` | Marks top-level fields readonly | Immutable props / frozen Redux slice: Readonly`<State>` |
| Record`<K, V>` | Constructs object mapping keys K -> value V | Record`<Role, Permission[]>` lookup dictionaries |
| Pick`<T, K>` | Whitelists ONLY specified keys K from T | Pick`<User, 'id' \| 'name'>` (Safest public DTO!) |
| Omit`<T, K>` | Drops keys K, keeps everything else in T | Omit`<User, 'id' \| 'createdAt'>` for CreateUserInput |

### 2. Clean CRUD Type Derivation From One Entity!

**Single Source of Truth Across Create, Update & Public DTO:**

```typescript
interface Article {
  id: string; title: string; body: string; views: number; secretNote: string;
}
type CreateArticle = Omit<Article, 'id' | 'views'>;          // Omit server fields
type UpdateArticle = Partial<Pick<Article, 'title' | 'body'>>; // Safe patch!
type PublicArticle = Pick<Article, 'id' | 'title' | 'body'>; // Excludes secretNote!
```

### 3. Omit Typos Warning (Loose K!)

- ❌ `Omit<Article, 'typoo'>` compiles **WITHOUT ERROR** because `Omit`'s builtin signature accepts `any` key in `PropertyKey`! Create strict `type OmitStrict<T, K extends keyof T> = Omit<T, K>;`!

### 4. Combine Pick/Omit With Custom Extra Fields

**Update Required Key + Keep Rest:**

```typescript
type Form = Omit<Article, 'id'> & {
  acceptTerms: boolean;
};
```

### 5. Require At Least 1 Property From Partial?

- Watch out: `Partial<T>` allows empty `{}`! Combine `Required<Pick<T, 'id'>> & Partial<T>` cleanly to require `id` + optional patches!

### 6. Shallow Caveat on Partial / Readonly

> [!NOTE]
> Both `Partial<T>` & `Readonly<T>` only transform **1 level deep**! Write recursive `DeepPartial<T>` (Page 35) for nested defaults.

### 7. Wait: NoExtra Optionality Check on Pick

- `Pick<T, 'badKey'>` immediately catches typos cleanly because `Pick` enforces `K extends keyof T`!

### 8. Common Utility Mistakes

- ❌ Redeclaring `interface CreateUser { name: string; ... }` separately and letting entity schemas drift out of sync!
- ❌ Misspelling keys inside `Omit<User, 'passwrod'>` silently leaking `'password'` cleanly avoided with strict `OmitStrict`.

### 9. Key Points

- ✅ Derive Create/Update/Public DTO types directly from base interfaces cleanly.
- ✅ Prefer **`Pick`** (allowlist) over **`Omit`** (denylist) for security/DTOs.
- ✅ Wrap strict **`OmitStrict<T, K extends keyof T>`** to prevent silent typo bugs.
- ✅ Compose utilities (`Required<Pick<...>> & Partial<...>`) fluently.

---

## Page 18 — Utility Types (Unions & Fns)

*Exclude, Extract, NonNullable, ReturnType, Parameters, Awaited`<T>` & NoInfer*

> [!TIP]
> Don't use Pick/Omit on String Unions — Pick/Omit are for OBJECT keys; Exclude/Extract filter UNION members!

### 1. Union Filtering Utilities (Exclude / Extract / NonNullable)

**Slice & Filter Union Types Effortlessly:**

```typescript
type Events = 'click' | 'hover' | 'scroll' | 'keydown';
type MouseEvents = Extract<Events, 'click' | 'hover'>; // 'click' | 'hover'
type OtherEvents = Exclude<Events, 'scroll'>;          // 'click'|'hover'|'keydown'

type SafeStr = NonNullable<string | null | undefined>; // pure `string`!
```

### 2. Object vs Union Mnemonic!

| Input Kind | Keep Subset | Remove Subset |
|---|---|---|
| Object Keys | Pick`<Obj, K>` | Omit`<Obj, K>` |
| Unions | Extract`<U, T>` | Exclude`<U, T>` |

### 3. Function & Class Introspection Utilities

**Inspect Types of Unexported / 3rd-Party Function Signatures:**

```typescript
function createOrder(userId: string, total: number, dryRun = false) {
  return { ok: true, id: 101 };
}
type OrderResult = ReturnType<typeof createOrder>; // { ok: boolean; id: number }
type OrderArgs   = Parameters<typeof createOrder>; // [string, number, boolean?]
```

### 4. Class Constructor Helpers

**Inspect Instances & Ctor Args:**

```typescript
type CArgs = ConstructorParameters<typeof Date>;
type Inst = InstanceType<typeof Date>; // Date
```

### 5. Unwrapping Promises: Awaited`<T>`!

**Recursively Unwraps Nested Promises From async Functions Cleanly:**

```typescript
async function fetchUser() { return { id: 1, role: 'admin' as const }; }

// ReturnType alone gives Promise<{...}> — pair cleanly with Awaited!
type LoadedUser = Awaited<ReturnType<typeof fetchUser>>;
// Type is exact `{ id: number; role: 'admin' }`!
```

### 6. Case-Transform Intrinsic Helpers

**String Literal Helpers:**

```typescript
type A = Uppercase<'hi'>;    // 'HI'
type B = Capitalize<'name'>; // 'Name'
```

### 7. Caveat: ReturnType on Overloads

> [!NOTE]
> `ReturnType<typeof overloadedFn>` and `Parameters<...>` ONLY read the **LAST overload** signature! Prefer concrete functions or type aliases when possible.

### 8. Common Function Utility Mistakes

- ❌ Writing `ReturnType<fetchUser>` directly on a JS function value without `typeof` (`ReturnType<typeof fetchUser>`!).
- ❌ Writing `Exclude<Obj, 'id'>` trying to remove an object field cleanly solved by `Omit<Obj, 'id'>`.

### 9. Key Points

- ✅ **Object:** `Pick`/`Omit`. **Union:** `Extract`/`Exclude`/`NonNullable`.
- ✅ Extract types from un-typed/3rd-party JS fns via `ReturnType<typeof fn>`.
- ✅ Unwrap async function payloads cleanly with **`Awaited<ReturnType<typeof fn>>`**.
- ✅ Always include `typeof` before JS values in `ReturnType` / `Parameters`.

---

## Page 19 — Indexed Access Lookups

*Sub-Property Types (User['addr']['city']), Array[number] Unions & Const Dictionaries*

> [!TIP]
> You can index an array type with [number] (Items[number]) to extract a clean union of its elements without importing separate types!

### 1. Drill Into Deep Object Property Types Cleanly

**Look Up Nested Fields Like JS Bracket Notation:**

```typescript
interface Company {
  id: string;
  billing: { currency: 'USD' | 'EUR'; vatId?: string };
}
type BillingInfo = Company['billing'];             // Nested object!
type Currency    = Company['billing']['currency']; // 'USD' | 'EUR'!
```

### 2. Bracket Lookup Rules!

- ❌ You MUST use **TYPE** inside `[...]` — never a plain JS const variable (`User[key]` fails unless `type K = typeof key; User[K]`!).

### 3. Index With [number] to Unpack Arrays & `as const` Lists!

**Single Array Definition Gives BOTH Runtime List AND Literal Union Type:**

```typescript
const PLAN_NAMES = ['free', 'pro', 'enterprise'] as const;

// Automatically derives exact union: 'free' | 'pro' | 'enterprise'!
type Plan = (typeof PLAN_NAMES)[number];
// Works on normal typed arrays too: UserList[number] -> User!
```

### 4. Get Union of ALL Object Values!

**T[keyof T] Idiom:**

```typescript
type StatusMap = { a: 200; b: 404 };
type Codes = StatusMap[keyof StatusMap];
// 200 | 404
```

### 5. Index With a Union of Keys

**Multi-Key Slice Union:**

```typescript
interface Ev { id: number; ok: boolean; msg: string; }
type Mix = Ev['id' | 'ok']; // number | boolean
```

### 6. Keep UI Dropdown Lists & Types Synced!

- ✅ Render dropdown `<option>` elements directly from `PLAN_NAMES.map(...)` while deriving **`type Plan = (typeof PLAN_NAMES)[number]`** — adding `'team'` to ONE array updates BOTH UI dropdown & TypeScript checks automatically!

### 7. Watch Out: Dot Notation NEVER Works in Types!

> [!NOTE]
> In type annotations, write **`User['billing']`** cleanly with brackets — `User.billing` (dot) ONLY reads namespaces or static class types!

### 8. Common Indexed Access Mistakes

- ❌ Writing `typeof PLAN_NAMES[number]` without parens sometimes confuses readers (prefer `(typeof PLAN_NAMES)[number]`).
- ❌ Trying `const k = 'id'; type X = User[k]` without `typeof k`.

### 9. Key Points

- ✅ Use **`Type['prop']['sub']`** cleanly to reference sub-shapes without redeclaring interfaces.
- ✅ Extract element union from `as const` array via **`(typeof ARR)[number]`**.
- ✅ Extract value union from object map via **`T[keyof T]`**.
- ✅ Always pass a **type** (literal string, `number`, or union) inside `[...]`.

---

## Page 20 — Mapped Types & Key Remap

*[K in keyof T], Adding/Removing +readonly / -?, Template `as` Remap & Filtering*

> [!TIP]
> Mapped types let you build dynamic Getters, Validators, Feature Flags & Event Handlers programmatically from any base interface!

### 1. How Mapped Types Loop Over Keys Like .map()

**Transform Every Property Uniformly Across Object Type T:**

```typescript
// Built-in Partial<T> & Mutable<T> under the hood:
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type FeatureFlags<T> = { [K in keyof T]: boolean };

// Remove `readonly` and `?` optional modifiers with `-` prefix:
type ConcreteMutable<T> = { -readonly [K in keyof T]-?: T[K] };
```

### 2. Modifier Operators (+ / -)

| Syntax | Effect |
|---|---|
| +readonly / -readonly | Add or strip readonly |
| +? / -? | Make optional or mandatory |

### 3. Key Remapping With `as` (TS 4.1+ Power Feature!)

**Generate Auto-Typed Getter Methods & Filter Keys Cleanly:**

```typescript
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
type UserGetters = Getters<{ name: string; age: number }>;
// Exact result: { getName: () => string; getAge: () => number }!
```

### 4. Filter Out Unwanted Keys via `never`!

**Keep ONLY String Props:**

```typescript
type OnlyStrings<T> = {
  [K in keyof T as
    T[K] extends string ? K : never
  ]: T[K];
};
```

### 5. Map Over Union of Objects (`in Union as ...`)

**Build Event Dispatch Lookup Table Directly From Action Union:**

```typescript
type Action = { type: 'save'; id: number } | { type: 'del' };
type Handlers = { [A in Action as A['type']]: (act: A) => void };
// Produces exact: { save: (act: ...) => void; del: (act: ...) => void }!
```

### 6. Why Write `string & K`?

- Since `keyof T` includes `string | number | symbol`, writing **`string & K`** filters out non-string `symbol` keys cleanly before `Capitalize<...>`!

### 7. Preserve Homomorphic Modifiers

> [!NOTE]
> Mapping directly over `K in keyof T` cleanly preserves existing `optional ?` & `readonly` modifiers from `T` automatically!

### 8. Common Mapped Type Mistakes

- ❌ Putting `Capitalize<K>` directly without `string & K` (`K` could be `symbol` -> TS Error!).
- ❌ Mapping into huge recursive objects (`DeepPartial`) inside library hot-paths without memoizing interfaces.

### 9. Key Points

- ✅ `{ [K in keyof T]: ... }` transforms every property value uniformly.
- ✅ Add or remove modifiers cleanly using `-readonly` and `-?`.
- ✅ Rename keys dynamically with `as` + Template Literal types.
- ✅ Exclude keys inside `as` conditionally by returning `never`!

---

## Page 21 — Conditional Types & infer

*T extends U ? X : Y, Naked Union Distribution, Disabling With [T] & infer Extraction*

> [!TIP]
> Conditional types DISTRIBUTE over union inputs automatically unless you wrap BOTH sides in brackets: [T] extends [U]!

### 1. Type-Level Ternary Logic (T extends U ? X : Y)

**Select Result Type Dynamically:**

```typescript
type IsArray<T> = T extends readonly any[]
  ? true
  : false;
type A = IsArray<string[]>; // true
type B = IsArray<number>;   // false
```

### 2. Extracting Sub-Types With `infer` Keyword!

**Capture Unwrapped Element, First Arg, or Nested Return Type Automatically:**

```typescript
type UnwrapArray<T> = T extends (infer Elem)[] ? Elem : T;
type Str  = UnwrapArray<string[]>; // string
type Same = UnwrapArray<boolean>;  // boolean (fallback!)

type FirstParam<F> = F extends (first: infer A, ...rest: any[]) => any ? A : never;
```

### 3. Distributive Behavior on Unions (Super Useful + Tricky!)

**Bare `T extends ...` Applies Member-by-Member Over Unions:**

```typescript
type Box<T> = T extends any ? { val: T } : never;
type B1 = Box<string | number>; // { val: string } | { val: number }!

// Disable Distribution With `[T] extends [any]` Tuple Wrapper:
type StrictBox<T> = [T] extends [any] ? { val: T } : never;
type B2 = StrictBox<string | number>; // { val: string | number }!
```

### 4. Distribution Flow

```mermaid
flowchart TB
    L0["Union: string | number"]
    L0 --> L1["Splits -> Fn<string> | Fn<number>"]
    L1 --> L2["Wrap [T] -> Stops Splitting!"]
```

### 5. Recursive `infer` Unwrapping (Like Awaited`<T>`!)

**Peel Arbitrarily Deep Layers:**

```typescript
type DeepUnwrap<T> =
  T extends Promise<infer U>
    ? DeepUnwrap<U>
    : T;
```

### 6. TS 4.7 Constrained `infer U extends ...`

**Guarantee Extracted Type Meets Constraint Without Extra Check:**

```typescript
type ExtractStr<T> = T extends { name: infer N extends string } ? N : never;
// Extracts literal name type guaranteed to be a string!
```

### 7. Defer Resolution Warning Inside Function Body

> [!NOTE]
> Inside a generic function body `function fn<T>(x: T): ReturnCond<T>`, TS CANNOT resolve conditional returns yet — cast ONLY the verified `return` or use overloads!

### 8. Common Conditional Mistakes

- ❌ Expecting `[boolean]` -> `Distribute<boolean>` returns `true | false` (`boolean` itself is `true | false` union cleanly surprised by `[T]` check!).
- ❌ Placing `infer` outside `T extends ...` `true` branch (`infer` ONLY exists in the `? trueBranch`!).

### 9. Key Points

- ✅ `T extends U ? X : Y` acts as compile-time `if/else` for generics.
- ✅ Declare local captured types inside constraints via **`infer X`**.
- ✅ Remember naked `T` **distributes over unions** (`Exclude<U, E>` uses this!).
- ✅ Wrap **`[T] extends [U]`** cleanly whenever you want atomic non-distributive checks.

---

## Page 22 — Template Literal Types

*Combinatorial String Unions, Route Parsing With infer, Event Names & Trim Types*

> [!TIP]
> Template Literal Types multiply string unions cleanly at compile time — e.g. 3 Methods x 2 Routes automatically creates all 6 typed combinations!

### 1. Cartesian Product of String Unions!

**Automatically Build All Event / CSS / Endpoint Names:**

```typescript
type Prop = 'name' | 'email';
type EventName = `${Prop}Changed`; // 'nameChanged' | 'emailChanged'

type Space = 'm' | 'p';
type Dir   = 't' | 'b';
type Size  = 2 | 4;
type Class = `${Space}${Dir}-${Size}`; // 'mt-2' | 'mt-4' | 'mb-2' | 'mb-4' ...
```

### 2. Built-In String Intrinsics

| Helper | Result on 'hello' |
|---|---|
| Uppercase`<S>` | 'HELLO' |
| Lowercase`<S>` | 'hello' |
| Capitalize`<S>` | 'Hello' |
| Uncapitalize`<S>` | Lower 1st char |

### 3. Parse Route Params Like Express / Hono!

**Extract ':id' & ':postId' Keys Straight From URL Strings:**

```typescript
type ExtractParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<`/${Rest}`>
    : Path extends `${string}:${infer Param}` ? Param : never;

type P = ExtractParams<'/users/:userId/posts/:postId'>; // 'userId' | 'postId'!
```

### 4. Pattern-Guarded Format Strings

**Reject Missing Prefix at Compile Time:**

```typescript
type Hex = `#${string}`;
type ApiUrl = `https://${string}`;
const c: Hex = '#3178C6'; // OK!
// const bad: Hex = 'red'; // Error!
```

### 5. Type-Safe Deep Dot Paths (i18n / CSS)

**Split String Cleanly:**

```typescript
type Split<S extends string, D extends string> =
  S extends `${infer H}${D}${infer T}`
    ? [H, ...Split<T, D>] : [S];
```

### 6. How TS Parses `${infer H}-${infer T}`

- **Non-Greedy First Match:** The first `${infer H}` matches up to the **first delimiter `-`**, while the trailing `${infer T}` captures the rest of the string cleanly (great for recursive splitting!).

### 7. Watch Union Explosion Limit (~100k items!)

> [!NOTE]
> Multiplying 4 unions of 20 items (`20^4 = 160,000` combinations) hits **`TS2590: Expression produces union too complex`** — keep unions focused!

### 8. Common Template Literal Mistakes

- ❌ Putting a raw runtime object inside `${...}` without implementing `.toString()` or restricting to `string | number | bigint | boolean`.
- ❌ Forgetting `string & K` intersection when interpolating `keyof T`.

### 9. Key Points

- ✅ Combine literal unions cleanly with backtick `` `${A}-${B}` ``.
- ✅ Validate URL / CSS prefixes (`#${string}`, `/${string}`) statically.
- ✅ Pair **`infer`** + template strings cleanly to build typed Route & SQL parsers.
- ✅ Avoid gigantic cartesian unions exceeding ~10,000 combinations.

---

## Page 23 — Classes & Access Control

*public/private vs ES #private, override Keyword, implements Contracts & Abstract Classes*

> [!TIP]
> TS 'private x' ONLY exists at compile time (`obj['x']` still leaks in JS!) — use ES `#x` for true runtime encapsulation!

### 1. TS Visibility vs Native ES2022 `#private`

| Modifier | Subclasses? | Outside Class? | JS Runtime Enforcement? |
|---|---|---|---|
| public (default) | Yes | Yes | Accessible everywhere |
| protected | Yes | No (Compile Error) | Accessible in compiled JS! |
| private (TS keyword) | No | No (Compile Error) | NONE! (obj['secret'] reads it!) |
| #private (JS ES2022!) | No | SyntaxError! | 100% Runtime Locked + Node 24 safe! |

### 2. strictPropertyInitialization

**Must Init Every Field:**

```typescript
class Svc {
  url: string;
  // Error unless assigned here OR inside constructor!
  constructor(url: string) {
    this.url = url;
  }
}
```

### 3. implements Interface & `override` Safety

**Contract Check + Catch Broken Base Method Renames (noImplicitOverride):**

```typescript
interface Logger { log(msg: string): void; }

class BaseLogger implements Logger {
  log(msg: string) { console.log(msg); }
}
class PrefixLogger extends BaseLogger {
  override log(msg: string) { super.log(`[APP] ${msg}`); } // Safe if Base changes!
}
```

### 4. Parameter Props Trade-off

**Shorthand vs Erasable:**

```typescript
// Legacy TS shorthand:
constructor(public id: string) {}
// Notice: Node 24 strip-types
// requires explicit assignment!
```

### 5. abstract Class Template Contracts

**Shared Logic + Required Abstract Hooks:**

```typescript
abstract class Repo<T> {
  abstract find(id: string): Promise<T | null>;
  async getOrThrow(id: string) {
    const x = await this.find(id);
    if (!x) throw new Error('404');
    return x;
  }
}
```

### 6. `implements` Does NOT Auto-Type Method Params!

- ❌ `class Dog implements CanBark { bark(vol) {} }` STILL leaves `vol` as implicit `any`! Always annotate class method params explicitly even when `implements` is present!

### 7. Prefer Plain Functions & Objects First

- TypeScript shines brightest with **plain objects + interfaces + pure functions** — reserve `class` mainly for stateful clients, custom `Error`s, and DI services!

### 8. Common Class Mistakes

- ❌ Adding `!` definite assignment (`user!: User;`) hiding uninitialized `undefined` runtime crashes.
- ❌ Passing unbound class method `btn.onClick = user.login` losing `this` (`user` -> `undefined`)!

### 9. Key Points

- ✅ Use **`#field`** for real runtime privacy & clean JS compatibility.
- ✅ Enable **`noImplicitOverride: true`** and annotate subclasses with `override`.
- ✅ Annotate method parameters explicitly even when using `implements`.
- ✅ Avoid `constructor(public x)` parameter properties if targeting Node 24 TS execution.

---

## Page 24 — Structural Typing & Branding

*Duck Typing, Function Parameter Contravariance & Opaque Branded ID Types*

> [!TIP]
> Because TS is structurally typed, UserId = string and OrderId = string are 100% interchangeable — use Branded Types to stop ID mix-up bugs!

### 1. Structural Compatibility (Duck Typing)

**Different Names, Compatible Shapes:**

```typescript
interface Cat { name: string }
interface Dog { name: string; breed?: string }
let pet: Cat = { name: 'Milo', breed: 'Pug' } as Dog;
// Works! Has name: string!
```

### 2. Branded / Nominal Types Prevent Swapped ID Bugs!

**Zero-Runtime Phantom Brand Tag Makes UserId != OrderId:**

```typescript
declare const brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [brand]: B };

type UserId  = Brand<string, 'UserId'>;
type OrderId = Brand<string, 'OrderId'>;
function fetchOrder(id: OrderId) {}

const uid = 'usr_1' as UserId;
// fetchOrder(uid); // COMPILE ERROR! Cannot pass UserId to OrderId param!
```

### 3. Function Variance Under strictFunctionTypes

- **Return Types are Covariant:** Function returning narrower subtype (`() => Dog`) safely fills `() => Animal`.
- **Function Params are Contravariant:** Handler accepting broader `(a: Animal) => void` safely fills `(d: Dog) => void` (`strictFunctionTypes` catches unsafe `(d: Dog) => void` passed as `(a: Animal) => void`!).

### 4. Method Shorthand Bivariance Trap!

**Prefer Arrow Prop Types Over Method Syntax in Strict Libs:**

```typescript
// Bivariant (less strict!):
interface A { fn(x: T): void }
// Strict Contravariant:
interface B { fn: (x: T) => void }
```

### 5. TS 4.7+ Variance Annotations (in / out)

**Faster Compiler Checks + Intent:**

```typescript
interface Reader<out T> { get(): T }
interface Writer<in T> { put(v: T): void }
```

### 6. Known Structural Soundness Limits

- ❌ **Mutable Array Aliasing:** TS treats `Dog[]` as compatible with `Animal[]` (read convenience) — pushing a `Cat` via `animals.push(cat)` can still sneak past compile time if aliases mix!

### 7. Validate Branded Values at Boundary

> [!NOTE]
> Pair Branding cleanly with **Zod `.brand<'UserId'>()`** or validated factory functions `parseUserId(s): UserId` so unvalidated raw strings never sneak in!

### 8. Common Structural Mistakes

- ❌ Calling `findOrder(userId, productId)` with two plain `string` types swapping arguments silently in production.
- ❌ Writing `type Empty = {}` thinking it forbids keys (`{ a: 1 }` matches `{}` structurally! Use `Record<string, never>` cleanly!).

### 9. Key Points

- ✅ Structural typing accepts any value having at least all required members.
- ✅ Use **Branded Types** (`unique symbol` or Zod `.brand`) for IDs, Cents, and Emails.
- ✅ Prefer property syntax `fn: (x: T) => void` over method syntax `fn(x: T)` in interfaces for strict variance checks.
- ✅ Restrict truly empty objects with `Record<string, never>`, never `{}`.

---

## Page 25 — .d.ts & Declaration Files

*How JS Libs Get Types (@types/*), declare module, Augmenting Global/Express & Env Typing*

> [!TIP]
> Never edit files inside node_modules/@types/* — write your own types.d.ts file with `declare module` cleanly in src/!

### 1. How TypeScript Pairs .js Runtime With .d.ts Types

```mermaid
flowchart LR
    N0["dist/index.js — Compiled JS Runtime"] --> N1["+ dist/index.d.ts — Pure Type Signatures"]
    N1 --> N2["Consumer VS Code — Full IntelliSense + Errors!"]
```

**Terminal — Install Community Types From DefinitelyTyped:**

```bash
$ npm install -D @types/node @types/express
# Libraries in TS bundle index.d.ts directly — no @types needed!
```

### 2. Vite Client Asset Env Types

**src/vite-env.d.ts:**

```typescript
/// <reference types="vite/client" />
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}
```

### 3. Untyped 3rd-Party Module & Static Asset Shims

**src/shims.d.ts:**

```typescript
declare module '*.svg' {
  const src: string;
  export default src;
}
declare module 'legacy-js-lib';
```

### 4. Module Augmentation (Extend Library Types Safely!)

**Add `req.user` to Express or Custom Props to Theme Cleanly:**

```typescript
// src/types/express.d.ts
import 'express-serve-static-core'; // MUST include an import/export so file is a MODULE!

declare module 'express-serve-static-core' {
  interface Request {
    user?: { id: string; role: 'admin' | 'member' };
  }
}
```

### 5. Declare Global Types Cleanly (declare global)

**Inside a Module File With import/export:**

```typescript
export {}; // Marks module!
declare global {
  interface Window {
    analytics?: { track(e: string): void };
  }
}
```

### 6. Generating .d.ts Libraries With tsc

**Library tsconfig.json Output Flags:**

```json
{
  "compilerOptions": {
    "declaration": true,       // Emits .d.ts files!
    "declarationMap": true,    // Go-to-Definition jumps directly to .ts source!
    "isolatedDeclarations": true // TS 5.5 blazing fast multi-core .d.ts emit!
  }
}
```

### 7. Script (.d.ts) vs Module (.d.ts) Trap!

> [!NOTE]
> A `.d.ts` file WITHOUT top-level `import` or `export` puts declarations in **global scope**; adding ANY `import`/`export` makes it module-scoped (requiring `declare global` for globals)!

### 8. Common .d.ts Mistakes

- ❌ Putting runtime implementations inside `.d.ts` (`declare` allows ONLY type signatures, zero runtime code!).
- ❌ Putting `declare module 'express' { ... }` WITHOUT an `import` — overwrites the entire express module instead of merging into it!!

### 9. Key Points

- ✅ Install `@types/<pkg>` only when packages lack bundled `.d.ts` files.
- ✅ Include `export {};` or an `import` before `declare module` so it **augments** rather than replaces!
- ✅ Add `declarationMap: true` in npm packages so Jump-to-Source works cleanly.
- ✅ Keep global ambient shims concise inside `src/types/*.d.ts`.

---

## Page 26 — Modules & Monorepos

*import type (verbatimModuleSyntax), NodeNext .js Rule, package.json exports & Project Refs*

> [!TIP]
> Always write `import type { User } from './types'` cleanly — eliminates dead runtime imports, prevents bundler warnings & avoids circular dependencies!

### 1. Type-Only Imports (`import type`) & `verbatimModuleSyntax`

**Explicit Split Between Runtime Values and Compile-Time Types:**

```typescript
// Stripped 100% from compiled JS output (safe across server <-> client bundles!):
import type { User, Order } from './types.js';
import { formatPrice, type Currency } from './money.js';

export type { User };
```

### 2. Why NodeNext Wants `.js` Extensions!

- With `"module": "NodeNext"`, write `import { x } from './utils.js'` EVEN WHEN the file is `utils.ts` (because TS doesn't rewrite import paths unless `rewriteRelativeImportExtensions` in TS 5.7+ is enabled!).

### 3. Modern npm Package `exports` Map (Condition Order!)

**CRITICAL: `types` Condition MUST Come FIRST Inside Each Export Block!:**

```json
{
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  }
}
```

### 4. Bundler Tooling Note

- ✅ Inside **Vite / Next / tsup** apps (`moduleResolution: "bundler"`), extensionless imports like `'@/lib/api'` work seamlessly!

### 5. Monorepo Project References (`tsc -b`)

```mermaid
flowchart TD
    P["Root: tsc -b --watch"] --> C0["packages/shared"]
    P --> C1["apps/api"]
    P --> C2["apps/web"]
```

**packages/shared/tsconfig.json:**

```json
{ "compilerOptions": { "composite": true, "declaration": true } } // Incremental sub-second rebuilds!
```

### 6. Just-in-Time Internal Packages

- In Vite/Turborepo workspaces using **custom export conditions** or `"main": "./src/index.ts"`, apps consume sibling monorepo `.ts` files instantly without intermediate builds!

### 7. Test Packages With attw!

**Terminal — Are The Types Wrong CLI:**

```bash
$ npx @arethetypeswrong/cli --pack .
# Catches CJS/ESM masquerading bugs!
```

### 8. Common Module Mistakes

- ❌ Importing a Prisma/DB server `User` value instead of `import type { User }` in a React browser component (crashes bundle trying to load Node SQL driver!).
- ❌ Putting `"import"` BEFORE `"types"` in `package.json` `exports` (TS stops on first match & fails!).

### 9. Key Points

- ✅ Enable **`verbatimModuleSyntax: true`** and adopt explicit `import type`.
- ✅ Remember Node ESM (`NodeNext`) imports look for `.js` extension (or TS 5.7 rewrite).
- ✅ List **`"types"` FIRST** inside every `package.json` `exports` entry.
- ✅ Validate published package resolution cleanly using `attw`.

---

## Page 27 — Async TypeScript

*Promise`<T>`, Promise.all Tuple Inference, Generic fetch`<T>`, Abort & no-floating-promises*

> [!TIP]
> Always enable ESLint rule `@typescript-eslint/no-floating-promises` — missing `await` on an async call silently bypasses try/catch & hides failures!

### 1. Typing async Functions & Generic Fetch Wrappers

**Clean Fetch Helper Returning Promise`<T>`:**

```typescript
async function fetchJson<T>(url: string, init?: RequestInit): Promise<T> {
  const res = await fetch(url, init);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<T>; // Better yet: pass Zod schema (Page 29!)
}
const users = await fetchJson<User[]>('/api/users'); // Type: User[]!
```

### 2. Promise`<T>` Return Rule

- Every `async` function MUST return `Promise<...>` (`async function f(): string` is a Syntax/TS Error!).

### 3. Promise.all Preserves Heterogeneous Tuple Types!

**Parallel Tuple Inference Automatically Matches Positional Order:**

```typescript
async function loadPage() {
  const [user, orders, count] = await Promise.all([
    fetchJson<User>('/api/me'),       // index 0 -> User
    fetchJson<Order[]>('/api/orders'), // index 1 -> Order[]
    Promise.resolve(42),               // index 2 -> number
  ]);
  // user: User, orders: Order[], count: number automatically!
}
```

### 4. Filtering Promise.allSettled Cleanly

**Type Guard for Fulfilled Results:**

```typescript
const isOk = <T,>(r: PromiseSettledResult<T>):
  r is PromiseFulfilledResult<T> =>
    r.status === 'fulfilled';
```

### 5. Typing Async Generators & Streams

**AsyncIterable`<T>`:**

```typescript
async function* streamLogs(): AsyncGenerator<string> {
  yield 'connected';
}
```

### 6. Floating Promises & Async Callbacks Trap

- ❌ Passing an `async` fn to `<button onClick={asyncFn}>` or `arr.forEach(async ...)` ignores the returned Promise cleanly — enable ESLint `no-misused-promises` + `no-floating-promises`!

### 7. Canceling Requests With Typed AbortSignal

**AbortSignal in Custom Helpers:**

```typescript
async function getDoc(id: string, signal?: AbortSignal) {
  return fetchJson<Doc>(`/docs/${id}`, { signal });
}
```

### 8. Common Async Mistakes

- ❌ Typing `Promise.all<User | Order>(...)` explicitly — drops crisp `[User, Order]` tuple inference! Let TS infer `Promise.all([...])`.
- ❌ Forgetting `res.json()` returns **`Promise<any>`** silently infecting callers unless parsed cleanly!

### 9. Key Points

- ✅ `Promise.all([p1, p2])` preserves exact positional tuple types natively.
- ✅ Narrow `Promise.allSettled` results with `r.status === 'fulfilled'`.
- ✅ Guard untyped `res.json()` (`any`) via Zod / schema validation.
- ✅ Turn on `no-floating-promises` ESLint check to catch forgotten `await`s!

---

## Page 28 — Errors, Result & `using`

*Why catch(e) Is unknown, Subclassing Errors, Result`<T, E>` Pattern & TS 5.2 using*

> [!TIP]
> Under strict mode, `catch (err)` types err as `unknown` (NOT any or Error) because JavaScript lets anything (`throw 'oops'`) be thrown!

### 1. Why Strict `catch (err)` Is `unknown`!

**Safe Error Extraction Helper Handles Errors, Strings & Weird Throws:**

```typescript
function getErrorMsg(err: unknown): string {
  if (err instanceof Error) return err.message;
  if (typeof err === 'string') return err;
  return 'Unknown unexpected error';
}
try { riskWork(); } catch (err) { log(getErrorMsg(err)); } // Strictly safe!
```

### 2. Typed Custom Domain Error

**Preserve Type + Code:**

```typescript
class HttpError extends Error {
  constructor(
    public readonly status: number,
    msg: string
  ) { super(msg); }
}
```

### 3. Functional Result`<T, E>` Pattern (Explicit Errors in Signature!)

**Unlike throw (Invisible to Callers!), Errors Become Compile-Checked Values:**

```typescript
type Result<T, E> = { ok: true; data: T } | { ok: false; error: E };

function parsePort(raw: string): Result<number, 'NOT_INT' | 'OUT_OF_RANGE'> {
  const n = Number(raw);
  if (!Number.isInteger(n)) return { ok: false, error: 'NOT_INT' };
  if (n < 1 || n > 65535)   return { ok: false, error: 'OUT_OF_RANGE' };
  return { ok: true, data: n };
} // Caller gets exact typed union of BOTH success AND expected error codes!
```

### 4. When to throw vs Result?

| Situation | Best Choice |
|---|---|
| Expected domain fails (404, bad coupon) | Return Result`<T, E>` |
| Fatal programmer bugs / invariants | throw new Error(...) |

### 5. TS 5.2 Resource Management: `using`!

**Auto-Closes DB Handles, File Locks & Temp Files When Scope Exits (Like C#/Python with):**

```typescript
function getDbHandle() {
  return {
    query: (s: string) => [],
    [Symbol.dispose]() { closeConnection(); }, // Called EVEN if error thrown!
  };
}
{ using db = getDbHandle(); db.query('SELECT 1'); } // Auto-disposed at }!
```

### 6. Async Resource Disposal

**await using:**

```typescript
await using conn = await openPool();
// Calls [Symbol.asyncDispose]()!
```

### 7. Don't Annotate `: any` in Catch!

- Keep `useUnknownInCatchVariables: true` (part of `strict: true` since TS 4.4) and route catches cleanly through `getErrorMsg(err)` or `instanceof` checks!

### 8. Common Error Mistakes

- ❌ Writing `catch (e: any) { return e.message; }` -> crashes with `undefined` if someone threw a non-Error or Axios wrapper!
- ❌ Throwing plain strings (`throw 'bad input'`) lacking stack traces.

### 9. Key Points

- ✅ Treat `catch (err)` as `unknown` and narrow with `instanceof Error`.
- ✅ Consider **`Result<T, E>`** (or `neverthrow`) cleanly for expected business failures.
- ✅ Adopt **`using` / `await using`** cleanly for guaranteed lock/stream disposal.
- ✅ Reserve `throw` for unexpected bugs & unreachable assertions (`assertNever`).

---

## Page 29 — Runtime Validation (Zod)

*Bridging Compile-Time vs Runtime Gap, z.infer`<typeof Schema>` & Safe API Boundaries*

> [!TIP]
> TypeScript types NEVER validate API responses or req.body at runtime — define a Zod schema ONCE and derive TS types via z.infer`<>`!

### 1. Single Source of Truth: Validate Once, Infer Types Free!

```mermaid
flowchart LR
    N0["1. Untrusted Input — JSON / Form / Env"] --> N1["2. Schema.safeParse() — Checks Real Types!"]
    N1 --> N2["3. Zero-Cost Type — z.infer<typeof S>"]
    N2 --> N3["4. 100% Typed App — Zero Lie Crashes!"]
```

### 2. Schema-First Object + Nested + Discriminated Union

**Define Validation Constraints & Automatic Type Extraction Together:**

```typescript
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(['admin', 'member']).default('member'),
  age: z.coerce.number().int().min(18).optional(),
});
export type User = z.infer<typeof UserSchema>; // Identical TS interface free!
```

### 3. safeParse() Never Throws!

**Clean Branching:**

```typescript
const res = UserSchema.safeParse(body);
if (!res.success) {
  return { err: res.error.flatten() };
}
// Below: res.data is exact `User`!
saveUser(res.data);
```

### 4. Fail Fast on Startup Env Vars!

**Validate process.env Cleanly:**

```typescript
const EnvSchema = z.object({
  PORT: z.coerce.number().default(3000),
  DB_URL: z.string().url(),
});
export const env = EnvSchema.parse(process.env);
```

### 5. Where Runtime Validation Belongs

| Boundary | Without Validation (BUG!) | With Zod / Valibot |
|---|---|---|
| REST / GraphQL req.body | req.body as User trusts attacker JSON blindly! | 400 Bad Request automatically on bad payload! |
| External fetch() API | Silent undefined.map crash if upstream API changes | Catches API drift immediately at edge! |
| Environment / localStorage | Empty string / '[object Object]' corrupts app | Fails cleanly or falls back safely! |

### 6. Valibot / ArkType Light Alternatives

- Need tiny tree-shakeable browser bundles (`< 2 KB`)? **Valibot** offers identical schema-first inference with modular functions!

### 7. Common Validation Mistakes

- ❌ Writing `interface User` AND `UserSchema` separately (drift out of sync!) — generate `type User = z.infer<typeof UserSchema>`!
- ❌ Re-validating data inside every internal helper (validate ONLY once at external IO edges!).

### 8. Key Points

- ✅ Remember TS types **do not run in production** — validate all external I/O!
- ✅ Define schemas once with **Zod** / **Valibot** and derive types via `z.infer`.
- ✅ Validate **startup `process.env`** with Zod so missing keys crash immediately cleanly.
- ✅ Use `safeParse()` for user-friendly validation errors on APIs/forms.

---

## Page 30 — Strict Config Flags

*Every Critical Flag Explained: strict, indexedAccess, verbatimModuleSyntax & erasableSyntaxOnly*

> [!TIP]
> Always start new repos with strict: true + noUncheckedIndexedAccess: true — turning strictness ON after 50,000 lines is 10x harder!

### 1. What `strict: true` Automatically Turns On (7 Sub-Flags!)

| Included Sub-Flag | Protection Added |
|---|---|
| noImplicitAny | Forbids invisible 'any' on untyped function parameters |
| strictNullChecks | Forbids assigning null/undefined without '? \| null' |
| strictFunctionTypes | Enforces contravariant param safety on function callbacks |
| strictBindCallApply | Checks arguments passed to .bind() / .call() / .apply() |
| strictPropertyInitialization | Requires class properties initialized in constructor |
| useUnknownInCatchVariables | Types catch (err) safely as unknown instead of any |

### 2. Modern Target vs Lib

- `target: 'ES2022'` controls JS output down-leveling (`#private`, `??`, `?.`).
- `lib: ['ES2023', 'DOM']` defines what global APIs TS knows exist!

### 3. Strictness BEYOND `strict: true` (Pro Defaults!)

| Extra Flag | Why Pros Add It | Recommended? |
|---|---|---|
| noUncheckedIndexedAccess | Stops arr[99] pretending to be non-undefined! | YES! Always enable |
| verbatimModuleSyntax | Forces 'import type' for clean bundler/Node transpiling | YES! |
| noImplicitOverride | Guards base class refactoring with required 'override' | YES |
| erasableSyntaxOnly (TS 5.8) | Ensures clean 100% erasable TS compatible w/ Node 24! | YES for Node 24/libs! |
| exactOptionalPropertyTypes | Stops `{ opt: undefined }` passing optional fields | Optional (very strict libs) |

### 4. Fast IDE + Build Hygiene Flags

**Speed & Strict Safety:**

```json
{
  "isolatedModules": true,
  "skipLibCheck": true,
  "resolveJsonModule": true,
  "noFallthroughCasesInSwitch": true
}
```

### 5. Separate App vs Test Configs (tsconfig.build.json)

**Keep src/ Cleanly Built While Allowing Test Globals:**

```json
// tsconfig.build.json extends base cleanly for publishing:
{
  "extends": "./tsconfig.json",
  "exclude": ["**/*.test.ts", "dist"]
}
```

### 6. See Computed Config Instantly

**Terminal — Inspect Final Resolved Flags:**

```bash
$ npx tsc --showConfig
```

### 7. Why `noUnusedLocals` Belongs in ESLint!

> [!NOTE]
> Keep `noUnusedLocals` / `noUnusedParameters` inside **ESLint** (warnings) rather than `tsconfig` — getting build failures for a temporary comment variable mid-debug slows iteration!

### 8. Common tsconfig Mistakes

- ❌ Setting `skipLibCheck: false` causing hundreds of errors inside incompatible `node_modules/@types` libraries.
- ❌ Forgetting `"noEmit": true` cleanly when Vite handles JS output (otherwise `tsc` drops stray `.js` clutter beside `.ts` files!).

### 9. Key Points

- ✅ Always include **`strict: true`** + **`noUncheckedIndexedAccess: true`**.
- ✅ Use **`"noEmit": true`** cleanly in Vite / Next.js apps (`tsc --noEmit` for CI).
- ✅ Enable **`verbatimModuleSyntax`** & **`skipLibCheck`** consistently.
- ✅ Inspect resolved effective options cleanly via `npx tsc --showConfig`.

---

## Page 31 — React 19 & DOM Types

*Typing React Props, ComponentPropsWithoutRef, Events, Refs & Context Safety*

> [!TIP]
> Always extend HTML button/input attributes via ComponentPropsWithoutRef<'button'> instead of manually re-typing onClick, disabled, className!

### 1. Typing React Component Props & Children Cleanly

**No React.FC Needed — Direct Param Typing + Extended Native Attributes:**

```tsx
import type { ComponentPropsWithoutRef, ReactNode } from 'react';

interface CardProps extends ComponentPropsWithoutRef<'div'> {
  title: string;
  footer?: ReactNode; // Accepts JSX, strings, numbers, null!
}
export function Card({ title, footer, children, className, ...rest }: CardProps) {
  return <div className={className} {...rest}><h3>{title}</h3>{children}{footer}</div>;
}
```

### 2. React 19 Ref Prop Typing!

**No forwardRef Needed in React 19:**

```tsx
interface InputProps extends
  ComponentPropsWithRef<'input'> {
  label: string;
}
// Includes `ref` cleanly!
```

### 3. Typing React Hooks & Nullable DOM Refs

**Explicit Generic Needed Whenever State or Ref Starts Null:**

```tsx
const [user, setUser] = useState<User | null>(null);
const [status, setStatus] = useState<'idle' | 'loading' | 'err'>('idle');

// DOM Element Ref (null before mount):
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus(); // Safely optional-chained!
```

### 4. Typing Common DOM Events

| Event | Exact React TS Type |
|---|---|
| onChange | ChangeEvent`<HTMLInputElement>` |
| onSubmit | FormEvent`<HTMLFormElement>` |
| onClick | MouseEvent`<HTMLButtonElement>` |

### 5. Null-Safe `createContext` Guard Hook

**Eliminates Nullable Checks Across Every Consumer Component:**

```tsx
const AuthCtx = createContext<AuthValue | null>(null);
export function useAuth(): AuthValue {
  const val = use(AuthCtx); // Or useContext(AuthCtx)
  if (!val) throw new Error('Wrap tree in <AuthProvider>');
  return val; // Callers get non-null `AuthValue` directly!
}
```

### 6. Generic React List Component

**Preserves Item Type T:**

```tsx
function List<T>({ rows, render }: {
  rows: T[]; render: (r: T) => ReactNode;
}) { return <>{rows.map(render)}</>; }
```

### 7. CSS Properties Object Typing

**Valid Inline Style Checking:**

```tsx
const style: React.CSSProperties = { marginTop: 8 };
// Custom CSS vars need cast cleanly or module CSS!
```

### 8. Common React + TS Mistakes

- ❌ Writing `createContext<Auth>({} as Auth)` (silently hides missing `<AuthProvider>` bug at runtime -> use `null` + guard hook!).
- ❌ Typing `children: JSX.Element` (blocks strings, arrays & conditional fragments — always use **`ReactNode`**!).

### 9. Key Points

- ✅ Type props directly (`function Btn({ ... }: Props)`); skip `React.FC`.
- ✅ Extend native DOM props via `ComponentPropsWithoutRef<'tag'>`.
- ✅ Wrap `createContext<T | null>(null)` cleanly in a non-null `use*()` hook.
- ✅ Always use **`ReactNode`** for `children` and slot props.

---

## Page 32 — Backend, APIs & ORMs

*Typed Express Request, End-to-End Inference (Hono/tRPC), Prisma/Drizzle & Node 24*

> [!TIP]
> Pair Zod validation with ORMs like Prisma or Drizzle so DB schemas, server handlers & frontend API clients share ONE inferred TypeScript source of truth!

### 1. Fullstack Type-Safety Flow (Zero Manual Duplicate Types!)

```mermaid
flowchart LR
    N0["DB Schema — Drizzle / Prisma"] --> N1["Validated API — Zod + Server Handler"]
    N1 --> N2["Exported Router Type — AppType / tRPC"]
    N2 --> N3["Frontend UI Client — Full Autocomplete!"]
```

### 2. Typing Express Handlers & Params Cleanly

**Generic Params & Validated Body:**

```typescript
app.post('/users/:id', (
  req: Request<{ id: string }, unknown, { name: string }>,
  res: Response
) => {
  const { id } = req.params; // Typed string!
  const parsed = BodySchema.parse(req.body);
  res.json({ id, ...parsed });
});
```

### 3. Modern Typed Backends: Hono & tRPC RPC!

**Frontend `hc<AppType>` Gets Instant URL + Payload Autocomplete:**

```typescript
const app = new Hono()
  .get('/posts/:id', c => c.json({ id: c.req.param('id'), title: 'Hi' }));
export type AppType = typeof app;

// In React frontend (separate file — imports ONLY type!):
const res = await client.posts[':id'].$get({ param: { id: '42' } }); // Typed!
```

### 4. Drizzle / Prisma Type Inference

**SQL Queries Type-Checked Against Schema Before Running:**

```typescript
// Drizzle ORM infers exact partial columns automatically:
const rows = await db
  .select({ id: users.id, email: users.email })
  .from(users);
// rows type is exact: { id: number; email: string }[]!
```

### 5. Node 24 Native TypeScript CLI

**Terminal — Direct Server Execution:**

```bash
$ node server.ts
$ node --watch src/app.ts
# Requires erasable TS only!
```

### 6. Don't Trust req.body Without Runtime Parse

> [!NOTE]
> Even when Express `Request` annotates `Body` as `{ name: string }`, Express does **ZERO** runtime validation — ALWAYS run `Zod.safeParse(req.body)` inside route middleware!

### 7. Common Backend TS Mistakes

- ❌ Returning raw DB ORM row objects directly in `res.json(user)` cleanly exposing `passwordHash` (select explicit safe columns or `Pick`!).
- ❌ Trying `tsx` / `ts-node` complexity on tiny scripts when Node 24 executes clean `.ts` natively!

### 8. Key Points

- ✅ Validate `req.body`, `req.query`, & `env` with **Zod** at backend boundaries.
- ✅ Let **Prisma / Drizzle** infer DB select projections cleanly.
- ✅ Use **tRPC** or **Hono RPC** to share backend API contracts without manual DTO sync.
- ✅ Run backend scripts seamlessly using modern **Node 24 native `.ts` execution**.

---

## Page 33 — Decorators (TS 5.0+ Spec)

*Standard ES Decorators vs Legacy experimentalDecorators, Context Hook & When to Skip*

> [!TIP]
> Standard TS 5.0+ Decorators work out-of-the-box WITHOUT experimentalDecorators: true — reserve them mainly for frameworks (NestJS/Angular/Lit)!

### 1. TS 5.0 Standard Method Decorator Example

**Log Timing Cleanly Using ClassMethodDecoratorContext:**

```typescript
function logged<This, Args extends any[], Ret>(
  target: (this: This, ...args: Args) => Ret,
  ctx: ClassMethodDecoratorContext<This, typeof target>
) {
  const name = String(ctx.name);
  return function (this: This, ...args: Args): Ret {
    console.log(`Calling ${name}`);
    return target.apply(this, args);
  };
}
```

### 2. Applying the Decorator

**Declarative @logged Method:**

```typescript
class ApiClient {
  @logged
  getUser(id: string) {
    return id;
  }
}
```

### 3. Standard TS 5.0+ vs Legacy experimentalDecorators

| Feature | TS 5.0+ Standard (ES Stage 3) | Legacy experimentalDecorators |
|---|---|---|
| tsconfig Flag Needed? | None! Works natively! | experimentalDecorators: true |
| Parameter Decorators (@Body) | Not in Stage 3 spec | Required by NestJS / Angular DI |
| emitDecoratorMetadata | Uses Symbol.metadata instead | reflect-metadata polyfill required |
| Auto `accessor` Keyword | Yes! (accessor x = 1) | No |

### 4. Clean Functional Alternative!

- ✅ Outside OOP frameworks, simple Higher-Order Functions `const timedSave = withLog(save)` beat Decorators with zero magic!

### 5. Auto-Accessor Fields (TS 4.9/5.0 `accessor`)

**Reactive Get/Set Hooks Cleanly:**

```typescript
class Store {
  @observed
  accessor count = 0;
} // Auto-generates private slot + getter/setter!
```

### 6. Context Metadata Initialization (ctx.addInitializer)

- Inside a standard decorator, call `ctx.addInitializer(function() { this.method = this.method.bind(this); })` cleanly to auto-bind methods per instance (replaces manual `.bind(this)`!).

### 7. Important Syntax Erasure Caveat

> [!NOTE]
> Because `@decorator` modifies runtime JS behavior, decorators require a compile/bundler step (`tsc` / Vite / Rollup) rather than Node's bare type-stripping!

### 8. Common Decorator Mistakes

- ❌ Turning on `experimentalDecorators` when writing new TS 5+ libraries (incompatible method signatures!). Check which spec your framework (e.g. NestJS vs Lit) expects.
- ❌ Forgetting `function(this: This, ...)` inside wrapper and accidentally returning an arrow function losing instance `this`!

### 9. Key Points

- ✅ TS 5.0+ implements the standard TC39 Decorators spec natively.
- ✅ Keep regular function wrappers (`withAuth(fn)`) for functional codebases.
- ✅ Enable `experimentalDecorators` ONLY when NestJS/TypeORM docs explicitly need it.
- ✅ Never use arrow functions as returned method decorator replacements.

---

## Page 34 — Assertions (as) & Escape Hatches

*When `as` Is Valid (DOM Elements) vs Dangerous, Non-Null !, satisfies & @ts-expect-error*

> [!TIP]
> Treat every `as Foo` and `!` assertion like turning off your car's airbag — only use when you KNOW more than TypeScript (like document.querySelector)!

### 1. Legitimate `as` vs Unsafe 'Trust Me' Lying!

**Narrowing DOM Types Safely vs Lying About API Data:**

```typescript
// VALID: DOM selector returns generic Element | null, you know HTML guarantees <canvas>:
const canvas = document.getElementById('chart') as HTMLCanvasElement | null;
canvas?.getContext('2d');

// DANGEROUS LIE: Forcing arbitrary unparsed JSON into User skips ALL runtime safety!
// const user = JSON.parse(raw) as User; // Silent undefined crashes ahead!
```

### 2. Safer DOM Narrowing Alternative!

**Zero `as` Needed With instanceof:**

```typescript
const el = document.getElementById('chart');
if (el instanceof HTMLCanvasElement) {
  el.getContext('2d'); // 100% Proven!
}
```

### 3. Non-Null Assertion (`!`) & Safer Replacements

| Risky `!` Syntax | Clean Safe Alternative |
|---|---|
| user!.name | user?.name ?? 'Anon' (or early guard!) |
| map.get(k)! | const v = map.get(k); if (!v) throw ...; |
| arr.find(...)! | Check explicit `if (!item)` cleanly |

### 4. `@ts-expect-error` Strictly Beats `@ts-ignore`!

**Self-Cleaning Suppression Comment (Always Include Reason!):**

```typescript
// GOOD: Throws TS error itself if the underlying bug gets fixed later -> prompts cleanup!
// @ts-expect-error Legacy v2 types omit custom header
client.setHeader('X-Custom', '1');

// BAD: `@ts-ignore` silently rots forever even after library upgrades!
```

### 5. Double Assertion (`x as unknown as T`)

- ❌ TypeScript blocks impossible direct casts (`'hello' as number`). Writing `'hello' as unknown as number` forces it cleanly ONLY inside test mocks (`{} as unknown as Req`) — never in prod business logic!

### 6. Assert Never vs Unsafe Cast Comparison

- ✅ In unit tests: **`vi.fn()`**, partial test mocks (`mockUser()`), and `satisfies Partial<User>` keep tests cleanly typed without spreading `as any`!

### 7. Enforce via ESLint

- Enable `@typescript-eslint/no-explicit-any`, `no-non-null-assertion`, and `ban-ts-comment` (`ts-expect-error` with description)!

### 8. Common Escape Hatch Mistakes

- ❌ Casting away `undefined` on `arr[0]!` or `find()!` ignoring real empty-state bugs in production.
- ❌ Silencing mysterious errors with `// @ts-ignore` instead of fixing root types or using documented `@ts-expect-error`.

### 9. Key Points

- ✅ Prefer **narrowing** (`instanceof`, `typeof`, Zod) & **`satisfies`** over `as` casts.
- ✅ Avoid postfix **`!`** assertions in application logic; write explicit `if` guards.
- ✅ Always prefer **`@ts-expect-error: reason`** over `@ts-ignore`.
- ✅ Never use `as any` in production modules — isolate messy shims cleanly.

---

## Page 35 — Recursive Type Transforms

*DeepReadonly`<T>`, DeepPartial`<T>`, Dot-Notation Paths`<T>`, Tail Recursion & Depth Caps*

> [!TIP]
> Before writing complex 40-line type-level recursion puzzles, verify whether a clear simpler concrete helper keeps DX & IDE speed 10x better!

### 1. Recursive `DeepReadonly<T>` & `DeepPartial<T>`

**Stop Skipping Function & Date Leaves Cleanly:**

```typescript
type Primitive = string | number | boolean | bigint | symbol | null | undefined;

type DeepReadonly<T> =
  T extends Primitive | ((...args: any[]) => any) | Date ? T
  : T extends (infer U)[] ? readonly DeepReadonly<U>[]
  : { readonly [K in keyof T]: DeepReadonly<T[K]> };
```

### 2. Why Check `Date` / `Function` First?

- ❌ Applying `{ [K in keyof T]: ... }` directly onto a function or `Date` strips call signatures & methods — bail out early on leaf objects!

### 3. Extracting Nested Dot Paths: `Paths<Obj>`

**Type-Safe Form Fields / i18n Keys ('billing.address.zip'):**

```typescript
type Paths<T> = T extends object
  ? { [K in keyof T & (string | number)]:
        T[K] extends object ? `${K}` | `${K}.${Paths<T[K]>}` : `${K}`
    }[keyof T & (string | number)]
  : never;
type Key = Paths<{ user: { name: string; age: number } }>; // 'user' | 'user.name' | 'user.age'!
```

### 4. Readable Tooltip Trick: `Prettify<T>`!

**Flatten Messy `A & B & Omit<...>` Hover Popups:**

```typescript
type Prettify<T> = {
  [K in keyof T]: T[K];
} & {};
// Clean IDE flat `{ a: string; b: number }`!
```

### 5. Tail-Recursion & Instantiation Depth Limits (TS2589)

**Accumulate Tuple Cleanly Inside Extra `Acc extends any[] = []` Param (~1000 Deep!):**

```typescript
type BuildTuple<N extends number, Acc extends unknown[] = []> =
  Acc['length'] extends N ? Acc : BuildTuple<N, [...Acc, unknown]>;
type T4 = BuildTuple<4>; // [unknown, unknown, unknown, unknown] (TS allows ~1000 tail depth!)
```

### 6. Type-Fest Library Shortcut

- ✅ Instead of maintaining tricky recursive utilities manually, check **`type-fest`** (`JsonValue`, `Simplify`, `Paths`, `PartialDeep`) cleanly tested against edge cases!

### 7. Simplify Complex Hovers With `Prettify<T>`

- Users hovering your library types see crisp `{ id: string; ok: boolean }` instead of raw `Omit<A, 'x'> & Pick<B, 'y'>`!

### 8. Common Type-Level Mistakes

- ❌ Putting unbounded recursive types (`Paths<PrismaNode>`) on cyclic ORM/DOM objects -> hits `TS2589` infinite recursion depth immediately!
- ❌ Reinventing brittle recursive `DeepPartial` breaking Arrays, Maps, and Functions.

### 9. Key Points

- ✅ Always exclude `Function` / `Date` / `RegExp` in recursive mapped types.
- ✅ Flatten unreadable hover unions/intersections cleanly via **`Prettify<T>`**.
- ✅ Use tail-recursive accumulator params cleanly when counting tuple lengths.
- ✅ Prefer `type-fest` and keep app domain types readable for teammates!

---

## Page 36 — Compiler Speed & Errors

*Keeping tsc Sub-Second, interface extends vs &, Trace Profiling & Reading TS Errors*

> [!TIP]
> Read multi-line TypeScript error messages BOTTOM-UP — the very last line pinpoints the exact mismatched property (`Type 'string' is not assignable to 'number'`)!

### 1. Top 5 Speed Optimizations for Large TypeScript Repos

| Bottleneck | Faster Pattern (10x Cache Hit!) | Flag / Rule |
|---|---|---|
| Large `&` Intersections (A & B & C) | interface D extends A, B, C { ... } | TS caches flat named interfaces! |
| Giant Dynamic Return Inference | Add explicit return type on exported fns | isolatedDeclarations / fast .d.ts |
| Re-checking node_modules .d.ts | skipLibCheck: true in tsconfig | Huge instant win! |
| Single 300k-line tsconfig compilation | Monorepo Project References (`tsc -b`) | Incremental .tsbuildinfo cache! |
| Unbounded `include: ['**/*']` | Tighten `include: ['src']`, `exclude` dist | Zero wasted file watching |

### 2. Profile Slow Types With CLI Trace!

**Terminal — Find Exact Slow Types & Files:**

```bash
$ npx tsc --extendedDiagnostics
$ npx tsc --generateTrace ./trace
# Open trace.json cleanly!
```

### 3. How to Decode Multi-Level TS Error Stacks (Bottom-Up!)

**Don't Panic at 10 Nested Lines — Start at the Final Specific Property Mismatch:**

```typescript
error TS2322: Type '{ user: { id: string } }' is not assignable to type 'Payload'.   // <-- Outer symptom
  Types of property 'user' are incompatible.
    Types of property 'id' are incompatible.
      Type 'string' is not assignable to type 'number'.                         // <-- EXACT ROOT BUG!!
```

### 4. Breaking Circular Inference Errors (TS7022)

**Add Explicit Return Annotation to Break Mutual Recursion:**

```typescript
// ERROR: implicitly has type 'any' because it references itself cleanly:
const f = (): number => g();
const g = () => f(); // Explicit `: number` breaks loop instantly!
```

### 5. Quick VS Code Reload Command

- Installed packages or changed `tsconfig.json` and IDE looks stuck? Press `Ctrl+Shift+P` -> **`TypeScript: Restart TS Server`**!

### 6. Avoid Massive Auto-Generated Unions in Hot JSX

- Keep giant Icon name unions (`5,000` SVGs) or complex Tailwind string combinators lean so autocomplete pops up in `< 50ms`!

### 7. Common Compiler Perf Mistakes

- ❌ Creating `type Props = Base1 & Base2 & Base3` everywhere inside components instead of `interface Props extends ...`.
- ❌ Forgetting to pass `--incremental` / `composite` cleanly on monorepo builds.

### 8. Key Points

- ✅ Always read long nested TypeScript error stacks **bottom-up**.
- ✅ Prefer `interface B extends A` over `&` intersections cleanly.
- ✅ Annotate explicit return types on complex exported library functions.
- ✅ Diagnose sluggish IDE / CI checking cleanly with `--extendedDiagnostics`.

---

## Page 37 — Linting & Formatting

*typescript-eslint Type-Aware Rules, no-floating-promises, Biome Speed & Clean CI*

> [!TIP]
> tsc verifies types, while type-aware typescript-eslint catches critical logic traps like forgotten await, unsafe 'any' leaks & await on non-promises!

### 1. High-Value Type-Aware ESLint Rules (Recommended Strict!)

| typescript-eslint Rule | Silent Bug It Prevents |
|---|---|
| no-floating-promises | Forgotten `await` or missing `.catch()` on async call! |
| no-misused-promises | Passing `async () => ...` where sync `() => void` expected (e.g. if(asyncFn()))! |
| no-explicit-any | Blocks lazy `: any` annotations unless justified cleanly |
| consistent-type-imports | Auto-fixes `import { User }` -> `import type { User }` on save! |
| switch-exhaustiveness-check | Flags non-exhaustive switch over unions even WITHOUT `assertNever`! |

### 2. Modern ESLint v9 Flat Config

**eslint.config.mjs:**

```typescript
import tseslint from 'typescript-eslint';
export default tseslint.config(
  tseslint.configs.recommendedTypeChecked,
  { languageOptions: {
    parserOptions: { projectService: true }
  }}
);
```

### 3. Why Keep Formatting Separate From Lint Logic

- ✅ Let **Prettier** (or **Biome**) format commas, quotes & wrapping in `< 10ms` while **ESLint** checks real code bugs & imports!

### 4. Biome: All-In-One Rust Alternative (10x–30x Faster!)

**Terminal — Ultra-Fast Rust Lint + Format Check:**

```bash
$ npx @biomejs/biome check --write src/
# Replaces BOTH ESLint + Prettier cleanly for many TS/React projects!
```

- Need deep type-graph rules (`no-floating-promises`) across multi-file projects? Pair **typescript-eslint `projectService`**!

### 5. Recommended CI Check Pipeline

```mermaid
flowchart LR
    N0["1. Format Check — prettier / biome"] --> N1["2. Static Lint — eslint ."]
    N1 --> N2["3. Type Check — tsc --noEmit"]
    N2 --> N3["4. Unit & Type Tests — vitest run"]
```

### 6. VS Code Format-on-Save Tip

- Enable `"editor.formatOnSave": true` + Prettier/Biome + ESLint `source.fixAll` cleanly in `.vscode/settings.json`!

### 7. Common Lint Setup Mistakes

- ❌ Enabling `recommendedTypeChecked` WITHOUT ESLint caching on huge repos (pass `--cache` in CI/scripts!).
- ❌ Leaving Prettier & ESLint conflicting on semicolons or quote rules.

### 8. Key Points

- ✅ `tsc` alone does NOT enforce `await` on Promises — add **`no-floating-promises`**!
- ✅ Use `consistent-type-imports` cleanly to maintain bundle hygiene.
- ✅ Separate formatting (**Prettier/Biome**) from static type-aware lint.
- ✅ Run **Lint + `tsc --noEmit` + Tests** automatically on every PR.

---

## Page 38 — Type Testing & Packaging

*Vitest expectTypeOf Assertions, Negative @ts-expect-error Tests & tsup Library Builds*

> [!TIP]
> If you write complex generic hooks or shared npm utilities, test BOTH runtime outputs AND inferred return types with Vitest `--typecheck`!

### 1. Compile-Time Type Assertions in Vitest (`expectTypeOf`)

**Test Generic Inference & Reject Invalid Inputs Automatically:**

```typescript
import { describe, it, expectTypeOf } from 'vitest';

describe('pluck helper types', () => {
  it('infers exact property type & rejects wrong keys', () => {
    const user = { id: 1, name: 'Ada' };
    expectTypeOf(pluck(user, 'name')).toEqualTypeOf<string>();
    // @ts-expect-error key 'email' does not exist on user!
    pluck(user, 'email');
  });
});
```

### 2. Run Type Tests in Vitest

**Terminal — Execute Runtime + Type Suite:**

```bash
$ npx vitest run --typecheck
# Fails build if type inference breaks!
```

### 3. Publishing Clean TypeScript npm Packages (`tsup`)

**Terminal — Bundle ESM + Clean .d.ts Rollups in 1 Second:**

```bash
$ npx tsup src/index.ts --format esm --dts --clean
```

**Verified package.json Publishing Fields:**

```json
{
  "type": "module",
  "files": ["dist"],
  "exports": { ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js" } }
}
```

### 4. Don't Export Internal Private Types!

- Check generated `dist/index.d.ts` — verify helper types are cleanly resolved (`export interface PublicOpt`) with zero leaking local test imports!

### 5. Typing Test Mocks Safely (No `as any` Spread!)

**Create Factory Helpers With Clean Defaults + Overrides:**

```typescript
function buildMockUser(overrides: Partial<User> = {}): User {
  return { id: 'u1', name: 'Test', role: 'member', ...overrides };
} // Every test stays 100% type-safe even when adding required User fields later!
```

### 6. Verify Package Exports Before Push

- ✅ Always run **`npx publint`** and **`npx @arethetypeswrong/cli --pack`** cleanly before publishing packages to npm!

### 7. Negative Test Bonus via `@ts-expect-error`

> [!NOTE]
> Wrapping an intentionally invalid call in `// @ts-expect-error` guarantees your generic constraint ACTUALLY rejects invalid usage — if your constraint weakens later, Vitest/`tsc` fails immediately!

### 8. Common Type-Testing Mistakes

- ❌ Mocking objects with `user as any` in 50 tests -> refactoring `User` misses all broken test fixtures!
- ❌ Shipping un-built `.ts` files expecting external Node/CJS apps to compile them cleanly without exports `.d.ts`.

### 9. Key Points

- ✅ Use **`buildMockX(overrides)`** factories instead of `as any` in test files.
- ✅ Verify complex library generics with Vitest **`expectTypeOf`** + `@ts-expect-error`.
- ✅ Bundle distributable libraries cleanly with **`tsup --dts`** / **`unbuild`**.
- ✅ Validate final package tarball cleanly via **`publint`** + **`attw`**.

---

## Page 39 — Typed Design Patterns

*Typed Event Emitters, Type-State Builders, Branded Money & Type-Safe Routing*

> [!TIP]
> Good TypeScript eliminates runtime bugs cleanly through types (`Make illegal states unrepresentable`) without writing bloated boilerplate factories!

### 1. Type-Safe Pub/Sub Event Bus (`Record` Event Map)

**Strict Payload Type Checking Automatically Per Event Name:**

```typescript
type AppEvents = {
  'user:login': { userId: string };
  'cart:empty': undefined;
};
function emit<K extends keyof AppEvents>(evt: K, payload: AppEvents[K]) {}

emit('user:login', { userId: 'u1' }); // Payload strictly verified!
// emit('user:login', { bad: 1 });    // Compile Error!
```

### 2. Why Record Map Beats Loose Strings

- ✅ Typo `'user:logn'` fails immediately AND listeners know `payload.userId` type automatically!

### 3. Compile-Time State Machine / Builder Pattern

**Prevent Calling .send() Before Setting Target URL:**

```typescript
class RequestBuilder<HasUrl extends boolean = false> {
  url(u: string): RequestBuilder<true> { return this as unknown as RequestBuilder<true>; }
  // Type-level gate (`this: RequestBuilder<true>`)!
  send(this: RequestBuilder<true>) { return fetch('...'); }
}
new RequestBuilder().url('/api').send(); // Compiles!
// new RequestBuilder().send();         // COMPILE ERROR! Missing .url()!
```

### 4. Zero-Cost Branded Currency Math

**Keep USD != EUR Separate:**

```typescript
type Cents<Curr> = number & {
  readonly __curr: Curr;
};
const usd = (n: number) => n as Cents<'USD'>;
// Can't add USD + EUR cleanly!
```

### 5. Typed Dependency Injection Without Heavy Frameworks

**Plain Function Parameter Context:**

```typescript
interface Deps { db: Database; now: () => Date }
async function billUser(id: string, deps: Deps) {}
```

### 6. Make Optional Args Explicit With Option Objects

**Avoid Unreadable `connect(true, false, null, 3000)` Boolean Soup:**

```typescript
interface ConnectOpts { host: string; ssl?: boolean; timeoutMs?: number; retries?: number; }
function connect({ host, ssl = true, timeoutMs = 5000, retries = 3 }: ConnectOpts) {}
```

### 7. Don't Over-Abstract Domain Models!

> [!NOTE]
> Start with straightforward **Discriminated Unions + Plain Interfaces + Functions**. Introduce Phantom Type-State Builders ONLY for public SDKs/libraries where misuse hurts!

### 8. Common Pattern Mistakes

- ❌ Copying Java `AbstractSingletonProxyFactoryBean` hierarchies into TypeScript (plain object interfaces & higher-order functions stay cleaner!).
- ❌ Writing 5 unnamed boolean parameters instead of a clean typed `Options` interface.

### 9. Key Points

- ✅ Map events & registries cleanly via `{ [event]: Payload }` lookup interfaces.
- ✅ Replace boolean flags & unlinked fields with **Discriminated State Unions**.
- ✅ Guard critical units (IDs, Cents, Seconds vs Ms) cleanly via **Branded Types**.
- ✅ Prefer plain Dependency Objects (`deps: AppDeps`) over magic reflection DI.

---

## Page 40 — JS to TS Migration

*5-Phase Zero-Downtime Roadmap: allowJs, // @ts-check, strictNullChecks & File-by-File*

> [!TIP]
> NEVER try a 'Big Bang' rewrite freezing product features for 3 months — migrate incrementally module-by-module bottom-up starting from core leaf helpers!

### 1. The Proven 5-Phase Incremental Migration Roadmap

```mermaid
flowchart LR
    N0["1. Add tsconfig — allowJs: true, strict: false"] --> N1["2. JSDoc Types — // @ts-check Top Files"]
    N1 --> N2["3. Rename Bottom-Up — utils.js -> utils.ts"]
    N2 --> N3["4. Enable strict: true — (Strict New Files First!)"]
    N3 --> N4["5. strictNullChecks — + Cleanup Checklist"]
```

### 2. Phase 1–2: Type Safety Inside Existing `.js` Files

**Zero Build Risk — Turn On Typechecking Per File With 1 Comment:**

```js
// @ts-check
/** @param {string} id @returns {Promise<import('./types').User>} */
export async function getUser(id) {
  return api.get(`/users/${id}`);
}
```

**Starter Transitional tsconfig.json:**

```json
{ "compilerOptions": { "allowJs": true, "checkJs": false, "strict": false } }
```

### 3. Which Files to Convert First?

- ✅ **1st:** Pure math/string/API types (`types.ts`, `utils.ts`).
- ✅ **2nd:** Shared API clients & hooks.
- ✅ **Last:** Top-level pages & legacy glue.

### 4. Phase 3–4: Strict File-by-File Ratchet

- Keep global `strict: true` ON for new repos or use **`typescript-strict-plugin`** / ESLint rules (`no-explicit-any`) so new `.ts` files stay 100% strict while old `.js` files convert steadily!
- Track legacy TODOs via dated comments: `// @ts-expect-error MIGRATE-2026: type req`.

### 5. Instant Rename Without Messy Diffs

**Terminal — Preserve Git Blame Cleanly:**

```bash
$ git mv helpers.js helpers.ts
$ git commit -m 'rename js -> ts'
# Commit type fixes separately cleanly!
```

### 6. Skip Unnecessary JSDoc Once `.ts`!

- Once a file becomes `.ts`, move types inline (`(id: string): User`) cleanly and keep JSDoc strictly for human docs comments!

### 7. Common Migration Mistakes

- ❌ Renaming 500 `.js -> .ts` files in one commit and slapping `as any` on 2,000 errors (creates false safety!).
- ❌ Trying to mix `strict: true` immediately on 100k untyped JS lines at once without bottom-up order.

### 8. Key Points

- ✅ Migrate **bottom-up** starting from shared types & leaf utility helpers.
- ✅ Commit pure `git mv .js .ts` renames separately so Git history survives!
- ✅ Use `allowJs: true` + `// @ts-check` cleanly for zero-downtime onboarding.
- ✅ Banish new `any` additions automatically in CI via ESLint.

---

## Page 41 — Error Codes Decoded

*Top 10 Cryptic TS Errors (TS2322 to TS18046) — Exact Meaning & Instant Fix*

> [!TIP]
> Read TS error codes like TS2322/TS2532/TS7053 calmly from the bottom line up — every single code tells you the exact rule TS wants satisfied!

### 1. Top 10 Most Common TypeScript Compiler Errors Decoded

| Code | Compiler Message Pattern | Real Meaning & Instant Fix |
|---|---|---|
| TS2322 | Type X is not assignable to type Y | Value shape mismatch (or missing `as const` widening 'GET' to `string`!) |
| TS2339 | Property 'foo' does not exist on type X | Typo, missing interface field, OR union needs `if ('foo' in x)` narrowing! |
| TS2345 | Argument of type X not assignable to param Y | Function argument mismatch (often passing `string \| undefined` to `string` param) |
| TS2532 | Object is possibly 'undefined' | Strict null safety catch! Add `?.`, `?? fallback`, or `if (!obj) return;` |
| TS2741 | Property 'id' is missing in type {...} | Constructed object forgot a required interface property |
| TS2769 | No overload matches this call | Calling an overloaded fn (`fetch`, Redux, `expect`) with wrong arg order/types |
| TS7006 | Parameter 'x' implicitly has an 'any' type | Add explicit `: Type` annotation to the function parameter |
| TS7053 | Element implicitly has 'any' (index string) | Indexing `obj[key]` without narrowing `key` via `keyof T` or `Map`! |
| TS2307 | Cannot find module './x' or types | Missing `@types/pkg`, wrong tsconfig `moduleResolution`, or missing `.d.ts` shim |
| TS18046 | 'err' is of type 'unknown' | Normal in strict `catch (err)`! Guard via `err instanceof Error` cleanly |

### 2. Quickly Fixing the Famous `TS7053` Error!

**Element Implicitly Has 'any' When Looking Up Object With String Key:**

```typescript
const prices = { apple: 2, pear: 3 } as const;
function getPrice(k: string): number {
  // return prices[k]; // TS7053 ERROR: `string` isn't `'apple' | 'pear'`!
  if (k in prices) return prices[k as keyof typeof prices];
  return 0;
}
```

### 3. Decode Generic VS Code Hints

- See `readonly string[]` vs `string[]`? Function expects mutable array while caller passed `as const` tuple!
- Add `readonly` to helper params!

### 4. Debugging 'Widened Literal' `TS2345`

**Object Prop Inferred Too Broadly:**

```typescript
const cfg = { method: 'GET' }; // string!
// Fix: `{ method: 'GET' } as const`
// OR `satisfies RequestInit`!
```

### 5. Don't Just Suppress — Fix the Contract!

- ✅ 95% of `TS2322` / `TS2532` errors expose real runtime null/edge bugs waiting to happen!

### 6. Handy VS Code Error Lens Extension

- Using **Pretty TypeScript Errors** VS Code extension formats cryptic multi-line unions into colorized nested cards automatically!

---

## Page 42 — Gotchas & TS 5.x Mastery

*Top 10 Classic TypeScript Traps + TS 5.0–5.8 Highlights & Final Checklist*

> [!TIP]
> Keep types close to runtime reality: minimal `any`/`as`/`!`, strict null checks, discriminated unions & Zod at every external API edge!

### 1. Top 10 TypeScript Traps & Exact Explanations

| Surprising TS Behavior | Why It Happens | Clean Production Solution |
|---|---|---|
| Object.keys(user) returns string[] | Structural typing allows hidden extra properties! | Narrow explicitly or iterate Map / Object.entries safely |
| const o = { a: 1, bad: 2 }; fn(o) passes! | Excess Property Check ONLY checks inline literals | Enable clean interfaces & pass inline literals directly |
| const arr = [1]; arr[99] is `number`! | Default TS assumes array access is always defined | Turn on `noUncheckedIndexedAccess: true` in tsconfig! |
| JSON.parse(s) returns `any` silently | Legacy JS standard library definition | Assign `: unknown` immediately & validate via Zod! |
| () => void accepts () => number! | Allows `arr.forEach(x => out.push(x))` cleanly | Never rely on `void` to enforce ignoring caller return value |
| catch (e) throws on `e.message` | In strict mode, `catch` variable is `unknown` | Narrow cleanly: `e instanceof Error ? e.message : ...` |
| const x: { a?: number } allows `undefined` | Optional `?` includes `\| undefined` implicitly | Use `exactOptionalPropertyTypes` if strict key omission needed |
| Numeric enum `enum E { A }` accepts 999 | Bitwise enum backward compat in 2012 TS | Replace `enum` with String Unions or `as const` objects! |
| `readonly User[]` fails `MutableFn(users)` | `readonly` array can't pass where mutation allowed | Accept `readonly T[]` on non-mutating utility params! |
| Types don't protect fetch / form inputs | All TS vanishes completely when compiled to JS! | Validate ALL network/JSON/env boundaries with Zod/Valibot! |

### 2. Modern TypeScript 5.0–5.8 Feature Highlights

- **TS 4.9 / 5.0:** satisfies + `<const T>`
- **TS 5.2 using:** Auto Resource Cleanup
- **TS 5.4 NoInfer`<T>`:** + Closure Narrowing
- **TS 5.5 Inferred Pred.:** filter(x => x != null)
- **TS 5.6/5.7 Checks:** Nullish Truthy Bugs
- **TS 5.8 Native Strip:** erasableSyntaxOnly

### 3. Modern Tooling Stack

- ✅ `tsc --noEmit` + Vite / Node 24.
- ✅ `typescript-eslint` strict rules.
- ✅ **Zod** boundaries + Vitest `expectTypeOf`.

### 4. Core Types Mastery

- ✅ `strict` + `noUncheckedIndexedAccess` active.
- ✅ Zero raw `any` — `unknown` + narrowing everywhere.
- ✅ Model flows cleanly via Discriminated Unions.

### 5. Advanced Generics Mastery

- ✅ Master `keyof`, `T[K]`, `satisfies`, `Pick`/`Omit`/`Awaited`.
- ✅ Use Mapped/Template types for DRY shared contracts.
- ✅ Brand IDs (`UserId`) to prevent arg mix-ups cleanly.

### 6. Final TypeScript Mindset

> [!NOTE]
> **Let inference work for you:** Annotate boundaries, validate untrusted JSON with Zod, derive variants from one source of truth, and let `tsc` eliminate whole classes of bugs!

---
