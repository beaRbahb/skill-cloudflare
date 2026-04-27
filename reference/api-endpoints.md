# Cloudflare API v4 — Endpoint Reference

Base URL: `https://api.cloudflare.com/client/v4/`

---

## Authentication

### API Tokens (Recommended)
```
Authorization: Bearer <API_TOKEN>
```
- Prefix: `cfut_` (user tokens), `cfat_` (account/service tokens)
- Scoped to specific permissions, resources (zones/accounts), IP filtering, TTLs
- Create via Dashboard: My Profile > API Tokens, or `POST /user/tokens`
- Verify: `GET /user/tokens/verify`
- Templates: "Edit Zone DNS", "Read Analytics", "Edit Workers", etc.

### Account-Owned Tokens (Service Principals)
```
Authorization: Bearer <cfat_TOKEN>
```
- Non-human identities for CI/CD and integrations
- `POST /accounts/{account_id}/tokens`
- Same scoping as user tokens

### Global API Key (Legacy — Avoid)
```
X-Auth-Email: <EMAIL>
X-Auth-Key: <GLOBAL_API_KEY>
```
- Full account access, cannot scope — security risk

### Service Tokens (Zero Trust / Access)
```
CF-Access-Client-Id: <CLIENT_ID>
CF-Access-Client-Secret: <CLIENT_SECRET>
```
- For automated systems accessing Access-protected apps

### mTLS Client Certificates
- `GET/POST /accounts/{account_id}/mtls_certificates`
- Used for API Shield and Access mutual TLS
- All plans get Cloudflare-managed CA; Enterprise can upload external CAs

---

## Rate Limits

**Global**: 1,200 requests per 5-minute window per user (cumulative across all token/key usage)

**Headers (since Sept 2025):**

| Header | Description | When |
|--------|-------------|------|
| `Ratelimit` | Remaining quota (`r`), reset time (`t`) | Every response |
| `Ratelimit-Policy` | Total quota (`q`), window (`w`) | Every response |
| `Retry-After` | Seconds until capacity available | 429 responses only |

Cloudflare SDKs auto-respect these headers.

---

## Pagination

### Page-Based (traditional)
```
GET /zones?page=1&per_page=20
```
Response includes:
```json
{ "result_info": { "page": 1, "per_page": 20, "count": 20, "total_count": 45, "total_pages": 3 } }
```

### Cursor-Based (newer endpoints)
```
GET /accounts/{id}/r2/buckets?cursor=AAAAANuhDN7SjacTnSKRNSk...
```
No `total_count` — iterate until no cursor returned.

---

## Core Endpoints

### Workers
```
PUT    /accounts/{account_id}/workers/scripts/{script_name}          # Upload/update
GET    /accounts/{account_id}/workers/scripts                        # List
DELETE /accounts/{account_id}/workers/scripts/{script_name}          # Delete
POST   /accounts/{account_id}/workers/scripts/{script_name}/assets-upload-session  # Asset upload
```
- Workers for Platforms: `/accounts/{id}/workers/dispatch/namespaces/{ns}/scripts/{name}`
- Simplified API (beta Sept 2025): `/accounts/{id}/workers/beta/...`

### KV
```
POST   /accounts/{id}/storage/kv/namespaces                         # Create namespace
GET    /accounts/{id}/storage/kv/namespaces                         # List namespaces
GET    /accounts/{id}/storage/kv/namespaces/{ns_id}/values/{key}    # Read value
PUT    /accounts/{id}/storage/kv/namespaces/{ns_id}/values/{key}    # Write value
DELETE /accounts/{id}/storage/kv/namespaces/{ns_id}/values/{key}    # Delete key
GET    /accounts/{id}/storage/kv/namespaces/{ns_id}/keys            # List keys
```

### R2
**S3-compatible endpoint**: `https://{account_id}.r2.cloudflarestorage.com`
- Standard S3 ops: GetObject, PutObject, DeleteObject, ListObjectsV2, multipart upload
- Presigned URLs use AWS Signature V4
- REST API: `/accounts/{id}/r2/buckets`

### D1
```
POST   /accounts/{id}/d1/database                                   # Create
GET    /accounts/{id}/d1/database                                   # List
POST   /accounts/{id}/d1/database/{db_id}/query                     # Execute SQL (objects)
POST   /accounts/{id}/d1/database/{db_id}/raw                       # Execute SQL (arrays, faster)
```
- Parameterized: `{ "sql": "SELECT * FROM users WHERE id = ?", "params": ["123"] }`
- Read-only queries get automatic retries (up to 2)

### Queues
```
POST   /accounts/{id}/queues                                        # Create
GET    /accounts/{id}/queues                                        # List
DELETE /accounts/{id}/queues/{queue_id}                              # Delete
```
- Primarily used via Worker bindings (`env.MY_QUEUE.send()`)

### Durable Objects
```
GET    /accounts/{id}/workers/durable_objects/namespaces             # List namespaces
GET    /accounts/{id}/workers/durable_objects/namespaces/{ns}/objects # List objects
```

### Hyperdrive
```
POST   /accounts/{id}/hyperdrive/configs                            # Create
GET    /accounts/{id}/hyperdrive/configs                            # List
GET    /accounts/{id}/hyperdrive/configs/{config_id}                # Get
```
- Connection string: `postgres://user:password@host:port/database`

