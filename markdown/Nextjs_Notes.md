# Next.js Notes - Expanded Edition

> **Next.js 15 App Router, Server Components, Caching, Server Actions, Auth & Deployment**  
> Source PDF: [`Nextjs_Notes_Expanded.pdf`](../Nextjs_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Next.js 15, App Router, RSC, Server Actions, SSR, SSG, ISR, Caching, Middleware, Vercel

## Table of Contents

- [Page 1 — What Is Next.js & App Router](#page-1--what-is-nextjs--app-router)
- [Page 2 — Setup, Config & Structure](#page-2--setup-config--structure)
- [Page 3 — App Router File Conventions](#page-3--app-router-file-conventions)
- [Page 4 — Dynamic Routes & Async Params](#page-4--dynamic-routes--async-params)
- [Page 5 — Navigation & Prefetching](#page-5--navigation--prefetching)
- [Page 6 — Rendering Strategies Overview](#page-6--rendering-strategies-overview)
- [Page 7 — React Server Components (RSC)](#page-7--react-server-components-rsc)
- [Page 8 — Client Components & Slots](#page-8--client-components--slots)
- [Page 9 — Fonts & Styling (`next/font`)](#page-9--fonts--styling-nextfont)
- [Page 10 — Image Perf (`next/image`)](#page-10--image-perf-nextimage)
- [Page 11 — Metadata API, SEO & Sitemaps](#page-11--metadata-api-seo--sitemaps)
- [Page 12 — Streaming & `<Suspense>`](#page-12--streaming--suspense)
- [Page 13 — Errors, `error.tsx` & `notFound`](#page-13--errors-errortsx--notfound)
- [Page 14 — Parallel & Intercepting Routes](#page-14--parallel--intercepting-routes)
- [Page 15 — Route Handlers (`route.ts`)](#page-15--route-handlers-routets)
- [Page 16 — Server Actions (`'use server'`)](#page-16--server-actions-use-server)
- [Page 17 — React 19 Forms & Optimistic UI](#page-17--react-19-forms--optimistic-ui)
- [Page 18 — Next.js 15 Caching Architecture](#page-18--nextjs-15-caching-architecture)
- [Page 19 — Revalidation & `React.cache`](#page-19--revalidation--reactcache)
- [Page 20 — Cookies, Headers & Dynamic APIs](#page-20--cookies-headers--dynamic-apis)
- [Page 21 — Middleware (`middleware.ts`)](#page-21--middleware-middlewarets)
- [Page 22 — Data Fetching & Waterfalls](#page-22--data-fetching--waterfalls)
- [Page 23 — Databases & ORM Pooling](#page-23--databases--orm-pooling)
- [Page 24 — Security & Data Access Layer](#page-24--security--data-access-layer)
- [Page 25 — Authentication & Session Flows](#page-25--authentication--session-flows)
- [Page 26 — Environment Variables & Secrets](#page-26--environment-variables--secrets)
- [Page 27 — i18n, Redirects & Rewrites](#page-27--i18n-redirects--rewrites)
- [Page 28 — Validation & File Uploads](#page-28--validation--file-uploads)
- [Page 29 — Performance & Bundle Tuning](#page-29--performance--bundle-tuning)
- [Page 30 — Testing (Vitest + Playwright)](#page-30--testing-vitest--playwright)
- [Page 31 — Observability & `instrumentation`](#page-31--observability--instrumentation)
- [Page 32 — Deployment & `standalone` Mode](#page-32--deployment--standalone-mode)
- [Page 33 — Production Next.js Dockerfile](#page-33--production-nextjs-dockerfile)
- [Page 34 — Scaling Cache Across Pods](#page-34--scaling-cache-across-pods)
- [Page 35 — Node.js vs Edge Runtime](#page-35--nodejs-vs-edge-runtime)
- [Page 36 — Static Export & Background Work](#page-36--static-export--background-work)
- [Page 37 — Fixing Hydration Mismatches](#page-37--fixing-hydration-mismatches)
- [Page 38 — Next 14 -> 15 Upgrade Guide](#page-38--next-14---15-upgrade-guide)
- [Page 39 — Clean Next.js Architecture](#page-39--clean-nextjs-architecture)
- [Page 40 — Rendering & Caching Cheat Sheet](#page-40--rendering--caching-cheat-sheet)
- [Page 41 — Top 10 Next.js Mistakes & Traps](#page-41--top-10-nextjs-mistakes--traps)
- [Page 42 — Next.js Production Mastery](#page-42--nextjs-production-mastery)

---

## Page 1 — What Is Next.js & App Router

*Full-Stack React Framework: Server Components, Hybrid Rendering, Actions & Routing*

### 1. Why Next.js Exists Beyond Plain React

- Plain React (Vite CSR) ships an **empty HTML shell + huge JS bundle**, delaying FCP & hurting dynamic SEO.
- Next.js wraps React 19 with **Server Components (RSC)**, file-based routing, streaming SSR, image optimization, and full-stack **Route Handlers / Server Actions**!
- Runs dev builds blazingly fast via **Turbopack** (`next dev --turbopack`, stable in Next.js 15).

### 2. Plain React SPA vs Next.js 15 App Router

| Capability | Plain React CSR | Next.js 15 App Router |
|---|---|---|
| First Paint / SEO | Empty HTML until JS loads | Immediate Server HTML |
| Data Fetching | Client `useEffect` waterfalls | Async Server Components |
| Client JS Size | Ships all libs + formatters | Zero JS for Server Comps! |
| Backend Logic | Requires separate API server | Route Handlers + Actions |
| Asset Perf | Manual img sizing & fonts | `next/image` & `next/font` |

### 3. How App Router Executes Every Request

```mermaid
flowchart LR
    N0["Incoming URL — Browser Request"] --> N1["middleware.ts — Edge Guard / Rewrite"]
    N1 --> N2["Server Components — DB + Secrets on Server"]
    N2 --> N3["Stream HTML + RSC — Hydrate Client Leaves"]
```

> [!NOTE]
> **Mental Shift:** Next.js 15 treats **Server by default** — every file in `app/` executes strictly on the server unless marked with `'use client'`!

### 4. Core Superpowers Built-In

- **React 19 RSC:** Zero Bundle Overhead
- **Streaming UI:** Suspense Fallbacks
- **Server Actions:** Type-Safe Mutations
- **Metadata API:** Dynamic OG & Sitemaps
- **Turbopack:** Fast HMR Dev Server
- **Standalone Build:** Docker & Serverless

### 5. Two Routers: `app/` vs Legacy `pages/`

- ✅ **Use `app/` (App Router)** for all new Next.js 13/14/15 apps — nested layouts, RSC, Streaming & Server Actions.
- ✅ **Legacy `pages/`:** Still supported for older apps (`getServerSideProps`); don't mix unless migrating incrementally.

### 6. Key Takeaways

- ✅ Next.js unifies **React frontend + backend BFF** cleanly in one TypeScript codebase.
- ✅ Render on the **server first**, ship tiny interactive `'use client'` islands only where needed.
- ✅ Supports **Static (SSG), Dynamic (SSR), ISR & Streaming** route by route in one app!

---

## Page 2 — Setup, Config & Structure

*`create-next-app`, `next.config.ts`, TypeScript Setup & Clean `src/` Organization*

### 1. Scaffolding a Modern Next.js 15 Project

**Terminal — CLI Setup With TypeScript, Tailwind & Turbopack:**

```bash
$ npx create-next-app@latest my-app
$ cd my-app
$ npm run dev   # uses --turbopack automatically
$ npm run build # typecheck + lint + prod bundle
```

- Uses `tsconfig.json` `@/*` path aliases (`import { db } from '@/lib/db'`) out of the box.

### 2. Idiomatic Folder Structure (`src/` Layout)

**Clean App + Domain Feature Separation:**

```bash
src/
  app/             # ONLY routing, layouts, API routes!
    layout.tsx     # Root <html> & <body> wrapper
    page.tsx       # Home route "/"
    api/health/route.ts
  components/      # Shared UI (buttons, nav)
  lib/             # dal.ts, db.ts, auth.ts, actions/
next.config.ts     # TypeScript native in Next 15!
```

### 3. TypeScript `next.config.ts` (New in Next 15!)

**next.config.ts With Type Autocomplete:**

```typescript
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [{ protocol: 'https', hostname: 'cdn.example.com' }],
  },
  // output: 'standalone', // for Docker!
};
export default nextConfig;
```

### 4. Colocation & Ignored Folders in `app/`

- ✅ Inside `app/`, ONLY special filenames (`page.tsx`, `route.ts`, etc.) create URLs — helpers/components colocated beside pages stay **100% private**!
- ✅ Prefix folders with `_` (`app/orders/_components/`) to guarantee Next.js NEVER treats them as route segments.

### 5. Key Takeaways

- ✅ Keep `app/` focused on **routing & boundaries**, keeping business logic inside `src/lib/` or `src/features/`.
- ✅ Never disable ESLint/TS checks (`ignoreBuildErrors: true`) in `next.config.ts` — fix type bugs before deploying!

---

## Page 3 — App Router File Conventions

*Special Files (`page`, `layout`, `loading`, `error`), Nested Wrapping & Route Groups*

### 1. Reserved App Router File Hierarchy

```mermaid
flowchart TB
    L0["layout.tsx (Persistent Shell Across Children)"]
    L0 --> L1["error.tsx (React ErrorBoundary 'use client')"]
    L1 --> L2["loading.tsx (<Suspense> Automatic Fallback)"]
    L2 --> L3["not-found.tsx (404 Boundary)"]
    L3 --> L4["page.tsx (Actual Unique Route UI)"]
```

> [!NOTE]
> Next.js wraps every route folder automatically into nested React `<Layout><ErrorBoundary><Suspense><Page/></Suspense></ErrorBoundary></Layout>`!

### 2. Quick Reference of Special Files

| File | Role |
|---|---|
| `layout.tsx` | Shared UI preserved across route changes |
| `template.tsx` | Re-mounts fresh state on every nav |
| `page.tsx` | Makes route publicly URL-addressable |
| `loading.tsx` | Instant fallback while `page` awaits data |
| `error.tsx` | Recovers segment errors cleanly (`use client`) |
| `route.ts` | HTTP API endpoint (`GET`, `POST` — no `page.tsx`!) |

### 3. Route Groups `(folder)` & Clean Organization

**Parentheses Organize Layouts Without Polluting URLs:**

```bash
app/
  (marketing)/
    layout.tsx       # Public Navbar + Footer
    about/page.tsx   # URL -> /about (NOT /marketing!)
  (dashboard)/
    layout.tsx       # Auth Sidebar Shell
    billing/page.tsx # URL -> /billing
```

### 4. Rule: Root Layout Requirements

- ✅ `app/layout.tsx` MUST render `<html>` and `<body>` tags (unless using multiple root layouts inside route groups).
- ✅ Layouts NEVER re-render on sibling child navigation — don't rely on layout `useEffect` firing per page nav!

- ❌ Never put `page.tsx` and `route.ts` in the **same folder** — URL ownership conflicts!

---

## Page 4 — Dynamic Routes & Async Params

*Next.js 15 Promise `params`/`searchParams`, Catch-All Slugs & `generateStaticParams`*

### 1. Dynamic & Catch-All Segment Patterns

| Folder Pattern | Matches URL | `params` Object |
|---|---|---|
| `blog/[slug]` | `/blog/hello` | `{ slug: 'hello' }` |
| `docs/[...slug]` | `/docs/a/b` (1+) | `{ slug: ['a', 'b'] }` |
| `shop/[[...slug]]` | `/shop` or `/shop/x` | `{ slug?: string[] }` |

> [!NOTE]
> **NEXT.JS 15 BREAKING CHANGE:** `params` and `searchParams` are now **Promises**! Synchronous `params.slug` throws/warns — ALWAYS **`await params`**!

### 2. Next.js 15 Async Server Page Example

**app/blog/[slug]/page.tsx (Type-Safe Promise Params):**

```typescript
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ tab?: string }>;
};

export default async function BlogPost({ params, searchParams }: Props) {
  const { slug } = await params;
  const { tab = 'all' } = await searchParams;
  return <Article slug={slug} tab={tab} />;
}
```

### 3. Pre-Rendering Known Slugs (`generateStaticParams`)

**Generate Fast Static HTML at Build Time:**

```typescript
export async function generateStaticParams() {
  const posts = await db.select({ slug: postsTbl.slug }).from(postsTbl);
  return posts.map((p) => ({ slug: p.slug }));
}
// Requests for unlisted slugs auto-render dynamically on first hit!
```

### 4. Watch Out: `searchParams` Opts Into Dynamic!

- Reading `await searchParams` in a Server Component switches that route to **Dynamic SSR** at request time (cannot be purely static).
- In `'use client'` children, unwrap promises smoothly with React 19 `use(params)` or read `useSearchParams()` inside a `<Suspense>` boundary!

---

## Page 5 — Navigation & Prefetching

*`next/link` Soft Transitions, `usePathname`/`useRouter`, Scroll & Server `redirect()`*

### 1. Declarative `<Link>` & Prefetch Behavior

**Client-Side Soft Transitions Without Full Page Reload:**

```tsx
import Link from 'next/link';

<Link href="/pricing">Pricing</Link>
<Link href={`/users/${id}`} prefetch={false}>User</Link>
// Viewport visible <Link> tags prefetch RSC payload in prod!
```

- Static routes prefetch fully; dynamic routes prefetch up to the nearest `loading.tsx` boundary!

### 2. Programmatic Hooks (Client Components Only!)

**'use client' Active State & Imperative Nav:**

```tsx
'use client';
import { usePathname, useRouter } from 'next/navigation';

const pathname = usePathname();
const router = useRouter();
// router.push('/dashboard');
// router.refresh(); // re-runs Server Components without losing state!
```

### 3. Server `redirect()` & The `try/catch` Trap!

**Call redirect() OUTSIDE try/catch Blocks:**

```typescript
import { redirect } from 'next/navigation';

const session = await getSession();
if (!session) redirect('/login'); // throws NEXT_REDIRECT!
// NEVER wrap redirect() inside try { ... } catch!
```

> [!WARNING]
> **TRAP:** `redirect()` and `notFound()` work internally by throwing special Next control errors! If wrapped in `try/catch`, your `catch` swallows the redirect!

### 4. `useRouter` Import Trap + `router.refresh()`

- ❌ Import `useRouter` from **`next/navigation`** in App Router — NEVER `next/router` (legacy Pages Router throws runtime error)!

- ✅ Use `router.refresh()` when wanting Server Components to refetch updated DB state while keeping form/scroll state.

---

## Page 6 — Rendering Strategies Overview

*Static Build, Incremental ISR, Dynamic SSR, Streaming & Partial Prerendering (PPR)*

### 1. Choosing the Right Mode Per Route

| Mode | When HTML Built | Ideal Use Case |
|---|---|---|
| **Static (SSG)** | At `next build` once | Marketing, Docs, Blog |
| **ISR (Revalidated)** | Build + background refresh | Catalog, Prices, CMS |
| **Dynamic (SSR)** | Every incoming request | Dashboards, Auth Carts |
| **Streaming** | Shell instant + chunks stream | Slow DB/AI widgets |
| **CSR (`useEffect`)** | In browser JS only | Interactive canvas/charts |

### 2. Build Output Legend (`npm run build`)

**Terminal — Inspecting Exact Route Behavior Before Deploy:**

```bash
Route (app)               Size
○ /                       1.2 kB  (Static)
● /blog/[slug]            2.4 kB  (SSG prebuilt)
f /dashboard              3.8 kB  (Dynamic on demand)
```

- Check `next build` output! A surprise `f` means a layout accidentally read `cookies()` or `headers()`.

### 3. What Switches a Route From Static (`○`) -> Dynamic (`f`)?

- **await cookies():** Per-User Request
- **await headers():** Request Headers
- **await searchParams:** URL Query String
- **fetch({cache:'no-store'}):** Explicit Uncached
- **force-dynamic:** Route Segment Config
- **connection():** Opt-In Next 15 API

> [!NOTE]
> **Next.js 15 `connection()`:** Prefer `await connection()` over `unstable_noStore()` when you want dynamic rendering cleanly without reading cookies!

---

## Page 7 — React Server Components (RSC)

*Zero Client JS, Direct Backend Queries, Async Components & Serialization Rules*

> [!TIP]
> By default EVERY component in `app/` is a Server Component — keep DB queries, markdown parsing, and formatting libs on the server so users download 0 KB of them!

### 1. Async Server Component Calling Database Directly

**app/orders/page.tsx (Runs 100% on Server, Ships Zero DB JS):**

```tsx
import { db } from '@/lib/db';
import { format } from 'date-fns'; // stays on server!

export default async function OrdersPage() {
  const orders = await db.query.orders.findMany({ limit: 20 });
  return (
    <ul>{orders.map(o => <li key={o.id}>{format(o.createdAt, 'PP')}</li>)}</ul>
  );
}
```

### 2. Bundle Win!

- ✅ Heavy libs like `date-fns`, `marked`, or `shiki` used strictly in RSC add **0 KB** to the browser JS bundle!

### 3. What RSCs CAN Do vs CANNOT Do

| Action Inside Component | Server Component | Client Component |
|---|---|---|
| `async/await` component + direct SQL | Yes! | No (use props/fetch) |
| Access `process.env.SECRET_KEY` | Yes (safe) | Leaks if NEXT_PUBLIC_ |
| `useState` / `useEffect` / `onClick` | Forbidden! | Yes! |
| Browser `window` / `localStorage` | Does not exist | Yes (in effects) |

### 4. RSC Serialization Rule

- Props passed from Server -> Client MUST be JSON/React-serializable (no functions, class instances, or raw `Map`/`Set`!).

### 5. Warning: Don't Fetch Your Own `/api/...` From RSC!

- ❌ Never `fetch('https://mysite.com/api/orders')` inside a Server Component — you're already on the server! Call the shared DAL/DB helper directly.

### 6. Key Points

- ✅ Server by default = tiny client JS.
- ✅ Never pass unserializable functions across boundary.
- ✅ Query DB/DAL directly from RSCs.

---

## Page 8 — Client Components & Slots

*'use client' Boundary Semantics, Leaf Island Principle & Server-Inside-Client Slot Pattern*

> [!TIP]
> `'use client'` creates a module boundary — EVERY file imported inside a `'use client'` file automatically joins the client JS bundle too!

### 1. Interactive Client Leaf Component

**components/LikeBtn.tsx (Small Interactive Island):**

```tsx
'use client';
import { useState } from 'react';

export function LikeBtn({ initial }: { initial: number }) {
  const [count, setCount] = useState(initial);
  return <button onClick={() => setCount(c => c + 1)}>Likes: {count}</button>;
}
```

### 2. SSR Myth Busted!

- Wait: `'use client'` components STILL pre-render **initial HTML on the server**! They then hydrate on the browser.

### 3. Composition Trick: Server Component Inside Client Wrapper!

```mermaid
flowchart LR
    N0["Server Page (page.tsx) — Imports BOTH"] --> N1["Renders <Modal>... — (Client Shell)"]
    N1 --> N2["Passes <UserStats/> — As children Prop!"]
    N2 --> N3["Server Child Keeps — Zero Client JS!"]
```

**Avoid Making Heavy Children Client-Side By Passing `children`:**

```tsx
// Modal.tsx ('use client') accepts { children: React.ReactNode }
// Server Page renders BOTH cleanly:
<ClientModal>
  <HeavyServerDataPanel /> {/* stays Server Component! */}
</ClientModal>
```

### 4. Don't Put At Root!

- ❌ Putting `'use client'` inside `app/layout.tsx` forces your ENTIRE app into the client bundle!

### 5. Third-Party Context Providers

- Wrap Redux/Query/Theme providers inside a tiny `'use client'` `<Providers>{children}</Providers>` wrapper used in root `layout.tsx` cleanly.

### 6. Keep Server Imports Isolated

- Only import `db.ts` into server files — installing `import 'server-only'` guarantees a build error if accidentally imported into `'use client'`!

### 7. Key Points

- ✅ Push `'use client'` to leaf UI controls.
- ✅ Wrap Context Providers via `{children}` slot.
- ✅ Server children inside Client wrappers stay zero-JS.

---

## Page 9 — Fonts & Styling (`next/font`)

*Zero-CLS Self-Hosted Google/Local Fonts, Tailwind CSS & CSS Modules in RSC*

> [!TIP]
> `next/font/google` downloads fonts ONCE at build time and self-hosts them locally — zero external Google runtime requests & zero layout shift (CLS = 0)!

### 1. Self-Hosted Google Font With CSS Variable

**app/layout.tsx (Zero Layout Shift Font Setup):**

```tsx
import { Inter, JetBrains_Mono } from 'next/font/google';

const inter = Inter({ subsets: ['latin'], variable: '--font-sans' });
const mono  = JetBrains_Mono({ subsets: ['latin'], variable: '--font-mono' });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html className={`${inter.variable} ${mono.variable}`}><body>{children}</body></html>;
}
```

### 2. Why Not `<link>` CDN?

- ✅ Avoids slow TLS handshakes to Google CDN, improves privacy (GDPR), and computes exact fallback metrics automatically.

### 3. Styling Options Compatible With Server Components

| Approach | Works in RSC? | Runtime JS Cost |
|---|---|---|
| Tailwind CSS | Yes (Zero-Config) | 0 KB (Static CSS!) |
| CSS Modules (`foo.module.css`) | Yes | 0 KB (Scoped CSS) |
| Panda CSS / Vanilla Extract | Yes (Build-Time) | 0 KB |
| styled-components / Emotion | 'use client' Only! | Ships runtime + flickers |

### 4. Avoid Runtime CSS-in-JS

- Prefer **Tailwind or CSS Modules** for new Next.js 15 apps — zero hydration mismatch & smaller bundles.

### 5. Local Custom Fonts (`next/font/local`)

**Ship Self-Hosted `.woff2` Files Inside repo:**

```typescript
import localFont from 'next/font/local';
const brand = localFont({ src: './BrandSans.woff2', display: 'swap' });
```

### 6. Key Points

- ✅ Never load fonts with raw CDN `<link>` tags.
- ✅ Expose CSS variables for Tailwind typography.
- ✅ Use Tailwind/CSS Modules cleanly in RSC.

---

## Page 10 — Image Perf (`next/image`)

*AVIF/WebP Conversion, Preventing CLS, `sizes` Attributes, `priority` LCP & `remotePatterns`*

> [!TIP]
> Always add `priority` to your above-the-fold hero/LCP `<Image>` AND ALWAYS provide `sizes` when using `fill` — otherwise mobile phones download desktop 4K images!

### 1. Fixed vs Responsive `fill` Images

**Static Import (Auto Size) vs Remote Fill Container:**

```tsx
import Image from 'next/image';
import heroImg from './hero.png'; // width/height inferred!

<Image src={heroImg} alt="Hero" priority placeholder="blur" />

// Responsive card container MUST be position: relative:
<div className="relative h-64 w-full">
  <Image src={item.url} alt={item.name} fill
    sizes="(max-width: 768px) 100vw, 33vw" className="object-cover" />
</div>
```

### 2. What `next/image` Does

- ✅ Auto-resizes srcset per device.
- ✅ Serves tiny WebP/AVIF.
- ✅ Lazy-loads offscreen images.

### 3. Security: Whitelisting External Domains (`remotePatterns`)

**next.config.ts (Blocks SSRF Open-Proxy Abuse!):**

```typescript
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 'images.unsplash.com' },
    { protocol: 'https', hostname: '*.r2.dev', pathname: '/avatars/**' },
  ],
},
```

### 4. External SVG Guard

- ❌ `next/image` blocks external SVGs by default for XSS safety (`dangerouslyAllowSVG` only if trusted/sanitized).

### 5. Container Dependency Note (`sharp`)

- Next.js 15 bundles **`sharp`** cleanly for fast native WebP/AVIF resizing in production Node/Docker deployments.

### 6. Key Points

- ✅ Add `priority` ONLY on above-the-fold LCP.
- ✅ Always specify `sizes` with `fill`.
- ✅ Lock `remotePatterns` tightly.

---

## Page 11 — Metadata API, SEO & Sitemaps

*Static `metadata`, Dynamic `generateMetadata`, `sitemap.ts`, `robots.ts` & OG Images*

> [!TIP]
> Next.js automatically deduplicates identical `fetch` / `React.cache` calls shared between `generateMetadata()` and your `page.tsx` in the same request!

### 1. Title Templates & Dynamic Per-Page SEO

**Root Template + Dynamic Child Metadata:**

```typescript
// app/layout.tsx:
export const metadata: Metadata = {
  metadataBase: new URL('https://acme.com'),
  title: { default: 'Acme', template: '%s | Acme' },
};
// app/blog/[slug]/page.tsx:
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await getCachedPost(slug); // shared w/ Page!
  return { title: post.title, description: post.summary };
}
```

### 2. Avoid Duplicate Queries

- ✅ Wrap DB lookups with `React.cache(getPost)` so `generateMetadata` + `Page` query the DB **only once**!

### 3. File-Based `sitemap.ts` & `robots.ts`

**app/sitemap.ts (Auto-Served at `/sitemap.xml`!):**

```typescript
import type { MetadataRoute } from 'next';
export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPosts();
  return posts.map(p => ({ url: `https://acme.com/blog/${p.slug}`, lastModified: p.updatedAt }));
}
```

### 4. Dynamic OG Images

- Drop `opengraph-image.tsx` using `ImageResponse` (from `next/og`) to generate crisp social cards via JSX + Flexbox!

### 5. Metadata Streaming (Next.js 15.2+)

- Always set **`metadataBase`** in root layout so relative OG paths (`/og.png`) resolve cleanly without build warnings!

### 6. Key Points

- ✅ Set `metadataBase` in root layout.
- ✅ Deduplicate DB calls with `React.cache`.
- ✅ Ship `sitemap.ts` & `robots.ts` natively.

---

## Page 12 — Streaming & `<Suspense>`

*Eliminating Slow Data Waterfalls With Incremental HTML Chunks & Partial Skeletons*

> [!TIP]
> `loading.tsx` blocks the entire page on its slowest query — prefer rendering the fast header immediately and wrapping slow panels individually in `<Suspense>`!

### 1. Waterfall vs Parallel Streaming Architecture

```mermaid
flowchart LR
    N0["Send Instant Shell — Header + Nav + Title"] --> N1["<Suspense> Card A — Fast 40ms Stream"]
    N1 --> N2["<Suspense> Chart B — Slow 600ms Stream"]
    N2 --> N3["Browser Receives — Smooth Gradual Paint!"]
```

**app/dashboard/page.tsx (Unblocked Shell + Slow Streamed Widgets):**

```tsx
export default function Dashboard() {
  return (
    <main>
      <h1>Revenue Overview</h1> {/* instant TTFB! */}
      <Suspense fallback={<MetricsSkel />}><RevenueCards /></Suspense>
      <Suspense fallback={<FeedSkel />}><AuditFeed /></Suspense>
    </main>
  );
}
```

### 2. SearchParams Pitfall

- Any Client Component calling `useSearchParams()` MUST be wrapped in `<Suspense>`, or `next build` fails static rendering!

### 3. Wait: Do Queries Wait On Each Other Inside One Component?

**Use `Promise.all` When One Panel Needs 2 Independent Reads:**

```typescript
// BAD (sequential 200ms + 200ms = 400ms!):
// const u = await getUser(); const p = await getPlans();

// GOOD (parallel 200ms total!):
const [user, plans] = await Promise.all([getUser(), getPlans()]);
```

### 4. Avoid Excessive Skeletons

- Group fast related cards into one boundary so the UI doesn't flash 12 tiny spinners at once.

### 5. Key Points

- ✅ Use `loading.tsx` for route-level skeletons; use **explicit `<Suspense>`** around slow async Server Components to unblock the page shell.
- ✅ Fire independent `await` queries in parallel with `Promise.all` (or `Promise.allSettled` when one failure shouldn't crash siblings).

---

## Page 13 — Errors, `error.tsx` & `notFound`

*Granular Recovery Boundaries, Digest Hashes, `global-error.tsx` & 404 Handling*

> [!TIP]
> `error.tsx` MUST be `'use client'` and CANNOT catch errors thrown in its OWN folder's `layout.tsx` — root layout errors are caught only by `app/global-error.tsx`!

### 1. Segment Error Boundary With Clean Retry (`reset`)

**app/orders/error.tsx ('use client' Required!):**

```tsx
'use client';
export default function Error({
  error,
  reset,
}: { error: Error & { digest?: string }; reset: () => void }) {
  // Note: prod strips error.message! Log error.digest for support.
  return (
    <div>
      <h2>Failed loading orders ({error.digest})</h2>
      <button onClick={() => reset()}>Try Again</button>
    </div>
  );
}
```

### 2. What Is `digest`?

- In production, Next.js strips sensitive server stack traces from Client props and sends a **hashed `digest` ID** instead!

### 3. Triggering Clean 404s With `notFound()`

**Render Nearest `not-found.tsx` + Proper HTTP 404 Status:**

```tsx
import { notFound } from 'next/navigation';

const post = await getPost(slug);
if (!post) notFound(); // halts render cleanly outside try/catch!
```

### 4. `global-error.tsx` Shell

- Because it replaces the broken root `layout.tsx`, `app/global-error.tsx` MUST include `<html><body>` tags!

### 5. Expected vs Unexpected Errors

- ✅ **Expected errors** (form validation, bad coupon, rate limit): Return typed objects (`{ ok: false, message }`) cleanly instead of throwing!
- ✅ **Unexpected bugs** (DB crash, invariant failure): Let `throw` bubble up to the nearest `error.tsx` boundary.

### 6. Key Points

- ✅ `error.tsx` MUST be `'use client'`.
- ✅ Never wrap `notFound()` / `redirect()` in `try/catch`.
- ✅ Return validation errors as data, don't throw.

---

## Page 14 — Parallel & Intercepting Routes

*`@slot` Multi-Pane Dashboards, Shareable URL Modals `(.)photo` & `default.tsx` Rules*

> [!TIP]
> Whenever you create `@slots` inside a layout, ALWAYS add `default.tsx` for every slot — otherwise hard-reloading a nested URL throws a 404!

### 1. Parallel Slots (`@analytics` + `@team` in One Layout)

**app/layout.tsx Renders Named Slots Simultaneously:**

```tsx
// Folders: app/@team/page.tsx + app/@revenue/page.tsx
export default function Layout({ children, team, revenue }: {
  children: React.ReactNode; team: React.ReactNode; revenue: React.ReactNode;
}) {
  return <div className="grid">{children}{team}{revenue}</div>;
}
// Each slot streams independently with its own loading/error!
```

### 2. Slot Rules

- `@folder` names do NOT appear in URL paths!
- `default.tsx` renders fallback on unmatched hard refresh.

### 3. Intercepting Routes: URL-Addressable Instagram Modals!

```mermaid
flowchart LR
    N0["Soft Click <Link> — From /feed -> /photo/9"] --> N1["Intercepted! (.)photo — Renders Inside Modal Slot"]
    N1 --> N2["Copy & Paste URL — Or Hard F5 Reload"]
    N2 --> N3["Hits Real /photo/9 — Full Standalone Page!"]
```

| Prefix | Matches Level |
|---|---|
| `(.)` | Same directory segment |
| `(..)` | One level up (route segments, ignores `@slot`) |
| `(...)` | From root `app/` directory |

### 4. Modal Dismiss Trap

- Close intercepted modals via `router.back()` cleanly, and return `null` inside `@modal/default.tsx`!

### 5. Key Points

- ✅ Use **Parallel Routes (`@slot`)** for split dashboards, conditional auth views, or a dedicated `@modal` slot.
- ✅ Combine **`@modal` + `(.)segment`** for accessible, shareable modals that render cleanly as full pages on direct link visits.

---

## Page 15 — Route Handlers (`route.ts`)

*REST/Webhook Endpoints With Standard `Request`/`Response`, Next 15 GET Default & Signatures*

> [!TIP]
> Prefer **Server Actions** for Next.js UI form mutations — reserve **`route.ts` Route Handlers** for Stripe/GitHub webhooks, OAuth callbacks, health checks & mobile/3rd-party APIs!

### 1. Standard Web Request/Response Route Handler

**app/api/orders/[id]/route.ts (Next 15 Async Params + Zod):**

```typescript
import { NextRequest, NextResponse } from 'next/server';

// In Next 15, GET is UNCACHED by default!
export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return NextResponse.json({ id }, { status: 200 });
}
```

### 2. Supported Verbs

- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`.
- Other HTTP methods return automatic **405**.

### 3. Webhook Raw Body Verification Pattern

**app/api/webhooks/stripe/route.ts (NEVER Parse JSON First!):**

```typescript
export async function POST(req: Request) {
  const rawBody = await req.text(); // preserves exact HMAC bytes!
  const sig = req.headers.get('stripe-signature') ?? '';
  const event = stripe.webhooks.constructEvent(rawBody, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  // process event safely idempotently...
  return Response.json({ received: true });
}
```

### 4. CORS Headers?

- Browser apps outside your origin need explicit `Access-Control-Allow-*` + an `OPTIONS` handler!

### 5. Opt-In Static `GET` Route Handler

- Next.js 15 uncached `GET` by default! Add `export const dynamic = 'force-static'` ONLY when intentionally caching static JSON.

### 6. Key Points

- ✅ Use `req.text()` for webhook HMAC checks.
- ✅ Never mix `page.tsx` + `route.ts` in same folder.
- ✅ Verify auth session in every private API route.

---

## Page 16 — Server Actions (`'use server'`)

*RPC Mutations Without API Boilerplate, Security Rules, Validation & Revalidation*

> [!TIP]
> **CRITICAL SECURITY RULE:** Every `'use server'` function compiles into a public HTTP POST endpoint — ALWAYS verify `auth()` + Zod input + ownership INSIDE the action!

### 1. Defining a Secure Server Action (`actions.ts`)

**lib/actions/post.ts (Auth -> Validate -> Mutate -> Revalidate):**

```typescript
'use server';
import { revalidatePath } from 'next/cache';
import { z } from 'zod';

const Schema = z.object({ title: z.string().min(3).max(120) });
export async function createPost(_prev: unknown, fd: FormData) {
  const user = await requireUser(); // MANDATORY auth check!
  const parsed = Schema.safeParse({ title: fd.get('title') });
  if (!parsed.success) return { error: 'Invalid title' };
  await db.insert(posts).values({ title: parsed.data.title, userId: user.id });
  revalidatePath('/posts');
  return { ok: true };
}
```

### 2. Where To Define

- Put `'use server';` at top of a dedicated `actions.ts` module so Client Components can import them safely!

### 3. NEVER Trust Client Hidden Inputs OR Inline Closures Blindly

- ❌ **No Blind `userId`:** Never pass `<input type="hidden" name="userId" />` without verifying `session.user.id` — attackers can tamper POST payloads with `curl`!
- ❌ **Use Actions ONLY for mutations**, NOT data fetching — Server Actions queue sequentially on the client and aren't HTTP-cached.

### 4. CSRF Protection Built-In

- ✅ Next.js enforces **POST-only + Origin vs Host header comparison** automatically on Server Actions.

### 5. Progressive Enhancement Win

- `<form action={createPost}>` submits natively over HTML even before full client JS hydration finishes!

### 6. Key Points

- ✅ Actions = public POST endpoints -> ALWAYS auth+validate!
- ✅ Return `{ error }` cleanly instead of throwing.
- ✅ Call `revalidatePath` / `revalidateTag` after writes.

---

## Page 17 — React 19 Forms & Optimistic UI

*`useActionState` Field Errors, `useFormStatus` Pending Indicators & `useOptimistic`*

> [!TIP]
> In React 19 / Next.js 15, `useFormState` was renamed to **`useActionState`** (imported from `'react'`, NOT `'react-dom'`) and now includes `isPending` cleanly!

### 1. Controlled Server Form With `useActionState`

**components/CreatePostForm.tsx ('use client'):**

```tsx
'use client';
import { useActionState } from 'react';
import { createPost } from '@/lib/actions/post';

export function CreatePostForm() {
  const [state, action, isPending] = useActionState(createPost, null);
  return (
    <form action={action}>
      <input name="title" required />
      {state?.error && <p className="text-red-600">{state.error}</p>}
      <button disabled={isPending}>{isPending ? 'Saving...' : 'Save'}</button>
    </form>
  );
}
```

### 2. `useFormStatus` Scope Rule

- ❌ `useFormStatus()` MUST be called inside a **child component** rendered INSIDE `<form>`, never in the form component itself!

### 3. Instant Zero-Latency Feedback With `useOptimistic`

**Update UI Immediately, Auto-Roll Back If Server Fails:**

```tsx
const [optLikes, addOptLike] = useOptimistic(
  likes,
  (curr, delta: number) => curr + delta
);
async function handleLike() {
  addOptLike(1);           // instant UI update!
  await incrementLikeId(); // syncs with real DB -> auto reconciles
}
```

### 4. Preserve Input on Error

- Return `values: { title }` alongside `{ error }` + `defaultValue={state?.values?.title}` so users don't retype failed forms!

### 5. Key Points

- ✅ Import `useActionState` & `useOptimistic` from **`'react'`**; import `useFormStatus` from **`'react-dom'`** inside child buttons.
- ✅ First parameter of an action passed to `useActionState` becomes **`(prevState, formData)`**.

---

## Page 18 — Next.js 15 Caching Architecture

*The 4 Cache Layers, Next 15 Uncached Defaults (`fetch` / `GET` / Client) & Opt-In Knobs*

> [!TIP]
> **NEXT 15 SHIFT:** Next 14 cached aggressively by default and surprised devs — Next 15 makes **`fetch()`, `GET` Route Handlers & Client Router Cache UNCACHED by default**!

### 1. Next.js 14 vs Next.js 15 Default Caching Table

| Mechanism | Next 14 Default | Next 15 Default |
|---|---|---|
| `fetch(url)` in RSC | `force-cache` (Cached!) | `no-store` (Fresh on Dynamic) |
| `GET` Route Handler | Cached statically! | Dynamic / Uncached |
| Client Router Cache (pages) | Cached 30s / 5m | 0s (Fresh on Nav!) |
| Request Memoization (`fetch`) | Deduped per render | Still Deduped per render |
| Full Route Cache (Static builds) | Build-time HTML+RSC | Build-time if static |

### 2. Browser `<button>` Cache?

- Shared layouts still cache cleanly on client navigation; `staleTimes` in `next.config` is configurable if desired.

### 3. The 4 Caching Layers Flow

```mermaid
flowchart LR
    N0["1. Router Cache — Client Mem (Layouts)"] --> N1["2. Full Route — Build HTML + RSC"]
    N1 --> N2["3. Data Cache — Persist Across Reqs"]
    N2 --> N3["4. Req Memoize — Same Render Dedup"]
```

**Explicitly Opting `fetch` INTO Caching When Desired (Next 15):**

```typescript
await fetch(url, { cache: 'force-cache' });            // cache forever/tag
await fetch(url, { next: { revalidate: 3600 } });    // ISR every 1h
await fetch(url, { next: { tags: ['products'] } });  // tag-based bust!
```

### 4. Build-Time Static Trap!

- ❌ On a purely static page (`○`), even uncached `fetch` runs ONCE at `next build` unless you add `connection()` or dynamic segment config!

### 5. Key Points

- ✅ Next 15 favors **predictable freshness**: opt IN to Data Cache with `{ cache: 'force-cache' }` or `{ next: { tags, revalidate } }`.
- ✅ Same-URL `GET fetch` calls across header/meta/page in one render pass STILL deduplicate automatically (**Request Memoization**).

---

## Page 19 — Revalidation & `React.cache`

*Surgical `revalidateTag` vs `revalidatePath`, `unstable_cache` & Per-Request Memoization*

> [!TIP]
> Prefer **`revalidateTag('post-42')`** over coarse `revalidatePath('/')` — tags invalidate every page displaying that item cleanly without busting unrelated cached items!

### 1. Tagging Data & Surgical Invalidation

**Invalidate Across Multiple Pages From One Action/Webhook:**

```typescript
// 1. Attach tags when reading:
const post = await fetch(`${API}/posts/${id}`, {
  next: { tags: [`post-${id}`, 'posts'] },
});

// 2. Bust precisely after write inside Server Action:
import { revalidateTag, revalidatePath } from 'next/cache';
revalidateTag(`post-${id}`); // precise!
// revalidatePath('/posts'); // clears whole path cache
```

### 2. Timing Difference!

- In **Server Actions**, `revalidate*` immediately purges cache for the active redirect; in **Route Handlers**, it refreshes on the next visit!

### 3. Deduplicating Non-`fetch` DB Calls (`React.cache`)

**Run SQL Query Once Per Request Across Sidebar, Meta & Page:**

```typescript
import { cache } from 'react';

export const getCurrentUser = cache(async () => {
  const session = await verifyCookie();
  return session ? db.findUser(session.userId) : null;
});
// Scope = SINGLE HTTP request only (zero cross-user leakage!).
```

### 4. Cross-Request DB Cache?

- `unstable_cache(fn, keys, { tags })` (or experimental `'use cache'`) caches non-fetch DB reads across requests cleanly!

### 5. Never Put User Cookies Inside Shared Caches!

- ❌ NEVER call `cookies()`/`headers()` inside `unstable_cache` or shared caches — you risk leaking User A's data to User B!

### 6. Purge Pattern

- Tag reads by **tenant/entity ID** (`org-${orgId}`) + bust exact tag on mutation.

### 7. Key Points

- ✅ `React.cache` = single request memoization.
- ✅ `revalidateTag` = precise cross-route bust.
- ✅ Never mix secrets/cookies inside shared caches.

---

## Page 20 — Cookies, Headers & Dynamic APIs

*Next 15 Async `await cookies()`/`headers()`, Setting HttpOnly Cookies & Draft Previews*

> [!TIP]
> **NEXT 15 CHANGE:** `cookies()`, `headers()`, and `draftMode()` are all **async Promises** — you MUST write **`const jar = await cookies()`**!

### 1. Reading & Writing Secure Cookies (Next.js 15)

**Read in Any RSC; Set Cookies ONLY in Server Action or Route Handler:**

```typescript
import { cookies, headers } from 'next/headers';

// In Server Component / Action / Route Handler:
const cookieStore = await cookies();
const token = cookieStore.get('session')?.value;
const ua = (await headers()).get('user-agent');

// Write ONLY inside Server Action or Route Handler:
cookieStore.set('session', signedJwt, {
  httpOnly: true, secure: true, sameSite: 'lax', path: '/',
});
```

### 2. RSC Cannot Set Cookies!

- ❌ Calling `cookieStore.set()` directly inside a `page.tsx` or `layout.tsx` throws — HTTP headers already start streaming!

### 3. Avoiding Unintended Dynamic Layouts

- ✅ **Keep Root `layout.tsx` static!** If root `layout.tsx` awaits `cookies()`, EVERY marketing page under it loses Static Rendering!
- ✅ Move auth cookie reads down into leaf components (like `<UserMenu />` wrapped in `<Suspense>`) cleanly.

### 4. CMS Draft Previews

- `(await draftMode()).enable()` sets an encrypted bypass cookie so editors preview unpublished CMS content securely!

### 5. Key Points

- ✅ Always **`await cookies()`**, **`await headers()`**, and **`await draftMode()`** in Next.js 15.
- ✅ Keep cookie writes in **Middleware, Server Actions, or Route Handlers**; keep auth cookies **`httpOnly` + `secure` + `sameSite: 'lax'`**.

---

## Page 21 — Middleware (`middleware.ts`)

*Edge Pre-Routing Guards, `config.matcher`, Rewrites, A/B Cookies & Critical Limitations*

> [!TIP]
> Do NOT treat `middleware.ts` as your sole security gate or query heavy databases inside it — keep Middleware blazingly fast for redirects, headers & optimistic cookie checks!

### 1. Writing Clean Root `middleware.ts` With Targeted Matcher

**src/middleware.ts (Runs BEFORE Cache & Page Rendering):**

```typescript
import { NextResponse, type NextRequest } from 'next/server';

export function middleware(req: NextRequest) {
  const hasCookie = req.cookies.has('session');
  if (!hasCookie && req.nextUrl.pathname.startsWith('/app')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
  return NextResponse.next();
}
export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};
```

### 2. Always Scope Matcher!

- ❌ Without `matcher`, Middleware executes on EVERY CSS, JS chunk & image request, slowing static delivery!

### 3. Best Uses vs Anti-Patterns in Middleware

| Great Fit for Middleware | Anti-Pattern (Avoid Here!) |
|---|---|
| Optimistic redirect if cookie missing | Heavy Prisma / Postgres TCP queries |
| Locale detection rewrite (`/en/...`) | Sole authorization boundary (CVE-2025 risk!) |
| Security headers (CSP, CORS preflight) | Slow 3rd-party billing API calls |
| A/B bucket rewrite via cookie | Long-running Node streams |

### 4. Node Runtime Option?

- Next 15 defaults Middleware to lightweight **Edge runtime** (Node runtime experimental in 15.2+ — keep Edge-clean!).

### 5. Key Points

- ✅ Only **ONE `middleware.ts`** exists at project root (or `src/middleware.ts`).
- ✅ Use **`matcher`** to skip `_next/static`, `_next/image`, and public assets cleanly.

---

## Page 22 — Data Fetching & Waterfalls

*Server-Side Colocation, `Promise.all`, Preload Pattern & Replacing Client `useEffect`*

> [!TIP]
> Fetch data right inside the Server Component that renders it, and wrap slow sections in `<Suspense>` — Next.js fetches parallel routes automatically without prop drilling!

### 1. Sequential Waterfall vs Parallel Preloading

**Kick Off Independent Promises Before Awaiting Child UI:**

```tsx
import { cache } from 'react';

export const preloadUser = (id: string) => { void getUser(id); };
export const getUser = cache(async (id: string) => db.findUser(id));

export default async function Profile({ params }: Props) {
  const { id } = await params;
  preloadUser(id); // fires DB query BEFORE waiting on posts!
  const posts = await getPosts(id);
  return <><Posts data={posts} /><UserCard id={id} /></>;
}
```

### 2. Anti-Pattern Check

- ❌ Stop fetching initial page data inside client `useEffect` -> creates slow **bundle -> hydrate -> fetch** round trips!

### 3. Resilient Partial Fetches (`Promise.allSettled`)

**Non-Critical Widgets Should Degrade Instead of Crashing:**

```typescript
const [profileRes, recsRes] = await Promise.allSettled([
  getProfile(uid),
  getRecommendations(uid), // ok if down!
]);
const profile = profileRes.status === 'fulfilled' ? profileRes.value : null;
```

### 4. Client Polling / Search?

- For live search, tabs & infinite scroll, pass initial RSC data into **TanStack Query / URL `searchParams`**!

### 5. Key Points

- ✅ Prefer **component-level Server fetches + `<Suspense>`** OR **`Promise.all`**, paired with **`React.cache`** for deduplication.
- ✅ When interactive filters belong in the URL, update `?q=...` and let the Server Component re-render automatically!

---

## Page 23 — Databases & ORM Pooling

*Drizzle / Prisma Singleton (`globalThis`), Dev HMR Connection Leaks & Serverless Pools*

> [!TIP]
> Always attach your `Pool` / `PrismaClient` singleton onto **`globalThis`** in dev mode — otherwise every Next.js Hot Module Reload opens brand-new Postgres sockets until DB limits crash!

### 1. Zero-Leak Global Singleton Pattern (`src/lib/db.ts`)

**Prevents Exhausting DB Connections During `next dev` HMR:**

```typescript
import 'server-only';
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';

const g = globalThis as unknown as { pgPool?: Pool };
const pool = g.pgPool ?? new Pool({ connectionString: process.env.DATABASE_URL });
if (process.env.NODE_ENV !== 'production') g.pgPool = pool;

export const db = drizzle(pool);
```

### 2. `import 'server-only'`!

- ✅ Adding `import 'server-only'` guarantees a compile error if any Client Component accidentally imports `db`!

### 3. Deployment Environment Determines Pooling!

| Target | Pool Strategy |
|---|---|
| Long-Lived Node / Docker | Standard `pg.Pool` (`max: 10-20`) works natively! |
| Serverless Lambdas (Vercel) | Use PgBouncer / Transaction Pooler OR Neon HTTP driver! |
| Edge Runtime | TCP sockets restricted -> HTTP/WebSocket serverless drivers only |

### 4. Migrations Outside Build

- ❌ Don't auto-run destructive DB migrations inside `next build`; run them as a controlled CI deploy step!

### 5. Key Points

- ✅ Guard `db.ts` with `import 'server-only'` + cache pool on `globalThis` cleanly.
- ✅ In serverless cloud deployments, connect via a **transaction pooler (port 6543 / PgBouncer)** or HTTP DB driver.

---

## Page 24 — Security & Data Access Layer

*Defense-in-Depth Auth Verification, `server-only`, DTO Projection & Preventing Prop Leaks*

> [!TIP]
> **#1 NEXT.JS SECURITY RULE:** Never verify authentication ONLY in `middleware.ts`! Create a **Data Access Layer (DAL)** that re-verifies the session right next to every DB query & mutation.

### 1. Recommended Defense-in-Depth DAL Pattern

```mermaid
flowchart LR
    N0["middleware.ts — Optimistic UX Guard"] --> N1["RSC / Server Action — Calls Safe DAL Func"]
    N1 --> N2["verifySession() — Checks Cookie/DB"]
    N2 --> N3["Return Safe DTO — Strip Secrets Always!"]
```

**src/lib/dal.ts (Centralized Auth + Minimal DTO Columns):**

```typescript
import 'server-only';
export async function getUserProfileDTO() {
  const session = await verifySession(); // redirects/throws if unauth!
  const [u] = await db.select({
    id: users.id, name: users.name, role: users.role, // NO passwordHash!
  }).from(users).where(eq(users.id, session.userId));
  return u ?? null;
}
```

### 2. Prop Serialization Leak!

- ❌ Passing an entire `user` ORM object into `<ClientProfile user={user} />` serializes `passwordHash` & internal keys right into HTML script payloads!

### 3. Zero-Trust Verification Inside Mutations & IDOR Prevention

- ✅ **Ownership checks:** Query `WHERE id = $1 AND owner_id = $session.userId` directly in SQL — stop Insecure Direct Object Reference (IDOR) attacks cleanly!
- ✅ **React Taint API (Experimental):** `experimental_taintObjectReference` flags accidental secret object serialization to Client Components.

### 4. Key Points

- ✅ Always enforce auth inside DAL & Actions.
- ✅ Project explicit safe DTO columns.
- ✅ Filter updates/deletes by `session.userId`.

---

## Page 25 — Authentication & Session Flows

*HttpOnly Cookie Sessions, Auth.js / BetterAuth / Custom JWT, RBAC & Re-Checking Layouts*

> [!TIP]
> **Layout Re-Render Trap:** Nested layouts do NOT re-run during soft client transitions — NEVER rely solely on `dashboard/layout.tsx` to enforce auth without per-page/DAL checks!

### 1. Session Token Strategies in App Router

| Approach | Pros | Cons |
|---|---|---|
| **DB/Redis Session Cookie** | Instant revocation + clean RBAC sync | 1 fast lookup (deduped via `React.cache`!) |
| **Signed Stateless JWT Cookie** | Zero DB hit in Edge Middleware | Harder immediate ban/role revoke |
| **Auth.js v5 / BetterAuth / Clerk** | OAuth, passkeys & CSRF baked in | Follow v5 Edge vs Node adapter docs |

### 2. Where Session Goes

- ✅ Store strictly in **`HttpOnly`, `Secure`, `SameSite=Lax`** cookies — NEVER `localStorage` (breaks RSC SSR + XSS risk)!

### 3. Verifying Role-Based Access (`requireRole`) Cleanly

**Cached Session Helper Called Safely by Pages & Actions:**

```typescript
export const verifySession = cache(async () => {
  const sid = (await cookies()).get('sid')?.value;
  const session = sid ? await loadValidSession(sid) : null;
  if (!session) redirect('/login');
  return session;
});
// In Admin Action: if (session.role !== 'ADMIN') throw new Error('403');
```

### 4. Password Hashing

- Hash credentials with Argon2id or bcrypt (Node runtime) — NEVER roll custom SHA hashes.

### 5. Key Points

- ✅ Always use **`HttpOnly` cookies** so Server Components can authenticate every request cleanly on first SSR paint.
- ✅ Deduplicate `verifySession()` with **`React.cache`** so layout + page + DAL hit the session store at most once per request!

---

## Page 26 — Environment Variables & Secrets

*Server-Only `process.env`, Build-Time `NEXT_PUBLIC_*` Inlining & Boot Schema Validation*

> [!TIP]
> Any variable prefixed **`NEXT_PUBLIC_`** gets **permanently text-inlined into browser JS during `next build`** — you CANNOT change it dynamically on Docker container boot!

### 1. Server Secrets vs Public Build Vars

| Variable Name | Visible To | Evaluated When |
|---|---|---|
| `DATABASE_URL` / `STRIPE_SECRET` | Server Components & APIs ONLY | Runtime (per server boot!) |
| `NEXT_PUBLIC_APP_URL` | Everyone (In Browser JS Bundle!) | Inlined at **`next build`**! |
| `.env.local` (gitignored) | Local dev & builds | Overrides `.env` cleanly |

### 2. Runtime Public Config?

- Need runtime Docker URLs in browser? Read `process.env` inside an RSC `layout.tsx` and pass as a prop cleanly!

### 3. Validate Required Env Vars With Zod At Boot (`src/lib/env.ts`)

**Fail Fast With Helpful Error Instead of Silent undefined:**

```typescript
import { z } from 'zod';

const EnvSchema = z.object({
  DATABASE_URL: z.string().url(),
  AUTH_SECRET: z.string().min(32),
});
// Skip strictly if SKIP_ENV_VALIDATION=1 during Docker build:
export const env = EnvSchema.parse(process.env);
```

### 4. Docker Build Crash!

- ❌ `next build` pre-renders pages without runtime secrets — guard env Zod validation or keep static pages DB-free!

### 5. Key Points

- ✅ NEVER commit `.env.local` or secrets into Git; share template values in `.env.example` cleanly.
- ✅ Prefix ONLY intentionally public keys (`NEXT_PUBLIC_POSTHOG_KEY`, publishable Stripe key) with `NEXT_PUBLIC_`.

---

## Page 27 — i18n, Redirects & Rewrites

*Subpath `[locale]` Routing, Accept-Language Negotiation & `next.config.ts` Rules*

> [!TIP]
> Use **`rewrites`** when migrating legacy APIs smoothly (URL stays clean `/docs` while proxying upstream) and **`redirects`** (301/308) when preserving SEO link juice!

### 1. App Router `[locale]` Pattern (`next-intl` / Dictionary)

**All Routes Nested Under Dynamic `[locale]` Layout:**

```bash
src/app/
  [locale]/              # /en/pricing, /es/pricing
    layout.tsx           # sets <html lang={locale}> + loads dict
    page.tsx
# middleware.ts inspects cookie / Accept-Language -> redirects to /en/...
```

### 2. Static Locale SEO

- ✅ Export `generateStaticParams() => [{locale:'en'},{locale:'es'}]` so every language pre-renders cleanly!

### 3. Declarative Config Redirects & Proxy Rewrites

**next.config.ts (308 Permanent Redirect & Reverse Proxy):**

```typescript
async redirects() {
  return [{ source: '/old-blog/:slug', destination: '/blog/:slug', permanent: true }];
},
async rewrites() {
  return [{ source: '/ingest/:path*', destination: 'https://us.i.posthog.com/:path*' }];
}
```

### 4. Proxy Advantage

- Rewriting analytics (`/ingest/*`) first-party avoids ad-blocker false positives cleanly!

### 5. Keep Dictionaries Off Client JS!

- Resolve translated copy inside Server Components whenever possible — don't ship 500 KB of unused translation JSON to browsers!

### 6. Key Points

- ✅ Use `permanent: true` (308) for moved URLs.
- ✅ Rewrites hide external proxy targets.
- ✅ Validate `locale` strictly against allowlist.

---

## Page 28 — Validation & File Uploads

*Zod Type-Safe Server Actions & Direct Presigned S3/R2 Uploads Skipping Server Limits*

> [!TIP]
> Never funnel large videos or images through Serverless Route Handlers (Vercel hits a 4.5 MB body cap!) — generate a **presigned S3/R2 PUT URL** on the server and upload straight from the browser!

### 1. Direct-To-Bucket Presigned Upload Architecture

```mermaid
flowchart LR
    N0["1. Action Checks — Auth, MIME & Size"] --> N1["2. Returns Short-Lived — S3/R2 Presigned URL"]
    N1 --> N2["3. Browser Uploads — PUT Directly to R2"]
    N2 --> N3["4. Action Saves Key — Wait-Free & Scalable!"]
```

**Generate Size/Type-Restricted Signed Upload URL in Action:**

```typescript
'use server';
export async function getUploadUrl(contentType: string, size: number) {
  const user = await verifySession();
  if (!['image/png', 'image/webp'].includes(contentType) || size > 5e6) {
    return { error: 'Max 5MB PNG/WebP only' };
  }
  const key = `uploads/${user.id}/${crypto.randomUUID()}`;
  const url = await createPresignedPut(key, contentType);
  return { url, key };
}
```

### 2. Never Trust Client Mime!

- Always store user uploads under randomized UUID keys in an **isolated CDN bucket**, not user-supplied filenames!

### 3. Multi-File & Complex Form Validation (`zod` + `react-hook-form`)

- ✅ **Rule:** Validate **twice** — instant client UX feedback (Zod/HTML5) PLUS authoritative **Zod schema check on the server** inside every Action/Route!
- ✅ Never serialize giant `FormData` files through Server Actions when `next.config` defaults to a **1 MB** Server Action limit (`bodySizeLimit`).

### 4. Key Points

- ✅ Keep large uploads off Next.js backend.
- ✅ Enforce allowlists & max bytes server-side.
- ✅ Share one Zod schema client + server.

---

## Page 29 — Performance & Bundle Tuning

*`@next/bundle-analyzer`, `next/dynamic` Lazy Charts, Tree Shaking & React Compiler*

> [!TIP]
> Inspect real client bundle bloat with `ANALYZE=true npm run build` — one accidental barrel import from an icon or charting library inside `'use client'` can add 400 KB!

### 1. Lazy-Loading Heavy Browser Widgets (`next/dynamic`)

**Split Heavy Rich-Text / Map / Chart Bundles On Demand:**

```tsx
'use client';
import dynamic from 'next/dynamic';

// Excluded from initial page load; loads cleanly on mount:
const RevenueChart = dynamic(() => import('./RevenueChart'), {
  ssr: false, // safe when lib relies heavily on window/canvas!
  loading: () => <div className="h-64 animate-pulse bg-slate-100" />,
});
```

### 2. Tree-Shake Icon Libs!

**next.config.ts Speeds Dev+Prod:**

```typescript
experimental: {
  optimizePackageImports: ['lucide-react'],
}
```

### 3. Core Web Vitals Playbook for Next.js

| Metric | Target | Next.js Leverage |
|---|---|---|
| **LCP** (Load Speed) | < 2.5 s | `next/image priority` + Streaming `<Suspense>` shell |
| **CLS** (Stability) | < 0.1 | `next/font` zero-shift + explicit image `width/height` |
| **INP** (Responsiveness) | < 200 ms | Keep client bundle tiny + `useTransition` on tabs |

### 4. Turbopack & React Compiler

- Next 15 makes **Turbopack** dev super fast and adds opt-in **React Compiler (`experimental.reactCompiler`)** auto-memoization!

### 5. Avoid Barrel `index.ts` Re-Exports in Client Libs!

- ❌ Importing `{ Modal }` from `@/components` if `index.ts` exports 40 heavy charts slows dev compile & can bloat bundles unless tree-shaken cleanly!

### 6. Key Points

- ✅ Profile bundles before shipping.
- ✅ Lazy-load non-critical rich editors/charts.
- ✅ Avoid `ssr: false` unless DOM globals fail.

---

## Page 30 — Testing (Vitest + Playwright)

*Unit-Testing DAL/Actions & Client Components vs Real Full-Stack Playwright E2E*

> [!TIP]
> Don't try to mock all of Next.js internals just to unit-test an `async` Server Component — test **pure functions/DAL in Vitest**, and test **async RSC pages + auth flows end-to-end with Playwright**!

### 1. Right Tool for Each Layer (Testing Pyramid)

| What You Are Testing | Best Tool | Why |
|---|---|---|
| Zod schemas, pricing utils, DAL logic | **Vitest** | Millisecond feedback, zero DOM needed |
| Client UI controls (`LikeBtn`, forms) | **Vitest + RTL** | Fast interaction & accessibility checks |
| Async Server Pages, Auth, Routing, DB | **Playwright E2E** | Real Next server + cookies + SSR + client nav! |

### 2. WebServer Auto-Boot

- `playwright.config.ts` `webServer` starts `npm run build && npm run start` automatically in CI!

### 3. Clean Playwright Full-Stack Flow Example

**tests/orders.spec.ts (Tests Real RSC + Server Action Mutation):**

```typescript
import { test, expect } from '@playwright/test';

test('creates order & updates list', async ({ page }) => {
  await page.goto('/orders');
  await page.getByLabel('Title').fill('Keyboard');
  await page.getByRole('button', { name: 'Save' }).click();
  await expect(page.getByText('Keyboard')).toBeVisible();
});
```

### 4. Mock `next/navigation` Only Cleanly

- In Vitest component tests, keep Actions passed via props/deps rather than heavily monkey-patching Next runtime internals.

### 5. Key Points

- ✅ Follow Next.js docs: use **Vitest** for synchronous components/business logic and **Playwright** against a real built server for async RSC + redirects + auth cookies!

---

## Page 31 — Observability & `instrumentation`

*Boot Hook `instrumentation.ts`, OpenTelemetry Traces, `onRequestError` & Health Routes*

> [!TIP]
> `src/instrumentation.ts` (stable in Next.js 15!) lets you initialize OpenTelemetry or error trackers ONCE on server startup and capture ALL unhandled RSC/Route errors centrally!

### 1. Stable `src/instrumentation.ts` Startup & Error Hook

**src/instrumentation.ts (Next.js 15 Built-In OTel + Crash Hook):**

```typescript
import type { Instrumentation } from 'next';

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('./lib/otel-node'); // init OpenTelemetry cleanly!
  }
}
export const onRequestError: Instrumentation.onRequestError = (err, req, ctx) => {
  reportToSentry(err, { path: req.path, routeType: ctx.routeType });
};
```

### 2. Check `NEXT_RUNTIME`!

- ❌ `register()` runs once for BOTH Node AND Edge runtimes — ALWAYS guard Node-only SDK imports!

### 3. Container Liveness & Readiness Health Endpoint

**app/api/health/route.ts (Load Balancer Target Check):**

```typescript
export async function GET() {
  await db.execute(sql`SELECT 1`); // fast DB readiness ping
  return Response.json({ ok: true }, { status: 200 });
}
```

### 4. Structured JSON Logs

- Emit JSON logs (`pino`) from server actions & APIs rather than unsearchable `console.log('err', e)` strings.

### 5. Key Points

- ✅ Guard `process.env.NEXT_RUNTIME === 'nodejs'` inside `instrumentation.ts`.
- ✅ Expose `/api/health` returning 200 ONLY when the server & DB connection are ready for production traffic.

---

## Page 32 — Deployment & `standalone` Mode

*Serverless Edge CDN vs Self-Hosted Docker Containers With `.next/standalone`*

> [!TIP]
> ALWAYS enable **`output: 'standalone'`** in `next.config.ts` when deploying in Docker — it traces and copies ONLY needed production `node_modules`, shrinking images from ~1 GB down to ~150 MB!

### 1. Comparing Deployment Topologies

| Aspect | Managed Cloud (Vercel) | Self-Hosted Docker / VPS |
|---|---|---|
| Build Artifact | Automatic Cloud Functions | `output: 'standalone'` + `node server.js` |
| Data/ISR Cache | Built-in Distributed Cache | Local disk unless Redis `cacheHandler`! |
| Long Background Jobs | Short HTTP timeout limits | Node workers / queues run freely! |
| Cost Predictability | Usage / bandwidth metered | Flat VPS / Kubernetes pods |

### 2. Manual Static Copy!

- ❌ In `standalone` mode, Next omits `public/` & `.next/static/` — you MUST copy BOTH explicitly in your Dockerfile (or serve via CDN)!

### 3. How `.next/standalone` Tree-Shaking Works

```mermaid
flowchart LR
    N0["Full node_modules — ~900 MB Dev+Prod"] --> N1["Output File Tracer — During next build"]
    N1 --> N2[".next/standalone — Minimal server.js"]
    N2 --> N3["Copy static + public — ~150 MB Container!"]
```

- Run standalone server directly in production with: `PORT=3000 HOSTNAME=0.0.0.0 node server.js`.

### 4. Server Actions Skew

- Set consistent `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` across multi-pod containers so old browser tabs keep working during rolling deploys!

### 5. Key Points

- ✅ Set **`output: 'standalone'`** in `next.config.ts` for containers.
- ✅ Pin **`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`** across replicas so encrypted Action closure tokens match every pod!

---

## Page 33 — Production Next.js Dockerfile

*3-Stage Alpine Build (`deps` -> `builder` -> `runner`), Non-Root User & Static Assets*

> [!TIP]
> Always pass build-time `NEXT_PUBLIC_*` args via `ARG` ONLY during `builder`, and keep secret runtime keys (`DATABASE_URL`) strictly out of `Dockerfile`!

### 1. Official Multi-Stage Standalone Dockerfile

**3 Stages: Cached Deps -> Traced Build -> Slim Non-Root Runner:**

```dockerfile
FROM node:22-alpine AS base
FROM base AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production HOSTNAME=0.0.0.0
RUN adduser -S nextjs -u 1001
COPY --from=builder --chown=nextjs:nextjs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nextjs /app/.next/static ./.next/static
COPY --from=builder --chown=nextjs:nextjs /app/public ./public
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

### 2. Remember `.dockerignore`

- ✅ Put `.next`, `node_modules`, `.git`, `.env*` into `.dockerignore`!
- ✅ Avoid copying host `.next` caches into the build context.

### 3. Image Memory Tuning (`NODE_OPTIONS`)

- Inside containers with 1 GB RAM, set `NODE_OPTIONS="--max-old-space-size=768"` cleanly so V8 triggers GC before container OOM kills.

### 4. Key Points

- ✅ Copy `standalone` + `static` + `public`.
- ✅ Always run `USER nextjs` (non-root).
- ✅ Run `next telemetry disable` if desired.

---

## Page 34 — Scaling Cache Across Pods

*Fixing Split-Brain ISR & `revalidateTag` Across Multiple Containers Using Redis `cacheHandler`*

> [!TIP]
> By default, self-hosted Next.js writes ISR/Data caches to **local pod filesystem (`.next/cache`)** — if you run 3 containers, `revalidateTag` only clears Pod #1!

### 1. The Multi-Replica Split-Brain Cache Problem

```mermaid
flowchart LR
    N0["User Saves Edit — Hits Pod #1"] --> N1["Pod #1 Purges — Its Local Disk"]
    N1 --> N2["User Reloads -> — LB Hits Pod #2!"]
    N2 --> N3["Pod #2 Serves — STALE HTML!"]
```

**next.config.ts Wiring Shared Redis Cache Handler:**

```typescript
const nextConfig: NextConfig = {
  // Shares ISR HTML + fetch Data Cache across ALL K8s pods!
  cacheHandler: require.resolve('./cache-handler.mjs'),
  cacheMaxMemorySize: 0, // disable local per-pod RAM cache!
};
```

### 2. Zero In-Memory Cache

- ✅ Set **`cacheMaxMemorySize: 0`** when using a distributed handler so pods don't keep stale local memory copies!

### 3. When You Don't Need Custom Redis `cacheHandler`

- ✅ App renders purely **Dynamic SSR** (`no-store`) or **Static build-time only** without runtime `revalidateTag`.
- ✅ Single container/VPS deployment where one shared `.next/cache` folder serves all users.
- ✅ Hosted on platforms providing distributed cache adapters automatically.

### 4. Key Points

- ✅ Default self-hosted ISR = local filesystem.
- ✅ 2+ pods using ISR/tags -> wire Redis handler.
- ✅ Clear `cacheMaxMemorySize: 0` cleanly.

---

## Page 35 — Node.js vs Edge Runtime

*Choosing Between Full Node API Compatibility & Ultra-Fast Cold-Start V8 Isolates*

> [!TIP]
> Default EVERY route/API to **`runtime = 'nodejs'`** — choose Edge ONLY for ultra-fast geo-routing or stateless JWT header checks near the user!

### 1. Node.js vs Edge Runtime Trade-Offs

| Dimension | Node.js Runtime (Default) | Edge Runtime (V8 Isolate) |
|---|---|---|
| APIs Available | Full Node (`fs`, `crypto`, `net`, ORMs) | Web Standards ONLY (tiny subset) |
| Postgres / TCP Pools | Yes (pg, Prisma, Drizzle) | NO raw TCP (HTTP drivers only) |
| Bundle Size Limit | Generous (Container / 50-250 MB) | Strict 1-4 MB code ceiling! |
| Cold Start Latency | ~100 - 300 ms | < 10 ms globally! |

### 2. Opting Into Edge Per Route

**Segment Config Export:**

```typescript
export const runtime = 'edge';
// Use ONLY if free of Node deps!
```

### 3. The Database Latency Trap With Edge!

> [!WARNING]
> **TRAP:** Deploying a page to 30 global Edge PoPs when your Postgres database lives in `us-east-1` makes page loads **SLOWER** (multi-roundtrip cross-ocean queries)! Co-locate SSR compute in the **same region as your primary database**.

### 4. Key Points

- ✅ Keep pages/APIs on **Node.js runtime** near your DB.
- ✅ Use Edge only for static redirects/auth gating/CDN compute.

---

## Page 36 — Static Export & Background Work

*Pure HTML/JS Hosting (`output: 'export'`) Limitations & Reliable Webhook / Cron Jobs*

> [!TIP]
> Wait: if you choose `output: 'export'` (S3 / GitHub Pages), Next.js loses ALL server features (`Server Actions`, `Route Handlers`, `Middleware`, `cookies`, `next/image` optimization)!

### 1. What Works vs Fails Under `output: 'export'`

| Feature | Static Export (`out/`) | Node / Standalone Server |
|---|---|---|
| Docs / Marketing / Client SPA | Yes (Free CDN Hosting!) | Yes |
| `cookies()`, `headers()`, Auth SSR | Build Error! | Yes |
| Server Actions & `route.ts` | Unsupported! | Yes |
| `next/image` default loader | Needs `unoptimized: true` or Cloudinary | Built-in `sharp` |

### 2. Enable Static Export

**next.config.ts:**

```typescript
export default {
  output: 'export',
  images: { unoptimized: true },
};
```

### 3. Secure Cron Endpoints & Background Queues

**app/api/cron/cleanup/route.ts (Verify Secret Header!):**

```typescript
export async function POST(req: Request) {
  if (req.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }
  await runCleanupJob();
  return Response.json({ ok: true });
}
```

### 4. Heavy Async Work?

- Offload PDF/AI/video processing cleanly into **BullMQ / Inngest / Trigger.dev** rather than blocking HTTP responses!

### 5. Key Points

- ✅ Use `output: 'export'` for pure static sites/Tauri/Electron frontends; keep Node server for anything needing dynamic auth or APIs.
- ✅ Protect every `/api/cron/*` handler with `CRON_SECRET` Bearer auth + push long work to a proper job queue.

---

## Page 37 — Fixing Hydration Mismatches

*Root Causes (`Date.now()`, `window`, Invalid HTML Nesting) & Next 15 Enhanced Diff Viewer*

> [!TIP]
> Next.js 15 prints the exact mismatched DOM diff right in its error overlay! Never slap `suppressHydrationWarning` blindly — fix the non-deterministic server vs client mismatch!

### 1. Top 4 Hydration Mismatch Causes & Clean Fixes

| Trigger | Why Server != Client HTML | Clean Fix |
|---|---|---|
| `new Date().toLocaleString()` | Server runs UTC; browser runs user timezone! | Pass `timeZone`, format in client `useEffect`, or `<time suppressHydrationWarning>` |
| `typeof window !== 'undefined'` branch | Renders one JSX tree on server & another on client | Keep initial render identical; update inside `useEffect` state! |
| Invalid HTML nesting (`<p><div/></p>`) | Browser auto-repairs DOM, shifting React tree! | Audit tag nesting (`<table>` needs `<tbody>`, `<p>` wraps inline only) |
| Browser extensions mutating DOM | Password managers/Grammarly inject attributes | Ignore extensions or add `suppressHydrationWarning` strictly on affected leaf |

### 2. Client-Only Mount Pattern (Zero Mismatch Guarantee)

**Use When Reading localStorage / Window Width Safely:**

```tsx
'use client';
import { useEffect, useState } from 'react';
export function ClientClock() {
  const [now, setNow] = useState<string>('');
  useEffect(() => { setNow(new Date().toLocaleTimeString()); }, []);
  return <span>{now || '--:--'}</span>; // server & first client pass match!
}
```

### 3. Key Points

- ✅ Server HTML MUST match first browser render.
- ✅ Never branch JSX on `typeof window`.
- ✅ Check HTML spec validity (`<p>`, `<a>` nesting).

---

## Page 38 — Next 14 -> 15 Upgrade Guide

*Automated Codemod CLI, Async Request APIs, Uncached `fetch` & React 19 Changes*

> [!TIP]
> Run **`npx @next/codemod@canary upgrade latest`** — the official Next.js CLI automatically updates `package.json`, adds `await` onto `params`/`cookies`, and prints manual notes!

### 1. Official Upgrade Command & Automated Fixes

**Terminal — 1-Command Guided Upgrade CLI:**

```bash
$ npx @next/codemod@canary upgrade latest
# Automatically migrates async params/cookies/headers!
```

| Breaking Change in Next 15 | What To Update |
|---|---|
| `params` / `searchParams` | Type as `Promise<...>` and `await` them |
| `cookies()` / `headers()` / `draftMode()` | Add `await cookies()` / `await headers()` |
| `fetch()` + `GET` Route Handlers | Explicitly add `{ cache: 'force-cache' }` where caching wanted |
| React 19 `useFormState` | Rename import -> `useActionState` from `'react'` |

### 2. React 19 Refs & Props

- In React 19, `forwardRef` is no longer needed — accept **`ref` directly as a regular prop**!
- `useRef()` now requires an initial argument (`useRef(null)`).

### 3. Testing After Upgrade Checklist

- ✅ Run `npm run build` cleanly — catches sync `params` type errors & broken static pages right away.
- ✅ Verify routes expecting ISR (`revalidate`) or cached external fetches still specify `revalidate` or `force-cache` explicitly.

### 4. Key Points

- ✅ Use `@next/codemod upgrade` first.
- ✅ Audit all cached `fetch` & `GET` endpoints.
- ✅ Check third-party React 19 peer deps.

---

## Page 39 — Clean Next.js Architecture

*Separating Routing (`app/`), Data Access (`dal/`), Features (`features/`) & Shared UI*

> [!TIP]
> Treat `src/app/` as a thin **HTTP/Routing shell only** — putting queries, validations, and huge client forms inside `features/` makes refactoring effortless!

### 1. Scalable Feature-Modular Next.js Structure

**Production Folder Map Used By Large Next.js Teams:**

```bash
src/
  app/                     # Thin pages, layouts, loading, route.ts
    (auth)/login/page.tsx
    (app)/orders/page.tsx
  features/orders/         # Domain cohesive module!
    dal.ts                 # 'server-only' read DTOs + auth checks
    actions.ts             # 'use server' Zod-validated writes
    schema.ts              # Shared Zod schemas + TS types
    components/            # OrderList (RSC) + OrderForm (Client)
  lib/                     # db.ts, auth.ts, env.ts
```

### 2. Import Boundary Rule

- ✅ `app/` pages compose `features/*/components/`.
- ✅ `dal.ts` & `actions.ts` carry `'server-only'` / `'use server'` cleanly.

### 3. End-to-End Request Lifecycle Through Clean Layers

```mermaid
flowchart LR
    N0["app/page.tsx — Await Params"] --> N1["features/dal.ts — verifySession+DTO"]
    N1 --> N2["RSC + Suspense — Stream Fast HTML"]
    N2 --> N3["Client Form -> — actions.ts Mutates!"]
```

---

## Page 40 — Rendering & Caching Cheat Sheet

*Exact Segment Exports & Fetching Patterns For Every Common Application Scenario*

> [!TIP]
> Avoid adding segment config overrides unless necessary — Next.js infers static vs dynamic cleanly from `cookies()`, `searchParams`, and `fetch` flags!

### 1. Scenario-To-Implementation Matrix

| Scenario | Pattern / Config | Revalidation / Notes |
|---|---|---|
| Landing Page / Docs | Static RSC + `generateStaticParams` | Rebuilt on deploy (0 DB runtime latency!) |
| E-Commerce Product Page | `fetch(..., { next: { tags: ['sku-1'] } })` | Run `revalidateTag('sku-1')` from CMS webhook |
| Auth User Dashboard | Dynamic RSC + DAL `verifySession()` + `<Suspense>` | Always fresh per user; shell streams instantly |
| Live Stock Ticker / Polling | Client Component + TanStack Query / SSE | Server renders initial price; browser refreshes smoothly |
| Form Mutation + List Update | Server Action + `useActionState` + `revalidatePath` | Auth + Zod + optimistic UI built cleanly |
| Public Rate-Limited Webhook | `app/api/.../route.ts` + `req.text()` HMAC | Verify signature + return fast `200 OK` |

### 2. Route Segment Escape Hatches (Use Sparingly)

**Optional Export Constants in page.tsx / route.ts:**

```typescript
export const dynamic = 'force-dynamic'; // always render per request
export const revalidate = 60;           // ISR max every 60 seconds
export const maxDuration = 30;          // serverless timeout hint (sec)
```

### 3. Key Points

- ✅ Default static until dynamic APIs used.
- ✅ Revalidate by **Tag**, not whole path.
- ✅ Stream slow sections via `<Suspense>`.

---

## Page 41 — Top 10 Next.js Mistakes & Traps

*Real Security, Caching, Performance & Next.js 15 Upgrade Bugs To Avoid Every Time*

> [!TIP]
> Review #4 (Middleware-only auth) and #5 (raw ORM prop leaks) before EVERY production launch — those two cause the most severe real-world CVEs & data breaches!

### 1. Mistakes #1 to #5 (Next 15 APIs, Security & Auth)

| # | Mistake | Why It Breaks | Clean Fix |
|---|---|---|---|
| 1 | Sync `params.slug` / `cookies()` | Fails/warns in Next 15 (now Promises!) | Always `await params`, `await cookies()`, `await headers()` |
| 2 | `'use client'` on root `layout.tsx` | Pushes entire app JS into browser bundle | Keep layouts RSC; wrap providers in tiny Client shell |
| 3 | Calling `redirect()` inside `try/catch` | `catch` traps `NEXT_REDIRECT` & cancels nav! | Call `redirect()` / `notFound()` outside `try/catch` |
| 4 | Enforcing auth ONLY in `middleware.ts` | Layouts skip re-runs; Actions & direct paths need guards | Verify session + ownership inside **DAL & Server Actions** |
| 5 | Passing full DB row to Client props | Serializes `passwordHash` / internal tokens into HTML! | Return explicit minimal **DTO columns** from `dal.ts` |

### 2. Mistakes #6 to #10 (Caching, Perf & Docker Scaling)

| # | Mistake | Why It Breaks | Clean Fix |
|---|---|---|---|
| 6 | Querying heavy DB in `middleware.ts` | Edge restrictions + slows EVERY static request | Limit Middleware via `matcher` + fast cookie check |
| 7 | Initial data fetch via Client `useEffect` | Creates slow JS download -> fetch waterfall | Fetch in Server Components + stream `<Suspense>` |
| 8 | Putting secrets in `NEXT_PUBLIC_*` | Permanently baked into public browser JS! | Read secrets only in server RSC/Actions (`env.ts`) |
| 9 | Assuming `fetch` caches in Next 15 | Next 15 changed default to **uncached**! | Opt in via `{ cache: 'force-cache' }` / `next: { tags }` |
| 10 | Multi-pod Docker without Redis handler | Each container caches stale ISR on local disk | Wire distributed Redis `cacheHandler` + `cacheMaxMemorySize: 0` |

---

## Page 42 — Next.js Production Mastery

*Pre-Launch Architecture, Security, Core Web Vitals & Deployment Readiness Checklist*

> [!TIP]
> Run `npm run build` locally before pushing — inspect the static `○` vs dynamic `f` output table carefully to verify no page was accidentally de-opted!

### 1. Architecture & RSC

- ✅ Server Components default; `'use client'` pushed cleanly to leaves.
- ✅ All `params`, `searchParams`, `cookies()`, `headers()` awaited.
- ✅ Slow widgets isolated behind granular `<Suspense>` bounds.
- ✅ `notFound()` & `redirect()` placed outside `try/catch`.
- ✅ `React.cache` deduplicates shared metadata/page queries.

### 2. Security & Data Access

- ✅ `import 'server-only'` guards `db.ts` & `dal.ts`.
- ✅ Every Server Action & Route validates auth + **Zod** + ownership.
- ✅ Client props accept explicit safe DTO fields only.
- ✅ Large uploads go direct-to-S3/R2 via presigned URLs.
- ✅ Secrets validated cleanly; zero secrets in `NEXT_PUBLIC_*`.

### 3. Performance & Deploy

- ✅ `next/font` + `next/image` (`priority` LCP + `sizes`) tuned.
- ✅ `metadataBase`, `sitemap.ts`, `robots.ts` configured.
- ✅ Playwright E2E covers core SSR + mutation + auth paths.
- ✅ `output: 'standalone'` + `static`/`public` copied as non-root.
- ✅ `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` + Redis handler set.

### 4. Full-Stack Next.js Request Architecture

```mermaid
flowchart LR
    N0["Edge Guard — Middleware"] --> N1["Async RSC + DAL — Auth & Safe DTO"]
    N1 --> N2["Stream HTML — Client Islands"]
    N2 --> N3["Server Actions — Zod + Tags!"]
```

### 5. Final Next.js Mindset

> [!NOTE]
> **Compute on the server, stream fast HTML, keep client JS tiny, and verify auth right at the data boundary!**

---
