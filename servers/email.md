# Email MCP Servers

3 verified official MCP servers in this category, verified by AgentStackList against vendor docs and MCP spec 2026-07-28.

Full directory: https://agentstacklist.com/mcp-servers/

## Postmark

Official MCP server (24 tools) but no Claude Code plugin or skills found

- Official site: https://postmarkapp.com
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```json
{"mcpServers":{"postmark":{"command":"npx","args":["-y","@activecampaign/postmark-mcp"],"env":{"POSTMARK_SERVER_TOKEN":"...","DEFAULT_SENDER_EMAIL":"...","DEFAULT_MESSAGE_STREAM":"outbound"}}}}
```

## Resend

Agent skills for working with Resend to send and receive emails - email API integration, agent inbox, CLI, React Email components, and deliverability best practices. Includes the Resend MCP server.

- Official site: https://resend.com
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```bash
/plugin install resend@claude-plugins-official
```

## Twilio

Twilio Skills provide procedural knowledge for AI coding agents - which APIs to use, in what order, and what to avoid. Covers SMS, Voice, WhatsApp, Verify, SendGrid, Compliance, and 30+ products.

- Official site: https://www.twilio.com
- AgentStackList verified list: https://agentstacklist.com/mcp-servers/

```bash
/plugin install twilio-developer-kit@claude-plugins-official
```
