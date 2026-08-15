# Instalação rápida

Processos TJ (Tribunal de Justiça) é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_tj_processos`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Processos TJ (Tribunal de Justiça)` / `https://api.mcp.ai/p_tj_processos`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "tj_processos": { "type": "http", "url": "https://api.mcp.ai/p_tj_processos" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tj_processos&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90al9wcm9jZXNzb3MifQ==)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "tj_processos": { "url": "https://api.mcp.ai/p_tj_processos" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=tj_processos&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tj_processos%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "tj_processos": { "type": "http", "url": "https://api.mcp.ai/p_tj_processos" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_tj_processos
```

Dúvidas? [tj_processos@mcp.ai](mailto:tj_processos@mcp.ai)
