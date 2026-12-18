---
id: source/claude-code-changelog
type: source
title: "Claude Code changelog"
summary: "Release notes of Claude Code by version, newest first."
aliases: [claude code changelog, claude code releases]
status: current
observed_on: 2026-12-18
sources: []
links: []
unknowns: []
schema: 1
url: https://code.claude.com/docs/en/changelog
domains: [code.claude.com]
feeds: [harness]
fetch:
  method: plain
  machine_readable: https://code.claude.com/docs/en/changelog.md
extract: "The first bold version number after the introduction is the latest release, with its date on the next line."
verify: "The page says it is generated from the CHANGELOG.md of the anthropics/claude-code repository on GitHub."
cadence: daily
watch_for: "A large page, about 1.7 MB of Markdown; the whole page is hashed."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://code.claude.com/docs/en/changelog.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.
