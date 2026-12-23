---
id: source/anthropic-deprecations
type: source
title: Anthropic model deprecations
summary: "Lifecycle of Claude models on Anthropic-operated platforms: active, deprecated or retired, with deprecation and retirement dates."
aliases: [claude model deprecations, anthropic retirements]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/about-claude/model-deprecations
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/about-claude/model-deprecations.md
extract: "The Model status table gives, per API model name, the current state (Active, Deprecated or Retired), the deprecation date and the tentative retirement date. Active maps to lifecycle active. A date written as Not sooner than DATE is a commitment, not an announced retirement, so retires_on stays null and the date is kept in the record body. The Deprecation history sections confirm the dates and name the replacements."
verify: "Each state and date is compared with the deprecation history on the same page, with the state banner of each model page (Latest, Legacy, Deprecated, Verification required) and with the pinned Models.dev snapshot."
cadence: hourly
watch_for: "The deprecation date has no field in the model schema and is kept in the record body. The dates apply to Anthropic-operated platforms; partner clouds set their own."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-23"
provenance:
  - change: "2026-12-23"
    written:
      by: writing-agent
      model: "claude-opus-5-6"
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
  - change: "2026-11-11"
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version, then the Model status table row of each model id. A model page banner of Legacy is still Active in this table, and the table decides the lifecycle.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/about-claude/model-deprecations.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects. The requests of 2026-12-23 were made the same way with curl 8.7.1.
