---
id: model/google/gemini-3.8-flash
type: model
title: Gemini 3.8 Flash
summary: "Gemini 3.8 Flash (gemini-3.8-flash): context 1,048,576 tokens, output up to 65,536, 0/0 USD per million input/output tokens, active."
aliases: [gemini 3.8 flash, gemini-3.8-flash]
status: current
observed_on: 2026-11-11
sources:
  - id: source/google-gemini-pricing
    retrieved: 2026-11-11T19:14:25Z
    snapshot_sha256: "89f037b1c010dd52bd32dac24f16f58a47bdb8f3a201b3c5a238827bb1bebca5"
    path: "../../../sources/google-gemini-pricing.md"
    read_on: 2026-11-11
  - id: source/google-gemini-models
    retrieved: 2026-11-11T19:14:29Z
    snapshot_sha256: "03802294a5cdc4c8626c2795f1344a9b2305435e3a67d4ed9d6e924cd71d9cf8"
    path: "../../../sources/google-gemini-models.md"
    read_on: 2026-11-11
  - id: source/google-gemini-deprecations
    retrieved: 2026-11-11T19:14:30Z
    snapshot_sha256: "d7e00a8daea3696e054a911e8997d826416a467c1b667189992d63e2ad933c0c"
    path: "../../../sources/google-gemini-deprecations.md"
    read_on: 2026-11-11
links: [provider/google]
unknowns: [retires_on, pricing.cached_input_write, pricing.batch_input, pricing.batch_output, pricing.effective_on]
schema: 1
provider: provider/google
model_id: gemini-3.8-flash
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-09-02
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: free
    condition: Free tier
    unit: per_million_tokens
    currency: USD
    input: "0"
    cached_input_read: "0"
    cached_input_write: null
    output: "0"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: standard
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: "0.375"
    batch_output: "1.875"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "1.50"
    cached_input_read: "0.15"
    cached_input_write: null
    output: "7.50"
    batch_input: "0.75"
    batch_output: "3.75"
    effective_on: 2027-01-01
  - surface: api
    tier: flex
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "0.375"
    cached_input_read: "0.0375"
    cached_input_write: null
    output: "1.875"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "0.75"
    cached_input_read: "0.075"
    cached_input_write: null
    output: "3.75"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
  - surface: api
    tier: priority
    condition: Until 2026-12-31
    unit: per_million_tokens
    currency: USD
    input: "1.35"
    cached_input_read: "0.135"
    cached_input_write: null
    output: "6.75"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2027-01-01
    unit: per_million_tokens
    currency: USD
    input: "2.70"
    cached_input_read: "0.27"
    cached_input_write: null
    output: "13.50"
    batch_input: null
    batch_output: null
    effective_on: 2027-01-01
review:
  state: agent-reviewed
  by: review-agent
  date: "2026-12-10"
provenance:
  - change: "2026-12-10"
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

| Fact | Value |
|---|---|
| Cache storage | 0.50 USD per million tokens per hour until 2026-12-31, 1.00 from 2027-01-01 |
| Contributor tier | invite-only private preview at 0.375 input, 0.0375 cached input, 1.875 output |

A null price field is a price the page does not list for that line.
