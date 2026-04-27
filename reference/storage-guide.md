# Cloudflare Storage — Decision Guide

## Quick Decision Matrix

| Need | Product | Consistency | Latency | Limit |
|------|---------|-------------|---------|-------|
| Simple key-value (config, sessions, flags) | **KV** | Eventually consistent | Sub-10ms reads | 25MB/value |
| SQL queries, structured data | **D1** | Read replicas, single-writer | P99 8ms reads | 10GB/DB |
| Stateful coordination, WebSockets | **Durable Objects** | Strongly consistent | Single-digit ms | 256MB memory |
| Files, images, videos, blobs | **R2** | Strong consistency | Varies | 5TB/object |
| External Postgres/MySQL from edge | **Hyperdrive** | Depends on DB | Pooled | No storage cap |
| Vector embeddings for search | **Vectorize** | Eventually consistent | ~50ms queries | 5M vectors/index |
| Async background jobs | **Queues** | At-least-once | Seconds | 128KB/message |

**Heuristic**: "Think in networks, not databases." KV for reads, DO for coordination, D1 for queries, R2 for blobs, Hyperdrive when you already have a DB.

---

## KV (Key-Value Store)

**Best for**: Configuration, feature flags, session tokens, cached API responses, edge config.

**Characteristics**:
- Eventually consistent (reads may lag writes by seconds globally)
- Sub-10ms reads from edge (frequently-read keys cached at 500us-10ms)
- Max value: 25MB, max key: 512 bytes
- Write propagation: typically under 60 seconds globally
- Supports metadata per key (up to 1KB)
- Supports expiration (TTL) and expiration TTL on write

**From Workers**:
```typescript
const value = await env.MY_KV.get("key");
const json = await env.MY_KV.get("key", { type: "json" });
await env.MY_KV.put("key", "value", { expirationTtl: 3600 });
await env.MY_KV.delete("key");
const { keys } = await env.MY_KV.list({ prefix: "user:" });
```

**Pricing gotcha**: Every `get()` counts as a billable read — even for non-existent keys (returns `null`). Dashboard and Wrangler operations also count.

**When NOT to use**: Real-time counters, sequences requiring strong consistency, data that must be immediately consistent after writes.

---

## D1 (Serverless SQLite)

**Best for**: Structured relational data, user profiles, content management, read-heavy workloads.

**Production Reality** (from 6-month production report):
- P99 read latency: **8ms** (via edge replicas)
- Write replication lag: ~350ms in practice
- Writes go to single primary (location depends on DB creation region)

**Hard Limits**:

| Limit | Free | Paid |
|-------|------|------|
| Max DB size | 500MB | **10GB** (hard cap) |
| Reads/day | 5M | 50B |
| Writes/day | 100K | 50B |
| Total storage | 5GB | 1TB/account |
| Rows read/query | 1M | Unlimited |
| Rows written/query | 1K | 100K |

**From Workers**:
```typescript
const { results } = await env.MY_DB.prepare("SELECT * FROM users WHERE id = ?")
  .bind(userId)
  .all();

// Batch for performance
const batch = [
  env.MY_DB.prepare("INSERT INTO users (name) VALUES (?)").bind("Alice"),
  env.MY_DB.prepare("INSERT INTO users (name) VALUES (?)").bind("Bob"),
];
await env.MY_DB.batch(batch);
```

**Key gotchas**:
1. **10GB hard cap** — cannot be increased. Design for per-user/per-tenant DB sharding
2. **No external TCP/HTTP endpoint** — can't connect from tools outside CF ecosystem
3. **Wide rows with blobs slow replication** — store blobs in R2, reference by key
4. **Single writes in a loop kill latency** — always batch
5. **D1 service degradation reported** without status page updates — check Discord

**When to use D1**: Read-heavy, data fits per-tenant model (<10GB), already on Workers.
**When NOT**: Write-heavy, need >10GB, need external tooling access, complex joins at scale.

---

## Durable Objects (DO)

**Best for**: Real-time coordination, WebSocket servers, rate limiting, per-entity state, multiplayer.

**Core model**: Single-threaded, globally unique, stateful "mini-servers". Each DO has its own SQLite database (recommended) or KV storage.

