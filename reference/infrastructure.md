# Cloudflare Infrastructure — DNS, WAF, SSL/TLS, Zero Trust, Tunnels, Images, Stream

---

## DNS Management

### Record Types
A, AAAA, CNAME, MX, TXT, SRV, NS, CAA, HTTPS, SVCB, LOC, PTR, CERT, DNSKEY, DS, NAPTR, SMIMEA, SSHFP, TLSA, URI

### Proxied vs DNS-Only

| Mode | Icon | What Happens |
|------|------|-------------|
| **Proxied** | Orange cloud | Traffic flows through CF (CDN, WAF, DDoS, caching) |
| **DNS-only** | Gray cloud | Pure DNS resolution, no CF features |

- Proxied records get automatic SSL, CDN caching, WAF protection
- DNS-only is needed for: MX records, non-HTTP services, records that must resolve to origin IP
- **Cannot proxy**: MX, NS, TXT, SRV records

### API Operations
```bash
# List all records
curl "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records" \
  -H "Authorization: Bearer TOKEN"

# Create A record
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"type":"A","name":"api","content":"1.2.3.4","proxied":true,"ttl":1}'

# Update record
curl -X PATCH "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/{record_id}" \
  -d '{"content":"5.6.7.8"}'

# Delete record
curl -X DELETE "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/{record_id}"
```

**Deprecation**: Changing DNS record _type_ via PATCH is deprecated → EOL June 30, 2026. Delete + recreate instead.

### DNSSEC
- One-click enable in Dashboard
- Cloudflare manages key rotation automatically
- DS record must be added at registrar

---

## WAF / Rulesets API

**All WAF configuration now uses the Rulesets API.** The old Firewall Rules API and Filters API are deprecated (EOL June 2025).

### Ruleset Phases

| Phase | Purpose |
|-------|---------|
| `http_request_firewall_custom` | Custom WAF rules (block/challenge/allow) |
| `http_ratelimit` | Rate limiting rules |
| `http_request_firewall_managed` | Managed rulesets (OWASP, CF Managed) |
| `http_request_sbfm` | Super Bot Fight Mode |
| `http_request_transform` | URL rewrites, header modifications |
| `http_response_headers_transform` | Response header modifications |

### Custom Rule Example
```json
PUT /zones/{zone_id}/rulesets/{ruleset_id}
{
  "rules": [
    {
      "expression": "(http.request.uri.path contains \"/admin\" and not ip.src in {10.0.0.0/8})",
      "action": "block",
      "description": "Block admin access from non-internal IPs"
    },
    {
      "expression": "(http.request.uri.path contains \"/api\" and http.request.method eq \"POST\")",
      "action": "challenge",
      "description": "Challenge POST requests to API"
    }
  ]
}
```

### Rate Limiting Rule
```json
{
  "expression": "(http.request.uri.path contains \"/api/\")",
  "action": "block",
  "ratelimit": {
    "characteristics": ["ip.src"],
    "period": 60,
    "requests_per_period": 100,
    "mitigation_timeout": 600
  },
  "description": "Rate limit API to 100 req/min per IP"
}
```

### Managed Rulesets
```json
PUT /zones/{zone_id}/rulesets/{ruleset_id}
{
  "rules": [
    {
      "action": "execute",
      "action_parameters": {
        "id": "efb7b8c949ac4650a09736fc376e9aee"  // CF Managed Ruleset
      }
    }
  ]
}
```

---

## SSL/TLS

### Modes

| Mode | Behavior |
|------|----------|
| **Off** | No HTTPS (not recommended) |
| **Flexible** | HTTPS client→CF, HTTP CF→origin |
| **Full** | HTTPS end-to-end, origin cert not validated |
| **Full (Strict)** | HTTPS end-to-end, origin cert must be valid or CF Origin CA |

**Always use Full (Strict)** with a Cloudflare Origin CA certificate.

### Cloudflare Origin CA
```bash
# Create origin certificate (valid up to 15 years)
curl -X POST "https://api.cloudflare.com/client/v4/certificates" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"hostnames":["example.com","*.example.com"],"requested_validity":5475,"request_type":"origin-rsa","csr":"..."}'
```
Install on your origin server. Free, auto-renewing (if managed).

### Universal SSL
- Free, automatic SSL for all proxied domains
- Covers `example.com` and `*.example.com`
- Uses Let's Encrypt or Google Trust Services

### Advanced Certificates
- Custom validity, specific SANs, dedicated certificates
- Order via API: `POST /zones/{zone_id}/ssl/certificate_packs/order`

### Authenticated Origin Pulls (mTLS)
```bash
# Enable zone-level authenticated origin pulls
curl -X PUT "https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/settings" \
  -d '{"enabled": true}'
```
Origin server validates that requests come from Cloudflare.

---

## Zero Trust

### Cloudflare Access (Identity-Aware Proxy)

**Applications**: Protect internal apps with identity-based access control.

