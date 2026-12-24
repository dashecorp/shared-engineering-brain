# Bundle: sources, first letter of the name a

Whole records of type source in id order, 6 records from source/anthropic-batch-processing to source/anthropic-rate-limits. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/anthropic-batch-processing

---
id: source/anthropic-batch-processing
type: source
title: Anthropic batch processing page
summary: "Message Batches API guide: batch limits, the beta header for up to 300,000 output tokens, and two Claude models on which that header does not work."
aliases: [claude message batches, anthropic batch api, extended output]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/build-with-claude/batch-processing
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/build-with-claude/batch-processing.md
extract: "The section on extended output gives the beta header that raises a batch request from 128,000 to 300,000 output tokens, and names two models, Claude Opus 5.6 and Claude Sonnet 5.6, on which a request above 128,000 fails even with the header. The page does not list the models on which the header works; it points to another page for that."
verify: "The Max output note of the models overview lists the models with 300K batch output; the two models named here must be absent from it."
cadence: daily
watch_for: "Batch prices are taken from the pricing page, not from here. Only the two 5.6 records cite this page; the other Claude records take their batch limit from the models overview."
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

Recipe, as run on 2026-12-23: a plain HTTPS GET of the Markdown version returns text/markdown; the limit is in the prose under the extended output heading, not in a table.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/build-with-claude/batch-processing.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/anthropic-deprecations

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

## source/anthropic-fast-mode

---
id: source/anthropic-fast-mode
type: source
title: Anthropic fast mode page
summary: "Fast mode guide: which Claude models have fast mode on which platform, its status per model and its prices."
aliases: [claude fast mode, anthropic fast mode]
status: current
observed_on: 2026-12-23
sources: []
links: []
unknowns: []
schema: 1
url: https://platform.claude.com/docs/en/build-with-claude/fast-mode
domains: [platform.claude.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://platform.claude.com/docs/en/build-with-claude/fast-mode.md
extract: "The Availability section has one table per platform with the API, the status and the models. The Pricing section gives fast input and output prices per model and says that Google sets them where Google manages Claude on Google Cloud."
verify: "The prices are compared with the Fast mode table of the pricing page; the pricing page wins a disagreement."
cadence: daily
watch_for: "The price table does not name platforms: a model can have a price there and no fast mode on the Claude API, as Opus 5.6 on 2026-12-23. Where Google manages Claude on Google Cloud, Google sets the price and this page does not give it."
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

Recipe, as run on 2026-12-23: a plain HTTPS GET of the Markdown version returns text/markdown; the platform is the heading above each availability table.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://platform.claude.com/docs/en/build-with-claude/fast-mode.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.7.1 and its default user agent, curl/8.7.1, with no other header, following redirects.

## source/anthropic-models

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

## source/anthropic-pricing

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

## source/anthropic-rate-limits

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
