# Production Patterns — Durable Objects, Queues, Email, Browser, Platforms, Frameworks

---

## Durable Objects Patterns

### Rate Limiter (Replacing Redis)
One DO per rate-limit key. Token bucket pattern with sequential request handling eliminates distributed coordination.

```typescript
export class RateLimiter extends DurableObject {
  async fetch(request: Request) {
    const { tokens, lastRefill } = await this.ctx.storage.get(["tokens", "lastRefill"]);
    const now = Date.now();
    const elapsed = now - (lastRefill || now);
    const newTokens = Math.min(MAX_TOKENS, (tokens || MAX_TOKENS) + elapsed * REFILL_RATE);

    if (newTokens < 1) {
      return new Response("Rate limited", { status: 429 });
    }

    await this.ctx.storage.put({ tokens: newTokens - 1, lastRefill: now });
    return new Response("OK");
  }
}
```

### Real-Time Collaboration (WebSocket Hub)
Each document/room is a DO. Clients connect via WebSocket. DO broadcasts changes to all connected clients.

```typescript
export class Room extends DurableObject {
  connections: Set<WebSocket> = new Set();

  async fetch(request: Request) {
    const pair = new WebSocketPair();
    this.ctx.acceptWebSocket(pair[1]);
    this.connections.add(pair[1]);
    return new Response(null, { status: 101, webSocket: pair[0] });
  }

  async webSocketMessage(ws: WebSocket, message: string) {
    // Persist to SQLite
    await this.ctx.storage.sql.exec(
      "INSERT INTO events (data) VALUES (?)", message
    );
    // Broadcast to all other clients
    for (const conn of this.connections) {
      if (conn !== ws && conn.readyState === WebSocket.OPEN) {
        conn.send(message);
      }
    }
  }

  async webSocketClose(ws: WebSocket) {
    this.connections.delete(ws);
  }
}
```

### Hibernatable WebSockets (Cost Optimization)
Let DOs sleep while maintaining WebSocket connections. Massive cost savings for idle connections.

```typescript
export class Room extends DurableObject {
  async fetch(request: Request) {
    const pair = new WebSocketPair();
    // Use acceptWebSocket for hibernation support
    this.ctx.acceptWebSocket(pair[1]);
    return new Response(null, { status: 101, webSocket: pair[0] });
  }

  // Called when a message arrives (DO wakes up)
  async webSocketMessage(ws: WebSocket, message: string) {
    // Process and broadcast
    for (const ws of this.ctx.getWebSockets()) {
      ws.send(message);
    }
  }
}
```

### Multiplayer Game Room
One DO per game session. Manages player state, game logic, and real-time sync.

**Real-world examples**:
- Full Tilt: Mario Kart-like browser game (phones as steering wheels)
- Durable World: 3D multiplayer (Unity/WebGL + DO for position sync)

### Per-User State Machine
One DO per user for complex state management (onboarding flows, multi-step processes):
```typescript
const userId = env.USER_STATE.idFromName(user.id);
const stub = env.USER_STATE.get(userId);
await stub.fetch(new Request("https://fake/transition", {
  method: "POST",
  body: JSON.stringify({ event: "complete_step_2" })
}));
```

---

## Queues Patterns

### Background Processing (Offload from Request)
```typescript
// Producer: in request handler
export default {
  async fetch(request, env) {
    const order = await request.json();
    await env.ORDER_QUEUE.send({ type: "process_order", order });
    return new Response("Order received", { status: 202 });
  }
};

// Consumer: separate handler
export default {
  async queue(batch, env) {
    for (const msg of batch.messages) {
      if (msg.body.type === "process_order") {
        await processOrder(msg.body.order, env);
        msg.ack();
      }
    }
  }
};
```

### Fan-Out
Single event triggers multiple downstream consumers:
```typescript
await env.NOTIFICATION_QUEUE.send({ userId, event: "signup" });
await env.ANALYTICS_QUEUE.send({ userId, event: "signup" });
await env.WELCOME_EMAIL_QUEUE.send({ userId, event: "signup" });
```

### Cron + Queue for Batch Processing
```toml
[triggers]
crons = ["0 */6 * * *"]  # Every 6 hours
```
```typescript
export default {
  async scheduled(event, env) {
    const items = await env.MY_DB.prepare("SELECT * FROM pending").all();
    for (const item of items.results) {
      await env.PROCESS_QUEUE.send(item);
    }
  }
};
```

### Dead Letter Queue
```toml
[[queues.consumers]]
queue = "my-queue"
max_retries = 3
dead_letter_queue = "my-dlq"
```
Messages that fail 3 times go to DLQ for manual inspection.

---

## Email Workers

### Incoming Email Processing
```typescript
export default {
  async email(message, env) {
    const from = message.from;
    const to = message.to;
    const subject = message.headers.get("subject");

    // Forward to different address based on content
    if (to.startsWith("support@")) {
      await message.forward("team@helpdesk.com");
    } else if (to.startsWith("newsletter@")) {
      // Store in R2
      const body = await new Response(message.raw).text();
      await env.MY_BUCKET.put(`emails/${Date.now()}.eml`, body);
    } else {
      // Reject/drop
      message.setReject("Unknown address");
    }
  }
};
```

