---
id: source/claude-code-mcp
type: source
title: "Claude Code MCP page"
summary: "Claude Code as an MCP client: its transports, the configuration scopes and files, and the approval of project servers."
aliases: [claude code mcp]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/mcp
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/mcp.md
extract: "The four install options give the transports (HTTP, SSE, stdio, WebSocket); the scope table and its sections give where local, project and user servers are stored; the server status list gives the approval state of project servers."
verify: "No second vendor page."
cadence: weekly
watch_for: "SSE is marked deprecated. streamable-http is accepted as another name for http in the JSON configuration."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-18"
provenance:
  - change: "2026-12-18"
    written:
      by: writing-agent
      model: "claude-opus-5-5"
      effort: "unknown"
      harness: claude-code
      tokens:
        input: unknown
        cached_input: unknown
        output: unknown
      cost_usd_api_equivalent: "unknown"
      cost_basis: unknown
    reviewed:
      by: review-agent
      model: unknown
      effort: unknown
      harness: unknown
      verdict: approved
---

Recipe, as run on 2026-12-18: a plain HTTPS GET of the Markdown version returns text/markdown.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/mcp.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
