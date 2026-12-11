# Background Jobs MCP Servers

3 verified official MCP servers in this category, verified by AgentStackList against vendor docs and MCP spec 2026-07-28.

Full directory: https://agentstacklist.com/mcp-servers/

## Inngest

Vendor-published Claude Code plugin (skills + Cloud MCP) plus local Dev Server MCP; not in Anthropic's marketplace

- Official site: https://www.inngest.com
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```bash
claude mcp add --transport http inngest-dev http://127.0.0.1:8288/mcp
```

## Trigger.dev

Official MCP server + skills with a one-line Claude Code installer; no official plugin (a community PR adding one, github.com/triggerdotdev/skills/pull/6, was closed without merging on 2026-10-19 UTC)

- Official site: https://trigger.dev
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

Setup snippet: see the verified list at https://agentstacklist.com/mcp-servers/

## Upstash QStash

Vendor plugin bundling skills (incl. upstash-qstash-js) + remote MCP with QStash tools

- Official site: https://upstash.com/qstash
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```bash
/plugin marketplace add upstash/skills /plugin install upstash@upstash
```