### AI-Powered Email Routing
```typescript
async email(message, env) {
  const body = await new Response(message.raw).text();
  const classification = await env.AI.run("@cf/meta/llama-3.1-8b-instruct", {
    messages: [{
      role: "user",
      content: `Classify this email as: urgent, support, sales, spam.\n\n${body}`
    }]
  });

  if (classification.includes("urgent")) {
    await message.forward("oncall@company.com");
    await env.SLACK_QUEUE.send({ channel: "#urgent", text: `Urgent email from ${message.from}` });
  }
}
```

### Catch-All Pattern
Create programmatic addresses for different purposes:
- `receipts@yourdomain.com` → parse and store in D1
- `photos@yourdomain.com` → extract attachments, store in R2
- `*@yourdomain.com` → catch-all with routing logic

---

## Browser Rendering (Browser Run)

### Quick Actions (REST API, No Deployment)
```bash
# Screenshot
curl "https://api.cloudflare.com/client/v4/accounts/{id}/browser-rendering/screenshot?url=https://example.com" \
  -H "Authorization: Bearer TOKEN" > screenshot.png

# PDF
curl "https://api.cloudflare.com/client/v4/accounts/{id}/browser-rendering/pdf?url=https://example.com" \
  -H "Authorization: Bearer TOKEN" > page.pdf

# Scrape
curl "https://api.cloudflare.com/client/v4/accounts/{id}/browser-rendering/scrape" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"url": "https://example.com", "elements": [{"selector": "h1"}]}'
```

### Full Browser Control (Puppeteer in Worker)
```typescript
import puppeteer from "@cloudflare/puppeteer";

export default {
  async fetch(request, env) {
    const browser = await puppeteer.launch(env.MY_BROWSER);
    const page = await browser.newPage();
    await page.goto("https://example.com");
    const screenshot = await page.screenshot({ type: "png" });
    await browser.close();
    return new Response(screenshot, { headers: { "Content-Type": "image/png" } });
  }
};
```

**Rate limits**: 10 RPS on paid plans.

### Common Patterns
- **PDF invoice generation**: Render HTML template → PDF via Puppeteer
- **Social media cards**: Dynamic OG image generation
- **Web scraping**: Extract structured data from any page
- **Automated testing**: Screenshot comparison for visual regression

---

## Workers for Platforms (Multi-Tenant)

### Architecture
```
User request → Dispatch Worker (your code) → Customer Script (their code)
                    ↓
              Auth, sanitization, routing
```

### Setup
```typescript
// Dispatch Worker routes to customer scripts
export default {
  async fetch(request, env) {
    const customerId = getCustomerFromRequest(request);
    const script = env.DISPATCH_NAMESPACE.get(customerId);
    return await script.fetch(request);
  }
};
```

### Per-Tenant Resources
- Each customer script can have its own D1, KV, R2 bindings
- Supports millions of scripts per account (vs 500 standard)
- Per-tenant limits, metering, and billing
- Idle code costs $0; hot paths spin up in milliseconds

### Use Cases
- Vibe coding platforms (users deploy custom code)
- E-commerce platforms (custom storefront logic per merchant)
- Website builders (custom server-side logic per site)
- SaaS platforms (custom automation per tenant)

---

## Full-Stack Frameworks on Workers

### Framework Compatibility (GA as of April 2025)

| Framework | Adapter | Notes |
|-----------|---------|-------|
| **Remix / React Router v7** | Native | Best fit — designed around Web Fetch APIs |
| **Astro** | `@astrojs/cloudflare` | GA, excellent SSR support |
| **Next.js** | `@opennextjs/cloudflare` | Beta, some Node.js API friction |
| **SvelteKit** | `@sveltejs/adapter-cloudflare` | Pages adapter |
| **SolidStart** | Cloudflare Pages preset | Experimental |
| **Hono** | Native | Lightweight, Workers-native framework |

### Recommended Stack
```
Remix + Cloudflare Pages (static assets, free) + Pages Functions (SSR, Workers)
  ├── D1 for database
  ├── R2 for uploads
  ├── KV for sessions/config
  └── DO for real-time features
```

### Why Remix > Next.js on CF
- Remix uses Web Fetch APIs natively — no conditional imports needed
- Next.js requires `@opennextjs/cloudflare` adapter with some Node.js API gaps
- Remix route loaders map naturally to Worker fetch handlers

### Hono (Lightweight Alternative)
```typescript
import { Hono } from "hono";

const app = new Hono<{ Bindings: Env }>();

app.get("/api/users", async (c) => {
  const { results } = await c.env.MY_DB.prepare("SELECT * FROM users").all();
  return c.json(results);
});

export default app;
```
