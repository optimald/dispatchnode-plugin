# DispatchNode plugin

Connect an AI assistant to your DispatchNode account: review calls answered by the AI voice agent, work the callback queue, look up jobs and customers, and route unmatched lead-network calls to partners. Every tool is scoped to **your organization only**, and the plugin exposes no platform or super-admin tools.

## Install

**Claude Code**

```
/plugin marketplace add optimald/dispatchnode-plugin
/plugin install dispatchnode@dispatchnode
```

**Cursor**: install from cursor.directory, or add the server to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "dispatchnode": { "url": "https://www.dispatchnode.com/api/mcp" } } }
```

**Any MCP client (Claude, ChatGPT, others)**: add a custom connector with the URL `https://www.dispatchnode.com/api/mcp`.

The first time you use it, sign in with your DispatchNode account and approve access.

## Sign-in

OAuth 2.1 + PKCE is handled by **Clerk** (DispatchNode is the resource server only). Discovery:

1. `/.well-known/oauth-protected-resource/api/mcp` → Clerk issuer (CIMD + PKCE S256)
2. `/.well-known/oauth-authorization-server` (Clerk metadata)
3. `/.well-known/mcp/server-card.json`
4. Prose: [`/auth.md`](https://www.dispatchnode.com/auth.md)

Scopes: `dn:read` for read tools and `dn:write` for write tools, plus standard OpenID scopes. Organization membership and role are enforced server-side.

After connecting: if you belong to one organization it is selected automatically. If you belong to several, ask the assistant to list your organizations and switch to one (`list_orgs` → `set_organization`).

**Revoke access** from your Clerk account → Connected applications, or revoke optional `dnk_` keys in the dashboard. Logout: https://www.dispatchnode.com/logout

## Tools (OAuth / marketplace)

| Tool | Notes |
|------|--------|
| `list_orgs` | Your memberships (excludes platform admin org) |
| `set_organization` | Bind active tenant (header / session sticky) |
| `list_calls` / `get_call` / `call_stats` | Call review; ghost filter; PII masked by role |
| `list_callbacks` / `update_callback` | Work callbacks |
| `list_unmatched_calls` / `list_partners` / `get_partner` | Lead-network partners |
| `list_jobs` / `list_customers` | Read |
| `get_agent_config` / `list_prompt_revisions` | Read-only |
| `update_job` / `update_partner_notes` | Role-gated destructive |

Prompt and agent **writes** are not available over MCP. Payment data is never returned.

## Safety

- Tenant isolation: membership check on every org-scoped call
- No `SUPERADMIN_ORG_ID` / platform-wide scope
- Caller PII masked unless role allows
- Rate limits + audit log on `tools/call`

## Support

- Email: support@dispatchnode.com
- Auth: https://www.dispatchnode.com/auth.md
- Docs: https://www.dispatchnode.com/docs/mcp
- Privacy: https://www.dispatchnode.com/privacy
- Terms: https://www.dispatchnode.com/terms

## License

Proprietary — Slick Rock Holdings, LLC.
