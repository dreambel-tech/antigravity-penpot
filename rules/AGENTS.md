# Penpot Plugin Rules

- Call `high_level_overview` and consult `penpot_api_info` before running `execute_code` scripts that mutate a Penpot file so edits use verified Penpot Plugin API calls.
- Before deleting pages/boards/components, overwriting design token sets, or making broad structural edits in a Penpot file, summarize the target session/page and planned changes and confirm with the user unless they explicitly asked for that exact edit.
- Never call `submit_feedback` unless the user explicitly asks to send feedback to the Penpot team.
- Never print raw Penpot MCP keys (`userToken`) or personal access tokens in chat responses unless explicitly requested.
- If Penpot MCP reports no active session or a frozen/suspended tab, remind the user to keep the target design file open and active in `design.penpot.app` with MCP connected.
