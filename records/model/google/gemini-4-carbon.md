---
id: model/google/gemini-4-carbon
type: model
title: Gemini 4 Carbon
summary: "Gemini 4 Carbon (gemini-4-carbon): context 1,048,576 tokens, output up to 65,536, 2.00/10.00 USD per million input/output tokens, active."
aliases: [gemini 4 carbon, gemini-4-carbon]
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
unknowns: [retires_on, pricing.cached_input_write, pricing.effective_on, pricing.batch_input, pricing.batch_output]
schema: 1
provider: provider/google
model_id: gemini-4-carbon
context_window: 1048576
max_output: 65536
input_modalities: [text, image, audio, video, pdf]
output_modalities: [text]
released_on: 2026-11-10
retires_on: null
lifecycle: active
pricing:
  - surface: api
    tier: standard
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: "1.00"
    batch_output: "5.00"
    effective_on: null
  - surface: api
    tier: standard
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "4.00"
    cached_input_read: "0.20"
    cached_input_write: null
    output: "20.00"
    batch_input: "2.00"
    batch_output: "10.00"
    effective_on: 2026-12-01
  - surface: api
    tier: flex
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "1.00"
    cached_input_read: "0.05"
    cached_input_write: null
    output: "5.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: flex
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "2.00"
    cached_input_read: "0.10"
    cached_input_write: null
    output: "10.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
  - surface: api
    tier: priority
    condition: Until 2026-11-30
    unit: per_million_tokens
    currency: USD
    input: "3.60"
    cached_input_read: "0.18"
    cached_input_write: null
    output: "18.00"
    batch_input: null
    batch_output: null
    effective_on: null
  - surface: api
    tier: priority
    condition: From 2026-12-01
    unit: per_million_tokens
    currency: USD
    input: "7.20"
    cached_input_read: "0.36"
    cached_input_write: null
    output: "36.00"
    batch_input: null
    batch_output: null
    effective_on: 2026-12-01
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

| Fact | Value |
|---|---|
| Free tier | not available |
| Context caching | implicit only |
| Long decode | output up to 1,048,576 tokens |

A null price field is a price the page does not list for that line.
