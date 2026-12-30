# KN SEO MCP Server

This MCP server is adapted from [MCPBook](https://github.com/tcsenpai/mcpbook) under the MIT License.

## Setup

```bash
cd mcp-server
cp .env.example .env
npm install
npm run build:clean
npm run start:http -- --port=3001
```

The server targets:

```text
https://tahakamranali.github.io/knseoindexer/
```

Health check:

```text
http://localhost:3001/health
```
