# Kasona for the ChatGPT plugin directory

Submission package for platform.openai.com/plugins (OpenAI org "Elvision Analytics GmbH", business-verified).
Format: portable plugin (`plugin.json` + `mcp.json` at the ZIP root), per https://developers.openai.com/plugins/deploy/submission

- `plugin.json`: listing (`extensions.com.openai.interface`) and the 5 positive and 3 negative review test cases
- `mcp.json`: https://mcp.kasona.ai/mcp with OAuth and dynamic client registration (endpoints from the server's `.well-known/oauth-authorization-server`)
- `skills/`: copy of `plugin/kasona/skills` (keep both in sync)
- `assets/icon.png`: 512 px compass logo from kasona.ai

Build the ZIP (the files must sit at the ZIP root):

    cd chatgpt && rm -f ../kasona-chatgpt-plugin.zip && zip -rqX ../kasona-chatgpt-plugin.zip plugin.json mcp.json skills assets -x '*.DS_Store'

Still open before submitting: demo video URL (`review.demo_recording_url`), reviewer account in the dashboard, domain challenge file at `https://mcp.kasona.ai/.well-known/openai-apps-challenge`, tool hints (`readOnlyHint`, `destructiveHint`, `openWorldHint`) on every MCP tool, category name check.
