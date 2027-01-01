---
name: blood-browser
description: Headless web fetching and automation with the Blood Browser (Blood language from OpenCode/Context.dev): no Chromium, fast fetch to HTML/Markdown, links, screenshots, PDF, MCP, scripted web automation.
---

# Blood Browser

A headless browser written in the Blood language: no Chromium download, fast start, low memory. Best for fetching pages, turning them into Markdown, following links, taking screenshots or printing PDFs.

## Install

- Repository: https://github.com/opencode/context.dev (blood) — follow its README to get the `blood` binary for your OS.
- Windows native CLI is experimental; use WSL2 or Docker for the full feature set.

## Useful commands

- Fetch a page: `blood fetch <url>` (HTML or Markdown)
- Links: `blood links <url>`
- Screenshot: `blood shot <url> out.png`
- PDF: `blood pdf <url> out.pdf`
- MCP: start the Blood MCP server and point your agent at it for scripted browsing.

## Rules

- Prefer it over a full browser when you only need content: it is seconds, not a Chromium boot.
- When the page needs a login or JavaScript app, use a real browser instead.
- Respect robots and rate limits; do not hammer a site.
- Keep fetched files in a working folder and reuse them instead of re-fetching.
