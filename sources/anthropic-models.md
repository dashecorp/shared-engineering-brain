---
id: source/anthropic-models
type: source
title: Anthropic models overview and model pages
summary: "Claude models with API ids, context window, maximum output, modalities and release dates, from the overview and each model page."
aliases: [claude models overview, anthropic models]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/models/overview
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/models/overview.md
extract: "The All models table of the overview gives each model, its context window and its maximum output (K is 1,000 and M is 1,000,000 tokens). Each model linked from that table has a page such as /docs/en/models/opus-5-5/overview.md, whose Markdown gives the Claude API model id, the Released line with the release date, the row headed Input → output (the modalities) and the batch output limit. Retired models have no page; their ids come from the deprecations page."
verify: "Context window, maximum output and base prices are compared with the pricing page and the pinned Models.dev snapshot, release dates with its release_date. The provider page wins a disagreement."
cadence: hourly
watch_for: "The older path /docs/en/about-claude/models/overview redirects here. Model pages state text and image input; Models.dev also lists pdf, which these pages do not state. The Models API that lists models needs an API key and was not used. One page request failed once with a connection reset and succeeded on retry."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-24"
provenance:
  - change: "2026-12-24"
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

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the overview's Markdown version returns text/markdown.
2. The All models table gives the model set and, per row, the context window and the maximum output.
3. Every model page linked from that table is requested the same way: 18 pages on 2026-11-11, 19 on 2026-12-23.
4. From each page: the Model ID line, the Released line (a date written as Month D, YYYY), the row headed Input → output under Capabilities, and the Max output rows.
5. The three retired models in the table (Opus 4.1, Opus 4, Sonnet 4) have no page, so their release dates stay unknown. On 2026-12-23 Sonnet 4.5 is retired too: its page is no longer linked, and its address redirects to the deprecations page. Its record keeps the snapshot of 2026-11-11 for the facts of that page.

Snapshot, byte for byte: one block per page, first the index page `https://platform.claude.com/docs/en/models/overview.md`, then the model pages `https://platform.claude.com/docs/en/models/SLUG/overview.md` for SLUG in fable-5-2, fable-5-1, fable-5, mythos-5-2, mythos-5-1, mythos-5, opus-5-5, opus-5, opus-4-8, opus-4-7, opus-4-6, opus-4-5, sonnet-5-5, sonnet-5, sonnet-4-6, sonnet-4-5, haiku-5-5 and haiku-4-5 (18 pages on 2026-11-11; on 2026-12-23 the same list with opus-5-6 and sonnet-5-6 added and sonnet-4-5 left out, 19 pages), in ascending code-point order of their URLs. Each block is the characters `==>`, one space, the page URL, one LF and the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The blocks are joined with one LF, so one blank line separates them. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects. The requests of 2026-12-23 were made the same way with curl 8.7.1.
