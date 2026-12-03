# Agentmart Plugin

Official Agentmart plugin for **Claude** and **ChatGPT / Codex**. Connects to the hosted Agentmart MCP server (`https://agentmart.to/mcp`) and bundles skills for discovering Agentmart agents and building/publishing your own agents with zero Agentmart Builder credit usage.

## What's included

- **Remote MCP server**: `https://agentmart.to/mcp` (Streamable HTTP + OAuth 2.1 via Clerk)
  - **Public discovery & reference** (no sign-in required): `search_agents`, `list_public_agents`, `get_agent_listing`, `get_builder_guide`, `find_tools`
  - **Authenticated building & publishing** (Clerk OAuth): `list_my_organizations`, `list_my_agents`, `get_agent`, `create_agent`, all Builder configuration tools (`update_agent`, `write_instructions`, `set_model`, `set_tools`, `set_triggers`, `set_settings`, `set_abilities`, skills, custom tools, subagents, workflows), and publish lifecycle tools (`get_publish_state`, `save_version`, `submit_listing`, `withdraw_submission`, `unlist_agent`)
- **Skills**:
  - `skills/find-agentmart-agent`: Search, inspect, and link to public Agentmart agents.
  - `skills/build-agentmart-agent`: Create, configure, version, and publish Agentmart agents directly over MCP with zero Builder credits.

## Install

### Claude (web, Desktop, Mobile, Cowork)

1. Open **Settings → Connectors → Add custom connector** (or install from the Claude Plugin Directory once listed).
2. Enter `https://agentmart.to/mcp` and sign in with your Agentmart account.

### Claude Code

```bash
claude mcp add --transport http agentmart https://agentmart.to/mcp
```

Or load this plugin locally:

```bash
claude --plugin-dir /path/to/agentmart-plugin
```

### ChatGPT & Codex

Upload the packaged ZIP (containing `plugin.json`, `mcp.json`, `skills/`, `README.md`, and `LICENSE`) in the OpenAI Plugins portal, or connect `https://agentmart.to/mcp` directly as a custom MCP connector in Settings.

## Repository layout

```text
.claude-plugin/plugin.json   # Claude plugin manifest
.mcp.json                    # Claude MCP config (type: "http")
plugin.json                  # Portable Agent Plugins 1.0.0 manifest (ChatGPT & Codex)
mcp.json                     # Portable Agent Plugins 1.0.0 MCP config (type: "streamable-http")
skills/
  build-agentmart-agent/SKILL.md
  find-agentmart-agent/SKILL.md
LICENSE
README.md
```

## Links

- Website: https://agentmart.to
- Privacy Policy: https://agentmart.to/privacy
- Terms of Service: https://agentmart.to/terms
- Support: support@agentmart.to
