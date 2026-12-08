---
id: source/deepseek-pricing
type: source
title: DeepSeek models and pricing
summary: "DeepSeek API models with version, context length, maximum output, features and USD prices at peak and off-peak hours."
aliases: [deepseek pricing, deepseek models]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/quick_start/pricing
domains: [api-docs.deepseek.com]
feeds: [model, provider]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/quick_start/pricing.md
extract: "The Model Details table has one column per model: model version, context length, maximum output, features (Vision marks image input) and prices per million tokens for input on a cache hit, input on a cache miss and output, each at off-peak and peak hours. Footnote 2 defines the peak hours and footnote 1 the accepted legacy names."
verify: "Compared with the change log for model names and release dates, and with the pinned Models.dev snapshot."
cadence: hourly
watch_for: "Peak and off-peak prices are two price lines with the hours as their condition. Context length 1M and maximum output 384K are not exact counts; the exact output limit comes from the chat completion API reference, and the context window stays null. The Chinese page lists prices in CNY and is not watched. The list-models API needs a key."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version. The cache-miss input price is input, the cache-hit price cached_input_read, and the page has no cache write or batch price.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/quick_start/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
