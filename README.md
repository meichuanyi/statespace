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

## Community & Contributing

- **Discord**: Join our [community server](https://discord.gg/rRyM7zkZTf) for real-time help and discussions
- **X**: Follow us [@statespace_tech](https://x.com/statespace_tech) for updates and news
- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/statespace-tech/statespace/issues)

## License

MIT
