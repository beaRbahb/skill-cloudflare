# Cloudflare AI Stack — Workers AI, Vectorize, AI Gateway, AutoRAG

---

## Workers AI

### Overview
Serverless AI inference on Cloudflare's global network. 50+ models, no infrastructure to manage.

### Model Categories
- **LLMs**: Llama 3.3 70B (fp8-fast, speculative decoding for 2-4x speed), Llama 3.1 8B, Gemma, Mistral, Qwen
- **Embeddings**: `@cf/baai/bge-m3` (multi-lingual), EmbeddingGemma-300m (100+ languages)
- **Image Generation**: FLUX.2 klein 9B, Stable Diffusion XL
- **Speech**: Deepgram audio models (STT/TTS)
- **Rerankers**: For RAG result reranking

### Usage from Workers (Binding)
```typescript
// Text generation
const response = await env.AI.run("@cf/meta/llama-3.1-8b-instruct", {
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "What is Cloudflare?" }
  ]
});

// Embeddings
const embeddings = await env.AI.run("@cf/baai/bge-m3", {
  text: ["Hello world", "Cloudflare Workers"]
});

// Image generation
const image = await env.AI.run("@cf/black-forest-labs/flux-1-schnell", {
  prompt: "a sunset over the ocean"
});
```

### REST API
```
POST /accounts/{account_id}/ai/run/@cf/meta/llama-3.1-8b-instruct
Authorization: Bearer <token>
Content-Type: application/json

{ "messages": [{ "role": "user", "content": "Hello" }] }
```

### OpenAI-Compatible Endpoint
Workers AI supports OpenAI SDK format — drop-in replacement:
```typescript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: env.CF_API_TOKEN,
  baseURL: `https://api.cloudflare.com/client/v4/accounts/${env.ACCOUNT_ID}/ai/v1`
});

const completion = await client.chat.completions.create({
  model: "@cf/meta/llama-3.1-8b-instruct",
  messages: [{ role: "user", content: "Hello" }]
});
```

### Third-Party Models (via Agents SDK)
`env.AI.run()` now supports external providers — one-line swap:
```typescript
// Use OpenAI model via Cloudflare
await env.AI.run("openai/gpt-4o", { messages: [...] });
// Use Anthropic
await env.AI.run("anthropic/claude-3-5-sonnet", { messages: [...] });
```

### Pricing
- **Free**: 10,000 Neurons/day
- **Paid**: $0.011 per 1,000 Neurons after free tier
- Complex models (70B+) consume neurons fast — monitor usage
- Batch API available for async inference at lower cost

### Production Lessons
- JSON parsing of 18KB payload consumed **40% of CPU time** on Workers
- CPU-bound work (vector math, batch processing) should be **offloaded to Workers AI**, not done in-Worker
- Workers handles I/O-bound work efficiently but chokes on CPU-intensive operations

---

## Vectorize

### Overview
Cloudflare's vector database for embedding storage and semantic search. Native integration with Workers AI.

### Create Index
```bash
wrangler vectorize create my-index --dimensions 1536 --metric cosine
```
Metrics: `cosine`, `euclidean`, `dot-product`

### Usage from Workers
```typescript
// Insert vectors (from AI embeddings)
const text = "Cloudflare Workers are great";
const embedding = await env.AI.run("@cf/baai/bge-m3", { text: [text] });

await env.MY_INDEX.insert([{
  id: "doc-1",
  values: embedding.data[0],
  metadata: { source: "blog", title: "Workers Guide" }
}]);

// Query with metadata filtering
const queryEmbedding = await env.AI.run("@cf/baai/bge-m3", { text: ["serverless computing"] });
const results = await env.MY_INDEX.query(queryEmbedding.data[0], {
  topK: 10,
  filter: { source: "blog" },
  returnValues: false,
  returnMetadata: "all"
});
```

### Bulk Operations
Use NDJSON format (newline-delimited JSON):
```bash
wrangler vectorize insert my-index --file ./vectors.ndjson
```
Each line: `{"id": "doc-1", "values": [0.1, 0.2, ...], "metadata": {"key": "value"}}`

### Limits
- Max 5M vectors per index (paid)
- Max dimensions: 1536
- Metadata: up to 10KB per vector

---

## AI Gateway

### Overview
Proxy layer for all AI API calls. Provides caching, rate limiting, fallback, analytics, and logging across 350+ models from 20+ providers. **Core features are free on all plans.**

### Integration (One-Line Change)
Replace your provider's base URL with your AI Gateway URL:

```typescript
// Before (direct OpenAI)
const client = new OpenAI({ apiKey: OPENAI_KEY });

