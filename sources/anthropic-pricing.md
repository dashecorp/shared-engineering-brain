---
id: source/anthropic-pricing
type: source
title: Anthropic pricing page (Claude API)
summary: "Claude API list prices per model in USD: base input, cache writes and reads, output, batch, fast mode and prompt-length tiers."
aliases: [anthropic pricing, claude api pricing]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/about-claude/pricing
domains: [platform.claude.com]
feeds: [model, provider]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/about-claude/pricing.md
extract: "The Markdown version holds the Model pricing table (base input, 5m cache writes, 1h cache writes, cache hits, output; one row per model, two rows for a model priced by prompt length), the Batch processing table and the Fast mode table. Values are USD per million tokens; the dollar sign and the MTok unit are dropped and the number is kept as written. The footnotes and the Data residency and Long context sections give the conditions."
verify: "Base input and output are compared with the All models table of the models overview and with each model page; every price is compared with the pinned Models.dev snapshot. A disagreement is resolved in favour of this page and logged."
cadence: hourly
watch_for: "Footnotes set the cache-read multiplier per model (0.025x, 0.05x or 0.1x). The 1-hour cache write has no field in the model schema and is kept in the record body. US-only inference costs 1.1x, a multiplier rather than a listed price. The older address on docs.claude.com redirects here."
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
---

Scope of the first fill: every model in the Model pricing table, which is the same set as the All models table of the models overview, retired models included.

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the Markdown version returns text/markdown; no browser is needed.
2. Each row of the Model pricing table gives one standard price line: input (base input), cached_input_read (cache hits and refreshes), cached_input_write (the 5-minute write) and output.
3. The row of the same model in the Batch processing table gives batch_input and batch_output of that line.
4. A model priced by prompt length has two rows; each becomes its own line, with the row label as its condition.
5. The Fast mode table gives a fast line with input and output; its cache and batch fields stay null, as the page lists no such prices for fast mode. The text under the table can tie a price to one platform, as it does for Opus 5.6 on 2026-12-23; the line then names that platform as its surface instead of api.
6. The 1-hour cache write goes into the record body.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/about-claude/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects. The requests of 2026-12-23 were made the same way with curl 8.7.1.
