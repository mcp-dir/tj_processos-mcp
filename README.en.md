# Processos TJ (Tribunal de Justiça)

### Processos TJ (Tribunal de Justiça) for Claude, ChatGPT and AI agents

Looks up cases in the state Court of Justice by CPF, CNPJ, party name, case number, instance, and state. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Processos TJ (Tribunal de Justiça)`, URL `https://api.mcp.ai/p_tj_processos`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tj_processos&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90al9wcm9jZXNzb3MifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=tj_processos&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tj_processos%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_tj_processos
```

---

## 1 tool

| Tool | Description |
|---|---|
| `tj_processos_consultar` | Consulta processos no Tribunal de Justiça estadual por CPF, CNPJ, nome da parte, número do processo, grau e UF. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_tj_processos` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
