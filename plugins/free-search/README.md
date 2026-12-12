# free-search

free-search is a zero-config Claude Code plugin for web search, page fetch, and live engine health probes. It ships an MCP server (`@free-search/mcp`, stdio via `npx -y`) plus a `consensus-search` skill — no API key, no account, works with any model.

Repository: https://github.com/terry2010/claude-free-search

## Why it is useful

- Searches the web across 25 keyless engines (Bing, DuckDuckGo, Exa, Tavily, Brave-compatible endpoints and more) with failure-aware fallback — when one engine rate-limits, the next answers automatically
- `engine:"all"` consensus fan-out queries every usable engine in parallel for high-confidence results
- `fetch` turns any URL into clean markdown; `probe` reports live per-engine health so you always know which engines work right now
- Zero configuration: no sign-up, no API keys, no env vars required

## Install

Run these commands in Claude Code:

```text
/plugin marketplace add terry2010/claude-free-search
/plugin install free-search@free-search
```

## Notes

- Open source and MIT licensed
- MCP tools: `search`, `fetch`, `probe` (bare names via `FS_TOOL_*` env contract)
- Plugin declares `network.hosts` for all upstream endpoints; validated with `claude plugin validate --profile directory --strict`
- Current version: 0.3.15
