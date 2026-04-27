# Wrangler CLI v4 — Command & Configuration Reference

Current stable: **Wrangler v4** (March 2025). Requires Node.js >= 18. Recommends `wrangler.jsonc` for new projects.

---

## Command Reference

### Core Worker Lifecycle

```bash
wrangler init                    # Scaffold new project
wrangler dev                     # Local dev server (workerd/Miniflare)
wrangler dev --remote            # Dev against real CF resources
wrangler deploy                  # Build + deploy to Cloudflare
wrangler deploy --env staging    # Deploy to specific environment
wrangler deploy --dry-run --outdir dist  # Build without deploying
wrangler delete                  # Delete deployed Worker
wrangler tail                    # Live-stream logs from production
wrangler types                   # Generate TypeScript Env interface
```

### Versions & Gradual Deployments (min v3.40.0)

```bash
wrangler versions upload                                          # Upload without deploying
wrangler versions list                                            # List versions
wrangler versions deploy <V1>@90% <V2>@10% -y                    # Traffic split
wrangler deployments list                                         # Current deployment
```
Splits traffic per-request. Rollback to any of last 100 versions.

### Secret Management

```bash
wrangler secret put <KEY>                       # Set (prompted for value)
wrangler secret put <KEY> --env staging         # Per-environment
wrangler secret list                            # List names (values hidden)
wrangler secret delete <KEY>                    # Delete
wrangler secret bulk ./secrets.json             # Bulk from JSON or .env
wrangler deploy --secrets-file ./secrets.json   # Atomic deploy with secrets
```
**Note**: `wrangler secret put` deploys a new version immediately. Use `wrangler versions secret put` for non-deploying.

### KV

```bash
wrangler kv namespace create <NS>
wrangler kv namespace list
wrangler kv key put <KEY> <VALUE> --namespace-id <ID>
wrangler kv key get <KEY> --namespace-id <ID>        # LOCAL by default in v4!
wrangler kv key get <KEY> --namespace-id <ID> --remote  # Production
wrangler kv key list --namespace-id <ID>
wrangler kv bulk put ./data.json --namespace-id <ID>    # Up to 10K pairs, 100MB
```

### R2

```bash
wrangler r2 bucket create <BUCKET>
wrangler r2 bucket list
wrangler r2 object put <BUCKET>/<KEY> --file ./image.png
wrangler r2 object get <BUCKET>/<KEY>            # LOCAL by default in v4!
wrangler r2 object get <BUCKET>/<KEY> --remote   # Production
wrangler r2 bucket sippy enable <BUCKET>         # Incremental S3 migration
wrangler r2 bucket notification create <BUCKET> ...  # Event notifications
```

### D1

```bash
wrangler d1 create <DB>
wrangler d1 list
wrangler d1 execute <DB> --command "SELECT * FROM users"
wrangler d1 execute <DB> --file ./query.sql
wrangler d1 execute <DB> --command "..." --remote       # Production!

# Migrations
wrangler d1 migrations create <DB> "add_users_table"
wrangler d1 migrations apply <DB>                       # Local
wrangler d1 migrations apply <DB> --remote              # Production

# Time Travel (restore to any minute, 30 days paid / 7 days free)
wrangler d1 time-travel restore <DB> --timestamp <ISO>
wrangler d1 backup list <DB>
wrangler d1 backup download <DB> <BACKUP_ID>
```

### Queues

```bash
wrangler queues create <QUEUE>
wrangler queues list
wrangler queues consumer add <QUEUE> <SCRIPT>
wrangler queues consumer remove <QUEUE> <SCRIPT>
```
**No `wrangler dev --remote` support for Queues.**

### Vectorize

```bash
wrangler vectorize create <INDEX> --dimensions 1536 --metric cosine
wrangler vectorize list
wrangler vectorize insert <INDEX> --file ./vectors.ndjson
wrangler vectorize query <INDEX> --vector "[0.1, 0.2, ...]" --top-k 10
```

### Hyperdrive

```bash
wrangler hyperdrive create <NAME> --connection-string "postgres://user:pass@host:5432/db"
wrangler hyperdrive list
wrangler hyperdrive update <ID> --connection-string "..."
wrangler hyperdrive delete <ID>
```

### Pages

```bash
wrangler pages project create <PROJECT>
wrangler pages deploy <DIRECTORY>
wrangler pages deploy <DIR> --project-name <NAME>
wrangler pages deployment list --project-name <NAME>
```
`wrangler pages publish` removed in v4 — use `deploy`.

### AI

```bash
wrangler ai models list
wrangler ai finetune create ...
```

### Auth & General

```bash
wrangler login              # Browser OAuth
wrangler logout
wrangler whoami             # Current identity
wrangler completions install  # Shell tab completions
wrangler telemetry disable
```

### Secrets Store (Beta)

```bash
wrangler secrets-store store create <STORE>
wrangler secrets-store secret put <STORE> <KEY>
wrangler secrets-store secret list <STORE>
```

---

## wrangler.toml / wrangler.jsonc Configuration

### Top-Level Keys

```toml
name = "my-worker"
main = "src/index.ts"
compatibility_date = "2026-04-20"
compatibility_flags = ["nodejs_compat"]
account_id = "abc123..."
workers_dev = true                    # Serve on workers.dev subdomain

[placement]
mode = "smart"                        # Smart Placement (minimize backend latency)

[build]
command = "npm run build"
cwd = "."
watch_dir = "src"

routes = [
  { pattern = "api.example.com/*", zone_name = "example.com" },
  { pattern = "example.com/app/*", custom_domain = true }
]

[observability]
enabled = true

limits = { cpu_ms = 50 }
```

