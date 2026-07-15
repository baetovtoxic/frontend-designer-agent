# frontend-designer — Claude Code subagent

A Claude Code subagent that acts as a frontend designer-engineer: it opens the result in a real browser via Playwright MCP, looks at actual pixels, and iterates until the UI looks right — instead of writing markup blind.

## What it does

- Reproduces a design reference (URL / image / description) — extracts palette, composition, typography
- Picks one deliberate design direction per brief (Minimalist / SaaS-Product / Editorial / Brutalist / Luxe / Playful) instead of a generic "safe" look
- Mandatory visual feedback loop: build → screenshot → critique → fix, repeated until it matches the intent
- Checks mobile + desktop viewports
- Builds 3D scenes (React Three Fiber or plain Three.js) with performance budgeting
- Never deploys itself — always leaves the deploy step to a human

## Install

1. Make sure Playwright MCP is configured (project-level `.mcp.json` or global):
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest", "--headless", "--isolated"]
    }
  }
}
```
2. Copy `.claude/agents/frontend-designer.md` from this repo into your own project's `.claude/agents/` (project-scoped) or `~/.claude/agents/` (global, all projects).
3. Restart Claude Code — the agent shows up in `@frontend-designer` autocomplete.

## Use

```
@frontend-designer build a landing page for <product>, referencing <url/description>
```

The agent reads/writes/edits files, runs your dev server via Bash, and drives the browser via Playwright MCP tools (navigate, screenshot, snapshot, resize, evaluate, console, click, wait).

## Notes

- Section E ("Hard project rules") is intentionally generic here — no project-specific stack lock-in. Add your own project's stack/design-system constraints there if you want the agent to respect them.
- Model: `opus` (set in the frontmatter) — swap if you want a cheaper/faster default.
