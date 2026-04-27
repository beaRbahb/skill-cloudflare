# Cutting-Edge Cloudflare Features (2025-2026)

---

## Agents SDK (Feb 2025, expanded Agents Week 2026)

Full framework for building AI agents that run on Cloudflare's edge.

### Architecture
Each agent runs on a **Durable Object** with:
- Built-in SQLite database for persistent state
- WebSocket connections for real-time client communication
- Scheduling: cron, delay, specific time triggers
- Server-side tools, client-side tools, human-in-the-loop approval flows

### Core Pattern
```typescript
import { Agent } from "cloudflare:agents";

export class MyAgent extends Agent {
  async onMessage(message: string) {
    const response = await this.env.AI.run("@cf/meta/llama-3.1-8b-instruct", {
      messages: this.getMessages()
    });

    // Call tools based on LLM output
    if (response.tool_calls) {
      for (const call of response.tool_calls) {
        await this.executeTool(call);
      }
    }

    return response;
  }

  // Tools available to the agent
  tools = {
    searchDatabase: async (query: string) => {
      return await this.env.MY_DB.prepare("SELECT * FROM docs WHERE content LIKE ?")
        .bind(`%${query}%`).all();
    },
    storeFile: async (name: string, data: ArrayBuffer) => {
      await this.env.MY_BUCKET.put(name, data);
    }
  };
}
```

### Third-Party Model Support
`AI.run()` now supports external providers — one-line swap:
```typescript
await this.env.AI.run("openai/gpt-4o", { messages: [...] });
await this.env.AI.run("anthropic/claude-3-5-sonnet", { messages: [...] });
await this.env.AI.run("google/gemini-pro", { messages: [...] });
```

### Human-in-the-Loop
Agents can pause execution, request human approval via WebSocket, and resume.

---

## Project Think (2026)

Next-generation agent infrastructure building on Agents SDK.

### Key Capabilities
- **Fibers**: Durable execution with crash recovery — agent state survives restarts
- **Sub-agents**: Agents can spawn child agents for parallel work
- **Persistent sessions**: Tree-structured message history
- **Sandboxed code execution**: Via Dynamic Workers (see below)
- **Self-authored extensions**: Agents can write and deploy their own tool code

### Status
Announced at Agents Week 2026. Early preview/experimental.

---

## Containers (Public Beta, June 2025)

Run OCI containers on Cloudflare's global network.

### Key Details
- "Region: Earth" deployment — containers run globally
- **GPU support** available for ML workloads
- Integrates with **Workflows** for durable execution orchestration
- R2 integration for data streaming in/out

### Configuration (wrangler.jsonc)
```jsonc
{
  "name": "my-container-worker",
  "containers": {
    "my-container": {
      "image": "docker.io/myorg/myimage:latest",
      "max_instances": 5
    }
  }
}
```

### Use Cases
- Workloads that need full Linux environment (legacy code, specific runtimes)
- GPU-accelerated ML inference that exceeds Workers AI model catalog
- Long-running processes that exceed Worker CPU limits
- Existing Docker-based services moving to edge

### Tradeoffs vs Workers
- Containers: full environment control, GPU, longer execution — but slower cold start
- Workers: millisecond cold start, V8 isolate — but constrained to JS/Wasm, 128MB memory

---

## Workflows v2 (2026)

Rearchitected control plane for durable, multi-step background execution.

### Improvements over v1
- Higher concurrency and creation rate limits
- **Step diagrams in dashboard** — auto-generated from TypeScript code
- Designed for the "agentic era" — durable background agents

### Pattern
```typescript
import { WorkflowEntrypoint, WorkflowStep } from "cloudflare:workers";

export class OrderWorkflow extends WorkflowEntrypoint {
  async run(event, step: WorkflowStep) {
    const order = await step.do("validate-order", async () => {
      return validateOrder(event.payload);
    });

    await step.do("charge-payment", async () => {
      return chargePayment(order);
    });

    await step.do("send-confirmation", async () => {
      return sendEmail(order.email, "Order confirmed!");
    });

    // Each step is durable — survives crashes between steps
  }
}
```

### Key Properties
- Steps are individually durable — if the Worker crashes between steps, execution resumes from last completed step
- Automatic retries per step
- Visual step diagram in Cloudflare Dashboard

---

