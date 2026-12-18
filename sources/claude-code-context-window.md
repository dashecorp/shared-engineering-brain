---
id: source/claude-code-context-window
type: source
title: "Claude Code context window page"
summary: "What Claude Code loads into the context window and which instructions, memory and skills reload after a compact."
aliases: [claude code compaction, claude code context window]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/context-window
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/context-window.md
extract: "The table under the heading What survives compaction gives, per mechanism, whether it reloads from disk, reloads on demand or is summarised; the lines after it say how invoked skill bodies come back."
verify: "Compared with the troubleshooting section on lost instructions after /compact in the memory page."
cadence: weekly
watch_for: "The table lists mechanisms by name; a new row is a new fact about what reloads."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/context-window.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
