---
id: source/codex-config-advanced
type: source
title: "Codex advanced configuration page"
summary: "Advanced Codex settings, among them the two settings of project instructions discovery."
aliases: [codex advanced configuration, codex config advanced]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://learn.chatgpt.com/docs/config-file/config-advanced
domains: [learn.chatgpt.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://learn.chatgpt.com/docs/config-file/config-advanced.md
extract: "The section Project instructions discovery gives what project_doc_max_bytes and project_doc_fallback_filenames do."
verify: "Compared with the AGENTS.md page, which states the cap differently."
cadence: weekly
watch_for: "A long page; only the section Project instructions discovery is read."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://learn.chatgpt.com/docs/config-file/config-advanced.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