## Dynamic Workers (2026)

Execute AI-generated code in secure, lightweight V8 isolates.

### Key Details
- **100x faster** than containers for code execution
- Millisecond startup times
- Core primitive for AI agent sandboxing (agents write code, Dynamic Workers execute it safely)
- Isolated by default — no access to parent Worker's bindings unless explicitly granted

### Use Case
AI agents that need to run code they've generated:
```
Agent reasons → generates code → Dynamic Worker executes safely → result returned to agent
```

---

## Secrets Store (Beta, 2025)

Account-level centralized secret management.

### Features
- RBAC: control which Workers can access which secrets
- Audit logging: track secret access
- Centralized: one store, multiple Workers (replaces per-Worker `wrangler secret put`)
- Deploy Button support (July 2025)

### Configuration
```toml
# wrangler.toml
[[secrets_store]]
binding = "MY_SECRETS"
store_id = "store-uuid"
```

### Usage
```typescript
const apiKey = await env.MY_SECRETS.get("EXTERNAL_API_KEY");
```

### API
```bash
# Create store
curl -X POST "https://api.cloudflare.com/client/v4/accounts/{id}/secrets_store/stores" \
  -d '{"name": "production-secrets"}'

# Set secret
curl -X PUT "https://api.cloudflare.com/client/v4/accounts/{id}/secrets_store/stores/{store_id}/secrets/API_KEY" \
  -d '{"value": "sk-..."}'
```

---

## Workers VPC Services (Beta, Sept 2025)

Grant Workers scoped access to private databases and APIs without manual tunnel configuration.

### How It Works
- Workers can reach private resources (databases, internal APIs) that are on private networks
- Integrated with **Cloudflare Mesh** for secure routing
- No `cloudflared` tunnel setup needed — just configure VPC binding

### Use Case
Worker needs to query a private Postgres instance that's not publicly accessible:
```typescript
// Worker accesses private DB via VPC binding
const client = new Client(env.PRIVATE_DB.connectionString);
await client.connect();
```

---

## Cloudflare Mesh (2026)

Secure private network access for users, compute nodes, and autonomous AI agents.

### Key Concept
Extends Zero Trust to cover:
- Human users (via WARP + Access)
- Server nodes (via cloudflared tunnels)
- **AI agents** (via Workers VPC + Mesh)

All three participate in the same identity-aware mesh network with consistent policy enforcement.

---

## Simplified Workers REST API (Beta, Sept 2025)

Cleaner SDK methods and Terraform resources for managing Workers.

### Improvements
- Direct REST endpoints for Worker management (previously complex multi-step)
- Cleaner Terraform `cloudflare_worker` resources
- Better SDK auto-generation
- Endpoint: `/accounts/{id}/workers/beta/...`

---

## Voice Pipeline (Experimental, 2025)

Real-time voice interactions over WebSocket:
```
Client (mic) → WebSocket → STT → LLM → TTS → WebSocket → Client (speaker)
```
- ~30 lines of code for full pipeline
- Uses Workers AI for STT/TTS models
- Built on Cloudflare's Realtime infrastructure

---

## Browser Rendering Enhancements

### Stagehand Integration
Use AI to interact with web pages (instead of CSS selectors):
```typescript
await page.act("Click the login button");
await page.extract("Get all product prices on this page");
```

### REST API Quick Actions
No Worker deployment needed:
- `/screenshot` — take screenshots
- `/pdf` — generate PDFs
- `/scrape` — extract structured data
- `/crawl` — crawl websites for data

Rate limit increased to 10 RPS (paid plans).

---

## Timeline Summary

| Feature | Status | Date |
|---------|--------|------|
| Agents SDK | GA | Feb 2025 |
| Wrangler v4 | GA | March 2025 |
| Full-stack frameworks on Workers | GA | April 2025 |
| Containers | Public Beta | June 2025 |
| AI Gateway refresh | GA | Aug 2025 |
| Secrets Store | Beta | 2025 |
| Workers VPC | Beta | Sept 2025 |
| Simplified Workers API | Beta | Sept 2025 |
| DO SQLite billing | GA | Jan 2026 |
| Workflows v2 | GA | 2026 |
| Dynamic Workers | Announced | 2026 |
| Project Think | Announced | 2026 |
| Cloudflare Mesh | Announced | 2026 |
