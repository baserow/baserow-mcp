# Changelog

Each release is tagged `v<version>`, matching the version in every manifest. Publishing a GitHub release for the tag publishes `server.json` to the MCP Registry.

## 1.0.1 (unreleased)

Needs Baserow 3.0.0 or newer. The 1.0.0 notes say 2.4.3, but `/mcp` and sign-in first shipped in 3.0.0.

- The skills cover `undo` and `redo`, `search_row_comments`, `update_builder`, `update_data_source` and the data source filter tools, and no longer say that changes can't be undone.
- `baserow-basics` reads rows on with the `cursor` of `list_table_rows` and sorts them with `order_by`. Older servers still use `page`.
- The skills name the tool groups the way My settings → MCP server shows them.
- README: installing the ChatGPT plugin, no more `BASEROW_MCP_OAUTH_ENABLED`, and endpoint URLs are deprecated.
- The ChatGPT listing subtitle fits OpenAI's limit of 30 characters.

## 1.0.0 (2026-11-17)

Needs Baserow 2.4.3 or newer.

- New skills: `baserow-databases`, `baserow-automations`, `baserow-dashboards`, `baserow-app-builder` and `baserow-workspace`, for the database, automation, dashboard, application builder, search, row comment and audit log tools.
- `baserow-basics` covers rows, the shared error format and undo, and tells users to turn missing tools on with Edit tools under My settings → MCP server.
- README and listing descriptions cover the new tools, tool groups and Edit tools.

## 0.1.1 (2026-10-16)

- Baserow MCP server for Claude, ChatGPT, Codex, Cursor, VS Code, GitHub Copilot, Gemini CLI and other agents, with the `baserow-basics` skill.
- Claude Code asks for the server URL, so it works with self-hosted Baserow.
- `server.json` for the MCP Registry, with a remote for baserow.io and one for self-hosted hosts.
