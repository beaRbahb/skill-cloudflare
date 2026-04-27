# Cloudflare Anti-Patterns, Gotchas & Cost Traps

---

## The Top 10 Workers Footguns

### 1. Module-Level State Leaks (THE #1 Footgun)

Workers reuse V8 isolates across requests. Module-level variables persist between requests.

```typescript
// BAD: Leaks data across requests
let requestCount = 0;
let currentUser = null;

export default {
  async fetch(request, env) {
    requestCount++;           // Shared across requests!
    currentUser = getUser();  // User A sees User B's data!
    return new Response(`Count: ${requestCount}`);
  }
};

// GOOD: Use bindings or request-scoped state
export default {
  async fetch(request, env) {
    const count = parseInt(await env.MY_KV.get("count") || "0");
    const user = getUser(request);  // Derived from request
    return new Response(`Count: ${count}`);
  }
};
```

Also causes: "Cannot perform I/O on behalf of a different request" errors.

### 2. Non-Inheritable Bindings in Environments

```toml
# BAD: staging has NO bindings — they don't inherit!
[vars]
API_HOST = "https://dev.example.com"

[[kv_namespaces]]
binding = "CACHE"
id = "abc123"

[env.staging]
name = "my-worker-staging"
# MISSING: vars and kv_namespaces!

# GOOD: Redeclare everything
[env.staging]
name = "my-worker-staging"

[env.staging.vars]
API_HOST = "https://staging.example.com"

[[env.staging.kv_namespaces]]
binding = "CACHE"
id = "staging-kv-id"
```

Every binding (`vars`, `kv_namespaces`, `r2_buckets`, `d1_databases`, `durable_objects`, `services`, `queues`) must be explicitly redeclared per environment.

### 3. ctx.waitUntil Destructuring

```typescript
// BAD: Throws "Illegal invocation"
export default {
  async fetch(request, env, { waitUntil }) {
    waitUntil(doWork());  // Lost `this` binding!
  }
};

// GOOD: Use ctx directly
export default {
  async fetch(request, env, ctx) {
    ctx.waitUntil(doWork());  // Works
  }
};
```

Also: `waitUntil` has a **30-second time limit** after the response is sent.

### 4. Floating Promises

```typescript
// BAD: KV write silently dropped
export default {
  async fetch(request, env) {
    env.MY_KV.put("key", "value");  // No await, no waitUntil!
    return new Response("OK");
  }
};

// GOOD: Always await or waitUntil
export default {
  async fetch(request, env, ctx) {
    ctx.waitUntil(env.MY_KV.put("key", "value"));
    return new Response("OK");
  }
};
```

Enable `no-floating-promises` ESLint rule.

### 5. Using REST API Instead of Bindings (Within Workers)

```typescript
// BAD: Unnecessary network hop + auth overhead
export default {
  async fetch(request, env) {
    const response = await fetch(
      `https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/storage/kv/namespaces/${NS_ID}/values/key`,
      { headers: { "Authorization": `Bearer ${TOKEN}` } }
    );
    return response;
  }
};

// GOOD: Zero-latency binding
export default {
  async fetch(request, env) {
    const value = await env.MY_KV.get("key");
    return new Response(value);
  }
};
```

Bindings are in-process references — no network hop, no auth needed.

### 6. Vitest + nodejs_compat False Positives

The Cloudflare Vitest pool auto-injects `nodejs_compat`, making tests pass even if your `wrangler.toml` lacks the flag. Code works in tests, fails in production.

**Fix**: Always verify `compatibility_flags = ["nodejs_compat"]` is in your config if you use Node.js built-ins.

### 7. wrangler deploy Overwrites Dashboard Routes

If `routes` is defined in `wrangler.toml`, `wrangler deploy` **replaces** all routes set in the Dashboard.

**Fix**: Manage routes in config OR Dashboard, not both. If using Dashboard only, remove `route`/`routes` from config and set `workers_dev = false`.

### 8. Subrequest Exhaustion

Fan-out patterns can unexpectedly exceed the 1000 subrequest limit (50 on free plan).

```typescript
// BAD: Each item triggers a subrequest
for (const item of items) {
  await fetch(`https://api.example.com/process/${item.id}`);  // 500+ items = crash
}

// GOOD: Batch or use Queues
await env.PROCESS_QUEUE.sendBatch(items.map(i => ({ body: i })));
```

### 9. Timeout Cascades

Slow upstream exhausts wall time budget, preventing healthy upstreams from being called.

```typescript
// BAD: If first fetch takes 28 seconds, second never runs
const a = await fetch("https://slow-api.com/data");
const b = await fetch("https://fast-api.com/data");

