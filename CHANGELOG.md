# Changelog

## 1.0.0

- Initial marketplace plugin: remote MCP at `https://www.dispatchnode.com/api/mcp`
- Clerk OAuth (CIMD/PKCE); per-tenant tools only
- Skills: review calls, daily volume, work callbacks, find partners for unmatched calls

## 1.1.0

- Single-organization users are selected automatically; skills only call `list_orgs` / `set_organization` when needed
- Claude Code marketplace (`.claude-plugin/`), root `.mcp.json`, and OpenAI plugin manifest (`plugin.json`)
