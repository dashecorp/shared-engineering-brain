---
id: source/google-gemini-pricing
type: source
title: Gemini Developer API pricing
summary: "Gemini API prices per model in USD: free and paid tiers, standard, batch, flex and priority, prompt-length and dated price changes."
aliases: [gemini api pricing, google ai studio pricing]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/pricing
domains: [aistudio.google.com]
feeds: [model, provider]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/pricing.md
extract: "Each model has a section with tabs (Standard, Batch, Flex, Priority, sometimes Contributor), each a table of Feature, Free Tier and Paid Tier rows written as list items. The Input price, Output price and Context caching price rows are read. A cell may hold two prices for prompts up to and over 200K tokens, prices per input modality, or a price through a date and another from a later date. Free of charge on the free tier is a price of 0."
verify: "Compared with the pinned Models.dev snapshot; this page wins a disagreement."
cadence: hourly
watch_for: "The values are free text inside Markdoc tags, so the sensor only detects a change and an agent reads it. Cache storage per hour, audio input prices and the invite-only Contributor tier have no field. The former address on ai.google.dev redirects here."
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

Scope of the first fill: the text-output Gemini models that this page and the models page both list, 11 on 2026-11-11. Image, video, audio, live, speech, embedding, robotics, decision and Gemma sections are outside it.

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the Markdown version returns text/markdown.
2. In each model section, the Standard tab gives a standard line (and a long-context line where the cell has a price over 200K tokens); the Batch tab fills batch_input and batch_output; the Flex and Priority tabs give their own lines.
3. A price through a date and a new price from the next day become two lines; the later one carries effective_on.
4. Where the Free Tier column says Free of charge, a free line with prices of 0 is written.
5. The context caching price is cached_input_read; the page has no cache write price.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://aistudio.google.com/docs/pricing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
