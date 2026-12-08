# Bundle: sources, first letter of the name m

Whole records of type source in id order, 1 record from source/models-dev to source/models-dev. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/models-dev

---
id: source/models-dev
type: source
title: Models.dev model catalog
summary: "A community catalog of model limits, prices, modalities and dates per provider, used only as a pinned lead for cross-checking."
aliases: [models.dev, models dev api]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: []
schema: 1
url: https://models.dev/api.json
domains: [models.dev]
feeds: [model]
fetch:
  method: plain
  machine_readable: https://models.dev/api.json
extract: "A single JSON document keyed by provider. Each model has limit.context, limit.output, cost (input, output, cache_read, cache_write in USD per million tokens), modalities and release_date. It is a lead for cross-checking only, and no value is published from it."
verify: "Each lead is compared with the provider page; the provider page wins and the disagreement is logged."
cadence: daily
watch_for: The data is community-maintained (MIT licence) and treated as untrusted. Each use pins the snapshot by the SHA-256 of the exact bytes.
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

Recipe, as run on 2026-11-11: a plain HTTPS GET of the JSON document; the SHA-256 of the raw bytes pins the version used. The anthropic, openai, google and deepseek entries are compared with the provider pages model by model.

Pin of the first fill: the bytes of `https://models.dev/api.json` fetched at 2026-11-11T19:10:52Z, 6,008,741 bytes, ETag d6291b5a3468e1fb3299c2a688dd797e, SHA-256 of the exact bytes d6291b5a3468e1fb3299c2a688dd797e8e37a3172f21d9ee5a6e79a5d688990f. The live file changes often, so a cross-check names the pin it used.

Snapshot, byte for byte: the document parsed as JSON, then an object of its four top-level entries `anthropic`, `openai`, `google` and `deepseek`, each value unchanged, written by Python `json.dumps` with `sort_keys=True`, `separators=(',', ':')` and `ensure_ascii=False`, then one LF. Keys are sorted by code point at every level, list order is kept, there is no whitespace, text stays UTF-8, and numbers are written as Python writes them (an integer as written, any other number in its shortest repr, so 0.10 becomes 0.1). For the pin above the snapshot SHA-256 is 63e7bfc07d93c12204b216db1012320eeddeb8dbda858f27bf21e29d21bcedbe.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
