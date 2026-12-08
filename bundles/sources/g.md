# Bundle: sources, first letter of the name g

Whole records of type source in id order, 4 records from source/google-gemini-deprecations to source/google-gemini-rate-limits. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/google-gemini-deprecations

---
id: source/google-gemini-deprecations
type: source
title: Gemini deprecations
summary: "Release and shutdown dates of Gemini API models, with recommended replacements and routing notices."
aliases: [gemini deprecations, gemini shutdown dates]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/deprecations
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/deprecations.md
extract: "Each family table gives the model code, the release date, the shutdown date (or No shutdown date announced) and the recommended replacement. A listed shutdown date makes the model deprecated with that date as retires_on; the page calls these dates the earliest possible ones. Callouts say when requests to a model are routed to another model."
verify: Compared with the callouts on the pricing and models pages and with the pinned Models.dev snapshot.
cadence: hourly
watch_for: "A model may be routed to another model instead of shut down; that is kept in the record body."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version and the row of each in-scope model code. Release dates come from this page.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://aistudio.google.com/docs/deprecations.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/google-gemini-models

---
id: source/google-gemini-models
type: source
title: Gemini models overview and model pages
summary: "Gemini models with model codes, context window, maximum output, input and output types, from the models overview and each model page."
aliases: [gemini models, gemini model codes]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/models
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/models.md
extract: "The overview lists the model codes by family. Each model page, such as /docs/models/gemini-4-carbon.md, gives the supported data types (inputs and output) and the token limits: a context window and a default and long-decode maximum output on Gemini 4 pages, an input token limit (read as the context window) and an output token limit on older pages. It also gives the versions and a Latest update month."
verify: Compared with the pinned Models.dev snapshot.
cadence: hourly
watch_for: "Latest update gives a month, not a date, so release dates come from the deprecations page. The overview shortens limits (65K); the model pages give exact numbers. The former address on ai.google.dev redirects here."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the overview's Markdown version, then of each in-scope model page (11 pages). The Token limits cell holds the context window and the maximum output as integers with thousands separators.

Snapshot, byte for byte: one block per page, first the index page `https://aistudio.google.com/docs/models.md`, then the model pages `https://aistudio.google.com/docs/models/ID.md` for ID in gemini-4-carbon, gemini-4-argon, gemini-3.8-flash, gemini-3.6-flash, gemini-3.5-flash-lite, gemini-3.1-flash-lite, gemini-3.1-pro-preview, gemini-3-flash-preview, gemini-2.5-pro, gemini-2.5-flash and gemini-2.5-flash-lite (11 pages), in ascending code-point order of their URLs. Each block is the characters `==>`, one space, the page URL, one LF and the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The blocks are joined with one LF, so one blank line separates them. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/google-gemini-pricing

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

## source/google-gemini-rate-limits

---
id: source/google-gemini-rate-limits
type: source
title: Gemini API rate limits
summary: "Gemini API usage tiers, spend-based limits, batch enqueued tokens per model and the few per-model limits the page publishes."
aliases: [gemini rate limits, gemini usage tiers]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://aistudio.google.com/docs/rate-limits
domains: [aistudio.google.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://aistudio.google.com/docs/rate-limits.md
extract: "The page gives the spend-based limit per usage tier, the tier qualifications and billing caps, per-model limits for a few models (Omni Flash, Decision) and batch enqueued tokens per model and tier. Interactive per-model limits of the text models are shown only in Google AI Studio after sign-in."
verify: "Compared within the page only; no second public source publishes these limits."
cadence: daily
watch_for: No record field holds rate limits. Per-model interactive limits of the text models are not public.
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://aistudio.google.com/docs/rate-limits.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
