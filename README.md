# Penpot Plugin for Antigravity

> **Unofficial, community-maintained plugin** by [GuenoleK](https://github.com/GuenoleK) ([Dreambel Tech](https://github.com/dreambel-tech)). Not affiliated with or endorsed by Kaleidos Open Source S.L.

Connect [Google Antigravity](https://antigravity.google) to your [Penpot](https://design.penpot.app/) design files to inspect layers, components, and design tokens, export visuals for design-to-code workflows, and create or edit designs live via Penpot's official MCP server.

## Install

```bash
agy plugin install https://github.com/dreambel-tech/antigravity-penpot
```

After installation:

1. On [design.penpot.app](https://design.penpot.app), go to **Your account → Integrations** and enable **Penpot MCP**.
2. In Antigravity, open **Customizations → Installed → MCP Servers** *(restart Antigravity App if the newly installed plugin does not appear immediately; use the **Installed** page's MCP Servers section rather than the plugin detail tab if it shows Starting...)* and click **Authenticate** next to `penpot-community_mcp`.
3. Open your target design file in Penpot and keep its browser tab active while working with Antigravity.

> Uses the `penpot-community` plugin ID so it will never collide with any future official Penpot plugin.

### Alternatives

#### Static MCP Key (`userToken`) or Self-Hosted Penpot
If you run a self-hosted Penpot instance or prefer a static MCP key over OAuth, update `mcp_config.json`:

```json
{
  "mcpServers": {
    "mcp": {
      "serverUrl": "https://design.penpot.app/mcp/stream?userToken=${PENPOT_MCP_KEY}",
      "variables": [
        {
          "name": "PENPOT_MCP_KEY",
          "title": "Penpot MCP Key",
          "description": "MCP key generated in Penpot under Your account -> Integrations -> Penpot MCP.",
          "link": "https://design.penpot.app"
        }
      ]
    }
  }
}
```

#### Local Penpot MCP Server
If you run Penpot's local MCP server (`npx -y @penpot/mcp@latest`), point `serverUrl` to `http://localhost:4401/mcp` and load `http://localhost:4400/manifest.json` from Penpot's Plugins menu.

## What's Included

| Component | Description |
| --- | --- |
| **MCP Server (`penpot-community_mcp`)** | Connects to Penpot's official hosted Streamable HTTP MCP server (`https://design.penpot.app/mcp/stream`) with native OAuth 2.0 (CIMD/DCR + PKCE). |
| **Skill (`/penpot`)** | Guides session orientation (`high_level_overview`, `penpot_api_info`), design-to-code inspection & exports (`export_shape`), and live canvas/token editing (`execute_code`, `import_image`). |
| **Rules (`rules/AGENTS.md`)** | Requires API verification before mutations, confirmation before destructive/bulk edits, and blocks unsolicited `submit_feedback` calls or secret leaks. |

## Requirements

- [Antigravity](https://antigravity.google) (App, CLI, or IDE)
- A Penpot account (`https://design.penpot.app`) with **Penpot MCP** enabled
- Zero local runtime dependencies (pure remote HTTPS MCP configuration)

## Example Prompts

- *"Inspect the active Penpot page structure, components, and design tokens"*
- *"Export the selected Penpot board and implement it in clean frontend code"*
- *"Create or update a color, typography, and spacing token set in my open Penpot file"*

## Security

See [SECURITY.md](./SECURITY.md) for OAuth credential handling, zero-local-code architecture, and vulnerability reporting.

## License & Legal Disclaimer

Licensed under the [MIT License](./LICENSE).

- **Trademarks**: "Penpot" is a trademark of Kaleidos Open Source S.L. "Antigravity" is a trademark of Google LLC. All trademarks, service marks, and product names are the property of their respective owners.
- **No Affiliation**: This repository is an independent open-source project and is not affiliated with, endorsed by, sponsored by, or officially supported by Kaleidos Open Source S.L. or Google LLC.
- **Icon**: The bundled `assets/logo.svg` is an original geometric icon created for this plugin under the MIT License and is not an official Penpot trademark.
- **Third-Party Terms**: Your use of Penpot's official hosted MCP server is subject to Penpot's own Terms of Service and Privacy Policy.
