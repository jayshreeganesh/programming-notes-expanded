# MongoDB Notes - Expanded Edition

> **MongoDB 8 Document Model, Queries, Aggregation, Indexing, Transactions & Scaling**  
> Source PDF: [`MongoDB_Notes_Expanded.pdf`](../MongoDB_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** MongoDB, NoSQL, BSON, Aggregation, ESR Rule, Indexes, Sharding, Replica Set, Vector Search

## Table of Contents

- [Page 1 — MongoDB Document Model & BSON vs SQL](#page-1--mongodb-document-model--bson-vs-sql)
- [Page 2 — Setup, mongosh, Compass & Atlas](#page-2--setup-mongosh-compass--atlas)
- [Page 3 — Databases, Collections & CRUD Overview](#page-3--databases-collections--crud-overview)
- [Page 4 — Schema Design: Embed vs Reference](#page-4--schema-design-embed-vs-reference)
- [Page 5 — BSON Types: ObjectId, Decimal128 & Dates](#page-5--bson-types-objectid-decimal128--dates)
- [Page 6 — Query Filters, Operators & Projections](#page-6--query-filters-operators--projections)
- [Page 7 — MongoDB Inserts & ordered:false](#page-7--mongodb-inserts--orderedfalse)
- [Page 8 — MongoDB Logical, Comparison & $expr](#page-8--mongodb-logical-comparison--expr)
- [Page 9 — MongoDB Querying Array Fields](#page-9--mongodb-querying-array-fields)
- [Page 10 — MongoDB Document Update Operators](#page-10--mongodb-document-update-operators)
- [Page 11 — MongoDB Array Update Operators](#page-11--mongodb-array-update-operators)
- [Page 12 — MongoDB bulkWrite & findOneAndUpdate](#page-12--mongodb-bulkwrite--findoneandupdate)
- [Page 13 — MongoDB Deletes & TTL Expiration](#page-13--mongodb-deletes--ttl-expiration)
- [Page 14 — MongoDB Schema Validation ($jsonSchema)](#page-14--mongodb-schema-validation-jsonschema)
- [Page 15 — MongoDB Aggregation Pipeline](#page-15--mongodb-aggregation-pipeline)
- [Page 16 — MongoDB $match, $project & $addFields](#page-16--mongodb-match-project--addfields)
- [Page 17 — MongoDB $group & $bucket Analytics](#page-17--mongodb-group--bucket-analytics)
- [Page 18 — MongoDB $unwind & Array Pipelines](#page-18--mongodb-unwind--array-pipelines)
- [Page 19 — MongoDB $lookup Joins & $graphLookup](#page-19--mongodb-lookup-joins--graphlookup)
- [Page 20 — MongoDB $facet, $merge & $out](#page-20--mongodb-facet-merge--out)
- [Page 21 — MongoDB $setWindowFields Windows](#page-21--mongodb-setwindowfields-windows)
- [Page 22 — MongoDB Search & $vectorSearch](#page-22--mongodb-search--vectorsearch)
- [Page 23 — MongoDB Compound Indexes & ESR](#page-23--mongodb-compound-indexes--esr)
- [Page 24 — MongoDB Specialized Index Types](#page-24--mongodb-specialized-index-types)
- [Page 25 — MongoDB Text Indexes & Collations](#page-25--mongodb-text-indexes--collations)
- [Page 26 — MongoDB Geospatial 2dsphere Queries](#page-26--mongodb-geospatial-2dsphere-queries)
- [Page 27 — MongoDB explain('executionStats')](#page-27--mongodb-explainexecutionstats)
- [Page 28 — MongoDB Profiler & Slow Queries](#page-28--mongodb-profiler--slow-queries)
- [Page 29 — MongoDB Multi-Doc ACID Transactions](#page-29--mongodb-multi-doc-acid-transactions)
- [Page 30 — MongoDB Write & Read Concerns](#page-30--mongodb-write--read-concerns)
- [Page 31 — MongoDB Replica Sets & Failover](#page-31--mongodb-replica-sets--failover)
- [Page 32 — MongoDB Oplog & Read Preferences](#page-32--mongodb-oplog--read-preferences)
- [Page 33 — MongoDB Sharding & Shard Keys](#page-33--mongodb-sharding--shard-keys)
- [Page 34 — MongoDB Chunks & Query Routing](#page-34--mongodb-chunks--query-routing)
- [Page 35 — MongoDB Change Streams (watch)](#page-35--mongodb-change-streams-watch)
- [Page 36 — MongoDB Time-Series & Capped Colls](#page-36--mongodb-time-series--capped-colls)
- [Page 37 — MongoDB Security & Encryption](#page-37--mongodb-security--encryption)
- [Page 38 — MongoDB Backups & PITR Recovery](#page-38--mongodb-backups--pitr-recovery)
- [Page 39 — MongoDB Official Drivers & ODMs](#page-39--mongodb-official-drivers--odms)
- [Page 40 — MongoDB GridFS vs Object Storage](#page-40--mongodb-gridfs-vs-object-storage)
- [Page 41 — MongoDB WiredTiger & Performance](#page-41--mongodb-wiredtiger--performance)
- [Page 42 — MongoDB Anti-Patterns & Mastery](#page-42--mongodb-anti-patterns--mastery)

---

## Page 1 — MongoDB Document Model & BSON vs SQL

*Flexible BSON documents, nested data locality, and how relational concepts map to MongoDB 8.x*

### 1. How MongoDB Stores & Serves Data

MongoDB is a distributed **document database** storing records as **BSON** (Binary JSON) inside **collections** rather than rigid normalized tables. Related child items live inside one parent document so reads complete in a single disk seek.

```mermaid
flowchart LR
    N0["App Object — Map / Struct"] --> N1["JSON / EJSON — Driver Codec"]
    N1 --> N2["BSON Binary — Typed + Prefix"]
    N2 --> N3["WiredTiger — B-Tree + Zstd"]
    N3 --> N4["NVMe Disk — Pages & Journal"]
```

### 2. SQL vs MongoDB Terminology

| Relational SQL | MongoDB 8.x | Core Difference |
|---|---|---|
| Database | Database | Logical namespace & auth boundary |
| Table | Collection | Schema-flexible doc container |
| Row / Tuple | Document | Self-describing BSON object |
| Column | Field | Can hold subdocs or arrays |
| Primary Key | `_id` Field | Auto ObjectId + unique index |
| Foreign Join | Embed / `$lookup` | Locality first, join when needed |
| B-Tree Index | Index | Single, compound, multikey, geo |
| ACID TX | Multi-Doc TX | Single doc is atomic by default |

### 3. Anatomy of a BSON Document

**Order Document (mongosh EJSON):**

```json
{
  _id: ObjectId('67a1f09b2e1c4a90d112ab34'),
  orderNo: "ORD-8841",
  total: NumberDecimal("149.90"),
  placedAt: ISODate("2026-02-10T14:22:00Z"),
  customer: { id: 402, tier: "pro" },
  items: [
    { sku: "NVME-1T", qty: 1, price: 149.90 }
  ]
}
```

Max single BSON document size is **16 MiB** (nested depth up to **100** levels). Every document has an immutable `_id` primary key.

### 4. JSON vs Binary BSON Wire Layout

| Dimension | Plain JSON | Binary BSON |
|---|---|---|
| Encoding | UTF-8 text only | Binary with byte-length headers |
| Traversal | Must parse sequentially | O(1) skip over nested objects |
| Numeric Types | Float/number only | Int32, Int64, Double, Decimal128 |
| Dates & Bytes | ISO strings / Base64 | Native 64-bit UTC Date & BinData |

### 5. Polymorphic & Schema Evolution

**Different Shapes in One Collection:**

```javascript
// v1 Doc:
{ _id: 1, type: "book", isbn: "978-01" }
// v2 Doc (added new fields zero-downtime):
{ _id: 2, type: "ebook", format: "epub", mb: 4.2 }
```

Applications evolve fields iteratively without `ALTER TABLE` locks or null-padded columns.

### 6. Why Binary BSON Wins for Services

- **Fast Partial Reads**: Drivers & `mongod` jump over large sub-objects using length prefixes.
- **Zero ORM Friction**: Maps 1:1 to JSON APIs, JS objects, Python dicts, and Go structs.
- **Predictable Types**: Distinct `Int32`/`Int64`/`Decimal128` prevent silent precision bugs.

### 7. Document Locality & Guardrails

- ✅ Fetch an entire order + items in one seek instead of 4 SQL `JOIN` queries.
- ✅ Add `$jsonSchema` validation whenever strict field guarantees are needed.

> [!NOTE]
> **Rule of Thumb:** Flexible schema does NOT mean no schema - model documents around your top read and write access patterns!

---

## Page 2 — Setup, mongosh, Compass & Atlas

*Running MongoDB 8.0 locally, connecting via URIs, and inspecting clusters visually*

### 1. MongoDB 8.x Tooling Ecosystem

- **mongod:** Core DB Server
- **mongos:** Shard Router
- **mongosh:** JS Shell CLI
- **Compass:** Desktop GUI
- **Atlas Cloud:** Managed DBaaS
- **Atlas CLI:** Local Search/Vec
- **DB Tools:** dump / restore
- **Drivers:** Node / Py / Go

### 2. Quick Local Setup (Docker & Atlas CLI)

**Terminal — Docker + mongosh:**

```bash
$ docker run -d --name mdb8 -p 27017:27017 \
  -v mdb8_data:/data/db mongo:8.0
$ mongosh "mongodb://localhost:27017/shop"
shop> db.runCommand({ ping: 1 })
{ ok: 1 }
```

Need local `$search` or `$vectorSearch`? Use `atlas deployments setup dev --` `type local` via Atlas CLI.

### 3. Connection String (URI) Anatomy

**SRV & Standard Connection URI:**

```bash
mongodb+srv://appUser:s3cr3t@cluster0.abc.mongodb.net/
  shop?retryWrites=true&w=majority&maxPoolSize=50
```

- `mongodb+srv://`: Resolves replica seeds & TLS via DNS SRV.
- `/shop`: Default target database once authenticated.
- `retryWrites=true`: Auto-retries transient network write errors.
- `authSource=admin`: Needed when credentials live in `admin`.

### 4. Essential mongosh Shell Commands

| Command | Action |
|---|---|
| `show dbs` | List databases using >0 bytes on disk |
| `use shop` | Switch active `db` context (lazy create) |
| `show collections` | List collections & views in current db |
| `db.stats()` | Storage size, indexes & WiredTiger stats |
| `db.hello()` | Check primary/secondary replica role |
| `load('seed.js')` | Execute an external JS script in shell |

### 5. Core mongod.conf Settings (YAML)

**/etc/mongod.conf Production Baseline:**

```javascript
storage:
  dbPath: /var/lib/mongodb
net:
  port: 27017
  bindIp: 127.0.0.1,10.0.1.5
replication:
  replSetName: rs0
security:
  authorization: enabled
```

### 6. MongoDB Compass GUI Highlights

- **Schema Tab**: Samples 1,000 docs to visualize field types, missing rates, and value histograms.
- **Pipeline Builder**: Builds multi-stage aggregations with live stage-by-stage preview.
- **Visual Explain**: Renders `IXSCAN` vs `COLLSCAN` trees and execution millis.

### 7. MongoDB Atlas Cloud Features

- ✅ Automated multi-region PSS replica sets & rolling upgrades.
- ✅ Integrated Lucene `$search`, HNSW `$vectorSearch`, and PITR backups.
- ✅ Performance Advisor recommends missing ESR indexes from slow logs.

> [!NOTE]
> **Shell Tip:** Legacy `mongo` shell was removed in 6.0+. Always use modern `mongosh` (supports async/await, TypeScript types & `.mongoshrc.js`).

---

## Page 3 — Databases, Collections & CRUD Overview

*Lazy namespace creation, naming rules, and the core Create-Read-Update-Delete API*

### 1. Request Lifecycle Through mongod

```mermaid
flowchart LR
    N0["Client Driver — OP_MSG Wire"] --> N1["Query Parser — Namespace Check"]
    N1 --> N2["Query Planner — IXSCAN vs Scan"]
    N2 --> N3["Lock Manager — Intent Locks"]
    N3 --> N4["WiredTiger — Cache + WAL"]
```

### 2. Lazy Creation & Namespaces

- **Namespace Format**: `<database>.<collection>` (e.g. `shop.orders`). Max full namespace length is **255 bytes**.
- **Lazy Creation**: `use analytics` does NOT write disk files until your first insert or explicit `db.createCollection()`.
- **Dynamic Access**: For hyphenated names like `user-events`, use `db.getCollection("user-events").find()`.
- ✅ Use lowercase plural snake_case or camelCase (`order_items`).
- ❌ Never start names with `system.` or embed `$` or null bytes.

### 3. The Core CRUD Matrix

| Op | Method | Scope & Return |
|---|---|---|
| Create | `insertOne(doc)` | 1 doc -> `{ insertedId }` |
| Create | `insertMany(docs)` | Array -> `{ insertedIds }` |
| Read | `find(filter, proj)` | Cursor (lazy batched stream) |
| Read | `findOne(filter)` | Single doc or `null` |
| Update | `updateOne(f, upd)` | 1st match -> `modifiedCount` |
| Update | `updateMany(f, upd)` | All matches atomically per doc |
| Update | `replaceOne(f, doc)` | Swaps whole doc (keeps `_id`) |
| Delete | `deleteOne(f)` | 1st match -> `deletedCount` |
| Delete | `deleteMany(f)` | All matches -> `deletedCount` |

### 4. System Databases Reserved by MongoDB

| DB | Purpose |
|---|---|
| `admin` | User credentials, RBAC roles & cluster admin cmds |
| `local` | Node-specific replication `oplog.rs` (not replicated) |
| `config` | Sharded cluster chunk metadata & change log |

### 5. Explicit Collection Creation Options

**Create with Validator or Collation:**

```javascript
db.createCollection("events", {
  timeseries: { timeField: "ts", metaField: "src" },
  expireAfterSeconds: 604800
});
```

Explicit creation is required for Time-Series, Capped collections, `$jsonSchema`, or default collations.

### 6. End-to-End CRUD Walkthrough in mongosh

**Create, Read, Update & Delete:**

```javascript
db.books.insertOne({ sku: "BK-1", title: "BSON Internals", stock: 12 });
db.books.updateOne({ sku: "BK-1" }, { $inc: { stock: -1 }, $set: { featured: true } });
db.books.findOne({ sku: "BK-1" }, { _id: 0, title: 1, stock: 1 });
db.books.deleteOne({ sku: "BK-1" });
```

**Output:**

```text
{ title: 'BSON Internals', stock: 11 }   // deleteOne -> { acknowledged: true, deletedCount: 1 }
```

---

## Page 4 — Schema Design: Embed vs Reference

*Modeling relationships by read/write frequency, growth bounds, and cardinality*

### 1. Embedded (Denormalized) Model

```mermaid
flowchart TD
    P["Order Document (_id)"] --> C0["shipping {}"]
    P --> C1["items[]"]
    P --> C2["totals {}"]
```

**1:Few Embedded Subdocuments:**

```json
{ _id: "ORD-9", customer: "Ava",
  shipping: { city: "NYC", zip: "10001" },
  items: [{ sku: "A1", qty: 2 }] }
```

- ✅ Single read & single-doc ACID write; zero joins.
- ✅ Best when child data is bounded & read with parent.

### 2. Referenced (Normalized) Model

```mermaid
flowchart TD
    P["Customer (_id: 42)"] --> C0["Order (custId: 42)"]
    P --> C1["Invoice (custId)"]
    P --> C2["AuditLog (custId)"]
```

**1:Many / 1:Squillions Child Reference:**

```javascript
// customers: { _id: 42, name: "Ava" }
// logs (millions per user):
{ _id: ObjectId(), custId: 42, event: "login" }
```

- ✅ Prevents hitting 16 MiB doc cap from unbounded arrays.
- ✅ Avoids duplicating rapidly changing shared fields.

### 3. Cardinality & Relationship Decision Matrix

| Cardinality | Example | Recommended Pattern | Why |
|---|---|---|---|
| 1 : 1 | User <-> Profile | Embed subdocument | Always fetched together; single seek |
| 1 : Few (<100) | User <-> Addresses | Embed array | Bounded growth; easy atomic update |
| 1 : Many (100s-10k) | Product <-> Parts | Parent array of IDs OR Child ref | Flexible independent queries |
| 1 : Squillions (1M+) | Host <-> Metrics/Logs | Child stores `hostId` ref | Avoids 16 MiB limit & array bloat |
| Many : Many | Students <-> Classes | Two-way refs / Extended Ref | Avoid duplicate source-of-truth |

### 4. Bucket & Subset Patterns (Code)

**Hourly Bucket Pattern (60 Readings -> 1 Doc):**

```json
{ sensorId: "S9", hour: ISODate("2026-04-01T10:00Z"),
  count: 60, sumTemp: 1320.4,
  samples: [ { m: 0, v: 21.8 }, { m: 1, v: 22.1 } ] }
```

Shrinks document count & index RAM up to **60x** while keeping arrays strictly bounded!

### 5. Extended Reference Pattern

**Cache Read-Heavy Fields Inside Orders:**

```json
{
  _id: "ORD-91", total: 89.00,
  customer: { _id: 42, name: "Ava", email: "a@x.io" }
}
```

Skips `$lookup` on order list pages; update asynchronously only if `customer.name` changes.

### 6. Production Modeling Patterns Summary

- **Subset Pattern**: Embed top 10 reviews on `product`; move archive to `reviews` collection.
- **Computed Pattern**: Pre-update `avgRating` & `reviewCount` on insert instead of read-time `$group`.
- **Attribute Pattern**: Store `{ attrs: [{ k: "color", v: "red" }] }` and index `{ "attrs.k": 1, "attrs.v": 1 }`.

### 7. When to Split vs Embed

- ❌ Embedding unbounded comment/log arrays inside a parent doc.
- ❌ Duplicating frequently mutated counters (e.g. live inventory) across 50 docs.

> [!NOTE]
> **Golden Rule:** Data accessed together belongs together. Embed by default unless size, unbounded growth, or independent write cadence dictates referencing.

---

## Page 5 — BSON Types: ObjectId, Decimal128 & Dates

*Binary type codes, 12-byte ObjectId layout, exact currency arithmetic, and UUID storage*

### 1. Inside the 12-Byte ObjectId (24 Hex Chars)

```mermaid
flowchart LR
    N0["4 Bytes (8 hex) — Unix Seconds TS"] --> N1["5 Bytes (10 hex) — Random Node/Proc"]
    N1 --> N2["3 Bytes (6 hex) — Inc Counter"]
```

Client drivers generate `ObjectId()` locally with **zero central coordination**, giving roughly chronological `_id` ordering without sequence lock contention.

### 2. Core BSON Data Types

| Type | Alias / Code | Notes |
|---|---|---|
| Double | `"double"` (1) | 64-bit IEEE-754 float (JS default) |
| String | `"string"` (2) | UTF-8 encoded with byte length |
| Object | `"object"` (3) | Nested BSON document |
| Array | `"array"` (4) | Zero-indexed heterogeneous list |
| BinData | `"binData"` (5) | Subtypes: raw bytes, UUID (sub 4) |
| ObjectId | `"objectId"` (7) | 12-byte unique doc identifier |
| Boolean | `"bool"` (8) | 1 byte `true` or `false` |
| Date | `"date"` (9) | 64-bit int ms since Unix epoch UTC |
| Int32/64 | `"int"` / `"long"` | Exact 32-bit or 64-bit integer |
| Decimal128 | `"decimal"` (19) | 34 decimal digits; exact money |

### 3. Inspecting ObjectId & ISODate

**Extracting Creation Time & Time-Range _id Queries:**

```javascript
const id = new ObjectId();
id.getTimestamp();
const dt = new ISODate("2026-04-01T08:30:00Z");
ObjectId.createFromTime(dt.getTime() / 1000);
```

**Output:**

```text
ISODate('2026-04-01T08:30:00.000Z')
ObjectId('69ccb1c80000000000000000') // range-query _id by date!
```

Dates always store **UTC milliseconds**. Convert to user timezones only at display or via `$dateToString`.

### 4. Decimal128 for Exact Financial Math

**Always Pass Strings to NumberDecimal():**

```javascript
// BAD: IEEE-754 float -> 0.30000000000000004
db.ledger.insertOne({ amt: 0.1 + 0.2 });
// GOOD: Exact 128-bit IEEE-754 decimal:
db.ledger.insertOne({ amt: NumberDecimal("19.99") });
```

- ❌ Never pass a JS float (`NumberDecimal(19.99)`) - JS rounds it first!

### 5. Binary UUID, Int64 & $type Filtering

**Compact 16-Byte UUID & Explicit Type Checks:**

```javascript
db.sessions.insertOne({
  _id: UUID(),
  seq: NumberLong("9007199254740993")
});
db.ledger.find({ amt: { $type: "decimal" } });
```

> [!NOTE]
> **Storage Tip:** `UUID()` stores BinData subtype 4 (**16 bytes**) vs 36 bytes for string UUIDs, keeping `_id` indexes compact.

### 6. BSON Type Comparison Order (Important for Mixed-Type Sorting!)

When a field holds mixed BSON types, MongoDB compares values using a strict precedence order (lowest to highest):

```mermaid
flowchart LR
    N0["1. MinKey / Null"] --> N1["2. Numbers — Int / Dbl / Dec"]
    N1 --> N2["3. String / Obj"]
    N2 --> N3["4. Array / BinData — ObjectId / Bool"]
    N3 --> N4["5. Date / TS — MaxKey"]
```

---

## Page 6 — Query Filters, Operators & Projections

*Matching nested documents with find(), shaping returned fields, and controlling cursors*

### 1. How find() Shapes & Streams Results

```mermaid
flowchart LR
    N0["find(filter, proj)"] --> N1["Match Filter — Dot Notation"]
    N1 --> N2["Projection — Include / Exclude"]
    N2 --> N3["Sort / Skip / Limit"]
    N3 --> N4["Cursor Batches — 16 MB / 101 Docs"]
```

### 2. Filter Syntax & Dot Notation

**Exact vs Nested Dot-Notation Filters:**

```javascript
// Dot notation matches nested fields independently:
db.users.find({
  role: "admin",
  "addr.city": "Austin",
  age: { $gte: 21 }
});
```

**Output:**

```text
Matches { role: 'admin', addr: { city: 'Austin', zip:
'78701' }, age: 29 }
```

Warning: `{ addr: { city: "Austin" } }` matches ONLY if `addr` has **no** **other fields** and keys match in exact order! Always use dot notation.

### 3. Projections: Inclusion vs Exclusion

**Whitelisting vs Blacklisting Fields:**

```javascript
// Inclusion (only name, email, no _id):
db.users.find({}, { name: 1, email: 1, _id: 0 });
// Exclusion (all fields EXCEPT secrets):
db.users.find({}, { passwordHash: 0, mfaSecret: 0 });
// Array slice projection (first 5 comments):
db.posts.find({}, { title: 1, comments: { $slice: 5 } });
```

### 4. Cursor Modifiers & Pagination

**Sort, Skip, Limit, BatchSize & Counts:**

```javascript
db.orders.find({ status: "paid" })
  .sort({ createdAt: -1, _id: -1 })
  .skip(20).limit(10).batchSize(50);
await db.orders.countDocuments({ status: "paid" });
await db.orders.estimatedDocumentCount();
```

### 5. Keyset (Seek) Pagination vs skip()

**O(1) Deep Pagination Using Last Seen _id:**

```javascript
// Page 1: .sort({ _id: -1 }).limit(20)
// Page N (instant index seek, zero skipped docs!):
db.orders.find({ status: "paid", _id: { $lt: lastId } })
  .sort({ _id: -1 }).limit(20);
```

Always pair non-unique sort fields (like `createdAt`) with `_id` tie-breakers for deterministic paging.

### 6. Cursor Lifecycle & Timeouts

- `find()` returns a lazy cursor; first batch fetches up to **101 docs** or **1** **MiB** (subsequent batches up to **16 MiB**).
- Idle server cursors automatically expire after **10 minutes** (`noCursorTimeout` risky; prefer `maxTimeMS`).

### 7. Projection & Cursor Pitfalls

- ❌ Mixing `1` and `0` in one projection (`{ name: 1, secret: 0 }`) throws an error - `_id: 0` is the ONLY exception.
- ❌ Using `.skip(100000)` scans & discards 100k docs on every request.
- ✅ Use `estimatedDocumentCount()` for instant total collection counts via metadata.

---

## Page 7 — MongoDB Inserts & ordered:false

*Single and batch document inserts, _id uniqueness, and partial-failure resilience*

> [!TIP]
> Use ordered:false for high-speed batch ingest so one duplicate _id does not abort valid docs!

### 1. insertOne() & insertMany() Syntax

**Insert Signatures:**

```javascript
db.col.insertOne(doc, { writeConcern })
db.col.insertMany([doc1, doc2, ...], { ordered: true | false, writeConcern })
```

**Batch Insert Example:**

```javascript
db.skus.insertMany([
  { _id: "SKU-1", qty: 10 }, { _id: "SKU-2", qty: 5 }
]);
```

**Output:**

```text
{ acknowledged: true, insertedIds: { '0': 'SKU-1', '1': 'SKU-2' } }
```

### 2. Insert Execution Flow

```mermaid
flowchart LR
    N0["Ensure _id"] --> N1["Check 16MB"]
    N1 --> N2["Write + Index"]
```

- Driver assigns `ObjectId()` if `_id` is missing.
- Validates `$jsonSchema` rules if active.
- Auto-chunks >100,000 ops or >48 MiB wire payloads.

### 3. ordered: true vs false

| Mode | On Duplicate E11000 |
|---|---|
| `ordered: true` (def) | Halts at 1st error; skips rest |
| `ordered: false` | Writes all valid; collects errs |

Unordered inserts let `mongod` reorder writes for higher throughput.

### 4. Handling Partial Failure with ordered: false

**Continuing Past Duplicate Key Errors:**

```javascript
try {
  db.users.insertMany([
    { _id: 1, name: "Ada" }, { _id: 1, name: "Dup" }, { _id: 2, name: "Lin" }
  ], { ordered: false });
} catch (e) { print("Inserted:", e.result.insertedCount, "Errs:", e.writeErrors.length); }
```

**Output:**

```text
Inserted: 2 Errs: 1   // _id: 1 (Ada) and _id: 2 (Lin) both persisted!
```

### 5. Idempotent Retry & Custom _id Generation

**Pre-Generate Deterministic Keys for Safe At-Least-Once Retries:**

```javascript
const id = new ObjectId();   // generated in client RAM (zero DB round-trip)
// Or deterministic key (e.g. eventId) so network retries hit E11000 safely:
await db.events.insertOne({ _id: evt.idempotencyKey, payload: evt.data });
```

### 6. Wire Limits & Write Errors

| Code | Meaning |
|---|---|
| `11000` | Duplicate unique key (`_id` / idx) |
| `121` | Failed `$jsonSchema` validation |
| `10334` | BSON object exceeds 16 MiB |

### 7. Bypassing Validation (Admin)

> [!NOTE]
> **Migration Tip:** Pass `{ bypassDocumentValidation:` `true }` during emergency ETL loads when legacy rows violate new schema rules (requires privilege).

### 8. Common Mistakes

- ❌ Looping `await insertOne()` 5,000 times instead of `insertMany()`.
- ❌ Assuming `insertMany` rolls back prior docs on failure (use a multi-doc TX if all-or-nothing is needed!).

### 9. Key Points

- ✅ `insertOne` is atomic at single-doc level.
- ✅ Use `{ ordered: false }` for idempotent bulk seeders.
- ✅ Every collection has an immutable unique index on `_id`.

---

## Page 8 — MongoDB Logical, Comparison & $expr

*Range predicates, boolean combinators, regex matching, and cross-field $expr filters*

> [!TIP]
> Prefer $in over multi- branch $or on the same field, and anchor regex with ^ to use B-tree indexes!

### 1. Implicit vs Explicit $and

**When Explicit $and Is Required:**

```javascript
// Same key twice needs $and:
db.jobs.find({
  $and: [
    { $or: [{ a: 1 }, { b: 2 }] },
    { $or: [{ c: 3 }, { d: 4 }] }
  ]
});
```

Objects overwrite duplicate keys, so two `$or` clauses MUST sit inside `$and`.

### 2. Cross-Field Queries with $expr

**Compare Two Fields in Same Doc:**

```javascript
// Find depts over budget:
db.depts.find({
  status: "active",
  $expr: {
    $gt: [ "$spent", "$budget" ]
  }
});
```

`$expr` unlocks aggregation math (`$add`, `$dateDiff`) inside `find()`!

### 3. $regex & Null Semantics

**Index-Friendly Prefix Regex:**

```javascript
// Fast (uses index on sku):
db.items.find({ sku: /^PRO-/ });
// Only match literal null:
db.items.find({ delAt: { $type: 10 } });
```

### 4. Combining Indexed Predicates with $expr & Null Traps

**Using $expr Date Arithmetic + Null Check Distinction:**

```javascript
// Find items updated within 24h of creation:
db.tasks.find({ $expr: { $lte: [ { $subtract: ["$closedAt", "$createdAt"] }, 86400000 ] } });
// Compare { note: null } vs { note: { $exists: false } } vs { note: { $type: 10 } }:
```

**Output:**

```text
{ note: null } matches BOTH missing field and null! Use $type: 10 for explicit null only.
```

### 5. Safe Search Alternatives

- Use `{ field: { $in: [...] } }` instead of `$or` on one field.
- Never use `$where` JS eval in prod (zero index support + slow!).
- Use collations for case-insensitive equality instead of `/foo/i`.

### 6. Index Tip for $expr

> [!NOTE]
> **Performance Note:** Arbitrary `$expr` comparisons cannot use standard indexes. Always pair `$expr` with an indexed equality filter (`status: "active"`) to narrow scanned docs!

### 7. Common Mistakes

- ❌ Writing `{ qty: { $gt: 1 }, qty: { $lt: 5 } }` - JS keeps only the second `qty` key!
- ❌ Using case-insensitive `/^pro/i` regex (forces full index scan instead of range seek).

### 8. Key Points

- ✅ Combine field ranges in one object: `{ qty: {` `$gt: 1, $lt: 5 } }`.
- ✅ Remember `$` prefix on field paths inside `$expr`.
- ✅ `$not` inverts a field expression cleanly.

---

## Page 9 — MongoDB Querying Array Fields

*Matching single elements vs cross-element pitfalls, $elemMatch, $all, $size & dot-index*

> [!TIP]
> Always wrap multi-field array-of-objects predicates in $elemMatch so fields match on the SAME item!

### 1. The Cross-Element Matching Trap vs $elemMatch

**Multi-Field Array Subdoc Match:**

```javascript
// Doc: { items: [{ sku: "A", qty: 1 }, { sku: "B", qty: 10 }] }
// WRONG (matches A's sku AND B's qty across elements!):
db.orders.find({ "items.sku": "A", "items.qty": { $gt: 5 } });
// RIGHT (requires ONE element to satisfy BOTH conditions):
db.orders.find({ items: { $elemMatch: { sku: "A", qty: { $gt: 5 } } } });
```

**Output:**

```text
First query falsely returns doc; $elemMatch correctly skips it!
```

### 2. Array Match Modes

```mermaid
flowchart TB
    L0["Any elem: tags: 'db'"]
    L0 --> L1["All vals: $all: ['a','b']"]
    L1 --> L2["Same elem: $elemMatch"]
    L2 --> L3["Exact len: $size: 3"]
    L3 --> L4["Position: 'tags.0': 'db'"]
```

`$elemMatch` also applies to scalar arrays: `{ scores: {` `$elemMatch: { $gt: 80, $lt: 90 } } }`.

### 3. $all (Order-Independent)

**Require All Listed Elements:**

```javascript
db.posts.find({
  tags: { $all: ["nosql", "db"] }
});
```

**Output:**

```text
Matches ['db', 'bson', 'nosql']
```

`tags: ["nosql", "db"]` matches exact array length & order; `$all` checks superset.

### 4. $size & Positional Dot-Index

**Exact Length or Nth Slot:**

```javascript
// Exact length of 3:
db.posts.find({ tags: { $size: 3 } });
// First element >= 90:
db.quiz.find({ "scores.0": { $gte: 90 } });
```

### 5. Range Query Without $elemMatch

**Scalar Range Trap:**

```javascript
// Doc: { nums: [5, 25] }
// Matches! 25>10 and 5<20:
db.col.find({
  nums: { $gt: 10, $lt: 20 }
});
```

Even scalar arrays span elements unless wrapped in `$elemMatch`.

### 6. Filtering Returned Array Elements via Projection ($elemMatch / $slice)

**Return ONLY the Matched Subdocument Instead of the Entire Array:**

```javascript
// Query matches doc, projection returns ONLY the first matching item in items[]:
db.orders.find({ "items.sku": "A" }, { _id: 1, items: { $elemMatch: { sku: "A" } } });
// Or return last 3 comments via negative $slice:
db.posts.find({ _id: 42 }, { title: 1, comments: { $slice: -3 } });
```

### 7. Non-Empty Array Filter

**Check Array Has >= 1 Item:**

```javascript
// Indexable existence check!
db.orders.find({
  "items.0": { $exists: true }
});
```

### 8. $size Scaling Tip

> [!NOTE]
> **Index Limitation:** `$size` cannot use an index and rejects ranges (`$gt`). Maintain a `tagCount` integer field updated with `$inc` if querying array lengths frequently!

### 9. Common Mistakes

- ❌ Using `{ tags: ["a", "b"] }` expecting subset matching instead of `$all`.
- ❌ Expecting `{ "items.k": 1, "items.v": 2 }` to check the same subdocument.

### 10. Key Points

- ✅ Use `{ arr: val }` to test if `val` is anywhere in `arr`.
- ✅ Use `$elemMatch` whenever >=2 conditions must hold on one element.
- ✅ `"arr.0"` queries index 0 directly and can hit indexes.

---

## Page 10 — MongoDB Document Update Operators

*Atomic in-place field mutations, numeric counters, upserts, and replaceOne semantics*

> [!TIP]
> Pass update operators ($set, $inc) to updateOne/Many; passing a plain doc throws a driver error!

### 1. Atomic Counters & Guards

**Prevent Overselling Inventory:**

```javascript
db.skus.updateOne(
  { _id: "NVME", stock: { $gte: 2 } },
  {
    $inc: { stock: -2 },
    $currentDate: { soldAt: true }
  }
);
```

Putting `stock: { $gte: 2 }` in the filter guarantees zero negative inventory.

### 2. Upsert & $setOnInsert (Insert-or-Update)

**Set createdAt ONLY When Inserting a New Doc:**

```javascript
db.metrics.updateOne(
  { day: "2026-04-01", page: "/home" },
  {
    $inc: { hits: 1 },
    $setOnInsert: { createdAt: new Date(), source: "web" }
  },
  { upsert: true }
);
```

**Output:**

```text
{ matchedCount: 0, modifiedCount: 0, upsertedId: ObjectId('...') }
```

### 3. Aggregation Pipeline Updates (Dynamic Field Computations)

**Wrap Update Document in [ ... ] to Reference Existing Fields:**

```javascript
// Compute fullName from first + last AND conditionally clamp discount:
db.orders.updateMany({ status: "pending" }, [
  { $set: { fullName: { $concat: ["$first", " ", "$last"] },
            discount: { $min: ["$discount", 0.25] } } },
  { $unset: "legacyFlag" }
]);
```

### 4. replaceOne() vs updateOne()

- `updateOne`: Mutates only targeted fields; fast minimal oplog diff.
- `replaceOne`: Replaces entire body (keeps `_id`); rejects `$` operators.
- `matchedCount` vs `modifiedCount`: `modifiedCount` stays `0` if value was already identical.

### 5. Pipeline Update Power Tip

> [!NOTE]
> **Atomic Self-Ref:** Only `[ ... ]` pipeline updates let you copy or compute from another field in the SAME document (`$set: { prevTotal: "$total" }`) atomically!

### 6. Common Mistakes

- ❌ Using `upsert: true` without a unique index on the filter key (concurrent writes can duplicate!).
- ❌ Calling `replaceOne()` when you only meant to update 2 fields via `$set`.

### 7. Key Points

- ✅ Multiple operators run atomically per document.
- ✅ `updateMany` is NOT isolated across docs without a transaction.
- ✅ `$setOnInsert` only fires when `upsert` creates a doc.

---

## Page 11 — MongoDB Array Update Operators

*Unique sets, bounded sorted queues, conditional removals, and positional updates*

> [!TIP]
> Pair $push + $each + $sort + $slice to keep bounded recent-N arrays inside documents safely!

### 1. Positional Operators: $, $[], and $[elem]

**Updating Specific Array Elements in Place:**

```javascript
// 1) $ updates FIRST array element matched in filter:
db.carts.updateOne({ "items.sku": "A1" }, { $inc: { "items.$.qty": 1 } });
// 2) $[] updates ALL elements in the array:
db.carts.updateOne({ _id: 9 }, { $set: { "items.$[].checked": true } });
// 3) $[e] updates ONLY elements matching arrayFilters:
db.carts.updateOne({ _id: 9 }, { $set: { "items.$[e].disc": 0.1 } },
  { arrayFilters: [ { "e.qty": { $gte: 5 } } ] });
```

### 2. Positional Update Flow

```mermaid
flowchart LR
    N0["Filter Doc"] --> N1["arrayFilters"]
    N1 --> N2["Mutate $[e]"]
```

| Syntax | Matches |
|---|---|
| `arr.$` | First match in query |
| `arr.$[]` | Every array element |
| `arr.$[e]` | All matching `arrayFilters` |

### 3. Bounded $push Queue

**Keep Top 20 Latest Events:**

```javascript
db.users.updateOne({ _id: 7 },
  { $push: {
      logins: {
        $each: [{ ts: new Date() }],
        $sort: { ts: -1 },
        $slice: 20
      }
  } });
```

### 4. $addToSet (Unique Set)

**Append Only If Missing:**

```javascript
db.posts.updateOne({ _id: 5 },
  { $addToSet: {
      tags: { $each: ["go", "db"] }
  } });
```

`$addToSet` checks exact BSON equality; key order in subdocs matters!

### 5. $pull, $pullAll & $pop

**Remove Elements Cleanly:**

```javascript
// Remove matching items:
db.carts.updateOne({ _id: 9 },
  { $pull: { items: { qty: 0 } } });
// -1 drops first, 1 drops last:
db.q.updateOne({ _id: 1 }, { $pop: { jobs: -1
} });
```

### 6. Nested Array Updates & $push $position Modifier

**Target Nested Sub-Arrays with Multiple $[id] Filters & Prepend with $position:**

```javascript
// Nested matrix update (boards -> lists -> cards):
db.boards.updateOne({ _id: 1 }, { $set: { "lists.$[l].cards.$[c].done": true } },
  { arrayFilters: [ { "l.name": "Todo" }, { "c.id": "C-9" } ] });
// Prepend to index 0 while trimming to 10 items:
db.feed.updateOne({ _id: 1 }, { $push: { posts: { $each: [newPost], $position: 0, $slice: 10 } }
});
```

### 7. Modifier Cheat Sheet

| Modifier | Role in `$push` |
|---|---|
| `$each` | Push multiple items (required) |
| `$slice` | Cap array (`0` empties, `-N` tail) |
| `$sort` | Sort before slicing |
| `$position` | Insert at specific index (`0` head) |

### 8. Zero-Bloat Array Tip

> [!NOTE]
> **Performance Tip:** Unbounded `$push` causes document growth, WiredTiger page splits, and 16 MiB crashes. Always pair `$push` with `$slice` or use child references!

### 9. Common Mistakes

- ❌ Forgetting `$each` in `$push: { tags: ["a", "b"] }` - inserts a nested array `[["a", "b"]]`!
- ❌ Using `$` without referencing the array field inside the query filter.

### 10. Key Points

- ✅ `$[elem]` supports nested arrays (`a.$[x].b.$[y]`).
- ✅ `$pull` removes ALL matching elements at once.
- ✅ `$addToSet` guarantees element uniqueness.

---

## Page 12 — MongoDB bulkWrite & findOneAndUpdate

*Mixed batch writes, MongoDB 8.0 multi-collection bulkWrite, and atomic read-modify-write*

> [!TIP]
> Set returnDocument: 'after' in findOneAndUpdate when you need the updated doc - default is 'before'!

### 1. Collection bulkWrite([...]) Mixed Batch

**Combine Inserts, Updates & Deletes in One Round Trip:**

```javascript
db.orders.bulkWrite([
  { insertOne: { document: { _id: 101, status: "new", amt: 40 } } },
  { updateOne: { filter: { _id: 99 }, update: { $set: { status: "paid" } } } },
  { deleteOne: { filter: { _id: 50 } } }
], { ordered: false });
```

**Output:**

```text
{ insertedCount: 1, modifiedCount: 1, deletedCount: 1 }
```

### 2. MongoDB 8.0 db.bulkWrite()

MongoDB **8.0** adds `MongoClient.bulkWrite()` (`db.bulkWrite()`), batching writes across **multiple** **collections** in ONE network call!

**Multi-Namespace Batch (8.0):**

```javascript
db.getSiblingDB("admin").bulkWrite([
  { insertOne: { ns: "shop.orders",
      document: { id: 1 } } },
  { updateOne: { ns: "shop.audit",
      filter: { k: 1 },
      update: { $inc: { n: 1 } } } }
]);
```

### 3. Atomic Job Claim Pattern

**Zero-Race Queue Worker:**

```javascript
const job = db.jobs.findOneAndUpdate(
  { state: "queued" },
  { $set: { state: "running" },
    $currentDate: { started: true } },
  { sort: { priority: -1 },
    returnDocument: "after" }
);
```

### 4. findOneAndUpdate / Replace / Delete Options

| Option | Values | Purpose |
|---|---|---|
| `returnDocument` | `"before"` (def) / `"after"` | Controls whether old or mutated doc returns |
| `sort` | `{ priority: -1, ts: 1 }` | Determines which matched doc gets updated |
| `upsert` | `true` / `false` | Creates doc if filter matches nothing |
| `projection` | `{ _id: 1, state: 1 }` | Trims fields returned over the wire |
| `includeResultMetadata` | `true` / `false` | Returns `{ value, ok, lastErrorObject }` |

Legacy `{ new: true }` in Mongoose maps to native driver `{ returnDocument: "after" }`.

### 5. findOneAndDelete & Bulk Write Error Inspection

**Pop Next Task Atomically & Handle Partial Bulk Errors:**

```javascript
// Pop & delete oldest pending task in 1 atomic operation:
const popped = db.tasks.findOneAndDelete({ status: "ready" }, { sort: { createdAt: 1 } });
// Inspect writeErrors when bulkWrite(..., { ordered: false }) hits duplicates:
try { db.items.bulkWrite(ops, { ordered: false }); }
catch (err) { err.writeErrors.forEach(e => print(e.index, e.errmsg)); }
```

### 6. Batch Sizing Flow

```mermaid
flowchart LR
    N0["1k Ops Batch"] --> N1["OP_MSG"]
    N1 --> N2["Bulk Exec"]
```

Keep application batches around **500-2,000 ops** for optimal RAM, latency, and retry isolation.

### 7. Sequence Counter Tip

> [!NOTE]
> **Auto-Increment IDs:** Use `findOneAndUpdate({` `_id: "inv" }, { $inc: { seq: 1 } }, { upsert:` `true, returnDocument: "after" })` for gap-free human ticket numbers.

### 8. Common Mistakes

- ❌ Using `findOne()` followed by `updateOne()` for counters or job locks (classic race condition!).
- ❌ Forgetting `returnDocument: "after"` and reading stale pre-update values.

### 9. Key Points

- ✅ `bulkWrite` supports `insertOne`, `updateOne/Many`, `replaceOne`, `deleteOne/Many`.
- ✅ `findOneAndUpdate` holds a single-doc write lock: 100% atomic.
- ✅ `ordered: false` improves batch throughput.

---

## Page 13 — MongoDB Deletes & TTL Expiration

*deleteOne, deleteMany, drop() performance, and automatic time-based document eviction*

> [!TIP]
> To clear an entire collection, use db.col.drop() instead of deleteMany({}) to reclaim storage fast!

### 1. deleteOne & deleteMany

**Remove Matched Documents:**

```javascript
db.tokens.deleteOne({ _id: "t9" });
db.logs.deleteMany({
  lvl: "debug",
  ts: { $lt: cutoffDate }
});
```

**Output:**

```text
{ acknowledged: true, deletedCount:
1420 }
```

`deleteMany` removes docs individually, updating every index and writing an oplog entry per doc.

### 2. drop() vs deleteMany({})

| Aspect | `deleteMany({})` | `col.drop()` |
|---|---|---|
| Speed | Slow O(N) scan + WAL | Instant metadata unlink |
| Indexes | Preserved (empty) | Dropped (must recreate) |
| Disk Space | Reusable free blocks | Immediately returned to OS |
| Oplog | N delete entries | 1 single drop entry |

### 3. TTL Background Sweep

```mermaid
flowchart LR
    N0["Date Field"] --> N1["TTL Index"]
    N1 --> N2["60s Evict"]
```

- Background TTL thread runs every **60 seconds** on primary.
- Deletes are **not** exact to the millisecond under heavy load.
- Replicates deletions via oplog to secondaries.

### 4. Creating Fixed & Dynamic Per-Document TTL Indexes

**Option A: Fixed Age (24h after createdAt) | Option B: Per-Doc expiresAt:**

```javascript
// Option A: Evict 86400 seconds (24h) after createdAt:
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 86400 });
// Option B: Dynamic per-doc expiration using expireAfterSeconds: 0!
db.otpCodes.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });
db.otpCodes.insertOne({ code: "4821", expiresAt: new Date(Date.now() + 300000) });
```

### 5. TTL Eligibility Rules

- Indexed field MUST be a single-field **BSON** **Date** (or array of Dates - uses earliest).
- Docs missing the field or holding a non-Date (e.g. ISO string) are **never** expired.
- Tune `expireAfterSeconds` live via `collMod` without index rebuilds!

### 6. Live TTL Adjustment (collMod) & Soft-Delete Archival Pattern

**Change Retention Window Without Rebuilding + Filter Out Soft-Expired Docs:**

```javascript
// Extend TTL window from 7 days to 30 days in-place:
db.runCommand({ collMod: "sessions", index: { keyPattern: { createdAt: 1 }, expireAfterSeconds:
2592000 } });
// App query safeguard (since TTL sweeps every 60s, hide already-expired rows on read!):
db.otpCodes.find({ code: "4821", expiresAt: { $gt: new Date() } });
```

### 7. WiredTiger Space Reclaim

- `deleteMany` marks space reusable inside WiredTiger files, NOT shrunk on OS disk.
- Run `compact` on secondaries (rolling) or `drop()` old date-partitioned collections to reclaim disk.

### 8. Compound TTL Workaround

> [!NOTE]
> **Partial TTL Index:** Need TTL only for free-tier docs? Combine `{ createdAt: 1 }` with `{` `expireAfterSeconds: 604800,` `partialFilterExpression: { plan: "free" } }`!

### 9. Common Mistakes

- ❌ Trying to create a TTL index on `_id` or a compound `{ tenant: 1, ts: 1 }` index (unsupported!).
- ❌ Storing timestamps as ISO strings or epoch integers - TTL silently ignores non-Date types.

### 10. Key Points

- ✅ Use `expireAfterSeconds: 0` + `expiresAt` for variable TTLs.
- ✅ Always include `expiresAt: { $gt: new Date() }` in strict reads.
- ✅ Use `collMod` to adjust expiry seconds safely.

---

## Page 14 — MongoDB Schema Validation ($jsonSchema)

*Enforcing field types, constraints, and safe rollouts inside MongoDB collections*

> [!TIP]
> Roll out strict $jsonSchema rules with validationAction: 'warn' first to spot bad writes safely!

### 1. Defining $jsonSchema on a Collection

**Create Collection with Draft-4 $jsonSchema Validator:**

```javascript
db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["_id", "status", "total"],
      additionalProperties: false,
      properties: {
        _id: { bsonType: "objectId" },
        status: { enum: ["pending", "paid", "shipped"] },
        total: { bsonType: "decimal", minimum: 0 }
      }
    }
  }
});
```

### 2. Validation Flow

```mermaid
flowchart LR
    N0["Write Op"] --> N1["$jsonSchema"]
    N1 --> N2["Err / Warn"]
```

- Runs server-side on `insert` and `update`.
- Uses `bsonType` (`"objectId"`, `"decimal"`, `"date"`, `["string", "null"]`).
- Supports nested `properties`, `items`, `minItems`, `pattern` regex.

### 3. validationLevel Modes

| Level | Behavior |
|---|---|
| `strict` (def) | Validates ALL inserts and updates |
| `moderate` | Validates inserts & updates to valid docs; skips legacy invalid docs |
| `off` | Disables validation completely |

### 4. validationAction Modes

- `error` **(default)**: Rejects invalid write with **Error** **Code 121** (`Document failed validation`).
- `warn`: Allows write to succeed and logs a warning to the `mongod` diagnostic log! Deploy `warn` in prod for 1 week before switching to `error`.

### 5. Updating Rules Live (collMod)

**Apply or Relax Validator:**

```javascript
db.runCommand({
  collMod: "orders",
  validator: { $jsonSchema: rule },
  validationLevel: "moderate",
  validationAction: "error"
});
```

### 6. Nested Objects, Array Items & Finding Legacy Invalid Docs

**Validate Nested Arrays + Audit Existing Invalid Rows Before Tightening:**

```javascript
// Inside properties: items: { bsonType: "array", minItems: 1, items: { bsonType: "object", required:
["sku"] } }
// Find all existing docs that violate the new schema using $nor:
db.orders.find({ $nor: [ { $jsonSchema: newRule } ] }).limit(20);
```

### 7. Common JSON Schema Keywords

| Keyword | Applies To |
|---|---|
| `minLength` / `pattern` | String length & regex |
| `minimum` / `maximum` | Numeric bounds |
| `uniqueItems` | Array element uniqueness |
| `oneOf` / `anyOf` | Polymorphic schemas |

### 8. Detailed Failure Info

> [!NOTE]
> **Debug Tip:** MongoDB returns `errInfo.details` pinpointing exact failing fields, expected `bsonType`, and violated `enum` or `minimum` rules!

### 9. Common Mistakes

- ❌ Setting `additionalProperties: false` while forgetting `_id` inside `properties` (rejects ALL inserts!).
- ❌ Using JSON Schema `type: "integer"` instead of `bsonType: "int"` / `"long"`.

### 10. Key Points

- ✅ Use `validationLevel: "moderate"` during legacy migrations.
- ✅ Audit violations cleanly using `{ $nor: [{` `$jsonSchema: ... }] }`.
- ✅ `db.getCollectionInfos({ name: "orders" })` inspects active rules.

---

## Page 15 — MongoDB Aggregation Pipeline

*Composable server-side data processing stages with index optimization and streaming*

> [!TIP]
> Always put $match and $sort first so MongoDB uses B-tree indexes before transforming documents!

### 1. Core Pipeline Stages at a Glance

| Stage | SQL Equivalent | Key Role |
|---|---|---|
| `$match` | `WHERE` / `HAVING` | Filters docs; uses indexes if placed before `$project`/`$group` |
| `$project` / `$set` | `SELECT` / alias | Includes, excludes, renames, or computes derived fields |
| `$unwind` | `CROSS APPLY` | Flattens an array into 1 document per array element |
| `$group` | `GROUP BY` | Aggregates docs by `_id` key using accumulators (`$sum`, `$avg`) |
| `$lookup` | `LEFT OUTER JOIN` | Joins documents from another collection in same DB |
| `$sort` + `$limit` | `ORDER BY ... LIMIT` | Coalesced into top-N heap sort using O(N) time, O(K) RAM |
| `$facet` | Multi-query CTE | Runs multiple sub-pipelines concurrently on one pass |

### 2. Memory Limits & Optimizer

- **100 MiB RAM Limit**: Blocking stages (`$group`, `$sort`, `$setWindowFields`) cap RAM at 100 MiB per stage.
- **Disk Spill**: `allowDiskUse: true` (default in 6.0+) spills temp files to `_tmp` above 100 MiB.
- **16 MiB Output**: Each result document must fit under 16 MiB.
- **Auto-Coalesce**: Planner pushes `$match` above `$set` and merges `$sort + $limit` automatically!

### 3. Real-World Multi-Stage Pipeline Example

**Top 3 Revenue Categories for 2026 Paid Orders:**

```javascript
db.orders.aggregate([
  { $match: { status: "paid", placedAt: { $gte: ISODate("2026-01-01") } } },
  { $group: { _id: "$category", revenue: { $sum: "$total" }, orders: { $count: {} } } },
  { $sort: { revenue: -1 } },
  { $limit: 3 }
]);
```

**Output:**

```text
[ { _id: 'electronics', revenue: 184200, orders: 612 }, ... ]
```

### 4. Special Stage Ordering Rules

- **First Stage Only**: `$search`, `$vectorSearch`, `$geoNear`, `$collStats`, `$indexStats`.
- **Last Stage Only**: `$out`, `$merge`.
- **Views**: `db.createView()` wraps a stored read-only pipeline.

### 5. Debug Pipeline with explain()

> [!NOTE]
> **Optimizer Check:** Run `db.col.explain("executionStats")` before `.aggregate([...])` to verify your initial `$match` + `$sort` hit `IXSCAN`!

### 6. Common Mistakes

- ❌ Placing `$unwind` or `$lookup` BEFORE `$match` (multiplies wasted I/O!).
- ❌ Expecting `aggregate()` to auto-mutate the source collection without `$merge` or `$out`.

### 7. Key Points

- ✅ Stages run sequentially left-to-right.
- ✅ Returns a cursor (not an array) just like `find()`.
- ✅ Field references in expressions start with `$` (`"$price"`).

---

## Page 16 — MongoDB $match, $project & $addFields

*Filtering streams, transforming document shapes, and conditional pipeline expressions*

> [!TIP]
> Use $set / $addFields when adding or overriding fields; use $project when whitelisting a small shape!

### 1. Early + Late $match

**Filter Before AND After Compute:**

```javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $set: {
      net: { $subtract: [
        "$total", "$tax"
      ] }
  } },
  { $match: { net: { $gt: 100 } } }
]);
```

First `$match` uses index; second filters on computed `net`.

### 2. $project vs $addFields / $set & $unset

**Shaping & Enriching Documents:**

```javascript
// $project keeps ONLY explicitly listed fields (plus _id unless 0):
{ $project: { _id: 0, orderNo: 1, year: { $year: "$placedAt" } } }
// $set (alias for $addFields) keeps ALL existing fields + adds/overwrites:
{ $set: { fullName: { $concat: ["$first", " ", "$last"] } } },
{ $unset: ["passwordHash", "internalNotes"] }
```

**Output:**

```text
$set keeps full doc + adds fullName; $unset removes sensitive keys cleanly
```

### 3. Conditional Logic: $cond, $switch & $ifNull

**Dynamic Tiering & Default Fallbacks:**

```json
{ $set: {
    discount: { $ifNull: [ "$promoRate", 0 ] },
    label: { $cond: { if: { $gte: ["$total", 500] }, then: "VIP", else: "Std" } },
    bucket: {
      $switch: {
        branches: [
          { case: { $lt: ["$age", 18] }, then: "minor" },
          { case: { $gte: ["$age", 65] }, then: "senior" }
        ],
        default: "adult"
      }
    }
} }
```

### 4. String & Date Expressions

| Expression | Example / Role |
|---|---|
| `$concat` / `$split` | Join or tokenize strings |
| `$toLower` / `$trim` | Normalize email/slug text |
| `$dateTrunc` | Round timestamp to `day`/`hour` |
| `$dateDiff` | Age between two Dates in `unit` |
| `$toDecimal` | Safe string/float type conversion |

### 5. Dynamic Field Shaping ($replaceRoot, $mergeObjects & $objectToArray)

**Promote Subdocument to Root or Merge Defaults Cleanly:**

```javascript
// Promote nested profile object as top-level document:
{ $replaceRoot: { newRoot: { $mergeObjects: [ { tier: "free" }, "$profile", { id: "$_id" } ] } } }
// Convert dynamic key/value map { US: 10, EU: 4 } into iterable [ { k: 'US', v: 10 }, ... ]:
{ $set: { regionPairs: { $objectToArray: "$regionCounts" } } }
```

### 6. $$REMOVE Conditional Drop

**Omit Field Dynamically:**

```json
{ $project: {
    name: 1,
    phone: { $cond: [
      "$sharePhone",
      "$phone", "$$REMOVE"
    ] }
} }
```

### 7. Stage Alias & Cleanup

> [!NOTE]
> **Clean Output Tip:** Returning `"$$REMOVE"` inside `$cond` omits optional fields cleanly instead of emitting `null` keys!

### 8. Common Mistakes

- ❌ Using `$project: { total: 1 }` and accidentally dropping all other document fields downstream.
- ❌ Writing `"total"` instead of `"$total"` inside aggregation arithmetic expressions.

### 9. Key Points

- ✅ `$set` is an exact alias for `$addFields`.
- ✅ Pair `$unset` with `$set` for readable pipelines.
- ✅ Only `$match` (not `$expr` inside `$project`) filters out rows.

---

## Page 17 — MongoDB $group & $bucket Analytics

*Aggregating streams by key, statistical accumulators, histograms, and $topN in 8.x*

> [!TIP]
> Use $group: { _id: null, ... } to compute grand totals, and $topN to avoid slow $sort + $group!

### 1. Grouping & Multi-Accumulator Example

**Compute Category Revenue, Count & Unique Buyers:**

```javascript
db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: {
      _id: { cat: "$category", yr: { $year: "$placedAt" } },
      revenue: { $sum: "$total" },
      avgOrder: { $avg: "$total" },
      orderCount: { $count: {} },
      buyers: { $addToSet: "$userId" }
  } },
  { $sort: { revenue: -1 } }
]);
```

**Output:**

```text
{ _id: { cat: 'tech', yr: 2026 }, revenue: 94200, avgOrder: 314, orderCount: 300, buyers:
[...] }
```

### 2. Key $group Accumulators

| Accumulator | Computes |
|---|---|
| `$sum` / `$avg` | Sum (`1` counts rows) / Mean |
| `$count: {}` | Row count (shorthand for `$sum: 1`) |
| `$min` / `$max` | Extreme scalar value in group |
| `$first` / `$last` | Value from 1st/last doc (sort first!) |
| `$push` | Array of all values (watch 16MB!) |
| `$addToSet` | Deduplicated array of values |
| `$topN` / `$bottomN` | Bounded top-N items per group |

### 3. $bucket Histograms

**Price Range Buckets:**

```json
{ $bucket: {
    groupBy: "$price",
    boundaries: [0, 50, 200, 1000],
    default: "1000+",
    output: { n: { $sum: 1 } }
} }
```

Use `$bucketAuto: { groupBy: "$price", buckets: 5` `}` for auto equal-density bins.

### 4. Bounded Top-N per Group ($topN / $firstN)

**Top 3 Highest-Spending Orders per Region (Single Stage, No Global Sort!):**

```javascript
db.orders.aggregate([
  { $group: {
      _id: "$region",
      top3: { $topN: { n: 3, sortBy: { total: -1 }, output: ["$orderNo", "$total"] } }
  } }
]);
```

`$topN` keeps only N heap entries per group in RAM instead of sorting millions of rows globally and pushing giant arrays!

### 5. Conditional Sums, Grand Totals (_id: null) & Percentiles (7.0+/8.x)

**Compute Pass/Fail Counts & p95 Latency in One Single $group Pass:**

```javascript
db.apiLogs.aggregate([ { $group: {
  _id: null,
  errors: { $sum: { $cond: [ { $gte: ["$status", 500] }, 1, 0 ] } },
  p95ms:  { $percentile: { input: "$latencyMs", p: [0.95], method: "approximate" } }
} } ]);
```

### 6. StdDev & Median Ops

- `$median`: Exact/approx 50th percentile without sorting.
- `$stdDevPop` / `$stdDevSamp`: Statistical variance metrics.
- `$sortByCount: "$tag"`: Instant frequency histogram.

### 7. $sortByCount One-Liner

> [!NOTE]
> **Frequency Shortcut:** `{ $sortByCount: "$status"` `}` expands to `$group` (`$sum: 1`) + `$sort: { count:` `-1 }` automatically!

### 8. Common Mistakes

- ❌ Using `$push: "$$ROOT"` on huge groups and blowing the 16 MiB document ceiling.
- ❌ Calling `$first` without an upstream `$sort` (order is undefined!).

### 9. Key Points

- ✅ `$group` blocks streaming until all group keys finish.
- ✅ Use `_id: null` for ungrouped whole-collection totals.
- ✅ Prefer `$topN` over `$sort` + `$push` + `$slice`.

---

## Page 18 — MongoDB $unwind & Array Pipelines

*Expanding arrays safely and transforming nested lists in-place with $filter/$map/$reduce*

> [!TIP]
> Prefer $filter, $map, and $reduce inside $set over $unwind+ $group whenever staying within one doc!

### 1. $unwind with Null/Empty Preservation

**Flatten Line Items Without Dropping Empty Carts:**

```javascript
db.carts.aggregate([
  { $unwind: {
      path: "$items",
      includeArrayIndex: "itemIdx",
      preserveNullAndEmptyArrays: true
  } }
]);
```

**Output:**

```text
1 doc with 3 items -> 3 docs (itemIdx: 0,1,2); [] cart -> 1 doc without items field
```

### 2. Unwind vs In-Place

```mermaid
flowchart LR
    N0["Doc [3 Items]"] --> N1["$unwind"]
    N1 --> N2["3 Flat Docs"]
```

- Use `$unwind` when grouping/sorting ACROSS docs by array item.
- Avoid `$unwind` if you only re-group back to the same `_id`!

### 3. $filter (Subset Array)

**Keep Only In-Stock Items:**

```json
{ $set: { activeItems: {
    $filter: {
      input: "$items",
      as: "it",
      cond: {
        $gt: ["$$it.qty", 0]
      }
    }
} } }
```

### 4. $map (Transform Elements)

**Compute Line Subtotals:**

```json
{ $set: { lineTotals: {
    $map: {
      input: "$items",
      as: "it",
      in: { $multiply: [
        "$$it.qty", "$$it.price"
      ] }
    }
} } }
```

### 5. $reduce & $size

**Fold Array to Single Total:**

```json
{ $set: { grandTotal: {
    $reduce: {
      input: "$items",
      initialValue: 0,
      in: { $add: ["$$value",
        "$$this.price"
      ] }
    }
} } }
```

### 6. Sorting, Slicing & Combining Arrays In-Place

**Sort Embedded Array Elements & Zip Parallel Arrays Without $unwind:**

```json
{ $set: {
    topEvents: { $slice: [ { $sortArray: { input: "$events", sortBy: { ts: -1 } } }, 5 ] },
    paired:    { $zip: { inputs: [ "$skus", "$qtys" ] } },
    hasVip:    { $in: [ "vip", { $ifNull: ["$tags", []] } ] }
} }
```

### 7. Modern Array Expressions

| Operator | Action |
|---|---|
| `$sortArray` | Sort embedded array in-doc |
| `$firstN` / `$maxN` | Top N items inside an array |
| `$concatArrays` | Merge arrays + `$setUnion` dedup |

### 8. Double-Dollar $$ Variables

> [!NOTE]
> **Syntax Rule:** Root fields use single `$` (`$items`), whereas loop variables (`$$it`, `$$value`, `$$this`) and system vars (`$$ROOT`, `$$NOW`) require double `$$`!

### 9. Common Mistakes

- ❌ Calling `{ $unwind: "$items" }` and silently losing docs whose `items` array is empty or missing.
- ❌ Writing `"$it.qty"` instead of `"$$it.qty"` inside `$filter` / `$map`.

### 10. Key Points

- ✅ `$unwind` multiplies document count across the pipeline.
- ✅ `$filter`/`$map`/`$reduce` stay O(N) streaming in-doc.
- ✅ Wrap nullable arrays with `$ifNull: ["$arr", []]` before `$in` or `$size`.

---

## Page 19 — MongoDB $lookup Joins & $graphLookup

*Left outer joins, correlated sub-pipelines, and recursive hierarchy traversal*

> [!TIP]
> ALWAYS index the foreignField on the joined collection - unindexed $lookup runs N full table scans!

### 1. Equality & Correlated Sub-Pipeline $lookup

**Left Outer Join with Optional Inner Filter + Limit:**

```javascript
// 1) Simple equality join:
{ $lookup: { from: "users", localField: "userId", foreignField: "_id", as: "userArr" } }
// 2) Correlated sub-pipeline (filter + sort + limit on joined collection):
{ $lookup: {
    from: "reviews",
    localField: "_id", foreignField: "productId",
    let: { minStars: 4 },
    pipeline: [ { $match: { $expr: { $gte: ["$stars", "$$minStars"] } } }, { $limit: 3 } ],
    as: "topReviews"
} }
```

### 2. Join Mechanics

```mermaid
flowchart LR
    N0["orders.userId"] --> N1["$lookup"]
    N1 --> N2["users._id"]
```

- `$lookup` ALWAYS outputs an **array** (`as` field), even on 1:1 matches.
- If no match exists, `as` is `[]` (left outer join).
- Cannot join across different databases in `$lookup`.

### 3. Unpacking 1:1 Joins Safely

**Extract Single Object via $first:**

```json
{ $lookup: { ... as: "userArr" } },
{ $set: {
    user: { $first: "$userArr" }
} },
{ $unset: "userArr" }
```

Using `$first` avoids `$unwind` (which drops missing matches unless preserved)!

### 4. Recursive Hierarchy Traversal with $graphLookup

**Traverse Org Chart / Category Ancestors Recursively:**

```javascript
db.employees.aggregate([
  { $match: { _id: "E42" } },
  { $graphLookup: {
      from: "employees", startWith: "$managerId",
      connectFromField: "managerId", connectToField: "_id",
      as: "managementChain", maxDepth: 5, depthField: "hops"
  } }
]);
```

### 5. Joining Array Elements & Merging Collections ($unionWith)

**Look Up Array of SKUs + Union Two Collections Together:**

```javascript
// localField can be an array (items.sku) -> matches any sku in catalog:
{ $lookup: { from: "catalog", localField: "items.sku", foreignField: "_id", as: "itemDocs" } }
// Combine live orders + archived orders (SQL UNION ALL) in one query:
db.orders_2026.aggregate([ { $match: { userId: 7 } }, { $unionWith: { coll: "orders_2025",
pipeline: [{ $match: { userId: 7 } }] } } ]);
```

### 6. Sub-Pipeline Perf Rule

- Put `localField`/`foreignField` at top of `$lookup` even when using `pipeline` so MongoDB uses index equality!
- Add `$project` inside `pipeline` to avoid sending unused fields.

### 7. Pre-Join Modeling Tip

> [!NOTE]
> **Performance Rule:** If every page render needs `order` + `userName`, store `userName` directly via Extended Reference instead of running `$lookup` on every request!

### 8. Common Mistakes

- ❌ Forgetting an index on `foreignField` / `connectToField`.
- ❌ Hitting the 16 MiB doc limit when a 1:many `$lookup` pulls 50,000 child docs into one array.

### 9. Key Points

- ✅ `$unionWith` combines multiple collections cleanly.
- ✅ Always cap `$graphLookup` with `maxDepth`.
- ✅ `$lookup` works against sharded `from` collections in modern MongoDB.

---

## Page 20 — MongoDB $facet, $merge & $out

*Single-pass pagination metadata, multi-branch facets, and materialized rollups*

> [!TIP]
> $facet outputs ONE combined document - keep branches paginated so the result stays below 16 MiB!

### 1. Single-Pass Pagination + Metadata with $facet

**Compute Total Count & Page Slice in One Aggregation:**

```javascript
db.products.aggregate([
  { $match: { category: "audio", inStock: true } },
  { $sort: { price: 1, _id: 1 } },
  { $facet: {
      meta: [ { $count: "total" } ],
      data: [ { $skip: 20 }, { $limit: 10 }, { $project: { title: 1, price: 1 } } ]
  } }
]);
```

**Output:**

```text
{ meta: [ { total: 148 } ], data: [ /* 10 items */ ] }
```

### 2. Multi-Branch $facet

```mermaid
flowchart TD
    P["$match Stream"] --> C0["meta[]"]
    P --> C1["data[]"]
    P --> C2["facets[]"]
```

- Shares upstream `$match`/`$sort` work across all sub-pipelines.
- Ideal for e-commerce filter sidebars + result page.

### 3. $out vs $merge

| Feature | `$out` | `$merge` |
|---|---|---|
| Behavior | Replaces entire collection atomically | Incremental upsert / merge / keep |
| Existing Data | Overwritten completely | Preserved & updated by `on` key |
| Sharded Target | Not supported | Supported! |
| Cross-DB | Supported | Supported! |

### 4. Incremental Materialized Views with $merge

**Hourly Sales Rollup Updating Only Changed Days:**

```javascript
db.orders.aggregate([
  { $match: { updatedAt: { $gte: lastRunTs } } },
  { $group: { _id: { $dateTrunc: { date: "$placedAt", unit: "day" } }, rev: { $sum: "$total" } }
},
  { $merge: {
      into: "daily_revenue", on: "_id",
      whenMatched: "merge", whenNotMatched: "insert"
  } }
]);
```

### 5. All $merge Conflict Policies & $out Syntax

| $merge Option | Values | When to Use |
|---|---|---|
| `whenMatched` | `"replace"`, `"keepExisting"`, `"merge"`, `"fail"`, `[pipeline]` | Use `[ { $set: { rev: { $add: ["$rev", "$` `$new.rev"] } } } ]` for delta sums! |
| `whenNotMatched` | `"insert"`, `"discard"`, `"fail"` | `"insert"` creates new keys; `"discard"` updates existing only |
| `{ $out: { db, coll` `} }` | Target db + collection | Full nightly rebuild with atomic swap |

### 6. On-Demand Views vs Rollups

- **Standard View**: `db.createView()` runs live on read (always fresh, uses source indexes).
- **Materialized (**`$merge`**)**: Pre-computed table for sub-ms dashboards!

### 7. Deep Pagination Tip

> [!WARNING]
> **Scale Warning:** `$facet` buffers all matched docs before running branches. For deep infinite feeds (>10k docs), switch to keyset cursor pagination (`_id < lastId`).

### 8. Common Mistakes

- ❌ Putting un-limited branches inside `$facet` and crashing with `BSONObj size > 16MB`.
- ❌ Using `$merge` with custom `on: ["day", "region"]` without a unique index on those keys!

### 9. Key Points

- ✅ `$out` and `$merge` MUST be the very last stage.
- ✅ `$merge` requires a unique index matching its `on` fields.
- ✅ Use `whenMatched: [pipeline]` for incremental counters.

---

## Page 21 — MongoDB $setWindowFields Windows

*Running totals, moving averages, rankings, and lag/lead without collapsing documents*

> [!TIP]
> Unlike $group, $setWindowFields keeps every input document intact while adding window metrics!

### 1. Running Totals & 7-Day Moving Average

**Partitioned Time-Series Window Metrics:**

```javascript
db.sales.aggregate([
  { $setWindowFields: {
      partitionBy: "$storeId",
      sortBy: { day: 1 },
      output: {
        runningRev: { $sum: "$amount", window: { documents: ["unbounded", "current"] } },
        avg7Day:    { $avg: "$amount", window: { range: [-6, 0], unit: "day" } },
        storeRank:  { $denseRank: {} }
      }
  } }
]);
```

### 2. Window Anatomy

```mermaid
flowchart TB
    L0["partitionBy: Group Slice"]
    L0 --> L1["sortBy: Ordering Key"]
    L1 --> L2["documents: [-N, +M] Rows"]
    L2 --> L3["range: [-6, 0] + unit"]
```

Omit `partitionBy` to treat the entire collection as one global window.

### 3. Ranking Operators

| Op | Tie Example (10,10,8) |
|---|---|
| `$rank` | `1, 1, 3` (skips gaps) |
| `$denseRank` | `1, 1, 2` (no gaps) |
| `$documentNumber` | `1, 2, 3` (strict seq) |

Requires `sortBy` and does NOT take a `window` frame.

### 4. $shift (Lag / Lead Deltas)

**Compare with Previous Day:**

```javascript
prevPrice: {
  $shift: {
    output: "$close",
    by: -1,
    default: null
  }
}
```

Negative `by` looks backward (LAG); positive `by` looks ahead (LEAD).

### 5. Time-Series Window Ops

- `$expMovingAvg`: Smooths noisy IoT signals (`N` or `alpha`).
- `$derivative`: Rate of change per `unit` (e.g. km/ hour).
- `$integral`: Trapezoidal area under curve (e.g. kWh from kW!).
- `$locf` / `$linearFill`: Fill missing sensor timestamps.

### 6. Gap Filling ($densify + $linearFill / $locf) for Sparse Time-Series

**Generate Missing Hourly Slots & Interpolate Sensor Values:**

```javascript
db.telemetry.aggregate([
  { $densify: { field: "ts", partitionByFields: ["sensor"], range: { step: 1, unit: "hour", bounds:
"partition" } } },
  { $setWindowFields: { partitionBy: "$sensor", sortBy: { ts: 1 },
      output: { temp: { $linearFill: "$temp" }, status: { $locf: "$status" } } } }
]);
```

### 7. Frame Bounds Reference

| Bound | Meaning |
|---|---|
| `"unbounded"` | Start or end of partition |
| `"current"` | Current document position |
| `-2` / `+2` | Offset rows or range units |

### 8. Pre-Filter Before Window

> [!NOTE]
> **RAM Tip:** Always filter with `$match` BEFORE `$setWindowFields` - each partition buffers inside the 100 MiB stage limit!

### 9. Common Mistakes

- ❌ Using `documents` or `range` bounds without specifying `sortBy` (throws error!).
- ❌ Specifying `unit: "day"` on `range` when `sortBy` field is a number instead of a Date.

### 10. Key Points

- ✅ `documents` counts rows; `range` measures numeric/ date spans.
- ✅ Combine `$densify` + `$linearFill` for clean chart series.
- ✅ Supports `$shift`, `$rank`, `$denseRank`, `$top`, `$sum`.

---

## Page 22 — MongoDB Search & $vectorSearch

*Full-text Lucene fuzzy search, HNSW vector ANN similarity, and hybrid RAG scoring*

> [!TIP]
> $search and $vectorSearch MUST be the very first stage in your aggregation pipeline!

### 1. Semantic Vector Search ($vectorSearch)

**Approximate Nearest Neighbor (ANN) RAG Query with Pre-Filter:**

```javascript
db.kb_chunks.aggregate([
  { $vectorSearch: {
      index: "vec_idx", path: "embedding",
      queryVector: [0.021, -0.084, /* ... 1536 dims */],
      numCandidates: 150, limit: 10,
      filter: { tenantId: "acme", published: true }
  } },
  { $project: { text: 1, score: { $meta: "vectorSearchScore" } } }
]);
```

### 2. HNSW Search Flow

```mermaid
flowchart LR
    N0["Query Vec"] --> N1["Pre-Filter"]
    N1 --> N2["HNSW Top-K"]
```

- `numCandidates`: Typically **10x-20x** `limit` for high recall.
- `exact: true`: Skips HNSW for exact ENN scan on small filtered slices.
- **Quantization**: `scalar` or `binary` cuts vector RAM up to 24x!

### 3. Atlas Full-Text ($search)

**Fuzzy Match + Boost + Filter:**

```json
{ $search: {
    index: "default",
    compound: {
      must: [{ text: {
        query: "wireles",
        path: "title",
        fuzzy: { maxEdits: 1 }
      } }],
      filter: [{ equals: {
        path: "inStock", value: true
      } }]
    }
} }
```

### 4. Creating Vector Indexes & Hybrid Search ($rankFusion)

**Create HNSW Vector Index + Hybrid Keyword/Semantic Fusion (8.0):**

```javascript
db.kb_chunks.createSearchIndex("vec_idx", "vectorSearch", {
  fields: [
    { type: "vector", path: "embedding", numDimensions: 1536, similarity: "cosine" },
    { type: "filter", path: "tenantId" }, { type: "filter", path: "published" }
  ]
});
```

MongoDB 8.0 / Atlas supports `$rankFusion` to blend `$vectorSearch` + `$search` pipelines via Reciprocal Rank Fusion (RRF) cleanly.

### 5. Similarity Metrics & Search Operators Comparison

| Similarity / Feature | Vector Range / Role | Best Practice |
|---|---|---|
| `cosine` | Normalized angle similarity | Best default for OpenAI/Cohere text embeddings |
| `dotProduct` | Magnitude + angle (fastest) | Requires pre-normalized unit vectors |
| `euclidean` | L2 spatial distance | Use for image/geo feature vectors |
| `$search` `autocomplete` | Edge-ngram prefix typing | Powers sub-10ms search-as-you-type bars |

### 6. Pagination with Search

- Use `searchAfter` / `searchSequenceToken` instead of deep `$skip`.
- Use `$searchMeta` to fetch instant facet bucket counts without fetching documents.

### 7. Local Search Dev Tip

> [!NOTE]
> **Local Testing:** Run `atlas deployments setup dev` `--type local` (Docker) to get full `mongot` Lucene `$search` and `$vectorSearch` on localhost!

### 8. Common Mistakes

- ❌ Using post-`$match` instead of `filter` inside `$vectorSearch` (returns fewer than `limit` docs!).
- ❌ Forgetting `{ type: "filter" }` in the search index definition for pre-filter fields.

### 9. Key Points

- ✅ Dedicated `mongot` engine serves Lucene & HNSW indexes.
- ✅ `{ $meta: "vectorSearchScore" }` reads normalized score (0..1).
- ✅ Scale `numCandidates` (~10x-20x `limit`) for recall tuning.

---

## Page 23 — MongoDB Compound Indexes & ESR

*B-tree key ordering: Equality first, Sort second, Range last for zero blocking sorts*

> [!TIP]
> Follow ESR strictly: Equality -> Sort -> Range! Putting Range before Sort forces in- memory SORT!

### 1. ESR Rule & Prefix Matching Walkthrough

**Query -> Optimal Compound Index Design:**

```javascript
// Query: equality on status, range on total, sort by createdAt DESC
db.orders.find({ status: "paid", total: { $gte: 50 } }).sort({ createdAt: -1 });
// OPTIMAL ESR Index (E -> S -> R):
db.orders.createIndex({ status: 1, createdAt: -1, total: 1 });
// Leftmost prefixes supported automatically by { a: 1, b: 1, c: 1 }:
// { a }, { a, b }, { a, b, c }   -- NOT { b } or { b, c }!
```

### 2. Covered Queries (Zero Disk Fetch)

**Index-Only Projection:**

```javascript
db.users.createIndex(
  { org: 1, email: 1 }
);
db.users.find(
  { org: "acme" },
  { _id: 0, email: 1 }
);
```

- ✅ `totalDocsExamined: 0` in `explain()`!
- ✅ Must exclude `_id: 0` unless `_id` is in index.

### 3. Managing Indexes Safely in Production & $in Nuance

**Inspect Index Hit Counts ($indexStats) & Manage Life Cycle:**

```javascript
// Check which indexes actually serve queries vs waste RAM/writes:
db.orders.aggregate([ { $indexStats: {} }, { $project: { name: 1, accesses: "$accesses.ops" } } ]);
// Note: Single-value $in acts like Equality; large $in ([a,b,c...]) acts like Range for Sort!
```

### 4. Index Build Behavior

- Modern MongoDB uses **non-blocking hybrid** **builds** (locks only at start/end).
- Max **64** indexes per collection; max key size **unlimited** (4.2+).
- Unique constraints enforce uniqueness at index build time.

### 5. Multi-Field Sort Direction

> [!NOTE]
> **Direction Flip Rule:** An index `{ a: 1, b: -1 }` serves BOTH `sort({ a: 1, b: -1 })` AND exact inverse `sort({ a: -1, b: 1 })` (reverse scan), but NOT `sort({ a: 1, b: 1 })`!

### 6. Common Mistakes

- ❌ Creating redundant `{ status: 1 }` when `{` `status: 1, createdAt: -1 }` already covers it.
- ❌ Putting Range (`total: { $gt: 50 }`) before Sort (`createdAt: -1`) in index keys.

### 7. Key Points

- ✅ Every extra index slows inserts/updates and eats WiredTiger RAM.
- ✅ Index intersections exist, but one tuned ESR compound index beats 2 single indexes.
- ✅ Exclude `_id: 0` for covered queries.

---

## Page 24 — MongoDB Specialized Index Types

*Multikey arrays, partialFilterExpression, sparse vs partial, and dynamic $** wildcards*

> [!TIP]
> Prefer partial indexes over sparse - partialFilterExpression is smaller and far more expressive!

### 1. Multikey Indexes (Arrays)

**Auto-Created on Array Fields:**

```javascript
db.posts.createIndex({
  tags: 1, createdAt: -1
});
```

- Creates 1 B-tree entry per unique array element per doc.
- **Limit**: At most **ONE** array field per compound index (prevents Cartesian explosion).

### 2. Partial Indexes

**Index Only Active Subset:**

```javascript
db.users.createIndex(
  { email: 1 },
  { unique: true,
    partialFilterExpression: {
      email: { $type: "string" }
  } }
);
```

Allows unlimited docs with `email: null` while enforcing uniqueness on real emails!

### 3. Wildcard Indexes ($**)

**Unpredictable Attribute Keys:**

```javascript
db.catalog.createIndex(
  { "specs.$**": 1 }
);
// Compound wildcard (7.0+):
db.catalog.createIndex(
  { cat: 1, "specs.$**": 1 }
);
```

### 4. Wildcard Projections & Partial Query Matching Rules

**Restrict Root Wildcard Keys + Ensure Partial Index Eligibility:**

```javascript
// Index all fields under attributes EXCEPT huge rawNotes blob:
db.items.createIndex({ "$**": 1 }, { wildcardProjection: { "attributes": 1, "attributes.rawNotes": 0
} });
// Partial index on { status: 'queued' } ONLY hits when query ALSO includes { status: 'queued' }!
```

### 5. Safe Index Drop Flow

```mermaid
flowchart LR
    N0["hideIndex()"] --> N1["Monitor 7d"]
    N1 --> N2["dropIndex()"]
```

Hidden indexes still stay updated on writes so `unhideIndex()` recovers instantly!

### 6. Test Drops via hideIndex()

> [!NOTE]
> **Zero-Risk Pruning:** Run `db.col.hideIndex("old_idx")` first! If latency stays flat for a week, safely run `dropIndex()`. If a query breaks, `unhideIndex()` restores it instantly!

### 7. Common Mistakes

- ❌ Using `{ unique: true, sparse: true }` when docs store explicit `field: null` (2nd `null` fails with E11000!).
- ❌ Querying without repeating the `partialFilterExpression` predicate (misses the partial index!).

### 8. Key Points

- ✅ Compound wildcard indexes (7.0+/8.x) pair tenant ID + `$**`.
- ✅ Partial unique indexes solve nullable unique columns cleanly.
- ✅ Check unused indexes via `$indexStats` before dropping.

---

## Page 25 — MongoDB Text Indexes & Collations

*Built-in stemmed keyword search vs locale-aware case-insensitive sorting & equality*

> [!TIP]
> Only ONE text index is allowed per collection; for rich fuzzy/typo search, use Atlas Search ($search)!

### 1. Weighted Text Index & $text Query

**Create Weighted Text Index & Sort by Relevance Score:**

```javascript
db.articles.createIndex(
  { title: "text", body: "text" },
  { weights: { title: 10, body: 2 }, default_language: "english" }
);
db.articles.find(
  { $text: { $search: "\"query planner\" -slow" } },
  { score: { $meta: "textScore" }, title: 1 }
).sort({ score: { $meta: "textScore" } });
```

### 2. Collation Strength Levels

| Strength | Compares |
|---|---|
| `1` | Base chars only (no case/accent) |
| `2` | Base + diacritics (case-insens.) |
| `3` (def) | Case + diacritics (locale sort) |
| `4` / `5` | Identical / whitespace-sensitive |

`strength: 2` treats `"Alice"` and `"alice"` as equal while keeping accent sensitivity.

### 3. Case-Insensitive Index

**Unique Case-Insensitive Email:**

```javascript
db.users.createIndex(
  { email: 1 },
  { unique: true,
    collation: {
      locale: "en",
      strength: 2
  } }
);
```

### 4. Querying with Exact Matching Collation

**Query Collation MUST Match Index Collation to Trigger IXSCAN:**

```javascript
// HITS the index (exact locale + strength match):
db.users.find({ email: "ADA@EXAMPLE.COM" }).collation({ locale: "en", strength: 2 });
// MISSES the index (falls back to COLLSCAN!):
db.users.find({ email: "ADA@EXAMPLE.COM" });
```

**Output:**

```text
Matches { email: 'ada@example.com' } via IXSCAN when .collation() matches!
```

### 5. Collection-Default Collation & Compound Text Prefix Pattern

**Avoid Repeating .collation() on Every Query + Scope $text by Tenant:**

```javascript
// Set collation once at collection creation (all new indexes & queries inherit it!):
db.createCollection("accounts", { collation: { locale: "en", strength: 2 } });
// Compound $text index MUST satisfy Equality first for fast tenant isolation:
db.docs.createIndex({ tenantId: 1, title: "text", body: "text" });
```

### 6. $text vs Atlas Search

| Feature | `$text` | `$search` |
|---|---|---|
| Fuzzy / Typos | No | Yes (`fuzzy`) |
| Partial/Prefix | No | Yes (`autocomplete`) |
| Count / Coll | Max 1 per coll | Unlimited indexes |

### 7. Natural Numeric Sorting

> [!NOTE]
> **Sorting Tip:** Add `numericOrdering: true` to collation so `"item2"` sorts before `"item10"` instead of lexicographical `"item10"` first!

### 8. Common Mistakes

- ❌ Forgetting `.collation(...)` on `find()` or `sort()`, causing an unexpected `COLLSCAN`.
- ❌ Using `$text` for substring/autocomplete matching (`"mong"` will NOT stem-match `"mongodb"`).

### 9. Key Points

- ✅ Set a default collation at `createCollection()` to avoid repeating it.
- ✅ `-word` inside `$text.$search` excludes documents with `word`.
- ✅ Use `collation: { locale: "simple" }` to override default with binary sort.

---

## Page 26 — MongoDB Geospatial 2dsphere Queries

*Storing GeoJSON Points/Polygons, radius queries with $nearSphere, and $geoWithin*

> [!TIP]
> GeoJSON coordinate arrays are ALWAYS [longitude, latitude] - swapping them moves points across oceans!

### 1. GeoJSON Format & Creating a 2dsphere Index

**Store [lon, lat] GeoJSON & Index on Spherical Earth Geometry:**

```javascript
db.places.insertOne({
  name: "Central Cafe",
  category: "coffee",
  loc: { type: "Point", coordinates: [ -73.9857, 40.7484 ] }  // [lon, lat]
});
// Compound 2dsphere accelerates pre-filtered geo queries:
db.places.createIndex({ category: 1, loc: "2dsphere" });
```

### 2. Core Geo Operators

| Operator | Sorted? / Index |
|---|---|
| `$nearSphere` | Yes (closest first); needs 2dsphere |
| `$geoWithin` | No sort; works w/ or w/o index |
| `$geoIntersects` | No sort; polygon/line overlap |
| `$geoNear` (agg) | Yes; computes exact meters |

### 3. Radius Search ($nearSphere)

**Within 5 km (5000 Meters):**

```javascript
db.places.find({
  category: "coffee",
  loc: {
    $nearSphere: {
      $geometry: {
        type: "Point",
        coordinates: [-73.98, 40.75]
      },
      $maxDistance: 5000
    }
  }
}).limit(10);
```

### 4. Distance Field in Aggregation ($geoNear)

**Must Be 1st Stage; Outputs Computed Distance in Meters:**

```javascript
db.places.aggregate([
  { $geoNear: {
      near: { type: "Point", coordinates: [-73.98, 40.75] },
      distanceField: "metersAway",
      maxDistance: 5000,
      query: { category: "coffee" },
      spherical: true
  } },
  { $project: { name: 1, km: { $round: [{ $divide: ["$metersAway", 1000] }, 2] } } }
]);
```

### 5. Polygon Containment ($geoWithin) & Intersection ($geoIntersects)

**Check Delivery Zone Polygons (First & Last Coordinate Must Close the Ring!):**

```javascript
// Find all drivers inside a closed delivery polygon:
db.drivers.find({ loc: { $geoWithin: { $geometry: { type: "Polygon",
  coordinates: [[ [-74.01, 40.70], [-73.95, 40.70], [-73.95, 40.76], [-74.01, 40.70] ]] } } } });
// Reverse check: which stored delivery zones contain a customer point?
db.zones.find({ area: { $geoIntersects: { $geometry: { type: "Point", coordinates: [-73.98,
40.74] } } } });
```

### 6. Geo Validation Rules

- Longitude range: **[-180, 180]**; Latitude range: **[-90, 90]**.
- Polygons must NOT self-intersect and must close (`first == last`).
- Max `1` `2dsphere` field allowed per `$geoNear` unless `key` is specified.

### 7. $geoWithin & Radians

> [!NOTE]
> **Sphere Radians:** `$centerSphere: [[lon, lat], km` `/ 6378.1]` uses Earth radius radians and skips distance sorting, making bounding queries faster!

### 8. Common Mistakes

- ❌ Passing `[latitude, longitude]` instead of `[longitude, latitude]` (fails validation if lat > 90!).
- ❌ Using `$nearSphere` inside a normal `$match` stage (use `$geoNear` in pipelines!).

### 9. Key Points

- ✅ `$maxDistance` with GeoJSON uses **meters**.
- ✅ Supports GeoJSON `Point`, `LineString`, `Polygon`, `MultiPolygon`.
- ✅ Use `2dsphere` (not legacy `2d`) for Earth coordinates.

---

## Page 27 — MongoDB explain('executionStats')

*Reading winningPlan trees, spotting COLLSCAN/blocking SORT, and measuring scan ratios*

> [!TIP]
> Aim for totalDocsExamined / nReturned close to 1.0 - high ratios mean missing or poorly ordered indexes!

### 1. Inspecting executionStats Output

**Run explain('executionStats') on find() or aggregate():**

```javascript
db.orders.find({ status: "paid", total: { $gt: 100 } }).sort({ createdAt: -1
}).explain("executionStats");
```

**Output:**

```text
winningPlan: { stage: 'FETCH', inputStage: { stage: 'IXSCAN', indexName:
'status_1_createdAt_-1_total_1' } }
executionStats: { nReturned: 50, totalKeysExamined: 50, totalDocsExamined: 50, executionTimeMillis: 1
}
```

### 2. Verbosity Modes

| Mode | Runs Query? / Info |
|---|---|
| `queryPlanner` (def) | No; shows chosen + rejected plans |
| `executionStats` | Yes; adds counts, millis, stage stats |
| `allPlansExecution` | Yes; trials all candidate plans |

`queryPlanner` is instant & zero-load on prod; `executionStats` executes the query.

### 3. Stage Dictionary & Plan Cache Inspection

| Stage Name | Healthy? | What It Means |
|---|---|---|
| `IXSCAN` | Good | B-tree index range scan using `indexBounds` |
| `PROJECTION_COVERED` | Best! | Returned from index keys (`totalDocsExamined: 0`) |
| `FETCH` + `IXSCAN` | Normal | Reads full docs matched by `IXSCAN` (watch `docsExamined`) |
| `COLLSCAN` | Alert! | Full collection scan (ok only on tiny <1k collections) |
| `SORT` | Alert! | Blocking in-memory sort; reorder index via ESR! |

### 4. Plan Cache Commands

**Inspect & Clear Plan Cache:**

```javascript
db.orders.getPlanCache().list();
db.orders.getPlanCache().clear();
```

Planner races candidate indexes and caches the winner per query shape (`queryHash`).

### 5. Covered Index Check

> [!NOTE]
> **Gold Standard:** Look for `stage:` `"PROJECTION_COVERED"` + `totalDocsExamined: 0` when queries read directly from index keys without touching collection pages!

### 6. Common Mistakes

- ❌ Only checking `executionTimeMillis` on a tiny dev dataset instead of `totalDocsExamined`.
- ❌ Ignoring `rejectedPlans` when plan cache locks onto a suboptimal index.

### 7. Key Points

- ✅ Healthy ratio: `totalDocsExamined` ~= `nReturned`.
- ✅ Zero `SORT` stage confirms ESR index order works.
- ✅ Check `keysExamined` to catch wide low-selectivity scans.

---

## Page 28 — MongoDB Profiler & Slow Queries

*Capturing slow operations in system.profile, sampling rates, and 8.0 Query Settings*

> [!TIP]
> Never leave profiling level 2 enabled on high- QPS production - use level 1 with slowms + sampleRate!

### 1. Profiling Levels

| Lvl | Logs to `system.profile` |
|---|---|
| `0` | Off (slow ops >100ms still log to file) |
| `1` | Ops slower than `slowms` threshold |
| `2` | ALL operations (heavy write overhead!) |

### 2. Configure Profiler

**Capture 25% of Ops > 50ms:**

```javascript
db.setProfilingLevel(1, {
  slowms: 50,
  sampleRate: 0.25
});
db.getProfilingStatus();
```

### 3. Query system.profile

**Top 5 Slowest Operations:**

```javascript
db.system.profile
  .find({ millis: { $gt: 100 } })
  .sort({ ts: -1 })
  .limit(5);
```

### 4. Diagnostic Fields & MongoDB 8.0 Persistent Query Settings

**Spot Bad Plans & Pin/Reject Shapes Cluster-Wide in MongoDB 8.0:**

```javascript
// Inspect docsExamined vs nreturned, planSummary ('COLLSCAN'), queryHash:
db.system.profile.find({}, { op: 1, ns: 1, millis: 1, docsExamined: 1, nreturned: 1, planSummary: 1
});
// MongoDB 8.0: Pin index or reject harmful query shape WITHOUT code deploys!
db.adminCommand({ setQuerySettings: { find: "orders", filter: { status: "" } },
  settings: { indexHints: { ns: { db: "shop", coll: "orders" }, allowedIndexes: ["status_1"] } } });
```

### 5. Tuning Workflow

```mermaid
flowchart LR
    N0["Op > 50ms"] --> N1["system.profile"]
    N1 --> N2["Add ESR Idx"]
```

- `planSummary: "COLLSCAN"` = missing index.
- `hasSortStage: true` = sort not backed by index.
- `setQuerySettings` (8.0) persists across restarts & primaries!

### 6. Group Slow Queries by Query Shape ($group on queryHash)

**Find Which Query Template Eats Most Total Database Time:**

```javascript
db.system.profile.aggregate([
  { $group: { _id: "$queryHash", count: { $sum: 1 }, totalMs: { $sum: "$millis" }, maxDocs: {
$max: "$docsExamined" }, sample: { $first: "$planSummary" } } },
  { $sort: { totalMs: -1 } }, { $limit: 5 }
]);
```

### 7. Live Ops & Kills

**Kill Runaway Queries Now:**

```javascript
db.currentOp({
  secs_running: { $gt: 10 }
});
db.killOp(opid);
```

### 8. Capped Collection Note

> [!NOTE]
> **Buffer Size:** `system.profile` defaults to a **1 MiB** capped collection (overwrites oldest entries quickly). Pass `size: 67108864` (64 MiB) when recreating it for deeper capture!

### 9. Common Mistakes

- ❌ Forgetting to disable level 2 profiling after an incident (adds lock/disk tax to every read!).
- ❌ Setting `slowms` to `0` on production without a low `sampleRate`.

### 10. Key Points

- ✅ Profiling is **per-database**, not cluster-global.
- ✅ Pair `maxTimeMS` in app queries so runaway scans self-abort.
- ✅ Use MongoDB 8.0 `setQuerySettings` (`reject:` `true`) to block rogue scans.

---

## Page 29 — MongoDB Multi-Doc ACID Transactions

*ClientSession lifecycle, Snapshot isolation, transient retries, and 60s lock limits*

> [!TIP]
> Single-document updates are ALREADY atomic - only start a transaction when spanning multiple docs!

### 1. Callback API: session.withTransaction() (Recommended)

**Node.js Driver Auto-Retry Transaction Pattern:**

```javascript
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await accounts.updateOne({ _id: "A" }, { $inc: { bal: -100 } }, { session });
    await accounts.updateOne({ _id: "B" }, { $inc: { bal:  100 } }, { session });
  }, { readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } });
} finally { await session.endSession(); }
```

### 2. Transaction Flow

```mermaid
flowchart LR
    N0["startSession"] --> N1["withTransaction"]
    N1 --> N2["Commit/Retry"]
```

- `withTransaction` auto-retries `TransientTransactionError` and `UnknownTransactionCommitResult`.
- Requires Replica Set or Sharded Cluster (not standalone).

### 3. Critical Operational Limits

- **60-Second Lifetime**: `transactionLifetimeLimitSeconds` aborts TXs running >60s.
- **Write Conflicts**: Concurrent writes to the same doc fail fast with `WriteConflict` (no blocking wait); retry via `withTransaction`.
- **Cache Pressure**: Long open TXs pin WiredTiger eviction history.

### 4. Single-Document Atomicity vs Multi-Document TX

| Dimension | Single-Doc Atomic Op | Multi-Doc Transaction |
|---|---|---|
| ACID Scope | All subdocs & arrays in 1 doc | Multiple docs, collections, shards |
| Latency / Overhead | Zero extra round trips | Session start + commit oplog coord |
| Lock Contention | Microsecond doc intent lock | Holds snapshot + write locks across ops |
| Best Schema Strategy | Embed related items (default) | Financial transfers / inventory splits |

### 5. PyMongo with_transaction & Distributed Two-Phase Commit

**Python Callback API (Auto-Retries Transient & Commit Errors):**

```javascript
def transfer(sess):
  accts.update_one({"_id": "A"}, {"$inc": {"bal": -50}}, session=sess)
  accts.update_one({"_id": "B"}, {"$inc": {"bal":  50}}, session=sess)
with client.start_session() as sess:
  sess.with_transaction(transfer)
```

### 6. Sharded TX Behavior

- Cross-shard TXs use **Two-Phase Commit (2PC)** via `mongos` coordinator.
- Still limited to **16 MiB** oplog entry per shard? No (4.2+ removes 16MB TX oplog cap via chained entries!).

### 7. Idempotency Inside Callback

> [!NOTE]
> **Retry Safety:** Because `withTransaction()` may re-run your async callback on transient errors, keep the callback **idempotent** (no external HTTP/ email calls inside it!).

### 8. Common Mistakes

- ❌ Forgetting to pass `{ session }` into EVERY `find`/ `updateOne`/`insertOne` inside the callback!
- ❌ Doing slow external API calls inside a transaction (hits 60s timeout & pins WiredTiger cache).

### 9. Key Points

- ✅ Always wrap `await session.endSession()` in `finally`.
- ✅ Pre-create collections before heavy TX traffic.
- ✅ Keep multi-doc TXs touching <1,000 docs under 1s.

---

## Page 30 — MongoDB Write & Read Concerns

*Durability acknowledgments (w, j), isolation levels, and causal session consistency*

> [!TIP]
> Pair writeConcern w: 'majority' with readConcern 'majority' so reads never observe rolled-back writes!

### 1. Write Concern Options

| Setting | Acknowledges When... |
|---|---|
| `w: 0` | Unacknowledged (fire & forget) |
| `w: 1` | Primary writes to RAM (can roll back!) |
| `w: "majority"` | Majority of voting nodes persist |
| `j: true` | On-disk WiredTiger journal fsynced |
| `wtimeoutMS` | Max ms to wait before error |

### 2. Read Concern Isolation Levels

| Level | Guarantee | Trade-Off / Use Case |
|---|---|---|
| `local` | Node's latest data (default single read) | Fastest, but can return uncommitted data if primary rolls back |
| `available` | Fastest on sharded clusters | May return orphan docs during chunk migration |
| `majority` | Committed by replica majority | Never rolls back; essential for financial/ledger reads |
| `snapshot` | Point-in-time consistent across shards | Used inside multi-doc transactions (`withTransaction`) |
| `linearizable` | Real-time latest majority-committed value | Primary only; verifies majority leadership on every read (slowest) |

### 3. Read-Your-Own-Writes with Causal Consistency

**Guarantee Causal Order Even Across Primary & Secondaries:**

```javascript
const session = client.startSession({ causalConsistency: true });
await orders.insertOne({ _id: 901, status: "paid" }, { session, writeConcern: { w: "majority" } });
// Even if read hits a secondary, driver sends afterClusterTime token:
const doc = await orders.findOne({ _id: 901 }, { session, readConcern: { level: "majority" } });
```

### 4. Majority Write Flow

```mermaid
flowchart LR
    N0["Primary WAL"] --> N1["Replicate"]
    N1 --> N2["Majority Ack"]
```

With `w: "majority"` + `j: true` (`writeConcernMajorityJournalDefault: true`), ack waits for journal flush on majority nodes.

### 5. Cluster-Wide Default Write/Read Concern & Retryable Writes

**Set Cluster Defaults & Understand Automatic Retry Safety:**

```javascript
// Inspect or update cluster-wide defaults on Primary:
db.adminCommand({ setDefaultRWConcern: 1, defaultWriteConcern: { w: "majority", wtimeout: 5000 },
  defaultReadConcern: { level: "majority" } });
// Retryable writes (retryWrites=true) attach txnNumber so driver retries never duplicate!
```

### 6. Custom Write Tags

Define `settings.getLastErrorModes` in `rs.conf()` (e.g. `multiDC: { dc: 2 }`) to require cross-datacenter durability per write!

### 7. Default Write Concern

> [!NOTE]
> **5.0+ / 8.x Default:** Modern MongoDB replica sets default to `{ w: "majority" }` automatically (except 3-node PSA sets with an arbiter!).

### 8. Common Mistakes

- ❌ Using `w: 1` for critical payments and losing acknowledged writes during sudden failover.
- ❌ Using `readConcern: "linearizable"` on secondaries or without `w: "majority"` writes.

### 9. Key Points

- ✅ `w: "majority"` + `readConcern: "majority"` = durable consistency.
- ✅ Timeout (`wtimeoutMS`) only reports timeout - write may still finish!
- ✅ Causal sessions give read-your-writes across replicas.

---

## Page 31 — MongoDB Replica Sets & Failover

*Primary-Secondary replication, Raft-like heartbeat elections, and PSS vs PSA topologies*

> [!TIP]
> Always deploy an ODD number of voting members (3 or 5) and prefer PSS over PSA for majority writes!

### 1. Member Roles & Topologies (PSS vs PSA)

| Member Type | Stores Data? | Votes? | Best Used For |
|---|---|---|---|
| Primary | Yes | Yes | Receives ALL writes; default read target |
| Secondary | Yes | Yes (up to 7) | HA failover, isolated analytics reads |
| Hidden / Delayed | Yes (lagged) | Optional (0/1) | Reporting or guarding accidental `drop()` |
| Arbiter (PSA) | NO | Yes (1 vote) | Tie-breaker ONLY - risky for `w: majority`! |

Max **50** members total in a Replica Set, with at most **7** voting members.

### 2. Replica Admin Commands

**Inspect & Step Down Safely:**

```javascript
// Check node health & lag:
rs.status();
rs.conf();
// Graceful maintenance stepdown:
rs.stepDown(60);
// View node role & limits:
db.hello();
```

### 3. Initializing a Replica Set & Configuring Priority / Hidden Nodes

**rs.initiate() + Regional Priority & Delayed Backup Secondary:**

```javascript
rs.initiate({ _id: "rs0", members: [
  { _id: 0, host: "db1:27017", priority: 2 },   // preferred primary DC
  { _id: 1, host: "db2:27017", priority: 1 },
  { _id: 2, host: "db3:27017", priority: 0, hidden: true, secondaryDelaySecs: 3600 }
] });
```

### 4. Election Quorum Math

| Voting Nodes | Majority Needed | Fault Tolerance |
|---|---|---|
| `3` | `2` | Tolerates `1` node down |
| `5` | `3` | Tolerates `2` nodes down |
| `7` | `4` | Tolerates `3` nodes down |

### 5. Why PSS Beats PSA

> [!WARNING]
> **PSA Danger:** In a 3-node PSA (1 Primary, 1 Secondary, 1 Arbiter), losing just 1 Secondary makes `w: "majority"` writes stall/block AND increases rollback risk!

### 6. Common Mistakes

- ❌ Deploying an even number of voting nodes (2 or 4) - losing 1 node can break majority quorum!
- ❌ Running a single standalone `mongod` in production (no HA, no Transactions, no Change Streams).

### 7. Key Points

- ✅ 3-node PSS tolerates 1 node loss with full `w:` `"majority"`.
- ✅ Use `priority: 2` on preferred primary regions.
- ✅ Hidden nodes (`hidden: true, priority: 0`) never become Primary.

---

## Page 32 — MongoDB Oplog & Read Preferences

*Idempotent local.oplog.rs replication log, lag monitoring, and readPreference routing*

> [!TIP]
> Set oplogMinRetentionHours to outlast maintenance windows so lagging secondaries do not go stale!

### 1. Inside local.oplog.rs (Idempotent Operations)

- **Special Capped Collection**: `local.oplog.rs` records every write on Primary in logical order.
- **Idempotent Format**: Applying the same oplog entry multiple times yields the identical final state (e.g. `updateMany` expands into 1 entry per modified doc!).

**Inspect Recent Oplog Entries & Lag:**

```javascript
use local;
db.oplog.rs.find({}, { ts: 1, op: 1, ns: 1, o: 1 }).sort({ $natural: -1 }).limit(2);
rs.printSecondaryReplicationInfo();   // shows seconds behind Primary
```

### 2. Read Preference Modes

| Mode | Routes Reads To... |
|---|---|
| `primary` (def) | Primary only (strongest freshness) |
| `primaryPreferred` | Primary; Secondary if unavailable |
| `secondary` | Secondaries only (analytics/BI) |
| `secondaryPreferred` | Secondaries; Primary fallback |
| `nearest` | Lowest network latency node |

### 3. Staleness Protection

**Reject Stale Secondaries (>90s):**

```javascript
db.orders.find({ org: "acme" })
  .readPref("secondaryPreferred", [], {
    maxStalenessSeconds: 90
  });
```

Minimum allowed `maxStalenessSeconds` is **90s** (must be >= 90 and > heartbeat).

### 4. Workload Isolation with Replica Set Tag Sets

**Pin Heavy BI Aggregations to Dedicated Analytics Secondary:**

```javascript
// Route reporting traffic strictly to tagged nodes (never touch OLTP Primary!):
db.sales.aggregate([...], {
  readPreference: "secondary",
  readPreferenceTags: [ { workload: "analytics" }, {} ]  // {} = fallback
});
```

### 5. Oplog Window Sizing, Flow Control & Hedge Reads

**Check Oplog Window Hours & Resize Online Without Restart:**

```javascript
rs.printReplicationInfo();   // prints configured oplog size & hours of history
db.adminCommand({ replSetResizeOplog: 1, size: 16384, minRetentionHours: 24 });
```

If `local.oplog.rs` fills faster than 24h during bulk backfills, increase `minRetentionHours` so secondaries never fall off the oplog.

### 6. Oplog Op Codes

| `op` | Operation |
|---|---|
| `i` / `u` / `d` | Insert / Update / Delete |
| `c` | DDL command (`create`, `drop`) |
| `n` | No-op heartbeat / barrier |

### 7. Read-Scaling Myth

> [!NOTE]
> **Scaling Truth:** Every Secondary still replays **100% of writes**! Reading from secondaries isolates BI queries, but to scale write/cache capacity horizontally, you need **Sharding**.

### 8. Common Mistakes

- ❌ Using `secondaryPreferred` for OLTP app reads expecting immediate read-your-own-writes without causal sessions.
- ❌ Tiny oplog window causing crashed secondaries to require an expensive full initial sync.

### 9. Key Points

- ✅ Resize oplog online with `replSetResizeOplog`.
- ✅ Set `storage.oplogMinRetentionHours` (e.g. `24`) for safe ops.
- ✅ Use tag sets + hidden nodes to isolate heavy reports.

---

## Page 33 — MongoDB Sharding & Shard Keys

*Horizontal partitioning across mongos routers, config servers, and shard replica sets*

> [!TIP]
> Pick a shard key with high cardinality, even write spread, and strong alignment with hot queries!

### 1. Ranged vs Hashed Sharding Strategies

| Strategy | How Chunks Split | Write Spread | Best For |
|---|---|---|---|
| Ranged `{ tenantId: 1,` `_id: 1 }` | Contiguous key ranges | Depends on key prefix | Targeted tenant queries + range scans |
| Hashed `{ _id: "hashed"` `}` | MD5-like 64-bit hash buckets | Uniform even on monotonic keys! | Write-heavy logs / monotonic `ObjectId` |
| Compound Hashed | `{ tenantId: 1, _id:` `"hashed" }` | Even within large tenants | Multi-tenant SaaS w/ huge single tenants |

### 2. Shard Key Checklist

- **High Cardinality**: Many distinct values (never boolean or `country` alone!).
- **Low Frequency**: No single value holds >1% of data (avoids jumbo chunks).
- **Non-Monotonic**: Avoid raw `Date` or `ObjectId` in ranged keys (causes single-shard insert hotspot!).

### 3. Sharding, Resharding & MongoDB 8.0 Unsharding Commands

**Shard, Online Reshard, or Unshard / Move Unsharded Collection (8.0):**

```javascript
// 1) Shard a collection with a compound key:
sh.shardCollection("shop.orders", { tenantId: 1, _id: 1 });
// 2) Change shard key online (zero downtime) or unshard back to 1 shard (8.0+):
db.adminCommand({ reshardCollection: "shop.orders", key: { orgId: 1, _id: "hashed" } });
db.adminCommand({ unshardCollection: "shop.small_lookup" });
```

### 4. When to Actually Shard?

- Working set outgrows largest single-node RAM (~512 GB+).
- Single-Primary write IOPS hits NVMe limits.
- Data residency requires geo-zoning across regions.

### 5. MongoDB 8.0 Resharding

> [!NOTE]
> **8.0 Flexibility:** MongoDB 8.0 lets you **unshard** (`unshardCollection`) or **move** unsharded collections (`moveCollection`) between shards online without downtime!

### 6. Common Mistakes

- ❌ Sharding small <200 GB collections prematurely (vertical scaling + indexes are far simpler!).
- ❌ Picking `{ createdAt: 1 }` ranged shard key -> 100% of new inserts hit the rightmost shard!

### 7. Key Points

- ✅ Enable via `sh.shardCollection("db.col", { key:` `1 })`.
- ✅ Shard key index MUST exist before sharding (or auto-created).
- ✅ Compound shard keys balance tenant locality + write spread.

---

## Page 34 — MongoDB Chunks & Query Routing

*128 MiB range chunks, background balancer migrations, and targeted vs scatter-gather*

> [!TIP]
> Include your shard key in read and update predicates to hit 1 shard instead of scattering across all!

### 1. Routing & Chunk States

```mermaid
flowchart TB
    L0["Filter has Shard Key -> Targeted (1 Shard)"]
    L0 --> L1["Missing Shard Key -> Scatter-Gather (All)"]
    L1 --> L2["All Shards Reply -> mongos Merge Sort"]
    L2 --> L3["Single Key > 128 MB -> Jumbo Chunk Alert"]
```

### 2. Chunks, Auto-Merger & Zone Sharding

- **128 MiB Ranges** (default since 6.0): Metadata splits & migrates ranges transparently across shards.
- **Balancer**: Background thread balances **data size** across shards; configure `activeWindow` to migrate only off-peak.
- **Zone Sharding**: Tag shard ranges to regions (`sh.updateZoneKeyRange`) for EU/US data residency compliance!

**Inspect Cluster Balance & Balancer Window:**

```javascript
sh.status();   // shows databases, shard key, chunk distribution & balancer state
use config; db.settings.updateOne({ _id: "balancer" }, { $set: { activeWindow: { start: "01:00",
stop: "05:00" } } }, { upsert: true });
```

### 3. Targeted vs Scatter-Gather in Practice

**Assume Shard Key is { tenantId: 1, orderId: 1 }:**

```javascript
// TARGETED (mongos hits ONLY the shard owning tenantId: 't42'):
db.orders.find({ tenantId: "t42", status: "open" });
// SCATTER-GATHER (mongos queries EVERY shard and merges results!):
db.orders.find({ orderId: "ORD-991" });   // missing tenantId prefix!
```

### 4. Unique Indexes on Shards

MongoDB enforces uniqueness locally per shard, so **every unique index MUST contain the full shard** **key** as a prefix (except `_id`, which is only unique within each shard unless `_id` is the shard key!).

### 5. Zone Sharding Configuration & Checking Routing in explain()

**Pin EU Tenants to EU Shards + Confirm Single-Shard Execution:**

```javascript
sh.addShardToZone("shardEU", "EU");
sh.updateZoneKeyRange("shop.users", { region: "EU", _id: MinKey }, { region: "EU", _id: MaxKey },
"EU");
// In explain(), 'winningPlan.shards' array length == 1 confirms targeted routing!
```

### 6. Sharded Aggregation Pushdown

- `$match`, `$sort`, `$group` partial pre-aggregation runs parallel on shards.
- `mongos` merges partial results (or runs final `$group`/`$lookup` on primary shard).

### 7. Orphan Cleanup Note

> [!NOTE]
> **Consistency Tip:** During chunk migration, `readConcern: "local"` or `available` can briefly read orphan docs unless using `"majority"` (which filters via `shardVersion`)!

### 8. Common Mistakes

- ❌ Using `hashed` shard key when your main queries run `$gte`/`$lte` ranges on that field (forces scatter-gather!).
- ❌ Running `updateOne` without the shard key (rejected unless targeting `_id` on single shard).

### 9. Key Points

- ✅ Check `explain()` for `shards` count to verify targeted routing.
- ✅ Use `sh.setBalancerState(false)` before heavy maintenance.
- ✅ Zone sharding keeps regional PII in local datacenters.

---

## Page 35 — MongoDB Change Streams (watch)

*Real-time reactive oplog event streams with pipeline filters, resume tokens & pre-images*

> [!TIP]
> Always checkpoint the event _id resumeToken so workers resume cleanly after restarts without gaps!

### 1. Watching & Filtering Collection Events

**React to Inserts & Paid Updates in Real Time:**

```javascript
const stream = db.orders.watch([
  { $match: { operationType: { $in: ["insert", "update"] },
              "fullDocument.status": "paid" } }
], { fullDocument: "updateLookup" });
for await (const evt of stream) {
  await handlePaidOrder(evt.fullDocument);
  await saveToken(evt._id);   // persist resumeToken!
}
```

### 2. Event Pipeline

```mermaid
flowchart LR
    N0["Majority Write"] --> N1["Oplog"]
    N1 --> N2["Filter + Emit"]
```

- Streams ONLY **majority-committed** changes (zero phantom rollbacks!).
- Watch a collection, entire DB (`db.watch()`), or whole cluster (`client.watch()`).

### 3. Pre- & Post-Images (6.0+/8.x)

**Enable Before/After Snapshots:**

```javascript
db.runCommand({
  collMod: "orders",
  changeStreamPreAndPostImages: {
    enabled: true
  }
});
```

Pass `fullDocumentBeforeChange: "whenAvailable"` to audit old values on updates/deletes!

### 4. Change Event Document Structure

| Field | Meaning |
|---|---|
| `_id` | Opaque resume token (`{ _data: ... }`); pass to `resumeAfter` |
| `operationType` | `insert`, `update`, `replace`, `delete`, `invalidate` |
| `ns` / `documentKey` | `{ db, coll }` and `{ _id }` (plus shard key if sharded) |
| `fullDocument` | Present on `insert`/`replace`, or `update` with `updateLookup` / `whenAvailable` |
| `updateDescription` | `updatedFields`, `removedFields`, `truncatedArrays` on updates |

### 5. Resuming Safely & Handling Invalidate / DDL Events

**Resume from Saved Token or Specific Timestamp After Outage:**

```javascript
const token = await loadLastToken();
const opts = token ? { resumeAfter: token } : { startAtOperationTime: Timestamp(nowSec, 1) };
// Tip: Use startAfter instead of resumeAfter to resume past an 'invalidate' event!
```

### 6. Outbox & CDC Use Cases

- Invalidate Redis caches on doc updates.
- Publish Kafka events via Transactional Outbox.
- Sync audit trails with pre/post images.

### 7. updateLookup Caveat

> [!NOTE]
> **Race Note:** `fullDocument: "updateLookup"` queries current doc state (may include later writes); enable `changeStreamPreAndPostImages` for exact point-in-time `fullDocument: "required"`!

### 8. Common Mistakes

- ❌ Trying `watch()` on a standalone `mongod` (requires Replica Set or Sharded Cluster!).
- ❌ Letting the oplog roll past an old `resumeToken` -> triggers `ChangeStreamHistoryLost`.

### 9. Key Points

- ✅ Resumable via `resumeAfter`, `startAfter`, or `startAtOperationTime`.
- ✅ Filter early with `$match` inside `.watch([...])` to cut wire traffic.
- ✅ Handle `invalidate` events on `drop()` / `renameCollection()`.

---

## Page 36 — MongoDB Time-Series & Capped Colls

*Columnar compressed buckets for IoT/metrics vs fixed-size FIFO circular buffers*

> [!TIP]
> Use Time-Series collections for telemetry & metrics - columnar buckets compress disk usage up to 10x!

### 1. Creating & Configuring a Time-Series Collection

**Sensors Metrics with Columnar Buckets + Auto 30-Day Expiry:**

```javascript
db.createCollection("cpu_metrics", {
  timeseries: {
    timeField: "ts",
    metaField: "host",       // static metadata grouped per bucket
    granularity: "minutes"   // or bucketMaxSpanSeconds / bucketRoundingSeconds
  },
  expireAfterSeconds: 2592000
});
```

### 2. Columnar Bucketing

```mermaid
flowchart LR
    N0["Events"] --> N1["Meta Bucket"]
    N1 --> N2["Zstd Column"]
```

- MongoDB 8.0 packs sequential readings per `metaField` into columnar Zstd buckets internally.
- Drastically cuts index size (1 index entry per bucket, not per event!).

### 3. Capped Collections (FIFO)

**Fixed Circular Buffer:**

```javascript
db.createCollection("audit_ring", {
  capped: true,
  size: 10485760,   // 10 MiB max
  max: 50000        // optional doc cap
});
```

Auto-overwrites oldest docs in insertion order (`$natural: 1`) without needing deletes!

### 4. Time-Series vs Capped Collections

| Feature | Time-Series Collection | Capped Collection |
|---|---|---|
| Storage Layout | Compressed columnar buckets | Fixed circular byte ring |
| Eviction Policy | Time-based TTL (`expireAfterSeconds`) | FIFO size (`size`) or count (`max`) |
| Deletes / Updates | Supported on `metaField`/`timeField` | No `deleteOne`; updates cannot grow doc |
| Secondary Indexes | Auto index on `{ metaField, timeField }` + custom | Allowed, but slow down FIFO inserts |
| Best For | IoT, stock ticks, observability, billing | Tiny local ring buffers, `system.profile` |

### 5. Inserting & Aggregating Time-Series Data Efficiently

**Batch Inserts + Fast Downsampling with $dateTrunc:**

```javascript
db.cpu_metrics.insertMany([
  { ts: ISODate("2026-04-01T10:00:00Z"), host: { id: "n1", az: "us-e" }, cpu: 42.1 },
  { ts: ISODate("2026-04-01T10:01:00Z"), host: { id: "n1", az: "us-e" }, cpu: 44.8 }
], { ordered: false });
// Downsample per 5m bucket:
db.cpu_metrics.aggregate([{ $group: { _id: { h: "$host.id", t: { $dateTrunc: { date: "$ts", unit:
"minute", binSize: 5 } } }, avgCpu: { $avg: "$cpu" } } }]);
```

### 6. Granularity Presets

| Preset | Bucket Span |
|---|---|
| `seconds` | 1 hour max span |
| `minutes` | 24 hours max span |
| `hours` | 30 days max span |

### 7. metaField Best Practice

> [!NOTE]
> **Bucket Tightness:** Keep `metaField` as a small object of rarely changing tags (`{ sensorId,` `region }`). High-churn measurements belong at top level, NOT inside `metaField`!

### 8. Common Mistakes

- ❌ Using Capped collections for general queues or logs instead of TTL + normal/Time-Series collections (TTL is more flexible & shardable!).
- ❌ Putting random/unique timestamps inside `metaField` (destroys bucketing!).

### 9. Key Points

- ✅ Query Time-Series normally via `find()` and `$setWindowFields`.
- ✅ Insert batches sorted by `metaField` + `timeField` for max speed.
- ✅ Capped collections cannot be sharded.

---

## Page 37 — MongoDB Security & Encryption

*SCRAM-SHA-256 auth, least-privilege RBAC, TLS in transit, and 8.0 Queryable Encryption*

> [!TIP]
> Never expose MongoDB on 0.0.0.0 without auth + TLS - enable RBAC, network allowlists, and encryption!

### 1. Least-Privilege RBAC User

**Create Scoped Service User:**

```javascript
use admin;
db.createUser({
  user: "svc_orders",
  pwd: passwordPrompt(),
  roles: [{
    role: "readWrite",
    db: "shop"
  }]
});
```

### 2. Network & TLS Hardening

- `security.authorization: enabled`: Mandatory in `mongod.conf`.
- `net.tls.mode: requireTLS`: Encrypts wire traffic (blocks plaintext).
- `net.bindIp`: Bind only `127.0.0.1` or private subnet interface.
- **Cluster Auth**: Use `keyFile` or X.509 for internal replica/shard links.

### 3. Queryable Encryption (8.0)

- Driver encrypts sensitive fields (`ssn`, `salary`) **before** leaving app memory.
- Server stores ciphertext only - zero plaintext in RAM, logs, or backups!
- **MongoDB 8.0 New**: Supports **range queries** (`$gt`, `$lt`) plus `equality` on encrypted fields!

### 4. Queryable Encryption 8.0 EncryptedFields Map & Built-In Roles

**Declare Equality + Range Encrypted Fields (MongoDB 8.0):**

```javascript
encryptedFieldsMap: { "hr.employees": { fields: [
  { path: "taxId", bsonType: "string", queries: { queryType: "equality" } },
  { path: "salary", bsonType: "int", queries: { queryType: "range", min: 0, max: 500000 } }
] } }
```

### 5. Built-In RBAC Roles

| Role | Scope |
|---|---|
| `read` / `readWrite` | Single DB data ops |
| `dbAdmin` | Indexes, schema, stats |
| `clusterMonitor` | Read-only ops/metrics |
| `userAdminAnyDatabase` | Manage users/roles |

### 6. Disable Server JS Tip

> [!NOTE]
> **Hardening Flag:** Set `security.javascriptEnabled: false` in `mongod.conf` if you do not use `$where` or `$function` to shrink your attack surface!

### 7. Common Mistakes

- ❌ Giving every microservice `readWriteAnyDatabase` or `root` instead of scoped per-DB roles.
- ❌ Hardcoding passwords in shell history instead of `passwordPrompt()` or Vault/KMS.

### 8. Key Points

- ✅ SCRAM-SHA-256 is default over legacy SCRAM-SHA-1.
- ✅ Queryable Encryption pairs with AWS/GCP/ Azure KMS.
- ✅ Enable Audit Logging on Enterprise/Atlas for compliance.

---

## Page 38 — MongoDB Backups & PITR Recovery

*Logical BSON archives with --oplog, filesystem snapshots, and Point-in-Time Recovery*

> [!TIP]
> For clusters >100 GB, prefer storage snapshots + oplog PITR - mongodump scans every doc and evicts cache!

### 1. Logical Backups: mongodump & mongorestore

**Terminal — Consistent Replica Set Dump + Point-in-Time Restore:**

```bash
$ mongodump --uri="mongodb://host1,host2/shop?replicaSet=rs0" \
  --readPreference=secondary --oplog --gzip --archive=shop_20260401.gz
$ mongorestore --gzip --archive=shop_20260401.gz --oplogReplay --drop
```

`--oplog` captures concurrent writes during the dump so `--oplogReplay` restores a **transactionally consistent** **snapshot**.

### 2. PITR Recovery Flow

```mermaid
flowchart LR
    N0["Base Snapshot"] --> N1["+ Oplog Tail"]
    N1 --> N2["Restore to T"]
```

- `--oplogLimit <ts>:<inc>` stops replay right BEFORE an accidental `drop()`!
- `--nsInclude="shop.*"` restores specific collections.

### 3. Backup Methods Compared

| Method | Speed & Size Limit | WiredTiger Impact | Sharded PITR? |
|---|---|---|---|
| `mongodump` / `restore` | Slow (BSON scan + index rebuild) | High (evicts hot cache) | No cluster-wide TX sync |
| LVM / EBS Volume Snapshot | Fast (block copy-on-write) | Minimal (must lock/sync journal) | Only if balancing paused |
| Atlas Continuous Backup | Instant cloud snapshots + oplog | Zero impact on Primary | Yes! Cluster-consistent PITR |

### 4. Restore Drill Checklist

1. Automate **monthly test restores** into an isolated staging cluster.
2. Verify document counts, indexes, and application smoke tests.
3. Measure exact **RTO** (restore duration) vs SLA.

### 5. Selective PITR & Data Export Tools (mongoexport / bsondump)

**Terminal — Targeted Namespace Restore & JSON/CSV Export:**

```bash
$ mongorestore --gzip --archive=full.gz --oplogReplay --oplogLimit=1775000000:1 --
nsInclude="shop.orders"
$ mongoexport --db=shop --collection=orders --type=csv --fields=_id,total,status --out=orders.csv
$ bsondump --pretty dump/shop/orders.bson | head -n 20
```

Note: `mongoexport` outputs JSON/CSV (loses BSON types like `Decimal128` unless EJSON); always use `mongodump` for backups!

### 6. Restore Speed Flags

- `--numInsertionWorkersPerCollection=4`: Parallelize restore writes.
- `--bypassDocumentValidation`: Skip slow checks during emergency restore.
- `--dryRun`: Validate flags & namespace filters safely.

### 7. Secondary Read Dump Tip

> [!NOTE]
> **Zero-Contention Dump:** Point `mongodump` at a **hidden secondary** or `--readPreference=secondary` so full scans do not thrash your Primary's WiredTiger cache!

### 8. Common Mistakes

- ❌ Taking raw `cp -r /data/db` on a live `mongod` without quiescing or filesystem snapshots (corrupt files!).
- ❌ Treating backups as valid without ever running a real restore drill.

### 9. Key Points

- ✅ `--archive=... --gzip` streams one compressed file cleanly.
- ✅ Keep `mongodump` secondary dumps off the Primary.
- ✅ Replica sets give HA, NOT backup against accidental deletes!

---

## Page 39 — MongoDB Official Drivers & ODMs

*Singleton MongoClient connection pools, Native Node vs Mongoose ODM, and PyMongo*

> [!TIP]
> Create ONE singleton MongoClient per process - opening a new connection per HTTP request kills throughput!

### 1. Native Node.js Driver

**Fast Direct BSON API:**

```javascript
const client = new MongoClient(uri,
  { maxPoolSize: 50 }
);
const col = client.db("shop")
  .collection("orders");
const doc = await col.findOne(
  { _id: id }
);
```

### 2. Mongoose ODM (Node)

**App Schemas, Hooks & .lean():**

```javascript
const OrderSchema = new Schema({
  sku: { type: String, required: true },
  qty: { type: Number, min: 1 }
});
const rows = await Order
  .find({ sku: "A1" })
  .lean();   // skip hydration!
```

### 3. PyMongo (Python 3)

**Sync (or Async PyMongo):**

```javascript
client = MongoClient(
  uri, maxPoolSize=50
)
col = client.shop.orders
doc = col.find_one(
  {"sku": "A1"}
)
for r in col.find().limit(10):
  print(r["_id"])
```

### 4. Driver & ODM Trade-Off Comparison

| Option | Schema Layer | Memory / CPU | When to Choose |
|---|---|---|---|
| Native Node Driver | None (use `$jsonSchema` / Zod) | Lowest overhead; raw JS objects | High-QPS APIs, dynamic schemas, full 8.0 features day-1 |
| Mongoose ODM | Rich JS schemas, hooks, virtuals | Higher (hydrates Document classes) | Express/NestJS apps wanting app-level model validation |
| PyMongo / Async | Python dicts (pair w/ Pydantic) | Fast C-extension BSON codec | Data engineering, ML/RAG pipelines, FastAPI backends |

### 5. Connection Pool Tuning

- `maxPoolSize` (def `100`): Cap per worker to prevent connection storms.
- `minPoolSize`: Warm sockets for spiky traffic.
- `serverSelectionTimeoutMS`: Fail fast (e.g. `5000` vs 30s default).
- Always close cursors (`try/finally` or `for await`).

### 6. Serverless / Lambda Singleton Caching & Stable API Version

**Reuse Warm Client Across Invocations + Pin ServerApi v1:**

```javascript
let cachedClient = globalThis.__mongoClient;
export async function getDb() {
  if (!cachedClient) {
    cachedClient = new MongoClient(process.env.MONGO_URI, { maxPoolSize: 10, serverApi: { version:
"1" } });
    globalThis.__mongoClient = await cachedClient.connect();
  }
  return cachedClient.db("shop");
}
```

### 7. TypeScript & Codec Tip

**Typed Collection<T> (Node):**

```javascript
interface Order { sku: string; }
const col = db.collection<Order>(
  "orders"
);
```

### 8. Mongoose .lean() Boost

> [!NOTE]
> **5x Faster Reads:** Calling `.lean()` on read-only Mongoose queries returns plain JSON objects instead of heavy Mongoose Document instances (skips change-tracking overhead!).

### 9. Common Mistakes

- ❌ Calling `new MongoClient(uri).connect()` inside every serverless or Express route handler.
- ❌ Leaving Mongoose `autoIndex: true` on huge production collections during deploys.

### 10. Key Points

- ✅ `MongoClient` manages pooling, failover & retries automatically.
- ✅ PyMongo 4.9+ ships native AsyncMongoClient alongside Motor.
- ✅ Use `retryReads: true` & `retryWrites: true` (defaults).

---

## Page 40 — MongoDB GridFS vs Object Storage

*Chunking >16 MiB binaries in fs.files & fs.chunks vs offloading blobs to S3 + metadata URLs*

> [!TIP]
> Store large media & PDFs in S3/GCS with CDN caching, keeping only metadata + keys inside MongoDB!

### 1. How GridFS Splits Files > 16 MiB

```mermaid
flowchart LR
    N0["Large File — (e.g. 80 MiB)"] --> N1["GridFSBucket — 255 KiB Chunks"]
    N1 --> N2["fs.files — 1 Metadata Doc"]
    N2 --> N3["fs.chunks — ~320 Binary Docs"]
```

GridFS is a driver convention (not a separate engine) storing metadata in `fs.files` and 255 KiB `BinData` slices in `fs.chunks` indexed by `{ files_id: 1, n: 1 }` for random byte-range reads.

### 2. When GridFS Fits

- Air-gapped / on-prem deployments without S3 object storage.
- Need files backed up & replicated together with DB metadata.
- Seeking byte-ranges inside large payloads without loading entire file into RAM.

### 3. GridFS CLI & Node Stream

**Upload via GridFSBucket:**

```javascript
const bucket = new GridFSBucket(db,
  { bucketName: "assets" }
);
fs.createReadStream("doc.pdf")
  .pipe(bucket.openUploadStream(
    "doc.pdf"
  ));
```

CLI tool: `mongofiles put doc.pdf` / `mongofiles get` `doc.pdf`.

### 4. GridFS vs Cloud Object Storage (S3 / GCS / Azure Blob)

| Factor | GridFS (inside MongoDB) | S3 + MongoDB Metadata Doc |
|---|---|---|
| Storage Cost / GB | Expensive (NVMe DB disks x3 replicas) | Cheap (~10x lower per GB + tiering) |
| CDN / Direct Download | App server must stream bytes out | Pre-signed URLs + CloudFront/CDN offload |
| WiredTiger Cache Tax | Chunk scans compete with hot index RAM | Zero DB cache pollution |
| Max File Size | Virtually unlimited (>16 MiB) | Multi-terabyte objects |

### 5. Recommended S3 + MongoDB Asset Metadata Pattern

**Store Object Key, Checksum & Tags in MongoDB; Stream Bytes Direct from S3:**

```json
{
  _id: ObjectId(), ownerId: 42, fileName: "invoice_april.pdf",
  storage: { provider: "s3", bucket: "app-assets", key: "invoices/2026/inv-42.pdf" },
  bytes: 4829100, sha256: "9f86d081...", uploadedAt: ISODate("2026-04-01T12:00:00Z")
}
```

### 6. GridFS Byte-Range Read

**Stream Slice by Offset:**

```javascript
bucket.openDownloadStream(id, {
  start: 1048576,
  end:   2097152
}).pipe(res);
```

### 7. Small Binary Rule (<100 KB)

> [!NOTE]
> **Embedded BinData:** Tiny icons, thumbnails, or cryptographic blobs (<100 KB) fit cleanly directly inside a document as `BinData` without GridFS or S3 latency!

### 8. Common Mistakes

- ❌ Storing multi-GB video libraries in MongoDB GridFS on expensive NVMe clusters instead of S3.
- ❌ Deleting from `fs.files` manually without deleting `fs.chunks` (leaves orphan chunks; use `bucket.delete()`!).

### 9. Key Points

- ✅ Store `{ s3Key, bucket, contentType, size }` in MongoDB for media.
- ✅ GridFS chunks default to 255 KiB across `fs.files` + `fs.chunks`.
- ✅ Use `GridFSBucket` streams, never load whole files into Buffers.

---

## Page 41 — MongoDB WiredTiger & Performance

*Working set sizing, 50% RAM cache rule, Zstd compression, and eviction tuning*

> [!TIP]
> Size RAM so active indexes + hot documents fit inside the WiredTiger cache (~50% of host RAM)!

### 1. WiredTiger Memory & Storage Layers

```mermaid
flowchart TB
    L0["WiredTiger Cache: 50% of (RAM - 1 GB) -> Uncompressed Hot Pages + Indexes"]
    L0 --> L1["OS Filesystem Cache: Remaining RAM -> Compressed Snappy / Zstd Disk Blocks"]
    L1 --> L2["Eviction Threads: Target < 80% Full, < 5% Dirty | Stall App Threads at 95%+"]
    L2 --> L3["NVMe SSD Storage: Journal WAL (100ms sync) + Data Checkpoints (60s)"]
```

**Working Set** = size of all active indexes + frequently read/updated documents. When the working set exceeds WiredTiger cache, page faults spike disk IOPS and p99 latency jumps 10x-100x.

### 2. Inspect Cache Health

**Check Cache & Dirty Fill %:**

```javascript
const c = db.serverStatus()
  .wiredTiger.cache;
// Watch these key ratios:
c["bytes currently in the cache"];
c["tracked dirty bytes in the cache"];
c["pages read into cache"];
```

### 3. Compression Algorithms

| Codec | Ratio / CPU Trade-Off |
|---|---|
| `snappy` (def) | Balanced speed & ~2-3x compression |
| `zstd` | Higher compression (~3-5x), slightly more CPU |
| `prefix` (idx) | Compresses leading index key prefixes |

### 4. High-Impact Performance Optimization Checklist

1. **Eliminate** `COLLSCAN` **& In-Memory** `SORT`: Design compound indexes using ESR (`explain('executionStats')`).
2. **Prune Unused Indexes**: Every index consumes WiredTiger RAM and multiplies write amplification (`$indexStats`).
3. **Project Only Needed Fields**: Cuts BSON deserialization CPU, network bandwidth, and enables covered queries.
4. **Batch Bulk Writes**: Replace N sequential single-doc awaits with `bulkWrite()` or `insertMany()`.

### 5. Live Telemetry Commands (mongostat, mongotop & Tickets)

**Terminal — Real-Time Throughput & Hot Collection Diagnostics:**

```bash
$ mongostat --rowcount=5 2     # inserts/queries/dirty%/conn/qr|qw queues every 2s
$ mongotop 5                   # read/write ms spent per namespace every 5s
```

Watch `qr|qw` (queued readers/writers) and WiredTiger concurrency tickets (`db.serverStatus().wiredTiger.concurrentTransactions`): non-zero queues indicate CPU/IOPS saturation.

### 6. MongoDB 8.0 Perf Gains

- Express Path optimization skips planner overhead on simple indexed queries.
- Upgraded TCMalloc reduces memory fragmentation.
- Dynamic batching speeds up concurrent writes.

### 7. Dirty Cache Bottleneck

> [!NOTE]
> **IOPS Alert:** If dirty bytes stay >20% of WiredTiger cache, disk writes cannot keep up with eviction - upgrade SSD IOPS or throttle bulk batch rate!

### 8. Common Mistakes

- ❌ Bumping `cacheSizeGB` to 90% of RAM (starves OS page cache, journal, and aggregation buffers -> OOM kill!).
- ❌ Spawning 5,000 idle app connections (each socket uses ~1 MB thread stack RAM!).

### 9. Key Points

- ✅ Leave WiredTiger cache at default 50% of `(RAM` `- 1 GB)`.
- ✅ Keep `document` sizes compact via Subset/Bucket patterns.
- ✅ Monitor `pages read into cache` vs `requested` hit ratio (>98% ideal).

---

## Page 42 — MongoDB Anti-Patterns & Mastery

*Top 10 production traps to avoid and final readiness checklist across 8.x architecture*

> [!TIP]
> Model around real access patterns, enforce ESR indexes, and verify every hot query with explain()!

### 1. Modeling & Query Mastery

- ✅ Embed 1:1 / 1:Few; reference 1:Squillions.
- ✅ Use `Decimal128` for money & UTC `Date` for time.
- ✅ Wrap multi-field array matches in `$elemMatch`.
- ✅ Use `$set`, `$inc`, `bulkWrite`, `returnDocument:` `'after'`.

### 2. Aggregation & Index Mastery

- ✅ Put `$match` + `$sort` first in pipelines.
- ✅ Prefer `$map`/`$filter` over `$unwind` + re-group.
- ✅ Verify `totalDocsExamined ~= nReturned` via `explain()`.
- ✅ Use partial, TTL, 2dsphere & `$vectorSearch` indexes.

### 3. Scale, HA & Ops Mastery

- ✅ Deploy PSS replica sets + `w: 'majority'` durability.
- ✅ Use `withTransaction()` only across multiple docs.
- ✅ Pick high-cardinality, non-monotonic shard keys.
- ✅ Enforce SCRAM-SHA-256, RBAC, TLS & tested PITR backups.

### 4. Monthly Health Audit

> [!NOTE]
> **Ops Habit:** Review `system.profile`, `$indexStats`, and WiredTiger dirty cache monthly - catch missing indexes and stale schemas before traffic spikes!

### 5. Final Traps to Watch

- ❌ Deploying to prod with `auth` disabled or `0.0.0.0` public exposure.
- ❌ Assuming replica sets replace tested Point-in-Time Recovery backups.

### 6. Production Sign-Off

- ✅ `$jsonSchema` validation tested & active.
- ✅ Working set comfortably inside WiredTiger cache.
- ✅ All hot queries covered by ESR `IXSCAN` plans.

---
