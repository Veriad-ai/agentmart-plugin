---
name: build-agentmart-agent
description: Build, edit, version, and publish Agentmart AI agents directly through the Agentmart MCP server with zero Agentmart Builder credit usage. Use when the user asks to create, configure, inspect, update, or publish an Agentmart agent.
---

# Build an Agentmart agent

Use the connected `agentmart` MCP server (`https://agentmart.to/mcp`) to create and edit agents directly on Agentmart. Every mutation writes straight to the agent config without invoking the Agentmart Builder LLM or spending Builder credits.

## Before writing config

Always pull the live platform guides first so model IDs, abilities, and rules are never stale:

1. Call `get_builder_guide` with `topic: "overview"` (or no topic to list all available topics).
2. Read the specific guides relevant to the agent you are building (for example, instructions, skills, tools, triggers, settings, abilities, custom tools, subagents, or workflows).
3. If the agent needs connected-app integrations, call `find_tools` with a short search query to look up exact catalog tool names before calling `set_tools`.

## Creating or editing an agent

1. **Workspace selection**:
   - If the user belongs to multiple organizations, call `list_my_organizations` and pass the chosen `orgId` on authenticated calls.
   - To edit an existing agent, call `list_my_agents` and `get_agent` first so you preserve existing instructions, skills, and settings.
   - To create a new agent, call `create_agent`.
2. **Core setup**:
   - `update_agent`: set name, avatar, greeting, and metadata.
   - `write_instructions`: write clear, specific operating instructions.
   - `set_model`: pick a valid model from the live `get_builder_guide` reference (default to a fast model unless the task needs deeper reasoning).
   - `set_abilities`: enable built-in abilities such as web search or code execution.
   - `set_tools`, `set_triggers`, `set_settings`: wire connected-app tools, schedules/event triggers, and user-configurable settings as needed.
3. **Optional modular components**:
   - `write_skill` / `remove_skill` and `write_skill_file` / `remove_skill_file`: add reusable skills and supporting files only when a capability is complex enough to warrant its own module.
   - `write_custom_tool` / `remove_custom_tool`, `write_subagent` / `remove_subagent`, `write_workflow` / `remove_workflow`: add custom tools, subagents, or deterministic workflows when appropriate.

## Saving and publishing

1. Call `get_publish_state` to check the agent's current version and review status.
2. Call `save_version` to snapshot a draft without submitting for marketplace review.
3. Only call `submit_listing` when the user explicitly asks to publish or submit for review:
   - Provide a concise `tagline` and `description`, plus an author `note` for first-time submissions.
   - When updating an already-live agent, always provide fresh `releaseNotes` describing what changed.
   - If the agent uses custom PyPI packages in `run_code`, note that custom packages must be hash-locked in the Agentmart Builder before submission.
4. Use `withdraw_submission` or `unlist_agent` only when the user explicitly asks.

## After editing

Return the agent's Builder URL (`https://agentmart.to/agents/<agentId>/builder`) so the user can test it interactively in the Agentmart preview, along with a short summary of what changed.
