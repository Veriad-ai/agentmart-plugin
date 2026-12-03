---
name: find-agentmart-agent
description: Search and inspect public AI agents on the Agentmart marketplace via MCP. Use when the user asks to find an Agentmart agent, browse featured agents, compare listings, or check what an Agentmart agent can do.
---

# Find an Agentmart agent

Use the public read-only tools on the `agentmart` MCP server (`https://agentmart.to/mcp`). Discovery works without signing in.

## Workflow

1. **Search by need**: Call `search_agents` with a focused natural-language query describing the job the user wants done (and an optional `limit`).
2. **Browse featured listings**: If the user wants to explore generally or `search_agents` returns few matches, call `list_public_agents` to see featured and popular agents.
3. **Inspect details**: Call `get_agent_listing` with the `slug` or `agentId` for the top candidates so you can verify capabilities, creator info, and description before recommending.

## How to present results

- Recommend only agents returned by the MCP tools; never invent slugs or capabilities.
- For each recommended agent, include its name, a one-line summary of what it does, and its direct Agentmart link (`https://agentmart.to/a/<slug>`).
- If no existing agent fits well, offer to build a custom one using the `build-agentmart-agent` skill.
