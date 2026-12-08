# Bundle: sources, first letter of the name r

Whole records of type source in id order, 1 record from source/runpod-pricing to source/runpod-pricing. Each record follows a heading that names its id, as its file reads in this release; a relative link in a record is relative to that file.

## source/runpod-pricing

---
id: source/runpod-pricing
type: source
title: Runpod pricing page
summary: "Runpod GPU Pod rates per GPU type in USD per hour, on demand, for Secure Cloud and Community Cloud."
aliases: [runpod pricing, runpod gpu prices]
status: current
observed_on: 2026-11-11
sources: []
links: []
unknowns: [fetch.machine_readable]
schema: 1
url: https://www.runpod.io/pricing
domains: [runpod.io]
feeds: [compute, provider]
fetch:
  method: plain
  machine_readable: null
extract: "The Pods table has one row per GPU type: its name, VRAM, RAM and vCPU tags, and a price element whose data-secure and data-community attributes hold the Secure Cloud and Community Cloud on-demand rates in USD per hour. The JSON-LD block of the page repeats both rates per GPU as Product offers. Serverless, cluster, reserved and storage prices are outside the first fill."
verify: The table attributes and the JSON-LD offers are compared GPU by GPU. No second public source is used.
cadence: hourly
watch_for: "The visible text shows only the Secure Cloud rate; a browser shows the Community Cloud rate after a toggle, but both rates are in the plain response. No region and no spot rate are given on this page. The domain is runpod.io because the lint refuses a bare host that starts with www; it also admits subdomains such as console.runpod.io, which no record cites."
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

Recipe, as run on 2026-11-11:

1. A plain HTTPS GET of the page returns server-rendered HTML; no browser is needed.
2. For each row of the Pods table: the GPU name, its tags, and the data-secure and data-community attributes of its price element.
3. The JSON-LD script block of the page is parsed as JSON, and each Product node gives the Secure Cloud and Community Cloud offer prices.
4. Both readings agree for all 21 GPU types on 2026-11-11.

Snapshot, byte for byte: one JSON object with two keys, then one LF. The rest of the HTML is left out.

- `pods`: a list in page order, one object per Pods table row, that is per paragraph with class `gpu_name is-pricing-page` up to the next element carrying `data-secure`. Its keys: `name`, that paragraph's text, trimmed; `tags`, one string per element with class `gpu_table-tag` in the row, its inner texts joined by one space (such as `16 vCPUs`); `secure` and `community`, the `data-secure` and `data-community` attribute values as written (such as `0.5`).
- `jsonld_products`: a list in `@graph` order of the first JSON-LD script of the page, one object per node whose `@type` is `Product`. Its keys: `id`, the node's `@id`; `name`; `currency`, from `offers.priceCurrency`; `offers`, an object from each entry of `offers.offers`, keyed by the entry's `name`, to its `price` string.
- Written by Python `json.dumps` with `sort_keys=True`, `separators=(',', ':')` and `ensure_ascii=False`: keys sorted by code point at every level, list order kept, no whitespace, text as UTF-8.

The SHA-256 of these bytes is the snapshot_sha256 that fact records cite.

Every request of this recipe was made with curl 8.4.0 and its default user agent, curl/8.4.0, with no other header, following redirects.
