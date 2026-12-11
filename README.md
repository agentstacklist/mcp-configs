# MCP Server Configs by AgentStackList

Copy-paste `.mcp.json` configs and CLI install snippets for **90 verified official MCP servers**, verified by AgentStackList against vendor docs and MCP spec 2026-07-28.

Browse the full, searchable directory with per-agent setup checks, scores, and profiles:

**[agentstacklist.com/mcp-servers](https://agentstacklist.com/mcp-servers/)**

Every server in this repo is an official, vendor-maintained MCP server. Entries link to their AgentStackList profile or to the verified list at https://agentstacklist.com/mcp-servers/, where you can see which agents each server was verified on (Claude Code, Cursor, Codex, GitHub Copilot, and Antigravity), its fit score, and the source documentation behind the setup snippet.

## How to use this repo

1. Find your category in the index below and open that file.
2. Copy the setup command or config snippet for the server you want.
3. Run the command, or paste the config into your agent's MCP config file (see the agent notes below).
4. Restart or reload your agent, then confirm the server's tools show up before you rely on them.

Snippets are reproduced exactly as verified. Where a snippet needs your own API key, token, or account URL, it keeps the vendor's placeholder, so swap in your own value and never commit a real secret to a public repo.

## Agent setup notes

### Claude Code

Project-scoped servers live in a `.mcp.json` file in your project root, using the standard `mcpServers` object. Many vendors also document a one-line CLI install, for example `claude mcp add ...`, which writes the config for you. The snippets in this repo use whichever form the vendor documents. After adding a server, restart Claude Code or run `/mcp` to check the connection.

### Cursor

Cursor reads MCP servers from `.cursor/mcp.json` in your project (or the equivalent global config in Cursor settings), using the same `mcpServers` JSON shape. Paste the server entry, save, and enable the server in Cursor's MCP settings if prompted.

### Codex

Codex reads MCP servers from `~/.codex/config.toml` (user level), where each server is a `[mcp_servers.<name>]` table with its command or URL. Convert a JSON snippet by moving the command, args, and env values into that table format, keeping values exactly as the vendor documents them.

### GitHub Copilot

In VS Code, Copilot reads workspace MCP servers from `.vscode/mcp.json`. Add the server entry there, then start or restart the server from the MCP controls in the editor and confirm its tools are listed in Copilot Chat agent mode.

### Antigravity

Google Antigravity reads MCP servers from `~/.gemini/config/mcp_config.json` (global), using the standard `mcpServers` JSON shape. Paste the server entry, save, and reload Antigravity so it picks up the new server.

A generic JSON entry looks like this (placeholders only, use the real verified snippet from the category files):

```json
{
  "mcpServers": {
    "<server-name>": {
      "command": "<command-from-the-verified-snippet>",
      "args": ["<args-from-the-verified-snippet>"]
    }
  }
}
```

Remote servers use a `url` field instead of `command` and `args`, exactly as shown in their verified snippet.

## Category index

- [AI APIs](servers/ai-apis.md) - 2 servers
- [Analytics](servers/analytics.md) - 5 servers
- [Auth](servers/auth.md) - 2 servers
- [Background Jobs](servers/background-jobs.md) - 3 servers
- [CI/CD](servers/ci-cd.md) - 3 servers
- [CMS](servers/cms.md) - 5 servers
- [CRM](servers/crm.md) - 5 servers
- [Database](servers/database.md) - 11 servers
- [Ecommerce](servers/ecommerce.md) - 2 servers
- [Email](servers/email.md) - 3 servers
- [Feature Flags](servers/feature-flags.md) - 1 server
- [Forms](servers/forms.md) - 2 servers
- [Hosting](servers/hosting.md) - 7 servers
- [Maps](servers/maps.md) - 2 servers
- [Monitoring](servers/monitoring.md) - 11 servers
- [Payments](servers/payments.md) - 8 servers
- [Productivity](servers/productivity.md) - 7 servers
- [Search](servers/search.md) - 2 servers
- [Storage](servers/storage.md) - 4 servers
- [Testing](servers/testing.md) - 4 servers
- [Vector Databases](servers/vector-db.md) - 1 server

Total: 90 verified official MCP servers across 21 categories.

## Verification

Each server was checked by AgentStackList against the vendor's own documentation and MCP spec 2026-07-28. Setup snippets come from that verified record. If a server has no snippet here, its category file points you to the verified profile instead of guessing a command.

Full directory: https://agentstacklist.com/mcp-servers/

## License

MIT. See [LICENSE](LICENSE).
