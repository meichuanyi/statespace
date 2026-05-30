<br>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/statespace-tech/statespace/main/images/header_light.png" />
    <img src="https://raw.githubusercontent.com/statespace-tech/statespace/main/images/header_dark.png" alt="Statespace" width="375" />
  </picture>
</div>

<div align="center">

<br>

[![CI](https://github.com/statespace-tech/statespace/actions/workflows/ci.yml/badge.svg)](https://github.com/statespace-tech/statespace/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/%40statespace-tech%2Fstatespace?style=flat-square&color=CB3837)](https://www.npmjs.com/package/@statespace-tech/statespace)
[![License](https://img.shields.io/badge/license-MIT-007ec6?style=flat-square)](LICENSE)
[![Discord](https://img.shields.io/discord/1323415085011701870?label=Discord&logo=discord&logoColor=white&color=5865F2&style=flat-square)](https://discord.gg/rRyM7zkZTf)
[![X](https://img.shields.io/badge/Statespace-black?style=flat-square&logo=x&logoColor=white)](https://x.com/statespace_tech)

</div>

---

**Website: [https://statespace.com](https://statespace.com/)**

---

Search Markdown and .txt pages from [llms.txt](https://llmstxt.org/) sites. Available as a CLI, SDK, MCP server, and agent skill.

## Installation

```bash
npm install @statespace-tech/statespace
```

## Query syntax

Plain queries search across all sites:

```
mcp server setup
vector database embeddings
rate limiting middleware
oauth2 token refresh
websocket reconnection strategy
```

Scope a query to a specific site with `site: query`:

```
stripe: webhook verification
supabase: edge functions auth
vercel: edge middleware caching
mistral.ai: function calling               # match by domain
docs.aws.amazon.com: s3 presigned urls     # match by subdomain
```

Use quotes for exact phrase matching:

```
"context window limit"
vector database "semantic search"
stripe: "webhook signature verification"
```

## CLI

Search documentation from the command line: `npx @statespace-tech/statespace search <query> [options]`

```bash
npx @statespace-tech/statespace search "mcp server setup"
npx @statespace-tech/statespace search "stripe: webhook verification" --limit 5
npx @statespace-tech/statespace search "redis connection pooling" --limit 10 --offset 3
npx @statespace-tech/statespace search "anthropic: tool function calling" --limit 5 --human
```

| Flag           | Short | Default | Max  | Description                           |
| -------------- | ----- | ------- | ---- | ------------------------------------- |
| `--limit <n>`  | `-l`  | `10`    | `50` | Max results to return                 |
| `--offset <n>` | `-o`  | `0`     | —    | Results to skip (for pagination)      |
| `--human`      | —     | —       | —    | Human-readable output instead of JSON |

## SDK

Import and call `search()` directly from TypeScript or JavaScript.

```typescript
import { search } from '@statespace-tech/statespace';

const results = await search("mcp server setup");
const results = await search("stripe: webhook verification", { limit: 5 });
const results = await search("redis connection pooling", { limit: 10, offset: 3 });
```

## MCP

Add to your MCP config to expose a `search` tool to your agents:

```json
{
  "mcpServers": {
    "statespace": {
      "command": "npx",
      "args": ["@statespace-tech/statespace", "mcp"]
    }
  }
}
```

## Agent skill

See [SKILL.md](SKILL.md)

## Requirements

Node.js 18+

## FAQ

### What is Statespace?

Statespace is a search tool for [llms.txt](https://llmstxt.org/) sites. It enables searching across Markdown and .txt documentation pages from multiple sites, available as CLI, SDK, MCP server, and agent skill.

### What is llms.txt?

llms.txt is a standardized format for making documentation accessible to LLMs. Sites that implement llms.txt expose their content in a structured way that can be efficiently searched and consumed by AI agents.

### How does Statespace search work?

Statespace indexes documentation from llms.txt-enabled sites and provides:
- Plain queries across all indexed sites
- Site-scoped queries (`site: query` syntax)
- Exact phrase matching with quotes
- Pagination with `--limit` and `--offset` flags

### What are the key features?

| Feature | Description |
|---------|-------------|
| CLI | Command-line search with `npx @statespace-tech/statespace search` |
| SDK | TypeScript/JavaScript API with `search()` function |
| MCP Server | Model Context Protocol integration for AI agents |
| Agent Skill | Built-in skill for agent workflows |
| Query Syntax | Plain, site-scoped, and exact phrase matching |
| Pagination | Limit and offset for result control |

### How do I use Statespace with MCP clients?

Add to your MCP config:
```json
{
  "mcpServers": {
    "statespace": {
      "command": "npx",
      "args": ["@statespace-tech/statespace", "mcp"]
    }
  }
}
```
Works with Claude Desktop, Cursor, VS Code MCP, and other MCP-compatible clients.

### What sites are indexed?

Statespace searches across all sites that implement llms.txt. You can scope queries to specific sites using `site:` prefix:
- `stripe:` for Stripe docs
- `supabase:` for Supabase docs
- `vercel:` for Vercel docs
- `mistral.ai:` for Mistral docs
- `docs.aws.amazon.com:` for AWS docs

### How do I contribute?

See the [Community & Contributing](#community--contributing) section for ways to get involved.

## Community & Contributing

- **Discord**: Join our [community server](https://discord.gg/rRyM7zkZTf) for real-time help and discussions
- **X**: Follow us [@statespace_tech](https://x.com/statespace_tech) for updates and news
- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/statespace-tech/statespace/issues)

## License

MIT