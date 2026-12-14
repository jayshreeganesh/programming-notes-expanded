# Node.js Notes - Expanded Edition

> **Modern Node.js 22/24 Architecture, Event Loop, ESM, Streams, APIs, Security & Ops**  
> Source PDF: [`Nodejs_Notes_Expanded.pdf`](../Nodejs_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Node.js, Node 24, libuv, Event Loop, Streams, ESM, Express, Fastify, Testing, Security

## Table of Contents

- [Page 1 — What Is Node.js & Architecture](#page-1--what-is-nodejs--architecture)
- [Page 2 — Modern Node CLI & Native TS](#page-2--modern-node-cli--native-ts)
- [Page 3 — ESM vs CommonJS & Interop](#page-3--esm-vs-commonjs--interop)
- [Page 4 — `package.json` & Lockfiles](#page-4--packagejson--lockfiles)
- [Page 5 — Async JS: Promises & `await`](#page-5--async-js-promises--await)
- [Page 6 — `process`, Env & Exit Semantics](#page-6--process-env--exit-semantics)
- [Page 7 — Event Loop Phases Deep Dive](#page-7--event-loop-phases-deep-dive)
- [Page 8 — Never Block the Event Loop!](#page-8--never-block-the-event-loop)
- [Page 9 — `Buffer` & Binary Data Safety](#page-9--buffer--binary-data-safety)
- [Page 10 — File System (`fs`) & `path` Safety](#page-10--file-system-fs--path-safety)
- [Page 11 — `EventEmitter` & `AbortSignal`](#page-11--eventemitter--abortsignal)
- [Page 12 — Streams & `pipeline()`](#page-12--streams--pipeline)
- [Page 13 — HTTP Clients: `fetch()` & Undici](#page-13--http-clients-fetch--undici)
- [Page 14 — HTTP Servers: Fastify vs Express](#page-14--http-servers-fastify-vs-express)
- [Page 15 — REST Validation & Error Shapes](#page-15--rest-validation--error-shapes)
- [Page 16 — API Hardening, CORS & Limits](#page-16--api-hardening-cors--limits)
- [Page 17 — Cryptography & Auth (`node:crypto`)](#page-17--cryptography--auth-nodecrypto)
- [Page 18 — Worker Threads & Child Process](#page-18--worker-threads--child-process)
- [Page 19 — Redis Caching & Job Queues](#page-19--redis-caching--job-queues)
- [Page 20 — Databases & Connection Pooling](#page-20--databases--connection-pooling)
- [Page 21 — Graceful Shutdown (`SIGTERM`)](#page-21--graceful-shutdown-sigterm)
- [Page 22 — Native Testing (`node:test`)](#page-22--native-testing-nodetest)
- [Page 23 — Integration & HTTP Mocking](#page-23--integration--http-mocking)
- [Page 24 — Logging & `AsyncLocalStorage`](#page-24--logging--asynclocalstorage)
- [Page 25 — Observability & Health Probes](#page-25--observability--health-probes)
- [Page 26 — Memory Leaks & Profiling](#page-26--memory-leaks--profiling)
- [Page 27 — Scaling Across Cores & Pods](#page-27--scaling-across-cores--pods)
- [Page 28 — Real-Time: SSE vs WebSockets](#page-28--real-time-sse-vs-websockets)
- [Page 29 — TypeScript in Modern Node](#page-29--typescript-in-modern-node)
- [Page 30 — Security & Supply-Chain Defense](#page-30--security--supply-chain-defense)
- [Page 31 — Production Node Dockerfiles](#page-31--production-node-dockerfiles)
- [Page 32 — Errors, `cause` & Crash Safety](#page-32--errors-cause--crash-safety)
- [Page 33 — Config & Boot Env Validation](#page-33--config--boot-env-validation)
- [Page 34 — NPM Packages & Node CLIs](#page-34--npm-packages--node-clis)
- [Page 35 — Streaming Uploads & S3 / R2](#page-35--streaming-uploads--s3--r2)
- [Page 36 — Monorepos & Workspaces](#page-36--monorepos--workspaces)
- [Page 37 — Retries, Backoff & Resilience](#page-37--retries-backoff--resilience)
- [Page 38 — Timers Safely (`setInterval` Trap)](#page-38--timers-safely-setinterval-trap)
- [Page 39 — Clean Node Backend Structure](#page-39--clean-node-backend-structure)
- [Page 40 — Modern Node Stdlib Cheat Sheet](#page-40--modern-node-stdlib-cheat-sheet)
- [Page 41 — Top 10 Node.js Mistakes & Traps](#page-41--top-10-nodejs-mistakes--traps)
- [Page 42 — Node.js Production Mastery](#page-42--nodejs-production-mastery)

---

## Page 1 — What Is Node.js & Architecture

*V8 Engine + `libuv` Non-Blocking Event-Driven I/O + Single-Language Full Stack*

### 1. What Makes Node.js Fast for Network Services

- Node.js executes JavaScript outside browsers by pairing Google's **V8 JIT engine** with **`libuv`** (async C/C++ OS I/O).
- Instead of allocating 1 heavyweight OS thread per HTTP request, ONE event loop multiplexes **tens of thousands of concurrent sockets** via `epoll`/`kqueue`/`IOCP`!
- Same TypeScript/JS schemas & types flow cleanly from frontend to backend.

### 2. Where Node.js Shines vs Avoids

| Workload Type | Suitability | Why |
|---|---|---|
| REST / GraphQL / BFF APIs | Ideal! | 95% wait on DB/HTTP I/O |
| WebSockets, SSE & Real-Time Chat | Ideal! | Low RAM per idle socket |
| Streams, Proxies & API Gateways | Ideal! | Zero-copy chunk pipelining |
| CLIs, Build Tools & Automation | Ideal! | Huge npm ecosystem |
| Heavy Video / ML Matrix Math | Offload! | Blocks main loop -> use Worker/Go/Rust |

### 3. Inside Node.js Runtime Architecture

```mermaid
flowchart LR
    N0["Your JS / TS Code — Single Main Thread"] --> N1["V8 Engine + Bindings — Compiles JS Fast"]
    N1 --> N2["libuv Event Loop — OS epoll / kqueue"]
    N2 --> N3["Worker Thread Pool — fs / dns / crypto"]
```

> [!NOTE]
> **Key Mental Model:** JavaScript runs on **one thread per process**, while **disk/DNS/crypto & OS sockets execute concurrently in the background** and notify callbacks cleanly!

### 4. Modern Node.js 22 / 24 Batteries Included!

- **Global fetch():** Built-in Undici
- **node:test:** Native Test Runner
- **Native .ts Run:** Type Stripping!
- **--watch Mode:** Zero Nodemon
- **--env-file:** Zero dotenv
- **node:sqlite:** Built-in DB!

### 5. LTS Release Cadence Rule

- ✅ **Even major numbers (`v22`, `v24`)** become **LTS (Long Term Support)** cleanly for 30 months — ALWAYS run Even LTS versions in production!
- ✅ Odd versions (`v23`, `v25`) are short-lived preview releases.

---

## Page 2 — Modern Node CLI & Native TS

*`--watch`, `--env-file`, `--run`, `--experimental-strip-types` (Node 22/24 Native TS)*

### 1. Built-In Features Replacing Third-Party Dev Tools

**Terminal — Node 22/24 Native Zero-Dependency Dev Commands:**

```bash
$ node --watch --env-file=.env server.js
$ node --run dev          # faster than npm run!
$ node --test             # runs *.test.js natively!
$ node app.ts             # Node 24 runs .ts natively!
```

- You no longer need `nodemon`, `dotenv`, or `cross-env` packages just for basic dev workflows!

### 2. Native CLI Flags Reference

| Flag / Command | Replaces | Since |
|---|---|---|
| `node --watch` | `nodemon` | v18.11+ |
| `node --env-file=.env` | `dotenv` pkg | v20.6+ |
| `node --run <script>` | Slow `npm run` overhead | v22+ |
| `node --test` | Simple Jest/Mocha setups | v20 LTS |
| `node app.ts` (type strip) | `ts-node` (erasable TS) | v22.6 / v24! |

### 3. Native TypeScript Caveat (Erasable Syntax Only!)

**Type Annotations Erased In-Place (Zero Compile Step):**

```typescript
export function greet(name: string): string {
  return `Hello ${name}`;
}
// Caveat: avoid TS `enum` or `namespace` unless transpiling,
// OR enable tsconfig `erasableSyntaxOnly: true`!
```

### 4. Zero-Dependency CLI Parsing (`util.parseArgs`)

**Built Into `node:util` (Replaces Simple `yargs`):**

```javascript
import { parseArgs } from 'node:util';
const { values } = parseArgs({
  options: { port: { type: 'string', short: 'p' } },
});
```

### 5. Key Takeaways

- ✅ Reach for built-in **`--watch`**, **`--env-file`**, **`--run`**, and **`node:test`** before adding dev dependencies.
- ✅ In TypeScript projects targeting Node 22.6+/24 native execution, write explicit `.ts`/`.mts` imports & avoid TS-only `enum` emit constructs.

---

## Page 3 — ESM vs CommonJS & Interop

*`import`/`export`, `node:` Prefixes, `import.meta.dirname` & `require(esm)` (Node 22/24)*

### 1. Modern ESM (`"type": "module"`) vs Legacy CJS

| Aspect | ESM (Standard Modern JS) | CommonJS (Legacy) |
|---|---|---|
| Syntax | `import` / `export` | `require()` / `module.exports` |
| Loading | Async static graph (Top-level `await`!) | Synchronous dynamic |
| Dir / File Path | `import.meta.dirname` (Node 20.11+!) | `__dirname` / `__filename` |
| Enable Via | `"type": "module"` or `.mjs` | Default or `.cjs` |

### 2. Always Prefix Built-Ins With `node:`!

**Clear, Faster, Prevents NPM Typosquatting Attacks:**

```javascript
import fs from 'node:fs/promises';
import path from 'node:path';
import crypto from 'node:crypto';

// Replace old URL boilerplate cleanly (Node 20.11+):
const cfgPath = path.join(import.meta.dirname, 'cfg.json');
```

### 3. Node 22/24 Game-Changer: `require(esm)` Works!

- ✅ Historically CJS could NEVER `require()` an ESM package without `ERR_REQUIRE_ESM`!
- ✅ Starting in **Node 22.12+ & Node 24**, synchronous `require('./esm-mod.mjs')` works **enabled by default** (unless the ESM uses top-level `await`)!

### 4. ESM Strict Rules Checklist

- ❌ Relative ESM imports MUST include the **file extension**: `import { db } from './db.js'` (NOT `'./db'`)!
- ❌ JSON imports require explicit attribute: `import cfg from './cfg.json' with { type: 'json' }`.

### 5. Key Takeaways

- ✅ Default EVERY new Node project to **`"type": "module"`** and use explicit **`node:`** specifiers (`node:fs/promises`, `node:http`).
- ✅ Use `import.meta.dirname` cleanly instead of `fileURLToPath(import.meta.url)` boilerplate.

---

## Page 4 — `package.json` & Lockfiles

*`npm ci` Deterministic Builds, `exports` Encapsulation, SemVer & Supply-Chain Safety*

### 1. Anatomy of a Production `package.json`

**Modern ESM Service Manifest:**

```json
{
  "name": "orders-api",
  "type": "module",
  "engines": { "node": ">=22.0.0" },
  "scripts": {
    "dev": "node --watch src/index.js",
    "start": "node src/index.js",
    "test": "node --test"
  },
  "dependencies": { "fastify": "^5.0.0" },
  "devDependencies": { "typescript": "^5.7.0" }
}
```

### 2. CI Rule: `npm ci` NEVER `npm install`!

| Command | Behavior |
|---|---|
| `npm install` | May update packages & rewrite `package-lock.json` |
| `npm ci` | Installs EXACT hashes from lockfile; fails on drift! |
| `pnpm install --frozen-lockfile` | Fast hard-linked strict CI install |

> [!NOTE]
> **ALWAYS commit `package-lock.json` / `pnpm-lock.yaml`** on apps — reproducible hashes block unexpected breakage & tampering!

### 3. Encapsulating Internals With `"exports"`

**Restrict Allowed Public Import Paths (Stops Deep Hacks!):**

```json
"exports": {
  ".": { "import": "./dist/index.js" },
  "./utils": { "import": "./dist/utils.js" }
}
// Anyone doing import '.../dist/private.js' -> ERR_PACKAGE_PATH_NOT_EXPORTED!
```

### 4. Understanding Caret `^` vs Tilde `~`

- `^1.2.3` allows `1.x.x` (`< 2.0.0`) updates when regenerating locks (`0.x.y` pins minor!).
- `~1.2.3` allows `1.2.x` patch updates only.
- Exact pins (`1.2.3`) + Dependabot/Renovate offer tightest audit control.

---

## Page 5 — Async JS: Promises & `await`

*Non-Blocking Concurrency, `Promise.all` vs `allSettled`, `util.promisify` & Rejection Safety*

### 1. Avoiding Accidental Sequential Waterfalls

**Parallelize Independent Calls Instead of Await-Await:**

```javascript
// SLOW (200ms + 200ms = 400ms!):
// const u = await getUser(id);
// const o = await getOrders(id);

// FAST (200ms total — both fly at once!):
const [user, orders] = await Promise.all([
  getUser(id),
  getOrders(id),
]);
```

### 2. 4 Promise Combinators Compared

| Method | Resolves / Fails When |
|---|---|
| `Promise.all` | All fulfill; **fails fast** on first rejection |
| `Promise.allSettled` | Always waits for ALL -> `{status, value\|reason}` |
| `Promise.race` | Settles on VERY FIRST (fulfill OR reject -> timeouts!) |
| `Promise.any` | First fulfillment wins (errors only if ALL fail) |

### 3. Wrapping Legacy Callback APIs (`util.promisify`)

**Zero Manual `new Promise(...)` Boilerplate:**

```javascript
import { promisify } from 'node:util';
import { execFile } from 'node:child_process';

const execFileAsync = promisify(execFile);
const { stdout } = await execFileAsync('git', ['--version']);
```

### 4. DEADLY Async Traps To Avoid

- ❌ **`array.forEach(async ...)` DOES NOT AWAIT!** Use `for (const x of items) await ...` (serial) or `Promise.all(items.map(...))` (bounded!).
- ❌ **Unbounded `Promise.all` on 10,000 items** blows DB sockets -> batch or use concurrency cap (`p-limit`)!

---

## Page 6 — `process`, Env & Exit Semantics

*`process.env`, Standard Streams (`stdin`/`stdout`/`stderr`), `exitCode` & Flushing Logs*

### 1. Graceful Exit: `process.exitCode` vs `process.exit()`

**Prefer Setting exitCode So Pending I/O & Logs Flush:**

```javascript
if (!hasValidConfig) {
  console.error('Missing config');
  process.exitCode = 1; // lets stdout/stderr & event loop drain!
  return;
}
// process.exit(1) kills IMMEDIATELY (truncates async logs!)
```

### 2. Core `process` Properties

| Property | Returns / Role |
|---|---|
| `process.env` | String-only env vars (`'false'` is TRUTHY string!) |
| `process.argv` | `[nodeBin, scriptPath, ...userArgs]` |
| `process.cwd()` | Directory where `node` was invoked from |
| `process.memoryUsage()` | `rss`, `heapTotal`, `heapUsed`, `external` |

### 3. Env Type Trap & Standard Streams

- ❌ Every `process.env.X` is a **string or `undefined`**! `Boolean('false') === true` -> ALWAYS compare `=== 'true'` or parse via Zod!

- In Unix CLIs, write primary data output to `process.stdout` and human status/errors to `process.stderr` so pipes (`cmd | jq`) never break!

### 4. Key Takeaways

- ✅ Use **`process.exitCode = 1`** instead of abrupt `process.exit(1)` inside normal shutdown paths.
- ✅ Parse & coerce `process.env` cleanly with Zod on startup (`Boolean`, `Number` traps avoided!).

---

## Page 7 — Event Loop Phases Deep Dive

*Timers -> Poll -> Check (`setImmediate`), Plus Microtask & `process.nextTick` Priority*

> [!TIP]
> `process.nextTick()` + Promises run **between EVERY event loop phase** — a recursive `nextTick()` loop starves the Poll phase and freezes ALL HTTP I/O forever!

### 1. Event Loop Execution Order Diagram

```mermaid
flowchart LR
    N0["1. Timers — setTimeout/Interval"] --> N1["2. Poll Phase! — HTTP/FS I/O Callbacks"]
    N1 --> N2["3. Check Phase — setImmediate()"]
    N2 --> N3["4. Close — socket.on('close')"]
```

> [!NOTE]
> **Microtask Checkpoint:** After EVERY phase & callback, Node drains ALL **`process.nextTick`**, then ALL **`Promise.then` microtasks** before moving on!

### 2. `queueMicrotask` vs `nextTick`

- Prefer standard **`queueMicrotask(fn)`** over legacy `process.nextTick()` in modern portable code unless needed after EventEmitter constructor.

### 3. `setTimeout(0)` vs `setImmediate()` Inside I/O

**Top-Level Order Varies; Inside I/O `setImmediate` Always Wins:**

```javascript
import fs from 'node:fs';
fs.readFile('cfg.json', () => { // executes inside Poll phase!
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate')); // RUNS FIRST!
  Promise.resolve().then(() => console.log('promise')); // #1!
});
```

### 4. Output Guarantee

**Order:**

```text
promise
immediate
timeout
```

### 5. Key Points

- ✅ Microtask queue order: **`process.nextTick` -> `Promise` / `queueMicrotask` -> Next Event Loop Phase**.
- ✅ Because Node spends most idle wait time inside **Poll**, **`setImmediate`** after an I/O callback always fires BEFORE **`setTimeout(..., 0)`**.

---

## Page 8 — Never Block the Event Loop!

*CPU Starvation, `libuv` Thread Pool Bottlenecks (`UV_THREADPOOL_SIZE`) & ReDoS Risks*

> [!TIP]
> One `JSON.parse()` of a 50 MB string OR one `bcrypt.hashSync()` freezes EVERY user's HTTP request on that Node process until finished!

### 1. How Sync Work Freezes Concurrent Traffic

```mermaid
flowchart LR
    N0["User A: Heavy Sync — Blocks Main Loop 2s"] --> N1["Users B, C, D... — Queue Up Behind!"]
    N1 --> N2["Health Checks Fail — K8s Kills Pod!"]
```

| Blocking Culprit | Safe Non-Blocking Alternative |
|---|---|
| `fs.readFileSync` in HTTP handler | `await fs.promises.readFile` or **Stream**! |
| `crypto.pbkdf2Sync` / `bcrypt.hashSync` | `crypto.scrypt` async callback / `worker_threads` |
| Catastrophic Regex `(a+)+$` (ReDoS) | Linear regex, Zod length caps, `re2` pkg |
| Huge `JSON.stringify` / PDF gen | Offload to **`worker_threads`** or BullMQ queue |

### 2. `libuv` Worker Pool (Size = 4!)

- Network HTTP uses OS async sockets (`epoll`).
- **FS (`node:fs`), `crypto.scrypt`, `zlib`, `dns.lookup`** share a 4-thread C++ pool (`UV_THREADPOOL_SIZE=16` up to CPU cores if FS-heavy)!

### 3. Monitoring Event Loop Delay Live

**Measure Real Loop Saturation From `node:perf_hooks`:**

```javascript
import { monitorEventLoopDelay } from 'node:perf_hooks';
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
// Export h.percentile(99) / 1e6 (ms) to Prometheus! (>50ms = trouble)
```

### 4. Key Points

- ✅ Sync `*Sync()` ONLY during app startup!
- ✅ Export `monitorEventLoopDelay` p99.
- ✅ Offload heavy CPU jobs off main thread.

---

## Page 9 — `Buffer` & Binary Data Safety

*Subclasses of `Uint8Array`, `alloc` vs `allocUnsafe` Leak Risk, Base64 & Encoding*

> [!TIP]
> **NEVER use `Buffer.allocUnsafe()` for user-visible output** without overwriting every byte first — unzeroed RAM slabs can leak private keys or previous secrets!

### 1. Creating, Encoding & Comparing Buffers Safely

**Zero-Initialized Allocations & Standard Encodings:**

```javascript
const b1 = Buffer.from('Hello Node', 'utf8');
const b2 = Buffer.alloc(32); // safely zeroed 32 bytes!

const b64 = b1.toString('base64url'); // JWT-safe encoding!
const hex = b1.toString('hex');

// Multi-byte UTF-8 trap: use byteLength, NEVER str.length!
Buffer.byteLength('Hi\u2728', 'utf8'); // 5 bytes, str.length is 3!
```

### 2. Constant-Time Equal

- Compare secret HMAC buffers ONLY with **`crypto.timingSafeEqual(a, b)`** — check `a.length === b.length` first!

### 3. Streaming Partial UTF-8 Chunks Safely (`StringDecoder`)

**Prevent Corrupted Replacement Chars Across TCP Packets:**

```javascript
import { StringDecoder } from 'node:string_decoder';
const dec = new StringDecoder('utf8');
// Holds incomplete multi-byte emoji split between two 64KB chunks!
```

### 4. Web Interop (`Uint8Array`)

- `Buffer` inherits from **`Uint8Array`** — use `TextEncoder` / `Uint8Array` for shared browser + Node code!

### 5. Key Points

- ✅ Use **`Buffer.alloc(n)`** (safe zero-fill), NEVER deprecated `new Buffer()` (critical security risk) or unzeroed `allocUnsafe()` sent to users.
- ✅ Always compute HTTP `Content-Length` with **`Buffer.byteLength(str)`**, never JS `str.length`.

---

## Page 10 — File System (`fs`) & `path` Safety

*Promise APIs, `path.join` vs `resolve`, Preventing `../` Traversal & Atomic Writes*

> [!TIP]
> Always validate user-supplied filenames with `path.resolve(BASE, name).startsWith(BASE + path.sep)` — bare `path.join(BASE, '../../etc/passwd')` escapes easily!

### 1. Async File Operations (`node:fs/promises`)

**Modern Promise FS (No Sync Calls In Request Handlers!):**

```javascript
import fs from 'node:fs/promises';
import path from 'node:path';

await fs.mkdir('uploads/2026', { recursive: true });
const txt = await fs.readFile('cfg.json', 'utf8');
const entries = await fs.readdir('logs', { withFileTypes: true });
// Recursive delete cleanly: fs.rm(dir, { recursive: true, force: true })
```

### 2. Avoid `existsSync` TOCTOU!

- ❌ Don't check `exists()` before `readFile()` (race condition!) — just `readFile()` and catch `err.code === 'ENOENT'`!

### 3. Path Traversal Defense & `join` vs `resolve`

**Safely Confining User File Lookups Strictly Inside Upload Dir:**

```javascript
const ROOT = path.resolve('/srv/uploads');
const target = path.resolve(ROOT, userPath);
if (!target.startsWith(ROOT + path.sep)) {
  throw new Error('403 Path Traversal Blocked');
}
// Tip: path.join('/a', '/b') -> '/a/b'; path.resolve('/a', '/b') -> '/b'!
```

### 4. Atomic Config Write

- Write temp file `cfg.tmp`, then `fs.rename('cfg.tmp', 'cfg.json')` so readers never see half-written JSON!

### 5. Key Points

- ✅ Use **`node:fs/promises`** for config/small files and **Streams (`createReadStream`)** for large uploads/downloads.
- ✅ Sanitize untrusted file paths via **`path.resolve` prefix check** (`fs.realpath` if symlinks could exist!).

---

## Page 11 — `EventEmitter` & `AbortSignal`

*Unbound `'error'` Crash Rule, Memory Leak Listeners, `events.once` & Cancellation*

> [!TIP]
> If an `EventEmitter` emits `'error'` and has **ZERO error listeners**, Node crashes the ENTIRE process immediately — always attach `.on('error', handler)`!

### 1. Safe EventEmitter Usage & Promise Interop (`events.once`)

**Safe Error Listener + Promisified Single Event With Timeout:**

```javascript
import { EventEmitter, once } from 'node:events';
const bus = new EventEmitter();
bus.on('error', (err) => log.error({ err }, 'bus error')); // MUST HAVE!

// Cleanly await one event with cancellation signal:
const ac = new AbortController();
setTimeout(() => ac.abort(), 3000);
const [payload] = await once(bus, 'ready', { signal: ac.signal });
```

### 2. MaxListeners Warning!

- ❌ `MaxListenersExceededWarning` (>10 listeners) means a per-request listener wasn't removed with `.off()` -> **RAM leak**!

### 3. Modern Auto-Cleanup via `{ signal }` Option

- ✅ **AbortController Everywhere:** Pass `{ signal }` to `fetch()`, `fs.watch()`, `setTimeout` (`node:timers/promises`), and `EventEmitter` (`EventTarget.addEventListener('ev', fn, { signal })`) — one `ac.abort()` cleans up ALL listeners at once!

### 4. `EventTarget` vs `EventEmitter`

- `EventEmitter` is faster & rich in Node APIs; standard `EventTarget` runs identically in Browsers + Deno + Node!

### 5. Key Points

- ✅ ALWAYS register **`.on('error', ...)`** on every stream, socket, child process & custom `EventEmitter`.
- ✅ Detach request-scoped listeners or bind **`{ signal }`** so heap objects don't leak across requests.

---

## Page 12 — Streams & `pipeline()`

*Constant-Memory Large I/O, Why `.pipe()` Leaks & Built-In Backpressure Handling*

> [!TIP]
> **NEVER use `src.pipe(dst)` in production** — `.pipe()` does NOT forward errors or destroy failed streams, silently leaking file descriptors! Always use `stream/promises.pipeline()`!

### 1. Safe Zero-Leak Gzip Stream Pipeline (`stream/promises`)

**Handles Backpressure + Errors + Stream Cleanup Automatically:**

```javascript
import { pipeline } from 'node:stream/promises';
import fs from 'node:fs';
import zlib from 'node:zlib';

// Streams a 5 GB file using only ~64 KB RAM:
await pipeline(
  fs.createReadStream('access.log'),
  zlib.createGzip(),
  fs.createWriteStream('access.log.gz')
);
```

### 2. Why Backpressure Matters

- If fast disk reads 500 MB/s while slow client downloads 2 MB/s, `pipeline()` automatically **pauses reading** when writable `highWaterMark` fills!

### 3. Async Iteration Over Readable Streams (`for await...of`)

**Clean Line-By-Line File Processing Without Buffering All RAM:**

```javascript
import readline from 'node:readline/promises';
const rl = readline.createInterface({ input: fs.createReadStream('big.csv') });
for await (const line of rl) {
  await processRow(line);
}
```

### 4. Web Streams (`ReadableStream`)

- `fetch().body` returns a Web `ReadableStream`; bridge via `Readable.fromWeb(res.body)` seamlessly!

### 5. Key Points

- ✅ Use **`stream/promises.pipeline(...)`** everywhere instead of raw `.pipe()`.
- ✅ Compose async generators seamlessly (`Readable.from(asyncGen)` or passing generator functions straight into `pipeline()`!).

---

## Page 13 — HTTP Clients: `fetch()` & Undici

*Native Global `fetch`, `AbortSignal.timeout()`, Status Checks & Undici Keep-Alive*

> [!TIP]
> `fetch()` does NOT reject on HTTP 404 or 500 AND has NO default timeout — ALWAYS check `if (!res.ok)` AND pass `signal: AbortSignal.timeout(5000)`!

### 1. Production-Hardened Outbound `fetch()` Wrapper

**Timeout + Non-2xx Throw + JSON Body Drain:**

```javascript
const res = await fetch('https://api.example.com/v1/items', {
  signal: AbortSignal.timeout(5000), // auto-cancels after 5s!
  headers: { Accept: 'application/json' },
});
if (!res.ok) {
  const msg = await res.text(); // drain body cleanly!
  throw new Error(`HTTP ${res.status}: ${msg}`);
}
const data = await res.json();
```

### 2. Always Drain Body!

- ❌ Ignoring `res.body` on an error response prevents **Undici socket reuse** until GC runs (`await res.body?.cancel()`).

### 3. High-Throughput Internal Calls (`undici.Pool`)

**When Calling One Microservice At Thousands of RPS:**

```javascript
import { Pool } from 'undici'; // powers global fetch natively!
const pool = new Pool('http://inventory.internal:8080', { connections: 50 });
const { statusCode, body } = await pool.request({ path: '/stock', method: 'GET' });
```

### 4. Combine Signals Easily

- `AbortSignal.any([req.signal, AbortSignal.timeout(5000)])` (Node 20+) aborts outbound calls when either client disconnects OR timeout hits!

### 5. Key Points

- ✅ No need for `node-fetch` or `axios` for simple requests — native global `fetch` is powered by high-speed **Undici**.
- ✅ Always enforce **`AbortSignal.timeout(ms)`** + explicit **`!res.ok`** checks on every external call.

---

## Page 14 — HTTP Servers: Fastify vs Express

*Node `http` Defaults & Timeouts, Express 5 Async Support vs Schema-Validated Fastify*

> [!TIP]
> Always inspect **slowloris & proxy timeouts** on Node `http.Server`: set **`server.keepAliveTimeout`** slightly HIGHER than your AWS ALB/Nginx idle timeout (`65s` > `60s`) to prevent random `502 Bad Gateway` errors!

### 1. Fastify (Modern High-Throughput) vs Express 5

| Aspect | Fastify v5 | Express v5 (2024) |
|---|---|---|
| Native `async` Error Handling | Yes (Built-in) | Yes in v5! (v4 needed try/catch) |
| JSON Schema Validation / Speed | Built-in Ajv + fast-json (~2-3x RPS) | Manual (`zod` middleware) |
| Built-in Pino Logging | Yes (`logger: true`) | Add `pino-http` manually |
| Middleware Ecosystem | Encapsulated plugins | Largest legacy ecosystem |

### 2. ALB 502 Fix (`keepAliveTimeout`)

**Beat LB 60s Idle Close:**

```javascript
srv.keepAliveTimeout = 65_000;
srv.headersTimeout = 66_000;
```

### 3. Clean Fastify Type-Safe Route Handler

**Automatic Schema Validation + Structured Error Serialization:**

```javascript
import Fastify from 'fastify';
const app = Fastify({ logger: true, bodyLimit: 1_048_576 });

app.get('/health', async () => ({ status: 'ok' }));
await app.listen({ port: 3000, host: '0.0.0.0' }); // 0.0.0.0 for Docker!
```

### 4. Listen on `0.0.0.0`!

- ❌ Fastify defaults to `127.0.0.1`! Always bind **`host: '0.0.0.0'`** inside Docker containers or health checks get connection refused!

### 5. Key Points

- ✅ Cap incoming request payload size (`express.json({ limit: '100kb' })` or Fastify `bodyLimit`) to prevent RAM DoS.
- ✅ If behind Nginx/AWS ALB, set **`keepAliveTimeout = 65_000`** (`> 60s` proxy idle) and `headersTimeout = 66_000` cleanly!

---

## Page 15 — REST Validation & Error Shapes

*Boundary Validation With Zod, RFC 9457 Problem Details & Idempotency Keys*

> [!TIP]
> Parse — NEVER merely validate — request bodies with **Zod** (`schema.safeParse(req.body)`): Zod strips unknown properties automatically, blocking Mass Assignment vulnerabilities!

### 1. Stripping Extra Fields & Enforcing Schema With Zod

**Stop Mass Assignment (`role: 'admin'`) Cleanly At HTTP Edge:**

```typescript
import { z } from 'zod';
const CreateOrder = z.object({
  sku: z.string().min(1).max(40),
  qty: z.number().int().min(1).max(99),
});
const res = CreateOrder.safeParse(req.body);
if (!res.success) return reply.code(400).send({ errors: res.error.flatten() });
// res.data ONLY contains `{ sku, qty }` — unknown fields stripped!
```

### 2. Idempotency Keys

- For payments/orders, read **`Idempotency-Key`** header + save status/response in Redis for 24h so network retries never double-charge!

### 3. Consistent Problem JSON + Error Codes Table

| HTTP Status | Meaning | Include Stack Trace? |
|---|---|---|
| `400` / `422` | Bad JSON syntax / schema validation fail | Field errors yes, stack NO |
| `401` vs `403` | Unauthenticated vs Forbidden (wrong role) | Generic message |
| `409` / `429` | Conflict (duplicate email) / Rate Limited | Include `Retry-After` on 429 |
| `500` | Unexpected internal crash | NEVER leak SQL/stack in prod! |

### 4. RFC 9457 Error Body

**Uniform Client Error Format:**

```json
{
  "status": 422,
  "title": "Invalid Order",
  "requestId": "req_91a"
}
```

### 5. Key Points

- ✅ Always validate `params`, `query`, AND `body` at the boundary with Zod/TypeBox before passing into business logic.
- ✅ Never expose database errors, stack traces, or internal env names in production HTTP 500 JSON responses.

---

## Page 16 — API Hardening, CORS & Limits

*Helmet Headers, Strict CORS Allowlists, `trust proxy` Trap & Token-Bucket Rate Limits*

> [!TIP]
> **CORS TRAP:** Setting **`origin: '*'`** together with **`credentials: true`** is rejected by browsers — and blindly echoing `req.headers.origin` lets ANY malicious site steal authenticated cookies!

### 1. Safe CORS Allowlist + Helmet + `trust proxy`

**Express/Fastify Security Baseline Behind Reverse Proxy:**

```javascript
app.set('trust proxy', 1); // MUST set behind ALB/Nginx for real req.ip!
app.use(helmet());         // X-Frame-Options, HSTS, X-Content-Type-Options
app.use(cors({
  origin: ['https://app.acme.com', 'https://admin.acme.com'],
  credentials: true,
}));
```

### 2. `trust proxy` Trap!

- ❌ Without `trust proxy`, `req.ip` is always the Nginx LB IP — one rate-limited bot bans **EVERY user on Earth**!

### 3. Distributed Rate Limiting Strategy

- ✅ **Single container:** In-memory sliding window (`@fastify/rate-limit`) works fast.
- ✅ **Multi-pod Kubernetes/cluster:** Back `@fastify/rate-limit` / `rate-limiter-flexible` with **Redis** so attackers can't multiply quotas across pods!
- ✅ **Tighten sensitive routes:** Apply strict limits (`5 req / 15 min`) specifically on `/login`, `/forgot-password`, and OTP verify endpoints.

### 4. Disable Fingerprint

- Hide `X-Powered-By: Express` (`app.disable('x-powered-by')` or `helmet()`) cleanly.

### 5. Key Points

- ✅ Set **`trust proxy`** accurately to the hop count (`1` for ALB/Cloudflare) before reading client IPs.
- ✅ Whitelist exact origins in **CORS**; protect auth endpoints with **Redis-backed rate limiting**.

---

## Page 17 — Cryptography & Auth (`node:crypto`)

*Built-In `crypto.scrypt`, Argon2id, `timingSafeEqual`, CSPRNG Tokens & JWT Refresh Flows*

> [!TIP]
> Use **`crypto.scrypt`** (built cleanly into `node:crypto`!) or **Argon2id** for passwords — NEVER bare SHA-256 (`createHash('sha256')`), which GPUs crack at billions/sec!

### 1. Zero-Dep Secure Password Hashing With `crypto.scrypt`

**Per-User 16-Byte Salt + Timing-Safe Constant Comparison:**

```javascript
import crypto from 'node:crypto';
import { promisify } from 'node:util';
const scryptAsync = promisify(crypto.scrypt);

async function hashPw(pw) {
  const salt = crypto.randomBytes(16).toString('hex');
  const derived = await scryptAsync(pw, salt, 64);
  return `${salt}:${derived.toString('hex')}`;
}
// Verify MUST use crypto.timingSafeEqual(bufA, bufB)!
```

### 2. Safe Random Tokens

**NEVER Math.random():**

```javascript
crypto.randomUUID();
crypto.randomBytes(32).toString('base64url');
```

### 3. JWT vs Stateful Sessions Trade-Offs

| Strategy | Strength | Critical Safeguard |
|---|---|---|
| Short Access JWT (15m) + Redis Refresh | Fast stateless APIs + revocable | Rotate refresh tokens; verify `alg` explicitly! |
| Opaque Cookie + Redis Session Store | Instant global logout / ban | `HttpOnly`, `Secure`, `SameSite=Lax` cookies |
| API Keys (`sk_live_...`) | 3rd-party B2B automation | Store ONLY `sha256(key)` in DB, show raw ONCE |

### 4. Verify JWT `alg`!

- ❌ Use **`jose`** library and enforce expected `algorithms: ['EdDSA']` / `['HS256']` cleanly!

### 5. Key Points

- ✅ Passwords -> **`argon2id` or async `crypto.scrypt`**; tokens/MACs -> **`crypto.randomBytes`** + **`timingSafeEqual`**.
- ✅ Hash API keys & password-reset tokens in the database just like secrets so a read-only SQL leak cannot replay them!

---

## Page 18 — Worker Threads & Child Process

*Offloading Heavy CPU via `worker_threads` Pools & Safe `execFile` Without Shell Injection*

> [!TIP]
> Spawning a brand-new `new Worker(...)` on every HTTP request costs ~30-50 ms + RAM! Use a bounded pool library like **`piscina`** for parallel CPU tasks.

### 1. Offloading Heavy CPU Work (`node:worker_threads`)

**Shared V8 Isolates Communicate Via Typed Structured Clone:**

```javascript
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';
if (isMainThread) {
  // In production wrap inside pooled piscina worker:
  const w = new Worker(new URL(import.meta.url), { workerData: payload });
  w.on('message', (res) => console.log('Computed:', res));
} else {
  parentPort.postMessage(heavyImageResize(workerData));
}
```

### 2. Workers vs Child Proc

- **Worker Threads:** Same PID, lighter RAM, handles JS CPU crunching.
- **Child Process:** Separate OS PID for external binaries (`ffmpeg`, `python`).

### 3. CRITICAL Security: `execFile` / `spawn` vs Unsafe `exec`!

**NEVER Pass Shell Strings With User Data (Command Injection!):**

```javascript
// DANGEROUS (runs `/bin/sh -c` -> `; rm -rf /` succeeds!):
// exec(`convert ${userFile} out.png`);

// SAFE (passes argv array straight to OS execve, NO shell!):
await execFileAsync('convert', [userFile, 'out.png'], { timeout: 10_000 });
```

### 4. Always Cap Timeouts!

- ✅ Set `{ timeout, maxBuffer }` on subprocesses so hung binaries never exhaust server memory/PIDs.

### 5. Key Points

- ✅ Use pooled **`worker_threads`** (`piscina`) for CPU tasks — NEVER spawn unbounded workers per request.
- ✅ Invoke OS binaries ONLY with **`execFile` / `spawn` (without `shell: true`)** so user arguments cannot break out of quotes.

---

## Page 19 — Redis Caching & Job Queues

*Cache-Aside Pattern, `KEYS *` Outage Trap & Reliable Async Retries With BullMQ*

> [!TIP]
> **NEVER run `redis.keys('*')` in production** — Redis is single-threaded and `KEYS *` freezes every connected server! Always use non-blocking **`SCAN`** + TTL expiration.

### 1. Asynchronous Background Architecture (API -> Redis -> Worker)

```mermaid
flowchart LR
    N0["POST /exports — Fast Validation"] --> N1["queue.add('pdf') — 202 Accepted (4ms)"]
    N1 --> N2["BullMQ Worker Pod — Retries + Backoff"]
    N2 --> N3["Complete -> Email — Or Push Webhook"]
```

**Decouple Slow Emails, Webhooks & Exports From HTTP Response:**

```javascript
import { Queue, Worker } from 'bullmq';
const q = new Queue('emails', { connection: redis });
await q.add('welcome', { userId }, { attempts: 5, backoff: { type: 'exponential', delay: 2000 } });
```

### 2. Why Queues Win

- ✅ Survives server restarts cleanly inside Redis.
- ✅ Caps DB concurrency automatically via worker `concurrency`!

### 3. Cache-Aside Pattern + Pitfall Guards

- ✅ **Always set `EX` TTL (`redis.set(k, v, 'EX', 300)`)**: prevent unbounded Redis OOM eviction crashes.
- ✅ **Set `maxRetriesPerRequest: null`** strictly on **BullMQ** Redis connections (per official BullMQ requirement) while failing fast (`timeout`) on HTTP read-cache Redis clients!

### 4. Graceful Degrade!

- Attach `.on('error')` on Redis clients — if read cache blips, log and fall back cleanly to primary DB rather than crashing!

### 5. Key Points

- ✅ Keep HTTP responses sub-100ms by enqueuing slow PDF/email/webhook work into **BullMQ**.
- ✅ Always attach `.on('error')` + bounded **TTL** + `SCAN` instead of `KEYS` on Redis clients.

---

## Page 20 — Databases & Connection Pooling

*Singleton Pools, Parameterized Queries, Clean `try/finally` Transactions & N+1 Fixes*

> [!TIP]
> **CRITICAL POOL RULE:** Create ONE shared `Pool` on app startup (never inside a route handler!) — and ALWAYS `client.release()` inside **`finally`** after manual `pool.connect()` transactions!

### 1. Safe Postgres Transaction Helper (`node-postgres` `pg`)

**Zero-Leak Pool Checkout With Guaranteed Rollback & Release:**

```javascript
const pool = new pg.Pool({ connectionString: env.DATABASE_URL, max: 20 });

export async function withTx(fn) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const res = await fn(client);
    await client.query('COMMIT');
    return res;
  } catch (err) { await client.query('ROLLBACK'); throw err; }
  finally { client.release(); } // ALWAYS runs!
}
```

### 2. SQL Injection Guard!

- ❌ NEVER interpolate JS strings into SQL: use `client.query('SELECT * FROM u WHERE id=$1', [id])`!

### 3. Picking Your Data Access Layer in Node

| Tool | Strengths | Watch Out For |
|---|---|---|
| **Drizzle ORM** | SQL-like, tiny 0-runtime overhead, great joins | Keep migrations reviewable |
| **Prisma** | Polished schema migrations & DX | Watch `include` pulling huge rows |
| **`pg` / `mongodb` driver** | Maximum control & performance | Type/map DTO results manually cleanly |

### 4. Query Timeouts!

- Set `statement_timeout: 5000` on PG pool so runaway SQL cannot lock connections forever!

### 5. Key Points

- ✅ Initialize DB/ORM **pools once at module boot**, reuse everywhere, and **`await pool.end()` cleanly on SIGTERM**.
- ✅ For batch loops, replace N+1 `await query()` loops with single **`WHERE id = ANY($1)`** or Drizzle/SQL joins.

---

## Page 21 — Graceful Shutdown (`SIGTERM`)

*Zero-Drop Kubernetes Rollouts, Draining Active HTTP Requests & Closing DB Pools*

> [!TIP]
> Docker/Kubernetes sends **`SIGTERM`** and waits ~30 seconds before sending uncatchable `SIGKILL` — trap `SIGTERM` cleanly so in-flight payments finish instead of returning HTTP 502!

### 1. Graceful Zero-Drop Shutdown Flow

```mermaid
flowchart LR
    N0["Receive SIGTERM — Mark ready=false"] --> N1["server.close() — Stop New Conns"]
    N1 --> N2["Finish In-Flight — Active Requests"]
    N2 --> N3["Close DB & Redis — Exit cleanly (0)"]
```

**Production Shutdown Orchestration With Safety Timeout:**

```javascript
let shuttingDown = false;
async function shutdown(sig) {
  if (shuttingDown) return;
  shuttingDown = true;
  setTimeout(() => process.exit(1), 15_000).unref(); // fail-safe!
  await new Promise((r) => server.close(r));
  await Promise.allSettled([pool.end(), redis.quit()]);
  process.exitCode = 0;
}
process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

### 2. `.unref()` Trick!

- Calling `.unref()` on the 15s safety `setTimeout` stops that timer from keeping Node alive once DB pools finish closing in 200ms!

### 3. Why `/readyz` Fails First During Shutdown

- ✅ Return `503 Service Unavailable` from `/readyz` immediately when `shuttingDown === true`, letting load balancers stop routing new traffic while old requests finish.
- ✅ In Node 18.2+, `server.closeIdleConnections()` drops idle keep-alive sockets safely while keeping active requests alive!

### 4. Docker `npm` PID 1 Bug!

- ❌ `CMD ["npm", "start"]` swallows `SIGTERM` inside Docker — ALWAYS run `CMD ["node", "src/index.js"]` cleanly!

---

## Page 22 — Native Testing (`node:test`)

*Zero-Dependency Suites, `node:assert/strict`, Built-In `mock.timers` & Coverage*

> [!TIP]
> Node 20+ ships a complete built-in test runner (`describe`, `it`, hooks, spies, `mock.timers`, `--experimental-test-coverage`) — skip heavy third-party test setup on microservices!

### 1. Writing Clean Unit Tests Without External Frameworks

**math.test.js (`node --test` Discovers Automatically):**

```javascript
import { describe, it, mock } from 'node:test';
import assert from 'node:assert/strict';

describe('pricing', () => {
  it('calculates total with tax', async (t) => {
    const fetchTax = t.mock.fn(async () => 0.1);
    assert.equal(await calc(100, fetchTax), 110);
    assert.equal(fetchTax.mock.callCount(), 1);
  });
});
```

### 2. Always Strict Assert!

- Import `node:assert/strict` (NOT loose `node:assert`) so `assert.equal(1, '1')` properly fails!

### 3. Time-Travel Timer Mocking (`mock.timers`)

**Test Retry Delays & Expiries in Zero Milliseconds:**

```javascript
t.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
// Trigger async backoff, then advance clock cleanly:
t.mock.timers.tick(5000); // zero real wall-clock wait!
```

**Terminal — CLI Commands For Testing & Native Coverage:**

```bash
$ node --test --watch
$ node --test --experimental-test-coverage src/**/*.test.js
```

### 4. Vitest vs `node:test`?

- ✅ Use **`node:test`** for pure Node APIs/CLIs (zero deps, blazing startup); use **Vitest** when sharing TS aliases or React DOM tests.

### 5. Key Points

- ✅ Always use `node:assert/strict` (`deepEqual`, `rejects`) for safe deep object & async error assertions.
- ✅ Test pure domain logic fast; reset mocks cleanly via `t.mock` per test scope.

---

## Page 23 — Integration & HTTP Mocking

*Fastify `.inject()`, `undici.MockAgent` HTTP Interception & Real Testcontainers DBs*

> [!TIP]
> Stop mocking SQL ORMs with fake arrays — spin up a real **Postgres / Redis Testcontainer** in CI (~2 seconds) so migrations, constraints & race bugs are caught for real!

### 1. Zero-Socket Route Testing (Fastify `.inject()` / Supertest)

**Full HTTP Dispatch + Validation Without Opening TCP Ports:**

```javascript
const res = await app.inject({
  method: 'POST',
  url: '/v1/orders',
  payload: { sku: 'KB-1', qty: 2 },
});
assert.equal(res.statusCode, 201);
assert.equal(res.json().sku, 'KB-1');
```

### 2. Why `.inject()` Wins

- ✅ Zero `EADDRINUSE` port conflicts when running parallel test files cleanly!

### 3. Intercepting Outbound `fetch()` With `undici.MockAgent`

**Zero External Network Flakiness in Tests:**

```javascript
import { MockAgent, setGlobalDispatcher } from 'undici';
const mockAgent = new MockAgent();
mockAgent.disableNetConnect(); // fails ANY unexpected external HTTP call!
setGlobalDispatcher(mockAgent);
mockAgent.get('https://api.stripe.com').intercept({ path: '/v1/charges', method: 'POST' })
  .reply(200, { id: 'ch_123' });
```

### 4. Disable Net Connect!

- ✅ `disableNetConnect()` guarantees CI tests NEVER accidentally hit live Stripe or Slack endpoints!

### 5. Key Points

- ✅ Build factory helpers (`buildApp(deps)`) cleanly separating server setup from `app.listen()` for fast parallel `.inject()` tests.
- ✅ Use **`testcontainers`** for real SQL/Redis constraint verification rather than brittle ORM unit mocks.

---

## Page 24 — Logging & `AsyncLocalStorage`

*Fast JSON Logs With `pino`, Secret Redaction & Passing Trace IDs Without Prop Drilling*

> [!TIP]
> `node:async_hooks` **`AsyncLocalStorage`** gives Node async contexts a thread-local request store — inject `requestId` ONCE at HTTP entry and every deep helper logs it automatically!

### 1. High-Speed Structured Logging With `pino` + Redaction

**5x-10x Faster Than Winston; Native Secret Masking:**

```javascript
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', '*.password', '*.token'],
});
logger.info({ orderId: 42, cents: 1990 }, 'order paid');
```

### 2. Never `console.log` in API!

- ❌ Unstructured `console.log` drops log levels, slows I/O synchronously & can't be filtered in Datadog/ELK!

### 3. Automatic `requestId` Across Async Calls (`AsyncLocalStorage`)

**No Manual `ctx` Passing Through 12 Function Layers:**

```javascript
import { AsyncLocalStorage } from 'node:async_hooks';
export const reqStore = new AsyncLocalStorage();

// In middleware:
app.use((req, res, next) => reqStore.run({ reqId: crypto.randomUUID() }, next));

// Anywhere inside deep DB/service call:
const { reqId } = reqStore.getStore() ?? {};
```

### 4. Auto-Mix Into Pino

- `pino({ mixin: () => reqStore.getStore() ?? {} })` stamps EVERY log line with `reqId` automatically!

### 5. Key Points

- ✅ Always redact `authorization`, cookies, tokens, and PII fields in `pino` config.
- ✅ Bind request metadata ONCE via **`AsyncLocalStorage`** rather than polluting domain function signatures.

---

## Page 25 — Observability & Health Probes

*`/healthz` Liveness vs `/readyz` Readiness, OpenTelemetry Auto-Spans & Prometheus Metrics*

> [!TIP]
> NEVER run `SELECT 1` inside Kubernetes **`/healthz` (liveness)** — if Postgres blinks for 5s, K8s restarts ALL your API pods in a death spiral! Check DB dependencies ONLY in **`/readyz`**!

### 1. Separating Liveness (`/healthz`) vs Readiness (`/readyz`)

| Endpoint | Purpose | What To Check |
|---|---|---|
| `GET /healthz` | Is Node process deadlocked / crashed? | Immediate `200 OK` (`{ok:true}` — NO DB!) |
| `GET /readyz` | Should load balancer send HTTP traffic here? | Not shutting down + DB/Redis `SELECT 1` |
| `GET /metrics` | Prometheus scrape endpoint (internal port!) | HTTP latency, event loop lag, heap RSS |

### 2. Built-In Event Loop Lag

- `perf_hooks.monitorEventLoopDelay()` alerts BEFORE latency spikes hit customer SLAs!

### 3. Zero-Touch OpenTelemetry Tracing Hook (`--import`)

**Terminal — Pre-Load OTel Instrumentation Before ESM App Boots:**

```bash
$ node --import ./telemetry.mjs dist/server.js
# Automatically traces HTTP, Fetch, Fastify/Express, PG & Redis spans!
```

### 4. Why `--import` Matters

- In ESM apps, OpenTelemetry MUST load BEFORE `server.js` via **`--import`** (Node 20.6+) to hook `http` & `pg` cleanly!

### 5. Key Points

- ✅ Split **`/healthz`** (process alive) cleanly from **`/readyz`** (dependencies healthy & not draining).
- ✅ Expose `/metrics` ONLY on private/internal network interfaces cleanly.

---

## Page 26 — Memory Leaks & Profiling

*V8 Heap Snapshots, `--max-old-space-size`, Flamegraphs (`--cpu-prof`) & Top Leak Causes*

> [!TIP]
> Find 95% of Node memory leaks via the **3-Snapshot Rule**: trigger heap snapshot #1, run load, #2, run load, #3 -> diff objects allocated between #1 and #2 that STILL survive in #3!

### 1. Built-In Zero-Dependency CPU & Heap Profiling

**Terminal — Capture Profiles Right From Built-In V8 Flags!:**

```bash
$ node --cpu-prof --heap-prof server.js   # writes .cpuprofile/.heapprofile
$ node --inspect=127.0.0.1:9229 server.js # attach Chrome DevTools!
```

**Capture On-Demand Heap Snapshot Safely Over Internal Signal:**

```javascript
import v8 from 'node:v8';
// Caution: momentarily pauses event loop while writing file!
const path = v8.writeHeapSnapshot();
```

### 2. Never Bind `0.0.0.0:9229`!

- ❌ NEVER expose `--inspect=0.0.0.0:9229` on public servers — attackers get instant Remote Code Execution!

### 3. Most Frequent Real-World Node.js Leaks

| Leak Pattern | Clean Fix |
|---|---|
| Unbounded `Map` / module-level cache array | Use bounded **LRU Cache** (`max` entries + TTL) |
| Per-request `.on('ev')` listeners on shared emitter | Remove listener, use `.once()`, or `{ signal }` |
| Global closures pinning huge request Buffers | Avoid saving `req` references globally; clear timers |

### 4. Container OOM Fix

- In 1 GiB containers, set `--max-old-space-size=768` so V8 runs full GC cleanly BEFORE Linux cgroup OOM kills Node!

### 5. Key Points

- ✅ Use **`--cpu-prof`** / **Clinic.js** to pinpoint hot JSON/regex bottlenecks instead of guessing.
- ✅ Inspect **Heap RSS growth** under soak tests + cap JS heap at ~75-80% of container memory limit.

---

## Page 27 — Scaling Across Cores & Pods

*Stateless Horizontal Pods (Kubernetes) vs `node:cluster` & Why In-Memory State Breaks*

> [!TIP]
> In Kubernetes / Docker ECS, run **ONE Node process per container** and scale **multiple single-vCPU pods** rather than running `cluster`/PM2 inside a big container!

### 1. Single-Process Pod Scaling vs `node:cluster`

| Pattern | Where Best Used | Caveat |
|---|---|---|
| **Multiple 1-vCPU Containers (K8s)** | Modern Cloud / ECS / Fly | Needs external Redis for sessions/rate limits |
| **`node:cluster` / PM2** | Bare VM / VPS (no orchestrator) | Extra process manager inside single OS |
| **`worker_threads`** | Shared-RAM CPU crunching | Keep single HTTP socket owner clean |

### 2. Stateless Rule!

- ❌ Any `const cache = new Map()` or `reqCount++` breaks immediately once you scale to 2+ processes!

### 3. What Moves Out When Scaling Beyond 1 Instance

- **Sessions & Auth:** -> Redis / Signed JWT
- **WebSocket PubSub:** -> Redis Adapter
- **Rate Limits:** -> Redis Counters
- **User Uploads:** -> S3 / Cloudflare R2
- **Background Cron:** -> Single Queue Worker
- **ISR / Hot Cache:** -> Redis Cache

### 4. Key Points

- ✅ 1 Node PID per container in K8s/Docker.
- ✅ Store ALL mutable runtime state externally (Postgres/Redis/S3).
- ✅ Run scheduled cron jobs outside HTTP pods!

---

## Page 28 — Real-Time: SSE vs WebSockets

*Lightweight One-Way `text/event-stream` vs Bidirectional `ws`, Heartbeats & Disconnects*

> [!TIP]
> For live dashboards, AI token streaming & notifications (server -> browser only), **Server-Sent Events (SSE)** beats WebSockets: runs over plain HTTP with auto-reconnect built right into browsers!

### 1. Choosing Between SSE & WebSockets

| Criteria | Server-Sent Events (SSE) | WebSockets (`ws` / Socket.IO) |
|---|---|---|
| Direction | Server -> Client only | Full Bidirectional (Chat, Games) |
| Protocol / Proxy Compat | Plain HTTP (`200 OK`) | Needs Upgrade + WS LB config |
| Browser Auto-Reconnect | Built-in `EventSource`! | Implement manually / use Socket.IO |
| Multi-Pod Fan-Out | Redis Pub/Sub -> HTTP stream | Redis Adapter (`@socket.io/redis-adapter`) |

### 2. Cleanup Dead Clients!

- ❌ Always listen to **`req.on('close', ...)`** in SSE & unsubscribe listeners — otherwise zombie connections leak RAM!

### 3. Minimal Dependency-Free Node SSE Stream

**AI Token / Live Feed Stream Over Standard HTTP:**

```javascript
res.writeHead(200, {
  'Content-Type': 'text/event-stream',
  'Cache-Control': 'no-cache, no-transform',
  Connection: 'keep-alive',
});
const hb = setInterval(() => res.write(': ping\n\n'), 20_000);
req.on('close', () => clearInterval(hb));
// Send event cleanly: res.write(`data: ${JSON.stringify(ev)}\n\n`);
```

### 4. Heartbeat Pings!

- ✅ Send `: ping\n\n` (SSE) or `ws.ping()` every 20-30s so idle Nginx/Cloudflare proxies don't sever quiet streams!

---

## Page 29 — TypeScript in Modern Node

*`NodeNext` Resolution, Strict `tsconfig.json`, Native Type Stripping vs `tsx`/`tsc`*

> [!TIP]
> Set **`"module": "NodeNext"`** + **`"moduleResolution": "NodeNext"`** cleanly in Node backend `tsconfig.json` and enable `noUncheckedIndexedAccess: true`!

### 1. Modern Node Backend `tsconfig.json` Baseline

**Targets Modern LTS V8 + Strict Safety Guarantees:**

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true,
    "outDir": "dist"
  }
}
```

### 2. Why `noUncheckedIndexedAccess`

- ✅ Makes `arr[0]` and `dict[k]` include **`undefined`**, forcing safe bounds/null checks!

### 3. TypeScript Execution Options Compared

| Method | Best For | Typechecks At Run? |
|---|---|---|
| `tsc` -> `node dist/index.js` | Production Docker Containers! | Yes at build (fastest boot!) |
| `node src/index.ts` (Node 24) | CLIs, scripts & erasable TS | Run `tsc --noEmit` in CI! |
| `tsx watch src/index.ts` | Rich dev DX with path aliases | Run `tsc --noEmit` separately |

### 4. `import type` Cleanliness

- Mark type-only imports **`import type { User }`** so Node type-stripping & bundlers erase them cleanly!

### 5. Key Points

- ✅ Compile to clean JS (`dist/`) via `tsc` in Docker production images — faster startup & zero TypeScript compiler dependency at runtime!
- ✅ Pair **`tsx` / Node 24 native TS** with **`tsc --noEmit`** in CI so type errors still fail builds.

---

## Page 30 — Security & Supply-Chain Defense

*Node Permission Model (`--permission`), Prototype Pollution, Lockfiles & Dep Hygiene*

> [!TIP]
> Most Node security breaches come from **compromised npm packages or untrusted JSON payloads** — inspect PR diff changes to `package-lock.json` and run `npm ci --ignore-scripts` in untrusted CI!

### 1. Runtime Permission Model (Stable `--permission` in Node 22/24)

**Terminal — Restrict Unintended File/Child-Process Access At Runtime:**

```bash
$ node --permission --allow-fs-read=/app/data --allow-fs-write=/tmp app.js
# Throws ERR_ACCESS_DENIED if compromised pkg tries reading ~/.ssh!
```

### 2. Disable Postinstall Scripts

- Set `ignore-scripts=true` in `.npmrc` when auditing unknown repos so malicious `preinstall` hooks never run!

### 3. Top JS-Specific Application Vulnerabilities

| Attack | How It Happens | Clean Fix |
|---|---|---|
| **Prototype Pollution** | Merging `__proto__` from untrusted JSON | Use `Map`, `Object.create(null)` or **Zod** schemas |
| **ReDoS (Regex DoS)** | Backtracking regex locks event loop 100% | Cap input length first; avoid nested quantifiers |
| **SSRF (Server Fetch)** | Fetching user-supplied URL (`http://169.254...`) | Allowlist domains/IPs; block private CIDR ranges |

### 4. Audit Deps Regularly

**Terminal — Security Gates:**

```bash
$ npm audit --omit=dev
$ npm ci
```

### 5. Key Points

- ✅ Parse every external JSON payload with **Zod**; keep user lookup tables in **`new Map()`** rather than plain `{}` indexed by user strings.
- ✅ Audit dependency weight aggressively — fewer trivial packages means a dramatically smaller supply-chain attack surface.

---

## Page 31 — Production Node Dockerfiles

*Multi-Stage Alpine Builds, `npm ci --omit=dev`, Non-Root `USER node` & PID 1 Signals*

> [!TIP]
> **NEVER run `CMD ["npm", "start"]` in Docker!** `npm` acts as PID 1 and fails to forward `SIGTERM` cleanly -> triggers brutal 10-second `SIGKILL` outages on every deploy!

### 1. Battle-Tested Multi-Stage Production Dockerfile

**Cached Deps -> Compiled JS -> Minimal Non-Root Runtime:**

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --from=build --chown=node:node /app/package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### 2. Don't Forget `.dockerignore`!

- ✅ Ignore `node_modules`, `.git`, `.env*`, `coverage`, `dist` so local macOS native addons never copy in!

### 3. Container Checklist

- ✅ **`USER node` (Built into official `node` images!):** Stops root privilege escalation cleanly.
- ✅ **`ENV NODE_ENV=production`:** Turns on Express template caching & strips verbose stack/dev overhead.
- ✅ **`CMD ["node", ...]` exec array form:** Delivers **`SIGTERM` directly to Node** for zero-drop rolling updates!

### 4. Heap Limit Flag

- Set `NODE_OPTIONS=--max-old-space-size=384` inside 512 MiB containers safely.

---

## Page 32 — Errors, `cause` & Crash Safety

*Domain `Error` Subclasses, Standard ES2022 `{ cause }`, Operational vs Programmer Bugs*

> [!TIP]
> Use ES2022 **`new Error('save failed', { cause: err })`** when wrapping lower-level DB/network failures — preserves the original root cause cleanly in structured Pino logs!

### 1. Clean Operational Error Class & Cause Chaining

**Distinguish Expected HTTP Failures From Unexpected Bugs:**

```javascript
export class AppError extends Error {
  constructor(message, { status = 500, code = 'INTERNAL', cause } = {}) {
    super(message, { cause });
    this.status = status;
    this.code = code;
  }
}
// In Fastify/Express global error handler:
// if (err instanceof AppError) send(err.status, err.code) else log+500
```

### 2. Operational vs Bug

- **Operational:** Bad input (400), missing row (404), timeout (504).
- **Programmer Bug:** `TypeError: null` -> log + restart cleanly!

### 3. Process-Level Last-Resort Handlers

**Log & Trigger Clean Shutdown Rather Than Corrupt State:**

```javascript
process.on('unhandledRejection', (reason) => {
  logger.fatal({ err: reason }, 'Unhandled promise rejection');
  process.exitCode = 1;
});
process.on('uncaughtException', (err) => {
  logger.fatal({ err }, 'Uncaught exception - exiting');
  process.exit(1); // state unreliable after uncaught exception!
});
```

### 4. Never Swallow Promises!

- ❌ Modern Node **crashes by default** on unhandled promise rejections — always `await`, `.catch()`, or return promises cleanly!

### 5. Key Points

- ✅ Always throw true **`Error` subclasses** (never `throw 'string'`), passing **`{ cause }`** when re-wrapping internal errors.
- ✅ After **`uncaughtException`**, log fatally and exit cleanly so the orchestrator boots a fresh healthy container.

---

## Page 33 — Config & Boot Env Validation

*Fail-Fast Startup With Zod, Type Coercion, `--env-file` & Rotating Cloud Secrets*

> [!TIP]
> Validate EVERY required environment variable **before listening on HTTP** using Zod (`z.coerce.number()`) — crashing loudly in 10ms beats silently failing a webhook 3 hours later!

### 1. Single Typed Config Module (`src/config.js`)

**Coerces Strings Safely + Prevents Secret `console.log` Leaks:**

```javascript
import { z } from 'zod';

const Env = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});
export const env = Env.parse(process.env);
```

### 2. Boolean Env Trap!

- ❌ WARNING: `z.coerce.boolean()` treats string `'false'` as **`true`**! Parse booleans with `z.stringbool()` (Zod v4) or `=== 'true'`!

### 3. 12-Factor Environment & Secret Hygiene

- ✅ **Local dev:** Use `node --env-file=.env.local` (add `.env*` to `.gitignore`, keep `.env.example` committed with dummy values!).
- ✅ **Production containers:** Inject secrets via Cloud Secret Manager / K8s Secrets at runtime — **NEVER `COPY .env` inside a Docker image**!

### 4. Key Points

- ✅ Fail fast at boot if `DATABASE_URL` or keys missing.
- ✅ Parse booleans explicitly (`val === 'true'`).
- ✅ Zero secrets committed or baked in images.

---

## Page 34 — NPM Packages & Node CLIs

*Clean `exports` + TypeScript `.d.ts` Maps, `bin` Shebangs, `files` & `npm pack`*

> [!TIP]
> ALWAYS run **`npm pack --dry-run`** before publishing to npm — guarantees `.env` files, test suites, or private fixtures aren't shipped inside your public tarball!

### 1. Production Library `package.json` Exports Manifest

**Modern ESM Library With TypeScript Declarations & Allowlist:**

```json
{
  "name": "@acme/slugify",
  "version": "1.0.0",
  "type": "module",
  "files": ["dist"],
  "exports": {
    ".": { "types": "./dist/index.d.ts", "default": "./dist/index.js" }
  },
  "bin": { "slugify": "./dist/cli.js" }
}
```

### 2. CLI Shebang Line

**Line 1 of cli.js:**

```javascript
#!/usr/bin/env node
// + chmod +x dist/cli.js
```

### 3. CLI UX Polish & Safe Publishing Rules

- ✅ **`files: ["dist"]`:** Whitelists ONLY compiled output (auto-includes `README.md` + `LICENSE`), blocking accidental secret uploads!
- ✅ **CLIs:** Honor **`NO_COLOR`** env var cleanly, use `node:util` **`parseArgs`**, and write status text to `stderr` so `stdout` pipes cleanly.

### 4. Zero-Config Check

**Terminal — Verify Tarball Contents Locally:**

```bash
$ npm pack --dry-run
$ npx publint   # checks export conditions!
```

---

## Page 35 — Streaming Uploads & S3 / R2

*Avoiding RAM Bombs With `@fastify/multipart`/`busboy` & Presigned S3 Direct PUTs*

> [!TIP]
> Never buffer uploaded files in RAM (`multer.memoryStorage()`) in public APIs — stream straight to S3 with **Presigned URLs** or disk-bounded **`busboy` streams** with strict byte limits!

### 1. Fastest Pattern: Direct Browser -> S3 / Cloudflare R2

```mermaid
flowchart LR
    N0["1. Client Asks API — POST /uploads/sign"] --> N1["2. Node Validates — Auth + Size + MIME"]
    N1 --> N2["3. Browser PUTs File — Direct to S3 / R2!"]
    N2 --> N3["4. Zero Node Bandwidth — Scales Effortlessly!"]
```

**Generate Size-Restricted Short-Lived Presigned PUT URL:**

```javascript
import { PutObjectCommand, S3Client } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const key = `uploads/${userId}/${crypto.randomUUID()}`;
const cmd = new PutObjectCommand({ Bucket: env.BUCKET, Key: key, ContentType: mime });
const url = await getSignedUrl(s3, cmd, { expiresIn: 120 });
```

### 2. Security Checks

- ❌ NEVER save files using client `file.originalname` directly (path traversal + overwrite attacks!).

### 3. Streaming Multipart Through Node (`@fastify/multipart` / `busboy`)

- ✅ When uploads MUST pass Node (CSV parsing, virus scan), stream `file.file` directly using **`pipeline()`**, capping `fileSize` (e.g. `10 * 1024 * 1024`) and counting files!
- ✅ Inspect **magic bytes** (`file-type` pkg) rather than trusting `Content-Type` headers on user uploads.

### 4. Key Points

- ✅ Prefer **Presigned S3/R2 URLs**.
- ✅ Generate UUID storage keys.
- ✅ Cap multipart bytes & timeout strictly.

---

## Page 36 — Monorepos & Workspaces

*Sharing Types & Validation Across Services (`pnpm` / `npm` Workspaces & Turborepo)*

> [!TIP]
> Extract shared Zod validation & TypeScript contracts into a `packages/shared` workspace — both frontend UI & Node backend validate the exact same shapes with zero drift!

### 1. Clean Workspace Repository Layout

**Shared Packages Consumed Locally With Instant Hot Edits:**

```bash
apps/
  api/           # Node Fastify service (imports @repo/shared)
  web/           # Next.js frontend (imports @repo/shared)
packages/
  shared/        # Zod schemas + shared DTO types
package.json     # "workspaces": ["apps/*", "packages/*"]
pnpm-workspace.yaml
```

### 2. Workspace Protocol

**Inside apps/api:**

```json
"dependencies": {
  "@repo/shared": "workspace:*"
}
```

### 3. Tools & Build Caching Win

- ✅ **`pnpm` Workspaces:** Fast content-addressable store, prevents phantom un-declared imports (`strict` by default!).
- ✅ **Turborepo / Nx:** Skips rebuilding & re-testing unchanged packages in CI via deterministic content hashes + **`turbo prune`** creates minimal Docker build contexts!

### 4. Key Points

- ✅ Share schemas, NOT runtime singletons across apps.
- ✅ Use `turbo prune --docker` in container builds.
- ✅ Keep package graph strictly acyclic!

---

## Page 37 — Retries, Backoff & Resilience

*Full-Jitter Exponential Retries, `AbortSignal`, Circuit Breakers & Distributed Crons*

> [!TIP]
> NEVER schedule critical business crons using `node-cron` inside a multi-pod web API — if you scale to 4 pods, every invoice job runs **4 TIMES**! Use BullMQ repeatable jobs or K8s CronJobs.

### 1. Clean Exponential Backoff With Full Jitter

**Respects AbortSignal & Never Hammers Struggling Upstreams:**

```javascript
import { setTimeout as delay } from 'node:timers/promises';

export async function withRetry(fn, { max = 3, baseMs = 200, signal } = {}) {
  for (let i = 0; i <= max; i++) {
    try { return await fn(); }
    catch (err) {
      if (i === max || err.status < 500) throw err;
      const cap = Math.min(5000, baseMs * 2 ** i);
      await delay(Math.random() * cap, null, { signal }); // full jitter!
    }
  }
}
```

### 2. Don't Retry 4xx!

- ❌ Never retry `400`/`401`/`404` validation fails — retry ONLY transient `5xx`/network/429 errors idempotently!

### 3. Scheduling Background Crons Safely

| Approach | Multi-Pod Safe? | Use Case |
|---|---|---|
| BullMQ Repeatable Jobs | Yes (Redis Lock!) | Billing, digests, retries with history |
| Kubernetes `CronJob` / ECS | Yes (Dedicated Pod) | Nightly DB cleanup, heavy batch scripts |
| In-process `node-cron` | NO (Runs N times!) | Single-script local prototypes ONLY |

### 4. Key Points

- ✅ Use `node:timers/promises` `setTimeout(ms)`.
- ✅ Add random jitter on all retries.
- ✅ Keep crons outside HTTP pods.

---

## Page 38 — Timers Safely (`setInterval` Trap)

*Preventing Overlapping Async Jobs With Recursive `setTimeout` & `.unref()` Cleanups*

> [!TIP]
> `setInterval(async () => ..., 1000)` does **NOT await** your async callback — if an iteration takes 1,500 ms, multiple concurrent runs pile up & stampede your DB!

### 1. Overlapping `setInterval` vs Safe Recursive Loop

**Guarantees Previous Run Finishes BEFORE Next Timer Starts:**

```javascript
import { setTimeout as sleep } from 'node:timers/promises';

async function pollLoop(signal) {
  while (!signal.aborted) {
    try { await syncMetrics(); }
    catch (err) { logger.error({ err }, 'poll fail'); }
    await sleep(5000, null, { signal }).catch(() => {});
  }
}
```

### 2. Why `try/catch` Matters

- ✅ One uncaught rejection inside a loop breaks polling silently unless caught & logged cleanly!

### 3. Timer Precision, 32-Bit Cap & `.unref()`

- ✅ **`timer.unref()`:** Tells Node a background heartbeat/cleanup interval shouldn't prevent the process from exiting once work finishes (`setInterval(purge, 60_000).unref()`).
- ✅ **24.8-Day 32-bit Limit:** `setTimeout(fn, ms)` overflows signed 32-bit max (`2,147,483,647` ms ~ 24.8 days) and fires **immediately (`1ms`)**!

### 4. High-Res Timing

- Measure latencies with **`performance.now()`** or `process.hrtime.bigint()`, NOT `Date.now()`!

### 5. Key Points

- ✅ Replace async `setInterval` loops with **`while (!signal.aborted)` + `timers/promises.setTimeout`**.
- ✅ Call **`.unref()`** on background intervals and measure durations strictly with **`performance.now()`**.

---

## Page 39 — Clean Node Backend Structure

*App Factory (`buildApp`), Dependency Injection Without Frameworks & Layer Boundaries*

> [!TIP]
> Export **`buildApp({ db, redis, config })`** instead of side-effecting `app.listen()` at top-level import — makes testing fast, clean, and zero-port-conflict!

### 1. Cohesive Feature-Layered Node Service Structure

**Separates Transport, Domain Logic & Data Access Cleanly:**

```bash
src/
  index.js          # entrypoint ONLY: builds app, binds port, handles SIGTERM
  app.js            # exports buildApp(deps) (plugins, error handler, routes)
  config.js         # Zod-validated env vars
  modules/orders/
    orders.routes.js   # HTTP parse (Zod) + calls service -> HTTP code
    orders.service.js  # Pure domain rules (zero req/res objects!)
    orders.repo.js     # SQL / Drizzle queries ONLY
    orders.test.js     # Fast unit + .inject() tests
```

### 2. Zero Req/Res in Service!

- ✅ Services accept plain JS data (`createOrder({ userId, sku })`) — reusable across HTTP, BullMQ & CLI!

### 3. Clean Request Flow Through Architectural Layers

```mermaid
flowchart LR
    N0["routes.js — Zod Input Check"] --> N1["service.js — Business Logic"]
    N1 --> N2["repo.js — SQL / Pool Query"]
    N2 --> N3["Global Error Handler — Logs + Safe JSON"]
```

---

## Page 40 — Modern Node Stdlib Cheat Sheet

*Built-In Tools Reducing External NPM Bloat in Modern Node 20 / 22 / 24 LTS*

> [!TIP]
> Before reaching for an npm package, check modern Node stdlib first — fewer external dependencies mean faster `npm ci`, smaller Docker images, and drastically lower supply-chain risk!

### 1. Old NPM Habit -> Modern Built-In Replacement

| Old NPM Dependency | Modern Built-In Node Feature | Minimum Node LTS |
|---|---|---|
| `nodemon` | `node --watch src/index.js` | Node 18.11+ / 20 LTS |
| `dotenv` | `node --env-file=.env` (or `process.loadEnvFile()`) | Node 20.6+ / 22 LTS |
| `node-fetch` / simple `axios` | Global **`fetch()`** + `AbortSignal.timeout()` | Node 18+ / 20 LTS |
| `uuid` (`uuidv4()`) & `rimraf` | `crypto.randomUUID()` & `fs.rm(dir, { recursive: true })` | Node 16+ / 20 LTS |
| Simple `jest` / `mocha` / `sinon` | `node --test` (**`node:test`** + `node:assert/strict`) | Node 20 LTS |
| Simple `minimist` / `yargs` | `parseArgs` from **`node:util`** | Node 18.3+ / 20 LTS |
| `ts-node` (for erasable TS) | Native Type Stripping (`node app.ts`) | Node 22.18 / 24 LTS! |
| `better-sqlite3` (simple local DB) | **`node:sqlite`** (`DatabaseSync`) | Node 22.5+ (Active/24) |

### 2. Quick Diagnostic Stdlib Helpers

- ✅ **`styleText(['bold', 'green'], 'OK')`** from `node:util` (Node 20.12+) prints clean ANSI colors while honoring `NO_COLOR` without installing `chalk`!
- ✅ **`import.meta.dirname` & `import.meta.filename`** (Node 20.11+) cleanly replace `url.fileURLToPath` ESM boilerplate.

---

## Page 41 — Top 10 Node.js Mistakes & Traps

*Production Incidents, Security Holes & Runtime Footguns To Eliminate Everywhere*

> [!TIP]
> Almost every severe Node production outage maps back to #1 (blocked event loop), #3 (leaked `.pipe` streams), or #10 (PID 1 swallowing `SIGTERM` in Docker)!

### 1. Mistakes #1 to #5 (Event Loop, Streams & Outbound Security)

| # | Mistake | Why It Fails | Clean Fix |
|---|---|---|---|
| 1 | Sync FS / heavy CPU on request thread | Freezes event loop for ALL concurrent users! | Use `fs/promises`, streams, or `worker_threads` |
| 2 | Omitting `.on('error')` on EventEmitter | One emitted `'error'` crashes the whole Node process! | Attach `.on('error', ...)` cleanly on every emitter/stream |
| 3 | Using `src.pipe(dst)` instead of `pipeline` | Swallows errors & leaks sockets/FDs under aborts | Always use **`stream/promises.pipeline(...)`** |
| 4 | Running `exec("... ${input}")` | Shell spawns `/bin/sh -c` -> instant OS cmd injection! | Use **`execFile(cmd, [args])`** (zero shell spawn) |
| 5 | Calling `fetch(url)` without timeout | Hung remote API pins sockets indefinitely; `!res.ok` ignored | Pass **`AbortSignal.timeout(ms)`** & throw on `!res.ok` |

### 2. Mistakes #6 to #10 (Pools, Express/Crypto & Docker)

| # | Mistake | Why It Fails | Clean Fix |
|---|---|---|---|
| 6 | Opening `new Pool()` inside route handlers | Exhausts Postgres/Mongo max connections in seconds | Instantiate ONE shared pool at startup + `end()` on SIGTERM |
| 7 | Async route handlers in Express v4 | Rejected promises aren't caught -> request hangs forever! | Use Fastify / Express **v5** / `try/catch` forwarding `next(err)` |
| 8 | Comparing secret HMAC/tokens with `===` | Vulnerable to byte-by-byte timing side-channel leaks | Use **`crypto.timingSafeEqual(bufA, bufB)`** |
| 9 | Returning `Buffer.allocUnsafe()` to clients | Exposes unzeroed server RAM containing previous secrets! | Always allocate with **`Buffer.alloc(size)`** |
| 10 | `CMD ["npm", "start"]` in Dockerfile | NPM swallows `SIGTERM`; active requests cut on deploy! | Use **`CMD ["node", "dist/index.js"]`** + `USER node` |

---

## Page 42 — Node.js Production Mastery

*Complete Pre-Launch Checklist: Runtime, Security, Performance, Observability & Ops*

> [!TIP]
> Keep Node services **lean, non-blocking, stateless, and explicit** — leverage built-in LTS tools first and guard every external I/O boundary cleanly!

### 1. Runtime & Architecture

- ✅ Pin Even LTS release (`v22` / `v24`) in `engines` & Docker.
- ✅ Default to ESM (`"type": "module"`) + `node:` prefixes.
- ✅ Keep event loop fast (`monitorEventLoopDelay` < 50ms).
- ✅ Stream large files exclusively via `stream/promises.pipeline`.
- ✅ Clean `buildApp(deps)` separation cleanly tested via `.inject()`.

### 2. Security & Data Safety

- ✅ Validate `process.env` & all inputs with Zod at boundary.
- ✅ Set `helmet()`, strict CORS allowlist & accurate `trust proxy`.
- ✅ Hash passwords via `argon2id` / `crypto.scrypt` + `timingSafeEqual`.
- ✅ Set `AbortSignal.timeout()` on `fetch`; use `execFile` cleanly.
- ✅ Upload big files straight to S3/R2 via presigned URLs.

### 3. Observability & Containers

- ✅ JSON logs via `pino` with `AsyncLocalStorage` `reqId` & redaction.
- ✅ Separate `/healthz` (no DB) from `/readyz` (DB + drain flag).
- ✅ Tune `keepAliveTimeout = 65_000` cleanly behind AWS ALB/Nginx.
- ✅ Handle `SIGTERM` (`server.close` -> close DB/Redis -> exit).
- ✅ Multi-stage `node:22-alpine`, `npm ci`, non-root `USER node`.

### 4. End-To-End Modern Node.js Service Architecture

```mermaid
flowchart LR
    N0["Fastify / HTTP — Zod + Rate Limit"] --> N1["Async Service — Pino + ReqID"]
    N1 --> N2["Singleton Pools — PG / Redis / Queue"]
    N2 --> N3["Graceful Ops — Docker + OTel"]
```

### 5. Final Node.js Mindset

> [!NOTE]
> **Never block the loop, validate every boundary, pipeline all streams, close pools cleanly on `SIGTERM`, and ship minimal LTS containers!**

---
