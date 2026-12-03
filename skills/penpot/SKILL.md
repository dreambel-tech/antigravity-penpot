---
name: penpot
description: >-
  Inspect, export, and edit Penpot design files, pages, layers, components,
  styles, and design tokens via Penpot's official MCP server. Use whenever the
  user asks to read a Penpot design, translate a Penpot screen to code, audit
  or create design tokens, or build/modify elements in an open Penpot file.
---

# Penpot Design & Code Integration

Use the bundled **`penpot-community_mcp`** server (`https://design.penpot.app/mcp/stream`, authenticated via OAuth 2.0) to work with live Penpot design files.

## How Penpot MCP Connects
- Penpot's MCP server talks to an **open Penpot design file** through the built-in MCP plugin running in the browser tab.
- The user must have the target file open in `design.penpot.app` (with **Penpot MCP** enabled in Account Settings → Integrations) and keep the tab awake/unfrozen while tools run.
- If multiple files/tabs are open, ask for or select the right session ID (available in Penpot's toolbar under **MCP → Copy session ID**).

## Core Workflows

### 1. Understand the file before acting
1. Call `high_level_overview` first to orient yourself in the connected Penpot session and see pages, boards, and available helpers.
2. Before writing any non-trivial Plugin API snippet, call `penpot_api_info` to look up exact method names and signatures rather than guessing.

### 2. Design-to-code
1. Inspect target boards, layout properties (Flex/Grid, padding, gap, sizing), typography, and design tokens via `execute_code`.
2. Call `export_shape` to capture a visual reference of the board or component before and after implementing it in code.
3. Map Penpot design tokens into CSS custom properties / theme tokens first, then implement components matching spacing, hierarchy, and responsive rules.

### 3. Design editing & token management
1. Read existing tokens, styles, and page structure first so new elements follow the file's conventions.
2. Execute targeted, idempotent Plugin API scripts via `execute_code` (and `import_image` when placing raster assets).
3. After modifying the canvas, call `export_shape` on the updated board to visually verify alignment, text overflow, and contrast.

## Safety & Troubleshooting
- **Confirm major edits**: Before deleting shapes/pages, replacing token sets, or doing large restructures, summarize the planned changes and confirm with the user unless they explicitly requested that exact operation.
- **Never call `submit_feedback` unprompted**: It emails the Penpot instance operators with the user's name and email; only invoke it when explicitly requested.
- **Unauthorized / stuck on Starting**: Direct the user to **Customizations → Installed → MCP Servers** and click **Authenticate** next to `penpot-community_mcp`, and make sure **Penpot MCP** is enabled under **Account Settings → Integrations** on `design.penpot.app` with their design file open.
- **Tab suspended / stale heartbeat**: Ask the user to focus or reload their Penpot browser tab so the MCP plugin reconnects.