```bash
# Create a self-hosted application
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/access/apps" \
  -d '{
    "name": "Internal Dashboard",
    "domain": "dashboard.example.com",
    "type": "self_hosted",
    "session_duration": "24h"
  }'

# Create access policy
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/access/apps/{app_id}/policies" \
  -d '{
    "name": "Allow employees",
    "decision": "allow",
    "include": [{"email_domain": {"domain": "company.com"}}]
  }'
```

### Service Tokens (Machine-to-Machine)
For automated systems accessing protected apps:
```bash
# Create service token
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/access/service_tokens" \
  -d '{"name": "CI Pipeline", "duration": "8760h"}'
```
Returns `client_id` + `client_secret`. Send as headers:
```
CF-Access-Client-Id: <client_id>
CF-Access-Client-Secret: <client_secret>
```

### Gateway (Secure Web Gateway)
DNS filtering, HTTP inspection, DLP, CASB for corporate networks:
```bash
# Create DNS filtering rule
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/gateway/rules" \
  -d '{
    "name": "Block malware domains",
    "conditions": [{"type": "traffic", "expression": {"any": {"security_risks": ["Malware"]}}}],
    "action": "block"
  }'
```

### WARP Client
- Client connects via IPv4 `162.159.137.105` / `162.159.138.105`
- Supports split tunneling (route only specific traffic through CF)
- MDM deployment profiles for enrollment

---

## Cloudflare Tunnels

### Overview
Outbound-only, post-quantum encrypted connections from your origin to Cloudflare's edge. No port opening, no firewall rules needed. Traffic automatically gets CDN, WAF, Bot Management, DDoS protection.

### Setup via cloudflared
```bash
# Install
brew install cloudflare/cloudflare/cloudflared

# Authenticate
cloudflared tunnel login

# Create tunnel
cloudflared tunnel create my-tunnel

# Configure (config.yml)
tunnel: <TUNNEL_ID>
credentials-file: /root/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: app.example.com
    service: http://localhost:3000
  - hostname: api.example.com
    service: http://localhost:8000
  - service: http_status:404

# Run
cloudflared tunnel run my-tunnel

# DNS: create CNAME
cloudflared tunnel route dns my-tunnel app.example.com
```

### API Tunnel Creation (Remotely-Managed)
```bash
# Create tunnel via API
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/cfd_tunnel" \
  -d '{"name": "my-tunnel", "tunnel_secret": "<base64-secret>"}'

# Update tunnel configuration
curl -X PUT "https://api.cloudflare.com/client/v4/accounts/{id}/cfd_tunnel/{tunnel_id}/configurations" \
  -d '{
    "config": {
      "ingress": [
        {"hostname": "app.example.com", "service": "http://localhost:3000"},
        {"service": "http_status:404"}
      ]
    }
  }'
```

### Key Features
- Post-quantum encryption (default since 2024)
- Automatic reconnection on failure
- Multiple replicas for HA (`cloudflared tunnel run` on multiple hosts)
- Access integration (require identity before reaching tunnel)

---

## Cloudflare Images

### Upload & Serve
```bash
# Upload image
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/images/v1" \
  -H "Authorization: Bearer TOKEN" \
  -F "file=@photo.jpg" \
  -F "metadata={\"key\":\"value\"}"

# Upload via URL
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/images/v1" \
  -d '{"url": "https://example.com/photo.jpg"}'
```

### Variants (Transformations)
```bash
# Create variant
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/images/v1/variants" \
  -d '{
    "id": "thumbnail",
    "options": {"fit": "cover", "width": 200, "height": 200, "metadata": "none"}
  }'
```
Serve: `https://imagedelivery.net/{account_hash}/{image_id}/{variant_name}`

### Image Transformations (on-the-fly)
```
https://example.com/cdn-cgi/image/width=300,height=200,fit=cover/https://example.com/original.jpg
```
Supports: resize, crop, rotate, blur, quality, format conversion (WebP/AVIF auto-negotiation).

---

## Cloudflare Stream

### Video Upload & Playback
```bash
# Upload video
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/stream" \
  -H "Authorization: Bearer TOKEN" \
  -F "file=@video.mp4"

# Upload via URL
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/stream/copy" \
  -d '{"url": "https://example.com/video.mp4"}'
```

### Playback
```html
<!-- Embed player -->
<stream src="{video_id}" controls></stream>
<script src="https://unpkg.com/@cloudflare/stream"></script>

<!-- Or HLS/DASH URLs -->
<!-- HLS: https://customer-{code}.cloudflarestream.com/{video_id}/manifest/video.m3u8 -->
```

### Live Streaming
- WHIP endpoint for WebRTC-based live ingest
- WHEP endpoint for WebRTC-based playback
- Migrated to Cloudflare Realtime/Calls backend (March 2025)
- Non-video uploads return 400 immediately

### Features
- Automatic transcoding to adaptive bitrate
- Thumbnail generation
- Caption/subtitle support
- Signed URLs for access control
- Analytics (views, watch time, quality metrics)
