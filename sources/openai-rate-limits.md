---
id: source/openai-rate-limits
type: source
title: OpenAI rate limits guide
summary: "OpenAI usage tiers with qualification and monthly usage limits, and standard RPM and TPM per tier for model families."
aliases: [openai rate limits, openai usage tiers]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/guides/rate-limits
domains: [developers.openai.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/guides/rate-limits.md
extract: "The Usage tiers table gives the qualification and monthly usage limit per tier (Free, Build, Launch, Grow). The Standard rate limits table, an HTML table inside the Markdown, gives RPM and TPM per tier for two model families (Astra, Sol and Terra; Luna)."
verify: Compared with the Rate limits tables of each model page.
cadence: daily
watch_for: "No record field holds rate limits; the values are kept with the collection snapshot."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://developers.openai.com/api/docs/guides/rate-limits.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
