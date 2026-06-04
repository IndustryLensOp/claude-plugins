# IndustryLens — Claude plugin marketplace

One-click install of IndustryLens's [Model Context Protocol](https://modelcontextprotocol.io) servers
in Claude (Code, Desktop, and claude.ai), Cursor, and any MCP-aware AI agent.

## Add the marketplace

**Claude Code / CLI**
```
/plugin marketplace add IndustryLensOp/claude-plugins
/plugin install industrylens@industry-lens
```

**claude.ai (web)** — Customize → Personal plugins → Create plugin → **Add marketplace**, then paste:
```
https://github.com/IndustryLensOp/claude-plugins
```
(or the hosted manifest: `https://industry-lens.com/.well-known/claude-marketplace.json`)

## Plugins

| Plugin | Auth | Tools |
|---|---|---|
| `industrylens` | None (public) | `get_competitive_profile`, `list_competitor_moves`, `find_competitors`, `list_reports`, `get_report`, `list_comparisons`, `get_comparison`, `subscribe_to_newsletter` |
| `industrylens-account` | OAuth 2.1 (your IndustryLens account) | `list_competitors`, `get_battlecard`, `ask_industrylens`, `compare_competitors` |

The public tier shows facts about companies and the existence of strategic shifts — never any
customer's private data. Full per-account intelligence is in your IndustryLens account, from €59/month.

Landing page & full docs: https://industry-lens.com/mcp
