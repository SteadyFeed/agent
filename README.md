# SteadyFeed for AI agents

Post to a brand's Instagram from Claude, Claude Code, Cursor, Codex and other agents. You say what to post about; SteadyFeed writes and designs the post in the brand's voice and look, checks it, and schedules it. Posts wait for the brand's OK unless the brand lets them go out on their own.

Everything here points at one MCP server, `https://steadyfeed.app/api/mcp`. Agents that support OAuth sign in to SteadyFeed, so there is no key to paste. Others use a key from Settings → Developers.

## Install

| Agent | How |
| --- | --- |
| Claude Code (plugin) | `claude plugin install steadyfeed --marketplace steadyfeed/agent` in your terminal, then `/mcp` in Claude Code to sign in |
| Codex (plugin) | `codex plugin marketplace add steadyfeed/agent && codex plugin add steadyfeed@steadyfeed`, then `codex mcp login steadyfeed` to sign in |
| Claude Code (server only) | `claude mcp add --transport http steadyfeed https://steadyfeed.app/api/mcp` |
| Codex (server only) | `codex mcp add steadyfeed --url https://steadyfeed.app/api/mcp`, then `codex mcp login steadyfeed` |
| Any coding agent (skill) | `npx skills add steadyfeed/agent` |
| Cursor | Add the server address above in Cursor Settings → MCP, then sign in when Cursor asks |
| Claude, ChatGPT, Gemini | Add a custom connector with the server address above |

Step-by-step guides for each agent: https://steadyfeed.ai/agents

## What's in here

- `skills/steadyfeed/SKILL.md`: the SteadyFeed skill (Agent Skills format).
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and `.mcp.json`: the Claude Code plugin, which Codex installs too.
- `.cursor-plugin/plugin.json` and `mcp.json`: the Cursor plugin.

Support: hello@steadyfeed.ai · Privacy: https://steadyfeed.ai/privacy
