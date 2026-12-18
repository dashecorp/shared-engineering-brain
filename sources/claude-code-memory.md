---
id: source/claude-code-memory
type: source
title: "Claude Code memory page"
summary: "How Claude Code loads CLAUDE.md and AGENTS.md files, their order, imports and size limits, and where its auto memory lives."
aliases: [claude code memory, claude.md, claude code agents.md]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/memory
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/memory.md
extract: "The Markdown version gives the instruction file locations and load order, the AGENTS.md table and its setting, the @path import rule and its hop limit, the external import approval, the auto memory default and storage path, the MEMORY.md load limit, and the per-file size limits."
verify: "The compaction rows are compared with the context window page. No second vendor page gives the load order."
cadence: weekly
watch_for: "The AGENTS.md rules changed in 2.1.277, 2.1.281 and 2.1.285; the page names each version. The per-file limit depends on the context window and the model."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/memory.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