// After (via AI Gateway)
const client = new OpenAI({
  apiKey: OPENAI_KEY,
  baseURL: "https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/openai"
});
```

### Provider-Specific Endpoints
```
https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/openai
https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/anthropic
https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/workers-ai
https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}/google-ai-studio
```

### Universal Endpoint (Multi-Provider Fallback)
```
POST https://gateway.ai.cloudflare.com/v1/{account_id}/{gateway_id}

[
  {
    "provider": "openai",
    "endpoint": "chat/completions",
    "headers": { "Authorization": "Bearer sk-..." },
    "query": { "model": "gpt-4o", "messages": [{ "role": "user", "content": "Hello" }] }
  },
  {
    "provider": "anthropic",
    "endpoint": "messages",
    "headers": { "x-api-key": "sk-ant-..." },
    "query": { "model": "claude-3-5-sonnet-20241022", "messages": [{ "role": "user", "content": "Hello" }] }
  }
]
```
Tries providers in order. If first fails, falls back to next.

### Features

**Caching**: Cache identical LLM requests at edge — up to **90% latency reduction** for repeated queries. Configurable TTL.

**Rate Limiting**: Per-gateway rate limits with sliding or fixed window. Prevents bill shock from upstream providers.

**Retries**: Automatic retry on 429 and 5xx responses. Configurable retry count.

**Analytics**: Centralized dashboard for requests, tokens, costs, errors across all providers.

**Logging**: Full request/response logging for debugging and compliance.

### When to Use
Put AI Gateway in front of **every LLM call**. It's free, adds minimal latency, and gives you:
- Cost savings via caching
- Reliability via fallback
- Protection via rate limiting
- Visibility via analytics

---

## AutoRAG / AI Search

### Overview
Fully managed RAG pipeline. Ingest data → auto-chunk → auto-embed → store in Vectorize → retrieve → generate. Open beta, free to enable.

### Pipeline
1. **Ingest**: Connect R2 buckets or websites (auto-crawling with continuous re-crawl)
2. **Chunk**: Automatic document chunking
3. **Embed**: Workers AI generates embeddings
4. **Store**: Vectors stored in Vectorize
5. **Retrieve**: Semantic search with reranking
6. **Generate**: Response via Workers AI or external models (OpenAI, Anthropic via AI Gateway)

### REST API (OpenAI SDK-Compatible)
```typescript
const client = new OpenAI({
  apiKey: env.CF_API_TOKEN,
  baseURL: `https://api.cloudflare.com/client/v4/accounts/${env.ACCOUNT_ID}/autorag/${ragId}`
});

const response = await client.chat.completions.create({
  model: "autorag",
  messages: [{ role: "user", content: "How do Workers bindings work?" }]
});
```

### Data Sources
- **R2 buckets**: Upload documents (PDF, TXT, MD, HTML, etc.)
- **Websites**: Provide URL, AutoRAG crawls and indexes automatically
- Metrics tab tracks indexing and search activity

### DIY RAG Alternative
For more control, build your own:
```
Workers AI (embed) → Vectorize (store/query) → Workers AI (generate)
```
With D1 or R2 for document storage and AI Gateway for provider routing.

---

## Voice Pipeline (Experimental)

Real-time voice interactions via WebSocket:
- Speech-to-text (STT) → LLM → Text-to-speech (TTS)
- ~30 lines of code for a full voice pipeline
- Uses Cloudflare's real-time infrastructure

---

## Common AI Architecture Patterns

### Edge RAG
```
User → Worker → Vectorize (semantic search) → Workers AI (generate) → Response
                    ↑
             Workers AI (embed query)
```

### LLM Router with Fallback
```
User → Worker → AI Gateway → OpenAI (primary)
                           → Anthropic (fallback)
                           → Workers AI (fallback)
```

### Agentic Workflow
```
User → Worker → Durable Object (agent state) → AI.run() (reasoning)
                                              → Tools (D1, R2, KV, external APIs)
                                              → WebSocket (real-time updates)
```
