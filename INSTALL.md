# Instalação rápida

MCP.AI connector for QuickBooks Desktop é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_quickbooks_desktop`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `MCP.AI connector for QuickBooks Desktop` / `https://api.mcp.ai/p_quickbooks_desktop`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "quickbooks_desktop": { "type": "http", "url": "https://api.mcp.ai/p_quickbooks_desktop" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=quickbooks_desktop&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9xdWlja2Jvb2tzX2Rlc2t0b3AifQ==)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "quickbooks_desktop": { "url": "https://api.mcp.ai/p_quickbooks_desktop" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=quickbooks_desktop&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_quickbooks_desktop%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "quickbooks_desktop": { "type": "http", "url": "https://api.mcp.ai/p_quickbooks_desktop" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_quickbooks_desktop
```

Dúvidas? [quickbooks_desktop@mcp.ai](mailto:quickbooks_desktop@mcp.ai)
