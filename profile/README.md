<div align="center">
  <a href="https://octen.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Octen-Team/.github/main/profile/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/Octen-Team/.github/main/profile/logo.svg" alt="Octen" height="56">
    </picture>
  </a>

  <h3>Real-time web search for AI agents</h3>
  <p>Octen gives LLMs and agents real-time access to the web: search, news, companies, places, images and designs, plus clean page content, with one API key.</p>

  <a href="https://octen.ai/platform/api-keys">
    <img src="https://img.shields.io/badge/Get_API_Key-039855?style=for-the-badge" alt="Get API Key">
  </a>
  <a href="https://docs.octen.ai">
    <img src="https://img.shields.io/badge/Documentation-4A90E2?style=for-the-badge" alt="Documentation">
  </a>
  <a href="https://discord.gg/Y3Yq5qxk7h">
    <img src="https://img.shields.io/badge/Join_Discord-5865F2?style=for-the-badge" alt="Join Discord">
  </a>
</div>

<br>

<div align="center">
  <a href="https://x.com/OctenAI">
    <img src="https://img.shields.io/badge/Follow-%40OctenAI-000000?logo=x" alt="Follow @OctenAI">
  </a>
  <a href="https://www.linkedin.com/company/octen-ai">
    <img src="https://img.shields.io/badge/LinkedIn-Octen-0A66C2" alt="LinkedIn">
  </a>
</div>

---

## What Octen does

| API | What it returns |
| - | - |
| **Web Search** | The live web, with domain, text, language and time filters |
| **Web Search Premier** | Deeper retrieval and reranking, for the exact page that holds an answer |
| **Broad Search** | Results for several sub-queries at once, for comparisons and surveys |
| **News Search** | Live news articles, with related coverage grouped into storylines |
| **Business Search** | Company and person cards, SEC filings and ranked sources |
| **Place Search** | Places with address, coordinates, phone, opening hours and rating |
| **Pulse Search** | The most likely URLs for a query, in about 10ms |
| **Image Search** | Images by text, or by a reference image |
| **Design Search** | Screenshots of real web pages, app screens and slides, with their design values |
| **Extract** | Clean, LLM-ready content from one or more URLs |
| **Search Agent** | A cited answer to a question that needs several searches |
| **Monitor** | New results for a topic, or changes to pages, on a schedule |

Also available: Answer, Deep Research, Grounded Generation, Auto Search (frontier models with live web search built in) and text and multimodal Embedding. The [introduction](https://docs.octen.ai/overview/introduction) covers each one.

See the [API reference](https://docs.octen.ai/api-reference/search) for every endpoint and [Pricing](https://octen.ai/pricing) for rates.

## Get started

**Python**

```bash
pip install octen
```

```python
from octen import Octen

client = Octen(api_key="your-api-key")  # or set OCTEN_API_KEY

response = client.search.search(query="latest advances in solid-state batteries", count=5)
for r in response.results:
    print(r["title"], r["url"])
```

**TypeScript**

```bash
npm install @octen.ai/sdk
```

```ts
import Octen from '@octen.ai/sdk';

const client = new Octen({ apiKey: 'your-api-key' }); // or set OCTEN_API_KEY

const response = await client.search.search({
  query: 'latest advances in solid-state batteries',
  count: 5,
});
for (const r of response.data?.results ?? []) {
  console.log(r.title, r.url);
}
```

**MCP**: point any client that supports remote MCP at `https://mcp.octen.ai/mcp`, then sign in with OAuth or send your key in an `x-api-key` header. Other clients can run the server locally with `npx -y octen-mcp`.

## Official SDKs and tools

| Tool | Link | Install |
| - | - | - |
| Python SDK | [PyPI](https://pypi.org/project/octen/), [docs](https://docs.octen.ai/integrations/python-sdk) | `pip install octen` |
| TypeScript SDK | [octen-js](https://github.com/Octen-Team/octen-js) | `npm install @octen.ai/sdk` |
| Go SDK | [octen-go](https://github.com/Octen-Team/octen-go) | `go get github.com/Octen-Team/octen-go` |
| Rust SDK | [octen-rs](https://github.com/Octen-Team/octen-rs) | `cargo add octen` |
| MCP server | [octen-mcp](https://github.com/Octen-Team/octen-mcp) | `https://mcp.octen.ai/mcp` (hosted) or `npx -y octen-mcp` |
| CLI | [octen-cli](https://github.com/Octen-Team/octen-cli) | `npm i -g @octen.ai/cli` |
| Agent Skills | [octen-skills](https://github.com/Octen-Team/octen-skills) | `npx skills add Octen-Team/octen-skills` |

Integrations: [LangChain](https://github.com/Octen-Team/langchain-octen), [LlamaIndex](https://github.com/Octen-Team/llama-index-tools-octen), [Vercel AI SDK](https://github.com/Octen-Team/octen-js/tree/main/integrations/ai-sdk-tools), [n8n](https://github.com/Octen-Team/n8n-nodes-octen) and [Dify](https://github.com/Octen-Team/dify-plugin-octen). More are listed in the [documentation](https://docs.octen.ai/integrations/overview).

## Community

Questions and feedback: [Discord](https://discord.gg/Y3Yq5qxk7h) or support@octen.ai.
