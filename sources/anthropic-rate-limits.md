---
id: source/anthropic-rate-limits
type: source
title: Anthropic API rate limits
summary: "Claude API rate limits per usage tier: requests, input tokens and output tokens per minute per model, batch limits and spend caps."
aliases: [claude rate limits, anthropic usage tiers]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/api/rate-limits
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/api/rate-limits.md
extract: "For each usage tier (Start, Build, Scale) the Messages API table gives RPM, ITPM and OTPM per model row; some rows cover several models that share one limit (footnotes 1 to 3). The Message Batches table gives the batch limits per tier and the Spend limits table the monthly spend cap per tier."
verify: "Compared within the page (tabs and footnotes) only; no second public source publishes these limits."
cadence: daily
watch_for: "The model schema has no field for rate limits, so the values are kept with the collection snapshot and are in no record yet. The Evaluation and Custom tiers publish no numbers."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-11-11"
provenance:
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version; the tables sit inside tab markup, one tab per tier.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/api/rate-limits.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
