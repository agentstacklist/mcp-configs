# Analytics MCP Servers

5 verified official MCP servers in this category, verified by AgentStackList against vendor docs and MCP spec 2026-07-28.

Full directory: https://agentstacklist.com/mcp-servers/

## Amplitude

Amplitude's official plugin turns Claude Code, Cursor or Codex into a product analyst. The hosted MCP server at mcp.amplitude.com/mcp connects over OAuth and lets the agent query funnels, build charts and dashboards, read experiment...

- Official site: https://amplitude.com
- AgentStackList profile: https://agentstacklist.com/tools/amplitude/

```bash
/plugin install amplitude@claude-plugins-official
```

## Fullstory

Connect Claude to Fullstory to query behavioral analytics, session replays, and customer experience insights.

- Official site: https://www.fullstory.com
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```bash
/plugin install fullstory@claude-plugins-official
```

## Plausible

No official MCP; Plausible docs point to a community server (getsentry/plausible-mcp)

- Official site: https://plausible.io
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

Setup snippet: see the verified list at https://agentstacklist.com/mcp-servers/

## PostHog

Access PostHog analytics, feature flags, experiments, error tracking, and insights directly from Claude Code.

- Official site: https://posthog.com
- AgentStackList profile: https://agentstacklist.com/tools/posthog/

```bash
/plugin install posthog@claude-plugins-official
```

## Tinybird

Tinybird is a real-time analytics platform over ClickHouse. Its remote MCP server lets an AI agent query a Workspace, call published API Endpoints, and turn questions into SQL, with agent skills via npx.

- Official site: https://www.tinybird.co
- AgentStackList profile: https://agentstacklist.com/tools/tinybird/

```bash
claude mcp add tinybird --scope user --transport http "https://mcp.tinybird.co?token=<redacted>"
```
