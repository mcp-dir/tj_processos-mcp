---
name: tj_processos-mcp
description: Skill da REST API do Processos TJ (Tribunal de Justiça) na MCP.AI: 1 endpoint em /api/tj_processos. Consulta processos no Tribunal de Justiça estadual por CPF, CNPJ, nome da parte, número do processo, grau e UF. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Processos TJ (Tribunal de Justiça) — REST API skill

Você tem acesso à **Processos TJ (Tribunal de Justiça)** REST API na MCP.AI.

> Consulta processos no Tribunal de Justiça estadual por CPF, CNPJ, nome da parte, número do processo, grau e UF. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/tj_processos
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/tj_processos/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cpf":"...","Cnpj":"...","NomeParte":"...","NumeroProcesso":"...","Grau":"...","Uf":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/tj_processos/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `tj_processos_consultar`

Consulta processos no Tribunal de Justiça estadual por CPF, CNPJ, nome da parte, número do processo, grau e UF. _(POST /api/tj_processos/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `Cnpj` | string | Sim | Parâmetro de consulta "Cnpj". |
| `NomeParte` | string | Sim | Parâmetro de consulta "NomeParte". |
| `NumeroProcesso` | string | Sim | Parâmetro de consulta "NumeroProcesso". |
| `Grau` | string | Sim | Parâmetro de consulta "Grau". |
| `Uf` | string | Sim | Parâmetro de consulta "Uf". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_tj_processos` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
