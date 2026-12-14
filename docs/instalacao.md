# Instalação detalhada

Prefeitura SP Indaiatuba: Certidão de Valor Venal é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_pref_sp_indaiatuba_valor_venal`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_pref_sp_indaiatuba_valor_venal` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_pref_sp_indaiatuba_valor_venal` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_pref_sp_indaiatuba_valor_venal` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.pref_sp_indaiatuba_valor_venal` (ou `servers.pref_sp_indaiatuba_valor_venal` no VS Code) do config do cliente e reinicie.
