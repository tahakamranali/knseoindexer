# KN SEO MCP Server

This MCP server is adapted from [MCPBook](https://github.com/tcsenpai/mcpbook) under the MIT License.

## Setup

Use Node.js 20 or 22 (the native SQLite dependency does not currently build on Node.js 26).

```bash
cd mcp-server
cp .env.example .env
npm install
npm run build:clean
```

The server reads `sitemap.xml` from the configured site and uses same-site URLs to seed its content crawl. The configured public site must be live for scraping to populate content:

```text
https://tahakamranali.github.io/knseoindexer/
```

For an MCP client using stdio, configure:

```json
{
  "mcpServers": {
    "kn-seo-indexer": {
      "command": "node",
      "args": ["/absolute/path/to/knseoindexer/mcp-server/dist/index.js"]
    }
  }
}
```

Or run the Streamable HTTP endpoint:

```bash
npm run start:http -- --port=3001
```

Health check:

```text
http://localhost:3001/health
```