### All Binding Types

```toml
# --- Environment Variables ---
[vars]
API_HOST = "https://api.example.com"

# --- KV Namespaces ---
[[kv_namespaces]]
binding = "MY_KV"
id = "abc123"
preview_id = "def456"

# --- R2 Buckets ---
[[r2_buckets]]
binding = "MY_BUCKET"
bucket_name = "my-bucket"

# --- D1 Databases ---
[[d1_databases]]
binding = "MY_DB"
database_name = "my-database"
database_id = "xxxx-xxxx-xxxx"
migrations_dir = "migrations"

# --- Durable Objects ---
[durable_objects]
bindings = [
  { name = "MY_DO", class_name = "MyDurableObject" },
  { name = "REMOTE_DO", class_name = "RemoteClass", script_name = "other-worker" }
]
[[migrations]]
tag = "v1"
new_classes = ["MyDurableObject"]

# --- Service Bindings (Worker-to-Worker RPC) ---
[[services]]
binding = "AUTH_SERVICE"
service = "auth-worker"

# --- Queues ---
[[queues.producers]]
binding = "MY_QUEUE"
queue = "my-queue-name"
[[queues.consumers]]
queue = "my-queue-name"
max_batch_size = 10
max_batch_timeout = 5
max_retries = 3
dead_letter_queue = "my-dlq"

# --- Vectorize ---
[[vectorize]]
binding = "MY_INDEX"
index_name = "my-vector-index"

# --- AI ---
[ai]
binding = "AI"

# --- Hyperdrive ---
[[hyperdrive]]
binding = "MY_DB_CONN"
id = "hyperdrive-config-id"

# --- Browser Rendering ---
[browser]
binding = "MY_BROWSER"

# --- Static Assets ---
[assets]
directory = "./public"
binding = "ASSETS"

# --- Secrets Declaration (validation only) ---
[secrets]
API_KEY = ""
DATABASE_URL = ""
```

### Environment-Specific Config

```toml
name = "my-worker"
main = "src/index.ts"
compatibility_date = "2026-04-20"

[vars]
API_HOST = "https://dev.api.example.com"

[[kv_namespaces]]
binding = "MY_KV"
id = "dev-kv-id"

# --- Staging ---
[env.staging]
name = "my-worker-staging"
routes = [{ pattern = "staging.example.com/*", zone_name = "example.com" }]

[env.staging.vars]
API_HOST = "https://staging.api.example.com"

[[env.staging.kv_namespaces]]
binding = "MY_KV"
id = "staging-kv-id"

# --- Production ---
[env.production]
name = "my-worker-production"

[env.production.vars]
API_HOST = "https://api.example.com"

[[env.production.kv_namespaces]]
binding = "MY_KV"
id = "prod-kv-id"
```

**CRITICAL**: Bindings (`vars`, `kv_namespaces`, `r2_buckets`, `d1_databases`, `durable_objects`, `services`, `queues`, etc.) are **NON-INHERITABLE**. Must be redeclared in each `[env.*]` block. Most other keys (`main`, `compatibility_date`) inherit from top-level.

---

## Local Development

### wrangler dev modes
- **Local (default)**: workerd runtime locally, KV/D1/R2 simulated with SQLite. Fast. Free.
- **Remote (`--remote`)**: Code runs on CF edge, bindings hit real resources. Counts against usage.
- **Persistence**: Local data in `.wrangler/state/` by default (v3+). Customize with `--persist-to`.

### Multi-Worker Dev
```bash
wrangler dev -c ./app/wrangler.jsonc -c ./api/wrangler.jsonc
```
First config is primary at `http://localhost:8787`. Service bindings resolve locally.

### Debugging with Breakpoints
1. Open JavaScript Debug Terminal in VS Code/Cursor
2. Run `wrangler dev`
3. Set breakpoints in source files
4. Debugger attaches automatically

**Do NOT `minify = true` with `--remote` debugging** — debugger can't resolve variable names.

---

## Deployment Patterns

### CI/CD (GitHub Actions)
```yaml
- run: npx wrangler deploy
  env:
    CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
    CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```
Token template: "Edit Cloudflare Workers"

### Custom Domains
```toml
routes = [{ pattern = "api.example.com", custom_domain = true }]
workers_dev = false
```
If routes in config → `wrangler deploy` **overwrites** Dashboard routes.

---

## v3 → v4 Breaking Changes

| Change | Impact |
|--------|--------|
| Node.js >= 18 required | Node 16 dropped |
| esbuild 0.17 → 0.24 | Wildcard dynamic imports auto-bundle all matches |
| `wrangler publish` removed | Use `wrangler deploy` |
| `wrangler pages publish` removed | Use `wrangler pages deploy` |
| Legacy Assets removed | `--legacy-assets` / `legacy_assets` gone |
| `--node-compat` removed | Use `nodejs_compat` compatibility flag |
| KV/R2 default to local | Add `--remote` for production data |

---

## Best Practices

1. **Secrets**: `.dev.vars` for local, `wrangler secret put` for production. Add `.dev.vars*` to `.gitignore`
2. **Type safety**: Always run `wrangler types` before TypeScript compilation
3. **Monorepo**: pnpm workspaces + per-worker `wrangler.jsonc`. Use `pnpm -F <pkg> exec wrangler dev`
4. **Compatibility date**: Set to current date on new projects, update periodically
5. **Env-specific local secrets**: `.dev.vars.staging`, `.dev.vars.production`
