# Bundle: sources, first letter of the name d

Whole records of type source in id order, 4 records from source/deepseek-chat-api to source/deepseek-updates. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/deepseek-chat-api

---
id: source/deepseek-chat-api
type: source
title: DeepSeek chat completion API reference
summary: "DeepSeek API reference for chat completions: the max_tokens range, which gives the maximum output as an exact token count."
aliases: [deepseek api reference, deepseek max tokens]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/api/create-chat-completion
domains: [api-docs.deepseek.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/api/create-chat-completion.md
extract: "The max_tokens parameter section states the allowed range of output tokens, written as 384K with the exact count in parentheses (393216 on 2026-11-11), and the defaults per thinking mode. The exact count is the max_output of each model on the pricing page, which writes only 384K."
verify: "Compared with the MAX OUTPUT row of the pricing page, read with K as 1,024, and with the pinned Models.dev snapshot."
cadence: daily
watch_for: "The pricing page writes 1M and 384K without exact counts; this page gives the exact output limit only, so the context window stays null. The page is long API reference text; only the max_tokens section is read."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version and the max_tokens item of the request body parameters.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/api/create-chat-completion.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/deepseek-pricing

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

## source/deepseek-rate-limit

---
id: source/deepseek-rate-limit
type: source
title: DeepSeek rate limit and isolation
summary: DeepSeek API concurrency limit per model and account.
aliases: [deepseek rate limit, deepseek concurrency]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/quick_start/rate_limit
domains: [api-docs.deepseek.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/quick_start/rate_limit.md
extract: The Concurrency Limit table gives the number of concurrent requests per model for each account.
verify: Compared with the Concurrency Limit row of the pricing page.
cadence: daily
watch_for: "DeepSeek publishes concurrency, not requests or tokens per minute, and no record field holds it."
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

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/quick_start/rate_limit.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.

## source/deepseek-updates

---
id: source/deepseek-updates
type: source
title: DeepSeek API change log
summary: "Dated DeepSeek API announcements: model releases, version updates, retirements of model names and price changes."
aliases: [deepseek change log, deepseek news]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://api-docs.deepseek.com/updates
domains: [api-docs.deepseek.com]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://api-docs.deepseek.com/updates.md
extract: "The change log is a list of dated sections, newest first. A release, a version update, a retirement or a discontinuation of a model name is read from the section text, with the section date as its date."
verify: Compared with the model table and footnotes of the pricing page.
cadence: daily
watch_for: "DeepSeek has no deprecations page and states lifecycle in prose, so the sensor only detects a change and an agent reads each new section."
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the Markdown version, read from the newest section back to the first section that introduces each current model name.

Snapshot, byte for byte: the characters `==>`, one space, the URL `https://api-docs.deepseek.com/updates.md`, one LF, then the page text decoded as UTF-8 with a leading BOM dropped, with CRLF and then any lone CR replaced by LF, put in Unicode NFC, with trailing whitespace (what Python str.rstrip removes) cut from every line, with blank lines before the first and after the last non-blank line dropped and every run of blank lines cut to one, and ending in one LF. The SHA-256 of these UTF-8 bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