**"Rules of Durable Objects"** (official, Dec 2025):
1. **One DO per logical unit** — per chat room, per game session, per document, per user. Never a global singleton.
2. **Workers = stateless routing; DOs = stateful logic**
3. **SQLite-backed with typed RPC** is the recommended approach
4. **In-memory state is NOT preserved** across evictions — always persist to SQLite

**Performance**:
- Soft limit: ~1,000 RPS per individual DO
- Input/output gates prevent data races by default
- **Hibernatable WebSockets** let DOs sleep while maintaining connections (massive cost savings)

**From Workers**:
```typescript
// Get DO stub
const id = env.MY_DO.idFromName("room-123");
const stub = env.MY_DO.get(id);
const response = await stub.fetch(request);
```

**Anti-patterns**:
- Global singleton DO (bottleneck)
- Storing large blobs in DO storage (use R2, reference by key)
- Assuming in-memory state survives eviction

---

## R2 (Object Storage)

**Best for**: Media files, user uploads, backups, any blob/binary data.

**R2 vs S3**:

| Factor | R2 | S3 |
|--------|----|----|
| Egress | **$0** | $0.09/GB |
| Storage | $0.015/GB/mo | $0.023/GB/mo |
| Ecosystem | Limited | Deep (Glue, Athena, etc.) |

100M monthly downloads on image service: R2 saves up to **99% vs S3**.
Exception: 500TB infrequent-access → S3 One Zone wins on storage cost.

**S3-compatible**: Use any S3 SDK with `https://{account_id}.r2.cloudflarestorage.com`

**From Workers (bindings — zero-latency, no auth)**:
```typescript
const object = await env.MY_BUCKET.get("images/photo.jpg");
await env.MY_BUCKET.put("images/photo.jpg", body, {
  httpMetadata: { contentType: "image/jpeg" }
});

// Multipart upload
const upload = await env.MY_BUCKET.createMultipartUpload("big-file.zip");
const part = await upload.uploadPart(1, chunk);
await upload.complete([part]);
```

**Presigned URLs**: PUT works. POST (multipart form) does NOT work with presigned URLs.

---

## Hyperdrive

**Best for**: When you already have Postgres/MySQL and want edge compute via Workers.

**How it works**:
- Connection pools placed globally near your database
- Query caching placed near the user
- Transaction mode: one connection per transaction, returned to pool after

**Usage from Workers**:
```typescript
import { Client } from "pg";

export default {
  async fetch(request, env) {
    // Create a NEW client per request (Hyperdrive manages the pool)
    const client = new Client(env.MY_DB_CONN.connectionString);
    await client.connect();
    const result = await client.query("SELECT * FROM users");
    await client.end();
    return Response.json(result.rows);
  }
};
```

**Key details**:
- Minimum 5 connections per config
- Recommended driver: `pg` >= 8.16.3
- Supports Neon, PlanetScale, AWS RDS, Google Cloud SQL, Azure, etc.

---

## Vectorize

**Best for**: Semantic search, RAG pipelines, recommendation systems.

**From Workers**:
```typescript
// Insert vectors
await env.MY_INDEX.insert([
  { id: "doc-1", values: [0.1, 0.2, ...], metadata: { title: "Hello" } }
]);

// Query
const results = await env.MY_INDEX.query(queryVector, {
  topK: 10,
  filter: { category: "blog" },
  returnValues: true,
  returnMetadata: "all"
});
```

- Integrates natively with Workers AI for embedding generation
- NDJSON format for bulk operations
- Supports metadata filtering on queries

---

## Queues

**Best for**: Async processing, background jobs, fan-out, buffering writes.

**Producer**:
```typescript
await env.MY_QUEUE.send({ type: "email", to: "user@example.com" });
await env.MY_QUEUE.sendBatch([msg1, msg2, msg3]);
```

**Consumer**:
```typescript
export default {
  async queue(batch, env) {
    for (const message of batch.messages) {
      await processMessage(message.body);
      message.ack();
    }
  }
};
```

- `max_batch_size` (default 10), `max_batch_timeout` (default 5s)
- Retry: batch defaults to all-or-nothing. If last message fails, entire batch retried.
- Consumer concurrency auto-scales horizontally
- Dead letter queue support
- Max message size: 128KB
