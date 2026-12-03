# Security Policy

## Architecture & Network Scope

This plugin executes **zero local code** and bundles **zero third-party dependencies**. It is a declarative Antigravity plugin pointing strictly to Penpot's official hosted MCP endpoint:

- **`https://design.penpot.app/mcp/stream`** — Authenticated via Antigravity's native OAuth 2.0 PKCE flow (tokens are managed locally by Antigravity).

## Credential Handling & Guardrails

- No MCP keys, access tokens, or secrets are stored in this repository.
- Penpot MCP only operates on design files that you actively open and connect in your Penpot browser session; it does not have direct access to your local filesystem.
- `rules/AGENTS.md` requires verifying Penpot Plugin API calls first, confirming before deleting pages/boards/components or overwriting token sets, and blocks unsolicited `submit_feedback` calls (which transmit your name and email to the Penpot instance operator).
- You can revoke access at any time from **Penpot → Your account → Integrations** or by signing out of `penpot-community_mcp` in Antigravity.

## Reporting a Vulnerability

If you discover a security issue in this plugin, please report it privately via [GitHub Security Advisories](https://github.com/dreambel-tech/antigravity-penpot/security/advisories/new) instead of opening a public issue.
