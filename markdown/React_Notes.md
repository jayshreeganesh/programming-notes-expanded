# React Notes - Expanded Edition

> **Modern React 19 (Hooks, Fiber, Concurrent UI, RSC, Query, Security & Testing)**  
> Source PDF: [`React_Notes_Expanded.pdf`](../React_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** React, React 19, Hooks, JSX, Fiber, TanStack Query, Zustand, RSC, Testing

## Table of Contents

- [Page 1 — React Introduction & Philosophy](#page-1--react-introduction--philosophy)
- [Page 2 — Project Setup & Vite](#page-2--project-setup--vite)
- [Page 3 — JSX Syntax & Compilation](#page-3--jsx-syntax--compilation)
- [Page 4 — Components & Props Flow](#page-4--components--props-flow)
- [Page 5 — Conditionals & Keyed Lists](#page-5--conditionals--keyed-lists)
- [Page 6 — Events & Event Handlers](#page-6--events--event-handlers)
- [Page 7 — useState & Batching](#page-7--usestate--batching)
- [Page 8 — Immutable State Updates](#page-8--immutable-state-updates)
- [Page 9 — State Sharing & Key Reset](#page-9--state-sharing--key-reset)
- [Page 10 — useReducer Architecture](#page-10--usereducer-architecture)
- [Page 11 — useContext & Injection](#page-11--usecontext--injection)
- [Page 12 — useRef & DOM Access](#page-12--useref--dom-access)
- [Page 13 — useEffect & Cleanup](#page-13--useeffect--cleanup)
- [Page 14 — You Don't Need an Effect!](#page-14--you-dont-need-an-effect)
- [Page 15 — Rules of Hooks & Internals](#page-15--rules-of-hooks--internals)
- [Page 16 — Reusable Custom Hooks](#page-16--reusable-custom-hooks)
- [Page 17 — Fiber & Render Lifecycle](#page-17--fiber--render-lifecycle)
- [Page 18 — Performance & Memoization](#page-18--performance--memoization)
- [Page 19 — Concurrent Transitions](#page-19--concurrent-transitions)
- [Page 20 — lazy(), Suspense & Portals](#page-20--lazy-suspense--portals)
- [Page 21 — Error Boundaries](#page-21--error-boundaries)
- [Page 22 — 19 New Features](#page-22--19-new-features)
- [Page 23 — Forms, Actions & Zod](#page-23--forms-actions--zod)
- [Page 24 — Routing & Navigation](#page-24--routing--navigation)
- [Page 25 — TanStack Query (Data)](#page-25--tanstack-query-data)
- [Page 26 — Zustand & Global State](#page-26--zustand--global-state)
- [Page 27 — Styling & Design Systems](#page-27--styling--design-systems)
- [Page 28 — Server Components & SSR](#page-28--server-components--ssr)
- [Page 29 — Server Actions & Security](#page-29--server-actions--security)
- [Page 30 — Accessibility (a11y)](#page-30--accessibility-a11y)
- [Page 31 — Composition Patterns](#page-31--composition-patterns)
- [Page 32 — TypeScript with React](#page-32--typescript-with-react)
- [Page 33 — Animations & Transitions](#page-33--animations--transitions)
- [Page 34 — Testing (Vitest + RTL)](#page-34--testing-vitest--rtl)
- [Page 35 — External APIs & Layout Effect](#page-35--external-apis--layout-effect)
- [Page 36 — Debugging & DevTools](#page-36--debugging--devtools)
- [Page 37 — Web Vitals & Perf](#page-37--web-vitals--perf)
- [Page 38 — Auth, RBAC & Security](#page-38--auth-rbac--security)
- [Page 39 — Real-Time & Optimistic UI](#page-39--real-time--optimistic-ui)
- [Page 40 — i18n, RTL & Localization](#page-40--i18n-rtl--localization)
- [Page 41 — Scalable Folder Structure](#page-41--scalable-folder-structure)
- [Page 42 — Gotchas & Mastery](#page-42--gotchas--mastery)

---

## Page 1 — React Introduction & Philosophy

*Declarative UI = fn(state), Fiber Reconciliation & Modern React 19 Ecosystem*

### 1. What is React?

- The world's most popular **component library for building user interfaces** (Web, Native & Server).
- **Declarative Mental Model:** Describe WHAT UI should look like for a given `state` — React updates ONLY changed DOM nodes automatically!
- Reuses tiny **composable components** (`<Button>`, `<Card>`, `<Modal>`) across apps.

### 2. Declarative React vs Imperative DOM

| Aspect | Imperative JS DOM | Modern React 19 |
|---|---|---|
| UI Updates | Manual DOM mutations & classes | Automatic from State! |
| Component Reuse | Fragile template strings / listeners | Typed Props + Hooks |
| Rendering | Client-only script execution | SPA, SSR & Server Components |
| Ecosystem | Custom wiring per project | Vite, Next.js, TanStack, Expo |

### 3. How React Renders UI on State Changes

```mermaid
flowchart LR
    N0["User Event — onClick / Fetch"] --> N1["State Update — setCount(n)"]
    N1 --> N2["Render Phase — Diff Fiber Tree"]
    N2 --> N3["Commit Phase — Patch Real DOM"]
```

> [!NOTE]
> **UI = fn(state):** You NEVER mutate `<span id='qty'>` directly — update React state via `setState` and let React Fiber reconcile the DOM!

### 4. Where React Runs Today

- **Vite SPA:** Web Dashboards
- **Next.js:** Fullstack RSC/SSR
- **React Router v7:** Remix Loaders
- **React Native:** Expo iOS/Android
- **React 19 Compiler:** Auto-Memoization
- **Static Sites:** Docs & Blogs

### 5. Your First Modern React Component

**Stateful Interactive Counter:**

```tsx
import { useState } from 'react';

export function LikeButton() {
  const [likes, setLikes] = useState(0);
  return (
    <button onClick={() => setLikes(n => n + 1)}>
      Likes: {likes}
    </button>
  );
}
```

### 6. Core Architecture Pillars

- ✅ **One-Way Data Flow:** Parents pass `props` down; children notify parents via callbacks.
- ✅ **React Fiber:** Interruptible diffing engine supporting Transitions & Suspense.

### 7. Key Takeaways

- ✅ Think in **State -> Declarative JSX** instead of step-by-step DOM instructions.
- ✅ Modern React 19 favors **function components + hooks** everywhere.
- ✅ Install **React Developer Tools** browser extension immediately!

---

## Page 2 — Project Setup & Vite

*Vite Scaffolding, Fullstack Frameworks, StrictMode & Project Structure*

### 1. Fastest App Setup: Vite (SPAs) vs Frameworks

**Terminal — Create Modern React + TS App in 5 Seconds:**

```bash
$ npm create vite@latest my-app -- --template react-ts
$ cd my-app && npm install
$ npm run dev   # Instant Hot Module Replacement!
```

- Need SEO / SSR / DB queries? React team recommends fullstack **Next.js**, **React Router v7**, or **TanStack Start**!

### 2. Clean Root Entry & StrictMode (main.tsx)

**Mount Root With StrictMode Guard:**

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.tsx';

createRoot(document.getElementById('root')!).render(
  <StrictMode><App /></StrictMode>
);
```

### 3. What `<StrictMode>` Does in Development

- **Deliberately renders components TWICE** and re-runs `useEffect` setup/cleanup once in Dev!
- **Purpose:** Exposes impure renders, missing cleanup functions, and stale mutation bugs immediately before production (`0` overhead in prod!).

### 4. Essential Starter Folder Layout

| File / Folder | Responsibility |
|---|---|
| index.html | Shell hosting `<div id="root"></div>` |
| src/main.tsx | Mounts React root + global CSS |
| src/App.tsx | Top-level router & providers |
| src/features/ | Domain features (auth/, cart/, ui/) |
| vite.config.ts | Plugins, proxy & build aliases (@/) |

### 5. Vite vs Legacy Create React App (CRA)

- ❌ `create-react-app` is officially **deprecated & retired** (slow 30s+ Webpack builds!). Always choose **Vite**, **Next.js**, or **React Router**!

### 6. Key Takeaways

- ✅ Start client SPAs with **Vite** (`react-ts` template recommended).
- ✅ Never remove `<StrictMode>` just to hide double console logs — fix the impure bug!
- ✅ Use **React DevTools** extension to inspect props, hooks & re-renders live.

---

## Page 3 — JSX Syntax & Compilation

*JSX -> jsx() Calls, Fragments `<>`, Curly Brace Rules & Auto XSS Escaping*

### 1. JSX Is Syntactic Sugar for JS Function Calls!

```mermaid
flowchart LR
    N0["Write JSX — <Btn id='a'>Save</Btn>"] --> N1["Babel / SWC / ESBuild — Transforms at Build"]
    N1 --> N2["Pure JavaScript — jsx('button', {id:'a'})"]
    N2 --> N3["React Fiber Node — Virtual DOM Object"]
```

### 2. The 4 Mandatory Rules of JSX

1. **Single Root Element:** Wrap siblings in `<div>` or an empty Fragment **`<>...</>`** (adds zero extra DOM nodes!).
2. **Close Every Tag:** Self-close empty tags like `<img />`, `<input />`, `<br />` cleanly.
3. **camelCase Attributes:** `className` (not `class`), `htmlFor` (not `for`), `onClick`, `tabIndex`!
4. **Inline Styles Use Double Curlies:** `style={{ color: '#1D4ED8', marginTop: 8 }}` (object inside JSX!).

### 3. Curly Braces { } Accept Expressions ONLY

**Valid JS Expressions Inside JSX:**

```tsx
const name = 'Ada';
return (
  <>
    <h1>Hi, {name.toUpperCase()}</h1>
    <p>Total: {2 * 21}</p>
    {/* JSX Comment Syntax! */}
  </>
);
```

- ❌ Cannot put `if (...)` or `for (...)` statements directly inside `{ }` — compute before `return` or use ternary `? :`!

### 4. Built-In XSS String Protection!

- ✅ Rendering `{userComment}` escapes `<script>` automatically via `textContent` under the hood!
- ✅ Only `dangerouslySetInnerHTML` bypasses this shield (requires DOMPurify!).

### 5. Key Takeaways

- ✅ Wrap multiple JSX siblings cleanly in `<>...</>` Fragments.
- ✅ Remember `className`, `htmlFor`, and `{{ }}` camelCase style objects.
- ✅ Curly braces `{ }` hold JS values/expressions — NOT statements (`if`/`for`).

---

## Page 4 — Components & Props Flow

*PascalCase Naming, Destructuring Props, children Composition & Pure Renders*

### 1. Top-Down Unidirectional Data Flow

```mermaid
flowchart TD
    P["App (owns state)"] --> C0["Navbar (props)"]
    P --> C1["Dashboard (props)"]
    P --> C2["Button (onClick)"]
```

> [!NOTE]
> **Golden Rule:** Props are **READ-ONLY** snapshots flowing down (`Parent -> Child`). A component must NEVER mutate its own `props`!

### 2. Destructuring Props With Defaults

**Clean Modern Component Signature:**

```tsx
export function Avatar({ name, size = 40, online = false }) {
  return (
    <div className={online ? 'ring-green' : 'ring-gray'}>
      <img alt={name} width={size} height={size} />
    </div>
  );
}
```

- ❌ Never name a component `camelCase` (`function card()`) — React treats lowercase `<card />` as an unknown HTML tag!

### 3. The children Prop & Slot Composition

**Reusable Card Shell Wrapping Any JSX:**

```tsx
function Panel({ title, children }) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      {children}
    </section>
  );
}
// Usage:
<Panel title="Stats"><Chart /></Panel>
```

### 4. Spreading Extra Native Props Cleanly

**Forward ARIA / Class / Handlers Safely:**

```tsx
function IconBtn({ label, ...rest }) {
  return <button aria-label={label} {...rest} />;
}
```

### 5. Key Takeaways

- ✅ Component functions ALWAYS start with a **Capital Letter (`PascalCase`)**.
- ✅ Never define a nested `function Child()` INSIDE another component (recreates & loses state every render!).
- ✅ Pass JSX via `children` or named slots (`header={<Nav />}`) instead of bloated flag props.

---

## Page 5 — Conditionals & Keyed Lists

*Ternaries, Guard Clauses, The && '0' Bug, .map() Lists & Why key={id} Matters*

### 1. Early Return vs Ternary vs Logical &&

**Clean Branching Patterns:**

```tsx
if (isLoading) return <Spinner />;

return (
  <div>
    {isAdmin ? <AdminBar /> : <UserBar />}
    {hasAlerts && <AlertBanner />}
  </div>
);
```

### 2. THE #1 JSX Bug: {items.length && `<List />`}!

**Number 0 Renders Literally on Screen! Boolean Cast Prevents It:**

```tsx
// BUG: When items = [], prints literal '0' in UI!
{items.length && <ItemList items={items} />}

// FIXED: Explicitly compare > 0 or use Boolean():
{items.length > 0 && <ItemList items={items} />}
```

**Output:**

```text
Renders clean nothing (instead of '0')
```

> [!NOTE]
> JSX hides `true`, `false`, `null`, `undefined`, **NOT `0`**! Always cast left side of `&&` to strict boolean (`count > 0` or `!!str`)!

### 3. Rendering Lists With .map() & Stable Keys

**Unique Stable Database ID as Key:**

```tsx
<ul>
  {users.map(u => (
    <li key={u.id}>{u.name}</li>
  ))}
</ul>
// Fragment loop? Use <Fragment key={u.id}> (never <>)!
```

### 4. Why Array Index key={i} Breaks Interactive Lists!

| Action on [Ada, Bob] | key={i} (BUG!) | key={u.id} (Exact!) |
|---|---|---|
| Prepend Zoe at index 0 | Inputs & checks shift onto wrong person! | Keeps DOM state tied cleanly to Ada & Bob! |
| Filter/Sort items | React updates wrong rows | Reorders exact fiber nodes! |
| Re-key trick (random) | Never use Math.random()! | Unmounts & flickers DOM on every render! |

### 5. Component Keys Aren't Passed as props.key!

- React consumes `key` internally for Fiber diffing (`props.key` is `undefined` inside the child — pass `id={u.id}` too if needed!).

### 6. Key Takeaways

- ✅ Always guard `&&` conditions cleanly (`count > 0`, never bare `count && ...`).
- ✅ Use unique **stable IDs** (`item.id`) for `key`, NEVER `Math.random()` and avoid `index` on editable/sortable lists.
- ✅ Pass `id` as a separate prop if child needs the ID string.

---

## Page 6 — Events & Event Handlers

*Function Reference vs Call Bug, Arguments, SyntheticEvent & Forms*

### 1. Passing Handlers vs Invoking Immediately!

**Pass the Function — Don't Call It During Render:**

```tsx
// GOOD: Runs ONLY when user clicks!
<button onClick={handleSave}>Save</button>
<button onClick={() => removeItem(item.id)}>Delete</button>

// BUG: Executes IMMEDIATELY on every render!
// <button onClick={handleSave()}>Save</button>
```

### 2. Preventing Form Reload & Event Bubbling

**Common Event Control Methods:**

```tsx
function handleSubmit(e) {
  e.preventDefault();   // Stops full page reload!
}
function handleCardBtn(e) {
  e.stopPropagation(); // Stops outer <div onClick> firing!
}
```

### 3. SyntheticEvent Facts (React 17/18/19)

- React wraps native DOM events in cross-browser **`SyntheticEvent`** via root delegation (attaches ONE delegated listener per root!).
- **Modern Change:** Legacy *Event Pooling* (`e.persist()`) was **removed in React 17+** — reading `e.target.value` async works cleanly now!
- Still better: extract `const val = e.target.value;` BEFORE awaiting async calls because DOM elements can change!

### 4. Naming Convention: onEvent vs handleEvent

**Clean Standard Naming Pattern:**

```tsx
function Toolbar({ onUploadImg }) { // Prop starts with on*
  function handleClick() {           // Local fn handle*
    onUploadImg();
  }
  return <button onClick={handleClick}>Upload</button>;
}
```

### 5. Capture Phase & Common React Events

| Event Prop | Triggers When... |
|---|---|
| onChange / onInput | Every keystroke in React! (Note: differs from native HTML!) |
| onSubmit | Form submitted via button or Enter key |
| onKeyDown | Pressing Escape / Enter / Arrow keys |
| onClickCapture | Runs top-down BEFORE child handlers |

### 6. Key Takeaways

- ✅ Pass `onClick={fn}` or `onClick={() => fn(id)}` — NEVER `onClick={fn()}`!
- ✅ React `onChange` fires on every keystroke (live value via `e.target.value`).
- ✅ Name custom handler props **`onVerb`** (`onClose`) cleanly.

---

## Page 7 — useState & Batching

*State Snapshots, Automatic Batching, Updater Functions (c => c + 1) & Lazy Init*

> [!TIP]
> When new state depends on previous state, ALWAYS pass an updater function: setCount(c => c + 1) — never setCount(count + 1)!

### 1. Declaring & Updating Component State

**Local Component Memory That Survives Re-Renders:**

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  // Calling setCount(1) triggers a re-render with count === 1!
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

### 2. State Is a Render Snapshot!

- `console.log(count)` right AFTER `setCount(9)` still logs the **OLD value** because `count` is `const` for that render snapshot!

### 3. Updater Function Queue (c => c + 1)

**Calling Setter 3x Inside One Handler:**

```tsx
function addThree() {
  // BAD: uses stale count=0 -> schedules 0+1 three times -> result 1!
  // setCount(count + 1); setCount(count + 1); setCount(count + 1);

  // GOOD: chains latest pending state through updater queue -> result 3!
  setCount(c => c + 1);
  setCount(c => c + 1);
  setCount(c => c + 1);
}
```

**Output:**

```text
count becomes 3 in ONE single re-render!
```

### 4. Lazy Initializer (Performance!)

**Runs ONLY on Mount:**

```tsx
// PASS function ref, NOT call():
const [cfg, setCfg] = useState(
  () => JSON.parse(localStorage.cfg || '{}')
);
```

### 5. React 18/19 Automatic Batching

```mermaid
flowchart LR
    N0["setA(1) — Inside async / timeout"] --> N1["setB(2) — Same Tick"]
    N1 --> N2["React Batches — 1 Single Render!"]
```

- Multiple `setState` calls inside `fetch().then()`, `setTimeout`, OR native listeners all batch cleanly into **ONE render pass** automatically in React 18+!

### 6. React Bails Out on Same Value (Object.is)

- Calling `setState(sameVal)` where `Object.is(prev, next)` is `true` **skips re-rendering** automatically!

### 7. useState Replaces (Does NOT Merge!)

> [!NOTE]
> Unlike legacy class `this.setState`, calling `setUser({ name: 'Ada' })` wipes other keys unless you spread: `setUser(u => ({ ...u, name: 'Ada' }))`!

### 8. Common useState Mistakes

- ❌ Calling `useState(heavyParse())` WITH parens (re-parses `localStorage` on EVERY render instead of lazy `useState(() => ...)`!).
- ❌ Calling `setCount(count + 1)` multiple times in one handler expecting cumulative updates.

### 9. Key Points

- ✅ Think of state variables as **read-only constants** for that render.
- ✅ Always use updater callback `setX(prev => ...)` when deriving from prior state.
- ✅ Pass a function `useState(() => compute())` for expensive initializers.
- ✅ Multiple state calls in one async callback auto-batch cleanly in React 18/19.

---

## Page 8 — Immutable State Updates

*Why Mutations Fail Object.is, Nested Object Spreads, ES2023 Arrays & Immer*

> [!TIP]
> NEVER call items.push(), items.sort(), or user.age = 30 on React state — always pass a brand new copy so React detects the change!

### 1. Updating Objects Cleanly With Spread

**Shallow Copy + Updated Key:**

```tsx
const [user, setUser] = useState({
  name: 'Ada',
  prefs: { theme: 'dark', lang: 'en' },
});
// Nested update copies parent & child level:
setUser(u => ({
  ...u,
  prefs: { ...u.prefs, theme: 'light' },
}));
```

### 2. Immutable Array Operations Cheat Sheet

| Operation | Mutates (FORBIDDEN!) | Immutable React Way (CLEAN!) |
|---|---|---|
| Add item | arr.push(x) / unshift(x) | setArr(a => [...a, x]) |
| Remove item | arr.splice(i, 1) | setArr(a => a.filter(item => item.id !== id)) |
| Update 1 item | arr[i].done = true | setArr(a => a.map(x => x.id === id ? { ...x, done: true } : x)) |
| Replace at index | arr[i] = val | setArr(a => a.with(i, val))  // ES2023! |
| Sort / Reverse | arr.sort() / arr.reverse() | setArr(a => a.toSorted(cmp)) // ES2023! |

### 3. Clean Deep Updates With Immer (use-immer)

**Write Draft 'Mutations' That Compile to Pure Immutable Copies:**

```tsx
import { useImmer } from 'use-immer';
const [user, updateUser] = useImmer(initialUser);

function changeTheme(t) {
  updateUser(draft => {
    draft.prefs.theme = t; // Looks mutable, produces structural copy cleanly!
  });
}
```

### 4. Why React Needs New References

- React compares `Object.is(prevArr, nextArr)` in **O(1)** instead of deep-comparing 10,000 nested properties!
- `arr.push()` keeps the exact same array reference -> React assumes ZERO change!

### 5. Dynamic Form Field Updater Trick

**One Handler for 10 Inputs ([e.target.name]):**

```tsx
function onField(e) {
  const { name, value } = e.target;
  setForm(f => ({ ...f, [name]: value }));
}
```

### 6. Insert Item at Specific Index

**ES2023 toSpliced or Slice Spread:**

```tsx
setArr(a => a.toSpliced(2, 0, newItem));
// Or [...a.slice(0, 2), newItem, ...a.slice(2)]
```

### 7. Flatten Deep State Shapes!

> [!NOTE]
> Normalize nested objects cleanly by ID (`itemsById`) + separate smaller states so you rarely need 4-level `{ ...a, b: { ...a.b } }` spreads!

### 8. Why StrictMode Flags Mutations

- Because `<StrictMode>` calls components & updater functions twice in dev, mutating objects inside them breaks visibly immediately!

### 9. Common Immutability Mistakes

- ❌ Sorting directly on state (`items.sort(...)`) right before `.map()` during render (mutates `items` in place!). Always `[...items].sort()` or `items.toSorted()`!
- ❌ Forgetting outer spread when changing nested key (`user.prefs.theme = 'light'` mutates!).

### 10. Key Points

- ✅ Treat every React state object/array as strictly **read-only**.
- ✅ Add `[...a, item]`; Remove `filter`; Replace `map`; Sort `toSorted`.
- ✅ Reach for **`useImmer`** whenever deep multi-nested editing gets verbose.
- ✅ Keep state flat (`byId` maps or normalized fields) wherever practical.

---

## Page 9 — State Sharing & Key Reset

*Single Source of Truth, Derived Values During Render, Lifting Up & key={id} Reset*

> [!TIP]
> If you can compute a value from existing props/state (like fullName or filteredItems), DO NOT put it in useState — compute it during render!

### 1. Lifting Shared State to Nearest Common Parent

```mermaid
flowchart TD
    P["Parent (owns activeTab + setActiveTab)"] --> C0["TabButtons (calls onSelect)"]
    P --> C1["TabPanel (reads activeTab)"]
```

**Controlled Child Receives Value + Callback Prop:**

```tsx
function Accordion() {
  const [openIdx, setOpenIdx] = useState(0);
  return items.map((x, i) => (
    <Panel key={x.id} open={openIdx === i} onShow={() => setOpenIdx(i)} />
  ));
}
```

### 2. Single Source of Truth Rule

- ✅ Each piece of mutable UI truth lives in **ONE owner** component.
- ✅ Children shouldn't mirror props into their own `useState(prop)`!

### 3. Compute Derived State Directly During Render!

**Zero Sync Bugs, Zero Extra Effects or Renders:**

```tsx
function Cart({ items }) {
  const [query, setQuery] = useState('');
  // GOOD: Computed directly on every render — ALWAYS 100% in sync!
  const visible = items.filter(x => x.name.includes(query));
  const total = visible.reduce((sum, x) => sum + x.price, 0);
  // BAD: Storing filteredItems/total in extra useState + useEffect!
}
```

### 4. Store Selection ID (Not Object Copy!)

**Avoid Stale Copy Bugs:**

```tsx
const [selId, setSelId] = useState(null);
const selected = items.find(
  x => x.id === selId
); // Always fresh after item edits!
```

### 5. Pro Trick: Reset All Child State With key={id}!

**Switching Users? Change key to Wipe Draft Inputs Cleanly:**

```tsx
// Without key: switching Ada -> Bob keeps Ada's unsaved text draft in CommentBox!
<ProfileEditor userId={selectedId} />

// WITH key: React unmounts Ada's instance & creates fresh CommentBox for Bob!
<ProfileEditor key={selectedId} userId={selectedId} />
```

### 6. Controlled vs Uncontrolled Inputs

| Pattern | Driver |
|---|---|
| Controlled | `value={val}` + `onChange` |
| Uncontrolled | DOM owns value (`defaultValue` / `FormData`) |

### 7. Avoid Redundant/Contradictory States

- Replace booleans like `isLoading` + `isSuccess` + `isError` (can conflict!) with ONE state machine enum: `status = 'idle' | 'loading' | 'success' | 'error'`!

### 8. Common State Design Mistakes

- ❌ Copying a prop into state (`const [x, setX] = useState(props.initial)`) expecting it to auto-update when `props.initial` changes (`useState` ignores future prop updates unless `key` changes!).
- ❌ Storing duplicated computed totals in extra state.

### 9. Key Points

- ✅ **Derive** everything possible (`count`, `filtered`, `total`) directly during render.
- ✅ Store selected **IDs**, never duplicated selected objects.
- ✅ Lift shared state up ONLY to the nearest common parent (not always global!).
- ✅ Use **`key={id}`** cleanly to reset component state when switching records.

---

## Page 10 — useReducer Architecture

*Pure Reducer Functions, Action Payloads, Discriminated Unions & State Machines*

> [!TIP]
> Switch from multiple useState calls to useReducer whenever one user action updates 3+ related fields at once!

### 1. useReducer Event Flow

```mermaid
flowchart LR
    N0["UI Event — dispatch(action)"] --> N1["Pure Reducer — (state, action) => next"]
    N1 --> N2["New State — Re-Renders Component"]
```

### 2. useState vs useReducer

| Pick | Best When... |
|---|---|
| useState | 1–2 independent primitives/flags |
| useReducer | Co-dependent transitions, clear event log |

### 3. Pure Reducer Function Pattern

**Declarative Event-Driven State Updates Outside Component:**

```tsx
function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD':
      return { ...state, items: [...state.items, action.item] };
    case 'APPLY_COUPON':
      return { ...state, discount: action.pct, coupon: action.code };
    case 'CLEAR':
      return { items: [], discount: 0, coupon: null };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}
```

### 4. Wiring useReducer in Component

**Stable dispatch Reference:**

```tsx
const [cart, dispatch] =
  useReducer(cartReducer, {
    items: [], discount: 0, coupon: null
  });
// Fire declarative intent:
dispatch({ type: 'CLEAR' });
```

- ✅ `dispatch` identity NEVER changes across renders (great for passing down or Context!).

### 5. Typed Discriminated Action Unions (TS!)

**100% Autocomplete & Compile-Time Exhaustiveness:**

```tsx
type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_OK'; data: User[] }
  | { type: 'FETCH_ERR'; message: string };
```

### 6. Testing Reducers in 1ms (Pure JS!)

- Reducers have **ZERO React UI dependency** — unit-test complex multi-step cart/wizard transitions directly with plain `expect(reducer(s, act)).toEqual(...)`!

### 7. Reducers MUST Be Strictly Pure

- ❌ NEVER call `fetch()`, `localStorage`, `Date.now()`, or mutate `state` directly inside a reducer (`StrictMode` runs reducers twice in dev to catch this!).

### 8. Common Reducer Mistakes

- ❌ Forgetting `...state` before overwriting one key inside `switch` (drops sibling fields!).
- ❌ Returning nothing (`undefined`) or breaking out of `case` instead of `return`.

### 9. Key Points

- ✅ Name actions by **WHAT happened** (`'submit_clicked'`), not setter jargon (`'set_flag'`).
- ✅ Keep reducers pure functions returning new state objects.
- ✅ Combine cleanly with **`useImmerReducer`** for nested state edits.
- ✅ Pair `dispatch` with Context for scalable prop-drill-free state.

---

## Page 11 — useContext & Injection

*Eliminating Prop Drilling, React 19 `<Context value>`, Splitting Context & Safe Hooks*

> [!TIP]
> Before reaching for Context to skip prop drilling, ask if simply passing children JSX already solves it cleanly!

### 1. Skipping Intermediate Prop Drilling

```mermaid
flowchart TD
    P["ThemeContext (value='dark')"] --> C0["Header"]
    P --> C1["Sidebar"]
    P --> C2["Button (reads!)"]
```

### 2. 3-Step Context + Custom Guard Hook Pattern

**React 19 Renders `<ThemeCtx value={...}>` Directly (Provider Optional!):**

```tsx
import { createContext, useContext, useState } from 'react';
const ThemeCtx = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  return <ThemeCtx value={{ theme, setTheme }}>{children}</ThemeCtx>;
}
export function useTheme() {
  const ctx = useContext(ThemeCtx);
  if (!ctx) throw new Error('useTheme needs <ThemeProvider>');
  return ctx;
}
```

### 3. CRITICAL Perf Trap: Value Object Recreation!

**Memoize Provider Value & Split Static Dispatch From Changing Data:**

```tsx
// BEST: Split state vs dispatch so buttons dispatching actions don't re-render!
const StateCtx = createContext(null);
const DispatchCtx = createContext(null);

// Or memoize combined value when needed:
const value = useMemo(() => ({ user, login }), [user]);
return <AuthCtx value={value}>{children}</AuthCtx>;
```

### 4. Why Context Re-Renders Consumers

- Passing inline `value={{ user, login }}` creates a **new object reference** on every parent render -> forces ALL `useTheme()` consumers down the tree to re-render!

### 5. Top Best Use Cases for Context

- ✅ Current logged-in User / Auth session.
- ✅ UI Theme (Light/Dark), Locale / Translations.
- ✅ Current Route & Toast notification queue.

### 6. React 19 New Hook: use(ThemeCtx)!

**Can Be Called Conditionally After Early Return:**

```tsx
function Panel({ show }) {
  if (!show) return null;
  const theme = use(ThemeCtx); // Allowed in React 19!
  return <div className={theme} />;
}
```

### 7. Context vs Zustand / Redux

> [!NOTE]
> Context is **Dependency Injection**, NOT a high-frequency store! For values changing 60x/sec (mouse/live streams) or selector slices, use **Zustand** or **TanStack Query**.

### 8. Try Children Composition First!

- `<Layout sidebar={<UserBadge user={u} />} />` skips drilling cleanly across `<Layout>` without creating any Context!

### 9. Common Context Mistakes

- ❌ Dumping ALL app state into one giant `AppContext` -> every keystroke re-renders the entire application!
- ❌ Forgetting memoization on inline object `value={{ a, b }}` inside top App providers.

### 10. Key Points

- ✅ Wrap every Context cleanly with a custom `useX()` error-guard hook.
- ✅ In React 19, render `<MyCtx value={...}>` directly and read via `use(MyCtx)`.
- ✅ Memoize provider `value` (or split `StateCtx` vs `DispatchCtx`).
- ✅ Use Context for low-frequency globals (Auth/Theme/Router), NOT high-rate stores.

---

## Page 12 — useRef & DOM Access

*useRef vs useState, Focusing DOM Nodes, Timer IDs, Ref Callbacks & React 19 Ref Prop*

> [!TIP]
> Mutating ref.current is synchronous and NEVER triggers a component re-render — do NOT read or write ref.current during render JSX!

### 1. useState vs useRef Comparison

| Aspect | useState | useRef |
|---|---|---|
| Persists across renders? | Yes | Yes (Same { current } box!) |
| Triggers UI re-render? | YES (Queues new render) | NO! (Silent update!) |
| Mutate directly? | NEVER! Always use setter | YES (ref.current = val) |
| Use for... | UI display values & inputs | DOM elements, setInterval IDs, AbortControllers |

### 2. Focusing Input DOM Cleanly

**Imperative Escape Hatch:**

```tsx
const inputRef = useRef(null);
// After mount:
inputRef.current?.focus();
return <input ref={inputRef} />;
```

### 3. React 19 Game-Changer: ref as a Regular Prop!

**NO MORE forwardRef() Boilerplate in React 19!:**

```tsx
// React 19: accept `ref` directly like any prop!
function CustomInput({ label, ref, ...props }) {
  return (
    <label>
      {label} <input ref={ref} {...props} />
    </label>
  );
}
```

### 4. Storing Non-UI Timer IDs

**Start & Clear Cleanly:**

```tsx
const timerRef = useRef(null);
function start() {
  timerRef.current = setInterval(tick, 1000);
}
function stop() {
  clearInterval(timerRef.current);
}
```

### 5. Callback Refs + React 19 Cleanup Functions!

**Dynamic List Refs or Setup/Cleanup Without Extra useEffect:**

```tsx
<div ref={node => {
  const obs = new ResizeObserver(() => measure(node));
  obs.observe(node);
  return () => obs.disconnect(); // React 19 auto-runs cleanup on unmount!
}} />
```

### 6. Limiting Child Expose (useImperativeHandle)

- Exposes ONLY `{ focus(), clear() }` on a ref instead of leaking the raw `<input>` DOM node!

### 7. Don't Read/Write refs During Render!

> [!NOTE]
> Never render `{myRef.current}` inside JSX! Since changing `.current` won't re-render React, UI goes stale immediately.

### 8. Common Ref Mistakes

- ❌ Expecting `inputRef.current` to exist BEFORE the component commits (on initial render body it is still `null`!).
- ❌ Trying to attach `ref` to a plain React 18 component without `forwardRef` (fixed natively in React 19!).

### 9. Key Points

- ✅ Use `useRef` for values that **do not affect JSX output** (timers, sockets, DOM nodes).
- ✅ Access DOM `ref.current` inside **event handlers** or **`useEffect`**.
- ✅ In React 19, pass `ref` directly as a prop — skip `forwardRef`!
- ✅ React 19 ref callbacks support returning a cleanup function directly.

---

## Page 13 — useEffect & Cleanup

*Synchronizing External Systems, Dependency Array Rules & Mandatory Cleanups*

> [!TIP]
> useEffect is NOT for reacting to clicks or computing derived state — it is strictly for synchronizing React with EXTERNAL systems (timers, sockets, DOM, network)!

### 1. How useEffect Runs & Cleans Up Across Renders

```mermaid
flowchart LR
    N0["1. Commit DOM — Screen Painted"] --> N1["2. Run Effect — Connect / Subscribe"]
    N1 --> N2["3. Deps Change — Run OLD Cleanup First!"]
    N2 --> N3["4. Unmount — Final Cleanup Runs"]
```

### 2. Complete Effect Pattern With Cleanup

**Every Subscription / Timer Must Undo Itself on Cleanup:**

```tsx
useEffect(() => {
  const conn = createChatSocket(roomId);
  conn.connect();

  return () => {
    conn.disconnect(); // Runs BEFORE next roomId runs & on unmount!
  };
}, [roomId]); // Re-synchronizes cleanly whenever roomId changes!
```

### 3. The 3 Dependency Array Modes

| Array | When Effect Runs |
|---|---|
| [a, b] | On mount + whenever a or b changes |
| [] | On mount ONLY (+ unmount cleanup) |
| (omitted) | After EVERY single render (rare!) |

### 4. Why StrictMode Runs Effects Twice in Dev

- ✅ Dev checks: `Mount -> Cleanup -> Remount`. If your socket opens 2 permanent connections or timer runs 2x fast, your Effect is **missing cleanup**!

### 5. Rule: Never Lie to Dependency Array!

- If ESLint flags missing deps, fix why it changes (`useState` updater `c => c + 1` or move fn inside Effect) — NEVER silence `react-hooks/exhaustive-deps`!

### 6. Drop Setters From Deps Cleanly

**No Need for [count] When Using Updater:**

```tsx
useEffect(() => {
  const id = setInterval(() => setSec(s => s + 1), 1000);
  return () => clearInterval(id);
}, []); // Safe & timer never restarts!
```

### 7. Common Effect Mistakes

- ❌ Passing an `async` callback directly: `useEffect(async () => ...)` returns a Promise instead of a cleanup function (Syntax/React error!). Wrap an inner `async function run()` inside instead.
- ❌ Putting inline `{}` / `[]` / fn created during render inside `[deps]` -> infinite loop!

### 8. Key Points

- ✅ Always return a cleanup function for timers, listeners, sockets, and `AbortController`.
- ✅ Include EVERY reactive value read inside the Effect in `[deps]`.
- ✅ Use `setCount(c => c + 1)` to avoid depending on stale `count` inside timers.
- ✅ Check Page 14 next to make sure you actually NEED an Effect at all!

---

## Page 14 — You Don't Need an Effect!

*Eliminating Unnecessary Effects, Derived Values, Event Logic & Race-Free Fetch*

> [!TIP]
> Deleting unnecessary useEffects makes your app faster, cuts half your renders, and eliminates stale-state bugs completely!

### 1. Official React Anti-Patterns -> Clean Replacements!

| Anti-Pattern Using useEffect | Why It Hurts | Clean React Solution (NO Effect!) |
|---|---|---|
| Derived state: useEffect(() => setFull(a + b), [a, b]) | Causes extra wasted render + brief stale UI flicker! | Compute directly: const full = `${a} ${b}`; |
| Expensive filter inside Effect + extra state | Extra state churn + duplicated source of truth | const filtered = useMemo(() => filter(items), [items]); |
| Resetting form state when userId changes | Renders old user's inputs first, THEN flashes clean! | `<EditForm key={userId} userId={userId} />`! |
| Triggering toast/checkout inside Effect on state flag | Fires accidentally on back/forward cache or StrictMode! | Run submit/analytics directly inside handleBuyClick! |
| Notifying parent inside Effect: onChange(val) | Parent and child render in clumsy double cascade | Call onChange(nextVal) inside the same click handler! |

### 2. If You MUST Fetch in useEffect: Stop Race Conditions!

**Fast Typing 'a' -> 'ab' Can Resolve Out of Order! Always Ignore/Abort:**

```tsx
useEffect(() => {
  const ctrl = new AbortController();
  fetch(`/api/search?q=${q}`, { signal: ctrl.signal })
    .then(r => r.json())
    .then(data => setResults(data))
    .catch(e => { if (e.name !== 'AbortError') setErr(e); });
  return () => ctrl.abort(); // Cancels stale 'a' request when 'ab' starts!
}, [q]);
```

### 3. Better Yet: Data Libraries!

- ✅ In production SPAs, replace manual `useEffect` fetching with **TanStack Query**, **SWR**, or **Framework Loaders** — caching, deduping & race-safety built in!

### 4. Event Handler vs Effect Decision Test

- **Ask WHY this code runs:**
- User clicked Buy -> **Event Handler!**
- Screen is visible (chat room / map / chart widget) -> **Effect!**

### 5. Common Effect Overuse Bugs

- ❌ Infinite ping-pong loop: `Effect A` updates `x` -> renders -> `Effect B` updates `y` -> triggers `Effect A`!
- ❌ App-wide one-time init inside component `useEffect(..., [])` (runs twice in StrictMode dev -> run module init check or server!).

### 6. Key Points

- ✅ **Derive** values during render (`const total = ...`).
- ✅ **Act** directly inside Event Handlers (`handleSubmit`).
- ✅ **Reset** component subtrees cleanly via **`key={id}`**.
- ✅ Always include `AbortController` / `ignore` flag when fetching inside Effects.

---

## Page 15 — Rules of Hooks & Internals

*Top-Level Call Rule, Why Conditionals Crash Fiber Linked Lists & ESLint Guard*

> [!TIP]
> React identifies Hooks by the EXACT CALL ORDER across renders — NEVER put useState or useEffect inside if, for, or after an early return!

### 1. How React Fiber Stores Hooks Under the Hood

```mermaid
flowchart LR
    N0["Hook #1 — useState('Ada')"] --> N1["Hook #2 — useState(42)"]
    N1 --> N2["Hook #3 — useEffect(fn)"]
```

- Hooks are stored as a **numbered Linked List** per component Fiber — React expects `[1: state, 2: state, 3: effect]` in identical order EVERY render!

### 2. What Happens if You Break Order

- ❌ Skipping Hook #2 inside `if (loggedIn)` shifts Hook #3 into Slot #2 -> **Rendered fewer hooks than expected!** crash!

### 3. The 2 Strict Rules of Hooks

**Rule 1: Top-Level ONLY | Rule 2: Only Inside React Functions / Custom Hooks:**

```tsx
function Profile({ userId }) {
  // GOOD: Every Hook declared at top BEFORE any early return!
  const [data, setData] = useState(null);
  useEffect(() => { /* if (userId) ... goes INSIDE hook! */ }, [userId]);

  if (!userId) return <p>Select a user</p>; // Early return AFTER hooks!
  return <div>{data?.name}</div>;
}
```

### 4. Calling Conditionals Properly

- ✅ Put `if (enabled)` **INSIDE** `useEffect` rather than wrapping `useEffect` in `if`!
- ✅ **React 19 Exception:** The new `use(ctxOrPromise)` API CAN be called inside `if` / loops!

### 5. Mandatory ESLint Plugin

**Catches 100% of Broken Hooks Live:**

```json
{
  "plugins": ["react-hooks"],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

### 6. use* Naming Requirement

- Any helper calling React hooks MUST start with **`use`** (`useAuth`, `useCart`) so React's linter verifies hook rules inside it automatically!

### 7. Hook Count Match Checklist

- ✅ Never call hooks inside `addEventListener`, `setTimeout`, loops, or class components.

### 8. Where Plain Helpers Belong

- If a function calls ZERO hooks (`formatCurrency(n)`), DON'T prefix it with `use` — keep it a regular utility function!

### 9. Common Hook Rule Mistakes

- ❌ Writing `if (!ready) return <Spinner />; const [x] = useState(0);` (Hooks AFTER early return!).
- ❌ Calling a custom hook conditionally: `loggedIn && useAuth()`.

### 10. Key Points

- ✅ Declare ALL Hooks unconditionally at the **very top** of components.
- ✅ Put conditional logic *inside* Effects instead of around them.
- ✅ Keep `eslint-plugin-react-hooks` active (Vite includes it cleanly!).
- ✅ Note: React 19 `use()` is the sole exception usable after `if` returns.

---

## Page 16 — Reusable Custom Hooks

*Extracting Stateful Logic (NOT Shared State!), useDebounce, useLocalStorage & useFetch*

> [!TIP]
> Custom Hooks share stateful LOGIC, NOT the state itself — two components calling useToggle() each get their own completely independent boolean!

### 1. Anatomy of a Clean Custom Hook: useDebounce

**Reusable Search Delay Hook Across Entire App:**

```tsx
export function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}
```

### 2. Using Custom Hooks Cleanly

**Declarative Call Site:**

```tsx
function SearchBox() {
  const [q, setQ] = useState('');
  const debouncedQ = useDebounce(q, 250);
  // Filter/fetch cleanly on debouncedQ!
}
```

### 3. Practical Pattern: useLocalStorage

**Sync State Cleanly With Browser Storage:**

```tsx
export function useLocalStorage(key, init) {
  const [val, setVal] = useState(() => {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) : init;
  });
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(val));
  }, [key, val]);
  return [val, setVal];
}
```

### 4. Practical Pattern: useMediaQuery (Breakpoints)

**Responsive JS MatchMedia With Proper Cleanup:**

```tsx
export function useMediaQuery(query) {
  const [matches, setMatches] = useState(() => window.matchMedia(query).matches);
  useEffect(() => {
    const mq = window.matchMedia(query);
    const onChange = e => setMatches(e.matches);
    mq.addEventListener('change', onChange);
    return () => mq.removeEventListener('change', onChange);
  }, [query]);
  return matches;
}
```

### 5. Tuple [val, set] vs Object { data, error }

| Return Shape | Best For... |
|---|---|
| [val, toggle] | 2–3 values caller renames easily |
| { data, loading, error } | 4+ properties / selective pick! |

### 6. Keep Effects Focused Inside Custom Hooks

- ✅ Good: `useOnlineStatus()`, `useKeyPress('Escape', fn)`.
- ✅ Bad: Over-generic `useMount(fn)` hiding dependency arrays!

### 7. React 19 Effect Event Helper

- Avoid passing un-memoized callbacks (`onSuccess`) as deps that needlessly tear down/restart sockets inside custom hooks!

### 8. Dont Over-Abstract Single-Use Hooks!

> [!NOTE]
> Wait until stateful logic is genuinely reused by **2+ components** (or too huge inside one component) before extracting a custom hook cleanly.

### 9. Common Custom Hook Mistakes

- ❌ Assuming calling `useCart()` inside Navbar & Checkout shares cart items (each call is isolated! Wrap in **Context** or **Zustand** to share!).
- ❌ Returning un-memoized helper functions that trigger child Effect loops.

### 10. Key Points

- ✅ Prefix every custom hook with **`use`** cleanly.
- ✅ Encapsulate DOM subscriptions, timers & cleanups neatly behind declarative hooks.
- ✅ Use Tuple `[val, fn]` for small 2-item APIs, Objects `{ ... }` for rich ones.
- ✅ Remember: Custom Hooks isolate **behavior**, Context/Stores share **data**!

---

## Page 17 — Fiber & Render Lifecycle

*Trigger -> Render -> Commit Phases, Reconciliation Diffing & Priority Lanes*

> [!TIP]
> Re-rendering in React ONLY means calling your JS component function to calculate next JSX — it does NOT rebuild unchanged real DOM nodes!

### 1. The 3-Stage UI Update Pipeline (React Fiber)

```mermaid
flowchart LR
    N0["1. Trigger — Mount or setState"] --> N1["2. Render Phase — Call fn(), Diff Fiber"]
    N1 --> N2["3. Browser DOM — Commit Minimal Diff"]
    N2 --> N3["4. Browser Paint — + Run useEffect()"]
```

### 2. Render Phase vs Commit Phase

| Phase | Interruptible? | What Happens Inside? |
|---|---|---|
| Render Phase | Yes! (Concurrent Fiber) | Calls component functions, diffs new React elements vs previous Fiber tree cleanly. Zero DOM touches! |
| Commit Phase | NO (Atomic & Sync) | Applies minimal DOM inserts/updates/deletes, updates refs, runs useLayoutEffect synchronously before paint. |
| Passive Effects | Scheduled async | Browser paints pixels cleanly, THEN React runs useEffect setups & cleanups! |

### 3. Re-Render != Real DOM Wipe!

- ✅ Changing a badge number updates ONLY that **single text node** in Chrome DOM even if the whole `<Card>` function ran!

### 4. Reconciliation Diffing Rules (Keep State vs Destroy!)

| Tree Diff Case | React Action | Input Focus & Local State |
|---|---|---|
| Same Component Type & Position (`<Card active={true}/>` -> false) | Updates changed props ONLY | PRESERVED! Zero unmount |
| Different Element Type (`<div>` -> `<section>` or `<A>` -> `<B>`) | Tears down ENTIRE old subtree! | WIPED! Unmounts & remounts children |
| Same Type, Different key (`<Form key={1}/>` -> key={2}/>) | Destroys key=1, builds fresh key=2 | Intentionally reset! |

### 5. Why Defining Components Inside Components Destroys State!

**NEVER Nest Component Functions:**

```tsx
function Parent() {
  // New fn identity EVERY render -> wipes Child state!
  function Child() { return <input />; }
  return <Child />;
}
```

### 6. Keep Component Functions 100% Pure

- Because Fiber can pause/restart or double-run renders in Concurrent mode, renders MUST stay deterministic and side-effect free!

### 7. Common Lifecycle Myths

- ❌ Assuming parent re-rendering ONLY happens if a child's props changed (in React, when Parent renders, ALL children render too unless memoized or passed via `children`!).
- ❌ Putting `<span style>` wrappers conditionally around inputs without stable tree positions.

### 8. Key Points

- ✅ **Render = calculate JSX**; **Commit = touch real DOM**.
- ✅ Same element type at same tree position preserves state; new type destroys it.
- ✅ Always declare child components at **module top-level**, never nested!
- ✅ `children` JSX passed from a grandparent won't re-render when wrapper state updates!

---

## Page 18 — Performance & Memoization

*Profile First!, React.memo, useMemo, useCallback, React Compiler & List Virtualization*

> [!TIP]
> Don't wrap every component in memo/useMemo blindly — measure with React Profiler FIRST, and target React 19 Compiler for automatic memoization!

### 1. Golden Optimization Order (Cheapest & Cleanest First!)

1. **Push State Down:** Isolate fast-changing state (`Clock`, `SearchInput`) into a small leaf component instead of `App`!
2. **Lift Content Up (`children`):** Pass expensive `<HeavyChart />` as `{children}` to stateful wrappers — skipped automatically!
3. **Profile With DevTools:** Record slow click BEFORE adding `memo`/`useMemo`.
4. **Enable React Compiler (19+):** Auto-memoizes components & values cleanly at build time!

### 2. How React.memo Works

**Skips Re-Render if Props Unchanged:**

```tsx
const HeavyRow = memo(function Row({ item, onPick }) {
  return <div onClick={() => onPick(item.id)}>{item.name}</div>;
});
```

### 3. useMemo vs useCallback (They Go Together With memo!)

**Stabilize Objects & Callback References Passed to memo Children:**

```tsx
function Board({ items }) {
  // 1. Cache expensive derived computation across unrelated renders:
  const sorted = useMemo(() => expensiveSort(items), [items]);

  // 2. Keep exact same function identity so memo(<HeavyRow onPick={...}/>) stays cached!
  const handlePick = useCallback(id => setSelected(id), []);
  return sorted.map(x => <HeavyRow key={x.id} item={x} onPick={handlePick} />);
}
```

### 4. Why memo Breaks Silently!

- ❌ Passing `<HeavyRow onPick={() => ...} cfg={{ a: 1 }} />` creates NEW references every render, making `memo()` **worse than useless**!

### 5. 10,000-Row Lists? Virtualize (Windowing)!

- Rendering 10,000 `<tr>` DOM elements lags ANY memoization! Libraries like **`@tanstack/react-virtual`** render ONLY the ~15 rows currently visible in viewport -> **60fps instant scroll**!

### 6. React Compiler (Babel/Vite Plugin)

- ✅ **React 19 Compiler** statically compiles React code to auto-cache values & JSX, retiring manual `useMemo`/`useCallback`/`memo` boilerplate!

### 7. When useMemo Hurts

- Calling `useMemo(() => a + b, [a, b])` costs more memory/comparison overhead than `a + b` itself (`< 0.5ms` math never needs `useMemo`!).

### 8. Common Perf Mistakes

- ❌ Wrapping `useCallback` on functions passed only to plain `<button onClick={...}>` (plain buttons aren't `memo`!).
- ❌ Spreading new `style={{ ... }}` / `[]` defaults (`items = []`) directly into `memo()` child props.

### 9. Key Points

- ✅ **Push state down** & compose via **`children`** before memoizing!
- ✅ Use `useMemo` ONLY for genuinely heavy computations (`>1ms`) or ref-stable Context/deps.
- ✅ Pair `memo()` + `useCallback` together — one without the other wastes work.
- ✅ Virtualize giant tables/feeds (`1,000+` items) with `@tanstack/react-virtual`.

---

## Page 19 — Concurrent Transitions

*Non-Blocking Updates, useTransition (isPending), Async Actions & useDeferredValue*

> [!TIP]
> Mark heavy tab switches or giant list filters with startTransition() so keystrokes and clicks NEVER lag or freeze!

### 1. Urgent Input vs Interruptible Transition Render

```mermaid
flowchart LR
    N0["Keystroke 'a' — Urgent! (Immediate)"] --> N1["startTransition() — Heavy Filter Renders"]
    N1 --> N2["Keystroke 'ab' Arrives — Interrupts 'a', Runs 'ab'!"]
```

- Transitions never freeze scrolling or typing — React yields back to the browser every ~5ms if the user keeps interacting!

### 2. Urgent vs Non-Urgent Split

| Priority | Examples |
|---|---|
| Urgent (Sync) | Input box text, button hover, focus |
| Transition | Filter 5k rows, switch heavy Tab, route nav |

### 3. useTransition + React 19 Async Actions!

**Track isPending Automatically While Updating Heavy Tabs or Fetching:**

```tsx
function Tabs() {
  const [tab, setTab] = useState('about');
  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab) {
    startTransition(() => {
      setTab(nextTab); // Heavy tab renders interruptibly without hiding UI!
    });
  }
  return <div style={{ opacity: isPending ? 0.6 : 1 }}>...</div>;
}
```

### 4. Async startTransition (React 19!)

**Await Async Work Inside Transition:**

```tsx
startTransition(async () => {
  const err = await updateName(name);
  if (err) setError(err);
}); // Keeps isPending true cleanly!
```

### 5. useDeferredValue (Lagging Expensive Prop Cleanly)

**Great When Parent Owns Value Prop (Input Stays 60fps):**

```tsx
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;
  return (
    <div style={{ opacity: isStale ? 0.65 : 1 }}>
      <SlowChartList filter={deferredQuery} /> {/* Must be memo() or fast child! */}
    </div>
  );
}
```

### 6. Debounce vs useDeferredValue

- ✅ **Use `debounce`:** Before firing **network HTTP APIs** (saves server calls!).
- ✅ **Use `useDeferredValue`:** For **CPU rendering** (no fixed artificial 300ms delay!).

### 7. Never Put Controlled `<input>` Inside startTransition!

> [!NOTE]
> The `<input value={text} />` itself MUST update **urgently synchronously** outside `startTransition` — wrap ONLY the secondary filtered view update inside `startTransition`!

### 8. Common Transition Mistakes

- ❌ Wrapping `setInputText(e.target.value)` in `startTransition` (makes typing feel broken/laggy!).
- ❌ Using `useDeferredValue` on a child WITHOUT `React.memo` on `<SlowList>` (parent still re-renders it synchronously!).

### 9. Key Points

- ✅ `useTransition` controls the **setter** (`startTransition`); `useDeferredValue` defers a **prop/value**.
- ✅ Show crisp `isPending` dimming instead of flashing jarring loading spinners on fast tabs.
- ✅ In React 19, async functions inside `startTransition(async () => ...)` are natively supported!
- ✅ Pair `useDeferredValue` children cleanly with `memo()`.

---

## Page 20 — lazy(), Suspense & Portals

*Bundle Splitting, Fallback Skeletons, Avoiding Fetch Waterfalls & createPortal Modals*

> [!TIP]
> Lazy-load heavy admin routes, charts, and editors via React.lazy() + `<Suspense>` so visitors download only the JS they need!

### 1. Code Splitting Routes & Heavy Components

**Dynamic Chunk Loaded Only When Rendered:**

```tsx
import { lazy, Suspense } from 'react';
const AdminChart = lazy(() => import('./AdminChart.tsx'));

export function Dashboard({ showChart }) {
  return (
    <Suspense fallback={<ChartSkeleton />}>
      {showChart && <AdminChart />}
    </Suspense>
  );
}
```

### 2. Named Export lazy() Adapter

**React.lazy Expects Default Export:**

```tsx
const Modal = lazy(() =>
  import('./Modal').then(m => ({
    default: m.Modal
  }))
);
```

### 3. Portals: Rendering Modals Outside CSS Overflow!

**Render DOM Into document.body While Keeping React Context & Events:**

```tsx
import { createPortal } from 'react-dom';

function Modal({ open, children }) {
  if (!open) return null;
  return createPortal(
    <div className="backdrop">{children}</div>,
    document.body
  );
}
```

### 4. Portal Event Bubbling Secret!

- Even though DOM lives in `document.body`, clicks inside `<Modal>` **bubble through the React tree** (Context & parent `onClick` keep working!).

### 5. Placement of `<Suspense>` Boundaries

```mermaid
flowchart TD
    P["Page (Visible Shell!)"] --> C0["Nav (Immediate)"]
    P --> C1["Suspense -> Comments"]
    P --> C2["Suspense -> Recs"]
```

### 6. Don't Create Lazy Inside Render!

- ❌ Putting `const C = lazy(...)` inside a parent component resets loading fallback & loses state on every parent render — ALWAYS define `lazy()` at top-level module scope!

### 7. Preloading Chunks on Hover

**Start Download Before Click:**

```tsx
const preload = () => import('./Admin');
<Link onMouseEnter={preload} ... />
```

### 8. Suspense Replaces Stale Booleans

- Wrap multiple independent `<Suspense>` areas so slow comments never block reading the main blog article!

### 9. Common Suspense/Portal Mistakes

- ❌ Forgetting a `<Suspense>` boundary above a `lazy()` component (crashes app!).
- ❌ Trapping tooltips inside a parent with `overflow: hidden; z-index: 1` instead of using `createPortal`!

### 10. Key Points

- ✅ Lazy-load routes & heavy widgets (`PDF`, charts, editors) with `React.lazy`.
- ✅ Keep `<Suspense>` fallbacks skeleton-shaped to prevent CLS layout jumps.
- ✅ Render Modals, Drawers & Tooltips cleanly via **`createPortal(..., document.body)`**.
- ✅ Preload critical tabs on hover (`onMouseEnter`) for instant transitions.

---

## Page 21 — Error Boundaries

*Why try/catch Fails JSX, react-error-boundary, Fallback Recovery & Error Hooks*

> [!TIP]
> Regular JS try/catch CANNOT catch errors thrown inside child JSX components — always wrap widgets & routes in Error Boundaries!

### 1. Why Normal try/catch Misses Child JSX Crashes

- ❌ `try { return <Widget />; } catch` fails because `<Widget />` only constructs a light JSX element descriptor — React actually invokes `Widget()` later during Fiber rendering!

### 2. Best Practice: react-error-boundary Package

**Declarative Error Recovery + Reset Trigger:**

```tsx
import { ErrorBoundary } from 'react-error-boundary';

function Fallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Failed cleanly: {error.message}</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}

<ErrorBoundary FallbackComponent={Fallback} resetKeys={[userId]}>
  <UserAnalytics id={userId} />
</ErrorBoundary>
```

### 3. Under the Hood: Class ErrorBoundary Anatomy

**Zero-Dependency Class Boundary (Still Required by React Engine):**

```tsx
class Boundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(err, info) { logToSentry(err, info.componentStack); }
  render() { return this.state.hasError ? this.props.fallback : this.props.children; }
}
```

### 4. What Error Boundaries DON'T Catch

| Does Catch | Does NOT Catch (Needs try/catch!) |
|---|---|
| Render throws | Event handlers (onClick) |
| use(promise) rejects | setTimeout / raw async promises |
| Child constructors | Errors inside the Boundary itself! |

### 5. Isolating Crashes Granularly

```mermaid
flowchart TD
    P["Root App Boundary (Last Resort)"] --> C0["Nav (Safe!)"]
    P --> C1["Widget A Boundary"]
    P --> C2["Widget B (Live!)"]
```

### 6. React 19 Root Error Callbacks!

**Telemetry Hooks on createRoot:**

```tsx
createRoot(el, {
  onCaughtError: (err, info) => log(err),
  onUncaughtError: (err) => alertFatal(err),
});
```

### 7. Async Reject -> Boundary Trick

- Inside `react-error-boundary`, call `const { showBoundary } = useErrorBoundary();` inside async catches to route async API failures cleanly to the same Fallback UI!

### 8. Don't Swallow Errors Silently!

> [!NOTE]
> Always report `componentDidCatch` / `onError` stack traces to Sentry/Datadog with anonymized context so silent broken fallbacks get fixed!

### 9. Common Boundary Mistakes

- ❌ Wrapping ONLY `<App />` (a minor sidebar crash hides the entire navigation & app!).
- ❌ Putting `try/catch` around `<Child />` in JSX and expecting errors to be caught.

### 10. Key Points

- ✅ Wrap both **root App** and **independent panels/charts** in Error Boundaries.
- ✅ Use `react-error-boundary` (`resetKeys` + `useErrorBoundary`) cleanly.
- ✅ Keep `try/catch` for event handlers (`onClick`) & async functions.
- ✅ Combine React 19 `onCaughtError` / `onUncaughtError` for unified crash logging.

---

## Page 22 — 19 New Features

*use(Promise/Context), useActionState, useOptimistic, useFormStatus, Metadata & ref Prop*

> [!TIP]
> React 19 lets components render `<title>` and `<meta>` tags natively anywhere in the tree — React hoists them to `<head>` automatically!

### 1. Top 6 Upgrades Introduced in React 19

- **ref as Regular Prop:** No forwardRef()
- **useActionState:** Pending + Error Hook
- **useOptimistic:** Instant UI Preview
- **use(promise / ctx):** Works in if() Blocks!
- **`<Context value={v}>`:** Clean Direct Provider
- **Native `<title>` & `<meta>`:** Hoists to `<head>`!

### 2. The New use(promiseOrContext) API!

**Reads Promises With Suspense & Context Conditionally:**

```tsx
import { use, Suspense } from 'react';
function Comments({ commentsPromise, show }) {
  if (!show) return null; // Allowed BEFORE calling use()!
  const list = use(commentsPromise); // Suspends until Promise resolves!
  return list.map(c => <p key={c.id}>{c.text}</p>);
}
```

- ❌ NEVER create the `fetch()` Promise INSIDE render (creates new Promise every pass!) — pass Promise down from Parent / Server Component / Loader!

### 3. Native Metadata & Preloading

**Drop react-helmet Boilerplate:**

```tsx
function PostPage({ post }) {
  return (
    <>
      <title>{post.title}</title>
      <meta name="description"
            content={post.summary} />
      <article>{post.body}</article>
    </>
  );
}
```

### 4. useActionState (Form / Async Action State)

**Auto Tracks pending + Returned Result:**

```tsx
const [error, submitAction, isPending] =
  useActionState(async (prev, fd) => {
    return await saveEmail(fd.get('email'));
  }, null);
```

### 5. useFormStatus (Inside Child Submit Btn)

**Zero Prop Drilling for Saving State:**

```tsx
function SubmitBtn() {
  const { pending } = useFormStatus();
  return (
    <button disabled={pending}>
      {pending ? 'Saving...' : 'Save'}
    </button>
  );
}
```

### 6. useOptimistic (0ms Feedback)

**Show Instant UI, Auto-Reverts on Fail:**

```tsx
const [optLikes, addOpt] = useOptimistic(
  likes,
  (curr, inc) => curr + inc
);
```

### 7. React 19 Breaking Deprecations Cleanup

- **Removed in 19:** `ReactDOM.render` (use `createRoot`), string refs, legacy `Context.Provider` -> `<Context>`, `propTypes` silently ignored (use TypeScript!).

### 8. Common React 19 Mistakes

- ❌ Calling `useFormStatus()` INSIDE the `<form>` component itself (it ONLY reads the **parent** `<form>` when called inside a child component!).
- ❌ Calling `use(fetch('/api'))` directly inside render without caching the Promise.

### 9. Key Points

- ✅ Pass `ref` as a plain prop & render `<Ctx value={v}>` directly cleanly.
- ✅ Combine `use(promise)` + `<Suspense>` cleanly with stable cached promises.
- ✅ Adopt `useActionState`, `useFormStatus`, and `useOptimistic` for crisp forms.
- ✅ Use `<title>` / `<meta>` right inside route components!

---

## Page 23 — Forms, Actions & Zod

*Controlled vs FormData Actions, React Hook Form + Zod Schemas & Multi-Step UX*

> [!TIP]
> For simple search/login forms, use React 19 `<form action={...}>` + FormData; for 20-field wizard forms, use React Hook Form + Zod!

### 1. React 19 Form Actions (Clean Zero-Boilerplate!)

**Handles Submit, Auto-Resets Inputs & Tracks Pending State:**

```tsx
async function signupAction(prevErr, formData) {
  const email = String(formData.get('email') || '');
  if (!email.includes('@')) return 'Please enter a valid email!';
  await apiCreateUser(email);
  return null;
}
function SignupForm() {
  const [err, formAction, pending] = useActionState(signupAction, null);
  return (
    <form action={formAction}>
      <input name="email" type="email" required />
      <button disabled={pending}>{pending ? '...' : 'Join'}</button>
      {err && <p className="err">{err}</p>}
    </form>
  );
}
```

### 2. Action Auto-Reset Behavior!

- On `<form action={fn}>`, React **automatically clears uncontrolled inputs** after submit finishes!
- Add `defaultValue={raw}` if you want to keep invalid input cleanly on error.

### 3. Production Standard: React Hook Form + Zod

**Type-Safe Schema Validation With Zero Extra Re-Renders on Typing:**

```tsx
const schema = z.object({
  name: z.string().min(2),
  age: z.coerce.number().min(18),
});
const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
});
<form onSubmit={handleSubmit(data => saveUser(data))}>
  <input {...register('name')} />
  {errors.name && <span>{errors.name.message}</span>}
</form>
```

### 4. When to Use Controlled Inputs

- ✅ Live password strength meters.
- ✅ Live credit-card / phone formatting as the user types.
- ✅ Instant table filter / search inputs (`value` + `onChange`).

### 5. Preventing Double Submit Cleanly

- Always disable the button during submit (`disabled={pending || isSubmitting}`) so fast double-clicks never create duplicate Stripe payments!

### 6. Accessible Form Errors

- ✅ Pair `<label htmlFor="email">`, `aria-invalid`, and `<p role="alert">` cleanly!

### 7. Preserve Unsaved Work Warning

- Use React Hook Form's `formState.isDirty` cleanly before allowing route navigation away.

### 8. Checkbox & Number Input Coercion

> [!NOTE]
> HTML `<input type="number">` returns **string `'25'`** in JS `onChange`! Use `e.target.valueAsNumber` or `z.coerce.number()`.

### 9. Common Form Mistakes

- ❌ Mixing `value={x}` AND `defaultValue={y}` on the same `<input>` (React throws controlled/uncontrolled switch warning!).
- ❌ Putting `value={undefined}` then later setting `value='hi'` (init as `''`!).

### 10. Key Points

- ✅ Pick `<form action={fn}>` + `useActionState` for sleek React 19 forms.
- ✅ Pick **React Hook Form + Zod** for complex field arrays & instant validation.
- ✅ Share the SAME **Zod schema** between client form & backend API!
- ✅ Disable submit controls while `pending`/`isSubmitting` is active.

---

## Page 24 — Routing & Navigation

*Nested Layouts (`<Outlet />`), Params, URL Search State, Guards & Loaders*

> [!TIP]
> Store table filters, active tabs, and pagination inside URL SearchParams (?page=2&sort=price) so browser Back & share links work!

### 1. Declarative Nested Routing & Shared Shells

**AppShell Header Stays Mounted While Child Routes Swap in `<Outlet />`:**

```tsx
function AppLayout() {
  return (
    <div><Navbar /><main><Outlet /></main></div>
  );
}
<Routes>
  <Route element={<AppLayout />}>
    <Route index element={<Home />} />
    <Route path="users/:userId" element={<UserProfile />} />
    <Route path="*" element={<NotFound />} />
  </Route>
</Routes>
```

### 2. Link vs Plain `<a>` Tag Rule!

- ❌ `<a href='/about'>` reloads the ENTIRE page & wipes React memory! Use **`<Link to='/about'>`** or **`<NavLink>`** for internal nav!

### 3. Dynamic Params & Programmatic Nav

**useParams & useNavigate:**

```tsx
const { userId } = useParams();
const navigate = useNavigate();
await save();
navigate(`/users/${userId}`, { replace: true });
```

### 4. Shareable Filters via URL Search Params!

**Don't Hide Page/Search Filters Inside Ephemeral useState!:**

```tsx
const [searchParams, setSearchParams] = useSearchParams();
const q = searchParams.get('q') ?? '';
const page = Number(searchParams.get('page') ?? 1);
function onSearch(nextQ) {
  setSearchParams({ q: nextQ, page: '1' }, { replace: true });
} // URL becomes /items?q=react&page=1 (Bookmarkable & Back-Button Safe!)
```

### 5. Protected Auth Route Wrapper

**Redirect Unauthenticated Users:**

```tsx
function RequireAuth() {
  const { user } = useAuth();
  const loc = useLocation();
  return user ? <Outlet />
    : <Navigate to="/login" state={{ from: loc }} replace />;
}
```

### 6. TanStack Router & React Router v7 Loaders

- ✅ Modern routers (`TanStack Router` with 100% type-safe links/params & `React Router v7`) fetch **route data + JS chunk in PARALLEL before rendering** — killing slow fetch waterfalls!

### 7. Server 404 Fallback Config (Vite SPA)

> [!NOTE]
> Deep link `/users/42` refreshed directly hits your static server! Configure Nginx/Vercel/Netlify rewrite (`/* -> /index.html 200`) so the React router boots cleanly!

### 8. Common Routing Mistakes

- ❌ Pushing every keystroke onto browser history (`useSearchParams` without `{ replace: true }`) -> clicking Back 10 times only erases 10 letters!
- ❌ Forgetting `*` catch-all Not Found route or omitting scroll restoration.

### 9. Key Points

- ✅ Always navigate internally with `<Link>` / `<NavLink>` (active class built-in!).
- ✅ Use `<Outlet />` nested routes so shared Nav/Sidebars stay mounted.
- ✅ Store filters/tabs/pagination inside `useSearchParams`.
- ✅ Consider **TanStack Router** or **React Router v7** for type-safe loaders.

---

## Page 25 — TanStack Query (Data)

*Server State vs UI State, useQuery Cache Keys, staleTime, Mutations & Optimistic Cache*

> [!TIP]
> Server data belongs in TanStack Query (or SWR / Framework Loaders), NOT Redux/useEffect — let Query handle caching, retries & deduping!

### 1. Why TanStack Query Retires Manual useEffect Fetch!

```mermaid
flowchart LR
    N0["useQuery(['todos']) — Instant Cache Read!"] --> N1["Stale? Background — Auto-Refetch!"]
    N1 --> N2["Deduplicates — Same Key Requests"]
    N2 --> N3["Mutation -> Invalidate — Fresh UI Auto-Syncs!"]
```

### 2. Server State != Client UI State

- **Client State:** Dark mode, modal open (`useState` / `Zustand`).
- **Server Cache:** Users, orders, analytics (`TanStack Query`!).

### 3. Fetching & Caching With useQuery

**Declarative Cache Key + Auto Loading/Error States:**

```tsx
function UserOrders({ userId }) {
  const { data, isPending, error } = useQuery({
    queryKey: ['orders', userId], // Re-fetches automatically when userId changes!
    queryFn: ({ signal }) => fetch(`/api/orders?u=${userId}`, { signal }).then(r => r.json()),
    staleTime: 60_000,            // Fresh for 60s (zero duplicate network calls!)
  });
  if (isPending) return <Skeleton />;
  if (error) return <p>Error: {error.message}</p>;
  return <OrderTable rows={data} />;
}
```

### 4. Key Timing Settings

| Setting | Meaning |
|---|---|
| staleTime | How long data stays fresh (default 0 -> refetch on mount!) |
| gcTime | How long unused cache survives in RAM (default 5 mins) |
| enabled | Pause until prereq ready (`enabled: !!userId`)! |

### 5. Updating & Invalidating Cache: useMutation!

**POST Change -> Mark List Key Stale Cleanly:**

```tsx
const qc = useQueryClient();
const addTodo = useMutation({
  mutationFn: text => postTodo(text),
  onSuccess: () => qc.invalidateQueries({ queryKey: ['todos'] }),
});
<button onClick={() => addTodo.mutate('Ship app')} disabled={addTodo.isPending} />
```

### 6. Avoid Parent -> Child Fetch Waterfalls!

- Use `useQueries([...])` or hoist fetches / prefetch in route loaders so nested sections NEVER fetch one-by-one in slow chains!

### 7. Keep queryKey Complete & Serialized

> [!NOTE]
> Include EVERY filter parameter inside `queryKey`: `['products', { cat, page, sort }]` — just like `useEffect` deps, keys identify unique cached datasets!

### 8. Common Query Mistakes

- ❌ Leaving `staleTime: 0` everywhere when data rarely changes (causes noisy network refetches on tab switch!).
- ❌ Copying `useQuery` `data` into local `useState(data)` — let `data` flow directly!

### 9. Key Points

- ✅ Use `useQuery` cleanly for caching, retries, deduping & `AbortSignal` built-in.
- ✅ Tune `staleTime` (e.g., `30_000`–`300_000ms`) cleanly per endpoint.
- ✅ Sync writes immediately via `useMutation` + `qc.invalidateQueries(...)`.
- ✅ Gate dependent queries cleanly with `enabled: Boolean(userId)`.

---

## Page 26 — Zustand & Global State

*State Decision Ladder, Minimal Zustand Stores, Atomic Selectors & Redux Toolkit*

> [!TIP]
> ALWAYS select only the exact slice you need in Zustand (useStore(s => s.count)), NEVER destructure the whole store (useStore())!

### 1. Where Should State Live? The 5-Tier Ladder

```mermaid
flowchart TB
    L0["1. Local UI State (toggle, form draft) -> useState / useReducer"]
    L0 --> L1["2. Shareable Filters & Page -> URL SearchParams"]
    L1 --> L2["3. Backend API Cache -> TanStack Query / Loaders"]
    L2 --> L3["4. Cross-Tree Low-Freq Global (Theme/Auth) -> Context"]
    L3 --> L4["5. High-Freq / Shared App UI Store -> Zustand / Redux Toolkit"]
```

### 2. Do You Even Need Redux?

- ✅ Once TanStack Query handles API caching and URL handles filters, **90% of apps need only tiny Zustand or Context**!

### 3. Zustand Store (Minimal, Fast, Zero Provider!)

**Create + Subscribe With Atomic Selectors + Persist Middleware:**

```tsx
import { create } from 'zustand';

const useCartStore = create((set) => ({
  items: [],
  add: item => set(s => ({ items: [...s.items, item] })),
  clear: () => set({ items: [] }),
}));
// Inside component — ONLY re-renders when items.length changes!
const count = useCartStore(s => s.items.length);
const addItem = useCartStore(s => s.add);
```

### 4. Zustand Selector Trap! (useShallow)

- ❌ `useStore(s => ({ a: s.a, b: s.b }))` returns a fresh object every update -> infinite loop unless wrapped in **`useShallow(...)`**!

### 5. Redux Toolkit (Enterprise Predictable Slices)

**Built-In Immer Drafts + DevTools Time-Travel:**

```tsx
const counterSlice = createSlice({
  name: 'counter', initialState: { val: 0 },
  reducers: { incremented: state => { state.val += 1; } },
}); // Great for massive 50+ dev teams needing strict action audits!
```

### 6. Zustand vs Redux Toolkit

| Aspect | Zustand | Redux Toolkit |
|---|---|---|
| Boilerplate | Minimal (~10 lines) | Slices + Store Provider |
| Size | ~1.2 KB gzip! | ~12 KB+ gzip |
| Best For | Most SPAs & clean stores | Giant audit/middleware teams |

### 7. Don't Put Everything in Global Store!

- Keeping modal `isOpen` or temporary search input inside local `useState` makes deleting components effortless & bug-free!

### 8. Common Store Mistakes

- ❌ Calling `const { items, add } = useCartStore();` WITHOUT a selector function (subscribes component to EVERY unrelated field update in the store!).
- ❌ Duplicating server JSON inside Redux/Zustand manually when `TanStack Query` already manages it.

### 9. Key Points

- ✅ Start local (`useState`), move up ONLY as sharing requires.
- ✅ Pick **Zustand** for sleek, fast shared client UI state without Provider wrappers.
- ✅ Always pass atomic selectors `s => s.field` (or `useShallow` for tuples).
- ✅ Never bloat global stores with API cache already owned by TanStack Query.

---

## Page 27 — Styling & Design Systems

*Tailwind CSS + cn Helper, CSS Modules, Dynamic Class Traps & Headless Primitives*

> [!TIP]
> Never assemble Tailwind classes dynamically (`bg-${color}-500`) — Tailwind's scanner ONLY compiles complete literal class strings!

### 1. Tailwind CSS + The Essential cn() Utility

**Merge Base + Variant + Custom Class Overrides Cleanly:**

```tsx
import { clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';
export const cn = (...inputs) => twMerge(clsx(inputs));

function Button({ variant = 'primary', className, ...props }) {
  return <button className={cn('px-4 py-2 rounded font-bold',
    variant === 'primary' ? 'bg-blue-600 text-white' : 'bg-gray-200', className)} {...props} />;
}
```

### 2. Dynamic Tailwind Color Trap!

**Look Up Static Map Strings:**

```tsx
// BAD: `bg-${status}-500` -> stripped!
// GOOD:
const colors = {
  ok: 'bg-green-500',
  err: 'bg-red-500',
};
```

### 3. CSS Modules (Zero Runtime, Zero Scope Leaks!)

**Card.module.css -> Scoped Card_btn_9a2f:**

```tsx
import styles from './Card.module.css';
<div className={styles.card}>
  <button className={styles.btn}>Go</button>
</div>
```

### 4. Styling Ecosystems Compared

| Approach | Runtime Overhead? | RSC Compatible? | Best Fit |
|---|---|---|---|
| Tailwind CSS v4 | Zero (Static CSS) | 100% Native! | Rapid UI, shadcn/ui, Modern teams |
| CSS Modules (.module.css) | Zero (Static CSS) | 100% Native! | Clean classic CSS per component |
| styled-components / Emotion | Runtime JS injection | 'use client' only | Legacy SPAs (slowing in React 19 RSC!) |
| Radix UI / React Aria + shadcn | Zero style lock-in | Mix CSS/Tailwind | Accessible Menus, Dialogs, Selects! |

### 5. CSS Variables for Instant Dark Mode & Custom Themes

**Toggle Theme on `<html>` Without Re-Rendering Component Tree:**

```css
:root { --bg: #ffffff; --fg: #0f172a; }
[data-theme='dark'] { --bg: #0f172a; --fg: #f8fafc; }
```

### 6. Don't Over-Use Inline style={{}}

- Inline `style={{}}` lacks `:hover`, `:focus-visible`, `@media` breakpoints, and creates fresh JS objects every render — use ONLY for dynamic coordinates (`x`, `y`, `%`)!

### 7. shadcn/ui Open-Code Philosophy

- Copies customizable Radix + Tailwind UI components right into YOUR `src/components/ui/` folder — zero black-box theme fighting!

### 8. Common Styling Mistakes

- ❌ Importing Tailwind without `tailwind-merge` (`<Btn className='p-8' />` gets overridden by base `'p-2'` CSS rule order!).
- ❌ Putting global un-scoped CSS rules (`button { margin: 8px }`) breaking 3rd-party widgets.

### 9. Key Points

- ✅ Default to **Tailwind CSS + `cn()`** or **CSS Modules** for zero-runtime speed & RSC safety.
- ✅ Always map variants to **complete static strings**, never string-interpolated class names.
- ✅ Use **CSS Custom Properties (`--var`)** for zero-rerender theming.
- ✅ Build Dialogs/Menus cleanly on **Radix / React Aria / Headless UI**.

---

## Page 28 — Server Components & SSR

*CSR vs SSR vs RSC, 'use client' Boundaries, Streaming Suspense & Hydration Fixes*

> [!TIP]
> 'use client' marks the client interactivity BOUNDARY — everything WITHOUT it in an RSC framework runs on the server and ships ZERO KB of JS!

### 1. RSC + Streaming SSR Architecture

```mermaid
flowchart LR
    N0["1. Server Component — Async DB Query (0KB JS!)"] --> N1["2. Stream HTML + RSC — Fast SEO + <Suspense>"]
    N1 --> N2["3. Client Islands — 'use client' Hydrates"]
    N2 --> N3["4. Full Interactive App — Zero Waterfall!"]
```

### 2. Server Components vs Client Components ('use client')

| Feature | Server Component (Default) | Client Component ('use client') |
|---|---|---|
| async fn() + await db.query() | YES (Direct DB/Secrets!) | NO (Runs in Browser too!) |
| useState / useEffect / onClick | NO (Static/Streamed render) | YES! Interactive Browser UI |
| Ships component JS to Browser? | 0 KB JS Bundle! | Included in client JS bundle |
| Heavy Markdown/Syntax libs | Server only (0KB sent!) | Bloats client bundle |

### 3. Golden Boundary Rule!

- Push `'use client'` **DOWN to small leaves** (`<LikeButton />`) while keeping big layouts/pages as Server Components!

### 4. Async Server Component + Streaming Fallback

**Zero Client API Key Leak:**

```tsx
// page.tsx (Server Component!)
export default async function Page() {
  const stats = await db.stats.findMany();
  return (
    <Layout>
      <StatsView data={stats} />
      <LikeButton /> {/* 'use client' */}
    </Layout>
  );
}
```

### 5. Fixing Hydration Mismatch Errors!

- ❌ **Cause:** Server HTML says `'9:00 AM UTC'` or `theme='light'` while Browser client first render sees `'2:30 PM Local'` or `localStorage.theme='dark'` -> **Hydration Failed!**

**Fix: Defer Client-Only Browser Differences After Mount:**

```tsx
const [mounted, setMounted] = useState(false);
useEffect(() => setMounted(true), []);
if (!mounted) return <TimeSkeleton />; // Server & 1st client render match 100%!
```

### 6. Weaving Server Children Into Client!

- Client component CANNOT `import ServerComp`, EXCEPT Parent Server Component CAN pass `<ServerComp />` via **`children`** prop (`<ClientDrawer><ServerList /></ClientDrawer>`)!

### 7. Common RSC / SSR Mistakes

- ❌ Putting `'use client'` at root `App.tsx` (forces the ENTIRE app client-side, losing all RSC benefits!).
- ❌ Calling `Math.random()` or `new Date()` directly in SSR render JSX without deferring or passing server snapshot.

### 8. Key Points

- ✅ Server Components run strictly on the server with **0 KB client bundle cost**.
- ✅ Add `'use client'` ONLY on leaf interactive files needing hooks or DOM events.
- ✅ Stream slow DB panels inside `<Suspense fallback={...}>`.
- ✅ Fix hydration mismatches cleanly via two-pass `useEffect` mount flags.

---

## Page 29 — Server Actions & Security

*'use server' RPC Endpoints, Mutations, Revalidation & Mandatory Auth/Zod Defense*

> [!TIP]
> EVERY 'use server' function is a public HTTP POST endpoint under the hood — ALWAYS check session Auth + Zod input inside every single Server Action!

### 1. How React 19 'use server' Works

```mermaid
flowchart LR
    N0["Client <form action> — or startTransition()"] --> N1["Auto HTTP POST RPC — Serialized Args"]
    N1 --> N2["'use server' Runs — Verify Auth + Validate"]
    N2 --> N3["Update DB + Revalidate — Streams Fresh RSC UI!"]
```

**Server Action Module (actions.ts):**

```tsx
'use server';
export async function updateBio(formData) {
  const user = await requireAuth(); // MANDATORY!
  const bio = z.string().max(160).parse(formData.get('bio'));
  await db.user.update({ where: { id: user.id }, data: { bio } });
  revalidatePath('/profile');
}
```

### 2. Progressive Enhancement Win!

- ✅ Forms wired directly to Server Actions (`<form action={updateBio}>`) work even cleanly with slow JS loading!

### 3. Calling Server Actions From Button Clicks

**Wrap With useTransition + Optimistic:**

```tsx
const [pending, start] = useTransition();
<button disabled={pending} onClick={() =>
  start(async () => await likePost(id))
}>Like</button>
```

### 4. Critical RSC Security Rules (Do Not Skip!)

| Risk Vector | How Data Leaks Happen | Mandatory Protection |
|---|---|---|
| Unauthenticated Action | Attacker curls internal POST URL directly! | Check await getSession() & ownership inside EVERY action! |
| Passing Whole DB Row to Client | `<ClientCard user={dbUser} />` leaks passwordHash! | Map explicit safe DTOs ({ id, name }) before Client boundary! |
| Client Importing Secret Helpers | Accidentally importing DB helper in 'use client'! | Install & import 'server-only'; at top of DB/env files! |

### 5. Safe 'server-only' Package Guard

**Compile-Time Crash if Client Touches It:**

```tsx
import 'server-only';
export const apiKey = process.env.STRIPE_SECRET;
```

### 6. Return Clean Validation Errors (Never Crash UI!)

**Use Safe Zod safeParse:**

```tsx
const parsed = schema.safeParse(raw);
if (!parsed.success) return { error: 'Invalid input' };
```

### 7. Don't Use Server Actions for GET Reads!

> [!NOTE]
> Server Actions run sequentially like HTTP **POST** mutations — use Server Components or Route Handlers/Query for parallel data **fetching**!

### 8. Serializable Props & Returns Rule

- Props crossing from Server -> Client (or returned from Server Actions) must be serializable JSON primitives/Dates/FormData (NO functions or class instances!).

### 9. Common Server Action Mistakes

- ❌ Trusting `formData.get('userId')` hidden input instead of reading `user.id` from server session cookie (IDOR security vulnerability!).
- ❌ Throwing sensitive SQL/DB errors directly back to client UI.

### 10. Key Points

- ✅ Treat every `'use server'` function as an **untrusted public API route**.
- ✅ Always enforce **Auth + Ownership + Zod schema** inside every action.
- ✅ Protect secret backend modules cleanly with `import 'server-only'`.
- ✅ Never serialize full DB records into `'use client'` props (map clean DTOs).

---

## Page 30 — Accessibility (a11y)

*Semantic HTML, Keyboard Nav, Focus Traps, useId(), aria-live & Radix/React Aria*

> [!TIP]
> Using `<button>` instead of `<div onClick>` gives you keyboard Tab focus, Enter/Space trigger, disabled support & Screen Reader semantics FREE!

### 1. Semantic HTML First Law

- ❌ `<div className='btn' onClick={go}>Go</div>` fails keyboard navigation completely!

- ✅ Always pick real **`<button type='button'>`** for actions & **`<a href>` / `<Link>`** for navigation!

### 2. Unique Form IDs With useId() (SSR Safe!)

**Zero ID Collisions Across Reused Components & Zero Hydration Mismatch:**

```tsx
import { useId } from 'react';

function EmailField() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Work Email</label>
      <input id={id} type="email" aria-describedby={`${id}-hint`} />
      <p id={`${id}-hint`}>We never spam.</p>
    </>
  );
}
```

### 3. Essential ARIA Props in React

| ARIA Attribute | Component | Purpose |
|---|---|---|
| aria-label="Close modal" | Icon-only `<button>``<X />``</button>` | Gives Screen Reader spoken name! |
| aria-expanded={isOpen} | Accordion / Dropdown button | Announces collapsed vs open state |
| aria-live="polite" role="status" | Toast alerts / Loading count | Speaks updates automatically without moving focus |
| aria-invalid={Boolean(err)} | Invalid form input | Signals validation error clearly |

### 4. Native `<dialog>` Modal Magic!

**Built-In Focus Trap + Esc Close:**

```tsx
const ref = useRef(null);
// ref.current?.showModal();
<dialog ref={ref}>...</dialog>
```

### 5. Keyboard Support & Focus Restoration

- ✅ Every custom Popup/Modal MUST: trap Tab focus inside when open, close on **`Escape`**, and return focus back to the trigger button when closed!
- ✅ Show crisp `:focus-visible` outlines (`focus-visible:ring-2` in Tailwind — NEVER `outline: none` without replacement!).

### 6. Use Battle-Tested Headless UI!

- Never hand-roll tricky ARIA comboboxes, dropdown menus, or datepickers — adopt **Radix UI**, **React Aria**, or **Headless UI**!

### 7. Test With Keyboard Only (10s Audit!)

- Put your mouse away once per PR — verify you can reach & operate your feature cleanly using **Tab**, **Shift+Tab**, **Enter**, **Space**, and **Esc**!

### 8. Common a11y Mistakes

- ❌ Generating IDs via `Math.random()` in JSX (breaks SSR Hydration! Use **`useId()`**!).
- ❌ Putting `alt="image"` or omitting `alt=""` on decorative icons.

### 9. Key Points

- ✅ Always prefer native HTML (`<button>`, `<label>`, `<dialog>`, `<a>`).
- ✅ Connect every `<label>` & hint cleanly using React's **`useId()`**.
- ✅ Give icon-only buttons clear `aria-label` descriptions.
- ✅ Rely on **Radix / React Aria** for complex interactive menus & dialogs.

---

## Page 31 — Composition Patterns

*Eliminating Prop Drilling via Slots, Compound Components (`<Tabs>`), Headless Hooks & asChild*

> [!TIP]
> Before reaching for Context OR adding 15 boolean config props to a Card, try Component Composition with children & named JSX slots!

### 1. Slot Composition Fixes Prop Drilling Without Context!

**Shell Component Doesn't Need to Know About User Props:**

```tsx
// CLEAN: App builds PageContent with user, hands finished JSX to Layout!
<PageLayout header={<UserHeader user={user} />}>
  <OrdersFeed orders={orders} />
</PageLayout>
// Zero prop forwarding through PageLayout! Also saves wasted Layout re-renders!
```

### 2. Why Prop Bloat Hurts

- ❌ `<Card showFooter hasIcon footerBtnText='Save' iconColor='red' />` -> rigid unmaintainable monolith!

### 3. Compound Components Pattern (`<Tabs>`)

**Declarative Implicit State Shared Over Mini Context:**

```tsx
// Caller writes flexible, clean markup:
<Tabs defaultValue="billing">
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
    <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile"><Profile /></Tabs.Panel>
  <Tabs.Panel value="billing"><Billing /></Tabs.Panel>
</Tabs>
```

### 4. Compound API Setup

- Parent `Tabs` owns `useState(active)` inside a tiny private Context and attaches `Tabs.List = TabList` subcomponents cleanly!

### 5. Headless UI Hook Pattern

**Separate Behavior From Markup:**

```tsx
function useDisclosure(init = false) {
  const [open, setOpen] = useState(init);
  return {
    open,
    toggle: () => setOpen(o => !o),
    close: () => setOpen(false),
  };
}
```

### 6. Polymorphic as / Radix asChild Pattern

**Render Button Styling Directly Onto a Router `<Link>` Without Nested `<button>``<a>`!:**

```tsx
// Radix <Slot> / shadcn asChild merges Button classes cleanly onto <Link>:
<Button asChild variant="primary">
  <Link to="/checkout">Proceed to Checkout</Link>
</Button>
```

### 7. Render Props -> Mostly Retired by Hooks!

- `<Mouse render={pos => ...} />` was replaced cleanly by `const pos = useMousePosition();` — still useful ONLY for virtualizers customizing row rendering!

### 8. Common Pattern Mistakes

- ❌ Nesting `<Link>` inside `<button>` (`<a>` inside `<button>` is invalid HTML & breaks screen readers — use `asChild` or style `<Link>`!).
- ❌ Over-engineering compound abstractions for 1-off components.

### 9. Key Points

- ✅ Use `children` & named slots (`header={<.../>}`) to bypass prop drilling.
- ✅ Build multi-part UI kits (`Tabs`, `Select`, `Accordion`) as **Compound Components**.
- ✅ Extract headless stateful hooks (`useDisclosure`) for UI variants.
- ✅ Use `asChild` / `Slot` when styling Router links as buttons.

---

## Page 32 — TypeScript with React

*Typing Props, ComponentPropsWithoutRef, Events, Hooks & Generic UI Components*

> [!TIP]
> Avoid React.FC in modern TS code — type component props directly on the parameter ({ title }: CardProps) and use ComponentPropsWithoutRef<'button'>!

### 1. Extending Native HTML Elements Cleanly

**Inherit Every Valid `<button>` Prop Automatically:**

```tsx
import type { ComponentPropsWithoutRef, ReactNode } from 'react';

interface BtnProps extends ComponentPropsWithoutRef<'button'> {
  variant?: 'primary' | 'ghost';
  icon?: ReactNode;
}
export function Btn({ variant = 'primary', icon, children, ...rest }: BtnProps) {
  return <button className={`btn-${variant}`} {...rest}>{icon}{children}</button>;
}
```

### 2. ReactNode vs JSX.Element

| Type | Accepts |
|---|---|
| ReactNode | JSX, string, num, null, arrays (BEST!) |
| ReactElement | Single JSX element ONLY |

### 3. Typing Hooks Accurately

**Unions & DOM Refs Need Explicit Generics When Starting null:**

```tsx
// Nullable state & refs:
const [user, setUser] = useState<User | null>(null);
const inputRef = useRef<HTMLInputElement>(null); // Inferred RefObject cleanly!
const timerRef = useRef<number | null>(null);    // Explicit mutable ref

// Inferred automatically when initial value isn't null:
const [count, setCount] = useState(0);           // Inferred number!
```

### 4. Typing Event Handlers

**Import Event Types From 'react':**

```tsx
import type { ChangeEvent, FormEvent } from 'react';
const onInput = (e: ChangeEvent<HTMLInputElement>) =>
  setName(e.target.value);
const onSub = (e: FormEvent<HTMLFormElement>) =>
  e.preventDefault();
```

### 5. Generic Reusable Components (`<DataTable<T>` />)

**100% Type-Safe Table / Select Over Any Record Type T:**

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => ReactNode;
  getKey: (item: T) => string | number;
}
export function List<T>({ items, renderItem, getKey }: ListProps<T>) {
  return <ul>{items.map(x => <li key={getKey(x)}>{renderItem(x)}</li>)}</ul>;
}
```

### 6. React 19 Ref Prop Typing

**Use ComponentPropsWithRef<'input'>:**

```tsx
interface FieldProps extends
  ComponentPropsWithRef<'input'> {
  label: string;
}
```

### 7. Discriminated Union Props Stop Impossible States!

**Either Link href OR Click onClick:**

```tsx
type NavAction =
  | { href: string; onClick?: never }
  | { href?: never; onClick: () => void };
```

### 8. Common React + TS Mistakes

- ❌ Writing `useState()` empty (`undefined`) instead of `useState<User | null>(null)` -> forces optional checks everywhere.
- ❌ Using `as any` on event types instead of hovering inline handlers in VS Code to read the exact type!

### 9. Key Points

- ✅ Type `children` cleanly with `React.ReactNode`.
- ✅ Extend native props using `ComponentPropsWithoutRef<'div' | 'button'>`.
- ✅ Always type nullable hooks explicitly (`useState<User | null>(null)`).
- ✅ Model mutually exclusive component variants via **Discriminated Unions**.

---

## Page 33 — Animations & Transitions

*CSS Transitions, Exit Animations (AnimatePresence), Layout Motion & prefers-reduced-motion*

> [!TIP]
> In React, conditionally rendering {open && `<Modal />`} removes DOM IMMEDIATELY before CSS fade-out plays — use AnimatePresence or `<dialog>`!

### 1. The Conditional Unmount Animation Trap!

**Fix Fade-Out Before DOM Removal With Motion's AnimatePresence:**

```tsx
import { motion, AnimatePresence } from 'motion/react';

<AnimatePresence>
  {isOpen && (
    <motion.div key="toast" initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: -12 }}>
      Saved cleanly!
    </motion.div>
  )}
</AnimatePresence>
```

### 2. Lightweight CSS Transitions First!

- ✅ Hover scale, drawers & accordions need **0 KB JS animation libs** — animate GPU props `transform` & `opacity` in Tailwind/CSS cleanly!

### 3. Auto Layout Reordering Animation (layout Prop)

**FLIP Smooth List Sorting:**

```tsx
{sortedItems.map(item => (
  <motion.li key={item.id} layout>
    {item.name}
  </motion.li>
))} // Smoothly slides rows!
```

### 4. Browser View Transitions API + React

**Smooth Shared-Element Transitions Between Routes/States:**

```tsx
function openDetail(item) {
  if (!document.startViewTransition) return setSelected(item);
  document.startViewTransition(() => {
    flushSync(() => setSelected(item));
  });
} // React Router & React Canary also support native <ViewTransition>!
```

### 5. Animate GPU Properties ONLY (60fps Rule!)

| Fast GPU Composite (60fps) | Slow CPU Layout (Avoid!) |
|---|---|
| transform (translate/scale) | top / left / margin |
| opacity / clip-path | width / height |

### 6. Accessibility: Reduced Motion Respect!

**MotionConfig & Tailwind motion-safe:**

```tsx
// In Tailwind:
<div className="motion-safe:animate-bounce ..." />
// Global Motion wrapper:
<MotionConfig reducedMotion="user">{children}</MotionConfig>
```

### 7. CSS @starting-style Modern Native!

- Modern browsers natively animate mounting `<dialog>` & popovers from `display: none` using CSS **`@starting-style`** with zero JS!

### 8. Common Animation Mistakes

- ❌ Using `layout` without unique `key={item.id}` (breaks reorder animation!).
- ❌ Animating `height: 0 -> auto` directly via JS scrollHeight loops every frame.

### 9. Key Points

- ✅ Start with lightweight **CSS transitions** on `transform` & `opacity`.
- ✅ Reach for **Motion (`AnimatePresence` / `layout`)** for exit & list morphs.
- ✅ Always honor **`prefers-reduced-motion`** cleanly.
- ✅ Never animate expensive CSS layout props (`top`, `width`) on scroll!

---

## Page 34 — Testing (Vitest + RTL)

*User-Centric Queries (getByRole), userEvent Interactions, Async findBy & MSW API Mocks*

> [!TIP]
> The more your React tests resemble the way real users interact (getByRole + userEvent.click), the more confidence they give you!

### 1. Complete Real-World Component Test Example

**Testing Visible Behaviour Instead of Private State:**

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('increments likes on button click', async () => {
  const user = userEvent.setup();
  render(<LikeButton initial={2} />);
  await user.click(screen.getByRole('button', { name: /like/i }));
  expect(screen.getByText('Likes: 3')).toBeInTheDocument();
});
```

### 2. RTL Query Variant Cheatsheet

| Prefix | When Missing | Async? |
|---|---|---|
| getBy* | Throws Error | No |
| queryBy* | Returns null | Assert hidden! |
| findBy* | Retries ~1s | YES! (Await async UI) |

### 3. RTL Query Priority Order (Top = Best Accessibility!)

1. **`getByRole('button', { name: 'Save' })`:** Proves accessible role & label exist!
2. **`getByLabelText('Email')`:** Tests real `<label>` association.
3. **`getByPlaceholderText` / `getByText`:** Visible user text content.
4. **`getByTestId('chart')`:** Last resort ONLY when no semantic role/text exists!

### 4. Mock Service Worker (MSW)

- ✅ Intercepts `fetch('/api/users')` at network boundary instead of brittle `vi.mock('./axios')` module mocks!

### 5. Custom renderWithProviders Wrapper

**Provide Fresh QueryClient + MemoryRouter in Tests:**

```tsx
export function renderApp(ui) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(<QueryClientProvider client={qc}><MemoryRouter>{ui}</MemoryRouter></QueryClientProvider>);
}
```

### 6. Vitest vs Jest Setup

- **Vitest + jsdom / happy-dom** reuses your `vite.config.ts` ESM setup with near-instant watch speed!

### 7. Disable Retries in Query Tests!

> [!NOTE]
> Always set `queries: { retry: false }` on test `QueryClient` — otherwise error-state tests wait 5+ seconds through 3 exponential retries and time out!

### 8. Common RTL Testing Mistakes

- ❌ Using `fireEvent.click` instead of `await userEvent.click` (misses real focus, hover, keydown sequences!).
- ❌ Wrapping redundant `act(...)` manually around `render` or `userEvent` (RTL already wraps them!).

### 9. Key Points

- ✅ Default to **`getByRole`** & **`getByLabelText`** — improves a11y + tests simultaneously!
- ✅ Use **`findBy*`** cleanly for post-fetch async content.
- ✅ Mock network requests cleanly at boundary with **MSW**.
- ✅ Always use `userEvent.setup()` + `await` for realistic user interactions.

---

## Page 35 — External APIs & Layout Effect

*useSyncExternalStore, Tearing-Free Browser Listeners, D3/Chart.js & useLayoutEffect*

> [!TIP]
> Use useSyncExternalStore to subscribe cleanly to browser APIs (navigator.onLine, matchMedia, custom stores) with built-in SSR & Concurrent safety!

### 1. Subscribing Cleanly: useSyncExternalStore!

**Zero Tearing + SSR Server Snapshot Support Built In:**

```tsx
import { useSyncExternalStore } from 'react';

const subOnline = cb => {
  window.addEventListener('online', cb);
  window.addEventListener('offline', cb);
  return () => { window.removeEventListener('online', cb); window.removeEventListener('offline', cb); };
};
export function useOnlineStatus() {
  return useSyncExternalStore(subOnline, () => navigator.onLine, () => true);
}
```

### 2. Why 3rd Arg (Server Snapshot)?

- 3rd function `() => true` runs cleanly during **SSR** where `window` / `navigator` doesn't exist — preventing Hydration errors automatically!

### 3. useLayoutEffect vs useEffect Timing

```mermaid
flowchart LR
    N0["DOM Mutated — (Unpainted Yet)"] --> N1["useLayoutEffect() — Measure Height/Tooltip"]
    N1 --> N2["Browser Paints! — Zero Visual Flicker!"]
    N2 --> N3["useEffect() — Runs Async Later"]
```

**Prevent Tooltip Jump Before First Paint:**

```tsx
useLayoutEffect(() => {
  const { height } = tooltipRef.current.getBoundingClientRect();
  setPosY(targetY - height);
}, [targetY]);
```

### 4. Wrapping Imperative Maps / Charts

**Init + Strict Cleanup on Ref:**

```tsx
useEffect(() => {
  const chart = new Chart(canvasRef.current, cfg);
  return () => chart.destroy();
}, [cfg]);
```

### 5. Comparison: Effect vs LayoutEffect vs SyncStore

| Hook | Runs When? | Use For... |
|---|---|---|
| useEffect | AFTER browser paints screen cleanly | 99% of cases: Sockets, timers, analytics, Chart.js |
| useLayoutEffect | AFTER DOM commit, BEFORE paint (blocks frame!) | Measuring `getBoundingClientRect()` to place popovers/tooltips |
| useSyncExternalStore | Syncs external mutable store cleanly on render | External global state stores, `online`, `localStorage`, browser events |

### 6. Avoid Infinite Loop in getSnapshot

> [!NOTE]
> The `getSnapshot` callback in `useSyncExternalStore` MUST return cached identical objects (`===`) when data hasn't changed — never `JSON.parse(...)` creating fresh objects on every call!

### 7. Common External Integration Mistakes

- ❌ Initializing Leaflet/Chart.js in `useEffect` WITHOUT `.remove()`/`.destroy()` in cleanup -> StrictMode mounts 2 overlapping charts!
- ❌ Running `useLayoutEffect` during Next.js SSR triggers a React warning (`useEffect` or client guard needed).

### 8. Key Points

- ✅ Default to **`useEffect`**; use **`useLayoutEffect`** ONLY for DOM measurements before paint.
- ✅ Subscribe to non-React browser stores cleanly via **`useSyncExternalStore`**.
- ✅ Always return cached references from `getSnapshot`.
- ✅ Always `.destroy()` imperative 3rd-party canvas/map instances in cleanup.

---

## Page 36 — Debugging & DevTools

*React DevTools Inspector, Highlight Updates, Profiler Flamegraphs & Loop Diagnosis*

> [!TIP]
> Turn on 'Highlight updates when components render' in React DevTools settings — instantly exposes whole-tree re-renders flashing on keystrokes!

### 1. React DevTools Profiler Workflow

1. Open Chrome DevTools -> **Profiler** tab -> Enable **'Record why each component rendered'** in Gear icon.
2. Click Record -> perform the sluggish action (type or switch tab) -> Stop.
3. Inspect tallest **Yellow/Orange Commit Bars** in Flamegraph; hover gray vs colored boxes to see **exactly which hook/prop/parent forced the render**!

### 2. Components Tab Superpowers

- ✅ Live-edit `state`/`props` without recompiling.
- ✅ Jump directly from UI component to exact `.tsx` source line (`< >` icon)!
- ✅ Trigger `<Suspense>` fallback or `<ErrorBoundary>` states with 1 click!

### 3. Diagnosing the 4 Famous React Errors Immediately

| Error / Symptom | Root Cause | Instant Fix |
|---|---|---|
| Too many re-renders. React limits... | Called setState(x) directly inside component render body (not inside onClick/Effect)! | Move setter into onClick or useEffect! |
| Maximum update depth exceeded | useEffect updates state inside its own [dependency] (`setX(x + 1)` cleanly missing or new {}) | Stabilize deps (useMemo) or use updater `c => c + 1`! |
| Rendered fewer hooks than expected | Hook called conditionally after `if (...) return` or inside `for` loop | Move ALL hooks unconditionally above first return! |
| Each child in a list should have key | Missing or duplicate `key={item.id}` inside `.map()` | Use stable unique ID (on `<Fragment key={id}>` too!) |

### 4. Quickly Spotting Stale Closures

- Notice `setInterval` logging `count = 0` forever? You forgot `setCount(c => c + 1)` or omitted `[count]` from `useEffect` deps!

### 5. Why Did It Re-Render? Mini Log Helper

**Inspect Unstable Reference Props Quickly in Dev:**

```tsx
const prev = useRef(props);
useEffect(() => {
  Object.keys(props).forEach(k => {
    if (prev.current[k] !== props[k]) console.log('Changed prop:', k);
  });
  prev.current = props;
});
```

### 6. Network + Waterfall Audit Tab

- Check Chrome **Network** waterfall bars — staircase steps reveal child-triggered Effect fetch waterfalls cleanly!

### 7. Common Debugging Mistakes

- ❌ Profiling performance in **Dev Mode** with `<StrictMode>` double-renders active (ALWAYS benchmark **production build** `npm run preview`!).
- ❌ Blaming React when CSS / giant 5MB PNG images cause the real frame drop.

### 8. Key Points

- ✅ Enable **Record why rendered** inside React Profiler before optimizing.
- ✅ Always profile **production builds** (`vite preview`), never raw dev bundles.
- ✅ Let ESLint catch hook rules & missing dependencies automatically.
- ✅ Remember: Chrome Network waterfall finds API slowdowns faster than component tuning.

---

## Page 37 — Web Vitals & Perf

*LCP Hero Speed, CLS Zero Layout Shift, INP (<200ms) Responsiveness & Code Splitting*

> [!TIP]
> Never re-export 100 heavy icons/charts from a single barrel index.ts if bundlers struggle to tree-shake — import specific modules directly!

### 1. Core Web Vitals Targets for React Apps

| Vital | Target | React Root Cause & Fix |
|---|---|---|
| LCP (Load Paint) | < 2.5s | Fix huge JS bundles & fetch waterfalls; lazy-split routes; preload hero `<img fetchPriority='high'>` |
| INP (Interaction) | < 200ms | Wrap heavy tabs/filters in startTransition(); debounce searches; virtualize giant lists! |
| CLS (Visual Shift) | < 0.1 | Reserve exact aspect-ratio widths/heights on images & Skeleton loaders! |

### 2. Check Real Production Bundle Weight!

**Terminal — Inspect Bundle Visually:**

```bash
$ npx vite-bundle-visualizer
# Spots 500KB moment.js / lodash!
```

### 3. Instant Bundle Wins (Drop Dead Weight!)

- ✅ **Tree-Shakeable Imports:** Write `import { format } from 'date-fns'` or use native `Intl` instead of legacy `moment` (300KB!).
- ✅ **Route-Based Code Splitting:** `const Settings = lazy(() => import('./Settings'));` keeps landing bundle lean.
- ✅ **Modern Asset Formats:** Serve compressed **WebP / AVIF** + `loading="lazy"` on below-the-fold images.

### 4. Zero Layout Shift Skeleton

**Match Card Height Exactly:**

```tsx
<img src={url} width={320}
  height={180} alt={alt}
  loading="lazy" />
```

### 5. Avoiding Massive Barrel File Tax

- Importing `import { IconA } from '@/icons'` where `index.ts` exports 2,000 icons can force dev/test runners to parse all 2,000 files!

### 6. HTTP Long-Term Caching & Compression

- Bundlers emit hashed asset filenames (`assets/index-9a2f.js`). Serve `dist/assets/` with **`Cache-Control: public, max-age=31536000, immutable`**, and `index.html` with **`no-cache`**!

### 7. Lighthouse Audit Tip

> [!NOTE]
> Run Lighthouse inside Chrome **Incognito** mode on a **production build** so your browser extensions don't ruin timing scores cleanly!

### 8. Common Web Vitals Mistakes

- ❌ Putting `loading="lazy"` on the main above-the-fold **Hero Banner** (delays LCP intentionally!).
- ❌ Spinning full-page loading screens hiding layout instead of streaming fast partial HTML.

### 9. Key Points

- ✅ Audit production JS size regularly with `vite-bundle-visualizer`.
- ✅ Split routes & heavy modals with `React.lazy` + `<Suspense>`.
- ✅ Keep click handlers crisp (**INP < 200ms**) via `startTransition` & virtualization.
- ✅ Set explicit `width`/`height` & skeleton dimensions to lock **CLS < 0.1**.

---

## Page 38 — Auth, RBAC & Security

*HttpOnly Cookies vs Tokens, Role Guards, XSS Sinks, CSP & Safe URLs*

> [!TIP]
> Frontend RBAC (`<AdminOnly />`) is purely UX — an attacker can inspect JS bundles and send direct curl requests, so enforce EVERY permission check on your Server API!

### 1. Where to Store Auth Tokens Safely?

| Storage Method | XSS Risk? | CSRF Risk? | Security Verdict |
|---|---|---|---|
| HttpOnly; Secure; SameSite Cookie | Safe! (JS can't read) | Mitigated by SameSite=Lax | GOLD STANDARD for Web Apps! |
| In-Memory React State + Refresh Cookie | Safe on reload wipe | Needs SameSite cookie | Great for OAuth SPAs |
| localStorage.getItem('jwt') | ANY XSS steals token! | None | Avoid if handling high-value auth! |

### 2. Protected Auth + Role Guard

**Declarative UX Gate:**

```tsx
function RequireRole({ role, children }) {
  const { user, loading } = useAuth();
  if (loading) return <Spinner />;
  if (!user) return <Navigate to="/login" />;
  return user.role === role
    ? children : <Forbidden />;
}
```

### 3. XSS Traps Even in React!

**Sanitize HTML & Block 'javascript:' User Links!**

```tsx
import DOMPurify from 'dompurify';
// 1. NEVER use dangerouslySetInnerHTML without sanitizing:
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
// 2. Validate user links (blocks <a href="javascript:steal()">!):
const safeHref = /^https?:\/\//i.test(url) ? url : '#';
```

### 4. Never Leak Secrets in Vite / Next Client Env!

- ❌ Anything prefixed `VITE_` or `NEXT_PUBLIC_` compiles directly into public browser JS! Keep DB & Stripe keys server-only!

### 5. Clean Auth Logout & Cache Wipe!

**Wipe User Data Immediately on Sign-Out:**

```tsx
async function logout() {
  await apiPost('/logout');
  queryClient.clear(); // Deletes old user's cached API data!
  navigate('/login');
}
```

### 6. Automatic Token Refresh / 401 Handler

- Handle HTTP `401 Unauthorized` cleanly inside one shared `apiFetch()` wrapper (or Axios interceptor) that deduplicates token refresh OR redirects cleanly to `/login`!

### 7. Strict CSP Against XSS Scripts

- Deploy **Content-Security-Policy (`script-src 'self'`)** HTTP headers cleanly alongside React so injected inline scripts cannot execute even if a bug slips in.

### 8. Common Auth Mistakes

- ❌ Hiding `<DeleteButton />` on frontend without verifying `user.role === 'admin'` on the backend controller.
- ❌ Forgetting `queryClient.clear()` on logout (next user on shared PC briefly flashes prior user's cached profile!).

### 9. Key Points

- ✅ Prefer **`HttpOnly; Secure; SameSite`** cookies for browser auth.
- ✅ Always verify user permissions on the **backend API**, not just React UI.
- ✅ Sanitize any `dangerouslySetInnerHTML` with **DOMPurify** & validate `https://` links.
- ✅ Clear `queryClient.clear()` & stores cleanly on logout.

---

## Page 39 — Real-Time & Optimistic UI

*WebSocket Effect Lifecycle, Live Query Cache Sync, SSE Streaming & useOptimistic*

> [!TIP]
> Pair WebSocket listeners with TanStack Query's queryClient.setQueryData() or invalidateQueries() so real-time updates merge into one single cache!

### 1. WebSocket Connection Hook With Clean Teardown

**Connect on Mount, Merge Events Into Cache & Close on Unmount:**

```tsx
useEffect(() => {
  const ws = new WebSocket(`wss://api.app/rooms/${roomId}`);
  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    queryClient.setQueryData(['chat', roomId], old => [...(old ?? []), msg]);
  };
  return () => ws.close(); // Crucial cleanup!
}, [roomId, queryClient]);
```

### 2. WebSocket vs SSE (AI Streaming)

| Tech | Direction | Pick For |
|---|---|---|
| WebSocket | 2-Way Full Duplex | Chat, Multiplayer, Live Docs |
| SSE / fetch Stream | Server -> Client | AI token stream, Feeds, Alerts |

### 3. Instant Optimistic Chat / Like UX (React 19 useOptimistic!)

**Display Sent Message Immediately at 0ms — Rolls Back Cleanly on Error:**

```tsx
function Thread({ messages, sendMessage }) {
  const [optMsgs, addOptMsg] = useOptimistic(
    messages,
    (state, newText) => [...state, { id: 'tmp', text: newText, sending: true }]
  );
  async function formAction(fd) {
    const text = fd.get('text');
    addOptMsg(text);            // Instant UI append!
    await sendMessage(text);    // Once awaited, switches seamlessly to real saved list!
  }
}
```

### 4. Streaming LLM / SSE Tokens Cleanly

**Read Chunks via ReadableStream:**

```tsx
const rdr = res.body.getReader();
const dec = new TextDecoder();
while (true) {
  const { value, done } = await rdr.read();
  if (done) break;
  setAns(s => s + dec.decode(value));
}
```

### 5. Don't Reconnect Socket on Every Render!

- ✅ Keep WebSocket dependencies minimal (`[roomId]`) — avoid putting non-memoized callbacks inside `[deps]` or use a `useRef` handler wrapper!

### 6. Exponential Backoff on Disconnects

- If WebSocket closes unexpectedly, retry at `1s -> 2s -> 4s -> 8s` (capped at `30s`) with jitter so 10k users don't DDoS your server at the same millisecond!

### 7. Pause Background Streams on Hidden Tab

- Check `document.visibilityState` (TanStack Query's default `refetchInterval` pauses automatically when tab is hidden!).

### 8. Common Real-Time Mistakes

- ❌ Forgetting `ws.close()` in `useEffect` cleanup -> StrictMode & room switches leave duplicate ghost sockets receiving double messages!
- ❌ Rebuilding `messages` state separately from API cache causing duplicate messages.

### 9. Key Points

- ✅ Always return `() => ws.close()` inside WebSocket `useEffect` setups.
- ✅ Feed live socket events cleanly into **TanStack Query** (`setQueryData`).
- ✅ Use **`EventSource` (SSE)** or streaming `fetch` for AI chat responses.
- ✅ Give instant 0ms feedback via React 19 **`useOptimistic`**.

---

## Page 40 — i18n, RTL & Localization

*react-i18next Keys, Pluralization Rules, RTL Logical CSS & Intl Browser APIs*

> [!TIP]
> Use Tailwind CSS logical classes (ps-4, ms-2, text-start) instead of left/right (pl-4, ml-2) so Arabic/Hebrew RTL layouts flip automatically!

### 1. Clean Translation Keys & Plurals (react-i18next)

**Locale-Aware Text, Variables & Automatic Plural Selection:**

```tsx
import { useTranslation } from 'react-i18next';

function CartBadge({ count }) {
  const { t, i18n } = useTranslation();
  return (
    <div>
      <span>{t('cart.items', { count })}</span> {/* 1 item vs 3 items cleanly! */}
      <button onClick={() => i18n.changeLanguage('es')}>ES</button>
    </div>
  );
}
```

### 2. Locale Dictionary Example

**en.json Plural Keys:**

```json
{
  "cart": {
    "items_one": "{{count}} item",
    "items_other": "{{count}} items"
  }
}
```

### 3. Built-In Zero-Bundle Formatting (Intl APIs)

**Format Prices, Dates & Lists Respecting Active User Locale:**

```tsx
const { i18n } = useTranslation();
const price = new Intl.NumberFormat(i18n.language, {
  style: 'currency', currency: 'EUR',
}).format(49.9);
const dateStr = new Intl.DateTimeFormat(i18n.language, { dateStyle: 'medium' }).format(d);
```

### 4. RTL (Right-to-Left) CSS Logical Classes!

| Physical (Avoid) | Logical RTL-Ready! |
|---|---|
| ml-4 / pl-4 | ms-4 / ps-4 (Start) |
| mr-4 / pr-4 | me-4 / pe-4 (End) |
| text-left | text-start |

### 5. Dynamic dir='rtl' Sync on Document

**Set Root Language Attributes:**

```tsx
useEffect(() => {
  document.documentElement.lang = lang;
  document.documentElement.dir = isRtl ? 'rtl' : 'ltr';
}, [lang, isRtl]);
```

### 6. Lazy-Load Only Active Locale JSON!

- ✅ Bundle **ONLY** the fallback English locale upfront (`<Suspense>`) and lazy-fetch Japanese/Spanish/Arabic translation JSONs on demand — saves 100s of KB!

### 7. Never Concatenate Partial Strings!

> [!NOTE]
> Grammar order changes across languages (`You deleted 3 files`). Pass named interpolation slots (`t('deleted', { count })`) instead of `t('youDeleted') + count + t('files')`!

### 8. Common i18n Mistakes

- ❌ Hardcoding `count === 1 ? 'item' : 'items'` (breaks Polish/Arabic 3–6 plural forms handled by `Intl.PluralRules`!).
- ❌ Rendering browser local date directly in SSR HTML without timezone cookie / client mount.

### 9. Key Points

- ✅ Extract UI text early via `useTranslation()` + full-sentence keys.
- ✅ Lean on browser `Intl.NumberFormat` & `Intl.DateTimeFormat` natively.
- ✅ Build RTL-ready UIs automatically with logical **`ms-*`/`ps-*`/`text-start`**.
- ✅ Lazy-load additional locale JSON files instead of bundling all 20 languages.

---

## Page 41 — Scalable Folder Structure

*Feature-Based Colocation vs Type Folders, Shared Primitives & Clean Dependency Rules*

> [!TIP]
> Organize growing React apps by FEATURE (features/orders/, features/auth/) — NOT giant technical folders with 80 unrelated files inside components/!

### 1. Feature-Based Folder Architecture (Scales 10x Cleaner!)

**Co-Locate Related Components, Hooks, API Calls & Tests Inside Features:**

```bash
src/
  app/                 # App shell, global providers & Router routes
  components/ui/       # Reusable design-system atoms (Button, Modal, Card)
  lib/                 # Configured global utils (apiFetch, cn, queryClient)
  features/
    auth/              # AuthForm.tsx, useAuth.ts, authApi.ts, auth.test.tsx
    checkout/          # CartDrawer.tsx, cartStore.ts, couponSchema.ts
    orders/            # OrderTable.tsx, useOrders.ts, OrderStatus.tsx
```

### 2. Why Type-Folders Break Down!

- ❌ `src/components/`, `src/hooks/`, `src/services/` with 80 files each forces hunting across 5 directories to delete 1 feature!

### 3. Unidirectional Feature Dependency Flow!

```mermaid
flowchart LR
    N0["src/components/ui — Pure Shared Atoms"] --> N1["src/features/* — Independent Domains"]
    N1 --> N2["src/app/Routes — Composes Features"]
```

- ✅ **Clean Rule:** Features may import `components/ui` & `lib`, while **`app/` composes Features** — avoid cross-importing sideways between `features/cart <-> features/orders`!

### 4. Split Thin Components From Logic

- Keep pure formatting/pricing math in plain `.ts` files -> super fast 1ms unit tests without DOM rendering!

### 5. Keep Files Focused (~150–250 Lines Max)

- ✅ When a form or page grows >250 lines, extract coherent **subcomponents** & a dedicated **`useFeature()` hook**.

### 6. Consistent Path Aliases (@/)

**Drop '../../../..' Imports:**

```json
{
  "compilerOptions": {
    "paths": { "@/*": ["./src/*"] }
  }
}
```

### 7. Start Simple for Small Apps!

> [!NOTE]
> For tiny 3-page apps, flat `components/` + `hooks/` is totally fine — refactor into `features/` cleanly once files exceed ~15–20!

### 8. Co-Locate Tests Right Beside Source!

- Put `CartDrawer.test.tsx` right next to `CartDrawer.tsx` — makes missing tests obvious and refactors painless!

### 9. Common Structure Mistakes

- ❌ Circular imports (`Cart` imports `Order` imports `Cart`) causing subtle `undefined` crashes.
- ❌ Creating `utils.js` 1,000-line dumping grounds instead of scoped helpers (`formatDate.ts`).

### 10. Key Points

- ✅ Group components, hooks, schemas & tests by **business feature**.
- ✅ Keep shared UI primitives (`Button`, `Input`) pure inside `components/ui/`.
- ✅ Keep business calculations in pure `.ts` modules outside JSX.
- ✅ Enforce `@/*` clean path aliases & avoid circular imports.

---

## Page 42 — Gotchas & Mastery

*Top 10 Famous React Bugs Quick-Fix + React 19 Readiness & Production Mastery Checklist*

> [!TIP]
> Keep components pure, state flat & minimal, Effects solely for external sync, and let keys/TanStack Query eliminate stale bugs cleanly!

### 1. Top 10 Most Common React Bugs & Instant Fixes

| Buggy React Pattern | What Breaks in Production | Clean Production Fix |
|---|---|---|
| {items.length && `<List />`} | Prints literal '0' when items array is empty! | {items.length > 0 && `<List />`} (strict boolean!) |
| key={index} on editable/sortable list | Inputs/checkboxes jump onto wrong items! | Use stable DB ID: key={item.id} |
| items.push(x); setItems(items); | UI never updates! (Same array ref passes Object.is) | setItems(prev => [...prev, x]) |
| `<button onClick={save(id)}>` | Fires IMMEDIATELY on render -> infinite loop! | `<button onClick={() =>` save(id)}> |
| useEffect(() => setFull(a + b), [a, b]) | Double render + flash of stale text! | Derive directly in render: const full = `${a} ${b}`; |
| setCount(count + 1) called twice | Increments by 1 instead of 2 (snapshot trap!) | Pass updater function: setCount(c => c + 1) |
| Function Child() nested in Parent() | Destroys Child state & input focus every keystroke! | Define Child() cleanly at module top level! |
| useState(...) called AFTER if (!ok) return | Crashes React with 'Rendered fewer hooks'! | Place ALL hooks unconditionally at top of function! |
| useEffect fetch WITHOUT AbortController | Slow old network query overwrites newer click! | Return () => ctrl.abort() cleanly (or useQuery!) |
| Global Context value={{ a, b }} inline | Re-renders entire app tree on every parent render! | Memoize with useMemo / split State vs Dispatch! |

### 2. Modern React 19 Production Stack

- **TypeScript + Vite:** (or Next.js App Router)
- **Tailwind CSS v4:** + Radix / shadcn UI
- **TanStack Query:** Server Data Cache
- **React Hook Form:** + Zod Schemas
- **Zustand / URL:** Shared Client State
- **Vitest + RTL + MSW:** + Playwright E2E

### 3. React 19 Feature Watch

- ✅ `ref` direct prop + `<Ctx value>`, no `forwardRef`.
- ✅ `useActionState`, `useFormStatus`, `useOptimistic`.
- ✅ `use(promise / ctx)` + **React Compiler**.

### 4. State & Hooks Mastery

- ✅ Minimal derived state; `key={id}` resets.
- ✅ Effects ONLY for external sync + cleanups.
- ✅ `useTransition` for smooth non-blocking filters.

### 5. Security & Perf Mastery

- ✅ XSS (`DOMPurify`), `HttpOnly` auth cookies & Server checks.
- ✅ Lazy routes, `createPortal` modals & Profiler checks.
- ✅ Accessible `useId()`, semantic `<button>` & Radix UI.

### 6. Final React Mindset

> [!NOTE]
> **UI = fn(state):** Push state down, compose via `children`, keep server state in TanStack Query/RSC, and test behavior like a real user!

---