### Vectorize
```
POST   /accounts/{id}/vectorize/v2/indexes                          # Create index
GET    /accounts/{id}/vectorize/v2/indexes                          # List
POST   /accounts/{id}/vectorize/v2/indexes/{name}/insert            # Insert (NDJSON)
POST   /accounts/{id}/vectorize/v2/indexes/{name}/upsert            # Upsert
POST   /accounts/{id}/vectorize/v2/indexes/{name}/query             # Query nearest
```

### Workers AI
```
POST   /accounts/{id}/ai/run/{model_name}                          # Run inference
```
- Models: `@cf/meta/llama-3.1-8b-instruct`, `@cf/baai/bge-m3`, etc.
- OpenAI-compatible `/chat/completions` format supported

### AI Gateway
```
Provider-specific:  https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/{provider}
Universal endpoint: https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}
```
- Universal accepts array of messages with `provider` field per message
- 20+ providers: openai, anthropic, workers-ai, google, groq, xai, etc.

### Pages
```
GET    /accounts/{id}/pages/projects                                # List projects
POST   /accounts/{id}/pages/projects                                # Create project
POST   /accounts/{id}/pages/projects/{name}/deployments             # Deploy
```

### DNS
```
GET    /zones/{zone_id}/dns_records                                 # List
POST   /zones/{zone_id}/dns_records                                 # Create
PATCH  /zones/{zone_id}/dns_records/{record_id}                     # Update
DELETE /zones/{zone_id}/dns_records/{record_id}                     # Delete
```
- Changing DNS record type via API deprecated → EOL June 30, 2026 (delete + recreate instead)

### SSL/TLS
```
GET    /zones/{zone_id}/ssl/certificate_packs                       # List certs
POST   /zones/{zone_id}/ssl/certificate_packs/order                 # Order advanced cert
PATCH  /zones/{zone_id}/settings/ssl                                # Update SSL mode
GET    /zones/{zone_id}/ssl/universal/settings                      # Universal SSL settings
```
- Authenticated Origin Pulls: `/zones/{zone_id}/origin_tls_client_auth`

### WAF / Rulesets
```
GET    /zones/{zone_id}/rulesets                                    # List rulesets
PUT    /zones/{zone_id}/rulesets/{ruleset_id}                       # Update
POST   /zones/{zone_id}/rulesets                                    # Create
```
- **Deprecated**: Firewall Rules API, Filters API (EOL June 2025), old WAF Managed Rules

### Zero Trust
```
GET    /accounts/{id}/access/apps                                   # List Access apps
POST   /accounts/{id}/access/apps                                   # Create app
GET    /accounts/{id}/access/policies                               # List policies
POST   /accounts/{id}/gateway/rules                                 # Gateway rule
```

### Tunnels
```
POST   /accounts/{id}/cfd_tunnel                                    # Create
GET    /accounts/{id}/cfd_tunnel                                    # List
GET    /accounts/{id}/cfd_tunnel/{tunnel_id}                        # Get
DELETE /accounts/{id}/cfd_tunnel/{tunnel_id}                        # Delete
PUT    /accounts/{id}/cfd_tunnel/{tunnel_id}/configurations         # Update config
```

### Images
```
POST   /accounts/{id}/images/v1                                     # Upload
GET    /accounts/{id}/images/v1                                     # List
DELETE /accounts/{id}/images/v1/{image_id}                          # Delete
```

### Stream
```
POST   /accounts/{id}/stream                                        # Upload video
GET    /accounts/{id}/stream                                        # List
DELETE /accounts/{id}/stream/{video_id}                             # Delete
```
- Live streaming via WHIP/WHEP (migrated to Realtime/Calls backend, March 2025)

### Secrets Store (Beta)
```
POST   /accounts/{id}/secrets_store/stores                          # Create store
PUT    /accounts/{id}/secrets_store/stores/{store_id}/secrets/{key} # Set secret
GET    /accounts/{id}/secrets_store/stores/{store_id}/secrets        # List secrets
```

---

## Terraform & Pulumi

### Terraform
- Provider: `cloudflare/cloudflare` — **v5 GA** (Feb 2025)
- Auto-generated from OpenAPI, 100% API coverage, 25% more resources than v4
- Migration tool: `tf-migrate` (auto-transforms v4 config to v5)
- GitHub: `cloudflare/terraform-provider-cloudflare`

### Pulumi
- Package: `@pulumi/cloudflare` (npm), `pulumi-cloudflare` (PyPI)
- Bridges to Terraform provider under the hood
- Config via `CLOUDFLARE_API_TOKEN` env var
- GitHub: `pulumi/pulumi-cloudflare`

---

## Active Deprecations

| Feature | End of Life | Replacement |
|---------|-------------|-------------|
| Firewall Rules API + Filters API | June 2025 (done) | Rulesets API |
| Old WAF Managed Rules | 2025 | Rulesets API |
| Old Rate Limiting API | June 2025 (done) | WAF Rate Limiting Rules |
| DNS record type change via API | June 30, 2026 | Delete + recreate |
| Radar summary/timeseries groups | April 15, 2026 | Updated Radar endpoints |
