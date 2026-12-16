---
id: source/openai-pricing
type: source
title: OpenAI API pricing page
summary: "OpenAI API list prices per model in USD: standard, batch, flex, fast and ultrafast tiers, short and long context, cache reads and writes."
aliases: [openai pricing, openai api pricing]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://developers.openai.com/api/docs/pricing
domains: [developers.openai.com]
feeds: [model, provider]
fetch:
  method: plain
  machine_readable: https://developers.openai.com/api/docs/pricing.md
extract: "The Flagship models section of the Markdown version has tables per service tier: Standard, Batch, Flex (under the Batch heading), Fast and Ultrafast. Newer models have short-context and long-context columns (input, output, cached input, 30m write, 12h write; short context is up to 272K input tokens), older models input, output and cached input. A dash is no price. Standard and Batch give the standard lines; Flex, Fast and Ultrafast give their own lines."
verify: Each price is compared with the Text tokens table and multiplier notes of the model page and with the pinned Models.dev snapshot. This page wins a disagreement.
cadence: hourly
watch_for: "The address platform.openai.com/docs/pricing redirects here. The marketing page openai.com/api/pricing answered 403 to curl with its default user agent; no browser-like user agent was tried, as the recipe does not imitate a browser, and this developer page is the price source. The 12-hour cache write, regional uplifts and promotional end dates have no field. Multimodal, specialised and fine-tuning tables are outside the first fill."
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-16"
provenance:
  - change: "2026-12-16"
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

Scope of the first fill: the models listed both in the Flagship models section here and in the catalog of the models page. On 2026-11-11 that is 15 models. The 12 other flagship-table models (gpt-4o, gpt-4o-mini, gpt-4.1, gpt-4.1-mini, gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, gpt-5.1, gpt-5.4-nano, o3 and o3-pro) are deprecated but still served; they are outside the first fill and come in a follow-up fact change, since the deprecations page that dates them is already watched.

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the Markdown version returns text/markdown.
2. The Standard table gives input, cached_input_read, cached_input_write (the 30-minute write) and output for the short-context line, and the long-context columns for a second line conditioned on more than 272K input tokens.
3. The Batch table gives batch_input and batch_output of the same two lines.
4. The Flex, Fast and Ultrafast tables give one line per context range, without batch fields.
5. The 12-hour write is kept in the record body.

Run again on 2026-12-15 for model/openai/gpt-4o-mini-tts, with curl 8.7.1 and its default user agent: the Speech and transcription table, under the Multimodal models section, whose prices are per 1M tokens unless a row notes another unit. The Text row of a model gives input and its Audio row output. The Estimated cost column, a dash for that model, has no field.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://developers.openai.com/api/docs/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
