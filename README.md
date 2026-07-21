# UX Audit

Tooling for running UX audits with Claude Code driving a real browser via the
[Playwright MCP server](https://github.com/microsoft/playwright-mcp).

## Setup

### 1. Playwright MCP server

This repo ships a project-scoped MCP config in [`.mcp.json`](./.mcp.json), so
any Claude Code session started in this directory picks up the `playwright`
server automatically (you'll be prompted to approve it on first use):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

> **Note:** the package is `@playwright/mcp` — the official, published
> Playwright MCP server. (`@anthropic-ai/mcp-server-playwright` does not exist
> on npm.)

Prefer a global install instead of the per-project config? Add the same
`mcpServers` block to `~/.claude/settings.json`, or register it with the CLI:

```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

Verify it launches:

```bash
npx -y @playwright/mcp@latest --help
```

### 2. Browsers

The MCP server drives Chromium/Firefox/WebKit via Playwright. Install the
browsers once:

```bash
npx playwright install
```

In CI or headless/remote environments where Chromium is already provisioned,
point Playwright at it instead of downloading (e.g.
`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`) and pass `--headless` to the
server.

## Usage

Start Claude Code in this directory and ask it to audit a URL — it will use the
`playwright` tools (navigate, snapshot, click, screenshot, etc.) to inspect the
page and report UX findings.

Handy server flags (`npx @playwright/mcp@latest --help` for the full list):

| Flag | Purpose |
| --- | --- |
| `--headless` | Run the browser without a visible window (CI/remote). |
| `--browser <chrome\|firefox\|webkit\|msedge>` | Choose the browser engine. |
| `--viewport-size <w,h>` | Set the viewport, e.g. `--viewport-size 1280,720`. |
| `--device <device>` | Emulate a device, e.g. `--device "iPhone 15"`. |
| `--caps vision,pdf` | Enable extra capabilities (screenshots-as-vision, PDF). |