// GOOD: Race with timeout
const controller = new AbortController();
setTimeout(() => controller.abort(), 5000);
const a = await fetch("https://slow-api.com/data", { signal: controller.signal })
  .catch(() => null);
```

### 10. No Observability

"Production Workers without observability are a black box."

**Fix**: Enable `[observability] enabled = true` in config. Use `wrangler tail` during development. Set up log drains for production.

---

## D1-Specific Gotchas

| Issue | Impact | Mitigation |
|-------|--------|-----------|
| **10GB hard cap** | Cannot be increased, ever | Design per-user/per-tenant DB sharding |
| **No external TCP endpoint** | BI tools, external apps can't connect | Use REST API or build a proxy Worker |
| **Wide rows with blobs** | Slow replication, bloat | Store blobs in R2, reference by key |
| **Single writes in loops** | Each write = round trip to primary | Batch with `db.batch([...])` |
| **20-30s query times reported** | On 100MB DBs (HN reports) | Optimize queries, add indexes, use `raw` endpoint |
| **Replication beta bugs** | Silent database errors | If errors appear, create new DB and migrate |
| **Service degradation** | Multi-day outages without status page updates | Monitor via Discord, not status page |
| **No MySQL/Postgres import** | Types and SQL syntax incompatible | Export as SQLite, clean up manually |

---

## R2-Specific Gotchas

| Issue | Impact | Mitigation |
|-------|--------|-----------|
| **POST presigned URLs unsupported** | Can't do multipart form uploads with presigned | Use PUT presigned or Worker proxy |
| **Multipart state tracking** | Workers are stateless, can't track upload state | Client tracks uploadId + part ETags |
| **No S3 bucket policies** | Can't replicate S3 IAM-style policies | Use Workers for access control logic |

---

## Cost Traps

### Free Tier Hard-Stops
Unlike AWS (overage billing), Cloudflare's free tier **stops your app** when you hit the cap. No warning, no graceful degradation.

| Service | Free Cap | What Happens |
|---------|----------|-------------|
| Workers | 100K req/day | Requests fail |
| D1 reads | 5M/day | Queries fail |
| D1 writes | 100K/day | Writes fail |
| R2 Class A | 10M ops/month | Operations fail |
| Workers AI | 10K Neurons/day | Inference fails |

### KV Null-Read Billing
Every `KV.get()` call counts as a billable read — even when the key doesn't exist (returns `null`). Dashboard browsing and Wrangler commands also count.

**Mitigation**: Cache KV results in-memory for the request lifetime. Use `list()` to check existence before bulk `get()` calls.

### DO SQLite Storage Billing (Jan 2026)
Durable Object SQLite storage was free during beta. **Billing enabled January 2026.** If you built on it assuming free storage, audit your usage.

### Workers AI Neuron Consumption
10,000 Neurons/day sounds generous but:
- Small model (7B): ~3 Neurons per 1K tokens
- Large model (70B): ~30 Neurons per 1K tokens
- A chatbot doing 100 conversations/day at 70B can burn through the free tier fast

### Surprise Workers Billing
At least one documented case of unexplained charges appearing months after signup with minimal traffic. Set up **usage-based notifications** in the Dashboard immediately.

---

## Memory & CPU Limits

| Limit | Free | Paid |
|-------|------|------|
| Memory | 128MB | 128MB |
| CPU time/request | 10ms | 30s (configurable) |
| Wall time | 30s | 30s (15min for Cron) |
| Subrequests | 50 | 1,000 |
| Script size | 1MB | 10MB (after gzip) |

**Key insight**: Workers bills CPU time, not wall time. You don't pay while waiting on `fetch()`, `KV.get()`, `D1.prepare().all()`, etc. This makes I/O-heavy workloads very cheap.

**128MB memory limit**: Buffer large payloads as streams (`TransformStream` + `pipeTo()`), not in memory. Reading a 100MB file into a string will crash the Worker.

---

## Deployment Gotchas

| Issue | Impact | Fix |
|-------|--------|-----|
| `wrangler secret put` deploys immediately | May surprise CI/CD workflows | Use `wrangler versions secret put` for non-deploying |
| Wildcard dynamic imports (v4) | esbuild bundles all matching files | Review bundle size after v4 upgrade |
| `minify = true` + remote debugging | Debugger can't resolve variable names | Disable minify for `--remote` dev |
| Wrangler v4 KV/R2 default to local | Scripts querying production data break | Add `--remote` flag |
| `wrangler pages publish` removed (v4) | Old CI scripts break | Replace with `wrangler pages deploy` |
