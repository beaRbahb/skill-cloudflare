# skill-cloudflare

A Claude Code skill for expert-level Cloudflare platform management. Gives Claude deep knowledge of Workers, Wrangler v4, D1, R2, KV, Durable Objects, Queues, Pages, DNS, WAF, Zero Trust, Tunnels, AI Gateway, and cutting-edge features like the Agents SDK and Containers.

## What This Is

A drop-in skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that makes Claude an expert Cloudflare developer. Instead of guessing at APIs, hallucinating deprecated patterns, or suggesting wrong adapters, Claude gets access to accurate, structured reference material covering the full Cloudflare platform.

**Auto-triggers** when your code imports `wrangler`, `@cloudflare/workers-types`, `hono` (on CF Workers), or when you mention any Cloudflare product. Also available via `/cloudflare`.

## What's Included

```
SKILL.md                          # Core skill — decision trees, critical rules, workflows
reference/
  wrangler-commands.md            # Wrangler v4 CLI, wrangler.toml config, all binding types
  storage-guide.md                # KV vs D1 vs DO vs R2 vs Hyperdrive vs Vectorize vs Queues
  patterns.md                     # Durable Objects, Queues, Email Workers, Browser Rendering, Platforms
  anti-patterns.md                # Top 10 footguns, cost traps, D1/R2 gotchas, memory limits
  ai-stack.md                     # Workers AI, Vectorize, AI Gateway, AutoRAG
  infrastructure.md               # DNS, WAF/Rulesets API, SSL/TLS, Zero Trust, Tunnels, Images, Stream
  api-endpoints.md                # Cloudflare REST API auth, pagination, zone/account operations
  cutting-edge.md                 # Agents SDK, Containers, Workflows v2, Dynamic Workers (2025-2026)
```

## Quick Decision Trees

The skill includes decision trees for common choices:

- **Which storage product?** — KV, D1, Durable Objects, R2, Hyperdrive, Vectorize, or Queues
- **Which deployment pattern?** — `wrangler deploy`, environments, gradual rollout, CI/CD, or framework SSR
- **Which AI integration?** — Workers AI, AI Gateway, AutoRAG, or external LLMs
- **Which security approach?** — Tunnels, Zero Trust Access, WAF Rulesets, API Shield

## Install

Copy the skill into your Claude Code skills directory:

```bash
# Global (available in all projects)
cp -r . ~/.claude/skills/cloudflare/

# Project-specific
cp -r . .claude/skills/cloudflare/
```

Or clone directly:

```bash
# Global
git clone https://github.com/beaRbahb/skill-cloudflare.git ~/.claude/skills/cloudflare/

# Project-specific
git clone https://github.com/beaRbahb/skill-cloudflare.git .claude/skills/cloudflare/
```

## What Claude Gets

### Critical Rules (Always Applied)
1. Never store secrets in `[vars]` — use `wrangler secret put`
2. Bindings are non-inheritable — every `[env.*]` must redeclare all bindings
3. Module-level variables leak across requests — no global mutable state
4. Always `await` or `ctx.waitUntil()` — floating promises silently drop work
5. Don't destructure `ctx` — loses `this` binding
6. Use bindings, not REST API, from within Workers
7. Set `compatibility_date` to current date for new projects
8. Add `nodejs_compat` flag if using Node.js built-ins
9. `wrangler deploy` overwrites Dashboard routes — manage in one place
10. Wrangler v4: KV/R2 commands default to local — add `--remote` for production

### Anti-Patterns & Cost Awareness
- Top 10 Workers footguns with code examples showing the wrong way and the right way
- D1, R2, and deployment-specific gotchas
- Free tier hard-stop behavior (your app goes down, no overage billing)
- KV null-read billing, DO SQLite storage billing (Jan 2026), Workers AI neuron consumption

### Production Patterns
- Durable Objects: rate limiters, WebSocket hubs, hibernatable WebSockets, multiplayer, per-user state machines
- Queues: background processing, fan-out, cron + queue batching, dead letter queues
- Email Workers: routing, AI-powered classification, catch-all patterns
- Browser Rendering: screenshots, PDFs, Puppeteer, Stagehand AI interaction
- Workers for Platforms: multi-tenant architecture with per-tenant bindings
- Full-stack frameworks: Remix, Astro, Next.js, SvelteKit, Hono on Workers

### Cutting-Edge (2025-2026)
- Agents SDK — AI agents on Durable Objects with tools, scheduling, human-in-the-loop
- Containers — OCI containers with GPU support on Cloudflare's network
- Workflows v2 — durable multi-step execution with step diagrams
- Dynamic Workers — 100x faster than containers for AI-generated code execution
- Secrets Store, Workers VPC, Cloudflare Mesh

## How It Was Made

Built with [Skill Seekers](https://skillseekersweb.com/) by scraping and structuring the official Cloudflare documentation, then enhanced and packaged as a Claude Code skill.

## License

MIT
