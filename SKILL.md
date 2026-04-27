---
name: cloudflare
description: Expert-level Cloudflare platform management — Workers, Wrangler, D1, R2, KV, Durable Objects, Queues, Pages, DNS, WAF, Zero Trust, Tunnels, AI Gateway, and cutting-edge features. Use when building, deploying, debugging, or managing anything on Cloudflare.
user_invocable: true
---

# Cloudflare Expert Skill

## Trigger Rules

**Auto-trigger when:**
- Code imports `wrangler`, `@cloudflare/workers-types`, `cloudflare`, `@cloudflare/*`, `hono` (on CF Workers)
- User mentions: Cloudflare, Workers, Wrangler, D1, R2, KV, Durable Objects, Queues, Pages, Tunnels, Zero Trust, AI Gateway, WAF, DNS zones, `cloudflared`, Hyperdrive, Vectorize, Workers AI

**Manual invocation:** `/cloudflare`

---

## Quick Decision Trees

### Which Storage Product?

```
Need simple key-value (config, sessions, feature flags)?
  → KV (eventually consistent, sub-10ms reads globally)

Need SQL queries on structured data (<10GB)?
  → D1 (read-heavy, P99 8ms reads, 350ms write replication)

Need stateful coordination, WebSockets, per-entity state?
  → Durable Objects (strongly consistent, single-threaded, SQLite-backed)

Need file/blob/media storage?
  → R2 (S3-compatible, $0 egress, presigned URLs)

Already have Postgres/MySQL and need edge access?
  → Hyperdrive (connection pooling + query caching near DB)

Need vector embeddings for semantic search?
  → Vectorize (native Workers AI integration)

Need async background processing?
  → Queues (producer/consumer, auto-retry, dead letter)
```

### Which Deployment Pattern?

```
Single Worker, simple deploy?
  → wrangler deploy

Need staging/production separation?
  → wrangler.toml [env.staging] + [env.production]
  → IMPORTANT: All bindings are NON-INHERITABLE — redeclare in each env

Need gradual rollout?
  → wrangler versions upload → wrangler versions deploy <V1>@90% <V2>@10%

Need CI/CD?
  → GitHub Actions + CLOUDFLARE_API_TOKEN secret
  → Or Cloudflare's native Git integration (auto-build on push)

Full-stack framework (SSR)?
  → Remix (best native fit) or Astro on CF Pages
  → Next.js via @opennextjs/cloudflare (some friction with Node.js APIs)
```

### Which AI Integration?

```
Run inference at the edge?
  → Workers AI (env.AI.run(), 50+ models, 10K free Neurons/day)

Need LLM caching, fallback, rate limiting?
  → AI Gateway (free, 350+ models, one-line integration)

Need RAG pipeline?
  → AutoRAG/AI Search (managed: ingest → chunk → embed → retrieve → generate)
  → Or DIY: Workers AI + Vectorize + D1/R2 for data

Need to use external LLMs (OpenAI, Anthropic)?
  → AI Gateway universal endpoint with provider fallback
  → Or env.AI.run() with third-party model names (Agents SDK)
```

### Security & Networking

```
Expose internal service to the internet securely?
  → Cloudflare Tunnel (cloudflared, outbound-only, post-quantum)

Need identity-aware access control?
  → Zero Trust Access (policies, service tokens, mTLS)

Need WAF/rate limiting?
  → Rulesets API (NOT deprecated Firewall Rules API)

Need API protection?
  → API Shield + mTLS client certificates

Need DNS management?
  → Zones API — proxied (orange cloud) vs DNS-only (gray cloud)
```

---

## Core Workflow: New Worker Project

1. **Scaffold**: `npx create-cloudflare@latest my-project`
2. **Configure bindings** in `wrangler.toml` or `wrangler.jsonc` (recommended for new projects)
3. **Generate types**: `wrangler types` → outputs `worker-configuration.d.ts`
4. **Local dev**: `wrangler dev` (local workerd) or `wrangler dev --remote` (real CF resources)
5. **Secrets**: `wrangler secret put API_KEY` (never in [vars])
6. **Deploy**: `wrangler deploy` or `wrangler deploy --env production`
7. **Monitor**: `wrangler tail` for live logs

---

## Critical Rules (Always Apply)

1. **Never store secrets in `[vars]`** — use `wrangler secret put` or `.dev.vars` for local
2. **Bindings are non-inheritable** — every `[env.*]` block must redeclare all bindings
3. **Module-level variables leak across requests** — never use global mutable state
4. **Always `await` or `ctx.waitUntil()`** — floating promises silently drop work
5. **Don't destructure `ctx`** — `ctx.waitUntil()` loses `this` binding when destructured
6. **Use bindings, not REST API, from within Workers** — bindings are zero-latency, no auth needed
7. **Set `compatibility_date` to current date** for new projects — it pins runtime behavior
8. **Add `nodejs_compat` flag** if using any Node.js built-ins
9. **`wrangler deploy` overwrites Dashboard routes** — manage routes in config OR Dashboard, not both
10. **Wrangler v4**: KV/R2 commands default to local — add `--remote` for production data

---

## Reference Files

Load these on-demand when deeper context is needed:

| File | Use When |
|------|----------|
| [api-endpoints.md](./reference/api-endpoints.md) | Working with Cloudflare REST API directly, auth setup, pagination |
| [wrangler-commands.md](./reference/wrangler-commands.md) | Wrangler CLI commands, wrangler.toml config, all binding types |
| [storage-guide.md](./reference/storage-guide.md) | Choosing between KV/D1/DO/R2/Hyperdrive, production limits |
| [ai-stack.md](./reference/ai-stack.md) | Workers AI, Vectorize, AI Gateway, AutoRAG/AI Search |
| [patterns.md](./reference/patterns.md) | Durable Objects, Queues, Email Workers, Browser Rendering, multi-tenant |
| [infrastructure.md](./reference/infrastructure.md) | DNS, WAF, SSL/TLS, Zero Trust, Tunnels, Images, Stream |
| [anti-patterns.md](./reference/anti-patterns.md) | Gotchas, footguns, cost traps, debugging production issues |
| [cutting-edge.md](./reference/cutting-edge.md) | Agents SDK, Containers, Workflows v2, Dynamic Workers (2025-2026) |

---

## Cost Awareness

- **Free tier hard-stops** — app goes down at cap, no overage billing
- **Workers Paid**: $5/month + $0.30/M requests after 10M included
- **CPU time billing** — you don't pay while waiting on I/O; subrequests are free
- **R2**: $0 egress, $0.015/GB/month storage
- **D1**: 5M reads/day free, 100K writes/day free, 5GB storage free
- **KV**: null/404 reads count as billable operations
- **DO SQLite storage**: billing enabled January 2026 (was free in beta)
- **Workers AI**: 10K Neurons/day free; complex models consume fast
- **AI Gateway**: core features are free on all plans
